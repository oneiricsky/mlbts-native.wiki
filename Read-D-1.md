_This page is generated from `work/map/index/` (and `work/map/saves/schema.json` for Save schema) by `tools/map_functions_doc.py`, built from the game's own code and saves with `tools/map_roles.py` and `tools/save_schema.py`. Edit the tool, not this page._

Region D, part 1 of 3: **3,500 functions** read from their own code (111 confirmed by a string or a named callee, 3,373 inferred from the operations, 16 guesses). These are leads, not verified facts; the audit is on [Read roles](Read-roles).

Rows are in address order and folded in 256 KB bands; open the band you need. The columns are the address, the role in plain words, and the tag that says how the reader justified it.

<details>
<summary>0x7001000000 – 0x700103ffff · 261 functions</summary>

| Address | Role | Tag |
|---|---|---|
| 0x7001009210 | x0 == 4 dispatch into a long 4912-op handler | I |
| 0x700102a400 | big play-event handler calling f_7000e488fc No Doubt Home Run | C |
| 0x700102aee4 | switches on the 16-bit id at +0x8 (0x5d/0xf8/0x312) | I |
| 0x700102af50 | large id switch over 0x1c6..0x2a6 ending in tail f_70003df4b8 | I |
| 0x700102b5c8 | memsets base+0x356c with 0xff for 0x2e4 bytes then inits | C |
| 0x7001037150 | extracts bits 5..31 of +0x254 and compares with 0xc35 | I |
| 0x7001037168 | dereferences the +0x180 chain and compares with 0xc35 | I |
| 0x70010371e4 | calls f_70019c7c24(1 or 2) after f_70019c7290, tests +0x4 | I |
| 0x7001037220 | returns low 16 bits of f_70006d69e0, clamped to 0x13 | I |
| 0x7001037244 | returns 1 when +0x328 is non-negative and equals x1 | I |
| 0x7001037258 | calls f_7001822a34/f_7001822a8c, comparing a stack object | I |
| 0x70010372f4 | queries f_7000dd4280(1) then f_7000dd41dc(0) via f_7000dcfcd4 | I |
| 0x70010373ac | same query variant ending in f_7001822db0 | I |
| 0x700103746c | checks f_7000dd4280(1)/f_7000dd41dc(0) and returns x19 | I |
| 0x7001037520 | for x2 <= 1 and +0x428 set calls f_7000674c50 with x3+1 | I |
| 0x70010375d0 | same shape calling f_7000674f9c with x3+1 | I |
| 0x7001037680 | queries f_7000dd4280(1)/f_7000dd41dc(0) and returns 3 | I |
| 0x7001037730 | forwards x1/x2 to f_7000dd4280 and returns bit 0 | I |
| 0x7001037764 | calls f_70010377e0, and on 3 f_700074bad0 plus f_70007464c8 | I |
| 0x70010377e0 | 44-caller dispatcher on f_7001824b74() using byte table 0xcb2 | I |
| 0x7001037970 | clamps x1 to at most 3 | I |
| 0x7001037980 | clamps x1 to at most 4 | I |
| 0x7001037990 | reads +0x818 and indexes by f_7000d1e7b8 result, caps 4 | I |
| 0x70010379e0 | clamps x1 into the range 1..14 | I |
| 0x7001037a00 | returns x1 when it is 2 or 3, else fallback | I |
| 0x7001037a18 | checks +0x428 then drives f_70006e2b10/f_70006e2f54 from +0x68 | I |
| 0x7001037ca4 | when +0x428 set, tails f_7001812590(0xffff,0xffff) | I |
| 0x7001037cc0 | maps x1 through 7/15/23 thresholds to 1..4 | I |
| 0x7001037cf4 | flags +0x314: 0 when 1..10, 1 when above 10 | I |
| 0x7001037d10 | loops calling f_7001843da0 and f_700183bb44 per index | I |
| 0x7001037d88 | dereferences +0x6b8 then reads the +0x68 dword | I |
| 0x7001037da8 | selects element 0x6ae/0xd6f in table +0x900, reads +0x8 | I |
| 0x7001037ddc | reads dword from table +0xee4 indexed by x1 (<=18) | I |
| 0x7001037dfc | calls f_700183eafc(x1+8, 0x54) then tails f_7001037e44 | I |
| 0x7001037e44 | float scoring via f_700185a230 compared with 9.0 and 6.0 | I |
| 0x700103815c | same float helper compared with 9.0/5.0, returns 2 | I |
| 0x7001038288 | reads the f_700066cdf0 +0x18 slot then calls f_7000455dc0 | I |
| 0x700103835c | returns the 7-bit field at +0x2 of x1 | I |
| 0x7001038374 | tests bits 16..22 of +0x0 against 0xe0000 | I |
| 0x7001038394 | compares (>>23)&0x3f with (>>12)&0xf of +0x0 | I |
| 0x70010383b8 | returns bits 23..28 of the dword at +0x0 | I |
| 0x70010383d0 | returns bits 12..15 of the dword at +0x0 | I |
| 0x70010383e8 | decodes bitfields from +0x0/+0x4 and scales via f_700185a230 | I |
| 0x7001038498 | decodes the same bitfields, multiplies a float, converts to int | I |
| 0x7001038530 | reads the f_700066cdf0 +0x18 slot then calls f_7000455dc0 | I |
| 0x7001038604 | same +0x18 slot read with more branches, ends f_7000455dc0 | I |
| 0x70010387e4 | returns 1 when +0x8 is 11 or 13 | I |
| 0x700103883c | classifies the float at +0x560, returning 0x38 or 0 | I |
| 0x7001038880 | returns 2 or 3 from a float comparison against 20.0 | I |
| 0x7001038990 | returns 0/1 from two float comparisons against 20.0 | I |
| 0x70010389b0 | reads flags +0x3f7/+0x3f8 and the count at +0x394 | I |
| 0x70010389d8 | clamps x1 to at most 2 | I |
| 0x70010389f4 | reads dword from table +0xf30 indexed by x1 (<=22) | I |
| 0x7001038a14 | queries script var 5 and thresholds 99/79 | I |
| 0x7001038a7c | queries var 6 twice and reports 2 or 3 | I |
| 0x7001038abc | for x1 <= 8 tests f_7000e45720 then reads +0x14d4 | I |
| 0x7001038c68 | clamps the 16-bit x1 to at most 13 | I |
| 0x7001038c7c | returns x1&0xffff unless its low 2 bits are set, then 4 | I |
| 0x7001038c90 | clamps the 16-bit x1 to at most 6 | I |
| 0x7001038ca4 | clamps the 16-bit x1 to at most 5 | I |
| 0x7001038cb8 | clamps the 16-bit x1 to at most 11 | I |
| 0x7001038ccc | clamps the 16-bit x1 to at most 0x1f | I |
| 0x7001038ce0 | clamps the 16-bit x1 to at most 0x1f | I |
| 0x7001038cf4 | maps 16-bit x1 through 3/6/9 thresholds to 1..4 | I |
| 0x7001038d28 | returns x1&0xffff unless its low 2 bits are set, then 4 | I |
| 0x7001038d3c | clamps the 16-bit x1 to at most 7 | I |
| 0x7001038d50 | clamps the 16-bit x1 to at most 11 | I |
| 0x7001038d64 | sums bytes +0x6b3 and +0xd74 from the +0x820 object | I |
| 0x7001038d88 | returns 0 when +0x483 set, else inverts the next field | I |
| 0x7001038dc4 | clamps the dword at +0x468 to at most 4 | I |
| 0x7001038df4 | indexes the +0xf8c dword table by f_70000aa3f0()&0xff (<=2) | I |
| 0x7001038e30 | queries script var 0x3f, returning 1 or 2 | I |
| 0x7001038e54 | var 0x13 == 4 branch driving f_7000dd8440 and f_7000446900 | I |
| 0x70010390a4 | calls f_70018659a8/f_7001865984 and clears the sign bit | I |
| 0x70010390d8 | queries three f_7001865x helpers then f_7000dd8cb0 | I |
| 0x700103913c | maps the +0x37c values 1/2 to 1 and -1 | I |
| 0x7001039158 | compares f_7000203b5c with x1 then calls f_7000206020 | I |
| 0x70010391ec | clamps the byte x1 to at most 9 | I |
| 0x7001039200 | switch on f_7000e48eb0()-1 (<=6) writing a stack byte | I |
| 0x7001039380 | walks +0x660, calls f_70000c1230(3) and f_7000329d48 | I |
| 0x70010395c8 | walks +0x660 via f_70000c4720 and returns count+1 | I |
| 0x70010396fc | returns the non-negative 16-bit field at +0x9c | I |
| 0x700103973c | calls f_7000dd8c10(0) and returns the non-negative result | I |
| 0x7001039778 | var 0x13 == 6 branch looping the list at x19 | I |
| 0x7001039844 | reads +0x998 via f_700181a6bc then the 16-bit +0x9a field | I |
| 0x7001039890 | returns the 7-bit field at +0x84 | I |
| 0x70010398d0 | maps (>>9)&0x7f of +0x74 into 0x41..0x54 | I |
| 0x7001039900 | reads the 4-bit field at +0x74 bits 38..41 minus 1 | I |
| 0x7001039960 | reads the pointer at +0xda8 then a 16-bit via f_7001824f80 | I |
| 0x7001039a00 | returns the 4-bit field at +0x20 bits 4..7 minus 1 | I |
| 0x7001039a40 | tests bits 4..7 of +0x20 against their shift | I |
| 0x7001039a64 | tests f_70000a8dd0 then compares a 64-bit value | I |
| 0x7001039b08 | returns the 12-bit field at +0x8c bits 2..13 | I |
| 0x7001039b48 | var 0x13 == 6 branch calling f_700065c1f0 | I |
| 0x7001039bc0 | returns the 6-bit field at +0x74 bits 42..47 | I |
| 0x7001039bfc | returns bit 0 of f_700079bfa0 | I |
| 0x7001039c20 | reads +0x70 then formats via f_700183aa1c/f_70003e92f4 | I |
| 0x7001039cc4 | queries var 0x13 and calls f_70003e92f4 with x19+2 | I |
| 0x7001039d2c | reads the 7-bit field at +0x8c bits 14..20 and range-checks | I |
| 0x7001039d88 | double-indexed byte lookup at +0xcc2 by x1(<=4)/x2(<=9) | I |
| 0x7001039ec0 | walks +0x660 then calls f_700032a000/f_700032af00 | I |
| 0x7001039fa0 | switches on x1 6/7/8 and tests +0xa4 against 0x32 | I |
| 0x7001039ff4 | for x1 <= 8 dispatches vtable +0x208, defaulting to 0x12 | I |
| 0x700103a270 | same +0x208 vtable dispatch path, comparing floats | I |
| 0x700103a2f4 | maps the 7-bit field at +0x76 into 0x12..0x2f | I |
| 0x700103a35c | clamps x1 into the range 0x12..0x2f | I |
| 0x700103a378 | computes a modulo of +0x2f4 and reads a byte at +0x1 | I |
| 0x700103a3fc | same modulo indexing, clamping the resulting byte to 11 | I |
| 0x700103a474 | same modulo indexing, returning whether the byte is non-zero | I |
| 0x700103a4e8 | adds floats, returns a 0/1 comparison result or 4 | I |
| 0x700103a56c | when +0x84 is 3, compares the float at +0x55c with 10.0 | I |
| 0x700103a634 | checks +0x84==3, +0xa0>2 and float +0x55c vs 25.0 | I |
| 0x700103a6a0 | maps a float by 30/20/15 thresholds to 1..3 | I |
| 0x700103a710 | tests the float at +0x57c against 0.1 and 3.0 | I |
| 0x700103a738 | converts a float to int, divides it and filters to 0x4b0..0x513 | I |
| 0x700103a7a8 | returns x1-0x4b0 when x1 exceeds 0x513 | I |
| 0x700103a7b8 | tests x1-0x5dc against 0xd3 | I |
| 0x700103a7c8 | when +0x42a clear, indexes a table by f_700185bcf0()-6 | I |
| 0x700103a808 | when +0x42a clear, branches on f_700185bcf0 | I |
| 0x700103a944 | virtual dispatch at vtable +0x30 then f_700181a6bc | I |
| 0x700103a9cc | builds the +0x18 slot via f_70017cd44c/f_70017cd4c8 | I |
| 0x700103aa38 | reads rotated flags at +0x7c, classifies byte by 0x10/0x40 range | I |
| 0x700103aadc | clamps x1 into 0..4 and returns it | I |
| 0x700103aaf8 | clamps x1 into 0..7 | I |
| 0x700103ab14 | clamps x1 to 0x84, returns 0 when flag +0x428 clear | I |
| 0x700103ab3c | maps x1 through 0xf and 0xa thresholds to 0..4 | I |
| 0x700103ab88 | clamps x1 into 0..0xa | I |
| 0x700103aba4 | selects LD32[+0x668] or +0x66c by +0x68, else clamps 0x1a | I |
| 0x700103abec | maps f_7000e43d54 result keeping 0x1d..0x22, else minus 0x18 | I |
| 0x700103ac14 | picks LD32[+0x670] by field +0x68, clamps to 0x13 | I |
| 0x700103ac6c | maps x1 via 0x64, 0x50, 0xf thresholds to small enum | I |
| 0x700103ad18 | builds a 32-bit mask from x1 and dispatches by switch | I |
| 0x700103ad80 | queries state 0x13, branches on byte 6, calls f_7000e4a178 | I |
| 0x700103ae48 | gates on byte +0x428, then reads LD16[ptr+0x54] after f_700183aab0 | I |
| 0x700103aea8 | reads attribute 0x16 of object, maps x2>4 to 3 | I |
| 0x700103af14 | reads attribute 0x16 as float, returns int plus one | I |
| 0x700103af7c | when f_70010377e0 returns 1, reads attribute via f_700183eafc | I |
| 0x700103afdc | dispatches on state 0x13 byte 6 to f_7000e41780 and f_700181c83c | I |
| 0x700103b35c | returns flag +0x428, else tests x1 equals 1 | I |
| 0x700103b378 | classifies sign-extended 16-bit x1 by 0xf9f/0xbb8 into 0..11 | I |
| 0x700103b444 | sign-extends low 16 bits of x1 and floors at zero | I |
| 0x700103b45c | on flag +0x42a, queries state 0x13 and reads an attribute bool | I |
| 0x700103b528 | on flag +0x42a, state 0x13 query then returns 0 or 1 | I |
| 0x700103b680 | on flag +0x42a, state 0x13 query, compares attribute bytes | I |
| 0x700103b7f4 | compares f_7000e4a7c4 float result against 0.4 and 0.35 | I |
| 0x700103b8a0 | on flag +0x42a queries state 0x13, returns attribute enum | I |
| 0x700103ba58 | with non-null x1, checks flag +0x428 and bounds attribute | I |
| 0x700103bb44 | reads attribute 0, returns 0xf or 0 by comparison | I |
| 0x700103bbe4 | checks flag +0x428 then attribute comparison, returns value | I |
| 0x700103bc58 | on flag +0x42a queries state 0x13 and a derived attribute | I |
| 0x700103bda8 | compares f_700185a230 output with 0.5 after loading 0.001 | I |
| 0x700103bed0 | evaluates f_700185a230 over 0.001 thresholds, returns 0x11 fallback | I |
| 0x700103c108 | clears flag +0x428 path, queries state 0 and compares floats | I |
| 0x700103c2c8 | maps x1 via 0x63, 0x59, 0x13 thresholds to small enum | I |
| 0x700103c364 | maps x1 via 0xc8 and 0xaf thresholds, returns 1 or 2 | I |
| 0x700103c3d4 | maps x1 via 0x45 and 0x3b thresholds to 1..7 | I |
| 0x700103c460 | returns LD64[+0x2ec8] when byte +0x2ec0 set and x1 valid | I |
| 0x700103c4ac | forwards four arguments through f_7000dcfcd4 to f_7000dd061c | I |
| 0x700103c53c | reads attribute 0x1c of object+0x30, returns bool | I |
| 0x700103c58c | reads attribute 0x32 as float, converts to int | I |
| 0x700103c5fc | reads attribute 0x2b of object+0x30, returns 0..2 | I |
| 0x700103c68c | clamps x1 into 0..0xb | I |
| 0x700103c6a8 | returns 1 when x1 above 2, else 0 | I |
| 0x700103c6b4 | clamps x1 into 0..0xb | I |
| 0x700103c6d0 | maps x1 via 9 and 6 thresholds to 0..4 | I |
| 0x700103c71c | reads attribute 0xc as float, returns its int value | I |
| 0x700103c75c | returns min(x1, 0x1e) | I |
| 0x700103c76c | clamps x1 to 0x190, zero when flag +0x428 clear | I |
| 0x700103c794 | reads attribute 0xa, then returns parity bit of result | I |
| 0x700103c940 | maps x1 via 0x135 and 0x12b thresholds to 0..13 | I |
| 0x700103ca2c | clamps x1 to 0x29, zero when flag +0x428 clear | I |
| 0x700103ca54 | maps x1 via 0xf, 9, 1 thresholds to 0..5 | I |
| 0x700103cac0 | returns min(x1/x2, 4) gated by flag +0x428 | I |
| 0x700103cb08 | indexes 9-wide groups over x2 divide, returns 0xf fallback | I |
| 0x700103cb64 | clamps x1 to 0x24, zero when flag +0x428 clear | I |
| 0x700103cb8c | maps x1 via 0x27 and 0x22 thresholds to 0..8 | I |
| 0x700103cc28 | clamps x1 to 0x1a, zero when flag +0x428 clear | I |
| 0x700103cc50 | compares f_700185a230 output against 0.3, returns 4 fallback | I |
| 0x700103ccf4 | compares f_700185a230 output with 1.5, returns 2 | I |
| 0x700103cdc8 | evaluates f_700185a230 over 0.01 and 2.0, returns 0 | I |
| 0x700103cfc0 | compares f_700185a230 output with 0.225 | I |
| 0x700103d01c | reads attribute 0x13 as float, returns int value | I |
| 0x700103d05c | returns min(x1, 0x1c) | I |
| 0x700103d06c | maps x1 via 0x383, 0x2ed, 0x2c thresholds to 0..6 | I |
| 0x700103d0fc | reads attribute 0x13, returns 0 unless value differs from 5 | I |
| 0x700103d1b8 | on flag +0x42a returns bool after state 0x13 attribute read | I |
| 0x700103d258 | on flag +0x42a returns sign-extended 16-bit attribute | I |
| 0x700103d33c | clamps x1 into 1..8 | I |
| 0x700103d358 | clamps x1 into 0..5 | I |
| 0x700103d36c | clamps x1 into 0..5 | I |
| 0x700103d388 | indexes table at +0xff0 by LD32[+0x118], returns bit test | I |
| 0x700103d3c0 | calls f_7000d1cd78 then f_70002059d0, returns byte plus one | I |
| 0x700103d3e4 | looks up slot in table +0xda0, calls f_700184aecc with x2=4 | I |
| 0x700103d424 | state-7 dispatcher calling f_70007679f4, f_700076760c, f_70007679b4 | I |
| 0x700103d868 | gates on flag +0x429, maps f_700074bad0 result to 3 or 4 | I |
| 0x700103d8e8 | clears out param, on state 1 calls f_700074bad0 and f_70007464c8 | I |
| 0x700103d970 | gates flag +0x428, dispatches f_7000744e84 or f_7000745edc by state | I |
| 0x700103dab0 | tests f_70000a8f20 bit, then calls f_70003fe200 and f_7000405808 | I |
| 0x700103db90 | state-1 dispatcher calling f_7000745e70, f_70007467b0, f_7000745f48 | I |
| 0x700103dd6c | clears flag +0x428 path, calls f_7001824b74 and f_7001853010 | I |
| 0x700103ddf8 | with flag +0x428 set calls f_7001853010 with stack out param | I |
| 0x700103de70 | clamps x1 into 0..0xd | I |
| 0x700103de8c | computes vector magnitude with sqrtf over three components | C |
| 0x700103e140 | validates float pair then returns 0x10e sentinel | I |
| 0x700103e1a4 | queries state 0x13 then walks pointer at x19+0 | I |
| 0x700103e270 | queries state 0x13 then walks pointers, compares result | I |
| 0x700103e350 | forwards to f_7000dcfcd4 then tail-calls f_7000dd061c | I |
| 0x700103e374 | gets object, calls f_7000e41810 with 1, forwards to f_7000dd061c | I |
| 0x700103e3e8 | when f_70010377e0 returns 1, compares f_700185bb90 with 0x11 | I |
| 0x700103e43c | combines bytes +0x400 and +0x418 with +0x23 and +0x24 flag | I |
| 0x700103e47c | gates on flag +0x428 then calls f_70007679b4 with 1 or 2 | I |
| 0x700103e4cc | clamps x1 into 0..7 | I |
| 0x700103e4f4 | reads attribute 0x1b through f_700183eafc after f_700183ac90 | I |
| 0x700103e56c | on state 1 reads attribute 0x1b and bounds result | I |
| 0x700103e600 | on flag +0x42a queries state 0x13, returns larger value | I |
| 0x700103e698 | on flag +0x42a walks state 0x13 table, returns stored value | I |
| 0x700103e828 | returns min(x1,0x65) unless flag +0x428 exceeds it | I |
| 0x700103e850 | on flag +0x42a reads attribute after state 0x13 query | I |
| 0x700103e8f8 | on flag +0x42a returns 0 or a state-derived value | I |
| 0x700103e9a4 | on flag +0x42a walks state 0x13 tables, returns bool | I |
| 0x700103ebdc | on flag +0x42a returns 0 or computed 16-bit value | I |
| 0x700103ed98 | on flag +0x42a returns equality test of state value | I |
| 0x700103ef58 | on flag +0x42a dispatches attribute reads, returns 0xf default | I |
| 0x700103f218 | jump table on x1+1, returns min(LD32[+0x11a0], 5) | I |
| 0x700103f2a0 | calls f_7001678648 then compares LD32[+0x8] with 0x13 | I |
| 0x700103f2c4 | virtual call slot +0xc0, maps result with 0x60b7 fallback | I |
| 0x700103f34c | reads bytes +0x490 and +0x491, returns 1 or +0x491 | I |
| 0x700103f37c | state-1 path calls f_700074bad0 and f_70008e0510, f_70008e1848 | I |
| 0x700103f420 | state query then f_7000745e70 and f_70007464c8 chain | I |
| 0x700103f488 | queries state 0x13, returns 0 unless byte 6, uses f_70010377e0 | I |
| 0x700103f568 | returns min(LD32[+0x32c], 0x11) | I |
| 0x700103f57c | returns min(x1, 0x11) | I |
| 0x700103f590 | virtual call slot +0xc0 then maps result to a category | I |
| 0x700103f6d8 | virtual call slot +0x30, then f_700181a6bc on object+0x998 | I |
| 0x700103f70c | reads field at +0x998, then attribute 0x3b via f_700183bb94 | I |
| 0x700103f754 | virtual +0x30 then attribute compare at +0x998, returns 0 or 1 | I |
| 0x700103f808 | reads attribute 0x3b, tests 0x59 and 0x31 ranges | I |
| 0x700103f8a8 | reads byte +0xa of attribute object, maps via 0x59/0x31 to 3/4 | I |
| 0x700103f928 | reads attribute object, returns bool from 0x31 threshold | I |
| 0x700103fa00 | calls f_7001868fd4 then compares float result with 0.5 | I |
| 0x700103faac | reads attribute, maps result via 0x5a to 4 or 5 | I |
| 0x700103fb38 | reads attribute 8, maps via 0x59/0x13 to 1 or 2 | I |
| 0x700103fc00 | reads attribute 0, returns bool beyond 0x31 | I |
| 0x700103fc88 | returns 1 when x1 equals 2 | I |
| 0x700103fc94 | clamps x1 into 0..2 | I |
| 0x700103fcb0 | clamps x1 into 0..0xb | I |
| 0x700103fccc | clamps x1 into 0..2 | I |
| 0x700103fce8 | clamps x1 into 0..6 | I |
| 0x700103fd04 | clamps x1 into 0..6 | I |
| 0x700103fd20 | clamps x1 into 0..6 | I |
| 0x700103fd3c | clamps x1 into 0..0x45 | I |
| 0x700103fd58 | clamps x1 into 0..6 | I |
| 0x700103fd74 | clamps x1 into 0..0x19 | I |
| 0x700103fd90 | clamps x1 into 0..0xb | I |
| 0x700103fdac | gates flags +0x428 and +0x42a then queries table +0xda8 | I |
| 0x700103fe54 | adds x2 to +0x1670 or +0x1674 by field +0x68, clamps 0xb | I |
| 0x700103fe8c | clamps LD32[+0x3f0] to 1..0xd | I |
| 0x700103feb8 | looks up slot at +0xda0 and reads attribute after f_700181c83c | I |
| 0x700103ff94 | reads attribute 0x1b, returns whether value positive | I |
| 0x700103ffe4 | returns min(x1, 6) | I |
| 0x700103fff4 | returns min(x1, 6) | I |

</details>
<details>
<summary>0x7001040000 – 0x700107ffff · 503 functions</summary>

| Address | Role | Tag |
|---|---|---|
| 0x7001040004 | maps x1 through 1, 2, 3 cases to 0..3 | I |
| 0x7001040028 | virtual call slot +0x138 with 3, then 0x2d compare | I |
| 0x700104013c | validates x1 in 1..3 then virtual call and 0x2d compare | I |
| 0x7001040230 | looks up slot +0xda0, virtual call, compares with 0x2d | I |
| 0x70010402fc | reads attribute 0xc, returns bool vs 0x5e and 0x2c | I |
| 0x70010403f0 | reads attribute 5 and returns 5 as fallback | I |
| 0x70010404cc | reads attribute 0, returns bool vs 0x5e and 0x31 | I |
| 0x7001040570 | walks +0xda0 slot table, derives an attribute-based result | I |
| 0x700104094c | returns 2 when x1 above 0x17, else calls f_7001868fd4 | I |
| 0x70010409e8 | clamps x1 into 0..0xa | I |
| 0x7001040a04 | compares f_700185a230 output with 0.2 | I |
| 0x7001040a60 | multiplies f_700185a230 result by constant, returns int | I |
| 0x7001040ad8 | compares f_700185a230 output with 0.5 and 0.225, returns 2 | I |
| 0x7001040e1c | compares f_700185a230 output with 0.5, returns 2 | I |
| 0x7001041178 | compares f_700185a230 output with 0.4, returns 4 | I |
| 0x7001041214 | compares f_700185a230 output with 0.7 and 0.5 | I |
| 0x7001041270 | compares f_700185a230 output with 0.4, returns 2 | I |
| 0x700104139c | compares f_700185a230 output with 0.4, returns 0 | I |
| 0x700104146c | compares f_700185a230 output with 0.4, returns 0 | I |
| 0x700104153c | maps x1 via 0x63, 0x31, 0x1d thresholds to 0..4 | I |
| 0x7001041588 | maps x1 via 0x82, 0x78, 0x59 thresholds to 0..6 | I |
| 0x70010415f0 | returns min(x1,0x65) unless flag +0x428 set | I |
| 0x7001041610 | maps x1 via 0x59 and 0x4f thresholds to 1..9 | I |
| 0x70010416bc | clamps x1 to 0xc8, zero when flag +0x428 clear | I |
| 0x70010416e4 | classifies x1 with 0x38/0x3a and x1-4 range, flag gated | I |
| 0x7001041710 | maps x1 via 0, 4, 9 thresholds to 0..3 | I |
| 0x7001041748 | on flag +0x428 queries state 0x13, calls f_7000767580 and f_7000dd68d4 | I |
| 0x700104186c | wraps f_7001041748 behind state 0x13 check, returns 0 or 1 | I |
| 0x7001041908 | on flag +0x428 queries state 0x13 then f_7000767580 path | I |
| 0x7001041a10 | wraps f_7001041908 behind a state query, returns value | I |
| 0x7001041ac0 | returns min(x1, 0x12) | I |
| 0x7001041ad0 | returns min(x1, 0xa) | I |
| 0x7001041ae0 | virtual +0x30 then tests high bits at +0x998 | I |
| 0x7001041b6c | calls f_70002845bc then f_700027c760, returns bit 0 | I |
| 0x7001041b90 | tests field +0x8c equals -2 and +0x194 equals 1 | I |
| 0x7001041be4 | checks field +0x68, calls f_7000d1cd98 then slot-table lookups | I |
| 0x7001041cf0 | when +0x68 is zero, calls f_70017651d0 and reads byte +0x16 | I |
| 0x7001041d2c | reads 2-bit field at ptr+0x70, returns whether it is 1 | I |
| 0x7001041d7c | returns min(x1, 0x65) | I |
| 0x7001041d8c | clamps x1 into 0..9 | I |
| 0x7001041da8 | clamps x1 into 0..5 through f_7000dcfcd4 result | I |
| 0x7001041e14 | maps x1 via 0x14 and 0xa thresholds to 0..2 | I |
| 0x7001041e90 | returns min(x1, 0xb) | I |
| 0x7001041ea0 | clamps x1 into 0..2 | I |
| 0x7001041ebc | walks records at +0x718 and calls f_70013f0574 | I |
| 0x70010420a8 | checks bytes +0x2 and +0x3 then compares float at x1+0x38 | I |
| 0x70010420f0 | calls f_70013f0574 over an x1-indexed vector table | I |
| 0x7001042228 | slot-table lookup at +0xda0 then f_70006aba2c and f_70006abb94 | I |
| 0x7001042328 | same slot-table walk keyed by index 9 | I |
| 0x7001042428 | clamps x1 into 0..3 | I |
| 0x7001042444 | dispatches on x1 values 1..3 calling f_7001042328 | I |
| 0x7001042510 | queries state 4 and compares with LD32[+0x2f4] | I |
| 0x7001042540 | queries state 4, returns (byte-1) bounded by 9 | I |
| 0x700104256c | clamps x1 into 0..7 | I |
| 0x7001042588 | increments +0x1670/+0x1674 by x2 unless x1 equals 1 | I |
| 0x70010425d8 | gates flag +0x428, queries state, calls f_7000767844 | I |
| 0x70010426a4 | small x1 and flag +0x428 then f_700185d9b0 after slot lookup | I |
| 0x7001042750 | slot lookup +0xda0 then f_700185d9b0 with out params | I |
| 0x70010427d4 | gates flag +0x428 then calls f_7000767094, sign-adjusts result | I |
| 0x700104282c | virtual call slot +0xf8 with argument 1 | I |
| 0x70010428dc | guards on flag +0x428, looks up entry from table +0xda0 | I |
| 0x7001042970 | negates 16-bit result of +0x998 lookup | I |
| 0x7001042a10 | resolves id via f_7001824b74 then five init helpers | I |
| 0x7001042aac | rounds float then tests 500 and 414 bounds | I |
| 0x7001042b78 | bounded index at most 8 accessor calling five helpers | I |
| 0x7001042c48 | same at most 8 accessor with longer per-entry work | I |
| 0x7001042e64 | tests entry in 8-slot pointer array, returns bool | I |
| 0x7001042eb0 | passes 0,1,2 list to f_7001a50134, returns flag | I |
| 0x7001042ee0 | switch on (x0-1) at most 5 then tail-calls f_70003e92f4 | I |
| 0x70010430e8 | sign-extends 16-bit result, compares with 2000 | I |
| 0x7001043114 | returns x1 when at most 3, else x8 | I |
| 0x7001043124 | reads int at +0x698 indexed by query result | I |
| 0x7001043168 | stores value at +0x250 when at most 99 | I |
| 0x7001043184 | returns x1 when at most 4, else zero | I |
| 0x7001043190 | null-checked field read, result capped at 6 | I |
| 0x7001043218 | maps f_7000e4ab68 result to 6 or value+1 | I |
| 0x7001043250 | counts then sorts record array with qsort | C |
| 0x700104367c | bounded (x3 at most 1) accessor using flag +0x428 | I |
| 0x7001043734 | bounded accessor, +0xda0 lookup then f_7000674870 | I |
| 0x70010437ec | selects x1-1, x1 or x1+8 by range | I |
| 0x7001043814 | maps difference x2-x1 to codes 20 to 23 | I |
| 0x7001043850 | bit test then slot-10 query f_70006e8350 | I |
| 0x70010438a4 | slot-10 query f_70006e84b0 scaled by 0.1 | I |
| 0x7001043a54 | slot-10 query builds packed constant | I |
| 0x7001043cb8 | reads byte from slot-10 query, compares 11 | I |
| 0x7001043d10 | slot-10 query f_70006e60b0, byte vs 11 | I |
| 0x7001043d88 | slot-10 f_70006e85f8 query, float result | I |
| 0x7001043e54 | slot-10 f_70006e6270 query, byte vs 11 | I |
| 0x7001043eac | slot-10 f_70006e4a40 query, byte vs 11 | I |
| 0x7001043f24 | slot-10 f_70006e8408 query, float result | I |
| 0x7001044010 | flag +0x428 guarded walk of record array | I |
| 0x7001044140 | same guarded array walk, larger stack frame | I |
| 0x70010442a0 | +0xda0 lookup then byte +0x47, default 0xffff | I |
| 0x7001044368 | same +0xda0 and +0x47 lookup defaulting 0xffff | I |
| 0x7001044430 | same +0xda0 and +0x47 lookup defaulting 0xffff | I |
| 0x70010444f8 | +0xda0 lookup then two helper calls | I |
| 0x7001044594 | +0xda0 lookup, single helper f_7000ddab9c | I |
| 0x7001044624 | same +0xda0 lookup with f_7000dcfcd4 | I |
| 0x70010446b4 | large per-player routine, out-param via x29-4 | I |
| 0x7001044bd4 | range ladder on id returning small code | I |
| 0x7001044e6c | +0x998 and +0x50 container walk, five helpers | I |
| 0x7001045080 | queries id 19 and branches on value 6 | I |
| 0x7001045170 | guarded (flag +0x428) builder f_700182e2f4 | I |
| 0x70010454ec | walks vtable slot +0x30 of resolved object | I |
| 0x70010455cc | queries id 4 then virtual dispatch slot +0xc0 | I |
| 0x7001045668 | guarded predicate over f_7001853010 | I |
| 0x700104570c | forwards two args to f_700076edf0, masks bit0 | I |
| 0x700104572c | null-guarded f_7000ddd68c call returning bit | I |
| 0x7001045758 | default-1 query, result+2 capped at 5 | I |
| 0x7001045794 | guarded byte getter chaining two helpers | I |
| 0x70010457cc | reads id at +0x6a0 then +0x50 container | I |
| 0x700104586c | +0xda0 container walk through four helpers | I |
| 0x7001045e00 | walks x3 list calling six container helpers | I |
| 0x70010462b4 | compares field +0x4bc with argument | I |
| 0x70010462e0 | allocates 0x800-byte buffer, converts, frees | C |
| 0x7001046420 | null-guarded two-call query of f_700074244c | I |
| 0x7001046480 | returns min(x1, 21) | I |
| 0x7001046490 | returns min(x1, 16) | I |
| 0x70010464a0 | returns min(x1, 30) | I |
| 0x70010464b0 | validates object then queries f_7001844d48 twice | I |
| 0x7001046610 | builds array then sorts it with qsort | C |
| 0x7001046a40 | +0xda0 container walk querying slot via f_70006e6270 | I |
| 0x7001046ecc | reads byte +0x486 then +0x143e offset table | I |
| 0x7001047234 | maps f_7000e43d54 result 0..1 to boolean | I |
| 0x700104725c | compares counters +0x730 and +0x710 when state not 2 | I |
| 0x70010472c8 | bounded (x2 at most 9) query reading byte +0xa2 | I |
| 0x7001047344 | checks list length at +0x8 against 9 | I |
| 0x7001047468 | returns min(x1, 7) | I |
| 0x7001047478 | converts id through three f_7000d1 help | I |
| 0x7001047800 | reads int at +0x9e0, forwards to f_70001e23d8 | I |
| 0x70010478d4 | indexes pointer array then reads float at +0x30 | I |
| 0x7001047a2c | indexes pointer array then reads int at +0x18 | I |
| 0x7001047a9c | +0x998 lookup then tail f_700184b840 with 11 | I |
| 0x7001047ad0 | iterates +0xda8 list calling six helpers | I |
| 0x7001047c00 | builds vector with operator new, tail f_7001047fdc | C |
| 0x7001047fdc | queries +0x3b8 with key 50, defaults 5 | I |
| 0x7001048038 | compares counters +0x234 and +0x118 | I |
| 0x7001048050 | compares +0x2f4 with query f_700076ed30 | I |
| 0x7001048088 | mode-5 query, converts float with 11.0 | I |
| 0x70010480d0 | mode-9 query, converts float with 13.0 | I |
| 0x7001048118 | mode-0 query, converts float with 16.0 | I |
| 0x7001048160 | zeroes field then three-call id conversion | I |
| 0x7001048310 | tests counters +0x574 and +0x578, returns 3 | I |
| 0x700104835c | flag +0x428 guard, tail f_7001812590 with 0xffff | I |
| 0x7001048390 | flags guard, call chain through f_700180ef20 | I |
| 0x7001048514 | queries id 19, dispatches unless value 8 | I |
| 0x70010485b4 | reads flag bit 7 of +0x25 in object | I |
| 0x700104863c | validates pointer at +0xf10 then two queries | I |
| 0x70010486a8 | computes float from +0x35a0 field, returns 86 | I |
| 0x70010487e4 | tests flags +0x428 and +0x42a, calls f_7001835570 | I |
| 0x70010488c8 | same two-flag test with negated result | I |
| 0x70010489cc | returns x1 when at most 9, else x8 | I |
| 0x70010489dc | maps value through 99 and 89 thresholds | I |
| 0x7001048a88 | returns 0.332 or 0.664 by compare at +0x18 | I |
| 0x7001048ad8 | returns x1 when at most 7, else x8 | I |
| 0x7001048ae8 | adds list count, caps result at 10 | I |
| 0x7001048b2c | resolves object via f_70000aa160 then +0x998 | I |
| 0x7001048cb8 | queries id 19, compares 6, two helpers | I |
| 0x7001048e40 | reads nested +0x168 and +0x10c, clamps index | I |
| 0x7001048e88 | resolves game object then reads byte +0xa0 | I |
| 0x7001048fdc | predicate chain over four helpers, returns 1 | I |
| 0x700104909c | tests +0x68 then walks container with helpers | I |
| 0x7001049310 | maps value through 165 and 150 thresholds | I |
| 0x70010493dc | bounded (at most 8) virtual dispatch slot +0x208 | I |
| 0x7001049494 | combines queries 1 and 2, compares 2 | I |
| 0x70010495c0 | indexes 0x2d8-stride array, compares +0xdd0 | I |
| 0x7001049684 | resolves object then calls f_700143bf44 with 0xc371 | I |
| 0x70010497e8 | compares float result with 0, returns 10 | I |
| 0x7001049900 | reads object at +0x660, four subsystem calls | I |
| 0x70010499bc | reads count at +0x50 with key 7, caps 5 | I |
| 0x70010499fc | guarded query, mode 17 or 28 by bit | I |
| 0x7001049b20 | maps small integer ladder to 10 or 11 | I |
| 0x7001049bbc | maps value 1 to 4 to code 1, 3 or 4 | I |
| 0x7001049c00 | returns x1 or x1-1 for values up to 8 | I |
| 0x7001049c14 | large switch (x3 at most 6) driven by f_70006b56c0 | I |
| 0x700104a510 | parses text with atoi, writes two out-params | C |
| 0x700104a6ec | extracts 9-bit field +0x74, tests 150 | I |
| 0x700104a730 | reads pointer at +0x1118, uses constant 0x10b0 | I |
| 0x700104a970 | guarded id-19 query with four helpers | I |
| 0x700104aab0 | guarded id-19 walk through f_70018263f8 | I |
| 0x700104abdc | tests pointer at +0xfd0 for null | I |
| 0x700104abf4 | returns bit0 of f_700066c4f0 | I |
| 0x700104ac0c | bounded guarded query returning 3 or 4 | I |
| 0x700104aca8 | queries mode then walks +0x350 list | I |
| 0x700104b154 | reads int pair +0x544 and +0x54c after validations | I |
| 0x700104b228 | maps value through 105, 99 and 69 thresholds | I |
| 0x700104b2a4 | queries +0x18 array, returns 8 when empty | I |
| 0x700104b3a0 | same +0x18 query, returns 4 when count at most 1 | I |
| 0x700104b430 | reads record at +0x30, three list helpers | I |
| 0x700104b550 | same +0x30 record walk with five helpers | I |
| 0x700104b6c0 | returns x1 capped at 11 when flag set | I |
| 0x700104b6d8 | guarded slot-5 query returning byte or 11 | I |
| 0x700104b754 | guarded slot-5 query via f_70006e4f80 | I |
| 0x700104b79c | same slot-5 query defaulting to 11 | I |
| 0x700104b818 | two slot-5 queries returning 12 on match | I |
| 0x700104b8b8 | slot-10 queries returning 12 when greater | I |
| 0x700104b954 | slot-5 query via f_70006e5140 | I |
| 0x700104b9a0 | slot-10 query via f_70006e5140 | I |
| 0x700104b9e8 | slot-10 query via f_70006e4810 | I |
| 0x700104ba34 | tests mode bit 16 via f_70006e1ae0 | I |
| 0x700104ba60 | tests mode bit 4 via f_70006e1ae0 | I |
| 0x700104ba8c | tests mode bit 17 via f_70006e1ae0 | I |
| 0x700104babc | tests mode bit 11 via f_70006e1ae0 | I |
| 0x700104baec | tests mode bit 3 via f_70006e1ae0 | I |
| 0x700104bb18 | tests mode bit 6 via f_70006e1ae0 | I |
| 0x700104bb44 | tests mode bit 2 via f_70006e1ae0 | I |
| 0x700104bb70 | tests mode bit 0 via f_70006e1ae0 | I |
| 0x700104bb9c | tests mode bit 12 via f_70006e1ae0 | I |
| 0x700104bbc8 | tests mode bit 15 via f_70006e1ae0 | I |
| 0x700104bbf4 | tests mode bit 10 via f_70006e1ae0 | I |
| 0x700104bc24 | tests mode bit 7 via f_70006e1ae0 | I |
| 0x700104bc50 | tests mode bit 1 via f_70006e1ae0 | I |
| 0x700104bc7c | tests mode bit 9 via f_70006e1ae0 | I |
| 0x700104bcac | tests mode bit 18 via f_70006e1ae0 | I |
| 0x700104bcdc | tests mode bit 5 via f_70006e1ae0 | I |
| 0x700104bd0c | computes x1+2x2+3x3+4x4 clamped to 10 | I |
| 0x700104bd38 | returns min(x1, 10) with floor 0 | I |
| 0x700104bd54 | returns min(x1, 11) with floor 0 | I |
| 0x700104bd70 | walks +0x900 list while +0x2f4 set | I |
| 0x700104be24 | computes float from +0x28 and +0x30, caps 70 | I |
| 0x700104bef4 | maps values 8 to 13 to codes 0, 8-10 | I |
| 0x700104bf20 | two predicate guards then four subsystem calls | I |
| 0x700104bfe4 | large guarded builder using 0xffff sentinel | I |
| 0x700104ccf0 | computes element index from pointer difference | I |
| 0x700104d0a0 | compares two float fields, stores winner at +0x4 | I |
| 0x700104d218 | initialises +0x5238 sub-object then tail f_700104d2ec | I |
| 0x700104d2ec | resets +0x50e0 and +0x54e4 state, ends in memset | C |
| 0x700104da1c | vtable slot 0: stores vtable pointer, resets +0x5700 | I |
| 0x700104dbe8 | updates +0x2cd8 state with two helpers | I |
| 0x700104f15c | guarded (+0x511a) cleanup tail-calling f_70003e83fc | I |
| 0x7001050000 | clears +0x60 field after call f_70003eb818 | I |
| 0x7001050200 | virtual dispatch via +0xc8 on +0x5135 object | I |
| 0x7001050780 | initialises +0x50ec sub-object, calls state predicate | I |
| 0x7001050a3c | large update of +0x50d0 block, sets byte +0x5f | I |
| 0x7001052040 | reads flag +0x64 of +0x50b4 sub-object | I |
| 0x7001052094 | reads +0x511a flag, sets byte +0x513c | I |
| 0x700105216c | copies model type from +0x310 to byte +0x51 | I |
| 0x70010521c8 | updates state block +0x5118 with six helpers | I |
| 0x700105271c | guarded +0x511a block calling four dda helpers | I |
| 0x7001052dd4 | guarded +0x511a sequence plus f_70003d6ca0 | I |
| 0x7001053064 | guarded switch on byte value 1 to 5 | I |
| 0x7001053150 | compares argument 0x23b and range 0xcb000 | I |
| 0x70010531d4 | copies two ints into +0x90 and +0x94 of +0x5118 | I |
| 0x7001053330 | compares codes 0x166 and 0x164 against +0x5118 | I |
| 0x70010534d4 | clears byte +0x5153 when code is 11 | I |
| 0x7001053f88 | stores pointer at +0x50ec, clears byte +0x3b | I |
| 0x7001054b78 | guarded +0x511a update calling five helpers | I |
| 0x7001054d7c | guarded update of +0x50d0 block, flag +0x48 | I |
| 0x7001055d14 | virtual dispatch via +0xf0 then five helpers | I |
| 0x700105639c | uses index at +0x700 and flag +0x42 | I |
| 0x7001056528 | guarded (+0x34) update clearing +0x708 | I |
| 0x70010567f8 | increments counter +0x51bc when code is 8 | I |
| 0x7001056818 | resets +0x51d0, dispatches code 5 to 40 | I |
| 0x700105703c | issues manual playback stop after logging | C |
| 0x70010571f8 | guarded +0x511a branch calling f_70003d83f8 with 13 | I |
| 0x70010572a4 | sets flags +0x68 and +0x1c on +0x50d0 block | I |
| 0x7001057970 | two byte guards then call chain carrying 0x14 | I |
| 0x7001057a24 | reads pointer at +0x5742 and scales by 0.5 | I |
| 0x7001057b10 | handles event index 6, flag +0x1a of +0x5118 | I |
| 0x7001058070 | copies int argument into field +0x5750 | I |
| 0x7001058080 | gates on byte +0x512d then runs 423-op update | I |
| 0x70010587e8 | sets byte +0x5137, tests +0x5119, calls f_70003d83f8 | I |
| 0x70010589d4 | copies dword +0xc to +0x5214, tails f_700105f7a4 | I |
| 0x70010589f0 | virtual call through slot +0xf8, tests low bit | I |
| 0x7001058a54 | tests flags +0x511a and +0x512e then calls three helpers | I |
| 0x7001058b14 | if flag +0x511a set, runs 156-op audio update | I |
| 0x7001058dd8 | stores dword at +0x5218 and clears +0x5794 | I |
| 0x7001058e30 | forwards dword at +0x4, tails f_700105e4f0 | I |
| 0x7001058e3c | sets byte +0x5175 when field +0x4 is not 4 | I |
| 0x7001058f20 | copies input dword to +0x51d4 then 267-op update | I |
| 0x70010593bc | state-machine step on +0x5118 context, 427 ops | I |
| 0x7001059b4c | range-checks input (0x88 to 0x145) then dispatches | I |
| 0x7001059e40 | calls f_7000dcd510 then zeroes dword at +0x577c | I |
| 0x7001059e7c | compares request code 0x8b then handles audio event | I |
| 0x700105a1f4 | request code 0xdd branch, stores pointer at +0x58 | I |
| 0x700105a36c | if +0x5118 flag set, runs 132-op camera update | I |
| 0x700105a5b0 | tails f_700105e78c or f_700105e9c8 on flag +0x513d | I |
| 0x700105a608 | switch on x0 minus 0x263, 11 cases | I |
| 0x700105ad1c | checks flags at +0x511a then 102-op handler | I |
| 0x700105af0c | if +0x511a set, builds stack args, calls helpers | I |
| 0x700105b1d8 | event 0x10e handler logging manual fade to STATE_WAITIN | C |
| 0x700105b2e8 | half-inning handler calling f_700105c45c | C |
| 0x700105b3d4 | when event 0x10e and field 0xb6, calls f_70003d83f8 | I |
| 0x700105b438 | builds stack request struct, calls f_70003d83f8 | I |
| 0x700105b520 | reads float at +0x90 and compares with 0.75 | I |
| 0x700105b65c | gated on +0x5118, then 152-line audio node update | I |
| 0x700105b88c | gated by bytes +0x10/+0x11, stores dwords at +0x5200/+0x51fc | I |
| 0x700105b8d4 | SCREAM audio voice update, vtable slot 4 | C |
| 0x700105c398 | 38 callers; with +0x5118 set walks list at +0x48f0 | I |
| 0x700105cc10 | post-pitch cue handler reading +0x5135, 181 ops | I |
| 0x700105cf80 | predicate: queries id 0x13 and returns boolean | I |
| 0x700105d0bc | builds request struct with count 0x3a, issues query | I |
| 0x700105d290 | if +0x511a set, issues 0x21-count audio request | I |
| 0x700105d450 | rewrites +0x50ec block header then 349-op update | I |
| 0x700105da2c | calls virtual slot +0x30 then 379-op crowd update | I |
| 0x700105e068 | queries object at +0xda0 with fields +0x44/+0x40 | I |
| 0x700105e0d0 | reads +0x728 object, tests sign of +0xa8 | I |
| 0x700105e200 | audio event at +0x513b, 167-op handler | I |
| 0x700105e4f0 | tests byte +0x514a then 147-op handler | I |
| 0x700105e78c | builds 0x1800000008 stack arg and calls sound helpers | I |
| 0x700105e9c8 | starts 4-voice sequence on +0x5118, 259 ops | I |
| 0x700105ee70 | if +0x5145 set builds state machine, tails f_70003d4044 | I |
| 0x700105f7a4 | selects voice for position and logs the choice | C |
| 0x700105f9ac | index check x1<=8 then voice lookup and dispatch | I |
| 0x700105fbc8 | checks +0x5130 flag then 138-op crowd audio path | I |
| 0x700105fe50 | two-gate handler on +0x511a and +0x5128 | I |
| 0x7001060008 | if +0x5118 set, reads byte +0x5135, plays cue 0x2a | I |
| 0x7001060170 | builds 0x1200000004 request and calls sound helpers | I |
| 0x7001060314 | reads field +0x51cc and dispatches to f_700105e200 | I |
| 0x70010604e8 | reads dword +0x5204, if above 1 queries +0xda0 | I |
| 0x70010605b4 | builds 0x100000002e request and plays sound event | I |
| 0x70010607ac | issues 0xc0000000e request to audio subsystem | I |
| 0x70010608c8 | builds 0x120000001e request using base +0x5258 | I |
| 0x70010609dc | issues 0xe00000013 request and updates crowd voice | I |
| 0x7001060b3c | prepitch state machine testing floats +0x57c4 and +0x57d4 | I |
| 0x7001061a50 | builds 0x30-count arg block, stores dword at +0x5135 | I |
| 0x7001061bf0 | builds 0x1200000032 request and calls f_700105c398 | I |
| 0x7001061d48 | flag +0x513f gate then small handler | I |
| 0x7001061e3c | checks +0x5119, calls f_7000dd5858, tails stop helper | I |
| 0x7001062014 | reads flag +0x5143 then compares field +0x8 | I |
| 0x7001062084 | switch on sound id 0 to 3, plays std sfx from table | I |
| 0x70010621b8 | resolves +0x100d88 sound object then 723-op handler | I |
| 0x7001062ddc | encouragement cue handler writing dword +0x14, 540 ops | I |
| 0x7001063638 | 1815-op encouragement handler gated on byte +0x5119 | I |
| 0x7001065570 | online texture loader setup: copies names, logs file count | C |
| 0x70010668c8 | loader type 3 branch reads +0x838 handle, 462 ops | I |
| 0x7001067094 | when byte +0x9 is 1 sets +0x516c, writes -1.0f at +0x3144 | I |
| 0x7001067134 | returns byte +0x516c when type is 0x30, else 1 | I |
| 0x7001067160 | reads loader field +0x34, writes +0x5120 table, returns 1 | I |
| 0x700106725c | destructor: calls f_70003d4138 then frees object | I |
| 0x7001067280 | destructor: calls f_70003d4138 then frees object | I |
| 0x70010672a4 | destructor: calls f_70003d4138 then frees object | I |
| 0x70010672c8 | destructor: calls f_70003d4138 then frees object | I |
| 0x70010672ec | destructor: calls f_70003d4138 then frees object | I |
| 0x7001067310 | destructor: calls f_70003d4138 then frees object | I |
| 0x7001067334 | GameMusic constructor: installs vtable at +0x68, sets names | C |
| 0x7001067440 | releases child at +0x8, clears +0x20, tails f_70005e6830 | I |
| 0x70010674f8 | if +0xe flag set, runs 227-op teardown transition | I |
| 0x7001067a74 | manual stop: issues fade and stop requests | C |
| 0x7001067c78 | compares child state 0x23 then writes state 6 | I |
| 0x7001068d8c | when state 6 and +0xc non-zero, calls f_70003de770 | I |
| 0x7001068de0 | state 0x39 branch then virtual dispatch | I |
| 0x7001069138 | maps codes 0x258/0x25a/0x25c to 7, tails f_70003d22b0 | I |
| 0x70010691c4 | resets flags +0x54/+0x56 and calls f_700106ba18 | I |
| 0x70010692f8 | clears child state, compares +0xc80 and +0xc88 pointers | I |
| 0x700106954c | sets state 9 and calls f_70003d22b0 with 0.5f | I |
| 0x70010696e8 | when child state zero, calls f_70003d22b0 with 3.0f | I |
| 0x7001069744 | guarded by f_70000aa500, tails f_700106c1c8 | I |
| 0x70010698d0 | sets flags +0x50/+0x54, reads +0xa8, virtual dispatch | I |
| 0x7001069e78 | queries virtual slot +0xf8 then tails f_70003d22b0 | I |
| 0x7001069fcc | if code is 0xc or 0xb calls f_700106ba18, sets +0x4 | I |
| 0x700106a07c | resets +0x4 and on state 3 issues fade | C |
| 0x700106a0cc | clears flags +0x50/+0x54/+0x56 then dispatches on state 6 | I |
| 0x700106a334 | sets byte +0x58 and tails f_70003d22b0 | I |
| 0x700106a3b0 | sets +0x5b and runs 167-op music transition | I |
| 0x700106a678 | copies byte at +0x45 to +0x5c | I |
| 0x700106a684 | clears dword +0x4c and calls f_7000dd68d4 | I |
| 0x700106a6f4 | state-gated handler calling f_7000dd68d4 and camera lookups | I |
| 0x700106a80c | switch on code minus 5, 36 cases via byte table | I |
| 0x700106a910 | sets dword +0x64 to -1 then runs 58-op handler | I |
| 0x700106aa28 | sets +0x57 and tails f_70003d22b0 with 2.0f | I |
| 0x700106aa4c | event filter 0x167/0x2a6/0x1b9 then virtual dispatch | I |
| 0x700106ac0c | state 7 early-out else 116-op handler | I |
| 0x700106ae50 | when state 4 and query clear, tails f_70003d2734 | I |
| 0x700106aee0 | compares +0xb0 with request field, sets +0x60 | I |
| 0x700106b290 | announcer sequencer step calling f_70003e1fcc, 397 ops | I |
| 0x700106ba18 | presentation music step reading +0x698 node, 361 ops | I |
| 0x700106bfc4 | returns whether field +0x1c4 equals 0x2743 | I |
| 0x700106bff0 | returns field +0x8 of object reached at +0xfd0 | I |
| 0x700106c040 | calls virtual +0xc8 then queries +0x998 subsystem | I |
| 0x700106c1c8 | anthem driver: virtual +0xc8 gate then f_7001071230 | I |
| 0x700106c63c | calls virtual +0xf8 with 1 and stores result | I |
| 0x700106c6c0 | anthem stop: builds 0xc00000022 request, 543 ops | I |
| 0x700106cfa0 | destructor: calls f_70003d4138 then frees object | I |
| 0x700106d278 | event codes 0x121/0x13e dispatch into 1365-op handler | I |
| 0x700106e7e4 | reads +0x798 node flags +0x59 and +0x4a0 | I |
| 0x700106ea54 | calls virtual +0x80 on +0xb40 object, 340 ops | I |
| 0x700106f044 | on +0x1c zero, dispatches task id +0x18 via f_7000e23cec | I |
| 0x700106f250 | sets state +0x1c to 6 and checks +0x100d88 | I |
| 0x700106f340 | sets state 6, reads byte +0x34, runs task handler | I |
| 0x700106f480 | tests float +0x8 above zero then calls f_70008898c4 | I |
| 0x700106f598 | when +0x398 equals 1, updates +0x778 node | I |
| 0x700106f670 | task dispatch with predicates via f_7000a8325c | I |
| 0x700106f7b0 | reads +0x6b8 list, 168-op selection | I |
| 0x700106faac | clears +0x29 and queries +0x818 object with index +0x120 | I |
| 0x700106fd4c | reads byte +0x134 via +0x818 and stores state | I |
| 0x700106fe40 | if child flags +0x21 or +0x23, advances state | I |
| 0x700106ff28 | queries +0x678 node and stores new state at +0x1c | I |
| 0x70010700a8 | reads +0x708 node and tests two predicates | I |
| 0x70010701f0 | if count below 2 and +0xad0 set, clears +0x36 | I |
| 0x70010702a0 | compares +0x698 and +0x128 objects, 121-op handler | I |
| 0x7001070510 | guarded by +0x14c, 260 ops then f_70000e3894 | I |
| 0x7001070970 | queries +0x818 node then 248-op update | I |
| 0x7001070de0 | reads +0xb40 and +0x798 nodes, calls f_7000d84fd8 | I |
| 0x7001071230 | increments counter +0x3c and tests value 2 | I |
| 0x7001071390 | reads index +0x120 and calls f_7000d84f40 on +0x20 | I |
| 0x7001071480 | reads index +0x4c from object, skips when negative | I |
| 0x700107167c | calls virtual +0x160 on +0xab0 object, 132 ops | I |
| 0x70010718dc | predicate chain then frees 0x13-byte temporary | I |
| 0x7001071aa8 | GamePA constructor: vtable plus task objects at +0x5d0 | C |
| 0x7001071af8 | clears +0x558 and sets halfword +0x57c to 0x100 | I |
| 0x7001071c78 | GamePA destructor destroying +0x668 and +0x630 members | I |
| 0x70010722d8 | copies argument block from +8 then compares +0x34 with 1 | I |
| 0x70010723dc | type 0x26 branch queries +0xda0 and returns result | I |
| 0x7001072460 | switch on type 0x1a/0x1b/0x3d then 130-op handler | I |
| 0x70010726d0 | tests two flags then copies +0xc to +0x58c | I |
| 0x7001072d90 | 413-op step ending in virtual +0x30 tail call | I |
| 0x700107342c | clears +0x57c/+0x565 then issues stop request | I |
| 0x70010736bc | sets byte +0x563 for codes 0x25a and 0x25c | I |
| 0x70010736e4 | if byte +0x6 clear and global +0x628 set, zeroes +0x574 | I |
| 0x7001073734 | if global +0x628 set, calls f_7000dcd510 and f_70018c1360, zeroes +0x570 | I |
| 0x7001073784 | clears +0x570, sets +0x584, calls f_70002803f0 | I |
| 0x7001073800 | calls virtual +0xf8 with true then 102-op update | I |
| 0x70010739f8 | queries child state at +0x8 and compares with 0x15 | I |
| 0x7001073a38 | gated on +0x728 state query, 48-op handler | I |
| 0x7001073b40 | checks +0x728 state then calls f_7000dd9d48 | I |
| 0x7001073c80 | checks +0x728 state then updates and returns | I |
| 0x7001073d24 | state-gated handler calling f_7000dd5f90 and f_7000d1fa34 | I |
| 0x7001073f28 | sets +0x5c1 and runs 137-op handler on +0x728 | I |
| 0x700107418c | clears +0x57c then calls f_7001075894 when +0x728 valid | I |
| 0x7001074360 | event 0x167 with +0x24 zero branch, 104 ops | I |
| 0x7001074520 | 852-op handler for events 0x163 and 0x164 | I |
| 0x70010753a4 | gated by sign of +0x5a4 and flag +0x5c0 | I |
| 0x70010756ac | returns random value minus 4 masked for sound id 1 | I |
| 0x70010756f0 | when sound id low byte zero, calls f_7001812590 with 0xffff | I |
| 0x7001075724 | checks id 0x13 equals 6 then walks list at +0x0 | I |
| 0x70010757f0 | state check on +0x728 then f_7000d1fa34 call | I |
| 0x7001075894 | 311-op handler gated on +0x728 state | I |
| 0x7001075da8 | guarded by sign of +0x5a8, calls f_7000dd8b60 | I |
| 0x7001076008 | virtual +0x1c0 then formats +0xa79 and tails f_70018a4748 | I |
| 0x7001076634 | destructor: calls f_70003d4138 then frees object | I |
| 0x7001076658 | destructor: calls f_70003d4138 then frees object | I |
| 0x700107667c | destructor: calls f_70003d4138 then frees object | I |
| 0x70010766a0 | GameUniScorer constructor: vtable from +0xa08, queues 0x73 | C |
| 0x7001076864 | virtual +0xc8 predicate, inverts result, calls f_70002059d0 | I |
| 0x7001076968 | virtual +0xc8 predicate then f_70002059d0 with inverted flag | I |
| 0x7001076a6c | caches virtual method result at +0x3f0 | I |
| 0x7001076aac | virtual +0xc8 predicate with inverted flag then f_7000d1cd98 | I |
| 0x7001076b6c | refreshes cached +0x3f0 from virtual +0x28, else clears | I |
| 0x7001076bd0 | virtual +0xc8 gate then updates dword +0x3f0 | I |
| 0x7001076c44 | on event 0x20, copies dword +0x8 to +0x570 | I |
| 0x7001077aac | UmpireAudio constructor: vtable from +0x208, clears +0x5a8 | C |
| 0x7001077b68 | destroys object at +0x260 and sets byte +0x5a9 | I |
| 0x7001077f54 | queries f_70005398c0 with packed flags, tails f_70003d5970 | I |
| 0x7001078034 | clears fields at +0x5aa through +0x5b1 | I |
| 0x700107804c | stores boolean from f_70005e8998 at +0x5ac | I |
| 0x7001078078 | copies 0x70-byte pitch struct to stack, calls f_7001078d9c | I |
| 0x70010780dc | virtual +0x1c0 then +0x48 dispatch on +0x998 | I |
| 0x700107826c | copies byte +0x45 to +0x5af and vector +0x20 | I |
| 0x7001078324 | maps codes 0x69 and 0x6b to boolean then virtual dispatch | I |
| 0x7001078420 | checks +0x310 equals 0xb and byte +0x331, then virtual +0x48 | I |
| 0x7001078844 | sets +0x5b0 and issues 0x20000000c request | I |
| 0x7001078930 | type 0x65 branch calling f_70013576dc on +0x18 child | I |
| 0x7001078a4c | zeroes 0x70-byte pitch struct and calls f_7001078d9c | I |
| 0x7001078a90 | builds 0x500000004 request, virtual +0x30, 414 ops | I |
| 0x700107925c | installs vtable from +0x2d0 and links self at +0x970 | I |
| 0x70010792a4 | constructor sets vtable and clears global at +0xa08 | I |
| 0x70010792c4 | destructor: calls f_70010792a4 then frees object | I |
| 0x7001079310 | virtual factory allocating with operator new, tails f_7000d55a14 | I |
| 0x7001079a08 | indexes table by pseudo-random product and tails f_7000d558f8 | I |
| 0x7001079a68 | reads int +0xc after f_700181c83c, tails f_7000d558f8 with 0x713c | I |
| 0x7001079af0 | returns early if byte +0x36 set, else tails f_7000d55a14 with 6 | I |
| 0x7001079b6c | runs setup helpers on LD64[+0xff0] object, ends f_7000d558b0 | I |
| 0x7001079c9c | clears two bytes at +0x37 and runs f_7000d1fbac teardown chain | I |
| 0x7001079d4c | compares f_700027c760 result, tails f_7000d558f8 with 0x713c or 0x713d | I |
| 0x7001079d84 | guards on byte +0x36, runs helpers on f_70016703f0 result, tails f_7000d558b0 | I |
| 0x7001079e60 | returns when int +0x120 is zero, else sets x1=0x18 | I |
| 0x7001079ea0 | calls f_7000d55838, f_7000204804, f_7000d1cd98 in turn, tails f_7000d558f8 | I |
| 0x7001079f90 | calls f_700000bbf8 on +0xff0 owner, tails f_7000d55838 | I |
| 0x7001079fc8 | guards on byte +0x37, walks vtable +0xb8, tails f_70005e6830 | I |
| 0x700107a428 | state handler: probes f_70010a5544, runs helpers, tails f_70005e69d0 with 0x266 | I |
| 0x700107ab70 | indexes array +0x1808 stride 0xc00, copies byte +0x5d to +0x27 | I |
| 0x700107b0e0 | probes four global getters, initialises local pointer, tail free path | C |
| 0x700107b3c4 | stores f_7000d6b574 result plus 0xe58 at +0x0, tails f_7000d6b658 | I |
| 0x700107b3f8 | vtable slot 1 destructor: calls f_700107b3f4 then frees object | C |
| 0x700107b41c | allocates 0xaa0 bytes, builds f_700107b598 helper, tails f_7000d1d484 | C |
| 0x700107b598 | installs vtable pointers at +0xe98, +0xf40, +0xf98, tails f_700107b5dc | I |
| 0x700107b5f8 | vtable slot 1 destructor: calls f_700107b5dc then frees | C |
| 0x700107b61c | destructor for +0x10 subobject: f_700107b5dc then free | C |
| 0x700107b644 | destructor for +0x18 subobject: f_700107b5dc then free | C |
| 0x700107b66c | destructor for +0x20 subobject: f_700107b5dc then free | C |
| 0x700107b920 | branches on x2==0x1a and int +0x6a0 over 236-op body | I |
| 0x700107bcd0 | walks container from +0x6a0 with f_70001fd* helpers, zeroes x2 count | I |
| 0x700107c140 | allocates array, fills it via f_70001fd70c, frees scratch buffer | C |
| 0x700107c690 | allocates scratch array, iterates entries from +0x6a0, frees on exit | C |
| 0x700107c980 | allocates 0x800-byte buffer, fills via f_700181a6bc, frees it | C |
| 0x700107d050 | continuation-style dispatcher over f_70001fc* helpers with scratch allocation | I |
| 0x700107d8b8 | wrapper: calls f_700107c690, stores x3 at sp+0x1c, tails f_700107d050 | I |
| 0x700107d910 | zeroes out-param, calls f_700107c690, tails f_700107d050 with 1 | I |
| 0x700107d970 | zeroes x1, allocates scratch, long scan from +0x6a0 | C |
| 0x700107e804 | constructs sub-objects at +0x168..+0x1c8, then memset 0x9a8 bytes | C |
| 0x700107ea3c | destroys sub-objects at +0x168, +0x8e8, +0x968, +0x988 and zeroes slots | I |
| 0x700107eca8 | clears +0x8, drives f_7000d6dc40 and f_7000d6cf* event flow | I |
| 0x700107edf8 | on id 0x26e clears bit 0x20 and sets bit 0x10 at +0x10 | I |
| 0x700107ee14 | sets bit 0x100 at +0x10 for id 0x298, clears for 0x297 | I |
| 0x700107ee40 | menu action: starts 0.25f fade via f_7000f1f7dc, stores at +0xc | I |
| 0x700107ef54 | post-game flow: checks online manager +0x18, spawns dialogs | I |
| 0x700107f578 | clones object from +0xcf0, sets bit 0x200 at +0x18 | I |
| 0x700107f648 | reads f_70013407* getters, calls f_7000d6ce90 with +0x350 value | I |
| 0x700107f840 | gates on f_70000a7fa0, then calls f_7000d6d524 and f_7000d6d528 | I |
| 0x700107f9e0 | lazily allocates the +0xaa0 object via f_700107ec98 when null | C |
| 0x700107fa30 | reads flag bit 0x8 of +0x10, calls f_7000f1f7dc, caches at +0xc | I |
| 0x700107fa80 | builds name string: strncpy 0xff bytes from +0x42, strcat, isalpha | C |

</details>
<details>
<summary>0x7001080000 – 0x70010bffff · 294 functions</summary>

| Address | Role | Tag |
|---|---|---|
| 0x7001080700 | reads global at +0xab0 into x0, returns nonzero flag | I |
| 0x7001080730 | constructs two f_7000d74558 sub-objects at +0x0 and +0x30, clears +0x88 | I |
| 0x700108082c | constructor: zeroes +0x60/+0xc0, installs vtable from +0xff0, tails f_7000d74150 | I |
| 0x7001080854 | vtable slot 1 destructor: calls f_700108082c then frees | C |
| 0x7001080878 | vtable slot 2 initialiser: f_7000d73d4c, builds widgets, stores int +0xe4 | C |
| 0x7001080cac | enables ids 0x3a and 0x5b via f_70005e6830 on +0x3c0 | I |
| 0x7001080fd0 | disables ids 0x3a, 0x5b, 0x2d2 via f_70005e69d0 on +0x3c0 | I |
| 0x700108119c | guarded static init: __cxa_guard_acquire around f_70005485d0, reads +0xc80/+0xc88 | C |
| 0x7001081f98 | requires int +0x18c==1, passes +0x130 to f_7000d19ea0, fires f_70005e6b40 | I |
| 0x7001082104 | steps animation: f_700066cdf0, f_7000d81dd8 with +0x620, tails f_7000d73d90 | I |
| 0x7001082368 | gates on f_70000a7360 and mode +0x48==7, clears float +0xb8 | I |
| 0x7001082620 | sums counters +0x9c8 and +0x9cc, compares against 1 | I |
| 0x7001082680 | UI update guarded by f_70000a7e80, reads byte +0x85, dispatches | I |
| 0x7001083200 | checks f_70000a74f0, calls virtual +0xa0, then f_70009b6920 | I |
| 0x700108330c | gates on f_70000a7360, calls f_70009b6920, tests byte +0x90 | I |
| 0x70010833ec | gates on f_70000a7360, requires int +0x4==4, calls f_70009b7ca8 | I |
| 0x70010834d8 | returns whether online manager +0x18 passes f_7000eb11b0 | I |
| 0x7001083520 | event id 5: reads counter array entry x21, compares with -1 | I |
| 0x700108375c | when +0x20==5 dispatches virtual +0x78, then f_700108dd14 | I |
| 0x70010837d0 | sets bit 2 at +0x60, checks score-post, calls f_7000f37360 template | I |
| 0x7001083c74 | wraps f_70010837d0, also tests byte +0xd8 of +0x1e8 object | I |
| 0x7001084394 | gates on f_70000a7360 and +0x80 counter, calls f_7000eb150c | I |
| 0x70010846e0 | stores counter +0x80 and 0xff at +0x84, checks online +0x18 | I |
| 0x7001084a74 | accepts +0x4c of 0 or 2, then reads byte +0x20 | I |
| 0x7001084c98 | UI handler: dispatches virtual +0x68 on +0xb40 object, builds widgets | I |
| 0x7001085484 | calls f_70005398c0 with packed 0xd089/0xbbbd constant, then compares int | I |
| 0x700108560c | false unless f_70000a7360 and +0x48==7; reads slot +0x88 | I |
| 0x7001085664 | reads counter +0xe58 from f_70008e0510 and returns it | I |
| 0x7001085764 | tails f_7000a57d6c on the object at +0xc00 when nonnull | I |
| 0x700108577c | when +0x20==5 dispatches virtual +0x78, then f_700108dd14 | I |
| 0x700108581c | returns 0 unless f_70000aab50, else compares f_7001085860 result | I |
| 0x7001085860 | looks up string at +0x998 with index +0x120, reads list +0x20 | I |
| 0x7001085ac4 | range-checks x1<=1 and x2<9, then tests byte +0xd0 | I |
| 0x7001085b00 | writes flag x3&1 at +0xd0 for player index x1/x2 | I |
| 0x7001085b30 | when +0x20==2 dispatches virtual +0x78; later compares 6 | I |
| 0x70010860d0 | when +0x48==2 dispatches virtual +0x88 and checks result | I |
| 0x7001086280 | reads fields +0x128 and +0x130 of f_7000d1cd78 singleton | I |
| 0x70010863fc | queries f_700133fec0(0xffff,1) and tests 0xff mask | I |
| 0x700108656c | indexes list at +0xc00 when x1<8, returns int +0x88 | I |
| 0x70010865e0 | indexes list at +0x678 when x2<8, calls f_7000a57d6c | I |
| 0x70010866a0 | gates on f_70000a75a0, then reads object at +0xc00 | I |
| 0x7001086770 | sums counters +0x9c8/+0x9cc, classifies int +0x8 against 2 | I |
| 0x7001086840 | sums counters +0x9c8/+0x9cc, compares int +0x8 with 2 | I |
| 0x7001086904 | compares counter sum +0x9c8/+0x9cc with x1, writes +0x80, +0xa8=4 | I |
| 0x7001086b28 | stores args at +0xa4, +0xa8, +0xb0 and sets byte +0xbb | I |
| 0x7001086b48 | reads +0xb0, combines f_7000eb1780 and f_7000eb1790 results | I |
| 0x7001086bb0 | returns flag from +0xa4 (2 or 3) with +0xb0, else +0xb8 | I |
| 0x7001086c48 | derives 2 or 3 from +0xcc of f_70008dc780 after f_70000a75a0 | I |
| 0x7001086d7c | derives 2 or 3 from +0xcc of f_70008dc780 after f_70000a75a0 | I |
| 0x7001086eb0 | calls virtual +0x188 and tests returned float > 0 | I |
| 0x7001086ed4 | clears float +0xb8 indexed by (int +0x8 & ~1)==2 | I |
| 0x7001086efc | tiny accessor returning 2 and pointer +0xb8 | I |
| 0x7001086f10 | gates on f_70000a7e80 then sums counters +0x9c8/+0x9cc | I |
| 0x7001086f94 | sets flags +0xe8, +0xf0, +0xf4 from x1 with edge case | I |
| 0x7001086fd4 | subtracts counter pair +0x9c8/+0x9cc from +0x678 list, clears +0xb8 | I |
| 0x700108710c | stores 3 or -1 at +0x80 depending on flag x1 | I |
| 0x7001087120 | stores 6 or -1 at +0x80 from flags x1 and x2 | I |
| 0x7001087144 | dispatches virtual +0x80 with 5, stores x19 at +0x2d | I |
| 0x7001087174 | true when ints +0x20, +0x18, +0x14 of +0x818 object are zero | I |
| 0x70010871b0 | dispatches virtual +0x80 with 6, tests byte +0x15 of result | I |
| 0x70010871f0 | pause-menu update over +0x798 list using f_7000a57* helpers | I |
| 0x7001088300 | UI helper gated on f_70000a7e80, calls f_70005e8834 and f_70005e6b40 | I |
| 0x700108856c | stores byte +0xe8 and float 5.0 or -1.0 at +0xec | I |
| 0x7001088590 | gates on f_70000a7e80, reads byte +0x85, calls f_70005e8834 | I |
| 0x70010886b0 | indexes table +0x898 by byte +0x85, calls f_7001088300 | I |
| 0x7001088900 | gates on f_70000a7e80, reads +0x85, calls f_7001082680 | I |
| 0x7001088a90 | stores x21 at +0xac, indexes list by byte +0x85 minus 1 | I |
| 0x700108946c | copies sub-objects at +0x18 and +0x30 via f_70000e3b50, memcpy | C |
| 0x70010896c8 | copies vector of 0x18-byte elements via f_7001089810, magic 0xaaab | I |
| 0x7001089810 | vector reallocation: memmove elements, throws basic_string on overflow | C |
| 0x7001089ca0 | std::vector growth: copies elements, calls vector helpers | C |
| 0x7001089f90 | destroys element range +0x0..+0x8 using +0x4f0 helper | I |
| 0x700108a070 | vector growth for 0x18-byte elements, calls f_7000a082ac | C |
| 0x700108a300 | destroys element range +0x0..+0x8 via +0x4f0 helper | I |
| 0x700108a3e0 | copies/grows 0x18-byte element vector using memcpy | C |
| 0x700108a6e0 | destroys element range +0x0..+0x8 via +0x4f0 helper | I |
| 0x700108a7bc | installs vtable from +0x2b8+0x10, clears int +0x10 | I |
| 0x700108ab40 | calls f_7000d1db34 on +0x128 owner, tails f_70005e6830 with 3 | I |
| 0x700108adb0 | on id 0x7e stores 4 at +0xc and frees +0xc8 | C |
| 0x700108ae20 | installs pointer from +0x98 plus 0x10 into x0 pair | I |
| 0x700108ae3c | vtable slot 1 destructor: calls f_700108ae38 then frees | C |
| 0x700108af08 | updates int +0xc to x1 when different; returns 0 | I |
| 0x700108af30 | installs pointer from +0xa0 plus 0x10 into x0 pair | I |
| 0x700108af4c | vtable slot 1 destructor: calls f_700108af48 then frees | C |
| 0x700108b274 | updates int +0xc to x1 when different; returns 0 | I |
| 0x700108b29c | installs pointer from +0xa8 plus 0x10 into x0 pair | I |
| 0x700108b2b8 | vtable slot 1 destructor: calls f_700108b2b4 then frees | C |
| 0x700108b3f0 | updates int +0xc to x1 when different; returns 0 | I |
| 0x700108be8c | reads f_70016703f0 field +0x8, calls f_7000d1ee78, then f_70010871b0 | I |
| 0x700108c1a0 | per-frame update: advances float timer +0x8 then resets it | I |
| 0x700108c9b8 | dispatches virtual +0x160 on +0x798 object, calls f_700028c3e8 | I |
| 0x700108cae0 | probes f_70010a5544, dispatches virtual +0xc0, calls f_70010aa6f0 | I |
| 0x700108ce48 | clears bytes +0x2a and +0xbb, calls f_7000f25ec0, ends putchar | C |
| 0x700108d194 | passes +0x18 to f_7000e23cec, checks +0x30 via f_70008dc780 | I |
| 0x700108d340 | returns early unless byte at +0x418 set; two state guards | I |
| 0x700108d5d0 | dispatches virtual +0x58 with 6 on +0xa08 object | I |
| 0x700108d720 | branches on int +0x34, passes 0x150 to f_70005e8834 | I |
| 0x700108daa0 | probes f_70010a5544, dispatches virtual +0xc0, calls f_70010837d0 | I |
| 0x700108dba4 | dispatches virtual +0xe8 on +0xb40 object, ends putchar | C |
| 0x700108dd14 | when +0x18==0xa and +0x30==2, tails f_70005e6830 with 3 | I |
| 0x700108e2e8 | returns 1 when f_70000aa6c0 true, else reads +0x680 object | I |
| 0x700108eeb0 | probes f_70000a74f0 and f_7001083200, then f_700108330c, stores +0xc | I |
| 0x700108ef90 | checks simulate-to-end prompt f_7000eb45b4/f_7000eb466c, calls f_700108f44c | I |
| 0x700108f034 | reads menu entry via f_7000a57d6c, dispatches virtual +0x70 | I |
| 0x700108f1e0 | counts down float +0x10, checks UIOnline score post done | C |
| 0x700108f2bc | checks f_7001083c74 then f_70000a7360, tails f_7000d6d4c4 | I |
| 0x700108f44c | online flow: checks +0x18, calls f_7000eb1474 and f_7000df2bb0 | C |
| 0x7001090cdc | switches on byte from f_7001824b74(0x13)==4, calls f_7000edda58 | I |
| 0x70010916e8 | checks bytes +0x2c/+0x2d and f_7000def94c, calls f_70010a7b18 | I |
| 0x7001091fa0 | returns true when int +0x18 is 10 or 14 | I |
| 0x7001093278 | inning change: calls f_7000d1eef4(1,1) on +0x128 owner | I |
| 0x7001093390 | checks mode +0x20==9 on +0x6b8 object, calls f_70010a755c | I |
| 0x7001093558 | dispatches virtual +0xb8 on +0xb40 object, ends f_70005e69d0 0x28b | I |
| 0x7001094320 | reads +0x148 sub-object int +0x8 and pointer +0x10, tests +0x10 | I |
| 0x7001094390 | when +0x148 int +0x8==6, passes pointer +0x10 to f_7001469d50 | I |
| 0x70010943c0 | builds a string from x2 entries, calls f_7001443010 and tails f_7001c1fb40 | I |
| 0x70010949d8 | passes +0xc to f_7000e23cec, then f_70010e6414 and f_70010a7d00 | I |
| 0x7001094c88 | play-over update: clamps float to >=1.0, calls six helpers | I |
| 0x70010958e0 | tests +0x358 pointer and byte +0x540, then f_7000d1eaf4 | I |
| 0x700109599c | compares f_700165b6d8 result with epsilon 0x3727c5ac, writes +0x3ac | I |
| 0x7001095a10 | iterates list at +0x20 with f_700032b744 and f_700032b3c0 | I |
| 0x7001095a98 | stores args and calls f_70005e8834 and f_70005e6b40 with 0x22a | I |
| 0x7001095b00 | animation-sequence state: probes f_70000a77f0, calls f_70000c4720 | I |
| 0x70010965e4 | handles ids 0x1a6/0x11e: zeroes +0x18/+0x2c, calls f_7000f1eba4 | I |
| 0x7001097118 | passes +0x18 to f_7000e23cec, then f_7001824c18 and f_7000d40138 | I |
| 0x7001097210 | dispatches virtual +0x80 with 0xb on +0x798 object, stores +0x18 | I |
| 0x70010973c0 | when f_70000a7fa0 true stores 5 at +0x18, else f_70010e6318 | I |
| 0x70010974dc | dispatches virtual +0xb8 on +0xb40, then f_7000e23cec on +0x128 | I |
| 0x700109771c | raises int +0x20 to x1 and clears byte +0x29 | I |
| 0x7001097774 | allocates 0x28-byte object, installs vtable from +0xa80, stores +0x1c | C |
| 0x70010977f4 | if f_7000d74ba4 true returns low bit of f_7000d7759c result | I |
| 0x700109783c | on ids 0x2e6/0x2e4 toggles byte +0xabc and writes +0xac0 | I |
| 0x7001097880 | menu handler: checks f_700108577c, reads +0xce8, tails f_700109a504 | I |
| 0x7001098464 | fires event 0x132 via f_70005e6b40, probes f_70000a7fa0, calls f_7000f3376c | I |
| 0x7001098538 | dispatches virtuals +0x60 and +0x68 on +0x420 sub-object | I |
| 0x7001098a70 | fires 0x132 event, dispatches virtual +0x68 on +0x420 | I |
| 0x7001098be8 | clears byte +0x39f, checks score post via f_7000eb108c | I |
| 0x7001098dcc | creates lazy +0xaa0 object, passes +0x698 to f_700107ef54 | I |
| 0x7001098ef8 | checks f_70000a7360 and f_7001086bb0 on +0x798, calls f_70013400e0 | I |
| 0x70010993c4 | switches on int +0x388==7, calls f_7001086b48 and f_7001386044 | I |
| 0x7001099480 | clears +0x39f, exits online screen, calls f_70010837d0 | C |
| 0x70010995a4 | fires 0x132 event, calls f_7000f3414c and f_7000d1e7d0 on +0xaa8 | I |
| 0x70010998ac | gates on f_70000a7360 and f_7001086bb0, dispatches virtual +0x58 | I |
| 0x700109a110 | menu option handler: memcpy a copy, then f_70005e8834 and f_70005e6b40 | C |
| 0x700109a1cc | calls f_70013400e0(0,0xff,1), f_7001386058, tails f_7000ecc9c4 | I |
| 0x700109a224 | calls f_70013400e0(0,0xff,1) and f_700108710c, tails f_7000ecc9c4 | I |
| 0x700109a278 | calls f_70013400e0(0,0xff,1), f_7001386058, tails f_7000ecc9c4 | I |
| 0x700109a2d0 | calls f_70013400e0(0,0xff,1), f_7000f1ed28, f_7001386058 | I |
| 0x700109a3a4 | sets byte +0x98, calls f_70013400e0(1,0xff), tails f_70005e69d0 0x163 | I |
| 0x700109a504 | fires 0xd8 event, sets byte +0x33, calls f_7001082680 | I |
| 0x700109a978 | calls f_7000d4be9c(0) on +0x6b8 object, reads int +0x200 | I |
| 0x700109aa1c | sets state +0x20=6, branches on byte +0x19, calls f_70010e636c | I |
| 0x700109ab58 | checks f_7000d6d81c/f_7000d6d82c on +0xb30, clears +0x2c | I |
| 0x700109ac9c | gates on f_7000d7412c for +0x798 object, then f_7000d55b00 | I |
| 0x700109ade4 | challenge handler: checks f_7000d1b870 on +0x128, calls f_7000d1f938 | I |
| 0x700109c414 | dispatches virtual +0x38 on +0x128 object, calls f_700109ac9c | I |
| 0x700109c534 | passes +0x24 to f_7000e23cec, dispatches virtual +0xc0 on +0xad0 | I |
| 0x700109c800 | reads +0x24 state, calls three helpers, stores result at +0x28 | I |
| 0x700109c8bc | large game-over handler: six calls then tail f_7000d9af58 | I |
| 0x700109cd28 | game-over setup reading +0x24 and +0x5d8, tail f_7001c1fb40 | I |
| 0x700109d588 | queries +0xb40 object via virtual +0x80, stores result at +0x30 | I |
| 0x700109d968 | compares a float with 15.0 and decrements counter at +0x20 | I |
| 0x700109e850 | virtual +0xc0 gate on +0xb40 object, then f_7000ecd928 | I |
| 0x700109e964 | picks f_7000d1e798 or f_7000d1e7b8 after virtual +0xc0 test | I |
| 0x700109eaf0 | virtual +0xc0 gate then f_7000f34ab0 and dissolve FX | I |
| 0x700109ec00 | OSD builder over +0xaa8, tails virtual +0x68 | I |
| 0x700109efb0 | virtual +0x38 on +0x128; clears +0x20, sets +0x18=0xf | I |
| 0x700109f284 | OSD update setting duration 0xf and calling bullpen action | I |
| 0x700109f5e0 | second +0xaa8 OSD wrapper, tails virtual +0x68 | I |
| 0x700109fa0c | OSD path: +0x128 virtual +0x38, then f_700108656c | I |
| 0x700109fd70 | reads +0xaa8 object then tails f_7001386058 | I |
| 0x70010a04e0 | reads +0x778 object, clears +0x30, tails f_7001386058 | I |
| 0x70010a0be0 | reads +0x5d8, handles state 0x11, compares two floats | I |
| 0x70010a0fb8 | builds OSD record from +0x30 fields and +0x3c halfword | I |
| 0x70010a12f0 | checks +0x398==2 on +0xaa8 object, calls OSD show helpers | I |
| 0x70010a1404 | gates on flag bit 1 of byte +0x37 at +0xe0 | I |
| 0x70010a150c | OSD update gated on helper result, calls bullpen action | I |
| 0x70010a1750 | returns early unless two helper predicates agree, then f_7000d1cd98 | I |
| 0x70010a17ec | reads +0x5d8 state 0x11 and stores result at +0x1c | I |
| 0x70010a1904 | virtual +0xc0 gate then switch-pitcher action f_7000f344c0 | I |
| 0x70010a1b30 | virtual +0xc0 gate then f_7000d1d484 and f_7000d81dd8 | I |
| 0x70010a1c98 | virtual +0xc0 gate then dissolve FX f_70012f3af4 | I |
| 0x70010a1fa0 | decrements +0x20 counter then calls f_70000a75a0 and f_7000f3667c | I |
| 0x70010a20c8 | decrements +0x20 counter, then f_7000d1cd98, stores +0x18 | I |
| 0x70010a2244 | handles +0x128 OSD: virtual +0x38 then f_70012c54ec | I |
| 0x70010a2500 | decrements +0x20 counter then dispatches a virtual call | I |
| 0x70010a26b0 | counter decrement at +0x20, sets +0x18 from helper | I |
| 0x70010a2834 | counter decrement at +0x20, same helper set, longest variant | I |
| 0x70010a2ae0 | destructor: virtual +0xb8 on +0xb40, chains this-0x10 | I |
| 0x70010a2c78 | loops while byte +0x25 set, writes +0x39f | I |
| 0x70010a2d64 | large OSD builder reading +0x678, ends in free | I |
| 0x70010a3c08 | queries id 0x13 and branches when the result is 4 | I |
| 0x70010a3fcc | very large 677-op record builder with many branches | I |
| 0x70010a4a4c | zeroes eight bytes of the +0xac8 buffer | I |
| 0x70010a4a9c | lazily allocates the +0xac8 object with operator new | I |
| 0x70010a4b38 | frees the +0xac8 buffer and clears the pointer | I |
| 0x70010a4bcc | stores arg at +0x8 and vtable at +0x0, tails virtual +0x20 | I |
| 0x70010a5544 | getter: copies +0xad0 pointer out and returns non-null flag | I |
| 0x70010a5570 | constructor: sets two vtables from +0x4e8 table, inits +0x3a8 | I |
| 0x70010a561c | destructor: f_70010a6038, release via f_7000e28e60, chains this-8 | I |
| 0x70010a56a8 | deleting destructor: f_70010a561c then free | I |
| 0x70010a56cc | adjustor deleting destructor: this-8, f_70010a561c, free | I |
| 0x70010a5a84 | switches on id 0x6c or 0x144 and tails f_70018c3290 | I |
| 0x70010a5f38 | factory: operator new(0x458) then f_70010e5fb8 | I |
| 0x70010a5f64 | factory: operator new(0x10) then f_70010a4bcc | I |
| 0x70010a5f98 | allocates 8-byte object storing vtable pointer +0x7d0 | I |
| 0x70010a5fc0 | allocates 8-byte object storing vtable pointer +0xa08 | I |
| 0x70010a5fe8 | allocates 8-byte object storing vtable pointer +0x748 | I |
| 0x70010a6010 | allocates 8-byte object storing vtable pointer +0x7a8 | I |
| 0x70010a6038 | builds sub-objects for ids 0x6c and 0x144 via f_70005e69d0 | I |
| 0x70010a662c | reads +0xf70 record fields and tails f_700178ea10 | I |
| 0x70010a70c0 | virtual +0x608 dispatch, then f_70010a7310 and f_7001793eb0 | I |
| 0x70010a7310 | increments +0x8 counter capped at 4, reads +0x1e8 | I |
| 0x70010a755c | returns a two-field predicate of the +0xf50 child record | I |
| 0x70010a75f4 | counts nonzero +0x8 and +0x14 fields of the +0xf50 child | I |
| 0x70010a7648 | gates on byte +0xfa0, tails virtual +0x180 on +0xf60 | I |
| 0x70010a778c | forwards +0xc of the +0xf70 record to virtual +0x18 | I |
| 0x70010a77fc | indexes the +0xf68 array with 0xc stride, reads +0x10 | I |
| 0x70010a789c | returns whether the +0xf50 child's +0x8 field is zero | I |
| 0x70010a7a2c | compares two ints at +0x8 of the +0x818 object | I |
| 0x70010a7a7c | resets the +0xf50 child and reallocates it with new[] | I |
| 0x70010a7af0 | setter: stores x9 at the +0xf50 object's +0x8 | I |
| 0x70010a7b04 | setter: stores a bool at the +0xf50 object's +0xc | I |
| 0x70010a7b18 | getter: returns whether the +0xf50 flag +0xc is set | I |
| 0x70010a7d00 | early-out on byte +0xf88, then queries +0xff0 | I |
| 0x70010a7e80 | virtual +0xc8 gate, forwards +0x460 object to sync functions | I |
| 0x70010a85f0 | forwards the +0x460 object to f_7000e598e0 | I |
| 0x70010a8a00 | virtual +0xc8 gate then large 1709-op processing body | I |
| 0x70010aa654 | gets object f_700176629c and tails its virtual +0x58 | I |
| 0x70010aa6d8 | forwards a bool to f_7001794268 on the +0xa8 object | I |
| 0x70010aa6f0 | forwards five arguments to the +0xa8 object's virtual +0x590 | I |
| 0x70010aacb0 | builds an array from x1 with new[] and free | I |
| 0x70010ab200 | destructor: vtable +0x530, frees +0x18, clears +0x10 | I |
| 0x70010ab248 | deleting destructor: f_70010ab200 then free | I |
| 0x70010ab26c | validates four int fields, logs the Replay Vault error | C |
| 0x70010ab414 | validates then qsort's the +0xf30 replay list | C |
| 0x70010ab570 | constructor: sets vtable +0x540 and memsets 0x3c0 bytes | C |
| 0x70010ab58c | deleting destructor: f_70010ab570 then free | I |
| 0x70010ab5b0 | reads the +0xf30 replay list and logs the Vault error | C |
| 0x70010ab8b4 | deleting destructor: f_70010ab8b0 then free | I |
| 0x70010ab8d8 | second replay-list reader: f_7000d71c14 then Vault error path | C |
| 0x70010abe40 | constructor: vtable +0x270 and zeroes +0x10, +0x20, +0x28 | I |
| 0x70010abe60 | deleting destructor: f_70010abe40 then free | I |
| 0x70010abf98 | constructor: vtable +0x558, virtual +0x30 on +0xff0 | I |
| 0x70010ac02c | constructor: vtable +0x2a8, clears +0x8 and +0xc | I |
| 0x70010ac048 | deleting destructor: f_70010ac02c then free | I |
| 0x70010ac1b4 | comparator: three-way compare of the int at +0x4 | I |
| 0x70010ac7bc | deleting destructor: f_7000d2aee4 then free | I |
| 0x70010ac7e8 | adjustor deleting destructor: this-8, f_7000d2aee4, free | I |
| 0x70010ac820 | writes float/double constants 0.1494, 2.0, 3.0 into +0xae8 | I |
| 0x70010ac970 | runs f_7000df0e34 then tests field +0x80 against 4 | I |
| 0x70010ac9f0 | constructor: vtable from +0x560, loads UI art textures | C |
| 0x70010ad180 | destructor: vtable +0x560, releases +0x508, chains this-8 | I |
| 0x70010ad274 | deleting destructor: f_70010ad180 then free | I |
| 0x70010ad298 | adjustor deleting destructor: this-8, f_70010ad180, free | I |
| 0x70010ad2d0 | factory: operator new(0x2578), f_70010ac9f0, stores at +0xae0 | I |
| 0x70010ad304 | releases the +0xae0 object through virtual +0x8 | I |
| 0x70010ad33c | loads UI resource ids 0x154 and 0x11e via f_70005e6830 | I |
| 0x70010ad49c | resource setup: f_70010ad820, f_70010ad91c, TLS memory-pool init | C |
| 0x70010ad820 | loads resource ids 0x154, 0x11e, 0x167 | I |
| 0x70010ad91c | checks +0x1f88==3 then calls the FanCam handler | C |
| 0x70010ad9cc | runs f_7000df0e34 then compares field +0x80 with 4 | I |
| 0x70010ada50 | OSD dispatcher on ids 0x153/0x97: ReplayWatermark and OSD exit | C |
| 0x70010ae0d0 | resets +0x654/+0x668/+0xd00 when +0x648 is set | I |
| 0x70010ae328 | refreshes sub-objects +0x58 and +0x60 then tails f_70010af130 | I |
| 0x70010ae924 | large OSD action dispatcher with 1331 more ops | I |
| 0x70010af88c | returns constant 0 | I |
| 0x70010af894 | returns constant 0 | I |
| 0x70010af8a0 | builds an OSD record after TLS memory-pool init | I |
| 0x70010afae4 | checks +0x398-1 <= 2 on +0x778 object then f_70010c2430 | I |
| 0x70010afb88 | dispatches on the mode byte +0xc to f_70018688e4 or f_7001868b28 | I |
| 0x70010afc7c | reads +0xff0, calls virtual +0x30, then f_7001792998 | I |
| 0x70010b03c4 | setter for +0x510/+0x514 then refreshes +0x58 | I |
| 0x70010b0440 | setter for +0x640/+0x63c then refreshes +0x58 | I |
| 0x70010b04cc | reads +0x120 of the stat object and gathers values | I |
| 0x70010b0a48 | reads a global and checks the +0x350 pointer | I |
| 0x70010b0b18 | consumes flag bit 5 of +0x658 and latches +0x65c | I |
| 0x70010b0b50 | indexes the +0x58 player pointer and reads byte +0x29c1 | I |
| 0x70010b0b84 | forwards an int to the +0xa0 object's virtual +0x20 | I |
| 0x70010b275c | virtual thunk to the ALL-STAR STARTERS builder f_70010b2780 | C |
| 0x70010bb0b8 | indexes 0x100-byte rows at +0x4 with bounds check +0x2c | I |
| 0x70010bbb5c | looks up player +0x1f60 and stores byte +0x48 at +0x1f9c | I |
| 0x70010bbc0c | gates on bit 0 of +0x18 and passes +0x28 to f_70015410b4 | I |
| 0x70010bbc80 | copies the container range from x1 then calls f_70010bbd40 | I |
| 0x70010bbd40 | gates on bit 0 of +0x20 and passes +0x30 to f_70015410b4 | I |
| 0x70010bbdac | memsets the 0x29c0-byte OSD block at +0x1f84 and allocates a child | C |
| 0x70010bbe90 | destructor: vtable +0x250, frees +0x1e30, clears +0x2c | I |
| 0x70010bbf60 | deleting destructor: f_70010bbe90 then free | I |
| 0x70010bf084 | setter for +0x1f60/+0x1f64 that refreshes via f_70010c1a38 | I |
| 0x70010bf0c0 | records +0x1f64 then builds the OSD text from +0xb30 | I |
| 0x70010bf418 | branches on +0x1f64==0xf2 then gathers player stats | I |
| 0x70010bf92c | copies global +0x38e0 into +0x29b8 when at least 1 | I |
| 0x70010bf9c4 | recursive string-table builder using strcpy and f_7000000f10 | C |
| 0x70010bfe14 | large stat formatter writing the absolute value to +0x1fa0 | I |

</details>
<details>
<summary>0x70010c0000 – 0x70010fffff · 956 functions</summary>

| Address | Role | Tag |
|---|---|---|
| 0x70010c0d64 | builds the Projected Averages text via f_7000ee2bb0 | C |
| 0x70010c1a38 | refreshes the OSD text from +0xda0 and +0xe20 | I |
| 0x70010c1c90 | reads player byte +0x47 into +0x1fa0 and builds the block | I |
| 0x70010c2430 | releases the +0x1e30 object via f_7000899b60 | I |
| 0x70010c2448 | validates three pointers then updates +0x1e30 via f_7000897d38 | I |
| 0x70010c25f0 | if +0x1f88==1 and +0x1f5c==6, calls the FanCam handler | C |
| 0x70010c2640 | calls the FanCam handler when +0x1f5c equals 6 | C |
| 0x70010c2734 | returns constant 0 | I |
| 0x70010c27b4 | sets +0x1f5c=8 and posts OSD text id 0x235 | I |
| 0x70010c2814 | returns whether query id 8 is nonzero | I |
| 0x70010c2834 | huge OSD panel update: allocates 0x28, renders via f_70008b84b0 | I |
| 0x70010c436c | classifies the +0x20 value of the +0x818 object as 0/1/2 | I |
| 0x70010c4398 | maps +0x1fa0 through f_700182fb90, creating +0xc40 if null | I |
| 0x70010c43dc | returns a predicate bit when query 0x13 equals 8 | I |
| 0x70010c4418 | formats a stack record and calls f_700079f470 and f_700185c420 | I |
| 0x70010c44f0 | clears +0x2230 to +0x2250 then rebuilds the stat strings | I |
| 0x70010c4924 | clears +0x2218 to +0x2250 and initialises via f_7001822a34 | I |
| 0x70010c4a10 | looks up +0x1f60 and returns whether the result is 2 | I |
| 0x70010c4a50 | reads a global and checks the +0x350 pointer | I |
| 0x70010c517c | queries ids 2 and 1 via f_7001824b74 and f_700185bc90 | I |
| 0x70010c5624 | classifies the +0x20 value of the +0x818 object, second copy | I |
| 0x70010c5650 | returns 1 or 5 by testing f_7000edda58 and f_7000eddac4 | I |
| 0x70010c574c | resolves two players, checks +0xb70, returns 2 | I |
| 0x70010c587c | gates on (x1+0x26 & 0x3f)==0x1d or 0x13 then reads stats | I |
| 0x70010c5980 | same 0x1d/0x13 kind gate, gathers stats via f_70008bb200 | I |
| 0x70010c5a70 | same kind gate with four stat getters and f_70018450e8 | I |
| 0x70010c5bb0 | atoi's the string at x3 and stores it at +0x2404 | C |
| 0x70010c5c08 | returns whether f_700074bad0's byte result is at least 4 | I |
| 0x70010c5c44 | getter: returns whether +0x1f64 is nonzero | I |
| 0x70010c5c60 | same kind gate then builds the stat block with f_70006650e4 | I |
| 0x70010c5ee4 | resolves a player from +0xda0 and tails f_7000efbe90 | I |
| 0x70010c5f64 | posts OSD text id 0x29d with type 0xb | I |
| 0x70010c5fbc | dispatches on f_70007682ec(+0x2570), returns 1 on 2 | I |
| 0x70010c6930 | builds the Defeated %s (%d-%d) line from two records | C |
| 0x70010c6b08 | copies a team string and builds the AL EAST division name | C |
| 0x70010c744c | constructs the +0x29d0 OSD sub-object with vtable +0x120 | I |
| 0x70010c756c | deleting destructor: f_70010c74b4 then free | I |
| 0x70010c7590 | OSD draw path: f_700088fe80 and f_700089b3c0 then f_70010c2834 | I |
| 0x70010c78b0 | copies the string at +0x3480 into a new[] buffer | C |
| 0x70010c79b0 | second copy of the +0x3480 string via new[] and strcpy | C |
| 0x70010c7aa8 | table lookup on +0x29c8-2 with default 3 | I |
| 0x70010c9334 | looks up +0x1f64 at +0x998 then builds the lower third | I |
| 0x70010ca754 | constructs the second +0x29d0 OSD object with vtable +0x1f8 | I |
| 0x70010ca87c | deleting destructor: f_70010ca7c4 then free | I |
| 0x70010ca8a0 | OSD draw path variant reusing f_70010c2834 | I |
| 0x70010caaac | clears the stat block and rebuilds it when +0x20c0 is 2 | I |
| 0x70010caf88 | returns whether +0x20c0 is 0 or 2 | I |
| 0x70010cafa0 | same kind gate then five stat getters | I |
| 0x70010cb0a8 | clamps +0x29c4 to 7 and reads table +0x2de4 | I |
| 0x70010d3e88 | constructs the third OSD object at +0x29cc with vtable +0x400 | I |
| 0x70010d3ee0 | destructor: vtable +0x400, frees when the +0x29cc byte is set | I |
| 0x70010d3f4c | deleting destructor: f_70010d3ee0 then free | I |
| 0x70010d3f70 | third OSD draw path reusing f_70010c2834 | I |
| 0x70010d40f0 | copies 0x9c bytes from +0xc08 and checks +0xca8 | C |
| 0x70010d417c | when the +0x29cc byte is set, calls f_700149c950 and f_70014bbd70 | I |
| 0x70010d41d8 | switch on +0x29c4-0xc with six cases calling f_7000e62730 | I |
| 0x70010d4650 | builds the career-totals label with strlen and strcpy | C |
| 0x70010d4aa8 | computes the projected-distance block from +0x790 then f_70010d5e1c | I |
| 0x70010d5e1c | draws the stat table via f_7000df0e34 and f_70010b275c | I |
| 0x70010d607c | sets up three OSD sub-objects at +0x40f0, +0x2cc8, +0x29c8 | I |
| 0x70010d61ac | destructor: vtable +0x1e8, then f_70010c6224 and f_70010bbe90 | I |
| 0x70010d61e0 | deleting destructor: f_70010d61ac then free | I |
| 0x70010d6210 | fills the Last 10 Games, Next 10 Games and Depth Chart OSD | C |
| 0x70010d73c8 | constructor: stores vtable from [global+0x3c8]+0x10, calls f_70014bc0fc, f_70010bbe90 | I |
| 0x70010d7470 | deleting destructor: calls f_70010d73c8 then frees the object | C |
| 0x70010d9ef4 | initialises large OSD object: offsets +0xa0bc and 0x9abc, tail f_70010bbe90 | I |
| 0x70010da304 | deleting destructor: calls f_70010da24c then frees the object | C |
| 0x70010da5e4 | tests field +0x26 low 6 bits against 0x13, calls f_70008bc0f0(1) | I |
| 0x70010da61c | same +0x26 field test, then calls f_700181c83c and f_700088e520 to update widget | I |
| 0x70010da928 | tests field +0x26 against 0x13, then calls f_70008bc0f0(1) | I |
| 0x70010da9d4 | checks +0x26, stores zero at [x29+0x18], calls f_7000f1817c | I |
| 0x70010dc490 | when byte at +0x83e8 is set, rebuilds the season comparison panel | I |
| 0x70010e21f0 | clears flag at +0x83e2 and starts comparison layout using +0x1f60 | I |
| 0x70010e3ef0 | builds percentile ranks: sorts with qsort, uses rand and memset | C |
| 0x70010e4ecc | returns integer part of float at x1+4 minus float at x0+4 | I |
| 0x70010e4ee0 | returns integer part of float at x1+4 minus float at x0+4 | I |
| 0x70010e4f54 | initialises OSD object: vtable from +0x3d0, zeroes +0x1f60 and +0x1f5c | I |
| 0x70010e4f94 | vtable constructor: sets [x0] from +0x3d0, tail f_70010bbe90 | I |
| 0x70010e4fc8 | deleting destructor: calls f_70010e4f94 then frees the object | C |
| 0x70010e52e4 | dispatches on (x1-1) below 0x90 through byte table at +0x678 | I |
| 0x70010e5bac | initialises OSD object: vtable from +0x3e0, zeroes +0x1f60 and +0x1f5c | I |
| 0x70010e5bec | vtable constructor: sets [x0] from +0x3e0, tail f_70010bbe90 | I |
| 0x70010e5c20 | deleting destructor: calls f_70010e5bec then frees the object | C |
| 0x70010e5fb8 | constructs subobject at +0x320: two vtables from [x8+0x6b0] | I |
| 0x70010e6060 | constructor for object at x0 and +0x320, tail f_70018c34b4 | I |
| 0x70010e60a8 | deleting destructor: calls f_70010e6060 then frees the object | C |
| 0x70010e60cc | deleting destructor for +0x320 subobject, calls f_70010e6060 then frees base | C |
| 0x70010e6258 | stores state +0x450 = x1 then forwards to f_70010e6cdc | I |
| 0x70010e6414 | sets flag +0x448=1, tests [x8+0x570], tails f_70018c4830(0x67b3) | I |
| 0x70010e6580 | tests state +0x450 plus a flag, returns bool after f_70010e6cdc | I |
| 0x70010e65e8 | sets flag +0x448=1 then calls f_70010e6cdc and f_70018c4830 | I |
| 0x70010e6654 | sets flag +0x448=1 then dispatches through f_70018c4830 | I |
| 0x70010e66c0 | sets flag +0x448, tests [x8+0x570], then 190 further ops | I |
| 0x70010e6aec | deleting destructor: calls f_7000d3209c then frees the object | C |
| 0x70010e6b10 | frees buffer at +0x8 and zeroes the 16-byte struct | I |
| 0x70010e6b50 | lazily allocates a 0x265b8-byte situation-tree object into +0x460 | I |
| 0x70010e6c4c | releases handles 0x71 and 0xdc at +0x580 and frees buffer | I |
| 0x70010e6d04 | indexes dword array at +0x25f44 by f_7000d1e798 result | I |
| 0x70010e6d44 | compares dword at +0x26174 with 4 then calls f_7001678648 | I |
| 0x70010e6e34 | tests bit 28 of qword at +0x26584 then converts via f_700181a6bc | I |
| 0x70010e6ea8 | converts field +0x2615c through f_700181a6bc into *x0 | I |
| 0x70010e6f04 | reads qword +0x26584, branches on flag, converts via f_700181a6bc | I |
| 0x70010e6fc0 | computes temps via f_70002e2348 and f_70002ea384 then formats value +0x2615c | I |
| 0x70010e7094 | two temp calls then formats field +0x2615c with f_7001843d80 | I |
| 0x70010e7124 | temp calls plus f_700183b764 produce a label from +0x2615c | I |
| 0x70010e71f8 | formats the +0x2615c stat value using f_70018450e8 and f_7001843d80 | I |
| 0x70010e72cc | two temp calls then formats +0x2615c value, stores dword | I |
| 0x70010e735c | format pipeline for value +0x2615c: temps plus three helpers | I |
| 0x70010e7430 | builds label for stat +0x2615c after two temp calls | I |
| 0x70010e7500 | formats +0x2615c value with f_7001843d80 then stores result | I |
| 0x70010e7590 | same +0x2615c label builder with f_700183b764 at end | I |
| 0x70010e7660 | returns dword at +0x1ae38 of the +0x620 state object | I |
| 0x70010e7680 | builds label from text at +0x998 and value +0x120 | I |
| 0x70010e77ec | clamps field +0xc: returns it when below 11, else 5 | I |
| 0x70010e7820 | formats field +0x26198 via f_700181a6bc and f_700183eafc | I |
| 0x70010e787c | returns dword at +0x26228 of the state object | I |
| 0x70010e789c | tests bit 28 of qword +0x26584 then converts via f_700181a6bc | I |
| 0x70010e7910 | multi-step conversion of field +0x2615c using three helpers | I |
| 0x70010e7a38 | converts field +0x26198 and stores the result through f_700183eafc | I |
| 0x70010e7a94 | identical converter for field +0x26198 with f_700183eafc | I |
| 0x70010e7af0 | returns formatted +0x26198 field, same body as neighbours | I |
| 0x70010e7b4c | copy of the +0x26198 field converter with f_700183eafc | I |
| 0x70010e7ba8 | returns bit 0 of dword at +0x26582 | I |
| 0x70010e7bcc | temp calls then formats +0x2615c value via f_70018450e8 | I |
| 0x70010e7c68 | converts +0x2615c then compares through f_7001824b74 and f_700181cac4 | I |
| 0x70010e7d00 | converts field +0x2615c and stores result via f_70018450e8 | I |
| 0x70010e7d70 | temp calls and format helpers produce label for +0x2615c | I |
| 0x70010e7e44 | formats field +0x26198 with f_7001843d80 and f_700183b5bc | I |
| 0x70010e7f00 | computes temps then formats +0x2615c value with f_7001843d80 | I |
| 0x70010e7fd4 | formatting of +0x2615c using f_70018450e8 and f_700183b764 | I |
| 0x70010e80a8 | formats +0x2615c value after two temp calls | I |
| 0x70010e8138 | temp calls plus three format helpers produce the +0x2615c label | I |
| 0x70010e820c | label builder for +0x2615c, 39 ops of formatting | I |
| 0x70010e82dc | formats the +0x2615c dword through f_70018450e8 | I |
| 0x70010e836c | same +0x2615c formatting path with f_700183b764 last | I |
| 0x70010e843c | returns pointer +0x25ed4 when its +0x1c dword is non-zero | I |
| 0x70010e848c | same guard: returns +0x25ed4 handle when +0x1c set | I |
| 0x70010e84dc | duplicate +0x25ed4 non-zero guard, returns handle | I |
| 0x70010e852c | formats field +0x26198 via f_700181a6bc and f_700183eafc | I |
| 0x70010e8588 | formats field +0x26198 and stores result after f_70018450e8 | I |
| 0x70010e85fc | combines packed bitfields 4-6 and 7-8 of dword +0x2657c | I |
| 0x70010e862c | maps field +0x25ea0 (when <=0x12) through table +0x26a30 | I |
| 0x70010e8668 | returns table entry +0x26ab0 indexed by +0x25ed4 state | I |
| 0x70010e86c0 | queries f_700181cbdc then tests a 2-bit field equals 1 | I |
| 0x70010e873c | converts +0x2615c field and runs f_70018450e8 over 17 more ops | I |
| 0x70010e87b8 | formats field +0x26198 via f_700181a6bc and f_700183eafc | I |
| 0x70010e8814 | returns 3-bit field at bits 4-6 of dword +0x2657c | I |
| 0x70010e8838 | returns 14-bit field at bits 11-24 of dword +0x2657c | I |
| 0x70010e885c | returns 2-bit field at bits 7-8 of dword +0x2657c | I |
| 0x70010e8880 | calls f_7000ede6f0(0,1) on the f_7000ed2780 handle | I |
| 0x70010e88b0 | shifts field +0x20 of the +0x6b8 object and calls f_7000ede910 | I |
| 0x70010e8920 | returns dword at +0x26218 of the state object | I |
| 0x70010e8940 | returns table entry +0x26afc indexed by +0x25ed4 state | I |
| 0x70010e899c | returns dword at +0x25ef0 of the state object | I |
| 0x70010e89bc | when global +0xf4 non-zero, formats field +0x26198 using +0x100 | I |
| 0x70010e8a88 | switches on byte at +0x1aea8 (1..4) and returns a table value | I |
| 0x70010e8b58 | converts float at +0x25db0 to a signed integer | I |
| 0x70010e8b7c | copies float bits from +0x25dd4 out as a dword | I |
| 0x70010e8b9c | returns bit 10 of dword at +0x26584 | I |
| 0x70010e8bc0 | maps field +0x1ae68 (<=8) through table +0x1b3a4 | I |
| 0x70010e8c00 | returns bit 7 of dword at +0x26584 | I |
| 0x70010e8c24 | returns field +0x1ae54 minus 1, or -1 when above 4 | I |
| 0x70010e8c50 | returns whether pointer at +0x1b088 is non-null | I |
| 0x70010e8c78 | returns whether pointer at +0x1b080 is non-null | I |
| 0x70010e8ca0 | returns whether pointer at +0x1b078 is non-null | I |
| 0x70010e8cc8 | scores pointers at +0x1b078/+0x1b080/+0x1b010, returns 4 or 5 | I |
| 0x70010e8d6c | scores pointers at +0x1b060/+0x1b068/+0x1b010, returns 4 or 5 | I |
| 0x70010e8e10 | if object at +0x1b078 exists, formats its +0x8 field | I |
| 0x70010e8e98 | returns max(0, first minus second) of dwords at +0x26210 | I |
| 0x70010e8ec0 | returns max(0, second minus first) of dwords at +0x26210 | I |
| 0x70010e8ee8 | clamped difference of two flag-selected dwords of the +0x6b8 object | I |
| 0x70010e8f38 | same clamped difference with the operands reversed | I |
| 0x70010e8f88 | returns whether the two dwords at +0x26210 are equal | I |
| 0x70010e8fb0 | returns whether two flag-selected dwords are equal | I |
| 0x70010e9000 | returns 2-bit field at bits 2-3 of dword +0x2657c | I |
| 0x70010e9024 | counts non-zero pointers at +0x1b078, +0x1b080, +0x1b010 | I |
| 0x70010e905c | returns dword at +0x261e0 of the state object | I |
| 0x70010e907c | returns dword at +0x26224 of the state object | I |
| 0x70010e909c | selects an indexed dword of the +0x6b8 object by field +0x120 | I |
| 0x70010e90e0 | same indexed pick with +0x120 of the f_7000d1cd78 result | I |
| 0x70010e9124 | returns top 2 bits (30-31) of dword +0x2657c | I |
| 0x70010e9148 | returns bit 0 of dword at +0x26588 | I |
| 0x70010e916c | returns whether field at +0x478 equals 11 | I |
| 0x70010e9188 | calls f_70005398c0(0xa743410d) then tests field +0x478 == 7 | I |
| 0x70010e91cc | returns whether field at +0x478 equals 8 | I |
| 0x70010e91e8 | tests +0x26018 == 1 then a further +0x26000 field | I |
| 0x70010e9264 | indexes dword table at +0xcd0 by f_700076c6b0 result (<=14) | I |
| 0x70010e92b0 | indexes table +0xd0c by f_700076c6b0 minus 10 | I |
| 0x70010e9300 | returns whether f_700076ce78 is non-zero after f_700076c6b0 | I |
| 0x70010e9330 | returns dword at +0x26238 of the state object | I |
| 0x70010e9350 | returns whether f_7001824b74(0x61) result is <= 0x6a3 | I |
| 0x70010e9380 | returns dword at +0x26234 of the state object | I |
| 0x70010e93a0 | returns byte +0x6ae or +0xd6f of the +0x900 table by flag | I |
| 0x70010e93d4 | negates f_70000aa920 into a flag then formats label at +0x1b0b0 | I |
| 0x70010e9458 | negates f_70000aa990 into a flag then formats label at +0x1b0b0 | I |
| 0x70010e951c | returns bit 11 of dword at +0x26584 | I |
| 0x70010e9540 | when field +0x26164 is non-negative, converts and formats it | I |
| 0x70010e9640 | queries f_7000edea18 with the +0x120 id from f_7000d1cd78 | I |
| 0x70010e96c8 | guards on f_700181cbdc bit 0 then formats via f_700181c83c | I |
| 0x70010e9740 | formats field +0x26198 via f_700181a6bc and f_700183eafc | I |
| 0x70010e979c | same +0x26198 conversion with f_700183eafc | I |
| 0x70010e97f8 | returns converted +0x26198 value, identical body to previous | I |
| 0x70010e9854 | maps field +0x261c4 minus 12 through dword table (<=0x3b) | I |
| 0x70010e9898 | maps field +0x261c4 minus 15 through table, else 5 | I |
| 0x70010e9938 | calls f_7000e60090(20) with field +0x1ae68 | I |
| 0x70010e9a08 | calls f_7000e60090(23) with field +0x1ae68 | I |
| 0x70010e9a7c | calls f_7000e60090(21) with field +0x1ae68 | I |
| 0x70010e9af0 | calls f_7000e600f0(22, 6) with field +0x1ae68 | I |
| 0x70010e9b7c | returns whether pointer at +0x1b060 is non-null | I |
| 0x70010e9ba4 | returns whether pointer at +0x1b068 is non-null | I |
| 0x70010e9bcc | returns whether pointer at +0x1b070 is non-null | I |
| 0x70010e9bf4 | counts non-zero pointers at +0x1b060, +0x1b068, +0x1b010 | I |
| 0x70010e9c2c | returns bit 44 of qword at +0x2657c | I |
| 0x70010e9c50 | if object at +0x1b088 exists, formats its +0x8 field | I |
| 0x70010e9cd8 | returns bit 63 of qword at +0x2657c | I |
| 0x70010e9cfc | returns field +0x1ae3c minus 1 when <=5, else -1 | I |
| 0x70010e9d28 | compares field +0x26234 with a second dword and stores the smaller | I |
| 0x70010e9d6c | looks up text for field +0x2615c via f_700181a81c and f_7000e57048 | I |
| 0x70010e9e10 | maps field +0x261c0 minus 10 through dword table (<=0x3d) | I |
| 0x70010e9e54 | maps field +0x261c4 minus 10 through dword table (<=0x3d) | I |
| 0x70010e9e98 | repeat table mapping of field +0x261c0 minus 10 | I |
| 0x70010e9edc | guarded stat read: f_70008e0510 valid, then f_700074bad0 pipeline | I |
| 0x70010e9fb0 | duplicate guarded stat read through f_700074bad0 and f_70000a7f00 | I |
| 0x70010ea084 | reads byte id from f_700074bad0 then calls f_70007464c8 | I |
| 0x70010ea0fc | when stats object valid, calls f_7000745e70 with f_700074bad0 id | I |
| 0x70010ea160 | two-record stat comparison via f_7000745edc/f_7000745f48 plus four helpers | I |
| 0x70010ea478 | duplicate two-record stat comparison, same six callees | I |
| 0x70010ea790 | reads stat record id then compares via f_7000745f48 | I |
| 0x70010ea848 | returns bit 9 of dword at +0x25ffc | I |
| 0x70010ea86c | returns bit 7 of dword at [x8+0xb30]+0x46c | I |
| 0x70010ea890 | checks dword +0x330 of the +0x790 object then calls f_7000d6b0f8 | I |
| 0x70010ea9ac | returns bit 63 of qword at +0x2658c | I |
| 0x70010ea9d0 | returns whether dword at +0x1adec differs from -1 | I |
| 0x70010ea9f8 | returns bit 6 of dword at +0x26018 | I |
| 0x70010eaa20 | counts filled slots at +0x1b060/+0x1b078, returns 2 or 3 | I |
| 0x70010eab4c | compares slots at +0x1b068/+0x1b080, returns 1 or 2 | I |
| 0x70010eac44 | tests top bits of the object at +0x1b070, returns bool | I |
| 0x70010ead0c | large predicate over +0x620 state combining f_7000d1cd98 and f_700020584c | I |
| 0x70010eaf90 | returns bit 5 of dword at +0x26018 | I |
| 0x70010eafb8 | returns whether dword at +0x261b0 differs from -1 | I |
| 0x70010eafe0 | returns bit 2 of dword at +0x26018 | I |
| 0x70010eb004 | branches on bits 9 and 13 of dword +0x25ffc, else 5 | I |
| 0x70010eb10c | returns 3-bit field at bits 25-27 of dword +0x2657c | I |
| 0x70010eb130 | returns 2-bit field at bits 28-29 of dword +0x2657c | I |
| 0x70010eb154 | returns whether bits 1 or 4 of dword +0x26018 are set | I |
| 0x70010eb180 | returns byte at +0x1e of the f_7000d81dd8 object | I |
| 0x70010eb1a8 | reads byte +0x1d, then a bit of +0x26584 if set | I |
| 0x70010eb1f4 | returns byte at +0x1f of the f_7000d81dd8 object | I |
| 0x70010eb21c | returns byte at +0x20 of the f_7000d81dd8 object | I |
| 0x70010eb244 | returns byte at +0x22 of the f_7000d81dd8 object | I |
| 0x70010eb26c | takes record 0 via f_700181c83c and passes its +0xc field | I |
| 0x70010eb2d0 | takes record 1 and passes its +0xc field to f_7000e57d70 | I |
| 0x70010eb334 | compares bytes +0x6af and +0xd70, then formats a record | I |
| 0x70010eb3b0 | compares +0x6af/+0xd70 with carry condition then formats record | I |
| 0x70010eb42c | reads two config values via f_7001824b74 then picks a stat record | I |
| 0x70010eb568 | returns bit 38 of qword at [x8+0xb30]+0x46c | I |
| 0x70010eb588 | returns whether field at +0x478 equals 11 | I |
| 0x70010eb5a4 | duplicate test: field at +0x478 equals 11 | I |
| 0x70010eb5c0 | guarded stat lookup: f_70008e0510 valid then f_7000746638 | I |
| 0x70010eb6b8 | returns whether f_70007679b4 is zero after f_7001824b74(1) | I |
| 0x70010eb6ec | multi-step stat comparison guarded by f_70007454f4 | I |
| 0x70010eb85c | compares two dwords at [x8+0x818]+8 and +0xc | I |
| 0x70010eb87c | returns whether dword at +0x1adec differs from -1 | I |
| 0x70010eb8a4 | returns 1 when field +0x1ae3c is non-zero | I |
| 0x70010eb8cc | compares int pair at +0x6b8+0x8 and stores flag | I |
| 0x70010eb964 | branches on f_7001824b74(0x13) result, then calls f_7001812610 | I |
| 0x70010eba28 | branches on f_7001824b74(0x13) result, then calls f_7001812550 | I |
| 0x70010ebad8 | reads bit 8 of 16-bit entry indexed by +0x261ac | I |
| 0x70010ebb18 | tests bit 63 at +0x2658c and converts object float to int | I |
| 0x70010ebb58 | reads bit 11 of value indexed by +0x261ac count | I |
| 0x70010ebb9c | looks up key in map at +0xda0 via f_700181cbdc | I |
| 0x70010ebbf4 | calls f_7000d1cd78 then indexes +0x900 table by +0x120 | I |
| 0x70010ebc40 | compares +0x6b8 int pair and selects 1 or 2 | I |
| 0x70010ebd10 | compares +0x6b8 pair then calls f_70007786b8 | I |
| 0x70010ebe2c | compares +0x6b8 pair and resolves via f_7000778c5c | I |
| 0x70010ebf70 | calls f_7001825e00 and zeroes out param when null | I |
| 0x70010ebfa4 | returns bit 50 of 64-bit field +0x2657c | I |
| 0x70010ebfc8 | returns bit 23 of 32-bit field +0x26584 | I |
| 0x70010ebfec | resolves +0x6a0 id then fetches item 0x20 | I |
| 0x70010ec03c | looks up +0x120 id in map at +0x998 | I |
| 0x70010ec090 | tests +0x120 non-zero and returns 1 or 2 | I |
| 0x70010ec0fc | tests +0x120 non-zero via f_7000d1cd78, returns 1 or 2 | I |
| 0x70010ec168 | tests bit 28 at +0x26584, calls f_700183f6e4 when set | I |
| 0x70010ec1dc | passes id at +0x2615c to f_700181a81c query | I |
| 0x70010ec2a8 | gates on +0x26584 word then builds result with helpers | I |
| 0x70010ec3c0 | gates on +0x26584 word and returns via f_70018263f8 | I |
| 0x70010ec4d4 | resolves id +0x2615c then tests bit via f_700183e8e0 | I |
| 0x70010ec5a0 | gates on +0x26584 word then builds result with helpers | I |
| 0x70010ec6b8 | gates on +0x26584 word and returns via f_70018263f8 | I |
| 0x70010ec7cc | resolves id +0x2615c then tests bit via f_700183e8e0 | I |
| 0x70010ec898 | gates on +0x26584 word then builds result with helpers | I |
| 0x70010ec9b0 | gates on +0x26584 word and returns via f_70018263f8 | I |
| 0x70010ecac4 | tests +0x26584 flags and calls f_70006e948c with mask | I |
| 0x70010ecb98 | tests inverted +0x26584 bits against mask, calls f_70006e948c | I |
| 0x70010ecc34 | turns +0x120 non-zero test into id, queries +0xda0 | I |
| 0x70010eccf0 | queries map at +0x6a0 then calls f_7000e57048 | I |
| 0x70010ecd94 | resolves +0x6a0 id then fetches item 0x24 | I |
| 0x70010ecde4 | tests inverted +0x26584 bits against mask, calls f_70006e948c | I |
| 0x70010ece80 | reads 64-bit +0x26584 word then calls f_700183aab0 | I |
| 0x70010ecf3c | tests bit 28 at +0x26584, calls f_700183f6e4 when set | I |
| 0x70010ecfb0 | calls f_70006e948c(1, 0x28) and stores result | I |
| 0x70010ecfdc | gates on +0x26584 word and returns via f_70018263f8 | I |
| 0x70010ed0f0 | tests +0x26584 flags and calls f_70006e948c with mask | I |
| 0x70010ed1c4 | passes id at +0x2615c to f_700181a81c query | I |
| 0x70010ed290 | returns bit 46 of 64-bit field +0x2657c | I |
| 0x70010ed2b4 | returns bit 9 of 32-bit field +0x26584 | I |
| 0x70010ed2d8 | returns int from table +0x25f4c indexed by f_7000d1e798 | I |
| 0x70010ed318 | gates on +0x26584 word then builds result with helpers | I |
| 0x70010ed42c | tests inverted +0x26584 bits against mask, calls f_70006e948c | I |
| 0x70010ed4c8 | resolves id +0x2615c then tests bit via f_700183e8e0 | I |
| 0x70010ed594 | calls f_70006e948c(0, 0x28) and stores result | I |
| 0x70010ed5c0 | returns bit 3 of 32-bit field +0x26584 | I |
| 0x70010ed5e4 | resolves +0x2615c id via f_700181a6bc, calls f_7001868ff8 | I |
| 0x70010ed63c | resolves +0x6a0 id then fetches item 0x28 | I |
| 0x70010ed6f0 | tests bit 15 at +0x26584 then calls f_7000d1cd78 | I |
| 0x70010ed764 | returns byte +0x175 of f_70002803f0 result | I |
| 0x70010ed7a4 | returns whether f_700028f184 low 16 bits is zero | I |
| 0x70010ed824 | counts non-zero 64-bit fields at +0x1b078 | I |
| 0x70010ed878 | tests flag 0x15 on object at block+0x10 | I |
| 0x70010ed8b4 | reads index +0x1ae6c then calls f_7000e600f0 with 0xd7 | I |
| 0x70010ed990 | loads pointer +0x728 and forwards through three calls | I |
| 0x70010ed9e4 | combines two predicate results into one flag | I |
| 0x70010edb20 | calls f_7000d4be3c on +0x6b8 object, tests result 2 | I |
| 0x70010edba4 | returns bit 20 of 32-bit field +0x26584 | I |
| 0x70010edbc8 | returns 1 when field +0x1ae50 equals 4 | I |
| 0x70010edbf0 | tests sign bit at +0x26164 then resolves via f_700184ae7c | I |
| 0x70010edd6c | returns bit 60 of 64-bit field +0x2657c | I |
| 0x70010edd90 | returns bit 61 of 64-bit field +0x2657c | I |
| 0x70010eddb4 | returns bit 62 of 64-bit field +0x2657c | I |
| 0x70010eddd8 | returns 1 when field +0x1ae50 equals 3 | I |
| 0x70010ede00 | returns bit 19 of 32-bit field +0x26584 | I |
| 0x70010ede24 | tests bit 63 of +0x2658c, stores object int above 8 | I |
| 0x70010ede68 | walks +0x40 entries of f_7000d81dd8 object and resolves each | I |
| 0x70010ee05c | maps (field +0x30 minus 1) to 0..3 else -1 | I |
| 0x70010ee19c | passes +0x120 non-zero flag to f_70019c7c24 | I |
| 0x70010ee1e4 | looks up id at +0x2628c via f_700181a6bc | I |
| 0x70010ee26c | indexes list at +0x10 returned by f_7000d81dd8 | I |
| 0x70010ee340 | returns (field +0x1ae80 minus 1) when 8 or less | I |
| 0x70010ee36c | counts three non-zero 64-bit fields at +0x1b078 | I |
| 0x70010ee3a4 | returns field +0x261b0 when 4 or less else -1 | I |
| 0x70010ee3cc | reads index +0x1ae68 then tests flag 0x15 | I |
| 0x70010ee440 | reads index +0x1ae68 and merges flag 0x15 result | I |
| 0x70010ee4b8 | calls f_7000e600f0 with 0x17 and 2, then more lookups | I |
| 0x70010ee590 | tests flag 0x76 with index from +0x1ae68 | I |
| 0x70010ee5e4 | tests flag 1 then reads +0x1a000 block | I |
| 0x70010ee654 | tests flag 1 then reads fields at +0x1a000 | I |
| 0x70010ee6c4 | returns bit 1 of 32-bit field +0x2657c | I |
| 0x70010ee6e8 | tests counter at +0x1ae68 for minus one | I |
| 0x70010ee768 | tests counter at +0x1ae68 for minus one | I |
| 0x70010ee7e8 | tests field +0x1ae68 against 8 then resolves via map | I |
| 0x70010ee86c | tests flag 0x0c on object at block+0x10 | I |
| 0x70010ee8a8 | tests flag 0xb7 on object at block+0x10 | I |
| 0x70010ee8e4 | tests bit 0 of +0x26584 then calls f_7000e60090 | I |
| 0x70010ee938 | resolves +0x120 id in +0x998 map, reads +0x50 | I |
| 0x70010ee9b0 | returns bit 18 of 32-bit field +0x26584 | I |
| 0x70010ee9d4 | tests flag 0x3f on object at block+0x10 | I |
| 0x70010eea10 | tests flag 0x4a on object at block+0x10 | I |
| 0x70010eea4c | tests flag 0x0b on object at block+0x10 | I |
| 0x70010eea88 | returns bit 12 of 32-bit field +0x26584 | I |
| 0x70010eeaac | returns bit 13 of 32-bit field +0x26584 | I |
| 0x70010eead0 | returns bit 14 of 32-bit field +0x26584 | I |
| 0x70010eeaf4 | tests flag 0x18 on object at block+0x10 | I |
| 0x70010eeb30 | tests flag 0x1e on object at block+0x10 | I |
| 0x70010eeb6c | tests flag 0x1f on object at block+0x10 | I |
| 0x70010eeba8 | tests flag 0x20 on object at block+0x10 | I |
| 0x70010eebe4 | returns table entry at +0x1b68c indexed by +0x1adfc field | I |
| 0x70010eec24 | resolves id +0x2615c via f_700181a6bc, calls f_7001868ff8 | I |
| 0x70010eec74 | converts float at +0x1adf8 to int when set | I |
| 0x70010eecb4 | returns bit 1 of 32-bit field +0x26584 | I |
| 0x70010eecd8 | converts float at +0x1ae08 to int when set | I |
| 0x70010eed18 | tests field +0x1ae48 around range 5 then long dispatch | I |
| 0x70010eef18 | returns int from table +0x25f6c indexed by f_7000d1e7b8 | I |
| 0x70010eef60 | returns bit 59 of 64-bit field +0x2657c | I |
| 0x70010eef84 | returns bit 2 of +0x26584 unless bit 8 set | I |
| 0x70010eefb0 | returns 1 when bits 6 and 8 of +0x26584 clear | I |
| 0x70010eefe4 | returns field +0x1adec when 9 or less else -1 | I |
| 0x70010ef00c | reads index +0x1adec then resolves via f_7001844d48 | I |
| 0x70010ef0e0 | reads +0x1adec index, calls f_7001843da0 and f_700183bb94 | I |
| 0x70010ef168 | returns 1 or value gated by bit 2 of +0x26584 | I |
| 0x70010ef1b8 | tests whether +0x26584 word masked 0x124 equals 0x120 | I |
| 0x70010ef214 | returns bit 15 of 32-bit field +0x26584 | I |
| 0x70010ef238 | returns field +0x1adec when 9 or less else -1 | I |
| 0x70010ef260 | long dispatch on +0x1adec index with flag tests | I |
| 0x70010ef408 | reads byte +0x1adc4 when counter at +0x1ae68 set | I |
| 0x70010ef448 | indexes table at +0x1af0c by field +0x1adec | I |
| 0x70010ef488 | returns word +0x1adf0 gated by byte +0x1adf4 | I |
| 0x70010ef4c4 | returns 2-bit field at bits 9-10 of +0x2657c | I |
| 0x70010ef4e8 | scans +0x1adbc list for non-minus-one entries, sets flag | I |
| 0x70010ef5d0 | tests helper 0x13 then resolves label 0xc via f_700183eafc | I |
| 0x70010ef788 | gates on +0x26584 word then builds result with helpers | I |
| 0x70010ef8a0 | gates on +0x26584 word then builds result, saves vector | I |
| 0x70010ef9f0 | gates on +0x26584 word and builds value via f_700183eafc | I |
| 0x70010efb4c | gates on +0x26584 word and returns via f_70018263f8 | I |
| 0x70010efc60 | looks up key in +0x998 map via f_700181cbdc, dereferences | I |
| 0x70010efcc0 | resolves +0x120 id in +0x998 map, reads +0x50 | I |
| 0x70010efd38 | tests +0x1ae68 then resolves id in +0x998 map | I |
| 0x70010efe0c | resolves +0x120 id in +0x998 map, reads +0x50 | I |
| 0x70010efe84 | resolves id +0x2615c then reads two more fields | I |
| 0x70010efee0 | returns 1 when float at +0x25d38 exceeds -1.0 | I |
| 0x70010eff38 | compares float at +0x25d38 with -1.0 | I |
| 0x70010eff9c | tests float at +0x25d38 below 1.0 | I |
| 0x70010efff4 | compares floats at +0x25d38 and +0x25d54, then flags | I |
| 0x70010f0160 | formats the Perfect-rating string after f_7001678648 lookup | C |
| 0x70010f021c | returns 32-bit field +0x26594 | I |
| 0x70010f023c | tests bit 28 at +0x26584, calls f_700183eafc when set | I |
| 0x70010f02b0 | returns 1 when word +0x478 equals 2 | I |
| 0x70010f02cc | returns 1 when word +0x478 equals 9 | I |
| 0x70010f02e8 | returns 3 when pointer +0x1b060 is non-null | I |
| 0x70010f0330 | returns 3 when pointer +0x1b068 is non-null | I |
| 0x70010f0378 | returns 3 when pointer +0x1b070 is non-null | I |
| 0x70010f03c0 | returns bit 4 of 32-bit field +0x26584 | I |
| 0x70010f03e4 | tests whether bits 3-4 of +0x26018 are clear | I |
| 0x70010f040c | returns bit 9 of +0x26018, else 1 when bit 8 | I |
| 0x70010f043c | returns (+0x1ae44 minus 1) when 3 or less else -1 | I |
| 0x70010f0468 | resolves object at +0x1b080 and returns its field | I |
| 0x70010f04e4 | resolves object at +0x1b080 and returns field | I |
| 0x70010f0558 | returns (+0x1ae40 minus 1) when 3 or less else -1 | I |
| 0x70010f0584 | tests bit 25 of +0x26584 then reads +0x1b000 block | I |
| 0x70010f0648 | tests bit 25 of +0x26584 then reads +0x1b000 block | I |
| 0x70010f070c | resolves object at +0x1b080 and returns field | I |
| 0x70010f0788 | resolves object at +0x1b088 and returns field | I |
| 0x70010f0804 | tests bit 28 of +0x26584 then reads +0x1b000 block | I |
| 0x70010f0890 | tests bit 28 of +0x26584 then reads +0x1b000 block | I |
| 0x70010f091c | tests bit 11 at +0x26584 then reads bit +0x265b0 | I |
| 0x70010f0950 | returns int from table +0x25f54 indexed by f_7000d1e798 | I |
| 0x70010f0990 | resolves +0x6a0 id then +0x2615c entry via f_700184b140 | I |
| 0x70010f0a0c | resolves id +0x2615c then reads fields via f_7001843da0 | I |
| 0x70010f0a70 | returns byte +0x1aeab when 3 or less else -1 | I |
| 0x70010f0a98 | maps +0x261c4 index 6..0x49 to value, else 4 | I |
| 0x70010f0b2c | returns bit 8 of 32-bit field +0x25ffc | I |
| 0x70010f0b50 | returns 32-bit field +0x26230 | I |
| 0x70010f0b70 | resolves id +0x2615c then reads two more fields | I |
| 0x70010f0bcc | tests f_7000d1e798 result 1 and selects 1 or 2 | I |
| 0x70010f0c34 | gates on +0x26584 word then builds result with helpers | I |
| 0x70010f0d48 | map lookup at +0xda0 via f_700181cac4 then builds value | I |
| 0x70010f0e5c | tests bits 51 and 52 of +0x2657c, stores 1 | I |
| 0x70010f0ea4 | returns 1 when field +0x26170 equals 1 | I |
| 0x70010f0ecc | converts float at +0x25db8 to int | I |
| 0x70010f0ef0 | returns 32-bit field +0x261e4 | I |
| 0x70010f0f10 | returns 32-bit field +0x261e8 | I |
| 0x70010f0f30 | returns int from table +0x25f3c indexed by f_7000d1e7b8 | I |
| 0x70010f0f70 | resolves id +0x2615c then reads two more fields | I |
| 0x70010f0fcc | returns 1 when word +0x478 equals 12 | I |
| 0x70010f1000 | resolves constant 1 through +0x998 map and returns field | I |
| 0x70010f10c0 | returns bit 59 of 64-bit field +0x2658c | I |
| 0x70010f10e4 | resolves object at +0x1b060 and returns field | I |
| 0x70010f1160 | returns bit 1 of 16-bit field +0x1ae14 | I |
| 0x70010f1184 | returns bit 1 of 16-bit field +0x1ae24 | I |
| 0x70010f11a8 | returns bit 2 of 16-bit field +0x1ae14 | I |
| 0x70010f11cc | returns bit 2 of 16-bit field +0x1ae24 | I |
| 0x70010f11f0 | tests index +0x1ae08 then resolves through +0x998 map | I |
| 0x70010f127c | tests index +0x1ae18 then resolves through +0x998 map | I |
| 0x70010f1308 | returns 1 when word +0x478 equals 13 | I |
| 0x70010f1324 | tests helper f_7001824b74(0x13) result, then calls f_7001812c90 | I |
| 0x70010f13d8 | tests helper f_7001824b74(0x13) result, then calls f_7001812c90 | I |
| 0x70010f148c | tests helper 0x13 byte and reads +0xda8 list | I |
| 0x70010f1510 | checks pointer at +0x1b0a8 then resolves through calls | I |
| 0x70010f1610 | combines two predicate results before calling helper 0x15 | I |
| 0x70010f168c | big dispatch on helper 0x13 result with byte state checks | I |
| 0x70010f1838 | returns bit 47 of +0x2657c when +0x2658c bit 37 set | I |
| 0x70010f1868 | returns 1 when field +0x1ae6c is not -1 | I |
| 0x70010f1890 | returns 1 when field +0x1ae6c is not 6 | I |
| 0x70010f18b8 | returns 1 when field +0x1ae6c is not 7 | I |
| 0x70010f18e0 | returns true when global dword +0x1ae6c equals 8 | I |
| 0x70010f1908 | large state routine over global block +0x1a000, four helper calls | H |
| 0x70010f1d7c | extracts bit 3 of global dword +0x25ffc | I |
| 0x70010f1da0 | dispatches virtual slot vtable+0x100, stores inverted result | I |
| 0x70010f1de0 | returns true when this+0x478 equals 10 | I |
| 0x70010f1dfc | returns true when this+0x478 equals 0 | I |
| 0x70010f1e18 | returns true when this+0x478 equals 1 | I |
| 0x70010f1e34 | defaults result to 3, tail-dispatches virtual slot +0xf0 | I |
| 0x70010f1e80 | zeroes result, reads object +0x688 state 3, dispatches | I |
| 0x70010f1ef8 | absolute difference of two floats in block +0x818 | I |
| 0x70010f1f18 | queries menu index 3 in array +0x998, stores result | I |
| 0x70010f1f78 | queries menu index 5 in array +0x998, stores result | I |
| 0x70010f1fd8 | queries menu index 4 in array +0x998, stores result | I |
| 0x70010f2038 | queries menu index 6 in array +0x998, stores result | I |
| 0x70010f2098 | queries menu index 7 in array +0x998, stores result | I |
| 0x70010f20f8 | queries menu index 8 in array +0x998, stores result | I |
| 0x70010f2158 | queries +0x998 entry by field +0x120, id 0x28 | I |
| 0x70010f21a4 | large lookup from global +0x2615c via object +0xda0 | H |
| 0x70010f24f8 | looks up global +0x2615c, stores zero result | I |
| 0x70010f2584 | looks up global +0x26198, stores zero result | I |
| 0x70010f2610 | looks up global +0x2615c then f_7001869c30 conversion | I |
| 0x70010f26a8 | large read of global +0x2615c through +0xda0 | H |
| 0x70010f28e0 | large read of global +0x26198 through +0xda0 | H |
| 0x70010f2a84 | checks +0x1ae68 equals 8 then queries menu entry | I |
| 0x70010f2b84 | returns 0 unless pointer at +0x1b060 is set | I |
| 0x70010f2ca8 | tests bit 23 of +0x26584, then formats result | I |
| 0x70010f2d34 | +0x2615c lookup then f_7001869c30 conversion | I |
| 0x70010f2dcc | +0x26198 lookup, stores looked-up value | I |
| 0x70010f2e28 | +0x2615c lookup then f_700186a724 conversion | I |
| 0x70010f2e8c | reads +0x1adf8, zeroes result, then looks up | I |
| 0x70010f2f30 | +0x2615c lookup through object +0xda0 | I |
| 0x70010f2fc4 | +0x2615c lookup through object +0xda0 | I |
| 0x70010f3058 | reads +0x1ae08 field, then does menu lookup | I |
| 0x70010f311c | reads +0x1ae18 field, then does menu lookup | I |
| 0x70010f31e4 | checks list +0x1ae08+0x258, returns 2 or entry | I |
| 0x70010f3240 | tests bit 1 of halfword +0x1ae14 when list set | I |
| 0x70010f327c | checks list +0x1ae18+0x248, returns 2 or entry | I |
| 0x70010f32d8 | tests bit 1 of halfword +0x1ae24 when list set | I |
| 0x70010f3314 | checks list +0x1ae18+0x250, returns 2 or entry | I |
| 0x70010f3370 | tests bit 1 of halfword +0x1ae24 when list set | I |
| 0x70010f33ac | reads pointer +0x338 then builds formatted lookup | H |
| 0x70010f3624 | reads pointer +0x338 then builds formatted lookup | H |
| 0x70010f387c | reads +0x778 pointer, queries fields +0x120 and +0x338 | I |
| 0x70010f3918 | reads +0x778 pointer, queries +0x120 and +0x338 via d1cd98 | I |
| 0x70010f39b4 | selects 0x261e0, 1 or -1 from +0x26584 bits | I |
| 0x70010f3a0c | gathers state through five helpers, stores combined value | I |
| 0x70010f3aa8 | returns low byte from f_7001824b74(8) | I |
| 0x70010f3ad4 | reads global dword +0x261a8 into result | I |
| 0x70010f3af4 | returns 2 or 1 from count at +0x1adf8 | I |
| 0x70010f3b5c | tests flag 0x4a on state block +0x10 | I |
| 0x70010f3b98 | returns 2 or 1 from count at +0x1ae08 | I |
| 0x70010f3c00 | reads +0x1ae68, tests flag 0x12, stores result | I |
| 0x70010f3c54 | tests flag 0x12 after incrementing +0x1ae68 count | I |
| 0x70010f3d54 | queries menu index 2 in array +0x998 | I |
| 0x70010f3dac | resolves +0x2615c then calls f_7001868ff8 | I |
| 0x70010f3dfc | compares float +0x25d38 with base float, stores flag | I |
| 0x70010f3e48 | compares float +0x25d3c with base float, stores flag | I |
| 0x70010f3e94 | compares float +0x25d40 with base float, stores flag | I |
| 0x70010f3ed8 | compares float +0x25d54 with float at +0xc | I |
| 0x70010f3f28 | compares float +0x25d58 with float at +0xc | I |
| 0x70010f3f78 | compares float +0x25d5c with float at +0xc | I |
| 0x70010f3fc8 | combines three helpers then looks up +0x26198 | I |
| 0x70010f4048 | returns byte +0x1aea8 when equal to 11, else -1 | I |
| 0x70010f4070 | returns byte +0x1aea9 when equal to 6, else -1 | I |
| 0x70010f4098 | returns byte +0x1aeaa when equal to 3, else -1 | I |
| 0x70010f40c0 | returns byte +0x1aeab when equal to 3, else -1 | I |
| 0x70010f40e8 | calls f_7000d81dd8, returns byte at +0x1a | I |
| 0x70010f4110 | +0x2615c lookup then f_7001843ca8 and f_70017c146c | I |
| 0x70010f4194 | +0x2615c lookup then f_7001843ca8 and f_70017c146c | I |
| 0x70010f4218 | +0x2615c lookup then f_7001843ca8 and f_70017c146c | I |
| 0x70010f429c | tests flag 0x21 on state block +0x10 | I |
| 0x70010f42d8 | returns sign bit of global dword +0x26584 | I |
| 0x70010f42fc | indexes table +0x6b8 by field +0x120, stores field | I |
| 0x70010f4384 | indexes table +0x6b8 by field +0x120, stores field | I |
| 0x70010f440c | reads global dword +0x26220 into result | I |
| 0x70010f442c | combines field +0x120 with helpers into a lookup | I |
| 0x70010f4508 | returns bit 0 of dword +0x26587 | I |
| 0x70010f452c | returns +0x1ae58 minus 1 when at most 4 | I |
| 0x70010f4560 | calls f_70018688e4 on byte +0x680, masks 0xfd | I |
| 0x70010f45a4 | tests +0x798 object via f_7000d7412c, else sets bit 2 | I |
| 0x70010f45f4 | queries +0xda0 through f_700181cbdc into out param | I |
| 0x70010f464c | maps enum +0x25ea4 through word table +0x26148 | I |
| 0x70010f4688 | maps enum +0x25ea8 through word table +0x2614c | I |
| 0x70010f46c4 | reads count +0x6a0 and +0x26168, formats result | I |
| 0x70010f4798 | returns byte at +0x900 offset 0x6ae or 0xd6f | I |
| 0x70010f47cc | queries field +0x120 via f_700076e640 then formats | I |
| 0x70010f4864 | reads byte 2 of +0x6b8 row, stride 0x13 | I |
| 0x70010f48d8 | stores +0x1ae70 only when it is at most 8 | I |
| 0x70010f4900 | when +0x1b060 pointer set, builds menu lookup | I |
| 0x70010f4980 | when +0x1b068 pointer set, builds menu lookup | I |
| 0x70010f4a00 | when +0x1b070 pointer set, builds menu lookup | I |
| 0x70010f4a80 | returns byte at +0x900+0x6c1 chosen by +0x6a0 | I |
| 0x70010f4ab4 | returns byte at +0x900+0x6d4 chosen by +0x6a0 | I |
| 0x70010f4aec | returns byte at +0x900+0x6e7 chosen by +0x6a0 | I |
| 0x70010f4b24 | returns byte at +0x900+0x6fa chosen by +0x6a0 | I |
| 0x70010f4b5c | returns byte at +0x900+0x70d chosen by +0x6a0 | I |
| 0x70010f4b94 | returns byte at +0x900+0x720 chosen by +0x6a0 | I |
| 0x70010f4bcc | returns byte at +0x900+0x733 chosen by +0x6a0 | I |
| 0x70010f4c04 | returns byte at +0x900+0x746 chosen by +0x6a0 | I |
| 0x70010f4c3c | returns byte at +0x900+0x759 chosen by +0x6a0 | I |
| 0x70010f4c74 | +0x26198 lookup then f_7001843da0 and f_700183bb94 | I |
| 0x70010f4cd8 | returns true when +0x1ae68 is 8 or 6 | I |
| 0x70010f4d08 | tests flag 2 on state block +0x10 | I |
| 0x70010f4d44 | +0x26198 lookup then f_700183f6e4 and f_700183eafc | I |
| 0x70010f4da8 | returns true when bit 30 of +0x26584 is clear | I |
| 0x70010f4dd0 | formats +0x26198 through f_700181a81c and f_700183aab0 | I |
| 0x70010f4e80 | reads +0x26168 and count +0x6a0, formats result | I |
| 0x70010f4f60 | queries menu index 6 then f_700183bb94 conversion | I |
| 0x70010f4fb4 | queries menu index 7 then f_700183bb94 conversion | I |
| 0x70010f5008 | queries menu index 8 then f_700183bb94 conversion | I |
| 0x70010f505c | indexes array +0x460 by +0x6a0, bounded by 1 | I |
| 0x70010f509c | indexes array +0x460 by +0x6a0, bounded by 1 | I |
| 0x70010f50dc | tests flag 0xd8 on state block +0x10 | I |
| 0x70010f5118 | compares two pointers in +0x1b048 list | I |
| 0x70010f5150 | +0x2615c lookup then f_7001868ff8 on six registers | I |
| 0x70010f51e4 | returns bit 0 of f_70000aa920 result | I |
| 0x70010f520c | returns bit 0 of f_70000aa990 result | I |
| 0x70010f5234 | calls f_7000ed2780 then f_7000ede6f0 with 2,1 | I |
| 0x70010f5264 | maps enum +0x1ae60 through table +0x1afcc | I |
| 0x70010f52a4 | tests flag 0x2c, then derives stored value | I |
| 0x70010f5300 | tests flag 0x1d on state block +0x10 | I |
| 0x70010f533c | when bit 11 of +0x26584 set, calls f_7001675a0c | I |
| 0x70010f53a0 | tests flag 0x1c on state block +0x10 | I |
| 0x70010f53dc | tests flag 0x1c on state block +0x10 | I |
| 0x70010f5418 | clamps f_7000e60150(0x1c) minus 6 to 3 | I |
| 0x70010f5460 | +0x261f4 lookup through object +0xda0 | I |
| 0x70010f54c8 | multiplies floats at +0x28 and +0x30 with fma | I |
| 0x70010f5518 | converts float +0x25dcc to integer | I |
| 0x70010f553c | +0x2628c lookup through object +0xda0 | I |
| 0x70010f55a4 | returns true when this+0x478 equals 6 | I |
| 0x70010f55c0 | tests enum +0xe00 against 6, 8 and 1 | I |
| 0x70010f55f4 | checks object +0x688 state +0x20 equals 3 | I |
| 0x70010f5690 | checks +0xb70 object fields +0x20=3 and +0x24=4 | I |
| 0x70010f57f4 | queries field +0x120, calls f_700070ce04 for result | I |
| 0x70010f5850 | queries field +0x120, calls f_700070ce04 for result | I |
| 0x70010f58ac | when pointer +0x1b088 set, formats via f_700183f6e4 | I |
| 0x70010f5918 | queries entry 2, then +0x998 lookup and format | I |
| 0x70010f5978 | returns true when this+0x478 equals 2 | I |
| 0x70010f5994 | reads +0x1ae38 and +0x26000 block, formats | I |
| 0x70010f5a34 | combines f_700076c6b0 and f_700076cef0 results | I |
| 0x70010f5a60 | combines field +0x120 with helpers, stores byte | I |
| 0x70010f5b38 | combines field +0x120 with helpers, stores byte | I |
| 0x70010f5c14 | combines field +0x120 with helpers, stores byte | I |
| 0x70010f5cf0 | returns f_70002059d0 result plus one | I |
| 0x70010f5d24 | queries id 0x3e of +0x788 field on +0xda0 | I |
| 0x70010f5d74 | queries id 0x42 of +0x788 field on +0xda0 | I |
| 0x70010f5ddc | tests flag 0x22, then stores derived value | I |
| 0x70010f5e38 | tests flag 0x22, then stores derived value | I |
| 0x70010f5e94 | +0x2615c lookup then f_700183f6e4 and f_700183e8e0 | I |
| 0x70010f5ef0 | +0x2615c lookup then f_700183e8e0, stores zero | I |
| 0x70010f5f60 | returns true when f_7001824b74(0) equals 4 | I |
| 0x70010f5f94 | loops f_7001824b74(0x13) until 1, calls f_7001812590 | I |
| 0x70010f6054 | when bit 28 of +0x26584 set, runs lookup | I |
| 0x70010f60bc | when bit 28 of +0x26584 set, runs lookup | I |
| 0x70010f6124 | returns halfword +0x32 of object +0xda8 plus one | I |
| 0x70010f6178 | queries id 0x28 on +0xda0, formats result | I |
| 0x70010f6200 | queries id 0x5 on +0xda0, formats result | I |
| 0x70010f6288 | queries id 0x8 on +0xda0, formats result | I |
| 0x70010f6304 | queries id 0x4c on +0xda0, formats result | I |
| 0x70010f638c | reads list +0x1b078+0x30 and queries entry | I |
| 0x70010f6470 | when pointer +0x1b0b0 set, formats via f_700181c83c | I |
| 0x70010f651c | reads +0x1adf8, adds one, then menu lookup | I |
| 0x70010f65a4 | dispatches virtual +0x170 on +0x798 object | I |
| 0x70010f65e8 | queries field +0x120 with mode 2 via f_700070ce04 | I |
| 0x70010f6638 | queries field +0x120 with mode 2 via f_700070ce04 | I |
| 0x70010f6688 | queries field +0x120 with mode 1 via f_700070ce04 | I |
| 0x70010f66d8 | queries field +0x120 with mode 1 via f_700070ce04 | I |
| 0x70010f6740 | queries field +0x120 with mode 3 via f_700070ce04 | I |
| 0x70010f6790 | queries field +0x120 with mode 4 via f_700070ce04 | I |
| 0x70010f67e0 | lazily creates +0xc40 object, sets state 0 | I |
| 0x70010f6838 | lazily creates +0xc40 object, sets state 1 | I |
| 0x70010f6890 | lazily creates +0xc40 object, sets state from arg | I |
| 0x70010f68f0 | reads +0x26584 then calls five helpers | I |
| 0x70010f6a30 | reads +0x26584 then calls five helpers | I |
| 0x70010f6b64 | indexes dword table +0x25f18 by field +0x120 | I |
| 0x70010f6ba8 | +0x26198 lookup then f_700183f6e4 and f_700183eafc | I |
| 0x70010f6c04 | +0x26198 lookup then f_700183f6e4 and f_700183eafc | I |
| 0x70010f6c60 | +0x26198 lookup then f_700183f6e4 and f_700183eafc | I |
| 0x70010f6cbc | formats +0x26198 via f_700181a81c and f_700183aab0 | I |
| 0x70010f6d6c | returns byte at +0x900+0x6c1 chosen by +0x120 | I |
| 0x70010f6db4 | returns byte at +0x900+0x6d4 chosen by +0x120 | I |
| 0x70010f6e00 | returns byte at +0x900+0x6e7 chosen by +0x120 | I |
| 0x70010f6e4c | returns byte at +0x900+0x6fa chosen by +0x120 | I |
| 0x70010f6e98 | returns byte at +0x900+0x70d chosen by +0x120 | I |
| 0x70010f6ee4 | returns byte at +0x900+0x720 chosen by +0x120 | I |
| 0x70010f6f30 | returns byte at +0x900+0x733 chosen by +0x120 | I |
| 0x70010f6f7c | returns byte at +0x900+0x746 chosen by +0x120 | I |
| 0x70010f6fc8 | returns byte at +0x900+0x759 chosen by +0x120 | I |
| 0x70010f7014 | +0x26198 lookup through object +0xda0 | I |
| 0x70010f7084 | +0x2615c lookup through object +0xda0 | I |
| 0x70010f70f4 | +0x26198 lookup then f_700183f6e4 and f_700183eafc | I |
| 0x70010f7150 | +0x26198 lookup then f_700183f6e4 and f_700183eafc | I |
| 0x70010f71ac | tests flag 0x2a on state block +0x10 | I |
| 0x70010f71e8 | tests flag 0x7d on state block +0x10 | I |
| 0x70010f7224 | tests flag 0x9f, then derives stored value | I |
| 0x70010f7290 | tests flag 0x2e on state block +0x10 | I |
| 0x70010f72cc | tests flag 0x26 on state block +0x10 | I |
| 0x70010f7308 | tests flag 0x27 on state block +0x10 | I |
| 0x70010f7344 | tests flag 0x44, then stores derived value | I |
| 0x70010f739c | tests flag 0x41 on state block +0x10 | I |
| 0x70010f73d8 | queries option 0xe via f_7000e60090, stores its low bit | I |
| 0x70010f7414 | queries option 0x2d via f_7000e60090, stores its low bit | I |
| 0x70010f7450 | queries option 0x13 via f_7000e60090, stores its low bit | I |
| 0x70010f748c | queries option 0x33 via f_7000e60090, stores its low bit | I |
| 0x70010f74c8 | queries option 0x34 via f_7000e60090, stores its low bit | I |
| 0x70010f7504 | tests option 0x23 then follows f_7000e60150 path | I |
| 0x70010f7560 | queries option 0xf via f_7000e60090, stores its low bit | I |
| 0x70010f759c | tests option 0x22 then reads value via f_7000e60150 | I |
| 0x70010f7624 | tests option 0x22 then reads value via f_7000e60150 | I |
| 0x70010f76ac | tests option 0x1b, returns 0 when unset | I |
| 0x70010f7704 | queries option 0x2f via f_7000e60090, stores its low bit | I |
| 0x70010f7740 | extracts bit 49 of 64-bit field at data+0x2657c | I |
| 0x70010f7764 | queries option 0x30 via f_7000e60090, stores its low bit | I |
| 0x70010f77a0 | queries option 0x31 via f_7000e60090, stores its low bit | I |
| 0x70010f77dc | queries option 0x32 via f_7000e60090, stores its low bit | I |
| 0x70010f7818 | queries option 0x10 via f_7000e60090, stores its low bit | I |
| 0x70010f7854 | queries option 0x11 via f_7000e60090, stores its low bit | I |
| 0x70010f7890 | null-tests pointer at data+0x1b060, then queries f_7000e60090 | I |
| 0x70010f790c | null-tests pointer at data+0x1b068, then queries f_7000e60090 | I |
| 0x70010f7988 | queries option 9 via f_7000e60090, stores its low bit | I |
| 0x70010f79c4 | queries option 0xa via f_7000e60090, stores its low bit | I |
| 0x70010f7a00 | queries option 6 via f_7000e60090, stores its low bit | I |
| 0x70010f7a3c | queries option 7 via f_7000e60090, stores its low bit | I |
| 0x70010f7a78 | queries option 8 via f_7000e60090, stores its low bit | I |
| 0x70010f7ab4 | queries option 0x35 via f_7000e60090, stores its low bit | I |
| 0x70010f7af0 | looks up id at data+0x2615c in the +0xda0 table | I |
| 0x70010f7b78 | tests option 0x35, returns 0 when clear | I |
| 0x70010f7bd4 | extracts bit 33 of 64-bit field at data+0x26584 | I |
| 0x70010f7bf8 | calls f_70002e2348 then f_70002ed86c, stores result | I |
| 0x70010f7c20 | builds 17-bit mask from bit count read at +0x8 | I |
| 0x70010f7cb8 | queries option 0x7e via f_7000e60090 and branches | I |
| 0x70010f7cfc | tests bit 26 of +0x460 object, then f_700183e8e0 | I |
| 0x70010f7d70 | tests bit 26 of +0x460 object, then f_700183e8e0 | I |
| 0x70010f7de4 | queries option 5 via f_7000e60090, stores its low bit | I |
| 0x70010f7e20 | guards pointer at +0x1b060, gathers via f_700184aca0 | I |
| 0x70010f7ec4 | reads id at +0x120, gathers entries via f_700184abb4 | I |
| 0x70010f7f50 | extracts bit 11 of 32-bit field at data+0x25ffc | I |
| 0x70010f7f74 | looks up id at data+0x2615c via f_700183e8e0 | I |
| 0x70010f7fd0 | looks up id at data+0x2615c and scans its entries | I |
| 0x70010f806c | resolves +0x998 collection, searches +0x50 via f_700184aca0 | I |
| 0x70010f80e4 | queries option 0x36 via f_7000e60090, stores its low bit | I |
| 0x70010f8120 | queries option 0x37 via f_7000e60090, stores its low bit | I |
| 0x70010f815c | checks f_7001824b74(0) equals 4, then tests +0x2615c | I |
| 0x70010f81d4 | checks f_7001824b74(0) equals 4, then tests +0x2615c | I |
| 0x70010f824c | checks f_7001824b74(0) equals 4, then tests +0x2615c | I |
| 0x70010f82c4 | checks f_7001824b74(0) equals 4, then tests +0x2615c | I |
| 0x70010f8338 | resolves entry via f_700181c83c, presence check f_700185d9b0 | I |
| 0x70010f83c0 | resolves entry then reads value via f_700185d9b0 | I |
| 0x70010f8428 | maps side id at +0x120 to 1/2, calls f_70007679b4 | I |
| 0x70010f84c4 | counts entries matching key 0x4f via f_700185dcb0 | I |
| 0x70010f8514 | counts entries matching key 0x4f via f_700185dcb0 | I |
| 0x70010f85a0 | calls f_7000ede6f0(1,1) after f_7000ed2780 | I |
| 0x70010f85d0 | gathers two singletons and looks up via f_700184aecc | I |
| 0x70010f86d4 | maps value at data+0x25ea0 in 2..16 to enum | I |
| 0x70010f873c | returns byte at +0x29 of f_7000d81dd8 result | I |
| 0x70010f8764 | returns byte at +0x28 of f_7000d81dd8 result | I |
| 0x70010f878c | counts key 7 entries via f_700184b840 | I |
| 0x70010f87cc | counts key 7 entries via f_700184b840 | I |
| 0x70010f880c | counts key 0xb entries via f_700184b840 | I |
| 0x70010f884c | counts key 0xb entries via f_700184b840 | I |
| 0x70010f888c | returns 32-bit field at data+0x25e84 | I |
| 0x70010f88ac | indexes packed table at +0x6b8 by half count, returns byte | I |
| 0x70010f8938 | decodes bitfields 28-29 and 25-27 of +0x460 object word | I |
| 0x70010f89a4 | returns 32-bit field at data+0x26598 | I |
| 0x70010f89c4 | branches on state at +0x26218, returns enum 5 | I |
| 0x70010f8aa8 | divides field +0x13c by +0x338, returns 0 or 1 | I |
| 0x70010f8ae4 | sums counts from +0x788 and +0x6b8 via f_7000ede910 | I |
| 0x70010f8ba8 | selects 32-bit field at data+0x25f34 by low flag | I |
| 0x70010f8bf0 | tests bit 26 of +0x26584, then f_700183e8e0 | I |
| 0x70010f8c64 | tests bit 26 of +0x26584, then f_700183e8e0 | I |
| 0x70010f8cd8 | reads manager via f_70002ea384, looks up with f_700181a6bc | I |
| 0x70010f8dcc | guards pointer at +0x1b060, looks up via f_700184aca0 | I |
| 0x70010f8e7c | queries list at +0x880 via f_7001877f1c then looks up | I |
| 0x70010f8ed8 | queries list at +0x880 via f_70018782c8 then looks up | I |
| 0x70010f8f40 | iterates +0xda0 entries via f_7001849974 and f_700184bf70 | I |
| 0x70010f90d8 | returns state 2 and fills local via f_700076e640 | I |
| 0x70010f9194 | selects 32-bit field at data+0x25f64 via f_7000d1e798 | I |
| 0x70010f91d8 | tests flag word at +0x26584, looks up via f_700183aab0 | I |
| 0x70010f9294 | looks up id at data+0x26198 via f_700183eafc | I |
| 0x70010f92f0 | returns low bit of byte at data+0x26583 | I |
| 0x70010f9318 | looks up id at data+0x26198 and scans its entries | I |
| 0x70010f93c4 | tests nonzero field +0xd8 of f_7000ed2780 result | I |
| 0x70010f9404 | looks up id at data+0x26198 via f_700183eafc | I |
| 0x70010f9460 | looks up id at data+0x26198 via f_700183eafc | I |
| 0x70010f94bc | extracts bit 57 of 64-bit field at data+0x2657c | I |
| 0x70010f94e0 | extracts bit 58 of 64-bit field at data+0x2657c | I |
| 0x70010f9504 | returns 32-bit field at data+0x25e88 | I |
| 0x70010f9524 | extracts bit 55 of 64-bit field at data+0x2657c | I |
| 0x70010f9548 | decodes bitfields of +0x2657c, defaults to 3 | I |
| 0x70010f95ac | checks f_7001824b74(0x13) equals 3, builds value | I |
| 0x70010f96a0 | checks f_7001824b74(0x13) equals 3, builds value | I |
| 0x70010f9764 | checks f_7001824b74(0x13) equals 3, then f_7001853010 | I |
| 0x70010f9828 | checks f_7001824b74(0x13) equals 3, then f_700076b958 | I |
| 0x70010f98dc | checks f_7001824b74(0x13) equals 3, builds value | I |
| 0x70010f99a0 | looks up id at data+0x26198 via f_700183eafc | I |
| 0x70010f99fc | tests bit 26 of +0x26584, looks up via f_700183eafc | I |
| 0x70010f9a70 | looks up id at data+0x26198 and scans entries | I |
| 0x70010f9b0c | looks up id at data+0x26198 and scans entries | I |
| 0x70010f9ba8 | resolves handle at +0xda0, tests byte +0xa2 of result | I |
| 0x70010f9c10 | builds a string with operator new[], f_700107bcd0, then frees | C |
| 0x70010f9d00 | allocates 0x800 bytes with operator new[], fills, frees | C |
| 0x70010f9de0 | indexes packed table at +0x818 by count at +0x20 | I |
| 0x70010f9e58 | extracts bit 21 of 32-bit field at data+0x26584 | I |
| 0x70010f9e80 | returns 1 when 32-bit field at +0x1414 is nonzero | I |
| 0x70010f9ea0 | maps (field-2) through mask 0xf7f to a table entry | I |
| 0x70010f9ee0 | tests bit 26 of +0x460 object, then f_700183e8e0 | I |
| 0x70010f9f54 | resolves entry via f_700181c83c, then f_700184bf70 on +0x50 | I |
| 0x70010f9fc0 | queries option 0x38 via f_7000e60090, stores its low bit | I |
| 0x70010fa000 | allocates 0x800 bytes with operator new[], fills, frees | C |
| 0x70010fa0d8 | returns 0 or 1 from signed field at +0x25dc8 | I |
| 0x70010fa134 | forwards a 32-bit id to data+0xbec container via f_7000e5fdd0 | I |
| 0x70010fa178 | forwards value and id at +0x120 to f_7000e5fe80 | I |
| 0x70010fa1c4 | forwards value and id at +0x120 to f_7000e5fe80 | I |
| 0x70010fa210 | forwards value and +0x6b8 count to f_7000e5fe30 | I |
| 0x70010fa264 | queries container via f_7000e5fed0 using +0x6b8 count | I |
| 0x70010fa2c8 | builds list from +0x6b8 counts using f_70001f... calls | I |
| 0x70010fa57c | selects 32-bit field at data+0x25f5c by low flag | I |
| 0x70010fa5c4 | selects 32-bit field at data+0x25f5c by low flag | I |
| 0x70010fa60c | reads +0x168 object, returns field 0 when +0x10c<=4 | I |
| 0x70010fa654 | reads +0x168 object, returns field +0x4 when +0x10c<=4 | I |
| 0x70010fa69c | inverts field at +0x26584, filters via f_7000768334 | I |
| 0x70010fa72c | inverts field at +0x26584, filters via f_7000768334 | I |
| 0x70010fa7bc | filters inverted +0x26584 flags for team id +0x120 | I |
| 0x70010fa878 | decodes inverted flags at +0x26584 with f_7000768334 | I |
| 0x70010fa91c | builds flag vector via f_70007682ec and f_70007697c4 | I |
| 0x70010faa3c | builds flag vector via f_70007682ec and f_70007697c4 | I |
| 0x70010fab5c | returns 32-bit field at data+0x25dd8 | I |
| 0x70010fab7c | reads state at +0x26178 and returns a mapped value | I |
| 0x70010fac30 | counts entries matching key 0x3a via f_700185dcb0 | I |
| 0x70010facbc | maps state at +0x26218 to enum, default 5 | I |
| 0x70010fada4 | asks f_7001085b30 whether object at +0x798 is active | I |
| 0x70010fade0 | switches on type field +0x20 of object at +0x798 | I |
| 0x70010faea8 | looks up id at +0x26198, returns 0.0 when absent | I |
| 0x70010faf18 | looks up id at +0x26198, returns 0.0 when absent | I |
| 0x70010faf88 | looks up id at +0x26198, returns 0.0 when absent | I |
| 0x70010faff8 | tests bit 28 of +0x26584, then f_7000767adc lookup | I |
| 0x70010fb074 | tests bit 28 of +0x26584, then f_7000767adc lookup | I |
| 0x70010fb0f0 | tests sign bit of +0x26164, then f_700184abb4 | I |
| 0x70010fb1bc | tests sign bit of +0x26164, then f_700184abb4 | I |
| 0x70010fb288 | looks up id at data+0x2615c via f_700183e8e0 | I |
| 0x70010fb2e4 | looks up id at data+0x2615c via f_700183e8e0 | I |
| 0x70010fb340 | looks up id at +0x2615c, returns 0.0 when absent | I |
| 0x70010fb3b0 | looks up id at +0x2615c, returns 0.0 when absent | I |
| 0x70010fb420 | looks up id at data+0x26198 and scans entries | I |
| 0x70010fb4bc | looks up id at data+0x26198 via f_700183eafc | I |
| 0x70010fb518 | looks up id at data+0x26198 via f_700183eafc | I |
| 0x70010fb574 | looks up id at data+0x26198 via f_700183eafc | I |
| 0x70010fb5d0 | looks up id at data+0x26198 via f_700183eafc | I |
| 0x70010fb62c | looks up id at +0x26198, returns 0.0 when absent | I |
| 0x70010fb69c | indexes +0x6b8 table by state at +0x120 | I |
| 0x70010fb724 | builds list from +0x6b8 counts using f_70001f... calls | I |
| 0x70010fb9d8 | extracts bit 34 of 64-bit field at data+0x26584 | I |
| 0x70010fb9fc | returns 1 when field at data+0x1ae84 equals 4 | I |
| 0x70010fba28 | returns 1 when field at data+0x1ae84 equals 3 | I |
| 0x70010fba54 | combines counts from +0x788 and +0x6b8 via f_7000ede910 | I |
| 0x70010fbb18 | resolves object via f_70008e0510, then f_70008c9790 | I |
| 0x70010fbbd8 | resolves object via f_70008e0510, then f_70008c9790 | I |
| 0x70010fbc98 | maps id +0x120 to 1/2, then f_70008e0510/f_70008c9790 | I |
| 0x70010fbd64 | maps id +0x120 to 1/2, then f_70008e0510/f_70008c9790 | I |
| 0x70010fbe30 | returns byte at +0x176 of f_70002803f0 result or 0 | I |
| 0x70010fbe60 | returns 1 when field at data+0x25f20 equals 2 | I |
| 0x70010fbe8c | resolves handle via f_700181cbdc then decodes with f_700183aab0 | I |
| 0x70010fbf1c | returns 32-bit field at data+0x2622c | I |
| 0x70010fbf3c | looks up id at +0x26198 and walks entries via f_7001843da0 | I |
| 0x70010fc16c | maps field at data+0x25ea0, value 8 becomes 0 | I |
| 0x70010fc1c0 | queries lists at +0x880 via f_70018781a0 and f_7001877e9c | I |
| 0x70010fc228 | calls virtual slot +0xf8 of object at +0xb40, stores bit | I |
| 0x70010fc264 | calls f_7000ede814(1) after f_7000ed2780 | I |
| 0x70010fc290 | calls f_7000ede814(2) after f_7000ed2780 | I |
| 0x70010fc2bc | calls f_7000ede814(3) after f_7000ed2780 | I |
| 0x70010fc2e8 | calls f_7000ede814(4) after f_7000ed2780 | I |
| 0x70010fc314 | calls f_7000ede814(5) after f_7000ed2780 | I |
| 0x70010fc340 | calls f_7000ede814(6) after f_7000ed2780 | I |
| 0x70010fc36c | compares two floats at +0x25d3c/+0x25d58 against 2.0 | I |
| 0x70010fc44c | queries option 0x3e via f_7000e60090, stores its low bit | I |
| 0x70010fc488 | queries option 0x3f via f_7000e60090, stores its low bit | I |
| 0x70010fc4c4 | queries option 0x40 via f_7000e60090, stores its low bit | I |
| 0x70010fc500 | queries option 0x42 via f_7000e60090, stores its low bit | I |
| 0x70010fc53c | queries option 0x4b via f_7000e60090, stores its low bit | I |
| 0x70010fc578 | tests option 0x4d, builds value when unset | I |
| 0x70010fc5e4 | queries option 0x58 via f_7000e60090, stores its low bit | I |
| 0x70010fc620 | tests option 0x4f, builds value when unset | I |
| 0x70010fc68c | tests option 0x6b, then f_7000e60150 compared with 4 | I |
| 0x70010fc758 | queries option 0x6d via f_7000e60090, stores its low bit | I |
| 0x70010fc794 | queries option 0x6e via f_7000e60090, stores its low bit | I |
| 0x70010fc7d0 | queries option 0x3a via f_7000e60090, stores its low bit | I |
| 0x70010fc80c | tests low bit of byte at data+0x26019, then queries option | I |
| 0x70010fc8bc | queries option 0x68 via f_7000e60090, stores its low bit | I |
| 0x70010fc8f8 | queries option 0x69 via f_7000e60090, stores its low bit | I |
| 0x70010fc934 | queries option 0x57 via f_7000e60090, stores its low bit | I |
| 0x70010fc970 | queries option 0x6c via f_7000e60090, stores its low bit | I |
| 0x70010fc9ac | queries option 0x6f via f_7000e60090, stores its low bit | I |
| 0x70010fc9e8 | queries option 0x70 via f_7000e60090, stores its low bit | I |
| 0x70010fca24 | queries option 0x71 with value 3 via f_7000e600f0 | I |
| 0x70010fca84 | queries option 0x72 with value 5 via f_7000e600f0 | I |
| 0x70010fcae4 | loads table entry 0x25 via f_70018659a8 then f_7001865984 | I |
| 0x70010fcb10 | loads table entry 0x26 via f_70018659a8 then f_7001865984 | I |
| 0x70010fcb3c | loads table entry 0x27 via f_70018659a8 then f_7001865984 | I |
| 0x70010fcb68 | loads table entry 0x28 via f_70018659a8 then f_7001865984 | I |
| 0x70010fcb94 | sets flag from bytes +0x75/+0x79 of object at +0xab0 | I |
| 0x70010fcbc0 | property getter id 0x73; stores low bit of result | I |
| 0x70010fcbfc | property getter id 0x74; stores low bit of result | I |
| 0x70010fcc38 | property getter id 0x75; stores low bit of result | I |
| 0x70010fcc74 | property getter id 0x78; stores low bit of result | I |
| 0x70010fccb0 | property getter id 0x79; stores low bit of result | I |
| 0x70010fccec | property getter id 0x7a; stores low bit of result | I |
| 0x70010fcd28 | property getter id 0x7b; stores low bit of result | I |
| 0x70010fcd64 | property getter id 0x7c; stores low bit of result | I |
| 0x70010fcda0 | tests qword slot 0x1b0a8; exits null else calls f_700181a6bc | I |
| 0x70010fce0c | tests qword slot 0x1b0a8; exits null else calls f_700181a6bc | I |
| 0x70010fce78 | tests qword slot 0x1b0a8; exits null else calls f_700181a6bc | I |
| 0x70010fcee4 | stores 0, tests slot 0x1b0a8, calls f_700183eafc | I |
| 0x70010fcf4c | stores 0, tests slot 0x1b0a8, calls f_700183eafc | I |
| 0x70010fcfb8 | stores 0, tests slot 0x1b0a8, calls f_700183eafc | I |
| 0x70010fd020 | stores value 5, then 86-op path through slot 0x1b0a8 | I |
| 0x70010fd198 | tests byte +0x7a then slot 0x1b0b0, sets 1 | I |
| 0x70010fd1d8 | calls f_7001824b74(0x13); branches when byte equals 6 | I |
| 0x70010fd2a0 | calls f_7001824b74(0x13); branches when byte equals 6 | I |
| 0x70010fd368 | calls f_7001824b74(0x13); branch on byte 6, else 34 ops | I |
| 0x70010fd44c | calls f_70000a8190 and stores its low bit | I |
| 0x70010fd480 | calls f_7001087174 on +0x798 object then f_70000a8dd0 | I |
| 0x70010fd52c | tests slot 0x1b0a8 then calls f_70018450e8 | I |
| 0x70010fd598 | loads slot 0x1b0a8 and forwards to f_700066c9d0 | I |
| 0x70010fd5e8 | tests bit 28 of qword slot 0x26584 | I |
| 0x70010fd65c | reads byte +0x58 of +0x798 object, calls f_700185d9b0 | I |
| 0x70010fd6e8 | reads byte +0x58 of +0x798 object, calls f_700185d9b0 | I |
| 0x70010fd774 | checks two +0x125 flags then calls f_700066c9d0 | I |
| 0x70010fd858 | tests slot 0x1b078 then calls f_700181a6bc | I |
| 0x70010fd8c4 | reads word +0x20 at +0x818, tests below 0xc and bits | I |
| 0x70010fd918 | returns dword slot 0x1b068 or leaves output zero | I |
| 0x70010fd948 | returns dword slot 0x1b070 or leaves output zero | I |
| 0x70010fd978 | compares dword slot 0x1ae84 with 2, stores match | I |
| 0x70010fd9a4 | calls f_70000a7fb0 then f_700181c83c(obj+0xda0, 0) | I |
| 0x70010fda18 | calls f_70000a7fb0 then f_700181c83c(obj+0xda0, 1) | I |
| 0x70010fda90 | returns f_7001824b74(6) result, minus 1 below 3 | I |
| 0x70010fdac0 | reads dword slot 0x2623c into output | I |
| 0x70010fdae0 | calls f_7001824b74(5), stores low byte | I |
| 0x70010fdb0c | tests bit 28 of qword slot 0x26584 | I |
| 0x70010fdb80 | reads word at +0x26000, extracts bit 8 | I |
| 0x70010fdba0 | property getter id 0x7f; stores low bit of result | I |
| 0x70010fdbdc | calls f_7001824b74(0x13), tests byte 4 and slot 0x1b0a8 | I |
| 0x70010fdc58 | reads dword slot 0x261cc into output | I |
| 0x70010fdc78 | getter id 0x7b from [+0x620]; stores low bit | I |
| 0x70010fdcd0 | property getter id 0x3b; stores low bit of result | I |
| 0x70010fdd0c | checks two +0x125 flags then calls f_700066c9d0 | I |
| 0x70010fddb4 | checks two +0x125 flags then calls f_700066c9d0 | I |
| 0x70010fde5c | checks two +0x125 flags then calls f_700066c9d0 | I |
| 0x70010fdf04 | checks two +0x125 flags then calls f_700066c9d0 | I |
| 0x70010fdfac | checks two +0x125 flags then calls f_700066c9d0 | I |
| 0x70010fe054 | extracts bit 36 of qword slot 0x26584 | I |
| 0x70010fe078 | tests bit 37 of slot 0x26584, stores 0 or 1 | I |
| 0x70010fe0a8 | reads +0x6a0, calls f_700181a81c and f_7000e57048 | I |
| 0x70010fe14c | reads +0x6a0, calls f_700181a81c and f_7000e57048 | I |
| 0x70010fe1f0 | reads +0x6a0, calls f_700181a81c and f_7000e57048 | I |
| 0x70010fe294 | reads +0x6a0, calls f_700181a81c and f_7000e57048 | I |
| 0x70010fe338 | reads +0x6a0, calls f_700181a81c and f_7000e57048 | I |
| 0x70010fe3dc | reads +0x6a0, calls f_700181a81c and f_7000e57048 | I |
| 0x70010fe480 | reads +0x788, calls f_700181a81c and f_7000e57048 | I |
| 0x70010fe524 | reads +0x788, calls f_700181a81c and f_7000e57048 | I |
| 0x70010fe5c8 | reads +0x788, calls f_700181a81c and f_7000e57048 | I |
| 0x70010fe66c | reads +0x788, calls f_700181a81c and f_7000e57048 | I |
| 0x70010fe710 | reads dword slot 0x262c0 into output | I |
| 0x70010fe730 | compares dword at +0x478 with 5 | I |
| 0x70010fe74c | calls f_700074bad0, compares its byte with 4 | I |
| 0x70010fe7b4 | calls f_700074bad0, compares its byte with 6 | I |
| 0x70010fe81c | calls f_700074bad0, compares its byte with 8 | I |
| 0x70010fe884 | calls f_7000d1e798 then f_700181c83c, f_700184abb4 on +0xda0 | I |
| 0x70010fe9fc | calls f_7000d1e798 then f_700181c83c, f_700184abb4 on +0xda0 | I |
| 0x70010feb74 | calls f_7000d1e798 then f_700181c83c, f_700184abb4 on +0xda0 | I |
| 0x70010fecec | calls f_7000d1e798 then f_700181c83c, f_700184abb4 on +0xda0 | I |
| 0x70010fee64 | calls f_7000d1e798 then f_700181c83c, f_700184abb4 on +0xda0 | I |
| 0x70010fefdc | calls f_7000d1e798 then f_700181c83c, f_700184abb4 on +0xda0 | I |
| 0x70010ff154 | calls f_7000d1e798 then f_700181c83c, f_700184abb4 on +0xda0 | I |
| 0x70010ff2cc | calls f_7000d1e798 then f_700181c83c, f_700184abb4 on +0xda0 | I |
| 0x70010ff444 | calls f_7000d1e798 then f_700181c83c, f_700184abb4 on +0xda0 | I |
| 0x70010ff5bc | calls f_7000d1e798 then f_700181c7f8 and f_7001849974 | I |
| 0x70010ff61c | calls f_7000d1e7b8 then f_700181c7f8 and f_7001849974 | I |
| 0x70010ff67c | reads dword slot 0x262e4 into output | I |
| 0x70010ff69c | calls f_700076d01c(2), compares result with 1, reads slot 0x262e4 | I |
| 0x70010ff700 | reads dword slot 0x262bc into output | I |
| 0x70010ff720 | builds stack query, calls f_700079f470 and f_7001843da0 | I |
| 0x70010ff920 | builds stack query, calls f_700079f470 and f_700183bb94 | I |
| 0x70010ffb80 | builds stack query, calls f_700079f470 and f_70018450e8 | I |
| 0x70010ffd90 | indexes dword table 0x26278 by word at +0x120 | I |
| 0x70010ffdd4 | reads dword slot 0x26274 into output | I |
| 0x70010ffdf4 | reads dword slot 0x26270 into output | I |
| 0x70010ffe14 | indexes dword table 0x25f6c by f_7000d1e7b8 result | I |
| 0x70010ffe54 | calls f_700181c83c on +0x998 with word at +0x120 | I |
| 0x70010ffed0 | reads dword slot 0x26280 into output | I |
| 0x70010ffef0 | reads slot 0x26589 and keeps bit 0 | I |
| 0x70010fff14 | extracts bit 39 of qword slot 0x26584 | I |
| 0x70010fff38 | tests bit 9 of slot 0x25ffc, then reads 0x2658c | I |
| 0x70010fff78 | tests bit 29 of slot 0x2658c, then 81-op path at +0x25000 | I |

</details>
<details>
<summary>0x7001100000 – 0x700113ffff · 1,370 functions</summary>

| Address | Role | Tag |
|---|---|---|
| 0x70011000fc | tests bit 29 of slot 0x2658c, reads +0x1a000 | I |
| 0x7001100154 | reads slot 0x26198, calls f_700181a6bc on object +0xda0 | I |
| 0x7001100384 | calls f_7000d73bf0 on +0xf30 object with 5, reads byte +0x8 | I |
| 0x70011003c8 | calls f_700076e640(0,0,&out) then f_700181a6bc | I |
| 0x7001100434 | calls f_700076e640(1,0,&out) then f_700181a6bc | I |
| 0x70011004a0 | calls f_700076e640(0,0,&out) then f_700181a6bc | I |
| 0x700110050c | calls f_700076e640(1,0,&out) then f_700181a6bc | I |
| 0x7001100578 | calls f_7000d73c40, clears bit 0 of word +0x4 | I |
| 0x70011005c8 | calls f_7000d73bf0 on +0xf30 object with 5, reads word +0x20 | I |
| 0x700110060c | calls f_7000d73c40, takes word +0x4 minus one | I |
| 0x70011006d0 | calls f_70000aa500 and f_70000aa3f0, compares byte 2 | I |
| 0x7001100738 | tests bits 4-5 of slot 0x25ffc | I |
| 0x7001100760 | tests qword slot 0x1b0a8 then calls f_700181a6bc | I |
| 0x70011007cc | virtual call at vtable+0x78 on object at +0x798 | I |
| 0x700110084c | subtracts two floats at +0x25de4 when ordered | I |
| 0x7001100888 | property getter id 0x81; stores result when set | I |
| 0x70011008cc | getter id 0x82 then f_7000e60150, 12 more ops | I |
| 0x7001100938 | property getter id 0x83; stores result when set | I |
| 0x700110097c | property getter id 0x84; stores result when set | I |
| 0x70011009c0 | getter id 0x85 then f_7000e60150, 21 more ops | I |
| 0x7001100a4c | property getter id 0x86; stores result when set | I |
| 0x7001100a90 | getter id 0x87 then f_7000e60150, 21 more ops | I |
| 0x7001100b1c | getter id 0x88 then f_7000e60150, 21 more ops | I |
| 0x7001100ba8 | property getter id 0x89; stores result when set | I |
| 0x7001100bec | property getter id 0x8a; stores result when set | I |
| 0x7001100c30 | property getter id 0x8b; stores result when set | I |
| 0x7001100c74 | property getter id 0x8c; stores result when set | I |
| 0x7001100cb8 | property getter id 0x8d; stores result when set | I |
| 0x7001100cfc | property getter id 0x8e; stores result when set | I |
| 0x7001100d40 | property getter id 0x8f; stores result when set | I |
| 0x7001100d84 | property getter id 0x90; stores result when set | I |
| 0x7001100dc8 | property getter id 0x91; stores result when set | I |
| 0x7001100e0c | property getter id 0x94; stores result when set | I |
| 0x7001100e50 | property getter id 0x95; stores result when set | I |
| 0x7001100e94 | property getter id 0x92; stores result when set | I |
| 0x7001100ed8 | property getter id 0x93; stores result when set | I |
| 0x7001100f1c | property getter id 0x96; stores result when set | I |
| 0x7001100f60 | property getter id 0x97; stores result when set | I |
| 0x7001100fa4 | reads word +0x20 of +0x688 object, compares 3 | I |
| 0x7001101000 | tests slot 0x1b068, then calls f_7000205b74 and f_700181a6bc | I |
| 0x700110107c | zeroes stack query struct and calls f_700079f470 | I |
| 0x70011010f0 | calls f_700181a6bc with slot 0x26198, stores zero | I |
| 0x7001101160 | calls f_700181c83c then f_700185dcb0(0x3e,2,0) | I |
| 0x70011011b0 | calls f_700181c83c on +0x788 then f_700185dcb0(0x3e,2,0) | I |
| 0x7001101200 | property getter id 0x98; stores result when set | I |
| 0x7001101244 | property getter id 0x99; stores result when set | I |
| 0x7001101288 | extracts bit 41 of qword slot 0x26584 | I |
| 0x70011012ac | property getter id 0x9a; stores result when set | I |
| 0x70011012f0 | property getter id 0x9b; stores result when set | I |
| 0x7001101334 | property getter id 0x9c; stores result when set | I |
| 0x7001101378 | property getter id 0x9d; stores result when set | I |
| 0x70011013bc | reads dword slot 0x2659c into output | I |
| 0x70011013dc | reads dword slot 0x262e0 into output | I |
| 0x70011013fc | extracts bit 42 of slot 0x26584 then stores zero | I |
| 0x7001101428 | extracts bit 43 of qword slot 0x26584 | I |
| 0x700110144c | reads slot 0x26198, calls f_700181a6bc and f_7001843da0 | I |
| 0x70011016c4 | reads slot 0x26198, calls f_700183bb44 and f_70018450e8 | I |
| 0x700110193c | reads dword slot 0x262c4 into output | I |
| 0x700110195c | calls f_700181c83c on +0x998 then f_70006e2ce0 | I |
| 0x7001101a10 | calls f_700181c83c on +0x998 then f_70006e3508 | I |
| 0x7001101a88 | calls f_700181c83c on +0x998 then f_70006e7b4c | I |
| 0x7001101b00 | calls f_700181c83c on +0x998 then f_70006e3ae0 | I |
| 0x7001101b78 | property getter id 0x9e; stores low bit of result | I |
| 0x7001101bb4 | virtual call at vtable+0xe0 on object at +0xb40 | I |
| 0x7001101bf8 | reads word +0xc at +0x998, clears bit 0, calls f_700185bf60 | I |
| 0x7001101c94 | compares dword slot 0x1ae84 with 6 | I |
| 0x7001101cc0 | compares dword slot 0x1ae84 with 7 | I |
| 0x7001101cec | compares dword slot 0x1ae84 with 8 | I |
| 0x7001101d18 | returns byte +0x58 of object at +0xab0 | I |
| 0x7001101d34 | compares fields at +0x2657c and +0x25ffc, sets flag | I |
| 0x7001101df8 | calls f_70000a7360 then f_7001824b74(0x13) and f_70008e0510 | I |
| 0x7001101e90 | calls f_700181a6bc with slot 0x2615c, stores zero | I |
| 0x7001101f00 | calls f_700181a6bc with slot 0x2615c, stores result | I |
| 0x7001101f5c | calls f_700181a6bc with slot 0x2615c, stores zero | I |
| 0x7001101fcc | calls f_700181a6bc with slot 0x2615c, stores result | I |
| 0x7001102028 | calls f_700181a6bc with slot 0x2615c, stores zero | I |
| 0x7001102098 | calls f_700181a6bc with slot 0x2615c, stores result | I |
| 0x70011020f4 | calls f_700181a6bc with slot 0x2615c, stores zero | I |
| 0x7001102164 | calls f_700181a6bc with slot 0x2615c, stores zero | I |
| 0x70011021d4 | calls f_700181a6bc with slot 0x2615c, stores result | I |
| 0x7001102230 | calls f_700181a6bc with slot 0x2615c, stores result | I |
| 0x700110228c | calls f_700181a6bc with slot 0x2615c, stores result | I |
| 0x70011022e8 | calls f_700181a6bc with slot 0x2615c, stores result | I |
| 0x7001102344 | calls f_700181a6bc with slot 0x2615c, stores zero | I |
| 0x70011023b4 | calls f_700181a6bc with slot 0x2615c, stores zero | I |
| 0x7001102424 | calls f_700181a6bc with slot 0x2615c, stores zero | I |
| 0x7001102494 | calls f_700181a6bc with slot 0x2615c, stores result | I |
| 0x70011024f0 | calls f_700181a6bc with slot 0x2615c, stores result | I |
| 0x700110254c | calls f_7000e57528(1,...) then 23 more ops | I |
| 0x70011025e0 | calls f_7000e57528(3,...) then 24 more ops | I |
| 0x7001102680 | calls f_7000e57528(5,...) then 23 more ops | I |
| 0x7001102714 | calls f_7000e57528(4,...) then 25 more ops | I |
| 0x70011027ac | calls f_7000e57528(2,...) then 24 more ops | I |
| 0x700110284c | reads +0x6a0 word, calls f_700181a81c and f_7000e57048 | I |
| 0x70011029dc | reads +0x6a0, calls f_700181a81c and f_7000e57048, 97 more | I |
| 0x7001102b8c | reads +0x6a0, calls f_700181a81c and f_7000e57048, 67 more | I |
| 0x7001102cd8 | reads +0x6a0, calls f_700181a81c and f_7000e57048, 97 more | I |
| 0x7001102e88 | calls f_700181a6bc with slot 0x2615c, stores result | I |
| 0x7001102ee4 | calls f_700181a6bc/f_70018450e8 with slot 0x2615c | I |
| 0x7001102f68 | calls f_700181a6bc/f_70018450e8 with slot 0x2615c, 22 more | I |
| 0x7001103004 | calls f_700181a6bc with slot 0x2615c, 12 more ops | I |
| 0x7001103074 | calls f_700181a6bc/f_70018450e8 with slot 0x2615c, 22 more | I |
| 0x7001103110 | reads +0x6a0, calls f_700181a81c and f_7000e57048, 97 more | I |
| 0x70011032c0 | reads +0x6a0, calls f_700181a81c and f_7000e57048, 98 more | I |
| 0x7001103474 | calls f_70000a82f0, stores 1 else 0xfe | I |
| 0x70011034b8 | extracts bit 47 of qword slot 0x26584 | I |
| 0x70011034dc | calls f_7000d7412c on +0x798 object, stores low bit | I |
| 0x7001103510 | reads LD32[blob+0x2615c], calls f_700181a6bc, then stores 0 | I |
| 0x7001103580 | reads LD32[blob+0x2615c], calls f_700181a6bc, then stores 0 | I |
| 0x70011035f0 | reads LD32[blob+0x2615c] and stores f_700181a6bc result | I |
| 0x700110364c | reads LD32[blob+0x2615c] and stores f_700181a6bc result | I |
| 0x70011036a8 | queries singleton +0x10d88 via f_7001269c04, returns float 0.45 | I |
| 0x70011036f4 | returns 1 when LD32[blob+0x1aff8] equals 2 | I |
| 0x7001103720 | tests flag 0xa3 through f_7000e60090, stores low bit | I |
| 0x7001103764 | calls f_7000ed2780 and f_7000ed5528, guards result plus one | I |
| 0x70011037e0 | returns bit 0 of flag 0x6c via f_7000e60090 | I |
| 0x700110381c | returns bit 49 of LD64[blob+0x26584] | I |
| 0x7001103844 | reads LD32[blob+0x2616c], calls f_700181c83c, returns 0 | I |
| 0x70011038ec | reads LD32[blob+0x2615c] and stores f_700181a6bc result | I |
| 0x700110395c | reads LD32[blob+0x26198] and stores f_700181a6bc result | I |
| 0x70011039cc | reads LD32[blob+0x2615c] and stores f_700181a6bc result | I |
| 0x7001103a3c | reads LD32[blob+0x26198] and stores f_700181a6bc result | I |
| 0x7001103aac | reads LD32[blob+0x2615c] and stores f_700181a6bc result | I |
| 0x7001103b1c | reads LD32[blob+0x26198] and stores f_700181a6bc result | I |
| 0x7001103b8c | when +0x20 of object at ctx+0x688 is 10, reads LD64[x0] | I |
| 0x7001103be8 | maps LD32[blob+0x26218] below 3 to state code 5 | I |
| 0x7001103cd0 | maps LD32[blob+0x26218] below 4 to state code 5 | I |
| 0x7001103db8 | compares LD32[blob+0x25d60] with LD32[blob+0xc], returns code | I |
| 0x7001103e08 | compares LD32[blob+0x25d64] with LD32[blob+0xc], returns code | I |
| 0x7001103e58 | compares LD32[blob+0x25d44] with LD32[blob], returns 0 or 1 | I |
| 0x7001103ea4 | bounds-checks LD32[blob+0x25eac] below 19, returns table entry | I |
| 0x7001103ee0 | bounds-checks LD32[blob+0x25eb0] below 19, returns table entry | I |
| 0x7001103f1c | returns LD32[blob+0x25e8c] | I |
| 0x7001103f3c | returns LD32[blob+0x25e90] | I |
| 0x7001103f5c | halves LD32[obj+0x20] by arithmetic shift, calls f_7000ede910 | I |
| 0x7001104020 | halves LD32[obj+0x20] by arithmetic shift, calls f_7000ede910 | I |
| 0x70011040e4 | tests mask 0x18 of LD32[blob+0x26008] | I |
| 0x700110410c | when +0x20 of object from ctx+0x688 is 3, runs 17 ops | I |
| 0x7001104190 | reads LD32[blob+0x2615c], calls f_700181a6bc and f_700183e8e0 | I |
| 0x7001104228 | reads LD32[blob+0x2615c], calls f_700181a6bc, stores result | I |
| 0x70011042c8 | queries object+0x998 via f_700181cac4, then calls f_700183f6e4 | I |
| 0x700110436c | tests bit 1 of byte blob+0x25ffd, indexes adjacent table | I |
| 0x70011043cc | returns 1 when LD32[ctx+0xa0] equals 1 | I |
| 0x70011043ec | maps LD32[blob+0x26218] below 5 to state code 5 | I |
| 0x70011044d4 | queries singleton +0x10d88, else returns LD32[ctx+0xc44] | I |
| 0x7001104548 | checks pointer +0x1b078, then calls f_700181a6bc and f_700183f6e4 | I |
| 0x70011045c0 | checks pointer +0x1b080, then calls f_700181a6bc and f_700183f6e4 | I |
| 0x7001104638 | returns bit 8 of LD32[blob+0x2601c] | I |
| 0x7001104660 | returns LD32[blob+0x26284] | I |
| 0x7001104680 | checks pointer +0x1b060, calls f_7000d1cd98 and f_700181a6bc | I |
| 0x70011046fc | checks pointer +0x1b060, calls f_7000d1cd98 and f_700181a6bc | I |
| 0x7001104778 | checks pointer +0x1b060, calls f_7000d1cd98 and f_700181a6bc | I |
| 0x70011047f0 | checks pointer +0x1b060, calls f_7000d1cd98 and f_700181a6bc | I |
| 0x700110486c | returns LD32[blob+0x26240] | I |
| 0x700110488c | compares LD32[blob+0x25d48] with LD32[blob], returns 0 or 1 | I |
| 0x70011048d8 | halves LD32[obj+0x20] by arithmetic shift, calls f_7000ede910 | I |
| 0x700110499c | calls f_7000d4be58 twice with argument 3 on object+0x6b8 | I |
| 0x7001104ab0 | reads index +0x26198, builds list via f_7001843da0 and f_700183bb44 | I |
| 0x7001104d14 | if sign bit of LD32[blob+0x26164] clear, calls f_7000d1cd98 | I |
| 0x7001104dc8 | tests pointer +0x1b080, returns 1 or 2 | I |
| 0x7001104e18 | returns LD32[base+0x26290] plus 1 | I |
| 0x7001104e44 | converts float from f_70007a9d74 to int | I |
| 0x7001104e78 | looks up id from ctx+0x6a0, calls f_700185dcb0 with 0x45 | I |
| 0x7001104ec8 | reads LD32[blob+0x2615c], calls f_700181a6bc, stores result | I |
| 0x7001104f24 | bounds-checks LD32[base+0x1ae64] below 9, returns table entry | I |
| 0x7001104f60 | reads index +0x2615c then formats through f_700183e8e0 | I |
| 0x7001105024 | reads index +0x2615c then formats through f_700183e8e0 | I |
| 0x70011050e8 | reads LD32[blob+0x2615c], calls f_700181a6bc, stores result | I |
| 0x7001105144 | returns 2 when LD32[base+0x1ae0c] is not minus one | I |
| 0x7001105198 | checks object+0xa98 non-null and two condition fields | I |
| 0x70011051ec | tests low byte of f_7001824b74(0) against 6 | I |
| 0x7001105228 | reads index +0x26198, builds entries via f_7001843da0 and f_700183bb44 | I |
| 0x70011054a0 | looks up id +0x120, then calls f_70006e2ce0 and f_70006e3880 | I |
| 0x7001105518 | looks up id +0x120, then calls f_70006e2ce0 and f_70006e43a0 | I |
| 0x7001105590 | returns LD32[base+0x1ae88] when below 9 else minus one | I |
| 0x70011055c0 | returns bit 0 of LD32[blob+0x2658a] | I |
| 0x70011055e8 | sets out to 1, looks up +0x998 id, formats via f_700183e8e0 | I |
| 0x700110567c | returns bit 52 of LD64[blob+0x26584] | I |
| 0x70011056a0 | tests bit 28 of LD64[base+0x26584], calls f_7000205b74 | I |
| 0x700110572c | tests bit 28 of LD64[base+0x26584], calls f_7000205b74 | I |
| 0x70011057b8 | calls f_700076e640 on id +0x120, then f_70006e32b8 | I |
| 0x7001105828 | reads pointer +0x1b0a0, queries f_7000e60090, calls f_700028f77c | I |
| 0x70011058b4 | after checking pointer +0x1b060, returns f_7000e60150 result | I |
| 0x7001105934 | after checking pointer +0x1b068, returns f_7000e60150 result | I |
| 0x70011059b4 | after checking pointer +0x1b070, returns f_7000e60150 result | I |
| 0x7001105a34 | calls f_7000d4be3c(obj,2) and clamps result minus one to 4 | I |
| 0x7001105a94 | tests bit 53 of LD64[base+0x26584], indexes table | I |
| 0x7001105ae0 | derives code 4 from bits 53 and 16 of LD64[base+0x26584] | I |
| 0x7001105b30 | returns bit 53 of LD64[blob+0x26584] | I |
| 0x7001105b54 | returns bit 50 of LD64[blob+0x26584] | I |
| 0x7001105b78 | reads LD32[ctx+0x9e0], calls f_700181c7f8 and f_70006e2f54 | I |
| 0x7001105e38 | returns bit 51 of LD64[blob+0x26584] | I |
| 0x7001105e5c | returns bit 0 of flag 0xbb via f_7000e60090 | I |
| 0x7001105e98 | returns bit 0 of flag 0xbc via f_7000e60090 | I |
| 0x7001105ed4 | when bit 11 of LD64[blob+0x26584] set, calls f_7001675a0c | I |
| 0x7001105f38 | calls f_7000d4be3c(obj,1) and clamps result minus one to 4 | I |
| 0x7001105f98 | reads id +0x6a0, calls f_700181c83c then f_700185dcb0 | I |
| 0x7001106064 | drives f_70006e2f54 with id +0x6a0 and field +0x26164 | I |
| 0x70011061ac | drives f_70006e2f54 with id +0x6a0 and field +0x26164 | I |
| 0x70011062dc | drives f_70006e39a8 with id +0x6a0 and field +0x26164 | I |
| 0x7001106424 | when f_7001824b74(0x13) low byte is 1, runs f_7001822db0 | I |
| 0x7001106560 | when f_7001824b74(0x13) low byte is 1, runs f_7001822db0 | I |
| 0x700110669c | when f_7001824b74(0x13) is 1, calls f_7000d1cd98 then f_7001822db0 | I |
| 0x70011067b0 | when f_7001824b74(0x13) is 1, calls f_7000d1cd98 then f_7001822db0 | I |
| 0x70011068c4 | when f_7001824b74(0x13) is 1, calls both card lookups | I |
| 0x7001106a74 | when f_7001824b74(0x13) is 1, calls both card lookups | I |
| 0x7001106c24 | when f_7001824b74(0x13) is 1, calls f_7000d1cd78 then f_7001822db0 | I |
| 0x7001106d38 | tests bit 46 of LD64[base+0x2657c], calls f_700028f790 | I |
| 0x7001106e30 | returns bit 0 of LD32[blob+0x26038] | I |
| 0x7001106e58 | returns bit 0 of LD32[blob+0x26054] | I |
| 0x7001106e80 | returns 1 when LD64[base+0x1b090] nonzero | I |
| 0x7001106eac | returns 1 when LD64[base+0x1b098] nonzero | I |
| 0x7001106ef0 | looks up id +0x120, then calls f_70018263f8 and f_70006e2b10 | I |
| 0x7001106fa8 | defaults to 1; when f_7001824b74(0x13) is 4 calls f_70018450e8 | I |
| 0x7001107028 | defaults to 1; when f_7001824b74(0x13) is 4 calls f_70018450e8 | I |
| 0x7001107094 | returns LD8[object+0x145] from object at ctx+0x818 | I |
| 0x70011070b8 | returns bit 59 of LD64[blob+0x2657c] | I |
| 0x70011070dc | returns bit 6 of LD32[blob+0x26018] | I |
| 0x7001107104 | checks field +8 of object at +0x1b060 against 2 | I |
| 0x70011071b0 | reads id +0x6a0, drives f_70006e3748 and f_70006e2f54 | I |
| 0x70011074f8 | reads id +0x6a0, drives f_70006e3748 and f_70006e2f54 | I |
| 0x7001107844 | returns LD32[blob+0x261d4] plus 1 | I |
| 0x7001107868 | looks up +0x998 id then calls f_70007703f0 for file names | I |
| 0x7001107bb8 | returns bit 0 of flag 0xb3 via f_7000e60090 | I |
| 0x7001107bf4 | returns bit 0 of flag 0xb2 via f_7000e60090 | I |
| 0x7001107c30 | returns f_7000d4be70 result for object at ctx+0x6b8 | I |
| 0x7001107c60 | reads id +0x6a0 then calls f_700185dcb0 with 5 | I |
| 0x7001107d50 | compares LD32[blob+0x262cc] minus 2 with 3, then stores 0 | I |
| 0x7001107d90 | bounds-checks LD32[blob+0x262cc] below 6, returns table entry | I |
| 0x7001107dd8 | when flag 0xa5 set, calls f_7000e60150 | I |
| 0x7001107e34 | switches on LD32[blob+0x26278] vs 4, calls f_70001fcff4 | I |
| 0x7001107fd8 | when pointer +0x1b080 set, calls f_7000e57528 | I |
| 0x70011080c8 | looks up +0x998 id then calls f_70007703f0 for file names | I |
| 0x7001108414 | after reading pointer +0x1b080, calls f_7000e57048 | I |
| 0x70011085ac | looks up +0x998 id then calls f_70007703f0 for file names | I |
| 0x70011088f8 | looks up +0x998 id then calls f_70007703f0 for file names | I |
| 0x7001108c44 | looks up +0x998 id then calls f_70007703f0 for file names | I |
| 0x7001108f90 | looks up +0x998 id then calls f_70007703f0 for file names | I |
| 0x70011092dc | looks up +0x998 id then calls f_70007703f0 for file names | I |
| 0x7001109628 | looks up +0x998 id then calls f_70007703f0 for file names | I |
| 0x7001109974 | looks up +0x998 id then calls f_70007703f0 for file names | I |
| 0x7001109cc0 | looks up +0x998 id then calls f_70007703f0 for file names | I |
| 0x700110a00c | looks up +0x998 id then calls f_70007703f0 for file names | I |
| 0x700110a358 | returns bit 10 of LD32[blob+0x25ffc] | I |
| 0x700110a37c | reads id +0x6a0, calls f_700181a81c then f_7000e57048 | I |
| 0x700110a428 | reads id +0x788, calls f_700181a81c then f_7000e57048 | I |
| 0x700110a4d4 | reads id +0x788, calls f_700181a81c then f_7000e57048 | I |
| 0x700110a580 | reads id +0x788, calls f_700181a81c then f_7000e57048 | I |
| 0x700110a62c | reads id +0x788, calls f_700181a81c then f_7000e57048 | I |
| 0x700110a6d8 | reads id +0x788, calls f_700181a81c then f_7000e57048 | I |
| 0x700110a784 | reads id +0x788, calls f_700181a81c then f_7000e57048 | I |
| 0x700110a830 | returns bit 0 of flag 0xa4 via f_7000e60090 | I |
| 0x700110a86c | when bit 46 of LD64[blob+0x2657c] set, stores computed value | I |
| 0x700110a8f4 | reads LD32[blob+0x25eb8] and LD16[base+0x1acb8], stores 0 | I |
| 0x700110a96c | bounds-checks LD32[blob+0x25eb8] below 19, reads LD16 table entry | I |
| 0x700110a9ac | reads LD32[blob+0x2627c] when bit 5 of +0x26018 set | I |
| 0x700110a9f0 | reads id +0x6a0, calls f_700181c7f8 then f_70006e4810 | I |
| 0x700110aa88 | reads id +0x6a0, calls f_70006e4a40 and f_70006e4810 | I |
| 0x700110ab74 | reads id +0x6a0, calls f_700181c7f8 then f_70006e4810 | I |
| 0x700110ac0c | reads LD32[ctx+0x9e0], calls f_700181c7f8 then f_70006e4a40 | I |
| 0x700110acec | reads id +0x6a0, calls f_700181c7f8 then f_70006e4810 | I |
| 0x700110ad84 | reads id +0x6a0, calls f_70006e4a40 and f_70006e4810 | I |
| 0x700110ae70 | reads id +0x6a0, calls f_700181c7f8 then f_70006e4810 | I |
| 0x700110af08 | reads id +0x6a0, calls f_70006e4a40 and f_70006e4810 | I |
| 0x700110aff4 | reads id +0x6a0, calls f_700181c7f8 then f_70006e4810 | I |
| 0x700110b08c | reads id +0x6a0, calls f_70006e4a40 and f_70006e4810 | I |
| 0x700110b178 | reads id +0x6a0, calls f_700181c7f8 then f_70006e4810 | I |
| 0x700110b210 | reads LD32[ctx+0x9e0], calls f_700181c7f8 then f_70006e4a40 | I |
| 0x700110b2f0 | reads id +0x6a0, calls f_700181c7f8 then f_70006e4810 | I |
| 0x700110b388 | reads LD32[ctx+0x9e0], calls f_700181c7f8 then f_70006e4a40 | I |
| 0x700110b468 | reads id +0x6a0, calls f_700181c7f8 and f_70006e4a40 | I |
| 0x700110b500 | reads id +0x6a0, calls f_700181c7f8 and f_70006e4a40 | I |
| 0x700110b598 | reads id +0x6a0, calls f_700181c7f8 and f_70006e4a40 | I |
| 0x700110b630 | reads id +0x6a0, calls f_700181c7f8 and f_70006e4a40 | I |
| 0x700110b6c8 | reads id +0x6a0, calls f_700181c7f8 and f_70006e4a40 | I |
| 0x700110b760 | reads id +0x6a0, calls f_700181c7f8 and f_70006e4a40 | I |
| 0x700110b7f8 | reads id +0x6a0, calls f_700181c7f8 and f_70006e4a40 | I |
| 0x700110b890 | reads LD32[ctx+0x9e0], drives f_70006e3748 and f_70006e2f54 | I |
| 0x700110bb98 | when flag 0xad set, calls f_7000e60150 | I |
| 0x700110bc24 | returns bit 0 of flag 0xac via f_7000e60090 | I |
| 0x700110bc60 | when flag 0xa6 set, computes value and stores it | I |
| 0x700110bcc4 | when flag 0xa7 set, runs 35 ops and stores result | I |
| 0x700110bd88 | returns bit 0 of flag 0xb1 via f_7000e60090 | I |
| 0x700110bdc4 | returns bit 0 of flag 0xb0 via f_7000e60090 | I |
| 0x700110be00 | returns bit 0 of flag 0xaf via f_7000e60090 | I |
| 0x700110be3c | returns bit 0 of flag 0xae via f_7000e60090 | I |
| 0x700110be78 | tests mask 0x124 of LD64[blob+0x26584] equal to 0x100 | I |
| 0x700110bea8 | when pointer +0x1b060 set, calls f_7000d1e798 and f_700184aecc | I |
| 0x700110bf20 | when bit 11 of LD64[blob+0x26584] set, calls f_7001675a0c | I |
| 0x700110bf84 | calls f_7000207d40; when false, f_7000d1ed64 on +0x728 object | I |
| 0x700110bfd8 | when f_70000a7f00 true and mode below 4, calls f_70007464c8 | I |
| 0x700110c020 | reads a float pair from f_7001822a34 and calls atan2f | C |
| 0x700110c0b0 | looks up id +0x120, then calls f_70006e2ce0 and f_70006e3d40 | I |
| 0x700110c128 | calls f_7000e57528 with flag 0xa and unpacks result | I |
| 0x700110c1bc | when bit 5 of LD8[blob+0x25ffc] set, calls f_7000d20e18 | I |
| 0x700110c224 | tests mask 0x30 of LD8[blob+0x25ffc] and converts to int | I |
| 0x700110c28c | compares pointers at +0x1b068 and +0x1b048 for equality | I |
| 0x700110c2d0 | when bit 28 of LD64[base+0x26584] set, calls f_7000205b74 | I |
| 0x700110c35c | reads LD32[base+0x1ae88], tests plus one, calls f_700183f6e4 | I |
| 0x700110c3d8 | looks up id +0x120, reads +0x26160, formats via f_700183e8e0 | I |
| 0x700110c49c | looks up id +0x120, reads +0x26160, formats via f_700183e8e0 | I |
| 0x700110c560 | looks up id +0x120, reads +0x26160, calls f_700184ae7c | I |
| 0x700110c5d8 | returns 1 when LD32[blob+0x26288] is above 0 | I |
| 0x700110c624 | looks up +0x998 id, then calls f_70006e2ce0 and f_70006e7900 | I |
| 0x700110c69c | when bit 5 of byte +0x26018 clear, compares +0x2657c with 2 | I |
| 0x700110c6e8 | when bit 6 of byte +0x26018 clear, compares +0x2657c with 2 | I |
| 0x700110c730 | converts id +0x120 to bool, calls f_700180ef20 and f_700180f528 | I |
| 0x700110c8a4 | reads dword at +0x120, converts to 0/1, calls f_700181c83c | I |
| 0x700110ca18 | tests +0x120 flag, forwards 0/1 to f_700181c83c with object +0xda0 | I |
| 0x700110cba8 | duplicate of +0x120 flag test forwarding 0/1 to f_700181c83c | I |
| 0x700110cd38 | calls f_7001824b74(0x13), forwards +0x120 flag to f_700181c83c | I |
| 0x700110ce28 | calls f_7001824b74(0x13) then f_700066c9d0, tests +0x120 flag | I |
| 0x700110cf44 | calls f_7001824b74(0x13), forwards +0x120 flag to f_700181c83c | I |
| 0x700110d034 | writes result field at +0, builds 0x2615c key, calls f_7000e57048 | I |
| 0x700110d1e4 | looks up key 0xa in container +0x620 with stack result | I |
| 0x700110d28c | reads dword at +0x20 of +0x688 object, branches when not 2 | I |
| 0x700110d344 | tests bit 28 of global qword at +0x26584, calls f_700183eafc | I |
| 0x700110d3b8 | tests bit 28 of global qword at +0x26584, calls f_700183eafc | I |
| 0x700110d430 | calls f_700181c83c on object +0xda0 with index 0 | I |
| 0x700110d528 | calls f_700181c83c on object +0xda0 with index 1 | I |
| 0x700110d5d8 | reads qword at global+0x26584, then calls f_700076e640 | I |
| 0x700110d698 | reads qword at global+0x26584, then calls f_700076e640 | I |
| 0x700110d758 | reads qword at global+0x26584, then calls f_700076e640 | I |
| 0x700110d7dc | reads qword at global+0x26584, then calls f_700076e640 | I |
| 0x700110d864 | reads qword at global+0x26584, then calls f_700076e640 | I |
| 0x700110d8ec | keyed lookup at +0x998 by +0x120, tests f_700185d9b0 result | I |
| 0x700110d974 | keyed lookup at +0x998 by +0x120, stores 0 | I |
| 0x700110d9dc | reads dword at global+0x26198 via +0x620, calls f_700183aab0 | I |
| 0x700110da88 | tests bit 26 of global qword at +0x26584, calls f_700183e8e0 | I |
| 0x700110dafc | tests bit 26 of global qword at +0x26584, calls f_700183e8e0 | I |
| 0x700110db70 | reads 3-bit field at global+0x2657c, returns it as 0/1 | I |
| 0x700110dbb0 | virtual call slot +0x80 with argument 3 via +0x798 | I |
| 0x700110dc10 | virtual call slot +0x80 with argument 3 via +0x798 | I |
| 0x700110dc70 | virtual call slot +0x80 with argument 3 via +0x798 | I |
| 0x700110dcd0 | when dword +0x588 equals 2, virtual call slot +0x80 with 5 | I |
| 0x700110dd4c | branches on dword +0x20 equal 4, virtual slot +0x78 | I |
| 0x700110ddfc | reads byte at +0x28 of object at +0xaa8 | I |
| 0x700110de2c | null-checks pointer at +0x1b0a8 via +0x620, calls f_700183e8e0 | I |
| 0x700110df70 | large routine on pointer at +0x1b0a8, calls f_700079f470 | I |
| 0x700110e318 | if pointer at +0x1b0a8 non-null, calls f_70006b56c0 | I |
| 0x700110e3ac | if pointer at +0x1b0a8 non-null, calls f_70006b56c0 | I |
| 0x700110e440 | if pointer at +0x1b0a8 non-null, calls f_70006b56c0 | I |
| 0x700110e4d4 | if pointer at +0x1b0a8 non-null, calls f_70006b56c0 | I |
| 0x700110e568 | if pointer at +0x1b0a8 non-null, calls f_70006b56c0 | I |
| 0x700110e5fc | checks pointer at +0x1b0a8, calls f_70006b56c0 then zeroes result | I |
| 0x700110e700 | fetches pointer at +0x1b0b0, calls f_7000205b74 | I |
| 0x700110e884 | reads pointer at +0x1b0b0, calls f_700028f77c and f_7000205b74 | I |
| 0x700110e9d4 | gates on f_7001824b74(0x13) byte equal 4, calls f_7000e57d70 | I |
| 0x700110ea48 | if +0x1b0a8 pointer set, calls f_7000d1cd98 | I |
| 0x700110eac8 | checks +0x1b0a8 pointer, calls f_700184b3a0 with id from f_7000d1cd78 | I |
| 0x700110ebe8 | returns 0 unless pointer at +0x1b0a8 is set | I |
| 0x700110ec5c | if +0x1b0a8 pointer set, calls f_7001877f1c | I |
| 0x700110ece0 | if +0x1b0a8 pointer set, calls f_7000ed2780 | I |
| 0x700110ed90 | gated on f_7001824b74(0x13)==4, calls f_700043b308 and f_7000453408 | I |
| 0x700110ee6c | reads dword at global+0x26584, calls f_700076d884 | I |
| 0x700110ef00 | reads dword at global+0x26584, converts via f_700183aa1c | I |
| 0x700110ef84 | zero-fills stack record then calls f_700079f470 | I |
| 0x700110f010 | reads dword at global+0x26584, converts via f_700183aa1c | I |
| 0x700110f0a0 | gated on f_7001824b74(0x13)==4, computes via f_7001824f80 | I |
| 0x700110f1d4 | null-checks +0x1b0a8, then calls f_7000446d68 | I |
| 0x700110f234 | null-checks +0x1b0a8, then calls f_7000446d68 | I |
| 0x700110f294 | null-checks +0x1b0a8, then calls f_7000446d68 | I |
| 0x700110f2f4 | queries +0x1b0a8 then calls f_700184cc20 with id | I |
| 0x700110f38c | calls f_7001824b74(1) then f_7000767774, stores result | I |
| 0x700110f3b8 | calls f_7001824b74(1) then f_70007676e4, stores result | I |
| 0x700110f3e4 | reads id +0x120 and +0x1b0a8 entry, calls f_7000205b74 | I |
| 0x700110f614 | queries flag 0xb8 of container +0x10, stores low bit | I |
| 0x700110f650 | queries flag 0xb9 of container +0x10, stores low bit | I |
| 0x700110f68c | queries flag 0xba of container +0x10, stores low bit | I |
| 0x700110f6c8 | reads dword at global+0x26584, converts via f_700183aa1c | I |
| 0x700110f74c | reads dword at global+0x26584, converts via f_700183aa1c | I |
| 0x700110f7d0 | reads dword at global+0x26584, converts via f_700183aa1c | I |
| 0x700110f854 | reads dword at global+0x26584, converts via f_700183aa1c | I |
| 0x700110f8d8 | reads dword at global+0x26584, calls f_700076d8cc | I |
| 0x700110f96c | inverts dword at +0x26584, tests mask bits, calls f_7000205b74 | I |
| 0x700110fa18 | queries +0x1b0a8 then f_70006b56c0, else stores 0xfe | I |
| 0x700110fab8 | returns bit 0 of dword at global+0x2658b | I |
| 0x700110fadc | keys on dword at +0x26198, calls f_7001843da0 and f_700183bb44 | I |
| 0x700110fd54 | checks byte +0x58 then calls f_70010924b4 with 9 | I |
| 0x700110fdb4 | calls f_7001877f1c at +0x880 then f_700181cbdc at +0x998 | I |
| 0x700110fe1c | clears element 6 of container +0x620, returns 0 | I |
| 0x700110fe50 | clears element 8 of container +0x620, returns 0 | I |
| 0x700110fe84 | clears element 4 of container +0x620, returns 0 | I |
| 0x700110feb8 | clears element 2 of container +0x620, returns 0 | I |
| 0x700110feec | finds object by id 1 and +0x120, reads floats +0x190/+0x198 | I |
| 0x700110ff60 | calls f_7000d47544 on object at +0x6b8, returns low bit | I |
| 0x700110ff94 | returns bit 60 of global qword at +0x26584 | I |
| 0x700110ffb8 | returns 1 when f_7001824b74(0x13) byte equals 7 | I |
| 0x700110ffec | picks id 0x37/0x38 from +0x120 flag, calls f_7001824b74 | I |
| 0x7001110050 | large switch on f_7001824b74(0x13)==3, calls f_7001853010 | I |
| 0x70011103dc | keyed lookup at +0x998 by +0x120, sets result 0 | I |
| 0x7001110444 | keyed lookup at +0x998 by +0x120, sets result 0 | I |
| 0x70011104ac | on f_7001824b74(0x13)==1 branch, calls f_7001822db0 | I |
| 0x70011105a0 | on f_7001824b74(0x13)==1 branch, calls f_7001822db0 | I |
| 0x7001110694 | returns dword at global+0x26248 | I |
| 0x70011106b4 | passes id +0x120 and dword at +0x26168 to f_700184abb4 | I |
| 0x7001110778 | passes id +0x120 and dword at +0x26168 to f_700184abb4 | I |
| 0x700111083c | passes id +0x120 and dword at +0x26168 to f_700184abb4 | I |
| 0x7001110900 | passes id +0x120 and dword at +0x26168 to f_700184abb4 | I |
| 0x70011109c4 | passes id +0x120 and dword at +0x26168 to f_700184abb4 | I |
| 0x7001110a88 | passes id +0x120 and dword at +0x26168 to f_700184abb4 | I |
| 0x7001110b4c | same +0x26168 id path with extra float locals, calls f_700184abb4 | I |
| 0x7001110cb4 | passes id +0x120 and dword at +0x26168 to f_700184abb4 | I |
| 0x7001110d78 | reads dword at +0x6a0, calls f_7001822a34 then f_7001822f50 | I |
| 0x7001110ef0 | reads dword at +0x6a0, calls f_7001822a34 then f_7001822f50 | I |
| 0x7001111068 | reads dword at +0x6a0, calls f_7001822a34 then f_7001822f50 | I |
| 0x70011111e0 | reads dword at +0x6a0, calls f_7001822a34 then f_7001822f50 | I |
| 0x7001111358 | reads dword at global+0x2615c, calls f_700183aab0 | I |
| 0x7001111404 | reads qword at global+0x26584, calls f_700065c824 | I |
| 0x7001111478 | resolves object at +0xda0 by id at +0x2615c | I |
| 0x70011114e0 | reads dword at global+0x26584, calls f_700076d884 | I |
| 0x7001111574 | reads dword at global+0x26584, converts via f_700183aa1c | I |
| 0x70011115f8 | reads dword at global+0x26584, converts via f_700183aa1c | I |
| 0x700111167c | reads dword at global+0x26584, converts via f_700183aa1c | I |
| 0x7001111700 | null-checks +0x620 then reads dword at +0x26584, calls f_700184aca0 | I |
| 0x70011117cc | resolves object +0xda0 by id at +0x2615c, returns result | I |
| 0x7001111830 | resolves object +0xda0 by id at +0x2615c, returns result | I |
| 0x7001111894 | resolves by id at +0x2615c and stores float 0 | I |
| 0x700111190c | resolves object +0xda0 by id at +0x2615c, returns result | I |
| 0x7001111970 | resolves object +0xda0 by id at +0x2615c, returns result | I |
| 0x70011119d4 | tests masked inverted dword at +0x26584, calls f_700183e8e0 | I |
| 0x7001111a50 | tests masked inverted dword at +0x26584, calls f_700183e8e0 | I |
| 0x7001111ad0 | tests masked inverted dword at +0x26584, calls f_700183e8e0 | I |
| 0x7001111b50 | calls f_7000e602c0 with selector 2 and key from +0x120 | I |
| 0x7001111bac | calls f_7000e602c0 with selector 3 and key from +0x120 | I |
| 0x7001111c08 | calls f_7000e602c0 with selector 5 and key from +0x120 | I |
| 0x7001111c64 | calls f_7000e602c0 with selector 4 and key from +0x120 | I |
| 0x7001111cc0 | calls f_7000e602c0 with selector 6 and key from +0x120 | I |
| 0x7001111d1c | calls f_7000e602c0 with selector 7 and key from +0x120 | I |
| 0x7001111d78 | calls f_7000e602c0 with selector 8 and key from +0x120 | I |
| 0x7001111dd4 | calls f_7000e602c0 with selector 0 and key from +0x120 | I |
| 0x7001111e30 | calls f_7000e602c0 with selector 1 and key from +0x120 | I |
| 0x7001111e8c | reads dword at global+0x26584, converts via f_700183aa1c | I |
| 0x7001111f10 | passes id +0x120 and dword at +0x26168 to f_700184abb4 | I |
| 0x7001111fd4 | virtual call slot +0x1a0 on object at +0xb40, stores result | I |
| 0x700111200c | resolves via +0xda0 with id at +0x6a0, calls f_700184ae7c | I |
| 0x70011120b0 | clamps dword at +0x25f14 to 0x12 then indexes table | I |
| 0x70011120ec | reads dword pair at +0x25f0c, returns 4 when first is zero | I |
| 0x700111212c | compares floats at +0x25f0c and +0x0, returns index plus 1 | I |
| 0x700111217c | compares floats at +0x25f10 and +0xc, returns 0 or 2 | I |
| 0x70011121d0 | reads pointer at +0x1b078 via +0x620, calls f_7000e602c0 | I |
| 0x700111228c | reads pointer at +0x1b080 via +0x620, calls f_7000e602c0 | I |
| 0x7001112348 | reads pointer at +0x1b088 via +0x620, calls f_7000e602c0 | I |
| 0x7001112404 | tests +0x120 flag with f_7001824b74(0x13), calls f_700184aca0 | I |
| 0x70011124fc | null-checks +0x620 then reads pointer at +0x1b060, calls f_700184aca0 | I |
| 0x70011125ac | null-checks +0x620 then reads pointer at +0x1b060, converts result | I |
| 0x7001112684 | returns dword at +0x262dc when no more than 3, else -1 | I |
| 0x70011126b4 | returns bit 61 of global qword at +0x26584 | I |
| 0x70011126d8 | returns dword at global+0x261d0 | I |
| 0x70011126f8 | calls f_7000e602c0 with selector 0x1f and key from +0x120 | I |
| 0x7001112754 | calls f_7000e602c0 with selector 0x20 and key from +0x120 | I |
| 0x70011127b8 | passes id +0x120 and qword at +0x1ae68 to f_700184aca0 | I |
| 0x700111285c | resolves object +0xda0 by id at +0x2615c | I |
| 0x70011128cc | resolves object +0xda0 by id at +0x26198 | I |
| 0x700111293c | returns dword at global+0x2621c | I |
| 0x700111295c | gets singleton then looks up entry 0x24 via f_7000dd87c4 | I |
| 0x70011129a4 | gets singleton then looks up entry 0x20 via f_7000dd87c4 | I |
| 0x70011129ec | increments dword at +0x1adec, calls f_7000205b74 | I |
| 0x7001112a4c | when +0x6b8 fields +0x10/+0x14 are zero, builds via f_70001f helpers | I |
| 0x7001112d00 | calls f_70000a8e40 and stores its low bit | I |
| 0x7001112d28 | maps dword at +0x1aeb0 minus 1 through table at +0x5d8 | I |
| 0x7001112d68 | returns dword at +0x1aeac when no more than 0x1e, else -1 | I |
| 0x7001112d98 | tests inverted dword at +0x26584 against mask 0x120 | I |
| 0x7001112dec | branches on dword at +0x20 equal 6 through +0x688 | I |
| 0x7001112e98 | reads qword at +0x26584 with float locals, calls f_700076d884 | I |
| 0x7001112f6c | reads qword at +0x26584 with float locals, calls f_700076d884 | I |
| 0x7001113040 | converts byte at +0x1b001 from 0xff, returns count plus 1 | I |
| 0x70011130d0 | converts byte at +0x1afff from 0xff, returns count plus 1 | I |
| 0x7001113160 | converts byte at +0x1b000 from 0xff, returns count plus 1 | I |
| 0x70011131ec | converts byte at +0x1affd from 0xff, returns count plus 1 | I |
| 0x700111327c | converts byte at +0x1affe from 0xff, returns count plus 1 | I |
| 0x700111330c | converts byte at +0x1b002 from 0xff, returns count plus 1 | I |
| 0x700111339c | converts byte at +0x1b003 from 0xff, returns count plus 1 | I |
| 0x700111342c | converts byte at +0x1affc from 0xff, returns count plus 1 | I |
| 0x70011134bc | when bit 3 of +0x26584 set, converts float at +0x1a000 to int | I |
| 0x70011134f8 | maps dword at +0x1ae8c minus 0x1f through a table | I |
| 0x7001113544 | converts dword at global+0x25dec to float | I |
| 0x7001113564 | gated on f_7001824b74(0x13)==4, then queries +0x1b0a8 | I |
| 0x70011135d0 | on f_7001824b74(0x13)==4 calls f_700040fa04 | I |
| 0x7001113628 | reads pointer at +0x1b0a8, filters via f_70006e2f54 and f_70006e3ee4 | I |
| 0x7001113980 | reads pointer at +0x1b0a8, filters via f_70006e39a8 variant | I |
| 0x7001113cd8 | iterates pointer at +0x1b0a8, tests byte from f_70006e3ee4 | I |
| 0x7001113ff4 | on f_7001824b74(0x13)==4 converts entry via f_700183f6e4 | I |
| 0x70011140b8 | queries +0x1b0a8 then calls f_70006e7b4c and f_70006e3d40 | I |
| 0x70011142e0 | queries +0x1b0a8 then calls f_70006e7b4c | I |
| 0x7001114508 | queries +0x1b0a8 then calls f_70006e43a0 | I |
| 0x7001114730 | queries +0x1b0a8 then calls f_70006e3880 | I |
| 0x7001114958 | queries pointer at +0x1b0b0, calls f_7000764580 | I |
| 0x7001114a1c | on f_7001824b74(0x13)==4 calls f_700043b308 | I |
| 0x7001114a68 | maps dword at +0x261f8 through table when no more than 0x49 | I |
| 0x7001114aa4 | returns 1 when f_70000aaea0 reports true | I |
| 0x7001114ad4 | returns bit 63 of global qword at +0x26584 | I |
| 0x7001114af8 | queries +0x1b0a8 pointer, calls f_7000205b74 | I |
| 0x7001114ba0 | queries +0x1b0a8, converts via f_700183e8e0 | I |
| 0x7001114c30 | queries +0x1b0a8, converts via f_700183e8e0 | I |
| 0x7001114cc0 | queries +0x1b0a8, calls f_70006e1d48 | I |
| 0x7001114d9c | iterates entries behind +0x1b0a8, calls f_70006e413c | I |
| 0x7001115118 | on f_7001824b74(0x13)==4 calls f_7000458cbc | I |
| 0x700111517c | lookup at +0x998 index 0, reads dword +0xc, calls f_700185bc80 | I |
| 0x7001115228 | queries +0x1b0a8, calls f_700040fa04 | I |
| 0x70011152b8 | tests float at object+0x1ae84 then takes its square root | I |
| 0x7001115320 | returns bit 0 of dword at global+0x2658c | I |
| 0x7001115344 | calls f_7000d81dd8, returns byte at +0x22 | I |
| 0x700111536c | reads byte at +0x1f8 of object at +0x818 | I |
| 0x7001115384 | queries +0x1b0a8 then calls f_700183eafc | I |
| 0x7001115414 | queries +0x1b0a8 then calls f_700183eafc | I |
| 0x70011154a4 | calls f_70002059d0(0xff), gates on byte 8, calls f_700184abb4 | I |
| 0x70011155a0 | early-exits on bit 31 of +0x216160, else calls UI helpers | I |
| 0x7001115688 | returns bit 2 of global dword at +0x21658c | I |
| 0x70011156b0 | returns 1 when pointers +0x1b0a8 or +0x1b008 set | I |
| 0x70011156e0 | returns 1 when dword at +0x215ed4 is 11..19 | I |
| 0x7001115710 | returns 1 when dword at +0x215ed8 is 11..19 | I |
| 0x7001115740 | returns 1 when dword at +0x215edc is 11..19 | I |
| 0x7001115788 | returns 1 when field at +0x478 equals 17 | I |
| 0x70011157a4 | returns 1 when field at +0x478 equals 18 | I |
| 0x70011157c0 | reads byte at +0x204 of object at +0x818 | I |
| 0x70011157d8 | virtual call slot +0x80 with 5 on +0x798 object | I |
| 0x700111589c | returns bit 4 of global dword at +0x21658c | I |
| 0x70011158c0 | queries f_7001824b74(0), then 0x18 when equal 8 | I |
| 0x7001115914 | calls f_70010871b0 on +0x798, reads +0x2161f0 | I |
| 0x7001115970 | returns field +0x200 minus 1, or -1 when 10+ | I |
| 0x7001115994 | indexes +0xda0 object by dword from +0x21615c | I |
| 0x7001115a68 | returns 1 when field at +0x478 equals 19 | I |
| 0x7001115a84 | dispatches on +0x20 of +0x688 object, bit tests | I |
| 0x7001115be0 | queries f_7001824b74(0x13), then f_70007679b4,f_7000766b50 | I |
| 0x7001115c7c | queries f_7001824b74(0x13), then f_70007679b4,f_7000766b50 | I |
| 0x7001115d18 | queries f_7001824b74(0x13), then f_70007679b4,f_7000766b50 | I |
| 0x7001115db4 | queries f_7001824b74(0x13), then f_70007679b4,f_7000766b50 | I |
| 0x7001115e50 | queries f_7001824b74(0x13), then f_70007679b4,f_7000766b50 | I |
| 0x7001115eec | queries f_7001824b74(0x13), then f_70007679b4,f_7000766b50 | I |
| 0x7001115f88 | queries f_7001824b74(0x13), then f_70007679b4,f_7000766b50 | I |
| 0x7001116024 | indexes +0x998 by +0x120, applies f_70006eda20 to +0xc | I |
| 0x7001116060 | indexes +0x998 by +0x120, applies f_7000edf20 to +0xc | I |
| 0x700111609c | indexes +0x998 by +0x120, applies f_70006edb40 to +0xc | I |
| 0x70011160d8 | indexes +0x998 by +0x120, applies f_70006ee080 to +0xc | I |
| 0x7001116114 | queries f_7001824b74(1) then calls f_70006eddc0 | I |
| 0x7001116140 | queries f_7001824b74(2) then calls f_70006eddc0 | I |
| 0x700111616c | maps bits 5,6 at +0x2658c to a state, default 0x14 | I |
| 0x700111623c | returns dword at +0x215dd0 | I |
| 0x700111625c | picks f_7001824b74(1 or 2) by +0x120 test | I |
| 0x7001116300 | picks f_7001824b74(1 or 2) after f_7000d1cd78 | I |
| 0x70011163a4 | indexes +0xda0 by +0x21615c, calls f_700181a7e8 | I |
| 0x70011164a4 | clamps dword at +0x1ae94 to 9 | I |
| 0x70011164d8 | indexes +0x998 by +0x120, element+0x50 to f_700184bf70 | I |
| 0x7001116540 | indexes +0x998 by +0x120, element+0x50 to f_700184bf70 | I |
| 0x70011165a8 | queries f_7000205b74(3), reads +0x30 of result | I |
| 0x70011165fc | queries f_7000205b74(5), reads +0x30 of result | I |
| 0x7001116650 | queries f_7000205b74(4), reads +0x30 of result | I |
| 0x70011166a4 | gated by bit 28 of +0x216584, then selector query | I |
| 0x700111671c | gated by bit 28 of +0x216584, then selector query | I |
| 0x7001116794 | gated by bit 28 of +0x216584, then selector query | I |
| 0x700111680c | reads +0x50 of +0xda0 object, tests float above 0 | I |
| 0x70011168a8 | reads +0x50 of +0xda0 object, tests float above 0 | I |
| 0x7001116944 | calls f_7000ede4f8(0) after f_7000ed2780, returns bit | I |
| 0x7001116974 | gated by bit 11 at +0x26584, returns bit 27 | I |
| 0x70011169bc | queries f_7001824b74(0x13), then f_70007679b4,f_7000766b50 | I |
| 0x7001116a58 | one-time init of statics +0xc80,+0xc88 under __cxa_guard | C |
| 0x7001116b58 | indexes +0x998 by +0x120, applies f_70006eda20 to +0xc | I |
| 0x7001116b94 | indexes +0x998 by +0x120, applies f_70006edf20 to +0xc | I |
| 0x7001116bd0 | indexes +0x998 by +0x120, applies f_70006edb40 to +0xc | I |
| 0x7001116c0c | indexes +0x998 by +0x120, applies f_70006ee080 to +0xc | I |
| 0x7001116c48 | queries f_7001824b74(2) then calls f_70006eddc0 | I |
| 0x7001116c74 | queries f_7001824b74(1) then calls f_70006edc60 | I |
| 0x7001116ca0 | returns bit 13 of global dword at +0x21658c | I |
| 0x7001116cc4 | returns bit 11 of global dword at +0x21658c | I |
| 0x7001116ce8 | calls f_70016703f0 then f_700166a51c on its +0x8 | I |
| 0x7001116d18 | tests flag 0xbd on +0x10 of +0x620 object | I |
| 0x7001116d54 | tests flag 0xbe on +0x10 of +0x620 object | I |
| 0x7001116d90 | indexes table at +0x216a8c by dword +0x2161c4 | I |
| 0x7001116de0 | indexes +0x998 with 0, reads +0xc, selector 0x13 | I |
| 0x7001116ea4 | tests field +0x40 of f_7000205444 object in 6..8 | I |
| 0x7001116ef0 | returns bit 14 of global dword at +0x21658c | I |
| 0x7001116f14 | indexes +0x998 by +0x120, applies f_70006ee1e0 to +0xc | I |
| 0x7001116f50 | indexes +0x998 by +0x120, applies f_70006ee1e0 to +0xc | I |
| 0x7001116f8c | passes +0x120 index and +0x620 manager to f_7000e578c0 | I |
| 0x7001116fc4 | passes +0x120 index and +0x620 manager to f_7000e578c0 | I |
| 0x7001116ffc | null-checks f_7000205444, else queries f_700165xxx counters | I |
| 0x70011171c0 | calls f_7000ede6f0 twice with x2=1 after f_7000ed2780 | I |
| 0x700111722c | indexes +0xda0 by +0x21615c, then f_700028e4c8 | I |
| 0x700111728c | indexes +0x998 by +0x120, element+0x50 to f_700184aca0 | I |
| 0x700111730c | indexes +0x998 by +0x120, element+0x50 to f_700184aca0 | I |
| 0x700111738c | indexes +0x998 by +0x120, element+0x50 to f_700184aca0 | I |
| 0x700111740c | indexes +0x998 by +0x120, element+0x50 to f_700184aca0 | I |
| 0x700111748c | indexes +0x998 by +0x120, element+0x50 to f_700184aca0 | I |
| 0x700111750c | indexes +0x998 by +0x120, passes 5 to f_700184aca0 | I |
| 0x700111758c | indexes +0x998 by +0x120, element+0x50 to f_700184aca0 | I |
| 0x700111760c | indexes +0x998 by +0x120, element+0x50 to f_700184aca0 | I |
| 0x700111768c | indexes +0x998 by +0x120, element+0x50 to f_700184aca0 | I |
| 0x700111770c | reads +0x1ae68 index then branches into state lookup | I |
| 0x70011177bc | sets flag when f_70000aa500 false and f_70000aa3f0 is 2 | I |
| 0x70011177fc | returns dword at +0x215fbc | I |
| 0x700111781c | returns dword at +0x215fc4 | I |
| 0x700111783c | returns max of dwords at +0x25fbc and +0x25fc4 | I |
| 0x7001117868 | queries f_700076e640(0,0), then three field readers | I |
| 0x70011178c4 | returns dword at +0x215fc0 | I |
| 0x70011178e4 | returns dword at +0x215fc8 | I |
| 0x7001117904 | returns max of dwords at +0x25fc0 and +0x25fc8 | I |
| 0x7001117930 | queries f_700076e640(1,0), then three field readers | I |
| 0x700111798c | indexes +0xda0 by +0x21615c, reads three fields | I |
| 0x70011179f0 | returns 1 when field at +0x478 equals 21 | I |
| 0x7001117a0c | returns 1 when field at +0x478 equals 22 | I |
| 0x7001117a28 | returns bit 12 of global dword at +0x21658c | I |
| 0x7001117a4c | returns 1 when mask 0x1800 at +0x21658c clear | I |
| 0x7001117a74 | compares dword at +0x215d8c with dword at +0x215d98 | I |
| 0x7001117ac0 | compares dword at +0x215d70 with manager field +0x0 | I |
| 0x7001117b0c | range-checks float at +0x25d70 against 1.0f/-1.0f | I |
| 0x7001117b64 | calls f_7000d1fbac(1,0,1,1) on +0x128, then f_700045f1b4 | I |
| 0x7001117bd0 | calls f_7000d1fbac(1,0,1,1) on +0x128, then f_700045f1b4 | I |
| 0x7001117c3c | calls f_7000d1fbac(1,0,1,1) on +0x128, then f_700045f1b4 | I |
| 0x7001117ca8 | calls f_7000d1fbac(1,0,1,1) on +0x128, then f_700045f1b4 | I |
| 0x7001117d14 | calls f_7000d1fbac(1,0,1,1) on +0x128, then f_700045f1b4 | I |
| 0x7001117d80 | calls f_7000d1fbac(1,0,1,1) on +0x128, then f_700045f1b4 | I |
| 0x7001117dec | calls f_7000d1fbac(1,0,1,1) on +0x128, then f_700045f1b4 | I |
| 0x7001117e58 | calls f_7000d1fbac(1,0,1,1) on +0x128, then f_700045f1b4 | I |
| 0x7001117ec4 | calls f_7000d1fbac(1,0,1,1) on +0x128, then f_700045f1b4 | I |
| 0x7001117f54 | if f_7000d1fd84 true, calls f_700045f1b4(0x54,1,0) | I |
| 0x7001117fb0 | if f_7000d1fd84 true, calls f_700045f1b4(0x54,1,1) | I |
| 0x700111800c | if f_7000d1fd84 true, calls f_700045f1b4(0x54,1,2) | I |
| 0x7001118068 | if f_7000d1fd84 true, calls f_700045f1b4(0x54,2,0) | I |
| 0x70011180c4 | if f_7000d1fd84 true, calls f_700045f1b4(0x54,2,1) | I |
| 0x7001118120 | if f_7000d1fd84 true, calls f_700045f1b4(0x54,2,2) | I |
| 0x700111817c | if f_7000d1fd84 true, calls f_700045f1b4(0x54,3,0) | I |
| 0x70011181d8 | if f_7000d1fd84 true, calls f_700045f1b4(0x54,3,1) | I |
| 0x7001118234 | if f_7000d1fd84 true, calls f_700045f1b4(0x54,3,2) | I |
| 0x70011182c0 | large query f_7001824b74, then f_70006650e4/f_7000767820 chain | I |
| 0x7001118490 | large query f_7001824b74, then f_70006650e4/f_7000767820 chain | I |
| 0x7001118654 | gated by byte +0x7a4, queries f_700076e640(1) and f_700073f854 | I |
| 0x70011186dc | gated by byte +0x7a4, queries f_700076e640(0) and f_700073f854 | I |
| 0x7001118764 | gated by +0x7a4 byte, reads +0x25fc0, calls f_700073f854 | I |
| 0x700111883c | gated by +0x7a4 byte, reads +0x25fbc, calls f_700073f854 | I |
| 0x7001118914 | returns 0 when +0x25fc0 dword +0x10 above +0x8 | I |
| 0x7001118954 | returns 0 when +0x25fbc dword +0x10 above +0x8 | I |
| 0x7001118994 | calls f_70001f7720(index 5), returns 0xfe | I |
| 0x7001118af0 | tests f_70002e4650(0) equals 0x12 after null check | I |
| 0x7001118b44 | tests f_70002e4650(1) equals 0x12 after null check | I |
| 0x7001118b98 | returns dword at +0x26298 | I |
| 0x7001118bb8 | returns dword at +0x2629c | I |
| 0x7001118bd8 | tests flag 0xbf on +0x10 of +0x620 object | I |
| 0x7001118c14 | tests flag 0xc0 on +0x10 of +0x620 object | I |
| 0x7001118c50 | tests flag 0xc1 on +0x10 of +0x620 object | I |
| 0x7001118c8c | tests flag 0xc2 on +0x10 of +0x620 object | I |
| 0x7001118cc8 | tests flag 0xc3 on +0x10 of +0x620 object | I |
| 0x7001118d04 | tests flag 0xc4 on +0x10 of +0x620 object | I |
| 0x7001118d40 | returns bit 22 of global dword at +0x21658c | I |
| 0x7001118d64 | returns bit 23 of global dword at +0x21658c | I |
| 0x7001118d88 | queries f_7001824b74(0x13), then f_700076760c | I |
| 0x7001118df8 | indexes +0xb50 table by field +0x30 minus 1 | I |
| 0x7001118e34 | returns bit 21 of global dword at +0x21658c | I |
| 0x7001118e58 | returns dword at +0x262a0 | I |
| 0x7001118e78 | gated by bit 24 of +0x21658c, calls f_700165c5a8 | I |
| 0x7001118ed8 | gated by bit 24, tests byte +0x0 against 4 | I |
| 0x7001118f18 | switches f_700076c6b0 result against 0x19, indexes x10=0x2416410 | I |
| 0x7001118f7c | long handler: indexes by +0x216198, calls f_700181a6bc | I |
| 0x7001119174 | tests +0x40 then +0x998 lookup, checks 2-bit enum | I |
| 0x70011191ec | returns dword at +0x215df0 | I |
| 0x700111920c | compares dword at +0x215d90 with +0x215d9c | I |
| 0x7001119258 | compares dword at +0x215d74 with manager field +0x0 | I |
| 0x70011192a4 | range-checks float at +0x25d74 against 1.0f/-1.0f | I |
| 0x70011192fc | tests float at +0x215d54 not above 1.0f | I |
| 0x7001119328 | tests float at +0x215d54 not below -1.0f | I |
| 0x7001119354 | looks up +0xda0 by +0x120, calls f_70006b56c0 | I |
| 0x70011193c0 | lookup by +0x120 then f_700027c760 and f_7001868ff8 | I |
| 0x7001119434 | lookup by +0x120, calls f_7001868ff8 | I |
| 0x7001119484 | reads +0x6a0 index and +0x216164, calls f_70006b56c0 | I |
| 0x700111951c | reads +0x6a0 index and +0x216164, calls f_70006b56c0 | I |
| 0x70011195b4 | gated by bit 28 of +0x216584, then f_70007679b4 | I |
| 0x7001119608 | gated by bit 28 of +0x216584, then f_70007679b4 | I |
| 0x700111965c | reads +0x120 index, calls f_7001822a34/f_7001822db0 | I |
| 0x70011196dc | reads +0x120 index, calls f_7001822a34/f_7001822db0 | I |
| 0x700111975c | reads +0x120 index, calls f_7001822a34/f_7001822db0 | I |
| 0x70011197dc | reads +0x120 index, calls f_7001822a34/f_7001822db0 | I |
| 0x700111985c | indexes +0x998, calls f_70006ed220 then f_7000651f98 | I |
| 0x70011198d4 | forwards f_7000d1e7b8/f_7000d1ebb0 chain to f_70014addc4 | I |
| 0x7001119990 | reads +0x120 and +0x216168, calls f_700184abb4 | I |
| 0x7001119a20 | reads +0x120 and +0x216168, calls f_700184abb4 | I |
| 0x7001119ab4 | reads +0x120 and +0x216168, calls f_700184abb4 | I |
| 0x7001119b48 | returns bit 25 of global dword at +0x21658c | I |
| 0x7001119b70 | converts float at +0x215dbc to signed int | I |
| 0x7001119b9c | virtual slot +0x100 dispatch, then f_700181a678 with 0xb | I |
| 0x7001119c30 | virtual slot +0x100 dispatch, then f_700181a678 with 0xb | I |
| 0x7001119cc8 | virtual slot +0x100 dispatch, then f_700065f1f4 with 0xb | I |
| 0x7001119d50 | virtual slot +0x100 dispatch, then f_700181a678 with 0xb | I |
| 0x7001119de4 | virtual slot +0x100 dispatch, then f_700181a678 with 0xb | I |
| 0x7001119e7c | virtual slot +0x100 dispatch, then f_700181a678 with 0xb | I |
| 0x7001119f14 | virtual slot +0x100 dispatch, then f_700181a678 with 0xb | I |
| 0x7001119fa8 | virtual slot +0x100 dispatch, then f_700181a678 with 0xb | I |
| 0x700111a03c | virtual slot +0x100 dispatch, then f_700181a678 with 0xb | I |
| 0x700111a0d0 | virtual slot +0x100 dispatch, then f_700181a678 with 0xb | I |
| 0x700111a160 | virtual slot +0x100 dispatch, then f_700181a678 with 0xb | I |
| 0x700111a1f8 | virtual slot +0x100 dispatch, then f_700181a678 with 0xb | I |
| 0x700111a290 | virtual slot +0x100 dispatch, then f_700181a678 with 0xb | I |
| 0x700111a324 | virtual slot +0x100 dispatch, then f_700181a678 with 0xb | I |
| 0x700111a3bc | indexes +0xda0 by +0x21615c, calls f_7001868ff8 | I |
| 0x700111a414 | indexes +0xda0 by +0x21615c, calls f_7001868ff8 | I |
| 0x700111a46c | indexes +0xda0 by +0x21615c, calls f_7001868ff8 | I |
| 0x700111a4c4 | range-checks float at +0x25d38 against 1.0f/-1.0f | I |
| 0x700111a52c | range-checks float at +0x25d38 against 1.0f/-1.0f | I |
| 0x700111a594 | returns dword at +0x5b0 | I |
| 0x700111a5a8 | returns dword at +0x215df4 | I |
| 0x700111a5d0 | queries f_7001824b74(4) and reads +0x216584 | I |
| 0x700111a630 | forwards through f_7000d1e7b8/f_7000d1ebb0 to f_70014ade5c | I |
| 0x700111a6e8 | forwards through f_7000d1e7b8/f_7000d1ebb0 to f_70014ade5c | I |
| 0x700111a7a0 | forwards through f_7000d1e7b8/f_7000d1ebb0 to f_70014ade5c | I |
| 0x700111a858 | forwards through f_7000d1e7b8/f_7000d1ebb0 to f_70014ade5c | I |
| 0x700111a910 | forwards through f_7000d1e7b8/f_7000d1ebb0 to f_70014ade5c | I |
| 0x700111a9c8 | when +0x1ae68 equals 4, returns dword at +0x2e8 | I |
| 0x700111aa04 | when +0x1ae68 equals 5, returns dword at +0x2e8 | I |
| 0x700111aa40 | getter: calls f_7000d1e7b8, reads field 0x1ae68 under +0x620 | I |
| 0x700111ab00 | getter: calls f_7000d1e7b8, reads field 0x1ae68 under +0x620 | I |
| 0x700111abc0 | getter: calls f_7000d1e7b8, reads field 0x1ae68 under +0x620 | I |
| 0x700111ac80 | getter: f_7000d1e7b8 then f_7000d6b234 at field 0x1b060 | I |
| 0x700111ad34 | getter: f_7000d1e7b8 then f_7000d6b208 at field 0x1b068 | I |
| 0x700111ade8 | getter: f_7000d1e7b8 then f_70014adea0 at field 0x1ae68 | I |
| 0x700111aeb0 | getter: f_7000d1e7b8 then f_70014adea0 at field 0x1ae68 | I |
| 0x700111af78 | getter: f_7000d1e7b8 then f_70014adea0 at field 0x1ae68 | I |
| 0x700111b040 | virtual getter: calls slot +0x58 of object +0x6b8 with arg 1 | I |
| 0x700111b08c | returns low byte of f_700043e63c result | I |
| 0x700111b0c4 | returns bit 0 of f_70000aa6c0 result | I |
| 0x700111b0ec | reads 32-bit global field at +0x261ec | I |
| 0x700111b10c | gets view via f_7000d1cd78, reads +0x120, null-guards +0xc00 | I |
| 0x700111b188 | gets view via f_7000d1cd98, reads +0x120, null-guards +0xc00 | I |
| 0x700111b204 | checks field +0xe58 equals 7 on f_70008e0510 object | I |
| 0x700111b2a4 | checks field +0xe58 equals 7 on f_70008e0510 object | I |
| 0x700111b330 | checks field +0xe58 equals 7 on f_70008e0510 object | I |
| 0x700111b3bc | checks +0xe58 equals 7 then stores derived value | I |
| 0x700111b488 | zeroes output then checks +0xe58 equals 7 | I |
| 0x700111b524 | zeroes output, checks +0xe58 equals 9 | I |
| 0x700111b5c4 | zeroes output, checks +0xe58 equals 9 | I |
| 0x700111b668 | zeroes output, checks +0xe58 equals 9 | I |
| 0x700111b708 | zeroes output, checks +0xe58 equals 9 | I |
| 0x700111b7ac | checks +0xe58 equals 9 then 24 further ops | I |
| 0x700111b844 | zeroes output, checks +0xe58 equals 9 | I |
| 0x700111b8e4 | checks +0xe58 equals 9 then stores 0xfe sentinel twice | I |
| 0x700111b9bc | reads global +0x1ae18, returns 3 when increment hits zero | I |
| 0x700111ba24 | reads global +0x1ae28, returns 2 when increment hits zero | I |
| 0x700111ba8c | reads 32-bit global field at +0x25df8 | I |
| 0x700111baac | reads +0x120 id, compares to 0, uses manager +0xda0 | I |
| 0x700111bb68 | reads +0x120 id, compares to 0, uses manager +0xda0 | I |
| 0x700111bc24 | tests bit 0 of f_700181c784 on manager +0xda0 | I |
| 0x700111bcec | tests bit 0 of f_700181c784 on manager +0xda0 | I |
| 0x700111bdb4 | looks up +0x998 table entry and reads +0x50 | I |
| 0x700111be3c | two lookups on manager +0xda0, reads entry +0xc | I |
| 0x700111becc | checks field +0x58 of object at +0x1e8 equals 1 | I |
| 0x700111bef0 | loads pointer +0x1b0a8, returns 0xa when null | I |
| 0x700111bfb4 | looks up object 1 via f_7000205b74 then +0x998 table | I |
| 0x700111c008 | queries manager +0xda0 via f_700181cac4 then tests bit | I |
| 0x700111c088 | compares global +0x25dfc against 0.25f | I |
| 0x700111c100 | compares global +0x25dfc against 0.25f | I |
| 0x700111c178 | tests bit from f_70002ed788, else f_70002ed76c | I |
| 0x700111c1c8 | queries counter at +0x100d88, keeps value when 1 to 5 | I |
| 0x700111c204 | resets counter at +0x100d88 via f_7001269c04 | I |
| 0x700111c234 | checks field +0x478 equals 23 | I |
| 0x700111c250 | reads +0x1ae68, range-tests it, tails f_700021e1ac | I |
| 0x700111c294 | reads global +0x2632c through +0x460, calls f_7000e59908 | I |
| 0x700111c2dc | reads +0x2632c, calls helper when non-zero | I |
| 0x700111c33c | returns 32-bit field at +0x2632c | I |
| 0x700111c35c | checks global +0x2632c for 5 and value above 3 | I |
| 0x700111c398 | checks global +0x2632c for 0x39 and 0x13 | I |
| 0x700111c3d4 | reads global +0x262fc, maps via f_700184aca0 | I |
| 0x700111c4a8 | reads global +0x26300, maps via f_700184aca0 | I |
| 0x700111c57c | reads global +0x2630c, builds text via f_700066c9d0 | I |
| 0x700111c6f4 | reads +0x2630c, formats via f_700028f77c | I |
| 0x700111c844 | increments global +0x262fc then compares | I |
| 0x700111c8c0 | reads +0x262fc through +0x460, calls f_700184aca0 | I |
| 0x700111c988 | reads byte +0xc0 of object at +0x728 | I |
| 0x700111c9a0 | large builder: f_700183f6e4 and f_700183e8e0, 125 ops | I |
| 0x700111cbd8 | reads field +0x20 of object +0x818 then adds 1 | I |
| 0x700111cc20 | returns 32-bit field at +0x262c8 | I |
| 0x700111cc40 | reads pointer +0x26584 and processes via f_700181a6bc | I |
| 0x700111ccfc | checks +0x90 of object +0x728, calls f_700021f098 | I |
| 0x700111cd50 | checks +0x90 of +0x728 then tails f_700021f0d8 | I |
| 0x700111cda0 | reads +0x120, manager +0xda0 entry +0xc, calls f_70001ea600 | I |
| 0x700111ce70 | tests sign bit of global +0x26168 | I |
| 0x700111cf2c | returns whether global +0x262b8 is above zero | I |
| 0x700111cf58 | returns whether global +0x262b4 is above zero | I |
| 0x700111cf84 | reads +0x9e0 index then f_700181c7f8 lookup | I |
| 0x700111d020 | reads +0x9e0 index, calls f_70006b7f54 | I |
| 0x700111d0c0 | builds UI element via f_700183e8e0 with format 0x54 | I |
| 0x700111d25c | builds UI element via f_700183e8e0 with format 0x28 | I |
| 0x700111d400 | returns low 16 bits of f_70006d69e0 result | I |
| 0x700111d428 | reads +0x320 of object at +0xad0 then +0xc0 | I |
| 0x700111d444 | returns 32-bit field at +0x26338 | I |
| 0x700111d464 | reads 16-bit field at +0x4a | I |
| 0x700111d484 | tests bit 0 of 64-bit global +0x2658c | I |
| 0x700111d4a8 | checks field +0x20 equals 3 of object +0x688 | I |
| 0x700111d56c | checks field +0x20 equals 3 of object +0x688 | I |
| 0x700111d630 | large query: f_7001824b74(0x13), stores 0xfe sentinel | I |
| 0x700111d85c | checks pointer +0x1b0a8 through +0x460 after f_70004276e0 | I |
| 0x700111d8bc | checks pointer +0x1b0a8 through +0x460 after f_7000427530 | I |
| 0x700111d91c | tests f_7000426d40 then f_7000428250 bit | I |
| 0x700111d968 | combines f_7000426d40 with f_7000428430 and +0x1b0a8 | I |
| 0x700111da50 | tests f_7000426d40 then f_70004285a0 bit | I |
| 0x700111dab4 | large builder using +0x1b0b0 field and f_700183e8e0 | I |
| 0x700111ddb4 | reads pointer +0x1b0b0, calls f_700183f6e4 | I |
| 0x700111dec0 | query f_7001824b74(0x13) then f_70001db950 lookup | I |
| 0x700111dff0 | query f_7001824b74(0x13) then f_70001db950 lookup | I |
| 0x700111e114 | checks mode 4 from f_7001824b74(0x13) then builds | I |
| 0x700111e200 | mode-4 query then f_70001db950 object lookup | I |
| 0x700111e310 | mode-4 query then f_70001db950 object lookup | I |
| 0x700111e430 | mode-4 query then f_70001db950 object lookup | I |
| 0x700111e550 | mode-4 query then f_70001db950 object lookup | I |
| 0x700111e670 | mode-4 query then f_70001db950 object lookup | I |
| 0x700111e790 | mode query f_7001824b74(0x13) then f_70001db950 lookup | I |
| 0x700111e8a0 | mode 4 check then +0x1b0a8 pointer via f_700183ab7c | I |
| 0x700111e940 | when mode is 4 calls f_7000428000 | I |
| 0x700111e980 | switches on global +0x262f4 through a jump table | I |
| 0x700111e9c0 | conditional large builder gated by f_70000a7fb0 | I |
| 0x700111ec64 | large query: f_7001824b74 plus +0xda0 manager lookups | I |
| 0x700111ee7c | mode 4 check then reads global +0x26410 | I |
| 0x700111eed0 | builds UI from +0x1b0a8 content via f_700183f6e4 | I |
| 0x700111f050 | mode query then f_70018263f8 and f_70006ec4d8 lookups | I |
| 0x700111f188 | builds UI list via f_700183f6e4 with +0x1b0a8 data | I |
| 0x700111f2c0 | mode 4 then +0x1b0a8 pointer, calls f_700045ee18 | I |
| 0x700111f388 | mode 4 then +0x1b0a8 pointer, calls f_700045ee18 | I |
| 0x700111f4b4 | mode 4 then +0x1b0a8 pointer, calls f_700045ee18 | I |
| 0x700111f57c | mode 4 then +0x1b0a8 pointer, calls f_700045ee18 | I |
| 0x700111f644 | reads +0x32c of object at +0xad0 then +0xc0 | I |
| 0x700111f660 | mode query then f_70001db950 with +0x120 id | I |
| 0x700111f770 | reads +0x120 view id then f_70001db950 lookup | I |
| 0x700111f830 | reads +0x120 view id then f_70001db950 lookup | I |
| 0x700111f8f0 | reads +0x120 view id then f_70001db950 lookup, 37 ops | I |
| 0x700111f9c0 | reads +0x120 view id then f_70001db950 lookup, 35 ops | I |
| 0x700111fa90 | reads +0x120 view id then f_70001db950 lookup, 34 ops | I |
| 0x700111fb60 | reads +0x120 view id then f_70001db950 lookup, 35 ops | I |
| 0x700111fc20 | reads +0x120 view id then f_70001db950 lookup, 33 ops | I |
| 0x700111fce0 | reads +0x120 view id then f_70001db950 lookup, 33 ops | I |
| 0x700111fda0 | reads +0x120 view id then f_70001db950 lookup, 31 ops | I |
| 0x700111fe60 | reads +0x120 view id then f_70001db950 lookup, 29 ops | I |
| 0x700111ff10 | reads +0x120 view id then f_70001db950 lookup, 36 ops | I |
| 0x700111ffe0 | reads +0x120 view id then f_70001db950 lookup, 32 ops | I |
| 0x70011200a0 | reads +0x120 view id then f_70001db950 lookup, 40 ops | I |
| 0x7001120180 | reads +0x120 view id then f_70001db950 lookup, 40 ops | I |
| 0x7001120260 | reads +0x120 view id, 47 further ops without f_70001e23d8 | I |
| 0x7001120360 | reads +0x120 view id, 39 further ops without f_70001e23d8 | I |
| 0x7001120440 | reads +0x120 view id, 34 further ops without f_70001e23d8 | I |
| 0x7001120500 | reads +0x120 view id then f_70001db950 lookup, 36 ops | I |
| 0x70011205d0 | reads +0x120 view id then f_70001db950 lookup, 33 ops | I |
| 0x7001120690 | reads +0x120 view id, 47 further ops without f_70001e23d8 | I |
| 0x7001120790 | reads +0x120 view id then f_70001db950 lookup, 37 ops | I |
| 0x7001120860 | reads +0x120 view id then f_70001db950 lookup, 34 ops | I |
| 0x7001120920 | reads +0x120 view id then f_70001db950 lookup, 34 ops | I |
| 0x70011209f0 | reads +0x120 view id then f_70001db950 lookup, 28 ops | I |
| 0x7001120aa0 | reads +0x120 view id then f_70001db950 lookup, 38 ops | I |
| 0x7001120b70 | reads +0x120 view id then f_70001db950 lookup, 33 ops | I |
| 0x7001120c30 | reads +0x120 view id, 30 further ops without f_70001e23d8 | I |
| 0x7001120cf0 | reads +0x120 view id, 30 further ops without f_70001e23d8 | I |
| 0x7001120db0 | reads +0x120 view id then f_70001db950 lookup, 33 ops | I |
| 0x7001120e70 | reads +0x120 view id then f_70001db950 lookup, 34 ops | I |
| 0x7001120f40 | reads +0x120 view id then f_70001db950 lookup, 35 ops | I |
| 0x7001121010 | reads +0x120 view id then f_70001db950 lookup, 40 ops | I |
| 0x70011210f0 | reads +0x120 view id then f_70001db950 lookup, 40 ops | I |
| 0x70011211d0 | reads +0x120 view id then f_70001db950 lookup, 38 ops | I |
| 0x70011212a4 | queries f_7000edea18(1) then +0x998 UI object | I |
| 0x700112130c | queries f_7000edea18(0) then +0x998 UI object | I |
| 0x7001121374 | reads byte +0xa2 of object at +0x1b0b0 | I |
| 0x700112147c | checks object +0xfd0 then reads byte +0x1d | I |
| 0x70011214d4 | queries key 0x78 via f_70018688e4, compares 3 | I |
| 0x7001121524 | queries key 0x79 via f_70018688e4 and tests result | I |
| 0x7001121570 | queries key 0x7a via f_70018688e4, compares 3 | I |
| 0x70011215c4 | calls f_70003bf5dc when +0x78 of +0x128 is set | I |
| 0x7001121604 | checks flag +0x125 on both +0x120 views | I |
| 0x70011216d0 | twice f_7000d1cd98 then f_70001db950 lookup | I |
| 0x70011217e4 | reads +0x125 flag, falls back to f_7000d1cd78 view | I |
| 0x7001121850 | checks +0x125 flags then formats via f_700066c9d0 | I |
| 0x7001121904 | checks +0x125 flag then f_700181c83c lookup | I |
| 0x70011219d0 | loads pointer +0x1b0b0 and calls f_700066c9d0 | I |
| 0x7001121a44 | tests flag 0xc9 via f_7000e60090 | I |
| 0x7001121a80 | tests flag 0xca via f_7000e60090 | I |
| 0x7001121abc | tests flag 0xcb via f_7000e60090 | I |
| 0x7001121af8 | tests flag 0xcc via f_7000e60090 | I |
| 0x7001121b34 | tests flag 0xcd via f_7000e60090 | I |
| 0x7001121b70 | formats names via f_70007703f0 after +0x120 then +0x998 | I |
| 0x7001121ebc | formats names via f_70007703f0 after +0x120 then +0x998 | I |
| 0x7001122208 | formats names via f_70007703f0 after +0x120 then +0x998 | I |
| 0x7001122554 | formats names via f_70007703f0 after +0x120 then +0x998 | I |
| 0x70011228a0 | formats names via f_70007703f0 after +0x120 then +0x998 | I |
| 0x7001122bec | formats names via f_70007703f0 after +0x120 then +0x998 | I |
| 0x7001122f38 | formats names via f_70007703f0 after +0x120 then +0x998 | I |
| 0x7001123284 | formats names via f_70007703f0 after +0x120 then +0x998 | I |
| 0x70011235d0 | formats names via f_70007703f0 after +0x120 then +0x998 | I |
| 0x700112391c | formats names via f_70007703f0 after +0x120 then +0x998 | I |
| 0x7001123c68 | formats names via f_70007703f0 after +0x120 then +0x998 | I |
| 0x7001123fb4 | formats names via f_70007703f0 after +0x120 then +0x998 | I |
| 0x7001124300 | formats names via f_70007703f0, 248 lines, +0x120 then +0x998 | I |
| 0x7001124650 | writes 0x1e then f_7001862594 UI query with +0xda0 | I |
| 0x7001124730 | writes 0xf then f_7001862594 lookup with f_700185be70 | I |
| 0x7001124830 | formats names via f_70007703f0 after +0x120 then +0x998 | I |
| 0x7001124b7c | formats names via f_70007703f0 after +0x120 then +0x998 | I |
| 0x7001124ec8 | formats names via f_70007703f0 using f_7000d1cd78 view | I |
| 0x7001125214 | formats names via f_70007703f0 using f_7000d1cd78 view | I |
| 0x7001125560 | formats names via f_70007703f0 using f_7000d1cd78, 248 lines | I |
| 0x70011258b0 | writes 0xf then f_7001862710 lookup with f_700185be70 | I |
| 0x70011259b0 | formats names via f_70007703f0 using f_7000d1cd78 view | I |
| 0x7001125cfc | returns 32-bit field at +0x26204 | I |
| 0x7001125d1c | reads +0x26204 count, returns +0x8 field when at least 1 | I |
| 0x7001125d50 | returns 32-bit field at +0x26200 | I |
| 0x7001125d70 | reads +0x26200 count, returns +0x8 field when at least 1 | I |
| 0x7001125da4 | tests bit 28 of 64-bit global +0x2658c | I |
| 0x7001125dc8 | tests bit 29 of 64-bit global +0x26584 | I |
| 0x7001125dec | tests flag 0xce via f_7000e60090 | I |
| 0x7001125e28 | mode 4 check then f_700181cac4 query | I |
| 0x7001125ec4 | returns +0x26340 value, or ~0 when it is at least 4 | I |
| 0x7001125ef4 | checks +0x1ae9c in 6 to 9 and bit of +0x26584 | I |
| 0x7001125f30 | mode 4 check then +0x1b0a8 pointer read | I |
| 0x7001125f9c | reads +0x1ae68 then maps via f_700184aca0 | I |
| 0x700112604c | checks object at +0x698, f_7000a6d050 then f_7000a6cda0 | I |
| 0x7001126094 | checks +0x420 object field +0xa0, calls f_7000f08f2c | I |
| 0x70011260e4 | selects table pointer 0x980 or 0xa0c by state at +0x58 | I |
| 0x7001126168 | returns f_7000e8fdb0 result for object at +0xdb8, else 0 | I |
| 0x70011261a4 | reads dword through pointer at +0xab0 into out | I |
| 0x70011261bc | walks list at +0x6b8 from index 1 via f_70000c4290 | I |
| 0x70011262a8 | duplicate list walk from +0x6b8 using x21 register variant | I |
| 0x7001126394 | reads bit 0 of flag 0xd1 via f_7000e60090 | I |
| 0x70011263d0 | reads bit 0 of flag 0xd0 via f_7000e60090 | I |
| 0x700112640c | reads bit 0 of flag 0xcf via f_7000e60090 | I |
| 0x7001126448 | reads bit 0 of flag 0xd4 via f_7000e60090 | I |
| 0x7001126484 | reads bit 0 of flag 0xd3 via f_7000e60090 | I |
| 0x70011264c0 | reads bit 0 of flag 0xd2 via f_7000e60090 | I |
| 0x7001126508 | gated lookup: LD8[+0x125] flags then f_700181c8f8 path | I |
| 0x7001126600 | returns bit 38 of flags word at global+0x2658c | I |
| 0x7001126624 | resolves +0xda0 record via f_700181cac4 then f_700181cbdc | I |
| 0x70011266bc | long resolve through +0xda0 ending in f_7001878d84 | I |
| 0x7001126a64 | if f_7001824b74(0x13)==4 picks entry via f_70018450e8 | I |
| 0x7001126ad0 | same mode gate, resolves entry via f_700181cbdc | I |
| 0x7001126b5c | tests f_7000660b10 on id at +0x6a0, out 1 | I |
| 0x7001126b98 | tests f_7000660b10 on id at +0x788, out 1 | I |
| 0x7001126bd4 | when id at +0x6a0 fails predicate, reads fallback +0x9e4 | I |
| 0x7001126c24 | returns field +0x30 of object from f_7000206094 | I |
| 0x7001126c70 | resolves +0xda0 entry via f_700181cbdc else f_700183f6e4 | I |
| 0x7001126d4c | guards on f_70000a7360 then reads +0xe58 of f_70008e0510 | I |
| 0x7001126db8 | same guard, reads dword +0xe58 of f_70008e0510 result | I |
| 0x7001126e24 | guarded read of +0xe58 after f_70000a7360 and f_70008e0510 | I |
| 0x7001126e74 | guarded read of +0xe58 after f_70000a7360 and f_70008e0510 | I |
| 0x7001126ec4 | resolves +0xda0 record then converts via f_7001843da0/f_700183bb94 | I |
| 0x7001126f20 | gated lookup on LD8[+0x125], f_700181c8f8 path variant | I |
| 0x700112701c | tests predicate f_7000660b10(0), stores 1 or 0 | I |
| 0x7001127050 | tests predicate f_7000660b10(1), stores 1 or 0 | I |
| 0x7001127084 | queries object at +0x128 via f_7000d1f998 and f_7000d1f9b0 | I |
| 0x70011270ec | queries object at +0x128 via f_7000d1b870 then f_7000d1f840 | I |
| 0x7001127148 | returns bit 9 of dword at global+0x26018 | I |
| 0x7001127170 | reads counter at +0x9e0 and scans with f_70001e23d8 | I |
| 0x7001127238 | calls f_7000e63120 with +0xab8 pointer, count from +0x20 | I |
| 0x70011272a0 | maps f_700076ce78()==6 to offset x20-0x28 | I |
| 0x70011272f4 | switches on (arg-1) 1..4 via byte table +0x8ee | I |
| 0x7001127430 | clamps arg to 1..4 then calls f_7000e533e0 on +0xab0 | I |
| 0x7001127478 | switch (arg-1) 0..3 through byte table +0x8f2 | I |
| 0x7001127548 | large switch on (arg-1) 0..3 dispatching per-case getters | I |
| 0x7001127a88 | compares count +0x20 with 0x10 and index +0x8 | I |
| 0x7001127ac8 | tests float at global+0x25e00 against zero, selects value | I |
| 0x7001127b40 | returns f_7001824b74(4) as an integer | I |
| 0x7001127b68 | looks up +0xda0 entry, calls f_7001862594 at +0x3b8 arg 0x1f | I |
| 0x7001127bb0 | looks up +0xda0 entry, calls f_7001862594 at +0x3b8 arg 0x31 | I |
| 0x7001127bf8 | gets +0xda0 record with flag 1, then f_7000771b10 | I |
| 0x7001127c4c | gets +0xda0 record with flag 0, then f_7000771b10 | I |
| 0x7001127ca0 | gets +0xda0 record with flag 1, then f_7000771b10 | I |
| 0x7001127cf4 | gets +0xda0 record with flag 0, then f_7000771b10 | I |
| 0x7001127d48 | gets +0xda0 record with flag 1, then f_7000771b10 | I |
| 0x7001127d9c | gets +0xda0 record with flag 0, then f_7000771b10 | I |
| 0x7001127df0 | gets +0xda0 record with flag 1, then f_7000771b10 | I |
| 0x7001127e44 | gets +0xda0 record with flag 0, then f_7000771b10 | I |
| 0x7001127e98 | gets +0xda0 record with flag 1, then f_7000771b10 | I |
| 0x7001127eec | gets +0xda0 record with flag 0, then f_7000771b10 | I |
| 0x7001127f40 | gets +0xda0 record with flag 1, then f_7000771b10 | I |
| 0x7001127f94 | gets +0xda0 record with flag 0, then f_7000771b10 | I |
| 0x7001127fe8 | reads dword at +0x1ae80 minus 1, then f_700017dc0c | I |
| 0x7001128078 | returns bit 39 of flags word at global+0x2658c | I |
| 0x700112809c | returns bit 40 of flags word at global+0x2658c | I |
| 0x70011280c0 | returns bit 41 of flags word at global+0x2658c | I |
| 0x70011280e4 | returns dword field at global+0x1b00c | I |
| 0x7001128104 | returns dword field at global+0x1b01c | I |
| 0x7001128124 | returns dword field at global+0x1b020 | I |
| 0x7001128144 | gets sub-object via f_70016703f0, indexes with f_700165c708 | I |
| 0x70011281e4 | returns dword field at global+0x25e08 | I |
| 0x7001128204 | returns dword field at global+0x1b038 | I |
| 0x7001128224 | returns dword field at global+0x1b024 | I |
| 0x7001128244 | returns dword field at global+0x1b02c | I |
| 0x7001128264 | resolves +0xda0 entry, reads pointer +0x420, calls f_7000e631c0 | I |
| 0x70011282cc | combines f_70000aa3f0 with f_70000aa540 bit, picks 1 or base | I |
| 0x7001128320 | returns dword field at global+0x25e18 | I |
| 0x7001128340 | looks up +0xda0 by id at +0x788, then f_700185dcb0 | I |
| 0x70011283ac | looks up +0xda0 by id at +0x6a0, then f_700185dcb0 | I |
| 0x7001128418 | resolves +0xda0 record then converts via f_7001843da0/f_700183bb94 | I |
| 0x7001128470 | resolves +0xda0 record then converts via f_7001843da0/f_700183bb94 | I |
| 0x70011284c8 | resolves +0xda0 record then converts via f_7001843da0/f_700183bb94 | I |
| 0x7001128520 | resolves +0xda0 record then converts via f_7001843da0/f_700183bb94 | I |
| 0x7001128578 | resolves +0xda0 record then converts via f_7001843da0/f_700183bb94 | I |
| 0x70011285d0 | resolves +0xda0 record then converts via f_7001843da0/f_700183bb94 | I |
| 0x7001128628 | uses dword at +0x1ae80 then f_7000d1e7b8/f_7001085ac4 | I |
| 0x70011286f0 | returns dword field at global+0x262e8 | I |
| 0x7001128710 | virtual call via vtable+0xc8 on +0x798 object, then f_700109a978 | I |
| 0x7001128770 | if f_7001824b74(0x13)==4, calls f_7000428834 | I |
| 0x70011287b4 | returns low bit of byte at global+0x26593 | I |
| 0x70011287d8 | returns bit 57 of flags word at global+0x2658c | I |
| 0x70011287fc | returns bit 58 of flags word at global+0x2658c | I |
| 0x7001128820 | returns dword field at global+0x1b034 | I |
| 0x7001128840 | if dword at 0x2632c nonzero, returns dword at 0x26328 | I |
| 0x7001128870 | reads id at global+0x26310, scans matches via f_7000205b74 | I |
| 0x70011289e8 | same id scan adding f_7000d1cd98 and f_700028f77c | I |
| 0x7001128b38 | reads counter at +0x26300 plus one, guards f_7000d1cd78 | I |
| 0x7001128bb4 | reads dword at 0x26300 of +0x460 object, f_700184aca0 | I |
| 0x7001128c84 | returns low bit of f_70000b49e0 result | I |
| 0x7001128cac | tests f_70006d69a0 on argument dword, stores bit | I |
| 0x7001128cd8 | reads byte +0x47 of +0xda0 entry, then flag test | I |
| 0x7001128d34 | reads byte +0x48 of +0xda0 entry, then flag test | I |
| 0x7001128d90 | returns 1 when f_7001824b74(4) is at most half of +0x20 | I |
| 0x7001128dd0 | copies a vector element with operator new/memcpy, tails onward | C |
| 0x7001128eec | copies next vector element with operator new/memcpy, tails onward | C |
| 0x7001129008 | copies next vector element with operator new/memcpy, tails onward | C |
| 0x7001129124 | copies next vector element with operator new/memcpy, tails onward | C |
| 0x7001129240 | copies next vector element with operator new/memcpy, tails onward | C |
| 0x700112935c | copies next vector element with operator new/memcpy, tails onward | C |
| 0x7001129494 | copies next vector element with operator new/memcpy, tails onward | C |
| 0x70011295cc | copies next vector element with operator new/memcpy, tails onward | C |
| 0x7001129704 | copies next vector element with operator new/memcpy, tails onward | C |
| 0x700112983c | last unrolled copy in chain, frees and tails to f_7001129e4c | C |
| 0x7001129e4c | mode-gated (==4) flag field read, then f_70006b8860 | I |
| 0x7001129eb0 | mode-gated (==4) flag field read, then f_70006b8860 | I |
| 0x7001129f14 | looks up +0xda0 by id at +0x2615c, then f_70018450e8 | I |
| 0x7001129f84 | resolves +0xda0 record via f_700181cbdc then f_70018450e8 | I |
| 0x7001129fd8 | mode-gated (==1) lookup via f_700181cac4 and f_700183aab0 | I |
| 0x700112a110 | looks up +0x6a0 id, low byte of f_70007681e8(+0xc) | I |
| 0x700112a154 | looks up +0x788 id, low byte of f_70007681e8(+0xc) | I |
| 0x700112a198 | looks up +0x6a0 id, returns f_7000770c2c(+0xc) | I |
| 0x700112a1d8 | looks up +0x788 id, returns f_7000770c2c(+0xc) | I |
| 0x700112a220 | resolves +0xda0 record, builds result via f_700184b6e0/f_700184bf70 | I |
| 0x700112a400 | gets handle via f_7001678648, checks index +0x8, reads +0x460 | I |
| 0x700112a46c | indexes dword table at 0x267e0 by value at 0x263bc | I |
| 0x700112a4a8 | returns f_70000a9f50(id at +0x788, 0) | I |
| 0x700112a4dc | returns f_70000a9f50(id at +0x6a0, 0) | I |
| 0x700112a510 | resolves +0xda0 and counter at 0x25ea0, iterates f_70001e23d8 | I |
| 0x700112a664 | if sign bit of dword at 0x25ebc clear, calls f_7000edda00 | I |
| 0x700112a6c0 | resolves +0xda0 record and iterates with f_70001e23d8 | I |
| 0x700112a7f4 | maps value at 0x25ed4 in 1..38 through table 0x268f4 | I |
| 0x700112a848 | maps value at 0x25ed8 in 1..38 through table 0x268f8 | I |
| 0x700112a89c | maps value at 0x25edc in 1..38 through table 0x268fc | I |
| 0x700112a8f0 | maps value at 0x25ee0 in 1..38 through table 0x26900 | I |
| 0x700112a944 | maps value at 0x25ee4 in 1..38 through table 0x26904 | I |
| 0x700112a998 | maps value at 0x25ee8 in 1..38 through table 0x26908 | I |
| 0x700112a9ec | maps value at 0x25ed4 in 1..10 to code, default 3 | I |
| 0x700112aa4c | maps value at 0x25ed8 in 1..10 to code, default 3 | I |
| 0x700112aaac | maps value at 0x25edc in 1..10 to code, default 3 | I |
| 0x700112ab0c | maps value at 0x25ee0 in 1..10 to code, default 3 | I |
| 0x700112ab6c | maps value at 0x25ee4 in 1..10 to code, default 3 | I |
| 0x700112abcc | maps value at 0x25ee8 in 1..10 to code, default 3 | I |
| 0x700112ac2c | returns bit 60 of flags word at global+0x2658c | I |
| 0x700112ac50 | returns dword field at global+0x263c0 | I |
| 0x700112ac70 | returns dword field at global+0x263c4 | I |
| 0x700112ac90 | returns dword field at global+0x263c8 | I |
| 0x700112acb0 | resolves +0xda0 entry, compares predicates f_700185bc80/f_700185bf60 | I |
| 0x700112adb0 | returns bit 42 of flags word at global+0x2658c | I |
| 0x700112add4 | returns bit 45 of flags word at global+0x2658c | I |
| 0x700112adf8 | returns low bit of word at global+0x26592 | I |
| 0x700112ae1c | returns bit 43 of flags word at global+0x2658c | I |
| 0x700112ae40 | returns bit 46 of flags word at global+0x2658c | I |
| 0x700112ae64 | returns bit 49 of flags word at global+0x2658c | I |
| 0x700112ae88 | returns bit 44 of flags word at global+0x2658c | I |
| 0x700112aeac | returns bit 47 of flags word at global+0x2658c | I |
| 0x700112aed0 | returns bit 50 of flags word at global+0x2658c | I |
| 0x700112aef4 | returns dword field at global+0x1b03c | I |
| 0x700112af14 | returns dword field at global+0x1b040 | I |
| 0x700112af34 | returns dword field at global+0x1b044 | I |
| 0x700112af60 | returns dword field at global+0x25e0c | I |
| 0x700112af80 | returns dword field at global+0x25e10 | I |
| 0x700112afa0 | returns dword field at global+0x25e14 | I |
| 0x700112afc0 | returns dword field at global+0x1b010 | I |
| 0x700112afe0 | returns dword field at global+0x1b014 | I |
| 0x700112b000 | returns dword field at global+0x1b018 | I |
| 0x700112b020 | mode dword 0x2632c==11 then returns value if at most 2 | I |
| 0x700112b05c | mode dword 0x2632c==12 then returns value if at most 2 | I |
| 0x700112b098 | mode dword 0x2632c==13 then returns 0 | I |
| 0x700112b0d4 | mode dword 0x2632c==14 then returns 0 | I |
| 0x700112b110 | mode dword 0x2632c==15 then returns 0 | I |
| 0x700112b14c | mode dword 0x2632c==16 then returns 0 | I |
| 0x700112b188 | resolves +0xda0 entry then reads +0xab8 via f_7000e63280 | I |
| 0x700112b1e0 | returns dword field at global+0x1b028 | I |
| 0x700112b200 | returns dword field at global+0x1b030 | I |
| 0x700112b220 | formats two strings, result via f_7000f19140 and f_7000f19538 | C |
| 0x700112b2c0 | returns bit 61 of flags word at global+0x2658c | I |
| 0x700112b2e4 | mode dword 0x2632c==20 then returns value 0..10 | I |
| 0x700112b320 | mode-gated (==1) lookup then f_70006b3c50 and f_7000edd1b0 | I |
| 0x700112b424 | returns whether byte +0x45d of f_7000ffa310 object set | I |
| 0x700112b48c | checks byte +0x58 of +0x798 object, then f_700181a81c/f_700065c088 | I |
| 0x700112b51c | clamps arg at 0x13, resolves +0xda0 via f_700183bb44 | I |
| 0x700112b670 | resolves +0xda0 record and iterates with f_70001e23d8 | I |
| 0x700112b760 | mode-gated (==4) builder using f_700185bf90 and f_700183e8e0 | I |
| 0x700112b960 | mode-gated (==4) builder using f_700185bf80 and f_700183e8e0 | I |
| 0x700112bb60 | compares float through +0xab0 pointer with constant 0.796875 | I |
| 0x700112bbec | returns dword field at global+0x262a8 | I |
| 0x700112bc0c | looks up +0x6a0 id, scans table in global+0x620 for value 1 | I |
| 0x700112bdb8 | looks up +0x6a0 id, scans table in global+0x620 for value 1 | I |
| 0x700112bf64 | resolves +0x6a0 id and searches the id table for a match | I |
| 0x700112c070 | resolves +0x6a0 id and searches the id table for a match | I |
| 0x700112c17c | resolves +0x6a0 id and searches the id table for a match | I |
| 0x700112c288 | resolves +0x6a0 id and searches the id table for a match | I |
| 0x700112c394 | switch (arg-1) 0..4 via byte table +0x940, counter +0x9e0 | I |
| 0x700112c544 | switch (arg-1) 0..4 via byte table +0x945, counter +0x9e0 | I |
| 0x700112c6e4 | returns dword field at global+0x262ac | I |
| 0x700112c704 | resolves +0xda0 entry then calls f_7000ed6870 on f_7000ed2780 | I |
| 0x700112c7a8 | resolves +0xda0 entry then calls f_7000ed6870 on f_7000ed2780 | I |
| 0x700112c858 | compares counts +0x300/+0x310 of f_70016703f0 object, then f_7001657330 | I |
| 0x700112c98c | iterates +0x6b8 entries (count +0x18) via f_70000c4290 | I |
| 0x700112ca9c | calls f_7000e50248 on +0x88 object, returns out+0x1c | I |
| 0x700112caf0 | calls f_7000e50248 on +0x88 object, returns out+0x18 | I |
| 0x700112cb40 | calls f_7000e50248 on +0x88 object, returns out-0x4 | I |
| 0x700112cb90 | compares dword at +0x478 with 3, returns 1 or 0 | I |
| 0x700112cbac | compares count +0x20 with dword at 0x2640c, returns 1 or 0 | I |
| 0x700112cbe4 | indexes dword table at 0x26970 by value at 0x25eb4 | I |
| 0x700112cc20 | reads floats at 0x25d68 and 0x25d6c, stores greater-than flag | I |
| 0x700112cc70 | reads floats at 0x25d4c and stores less-or-equal flag | I |
| 0x700112ccbc | calls f_7001a42fa8 and stores its low bit | I |
| 0x700112cce4 | compares field +0x1c4 against 0x2750 via f_70008dc780 | I |
| 0x700112cd30 | queries f_70008dc780 and tests field +0x1c0 against 0x27e0 | I |
| 0x700112ced8 | returns comparison of field +0x1c4 with 0x2750 | I |
| 0x700112cf24 | computes 4 minus field +0x48 when not above four | I |
| 0x700112cf54 | calls f_7001a42fb0 and stores its low bit | I |
| 0x700112cf7c | reads global 32-bit field at +0x261d8 | I |
| 0x700112cf9c | bails when +0x460 sub-object at +0x1b0b0 is null | I |
| 0x700112d05c | reads byte +0x45e of f_7000ffa310 result, else zero | I |
| 0x700112d0a0 | branches on f_7001824b74(0x13) result, gathers fields | I |
| 0x700112d288 | compares global counter at 0x2630c plus one | I |
| 0x700112d2f0 | walks [x9+0x6b8] list, reads count +0x18, calls f_70000c4290 | I |
| 0x700112d428 | reads fields at global+0x2557c, calls f_7000d20e28 | I |
| 0x700112d540 | large helper over +0x788 object, calls f_7001849974 | I |
| 0x700112d73c | tests field +0x1c4 against 0x2743 | I |
| 0x700112d788 | returns comparison of field +0x1c4 with 0x2743 | I |
| 0x700112d7d4 | tests field +0x1c0 against 0x27f2 | I |
| 0x700112d84c | subtracts floats at global+0x25e00 and +0x25de8 | I |
| 0x700112d874 | reads +0x1b0b0 sub-object, calls f_700184b3a0 | I |
| 0x700112d96c | compares pair at [x+0x6b8]+0x8, calls f_7000ed2780 | I |
| 0x700112d9d0 | reads +0xd0 field and +0xab0 pointer, calls f_700183eafc | I |
| 0x700112da54 | reads +0xd0 field and +0xab0 pointer, forwards f_70004ab140 | I |
| 0x700112dae8 | tests field +0xc of f_7000ab7244 result against 3 | I |
| 0x700112db48 | returns field +0x68 of object at +0x818 | I |
| 0x700112db60 | returns whether truncated field +0x50 is zero | I |
| 0x700112db84 | calls f_7000d80adc on sub-object +0x60, stores bool | I |
| 0x700112dbbc | returns int at +0x88 selected by sign of +0x788 field | I |
| 0x700112dbec | returns int at +0x80 selected by sign of +0x788 field | I |
| 0x700112dc1c | returns field +0x90 of object at +0x818 | I |
| 0x700112dc34 | returns byte +0x171 of object at +0x818 | I |
| 0x700112dc50 | compares argument int with 0x13 then scans via f_70001db950 | I |
| 0x700112dd40 | compares argument int with 0x13 then scans via f_70001db950 | I |
| 0x700112de30 | compares argument int with 0x13 then scans via f_70001e23d8 | I |
| 0x700112df10 | tests global record +0x10 for id 0xdb | I |
| 0x700112df4c | looks up +0xda0 table by id from +0x6a0 | I |
| 0x700112dffc | looks up +0xda0 entry by +0x6a0 id, calls f_700184abb4 | I |
| 0x700112e0bc | returns bit 0 of global 16-bit field +0x265b0 | I |
| 0x700112e0e0 | branches on +0x2641c below 2, returns 16-bit +0x265b0 | I |
| 0x700112e154 | queries list +0x128 via f_7000d1b870, then f_7000d1f840 | I |
| 0x700112e1a8 | checks pointer +0xfd0 and calls f_7000a6d050 | I |
| 0x700112e200 | reads +0x460 sub-object at +0x1b0b0, calls f_70006aba54 | I |
| 0x700112e24c | looks up +0xda0 map via f_700181cac4, then f_70006aba54 | I |
| 0x700112e298 | looks up +0xda0 map via f_700181cbdc, then f_70006aba54 | I |
| 0x700112e2e4 | tests masked bits of global 64-bit field +0x2658c | I |
| 0x700112e330 | large helper over many fields calling f_700183f6e4 | I |
| 0x700112e608 | large helper over many fields calling f_700183e8e0 | I |
| 0x700112e8e4 | compares field +0x30 minus one with 14, selects value | I |
| 0x700112e910 | large helper reading +0x1b0b0, calls f_700183f6e4 | I |
| 0x700112eb04 | iterates +0x1b0b0 with argument array, calls f_700183eafc | I |
| 0x700112ec24 | checks pointer +0x698 and calls f_7000a6d050 | I |
| 0x700112ec74 | multi-step query with f_7000edd844 and f_700185be70 | I |
| 0x700112ee1c | calls f_7000ed2780 then f_7000edd844, stores result | I |
| 0x700112ee44 | calls f_700185be70, stores result if at most one | I |
| 0x700112ee80 | branches on f_7001824b74(0x13) equals 4, calls f_700185bf90 | I |
| 0x700112f080 | branches on f_7001824b74(0x13) equals 4, calls f_700185bf80 | I |
| 0x700112f280 | gets sub-object +0x1b0b0 then calls f_70018450e8 | I |
| 0x700112f2d4 | checks +0x1b0b0 sub-object state against 3, calls f_70018450e8 | I |
| 0x700112f354 | converts +0x1b0b0 sub-object via f_70018263f8, calls f_700183f6e4 | I |
| 0x700112f4a0 | converts +0x1b0b0 sub-object, calls f_700183eafc | I |
| 0x700112f5e4 | converts +0x1b0b0 sub-object, calls f_700183f6e4 and f_7001824f80 | I |
| 0x700112f728 | calls f_7001a42fc0 and stores its low bit | I |
| 0x700112f750 | calls f_70000a8ef0, then reads global +0x262f8 | I |
| 0x700112f7a0 | branches on f_7001824b74(0x13) equals 4, calls f_70000a8e40 | I |
| 0x700112f7ec | branches on f_7001824b74(0x13) equals 4, calls f_7000dcfcd4 | I |
| 0x700112f840 | checks byte +0x58 of +0xab0 object, calls f_700185bf90 | I |
| 0x700112fa40 | checks byte +0x58 of +0xab0 object, calls f_700185bf80 | I |
| 0x700112fc40 | checks byte +0x58 of +0x798 object, calls f_700185bf90 | I |
| 0x700112fe30 | checks byte +0x58 of +0x798 object, calls f_700185bf80 | I |
| 0x7001130020 | gets +0x1b0b0, calls f_70000a9f50 after f_700181c83c | I |
| 0x70011300a0 | huge routine looping over entries calling f_700185c230 | I |
| 0x7001130c44 | reads global 32-bit field at +0x26190 | I |
| 0x7001130c64 | null-checks +0x460 and +0x1b0b0 then calls f_70018450e8 | I |
| 0x7001130cbc | reads 16-bit +0x32 of +0xda8 object, calls f_7001812c90(2) | I |
| 0x7001130d04 | reads 16-bit +0x32 of +0xda8 object, calls f_7001812c90(4) | I |
| 0x7001130d4c | looks up table at +0x998 by id +0x120 | I |
| 0x7001130e44 | looks up id +0x120, calls f_700184aca0 then f_70006aba54 | I |
| 0x7001130eec | compares global counter at 0x2630c plus one | I |
| 0x7001130f50 | converts +0x1b0b0 sub-object value, calls f_700183f6e4 | I |
| 0x7001131028 | tests bit 2 of global +0x26584 then range-checks +0x1a000 | I |
| 0x700113106c | checks byte +0x58 of +0x798 object, calls f_700183eafc | I |
| 0x70011310ec | compares f_700183eafc result with zero | I |
| 0x7001131160 | compares global +0x262a4 with static +0x26abc field +0x20 | I |
| 0x7001131198 | large helper over +0x1b0b0, calls f_70004ab140 | I |
| 0x70011316a0 | large helper reading +0x1b0b0, calls f_700183f6e4 | I |
| 0x7001131a64 | compares global field +0x25eb8 with 18, returns index | I |
| 0x7001131ac4 | gets +0x1b0b0 and calls f_70018450e8 | I |
| 0x7001131b1c | tests global record +0x10 for id 0xdc | I |
| 0x7001131b58 | large helper calling f_70006e4a40 and five sibling routines | I |
| 0x7001131da8 | iterates +0x1b0b0 sub-object calling f_70006e8350 family | I |
| 0x7001131e58 | large helper over +0x460/+0x1b0b0, calls f_700183e8e0 | I |
| 0x700113220c | iterates +0x1b0b0 with argument array, calls f_700183eafc | I |
| 0x7001132320 | very large routine branching on f_7001824b74(0x13), calls f_700185c230 | I |
| 0x7001132b38 | checks +0x1b0b0 then calls f_70006ed0a0 | I |
| 0x7001132bf4 | returns bit 54 of global 64-bit field +0x2658c | I |
| 0x7001132c18 | returns bit 55 of global 64-bit field +0x2658c | I |
| 0x7001132c3c | reads +0x1b0b0 pointer, calls f_7000e97dbc, checks +0xdb8 | I |
| 0x7001132d88 | checks +0x1b0b0 pointer then calls f_7000e8fdd0 | I |
| 0x7001132e50 | calls f_700065c1f0 on +0x1b0b0, then f_700183aa1c | I |
| 0x7001132efc | reads +0x1b0b0, calls f_700185be70 and f_7001812610 | I |
| 0x7001132ff0 | branches on f_7001824b74(0x13), converts via f_70018263f8 | I |
| 0x7001133140 | reads +0x1b0b0 and field +0x120, calls f_700183aa1c | I |
| 0x7001133240 | builds list with f_7000edd6c0 and frees it | C |
| 0x7001133370 | reads +0x1b0b0 entry index, calls f_7000759cd4 | I |
| 0x70011334d0 | checks +0x1b0b0 then calls f_7000edd6c0 | I |
| 0x7001133550 | very large helper building array via f_7000ed83f0 and f_7000205b74 | I |
| 0x7001133b38 | virtual call through vtable slot +0xb0 on +0x798 object | I |
| 0x7001133ba8 | looks up +0x1b0b0 then calls f_7000767580 | I |
| 0x7001133c0c | looks up +0x1b0b0 then calls f_7000767580 | I |
| 0x7001133c74 | reads +0x1b0b0, calls f_70006ed0a0 and f_700075a4a0 | I |
| 0x7001133dac | looks up +0x1b0b0 then calls f_7000768334 | I |
| 0x7001133e20 | computes via f_700185be70 then calls f_7000767844 | I |
| 0x7001133f38 | looks up +0x1b0b0 then calls f_70007679b4 | I |
| 0x7001133f98 | reads +0x1b0b0, calls f_70007697c4 and f_70007697a0 | I |
| 0x7001134050 | looks up +0xda0 table, calls f_7001860258 and f_7001860324 | I |
| 0x700113411c | converts +0x1b0b0 value via f_700183f6e4 and f_700183eafc | I |
| 0x7001134178 | converts +0x1b0b0 value via f_700183f6e4 and f_700183e8e0 | I |
| 0x70011341d4 | tests f_700185c230 result below 2 on +0x1b0b0 | I |
| 0x7001134258 | reads +0x1b0b0, calls f_7000e57048 | I |
| 0x7001134320 | large helper branching over f_70006e2f54 and f_70006e1d48 entries | I |
| 0x7001134910 | large helper iterating entries with f_70006e1d48 and f_70006e8900 | I |
| 0x7001134cd0 | reads +0x1b0b0, calls f_7000767844 | I |
| 0x7001134d40 | computes index via f_700185be70 then calls f_7000767844 | I |
| 0x7001134e50 | looks up id +0x120 and calls f_700183aa1c | I |
| 0x7001134f44 | virtual call through vtable slot +0xb0 on +0x798 object | I |
| 0x7001134fb4 | returns field +0x94 of object at +0x818 | I |
| 0x7001134fcc | calls f_70003fe200 and stores its low byte | I |
| 0x7001134ff4 | branches on f_7001824b74(0x13) equals 4, reads +0xb0a8 | I |
| 0x700113506c | reads +0x1b0b0, calls f_70006e2e00 and f_7000764a20 | I |
| 0x700113513c | returns int element at +0x26358 indexed by +0x788 value | I |
| 0x700113516c | returns int element at +0x26350 indexed by +0x788 value | I |
| 0x700113519c | looks up +0xda0 map, converts via f_700183f6e4 | I |
| 0x70011351f4 | reads int from +0x26358 array using +0x788 index | I |
| 0x7001135224 | iterates +0xda0 lookups comparing 16-bit +0x98 ids | I |
| 0x7001135454 | looks up 0xffff in +0xda8 table, returns 16-bit +0x32 | I |
| 0x70011354c0 | looks up id from +0x6a0 in +0xda0 map, calls f_700185bc90 | I |
| 0x7001135624 | looks up +0xda0 map via f_700181cbdc, converts value | I |
| 0x7001135680 | reads 16-bit +0x32 of +0xda8 object, calls f_7000651f40 | I |
| 0x70011356e0 | looks up id +0x6a0 in +0xda0 map, calls f_700185bc90 | I |
| 0x70011357f8 | looks up id, reads +0xc id, calls f_7001862594 | I |
| 0x7001135870 | looks up id +0x788 in +0xda0 map, calls f_700185bc90 | I |
| 0x7001135988 | looks up id, reads +0xc id, calls f_7001862710 | I |
| 0x7001135a00 | builds list from +0x6a0 id, calls f_70007637a0 | I |
| 0x7001135c00 | builds list from +0x788 id, calls f_70007639d0 | I |
| 0x7001135df8 | branches on f_7001824b74(0x13) equals 4, calls f_7000413e14 | I |
| 0x7001135e40 | large helper converting many fields calling f_700183f6e4 | I |
| 0x7001136134 | branches on f_7001824b74(0x13) equals 4, reads +0xb0a8 | I |
| 0x70011361b4 | looks up +0xda0 map, then calls f_70018450e8 | I |
| 0x7001136208 | reads global 32-bit field at +0x26330 | I |
| 0x7001136228 | tests float at global+0x25dcc above zero, stores 1 | I |
| 0x7001136270 | branches on f_7001824b74(0x13) equals 4, calls f_70003fe980 | I |
| 0x70011362c8 | branches on f_7001824b74(0x13) equals 4, calls f_7000400020 | I |
| 0x700113633c | branches on f_7001824b74(0x13) equals 4, calls f_7000400020 | I |
| 0x70011363d0 | branches on f_7001824b74(0x13) equals 4, calls f_70003ff400(5) | I |
| 0x7001136414 | reads id +0xc from +0x788 lookup, calls f_7000766a10 | I |
| 0x700113646c | branches on f_7001824b74(0x13) equals 4, walks +0xb0a8 sub-object | I |
| 0x7001136540 | returns bit 2 of global 16-bit field +0x265b0 | I |
| 0x7001136564 | looks up +0x6a0 id in +0xda0 map via f_700181c784 | I |
| 0x70011365c4 | compares f_7000e81880 result to 2 on +0x468 object | I |
| 0x7001136614 | reads [x+0xb30] after f_7000d2cda4, calls f_7000d6d83c | I |
| 0x70011366e0 | reads +0x1b0b0 and accumulates, calls f_700065c1f0 | I |
| 0x700113687c | tests global record +0x10 for id 0xdd | I |
| 0x70011368b8 | tests global record +0x10 for id 0xde | I |
| 0x7001136900 | large helper walking +0x6c0 list, calls f_7001864f28 | I |
| 0x7001136cd0 | branches on f_7001824b74(0x13), calls f_7001864fe4 and f_700079f8e4 | I |
| 0x7001136e68 | looks up +0xda0 entry, converts calling f_700183f6e4 | I |
| 0x7001136f90 | looks up +0xda0 entry, converts calling f_700183f6e4 | I |
| 0x70011370bc | reads +0xda0 entry via f_700181cbdc, calls f_7001824f80 | I |
| 0x70011371e0 | branches on f_7001824b74(0x13) equals 4, calls f_700040cda4 | I |
| 0x7001137220 | looks up +0xda0 entry, forwards to f_7000edd6c0 | I |
| 0x7001137270 | looks up +0xda0 entry via f_700181cac4, forwards f_7000edd6c0 | I |
| 0x70011372c0 | builds record array then sorts it with qsort | C |
| 0x7001137640 | builds record array then sorts it with qsort | C |
| 0x70011379c0 | fills float array with -1.0 then sorts with qsort | C |
| 0x7001137c80 | fills float array with -1.0 then sorts with qsort | C |
| 0x7001137f38 | combines bits 4 and 5 of global 16-bit field +0x265b0 | I |
| 0x7001137f78 | returns bit 3 of global 16-bit field +0x265b0 | I |
| 0x7001137f9c | branches on f_7001824b74(0x13), calls f_70006e3ee4 and f_70006e7b4c | I |
| 0x70011380a0 | scans +0x6a0 id list via f_70001db950 and f_700181cbdc | I |
| 0x70011381e8 | reads +0x1b0b0, calls f_700076e640 and f_700184aca0 | I |
| 0x70011383d0 | reads +0x1b0b0, calls f_700076e640 | I |
| 0x7001138500 | compares global +0x26438 with static +0x26c50 field +0x20 | I |
| 0x7001138538 | reads global 32-bit field at +0x263cc | I |
| 0x7001138558 | branches on f_7001824b74(0x13) equals 4, calls f_700043dfa0 | I |
| 0x70011385cc | looks up +0xda0 map via f_700181cac4, converts entry | I |
| 0x7001138700 | looks up +0xda0 map via f_700181cac4, converts entry | I |
| 0x7001138834 | looks up +0xda0 entry, compares 16-bit +0x98 id | I |
| 0x70011388c0 | looks up +0xda0 entry via f_700181cbdc, calls f_70004ab140 | I |
| 0x7001138954 | looks up +0xda0 entry, calls f_7001824f80 | I |
| 0x7001138a5c | looks up +0xda0 entry, compares 16-bit +0x98 id | I |
| 0x7001138ae8 | reads global +0x25eb8 and calls f_7001843da0, f_700183bb94 | I |
| 0x7001138b78 | reads list +0x790, calls f_7000d6b0b8 and f_70017651d0 | I |
| 0x7001138c14 | compares f_70007682ec result for +0x6a0 id with 2 | I |
| 0x7001138c5c | compares f_70007682ec result for +0x788 id with 2 | I |
| 0x7001138ca4 | queries +0x6a0 id via f_70007677fc and f_70007682ec | I |
| 0x7001138d1c | queries +0x788 id via f_70007677fc and f_70007682ec | I |
| 0x7001138d94 | queries +0x6a0 id via f_7000767820 and f_70007682ec | I |
| 0x7001138e0c | queries +0x788 id via f_7000767820 and f_70007682ec | I |
| 0x7001138e84 | reads +0x6a0 list and global +0x2615c, calls f_7000e57048 | I |
| 0x7001138f34 | reads table pointer at +0x6a0 and writes result id to *x0 | I |
| 0x7001138fe0 | tests field +0x478 against 0x1b, stores bool to *x0 | I |
| 0x7001138ffc | compares field +0x38 with f_7000d1e798 return, stores bool | I |
| 0x7001139038 | tests field +0x40 of object +0x818 equal to 2 | I |
| 0x7001139058 | range-checks f_70003ff01c result minus 0x87 against 0x12 | I |
| 0x7001139090 | maps f_70003ff01c code 0x87..0x99 through f_70018450e8 table | I |
| 0x700113913c | switch over f_70003ff01c code range 0x87..0x99, builds value | I |
| 0x7001139264 | calls f_70003fddc4(*x1) and stores low 16 bits | I |
| 0x7001139290 | null-checks singleton +0xda8, returns 16-bit field +0x32 | I |
| 0x70011392e4 | calls f_7001824b74(0xd) and stores result to *x19 | I |
| 0x7001139310 | reads +0x620 object, calls five helpers to build result | I |
| 0x7001139408 | tests low byte of f_7000424ee8 result equal to 0xff | I |
| 0x7001139440 | reads slot +0x1b0a8 of +0x620 object, returns pointer or zero | I |
| 0x70011394fc | returns byte +0x3c of object at +0x818 as dword | I |
| 0x7001139514 | iterates list from +0x788 calling f_700181cbdc per element | I |
| 0x70011395a8 | iterates list from +0x6a0 calling f_700181cac4 per element | I |
| 0x700113963c | dispatches slot +0x1b0b0 of +0x620 object via f_7000edd6c0 | I |
| 0x700113969c | returns low bit of f_7000ed678c result | I |
| 0x70011396c4 | returns low bit of f_7000ed67bc result | I |
| 0x70011396ec | calls f_700041b36c(*x1,*x2) and stores low bit | I |
| 0x7001139720 | reads table entry at +0x9e4, dispatches through six helpers | I |
| 0x7001139870 | second +0x9e4 table reader dispatching through six helpers | I |
| 0x70011399b8 | tests slot +0x1b0b0 of +0x460 object, calls f_70018450e8 | I |
| 0x7001139a10 | fetches +0x1b0b0 slot then forwards to f_7000edd2bc | I |
| 0x7001139a84 | fetches +0x1b0b0 slot then forwards to f_7000edd1b0 | I |
| 0x7001139afc | passes +0x1b0b0 slot as third argument to f_7000e56fd0 | I |
| 0x7001139b54 | reads +0x620 object, six-helper dispatch, 127-op body | I |
| 0x7001139d9c | tests +0x1b0b0 slot of +0x460 object, invokes f_70018450e8 | I |
| 0x7001139df4 | second +0x1b0b0 slot test on +0x460 object | I |
| 0x7001139e4c | indexes +0x1b0b0 slot by 16-bit +0x130 subindex | I |
| 0x7001139ea0 | large +0x620 dispatch calling f_700065c1f0 and f_700183aa1c | I |
| 0x700113a03c | returns +0x1b0b0 slot or falls back to f_70006b39f8 | I |
| 0x700113a088 | tests f_7001824b74(0x13) low byte equal to 4 | I |
| 0x700113a100 | switch on f_7001824b74(0x13) code calling four f_70004xxxx helpers | I |
| 0x700113a26c | if f_700041b36c bit0 set, calls f_700041fa3c and f_700041f084 | I |
| 0x700113a2f0 | sign-extends bit 7 of f_700042a700 result into *x19 | I |
| 0x700113a31c | switch on f_7001824b74(0x13) code using f_700042a7b4/f_700042a700 | I |
| 0x700113a560 | reads 16-bit +0x32 and forwards to f_7000651f40 | I |
| 0x700113a5b0 | queries f_700181cac4(+0xda0) then walks list at +0xab8 | I |
| 0x700113a6b0 | scans +0xab8 array of 3-word entries comparing float +0x6a0 | I |
| 0x700113a7b0 | scans +0x420 array and converts best float to int | I |
| 0x700113a8d4 | checks byte +0x128 of +0x6b8 object, calls f_7000408058 | I |
| 0x700113aa20 | scans +0xab8 array comparing a float, twin of 0x700113a6b0 | I |
| 0x700113ab20 | guarded by f_70000a7fb0, runs 181-op f_70008e0510 path | I |
| 0x700113adec | returns bit 0 of f_70008e1b3c when f_70008e0510 non-null | I |
| 0x700113ae28 | null-guarded f_70008e0510/f_70008e1b3c query, stores bool | I |
| 0x700113ae8c | null-guarded query storing result via f_70008d5e8c | I |
| 0x700113af00 | f_7001824b74(0x13)=4 path calling f_700044b304 and f_700044b1e0 | I |
| 0x700113b030 | guarded f_70000a7fb0 path calling f_700184ad00 after f_70008e0510 | I |
| 0x700113b228 | gets +0x1b0a8 slot, calls f_70006b8d0c with argument 3 | I |
| 0x700113b338 | gets +0x1b0a8 slot, calls f_70006b8860 with argument 0 | I |
| 0x700113b448 | f_7001824b74(0x13)=3 path into f_700076b9a4/f_700076b958 | I |
| 0x700113b508 | checks +0x125 flag on two singletons then dispatches f_700066c9d0 | I |
| 0x700113b63c | builds value via f_70006e948c, f_700065e9e4 after f_7001824b74(0x13) | I |
| 0x700113b8ac | builds value via f_70006e959c, f_700065eadc after f_7001824b74(0x13) | I |
| 0x700113ba5c | f_7001824b74(0x13)=4 then f_70006e948c with f_700183e8e0 | I |
| 0x700113bb58 | f_7001824b74(0x13)=4 then f_70006e959c with f_700183eafc | I |
| 0x700113bc54 | f_7001824b74(0x13)=4 then f_7000420c0c with two helpers | I |
| 0x700113bcdc | calls f_700183eafc on +0x1b0a8 slot of +0x460 object | I |
| 0x700113bd58 | reads +0x620 object, calls f_70006b8860 and f_70006b9048 | I |
| 0x700113be38 | f_7001824b74(0x13)=4 then reads +0x460 slot value | I |
| 0x700113bea0 | f_7001824b74(0x13)=4 then f_7000425160 on +0x1b0a8 slot | I |
| 0x700113bf70 | 43 KB vtable slot 8 body allocating with operator new[] and free | C |

</details>
<details>
<summary>0x7001140000 – 0x700117ffff · 116 functions</summary>

| Address | Role | Tag |
|---|---|---|
| 0x7001146c90 | decoder-buffer init (ABI 0x209) then decode through f_7001146d50 | I |
| 0x7001146fa0 | calls f_70011468b0 then packs four sub-struct pointers from x8 | I |
| 0x7001147020 | validates crop rectangle in x0..x5 and returns bool | I |
| 0x7001147060 | parses first header dwords, rejecting sizes >= 0x20 | I |
| 0x7001147640 | returns 0 below x1=5 else reads byte at x8 | I |
| 0x7001147740 | allocates 0x170 bytes then initialises via f_700115ab40 | I |
| 0x700114ab20 | memset-clears struct at x1+0x28 then runs decode steps | C |
| 0x700114b220 | allocates 0xbd0 bytes then parses fields at +0xc25 | I |
| 0x700114b930 | reads 1-bit and 6-bit fields into +0x50 and +0x54 | I |
| 0x700114bad0 | parses 2-bit header fields into struct at +0x10 | I |
| 0x700114bbc0 | probability table init from +0xb10/+0xb58 counts with memset | I |
| 0x700114de80 | row decode driver over worker at +0x38 calling f_7001147060 | I |
| 0x700114e390 | frees +0x50 pointer of object at +0x38 and clears it | C |
| 0x700114e3c0 | computes row base plus stride*row then calls f_7001161880 | I |
| 0x700114e430 | copies decoded rows with memcpy from struct at x1 | C |
| 0x700114e670 | row emit setup via f_7001191840 then 442-op copy loop | I |
| 0x700114ee30 | loops rows counted at +0x98 calling f_7001191430 | I |
| 0x700114f2e0 | row loop with stride 0x103a calling f_7001191430/f_7001191560 | I |
| 0x7001150a60 | parses 7-bit field and stores negated value at +0x18 | I |
| 0x7001153290 | parses crop/scale header, validates rectangle via f_7001147020 | I |
| 0x7001153530 | versioned decoder-buffer init accepting 0x200..0x2ff, zeroes fields | I |
| 0x70011535b0 | validates field +0x0 in 0xb..0xc, returns error code 2 | I |
| 0x7001153700 | loops x1 entries, one udiv32 by x12 each, byte writes | I |
| 0x7001153800 | loops x2 entries, one udiv32 by x11 each, byte loads | I |
| 0x7001153cc0 | fills x2 rows with 0x1111 pattern stepping x8 bytes | I |
| 0x7001153d60 | expands x3 bytes into opaque 32-bit pixels with 0xff alpha | I |
| 0x7001153db0 | returns 1 when all x1 bytes equal 0xff | I |
| 0x7001153de0 | scans x1 bytes for one not 0xff, returns 1 | I |
| 0x7001153e20 | walks x1 bit flags storing paired pointers at +0xc0 | H |
| 0x7001153f10 | branches on mode x1 and processes x3 items with SIMD | H |
| 0x7001154380 | 8-byte unrolled compare over x2 bytes returning flag | H |
| 0x70011545d0 | byte loop over x2 handling 8-byte blocks and short tail | H |
| 0x7001154790 | byte loop over x2 with 8-byte unroll and mask combine | H |
| 0x70011549d0 | fills x2 bytes with a computed byte in 16-byte blocks | I |
| 0x7001154a70 | returns whether first argument equals 6, then long tail | I |
| 0x70011552a0 | virtual call through +0x148 then tail-dispatch to second entry | I |
| 0x70011552f0 | calls virtual +0x150 only when 16-bit field at x0 non-zero | I |
| 0x7001155390 | byte deblocking filter reading +-0x20 and +-1 neighbours, writes dwords | I |
| 0x7001155410 | filter row producing one byte at x0+0x23 from 5 neighbours | I |
| 0x7001155500 | filter row producing byte at x0+0x63 from 5 neighbours | I |
| 0x70011555f0 | filter row producing byte at x0+0x61 with doubled weights | I |
| 0x70011556e0 | filter row writing bytes at x0, +0x41 and +0x23 | I |
| 0x7001155780 | packs three 16-byte vectors into struct at x8 | I |
| 0x7001155c30 | SIMD filter loading two 16-byte rows at x0, storing to x1 | I |
| 0x7001155e30 | SIMD filter with 0x8a8c multiply writing back at x1 | I |
| 0x7001155ef0 | SIMD filter reading rows at x1, +0x20, +0x40 and shifting | I |
| 0x7001155f40 | SIMD add/sub of two 16-byte rows into x1+0x80 and +0x1e0 | I |
| 0x7001156040 | SIMD 16-byte filter storing three rows around x0 | I |
| 0x70011561d0 | SIMD filter over rows spaced x10/x9 with XOR combine | I |
| 0x7001156550 | SIMD filter with 0x80/0x90 bias constants, strided stores | I |
| 0x70011569a0 | large SIMD filter saving v8-v11 over rows at x0/x1 | I |
| 0x7001156db0 | SIMD row shuffle using x2 stride, stores two 8-byte halves | I |
| 0x7001156fe0 | SIMD 8-byte row combine with x2-derived offsets | I |
| 0x70011571b0 | SIMD filter on rows at x9/x10 storing to x1-3 and x1 | I |
| 0x70011574b0 | SIMD filter over x0 rows storing to x0 and x16+x12 | I |
| 0x7001157720 | SIMD 3-row XOR filter with 0x80 bias, stores block | I |
| 0x70011577c0 | SIMD filter zeroing rows and storing strided 16-byte results | I |
| 0x7001157990 | SIMD filter XORing rows with 0x80 constant into x11 and x9 | I |
| 0x7001157b40 | SIMD filter broadcasting byte x2 across rows | I |
| 0x7001157e10 | horizontal byte-sum filter, clears dwords at +0x20/+0x40/+0x60 | I |
| 0x7001157e60 | horizontal filter writing packed bytes, sets +0x40 to 3 | I |
| 0x7001157ed0 | horizontal add of three byte rows, clears result slots | I |
| 0x7001157f00 | builds packed byte rows, sets counts at +0x0 and +0x40 | I |
| 0x7001157f70 | horizontal add storing counts 1 and 2 at +0x20/+0x40 | I |
| 0x7001157fb0 | 16-byte row filter storing vectors at +0x1a0..+0x1e0 | I |
| 0x7001158090 | filter loading four rows via sl_ldr, storing at +0x1c0/+0x1e0 | I |
| 0x7001158270 | splat-copies one 16-byte value over a 0x200-byte block | I |
| 0x70011582c0 | loads each row at x0+-0x20 and stores 16-byte vectors | I |
| 0x7001158390 | vertical byte filter summing rows +-0x20 into +0x1a0..0x1e0 | I |
| 0x7001158460 | averages 16 bytes and splats result over the block | I |
| 0x70011584c0 | fills a 0x200-byte block with 0x80 bytes | I |
| 0x7001158510 | horizontal filter producing 8-byte results per row slot | I |
| 0x7001158590 | loads four rows via sl_ldr, stores 8-byte results at +0xa0..0xe0 | I |
| 0x7001158650 | copies one 8-byte value into eight row slots | I |
| 0x7001158680 | loads four rows and stores 8-byte results with count 1 | I |
| 0x70011586f0 | adds four byte rows horizontally into +0xa0/+0xc0/+0xe0 | I |
| 0x7001158760 | average-and-splat of 16 bytes with 3-bit shift | I |
| 0x70011587a0 | fills 0xe0 bytes with 0x80 then aborts via f_7001c1fef0 | I |
| 0x7001158930 | loops x3 entries reading byte x10 and filling a struct | H |
| 0x7001158a40 | adds two byte rows per pixel into x2, long tail | I |
| 0x7001159b30 | empty 16-byte stub with no operations | H |
| 0x7001159b40 | byte-shuffles four dwords around x1 into one packed word | I |
| 0x7001159e90 | byte-swaps x1 dwords (ROR 8) into x2 | I |
| 0x7001159ed0 | packs dword from x1 and byte from x0 into 3 bytes | H |
| 0x700115a870 | unpacks x1 dwords into 4-byte pixels at x2 | I |
| 0x700115a8b0 | unpacks dwords into 2-byte pixels with nibble merge | I |
| 0x700115a8f0 | unpacks dwords into 2-byte pixels using ROR 5 | I |
| 0x700115a930 | unpacks dwords to bytes writing at x2 | I |
| 0x700115aed0 | merges dwords with 0xff00ff masks into x3 | H |
| 0x700115af70 | blends two dword rows using 0xff00ff masks | H |
| 0x700115ba00 | stores x5-derived block count at x9 and x10, tail remainder | I |
| 0x700115bc00 | horizontal add of four dwords at x1 plus scalar x0 | I |
| 0x700115bc20 | horizontal add of four dwords at x1-4 plus scalar | I |
| 0x700115bc40 | horizontal add of four dwords at x1 with scalar x0 | I |
| 0x700115bc60 | 4-pixel hadamard difference with saturation to bytes | I |
| 0x700115bca0 | 4-block loop then jump through LD64[x9+0x0] | I |
| 0x700115bd10 | 4-block loop then jump through LD64[x9+0x8] | I |
| 0x700115bda0 | 4-block loop then jump through LD64[x9+0x10] | I |
| 0x700115be10 | 4-block loop then jump through LD64[x9+0x18] | I |
| 0x700115be80 | 4-block loop then jump through LD64[x9+0x20] | I |
| 0x700115bef0 | 4-block loop then jump through LD64[x9+0x28] | I |
| 0x700115bfc0 | 4-block loop then jump through LD64[x9+0x30] | I |
| 0x700115c070 | 4-block loop then jump through LD64[x9+0x38] | I |
| 0x700115c120 | 4-block loop then jump through LD64[x9+0x40] | I |
| 0x700115c1a0 | 4-block loop then jump through LD64[x9+0x48] | I |
| 0x700115c220 | 4-block loop then jump through LD64[x9+0x50] | I |
| 0x700115c2f0 | 4-block loop then jump through LD64[x9+0x58] | I |
| 0x700115c400 | 4-block loop then jump through LD64[x9+0x60] | I |
| 0x700115c4e0 | bulk loop then tail-call f_700115a830 by x1 low nibble | I |
| 0x700115c6c0 | 16-byte block copy loop then tail f_7001159e90 | I |
| 0x700115c720 | 4-block loop then tail-call f_7001159ed0 | I |
| 0x700115d330 | calls f_700115d370, returns 0x20 or 0x18 by null test | I |
| 0x700115d670 | row convert loop at x3+3 with coefficient 0x4a85 | I |
| 0x700115d770 | row convert loop at x3+2 with coefficient 0x4a85 | I |
| 0x700115d860 | second row convert variant at x3+2 with 0x4a85 | I |
| 0x700115d950 | row loop at x3+3 with 0xff alpha mask | I |

</details>
