_This page is generated from `work/map/index/` (and `work/map/saves/schema.json` for Save schema) by `tools/map_functions_doc.py`, built from the game's own code and saves with `tools/map_roles.py` and `tools/save_schema.py`. Edit the tool, not this page._

Region A, part 2 of 3: **3,500 functions** read from their own code (373 confirmed by a string or a named callee, 3,120 inferred from the operations, 7 guesses). These are leads, not verified facts; the audit is on [Read roles](Read-roles).

Rows are in address order and folded in 256 KB bands; open the band you need. The columns are the address, the role in plain words, and the tag that says how the reader justified it.

<details>
<summary>0x7000280000 – 0x70002bffff · 185 functions</summary>

| Address | Role | Tag |
|---|---|---|
| 0x700028c7c8 | requests clip 0xc36a at line 0x2c5 | I |
| 0x700028c7dc | queries clips 0xc366 and 0xc369 with f_700143bf44 | I |
| 0x700028c854 | requests clip 0xc36a at line 0x2c3 and returns 0 | I |
| 0x700028c8c0 | requests clip 0xc366 at lines 0x2be and 0x2c0 | I |
| 0x700028c924 | requests clip 0xc36e at 0x2df with a zero vector | I |
| 0x700028c9b8 | queries clip 0xc368 else requests 0xc36b at 0x2eb | I |
| 0x700028ca2c | reads values via f_70002e2348 and f_70002eb590, calls f_70018688e4 | I |
| 0x700028cbb0 | reads global +0x6d0, calls f_700028e27c, returns a bool | I |
| 0x700028cc78 | tests byte +0x14c and 16-bit +0x80 == 2 | I |
| 0x700028ccb4 | fires event 0x5d through f_70005e8834 and f_70005e6b40 | I |
| 0x700028cd30 | clears the output at [x1] and starts a new animation set | I |
| 0x700028cf08 | sets bit 0x2000000 in global +0x3250 when x1 is set | I |
| 0x700028cf28 | requests clips 0xc366 then 0xc369 at line 0x2d7 | I |
| 0x700028cfa0 | returns true when f_700028949c() is 9 through 12 | I |
| 0x700028cfc0 | requests 0xc369 else 0xc36a via f_700143bf3c | I |
| 0x700028d01c | asserts game state via f_70001fc168 then runs the reaction | C |
| 0x700028d254 | large copy-and-animate pass: memcpy plus a 5.0 float | C |
| 0x700028d9ac | reads child +0x128 and calls f_7001869df4 | I |
| 0x700028daa0 | large handler on global +0x6b8 calling f_70006e1ae0 | I |
| 0x700028e274 | forwarder: child +0x8 to f_70001b0bec | I |
| 0x700028e27c | reads child +0x8 and returns the float at +0xf4 | I |
| 0x700028e464 | reads mode at global +0x3230 and calls f_7001868fd4 | I |
| 0x700028e4c8 | memsets its output and fills it via f_70000c8a40 | C |
| 0x700028e790 | child +0x8 to f_70001b0bec then tails f_70000aab00 | I |
| 0x700028e7a8 | compares a 64-bit field of global +0x998 with a call result | I |
| 0x700028e7f0 | recursive helper requesting clip 0xc36a, calls f_7001368050 | I |
| 0x700028eab0 | reads child +0x8 and calls f_70002eb644 and f_7000206094 | I |
| 0x700028ec24 | copies a struct with memcpy then calls f_7001687d50 | C |
| 0x700028f10c | calls f_7000154008 and returns a float from global +0x7a0 | I |
| 0x700028f184 | returns the 16-bit value at +0x82 when a float is positive | I |
| 0x700028f1b4 | tests byte +0x14c and 16-bit +0x80 == 1 | I |
| 0x700028f1f0 | tests byte +0x14c and byte +0x84 == 0 | I |
| 0x700028f22c | returns a pointer to global +0x778 plus 0x90 | I |
| 0x700028f23c | returns true when f_700028949c() is 3 through 5 | I |
| 0x700028f25c | range predicate on f_700028949c result: true outside 9..11 | I |
| 0x700028f27c | predicate: f_700028949c result equals 0xe or 0xc/0xd | I |
| 0x700028f2a0 | predicate: f_700028949c result equals 8 or 6/7 | I |
| 0x700028f2c4 | returns 1 when f_700028949c result is at least 6 | I |
| 0x700028f2e0 | tests bitmask 0x2492 at f_700028949c result index | I |
| 0x700028f308 | returns 1 when f_700028949c result equals 0xf | I |
| 0x700028f324 | looks up object 9 via f_70000a88e0 then checks fields | I |
| 0x700028f5bc | virtual dispatch at vtable+0x50 then stores 1 at +0x144 | I |
| 0x700028f630 | reads +0x144 flag after f_700166a3c0 validity check | I |
| 0x700028f66c | clears +0x144 when byte +0x14c set and counter small | I |
| 0x700028f70c | reports through f_700143bf3c with ids 0xc36e and 0x2d0 | I |
| 0x700028f760 | returns low byte of f_70001b080c(*(this+0x8)) | I |
| 0x700028f788 | tail-forwards field +0x8 to f_70001b0418 | I |
| 0x700028f790 | tail-forwards field +0x8 to f_70001b0c44 | I |
| 0x700028faac | vtable slot 27: zeroes buffer then fills via f_7001443f10 | I |
| 0x700028fecc | passes constant 0x6c to f_70005e6b40 | I |
| 0x7000290338 | builds formatted buffer via f_7001443f10, stores result at +0x100 | I |
| 0x70002904b8 | destructor: installs vptr +0xf68 and frees field +0x20 | I |
| 0x7000290594 | deleting destructor: calls f_70002904b8 then frees self | I |
| 0x70002913b8 | computes sinf-driven curve and feeds f_70013f16e0 audio helpers | I |
| 0x7000291cb0 | reads subobject +0xb0 and calls f_700144b3c0 with args | I |
| 0x7000291f18 | branches on +0x40 against 0x1a then calls f_7000291cb0 | I |
| 0x7000292354 | vtable slot 17: tests bit 21 of +0x28, tails f_7000292f94 | I |
| 0x7000292f94 | requires arg +0x18 equal 3 then calls f_7001467160 | I |
| 0x7000293424 | forwards field +0x8 to f_70001b0bec, tails f_70000aab00 | I |
| 0x700029343c | reads manager +0x148 and reports via f_700143bf3c | I |
| 0x70002934f0 | reads state words +0x3c0 and +0x3c4, returns 1 | I |
| 0x70002936a0 | reads +0x300 then tails f_700144c46c after helper calls | I |
| 0x7000293840 | calls f_70016703f0, advances +0xa60, ends in f_700144bba0 | I |
| 0x7000293d8c | calls f_70002989f8 on field +0x30 then queries a7360 helpers | I |
| 0x700029403c | indexes array at +0x18 by computed 0/1 index | I |
| 0x7000294154 | tests (*(*(this+0x18)+0xb08) minus 1) below 2 | I |
| 0x70002943a4 | constructor stores args at +0xd0, +0xc0 and byte +0x1e2 | I |
| 0x7000294c84 | reads owner +0xc8, returns bit from f_70000a7360 path | I |
| 0x7000294d3c | dispatches on f_70000a7360 then calls f_70002a0ebc | I |
| 0x70002955a4 | zeroes vector lanes then calls f_70013576dc | I |
| 0x7000295728 | tail-forwards subobject +0x268 to f_700135c360 with null arg | I |
| 0x7000295780 | virtual dispatch through +0x268 then +0x20 and +0x30 | I |
| 0x70002957d8 | dispatch via +0x268 then stores -1.0 float | I |
| 0x70002958c8 | tests flag at +0xc0/+0x10 then dispatches at +0x9e8 | I |
| 0x7000295b20 | deleting destructor calling f_7000295af8 then frees | I |
| 0x7000298450 | sets halfword flag +0x94 and calls f_70002a11d0 | I |
| 0x7000298514 | computes sqrtf distance and stores float at +0x1c | I |
| 0x700029867c | switches on arg minus 1 in 0..3, calls f_700016f0c0 | I |
| 0x700029882c | queries f_70000a7360/a7390 then tails f_7001445e18 | I |
| 0x70002989f8 | sets up three args then calls f_7000298c58 with float compare | I |
| 0x7000298c58 | large state dispatcher calling f_70002e2348 and f_70001593f4 | I |
| 0x70002996bc | returns 1 when +0xc0 path value equals 0x4a | I |
| 0x7000299710 | compares +0x70+8 float against 1.25 then f_700166c170 | I |
| 0x700029975c | tests byte +0x171 of object reached via +0x818 | I |
| 0x70002997e0 | returns 1 when f_70001b21a8 low byte equals 2 | I |
| 0x7000299830 | tests bytes +0x329 and +0x330 under +0xb0 | I |
| 0x700029987c | calls f_7001664f40 on +0xb0 then f_70002999a4 | I |
| 0x70002999a4 | calls f_70002998d0 then issues f_700144d090 events | I |
| 0x7000299c10 | reports twice via f_700143bf3c with id 0xc359 | I |
| 0x7000299c80 | switches on (arg/0x10) and 0xffff equal 0x17, calls f_700144ce30 | I |
| 0x700029a5b0 | builds event record then calls f_700029b1a0 | I |
| 0x700029a990 | reads +0xc0 array, tails f_700146ff90 with id 6 | I |
| 0x700029b5c8 | thunk: calls f_7000d1cd78 then tails f_7000206064 | I |
| 0x700029b7c0 | returns minimum of two floats after f_70000a8d80 check | I |
| 0x700029c07c | handler reads manager +0x148 and calls f_7000298450 | I |
| 0x700029c358 | fills three 16-byte fields at +0 and +0x10, logs 0xc359 | I |
| 0x700029c95c | destructor sets two vptrs at +0 and +0x10 then frees | I |
| 0x700029ca98 | deleting destructor: calls f_700029c95c then frees self | I |
| 0x700029cabc | deleting destructor with this adjusted by minus 0x10 | I |
| 0x700029d6b0 | vtable slot 8: updates transforms via f_700134f0f4 and f_7001346e24 | I |
| 0x700029d828 | clears byte result then calls f_700024c084 and f_700144b3c0 | I |
| 0x700029db70 | reads +0x8 and calls f_700028f154/f_700028f164/f_700028f174 | I |
| 0x700029de28 | tests +0xb08 in 7..8 and returns bytes +0xb0c/+0xb0d | I |
| 0x700029de58 | tests (*(this+0x18)+0xb10) against 0x10 and 0xe | I |
| 0x700029fa90 | large handler calling f_700027c760 and f_700146ff90 | I |
| 0x70002a0500 | builds vectors and calls f_7001661328/f_70013f0260 | I |
| 0x70002a0d70 | calls f_700144b3c0 with five arguments on +0x18 | I |
| 0x70002a0e10 | stores lookup result from f_7001413170 into out pointer | I |
| 0x70002a0ea8 | tests (*(this+0x30)+0x4c0) equals 7 | I |
| 0x70002a0ebc | reads +0x8 and calls f_70001b0bb4/f_70000a7fa0 | I |
| 0x70002a10ec | virtual dispatch with flag bit 0x1000000000000 set | I |
| 0x70002a11d0 | motion update calling f_700165c5a8 and f_700165c5f0 | I |
| 0x70002a13e8 | clears output byte then calls f_700143dbb0 and f_7001442e18 | I |
| 0x70002a148c | tail-forwards manager +0x148 with id 0xc358 | I |
| 0x70002a149c | checks +0x170 equals 0xd then calls f_7001466bac | I |
| 0x70002a15d4 | reads manager +0x148 and calls f_70014661d0/6228/6184 | I |
| 0x70002a16cc | requires +0x170 equal 0xd then queries manager +0x148 | I |
| 0x70002a1764 | membership test via f_700143bf4c with key field +0x30 | I |
| 0x70002a17b4 | same membership test via f_700143bf4c using key +0x30 | I |
| 0x70002a1804 | membership test via f_700143bf4c, third copy | I |
| 0x70002a1854 | membership test via f_700143bf4c, fourth copy | I |
| 0x70002a18a4 | membership test via f_700143bf4c, fifth copy | I |
| 0x70002a18f4 | combines +0x98 table with membership tests then f_700146b77c | I |
| 0x70002a1a78 | calls f_700144b3c0 then reads +0x68 chain to +0xb00 | I |
| 0x70002a1b58 | indexes table at +0xd8 using signed word +0xfc | I |
| 0x70002a1b90 | calls f_700144b3c0 then writes float pair at +0x10 | I |
| 0x70002a29b4 | forwards subobject +0x268 to f_70013553f0 | I |
| 0x70002a2a5c | formats string at +0xc29 via f_7001443f10, frees temporaries | I |
| 0x70002a2bd0 | vector reallocation: allocates via f_700055a820, moves range | I |
| 0x70002a6b60 | inserts range elements, calls f_70002a7aa0 to grow | I |
| 0x70002a7020 | moves records then calls f_7000299c80, comparing pointers | I |
| 0x70002a75d0 | recovery path: moves range then calls f_7000299c80 | I |
| 0x70002a7aa0 | writes double 32.0 at +0xe4 and +0x74 | I |
| 0x70002a7fc8 | initialiser zeroes +0x68 and writes +0x10 and +0x18 | I |
| 0x70002a8188 | allocates 1 then constructs via f_70002a7fc8 | I |
| 0x70002a8228 | passes +0x40 index and table at +0xa60 to f_70001b1e34 | I |
| 0x70002abd1c | event handler reading manager +0x148, calls f_700146e390 | I |
| 0x70002abf24 | large handler calling f_700146bae0 and f_70002ac89c | I |
| 0x70002ac7a8 | compares +0xc through table +0x808 against 0xf | I |
| 0x70002ac808 | tests +0xbc in 0x27..0x28 and value 0xc | I |
| 0x70002ac870 | table lookup at +0xc70 for index arg minus 7 | I |
| 0x70002ac89c | tests +0xbc equals 0x11 and value 0x5e | I |
| 0x70002ac8f0 | tests +0xbc in 0x27..0x28 and value 0xf | I |
| 0x70002ac948 | tests +0xbc equals 0 and value 0x5 | I |
| 0x70002ac99c | tests +0xbc in 0x27..0x28 and value 0xc | I |
| 0x70002ac9f4 | reads manager +0x148 then calls f_70003490f4 | I |
| 0x70002acba8 | reads +0x148 then calls f_7000de94c0 and f_70002ad01c | I |
| 0x70002ad01c | branches on +0x40 equals 1 then calls f_70013f16e0 | I |
| 0x70002ad2e8 | reads +0x8 and +0xc then calls f_70002ad324 | I |
| 0x70002aeba8 | passes +0x8 pointer and +0x10 count to f_70001cf428 | I |
| 0x70002aed50 | branches on +0x10 equals 1 then f_70002af6c0 with 9728.0 | I |
| 0x70002aeea4 | reads +0xb0 subobject and stores vectors at +0x18/+0x28 | I |
| 0x70002b65ac | reads +0x8 and calls f_7001438430 then f_70014258f0 | I |
| 0x70002b6704 | calls f_70003488c8 and f_700026b5e0 then f_700144cd84 | I |
| 0x70002b6ee4 | reads +0x358 under +0xb0 then calls f_7000348c08 | I |
| 0x70002b6ffc | one-time init guarded by __cxa_guard_acquire around f_7001436c00 | C |
| 0x70002b7214 | sets 5.0 float then tail-dispatches through +0x18 | I |
| 0x70002b741c | compares value through +0x808 table against 2 | I |
| 0x70002b7470 | reads +0x148 then calls f_70002b78b0 and f_7000329ecc | I |
| 0x70002b78b0 | validates tagged pointer: tag +0x8 equals 1, payload +0x10 | I |
| 0x70002b7a00 | validity check on optional pointer: tag +0x8 equals 1 | I |
| 0x70002b7a68 | dispatches through arg vtable +0x60 then calls f_700146a4f4 | I |
| 0x70002b7fe0 | calls f_7000de8030 and selects pointer by compare | I |
| 0x70002b80e0 | equality check on +0xc value reached via +0x808 | I |
| 0x70002b8140 | second equality check on +0xc via +0x808 table | I |
| 0x70002b81a0 | inequality check on +0xc via +0x808 table | I |
| 0x70002b8200 | fourth +0x808 table test on value at +0xc | I |
| 0x70002bb3c0 | dispatch through vtable +0x60 then f_7001469620 | I |
| 0x70002bb430 | branches on +0x40 equals 1 then tails f_700143a720 | I |
| 0x70002bb9c8 | computes path via f_7000329ecc and calls f_700146ef64 | I |
| 0x70002bbd30 | tests floats and calls f_700146c13c after f_7001469620 | I |
| 0x70002bbfb4 | switches on arg +0x10 minus 1 in 0..4, calls f_70002ad01c | I |
| 0x70002bc03c | switches on +0x10 index then calls f_70002bb430 | I |
| 0x70002bc0a0 | switches on +0x10 index then calls f_700146cd20 | I |
| 0x70002bc1b0 | switches on +0x10 index then calls f_70002ad01c | I |
| 0x70002bc220 | checks tag 1 then compares payload +0x10 with 3 | I |
| 0x70002bc2bc | reads manager +0x148 and calls f_70001b0970/f_70014258f0 | I |
| 0x70002bc490 | less-than test on +0xc value reached via +0x9e8 | I |
| 0x70002bc4e0 | inequality test on +0xc value reached via +0x9e8 | I |
| 0x70002bc530 | reads +0xc then calls f_700141075c and frees | I |
| 0x70002bc66c | large handler calling f_700146b2ac and f_700146d9c8 | I |
| 0x70002be618 | shared helper: zeroes float 9, calls f_7001434290 write-back | I |
| 0x70002bf128 | reads +0x40 minus 9 and tails f_700143a720 | I |
| 0x70002bf494 | uses +0x6a8 table with id 6, calls f_700144b270 | I |
| 0x70002bf83c | tests manager +0x148 with id 0x16 via f_7001436500 | I |

</details>
<details>
<summary>0x70002c0000 – 0x70002fffff · 193 functions</summary>

| Address | Role | Tag |
|---|---|---|
| 0x70002c2330 | cutoff-role handler calling f_7000175090 and f_700017fa50 | I |
| 0x70002c28e8 | reads manager +0x148 then calls f_7000178c94 | I |
| 0x70002c2a7c | calls f_70000c9f88 then f_7001657330 pose update | I |
| 0x70002c3fb4 | zeroes +0x18 and allocates via operator new | I |
| 0x70002c4894 | reads +0x6a8 table and calls f_70002c7288 | I |
| 0x70002c4c9c | calls f_70003488e0 then f_700166ed40 position query | I |
| 0x70002c4dc4 | reads field +0x40 and calls f_70002c4fe8 | I |
| 0x70002c4fc0 | checks tag 6 then tail-forwards to f_700146e274 | I |
| 0x70002c4fe8 | pose blend handler calling f_7001657330 and f_70002c7a60 | I |
| 0x70002c58e0 | checks tag 6 then tail-forwards to f_700146e1f4 | I |
| 0x70002c5908 | tests byte at +0x88 then calls f_700018cee4 | I |
| 0x70002c5970 | walks +0x8 to +0x38 to +0x18 then calls f_700140ffc0 | I |
| 0x70002c5a80 | calls f_700146ecd0 and f_7000203b5c for state update | I |
| 0x70002c5e98 | guards on f_70000a7f40/a8190 and stores result at +0x60 | I |
| 0x70002c6070 | checks tag 1 under +0x148 and returns payload +0x10 | I |
| 0x70002c6130 | second tag-1 payload check under manager +0x148 | I |
| 0x70002c61f0 | validates arg then tails f_70002c6e38 after allocating | I |
| 0x70002c66e0 | tails f_7001412e90 after lookup via f_700181a6bc | I |
| 0x70002c6e38 | builds pose data and calls f_700143be4c | I |
| 0x70002c7288 | looks up via f_700181a6bc then calls f_70018450e8 | I |
| 0x70002c7800 | checks optional flag byte then calls f_7001675870 | I |
| 0x70002c7a60 | tests bit (index-0x1a) of 0xcc48 then calls f_7000d45934 | I |
| 0x70002c7d1c | calls f_70002c6bb4 then f_70002c6e38 | I |
| 0x70002c8470 | walks +0x8 to +0x38 and calls f_700140ffc0 | I |
| 0x70002c8718 | clears three-field record and sets byte +0x14 | I |
| 0x70002c89d0 | compares float and branches to f_700140e744/f_700146c730 | I |
| 0x70002c8f10 | tag-1 validity check then payload +0x10 test | I |
| 0x70002c8fc4 | vtable slot 3: calls f_700140d778 and f_700140e614 | I |
| 0x70002c92e4 | calls f_700140d778 and f_7001408778 for pose evaluation | I |
| 0x70002c9670 | vtable slot 4 per-frame state machine over f_70003488e0 family | I |
| 0x70002cb940 | checks tag 1 then tag 6, tails f_700146d640 | I |
| 0x70002cb9d0 | tests +0xc value reached via +0x808 against 0 | I |
| 0x70002cba60 | +0x808 test producing 0 or 1 float | I |
| 0x70002cc190 | reads manager +0x148, calls f_7001385acc then frees | I |
| 0x70002cc554 | sets vptr from +0x98 and allocates via operator new | I |
| 0x70002cc658 | deleting destructor: calls f_70002cc630 then frees self | I |
| 0x70002cd4a0 | dispatches arg vtable +0x60 and compares result with 0xc | I |
| 0x70002cd76c | calls f_7000d1edac and f_70003488e0 for state query | I |
| 0x70002cdaa4 | large update calling f_700022c464 and f_7000d1edac | I |
| 0x70002d23ac | crouch-to-stand transition handler calling f_700032a9e4 | I |
| 0x70002d2af0 | switches on +0x10 in 1..2 then calls f_700015a95c | I |
| 0x70002d2c68 | flag test at +0x10 then +0xc value via +0x808 | I |
| 0x70002d68d8 | writes double 32.0 at +0xe4 and +0x74 after f_7000329c38 | I |
| 0x70002d8b28 | constructor sets vptr and zeroes +0x10, +0x18, +0x20 | I |
| 0x70002d8b4c | deleting destructor: calls f_70002d8b48 then frees self | I |
| 0x70002d96ec | calls f_70000c4a90 and f_700146ff90 for pose blend | I |
| 0x70002d9960 | checks arg tag 0x1c then calls f_700144b270 | I |
| 0x70002da030 | selects 0xc or 0x19 by compare, calls f_70002d9cc4 | I |
| 0x70002dadb8 | reads +0x8 and calls f_7000205444/f_700016c9b8 | I |
| 0x70002dd340 | guards object+0x148+0x98, then calls f_700144b3c0 | I |
| 0x70002dd904 | early-outs on equal float args, reads LD32[x2+0x18] | I |
| 0x70002de514 | loads +0x148 sub-object and calls f_700176629c | I |
| 0x70002de58c | builds state: sets +0x104=1 and +0x10c=0 | I |
| 0x70002de64c | state routine calling f_70003488e0, f_70016703f0, f_7001657330 | I |
| 0x70002de988 | computes atan2f facing angle and calls f_70013f1200 | C |
| 0x70002df244 | checks flag at +0x40, calls f_70002e0bb8, tails f_70002dee8c | I |
| 0x70002e0218 | branches on state +0x40 (2 or 4), calls f_7001668dc0 | I |
| 0x70002e0670 | locomotion update calling f_700018f39c, f_700018c160, f_70014258f0 | I |
| 0x70002e080c | calls f_70000c9f88, f_7001657330, f_700165b6d8 in sequence | I |
| 0x70002e0a00 | reads +0x40 via global +0x6a8, calls f_70001b1e94 | I |
| 0x70002e0bb8 | calls f_70003488c8 then f_700165c708 and f_70001b1f50 | I |
| 0x70002e0e90 | reads +0x148, calls f_700135027c and f_700167557c | I |
| 0x70002e0fbc | 1204-byte routine calling f_70003488c8 and f_7000de8094 | I |
| 0x70002e1470 | calls f_70002e2348 and f_70002e7b18, tests f_70001b0bb4 | I |
| 0x70002e1f90 | calls f_7000248a78, f_700024c560 and f_7000349a78 | I |
| 0x70002e2320 | multiplies, square-roots, tails f_7001c203f0 on negative | I |
| 0x70002e2348 | calls f_7000d1cd78 then tails f_7000206094 | I |
| 0x70002e2de4 | calls f_7001443f10(0), f_7001450dc8 and f_700055a810 | I |
| 0x70002e2fb4 | memsets 0x1254 bytes and clears +0xa0 of a state block | C |
| 0x70002e436c | destructor: calls f_70002e4288 then frees the object | C |
| 0x70002e4390 | clears +0x188 then calls f_70002f3534 and f_70002e2fb4 | I |
| 0x70002e45c4 | calls f_70002e4650 twice and adds the two results | I |
| 0x70002e4650 | indexes table by x1 up to 4, calls f_700181a6bc | I |
| 0x70002e4f54 | calls f_70013f16e0 and f_7001442e18 with +0x8, +0xe70 | I |
| 0x70002e5c90 | compares +0x148 type with 5, calls f_700028c618 | I |
| 0x70002e5d90 | returns true when x0==1 and byte +0x10 of x1 set | I |
| 0x70002e5dec | tests +0x1d0 field, calls f_7000243db8 and f_70000a7d10 | I |
| 0x70002e5fa0 | selects 0x130-stride record at +0x6f0 by LD32[x8] | I |
| 0x70002e6734 | calls f_7000d2068c on pointer chain +0xd0 | I |
| 0x70002e6984 | loads +0x128, calls f_7000d1fbac and f_70017651d0 | I |
| 0x70002e6b74 | returns low byte of f_70001b080c on object+0x8 | I |
| 0x70002e6b90 | calls f_700135027c and f_7001440dd0 on vtable object | I |
| 0x70002e6d50 | calls f_7001444da4 with object at +0x1c0 | I |
| 0x70002e6e18 | guards +0x148, calls f_7001441368 then f_70002e6b90 | I |
| 0x70002e6f50 | calls f_700143bf3c on +0x148 with event 0xc351 | I |
| 0x70002e6fd8 | sends events 0xc351 and 0xc35f via f_700143bf3c | I |
| 0x70002e703c | virtual call slot +0x98 with +0x1c0 and +0x148 | I |
| 0x70002e7080 | reads +0x6d0, clamps a value to 4, calls f_700024c084 | I |
| 0x70002e7268 | windup setup calling f_700144343c, then tails f_70002e76e0 | I |
| 0x70002e76e0 | reads +0x148, calls f_700166180c, f_70016617c0, f_7001661d9c | I |
| 0x70002e7b18 | calls f_700135359c, f_7001356190, then f_7001357860 | I |
| 0x70002e8084 | tests f_70001b0bb4 then compares LD32[x8+0x8], returns bool | I |
| 0x70002e8160 | forwards object+0x8 to f_70001b0bb4 | I |
| 0x70002e8304 | resets +0x18c of +0x148 object, tails f_70002e8874 | I |
| 0x70002e8518 | forwards event 0xc354 on +0x148 to f_700143bf44 | I |
| 0x70002e8874 | calls f_70002803f0, f_700028c3e8, checks f_70001b0bb4 | I |
| 0x70002e8a00 | calls f_7000248e5c with +0x3c0 and object +0x150 | I |
| 0x70002e8a40 | pickoff routine calling f_70002e51d4 and f_7000329d3c | I |
| 0x70002e8e60 | reads +0x6b8, makes virtual call through slot +0x50 | I |
| 0x70002e9020 | calls f_70005e8834 with size 0x214 then f_70005e6b40 | I |
| 0x70002e906c | true when +0xc0==0x45, +0x10 clear, field==1 | I |
| 0x70002e90c0 | returns +0xe0 of a 0x130-stride record at +0x6f0 | I |
| 0x70002e90e4 | copies vector fields of x1 into object+0x150 | I |
| 0x70002e91d8 | compares +0x5b0 with 0x18 and prints via puts | C |
| 0x70002e93c8 | virtual call on +0x1c0 with event 0xc351 | I |
| 0x70002e9430 | reads +0x660 and calls f_70000c1230 with 3 | I |
| 0x70002e94b0 | calls f_70000bd358 then a virtual method on +0x128 | I |
| 0x70002e9668 | swing-meter routine calling f_700024c084 and f_7000248ea8 | I |
| 0x70002e99f4 | picks +0x30 or +0xc of +0x31c0 record by +0x2c==2 | I |
| 0x70002e9a20 | memcpy of 0x170 bytes then calls f_70016703f0 | C |
| 0x70002ea120 | calls f_7000248e8c and f_7001688998 on object +0x150 | I |
| 0x70002ea384 | tests bit 4 of byte +0x104 via f_70003488e0 | I |
| 0x70002ea3a8 | returns bit 4 of LD32[x0+0x104] | I |
| 0x70002ea3c8 | checks +0x1d8 pointer, bytes +0x28 and +0x410 | I |
| 0x70002ea3f0 | calls f_70002803f0 then tails f_7001661d9c | I |
| 0x70002ea660 | validates +0x9c==2 and +0x10 bit, returns bool | I |
| 0x70002eab88 | sends event 0xc351 with x2=4 via f_700143bf3c | I |
| 0x70002eac58 | calls f_700181a6bc on +0x998 and tests +0x30 | I |
| 0x70002eaca0 | tests f_70000a7fa0, calls f_70018881c0 and f_7000d1fbac | I |
| 0x70002eadf8 | reads +0x688, calls f_700028f760 and f_7000d20788 | I |
| 0x70002eb00c | when +0x170==0xc, tails f_700143bf44 with 0xc351 | I |
| 0x70002eb030 | gates on +0x170==0xc, calls f_700143db54 and f_700143dbb0 | I |
| 0x70002eb0bc | calls f_700029b5c8, f_70016703f0, tails f_700143bf44 | I |
| 0x70002eb608 | calls f_700024ccac on +0x160 and subtracts a float | I |
| 0x70002eb644 | compares +0x300 with 1 and calls f_70002eb780 | I |
| 0x70002eb780 | virtual call slot +0x60, then f_700024ccac and f_7001664f40 | I |
| 0x70002eb89c | reads +0x148 then dispatches through LD64[+0xb0+0x38] | I |
| 0x70002eba0c | reads +0x710, calls f_7001688538 and f_700029b5c8 | I |
| 0x70002ebb40 | tests f_70001b0bb4 and returns pointer +0x38 | I |
| 0x70002ebbb0 | reads +0x128, calls f_7000d20260 and f_70005e8834 | I |
| 0x70002ebde0 | virtual call slot +0x50, returns zero float if false | I |
| 0x70002ebe18 | virtual call slot +0x50 then returns 0.0 when false | I |
| 0x70002ebe50 | increments counter at +0x1b0 | I |
| 0x70002ebe60 | forwards x1,x2 to f_70002ebec0 after f_70001b0bec | I |
| 0x70002ebec0 | reads byte +0xa2, calls f_70018443fc and f_70002ebfd8 | I |
| 0x70002ebfd8 | calls f_7001868fc0 and f_7001844250 on the same object | I |
| 0x70002ec2d8 | calls f_700043f324 and f_7001843da0, tests bytes against 0xff | I |
| 0x70002ec694 | calls f_7001688538 then f_70000bb41c and clears a counter | I |
| 0x70002ec6f4 | returns LD32[+0xc0] of +0x6f0 record, stride 0x130 | I |
| 0x70002ec718 | returns LD32[+0xd8] of +0x6f0 record, stride 0x130 | I |
| 0x70002ec73c | tails f_70002450b0 after f_700181a6bc on +0x998 | I |
| 0x70002ecf14 | reads +0x6b8, calls f_7000d45984 and f_7000d74c0 | I |
| 0x70002ed1f8 | indexes +0xa60/+0x31c0 table, tails f_70002458c4 | I |
| 0x70002ed430 | calls f_7001687d50 and f_7001688538 with float constants | I |
| 0x70002ed76c | divides LD32[x0+0x18] by x8, compares with zero | I |
| 0x70002ed788 | derefs +0x18 then +0x10, calls f_700183f6e4 | I |
| 0x70002ed844 | forwards object+0x8 through f_70001b0bec to f_70000aab00 | I |
| 0x70002ed85c | sets byte +0x595 of object +0x1d0 to 1 | I |
| 0x70002ed86c | tests byte +0x152 of object at +0x150 | I |
| 0x70002ed918 | tests +0x998 record's +0x30 against 0 and 3 | I |
| 0x70002ee578 | prepitch setup: calls f_7001443f10 and clears +0xc0 | I |
| 0x70002f0b6c | writes double 32.0 at +0x74 and +0xe4 | I |
| 0x70002f1108 | zeroes 0x10c bytes with memset and clears +0x120 | C |
| 0x70002f13fc | largest routine calling f_70000bba90, f_70000bbad0, f_7001687d50 | I |
| 0x70002f3534 | builds object: copies LD32[x1] to +0x590 | I |
| 0x70002f3b00 | destructor calling f_70002f3afc then freeing | C |
| 0x70002f3cf4 | calls f_70001b1e84 and f_700146d4d4 on player object | I |
| 0x70002f4eac | post-play routine calling f_7001445f00 and f_7000d42e6c | I |
| 0x70002f7020 | reads +0x7e8, sets float 10000.0, calls f_70002fb190 | I |
| 0x70002f71a4 | calls f_700016f0c4 and f_7000378780 | I |
| 0x70002f77b0 | event routine calling f_700143bf44 and f_7001441110 | I |
| 0x70002f7fc0 | reads +0x148, calls f_70002f8e9c and f_70014258f0 | I |
| 0x70002f83c8 | calls f_70013f13b0 and f_700145ac6c with 2.0 constant | I |
| 0x70002f8e9c | reads +0x8, calls f_70001b0b68 and f_70001593f4 | I |
| 0x70002f9060 | switches on LD32[+0x258] against 7, calls f_700181c83c | I |
| 0x70002f9350 | guards null x0, calls f_700143de88 and f_70002f9c90 | I |
| 0x70002f9c90 | virtual call slot +0x60 then checks +0x9c | I |
| 0x70002fa85c | calls f_70001b09c8 and f_7001664f40 on +0x8 object | I |
| 0x70002fb054 | tests bit +0x10 and compares vtable type +0xc | I |
| 0x70002fb10c | forwards x1, x2 and float x8 to f_7001443010 | I |
| 0x70002fb190 | switches on x0==5 and calls f_700146ae1c | I |
| 0x70002fb4d0 | branches on x1==0 and calls f_700016fad0 | I |
| 0x70002fb944 | loads +0x1a0 and +0xdc8, calls TLS init f_7001c1fb80 | C |
| 0x70002fbc10 | destructor calling f_70002fb944 then freeing | C |
| 0x70002fc288 | clears +0x30 and +0x54 when +0x30 is set | I |
| 0x70002fc37c | calls f_700027c760 then tails f_70000b5274 | I |
| 0x70002fc7c8 | when +0x170==1 calls f_70002fc37c | I |
| 0x70002fc870 | prepitch routine calling f_70002fc37c and f_70002fe65c | I |
| 0x70002fd204 | tests byte +0x3b, calls f_7000178b28 and f_700018f39c | I |
| 0x70002fd33c | reads dwords +0x190/+0x194/+0x198, calls f_70002fe7c8 | I |
| 0x70002fd708 | gated on byte +0x39, calls f_700146b2ac | I |
| 0x70002fdee8 | branches on state +0x40 range 2..4, calls f_70002fe360 | I |
| 0x70002fe014 | calls f_70003488c8, compares +0x40 with 2, calls f_7000178ca0 | I |
| 0x70002fe360 | calls f_70002ff304 and f_7000206094 | I |
| 0x70002fe65c | calls f_70013f16e0 and f_70001b0b90 with a local pair | I |
| 0x70002fe7c8 | calls f_700028e464 and f_70013f16e0 | I |
| 0x70002fe934 | calls f_70002eb644 and f_7001436950 (GetTimeToLoc) | I |
| 0x70002feb9c | gates on +0x170==1, calls f_70002fc870 and f_700023103c | I |
| 0x70002ff304 | calls f_70002803f0 then f_700028eab0, inverts result | I |
| 0x70002ff960 | reads +0x8f0 and +0xd08, allocates with operator new | C |
| 0x70002ffaf4 | computes atan2f for a heading | C |
| 0x70002ffc24 | atan2f on vectors read from +0x718 | C |
| 0x70002ffd84 | tests event 0xc378 then tails f_7000262ca4 | I |

</details>
<details>
<summary>0x7000300000 – 0x700033ffff · 426 functions</summary>

| Address | Role | Tag |
|---|---|---|
| 0x7000300458 | tests f_70000a7620, reads +0x20, calls f_700015f688 | I |
| 0x700030054c | compares +0x4==4 and two ids via +0x678 | I |
| 0x70003005c0 | calls f_700140f098 then tests +0xbc==0x1f | I |
| 0x7000300640 | copies record with +0x8==1 and tails f_700025c470 | I |
| 0x700030083c | reads +0x148, calls f_7000348938 and f_7000a57d6c | I |
| 0x7000300a70 | calls f_70003488ec twice and f_70001836c4 | I |
| 0x7000300ff4 | gates on +0x170==8 and tails f_7000262ca4 | I |
| 0x700030166c | passes global+0x1728 to f_70002131a8, returns 0 | I |
| 0x70003016e0 | destroys +0x20 sub-object then frees via tail | C |
| 0x70003017d0 | switch on x0-0x27 (0..0x77) via byte jump table | I |
| 0x7000301804 | initialises object: 0xc at +0x10, x1 at +0x20 | I |
| 0x7000302848 | forwards LD32[+0x40] and +0x80 to f_7000d43560 | I |
| 0x7000302880 | tests type +0x10 and vtable +0xc against +0x808 | I |
| 0x700030293c | forwards LD32[+0x40] to f_7000d43350 | I |
| 0x7000302970 | tests +0x10/+0xc then tails f_700144d094 | I |
| 0x7000302f58 | returns zero | I |
| 0x7000302f60 | forwards args to f_7000303054 and f_7000303280 | I |
| 0x7000303054 | validates x1 in 1..4 then calls atan2f | C |
| 0x7000303280 | gated by f_7000304320, calls f_700030390c and f_7000303fb4 | I |
| 0x7000303530 | orchestrates f_700030390c/f_7000303280, clears +0x80 | I |
| 0x700030390c | masks +0x170 with ~4 and calls f_700141096c | I |
| 0x7000303a60 | tails f_70001b0840 with object+0x8 | I |
| 0x7000303a68 | calls f_7000d43560 and f_7000303fb4 with +0x40 state | I |
| 0x7000303b9c | calls f_7000303054 and f_70003041fc in sequence | I |
| 0x7000303f10 | checks +0x148 type 6 and returns bool | I |
| 0x7000303fb4 | checks +0x148 type 6, calls f_700143f114 and f_700143f254 | I |
| 0x70003041fc | checks (+0x170 & ~4)==0x10, calls f_7000d43350 | I |
| 0x7000304320 | calls f_700032b790 on +0x158 and f_7000303a68 | I |
| 0x70003045c0 | calls f_7000304320/f_7000303280 then tails f_700055a810 | I |
| 0x70003049c0 | large routine calling f_700028bfb8 and f_7001360094 | I |
| 0x7000305598 | resets +0x16c and +0x120, tails f_700055a810 | I |
| 0x70003056a8 | sets vtable pointer +0x10 and destroys +0x1a0 | I |
| 0x7000305748 | destructor calling f_70003056a8 then freeing | C |
| 0x700030576c | clears +0x80 and root pointers, calls f_700055a810 twice | I |
| 0x70003057c0 | zeroes +0x174/+0x17d and fills +0x144..+0x150 | I |
| 0x7000305ae8 | returns whether (+0x170 & ~4)==0x10 | I |
| 0x7000305b00 | reads a field via +0x998 and returns 3 or it | I |
| 0x7000305b54 | calls f_700032dab0, tails f_700143b5cc on +0x148 | I |
| 0x7000306040 | calls f_7000329c24 then f_700032cf38 with +0x60 | I |
| 0x7000306168 | returns +0x30 or substitute based on byte +0xa1 | I |
| 0x7000306ab4 | large routine writing constant 255.0 at +0x128 | I |
| 0x7000307690 | memcpy into +0xa0 buffer, calls f_7000303280 | C |
| 0x7000307e2c | calls f_7001662598 and f_7000315930 | I |
| 0x7000308234 | forwards LD32[+0x40] to f_7000d42450 | I |
| 0x7000308260 | forwards LD32[+0x40] to f_7000d42e6c | I |
| 0x700030a454 | gated on byte +0x186, tails f_700030a804 with 1 | I |
| 0x700030a594 | calls f_70003411c0 then f_7000329c38 | I |
| 0x700030a618 | compares a float with 1.0 after f_7001674d7c | I |
| 0x700030c030 | virtual call slot +0x60 then reads +0x9c | I |
| 0x700030c0e0 | tests type +0x8==6 and a +0x10 field | I |
| 0x700030e5d0 | tests +0x10/+0xc then virtual call via +0xf0 | I |
| 0x700030ee70 | tests vtable type +0xc against 4 | I |
| 0x700030eedc | tests vtable type +0xc against 0x14 | I |
| 0x700030ef3c | tests vtable type +0xc against 6 | I |
| 0x700030efa8 | tests vtable type +0xc against 0x10 | I |
| 0x700030f008 | reads +0x148 type, memcpy, tails f_7000303530 | C |
| 0x700030f0d8 | computes float vector with guarded divide, calls f_700135027c, f_70013f0260 | I |
| 0x700030f2e8 | predicate on +0x10 flag and state field +0xc equals 2 | I |
| 0x700030f35c | predicate on +0x10 flag and state field +0xc equals 2 | I |
| 0x700030f3c0 | virtual call through vtable +0x60 then reads +0x9c | I |
| 0x700030f44c | resolves record 0xc361 via f_700143bf44 then calls f_700144b270 | I |
| 0x700030f508 | forwards +0x190 field and arg to f_70003419d8 | I |
| 0x700030f530 | predicate: +0x8 object type 6 with +0x10 field | I |
| 0x700030f5b0 | predicate on +0x10 flag and state +0xc, global +0x808 | I |
| 0x700030f620 | large event 0xc361 handler, 644 ops, calls f_700144b270 | I |
| 0x7000310108 | range-checks x1 to 1..4 then returns vector via f_70001b0c6c | I |
| 0x7000310170 | large 626-op update calling f_7000de8290 and f_700145ac6c | I |
| 0x7000310b3c | range-checks x1 then returns sqrt of vector length | I |
| 0x7000310ba4 | 521-op loop calling f_7000304320, ends call f_7001c203f0 | I |
| 0x7000311440 | handler calling six small accessors f_7000329c24, f_700032af00 | I |
| 0x70003115ec | reads sub-object +0x8/+0x148, calls f_700144cba0 with 0xe | I |
| 0x7000311900 | 615-op routine calling f_700144b3c0 and f_700143f254 | I |
| 0x70003123c0 | tests +0x170 flags (mask 0xfffffffb) then f_7000303a68 or f_700030390c | I |
| 0x7000312410 | predicate: +0x8 object type 6 with +0x10 field | I |
| 0x70003124dc | copies state with memcpy then calls f_7001443144 and 4 helpers | I |
| 0x7000312dec | combines f_70000c9f88 result with 5 callees via XOR/OR | I |
| 0x7000313134 | predicate: flag +0x10 clear and state +0xc equals 0xa | I |
| 0x70003131a0 | predicate combining state +0xc and global +0x808 with AND | I |
| 0x7000313210 | queries record 0xc361 subtype 0xd via f_700144b3c0 | I |
| 0x7000313254 | checks +0x148 record then f_700143bf44 and f_700144b270 | I |
| 0x700031347c | predicate: flag +0x10 clear and state +0xc equals 0x18 | I |
| 0x7000313534 | predicate: flag +0x10 clear and state +0xc equals 0x21 | I |
| 0x70003135a0 | 161-op update calling f_70003138c0 and f_700032d780 | I |
| 0x70003138c0 | dispatches on +0x8 type, tail f_700144cba0 with 0xe | I |
| 0x7000313a1c | large 1163-op update, virtual call through vtable +0x20 | I |
| 0x7000314e70 | reads +0x148 record, calls f_70014108d0, returns 0 | I |
| 0x7000314fb8 | tail-calls f_7001436500 with 0x9d after f_7000314e70 | I |
| 0x700031503c | 563-op routine calling f_7000de8290 and f_700143de88 | I |
| 0x7000315930 | reads +0x70 then calls f_7001664f40 and f_700144b3c0 | I |
| 0x7000315ae8 | very large 836-op routine calling f_70001b0bec and 5 helpers | I |
| 0x7000316950 | 451-op routine branching on f_7001437410 result | I |
| 0x7000317098 | reads +0x190 then f_700144b3c0 and 4 helpers | I |
| 0x70003171ec | clears 0x30 bytes of state at object +0x134 | I |
| 0x7000317210 | reads +0x190, calls f_700144b3c0 and f_70000b5444 | I |
| 0x7000317370 | queries +0x190 via f_700144b3c0 then f_700032acd0 | I |
| 0x700031740c | reads +0x98 record, compares with 0x18, tail f_700144d094 | I |
| 0x70003179e0 | 804-op routine calling f_7000317df0, f_7000317b30, f_7000316950 | I |
| 0x70003187d0 | returns whether sub-object bytes +0x50/+0x51 are nonzero | I |
| 0x7000318dcc | calls f_7000d43560, f_70005e8834, f_7000d493a0 on sub-object | I |
| 0x7000318f20 | reads +0x148 then f_7000d42450 and f_7001442e18 | I |
| 0x700031907c | clamps x1 to 0..7 then compares +0x124 and x2 | I |
| 0x70003190a8 | clears +0x16c/+0x120 then computes atan2f angle | C |
| 0x7000319308 | calls f_7000305b54 with 0 then f_700144ce30 on +0x190 | I |
| 0x7000319400 | reads +0x148 and +0x40 then tail f_700032c094 | I |
| 0x7000319568 | predicate on +0x148 record type 6, then reads +0x184 | I |
| 0x70003195e4 | tail f_7000d43560 with +0x80 and +0x40 values | I |
| 0x7000319640 | converts float at +0x12c plus 2.0f to int clamped 1..4 | I |
| 0x7000319668 | branches on x1 then calls f_70003198d0 and f_7000319960 | I |
| 0x70003198d0 | predicate: +0x148 record type 6 with nonzero +0x10 | I |
| 0x7000319960 | predicate: +0x148 record type 6 with nonzero +0x10 | I |
| 0x70003199dc | resolves 0xc361 record then f_700032c2d8, f_7000de94c0 | I |
| 0x7000319c5c | predicate: flag +0x10 clear and state +0xc equals 0x37 | I |
| 0x7000319cc8 | reads +0x148 then f_700135751c and f_7001442e18 | I |
| 0x7000319dd0 | calls f_7000319cc8 then works only if +0x148 present | I |
| 0x7000319eb0 | predicate: +0x8 object type 6 with +0x10 field | I |
| 0x7000319f30 | 748-op body after type-6 test, float sub/add blend | I |
| 0x700031ac00 | predicate returning 1 unless +0x148 type-6 test differs | I |
| 0x700031ac80 | predicate on state +0xc and byte +0xf masked 0xfe | I |
| 0x700031ad10 | virtual call through vtable +0x60 then reads +0x9c | I |
| 0x700031ad9c | tests +0x170 masked state 0x14 then 256-op body | I |
| 0x700031b210 | range-checks x1 1..4 then f_7000303a68 and helpers | I |
| 0x700031b3d4 | calls f_7000329fc8 with +0x158 then f_7000d43560 | I |
| 0x700031b4f0 | virtual dispatch via vtable +0x60, reads +0x9c | I |
| 0x700031b5cc | reads +0x148 then f_70014697cc and f_7001442e18 | I |
| 0x700031b67c | queries +0x190 with code 0x11 via f_700144b3c0 | I |
| 0x700031b6b0 | predicate: +0x148 type 6 and +0x10 equals 0x37 | I |
| 0x700031b73c | predicate on +0x148 then byte +0xb equals 0x21 | I |
| 0x700031b818 | calls f_7000d43560, f_70001c8500, f_700143f254 on +0x8 | I |
| 0x700031ba68 | tail f_70001c8500 with +0xa0 pointer and +0x158 | I |
| 0x700031ba94 | 2690-op routine gated on record id 0xc361 | I |
| 0x700031e690 | predicate: argument field +0xbc equals 0xe | I |
| 0x700031e700 | predicate on argument flag +0x10 then 86-op body | I |
| 0x700031e880 | predicate: +0x8 object type 6 with +0x10 field | I |
| 0x700031e900 | predicate: flag +0x10 clear and state +0xc equals 0 | I |
| 0x700031e970 | tests +0x148 type 5 then tail f_7001466fd4 | I |
| 0x700031e998 | reads stack byte +0x70 then f_70005e8834, f_70005e6b40 | I |
| 0x700031ea50 | reads +0x70 then f_7000329c24, f_700032cf44, f_70001c73a4 | I |
| 0x700031eb10 | 161-op routine with sign-of-float select, six callees | I |
| 0x700031edd0 | 485-op branch-reaction logic calling f_700032a000 and f_7000d20260 | I |
| 0x700031f5fc | 289-op routine calling f_7000316950 and f_7001657330 | I |
| 0x700031fad0 | 802-op body after flag and state +0xc check | I |
| 0x70003208b0 | if +0x148 type 3, stores 32.0 at +0x74 and +0xe4 | I |
| 0x7000320ae8 | fills 0x130 bytes with 0x0800000008 then dispatch on x1 | I |
| 0x7000320b60 | calls f_7000320d1c then stores result at +0x128 | I |
| 0x7000320ccc | classifies x1 ranges 0x3c-0x45, 0xe9, 0x13f | I |
| 0x7000320d1c | tests x1 masked with 0xfffffffe then f_7000d1e798 | I |
| 0x7000320da4 | looks up +0x40 in table at global +0xa60 via f_70001b1e74 | I |
| 0x7000320de0 | table lookup, returns record +0x4 or -1 | I |
| 0x7000320e20 | table lookup then 317-op body calling f_70002bf1f4 | I |
| 0x7000321440 | 610-op routine: table lookup then f_70003265f0, f_700018310c | I |
| 0x7000321e84 | very large 2784-op routine with six callees | I |
| 0x7000324e80 | computes atan2f angle then f_70003488c8 and f_70002be618 | C |
| 0x700032506c | reads +0x148 and global +0x6a8, selects on x22==4 | I |
| 0x70003256d8 | reads +0x148 then f_700145ac6c and f_70002be618 | I |
| 0x7000325d58 | 274-op handler calling f_700144cd84, f_700146b618, f_70014699e0 | I |
| 0x7000326274 | 107-op routine calling f_70003488c8 and f_7000348c08 | I |
| 0x700032648c | reads +0x148 from x3 argument, calls f_700146dd7c, f_700146ee48 | I |
| 0x70003265f0 | reads +0x258 then time-to-location via f_7001436950 | C |
| 0x7000326c90 | predicate: +0x148 record type 1 with +0x10 field | I |
| 0x7000326d00 | predicate then tail f_70005b19d0 after 53 ops | I |
| 0x7000326e14 | stores global pointer +0x2d0 at +0x0, x1 at +0x8, clears +0x24 | I |
| 0x7000326e30 | destructor: calls f_7000326e2c then frees object | C |
| 0x70003284d0 | tests byte +0x1b then 63-op update calling f_70013f16e0 | I |
| 0x7000328634 | tests byte +0x19 then f_7001411540 and f_7000184260 | I |
| 0x70003287f8 | reads +0x8 and +0x40 then 214-op update, six callees | I |
| 0x7000328b90 | range-checks +0x40 in 3..5 then tail f_70001846d8 | I |
| 0x7000328c5c | 122-op update calling f_7000178b28 and f_7000349ad8 | I |
| 0x7000328e84 | tests byte +0x1f then 150-op update calling f_700166180c | I |
| 0x7000329140 | reads +0x40, branches on f_700016fad0, tail f_70001846d8 | I |
| 0x7000329270 | recursive 341-op tree walker, calls f_700016f034 and itself | I |
| 0x70003298ec | calls f_70000a8ef0 then reads global +0x728 and f_7000d1cc04 | I |
| 0x7000329994 | resets +0x0..+0x30 state then calls f_7000d1e7b8, f_70002803f0 | I |
| 0x7000329bfc | initialises +0x0 from x1, copies +0x40 to +0x10 | I |
| 0x7000329c0c | loads field +0x110 through pointer +0x0 into +0x8 | I |
| 0x7000329c1c | thunk: forwards +0x8 sub-object to f_7000319fc0 | I |
| 0x7000329c44 | thunk: forwards +0x0 pointer to f_70003488e0 | I |
| 0x7000329c4c | thunk: forwards +0x8 sub-object to f_700030390c | I |
| 0x7000329c54 | thunk: forwards +0x8 sub-object to f_70003123c0 | I |
| 0x7000329c5c | resolves global +0x998 offset then tail f_7001868fd4 with 0xd | I |
| 0x7000329c8c | thunk: forwards +0x0 pointer to f_70001b0bec | I |
| 0x7000329c94 | resolves global +0x998 offset then tail f_7001868fd4 with 0xe | I |
| 0x7000329cd0 | calls f_700031b210 then tail f_700033a5f0 with -0.0f | I |
| 0x7000329cec | calls f_700031b210 and returns -0.0f float | I |
| 0x7000329d08 | thunk: forwards +0x8 sub-object to f_7000303a60 | I |
| 0x7000329d10 | thunk: forwards +0x8 sub-object to f_7000310b3c | I |
| 0x7000329d18 | thunk: forwards +0x8 sub-object to f_7000310108 | I |
| 0x7000329d30 | thunk: loads pointer +0x110 from object then tail f_700031adf8 | I |
| 0x7000329d48 | branches on f_7000302848/f_700030293c then f_700032a7f4, f_700031b210 | I |
| 0x7000329ebc | thunk: forwards +0x8 sub-object to f_7000302848 | I |
| 0x7000329ec4 | thunk: forwards +0x8 sub-object to f_700030293c | I |
| 0x7000329ecc | thunk: forwards +0x8 sub-object to f_7000305ae8 | I |
| 0x7000329ed4 | tests f_7000305ae8 then compares against -1.0f | I |
| 0x7000329f54 | thunk: forwards +0x8 sub-object to f_7000305b00 | I |
| 0x7000329f5c | thunk: forwards +0x8 sub-object to f_700030be70 | I |
| 0x7000329f64 | looks up object at global +0x6a8 plus 0x3210 | I |
| 0x7000329fb8 | thunk: forwards +0x8 sub-object to f_7000308260 | I |
| 0x7000329fc0 | thunk: forwards +0x8 sub-object to f_7000319640 | I |
| 0x7000329fc8 | looks up global then f_70001b0418 and f_70002062e8 | I |
| 0x700032a00c | switches on f_700030390c result 4, calls f_700031b210 | I |
| 0x700032a130 | thunk: forwards +0x0 pointer to f_70001b0c6c | I |
| 0x700032a138 | thunk: forwards +0x8 sub-object to f_700031b210 | I |
| 0x700032a140 | thunk: forwards +0x8 sub-object to f_700031b3d4 | I |
| 0x700032a148 | resolves global +0x998 offset then tail f_7001868fd4 with 0xc | I |
| 0x700032a178 | resolves +0x998 offset then f_70000a7fa0 and f_70013f1090 | I |
| 0x700032a218 | compares global +0x728 object field +0xa8 with lookup | I |
| 0x700032a254 | calls f_7000d1cd78, f_7000205444, then f_700143cc88 on +0x148 | I |
| 0x700032a3c4 | thunk: forwards +0x8 sub-object to f_700031ad9c | I |
| 0x700032a3cc | compares f_7000303a60 result with x1 then f_70013576dc | I |
| 0x700032a488 | thunk: forwards +0x8 sub-object to f_7000303fb4 | I |
| 0x700032a4b0 | reads global +0x6b8 then f_70016703f0 and f_7000de8290 | I |
| 0x700032a588 | predicate: +0x148 record type equals 3 | I |
| 0x700032a5c4 | looks up global +0x6a8 plus 0x3210, tests result | I |
| 0x700032a60c | looks up +0xa0 in map then f_700030390c and f_7000318f20 | I |
| 0x700032a760 | predicate: +0x148 type 6 and +0x10 equals 0x21 | I |
| 0x700032a7e4 | thunk: forwards +0x8 sub-object to f_7000303280 | I |
| 0x700032a7ec | thunk: forwards +0x8 sub-object to f_7000318f20 | I |
| 0x700032a7f4 | 112-op getter chain: f_7000305ae8 then f_70003045c0 | I |
| 0x700032a9e4 | three-field setter via f_7000303fb4, f_700030390c, f_70003045c0 | I |
| 0x700032aa80 | type-6 check then f_7000308234 and f_7000304320, returns bool | I |
| 0x700032aba8 | thunk: forwards +0x8 sub-object to f_70003115ec | I |
| 0x700032abb0 | thunk: forwards +0x8 sub-object to f_7000308234 | I |
| 0x700032abb8 | tests x1 bit 4 and f_7000305ae8 result, returns bool | I |
| 0x700032aca0 | predicate: pointer +0x0 sub-field +0x170 equals 0x14 | I |
| 0x700032acb4 | predicate: pointer +0x0 sub-field +0x170 equals 0x10 | I |
| 0x700032acc8 | thunk: forwards +0x8 sub-object to f_7000319400 | I |
| 0x700032acd0 | calls f_70001b0bb4 then tail f_700032ad0c or returns 1 | I |
| 0x700032ad0c | reads +0x128 then f_70001b0bec, f_70002062e8, f_70001c8444 | I |
| 0x700032ae10 | thunk: forwards +0x8 sub-object to f_7000319668 | I |
| 0x700032ae18 | tests f_7000303fb4 then tail f_700141096c with f_7000319cc8 | I |
| 0x700032ae9c | thunk: forwards +0x8 sub-object to f_7000319cc8 | I |
| 0x700032aea4 | tests f_7000303fb4 then passes x1 to f_7000303a60 | I |
| 0x700032aef0 | thunk: forwards +0x8 sub-object to f_70003041fc | I |
| 0x700032aef8 | thunk: forwards +0x8 sub-object to f_7000304320 | I |
| 0x700032af00 | thunk: forwards +0x8 sub-object to f_70003045c0 | I |
| 0x700032af08 | reads +0x148 record then f_700030390c and f_70003045c0 | I |
| 0x700032aff4 | predicate: +0x148 type 6 and +0x10 equals 0x21 | I |
| 0x700032b074 | predicate: +0x148 type 6 and +0x10 field test | I |
| 0x700032b100 | thunk: forwards +0x8 sub-object to f_700031b67c | I |
| 0x700032b110 | checks +0x148 record then f_700143bf44 and f_700144b270 | I |
| 0x700032b320 | predicate: +0x148 type 6 and +0x10 equals 0x21 | I |
| 0x700032b3b0 | thunk: forwards +0x8 sub-object to f_700031b5cc | I |
| 0x700032b3b8 | thunk: forwards +0x8 sub-object to f_700031b6b0 | I |
| 0x700032b3c0 | thunk: forwards +0x8 sub-object to f_7000319568 | I |
| 0x700032b3d0 | checks +0x148 then f_700143f114, f_700143f254, returns bool | I |
| 0x700032b5d8 | tests f_7000303a68 then f_70003123c0 with global +0xf10 | I |
| 0x700032b640 | thunk: forwards +0x8 sub-object to f_7000303a68 | I |
| 0x700032b648 | looks up global +0x6a8 plus 0x3210 and tests result | I |
| 0x700032b68c | looks up global +0x6a8 plus 0x3210 then f_7000308234 | I |
| 0x700032b6f0 | looks up global +0x6a8 plus 0x3210, compares result | I |
| 0x700032b72c | thunk: forwards +0x8 sub-object to f_7000313254 | I |
| 0x700032b734 | tail f_700143caf8 on +0x148 record with 0 | I |
| 0x700032b744 | queries +0x148 via f_700143caf8 then f_7000303a68 | I |
| 0x700032b788 | thunk: forwards +0x8 sub-object to f_700031907c | I |
| 0x700032b790 | looks up global +0xa60 object plus 0x3210, zero if absent | I |
| 0x700032b7d8 | reads +0x148 record type and +0x10, calls f_70014107e0 | I |
| 0x700032b910 | reads +0x148 then calls f_700144cba0 with 0xe | I |
| 0x700032bb20 | tests member+0x148 -> +0x10 against zero, returns bool | I |
| 0x700032bb38 | predicate on state +0x8 == 6 plus second field | I |
| 0x700032bc20 | predicate: state +0x8 == 6 and final compare with 0x21 | I |
| 0x700032bcac | forwards member +0x8 to f_700030f44c | I |
| 0x700032bcb4 | dispatches on +0x148 state 3, calls f_700143bf44 and f_70013597c0 | I |
| 0x700032bd8c | tests f_7000303a68 then tails f_7001469620 | I |
| 0x700032bde4 | predicate: state 6 and second field 0x21 | I |
| 0x700032be6c | compares f_700030390c(member+0x8) result with argument | I |
| 0x700032be98 | compares f_70003123c0(member+0x8) result with argument | I |
| 0x700032bec4 | tails f_700143ca00 on member+0x148 with zero | I |
| 0x700032bed4 | forwards member +0x8 to f_700031ba94 | I |
| 0x700032bee0 | work-ring update calling f_70000bf7c0, f_700031b210, f_700033a5f0 | I |
| 0x700032c08c | forwards member +0x8 to f_700031b73c | I |
| 0x700032c094 | predicate: state 6 and second field 0x37 | I |
| 0x700032c158 | predicate: state 6 and second field 0x37 | I |
| 0x700032c1e4 | forwards member +0x8 to f_70003187d0 | I |
| 0x700032c1ec | forwards member +0x8 to f_7000319dd0 | I |
| 0x700032c1f4 | forwards member +0x8 to f_700030f620 | I |
| 0x700032c1fc | null-checks +0x148 then tails f_700143f254 with zero vector | I |
| 0x700032c2d0 | forwards member +0x8 to f_7000303f10 | I |
| 0x700032c2d8 | hot predicate over state 6, used by 20 callers | I |
| 0x700032c43c | predicate: state 6 and second field 6 | I |
| 0x700032c514 | predicate: state 6 and second field 0x13 | I |
| 0x700032c5ec | predicate on state 6 then extracts flag bit by shift | I |
| 0x700032c764 | returns negated f_7000304320(member+0x8) as bool | I |
| 0x700032c784 | calls f_700032c7c0 on +0x148, compares +0x208 with 0x6c | I |
| 0x700032c7c0 | assert-style check: f_700143bf44 line 0xc362 then f_700144b270 | I |
| 0x700032c8ac | tails f_700143c62c on member+0x148 with zero | I |
| 0x700032c8bc | forwards member +0x8 to f_700031b818 | I |
| 0x700032c8c4 | forwards member +0x8 to f_700031ba68, 36 callers | I |
| 0x700032c8cc | tests f_700031ba68, then f_700030be70 and f_7000308260 | I |
| 0x700032c924 | indexes +0x6a8 table at +0x3210, calls f_70001c739c | I |
| 0x700032c960 | if kind +0x170 == 0x14 runs f_70002803f0 then f_700028b418 | I |
| 0x700032c9c0 | large dispatcher: f_7000d1cd78, f_7000205444 then f_70003488c8 | I |
| 0x700032cc90 | tests descriptor kinds 0x1c at +0x10 and +0x11 | I |
| 0x700032cdf0 | true when selector == 4 and byte +0x10 matches | I |
| 0x700032ce50 | on selector 4 preserves vector regs, calls f_7001442e18 | I |
| 0x700032cebc | forwards member +0x8 to f_7000314e70, 14 callers | I |
| 0x700032cec4 | null-checks member+0x148 and tests state 6 | I |
| 0x700032cf24 | tests byte +0x187 of member+8, returns byte +0x17d | I |
| 0x700032cf44 | wraps f_7000308260(member+0x8) as bool, 44 callers | I |
| 0x700032cf64 | tests state 6 then calls f_700146f14c | I |
| 0x700032cfe0 | forwards member +0x8 to f_70003199dc | I |
| 0x700032cfe8 | forwards member +0x8 to f_7000313210 | I |
| 0x700032cff0 | forwards member +0x8 to f_70003195e4 | I |
| 0x700032cff8 | reads +0x148 state then asserts via f_700143bf44 | I |
| 0x700032d150 | forwards member +0x8 to f_70003195dc | I |
| 0x700032d160 | float compare helper inside assert frame, calls f_7000de8290 | I |
| 0x700032d2d4 | setter: stores argument at member+0x18c | I |
| 0x700032d2e0 | forwards member +0x8 to f_7000318dc4 | I |
| 0x700032d2e8 | forwards member +0x8 to f_70003190a8 | I |
| 0x700032d2f0 | forwards member +0x8 to f_7000318dcc | I |
| 0x700032d2f8 | forwards member +0x8 to f_7000302f58 | I |
| 0x700032d300 | looks up object+0xa60 -> +0x1730 and calls f_7000185794 | I |
| 0x700032d3b4 | forwards member +0x8 to f_7000306ab4 | I |
| 0x700032d3bc | big runner update calling f_7001667c80, f_7000348c08, f_7001664f40 | I |
| 0x700032d780 | dispatch on flag then f_700030390c, tails f_700055a810 | I |
| 0x700032d9a4 | initialises 0x18-byte object at x0, calls f_700184b3a0 | I |
| 0x700032da70 | copies five fields from source to dest +0x18 +0x28 +0x40 +0x50 +0x52 | I |
| 0x700032dab0 | initialises runner record: +0x24=0, +0x29=0x409, calls f_700032acd0 | I |
| 0x700032db50 | logs runner base change through f_700032dc54, updates base | C |
| 0x700032de50 | runner state update calling f_7001678648, f_7001657330, f_70001b1f50 | I |
| 0x700032e0f0 | computes float delta, compares against zero, calls f_7000348b04 | I |
| 0x700032e36c | largest routine here: 904 ops, calls f_700032e0f0 and f_7000329c24 | I |
| 0x700032f158 | switches on f_7001662598 result up to 5 cases | I |
| 0x700032f250 | checks kind 0x58 in masked +0x148 field | I |
| 0x700032f2ec | reads float +0x30, calls f_700033a5c0 with 5 | I |
| 0x700032f364 | table lookup by id 0x8ba3, returns x1-0x58 or 0 | I |
| 0x700032f3a8 | runner record compare and update calling f_700032b640 | I |
| 0x700032f550 | looks up object+0xa60 -> +0x1730 then calls f_7000185174 | I |
| 0x700032f660 | reads +0x8 -> +0x70 handle, calls f_70013f82b8 and f_7000217a30 | I |
| 0x700032f780 | tests +0x300 against 0x46 after f_70016703f0 | I |
| 0x700032f800 | runner action: f_700032acd0 then f_700032b910 | I |
| 0x700032fa50 | reads +0x70 then calls f_700032acd0 and f_70018c1870 | I |
| 0x700032fb50 | loops x1-1 entries subtracting floats | I |
| 0x7000333f54 | initialises a 0x94c-byte structure, calls f_7000574c40 | I |
| 0x7000334664 | sets +0x45 and +0x4b flags, derives +0x4d from +0x5b0 table | I |
| 0x7000334698 | runner event handler ending in f_70000bb414 with 0x2b | I |
| 0x7000334920 | resolves component through vtable +0x808, compares id with 0 | I |
| 0x70003349b0 | tests byte +0xb in range 0x2b..0x2d via vtable +0x808 | I |
| 0x7000334a30 | returns +0x10 of type-6 record, then f_700146f0f8 | I |
| 0x7000334a70 | finds type-6 record and copies its +0x10 field | I |
| 0x7000334b10 | compares f_7000329fb8 result with argument when f_700032bb38 holds | I |
| 0x7000334be0 | tails f_7000329c54 on member+0x0 when non-null | I |
| 0x7000334c00 | returns +0x10 of type-6 record, then f_7001469620 | I |
| 0x7000334c40 | tests descriptor kinds 0x1c at +0x10 and +0x11 | I |
| 0x7000334d98 | table lookup by 0x8ba3 threshold, returns x1+0x58 | I |
| 0x7000334de0 | when byte +0x24 == 0xb decrements +0x1c, calls f_700032f550 | I |
| 0x7000334ee8 | large runner update starting from the +0x6a8 table | I |
| 0x70003353fc | resets record +0x20..+0x27 and copies byte to +0x4e | I |
| 0x7000335464 | if f_70000aa6c0 holds, walks list at +0x50 | I |
| 0x7000335568 | builds temporaries, runs f_700033c8b8 and f_700033a700 | I |
| 0x7000335660 | aggregate update calling f_7000335464 then f_70000a7770 | I |
| 0x7000335798 | conditionally runs f_70000a7770 and f_70001c69f8 | I |
| 0x7000335874 | iterates entries then calls f_70001c2384 via +0xa60 | I |
| 0x7000336220 | dispatches on +0x700 kind 0x1a with bitmask table | I |
| 0x7000336378 | runner loop comparing index +0x1c with bound x23 | I |
| 0x7000336750 | builds record at +0x818, tails f_70000bf090 | I |
| 0x7000336850 | copies and compares runner record, returns bool | I |
| 0x7000336990 | 329-line runner sub-state dispatch calling f_700166a640 | I |
| 0x7000336e00 | guarded node-list build via f_70003488c8 helpers | I |
| 0x7000336f80 | largest inner routine: 575 ops, calls f_70000c1890 and f_7001657330 | I |
| 0x70003378ec | mid-size runner state machine calling f_7000337cd0 | I |
| 0x7000337cd0 | clears flags +0x4c and +0x45 based on byte +0x52 | I |
| 0x7000338208 | table lookup by 0x8ba3 then stores two args at result | I |
| 0x7000338254 | long state update keyed on member+0x700 | I |
| 0x70003385b4 | resolves record via f_7000329c30, tails f_700032db50 | I |
| 0x70003386e0 | prints BETWEEN range check through f_7000337d70 | C |
| 0x70003387f0 | runner state dispatcher calling f_70003386e0 and f_70003378ec | I |
| 0x7000338b38 | searches 0x58-stride array for value, returns slot 3 | I |
| 0x7000338bb0 | initialises 0x164-byte record, calls f_70005e6830 | I |
| 0x7000338f88 | initialises record: +0x24=0, +0x29=0x409, +0x168=0x2ed | I |
| 0x7000339078 | sends opcodes 0x3e, 0x41, tails f_70005e69d0 with 0x3a | I |
| 0x70003392b4 | pops last 0x58-byte entry: decrements count +0x160 | I |
| 0x700033931c | returns last entry by count+0x160 times 0x58, or 0 | I |
| 0x7000339338 | computes array element at index*0x58, 31 callers | I |
| 0x7000339344 | resolves record via f_7000329c30 then compares with x1 | I |
| 0x700033940c | same lookup over type-1 record with argument | I |
| 0x70003394d4 | searches 0x58-stride array for value, returns slot 3 | I |
| 0x700033954c | matches value in first two 0x58 slots, returns 2 or 3 | I |
| 0x70003395a4 | large runner routine reading +0x148, 467 more ops | I |
| 0x7000339d80 | resolves via vtable +0x808, tests byte +0xf == 0x5d | I |
| 0x7000339df0 | resolves component via +0x808 and compares its id | I |
| 0x7000339e50 | resolves component via +0x808 and compares a field | I |
| 0x7000339ec0 | resolves component by vtable +0x808 and compares a field | I |
| 0x7000339f80 | computes interpolated value from +0x190 via f_7000217a30 | I |
| 0x7000339ff0 | on kind 1 calls f_700144cba0 with tag 0xe | I |
| 0x700033a150 | resolves component via +0x808 and compares its id | I |
| 0x700033a1e0 | dispatch on kind +0x8 using payload +0x10 | I |
| 0x700033a340 | returns +0x10 of type-6 record, then f_7001469620 | I |
| 0x700033a378 | replaces pointer +0x0 and frees old via f_700033a424 | I |
| 0x700033a424 | destroys nested container at +0x220 and +0x200 | I |
| 0x700033a5c0 | reads float table +0x670 at index x0, adds constant | I |
| 0x700033a5f0 | compares float with 3.0, returns 0 or a clamp code | I |
| 0x700033a6b0 | maps value to 0 or 1 by compare against 1 | I |
| 0x700033a6d0 | adds 1 then halves the value preserving sign | I |
| 0x700033a6f0 | tests (x0-1) against mask 0xfffffff9, returns bool | I |
| 0x700033a700 | virtual call on +0x28 then f_700033a80c and f_700033ab30 | I |
| 0x700033a80c | iterates collection through f_700033ae94 | I |
| 0x700033a9d8 | virtual call vtable+0x10 then tests +0x1c0, returns 0xc | I |
| 0x700033ab30 | walks container at +0x80 with four helper calls | I |
| 0x700033ae94 | virtual call vtable+0x10 then processes returned collection | I |
| 0x700033b110 | virtual call vtable+0x108 on member +0x20 | I |
| 0x700033b204 | virtual call vtable+0xb0 on member +0x20 | I |
| 0x700033b318 | virtual call on +0x28 then tests +0xc8 member | I |
| 0x700033b4c0 | virtual call vtable+0x50 then long processing | I |
| 0x700033b770 | virtual call on +0x30 then walks +0x38 | I |
| 0x700033bb08 | big constructor: memset 0x150 then fills via f_700033e974 | I |
| 0x700033c800 | computes element at index*0x30 and tails f_700033f130 | I |
| 0x700033c8c8 | clears pointer +0x0 and frees the old value | I |
| 0x700033c964 | tails f_700033bb08 on member+0x0 | I |
| 0x700033d7cc | virtual slot 2: atan2f angle then f_70003406a0 | C |
| 0x700033d8d0 | virtual call vtable+0xb8, atan2f, then f_70003406a0 | C |
| 0x700033da38 | atan2f with 0.6 constant then f_70003406a0 | C |
| 0x700033db54 | reads float +0x14, returns value when it equals 1 | I |
| 0x700033dbf4 | reads float +0x14, returns value when it equals 2 | I |
| 0x700033dc94 | reads float +0x14, returns value when it equals 3 | I |
| 0x700033dd34 | reads +0x14 then long tail returning a masked bit | I |
| 0x700033e974 | compares and relinks two nodes at +0x20, frees | I |
| 0x700033eab4 | allocates 0x10, forwards +0x150+0x50 to f_7000d20c64 | I |
| 0x700033eb2c | allocates 0x10, forwards +0x198+0x50 to f_7000d20c64 | I |
| 0x700033eba4 | allocates 0x10, forwards +0x1e0+0x50 to f_7000d20c64 | I |
| 0x700033ec1c | allocates 0x10, forwards +0x228+0x50 to f_7000d20c64 | I |
| 0x700033ec94 | allocates 0x10, forwards member +0x728 to f_7000d20c64 | I |
| 0x700033ed0c | allocates 0x10, forwards member +0x728 to f_7000d20c64 | I |
| 0x700033ed84 | allocates 0x10-byte object storing pointer to +0x300 | I |
| 0x700033edf0 | allocates 0x10-byte object storing pointer to +0x348 | I |
| 0x700033ee5c | allocates 0x10-byte object storing +0x390, calls f_70005e6b40 | I |
| 0x700033eec4 | compares node +0x20 then dispatches virtual +0x18 | I |
| 0x700033f130 | big builder: allocates and fills from the +0xf38 table | I |

</details>
<details>
<summary>0x7000340000 – 0x700037ffff · 257 functions</summary>

| Address | Role | Tag |
|---|---|---|
| 0x7000340554 | tests flag bit 7 of argument then f_70013417d0 | I |
| 0x70003406a0 | runner base evaluator dispatching to f_7000340a58 and f_7000340b30 | I |
| 0x7000340a58 | checks record type 3, combines f_70014699e0 result | I |
| 0x7000340b30 | loops x21 times calling f_70000c2f60 and f_70000c2edc | I |
| 0x7000340e9c | guarded: if f_700032a7e4 holds compares timing values | I |
| 0x700034101c | virtual call vtable+0xb0, atan2f, then f_70003406a0 | C |
| 0x70003411c0 | calls f_7000329bfc then tails f_7000329c0c | I |
| 0x70003411e4 | predicate chain: f_700032bb20 then f_700032ae9c and f_700032b744 | I |
| 0x7000341274 | checks f_700032be98(1) and f_700032cf44, returns bool | I |
| 0x7000341318 | walks list at +0x660 stride 0x70, calls f_700034156c | I |
| 0x70003413e0 | wraps f_7000341318 as a 0 or 1 verdict | I |
| 0x7000341468 | reads +0x10 payload of type-6 record, calls f_700143db54 | I |
| 0x700034156c | gets object+0x18 -> +0x10 then calls f_7000341814 | I |
| 0x7000341814 | tests f_7000341900 then f_700032ae18, returns verdict | I |
| 0x7000341900 | compares two f_7000329c30 results, tails f_700032b100 | I |
| 0x70003419d8 | computes atan2f angle pair, stores result at +0x28 | C |
| 0x7000341bbc | initialises +0x588-based pointer and stores argument at +0x8 | I |
| 0x7000342690 | checks type-1 component then tails f_7001410d10 | I |
| 0x70003426c0 | checks type-1 component then calls f_7001410b28 | I |
| 0x7000342820 | loads three floats from +0xde8 and processes them | I |
| 0x7000342fc8 | leadoff lean setup: f_7001443f10 then f_70001060e4 | I |
| 0x70003431d0 | vtable slot 17: moves buffer with memmove then f_700144ce30 | C |
| 0x7000343480 | leadoff lean setup, calls f_7001443f10 and stores +0x28 | I |
| 0x7000343614 | clears 0x18-byte object then dispatches on +0xd0 == 2 | I |
| 0x7000343a00 | vector grow: allocates via f_700055a820, realloc f_7000344aec | I |
| 0x7000344738 | virtual call vtable+0xd8 on +0x230 then tails f_7000344918 | I |
| 0x70003448d8 | destructor: resets vtable to +0x290+0x10, then frees | I |
| 0x7000344918 | releases child at +0x88 through a virtual call | I |
| 0x7000344b00 | huge init: memset then fills a 0xc708-byte structure | I |
| 0x70003455d4 | initialises sub-object at +0x8, calls f_70000bd370 | I |
| 0x70003457d8 | calls f_70016703f0 then five more helpers across 146 ops | I |
| 0x7000345a94 | calls f_70005e69d0 for ids 0x4f, 0x61, 0x135 | I |
| 0x7000345b10 | attribute-set routine: f_70000bb41c then f_700183c0c8 and helpers | I |
| 0x7000345c90 | sorts with qsort and formats text with snprintf and memmove | C |
| 0x7000346090 | works in the 0xc850 region and calls f_70003481bc | I |
| 0x70003461e4 | compares floats at +0x27f4 and +0x2918, returns x19 or x20 | I |
| 0x7000346254 | allocates 0xc860 bytes and stores -1.0f at +0xc068 | I |
| 0x70003462a8 | releases object at +0x878 via f_7000345a94 then free | I |
| 0x70003483f4 | writes 3 to *x2 then picks halfword +0xd4 or +0x84 | I |
| 0x7000348744 | reads +0x2b8, compares x20-0x25 with 3, allocates via new | I |
| 0x7000348884 | destructor: calls f_7000348810 then frees | I |
| 0x70003488d4 | loads +0x148 pointer then tail-forwards to f_70000ebc10 | I |
| 0x70003488ec | resolves +0x148 sub-object and tests bit 0 of byte +0x3a | I |
| 0x7000348938 | returns f_70000eb8d0 result only when its first field is nonzero | I |
| 0x7000348960 | returns f_70000eb9e0 result only when its first field is nonzero | I |
| 0x7000348988 | forwards x1 to f_70000ebe90, defaulting to object+0x658 | I |
| 0x70003489a4 | resolves +0x148 sub-object then fills a vector with -1.0f | I |
| 0x7000348a88 | predicate on LD32[+0x8] flag, calls f_7001664f40 and f_7001667c80 | I |
| 0x7000348b04 | resolves +0x148 sub-object then reads first pointer at +0x0 | I |
| 0x7000348bb8 | resolves +0x148 sub-object, branches on null, sets -1.0f | I |
| 0x7000348c08 | resolves sub-object and fills three vector slots with 0,1,2 | I |
| 0x7000348cf8 | resolves +0x148 sub-object then calls three helpers | I |
| 0x7000348dd0 | resolves +0x148 sub-object then calls f_700135027c | I |
| 0x7000348ea4 | copies floats at +0x190, +0x194, +0x198 into vectors | I |
| 0x7000348f8c | early-outs when +0x8 is zero, then compares and returns boolean | I |
| 0x7000348ffc | reads count +0x8 and pointer +0x10 then resolves sub-object | I |
| 0x70003490dc | returns +0x10 pointer only when count at +0x8 is zero | I |
| 0x70003490f4 | tests byte +0x3a against the x10 mask | I |
| 0x7000349140 | reads +0xbc field of sub-object and returns 1 | I |
| 0x70003491c4 | reads +0x8 and +0x10, calls f_70000eb930, returns 0 | I |
| 0x70003492b4 | reads +0x8 and +0x10 then calls f_70000eb930 | I |
| 0x700034938c | reads +0x8 and +0x10, calls f_70000eb930, returns 1 | I |
| 0x7000349484 | reads +0x8 and +0x10 then compares a field, returns 0 or 1 | I |
| 0x700034966c | reads +0x8 and +0x10 then compares, returns 0 or 1 | I |
| 0x700034977c | tests LD8[x0+0x34] and returns 0 or 1 | I |
| 0x70003497ac | large accessor on +0x148 sub-object with six helper calls | I |
| 0x7000349a84 | stores x1 into sub-object field +0xb0 | I |
| 0x7000349a90 | masks byte +0x3a with a zero-or-one result | I |
| 0x7000349ad8 | early-outs on +0x8, resolves sub-object, stores result | I |
| 0x700034a078 | memsets a block and fills fields from +0x1c and -0x14 | C |
| 0x700034a1c0 | reads word at object+0x700 and calls f_70002310a4 | I |
| 0x700034a298 | saves and restores field +0x8 around f_700055a810 | I |
| 0x700034a314 | tail-calls f_70001b1f50 with field +0x8 and +0xa60 pointer | I |
| 0x700034a330 | large state dispatcher calling six helpers, returns 3 or 0 | I |
| 0x700034a6d8 | reads +0x6a8 object and field +0x8, calls six helpers | I |
| 0x700034a7d0 | giant switch storing a state byte at x29-0x14 | I |
| 0x700034b100 | requires state +0x8 == 2, then calls four helpers | I |
| 0x700034b200 | reads field +0x8 and +0xa60 base, calls six helpers | I |
| 0x700034b4ac | large computation storing a result pair at x19 and x19+8 | I |
| 0x700034bba0 | resolves +0x6a8 sub-object and calls f_7000185448 | I |
| 0x700034bc70 | uses +0x6a8 sub-object and field +0x8, six helper calls | I |
| 0x700034bd90 | tests field +0x8 and byte +0x0, then calls helpers | I |
| 0x700034c090 | early-out when +0x8 is zero then six helper calls | I |
| 0x700034c2fc | ORs a flag with a float comparison result | I |
| 0x700034c4c8 | resolves +0x6a8 then tail-calls f_70000b65cc | I |
| 0x700034c52c | walks +0x128 pointers twice then calls f_70000bfdf8 | I |
| 0x700034c5b0 | large handler resolving +0x8 with six helper calls | I |
| 0x700034cbdc | checks byte +0x50 and field +0x8, calls six helpers | I |
| 0x700034cd90 | switches on LD8[x0+3] values 0x26, 0x28, 0x29 | I |
| 0x700034d018 | 729-op handler over +0x8 state calling six helpers | I |
| 0x700034da9c | requires state +0x8 == 3 then runs a long path | I |
| 0x700034de98 | writes three float results to x19 and zeroes +0x8 | I |
| 0x700034e1c8 | tests state-6 <= 2 then stores a result pair | I |
| 0x700034fbdc | indexes a 12-byte table at +0x718 by computed index | I |
| 0x700034fe68 | reads +0x6a8 sub-object and calls f_70003497ac | I |
| 0x700034ffdc | resolves +0x6a8 object and calls six helpers | I |
| 0x7000350314 | resolves +0x6a8 then calls f_700021b7d8 and f_700021a65c | I |
| 0x7000350490 | large handler with six helper calls and 14 saved vectors | I |
| 0x7000350858 | returns 0 when field +0x8 is zero, else four helpers | I |
| 0x7000350918 | large handler calling f_7000352d90 and branching on its bit | I |
| 0x7000350ef8 | handler using +0xa60 base and six helper calls | I |
| 0x7000351150 | resolves +0x6a8 then calls f_700018f39c and f_70013f0260 | I |
| 0x70003512fc | loops while f_7001469620 fails, guarded by +0x8 | I |
| 0x7000351470 | returns the +0x10 pointer when +0x8 equals 6 | I |
| 0x7000352530 | large handler calling f_7001c203f0 and six helpers | I |
| 0x70003529e0 | resolves +0x6a8 object then calls f_7000352530 | I |
| 0x7000352ac0 | resolves +0x6a8 and calls f_700021fe20 and f_700021fe90 | I |
| 0x7000352be0 | loads float at +0x560 then at +0xe8 | I |
| 0x7000352c70 | tests virtual type byte +0x13 against 0x48 | I |
| 0x7000352d10 | tests virtual type byte +0xb in range 0x2b to 0x2d | I |
| 0x7000352d90 | checks +0x8 == 1 and +0x10 nonzero | I |
| 0x7000352df8 | initialises -1 fields at +0x0 and +0x14 then tail f_70005e6830 | I |
| 0x7000353190 | large routine reading +0x128 and calling six helpers | I |
| 0x700035354c | calls f_70005e69d0 for ids 2, 0x3e, 0x28f | I |
| 0x70003536c8 | large routine calling f_70000a77f0 and memset | C |
| 0x7000353d3c | zeroes 16 bytes at +0x40, uses memchr, tail f_70003542b0 | C |
| 0x70003540e0 | allocates a 0x24c-byte object and stores it at +0x0 | I |
| 0x7000354110 | clears +0x0 and frees the old object via f_700035354c | I |
| 0x7000354150 | reads pointer at +0x0 then calls f_700055a810 | I |
| 0x7000354210 | calls f_70000a77f0 then f_70003536c8, f_7000353d3c, f_700034a330 | I |
| 0x7000355048 | compares two +0x6a8 sub-objects via field +0x8 | I |
| 0x7000355170 | orders objects through f_7000355290 and f_7000355048 | I |
| 0x7000355290 | compares two objects through f_7000355048 | I |
| 0x7000355370 | computes a double from (x1-x0) then compares entries | I |
| 0x700035558c | large routine with six calls saving eight vector registers | I |
| 0x7000355adc | sets byte +0x4f to 1 and calls six helpers | I |
| 0x7000355cb4 | reads byte +0x5a and pointer +0xc0 then calls f_7000355dac | I |
| 0x7000355dac | trigonometry: acos, sinf, cosf on the input angle | C |
| 0x7000357504 | reads floats at +0x68 and flag byte +0x32 | I |
| 0x7000357914 | very large routine saving eight vectors, tail f_7000574c40 | I |
| 0x7000358764 | large probability computation reading flag byte +0x87 | I |
| 0x7000358d10 | very large 1107-op routine with six helper calls | I |
| 0x7000359dc8 | long float computation with many vector operations | I |
| 0x700035b2cc | reads flag byte +0x37 then returns constant -0.167f | I |
| 0x700035b3f0 | reads +0xb8 pointer and flag byte +0x25 | I |
| 0x700035b868 | memsets 0x90 bytes then loads float at +0x34 | C |
| 0x700035b9d0 | memset plus float helpers, compares against 0.625f | I |
| 0x700035be24 | memset then stats helpers, stores halfword at +0x80 | I |
| 0x700035c070 | fills a result struct with tag 2 and a +0x2e8 pointer | I |
| 0x700035c460 | checks +0xef4 <= 9, writes fields at +0x0/+0x10, zeroes +0xb18 | I |
| 0x700035c560 | large pure computation with no calls, reads +0x8 | I |
| 0x700035c8b0 | large float routine with four helper calls | I |
| 0x700035d0c0 | copies 0xd4-byte records in a loop with memcpy | C |
| 0x700035d320 | guarded one-time initialisation with __cxa_guard_acquire and release | C |
| 0x700035d37c | destructor clearing the +0x0 object id 0x289 then free | I |
| 0x700035d3e0 | zeroes +0x10 and +0x48 then calls f_7000374900 | I |
| 0x700035d540 | clamps fields +0x104 and +0x108 then calls f_700035da00 | I |
| 0x700035da00 | large float physics routine with six helper calls | I |
| 0x700035df94 | tests virtual type id 0x21 | I |
| 0x700035e000 | huge float routine saving eight vectors with six calls | I |
| 0x700035edc8 | stores x3 at +0x8 then calls six helpers | I |
| 0x700035ef70 | large float routine with five helper calls | I |
| 0x700035f320 | tests virtual type id 0x19 | I |
| 0x700035f3e0 | huge tag handler: memset, six helpers, selects 0 or 8 | I |
| 0x700035fe0c | works on the +0xc01d sub-object and stores byte at +0x60 | I |
| 0x700036094c | uses the +0xc020 region and six helper calls | I |
| 0x7000360bbc | checks bit 7 of byte +0x18 then a long path | I |
| 0x7000361010 | large handler ending in a tail call to f_700144ec00 | I |
| 0x70003613a0 | big tag dispatcher: f_7000361010, f_700036094c, f_7000361c80, f_7000364c68 | I |
| 0x7000361c80 | largest tag handler: 1461 ops, six helper calls | I |
| 0x7000363320 | rotates with sinf and cosf then calls f_7000367038 | C |
| 0x7000364260 | tag-state update over +0xc000, compares state 0x12 | I |
| 0x70003647f0 | reads +0xc048 region through six helpers, returns flag | I |
| 0x7000364a48 | guarded on x3 then calls f_700017f1cc and f_70005e6b40 | I |
| 0x7000364c68 | runs f_700035f3e0 then f_70003613a0, returns low bit | I |
| 0x7000364cac | calls f_7001460f74 then reads vtable slot +0x60 | I |
| 0x7000364d78 | cancels the tag: calls f_700144ec00 and f_700034a1c0 with 5 | I |
| 0x7000364ef8 | checks flag +0x9c then reads the +0xc01d region | I |
| 0x7000364fc0 | huge routine with six helpers; selects 1 when value == 4 | I |
| 0x7000365aa0 | reads byte +0xa, sets +0xf and adds a float | I |
| 0x7000365c30 | type test on virtual object with +0x9e8 offset | I |
| 0x70003668ac | large routine over the +0xc030 region with six helpers | I |
| 0x7000366e10 | checks state +0xbc == 8 and type bit, returns 1 | I |
| 0x7000366e6c | compares two objects' type bytes and halfword | I |
| 0x7000367038 | giant state-machine step comparing state to 7 | I |
| 0x7000367b50 | checks state +0x8 == 1 then reads +0x10 | I |
| 0x7000367bc0 | true when state +0x8 == 0 and +0x10 nonzero | I |
| 0x7000367c50 | virtual type test via vtable +0xc and +0x808 | I |
| 0x7000367d10 | virtual type test via vtable +0xc and +0x808 | I |
| 0x7000367dcc | checks state +0xbc == 12 and type bit | I |
| 0x7000367e20 | virtual type test via vtable +0xc and +0x808 | I |
| 0x7000367ee0 | checks state +0x8 == 4 then reads +0x10 | I |
| 0x7000367f60 | checks state +0x8 == 4 and returns 1 | I |
| 0x7000367fdc | calls f_700032a130 on +0xc048 and tests float +0x30 | I |
| 0x700036803c | virtual type test via the +0x9e8 vtable area | I |
| 0x70003680a0 | sets bit 0 of +0x28 after two helper calls | I |
| 0x70003697f8 | virtual type test comparing two type ids | I |
| 0x70003698b4 | releases pointers at +0xb8 and +0xc0 via f_700037484c | I |
| 0x70003698e4 | computes heading with atan2f over +0xc038 state | C |
| 0x700036bd0c | initialises 0xc361 bytes and stores a word at +0x18 | C |
| 0x700036bf40 | checks id 0x3636 against object flag bit 0 | I |
| 0x700036c0a0 | checks id 0x363a against object flag bit 0 | I |
| 0x700036c1f0 | dispatches type checks f_700036bf40 and f_700036c0a0 over +0xc038 | I |
| 0x700036c700 | large routine calling f_700036c1f0 and six helpers | I |
| 0x700036cda0 | float routine over the +0xc030 region | I |
| 0x700036d090 | guards on +0x4b0 then builds records via f_700036d2ec and f_700036d460 | I |
| 0x700036d2ec | allocates and zeroes a vector via MemAlign and memset | C |
| 0x700036d460 | fills vectors at +0xc078 using five helpers | I |
| 0x700036d5d0 | grows a vector: MemAlign then f_70003747d0 | C |
| 0x700036d6b0 | zeroes +0x8 and appends via f_700036d7f0 | I |
| 0x700036d7f0 | indexes 12-byte records at x1+x2*0xc | I |
| 0x700036ed40 | huge routine building lists when +0x4b0 is set | I |
| 0x700036f908 | reads vtable slot +0x60 then calls f_70003647f0 | I |
| 0x700036fb54 | largest routine, 2816 ops, six helper calls | I |
| 0x7000372660 | checks +0x8 == 0 and +0x10 nonzero | I |
| 0x70003726e0 | checks +0x8 == 0 and +0x10 nonzero | I |
| 0x7000372750 | checks +0x8 == 0 and +0x10 nonzero, returns 1 | I |
| 0x70003727e0 | big pre-tag routine with six helper calls | I |
| 0x7000373838 | checks state +0xbc == 8 and a value 7 | I |
| 0x700037388c | checks state +0xbc == 8 then tail f_70003738ec | I |
| 0x70003738ec | releases and frees the object stored at +0x8f0 | I |
| 0x70003739d0 | destructor clearing the +0x8f0 object with id 0x289 | I |
| 0x700037448c | resolves +0x6a8 then tail-calls f_7000364d78 | I |
| 0x70003744d0 | reads +0x148 sub-object, six helpers, then free | I |
| 0x70003746a0 | vector reserve via MemAlign and f_70003747d0 | C |
| 0x70003747e4 | checks id 0xc4 or 0x289 then clears +0x8f0 | I |
| 0x700037484c | swaps the pointer at +0x0 and frees the old object | I |
| 0x7000374900 | allocates with operator new from the +0x918 pool | I |
| 0x70003749c0 | array assignment using memmove | C |
| 0x7000374d64 | allocates a 0x10-byte node and tail f_7000374e18 | I |
| 0x7000374e1c | allocates a 0x10-byte object next to table +0xb28 | I |
| 0x7000375b90 | calls f_7000376160 then float helper f_7001442e18 | I |
| 0x7000375d40 | compares halfword LD16[x1] with x20 and branches | I |
| 0x7000375f10 | compares entries via four helpers, checks x25+2 vs x20 | I |
| 0x7000376160 | writes 0.898f and 32.0 at +0x74, tail f_700035c070 | I |
| 0x7000376440 | reads +0x130 object and switches on +0x4 == 2 | I |
| 0x7000376b70 | virtual call at vtable slot +0x60 on +0x130 object | I |
| 0x7000376bf4 | switch on message ids 0xfa, 0x13f, 0x154 then f_7000376cec | I |
| 0x7000376cec | reads word at object+0x700 then six helper calls | I |
| 0x7000377118 | resolves +0x6a8 then calls f_70013f82b8 and f_7001469d50 | I |
| 0x7000377f10 | calls f_70002179d0 on two members then compares a float with 2 | I |
| 0x7000378440 | creates the object held at +0x9f0 and tail-forwards to f_70005e6830 | C |
| 0x70003784e0 | releases the +0x9f0 object via f_70005e69d0 then operator delete | C |
| 0x7000378670 | reads +0x348 owner then the +0x5b0 field and calls f_7000376cec | I |
| 0x7000378780 | returns true when the +0x9f0 object has a non-empty +0x28 list | I |
| 0x70003787e0 | matches the +0x9f0 list against the +0x40 field, returns boolean | I |
| 0x7000378890 | clears the throw ring at +0x28 and stores 0x100 at +0x38 | I |
| 0x70003788b0 | runner timing update switching on x1-5 and calling f_7000377f10 | I |
| 0x7000378bc0 | reads state at +0x148 and tests its +0x8 field against zero | I |
| 0x7000378c30 | range-checks x0-0x14 against 0x51 then jump-table dispatches | I |
| 0x7000378c64 | copies a 0xa0-byte record then runs two catch update paths | C |
| 0x7000378f00 | runner catch state machine reading +0x148 and calling f_700029b5c8 | I |
| 0x7000379340 | large handler validating through f_700181a6bc and calling f_7001868fd4 | I |
| 0x700037b3ac | returns true when type +0xbc is 0x24 and subcode 4 | I |
| 0x700037b400 | returns true when type +0xbc is 0x24 and subcode 1 | I |
| 0x700037b460 | main runner/catcher state machine storing +0x80 and setting state 0x7a | I |
| 0x700037cea0 | looks up event 0xc364 via f_700143bf44 then applies it | I |
| 0x700037cf68 | queries f_700144cd84 then submits a 2,1 command to f_700146b1f8 | I |
| 0x700037d060 | checks field +0x80 against 0x3f and calls f_700146e074 | I |
| 0x700037d2e8 | computes an animation pose via f_7001467880 and f_700032a130 | I |
| 0x700037d5f0 | compares the object subcode +0xc with the manager +0x808 field | I |
| 0x700037d680 | queries event 0xc371 and the +0x98 object, calls f_70002eb00c | I |
| 0x700037d760 | indexes the bitmask at +0x80 then calls f_7000394980 | I |
| 0x700037d8a0 | reads flags +0xe0 and +0x21 then calls f_7000de94c0 | I |
| 0x700037da98 | guards +0x40 equal 2 then runs a long handler writing +0x28 | I |
| 0x700037f3d4 | throw handler switching on x1-0x18, calls f_70003841c4 and f_7000378c30 | I |
| 0x700037f5d0 | catcher state update selecting 0x60 or 0x13 then calls f_7000380234 | I |

</details>
<details>
<summary>0x7000380000 – 0x70003bffff · 306 functions</summary>

| Address | Role | Tag |
|---|---|---|
| 0x7000380234 | returns true when type +0xbc is 0x23 and subcode 0x1c | I |
| 0x7000380290 | tests subcode +0xc against the +0x9e8 manager and returns boolean | I |
| 0x70003802ec | returns true when subcode +0xc equals 2 | I |
| 0x7000380350 | returns true when subcode +0xc equals 3 | I |
| 0x70003803b4 | guards +0x40 equal 0 then range-checks via f_70001b0c6c | I |
| 0x700038048c | builds a catch decision using f_7000380720 and f_7000380784 | I |
| 0x70003806b8 | extracts the bit indexed by subcode +0xc from the +0x9e8 mask | I |
| 0x7000380720 | resolves through +0x148 and calls f_70013f843c | I |
| 0x7000380784 | computes catch trajectory floats via f_7001385acc and f_700135a3f4 | I |
| 0x7000380948 | bounds-checks +0x3000 against 0xff then calls f_7001466de4 | I |
| 0x7000380ae0 | sets vector -1.0f and builds the +0x2800 record, calls f_7001466f9c | I |
| 0x7000380f60 | runs six sub-updates then stores the result at +0x3000 | I |
| 0x7000381130 | advances the catch sub-state via f_7000381a00 and f_7000381b18 | I |
| 0x7000381370 | handles the +0x3008 flag path, writes ST8[x17+0x21] | I |
| 0x7000381490 | handles the +0x300a flag when +0x3000 is set | I |
| 0x7000381650 | handles the +0x300b flag when +0x3000 is set | I |
| 0x7000381810 | runs the +0x300c sub-step when its enable bit is set | I |
| 0x7000381a00 | sets a 1.0f vector for the +0x2800 record, writes +0x18 | I |
| 0x7000381b18 | reads the first member and calls f_7001465f90 and f_70003806b8 | I |
| 0x7000381db0 | top-level fielder catch/throw dispatcher calling f_700037f5d0 and f_700037f3d4 | I |
| 0x7000382ea0 | fills the object qwords with a 0x5 pack then compares with 0xc8 | I |
| 0x7000382fb4 | large predictive-catch handler calling f_7001466adc and f_70014669b0 | I |
| 0x7000383fa8 | computes a distance and returns 1 when it exceeds the threshold | I |
| 0x7000384120 | reads byte +0x2f and a 16-bit field, calls f_7001385abc | I |
| 0x70003841c4 | positions the throw target via f_70014421f0 and f_7001442a34 | I |
| 0x7000385320 | dispatches virtual slot +0x30 and calls f_7001469620 | I |
| 0x70003858d4 | interpolates values from the +0xb80 table using f_700055a810 | I |
| 0x70003861e0 | forwards to f_7001467fd0 then tail-calls f_700166bb54 with zero | I |
| 0x7000386214 | wraps f_70003862b0 and f_7000386640 around f_700140f098 | I |
| 0x70003862b0 | looks up animation 0xc361 and blends via f_7001444d10 | I |
| 0x70003878d0 | virtual dispatch through slot +0x60 then reads +0x9c | I |
| 0x7000387990 | returns true when field +0x8 equals 1 and +0x10 matches | I |
| 0x70003879f8 | selects catch animation 0xc361 and starts it with f_700143a720 | I |
| 0x70003883e0 | clears a struct with memset then runs effect handlers f_7001657330/f_700168940c | C |
| 0x7000388e10 | branches on +0x170 equal 5 then calls f_70000c2edc and f_700033a5f0 | I |
| 0x7000388f48 | hooked catch handler calling f_70000b6b10 and f_70003891b4 | I |
| 0x70003891b4 | computes a catch target from +0xc8 and +0x148 via f_700144d094 | I |
| 0x7000389650 | returns true when type +0xbc is 0x17 with matching subcode | I |
| 0x70003896b4 | feeds +0xa8 and +0xc0 into f_700038048c then f_700166bb54 | I |
| 0x7000389808 | writes +0xd0 and +0xd4 from the +0xc8 object via f_70013f8148 | I |
| 0x7000389c00 | tests a float against 100.0 and calls f_7000186918 and f_70013f8148 | I |
| 0x7000389da4 | entry handler calling f_7000378c64 and f_70003915c8 after f_70000b5c98 | I |
| 0x700038a4c0 | returns 1 when f_7000186bf8 yields 2, else probes f_7000d4b3e0 | I |
| 0x700038a540 | reads subcode +0xc against the +0x9e8 table and returns a bit | I |
| 0x700038a6e0 | runs effect calls then writes 0,1,2 at +0xd0 through +0xd8 | I |
| 0x700038b1d0 | returns true when type +0xbc is 0xa and subcode 7 | I |
| 0x700038b25c | early-out test on the +0x2b flag, returns 0 when unset | I |
| 0x700038b2e0 | handles types 0xd and 0x1b calling f_70013f7e24 and f_70000f1130 | I |
| 0x700038b490 | resolves +0xc0 then dispatches to f_700037b460 or f_7000381db0 | I |
| 0x700038cc0c | uses the +0x90 and +0xa8 objects, calls f_7001467c24 and f_7001689140 | I |
| 0x700038ce10 | checks mode +0x700 equal 3 then calls f_70001b0b68 and f_70000c4580 | I |
| 0x700038cff8 | combines f_700038b490 with the f_700038b25c and f_700038b2e0 tests | I |
| 0x700038d32c | drives effect calls f_7001688c78 and f_700168940c from +0xa8 | I |
| 0x700038d640 | guards on x3 then calls f_700135027c and f_7001667c80 | I |
| 0x700038dd24 | reads +0x80 and runs the catch sequence via f_700144343c and f_7001467520 | I |
| 0x700038f330 | sets a 1.0f value and calls f_70018c1360 | I |
| 0x700038f3f0 | maps the +0x400 element count to a slot and calls f_7000397e60 | I |
| 0x700038f440 | tail-calls f_700039b4a0 with a +0x400-derived index | I |
| 0x700038f470 | copies a record and calls f_70013f82b8 then f_7000378c64 | C |
| 0x700038f6f4 | reads the +0xc8 substructure at +0x1170 and calls f_70003896b4 | I |
| 0x700038f844 | calls the catch-ring updater f_700038e04c then f_700038f6f4 | I |
| 0x700038f9d0 | catch builder ending with a 0.35f constant and f_700038ce10 | I |
| 0x7000390530 | searches the +0x640 container for a matching element, returns boolean | I |
| 0x70003905b0 | unlinks an entry of the +0x640 list and decrements its count | I |
| 0x7000390710 | container membership test over +0x640 using the +0x808 pool | I |
| 0x7000390790 | unlinks an element from the +0x640 list and updates the count | I |
| 0x70003908f0 | queries f_70013576dc and f_7001350c68 with the x3&0xffff key | I |
| 0x7000390d84 | uses +0xc8 then calls f_70014258f0 and f_7000385a04 | I |
| 0x70003915c8 | checks canned catch f_7000379ea0 then dispatches catch work with memcpy | C |
| 0x7000391760 | returns true when type +0xbc is 0xe or 7 | I |
| 0x70003917c0 | catch executor storing x1 then calling f_7000378f00 and f_7000391abc | I |
| 0x7000391abc | resolves the +0xb0 owner then calls f_7000329d3c and f_700032a7e4 | I |
| 0x7000392130 | probes a player via f_700140f098 then tests the +0x10 bit | I |
| 0x70003922b0 | returns true when type +0xc0 is 0x46 and subcode 0xa | I |
| 0x7000392304 | returns true when type +0xc0 is in 0x19-0x1a and subcode 1 | I |
| 0x700039235c | initialises a small object with vtable +0x390 and count 1 | I |
| 0x7000392388 | installs the +0x390 vtable and tail-calls f_7000392fbc with 0x283 | I |
| 0x7000392604 | destructor calling f_7000392388 then releasing the object | C |
| 0x7000392630 | virtual dispatch through +0x60 then reads +0x9c and calls f_700143f114 | I |
| 0x7000392de4 | returns true when type +0xbc is 0x14 and subcode 7 | I |
| 0x7000392e50 | long branch handler calling f_70003915c8 and f_700140f098 | I |
| 0x70003935a8 | guards x1 and +0x20 then calls f_70001b0840 and f_70000c2d40 | I |
| 0x7000393ae0 | branches on types 8 and 0xa then tail-calls f_700144e980 | I |
| 0x7000393e20 | guards x0 then calls f_700143bf44 and f_70003948dc | I |
| 0x7000394370 | copies +0x34 into +0xd4 and calls f_700166f8f4 and f_700166ed40 | I |
| 0x7000394680 | reads the +0xb80 table and tail-dispatches slot +0x30 via f_700055a810 | I |
| 0x70003947b0 | copies the object and calls f_7001439ea4 then f_7000393e20 | C |
| 0x70003948dc | allocates id 0xd3 via f_70005e8834 then tail-calls f_7000394370 | I |
| 0x7000394930 | looks up 0xc371 through the +0x98 object then runs a long handler | I |
| 0x7000395ef0 | wraps f_70003967a0 with f_7001442e18 float conversions | I |
| 0x7000396120 | takes a 16-bit index from x1 and blends with f_7001442e18 | I |
| 0x70003963e0 | compares x26+2 with x20 after calling f_7000396120 and f_7000395ef0 | I |
| 0x70003967a0 | blend helper calling f_7000396120 then f_7001442e18 | I |
| 0x7000396960 | inserts into the +0x80 buffer using memmove to shift elements | C |
| 0x7000397780 | wraps the list insertion f_7000397d30 | I |
| 0x7000397920 | compares the +0x21 key bytes of two tree nodes | I |
| 0x7000397ab0 | splits an index range when the element count exceeds 5, calls f_7000397780 | I |
| 0x7000397d30 | tree insert/rebalance calling f_7000397920 and comparing the +0x40 child | I |
| 0x7000399e00 | tree rotation/rebalance called from f_700039b020, compares +0x40 | I |
| 0x700039a3d0 | tree restructure using the x1 and x3 nodes, compares +0x40 | I |
| 0x700039ab00 | tree rebalance helper chaining f_700039a3d0 and f_700039b020 | I |
| 0x700039b020 | tree insert fixing parent links and storing x21 at x23 | I |
| 0x700039c000 | blend wrapper around f_700039c550 and f_7001442e18 | I |
| 0x700039c180 | blends two samples via f_7001442e18 and compares their pointers | I |
| 0x700039c330 | blend chain calling f_700039c180 and f_700039c000 | I |
| 0x700039c550 | blend helper then tail-calls f_70000001d0 | I |
| 0x700039c920 | converts the +0x4 key into a 0.5 or -0.5 selection | I |
| 0x700039c964 | resets the +0x8 and +0x24 counters when +0x4 is set | I |
| 0x700039ca24 | indexes entry x1-1 and calls f_70018c1360 and f_70014aba7c | I |
| 0x700039ccd4 | measures a meter segment with f_7000ddf494 and stores key +0x24 | I |
| 0x700039ce24 | formats floats from +0xc and tail-calls f_70013f1050 | I |
| 0x700039cf6c | when the +0x4 flag is set calls f_7000239520 and f_7000238ef4 | I |
| 0x700039d130 | tests element x1-1's +0x40 float against zero | I |
| 0x700039d164 | tests +0x8 against an argument-selected mask, returns boolean | I |
| 0x700039d178 | tests the +0xc value against 0.5f, returns boolean | I |
| 0x700039d18c | reads the +0x1730 meter object and adds a float | I |
| 0x700039d214 | combines the +0xc value with the f_70000a7fa0 result | I |
| 0x700039d288 | builds a 0.0795f argument and tail-calls f_70013f1050 | I |
| 0x700039d2e4 | reads the +0x1730 meter and returns a float or zero | I |
| 0x700039d374 | reads a limit pair via f_700039d3fc and clamps with f_7000349ad8 | I |
| 0x700039d3fc | resolves the +0x40 record through f_70000b7c04 and f_700039d594 | I |
| 0x700039d520 | type test using the +0x9e8 table and the +0xc subcode | I |
| 0x700039d594 | returns early when +0x40 exceeds 5, else calls f_70013f9244 | I |
| 0x700039d710 | guards on x1 parity and calls f_700039d7f0 | I |
| 0x700039d7f0 | reads byte +0x18 and calls f_700039da90 | I |
| 0x700039d9d0 | resolves the +0x40 record via f_70000b7c04 then writes a 16-bit result | I |
| 0x700039e510 | blend wrapper calling f_700039ea10 and f_7001442e18 | I |
| 0x700039e670 | blends the x3 sample using f_7001442e18 | I |
| 0x700039e7e0 | blend chain testing x24+2 against x21 | I |
| 0x700039ea10 | blend helper calling f_700039e670 then reading x21 | I |
| 0x700039eb1c | constructs a 0x2170-byte object, clears fields, calls f_700039ebf0 | I |
| 0x700039ebf0 | memsets 0x1818 bytes at +0x70 and clears +0x20a8 | C |
| 0x700039eda0 | computes the ball trajectory via f_70013fb300, tests x28 equal 4 | I |
| 0x700039f0c0 | computes the target point and looks up animation 0xc371 | I |
| 0x700039f86c | builds throw data calling f_700165c67c and f_7001674100 | I |
| 0x70003a0370 | reads +0x148 and packs flags via f_70003488a8 then f_70003a13f0 | I |
| 0x70003a13f0 | parses a packed hit record at x1 and writes output field +0x48 | I |
| 0x70003a1570 | checks record kind +0x8 equal 6 then runs the catch path | I |
| 0x70003a1ca8 | dispatches on x2-1 in 0..3 to f_70003a1df8 and f_70003a2360 | I |
| 0x70003a1df8 | ball-in-flight update calling f_70003a0410 and f_7000184910 | I |
| 0x70003a2350 | forwards the first member to f_70003a2360 | I |
| 0x70003a3778 | interpolates between keys 0xf and 0x10 with an fma | I |
| 0x70003a37d4 | builds a bitmask from type +0xbc minus 0x16 and tests 0x400000 | I |
| 0x70003a388c | allocates 0x2170 bytes and constructs it with f_700039eb1c | C |
| 0x70003a38c0 | clears the owner slot and frees the object | C |
| 0x70003a38d8 | forwards the pointee to f_70003a1ca8 | I |
| 0x70003a38e0 | guards x2 then calls f_70003a1df8 and f_700039f398 | I |
| 0x70003a39f8 | forwards the pointee to f_700039fb90 | I |
| 0x70003a3a00 | resets a 0x20b0-byte block at +0x40 under the guard | C |
| 0x70003a3a44 | tail-calls f_70003a3c60 on the sub-object at +0x40 | I |
| 0x70003a3a50 | creates the +0xf20 singleton via f_70003a388c | C |
| 0x70003a3a98 | destroys the +0xf20 singleton then frees it | C |
| 0x70003a3ad4 | fills a debug shape from +0xc and +0x10 and calls f_70013f1200 | I |
| 0x70003a3c60 | large record builder calling f_700021fe20 and f_70003488a8 | I |
| 0x70003a4c40 | pending-catch handler clearing +0x321c and calling f_70003a49f4 | I |
| 0x70003a5d44 | main throw/catch dispatcher reading +0x3200 and calling f_70016703f0 | I |
| 0x70003a6680 | tests the +0x148 state for kind 0 and value 0x1c | I |
| 0x70003a67d4 | guards the +0x40 field of x2 then calls f_700135c714 | I |
| 0x70003a68e0 | checks +0x148 state kind 6 and calls f_700146d854 | I |
| 0x70003a6950 | wraps f_70003a4714 around f_70003a5d44, returns a flag | I |
| 0x70003a6a00 | calls f_70003a4714 and f_70003a5d44 then f_70003a4c40 | I |
| 0x70003a6aa0 | predicate wrapper calling f_70003a4714 and f_70003a5d44 | I |
| 0x70003a6ed0 | forwards through f_70003a4714 then calls f_70003a5040 | I |
| 0x70003a6f20 | runs f_70003a5040 then tests a float against 6.25 | I |
| 0x70003a794c | dispatches on code 0x288 or 0x41 to f_70016703f0 | I |
| 0x70003a79c0 | reads the +0x6a8 list and calls f_700021fe20 and f_70000ebcb0 | I |
| 0x70003a7a98 | chains f_70003a79c0 and f_70013f7280 then the f_70000be probes | I |
| 0x70003a7b98 | allocates from the thread-local pool and tail-calls f_70005e6830 | C |
| 0x70003a7ca4 | destroys the +0x3b8 listener with f_70005e69d0 then frees | C |
| 0x70003a7d8c | zeroes the counter at +0x0 under the f_700055a810 lock | I |
| 0x70003a7db8 | forwards the pointee to f_70003a7a98 | I |
| 0x70003a7de0 | guards +0x258 below 8 then calls f_7000d1eaf4 and f_700144b3c0 | I |
| 0x70003a7e80 | returns early when +0x258 is 0, else tail-calls f_70002ea660 | I |
| 0x70003a7f10 | checks f_70003a7e80 result then reads state word at +0x258 | I |
| 0x70003a8080 | returns constant 0 | I |
| 0x70003a8090 | tests state word +0x258 against 0xa, 0x1c and 0x1f values | I |
| 0x70003a80c0 | compares object+0x170 with 0x14 then runs large field update | I |
| 0x70003a8930 | null-checks x0 and +0x9c, tests byte +0xb against 9 | I |
| 0x70003a8998 | forwards selected halfword from +0x0 to f_7001356064 | I |
| 0x70003a89dc | forwards selected halfword and word to f_7001385acc | I |
| 0x70003a8a20 | requires +0x9c==1 and +0x10 bit clear, tails f_70003a8c10 | I |
| 0x70003a8c10 | large update calling f_7000d1eaf4 that compares a value with 4 | I |
| 0x70003a91e0 | maps state +0x258 range 0x25..0x28 to helper calls | I |
| 0x70003a92c4 | forwards field at +0x0/+0x10 to f_700143be4c | I |
| 0x70003a93b0 | calls f_7000d1e9c0 twice then reads +0x148 pointer | I |
| 0x70003a9420 | returns 1 when +0x148 comparison matches after two lookups | I |
| 0x70003a94f0 | validates two f_7000d1e9c0 lookups and +0x10, returns 0 | I |
| 0x70003a9570 | two lookups then dispatches one of three f_7001443a helpers | I |
| 0x70003a9600 | empty body, performs no operations | H |
| 0x70003a9610 | copies 12 bytes from object+0x760 then calls two helpers | I |
| 0x70003a96d0 | bails when state +0x258 exceeds 8, else calls three helpers | I |
| 0x70003a98b0 | returns object+0xc70 when state +0x258 is 8 or less | I |
| 0x70003a9990 | returns constant 0 | I |
| 0x70003a99a0 | returns 0.0f when state +0x258 exceeds 8 | I |
| 0x70003a9a60 | returns 1 when f_70013faa70 succeeds under state guard | I |
| 0x70003a9b00 | reads a vector field after guard and two helper calls | I |
| 0x70003a9bb0 | state-guarded routine calling f_7000d1eaf4 and five helpers | I |
| 0x70003a9e50 | tests +0x9c==6 and +0x10 bit clear | I |
| 0x70003a9eb0 | returns constant 0 | I |
| 0x70003a9ec0 | guarded read then calls f_7001665e08 and f_700166b51c | I |
| 0x70003a9fa0 | when state +0x258==1 calls f_70001b0bec and returns 1 | I |
| 0x70003aa020 | computes float from object+0xaf8 using subtract and multiply | I |
| 0x70003aa348 | vtable slot 11: computes powf(3.0, x) minus 1.0 | C |
| 0x70003aa37c | compares two float keys then returns a lookup flag | I |
| 0x70003aa3d8 | returns table entry at +0x230 with stride 0x570 for id 1 | I |
| 0x70003aa40c | classifies id at +0x4 in 3..8 then calls f_7000d1e244 | I |
| 0x70003aa494 | writes the id at +0x4 masked with 0x3f through x2 | I |
| 0x70003aa4d4 | when id +0x4==4 clears stack slot and reads +0xcc0 | I |
| 0x70003aa554 | returns 3-bit field from +0x6 for ids 3 to 8 | I |
| 0x70003aa590 | normalises id at +0x4 then dispatches among five helpers | I |
| 0x70003aaa30 | wraps f_70003aa590 with a zeroed stack argument | I |
| 0x70003aaa54 | copies 8-byte descriptor fields at +0x0, +0x4, +0x6 | I |
| 0x70003aaa70 | writes tag 3 and packs three flags into +0x6 | I |
| 0x70003aaa88 | writes tag 8 and initialises floats 0,1,2 at +0xc80 | I |
| 0x70003aaaa8 | initialises descriptor at +0xc70 and clears tag at x0+0x4 | I |
| 0x70003aab34 | zeroes header then constructs sub-object at +0xc | I |
| 0x70003aac20 | memcpy 0x450 bytes and rewrites masked flag at +0x38 | C |
| 0x70003aac60 | writes float 0.199 at +0x38 and constructs at +0xc | I |
| 0x70003aaccc | switches on +0x8: tail f_70003488e0 or writes four fields | I |
| 0x70003aae44 | allocates 0x37850-byte object, sets vtable +0xb98, calls f_70003ab228 | C |
| 0x70003aae8c | deletes object at +0xd70 through its vtable and clears pointer | I |
| 0x70003aaec4 | forwards object at +0xd70 plus 8 to f_70003abb00 | I |
| 0x70003aaed8 | forwards object at +0xd70 plus 8 to f_70003acc60 | I |
| 0x70003aaeec | forwards object at +0xd70 plus 8 to f_70003ad170 | I |
| 0x70003aaf00 | forwards object at +0xd70 plus 8 to f_70003ad340 | I |
| 0x70003aaf14 | forwards the +0xab0 object plus 8 to f_70003ad91c | I |
| 0x70003aaf3c | returns 0 for index -1, else calls f_7000d1ebb0 swapped | I |
| 0x70003aaf78 | reads +0xab0, copies descriptor, writes word at +0x26f4c | I |
| 0x70003ab034 | forwards object at +0xd70 plus 8 to f_70003aec90 | I |
| 0x70003ab048 | sets vtable +0xb98 then tails destructor f_70003ab788 | I |
| 0x70003ab058 | destructor: sets vtable, calls f_70003ab788 then frees | C |
| 0x70003ab088 | constructs sub-objects at +8 and writes field +0x40 | I |
| 0x70003ab0f4 | sets vtable +0xba8 and updates when +0x458 set | I |
| 0x70003ab11c | decodes id and flag from +0x0 then calls five helpers | I |
| 0x70003ab204 | destructor: calls f_70003ab0f4 then frees | C |
| 0x70003ab228 | constructor zeroing the +0x26000 region and building subsystems | I |
| 0x70003ab788 | destructor clearing vtable, freeing and calling f_70003aeef8 | C |
| 0x70003abadc | deleting destructor: calls f_70003ab788 then frees | C |
| 0x70003abb00 | large init: memset then builds sub-objects via f_70003b12a8 | C |
| 0x70003acba0 | queries +0x1d0 through f_70003ba9e4 and returns low bit | I |
| 0x70003acc10 | passes a stack out-param to f_70003ba9e4 on +0x1d0 | I |
| 0x70003acc60 | builds objects through f_70003acde0 and f_70003af2b0 | I |
| 0x70003acde0 | constructs sub-objects, branching on the id at +0x0 | I |
| 0x70003ad170 | memset clear then releases handles through f_70005e69d0 | C |
| 0x70003ad340 | copies and rebuilds a descriptor list calling f_70003ad6fc | C |
| 0x70003ad6fc | guarded update calling f_70003aa590 and three f_700137d helpers | I |
| 0x70003ad91c | initialises from x1 then calls f_70003b1cc0 | I |
| 0x70003ad9f0 | event handler comparing x0-0x3c and rebuilding via f_70003acc60 | I |
| 0x70003add90 | large builder calling f_70003b1374 and constructors | I |
| 0x70003aec90 | releases the slot at +0x26f44 via f_70003b0960 and clears it | I |
| 0x70003aed30 | compares descriptors at +8 and returns low flag bit | I |
| 0x70003aee08 | initialises handles and 0.199 floats inside a descriptor | I |
| 0x70003aeefc | copies descriptor, calls f_700135fec0 and f_700136f790 | C |
| 0x70003af038 | memset 0x1000 bytes at +0x50 and zero the header | C |
| 0x70003af080 | clears 0x1000 bytes then rebuilds via f_70003af1a0 | C |
| 0x70003af1a0 | walks a source list calling f_7001878d7c and f_7001878d84 | I |
| 0x70003af2b0 | builds a record then tails f_70003af4d0 | I |
| 0x70003af4d0 | large builder with memset that returns 1 | C |
| 0x70003afa50 | calls f_7000568d60 and accumulates into a vector | I |
| 0x70003afc30 | copies descriptors and calls f_70003afe44 | C |
| 0x70003afe44 | reads descriptor at +8 and calls f_70003b09e0 | I |
| 0x70003aff80 | big dispatcher over helpers f_70003aaa54, f_70003aaa70, f_70003aa590 | I |
| 0x70003b0664 | guards on +0x170==0x14 then calls f_70003aa40c | I |
| 0x70003b07c0 | checks the +0x12 flag then copies a descriptor | I |
| 0x70003b0960 | reads two words from an 8-byte-stride table at index x1 | I |
| 0x70003b09e0 | computes an angle with acosf from a normalised dot product | C |
| 0x70003b0b30 | guarded dispatch to f_70003b0c30 on a flag bit | I |
| 0x70003b0c30 | resolves table at +0x230 and builds via f_70002803f0 | I |
| 0x70003b12a8 | tests +0x8==0x17 then memcpy and virtual tail dispatch | C |
| 0x70003b1334 | maps ids 0xe1..0xfb, 0x45 and 0x247 to a bit mask | I |
| 0x70003b1374 | large event builder calling f_70003b1800 and f_70003aab2c | I |
| 0x70003b1800 | builds a sub-record and calls f_70003aa3d8 | I |
| 0x70003b19d0 | switch on +0x8==5 while building a record | I |
| 0x70003b1cc0 | validates through f_70003b1f50 then builds the record | I |
| 0x70003b1f50 | tests state +0x258 in 0x25..0x28 and inverts the result | I |
| 0x70003b2090 | checks flags at +0xc and +0x38, calls f_70003b2140, stores +0x8 | I |
| 0x70003b2140 | large record builder driving f_70003aa3c8 and f_700165b6d8 | I |
| 0x70003b28a4 | writes floats 0.199 and 0.1 into a record | I |
| 0x70003b2be0 | tests a condition and reports it at 0xc36b:0x2cc | I |
| 0x70003b2c4c | vtable slot 8: reads +0x130/+0x148, calls acosf and f_70003b2d80 | I |
| 0x70003b2d80 | guarded builder using f_70003aa590 and f_7001664f40 | I |
| 0x70003b3580 | tests the +0x10 bit and virtual field +0xc against 0x37 | I |
| 0x70003b35ec | large routine after the same +0x10 and 0x37 tests | I |
| 0x70003b45f8 | classifies the id at +0x4 then calls f_70003b6160 | I |
| 0x70003b6160 | guarded build path over f_70003aab2c and f_70003bae18 | I |
| 0x70003b65e4 | reads +0x148, passes stack out-params, calls f_70003b2d80 | I |
| 0x70003b9490 | drives six f_700146xxxx helpers in sequence | I |
| 0x70003ba9e4 | copies a descriptor from +0x10 then classifies its id | I |
| 0x70003bac38 | queries three getters, builds an object, then frees it | C |
| 0x70003bae18 | indexes the table at +0x9e8 by the +0x10 field | I |
| 0x70003baf0c | zeroes eight fields then tails f_70003baf6c | I |
| 0x70003baf6c | registers ids 0x41/0x59 via f_70005e6830, tails f_70003bb2b0 | I |
| 0x70003bb2b0 | unregisters ids 0x41, 0x59 and 0x2a3 | I |
| 0x70003bb54c | zeroes the header, calls f_70003bb580 then tails f_7000413844 | I |
| 0x70003bb580 | query-type dispatch: calls f_7001824b74(0x13) then a virtual callback | I |
| 0x70003bb770 | large state-machine step writing flag +0xd8 | I |
| 0x70003be898 | large routine calling three getters then f_700183ac6c | I |
| 0x70003beb2c | gathers token progress through f_700044xxxx helpers into an event | I |
| 0x70003bec78 | guards on x3<=0x3b then queues an event via f_700042fb14 | I |
| 0x70003bedec | prepares four arguments for f_70003bec78 | I |
| 0x70003bf1e0 | builds an event with f_7000203b5c then calls f_70003bec78 | I |
| 0x70003bf420 | builds an event with f_7000203b7c then calls f_70003bec78 | I |
| 0x70003bf550 | checks two predicates then posts via f_70005e6b40 | I |
| 0x70003bf5dc | normalises float +0x624 by the count at +0x628 | I |
| 0x70003bfb00 | decodes a 2-bit type from bits of x1+0x21 into +0x20 | I |
| 0x70003bfc10 | large routine: getters then f_70002e2348 | I |

</details>
<details>
<summary>0x70003c0000 – 0x70003fffff · 652 functions</summary>

| Address | Role | Tag |
|---|---|---|
| 0x70003c03a4 | computes flag word at +0xcc then calls f_70006b3748 | I |
| 0x70003c05b4 | builds audio call arguments from getters with f_700166a51c | I |
| 0x70003c07b0 | returns the 0x104-stride array element at +0xf4 for index below 5 | I |
| 0x70003c07d0 | clears the 0x104-stride entry at +0x1f4 via memset | C |
| 0x70003c08d0 | memset 0x320 bytes at +0x5d88 then a big rebuild | C |
| 0x70003c137c | memset 0x5cf8 bytes at +0x4 then calls f_70003c0920 | C |
| 0x70003c13c4 | large handler over the +0x4010 region calling f_70003c28c0 | I |
| 0x70003c23f0 | indexes 0xd48-stride records and updates one | I |
| 0x70003c28c0 | per-record setup with memset over the 0xd48-stride array | C |
| 0x70003c39ec | returns this plus 0x5d40 | I |
| 0x70003c3a00 | per-record update for record index up to 6 | I |
| 0x70003c3e80 | registers event ids 0x60 and 0x2a2 | I |
| 0x70003c3fdc | unregisters event ids 0x60 and 0x2a2 | I |
| 0x70003c4100 | checks a global then raises the f_7001868870 event | I |
| 0x70003c4228 | runs f_70000bb658 then f_70003c4100 | I |
| 0x70003c4254 | registers id 0x21a and continues into f_70000e3894/f_70003c4b18 | I |
| 0x70003c4b18 | unregisters ids 0x21a and 0x20e | I |
| 0x70003c4b54 | registers ids 0x17d and 0x121 then a long body | I |
| 0x70003c5420 | unregisters ids 0x17d and 0x121 then a long body | I |
| 0x70003c5aec | registers ids 0x220/0x213 and stores a count at +0x34 | I |
| 0x70003c5bb8 | accumulates float +0x3b4 into +0x30 | I |
| 0x70003c5ec0 | unregisters ids 0x220, 0x213 and 0xfa | I |
| 0x70003c5f3c | lazily allocates and constructs the object at +0xdb0 | C |
| 0x70003c5f84 | destroys and frees the object at +0xdb0 | C |
| 0x70003c5fc0 | returns positive float +0x30 of the object at +0xdb0 | I |
| 0x70003c5ff0 | copies the non-negative +0x10 field of the +0xdb0 object | I |
| 0x70003c603c | copies the non-negative +0xc field of the +0xdb0 object | I |
| 0x70003c6070 | returns the +0x34 float or resets it to -1 | I |
| 0x70003c60f0 | iterates an object list calling five f_7000348 helpers | I |
| 0x70003c64e0 | handles opcodes x0>=0xc using the table at +0x6b8 | I |
| 0x70003c65e8 | releases the buffer at +0x8 through f_70005b30e0 | C |
| 0x70003c6620 | computes vector differences of x0, x1, x2 and tests the sign | I |
| 0x70003c6850 | initialises quad fields at +0x120 with -1.0 and state 2 | I |
| 0x70003c6920 | resets fields, writes 1.0 at +0x9c and state 2 | I |
| 0x70003c69d0 | resets a node then calls f_70003cbfd0, f_70003c6dc0, f_70003c6e20 | I |
| 0x70003c6d40 | walks the node list at +0x8 calling f_70003c6dc0 | I |
| 0x70003c6dc0 | stores x1 at +0x28 and resets the list when +0x38 set | I |
| 0x70003c6e20 | tests +0x28 non-zero with state +0x0 equal to 2 | I |
| 0x70003c6e94 | returns 10000 when +0xb8 unset, else the +0x28 lookup | I |
| 0x70003c6ed0 | returns the node id from +0x28 unless state is 2 | I |
| 0x70003c6ef4 | updates the effect node at +0xe0 via f_70003c7164 and f_70003c73d4 | I |
| 0x70003c70ec | reports true when +0xb8 is zero, exposing the +0x94 float | I |
| 0x70003c7104 | combines +0xc4 and +0xc8 state tests into one flag | I |
| 0x70003c7128 | virtual dispatch through the +0x38 node vtable slot +0x50 | I |
| 0x70003c7164 | long float computation over the node with no callees | I |
| 0x70003c73d4 | drives sub-updates on +0xe0 then a virtual tail call | I |
| 0x70003c7504 | returns field +0x8 with 0.25f default | I |
| 0x70003c7570 | returns field +0xc with 0.25f default | I |
| 0x70003c75dc | returns +0x4c or +0x50 from the nested +0x28 node state | I |
| 0x70003c7664 | fma of +0xbc and +0xa0 gated by a flag | I |
| 0x70003c76b0 | tests +0xbc against a scaled constant | I |
| 0x70003c76f0 | reads +0xb8 and +0x94 and returns a float pair | I |
| 0x70003c77b4 | resets +0xc0, +0xbc, +0xa0 from +0xc4/+0xc8 state | I |
| 0x70003c7810 | copies 32 bytes of x1 into +0x48..+0x60 then f_70003c7a38 | I |
| 0x70003c7a38 | long float update ending in f_70003c7f40 | I |
| 0x70003c7f40 | effects update calling f_70003cc63c | I |
| 0x70003c8588 | builds a node then calls f_70003c90c0 | I |
| 0x70003c8948 | guarded update storing a value at +0x54 | I |
| 0x70003c8adc | guarded update over the x1 record | I |
| 0x70003c8cb0 | iterates with f_70013a9440 and f_70013acf20 | I |
| 0x70003c90c0 | computes 1-ratio and writes normalised fields +0x28, +0x2c | I |
| 0x70003c91d0 | top-level curve setup calling f_70003c9600 | I |
| 0x70003c9600 | large routine: memcpy plus atan2f angle computation | C |
| 0x70003ca180 | evaluates a curve node via f_70003cb7d4 | I |
| 0x70003ca3e0 | evaluates a curve node then f_70003c6620 | I |
| 0x70003ca6e0 | searches the list of entries at +0x20 for a match | I |
| 0x70003ca780 | initialises outputs to 100000.0f and 0, then scans entries | I |
| 0x70003ca898 | returns pointer to member at offset 0xcc | I |
| 0x70003ca8a0 | tests sound pointer +0x40 and value +0xd8 against 3 | I |
| 0x70003ca904 | returns 16-bit field at +0x30 behind pointer +0x40 | I |
| 0x70003ca940 | scans count +0x18 array +0x20, writes 16-bit fields | I |
| 0x70003ca9c4 | forwards pointer at +0x30 to f_70003cc040 | I |
| 0x70003ca9e0 | iterates (+0x8 shr 3) entries calling f_70003cabc0 | I |
| 0x70003cabc0 | large per-entry update calling hooks f_70013f01b0 and f_70013f0190 | I |
| 0x70003cb100 | loops count +0x18 over array +0x30 via f_70003cbc28 | I |
| 0x70003cb270 | dispatches on state +0x0, calls f_70003cb100 | I |
| 0x70003cb390 | computes vector math from x1 floats, sets state 4 | I |
| 0x70003cb7d4 | builds float quad from x1 and pointer +0x8 | I |
| 0x70003cb94c | tests float at +0x14, returns 0 to 2 | I |
| 0x70003cb984 | empty body, returns immediately | H |
| 0x70003cb990 | calls f_70003cbc1c for index +0x18, caches pointer at +0x18 | I |
| 0x70003cbbf8 | picks table 2 or 3 by flags, returns element x1 | I |
| 0x70003cbc28 | returns element x1 of pointer array at +0x40 | I |
| 0x70003cbc40 | validates +0x28 flag then compares entries via f_70003cb94c | I |
| 0x70003cbe30 | advances cursor at +0x10 and dispatches through f_70003cb270 | I |
| 0x70003cbfd0 | copies 0x400 bytes then runs f_70003cbe30 and f_70003cbc40 | I |
| 0x70003cc040 | clamps requested count against field +0x28 | I |
| 0x70003cc090 | resets iterator and zeroes fields +0x0 to +0x18 | I |
| 0x70003cc228 | frees buffer at +0x0 through f_70003ce234 then free | I |
| 0x70003cc290 | returns sizes 0x18/0x14/0x100 when bit 14 set | I |
| 0x70003cc314 | skips record: x0 += 0x20 plus length from +0x8 | I |
| 0x70003cc390 | claims slot tagged 0xaa at +0x18 via f_70003ce900 | I |
| 0x70003cc4fc | appends to 0x18-stride array at +0x28 via f_70003ce900 | I |
| 0x70003cc550 | validates header +0x4 <= 0x80, reads 16-bit +0xc | I |
| 0x70003cc5e0 | checks index x1 against record +0x10 when arg is not 5 | I |
| 0x70003cc63c | returns slot x1 mod count from array +0x20, 0x18 stride | I |
| 0x70003cc660 | returns bit 5 of byte +0x9 behind record +0x10 | I |
| 0x70003cc6c0 | clears byte +0x18 and stores pointer delta at +0x10 | I |
| 0x70003cc738 | packs two floats from x1 with sign bit into x2 | I |
| 0x70003cc824 | converts float at x0+0xc to 15-bit int at x1+0x6 | I |
| 0x70003cc8d0 | derives two outputs from bit 20 of +0x8 using 1/60 | I |
| 0x70003cc914 | returns 1 or 2 from bit 4 of byte +0xa | I |
| 0x70003cc93c | voice parameter dispatch to f_70003ccc18, f_70003cd010, f_70003cd3b0 | I |
| 0x70003ccc18 | distance and gain computation using sqrtf | I |
| 0x70003cd010 | distance based parameters with sqrtf and global +0x3d8 | I |
| 0x70003cd3b0 | decodes flag 0x80000 branch returning 1 | I |
| 0x70003cd5c4 | unpacks three 12-bit fields into floats at x1 | I |
| 0x70003cd608 | multiplies two float pairs and stores float3 at x0 | I |
| 0x70003cd6c0 | decodes flag 0x80000 branch, returns 1 | I |
| 0x70003cd8c8 | checks flag bits 0x80000 and 13, zeroes output x4 | I |
| 0x70003cdab8 | copies 12 bytes at +0x14 and +0x1c to x1 | I |
| 0x70003cdacc | calls f_70003cc93c with flag 1, stores result | I |
| 0x70003cdb10 | conditionally clears 0x828-byte state block with memset | I |
| 0x70003cde84 | handles entries with flag bit 13 or 0x80000 set | I |
| 0x70003ce238 | frees buffer at +0x20 | I |
| 0x70003ce248 | replaces buffer +0x20 with operator new[] of x1 | I |
| 0x70003ce290 | linear search of 0x18-stride array +0x20, returns 0xff | I |
| 0x70003ce320 | lookup entry by index in 0x18-stride array at +0x20 | I |
| 0x70003ce390 | reassigns array +0x20 and count +0x18 | I |
| 0x70003ce448 | tests whether masked value equals 6 or 8 | I |
| 0x70003ce470 | maps values 6 to 8 through table +0x6ec, 9 becomes 8 | I |
| 0x70003ce4a0 | dispatches on state +0x0 == 3, calls f_70003cc390 | I |
| 0x70003ce568 | lazy singleton init guarded by __cxa_guard_acquire, reads +0xc80 | I |
| 0x70003ce690 | lazy singleton init also requiring x3 >= 1 | I |
| 0x70003ce7a0 | sets capacity +0x104, buffer +0x108 and count +0x100 | I |
| 0x70003ce7f8 | bounds-checked element x1 of array +0x108 with tag bit | I |
| 0x70003ce830 | returns 32-bit element x1 of array at +0x108 | I |
| 0x70003ce860 | scans 0x5000 bytes in steps of 4 for 0xaaff marker | I |
| 0x70003ce8b0 | compares 16-bit +0xa and walks 0x20-stride records | I |
| 0x70003cef60 | ordered comparison of 32-bit keys at +0x0 for insert | I |
| 0x70003cf240 | node insert helper reading count header at -0x18 | I |
| 0x70003cf510 | stores a 16-byte key pair at x8 | I |
| 0x70003cf790 | rebalances range x0..x1, element count x1-x0 over 8 | I |
| 0x70003cfac0 | compares nodes by key and calls f_70003cef60 | I |
| 0x70003cfc70 | recursive node compare and rebalance wrapper | I |
| 0x70003cfea0 | binary search over node array calling f_70003d0160 and f_70003d03a0 | I |
| 0x70003d0160 | binary-search step computing midpoint between x0 and x3 | I |
| 0x70003d03a0 | binary-search step with 0x18-stride elements | I |
| 0x70003d04e8 | unpacks three 12-bit fields from x1 into floats | I |
| 0x70003d0578 | unpacks 16-bit fields and normalises with sqrtf | I |
| 0x70003d0694 | unpacks three 21-bit fields, normalises with sqrtf | I |
| 0x70003d07cc | zeroes 0x30-byte struct then copies key at +0x30 | I |
| 0x70003d0808 | converts three 16-bit shorts at x1 into scaled floats | I |
| 0x70003d0838 | constructs music object, naming it via f_70003e2400 and f_70003d4110 | C |
| 0x70003d0924 | looks up object then calls f_70003e1fd8 and f_70005e6830 | I |
| 0x70003d0f34 | manual stop path moving fade state to WAITIN | C |
| 0x70003d0fe4 | stops pending manual sounds in a loop until none | C |
| 0x70003d1460 | reads 16-bit count at +0x528 and calls f_70003d4960 | I |
| 0x70003d1578 | copies byte +0x5 into +0x2c then continues into f_70003d2734 | I |
| 0x70003d180c | opens Audio bank by name and sets state 3 | C |
| 0x70003d1974 | stops sound when request byte +0x1 set and state 3 | C |
| 0x70003d1ae8 | conditional fade or stop from request bytes +0x0 and +0x11 | I |
| 0x70003d1bd0 | sends 0x111 request struct through f_70005e6b40 | I |
| 0x70003d1c3c | copies byte at x1 to x2+0x1b | I |
| 0x70003d1c48 | handles fade request value 2 by moving to WAITIN | C |
| 0x70003d1e3c | checks command 0x25c and tail-calls f_70003de84c | I |
| 0x70003d1e88 | checks command 0x25a and tail-calls f_70003e97f4 | I |
| 0x70003d1f24 | handles command 0x298 with flag 1 by issuing stop | C |
| 0x70003d2054 | handles state 4 with request bytes via f_70003d94e0 | I |
| 0x70003d22b0 | fade wrapper calling f_70003df4b8 with zeroed vector | I |
| 0x70003d23a4 | queries f_7001824b74 result against 8 and returns match | I |
| 0x70003d24a0 | reserves voice slot: calls f_70000a7fa0 and stores count+1 | I |
| 0x70003d25c8 | plays marker when enabled flag +0xe set | I |
| 0x70003d2734 | sets duration +0x2c and restarts playback via f_70003d4c90 | I |
| 0x70003d2820 | starts a stream, storing voice slot and count | I |
| 0x70003d29c4 | sets flag +0x30 and tail-calls f_70003d2a48 with 1 | I |
| 0x70003d2a48 | guarded dispatch calling f_70018450e8 when x2 non-zero | I |
| 0x70003d2c84 | tests state at +0x8 for range 1-4 or 7 | I |
| 0x70003d32e4 | reads global +0xf28 then calls f_70003d2734 | I |
| 0x70003d3334 | gets handle via f_70003de770 then tail-calls f_70003e97f4 | I |
| 0x70003d33a0 | clears flag +0x30 and stops with 0x78/2 parameters | I |
| 0x70003d33e0 | clamps index x1 to 1 and issues stop | C |
| 0x70003d3494 | sets byte flag at x1 and returns 0 | I |
| 0x70003d379c | reads bit 0 of object at +0x728, calls f_7000d1f9b0 | I |
| 0x70003d3800 | parses a SCRIPT string to start a jukebox song | C |
| 0x70003d3be8 | stores computed pointer +0x4f8 into fields +0x28 and +0x30 | I |
| 0x70003d3d1c | destructor: calls f_70003d4138 then frees | I |
| 0x70003d3d90 | walks list from +0x0 following +0x10 links | I |
| 0x70003d3e5c | compares 64-bit fields +0x8 and +0x0, returns 1 on mismatch | I |
| 0x70003d3f30 | iterates list at +0x0 clearing entries | I |
| 0x70003d4044 | fills callback fields +0x98/+0xb8 then tail-calls f_7000df0950 | I |
| 0x70003d4238 | resets stream state and copies name with strncpy | I |
| 0x70003d4360 | seeds srand from time and draws random values | I |
| 0x70003d4960 | reads 16-bit count at +0x528 and table at +0x5c8 | I |
| 0x70003d4a00 | indexes table +0x5c8, clamping negative x0 to 0 | I |
| 0x70003d4b64 | clears four 0x80-byte string slots then strncpy one | I |
| 0x70003d4bd0 | destructor calling f_70003d4bcc then free | I |
| 0x70003d4bf4 | resets jukebox state, sets +0x220/+0x224 to 1 | I |
| 0x70003d4c54 | destructor plus float division tail call | I |
| 0x70003d4cd0 | converts integer x1 to float and tail-calls f_7001aa24c0 | I |
| 0x70003d4d00 | constructs from global +0x658, calls f_70003dd570 and f_70003d92d4 | I |
| 0x70003d4e8c | sets pointer +0xa38 and tail-calls f_70003dd57c | I |
| 0x70003d4eb0 | forwards four arguments to f_70003d92d4 | I |
| 0x70003d5020 | validates an S-tagged aligned marker then calls f_70003d53f0 | I |
| 0x70003d53f0 | clamps type x1 to 3 and registers via f_70003d5740 | I |
| 0x70003d559c | resets voice +0x58 and dispatches virtual slot +0x58 | I |
| 0x70003d5740 | registers handler state when x3 non-zero | H |
| 0x70003d5970 | looks up per-channel slot +0x280 then tail-calls f_70003d53f0 | I |
| 0x70003d5a00 | computes size from flags at +0xc and count at +0x20c | I |
| 0x70003d5aa0 | writes SKSV magic and serialises the block | I |
| 0x70003d5ea0 | parses an S-prefixed save block via f_70003d53f0 | I |
| 0x70003d6244 | returns 32-bit slot x1 bounded by count +0x204 | I |
| 0x70003d6264 | checks active handle +0x218 and forwards to f_70003d63c8 | I |
| 0x70003d63c8 | resolves record by +0x24 key, writes kind 0x10 | I |
| 0x70003d65a0 | checks single entry +0x218 and nibble at +0x5 | I |
| 0x70003d6630 | reads slot +0x58 and pointer +0x18 for index x1 | I |
| 0x70003d6740 | builds entry list from f_70003d63c8 and f_70003d6ab8 | I |
| 0x70003d6ab8 | fills entry from +0x228/+0x210 with kind byte +0x1a | I |
| 0x70003d6c48 | stack-argument wrapper around f_70003d6740 | I |
| 0x70003d6ca0 | large music marker loader calling f_70003d7410 | I |
| 0x70003d7410 | music scheduler calling f_70003d9a90, f_70003da9d0, f_70003d9920 | I |
| 0x70003d83f8 | vtable getter: index x1 into table +0x18 bounded by +0x204 | I |
| 0x70003d8450 | vtable update handling signed request when +0x238 set | I |
| 0x70003d85c0 | vtable slot 3 delegating to f_70003d8bb0 | I |
| 0x70003d8bb0 | invokes virtual slot +0x60 and stores result | I |
| 0x70003d8e38 | unpacks x2 into count and pointer, tail f_70003d8e60 | I |
| 0x70003d8e60 | loads music data via f_70003d7410 and advances index +0x4 | I |
| 0x70003d92cc | returns zero | I |
| 0x70003d92d4 | resets voice record, -1 handles at +0x104 and +0x170 | I |
| 0x70003d9400 | clears 32 records of 12 bytes spanning 0x180 | I |
| 0x70003d9440 | resets counter +0x290 and compares record count +0x8 | I |
| 0x70003d9484 | adds x1 to counter at +0x290 | I |
| 0x70003d9494 | clears eight 64-bit counters at +0x298 to +0x310 | I |
| 0x70003d94e0 | checks voice count slot +0x58, clears when empty | I |
| 0x70003d95f0 | per-index event update reading table +0x18 and callback x2 | I |
| 0x70003d9920 | virtual call at +0x60 then f_70003dd588 | I |
| 0x70003d9a90 | schedules entries and rebuilds sorted list via f_70003da9d0 | I |
| 0x70003da9d0 | rebuilds selection: sorts via f_70003dae50, fills f_70003db060 | I |
| 0x70003dae50 | sorts entries with qsort then copies them | I |
| 0x70003db060 | fills entry table and compares fields +0x4 | I |
| 0x70003dba80 | qsort element helper: builds and copies entries | I |
| 0x70003dd414 | random 16-bit retry then sets flag +0x318 | I |
| 0x70003dd468 | vtable slot 6 formats a string with vsprintf | I |
| 0x70003dd4e4 | formats with vsprintf then clears a 12-byte result | I |
| 0x70003dd588 | finds slot matching key x1, returns 0x1f or -1 | I |
| 0x70003dd808 | initialises 0x400 sizes and memsets 0x110 at +0x3c | I |
| 0x70003dd850 | constructs via f_70003d4d00, clears +0x31c and +0x320 | I |
| 0x70003dd8a0 | allocates 0x4f0-stride slot and calls f_70003d4eb0 | I |
| 0x70003dda38 | compares request id with handle +0x428 and count +0x430 | I |
| 0x70003ddddc | bounds-checked voice lookup at handle +0x428 and count +0x430 | I |
| 0x70003de744 | returns voice field +0x4c4 at 0x4f0 stride | I |
| 0x70003de770 | returns voice field +0x4cc at 0x4f0 stride | I |
| 0x70003de79c | writes voice field +0x4c8 at 0x4f0 stride | I |
| 0x70003de7c0 | copies 0xff-byte name to +0x320 and terminates it | I |
| 0x70003de804 | validates handle then tail-calls f_70003e18c4 | I |
| 0x70003de84c | validates handle then calls f_70003e08a0 | I |
| 0x70003de8c8 | validates handle then calls f_70003e08a8 | I |
| 0x70003df608 | constructs via f_70003dd850 and points +0x0 at vtable+0x10 | I |
| 0x70003df650 | loads the smrk marker resource, then voices via f_70003d556c | C |
| 0x70003dfc0c | clears slot entry then tail-calls f_70003dda38 | I |
| 0x70003dfc84 | verifies SM magic bytes and stores record at +0x440 | C |
| 0x70003dfd00 | sets up +0x448 sub-object via f_70003ddaf0 and f_70003dfe20 | I |
| 0x70003dfe20 | resets sub-object at +0xdc0 through four helpers | I |
| 0x70003dfee4 | returns clamped lookup from +0x438 and +0x428 | I |
| 0x70003dff38 | returns 32-bit field +0x330 from record at +0x428 | I |
| 0x70003dffac | resolves handle and enables flags +0x32c and +0x33c | I |
| 0x70003e0608 | hashes x0 with 1000-stride and stores handle at +0x330 | I |
| 0x70003e0634 | hashes x0 then bumps slot counter +0x328 capped at 23 | I |
| 0x70003e06d0 | guarded lookup at +0x6d0 with two helper calls | I |
| 0x70003e0780 | guarded sub-object update ending in two SCREAM tail calls | I |
| 0x70003e08bc | wraps f_7001b32a60 with a zeroed local int | I |
| 0x70003e0914 | calls f_7001aa2c90 then dispatches a virtual tail | I |
| 0x70003e18c4 | fills SCREAM event struct then calls f_7001aa32a0 | I |
| 0x70003e19c4 | wrapper around f_7001b32ce0 with zeroed local | I |
| 0x70003e1a0c | wrapper calling f_7001b32600 with zeroed argument | I |
| 0x70003e1a60 | wrapper calling f_7001b32740 with zeroed argument | I |
| 0x70003e1ab4 | returns zero | I |
| 0x70003e1abc | returns constant 0 | I |
| 0x70003e1ac4 | range-checks x1 against 0x5..0x7 then tail-calls f_7001b33700 | I |
| 0x70003e1b10 | finalizes the mutex at +0x8 when the +0x0 flag is set | C |
| 0x70003e1b48 | finalizes the mutex at +0x8 then calls f_70003d3d70 | C |
| 0x70003e1bf0 | locks the mutex at +0x8 when the +0x0 flag is set | C |
| 0x70003e1c04 | unlocks the mutex at +0x8 when the +0x0 flag is set | C |
| 0x70003e1c18 | calls f_70003df608 then initialises fields at +0x500 and +0x4c0 | I |
| 0x70003e1c90 | clears +0x4c0/+0x4e0/+0x4f0 then strcpy's x1 into +0x4e0 | C |
| 0x70003e1d00 | copies x1 into +0x4e0 via strcpy and zeroes +0x508 | C |
| 0x70003e1d34 | stores f_70003e9f70 result at +0x4c0 then tail-calls f_70003e0020 | I |
| 0x70003e1d94 | stores the f_70003e9f70 result at +0x4c0 | I |
| 0x70003e1e80 | vtable slot 13: formats a log line with vsprintf | C |
| 0x70003e1ef8 | vtable slot 24: forwards with size 0x30 and toggles +0x4f0 | I |
| 0x70003e1fe0 | initialises the audio object: f_70003d65a0, f_70003de7c0, stores +0x528 | I |
| 0x70003e2274 | calls f_70003dfd00 then releases the +0x518 handle via f_700055c460 | I |
| 0x70003e22e0 | vtable slot 7: formats a log line with vsprintf | C |
| 0x70003e2364 | vtable slot 6: formats a log line with vsprintf | C |
| 0x70003e23dc | vtable slot 1 destructor: calls f_70003d4e8c then frees this | C |
| 0x70003e2464 | constructs a SKAT_Music object and sets bit fields at +0x52c | I |
| 0x70003e25e4 | tests +0x428/+0x430 then tears down via f_70003d4e8c | I |
| 0x70003e2760 | large setup: stores x0/x1 in the +0x198 block, reads +0x7a0 | I |
| 0x70003e3490 | searches the linked list at +0x1b8 for the key x0 | I |
| 0x70003e35f0 | formats an assertion message into a stack buffer with vsnprintf | C |
| 0x70003e3e90 | when x6 equals 1, memcpy's the block and calls f_7001b2d150 | C |
| 0x70003e402c | builds the NSW sound bank path behind a __cxa_guard once-init | C |
| 0x70003e44b0 | switches on x2 values 6/0x11/0x12 calling SCREAM ambience helpers | C |
| 0x70003e47c0 | guard-once init with a switch on x2 in 0/1/2 | I |
| 0x70003e49b0 | guard-once init storing id 0x81000604, branches on sign of x2 | I |
| 0x70003e4ab0 | guard-once init, tests a byte flag then tail-calls f_7001b426b0 | I |
| 0x70003e4d50 | tail-calls the AsyncOp executor tick f_7001b426d0 | C |
| 0x70003e4d90 | returns 0 | I |
| 0x70003e4da0 | returns 0 | I |
| 0x70003e4dac | resets the SCREAM voice block at +0xbf0 via f_7001aa21b0 | C |
| 0x70003e50dc | if the field at +0xb9c equals 4, tail-calls f_7001aa2350 | C |
| 0x70003e50fc | calls f_7000ab7244 then forwards 1,0 to f_70003e56bc | I |
| 0x70003e5120 | stores x0 and x1 at +0x1e0 and zeroes +0xc/+0x14 | I |
| 0x70003e5140 | memsets and walks the Bink video list at +0x820 | I |
| 0x70003e5250 | memsets the movie list at +0x820 and updates +0x818 | I |
| 0x70003e52f0 | memcpy's the logo-transition entries when count x1 is 1 or more | I |
| 0x70003e53a8 | virtual-calls slot 1 through the object at +0x228 | I |
| 0x70003e53f0 | initialises a state record (+0xc=2) and tail-calls f_70003d3d70 | I |
| 0x70003e5468 | vtable slot 5: plays the cue at +0x18 when +0x8 is set | I |
| 0x70003e54e4 | plays the cue at +0x18 and returns 1 when it started | I |
| 0x70003e5560 | forwards the cue at +0x18 to f_70003ddddc | I |
| 0x70003e5598 | plays the guarded cue at +0x18 and returns 0 | I |
| 0x70003e5628 | plays the cue at +0x18 for the chatter id x1 | I |
| 0x70003e56bc | starts a manual fade on the cue at +0x18 | C |
| 0x70003e5718 | issues a manual stop on the cue at +0x18 | C |
| 0x70003e5760 | forwards to f_70003de84c when the +0x8 flag is set | I |
| 0x70003e5778 | forwards to f_70003de8c8 when the +0x8 flag is set | I |
| 0x70003e5790 | queries a float via f_70003dff38, defaulting to 0 | I |
| 0x70003e5834 | constructs a SKAT_PXP object: vtable +0x750, field +0x45c | I |
| 0x70003e5be8 | bounds-checks +0x428/+0x430 against x1 and returns a handle | I |
| 0x70003e5c44 | resets the sub-object at +0x52d then tears down | I |
| 0x70003e5c94 | frees the +0x8 pointer and clears the pair at +0x0 | C |
| 0x70003e5ccc | frees the list head at +0x0 and unlinks it | C |
| 0x70003e61c0 | large update gated on a float at +0xbc, tail-calls f_70003eb55c | I |
| 0x70003e6f34 | fade-handler state machine on LD32[x1], values 1 and 2 | C |
| 0x70003e6f94 | tail-calls f_70003e4fec with the pointer from +0x90 | I |
| 0x70003e7060 | releases the handle at +0x6c through f_70003eb818 | I |
| 0x70003e70b0 | copies bytes from x1 into +0x49 then tail-calls f_70003eb200 | I |
| 0x70003e7390 | jukebox-song update gated on +0x46 with playlist calls | I |
| 0x70003e744c | jukebox-song update variant calling f_7000d74e4c | I |
| 0x70003e7540 | sends message id 0x112 with a 4-byte payload | I |
| 0x70003e7600 | sends id 0x112 payload then tail-calls f_70003eb200 | I |
| 0x70003e86d0 | range-checks an id below 0xd9 and calls f_700076ce78/f_700076cec8 | I |
| 0x70003e8730 | allocates a Mobile Song Buffer object and stores it | I |
| 0x70003e88b8 | guard-once NSW path setup reading +0xc80 and +0xc88 | I |
| 0x70003e8d90 | ambience state loop on +0x8b8 ending with state 0xe | I |
| 0x70003e8ffc | queries the game mode via f_7001824b74 and branches on 9 | I |
| 0x70003e9168 | selects +0x680 or +0x970 by a flag byte, returns LD8 | I |
| 0x70003e91a4 | enters the Sound Effects group and tail-calls f_7000000f10 | C |
| 0x70003e92f4 | bounds x0 below 0x99 then reads a 16-bit table entry | I |
| 0x70003e93f0 | reads the game mode via f_7001824b74 and tests 8 and 4 | I |
| 0x70003e94a0 | drains the audio: SCREAM calls plus usleep | C |
| 0x70003e97f4 | returns a SCREAM voice handle, else 0 | C |
| 0x70003e986c | starts the 0.5-second fade handler with id 0x29a | C |
| 0x70003e98c0 | clears a per-slot float in the array based at +0xbf0 | I |
| 0x70003e9910 | computes a modulo index and stores it at +0x998 | I |
| 0x70003e9a18 | tail-calls f_70003ea398 with the object at +0x8c8 | I |
| 0x70003e9a38 | stores x0 in the record from +0x580, magic 0x8889 at +0x9c | I |
| 0x70003e9a90 | ballpark ambience update refreshing the +0xbe0 block | I |
| 0x70003e9b90 | empty body, no operations | H |
| 0x70003e9ba0 | builds a movie path string with strlen, new, memcpy, memchr | C |
| 0x70003e9eb0 | ambience tick reading +0x570 and +0xd58 then f_70003e8d90 | I |
| 0x70003e9f70 | hashes a pointer with ROR64 and looks up an entry | I |
| 0x70003e9fd4 | fills a hash entry (+0x8/+0x10/+0x84) then tail-calls f_70003eb834 | I |
| 0x70003ea0d0 | vtable slot 46: allocates a node and initialises 0.1/0.15 floats | I |
| 0x70003ea340 | resets a record: zeroes +0x0/+0x10 and stores 0.5 doubles | I |
| 0x70003ea384 | multiplies by 3.125 and stores the results at +0x18/+0x1c | I |
| 0x70003ea398 | computes emitter angles with acosf and atan2f | C |
| 0x70003ea520 | normalises a 3-vector with mul and fma, sets +0x0=1 | I |
| 0x70003ea5c4 | vector math with epsilon 1e-5 then a log path | I |
| 0x70003eaf38 | indexed getter from +0x428/+0x438, index at most 0x10 | I |
| 0x70003eaf68 | indexed setter into +0x428/+0x438, index at most 0x10 | I |
| 0x70003eaf90 | byte getter from +0x430/+0x440 by index | I |
| 0x70003eafc0 | byte setter into +0x430/+0x440 with index and value bounds | I |
| 0x70003eaff0 | initialises a sound-handle record from the +0x790 table | I |
| 0x70003eb024 | vtable slot 1 destructor: f_70003eb020 then frees this | C |
| 0x70003eb048 | copies a 16-byte sound name into +0x28 via strncpy | C |
| 0x70003eb074 | computes emitter geometry then dispatches a virtual call | I |
| 0x70003eb0f4 | starts a 0x400-size sound task at +0x40 via f_70003e83fc | I |
| 0x70003eb124 | releases the +0x40 handle via f_70003eb818 and clears +0x20 | I |
| 0x70003eb158 | vtable slot 2: clears 0x258 bytes and frees the +0x40 handle | C |
| 0x70003eb200 | checks slot x0 at most 0xe then starts a SCREAM sound | C |
| 0x70003eb2d4 | same slot check at most 0xe, starts a SCREAM sound of 0xa0 | C |
| 0x70003eb3a4 | same slot check at most 0xe, starts a SCREAM sound of 0xa0 | C |
| 0x70003eb470 | same slot check at most 0xe, starts a SCREAM sound | C |
| 0x70003eb55c | same slot check at most 0xe, starts a SCREAM sound | C |
| 0x70003eb63c | same slot check at most 0xe, starts a SCREAM sound | C |
| 0x70003eb738 | slot check at most 0xe then tails f_7001aa2cd0 and f_7001aa2c30 | C |
| 0x70003eb834 | loads a bank via f_70003e402c and plays it with f_7001aa2800 | I |
| 0x70003eb97c | clears the crowd block +0x208..+0x230 and sets +0x8=0xff | I |
| 0x70003eb9a4 | validates size at most 0x200 then memcpy's and tail-calls f_70003eba10 | C |
| 0x70003eba10 | large crowd update: SCREAM call plus f_70003eb818 and f_70018c16b0 | C |
| 0x70003ebfc0 | walks and frees the reaction list at +0x228 | I |
| 0x70003ec090 | resumes reactions, walking the +0x228 list with f_70003eb82c | I |
| 0x70003ec0f0 | pauses reactions, walking the +0x228 list with f_70003eb824 | I |
| 0x70003ec160 | constructs the crowd object: vtable +0x450 then f_70003eb97c | I |
| 0x70003ec2b8 | virtual call slot 1 on the object at +0x250 | I |
| 0x70003ec2f0 | vtable slot 2: initialises a 0x1ff record then tails f_70005e6830 | I |
| 0x70003ec348 | vtable slot 3: clears the +0x8/+0x18/+0x2c/+0x68 fields | I |
| 0x70003ec360 | vtable slot 4: tail-calls f_70005e69d0 with 0x1c and +0x458 | I |
| 0x70003ec374 | parses a packet of at least 5 bytes and dispatches through +0xd0 | I |
| 0x70003ec564 | vtable slot 5: large crowd-audio update with SCREAM calls | C |
| 0x70003ecaf8 | stores the reaction type at +0x27c and refreshes the reactions | I |
| 0x70003ecdf0 | constructs the umpire audio object: +0xa08 vtable then f_70003eaff0 | I |
| 0x70003ece34 | destructor: clears the +0x58 block via f_70003d4e8c and f_70003eb020 | I |
| 0x70003ecee8 | virtual call slot 1 on the object at +0x260 | I |
| 0x70003ecf20 | vtable slot 2: tail-calls f_70005e6830 with 0x1c, +0xa18, 3 | I |
| 0x70003ecfe0 | vtable slot 5: stops the +0xa18 task and clears +0x5a8 | I |
| 0x70003ed074 | issues a manual stop on the sub-object at +0x58 | C |
| 0x70003ed1ec | handles message id 0x10e with a virtual dispatch through x1 | I |
| 0x70003ed244 | vtable slot 6: starts playback when the +0x5a8 flag is set | I |
| 0x70003ed424 | initialises the announcer object using the +0x780 vtable | I |
| 0x70003ed500 | vtable slot 1 destructor: f_70003d4e8c then frees this | C |
| 0x70003ed524 | constructs the PA announcer: vtable +0x5e8 then f_70003eedb8 | I |
| 0x70003ed568 | vtable slot 0: sets the +0x1c8 vtable then tails f_70003d4e8c | I |
| 0x70003ed5f8 | virtual call slot 1 on the object at +0x268 | I |
| 0x70003ed644 | vtable slot 2: tail-calls f_70005e6830 with 0x1c, x1, 3 | I |
| 0x70003ed690 | loads the PA_ADRI.MRK marker file and stores the flag at +0x538 | C |
| 0x70003eda10 | message handler for ids 0x10e/0x170 issuing stops and fades | I |
| 0x70003edb60 | large PA music update gated on the byte at +0x9dc | I |
| 0x70003ee128 | switches on LD16[x0+0x8] values 0x1a/0x1b to start music | I |
| 0x70003ee2a8 | builds a small parameter record then calls f_70003d83f8 | I |
| 0x70003ee2ec | fades the sub-object at +0x8 to 1.0 via f_70003df4b8 | C |
| 0x70003ee320 | parses a message typed 0x42 or 0x3c and runs the ingest calls | I |
| 0x70003ee550 | stops the cue at +0x8 when the +0x538 flag is set | C |
| 0x70003ee598 | vtable slot 4: stops the +0x5f8 task and clears +0x538 | I |
| 0x70003ee67c | issues a manual stop when the +0x538 flag is set | C |
| 0x70003ee694 | restarts the fade to 1.0 on the cue at +0x8 | C |
| 0x70003ee6c8 | returns the 16-bit cue level when the +0x538 flag is set | I |
| 0x70003ee738 | game-state gate then stadium music selection calls | I |
| 0x70003ee8b4 | forwards to f_70003dfc0c and flags when +0x4 is not 0x10 | I |
| 0x70003ee918 | vtable slot 5: starts or stops the cue from +0x41 and +0x538 | I |
| 0x70003eea08 | ducking update: level of 1 or more triggers the PA duck path | I |
| 0x70003eedb8 | initialises the object using the +0x218 vtable | I |
| 0x70003eee74 | vtable slot 1 destructor: f_70003d4e8c then frees this | C |
| 0x70003eee98 | initialises with the +0x2f8 vtable and returns 1 | I |
| 0x70003eef1c | vtable slot 1 destructor: f_70003d4e8c then frees this | C |
| 0x70003eef40 | constructs with the +0x708 vtable and the +0x540 slot | I |
| 0x70003ef134 | copies a 32-bit entry from +0x4c0 then tail-calls f_70003e1d34 | I |
| 0x70003ef1a0 | vtable slot 1 destructor: f_70003d4e8c then frees this | C |
| 0x70003ef1c4 | constructs with the +0x788 vtable and clears the +0x530 slot | I |
| 0x70003ef250 | builds a cue from x1 with several cue calls then f_70003d4e8c | I |
| 0x70003ef7a8 | destructor: clears the +0x770 block then frees this | C |
| 0x70003ef82c | constructs with the +0x688 vtable and stores at +0x150 | I |
| 0x70003ef910 | vtable slot 1 destructor: f_70003d4e8c then frees this | C |
| 0x70003ef998 | virtual call slot 1 on the object at +0x270 | I |
| 0x70003ef9d0 | constructs SKAT_PGPXPPG with the +0x760 vtable, then tears down | I |
| 0x70003efcdc | resets two sub-objects then calls f_70003efd0c | I |
| 0x70003efd0c | reallocates the buffer held at +0x40 with new[] and free | C |
| 0x70003efdc8 | resets the block at +0x48 and tail-calls f_70003f4c60 | I |
| 0x70003efdf0 | large camera build: allocates arrays and resolves entries via f_70003f1ad8 | C |
| 0x70003f098c | stops a camera: sets +0xa88=1 and clears +0xe0 | I |
| 0x70003f09c0 | camera context update reaching the f_70003f0180 ALERT diagnostic | C |
| 0x70003f0ba0 | large switch on x1-2 up to 0x3b then tail-calls f_70003f85e4 | I |
| 0x70003f13f4 | returns 1 when the state id at +0x28 is 0x3eb | I |
| 0x70003f1428 | allocates and constructs a CameraCore at +0x278 | C |
| 0x70003f1534 | camera update: vtable from +0xaa0, then f_70003f30d0 and f_70003f2f90 | I |
| 0x70003f15b0 | destructor: f_70003f1534 then frees this | C |
| 0x70003f15d4 | resets two subsystems at +0x10 and +0xc10 via f_70003f3834 | I |
| 0x70003f15fc | camera-manager reset: clears +0x1808 then calls f_70003f3188 | I |
| 0x70003f1650 | builds a CAMERAS/%s.CAM path via strncpy and f_70003f2310 | C |
| 0x70003f16b8 | resets the camera stack at +0x1888 and the +0xad0 block | I |
| 0x70003f16f0 | looks up an entry in the camera map at +0x1888 | I |
| 0x70003f1738 | camera map insert and lookup at +0x1888 via f_70003f60c0 | I |
| 0x70003f17d8 | reads the camera count at +0x1808 then calls f_70003f60c0 | I |
| 0x70003f1840 | grows the vector at +0x1838 via f_70003f18f0 | I |
| 0x70003f18f0 | reallocates an array with operator new[] and free, copies entries | C |
| 0x70003f1ad8 | lookup by x1 and x2 in the map at +0x1888 | I |
| 0x70003f1b44 | calls f_70003f2de0 on the +0x1888 map, uses +0x180c | I |
| 0x70003f1f40 | divides x1 by the stride at x0 and reallocates with new[] | C |
| 0x70003f210c | initialises a 0x20-stride record and zeroes its pointers | I |
| 0x70003f212c | frees the buffer at +0x30 when the +0x2c count is nonzero | C |
| 0x70003f21a0 | frees the header-adjusted array at +0x38 and clears it | C |
| 0x70003f227c | reallocates the buffer owned by +0x8 with new[] and free | C |
| 0x70003f2d60 | linear search of the map comparing the key at +0x8 | I |
| 0x70003f2da0 | second linear search keyed on LD32[x0] | I |
| 0x70003f2de0 | memsets a record then runs the playlist setup helpers | C |
| 0x70003f2f18 | compares two pointers' 32-bit targets, returns 0/-1/1 | I |
| 0x70003f2f3c | init: calls f_70003f379c on +0x8, inits +0xac8, clears +0xac0 | I |
| 0x70003f2f90 | destroys +0xac8 then +0x8 sub-objects | I |
| 0x70003f30d0 | resets +0x8 via f_70003f3904, tests list head +0xa90 | I |
| 0x70003f3188 | large update: flag +0xa88, calls f_70003f3908 and f_70003f09c0 | I |
| 0x70003f34c0 | writes float constants around +0x4f8, clears +0x51c, sets +0x570 | I |
| 0x70003f3580 | destructor: calls f_700119dc40 then frees this | C |
| 0x70003f379c | constructs outer object: vtable from +0xae8, calls f_70003f70a4 | I |
| 0x70003f3834 | clears four fields +0xa58..+0xa70, resets +0x7a0 | I |
| 0x70003f3890 | initialises +0x7a0 group with vtable from +0xae8 | I |
| 0x70003f38dc | destructor: calls f_70003f3890 then frees this | C |
| 0x70003f3908 | checks +0xa30 then updates camera chain, tail f_70003f3ee4 | I |
| 0x70003f3b78 | advances +0x7a0 state: float compare with zero | I |
| 0x70003f3cc4 | gated update: byte +0xa82 selects spline at +0x530 | I |
| 0x70003f3ee4 | sums floats +0x2bc/+0x2c0, calls f_70003f648c then f_7001c1fef0 | I |
| 0x70003f4754 | resets +0x7a0 group with index 0 | I |
| 0x70003f478c | resets +0x7a0 group via f_70003f7280 and f_70003f72f4 | I |
| 0x70003f47c4 | evaluates angles with f_70003f7f10 then stores via f_70003f69e8 | I |
| 0x70003f48f4 | loops track points testing a flag bit, calls f_70003f6948 | I |
| 0x70003f4a8c | reads index +0x10, updates +0x7a0, tail f_70003f6558 | I |
| 0x70003f4b5c | gates on +0xa28, resets +0x3f8 via f_70003f6900 | I |
| 0x70003f4bcc | clears 0x58-byte struct, sets +0x28 and +0x50 to 1000 | I |
| 0x70003f4bfc | clears 0x58-byte struct, sets +0x28 and +0x50 to 1000 | I |
| 0x70003f4c30 | initialises struct with sentinels 0x7fe at +0x14 and 0x1ffffe | I |
| 0x70003f4c60 | frees buffer at +0x40 when flag +0x38 is set | C |
| 0x70003f4cc8 | copies 0x24 bytes of fields from x1 to x0 | I |
| 0x70003f4d28 | compares +0x20 with x1, extracts byte flags +0x12/+0x13 | I |
| 0x70003f4d64 | clears small struct and stores x8 at +0x20 | I |
| 0x70003f4d88 | dispatches on ids +0x10/+0x14 to f_70003f4e04 and f_70003f5148 | I |
| 0x70003f5148 | searches fields from +0x10 for sentinel 0x7fe | I |
| 0x70003f52c0 | scans table for entries not equal to -2 | I |
| 0x70003f5678 | scans table for entries not equal to 0x1ffffe | I |
| 0x70003f59f8 | returns whether x1 is 0 or equals +0x1c+1 | I |
| 0x70003f5a10 | maps index through table at +0x95c, clears +0x1c | I |
| 0x70003f5a38 | virtual call via vtable+0x18, stores x19 at +0x8 | I |
| 0x70003f5a78 | virtual call via vtable+0x18, clears +0x8..+0x1c | I |
| 0x70003f5ad8 | vtable slot 4: computes sinf curve into +0x10/+0x14 | C |
| 0x70003f5be0 | vtable slot 4: sinf and pow curve, writes +0x24 | C |
| 0x70003f5da4 | vtable slot 4: sinf/powf curve from +0x18, frees temporaries | C |
| 0x70003f5f10 | sets constants at +0x10/+0x20 then tail f_70003f7548 | I |
| 0x70003f6034 | copies camera params from x1 into +0x30..+0x68 | I |
| 0x70003f60c0 | copies fields from x1 into +0x8.., clears +0x40/+0x70 | I |
| 0x70003f6148 | if +0x14 set, evaluates angles at +0x1c via f_70003f7f10 | I |
| 0x70003f619c | returns +0x1c unless mode +0x14 is 1, then f_70003f7d28 | I |
| 0x70003f61f8 | initialises struct: +0x10=2, base pointer at +0x0 | I |
| 0x70003f622c | destructor: calls f_70003f6228 then frees this | C |
| 0x70003f6250 | state machine on +0x10-1 computing float output | I |
| 0x70003f63e4 | computes clamped 1-t blend, stores result at +0x18 | I |
| 0x70003f640c | returns sign flag of float argument, clears +0x14 | I |
| 0x70003f6438 | returns not f_70003f7d0c of /+0x18 - +0x20/ | I |
| 0x70003f6460 | abs difference of +0x18/+0x20, clears +0x28..+0x30 | I |
| 0x70003f648c | advances blend gated on mode +0x8, wraps via f_70003f7bcc | I |
| 0x70003f6558 | advances blend between +0x8 and +0xc via f_70003f7bcc | I |
| 0x70003f663c | blends from +0x20 via f_70003f7bcc, clears +0x2c | I |
| 0x70003f6708 | constructs three sub-objects via f_70003f61f8, vtable +0xb18 | I |
| 0x70003f674c | destroys three sub-objects at +0x8/+0x40/+0x78 | I |
| 0x70003f6790 | destructor: calls f_70003f674c then frees this | C |
| 0x70003f67b4 | updates three sub-objects at +0x8/+0x40/+0x78 | I |
| 0x70003f67f8 | applies f_70003f63e4 to three sub-objects | I |
| 0x70003f683c | applies f_70003f640c to three sub-objects | I |
| 0x70003f6880 | forwards x1 to f_70003f6420 on +0x8 and +0x40 | I |
| 0x70003f68bc | forwards x1 to f_70003f6428 on three sub-objects | I |
| 0x70003f6900 | ORs f_70003f6438 results over +0x8/+0x40/+0x78 | I |
| 0x70003f6948 | resets three sub-objects via f_70003f6470 | I |
| 0x70003f6978 | calls f_70003f6484 on +0x8/+0x40/+0x78 | I |
| 0x70003f69a8 | applies float from x1 to three sub-objects | I |
| 0x70003f69e8 | applies float from x1 via f_70003f6558 three times | I |
| 0x70003f6a28 | sums squared sub-object differences then square root | I |
| 0x70003f6a7c | initialises object: base from +0xb20, clears +0x40 | I |
| 0x70003f6ab4 | destructor: calls f_70003f6ab0 then frees this | C |
| 0x70003f6ae0 | state machine on +0xc-1 writing floats to +0x14/+0x1c | I |
| 0x70003f6df0 | interpolates between +0x20 and +0x28, stores +0x1c | I |
| 0x70003f6e34 | returns sign flag of float arg, stores x1 at +0x8/+0xc | I |
| 0x70003f6e58 | measures difference between +0x2c and +0x14 vectors | I |
| 0x70003f6ec8 | clears timer fields from +0x14 to +0x4c | I |
| 0x70003f6ef0 | sets timing pair from x1 floats, wraps via f_70003f7bcc | I |
| 0x70003f6fe0 | sets two floats from x1, wraps via f_70003f7bcc | I |
| 0x70003f70a4 | constructs camera sub-objects, tail f_70003f68bc | I |
| 0x70003f7170 | destroys +0x250 group via f_70003f6228 and f_70003f674c | I |
| 0x70003f71cc | destructor: calls f_70003f7170 then frees this | C |
| 0x70003f71f0 | resets +0x18 timer and +0x218/+0xb8 sub-objects | I |
| 0x70003f7238 | calls f_70003f6ee8 then f_70003f6484 on sub-objects | I |
| 0x70003f7280 | stores x1 at +0x10, forwards to three sub-objects | I |
| 0x70003f72f4 | clears +0x14, calls f_70003f6e34 then f_70003f683c | I |
| 0x70003f7360 | computes delta between +0x7c and +0x2c, calls f_70003f7d28 | I |
| 0x70003f73a4 | sums angles at +0x188/+0x1c0/+0x1f8 via f_70003f7f10 | I |
| 0x70003f73f8 | blends +0x168 toward +0x7c target via f_70003f69e8 | I |
| 0x70003f74a0 | blends +0xb8 toward +0x7c target via f_70003f69e8 | I |
| 0x70003f7548 | main +0x218 camera update: f_70003f6250, f_70003f6ae0, f_70003f7f10 | I |
| 0x70003f7730 | updates +0x18 blend then tail f_70003f67f8 | I |
| 0x70003f7798 | SetView path: reads +0x238/+0x270, updates +0x218 camera | I |
| 0x70003f7ac4 | measures +0x218 sub-objects then tail f_70003f7548 | I |
| 0x70003f7bcc | wraps angle into range using fmodf | C |
| 0x70003f7c2c | wraps with fmodf then scales by 0.0173 | C |
| 0x70003f7c9c | wraps with fmodf and scales by 57.25 | C |
| 0x70003f7d0c | tests /x0/ against 1e-4 epsilon | I |
| 0x70003f7d28 | computes heading from +0x0/+0x8 using atan2f | C |
| 0x70003f7f10 | evaluates spline angle via fmodf, cosf and sinf | C |
| 0x70003f80a4 | initialises camera view: f_70003f5f10, clears +0x50/+0x78 | I |
| 0x70003f80e0 | vtable destructor: calls f_70003f80dc then frees this | C |
| 0x70003f85fc | constructs camera: f_70003f5f10 then f_70003f94e8, clears +0xda | I |
| 0x70003f8644 | vtable destructor: calls f_70003f8640 then frees this | C |
| 0x70003f8668 | copies vec3 from x1 to +0x9c, computes its length | I |
| 0x70003f86fc | clears +0xd4 and sets +0xd8 to 1 | I |
| 0x70003f8ae0 | large camera solver: compares x0 with 0x51, two branches | I |
| 0x70003f91f0 | converts angles +0x1c/+0x24 via f_70003f7c9c | I |
| 0x70003f9374 | reads +0x44 and table +0xe70, scales via f_70003f7c9c | I |
| 0x70003f94e8 | vtable slot 4: mode -0x68==0x11, writes +0x50 and +0x100 | I |
| 0x70003f9630 | copies 12-byte id from x1 then clears +0x84 | I |
| 0x70003f9658 | copies 12-byte id from x1 then clears +0x90 | I |
| 0x70003f9680 | mode +0x10==0x11: sets +0xf8 to -1 or 0 | I |
| 0x70003f96b8 | copies target +0x50 into +0x78, sets mode +0x8=2 | I |
| 0x70003f96f4 | initialises camera: base +0xb50, clears +0x50 and +0x88 | I |
| 0x70003f9738 | vtable destructor: calls f_70003f9734 then frees this | C |
| 0x70003f9a58 | initialises camera: base +0xb88, clears +0x50 and +0x78 | I |
| 0x70003f9a98 | vtable destructor: calls f_70003f9a94 then frees this | C |
| 0x70003f9f14 | copies target +0x50 into +0x78, sets mode +0x8=2 | I |
| 0x70003f9f50 | stores target +0x50, copies its 12-byte id to +0x78 | I |
| 0x70003f9f74 | initialises 0x50-byte struct filling 0x01 byte patterns | I |
| 0x70003f9fa4 | clears +0x20, fills 0x01 pattern at +0x8/+0x18 | I |
| 0x70003f9fbc | stores bytes at +0x10/+0x11 and ids at +0x0 | I |
| 0x70003f9fd4 | stores vector pairs at +0x28/+0x38, recomputes +0x18 | I |
| 0x70003f9ff8 | large camera matrix build with sinf/cosf and f_70003f7c2c | C |
| 0x70003fa9c8 | large angle solver gated on byte +0x8, uses asinf | C |
| 0x70003fb154 | empty stub with no operations | H |
| 0x70003fb160 | builds hash map of Vec3 entries using operator new | C |
| 0x70003fb4c0 | walks list at +0x10, freeing nodes | C |
| 0x70003fb530 | hash table rehash: __next_prime then f_70003fb8b0 | C |
| 0x70003fb8b0 | allocates aligned bucket array, throws on misalignment | C |
| 0x70003fbb10 | hash table rehash: __next_prime then f_70003fbe90 | C |
| 0x70003fbe90 | allocates aligned bucket array, tail f_70003fc0f0 | C |
| 0x70003fc0f0 | computes vec3 from +0x38/+0x48/+0x50 or returns zero | I |
| 0x70003fc1a4 | initialises index triples 0,1,2 and clears +0x54 | I |
| 0x70003fc1d4 | converts position at +0x30 to floats at +0x0/+0x8 | I |
| 0x70003fc44c | loads DraftModifiers.xml, sets ids 0x13 at +0xc40/+0xc48 | C |
| 0x70003fc9d0 | memsets 0x1600 bytes then loads RTTS data | C |
| 0x70003fd4b0 | reads player slot +0x760+0x38, compares it with 1 | I |
| 0x70003fd558 | validates player position, reports via f_70006ac344 | C |
| 0x70003fd7e8 | looks up entry via f_700043b2d8, calls f_70007aa010 | I |
| 0x70003fd848 | guard lookup via f_700043b2d8, returns 0 | I |
| 0x70003fd8a0 | walks slots from 0x7d through manager at +0x6c0 | I |
| 0x70003fd900 | reads player slot +0x38, validates, error via f_70006ac344 | C |
| 0x70003fd9dc | guard lookup via f_700043b2d8, clears caller +0x18 | I |
| 0x70003fda18 | guard lookup via f_700043b2d8, clears caller +0x18 | I |
| 0x70003fda54 | guard lookup then f_700044bfd4 returns entry | I |
| 0x70003fda94 | guard lookup then f_700044bfec with x1 | I |
| 0x70003fdae4 | lookup then f_700044c008 and f_700044c024 chain | I |
| 0x70003fdb74 | guard lookup then f_700044c03c | I |
| 0x70003fdbc4 | guard lookup, clears caller slot +0x18 | I |
| 0x70003fdc00 | guard lookup, clears caller slot +0x18 | I |
| 0x70003fdc3c | guard lookup, clears caller slot +0x18 | I |
| 0x70003fdc78 | range-checks x0-0x87 against 0x12, then f_700044c0bc | I |
| 0x70003fdd74 | guard lookup then f_700044c0bc, returns 0 | I |
| 0x70003fddc4 | guard lookup then f_700044c09c, returns 0 | I |
| 0x70003fde14 | calls f_7001824b74(0x14), tests low byte | I |
| 0x70003fde34 | calls f_7000405808(1,3) then compares index below 4 | I |
| 0x70003fde9c | lazily creates +0x350 singleton, then f_7000405808 lookup | I |
| 0x70003fdfa8 | looks up 0xd06 in manager +0x6c0, tests f_7000405808 | I |
| 0x70003fe074 | lazy +0x350 singleton then f_7000405808 lookup | I |
| 0x70003fe200 | reads word +0x32 of +0x350 object, then lookup | I |
| 0x70003fe4f0 | reads team data +0xc48 and id 0x3cf | I |
| 0x70003fe5b8 | maps code x0 through table at x10 | I |
| 0x70003fe624 | reads +0x998 sub-object's +0xc, calls f_7000405808 | I |
| 0x70003fe764 | reads +0x998 sub-object's +0xc, calls f_7000406558 | I |
| 0x70003fe8a8 | guard lookup with key 0x3b36, returns 0 | I |
| 0x70003fe8f0 | guard lookup with key 0x3b37, returns 0 | I |
| 0x70003fe938 | guard lookup with key 0x3b38, returns 0 | I |
| 0x70003fe980 | lazy +0x350 manager then keyed f_7000405808 lookup | I |
| 0x70003fec90 | guard lookup then f_700044c054, returns 0 | I |
| 0x70003fece0 | guard lookup then f_700044c078 and f_700044c09c | I |
| 0x70003fed6c | guard lookup then f_700044c128, returns false | I |
| 0x70003fedc0 | guard lookup with key 0x3bb8, returns 0 | I |
| 0x70003fee0c | guard lookup with key 0x3bb8, returns 0 | I |
| 0x70003fee58 | guard lookup with key 0x3bb8, returns 0 | I |
| 0x70003feea4 | guard lookup with key 0x3bb8, returns 0 | I |
| 0x70003feef0 | guard lookup with key 0x3bb8, returns 0 | I |
| 0x70003fef3c | guard lookup with key 0x3bb8, returns 0 | I |
| 0x70003fef88 | guard lookup with key 0x3bb8, returns 0 | I |
| 0x70003fefd4 | guard lookup with key 0x3b18, returns 0 | I |
| 0x70003ff01c | guard lookup with key 0x3b34, returns 0 | I |
| 0x70003ff064 | guard lookup with key 0x3b32, returns 0 | I |
| 0x70003ff0ac | calls f_70003ff400(5) then reads manager +0x6c0 | I |
| 0x70003ff400 | large keyed lookup guarded by f_700043b2d8, uses f_700043db00 | I |
| 0x70003ffe94 | returns 0 or 0xb from two float comparisons | I |
| 0x70003fffbc | looks up 0xd06 then f_700040fa04 and f_7000437c50 | I |

</details>
<details>
<summary>0x7000400000 – 0x700043ffff · 533 functions</summary>

| Address | Role | Tag |
|---|---|---|
| 0x700040000c | returns whether low byte of x0 is at least 0x18 | I |
| 0x7000400020 | range check via f_700043b2d8, writes 0 to x2 | I |
| 0x70004000e8 | looks up 0xd06 then tail f_7000665d34 | I |
| 0x7000400110 | clears flag at +0xca0, then f_700044c0bc lookup chain | I |
| 0x7000400294 | guard lookup via f_700043b2d8, clears caller +0x18 | I |
| 0x70004002e8 | guard lookup via f_700043b2d8, clears caller +0x18 | I |
| 0x700040032c | guard lookup via f_700043b2d8, clears caller +0x18 | I |
| 0x7000400380 | guard lookup via f_700043b2d8, clears caller +0x18 | I |
| 0x70004003d4 | guard lookup via f_700043b2d8, clears caller +0x18 | I |
| 0x7000400428 | looks up 0xd06 then f_7000def868 and f_700043d320 | I |
| 0x70004004a8 | lazy +0x350 manager, f_700066cdf0 guard, keyed lookup | I |
| 0x700040079c | calls f_7001824b74 then f_700181acf0 on +0x760 | I |
| 0x7000400810 | player +0x760 lookup via f_700181a6bc then f_700044c024 | I |
| 0x7000400980 | calls f_700043b308 then f_7000453408 and f_7000452c5c | I |
| 0x7000400ae8 | byte range check via f_700185bc80, returns bool | I |
| 0x7000400b48 | predicate: calls f_700185bc80 then checks object field +0xc58 | I |
| 0x7000400bb8 | fills 0x1c8 bytes with 0xff at +0xa39, clears 2 bytes | I |
| 0x7000400c94 | resolves index via f_700040ac88, tests f_70003fdc78, runs six helpers | I |
| 0x7000400d60 | tests f_70003fdc78 flag, then chains f_70003fddc4 and f_70003fdd74 | I |
| 0x7000400db4 | two-argument wrapper over f_700040ac88 and f_70003fddc4/f_70003fdd74 | I |
| 0x7000400e88 | field reader chaining f_70003fdc78, f_70003fddc4 and f_70006abc34 | I |
| 0x7000400f58 | same record-field chain guarded by f_70003fdc78, eight callers | I |
| 0x7000401028 | checks f_700040aa04 then indexes byte array at +0x378 + argument | I |
| 0x700040106c | lookup object at +0x760 with id 0xd06, returns LD32[+0x1c8] | I |
| 0x70004010f8 | lookup at +0x760 with 0xd06, transmits second argument | I |
| 0x70004011ac | lookup at +0x760 with 0xd06, returns byte +0xa18 | I |
| 0x7000401238 | lookup at +0x760 with 0xd06, returns byte +0xa21 | I |
| 0x70004012c4 | bounds-checks index against 2, reads byte +0xa2a, else 0 | I |
| 0x70004012ec | loads object at +0x6c0, tests +0, calls f_700040fa90 | I |
| 0x7000401400 | tests index at most 2 then compares byte +0xa3b with zero | I |
| 0x7000401430 | clears reward state byte +0xdb8 and block, tail-calls f_7000401450 | I |
| 0x70004032b8 | loops f_7000400c94 over records, skipping negative indices | I |
| 0x700040346c | runs f_70004032b8 then tests record byte at +0xdb9 | I |
| 0x70004034c0 | guards args then tail-calls f_7000400bb8 with +0x378 object | I |
| 0x700040353c | clears 0x240 bytes, formats game time and teams, calls f_70004046f0 | C |
| 0x70004046f0 | memsets 0x240 bytes then dispatches to f_7000405808 and f_7000406bfc | I |
| 0x70004048d4 | fills match header then calls f_7000404ca0 and f_700075aaac | C |
| 0x7000404950 | builds record list: repeated f_700043b2d8, f_700044c0dc, f_700044c9a0 | I |
| 0x7000404ca0 | bounds-checks id 0x12, formats entry text, calls f_7000405808 | I |
| 0x70004050f0 | large formatter looping f_70018c16b0 and f_7000405808 | I |
| 0x7000405808 | switches ids 1..8, dispatches f_700042a808, returns 0x126 | I |
| 0x7000405e4c | guards null out-param, clears it, appends via f_700044c0dc | I |
| 0x7000405f10 | guards and clears out-param, then reads through f_700044c9d8 | I |
| 0x7000405fe8 | range-checks id against 0x11 and 3, returns case index | I |
| 0x7000406088 | validates case id 1..8 then calls f_7000406340 | I |
| 0x7000406340 | counts entries comparing byte +0xf while walking f_700043b2d8 list | I |
| 0x7000406494 | bounds-checks id against 0x12 then forwards to f_7000405808 | I |
| 0x7000406558 | bounds-checks id at most 0x11, walks list via f_700043b2d8 | I |
| 0x70004066c0 | walks ids up to 0x11 calling f_7000406558 and f_7000405808 | I |
| 0x7000406930 | nested loop over list entries up to 0x12, calls f_700044c0dc | I |
| 0x7000406b30 | searches f_700043b2d8 list for argument, calls f_700044c0dc | I |
| 0x7000406bfc | dispatches ids 3 and 3 through f_7000406558 and f_70004066c0 | I |
| 0x7000406dc0 | large list walker calling f_7000406bfc and f_7000406930 | I |
| 0x7000407440 | bounds-checks id against 9 then appends entry via f_700044c9d8 | I |
| 0x7000407600 | large driver: f_70003fe074 first, then record helpers f_70018263f8 etc | I |
| 0x7000407de0 | checks pointer at +0x350, builds text via f_70018263f8 | I |
| 0x7000408058 | maps ids 1..8 via f_7000406558, returns x20 plus offset | I |
| 0x7000408170 | counts entries whose byte at +0xf is below threshold | I |
| 0x70004082d0 | lookup id 0xd06, then f_7000405808 and f_70018263f8 | I |
| 0x7000408578 | searches list via f_700043b2d8, returns f_700044c9ec result | I |
| 0x7000408648 | same list search forwarding both arguments to f_700044c9ec | I |
| 0x7000408718 | three-dimension bounds check then indexed LD32 table read | I |
| 0x7000408754 | writes 3, 0, 5 at +0, +1, +5 of struct | I |
| 0x700040876c | loads Colleges.xml via f_7000408800 and clears college fields | C |
| 0x700040a9d4 | index at most 0x12, reads 6-byte row at +0xd40 | I |
| 0x700040aa04 | returns true when the low-byte index is below 0x13 | I |
| 0x700040aa14 | guards index at most 0x12 then lookup at +0x760 | I |
| 0x700040aab4 | reads byte at +0xd40 + index*6 + 4 | I |
| 0x700040aae4 | validates highschool team id, warns via f_700040cd68 | C |
| 0x700040ac88 | maps index below 0x13 to index+0x87, else 0x87 | I |
| 0x700040aca0 | byte-indexed record builder calling f_70018c16b0 with two ids | I |
| 0x700040b190 | highschool record builder, warns then tail-calls f_7000408754 | C |
| 0x700040bde4 | zero-initialises 0x53-byte struct and stores pointer at +0x40 | I |
| 0x700040be08 | clears fields +0x48 and +0x89 and sets three pointers | I |
| 0x700040be50 | returns 1 when the argument is below 3 | I |
| 0x700040be5c | computes x0*0x2eb + x1*0x53 offset into table at +0xf00 | I |
| 0x700040be8c | index at most 2 then reads byte +0x51 of 0x53-stride row | I |
| 0x700040becc | index at most 2 then reads byte +0x52 of 0x53-stride row | I |
| 0x700040bf0c | index at most 2, lookup f_70006b9aa8, returns byte +0x40 | I |
| 0x700040c210 | index at most 2 then LD16 from halfword table at +0x36c | I |
| 0x700040c230 | reads count at +0x378, returns byte from table at +0x372 | I |
| 0x700040c25c | reads count at +0x378, returns byte from table at +0x375 | I |
| 0x700040c288 | reads count at +0x378, builds list via f_70006b9aa8 | I |
| 0x700040c508 | computes x0*0x2c1 + x1*0x8d offset into table at +0xf28 | I |
| 0x700040c538 | index at most 4 then reads byte +0x48 of 0x8d-stride row | I |
| 0x700040c584 | two-dimensional index check then reads byte at +0x40 | I |
| 0x700040c5e0 | two-dimensional index check then reads byte at +0x44 | I |
| 0x700040c63c | two-dimensional index check then reads byte at +0x89 | I |
| 0x700040c698 | three-index bounds check then reads byte at +0x49 | I |
| 0x700040c704 | three-index bounds check then reads byte at +0x69 | I |
| 0x700040c770 | iterates table at +0xf10 calling f_700040c288 per row | I |
| 0x700040cd08 | lookup at +0x6c0 then calls f_7000574c40, returns 5 | I |
| 0x700040cda4 | lookup at +0x6c0, returns 2 or 3 by node test | I |
| 0x700040ce50 | lookup at +0x6c0 then returns 0x84 or a field | I |
| 0x700040cf30 | logs name, playstyle, tokens via f_700040d340, tail f_700040be08 | C |
| 0x700040f084 | clears out-param, checks flag at +0x48, calls f_700066cc70 | I |
| 0x700040f0e8 | same out-param clear and +0x48 byte test, f_700066cc70 call | I |
| 0x700040f14c | looks up record via f_700043b2d8 and returns a bool | I |
| 0x700040f190 | second f_700043b2d8 lookup returning the low result bit | I |
| 0x700040f1d4 | reads byte at +0 of f_700044b304 result, compares with zero | I |
| 0x700040f21c | returns whether byte +0x3f of record equals 0xff | I |
| 0x700040f264 | writes 0xff through second argument then rebuilds repertoire via f_700183bb44 | I |
| 0x700040f390 | returns byte +0x15 of record fetched by f_700044b304 | I |
| 0x700040f3d8 | fetches record then tail-calls f_70005398c0 with constant 0x635 | I |
| 0x700040f444 | returns byte at +0x649a of record fetched by f_700044b304 | I |
| 0x700040f488 | returns LD32 at +0x619c of record | I |
| 0x700040f4c0 | loads record at +0x760 and calls six f_700184xxxx accessors | I |
| 0x700040f81c | returns LD32 at +0x61a4 of record | I |
| 0x700040f860 | returns byte at +0x61a1 of record | I |
| 0x700040f8a4 | returns byte at +0x61a0 of record | I |
| 0x700040f8e8 | looks up type 0x32 via f_700043db00 then f_7000453408 | I |
| 0x700040f954 | looks up type 0x33 via f_700043db00 then f_7000453408 | I |
| 0x700040f9c0 | returns LD16 at +0x6498 of record | I |
| 0x700040fa04 | returns byte at +0x649b of record | I |
| 0x700040fa48 | reads field at +0x1a0cf of f_700043b308 result | I |
| 0x700040fa90 | returns byte at +0x649c of record fetched by f_700044b304 | I |
| 0x700040fad4 | combines f_700044b304 record with f_700044b2d4 result | I |
| 0x700040fb40 | forwards to f_700044b2d4 through a cleared stack temp | I |
| 0x700040fb78 | fetches record then clears a 32-bit field | I |
| 0x700040fbfc | fetches record then calls f_700043b070 and f_700043b470 | I |
| 0x700040fc40 | iterates list at +0x9a8 calling f_700045af34 | I |
| 0x700040fcb0 | forwards to f_700044b2d4 after clearing stack temp | I |
| 0x700040fce8 | clears out pointer then calls f_700044b2d4 for switch case | I |
| 0x700040fd20 | fetches record via f_700043b2d8 then calls f_700043b3d8 | I |
| 0x700040fd58 | fetches record via f_700043b2d8 then calls f_700043b3ec | I |
| 0x700040fd88 | forwards to f_700044b2d4 with stack output cleared | I |
| 0x700040fdc0 | forwards to f_700044b2d4 after clearing the out pointer | I |
| 0x700040fdf8 | calls f_700043b2d8 then reads the returned pointer | I |
| 0x700040fe34 | clears out pointer and forwards to f_700044b2d4 | I |
| 0x700040fe6c | clears out pointer then calls f_700044b2d4 and f_700044b2a0 | I |
| 0x700040febc | clears out pointer and forwards to f_700044b2d4 | I |
| 0x700040fef4 | lookup at +0x6c0 then tail-calls f_7000def868 | I |
| 0x700040ff24 | lookup at +0x760 then f_700183b3c0 and f_7000def844 | I |
| 0x700040ffac | lookup at +0x6c0 then tail-calls f_700040ffdc | I |
| 0x700040ffdc | clears out pointer, looks up via f_700183b3c0, calls f_7001844d48 | I |
| 0x70004101dc | lookup at +0x760 then f_7001844d30 and f_7001844f94 | I |
| 0x700041025c | lookup at +0x760 then f_700183b3c0 into out slot | I |
| 0x70004102c0 | creates player options via f_70004121a0 then f_7000412680 | C |
| 0x70004108e8 | lookup at +0x760 then f_70002ebec0 on the result | I |
| 0x7000410930 | calls f_70002ec2d8(1) then converts float result to int | I |
| 0x7000411704 | fetches record then calls f_700044e378 | I |
| 0x7000411754 | fetches record, calls f_700044e360, then f_70004117ac | I |
| 0x70004117ac | iterates records calling f_700044e3c0 and f_7000e23ca0 | I |
| 0x7000411a50 | guards null, loops with constant 0x4094 over f_700044e378 | I |
| 0x7000411ad0 | computes x0 + x1*65 offset into table at +0xd48 | I |
| 0x7000411b10 | index at most 0xf then reads byte from table at +0x379 | I |
| 0x7000411b50 | index at most 0xf then calls f_7000414e50, f_7000413e14, f_7000416f00 | I |
| 0x7000411c50 | two-index bounds check then reads byte at +0x40 | I |
| 0x7000411ca0 | index at most 3, fetches record, calls f_7000671208 and f_7000d210f4 | I |
| 0x70004120f8 | loads global via f_70000001d0 and frees object at +0xc80 | I |
| 0x7000412624 | delegates to f_700044e3c0 for index at most 0xf, else 0x26 | I |
| 0x7000412650 | delegates to f_700044e398 for index at most 0xf | I |
| 0x7000412680 | rebuilds list at +0xa0 via f_70009b6920 and f_70009b8ef4 | I |
| 0x7000412800 | compares list at +0x730 against INV_ANON, calls f_7000d254e0 | C |
| 0x70004128ac | logs item boost via f_70004128f0 then calls f_7000412800 | C |
| 0x7000413774 | index at most 4 then reads byte at +1 of record | I |
| 0x7000413794 | index at most 4 then reads byte at +6 of record | I |
| 0x70004137b4 | adds argument to byte at +6 of indexed record | I |
| 0x70004137d4 | index at most 4 then reads byte at +0xb of record | I |
| 0x70004137f4 | loads Perks.xml and clears the perk table with memset | C |
| 0x7000413844 | clears perk block at +0xc1a then frees object at +0xc80 | I |
| 0x7000413a6c | fetches record, iterates entries via f_7000457f54 | I |
| 0x7000413b9c | lookup via f_7000457f54, returns 0xff when absent | I |
| 0x7000413c00 | calls f_70004170c0(0) then f_7000457f54 list lookup | I |
| 0x7000413c98 | tests f_7000417144 then f_700041717c, returns 0xff | I |
| 0x7000413d0c | calls f_70004170c0(1), f_7000413a6c, then f_7000417144 | I |
| 0x7000413d74 | reads fields via f_7000416df0 and f_7000416f00, tails f_70013f1050 | I |
| 0x7000413dc4 | reads fields via f_7000416f70 and f_7000416f00, tails f_70013f1050 | I |
| 0x7000413e14 | fetches record then a boolean from f_7000458020 | I |
| 0x7000413e68 | fetches record then a boolean from f_7000458064 | I |
| 0x7000413ec0 | walks unlock list calling f_7000458020 per entry | I |
| 0x7000413fb0 | loops with constant 0x3bbc calling f_7000458020 | I |
| 0x7000414040 | compares byte from f_7000416e30 with f_700041d0cc result | I |
| 0x70004140c0 | calls f_70004170c0(0) then f_7000457f54 list lookup | I |
| 0x7000414158 | returns 1 when the low-byte argument is below 7 | I |
| 0x7000414170 | calls f_70004170c0(1) then f_7000457f54 for the record | I |
| 0x700041422c | counts matches via f_7000416eb0(0,0), returns count plus one | I |
| 0x7000414308 | fetches record then calls f_7000457f84 with third argument | I |
| 0x7000414360 | iterates records calling f_7000457f54 and f_7000457f84 | I |
| 0x7000414480 | index at most 0x3a, calls f_700045808c and f_70004145d0 | C |
| 0x7000414580 | fetches record, long unlock walk, tail-calls f_7000414db4 | I |
| 0x7000414db4 | index at most 0x3a then reads byte from table at +0xee8 | I |
| 0x7000414de0 | fetches record, scans with constant 0x63bbc via f_7000458064 | I |
| 0x7000414e50 | index at most 0x3a, calls f_70004174e0, negates, tails f_7000415600 | I |
| 0x7000415600 | large unlock driver over 0x3a entries calling f_7000414480 | I |
| 0x7000415dd8 | fetches record then f_7000457fac, returns bool | I |
| 0x7000415e40 | fetches record then returns float from f_7000457ef0 | I |
| 0x7000415e94 | maps 8..10 to 0..2, else -1 | I |
| 0x7000415ea8 | maps 0..2 to 8..10, else -1 | I |
| 0x7000415ebc | clears 0x84c bytes at +0xef8, initialises 0x3a entries | I |
| 0x70004160c0 | per-entry initialiser up to 0x3a calling f_700041375c | I |
| 0x7000416a0c | checks id 0x3b then tail-calls f_7000416b40 with offset | I |
| 0x7000416b40 | formats a string into the caller buffer with vsnprintf | C |
| 0x7000416d00 | memsets 0x2c0 and 0x240 buffers at +0xea0 and +0xea8 | I |
| 0x7000416dac | index at most 0x3a then reads byte field of row table | I |
| 0x7000416df0 | two-dimension bounds check then reads byte at +1 | I |
| 0x7000416e30 | two-dimension bounds check then reads byte at +0xe | I |
| 0x7000416e70 | two-dimension bounds check then reads byte at +0xf | I |
| 0x7000416eb0 | three-index bounds check then reads byte at +0x16 | I |
| 0x7000416f00 | index at most 0x3a then byte +0x50 of 0x354-stride row | I |
| 0x7000416f30 | two-index bounds check then reads byte +8, default 0xff | I |
| 0x7000416f70 | two-index bounds check then reads byte at +9 | I |
| 0x7000416fb0 | reads byte +0x3c of 8-stride row, default 0xff | I |
| 0x7000416ff0 | reads byte +0x3d of 8-stride row | I |
| 0x7000417030 | reads 32 bits at +0x38 of row, column at most 2 | I |
| 0x700041706c | index at most 0x3a then address of field in 0x354-stride row | I |
| 0x70004170c0 | index at most 0x3a then difference of fields in 0x354 row | I |
| 0x7000417144 | index at most 0x3a then tests a field of 0x354-stride row | I |
| 0x700041717c | index at most 0x3a then returns the row field minus one | I |
| 0x7000417204 | address of +0x51 field in 0x354-stride row, else 0xf7d | I |
| 0x7000417234 | column 0..3, 0x80-stride address of +0x71 field | I |
| 0x7000417278 | address of +0x271 field in 0x354-stride row | I |
| 0x70004172a8 | column 0..2, 0x40-stride address of +0x291 field | I |
| 0x70004172ec | index at most 6 then computes address in 0x40-stride table | I |
| 0x70004173c4 | address of row in 0x40-stride table at +0xea0 | I |
| 0x70004173ec | returns record at +0xea8 for index 0..9 else default +0xc29 | I |
| 0x7000417414 | returns record at +0xeb0 for index 0..0xe else default | I |
| 0x700041743c | returns record at +0xeb8 for index 0..6 else default | I |
| 0x7000417464 | indexes 128-byte records at +0xed8, checks index <= 0x46 | I |
| 0x700041748c | bounds-checks index against 0x3a then indexes table at +0xee0 | I |
| 0x70004174e0 | bounds-checks index <= 0x3a, loads +0xee0, returns index==0 test | I |
| 0x7000417520 | parses frontend/rtts/Perks.xml with atoi, atof and strncpy | C |
| 0x70004199e8 | initialises 0x96-byte record with 0xffff tags and zeros | I |
| 0x7000419a5c | initialises 0xa0-byte record with 0xffff sentinels and zeros | I |
| 0x7000419acc | returns uint16 at +6 for index below count at +4 | I |
| 0x7000419aec | returns uint16 at +0x12 for index below count at +0x10 | I |
| 0x7000419b30 | loads goal arrays at +0xd70..+0xd88 and calls Goals.xml loader | C |
| 0x700041a150 | clears flag at +0xe48 and zeroes 0x30 bytes at +0xf94 | I |
| 0x700041a178 | clears RTTS flags at +0xe38 and +0xe58, calls f_7001c1fb20 | I |
| 0x700041a614 | runs guarded callback f_7000451eb0 through f_700043b2d8 | I |
| 0x700041a700 | guarded update touching global field at 0x64114, returns 0 | I |
| 0x700041a748 | guarded update touching global field at 0x64118, returns 0 | I |
| 0x700041a790 | conditionally calls f_7000451ed0 under f_700043b2d8 guard | I |
| 0x700041a7dc | runs f_7000451ed0 path after guarded load from stack slot | I |
| 0x700041a86c | guarded update touching global field at 0x6411a, returns 0 | I |
| 0x700041a8b4 | clears byte at global+0x36 when f_700043b2d8 guard passes | I |
| 0x700041a910 | clears dword at global+0x38 when guard passes | I |
| 0x700041a96c | writes attribute 0xd06 on object+0x760, logs failures | C |
| 0x700041aa30 | attribute 0xd06 update on +0x760 then goal callback f_7000451ee4 | I |
| 0x700041b36c | validates index <= 5 then queries save state via f_7000452588 | I |
| 0x700041b898 | looks a value up through f_7000452588, returns it or -1 | I |
| 0x700041bf18 | validates index <= 0xb, reads byte at +0xaa9 into out param | I |
| 0x700041c07c | checks state byte at +0xe38 against 0x1d before activity pass | I |
| 0x700041cd50 | walks RTTS entries with f_7000452428, f_7000451fa8, f_7000452588 | I |
| 0x700041ceac | stores value masked to 16 bits in out param when below 0xfe | I |
| 0x700041cefc | fetches evaluation record then calls f_700041d824 and duration helper | C |
| 0x700041cf98 | guarded update touching global field at 0x6411b, returns 0 | I |
| 0x700041cfe0 | resolves attribute 0xd06 from object+0x6c0 then callback chain | I |
| 0x700041d0cc | guarded update touching global field at 0x646d4, returns 0 | I |
| 0x700041d120 | runs f_70004527f8 lookup then dispatches f_700041ddd0 | I |
| 0x700041d240 | iterates slots with f_70004527f8 and f_7000452820, then f_700041ddd0 | I |
| 0x700041d504 | guarded call to duration helper and f_7000451668 | C |
| 0x700041d55c | guarded path reads list at +0x114 and calls f_7000451440 | I |
| 0x700041d6cc | guarded call to f_7000451ef8 after f_700043b2d8 | I |
| 0x700041d718 | guarded update using global 0x6411b then call f_7000451ee4 | I |
| 0x700041d7ec | returns byte from 8-byte table at +0xf09, index 1..3 | I |
| 0x700041d824 | multi-step progress updater across f_7000452390 and f_7000452214 | I |
| 0x700041dae0 | guarded getter calling f_7000452390 | I |
| 0x700041db30 | guarded query of f_7000452588 returning 0xffff sentinel | I |
| 0x700041dba0 | range-checks index <= 5 then forwards to f_700041dc80 | I |
| 0x700041dc80 | iterates entries via f_7000452428 and f_7000451fa8 lookups | I |
| 0x700041ddd0 | dispatches one activity record through f_7000452344 and f_7000452370 | I |
| 0x700041df5c | main RTTS evaluation pass calling f_700041dba0, f_700041d824, f_700041e590 | C |
| 0x700041ed94 | guarded read of captured pointer then attribute call f_700181a6bc | I |
| 0x700041ee20 | guarded attribute read f_700181a6bc inside f_700043b2d8 block | I |
| 0x700041efc4 | returns stored value minus global dword at 0x64114 | I |
| 0x700041f014 | returns byte from 3-entry table at +0xf90 | I |
| 0x700041f034 | returns stored value minus global byte at 0x6411a | I |
| 0x700041f084 | builds a UI panel through f_700040f084, f_7000429710, f_700076b9a4 | I |
| 0x700041f218 | iterates save-state entries via f_7000452428, returns 0 | I |
| 0x700041f7f0 | sums two values obtained through f_7000452390 lookup | I |
| 0x700041f984 | returns table byte selected by case 0..2 and index x1 | I |
| 0x700041fa3c | generic RTTS list query via f_7000452588 and f_70004526c0 | I |
| 0x7000420020 | index-5 based attribute update with f_700181a6fc and f_70006591b8 | I |
| 0x70004203bc | returns uint16 from 20-entry table at +0xf94 | I |
| 0x70004203f0 | returns byte +2 of 30-entry 4-byte records at +0xfbe | I |
| 0x7000420428 | returns byte +4 of 0xa4-stride records at +0xde8 | I |
| 0x70004205ac | returns uint16 from table at +0xe58, index <= 0x1d | I |
| 0x70004205e4 | returns byte +2 of records at +0xe10, index <= 0x1d | I |
| 0x7000420770 | converts int16 field +8 of records at +0xe10 to float | I |
| 0x70004209e0 | returns pointer +0x16 inside record at +0xe10 | I |
| 0x7000420b70 | returns 1.0f after attribute 0xd06 lookup on +0x6c0 | I |
| 0x7000420c0c | builds list panel and calls f_7000420ed0 per item | I |
| 0x7000420ed0 | iterates items comparing indices, calls f_7000429710 and attribute setters | I |
| 0x70004210f8 | validates index <= 0xb, reads byte at +0xafb into out param | I |
| 0x700042125c | stores value masked to 16 bits in out param when below 0xfe | I |
| 0x70004212ac | maps indices 6..11 onto a save-state query via f_7000452588 | I |
| 0x70004217dc | clears byte at global+0x44 when guard passes | I |
| 0x7000421870 | parses Goals.xml goal records with atoi and atof | C |
| 0x7000422ca0 | parses goals with snprintf, atoi, atof then tail-calls f_7000419b1c | C |
| 0x7000424e9c | guarded call to end-of-year summary handler f_7000454b4c | I |
| 0x7000424ee8 | guarded read of byte at +0x64ed, defaulting to 0xff | I |
| 0x7000424f2c | selects pointer between record +0x64ee and default +0xc29 | I |
| 0x7000424f6c | selects pointer between record +0x64fe and default +0xc29 | I |
| 0x7000424fac | guarded read of byte at +0x66, returns boolean | I |
| 0x7000424ff4 | calls f_700043b2d8 with out slot and uses result | I |
| 0x700042502c | guarded call to f_7000454af0 | I |
| 0x7000425068 | guarded call to f_7000454b0c | I |
| 0x70004250a4 | calls f_700043b2d8 with out slot and uses result | I |
| 0x70004250dc | range-checks index <= 2 then queries f_7000454b28 | I |
| 0x7000425160 | calls f_700185c230 then f_7000454b28 for a 3-way value | I |
| 0x7000425230 | updates entries via f_7000454b28 and f_700185c420 in guarded block | I |
| 0x70004253f4 | initialises 0x8c-byte record with 0xff byte and zeros | I |
| 0x700042544c | memsets buffer from field +0xf70 then logs criteria via f_70004254b0 | C |
| 0x7000426ce0 | fills out param from fields +0x930 and +0xf78, returns 1 | I |
| 0x7000426d40 | clamps index to count at +0x930 then scans list at +0x48 | I |
| 0x7000426da8 | attribute 0xd06 update on object+0x760 then f_700185c230 | I |
| 0x7000426eac | returns byte at +0x504 of the attribute 0xd06 record | I |
| 0x7000426f20 | collects attribute 0xd06 and reward values, calls f_7000443de8 | I |
| 0x700042724c | initialises 0x5ff-tagged record and memsets list at +0x5ac | I |
| 0x70004272f4 | selects string +0x507 or +0x527 and tail-calls f_7000416b40 | I |
| 0x7000427360 | builds reward list calling f_7000427530 and f_70004276e0 per entry | I |
| 0x7000427530 | sums reward values from f_700042c610 into a float accumulator | I |
| 0x70004276e0 | sums values from f_700042a840 into a float accumulator | I |
| 0x700042788c | queries list via f_7000458600 then maps entries with f_7000427994 | I |
| 0x7000427994 | classifies f_7000428834 result into kind 4 or bitmask | I |
| 0x7000427c10 | tests each entry with f_700042788c and f_7000427994, ORs results | I |
| 0x7000427f28 | reads uint16 key from f_7000458600 result | I |
| 0x7000428000 | iterates f_7000458644 results accumulating on uint16 key | I |
| 0x7000428250 | clamps index against count at +0x930, scans list at +0x48 | I |
| 0x7000428390 | fills out param with value found through f_7000458600 | I |
| 0x7000428430 | clamps index to count at +0x930 then walks list at +0x48 | I |
| 0x70004285a0 | clamps index to count at +0x930, returns whether match found | I |
| 0x7000428720 | calls f_70004285a0 then writes uint16 to entry+0x2 | I |
| 0x7000428834 | searches list through f_7000458600 and returns found index | I |
| 0x7000428970 | iterates f_7000458644 results calling f_7001859b00 | I |
| 0x7000428d20 | iterates f_7000458644 results calling f_7001859b40, 64-bit compare | I |
| 0x7000429110 | calls f_7000458ad8 when predicate f_7000458c28 holds | I |
| 0x7000429140 | collects attribute records then calls f_7000458c78 and f_7000458d40 | I |
| 0x700042937c | renders two record blocks via f_700042af70 then f_700042cd40 | I |
| 0x7000429710 | queries f_7000458c50 then calls f_7000458d20 | I |
| 0x70004297dc | large per-type dispatcher over f_7000458c50 and f_7000458d40 | I |
| 0x700042a188 | switches over field kinds 0..9 calling f_7000458d20 and f_7000458d40 | I |
| 0x700042a700 | maps a byte kind through f_7000458d00 | I |
| 0x700042a7b4 | range-checks index <= 9 then calls f_7000458d40 | I |
| 0x700042a808 | maps codes 0x83, 0x7d, 0x87 to 0, 1, 2 | I |
| 0x700042a840 | builds one record view, calls f_700042c1d0 and f_700042c4d0 | I |
| 0x700042a9a8 | walks kind-9 records with f_7000458c50 and f_7000458d40 | I |
| 0x700042af70 | huge record renderer ending in tail call f_700076dcb4 | I |
| 0x700042c4d0 | secondary renderer for one record via f_700042c1d0 and f_700183dd60 | I |
| 0x700042c610 | collects fields then calls f_700042d86c and f_700042cd40 | I |
| 0x700042c778 | walks kind-9 records via f_700183eafc with f_7000458c50 and f_7000458d40 | I |
| 0x700042cd40 | big record renderer ending in tail call f_700076df98 | I |
| 0x700042da10 | builds record view via f_700042d86c and f_7001838f3c | I |
| 0x700042db60 | rebuilds 0xf3c-byte team table at +0xf98 and logs maxima | C |
| 0x700042dd60 | reads attribute 0xd06 and dword +0x38 on object+0x760 | I |
| 0x700042df70 | clears field at +0xb6 of +0xfc8 table, calls f_700042ff60 | I |
| 0x700042fb14 | checks id 0xd06 then returns whether value below 0x14d | I |
| 0x700042fba0 | guards id 0xd06 then queries f_7000459874, returns 0 | I |
| 0x700042fbf4 | guards id 0xd06 then queries f_7000459874 | I |
| 0x700042fc48 | returns uint16 from 0x5e-entry table at +0x4e | I |
| 0x700042fc68 | id 0xd06 guard then read through f_7000459830 with out param | I |
| 0x700042fcf4 | returns byte from 3-entry table at +0xbd8 | I |
| 0x700042fd20 | renders one of 0x5e entries via f_700181ab84 and f_700184e4bc | I |
| 0x700042fe50 | maps three-state value through f_700181c83c and f_700184aca0 | I |
| 0x700042ff60 | rebuilds one 0x5e-entry record with memset and attribute reads | I |
| 0x70004301c0 | returns byte from 65-byte records at +0xf98, index <= 0x3b | I |
| 0x70004301e8 | large entry renderer for kinds up to 0xf | I |
| 0x7000430a00 | sums float array entries loaded from +index*4 | I |
| 0x7000430c14 | reads attribute 0xd06 on +0x760 and returns a float | I |
| 0x7000430d90 | reads two attributes on object+0x760 via f_700181a6fc | I |
| 0x7000430eec | tests five dwords at +0xb24, returns 0 or 1 | I |
| 0x7000430f20 | copies 0x18 bytes into +0xb24, shifted by four | I |
| 0x7000430f44 | sums three 17-bit fields at +0xb42 after XOR 1 | I |
| 0x7000430f8c | returns low byte of uint16 table at +0x10, index <= 3 | I |
| 0x7000430fb8 | returns byte from table at +0x18, index <= 3 | I |
| 0x7000430fe0 | returns float from array at +0x10, index <= 3 | I |
| 0x7000431050 | composes f_70004210f8, f_700041fa3c and f_7000420c0c over +0x20 | I |
| 0x7000431120 | finds entry by uint16 key and increments counter at +0xd43 | I |
| 0x7000431260 | matches uint16 key then writes 0xffff into it | I |
| 0x7000431340 | returns uint16 from table at +0x50, index <= 2 | I |
| 0x7000431368 | stores uint16 into table at +0x50, index <= 2 | I |
| 0x7000431388 | returns uint16 from table at +0x58, index <= 1 | I |
| 0x70004313b0 | swaps the two uint16 values at +0xd2a | I |
| 0x70004313c8 | clears +0xd52 then strncpy copies 0x3f bytes | I |
| 0x70004313fc | clears +0xd92 then strncpy copies 0x7f bytes | I |
| 0x7000431440 | sets flag +0x70 to 1, clears +0x78, resets +0x80 record | I |
| 0x70004314a8 | resolves attribute 0xd06 on +0x6c0 and applies setters | I |
| 0x7000431610 | if flag +0x76d set, renders groups via f_700042a840 and f_700042c610 | I |
| 0x7000431d1c | writes attribute when valid else tail-calls error logger f_700183c0c8 | C |
| 0x7000431dec | sets flag at +0x88 then runs f_7000432010 panel rebuild | I |
| 0x7000432010 | rebuilds list: memset then f_70004210f8, f_700041fa3c, f_7000420c0c | I |
| 0x7000432410 | guarded rebuild on flag +0x88 with memset and f_70004314a8 | I |
| 0x7000432860 | full panel rebuild for flag +0x88 with f_70004314a8 | I |
| 0x7000432d3c | queries component 0x13 through f_7001824b74 and state helpers | I |
| 0x7000432e64 | returns boolean from f_700181a7e8 when flag +0x76c <= 2 | I |
| 0x7000432ebc | attribute 0xd06 read on +0x760 then rebuild f_70006b9bc0 | I |
| 0x7000432f40 | resolves attribute 0xd06 then calls f_700072e860 with +0x1c | I |
| 0x700043300c | stores byte at +0xe19 when index <= 2 | I |
| 0x7000433028 | follows attribute 0xd06 pointer and stores one byte | I |
| 0x700043306c | walks the object pointer chain and applies f_70018450e8 | I |
| 0x7000433234 | when flag +0xe1a set, runs player removal path and clears it | C |
| 0x70004332b8 | when flag +0xe1b set, runs f_7000436d28 removal and clears it | C |
| 0x700043331c | returns 1 after attribute 0xd06 lookup through f_700181a81c | I |
| 0x70004333b0 | iterates f_700044b304 results applying f_700044b1e0 | I |
| 0x7000433510 | switches on team byte at +0x770 and builds the team list | I |
| 0x7000433a60 | checks flag at +0x1f8 then calls f_70017ccc58 and f_70017ccc88 | I |
| 0x7000433ff0 | returns byte at +0x200, falling back to byte at +0xc90 | I |
| 0x7000434014 | sets flag at +0x208 then runs f_7000434098 player swap | I |
| 0x7000434098 | player swap: attribute 0xd06, f_7000725020, error log f_700073c220 | C |
| 0x70004344c8 | guarded call f_7000455638 then f_700040f9c0 | I |
| 0x7000434518 | when f_7000455638 succeeds, zeroes the returned record | I |
| 0x7000434548 | loads player record and applies f_7000455880 and f_70004557d0 | I |
| 0x70004346c4 | sets a player field via f_7000455880 with 1 and 7 | I |
| 0x700043472c | player reset: f_7000455860, f_7000455880 then f_70004348a8 and f_7000434950 | I |
| 0x70004348a8 | sets byte at +0x214 to 0xff then calls f_7000434b54 | I |
| 0x7000434950 | updates player via f_70006b3c50 and f_700078d4d0 | I |
| 0x7000434b0c | clears +0x230 and copies byte +0x22e to +0x233 | I |
| 0x7000434b54 | attribute 0xd06 fetch then f_7000753628 dispatch | I |
| 0x7000434d78 | walks player pointer, calls f_700043306c and f_7000663cb4 | I |
| 0x7000435034 | attribute 0xd06 lookup then f_700043f3e0 on the record | I |
| 0x70004350a0 | largest RTTS panel builder, ends tail-calling f_700183bb94 | I |
| 0x700043663c | builds stats view, stores dword at +0x24, calls f_70018263f8 | I |
| 0x7000436cf8 | when f_7000455638 succeeds, memsets the returned record | I |
| 0x7000436d28 | removes player from team, logging via f_70007a77a0 on failure | C |
| 0x7000436f04 | zeros local, resolves record via f_7000455638, applies id 0xd06 | I |
| 0x7000436f4c | returns record field, 0xffff when f_7000455638 lookup fails | I |
| 0x7000436f98 | returns record field, 0xffff fallback after f_7000455638 lookup | I |
| 0x7000436fe4 | reads record field through f_7000455638, defaults 0xffff | I |
| 0x7000437030 | reads record field through f_7000455638, defaults 0xffff | I |
| 0x700043707c | reads record field through f_7000455638, defaults 0xffff | I |
| 0x70004370c8 | reads record field, 0xffff fallback, 18 hidden ops | I |
| 0x7000437138 | returns two words of record fetched by f_7000455638 | I |
| 0x7000437178 | returns two words of record fetched by f_7000455638 | I |
| 0x70004371b8 | returns pair derived from f_7000455638 record, two ops | I |
| 0x70004371ec | returns pair derived from f_7000455638 record, two ops | I |
| 0x7000437220 | writes 0xffff into record dword at +0x228 | I |
| 0x7000437254 | reads byte +0x22a, dispatches f_7000434014 with 5 and byte | I |
| 0x70004374d4 | returns record byte at +0x217, zero when absent | I |
| 0x7000437514 | converts record byte +0x20e to float, tails f_7000574c40 | I |
| 0x70004375a0 | calls f_7000943fa0 then tail-calls f_700043b438 | I |
| 0x70004375c0 | resolves object at +0x6c0 by id 0xd06, tails f_7000a86230 | I |
| 0x7000437690 | large builder: resolves id 0xd06 then calls f_700073d4d0 | I |
| 0x7000437c18 | frees pointer at +0 and tails f_700183bb94 with zero | I |
| 0x7000437c50 | big init storing self pointer with tag bits at +0x74 | I |
| 0x70004381b0 | resets three sub-objects, publishes id 0xd06, returns 1 | I |
| 0x7000438240 | schedules amateur celebration, stores dword at +0x70 | I |
| 0x7000438370 | checks f_700040f21c, resolves +0x6c0 record with id 0xd06 | I |
| 0x7000438470 | memsets buffer then computes comparison bytes via f_700183e8e0 | I |
| 0x70004386b0 | memsets buffer then computes comparison bytes via f_700183eafc | I |
| 0x70004388f0 | tests f_7000438470 output byte against zero | I |
| 0x7000438930 | tests f_70004386b0 output byte against zero | I |
| 0x7000438970 | builds -1.0 default object via f_700043d320, stores at +0x70 | I |
| 0x7000438a50 | iterates collection with f_700044b304 and f_700044b1e0 | I |
| 0x7000438b90 | iterates collection, formats each value with percent 1.2f | I |
| 0x7000438d10 | iterates collection converting elements through f_700183eafc | I |
| 0x7000438e60 | iterates collection, formats floats with percent 1.2f into buffer | I |
| 0x7000439010 | runs f_7000449ac8 and f_700076c1e0, tails f_700043e8d4 | I |
| 0x7000439040 | sets up widgets then tails f_7001824c18 with 0x1c | I |
| 0x7000439130 | returns early when byte +0x990 is zero, else large update | I |
| 0x7000439390 | reads dword at record+0x61a8, returns zero when absent | I |
| 0x70004393e0 | subtracts f_700040fa48 result from record word +0x32 | I |
| 0x7000439430 | iterates entries, calls f_700070ee58 and f_70004397b8 | I |
| 0x7000439610 | begins collection scan via f_700044d4c8, returns zero | I |
| 0x7000439678 | begins collection scan via f_700044d4c8, returns zero | I |
| 0x70004396e4 | begins collection scan via f_700044d4c8, returns zero | I |
| 0x7000439750 | scans collection via f_700044d4c8 and f_700044d524 | I |
| 0x70004397b8 | large schedule scan ending in f_700044a888 reset | I |
| 0x7000439ba0 | returns whether record byte +0x30 is nonzero | I |
| 0x7000439be8 | resets record via f_700043b2d8, runs f_700044b0a4 then f_700044d550 | I |
| 0x7000439cbc | large RTTS builder, calls f_70007695f8 and f_700073f854 | I |
| 0x700043a2b4 | packs two flag fields into halfword at +0x8 | I |
| 0x700043a5e8 | returns record byte +0x30, zero when absent | I |
| 0x700043a628 | scans collection via f_700044d4c8, returns constant zero | I |
| 0x700043a690 | counts entries until f_700044d524 reports end | I |
| 0x700043a734 | scans collection via f_700044d4c8, returns zero | I |
| 0x700043a7a4 | scans collection via f_700044d4c8, returns zero | I |
| 0x700043a80c | guards element count <= 2 then updates goal record | I |
| 0x700043a978 | scans collection then applies f_700044d4f8 to result | I |
| 0x700043a9cc | scans collection then applies f_700044d4f8 to result | I |
| 0x700043aa30 | returns early when flag +0xe4c clear, else large update | I |
| 0x700043ac40 | clears five fields from +0xf58 to +0xf68, tails f_700043ac90 | I |
| 0x700043ac90 | vtable slot 52: tails f_7000df0950 on this+0xe58 | I |
| 0x700043acc0 | rebuilds manager through f_700044d458, tails f_700043b1a8 | I |
| 0x700043af9c | clears packed fields at +0 to +0x5c via f_700044d564 | I |
| 0x700043b070 | installs self-relative pointers at +0x6510 and +0x6205c | I |
| 0x700043b1a8 | resets sub-objects at +0x34 and +0x40, tails f_70004571c0 | I |
| 0x700043b2d8 | loads singleton at this+0xe50 into out param, returns nonnull | I |
| 0x700043b308 | loads singleton at this+0xe50 into out param, returns nonnull | I |
| 0x700043b338 | clears run of singleton pointers starting at +0x2b8 | I |
| 0x700043b3d8 | copies 12-byte value from x1 into this+0x34 | I |
| 0x700043b3ec | duplicates 12-byte value from +0x34 to +0x40 | I |
| 0x700043b400 | lazily constructs the +0xe50 singleton via f_700043acc0 | I |
| 0x700043b438 | destroys the +0xe50 singleton then zeroes the pointer | I |
| 0x700043b470 | calls f_7000454ab0 on +0x50 then long f_7000574c40 path | I |
| 0x700043d240 | zeros reward counters then loads MilestoneRewards.xml via f_700043c3c0 | C |
| 0x700043d2b0 | clears byte in array at this+0xe5b indexed by x0 | I |
| 0x700043d2cc | tests byte array at +0x818 for index x0 | I |
| 0x700043d2fc | returns pointer this+0xe60 through out param | I |
| 0x700043d320 | RTTS entry resolving +0x6c0 record and manager update | I |
| 0x700043d4ec | large RTTS player update calling f_700183aad4 and f_70004573d8 | I |
| 0x700043daa0 | resolves record via f_700043b2d8 then calls f_70004573d8 | I |
| 0x700043db00 | applies record from f_700043b308 to manager via f_7000453408 | I |
| 0x700043dbb0 | applies record via f_7000453408 and f_7000452c5c | I |
| 0x700043dca0 | resolves two ids then reapplies record and f_7000452c5c | I |
| 0x700043dde0 | reapplies record with f_7000453408 and f_700185c230 | I |
| 0x700043dec0 | reapplies record with f_7000453408 and f_700185c230 | I |
| 0x700043dfa0 | resolves ids then reapplies via f_7000452c5c | I |
| 0x700043e0d0 | resolves ids and reapplies including f_700185c230 | I |
| 0x700043e210 | resolves two ids then applies f_7000453408 | I |
| 0x700043e310 | updates profile through f_700066cdf0 and f_700066c9b4 | I |
| 0x700043e518 | triggers client mission for non-negative id, calls f_7000a317ec | C |
| 0x700043e614 | forwards dword at +0x808 to f_700043e518 with 0 | I |
| 0x700043e628 | forwards dword at +0x80c to f_700043e518 with 1 | I |
| 0x700043e63c | applies record byte through f_7000459f0c | I |
| 0x700043e68c | applies record via f_7000459ec4 with extra argument | I |
| 0x700043e6e8 | applies record via f_7000459f0c and f_7000459ec4 | I |
| 0x700043e75c | sets 0x1a0cc bitfield through f_700043b308 out pointer | I |
| 0x700043e7a4 | looks up record via f_700043b2d8 and returns marker | I |
| 0x700043e7e0 | writes 0x1a0d0 bitfield via f_700043b308 out pointer | I |
| 0x700043e828 | applies record pair via f_7000459fc4 | I |
| 0x700043e884 | applies record via f_7000459fe4 | I |
| 0x700043e8d4 | large update applying f_700045a0cc and f_700045a0f4, clears +0x4 | I |
| 0x700043eb34 | resolves record via f_700043b2d8, returns six-op result | I |
| 0x700043eb7c | applies record then calls f_700045a0cc with x1 | I |
| 0x700043ebec | applies record then calls f_700045a0f4 with x1 | I |
| 0x700043ec60 | large attribute apply with no-attribute error log | C |
| 0x700043f180 | clears 11 bytes at this+0xe75 field block | I |
| 0x700043f260 | resolves record via f_700043b2d8, conditional clear inside | I |
| 0x700043f2c0 | applies record then calls f_700045a034 | I |
| 0x700043f324 | applies record then calls f_700045a004 | I |
| 0x700043f388 | resolves record then calls f_700045a064 with three args | I |
| 0x700043f3e0 | resolves record then calls f_7000459f5c | I |
| 0x700043f430 | guards index <= 0x3f then applies f_7000459f80 | I |
| 0x700043f498 | guards index <= 0x3f then applies f_7000459fa8 | I |
| 0x700043f4e4 | long attribute write spanning f_7000459f0c, f_7000459fc4, f_7000400110 | I |
| 0x700043f9b0 | writes 0x1a0d2 bitfield via f_700043b2d8 out pointer | I |
| 0x700043fa00 | maps argument in 0x20..0x37 then matches f_700045a064 | I |
| 0x700043fad0 | handles attribute around 0x12, frees object then reapplies | I |
| 0x700043fc70 | loops ids from 0x1a076 applying f_700045a098 | I |
| 0x700043fd90 | resolves record via f_700043b2d8, returns five-op result | I |
| 0x700043fdd0 | zero-fills 0x43-byte struct, sets byte +2 to 0xff | I |
| 0x700043fe00 | clears stat block, loads attributes, logs amounts via f_7000441c60 | C |

</details>
<details>
<summary>0x7000440000 – 0x700047ffff · 650 functions</summary>

| Address | Role | Tag |
|---|---|---|
| 0x7000440124 | zeroes three 16-bit counters at +0x938, +0x940, +0x948 | I |
| 0x700044018c | returns 16-bit field at stat block +0x12c2 | I |
| 0x70004401d0 | large stat rebuild, resolves +0x6c0 and writes attributes | I |
| 0x7000440798 | builds small value struct and applies via f_700044484c | I |
| 0x700044083c | applies zeroed 8-byte key through f_700044484c | I |
| 0x7000440868 | applies 12-byte key via f_7000446bec, f_7000446a70, f_700044484c | I |
| 0x7000440904 | looks up stat entry and applies via f_7000e23ca0 | I |
| 0x70004409a0 | only when byte at +0x48 nonzero, applies f_7000e23ca0 | I |
| 0x7000440a10 | guards index <= 0x3a then applies f_700045c87c | I |
| 0x7000440a70 | resolves stat record via f_700045c724 and returns value | I |
| 0x7000440aa4 | resolves stat record via f_700045c724, no callee use | I |
| 0x7000440adc | resolves +0x760 object by id, releases via f_700183bb94 | I |
| 0x7000440b40 | increments 16-bit counter at stat block +0x12c0 | I |
| 0x7000440b88 | returns 16-bit element x0 of 0x44-stride array at +0x928 | I |
| 0x7000440bb0 | returns byte +2 of 0x44-stride entry at +0x928 | I |
| 0x7000440bd8 | returns entry+3 at +0x928, null past index 0x10b | I |
| 0x7000440bf8 | stat update via f_700045c858 then f_7000420b70 | I |
| 0x7000440cc0 | large stat recompute resolving +0x6c0 and calling f_700041d0cc | I |
| 0x7000443bb0 | guards index <= 0x3a then applies f_700045c858 | I |
| 0x7000443c04 | returns byte at stat block +0x12c8 | I |
| 0x7000443c48 | returns byte at stat block +0x12c9 | I |
| 0x7000443c8c | returns byte at stat block +0x12ca | I |
| 0x7000443cd0 | returns byte at stat block +0x12cb | I |
| 0x7000443d14 | returns byte at stat block +0x12cc | I |
| 0x7000443d58 | returns byte at stat block +0x12cd | I |
| 0x7000443d9c | returns record word, 0xffff fallback via f_700045c754 | I |
| 0x7000443de8 | applies dynamic_source_id stat via f_7000e23ca0 | C |
| 0x7000443f18 | reads stat record then applies through f_7000e23ca0 | I |
| 0x7000443fec | awards token progress points through f_7000444050 hook | C |
| 0x7000444808 | when byte +0xf84 set, resolves stat record | I |
| 0x700044484c | applies stat change when both object and key nonnull | I |
| 0x70004449b0 | applies stat change via f_700045c858 and f_700045c87c | I |
| 0x7000444a14 | long stat path reading the +0x12c8 counter area | I |
| 0x7000444e70 | large batting update via f_700045dd24 and f_700044794c | I |
| 0x7000445424 | builds stat buffer with 0xff default, applies f_700043f324 | I |
| 0x70004455fc | pitch repertoire update calling f_700043fad0 and f_70017d2cc8 | I |
| 0x70004458cc | pitch repertoire rebuild using f_7000445424 and f_70017d2cc8 | I |
| 0x70004459d8 | maps region ids near 0x20 to 0x2c to 1, 0 or 0xff | I |
| 0x7000445a10 | large table build reading 16-bit indexed entries | I |
| 0x7000445cc0 | guards id <= 0x37 then tails f_7000445a10 | I |
| 0x7000445d50 | pitch update via f_70017d2cc8 and f_70017d2d50 | I |
| 0x7000446900 | scans map via f_700045a884 and f_700045a940, applies f_70018128c0 | I |
| 0x70004469bc | scans map via f_700045a854 and f_700045a914, applies f_70018128c0 | I |
| 0x7000446a70 | reads map entry then calls f_7001862594 | I |
| 0x7000446bec | reads map entry then calls f_7001862710 | I |
| 0x7000446d68 | reads map entry then calls f_7001862594 | I |
| 0x7000446de0 | builds 0x180-byte stack buffer for object at +0x998 | I |
| 0x7000446f00 | resolves map entry then chains f_700045a940 and f_70004469bc | I |
| 0x7000446fc0 | builds buffer, stores out dword, applies f_70004469bc | I |
| 0x70004470bc | builds buffer then applies through f_70004469bc | I |
| 0x700044717c | builds buffer, reads flag via f_700184b3a0 | I |
| 0x7000447240 | builds buffer then branches to f_7000447390 or f_700044753c | I |
| 0x7000447390 | fills table entries from f_700183f6e4 and f_700183eafc values | I |
| 0x700044753c | accumulates floats and applies via f_70004469bc | I |
| 0x7000447838 | iterates two maps via f_700045a854 and f_700045a8b4, calls f_7001861e10 | I |
| 0x70004478f4 | resolves map entry and calls f_700045acdc | I |
| 0x7000447924 | returns low bit of f_700045dd24 result | I |
| 0x700044794c | runs f_700045dd24 into out pointer, false when null | I |
| 0x70004479b4 | large stat summary computing rates via f_700045cb58 and f_7000448308 | I |
| 0x7000448308 | increments dword at +0x44 of pooled node | I |
| 0x7000448520 | iterates stat tables via f_700045dcf4 and f_700045dd98 | I |
| 0x7000448b00 | computes absolute 16-bit value, writes dword and halfword fields | I |
| 0x7000448d04 | zeroes 24 bytes at +0x9a4 and byte at +0xf85 | I |
| 0x7000448d24 | resolves stat record then calls f_700045df88 | I |
| 0x7000448d5c | resolves stat record then calls f_700045dd54 | I |
| 0x7000448d8c | resolves stat record then calls f_700045dd8c | I |
| 0x7000448dc0 | one-time builds a large heap table with operator new[] and memset | C |
| 0x70004499c0 | resolves map entry, writes zero dword through out pointer | I |
| 0x7000449ac8 | seeds pitch mix counts 5 and 3 into controller fields | I |
| 0x7000449b20 | resolves pitch map then applies f_700045ec24 and f_700045ec88 | I |
| 0x7000449b98 | large pitch selection state update via f_700045ec04 | I |
| 0x7000449df0 | returns 16-bit element x0 at +0x14 when count <= 2 | I |
| 0x7000449e84 | resolves pitch map via f_700045ebb4 then f_700045ebe4 | I |
| 0x7000449ed8 | returns mode dword at pitch record +0xc, default 8 | I |
| 0x7000449f60 | returns byte +4 of pitch record, default 0xff | I |
| 0x7000449fe8 | returns float at +0x10 of pitch record, default 1.0 | I |
| 0x700044a06c | returns dword +8 of pitch record, default 3 | I |
| 0x700044a0f4 | tests mode at +0x9c8 against 2, then reads flag +0xf88 | I |
| 0x700044a16c | tests AI mode at +0x9c8 equals 0 or 3 | I |
| 0x700044a188 | guards index <= 8 then merges two 16-bit halves | I |
| 0x700044a280 | splits packed dword at +0x1a after checking mode +0xd90 | I |
| 0x700044a384 | returns dword at pitch record +0, zero when mode wrong | I |
| 0x700044a40c | dispatches on argument 0x11 with 307-op body, calls two helpers | I |
| 0x700044a888 | sets byte +0xb to 0xff, calls ctor then dtor | I |
| 0x700044a8bc | writes 0xff to byte +0xb then tail-calls cleanup | I |
| 0x700044ab84 | guards null and index, reads +0x0 header, calls field helper | I |
| 0x700044b074 | writes 0xffffffff at +0xb after ctor, runs dtor | I |
| 0x700044b0a4 | zeroes byte +0xe and writes 0xffff at +0xb | I |
| 0x700044b194 | bounds-checks index 2, writes x2+index*0x25 to out | I |
| 0x700044b1e0 | writes x2+index*0x25 record address when index ≤ 2 | I |
| 0x700044b22c | reads 32-bit entry at record+0x6240 for index ≤ 2 | I |
| 0x700044b260 | compares byte indices against 1 and 9, returns 0/1 | I |
| 0x700044b2a0 | stores low bit of x3 at array+index+1 | I |
| 0x700044b2d4 | loads 64-bit field +0x20 into out param, returns flag | I |
| 0x700044b304 | copies 64-bit field +0x20 through out pointer, returns flag | I |
| 0x700044b334 | zeroes array at +0x5e90 when kind==3, else calls helper | C |
| 0x700044b35c | picks array by kind==3 then forwards to string helper | I |
| 0x700044b3a0 | stores 32-bit x2 at table+index*0x94+0x5fd8 | I |
| 0x700044b3c0 | sets flag words at +0x61a8 and +0x6368, reads +0xda8 | I |
| 0x700044b460 | formats 0x20 bytes at object+0x48 through writer | I |
| 0x700044b6a0 | large self-recursive record routine calling puts and field helpers | C |
| 0x700044b938 | stores byte x1 at +0x0 when value ≤ 1 | I |
| 0x700044b950 | loops 0x156 times constructing 0x14-byte records | I |
| 0x700044b9a0 | resets big record: flags +0x1b58, byte +0x1ab8, rebuilds entries | I |
| 0x700044be00 | reads six fields into descriptor through f_7000df0* helpers | I |
| 0x700044bfd4 | stores byte at +0x1ad8 when index ≤ 29 | I |
| 0x700044bfec | stores byte at +0x1ab9+index when index ≤ 23 | I |
| 0x700044c008 | stores byte at +0x1ad9+index when index ≤ 29 | I |
| 0x700044c024 | stores 16-bit at +0x1af8+index*2 for index ≤ 18 | I |
| 0x700044c03c | stores 16-bit at +0x1b1e+index*2 for index ≤ 18 | I |
| 0x700044c054 | reads byte at +0x1ab9+index when index ≤ 23 | I |
| 0x700044c078 | reads byte at +0x1ad9+index when index ≤ 29 | I |
| 0x700044c09c | reads 16-bit at +0x1af8+index*2 for index ≤ 18 | I |
| 0x700044c0bc | reads 16-bit at +0x1b1e+index*2 for index ≤ 18 | I |
| 0x700044c0dc | writes address of 16-bit array element to out, returns 1 | I |
| 0x700044c128 | reads byte +0x1b44 then formats three fields via writer | I |
| 0x700044c4c0 | large schedule record routine writing fields and calling puts | C |
| 0x700044c954 | clears record words +0x0..+0x8 and initialises sub-object | I |
| 0x700044c9a0 | clears record and sets 0xffff sentinels at +0x8 and +0xc | I |
| 0x700044c9d8 | stores pointer through out param, returns non-null flag | I |
| 0x700044c9ec | stores object+0x8 through out param, returns flag | I |
| 0x700044ca04 | follows +0x290 pointer and formats 0x20 bytes at +0x268 | I |
| 0x700044ca80 | serialises record fields, tagging 64-bit value at +0x30 | C |
| 0x700044cd80 | serialises fields then formats 0x20 bytes at +0x2e0 | C |
| 0x700044d0b0 | contract-offer record routine with puts and field helpers | C |
| 0x700044d458 | initialises three 0x10-byte sub-records at +0x0/+0x10/+0x20 | I |
| 0x700044d498 | initialises three sub-records, clears byte +0x30 | I |
| 0x700044d4c8 | loads 64-bit field +0x2b8 into out pointer | I |
| 0x700044d4f8 | returns address of 16-byte element for index ≤ 2 | I |
| 0x700044d524 | second copy of element address for 16-byte array | I |
| 0x700044d550 | sets kind byte +0x30 and clears word at +0x0 | I |
| 0x700044d7c0 | writes fields +0x10/+0x30/+0x38 then flushes | I |
| 0x700044d900 | batter-count-status record routine with puts and field writers | C |
| 0x700044de80 | initialises sub-objects at 4-byte strides up to +0x5c | I |
| 0x700044df54 | looks up entry at +0x370, returns flag through out param | I |
| 0x700044dfb0 | duplicate +0x370 lookup with out param and loop | I |
| 0x700044e00c | reads +0x370 entry and formats 0x20 bytes at +0x3e0 | I |
| 0x700044e090 | large self-recursive record routine calling puts and writers | C |
| 0x700044e318 | zeroes 0x80 bytes of object from +0x0 to +0x70 | I |
| 0x700044e33c | second copy of the 0x80-byte zeroing routine | I |
| 0x700044e360 | stores 32-bit value in array element for index ≤ 31 | I |
| 0x700044e378 | reads 32-bit array element for index ≤ 31 | I |
| 0x700044e398 | reads 32-bit table entry at +0xe28 by byte index | I |
| 0x700044e3c0 | reads entry at +0xe68 and writes tagged value to +0x30 | I |
| 0x700044e460 | record routine over many f_7000df0* field helpers and puts | C |
| 0x700044e738 | zeroes 0x48-byte record and its flag byte at +0x48 | I |
| 0x700044e754 | duplicate 0x48-byte record clear with flag byte | I |
| 0x700044e770 | loads 64-bit field +0x3e8 into out pointer | I |
| 0x700044e7a0 | loads +0x3e8 field into out pointer, returns flag | I |
| 0x700044e7d0 | zeroes record then copies at most 0x27 bytes | C |
| 0x700044e7ec | copies 0x20 bytes into field at +0x10 after clearing | C |
| 0x700044ed40 | very large field reader over five f_7000df0* helpers | I |
| 0x7000450b20 | constructs object, clearing +0x8 and calling three init helpers | I |
| 0x7000451440 | calls f_7000451668 for indices 0 through 0xb | I |
| 0x70004514e4 | resets sub-records at +0x5c0 through +0x6ac | I |
| 0x7000451640 | clears +0x0 then runs both initialisation helpers | I |
| 0x7000451eb0 | stores 32-bit id at +0x0 with 16-bit mirror at +4 | I |
| 0x7000451ed0 | stores byte at +0x6 when value ≤ 99 | I |
| 0x7000451ee4 | stores byte at +0x7 when value ≤ 8 | I |
| 0x7000451ef8 | stores byte at +0x5c0 when value ≤ 40 | I |
| 0x7000451f0c | bounds-checks two indices then stores byte at +0x546 | I |
| 0x7000451fa8 | stores byte into 6-byte-element table at +0x2e6 | I |
| 0x70004520d8 | stores 16-bit into 6-byte-element table at +0x2e8 | I |
| 0x7000452214 | stores 16-bit into 6-byte-element table at +0x2ea | I |
| 0x7000452344 | stores 16-bit element at +0x5c4 with range check | I |
| 0x7000452370 | stores 16-bit element at +0x5c6 by index | I |
| 0x7000452390 | reads byte at +0x546 or +0x2e4 by kind | I |
| 0x7000452428 | reads byte from 6-byte-element table at +0x2e6 | I |
| 0x7000452588 | reads 16-bit indexed entry defaulting to 0xffff | I |
| 0x70004526c0 | duplicate 16-bit indexed reader with 0xffff default | I |
| 0x70004527f8 | reads 16-bit element at +0x5c4, default 0xffff | I |
| 0x7000452820 | clears element: byte 0 and 0xffff at +2 | I |
| 0x7000452858 | resets 6-byte element then tail-calls f_7000452880 | I |
| 0x70004528f0 | large record routine with puts plus five field helpers | C |
| 0x7000452c30 | builds record from seven arguments across +0x0..+0xf | I |
| 0x7000452c5c | reads 16-bit field at +0x4/+0x6 by index | I |
| 0x7000452f10 | reads fields via f_7000df0* and tags value at +0x30 | I |
| 0x70004530c0 | highlight-data record routine with puts and field writers | C |
| 0x70004533a0 | loops constructing 0x10-byte elements, clears word at +0xffa | I |
| 0x70004533e4 | returns address of 16-byte element when index < 0xff | I |
| 0x7000453408 | second copy of 16-byte element address for index < 255 | I |
| 0x7000453430 | loops over 0x10-byte elements calling f_7000452c54 | I |
| 0x70004539a0 | reads fields with six f_7000df0* helpers, x2=0x14 | I |
| 0x7000453e00 | very large constructor memsetting regions at +0x5fd8 and +0x18 | C |
| 0x7000454960 | constructor clearing object bytes and region at +0x5fd8 | C |
| 0x7000454ab0 | fills pointer array at +0x5e88 with x0+0x18 in loop | I |
| 0x7000454af0 | copies at most 15 bytes into field at +0x649e | C |
| 0x7000454b0c | copies at most 15 bytes into field at +0x64ae | C |
| 0x7000454b28 | reads 32-bit table entry at +0x5fd8 by index ≤ 112 | I |
| 0x7000454b4c | reads 32-bit table entry at +0x6404 by index ≤ 36 | I |
| 0x7000455160 | large field routine using six f_7000df0* helpers | I |
| 0x7000455638 | loads 64-bit field +0xc28 into out pointer | I |
| 0x7000455668 | copies +0xc28 field through out pointer with flag | I |
| 0x7000455698 | memsets two regions and initialises sub-object at +0x148 | C |
| 0x7000455740 | constructor writing 0x1e00 limits, clears +0x1d8 to +0x217 | C |
| 0x70004557e4 | stores masked 16-bit value into array at +0x1b0 | I |
| 0x7000455800 | stores 16-bit element at +0x1dc for index ≤ 9 | I |
| 0x7000455818 | stores 16-bit element at +0x1ee for index ≤ 9 | I |
| 0x7000455830 | reads +0x1b0 element and forwards to f_700181a81c | I |
| 0x7000455860 | reads byte array element at +0x204 by index | I |
| 0x7000455880 | stores byte into array at +0x204 by index | I |
| 0x7000455898 | reads 16-bit element at +0x1dc by index | I |
| 0x70004558b8 | reads 16-bit element at +0x1ee then clears record tail | I |
| 0x70004558e8 | clears 0x18-byte record words then tail-calls f_7000455910 | I |
| 0x7000455be0 | reads fields, writes +0x18 tag and 16-bit +0x10 | I |
| 0x7000455d58 | out-param lookup bounded by value 0xd06 | I |
| 0x7000455dc0 | second out-param lookup with 0xd06 bound | I |
| 0x7000455e30 | loops 0xd07 times resetting elements via f_70004558e8 | I |
| 0x70004560b0 | large record routine with puts and five field writers | C |
| 0x7000456e68 | initialises three sub-records then runs remaining helpers | I |
| 0x700045700c | resets three sub-records and word at +0x100 | I |
| 0x7000457128 | resets sub-records at +0x102..+0x10a and byte +0x13e | I |
| 0x70004571c0 | clears +0x100 and +0x13e then runs both resets | I |
| 0x70004571ec | resets sub-records at +0x112..+0x11a and byte +0x13e | I |
| 0x7000457264 | stores byte at +0x100 when value ≤ 32 | I |
| 0x7000457278 | stores byte at +0x13e when value ≤ 11 | I |
| 0x700045728c | stores 32-bit into 8-byte-element array at object+0x0 | I |
| 0x70004572a8 | stores byte at element+0x4, index ≤ 31, value ≤ 10 | I |
| 0x70004572cc | stores byte in array at +0x102 for index ≤ 14 | I |
| 0x70004572f0 | stores 16-bit element at +0x104 for index ≤ 14 | I |
| 0x7000457308 | returns address of 8-byte element for index ≤ 31 | I |
| 0x7000457334 | returns address of byte element at +0x102 | I |
| 0x7000457364 | reads 32-bit word from 8-byte-element array | I |
| 0x7000457388 | reads byte at element+0x4 in 8-byte array | I |
| 0x70004573a8 | reads byte at +0x104 in 4-byte-element array | I |
| 0x70004573dc | looks up index in table at +0xfc0 and bit-tests word | I |
| 0x70004575a4 | reads table byte at +0xfe2 then formats bytes at +0x460 | I |
| 0x70004577f0 | large record routine with puts and five field helpers | C |
| 0x7000457cd0 | reads four fields via f_7000df0* helpers, x2=5 | I |
| 0x7000457df8 | memsets 0x2c4 bytes and initialises field at +0x384 | C |
| 0x7000457e74 | duplicate 0x2c4-byte clear and +0x384 initialisation | C |
| 0x7000457ef0 | reads float from table indexed by two arguments, default 0.0 | I |
| 0x7000457f24 | zeroes float entry in 3-wide table by two indices | I |
| 0x7000457f54 | reads byte at +0x2c4 indexed by two values, default 0xff | I |
| 0x7000457f84 | stores byte at +0x2c4 indexed by two values | I |
| 0x7000457fac | tests byte at +0x3b0 by index, returns 0 or 1 | I |
| 0x7000457fec | stores byte at +0x3b0 indexed by two values | I |
| 0x7000458020 | tests byte at +0x461 by index, returns flag | I |
| 0x7000458048 | stores low bit at +0x461 by index | I |
| 0x7000458064 | tests byte at +0x49c by index, returns flag | I |
| 0x700045808c | stores bit at +0x49c then writes three tagged fields | I |
| 0x7000458120 | large record routine with puts and field writers | C |
| 0x70004585c4 | initialises four sub-records at 4-byte strides up to +0x10 | I |
| 0x7000458600 | returns pointer to element in 4-entry table | I |
| 0x7000458644 | second 4-entry table lookup then long body | I |
| 0x7000458900 | reads fields via five f_7000df0* helpers and stores | I |
| 0x70004589ec | constructor: two sub-objects, memset, then f_7000458ad8 | C |
| 0x7000458ad8 | sets up object at +0x518, stores dword at +0x44 | I |
| 0x7000458c28 | copies non-null pointer from +0x238 to out param | I |
| 0x7000458c50 | second copy of +0x238 pointer read with flag | I |
| 0x7000458c78 | computes element address base+index*stride+0x48 | I |
| 0x7000458cbc | duplicate element address computation at +0x48 | I |
| 0x7000458d00 | reads byte at +0x1 by index ≤ 9 | I |
| 0x7000458d20 | reads 16-bit at +0xc by index ≤ 9 | I |
| 0x7000458d40 | reads 32-bit at +0x20 by index ≤ 9 | I |
| 0x7000458d60 | clamps index to 10 and stores it at +0x0 | I |
| 0x7000458d78 | stores byte at +0x1 by index ≤ 9 | I |
| 0x7000458d90 | stores 16-bit at +0xc by index ≤ 9 | I |
| 0x7000458da8 | stores 32-bit at +0x20 then forwards element at +0x48 | I |
| 0x7000458dec | fills internal pointers at +0x200, +0xb0 and +0xcc | I |
| 0x7000459350 | large record routine with puts and five field writers | C |
| 0x7000459700 | loops 0xd07 times over 4-byte elements | I |
| 0x7000459830 | out-param lookup bounded by value 0xd06 | I |
| 0x7000459874 | second 0xd06-bounded lookup then long body | I |
| 0x7000459c10 | reads fields via f_7000df0* helpers, x2=0x11 | I |
| 0x7000459d4c | zeroes +0x52/+0x55 and reads manager at +0xda8 | I |
| 0x7000459e08 | duplicate reset of +0x52/+0x55 with +0xda8 read | I |
| 0x7000459ec4 | writes value to +0x54 or +0x55 by kind | I |
| 0x7000459f0c | reads byte at +0x54 or +0x55 by kind | I |
| 0x7000459f5c | sets or clears bit x1 in byte +0x58 | I |
| 0x7000459f80 | tests byte at +0x5d by index, returns flag | I |
| 0x7000459fa8 | sets byte at +0x5d to 1 by index | I |
| 0x7000459fc4 | reads byte at +0x4c by index, default 0xff | I |
| 0x7000459fe4 | reads byte at +0x4f by index | I |
| 0x700045a004 | reads byte at +0xc3 indexed by two values | I |
| 0x700045a034 | reads byte at +0x9d indexed by two values | I |
| 0x700045a064 | stores byte at +0xc3 indexed by two values | I |
| 0x700045a098 | stores byte at +0x9d indexed by two values | I |
| 0x700045a0cc | stores byte at +0x4c after two range checks | I |
| 0x700045a0f4 | stores byte at +0x4f then writes words +0x50/+0x70 | I |
| 0x700045a250 | event-date record routine with puts and field writers | C |
| 0x700045a854 | loads 64-bit field +0x918 into out pointer | I |
| 0x700045a884 | getter: loads pointer at +0x918 into out slot, non-null flag | I |
| 0x700045a8b4 | bounds-checked getter for 0x148-stride record at +0xa8 | I |
| 0x700045a8e4 | 0x148-stride record getter with index-under-2 guard | I |
| 0x700045a914 | getter: index under 0x29 into 4-byte array, out slot | I |
| 0x700045a940 | getter: index under 0x29 into 4-byte array, returns 1 | I |
| 0x700045ab04 | initialises three sub-objects via f_700045a10c then tail memset | C |
| 0x700045acdc | zeroes 16-byte blocks at +0x58..+0x98 then memsets | C |
| 0x700045aeb0 | loops 0x5f records of 0x148 bytes, then memset 0x79b8 | C |
| 0x700045af00 | clears 0x5f records of 0x148 bytes with memset | C |
| 0x700045af34 | bounds-checked 0x148-stride getter, returns non-null flag | I |
| 0x700045af68 | 0x148-stride record accessor with large %d-%d body | I |
| 0x700045b3a0 | reads fields through six f_7000df0xxx stream helpers | I |
| 0x700045b680 | deserialises fields via f_7000df0xxx after null and size checks | I |
| 0x700045b930 | reads 0xb entries through f_7000df0xxx stream helpers | I |
| 0x700045bc70 | clears 0x50-stride array elements and tail fields | I |
| 0x700045c724 | getter: loads pointer at +0x9d8 into out slot | I |
| 0x700045c754 | getter for +0x9d8 pointer, non-null flag, 21 callers | I |
| 0x700045c790 | clears 0x20-stride records at +0xc80 and fields +0x12f0 | I |
| 0x700045c804 | copies 16-byte record into slot x0+(x2<<4), bound 0xc7 | I |
| 0x700045c82c | copies 8-byte record into +0xc80 slot, index<<3 | I |
| 0x700045c858 | byte getter LD8[x0+index+0x12ce], bound 0x3a | I |
| 0x700045c87c | byte setter ST8[x0+index+0x12ce], bound 0x3a | I |
| 0x700045c898 | zeroes 12-byte header then tails f_700045c8c0 | I |
| 0x700045c900 | recursive walk emitting fields via f_7000df1d00/1b00 and puts | C |
| 0x700045cb58 | zeroes struct from +0x0 through +0x70 | I |
| 0x700045cb7c | clears fields +0x0..+0x70 then continues nested cleanup | I |
| 0x700045cf40 | deserialises 0x16 fields via f_7000df0xxx, tails f_700045cd80 | I |
| 0x700045d0b0 | resets sub-objects at +0x5ebc and +0x6670, tails f_700045da08 | I |
| 0x700045da08 | clears sub-objects at +0x6670 and +0x5ebc then memset | C |
| 0x700045dcf4 | getter: loads pointer at +0xf98 into out slot | I |
| 0x700045dd24 | getter for +0xf98 pointer used by strike-percent code | I |
| 0x700045dd54 | memsets 0x384 bytes at +0x8784, zeroes +0x5eb4 | C |
| 0x700045dd98 | bounded getter: 16-bit index under 0x3e7, flag x2&1 | I |
| 0x700045dde0 | bounded getter: byte index under 0x95 computes pointer | I |
| 0x700045de1c | bounded getter: byte index under 0x10 computes pointer | I |
| 0x700045de64 | bounded getter: byte index under 0x12 computes pointer | I |
| 0x700045deac | bounded getter: byte index under 0x2 computes pointer | I |
| 0x700045def4 | bounded getter: byte index under 0x4 computes pointer | I |
| 0x700045df3c | stores 16-byte record for 16-bit index under 0x3e8 | I |
| 0x700045df88 | appends record at +0x5eb4 while count under 0x95 | I |
| 0x700045dfc8 | zeroes count and flag then tails f_700045dff0 | I |
| 0x700045e0c0 | serialises D_USER_P_DATA fields via f_7000df1d00 and puts | C |
| 0x700045e560 | loops 0x2ee0 bytes clearing sub-objects via memset and f_700045cb58 | C |
| 0x700045e60c | memsets 0x5dc8 bytes at +0x5dc8 then clears sub-objects | C |
| 0x700045e648 | zeroes 16-byte header then tails f_700045e670 | I |
| 0x700045e790 | recursive field emitter using f_7000df1d00/1b00 and puts | C |
| 0x700045eaac | zeroes struct fields from +0x24 through +0xb0 | I |
| 0x700045eb30 | zeroes struct fields from +0x24 through +0xb0, second variant | I |
| 0x700045ebb4 | getter: loads pointer at +0x118 into out slot | I |
| 0x700045ebe4 | byte-bounded table getter LD32[x0+index<<2], default 5 | I |
| 0x700045ec04 | getter LD32[x0+index<<2+0xd8], index under 8 | I |
| 0x700045ec24 | two-index getter LD32[table + x2*4 + 0x24] | I |
| 0x700045ec5c | setter ST32[x0+index<<2]=x2, index under 8 | I |
| 0x700045ec70 | setter ST32[x0+index<<2+0xd8], index under 8 | I |
| 0x700045ec88 | two-index setter ST32[base+x1*stride+x2*4+0x24] | I |
| 0x700045ecb4 | loops calling f_7000455d58 over x2..x3 range | I |
| 0x700045ed68 | same f_7000455d58 loop over x2..x3 range | I |
| 0x700045ee18 | lookup via f_7000455dc0 then reads LD16[record+0x10] | I |
| 0x700045eef0 | lookup via f_7000455dc0 then reads LD16[record+0x4] | I |
| 0x700045efc8 | forwards lookup result to f_70004558e8 after f_7000455d58 | I |
| 0x700045f080 | tests f_700044e00c then forwards to f_700044de80 | I |
| 0x700045f0b0 | dispatches index under 3 via f_700185c230 and f_700044df54 | I |
| 0x700045f1b4 | dispatches index under 3 calling f_700044dfb0 with vector saves | I |
| 0x700045f2a8 | calls f_700043b2d8 then f_700044b938 when it succeeds | I |
| 0x700045f2e8 | clamps byte to 0..2 around call to f_700043b2d8 | I |
| 0x700045f358 | returns pointer to +0x188 sub-object and non-null flag | I |
| 0x700045f374 | returns +0x188 sub-object, tails f_7001858dac/f_7001858d94 | I |
| 0x700045f3ac | lookup via f_700044e7a0, returns result or fallback +0xc29 | I |
| 0x700045f3e4 | lookup via f_700044e7a0, returns result+0x28 or fallback | I |
| 0x700045f420 | guards on x0 then calls f_700044e770 and f_700044e7d0 | I |
| 0x700045f45c | guards on x0 then calls f_700044e770 and f_700044e7ec | I |
| 0x700045f498 | 16-bit table getter LD16[+0x1c8+index*2], default 0xffff | I |
| 0x700045f4c0 | looks up id 0xd06 in map at +0x6c0 then updates | I |
| 0x700045f5c0 | zeroes 16-byte blocks at [x8+0xc38] through +0x48 | I |
| 0x700045f5e8 | resets [x8+0xc38] then updates sub-objects, tails f_700045fc60 | I |
| 0x700045f638 | walks map entry 0xd06 via f_700075487c and f_7000759044 | I |
| 0x700045f890 | large update of map entry 0xd06 including f_7000def868 | I |
| 0x700045fc60 | map entry 0xd06 update via f_700181ad74 and f_700184e4bc | I |
| 0x700045fdb4 | zeroes struct and sets ST16[x0+0x1f] to 0xff | I |
| 0x700045fe24 | zeroes struct fields from +0x0 through +0x98 | I |
| 0x700045fe70 | zeroes fields including ST16[x0+0x2a], pairs to +0xa8 | I |
| 0x700045fed4 | initialises struct with 0xffff/0xff sentinels at +0x6c | I |
| 0x700045ffd4 | memsets 0x24b8 bytes then loads TrainingFocus.xml | C |
| 0x7000462370 | reads index from LD16[+0x8f0] and tests LD8 at +0x8b0 | I |
| 0x7000462430 | checks 16-bit index against LD16[+0x224] count | I |
| 0x7000462454 | returns whether record byte at index differs from 2 | I |
| 0x7000462498 | returns byte at 0x13c-stride record offset +1 | I |
| 0x70004624e0 | validates index against +0x224 count then long record update | I |
| 0x7000463110 | true when LD8 record byte at index equals 1 | I |
| 0x7000463154 | calls f_70006cda04 then f_70006cf404 after sign check | I |
| 0x700046319c | returns byte at 0x13c-stride record offset +0xb6 | I |
| 0x70004631d8 | guards category and index bits then tails f_7000464824 | I |
| 0x7000464824 | checks byte index against LD8[+0x220] count | I |
| 0x7000464848 | returns whether byte +0x20 of +0x220 entry is set | I |
| 0x700046488c | returns whether byte +0x15 of +0x221 entry is set | I |
| 0x70004648d0 | returns whether byte +0x2b of +0x222 entry is set | I |
| 0x7000464914 | returns byte at 0xbc-stride record for +0x220 index | I |
| 0x7000464950 | compares record byte against member count LD64[+0x8c8] | I |
| 0x700046499c | returns byte at 0xb0-stride record for +0x221 index | I |
| 0x70004649d8 | compares record byte +0xb6 against x1 for valid index | I |
| 0x7000464a20 | returns 1 when argument x0 is zero, else 0 | I |
| 0x7000464a2c | returns byte at 0x13c-stride record base for valid index | I |
| 0x7000464a68 | scans +0x220 table entries and returns selected index | I |
| 0x7000464acc | scans +0x221 table entries and returns selected index | I |
| 0x7000464b30 | looks up member by LD64[+0x8c8] then reads LD16[+0x2] | I |
| 0x7000464bb0 | bounds index by LD8[+0x8c0], returns 0xbc-stride record +0x21 | I |
| 0x7000464bec | bounds index by LD16[+0x8b0], returns 0x13c-stride record +0x6 | I |
| 0x7000464c28 | bounds index by LD16[+0x8b0], returns 0x13c-stride record +0x96 | I |
| 0x7000464c64 | returns pointer at member+0x66 for valid index | I |
| 0x7000464cf8 | returns whether indexed record byte is non-zero | I |
| 0x7000464d70 | validates index against +0x224 count, returns success flag | I |
| 0x7000464dfc | returns LD8[record + 0xb9 + index*2] | I |
| 0x7000464e5c | returns LD8[0x13c-stride record + 0x2] | I |
| 0x7000464ebc | stores 0xffff at [x8+0x8f0] then handles +0x70 field | I |
| 0x7000465a50 | builds offered_category focus list via f_70006b9da4 | I |
| 0x70004660a0 | indexes 0x21c byte table under 0x12 then long body | I |
| 0x7000466664 | guards via f_700043b2d8 then calls f_700045700c/f_70004571ec | I |
| 0x70004666b0 | guards via f_700043b2d8 then updates through f_7000466850 | I |
| 0x70004667fc | reads flag 0x48cc from object and tests bit 0x60000 | I |
| 0x7000466850 | guards on f_700043b2d8 then applies f_7000457264 update | I |
| 0x7000466f48 | clears out record then queries f_700179d5d0 and f_700070ce84 | I |
| 0x70004675c0 | guards via f_700043b2d8 then f_7000457364/f_7000466850 | I |
| 0x7000467658 | calls f_700045700c on sub-object at +0x647cc | I |
| 0x7000467690 | guards via f_700043b2d8 then f_7000457364/f_7000457308 | I |
| 0x7000467744 | null-guards out-param then reads via f_700043b2d8 | I |
| 0x70004677dc | reads via f_700043b2d8 and returns sub-field | I |
| 0x700046781c | reads flag 0x48cd from object and tests bit 0x60000 | I |
| 0x7000467870 | guards via f_700043b2d8 then applies several 4572xx updates | I |
| 0x70004679a0 | guards via f_700043b2d8, returns LD8[object+0xb8] | I |
| 0x7000467ac0 | null-guards out-param then reads via f_700043b2d8, second variant | I |
| 0x7000467b60 | guards via f_700043b2d8 then calls f_70004572cc | I |
| 0x7000467bb0 | clamps LD32[+0xe98] to 0xe and branches on 4 | I |
| 0x7000467cec | lookup via f_700044b2d4 then f_700044b460 | I |
| 0x7000467d2c | runs f_7000468c58 then f_7000467d48 in sequence | I |
| 0x7000467d48 | handles map entry 0xd06 via f_700040f21c/f_70006f1f54 | I |
| 0x7000467dc4 | updates state via f_70004666b0 then f_70007696a4 | I |
| 0x7000467e34 | runs f_700066cc70 then f_700045c724 and f_700066c9d0 | I |
| 0x70004680f0 | updates record at +0x760 for id 0xd06 | I |
| 0x700046823c | lookup via f_700044b2d4 then f_70006b96a0, 351 more ops | I |
| 0x70004687fc | calls f_7000440cc0/f_70004449b0 then tails f_700043e8d4 | I |
| 0x7000468814 | sets flag via f_700044b334(1) then calls f_7000434b0c | I |
| 0x700046884c | clears flag via f_700044b334(0) after lookup | I |
| 0x7000468880 | handles id 0xd06 record then tails f_700040fdc0 | I |
| 0x7000468a68 | builds list via f_7000744e84/f_7000744ef0 after flag test | I |
| 0x7000468c58 | guards on f_700040f14c/f_700040f21c then calls f_700070eb3c | I |
| 0x7000468cf0 | loads record at +0x760 and rewrites via f_700184cc20 | I |
| 0x7000468f58 | destructor: calls f_7000468f54 then tail free | C |
| 0x7000468f80 | loads +0x730 object then builds INV_ANON item | C |
| 0x70004690a8 | returns LD8[+0x8c] when type byte +0x88 equals 0xe | I |
| 0x70004690d0 | calls f_700040fad4 and returns 0 | I |
| 0x70004690e8 | disables recording and screenshots then runs RTTS startup | C |
| 0x700046915c | calls four cleanup helpers in sequence | I |
| 0x7000469180 | tests f_70003fde14 then tails f_70003ff0ac | I |
| 0x70004691a0 | fetches object via f_70018356d0 then updates at +0x760 | I |
| 0x7000469454 | guards LD32[x0] type then calls f_7000468cf0 | I |
| 0x7000469590 | thin wrapper calling f_700046884c | I |
| 0x70004695a8 | handles type 0x17 record via f_70006b3c50/f_7000725020 | I |
| 0x7000469734 | handles record via f_700185c420 and f_700181ad34 | I |
| 0x70004699cc | looks up object type 0x11 then calls f_70007aa010 on +0xc80 | I |
| 0x7000469a28 | calls f_700042dd60 then f_700042df70 | I |
| 0x7000469a48 | calls f_7000427360 with argument 1 | I |
| 0x7000469a64 | calls f_700041d240 with argument 1 | I |
| 0x7000469a80 | reads flag 0x14 via f_7001824b74 then calls f_70007aa010 | I |
| 0x7000469ad0 | runs f_7000467dc4 then branches on flag 0x14 value | I |
| 0x7000469bf4 | calls f_700043aa30, f_7000436f04 and f_7000444a14 | I |
| 0x7000469c14 | looks up object type 3 then calls f_70007aa010 on +0xc80 | I |
| 0x7000469c54 | looks up object type 3 via f_70006e04b0 then f_70007aa010 | I |
| 0x7000469c88 | tests byte at +0x73 then calls f_700078cfbc for 0xd06 | I |
| 0x7000469d00 | looks up object type 0x19 then calls f_70007aa010 | I |
| 0x7000469d40 | reads LD16[+0x32] from +0x350 object then f_70006f4c74 | I |
| 0x7000469db4 | checks packed constant via f_70005398c0 then f_7000405808 | I |
| 0x7000469ec0 | branches on f_70004000e8 state then f_70003fee0c/f_70007aa010 | I |
| 0x7000469f28 | guards on f_70003fde9c then calls f_70006f4c3c | I |
| 0x7000469f74 | thin wrapper calling f_70003ff0ac | I |
| 0x7000469f8c | switches on f_70004000e8 state 1/2 then f_7000405808 | I |
| 0x700046a0e8 | calls f_70007aa010 with id 0x2e on +0xc80 object | I |
| 0x700046a118 | thin wrapper calling f_7000467e34 | I |
| 0x700046a130 | runs f_700066cc70 then calls f_700183f6e4/f_700183e8e0 | I |
| 0x700046a39c | looks up object type 1 then calls f_70007aa010 | I |
| 0x700046a3e0 | handles message type 0x12 with flag +7 via f_70006e8e8c | I |
| 0x700046a930 | handles message type 0x12 via f_7000723a9c/f_7000725630 | I |
| 0x700046a98c | thin wrapper calling f_7000447240 | I |
| 0x700046a9a4 | handles message type 0x12 flag +5 via f_70006e9670 | I |
| 0x700046a9e4 | handles message type 0x12 via f_70006ea560 | I |
| 0x700046aa14 | handles type 0x1a record then calls f_7000468a68 | I |
| 0x700046aa48 | thin wrapper calling f_700065a980 | I |
| 0x700046aa60 | handles type 0x1a via f_7000744e84 and f_70007bb804 | I |
| 0x700046ab0c | thin wrapper calling f_7000446f00 | I |
| 0x700046ab24 | calls f_7000415600 with arguments 0 and 1 | I |
| 0x700046ab44 | runs seven-step RTTS stat reset sequence | I |
| 0x700046ab78 | advances 16-bit counter at +0x1a after f_700066cdf0 | I |
| 0x700046af48 | calls f_70007aa010 with id 0x1f on +0xc80 object | I |
| 0x700046af84 | handles type 0x1d record via f_700066fd04 | I |
| 0x700046aff4 | clears many slots by calling f_7000400ae8 repeatedly | I |
| 0x700046b254 | sets value 6 via f_7001824c18 then f_700076c6b0 | I |
| 0x700046b284 | handles type 0x21 record then calls f_7000468814 | I |
| 0x700046b2f8 | guards via f_70006ef4a0 then updates id 0xd06 record | I |
| 0x700046b3dc | handles type 0xd record via f_70007bfaa0 | I |
| 0x700046b468 | handles type 0xd at +0x760 then calls f_7000468880 | I |
| 0x700046b52c | handles type 0xd via f_7000723c10 | I |
| 0x700046b5c0 | null-guarded stats routine; 327 hidden ops calling f_700185c230 and f_70004388f0 | I |
| 0x700046bb6c | checks type word 0xd, then formats a string via f_70006fa4d8 | I |
| 0x700046bc28 | looks up key 0xd06 in table at +0x760, returns first field | I |
| 0x700046bcc0 | forwards to f_70004350a0 then returns 0 | I |
| 0x700046bcd8 | chains f_7001824b74, two bit tests, then f_700044717c | I |
| 0x700046bd3c | forwards to f_7000446fc0, returns 0 | I |
| 0x700046bd54 | type-0x15 handler: f_7000467e34 then f_7000659254 | I |
| 0x700046be00 | type-0x15 object with +0x8 set, calls f_70006f72f8 | I |
| 0x700046be94 | calls f_700066e15c then f_70004687fc | I |
| 0x700046beb0 | forwards to f_7000407de0 | I |
| 0x700046bec8 | forwards to f_70004004a8 | I |
| 0x700046bee0 | type-0x16 handler producing Game Grade text via f_70004682b0 | C |
| 0x700046bfa8 | queries f_700075aaac then reads +0x398 and +0x3c5 | I |
| 0x700046bff0 | forwards to f_700040079c | I |
| 0x700046c008 | type-0x16 object with +0x4 set, calls f_70006b96a0 | I |
| 0x700046c05c | sets byte 1 at [[obj+0xce0]] | I |
| 0x700046c074 | forwards to f_7000de7c28 | I |
| 0x700046c08c | queries id 0x18, returns 1 when result is 3 | I |
| 0x700046c0c4 | reads 16-bit field at +0x32 of object at +0x350 | I |
| 0x700046c130 | key-0xd06 lookup at +0x6c0 then 78-op update | I |
| 0x700046c290 | disables recording and screenshots, then runs f_700044ca04 path | C |
| 0x700046c328 | creates player options through f_70004121a0 with createplayeroptions | C |
| 0x700046c3dc | re-enables recording and screenshots, then calls f_7000431440 | C |
| 0x700046c3fc | key-0xd06 lookup at +0x6c0 then f_7000658af0 | I |
| 0x700046c424 | loops all teams to find a player (f_7000770900) | C |
| 0x700046c504 | key-0xd06 lookup, then f_70006f32c8 with local flag | I |
| 0x700046c588 | sets attribute by index, logs error when index invalid | C |
| 0x700046c624 | reads pointer at +0x350, falls back to f_70018263f8 | I |
| 0x700046c694 | f_70007698d8 then key-0xd06 lookup and 73-op body | I |
| 0x700046c804 | returns bitfield x8 and 0x1ff compared against 0x5e | I |
| 0x700046c870 | sets id 0x14 to 0 then calls f_70003fc9d0 | I |
| 0x700046c894 | table at +0x760 keyed 0xd06 then 103-op compare | I |
| 0x700046ca4c | forwards to f_7000404950 | I |
| 0x700046ca70 | branches on count at +0x760+0x38 below 1 | I |
| 0x700046caf4 | type-0x2f object with +0x8==2, calls f_70006f4c3c | I |
| 0x700046cb5c | type-0x33 object with +0x8==1, calls f_70006700f0 | I |
| 0x700046cba4 | key-0xd06 lookup then 191-op loop calling f_70017c146c | I |
| 0x700046cec8 | type-0x3e object with pointer at +0x8, calls f_700045efc8 | I |
| 0x700046cf08 | type-0x43 handler dispatching many table entries | I |
| 0x700046d008 | type-0x46 handler with index at +0x8, 253 ops | I |
| 0x700046d474 | calls f_70015410b4 with pointer at +0x10 when flag set | I |
| 0x700046d4b4 | type-0x40 handler walking list at +0x18 | I |
| 0x700046d720 | type-0x42 handler checking f_70007695f8 and f_70018260f0 | I |
| 0x700046d8e0 | type-0x42 handler ending in f_7000725630 | I |
| 0x700046d98c | type-0x48 handler building UI via f_7000439750 family | I |
| 0x700046da8c | type-0x6b handler reading pointer at +0x8 | I |
| 0x700046db08 | type-0x4a handler with 151-op body | I |
| 0x700046dd7c | type-0x49 handler looping via f_700077e74c | I |
| 0x700046def8 | type-0x55 handler checking f_7000725020 result | I |
| 0x700046dffc | type-0x5e handler reading pointer at +0x8 | I |
| 0x700046e0f4 | reads count at +0x760+0x38, then 107-op dispatch | I |
| 0x700046e2fc | type-0x65 handler with 84-op body | I |
| 0x700046e4a0 | type-0x61 handler on object at +0x8 | I |
| 0x700046e508 | type-0x62 handler using pointer at +0x10 | I |
| 0x700046e560 | type-0x38 handler testing f_7000725020 flag | I |
| 0x700046e668 | type-0x69 handler with object at +0x8 | I |
| 0x700046e6dc | type-0x6c handler reading pointer at +0x10 | I |
| 0x700046e72c | key-0xd06 lookup then 77-op body | I |
| 0x700046e8b8 | type-0x6a handler reading pointer at +0x10 | I |
| 0x700046e910 | type-0x6d handler calling f_7001824c18 and f_70006f3154 | I |
| 0x700046e9ac | key-0xd06 lookup then f_70007107e4 and f_70007108d0 | I |
| 0x700046eaa0 | compares x0 with 5, returns 0 or 1 | I |
| 0x700046eaac | uses low byte of x0, table +0x760 keyed 0xd06 | I |
| 0x700046eb90 | table at +0x760 keyed 0xd06, calls f_700183bacc | I |
| 0x700046ec4c | maps a byte to 4, 10 or a rotated constant | I |
| 0x700046ec90 | copies 12 bytes from x1 and zeroes three fields | I |
| 0x700046ecb4 | table at +0x760 keyed 0xd06, stores int at +0x14 | I |
| 0x700046eda4 | vector-register saving computation after keyed lookup | I |
| 0x700046eff8 | walks +0x760 table, calls f_700077785c and f_700046eda4 | I |
| 0x700046f2e8 | very large routine selecting 1, 2 or 3 from comparisons | I |
| 0x700046f9d4 | table at +0x760 keyed 0xd06, 145-op body | I |
| 0x700046fc08 | table at +0x760 keyed 0xd06 via f_700181a81c | I |
| 0x700046fd40 | tail-calls f_70004b8994 with x1=2 after constant compare | I |
| 0x70004705d0 | loading-screen step: f_7000470ffc then f_700089e8c4 loop | I |
| 0x7000470b98 | checks object at +0xe0 and calls f_700089e8c4 with 1 | I |
| 0x7000470bd4 | lazily allocates 0x188-byte thread object at +0xe20 | I |
| 0x7000470d6c | duplicate lazy 0x188-byte thread creator at +0xe20 | I |
| 0x7000470ef8 | reads +0xe0 and +0x5f8, tail-calls f_700089d728 | I |
| 0x7000470f1c | writes pointer from +0xe0 out, returns non-null bool | I |
| 0x7000470f4c | allocates 1 byte and stores it in +0xe40 slot | I |
| 0x7000470fbc | returns pointer at +0xf8 through out-param | I |
| 0x7000470fdc | same +0xf8 pointer getter, returns 1 | I |
| 0x7000470ffc | returns +0xe50 pointer when +0xe68 slot non-empty | I |
| 0x7000471040 | loading-screen update walking +0xe60 vector via f_70004724d0 | I |
| 0x70004714b0 | large loading task runner polling f_70008dc780 repeatedly | I |
| 0x7000471c1c | opens container via f_700180ef20 then dispatches f_70000001d0 | I |
| 0x7000472284 | checks +0xe50/+0xe40 slots, builds DynamicLoadingScreens path | C |
| 0x70004722f0 | compares index with count at [+0xe60], returns bool | I |
| 0x70004723b0 | indexes +0xe60 array element via f_7000472538 | I |
| 0x70004724d0 | bounds-checked 8-byte element lookup by 16-bit count | I |
| 0x7000472504 | same bounds-checked 8-byte element lookup | I |
| 0x7000472538 | bounds-checks 64-bit count, returns element with stride 0x18 | I |
| 0x7000472570 | walks collection at +0x8 calling f_70004726e0 | I |
| 0x70004726e0 | sets flag byte at +0x3, tail-calls f_7000472710 | I |
| 0x7000472df4 | atoi-parses a string then memsets the output buffer | I |
| 0x7000472e68 | atoi parse with 83-op body after non-empty check | I |
| 0x7000473010 | CoOpLobby roster walk guarded by int at +0x3c | C |
| 0x7000473370 | CoOpLobby: decrements count at +0x3c and branches | C |
| 0x7000473468 | CoOpLobby: reads +0x3c, calls f_7000b725c0 | C |
| 0x7000473600 | CoOpLobby: follows +0x30 to +0xc00 object | C |
| 0x7000473690 | CoOpLobby: 170-op loop over +0x3c entries | C |
| 0x700047398c | checks state at +0x34 not 0 or 2, calls f_7000475d70 | I |
| 0x7000473b3c | constructor: vtable at +0, zero fields, memset 0xf5d | I |
| 0x7000473b8c | destructor: restores vtable, frees +0x28, releases members | I |
| 0x7000473d40 | constructor storing x1 at +0x20 and state at +0x30 | I |
| 0x700047499c | builds a basic_string from a C string | C |
| 0x7000474a84 | CoOpLobby: +0x30 to +0xc00 then f_7000b728b0 | C |
| 0x7000474b14 | CoOpLobby: returns int at +0x8 of +0xc00 object | C |
| 0x7000474b90 | CoOpLobby lookup, reads int at +0x8 | C |
| 0x7000474c14 | indexes 0x90-byte records at +0x50, tail-sets f_70004b9754 | I |
| 0x7000474d00 | returns int at +0x4 of +0xc00 object | I |
| 0x7000474d58 | CoOpLobby set or clear then tail-calls f_70004b9754 | C |
| 0x7000474e08 | compares +0xc00 field with argument, returns bool | I |
| 0x7000474f4c | returns CoOpLobby record pointer plus 0xb0 | C |
| 0x7000475020 | reads +0xc00 object pointer and returns a field | I |
| 0x70004750c0 | tail-calls f_7000a57d6c on +0xc00 object | I |
| 0x7000475130 | returns int at +0x2c of CoOpLobby +0xc00 object | C |
| 0x70004751b4 | three service guards then 1040-op body | I |
| 0x700047627c | forwards to f_700047826c when +0x28 non-null | I |
| 0x700047629c | CoOpLobby routine passing x1,x2,x3 to f_7000b73c70 | C |
| 0x70004768dc | runs a service and logs Could not run service on failure | C |
| 0x7000477378 | wrapper storing x0 and calling f_7001541118 | I |
| 0x7000477444 | stores pointer to +0xdb8+0x10, checks refcount byte | I |
| 0x7000477494 | stores pointer to +0x440+0x10 and frees member | I |
| 0x70004775c0 | chat-view constructor: zeroes +0x208, memsets, calls f_7000477960 | I |
| 0x7000477864 | sets OnlineChatView flag byte at +0x4c8 | C |
| 0x7000477960 | allocates 0x400-byte buffer and tokenizes with strtok | I |
| 0x7000477d0c | frees pointer at +0, releases pointer at +0x8 | I |
| 0x7000477d90 | parses strings with strcpy/strcmp into table indexed at +0x98 | I |
| 0x70004780c0 | clears OnlineChatView flag and dispatches on communication_type | C |
| 0x700047826c | strncpy copy into the chat-view message buffer | I |
| 0x7000478390 | chat roster walk: f_70009b81d0 iteration with 914 ops | I |
| 0x7000479450 | iterates entries then tail-dispatches through vtable slot | I |
| 0x7000479664 | bounds-checked element of 0x220-byte array, returns +0x98 | I |
| 0x7000479690 | compares field +0x98 of 0x220-stride record with bound | I |
| 0x7000479720 | tests 0x220-stride record field +0x98 against a limit | I |
| 0x70004797b0 | reads pointer +0xa8 of record, adds 0xc29 | I |
| 0x7000479808 | reads pointer +0xa8 with 0x18 stride offset | I |
| 0x7000479860 | copies records counted by 16-bit field at +0x1c | I |
| 0x70004798ec | clears counter +0x1c and memsets 0x480 at +0x20 | I |
| 0x7000479dc0 | chat update: strncpy then f_7000479450 | I |
| 0x7000479f34 | resets +0x1c counter and +0x4c8 flag, calls f_7000479f60 | I |
| 0x700047a4b4 | computes atan2f from +0x680 and +0x7d8, updates Keyboard | I |
| 0x700047a670 | copies widget data to +0x78/+0x98 then f_7000df0950 | I |
| 0x700047aba8 | initialises -1 at +0xe70, 2 at +0xe78, memsets | I |
| 0x700047abc4 | allocates and initialises object, stores at +0x700 | I |
| 0x700047ac0c | returns object at +0x700 through out-param, bool result | I |
| 0x700047ac2c | menu text builder: strncpy plus f_7000df0e34/f_7000df0aa0 draws | I |
| 0x700047b79c | clamps index against +0xe70 (max 0x13), tail-calls f_70004b98dc | I |
| 0x700047b7d8 | clears qwords at +0x168 and +0x16e, tail-calls f_7000df0950 | I |
| 0x700047baa0 | draws a table row via f_7000df0e34 then f_700047b7d8 | I |
| 0x700047be34 | clears three 16-bit fields +0x736/+0x756/+0x776, tail f_7000df0950 | I |
| 0x700047c6e4 | large row builder indexing 0x21a-byte records | I |
| 0x700047d470 | tail-calls f_7001843da0 on [x0] or a default | I |
| 0x700047d490 | resolves [x0] or default, calls f_70007a0718, returns 1 | I |
| 0x700047d518 | queries id 0x13, true when result is 3 or 4 | I |
| 0x700047d55c | sets two flags via f_70004b9938 using count at +0x8 | I |
| 0x700047d5ac | reads counter at +0xfc8 then 1596-op UI path | I |
| 0x700047ef9c | forwards dereferenced argument to f_7000480160 | I |
| 0x700047efcc | resolves player record then tail-calls f_70004b9aac(1) | I |
| 0x700047f10c | printf-style formatter calling vsnprintf then NUL-terminating | C |
| 0x700047f190 | builds text: f_70016aa518 then string copy at +0xe8 | I |
| 0x700047f3e0 | checks f_70007a0458 then resolves player, calls f_70006abc34 | I |
| 0x700047f540 | appends text with strcat, tail-calls f_70004b9aac(0xb,2) | I |
| 0x700047f780 | appends trend text: strcat then f_7000481e9c | I |
| 0x700047f8d0 | builds a stat string with strcat then f_70004b9aac | I |
| 0x700047fc40 | concatenates award text into a buffer with strcat | I |
| 0x700047ffe0 | strips last character of a string when non-empty | I |

</details>
<details>
<summary>0x7000480000 – 0x70004bffff · 298 functions</summary>

| Address | Role | Tag |
|---|---|---|
| 0x700048003c | binary-search compare over container at +0x998 | I |
| 0x70004800f4 | tail-calls f_7000481e9c with object at +0x60 | I |
| 0x7000480160 | large text composer ending in tail f_7000416b40 | I |
| 0x70004807d8 | formats a signed number with snprintf | C |
| 0x7000480860 | builds contract text with $%.1fM via f_70004babc8 | C |
| 0x7000480d58 | argument shim forwarding to f_70004817f0 with +0x50 | I |
| 0x7000480db0 | formats %s%d%d player key after name resolution | C |
| 0x7000481e9c | text draw helper: f_7000482018 then f_70004817f0 | I |
| 0x7000482018 | looks up widget via f_700088a16c then draws | I |
| 0x7000482114 | reads byte +0x19c and int +0x624, writes out | I |
| 0x7000482194 | large text builder ending in tail f_70004b9a48 | I |
| 0x700048253c | decodes 6-bit code at +0x26 into a label | I |
| 0x7000482720 | calls f_700048253c, fills 0x280/0x18 descriptor | I |
| 0x70004827d0 | copies scorebar fields +0xd78..+0xd98 into draw buffer | I |
| 0x700048a4cc | stores base+0x1b0+0x10 pointer into object | I |
| 0x700048c3e4 | submits 0x70-byte record then clears three slots | I |
| 0x700048e1c0 | screen draw: 921 ops building rows via f_700048ee00 | I |
| 0x700048ee00 | formats a stat row with %1.2f | C |
| 0x700048ef70 | row formatter reading count at +0x954, two floats | I |
| 0x700048f1b0 | looks up byte at +0x950 plus index*8 | I |
| 0x700048f210 | formats two stat floats with %1.2f | C |
| 0x700048f2ac | formats tied-rank stat line with %1.2f | C |
| 0x700048f340 | formats one float with %1.2f via f_700048fb60 | C |
| 0x700048f3c4 | formats one float with %1.2f, second variant | C |
| 0x700048f440 | formats games-started stat line with %1.2f | C |
| 0x700048f53c | formats float at [obj+0x68] with %1.2f | C |
| 0x700048f5a0 | formats a float with %1.2f, second accessor pair | C |
| 0x700048f6f8 | draws stat comparison row calling six f_70006b8xxx accessors | I |
| 0x700048f910 | string length plus loop writing 16-bit units | I |
| 0x700048fdd8 | name formatter: memset, strncpy from record +0x8 length | I |
| 0x700048fe74 | name formatter variant using f_70004b88d4 | I |
| 0x7000490240 | checks +0x878 slot, then key-0xd06 lookup and allocation | I |
| 0x70004902c4 | looks up record 0xd06 through +0x6c0, stores a flag byte | I |
| 0x7000490308 | frees the pointer at +0x878 and clears it | C |
| 0x7000490338 | copies pointer at +0x878 to out, returns set flag | I |
| 0x7000490358 | formats a float with %1.2f and strncpy's it out | C |
| 0x70004904ec | formats a small index via f_70004b8b6c then NUL-terminates | I |
| 0x7000490540 | toggles byte at +0x880 then tail-calls f_7000490570 | I |
| 0x7000490710 | UI panel builder placing text at +0x38 and +0x56 | I |
| 0x7000490b38 | UI panel builder filling fields to +0x268, tail f_7000df0950 | I |
| 0x70004910ac | UI panel builder calling f_700070cf04 and f_700070e4a0 | I |
| 0x70004915a4 | copies a 16-bit-indexed entry with memcpy after memset | I |
| 0x7000491618 | emits a %s. %s label then tail-calls f_7000df0950 | C |
| 0x70004918d0 | large UI panel builder clearing +0x2c8 and +0x2e8 | I |
| 0x70004920ec | UI panel builder with $%.1fM salary text and 0x100 buffer | C |
| 0x70004928b0 | walks entries via f_70006b9da4, returns 0 when empty | I |
| 0x70004929ac | returns 0 unless index is below 0xa, then looks up | I |
| 0x7000492a3c | walks a table through f_70006777b4, NULL-guarded | I |
| 0x7000492b70 | enumerates entries via f_70006b9da4 with bounds checks | I |
| 0x7000492c3c | collects rows through f_70006777b4 then tail f_7000df0950 | I |
| 0x7000492dd8 | UI panel builder using f_7000685a78 with 0x100 buffer | I |
| 0x700049303c | builds an ER/RBI stat line, ends with tail f_7000df0950 | C |
| 0x7000493358 | UI panel builder with f_7000d210fc image, clears +0x248 | I |
| 0x70004938cc | UI panel builder writing widgets at +0x58 and +0x76 | I |
| 0x7000493d80 | UI panel builder with strncpy label writing +0x78 and +0x98 | I |
| 0x7000494008 | UI panel builder pointing +0xb8 and +0xd8 at static text | I |
| 0x7000494190 | UI panel builder calling f_7000411c50 helpers, clears +0x5e8 | I |
| 0x7000494a8c | very large UI panel builder using f_7000417204, 1911 ops omitted | I |
| 0x7000496b1c | UI panel builder with f_7000439130 and f_700040f0e8 | I |
| 0x7000497450 | queries record 0xd06 at +0x760, then f_7001843da0 | I |
| 0x700049758c | reads record 0xd06 or +0x6c0 and stores 32 bits | I |
| 0x7000497690 | gets record 0xd06 at +0x760 and forwards to f_70006abc34 | I |
| 0x7000497820 | sets attribute on record 0xd06, logs an error otherwise | C |
| 0x70004979a8 | UI panel builder calling f_7000497c10 and f_700045a884 | I |
| 0x7000497c10 | resolves record 0xd06 at +0x6c0 then f_700185c230 | I |
| 0x7000497ce0 | copies a bounded string with strncpy after memset, sets +0x98 | C |
| 0x7000497f98 | thin wrapper around f_7000497fbc | I |
| 0x7000497fbc | UI panel builder emitting a ,00%d label via f_7000490070 | C |
| 0x70004984e0 | UI panel builder using f_7000427334 and f_7000426da8 | I |
| 0x7000498678 | UI panel builder calling f_70004984e0, clears +0x388 | I |
| 0x7000498b6c | UI panel builder with a 0x117 stack buffer and loop | I |
| 0x7000499088 | validates a 16-bit id via f_70003fddc4 then emits a row | I |
| 0x7000499364 | UI panel builder using f_70004b95e0, writes +0x76 and +0x58 | I |
| 0x7000499690 | UI panel builder then tail f_70004b9c74 with index+4 | I |
| 0x7000499880 | maps a 0/1 byte to an element id, tail f_70004b9c74 | I |
| 0x7000499bbc | UI list builder with strncpy rows calling f_700049a434 | I |
| 0x700049a434 | tests byte at +0x2 then tail f_7000420c0c | I |
| 0x700049a484 | returns LD32[x0+0x20] when byte at +0x2 is set | I |
| 0x700049a4a0 | formats a stat with %1.2f into a zeroed buffer | C |
| 0x700049a5e0 | formats LD64[x1+0x0] with %1.2f into a buffer | C |
| 0x700049a708 | zeroes buffer then formats the last element via f_700049ac08 | I |
| 0x700049a848 | reads count +0x1e and 16-bit id, calls f_70004212ac | I |
| 0x700049a89c | same +0x1e and +0x0 reads, variant of f_70004212ac | I |
| 0x700049a8f4 | compares byte +0x1e with 4 across f_7001859 accessors | I |
| 0x700049a9d0 | zeroes storage then builds rows via f_70006b8fa8 | I |
| 0x700049abd0 | returns LD32[x0+0x70] from a nested guarded object | I |
| 0x700049ac08 | zeroes buffer and formats a stat row via f_700049a5e0 | I |
| 0x700049ae98 | zeroes a struct and strncpy's a label into it | C |
| 0x700049afcc | tests index>=3 then tail-calls f_700049aff0 | I |
| 0x700049b15c | UI panel builder resolving via f_700181a6bc then f_700042fd20 | I |
| 0x700049b334 | clears a buffer and strncpy's the element label | C |
| 0x700049b3d0 | returns 16-bit +0x98 field mapped through f_700042fba0 | I |
| 0x700049b450 | indexes the table at +0x900 then calls f_7000430a00 | I |
| 0x700049b71c | bounds-checks index below 8 and reads a byte from +0x900 | I |
| 0x700049b744 | reads byte at index*8+sub+1 with two bounds checks | I |
| 0x700049b778 | reads byte +0x4 of the 2-D table entry | I |
| 0x700049b7b0 | table +0x908 lookup then f_700028e274 and f_700028f77c | I |
| 0x700049ba60 | reads table +0x908 byte after check against 9 | I |
| 0x700049ba88 | reads +0x1 byte of the table +0x908 entry | I |
| 0x700049babc | validates indices then emits a row at +0xd8 and +0xf6 | I |
| 0x700049bd30 | upcases text with toupper then builds a panel row | C |
| 0x700049c2e8 | UI panel builder using f_70006650e4, clears +0x5a8 | I |
| 0x700049ca7c | very large UI panel builder using f_700076c680, 1222 ops omitted | I |
| 0x700049de40 | UI panel builder branching on a compare, sets x2=2 | I |
| 0x700049e974 | clears a stack object and returns 0xffff via f_70017cd080 | I |
| 0x700049e9e0 | initialises the caller buffer then queries f_70017cd080 | I |
| 0x700049ead8 | huge UI builder with $%.1fM salary text, 1781 ops omitted | C |
| 0x70004a08d0 | builds a basic_string from the +0x318 pointer with memmove | C |
| 0x70004a0a20 | vtable slot 0: sets vptr from +0xf10, calls f_70015410b4 | I |
| 0x70004a0b14 | reads byte at +0x1169 of the f_70008e0510 object | I |
| 0x70004a0c40 | builds the On Base status text via f_7000a17e10 | C |
| 0x70004a0f60 | forwards the +0xfd0 object to f_7000a184f8, NULL-guarded | I |
| 0x70004a1070 | forwards the +0xfd0 object to f_7000a18814, NULL-guarded | I |
| 0x70004a1178 | moves a small basic_string then tail-calls f_70004a1220 | C |
| 0x70004a1220 | clears a 16-bit out param and reads the +0x958 field | I |
| 0x70004a1288 | measures string length then tail f_70000e38a8 | C |
| 0x70004a12bc | moves the +0x6c8 basic_string member | C |
| 0x70004a1370 | sets the vptr word from +0x318 and calls f_70015410b4 | I |
| 0x70004a1440 | initialises two pointers from +0x318 then f_7001541118 | I |
| 0x70004a151c | calls f_7001541118 then tail-calls f_70004a1550 | I |
| 0x70004a17fc | resets with f_700076d18c and zero argument then f_700076d08c | I |
| 0x70004a1fc8 | guards id below 0x1d and reads the stadium row at +0x27c | I |
| 0x70004a2028 | combines bytes from +0xcf0, +0xcd8 and +0xd00 into a key | I |
| 0x70004a208c | dispatches to f_70012e8170 or f_70012e87a0 on an argument bit | I |
| 0x70004a21b0 | stores mode at +0xce0 and loads the ui art textures path | C |
| 0x70004a2590 | releases texture handles via f_70008b8530 then f_70004a268c | I |
| 0x70004a268c | frees the object at +0x250 and resets the field | C |
| 0x70004a2724 | reads 32-bit +0x4c of the 0x68-stride entry | I |
| 0x70004a2770 | bounds-checks index below 0x1e and stores it at +0x634 | I |
| 0x70004a27b0 | rebuilds the stadium list inserting EMPTY rows | C |
| 0x70004a2c10 | orders objects by the string at +0x28 using strcmp | C |
| 0x70004a2ca8 | UI panel builder using f_700183b3c0, clears +0x1e0 | I |
| 0x70004a2fe0 | UI panel builder using f_700076c4d0, clears +0x180 | I |
| 0x70004a351c | UI panel builder calling f_70004a37c0 and f_7001340470 | I |
| 0x70004a37c0 | maps an attribute index to LD32[+0x1c] after a compare | I |
| 0x70004a3840 | virtual dispatch through the object at +0x40 when ids match | I |
| 0x70004a3914 | parses the argument string with atof, 0 when absent | C |
| 0x70004a39f4 | arity check then f_70008bb110 lookup, returning -1 on failure | I |
| 0x70004a3ab8 | arity check then f_70008bb4d0 lookup for one argument | I |
| 0x70004a3bac | strcmp's a named argument then dispatches to f_70008bbc30 | C |
| 0x70004a3d90 | resolves a handle via f_700089a3dc then f_70007d4ed0 | I |
| 0x70004a3ed0 | passes the +0x490 member of the argument object | I |
| 0x70004a3fb0 | parses floats with atof into the value converter | C |
| 0x70004a40d4 | parses an int argument with atoi then applies it | C |
| 0x70004a44b4 | checks two converter states and returns 0 | I |
| 0x70004a450c | returns the inverted result of the f_700088fec0 lookup | I |
| 0x70004a45b8 | compares a value read via f_70013417d0 against a bound | I |
| 0x70004a4674 | virtual call slot +0x28 on the object at +0x3a8 | I |
| 0x70004a46b0 | snprintf's a composed string into a basic_string buffer | C |
| 0x70004a4f90 | zeroes a 0x1000-byte buffer then memcpy's into it | C |
| 0x70004a5260 | builds constant 0x6f006666 then resolves via f_70008dc780 | I |
| 0x70004a5430 | byte-swaps a 32-bit value from the argument object | I |
| 0x70004a54d0 | byte-swaps then runs 935 more ops for the converter | I |
| 0x70004a6560 | writes a value into the object at +0x990 | I |
| 0x70004a65dc | handles the CURRENT_TABLE_COL argument, building a string | C |
| 0x70004a6dc0 | evaluates a query via f_70004a8f40 then tail f_70004a70b4 | I |
| 0x70004a70b4 | resolves a value through f_70007df6f8 and stores at +0x990 | I |
| 0x70004a7160 | parses a float and builds a value via f_70004aa4f0 | I |
| 0x70004a7338 | returns constant 0 | H |
| 0x70004a7340 | parses a string as an unsigned long with strtoul | C |
| 0x70004a73a4 | returns whether strcasecmp of the argument equals zero | C |
| 0x70004a73dc | queries f_7001824b74(0x13) and maps the result below 8 | I |
| 0x70004a741c | tests flag 0x21108949 via f_70005398c0 | I |
| 0x70004a744c | returns constant 0 | H |
| 0x70004a7460 | zeroes a 0x1000 buffer, copies query text, tail f_70004a7768 | C |
| 0x70004a7768 | sets bit 0 of the 32-bit flag at +0x4e0 | I |
| 0x70004a77a4 | converts the argument with atoi into an enum 1/2 | C |
| 0x70004a7820 | reads the 16-bit value written by f_70008bb110 on success | I |
| 0x70004a7850 | strcmp's the argument against a literal then f_7001824b74 | C |
| 0x70004a78d8 | tests flag 0xe8ca4021 via f_70005398c0 | I |
| 0x70004a7900 | checks a non-empty argument then calls f_70005398c0 | I |
| 0x70004a79a0 | forwards the argument to f_7000aa617c with selector 0x1a | I |
| 0x70004a7a18 | forwards the argument to f_7000aa617c with selector 0x14 | I |
| 0x70004a7a90 | allocates with operator new and copies the argument string | C |
| 0x70004a7e98 | parses the argument with atoi after copying it | C |
| 0x70004a82b8 | converts the argument index with atoi for f_70012f3f38 | C |
| 0x70004a8414 | same atoi conversion path feeding f_70012f3f38 | C |
| 0x70004a8570 | maps a parsed index into the SPFX Dissolve lookup | C |
| 0x70004a85d8 | second variant mapping an atoi index to SPFX Dissolve | C |
| 0x70004a8640 | resets SPFX via f_70012f3604 and returns 0 | I |
| 0x70004a8658 | returns whether the byte at +0x12b is nonzero | I |
| 0x70004a8670 | returns whether the byte at +0x12b differs from 0xff | I |
| 0x70004a8688 | checks the +0x318 pointer before calling f_7000a3357c | I |
| 0x70004a86f0 | searches the string for a substring with memchr and memcmp | C |
| 0x70004a87e0 | evaluates a query term, reporting mismatched brackets | C |
| 0x70004a88e0 | compares two counted strings with memcmp | C |
| 0x70004a89a0 | finds a substring with memchr then memcmp | C |
| 0x70004a8f40 | evaluates a query expression and writes results through x6 | I |
| 0x70004aa1ec | returns or replaces the pointer at +0x940 | I |
| 0x70004aa23c | writes 0x14 into two globals and clears a third | I |
| 0x70004aa268 | walks the list at +0x940 via f_70004aa740 | I |
| 0x70004aa2ac | reads a byte from the per-index table at +0x218 | I |
| 0x70004aa30c | moves a small string then tail-calls f_70004aa4d8 | C |
| 0x70004aa4f0 | builds a list node with f_7000888a48 and f_7000888a4c | I |
| 0x70004aa610 | copies a counted string then walks children via f_70004aa740 | C |
| 0x70004aa740 | recursively frees list nodes via f_7000888a48 and f_70008b8530 | I |
| 0x70004aada8 | small UI panel builder using f_70007695f8, tail f_7000df0950 | I |
| 0x70004aae88 | UI panel builder with strncpy then tail f_70004b9aac(0xb,1) | I |
| 0x70004ab0c8 | looks up a 32-bit value in the 0xc-entry table +0x548 | I |
| 0x70004ab0f0 | scans 0x48-stride entries at +0x608 for a matching key | I |
| 0x70004ab140 | large panel builder formatting stats with %1.2f and strncpy | C |
| 0x70004abf0c | guards the arguments then forwards to f_7000df0dd4 | I |
| 0x70004abf90 | large panel builder with %1.2f and strncpy text rows | C |
| 0x70004ac600 | special-cases index 0x1e and writes 0xf via f_70004b8ae0 | I |
| 0x70004acfec | large UI panel builder using a 0x4c-byte buffer | I |
| 0x70004adb4c | UI panel builder appending a comma %d list text | C |
| 0x70004adf68 | maps index below 0xf through the table at +0xacc | I |
| 0x70004ae090 | groups rows returned by f_700065e484 into sections | I |
| 0x70004ae700 | second section builder over f_700065e484 rows | I |
| 0x70004aea44 | indexes the byte table at +0xab6 for values below 0xf | I |
| 0x70004aeb28 | UI panel builder driving f_70006e1d48 and f_70006e823c | I |
| 0x70004aeed8 | UI panel builder driving f_70006e4810 and f_70006e85f8 | I |
| 0x70004af248 | reads +0x4 of the entry indexed by the +0xcb8 table | I |
| 0x70004af278 | maps ids 0x10..0x21 through the +0xd38 table | I |
| 0x70004afd18 | UI panel builder resolving via f_700181c7f8 and f_700184aca0 | I |
| 0x70004afe68 | forwards to f_70004b0a64 then tail f_70004afea0 | I |
| 0x70004b22ec | converter filling a stack temporary then calling f_700088bfa4 | I |
| 0x70004b2640 | converter clearing outputs then calling f_70007d52bc | I |
| 0x70004b28b8 | UI panel builder returning an index offset by 0x87 | I |
| 0x70004b2b44 | resolves record 0xd06 then copies its label with strncpy | I |
| 0x70004b2c54 | clears a record then tail-calls f_7000416b40 | I |
| 0x70004b2f24 | only for type 2, formats and NUL-terminates a label | I |
| 0x70004b2fb0 | builds a label via f_7000405808 and writes +0x2f6 | I |
| 0x70004b3504 | UI panel builder then tail f_700182e2f4 | I |
| 0x70004b3a78 | continuation-dispatched builder using switch(pc) then f_7000675318 | I |
| 0x70004b3e98 | stores a pointer at +0x0 and a byte at +0x8 | I |
| 0x70004b3eb0 | UI panel builder calling f_70006e1850 and f_70006e19e0 | I |
| 0x70004b41f8 | UI panel builder using f_700185a744 and f_7000000f10 | I |
| 0x70004b4340 | queries record at +0x6c0 and ORs three lookups | I |
| 0x70004b4410 | same +0x6c0 lookup returning an ORed flag | I |
| 0x70004b44e0 | guarded by byte +0x9dc, gathers state via f_70008e1930 | I |
| 0x70004b46e0 | queries record 0xd06 base +0x760, calls f_700185bb78 | I |
| 0x70004b4790 | clears stack strings and calls three helpers on object+0x760 | I |
| 0x70004b4840 | iterates table from +0xff0 calling f_700169ec14 and f_70016b98fc | I |
| 0x70004b4920 | calls f_700169ec14 with zeroed args and returns a compare flag | I |
| 0x70004b49fc | switches on mode x3 and writes bytes at +0x4c, +0x4e | I |
| 0x70004b4c74 | formats player text through six string helpers and %1.2f | C |
| 0x70004b5d28 | fetches record with f_70008dc780 then fills six UI fields | I |
| 0x70004b5e70 | clears string, copies element via f_70004b87e4, zeroes via f_7000416b40 | I |
| 0x70004b5ffc | reads record with f_70008dc780 then five field getters | I |
| 0x70004b61cc | clears target and copies a string with strncpy | C |
| 0x70004b6238 | copies name with strncpy then reads two property getters | C |
| 0x70004b63ac | tests flag with f_700185c110 and returns object+0x2e or null | I |
| 0x70004b6468 | copies name then converts through f_7001825e40 and three helpers | C |
| 0x70004b64ec | copies string then formats with property getter f_70004b9644 | C |
| 0x70004b66cc | copies count from +0x8 and characters at +0xf1d | C |
| 0x70004b67e0 | copies count-1 entries starting at +0xf1d through two helpers | C |
| 0x70004b68ec | formats date text via f_70004b6d90 on object+0x760 | C |
| 0x70004b6954 | formats date then returns string chosen by flag at +0x2e | C |
| 0x70004b6c6c | compares computed name from f_70004b5ffc using strcmp | C |
| 0x70004b6f08 | long builder copying text then tail-calling f_70004b8eb8 | C |
| 0x70004b87e4 | reads table at +0xb8 and tails getter f_70004b8f34 | I |
| 0x70004b8814 | stores element from table at +0x8, tails f_70004b8eb8 | I |
| 0x70004b8870 | reads table at +0xc8 via +0x10, tails f_70004b8f34 | I |
| 0x70004b88a0 | reads table at +0x18 via +0x10, tails f_70004b8f64 | I |
| 0x70004b88d4 | stores element from table at +0x18, tails f_70004b8eb8 | I |
| 0x70004b8930 | reads table at +0xd8 via +0x20, tails f_70004b8f34 | I |
| 0x70004b8960 | reads table at +0x28 via +0x20, tails f_70004b8f64 | I |
| 0x70004b8994 | stores element from table at +0x28, tails f_70004b8eb8 | I |
| 0x70004b89f0 | stores element from table at +0xe8 via +0x30 | I |
| 0x70004b8a48 | reads table at +0x48 via +0x40, tails f_70004b8fa0 | I |
| 0x70004b8a7c | stores element from table at +0x48 via +0x40 | I |
| 0x70004b8ae0 | reads table at +0x108 via +0x50, tails f_70004b8f34 | I |
| 0x70004b8b10 | reads table at +0x58 via +0x50, tails f_70004b8f64 | I |
| 0x70004b8b6c | reads table at +0x88 via +0x80, tails f_70004b8f64 | I |
| 0x70004b8ba0 | nulls pointer then tails display-text constructor f_70004b8bb0 | C |
| 0x70004b8e80 | unlocks mutex and frees buffer, returning success flag | C |
| 0x70004b8f34 | bounds-checks 16-bit count at +0x0 then indexes +0x8 table | I |
| 0x70004b8f64 | indexes table at +0x10 or +0x18 after count check | I |
| 0x70004b8fa0 | indexes 0x18-byte records at +0x18, returns field +0x8 | I |
| 0x70004b900c | indexes pointer table at +0x20 after +0x6 count check | I |
| 0x70004b9054 | bounds-checks +0x6 count and reads table at +0x20 | I |
| 0x70004b90d0 | zeroes out-param at x5 then builds value via f_70004b9230 | I |
| 0x70004b9230 | fixes self-relative pointers at +0x8 then tails f_70004b8eb8 | I |
| 0x70004b9498 | stores element from table at +0xb0 via +0xa8 | I |
| 0x70004b94f4 | reads table at +0xc0 via +0xb8, tails f_70004b8f64 | I |
| 0x70004b9550 | stores element from table at +0xf0 via +0xe8 | I |
| 0x70004b95ac | reads table at +0x100 via +0xf8, tails f_70004b8fa0 | I |
| 0x70004b95e0 | stores element from table at +0x100 via +0xf8 | I |
| 0x70004b9644 | reads table at +0x140 via +0x138, tails f_70004b8eb8 | I |
| 0x70004b96fc | reads table at +0x188 via +0x158, tails f_70004b8f34 | I |
| 0x70004b9754 | reads table at +0x198 via +0x168, tails f_70004b8f34 | I |
| 0x70004b9784 | reads table at +0x170 via +0x168, tails f_70004b900c | I |
| 0x70004b97b8 | stores element from table at +0x170 via +0x168 | I |
| 0x70004b981c | reads table at +0x1a8 via +0x198, tails f_70004b8f34 | I |
| 0x70004b984c | reads table at +0x1a0 via +0x198, tails f_70004b8f64 | I |
| 0x70004b9880 | stores element from table at +0x1a0 via +0x198 | I |
| 0x70004b98dc | stores element from table at +0x1b0 via +0x1a8 | I |
| 0x70004b9938 | stores element from table at +0x1c0 via +0x1b8 | I |
| 0x70004b9994 | stores element from table at +0x1d8 via +0x1c8 | I |
| 0x70004b99ec | stores element from table at +0x1e0 via +0x1d8 | I |
| 0x70004b9a48 | reads table at +0x1f8 via +0x1f8, tails f_70004b8f34 | I |
| 0x70004b9a78 | reads table at +0x200 via +0x1f8, tails f_70004b8f64 | I |
| 0x70004b9aac | stores element from table at +0x200 via +0x1f8 | I |
| 0x70004b9b08 | stores element from table at +0x210 via +0x208 | I |
| 0x70004b9b6c | reads table at +0x218 via +0x218, tails f_70004b8f34 | I |
| 0x70004b9bc4 | reads table at +0x228 via +0x228, tails f_70004b8f34 | I |
| 0x70004b9c1c | reads table at +0x238 via +0x288, tails f_70004b8f34 | I |

</details>
