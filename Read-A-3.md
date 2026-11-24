_This page is generated from `work/map/index/` (and `work/map/saves/schema.json` for Save schema) by `tools/map_functions_doc.py`, built from the game's own code and saves with `tools/map_roles.py` and `tools/save_schema.py`. Edit the tool, not this page._

Region A, part 3 of 3: **1,924 functions** read from their own code (254 confirmed by a string or a named callee, 1,646 inferred from the operations, 24 guesses). These are leads, not verified facts; the audit is on [Read roles](Read-roles).

Rows are in address order and folded in 256 KB bands; open the band you need. The columns are the address, the role in plain words, and the tag that says how the reader justified it.

<details>
<summary>0x7000480000 – 0x70004bffff · 66 functions</summary>

| Address | Role | Tag |
|---|---|---|
| 0x70004b9c74 | builds 0x20-byte descriptor from +0x248, tails f_7000df0950 | I |
| 0x70004b9cf8 | constructs container with f_7000df0e34 and fills four fields | I |
| 0x70004ba010 | reads table at +0x280 via +0x2c8, tails f_70004b8f34 | I |
| 0x70004ba040 | reads table at +0x2d0 via +0x2c8, tails f_70004b9054 | I |
| 0x70004ba07c | reads table at +0x2d0 then tails f_70004b90d0 | I |
| 0x70004ba0b4 | allocates one byte at +0x288 and sets a flag | C |
| 0x70004ba0f0 | frees pointer at +0x288 and clears flag at +0x290 | C |
| 0x70004ba12c | returns pointer at +0x288 through out-param with null test | I |
| 0x70004ba15c | walks list via f_70004ba320 and updates two tables | I |
| 0x70004ba284 | checks byte at +0x998+0x44 then calls f_700066cdf0 | I |
| 0x70004ba320 | walks numbered list 1..n calling three update helpers | I |
| 0x70004ba3e4 | walks list f_70004ba320 then rebuilds through f_70007a381c | I |
| 0x70004ba4c0 | walks list then tails f_70007a381c with a success flag | I |
| 0x70004ba4ec | walks list and updates both f_70007a4c40 and f_70007a3a4c | I |
| 0x70004ba62c | parses count with atoi then forwards to f_70004ba4ec | C |
| 0x70004ba69c | maps four params into f_70007a3a90 and three helpers | I |
| 0x70004bb3b0 | big menu switch formatting text with snprintf and atoi | C |
| 0x70004bb884 | stores element from table at +0x68 via +0x60 | I |
| 0x70004bb8e0 | reads table at +0x378 via +0x2a8, tails f_70004b8f34 | I |
| 0x70004bb910 | reads table at +0x2b0 then builds descriptor for f_7000df0950 | I |
| 0x70004bc39c | constructs list node with f_7000df0e34 and three helpers | I |
| 0x70004bc494 | replaces object at +0x608, constructing via f_70004be0e8 | C |
| 0x70004bc4f0 | returns pointer at +0x480 through out-param, non-null flag | I |
| 0x70004bc514 | decrements refcount at +0x8 then frees object at +0x480 | C |
| 0x70004bc570 | initialises handle +0x28/+0x2a then calls f_7000464ebc | I |
| 0x70004bc5a0 | parses argument with atoi then applies four setters | C |
| 0x70004bc750 | calls f_7000464ebc and returns zero | I |
| 0x70004bc770 | reads RTTSTrainingFocusSelected key and sets focus fields | C |
| 0x70004bc884 | calls RTTSTrainingFocusAttrCAPMet helper and returns zero | C |
| 0x70004bc89c | tests 16-bit value at +0x5e0 against 0xffff | I |
| 0x70004bc8b4 | reads 16-bit id at +0x5e0 and calls f_7000462430 | I |
| 0x70004bc900 | reads option byte into local through f_70008bb110 | I |
| 0x70004bc940 | parses value with atoi and updates record at +0x5e0 | C |
| 0x70004bc9b8 | reads id at +0x5e0 then calls f_7000463110 | I |
| 0x70004bca04 | fetches object via f_70006cda04 then reads byte +0x2c | I |
| 0x70004bccc8 | writes 32-bit value at +0x20 of object from f_70006cda04 | I |
| 0x70004bcd74 | parses float with atof and applies it through f_70007d48bc | C |
| 0x70004bcee4 | parses index with atoi then walks table at +0xd98 | C |
| 0x70004bd04c | clears byte at +0x284 of object at +0xd98 | I |
| 0x70004bd070 | gates work on four predicate calls before acting | I |
| 0x70004bd0f0 | checks int at +0xb8 equals 0x78 then calls f_70004bd13c | I |
| 0x70004bd13c | vtable slot 12 builder creating menu rows via f_7000df0e34 | I |
| 0x70004be06c | reads pointer at +0x38 and clamps byte argument to 0xff | I |
| 0x70004be0e8 | initialises fields +0x8, +0x28, +0x2a then fills object | I |
| 0x70004be2cc | releases object at +0x308 then memsets the empty record | C |
| 0x70004be378 | queries object at +0x20 through f_700089e8c4, returns bit | I |
| 0x70004be3ac | computes difference of fields +0x220 and +0x218 | I |
| 0x70004be45c | computes span between +0x220 and +0x218, calls f_700089c720 | I |
| 0x70004be508 | computes span then calls f_700089c720 and f_7001824b74 | I |
| 0x70004be5bc | clamps byte argument below 9 and stores at +0x2b | I |
| 0x70004be5d0 | stores flag returned by f_70006cf3c4 at +0x2c | I |
| 0x70004be604 | virtual-calls slot +0x20 of object at +0x480 | I |
| 0x70004be630 | memsets record then fills it via four option setters | C |
| 0x70004beb0c | selects BottomShade widget 1 in Selection Box 2 | C |
| 0x70004bebc8 | selects BottomShade widget 2 in Selection Box 2 | C |
| 0x70004bec5c | selects BottomShade widget 3 in Selection Box 2 | C |
| 0x70004becf0 | increments counter at +0xfc then refreshes Selection Box 2 | C |
| 0x70004beda8 | selects BottomShade widget 5 in Selection Box 2 | C |
| 0x70004bee3c | selects BottomShade widget 6 in Selection Box 2 | C |
| 0x70004beed0 | selects BottomShade widget 7 in Selection Box 2 | C |
| 0x70004bef64 | selects BottomShade widget 8 in Selection Box 2 | C |
| 0x70004beff8 | selects BottomShade widget 9 in Selection Box 2 | C |
| 0x70004bf08c | selects BottomShade widget 10 in Selection Box 2 | C |
| 0x70004bf120 | selects BottomShade widget 11 in Selection Box 2 | C |
| 0x70004bf1b4 | selects BottomShade widget 12 in Selection Box 2 | C |
| 0x70004bf248 | selects BottomShade widget 13 then runs 1603 ops | C |

</details>
<details>
<summary>0x70004c0000 – 0x70004fffff · 403 functions</summary>

