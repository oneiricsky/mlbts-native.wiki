_This page is generated from `work/map/index/` (and `work/map/saves/schema.json` for Save schema) by `tools/map_functions_doc.py`, built from the game's own code and saves with `tools/map_roles.py` and `tools/save_schema.py`. Edit the tool, not this page._

Region B, part 3 of 4: **3,500 functions** read from their own code (544 confirmed by a string or a named callee, 2,921 inferred from the operations, 35 guesses). These are leads, not verified facts; the audit is on [Read roles](Read-roles).

Rows are in address order and folded in 256 KB bands; open the band you need. The columns are the address, the role in plain words, and the tag that says how the reader justified it.

<details>
<summary>0x7000900000 – 0x700093ffff · 118 functions</summary>

| Address | Role | Tag |
|---|---|---|
| 0x700092e45c | indexed setter for the option array at +0x194 | I |
| 0x700092fcf0 | builds the +0x130 block with vtable +0x510, clears +0x14c | I |
| 0x700092fd3c | sets vtable +0xc80 then tails f_700092c010 | I |
| 0x700092fe24 | reads a 4-byte field and advances the +0xc cursor | I |
| 0x700092ffac | parses the next length-prefixed block from the +0x0 buffer | I |
| 0x7000930eec | returns the fixed sub-mode id 2 | I |
| 0x7000930f00 | counts the entries at +0x0 and appends via f_700093107c | I |
| 0x700093107c | builds the +0x130 block with vtable +0x4f8, clears +0x148 | I |
| 0x70009310d4 | destructor: vtable +0x4f8, releases the +0x198 subobject | I |
| 0x7000931478 | copies an SSO string with memmove then calls f_70004aa4d8 | I |
| 0x70009315b0 | initializes object: zeroes +0x0/+0x8, stores 0x2002 at +0x10 | I |
| 0x70009316c0 | compares vector ends at +0x78, then calls f_70009b7c94 and f_7000a5aa90 | I |
| 0x70009318a0 | compares +0x78 pair and stores 0x20 word at x8 | I |
| 0x7000931954 | stores x1 at +0x0, 1 at +0x8, clears +0x90 | I |
| 0x7000931a3c | reads byte +0x1f8, strlen, tails f_7000931bf0 | I |
| 0x7000931b40 | when state +0x8 equals 2, dispatches vtable +0x40 | I |
| 0x7000931b78 | state +0x8 == 2 guard; reads +0x78 span and +0x90 | I |
| 0x7000931bf0 | checks +0x78 vector, stores 0x20, calls f_70008f3b58 | I |
| 0x7000931d34 | selects pointer by bit +0x40, copies via f_70000e3b50 | I |
| 0x700093202c | constructs copy of string x1, stores length at +0x8 | I |
| 0x70009321b0 | checks vector +0x80, calls f_7000932354 then f_70009322c0 | I |
| 0x70009322c0 | compares +0x78 pair; calls f_700000e650 with x0+0x4c0 | I |
| 0x7000932368 | vtable slot 1: calls f_7001541118, compares +0x8 and +0x18 | I |
| 0x700093242c | vtable slot 2: operator new, calls f_70009321b0 and f_700091d3e0 | I |
| 0x7000932738 | allocates after f_70009d5320 check, calls f_7000933374 | I |
| 0x7000932f74 | initializes object: pointer at +0x0, flags +0x10/+0x11 | I |
| 0x70009343c0 | virtual destructor: calls f_70009343bc then free | C |
| 0x7000934580 | masks x1 to 16 bits, calls f_7001833990, f_7001868a48 | I |
| 0x70009346f0 | sets int array element at +0x8 when x1 <= 4 | I |
| 0x7000934704 | reads int array element at +0x8 for x1 <= 4 | I |
| 0x7000934720 | sets int array element at +0x1c when x1 <= 6 | I |
| 0x7000934734 | reads array element +0x1c then stores x1 at +0x38 | I |
| 0x7000934760 | sets array element +0x3c (x1 <= 4) and returns it | I |
| 0x7000934780 | sets int array element at +0x50 when x1 <= 6 | I |
| 0x7000934794 | reads array element +0x50 then stores x1 at +0x6c | I |
| 0x70009347c0 | cursor read: consumes 4 bytes at +0xc, returns 1 | I |
| 0x7000934a00 | parses count from cursor +0x8/+0xc and advances it | I |
| 0x7000934e68 | fills +0x48..+0x68 with 0xff000000ff, +0x9c byte pattern | I |
| 0x7000934ec4 | advances cursor by 0x15 then tails f_70009347c0 | I |
| 0x70009350a0 | reads cursor +0xc, calls f_7000934a00 parser | I |
| 0x700093524c | vtable slot 2: operator new(8), calls f_7000935758, tails f_70009321b0 | I |
| 0x70009352d8 | vtable slot 2: operator new(8) at +0x2b8, tails f_70009321b0 | I |
| 0x7000935364 | vtable slot 2: allocates 8 bytes, calls f_7000935758, f_70009321b0 | I |
| 0x70009353f0 | vtable slot 2: allocates 8 bytes then tails f_70009321b0 | I |
| 0x700093547c | vtable slot 2: builds 8-byte node, calls f_7000935758, f_70009321b0 | I |
| 0x7000935508 | vtable slot 2: allocates 8 bytes, calls f_7000935758, tails f_70009321b0 | I |
| 0x70009355a0 | vtable slot 2: allocates node at +0x2b8, calls f_7000935758 | I |
| 0x7000935638 | vtable slot 2: allocates 8 bytes then calls f_7000935aec | I |
| 0x70009356c8 | vtable slot 2: allocates 8 bytes then calls f_7000935ee0 | I |
| 0x7000935758 | stores args at +0x10/+0x14/+0x18, calls f_70009062fc | I |
| 0x70009357d4 | fills two pointers from globals, tails f_7001539c80 | I |
| 0x7000935aec | stores global +0xfe8 pointer at +0x8, calls f_700094b660 | I |
| 0x7000935b5c | stores +0xfe8 globals, calls f_700094b7a0, tails f_7000935cac | I |
| 0x7000935ee0 | logs 'Joining solo game session' and builds join request | C |
| 0x70009362e0 | virtual destructor: calls f_70008f5de8 then free | C |
| 0x70009363e8 | virtual destructor: clears +0xff0 pointer, frees object | C |
| 0x70009365a4 | checks x2, calls free-agent round helper f_70008ec97c | C |
| 0x70009366f4 | returns low bit of f_70008ed2d8 result | I |
| 0x7000936710 | tests whether counter at +0x6c8 plus one is zero | I |
| 0x7000936730 | checks +0x690 equals 5, branches to reset, returns 2 | I |
| 0x70009367e4 | loads stats.bin via f_70009a34ac then runs league reset | C |
| 0x7000936820 | iterates players, builds '%s%d/player.xml' paths | C |
| 0x7000936bb0 | clears fields +0x98..+0xa0 and tails f_7000ab3610 | I |
| 0x7000936c4c | virtual destructor: calls f_7000936bec then free | C |
| 0x7000937410 | walks list at +0x6c0, calls f_700185c600 and f_700181ab84 | I |
| 0x7000938434 | compares range +0x8, memmoves, builds 'Leagues' string | C |
| 0x7000938c10 | rebuilds map with memmove, tails f_700153865c | I |
| 0x7000939010 | locks +0x60, calls f_7000939d58, frees tree via f_700093b8fc | I |
| 0x7000939214 | tails f_700093b8fc with node pointer from +0x20 | I |
| 0x70009392ac | calls f_7000939010 then f_7001541118 | I |
| 0x70009392d8 | handles platform session left: f_7000939338, f_700093d7ec | C |
| 0x700093975c | locks +0x60, frees session +0x148 via f_7001536304 | I |
| 0x700093994c | tests +0x58 equals 0xf under lock, calls f_700093c770 | I |
| 0x70009399b0 | locks, runs f_700093c870 then stores result at +0x58 | I |
| 0x7000939bac | if session +0x188 exists, calls f_700093d980 | I |
| 0x7000939d18 | forwards +0x188 object to f_700093c700 | I |
| 0x7000939d28 | forwards +0x188 object to f_700093da80 | I |
| 0x7000939d38 | returns whether byte +0x1c of object +0x188 is set | I |
| 0x7000939d58 | dispatches on id +0x48, calls f_7001525490 and f_700093ca14 | I |
| 0x700093a388 | id +0x48 lookup then hex-format via f_7001538a18 | C |
| 0x700093a638 | id +0x48 lookup, hex-format via f_7001538a18 | C |
| 0x700093ab40 | id +0x48 lookup then virtual dispatch through +0x10 | I |
| 0x700093b3c4 | copies 16 bytes from x1 to +0xd8, tails f_7001539538 | I |
| 0x700093b3d8 | if +0x40 set, calls f_70014f14f0 and f_70014f1580 | I |
| 0x700093b54c | frees list at +0x60 after clearing vtable pointer | C |
| 0x700093b8bc | frees tree at +0x20 via f_700093b8fc then f_7001541118 | I |
| 0x700093b8fc | recursively frees binary tree nodes and their payloads | C |
| 0x700093ba64 | clears vtable pointer and destroys list at +0x60 | I |
| 0x700093bfd4 | inits create/join/migrate request at +0x8, tails f_70014f3380 | I |
| 0x700093c0e0 | locks, calls f_700093d040 then tails f_700093c458 | I |
| 0x700093c458 | clears flag +0x118 bit0 and +0x18, calls f_700151bef8 | I |
| 0x700093c654 | copies 16 bytes to +0x108 then tails f_700093c458 | I |
| 0x700093c700 | computes entry count from +0x1b0 (0x80 each) and tests +0x40 | I |
| 0x700093c770 | if +0x30 set and +0x8 equals 2, calls f_70014f2a70 | I |
| 0x700093c870 | iterates list at +0x30, calls f_700093e1f0 per entry | I |
| 0x700093ca14 | conditionally locks +0x8, calls f_700093d040 | I |
| 0x700093d040 | reads +0x408 object, calls f_70018ccb44 and f_700151c798 | I |
| 0x700093d4a0 | party member change: removes voice chat member via f_70018cc528 | C |
| 0x700093d724 | constructs list at +0x68 with global vtable +0xbf8 | I |
| 0x700093d91c | locks +0x8, releases object +0x30 via f_700151d50c | I |
| 0x700093d980 | copies member record via memcpy, calls f_70014f2cdc | I |
| 0x700093da80 | computes +0x1b0 count, calls f_700093df94 twice | I |
| 0x700093dfb0 | rebuilds index at +0x18 with memmove, tails f_700093e488 | I |
| 0x700093e49c | calls f_7001541118 then compares node pointers +0x8/+0x18 | I |
| 0x700093e624 | initializes object with vtable +0xc10, starts f_7001513044 request | I |
| 0x700093e6e0 | locks +0x10, builds node via f_700094fa90 | I |
| 0x700093e970 | constructs container with vtable +0xc48 holding list +0x50 | I |
| 0x700093ec3c | walks list at +0x1d0, calls f_7001535880/f_7001535e00 per entry | I |
| 0x700093ee00 | locks +0x10, inserts into set at +0x1e0 via f_700094f944 | I |
| 0x700093ef10 | locks +0x10 and clears list at +0x1d0 | I |
| 0x700093ef88 | locks +0x10 and reshapes list at +0x1d0 | I |
| 0x700093f1b0 | iterates array +0x238, calls f_70009546f0 and f_700066f390 | I |
| 0x700093f5d8 | locks +0x10 and frees list +0x1d0 via f_7001536304 | I |
| 0x700093f61c | locks +0x10 and clears set +0x1e0 via f_700094f884 | I |
| 0x700093f680 | returns count of array at +0x238 under lock | I |
| 0x700093f730 | locks +0x10 and lazily initializes statics via guarded init | C |
| 0x700093f830 | locks +0x10, guarded static init, fills array +0x238 | C |
| 0x700093fe40 | slot 5: copies 16-byte key to +0x330, calls f_700094311c | I |

</details>
<details>
<summary>0x7000940000 – 0x700097ffff · 212 functions</summary>

| Address | Role | Tag |
|---|---|---|
| 0x70009400c0 | checks globals then walks array +0x238 via f_70009a6de4 | I |
| 0x7000940f04 | stores byte x3 at +0x364 when x3 <= 4, calls f_700184c1e4 | I |
| 0x7000940fb0 | constructs from vtable +0xc60, calls f_70009412a8/f_700094138c | I |
| 0x70009412a8 | initializes with vtable +0xc88 and reads field +0xa8 | I |
| 0x700094138c | initializes with vtable +0xc90, branches on flag +0x140 bit0 | I |
| 0x7000941c84 | rebuilds table with memmove, tails f_7000941dcc | I |
| 0x7000941de0 | rebuilds index at +0x10 via memmove, calls f_700094218c | I |
| 0x700094218c | large table rebuild at +0x18 with memcpy/memmove, tails f_7000942fa0 | I |
| 0x7000942fa0 | destroys table at +0x410 via f_70008f59ac then frees | C |
| 0x700094311c | copies record header, calls f_70009433a8, stores +0x460 | I |
| 0x70009433a8 | copies 8-byte field, calls f_70008e5780, tails f_70009439bc | I |
| 0x7000943754 | rebuilds table at +0x10 with memmove, tails f_7000943c64 | I |
| 0x7000943c78 | recursively destroys tree nodes then container via f_7000942fa0 | I |
| 0x7000943f24 | destroys perk manager via f_7000943e60 then f_7001541118 | C |
| 0x7000943f50 | creates singleton perk manager at +0xf40 via f_7000943cd8 | C |
| 0x7000943fa0 | virtual call on singleton +0xf40 through vtable +0x8 | I |
| 0x7000943fd8 | returns bounds-checked element x1 of 0xa0-byte array | I |
| 0x7000944008 | returns element count of 0xa0-byte records at +0x8 | I |
| 0x7000944024 | erases element at +0x10 via f_70009440e4 then f_70009442f0 | I |
| 0x7000944070 | pops last 0xa0-byte element and destroys it via f_70009440e4 | I |
| 0x70009440e4 | rebuilds vector at +0x58 with memmove, calls f_70009440d0 | I |
| 0x7000944450 | initializes record, copies via f_7000945a50 and f_7000011b50 | I |
| 0x700094499c | checks globals then tails f_7000945b3c | I |
| 0x7000944c08 | calls f_7000944b08, f_7001541118, tails f_70009453a0 | I |
| 0x7000944e50 | copies record (id 0x34db) via f_7000945a50/f_7000011b50 | I |
| 0x7000945020 | copies record fields via f_7000945a50 and f_7000011b50 | I |
| 0x7000945344 | compares records at +0x8 via f_7000945f10, calls f_7001524700 | I |
| 0x70009453a0 | copies record reading +0x14, calls f_7000945a50 | I |
| 0x70009456c8 | handles disconnect: logs '%s Disconnected.', calls f_7000945800 | C |
| 0x7000945800 | copies profile name string, references 'XBLWEB' | C |
| 0x7000945a50 | initializes record header from global +0x760 | I |
| 0x7000945b3c | recursively frees tree nodes via f_70015410b4 | I |
| 0x7000945e00 | slot 4 comparator: compares fields +0x8 of both objects | I |
| 0x7000945f10 | searches list for matching key via f_70000571c0 | I |
| 0x7000946018 | initializes with vtable +0x208 then calls f_7001541118 | I |
| 0x7000946078 | dispatches auth event through vtable, tails f_70014f13c0 | I |
| 0x700094628c | calls f_7001541064 with size 0x48 then f_7001507588 | I |
| 0x70009462b8 | calls f_7001541064 with size 0x38 then f_7001508698 | I |
| 0x70009462e4 | calls f_7001541064 with size 0x28 then f_7001508fac | I |
| 0x7000946310 | calls f_7001541064 with size 0x20 then f_7001509420 | I |
| 0x700094633c | calls f_7001541064 with size 0x20 then f_7001509740 | I |
| 0x7000946368 | calls f_7001541064 with size 0x70 then f_7001509a04 | I |
| 0x7000946394 | calls f_7001541064 with size 0x48 then f_700150a114 | I |
| 0x70009463c0 | calls f_7001541064 with size 0x50 then f_700150a658 | I |
| 0x70009463ec | calls f_7001541064 with size 0x10 then f_700150a820 | I |
| 0x7000946418 | calls f_7001541064 with size 0x40 then f_700150af20 | I |
| 0x7000946444 | calls f_7001541064 with size 0x30 then f_700150b5a0 | I |
| 0x7000946470 | calls f_7001541064 with size 0x20 then f_700150bf54 | I |
| 0x700094649c | calls f_7001541064 with size 0x138 then f_700150b774 | I |
| 0x70009464c8 | calls f_7001541064 with size 0x20 then f_7001507c50 | I |
| 0x70009468f0 | formats profile fields with snprintf, calls f_7000a36320 | I |
| 0x7000946c30 | guards profile +0x318 then calls f_7000a34870 | I |
| 0x7000946c68 | guards profile +0x318 then calls f_7000a34b30 | I |
| 0x7000946d48 | guards profile +0x318, calls f_7000a352a0 and f_7000a31320 | I |
| 0x7000946d90 | guards profile +0x318, calls f_7000a352b0 and f_7000a31320 | I |
| 0x7000946dd8 | guards profile +0x318, calls f_7000a355a8 (invalid time played) | C |
| 0x7000946e20 | guards profile +0x318, calls f_7000a356d4 and f_7000a31320 | I |
| 0x7000946f50 | guards profile +0x318 then calls f_7000a36948 | I |
| 0x7000947048 | copies string into profile record, stamps time() | I |
| 0x7000947190 | updates profile field via f_7000a33950 and time() | I |
| 0x70009472c0 | writes string list into profile via f_7001506b0c | I |
| 0x7000947560 | writes another profile string list via f_700150953c | I |
| 0x7000947800 | updates timestamped profile field via f_700150985c | I |
| 0x7000947b50 | copies profile list via f_700150a01c, calls f_70009492a0 | I |
| 0x7000948090 | updates profile field via f_700150a90c, calls f_7000a31764 | I |
| 0x70009485a0 | updates profile record via f_700150b4dc and stamps time | I |
| 0x7000948748 | updates profile via f_700150bd50, field id 0xac0c | I |
| 0x7000948bdc | updates profile via f_700150a67c, field id 0xa840 | I |
| 0x7000948c40 | constructs container with vtable +0xfd0 holding list +0x40 | I |
| 0x7000948d94 | checks +0x3a8+0x1c then formats profile string | I |
| 0x7000948ea4 | initializes container, branches on flag +0x50 bit 0 | I |
| 0x70009498c4 | constructor: sets vtable +0x280, zeroes +0x40 and +0x70 | I |
| 0x7000949910 | constructs with vtable +0xfe8 holding list +0x68 | I |
| 0x7000949a1c | calls f_700150f45c then f_70008f5de8 with flag | I |
| 0x7000949aa8 | calls f_700150f4e8 then virtual method +0x60 | I |
| 0x7000949ae4 | early-outs on +0x64, calls f_700150fbf4 | I |
| 0x7000949b94 | counts 0x18-byte records at +0x68, lazy static init | C |
| 0x7000949ca0 | calls f_700150f9a8 with x1/x2 then f_70008f5de8 | I |
| 0x7000949d3c | computes index into array +0x48, tails f_700094a328 | I |
| 0x700094a33c | allocates 0x108-byte object and tails f_700094a4cc | I |
| 0x700094a4cc | reads +0x40 state byte and pointer, calls f_7001511840 | I |
| 0x700094a5ac | tests +0x40 state byte +0xa0 and pointer +0xa8 | I |
| 0x700094a5c8 | calls f_7001511e88 then f_70008f5de8 | I |
| 0x700094a658 | reads +0x40, calls f_700094a6f0 and f_7001511f90 | I |
| 0x700094a6f0 | if list +0x28 nonempty, looks up via f_7001538cc4 | I |
| 0x700094a8c0 | reads +0x40 and +0x78, calls f_7001512388 | I |
| 0x700094a9cc | calls f_7001512010 then returns +0x40 dword +0xc8 | I |
| 0x700094aa84 | clears dword +0xc8 of object at +0x40 | I |
| 0x700094aa90 | checks list +0x58 then tails f_700094a6f0 | I |
| 0x700094ab5c | tests +0x40 state then tails f_700094cbc0 | I |
| 0x700094abd0 | returns count of 0x18-byte list at +0x40+0x28 | I |
| 0x700094abf0 | compares list count at +0x40+0x28, calls f_7001538768 | I |
| 0x700094ac60 | tests nested pointer +0x40 then +0x78 and returns boolean | I |
| 0x700094ad88 | lock wrapper: indexes container at +0x40, calls f_700094ae20 | I |
| 0x700094ae20 | early-outs unless f_700094ac60 true, then updates entry fields | I |
| 0x700094afa4 | lock wrapper like f_700094ad88, dispatches to f_700094b040 | I |
| 0x700094b040 | early-outs unless f_700094ac60 true, then stores byte flag | I |
| 0x700094b180 | guarded update after f_700094ac60 check plus time() call | I |
| 0x700094b2e0 | compares timestamp pair at +0x28 then calls f_700094ae20 | I |
| 0x700094b380 | computes timestamp delta at +0x28, calls f_700094ae20 | I |
| 0x700094b430 | computes timestamp delta at +0x28, calls f_700094b180 | I |
| 0x700094b4e0 | computes timestamp delta at +0x28, calls f_700094b040 | I |
| 0x700094b590 | refreshes all three variants: f_700094ae20, f_700094b180, f_700094b040 | I |
| 0x700094b660 | grows buffer at +0x40 then copies element via f_700094b7a0 | I |
| 0x700094b7a0 | memmove of elements inside container at +0x40 | I |
| 0x700094b824 | stores 16 bytes at +0xb8, returns dword at +0xcc | I |
| 0x700094b84c | assigns string at +0xf0, returns byte at +0xe8 | I |
| 0x700094b884 | returns true when dword at +0xcc equals one | I |
| 0x700094b974 | zeroes dword at +0xcc, tail-calls f_7001538768 on +0xd0 | I |
| 0x700094b990 | forfeit-response handler: loads +0xb8 then tail f_70014f13c0 | I |
| 0x700094bbbc | allocates 0x20 bytes and calls constructor f_7001511ae0 | I |
| 0x700094bbe8 | allocates 0xd0 bytes and calls constructor f_7001511e64 | I |
| 0x700094bc14 | allocates 0x170 bytes and calls constructor f_7001511ed0 | I |
| 0x700094bc40 | allocates 0x20 bytes and calls constructor f_7001511fd8 | I |
| 0x700094bc6c | allocates 0xf0 bytes and calls constructor f_7001512058 | I |
| 0x700094bc98 | allocates 0x40 bytes and calls constructor f_7001512218 | I |
| 0x700094bcc4 | allocates 0xe8 bytes and calls constructor f_70015123d0 | I |
| 0x700094c060 | forfeit response: indexes vector at x1+0x8, calls f_700094ed00 | I |
| 0x700094c1a0 | parses forfeit response entries, calls f_700094f0d0 and f_700094efa0 | I |
| 0x700094c950 | sets vtable from [x8+0x38]+0x10, walks nodes via f_700094cb60 | I |
| 0x700094cb34 | calls f_700094c950 then operator delete f_7001541118 | I |
| 0x700094cb60 | recursively walks both children of tree node, tail f_700094d3e0 | I |
| 0x700094d010 | tree lookup reading node +0x8 then +0x78, returns boolean | I |
| 0x700094d1a0 | compares two keys with x0==x1 early-out, calls f_700094d010 | I |
| 0x700094d3e0 | second comparer of two keys, calls f_700094d010 | I |
| 0x700094d610 | calls f_700094d010 twice and combines both results | I |
| 0x700094d770 | walks structure reading +0x438 and calls f_700094d010 | I |
| 0x700094db70 | walk reading +0x438 writes 16 bytes at node-0x10 | I |
| 0x700094df70 | iterates range [x0,x1), calls f_700094d610 and f_700094e1d0 | I |
| 0x700094e1d0 | merges nodes: calls f_700094d610 then f_700094d010 | I |
| 0x700094e360 | handles x2 >= 2 branch then calls f_700094d010 | I |
| 0x700094e4e0 | builds range [x0,x1) calling f_700094d010 repeatedly | I |
| 0x700094eb14 | constructs string member, sets vtable from +0xc0 | I |
| 0x700094ed00 | fills vector via f_700093e488, reads field at +0x10 | I |
| 0x700094efa0 | iterates list at +0x8 calling f_700094f0d0 | I |
| 0x700094f0d0 | erases or emplaces element at +0x38, calls f_700094eb14 | I |
| 0x700094f67c | initialises object: vtable from +0x390, zeroes +0x40 and +0x50 | I |
| 0x700094f6b4 | destructor: vtable from +0x1a0, frees member at +0x40 | I |
| 0x700094f738 | copies map entry from x21+0x10, tail f_7001530fb0 | I |
| 0x700094f884 | memcpy of end-begin bytes then tail f_7001530fb0 | I |
| 0x700094f944 | calls f_70015155d8 on stack temp then f_7001530fb0 | I |
| 0x700094f980 | checks range at +0x48 empty, then tail f_700094fa90 | I |
| 0x700094fa90 | memmove in buffer at +0x40, tail f_70014f13c0 via +0x250 | I |
| 0x700094fc38 | allocates 0x28 bytes and calls constructor f_7001513728 | I |
| 0x700094fc64 | allocates 0x68 bytes and calls constructor f_7001513c00 | I |
| 0x700094fc90 | allocates 0x428 bytes and calls constructor f_70015137cc | I |
| 0x700094fcbc | allocates 0x4d0 bytes and calls constructor f_7001514388 | I |
| 0x700094fce8 | allocates 0x20 bytes and calls constructor f_70015153e0 | I |
| 0x700094fd14 | allocates 0x70 bytes and calls constructor f_7001514894 | I |
| 0x700094fd40 | allocates 0x18 bytes and calls constructor f_7001514cd0 | I |
| 0x700094fd6c | allocates 0x10 bytes and calls constructor f_7001514e98 | I |
| 0x700094fd98 | allocates 0x10 bytes and calls constructor f_700151478c | I |
| 0x700094fdc4 | allocates 0x28 bytes and calls constructor f_70015150ac | I |
| 0x700095024c | initialises cache: vtable from +0x260, clears +0x1360 | I |
| 0x70009502d0 | destructor: resets vtable from +0x260, frees tree at +0x1330 | I |
| 0x7000950450 | lock wrapper calling expiry pass f_7000950490 for +0x28 | C |
| 0x7000950610 | locks +0x28 then parses roster batch via f_70009544b0 | I |
| 0x7000951068 | registers roster completion via f_70009510c0, stores result at +0x10 | C |
| 0x70009513d8 | locks +0x28, calls f_7000951430, then unlocks | I |
| 0x7000951430 | walks list at +0x1338 and invokes callbacks | I |
| 0x7000951d90 | destroys element range at +0x1330 to +0x1338 | I |
| 0x70009537e0 | constructor: vtable from +0x5a0, reads member at +0x20 | I |
| 0x70009538a0 | destructor: vtable from +0x290, frees and tail f_7000953b00 | I |
| 0x7000953b00 | recursively deletes both children of tree node | I |
| 0x7000953b6c | initialises object: vtable from +0x5c0, zeroes +0x40 | I |
| 0x7000953be4 | callback: branches on flag then tail f_70014f13c0 via +0xe50 | I |
| 0x7000953cc4 | allocates 0x13a0 bytes and calls constructor f_70014f645c | I |
| 0x7000953cf0 | allocates 0x28 bytes and calls constructor f_70014f6480 | I |
| 0x7000953d1c | allocates 0x1400 bytes and calls constructor f_70014f688c | I |
| 0x7000953d48 | allocates 0x28 bytes and calls constructor f_70014f68b0 | I |
| 0x7000953f70 | clamped table lookup in dword array at +0x5a4, default 2 | I |
| 0x7000953f90 | compares 16-bit fields at +0x130 of two objects | I |
| 0x7000953fb0 | allocates, memsets, calls roster parser f_7000955a88 | I |
| 0x70009540f0 | zeroes +0x38, memsets 0x808 bytes at +0xaf0, then virtual tail | I |
| 0x7000954194 | deleting destructor: calls f_700095416c then free | I |
| 0x70009541c0 | validates counter at +0x38 <= 0xff, calls f_70018450e8 | I |
| 0x70009543f0 | indexes 0x550-byte slots at +0xae8, returns entry+0x48 | I |
| 0x7000954484 | clamped lookup of 0x550-byte slot, stores pointer to caller | I |
| 0x70009544b0 | looks up roster player by id in 0x550-stride array | I |
| 0x70009546f0 | copies roster player records with memcpy, calls f_70018450e8 | I |
| 0x7000955230 | walks entries at +0xae8, calls f_7000574c40 on +0x971 | I |
| 0x7000955760 | formats a number with std::to_string and copies the text | I |
| 0x7000955a88 | parses roster record, fills +0x110, tail f_7001844768 | I |
| 0x7000956038 | sets vtable from +0x700, tail f_70015410f8 on +0x8 | I |
| 0x7000956050 | destructor: vtable from +0x2c8, frees member | I |
| 0x7000956090 | loads career stat totals via f_700183a360 into entry | C |
| 0x7000956170 | clears pointer at +0x68 unless byte at +0xa2 set | I |
| 0x7000956250 | loads career stats via f_7000a83760, updates entry fields | I |
| 0x7000956a1c | virtual stub returning zero, eight-byte body | H |
| 0x700095fa6c | dispatches virtual slot +0x18 on ref at x1+0x20 | I |
| 0x700095fad8 | dispatches virtual slot +0x18 on ref at x1+0x20 | I |
| 0x700095fb44 | dispatches virtual slot +0x18 on ref at x1+0x20 | I |
| 0x700095fbb0 | virtual dispatch on ref at +0x20, throws on bad target | I |
| 0x700095fc90 | dispatches virtual slot +0x18 on ref at x1+0x20 | I |
| 0x700095fcfc | dispatches virtual slot +0x18 on ref at x1+0x20 | I |
| 0x700096a38c | dispatches virtual slot +0x18 on ref at x1+0x20 | I |
| 0x700096a3f8 | dispatches virtual slot +0x18 on ref at x1+0x20 | I |
| 0x700096d34c | guarded 16-bit store at +0x1c from source +0x20 | I |
| 0x700096d3d0 | returns std::string data pointer and size, SSO flag at +0x0 | I |
| 0x700096d50c | copies string fields with strncpy and memmove | I |
| 0x700097922c | initialises object: vtable, zeroes dword at +0x10 | I |
| 0x7000979248 | calls f_7000979244 then operator delete | I |
| 0x700097cd30 | returns true when dword at +0x50 is non-zero | I |
| 0x700097cd60 | stores byte +0x5d9 and string +0x5e0, calls f_700097ce40 | I |
| 0x700097ce40 | builds strings and vector from +0x10 data | I |
| 0x700097d21c | vtable slot 1: calls f_7001541118 then compares fields | I |
| 0x700097d2e0 | looks up service by name using memcmp on map at +0x8 | I |
| 0x700097d720 | stores pointer at +0x8, sets vtable, walks map | I |
| 0x700097da68 | string map lookup: strlen then compares key at +0x8 | I |
| 0x700097e1b0 | map lookup comparing node key at +0x10 via strcmp | I |
| 0x700097e8f0 | resizes vector at +0x8 by (end-begin)>>2, calls f_700097ea20 | I |
| 0x700097ea20 | registers player fields: jersey number, flags, contract length | C |

</details>
<details>
<summary>0x7000980000 – 0x70009bffff · 344 functions</summary>

| Address | Role | Tag |
|---|---|---|
| 0x7000982850 | allocates 0x48-byte descriptor, registers field reader f_70009829c0 | I |
| 0x7000999bf0 | copies vector range at +0x8, tail f_700099a030 | I |
| 0x700099a1fc | 16-bit setter at +0x9c over base +0x50, returns previous | I |
| 0x700099a214 | 16-bit setter at +0x9e over base +0x60, returns 7 bits | I |
| 0x700099a238 | writes 7 bits into qword at +0x74, returns 2 bits | I |
| 0x700099a254 | writes 2 bits at +0x70, returns 2 bits at +0x74 | I |
| 0x700099a270 | writes 2 bits at +0x74, returns 9 bits there | I |
| 0x700099a294 | writes 9 bits at +0x74, returns 7 bits there | I |
| 0x700099a2b0 | writes 7 bits at +0x74, returns 7 bits at +0x84 | I |
| 0x700099a2cc | writes 7 bits at +0x84, returns 7 bits there | I |
| 0x700099a2e8 | writes 7 bits at +0x84, returns 3 bits at +0x74 | I |
| 0x700099a308 | writes 3 bits at +0x74, returns 7 bits at +0x8c | I |
| 0x700099a32c | writes 7 bits at +0x8c, returns 8 bits at +0xa2 | I |
| 0x700099a344 | stores byte at +0xa2, sets bit 21 in dword at +0x70 | I |
| 0x700099a364 | writes 3 bits at +0x70, sets 16-bit at +0x9a | I |
| 0x700099a390 | writes 1 bit at +0x7c, returns 9 bits at +0x70 | I |
| 0x700099a3b0 | writes 9 bits at +0x70, returns 5 bits at +0x7c | I |
| 0x700099a3cc | writes 5 bits at +0x7c, returns 4 bits at +0x88 | I |
| 0x700099a3ec | writes 4 bits at +0x84, returns 4 bits there | I |
| 0x700099a40c | writes 4 bits at +0x84, returns 4 bits there | I |
| 0x700099a42c | writes 4 bits at +0x84, returns 4 bits there | I |
| 0x700099a44c | writes 4 bits at +0x84, returns 4 bits there | I |
| 0x700099a46c | writes 4 bits at +0x84, returns 4 bits at +0x8a | I |
| 0x700099a48c | writes 4 bits at +0x84, returns 4 bits at +0x7c | I |
| 0x700099a4ac | writes 4 bits at +0x7c, sets dword +0x94, returns 6 bits | I |
| 0x700099a4dc | writes 6 bits at +0x7c, returns 6 bits at +0x74 | I |
| 0x700099a4fc | writes 6 bits at +0x74, stores byte +0xa8, returns 6 bits | I |
| 0x700099a52c | writes 6 bits at +0x74, returns 5 bits at +0x80 | I |
| 0x700099a54c | writes 5 bits at +0x7c, returns 1 bit at +0x2 | I |
| 0x700099a56c | sets bit 18 of dword at +0x0 from x1 bit 0 | I |
| 0x700099a5f8 | writes 4 bits into 16-bit field at +0x8, returns 4 bits | I |
| 0x700099a614 | writes 4 bits at +0x8, returns 2 bits at +0x9 | I |
| 0x700099a638 | writes 2 bits at +0x8 bits 8-9, continues at +0x4 | I |
| 0x700099a77c | writes 2 bits at +0x0, returns 2 bits there | I |
| 0x700099a798 | writes 2 bits at +0x0, returns 2 bits there | I |
| 0x700099a7b4 | writes 2 bits at +0x0, returns 5 bits at +0x8 | I |
| 0x700099a7d0 | writes 5 bits at +0x8, returns 2 bits there | I |
| 0x700099a7ec | writes 2 bits at +0x8, sets 16-bit +0xc and byte +0x4a | I |
| 0x700099a828 | writes 2 bits at +0x0, returns 1 bit there | I |
| 0x700099a848 | writes 1 bit at +0x0, returns 2 bits there | I |
| 0x700099a864 | writes 2 bits at +0x0, returns 2 bits there | I |
| 0x700099a884 | writes 2 bits at +0x0, returns 2 bits there | I |
| 0x700099a8a4 | writes 2 bits at +0x0, sets byte +0x4b, returns 1 bit | I |
| 0x700099a8d4 | writes 1 bit at +0x0, returns 1 bit there | I |
| 0x700099a8f0 | writes 1 bit at +0x0, returns 1 bit there | I |
| 0x700099a90c | writes 1 bit at +0x0, returns 2 bits there | I |
| 0x700099a92c | writes 2 bits at +0x0, returns 1 bit there | I |
| 0x700099a94c | writes 1 bit at +0x0, sets bytes +0x4e, +0x4c, +0x4d | I |
| 0x700099a998 | writes 2 bits at +0x8, sets byte +0x4f, returns 3 bits | I |
| 0x700099a9c4 | writes 3 bits at +0x8, returns 3 bits there | I |
| 0x700099a9e0 | writes 3 bits at +0x8, sets byte +0x50, returns 3 bits | I |
| 0x700099aa0c | writes 3 bits at +0x8, sets byte +0x51, returns 2 bits | I |
| 0x700099aa38 | writes 2 bits at +0x0, returns 2 bits there | I |
| 0x700099aa58 | writes 2 bits at +0x0, sets byte +0x52, returns 2 bits | I |
| 0x700099aa88 | writes 2 bits at +0x0, returns 2 bits there | I |
| 0x700099aaa4 | writes 2 bits at +0x0, returns 3 bits there | I |
| 0x700099aac0 | writes 3 bits at +0x0, returns 2 bits at +0x8 | I |
| 0x700099aae0 | writes 2 bits at +0x8, returns 3 bits there | I |
| 0x700099aafc | writes 3 bits at +0x8, returns 2 bits at +0x5 | I |
| 0x700099ab18 | writes 2 bits at +0x0, returns 2 bits at +0x8 | I |
| 0x700099ab38 | writes 2 bits at +0x8, returns 3 bits at +0x0 | I |
| 0x700099ab54 | writes 3 bits at +0x0, returns 2 bits at +0xb | I |
| 0x700099ab78 | writes 2 bits at +0x8, returns 2 bits at +0x0 | I |
| 0x700099ab94 | writes 2 bits at +0x0, returns 2 bits there | I |
| 0x700099abb0 | writes 2 bits at +0x0, returns 2 bits there | I |
| 0x700099abd4 | writes 2 bits at +0x0, sets byte +0x54, returns 2 bits | I |
| 0x700099ac00 | writes 2 bits at +0x0, sets byte +0x53, returns 2 bits | I |
| 0x700099ac30 | writes 2 bits at +0x0, returns 2 bits there | I |
| 0x700099ac50 | writes 2 bits at +0x0, returns 1 bit there | I |
| 0x700099ac70 | writes 1 bit at +0x0, returns 2 bits at +0x4 | I |
| 0x700099ac8c | writes 2 bits at +0x0, returns 2 bits there | I |
| 0x700099acac | writes 2 bits at +0x0, returns 2 bits there | I |
| 0x700099acc8 | writes 2 bits at +0x0, sets byte +0x55, returns 2 bits | I |
| 0x700099acf4 | writes 2 bits at +0x0, returns 2 bits there | I |
| 0x700099ad10 | writes 2 bits at +0x0, returns 1 bit at +0x8 | I |
| 0x700099ad2c | writes 1 bit at +0x8, returns 1 bit at +0x0 | I |
| 0x700099ad48 | writes 1 bit at +0x0, returns 1 bit there | I |
| 0x700099ad68 | writes 1 bit at +0x0, returns 1 bit there | I |
| 0x700099ad88 | writes 1 bit at +0x0, no readback | I |
| 0x700099ad9c | converts float argument to int, tail f_700183e978 | I |
| 0x700099addc | converts int argument to float and subtracts two floats | I |
| 0x700099b478 | reads flag byte +0x8 and pointer +0x18, calls f_700153a190 | I |
| 0x700099b55c | constructor sets vtable from object +0x7a8, tests +0x8 flag | I |
| 0x70009a2c60 | returns pair: subobject +0xc8 at +0x10 plus second word | I |
| 0x70009a2c7c | deleting destructor: calls f_70009a2c78 then free | I |
| 0x70009a2ca0 | builds 0x28-byte record with constant 0x3869, calls f_70008b84b0 | I |
| 0x70009a2dc0 | clears +0xc then calls CLiveRosterEngine FetchLatestRosterInfo | C |
| 0x70009a2f0c | calls f_70009a34ac, returns 0 and clears byte +0x34 | I |
| 0x70009a3e60 | times +0x20 subobject against +0x30 counter, formats with snprintf | I |
| 0x70009a3ed0 | stores int at +0x30, tail-calls f_700153865c with +0x20 | I |
| 0x70009a3ee4 | when +0x30 nonzero, uses GetCurrentThread then f_7000aa617c | C |
| 0x70009a40c4 | session setup: stores +0x18, allocates via f_7001541064, calls helpers | I |
| 0x70009a4698 | if global +0x408 set, resolves id +0x18 through f_7001524610 | I |
| 0x70009a4814 | tests +0xc of subobject +0xc0, tail-calls f_70009b2a60 | I |
| 0x70009a4884 | reads session +0xc0/+0x68, calls f_70008f99a0, then virtual call | I |
| 0x70009a4c44 | locks +0xe8 mutex, sets vtable, calls f_700093ef10 and f_70009a5038 | I |
| 0x70009a4fdc | locks +0xe8, calls f_700093ef10 when callback +0xc8 set | I |
| 0x70009a5038 | checks pointers +0x68 and +0x30, calls f_7001535b40, virtual dispatch | I |
| 0x70009a5220 | calls f_70009a4c44 then destructor f_7001541118 | I |
| 0x70009a54b4 | resolves player id +0x18 via f_7001524610, calls f_70009f8af0 | I |
| 0x70009a58fc | locks +0xe8, updates +0xc8 via f_700093f5d8, then f_70009b27e8 | I |
| 0x70009a59f4 | reads +0xc0 subobject, tests field +0xc, tail-calls f_70009b2a60 | I |
| 0x70009a5a08 | returns whether +0x58 byte of +0xc0 subobject is nonzero | I |
| 0x70009a5a2c | calls f_70009b2a4c on +0xc0 and returns inverted result | I |
| 0x70009a5a50 | when state +0x1c equals 6, calls f_7001536230 on +0x30 | I |
| 0x70009a5aac | when +0x30 set and +0x1c not 6, allocates and calls f_70009eb2b0 | I |
| 0x70009a5c0c | resolves session +0xee0, calls f_7001525e80 with id +0x18 | I |
| 0x70009a5c74 | if +0x78 and +0x30 set, calls f_7001535b40 | I |
| 0x70009a5cc0 | locks +0xe8, resets random pool seeds via f_700093eae4 | I |
| 0x70009a5d3c | locks +0xe8, calls f_700093e624 and seed setter f_700093ed1c | I |
| 0x70009a5dc4 | stores id +0x158, assigns string +0x160, sets flag +0x178 | I |
| 0x70009a5e08 | resolves session +0xee0, calls f_7001524610 with id +0x18 | I |
| 0x70009a5e60 | resolves session +0xee0, calls f_700151fcc0 with id +0x18 | I |
| 0x70009a5eb0 | resolves player id +0x18, calls f_70015277ec and f_70015274e8 | I |
| 0x70009a66d0 | friend list walk: calls f_70009a89cc then f_70009a8ba0 | I |
| 0x70009a6718 | constructor sets vtable from global +0x1f0, tests +0x38 flag | I |
| 0x70009a67c0 | constructor from global +0x1f8, initialises fields including +0xc8 | I |
| 0x70009a6c70 | resolves +0x408 table entry for id +0x18, virtual call +0xd0 | I |
| 0x70009a6ca0 | resolves session +0xee0, calls f_700151fce0, returns 0 | I |
| 0x70009a6cf0 | resolves session +0xee0, calls f_700151fce8, returns 0 | I |
| 0x70009a6d40 | looks up id +0x18, returns [+0xc0]+0x68 after f_700151fce8 | I |
| 0x70009a6df0 | if table +0x408 present, resolves id +0x18 via f_7001524610 | I |
| 0x70009a6e30 | stores x1 at [+0xc0]+0x68, returns bit 5 of nested +0x70 byte | I |
| 0x70009a6e58 | on +0xc0 subobject calls f_70009b2a54, f_70009b8cd8, CrossPlay check | C |
| 0x70009a6ec0 | one-time init guarded by __cxa_guard_acquire around +0xf98 | C |
| 0x70009a6f6c | resolves session +0xee0 via f_7001524610, returns 0 if absent | I |
| 0x70009a6fb0 | wrapper returning table +0x408 value for id +0x18 | I |
| 0x70009a6ff0 | wrapper returning entitlements entry for id +0x18 via f_7001524610 | I |
| 0x70009a7030 | wrapper returning chat table entry for id +0x18 | I |
| 0x70009a7070 | wrapper returning store session entry for id +0x18 | I |
| 0x70009a70b0 | wrapper returning +0x408 table entry for id +0x18 | I |
| 0x70009a70f0 | wrapper returning table +0x408 entry, fallback zero | I |
| 0x70009a7130 | wrapper returning table +0x408 entry for id +0x18 | I |
| 0x70009a7170 | wrapper returning table +0x408 entry for id +0x18 | I |
| 0x70009a71b0 | resolves id +0x18 then long processing ending in virtual dispatch | I |
| 0x70009a78c4 | forwards +0xc0 subobject to f_70009b29b0 | I |
| 0x70009a78cc | copies 16 bytes from +0x140 to out+0x8, reads session | I |
| 0x70009a7a50 | walks block list vector, calls CNetPlayer CreateAccount f_70009a7b60 | C |
| 0x70009a7b80 | forwards +0xc0 subobject to f_70009b3508 | I |
| 0x70009a7b88 | returns [+0xc0]+0x50 pointer, null when absent | I |
| 0x70009a83bc | constructor variant: vtable from +0x1f0, tests +0x38 flag | I |
| 0x70009a846c | calls f_70009a67c0 then destructor f_7001541118 | I |
| 0x70009a89cc | resizes string and vector with memmove, sets vtable +0x1f0 | I |
| 0x70009a8d00 | deleting destructor: releases subobject via f_7001541118 | I |
| 0x70009a8f50 | copies record using memmove and basic_string, tail f_70009a922c | I |
| 0x70009a9240 | constructor zeroes +0x40/+0x50, sets vtable from +0x628 | I |
| 0x70009a9280 | constructor sets vtable from +0xd38 and reads +0x40 | I |
| 0x70009a9360 | tail-calls f_70014f13c0 over +0x40 range with vtable +0xd58 | I |
| 0x70009a9518 | allocates 0x20 bytes then calls f_70014dda10 | I |
| 0x70009a9544 | allocates 0x28 bytes then calls f_70014de028 | I |
| 0x70009a97b4 | reads +0x10 vtable and calls f_70014de360, f_70008f5de8 | I |
| 0x70009a9828 | builds request string: f_70014ddc70 then f_7001530fb0 with +0x20 | I |
| 0x70009a9920 | copies third-argument record via memmove and basic_string | I |
| 0x70009a9ca0 | zeroes +0x8/+0x20, stores pair +0x10, calls f_70009a9360 | I |
| 0x70009abd40 | telemetry survey: checks f_70009ac428 then calls f_70009ac46c | C |
| 0x70009abe7c | returns [+0x98] of the session object from f_70009b69f8 | I |
| 0x70009abef8 | recursive tree walk over +0x0/+0x8 writing double 32.0 | I |
| 0x70009ac0c0 | constructor sets vtable from +0x7a0, calls f_70008a8954, reads +0xa80 | I |
| 0x70009ac438 | reads bytes +0x5d8/+0x5d9 of object from f_70008dc780 | I |
| 0x70009ac46c | string helper: compares tagged length at +0x0/+0x8 with 0xb | I |
| 0x70009ac514 | allocates byte array via operator new[], memmove, calls f_70008a78ac | I |
| 0x70009aca00 | switches on x1 value and calls survey sender f_70009abb00 | I |
| 0x70009acadc | deleting destructor: calls f_7001541118 then free | I |
| 0x70009acb20 | sets vtable from +0x710 and writes 16-bit field +0x110 | I |
| 0x70009acbc0 | constructor sets vtable then walks +0x100 tree calling three helpers | I |
| 0x70009ace00 | checks container empty then tail-calls f_70009ae960 | I |
| 0x70009ad6f0 | processes season-abandon record: memset, calls f_70009aeac0 and f_70009b0470 | I |
| 0x70009addc0 | finds map entry keyed by +0xc and clears its +0x30 | I |
| 0x70009ade40 | finds map entry keyed by +0xc and clears its +0x60 | I |
| 0x70009adf00 | walks map at +0x70 matching key +0xc, updates entry | I |
| 0x70009ae000 | walks map keyed by +0xc and calls f_70008f6810 | I |
| 0x70009ae180 | walks map keyed by +0xc, updates entry fields | I |
| 0x70009ae280 | walks map keyed by +0xc, calls f_70008f6810 with entry | I |
| 0x70009ae400 | iterates vector +0x50 unless empty | I |
| 0x70009ae470 | walks tree at +0xf8 via f_70009b1504, calls f_70014fc88c | I |
| 0x70009ae540 | walks +0x100 tree calling f_70009b1570, f_70009b17b0, f_70009b0000 | I |
| 0x70009ae800 | iterates vector +0x50 when non-empty | I |
| 0x70009ae870 | finds entry by key +0x10, tail-calls f_70009aeac0 with +0x28 | I |
| 0x70009ae8d0 | finds map entry keyed by +0x8 and clears its +0x30 | I |
| 0x70009ae960 | finds entry keyed by +0x8, calls f_70009b1990 and f_70008f6810 | I |
| 0x70009aeac0 | copies fields +0x70/+0x74 into new record, calls f_70009aef90 | I |
| 0x70009aebe0 | compares pointer +0xa8 with +0xb0 and walks children | I |
| 0x70009aef90 | copies node fields then calls f_70009b0710, f_70009b0e10, f_70009b10b0 | I |
| 0x70009af0b4 | copies pointer to +0x80, calls f_70009b1d60 on +0x88 | I |
| 0x70009af8c0 | calls f_70009afa00, reads vtable +0x2a0, size 0x1b8 | I |
| 0x70009afa00 | copies vector of records with memmove and basic_string | I |
| 0x70009afe20 | walks and erases vector elements calling f_70009affb8, f_70009affa4 | I |
| 0x70009b0000 | inserts vector element via f_70009af5f0/f_70009af8a4 when x3 set | I |
| 0x70009b0150 | matches object +0x98 against +0xa0 and walks result | I |
| 0x70009b0470 | constructor: vtable from +0x2a8, copies +0xf8 and +0x280 | I |
| 0x70009b0710 | copies tree from +0x10 then calls f_70009b0b70 and vectors | I |
| 0x70009b0b70 | copies collection from +0x10 using f_70009affb8 | I |
| 0x70009b0e10 | copies collection from +0x10 calling f_70009affcc | I |
| 0x70009b140c | recursively walks +0x0/+0x8 children calling f_70009b0150 and f_70009b0470 | I |
| 0x70009b14ac | recursive tree walk over +0x0/+0x8 children, calls f_70015410b4 | I |
| 0x70009b1504 | recursive tree walk calling f_70009aebe0 at each node | I |
| 0x70009b1570 | compares key LD32[x1] with node pointer +0x8 | I |
| 0x70009b17b0 | copies container via f_70009b0000 then vector insert f_70009affe0 | I |
| 0x70009b1990 | copies collection from +0x8, calls f_70014fffc4 and vector helpers | I |
| 0x70009b1c90 | deleting destructor thunk calling f_7001541118 | I |
| 0x70009b1d60 | copies record from +0x10 with memmove and basic_string | I |
| 0x70009b2364 | constructor sets vtable from +0xcc8, calls f_70009b23ec | I |
| 0x70009b23ec | updates auth object: f_7001535b40 when +0x50/+0x30 set | I |
| 0x70009b2480 | calls f_70009b2364 then destructor f_7001541118 | I |
| 0x70009b24ac | calls f_70009b24d0 then tail-calls auth SetState f_70009b25b8 | C |
| 0x70009b27e8 | forwards +0x30 pointer to f_7001536304 when set | I |
| 0x70009b29b0 | reset: clears +0x48, calls f_70014bdbb8 and f_70008f99a0 | I |
| 0x70009b2a4c | forwards +0xf0 pointer to f_7001531280 | I |
| 0x70009b2a60 | checks pointer +0x50 then sets flag byte +0x58 | I |
| 0x70009b32fc | if +0x8 flag and +0x18 set, walks +0x958 table | I |
| 0x70009b3760 | reads user name at +0x228, calls RecoverMLBTSUsername f_70009b3814 | C |
| 0x70009b3c10 | parses server config strings, calls f_70009b3d20 and f_70009b3f50 | I |
| 0x70009b3d20 | allocates 0x20 bytes, builds vector f_70009b5194, tail f_70009b49d0 | I |
| 0x70009b3f50 | allocates 0x20 bytes, builds vector f_70009b526c, tail f_7001524700 | I |
| 0x70009b4160 | constructor: vtable from +0x2d0, memmoves array, calls f_70009b5078 | I |
| 0x70009b43ac | calls f_70009b4160 then destructor f_7001541118 | I |
| 0x70009b43e0 | if container non-empty, walks and calls f_70009a524c | I |
| 0x70009b4460 | if container non-empty, walks and calls f_70009a58fc | I |
| 0x70009b44e0 | finds map entry keyed by x1 and returns its +0x28 | I |
| 0x70009b4530 | resolves global session via f_70015246ac and returns its +0x28 | I |
| 0x70009b45d0 | walks container +0x68 to +0x70 and calls f_70009a5dc4 | I |
| 0x70009b465c | stores timestamp from +0x80 subobject into +0x90 | I |
| 0x70009b4684 | returns whether 30000 ms elapsed since +0x90 timestamp | I |
| 0x70009b46c0 | creates session object via f_70009a40c4 and registers f_70009b81f0 | I |
| 0x70009b49d0 | resolves session +0xee0 via f_70015246ac, calls f_70000571c0 | I |
| 0x70009b4b2c | if +0x30 and byte +0x98 set, virtual call +0x10 | I |
| 0x70009b4b58 | if +0x40 and +0x98 set, virtual call, else f_7001524700 | I |
| 0x70009b4ca0 | walks container and accumulates via f_7000a1be40 | I |
| 0x70009b4d40 | walks container +0x68 to +0x70 calling f_7000a1c4a8 | I |
| 0x70009b4f7c | calls f_70009b7c80, virtual +0x100, then msstore update f_700097c460 | C |
| 0x70009b5078 | recursive free of tree nodes then tail f_70009b51a8 | I |
| 0x70009b51a8 | deleting destructor thunk calling f_7001541118 | I |
| 0x70009b5280 | deleting destructor thunk clearing +0x30/+0x3d/+0x68 | I |
| 0x70009b55d0 | constructor: zeroes +0x18, vtable from +0x408, calls f_70009b6ad8 | I |
| 0x70009b567c | resets state +0x18 to 0, frees +0x20, returns state==2 | I |
| 0x70009b5774 | state machine on +0x18 comparing 2 and 3 | I |
| 0x70009b586c | handles state +0x18 == 3, stores +0x34, reports f_7001539c80 | I |
| 0x70009b5d1c | reads buffer +0x38 and length +0x40, tail f_70009b5dfc | I |
| 0x70009b6098 | constructor sets vtable from +0xac8 then destructor f_7001541118 | I |
| 0x70009b60f8 | initialises platform layer with nn::nifm handles, calls f_700151eb2c | C |
| 0x70009b6170 | forwards object at +0x148 to f_700055afd0 with arg 1 | I |
| 0x70009b6190 | forwards +0x148 to f_700055aff0 or f_700055afd0 by x1 | I |
| 0x70009b61c0 | tail-calls aligned allocator f_700055a820 (MemAlign) | C |
| 0x70009b61f0 | forwards +0x148 to f_700055b040 with flags 0 and 1 | I |
| 0x70009b620c | allocates 0x110-byte object, calls server.select parser f_70009b6520 | C |
| 0x70009b643c | constructor: vtable from +0x418, calls server.select parser f_70009b6520 | C |
| 0x70009b6920 | reads +0xa0 object then +0x70 field, returns 2 or 3 | I |
| 0x70009b69f8 | returns session object +0x70 via f_70009b4530, else null | I |
| 0x70009b6a1c | returns +0x68 field of session resolved by f_70009b4530 | I |
| 0x70009b6b00 | compares 128-bit value at [+0xd0]+0x88 with argument | I |
| 0x70009b6bb0 | returns [+0xa0]+0x58 pointer, null when absent | I |
| 0x70009b6bd0 | compares value at [+0xd0]+0x88 with argument, returns flag | I |
| 0x70009b6c80 | calls f_70009b6ce4 with +0x50 subobject args 2 and 3 | I |
| 0x70009b6cc4 | returns [+0xa0]+0x50 pointer, null when absent | I |
| 0x70009b6ce4 | copies name string under lock, calls f_70004b9784 | I |
| 0x70009b6ee8 | sets flag +0x10a, updates player +0x70 subobject +0x30 | I |
| 0x70009b70a0 | under lock +0xa0 calls f_70008dcdf0 and f_70009b4bc0 | I |
| 0x70009b71bc | locks +0xa0, resets player via f_70008dcdf0 and f_70009b4bc0 | I |
| 0x70009b7210 | locks +0xa0 and reads player object +0x70/+0x30 | I |
| 0x70009b7298 | locks +0xa0, updates +0x70 timestamp via f_70009b465c | I |
| 0x70009b73ac | checks timeout f_70009b4684 for session from f_70009b4530 | I |
| 0x70009b742c | returns +0xc of the session's +0xc0 subobject | I |
| 0x70009b7454 | returns whether session state +0x1c equals 6 | I |
| 0x70009b7480 | compares +0x70 field of two sessions, returns equality | I |
| 0x70009b74d4 | resolves session then calls CNetPlayer CreateAccount f_70009a7b60 | C |
| 0x70009b75e0 | returns flag byte +0x191 of the session object | I |
| 0x70009b760c | clears flag byte +0x191 of the session object | I |
| 0x70009b7a74 | one-time guarded comparison of value at +0xed0/+0x88 | C |
| 0x70009b7b50 | allocates 0x20 bytes, vector f_70009b526c, calls f_70009b7c80 | I |
| 0x70009b7cbc | returns +0x70 field of session, resolved via f_70009b4530 | I |
| 0x70009b7cf8 | under lock +0xa0 creates +0x28 via f_70009bab84 | I |
| 0x70009b7d70 | under lock +0xa0 releases +0x28 via f_70008f3b58 | I |
| 0x70009b7dec | returns pointer +0x28 of the +0xa0 object or null | I |
| 0x70009b7e0c | under lock +0xa0 creates +0x30 via f_70009bac20 | I |
| 0x70009b7e84 | under lock +0xa0 releases +0x30 via f_70008f3b58 | I |
| 0x70009b7f00 | returns pointer +0x30 of the +0xa0 object or null | I |
| 0x70009b7f20 | under lock +0xa0 creates +0x38 via f_70009bacbc | I |
| 0x70009b7f98 | under lock +0xa0 releases +0x38 via f_70008f3b58 | I |
| 0x70009b8014 | returns pointer +0x38 of the +0xa0 object or null | I |
| 0x70009b8034 | under lock +0xa0 resolves session and calls f_7000938ec8 | I |
| 0x70009b8158 | reads *(this+0xa0), calls f_7001537db0 on its +0xa0 member | I |
| 0x70009b81d0 | getter: returns LD64[*(this+0xa0)+0x40], else 0 | I |
| 0x70009b81f0 | getter: returns LD64[*(this+0xa0)+0x48], else 0 | I |
| 0x70009b8354 | getter returning LD64[*(this+0xa0)+0x80] with no null check | I |
| 0x70009b8370 | virtual method: reads +0x148 and +0xd08, then tails f_70009b8960 | I |
| 0x70009b8960 | checks the +0xed8 sub-object, returns f_70009a4698 result as bool | I |
| 0x70009b8a24 | locks the mutex at +0xb0, tests byte +0xd0, returns 1 | I |
| 0x70009b8cd8 | getter: returns LD64[*(this+0xa0)+0x88], else 0 | I |
| 0x70009b8cf8 | getter: returns LD64[*(this+0xa0)+0x78], else 0 | I |
| 0x70009b8d18 | getter: returns LD64[*(this+0xa0)+0x70], else 0 | I |
| 0x70009b8d38 | tails f_70009b44e0 with the +0x70 object and the argument | I |
| 0x70009b8d60 | calls f_70009b4530 on the +0x70 object, returns result | I |
| 0x70009b8d9c | calls f_70009b4530 on the +0x70 object, returns result | I |
| 0x70009b8dd8 | calls f_70009b4530 and f_70009a5aac on the +0x70 object | I |
| 0x70009b8e28 | tails f_70009a5c74 when f_70009b4530 returns non-null | I |
| 0x70009b8e5c | calls f_70009b4530 on the +0x70 object, returns its value | I |
| 0x70009b8e98 | calls f_70009b4530 on the +0x70 object, returns its value | I |
| 0x70009b8ed4 | getter: returns LD64[*(this+0xa0)+0x18], else 0 | I |
| 0x70009b8ef4 | calls f_70009b4530 then f_70009a5a2c/f_70009a5a50, returns 0 | I |
| 0x70009b8f4c | locks the +0xb0 mutex, reads LD32[+0xd4], points x1 at +0xd8 | I |
| 0x70009b8ffc | locks the +0xb0 mutex then reads the word at +0xd4 | I |
| 0x70009b90c8 | clears byte +0x10a, measures a string with strlen, returns bool | I |
| 0x70009b9128 | returns true when byte +0xd0 and word +0xd4 == 2 | I |
| 0x70009b9240 | resets state at +0xd0/+0xd4/+0xd8 then tails f_700055b040 | I |
| 0x70009b93c4 | calls f_70009b9364, then f_7001541118 on the saved pointer | I |
| 0x70009b93f0 | forwards LD64[this+0x10] with flag 1 to f_700055afd0 | I |
| 0x70009b9400 | forwards LD64[this+0x10] with args 0 and 1 to f_700055b040 | I |
| 0x70009b98f8 | large virtual method: TLS pool init then f_7000aa60e4 and f_7000b9c5ac | I |
| 0x70009b9db4 | initialises a small record: +0x8=1, +0xc=0, type 0x101 at +0x20 | I |
| 0x70009b9de8 | initialises record: +0x8=1, packed 0x25 at +0x10, 0x101 at +0x20 | I |
| 0x70009b9e20 | initialises record and stores the bytes x1 and x8 at +0x20/+0x21 | I |
| 0x70009b9e5c | initialises record with tag 8 at +0x10 and 0x101 at +0x20 | I |
| 0x70009b9e94 | initialises record with tag 0xa at +0x10 and 0x101 at +0x20 | I |
| 0x70009b9ed0 | initialises record with tag 1 at +0x10 and 0x101 at +0x20 | I |
| 0x70009b9f08 | initialises record with type offset 0xe38 and 0x101 at +0x20 | I |
| 0x70009b9f40 | initialises record with type offset 0xe68 and 0x101 at +0x20 | I |
| 0x70009b9f78 | initialises record with type offset 0xe98 and 0x101 at +0x20 | I |
| 0x70009b9fb0 | initialiser: stores 7 or 8 from x1 bit at +0x20/+0x21 | I |
| 0x70009b9ff4 | initialises a record then tail-calls f_7001c1fbe0 with size 0x4000 | I |
| 0x70009ba200 | copies the string at +0xcc into the caller buffer with strncpy | C |
| 0x70009ba2a0 | copies the string at +0xcc into the caller buffer with strncpy | C |
| 0x70009ba340 | decodes a buffer using key helper f_70009ba520 and alphabet f_7001539cf0 | C |
| 0x70009ba640 | decodes a buffer using key helper f_70009ba520 and alphabet f_7001539e10 | C |
| 0x70009ba820 | constructs a sub-object with f_70008f321c(0) and installs its vtable | I |
| 0x70009ba884 | virtual dispatch slot 1 on the object at +0xa78, returns 1 | I |
| 0x70009ba8e0 | builds a temporary string at sp and calls f_7001546244/f_7001541b9c | I |
| 0x70009ba964 | allocates 0x10 bytes, reads field +0x620, calls f_70008f40b0 | I |
| 0x70009bab84 | constructs sub-object type 2 via f_70008f321c then tails f_70008f3954 | I |
| 0x70009bac20 | constructs sub-object type 3 via f_70008f321c then tails f_70008f3954 | I |
| 0x70009bacbc | constructs sub-object type 4 via f_70008f321c then tails f_70009bd880 | I |
| 0x70009bb4cc | reads +0x348, builds NetDialogs, transitions state via f_70009bd880 | C |
| 0x70009be180 | reads +0xed0, calls f_70009c019c, tails state transition 0x15/0x1c | C |
| 0x70009be324 | clears byte +0x79 and transitions to state 0x20 | C |
| 0x70009be350 | sets byte +0x79 to 1 and transitions to state 0x20 | C |
| 0x70009bef90 | replaces the +0xd0 object, constructing it with f_70009bf92c | I |
| 0x70009befd8 | releases the +0xd0 object through its vtable slot 1 | I |
| 0x70009bf42c | sets the flag word at +0x140 to 1 | I |
| 0x70009bf92c | zeroes +0x98/+0x148, reads +0x500/+0x508, calls f_70014cbcc4 | I |
| 0x70009bf9a0 | virtual method: installs vtable from +0x500, calls f_7001535b40/f_7001535be0 | I |
| 0x70009bfb1c | virtual method: installs vtable from +0x518, tests flag byte +0x80 | I |
| 0x70009bfc8c | virtual method: installs vtable from +0x520, tails f_70014f13c0 | I |
| 0x70009bfdec | allocates 0x40 bytes then calls f_70014cc308 | I |
| 0x70009bfe18 | allocates 0x58 bytes then calls f_70014cc4dc | I |
| 0x70009bfe44 | allocates 0xf8 bytes then calls f_70014cc5f8 | I |

</details>
<details>
<summary>0x70009c0000 – 0x70009fffff · 414 functions</summary>

| Address | Role | Tag |
|---|---|---|
| 0x70009c019c | clears a variant tag at +0 then calls f_70000e3b50 and f_70009c0710 | I |
| 0x70009c0430 | destroys a std::string list: memmove plus f_70000e3894 basic_string | I |
| 0x70009c0730 | parses a string list calling f_70009c0430 and f_70009c0a50 per element | I |
| 0x70009c0a50 | computes the element count from +0x8 and calls f_70009c0430 | I |
| 0x70009c0b68 | replaces the +0xd8 object, constructing it with f_70009c0e4c | I |
| 0x70009c0bb0 | releases the +0xd8 object through its vtable slot 1 | I |
| 0x70009c0be8 | reads the count at +0x8 and sets a flag to 1 | I |
| 0x70009c0db0 | virtual call slot 0xb8 on the +0x10 object, then f_70009ba200/f_70009ba2a0 | I |
| 0x70009c0e4c | constructs a record: zeroes +0x8/+0x10/+0x20 and sets the +0 pointer | I |
| 0x70009c0e6c | destructor: installs vtable from +0x570 and frees the +0x18 pointer | I |
| 0x70009c0ee4 | calls f_70009c0e6c then f_7001541118 (destructor trampoline) | I |
| 0x70009c14e0 | deleting destructor: subtracts 8 from this and calls f_7001541118 | I |
| 0x70009c1508 | lazy singleton init guarded by __cxa_guard_acquire, reads +0xc80/+0xc88 | C |
| 0x70009c1630 | builds a returned string: memmove plus guard-protected singleton lookup | I |
| 0x70009c1850 | jump-table dispatch calling f_7000a3def4 and f_70005e6830 | I |
| 0x70009c19a0 | compares x0 with 0x13f/0x122 and dispatches through vtable+0x18 | I |
| 0x70009c1a00 | jump-table dispatch calling f_70005e6830 | I |
| 0x70009c1ad0 | destructor: installs vtable from +0x5a0 and frees the +0x10 pointer | C |
| 0x70009c1b30 | thunks to vtable slot 0x40 after calling f_70005e69d0 | I |
| 0x70009c1c5c | virtual slot 9: zeroes +0x18 and clears the object at +0x8 | I |
| 0x70009c1ca8 | NEON-zeroes a buffer then calls f_70002310a4 and f_70000b1350 | I |
| 0x70009c24e0 | constructs an object with f_70007e0f90 then tails f_70007e10f0 | I |
| 0x70009c2514 | deleting destructor: calls f_70009c2510 then frees | C |
| 0x70009c279c | parses key/value text with strcmp and atof into a container | C |
| 0x70009c2b80 | shared text helper: copies a key/value with memmove into a container | I |
| 0x70009c2c80 | compares two small-string objects with memcmp | C |
| 0x70009c396c | allocates a 0x1360-byte online pool view via f_70009d3c20 | C |
| 0x70009c4a9c | calls slot 0x10 on the +0x408 object, returns 0 | I |
| 0x70009c4e08 | returns whether f_70009b6920 of the +0xa0 object equals 3 | I |
| 0x70009c4e40 | checks the roster through f_70009a375c after f_70009d5390/f_70008dc780 | C |
| 0x70009c4ecc | sets byte +0xcf1 and dispatches event 0x23 on stats.bin read | C |
| 0x70009c4f98 | queries the +0xa0 object twice via f_70009b8e98, returns 0 | I |
| 0x70009c5034 | returns whether byte +0x190 of the f_70009b69f8 object is nonzero | I |
| 0x70009c5c44 | sets a float constant and zeroes the timer at +0xcdc | I |
| 0x70009c5c80 | sets a float constant and zeroes the timer at +0xce8 | I |
| 0x70009c5cbc | when flag +0xbe4 is set, calls f_7000aa62a0 and f_7000aa627c | I |
| 0x70009c5d18 | when flag +0xbe4 is set, calls f_7000aa62d4 and f_7000aa627c | I |
| 0x70009c5d74 | compares a name with two string tables via strcmp, returns 6 | C |
| 0x70009c5e9c | aggregates subsystem queries from f_700088e520/f_70009a7130 into +0x210 | I |
| 0x70009c600c | returns 0 after f_70007df6f8 fills a stack out-param | I |
| 0x70009c6070 | runs f_70009b7c80 then the redeem_all script command | C |
| 0x70009c6758 | returns 1 when any of four subsystem predicates holds | I |
| 0x70009c67bc | calls f_7001524860 on the +0x408 object, returns 0 | I |
| 0x70009c67e4 | returns whether f_70009b6920 of the +0xa0 object exceeds 1 | I |
| 0x70009c680c | returns whether f_70009b6920 of the +0xa0 object exceeds 3 | I |
| 0x70009c6834 | calls f_70008bb1a0 with NULL and returns 0 | I |
| 0x70009c6854 | converts the first argument with atoi and strlen into a saved value | C |
| 0x70009c6920 | parses a name/value pair with strcmp and atoi into the config object | C |
| 0x70009c6ae4 | calls LoadRosterFileFromDisk on the +0x290 object with NULL | C |
| 0x70009c6b08 | returns whether LD32[f_70008dc780()+0x2b8] plus 1 is nonzero | I |
| 0x70009c6b60 | reads the counter at *(this+0xd8)+8 after f_70009c0c10 | I |
| 0x70009c6bac | reads the +0x60 counter of the f_70009b8cf8 object and updates state | I |
| 0x70009c6c74 | compares the double at +0x1c8 when byte +0x1ec is set | I |
| 0x70009c6cd0 | stores atoi(argument) at +0xd50 and reads +0xd60 | C |
| 0x70009c6d84 | calls f_70008e4230 and f_70008f31a8, returns 0 | I |
| 0x70009c6da0 | calls f_700152485c on the +0x408 object, returns 0 | I |
| 0x70009c6dc8 | returns whether f_70008e0510() is nonzero | I |
| 0x70009c6de4 | returns 1 when byte +0x200 of the f_70008dc780 object is set | I |
| 0x70009c6e18 | parses an unsigned 64-bit value with strtoull into the config | C |
| 0x70009c6f74 | compares the +0x1348 and +0x1350 list pointers for equality | I |
| 0x70009c6f9c | returns bit 18 of LD32[f_70015246ac(+0x408)+0x258] | I |
| 0x70009c6fc4 | calls f_7000ab0188 for an out-param, inspects +0x328, then f_7000aaecb4 | I |
| 0x70009c7020 | parses a text field via f_70009c2b80 then applies f_70009de380 | I |
| 0x70009c7558 | handles a script argument set through f_70007df6f8 and f_70007dbe00 | I |
| 0x70009c93e0 | parses a value into a string entry, calls f_70008b84b0/f_70008c2470 | I |
| 0x70009c9744 | runs f_70007df6f8 with the script argument then f_70007dc2b8 | I |
| 0x70009c9a40 | script handler: strlen/memmove plus f_70007df6f8 and f_70007dbf20 | I |
| 0x70009c9e14 | forwards the first script argument to f_70007df44c | I |
| 0x70009c9e40 | converts a script argument with atoi then applies f_70007df6f8/f_70007dbe00 | C |
| 0x70009ca0e0 | builds a string with memmove then calls f_7000a638a0 | I |
| 0x70009ca3e0 | builds a string with memmove then calls f_7000a64520 | I |
| 0x70009ca610 | builds a string with memmove then calls f_7000a64520 | I |
| 0x70009ca840 | longer variant: memmove string build then f_7000a64520 | I |
| 0x70009cab80 | longer variant: memmove string build then f_7000a64520 | I |
| 0x70009caeb8 | script handler: memmove plus f_70007df6f8 and f_70007dbf20 | I |
| 0x70009cb1d0 | large script handler with memmove and f_70007df6f8/f_70007dbf20 | I |
| 0x70009cb5b4 | script handler: memmove then f_70007df6f8 and f_70007dbf20 | I |
| 0x70009cb84c | atoi plus basic_string handling: parses an integer string field | C |
| 0x70009cb9c0 | parses an integer and a basic_string into the config | C |
| 0x70009cbc58 | reads +0xf18 then forwards the script argument to f_70007df6f8 | I |
| 0x70009cbcc0 | allocates 0x18 bytes into the +0xd70/+0xd80 pair | I |
| 0x70009cbd28 | invokes a slot on the +0xd70 object and logs a focus failure | C |
| 0x70009cbd90 | dispatches on the +0xd70 object using the +0xd78 member | I |
| 0x70009cbe14 | calls f_7000889cf0 and returns 0 | I |
| 0x70009cbe2c | parses an integer argument and applies f_7000aa6248 and f_70004c79c0 | C |
| 0x70009cbf94 | converts an argument with atoi and passes it to f_7000a31784 | C |
| 0x70009cbff8 | atoi argument into f_7000a31798 and clears byte +0x69e | C |
| 0x70009cc120 | parses a string argument with atoi then calls f_70008e0510 | C |
| 0x70009ccb28 | passes the +0xf18 element and the script argument to f_70007df44c | I |
| 0x70009ccb64 | reads +0x160 then calls f_70007df6f8 and f_70007dbf20 | I |
| 0x70009ccc78 | large argument parser: atoi and basic_string into a container | C |
| 0x70009cea14 | validates a string entry via f_700088fec0/f_700089067c and changes focus | C |
| 0x70009ceaa4 | with two arguments, calls f_7000a8d274 on both of them | I |
| 0x70009ceae0 | validates an option index (out-of-range message) then sets the option | C |
| 0x70009ceba8 | calls f_700153865c on the object at +0xe38, returns 0 | I |
| 0x70009cebc8 | converts one argument with atoi then calls f_70008bbd80 | C |
| 0x70009cec7c | converts one argument with atoi then calls f_70008bbd80 (second variant) | C |
| 0x70009cefe8 | optional argument through atoi into f_70005e6b40 | C |
| 0x70009cf030 | calls f_70005e6b40 with code 0x36 and returns 0 | I |
| 0x70009cf060 | reads the singleton via f_70008dc780 and stores atoi(argument) | C |
| 0x70009cf0b8 | parses an argument string into the f_70008dc780 object via atoi | C |
| 0x70009cf1d4 | parses an argument string into the f_70008dc780 object via atoi | C |
| 0x70009cf2f0 | large argument handler: memmove strings applied to the f_70008dc780 object | I |
| 0x70009cf8bc | clears +0xe64 and compares strings of the f_70008dc780 object | I |
| 0x70009cfcac | stores atoi(argument) at +0xe60 | C |
| 0x70009d035c | tests the +0xe64 counter and returns whether it is nonzero | I |
| 0x70009d0654 | returns byte +0x570 of the f_70008dc780 singleton | I |
| 0x70009d0a20 | reads the +0xed8 sub-object and processes it | I |
| 0x70009d0c18 | passes the +0xebc field to slot 0x1b0 of the f_70009b6a1c object | I |
| 0x70009d0e40 | returns 100 or queries f_70009b7454 and f_7000929604 | I |
| 0x70009d0eb4 | returns NOT of f_70009a70f0 when f_70009b69f8 is valid | I |
| 0x70009d0ed8 | returns byte +0x418 of the f_70008dc780 singleton | I |
| 0x70009d0f8c | sets parameter 9 to the byte from f_7001824b74(1) and calls f_700074c10c | I |
| 0x70009d0fb8 | calls f_700074c10c and returns 0 | I |
| 0x70009d0fd0 | stores the f_700076c6b0() result at +0xeec | I |
| 0x70009d0ff8 | when +0xeec plus 1 is nonzero, sets parameter 9 via f_7001824c18 | I |
| 0x70009d1024 | returns the low bit of f_70008e1cd4 on the singleton | I |
| 0x70009d1048 | sets byte +0x30c of the f_70008dc780 object to 1 | I |
| 0x70009d1070 | queries f_7000aa60e4 into a stack out-param then checks the singleton | I |
| 0x70009d1164 | case-insensitive compare with a literal table, result stored at +0xee8 | C |
| 0x70009d11c8 | adds 0x7e90 to the f_70008898c4 pointer | I |
| 0x70009d1228 | when the co-op lobby is in state 4, calls the CoOpLobby methods | C |
| 0x70009d12b8 | CoOpLobby state-4 check then f_7000b72594 and f_7000b7302c | C |
| 0x70009d1318 | atoi argument into the CoOpLobby via f_7000b70a20 | C |
| 0x70009d13e4 | CoOpLobby state-4 check then f_7000b70e5c | C |
| 0x70009d1440 | CoOpLobby state-4 check then f_7000b70e54 and f_7000b74020 | C |
| 0x70009d14ac | returns whether the CoOpLobby field +0x104 equals 5.0 | C |
| 0x70009d14fc | returns 1 when the singleton state at +0xc0 equals 4 | I |
| 0x70009d1534 | reads the CoOpLobby state and returns it rotated, bit 0 cleared | I |
| 0x70009d15c0 | CoOpLobby helper passing two arguments to f_7000b6e1f4 | C |
| 0x70009d163c | CoOpLobby state-4 gate then reads one of its fields | C |
| 0x70009d1694 | on CoOpLobby state 4, exits the screen via f_7000b7302c/f_70009d9234 | C |
| 0x70009d1714 | returns byte +0x224 of the object at singleton+0x318 | I |
| 0x70009d1748 | starts the Co-Op find-opponents flow when the lobby is state 4 | C |
| 0x70009d180c | virtual call slot 4 on the singleton and returns 6 | I |
| 0x70009d18c8 | returns whether byte +0x418 of the singleton is at most 1 | I |
| 0x70009d1910 | calls f_70009b81f0 then returns f_7000950890 result masked to bit 0 | I |
| 0x70009d1930 | calls f_7000b70928 and returns 0 | I |
| 0x70009d1948 | clears byte at global+0xef8, returning whether it was set | I |
| 0x70009d196c | guards on x2 and the x3 pointer then tail-calls f_70009d1f28 | I |
| 0x70009d1f28 | returns 0 unless x2 and the x3 pointer are non-null | I |
| 0x70009d1f78 | tests byte +0x40 of the f_70009b8ed4 object before a 595-op body | I |
| 0x70009d2b54 | returns 0 early when x2 is null, else calls f_70008dc780 | I |
| 0x70009d3414 | returns 0 (empty stub) | I |
| 0x70009d341c | saves callee-saved registers and runs a 594-op body | I |
| 0x70009d3fb0 | queries the member at +0x350 via f_7000929604 then walks the result | I |
| 0x70009d4560 | iterates pool entries, testing the +0x28 pointer after f_70009ddfe0 | I |
| 0x70009d5330 | compares the +0x128 bitfield and +0x130 value of f_70008dc780 result | I |
| 0x70009d5390 | passes 0x13 to f_7001824b74 then range-tests its byte result | I |
| 0x70009d54b0 | allocates 0x28 bytes when f_70009e3144 succeeds | I |
| 0x70009d5604 | walks a list of x2 nodes at x3 calling f_70009db2d0 | I |
| 0x70009d5654 | walks x2 list nodes, calling f_70009a8e694 then f_70009db2d0 | I |
| 0x70009d56f8 | clears byte +0xcf0 then rebuilds state using a 0x40-byte buffer | I |
| 0x70009d7768 | copies the 32-bit field through a stack temp to f_70007dbea0 | I |
| 0x70009d77ac | tests bit 0 at +0x1e8 then memmoves and continues in f_70009d7858 | I |
| 0x70009d7858 | reads the string header at +0x0/+0x8, copies buffers, calls f_7001539c80 | I |
| 0x70009d91e4 | unlinks a node from the doubly linked list at +0x8 then frees | I |
| 0x70009d9234 | builds a string with strlen and memmove, then calls f_70009d8224 | I |
| 0x70009d93e0 | vtable slot 15 handler gated on f_7000aa60e4 then 245-op update | I |
| 0x70009d986c | checks flag +0xcf0 then builds the dd_NavDimaondDynasty_BETA path | C |
| 0x70009da250 | sets the vtable at +0x0 from +0x840 and copies the +0x200 record | I |
| 0x70009da608 | clears a stack temp at sp+0x18 then calls f_7000ab0188 | I |
| 0x70009da654 | loads vtable slot +0x30 of the f_70008dc780 object, then 692 ops | I |
| 0x70009db2d0 | early-returns on null pointers, else builds a string copy | I |
| 0x70009db518 | sets vtable from +0x7e0, tests bit 0 at +0xa0, frees | I |
| 0x70009db65c | if byte global+0xbe4 set, clears vector 0 and tail-calls f_7000aa62a0 | I |
| 0x70009db6a4 | if byte global+0xbe4 is set, tail-calls f_7000aa62d4 | I |
| 0x70009db6ec | reads +0xc98 and +0x958 then calls the bail_screen helper f_70009db7f8 | I |
| 0x70009dc18c | bounds-checks x1-1 against 5 then dispatches to f_7000a8d184 handlers | I |
| 0x70009dc4d0 | compares the +0x10 pointers then calls f_7000a497a4 and returns 2 | I |
| 0x70009dc8c4 | calls f_70009b5774 and compares its result with 2 | I |
| 0x70009dc9b0 | copies the value string at +0x8 with memmove into f_70009dcad0 | I |
| 0x70009dd4d0 | reads the count at +0x60, converts int to float, fills a record | I |
| 0x70009dd614 | recursively frees both children of a tree node (+0x0, +0x8) | I |
| 0x70009dd66c | copies the 16-byte fields at x1+0x8 and x1+0x18 to x0 | I |
| 0x70009dd7f4 | calls f_70009da250 then f_7001541118 with a stack cleanup slot | I |
| 0x70009dd820 | calls f_70009db518 then frees the temporary via f_70005b19d0 | I |
| 0x70009dd8d8 | size-guards on the +0x18 field then allocates with operator new | I |
| 0x70009ddf80 | recursively destroys the tree from its +0x0 and +0x8 children | I |
| 0x70009ddfe0 | walks the +0x28 list matching the +0x20 and +0x8 keys | I |
| 0x70009de380 | compares an 8-byte key at +0x8 with memcmp and returns match | I |
| 0x70009de510 | recursively frees a binary tree node's two children | I |
| 0x70009de584 | recursive tree destructor over the +0x0 and +0x8 children | I |
| 0x70009de600 | searches a container via f_70009de730 using a stack-held key | I |
| 0x70009de730 | orders nodes by comparing the +0x20 keys and returns the slot | I |
| 0x70009de900 | compares a length-prefixed key at +0x8 with memcmp | I |
| 0x70009dea10 | calls f_70009de900, frees the found node, returns 1 | I |
| 0x70009deb00 | compares the key at +0x8 with memcmp and returns the flag | I |
| 0x70009defd0 | clears +0x48 then destroys the container elements via f_7000011b50 | I |
| 0x70009df244 | sets the vtable and tail-calls f_70009e06c4 with the +0x40 field | I |
| 0x70009df290 | wrapper calling f_70009df244 then f_7001541118 | I |
| 0x70009df2c0 | iterates from index 0 destroying elements via f_7000011b50 | I |
| 0x70009df520 | bails unless x1 <= 2, then builds a 0x18-byte record | I |
| 0x70009dfdb8 | returns 6, or reads the 32-bit field +0xcc when the lookup succeeds | I |
| 0x70009dfe00 | long body gated on f_70008dc780, allocating via f_700154104c | I |
| 0x70009e0110 | builds a CoOpLobby request once f_70008dc780 returns an object | C |
| 0x70009e05d0 | saves x1 and x2, calls f_70008dc780, then runs 47 ops | I |
| 0x70009e06c4 | recursive tree walk over +0x0/+0x8 children with an 807-op body | I |
| 0x70009e1588 | constructor sets the vtable then tail-calls f_70009e2b94 with +0x10 | I |
| 0x70009e15d4 | checks +0x70 on the lookup result, then dispatches by id +0x20 | I |
| 0x70009e1638 | looks up by the id at +0x20 then tests the +0x70 handle | I |
| 0x70009e2b94 | recursively frees a two-child tree using f_70005b19d0 | I |
| 0x70009e2c10 | memcmp key compare, operator new, then calls f_70009e2f10 | I |
| 0x70009e2f30 | compares a key blob at +0x8 with memcmp | I |
| 0x70009e3040 | recursively frees a tree, one node at a time with free | I |
| 0x70009e3080 | sets vtable from +0xf20 and stores 16-bit 1 at +0x8 | I |
| 0x70009e30a0 | destroys via f_70009e309c then frees the object | I |
| 0x70009e30c4 | operator new child stored in the +0x20 slot, built by f_70009e3080 | I |
| 0x70009e310c | forwards the +0x20 slot object to its vtable slot +0x8 | I |
| 0x70009e3288 | zeroes +0x98 and +0xa0 then sets vtable from +0xf40 | I |
| 0x70009e32c4 | destructor wrapper: f_70009e32c0 then free | I |
| 0x70009e32e8 | operator new into the +0x30 slot, constructed by f_70009e3288 | I |
| 0x70009e3330 | forwards the +0x30 slot object to vtable slot +0x8 | I |
| 0x70009e3378 | allocates 8 bytes and registers two child helper objects | I |
| 0x70009e3614 | destructor: calls f_70009e3610 then frees | I |
| 0x70009e36a0 | destructor then zeroes and reads the dword at +0x8 | I |
| 0x70009e36d4 | stores three 32-bit arguments at +0x10/+0x14/+0x18 and sets vtable | I |
| 0x70009e390c | vtable slot 3: checks +0x24 mode 4 and runs the service | C |
| 0x70009e3f18 | sets two vtables from +0x8c0/+0x8c8 and zeroes +0x10, +0x48 | I |
| 0x70009e3f84 | sets the vtable then dispatches the +0x18 object via slot +0x8 | I |
| 0x70009e405c | wrapper: f_70009e3f84 then f_7001541118 cleanup | I |
| 0x70009e4088 | builds a 64-bit constant with float bits and stores it at +0x60 | I |
| 0x70009e40ec | calls vtable slot +0x10 on the +0x10 object and clears byte +0x20 | I |
| 0x70009e4164 | guards on the +0x20 flag then parses the CNETDOWNLOAD buffer | C |
| 0x70009e4570 | stores the new object in slot +0x38 and builds it via f_70009e4ffc | I |
| 0x70009e45b8 | forwards the +0x38 slot object to vtable slot +0x8 | I |
| 0x70009e45f0 | returns whether the +0x8 vector is non-empty by divide-by-constant count | I |
| 0x70009e4650 | hex-encodes and sends the mobile auto-login request via f_70009e47c4 | C |
| 0x70009e47c4 | once-guarded init running string escaping and reading +0xc80/+0xc88 | C |
| 0x70009e4920 | iterates the +0x8 vector reading each element's dword +0x0 | I |
| 0x70009e4a30 | hex-encodes the request built from the +0x8 vector | C |
| 0x70009e4c70 | searches the +0x8 vector and returns a boolean | I |
| 0x70009e4d20 | hex-encodes the +0x8 vector and appends it into a blob | I |
| 0x70009e4f30 | returns early when the +0x8 vector is empty, else hex-encodes | I |
| 0x70009e4ffc | sets the vtable, zeroes +0x10, calls f_700053a690 then f_70009e504c | I |
| 0x70009e504c | parses a device-info JSON document with atomic refcounts at +0xc80/+0xc88 | C |
| 0x70009e5364 | sets the vtable and calls f_70009e6000 on the +0x8 list | I |
| 0x70009e53c0 | wrapper for f_70009e5364 with an unwind slot and 394-op tail | I |
| 0x70009e5af0 | resizes a vector with a divide-by-constant count via f_70009e5e00 | I |
| 0x70009e5c60 | grows the vector at +0x0 of 20-byte elements via f_70009e5fe8 | I |
| 0x70009e5e00 | copies a vector from x1 with memmove and grows its storage | I |
| 0x70009e6000 | iterates from +0x0 applying the handler table at +0x4f0 | I |
| 0x70009e60b4 | stores 0 at +0x280 and calls four state helper functions | I |
| 0x70009e61a4 | sets vtable from +0x8e8 and drives the +0xee0 object | I |
| 0x70009e6c54 | returns whether the 32-bit field at +0x5c is non-zero | I |
| 0x70009e6ca0 | tests the +0x5c field then dispatches through vtable slot +0x10 | I |
| 0x70009e7a40 | resolves the +0xee0 object and queries f_70015246ac for validity | I |
| 0x70009e7b20 | copies the two string fields at +0x160 and +0x1f0 | I |
| 0x70009e7ee0 | assigns the +0x8 sub-object then frees the destination container | I |
| 0x70009e7f40 | copies the 16-byte field at x1+0x8 then assigns the +0x18 sub-object | I |
| 0x70009e9184 | sets vtable from +0x9a0 and tests bit 0 of byte +0x90 | I |
| 0x70009e928c | reads the flags at +0x25b and +0x25a of the f_70009b6a1c object | I |
| 0x70009e96e4 | sets two vtables from +0x9a8/+0x8f0 then dispatches via slot +0x8 | I |
| 0x70009e9fd8 | selects the com.playstation.pc_as_mobile plugin using the id at +0x58 | C |
| 0x70009ea0a0 | resolves the +0xee0 object then copies strings with strlen and f_70000e3b50 | I |
| 0x70009eabfc | sets vtable from +0x9e8, tests bit 0 at +0x50, frees | I |
| 0x70009ead50 | sets vtable from +0x9f0 and tests bit 0 of byte +0x80 | I |
| 0x70009eae6c | sets vtable, tests bit 0 at +0x168, then zeroes +0x8 through +0x28 | I |
| 0x70009eb1a0 | zeroes a 0x1c-byte header then clears the +0x1b0 field | I |
| 0x70009eb2b0 | initialises with f_7001530e78 and builds records via f_70009eb6d0 | I |
| 0x70009eb6d0 | copies the 24-byte header from x1 then inserts via f_70009ef2a0 | I |
| 0x70009eb9b0 | compares a length-prefixed key from x1 using memcmp | I |
| 0x70009ebe30 | sets vtable from +0xa00 and releases the +0x248 object | I |
| 0x70009ec138 | returns the first element of the +0x2a0 vector or null | I |
| 0x70009ec158 | returns +0x450 when the vector is empty, else element +0x10 | I |
| 0x70009ec174 | returns the dword +0x8 of the first +0x2a0 element | I |
| 0x70009ec194 | returns the dword +0xc of the first +0x2a0 element | I |
| 0x70009ec1b4 | returns +0x468 when empty, else the element field at +0x28 | I |
| 0x70009ec1d0 | when dword +0x240 equals 1, tail-dispatches to a computed pointer | I |
| 0x70009ec218 | returns false unless mode +0x240 is 2, then checks +0xa10 | I |
| 0x70009ec2a4 | mode-2 gate at +0x240 then a 162-op body using +0xa10 | I |
| 0x70009ec5d0 | hex-encodes the challenge message from +0xa38 and sends it | C |
| 0x70009ec7c0 | builds a request from the +0xa38 array and sends it via f_70009eeab0 | I |
| 0x70009ec908 | sets flag bit 0x2 on the request and gates on bit 11 | I |
| 0x70009eca90 | request variant reusing the +0xa38 table with the bit-11 gate | I |
| 0x70009ecbf4 | request variant that ORs 2 into the flags and tests bit 11 | I |
| 0x70009ecd58 | formats the challenge request text with snprintf before sending | C |
| 0x70009ecfd4 | formats a request with snprintf and appends it via f_70009ef660 | C |
| 0x70009ed1d4 | builds a large request from the +0xa38 table, tail-calls f_7001539c80 | I |
| 0x70009ede38 | on state change copies the +0x20 message into the +0x30 slot | I |
| 0x70009ee0a0 | scans the +0x8d8 vector comparing entries with memcmp | I |
| 0x70009ee6f0 | copies the request from x1 and dispatches to the challenge handlers | I |
| 0x70009ee920 | switches on subtype byte +0x8 (4 or 0x62) to pick a handler | I |
| 0x70009eeab0 | sends the request: flag word to +0xd0 then f_700153b120 | I |
| 0x70009eeec0 | sets vtable from +0xa70 and releases the +0x118 object | I |
| 0x70009eef9c | forwards to vtable slot +0x60 of the object at +0x0 | I |
| 0x70009eefd8 | sets vtable from +0xaf0 and forwards x1 to f_7001538750 | I |
| 0x70009ef050 | computes the element count of the +0x8d8 to +0x8e0 vector | I |
| 0x70009ef070 | bounds-checks index x1 against the +0x8d8 vector and returns the element | I |
| 0x70009ef0b8 | counts how many of the flags at +0x528/+0x5a0/+0x870 are set | I |
| 0x70009ef11c | indexes a 0x78-byte record into the table at +0x518 | I |
| 0x70009ef138 | matches the +0x520 pointer against the +0x1a0 field from f_70008dc780 | I |
| 0x70009ef230 | sets vtable from +0xa80 then calls vtable slot +0x60 | I |
| 0x70009ef268 | same forwarder: vtable from +0xa80 then slot +0x60 | I |
| 0x70009ef2a0 | inserts the x1 to x2 range into a container via f_70009ef3d0 | I |
| 0x70009ef3d0 | searches the tree comparing the +0x20 key at x1 | I |
| 0x70009ef660 | copies the vector from +0x0 to +0x10 with memmove | I |
| 0x70009ef7f0 | large container body ending in f_70009efda4 and a +0x4c0 call | I |
| 0x70009efdc0 | 350-op container body copying elements with memmove via f_70009f00c4 | I |
| 0x70009f03c8 | zeroes +0x48 and +0x60 and sets vtable from +0xb00 | I |
| 0x70009f0420 | destroy path walking the +0x40 list and freeing both trees | I |
| 0x70009f0560 | dispatches the virtual call at x1 vtable+0x10 then 85 ops | I |
| 0x70009f0720 | virtual dispatch on x1 plus vtable from +0xb10, then frees | I |
| 0x70009f08f0 | checks the +0x60 handle then returns 1 | I |
| 0x70009f09c0 | walks the +0x60 list via +0x20 links and frees each node | I |
| 0x70009f0a98 | builds a message from the +0xb18 template and tail-dispatches slot +0x18 | I |
| 0x70009f0d78 | recursively frees both children of a list node | I |
| 0x70009f0dd0 | recursively frees the tree children then the node | I |
| 0x70009f14ec | gates on f_700092ce50 and a +0x8 range check, tail-calls f_70015351a4 | I |
| 0x70009f15cc | gates on f_700092ae20 then sends via f_700153520c | I |
| 0x70009f19e0 | sets vtable from +0xb78 then dispatches on the type at +0x238 | I |
| 0x70009f1e90 | handles a message with payload at x1+0x38 and notifies f_70009f21c0 | I |
| 0x70009f2198 | compares the two dwords at +0x30 and returns -1, 0 or 1 | I |
| 0x70009f21c0 | checks the +0x200 handle then walks the list via f_70009f3720 | I |
| 0x70009f2410 | collects entries and sorts them with qsort | C |
| 0x70009f2ea0 | 313-op handler walking and freeing a list then sending via f_70008e4170 | I |
| 0x70009f33c8 | sends a chat message: stores the type at +0x68 then transmits | C |
| 0x70009f3498 | builds the 8-byte chat header from +0x68 and logs it | C |
| 0x70009f3500 | compares the byte from f_70008e8f3c with x1 and returns an offset | I |
| 0x70009f3550 | parses the string with strlen and atoi, returning the buffer | C |
| 0x70009f3680 | recursively destroys the list from the +0x0/+0x8 links | I |
| 0x70009f3720 | walks the +0x8 linked list freeing each node | I |
| 0x70009f3800 | clears +0x18 and builds a multi-part message over 311 ops | I |
| 0x70009f3d80 | requires the f_70009b7f00 and f_70009b69f8 results, then f_70009f7680 | I |
| 0x70009f3fe8 | wrapper: f_70009f3eec then unwind via f_7001541118 | I |
| 0x70009f4290 | builds one message section (365 ops) via f_70009f7594 | I |
| 0x70009f48e0 | builds another message section, comparing the +0x5c counter | I |
| 0x70009f4f60 | compares the counter +0x694 with x19+0x10 and forwards | I |
| 0x70009f5080 | copies a message payload with memcpy into f_70009f6e30 | I |
| 0x70009f5540 | builds a message with the constant 0x34db magic via f_70009f7594 | I |
| 0x70009f5710 | builds another message section (174 ops) via f_70009f7594 | I |
| 0x70009f5a34 | copies the +0x8 sub-object via f_70009f7a50 and checks +0x18 | I |
| 0x70009f5a90 | loads the vector at x21+0x14 and builds the message via f_70009f7594 | I |
| 0x70009f5dc0 | checks whether the +0x8 string uses the inline buffer at +0x10 | I |
| 0x70009f5ea0 | compares string storage: inline buffer at +0x10 versus heap pointer | I |
| 0x70009f5efc | logs the %s Disconnected. message and tears down the connection | C |
| 0x70009f60a0 | builds XBLWEB auth string via strlen and memmove | C |
| 0x70009f62f8 | tests flag +0x62 then calls f_70016703f0 and f_7001667b2c | I |
| 0x70009f65b0 | builds XBLWEB string using flags +0x62 and +0x63 | C |
| 0x70009f6774 | tests flags +0x62/+0x63 then calls f_70009b7f00 and f_70008f5360 | I |
| 0x70009f67f8 | stores byte at +0x60, tail-calls f_70009f65b0 when bit set | I |
| 0x70009f6808 | stores flag +0x61, checks +0x62/+0x63, calls f_70008f5360 | I |
| 0x70009f6870 | checks pointer +0x18 and flag +0x61, compares floats | I |
| 0x70009f6910 | walks list +0x8..+0x10 then clears +0x58 and +0x61 | I |
| 0x70009f6990 | walks vector +0x8..+0x10 and returns element | I |
| 0x70009f6a00 | checks +0x18 and +0x60, clears +0x60, returns 1 | I |
| 0x70009f6b10 | tests f_7001323614 result then calls f_7001323654 | I |
| 0x70009f6d90 | walks container +0x8..+0x10 comparing entries | I |
| 0x70009f6e00 | indexes 32-bit table at +0x38 by x1, returns 5 or 7 | I |
| 0x70009f6e30 | loads pointer +0x10 then tail-calls f_7001668ba0 | I |
| 0x70009f7198 | forwards constants 0x61 then 0x213 to f_70005e6830 | I |
| 0x70009f7208 | reads flag +0x62 then calls f_700166f15c with +0x4a0 | I |
| 0x70009f72c4 | dispatches on x0 values 0x47/0x61/0x1a9 to f_70009f7208 | I |
| 0x70009f7430 | returns 0 when x1<7, else calls f_70009f7594 | I |
| 0x70009f7594 | zero-fills 0x28-byte record from data at +0x760 | I |
| 0x70009f7680 | recursively frees tree nodes at +0x0 and +0x8 | I |
| 0x70009f7944 | compares fields +0x8 of two objects, returns bool | I |
| 0x70009f7a50 | walks nodes via +0x20 links, calls f_70000571c0 | I |
| 0x70009f7b58 | installs vtable from +0x630, zeroes +0x40 and +0x50 | I |
| 0x70009f7b90 | installs vtable +0xc70 then tail-calls f_70014f13c0 | I |
| 0x70009f7e80 | allocates 0x20 bytes, calls f_70014f47d8, tail f_70009f81a0 | I |
| 0x70009f8128 | auth event handler reading object +0x10 via f_70014f4a70 | C |
| 0x70009f8490 | allocates 0x10 bytes, zeroes +0x48/+0x60, stores at +0x40 | I |
| 0x70009f85a0 | increments 32-bit counter at +0x68, saturating | I |
| 0x70009f8a70 | reads pair at +0xca0, calls f_70014bdbb8 | I |
| 0x70009f8af0 | allocates string from +0xf08 data using strlen | I |
| 0x70009f8ba0 | reads tagged pointer +0x10 and calls f_70009f9d30 | I |
| 0x70009f95d0 | traverses list at +0x10 calling f_70008e4f68 | I |
| 0x70009f9968 | recursively frees tree nodes via +0x0 and +0x8 | I |
| 0x70009f9a04 | recursively destroys nodes at +0x0 and +0x8 | I |
| 0x70009f9a80 | builds service-request error record from buffer +0x8 | I |
| 0x70009f9be0 | same error-record copy path using LD64[x23+0x8] | I |
| 0x70009f9d30 | walks node list +0x8, calls f_70000571c0, frees nodes | I |
| 0x70009f9e10 | installs vtable from +0xce8, stores +0x10 and +0x18 | I |
| 0x70009fa010 | CRaidManager teardown walking +0x8..+0x10 list | C |
| 0x70009fa2b0 | calls CRaidManager destructor then operator delete f_7001541118 | C |
| 0x70009fa2dc | replaces pointer at +0x70 with new CRaidManager | C |
| 0x70009fa32c | loads pointer at +0x70 and dispatches vtable slot 1 | I |
| 0x70009fa7d0 | calls f_7001538750 then checks count +0x38, stores pair | I |
| 0x70009fa8f0 | iterates vector +0x8/+0x10 when count +0x38 >= 1 | I |
| 0x70009fa9d0 | returns element or 0 from vector at +0x8/+0x10 | I |
| 0x70009faa50 | scans vector +0x8/+0x10, returns match or 0 | I |
| 0x70009faac0 | checks count +0x38 then calls f_7000a7bb80 on +0x698 | I |
| 0x70009fcf58 | calls f_70009b69f8/f_70009a6de4 then f_70009fff00 | I |
| 0x70009fd390 | clears byte +0x58 and returns whether it was set | I |
| 0x70009fdd60 | destructor: vtable from +0x7a0, frees pointer +0x10 | I |
| 0x70009fddac | RemovePlayer: finds player via f_70009b69f8, then f_7000a000b0 | C |
| 0x70009fe258 | OnDisconnect: clears state, tail-calls f_7000944024 | C |
| 0x70009fe5d8 | zero-initialises 0x28-byte subobject with vtable from +0x760 | I |
| 0x70009fe600 | destructor: sets vtable +0x760, frees member +0x8 | I |
| 0x70009fe6d4 | destructor wrapper then operator delete via f_7001541118 | I |
| 0x70009fe700 | destructor clearing +0x118 member via f_70009fee08 | I |
| 0x70009fe898 | destructor f_70009fe700 plus operator delete | I |
| 0x70009fe8c4 | installs vtable +0xcf0, loops over +0x20 member | I |
| 0x70009fe938 | destructor: vtable +0xcf0, frees +0x20 list | I |
| 0x70009fe9b8 | destructor: vtable +0xd08, frees +0x10 member | I |
| 0x70009fea14 | recursive tree free handling, then calls f_70009fedf4 | I |
| 0x70009fed44 | vtable +0x7c0, frees +0x38 when flag +0x28 set | I |
| 0x70009fed94 | destructor: vtable +0xd00, frees +0x28-guarded member | I |
| 0x70009fee08 | recursively frees list nodes then calls f_7000a5e75c | I |
| 0x70009ff190 | AddPlayer: copies player record with memmove, grows vector | C |
| 0x70009ff448 | initialises 0x48-byte object with vtable from +0xd28 | I |
| 0x70009ff484 | destructor: vtable +0xd28, frees +0x38 and +0x20 trees | I |
| 0x70009ff4c0 | destructor f_70009ff484 then operator delete | I |
| 0x70009ff540 | finds session via f_70009b69f8 then reads field +0x20 | I |
| 0x70009ff5d0 | adds byte x1 into counter at +0x8 | I |
| 0x70009ff5e8 | adds byte x1 into counter at +0x9 | I |
| 0x70009ff600 | compares counters +0x8/+0x9 against limits at +0xc | I |
| 0x70009ff630 | large vector rebuild using memmove and f_7000a00308 | I |
| 0x70009ffc70 | checks size +0x40 equals 2 and folds list +0x30/+0x38 | I |
| 0x70009ffcf0 | looks up session then builds response with f_7000011b50 | I |
| 0x70009ffdf0 | when x2 equals 4 stores it at entry +0x28 | I |
| 0x70009ffea0 | finds node by key, writes bytes +0x29 and +0x2a | I |
| 0x70009fff00 | appends record to +0x38 list, stores byte +0x2f | I |

</details>
<details>
<summary>0x7000a00000 – 0x7000a3ffff · 342 functions</summary>

| Address | Role | Tag |
|---|---|---|
| 0x7000a000b0 | frees list at +0x38 walking +0x20 links | I |
| 0x7000a00258 | recursively frees two-child tree nodes | I |
| 0x7000a002b0 | recursive two-child tree free then f_7000a0031c path | I |
| 0x7000a0031c | zero-fills +0x30..+0x50 and initialises subobject +0x78 | I |
| 0x7000a003a4 | tests f_700092ce50 twice then parses via f_7000a00750/f_7000a00880 | I |
| 0x7000a006f0 | bounds-checks reader, advances offset +0xc, returns 1 | I |
| 0x7000a00750 | reads length-prefixed field from reader, advances offset +0xc | I |
| 0x7000a00880 | reads length-prefixed field, advances reader offset +0xc | I |
| 0x7000a009ac | large parser: two f_700092ae20 checks then f_7000a00f30 | I |
| 0x7000a00ea8 | returns remaining byte count and advances offset +0xc | I |
| 0x7000a00f30 | parses field from reader, advances offset +0xc | I |
| 0x7000a01080 | parses field then clears target +0x0/+0x10/+0x20 | I |
| 0x7000a011a4 | checks f_700092ce50 then advances reader offset +0xc | I |
| 0x7000a01298 | bounds-checks reader, advances offset +0xc, returns 1 | I |
| 0x7000a012f8 | checks f_700092ae20 then parses field, advances offset | I |
| 0x7000a01448 | destroys three 0x28-byte subobjects at +0x0/+0x28/+0x50 | I |
| 0x7000a01474 | parses two subobjects at +0x0 and +0x28 | I |
| 0x7000a014c4 | parses two subobjects at +0x0 and +0x28 via f_7000a012f8 | I |
| 0x7000a01514 | zero-initialises record from +0x8 through +0x88 | I |
| 0x7000a01540 | long field parse from reader x1 using f_700092fe24 | I |
| 0x7000a0185c | large field parser calling f_700092ffac | I |
| 0x7000a01c6c | zeroes two 0x8c-byte records at +0x8 and +0x94 | I |
| 0x7000a01cb8 | parses record via f_7000a01540, advances offset +0xc | I |
| 0x7000a01e20 | parses field from reader, advances offset +0xc | I |
| 0x7000a01f4c | parses field via f_7000a0185c, advances offset +0xc | I |
| 0x7000a02190 | parses field from reader, advances offset +0xc | I |
| 0x7000a022a4 | zero-initialises 0x3c-byte record | I |
| 0x7000a022bc | reads 4-byte field from reader x1, advances +0xc | I |
| 0x7000a02450 | parses variable-length field, advances reader offset +0xc | I |
| 0x7000a02754 | zeroes two 0x3c-byte records at +0x0 and +0x3c | I |
| 0x7000a02778 | parses record at +0x0 then optionally +0x3c | I |
| 0x7000a027b8 | parses record at +0x0 then optionally +0x3c | I |
| 0x7000a027f8 | zero-initialises 0x7c-byte record | I |
| 0x7000a02820 | checks f_700092ce50 then parses fields via f_7000a01298 | I |
| 0x7000a02a8c | checks f_700092ae20 then parses fields, clears target | I |
| 0x7000a02df8 | reads 4-byte field, advances reader offset +0xc | I |
| 0x7000a02f40 | parses variable-length field from reader x1 | I |
| 0x7000a0318c | zero-initialises 0x70-byte record | I |
| 0x7000a031b0 | checks two f_700092ce50 flags then f_7000a006f0 | I |
| 0x7000a0339c | checks f_700092ae20 twice then parses fields | I |
| 0x7000a03640 | checks f_700092ce50 then parses field, advances offset | I |
| 0x7000a03794 | parses long field after f_700092ae20 check | I |
| 0x7000a039c0 | zero-initialises record then calls f_7000a02dec/f_7000a0362c | I |
| 0x7000a03a40 | large record parser chaining f_7000a02820 and f_7000a031b0 | I |
| 0x7000a04020 | large parser for record array, range check +0x90 | I |
| 0x7000a04940 | iterates vector with constant stride, calls f_7000a07d40 | I |
| 0x7000a04a20 | iterates vector with constant stride, calls f_7000a080b0 | I |
| 0x7000a04afc | parses record then accesses +0x150 subobject | I |
| 0x7000a04b3c | parses array then tests +0x150, tails f_700092ce50 | I |
| 0x7000a04b9c | zero-initialises 0x78-byte record, fills with x8 | I |
| 0x7000a04bd4 | bounds-checks reader then parses via f_7000a04da0 | I |
| 0x7000a04da0 | compares reader length, copies element into caller buffer | I |
| 0x7000a04ea4 | parses array via f_7000a05170 after f_700092ae20 check | I |
| 0x7000a05170 | bounds-checks reader then calls f_700097e8f0 per element | I |
| 0x7000a052bc | zero-initialises 0xf0-byte object, stores x8 at +0x0/+0x30 | I |
| 0x7000a052ec | long parse of 2-byte field via f_7000a05914 | I |
| 0x7000a05914 | reads 2-byte field from reader, advances offset +0xc | I |
| 0x7000a05974 | long variable-length field parse via f_7000a0609c | I |
| 0x7000a0609c | returns remaining length from reader, updates offset +0xc | I |
| 0x7000a06100 | zero-initialises 0x48-byte record | I |
| 0x7000a06118 | long 2-byte-field parse via f_7000a05914 | I |
| 0x7000a06694 | long parse via f_7000a0609c | I |
| 0x7000a06cf4 | parses record via f_7000a052ec and f_7000a06118 | I |
| 0x7000a06f74 | parses subrecords via f_7000a05974 and f_7000a06694 | I |
| 0x7000a07380 | parses vector of records via f_7000a06cf4 with stride constant | I |
| 0x7000a07570 | parses record via f_7000a06f74 after f_7000a07710 | I |
| 0x7000a07710 | iterates vector, calls f_7000a08400 and frees elements | I |
| 0x7000a077f0 | copies string and vector elements with memset and memmove | I |
| 0x7000a07a90 | copies string records into vector via memmove | I |
| 0x7000a07d40 | copies records, calls f_7000a07f54 per element | I |
| 0x7000a07f54 | copies string field with memmove, allocates via f_70000e3894 | I |
| 0x7000a080b0 | rebuilds vector with memset, calls f_7000a082c0 | I |
| 0x7000a082c0 | copies string with memmove and frees via f_70000e3894 | I |
| 0x7000a08400 | copies records, calls f_7000a08614 per element | I |
| 0x7000a08614 | copies 0x20-byte record with memcpy and memmove | I |
| 0x7000a08764 | looks up indexed value in +0x678 table via +0xd30 | I |
| 0x7000a08844 | zeroes fields at +0x78, +0x7c and +0x1b8 block | I |
| 0x7000a08884 | checks session +0xc8, calls f_70009b7c80, clears +0x10 | I |
| 0x7000a088d0 | formats names into game-log text via f_7001844100 | C |
| 0x7000a09080 | large game-log writer reading table +0xd40 | I |
| 0x7000a0a290 | reads +0x678 table and emits log lines | I |
| 0x7000a0a508 | reads +0x678 table entry index and posts stats | I |
| 0x7000a0bde0 | copies vector of records via f_7000a08614 | I |
| 0x7000a0bf30 | builds score-poster request with INV_ANON and posts it | C |
| 0x7000a0c170 | builds score-record string with strlen and memmove | I |
| 0x7000a0cd38 | reads +0x998 field, calls f_700181c83c and f_700185dcb0 | I |
| 0x7000a0ebe0 | copies vector records with memmove and f_70000e3894 | I |
| 0x7000a0edf0 | iterates vector, calls f_7000a07f54 per record | I |
| 0x7000a0ef40 | copies vector records and calls f_7000a0f08c | I |
| 0x7000a0f31c | constructs six subobjects at +0x0, +0x108 and +0x2a8 | I |
| 0x7000a0ffb0 | large merge comparing 32-bit fields at +0x110/+0x114 | I |
| 0x7000a11c10 | reads string field from reader, advances offset +0xc | I |
| 0x7000a11cb4 | copies +0xd50 into field +0x68 then tails f_700183dda0 | I |
| 0x7000a11cd0 | copies vector of records calling f_7000a08614 | I |
| 0x7000a11e50 | copies string records into vector with memmove | I |
| 0x7000a12150 | copies vector records calling f_7000a07f54 | I |
| 0x7000a122d0 | copies records then tails f_7001838f3c | I |
| 0x7000a12584 | parses all six subrecords, returns true only if all succeed | I |
| 0x7000a12624 | parses six subrecords then dispatches through virtual slot 1 | I |
| 0x7000a126ec | constructor copying string, vtable from +0xd68 | I |
| 0x7000a127d0 | destructor: vtable +0xd68, frees members | I |
| 0x7000a1293c | destructor wrapper calling f_7000a127d0 then operator delete | I |
| 0x7000a136b0 | forwards member +0x8 to f_70008dc830 with arg +0x48 | I |
| 0x7000a136ec | CContentDownloader::Cancel looks up then calls f_70009f8ba0 | C |
| 0x7000a13724 | copies string member +0x80 into new string via memmove | I |
| 0x7000a13830 | allocates strlen+0x10 bytes, copies string, calls f_7000a13954 | I |
| 0x7000a13954 | forwards three arguments to f_7000a13ad0 | I |
| 0x7000a13ad0 | copies string with memmove, calls f_7000a13bf0 | I |
| 0x7000a13bf0 | stores vtable +0xd88 into slot +0x4e0, tail f_70000001d0 | I |
| 0x7000a13c58 | constructs variant type 1 holding byte at +0x10 | I |
| 0x7000a13c78 | constructs variant type 2 holding 32-bit +0x10 | I |
| 0x7000a13c98 | constructs variant type 3 holding 32-bit +0x10 | I |
| 0x7000a13cb8 | constructs variant type 4 holding 64-bit +0x10 | I |
| 0x7000a13cd8 | constructs variant type 5 holding 64-bit +0x10 | I |
| 0x7000a13cf8 | constructs variant type 6 with zero field +0x10 | I |
| 0x7000a13d18 | constructs type-8 variant, strcpy string at +0x10 | I |
| 0x7000a13d6c | constructs type-8 variant by strcpy of x1 | I |
| 0x7000a13dec | constructs variant holding memcpy buffer of x2 bytes | I |
| 0x7000a13e48 | destroys variant, switches on type field +0x8 | I |
| 0x7000a13ea0 | variant destructor wrapper then operator delete | I |
| 0x7000a13ecc | compares variants: type +0x8 then memcmp payload | I |
| 0x7000a13fbc | constructs type-1 variant with vtable +0xd98, compares key | I |
| 0x7000a140a8 | static-init thunk: calls f_7000a13ff0, registers destructor f_7001541118 | I |
| 0x7000a140e0 | compares node +0x10 with +0x8, calls tree walk f_7000a156a4 | I |
| 0x7000a14188 | string-keyed map helper: strlen, memmove, compares via f_7000a15720 | I |
| 0x7000a14360 | string-keyed map helper: strlen, memmove, compares via f_7000a15720 | I |
| 0x7000a14538 | string-keyed map helper: strlen, memmove, compares via f_7000a15720 | I |
| 0x7000a14710 | string map helper: strlen, +0x10 adjust, memmove, f_7000a15720 | I |
| 0x7000a148e8 | string map helper: strlen, +0x10 adjust, memmove, f_7000a15720 | I |
| 0x7000a14ac0 | string map helper: clears stack slot, strlen, memmove, f_7000a15720 | I |
| 0x7000a14c98 | string map helper: strlen, +0x10 adjust, memmove, f_7000a15720 | I |
| 0x7000a14e70 | string map helper: strlen, +0x10 adjust, memmove, f_7000a15720 | I |
| 0x7000a15048 | four-argument string map helper: strlen, memmove, f_7000a15720 | I |
| 0x7000a15228 | string map helper: strlen, memmove, two f_70000e3894 cleanups | I |
| 0x7000a15440 | acquires locks via f_700151a1e4/f_700151a238, iterates container at +0x10 | I |
| 0x7000a156a4 | recursively destroys binary tree nodes through +0x0 and +0x8 links | I |
| 0x7000a15720 | tree search by string key: memcmp at every node | I |
| 0x7000a15830 | tree search or insert by string key: memcmp then f_7000011b50 | I |
| 0x7000a159c0 | finds node by memcmp, clears the returned 0x7d-byte result | I |
| 0x7000a15b10 | updates profile record at +0x84, calls f_7000a15e8c and f_7000d1e89c | I |
| 0x7000a15e8c | clamps the float field at +0x70 to an int, minimum 1 | I |
| 0x7000a15f40 | reads object at +0x128, compares state via f_7000d1cc04, returns flag | I |
| 0x7000a1613c | constructs object: vtable at +0x0, zero-fills +0x8 through +0x4d | I |
| 0x7000a16174 | zero-initializes fields +0x10 to +0x78 and writes the vtable | I |
| 0x7000a161e0 | sets vtable from +0xda0, walks node tree f_7000a1b860 | I |
| 0x7000a16390 | static-init thunk: calls f_7000a161e0, registers f_7001541118 | I |
| 0x7000a163c0 | large handler: 0xff sentinel then f_70008d8e80/f_7000a1ba20 dispatch | H |
| 0x7000a17740 | loads record, calls f_7000a6d008/f_7000a6cb20, reads +0x64 | I |
| 0x7000a17b3c | returns whether the byte at +0x60 equals 1 | I |
| 0x7000a17b50 | resets object: +0x60=0xff, +0x62=0, rewrites range at +0x18 | I |
| 0x7000a17d74 | defaults to -1.0f, tests flag bits, calls f_700048fdd8 | I |
| 0x7000a184f8 | formats text with snprintf then stores the string via memmove | I |
| 0x7000a18814 | flag-gated: tests bits, reads +0x18, calls f_7000d1f840 | I |
| 0x7000a18900 | walks the linked list at +0x18 calling f_7001859b00 per node | I |
| 0x7000a189a0 | searches list from +0x30 for a matching node via f_7001859b00 | I |
| 0x7000a18a80 | loads state via f_7000d1cc04 and jumps to worker f_7000a18db0 | I |
| 0x7000a18db0 | huge profile-load worker: iterates records via f_700183f6e4/f_700183e8e0 | H |
| 0x7000a1b130 | tail lookup f_70005e6830(0x200, table+0xda8, 0) | I |
| 0x7000a1b148 | handles event id 0x200, tests the global at +0xfd0 | I |
| 0x7000a1b1b4 | tail lookup f_70005e69d0(0x200, table+0xda8, 0) | I |
| 0x7000a1b860 | recursively destroys node tree, then tails f_7000a1bba0 | I |
| 0x7000a1bbb4 | constructs object: vtable from +0xfc8, zeroes +0xc through +0x50 | I |
| 0x7000a1bc00 | constructor: vtable from +0xdb0, subobject init f_7000a16174 | I |
| 0x7000a1bc80 | virtual call through the object at +0xb8, slot +0x8 | I |
| 0x7000a1bcb4 | static-init thunk: calls f_7000a1bc38, registers f_7001541118 | I |
| 0x7000a1bce0 | forwards to f_7000a163c0 on subobject +0x10, then f_7000a17b50 | I |
| 0x7000a1bd14 | replaces the handler at +0xb8 after a virtual slot +0x8 call | I |
| 0x7000a1bd60 | copies twelve fields from the argument into the object at +0xb8 | I |
| 0x7000a1bdf8 | sets vtable from +0x918 and stores the argument at +0x8 | I |
| 0x7000a1be14 | static-init thunk: calls f_7000a1be10, registers f_7001541118 | I |
| 0x7000a1be40 | queries table +0xdc0 for ids 0x11e and 0x11f, then f_7001530da4 | I |
| 0x7000a1c4a8 | removes ids 0x11e/0x11f/0x130 from the table at +0xdc0 | I |
| 0x7000a1c590 | request setup: f_7001530da8/f_7001538750 then f_7000a1d0c0 | I |
| 0x7000a1c910 | dispatches handler chain at +0x728 via f_70009b69f8/f_7001323654 | I |
| 0x7000a1d0c0 | state step: stores state at +0x0, tests the +0x118 pointer | I |
| 0x7000a1d37c | checks +0x408 pointer, calls f_70015246ac then f_7000a1d3e8 | I |
| 0x7000a1d3e8 | builds a std::string via strlen/memmove, calls f_7000a1d4dc | I |
| 0x7000a1d4dc | string-keyed insert at +0x8, tails f_7000a1d6bc | I |
| 0x7000a1d778 | static-init thunk: calls f_7000a1d6bc, registers f_7001541118 | I |
| 0x7000a1d7a4 | texture download start: calls f_7000a1dd40 ReadTexturesDiskOnline | C |
| 0x7000a1e230 | locks via f_700151eb1c, clears trees f_7000a21638/f_7000a21698 | I |
| 0x7000a1e2a0 | container erase: compares +0x40 with +0x8, calls f_70009b567c | I |
| 0x7000a1e3c8 | static-init thunk wrapping f_7000a1e230, tails f_700151eb1c | I |
| 0x7000a1e404 | MD5-check state step: f_7000a1e440 then f_7000a1e700 | C |
| 0x7000a1e700 | download state machine error/advance via f_7000a210c0 | C |
| 0x7000a1e864 | texture compress path guarded by +0x60, calls f_700129da3c | C |
| 0x7000a1e944 | returns whether the field at +0x50 is non-zero under lock | I |
| 0x7000a1e990 | reads the pointer at +0x30 under lock, returns early if null | I |
| 0x7000a1ea20 | decodes the downloaded image with libwebp then advances state | C |
| 0x7000a1ece0 | erases map entries at +0x28/+0x30 and frees the nodes | I |
| 0x7000a1f030 | inserts a string key into tree f_7000a1d4dc after f_70018a38a0 | I |
| 0x7000a1f540 | strcmp-keyed tree lookup or insert using f_7000a1d3e8 | I |
| 0x7000a20d60 | thread-local init for TextureSet::s_bEnableAddToGlobalList, walks +0xeb8 | C |
| 0x7000a2144c | builds a map entry from the string at +0x10, clears tree f_7000a21638 | I |
| 0x7000a21638 | recursively frees a map subtree via f_7000a1d6bc | I |
| 0x7000a21698 | recursively walks the tree calling f_70009b55d0 on each node | I |
| 0x7000a220c0 | indexes a byte table by count/16, clamps to 5, f_7000a224c0 | I |
| 0x7000a224c0 | compares the keys at +0x8 and swaps the two 16-byte entries | I |
| 0x7000a22670 | insertion sort over 16-byte elements, threshold 0x11 | I |
| 0x7000a22a14 | recursively destroys node tree, tail f_70015410b4 | I |
| 0x7000a22a6c | constructor: vtable from +0xdf0, zeroes +0x18 and +0x10 | I |
| 0x7000a22b48 | static-init thunk: calls f_7000a22a90, registers f_7001541118 | I |
| 0x7000a22c68 | sets the vtable pointer from +0x9b0 into the object | I |
| 0x7000a22c80 | copies the string list at +0x10, terminates via ST8, f_7001538cc4 | I |
| 0x7000a230c0 | tests whether the string at +0x8 is empty, returns bool | I |
| 0x7000a23140 | queues a face-scan download through the CFaceScanCache helpers | C |
| 0x7000a239e4 | sets vtable from +0x9b0 then calls f_7001541118 | I |
| 0x7000a23a18 | recursively destroys node tree, tail f_70015410b4 | I |
| 0x7000a23a80 | face-scan list build: f_7001538cc4 then long insert body | H |
| 0x7000a24eb0 | virtual teardown: clears fields +0xa880 through +0xabe8 | I |
| 0x7000a25440 | sets byte +0xac42 when the argument is 0 or 6 | I |
| 0x7000a2545c | flag-gated (+0x48) teardown of the pointer at +0x58 | I |
| 0x7000a25520 | frees the list at +0x18 after comparing node pointer +0x20 | I |
| 0x7000a25670 | destroys list at +0x18, compares +0x20, calls f_7001541118 | I |
| 0x7000a2581c | lookup id 0xdd in table +0xe10 then a long handler | I |
| 0x7000a26494 | removes ids 0xdd/0x258/0x5e from the table at +0xe10 | I |
| 0x7000a265d0 | returns the 32-bit field at +0xa5b8 as an int | I |
| 0x7000a265e0 | flag-gated query via f_70008e04b0, returns through f_7000490070 | I |
| 0x7000a26858 | stat update: argument 3 switches path, reads the field at +0x23c | I |
| 0x7000a26ac8 | reads record at +0x128 via f_7000d1f640, tests field +0x10 | I |
| 0x7000a26b40 | reads object at +0x728, tests the 32-bit field +0x170 | I |
| 0x7000a26b90 | iterates the vector at +0xa750, calls f_70018a38a0 | I |
| 0x7000a2727c | checks the grant table at +0xa4e8, calls f_7001824b74 | I |
| 0x7000a280e0 | multiplies field +0x240 by +0xa4dc, stores float at +0x248 | I |
| 0x7000a280fc | multiplies field +0x240 by +0xa4e4, stores float at +0x24c | I |
| 0x7000a29aa0 | flag-gated (+0xf0) teardown of the object at +0x100 | I |
| 0x7000a29ec4 | formats two ints into the text field at +0xa5b8 | C |
| 0x7000a2a1d0 | giant profile serialise: floats regs 8-15, f_700181a6bc/f_700181c83c | H |
| 0x7000a2c790 | giant profile deserialise loop over records via f_700183f6e4 | H |
| 0x7000a2f930 | walks the profile container via f_7000a38010/f_7000a37c90 then frees | I |
| 0x7000a2fcf0 | checks the grant at +0x260, calls f_7000a2727c and f_70008e04b0 | I |
| 0x7000a2fec0 | increments the float counter at +0xa510+0x14c, calls f_7000a2ffb0 | I |
| 0x7000a2ffb0 | profile banner update via f_7000a3a9c8, f_7000a3a7bc, f_7000a38b40 | C |
| 0x7000a30328 | clears +0xa4a0 flag, calls f_70009b6920 chain, tail f_7000a14360 | H |
| 0x7000a30eb0 | stores the byte at +0x223 then grants XP via f_7000a360c0 | I |
| 0x7000a30f84 | queries f_7001824b74(4), stores result at +0x594 if below 3 | I |
| 0x7000a31024 | sets +0x221 flag, XP path f_7000d1cc04 then f_7001539c80 | I |
| 0x7000a31320 | inserts a record into the container at +0x298 via f_70004c8db0 | I |
| 0x7000a313e8 | passes the SSO string at +0x10 to f_7000947048 | I |
| 0x7000a3146c | compares the SSO string via f_7000947048, returns match flag | I |
| 0x7000a31748 | stores id at +0xa840 then tails f_7000948bdc | I |
| 0x7000a31764 | bit test in the 64-bit mask at +0xac10, or byte table +0xa848 | I |
| 0x7000a31798 | sets bit index in the mask at +0xac10, calls f_7000948748 | I |
| 0x7000a31830 | formats a key with snprintf and appends it to a string list | I |
| 0x7000a319b0 | adds an entry to vector +0xa750, warns on empty name | C |
| 0x7000a31c90 | compares the argument string with memcmp and copies the match | I |
| 0x7000a32200 | parses an integer with atoi into the container via f_7001539890 | I |
| 0x7000a32440 | test-and-clear the byte flag at +0x226, returns the old value | I |
| 0x7000a32458 | formats an id with snprintf then calls f_70008e52b0 | I |
| 0x7000a32500 | picks one of two constant strings and converts it with atoi | I |
| 0x7000a32560 | parses a float with atof into the field at +0xa6f0 | I |
| 0x7000a32630 | updates the string field at +0xa6f0, 0x10-byte op f_7001c20160 | I |
| 0x7000a32d88 | computes a packed value into out param x2 from 0x5180/0xe10 | I |
| 0x7000a33070 | loads singleton at +0xee0, rebuilds icon list via f_7000a33150 | I |
| 0x7000a33150 | allocates 0x20 bytes via f_7001541064, inserts via f_7000a33280 | I |
| 0x7000a33280 | clears +0x218 and rebuilds entries via f_7000a33330 | I |
| 0x7000a33324 | returns 0 | I |
| 0x7000a33330 | updates grant data at +0xa694 then tails f_7000a36518 | I |
| 0x7000a3357c | adds a tutorial entry, warns on empty via f_7000a3a844 | C |
| 0x7000a33800 | strcmp-keyed lookup over std::string keys, frees on miss | I |
| 0x7000a33950 | lock-guarded profile field update via f_700151b270 | H |
| 0x7000a34350 | finds or creates the string entry at +0xa720, calls f_70008bf980 | I |
| 0x7000a345e0 | finds or creates the string entry at +0xa750, calls f_70008bf980 | I |
| 0x7000a34870 | walks a string container using strlen only, frees on replace | H |
| 0x7000a34b30 | container update via f_7000a389cc init and f_70004c8db0 | H |
| 0x7000a350f8 | flag-gated (+0xa7d8) insert into the container via f_70004c8db0 | I |
| 0x7000a352a0 | copies the 32-bit field at arg+0x8 to +0xa840 | I |
| 0x7000a352b0 | copies the string at arg+0x10 into the map at +0xa7d8 | I |
| 0x7000a356d4 | stores argument fields at +0xac08 through +0xac10 | I |
| 0x7000a35d1c | queries f_70017c2350 for availability, returns a bool | I |
| 0x7000a35f70 | erases vector elements, compares +0x8 with +0x10, f_7000a38608 | I |
| 0x7000a360c0 | accumulates the float at +0xabb8 then converts it to int | I |
| 0x7000a36240 | inserts into the containers at +0x298 and +0xa6c8 | I |
| 0x7000a36320 | copies a name into +0xabb8 and inserts via f_7000a38620 | I |
| 0x7000a36518 | dispatches on argument <= 0x15 into grant tables at +0xa694 | I |
| 0x7000a36948 | clears the table entry at +0xac44 indexed by the argument | I |
| 0x7000a36964 | clears the table entry at +0xac6c for arg < 3, returns 0 | I |
| 0x7000a36994 | flag-gated (+0x60) teardown of the pointer at +0x70 | I |
| 0x7000a36a50 | recursively destroys node tree, tail f_70015410b4 | I |
| 0x7000a36ac8 | recursively walks and destroys tree nodes | I |
| 0x7000a36b60 | recursively frees tree nodes with minimal per-node work | I |
| 0x7000a36bb8 | recursive tree comparison returning an equality flag | I |
| 0x7000a36d00 | extracts the vector at +0x0 into an entry via f_7000a36f84 | I |
| 0x7000a36fb0 | extracts the vector at +0xa750 into an entry via f_7000a37234 | I |
| 0x7000a37250 | iterates the vector at +0x0 calling f_7000a373b8/f_7000a29aa0 | I |
| 0x7000a373b8 | string-keyed search in the vector at +0x0, f_7000a37994 | I |
| 0x7000a379b0 | iterates the vector at +0x0 into an entry via f_7000a37c7c | I |
| 0x7000a37c90 | walks the list at +0x10 comparing keys, frees the nodes | I |
| 0x7000a37f00 | compares a string key with memcmp against node field +0x20 | I |
| 0x7000a38010 | searches the list at +0x10 via f_7000a37f00, calls f_7000a38260 | I |
| 0x7000a38260 | allocates a 0x50-byte entry in container +0x958, memcmp ordering | I |
| 0x7000a383a4 | recursively destroys node tree, tail f_70015410b4 | I |
| 0x7000a38420 | finds or inserts a string entry, clears via f_7000a38ab4 | I |
| 0x7000a38620 | string-keyed map walk with memcmp and insert ordering | I |
| 0x7000a387d0 | map lookup by string key using memcmp at each node | I |
| 0x7000a388e0 | initializes a 0x28-byte block to -1.0f, stores x9 at +0x10 | I |
| 0x7000a38908 | initializes a record with 0x5dc/0x7e0/0x7e9 constants | I |
| 0x7000a389cc | zeroes a 0x28-byte struct and sets halfword +0xc to 1 | I |
| 0x7000a389e8 | initializes index table 0,1,2 then builds a string | I |
| 0x7000a38ab4 | zeroes a 0x30-byte struct, fields +0x0 through +0x28 | I |
| 0x7000a38b1c | initializes two empty lists then tails f_7000a38b40 | I |
| 0x7000a38b40 | huge profile container operation: resets nodes, f_7000a389cc init | H |
| 0x7000a3a7cc | self-referential list init then memset 0x2c0 bytes | I |
| 0x7000a3a818 | stores the argument and the current time() at +0x8 | C |
| 0x7000a3aa7c | zeroes five 16-byte fields from +0x8 through +0x48 | I |
| 0x7000a3aa94 | zeroes five 16-byte fields from +0x8 through +0x48 | I |
| 0x7000a3aaac | zeroes the record body at +0x8 through +0x3c plus byte flags | I |
| 0x7000a3aacc | constructor: vtable from +0xe30, clears +0x18 and +0x30 | I |
| 0x7000a3ab1c | sets vtable +0xe30, clears the argument, tails f_7000a3b59c | I |
| 0x7000a3ab78 | static-init thunk: calls f_7000a3ab1c, registers the destructor | I |
| 0x7000a3abb0 | walks the list at +0x10 erasing nodes, calls f_70015386d0 | I |
| 0x7000a3ad20 | erases the node at +0x40 from the list, returns removal flag | I |
| 0x7000a3ad78 | erases the node at +0x28 from the list, returns removal flag | I |
| 0x7000a3add0 | logs the universal_profile.view_vanity action then walks the list | C |
| 0x7000a3b59c | recursively destroys tree nodes, tail f_70015410b4 | I |
| 0x7000a3b640 | walks the hash bucket chain at +0x8, calls f_70000571c0 | I |
| 0x7000a3bc6c | sets vtable from +0xaf0, tails f_700151a1f8 | I |
| 0x7000a3bc80 | static-init thunk: calls f_7000a3bc6c, registers the destructor | I |
| 0x7000a3bcec | compares the option string at +0xb2a with strcmp, returns 6 | I |
| 0x7000a3be00 | constructor: vtable +0xe50, clears +0x10, allocates f_7001538648 | I |
| 0x7000a3beb0 | sets vtable +0xe50 then frees members with f_70015410b4 | I |
| 0x7000a3bfac | static-init thunk: calls f_7000a3beb0, registers the destructor | I |
| 0x7000a3bfd8 | guards on f_70009b69f8 then tails telemetry AllowEvent f_7000a3c050 | C |
| 0x7000a3c190 | guarded wrapper calling f_70009b69f8 then f_700151a640 and f_7001537db0 | I |
| 0x7000a3c6e8 | fills three pointers from +0x38 and +0x438 into x8 | I |
| 0x7000a3c710 | returns early when +0x60 null, else calls f_70015410b4 | I |
| 0x7000a3dd90 | tests f_70000a7fa0 then tail-calls telemetry AllowEvent f_7000a3c050 | C |
| 0x7000a3def4 | operator new[] for x0+0x20 and zeroes size field +0x14 | C |
| 0x7000a3df40 | advances write cursor at +0x8 and stores copy at +0xc | I |
| 0x7000a3e014 | compares counters at +0x8 and stores limit to +0x14 | I |
| 0x7000a3e0c0 | adds x1 to cursor +0x8 and folds pending delta +0x18 | I |
| 0x7000a3e0fc | computes x1 modulo +0x10, stores +0x8, returns equality | I |
| 0x7000a3e160 | resets +0x38 then calls four helpers including f_7000a46f28 | I |
| 0x7000a3e24c | fills flag bytes +0x51 and +0x53 after f_7000a46f28(0x2ed) | I |
| 0x7000a3e374 | clears +0x34 then tails sync-catch logger f_7000a44550 | C |
| 0x7000a3e3bc | deleting destructor: operator delete[] then free | C |
| 0x7000a3e3e0 | resumable body: switch on pc, memcpy, f_7000a3df40 | C |
| 0x7000a3e74c | allocates 0x88-byte object and registers it through f_7000a53070 | C |
| 0x7000a3e7a4 | reads singleton +0x678 and stores f_7000a59174 result at +0x48 | I |
| 0x7000a3e878 | float-heavy body reading +0x3c, calls f_7000a3ece0 with -1.0 | I |
| 0x7000a3ece0 | huge resumable switch body calling f_7000a3ff90 and f_7000a3e014 | I |
| 0x7000a3ff90 | resumable switch body calling buffer helpers f_7000a45818/f_7000a45910 | I |

</details>
<details>
<summary>0x7000a40000 – 0x7000a7ffff · 393 functions</summary>

| Address | Role | Tag |
|---|---|---|
| 0x7000a40070 | vtable slot 7: frees object at +0xac0 via f_7000a5391c | C |
| 0x7000a4104c | tests bit 2 of byte +0x35 then calls f_7000a57d80 | I |
| 0x7000a41188 | converts +0x20 int to float and bounds against +0x36c | I |
| 0x7000a411fc | guards on +0x20 then calls five gameplay helpers | I |
| 0x7000a413bc | masks x8 with 0xfff and returns it | I |
| 0x7000a4140c | queries f_7000a59138 using object at +0xc00, returns bool | I |
| 0x7000a41484 | same f_7000a59138 query with inverted branch condition | I |
| 0x7000a414fc | multi-helper boolean predicate ending in f_7000ed2780 | I |
| 0x7000a41830 | clears +0x18 then calls f_7000a3e3e0 and f_7000a45dd4 | I |
| 0x7000a419b4 | clears +0xc of pointers at +0x988, +0x990, +0x9b8 | I |
| 0x7000a41a0c | clears bits of the flags dword at +0x34 with mask | I |
| 0x7000a41a24 | large per-frame body reading flags +0x34 and dispatching helpers | I |
| 0x7000a428dc | subtracts 0x196 from id and dispatches to six helpers | I |
| 0x7000a43178 | guards pointer at +0xe0 then runs six sub-helpers | I |
| 0x7000a4361c | reads owner at +0xc00 then calls packet helpers f_7000a4689c | I |
| 0x7000a443d0 | guards +0xe0 and forwards to f_7000a3e3e0 plus four helpers | I |
| 0x7000a44540 | zeroes fields +0x8 and +0x14 of object at +0x10 | I |
| 0x7000a447f8 | writes packet 0x10 then sets flag 0x400 at +0x34 | I |
| 0x7000a44db0 | predicate f_70000a7770 then large f_700181a6bc body | I |
| 0x7000a4536c | stores result at +0x88 and returns 1 after f_7000a46f28 | I |
| 0x7000a456c0 | frees pointer at +0x0 then returns field +0x8 | C |
| 0x7000a45708 | writes a 16-bit table entry indexed by x9 | I |
| 0x7000a45818 | builds pointer and size pair by indexing a 16-bit table | I |
| 0x7000a45844 | resumable switch body with no calls | I |
| 0x7000a45910 | resets cursor +0x8 and +0x14 then calls f_7000a45844 | I |
| 0x7000a45990 | same cursor reset as neighbour, calls f_7000a45844 | I |
| 0x7000a45a04 | sets state 7 at +0x8 and copies payload with memcpy | C |
| 0x7000a45b7c | calls f_7001449710 with stack result buffer at +0x18 | I |
| 0x7000a45ce0 | writes byte +0xb after f_7000a46f28(0xffff) | I |
| 0x7000a45d4c | stores 7 tag then tail memcpy of 0x130 bytes | C |
| 0x7000a45dd4 | tail-calls f_7000a59174 with field +0x14 | I |
| 0x7000a45de0 | writes pair 1,1 at +0x6c then tails f_7000a46f28(0x2ed) | I |
| 0x7000a45f08 | calls f_7000a46f28(0xffff) then tails f_7000a60a38 | I |
| 0x7000a46340 | computes a header-derived 32-bit value and compares to constant | I |
| 0x7000a464a0 | mixes table lookup at x1+x8*8 and stores hash at +0x8 | I |
| 0x7000a4689c | htons a 16-bit value, stores it, sets type 7 | C |
| 0x7000a469f8 | returns whether low 16 bits of x0 equal 0x10 | I |
| 0x7000a46a08 | hashes via f_7000a464a0 and writes packet with f_7000a52cbc | I |
| 0x7000a46b54 | resumable switch body calling f_7000a45818 and f_7000a45910 | I |
| 0x7000a46ca0 | reads singleton +0x678 then sends via f_7000a46a08 | I |
| 0x7000a46e64 | bounds x0 to 3 and indexes 32-bit table at +0x67e | I |
| 0x7000a46f28 | stores id at +0x0, clamps +0x700 value via MAXNM to +0x2 | I |
| 0x7000a46f78 | looks up via f_7000a52fb0 and stores 16-bit result | I |
| 0x7000a46fe4 | resumable switch body calling packet writer f_7000a52cbc | I |
| 0x7000a470c8 | tests f_70000a7430 then writes two packets | I |
| 0x7000a47190 | indexes by 16-bit +0x8 and calls f_7000a52c28 | I |
| 0x7000a47240 | same dispatch using 16-bit index from x1+0x8 | I |
| 0x7000a47404 | copies a 16-byte pair from +0xaa8 into a global | I |
| 0x7000a474a0 | reads byte flag +0x44 and calls six mode helpers | I |
| 0x7000a477b0 | zeroes a small struct then tails f_7000a447f8 | I |
| 0x7000a4783c | checks +0xd0 slot then creates session via f_7000a58890 | I |
| 0x7000a478a8 | tests +0x18c of object at +0xa98 equals 1 | I |
| 0x7000a478d0 | frees session at +0xa98 through f_7000a588c8 | I |
| 0x7000a47914 | resets +0xf8, +0x164 then logs connect via f_7000a47a30 | C |
| 0x7000a47b20 | stores +0xe80+0x10 then invokes virtual at +0x1a8 | I |
| 0x7000a47c74 | landing pad calling f_7000a47b20 then f_7001541118 | I |
| 0x7000a48010 | builds message with htons length then calls f_7000a487b0 | C |
| 0x7000a48174 | resolves peer via f_70008e04b0 and sends a packet | C |
| 0x7000a487b0 | reads singleton +0x678 then sends chat via f_70000b2000 | I |
| 0x7000a48940 | large message builder ending in tail f_7000a496e0 | I |
| 0x7000a496e0 | htons/htonl header then memcpy payload and f_70015427b0 | C |
| 0x7000a497a4 | builds four-argument message with htons length and sends | C |
| 0x7000a49d20 | sends message type 0xc4 when +0x48 object exists | I |
| 0x7000a49d68 | sends message type 0x68 when +0x48 object exists | I |
| 0x7000a49db0 | sends message type 0x6 when +0x48 object exists | I |
| 0x7000a49df8 | sends message type 0x18 on game-state changes | I |
| 0x7000a49e40 | sends message type 0x18 for challenge lobby ready | I |
| 0x7000a49e88 | inserts bytes into buffer at +0x10 using memmove | C |
| 0x7000a4a198 | switch on x0 values 0x11b and 0x122 calling subsystems | I |
| 0x7000a4a3c4 | forwards to f_7001340950 with singleton at +0xd60 | I |
| 0x7000a4a470 | same forwarding via f_7001340950 with object from +0xd60 | I |
| 0x7000a4a4d4 | tests field +0x90 of object at +0xa98/+0x1a8 | I |
| 0x7000a4a504 | tests +0x90 below 2 in the same object chain | I |
| 0x7000a4a538 | selects one of two values from f_70008f54b4 result | I |
| 0x7000a4a58c | calls f_70009b8f4c with singleton from +0xed8 | I |
| 0x7000a4a630 | constructs object at +0x170 and stores self at +0x180 | I |
| 0x7000a4a7b0 | forwards field +0x1a8 to TheShowNation helper f_7000a557e4 | C |
| 0x7000a4a7c0 | looks up asset 0x11e from +0xec0 twice via f_70005e6830 | I |
| 0x7000a4e2f0 | releases asset 0x11e then runs long loop | I |
| 0x7000a4f59c | builds a std::string from an integer via to_string | C |
| 0x7000a4fb74 | builds a std::string from a number via to_string | C |
| 0x7000a526e0 | dump helper calling TOTAL/MAX reporter f_7000a61860 | C |
| 0x7000a52770 | allocates array with operator new[], memsets, indexes at +0x28 | C |
| 0x7000a52a60 | clears buffer with memset using size from +0x8 | C |
| 0x7000a52a7c | switch body storing 16-bit +0x12 and dword +0x14 | I |
| 0x7000a52b50 | destructor freeing +0x0 and +0x10 via delete[] and free | C |
| 0x7000a52bb8 | allocates 0x38-byte object and stores it at +0xab8 | C |
| 0x7000a52bec | frees object at +0xab8 and clears the pointer | C |
| 0x7000a52c28 | indexes 0x18-byte records at +0x20 and calls f_7000a61090 | I |
| 0x7000a52cbc | indexes 0x18-byte records and calls f_7000a61200 | I |
| 0x7000a52d40 | switch body computing indexed address x10+x14*x8 | I |
| 0x7000a52e44 | switch body indexing pointer table at +0x28 | I |
| 0x7000a52ee4 | returns constant 1 | I |
| 0x7000a52ef0 | resumable switch body with no calls | I |
| 0x7000a52fb0 | switch body returning 0xffff sentinel on a branch | I |
| 0x7000a53070 | lazy singleton init: operator new[], SCREAM ctor f_7000a53278 | C |
| 0x7000a531e8 | zeroes 0x40-0x90 block then calls f_7000a46f28(0xffff) | I |
| 0x7000a5391c | frees pointers at +0x18 and +0x10 | C |
| 0x7000a53980 | computes record index modulo 0x12c from +0x41a8 | I |
| 0x7000a539e0 | large ring-buffer search driven by fields at +0x8 | I |
| 0x7000a5465c | checks message type 0x7d then memcpy and f_7000a547f0 | C |
| 0x7000a547f0 | copies payload from +0x41b8 ring with memcpy, advances cursor | C |
| 0x7000a549d0 | builds and dispatches a message via four ring helpers | I |
| 0x7000a54ec0 | ring-buffer append path calling f_700144d090 and f_7000a52ca8 | I |
| 0x7000a551a0 | scales index x3 by 0x38 and tails f_7000a55320 | I |
| 0x7000a551e0 | clears a 0x38-byte record near +0x41b8 | I |
| 0x7000a55240 | frees an entry found through pointer at +0x8 | C |
| 0x7000a55320 | sync puppet ring update writing 0xff at +0x1c and +0x24 | C |
| 0x7000a5576c | resets fields at +0x90/+0x294 then memsets 0x200 bytes | C |
| 0x7000a55900 | online-mode body calling f_7000a56dd4 and session helpers | I |
| 0x7000a56100 | switches online mode, logging via f_70008e42f0 | C |
| 0x7000a565b0 | strncpy 0x80 bytes into +0x10 and terminate at +0x8f | C |
| 0x7000a569d0 | checks byte +0x298 then calls f_7001824c18 | I |
| 0x7000a56afc | calls f_7001541118 then returns a 64-bit comparison result | I |
| 0x7000a56be4 | initialises +0x38 and +0x138 fields then calls f_7000a56dd4 | I |
| 0x7000a56dd4 | large session setup serialising into +0x154 with memcpy | C |
| 0x7000a57abc | serialises a peer record with strncpy and memcpy, then f_7000a487b0 | C |
| 0x7000a57d80 | bounds x1 to 8 and dispatches to f_7000a58000/f_70000af320 | I |
| 0x7000a57f0c | selects between fields +0x9c8 and +0x9cc by f_7000d1e798 | I |
| 0x7000a57f40 | toggles between +0x9c8 and +0x9cc via f_7000d1e798 | I |
| 0x7000a58000 | handles indices up to 7 across five arguments | I |
| 0x7000a58368 | returns +0x20 of one of two 0x28-stride records | I |
| 0x7000a583a0 | per-player update calling f_70005e8834 and f_70005e6b40 | I |
| 0x7000a586b0 | reads singleton +0x678 and updates via f_7000a5af30 | I |
| 0x7000a58830 | stores mode at +0x8 and notifies via f_7000d20c64 | I |
| 0x7000a58890 | allocates 0xa40-byte session and stores at global +0x678 | C |
| 0x7000a588c8 | frees pointer at +0xc00 and clears it | C |
| 0x7000a58900 | uses f_7000d1e798 result as slot index | I |
| 0x7000a58ad0 | dispatches by id up to 0x13e then tails f_7000a586b0 | I |
| 0x7000a58c24 | returns +0x14 of one of two 0x28-stride records | I |
| 0x7000a58c58 | returns +0x10 of one of two 0x28-stride records | I |
| 0x7000a58c8c | guarded one-time init then tail f_7000a58d40 | C |
| 0x7000a58d40 | actor update via f_7000a5af30 using singleton +0x678 | I |
| 0x7000a58ec0 | offline or online actor update through f_7000a5af30 | I |
| 0x7000a59028 | selects +0x9c8 or +0x9cc by f_7000d1e798 result | I |
| 0x7000a5905c | bounds index and returns pointer from array at +0x988 | I |
| 0x7000a590cc | returns +0x9c0 of one of two records by f_7000d1e798 | I |
| 0x7000a5911c | reads 32-bit +0x9c0 indexed by x1, default 7 | I |
| 0x7000a59138 | maps a caller id into a two-entry slot via f_7000d1e798 | I |
| 0x7000a59174 | reads +0x18c state of the object at +0xa98 | I |
| 0x7000a59200 | sets +0x14 to 1 then runs actor update via f_7000a5af30 | I |
| 0x7000a59394 | copies dword +0x0 to +0x9dc when +0x9e0 is zero | I |
| 0x7000a593b0 | actor update variant calling f_7000a5af30 and f_70000b2000 | I |
| 0x7000a59540 | big per-player update starting from +0x9c8 state | I |
| 0x7000a5a1f0 | iterates records at +0x9e4 via f_7000a58900 | I |
| 0x7000a5a39c | reads singleton +0x6a8 then calls f_70001db950/f_70001e3f98 | I |
| 0x7000a5a730 | updates records at +0x9e4 through f_7000a5af30 | I |
| 0x7000a5aa10 | bounds check then writes x2 into +0x9c0 indexed by x1 | I |
| 0x7000a5aa30 | stores x2 at +0x9fc of player slot x1 | I |
| 0x7000a5aa48 | stores x2 at +0x9ec of player slot x1 | I |
| 0x7000a5aa60 | stores x2 at +0xa00 of player slot x1 | I |
| 0x7000a5aa78 | stores x2 at +0x9f0 of player slot x1 | I |
| 0x7000a5aa90 | resolves object at +0xa68 and stores it at +0xa58 | I |
| 0x7000a5ab40 | early-outs when +0x9c8 plus +0x9cc is zero, else f_70018cd48c | I |
| 0x7000a5abd0 | message type 3 dispatch to f_70002803f0/f_700028f77c | I |
| 0x7000a5ac5c | sets flag at +0xc for slot x1 then tails f_7000a59200 | I |
| 0x7000a5ac94 | reorders three arguments then calls f_7000a583a0 | I |
| 0x7000a5ad10 | copies a 0x130-byte record from array at +0x988 | C |
| 0x7000a5ad48 | tests x1 against a 0x24-wide bitmask or 0x22a | I |
| 0x7000a5ad80 | returns +0x18 of player slot selected by x1 | I |
| 0x7000a5ad98 | returns +0x8 of player slot selected by x1 | I |
| 0x7000a5adb0 | returns +0x1c of player slot selected by x1 | I |
| 0x7000a5adc8 | returns +0xc of player slot selected by x1 | I |
| 0x7000a5ade0 | combines two field tests after f_7000d1e798, one at +0x1840 | I |
| 0x7000a5ae28 | same combined field test with constant 0x182 | I |
| 0x7000a5ae70 | runs f_7000a5a730 on singleton +0x678 then reads +0x9c8 | I |
| 0x7000a5af30 | advances state: sets +0xc to 7, 601 ops, returns 0x2e | I |
| 0x7000a5ba30 | compares strings with strcasecmp and returns code 4 | C |
| 0x7000a5bb18 | references +0xe90+0x10 then destroys via f_70015410b4 | I |
| 0x7000a5bb68 | wrapper calling f_7000a5bb18 then f_7001541118, returns 0x2c | I |
| 0x7000a5c3a4 | landing pad calling f_7000a5c3a0 then f_7001541118 | I |
| 0x7000a5c3d0 | bounds +0x8 to 0x2d and indexes offset table at +0xaec | I |
| 0x7000a5c408 | returns whether +0x18 is less than +0x20 | I |
| 0x7000a5cb10 | stream extraction into a std::string with istream helpers | C |
| 0x7000a5cc34 | destroys iostream members using basic_streambuf/basic_iostream | C |
| 0x7000a5cce0 | uses container at +0xf20 with key +0x90, then destroys | I |
| 0x7000a5ce28 | landing pad calling f_7000a5cce0 then f_7001541118 | I |
| 0x7000a5ce60 | condition-check result logger via f_7000a5d2a0 | C |
| 0x7000a5d400 | large condition evaluator over container at +0x50 | I |
| 0x7000a5d9b0 | searches list at +0x10 by key +0x20 then calls f_70006e1ae0 | I |
| 0x7000a5e4bc | constructor: sets vtable from global+0xf48, zeroes fields to +0x90 | I |
| 0x7000a5e4f4 | destructor: resets vtable from +0xf48, frees members at +0x48/+0x60/+0x80/+0xa0 | I |
| 0x7000a5e5c0 | deleting destructor: calls f_7000a5e4f4 then releases this via f_7001541118 | I |
| 0x7000a5e5ec | atoi on stored string, compares result via switch on operator code x2 | C |
| 0x7000a5e718 | constructor: sets vtable from global+0xd30, zeroes members to +0x88 | I |
| 0x7000a5e75c | destructor: resets vtable from +0xd30, destroys member at +0x88 | I |
| 0x7000a5e800 | deleting destructor: calls f_7000a5e75c then releases this via f_7001541118 | I |
| 0x7000a5e82c | links node into list then destroys tree via f_7000a60058 | I |
| 0x7000a5e890 | compares key at +0x20, destroys node via f_7000a60058 | I |
| 0x7000a5e910 | destructor: resets vtable from +0xf50, destroys nodes via f_7000a60058 | I |
| 0x7000a5e9c0 | deleting destructor: calls f_7000a5e910 then releases via f_7001541118 | I |
| 0x7000a5e9ec | forwards event id 0x11b with argument 3 to f_70005e6830 | I |
| 0x7000a5ea10 | handles event 0x11b, reads field +0x530, calls f_7000a5d180 | I |
| 0x7000a5eaa8 | forwards event 0x11b with null argument to f_70005e69d0 | I |
| 0x7000a5eabc | destroys subtree of node at -0x8, clears its links | I |
| 0x7000a5eaf0 | builds node with f_7000a5e4bc when pointer at +0x10 is null | I |
| 0x7000a5ec20 | searches 0xa0-byte records keyed at +0x20, calls f_70000e3894 | I |
| 0x7000a5ef20 | parses criteria_id with stoi and builds a criteria object | C |
| 0x7000a5f0ec | tests pointer at +0x8, calls f_7000a60220, tail f_7000a600c0 | I |
| 0x7000a5f134 | returns bit from byte table at +0xa84 for index up to 0x66 | I |
| 0x7000a5f1f8 | computes element count of 0xa0-byte vector at +0x20 | I |
| 0x7000a5f214 | returns bounds-checked element x1 of 0xa0-byte array at +0x20 | I |
| 0x7000a5f244 | ostream inserter writing members, tests flag at +0x48 | C |
| 0x7000a5f2ec | ostream inserter, adjusts virtual base through vtable[-0x18] | C |
| 0x7000a5f39c | ostream inserter freeing a temporary buffer via free | C |
| 0x7000a5f44c | ostream inserter with flag +0x48, frees temporary via free | C |
| 0x7000a5f4fc | ostream inserter on virtual base, frees temporary via free | C |
| 0x7000a5f5b4 | destructor: resets vtable from +0xf38, destroys streambuf at +0x40 | C |
| 0x7000a5f610 | deleting destructor: resets vtable +0xf38, frees buffer via free | C |
| 0x7000a5f674 | raises +0x58 to +0x30 then virtual dispatch slot +0x20 | I |
| 0x7000a5f7a0 | raises +0x58 to at least +0x30, returns byte from it | I |
| 0x7000a5f7f0 | raises +0x58 bound, stores decremented pair at +0x18, returns 0 | I |
| 0x7000a5f85c | walks callback list, stores new index at +0x58 | I |
| 0x7000a5fa34 | recursively frees tree children via f_70015410b4 | I |
| 0x7000a5fa8c | rebuilds condition container: clears +0x18, calls f_700000e650 | I |
| 0x7000a60058 | recursively destroys tree nodes with f_7000a5e4f4 | I |
| 0x7000a60220 | inserts element with memmove, rebalances via f_7000a60450 | C |
| 0x7000a60450 | copies string elements with memmove and f_70000e3894 | C |
| 0x7000a605d0 | compares keys then inserts through f_7000a60700 | I |
| 0x7000a60700 | compares int at +0x1c and stores node pointer at *x2 | I |
| 0x7000a608e0 | allocates 0x1400 bytes with operator new[] and initialises 0x80 entries | C |
| 0x7000a6098c | frees buffer at +0x0 and zeroes the pair | C |
| 0x7000a609c8 | allocates 0x68-byte object, stores it at global+0xc50 | C |
| 0x7000a609fc | destroys object at global+0xc50 and clears the pointer | C |
| 0x7000a60a3c | saves argument and vector registers to stack for a large body | I |
| 0x7000a60d90 | clears a buffer with memset then calls f_7000a45844 | C |
| 0x7000a61090 | copies a block with memcpy, source chosen by compare | C |
| 0x7000a61200 | dispatches on 16-bit code at +0x10, tail f_7000a60a70 | I |
| 0x7000a61340 | allocates a buffer with operator new[] and fills it | C |
| 0x7000a61fe0 | allocates a 0x4b8-byte block with operator new[] and fills it | C |
| 0x7000a623a0 | builds stats block, logs TOTAL/MAX, frees the temporary | C |
| 0x7000a62974 | stores a string into map entry via strlen/memmove, tail f_7000a62a50 | C |
| 0x7000a62a50 | inserts entry keyed at +0x28 into hash map, calls f_7000a62c40 | I |
| 0x7000a62c40 | resolves a map entry by name then releases it | I |
| 0x7000a62d88 | deleting destructor: calls f_7000a62a50 then f_7001541118 | I |
| 0x7000a62ed8 | lazily builds the global name-hash map, returns interned entry | C |
| 0x7000a632a8 | destructor: resets vtable +0xc90, frees string at +0x20 | I |
| 0x7000a63300 | interns nested keys via f_7000a62ed8 then tail f_7001539c80 | I |
| 0x7000a63530 | parses serialized object text and feeds f_7000a638a0 | C |
| 0x7000a638a0 | finds or inserts a named map node keyed by 0x83 string hash | I |
| 0x7000a63b28 | returns this+0x10 | I |
| 0x7000a63b30 | reads a non-empty string attribute by name | I |
| 0x7000a63c90 | reads a string attribute by name using strlen | C |
| 0x7000a63e30 | reads a float attribute by name via atof | C |
| 0x7000a63f80 | reads a float attribute via atof then stores extra fields | C |
| 0x7000a64240 | reads an int attribute by name via atoi | C |
| 0x7000a643b0 | reads an int attribute by name via atoi | C |
| 0x7000a64520 | reads a long attribute by name via strtol | C |
| 0x7000a64690 | reads an attribute by name via sscanf | C |
| 0x7000a64800 | reads an int attribute by name via atoi, third variant | C |
| 0x7000a649d0 | reads an int attribute by name via atoi, fourth variant | C |
| 0x7000a64ba0 | reads an unsigned attribute by name via strtoul | C |
| 0x7000a64d90 | reads an attribute by name via sscanf into two values | C |
| 0x7000a64ef0 | writes a string attribute into the map, tail f_7000a638a0 | I |
| 0x7000a6501c | passes SSO string pointer and tail f_7000a638a0 | I |
| 0x7000a65030 | formats into a 0x40-byte buffer with snprintf then stores | C |
| 0x7000a65090 | formats with snprintf and stores a named attribute | C |
| 0x7000a650f0 | formats with snprintf and stores a named attribute | C |
| 0x7000a65150 | formats with snprintf and stores a named attribute | C |
| 0x7000a651b0 | returns data pointer of string member at +0x40 | I |
| 0x7000a651c8 | returns whether the string member at +0x58 is empty | I |
| 0x7000a651e8 | passes string member at +0x58 to f_70000e3b50 | I |
| 0x7000a65210 | parses string member +0x58 with atoi into *x19 | C |
| 0x7000a65250 | allocates a 0x70-byte map node and inserts the named key | I |
| 0x7000a65420 | registers a named object in the hash map, tail f_7000a65760 | I |
| 0x7000a65760 | copies key/value pairs into a map bucket with memmove | C |
| 0x7000a659c0 | hash lookup returning the pointer stored at entry+0x28 | I |
| 0x7000a65a70 | hash lookup returning the address of entry field +0x28 | I |
| 0x7000a65b20 | resolves string via SSO flag then runs a large body | I |
| 0x7000a65e60 | serializes an object to XML text, sanitizing strings | C |
| 0x7000a660d0 | builds the final XML document text into a buffer | I |
| 0x7000a674d0 | walks XML text, sanitizing and escaping strings | C |
| 0x7000a678ec | destructor: resets vtable +0xf70, destroys member at +0x38 | I |
| 0x7000a6794c | constructor: sets vtable +0xcb0, zeroes fields to +0xc8 | I |
| 0x7000a679ac | constructor: sets vtable +0xcd0, zeroes fields to +0xe0 | I |
| 0x7000a67a10 | constructor: sets vtable +0x840, memsets 0x1d4 bytes at +0x4c | C |
| 0x7000a67a54 | constructor: sets vtable +0x7c0, stores args at +0x10 and +0x18 | I |
| 0x7000a67a84 | constructor: sets vtable +0xcf0, zeroes members | I |
| 0x7000a67aa8 | constructor: sets vtable +0xf98 and int 0x44c at +0x8 | I |
| 0x7000a67ad8 | constructor: sets vtable +0xfa0 and 0x63 at +0x10 | I |
| 0x7000a67b28 | constructor: sets vtable +0xd50 and 0x101 at +0x28 | I |
| 0x7000a67b78 | constructor: sets vtable fields from +0xd70 and +0xd90 | I |
| 0x7000a67ba4 | constructor: sets vtable +0x550 and stores the argument at +0x10 | I |
| 0x7000a67bcc | constructor: sets vtable +0xdb0, zeroes members at +0x8..+0x30 | I |
| 0x7000a67c3c | constructor: sets vtable +0x210, zeroes members to +0x1c | I |
| 0x7000a67c60 | constructor: sets vtable +0x318 and 0x539 at +0x20 | I |
| 0x7000a67e40 | destroys stored records: frees pointers, calls f_7000a7ccf0 | I |
| 0x7000a682e4 | deleting destructor: calls f_7000a67e40 then f_7001541118 | I |
| 0x7000a68310 | releases singleton at global+0xfd0 and clears the pointer | I |
| 0x7000a68360 | calls virtual slot +0x8 on singleton at global+0xfd0 | I |
| 0x7000a6a3b0 | serializes a moment object into XML elements | C |
| 0x7000a6a790 | walks vector at +0x4b8..+0x4c0 emitting elements | I |
| 0x7000a6b6f4 | builds an XML element from strings via f_70009b69f8 | I |
| 0x7000a6b910 | fills element fields and appends child nodes | I |
| 0x7000a6bc10 | builds an array member with memmove from f_7000a80d10 | C |
| 0x7000a6bf60 | parses result object fields including USER WIN into structure | C |
| 0x7000a6c5f4 | returns whether singleton field +0x24 equals 1 | I |
| 0x7000a6c650 | returns record pointer chosen by flag bit and index | I |
| 0x7000a6c910 | indexes a 0xb8-byte array at +0x158 through pointer +0x28 | I |
| 0x7000a6cb20 | looks up an entry in the table at +0x958 | I |
| 0x7000a6cda0 | looks up an entry in the table at +0x958, alternate variant | I |
| 0x7000a6d008 | copies field +0x8 from the f_7000a6cda0 result | I |
| 0x7000a6d050 | returns the global game-state singleton, thread-guarded | C |
| 0x7000a6d4e0 | looks up a table entry at +0x958 for the current record | I |
| 0x7000a6d75c | gets the singleton then tail-calls f_7000a6d4e0 | I |
| 0x7000a6d7a0 | gets the singleton then updates its record fields | I |
| 0x7000a6d968 | destructor: resets vtable +0xf80, frees string at +0xc0 | I |
| 0x7000a6daac | destructor: resets vtable +0xf88, frees member at +0xd8 | I |
| 0x7000a6dbf0 | parses a numeric list from text with atoi into a vector | C |
| 0x7000a6e170 | parses a numeric list from text with atoi, second variant | C |
| 0x7000a6e6f0 | parses a string list into a vector via strlen and memmove | C |
| 0x7000a6ebd0 | divides the byte span at +0xf8 by 0x100 to count elements | I |
| 0x7000a6ec20 | iterates the vector at +0xe0 calling f_7000a6ed7c | I |
| 0x7000a6ed7c | tests singleton record byte +0x21 against 7 | I |
| 0x7000a6edc0 | resolves a record pointer from an index, null when x1 is 0 | I |
| 0x7000a6ef7c | returns byte +0x1f of the singleton record | I |
| 0x7000a6efb0 | returns byte +0x20 of the singleton record | I |
| 0x7000a6eff0 | iterates the criteria list, clearing entries via f_700091482c | I |
| 0x7000a6f1d0 | walks the criteria list calling f_7000a6ec20 per entry | I |
| 0x7000a6f3c0 | iterates the progress vector calling f_7000a6f6a0 | I |
| 0x7000a6f6a0 | collects matching criteria into a result vector | I |
| 0x7000a6f894 | returns the element count produced by f_7000a6f6a0 | I |
| 0x7000a6f910 | formats criteria progress into a text line via snprintf | C |
| 0x7000a6fc30 | counts 0x100-byte elements in the vector at +0xf8 | I |
| 0x7000a6fc70 | stores a 16-bit element count at +0x90a from vector +0xf8 | I |
| 0x7000a6fd10 | iterates progress entries calling f_7000a70024 | I |
| 0x7000a70024 | returns field +0xd8 of the object at global+0x698 | I |
| 0x7000a7007c | returns field +0xd8 of the singleton at global+0xfd0 | I |
| 0x7000a700b8 | returns field +0xd8 of the singleton, both levels null-checked | I |
| 0x7000a70110 | stores x1 into singleton field +0x1c | I |
| 0x7000a70134 | stores x1 into singleton field +0x28 | I |
| 0x7000a70158 | passes the singleton string at +0x140 to f_70000e3b50 | I |
| 0x7000a70404 | dispatches on byte code x2 to a 2140-op serializer body | I |
| 0x7000a7285c | reads record fields and calls UI helpers, tail f_70009fcf58 | I |
| 0x7000a72c60 | large loader that fills a game record from stored data | I |
| 0x7000a747d0 | large writer serializing a record, tail f_7001539c80 | I |
| 0x7000a75740 | builds a criteria entry from moment/mission data | I |
| 0x7000a75df0 | copies criteria fields out of a moment record | I |
| 0x7000a76130 | checks criterion fields +0x1c/+0x24 then calls f_7000a75740 | I |
| 0x7000a76200 | evaluates a moment condition against live game state | I |
| 0x7000a76500 | evaluates a related condition through the f_700184 helpers | I |
| 0x7000a766cc | returns whether f_7000a766e8 yields the value 2 | I |
| 0x7000a766e8 | reads record byte +0x34 and evaluates a condition | I |
| 0x7000a767a0 | clears the vector at +0x238 via f_7001868870 | I |
| 0x7000a76830 | evaluates a multi-part at-bat condition from game state | I |
| 0x7000a77fd0 | frees element lists then updates via f_7000a6fd10 | I |
| 0x7000a780c0 | destroys three member lists at +0x8, +0x140 and +0x158 | I |
| 0x7000a79770 | destructor: resets vtable +0xd10, frees member at +0x38 | I |
| 0x7000a797c0 | destructor: resets vtable +0xfa0, tears down members to +0xa0 | I |
| 0x7000a798c0 | iterates a list building nodes via f_7000a79a20 | I |
| 0x7000a79a20 | resets vtable +0xfa8 then copies from the table at +0x958 | I |
| 0x7000a79c80 | destructor: resets vtable +0xdb0, frees member at +0x30 | I |
| 0x7000a7b94c | computes SinglesChecksum through f_7000a68398 with flag 1 | C |
| 0x7000a7b9a0 | counts non-zero bytes in the record fields +0x8 to +0x12 | I |
| 0x7000a7ba10 | maps byte flags at +0x8/+0x9 to the values 6 or 7 | I |
| 0x7000a7bae8 | maps an index up to 8 through the byte table at +0x5be | I |
| 0x7000a7bb5c | returns whether the pointer at +0x70 is non-null | I |
| 0x7000a7bb80 | tests singleton field +0x38 equals 4 | I |
| 0x7000a7bc20 | loads the pointer at +0x8f8, builds items when null | I |
| 0x7000a7bfd0 | clears the vector range +0x8c8 to +0x8d0 | I |
| 0x7000a7c0f4 | deleting destructor: calls f_7000a6d968 then f_7001541118 | I |
| 0x7000a7c120 | deleting destructor: calls f_7000a6daac then f_7001541118 | I |
| 0x7000a7c14c | releases this through f_7001541118, deleting destructor stub | I |
| 0x7000a7c170 | destructor: resets vtable +0xf98, frees member at +0x38 | I |
| 0x7000a7c1d0 | deleting destructor: calls f_7000a797c0 then f_7001541118 | I |
| 0x7000a7c1fc | deleting destructor: calls f_7000a79a20 then f_7001541118 | I |
| 0x7000a7c228 | releases this through f_7001541118, deleting destructor stub | I |
| 0x7000a7c24c | releases this through f_7001541118, deleting destructor stub | I |
| 0x7000a7c270 | destructor: resets vtable +0xfc0, frees vector at +0x4c0 | I |
| 0x7000a7c2e4 | assigns string members from another object via memmove | C |
| 0x7000a7c5f0 | copies string vector elements, tail f_7000a7c778 | C |
| 0x7000a7c790 | fills an object member from table +0xfa8 using f_70008e5760 | I |
| 0x7000a7ca30 | recursively frees tree nodes via f_70015410b4 | I |
| 0x7000a7caf8 | recursively frees tree nodes via f_70015410b4 | I |
| 0x7000a7cb50 | recursively destroys child nodes, then f_70015410b4 | I |
| 0x7000a7cc20 | recursively destroys child nodes, then f_70015410b4 | I |
| 0x7000a7ccf0 | recursively frees left and right children then the node | I |
| 0x7000a7cdac | recursively frees both children then the node | I |
| 0x7000a7ce40 | recursively destroys node children via f_70015410b4 | I |
| 0x7000a7cf10 | recursively destroys node children via f_70015410b4 | I |
| 0x7000a7cfe0 | recursively walks a linked node loaded from +0x0 | I |
| 0x7000a7d0b0 | recursively walks a linked node loaded from +0x0 | I |
| 0x7000a7d180 | recursively walks a linked node loaded from +0x0 | I |
| 0x7000a7d248 | recurses left and right children then tail f_7000a7d420 | I |
| 0x7000a7d420 | loads vtable slot +0xf80 then copies into string and vector | I |
| 0x7000a7d980 | loads vtable slot +0xf88 then copies into string and vector | I |
| 0x7000a7df00 | reads vtable +0x840, builds strings and vectors, tail f_7000a7ea90 | I |
| 0x7000a7ea90 | recursively visits children at +0x0 and +0x8 | I |
| 0x7000a7eaf0 | builds vector and strings from +0x10, calls f_7000a7ee50 | I |
| 0x7000a7ee50 | builds strings and vector via f_70008d8c20, f_70008d8c0c | I |
| 0x7000a7f160 | copies StartingSituationData strings into vector f_7000a7c764 | I |
| 0x7000a7f570 | builds vector via f_7000a7c2d0, tail f_7000a7c778 | I |
| 0x7000a7fb44 | copies fields from x1 into x0, tail f_7000a805cc | I |

</details>
<details>
<summary>0x7000a80000 – 0x7000abffff · 567 functions</summary>

| Address | Role | Tag |
|---|---|---|
| 0x7000a805e0 | copies object pair at +0x0 into string and vector | I |
| 0x7000a80ba0 | indexes vector f_7000a80190 using divide-by-12 magic | I |
| 0x7000a80d10 | builds string and vector from pair at +0x0, tail f_7000a805cc | I |
| 0x7000a81000 | reads vtable +0x958 then fills a 0x40-byte buffer | I |
| 0x7000a811a0 | reads vtable +0x958 then fills a 0x40-byte buffer | I |
| 0x7000a81340 | reads vtable +0x958 then fills a 0x40-byte buffer | I |
| 0x7000a814e0 | reads vtable +0x958 then copies 0x80 bytes | I |
| 0x7000a816c4 | initialises object: vtable +0x4c8 at +0x0, ones at +0x8 and +0xc | I |
| 0x7000a816ec | formats hex text into buffer at +0x2b8 | C |
| 0x7000a81a60 | builds the same text at +0x2b8 plus f_70017c24a4 conversion | I |
| 0x7000a81e14 | passes 4-byte field at +0xa8c to f_70009c1850 | I |
| 0x7000a82270 | sets float -1.0 and calls f_70009c1ca8 with 8 | I |
| 0x7000a823ac | allocates 0x1518 bytes and calls f_7000a81e14 | I |
| 0x7000a82b2c | copies 0xd8 bytes from +0x120 and calls f_7000a46f28 | I |
| 0x7000a8325c | returns whether byte [0xfd8]+0x58 is non-zero | I |
| 0x7000a83284 | reads object at +0xfd8 then calls f_70009b69f8 | I |
| 0x7000a832dc | returns whether byte [0xfd8]+0x5a is non-zero | I |
| 0x7000a83304 | returns whether byte [0xfd8]+0x5c is non-zero | I |
| 0x7000a8332c | returns whether byte [0xfd8]+0x59 is non-zero | I |
| 0x7000a83354 | returns the 32-bit field [0xfd8]+0x60 | I |
| 0x7000a83380 | reads +0xfd8 object then calls f_7000a4689c and f_7000a46a08 | I |
| 0x7000a8349c | static init fills a 0x1070-byte pointer table from x1 | I |
| 0x7000a83760 | constructs object from x1+0x8, builds vector, tail f_7000a83ddc | I |
| 0x7000a83ddc | bounds-checked 32-bit read from vector at +0x60 | I |
| 0x7000a83e00 | map lookup on vector at +0x40 with static guard | I |
| 0x7000a83edc | installs vtable and tests bit 0 of byte +0xe8 | I |
| 0x7000a83fb0 | looks up entry on vector at +0x48 with guard | I |
| 0x7000a84140 | looks up entry on vector at +0x50 with guard | I |
| 0x7000a842c0 | looks up entry on vector at +0x58 with division magic | I |
| 0x7000a84408 | clamps index against 22 then tail f_70017c2740 | I |
| 0x7000a84490 | compares pointer at +0x48 with the other object's +0x50 | I |
| 0x7000a84678 | reads profile object at +0x318 then calls f_7000a84f0c | I |
| 0x7000a84950 | parses number with strtoul into profile map at +0x318 | I |
| 0x7000a849a8 | reads profile object at +0x318 and returns a field | I |
| 0x7000a84b1c | sets client_currency_wallet_purchased in UNIVERSAL_PROFILE | C |
| 0x7000a84e8c | resolves data at +0xb0 and +0x3a8, tail f_700153865c | I |
| 0x7000a84ed0 | deleting destructor: calls f_7000a84ecc then free | I |
| 0x7000a858e0 | checks pointer at +0x410 then allocates for f_7000a859dc | I |
| 0x7000a85944 | virtual call on object at +0x410, slot 1 | I |
| 0x7000a8598c | zero-initialises fields from +0x0 through +0xb8 | I |
| 0x7000a859c8 | tests that state at +0x0 is 8 through 10 | I |
| 0x7000a859dc | installs vtable +0x90, resets +0x98 and +0x48 | I |
| 0x7000a85a30 | takes lock at +0x90, walks queue, calls f_7000a85e60 | I |
| 0x7000a85d0c | resets download buffer state at +0xb0 and +0x20 | I |
| 0x7000a85e60 | walks list via f_7000a88920, compares +0x8 and +0x28 | I |
| 0x7000a85fb8 | deleting destructor: f_7000a85a30 then free | I |
| 0x7000a85fe0 | compares roster name strings then tail f_7000a8616c | I |
| 0x7000a8616c | checks roster name via memcmp and scans roster list | I |
| 0x7000a86230 | locks mutex at +0xf8, copies roster name, calls f_7000a88b10 | I |
| 0x7000a86440 | iterates vector at +0x8 calling f_7000a88e10 | I |
| 0x7000a865b4 | notifies when flag +0x98 is set and +0xa8 non-null | I |
| 0x7000a866e8 | cancels download under lock at +0xf8, calls f_7000a88b10 | I |
| 0x7000a86820 | finds content entry by name under lock at +0xf8 | I |
| 0x7000a86ffc | finds content entry by name and calls f_7000a88b10 | I |
| 0x7000a87130 | walks list at +0x20, builds strings, calls f_7000a898b0 | I |
| 0x7000a87fb4 | logs download buffer state held at +0xb8 | I |
| 0x7000a88040 | walks record container at +0x20 comparing entries | I |
| 0x7000a88164 | finds entry, tests type 8, writes a zero byte | I |
| 0x7000a8840c | reports download progress through the CNETDOWNLOAD logger | I |
| 0x7000a884ac | formats a 0x21-byte hash as hex text | C |
| 0x7000a8865c | computes hash, strcmp with name, logs result | I |
| 0x7000a888a0 | destroys tree children +0x0 and +0x8 then f_7000a865b4 | I |
| 0x7000a88920 | walks 0x60-byte record container at +0x28 | I |
| 0x7000a88b10 | searches map comparing key bytes with memcmp | I |
| 0x7000a88c20 | looks up key, rebuilds record via f_7000a8598c | I |
| 0x7000a88e10 | grows container at +0x20, memmoves, calls f_7000a893a0 | I |
| 0x7000a893a0 | iterates 0x18-byte elements from +0x10 | I |
| 0x7000a89530 | iterates 0x18-byte records starting at +0x0 | I |
| 0x7000a896d0 | walks linked list at +0x8 then calls f_7000a865b4 | I |
| 0x7000a897a0 | searches entries comparing keys with memcmp | I |
| 0x7000a898b0 | inserts into two containers of 0x38-byte records | I |
| 0x7000a89c70 | iterates 0x18-byte elements then dispatches indirectly | I |
| 0x7000a89fd0 | tests type field +0x60 against RIFF tag | C |
| 0x7000a89ff0 | copies payload when +0x60 equals the RIFF tag | C |
| 0x7000a8a054 | frees tree nodes, clears +0x688, tail f_7000df0950 | I |
| 0x7000a8a844 | zeroes eight 16-byte slots at +0x418 plus 0x30..0x70 | I |
| 0x7000a8c8a0 | parses integer text with atoi, tail f_7000aac4c4 | I |
| 0x7000a8d188 | resolves widget 0x1a and stores handle at +0x18 | I |
| 0x7000a8d1f0 | resolves widget id 0x1a, returns its pointer | I |
| 0x7000a8d21c | resolves widget id 0x19, returns its pointer | I |
| 0x7000a8d248 | resolves widget id 0x13, returns its pointer | I |
| 0x7000a8d274 | builds string then tail calls f_7000a8d418 | I |
| 0x7000a8d418 | sets up UI text and buttons via f_70004ba07c | I |
| 0x7000a8d6cc | handles decompression result and builds UI strings, 875 ops | I |
| 0x7000a8e648 | validates handle with f_7000aac4c4 then calls f_700089d4e0 | I |
| 0x7000a8e694 | locates a text input widget then sets its text | I |
| 0x7000a8e890 | resolves widget 0x19 then calls f_7000a8e694 | I |
| 0x7000a8e8e0 | fills a progress bar string via f_70008acc70 | I |
| 0x7000a8ec9c | appends string fields at +0x0 onto a basic_string | I |
| 0x7000a8ee70 | formats a number with sprintf then f_7000a8ec9c | I |
| 0x7000a8ef40 | formats time text with f_70004bb1ec %d%s | C |
| 0x7000a8f058 | loads byte flag at +0xbe8, tail f_70004aafdc | I |
| 0x7000a8f0f8 | gets text id 0x32 and calls four f_7000de helpers | I |
| 0x7000a8f180 | resolves SatValHorizontalSelector widget via f_7000aa60e4 and applies value | I |
| 0x7000a8f270 | resolves SatValHorizontalSelector widget via f_7000aa60e4 and applies value | I |
| 0x7000a8f360 | iterates entries from byte flag and calls f_70004aa610 | I |
| 0x7000a8f4b8 | formats text with snprintf and calls f_70008bf980 | I |
| 0x7000a8f700 | looks up object, compares names, resets field at +0x28 | I |
| 0x7000a8f894 | deleting destructor: f_7000a8f890 then free | I |
| 0x7000a8fd9c | reads count at +0xa0 and compares with 4 | I |
| 0x7000a90078 | installs vtable +0x2b8 and initialises a 64-bit value | I |
| 0x7000a900b4 | deleting destructor: f_7000a900b0 then free | I |
| 0x7000a90178 | reads object at +0xed8 and calls f_70009b6920 | I |
| 0x7000a90368 | opens ol_RewardPopup from object at +0x1f8 | C |
| 0x7000a90a24 | installs vtable +0x400, tail f_7000ab3610 | I |
| 0x7000a90a58 | deleting destructor: f_7000a90a54 then free | I |
| 0x7000a90b0c | installs vtable +0x468, tail f_7000ab3610 | I |
| 0x7000a90b40 | deleting destructor: f_7000a90b3c then free | I |
| 0x7000a912f4 | installs vtable +0x500, tail f_7000ab3610 | I |
| 0x7000a91328 | deleting destructor: f_7000a91324 then free | I |
| 0x7000a918d4 | installs vtable +0xb30, calls f_70009b8d60 then f_70009f0720 | I |
| 0x7000a919b0 | sends a chat message via f_70009f00e0 | C |
| 0x7000a91ddc | reads length +0x34 and buffer +0x38, calls f_700092ae20 | I |
| 0x7000a92014 | installs vtable +0xb90, calls f_70009b8d60 then f_70009f0720 | I |
| 0x7000a920d0 | sends a chat message via f_70009f00e0 on another channel | C |
| 0x7000a924fc | reads message +0x38, calls f_700092ae20 then f_70004811d4 | I |
| 0x7000a92640 | reads flag +0x59c then pitch field +0x26, defaults 2 | I |
| 0x7000a92700 | reads flag +0x59c then pitch field +0x26, defaults 2 | I |
| 0x7000a927b8 | returns signed byte +0x71 chosen by bit 1 of +0x72 | I |
| 0x7000a927cc | checks pitch type 0x1c in BASERUNNING and flag +0x72 | I |
| 0x7000a92860 | returns whether byte [0xa0]+0xa2 is non-zero | I |
| 0x7000a9296c | parses atoi value and stores it via f_70009c2b80 | I |
| 0x7000a92acc | loads DATA_ITEM_PLAYER records, 2133 ops | C |
| 0x7000a95224 | forwards object at +0x5c8 to f_70008c2508 | I |
| 0x7000a957c8 | resolves +0x5e0 vtable, zeroes +0xb0 and +0xc0, render calls | I |
| 0x7000a95950 | installs vtable +0x5e0, uses +0x628, calls f_7000a981d0 | I |
| 0x7000a95ac4 | deleting destructor: f_7000a95950 then free | I |
| 0x7000a95c58 | copies baserunning state at +0xa0 with memcpy | I |
| 0x7000a96510 | builds pitch vector and strings, calls f_7000a9776c | I |
| 0x7000a96660 | compares +0x30 with other's +0x38, stores at +0x2a0 | I |
| 0x7000a9671c | clears object at +0x2a0 via f_7000898990 | I |
| 0x7000a96738 | allocates a card object and builds it via f_7000a957c8 | I |
| 0x7000a96838 | memsets card struct at +0x474 and sets render fields | I |
| 0x7000a97640 | compares pointer +0x60 with the other object's +0x68 | I |
| 0x7000a9776c | copies ItemPlayerCard fields and stores at +0x4c0 | C |
| 0x7000a97990 | rebuilds vector via f_7000a97adc after memmove | I |
| 0x7000a981d0 | linear search in vector at +0x8 for pointer x1 | I |
| 0x7000a98450 | iterates vector at +0x0 and rebuilds via f_7000a97adc | I |
| 0x7000a986e0 | walks 0x18-byte elements calling f_7000a9776c | I |
| 0x7000a98830 | builds card row from f_7000a96510 and f_7000a989c0 | I |
| 0x7000a989c0 | iterates list at +0x10 calling f_70004811d4 | I |
| 0x7000a98ba0 | reads flag +0x5a0 then pitch field +0x26, defaults 2 | I |
| 0x7000a98c60 | reads flag +0x5a0 then pitch field +0x26, defaults 2 | I |
| 0x7000a98d18 | returns signed byte +0x71 chosen by bit 1 of +0x72 | I |
| 0x7000a98d2c | checks pitch type 0x1c in BASERUNNING via f_7000a9b9a0 | I |
| 0x7000a98dc0 | returns whether byte [0xa0]+0xa2 is non-zero | I |
| 0x7000a98f38 | parses atoi and loads DATA_ITEM_PLAYER records, 1186 ops | C |
| 0x7000a9a554 | forwards object at +0x5c8 to f_70008c2508 | I |
| 0x7000a9aa38 | resolves +0x698 vtable, zeroes fields, render calls | I |
| 0x7000a9ab84 | installs vtable +0x698, uses +0x5e8, calls f_7000a9d1f0 | I |
| 0x7000a9ac50 | deleting destructor: f_7000a9ab84 then free | I |
| 0x7000a9adb4 | copies baserunning state at +0xa0, calls f_7000a9b730 | I |
| 0x7000a9b5e0 | builds pitch vector and strings, calls f_7000a9c78c | I |
| 0x7000a9b730 | compares +0x30 with +0x38 and stores at +0x718 | I |
| 0x7000a9b7ec | resolves widget via f_7000aa60e4 then f_70007ddf00 | I |
| 0x7000a9b85c | memsets card struct at +0x474 and initialises render fields | I |
| 0x7000a9c660 | compares pointer +0x60 with the other object's +0x68 | I |
| 0x7000a9c78c | copies ItemPlayerCard_Old fields and stores at +0x4c0 | C |
| 0x7000a9c9b0 | rebuilds vector via f_7000a9cafc after memmove | I |
| 0x7000a9d1f0 | linear search in vector at +0x8 for pointer x1 | I |
| 0x7000a9d470 | iterates vector at +0x0 and rebuilds via f_7000a9cafc | I |
| 0x7000a9d700 | walks 0x18-byte elements calling f_7000a9c78c | I |
| 0x7000a9d850 | builds card row from f_7000a9b5e0 and f_7000a9d9e0 | I |
| 0x7000a9d9e0 | tails f_7001539c80 with text at +0x4d5 and code 0xe | I |
| 0x7000a9dd5c | installs vtable +0xd50, forwards object to f_70009a5c74 | I |
| 0x7000a9dd8c | deleting destructor: f_7000a9dd5c then free | I |
| 0x7000a9e498 | builds Hello text then htons and f_7000a49d68 | C |
| 0x7000a9e51c | installs vtable +0x90 and clears byte +0xc9 of +0xf08 object | I |
| 0x7000a9e540 | deleting destructor: f_7000a9e51c then free | I |
| 0x7000a9e824 | initialises object: vtable +0x28 at +0x0, zeroes +0x8..+0x20 | I |
| 0x7000a9e844 | zeroes fields +0x10..+0xa0, vtable +0x48 | I |
| 0x7000a9e888 | zeroes fields +0x10..+0x50, vtable +0x68 | I |
| 0x7000a9e8b4 | constructs three sub-objects via f_7000a9e824, f_7000a9e844, f_7000a9e888 | I |
| 0x7000a9e940 | builds storyline list object and calls f_7000a9eca0 | I |
| 0x7000a9ebf8 | installs vtable +0x588 and tests flag byte +0x40 | I |
| 0x7000a9eca0 | installs vtable +0x580 and walks list at +0x90 | I |
| 0x7000a9ee0c | installs vtable +0x38, frees list when flag +0x10 set | I |
| 0x7000a9ee5c | constructs f_7000a9e940 then registers destructor f_7001541118 | I |
| 0x7000a9ee88 | singleton accessor: allocates at +0x7e8, constructs f_7000a9e8b4 | I |
| 0x7000a9eed8 | loads NLB and JETER storyline XML via f_7000a9ef48 | C |
| 0x7000a9ef48 | parses NLB and JETER storyline XML, logs final size | C |
| 0x7000aa01a0 | returns this pointer plus 0x18 | I |
| 0x7000aa01a8 | indexes 0xa8-byte record array at +0x160 | I |
| 0x7000aa01e0 | sets index +0x8 after bounds check, tail f_7000aa0220 | I |
| 0x7000aa0220 | uses index +0x8 and calls f_7000aa0ae0 on record | I |
| 0x7000aa0320 | advances index +0x8 through the 0xa8-byte array at +0x160 | I |
| 0x7000aa03dc | sets index +0x8 clamped to +0x178 size, tail f_7000aa0220 | I |
| 0x7000aa041c | computes element pointer from +0x160 and stores LD32[x0+0x8] at +0x88 | I |
| 0x7000aa0468 | returns this pointer advanced by 0xe8 | I |
| 0x7000aa0470 | copies string via memmove and basic_string then tails f_7000aa051c | C |
| 0x7000aa051c | stores int at +0x10 and scans vector at +0xd0 | I |
| 0x7000aa05a0 | computes index by dividing vector at +0xd0 by twelve | I |
| 0x7000aa0630 | rebuilds vector at +0x10 with memmove then tails f_7000aa09a0 | C |
| 0x7000aa09a0 | installs vtable from +0x578 and destroys member list | I |
| 0x7000aa0a00 | calls base destructor f_7000a9eca0 then f_7001541118 | I |
| 0x7000aa0a2c | installs vtable from +0x588 and clears vector members | I |
| 0x7000aa0da4 | rebuilds vector at +0x10, converts object at +0x4c0, tails f_7000aa1284 | I |
| 0x7000aa1284 | walks linked list at +0x4f8 calling f_70009b8d18 and f_70009b9ed0 | I |
| 0x7000aa1398 | allocates and links list nodes via f_70009b8d18 and f_70009b9db4 | I |
| 0x7000aa1730 | returns singleton from f_70009b6a1c or fallback when lookup fails | I |
| 0x7000aa17c8 | parses first argument with atoi and logs selected server | C |
| 0x7000aa1810 | guards on object at +0xa0 then calls f_70009b7480 | I |
| 0x7000aa18cc | returns f_70009db6a4 result when singleton f_70009d5320 is non-null | I |
| 0x7000aa1948 | returns 0 only when singleton byte +0x21 is set | I |
| 0x7000aa197c | sends event 0x1b via f_70004b9754 and tests flag +0x28 | I |
| 0x7000aa19d4 | parses text with strtol and stores it at +0xb8 | C |
| 0x7000aa1a1c | branches on LD32[x0+0x150] then builds text via f_70000e3b50 | I |
| 0x7000aa1afc | assigns string at +0x138 into object+0x210 then tails f_7000aa1db4 | I |
| 0x7000aa1db4 | returns low bit of f_70009b75e0 on object at +0xa0 | I |
| 0x7000aa1ddc | advances register state object at +0x158 through f_7000aa3f90 | I |
| 0x7000aa1f58 | returns state at +0x10 after logging via f_7000aa42ac | I |
| 0x7000aa1fb4 | forwards object at +0xa0 to f_70009b760c and returns 0 | I |
| 0x7000aa1fd8 | returns zero with no observable work in its 8-byte body | I |
| 0x7000aa2b68 | returns zero | I |
| 0x7000aa2b70 | resets state object at +0x158 via f_7000aa40fc and f_7000aa429c | I |
| 0x7000aa2ba8 | assigns string argument to member string at +0xc0 | C |
| 0x7000aa2be4 | assigns string argument to member string at +0xd8 | C |
| 0x7000aa2c20 | assigns string argument to member string at +0xf0 | C |
| 0x7000aa2c5c | assigns string argument to member string at +0x108 | C |
| 0x7000aa2c98 | assigns string argument to member string at +0x120 | C |
| 0x7000aa2cd4 | assigns string argument to member string at +0x138 then tails f_7000df0950 | C |
| 0x7000aa2ed0 | zeroes fields +0x98, +0xa0, +0xa8 and installs vtable | I |
| 0x7000aa2f64 | installs vtable from +0xc0 and tests flag at +0x138 | I |
| 0x7000aa3088 | destructor: calls f_7000aa2f64 then frees this | C |
| 0x7000aa3444 | compares field +0x18 with argument then allocates via operator new | C |
| 0x7000aa3b08 | compares field +0x18 then dispatches a vtable call | I |
| 0x7000aa3c14 | stores int at +0x8, zeroes +0xc/+0x18/+0x30, tails f_700153865c | I |
| 0x7000aa3c60 | installs vtable from +0x610 then tails f_7000aa3c74 | I |
| 0x7000aa3c74 | frees buffer at +0x38 and clears pointer at +0x30 | I |
| 0x7000aa3d08 | destructor calling f_7000aa3c60 then f_7001541118 | I |
| 0x7000aa40fc | calls f_7000aa4120 then tails register-state reset f_7000aa41d0 | I |
| 0x7000aa429c | releases object at +0x18 via tail f_7001536304 | I |
| 0x7000aa45e0 | returns true when bytes at +0xb0 and +0xb6 are both set | I |
| 0x7000aa45f8 | fires event 0xe through f_70004b9754 and f_70008e4580 | I |
| 0x7000aa4644 | assigns optional string argument to member string at +0xb8 | C |
| 0x7000aa4688 | assigns optional string argument to member string at +0xd0 | C |
| 0x7000aa46cc | assigns optional string argument to member string at +0xe8 | C |
| 0x7000aa476c | parses decimal argument text with strtol base 10 | C |
| 0x7000aa47b0 | parses decimal argument text with strtol and applies it | C |
| 0x7000aa4bc8 | zeroes fields +0x98..+0xe8 and installs vtable from +0x7b8 | I |
| 0x7000aa4c18 | releases member at +0x98 and installs vtable from +0x180 | I |
| 0x7000aa4d18 | destructor calling f_7000aa4c18 then frees this | C |
| 0x7000aa553c | installs vtable from +0x900 on this object | I |
| 0x7000aa5570 | destructor calling f_7000aa556c then frees this | C |
| 0x7000aa55d0 | looks up entry in map at +0xa38 and compares names with strcmp | C |
| 0x7000aa56c0 | clears output then fetches object at +0x250 and its field +0x140 | I |
| 0x7000aa56fc | zero-initialises fields +0x10 through +0x140 and installs vtable | I |
| 0x7000aa577c | installs vtable from +0x258 and frees member at +0x140 | I |
| 0x7000aa5f94 | compares selector with 0x181 and 0x16a then tails vtable+0x78 | I |
| 0x7000aa5fd0 | vtable slot 11: calls vtable+0x1a0 then vtable+0x1a8 and frees | I |
| 0x7000aa60e4 | writes object found at +0xa38 into out pointer and reports present | I |
| 0x7000aa6114 | same +0xa38 lookup, writes object into out pointer | I |
| 0x7000aa6144 | copies name of object at +0x250/+0x140 via f_7000aac590 | I |
| 0x7000aa61c8 | validates byte value 0x1b and writes object to out param | I |
| 0x7000aa6214 | reports field +0x110 of entry in map at +0xa38 | I |
| 0x7000aa6248 | forwards virtual call to object at +0xa38/+0x140 slot +0x1c0 | I |
| 0x7000aa62a0 | returns 1 and calls f_70011f7040 when f_7000592b30 is true | I |
| 0x7000aa62d4 | tails f_70011f7090 when f_7000592b30 reports true | I |
| 0x7000aa6300 | reads counter at +0xf90 and tails f_70011f7090 | I |
| 0x7000aa634c | returns field +0x8 of entry in map at +0xa38 | I |
| 0x7000aa6380 | tests whether field at +0x124 with bit 0 cleared equals 2 | I |
| 0x7000aa6394 | initialises per-thread object via nn::os::GetCurrentThread | C |
| 0x7000aa658c | stores flag byte at +0x11b when the value changes | I |
| 0x7000aa65a4 | clears out param and fetches object at +0x250 field +0x140 | I |
| 0x7000aa661c | builds object via f_70018a38a0 then compares with f_7001c1fb40 | I |
| 0x7000aa69d0 | requests input 0x16 state 4 and creates object via operator new | C |
| 0x7000aa6b64 | returns name at +0xa38/+0x140 through f_7000aac4c4 | I |
| 0x7000aa6ba0 | resets buffer at +0x108 to 0xff and rebuilds entries | I |
| 0x7000aa6ea8 | reads state at +0xcd0 then calls f_70008a2700 and f_7000894c2c | I |
| 0x7000aa6ff4 | copies field at +0xa48 to out param then tails f_7000aa7040 | I |
| 0x7000aa7040 | forwards this+0xa50 to f_7000df0950 with vtable+0x2c0 | I |
| 0x7000aa7058 | installs vtable from +0xb78 then tails f_700048a4fc | I |
| 0x7000aa708c | destructor calling f_7000aa7088 then frees this | C |
| 0x7000aa70cc | formats label text via f_700048a500 and stores at sp+0x1c | I |
| 0x7000aa71ac | installs vtable from +0xbb8 and zeroes +0x8 and +0xc | I |
| 0x7000aa71cc | prints allocation table via f_70003e2c90 then tails f_70003e4ff0 | I |
| 0x7000aa7430 | stores clamped byte from +0x108 into object at +0x9d0 | I |
| 0x7000aa7658 | handles command 0x24 then dispatches vtable+0x70 | I |
| 0x7000aa7a10 | checks index against 8 then dispatches vtable+0x78 | I |
| 0x7000aa7a88 | vtable slot 3: reads flag +0x8 and frees via f_70003eced8 | I |
| 0x7000aa7cd8 | vtable slot 5: forwards through vtable+0x20 then vtable+0x80 | I |
| 0x7000aa8304 | checks flag at +0x30 then calls f_70003d33e0 and f_70003d33a0 | I |
| 0x7000aa8358 | switches on argument 0xb and clears pointer at +0x2b8 | I |
| 0x7000aa8c00 | forwards to f_7000aabae4 which resolves the _BKG resource | I |
| 0x7000aa8c30 | compares LD32[[+0x358]] with argument and calls f_70008b84b0 or f_70008b8530 | I |
| 0x7000aa8d04 | reads byte at +0xa5 and returns it plus one | I |
| 0x7000aa8e18 | parses float argument with atof for parameter index | C |
| 0x7000aa90f4 | parses int with atoi and calls f_70005e6b40 | C |
| 0x7000aa9140 | builds object via f_70018a38a0 and f_700089dea0, stores boolean result | I |
| 0x7000aa9358 | clears fields at +0x3b0 and +0x3b8 | I |
| 0x7000aa93f8 | parses movie argument and calls f_7000892ae0 for CROSS Movies | C |
| 0x7000aa94f0 | builds object via f_70018a38a0 then calls f_70008936a0 | I |
| 0x7000aa9590 | parses movie id and starts playback via f_7000892ae0 | C |
| 0x7000aa9a6c | builds UI element id 0xc4 from object at +0x680 | I |
| 0x7000aa9b30 | stores atoi result into field at +0xae8 | C |
| 0x7000aa9b70 | returns constant 10000 | I |
| 0x7000aa9b80 | measures distance between pointers at +0x178 of f_70009b6a1c object | I |
| 0x7000aa9c34 | parses int, adds one and calls f_70008dc780 | C |
| 0x7000aa9c98 | toggles via byte at +0x418 of object from f_70008dc780 | I |
| 0x7000aa9de4 | passes string argument to f_7000a319b0 on the UI object | I |
| 0x7000aa9e30 | handles text argument then tails f_7000aaa504 | I |
| 0x7000aaa504 | parses int and applies it twice via f_7001340450 | C |
| 0x7000aaa540 | sets controller style set from atoi argument | C |
| 0x7000aaa574 | returns bit 4 of byte at [[+0xf28]+1] when +0xf30 set | I |
| 0x7000aaa5a8 | handles string argument via f_700089fcf0 on the UI object | I |
| 0x7000aaad4c | calls f_70004ba0b4 when flag at +0x290 is set | I |
| 0x7000aaad7c | calls f_70004ba0f0 then returns 0 | I |
| 0x7000aaad94 | parses int and applies it via f_70004ba12c and f_70007a4c40 | C |
| 0x7000aaae34 | parses int and applies it via f_70004ba284 and f_70004ba15c | C |
| 0x7000aaafc0 | reads string argument via f_70004ba12c and sets f_70004ba62c | I |
| 0x7000aab050 | reads string argument via f_70004ba12c and sets f_70004ba62c | I |
| 0x7000aab0e0 | reads string argument via f_70004ba12c and sets f_70004ba62c | I |
| 0x7000aab170 | parses int and applies it via f_70007a62d0 | C |
| 0x7000aab364 | builds handler via f_70018a38a0 and applies an integer parameter | C |
| 0x7000aab598 | clears byte behind pointer at +0xa8 and returns 0 | I |
| 0x7000aab5ac | clears global flag at +0x1168 of the f_70008e0510 object | I |
| 0x7000aab5e4 | sets global flag at +0x1168 of the f_70008e0510 object | I |
| 0x7000aab660 | loads stats after checking state at +0x290 via f_700076cb20 | I |
| 0x7000aab6d0 | copies text with strncpy then calls f_7000aa9590 | C |
| 0x7000aab81c | zeroes four quadwords at +0x500 then calls f_7000aa969c | I |
| 0x7000aab870 | allocates new node for list at +0x520 and calls f_7000aa8c30 | C |
| 0x7000aaba34 | zeroes four quadwords at +0x3a8 and +0x3b0 | I |
| 0x7000aabab4 | copies pointer field at +0xe40 into out param | I |
| 0x7000aac080 | resizes string with strlen and memmove | C |
| 0x7000aac174 | clears out param then dispatches a virtual call on new object | I |
| 0x7000aac22c | checks flag at +0xde8 then builds object with id 0x1b | I |
| 0x7000aac2d8 | compares +0x508 byte with +0x510 dword then calls f_7000892620 | I |
| 0x7000aac384 | compares +0x508 byte with +0x510 dword then calls f_7000892ae0 | I |
| 0x7000aac44c | allocates object with operator new and stores it at +0x200 | C |
| 0x7000aac494 | frees object at +0x200 and clears the pointer | C |
| 0x7000aac4f8 | returns first element of the list at +0x200 | I |
| 0x7000aac52c | returns field +0x10 of the object stored at +0x200 | I |
| 0x7000aac560 | reports whether object at +0x200 exists | I |
| 0x7000aac590 | copies string into buffer at +0x550 with strncpy | C |
| 0x7000aac620 | iterates string at +0x550 with virtual calls and strncpy | C |
| 0x7000aac7d0 | looks up name via f_7000aaf7a8 and returns index plus one | I |
| 0x7000aac850 | resolves entry with f_70008bb110 then looks it up via f_7000aaf7a8 | I |
| 0x7000aac910 | builds entry via f_70008bb200 and f_70008bb940 | I |
| 0x7000aac9e4 | calls f_7000aafd50 with mode 1 | I |
| 0x7000aaca08 | calls f_7000aafd50 with mode 2 | I |
| 0x7000aacb94 | parses int from text then dispatches a virtual call | C |
| 0x7000aacfec | resolves entry via f_70008bb110 then calls f_7000aaf9c0 | I |
| 0x7000aad048 | resolves entry via f_70008bb110 then dispatches vtable+0x98 | I |
| 0x7000aad0e0 | parses int and applies it via f_70008a6ea4 and f_70007d4d00 | C |
| 0x7000aad1d0 | builds UI object id 0x1a via f_700089a3dc and f_70007d4ca4 | I |
| 0x7000aad430 | queries f_7000725020 then calls f_7001825c20 and f_700072d0b0 | I |
| 0x7000aad4a4 | reads word at +0x150c and returns 2 | I |
| 0x7000aad560 | forwards to f_7000aafb00 which handles PLAYER_INFO | I |
| 0x7000aad578 | queries state 0x13 and returns 2 for PlayerCard | I |
| 0x7000aad5e4 | calls f_70004102c0 then returns 0 | I |
| 0x7000aad608 | checks flag at +0x390 then calls f_7000aafb00 | I |
| 0x7000aad650 | tails into f_7000aad670 from a 16-byte entry stub | I |
| 0x7000aadca0 | large vtable slot 9 update run through f_70009b69f8 and f_70008dc780 | I |
| 0x7000aae6a8 | zeroes struct at +0x98 with memset and installs vtable from +0x5e0 | C |
| 0x7000aae764 | installs vtable from +0xf68 then tails f_70007e10f0 | I |
| 0x7000aae77c | rebuilds list at +0x368 via f_70008b84b0 and f_70008a1ae0 | I |
| 0x7000aae9e4 | sets byte at +0x1518 and refreshes via f_7000ab0188 | I |
| 0x7000aaeae4 | calls f_7000899ae4 with -1.0f on object at +0x370 | I |
| 0x7000aaeb1c | parses unsigned with strtoul and stores at +0x151c | C |
| 0x7000aaeb6c | updates list at +0x368 via f_70008a1be0 | I |
| 0x7000aaec30 | returns non-null pointer stored at +0x5b0 | I |
| 0x7000aaec58 | stores index into +0x618 of the object fetched from +0xb8 | I |
| 0x7000aaecb4 | stores index into +0x618 of the object fetched from +0xb8 | I |
| 0x7000aaed10 | calls f_7000898620 when list at +0x370 has rows | I |
| 0x7000aaed3c | sets byte at +0x1518 on the object at +0x368 | I |
| 0x7000aaed9c | clears byte at +0x1518 on the object at +0x368 | I |
| 0x7000aaedf8 | tests byte at +0x1518 of the object at +0x368 | I |
| 0x7000aaee24 | stores flag at +0x378 then dispatches vtable+0x78 | I |
| 0x7000aaeea4 | returns table entry at +0x2f0 indexed by argument minus 13 | I |
| 0x7000aaef24 | writes argument into table at +0x2f0 when index is 12 or less | I |
| 0x7000aaef9c | takes maximum of pair at +0x324 and clears the field | I |
| 0x7000aaf1b8 | tails f_7000aaf1f0 on object at +0x5b0 else returns 2 | I |
| 0x7000aaf1f0 | large UI update driving f_700089a3dc with id 0x1a, returns 0xb | I |
| 0x7000aaf9c0 | stores id at +0x1508, resets +0x150c, calls f_700072b334 | I |
| 0x7000aafd50 | resolves entry with f_70008bb110 and f_70008bb4d0, applies f_70008bb200 | I |
| 0x7000ab012c | allocates node with operator new and stores it at +0x668 | C |
| 0x7000ab0188 | reports object at +0xa28 into the out param | I |
| 0x7000ab01ac | destroys object at +0xa28 and frees it | C |
| 0x7000ab0574 | guards on +0x328/+0x32c, stores +0x354, clears +0x35b | I |
| 0x7000ab05c8 | formats with snprintf and zeroes fields +0x288 through +0x300 | C |
| 0x7000ab0684 | atoi's option, stores boolean at +0x35a, tails f_7000df0950 | C |
| 0x7000ab1070 | constructs help view (vtable +0xd48), tails f_70005e6830 | C |
| 0x7000ab11c0 | copies LD32[x1] into global's +0x35c and +0x360 | I |
| 0x7000ab11f0 | stores x10 and LD32[x1] at +0x35c/+0x360 | I |
| 0x7000ab1214 | slot 0 constructor: vtable +0x6e8, calls f_70004dcfc0 | I |
| 0x7000ab1294 | stores buffer +0x308/+0x320 then memsets via f_700089c720 | I |
| 0x7000ab1454 | clamps +0x328, updates flags +0x334/+0x338/+0x358 | I |
| 0x7000ab1524 | returns sub-object at +0x168 after f_70009e3144 null check | I |
| 0x7000ab15f0 | reads flag +0x358, returns +0x354 or global +0x6c8 | I |
| 0x7000ab169c | updates float +0x320, tails f_7000887d88 with 4 | I |
| 0x7000ab1b14 | stores x2 at +0x344 when flag +0x348 set | I |
| 0x7000ab1e8c | virtual slot 12 entry calling f_7000df0dd4 and f_7000ab1524 | I |
| 0x7000ab258c | links x19 into list at global+0x730/+0x738 | I |
| 0x7000ab2610 | stores 2 or 3 at +0x98, returns 0 | I |
| 0x7000ab2630 | increments counter +0xa0, tail f_70007e10f0 | I |
| 0x7000ab264c | branches on state +0x98 (1, 2, 3), calls f_70009d5320 | I |
| 0x7000ab2808 | atoi's x3[0], passes number to f_7000aa60e4 | C |
| 0x7000ab285c | calls f_70007ae5bc then returns 0 | I |
| 0x7000ab2874 | compares f_7001824b74(0x13) byte with 4 | I |
| 0x7000ab289c | queries f_7001824b74(0x13) twice, returns 0 | I |
| 0x7000ab28e0 | tests f_7001824b74(0x13) byte against 3 | I |
| 0x7000ab2908 | returns 1 or 2 from f_70018260f0 low bit | I |
| 0x7000ab2928 | returns 1 or 2 from f_7001824b74(0x13) zero test | I |
| 0x7000ab294c | calls f_700076c060 and returns its low bit | I |
| 0x7000ab29e0 | empty stub returning 0 | H |
| 0x7000ab29e8 | zeros stack slot, calls f_700088fec0 then f_7000c9e044 | I |
| 0x7000ab2af0 | guards on byte at global+0xed8, calls f_7000de7ca8 | I |
| 0x7000ab2bb8 | reads and clears byte flag at +0x1f4 | I |
| 0x7000ab2d64 | tests field +0x48 for zero | I |
| 0x7000ab2d7c | gets object via f_70008898c4 and adds 0x7e90 | I |
| 0x7000ab2ddc | clears +0x9c, calls f_70008a78ac, sets flag on success | I |
| 0x7000ab2e70 | compares two globals' bytes, tails f_7000ab264c | I |
| 0x7000ab2ed8 | calls f_7000c9e044(0xb,0) then tails f_7000ab264c | I |
| 0x7000ab2fb8 | calls f_70004ba010(2), f_7000c9e044(0xc,0), tails f_7000ab264c | I |
| 0x7000ab2ff8 | formats text with sprintf then tails f_7000ab264c | C |
| 0x7000ab3104 | clears counter +0xa0 then calls f_70008a78ac | I |
| 0x7000ab3194 | compares global+0xc0 with 1 after f_70008dc780 | I |
| 0x7000ab3210 | tests +0x18c of object at global+0xa98 | I |
| 0x7000ab3270 | reads global+0xa98 object and compares +0x18c | I |
| 0x7000ab32e8 | same +0xa98/+0x18c test, calls f_70008dc780 | I |
| 0x7000ab3358 | tests global+0xa98 object's +0x18c field | I |
| 0x7000ab339c | shows connected profile via f_7000ab1dac after f_7000ab0188 | C |
| 0x7000ab33d0 | hides connected profile via f_7000ab1dc8 after f_7000ab0188 | C |
| 0x7000ab35e0 | stores vtable pointer global+0x3a8+0x10 into object | I |
| 0x7000ab361c | checks f_70007695f8 then queries f_7001824b74 and f_70018260f0 | I |
| 0x7000ab37c0 | computes 3 minus f_7001824b74(0x1c) | I |
| 0x7000ab3978 | returns 3 when f_70018260f0 bit set, else option value | I |
| 0x7000ab39e8 | returns 2 when f_70018199e4 returns false | I |
| 0x7000ab3a08 | tests f_7001824b74(0x25) byte for nonzero | I |
| 0x7000ab3a38 | atoi's option string x3[0], calls f_70006ef4a0 | C |
| 0x7000ab3bc0 | toggles byte flag at global+0x78 | I |
| 0x7000ab3bdc | returns low bit of f_7000432d3c | I |
| 0x7000ab3d1c | virtual slot 7 handler calling f_7000df0e34 then f_7000ab3fd0 | I |
| 0x7000ab3fd0 | builds option text calling f_70018263f8 in a loop | I |
| 0x7000ab40f4 | sorts a 4-byte element array with qsort | C |
| 0x7000ab41fc | reads list at +0x728 and calls f_700076bc80 | I |
| 0x7000ab44b4 | stores bytes at global+0xfb0 and +0x1d | I |
| 0x7000ab463c | reads two bytes at +0x728, tails f_700076ca50(0x1d) | I |
| 0x7000ab47c0 | guards on +0xc0, tails f_700065fa4c with byte +0x578 | I |
| 0x7000ab4800 | atoi's argument then calls f_700088e520 and f_700065efb0 | C |
| 0x7000ab4950 | parses option with atoi, calls f_700076ca50 | C |
| 0x7000ab4b40 | guards on +0xc0 then calls f_700065fa4c | I |
| 0x7000ab4b84 | zeros stack slot and returns f_700065ec00 low bit | I |
| 0x7000ab4bac | atoi's x3[0] then calls f_700065fad0 | C |
| 0x7000ab4c68 | writes 16-bit 0xffff at sp+0x1c, calls f_70008bbb90 | I |
| 0x7000ab4cbc | forwards byte from f_700076bc80 to f_700065fa4c | I |
| 0x7000ab4ce0 | allocates node with operator new into list +0x560 | C |
| 0x7000ab4d3c | gets pointer at global+0xd8 into out-parameter | I |
| 0x7000ab4d60 | drops refcount +0x8, frees object at global+0xd8 | C |
| 0x7000ab4dbc | walks list at +0x20 matching atoi'd value | C |
| 0x7000ab4ef0 | node constructor: refcount 1 at +0x8, clears +0x18 | I |
| 0x7000ab5340 | lazy singleton init guarded by __cxa_guard_acquire | C |
| 0x7000ab5840 | allocates 0x10 bytes and strcpy's a name | C |
| 0x7000ab597c | copies a string, builds request with float 10.0 | C |
| 0x7000ab5a2c | slot 30: strcpy then CreatePlayer request | C |
| 0x7000ab5c9c | slot 15: copies jukebox song name, builds request | C |
| 0x7000ab5ec0 | slot 17: builds FrameRateSummary request | C |
| 0x7000ab6514 | calls SetView on object at +0x18 | C |
| 0x7000ab6960 | large init: memset then f_70017651d0 and f_7000ab6ff0 | C |
| 0x7000ab6df4 | slot 44: virtual call via vtable+0x20, GraphicsContext TLS | C |
| 0x7000ab6f80 | slot 1 destructor: installs vtable, calls f_70003af07c and free | C |
| 0x7000ab6ff0 | builds model data via f_7001356190 then f_700138603c | I |
| 0x7000ab7254 | constructs FEPlayByPlay view, vtable from +0x7c0 | C |
| 0x7000ab7530 | calls f_70003e5c44 then tails f_70003d4c90 | I |
| 0x7000ab7668 | tails f_70003d94e0 with object at x2+0x18 | I |
| 0x7000ab7738 | compares LD32[x1] with 5, calls f_7000dcfcd4 | I |
| 0x7000ab7858 | copies two words from x1 into +0x308/+0x30c | I |
| 0x7000ab7af0 | reads flag +0x21 then loads dword from +0xcd0 | I |
| 0x7000ab7bb0 | builds event 0xce and calls f_70003d556c | I |
| 0x7000ab7d00 | builds event 0x105 and calls f_70003d556c | I |
| 0x7000ab80e8 | memsets 0x2e4 bytes to 0xff, stores 0x11c at +0x2e0 | C |
| 0x7000ab8124 | fade state machine testing table bit, logs f_70003df4b8 | C |
| 0x7000ab82e8 | allocates node with operator new into list +0x958 | C |
| 0x7000ab8344 | reads pointer at global+0x168 into out-parameter | I |
| 0x7000ab8368 | releases object at global+0x168 with free | C |
| 0x7000ab83c4 | larger update reading +0x20 object, calls f_700089de28 | I |
| 0x7000ab8754 | zeroes fields +0x144/+0x328/+0x36c with x8 | I |
| 0x7000ab8794 | sets byte +0x1c on f_70006cda04 object, calls f_7001386044 | I |
| 0x7000ab87f4 | clears byte +0x1c, calls f_7001386058 | I |
| 0x7000ab8840 | stores +0x20/+0x1c then calls f_7000462570 | C |
| 0x7000ab8884 | copies +0x114 into +0x110 and returns 0 | I |
| 0x7000ab88ac | compares +0x110 with +0x114, returns ordering | I |
| 0x7000ab88cc | atoi's x3[0] and compares with 0xff | C |
| 0x7000ab8930 | clamps +0x2dc+1 to 4 and reads table +0x308 | I |
| 0x7000ab894c | clamps +0x300+1 to 3 and reads +0x304 | I |
| 0x7000ab8968 | atoi's x3[0], then compares +0x344 | C |
| 0x7000ab89dc | atoi's x3[0] and compares with 8 | C |
| 0x7000ab8a38 | atoi's x3[0] then reads bytes at +0x138/+0x128 | C |
| 0x7000ab8ab4 | atoi's x3[0] then long dispatch over many fields | C |
| 0x7000ab95bc | constructor: memset at +0x104, refcount 1, tails f_700089d4e0 | C |
| 0x7000ab9770 | tests whether +0x20 object 0x218/0x220 differ | I |
| 0x7000ab9794 | compares +0x218/+0x220 then calls f_70006cda04 | I |
| 0x7000ab9840 | compares +0x218/+0x220 then tails f_7000899ae4 | I |
| 0x7000ab9870 | bounds x1 by 0x18 then tails f_700089dba8 | I |
| 0x7000ab9960 | clamps float +0x108 and stores +0x120/+0x124 | I |
| 0x7000ab9a3c | bounds x1 to 8 and stores x2 in table +0x348 | I |
| 0x7000ab9a50 | stores at +0x36c then copies 0x100 bytes to +0x410 | I |
| 0x7000ab9a94 | maps bits 12..15, stores value at +0x13c | I |
| 0x7000ab9b20 | bounds x1 to 1 and stores x2 at +0x144 | I |
| 0x7000ab9b34 | maps bits 12..15 into a value stored at +0x14c | I |
| 0x7000ab9bc8 | maps bits 12..15, stores at +0x2e0 for index <= 7 | I |
| 0x7000ab9c54 | clamps x1 to 8 and stores it at +0x308 | I |
| 0x7000ab9c6c | stores x2 at +0x300 and clamps x1 to 7 | I |
| 0x7000ab9c88 | bounds x1 to 6 and stores x2 at table +0x30c | I |
| 0x7000ab9c9c | stores into table +0x328 and keeps index at +0x344 | I |
| 0x7000ab9cb8 | bounds x1 to 7 and stores x2 at +0x390 | I |
| 0x7000ab9ccc | sets bit 0x40000 in object from table +0x28 | I |
| 0x7000ab9d4c | for index below 0x19 calls f_700089e010 on entry +0x28 | I |
| 0x7000ab9dfc | sets flag 0x40000 on table entry +0x28 | I |
| 0x7000ab9e5c | sets flag 0x40000 on entry +0x28 for index <= 0x18 | I |
| 0x7000ab9ed4 | writes 1 and 0 to out-parameter for entry +0x28 | I |
| 0x7000ab9f14 | clears out-parameter then dispatches through vtable | I |
| 0x7000aba074 | clears slot, checks list +0x6f0, tails f_7000df0950 | I |
| 0x7000aba1c4 | calls f_7000ab35e0, clears +0x6f0, tails f_7000ab3610 | I |
| 0x7000aba204 | destructor: calls f_7000aba200 then free | C |
| 0x7000aba228 | allocs and rebuilds object list at +0xc0 | C |
| 0x7000aba2bc | reads list at +0xc0, calls f_7000469098, clears entry | I |
| 0x7000aba390 | disables two flags via f_7001824c18(0x4b/0x4a, 0) | I |
| 0x7000aba500 | builds record via f_7000aba9f0, tails f_7000df0950 | I |
| 0x7000aba840 | sets vtable from global+0xb80 and clears +0x98 | I |
| 0x7000aba9f0 | obtains object via f_70008898c4 then calls f_7000889b88 | I |
| 0x7000ababd8 | destructor: calls f_70007e10f0 then free | C |
| 0x7000abae24 | tests +0xa0 counter against 7 | I |
| 0x7000abb18c | initialiser: vtable from +0xc48, zeroes +0x98/+0x9d | I |
| 0x7000abb1c8 | destructor: calls f_7000abb1c4 then free | C |
| 0x7000abb464 | walks container at global+0x670, calls f_7000889b88 | I |
| 0x7000abbd14 | large builder calling f_70008dc780, tails f_7000abc474 | I |
| 0x7000abc474 | sets vtable from global+0xdd8 and returns | I |
| 0x7000abc4a8 | destructor: calls f_7000abc4a4 then free | C |
| 0x7000abc628 | gets object at +0xed8, calls f_70009b6920 | I |
| 0x7000abc81c | iterates container at global+0x8a8 | I |
| 0x7000abcee0 | Diamond Dynasty setup calling f_7000a8a870 and f_7000df0c00 | C |
| 0x7000abd38c | appends text: strlen plus memmove into buffer | C |
| 0x7000abd65c | searches or appends string with strlen, calls f_7000c9e16c | C |
| 0x7000abd84c | empty stub returning 0 | H |
| 0x7000abd854 | resets +0x135, sets +0x132, calls f_7000692524 | I |
| 0x7000abd988 | clears +0x135 then calls f_7000692524 and f_7000699b8c | I |
| 0x7000abdb00 | clears +0x135, calls f_7000692524, then f_70006b3748 | I |
| 0x7000abdc30 | checks list at +0x7e8 then calls f_7000abdb00 | I |
| 0x7000abdcd4 | checks list at +0x7e8, calls f_7000abdb00 and f_700069b550 | I |
| 0x7000abdd7c | checks list at +0x7e8, calls f_7000abdb00 and f_7000ac87a0 | I |
| 0x7000abde20 | clears +0x132/+0x135 on object from list +0x7e8 | I |
| 0x7000abdf44 | clears +0x132/+0x135, calls f_7000692524 | I |
| 0x7000abe068 | clears +0x132/+0x135 then calls f_7000699b8c | I |
| 0x7000abe18c | large sequence: f_7000692524 then f_700181b000 | I |
| 0x7000abe44c | calls f_7000abe18c then sets bit 0x10000000 at +0xd68 | I |
| 0x7000abe4b4 | clears +0x132, atoi's x3[0], calls f_7000abdb00 | C |
| 0x7000abe53c | calls f_7001824c18(5,0x46) then long update sequence | I |
| 0x7000abe940 | guards on +0x2b8 then calls f_70008b84b0 and f_70018443e8 | I |
| 0x7000abea50 | parses x3[0] with strtoul | C |
| 0x7000abea8c | atoi's option then calls f_700069da08 and f_700069f444 | C |
| 0x7000abeb90 | loops over count +0x138 calling f_700069d730 | I |
| 0x7000abec3c | atoi's option then calls f_700069b4e0 and f_700069b320 | C |
| 0x7000abed5c | calls f_7000692524 then f_700069d0d0, returns 1 | I |
| 0x7000abedd8 | tests +0x9b flag then calls f_700069b2e0 | I |
| 0x7000abef10 | clears 16-bit slot, calls f_70008bb110 then f_700069d644 | I |
| 0x7000abefe0 | large option-list builder using f_700069b318, f_700069b2b4 | I |
| 0x7000abf470 | calls f_7000692524 then f_7000aa60e4 | I |
| 0x7000abf620 | guards +0xdf4, builds PLR_FE area via f_7000ac8ed0 | C |
| 0x7000abf93c | builds a menu list, compares result with 0xe | I |
| 0x7000abfc3c | zeroes +0xf0/+0xf8 and stores +0x98 at +0x100 | I |
| 0x7000abfca0 | sets flags +0x9a/+0xfc from two globals | I |
| 0x7000abfcf0 | guarded by +0x9b, calls f_7000ac8c08 then sets +0x9b | I |
| 0x7000abfdcc | atoi's option, compares +0x284 with 0x225 | C |
| 0x7000abfe34 | calls f_7000ac62c0 then indexes table +0xa08 | I |
| 0x7000abfee8 | calls f_7000ac62c0, reads +0xa08 count, compares with 1 | I |
| 0x7000abffb0 | large handler: f_7000ac62c0 then flags 0x5f50000 | I |

</details>
<details>
<summary>0x7000ac0000 – 0x7000afffff · 375 functions</summary>

| Address | Role | Tag |
|---|---|---|
| 0x7000ac04d0 | walks list at +0xd80 with f_7000ac62c0 | I |
| 0x7000ac0aa0 | builds PLR_FE card entry via f_7000ac8ed0 | C |
| 0x7000ac0f74 | gets list +0x9b0 head and calls f_7000aa8304 | I |
| 0x7000ac1014 | reads 16-bit selection then calls f_7000ac6e10 | I |
| 0x7000ac1330 | calls f_7000692524 then f_7000ac1014 over +0xa08 list | I |
| 0x7000ac1530 | reads selection then calls f_7000aa8358 and f_70018bb1e0 | I |
| 0x7000ac16ac | atoi's option then calls f_7000acad8c ClosePopup | C |
| 0x7000ac171c | increments counter +0x80 while object +0x120 exists | I |
| 0x7000ac175c | empty stub returning 0 | H |
| 0x7000ac1764 | empty stub returning 0 | H |
| 0x7000ac1780 | resets +0x1f9/+0x1f4 and rebuilds list at +0x15c | I |
| 0x7000ac1934 | clears 16-bit slot then calls f_7000692524 | I |
| 0x7000ac19cc | guarded rebuild via f_7000ac1780 when +0x1f8 set | I |
| 0x7000ac1a00 | checks flags +0x1f8/+0x1f9 and state +0x158==2 | I |
| 0x7000ac1bf8 | queries f_7000692524 then calls f_700069b2c8 with 0x4000 | I |
| 0x7000ac1c4c | reads +0xee0 handle, calls f_700088fec0, returns byte +0xe0 | I |
| 0x7000ac1ce4 | maps state at +0xf4c to 3 or 4, calls f_7000abd38c | I |
| 0x7000ac1df8 | atoi x3 argument, clamps result to 0xff | I |
| 0x7000ac1e3c | checks f_7000692524 and byte +0x9b, calls f_700069b2e0 | I |
| 0x7000ac1eb8 | checks f_7000692524 then calls f_70006a9d44 | I |
| 0x7000ac1ef4 | converts x3 string with atoi and decrements it | I |
| 0x7000ac1fa8 | reads +0x540 field of object returned by f_70008dc780 | I |
| 0x7000ac2094 | reads flags +0xf48 and +0x7e8, clears +0x126c | I |
| 0x7000ac2264 | formats timestamp via snprintf and copies with strncpy | C |
| 0x7000ac2da0 | initialises object at +0x1058, writes three bytes at +0x1fc | I |
| 0x7000ac322c | destructor: stores vtable, releases +0xe20, frees | I |
| 0x7000ac32c0 | destructor: calls f_7000ac322c then frees this | I |
| 0x7000ac38d8 | calls f_700181a6fc with 0xd06 then f_7001824b74(0x13) | I |
| 0x7000ac3a40 | clears flag +0xf48 after call f_70013f36d0 | I |
| 0x7000ac60f0 | computes strlen of string at x0, early exit on empty | I |
| 0x7000ac61b8 | queries f_7000692524 and returns a flag bit | I |
| 0x7000ac62c0 | scans a list calling f_700069aa74 and f_70006a75bc | I |
| 0x7000ac67a8 | calls f_7000ac62c0 and stores byte at +0x26 | I |
| 0x7000ac6a58 | calls f_7000ac62c0 then f_700069ef30, returns pair | I |
| 0x7000ac6b40 | calls f_7000ac62c0 then f_700069dc40, returns bool | I |
| 0x7000ac6bcc | calls f_7000ac62c0 then f_700069dd90, returns bool | I |
| 0x7000ac6c58 | reads handle at +0x148, calls f_70016c8ae0..f_70016c8afc | I |
| 0x7000ac6cf4 | resolves entry via f_700069e10c and f_7000de9be0 | I |
| 0x7000ac6e10 | checks f_7000692524 then forwards to f_7000ac6cf4 | I |
| 0x7000ac6edc | compares id +0xd80 with 2, branches on strcmp | I |
| 0x7000ac6fd0 | clears +0x220, memsets, initialises via f_70018bace8 | I |
| 0x7000ac71f0 | builds Use-menu entries, allocates via operator new | C |
| 0x7000ac7e00 | clears +0x220, memsets, calls f_70018bae2c | I |
| 0x7000ac8020 | copies string with strncpy into object at +0xa08 | I |
| 0x7000ac83c0 | queries UI state via f_700069d644 and f_700069ae90 | I |
| 0x7000ac86a4 | resets +0xd80 field and +0x22c, calls f_7000ac8a80 | I |
| 0x7000ac87a0 | initialises +0x138/+0x150/+0x1f8, sets +0x140 to 5 | I |
| 0x7000ac8a80 | reads +0x158, clears +0xe00, calls f_7000acbd5c | I |
| 0x7000ac8c08 | calls f_7000abe53c then f_700045f3ac and f_700168d234 | I |
| 0x7000ac8cc0 | clears +0x130, fills +0x131 from f_7000671620 | I |
| 0x7000ac8d94 | clears +0x10c0, calls f_70018450e8 and f_7000aa8358 | I |
| 0x7000ac92e4 | clears +0x210, calls f_7000ac71f0 and f_7000ac940c | I |
| 0x7000ac940c | rebuilds list from +0x7e8 via f_70008add90 | I |
| 0x7000ac97b8 | checks f_7000692524 then f_70006a03c4, returns bool | I |
| 0x7000ac9828 | popup close handler: f_7000699b8c, f_7001843ca8, f_70006a8134 | I |
| 0x7000ac9a18 | compares f_7000de9b70 results for values 0 and 1 | I |
| 0x7000ac9a58 | checks f_7000692524 then compares id to 0x1b1 | I |
| 0x7000ac9b54 | reads object at +0xa00, calls f_70006b3c70, f_700181ab84 | I |
| 0x7000ac9c60 | returns low bit of f_700069b2b4 result | I |
| 0x7000ac9ca4 | returns low bit of f_700069b2e0 result | I |
| 0x7000aca290 | if f_70016c3d58 non-null, calls f_7001843d70 and f_70016c23d0 | I |
| 0x7000aca300 | if f_70016c3d58 non-null, applies f_7001843d70 and f_70016c23d0 | I |
| 0x7000aca390 | calls three setters then tail f_70016c23d0 | I |
| 0x7000aca4e4 | resolves player by name via f_70006b4200 and f_700181a6bc | C |
| 0x7000aca5dc | checks +0x200, calls f_70016c3f08 and f_7000ac9da0 | I |
| 0x7000aca7a4 | player lookup through f_70006b4200, f_7001844768, f_700181b000 | C |
| 0x7000acb264 | tests object at +0xa00 then calls f_70018440ec | I |
| 0x7000acb2b8 | tests object at +0xa00 then calls f_70018443fc | I |
| 0x7000acb30c | runs f_700069d5bc then f_7000acb430 with args | I |
| 0x7000acb430 | fills three 8-byte fields at +0x64, +0x6c, +0x74 | I |
| 0x7000acbd5c | state handler: f_7000699b8c, f_700069d644, f_700069b2b4 | I |
| 0x7000acc098 | runs f_700069b2b4, f_700069b2c8 then f_7000abf93c | I |
| 0x7000acc1bc | slot +0x1fc==2: fills +0x64, +0x6c, +0x74 | I |
| 0x7000acc460 | slot +0x1fc==3: fills +0x64, +0x6c, +0x74 | I |
| 0x7000acc608 | slot +0x1fc==4: tail f_70016c3990 | I |
| 0x7000acc6e0 | slot +0x1fc==5: checks +0x120 pointer | I |
| 0x7000acc850 | slot +0x1fc==6 via f_7000ac8a80 | I |
| 0x7000acc98c | slot +0x1fc==7: stores +0x64, +0x6c, +0x74 | I |
| 0x7000accaf4 | slot +0x1fc==8 via f_7000ac8a80 | I |
| 0x7000accc24 | slot +0x1fc==9: checks +0x120 pointer | I |
| 0x7000accd94 | slot +0x1fc==10 via f_7000ac8a80 | I |
| 0x7000acced0 | slot +0x1fc==9 alternate path via f_7000ac8a80 | I |
| 0x7000acd000 | slot +0x1fc==11: checks +0x120, longer body | I |
| 0x7000acd208 | slot +0x1fc==12 via f_7000ac8a80 | I |
| 0x7000acd35c | slot +0x1fc==13, tail f_70016c3990 | I |
| 0x7000acd430 | slot +0x1fc==4, tail f_70016c3990 | I |
| 0x7000acd508 | forwards to f_7000acb430 with f_700069d5bc state | I |
| 0x7000acd6c4 | popup handler: f_7000699b8c, f_700069abb4, f_70016c3f08 | I |
| 0x7000acdc54 | slot +0x1fc==0x1c: checks +0x120 then f_70016c23d0 | I |
| 0x7000acdd0c | slot +0x1fc==0x1d: checks +0x120 then f_70016c23d0 | I |
| 0x7000acddc8 | calls f_7000ac9da0 with x4=0, x5=1 | I |
| 0x7000acdf74 | compares asset handles via f_70017c6390 and f_70017c617c | I |
| 0x7000ace750 | allocates a node via operator new after comparing +0x18 with x3 | I |
| 0x7000ace864 | recursively frees tree nodes at +0x0 and +0x8 | I |
| 0x7000ace984 | warning-box destructor: calls f_7000ace8a4 then frees | C |
| 0x7000ace9a8 | warning-box destructor at this-8: f_7000ace8a4 then free | C |
| 0x7000ad0518 | slot 21 update: TLS init, f_7000abc81c, f_7000abb464 | I |
| 0x7000ad0fdc | CoOpLobby handler: f_7000df0e34 then f_7000b72910 | C |
| 0x7000ad1154 | sets host and peer ready state from arguments | C |
| 0x7000ad21b4 | parses argument with atoi, memmove, calls f_70009c2b80 | I |
| 0x7000ad2600 | returns 0, empty virtual stub | H |
| 0x7000ad2608 | calls f_7000b00e90 then frees this | I |
| 0x7000ad2670 | chat vector: memmove, calls f_7000ad2c00 and f_7000ad2d90 | I |
| 0x7000ad2c00 | grows string buffer with memmove and frees old | I |
| 0x7000ad2d90 | reallocates storage with memmove, freeing old buffer | I |
| 0x7000ad336c | checks state +0x2c0==4 and byte +0x310 | I |
| 0x7000ad3498 | checks f_7000931b78 at +0x2b8, clears +0xc0 | I |
| 0x7000ad3564 | stores +0x2b8 then calls f_70009318a0 | I |
| 0x7000ad359c | constructor stores vtable pointer from +0xa68 at [x19] | I |
| 0x7000ad35d0 | calls f_7000ad35cc then frees this | I |
| 0x7000ad375c | atoi argument, operator new, f_700091ce70, f_70009321b0 | I |
| 0x7000ad37fc | atoi argument then f_70009d5320 and f_70009322c0 | I |
| 0x7000ad3854 | CoOpLobby query: f_70008e16f0, f_7000b72740, f_7000b737a8 | C |
| 0x7000ad3904 | returns 0, empty stub | H |
| 0x7000ad390c | checks lobby state +0xc0==4, calls f_7000b72430 | C |
| 0x7000ad3968 | checks lobby state +0xc0==4, calls f_7000b72430 | C |
| 0x7000ad39c4 | checks lobby state +0xc0==4, calls f_7000b72430 | C |
| 0x7000ad3a20 | checks lobby state +0xc0==4, calls f_7000b72430 | C |
| 0x7000ad3a7c | CoOpLobby query via f_7000b723bc | C |
| 0x7000ad3ab8 | CoOpLobby query via f_7000b72488 | C |
| 0x7000ad3aec | calls f_70009b7c94 then f_70008f3b58(0) | I |
| 0x7000ad3b14 | creates object via f_7001824b74(1), stores at +0x1d0 | I |
| 0x7000ad3b40 | releases +0x1d0 object via f_700076cb60, zeroes it | I |
| 0x7000ad3b6c | calls f_7000ad4af0 with table +0xef0 and 2 | I |
| 0x7000ad3b90 | calls f_7000ad4af0 with table +0xf00 and 2 | I |
| 0x7000ad3bb4 | calls f_700076cb20(0x1b) and f_700076caa0(4) | I |
| 0x7000ad3cb8 | branches on state +0x2c0 being 3 or 6 | I |
| 0x7000ad4118 | indexes array by x1, calls f_700185c580 and f_7001824b74 | I |
| 0x7000ad44e8 | clamps two values to 0x99, stores at +0x170 | I |
| 0x7000ad4510 | memsets 0x1a0e bytes at +0x1c0 after f_7000cd55dc | I |
| 0x7000ad45d0 | formats %d%s and stores result at +0x1cc | C |
| 0x7000ad4af0 | atoi argument, lobby lookups, calls f_7000ad4dbc | I |
| 0x7000ad4dbc | calls f_7000ad4118 then tails f_7000cbf328 | I |
| 0x7000ad4ea4 | calls f_7000cbf328 then frees this | I |
| 0x7000ad515c | allocates 0x10-byte node for list at +0x2b8 | I |
| 0x7000ad51e0 | logs Focus FAILED message via f_7000a8e3ec | C |
| 0x7000ad521c | resets state and reports stats.bin read problem | C |
| 0x7000ad5250 | constructor stores vtable +0x3a8, tails f_7000badae0 | I |
| 0x7000ad5284 | calls f_7000ad5280 then frees this | I |
| 0x7000ad541c | constructor stores vtable +0x490, tails f_70007e10f0 | I |
| 0x7000ad5450 | calls f_7000ad544c then frees this | I |
| 0x7000ad55a0 | constructor stores two vtable pointers at +0x678 | I |
| 0x7000ad55e4 | calls f_7000ad55d8 then frees this | I |
| 0x7000ad5608 | destructor for this-0x98, frees the object | I |
| 0x7000ad5cb8 | allocates a node via operator new after comparing +0x18 with x3 | I |
| 0x7000ad5ef8 | initialises subobject at +0x98 with vtable +0x8b8 | I |
| 0x7000ad5f40 | destroys subobject at +0x98, tails f_7000ad6c14 | I |
| 0x7000ad6144 | allocates 0x18-byte string node, memmove, f_7000ad6870 | I |
| 0x7000ad6668 | atoi argument, calls f_70008bbb90..f_70008bbd00 | I |
| 0x7000ad6870 | compares node strings with memcmp at +0x8 | I |
| 0x7000ad6980 | searches tree with memcmp, calls f_7000ad6b04 | I |
| 0x7000ad6b04 | allocates and copies a basic_string node at +0x8 | C |
| 0x7000ad6be4 | constructor stores vtable at +0x990+0x10 | I |
| 0x7000ad74c8 | returns 0, empty stub | H |
| 0x7000ad7670 | rebuilds current-player list with memmove and f_7000ad806c | I |
| 0x7000ad7c18 | clears +0x80..+0xbc, calls f_7000ad87e8 | I |
| 0x7000ad7cac | stores vtable +0x8a8, destroys subobject if +0x98 flag | I |
| 0x7000ad806c | returns this+0x64 | I |
| 0x7000ad87e8 | initialises fields +0x8..+0x5c, stores vtable at [x0] | I |
| 0x7000ad8830 | stores vtable +0xb20, releases when flag +0x48 set | I |
| 0x7000ad8900 | compares name with strcasecmp against +0x1a0 | I |
| 0x7000ad8998 | initialises +0x10..+0x28, stores vtable +0xa48 | I |
| 0x7000ad89c4 | stores vtable +0xa8+0x10, clears +0x8 and +0x18 | I |
| 0x7000ad8a38 | calls f_7000ad89c4 then frees this | I |
| 0x7000ad8a5c | builds chat text elements from CHATTEXT and CHATOOB ids | C |
| 0x7000ad8e4c | virtual dispatch at vtable+0x8 when +0x8 non-null | I |
| 0x7000ad8eb0 | clears +0x24, calls f_70009b69f8 and f_7000a8e694 | I |
| 0x7000ad8f4c | tests f_70009b69f8 then f_70009a7030, returns bool | I |
| 0x7000ad91f4 | clears +0x1a8 when x3 is non-zero | I |
| 0x7000ad9214 | increments counter +0x24, resets byte +0x20 at 0x140 | I |
| 0x7000ad9234 | tails f_7000a920d0 on member +0x10 | I |
| 0x7000ad9300 | stores vtable +0xe90+0x10, initialises list at +0x50 | I |
| 0x7000ad9340 | stores vtable, releases list at +0x50 via f_7000b8e7c0 | I |
| 0x7000ad93f0 | walks list +0x50 matching +0x958 member | I |
| 0x7000ad9484 | calls f_7000ad9340 then f_7001541118 | I |
| 0x7000ad94b0 | stores x1 at +0x58, compares with list +0x50 | I |
| 0x7000ad9550 | queues chat message: strlen, allocation, f_7000ad96a0 | I |
| 0x7000ad96a0 | inserts chat line with memmove and f_7000b8e970 | I |
| 0x7000ad9970 | stores vtable +0xe98+0x10, checks flag +0x20 | I |
| 0x7000ad99ec | stores vtable +0xe98, releases via f_7001541118 | I |
| 0x7000ad9c14 | constructor stores vtable +0xaf8, clears +0x98 | I |
| 0x7000ad9c4c | calls f_7000ad9c48 then frees this | I |
| 0x7000ada8d0 | constructor stores vtable +0xc20, clears +0x98 and +0xa8 | I |
| 0x7000ada908 | stores vtable +0x90+0x10, releases +0x98 | I |
| 0x7000ada960 | calls f_7000ada908 then frees this | I |
| 0x7000adafac | constructor stores vtable +0xf18, tails f_7000add390 | I |
| 0x7000adafe0 | calls f_7000adafdc then frees this | I |
| 0x7000adb5f0 | allocates a node via operator new after comparing +0x18 with x3 | I |
| 0x7000adca8c | tests string at +0xf0/+0xf8 for emptiness | I |
| 0x7000adcaac | returns 1 and clears byte +0x108 when set | I |
| 0x7000add310 | tails f_70008c2508 on +0x128 if non-null | I |
| 0x7000add320 | constructs list at +0x98 with vtable from +0x7e8 | I |
| 0x7000add390 | stores vtable +0x7e8+0x10, releases when +0x110 flag | I |
| 0x7000add464 | calls f_7000add390 then frees this | I |
| 0x7000add488 | resets +0x98/+0xa4/+0xa8 to 0x100000001 pair | I |
| 0x7000add544 | stores +0x1b0 from f_70008dc780, calls f_7000df0f50 | I |
| 0x7000add700 | allocates 0x148 bytes via f_70008b84b0, f_70008c2470 | I |
| 0x7000addd14 | allocates a node via operator new after comparing +0x18 with x3 | I |
| 0x7000addf54 | constructor stores vtable +0x5c8, tails f_7000adf5a0 | I |
| 0x7000addf88 | calls f_7000addf84 then frees this | I |
| 0x7000adebc4 | increments counter at +0x98 | I |
| 0x7000adf070 | returns 0, empty stub | H |
| 0x7000adf078 | returns 0, empty stub | H |
| 0x7000adf080 | returns 0, empty stub | H |
| 0x7000adf240 | returns f_70006e0d8c result if <=0x23 else -1 | I |
| 0x7000adf260 | maps code from f_70006e0d4c to 2, 3, 4 | I |
| 0x7000adf568 | constructor stores vtable +0x8d8, clears +0x98/+0x9c | I |
| 0x7000adf5a4 | calls f_7000adf5a0 then frees this | I |
| 0x7000adf5c8 | resets +0x98/+0x9c after f_70007df4cc | I |
| 0x7000adfe0c | allocates a node via operator new after comparing +0x18 with x3 | I |
| 0x7000ae0398 | tests f_700088e520 then f_700089aa98, f_70013417d0 | I |
| 0x7000ae0904 | constructor stores vtable +0xb60, clears +0x98/+0xa0 | I |
| 0x7000ae0948 | calls f_7000ae0944 then frees this | I |
| 0x7000ae12fc | picks +0xc0 or the sign-shifted byte +0xb8 by its low bit | I |
| 0x7000ae1434 | steps the +0xd0 counter within bounds and posts message 0x27 | I |
| 0x7000ae1484 | decrements the +0xd0 counter and posts message 0x28 | I |
| 0x7000ae14d0 | copies a strlen-length string when the selector argument equals 1 | I |
| 0x7000ae1540 | copies a strlen-length string into object+0xa0 | I |
| 0x7000ae157c | constructor: vtable +0xd68, clears +0x98, +0xa0, +0xb8 | I |
| 0x7000ae15c0 | destructor: vtable from +0x38, releases the +0x98 member | I |
| 0x7000ae165c | deleting destructor: calls f_7000ae15c0 then frees this | I |
| 0x7000ae1e74 | atoi-parses x3[0] and branches into CoOpLobby helpers | C |
| 0x7000ae20fc | reads +0xc0 and compares it against 4 | I |
| 0x7000ae2158 | near-copy of 0x7000ae20fc: tests +0xc0 against 4 | I |
| 0x7000ae21b4 | reads a u16 via f_70008bb110 and stores it at +0xa0 | I |
| 0x7000ae2450 | install vtable from +0xce8; release when byte +0xa8 set | I |
| 0x7000ae24ac | deleting destructor wrapper around f_7000ae2450 | I |
| 0x7000ae268c | switches on a byte argument, rejecting out-of-range option index | C |
| 0x7000ae307c | zeroes +0xc on the +0x290 object and tests status 2 | I |
| 0x7000ae30b0 | returns 1 when the sign bit of +0x6c4 is clear | I |
| 0x7000ae30e0 | returns 1 if byte +0x65c set, else calls f_7000b8e990 | I |
| 0x7000ae3194 | tests byte +0x128 and returns 0 or 1 | I |
| 0x7000ae31a8 | loads stats.bin resources 5 and 0x13, reports failure | C |
| 0x7000ae31f8 | passes text at x1+0xb91 with count +0x658 to f_7000a14360 | I |
| 0x7000ae32a0 | constructs object: vtable from +0xbb0, clears byte +0x128 | I |
| 0x7000ae32e0 | destructor: vtable +0xbb0, call f_70009b55d0, release | I |
| 0x7000ae3314 | deleting destructor wrapper around f_7000ae32e0 | I |
| 0x7000ae45e0 | walks the +0x350 sub-object, calling six helpers | I |
| 0x7000ae4a2c | atoi-parses x3[0] then looks the object up via f_70008e4170 | I |
| 0x7000ae4af0 | queries +0x290 via f_70009a2f74 and maps result 2 to 0 | I |
| 0x7000ae4b18 | constructs object: vtable from +0xc08, clears +0x128 | I |
| 0x7000ae4b58 | destructor: vtable +0xc08, call f_70009b55d0, release | I |
| 0x7000ae4b8c | deleting destructor wrapper around f_7000ae4b58 | I |
| 0x7000ae61c8 | constructor: vtable from +0x480, clears byte +0x21d | I |
| 0x7000ae6200 | deleting destructor wrapper around f_7000ae61fc | I |
| 0x7000ae67a4 | null-checks f_70009b8d9c and f_70009b69f8, then returns status | I |
| 0x7000ae6838 | returns 2 after a null check on f_70009ef050 | I |
| 0x7000ae68e4 | tests float field +0xa4 against zero | I |
| 0x7000ae68f4 | bails unless session and f_70009ef138 exist, then resets | I |
| 0x7000ae6970 | copies fields from the f_70009ef138 result, reading +0x20 | I |
| 0x7000ae6a20 | walks f_70009ef138/f_70009ef0b8 sub-objects and returns 2 | I |
| 0x7000ae6ce0 | bails unless the session exists and f_70009ef050 result >= 1 | I |
| 0x7000ae6df0 | builds a temporary from object+0x1b0 for f_7001525640 | I |
| 0x7000ae6e90 | forwards to f_7000ab47c0 and returns 0 | I |
| 0x7000ae6fdc | decrements the float counter at +0xa4, clamping at zero | I |
| 0x7000ae7290 | constructor: vtable +0x6c0, clears +0x98 and +0xa0 | I |
| 0x7000ae72d4 | destructor: vtable +0xc0, clears +0x98/+0xb5, releases | I |
| 0x7000ae732c | deleting destructor wrapper around f_7000ae72d4 | I |
| 0x7000ae7b0c | checks session then queries f_70009ef11c and f_70009ef138 | I |
| 0x7000ae7d54 | large flow over the +0x350 engine, branching on byte 5 | I |
| 0x7000ae8314 | clears +0xa0 and sets flag +0x890 on the config | I |
| 0x7000ae8d90 | constructor: vtable +0x8c8, zeroes +0x98 and +0x18 | I |
| 0x7000ae8e50 | deleting destructor wrapper around f_7000ae8dc4 | I |
| 0x7000ae8fe8 | returns +0x71 of x1, negated when bit 1 of +0x72 set | I |
| 0x7000ae8ffc | constructor: vtable +0x948, clears +0x98 | I |
| 0x7000ae9034 | deleting destructor wrapper around f_7000ae9030 | I |
| 0x7000ae9d8c | constructor: vtable +0xb10, zeroes +0x98 through +0xa8 | I |
| 0x7000ae9dc4 | destructor: vtable +0x3b0, frees when bit +0x98 set | I |
| 0x7000ae9e20 | deleting destructor wrapper around f_7000ae9dc4 | I |
| 0x7000ae9f78 | builds a temporary at sp-4 and forwards it to f_70007df5a0 | I |
| 0x7000aea6b4 | constructor: vtable from +0xc88, returns this | I |
| 0x7000aea6e8 | deleting destructor wrapper around f_7000aea6e4 | I |
| 0x7000aeb070 | atoi-parses x3[0] and compares it with +0x98 | I |
| 0x7000aeb104 | constructor: vtable +0x428, then f_70009b5590 on +0xa0 | I |
| 0x7000aeb140 | destructor: vtable +0x428, f_70009b55d0, release | I |
| 0x7000aeb174 | deleting destructor wrapper around f_7000aeb140 | I |
| 0x7000aebfd0 | reads a u16 through f_70008bb110 into a stack slot | I |
| 0x7000aec024 | copies field +0x100 into +0xfc | I |
| 0x7000aec328 | atoi-parses x3[0] only when byte +0x10c is clear | I |
| 0x7000aec3b4 | atoi-parses x3[0], defaulting the result to 2 | I |
| 0x7000aec420 | returns 1 when config +0x690 equals 8 | I |
| 0x7000aecb68 | constructor: vtable +0x460, zeroes four words at +0x98 | I |
| 0x7000aecc10 | destructor: vtable +0x468, frees members via f_7000ad89c4 | I |
| 0x7000aecd1c | deleting destructor wrapper around f_7000aecc10 | I |
| 0x7000aecd40 | adjusted deleting destructor: subtracts 0x98 from this then frees | I |
| 0x7000aedbc4 | compares +0x18 with x3 then builds a 0x18-byte node | I |
| 0x7000aeded0 | large string rebuild over object+0x788 with strlen/memmove | I |
| 0x7000aeeedc | returns 2 when +0xa0 is zero, else calls f_70007df6bc | I |
| 0x7000aeef08 | atoi-parses x3[0] and rejects a zero result | I |
| 0x7000aeefa0 | copies +0xa0 into config field +0x6cc | I |
| 0x7000aef15c | constructor: vtable +0x518, clears +0x98 | I |
| 0x7000aef1a0 | deleting destructor wrapper around f_7000aef19c | I |
| 0x7000aef874 | same shape: compares +0x18 with x3, allocates, returns 2 | I |
| 0x7000aefec0 | constructor: vtable +0x710, zeroes +0x98 and +0xa8 | I |
| 0x7000aefef8 | destructor: vtable +0x600, frees when bit +0x98 set | I |
| 0x7000aeff54 | deleting destructor wrapper around f_7000aefef8 | I |
| 0x7000af1168 | clears four fields +0x98 to +0xc8 on a new object | I |
| 0x7000af1850 | returns 0 | I |
| 0x7000af1858 | constructor: vtable +0x918, zeroes +0x98 and +0xc8 | I |
| 0x7000af189c | deleting destructor wrapper around f_7000af1898 | I |
| 0x7000af2924 | same shape: compares +0x18 with x3, allocates, returns 0 | I |
| 0x7000af2d1c | constructor: vtable +0xb28, sets flag to 1 | I |
| 0x7000af2d58 | deleting destructor wrapper around f_7000af2d54 | I |
| 0x7000af3410 | tests engine+0x350 via f_70009287b0 against zero | I |
| 0x7000af360c | calls the PLAYER_INFO lookup and returns 0 | C |
| 0x7000af3624 | clears engine flag +0x390 after the PLAYER_INFO refresh | C |
| 0x7000af365c | constructor: vtable from +0xcc8, returns this | I |
| 0x7000af3690 | deleting destructor wrapper around f_7000af368c | I |
| 0x7000af3994 | challenge query building on engine+0x350 via f_700092b580 | I |
| 0x7000af3a20 | challenge lookup with selector 0x16 over engine+0x350 | I |
| 0x7000af3b48 | challenge variant querying f_70008eaa84 and engine+0x350 | I |
| 0x7000af3be4 | returns 0x539 after querying engine+0x350 | I |
| 0x7000af3c5c | builds a challenge entry from +0x350 using four library calls | I |
| 0x7000af3dd8 | stores sign-extended x2 into engine+0x350 via f_700092960c | I |
| 0x7000af3e40 | destructor: vtable +0xb88, releases members via f_70008f5de8 | I |
| 0x7000af49e0 | builds a string from +0x98 and hands it to f_700089067c | I |
| 0x7000af4b60 | assembles a request from f_70009b6a1c and reads via f_70008bb110 | I |
| 0x7000af4d80 | builds a temporary via f_7000ad7c18 then compares text with memcmp | I |
| 0x7000af5090 | copies a strlen-length string into object+0x100 | I |
| 0x7000af50d4 | strtol base 10 into field +0x130, checked for range | I |
| 0x7000af5158 | strtol base 10 parse that ignores failures | I |
| 0x7000af5194 | returns early unless the +0x134 sign bit is set, then does work | I |
| 0x7000af52e0 | compares the +0x140 pair and updates via f_7000af93a0 | I |
| 0x7000af5330 | compares the +0x158 pair and updates via f_7000af93a0 | I |
| 0x7000af5380 | compares the +0x170 pair, clearing byte +0x13c first | I |
| 0x7000af5708 | allocates strlen+0x10 bytes and memmoves the old text | I |
| 0x7000af57f4 | passes this+0xd0 and this+0xe8 to the f_70009b6a1c object | I |
| 0x7000af5830 | same as 0x7000af57f4: forwards +0xd0 and +0xe8 | I |
| 0x7000af586c | strtol-validates x3[0] then calls f_7000af8cf4 | I |
| 0x7000af5960 | strtol-parses and negates negative results, comparing count 3 | I |
| 0x7000af5a70 | second strtol parse with sign negation (copy) | I |
| 0x7000af5b80 | third strtol parse with sign negation (copy) | I |
| 0x7000af5c90 | returns 0 | I |
| 0x7000af5c98 | returns 0 | I |
| 0x7000af5ca0 | returns 0 | I |
| 0x7000af5ca8 | builds a player string after the f_7000ad6d48 current-player check | I |
| 0x7000af6148 | large request builder using f_7000aac4c4 and f_7000c9e1a0 | I |
| 0x7000af7610 | allocates a string buffer and memmoves asset path text | I |
| 0x7000af7844 | constructor: vtable +0xea0, clears +0x98/+0xa0, size 0x20 | I |
| 0x7000af79b0 | destructor: vtable +0xea0, unlinks via f_7000ad6c14 | I |
| 0x7000af7cf4 | deleting destructor wrapper around f_7000af79b0 | I |
| 0x7000af8a9c | copies a strlen-length string to this+0x18 | I |
| 0x7000af8ad0 | copies a strlen-length string to this+0x30 | I |
| 0x7000af8b04 | copies a strlen-length string to this+0x48 | I |
| 0x7000af8b40 | allocates a string buffer and memmoves the unfriend text | I |
| 0x7000af8cf4 | zeroes two u16 outputs then builds the request via f_7000aac4c4 | I |
| 0x7000af8dd0 | formats a friend-list entry with snprintf over the +0x140 range | I |
| 0x7000af9230 | grows the vector at +0x10, capacity sentinel 0x8e39 | I |
| 0x7000af9358 | appends the 0x90-byte element at +0x8 and rebalances | I |
| 0x7000af93a0 | finds the node whose +0x78 key matches this+0x80 | I |
| 0x7000af94e0 | formats another friend entry keyed on +0x158 with snprintf | I |
| 0x7000af98f4 | allocates through operator new at +0x4c0, tail-calls f_7000af9f60 | I |
| 0x7000af9f60 | copy-constructs a record: word copy, memmove, vector insert | C |
| 0x7000afa240 | appends a record to the vector at this+0 | C |
| 0x7000afa3a8 | recursively destroys a binary tree through +0 and +0x8 children | I |
| 0x7000afa994 | atoi-parses x3[0] into field +0x98 | I |
| 0x7000afa9e8 | adds the atoi result to field +0x9c and stores it | I |
| 0x7000afadac | constructor: vtable +0x5a0, writes 0x100000001 at +0x98 | I |
| 0x7000afadf8 | deleting destructor wrapper around f_7000afadf4 | I |
| 0x7000afb664 | same shape: compares +0x18 with x3, allocates, returns 0 | I |
| 0x7000afb93c | constructor: vtable +0x798, clears byte +0x98 | I |
| 0x7000afb974 | deleting destructor wrapper around f_7000afb970 | I |
| 0x7000afc2c8 | constructor: vtable +0x948, sets count 1 | I |
| 0x7000afc304 | deleting destructor wrapper around f_7000afc300 | I |
| 0x7000afcad8 | calls f_70008bbc30 with a stack u16 and flag 1 | I |
| 0x7000afcb1c | constructor: vtable +0xad8, clears u16 +0x98 | I |
| 0x7000afcb54 | deleting destructor wrapper around f_7000afcb50 | I |
| 0x7000afd358 | constructor: vtable +0xc68, zeroes +0x98 and +0x18 | I |
| 0x7000afd418 | deleting destructor wrapper around f_7000afd38c | I |
| 0x7000afda20 | constructor: vtable +0xd18, clears +0x98 | I |
| 0x7000afda58 | deleting destructor wrapper around f_7000afda54 | I |
| 0x7000afef40 | constructor: vtable from +0xfa8 | I |
| 0x7000afef74 | deleting destructor wrapper around f_7000afef70 | I |
| 0x7000affbc0 | constructor: vtable from +0x168 | I |
| 0x7000affbf4 | deleting destructor wrapper around f_7000affbf0 | I |

</details>
<details>
<summary>0x7000b00000 – 0x7000b3ffff · 291 functions</summary>

| Address | Role | Tag |
|---|---|---|
| 0x7000b00200 | applies f_700092b004 to the squad at engine+0x350 | I |
| 0x7000b00280 | calls f_700092b3fc on the +0x350 squad when present | I |
| 0x7000b002bc | creates a squad entry with operator new, fills +0xb6 | I |
| 0x7000b006e0 | constructor: vtable from +0x310 | I |
| 0x7000b00714 | deleting destructor wrapper around f_7000b00710 | I |
| 0x7000b00e60 | constructor: vtable +0x3e0 then 45 more initialisation ops | I |
| 0x7000b00f98 | allocates a 0x1e0-byte object, writes 1 and 0x101 | I |
| 0x7000b01268 | allocates 0x10 bytes at engine+0x2b8 and inits it | I |
| 0x7000b01a7c | copies byte +0x11b when (x1+0x26)&0x3f equals 0x10 | I |
| 0x7000b01ab0 | handles nodes of type 0x13, copying via f_700154104c | I |
| 0x7000b01c38 | constructor: vtable +0xe90, zeroes +0x98/+0xb0/+0xb8 | I |
| 0x7000b01c7c | destructor: vtable +0xe90, frees the +0xb0 tree | I |
| 0x7000b01cb4 | deleting destructor wrapper around f_7000b01c7c | I |
| 0x7000b026f4 | recursively frees the binary tree at x1 (children +0, +8) | I |
| 0x7000b02758 | forwards to f_7000ac38d8 and returns 0 | I |
| 0x7000b02770 | forwards to f_7000ac38d8 and returns 0 | I |
| 0x7000b02788 | forwards to f_7000ac38d8 and returns 0 | I |
| 0x7000b027a0 | forwards to f_7000ac38d8 and returns 0 | I |
| 0x7000b027b8 | advances byte state +0x98 up to 4, then refreshes | I |
| 0x7000b027e0 | decrements byte state +0x98, clamping at 0, then refreshes | I |
| 0x7000b0280c | triggers the position_player_duty action and returns 0 | C |
| 0x7000b02824 | builds command 0x5c85 and dispatches position_player_duty | C |
| 0x7000b02b38 | starts SaveUserInventory when the +0xf38 object is ready | C |
| 0x7000b02e20 | constructor: vtable +0x870, zeroes +0x98 through +0xf8 | I |
| 0x7000b02ebc | looks up resource 0xd06 through object+0x760 | I |
| 0x7000b0315c | destructor: calls f_70007e10f0 then frees this | I |
| 0x7000b03760 | counts free players: compares f_70008c9d68 with 4 | I |
| 0x7000b03790 | logs the free-player list size via f_70008c97e0 | C |
| 0x7000b037ac | sets a free-player flag with argument 1 via f_70008c9d40 | I |
| 0x7000b03850 | compares the +0xa8 object's value against 0xea61 | I |
| 0x7000b038d8 | forwards to f_7000943fa0 and returns 0 | I |
| 0x7000b038f0 | clears the DiamondDynasty field +0x268 | C |
| 0x7000b03910 | returns 0 | I |
| 0x7000b03e74 | constructor: vtable +0xab0, allocates 0x10, clears +0xa8/+0xb0 | I |
| 0x7000b03f74 | deleting destructor wrapper around f_7000b03f04 | I |
| 0x7000b04bc8 | rebuilds DYNAMIC_PANELS from the items list | C |
| 0x7000b04d20 | writes 0.15 float at +0xac0+0x64 and value at +0x54 | I |
| 0x7000b04ecc | constructor: vtable from +0xc38 | I |
| 0x7000b04f00 | deleting destructor: calls f_7000b04efc then frees | C |
| 0x7000b06060 | clears the int at +0x268 on the DiamondDynasty global | C |
| 0x7000b06080 | parses the string option with strlen and memmove, tail f_7000b06254 | C |
| 0x7000b06254 | tests whether the +0x1348 and +0x1350 pair is empty | I |
| 0x7000b068bc | constructor: type table +0xe40 at +0x0 | I |
| 0x7000b068f0 | deleting destructor: calls f_7000b068ec then frees | C |
| 0x7000b07200 | walks the +0x0 list head reading pairs at +0x0/+0x8 and +0x958 | I |
| 0x7000b072c0 | recursively walks both child links, then reads byte +0x28 | I |
| 0x7000b07950 | early-returns when x0 equals x1, else compares fields at +0x40 | I |
| 0x7000b07b90 | early-returns if x0 or x0+0x40 equals x1 | I |
| 0x7000b07db0 | reads +0xa/+0x10 fields, calls f_7000b086e0, stores at x19-0x10 | I |
| 0x7000b08010 | loads pair at +0x10 and key +0xa, calls f_7000b086e0 | I |
| 0x7000b082a0 | counts 64-byte elements from x1-x0 and compares with 5 | I |
| 0x7000b086e0 | node helper reading +0xa and +0x8 bytes, called by five routines | I |
| 0x7000b088b0 | orders the keys of x0/x1/x2 and calls f_7000b086e0 | I |
| 0x7000b089c0 | returns early when argument x2 is below 2 | I |
| 0x7000b08c50 | guards x3 < 2 then calls f_7000b08ef0 and f_7000b09040 | I |
| 0x7000b08ef0 | loads +0x958 and picks x2-1 or x2-2 | I |
| 0x7000b09040 | guards x3 < 2 then updates stack-resident data | I |
| 0x7000b09230 | counts 64-byte elements in the vector at +0x0, tail f_7000b0938c | I |
| 0x7000b0938c | copy-constructs a string vector into x0 using memmove | C |
| 0x7000b095fc | stores the 16-bit setting from f_70008bb110 into +0x98 | I |
| 0x7000b09b98 | constructor storing type table +0xb8+0x10 at +0x0 | I |
| 0x7000b09bd0 | vtable slot 0 destructor: vptr from +0x140, releases +0xb0 | I |
| 0x7000b09c2c | deleting destructor: calls f_7000b09bd0 then frees | C |
| 0x7000b0aa60 | builds a UI element after checking the global from f_70008e0510 | I |
| 0x7000b0ba28 | constructor: type table +0xd38 at +0x0, zeroes +0x98 | I |
| 0x7000b0ba70 | deleting destructor: calls f_7000b0ba6c then frees | C |
| 0x7000b0c1a0 | widget initialiser storing floats 0.15, 2.0, 3.0 at +0x54/+0x64 | I |
| 0x7000b0c34c | constructor: type table +0x460 at +0x0 | I |
| 0x7000b0c380 | deleting destructor: calls f_7000b0c37c then frees | C |
| 0x7000b0cd08 | reads 16-bit value via f_70008bb110 and clears +0x1f8 | I |
| 0x7000b0d128 | atoi-parses option string, drives f_7000b0d210 SatValHorizontalSelector | C |
| 0x7000b0d528 | atoi-parses the option and checks (value/2) equals 6 | C |
| 0x7000b0d56c | advances index +0x1dc, wrapping to 0 at the mode bound | I |
| 0x7000b0d59c | decrements index +0x1dc, wrapping to the mode bound | I |
| 0x7000b0d5d8 | steps index +0x1dc by 10, clamped to the mode bound | I |
| 0x7000b0d618 | clamps index +0x1dc to 0..9 then rebuilds the selector | I |
| 0x7000b0da84 | resets both locations through f_70008cb178 (location[%d].name) | C |
| 0x7000b0e8c8 | copies the +0x244 and +0x3ac blocks into globals +0x8b0/+0xa18 | I |
| 0x7000b0ea08 | returns the byte flag at +0x218 | I |
| 0x7000b0ea18 | atoi-parses option, applies accent colour via f_7000b12164 | C |
| 0x7000b0f054 | atoi delta added into byte +0x218, builds MLBColor%d%d | C |
| 0x7000b0fb0c | constructor writes +0xa8/+0xb0 from f_7000b90838, tail f_70016aa518 | I |
| 0x7000b0fc50 | vtable slot 0 destructor: vptr from +0x540, checks +0x568/+0x578 | I |
| 0x7000b0fefc | deleting destructor: calls f_7000b0fc50 then frees | C |
| 0x7000b11160 | sets selector value +0x108 and refreshes via f_70012fbc20 | I |
| 0x7000b11450 | sanitises input string, builds FavoriteColorSpriteUE_%d via f_7000b115c0 | C |
| 0x7000b11ef0 | copies the string at x1 and compares its length with 3 | I |
| 0x7000b12a18 | allocates a 0x10-byte element, stores 1 at +0x8, links at +0x2b8 | I |
| 0x7000b12a90 | empty stub returning 0 | H |
| 0x7000b12a98 | converts string argument with strlen and memmove into lineup data | C |
| 0x7000b12d3c | constructor: type table +0xa08 at +0x0 | I |
| 0x7000b12d70 | deleting destructor: calls f_7000b12d6c then frees | C |
| 0x7000b13394 | reads 16-bit value via f_70008bb110, copies +0xbc into +0xc4 | I |
| 0x7000b133e4 | when +0x274 >= 1 opens the PlayerCard panel | C |
| 0x7000b13510 | atoi-parses option 1, loads DD_LINEUP_DATA from DiamondDynasty | C |
| 0x7000b13680 | initialises -2 sentinel pairs at +0xb8..+0xc8 | I |
| 0x7000b13698 | validates the -2 sentinels at +0xb8..+0xc8 | I |
| 0x7000b136d0 | validates positions through f_7000b179f8 all_positions, reads +0xc8 | C |
| 0x7000b14234 | tests the pointer at +0xfd0 for null | I |
| 0x7000b142e0 | resets the roster at +0x290 and calls LoadRosterFileFromDisk | C |
| 0x7000b16f8c | sets +0xb0/+0xb8/+0xc0/+0xc8 to 1, tail f_70016aa518 | I |
| 0x7000b17014 | vtable slot 0 destructor: vptr from +0x8b0, releases +0xf8 | I |
| 0x7000b17098 | deleting destructor: calls f_7000b17014 then frees | C |
| 0x7000b170bc | vtable slot 6: resets +0xa8 and +0x270, calls six helpers | I |
| 0x7000b172f0 | vtable slot 7: clears +0xa8 and sets sentinel at +0xb4 | I |
| 0x7000b18a78 | reads 16-bit value via f_70008bb110, copies +0xbc into +0xc4 | I |
| 0x7000b18ac8 | when +0x104 >= 1 opens the PlayerCard panel | C |
| 0x7000b18bf0 | atoi-parses option 1, loads DD_LINEUP_DATA from DiamondDynasty | C |
| 0x7000b18d5c | initialises -2 sentinel pairs at +0xb8..+0xc8 | I |
| 0x7000b18d74 | validates the -2 sentinels at +0xb8..+0xc8 | I |
| 0x7000b18dac | validates positions through f_7000b1a558 all_positions, reads +0xc8 | C |
| 0x7000b19630 | tests +0xfd0 then fills a structure when x2 is non-zero | I |
| 0x7000b19ef8 | sets +0xb0/+0xb8/+0xc0/+0xc8 to 1 then zeroes +0xf0 | I |
| 0x7000b19f5c | vtable slot 0 destructor: vptr from +0xe38, releases +0xf8 | I |
| 0x7000b19fe0 | deleting destructor: calls f_7000b19f5c then frees | C |
| 0x7000b1b100 | constructor: type table +0x420 at +0x0 | I |
| 0x7000b1b134 | deleting destructor: calls f_7000b1b130 then frees | C |
| 0x7000b1be2c | constructor zeroes +0xa0/+0xa8/+0xb0, type table +0x740 at +0x0 | I |
| 0x7000b1be70 | vtable slot 0: destroys the +0xa0 member via f_70008d9090 | I |
| 0x7000b1bea8 | deleting destructor: calls f_7000b1be70 then frees | C |
| 0x7000b1cf80 | compares the +0xb0 list with +0xb8 and returns 0 or 1 | I |
| 0x7000b1d008 | constructor zeroes +0xa0/+0xb8/+0xc0, vptr from +0x70 | I |
| 0x7000b1d060 | vtable slot 0: walks the +0xb0 list calling f_7000b1dc9c then frees | I |
| 0x7000b1d128 | deleting destructor: calls f_7000b1d060 then frees | C |
| 0x7000b1dc9c | recursively walks a two-child tree from x1, null-terminated | I |
| 0x7000b1def4 | stores the skill level from f_7000b1ea0c into +0x98 | C |
| 0x7000b1dff0 | logs stats.bin read failure then refreshes via f_70008c5560 | C |
| 0x7000b1e6c0 | atoi-parses the option then calls f_7000a56dd4 | C |
| 0x7000b1e774 | constructor: type table +0xa10 at +0x0, zeroes +0x98 | I |
| 0x7000b1e7ac | deleting destructor: calls f_7000b1e7a8 then frees | C |
| 0x7000b20874 | constructor stores 1 at +0x98/+0xa0, zeroes +0xa8/+0x118 | I |
| 0x7000b208d0 | vtable slot 0: vptr from +0x9e0, releases +0x110/+0x118 | I |
| 0x7000b20a98 | deleting destructor: calls f_7000b208d0 then frees | C |
| 0x7000b216b4 | vtable slot 2: compares +0x18 with x3, allocates 0x18 bytes | I |
| 0x7000b219dc | returns the 16-bit value read by f_70008bb110 when it succeeds | I |
| 0x7000b21af8 | atoi-parses the argument into the int at +0x98 | C |
| 0x7000b21c68 | constructor: type table +0xf00 at +0x0 | I |
| 0x7000b21c9c | deleting destructor: calls f_7000b21c98 then frees | C |
| 0x7000b227f8 | increments the colour index +0x120 and refreshes Color Fields | C |
| 0x7000b228c0 | adds 8 to the colour index +0x120 and refreshes Color Fields | C |
| 0x7000b22990 | large colour-editor update driving the AdjustHueIndicator slider | C |
| 0x7000b2386c | when mode +0x121 is 3, forwards 1 to f_70016a4d80 | I |
| 0x7000b23898 | when mode +0x121 is 3, forwards 0 to f_70016a4d80 | I |
| 0x7000b238d0 | refreshes the Color Fields panel and returns 0 | C |
| 0x7000b238e8 | tests bit 15 of +0x750->+0x1c then drives the selector | I |
| 0x7000b23988 | toggles the boolean at +0x12c | I |
| 0x7000b2399c | switches on tab index +0x120 calling two widget helpers | I |
| 0x7000b23e7c | applies x20 to the +0x748 widget, stores +0x128 | C |
| 0x7000b23f10 | applies 1 to the +0x748 widget, stores +0x128 | C |
| 0x7000b23fa8 | steps the +0x748 widget then refreshes Color Fields | C |
| 0x7000b23fd8 | steps the +0x748 widget then refreshes Color Fields | C |
| 0x7000b24174 | sets the +0x748 widget to 0, stores +0x128 | C |
| 0x7000b2420c | steps the +0x748 widget then refreshes Color Fields | C |
| 0x7000b2433c | for mode +0x121 == 3 calls f_70016a4560 and f_70016a41d0 | I |
| 0x7000b24694 | switches on layout byte +0x123 and formats Horz%d | C |
| 0x7000b246fc | switches on +0x123 and rebuilds the Horz%d widgets | C |
| 0x7000b24a40 | for +0x123 < 4 builds FavoriteColorSprite_%d from +0x758 | C |
| 0x7000b24a80 | switches on +0x123 building PresetColor%d%d and Horz%d | C |
| 0x7000b24bf8 | returns a bool from the +0x748 widget via f_700169fa40 | I |
| 0x7000b24c18 | returns f_700169fa40 result for the +0x748 widget | I |
| 0x7000b24c38 | returns f_700169fa40 result for the +0x748 widget | I |
| 0x7000b24c58 | returns f_700169fa40 result for the +0x748 widget | I |
| 0x7000b24c78 | queries the +0x748 widget with index 0 | I |
| 0x7000b24c98 | queries the +0x748 widget with index 1 | I |
| 0x7000b24cb8 | queries the +0x748 widget with index 2 | I |
| 0x7000b24cd8 | queries the +0x748 widget with index 3 | I |
| 0x7000b24cf8 | queries the +0x748 widget with index 4 | I |
| 0x7000b24d18 | tail-forwards +0x750 to f_70016b90fc | I |
| 0x7000b24d20 | returns the +0x716 flag unless layout +0x123 is 5 | I |
| 0x7000b24d4c | toggles flag +0x741 then refreshes via f_7000b27b50 | I |
| 0x7000b24d70 | strcmp against the name at x1+0x54a then calls f_70007accbc | C |
| 0x7000b24e00 | gathers the LogoAll asset list and rebuilds logo widgets | C |
| 0x7000b2512c | atoi-parses an 8-way colour index, refreshes Color Fields | C |
| 0x7000b25a78 | reads the +0x750 widget value and applies it, then Color Fields | C |
| 0x7000b25b7c | strcmp on the name at x1+0xd2b, then applies the preset | C |
| 0x7000b25cfc | clears a buffer with memset and commits it via f_70016aa000 | C |
| 0x7000b25dc4 | for tab +0x120 <= 8 applies logos and refreshes | C |
| 0x7000b25e5c | loads the logo buffer with memset and stores count +0x7b8 | C |
| 0x7000b25edc | for tab +0x120 <= 8 applies logo set then f_70016a57a0 | C |
| 0x7000b25fd4 | for tab +0x120 <= 8 applies the selected logo | C |
| 0x7000b26a40 | constructor: vptr from +0x240, zeroes byte +0x8ba | I |
| 0x7000b26b8c | vtable slot 0 destructor: releases the +0x758 widget | I |
| 0x7000b26bd4 | frees and reinitialises the buffer pointer at +0x18 | C |
| 0x7000b26cbc | deleting destructor: calls f_7000b26b8c then frees | C |
| 0x7000b27044 | writes opaque 0xff colour words around +0x8b8 | I |
| 0x7000b28e20 | compares f_70007abca4(0,1) result to x19 and updates the logo | I |
| 0x7000b29614 | falls back to id 0x13 when the global is null, applies logo | I |
| 0x7000b297e0 | falls back to id 0x13 then builds the favourite-colour sprite list | I |
| 0x7000b29a7c | vtable slot 2: compares +0x18 with x3, allocates 0x18 bytes | I |
| 0x7000b2a5e8 | constructor: vptr from table +0x918, zeroes int +0x98 | I |
| 0x7000b2a620 | deleting destructor: calls f_7000b2a61c then frees | C |
| 0x7000b2b00c | atoi-parses the value into byte +0x98 then applies it | C |
| 0x7000b2b3e4 | writes a bool into the per-slot flag array at +0x7c8 | I |
| 0x7000b2b428 | atoi-parses a count and clamps +0xf4 plus it to 30 | C |
| 0x7000b2b4c8 | when +0xf4 bit31 clear, atoi-parses and updates items | C |
| 0x7000b2b554 | looks up the item at +0x9c, stores result +0xf8 | I |
| 0x7000b2b5a0 | applies the selection at +0x98 to the list at +0x100 | I |
| 0x7000b2b67c | refreshes the items list and returns 0 | C |
| 0x7000b2bae8 | constructor: vptr +0x2d8 at +0x0, sets +0x9c to -1 | I |
| 0x7000b2bb5c | vtable slot 0: destroys the +0xe0 container via f_7000b2cf60 | I |
| 0x7000b2bb94 | deleting destructor: calls f_7000b2bb5c then frees | C |
| 0x7000b2c700 | reads the +0x7c8 flag for the slot at +0x9c | I |
| 0x7000b2cf60 | recursively walks and destroys the two-link tree at x1 | I |
| 0x7000b2d788 | constructor: vptr from table +0xcf8 at +0x0 | I |
| 0x7000b2d7c0 | deleting destructor: calls f_7000b2d7bc then frees | C |
| 0x7000b2da20 | initialises the widget at +0x7e8 with floats 0.15, 2.0, 3.0 | I |
| 0x7000b2dbcc | constructor: type table +0xde0 at +0x0 | I |
| 0x7000b2dc00 | deleting destructor: calls f_7000b2dbfc then frees | C |
| 0x7000b2e260 | initialises the widget at +0x8f8 with floats 0.15, 2.0, 3.0 | I |
| 0x7000b2e408 | constructor: type table +0xf28 at +0x0 | I |
| 0x7000b2e43c | deleting destructor: calls f_7000b2e438 then frees | C |
| 0x7000b2eaa0 | initialises the widget at +0xa08 with floats 0.15, 2.0, 3.0 | I |
| 0x7000b2ec48 | constructor: type table +0x70 at +0x0 | I |
| 0x7000b2ec7c | deleting destructor: calls f_7000b2ec78 then frees | C |
| 0x7000b2f2c4 | reads the mode via f_70008c9788 and tests it against 4 | I |
| 0x7000b2f420 | deleting destructor: calls f_7000cbf328 then frees | C |
| 0x7000b2f6d8 | advances the 0..14 player-texture index at +0xdc0 | C |
| 0x7000b2fb9c | indexes the 0xd0-stride texture array by +0xdc0, base +0x98 | I |
| 0x7000b2fca8 | iterates the list at +0x598 in 0x140-byte steps | I |
| 0x7000b2fd5c | iterates the +0xb60 list passing LD16[+0xdcc] per entry | I |
| 0x7000b2fe24 | applies the +0xb58 logo widget through its setters | I |
| 0x7000b30078 | formats item_id_%d for the given slot | C |
| 0x7000b30298 | constructor builds the +0xd98 texture array, vptr from +0x5b0 | I |
| 0x7000b30588 | vtable slot 0: destroys containers at +0xcc8 and +0xbf8 | I |
| 0x7000b3063c | deleting destructor: calls f_7000b30588 then frees | C |
| 0x7000b307bc | returns null unless the +0xf38 list head has entries | I |
| 0x7000b31244 | indexes the 0x6b8 table by x1 (0..23), stores byte +0xafd | I |
| 0x7000b31f44 | copies the int at +0xa8 into +0xb0 after f_70008bb110 | I |
| 0x7000b31f94 | when +0xbc >= 1 calls f_7000a96738 | I |
| 0x7000b320f0 | atoi-parses option 1, loads DD_LINEUP_DATA from DiamondDynasty | C |
| 0x7000b3221c | initialises -2 sentinel pairs at +0xa4..+0xb4 | I |
| 0x7000b32238 | validates the -2 sentinels at +0xa4..+0xb4 | I |
| 0x7000b32270 | validates the position name via f_7000b339bc, stores +0xac | C |
| 0x7000b32a50 | maps +0xc0 (>= 26, == 26) to 0/1/2 | I |
| 0x7000b32a6c | allocates a 0x10-byte element, stores 1 at +0x8, links at +0x2b8 | I |
| 0x7000b32af4 | compares f_7000a265d0(+0x318) against the int at +0xd0 | I |
| 0x7000b32b28 | calls f_7000a8e694 with a null second argument on +0x2a1 | I |
| 0x7000b32c24 | returns early when x3 is null, else parses the string at +0xbee | I |
| 0x7000b32e24 | calls f_7000a659c0 with key offset +0x893 and 64-bit out param | I |
| 0x7000b33518 | constructor: sets vtable from global+0x6c8, clears +0x98, stores -2 at +0xa0 | I |
| 0x7000b33574 | deleting destructor: calls f_7000b33570 then frees | I |
| 0x7000b34ac0 | polls f_70008bb110, copies +0xa8 into +0xb0 on success | I |
| 0x7000b34b10 | when +0xbc below 1, calls f_7000a96738 with 0 | I |
| 0x7000b34c70 | atoi setter then DD_LINEUP_DATA lookups via f_7000b36284/f_7000911538 | C |
| 0x7000b34d9c | stores argument at +0xb4, fills +0xa4/+0xac with -2 words | I |
| 0x7000b34db8 | reads float fields +0xb4 and +0xac, compares sums, stores +0xac | I |
| 0x7000b350b8 | classifies field +0xc0 against 0x1a, returns 0, 1 or 2 | I |
| 0x7000b359f0 | constructor: sets vtable from global+0xa58, clears +0xa0 | I |
| 0x7000b35a48 | deleting destructor: calls f_7000b35a44 then frees the object | I |
| 0x7000b36ac0 | parses string with atoi and stores int at +0x5f0 | I |
| 0x7000b36b44 | parses string with atoi and stores int at +0x5e8 | I |
| 0x7000b36ba4 | parses string with atoi and stores int at +0x5ec | I |
| 0x7000b36c10 | tests list head +0x578 against index +0x604 stride 0x26 | I |
| 0x7000b36c80 | atoi setter on element list at +0x5d8 | I |
| 0x7000b36d10 | bounds-checks element +0x604/+0x608 in array +0x5d8 stride 0x26 | I |
| 0x7000b36d64 | atoi setter storing +0x5fc, then refreshes via f_700169ead8 | I |
| 0x7000b36e40 | copies string with strlen/memmove into object, calls f_70009d5320 | I |
| 0x7000b38a88 | atoi setter then calls f_70018c16b0 and f_7001824c18 | I |
| 0x7000b3902c | reads QUESTS.TEAMS.TEAM[%d].team_id via f_7000b3c0a0, checks +0x5d8 | C |
| 0x7000b39118 | validates +0x5e8 against +0x600, then calls f_7000b3bd70 | I |
| 0x7000b391d0 | allocates 0x20 bytes, fills structure at x0+0x2b8 | I |
| 0x7000b39620 | atoi setter then calls f_7000b3c4f0, tests byte +0x9 | I |
| 0x7000b39764 | returns constant 0; 8-byte stub body | H |
| 0x7000b3976c | atoi setter, then notifies via f_70008e0510 | I |
| 0x7000b39e50 | adds float constant to vector field +0x5f4, tail f_7000df0950 | I |
| 0x7000b3a508 | constructor: links node +0x560 into list at global+0x8d0 | I |
| 0x7000b3a5c0 | destructor: checks +0x5d8, frees nodes with f_7000b3d234 | I |
| 0x7000b3a6c4 | deleting destructor: calls f_7000b3a5c0 then frees | I |
| 0x7000b3b330 | resets object with memset and rebuilds children via f_70007df4cc | I |
| 0x7000b3bd70 | updates element x1 (stride 0x18) of array +0x5d8 | I |
| 0x7000b3c4f0 | iterates container +0x590, builds node with f_70008d8f78 | I |
| 0x7000b3c690 | walks node at +0x8, compares int [x21], copies via f_7000011b50 | I |
| 0x7000b3c770 | scans entries of array +0x5d8, checks 16-bit +0x98 | I |
| 0x7000b3cb0c | reads 16-bit +0x98 of element +0x604*0x26 + +0x608*2 | I |
| 0x7000b3d234 | recursively frees tree nodes at +0x0 and +0x8 | I |
| 0x7000b3d290 | handles two-argument command, builds pair stored at [x11] | I |
| 0x7000b3d77c | advances +0xa8 wrapping at 12, sets +0xa4=1, clears +0xc8 | I |
| 0x7000b3d7cc | decrements +0xa8, wrapping from 0 back to 12 | I |
| 0x7000b3dd24 | maps +0x9c against 0x2f when +0xa8 non-zero, returns 0/2 | I |
| 0x7000b3dfec | atoi setter storing byte result at +0xc9 | I |
| 0x7000b3e02c | toggles boolean byte at +0xc9 | I |
| 0x7000b3e474 | constructor: sets vtable from global+0x960, clears +0x98/+0xa8 | I |
| 0x7000b3e4c0 | destructor: restores vtable, releases members when bit +0xb0 set | I |
| 0x7000b3e51c | deleting destructor: calls f_7000b3e4c0 then frees | I |
| 0x7000b3e998 | compares +0x18 with key x3, allocates node, calls f_70008a8948 | I |
| 0x7000b3f850 | parses roster_player_id string with atoi into the object | I |
| 0x7000b3f9e0 | iterates intrusive list at +0xd0, calls f_70015411f0 per node | I |
| 0x7000b3fa2c | tests list at +0xd0 for empty (begin equals end) | I |
| 0x7000b3feac | constructor: sets vtable, +0x98=1, clears +0xf0/+0xd0 | I |
| 0x7000b3ff00 | destructor: frees list at +0xd0, tail f_70007e10f0 | I |
| 0x7000b3ffa8 | deleting destructor: calls f_7000b3ff00 then frees | I |

</details>
<details>
<summary>0x7000b40000 – 0x7000b7ffff · 355 functions</summary>

| Address | Role | Tag |
|---|---|---|
| 0x7000b40d30 | walks singleton child +0x78, calls f_70009eb1a0 | I |
| 0x7000b40e6c | detaches singleton child +0x78 via f_70009ef268 | I |
| 0x7000b40ec0 | gets singleton, builds string at +0x1b0 via f_7001525640 | I |
| 0x7000b40f60 | returns constant 0; 8-byte stub body | H |
| 0x7000b4112c | constructor: sets vtable from global+0xa08, clears +0x98/+0x9c | I |
| 0x7000b41164 | destructor: detaches child +0x78 via f_70009ef268 | I |
| 0x7000b411cc | deleting destructor: calls f_7000b41164 then frees | I |
| 0x7000b41f10 | atoi setter then calls f_70005e6b40 | I |
| 0x7000b41fa0 | constructor: sets vtable +0xc08, clears +0xb8 and +0x98 pair | I |
| 0x7000b41fdc | destructor: restores vtable, releases +0x98 when flagged | I |
| 0x7000b42038 | deleting destructor: calls f_7000b41fdc then frees | I |
| 0x7000b439b4 | returns whether int field +0xa8 equals 0 | I |
| 0x7000b439d0 | walks list at singleton+0xfd0, calls f_7000a76130 | I |
| 0x7000b43b38 | combines bytes +0x9a and +0x99 into a boolean | I |
| 0x7000b43b58 | combines bytes +0xa0 and +0x9e into a boolean | I |
| 0x7000b43b88 | returns byte +0x9d when flag +0xa1 is non-zero | I |
| 0x7000b43ba8 | tests +0xa8 or byte +0x9c non-zero | I |
| 0x7000b43bc0 | tests bytes +0x9e and +0x9d both non-zero | I |
| 0x7000b43d80 | sets flag byte +0x308 on singleton from f_70008dc780 | I |
| 0x7000b43da0 | sets flag +0x30a and stores int at +0x1d4 | I |
| 0x7000b43de0 | sets flag byte +0x309 on singleton | I |
| 0x7000b43ff0 | copies float +0xb4 into +0xa8 when +0x98 cleared | I |
| 0x7000b4402c | constructor: sets vtable +0xf28, +0xa8=8, clears +0xa4 | I |
| 0x7000b440a0 | destructor: releases criteria tree via f_7000b45428 | I |
| 0x7000b4419c | deleting destructor: calls f_7000b440a0 then frees | I |
| 0x7000b443a4 | resolves singleton +0xed8, calls f_70009b6920 | I |
| 0x7000b45428 | recursively frees unlock-criteria tree nodes through f_70009da250 | I |
| 0x7000b4654c | parses the value tag with f_70009dc920 into +0x9c | C |
| 0x7000b465b8 | returns constant 0; 8-byte stub body | H |
| 0x7000b46e9c | reads list head singleton+0x7e8, calls f_7000aa0468 | I |
| 0x7000b46ef8 | tests pointer at singleton+0xfd0, then calls f_70008dc780 | I |
| 0x7000b46fa0 | calls f_7000889b88 with 0xdeaf key after f_70008898c4 | I |
| 0x7000b46ff8 | atoi setter clearing pair at +0x100 | I |
| 0x7000b47100 | destructor: frees +0x128 via f_70008d8f78 | I |
| 0x7000b4721c | deleting destructor: calls f_7000b47100 then frees | I |
| 0x7000b48fc4 | returns constant 0; 8-byte stub body | H |
| 0x7000b493dc | returns constant 0; 8-byte stub body | H |
| 0x7000b493e4 | returns constant 0; 8-byte stub body | H |
| 0x7000b493ec | forwards message 0xe to f_7000e23ca0 with singleton+0x680 data | I |
| 0x7000b4942c | returns 0; 20-byte entry with only constant return shown | H |
| 0x7000b49fbc | returns constant 0; 8-byte stub body | H |
| 0x7000b49fc4 | calls f_7000b4fb3c(0), then switches on result minus 1 | I |
| 0x7000b4a300 | returns 0; 16-byte entry, later ops belong to neighbours | H |
| 0x7000b4b0c8 | checks list +0x298 then notifies via f_70008e0510 | I |
| 0x7000b4b114 | reads int +0x1118 of singleton from f_70008e0510 | I |
| 0x7000b4b160 | atoi setter that rebuilds string fields via f_7000011b50 | I |
| 0x7000b4b3b0 | searches list +0xd0 for node +0x1c equal to +0xf8 | I |
| 0x7000b4b430 | searches list +0xa0 for node +0x1c equal to +0xf8 | I |
| 0x7000b4b484 | tests +0x2c0 equals +0xf8 with flag +0x2d9, zone_sweeper_perks | I |
| 0x7000b4b4bc | reads dword at list +0x298 index +0xf8 stride 0x18 | I |
| 0x7000b4b4e0 | rebuilds string at +0x2a8 from global+0x958 | I |
| 0x7000b4b6f0 | atoi setter rebuilding string members via f_700154104c/f_7000011b50 | I |
| 0x7000b4bbd4 | reads byte +0x5 of element +0xf8/+0xfc in list +0x298 | I |
| 0x7000b4bc10 | reads byte +0x6 of element +0xf8 stride 0x18 in list +0x298 | I |
| 0x7000b4bc40 | atoi setter collecting elements from container +0x2f8 | I |
| 0x7000b4bda8 | reads byte +0x6 of element +0xe0 stride 0x18 in list +0x298 | I |
| 0x7000b4bdcc | compares +0x2ec minus 1 with +0x2f0 through f_70008e0510 | I |
| 0x7000b4be10 | iterates list +0x298, builds strings via f_7001539890 | I |
| 0x7000b4bff0 | tests int +0xe0 equals int +0x2c0 | I |
| 0x7000b4c004 | tests +0x2c0 equals +0xf8 with byte flag +0x2d9 | I |
| 0x7000b4c020 | tests +0x2d4 positive-or-zero with byte flag +0x2d9 | I |
| 0x7000b4cb00 | calls f_7000a68310 and f_70007df6f8, returns 0 | I |
| 0x7000b4cc5c | compares tagged members +0x318/+0x320, calls f_7000a68360 | I |
| 0x7000b4ccb4 | reads counter +0x1114 of singleton and adds one | I |
| 0x7000b4ccf4 | reads +0x1110 of singleton, calls f_7000b50240 (zone_sweepers) | I |
| 0x7000b4cd58 | reads then clears byte +0x1126 on the singleton | I |
| 0x7000b4cd80 | tests +0x2ec equals +0x2f0, reads bytes +0x2f4/+0x2f5 | I |
| 0x7000b4cda4 | sets byte +0x1126 to 1 on the singleton | I |
| 0x7000b4cdcc | calls f_70008898c4 then f_7000889b88 with 0xdead key | I |
| 0x7000b4ce5c | calls f_7000943fa0 then f_70008d6ed4 on the singleton | I |
| 0x7000b4ce88 | reads and sets byte +0x1127 on the singleton | I |
| 0x7000b4d9e8 | returns constant 0; 8-byte stub body | H |
| 0x7000b4d9f0 | constructor: clears +0xa8 pair and +0x368 list, sets vtable | I |
| 0x7000b4dae0 | destructor: frees criteria tree, calls f_7000b50e58/f_70008d9520 | I |
| 0x7000b4dc50 | deleting destructor: calls f_7000b4dae0 then frees | I |
| 0x7000b4e518 | vtable method forwarding x1 to f_70007df4d0, then f_7000a68360 | I |
| 0x7000b4fb3c | rebuilds index at +0x2c8 from counts +0x2b8/+0x2bc | I |
| 0x7000b50410 | builds list node then dispatches through vtable | I |
| 0x7000b50e58 | recursively frees tree nodes at +0x0/+0x8 via f_70015410b4 | I |
| 0x7000b512e4 | returns constant 0; 8-byte stub body | H |
| 0x7000b515f8 | copies string with strlen/memmove, stores int +0xac | I |
| 0x7000b51730 | constructor: sets vtable +0xc98, clears +0xa8 and +0x98 | I |
| 0x7000b51774 | deleting destructor: calls f_7000b51770 then frees | I |
| 0x7000b5273c | tests +0xa4 below 0x33 as unsigned | I |
| 0x7000b52d74 | constructor: sets vtable +0xe70, clears +0x98 and +0xb0 | I |
| 0x7000b52db0 | destructor: frees +0xb0, tail f_70007e10f0 | I |
| 0x7000b52df0 | deleting destructor: calls f_7000b52db0 then frees | I |
| 0x7000b54158 | returns constant 0; 8-byte stub body | H |
| 0x7000b54160 | queries f_70008bb110 into a 16-bit out parameter | I |
| 0x7000b541a4 | tests pointer at singleton+0xfd0 for null | I |
| 0x7000b549e0 | constructor: sets vtable from global+0x78, sets 5 | I |
| 0x7000b54a1c | deleting destructor: calls f_7000b54a18 then frees | I |
| 0x7000b55ad8 | forwards message 0xe to f_7000e23ca0 with data at +0x680 | I |
| 0x7000b55b18 | constructor: sets vtable from global+0x208 | I |
| 0x7000b55b4c | deleting destructor: calls f_7000b55b48 then frees | I |
| 0x7000b565d4 | resets +0xe0, selects page from table +0xf0 into +0xec | I |
| 0x7000b56688 | queries f_70008bb110 into 16-bit output, returns 0 | I |
| 0x7000b5670c | shifts +0xe0 forward by 10 when +0xfc is 10 | I |
| 0x7000b56804 | shifts +0xe0 back by 10, sets +0xfc, calls f_7000b57d0c | I |
| 0x7000b568b4 | polls input f_70008bb110, calls UI helpers f_7000d210e4/f_7000d256f0 | I |
| 0x7000b56a68 | polls input f_70008bb110, returns 2 unless f_70003eaf38 handles | I |
| 0x7000b56b20 | handles input event f_70008bb110 against widget +0xe0 | I |
| 0x7000b56c78 | atoi setter then input calls f_70003eaf90/f_70003eafc0 | I |
| 0x7000b56d34 | polls input f_70008bb110 then calls f_7000b57d0c | I |
| 0x7000b573dc | dispatches on +0xec being 2 or 1 to f_7000d210e4 | I |
| 0x7000b574c8 | checks page +0xec is 2 and byte +0x34 of entry | I |
| 0x7000b57570 | allocates id 0xc via f_70004b8ae0, calls f_7000d210fc | I |
| 0x7000b576c0 | indexes table +0x798 by x1/8, calls f_7000b57fd0 | I |
| 0x7000b57810 | constructor: sets vtable +0x458, clears +0xf8/+0xfc/+0xc8 | I |
| 0x7000b5785c | destructor: frees +0xc8, tail f_70007e10f0 | I |
| 0x7000b578bc | deleting destructor: calls f_7000b5785c then frees | I |
| 0x7000b57c90 | vtable handler: caches +0x98 into +0xa0, fires AudioUnlockables | C |
| 0x7000b57d0c | maps page +0xec to a table entry, calls f_7000b57fd0 | I |
| 0x7000b57fd0 | vector insert: grows [x0..x0+0x10] buffer and memmoves | I |
| 0x7000b58854 | reads int +0xf8c of singleton from f_70008e0510 | I |
| 0x7000b58b38 | queries +0x6c0 then calls id helpers f_700181ac54/f_7001838b6c | I |
| 0x7000b58c3c | decrements counter at +0x98 | I |
| 0x7000b58c50 | copies int +0xf68 into +0xfb0 on singleton | I |
| 0x7000b58c7c | compares pointers +0x1348 and +0x1350 of object from f_70009b81f0 | I |
| 0x7000b59518 | constructor: sets vtable +0x660, clears +0x98 | I |
| 0x7000b59550 | deleting destructor: calls f_7000b5954c then frees | I |
| 0x7000b5a17c | builds schedule key with snprintf from table +0x960 | I |
| 0x7000b5a1b0 | builds second schedule key with snprintf from table +0x980 | I |
| 0x7000b5a7c8 | compares +0x18 with key x3, allocates node, dispatches vtable | I |
| 0x7000b5a8dc | tests whether +0xf8c is 7 or 6 | I |
| 0x7000b5b0b8 | sets byte +0xf90 to 2 on the singleton | I |
| 0x7000b5b71c | constructor: sets vtable from global+0x8a0 | I |
| 0x7000b5b750 | deleting destructor: calls f_7000b5b74c then frees | I |
| 0x7000b5c240 | atoi setter rejecting an empty string | I |
| 0x7000b5c6d8 | indexes int array at +0xa8 by counter +0xa0 | I |
| 0x7000b5c720 | copies string via strlen/memmove and parses int with atoi | I |
| 0x7000b5cdc8 | constructor: sets vtable +0xe98, clears +0x98/+0xb0, stores +0xc8 | I |
| 0x7000b5ce68 | destructor: releases members +0xc0 and global+0x958 | I |
| 0x7000b5cee4 | deleting destructor: calls f_7000b5ce68 then frees | I |
| 0x7000b5d704 | tests whether int +0x105c is positive | I |
| 0x7000b5d7e8 | returns low byte from f_70008d6e1c on the singleton | I |
| 0x7000b5d80c | atoi setter then DiamondDynasty lookup via f_70009062fc | C |
| 0x7000b5db64 | constructor: sets vtable +0xc98, clears +0xb8 and +0x98 | I |
| 0x7000b5dba0 | destructor: releases +0xa8 when flagged, tail f_70007e10f0 | I |
| 0x7000b5dbfc | deleting destructor: calls f_7000b5dba0 then frees | I |
| 0x7000b5eecc | returns 0; 20-byte entry with only constant return shown | H |
| 0x7000b5fbb0 | constructor: sets vtable from global+0xe10 | I |
| 0x7000b5fbe4 | deleting destructor: calls f_7000b5fbe0 then frees | I |
| 0x7000b60058 | builds awards.stats key with snprintf from table +0x9bc | I |
| 0x7000b6008c | builds awards.stats key with snprintf from table +0x9d4 | I |
| 0x7000b600c0 | builds awards.stats key with snprintf from table +0x9ec | I |
| 0x7000b600f4 | builds awards.stats key with snprintf from table +0xa04 | I |
| 0x7000b60708 | state 3 at +0xc00 gate, CoOpLobby lookup then f_7000b733b0 | I |
| 0x7000b60758 | state 3 at +0xc00 gate, CoOpLobby lookup then f_7000b73558 | I |
| 0x7000b607a8 | state 3 at +0xc00 gate, CoOpLobby lookup then f_70000a7d10 | I |
| 0x7000b60818 | parses int arg, reads +0xc00 object, calls f_7000b742d0 | C |
| 0x7000b60ed0 | constructor: nested vtable, clears byte +0xa4, long init | I |
| 0x7000b610f4 | matches id 0x156 then +0xc00 state 3, calls f_700119c9e0 | I |
| 0x7000b61254 | destructor: releases members then frees this | C |
| 0x7000b6165c | returns 0 stub, no other work | I |
| 0x7000b61664 | CoOpLobby lookup, forwards found object to f_7000b72488 | I |
| 0x7000b616a0 | CoOpLobby lookup, forwards object to f_7000b723bc | I |
| 0x7000b616d4 | returns 1 unless object exists and f_7000939d28 flag set | I |
| 0x7000b61704 | reads bit 0 of f_70009e0110 on object +0xbd0 | I |
| 0x7000b61724 | guarded CoOpLobby path calling f_7000b725c0 and f_7000b7421c | I |
| 0x7000b61804 | second variant of CoOpLobby guard calling f_7000b725c0 | I |
| 0x7000b618e0 | CoOpLobby lookup, reads f_7000b725c0 result byte +0xac | I |
| 0x7000b61934 | guarded call to f_7000b70ec0, returns its boolean | I |
| 0x7000b61978 | guarded CoOpLobby get, forwards object to f_7000b7427c | I |
| 0x7000b619b4 | writes dword +0x2b8 then builds flag word, calls f_700076cae0 | I |
| 0x7000b61a44 | when dword at +0xc00 equals 3, calls f_7000b733b0 | I |
| 0x7000b61a94 | same +0xc00 state check for 3, calls f_7000b73558 | I |
| 0x7000b61ae4 | state 3 at +0xc00 gate, then long inline body | I |
| 0x7000b63240 | initialises object: clears +0x98 and +0xac, base +0x328 | I |
| 0x7000b6371c | calls f_7000aa56c0, conditionally f_7000899ae4 | I |
| 0x7000b63764 | destructor: releases members then frees this | C |
| 0x7000b63eb0 | constructor stores float pair at +0x64, calls f_7000df0950 | I |
| 0x7000b644ec | initialises object, zeroes +0x98, +0xb8, +0xc8 | I |
| 0x7000b6452c | sets vtable from +0x418, tests byte +0xb8, releases | I |
| 0x7000b645b0 | destructor: releases via f_7000b6452c then frees this | C |
| 0x7000b64f20 | returns 0 stub | I |
| 0x7000b64f28 | sets flag +0x98=1 then CoOpLobby work via f_7000b70ef4 | I |
| 0x7000b64fb0 | clears +0x98, compares +0xc0 with 4, calls f_7000b73c10 | I |
| 0x7000b65008 | parses int argument then calls f_7000a5aa60 | C |
| 0x7000b65110 | parses int argument then calls f_7000a5aa30 | C |
| 0x7000b65c9c | large handler calling f_7000b70928 and f_7000b70ef4 | I |
| 0x7000b65e5c | destructor: releases members then frees this | C |
| 0x7000b66e1c | copies dword +0x98 into f_70008dc780 object +0x1d8 | I |
| 0x7000b66f98 | guarded forward of first argument to f_7000b676b0 | I |
| 0x7000b66fbc | copies pointer +0xb8 to +0xc0 | I |
| 0x7000b66fcc | constructor: vtable from +0x4a8, clears +0xa8 | I |
| 0x7000b67018 | sets vtable from +0x4a8, releases pointer +0xb8 | I |
| 0x7000b67070 | destructor: releases via f_7000b67018 then frees this | C |
| 0x7000b67384 | slot 7 update: tests sign bit, calls f_70007df4d0 | I |
| 0x7000b67f40 | container slot 2: operator new after size compare | I |
| 0x7000b68388 | constructor: vtable from +0xa58, clears byte +0xb8 | I |
| 0x7000b683c0 | destructor: releases via f_7000b683bc then frees this | C |
| 0x7000b68bd8 | container slot 2 with operator new, 503 op body | I |
| 0x7000b695f4 | divides word +0x106 by byte +0x11b, stores +0xa0 | I |
| 0x7000b69614 | copies argument string to +0xa8 using strlen result | C |
| 0x7000b69658 | constructor: vtable +0x598, sets +0xa0 = 0xffff | I |
| 0x7000b6969c | releases byte +0xa8, then calls f_70007e10f0 | I |
| 0x7000b696f8 | destructor: releases via f_7000b6969c then frees this | C |
| 0x7000b69e60 | container slot 2: operator new then f_70008a8948 | I |
| 0x7000b69f90 | registers callback with f_7000df0950 using pointer +0x618 | I |
| 0x7000b6a654 | parses int argument, dispatches to f_7000b6aba0 | C |
| 0x7000b6a6b0 | parses int argument, calls f_7000b6acdc reward item | C |
| 0x7000b6a70c | parses int, sets +0xb8 = 0x63, long body | C |
| 0x7000b6a960 | constructor: vtable +0xef0, clears +0xb8 and +0xc8 | I |
| 0x7000b6a99c | destructor: releases via f_7000b6a998 then frees this | C |
| 0x7000b6b3b0 | container slot 2: operator new, 264 op body | I |
| 0x7000b6b9b0 | constructor: vtable +0x118, clears +0x98 and +0xa0 | I |
| 0x7000b6b9ec | destructor: releases via f_7000b6b9e8 then frees this | C |
| 0x7000b6c4a4 | container slot 2 with operator new, 806 op body | I |
| 0x7000b6d524 | parses int argument then long string handler | C |
| 0x7000b6d8ac | constructor: vtable +0x700, sets +0x98 = -1 | I |
| 0x7000b6d8f4 | destructor: releases via f_7000b6d8f0 then frees this | C |
| 0x7000b6dfc8 | container slot 2: operator new then virtual dispatch | I |
| 0x7000b6e0dc | parses int, queries f_70009b69f8, returns absolute value | C |
| 0x7000b6e180 | parses int, returns byte +0xae of dword +0xa4 | C |
| 0x7000b6e1f4 | returns dword +0xcc of f_70008dc780 object | I |
| 0x7000b6e220 | scans +0xb8 list for entry with type 4 | I |
| 0x7000b6e280 | compares two floats from f_70008dc780 object, returns bool | I |
| 0x7000b6e3c0 | walks +0xb8 list calling f_70009b69f8 and f_70009a6de4 | I |
| 0x7000b6e460 | walks +0xb8 list after f_70009b81d0 check | I |
| 0x7000b6e508 | returns f_7000939d18 flag when f_70009b81d0 object exists | I |
| 0x7000b6e528 | string buffer edit: strlen and memmove on +0xb8 storage | C |
| 0x7000b6e690 | counts +0xb8 entries, compares with dword +0xa4 | I |
| 0x7000b6e71c | reads dword +0x34 of f_7000473cb4 result | I |
| 0x7000b6e764 | returns whether state +0x58 differs from 0xf | I |
| 0x7000b6e7b0 | parses int, forwards object to f_7000939bac | C |
| 0x7000b6e84c | parses int, updates flags and calls f_700092bc30 | C |
| 0x7000b6e9f8 | updates record at +0xb8, calls f_70009b69f8 and f_70009b81d0 | I |
| 0x7000b6ed2c | party state change: reads +0xebc, logs ChangeState | C |
| 0x7000b6eea0 | returns 0 unless f_7000939d18 flag set | I |
| 0x7000b6ef00 | returns 0 stub | I |
| 0x7000b6ef10 | reads state +0x58, then calls f_70009b69f8 chain | I |
| 0x7000b6f01c | resets fields +0x98 to +0xb1 and copies +0xb8 | I |
| 0x7000b6f058 | parses int argument then short guarded store | C |
| 0x7000b6f094 | parses int, calls f_70008dc780 and f_7000b70efc | C |
| 0x7000b6f120 | parses int argument, short guarded store | C |
| 0x7000b6f15c | reads state +0xa4 and +0xb8, calls f_7000b72740 | I |
| 0x7000b6f1d4 | guarded f_7000b72740 then f_70009b81d0 state check | I |
| 0x7000b6f230 | long string rebuild using strlen and memmove | C |
| 0x7000b70090 | iterates +0xb8 list calling f_70009b69f8 | I |
| 0x7000b70130 | list addition after f_70009b81d0 check | I |
| 0x7000b701d8 | constructor: base +0x830, clears +0xa8 to +0xb0 | I |
| 0x7000b70248 | vtable from +0x7c0, calls f_70009b81d0 and f_70015410b4 | I |
| 0x7000b7034c | destructor: releases via f_7000b70248 then frees this | C |
| 0x7000b70370 | slot 6 dispatch on arg 1, calls f_70009b8158 | I |
| 0x7000b70928 | reads global at +0x7e90 and calls f_7000889c18 | I |
| 0x7000b70978 | returns 2 or 3 from state dword +0xcc | I |
| 0x7000b709b0 | returns state dword +0xcc of f_70008dc780 object | I |
| 0x7000b709dc | returns 6 or state dword +0xcc | I |
| 0x7000b70a20 | large handler calling f_7000b70c1c and list updates | I |
| 0x7000b70c04 | tests flag bytes +0xb1 and +0xb2, clears fields | I |
| 0x7000b70e70 | increments counter +0x8 when f_70009b69f8 succeeds | I |
| 0x7000b70ec0 | returns 1 unless f_70008e0510 and +0xc8 both zero | I |
| 0x7000b70efc | builds string vector and calls f_7000b74f50 | C |
| 0x7000b711b0 | calls f_7000929604 on +0x350 then f_70009b81d0 | I |
| 0x7000b723bc | operates on +0x2b8 container then calls f_7000939bac | I |
| 0x7000b72430 | when state +0x58 is not 0xf, calls f_7000939bac | I |
| 0x7000b72488 | allocates 0x10 bytes into +0x2b8 container | I |
| 0x7000b72510 | sets flag +0xaf, returns dword +0xa0 | I |
| 0x7000b7259c | bounds-checked index into +0xb8 vector, 0x100 stride | I |
| 0x7000b725c0 | iterates +0xb8 records calling f_70009b69f8 | I |
| 0x7000b72680 | iterates +0xb8 records with zero initial index | I |
| 0x7000b72740 | widely called +0xb8 record walker | I |
| 0x7000b72840 | walks 0x18-byte +0xb8 records, returns first match | I |
| 0x7000b728b0 | returns first dword of last +0xb8 record | I |
| 0x7000b72910 | walks +0xb8 records with 0x18 stride, returns field | I |
| 0x7000b72a88 | reads +0xb8 vector then calls f_700092b498 | I |
| 0x7000b72d80 | checks player object then appends string using strlen | C |
| 0x7000b72fc0 | compares vector length +0xb8 against field +0x8 | I |
| 0x7000b7302c | sets dword +0xa0, rebuilds list via f_70009b8158 | I |
| 0x7000b730cc | calls f_700088e520, f_7000aa56c0 and f_7000898ac0 | I |
| 0x7000b73190 | stores flag byte at +0xb1+index, calls f_7000b732c8 | I |
| 0x7000b732c8 | reads object at +0xc00, tails f_7000df68c0 | I |
| 0x7000b733b0 | handler entry calling f_7000cd2d30 with table | I |
| 0x7000b734d0 | reads +0xb8 vector and +0x408 table, calls f_70018cd48c | I |
| 0x7000b73558 | reads field +0x78 then calls f_70009ec218 | I |
| 0x7000b73738 | copies string from +0xb8 record using strcpy | C |
| 0x7000b737a8 | forwards two args to f_7000939bac after state check | I |
| 0x7000b73804 | same state-guarded forwarding to f_7000939bac | I |
| 0x7000b73860 | guards on state +0x58 then calls f_7000b738c8 | I |
| 0x7000b738c8 | loads table when state +0x58 is 0xf, calls f_700076c6b0 | I |
| 0x7000b73974 | saves three args then calls f_7000939bac | I |
| 0x7000b739e0 | state +0x58 not 0xf guard then f_7000939bac | I |
| 0x7000b73a38 | same state +0x58 guard around f_7000939bac | I |
| 0x7000b73a90 | reads +0xa88 sub-object, tails f_7000b71bc4 | I |
| 0x7000b73afc | returns dword from +0xa88 sub-object of player | I |
| 0x7000b73b38 | reads player object and calls f_7000b73190 | I |
| 0x7000b73bc0 | reads field +0x8c0 and calls f_70008f5360 | I |
| 0x7000b73c10 | state +0x58 guarded f_7000939bac with two args | I |
| 0x7000b73c70 | string append using strlen and f_7000b73de0 | C |
| 0x7000b73de0 | adds record through f_70009b69f8 and f_70009a6de4 | I |
| 0x7000b74020 | rebuilds list via f_70008f54b4 and f_70008f5360 | I |
| 0x7000b7415c | state +0x58 guard then f_7000939bac, from ITEM_PICK | I |
| 0x7000b741bc | state +0x58 guard then f_7000939bac, from CAPT_CUR_PAGE | I |
| 0x7000b7421c | state +0x58 guard then f_7000939bac | I |
| 0x7000b7427c | when state +0x58 is 0xf reads +0x8f0, calls f_7000b738c8 | I |
| 0x7000b742d0 | player lookup then f_70008f54b4 and f_700089d4e0 | I |
| 0x7000b74380 | large string builder using strlen and memmove | C |
| 0x7000b74a14 | initialises record: clears +0xf8, sets +0x10 = 7 | I |
| 0x7000b74f50 | grows vector with memcpy, calls f_7000b74a14 | C |
| 0x7000b750c8 | slot 1 releases held allocation via f_7001541118 | I |
| 0x7000b76184 | toggles flag byte +0xa8 and returns 0 | I |
| 0x7000b762f4 | parses arg with atoi and strlen, sets flag +0x170 | C |
| 0x7000b76644 | calls f_7000b9c3a4 then returns 0 | I |
| 0x7000b77150 | reads object at +0xc00 and calls f_7000a136b0 | I |
| 0x7000b771b4 | constructor: base +0xcc0, sets +0xa8 = 1 | I |
| 0x7000b77238 | vtable from +0x338, tests byte +0x158, releases | I |
| 0x7000b77384 | destructor: releases via f_7000b77238 then frees this | C |
| 0x7000b77a00 | reads object at +0xc00 then long virtual dispatch | I |
| 0x7000b78230 | container slot 2: operator new then f_70008a8948 | I |
| 0x7000b78470 | reads +0x970 table byte then calls f_7001819cd0 | I |
| 0x7000b784fc | returns f_70009a5a08 flag when object exists | I |
| 0x7000b78600 | constructor: vtable from +0xf10, long body | I |
| 0x7000b78a18 | destructor: releases members then frees this | C |
| 0x7000b790fc | constructor: nested vtable, clears dword +0x98 | I |
| 0x7000b79134 | destructor: releases via f_7000b79130 then frees this | C |
| 0x7000b79a80 | sets floats at +0x64, registers with f_7000df0950 | I |
| 0x7000b79c2c | constructor: base +0x170 then f_70007e10f0 | I |
| 0x7000b79c60 | destructor: releases via f_7000b79c5c then frees this | C |
| 0x7000b7a934 | constructor: base +0x318, clears byte +0xa0 | I |
| 0x7000b7a974 | destructor: releases via f_7000b7a970 then frees this | C |
| 0x7000b7bad8 | forwards to f_7000b7c440 eligible_players then returns 0 | I |
| 0x7000b7baf0 | constructor: base +0x490, clears +0x98 and +0xa0 | I |
| 0x7000b7bb30 | destructor: releases via f_7000b7bb2c then frees this | C |
| 0x7000b7d7ac | constructor: base +0x608, stores vtable | I |
| 0x7000b7d7e0 | destructor: releases via f_7000b7d7dc then frees this | C |
| 0x7000b7ddec | memset 0x203 bytes and sets vtable from +0xb80 | C |
| 0x7000b7de08 | long handler: returns 0 on null arg, calls f_70008b84b0 | I |
| 0x7000b7e4cc | sets byte +0x209 = 1 when f_70006e0bd4 true | I |
| 0x7000b7e4fc | returns 0 stub | I |
| 0x7000b7e504 | virtual call through +0xc0 of f_70006cb5f0 object | I |
| 0x7000b7e550 | combines f_70006c67e0 and f_70006c6bdc results, masks 0xffff | I |
| 0x7000b7e5ec | virtual call through +0xc0 slot after lookup | I |
| 0x7000b7e650 | returns AND-NOT of two f_70006cb5f0-derived values | I |
| 0x7000b7e6d0 | reads record id 0x13, copies string when type 4 | C |
| 0x7000b7e7e8 | virtual call through +0x170 slot | I |
| 0x7000b7e824 | virtual call through +0xc0 slot after lookup | I |
| 0x7000b7e888 | parses int argument, compares result with 0 | C |
| 0x7000b7e8d8 | offset +0x330 lookup then calls f_7001878f48 | I |
| 0x7000b7e918 | guarded call f_7001878f48 with first argument | I |
| 0x7000b7e960 | string compare result via f_700187923c and strcmp | C |
| 0x7000b7e9dc | parses int, copies argument string with strncpy | C |
| 0x7000b7ea5c | calls f_70006e0d0c then f_70018450e8 and f_70005e6b40 | I |
| 0x7000b7ead0 | guarded f_70006e0cbc then f_70018450e8 | I |
| 0x7000b7eb38 | guarded f_70006e0cbc then tails f_700089b560 | I |
| 0x7000b7ed04 | allocates object with operator new, initialises via f_7000b7ddec | I |
| 0x7000b7ed7c | stores global at +0x860, returns whether non-null | I |
| 0x7000b7edac | releases object at +0x860 via vtable slot 1, tail f_7000ab6514 | I |
| 0x7000b7f00c | picks pointer by x1 (stride 0x100) or +0xc29 fallback, frees it | I |
| 0x7000b7f2f0 | clears halfword +0x98 then walks player table +0x6c0 via f_700181a6fc | I |
| 0x7000b7f450 | toggles flag +0x98, clears +0x99, sets state +0xb8 to 1 | I |
| 0x7000b7f948 | constructor: vtable from base+0xe28, stores x21 at +0xa0, clears +0xa8 | I |
| 0x7000b7f9b4 | destructor: releases +0xa8 via f_70008d9090, tail base dtor | I |
| 0x7000b7f9ec | deleting destructor: calls f_7000b7f9b4 then frees object | C |
| 0x7000b7fab0 | copies string-backed object at +0x1e8 via memmove and basic_string helper | I |

</details>
<details>
<summary>0x7000b80000 – 0x7000bbffff · 89 functions</summary>

| Address | Role | Tag |
|---|---|---|
| 0x7000b80070 | builds object from std::string argument, stores pointer at +0x10 | I |
| 0x7000b80170 | copies NUL-terminated argument string with strlen and memmove into +0x10 | C |
| 0x7000b80270 | builds roster-update request strings and calls f_7000b8037c | I |
| 0x7000b80bf0 | constructor: base ctor f_70007e0f90, vtable from +0xa18, clears +0x98 | I |
| 0x7000b80c28 | deleting destructor: calls f_7000b80c24 then frees object | C |
| 0x7000b81260 | loops x19 to 0x1e over player table +0x6c0, logs harvested positions | C |
| 0x7000b814a0 | toggles bit 0 of byte at +0xb0 | I |
| 0x7000b814b4 | calls f_7001824b74 with 0x13, then again with 2 if result is 8 | I |
| 0x7000b8284c | constructor: vtable from base+0xeb8, stores x21 at +0x98, clears +0xa0 | I |
| 0x7000b828b8 | destructor: frees +0xb8 via f_70015411f0, then base dtor | I |
| 0x7000b82904 | deleting destructor: calls f_7000b828b8 then frees object | C |
| 0x7000b846c0 | checks pointers +0x50 and +0x58 then tail-calls f_7000b86700 with 1,4 | I |
| 0x7000b84c30 | zeroes a 0x140-byte struct with memset then tail-calls f_7000b86700 | C |
| 0x7000b85200 | looks up player from LD32[x1] in +0x6c0 table, calls f_70018491d0 with 0xe | I |
| 0x7000b85860 | large roster routine calling five f_700184xxx helpers, tail f_70008f9b70 | I |
| 0x7000b86160 | looks up player index at +0x6c0, calls f_700181ad34, reads +0xb1 | I |
| 0x7000b86260 | sets up player from regular-season roster, logs failure via f_70008e4230 | I |
| 0x7000b86700 | takes a free player slot, logs out-of-players and invalid-position errors | C |
| 0x7000b86900 | iterates list at x0+0x78 calling f_700184e064 and f_700184baa0 | I |
| 0x7000b86b20 | iterates list at x0+0xf0 calling f_700184e064 and f_700184baa0 | I |
| 0x7000b86d40 | walks five-entry table at +0xf0 copying entries into output at x8 | I |
| 0x7000b87500 | validates player pointer, checks byte +0xa2, returns 0 | I |
| 0x7000b88188 | calls f_70008e4230 and returns 0 | I |
| 0x7000b881a0 | compares 2 bytes at x1+0x1ba then x1+0x73a via f_7001c1fc70 | I |
| 0x7000b88f9c | constructor: vtable from base+0xfb8, sets up string at +0x128 | I |
| 0x7000b8900c | destructor: destroys +0x148 subobject, tail base dtor f_70007e10f0 | I |
| 0x7000b8914c | deleting destructor: calls f_7000b8900c then frees object | C |
| 0x7000b89170 | vtable slot 6: copies buffer with memmove, calls f_70007df4cc | I |
| 0x7000b894a8 | vtable slot 7: calls f_70007df4d0 then dispatches virtual x4 | I |
| 0x7000b89f5c | returns f_70008e0510 result compared against zero | I |
| 0x7000b89f78 | checks global at +0xfd0 then calls f_7000a72c60, returns 0 | I |
| 0x7000b89fa0 | walks list at +0x698 calling f_7000a6d050 and f_7000011b50 | I |
| 0x7000b8a3b0 | compares field +0x24 of f_7000a6d050 result with 1 | I |
| 0x7000b8a4c0 | looks up entry in +0xda0 table, returns rotated bit flag | I |
| 0x7000b8a640 | calls f_7000a6d050 then f_7000a6edc0, reads byte +0x28 | I |
| 0x7000b8a840 | calls f_7000a6d050, f_7000a6c650, f_7000a6cb20 on +0xfd0 manager | I |
| 0x7000b8a8d0 | builds stack arguments, calls f_7000a6fd10 and f_7000a76130 | I |
| 0x7000b8aa00 | compares f_70009b6920 of object +0xa0 with 4 | I |
| 0x7000b8abb0 | constructor: vtable from base+0x250, clears +0x98, +0xa8, +0xb0 | I |
| 0x7000b8abf0 | destructor: releases string at +0x98, tail base dtor f_70007e10f0 | I |
| 0x7000b8ac9c | deleting destructor: calls f_7000b8abf0 then frees object | C |
| 0x7000b8b968 | reads key 'display' via f_7000b8c280 behind manager +0xfd0 | C |
| 0x7000b8b9d8 | reads 'SinglesChecksum' via f_7000a68398 from manager +0xfd0 | C |
| 0x7000b8bb0c | reads 'lock_description' then 'display' key 2 for object +0xb8 | C |
| 0x7000b8bb54 | ORs byte +0x98 with global +0x5f0 byte, clears the global | I |
| 0x7000b8bb78 | sets byte +0xb2 to 1 on manager at +0xfd0 | I |
| 0x7000b8bf78 | constructor: vtable base+0x4b8, clears +0x98, +0xa0, +0xc0 | I |
| 0x7000b8bfc0 | destructor: frees vector at +0xb8, tail base dtor | I |
| 0x7000b8c094 | deleting destructor: calls f_7000b8bfc0 then frees object | C |
| 0x7000b8cca0 | reads 'use_bar' and 'throw_hand' fields behind manager +0xfd0 | C |
| 0x7000b8cd20 | compares +0x48 of f_7000a6f894 result with 1 | I |
| 0x7000b8ce60 | writes index 3 into array at +0x98 via f_7000a70440 | C |
| 0x7000b8ceac | tests byte +0xb0 and copies x0+0xb1 through +0xc0 | I |
| 0x7000b8cf5c | returns whether +0x138 of manager at +0xfd0 is nonzero | I |
| 0x7000b8d3b4 | constructor: vtable base+0xc0, clears +0x98 through +0xe0 | I |
| 0x7000b8d410 | destructor: passes +0xd8 to f_70008d8f78, then base dtor | I |
| 0x7000b8d4ec | deleting destructor: calls f_7000b8d410 then frees object | C |
| 0x7000b8e684 | constructor: stores self+0x8 buffer, vtable base+0x118, tail f_700088e520 | I |
| 0x7000b8e6a8 | assigns from another object with f_7000b8ea70 and size 0x18 | I |
| 0x7000b8e720 | constructs string container: self+0x8 buffer, vtable base+0x118 | I |
| 0x7000b8e7c0 | assigns string: frees +0x28, allocates with f_700086fd0c | C |
| 0x7000b8e8a0 | destroys string: frees pointer +0x28 via f_70005b2da0 | C |
| 0x7000b8e918 | constructs temporary then calls f_7001541118 cleanup | I |
| 0x7000b8e944 | destructor-like: frees +0x28 then zeroes +0x0 pair | C |
| 0x7000b8e970 | forwards string contents past SSO flag to f_7000b8e990 | I |
| 0x7000b8e990 | assigns string: strlen, strcpy into buffer, frees old +0x28 | C |
| 0x7000b8ea70 | copy-assigns container at +0x8, compares size, calls f_70015410b4 | I |
| 0x7000b8ecb0 | compares string pointer +0x10 against SSO buffer, calls f_700086f780 | I |
| 0x7000b8efb8 | calls f_70009b6a1c and f_70015259e0 on object at +0x168 | I |
| 0x7000b8f09c | queries f_70008c9d68 after f_70008e0510, compares result with 4 | I |
| 0x7000b8f0d4 | constructor: vtable base+0x900, clears +0x98, +0xb8, +0xf0 | I |
| 0x7000b8f11c | deleting destructor: calls f_7000b8f8a8 then frees object | C |
| 0x7000b8f874 | releases object at +0x100 via virtual call, clears pointer | I |
| 0x7000b8f8a8 | destructor: frees +0xf8 buffer when flag +0xe8 set, base dtor | I |
| 0x7000b8f97c | deleting destructor: calls f_7000b8f8a8 then frees object | C |
| 0x7000b90608 | constructor: vtable base+0x158, tail f_7000aa617c with 5 | I |
| 0x7000b90648 | destructor: releases +0x98 via f_7000898990, tail base dtor | I |
| 0x7000b90688 | deleting destructor: calls f_7000b90648 then frees object | C |
| 0x7000b90838 | constructor: vtable from base+0xbf8, clears +0x98 pair | I |
| 0x7000b91168 | sets byte +0x770, clears +0x774, calls f_70016c6714 | I |
| 0x7000b9155c | large setup: reads 16-bit key, calls six f_70016xxxx helpers | I |
| 0x7000b91d9c | parses atoi of argument and adds it to byte +0xa9b | C |
| 0x7000b91e48 | computes +0xa9b minus 0xa when above 9, gated by +0xa70 | I |
| 0x7000b91e68 | returns byte +0x58 of object at +0x98 when +0xa68 set | I |
| 0x7000b91e90 | calls f_70008ca100 with +0xa0 subobject and +0x798 argument | I |
| 0x7000b91ed4 | reads 16-bit key via f_70008bb110 then calls f_70008bb4d0 | I |
| 0x7000b9291c | parses editor field with atoi then f_70007ade84 and f_7000b97c90 | C |
| 0x7000b930b0 | parses color id, adds atoi into byte +0x77c, handles Color names | C |
| 0x7000b93170 | compares editor state +0xa70 with 0, calls f_70007adf64 with 0xc | I |

</details>