| Address | Role | Tag |
|---|---|---|
| 0x70004c0eac | recursively destroys child tree at +0xbc0, vtable slot 0 | I |
| 0x70004c1048 | destroys node then frees it in vtable slot 1 | C |
| 0x70004c106c | adjusts -0x8, destroys, frees, tails f_70004c10a0 | C |
| 0x70004c12e0 | refreshes widget at +8 gated by flag +0xe2 | I |
| 0x70004c1440 | reads vtable slot +0x20 of +0x2a0 then strncpy | C |
| 0x70004c14cc | dispatches +0x20 then +0x30 on object at +0x2a0 | I |
| 0x70004c1580 | returns +0x170 or +0x178 chosen by byte +0xe4 | I |
| 0x70004c15b4 | compares string key then repaints BottomShade widget | C |
| 0x70004c1db0 | resets byte +0xa8 and rebuilds menu through f_70004c8820 | I |
| 0x70004c5070 | walks container at +0x1c8 with 0x38 stride | I |
| 0x70004c6ba0 | advances frame counter and opens Leave_Tutorial window | C |
| 0x70004c7170 | loads tutorial XML Frontend/Tutorial/InGame/%s.xml once, guarded | C |
| 0x70004c7270 | opens tutorial XML for ol_RankedPlayNow and pushes dialog | C |
| 0x70004c7410 | computes step from counter +0xa4, tails f_70000e3b50 | I |
| 0x70004c74b0 | steps item counter at +0xa4 then updates list f_70000e3894 | I |
| 0x70004c768c | subtracts step from counter +0xa4, returns zero if negative | I |
| 0x70004c7724 | advances counter +0xa4 and scrolls list via f_700089d4e0 | I |
| 0x70004c79c0 | guards lock and inserts element via f_70018a38a0 | I |
| 0x70004c7ab0 | searches list at +0x210 by 32-bit key, frees node | C |
| 0x70004c7c20 | recursively frees binary tree children then the node | I |
| 0x70004c8040 | tree lookup comparing keys with memcmp | C |
| 0x70004c8150 | tree insert or lookup using memcmp comparisons | C |
| 0x70004c8460 | walks tree at +0x8 and dispatches a virtual slot | I |
| 0x70004c8678 | recursively destroys left and right children | I |
| 0x70004c86f0 | compares +0x8 key and recurses into both children | I |
| 0x70004c8820 | recursively destroys tree nodes through f_70015410b4 | I |
| 0x70004c8880 | rebalances tree with memmove then inserts via f_70004c8a64 | C |
| 0x70004c8a64 | copies 0x18-byte node fields and rebalances with memmove | C |
| 0x70004c8c80 | returns when node pointers equal, else calls f_70004c8db0 | I |
| 0x70004c8db0 | compares node keys at +0x19 and fixes tree links | I |
| 0x70004c8f90 | vector insert path with rebalance helper calls | I |
| 0x70004c91c0 | rebuilds vector at +0x0 and tails f_70004c933c | I |
| 0x70004c9350 | checks container at +0x10 and rebuilds its subtree | I |
| 0x70004c9480 | replaces object at +0xcb0 via f_70004cb934 Random | C |
| 0x70004c94dc | returns pointer at +0xda0 through out-param, non-null flag | I |
| 0x70004c9500 | decrements refcount then frees object at +0xda0 | C |
| 0x70004ca82c | returns field +0x168 when mode +0x30 equals 8 | I |
| 0x70004ca888 | returns field +0x16c when mode +0x30 equals 8 | I |
| 0x70004ca8e4 | enables widget, clears +0x172 and +0x378, calls f_700133fcc0 | I |
| 0x70004ca918 | disables widget and clears +0x177, calls f_700133fd90 | I |
| 0x70004ca944 | copies field +0x34 to +0x30, returns zero | I |
| 0x70004ca954 | parses attribute text with atoi and stores result | C |
| 0x70004ca9a4 | parses attribute with atoi and sets byte +0x172 | C |
| 0x70004caa04 | frees buffer at +0x148 and clears count +0x140 | C |
| 0x70004caa44 | clamps byte +0x140 to 0xa and indexes +0x150 | I |
| 0x70004caa74 | converts attribute text with atoi and stores it | C |
| 0x70004caabc | reads mode at +0x30, dispatches five setter helpers | C |
| 0x70004cac48 | acts only when mode +0x30 equals 3, calls f_70004cbe10 | I |
| 0x70004cacb8 | subtracts count at +0xcd0 from field +0x160 when positive | I |
| 0x70004cace8 | clears +0x168 and calls f_7001819dc0 when mode not 8 | I |
| 0x70004cad60 | parses attribute with atoi, skipping when zero | C |
| 0x70004cadcc | copies field +0x16c to +0x168, returns zero | I |
| 0x70004cade0 | clears byte +0x4a8 then formats id 0xd06 at +0x760 | I |
| 0x70004cb210 | creates element via f_700088fec0, parses id with atoi | C |
| 0x70004cb300 | fetches element from f_700088fec0 then resets fields | I |
| 0x70004cb378 | enables widget with args 1, 0xff, 0 via f_700133fcc0 | I |
| 0x70004cb39c | copies name into buffer when +0x4ac is set | C |
| 0x70004cb45c | chooses index from bytes at +0x420 and +0x720 | I |
| 0x70004cb494 | parses attribute with atoi and applies it | C |
| 0x70004cb540 | sets flag +0x8b4 and posts event 0x2bc | I |
| 0x70004cb578 | clears flag +0x8b4 and posts event 0x2bb | I |
| 0x70004cb5b4 | plays tutorial movie chosen by atoi index via f_7000892ae0 | C |
| 0x70004cb694 | copies movie path with strcpy and starts playback | C |
| 0x70004cb7a0 | starts movie via f_70008936a0 when path given | I |
| 0x70004cb8e0 | reads list at +0x20 and stores entry into out-param | I |
| 0x70004cbaac | clears flag +0x4ac then appends text with memmove | C |
| 0x70004cbbc4 | same clear-and-append path, tails f_70004cbcdc | C |
| 0x70004cbcdc | vtable destructor releasing object at +0x158, tails f_70008a6f34 | C |
| 0x70004cbd4c | reads pointer at +0x20 into *x1, returns non-null flag | I |
| 0x70004cbd70 | copies up to 0xff bytes into +0x178, clears byte +0x140 | I |
| 0x70004cbdd0 | clears state byte +0x150, qword +0x164, dword +0x16c | I |
| 0x70004cbde8 | if flag +0x171 set, tail-calls f_7000899ae4 on +0x20 | I |
| 0x70004cbe10 | string setup with strncpy/strcpy, calls f_70004cc7f0 and f_70013f1050 | I |
| 0x70004cc094 | if state byte +0x150 <= 2, tail-calls f_70004cc0b0 | I |
| 0x70004cc0b0 | builds strings in operator-new[] buffers, ends tail f_700089d4e0 | I |
| 0x70004cc42c | compares +0x164 with state byte +0x150 then dispatches virtual method | I |
| 0x70004cc7f0 | copies a string and allocates a buffer with operator new[] | I |
| 0x70004cca54 | replaces object at +0x9c0, allocates via operator new, calls f_70004cd6b0 | I |
| 0x70004ccab0 | returns pointer at +0x780, writing it to *x0 | I |
| 0x70004ccad4 | reads object at +0x780, decrements LD32[+0x5e8], frees it | I |
| 0x70004ccb34 | validates 16-bit value with f_70008bb110 then calls f_700041d7ec | I |
| 0x70004ccba0 | parses 8-bit index with f_70008bb110, applies f_70004cedd4 | I |
| 0x70004ccc80 | parse step: f_70008bb110, then f_70004cedd4, tail f_70004ccf84 | I |
| 0x70004cd6b0 | initialises +0x5e8=1, +0x5f0=0 then virtual call slot +0x38 | I |
| 0x70004cd764 | reads range +0x218/+0x220 of object at +0x600 | I |
| 0x70004cd810 | releases object at +0x600 then tail f_70004cdb34 | I |
| 0x70004cdb34 | resets fields +0x608, +0x5d8, +0x628 then tail f_70004cdff8 | I |
| 0x70004cdff8 | validates an index against vector at +0xb0 via f_70008bb110 | I |
| 0x70004ce048 | parses 16-bit index via f_70008bb110, passes it to f_70004cfb30 | I |
| 0x70004ce0dc | parses 16-bit index then f_70004cfb30 lookup | I |
| 0x70004ce160 | parses string with strtoul base 10, calls f_70004cf130 | I |
| 0x70004ce1b0 | parses string with strtoul base 10, then f_70004cf130 string handling | I |
| 0x70004cedd4 | bounds-checks byte index against vector at +0xb0, stores result | I |
| 0x70004cee08 | reads byte +0xc8 and vector +0xb0, calls f_7000419acc | I |
| 0x70004cee6c | reads byte +0xc8 and vector +0xb0, calls f_7000419aec | I |
| 0x70004ceed0 | bounds-checks byte +0xc8 against vector +0xb0, calls f_70004212ac | I |
| 0x70004cef70 | memsets 0x131 bytes at +0x98, clears +0xe0, tail f_70004cf470 | I |
| 0x70004cf0e4 | calls f_70007df4cc then virtual slots +0x58/+0x60, tail f_70007df4d0 | I |
| 0x70004cf130 | copies vector pointer +0xb0 into +0x8 and rebuilds via f_70004cf2c0 | I |
| 0x70004cf2c0 | iterates collection calling f_700041dae0 and f_700041db30 per item | I |
| 0x70004cf454 | compares byte +0x4 of *x2 with x1, returns less-than | I |
| 0x70004cf470 | clears string fields +0xc8 and +0x5d0, refills via strncpy | I |
| 0x70004cf664 | reads byte +0x1e of argument and counter +0x5d8, calls f_70004212ac | I |
| 0x70004cf77c | strcmp-driven record comparison, returns 1, tail f_70007e10f0 | I |
| 0x70004cf974 | destructor: installs vtable from +0x880, frees vector +0xb0 | I |
| 0x70004d02f0 | calls f_70004d06c0 then f_70004cf77c on two records | I |
| 0x70004d03d0 | loads records through three pointers and calls f_70004cf77c | I |
| 0x70004d04d0 | computes element count from pointer difference, then f_70004d03d0 | I |
| 0x70004d06c0 | calls f_70004d03d0 then orders entries via f_70004cf77c | I |
| 0x70004d2490 | maps codes 0xe/0x22 to table index, strncpy then f_70004d26dc | I |
| 0x70004d24dc | formats via f_70004701d8, dispatches through table +0x2e0 | I |
| 0x70004d2554 | swaps field +0xd30 of sub-object +0x2d8, tail f_70004b8eb8 | I |
| 0x70004d25ac | reads sub-object +0x118 field +0xd40, tail f_70004b8f34 | I |
| 0x70004d25dc | sets field +0x120 of +0x118 sub-object, tail f_70004b8eb8 | I |
| 0x70004d2654 | swaps field +0xd50 of sub-object +0x2e8, tail f_70004b8eb8 | I |
| 0x70004d26ac | reads sub-object +0x108 field +0xd60, tail f_70004b8f34 | I |
| 0x70004d26dc | reads field +0x110 of +0x108 sub-object with bool flag | I |
| 0x70004d2710 | sets field +0x110 of +0x108 sub-object, tail f_70004b8eb8 | I |
| 0x70004d28a0 | swaps field +0xd70 of sub-object +0x70, tail f_70004b8eb8 | I |
| 0x70004d2920 | swaps field +0xd90 of sub-object +0xc8, tail f_70004b8eb8 | I |
| 0x70004d2978 | reads field +0xe0 of +0xd8 sub-object with bool flag | I |
| 0x70004d29d4 | swaps field +0xdb0 of sub-object +0x128, tail f_70004b8eb8 | I |
| 0x70004d2a2c | swaps field +0xdc0 of sub-object +0x178, tail f_70004b8eb8 | I |
| 0x70004d2aac | swaps field +0xde0 of sub-object +0x1e8, tail f_70004b8eb8 | I |
| 0x70004d2b04 | reads field +0x240 of +0x238 sub-object with bool flag | I |
| 0x70004d2b60 | reads sub-object +0x248 field +0xe00, tail f_70004b8f34 | I |
| 0x70004d2b90 | reads field +0x250 of +0x248 sub-object with bool flag | I |
| 0x70004d2c14 | swaps field +0xe20 of sub-object +0x268, tail f_70004b8eb8 | I |
| 0x70004d2c6c | reads field +0x280 of +0x278 sub-object with bool flag | I |
| 0x70004d2cc8 | reads field +0x2c0 of +0x2b8 sub-object, tail f_70004b8fa0 | I |
| 0x70004d2cfc | calls virtual slot +0x70, then f_70008a78ac and f_70004bb910 | I |
| 0x70004d2de0 | builds item type 0x1a via f_7000aa617c, sets HideExtraInfo | I |
| 0x70004d3500 | large item setup: type 0x1a, strlen/memmove strings, f_700154104c | I |
| 0x70004d3a60 | builds node with +0x8=1, +0x10=0, +0x20 from +0xd48 | I |
| 0x70004d3ac0 | destroys member at +0x20 then tail f_70008a6f34 | I |
| 0x70004d3bac | sets up help description via f_70004d3c18 and f_700089c720 | I |
| 0x70004d3ccc | populates container from f_7000aa56c0 lookup, clears +0x38 | I |
| 0x70004d3f54 | writes vtable +0xe70+0x10 into +0x0, x1 into +0x8 | I |
| 0x70004d3fe0 | if flag +0xe90 set, counts entries via f_70007695b8 | I |
| 0x70004d40b0 | checks event type LD32[+0x26]&0x3f==0x1c, stores byte +0x401 | I |
| 0x70004d4290 | if flag +0xa9 set, builds text via f_700089d728, returns 2 | I |
| 0x70004d434c | if flag +0xe9 set, builds text via f_700089d728, returns 2 | I |
| 0x70004d4408 | if flag +0xa9 set, builds text then calls f_70008dc780 | I |
| 0x70004d4584 | returns whether byte +0xa8 is non-zero, tail f_70004d45b0 | I |
| 0x70004d5c00 | if +0x400 set and +0x3f7==5, calls f_700065272c | I |
| 0x70004d5cac | queries state f_70007a0458, reads input 0x13, sets f_70007a064c | I |
| 0x70004d5d10 | queries f_70018260f0, reads input 0x27, returns zero flag | I |
| 0x70004d5d44 | constructs HitZone panel: memset, f_70004d65a4, f_70007d52bc | C |
| 0x70004d5edc | constructs HitZone with operator new, f_70004d65a4, f_700183a6f4 | C |
| 0x70004d6084 | destructor: installs vtable from +0x4c0, frees, tail f_70007e10f0 | I |
| 0x70004d60cc | destructor: calls f_70004d6084 then frees this | I |
| 0x70004d61c8 | stores argument at +0x5d0, tail f_7000692524 on +0xe98 | I |
| 0x70004d61e0 | clears +0x400 and the +0x3f7 block, refreshes via f_7000667bd0 | I |
| 0x70004d6794 | reads object +0xa0 and field +0x7c, then f_70004d25ac and strncpy | I |
| 0x70004d6d88 | formats stat block from +0xa0 object, strncpy labels | I |
| 0x70004d7450 | sets +0x3f4=0xff, queries f_700077cd80 into +0x3f5 | I |
| 0x70004d7534 | if pointer +0x5d0 non-null, tail f_7000898990 with x1=0 | I |
| 0x70004d7ff0 | returns signed byte +0x71 per +0x72 when event type 0x1c | I |
| 0x70004d8020 | if flag +0x5d9 set, counts entries via f_70007695b8 | I |
| 0x70004d84cc | builds two-line text via f_700089d728, returns 2 | I |
| 0x70004d8578 | builds text then returns whether byte +0xab is non-zero | I |
| 0x70004d8654 | calls f_70008dc780 twice, compares LD32[+0xc0] with 4 | I |
| 0x70004da200 | if +0x493 set and +0x48a==5, calls f_700065272c | I |
| 0x70004da2ac | queries f_70007a0458, reads input 0x13, sets f_70007a064c | I |
| 0x70004da390 | constructs PlayerCardTab panel: memset, f_70004db000, f_70007d52bc | C |
| 0x70004da510 | constructs PlayerCardTab with operator new and f_70004db000 | C |
| 0x70004da690 | destructor: installs vtable from +0x548, frees, tail f_70007e10f0 | I |
| 0x70004da6d8 | destructor: calls f_70004da690 then frees this | I |
| 0x70004da91c | stores argument at +0xe38, tail f_7000692524 on +0x5e0 | I |
| 0x70004db724 | reads object +0xa0 and field +0x7c, then f_70004d25ac and strncpy | I |
| 0x70004dbd10 | large stats text build from +0xa0 object, tail f_70004dd508 | I |
| 0x70004dce5c | formats with snprintf into a new buffer, calls f_70004dd508 | I |
| 0x70004dcfc0 | frees entries with f_70004dd4dc, installs vtable from +0xc68 | I |
| 0x70004dd1c8 | advances lists +0x8/+0x248, subtracting float +0x254 | I |
| 0x70004dd2d0 | removes entries via f_70004dd4dc when +0x250 is negative | I |
| 0x70004dd31c | returns whether byte at *(*(x0+0x8)+0x18) is non-zero | I |
| 0x70004dd340 | writes pointer *(x0+0x8)+0x18 to *x1, returns 1 | I |
| 0x70004dd368 | writes pointer *(x0+0x8)+0x20 to *x1 then f_70004dd3c0 | I |
| 0x70004dd3c0 | advances byte offset +0x8 by itself, resets +0x0/+0x10/+0x20 | I |
| 0x70004dd4dc | bounds-checked read of pointer array +0x28 into *x2 | I |
| 0x70004dd508 | bounds-checked store into pointer array +0x28 at index x1 | I |
| 0x70004dd520 | scans list +0x0/+0x8, writes found entry to *x2, frees | I |
| 0x70004dd5ac | clears flag +0xcf and word +0xcd, returns 1 or 2 | I |
| 0x70004dd5d0 | queries f_7000d74ba4 then f_7000d76a4c, returns 1 | I |
| 0x70004dd62c | reads New_Save_Name via f_7000d7543c then virtual slot +0x58 | I |
| 0x70004dd6b8 | formats save name with %s%d, calls f_7000d7e58c | I |
| 0x70004dd770 | queries Road to the Show save then calls f_70004de290 | C |
| 0x70004dd820 | queries f_7000d779a8 and sets byte +0xcc=1 | I |
| 0x70004dd8b8 | queries f_7000d74f20 and sets byte +0xcf=1 | I |
| 0x70004dd92c | constructor: installs vtables at +0x0 and +0xa0 from +0xb10/+0xca8 | I |
| 0x70004dd950 | destructor: calls f_70004dd92c then frees this | I |
| 0x70004dd974 | returns 1 for ids 0x2e6 and 0x2e4 | I |
| 0x70004ddcbc | clears flag +0xcf and word +0xcd, returns 1 | I |
| 0x70004dddd0 | queries Road to the Show flag via f_7000d74ba4 and f_70004ddffc | C |
| 0x70004ddf40 | clears 0x40 bytes at +0xe44 then strncpy up to 0x7f | I |
| 0x70004ddf84 | queries f_7000d74ba4 then f_7000d77948, returns result | I |
| 0x70004ddfbc | queries f_7000d74ba4 then f_7000d77960 | I |
| 0x70004de290 | formats transaction text with %s and %s %s, calls f_70008a78ac | I |
| 0x70004de4f4 | resolves via f_7000aa60e4 then calls f_70005e6830 | I |
| 0x70004de568 | resolves via f_7000aa60e4, f_70005e69d0, calls f_70004de764 | I |
| 0x70004de764 | matches name with strcmp among f_7000df0e34 results | I |
| 0x70004dea7c | constructor: vtable from +0xb10, ST32[+0x98]=0, memset fields | I |
| 0x70004debd4 | looks up object at +0xea0 by id 5 via f_7001340950 | I |
| 0x70004dec18 | validates 16-bit field at +0x9d50 via f_70008bb110 | I |
| 0x70004dec80 | reads byte +0x9d51, tests it against 4 and low 2 bits | I |
| 0x70004ded20 | state step on byte +0x9d51 then virtual dispatch | I |
| 0x70004def28 | sets state +0xc8=3 and calls f_7000d7e040 with 2 | I |
| 0x70004def60 | sets state +0xc8=1 and calls f_7000d7e040 with 0 | I |
| 0x70004def98 | save-name dialog: f_7000d7d984 then f_7000699b8c | I |
| 0x70004df160 | if +0xcf set, runs f_7000d76790 and f_7000699b8c dialog | I |
| 0x70004df300 | dialog flow: f_7000d7d984 then f_70007accbc and f_70007ad8bc | I |
| 0x70004df4fc | if +0xcf set, opens message via f_70007accbc, returns 1 | I |
| 0x70004df634 | sets +0xc8=1, clears +0xcd, calls f_7000d7d984 | I |
| 0x70004df6ac | parses atoi string then f_7000d7d984, validated by f_70008bb110 | I |
| 0x70004df780 | atoi then sign-extends the low 16 bits, calls f_7000d7d984 | I |
| 0x70004df870 | parses atoi string then tail f_70004dd92c | I |
| 0x70004dfd00 | destructor: calls f_70004dfc58 then frees this | I |
| 0x70004e00d4 | memcmp/memcpy of 0xce40-byte block at +0xd0 under lock | I |
| 0x70004e02c4 | clears dword at +0x9d55 then calls f_70004e04a4 on +0x19d58 | I |
| 0x70004e04a4 | locks and walks list at +0xe20, tail f_7000573d04 | I |
| 0x70004e0630 | locks and walks list at +0xe20, returns found node | I |
| 0x70004e07e0 | allocates 0x188-byte node into +0xe20 list under lock | I |
| 0x70004e0ef8 | rebuilds widget from +0x6c0 data, memsets scratch space | I |
| 0x70004e1254 | sends message 0x25c via f_70005e6b40 reading counter at +0xba8 | I |
| 0x70004e134c | sends message 0x25a with byte +0x9e0, checks +0xa8 | I |
| 0x70004e13c8 | tests counter at +0xb28 for the value -1 | I |
| 0x70004e13e0 | compares flag +0x44 of +0x6c0 object with byte at *(x9+0x48) | I |
| 0x70004e1820 | releases object at +0x778 via f_7000f343f4, then f_70005e85a0 | I |
| 0x70004e1958 | if pointer +0xaa8 non-null, calls f_7000f32490 with 0x64 | I |
| 0x70004e1a68 | queries keys 1 and 7, stores result at +0x9d8 | I |
| 0x70004e1b08 | calls f_70004e5cf4 and returns 0 | I |
| 0x70004e1b20 | returns counter +0xcc minus 1 when below 8, else 0 | I |
| 0x70004e1b34 | if +0xd0 within [0,+0xcc), calls f_70008bb1a0 | I |
| 0x70004e1b68 | validates via f_70008bb110 and sends when counter +0xb28 != -1 | I |
| 0x70004e1c70 | clears flag +0x9e1, returns 1 if it was set | I |
| 0x70004e1c8c | validates 16-bit field via f_70008bb110 when argument non-null | I |
| 0x70004e1cfc | sets +0x9f8=0x101, +0x9e8=1, sends message 0x257 | I |
| 0x70004e1d3c | sets counter +0xba8 to 5, clears +0x9f9, message 0xb4 | I |
| 0x70004e1d88 | clears struct +0x9fc..+0xa14 then calls f_70017a0b4c | I |
| 0x70004e1e00 | queries f_70008898c4 then f_7000d543b4 and f_70004e7b18 | I |
| 0x70004e2544 | if state +0x788==3, clears +0x778/+0x780, returns +0xe4 | I |
| 0x70004e2594 | atoi argument into byte +0x9fc | I |
| 0x70004e25e4 | atoi argument then clears byte +0x9fc | I |
| 0x70004e2630 | atoi argument then returns dword +0xa00 | I |
| 0x70004e2678 | atoi argument then returns whether the field is non-zero | I |
| 0x70004e26c8 | atoi argument then returns byte +0xa10 | I |
| 0x70004e2710 | atoi argument then returns byte +0xa14 | I |
| 0x70004e2758 | bounds-checked lookup in dword table +0xac by index +0xcc | I |
| 0x70004e2788 | compares count at +0xbcf8, decrements counter +0x9e4 | I |
| 0x70004e27b4 | indexes 16-bit table at +0xbcf8 by counter +0x9e4 | I |
| 0x70004e2af8 | resolves position name via f_70004e712c, default NONE | C |
| 0x70004e2bd0 | selects PlayerCard widget by kind 2, calls f_70004d7550/f_70004d76d0 | C |
| 0x70004e2cb4 | opens BoxScore panel, reads LD32[+0xc] of handle +0xda0 | C |
| 0x70004e2d00 | if pointer +0xa18 set, walks it via f_700088e520 and f_700086dadc | I |
| 0x70004e334c | large update loop over list, dispatches f_700181a6bc/f_700181c83c | I |
| 0x70004e40d8 | constructor: operator new, vtable, ST32[+0x788]=0, tail f_70007e10f0 | I |
| 0x70004e4484 | destructor: calls f_70004e4440 then frees this | I |
| 0x70004e47f0 | clears field +0xa1a8 of object +0x9d0, memsets members | I |
| 0x70004e4988 | copies string of length from +0xa20 object with memcpy | I |
| 0x70004e4a2c | updates widget +0xbb8, copies byte +0x9f9 to +0xa14 | I |
| 0x70004e4ae8 | compares argument with 3, reads byte +0x9e2 of widget +0xbb8 | I |
| 0x70004e4dcc | reads dword +0xbcf4 of object +0x9d0, calls f_70017a0c80 | I |
| 0x70004e4e40 | stores 5 at +0x9d8 of widget +0xbb8 | I |
| 0x70004e4e58 | tail f_70004e5000 on pointer at this+0x58 | I |
| 0x70004e4e70 | queries input 0x25 via f_70018688e4, calls f_70013402e0 | I |
| 0x70004e4ecc | sends message 0x118 with three bytes and two dwords | I |
| 0x70004e4f08 | sends message 0x114 with a two-byte payload | I |
| 0x70004e4f40 | tail f_7000dced40 on dword table entry +0x978[x0] | I |
| 0x70004e4f50 | packs four stack arguments and calls f_70005e6b40 with selector 0x115 | I |
| 0x70004e4f8c | packs two byte arguments and calls f_70005e6b40 with selector 0x259 | I |
| 0x70004e4fc0 | packs three arguments and calls f_70005e6b40 with selector 0x117 | I |
| 0x70004e5900 | memsets then calls layout helpers f_700184e4bc and f_700183e8e0 for UpdateInningOver | I |
| 0x70004e5cf4 | SwitchMode handler: tests byte +0x9e1 then rewrites mode word at +0xac | I |
| 0x70004e6350 | builds sub-widget at object+0x998 and returns 1 on the empty path | I |
| 0x70004e64a0 | releases sub-widget at +0x998, calls f_70017b641c and layout helpers | I |
| 0x70004e65c4 | compares caller state with 0x1d and dispatches UpdateInningOver cases | I |
| 0x70004e6cd0 | memsets and initialises the panel at object+0x7d0 | I |
| 0x70004e6f40 | large widget rebuild: memset, layout calls, then f_70000e3894 and f_70004e7b18 | I |
| 0x70004e7b18 | reads pointer at +0x9d0 and dispatches the GameOver submenu via f_70004e7be4 | I |
| 0x70004e84b0 | sprintf-formats a label and fills a GameOver menu entry | I |
| 0x70004e8814 | compares bytes at +0x9d and +0x9c and returns a boolean | I |
| 0x70004e8834 | when byte +0x9c is set, forwards object at +0x778 to f_7000f2c344 | I |
| 0x70004e886c | guards on byte +0x9c then calls f_7000ab0188 and f_7000aaec58 | I |
| 0x70004e88cc | strtouls the argument then stores 0x64 into byte at +0x99 | I |
| 0x70004e8928 | parses argument, compares 3 with the word at +0xcd0 object+0x18 | I |
| 0x70004e89b4 | strtouls the argument then stores 0x7 into byte at +0x9b | I |
| 0x70004e8a10 | flips the byte flag at +0x98 between 1 and 0 | I |
| 0x70004e8a28 | writes 1 through the pointer at +0xb28 | I |
| 0x70004e8a40 | loops 0xa8 times allocating 0x80-byte entries via f_70008b84b0 | I |
| 0x70004e8b90 | walks the list at object+0xda0 comparing entries | I |
| 0x70004e8c60 | BoxScore layout: fills rows and rebuilds attributes via f_70004e8a40 | I |
| 0x70004eb458 | stores three arguments through pointers at +0xb30, +0xb18, +0xb20 | I |
| 0x70004eb480 | assigns or clears the pointer at object+0x620 | I |
| 0x70004edf84 | null-guarded record formatter calling f_7000480d58 for a coloured label | I |
| 0x70004ee020 | queries setting 0x13 and tests it against 1 and 5 | I |
| 0x70004ee0f0 | reads the list at +0xda0 and formats a float with %1.2f | C |
| 0x70004ee204 | formats two floats with %1.2f then hands off to f_70004ee8ac | C |
| 0x70004ee8ac | vtable slot 9 update: begins layout with f_7000df0e34 and walks children | I |
| 0x70004eee14 | BoxScore row setup on object+0x6b40 via f_7000f36cd8 | I |
| 0x70004ef110 | destructor: calls f_70007e10f0 then frees the object | I |
| 0x70004ef4f0 | resets vtable from +0x290, unlocks mutex, frees child at +0x8 | I |
| 0x70004ef550 | destructor: calls f_70004ef4f0 then frees the object | I |
| 0x70004ef668 | watches flag at +0x30 and notifies via f_70004dd520 | I |
| 0x70004ef75c | copies counter +0x1c to +0x18 then calls f_70004ef668 | I |
| 0x70004ef798 | virtual dispatch: tests +0x30 then tail-calls slot at +0x20 | I |
| 0x70004ef818 | creates a 0x28-byte item and populates the list via f_70008b84b0 | I |
| 0x70004ef8f8 | snapshots a counter and calls f_70004ef668, tolerating a null argument | I |
| 0x70004ef944 | guards on +0x30 and invokes the child virtual slot at +0x20 | I |
| 0x70004efa28 | vtable slot 10: stores x9 and forwards to f_70018a38a0 | I |
| 0x70004eff60 | parses an integer argument and stores it via f_7001819d80 | I |
| 0x70004f0030 | maps byte +0xb7 in range 2..10 to an index 1..9 | I |
| 0x70004f0050 | reads pointer at +0x970, clamps the value and stores it | I |
| 0x70004f037c | parses argument, validates via f_700065f168, returns 2 on mismatch | I |
| 0x70004f0410 | validates a parsed integer through f_700065feb0 and stores it | I |
| 0x70004f060c | reads object at +0x970 and applies the setting via f_700181a680 | I |
| 0x70004f06b0 | atoi argument then stores the value through f_700181a678 | I |
| 0x70004f0728 | atoi argument then sets a value compared with byte +0xb7 | I |
| 0x70004f07a0 | validates a value bounded by 0x1d from f_700185c420 | I |
| 0x70004f07dc | atoi argument then compares it with the byte at +0xb7 | I |
| 0x70004f085c | looks up an entry via f_7001080700 and dispatches offset 0xb | I |
| 0x70004f08cc | calls f_70007c84e8 and returns 0 | I |
| 0x70004f08e4 | guarded static init: acquire, register via f_70005485d0, release | C |
| 0x70004f0980 | guarded static init of a second list via f_70005485d0 | C |
| 0x70004f0a18 | strtouls argument, validates via f_700065feb0, stores with f_7001819d80 | I |
| 0x70004f0b1c | toggles the byte flag at +0xb9 between 0 and 1 | I |
| 0x70004f0b3c | sorts a table with qsort after packing four key constants | I |
| 0x70004f180c | vtable slot 9 update: layout begin, f_70004a17fc, layout end | I |
| 0x70004f19f0 | destructor: calls f_70007e10f0 then frees the object | I |
| 0x70004f1b74 | checks f_700066cdf0 and f_700183ac6c and returns a boolean | I |
| 0x70004f1bd4 | parses an integer argument with atoi and returns it | I |
| 0x70004f1e7c | resolves name 0xd06 under pointer +0x6c0 then calls f_7000405808 | I |
| 0x70004f2408 | vtable slot 9 update: layout plus two entry lookups via f_700045dd24 | I |
| 0x70004f2a1c | looks up a named entry with f_700045dd24 and tests it | I |
| 0x70004f2a7c | resolves a named entry via f_700045dd24 and f_700045dde0 | I |
| 0x70004f2ae4 | ten-way switch on f_70004205e4 result selecting a message | I |
| 0x70004f2c28 | constructor: clears +0x98 and +0x1a5 then tail f_70007df4d0 | I |
| 0x70004f33a4 | destructor: calls f_70007e10f0 then frees the object | I |
| 0x70004f4110 | copies a label with strncpy and duplicates count-1 entries | I |
| 0x70004f41d8 | destructor: sets vtable from +0x5d0, frees list at +0xb0 | I |
| 0x70004f43a4 | maps value at +0x98 in 0x87..0x9a to 1 or 2 | I |
| 0x70004f43dc | sets +0x98 from the list at +0xa8/+0xb0 | I |
| 0x70004f444c | calls f_70008bb110 for a 16-bit id then loads +0xb8 | I |
| 0x70004f458c | vtable slot 9 layout pass: begin, children, end | I |
| 0x70004f46c0 | slot 6 rebuild: frees children then tail-calls f_70007df4d0 | I |
| 0x70004f4a80 | slot 0 destructor: vtable from +0x6d8, frees child at +0xb8 | I |
| 0x70004f4b20 | slot 1 destructor: releases child at +0xb8 then tail f_70004f4d34 | I |
| 0x70004f4d34 | queries setting 0x13, when equal 4 resolves name 0xd06 | I |
| 0x70004f4d88 | clamps +0x98 between 1 and 2 then calls f_70004f54c0 | I |
| 0x70004f51f4 | slot 9 layout: begin, then f_70003fece0 and f_70003fdd74 | I |
| 0x70004f5444 | constructor: vtable from +0x710 then memset of 0x398 bytes | I |
| 0x70004f54c0 | fills the list at +0x10c0 with strncpy and calls f_70004f61f0 | I |
| 0x70004f5698 | clears +0x10c0 and +0x11cc then calls builder f_70004fb1c0 | I |
| 0x70004f5a90 | sorts rows with qsort then formats them via f_7001843da0 | I |
| 0x70004f5be8 | destructor: calls f_70007e10f0 then frees the object | I |
| 0x70004f61f0 | string-keyed table rebuild using strcmp/strcpy and the f_70004f6f00 family | I |
| 0x70004f6f00 | compares keys with strcmp, copies with strcpy, calls f_70004f7790 | I |
| 0x70004f71b0 | matches a key with strcmp and copies its label with strcpy | I |
| 0x70004f74e0 | keyed lookup with strcmp then rebuild via f_70004f71b0 and f_70004f6f00 | I |
| 0x70004f7790 | strcmp and strcpy key helper for the row rebuild group | I |
| 0x70004f79a0 | large table builder: strcpy rows and call f_70004f8ca0 and f_70004f9010 | I |
| 0x70004f8ca0 | copies a row with strcpy then calls f_70004f9770 | I |
| 0x70004f9010 | reads the 16-bit field +0x106 and writes a formatted row | I |
| 0x70004f9430 | row dispatcher: strcpy then f_70004f9010, f_70004f9770, f_70004f8ca0 | I |
| 0x70004f9770 | reads 16-bit field +0x108 then calls f_70004f9010 and strcpy | I |
| 0x70004f9a10 | second table builder mirroring f_70004f61f0 via the f_70004fa9d0 family | I |
| 0x70004fa720 | strcpys a row then calls the f_70004fafb0 comparator | I |
| 0x70004fa9d0 | compares bytes at +0x104 then copies the label with strcpy | I |
| 0x70004fad00 | row rebuild: strcpy then the f_70004fa9d0 and f_70004fafb0 pair | I |
| 0x70004fafb0 | compares byte +0x104 then calls f_70004fa9d0 and strcpy | I |
| 0x70004fb1c0 | third table builder using the f_70004fc190 family and strcpy | I |
| 0x70004fbee0 | strcpys a row then calls the f_70004fc770 comparator | I |
| 0x70004fc190 | compares words at +0x106 then strcpys the label | I |
| 0x70004fc4c0 | row rebuild dispatching to f_70004fc190 and f_70004fc770 | I |
| 0x70004fc770 | compares word +0x106 then calls f_70004fc190 and strcpy | I |
| 0x70004fc97c | calls f_70008bb110 for a 16-bit id then tests byte +0xa5 | I |
| 0x70004fc9cc | fills a 16-bit out-param via f_70008bb110 and returns 0 | I |
| 0x70004fca0c | reads +0xa7/+0xaa bytes and calls f_7000414480 on the +0xab array | I |
| 0x70004fca5c | atoi argument then stores it into byte +0xaa | I |
| 0x70004fca90 | jump table on byte +0xaa (0..3) calling f_700043db00 | I |
| 0x70004fcb50 | mode handler on +0xaa: resolves 0xd06 and calls three update helpers | I |
| 0x70004fd8a8 | maps byte 0..4 to index+0xf then tails f_7000416b40 | I |
| 0x70004fd8ec | constructor: clears +0xa3, +0xab, +0xa7 then tail f_70007df4cc | I |
| 0x70004fd954 | jump table on byte +0xaa calling f_7000400f58 | I |
| 0x70004fda10 | resolves name 0xd06 under +0x760 and calls f_7000400db4 | I |
| 0x70004fdbd8 | branches on byte +0xaa equal to 1 or 3 then calls f_7000400c94 | I |
| 0x70004fdc70 | destructor: calls f_70007e10f0 then frees the object | I |
| 0x70004fe3c4 | slot 9 row layout formatting %d - %d via f_70004fe690 | C |
| 0x70004fe7b4 | constructor: memset 0x240 bytes, vtable from +0x7c0 | I |
| 0x70004fe820 | clears the 0x240-byte table at +0x98 and fills it | I |
| 0x70004fe9e0 | destructor: calls f_70007e10f0 then frees the object | I |
| 0x70004fefe4 | checks flag at +0x990 then tails f_70004ff390 with 0x66 or 2 | I |
| 0x70004ff068 | checks flag at +0x990 then tails f_70004ff390 with 0x1f or 0x32 | I |
| 0x70004ff0e8 | clears through f_70000a8220 then calls update f_70004ff254 | I |
| 0x70004ff254 | slot 9 update: layout, setting 0x13 test, f_70004ff390 | I |
| 0x70004ff390 | stores an option id via f_7001819d80 after testing byte at +0x48 | I |
| 0x70004ff494 | destructor: calls f_70007e10f0 then frees the object | I |
| 0x70004ff618 | when byte +0x270 is 0xa, formats %s %s from +0x7a8 | C |
| 0x70004ff65c | reads byte +0x270 and passes it to f_700075f080 | I |
| 0x70004ff694 | atoi argument then sets end_date_selected via f_700075e64c | C |
| 0x70004ff734 | builds ordinal date text with snprintf using %s%dth | C |
| 0x70004ffb78 | sets a seven-entry constant table at object+0x1e4 | I |
| 0x70004ffd70 | destructor: calls f_7000c0d028 then frees the object | I |
| 0x70004ffef4 | constructor: zeroes +0xc0..+0xf0, sets +0x100 to 0xb | I |

</details>
<details>
<summary>0x7000500000 – 0x700053ffff · 198 functions</summary>

| Address | Role | Tag |
|---|---|---|
| 0x70005000f0 | layout pass: begin, f_7000df0ed0, end | I |
| 0x70005001ec | iterates the container at +0x96d8 with f_7000d77d64 and f_7000d7d180 | I |
| 0x700050043c | tests the dword at +0x96d8 against range 5..7 | I |
| 0x700050047c | slot 9 layout plus guarded static init via f_70005485d0 | I |
| 0x7000500660 | allocates a 0xcb20-byte object, vtable from +0xa40, calls f_70004ffef4 | I |
| 0x7000500858 | memsets the large region from +0x98 up to +0x19000 | I |
| 0x7000500db8 | destructor: calls f_70007e10f0 then frees the object | I |
| 0x7000501000 | operator new node linked into the list at +0x2f8 | I |
| 0x700050105c | releases the reference-counted object at +0x758, frees at zero | I |
| 0x70005010b8 | parses a string argument with strtoul and copies it with strncpy | I |
| 0x7000501180 | decrements counter +0xac and emits a UI item via f_7000df0950 | I |
| 0x7000501284 | initialises a list node: count 1 at +0x8, zero +0x10 and +0x18 | I |
| 0x700050164c | initialises a node then calls f_70008a6f34 and f_7000501678 | I |
| 0x700050175c | initialises a 0x202c-byte object: arg at +0x2020, clears flag | I |
| 0x7000501930 | atoi argument then memsets a buffer when it is non-zero | I |
| 0x70005019a0 | atoi argument, branches on dword +0x2030 equal to 2 | I |
| 0x7000502890 | render pass calling f_700183a0b0 and f_7000658704 between layout calls | I |
| 0x7000502b3c | links new nodes into the free list at +0xfb8 | I |
| 0x7000502bb0 | releases the reference-counted object at +0xbb0 | I |
| 0x7000502c10 | parses a non-negative integer argument with atoi | I |
| 0x7000502ca0 | atoi then rejects a negative value before storing it | I |
| 0x7000502d24 | empty stub returning 0 | H |
| 0x7000502d2c | empty stub returning 0 | H |
| 0x7000502fc4 | emits UI element 0x274 with three arguments via f_70005e6830 | I |
| 0x7000503040 | builds a path label with strcpy/sprintf/strcat then calls f_700089d4e0 | I |
| 0x7000503b0c | dispatches ids 0x274..0x276 to Goal Complete, Message Received, New Goal | C |
| 0x7000503b60 | slot 0 destructor: vtable from +0xfc0, frees via f_70008a6f34 | I |
| 0x7000503bd8 | slot 1 destructor: restores vtable +0xfc0 and frees children | I |
| 0x7000503f80 | grows a vector: operator new, strcpy entries, frees the old block | I |
| 0x70005042f8 | guards null and index below 1 then layout begin and end | I |
| 0x7000504354 | queries setting 0x1c then calls f_7000455dc0 and f_70018450e8 | I |
| 0x7000504550 | checks id 0xf then copies a label via strncpy and f_70004d2cc8 | I |
| 0x7000504e80 | appends std::to_string output to a buffer with strcat | C |
| 0x7000505190 | copies an RBI label with strncpy and tails f_7000505280 | I |
| 0x7000505280 | forwards a UI item at +0xe78 to f_7000df0950 | I |
| 0x70005054ac | allocates a 0x50-byte object, vtable from +0x390, sets +0x28 | I |
| 0x70005054fc | destructor: calls f_70005054f8 then frees the object | I |
| 0x7000505520 | locks memory-pool mutexes, guarded global init, calls f_70018a9580 | I |
| 0x70005056fc | empty stub returning 0 | H |
| 0x7000505710 | hash-indexed lookup: rotates a byte then indexes the table at +0x78 | I |
| 0x70005058f0 | strncpy copy that handles the trailing-newline case | I |
| 0x70005059c0 | inserts text into a buffer with memmove | I |
| 0x7000508190 | clears the chat-table state block with memset then fills rows | I |
| 0x70005087d0 | null-guarded row lookup that calls f_7000505a70 | I |
| 0x70005088e0 | adds x2 to the write offset at +0xc and returns +0x10 | I |
| 0x7000508900 | advances buffer offset +0xc, reallocating past the size at +0x8 | I |
| 0x7000508980 | packs a profiler row and calls f_7000505a70 | I |
| 0x7000508c30 | null-guarded compare then calls f_7000505a70 for a row | I |
| 0x7000508d50 | formats a name string then adds a row via f_7000508c30 | I |
| 0x7000508e00 | reads a context pointer then adds a row via f_7000508c30 | I |
| 0x7000509310 | hash-table bucket walk with an inline assertion | I |
| 0x7000509510 | hash lookup then calls f_7000509388 for the found entry | I |
| 0x70005095c0 | ORs bit 0 into the dword at +0x3fec and clears +0x3ff0 | I |
| 0x70005095e0 | packs four byte fields into x0 and calls f_7000509648 | I |
| 0x70005099b0 | memcpys a block then writes a 2 by 1 pair at +0x8 | I |
| 0x7000509b40 | memcpys node data and compares tree fields around offset 0x40d0 | I |
| 0x700050a250 | measures a string then draws it with the %*s%.*s format | C |
| 0x700050a5e0 | draws a text row with %*s%.*s after strlen | C |
| 0x700050a740 | draws a tree row: size query then f_7000524994 | I |
| 0x700050abc0 | tree-node render: size pass then draw via f_700050a740 | I |
| 0x700050b540 | renders a property-grid cell via f_7000521f40, asserts at 0x41c0 | I |
| 0x700050c4b0 | copies text into a draw buffer, resets +0x400, grows from +0x3f8 | I |
| 0x700050d6d0 | resolves a draw-list entry via +0xf08 then calls f_700050d910 | I |
| 0x700050d910 | memcpys vertex data into the 0x54a0-byte structure | I |
| 0x700050dc10 | compares the window pointer at +0x30 and the flags mask 0x1400 | I |
| 0x7000514490 | reads global+0xf08, tests flag +0x3f84, continues at 0x7000514700 | I |
| 0x70005147e0 | loads float +0x274 from object +0x3f30, tests pointer +0x1c8 | I |
| 0x7000518a80 | copies a block with memcpy after reading object +0x348 | I |
| 0x7000519530 | calls f_700050c13c and memcpy, stores result at +0x108 | I |
| 0x7000519650 | calls f_700050c258 and memcpy, stores result at +0x108 | I |
| 0x7000519770 | adds floats, zeroes +0x118, calls f_700050bd90 and memcpy | I |
| 0x700051a020 | writes int pairs 1,2 and 0,1 to output struct, subtracts floats | I |
| 0x700051bc10 | tests float argument against zero, reads +0x348 global | I |
| 0x700051cb40 | serialises buffer to file with fwrite after memcpy | I |
| 0x70005212f8 | checks field +0xac below 2, calls f_70005215b0 and memcpy | I |
| 0x7000521f40 | copies two pointer arguments via memcpy, calls f_7000521d74 | I |
| 0x70005220c0 | compares words at +0x68, calls memcpy and f_7000521e54 | I |
| 0x70005221cc | iterates 0x38-byte records at +0x8, copies via memcpy | I |
| 0x7000523100 | computes angles with acosf and copies vectors via memcpy | I |
| 0x7000523520 | converts angle with cosf and sinf into a vector | I |
| 0x7000523740 | compares value at +0x78 with 0.5, calls f_7000523100 | I |
| 0x700052381c | angle-to-vector conversion with cosf and sinf, calls f_7000523100 | I |
| 0x700052433c | tests high byte of x3, calls f_7000522320 then copies | I |
| 0x70005244d0 | tests x3 byte, reads byte +0x30, calls f_7000522320 | I |
| 0x700052458c | tests x3 byte, calls f_7000522d80 then f_70005221cc | I |
| 0x70005246f0 | tests x4 byte, copies via memcpy, calls f_7000522d80 | I |
| 0x70005248d4 | compares 0.5, calls f_700052381c and f_7000523100, reads +0x38 | I |
| 0x7000525580 | measures strings with strlen, calls f_7000505720 in a loop | I |
| 0x7000525a3c | masks x4 to 16 bits, reads +0x18, calls f_70005221cc | I |
| 0x7000525df0 | uses 5.0f threshold, calls f_7000522320 with copied args | I |
| 0x7000526030 | uses float constant, calls f_700052458c and f_70005246f0 | I |
| 0x70005265a0 | forwards arguments to f_7000508e00 and SCREAM f_70005261e0 | I |
| 0x7000526d00 | calls UI helpers then recurses into itself with x2=0 | I |
| 0x7000526f40 | draws via f_70005248d4 and f_700052433c after setup helpers | I |
| 0x7000527180 | draws via f_70005248d4 and f_7000526030, ends in f_7000514490 | I |
| 0x7000527990 | calls six UI helpers and tails f_700051b1b0 | I |
| 0x7000528370 | panel routine calling f_7000518a80 and f_70005360a0, tests flag | I |
| 0x70005287f0 | menu page calling six helpers, tails f_70005295d0 | I |
| 0x70005295d0 | slider row: powf, f_700051bc10, f_7000533f10 | I |
| 0x7000529ca0 | slider row computing powf and logf, calls f_700051bc10 | I |
| 0x700052a490 | slider row with powf and f_70005347c0 helper | I |
| 0x700052ab60 | slider row with powf and log, calls f_700051bc10 | I |
| 0x700052b3a0 | slider row with powf and f_70005350c0 helper | I |
| 0x700052baa0 | slider row with powf and f_7000535710, tails f_700052cb30 | I |
| 0x700052cb30 | editor calling f_700051a020 and f_7000519650 sub-widgets | I |
| 0x700052cd00 | pushes stack ints 1 and 2, calls f_700052c1b0 | I |
| 0x700052cd40 | pushes stack int 2, calls f_700052cb30 with x3=3 | I |
| 0x700052cd90 | calls f_700052c1b0 then zero-fills the output struct | I |
| 0x70005312fc | compares +0x4 with argument, copies via memcpy | I |
| 0x7000531390 | tests byte +0x17, compares ints, calls f_7000533cd0 | I |
| 0x7000531590 | tests byte +0x17, calls f_7000533cd0, asserts on failure | I |
| 0x7000531830 | compares ints at +0x4 on both objects, calls f_7000533880 | I |
| 0x7000531900 | compares keys at +0x4, calls f_7000533880 and f_70005339b0 | I |
| 0x7000531d00 | sets global byte +0xcd to 1, calls f_7000531d70 | I |
| 0x70005324e0 | sets byte +0xcd on global +0x3f30, calls f_7000531d70 | I |
| 0x7000533050 | draws list rows via f_7000526f40, tails f_70005339b0 | I |
| 0x70005339b0 | shifts elements with memmove, tails f_7000533f10 | I |
| 0x7000533f10 | computes logf and returns the float result | I |
| 0x70005340e0 | computes powf with guards on base and exponent | I |
| 0x70005347c0 | computes double log of an integer range, early-out on equality | I |
| 0x70005349c0 | computes double pow with range guards and assert | I |
| 0x70005350c0 | computes logf and returns with 1.0 fallback | I |
| 0x7000535290 | computes powf after checking base and exponent, asserts | I |
| 0x7000535710 | computes double log with 1.0 fallback value | I |
| 0x7000535920 | computes double pow with guards and assert on failure | I |
| 0x7000535db0 | reads globals +0x3f30/+0x4418, forwards to f_7000525420 | I |
| 0x70005360a0 | checks index +0x10, writes four ints, tails f_7000525420 | I |
| 0x7000536120 | zeroes output struct and forwards to f_7000536690 | I |
| 0x7000536670 | sets bit 1 of flags at +0x20 from boolean argument | I |
| 0x7000536690 | acquires OS lock via thread helpers, recurses with x1=7 | I |
| 0x700053694c | sets bit 0 of +0x20 then virtual-dispatches via +0x18 | I |
| 0x7000536984 | compares +0x18 with argument, uses thread id helpers | I |
| 0x7000536b48 | finds free run of x1 bits in bitmask at +0x1c | I |
| 0x7000536b70 | tests flag bit at +0x20, unlocks via tail f_7000574830 | I |
| 0x7000536ce8 | resets cursor +0x10 from +0x8, releases lock | I |
| 0x7000536e0c | frees buffers with free and releases the lock | I |
| 0x7000536f8c | formats text with snprintf, stores length at +0x28 | I |
| 0x7000537008 | allocates object with operator new, initialises via f_700053715c | I |
| 0x70005379e8 | frees heap block at +0x0 then checks +0x8 | I |
| 0x7000537a84 | builds formatted name, compares with strcasecmp, calls f_7000537f88 | I |
| 0x7000537bac | thunk saving x2 on stack then calling f_7000537bd0 | I |
| 0x7000537bd0 | expands $(VAR) macros using strchr of 0x24 | I |
| 0x7000537f9c | stores two pointers at global +0xfa8 and +0xfa0 | I |
| 0x7000537fb8 | stores two pointers at global +0xfc0 and +0xfb8 | I |
| 0x7000537fe0 | parses hash-prefixed (0x23) string, returning 0 on mismatch | I |
| 0x7000538478 | formats a value through std::iostream and locale calls | C |
| 0x70005386c0 | JSON path parser calling f_70005390f0 and f_7000539520 | C |
| 0x7000538d5c | range-checks float against 0 and 1.0, returns boolean | I |
| 0x7000538f24 | writes number to stringbuf stream then frees buffer | C |
| 0x70005392b0 | asserts type byte 3 else aborts, moves string data | C |
| 0x70005393a4 | grows string buffer with MemAlign, memmove, frees old | C |
| 0x7000539520 | allocates node with operator new, copies key via memmove | I |
| 0x7000539714 | unlinks list node, clearing +0x18 and patching +0x540/+0x538 | I |
| 0x70005398a4 | tail-calls tree walk f_700053a710 with child at +0x8 | I |
| 0x70005398ac | tail-calls tree destroy f_700053a764 with child at +0x8 | I |
| 0x7000539920 | walks tree at global+0xff8 comparing keys, returns match | I |
| 0x7000539980 | finds tree node at global+0xff8, writes result to out pointer | I |
| 0x70005399f0 | allocates container storage with MemAlign for list at +0x548 | I |
| 0x7000539af0 | walks tree at +0x548, frees nodes, rebuilds via f_700053e540 | I |
| 0x700053a2c0 | compiles digit regex once under guard, calls f_70005485d0 | C |
| 0x700053a678 | returns pointer stored at global +0xfe8 | I |
| 0x700053a690 | finds node in tree at global+0x10, writes to out pointer | I |
| 0x700053a710 | recursively destroys tree nodes, freeing via f_700055b040 | I |
| 0x700053a764 | recursively frees tree nodes with free and locale destructor | I |
| 0x700053a840 | dispatches on field +0x1c to vector resize helpers | I |
| 0x700053aac0 | reads pointer pair from x3 then calls f_700053df90 | I |
| 0x700053aca0 | reallocates vector with operator new and free, calls f_700053c68c | I |
| 0x700053b460 | vector reallocation driver using f_700053c7e0, f_700053c930, f_700053d610 | I |
| 0x700053bb20 | copies vector storage: operator new, memcpy, f_7001c1fce0 compare | I |
| 0x700053c280 | allocates array with operator new, throws bad_array_new_length guard | I |
| 0x700053c480 | allocates vector storage from +0x8 range and copies | I |
| 0x700053c6a0 | resizes vector of 16-byte elements with memset and operator new | I |
| 0x700053c7e0 | computes element count from pointer range, calls f_700053cdd0 | I |
| 0x700053c930 | frees node storage at +0x20 using 0xc30d divisor | I |
| 0x700053ca90 | frees linked list at +0x28 with 0xc30d size divisor | I |
| 0x700053cc90 | calls f_700053ca90 then frees node at +0x28 | I |
| 0x700053cdd0 | vector growth: operator new, memmove copy, calls f_700053d2f0 | I |
| 0x700053d2f0 | moves 16-byte elements between buffers after bounds check | I |
| 0x700053d480 | copies element range from +0x0 after bounds comparison | I |
| 0x700053d610 | places elements with f_700053d990 then f_700053d480 moves | I |
| 0x700053d990 | moves element range, throws bad_array_new_length on overflow | I |
| 0x700053db20 | copies vector with operator new and memcpy, then f_700053c68c | I |
| 0x700053dd90 | copies vector range between +0x0 and +0x10 via memcpy | I |
| 0x700053df90 | rebuilds vector storage from +0x8 with operator new | I |
| 0x700053e560 | inserts regex node read from +0x38 via f_700053ef70 | I |
| 0x700053e710 | copies regex node: operator new, f_7000544cb0, throws regex_error | C |
| 0x700053e8a0 | clones regex node at +0x38 via f_70005454f8 | I |
| 0x700053ea20 | scans with memchr then copies regex node via f_700053e710 | I |
| 0x700053ebf0 | scans with memchr then clones node via f_700053e8a0 | I |
| 0x700053edec | releases std::__shared_weak_count then frees memory | C |
| 0x700053eed0 | regex parse loop calling f_700053f004 and f_700053f2ac | I |
| 0x700053ef70 | parses alternative then repeats using f_700053f500 | I |
| 0x700053f004 | handles '[' character class, allocates node, calls f_700053e220 | I |
| 0x700053f500 | builds regex repetition node with operator new, throws regex_error | C |
| 0x700053fb6c | initialises locale facets and clears fields +0x8/+0x30 | C |
| 0x700053fbc0 | allocates 0x58-byte node with operator new, fills locale references | I |
| 0x700053fdcc | sets vtable pointer from +0x408 then destroys locale member | I |
| 0x700053ffd0 | destroys object: sets vtable +0x438, releases count, frees | I |

</details>
<details>
<summary>0x7000540000 – 0x700057ffff · 409 functions</summary>

| Address | Role | Tag |
|---|---|---|
| 0x7000540120 | rebuilds container from field +0x2c, calls f_700053aca0 | I |
| 0x70005402b0 | dispatches on node type byte to f_7000540b30/f_7000540c44 | I |
| 0x7000540440 | parses bracket expression: operator new, f_7000541738, f_7000542830 | I |
| 0x7000540594 | dispatches on byte minus 0x24, calls f_7000540b30 | I |
| 0x7000540664 | handles byte 0x44 case, allocates node, calls f_7000541738 | I |
| 0x7000540b30 | tests state bits at +0x18, allocates locale node | I |
| 0x7000540c44 | tests +0x18 bits then stores value at +0x38 | I |
| 0x7000540d10 | sets vtable from +0x448, destroys locale, clears +0x50 | I |
| 0x7000540e44 | sets vtable from +0x450 and destroys locale members | I |
| 0x7000540fcc | sets vtable from +0x460, destroys locale, clears fields | I |
| 0x7000541178 | sets vtable from +0x468 then frees the object | I |
| 0x7000541308 | compares node data with memcmp, calls f_70005413d0 | I |
| 0x7000541738 | constructs locale-based node from vtable +0x470, frees temp | I |
| 0x7000541850 | destroys object using vtable +0x470, frees member at +0x88 | I |
| 0x70005419a0 | destructor calling f_7000541850 then freeing the object | I |
| 0x70005419d0 | regex matcher: memchr, memcmp scanning, calls f_7000542538 | I |
| 0x7000542830 | dispatches on char to f_7000542cd0/f_7000543d74/f_7000543110 | I |
| 0x7000542cd0 | requires two-char input, allocates node, calls f_7000543bb0 | I |
| 0x7000542ef0 | two-char path throwing regex_error, calls f_7000542fc0 | C |
| 0x7000543110 | classifies character against 0x22/0x54 bounds, builds string node | I |
| 0x7000543320 | copies node flags +0xa5/+0xa6, calls f_7000544210/f_7000544380 | I |
| 0x70005439d4 | allocates and copies string of length (x2-x1)+0x10 | I |
| 0x7000543d74 | builds string node with operator new and memcpy | I |
| 0x7000544210 | allocates string buffer of length (x2-x1)+0x10, frees old | I |
| 0x7000544380 | copies char vector: operator new, f_700054450c, sets +0x10 | I |
| 0x7000544634 | allocates 0x10-byte node and stores count at +0x20 | I |
| 0x7000544718 | allocates 0x10-byte node with operator new and fills fields | I |
| 0x7000544cb0 | parses repetition via f_70005452b0/f_7000544ed0, throws regex_error | C |
| 0x7000544ed0 | builds repetition node, throws regex_error on bad form | C |
| 0x70005452b0 | dispatches node copy to f_7000540440 and f_7000540b30 | I |
| 0x7000545498 | tests type bits 0x30/0x38 then calls f_7000540c44 | I |
| 0x70005454f8 | clones node children using +0x38 and +0x1c fields | I |
| 0x7000545764 | maps byte to node kind, calls f_7000540b30 | I |
| 0x700054590c | zero-initialises 0x110-byte structure, stores size at +0xb8 | I |
| 0x7000545980 | one-time global init under __cxa_guard, calls f_70005485d0 | I |
| 0x7000545fcc | lazily initialises global +0xc80, returns pointer +0xc88 | I |
| 0x7000546060 | creates OS thread/mutex via f_7000573b00, allocates with MemAlign | I |
| 0x7000546304 | guards on flag +0xd9, locks thread state, calls f_70005464d4 | I |
| 0x70005464d4 | clears range at +0x1b0, writes +0x1c8 buffer with fwrite | I |
| 0x7000546700 | virtual-dispatches a thread object, clears +0x8 and +0x10 | I |
| 0x7000546d60 | thread entry: captures stack args and virtual-dispatches | I |
| 0x700054745c | calls f_7000547e60 and returns 1 | I |
| 0x7000547474 | wrapper passing stack arguments to f_7000546d60 | I |
| 0x70005474cc | wrapper calling f_7000546d60 with mode x2=1 | I |
| 0x7000547580 | wrapper calling f_7000546d60 with mode x2=2 | I |
| 0x70005475d8 | sets byte +0xd9 on object when non-null, returns 0 | I |
| 0x70005475f0 | clears object range at +0xb0 and stores pointer through x23 | I |
| 0x70005477d0 | retries in usleep loop, calls f_70005475f0 and f_7000547e60 | I |
| 0x7000547980 | thread body locking object +0xe20 and calling f_7000547e60 | I |
| 0x70005485d0 | allocates object and builds path with f_70005702a0 | C |
| 0x7000548728 | initialises object: memset, then f_70005489bc and f_7000548acc | I |
| 0x70005489bc | constructor clearing +0x28 block, zeroing pointer, releasing lock | I |
| 0x7000548acc | constructor variant clearing +0x28 and setting flag 1 | I |
| 0x7000548bd4 | indexes 64-byte array at +0xc80 and tails f_7000548c10 | I |
| 0x7000548c10 | clears entry +0x28 when +0x20 nonzero, releases lock | I |
| 0x7000548d80 | string length rounded up by parity for alignment | I |
| 0x7000548e20 | copies up to 0x100 bytes into thread-local +0x70 buffer | I |
| 0x7000548e74 | returns x1 when both arguments nonzero, stores via f_700055b040 | I |
| 0x700054963c | allocates buffer with operator new[], frees the previous one | I |
| 0x7000549c50 | grows string: MemAlign allocate, memmove, then f_7000549db4 | I |
| 0x7000549dd0 | trivial stub with no recorded operations | H |
| 0x7000549de0 | trivial stub with no recorded operations | H |
| 0x7000549df0 | lazy-init guard on global +0x230, returns object at +0x298 | I |
| 0x700054a0d0 | sets flag byte +0x2dc from argument bit, returns it | I |
| 0x700054a0ec | copies string with strncpy and fills node at +0x20/+0x10 | I |
| 0x700054a13c | allocates node with operator new for list at +0x2c0 | I |
| 0x700054a2cc | copies string into container then allocates via f_700054a13c | I |
| 0x700054a348 | pushes a node onto the head of the list, linking at +0x10 | I |
| 0x700054a590 | compares x0 with x1 then links the node at +0x10 | I |
| 0x700054a6b0 | builds a string from lengths then tail-dispatches through rt_dispatch | I |
| 0x700054ab44 | unwraps the string layout then tails to f_700054a6b0 | I |
| 0x700054ab60 | formats and allocates a string buffer with operator new[] | I |
| 0x700054ae10 | returns early on null then reallocates the buffer with new[] | I |
| 0x700054b114 | stores fields, zeroes a pointer and branches on x24 | I |
| 0x7000551970 | frees the old buffer and rebuilds the string via f_700054ab60 | I |
| 0x7000551cb4 | splits a name with strrchr and builds the string parts | I |
| 0x7000551d94 | parses the text after strrchr and converts a number with strtol | I |
| 0x7000551ec0 | spills variadic arguments and formats an error message | I |
| 0x7000551f78 | zeroes a pool object and stores a handle at +0x50 | I |
| 0x7000551fe0 | frees a pool block after the read-only memory check | I |
| 0x70005521c0 | second free path: read-only check then frees the block | I |
| 0x70005523d0 | inserts a keyed entry into the hash map, growing if needed | I |
| 0x7000552680 | returns 1 when the dword at +0x8 is the smaller one | I |
| 0x70005526a0 | allocates and inserts a string-keyed hash-map entry | I |
| 0x7000552a10 | erases a map entry then reinserts it | I |
| 0x7000552c20 | walks the tree at +0x58 by key then tails to f_700054aabc | I |
| 0x7000552c60 | links a new node at the end of the +0x18 chain | I |
| 0x7000552c90 | grows the hash table, allocating buckets sized by __next_prime | I |
| 0x7000553010 | allocates an array and throws bad_array_new_length on misalignment | C |
| 0x7000553290 | dispatches to string and container helpers from its arguments | I |
| 0x7000553690 | compares two keys then updates the container entry | I |
| 0x7000553910 | compares two pointers then rebuilds the node in place | I |
| 0x7000553b60 | copies or erases a range of container elements | I |
| 0x7000553e80 | erases a range, destroying each element with f_700054a2cc | I |
| 0x70005541b0 | erases a range with element destruction and reallocation | I |
| 0x70005544a0 | computes the range length and moves the elements | I |
| 0x7000554780 | moves a range beginning at the node held in x21 | I |
| 0x70005549a0 | wraps the range move, forwarding to f_7000554780 | I |
| 0x7000554c60 | returns early below two elements, else moves the range | I |
| 0x7000554ec0 | checks the count against 2 and calls f_7000555060 | I |
| 0x7000555060 | runs 1833 inlined ops then tail-dispatches through f_70000001d0 | I |
| 0x7000559bcc | writes zero and one constant through globals at +0x818 to +0x838 | I |
| 0x7000559c14 | reads the global at +0x818 and clears two counters | I |
| 0x7000559c3c | adds the floats at +0x32c and +0x330 then clears +0x334 | I |
| 0x7000559c60 | zeroes the two float counters at +0x330 and +0x334 | I |
| 0x7000559c7c | adds the float at +0x330 and writes the sum to +0x334 | I |
| 0x7000559c9c | reads the counter at +0x32c, clears +0x334, tails onward | I |
| 0x7000559cd0 | computes a 64-bit Murmur-style hash of the input string | I |
| 0x7000559dcc | fetches the localized string stored at +0x8b8 | I |
| 0x7000559eac | reads the localized text at +0x8c8 and its length at +0x8d0 | I |
| 0x7000559f90 | returns the string pointer stored at +0x8d8 | I |
| 0x700055a074 | reads the value at +0x8e0 with the flag at +0x8f0 | I |
| 0x700055a150 | returns the field at +0x8e8 when the +0x8f0 byte is set | I |
| 0x700055a234 | resets a counter and compares names with strcasecmp | I |
| 0x700055a360 | returns 1 when the dword at +0xce8 equals 1 | I |
| 0x700055a378 | reads and clears the byte flag at +0x8c2 | I |
| 0x700055a390 | copies a flag into the pool at +0x918 then allocates | I |
| 0x700055aff0 | tail-calls the aligned allocator with alignment 0x10 | I |
| 0x700055b860 | tests the heap state at +0x6c8 and forwards to f_700055b040 | I |
| 0x700055b8d0 | adds x0 to the counter at +0xcf8 and stores it | I |
| 0x700055bd00 | names a temp pool with strncpy and the current thread | C |
| 0x700055c580 | copies a pool name with strcpy and records the thread | I |
| 0x700055c970 | empty 16-byte function with no operations to identify it | H |
| 0x700055c980 | empty 16-byte function with no operations to identify it | H |
| 0x700055c990 | queries the pool at +0x920 under thread locks | I |
| 0x700055cb10 | reads heap statistics through the pool at +0x920 | I |
| 0x700055cd00 | pool query under lock, used by RenderProbeControl | I |
| 0x700055cec0 | heap statistics query through the pool at +0x920 | I |
| 0x700055d060 | returns the address of the field at +0x6e0 | I |
| 0x700055d070 | locked pool operation ending with the f_7000574830 unlock | I |
| 0x700055d280 | sets or clears flag bit 1 of the byte at +0x6d0 | I |
| 0x700055d2b0 | sets or clears flag bit 2 of the byte at +0x6d0 | I |
| 0x700055d2e0 | empty 16-byte function with no operations to identify it | H |
| 0x700055d2f4 | empty 12-byte function with no operations to identify it | H |
| 0x700055d300 | returns the memory pool at +0xd08, initialising it first | I |
| 0x700055d320 | returns the graphics pool at +0xd10, initialising it lazily | I |
| 0x700055d450 | empty 16-byte function with two callers, identity unknown | H |
| 0x700055d460 | copies a shader bank name and stores an id at +0x198 | I |
| 0x700055d520 | reads the pool counters that start at +0x8a0 | I |
| 0x700055d610 | returns the constant 0x700 | I |
| 0x700055d620 | zeroes a 0xd000-byte pool block with memset | I |
| 0x700055df00 | constructs a pool: memset, name, default flag at +0x14 | I |
| 0x700055e04c | brackets a call with a reference count at +0x8e0 | I |
| 0x700055e0ac | increments the counter at +0x8e0 and calls f_70005b2da0 | I |
| 0x700055e114 | empty 8-byte function called only from TempPoolName | H |
| 0x700055e11c | zeroes the object fields from +0x10 through +0xa0 | I |
| 0x700055e160 | vtable slot 0 constructor zeroing the fields from +0x10 | I |
| 0x700055e3ec | constructor: 0x400 buffer via memset and range at +0x48 | I |
| 0x700055e490 | vtable slot 3 constructor taking its vtable from +0x4b8 | I |
| 0x700055e500 | tests whether a pointer lies in the range at +0x48 | I |
| 0x700055e5f0 | block allocator: compares the index at +0xa8 and allocates | I |
| 0x700055eaf0 | appends a node and increments the count at +0xa8 | I |
| 0x700055ec00 | relinks a node keyed at +0x18 back into the list | I |
| 0x700055ec90 | walks a free list and writes state 2 through x5 | I |
| 0x700055f260 | vtable slot 0: mutex-locked pool allocate and free | I |
| 0x700055fbb0 | vtable slot 1: locked deallocation guarded by the byte at +0x41 | I |
| 0x70005602a0 | detaches a node from the list and clears its first field | I |
| 0x7000560380 | vtable slot 2: 10 KB mutex-locked allocation path | I |
| 0x7000562d00 | range lookup at +0x48 followed by 765 inlined ops | I |
| 0x70005638f8 | initialises a mutex and stores a 16-bit flag field | I |
| 0x7000563958 | sets an object's flags then dispatches through a function pointer | I |
| 0x7000563a04 | vtable slot 8: maps ids 0xd to 0x1b through table +0xe78 | I |
| 0x7000563a74 | vtable slot 9: maps ids 0xd to 0x10 through table +0xe87 | I |
| 0x7000563b80 | vtable slot 20 setter: stores x1 at +0x30 of the target | I |
| 0x7000563b98 | vtable slot 3 constructor: vtable pointer taken from +0x488 | I |
| 0x7000563c00 | vtable slot 0: locked method dispatching through vtable +0x70 | I |
| 0x70005640d4 | vtable slot 1: clears bit 25 of the argument flag word | I |
| 0x70005642b8 | vtable slot 2: memmove then dispatch through vtable +0x50 | I |
| 0x7000564e68 | vtable slot 14: switch over ids 1 to 0x14 on +0x30 | I |
| 0x700056560c | constructs the sub-object at +0x128 using the pool at +0x490 | I |
| 0x700056581c | constructor: clears fields and sets bit 1 of the +0x60 flags | I |
| 0x7000565858 | vtable slot 0 constructor zeroing the sub-object fields | I |
| 0x70005658ac | vtable slot 2: switch over ids 1 to 5 then memmove | I |
| 0x7000565b04 | vtable slot 4: computes free space from fields at +0x10 and +0x20 | I |
| 0x7000565c54 | vtable slot 9: stores the three arguments into the object fields | I |
| 0x7000565d1c | vtable slot 12: guarded memmove of the buffer at +0x28 | I |
| 0x7000565dd0 | vtable slot 13: memmove into the buffer at +0x40 | I |
| 0x7000565e98 | vtable slot 14: memmove then dispatch through vtable +0x48 | I |
| 0x70005661e8 | vtable slot 10: forwards to the virtual +0x50 of the +0x8 object | I |
| 0x7000566240 | points the buffer at +0x10 to +0x270 and initialises it | I |
| 0x7000566280 | vtable slot 0: destroys the sub-objects at +0x270 and +0x18 | I |
| 0x70005662d4 | sets the block sizes at +0x218, +0x220 and +0x228 | I |
| 0x7000566360 | vtable slot 2: switch over ids 1 to 5 returning a status | I |
| 0x7000566400 | inserts a node into the bucket list selected by +0x210 | I |
| 0x7000566530 | removes a node from the bucket list and clears its bit | I |
| 0x70005666c0 | vtable slot 3: clears a bit in the mask at +0x208 | I |
| 0x7000566928 | unlinks a list node and clears its bit at +0x208 | I |
| 0x7000566980 | negates the key and inserts into the bucket table at +0x210 | I |
| 0x7000566ca8 | packs the block count into the header word at +0x4 | I |
| 0x7000566d40 | looks up the key in the bucket table at +0x210 | I |
| 0x7000567070 | vtable slot 5: allocate and free over masks at +0x208 and +0x20c | I |
| 0x70005678c0 | resizes the pool: compares capacity at +0x220, updates +0x250 | I |
| 0x7000567e44 | initialises a TLS-backed object using tpidr offset 0x18 | I |
| 0x70005683b0 | signals a condition then frees the wait structure | I |
| 0x7000568420 | marks the waiter at +0x20 as set and cleans up | I |
| 0x70005689e4 | forwards to the object at +0x18 for comparison | I |
| 0x7000568b70 | calls the virtual +0x40 of the object at +0x18 | I |
| 0x7000568d60 | inserts into the sorted list: compares then tails to f_7000568b70 | I |
| 0x7000568e40 | compares the key then inserts, ending in f_70005742b0 | I |
| 0x7000568f18 | splices two lists keyed by the words at +0x20 | I |
| 0x70005695a8 | returns the thread-local value at tpidr offset 0x178 | I |
| 0x7000569610 | JSON conversion using the thread-local memory pools | I |
| 0x7000569900 | constructs a JSON entry from a label string | I |
| 0x7000569aa0 | second overload constructing a JSON entry from a label | I |
| 0x7000569c40 | dispatches a libc++ string to the JSON handlers | I |
| 0x7000569d28 | cleans up a JSON value, freeing members through helpers | I |
| 0x7000569ea0 | builds a std::string from the path then dispatches it | I |
| 0x7000569f50 | loads a JSON document once, guarded by __cxa_guard_acquire | I |
| 0x700056a2b0 | lazily loads the versioned Flux registry, guarded once | I |
| 0x700056a430 | looks up a name in the cached Flux registry | I |
| 0x700056a4c0 | wrapper that builds a name and queries the Flux registry | I |
| 0x700056cd90 | JSON parser step: allocates storage and builds the value | I |
| 0x700056e784 | frees the pointer read from *x0 | I |
| 0x700056e7a0 | PackedPtrPool allocate and free through the pool at +0xa50 | I |
| 0x700056f6d0 | vtable slot 2: resets the pool at +0xa50 and zeroes it | I |
| 0x700056f76c | tails to f_700055a234 and returns 0 | I |
| 0x700056f790 | frees the list hanging off the global at +0xa78 | I |
| 0x700056f850 | clears the head at +0xa80 and frees the +0xa78 list | I |
| 0x700056f910 | formats a variadic string with vsnprintf and allocates it | I |
| 0x700056fb40 | formats a variadic string, 75 callers, then allocates it | I |
| 0x700056fdc0 | lowercases the string bytes with tolower | I |
| 0x700056fe10 | allocates from the pool pointer at +0x918 | I |
| 0x700056fe6c | allocation helper: allocates, copies with memmove, may throw | I |
| 0x700057000c | string assignment with reallocation and memmove | I |
| 0x70005701f4 | vtable slot 2: allocates 0x10 bytes and stores base+0x2d8 | I |
| 0x70005707e4 | locked operation on the queue at +0xc68 | I |
| 0x7000570904 | drains the queue at +0xc68 and unlocks it | I |
| 0x7000570a24 | locked list walk on the object at +0xc68 | I |
| 0x7000570b4c | locked operation on +0xc68 then drops the global lock at +0xf28 | I |
| 0x7000570fac | opens a file: splits the path and resolves $(WORLD_PLATFORM) | I |
| 0x70005717f0 | formats a path into a 0x400-byte buffer with vsnprintf | I |
| 0x7000571874 | closes a file: flushes and frees the handle | I |
| 0x7000571a34 | flushes the open file at +0x410 and clears the dirty byte | I |
| 0x7000571a60 | reads data: adds the byte count to the counter at +0x818 | I |
| 0x7000571d6c | opens a file with nn::fs::OpenFile after checking the path | I |
| 0x70005721a8 | deletes a file after clearing the 0x400-byte path buffer | I |
| 0x7000572244 | returns the file size, switching on mode 1 or 2 | I |
| 0x70005722e4 | measures a file by opening, sizing and closing it | I |
| 0x70005723a0 | queries the size of the file at +0x418 | I |
| 0x7000572420 | builds a path: substitutes with strstr and concatenates | I |
| 0x70005726a0 | creates a directory with nn::fs::CreateDirectory | I |
| 0x70005728c0 | resolves a path against the working directory and caches it | I |
| 0x7000572c44 | opens a directory with nn::fs::OpenDirectory | I |
| 0x7000572d90 | closes the directory at +0x418 and unlocks | I |
| 0x7000572dc8 | reads the next directory entry with nn::fs::ReadDirectory | I |
| 0x7000573158 | sets the file size with nn::fs::SetFileSize when the dirty byte is set | I |
| 0x7000573480 | uppercases a path string with toupper | I |
| 0x7000573564 | allocates an array and clears flag bytes at stride 0x10 | I |
| 0x700057362c | checks the state byte at +0xc against the limit at +0x8 | I |
| 0x70005737a8 | inserts a key and value pair into the list at +0xac0 | I |
| 0x700057385c | removes the matching entry from the list at +0xac0 | I |
| 0x7000573964 | calls the function pointer stored at +0xb40 | I |
| 0x7000573a90 | destructor: sets the vtable and destroys the mutex | I |
| 0x7000573aa4 | constructor: sets the vtable and initialises a mutex | I |
| 0x7000573adc | deleting destructor: destroys the mutex then frees | I |
| 0x7000573b00 | locks the mutex and waits, sleeping with usleep | I |
| 0x7000573c44 | takes the mutex with trylock and records the owner | I |
| 0x7000573d04 | unlocks the mutex and clears the recorded owner | I |
| 0x7000573dcc | constructs a mutex and condition variable pair | I |
| 0x7000573e20 | destructor: destroys the condition variable and the mutex | I |
| 0x7000573e64 | deleting destructor for the mutex and condition object | I |
| 0x7000573e88 | waits on the condition, timed when a timeout is given | I |
| 0x7000573f8c | constructs the sync object and stores the priority at +0x28 | I |
| 0x7000573fd0 | locks the mutex and waits on the condition at +0x18 | I |
| 0x7000574150 | locks the mutex, walks the wait list and unlocks | I |
| 0x70005742b0 | signals the condition at +0x18 after locking | I |
| 0x7000574420 | frees the linked list starting at +0x10 | I |
| 0x7000574480 | runs both TLS pool initializers, calls f_70005b2da0, frees buffer | I |
| 0x7000574830 | atomic CAS loop publishes zero 16-byte pair at x1 and x1+0x10 | I |
| 0x70005748ac | reads system tick and converts it to a time span | C |
| 0x70005748e0 | reads system tick, converts to time span, tails f_7001c20ba0 | C |
| 0x700057491c | loads field at +0x8 and tail-calls tree walker f_7000574e3c | I |
| 0x7000574940 | splits input with strtok, copies tokens, compares, inserts via f_7000574eb0 | C |
| 0x7000574c40 | formats variadic arguments with vsnprintf and prints with printf | C |
| 0x7000574e3c | recursively destroys both tree children then calls f_700055b040 | I |
| 0x7000574eb0 | searches tree via f_7000574fa0 and relinks node at +0x8 | I |
| 0x7000574fa0 | walks binary tree comparing key bytes with memcmp | I |
| 0x70005750b0 | allocates a node with aligned allocator and links it into tree | C |
| 0x7000575280 | returns 32-bit table entry at +0x338 indexed by x0 | I |
| 0x70005752a0 | creates nn::socket socket and maps error through f_7000575280 | C |
| 0x7000575370 | calls nn::socket Shutdown and maps the error | C |
| 0x70005753f0 | calls nn::socket Close and maps the error | C |
| 0x7000575450 | calls nn::socket Bind with 16-byte address and maps error | C |
| 0x70005754b0 | builds fd sets and calls nn::socket Select | C |
| 0x70005756b0 | calls nn::socket SendTo and maps the error | C |
| 0x7000575760 | calls nn::socket RecvFrom and stores byte count at [x0] | C |
| 0x7000575830 | parses IPv4 text with nn::socket InetAton into address field | C |
| 0x7000575880 | formats address with InetNtoa and copies string with memcpy | C |
| 0x70005758e0 | zeroes a 16-byte sockaddr and sets family byte to 2 | I |
| 0x7000575910 | stores 32-bit IPv4 address at sockaddr+0x4 | I |
| 0x7000575930 | stores 16-bit port at sockaddr+0x2 | I |
| 0x7000575950 | copies 32-bit address from sockaddr+0x4 to output | I |
| 0x7000575970 | copies 16-bit port from sockaddr+0x2 to output | I |
| 0x7000575990 | stores option value then calls nn::socket SetSockOpt | C |
| 0x7000575a00 | masks input to one bit and calls SetSockOpt | C |
| 0x7000575a70 | calls SetSockOpt with level 0x1001 then dispatches a vtable | C |
| 0x7000575b00 | byte-wise aligned copy loop with memcpy fast path | I |
| 0x7000575b80 | computes population count of a 64-bit word by bit twiddling | I |
| 0x7000575bc0 | counts a bit run in a 64-bit word, result capped at 7 | I |
| 0x7000575ce4 | frees owned buffer at +0x8 when flag bit 1 is set | I |
| 0x7000575d20 | validates identifier characters with isalpha and frees old buffer | C |
| 0x7000576110 | parses numeric character reference, uses strchr, dispatches vtable | I |
| 0x7000576940 | iterates children at +0x38 and decodes each via f_7000575e00 | I |
| 0x7000576ab0 | compares node fields at +0x8 and stores x20 at +0x10 | I |
| 0x7000576c20 | finds child at +0x38 by name with strncmp | I |
| 0x7000576d10 | finds child at +0x50 by name with strncmp | I |
| 0x70005774c0 | compares tag name and reports error via f_7000577328 | C |
| 0x70005776a4 | copies name into buffer at +0x208 with operator new and memcpy | I |
| 0x7000577824 | virtual call through +0x38 then name compare and decode | I |
| 0x70005778fc | zeroes fields and installs vtable from global offset +0xb28 | I |
| 0x700057792c | destructor: calls f_7000579ed0 then frees the object | I |
| 0x7000577950 | compares name, reports error via f_7000577328, rebuilds via f_7000577a94 | C |
| 0x7000577a94 | constructs child at +0x288 and copies the name buffer | I |
| 0x7000577be0 | virtual call through +0x40 then name compare and decode | I |
| 0x7000577cb8 | zeroes fields and installs vtable from global offset +0xb30 | I |
| 0x7000577ce8 | destructor: releases members via f_7000579ed0 then frees | I |
| 0x7000577d10 | compares tag name at x1+2, frees, reports error | C |
| 0x7000577fbc | virtual call through +0x50 then name compare and decode | I |
| 0x7000578094 | zeroes fields and installs vtable from global offset +0xb38 | I |
| 0x70005780c4 | destructor: releases members via f_7000579ed0 then frees | I |
| 0x70005780f0 | parses tag name at x1+1 and reports error via f_7000577328 | C |
| 0x7000578210 | constructs child at +0x288 and copies name with memcpy | I |
| 0x700057835c | virtual lookup through +0x58, decodes fields at +0x8 and +0x20 | I |
| 0x7000578450 | parses element name and attributes, skips spaces, stores count at +0x20 | I |
| 0x700057860c | initializes node fields and links child at +0x40 | I |
| 0x7000578758 | destructor: calls f_7000578650, decodes member, then frees | I |
| 0x70005787f0 | rebuilds attribute list via f_7000578bfc and reports errors | I |
| 0x7000578bfc | allocates and copies a node object, stores it at +0x68 | I |
| 0x7000578ea0 | constructs child node at +0x108 and copies its name | I |
| 0x7000578ff0 | parses element name, skips spaces, checks nesting depth | C |
| 0x7000579110 | adds child element: constructs child, copies strings, appends via f_70005787f0 | I |
| 0x7000579240 | virtual lookups through +0x30 and +0x28 then name compare | I |
| 0x7000579420 | constructor zeroes field blocks at +0xb0 and +0x108 | I |
| 0x7000579540 | destructor walks children, frees them, clears vtable from +0xb50 | I |
| 0x7000579810 | destructor: installs vtable +0xb70, frees child list and buffer | I |
| 0x7000579890 | destructor: installs vtable +0xb68, frees child list and buffer | I |
| 0x7000579910 | destructor: installs vtable +0xb60, frees child list and buffer | I |
| 0x7000579990 | destructor: installs vtable +0xb58, frees child list and buffer | I |
| 0x7000579a10 | destructor: runs f_7000579540 then frees the element | I |
| 0x7000579a40 | matches child at +0x38 then virtual call through +0x20 | I |
| 0x7000579bc0 | copies element subtree, duplicating child strings with memcpy | I |
| 0x7000579ed0 | destructor: releases children via f_7000576940, installs vtable +0xb18 | I |
| 0x7000579f7c | destructor: releases children and frees the element | I |
| 0x700057a078 | destroys two sub-objects at +0x20 via f_7000575ce4 | I |
| 0x700057a0b0 | destroys both +0x20 sub-objects then frees the object | I |
| 0x700057a100 | destroying delete: clears vtable +0xb58, frees buffer, returns 0x78 | I |
| 0x700057a18c | clones node: operator new, memset, copies buffers, decrements +0x7c | I |
| 0x700057a3e0 | destroying delete: clears vtable +0xb60, frees buffer, decrements +0x7c | I |
| 0x700057a4a0 | destroying delete: clears vtable +0xb68, frees buffer, returns 0x70 | I |
| 0x700057a52c | clones node: operator new, memset, copies buffers, decrements +0x7c | I |
| 0x700057a790 | destroying delete: clears vtable +0xb70, frees buffer, returns 0x68 | I |
| 0x700057a81c | clones node: operator new, memset, copies buffers, decrements +0x7c | I |
| 0x700057aa94 | initializes decoder, checks libwebp version f_700057b6fc, calls f_700057bfb0 | C |
| 0x700057ab08 | compares buffer sizes, memmoves data, calls decoder f_700057bf80 | I |
| 0x700057abe0 | initializes bit reader state with memset and pointer stores | C |
| 0x700057add0 | copies bytes from buffer base+0x18 with memcpy | I |
| 0x700057ae3c | copies a chunk with memcpy and stores cursor at +0x30 | I |
| 0x700057af00 | returns buffer pointer from +0x20 or +0x30 by flag at +0x10 | I |
| 0x700057af1c | lazily initializes a static and stores mode at +0x10 | C |
| 0x700057b104 | guarded accessor reading global pointer at +0xc80 and +0xc88 | I |
| 0x700057b1c4 | vtable method reading global state at +0xc80 and +0xc88 | I |
| 0x700057b28c | vtable method reading global state at +0xc80 and +0xc88 | I |
| 0x700057b350 | vtable method reading global state at +0xc80 and +0xc88 | I |
| 0x700057b41c | returns difference of two pointers from guarded global state | I |
| 0x700057b530 | guarded accessor requiring flag at +0x10 to be zero | I |
| 0x700057b614 | guarded accessor requiring mode at +0x10 to equal 1 | I |
| 0x700057b850 | inflates a 128 KB window using zlib f_7001a5dd00 | C |
| 0x700057ba10 | resets a decode state block with memset and two helper calls | I |
| 0x700057bb90 | copies the 0x20000-byte window with memset and memcpy | I |
| 0x700057bd60 | copies window at +0x44000 and stores its size at +0xc | I |
| 0x700057bf80 | switches on mode at +0x20024 to copy or inflate window | I |
| 0x700057bfb0 | switches on mode at +0x20024 to reset or copy window | I |
| 0x700057c3e0 | runs block decode using state at +0x1690 via f_70018c2b50 | I |
| 0x700057c6f0 | decodes a block from state at +0x1690, virtual tail dispatch | I |
| 0x700057ca24 | constructor: zeroes fields and installs vtable from +0xdb0 | I |
| 0x700057ca48 | destructor: installs vtable +0x8a0, frees string at +0x18 | I |
| 0x700057cad4 | destructor: calls f_700057ca48 then frees the object | I |
| 0x700057caf8 | runs guarded setup then calls f_700057cc00 and f_700057e7e0 | I |
| 0x700057ce2c | checks string at +0x18 then global at +0xd08, returns 1 | I |
| 0x700057cea0 | destroys embedded object at x20-8 via f_7000a8a054 | I |
| 0x700057cf30 | concatenates records with operator new and memmove, calls f_700057e800 | I |
| 0x700057d3dc | rebuilds string in place via f_700057e910, frees old buffer | I |
| 0x700057d560 | builds a std::string record and sets flag at +0x58 | C |
| 0x700057d810 | resizes vector by calling f_700057d9b0 when begin differs from end | I |
| 0x700057d8c0 | frees vector storage and stores end pointer at +0x8 | I |
| 0x700057d938 | assigns a string of given length via f_700057d9b0, null returns 0 | I |
| 0x700057d9b0 | grows container storage with operator new and memcpy, calls f_700057ea88 | C |
| 0x700057db3c | assigns a string of length+1 through f_700057d9b0 | I |
| 0x700057dbc0 | computes element count from byte span and reallocates via f_700057ddc0 | I |
| 0x700057ddc0 | allocates a 16-byte-aligned block and memsets it | I |
| 0x700057dec0 | constructs a container from another vector, copying elements with memcpy | I |
| 0x700057e170 | lazily initializes a table sized from the count at +0x1c | C |
| 0x700057e3d0 | calls f_700057e170 then reports whether the range is non-empty | I |
| 0x700057e64c | destructor: installs vtable +0x8b0, frees members, checks flag +0x58 | I |
| 0x700057e704 | destructor variant calling f_700000e650 when flag at +0x58 is clear | I |
| 0x700057e800 | searches container comparing keys with memcmp, returns node | I |
| 0x700057e910 | finds or inserts element, allocates node, throws via f_700000e650 | I |
| 0x700057eaa0 | copies four fields from table at +0xea8 indexed by x1 and x2 | I |
| 0x700057eac0 | guarded global fetch then virtual call through slot +0x10 | I |
| 0x700057eb84 | guarded global fetch then virtual call through slot +0x18 | I |
| 0x700057ec54 | guarded global fetch then virtual call through slot +0x20 | I |
| 0x700057ed24 | guarded global fetch then virtual call through slot +0x40 | I |
| 0x700057eddc | guarded global fetch then virtual call through slot +0x60 | I |
| 0x700057eea0 | guarded global fetch then virtual call through slot +0x58 | I |
| 0x700057ef58 | guarded global fetch then virtual call through slot +0x38 | I |
| 0x700057f010 | guarded global fetch, virtual call through +0x30, then frees | I |
| 0x700057f0e0 | clears 32 bytes at x1 and frees the f_700054b114 object | I |
| 0x700057f1bc | constructs a statistics object and registers its table via f_700057f740 | C |
| 0x700057f420 | builds stat-entry map with std::string keys starting at +0x158 | C |

</details>
<details>
<summary>0x7000580000 – 0x70005bffff · 408 functions</summary>

| Address | Role | Tag |
|---|---|---|
| 0x700058025c | looks up or inserts hash map entry, sets flag at +0x100 | I |
| 0x7000580330 | assigns string and vector fields of a stat record | I |
| 0x7000580700 | reallocates a vector of three-field records via f_7000018f6c | I |
| 0x7000581080 | walks hash bucket chain at +0x8 and calls f_70005811d8 | I |
| 0x70005811d8 | walks bucket list and rehashes via f_7000581340 | I |
| 0x7000581340 | rehashes table: picks next prime size and redistributes buckets | C |
| 0x70005816e0 | rehash worker: allocates new bucket array and relinks nodes | I |
| 0x7000581a88 | allocates a 0x28-byte node and moves the entry into it | I |
| 0x7000581b70 | second map lookup walking bucket chain at +0x8, calls f_7000581d3c | I |
| 0x7000581d3c | walks bucket list and rehashes via f_7000581eb0 | I |
| 0x7000581eb0 | rehashes table: picks next prime and redistributes buckets | C |
| 0x7000582250 | rehash worker: allocates new buckets and relinks entries | I |
| 0x7000582600 | erases map entry: moves remaining elements, calls f_7001206a3c | I |
| 0x7000582968 | recursively frees both binary tree children then the node | I |
| 0x70005829c0 | allocates a vector of records, calls f_7000582b5c | I |
| 0x7000582d30 | parses bracket expression, builds nodes via f_7000583670 and f_7000583b60 | I |
| 0x7000582fc0 | compiles a regex atom, calls f_7000583150, throws via f_7000544c90 | C |
| 0x7000583150 | parses regex alternation terms, throws via f_7000544c90 | C |
| 0x70005832d0 | splits regex term at a character found by memchr | I |
| 0x70005834a0 | splits regex group at a character found by memchr | I |
| 0x7000583670 | parses bracket expression beginning '[', calls f_7000582b70 | I |
| 0x7000583b60 | regex parser handles quantifiers, throws via f_7000544810 | C |
| 0x7000584110 | parses a regex escape atom, throws via f_7000540c30 | C |
| 0x70005842b0 | parses a regex group node, throws via f_7000542810 | C |
| 0x70005843ec | tests for '$' anchor and advances the scan pointer | I |
| 0x7000584458 | parses character class escape starting 'D', allocates a node | I |
| 0x7000584934 | parses alternation branches, dispatches f_7000584cd0 and f_70005851f4 | I |
| 0x7000584cd0 | builds a bracket range node from two characters | I |
| 0x7000584f00 | validates a two-character range, throws via f_7000542810 | C |
| 0x7000584fc0 | builds class node, frees temporary, throws on bad range | C |
| 0x70005851f4 | parses quoted literal in regex, throws via f_7000540650 | C |
| 0x7000585400 | allocates a string of length+0x10 for a class name | I |
| 0x7000585620 | allocates a class-name node and calls std::__get_classname | C |
| 0x7000585790 | parses a regex escape sequence, throws via f_7000540c30 | C |
| 0x70005859a0 | builds a regex subtree, throws via f_7000544810 | C |
| 0x7000585db8 | parses an escape sequence and dispatches to f_70005842b0 | I |
| 0x7000585f34 | iterates group alternatives calling f_7000583150 and f_7000583b60 | I |
| 0x70005861a8 | tests for '$' anchor and advances the pointer | I |
| 0x700058621c | advances past a quote and parses literal via f_70005851f4 | C |
| 0x7000586530 | duplicates a vector of records via f_7000582b5c | I |
| 0x70005866d0 | inserts into hash table, rehashes with __next_prime, calls f_70012059f0 | C |
| 0x7000586b40 | inserts into hash table, rehashes with __next_prime, calls f_7001206120 | C |
| 0x7000586fc0 | reallocates a vector of 32-byte elements, calls f_7000587100 | I |
| 0x7000587100 | passes field at +0x8 to tree destroyer f_70005872fc | I |
| 0x7000587110 | advances a 0x70-byte counter record and stores timestamp at +0x370 | I |
| 0x70005871f0 | walks list at global +0x900, calls f_70000571c0 and frees | I |
| 0x70005872fc | recursively frees both binary tree children then the node | I |
| 0x7000587350 | converts a time via mktime to chrono and stores it at +0x8 | C |
| 0x7000587410 | returns the constant 0, no other work | I |
| 0x7000587420 | replaces callback at +0x3c0 and releases the old one | I |
| 0x7000587478 | forwards field at +0x48 to Dear ImGui helper f_7000505950 | C |
| 0x7000587d70 | frees node and children depending on type at +0x18 | I |
| 0x7000587e2c | opens a file with fopen and parses it through std::filebuf | C |
| 0x7000588714 | destructor: calls f_70005888f0 then frees the object | I |
| 0x7000588880 | calls Dear ImGui helper on objects at +0x68 and +0x80 | C |
| 0x70005888f0 | destructor: clears block at +0xf18 and resets +0x440 pointer | I |
| 0x7000588a30 | recursively frees children, clears type at +0x18, frees node | I |
| 0x7000588c20 | switches on type at x1 and frees the subtree via f_7000588a30 | I |
| 0x7000588fb8 | tears down a local string stream with ios_base and basic_streambuf calls | I |
| 0x70005896e4 | reads the counter at +0x108, locale work when at least 1 | I |
| 0x70005897c0 | reallocates a string element, copying with memmove after operator new | I |
| 0x70005899a0 | reallocates a vector of 32-byte elements, freeing the old buffer | I |
| 0x7000589ae0 | returns zero | I |
| 0x7000589af0 | returns one | I |
| 0x7000589b00 | zero-fills a 0x9e0-byte object, stores a pointer, tails an init | I |
| 0x7000589bd0 | concatenates a path string for index up to 5, tail f_70001fffc0 | I |
| 0x700058a0e0 | formats a message with vsnprintf from a stack va_list | I |
| 0x700058a49c | vsnprintf into a 0x200-byte buffer, then NUL at +0x1ff | I |
| 0x700058a524 | copies the string at +0xb88 with strcpy | I |
| 0x700058a860 | allocates min(strlen,0x3f)+1 bytes and copies the string | I |
| 0x700058a8b0 | empty body; returns without touching state | H |
| 0x700058a8c0 | copies 16 bytes from x0 into the object at +0x970 | I |
| 0x700058a8e0 | copies vectors from +0x970 and resets counters at +0x158 and +0x160 | I |
| 0x700058a940 | compares +0x148 with x0, stores the result byte at +0x95c | I |
| 0x700058a9c0 | returns whether the byte at +0x95c is non-zero | I |
| 0x700058a9f0 | polls in a loop with usleep until f_70005748e0 signals | I |
| 0x700058ad20 | empty body; returns without touching state | H |
| 0x700058ad34 | thunk tail-calling f_700058ad50 and f_700058ad60 | I |
| 0x700058ad60 | initialises the timing block at +0xdb8 and zeroes +0x938 to +0x950 | I |
| 0x700058afa0 | constructs a graphics system object: pools, clears +0x520 and +0x95c | I |
| 0x700058b4b0 | allocates graphics memory for the size in +0xa80 and +0xc50 | I |
| 0x700058b690 | same allocation helper, calling f_70005b27b0 with x2 as size | I |
| 0x700058b870 | flushes the deferred list at +0xc28 using atomic add, freeing entries | I |
| 0x700058bd10 | atomic add on the counter at this+0x9d0 | I |
| 0x700058bd30 | allocates size x2 from the memory pool via f_70005b2d00 | I |
| 0x700058c080 | releases a pool block using the field at +0x50 via f_70005b2da0 | I |
| 0x700058c2d0 | lazily creates a 0x20-byte member when +0xd10 is null | I |
| 0x700058c608 | name-keyed asset lookup at +0xd18 under a thread mutex | I |
| 0x700058c768 | second name-keyed lookup at +0xd18, skipping when flag bit 3 set | I |
| 0x700058c8c0 | lookup variant reading flag byte +0x69 and key list at +0xd18 | I |
| 0x700058cec0 | copies up to 0xff characters into a stack buffer, then f_70013e72e0 | I |
| 0x700058cf60 | creates an asset record: operator new then f_70005bf000 construction | I |
| 0x700058d1e0 | loads a named asset: inserts into the map, tail f_70005c4090 | I |
| 0x700058d408 | releases a cached asset entry, freeing its storage | I |
| 0x700058d558 | builds a scratch texture pool from the caller's request | I |
| 0x700058d784 | name-keyed asset lookup with memcmp, defaulting to the string at +0xbd5 | I |
| 0x700058d920 | case-insensitive search of the asset list by name | I |
| 0x700058dcc0 | case-insensitive lookup comparing the key at +0x8 | I |
| 0x700058dfe0 | copies a name into a stack buffer then calls f_70013e72e0 | I |
| 0x700058e0e0 | linear search of the vector at +0x30 for pointer x1 | I |
| 0x700058e120 | case-insensitive compare using toupper, tail f_70005cd6c0 | I |
| 0x700058e278 | bounds-checked index into the vector at +0x30, tail f_70005cd9cc | I |
| 0x700058e2c0 | looks up an asset by name after copying up to 0xff characters | I |
| 0x700058e7dc | returns element x1 of the vector at +0x30, else zero | I |
| 0x700058e804 | sets or clears flag bit 5 at +0x68 from x1 | I |
| 0x700058e830 | takes the maximum of three arguments, adds 1, tail f_70005ce3b0 | I |
| 0x700058e8c0 | returns the first element of the container from f_70005cf380 | I |
| 0x700058e8e8 | branches on the mode at +0xc70, building or freeing an entry | I |
| 0x700058ea80 | TemplateSetCache lookup and insert under mutex, allocating entries | I |
| 0x700058f064 | inserts a set entry into the cache at +0xd78 under mutex | I |
| 0x700058f314 | cache lookup with rehash and insert at +0xd78 under mutex | I |
| 0x700058f7a8 | returns zero | I |
| 0x700058f7b0 | reallocates a hash bucket array, requiring a size multiple of 8 | I |
| 0x700058fa10 | hashes a key (byte and 8-byte field) and compares with memcmp | I |
| 0x700058fc40 | hash-combines key words: switches on length 0x20, 0x10 or 9 | I |
| 0x7000590090 | grows the hash table with __next_prime and reinserts nodes | I |
| 0x7000590500 | bit-counts two hash words, then frees three allocations | I |
| 0x7000590960 | thread teardown: clears the tls pointer and frees the thread struct | I |
| 0x70005921e0 | registers this+0x350 in the thread-local slot 0x11c0 | I |
| 0x7000592448 | computes a float: 16-bit field +0xa scaled by the byte +0x8 | I |
| 0x70005924a8 | extracts a masked bitfield from LD32[x1+index] and adds +0x4 | I |
| 0x7000592500 | loops over x4 entries, flushing each through f_70005a1700 | I |
| 0x70005925d0 | returns constant 0xf | I |
| 0x70005925e0 | returns constant 0x2f | I |
| 0x70005925f0 | returns constant 0x21 | I |
| 0x7000592b50 | selects a job (x0 or +0xde0), stores it at +0x780 and +0xda8 | I |
| 0x7000592b90 | ends a frame: waits on the kick then frees the job lists | I |
| 0x7000592d10 | submits a command through the vtable at +0xbf8 | I |
| 0x7000592e70 | waits for the display kick, then releases with f_70005a1d20 | C |
| 0x7000592ef0 | queues a job pointer into the array at +0xda0, maximum 8 | I |
| 0x7000592f30 | pops a queued job (count +0xbf0) and calls its slot +0x48 | I |
| 0x7000592fa0 | dispatches virtual slot +0x38 on the object at +0xbf8 | I |
| 0x7000592ff0 | destructor: installs vtables from +0xd90 and frees member +0x80 | I |
| 0x7000593030 | deleting destructor calling free and virtual delete slot +0x70 | I |
| 0x700059309c | unlocks, broadcasts the condition and forwards to slot +0x18 | I |
| 0x7000593170 | moves the object to the current thread, storing ids at +0x1c/+0x54 | I |
| 0x70005932a0 | waits on the thread mutex and signals the waiters | I |
| 0x7000593494 | tries to lock the thread object, using argument x1 | I |
| 0x7000593670 | broadcasts, then reports whether the waiter owner matched | I |
| 0x70005937f0 | secondary-base destructor: writes vtables at -0x8, frees +0x78 | I |
| 0x7000593830 | deleting destructor for the secondary base, tail f_70000001d0 | I |
| 0x70005938e4 | allocates and constructs a graphics object via operator new and f_7000593a60 | I |
| 0x7000593a60 | constructor: sets flags +0x98, +0x9c, +0xd4 and allocates arrays | I |
| 0x7000593c70 | allocates a block and records its size at +0x98 under mutex | I |
| 0x7000593e2c | returns a block to the pool via f_7000593f8c | I |
| 0x7000593f8c | unlinks a block under the mutex at +0x2c, then frees it | I |
| 0x7000594088 | allocates and records a second counter at +0xd0 under mutex | I |
| 0x7000594244 | returns a fresh or existing block, storing it at pointer x23 | I |
| 0x7000594420 | walks the free list under the mutex at +0xe0 | I |
| 0x7000594530 | validates a block header and decrements its use count at +0x30 | I |
| 0x7000594670 | walks the free list under the mutex at +0xe8 | I |
| 0x70005947a0 | validates a block and decrements the count at +0x30 | I |
| 0x70005948e0 | allocates memory with MemAlign and inserts the block under mutex | C |
| 0x7000594a70 | copies descriptor fields +0x60 and +0x2c into a record at +0x10 | I |
| 0x7000594ac0 | decrements the refcount halfword at +0x1c, releasing at zero | I |
| 0x7000594b10 | allocates a pool block and validates it via f_70005947a0 | I |
| 0x7000594cdc | decrements the counter at +0x14, releasing when it reaches zero | I |
| 0x7000594d40 | large pool allocation: an array via operator new[] under mutex | I |
| 0x70005952fc | allocates an array from the graphics pool with operator new[] | I |
| 0x7000595460 | pool allocation with retry through f_7000594088 and counter +0xd0 | I |
| 0x7000595770 | grows a vector of 16-byte elements, tail f_70005958fc | I |
| 0x7000595910 | second vector-grow helper of 16-byte elements, tail f_7000595a9c | I |
| 0x7000595ab0 | initialises a hash set: zeroed buckets, capacity 7 | I |
| 0x7000595c70 | keyed insert into the set under a thread mutex at +0xc90 | I |
| 0x7000595e50 | destructor: installs the vtable and destroys the handle map | I |
| 0x7000596050 | insert or erase in the map at +0xc90 under mutex | I |
| 0x7000596238 | deleting destructor: f_7000595e50 then free | I |
| 0x700059625c | guarded dispatch to f_70005962b0 under the mutex at +0x80 | I |
| 0x70005962b0 | rebuilds the texture cache at +0xa0a0, releasing stale entries | I |
| 0x70005965f0 | inserts a texture record: finds via f_7000599330, then f_70005994b0 | I |
| 0x7000596880 | removes stale texture entries through f_70005c009c and f_70005bffa4 | I |
| 0x7000596aa0 | inserts a texture entry under the mutex at +0x80 | I |
| 0x7000596e80 | releases a texture handle reference when it is non-null | I |
| 0x7000597060 | releases a texture: compares handles and clears the slot | I |
| 0x7000597190 | adds a name-keyed entry to the map at +0x80 | I |
| 0x7000597278 | second keyed insert that reuses a freed map node | I |
| 0x700059755c | creates the hash set at +0x1d0 and allocates its storage | I |
| 0x7000597710 | inserts or overwrites a map entry, moving existing nodes | I |
| 0x7000597b50 | rebuilds the bucket array of a hash set via f_7000597db0 | I |
| 0x7000598390 | relinks a bucket node, comparing texture handles first | I |
| 0x7000598580 | second relink variant starting from the node at +0x8 | I |
| 0x7000598770 | unlinks a node and clears the head pointer | I |
| 0x70005988b0 | detaches a node and hands it to the caller at +0x18 | I |
| 0x70005989e0 | moves a range of 8-byte nodes using f_7000598d80 comparisons | I |
| 0x7000598d80 | compares two node keys and swaps their contents | I |
| 0x7000598ec0 | unlinks and destroys a texture node, releasing its handle | I |
| 0x7000599000 | rebalances nodes when the count x2 is at least 2 | I |
| 0x7000599170 | second rebalance helper guarded by x3 at least 2 | I |
| 0x7000599330 | finds the node whose key matches LD64[x1] | I |
| 0x70005994b0 | grows the texture hash table with __next_prime and inserts | I |
| 0x7000599880 | inserts a node into a bucket chain, marking it occupied | I |
| 0x70005999e0 | hash lookup: f_700058fc40 then memcmp of the key | I |
| 0x7000599c10 | same hash-and-memcmp lookup used by the second insert path | I |
| 0x7000599e40 | grows the map through __next_prime and f_700059a2d0 rehash | I |
| 0x700059a2d0 | reallocates the bucket array for a map of 8-byte nodes | I |
| 0x700059a530 | large inlined bucket-chain walk and node insert | I |
| 0x700059e114 | frees a node payload pointer, storing it first at x8+0x8 | I |
| 0x700059e140 | handles kick completion and clears the fields at +0x14 and +0x1c | C |
| 0x700059e9d0 | returns this+0x738 | I |
| 0x700059e9e0 | returns this+0x760 | I |
| 0x700059e9f0 | loads a render job by name into +0x380 after flushing | I |
| 0x700059ebe0 | locks the job list at +0xc58+0x190 through a thread mutex | I |
| 0x700059ed00 | filters and inserts a render job into the list at +0xcd0 | I |
| 0x700059ef30 | runs a render pass: resets the +0x8e8 counters and submits jobs | I |
| 0x700059f1f0 | runs the pass only when the flag at +0xc5c is set | I |
| 0x700059f440 | returns the current render job at +0xcd0 after flushing | I |
| 0x700059f480 | ensures the object at +0x380 exists, tail f_70005aa190 | I |
| 0x700059f520 | same guard for +0x380, submitting via f_70005a7b00 | I |
| 0x700059f5c0 | grows the vector at +0xdb8 with operator new | I |
| 0x700059f7f0 | returns this+0x870 | I |
| 0x70005a08e0 | allocator shim: MemAlign on the pool at +0xf08 | C |
| 0x70005a0910 | deallocator shim: frees from the pool at +0xf08 | I |
| 0x70005a0930 | reallocation shim choosing f_700055aff0 or f_700055afd0 | I |
| 0x70005a0960 | applies a performance-mode change, reading bytes at +0xc55 | C |
| 0x70005a0aa0 | searches the list at +0xdb8 for the range x0 to x0+x1 | I |
| 0x70005a0c90 | maps quality level x0 to a setting and calls f_70005a0960 | I |
| 0x70005a0d20 | for x1 at least 1, releases entries from the list at +0x178 | I |
| 0x70005a0de0 | same loop over the entries at +0x180 | I |
| 0x70005a0fe0 | returns slot +0x138 of the two-entry table when x0 <= 1 | I |
| 0x70005a1010 | returns slot +0x148 of the same two-entry table | I |
| 0x70005a1040 | stores x1 in table slot +0x138 for index x0 | I |
| 0x70005a1060 | stores x1 in table slot +0x148 for index x0 | I |
| 0x70005a1080 | picks the frame slot (bit 0 of +0x18), tail f_70005a70d4 | I |
| 0x70005a10a0 | same slot selection, tail f_70005a71b4 | I |
| 0x70005a10c0 | returns this+0x8f0 | I |
| 0x70005a10d0 | indexes per-view records: +0xc88 + x0*0x211a70 + flag*0x18d38 | I |
| 0x70005a1100 | consumes the pending job and copies the flag +0x728 into +0x729 | I |
| 0x70005a1270 | sets the flag words +0x72c and +0x730 from float comparisons | I |
| 0x70005a12a0 | picks a system by x2 bit 0 and dispatches its +0xe18 slot | I |
| 0x70005a1300 | calls the null hook f_700058a8b0 then the submit f_70005a1330 | I |
| 0x70005a1b90 | tail-calls f_70005a4730 with this+0x8f0 and zero arguments | I |
| 0x70005a1bbc | clamps an index to 7 and submits via f_70005af13c and f_70005a7b00 | I |
| 0x70005a1d20 | clears the busy flags +0x728 and +0x94c, releasing the kick | I |
| 0x70005a1f50 | takes the mutex at +0xcd0+0x118 and signals the job list | I |
| 0x70005a2070 | returns zero | I |
| 0x70005a2080 | returns zero | I |
| 0x70005a2090 | empty body; returns without touching state | H |
| 0x70005a20a0 | empty body; returns without touching state | H |
| 0x70005a20b0 | empty body; returns without touching state | H |
| 0x70005a20c0 | empty body; returns without touching state | H |
| 0x70005a20d0 | maps the key at +0x8f0 to a table entry, upper 32 bits | I |
| 0x70005a2100 | empty body; returns without touching state | H |
| 0x70005a2110 | creates Display Engine and System Graphics once, guarded by +0xc48 | C |
| 0x70005a2170 | empty body; returns without touching state | H |
| 0x70005a2180 | empty body; returns without touching state | H |
| 0x70005a2190 | builds the texture table at +0x38 once, guarded by an atomic flag | I |
| 0x70005a37b0 | sorts a range of 16-byte records using f_70005a3c40 | I |
| 0x70005a3c40 | compares keys and swaps two records during the sort | I |
| 0x70005a3dc0 | creates the depth buffer and post-resolve display targets, then submits | C |
| 0x70005a4654 | rebuilds the post-resolve target and resubmits the frame | C |
| 0x70005a4730 | submits the frame: reads count at +0x2308 and dispatches per target | I |
| 0x70005a5370 | returns table entry 0 or 1 from +0xde8 based on x1 | I |
| 0x70005a5388 | returns entry min(x1,4) of the table at +0xdf0 | I |
| 0x70005a53a8 | initialises a 0x22c8-byte frame-display object and its targets | I |
| 0x70005a5810 | releases a shader-cache entry at +0x10 after f_70005a5860 | I |
| 0x70005a5860 | releases a shader program, freeing the objects under +0x9c0 | I |
| 0x70005a62f0 | grows a vector of 8-byte elements and copies its entries | I |
| 0x70005a691c | returns a vector element by index after a sign check | I |
| 0x70005a6970 | case-insensitive name lookup over an array, returns match or 0 | C |
| 0x70005a6bf0 | bounds-checks index x1 against vector at +0x10, returns element | I |
| 0x70005a6c18 | three-level lookup with 0x18 stride, returns pointer at +0x10 | I |
| 0x70005a6c40 | case-insensitive three-level lookup, returns int field at +0xc | C |
| 0x70005a6ff8 | reads int at +0x8 of 0x18-stride entry indexed by x1 | I |
| 0x70005a7010 | reads int at +0x8 of 0x18-stride entry indexed by x1,x2 | I |
| 0x70005a7030 | reads pointer at +0x10 through three 0x18-stride indexes | I |
| 0x70005a7058 | two-level lookup, adds 0x4c0 then calls f_700000e650 | I |
| 0x70005a7094 | stores x8 and clears a thread-local slot at tpidr+0x11c8 | I |
| 0x70005a70d4 | operates on the thread-local block at tpidr+0x11d0 | I |
| 0x70005a71b4 | reads the thread-local object at tpidr+0x11d0 and its head | I |
| 0x70005a726c | unlinks the pointer read from x0 then frees it | C |
| 0x70005a7284 | second unlink-and-free pair: stores next then frees node | C |
| 0x70005a729c | builds a resource using memory-pool and graphics-pool allocators | I |
| 0x70005a7690 | chooses command-buffer or control-memory allocator by mode | C |
| 0x70005a7b00 | virtual dispatch through the object vtable pointer at +0xd98 | I |
| 0x70005a7ba4 | updates the quad constant buffer via f_70005a2190 then dispatches | I |
| 0x70005a8020 | large command-buffer build path calling f_70005a10c0 | I |
| 0x70005a88b4 | copies data with memcpy then virtual-dispatches via +0x908 | C |
| 0x70005a8a94 | sets byte flag at +0x10 then calls virtual slot +0x9d0 | I |
| 0x70005a8b30 | copies command-buffer bytes with memcpy then tail-calls f_70005a8df0 | C |
| 0x70005a8df0 | zeroes quadwords at +0x90, +0x98, +0xa0 during teardown | I |
| 0x70005a8e4c | allocates a 0x230-byte object, zeroes tail, stores at +0x8 | C |
| 0x70005a8f30 | empty stub, no operations in the body | H |
| 0x70005a8f40 | destructor releases children then frees, uses +0x107000 region | C |
| 0x70005a9070 | frees every node in the list reached from +0x10 | C |
| 0x70005a90c4 | allocates a 0x230-byte object and forwards to f_70005a78a0 | C |
| 0x70005a92ec | calls f_70005a0aa0 on crowd sub-object at +0xaa8 | I |
| 0x70005a9374 | virtual call on +0x8 sub-object via +0xcb0, argument 2 | I |
| 0x70005a93ac | virtual call on +0x8 sub-object via +0xcb0, argument 1 | I |
| 0x70005a93e4 | virtual call on +0x8 sub-object via +0xcb0, argument 8 | I |
| 0x70005a941c | dispatch-dimension variant: virtual call with argument 8 | I |
| 0x70005a9454 | virtual call with argument 8, stores result at +0x50 | I |
| 0x70005a9654 | converts two colour components with powf and packs them | C |
| 0x70005a9818 | loads a probe texture via f_70005a0aa0, clears +0x1a8 | I |
| 0x70005a9fe4 | render-state setup calling f_70005ac470 and f_70005ad1e0 | I |
| 0x70005aa0d4 | virtual call via +0xcb0 with argument 0x12 | I |
| 0x70005aa10c | second virtual call site via +0xcb0 with 0x12 | I |
| 0x70005aa144 | virtual call through the sub-object vtable at +0xc90 | I |
| 0x70005aa190 | updates the +0x108000 region, delegating to f_70005af040 | I |
| 0x70005aa510 | issues a quad draw through f_70005a9960 (quadConstBuffer) | C |
| 0x70005aa8d0 | constructs a mutex-guarded container with thread-local destructor | C |
| 0x70005ab440 | container variant reading entry count at +0x118 under mutex | I |
| 0x70005abe10 | tears down graphics-pool objects while holding a shared mutex | I |
| 0x70005ac140 | second teardown variant over the +0xd00 state block | I |
| 0x70005ac470 | rebuilds container entries via f_70005aa8d0 and f_70005ab440 | I |
| 0x70005ac890 | compares entries by key at +0x4 after calling f_70005a7b00 | I |
| 0x70005aca00 | insert/erase path calling f_70005aa8d0 and f_70005ab440 | I |
| 0x70005acd30 | destructor storing a vtable-derived pointer at +0 then freeing | C |
| 0x70005acdc8 | registers the object in render state and stores it via TLS | I |
| 0x70005ace28 | clears thread-local flag, returns bit test of +0x208 field | I |
| 0x70005acea0 | tests a bitfield at +0x80 and branches on its flags | I |
| 0x70005ad1e0 | tests flag at +0xd44+0x401 then calls f_70005adc60 | I |
| 0x70005ad300 | copies a hash table, sizing buckets with __next_prime | C |
| 0x70005ad670 | allocates 8-aligned bucket storage and constructs entries | C |
| 0x70005ad8d0 | fills a 0xf4-byte record with 0x01 bytes then clears +0xf4 | I |
| 0x70005adb80 | copies 0xf4 bytes of record state with memcpy | C |
| 0x70005adc60 | per-entry processing loop calling f_70005aec30 and f_70005aed84 | I |
| 0x70005aec30 | virtual call via vtable +0x730 on the +0xb0c member | I |
| 0x70005aed84 | indexes elements by x1*8 then calls f_70005a7b00 | I |
| 0x70005aef34 | copy-constructs a 0x138-byte record, zeroing padding fields | I |
| 0x70005aefa8 | copies record fields up to +0x118 and clears byte +0x149 | I |
| 0x70005af014 | virtual call on +0x88 member when flag at +0x148 set | I |
| 0x70005af040 | tests byte at +0x149 then delegates to f_70013e72e0 | I |
| 0x70005af13c | maps code 0x25..0x9a through a byte table at +0x9e2 | I |
| 0x70005af2f8 | resolves a display target, returns format 0x10 or 0x100 | I |
| 0x70005af4f4 | allocates width*height graphics memory and fills the descriptor | C |
| 0x70005af820 | creates a graphics resource: queries f_70005b6790 then allocates | I |
| 0x70005afb80 | validates enum 1..0x9b and loads table entry at +0xad0 | I |
| 0x70005afba4 | initialises descriptor extents at +0x20, +0x28 and +0x34 | I |
| 0x70005afbc4 | releases the handle at +0x20 and frees through the graphics pool | I |
| 0x70005afc68 | allocates graphics memory sized from fields +0xa38 and +0xa80 | I |
| 0x70005afe24 | queries f_70005b6790 and stores the result at +0x30 | I |
| 0x70005afe4c | zero-fills a 0x4000-byte region at +0x410 | C |
| 0x70005aff88 | constructs the object, clears +0x48 and memsets a buffer | I |
| 0x70005b04b0 | loops calling f_700000e16c over a range ending at 0x7fffc0 | I |
| 0x70005b04f0 | virtual teardown releasing the thread-local object at tpidr+0x18 | I |
| 0x70005b05e0 | calls f_70005a1b70 and branches on its low bit | I |
| 0x70005b06a0 | sets a 32-bit flag at +0x748 indexed by result&1 | I |
| 0x70005b0720 | GPU-state emission path building a command batch | C |
| 0x70005b0ca0 | second GPU-state command variant, keeps argument at sp+0x40 | I |
| 0x70005b12e0 | attaches an object at +0x380 to s_pEngineGraphicsContext | C |
| 0x70005b1390 | iterates the command list at +0x120, submits f_70005b1730 | I |
| 0x70005b15f0 | submits a command with count x22*x1 through f_70005b1730 | I |
| 0x70005b1730 | command encoder calling f_700055df00 and f_700058bd30 | I |
| 0x70005b1fa0 | allocates 0x1000 bytes through the allocator at +0xd00 | I |
| 0x70005b2600 | frees graphics-pool memory sized from the field at +0xa28 | I |
| 0x70005b27b0 | frees the allocation through the allocator at +0xd10 | I |
| 0x70005b2810 | aligned allocation from the allocator at +0xd38 | C |
| 0x70005b2840 | free through the allocator at +0xd38 | I |
| 0x70005b2860 | allocates aligned memory and registers it with f_700055aff0 | I |
| 0x70005b2bd0 | allocation wrapper reporting failure to alloc_failed_report.txt | C |
| 0x70005b2d00 | frees or allocates through the allocator at +0xd08 | I |
| 0x70005b2da0 | free path through nn::mem::StandardAllocator at +0xd08 | C |
| 0x70005b2e40 | zero-allocates a block then hands it to f_70005b2860 | I |
| 0x70005b2f30 | empty stub, no operations in the body | H |
| 0x70005b2f40 | second empty stub with no operations | H |
| 0x70005b2f50 | prints allocator statistics and reports a failed allocation | C |
| 0x70005b3104 | initialises a descriptor: writes 6 to +0, +0x74, +0x81 | I |
| 0x70005b3168 | copies a 0x84-byte descriptor with memcpy | C |
| 0x70005b3180 | loads a shader-program description and allocates its storage | I |
| 0x70005b35d0 | searches the program array at +0xc8 by strcmp | C |
| 0x70005b36d0 | frees a buffer from the +0xd00 pool when +0x10 set | I |
| 0x70005b6360 | builds a shader variant, comparing counts at +0x8 | I |
| 0x70005b64e8 | releases shader buffers via f_70005b27b0 and f_70005b2da0 | I |
| 0x70005b6720 | returns element count minus one of vector at +0xc8 | I |
| 0x70005b6790 | dispatches by the state byte at +0x10 to codec helpers | I |
| 0x70005b7a70 | allocates and fills the shader input-layout attribute array | I |
| 0x70005b7b8c | inserts an input-layout element, shifting the vector with memmove | C |
| 0x70005b7e00 | destroys input-layout vector storage, deleting its array | C |
| 0x70005b8ed0 | erases one element, freeing its storage | I |
| 0x70005b9200 | destructor walking a container and freeing its nodes | I |
| 0x70005b95a0 | assigns a range, reallocating and moving elements | I |
| 0x70005b98a0 | releases vector storage and reports via f_700000e650 | I |
| 0x70005b9b10 | grows a hash table, allocating buckets via __next_prime | C |
| 0x70005b9e70 | allocates 8-aligned bucket array and constructs nodes | C |
| 0x70005bad40 | compares two table entries by their name strings | C |
| 0x70005baec0 | three-way key comparison using strcmp and an int field | C |
| 0x70005bb050 | equality test combining the key comparison helpers | C |
| 0x70005bb2b0 | compares keys then reports mismatch via f_700000e650 | C |
| 0x70005bb3f0 | reserves capacity for 64-byte elements in a vector | I |
| 0x70005bb550 | rebuilds the shader resource list, moving entries with memmove | C |
| 0x70005bc6d0 | walks a tree node calling f_70005bccd0 | I |
| 0x70005bc880 | swaps two entries in a 0x18-stride table | I |
| 0x70005bca40 | partitions a small array, delegating to f_70005bc880 | I |
| 0x70005bccd0 | insertion-sort step using f_70005bc880, incrementing an index | I |
| 0x70005bd170 | copies a 0xf4-byte state block and mirrors flag +0x1ec | C |
| 0x70005bd1f0 | appends index x1 to list at +0x740, capping at 0x400 | I |
| 0x70005bd360 | finds a program by name using strcmp | C |
| 0x70005bd420 | second shader-list append variant writing 16-bit indices | I |
| 0x70005bddd0 | name lookup then adjusts the +0xf40 region pointer | C |
| 0x70005bdea0 | strcmp lookup walking the list at +0xa8 | C |
| 0x70005bdf80 | combines lookup helpers to match a shader by name | C |
| 0x70005be140 | name lookup wrapper adjusting the +0xf40 pointer | C |
| 0x70005be1f0 | releases the buffer at +0x10 to the +0xd00 pool | I |
| 0x70005be290 | interns a name string in the table at +0xbc8 | C |
| 0x70005be500 | hash-table lookup or insert comparing keys with memcmp | C |
| 0x70005be9a0 | allocates and fills a bucket array of pointers | I |
| 0x70005bec40 | key comparison via memcmp then tail into f_70005c1610 | C |
| 0x70005bf000 | constructs a Flux class-broker handle from +0x1f8 | C |
| 0x70005bf130 | sets up broker vtable then calls f_70005bf200, clearing +0 | I |
| 0x70005bf200 | destroys a program object, releasing its stored references | I |
| 0x70005bf544 | deleting destructor: f_70005bf130 then free | C |
| 0x70005bf568 | writes a min/max extent from the +0x20e entry into +0x4 | I |
| 0x70005bf630 | copy-constructs a render-target record, testing bit 10 of +0x20f | I |
| 0x70005bf798 | returns slot pointer at +0x28 selected by count +0x20e | I |
| 0x70005bf850 | indexes the 0x20-stride array at +0xd8 by count and mask | I |
| 0x70005bfb40 | loads a payload into target buffers at +0x4a0 and +0x4b0 | I |
| 0x70005bff44 | resets flags at +0x211 and +0x213 then calls f_7000594ac0 | I |
| 0x70005bffa4 | stores a slot pointer at +0x28+x1*8 and mode at +0x20e | I |

</details>
<details>
<summary>0x70005c0000 – 0x70005fffff · 440 functions</summary>

| Address | Role | Tag |
|---|---|---|
| 0x70005c0018 | checks slot validity at +0xf4 then tail-dispatches | I |
| 0x70005c00e0 | copies a 0x40-byte name into +0x98 with strncpy | C |
| 0x70005c01b4 | returns slot pointer at +0x28 selected by the +0x20e byte | I |
| 0x70005c0260 | decodes a stream, logging failures with %s and %d | C |
| 0x70005c0798 | broadcasts a method call via Method_Broadcaster at +0x220 | C |
| 0x70005c0c58 | creates a 0x50-byte broadcast node and inserts it | C |
| 0x70005c0e54 | unlinks or replaces a list node comparing +0x20 links | I |
| 0x70005c0f90 | inserts a node into the broadcaster map, growing when needed | C |
| 0x70005c1310 | allocates the 8-aligned bucket array for the map | C |
| 0x70005c158c | allocates a 0x10-byte handle holding a vtable-derived pointer | C |
| 0x70005c1610 | destroys a broadcaster node, releasing its key and storage | I |
| 0x70005c1b5c | initialises the node at +0xa8 and bumps a refcount atomically | I |
| 0x70005c1bb0 | frees a node chain beginning at +0x10 | I |
| 0x70005c1f64 | copy-constructs a texture record when bit 0 of +0x1b8 set | I |
| 0x70005c2b48 | resolves a slot via f_70005bf798 then maps its format | I |
| 0x70005c2c20 | picks the +0x48 slot entry and applies f_70005af2f8 | I |
| 0x70005c2ce8 | maps a pixel format to BC1_UNORM_NO_ALPHA and creates the texture | C |
| 0x70005c3008 | copy-constructs a slot-conditional texture record from five arguments | I |
| 0x70005c3158 | computes the texture byte size and stores it at +0x30 | I |
| 0x70005c3270 | uploads a BC1 texture: creates it then commits via f_7000595460 | C |
| 0x70005c344c | allocates a texture object and initialises its header | C |
| 0x70005c35c0 | initialises object flags: +0x8=7 and +0x40000+0x128 | I |
| 0x70005c3860 | destroys the container at +0x68 and frees its storage | I |
| 0x70005c3958 | deleting destructor: f_70005c3690 then free | C |
| 0x70005c3980 | locked insert into a mutex-guarded map via f_70005c6a20 | C |
| 0x70005c3c20 | mutex-protected map update calling f_70005c6a20 | C |
| 0x70005c4090 | locked lookup in the map at +0x40000 via f_70005c7dd0 | C |
| 0x70005c4380 | releases a shared object, checking flag at +0x4001a0 | I |
| 0x70005c45f0 | drops a reference on the +0x40000 container slot | I |
| 0x70005c46b0 | walks a chain of shared objects via f_70005d5bfc | I |
| 0x70005c4838 | inserts into the map at +0x70 via f_70005c6e30 | I |
| 0x70005c49a0 | long mutex-guarded rebuild of the +0x40000 container | C |
| 0x70005c53f0 | destroys container elements from +0x18, invoking f_70005cbdc0 | I |
| 0x70005c57b0 | mutex-guarded insertion keyed by the +0x20f flag | C |
| 0x70005c5a20 | streams a file, reporting failures as %s (%d) | C |
| 0x70005c6090 | allocates a shared object and builds its control block | C |
| 0x70005c6980 | walks and frees a node chain starting at x1 | C |
| 0x70005c6a20 | hash-table probe for a key using a 64-bit mix constant | I |
| 0x70005c6cd0 | inserts a node, computing its bucket from bit counts | I |
| 0x70005c6e30 | looks up a key by hash, returning 0 when absent | I |
| 0x70005c6f64 | sets vtable at +0x508 and forwards to shared_weak_count | I |
| 0x70005c6f78 | destroys the control block, releasing the shared count | I |
| 0x70005c71b0 | grows a hash map: allocates buckets and rehashes | C |
| 0x70005c7550 | allocates 8-aligned bucket storage for the map | C |
| 0x70005c77b0 | second map-growth path allocating buckets | C |
| 0x70005c7b70 | allocates the bucket array and constructs nodes for growth | C |
| 0x70005c7dd0 | hash lookup for a key, returning 0 when not found | I |
| 0x70005c7f10 | inserts a new node with hash computed from bit counts | I |
| 0x70005c8070 | inserts a node into the map with a computed bucket | I |
| 0x70005c81d0 | grows another map: allocate buckets then rehash | C |
| 0x70005c8580 | allocates a bucket array with operator new and fills it | I |
| 0x70005c87e0 | searches a hash table for a key, returns 0 if absent | I |
| 0x70005c8920 | rehashes an unordered container to the next prime bucket count | I |
| 0x70005c8ce0 | allocates a new bucket array and relinks existing nodes | I |
| 0x70005c9ac0 | builds 16-byte elements over the first-to-last range | I |
| 0x70005c9e60 | compares a key with range bounds and copies the element | I |
| 0x70005cb220 | moves a hash container's nodes into a new table | I |
| 0x70005cb690 | splices a node between lists after comparing +0x10 keys | I |
| 0x70005cb800 | constructs a thread with its mutex and condition variable | C |
| 0x70005cb960 | container destructor: calls f_70005cba60 then frees storage | I |
| 0x70005cba60 | walks and frees the node chain reached through +0x28 | I |
| 0x70005cbc20 | destroys hash buckets and releases shared counts | I |
| 0x70005cbdc0 | rehashes a table to the next prime via f_70005c7550 | I |
| 0x70005cc160 | inserts elements into the bucket array, moving the tail by memmove | I |
| 0x70005cc680 | grows a buffer and moves its elements with memmove | I |
| 0x70005cc810 | reallocates the vector storage and memmoves old elements | I |
| 0x70005cc998 | virtual deleting destructor writing the TLS byte at +0x180 | I |
| 0x70005cc9dc | virtual destructor passing field +0x8 to f_70005c6090 | I |
| 0x70005cca28 | destructor installing the vtable at +0x590 then base dtor | I |
| 0x70005cca38 | deleting destructor installing the vtable at +0x590 then frees | I |
| 0x70005cca90 | allocates a vector of futures and fills it | I |
| 0x70005ccd60 | locks a mutex and destroys the sub-objects at +0x8 and +0x18 | I |
| 0x70005ccf80 | grows a vector of futures by one element | I |
| 0x70005cd1c0 | locks the mutex, inserts an entry, notifies the condition variable | I |
| 0x70005cd2e0 | rehashes an unordered map to a prime bucket count | I |
| 0x70005cd69c | frees the pointee and clears the owning slot | I |
| 0x70005cd6c0 | zeroes a descriptor then forwards to f_700058e7dc | I |
| 0x70005cd7d0 | locks the mutex at +0x1e8 and rebuilds a vector of entries | I |
| 0x70005cd930 | locks the +0x1e8 mutex and clears two table slots | I |
| 0x70005cda20 | allocates objects from the memory and graphics pools | I |
| 0x70005ce00c | copies the record at +0x98 and calls f_70005bf8a4 | I |
| 0x70005ce1b0 | copies the record at +0x98 then calls f_70005c009c | I |
| 0x70005ce3b0 | forwards the record to f_70005c3008 then f_70005d73f0 | I |
| 0x70005ce554 | forwards a request with opcode 3 to f_700058d784 | I |
| 0x70005ce590 | forwards a request with opcode 7 to f_700058d784 | I |
| 0x70005ce5d0 | tests the 16-bit count at +0x20 and decodes a string header | I |
| 0x70005ce76c | runs a guarded one-time initialisation then f_70005cea40 | I |
| 0x70005cea40 | copies resource records with memcpy and notifies listeners | I |
| 0x70005cef54 | validates the TX12 texture magic then tail-calls f_70005cea40 | C |
| 0x70005cefc0 | allocates and memsets vector storage from the pool | C |
| 0x70005cf150 | compares string keys with memcmp against the table | I |
| 0x70005cf380 | loads a stadium texture, building the path from /Stadiums/ | C |
| 0x70005d0860 | builds a name string and looks up its entry | I |
| 0x70005d0a2c | constructs a std::string from the given string view | C |
| 0x70005d0a50 | upper-cases a string in place with toupper | C |
| 0x70005d0b48 | allocates a 0x70-byte asset named with .$(EXT_TEX) | C |
| 0x70005d0d30 | allocates and loads a named asset, then f_70005bf000 | I |
| 0x70005d16c0 | allocates and memsets an array from the memory pool | C |
| 0x70005d1858 | reserves 0x10 bytes and forwards to f_70005d1930 | I |
| 0x70005d1930 | submits a DXT texture work item into a map | I |
| 0x70005d1db0 | guarded one-time init copying 0x10-byte records | I |
| 0x70005d1f80 | caches a lazily initialised pointer pair in a global | I |
| 0x70005d204c | atomically reads a flag byte and returns the cached pointer | I |
| 0x70005d2100 | rehashes the pool map to the next prime bucket count | I |
| 0x70005d24a0 | allocates an 8-byte-aligned node array from pool +0xf38 | I |
| 0x70005d2a54 | returns the thread-local scratch string buffer at TLS+0x125c | I |
| 0x70005d4408 | indexes the 0x118-stride table at +0x398 | I |
| 0x70005d4440 | returns the +0x398 table entry via f_70012b33fc | I |
| 0x70005d4464 | resolves an entry by the index at +0x98 | I |
| 0x70005d44bc | resolves a resource through the tables at +0x398 and +0x3a0 | I |
| 0x70005d46a4 | allocates a resource entry from the pool and registers it | I |
| 0x70005d4820 | reads the thread-local pointer at TLS+0x1248 | I |
| 0x70005d488c | reads the 32-bit thread-local flag at TLS+0x1258 | I |
| 0x70005d48e8 | reads the 8-bit thread-local flag at TLS+0x31 | I |
| 0x70005d4910 | copies a string into thread-local storage, forwards to f_7001283304 | I |
| 0x70005d49c0 | decodes a texture stream, reporting failures via f_70005d5db0 | C |
| 0x70005d4ec0 | locks the mutex and inserts entries into the pool map | I |
| 0x70005d50e0 | tests flag bit 0x400 at +0x20f and sets up a resource | I |
| 0x70005d5350 | stages arguments on the stack and calls f_70005d50e0 | I |
| 0x70005d54fc | virtual teardown of the pools, tail-calling f_70005d49c0 | I |
| 0x70005d55c0 | locks and inserts a resource entry via f_7000593c70 | I |
| 0x70005d5898 | indexes a 0x20-stride table, forwards +0xd8 to f_70005d55c0 | I |
| 0x70005d58b4 | resolves the entry at +0x48 and forwards to f_70005d55c0 | I |
| 0x70005d59a0 | registers a resource with a byte flag via f_7000593c70 | I |
| 0x70005d5a4c | allocates an object holding the pool chunk at +0x28 | I |
| 0x70005d5bfc | frees pool chunks and unregisters the entry at +0x28 | I |
| 0x70005d6000 | copies a decoded block with memcpy and hands it to f_70013e6a30 | I |
| 0x70005d6140 | allocates and memsets vector storage from the pool | C |
| 0x70005d62d8 | tests stream field +0x4 against 7 and flag +0x20f | I |
| 0x70005d6378 | reads the 32-bit field +0xe8 of the 0x20-stride entry | I |
| 0x70005d6390 | decodes a compressed texture stream, size from +0x1c0 | C |
| 0x70005d69a0 | retries a stream decode, yielding with sched_yield | C |
| 0x70005d6c10 | allocates from pool +0xf38 and forwards to f_70005d6fd0 | I |
| 0x70005d6e80 | locks the +0x28 mutex and scans a node list | I |
| 0x70005d6fd0 | looks up a streaming texture slot and dispatches f_70005c0790 | I |
| 0x70005d70e0 | locks +0x28 and allocates a new stream entry | I |
| 0x70005d73f0 | switches on mode +0x1cc then calls f_70005d6fd0 | I |
| 0x70005d7650 | rehashes the texture-name map to the next prime | I |
| 0x70005d79c0 | allocates and fills the bucket and node array | I |
| 0x70005d7c20 | walks and frees the node list started at +0x10 | I |
| 0x70005d7c98 | frees the pointee and clears the owning slot | I |
| 0x70005d7cb0 | loads the input layout at +0x30 and runs f_70005d8fa0 | I |
| 0x70005d7de0 | frees the buffer at +0x10 back to pool +0xd00 | I |
| 0x70005d8900 | clears the element array at +0xf90 via f_70005d8e80 | I |
| 0x70005d895c | initialises a 0x38-byte descriptor from +0xcb0 | I |
| 0x70005d89a0 | allocates an array with operator new[] and memsets it | I |
| 0x70005d8ac0 | frees the array and resets the descriptor via f_70005dac30 | I |
| 0x70005d8be0 | creates an NVN shader input layout, logging errors | C |
| 0x70005d8e80 | destroys the input-layout arrays with operator delete[] | I |
| 0x70005d8f88 | returns element x0 of the array at +0xf90 | I |
| 0x70005d8fa0 | matches input-layout attribute names with strcmp and rebuilds array | I |
| 0x70005d97f0 | appends an element to the vector at +0xf90 | I |
| 0x70005d9ab0 | registers an input layout, deduplicating through the pool | C |
| 0x70005d9c90 | reads a 16-bit offset at +0xa of the last element | I |
| 0x70005d9d10 | forwards four arguments to f_70005af4d8 | I |
| 0x70005d9e40 | finds a named attribute with strcasecmp and stores its index | I |
| 0x70005d9f60 | searches the attribute list by name with strcasecmp | I |
| 0x70005d9fd0 | searches the attribute list by name with strcasecmp | I |
| 0x70005da040 | scans backwards for the first element with bit 4 set | I |
| 0x70005da070 | normalises an attribute name with toupper and memmove | I |
| 0x70005da3e0 | parses a layout attribute and reallocates its name string | I |
| 0x70005dac10 | clears a descriptor keeping the top 3 bits of +0x9 | I |
| 0x70005dac30 | frees input-layout storage from pools +0x3d0 and +0xd08 | I |
| 0x70005dafd8 | resets a component descriptor and stores the count at +0x34 | I |
| 0x70005db01c | frees the arrays then tail-calls f_70005db100 | I |
| 0x70005db100 | builds a large vertex descriptor, then f_70005db870 | I |
| 0x70005db870 | builds a descriptor variant, forwards to f_70005dbfe0 | I |
| 0x70005dbfe0 | copies descriptor data and forwards to f_70005dc370 | I |
| 0x70005dc370 | copies descriptor bytes, calling f_7000575b00 and f_70013e91ac | I |
| 0x70005dc6f0 | allocates a node array from pool +0xd00 and fills pointers | I |
| 0x70005dc990 | hash-inserts a component key into the pool | I |
| 0x70005dce00 | allocates and copies the table's nodes | I |
| 0x70005dd080 | grows the component pool hash table to the next prime | I |
| 0x70005dd630 | serialises a component into nlohmann JSON | C |
| 0x70005dd980 | writes a component object into nlohmann JSON | C |
| 0x70005ddb00 | compares a component key with memcmp | I |
| 0x70005ddd30 | grows a vector of 16-byte components | I |
| 0x70005dde80 | clears the component list at +0xf90 and rebuilds it | I |
| 0x70005ddfd0 | initialises render-state objects including blend mode kMODULATE_ALPHA_SATURATE | C |
| 0x70005de750 | returns the sub-object at +0x408 | I |
| 0x70005de760 | builds a state tree, allocating nodes with operator new | I |
| 0x70005de8c0 | allocates a render-state node linked at +0x18 | I |
| 0x70005deac0 | allocates a render-state node linked at +0x20 | I |
| 0x70005decbc | recursively frees a binary tree of nodes | I |
| 0x70005ded90 | destroys the array at +0x400 followed by +0x1760 | I |
| 0x70005e6710 | resets a 0x13ec0-byte state block and marks it active | I |
| 0x70005e6820 | indexes a table at +0xec8 and writes two 16-bit values | I |
| 0x70005e69d0 | appends an event record to the queue at +0x428 | I |
| 0x70005e6b40 | dispatches a game event id, tagging the calling thread | I |
| 0x70005e6d18 | posts event 0x46 with a 3-integer parameter block | I |
| 0x70005e6d6c | posts event 0x48 with a copied parameter block | I |
| 0x70005e6df4 | posts event 0x61 after computing parameters via f_70016703f0 | I |
| 0x70005e6ebc | builds and posts a player-card event to the dispatcher | I |
| 0x70005e71e0 | posts event 0x9f with zeroed float parameters | I |
| 0x70005e7290 | posts event 0xb9 carrying the caller's argument | I |
| 0x70005e72c0 | posts event 0xba with the caller's argument block | I |
| 0x70005e72f0 | posts event 0xbb with the caller's argument block | I |
| 0x70005e7320 | posts event 0xbc with the caller's argument block | I |
| 0x70005e7350 | posts an event carrying a -1.0f float argument | I |
| 0x70005e7454 | posts an event carrying a copied payload | I |
| 0x70005e7528 | posts an event with a computed multi-value parameter set | I |
| 0x70005e7718 | posts event 0x213 with fields from +0x50 and +0x60 | I |
| 0x70005e77a0 | posts an event only when the fourth argument is 3 or 4 | I |
| 0x70005e77f0 | posts an event only when the fourth argument is 3 or 4 | I |
| 0x70005e7840 | posts event 0x272 after preparing parameters with f_70005e8834 | I |
| 0x70005e794c | posts an event with a vector-register argument block | I |
| 0x70005e7a34 | posts event 0x1b2 reading state at +0x818 | I |
| 0x70005e7bf0 | posts event 0x221 with a copied payload | I |
| 0x70005e7d5c | posts event 0x223 carrying x1 as its parameter | I |
| 0x70005e7de8 | posts an event with a 12-register argument block | I |
| 0x70005e7f94 | fills a working-ring record and posts it | I |
| 0x70005e8238 | returns the pointer at +0x4c | I |
| 0x70005e8240 | posts event 0x197 with -1.0f and a zeroed block | I |
| 0x70005e82d8 | posts event 0x27f carrying two arguments | I |
| 0x70005e833c | posts event 0x40 with a -1.0f argument | I |
| 0x70005e839c | posts an event after building a 6-register argument block | I |
| 0x70005e8490 | copies transform fields from +0x7a0 into a state block | I |
| 0x70005e8594 | reads the 32-bit id at +0xb8 and forwards to f_7000d1ebb0 | I |
| 0x70005e85a0 | posts event 0x135 carrying x0 | I |
| 0x70005e85d0 | posts an event with a 4-field parameter block | I |
| 0x70005e8638 | posts an event after testing the flag from f_70005e8938 | I |
| 0x70005e86c0 | virtual-calls slot +0x10 of the object at +0x658 | I |
| 0x70005e86f4 | virtual-calls slot +0x18 of the object at +0x438 | I |
| 0x70005e8834 | tests that event id x1 is registered, forwards to f_7000a46f28 | I |
| 0x70005e8890 | computes a 12-bit masked index from x8 | I |
| 0x70005e8908 | tests bits 16+ of the 32-bit field at +0xc | I |
| 0x70005e8938 | queries f_70000a7360 and sets the byte at +0x678 | I |
| 0x70005e8990 | walks three nested byte pointers starting at +0x4c | I |
| 0x70005e89b0 | passes the child at +0x8 to f_70005e9ff0 | I |
| 0x70005e89c0 | frees the array between +0x0 and +0x8 | I |
| 0x70005e8a30 | pushes an object onto the intrusive list at +0x6e0 | I |
| 0x70005e8a70 | builds a node tree and releases the old nodes | I |
| 0x70005e9070 | allocates a Flux node and attaches it to pool +0xd00 | I |
| 0x70005e931c | creates a node from the free list at +0x4c8 | I |
| 0x70005e9490 | inserts a string-keyed entry, copying the key bytes | I |
| 0x70005e95d0 | registers a Flux entry class under a global label | C |
| 0x70005e9c30 | walks the linked list at +0x18 applying each callback | I |
| 0x70005e9de0 | searches a range for a matching 64-bit value | I |
| 0x70005e9e20 | searches the range at +0x60 for a matching value | I |
| 0x70005e9f1c | stores the wrapper vtable pointer at +0x688, calls f_700054b114 | I |
| 0x70005e9f30 | deleting destructor: constructs the wrapper then frees it | I |
| 0x70005e9f54 | sets the byte flag at +0x8 after copying the wrapper | I |
| 0x70005e9f7c | copy-constructs a wrapper and copies its flag byte | I |
| 0x70005e9fa8 | stores the wrapper vtable pointer at +0x688 | I |
| 0x70005e9fbc | constructs from +0x4f8 then frees (deleting destructor) | I |
| 0x70005e9ff0 | recursively frees a tree of nodes | I |
| 0x70005ea040 | rehashes a key map and inserts a new node | I |
| 0x70005ea3d0 | allocates and fills the map's nodes | I |
| 0x70005ea630 | computes the key hash and stores a new node | I |
| 0x70005ea790 | rehashes the pointer-keyed node map | I |
| 0x70005eab70 | allocates 64-byte-aligned block then rebuilds table via f_70005eadd0 | I |
| 0x70005eadd0 | grows hash table: __next_prime bucket count, then allocates nodes | C |
| 0x70005eb150 | allocates 64-byte-aligned node block for the table insert | I |
| 0x70005eb3b0 | looks up bucket node at +0x8 and allocates a new node | I |
| 0x70005eb4c0 | counts 8-byte elements from +0x0/+0x8 then tail f_70005ebb00 | I |
| 0x70005eba10 | returns when pointers equal, else clears the node at +0x8 | I |
| 0x70005ebb00 | destroys pair members at +0x8 and +0x18 until x0 equals x1 | I |
| 0x70005ebbb0 | reads key pointer at +0x20 from the node and compares entries | I |
| 0x70005ebd80 | clears the container member at frame+0x18 via f_700054a2cc | I |
| 0x70005ebf00 | clears the container via f_700054a2cc then iterates its entries | I |
| 0x70005ec090 | compares two containers elementwise then checks the sizes match | I |
| 0x70005ec290 | calls f_70005ebbb0 then loads the field at node+0x20 | I |
| 0x70005ec3d0 | calls f_70005ec290 then loads the field at +0x20 | I |
| 0x70005ec570 | returns when x2 minus 2 is negative, else pairs the elements | I |
| 0x70005ec700 | subtracts 2 from x3 and dispatches to f_70005ec830 | I |
| 0x70005ec830 | halves x3 minus 2, zeroes 0x18 bytes at x1, tail f_70000001d0 | I |
| 0x70005ec990 | walks nodes from +0x58 and clears the output slot | I |
| 0x70005ec9ec | loads the list head at +0x548 and allocates a node | I |
| 0x70005ecb6c | loads the list head at +0x550 and allocates a node | I |
| 0x70005eccdc | loads the list head at +0x558 and allocates a node | I |
| 0x70005ece4c | loads the list head at +0x560 then runs a long build loop | I |
| 0x70005edef4 | one-time init of member +0x5f8 under mutex and guard | C |
| 0x70005ee0e0 | clears a slot, then calls f_70005ecb6c and f_70005ece4c | I |
| 0x70005ee340 | computes 16-byte element count from +0x0/+0x10 and resizes | I |
| 0x70005ee440 | reads the vector at +0x5d8 and allocates replacement nodes | I |
| 0x70005ee54c | calls f_70005f2370 then reads the flag byte at +0x790 | I |
| 0x70005ee6e0 | builds a group node via f_70005eccdc and f_70005f4ec0 | I |
| 0x70005ee990 | clears the slot, creates a node via f_70005ecb6c, reads +0x8 | I |
| 0x70005eea48 | stores a result at +0x7b0 then clears the byte at +0x7c0 | I |
| 0x70005eeaa0 | resolves dependencies from member +0x5c0 into tagged nodes | I |
| 0x70005ef300 | walks the entries behind +0xd00, calling f_70005f2260 per key | I |
| 0x70005ef530 | saves float registers then builds a node via f_70005f2370 | I |
| 0x70005ef740 | reads the list at +0xd00, allocates and links a new node | I |
| 0x70005ef9a4 | calls f_70005ef740 then scales the result with powf | C |
| 0x70005efb74 | reads member +0x638 and forwards to f_700061e0a4 for LookAt | I |
| 0x70005efd00 | reads the list at +0x4d0 and rebuilds its entries | I |
| 0x70005efed0 | walks the nodes at +0xd08 and destroys each via f_70005f0278 | I |
| 0x70005f0278 | invokes Method_OnDestroyNode on the node then releases it | C |
| 0x70005f0440 | loads the node list at +0xd00 and rebuilds every entry | I |
| 0x70005f09b0 | resolves an attribute by key using the +0x8 lookup | I |
| 0x70005f0b70 | resolves an attribute then frees the old tree via f_70005f2590 | I |
| 0x70005f0d00 | when flag bit0 is set, destroys the tree then calls f_70005e9de0 | I |
| 0x70005f0df0 | reads the container at +0x4d0 and calls f_7000602920 on it | I |
| 0x70005f0ef0 | reads the list at +0xdc8 and tests field +0x100 for zero | I |
| 0x70005f1148 | guarded lazy init returning the singleton at +0xbd8 | C |
| 0x70005f11d8 | guarded init at +0xbd8 then tail f_70005f14ec | C |
| 0x70005f1500 | guarded lazy init returning the singleton at +0xbc8 | C |
| 0x70005f1590 | guarded init at +0xbc8 then tail f_70005f1c6c and free | C |
| 0x70005f1c90 | looks up a key node and allocates it with operator new | I |
| 0x70005f1db0 | looks up a key node, allocating it for f_70005f4f50 | I |
| 0x70005f1ed0 | looks up a key node and allocates the new node | I |
| 0x70005f1fe0 | looks up a key node and allocates a replacement node | I |
| 0x70005f20f0 | resizes the 16-byte-element vector using operator new and free | I |
| 0x70005f2260 | looks up a key node and allocates it with operator new | I |
| 0x70005f2370 | looks up a key node and allocates it with operator new | I |
| 0x70005f2480 | looks up a key node and allocates it with operator new | I |
| 0x70005f2590 | recursively frees tree nodes at +0x0 and +0x8 | I |
| 0x70005f29f0 | sets flag bit 0x1 and 0x800 in the objects at +0x450/+0x4a0 | I |
| 0x70005f2ae0 | returns a 32-bit id from +0xc18 or the +0xc28 chain | I |
| 0x70005f2bc0 | copies one 32-bit word from x2 to x0, returns 1 | I |
| 0x70005f2bd0 | converts the float at x2 to a signed int at x0 | I |
| 0x70005f2bf0 | bit-copies the float at x2 into x0 as an int | I |
| 0x70005f2c00 | converts the int at x2 to a float at x0 | I |
| 0x70005f2c20 | copies one byte from x2 to x0, returns 1 | I |
| 0x70005f2c30 | stores whether the word at x2 is nonzero as a byte | I |
| 0x70005f2c50 | copies one 64-bit word from x2 to x0, returns 1 | I |
| 0x70005f2c60 | copies two 32-bit words from x2 to x0, returns 1 | I |
| 0x70005f2c80 | copies two 32-bit words from x2 to x0, returns 1 | I |
| 0x70005f2ca0 | copies two 32-bit words from x2 to x0, returns 1 | I |
| 0x70005f2cc0 | maps an enum id through the table at +0xbf8 into x0 | I |
| 0x70005f2d00 | copies a 12-byte struct from x2 to x0, returns 1 | I |
| 0x70005f2d20 | copies a 12-byte struct from x2+0xc unless mask 0x22 | I |
| 0x70005f2d80 | copies a 12-byte struct from x2+0xc unless mask 0x22 | I |
| 0x70005f2e00 | copies a struct from x2+0x10 unless mask 0x22 | I |
| 0x70005f2e80 | chooses x2 or x2+0xc by flags in x1 and copies 12 bytes | I |
| 0x70005f2eb0 | copies a 12-byte struct only when flag bit0 is set | I |
| 0x70005f2ed0 | compares ids against the table at +0x4a8 and returns match | I |
| 0x70005f2f20 | maps an enum id through +0xbf8, storing 16 bytes at x0 | I |
| 0x70005f2f60 | copies a 12-byte struct from x2+0xc and zeroes the tail | I |
| 0x70005f2fc0 | reads the 12-byte struct at x2+0xc behind the 0x22 mask | I |
| 0x70005f3030 | selects x2+0x20 or x2+0x30 by flag bit1 and copies 16 bytes | I |
| 0x70005f3070 | picks an identity float pair or x2+0xc by flag bit1 | I |
| 0x70005f30b0 | copies a 12-byte struct and pads word +0xc with x8 | I |
| 0x70005f30d0 | forwards the conversion to f_70013e9204 and returns 1 | I |
| 0x70005f30f0 | checks flag bits then dispatches to f_70013e9e7c and f_70013ea0dc | I |
| 0x70005f3380 | checks flag bits then dispatches the conversion to f_70013e9e7c | I |
| 0x70005f35e0 | forwards the conversion to f_70013e9c64 and returns 1 | I |
| 0x70005f3600 | loads eight floats from x2, takes fabs, calls f_70013e9c64 | I |
| 0x70005f36d0 | flag checks then dispatches the conversion to f_70013eb074 | I |
| 0x70005f39b0 | converts and stores 7 at x0+0x14 and 0 at +0x18 | I |
| 0x70005f3c40 | copies a 0x2c-byte struct from x2 when flag bit0 is set | I |
| 0x70005f3cd0 | copies a struct from x2, zeroing the words at +0xc and +0x38 | I |
| 0x70005f3d30 | copies fields +0x28/+0x38 and +0x8..+0x30 from x2 | I |
| 0x70005f3d80 | sums four float pairs from x2 into x0+0x20 | I |
| 0x70005f3e30 | initialises the bounds struct from x2 fields at +0xc/+0x14 | I |
| 0x70005f3eb0 | copies 32 bytes from x2 to x0, returns 1 | I |
| 0x70005f3ed0 | subtracts the x0 vector fields and returns 1 minus flag bit0 | I |
| 0x70005f3f50 | subtracts the x0 vector fields and returns 1 minus flag bit0 | I |
| 0x70005f3fd0 | computes an atan2f angle and builds the rotation with sinf/cosf | C |
| 0x70005f40c0 | computes a rotation from the angle at x0+0x18 with sinf/cosf | C |
| 0x70005f41d0 | copies two 12-byte records from x2 to x0 | I |
| 0x70005f4200 | returns 0 on flag, else stores 2, 1, 0 at x0+0xc | I |
| 0x70005f42f0 | copies three words from x2 to x0 when the flags allow | I |
| 0x70005f4340 | forwards the conversion to f_700000e2f0 and returns 1 | I |
| 0x70005f4360 | forwards the conversion to f_700054a348 and returns 1 | I |
| 0x70005f4380 | reports deleted-object misuse then constructs the object at frame-0x8 | C |
| 0x70005f46b0 | builds a NodeList from JSON data via f_70005f4800 | I |
| 0x70005f4d70 | builds a NodeList then returns the pointer offset +0xdf0 | I |
| 0x70005f4f50 | constructs a class-broker node, zeroing +0x88 then tail f_70005fb570 | I |
| 0x70005f4fc0 | reads node flags at +0x5c/+0x5e and resolves the node | I |
| 0x70005f50e0 | walks the node list from +0x0, freeing entries via f_70005f5390 | I |
| 0x70005f5390 | releases a node chain via f_7000604c60 family then f_70005c1610 | I |
| 0x70005f5650 | tests the node at +0x8 via f_7000605b40 and rebuilds its group | I |
| 0x70005f5768 | stores the allocator result at +0x18 then registers via f_70005f6560 | I |
| 0x70005f57a0 | walks the list at +0x0 visiting nodes via f_70005f4fc0 | I |
| 0x70005f5980 | releases the old list then rebuilds it via f_70005f57a0 | I |
| 0x70005f5b00 | resolves the node at +0x18 and logs FluxNodeArchive work | I |
| 0x70005f5bf0 | tests the node at +0x8 with f_7000605970 then rebuilds its group | I |
| 0x70005f5d10 | loads an archive node via f_70005f5b00 then frees the old chain | I |
| 0x70005f5fe0 | compares node ids against +0x3b0, forwarding to f_700054a348 | I |
| 0x70005f6190 | builds the vector at +0x88 with operator new and f_70005f7bc4 | I |
| 0x70005f6480 | queries f_70005ee6d0 when flag bit0 of x2 is set | I |
| 0x70005f64fc | compares field +0x20 against the global at +0x7b0, returns bool | I |
| 0x70005f6518 | compares field +0x28 against the global at +0x7b0, returns bool | I |
| 0x70005f6534 | keeps the larger of +0x20 and x1 contents, returns change flag | I |
| 0x70005f6560 | stores the key at +0x20 and inserts the node into the map | I |
| 0x70005f6760 | checks flag +0xa0 then walks the node list at +0x30 | I |
| 0x70005f68a8 | rebuilds the list at +0xd08 using f_70005fc370 | I |
| 0x70005f6a50 | rebuilds the list at +0xd08 via f_70006056d0 | I |
| 0x70005f6bbc | calls f_70005f6190 then f_70005f6c10, storing the result at +0x18 | I |
| 0x70005f6c10 | compares nodes and re-sorts the entries via f_70005f7ce0 | I |
| 0x70005f6d30 | iterates the map at +0x8 calling f_70005fb050 per entry | I |
| 0x70005f71c4 | checks the node id against +0x3b0, tail f_7000605ac0 | I |
| 0x70005f7220 | registers a node keyed by the +0x3b0 global via f_70005f6560 | I |
| 0x70005f72d8 | tests the node via f_70005f5650 then stores a new entry at +0x18 | I |
| 0x70005f7870 | inserts a node into the map keyed from x2 | I |
| 0x70005f7a6c | reads the list at +0xd00 and calls f_70005b2bd0 per entry | I |
| 0x70005f7bc4 | initialises a 0x40-byte record at x19 with two allocations | I |
| 0x70005f7c40 | frees the vector at +0x18 through f_700054b114 | I |
| 0x70005f7ce0 | sorts the node array with qsort then visits it via f_70005f7f00 | C |
| 0x70005f7f00 | walks nodes calling f_70005f8430 and f_70005fc720 per entry | I |
| 0x70005f8410 | comparator subtracting the sort keys at node+0x18 | I |
| 0x70005f8430 | resolves a node through the global at +0x40 with guarded init | I |
| 0x70005f98f4 | compares the nodes at +0x20 and frees the copies | I |
| 0x70005f9a38 | allocates a 0x10-byte object pointing at class data +0x7a0 | I |
| 0x70005f9a74 | constructs a 0xa8-byte node chosen by the type tag at +0x10 | I |
| 0x70005f9c30 | allocates the 0x50-byte object and copies children via f_70005f9df0 | I |
| 0x70005f9df0 | clones a node tree comparing the fields at +0x20 | I |
| 0x70005f9f2c | moves the node pointer from +0x0 to +0x8 then frees | I |
| 0x70005f9f4c | allocates a 0x10-byte object pointing at class data +0x820 | I |
| 0x70005f9fa4 | releases the member at +0x10 then tail f_70006076c0 | I |
| 0x70005fa008 | allocates a 0x30-byte object and initialises it | I |
| 0x70005fa0b8 | releases the member at +0x10, returns pointer offset +0xde0 | I |
| 0x70005fa1a8 | allocates a 0x30-byte object then tail f_7000607120 | I |
| 0x70005fa398 | allocates a 0x50-byte object copying via f_70005fa558 | I |
| 0x70005fa558 | clones a node tree then frees the source via f_70005b19d0 | I |
| 0x70005fa69c | allocates a 0x10-byte object pointing at class data +0x910 | I |
| 0x70005fa824 | allocates a 0x50-byte object copying via f_70005fa9e4 | I |
| 0x70005fa9e4 | clones a node tree then frees the source via f_70005b19d0 | I |
| 0x70005fab28 | allocates a 0x10-byte object tied to class +0x990, tail f_70005f4800 | I |
| 0x70005fab7c | releases the member at +0x10 then tail f_700061cd50 | I |
| 0x70005fabe0 | allocates a 0x30-byte object and fills its fields | I |
| 0x70005fb050 | resizes the 8-byte-element vector with operator new and free | I |
| 0x70005fb1f0 | stores vtable+0x6c0 then releases member +0x10 via f_700061e000 | I |
| 0x70005fb264 | empty 12-byte function with no operations | H |
| 0x70005fb270 | walks the node chain at +0x0 and frees it | I |
| 0x70005fb3f0 | reads the list at +0xd00 then runs a line-tagged check 0x122 | I |
| 0x70005fb8f0 | serialises the NodeList to JSON through f_70005fba60 | I |
| 0x70005fbb40 | recursively frees the node children at +0x0 and +0x8 | I |
| 0x70005fbd60 | parses a JSON node into the list, freeing old nodes | I |
| 0x70005fc020 | allocates a node and inserts it via f_70005fc120 | I |
| 0x70005fc120 | orders and inserts the node by its key at +0x8 | I |
| 0x70005fc370 | rebuilds the vector over range +0x0/+0x10 via f_70005eb5ec | I |
| 0x70005fc590 | reshapes the 8-byte-element vector with operator new for RecurseGroup | I |
| 0x70005fc720 | rebuilds a vector using a /3 element count, tail f_70005c1610 | I |
| 0x70005fcc10 | clears the member list then initialises it via f_70005ff2f0 | I |
| 0x70005fcc60 | destroys members via f_70005fcd40 then frees the tree f_70005ff4a8 | I |
| 0x70005fcd40 | tears down the node list calling f_70005fde20 and f_70005ff4a8 | I |
| 0x70005fcf10 | loads class metadata and allocates the member broker | I |
| 0x70005fd2a0 | builds the class broker then calls f_70005fd5b0 | I |
| 0x70005fd5b0 | walks the member map at +0xd08, freeing via f_70005ff4a8 | I |
| 0x70005fda20 | loads the node map then delegates to f_70005fd5b0 | I |
| 0x70005fde20 | walks the list at +0x10 freeing each node | I |
| 0x70005fdf10 | loads a class from JSON, allocating members and nodes | I |
| 0x70005ff0a0 | serialises class metadata to JSON via f_70005ff210 | I |
| 0x70005ff4a8 | recursively frees tree nodes at +0x0 and +0x8 | I |
| 0x70005ff510 | looks up a key node and allocates it with operator new | I |
| 0x70005ff620 | recursively frees child nodes at +0x0 and +0x8 | I |
| 0x70005ff680 | looks up a key node and allocates it with operator new | I |
| 0x70005ff7a0 | large member builder walking entry ranges via f_7000600730 | I |

</details>
