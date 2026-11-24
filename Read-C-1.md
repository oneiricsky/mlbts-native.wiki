_This page is generated from `work/map/index/` (and `work/map/saves/schema.json` for Save schema) by `tools/map_functions_doc.py`, built from the game's own code and saves with `tools/map_roles.py` and `tools/save_schema.py`. Edit the tool, not this page._

Region C, part 1 of 2: **3,500 functions** read from their own code (436 confirmed by a string or a named callee, 3,051 inferred from the operations, 13 guesses). These are leads, not verified facts; the audit is on [Read roles](Read-roles).

Rows are in address order and folded in 256 KB bands; open the band you need. The columns are the address, the role in plain words, and the tag that says how the reader justified it.

<details>
<summary>0x7000c00000 – 0x7000c3ffff · 302 functions</summary>

| Address | Role | Tag |
|---|---|---|
| 0x7000c00254 | atoi parses league id then calls f_7000679d9c and f_7000c02344 | I |
| 0x7000c0038c | sets franchise option 8 through f_700076c360 | C |
| 0x7000c003d4 | reads 16-bit arg, if below 10 calls f_7000c00e30 | I |
| 0x7000c0042c | sets franchise option 9 through f_700076c360 | C |
| 0x7000c00474 | forwards to f_7000c00c80 and returns 0 | I |
| 0x7000c0048c | atoi parses arg, calls f_7000c00c80 unless +0x596 set | I |
| 0x7000c004f4 | atoi parses value, then indexes table by +0x598 | I |
| 0x7000c005b4 | atoi parses value and updates the +0x597 mode field | I |
| 0x7000c00614 | reads 16-bit arg, validates <=2, rebuilds via f_7000df0950 | I |
| 0x7000c00b24 | constructs object: zeroes +0x118, memsets +0x14c with 0xff | I |
| 0x7000c00c80 | resets container: memsets +0x14c then rebuilds via f_7000c04060 | I |
| 0x7000c00e30 | clears +0x588, rebuilds entries from id at +0x148 | I |
| 0x7000c01030 | clears pointer pairs +0xe8..+0x108, repopulates via f_7000c02344 | I |
| 0x7000c01260 | looks up id +0x148 via f_7000761c10 then rebuilds | I |
| 0x7000c020f8 | selects list at +0xe8/+0x100 and tests it non-null | I |
| 0x7000c021a4 | resolves id +0x148 to a slot via f_700180e51c | I |
| 0x7000c02268 | picks active list by +0x58b then calls f_7000c021a4 | I |
| 0x7000c02344 | large league rebuild: f_700067933c then tail f_7000c03e44 | I |
| 0x7000c03e44 | tests membership via f_70006529e0, reads flag bits at +0x70 | I |
| 0x7000c04060 | clears +0x98/+0xa8, repopulates from f_70017cd080 and f_7000667aac | I |
| 0x7000c04280 | memsets the 0x21c0-byte table at +0x1c8 and fills entries | I |
| 0x7000c045d0 | destructor: f_70007e10f0 then operator delete | I |
| 0x7000c04754 | queries f_70008898c4 then passes result to f_7000889c18 | I |
| 0x7000c04788 | forwards to f_700066c3e4 and returns 0 | I |
| 0x7000c047a0 | forwards to f_700066c3a8 and returns 0 | I |
| 0x7000c047b8 | forwards to f_700066c370 and returns 0 | I |
| 0x7000c047d0 | rebuilds the big table at +0x5e80+0x2f7a with memsets | I |
| 0x7000c04d60 | tests +0x318 field via f_700071c780 walking table at +0x5e80 | I |
| 0x7000c04ed0 | rebuilds +0x5e80 entries keyed by halfword +0x31a | I |
| 0x7000c05190 | reads 16-bit value via f_70008bbb90, indexes block +0x5e88 | I |
| 0x7000c052a8 | forwards to f_70004d7534 and returns 0 | I |
| 0x7000c052c0 | scans the halfword table at +0x61ae for non-zero entries | I |
| 0x7000c054a8 | returns low bit of f_700071c830 | I |
| 0x7000c054c0 | tests byte +0x7e92 of the object returned by f_70008898c4 | I |
| 0x7000c05518 | compares bytes at +0x618e and +0x434, returns flag | I |
| 0x7000c0553c | indexes array at +0x61ae by count from +0x5e88 | I |
| 0x7000c0556c | reads 16-bit arg via f_70008bb110, returns less-than test | I |
| 0x7000c055fc | compares counters +0x8 and +0x0 when flag +0x30e set | I |
| 0x7000c05628 | tests halfword +0x6194 equal to 0xffff | I |
| 0x7000c0563c | applies 16-bit arg read by f_70008bbb90 to +0x5e88 block | I |
| 0x7000c056d8 | applies 16-bit arg read by f_70008bb110 to +0x5e88 block | I |
| 0x7000c05770 | returns constant 0, no memory access | I |
| 0x7000c05778 | clears flag bytes at +0x618f and +0x6191 | I |
| 0x7000c057b0 | large update pass over +0x608c block calling f_7000c084f0 | I |
| 0x7000c05d50 | appends names with strlen/strcat into buffer at +0x5e8c | C |
| 0x7000c05fb0 | atoi parses index, branches on its low byte | I |
| 0x7000c0610c | atoi parses value then rebuilds via f_700066c370/f_700066c3e4 | I |
| 0x7000c06650 | atoi parses slot, calls f_7000c08b10 on +0x5e88 block | I |
| 0x7000c066c0 | validates count at +0x5e88 (<=0x1d) then memsets entries | I |
| 0x7000c067fc | atoi parses slot and calls f_7000c08b10 | I |
| 0x7000c06868 | reads 16-bit arg via f_70008bbb90, updates count at +0x5e88 | I |
| 0x7000c06914 | reads 16-bit arg via f_70008bb110, updates count at +0x5e88 | I |
| 0x7000c069bc | stores f_70008bb110 result as byte at +0x61a4 | I |
| 0x7000c06a10 | rebuilds the +0x2f7a table after memset via f_7000c08b10 | I |
| 0x7000c06c00 | atoi sets entry at +0x61a1, calls f_7000c07ec0 | I |
| 0x7000c07064 | constructor zeroing +0x5e78 and +0x60, memsets +0x5f8c | I |
| 0x7000c07160 | vtable method rebuilding the +0x5f8c block via f_700076c680 | I |
| 0x7000c07b9c | reads flag +0x30d and count +0x0 of +0x5e80 block | I |
| 0x7000c07c18 | calls f_70006674f4 with +0x5e80 id when flag +0x30d set | I |
| 0x7000c07c78 | exchanges the two bytes at +0x329/+0x32a via f_7000718538 | I |
| 0x7000c07d00 | builds a name with strcpy from the +0x5e80 id | C |
| 0x7000c07de0 | copies one of two names with strcpy based on mode | C |
| 0x7000c07ec0 | resets +0x5e58 counters and reloads entries with f_7000666a80 | I |
| 0x7000c08110 | loops slots 0..0x1d calling f_7000c08310 | I |
| 0x7000c08310 | clears one slot (<=0x1d) then tail-calls f_7000c08b10 | I |
| 0x7000c084f0 | rebuilds +0x2f7c table, copying data via f_70006667dc | I |
| 0x7000c08880 | validates slot <=0x1d, copies via f_7000667440 then f_7000c08110 | I |
| 0x7000c08b10 | copies one slot's data with memset and f_70006667dc | I |
| 0x7000c08e10 | destructor: f_70007e10f0 then operator delete | I |
| 0x7000c090c4 | constructor: base f_70007e0f90, clears +0x98, tail f_70007df4cc | I |
| 0x7000c09490 | walks the list at +0xa4 via f_70017ccc58 and f_700076c200 | I |
| 0x7000c09b04 | destructor: f_70007e10f0 then operator delete | I |
| 0x7000c09dcc | builds a list view: f_7000df0e34 then f_7000df0aa0 rows | I |
| 0x7000c09e90 | sets view pointers +0x170..+0x180 to sub-objects +0x1e8/+0x240 | I |
| 0x7000c0a0a4 | stores the f_70008bb110 halfword into +0xa4 | I |
| 0x7000c0a0f0 | rebuilds +0xa8 entry from f_700076c680 and f_7000668090 | I |
| 0x7000c0a294 | tests flags &0xf of object at +0xb0 then f_7000c0a0f0 | I |
| 0x7000c0a5a8 | constructor: base ctor then builds +0xb0 sub-object | I |
| 0x7000c0a870 | destructor: f_7000c0a86c then operator delete | I |
| 0x7000c0aa70 | vtable slot 7: tests +0x1c8 and +0xa0 then virtual-dispatches | I |
| 0x7000c0ac3c | lazily allocates the +0xa48 singleton with operator new | I |
| 0x7000c0ac84 | releases the +0xa48 singleton through its virtual destructor | I |
| 0x7000c0af34 | installs vtable pointer from +0xee8+0x10 into the object | I |
| 0x7000c0af68 | destructor: f_7000c0af64 then operator delete | I |
| 0x7000c0b378 | builds TeamSelect list via f_7000df0e34, branches on mode 1 | C |
| 0x7000c0b460 | allocates 0x78 bytes and fills them from +0xc98 FE system | C |
| 0x7000c0b4d4 | allocates 0x10 bytes and loads the roster file via f_70009a385c | C |
| 0x7000c0b544 | destructor: f_7000ab5338 then operator delete | I |
| 0x7000c0b568 | registers a SoundMan object, storing it at +0xa58 | C |
| 0x7000c0b7e4 | installs vtable pointer from +0x158+0x10 into the object | I |
| 0x7000c0c320 | atoi parses the argument, then a long data rebuild follows | I |
| 0x7000c0cddc | constructor: base ctor, memsets +0xa8 (0x130 bytes), vtable at +0x0 | I |
| 0x7000c0ce28 | resets the +0xa8 block (0x130 bytes) and clears +0x1e0 | I |
| 0x7000c0ced0 | allocates 0x20 bytes, copies two pointers at +0x10 | I |
| 0x7000c0cfe8 | releases the four list pointers +0x98..+0xb0 via f_7000c0d240 | I |
| 0x7000c0d02c | destructor: f_7000c0d028 then operator delete | I |
| 0x7000c0d050 | resets +0x98 and memsets +0xa8 with 0x130 bytes | I |
| 0x7000c0d090 | formats text with snprintf after f_7001823640 lookup | C |
| 0x7000c0d1f8 | looks up id +0x1dc in the +0x998 map, returns +0xc | I |
| 0x7000c0d21c | looks up id +0x1d8 in the +0x998 map, returns +0xc | I |
| 0x7000c0d240 | walks a list node, releasing entries via f_7000893fa0 | I |
| 0x7000c0d6bc | maps f_7000c7c52c result to 0 or 2 | I |
| 0x7000c0d6dc | returns the negation of f_7000c7d830's bit | I |
| 0x7000c0d6f8 | forwards to f_70007c84e8 and returns 0 | I |
| 0x7000c0d710 | forwards to f_70007c8674 and returns 0 | I |
| 0x7000c0d728 | parses a ROAD TO THE SHOW argument via f_7000d74ba4 then f_7000d75160 | C |
| 0x7000c0d7b8 | queries f_7000aa60e4 and virtual-dispatches slot +0x68 | I |
| 0x7000c0d89c | forwards to f_7001824d40 and returns 0 | I |
| 0x7000c0d8b4 | passes float bits 0x411b0000 to f_70005398c0 | I |
| 0x7000c0df24 | constructor clearing +0x124, vtable from +0x428+0x10 | I |
| 0x7000c0df60 | destructor: f_7000c0df5c then operator delete | I |
| 0x7000c0e580 | tail-calls f_7000df0950 with sub-object at +0xc60 | I |
| 0x7000c0e598 | looks up a rating via f_70007cf940 then f_70007cfa98 key 4 | I |
| 0x7000c0e6c8 | formats the value from f_7000c9d404 with snprintf | C |
| 0x7000c0e75c | renders progress text with f_7000c9dde0 and snprintf | C |
| 0x7000c0eed4 | formats a string via snprintf after f_7000c9dde0 | C |
| 0x7000c0ef90 | calls f_7001824c18 with codes 0x15 and 1 | I |
| 0x7000c0efb0 | sets the flag byte at +0xcb0 to 1 | I |
| 0x7000c0efc8 | stores the atoi result at +0x99 | I |
| 0x7000c0f004 | stores the atoi result at +0x9a | I |
| 0x7000c0f050 | calls f_700076c990 with codes 0x48 and 1 | I |
| 0x7000c0f070 | constructor: clears +0x98..+0x9c, vtable from +0x630 | I |
| 0x7000c0f0b4 | destructor: f_7000c0f0b0 then operator delete | I |
| 0x7000c0fcc4 | constructor: clears +0x98/+0xa5, vtable from +0x718 | I |
| 0x7000c0fe70 | destructor: f_70007e10f0 then operator delete | I |
| 0x7000c10010 | tail-calls f_7000df0950 with sub-object at +0xeb0 | I |
| 0x7000c10028 | constructor installing vtable pointer from +0x7e8+0x10 | I |
| 0x7000c1005c | destructor: f_7000c10058 then operator delete | I |
| 0x7000c10b74 | returns 0, 1 or 2 from the two dwords at +0x9c | I |
| 0x7000c11288 | forwards to f_7000a90178 and returns 0 | I |
| 0x7000c113d8 | constructor: clears +0xa8, vtable from +0xa30+0x10 | I |
| 0x7000c11418 | destructor: f_7000c11414 then operator delete | I |
| 0x7000c11eac | vtable slot 2: allocates 0x18-byte nodes, copies via f_70008a8948 | I |
| 0x7000c12d18 | reads the +0x408 list and tests flags +0xe0/+0xe1 | I |
| 0x7000c13460 | reads a 16-bit argument into +0x9c via f_70008bb110 | I |
| 0x7000c13484 | parses a number with strtoul into the +0xb8 field | C |
| 0x7000c136bc | constructor: clears +0x98..+0xe0, vtable from +0xd48 | I |
| 0x7000c13708 | vtable slot 0: releases +0xd0 via f_7000c14350 then f_70007e10f0 | I |
| 0x7000c137d4 | destructor: f_7000c13708 then operator delete | I |
| 0x7000c14230 | vtable slot 2: allocates 0x18-byte node, copies via f_70008a8948 | I |
| 0x7000c14350 | finds or inserts an entry keyed by +0x8 | I |
| 0x7000c144d0 | grows the hash table: f_700154104c, f_7000c14620, resize f_7000c147ec | I |
| 0x7000c14620 | copies a string then memmoves into the f_7000c147ec vector | C |
| 0x7000c14800 | erases or relinks an entry keyed by +0x10 | I |
| 0x7000c148c0 | builds a Leagues record with commissioner_platform_id via f_7000937d90 | C |
| 0x7000c14e60 | logs the stats.bin read failure with f_70009a34ac | C |
| 0x7000c14ee8 | reports a stats.bin failure then calls f_7001824c18(0x13) | C |
| 0x7000c1502c | constructor: clears +0x98..+0xc8, vtable from +0xb80 | I |
| 0x7000c15080 | vtable slot 0: releases +0xc0 via f_7000c15a40 | I |
| 0x7000c15150 | destructor: f_7000c15080 then operator delete | I |
| 0x7000c15230 | serialises an lg_Entry record with memmove and f_70000e3894 | C |
| 0x7000c15a40 | recursively frees a linked list, both children then node | I |
| 0x7000c16508 | resolves the string at +0xc0 and stores it at +0xa1 | I |
| 0x7000c1692c | vtable slot 0: installs vtable, releases +0xd0, f_70007e10f0 | I |
| 0x7000c169b0 | destructor: f_7000c1692c then operator delete | I |
| 0x7000c170fc | vtable slot 2: allocates 0x18-byte map node, copies via f_70008a8948 | I |
| 0x7000c18478 | constructor: clears +0x98..+0xcc, vtable from +0x488 | I |
| 0x7000c184dc | vtable slot 0: releases +0xa0 via f_70015410b4 | I |
| 0x7000c18534 | destructor: f_7000c184dc then operator delete | I |
| 0x7000c186a8 | virtual-dispatches to the +0x8 object then allocates 0x20 bytes | I |
| 0x7000c19d20 | logs 'Replaced %s with %s' while swapping a roster entry | C |
| 0x7000c19ea0 | tests whether the string at +0xb8 is empty | I |
| 0x7000c1a0d0 | stores the atoi result at +0xd0, then updates state | I |
| 0x7000c1a59c | constructor: clears +0x9c..+0xb4, vtable from +0xbf0 | I |
| 0x7000c1a60c | vtable slot 0: installs vtable, releases +0xc8 | I |
| 0x7000c1a668 | destructor: f_7000c1a60c then operator delete | I |
| 0x7000c1a820 | writes block_platform_acct_ids to a stream via f_7000c1b710 | C |
| 0x7000c1ab60 | reads block_platform_acct_ids back from a stream | C |
| 0x7000c1af54 | copies the +0x20 sub-object from the +0xbf8 map entry | I |
| 0x7000c1afe0 | copies the +0x20 sub-object then frees the source | I |
| 0x7000c1b5fc | vtable slot 2: allocates 0x18-byte node, copies via f_70008a8948 | I |
| 0x7000c1b710 | looks up an entry via f_7000c1b840 then copies its string | C |
| 0x7000c1b840 | compares keys with memcmp while searching the tree at +0x8 | C |
| 0x7000c1bc50 | compares two strings by strlen then copies them | C |
| 0x7000c1c52c | constructor: clears +0x98..+0xc8, vtable from +0xc30 | I |
| 0x7000c1c580 | vtable slot 0: releases +0xc0 via f_7000c15a40 | I |
| 0x7000c1c650 | destructor: f_7000c1c580 then operator delete | I |
| 0x7000c1c720 | serialises an lg_Invites record with memmove and f_70000e3894 | C |
| 0x7000c1dd54 | constructor: stores vtable base+0xc50 window, tail-calls the base constructor | I |
| 0x7000c1dd88 | deleting destructor: runs f_7000c1dd84 then frees the object | C |
| 0x7000c1f308 | resets flags at +0xb0..+0xb6 then calls f_70007df6f8 | I |
| 0x7000c1f524 | name dispatch: two strcmp tests against x1+0x608 and x1+0x21d | C |
| 0x7000c1f87c | constructor: vtable base+0xc70, clears +0x98 block, stores +0xb8 | I |
| 0x7000c1f8d0 | destructor: stores vtable, releases the member pointer at +0x98 | I |
| 0x7000c1f99c | deleting destructor: runs f_7000c1f8d0 then frees the object | C |
| 0x7000c1f9c0 | builds a string: strlen, allocates, memmove into the buffer | C |
| 0x7000c20170 | forwards fields +0x30 and +0x158 to f_7000a64520 | I |
| 0x7000c207b4 | compares +0x18 with x3, then allocates a 0x18-byte object | I |
| 0x7000c21220 | merge-sorts 8-byte elements in runs of five | I |
| 0x7000c21570 | invokes a comparator through the vtable pointer at x4 | I |
| 0x7000c216c0 | merge loop over an element range, equality test on x0/x1 | I |
| 0x7000c224c0 | merge-sort helper on 8-byte elements, calls f_7000c22820 | I |
| 0x7000c22820 | virtual comparator call on the elements just before x1 and x3 | I |
| 0x7000c22970 | large merge routine over 8-byte records, returns zero | I |
| 0x7000c23d08 | name dispatch: strcmp(x1+0x54a) then clears byte +0xb4 | C |
| 0x7000c24004 | name dispatch: strcmp against x1+0x608 and x1+0x21d | C |
| 0x7000c24890 | resets counters: +0xb8 set, +0xe8 copied to +0xf0 and +0x100 to +0x108 | I |
| 0x7000c25490 | parses a name/value string: strlen, atoi and memmove copy | C |
| 0x7000c25780 | constructor: vtable base+0xc60, ids at +0xb8/+0xbc, builds members | I |
| 0x7000c258f0 | destructor: vtable base+0xce8, releases member from +0x100 | I |
| 0x7000c25a04 | deleting destructor: runs f_7000c258f0 then frees the object | C |
| 0x7000c25a28 | serialises the object to text: strlen and memmove into a buffer | C |
| 0x7000c25b50 | restores +0xf0/+0x108 from +0xe8/+0x100 then reads input | I |
| 0x7000c26340 | appends an offer to the vector then calls lg_OfferTrade | C |
| 0x7000c2711c | constructor: stores vtable base+0x438 window, tail-calls base constructor | I |
| 0x7000c27150 | deleting destructor: runs f_7000c2714c then frees the object | C |
| 0x7000c27c60 | constructor: vtable +0xd70, allocates 0x28 bytes to +0x98 | I |
| 0x7000c27ca4 | destructor: frees the member at +0x98 via f_70015411f0 | I |
| 0x7000c27ce4 | deleting destructor: runs f_7000c27ca4 then frees the object | C |
| 0x7000c29848 | constructor: vtable base+0x9b8, then tail-calls the base constructor | I |
| 0x7000c29880 | deleting destructor: runs f_7000b17014 then frees the object | C |
| 0x7000c2a2cc | binds a 1-byte field at +0xb2 through f_70008bbd80 | I |
| 0x7000c2a304 | constructor: vtable base+0xb80, clears +0x98 through +0xb2 | I |
| 0x7000c2a344 | destructor: frees +0xa8 when byte +0x98 is set | I |
| 0x7000c2a3a0 | deleting destructor: runs f_7000c2a344 then frees the object | C |
| 0x7000c2aeec | increments index +0xa8 modulo 13 and clears +0xb8/+0xc8 | I |
| 0x7000c2af3c | decrements index +0xa8, wrapping zero back to twelve | I |
| 0x7000c2af90 | returns whether +0x9c equals +0xa4 minus two | I |
| 0x7000c2b5bc | constructor: vtable base+0xe48, clears +0x98 through +0xc8 | I |
| 0x7000c2b600 | destructor: frees the member at +0xc0 when +0xb0 set | I |
| 0x7000c2b65c | deleting destructor: runs f_7000c2b600 then frees the object | C |
| 0x7000c2bf60 | compares +0x18 then allocates a 0x18-byte object | I |
| 0x7000c2cc70 | constructor: vtable base+0x40, clears +0x98 through +0xb6 | I |
| 0x7000c2ccb0 | destructor: releases the list at +0xa0 | I |
| 0x7000c2cd7c | deleting destructor: runs f_7000c2ccb0 then frees the object | C |
| 0x7000c2cda0 | serialises the object to text: strlen and memmove copy | C |
| 0x7000c2d150 | searches a flat map at x2 for a matching key | I |
| 0x7000c2d77c | compares +0x18 then allocates a 0x18-byte object | I |
| 0x7000c2dd9c | binds a 1-byte field at +0xb2 through f_70008bbd80 | I |
| 0x7000c2ddd4 | constructor: vtable base+0x288, clears +0x98 through +0xb0 | I |
| 0x7000c2de14 | destructor: frees +0xa8 when byte +0x98 is set | I |
| 0x7000c2de70 | deleting destructor: runs f_7000c2de14 then frees the object | C |
| 0x7000c2edf8 | reads a 16-bit index via f_70008bb110 and returns element four times it | I |
| 0x7000c2eeac | reads a 16-bit selector then indexes the x19 array by four | I |
| 0x7000c2ef60 | parses an integer position with atoi then calls f_7000c2fba0 | C |
| 0x7000c2f384 | constructor: vtable +0xf68, initialises SP/PR codes at +0x330 | I |
| 0x7000c2f61c | destructor: checks flags +0x2a8/+0x290, frees, resets vtable | I |
| 0x7000c2f87c | deleting destructor: runs f_7000c2f61c then frees the object | C |
| 0x7000c30568 | reads byte +0x194 then forwards it to f_7000c30c90 | I |
| 0x7000c305a4 | constructor: vtable base+0x620, clears +0x178 through +0x194 | I |
| 0x7000c306b4 | destructor: releases the member at +0x1b0 | I |
| 0x7000c30730 | deleting destructor: runs f_7000c306b4 then frees the object | C |
| 0x7000c32534 | deserialises two bytes at +0x98/+0x9a and returns two | I |
| 0x7000c3272c | allocates a type-0x26 container and copies a string into it | C |
| 0x7000c328e4 | reads optional string +0x110 (else +0x108) and calls f_70009b6a1c | I |
| 0x7000c32c50 | walks the +0x160 vector range and frees its entries | I |
| 0x7000c32cd0 | parses a number with strtoul then toggles a permission | C |
| 0x7000c33784 | constructor: vtable base+0x9e8, clears +0x98 through +0x160 | I |
| 0x7000c33800 | destructor: frees the vector at +0x160 | I |
| 0x7000c33a7c | deleting destructor: runs f_7000c33800 then frees the object | C |
| 0x7000c33f00 | grows a vector of 12-byte records then calls lg_UserManagement | I |
| 0x7000c34624 | compares +0x18 then allocates a 0x18-byte object | I |
| 0x7000c34740 | copies a vector of 32-byte records into a new buffer | I |
| 0x7000c34a10 | reallocates a vector of 12-byte elements and moves them | I |
| 0x7000c350d4 | stores a 16-bit value into the global at +0x1138 | I |
| 0x7000c35114 | tests the sign of +0x1138 and dispatches to five helpers | I |
| 0x7000c351d4 | constructor: stores vtable base+0xc28 window, tail-calls base constructor | I |
| 0x7000c35208 | deleting destructor: runs f_7000c35204 then frees the object | C |
| 0x7000c36544 | registers two keys at +0x8f4 and +0x19d then reads +0x110 | I |
| 0x7000c37674 | returns whether the optional string at +0xb0 is non-empty | I |
| 0x7000c376a0 | stores +0x8c0 into +0x8c8 on the object at +0xfd0 | I |
| 0x7000c37878 | reads the criterion id at +0x8 and calls f_7000c38e00 | I |
| 0x7000c37ee8 | compares float +0x98 against zero when byte +0x9e is set | I |
| 0x7000c381d4 | decrements the counter at +0xf4 when it is positive | I |
| 0x7000c385b0 | calls f_70008c2508 on +0x108 and clears +0x98 | I |
| 0x7000c386a8 | constructor: vtable base+0x90, sets +0x9c to one | I |
| 0x7000c38720 | destructor: releases +0x108 via f_70008b8530, resets vtable | I |
| 0x7000c38820 | deleting destructor: runs f_7000c38720 then frees the object | C |
| 0x7000c38d10 | walks a list and builds display entries for each item | I |
| 0x7000c39be8 | compares +0x18 then allocates a 0x18-byte object | I |
| 0x7000c3a4e0 | parses a lineup index with atoi then loads DD_LINEUP_DATA | C |
| 0x7000c3a6c4 | derives byte +0xcc (one or two) from flags +0xcc/+0xcd | I |
| 0x7000c3a6f4 | sets +0xcc to one and clears +0xcc on the other object | I |
| 0x7000c3a72c | builds three big-endian shorts with htons then calls f_7000a49db0 | C |
| 0x7000c3a780 | parses an int with atoi and stores it as byte +0xb8 | C |
| 0x7000c3a7b4 | sets byte +0x7e on the raid object at +0x70 | I |
| 0x7000c3a7e4 | queries virtual +0x1c8 and stores the resulting byte at +0xcd | I |
| 0x7000c3a854 | clears +0xcd then invokes the virtual method at +0x1c8 | I |
| 0x7000c3acd4 | constructor: clears +0xa0..+0xb0, sets byte +0xb8 to 0xff | I |
| 0x7000c3ad3c | deleting destructor: runs f_7000c3ad38 then frees the object | C |
| 0x7000c3c198 | binds the 1-byte field at +0x98 via f_70008bbc30 | I |
| 0x7000c3c1c0 | binds the 1-byte field at +0x9a via f_70008bbc30 | I |
| 0x7000c3c7e4 | reads the signed id at +0x38 then calls f_70009faa50 | I |
| 0x7000c3c828 | loads RAID_PLAYERS from the global at +0xf08 | C |
| 0x7000c3c8a0 | constructor: vtable base+0x700, clears +0x98 and +0x9c | I |
| 0x7000c3c8dc | deleting destructor: runs f_7000c3c8d8 then frees the object | C |
| 0x7000c3d97c | parses an index with atoi, checks 0..2, indexes x19 | C |
| 0x7000c3db5c | constructor: vtable base+0x908, clears +0x98 through +0xa0 | I |
| 0x7000c3dba8 | deleting destructor: runs f_7000c3dba4 then frees the object | C |
| 0x7000c3e4f0 | builds StartingSituationData for the current raid | C |
| 0x7000c3e760 | builds the trade-proposal text and refreshes the raid entry | C |
| 0x7000c3eb04 | sets the hidden-until-moment flag from a string argument | C |
| 0x7000c3eed0 | exits the current raid through f_70009f9f8c | C |
| 0x7000c3eef8 | returns true when the raid is active and +0xb4 non-zero | I |
| 0x7000c3ef38 | forwards the raid field +0x9c to f_70008bb1a0 | I |
| 0x7000c3ef7c | tests f_70009fd390(1) and the raid pointer, returns three | I |
| 0x7000c3f050 | reads the global flag byte at +0x7e90 plus two | I |
| 0x7000c3f0b0 | returns whether the raid state at +0x98 equals three | I |
| 0x7000c3f148 | tests state +0x98 against three using a 0x48 code | I |
| 0x7000c3f234 | tests state +0x98 against three for a 0x48 code | I |
| 0x7000c3f288 | computes the difference of the +0xa8 pair with count +0x9c | I |
| 0x7000c3f2e0 | returns true when the field at +0x10 equals seven | I |

</details>
<details>
<summary>0x7000c40000 – 0x7000c7ffff · 315 functions</summary>

| Address | Role | Tag |
|---|---|---|
| 0x7000c400c4 | constructor: vtable base+0x408, clears +0x98 through +0xb2 | I |
| 0x7000c40114 | destructor: releases the member at +0xa0 via f_7000b45428 | I |
| 0x7000c4014c | deleting destructor: runs f_7000c40114 then frees the object | C |
| 0x7000c40bd0 | calls the boss-score hook f_70009fac10 with null arguments | C |
| 0x7000c40d0c | returns true when the raid count at +0x78 is positive | I |
| 0x7000c40d44 | exits the current raid through f_70009f9f8c | C |
| 0x7000c40d6c | loads RAID_PLAYERS through f_70009fb1e8 | C |
| 0x7000c40d98 | inverts the result of f_7001538cb0 on member +0x18 | I |
| 0x7000c40dcc | returns true when state +0x98 equals two | I |
| 0x7000c40e00 | parses a reward id with atoi and loads REWARD_DATA | C |
| 0x7000c40e68 | reads the signed id +0x8 and builds the reward entry | I |
| 0x7000c410dc | constructor: vtable base+0xe98, clears +0x98 through +0x9c | I |
| 0x7000c4111c | deleting destructor: runs f_7000c41118 then frees the object | C |
| 0x7000c42e68 | looks up the table at +0x6c0 and calls f_700181a81c | I |
| 0x7000c42f2c | parses an int with atoi and stores byte +0x13c | C |
| 0x7000c42f80 | clears the counter at +0x138 when it equals one | I |
| 0x7000c42f98 | compares the 16-bit value read with the byte at +0x13e | I |
| 0x7000c42fe4 | advances session state from byte +0x13d and refreshes it | I |
| 0x7000c43138 | returns true when f_7001824b74(8) is positive | I |
| 0x7000c43158 | name dispatch via strcmp(x1+0x54a) then stores two strings | C |
| 0x7000c432d0 | constructor: vtable, sets +0x138 to one and +0x13e to nine | I |
| 0x7000c43340 | deleting destructor: runs f_7000c4333c then frees the object | C |
| 0x7000c44e04 | reads the +0x98 range and updates the contract counters | I |
| 0x7000c44ec4 | bounds-checks index +0xb0 against the +0x98 vector, returns two | I |
| 0x7000c44f2c | returns the +0x98 vector element indexed by +0xb0 | I |
| 0x7000c44fec | formats a string with strcpy and refreshes the +0xb0 entry | C |
| 0x7000c4541c | constructor: vtable base+0x218, clears +0x98 through +0xa8 | I |
| 0x7000c48c04 | copies the contract list +0x98 to +0xa0 then parses input | I |
| 0x7000c48c58 | destructor: releases the list at +0x98 | I |
| 0x7000c48cb0 | deleting destructor: runs f_7000c48c58 then frees the object | C |
| 0x7000c48cd4 | parses the min_ and _max contract keys then copies strings | C |
| 0x7000c49cac | compares option names with memcmp and reports unknown options | C |
| 0x7000c4be4c | walks a collection calling f_7001843da0 for each entry | I |
| 0x7000c4c3e0 | formats a key with snprintf then searches it with strstr | C |
| 0x7000c4c530 | parses an option with atoi and checks its upper bound | C |
| 0x7000c4c5e4 | parses an option with atoi and checks its lower bound | C |
| 0x7000c4c698 | resolves a named option to an integer value | C |
| 0x7000c4dc00 | compares +0x18 then allocates a 0x18-byte object | I |
| 0x7000c4e730 | merge-sort step over 8-byte elements, calls f_7000c4ea80 | I |
| 0x7000c4ea80 | virtual comparator call on two 8-byte elements | I |
| 0x7000c4ebd0 | merge loop over an element range, 255 more operations | I |
| 0x7000c4f024 | switches on (byte +0x9c)-1 and stores the code at +0x98 | I |
| 0x7000c4f0a4 | sets byte +0x9c when the name matches case-insensitively | C |
| 0x7000c4f110 | sets the 16-bit field +0x98 on a case-insensitive name match | C |
| 0x7000c4f188 | sets byte +0x9b on a case-insensitive name match | C |
| 0x7000c4f214 | sets byte +0x9b on a second case-insensitive name match | C |
| 0x7000c4f2b8 | matches a name case-insensitively then loads its resource | C |
| 0x7000c4f910 | looks up the 16-bit id +0x98 in the table at +0x760 | I |
| 0x7000c4faf0 | constructor: vtable base+0x618, clears +0x98 and +0x9c | I |
| 0x7000c4fb94 | destructor: calls f_70007e10f0 then frees the object | C |
| 0x7000c4fe48 | returns the negation of f_7001a35a38 on global +0x188 | I |
| 0x7000c4fe80 | consumes the one-shot flag at +0x4a4 and notifies | I |
| 0x7000c4fef0 | returns two unless bit five of byte +0xd is set | I |
| 0x7000c504a8 | destructor: calls f_70007e10f0 then frees the object | C |
| 0x7000c5062c | adds a parsed int to the 16-bit counter at +0x98 | C |
| 0x7000c507e4 | constructor: vtable base+0x8c8, clears the 16-bit field +0x98 | I |
| 0x7000c50858 | destructor: calls f_70007e10f0 then frees the object | C |
| 0x7000c50aec | wrapper: calls f_7000c50b10 and returns its result | I |
| 0x7000c50b10 | builds the team-select menu then tail-calls f_7000c9e938 | I |
| 0x7000c50d80 | increments byte +0x127a then calls f_7000c53bb0 | I |
| 0x7000c50da8 | sends command 0x4e to the object at +0xc80 | I |
| 0x7000c50dd0 | scans the 0x32 slots at +0x468 comparing ids | I |
| 0x7000c50e6c | loads PlayerCard data for the selected card at +0x448 | C |
| 0x7000c50f24 | creates the object at +0x350 via f_70018263f8 | I |
| 0x7000c51050 | indexes the 0x160-byte slot array at +0x468 by +0x127a | I |
| 0x7000c51140 | copies a name with strcpy into the slot at +0x1279 | C |
| 0x7000c5127c | parses an index with atoi and selects a card | C |
| 0x7000c5134c | parses an int with atoi and rewrites the slot at +0x1279 | C |
| 0x7000c52004 | matches record type six and updates the card state | I |
| 0x7000c520f0 | formats a label with snprintf from the card fields | C |
| 0x7000c52304 | initialises the trade screen data at +0x1124 | I |
| 0x7000c52550 | rebuilds the trade rows from the slot array at +0x468 | I |
| 0x7000c52af8 | iterates the slot array at +0x468 looking up entries | I |
| 0x7000c52db0 | initialises the trade screen at +0x1124 then base constructor | I |
| 0x7000c53018 | deleting destructor: runs f_7000c53014 then frees the object | C |
| 0x7000c5303c | creates the trade screen via f_7000c52db0 | I |
| 0x7000c53994 | clears a flag byte in the +0x6a0 table, tail-calls f_7000c53bb0 | I |
| 0x7000c53bb0 | sorts and rebuilds the record array at +0x127a with qsort | I |
| 0x7000c544a0 | validates a table at +0x58 then rebuilds it with memset/qsort | I |
| 0x7000c5512c | toggles counter +0x28c and refreshes the %d/%d label | C |
| 0x7000c55160 | checks the f_7001812610 result, updates the %d/%d counter | C |
| 0x7000c55228 | compares the query result with 3, relabels the counter | C |
| 0x7000c552e4 | builds the PlayerCard call from +0x288/+0x28c, sets +0x290 | C |
| 0x7000c55374 | queries f_70006e0374 with index 0, returns a flag | I |
| 0x7000c553c4 | queries f_70006e0374 with index 1, returns 0 | I |
| 0x7000c5541c | queries f_70006e0374 with index 2 then builds entries | I |
| 0x7000c55d68 | looks up f_70006e0374(arg), returns the entry at +0xc29 | I |
| 0x7000c55ddc | looks up f_70006e0374(arg), returns 0 when missing | I |
| 0x7000c55e2c | returns 1 when the f_70006e0374 lookup hits | I |
| 0x7000c55e84 | looks the entry up then returns data at +0xc29 | I |
| 0x7000c55eec | selects one of two records, +0x25a or +0xc29 | I |
| 0x7000c55f4c | queries f_70006e0374 index 0, returns a non-zero flag | I |
| 0x7000c55f9c | queries f_70006e0374 index 1, returns 0 | I |
| 0x7000c55ff4 | queries f_70006e0374 index 2, returns 0 | I |
| 0x7000c5604c | constructor: base init, zeroes 0x1d2 bytes at +0x98 | I |
| 0x7000c560a8 | destructor: installs vtable, conditionally releases, tail-calls base dtor | I |
| 0x7000c560ec | deleting destructor: runs f_7000c560a8 then frees this | I |
| 0x7000c563a8 | copies the +0x128 record name with strncpy and relinks it | I |
| 0x7000c56690 | constructor: clears 0x2e6 bytes at +0x128, installs vtable | I |
| 0x7000c566d0 | initialises the object: clears +0x408 and formats its strings | I |
| 0x7000c56950 | clears 0x228 bytes at +0x128 and formats strings | I |
| 0x7000c56b3c | queries mode 0x13 and stores a byte at +0x40b | I |
| 0x7000c56c4c | lazily allocates a new object and stores it at +0x2a0 | I |
| 0x7000c56c94 | calls the virtual at +0x2a0 then clears the pointer | I |
| 0x7000c56ccc | constructor: installs the vtable at table+0xd98, tail-calls f_7000aac6fc | I |
| 0x7000c56d00 | deleting destructor: runs f_7000c56cfc then frees this | I |
| 0x7000c56ec8 | validates a string argument then dispatches to f_7000cc2028/f_7000cc2054 | I |
| 0x7000c57fec | deleting destructor: runs f_7000aae764 then frees this | I |
| 0x7000c58820 | compares +0xa0 with the inline buffer +0xa8, copies the text | I |
| 0x7000c588d0 | constructor: base init, clears +0xa0..+0xb8, installs vtable | I |
| 0x7000c58920 | destructor: destroys the list at +0xa0, tail-calls base dtor | I |
| 0x7000c589ec | deleting destructor: runs f_7000c58920 then frees this | I |
| 0x7000c59288 | grows a container: capacity check at +0x18, operator new | I |
| 0x7000c59a60 | reads the string at +0xa0 and count +0x98 into an output | I |
| 0x7000c59dd0 | forms a string from +0xc0 with its inline buffer at +0xc8 | I |
| 0x7000c59e5c | constructor: installs vtable, clears +0x98 through +0xd0 | I |
| 0x7000c59eb0 | destructor: destroys the string at +0xc0, tail-calls base dtor | I |
| 0x7000c59f98 | deleting destructor: runs f_7000c59eb0 then frees this | I |
| 0x7000c59fc0 | removes element x1 from the vector, memmoves the remainder | I |
| 0x7000c5a190 | vector slot 7: moves elements and destroys the tail | I |
| 0x7000c5a960 | grows a container: capacity check at +0x18, operator new | I |
| 0x7000c5b548 | walks the +0x18 list while f_700088fec0 reports another entry | I |
| 0x7000c5b5e8 | returns whether f_700089067c yields a non-zero value | I |
| 0x7000c5c2dc | constructor: installs vtable, sets +0x98=1, clears +0xc0 | I |
| 0x7000c5c330 | destructor: destroys the pair at +0xb0, tail-calls base dtor | I |
| 0x7000c5c438 | deleting destructor: runs f_7000c5c330 then frees this | I |
| 0x7000c5c8e0 | compares the key at x1+0x30 with +0x8, updates the entry | I |
| 0x7000c5cb5c | inserts a feed_value entry: memmove then string copy | I |
| 0x7000c5cc40 | stores a 4-DWORD record then copies its string with memmove | I |
| 0x7000c5cd04 | reads flag +0x18 and pointer +0x28, releases via f_70015410b4 | I |
| 0x7000c5d328 | grows a container: operator new then virtual dispatch on the tail | I |
| 0x7000c5d440 | reallocates the 0xaa-byte-stride table, memmoving the entries | I |
| 0x7000c5d8b8 | parses the argument with atoi and applies it against +0xf8 | I |
| 0x7000c5d9e8 | returns 2 or 3 depending on flag +0xf5 and +0x98 | I |
| 0x7000c5da20 | tests whether the field at +0xf8 masked by ~1 equals 2 | I |
| 0x7000c5da38 | reads a 16-bit value via f_70008bb110, compares it with +0xec | I |
| 0x7000c5dac8 | toggles flag +0xf5 and sets state +0xe0 to 1 | I |
| 0x7000c5dae4 | steps page index +0xe0 back one, clamped to 1, relabels | I |
| 0x7000c5dc24 | advances page index +0xe0 and reformats its label | I |
| 0x7000c5dd60 | steps index +0xe0 back by 0x19 and reformats the label | I |
| 0x7000c5dea4 | advances index +0xe0 by one page and reformats the label | I |
| 0x7000c5e274 | maps the state at +0xf8 in 1..5 to a code, else 0 | I |
| 0x7000c5e36c | logs the online-mode switch when flag +0xfc is set | C |
| 0x7000c5e390 | returns 0 immediately | I |
| 0x7000c5f3f0 | initialises the marketplace browse screen, clears +0xa0, looks up EMPTY | C |
| 0x7000c5f73c | destructor: installs both vtables, releases +0x108 | I |
| 0x7000c5f7e4 | deleting destructor: runs f_7000c5f73c then frees this | I |
| 0x7000c60908 | grows a container: capacity check at +0x18, operator new | I |
| 0x7000c614d4 | refreshes the data table behind f_70008a78ac, touches +0x120 | I |
| 0x7000c61e08 | constructor: installs vtable +0xd80, clears +0x2b8..+0x2d0 | I |
| 0x7000c61e9c | destructor: releases via f_70009b55d0, tail-calls base dtor | I |
| 0x7000c61ed0 | deleting destructor: runs f_7000c61e9c then frees this | I |
| 0x7000c6377c | returns whether picks_current (f_7000c63c40) is non-zero | C |
| 0x7000c638b8 | allocates 0x61 bytes and copies a string with strcpy | I |
| 0x7000c6397c | constructor: installs vtable, clears +0x98 and +0xa0 | I |
| 0x7000c639b8 | deleting destructor: runs f_7000c639b4 then frees this | I |
| 0x7000c64544 | grows a container: operator new and relinks the elements | I |
| 0x7000c64660 | sets flag 1 on the object at f_70009d5320()+0x350 | I |
| 0x7000c64fb8 | constructor: installs vtable from the table at +0x180 | I |
| 0x7000c64fec | deleting destructor: runs f_7000c64fe8 then frees this | I |
| 0x7000c65820 | sets flag 1 on the singleton at +0x350 and returns 0 | I |
| 0x7000c65844 | returns 0 immediately | I |
| 0x7000c65a88 | constructor: installs vtable from the table at +0x328 | I |
| 0x7000c65abc | deleting destructor: runs f_7000c65ab8 then frees this | I |
| 0x7000c66d50 | parses a key/value argument pair with atoi and stores it | I |
| 0x7000c67548 | allocates 0x26 records and appends a string entry | I |
| 0x7000c67644 | returns the string at +0x128 through f_70009b6a1c | I |
| 0x7000c680b4 | constructor: installs vtable, sets +0x98=1, clears +0x158 | I |
| 0x7000c68150 | destructor: frees the vector at +0x158, tail-calls base dtor | I |
| 0x7000c682f4 | deleting destructor: runs f_7000c68150 then frees this | I |
| 0x7000c68320 | erases an element, allocating an array with operator new[] | I |
| 0x7000c684b0 | erases the vector at +0x150 and frees each element | I |
| 0x7000c685d0 | rebuilds the log text from the vector at +0x100 | I |
| 0x7000c6a710 | iterates the vector at +0x0 destroying its entries | I |
| 0x7000c6ad84 | grows a container: operator new and relinks the elements | I |
| 0x7000c6aea0 | appends a log paragraph and refreshes the log view | I |
| 0x7000c6b010 | copies a log node and updates its sibling lists | I |
| 0x7000c6b2ec | copies a std::string member with memmove and basic_string | I |
| 0x7000c6b430 | moves a vector into the node after an alignment check | I |
| 0x7000c6b5b0 | moves a vector into the node through f_7000c6b718 | I |
| 0x7000c6b740 | copies a log entry: string copy plus vector move | I |
| 0x7000c6b890 | rebuilds the 0x60-stride array at +0x0, moving entries | I |
| 0x7000c6bb30 | rebuilds a 0x60-stride array through f_7000c6b718 | I |
| 0x7000c6bdd0 | copies ChallengeOptions rows into the list | C |
| 0x7000c6c0c4 | checks the singleton's mode byte +0x26 lies in 5..9 | I |
| 0x7000c6c128 | parses a base-10 string with strtol and stores it | I |
| 0x7000c6c304 | returns byte +0x30 of the singleton object | I |
| 0x7000c6c5f4 | returns true when f_70009b7c94 and f_70008f54b4 both succeed | I |
| 0x7000c6c624 | reads the resource list at +0x408 and its first entry | I |
| 0x7000c6c730 | toggles byte +0xa9 and walks the +0x778 list | I |
| 0x7000c6c790 | parses a decimal argument with strtol and stores it | I |
| 0x7000c6c7e8 | returns 1 immediately | I |
| 0x7000c6c7f8 | iterates the +0x408 list calling f_70009b7c94 | I |
| 0x7000c6cf68 | returns byte +0x418 of the object from f_70008dc780 | I |
| 0x7000c6e2e8 | constructor: installs vtable +0x3d0, clears +0x98..+0xb0 | I |
| 0x7000c6e3a4 | destructor: frees the +0x188 vector when +0x178 is set | I |
| 0x7000c6e500 | rebuilds the stat rows from the vector at +0x20 | I |
| 0x7000c6e658 | deleting destructor: runs f_7000c6e3a4 then frees this | I |
| 0x7000c6e8a0 | counts rows by 0xaa stride then calls f_7000c71af0 | I |
| 0x7000c6e980 | frees the +0x20 range and rebuilds the stat rows | I |
| 0x7000c6fe88 | returns the pointer at +0x38 of the singleton object | I |
| 0x7000c6feac | clears a pointer then walks +0x318 from f_70008dc780 | I |
| 0x7000c70200 | finds the singleton at +0x350 and copies the invite data | I |
| 0x7000c70b50 | parses a text record with memchr and strtol into fields | I |
| 0x7000c70dbc | builds the COLUMN display name for a table row | I |
| 0x7000c70f00 | stores a port with htons and rebuilds rows via f_7000c71af0 | I |
| 0x7000c711dc | grows a container: capacity check at +0x18, operator new | I |
| 0x7000c71af0 | inserts a 0xaa-stride row at +0x20, moving elements | I |
| 0x7000c72080 | moves elements and releases them, memmove over the range | I |
| 0x7000c72210 | copies a 0x58-stride element with memmove | I |
| 0x7000c72620 | initialises the SCREAM audio nodes and branches on argument x2 | I |
| 0x7000c727d8 | counts non-null entries at +0xa80 then tail-calls f_70007e10f0 | I |
| 0x7000c72840 | reads the saved lineup counts and applies them | I |
| 0x7000c729c0 | clears the five slots at +0x760 and relinks them | I |
| 0x7000c72df4 | counts the occupied lineup slots at +0xa80 | I |
| 0x7000c732b8 | finds the first empty slot in the +0x760 table | I |
| 0x7000c73464 | validates a player index below 8 and applies it | I |
| 0x7000c73548 | clears the four lineup slots at +0xa80 | I |
| 0x7000c73564 | returns the DWORD at table +0x770 indexed by the argument | I |
| 0x7000c7358c | returns the DWORD at table +0x768 indexed by the argument | I |
| 0x7000c735b4 | returns the DWORD at table +0x778 indexed by the argument | I |
| 0x7000c73a80 | qsorts the lineup and resets the counter at +0x210 | I |
| 0x7000c73cb0 | clears byte +0x21c and validates through f_700088e520 | I |
| 0x7000c73e78 | parses an integer and adds it to the counter at +0x214 | I |
| 0x7000c73ed4 | checks +0x98 against the array at +0xa80[+0x214] | I |
| 0x7000c73f08 | parses an index below 8 and advances +0x214 up to 3 | I |
| 0x7000c73fac | maps state +0x214 (0,1,2) to codes 6 or 7 | I |
| 0x7000c740a0 | parses an integer into +0x218 and compares it with 0x22 | I |
| 0x7000c74380 | constructor: clears 0x168 bytes at +0xa0, sets +0x218 | I |
| 0x7000c74440 | deleting destructor: runs f_7000c72834 then frees this | I |
| 0x7000c74464 | resets the screen state and switches the input mode on | C |
| 0x7000c744f4 | clears the supported pad style through nn::hid::SetSupportedNpadStyleSet | C |
| 0x7000c74528 | resets the lineup table then refreshes the Schedule screen | C |
| 0x7000c74544 | reads a 16-bit value via f_70008bbd80 and clears +0x9c | I |
| 0x7000c745d0 | parses a decimal argument into the byte at +0x9c | I |
| 0x7000c74a0c | constructor: base init, clears the four pairs at +0x760 | I |
| 0x7000c74ab0 | deleting destructor: runs f_7000c72834 then frees this | I |
| 0x7000c75200 | runs the four-phase state machine at +0x1dc | I |
| 0x7000c756d0 | checks the mode query with id 13 against value 6 | I |
| 0x7000c75748 | notifies f_7000539920 and returns 2 when +0x1d4 differs | I |
| 0x7000c75794 | parses an argument into +0x1d8 based on state +0x1d4 | I |
| 0x7000c75824 | loads the selected player's data and copies it in | I |
| 0x7000c75a30 | returns 2 when the object at +0x140 has +0x58c0 set | I |
| 0x7000c75a8c | starts a movie from the CROSS Movies path with a formatted name | C |
| 0x7000c76160 | reads the pitching-matchup mode and two values | I |
| 0x7000c76250 | constructor: base init, clears +0x98 through +0x1e4 | I |
| 0x7000c762f0 | destructor: frees the tree at +0xa0, tail-calls base dtor | I |
| 0x7000c76328 | deleting destructor: runs f_7000c762f0 then frees this | I |
| 0x7000c769f8 | clears state +0x1dc and six fields from +0xb0 | I |
| 0x7000c76e18 | recursively frees both children of the tree via f_70008b8530 | I |
| 0x7000c771c0 | allocates a 0x20-byte node holding the +0x4d8 string | I |
| 0x7000c772d8 | gathers roster data from +0xda0 for the screen | I |
| 0x7000c775c8 | deleting destructor: runs f_7000cbf328 then frees this | I |
| 0x7000c776f0 | allocates a 0x20-byte node holding the +0x5e0 string | I |
| 0x7000c77810 | loops 0x17 team rows then tail-calls f_7000c566cc | I |
| 0x7000c778d0 | deleting destructor: runs f_7000c778cc then frees this | I |
| 0x7000c77ab8 | constructor: builds on f_7000c74a0c, installs vtable +0x448 | I |
| 0x7000c77aec | deleting destructor: runs f_7000c77ae8 then frees this | I |
| 0x7000c77d5c | constructor: installs vtable +0x518 and hooks the +0xc48 event | I |
| 0x7000c77dc0 | allocates a 0x20-byte node holding the +0xc50 string | I |
| 0x7000c77ed8 | advances the day: checks +0x6e4 then calls f_700181a81c | I |
| 0x7000c77f8c | deleting destructor: runs f_7000c77f88 then frees this | I |
| 0x7000c78098 | constructor: installs vtable from the table at +0x5b0 | I |
| 0x7000c780cc | deleting destructor: runs f_7000c780c8 then frees this | I |
| 0x7000c78824 | adds 0x2d6b to field +0x8 of the object at +0xfd0 | I |
| 0x7000c78874 | decodes an image with libwebp from the string at +0xa0 | I |
| 0x7000c79450 | constructor: installs vtable +0x658, clears +0x98..+0xb0 | I |
| 0x7000c79490 | destructor: frees +0xb0 when +0xa0 is set, base dtor last | I |
| 0x7000c794ec | deleting destructor: runs f_7000c79490 then frees this | I |
| 0x7000c79d2c | slot 7 stub: no-op check then tail-calls f_70008ba5e0 | I |
| 0x7000c79fcc | constructor: installs vtable from the table at +0x798 | I |
| 0x7000c7a004 | deleting destructor: base dtor f_70007e10f0 then frees this | I |
| 0x7000c7a058 | constructor: installs vtable from the table at +0x800 | I |
| 0x7000c7a090 | deleting destructor: base dtor f_70007e10f0 then frees this | I |
| 0x7000c7a0e4 | constructor: installs vtable from the table at +0x868 | I |
| 0x7000c7a118 | deleting destructor: runs f_7000c7a114 then frees this | I |
| 0x7000c7a318 | constructor: base ctor f_70007e0f90, clears +0x98, sets +0xa8=2 | I |
| 0x7000c7a360 | destructor: calls f_7000c7a35c then frees the object | I |
| 0x7000c7a548 | big update: reads +0xb8 and +0xd00, allocates via memory pool | I |
| 0x7000c7af00 | allocates 0x20 bytes via f_70008b84b0, stores two pointers at +0x10 | I |
| 0x7000c7b020 | checks f_700066cdf0 result, reads +0xda0, tail f_700049b450 | I |
| 0x7000c7b17c | destructor: calls f_70007e10f0 then frees the object | I |
| 0x7000c7b998 | clears fields +0xc0 to +0xf8 and formats text via f_7000deb60c | I |
| 0x7000c7bb14 | returns the entry from f_7000deb60c when x19 and lookup succeed | I |
| 0x7000c7bc34 | tests half value below 0x13c and returns a boolean | I |
| 0x7000c7bd20 | initialises 0x29d0-byte object: base f_7000ab40f4, array at +0x124, memset | I |
| 0x7000c7c4e0 | vtable slot 5: calls f_7000ab13a8 when f_7000ab0188 holds | I |
| 0x7000c7c52c | reads option 0x13, applies f_7000ab44b4 when set, returns 1 | I |
| 0x7000c7c560 | clears 0x9498 bytes at +0x848 and rebuilds option text tables | I |
| 0x7000c7d280 | compares bytes at +0x970 and +0x780, updates team tables | I |
| 0x7000c7d830 | queries f_700088fec0 then runs f_70008bb040 and f_70004d2a2c, returns 1 | I |
| 0x7000c7d964 | builds an option sprite, calling f_7000c7da50 after f_700088e520 checks | I |
| 0x7000c7ddbc | reads option 0x13, applies setting, sets flag byte to 1 | I |
| 0x7000c7de3c | clears indexed word at +0x124 and stores flag x0 | I |
| 0x7000c7df14 | constructs a menu entry from x1..x4, calls f_7000c7e004 and f_7000c7d964 | I |
| 0x7000c7e004 | stores four arguments and dispatches CoOpLobby check f_7000b70898 | C |
| 0x7000c7e144 | constructs menu entry from x1..x4, calls f_7000c7e004 and f_7000c7d964 | I |
| 0x7000c7e240 | builds a temporary string via f_7000deb60c then f_7000dea90c | I |
| 0x7000c7e33c | true when x1 and x2 non-null and f_7000de9cd0 succeeds | I |
| 0x7000c7e3b0 | validates two ids through f_7000de9cd0 and f_700076bb50, returns bool | I |
| 0x7000c7e530 | tests bytes at +0xd4 and nested +0x870 then +0xd6 | I |
| 0x7000c7e590 | compares strings with strcmp, then reads option 0x22 | I |
| 0x7000c7e750 | initialises object: clears +0x124, sets +0x29d0=1, memsets +0x130 | I |
| 0x7000c7e860 | same initialiser with mode byte 9 at +0x29d0, memsets 0x13d0 at +0x130 | I |
| 0x7000c7ec54 | builds an option list of 0x100 entries via f_70007c6fa0 and f_70007b42a0 | I |
| 0x7000c7ef60 | constructor: base f_7000ab40f4, memsets up to +0x29d0, installs vtable | I |
| 0x7000c7f070 | destructor: calls f_7000c7be24 then frees the object | I |
| 0x7000c7f0f0 | reads counter +0xe0 after f_7000d74bd4, returns 1 or 2 | I |
| 0x7000c7f30c | checks byte at +0x890 then calls f_7000c7e590 and f_70008a78ac | I |
| 0x7000c7f5f0 | constructor clone: base f_7000ab40f4, memsets from +0x130, installs vtable | I |
| 0x7000c7f704 | destructor: calls f_7000c7be24 then frees the object | I |
| 0x7000c7fa08 | reads player pointer at +0x28a8 and builds a 16-bit id | I |
| 0x7000c7fbf4 | checks state byte at +0xcbab0, calls f_7000c814f0 and f_7000c9e044 | I |
| 0x7000c7fe40 | parses a text argument with atoi and applies f_70008bb440 | I |
| 0x7000c7feac | parses an id with atoi then builds the table via f_7000c816e0 | I |

</details>
<details>
<summary>0x7000c80000 – 0x7000cbffff · 564 functions</summary>

| Address | Role | Tag |
|---|---|---|
| 0x7000c804c4 | validates index under 1, zeroes the output slot, calls f_70008bb4d0 | I |
| 0x7000c805b0 | queries the card at +0xcbab0 and reads fields from +0xcb908 | I |
| 0x7000c806c0 | writes 0x101 at +0xcbab1 then memcpy of card data | I |
| 0x7000c80a70 | large card update: two f_7000c81e34 calls over the 0x92f8 table | I |
| 0x7000c814f0 | reads flag bytes at +0xcba90 through +0xcbaad, returns bool | I |
| 0x7000c816e0 | sorts a table with qsort and reports duplicates through f_7000720980 | C |
| 0x7000c81a6c | reads option 0x13, compares to 3, fills EMPTY placeholder strings | C |
| 0x7000c81bf4 | clone of 0x7000c81a6c: option 0x13 check then EMPTY strings | C |
| 0x7000c81d7c | validates x2 via f_700185bf60 then fills card fields | I |
| 0x7000c81e34 | validates x2 then calls f_7001849380 and f_700073b34c | I |
| 0x7000c81f0c | destructor: calls f_7000ccff84 then frees the object | I |
| 0x7000c820b0 | reads a 16-bit id then copies its name with strncpy | I |
| 0x7000c821b0 | reads team at +0x950 and player at +0xda8, fills card text | I |
| 0x7000c82300 | parses id with atoi then copies card strings with strncpy | I |
| 0x7000c82500 | parses an index with atoi and writes the card name via strncpy | I |
| 0x7000c8266c | reads a 16-bit id, copies the name, then calls f_7000df0f50 | I |
| 0x7000c829ec | validates index under 0xb then formats a row via f_7001824d40 | I |
| 0x7000c82b78 | destructor: calls f_7000c9b6d4 then frees the object | I |
| 0x7000c82cfc | resets the +0x998 object then writes 4 values at +0x98 | I |
| 0x7000c82d88 | reads options 0x18 and 0x13 and returns a derived value | I |
| 0x7000c82dd0 | finds the f_70003fde14 object, looks up id 0xd06 at +0x6c0 | I |
| 0x7000c831ac | constructor: installs vtable, clears +0x98, sets +0xa0=0xff | I |
| 0x7000c831e8 | destructor: calls f_70007e10f0 then frees the object | I |
| 0x7000c8336c | reads a 16-bit value via f_70008bb110 and returns 0 | I |
| 0x7000c833d0 | constructor: clears +0x98 and +0x9f, installs vtable | I |
| 0x7000c83734 | destructor: calls f_70007e10f0 then frees the object | I |
| 0x7000c838b8 | maps the f_70007d02e8 boolean to 1 or 2 | I |
| 0x7000c838d8 | builds a 0x10-byte cursor struct and returns one byte | I |
| 0x7000c83944 | builds a cursor struct, calls f_700076963c and f_7001824b74 | I |
| 0x7000c839c0 | checks the +0x350 pointer and 16-bit id before f_700067d35c | I |
| 0x7000c83a10 | builds a 0xffff-terminated cursor struct and applies f_700076c680 | I |
| 0x7000c83aec | clamps the f_7001812610 result at 0xd, returns a boolean | I |
| 0x7000c83b44 | returns f_70018260c0 result as a boolean | I |
| 0x7000c83b5c | maps the f_70007695f8 result to 2 or 0 | I |
| 0x7000c83b7c | reads option 0x26 and returns it as a boolean | I |
| 0x7000c83ba0 | clears +0x418 and +0x420, stores x8 at +0x410 | I |
| 0x7000c83bb8 | returns the byte at +0x16bac | I |
| 0x7000c83bd0 | when option 0x14 is 8, calls f_70007aa010 with 0x2b | I |
| 0x7000c83c74 | stores x9 at +0x16bb0 then calls f_70007aa010 with 0x39 | I |
| 0x7000c83f54 | formats 16 bytes at +0x13cbc with the ,00%d pattern | C |
| 0x7000c84244 | parses a text argument with atoi into byte +0x16bac | I |
| 0x7000c84290 | checks flag +0xdf2 then builds list rows via f_700076c7e0 | I |
| 0x7000c844a0 | copies player id from +0xda8 to +0x432, compares +0x430 | I |
| 0x7000c84640 | returns early unless +0x428 is set, then updates rows | I |
| 0x7000c8484c | maps the f_7000c7c52c result to 2 or 0 | I |
| 0x7000c8486c | calls f_70007aa380 and returns 0 | I |
| 0x7000c84884 | stores x9 at +0x16bb0 and tail-dispatches vtable +0x58 | I |
| 0x7000c85d30 | formats a two-part row label via f_7001825e70 and f_7001c1fbf0 | I |
| 0x7000c86080 | collects list state via f_700076c7e0 and applies f_700076963c | I |
| 0x7000c86370 | builds a cursor struct, runs f_7000c86080, returns its byte | I |
| 0x7000c863dc | applies the three setters f_700075a538, f_700075a558 and f_700075a578 | I |
| 0x7000c865ec | initialises the block at +0x16bac with memset then f_7000c566cc | I |
| 0x7000c86734 | destructor: calls f_7000c86730 then frees the object | I |
| 0x7000c86758 | resets +0x13cb8 and refreshes artwork via f_70007bb4cc | I |
| 0x7000c867e4 | vtable slot 7: removes artwork via f_70007bb4f4 then f_70007df4d0 | I |
| 0x7000c8681c | tail-calls f_70007aa010 with +0xc80 and 0x39 | I |
| 0x7000c86900 | returns unless +0x428 is set, then updates rows and calls f_70008a0b00 | I |
| 0x7000c86ab4 | clears bytes at +0x16cdb and +0x16ce8, calls f_7000745aa0 | I |
| 0x7000c86eb0 | validates index under 0x1d and sets +0x16cd8 via f_7000770c60 | I |
| 0x7000c86f50 | builds a table: memset then fill via f_700079f8e4 and f_700079fb38 | I |
| 0x7000c871cc | builds cursor struct then updates rows via f_700075a724 and f_7000764f30 | I |
| 0x7000c87730 | clears 0x190 bytes at +0x98 and fills a row via f_7000723860 | I |
| 0x7000c87d88 | clears 0x3c0 bytes at +0x3d91 then calls f_7000cc0c30 | I |
| 0x7000c87ef8 | destructor: calls f_7000cc0b84 then frees the object | I |
| 0x7000c8807c | parses id with atoi and passes it to the album-art loader | C |
| 0x7000c880dc | compares a 16-bit id with +0xe2 and calls f_70003d4960, returns 2 | I |
| 0x7000c88170 | reads a 16-bit id, compares it against +0xe2, returns 2 | I |
| 0x7000c881e8 | forwards to f_7000c88200 with x0 zeroed | I |
| 0x7000c88604 | allocates from both pools, calls f_700058e2ac and f_700058e7b4 | I |
| 0x7000c88830 | destructor: calls f_7000c8882c then frees the object | I |
| 0x7000c888d0 | loads album art through pool f_700058d1e0 then frees buffers | I |
| 0x7000c88f94 | validates the selection with f_70004a2770 then calls f_700074c10c | I |
| 0x7000c89700 | large stadium-select update: reads options 0x1 and 0x13, writes +0x29e0 | I |
| 0x7000c89f5c | sets mode 2 at +0x29e4 and reads option 0x13 for the list | I |
| 0x7000c8a0e0 | clears +0x29e4 and stores option 0x61 at +0x29e0 | I |
| 0x7000c8a110 | calls f_7000c8d980 then sets mode 5 and option 0x61 | I |
| 0x7000c8a170 | matches stadium names with strcasecmp and fills the +0x29e8 list | C |
| 0x7000c8aae4 | checks +0x18c equals 1 then calls f_70006629d0 and f_7000662934 | I |
| 0x7000c8acac | switches on option 0x13 (1 or 5) and calls f_70009d5320 | I |
| 0x7000c8b06c | sets options 0 and 0x13 via f_7001824c18 then f_70007a9574 | I |
| 0x7000c8b0c8 | sets option 0, calls f_700076c990 with 0x48, then f_70007a9574 | I |
| 0x7000c8b124 | calls f_700076c6b0 then f_70007a9464, returns 0 | I |
| 0x7000c8b140 | when +0x29e4 is 4, resets the +0x350 object via f_7001824e54 | I |
| 0x7000c8b1c4 | returns 2 or 0 from state +0x630 and byte +0x634 | I |
| 0x7000c8b200 | calls f_700076d3c0 then branches on state +0x630 | I |
| 0x7000c8ba38 | dispatches screen vtable +0x10 and reads field +0xc0, returns 2 | I |
| 0x7000c8bab4 | returns whether the screen field +0xc0 equals 4 | I |
| 0x7000c8bae0 | if option 0x13 is 6, checks the DiamondDynasty screen and calls f_70008c9ec8 | C |
| 0x7000c8bba4 | reads list count at +0xd00 and calls f_70008f2598 | I |
| 0x7000c8bbf0 | returns whether f_70008e41d0 returned non-null | I |
| 0x7000c8bc10 | large list rebuild: reads option table, calls f_700076cf48 and f_700076c060 | I |
| 0x7000c8c290 | guarded static init: f_70008c9788 then __cxa_guard_release | C |
| 0x7000c8c500 | when +0x29e4 is 5, refreshes the stadium list via f_70008c9788 | I |
| 0x7000c8c650 | returns true when state +0x630 is 6, via f_70008e1cd4 | I |
| 0x7000c8c704 | when byte +0x29e9 is set, calls f_700076d66c then f_7000abd38c | I |
| 0x7000c8c760 | parses an id with atoi and opens the CoOp lobby flow | C |
| 0x7000c8c82c | when screen field +0xc0 is 4, calls lobby f_7000b70898 then f_7000b73860 | I |
| 0x7000c8c8a0 | same lobby check plus returns the byte at +0x29ea | I |
| 0x7000c8c930 | returns whether the screen field +0xc0 equals 3 | I |
| 0x7000c8c958 | returns the f_70008e16f0 boolean when a screen exists | I |
| 0x7000c8c97c | gets an object via f_7000aa60e4 then dispatches its +0xc0 vtable slot | I |
| 0x7000c8ca0c | guarded static init: f_70005485d0 under __cxa_guard_acquire and release | C |
| 0x7000c8cab4 | branches on screen field +0xc0, calls f_7000aa56c0 and f_700089aa98 | I |
| 0x7000c8d2a0 | constructor: base f_7000c7bd20, clears +0x29e0 and +0x29e8 | I |
| 0x7000c8d2dc | destructor: calls f_7000c8d2d8 then frees the object | I |
| 0x7000c8d3a4 | resolves the object via f_7000aa60e4 then tail f_7000c7c4e0 | I |
| 0x7000c8d4ac | reads option 0x13 then applies f_700074c0bc and f_70007698d8 | I |
| 0x7000c8d690 | when option 0x13 is 6, checks the DiamondDynasty screen via f_70009062fc | C |
| 0x7000c8d80c | validates a stadium choice via f_70004a27b0 then applies f_700074c10c | I |
| 0x7000c8d8d4 | dispatches screen vtable +0x10 then refreshes via f_70008c9788 | I |
| 0x7000c8d980 | rebuilds the +0x29e8 list from option 0x1 and calls f_7000c8d690 | I |
| 0x7000c8e934 | constructor: base f_7000cd9318, clears +0x778 through +0x790 | I |
| 0x7000c8e9c0 | destructor: calls f_7000c8e9bc then frees the object | I |
| 0x7000c8eff0 | parses an id with atoi and looks it up via f_7000aa60e4 | I |
| 0x7000c8f040 | constructor: base f_7000ab258c, installs vtable, tail f_7000ab2648 | I |
| 0x7000c8f074 | destructor: calls f_7000c8f070 then frees the object | I |
| 0x7000c8f7fc | parses with atoi, applies f_70005e6b40, returns the f_7000a64ba0 out value | I |
| 0x7000c8f8c0 | constructor: zeroes +0x98 and installs the vtable | I |
| 0x7000c8f8f8 | destructor: calls f_7000c8f8f4 then frees the object | I |
| 0x7000c9023c | constructor: clears +0xd8 and three pointer pairs, installs vtable | I |
| 0x7000c90280 | vtable slot 0: releases the +0xd0 subobject then f_70007e10f0 | I |
| 0x7000c90304 | destructor: calls f_7000c90280 then frees the object | I |
| 0x7000c90328 | slot 6 update: memmoves the +0x2d8 string list, rebuilds via f_700154104c | I |
| 0x7000c923a8 | returns 0, an empty stub | H |
| 0x7000c923b0 | reads a 16-bit id and compares it with byte +0x9b | I |
| 0x7000c92694 | clears flag +0x9d and returns whether it was set | I |
| 0x7000c92910 | checks f_70008898c4 then writes the magic sentinel 0xdeaddeafdeeddeed | I |
| 0x7000c92968 | clears flag +0x308 and returns whether it was set | I |
| 0x7000c92abc | checks object at +0x7e8 with state +0x5c equal 3 | I |
| 0x7000c92f70 | when the +0xfd0 pointer is set, calls f_7000a6fd10 then f_7000a76130 | I |
| 0x7000c93020 | calls f_7000c951d0 with the +0x698 list then f_7000a6f910 | C |
| 0x7000c931d4 | calls f_70008dc780 when the +0xfd0 pointer is set | I |
| 0x7000c931fc | parses an id with atoi and applies f_70005e6b40 | I |
| 0x7000c93290 | parses a value with atoi then calls f_70005e6b40 | I |
| 0x7000c932f0 | constructor: installs vtable and clears +0x98 through +0x140 | I |
| 0x7000c93370 | slot 0 dtor: frees the +0x158 list via f_70008d8f78 | I |
| 0x7000c934d4 | destructor: calls f_7000c93370 then frees the object | I |
| 0x7000c95e00 | big routine comparing key +0x8 with x1 and +0x1c ordering | I |
| 0x7000c973b4 | combines flag bytes +0x9a and +0x9b into a result code | I |
| 0x7000c975d0 | sets flag +0x309 to 1 on the current screen | I |
| 0x7000c97650 | queries the +0xfd0 object then stores a result byte at +0x9c | I |
| 0x7000c978f4 | returns true when +0xa4 and +0x9c are both zero | I |
| 0x7000c9790c | sets flag +0x30a to 1 on the current screen | I |
| 0x7000c9792c | sets flag +0x308 to 1 on the current screen | I |
| 0x7000c9795c | sets flag +0x9d and decrements the +0xa4 counter | I |
| 0x7000c97978 | parses a value with atoi then calls f_70005e6b40 | I |
| 0x7000c979d8 | calls f_7000e23ca0 with x0=2, x2=1 and limit 0x64 | I |
| 0x7000c97a14 | parses a value with atoi then calls f_70005e6b40 | I |
| 0x7000c97a9c | decrements +0xa4 when flag +0x9d and float +0xa8 allow | I |
| 0x7000c97ad4 | constructor: stores a double constant at +0xa4, installs vtable | I |
| 0x7000c97b50 | slot 0 dtor: releases the +0x118 resource via f_70015410b4 | I |
| 0x7000c97cac | destructor: calls f_7000c97b50 then frees the object | I |
| 0x7000c98078 | requires the +0xed8 list size at least 4, then big rebuild | I |
| 0x7000c99a58 | computes an element count from +0xd0 pointers and sets +0x98 | I |
| 0x7000c99a98 | sets mode 2 at +0xa8 then calls the MovieSprite updater | C |
| 0x7000c99ab8 | sets mode 1 at +0xa8 then calls the MovieSprite updater | C |
| 0x7000c99ad8 | calls the MovieSprite updater when mode +0xa8 is zero | C |
| 0x7000c99b1c | parses a value with atoi and stores it at +0xb0 | I |
| 0x7000c99b68 | calls f_70008dc780 twice and returns 0 | I |
| 0x7000c99bd4 | if flag +0x9a is set, calls the MovieSprite updater and returns it | C |
| 0x7000c99c08 | returns field +0x1d0 of the current screen | I |
| 0x7000c99c28 | one-shot init: sets qword +0x9c to 3/1.0f and flag +0x9b | I |
| 0x7000c99c4c | returns 0 if +0x9c is zero, else 1 or 2 by +0xa8 | I |
| 0x7000c99c70 | decrements counter dword +0x9c while flag +0x9b set, returns pair | I |
| 0x7000c99ca8 | constructor: calls f_70007e0f90, inits +0x98, +0x9c and +0xac | I |
| 0x7000c99d10 | destructor: sets vtable, releases member +0xd0, calls base dtor f_70007e10f0 | I |
| 0x7000c99e04 | deleting destructor: calls 0x7000c99d10 then operator delete | I |
| 0x7000c9b3d0 | formats a value: range-checks 30..94 then tails f_7000416b40 | I |
| 0x7000c9b4d0 | format helper: range-checks input, calls f_7001824b74(0x13), tails f_7000416b40 | I |
| 0x7000c9b5ac | lookup: indexes dword table at +0xcc4 by f_700185bcf0 result minus 5 | I |
| 0x7000c9b608 | validates value in 30..94 and forwards to a sub-formatter | I |
| 0x7000c9b678 | clears the 0x29e8-byte state block at +0x29e0 via memset | I |
| 0x7000c9b6d8 | deleting destructor: calls 0x7000c9b6d4 then operator delete | I |
| 0x7000c9b6fc | menu hook: calls f_7000c7be28 then tails f_7000c9b740 when set | I |
| 0x7000c9c250 | clears dword +0x28 of object at +0xda8, reads word +0x29e4 | I |
| 0x7000c9c3f0 | returns true when f_7001825c20's result equals zero | I |
| 0x7000c9c410 | selects word from +0x29e4/+0x29e6 by flag +0x29e0, stores +0x29f2 | I |
| 0x7000c9c4ec | ORs two state queries; clears +0x68 when both are false | I |
| 0x7000c9c658 | resets animation state: clears flag +0x40 and zeroes +0x28 pair | I |
| 0x7000c9c75c | forwards dword at +0x3c to f_700185c420 | I |
| 0x7000c9c764 | returns field +0x3c when lookup of 0x13 equals 5, else 2 | I |
| 0x7000c9c7b4 | parses argument with atoi and applies it as dword +0x38 | C |
| 0x7000c9c7f8 | invokes callback at +0x30 with args +0x3c and +0x28 | I |
| 0x7000c9c89c | initialises selection box: sets +0x8=1, zeroes +0x10 and +0x18 | I |
| 0x7000c9cc00 | builds display text with snprintf, substituting EMPTY for blank fields | C |
| 0x7000c9d014 | clears the 0x140-byte block at +0xc218 | I |
| 0x7000c9d058 | deleting destructor: calls 0x7000c9d054 then operator delete | I |
| 0x7000c9d1dc | constructor: stores vtable f_70007e0f90()+0x468 at +0x0 | I |
| 0x7000c9d210 | deleting destructor: calls 0x7000c9d20c then operator delete | I |
| 0x7000c9d340 | clears qword slots +0xf28 and +0xf30 | I |
| 0x7000c9d35c | forwards pointer field +0xdf0 to f_70004b8f34 | I |
| 0x7000c9d38c | bool property setter over +0xdf0, flags masked, to f_70004b8f64 | I |
| 0x7000c9d3e8 | clears qword slots +0xf38 and +0xf40 | I |
| 0x7000c9d404 | forwards pointer field +0xe00 to f_70004b8f34 | I |
| 0x7000c9d45c | clears qword slots +0xf48 and +0xf50 | I |
| 0x7000c9d478 | forwards pointer field +0xe10 to f_70004b8f34 | I |
| 0x7000c9d4d0 | clears qword slots +0xf58 and +0xf60 | I |
| 0x7000c9d4ec | forwards pointer field +0xe20 to f_70004b8f34 | I |
| 0x7000c9d51c | bool property setter over +0xe20 to f_70004b900c | I |
| 0x7000c9d550 | three-argument forwarder over +0xe20 to f_70004b9054 | I |
| 0x7000c9d5b4 | clears qword slots +0xf68 and +0xf70 | I |
| 0x7000c9d5d0 | forwards pointer field +0xe30 to f_70004b8f34 | I |
| 0x7000c9d628 | clears qword slots +0xf78 and +0xf80 | I |
| 0x7000c9d644 | forwards pointer field +0xe40 to f_70004b8f34 | I |
| 0x7000c9d69c | clears qword slots +0xf88 and +0xf90 | I |
| 0x7000c9d6b8 | forwards pointer field +0xe50 to f_70004b8f34 | I |
| 0x7000c9d710 | clears qword slots +0xf98 and +0xfa0 | I |
| 0x7000c9d72c | forwards pointer field +0xe60 to f_70004b8f34 | I |
| 0x7000c9d784 | clears qword slots +0xfa8 and +0xfb0 | I |
| 0x7000c9d7a0 | forwards pointer field +0xe70 to f_70004b8f34 | I |
| 0x7000c9d7f8 | clears qword slots +0xfb8 and +0xfc0 | I |
| 0x7000c9d814 | forwards pointer field +0xe80 to f_70004b8f34 | I |
| 0x7000c9d844 | bool property setter over +0xe80 to f_70004b900c | I |
| 0x7000c9d878 | three-argument forwarder over +0xe80 to f_70004b9054 | I |
| 0x7000c9d8dc | clears qword slots +0xfc8 and +0xfd0 | I |
| 0x7000c9d8f8 | forwards pointer field +0xe90 to f_70004b8f34 | I |
| 0x7000c9d950 | clears qword slots +0xfd8 and +0xfe0 | I |
| 0x7000c9d96c | forwards pointer field +0xea0 to f_70004b8f34 | I |
| 0x7000c9d9c4 | clears qword slots +0xfe8 and +0xff0 | I |
| 0x7000c9d9e0 | forwards pointer field +0xeb0 to f_70004b8f34 | I |
| 0x7000c9da38 | clears qword slots +0xff8 and +0x1000 | I |
| 0x7000c9da54 | forwards pointer field +0xec0 to f_70004b8f34 | I |
| 0x7000c9da84 | bool property setter over +0xec0 to f_70004b8f64 | I |
| 0x7000c9dab8 | three-argument forwarder over +0xec0 to f_70004b8fa0 | I |
| 0x7000c9db14 | clears qword slots +0x8 and +0x10 | I |
| 0x7000c9db30 | forwards pointer field +0xed0 to f_70004b8f34 | I |
| 0x7000c9db88 | clears qword slots +0x18 and +0x20 | I |
| 0x7000c9dba4 | forwards pointer field +0xee0 to f_70004b8f34 | I |
| 0x7000c9dbd4 | bool property setter over +0xee0 to f_70004b900c | I |
| 0x7000c9dc08 | three-argument forwarder over +0xee0 to f_70004b9054 | I |
| 0x7000c9dc6c | clears qword slots +0x28 and +0x30 | I |
| 0x7000c9dc88 | forwards pointer field +0xef0 to f_70004b8f34 | I |
| 0x7000c9dcb8 | bool property setter over +0xef0 to f_70004b900c | I |
| 0x7000c9dcec | three-argument forwarder over +0xef0 to f_70004b9054 | I |
| 0x7000c9dd50 | clears qword slots +0x38 and +0x40 | I |
| 0x7000c9dd6c | forwards pointer field +0xf00 to f_70004b8f34 | I |
| 0x7000c9ddc4 | clears qword slots +0x48 and +0x50 | I |
| 0x7000c9dde0 | forwards pointer field +0xf10 to f_70004b8f34 | I |
| 0x7000c9de38 | clears qword slots +0x58 and +0x60 | I |
| 0x7000c9de54 | forwards pointer field +0xf20 to f_70004b8f34 | I |
| 0x7000c9de84 | bool property setter over +0xf20 to f_70004b8f64 | I |
| 0x7000c9deb8 | bool property setter over +0xf20 to f_70004b900c | I |
| 0x7000c9deec | three-argument forwarder over +0xf20 to f_70004b9054 | I |
| 0x7000c9df50 | clears qword slots +0x68 and +0x70 | I |
| 0x7000c9df6c | forwards pointer field +0xf30 to f_70004b8f34 | I |
| 0x7000c9dfc4 | clears qword slots +0x78 and +0x80 | I |
| 0x7000c9dfe0 | forwards pointer field +0xf40 to f_70004b8f34 | I |
| 0x7000c9e010 | bool property setter over +0xf40 to f_70004b8f64 | I |
| 0x7000c9e044 | bool property setter over +0xf40 to f_70004b900c | I |
| 0x7000c9e078 | three-argument forwarder over +0xf40 to f_70004b9054 | I |
| 0x7000c9e0dc | clears qword slots +0x88 and +0x90 | I |
| 0x7000c9e120 | clears qword slots +0x98 and +0xa0 | I |
| 0x7000c9e13c | forwards pointer field +0xf60 to f_70004b8f34 | I |
| 0x7000c9e16c | bool property setter over +0xf60 to f_70004b900c | I |
| 0x7000c9e1a0 | three-argument forwarder over +0xf60 to f_70004b9054 | I |
| 0x7000c9e1dc | forwards pointer field +0xf60 to f_70004b90d0 | I |
| 0x7000c9e23c | clears qword slots +0xa8 and +0xb0 | I |
| 0x7000c9e258 | forwards pointer field +0xf70 to f_70004b8f34 | I |
| 0x7000c9e2b0 | clears qword slots +0xb8 and +0xc0 | I |
| 0x7000c9e2cc | forwards pointer field +0xf80 to f_70004b8f34 | I |
| 0x7000c9e324 | clears qword slots +0xc8 and +0xd0 | I |
| 0x7000c9e340 | forwards pointer field +0xf90 to f_70004b8f34 | I |
| 0x7000c9e370 | three-argument forwarder over +0xf90 to f_70004b8fa0 | I |
| 0x7000c9e3a4 | bool property setter over +0xf90 to f_70004b900c | I |
| 0x7000c9e3d8 | three-argument forwarder over +0xf90 to f_70004b9054 | I |
| 0x7000c9e43c | clears qword slots +0xd8 and +0xe0 | I |
| 0x7000c9e458 | forwards pointer field +0xfa0 to f_70004b8f34 | I |
| 0x7000c9e488 | bool property setter over +0xfa0 to f_70004b900c | I |
| 0x7000c9e4bc | three-argument forwarder over +0xfa0 to f_70004b9054 | I |
| 0x7000c9e520 | clears qword slots +0xe8 and +0xf0, then tails f_7000c9e550 | I |
| 0x7000c9e630 | TeamSelect handler: f_7000df0e34 prologue, branches on arg 1 | C |
| 0x7000c9e754 | clears qword slots +0x200 and +0x208 | I |
| 0x7000c9e770 | forwards pointer field +0xfc0 to f_70004b8f34 | I |
| 0x7000c9e7a0 | bool property setter over +0xfc0 to f_70004b900c | I |
| 0x7000c9e7d4 | three-argument forwarder over +0xfc0 to f_70004b9054 | I |
| 0x7000c9e838 | clears qword slots +0x210 and +0x218 | I |
| 0x7000c9e854 | forwards pointer field +0xfd0 to f_70004b8f34 | I |
| 0x7000c9e884 | bool property setter over +0xfd0 to f_70004b900c | I |
| 0x7000c9e8b8 | three-argument forwarder over +0xfd0 to f_70004b9054 | I |
| 0x7000c9e91c | clears qword slots +0x220 and +0x228 | I |
| 0x7000c9e938 | bool property setter over +0xfe0 to f_70004b8f64 | I |
| 0x7000c9e994 | clears qword slots +0x230 and +0x238 | I |
| 0x7000c9e9b0 | forwards pointer field +0xff0 to f_70004b8f34 | I |
| 0x7000c9ea08 | forwards pointer field +0x0 to f_70004b8f34 | I |
| 0x7000c9ea38 | bool property setter over +0x0 to f_70004b8f64 | I |
| 0x7000c9ea94 | clears qword slots +0x250 and +0x258 | I |
| 0x7000c9eab0 | forwards pointer field +0x10 to f_70004b8f34 | I |
| 0x7000c9eb08 | clears qword slots +0x260 and +0x268 | I |
| 0x7000c9eb24 | forwards pointer field +0x20 to f_70004b8f34 | I |
| 0x7000c9eb7c | clears qword slots +0x270 and +0x278 | I |
| 0x7000c9ebc0 | clears qword slots +0x280 and +0x288 | I |
| 0x7000c9ebdc | forwards pointer field +0x40 to f_70004b8f34 | I |
| 0x7000c9ec0c | bool property setter over +0x40 to f_70004b8f64 | I |
| 0x7000c9ec68 | clears qword slots +0x290 and +0x298 | I |
| 0x7000c9ec84 | forwards pointer field +0x50 to f_70004b8f34 | I |
| 0x7000c9ecb4 | bool property setter over +0x50 to f_70004b900c | I |
| 0x7000c9ece8 | three-argument forwarder over +0x50 to f_70004b9054 | I |
| 0x7000c9ed24 | queries f_70018c90e0, resets via f_70018c90f0, then game-state checks | I |
| 0x7000c9eeb4 | returns a value when state byte at +0x970 is zero | I |
| 0x7000c9ef2c | forwards state byte at +0x970 to f_700065f590 with 0 | I |
| 0x7000c9f2e4 | calls f_70007c84e8 and returns 0 | I |
| 0x7000c9f2fc | calls f_70007c8674 and returns 0 | I |
| 0x7000c9f314 | static init: iterates list +0xc88 calling virtual with 1 under guard | I |
| 0x7000c9f3b0 | static init: iterates list +0xc88 calling virtual with 0 under guard | I |
| 0x7000c9f44c | tests a feature flag via f_70005398c0 and inverts the result | I |
| 0x7000c9f470 | constructor: stores vtable f_7000ab40f4()+0x5d8, tails f_7000ab41f8 | I |
| 0x7000c9f4a4 | deleting destructor: calls 0x7000c9f4a0 then operator delete | I |
| 0x7000c9f75c | returns 1 when byte at +0x3b8 is 1 or 2 | I |
| 0x7000c9f770 | parses argument with atoi and applies it via f_700077b3c0 | C |
| 0x7000c9f83c | resets record: stores byte +0x3b9, clears 0x320 bytes at +0x98 | I |
| 0x7000c9f8dc | parses argument with atoi and refills the 0x320-byte record | C |
| 0x7000c9fa08 | looks up a word with f_70008bb110 and compares with byte +0x3bb | I |
| 0x7000c9ff14 | constructor: sets vtable, clears the 0x325-byte object via memset | I |
| 0x7000c9ff50 | reset: clears +0x3b8, stores +0x3b9, tails f_70007df4cc | I |
| 0x7000ca0008 | deleting destructor: calls f_70007e10f0 then operator delete | I |
| 0x7000ca018c | parses argument with atoi and dispatches through f_70007815f0 | C |
| 0x7000ca0534 | clears the 0x6838-byte block at +0x68d0 | I |
| 0x7000ca05d0 | rebuilds the 0x6838-byte block at +0x68d0 via f_70006b3ac0 | I |
| 0x7000ca0778 | teardown: calls f_70007df4d0 then clears 0x6838 bytes at +0x98 | I |
| 0x7000ca07a4 | deleting destructor: calls f_70007e10f0 then operator delete | I |
| 0x7000ca0ab0 | reads a word via f_70008bb110 then updates through f_7000ab1504 | I |
| 0x7000ca0ba0 | returns 2 when f_7000c7d280 reports its state bit | I |
| 0x7000ca0bc0 | queries f_700088fec0 for an object, then calls f_70004bb8e0 | I |
| 0x7000ca0c6c | returns the inverse boolean of f_7000c7d830 | I |
| 0x7000ca0c88 | queries a dword, formats it with snprintf, stores the result | C |
| 0x7000ca0f8c | calls f_7000c7c52c and returns 0 | I |
| 0x7000ca1114 | reads block +0x2a28, calls f_7000c7e590 then f_70005e6b40 | I |
| 0x7000ca1220 | sets team association kind 1 via f_7000c7bf50 | C |
| 0x7000ca1244 | sets team association kind 2 via f_7000c7bf50 | C |
| 0x7000ca1268 | sets team association kind 3 via f_7000c7bf50 | C |
| 0x7000ca1298 | clears +0x28d0 and classifies byte +0x2a08 by range 1..5 | I |
| 0x7000ca12b8 | forwards state byte at +0x970 to f_700065f590 with 0 | I |
| 0x7000ca12e0 | checks whether field +0xe0 of object from f_7000d74bd4 equals 1 | I |
| 0x7000ca1328 | copies looked-up record byte +0x10 into state +0x2a09 | I |
| 0x7000ca1364 | writes byte +0x2a09 into the looked-up record's +0x10 | I |
| 0x7000ca13e0 | parses argument, rebuilds roster list, calls f_7000ca4880 then f_7000ca1bb0 | C |
| 0x7000ca1bb0 | sets mode bytes +0x29d0=6 and +0x2a08=1, allocates via operator new | I |
| 0x7000ca1d6c | rebuilds league block at +0x3e08 then calls f_7000ca1bb0 | I |
| 0x7000ca1da4 | clears word +0x3e08 when its flag bit is unset | I |
| 0x7000ca1e00 | builds a league key via f_7000ca40a8 and memcmps it | C |
| 0x7000ca1f10 | iterates the 0x18-stride vector +0x2a10..+0x2a18 calling f_7000ca3f50 | I |
| 0x7000ca2160 | selection change: bounds-checks +0x3e00 then calls f_7000ca3e10 | I |
| 0x7000ca22d0 | returns whether list +0x2a10..+0x2a18 holds at least one entry | I |
| 0x7000ca22f8 | returns whether the list has 4+ entries and byte +0x2a28 | I |
| 0x7000ca2348 | parses an index with atoi and applies it through f_7000ca3e10 | C |
| 0x7000ca23e4 | parses an argument and targets list state at +0x2a28 | C |
| 0x7000ca24b0 | looks up a word with f_70008bb110 and applies it at +0x2a28 | I |
| 0x7000ca2534 | looks up a word with f_70008bb110 then updates +0x2a28 state | I |
| 0x7000ca25e0 | parses argument then runs the entry-update path with f_7000ca3f50 | C |
| 0x7000ca26f4 | queries a word then runs the update path with f_7000ca3f50 | I |
| 0x7000ca27c4 | clamps table index +0x2a2c against +0x3e00 and tests +0x2a30==0x3c | I |
| 0x7000ca302c | large virtual handler: f_7000df0e34 guard then rebuilds the entry list | H |
| 0x7000ca394c | copies 255 characters from +0x744 with strncpy and maps a value | C |
| 0x7000ca3a2c | resets member qwords +0xb0..+0xf8 and copies a short name | C |
| 0x7000ca3ba0 | constructor: sets vtable, clears +0x3e18, calls f_70008a8954 | I |
| 0x7000ca3cb0 | resolves a non-empty name via f_7001819d80 and returns 1 | I |
| 0x7000ca3d00 | destructor: sets vtable, tests +0x3e08 flag, calls f_7000c7be24 | I |
| 0x7000ca3dc4 | deleting destructor: calls 0x7000ca3d00 then operator delete | I |
| 0x7000ca3e10 | selects the list entry at +0x2a28 by index and refreshes it | I |
| 0x7000ca3f50 | rebuilds an entry's widgets through the f_7000de family | I |
| 0x7000ca40a8 | clears 0xc00 bytes at +0x840 and builds a league id string | C |
| 0x7000ca419c | reads x1 fields and tail-forwards construction to f_7000ca4894 | I |
| 0x7000ca4894 | vector resize: compares (end-begin)>>2 with count, allocs and memmoves | I |
| 0x7000ca49e0 | vector insert: allocates new storage from begin/end, tail-calls f_7000ca4cf8 | I |
| 0x7000ca4cf8 | vector reallocation using (end-begin)>>2 with memcpy and memmove | I |
| 0x7000ca51e8 | reads script parameter and stores its byte at +0x10c9 | I |
| 0x7000ca522c | parses a script parameter then rebuilds fields near +0x1008 | I |
| 0x7000ca57a4 | guards on +0x950 sign bit and +0xff4, then rebuilds list | I |
| 0x7000ca5af0 | bails when +0x1000 pointer null or nibble at +0x95c zero | I |
| 0x7000ca5e04 | returns byte at +0x1008, or 0 when it equals 6 | I |
| 0x7000ca5e9c | branches on byte +0x1008 (5 or 6) then builds f_7000df0950 result | I |
| 0x7000ca644c | opens a list with f_7000df0e34 then walks it via df0xxx accessors | I |
| 0x7000ca6b74 | float comparator on fields at +0x8, returns 1 when first <= second | I |
| 0x7000ca73e4 | constructor: base f_70007e0f90 then installs vtable pointer at +0 | I |
| 0x7000ca782c | dispatches command 0..3 through byte table +0xe68 to coach handlers | I |
| 0x7000ca7900 | clears +0xff4 and qsorts a list when +0x1008 flag is clear | I |
| 0x7000ca7bfc | clears +0x8a8 then tears down object from +0x1c8 | I |
| 0x7000ca7c5c | indexes 8-byte slot array at +0x98 and dispatches its handler | I |
| 0x7000ca7d20 | loads object into a local then acts on +0x950, tail f_70007e10f0 | I |
| 0x7000ca85cc | destructor: calls f_70007e10f0 then frees this | I |
| 0x7000ca8770 | returns low byte of f_700068ff20 result | I |
| 0x7000ca8788 | returns whether f_7000717984() is below f_70007695b8() | I |
| 0x7000ca87b4 | returns bit 0 of f_700067d35c() | I |
| 0x7000ca87cc | returns 1 if f_700076963c else compares two further calls | I |
| 0x7000ca8828 | returns bit 0 of f_7000763300() | I |
| 0x7000ca8840 | returns bit 0 of f_7000762240() | I |
| 0x7000ca8860 | queries option 0x14 with f_7001824b74 and tests result against 8 | I |
| 0x7000ca8934 | resolves an object through f_70008898c4 and tests byte +0x7e92 | I |
| 0x7000ca8994 | when byte +0x16ce9 set, calls f_70007aa010(this+0xc80, 0x36) | I |
| 0x7000ca8c80 | constructor: installs vtable from f_7000c865ec and zeroes +0x16ce9 | I |
| 0x7000ca8d00 | clears flag +0x16ce9 and rebuilds object, tail f_7000c867e4 | I |
| 0x7000ca8de0 | destructor: calls f_7000c86730 then frees this | I |
| 0x7000ca93f0 | reads script parameter and stores it near +0x29e2 | I |
| 0x7000ca94a0 | parses string argument with atoi and applies it via f_700076c200 | I |
| 0x7000ca9570 | parses a script argument into fields near +0x59a8 | I |
| 0x7000ca99d0 | when flag +0x5a20 set, sorts and calls f_7000c9c330 TeamSelect_ToAdvance | C |
| 0x7000ca9ee8 | reads a value then calls f_7001824c18(0x1b, value) | I |
| 0x7000ca9f2c | forwards 16-bit field +0x29e2 to f_7001824c18(0x1b) and f_700185c110 | I |
| 0x7000ca9f90 | parses arg and forwards +0x29e2 to f_70007accbc, returns 2 | I |
| 0x7000caa02c | if f_70007accbc finds an object, calls f_70007ad8fc(obj,1) | I |
| 0x7000caa064 | if f_70007accbc finds an object, calls f_70007ad8fc(obj,0) | I |
| 0x7000caa5f4 | sets flags at +0x59a8+0x78, +0x58b8 and +0x5a18 to 1 | I |
| 0x7000caa760 | marks the save dirty through SaveUtil f_70004dda60 then f_70004dde54 | C |
| 0x7000caa880 | builds GM_DATA rows, seeding floats with -1.0 and calling f_7000cab2e0 | I |
| 0x7000caadb0 | returns 0x1d when field +0x74 equals a computed value | I |
| 0x7000cab15c | destructor: calls f_7000c9b6d4 then frees this | I |
| 0x7000cab2e0 | grows a vector from begin/end at +0 via f_7000cab450 | I |
| 0x7000cab5c4 | parses int argument into +0xa0 through f_7000cac100, returns 2 | I |
| 0x7000cac100 | clears a buffer and fills entries in a loop via f_700183bb94 | I |
| 0x7000cac3d0 | stores script int as pair at +0x98 and +0x9c | I |
| 0x7000cac47c | constructor: memsets 0x4a9 bytes at +0x1040 then tail f_7000cac100 | I |
| 0x7000cacb74 | memsets a buffer described by pointer and length at x2 | I |
| 0x7000cacbdc | destructor: calls f_70007e10f0 then frees this | I |
| 0x7000cacd60 | checks option keys 0x24 and 0x26, then reads +0x578 | I |
| 0x7000cace10 | queries option 0x96, stores byte at +0x574 and sorts 0x960 bytes | I |
| 0x7000cacf0c | stores script int argument at +0x570 | I |
| 0x7000cacf4c | stores script int argument at +0x578 | I |
| 0x7000cad9f0 | constructor: installs vtable and copies +0xa80 pointer to +0x560 | I |
| 0x7000cada7c | when low byte of +0x578 is not 0x95, tail-calls f_7000cace10 | I |
| 0x7000cadb80 | sort comparator on ints at +0x8, tail f_70007e10f0 | I |
| 0x7000cadbac | destructor: calls f_70007e10f0 then frees this | I |
| 0x7000cadee4 | gets a list element via f_7000df0e34 and reads it | I |
| 0x7000cadfa4 | compares argument string with text at +0x896 using strcasecmp | I |
| 0x7000cae03c | matches argument against +0x896 then calls RStick_Up/RStick_Down handlers | C |
| 0x7000cae35c | constructor: zeroes +0x98..+0xb8 then tail f_7000cae600 | I |
| 0x7000cae600 | reads count at +0x6c0+0x38 and loops building rows | I |
| 0x7000cae700 | frees buffer at +0xb8, zeroes it, tail teardown f_70007df4d0 | I |
| 0x7000cae968 | destructor: calls f_70007e10f0 then frees this | I |
| 0x7000caed54 | walks a list via f_7000df0e34 and tests byte at +0x34 | I |
| 0x7000caf204 | zeroes 0x2a0 bytes of an object, tail memset | I |
| 0x7000caf3f8 | parses int argument then updates fields via f_700180ef20/f_700180f368 | I |
| 0x7000caf4d0 | clears 0x4510 bytes at +0x98 then rebuilds via f_7000caf850 | I |
| 0x7000caf850 | fills a table, comparing names and formatting floats with %1.2f | I |
| 0x7000cb0094 | view slot 8 walks the list with f_7000df0e34 and calls f_7000caed54 | I |
| 0x7000cb0470 | copies at most 0xff chars, terminates, then strcat | I |
| 0x7000cb04a4 | constructor: zeroes +0x98..+0xa8 and installs vtable | I |
| 0x7000cb04e0 | destructor: calls f_7000cb04dc then frees this | I |
| 0x7000cb0504 | stores 0x1900 at +0xa4 and f_700185be70 result at +0xa0 | I |
| 0x7000cb05c4 | looks up option 0x13 and stores 0x1918 or a default | I |
| 0x7000cb069c | allocates the +0x98 buffer when null then tail f_7000cb0504 | I |
| 0x7000cb0800 | frees buffer at +0x98 and tail-calls f_70007df4d0 | I |
| 0x7000cb0b54 | walks the list with f_7000df0e34 ending in f_7000df0f50 | I |
| 0x7000cb0c24 | large handler: parses two 16-bit args via f_7001812190 then dispatches | I |
| 0x7000cb14f0 | parses args with f_7001812190, clears table, fills via f_700181a6bc | I |
| 0x7000cb18a4 | indexes dword array +0x138 by byte +0xa0 and tests it | I |
| 0x7000cb1990 | advances byte cursor at +0xa0 wrapping at 0x10, clears +0x9c | I |
| 0x7000cb19b4 | decrements byte cursor at +0xa0 wrapping to 0x10, clears +0x9c | I |
| 0x7000cb1c24 | constructor: zeroes +0x98..+0xa8 and stores allocation at +0x130 | I |
| 0x7000cb2004 | teardown: resets fields when arg non-negative, tail f_70007df4d0 | I |
| 0x7000cb20c0 | reads 16-bit id at x8 and counts matches via f_7001843da0 | I |
| 0x7000cb217c | destructor: calls f_70007e10f0 then frees this | I |
| 0x7000cb2300 | builds a roster view from fields +0xf2 and +0x1a6 | I |
| 0x7000cb2654 | reads a script byte and forwards it to f_7001824c18(0x1b) | I |
| 0x7000cb2790 | reads script byte, calls f_7001824c18(0x1b) then f_70008a7b70 | I |
| 0x7000cb28a4 | accepts 16-bit arg up to 0x1d then rebuilds strings with EMPTY | I |
| 0x7000cb2a4c | reads 16-bit arg and calls f_70007567f0 with it | I |
| 0x7000cb2bd0 | loops 0x13 entries at +0xf2 comparing against f_7001824b74 results | I |
| 0x7000cb2d30 | resolves an object via f_7000cf3e84 then calls f_7000cf46f4 | I |
| 0x7000cb2d94 | resolves via f_7000cf3e84 then calls f_7000cf4530 on +0xa5a | I |
| 0x7000cb3330 | constructor: installs vtable and zeroes 0x12c bytes | I |
| 0x7000cb3370 | destructor: calls f_7000cb336c then frees this | I |
| 0x7000cb38c0 | initialises three pointers at +0..+0x20 to base+0xc29 | I |
| 0x7000cb3bc4 | walks a list via f_7000df0e34 and formats items with f_7000df0f50 | I |
| 0x7000cb3cd4 | when +0xd00 set, resolves a key via f_7000cb5760 and reads it | I |
| 0x7000cb3db0 | largest routine in batch: multi-state update calling f_7000c9dfe0 and view helpers | I |
| 0x7000cb4350 | parses text and int args into fields, returns 2 | I |
| 0x7000cb450c | stores x1 at +0xd20 and links itself into list at +0x3e8 | I |
| 0x7000cb49c8 | stores +0xd20, joins two strings with %s %s, resolves injury key | I |
| 0x7000cb4b98 | returns 2 after checking option 0x13 equals 4 | I |
| 0x7000cb4dd0 | resolves injury-table entry then calls f_700183acb4 on it | I |
| 0x7000cb500c | resolves a key then reads the counter at +0xcf8 | I |
| 0x7000cb5200 | increments index +0xcf8 wrapping at 0x6b and copies to +0xcfc | I |
| 0x7000cb5268 | decrements index +0xcf8 with wrap to 0x6c and copies to +0xcfc | I |
| 0x7000cb52d4 | increments +0xcfc while it stays below the f_7001869ba0 result | I |
| 0x7000cb5314 | decrements +0xcfc when above the f_7001869bb4 result by 2 | I |
| 0x7000cb5358 | resets index +0xcf8 to 2 and stores converted value at +0xcfc | I |
| 0x7000cb53b8 | parses int argument and looks up an injury-table entry, returns bool | I |
| 0x7000cb5830 | constructor: zeroes +0xcf0..+0xd08 and installs vtable | I |
| 0x7000cb589c | handles command 3 by resolving a table entry and updating it | I |
| 0x7000cb599c | switch on action id 1,2,3 calling f_7000cb5adc or f_7000cb3db0 | I |
| 0x7000cb5adc | builds text for entry +0xd08 with %s. %s | I |
| 0x7000cb5db8 | same text build for +0xd08 using f_700184a7f0 | I |
| 0x7000cb6130 | acquires the RosterView Pool, allocates +0xd10 buffer, tail f_7000cb3db0 | C |
| 0x7000cb61d8 | frees buffers at +0xd10 and +0xd18 | I |
| 0x7000cb6218 | destructor: calls f_7000cddcf0 then frees this | I |
| 0x7000cb6f80 | resets output cursor at x4 and enumerates via f_7000def8c8 | I |
| 0x7000cb70a0 | looks up index up to 0xb via f_7000def844 and writes to x3 | I |
| 0x7000cb7544 | teardown: clears 0x7e90-byte table at +0x2a10, sets +0x2a60 flag | I |
| 0x7000cb75e0 | loops roster entries from +0x6c0 calling f_70007359f0 per index | I |
| 0x7000cb7720 | increments index +0x2a5c wrapping at count from +0xef8 | I |
| 0x7000cb7748 | decrements index at +0x2a5c and clamps at zero | I |
| 0x7000cb7908 | clears 0x7e90 and 0x6838-byte tables at +0x2a10/+0x2a48 | I |
| 0x7000cb7948 | returns byte at +0x434 from the pointer in x8 | I |
| 0x7000cb7960 | stores +0x2868, memsets 0xd070 bytes then rebuilds via f_7000def844 | I |
| 0x7000cb7c5c | reads key at +0xef8+0x8, calls f_7000666d38, stores index +0x2a5c | I |
| 0x7000cb7f6c | parses int argument and applies it via f_7000717d50 | I |
| 0x7000cb8064 | checks flag at +0xef8+0x14 then rebuilds list via f_7000c9dba4 | I |
| 0x7000cb838c | constructor: base f_7000ccff20 then memsets 0x168 bytes at +0x2a64 | I |
| 0x7000cb8418 | destructor: f_7000cb7190 then free, tail f_7000cb7194 | I |
| 0x7000cb8440 | stores script int argument at +0x2a54 | I |
| 0x7000cb8480 | stores script int argument at +0x2a58 | I |
| 0x7000cb84c0 | advances cursor byte +0x2868, reads +0x2a54, calls f_7000cb7c5c | I |
| 0x7000cb85b0 | rebuilds the draft list with memset 0x188, qsort and count +0x2868 | I |
| 0x7000cb8af8 | returns plus or minus 1 by comparing first char with 0x31 | I |
| 0x7000cb8d5c | constructor: base f_7000ccff20, clears +0x3b6c, memsets 0x168 bytes | I |
| 0x7000cb8e10 | destructor: f_7000cb7190 then free; stores +0x3b60 afterwards | I |
| 0x7000cb8e74 | teardown: clears 0x7e90 and 0x6838-byte tables, tail f_70007df4d0 | I |
| 0x7000cb8f18 | calls f_7001824c18(0x14,1) then f_7000717f8c(0,0) | I |
| 0x7000cb8f44 | runs f_70007b15b0 only when option 0x13 equals 3 | I |
| 0x7000cb9064 | calls f_7000cb75e0 when byte at +0x434 is set | I |
| 0x7000cb9158 | sets x0=1 and calls f_7000717d8c when byte +0x434 is set | I |
| 0x7000cb9188 | constructor: base f_7000ccff20 then memsets 0x168 bytes at +0x2a64 | I |
| 0x7000cb9214 | destructor: calls f_7000cb7190 then frees this | I |
| 0x7000cb967c | grows a container: compares size +0x18 with x3, allocates 0x18-byte slots | I |
| 0x7000cb9790 | clears 0x341c bytes then reports an assignment error via f_7000720980 | C |
| 0x7000cb97f4 | parses int argument then writes it near +0x4b7c | I |
| 0x7000cb9850 | when byte +0x6fe equals 0x0b, writes value at +0x4b7c | I |
| 0x7000cb98c4 | parses int argument and applies it via f_7001824b74 | I |
| 0x7000cb9970 | initialises the +0x4b78 block and enumerates via f_7000def8c8 | I |
| 0x7000cb9a38 | uses the +0x4b7c table and calls f_7000ce4430 | I |
| 0x7000cb9af0 | checks +0x4b78 block validity then calls f_7000cca730 | I |
| 0x7000cb9bf4 | parses an argument with f_70008bb4d0 and updates rows via f_7000ce45b0 | I |
| 0x7000cba010 | checks the 0x1ff bitfield at object+0x70 before refreshing | I |
| 0x7000cba140 | fills the +0x4b78 block while its id stays below 0x7cf | I |
| 0x7000cba960 | looks up index x1+1 in the +0x4b78 block | I |
| 0x7000cbaa0c | forwards to f_7000ce4430 with base+0x760 | I |
| 0x7000cbaa90 | enumerates entries and writes a result when x3 is supplied | I |
| 0x7000cbaba4 | resolves entry x1 in the +0x4b7c table via f_7000ce45b0 | I |
| 0x7000cbac54 | constructor: sets up +0x4b78 and +0xcf8 blocks, tail f_7000cddcf0 | I |
| 0x7000cbacc4 | destructor: calls f_7000cbacc0 then frees this | I |
| 0x7000cbace8 | slot 6 init: acquires RosterView Pool, initialises the +0x4b7c table | C |
| 0x7000cbae20 | rebuilds and sorts the +0x4b78 entry table with bound 0x7d0 | I |
| 0x7000cbb4ac | walks a list via f_7000df0e34 into f_700185cc34 for drawing | I |
| 0x7000cbb810 | clears 0x190 bytes at +0x194 and zeroes pointer fields | I |
| 0x7000cbb87c | sets flag +0x1f4 to 1 then calls f_7000cbc280 | I |
| 0x7000cbb89c | clears flag +0x1f4 then calls f_7000cbc280 | I |
| 0x7000cbb8b8 | parses int argument and applies it via f_70006ec3d4 | I |
| 0x7000cbb994 | reads a script byte and stores it at +0x1e9 | I |
| 0x7000cbba98 | resolves an object then uses +0x578 and f_7000cbec10 | I |
| 0x7000cbbd70 | clears flag +0xc1 then refreshes rows via f_7000cbcdb0 | I |
| 0x7000cbbecc | calls f_700075c35c on object at +0x98 if present | I |
| 0x7000cbbeec | compares cursor bytes +0x1e8/+0x1e9 (limit 0x1d) then refreshes rows | I |
| 0x7000cbc088 | when cursors +0x1e9 and +0x1e8 differ, reads +0xcb0 and rebuilds rows | I |
| 0x7000cbc5e8 | calls f_70007aa380 and returns 0 | I |
| 0x7000cbc600 | parses int argument and forwards it to f_7000cbeed0, the simulator processor | C |
| 0x7000cbc9b0 | constructor: installs vtable, zeroes +0x1d0/+0x1d8 and +0x1ec | I |
| 0x7000cbca6c | destructor: calls f_7000cbca68 then frees this | I |
| 0x7000cbca90 | allocates the +0x1d8 buffer and clears byte at +0x359 | I |
| 0x7000cbcc54 | frees +0x1d8, zeroes the +0x5a8 slot, tail f_70007df4d0 | I |
| 0x7000cbcc98 | clamps value stored through pointer +0x570 against f_7001825e70() | I |
| 0x7000cbcdb0 | builds a formatted row with %d%s%d%s%d from option 0x1c | I |
| 0x7000cbec10 | indexes dword table +0xa0 by x1 (0..0x1d) skipping -1 entries | I |
| 0x7000cbf2f8 | constructor: base f_7000cbfba8, vtable from +0xcb0, tail f_7000cbfbf0 | I |
| 0x7000cbf32c | destructor: calls f_7000cbf328 then frees this | I |
| 0x7000cbf350 | slot 6 init: calls f_700186aa90 on +0x780 then tail f_70007df4d0 | I |
| 0x7000cbf398 | calls f_70007c8da0 and returns 0 | I |
| 0x7000cbf3b0 | zeroes stack structs and formats rows via f_7000480d58 | I |
| 0x7000cbf99c | resolves an object via f_70008a78ac then calls f_7000cbf3b0 | I |
| 0x7000cbfba8 | constructor: base ctor, sets byte +0x98 to 0xff, installs vtable | I |
| 0x7000cbfbf0 | installs vtable from +0x730 and destroys the +0xb0 object | I |
| 0x7000cbfc58 | destructor: calls f_7000cbfbf0 then frees this | I |
| 0x7000cbfc7c | copies *x1 to a stack temp and calls f_7000df0aa0 with +0x738 | I |
| 0x7000cbfcb8 | tests f_7001825110 byte result and branches before calling f_70008e04b0 | I |
| 0x7000cbff90 | reads the +0xda8 object then calls f_70018263f8 and f_7001824f30 | I |

</details>
<details>
<summary>0x7000cc0000 – 0x7000cfffff · 427 functions</summary>

| Address | Role | Tag |
|---|---|---|
| 0x7000cc00f0 | allocates 0x28 and copies a 0x40-byte string with strncpy | I |
| 0x7000cc04dc | virtual refresh: resolves list entry at +0x98 and formats via f_7000df0e34 | I |
| 0x7000cc0924 | constructor: vtable from +0x600, clears +0x98, stores f_700183a6f4 result | I |
| 0x7000cc0c30 | destructor: destroys the base and releases the object at +0x308 | I |
| 0x7000cc0d00 | clears 0x190 bytes at +0x98 then rebuilds via f_70018265ac | I |
| 0x7000cc0e70 | constructor: calls f_7000cc0924 then sets vtable from +0xe00 | I |
| 0x7000cc0ea0 | destructor: calls f_7000cc0b84 then tail frees the object | I |
| 0x7000cc1120 | constructor: zeros +0x12d8 and 0x12c0 bytes, tails f_7000cc158c | I |
| 0x7000cc1190 | formats a label with sprintf and resets the +0x12e8 state block | I |
| 0x7000cc158c | allocates 0x28 via f_70008b84b0 and builds a UI widget | I |
| 0x7000cc1694 | loads the 0x7c58 constant then calls f_70008a1be0 and f_7000cc2358 | I |
| 0x7000cc1970 | walks the linked list at +0x8 freeing nodes via f_7000cc2358 | I |
| 0x7000cc1a00 | inserts an item: allocates via f_70008b84b0, calls f_700072b690 | I |
| 0x7000cc1de0 | writes bool to +0x12e9 from +0x12d8 then calls f_7000cc1e70 | I |
| 0x7000cc1e70 | clears word +0x12ea, tests f_7000725020, calls f_700072b334 | I |
| 0x7000cc2028 | returns whether the object at +0xa0 reports a count <= 3 | I |
| 0x7000cc2054 | returns whether the word field +0x25c equals zero | I |
| 0x7000cc2070 | queries f_7000725020 then clears the +0xe text field | I |
| 0x7000cc2298 | dispatches on x2<1 and updates text via f_7000cc2070 | I |
| 0x7000cc2358 | recursively frees list nodes and their +0x28 child via f_70008b8530 | I |
| 0x7000cc2400 | grows the vector at +0x0/+0x10 with memmove and reallocates | I |
| 0x7000cc2568 | parses an int with atoi and handles RStick_Up/RStick_Down | C |
| 0x7000cc2698 | rejects an empty string then calls f_7000cf3e84 and f_7000cf4f2c | I |
| 0x7000cc2808 | parses int with atoi then picks f_7000cc36b0 or f_7000cc3750 | I |
| 0x7000cc2858 | stores 0x100 at +0x3c0 and creates a CARD UI element | C |
| 0x7000cc2990 | calls f_7001824b74(0x1c) then returns f_7000745060 masked to one bit | I |
| 0x7000cc2de0 | builds a name string with strlen and strcat from f_70004b9498 | I |
| 0x7000cc3574 | constructor: vtable from +0x680, clears 0x190 bytes at +0x98 | I |
| 0x7000cc36b0 | increments byte +0x3c1 clamped at 25 and refreshes the CARD element | I |
| 0x7000cc3750 | decrements byte +0x3c1 clamped at zero and refreshes the CARD element | I |
| 0x7000cc44d4 | destructor: calls f_70007e10f0 then tail frees the object | I |
| 0x7000cc4658 | queries f_70008bb110 for an int then stores x19 at +0xc58 | I |
| 0x7000cc46a8 | queries f_70008bb110 for an int then stores x19 at +0xc60 | I |
| 0x7000cc46f8 | sets the +0x948 flag and 0xff in the +0x3971 block | I |
| 0x7000cc4780 | writes 0xff at +0x3971+2 and calls f_7000cc640c | I |
| 0x7000cc4914 | initialises the +0x396c and +0x3971 blocks via f_700184f140 | I |
| 0x7000cc4a24 | clamps field +0x396c to 1..4 and calls f_700072e7e0 | I |
| 0x7000cc4b10 | resets 0xbc0 bytes at +0x98 then rebuilds UI via f_700184a010 | I |
| 0x7000cc4eec | checks bytes +0x3971 against 0xff then clears +0xc58 | I |
| 0x7000cc4fd0 | sets the +0x948 flag then applies the option via f_7000cc65fc | I |
| 0x7000cc5110 | returns byte +0x3970 only when f_7001824b74(0x13) equals 3 | I |
| 0x7000cc515c | returns 2 and tail-calls f_7000cc5180 | I |
| 0x7000cc57a8 | constructor: vtable +0x6c0, initialises +0x396c, clears 0x38d4 bytes | I |
| 0x7000cc5960 | guards index and size then builds an entry at +0xb40 with strcat | I |
| 0x7000cc5e40 | writes the list into x4 and appends rows via f_700184a010 | I |
| 0x7000cc617c | builds rows from the +0x760 list via f_700181acf0 and f_700184a3f0 | I |
| 0x7000cc640c | validates x1<=0x27 and fills the +0x760 list row by row | I |
| 0x7000cc65fc | opens the +0x760 option then calls f_7000cc4b10 to rebuild | I |
| 0x7000cc67c0 | resolves the +0x760 entry and returns 9 after f_700184ae7c | I |
| 0x7000cc6b34 | formats the full name from the +0x7c bitfield using %s. %s | I |
| 0x7000cc6c88 | destructor: calls f_70007e10f0 then tail frees the object | I |
| 0x7000cc7240 | constructor: sets vtable from the +0x2b8 table entry | I |
| 0x7000cc7278 | destructor: calls f_70007e10f0 then tail frees the object | I |
| 0x7000cc72d0 | parses an int with atoi and dispatches to f_70007107e4/f_7000710ac0 | I |
| 0x7000cc793c | reads a short via f_70008bb110 and stores its low byte at +0x1c4 | I |
| 0x7000cc7990 | reads the object at +0xe8 then builds content with f_7000706648 | I |
| 0x7000cc7e44 | probes f_7001824b74(0x24) and the +0x120 handle, returns 1 | I |
| 0x7000cc7ebc | opens the PlayerCard menu via f_70004d76d0 with the +0x710 context | C |
| 0x7000cc7eec | tests byte +0x1d0 plus f_7001824b74(0x13)==3 and returns a bool | I |
| 0x7000cc9888 | reads +0x1d1 and object +0xe8, calls f_700071228c then f_7000416b40 | I |
| 0x7000cc9b1c | formats a money label with the $%.1fM format via f_70004babc8 | C |
| 0x7000cc9ee4 | constructor: vtable +0x740, initialises +0x98 via f_70017fa724 | I |
| 0x7000cca454 | clears +0xa8/+0x10 and formats a salary string via f_70004babc8 | I |
| 0x7000cca60c | resets the +0x750 counter and the +0xa3c/+0x628 fields | I |
| 0x7000cca730 | stores x0 at +0x710 and x1 at +0x718, zeroing +0x750/+0x730 | I |
| 0x7000cca770 | stores x0 at +0x710, x1 at +0x718, x2 at +0x720 | I |
| 0x7000cca7b0 | sets mode 1 at +0x750 and stores the coach argument | C |
| 0x7000ccbb30 | follows +0xe8/+0xda8 and builds the coach list via f_7000704e50 | I |
| 0x7000ccbe30 | formats numbers with snprintf and std::to_string into the +0x189 text | I |
| 0x7000ccc0a8 | destructor: calls f_70007e10f0 then tail frees the object | I |
| 0x7000ccc24c | indexes the +0x130 array by cursor +0x9c and formats its name | I |
| 0x7000ccc3f0 | compares the +0x896 string with strcasecmp then calls f_7000ccf390 | I |
| 0x7000ccc4b0 | sets mode 13 at +0x98 then calls f_7000ccf390 | I |
| 0x7000ccc5b4 | calls f_7000ccf390 and stores the f_7000704b34 result at +0xac | I |
| 0x7000ccc5f8 | iterates entries +0x9c..+0xa8 setting +0xb7 and refreshing rows | I |
| 0x7000cccf70 | builds an EMPTY placeholder row when f_70008a78ac succeeds | C |
| 0x7000ccd0e0 | formats a negative salary with the -$%.2fM format for the selected entry | C |
| 0x7000ccd268 | clamps field +0xa0 between two fixed limits | I |
| 0x7000ccd2a8 | resolves the +0x130 entry selected by +0x9c and calls f_70007107e4 | I |
| 0x7000ccd3a8 | parses an int with atoi and passes it to f_7000ccf390 | I |
| 0x7000ccdb14 | validates the index against +0xa8 and refreshes the +0x130 entry | I |
| 0x7000ccdd74 | constructor: vtable +0x798, mode 13 at +0x98, clears +0x474 | I |
| 0x7000ccddc4 | checks f_70006abb1c for x1 then calls f_700071228c | I |
| 0x7000ccf390 | resets cursor +0xa8 and the 0x320-byte array at +0x130 | I |
| 0x7000ccf570 | clears +0xb4 and resolves the selected row via f_700183aa74 | I |
| 0x7000ccf6c0 | clamps +0xa4 to 1..4 and updates the +0x197 row | I |
| 0x7000ccfa64 | destructor: calls f_70007e10f0 then tail frees the object | I |
| 0x7000ccfcd0 | virtual refresh: formats text via f_7000df0e34 and handles EMPTY | I |
| 0x7000ccff20 | constructor: vtable +0x7e0, clears 0x27d0 bytes at +0x98 | I |
| 0x7000ccff90 | initialises lists at +0x98 and +0x2868 via f_700181acb8 | I |
| 0x7000cd0494 | advances cursor +0x2868 bounded by the flag at +0x28a4 | I |
| 0x7000cd04d0 | decrements cursor +0x2868 with a bound from +0x28a4 | I |
| 0x7000cd050c | reads a short via f_70008bb110 and stores it at +0x28a0 | I |
| 0x7000cd05dc | returns the word at +0x286c indexed by x1 when index <= 12 | I |
| 0x7000cd05fc | validates index <=12 and char <=0x61, writes the result via x3 | I |
| 0x7000cd0660 | second variant: validates index and char bounds and writes through x3 | I |
| 0x7000cd06c4 | builds rows from the vector at x20 using the EMPTY placeholder | I |
| 0x7000cd0aa0 | clears four temp strings then formats transaction text via f_7000416b40 | I |
| 0x7000cd0d50 | sorts the transaction list with qsort and rebuilds the rows | I |
| 0x7000cd10cc | reads a selection via f_70008bb110 and fills a text buffer | I |
| 0x7000cd1578 | parses an index with atoi and selects a transaction via f_7000cd0aa0 | I |
| 0x7000cd19e4 | constructor: vtable +0x7a0, clears +0x198, tails f_7000cd0d50 | I |
| 0x7000cd1c34 | clears a 0x200-byte buffer and fills text via f_7000480d58 | I |
| 0x7000cd2160 | destructor: clears +0x1a0..+0x1c8 and releases the +0x308 pointer | I |
| 0x7000cd21c0 | destructor: calls f_70007e10f0 then tail frees the object | I |
| 0x7000cd2880 | copies the container at +0x400 with memmove then tails f_7000cd2ce8 | I |
| 0x7000cd2ce8 | releases the +0xfd0 object via f_7000a6d050 and f_7000a6c650 | I |
| 0x7000cd2d30 | checks f_70008e16f0 then refreshes via f_70008e21c4 and f_7000cd62e0 | I |
| 0x7000cd3b10 | queries modes 2 and 1 via f_7001824b74 then calls f_7000cd5f08 | I |
| 0x7000cd4394 | calls f_7000cbff90 then formats a %s %s row | I |
| 0x7000cd48f4 | resets a vector and dispatches on field +0xc0 against 4 | I |
| 0x7000cd5218 | returns early when x3 is null, else calls f_7000cd62e0 | I |
| 0x7000cd5298 | fills the +0x320 array using the f_7000934774 accessors | I |
| 0x7000cd55dc | constructor: vtable +0xad0, clears +0xb8..+0x188 state fields | I |
| 0x7000cd56a0 | virtual refresh: reads the +0xad0 object and rebuilds via f_70018263f8 | I |
| 0x7000cd5c70 | loops over the pitcher list from +0x6c0/+0xda0 filling rows | I |
| 0x7000cd5e48 | calls f_7000cbf394 then a virtual method via slot +0x58 | I |
| 0x7000cd5f08 | resolves the +0x760 list and calls f_7000cd62e0 with it | I |
| 0x7000cd6028 | returns whether byte +0x418 of the f_70008dc780 object is zero | I |
| 0x7000cd612c | branches on f_7001825110 result 1 and calls f_700089de28 | I |
| 0x7000cd62e0 | writes through x3 and fills rows via f_7001849974 and f_700184bf70 | I |
| 0x7000cd640c | reads word +0xc8 at index x1 and builds its row text | I |
| 0x7000cd658c | reads mode f_7001824b74(0x13) and stores the +0x178 handle | I |
| 0x7000cd66f8 | destructor: calls f_7000cbf328 then tail frees the object | I |
| 0x7000cd6880 | allocates a 0x18-byte node with operator new and links it | I |
| 0x7000cd722c | reads a short via f_70008bb110 and stores it at +0xf0 | I |
| 0x7000cd72ac | reads a short via f_70008bb110 and stores it at +0xf4 | I |
| 0x7000cd76cc | checks the +0xc00 object type field against 3 | I |
| 0x7000cd772c | variant with f_7000cdac2c(1): checks the +0xc00 type is 3 | I |
| 0x7000cd7838 | returns early unless the +0xc00 object has type 3 | I |
| 0x7000cd7890 | second variant checking the +0xc00 type before f_7000b70898 | I |
| 0x7000cd78e8 | updates +0xf8/+0x100 when unset then calls f_7000cdb5c4 | I |
| 0x7000cd7994 | updates +0xfc/+0x104 when unset then calls f_7000cdb5c4 | I |
| 0x7000cd7a40 | returns 2 when f_7000cdb0b8 reports true, else 0 | I |
| 0x7000cd7c90 | returns whether the +0xf8/+0x100 pending flags are clear | I |
| 0x7000cd7ca8 | returns whether the +0xfc/+0x104 pending flags are clear | I |
| 0x7000cd7cc0 | sets both +0xf8 and +0x100 flags and notifies object +0xe0 | I |
| 0x7000cd7ce8 | sets both +0xfc and +0x104 flags and notifies object +0xe8 | I |
| 0x7000cd7d10 | checks field +0xc0 of the f_70008dc780 object, calls f_70007a50c0 | I |
| 0x7000cd7e14 | starts the DiamondDynasty nav flow rooted at +0xfd0 | C |
| 0x7000cd7ed0 | checks the +0xc00 type 3 then calls f_7000b733b0 | I |
| 0x7000cd7f20 | checks the +0xc00 type 3 then calls f_7000b73558 | I |
| 0x7000cd7f70 | checks the +0xc00 type 3 then calls f_70000a7d10 and f_7000a5aa90 | I |
| 0x7000cd7fe4 | compares handle +0xe0 with x1 and builds a row via f_7000cdaee0 | I |
| 0x7000cd814c | calls f_7000cbff90 then formats two names as %s %s | I |
| 0x7000cd82b4 | tests the +0x350 handle and calls f_7001824e54/f_70018547b0 | I |
| 0x7000cd82f8 | returns field +0x1110 of the f_70008e0510 singleton | I |
| 0x7000cd906c | zeroes *x3 then lists entries from +0xda0 via f_7000cdaee0 | I |
| 0x7000cd9154 | copies a string with strcpy/strncpy when shorter than 255 | I |
| 0x7000cd91b8 | copies the std::string at +0x6e0 with memmove | I |
| 0x7000cd9268 | copies the std::string at +0x6b0 with memmove | I |
| 0x7000cd9318 | constructor: vtable from base+0x98, clears +0xb8 and +0x10c | I |
| 0x7000cd96b0 | sets both flag words at index x1 then calls f_70008bb440 | I |
| 0x7000cd9c50 | builds player rows with snprintf and the %s (%d-%d, %.2f) format | I |
| 0x7000cd9ce0 | guards on CoOpLobby state and the Pregame_HomeNotReady view | C |
| 0x7000cda1f0 | virtual call via slot +0x58 then rebuilds the lineup rows | I |
| 0x7000cda888 | validates the index then lists entries via f_7000cdaee0 | I |
| 0x7000cdac2c | indexes a word array by x1 and fills rows via f_7000cdaee0 | I |
| 0x7000cdae6c | checks the +0xc00 object then tails f_7000cd9eb0 | I |
| 0x7000cdaee0 | returns 0 for null, else builds a row via f_700184aa20 | I |
| 0x7000cdb0b8 | reads mode f_7001824b74(0x13) and builds the pregame lineup | I |
| 0x7000cdb5c4 | checks the +0xc00 type 3 then notifies via f_700076cb20 | I |
| 0x7000cdb700 | formats %s. %s name text from the +0x7c bitfield | I |
| 0x7000cdb884 | checks the x21/x19 handles and builds text via f_70018450e8 | I |
| 0x7000cdb9b0 | lists rows via f_7000cdaee0 when the +0xb8 pointer is set | I |
| 0x7000cdbae4 | destructor: calls f_7000cbf328 then tail frees the object | I |
| 0x7000cdbc74 | operator new 0x18-byte node then builds a +0x20 sub-object | I |
| 0x7000cdbfd0 | refresh: clears text via f_7000df0e34 then fills via f_7000df0aa0 | I |
| 0x7000cdc160 | logs the retired-player message then calls f_700077b2f0 and f_700077c534 | C |
| 0x7000cdc2b8 | constructor: vtable +0x268, clears +0x98 and +0xa0 | I |
| 0x7000cdc4dc | destructor: clears +0x98 and releases the +0x308 object | I |
| 0x7000cdc530 | destructor: calls f_70007e10f0 then tail frees the object | I |
| 0x7000cdc6b4 | decrements the +0x1d54 index with wrap 14 and refreshes | I |
| 0x7000cdc6e0 | increments the +0x1d54 index capped at 13 and refreshes | I |
| 0x7000cdd06c | constructor: vtable +0x988, clears 0x1cb6 bytes at +0x98 | I |
| 0x7000cdd0d8 | destructor: calls f_70007e10f0 then tail frees the object | I |
| 0x7000cdd25c | parses a string with strtoull and stores it in the +0x110 string | I |
| 0x7000cdd7a0 | validates the +0x110 string against +0x5c8 then calls f_700088e520 | I |
| 0x7000cdd8a4 | reads a short via f_70008bb110 and compares it with +0x5c8 | I |
| 0x7000cdd8f8 | constructor: vtable +0x9b8, sets the +0x598 string and clears +0x110 | I |
| 0x7000cddcf4 | destructor: calls f_7000cddcf0 then tail frees the object | I |
| 0x7000cde730 | formats a message with vsnprintf into the +0x80 buffer | I |
| 0x7000cde7b8 | stores the +0x110 path and +0x108 id, builds a %s/%s path | I |
| 0x7000cdf2e4 | virtual refresh: fills the label via f_7000df0e34 and f_7000df0aa0 | I |
| 0x7000cdfa50 | reads an input short then updates the matchup via f_7000886f2c | I |
| 0x7000cdfb60 | reads mode 0x13 and builds the matchup list via f_7000ce4430 | I |
| 0x7000ce0300 | walks the +0xcc0 entries up to 14 calling f_7000ce0d80 | I |
| 0x7000ce03a0 | walks the +0xcc0 entries downward calling f_7000ce0d80 | I |
| 0x7000ce04c0 | checks f_70008a78ac and mode 0x13 then builds the view | I |
| 0x7000ce0558 | reads a byte via f_70008bbc30 and stores it at +0xcc5 | I |
| 0x7000ce059c | checks f_7000aac4f8 then sets up the matchup view via f_7000ce45b0 | I |
| 0x7000ce0658 | guards on byte +0x738 then logs the pitcher-reset message | C |
| 0x7000ce07ac | queries f_7000692524 and forwards the result to f_7000699bd4 | I |
| 0x7000ce07e8 | second variant: checks f_7000aac4f8 and sets up the matchup view | I |
| 0x7000ce08a4 | second variant calling f_7000692524 then f_7000699bd4 | I |
| 0x7000ce08e0 | tests f_70005398c0 and stores a bool at +0xce8 | I |
| 0x7000ce0954 | combines bytes at +0x731/+0x732/+0x733 into a flag | I |
| 0x7000ce09d0 | parses numeric string arg with atoi, concatenates with strcat | C |
| 0x7000ce0afc | handles message 0x10, forwards field +0xce0 to f_70006b3c50 and f_7000ce0b58 | I |
| 0x7000ce0b58 | stores selector 1 and calls f_7000ce19c0 with the object | I |
| 0x7000ce0bf0 | message 0x10 handler: reads +0xce0, runs six helper calls | I |
| 0x7000ce0f08 | message 0x10 handler: reads +0xce0, calls f_700185c700 and f_7000753d14 | I |
| 0x7000ce10c8 | message 0x10 handler: reads +0xce0, calls f_700185c760 and f_7000753d14 | I |
| 0x7000ce1274 | message 0x10 handler: reads +0xce0, calls f_700185c7c0 and f_7000753d14 | I |
| 0x7000ce1420 | message 0x10 handler: reads +0xce0, calls f_70007a77a0, returns 1 | I |
| 0x7000ce1498 | message 0x10 handler: reads +0xce0, calls f_70007a77a0, returns x19 | I |
| 0x7000ce1510 | message 0x10 handler: reads +0xce0, calls f_70007a77a0, returns 1 | I |
| 0x7000ce1588 | message 0x10 handler: reads +0xce0, calls f_70007a77a0, returns x19 | I |
| 0x7000ce1600 | message 0x10 handler: reads +0xce0, calls f_70007a77a0, returns x19 | I |
| 0x7000ce1678 | message 0x10 handler: reads +0xce0, calls f_70007a77a0, returns x19 | I |
| 0x7000ce16f0 | message 0x10 handler: reads +0xce0, calls f_70007aa010, returns 2 | I |
| 0x7000ce17ac | message 0x10 handler: reads +0xce0 then six setup calls | I |
| 0x7000ce1928 | rebuilds list via f_7000ce19c0 and f_7000ce0d80, then f_70006ef4a0 | I |
| 0x7000ce197c | message 0x10 handler: calls f_700071e5ac and f_7000ce0d80, returns 2 | I |
| 0x7000ce19c0 | checks flag +0xcc4, memsets, then 1669-op roster list rebuild | I |
| 0x7000ce35b0 | queries state 0x13, compares to 3, tails f_7000df0950 | I |
| 0x7000ce3ee4 | vtable slot 8: f_7000df0e34 setup then 292-op update | I |
| 0x7000ce43c8 | inits object: memset 0x108 bytes at +0xbb8, stores vtable at +0 | C |
| 0x7000ce4430 | checks flag +0xcc4 then runs rebuild through f_7000def868 | I |
| 0x7000ce45b0 | checks +0xbb8 and arg, rebuilds via f_7000def8c8 | I |
| 0x7000ce47d0 | compares two name pointers with strcmp, 261 more ops | C |
| 0x7000ce4c38 | fetches object via f_70008a78ac, then calls f_7000ce4430 | I |
| 0x7000ce5324 | vtable slot 7 reset: clears +0xbb8/+0xcc8/+0xcd0 and memsets | C |
| 0x7000ce53bc | destructor: calls f_7000cddcf0 then tail f_70005b19d0 free | C |
| 0x7000ce5560 | stores +0xd0, reads flag +0xd4, forwards to f_7000ce7488 | I |
| 0x7000ce5654 | sets byte +0x948 and calls f_7000ce7d5c after f_70008bb110 | I |
| 0x7000ce56bc | increments counter at +0xc4, compares +0xcc, calls f_70008bb440 | I |
| 0x7000ce5720 | reads f_70008bb110 result and calls f_7000ce797c with +0xc8 | I |
| 0x7000ce5778 | clears flag +0xd4 and stores pointer at +0xb0 | I |
| 0x7000ce578c | sets flag +0xd4 to 1 and stores pointer at +0xb8 | I |
| 0x7000ce57b0 | reads flag +0xd4, parses atoi, calls f_7000ce7488, returns 2 | I |
| 0x7000ce5a4c | resets counters +0xc4/+0xcc and clears +0xb0/+0xb8 | I |
| 0x7000ce5a94 | forwards to f_7000ce7120 and returns 0 | I |
| 0x7000ce5aac | clears flag +0xc0 when state 0x13 equals 3 | I |
| 0x7000ce5af4 | sets selector 3, checks +0xa8, calls f_70008bb110 | I |
| 0x7000ce5bb0 | returns whether flag +0xd4 equals 1 and arg is set | I |
| 0x7000ce5c18 | compares arg with +0xb8, picks slot, calls f_70008bb110 | I |
| 0x7000ce5d80 | queries object at +0xb8 through f_70008bb3e0 | I |
| 0x7000ce5de4 | queries object at +0xb0 through f_70008bb3e0 | I |
| 0x7000ce5e48 | combines state 0x13==3 with byte +0x98 and counter comparison | I |
| 0x7000ce5ea4 | returns whether bytes +0x98 and +0x99 both equal 0xff | I |
| 0x7000ce5ec0 | sets selector 2, checks +0xa8, queries f_70008bb110 | I |
| 0x7000ce5f3c | resets +0x98 to 0xffff then rebuilds via f_7000ce7120 | I |
| 0x7000ce5fd8 | checks arg and +0xa8, queries f_70008bb110 and f_70008bb3e0 | I |
| 0x7000ce60cc | checks arg and +0xa8, calls f_70008bb110, f_700181ab84, f_70008bb440 | I |
| 0x7000ce620c | loads entry via f_700076c7e0 then 382-op list update | I |
| 0x7000ce68c4 | inits widget: +0x98=0xffff, memset, calls f_70008bb440 | C |
| 0x7000ce69d0 | reads +0x6c0 object, formats text with f_7000ce75f4 | I |
| 0x7000ce6b54 | resets +0x98 to 0xffff then 354-op card rebuild | I |
| 0x7000ce7120 | entry init: memset, stores +0xa8 from mode 0x1c, tails f_70007df4d0 | C |
| 0x7000ce7488 | looks up +0x6c0 entry and fills output via f_700184c80c | I |
| 0x7000ce75f4 | formats label into buffer with strlen and 225 ops | C |
| 0x7000ce797c | builds selection text from +0x6c0 entry, tails f_70008bb440 | I |
| 0x7000ce7c4c | memsets 0x200 bytes and formats two strings via f_70004811f0 | C |
| 0x7000ce7d5c | loads entry via f_700076c850, calls f_700184bcf0 and f_700183acb4 | I |
| 0x7000ce7f54 | destructor: calls f_70007e10f0 then tail f_70005b19d0 free | C |
| 0x7000ce80d8 | checks sub-object at +0x3ad8 then refreshes via f_7000ceb688 | I |
| 0x7000ce8184 | refreshes view then stores fields +0x3f0 and +0x3d8 | I |
| 0x7000ce81e0 | rebuilds text lines at +0x410/+0x588/+0x700 then formats a pair | I |
| 0x7000ce838c | clears flags at +0x3788, +0x378a and +0x4b8 | I |
| 0x7000ce83ac | forwards to f_70007aa380 and returns 0 | I |
| 0x7000ce8470 | gates on f_70018199e4 and state 0x13==4, tests +0x30 | I |
| 0x7000ce8570 | compares names with strcmp and formats a float with %.1f | C |
| 0x7000ce86ec | computes (+0x378c + 0xb) index then refreshes highlight f_7000cedf14 | I |
| 0x7000ce8850 | computes (+0x378c + 1) index then refreshes highlight f_7000cedf14 | I |
| 0x7000ce89b4 | forwards selector 0 to f_7000cef6f0 | I |
| 0x7000ce89d0 | forwards selector 1 to f_7000cef6f0 | I |
| 0x7000ce89ec | forwards selector 2 to f_7000cef6f0 | I |
| 0x7000ce8a08 | forwards selector 3 to f_7000cef6f0 | I |
| 0x7000ce8a24 | resolves selection via f_7000cf3e84 then steps with f_7000cf4530 | I |
| 0x7000ce8a8c | resolves selection via f_7000cf3e84 then steps with f_7000cf46f4 | I |
| 0x7000ce8af4 | compares +0x3794 with f_700076c7e0 result, then 263 ops | I |
| 0x7000ce8f54 | sets flag +0x4bc and calls f_700075c35c and f_7000aa617c | I |
| 0x7000ce959c | clears view flags and stores +0x350 field into +0x3780 | I |
| 0x7000ce95f8 | returns 2 unless state 0x13==4 and sub-object exists | I |
| 0x7000ce9660 | parses atoi argument then calls f_7000ceedac | I |
| 0x7000ce96dc | posts event 0x33 with 1 to +0xc80 via f_70007aa010 | I |
| 0x7000ce971c | resets view, stores f_7000ceece4 at +0x3784, loads mode | I |
| 0x7000ce97a8 | sets +0x378a, stores f_7000691bd8 result at +0x3784 | I |
| 0x7000ce9818 | computes index via f_7000ceb5bc, clamps below f_7001825e70 | I |
| 0x7000cea810 | clears byte in sub-object at +0xce0 | I |
| 0x7000cea824 | returns 0 unless state 0x13==5 and f_700076963c holds | I |
| 0x7000cea8a4 | posts event 0x2b to +0xc80 then calls f_70006ef4a0 | I |
| 0x7000cea8f0 | forwards to f_7000c72fa0 and returns 0 | I |
| 0x7000ceaac4 | clamps counter +0x3a68 against limits 0x2710 and 0x186a0 | I |
| 0x7000ceab04 | resolves name id 0xd06 at +0x760, then f_700183aa74 with follow-up | I |
| 0x7000ceabc4 | resolves name id 0xd06 at +0x760, then f_700183aa74 | I |
| 0x7000ceac40 | memsets 0x200 bytes then formats via f_7000490070 | C |
| 0x7000cead20 | checks state 1 and sub-object, calls f_70004ba12c/f_70004ba284 | I |
| 0x7000ceae0c | returns f_70018260c0 result masked to a bool | I |
| 0x7000ceaea4 | builds request from f_700076c7e0 and sends via f_7000759f40 | I |
| 0x7000ceaf60 | calls f_700076c990 with 0x48 and returns 0 | I |
| 0x7000ceaf90 | combines f_700076c680 and f_700076c200 results into bool | I |
| 0x7000ceafcc | posts event 0x33 with value 0 to +0xc80 | I |
| 0x7000ceb008 | returns f_70003fde9c result masked to a bool | I |
| 0x7000ceb020 | returns whether state 0x13 equals 4 | I |
| 0x7000ceb054 | clears byte at sub-object +0x90 | I |
| 0x7000ceb068 | sets byte +0x80 and calls f_70004313b0 with +0x32 halfword | I |
| 0x7000ceb0cc | clears byte at sub-object +0x80 | I |
| 0x7000ceb0e0 | sets flag +0x3788 and stores halfword at +0x3784 | I |
| 0x7000ceb110 | clears three flags and calls f_7000cefe20 | I |
| 0x7000ceb158 | calls f_70006e04b0 with 0x1a | I |
| 0x7000ceb184 | copies halfword +0x32 into field +0x3784 | I |
| 0x7000ceb1d8 | returns true when +0x768 halfword is not above sub-object +0x32 | I |
| 0x7000ceb234 | returns true when +0x768 halfword is below sub-object +0x32 | I |
| 0x7000ceb290 | sets byte at sub-object +0x198 to 1 | I |
| 0x7000ceb2a8 | returns f_7000432e64 result masked to a bool | I |
| 0x7000ceb2c0 | returns f_7000424fac result masked to a bool | I |
| 0x7000ceb2d8 | calls f_70004250a4 with 1 | I |
| 0x7000ceb2f4 | gets sub-object via f_700066cc70 and passes it to f_7001843d80 | I |
| 0x7000ceb364 | refreshes view, clears +0x4b8, updates +0x3f0, calls f_7000aba500 | I |
| 0x7000ceb4e8 | tests halfword +0x32 then refreshes rows via f_7000ceb688 | I |
| 0x7000ceb5bc | loads indices +0x378c/+0x3790 and resolves entries via f_7000ced9c0 | I |
| 0x7000ceb688 | builds highlight entry then tails f_7000cedf14 | I |
| 0x7000ceb7b8 | formats four text slots then tails f_7000cef9bc | I |
| 0x7000ceb960 | guards byte +0xe14 then 152-op update via f_700075a844 | I |
| 0x7000cebc00 | looks up id 0xd06 then 410-op build, tails f_7000df0950 | I |
| 0x7000cec3ec | big object setup: f_7000df0e34 then 1079 more ops | I |
| 0x7000ced5ac | switches on index up to 4, reads table at +0x3a74 | I |
| 0x7000ced754 | zeroes a 0x78-byte record, sets +0x4 to 0xffff | I |
| 0x7000ced790 | initialises record (+0xe=0xffff) then fills via f_7000ced84c | I |
| 0x7000ced84c | resolves player from +0xda8 and fills record via f_7001824f80 | I |
| 0x7000ced9c0 | clamps halfword +0x0 from f_7001811bf0 lookup | I |
| 0x7000cedcb0 | resets +0x379c view and memsets record via f_7000ced754 | C |
| 0x7000cee038 | resolves player from +0xda8 and fills a card line | I |
| 0x7000cee140 | caches date at +0x3794 then rebuilds rows via f_7000ced790 | I |
| 0x7000ceece4 | returns 16-bit id resolved from state 0x27 | I |
| 0x7000ceedac | sets index from f_7000cf3e84 selection, compares with +0x32 | I |
| 0x7000ceef30 | large list builder: memset then 382 ops filling records | C |
| 0x7000cef608 | resolves player from +0xda8 then 2080-op update | I |
| 0x7000cf19c0 | dispatches virtual call through +0x4c0 sub-object +0x28 | I |
| 0x7000cf1c14 | checks state 0x13 then reads career prompt data | I |
| 0x7000cf1e08 | if state 0x13==4 dispatch virtual call from f_7000aba470 | I |
| 0x7000cf1eb0 | dispatches virtual call through +0x4c0 sub-object +0x38 | I |
| 0x7000cf1ee0 | fills output list from table, tails f_7000ce81e0 | I |
| 0x7000cf25bc | queries f_7000aa60e4 then finishes with f_70007df4d0 | I |
| 0x7000cf271c | calls f_700075aaac and stores field +0x3f0 | I |
| 0x7000cf2784 | destructor: calls f_7000c566cc then tail f_70005b19d0 free | C |
| 0x7000cf2e6c | returns flag whether state 0x13 equals 5 | I |
| 0x7000cf2e94 | forwards to f_7001824d40 and returns 0 | I |
| 0x7000cf2eac | posts event 0x3a to +0xc80 via f_70007aa010 | I |
| 0x7000cf2ed4 | loads state 0x13, resolves team via f_7000cf2f24, 954 ops | I |
| 0x7000cf3e0c | lazily allocates +0x4f8 sub-object with operator new | C |
| 0x7000cf3e54 | frees +0x4f8 sub-object and clears the pointer | C |
| 0x7000cf3e84 | returns the +0x4f8 pointer through an out-parameter | I |
| 0x7000cf3fdc | converts selection via f_700185c420/f_700185c230 then 238 ops | I |
| 0x7000cf43ac | applies signed delta via f_7000cf4530/f_7000cf46f4 then f_7000ab1504 | I |
| 0x7000cf4530 | next-item step for state 0x13==5 via f_7000cf5ac0 | I |
| 0x7000cf46f4 | previous-item step for state 0x13==5 via f_7000cf5990 | I |
| 0x7000cf4870 | draws the +0x4f8 list with f_70008b84b0 and f_700088fe80 | I |
| 0x7000cf4cb0 | parses atoi then steps selection via f_7000cf5990/f_7000cf5ac0 | I |
| 0x7000cf4ec8 | parses atoi argument and forwards to f_7000cf3fdc | I |
| 0x7000cf4f2c | parses atoi and fills list via f_70007454f4/f_7000745114 | I |
| 0x7000cf51f0 | calls f_700076c950 when f_700076c650 is below 0x1e | I |
| 0x7000cf5328 | sets mode 0x1c from byte arg then calls f_7000cf51f0 | I |
| 0x7000cf535c | draws the +0x4f8 selection list, calls f_700089b3c0 | I |
| 0x7000cf5690 | guards flag +0x388 then sets mode and calls f_7000cf4184 | I |
| 0x7000cf5810 | guards flag +0x388 then calls f_700076c950 and f_7000cf4184 | I |
| 0x7000cf5990 | decrements selection index with 0x1e limit and updates | I |
| 0x7000cf5ac0 | advances selection index with 0x1e limit and updates | I |
| 0x7000cf5cac | zeroes a 0x8c-byte record, stores x8 at +0x18 | I |
| 0x7000cf5cf4 | lazily allocates +0x6c8 sub-object with operator new | C |
| 0x7000cf5d3c | frees +0x6c8 sub-object and clears the pointer | C |
| 0x7000cf5d6c | gates on f_70007695f8 then refreshes text via f_7000cf64f4 | I |
| 0x7000cf5e10 | compares arg with +0x896 using strcasecmp then calls f_7000cf64f4 | C |
| 0x7000cf5eb8 | checks mode 0x1c then calls f_7000cf64f4 | I |
| 0x7000cf5f18 | copies query byte into +0x5b3 | I |
| 0x7000cf5f60 | loops entries from +0x5b2, formats via f_7000cf6854, tails f_7000df0950 | I |
| 0x7000cf61f0 | inits object: memset 0x51c bytes and stores vtable pointer | C |
| 0x7000cf6230 | vtable slot 6 reset: memsets 0x299 bytes at +0x318 then rebuilds | C |
| 0x7000cf6458 | resolves current entry, calls f_7000cf64f4, tails f_70007df4d0 | I |
| 0x7000cf64f4 | formats the label: memset then f_7000cf690c with state 0x13 | C |
| 0x7000cf6854 | picks index 0x10/0x11 from +0x5b1 and calls f_70007711b0 | I |
| 0x7000cf6a60 | vtable slot 8: 293-op rebuild using f_7000cf6854 | I |
| 0x7000cf6f70 | returns whether f_7000cf6854 entry passes f_70006650b0 | I |
| 0x7000cf6fe4 | returns whether f_7000cf6854 entry passes f_7000664e3c | I |
| 0x7000cf7058 | destructor: calls f_70007e10f0 then tail f_70005b19d0 free | C |
| 0x7000cf71dc | copies name with strncpy then calls f_700089dea0/f_700085c454 | C |
| 0x7000cf72f0 | clears +0x6c9 then refreshes the list via f_7000cf8170 | I |
| 0x7000cf736c | only when +0x6c9==2 parses atoi and calls f_7000cf8170 | I |
| 0x7000cf73e8 | parses atoi, resets +0x6c4/+0x6c6, calls f_7000856a80 | I |
| 0x7000cf74d8 | parses atoi index, selects entry, calls f_7000cf43ac | I |
| 0x7000cf7560 | reads index +0x6c0 and byte +0x6b8, calls f_7000cf8170 | I |
| 0x7000cf7580 | appends to a name buffer with strlen/strcat over 373 ops | C |
| 0x7000cf7b20 | if +0x6b0 set, resolves via f_7000aac4c4 then f_7000856760 | I |
| 0x7000cf7bbc | checks mode 0x1c and returns 2 | I |
| 0x7000cf7dec | inits object: clears bytes +0xa0..+0x5a0 and stores vtable | I |
| 0x7000cf7f1c | vtable slot 7: releases +0x308 object via f_700055c460 | I |
| 0x7000cf8170 | dispatches on mode +0x6c7 to f_7000cf71dc/f_7000cf8acc/f_7000cf8968 | I |
| 0x7000cf8830 | only for +0x6c8 in {4,2}: memset then fills rows | I |
| 0x7000cf8968 | gathers six arguments then tails the f_7000cf8bd0 list build | I |
| 0x7000cf8acc | filters rows via f_70006b7070 then calls f_7000cf8830 | I |
| 0x7000cf8bd0 | sorts rows with qsort and builds the list via f_7000cf83b0 | C |
| 0x7000cf8db4 | destructor: calls f_70007e10f0 then tail f_70005b19d0 free | C |
| 0x7000cf9134 | copies source record with strncpy after f_7000df0e34 setup | C |
| 0x7000cf932c | zeroes six pointer pairs at +0x0..+0x50 then f_7001844850 | I |
| 0x7000cf938c | gates on f_70006b7f54 then builds entries via f_7000745060 | I |
| 0x7000cf9580 | queries f_70006b7f54 and returns bit 0 as boolean | I |
| 0x7000cf96f0 | player card handler: guards object, calls f_7000cf9580 then dispatches via f_700047f664 | I |
| 0x7000cf9d0c | decrements int at +0xa0, wrapping to 0x21 | I |
| 0x7000cf9d28 | increments int at +0xa0, wrapping after 0x20 | I |
| 0x7000cf9d40 | calls f_700076c620 and stores result at +0xa4 | I |
| 0x7000cf9d68 | virtual init: builds object via f_7000df0e34 and copies text with strncpy | C |
| 0x7000cfa0e8 | constructor: stores vtable at +0x0 and memsets 0x231 bytes | C |
| 0x7000cfa13c | destructor: calls f_7000cfa138 then frees object | C |
| 0x7000cfab60 | virtual cleanup checking +0xd08 pointer and freeing members | I |
| 0x7000cfb7d0 | guards byte +0xac then runs f_7001864c78 sequence | I |
| 0x7000cfb994 | returns negated boolean combining f_700076c680 and f_700077cff4 | I |
| 0x7000cfb9b4 | reads +0x7b0 and +0x7b4 then calls f_7001824b74 | I |
| 0x7000cfbb98 | strcmp against string at +0x31c then calls f_7000d02640 | C |
| 0x7000cfc33c | strcmp at +0x31c then formats label via f_7000d04140 | C |
| 0x7000cfc708 | guards byte +0xad, memsets buffer, builds EMPTY label | C |
| 0x7000cfcb64 | compares +0x840 with +0x820, stores 2 or 0 at +0x188 | I |
| 0x7000cfce60 | parses string arg with atoi and memmoves a token | C |
| 0x7000cfd0f4 | checks f_70006ef4a0 then emits No players message | C |
| 0x7000cfd194 | parses string argument with atoi and memmoves a token | C |
| 0x7000cfd3dc | guards +0xad and formats EMPTY label for empty list | C |
| 0x7000cfe088 | tests f_7000788670(obj+0x51f0, 0x7d0) result <= 0 | I |
| 0x7000cfe0b0 | atoi of string parameter, 0 when absent | C |
| 0x7000cfe40c | trade screen: formats %.2fM and reads total_trade_suggestions | C |
| 0x7000cfe868 | invokes menu action TradeDetails_Exit with argument 2 | C |
| 0x7000cfe884 | returns whether f_7001824b74(0x13) equals 3, gated on +0xaf | I |
| 0x7000cfec50 | clears 0x200-byte buffer and rebuilds list from +0x4c | C |
| 0x7000cfeff0 | clears 0x200-byte buffer, rebuilds list from +0x4c | C |
| 0x7000cff34c | reads +0x7b0 and calls f_700076c360 with mode 6 | I |
| 0x7000cffb18 | zeroes 0x50-byte trade struct then fills from +0x7b0 | I |
| 0x7000cffe90 | sorts and rebuilds player list using qsort | C |

</details>
<details>
<summary>0x7000d00000 – 0x7000d3ffff · 386 functions</summary>

| Address | Role | Tag |
|---|---|---|
| 0x7000d02640 | reads byte behind +0xf00 pointer and tests indices | I |
| 0x7000d02710 | appends label with strcat then calls UI helpers f_70007807a4 and f_7000780878 | C |
| 0x7000d038a0 | TransactionHandbook page constructor reading +0x30000 region and +0xdb8 | C |
| 0x7000d039cc | virtual activate: allocates via operator new and shows No players | C |
| 0x7000d057fc | destructor: calls f_70007e10f0 then frees object | C |
| 0x7000d05d80 | case-insensitive compare of argument against string at +0x896 | C |
| 0x7000d05fdc | parses uint16 via f_70008bb110 then calls option helpers f_700079b2a8 | I |
| 0x7000d060a8 | reads uint16 via f_70008bb110 and applies f_700079c1cc | I |
| 0x7000d06190 | returns whether f_7001824b74(0x13) equals 3 | I |
| 0x7000d063e0 | constructor: stores base vtable and memsets 0x141 bytes at +0x28ac | C |
| 0x7000d06428 | destructor: calls f_7000d05cc0 then frees object | C |
| 0x7000d06f44 | formats %d%s label after AMATEUR_DRAFT lookup | C |
| 0x7000d070cc | compares count from +0x3098 and returns GE flag | I |
| 0x7000d071ac | gated on +0x3098 pointer, calls f_700076c650 then returns 0 | I |
| 0x7000d0726c | atoi parameter then updates selection via f_7000ab13a8 | C |
| 0x7000d07334 | atoi parameter then rebuilds list via f_7000d07fd0 | C |
| 0x7000d073c8 | indexes 0x1308-byte records at +0x3098 by id +0x28a8 | I |
| 0x7000d07458 | zeroes word at [+0x590] and indexes 0x1308-byte record table | I |
| 0x7000d07534 | stores parsed uint16 into +0x3084 and returns 2 | I |
| 0x7000d07664 | passes byte at +0x3088 to f_7001824c18 with id 0x1b | I |
| 0x7000d07688 | builds %s %d label from +0x3098 record | C |
| 0x7000d07dec | constructor: sets +0x28a8, mode byte +0x308c, clears +0x30a0 | I |
| 0x7000d07e5c | destructor: calls f_7000d05cc0 then frees object | C |
| 0x7000d07e80 | virtual update checking +0x3098 and +0x30a0 then rebuilding via f_7000d07fd0 | I |
| 0x7000d07fd0 | rebuilds +0x3098 record list and sorts it | I |
| 0x7000d084c0 | clears +0x3080 and reinitialises 0x28b0 buffer | C |
| 0x7000d08730 | virtual teardown: frees +0x3098 buffer and zeroes +0x3080 | C |
| 0x7000d08780 | formats and strcat-appends text into a buffer | C |
| 0x7000d08890 | entry point checking +0x3098 then delegating to f_7000d084c0 | I |
| 0x7000d08ca8 | allocates array sized from count +0x9a, stores at +0xa8 | I |
| 0x7000d08d24 | parses index with atoi then sets selection via f_7000cf43ac | C |
| 0x7000d08dc4 | parses index with atoi then refreshes via f_7000d09880 | C |
| 0x7000d097ec | constructor: sets mode byte +0x98 to 0xf, clears +0x9c | I |
| 0x7000d09858 | destructor: calls f_7000d09854 then frees object | C |
| 0x7000d09880 | builds transaction list: clears +0xa0, calls f_7001864fe4 chain | I |
| 0x7000d09cbc | opens PlayerCard for object 0xd06 via f_70004d76d0 | C |
| 0x7000d09cf0 | thin wrapper calling f_7000c8681c and returning 0 | I |
| 0x7000d09d08 | mode-0x14 gate then calls f_70006fb7cc and f_70007695f8 | I |
| 0x7000d09e34 | looks up object 0xd06 and returns f_70006e0864 flag | I |
| 0x7000d09e60 | looks up 0xd06 twice and compares f_700185c230 result | I |
| 0x7000d09ed8 | returns boolean from f_70007695f8 | I |
| 0x7000d09ef0 | checks mode 0x13 equals 4 then looks up +0x760 | I |
| 0x7000d09fc0 | forwards command 0x2d to f_70007aa010 on member +0xc80 | I |
| 0x7000d0a074 | checks 0xd06 object and mode flags, returns 2 | I |
| 0x7000d0a17c | tests bytes in struct returned by f_70008898c4 at +0x7e90 | I |
| 0x7000d0a258 | returns 3 when f_70018260f0 holds, else 0 | I |
| 0x7000d0a370 | iterates container at +0x16cf8 updating entries via f_700041dae0 | I |
| 0x7000d0a540 | clears flag byte behind +0xdd8 pointer, tails f_7000d0a570 | I |
| 0x7000d0aa24 | saves inventory: logs SaveUserInventory START and walks +0x16cf0 | C |
| 0x7000d0b544 | checks 0xd06 object validity via f_700183b3c0, returns flag | I |
| 0x7000d0b614 | compares f_700043e828(0) with f_700043e828(1) plus one | I |
| 0x7000d0b660 | strncpy into vector at +0x16cf8 indexed by byte argument | C |
| 0x7000d0b70c | copies x2 bytes into vector element at +0x16cf8 | C |
| 0x7000d0b76c | resets the +0x16cec section and tails f_7000c86730 | I |
| 0x7000d0b8b0 | virtual destructor freeing vector at +0x16cf8, sets vtable | C |
| 0x7000d0bfec | constructor: clears +0x108 to +0x158 block, calls f_7000d0c2a0 | I |
| 0x7000d0c23c | constructor: sets vtable and zeroes +0x98, +0xa8, +0x158 | I |
| 0x7000d0c2a0 | fills object from 0xd06 lookup at +0x760 with strncpy | C |
| 0x7000d0c5a4 | destructor: calls f_70007e10f0 then frees object | C |
| 0x7000d0c728 | sets flag byte at +0x29e0 then calls f_700076c9e0 | I |
| 0x7000d0c804 | increments uint16 at +0x29e4 up to 0x1d, refreshes | I |
| 0x7000d0c83c | decrements uint16 at +0x29e4 wrapping to 0x1d, refreshes | I |
| 0x7000d0c878 | wrapper calling f_7000d0cb2c and returning 0 | I |
| 0x7000d0caa4 | constructor: zeroes +0x58b8 block and stores vtable | I |
| 0x7000d0cae4 | destructor: calls f_7000d0cae0 then frees object | C |
| 0x7000d0cb2c | looks up 0xd06 at +0x760 and applies f_70018385d0 | I |
| 0x7000d0d20c | formats a value with snprintf and std::to_string | C |
| 0x7000d0d304 | clears 0x300 bytes at +0x98 then calls f_700043b308 | C |
| 0x7000d0d368 | parses two uint16 parameters via f_70008bb4d0 and f_70008bb110 | I |
| 0x7000d0d3e8 | zeroes the int behind the +0xf88 pointer | I |
| 0x7000d0d3fc | stores 1 or 2 based on f_70007695f8 into +0xf88 target | I |
| 0x7000d0d42c | returns value at +0xf88 target clamped to 2 | I |
| 0x7000d0d44c | atoi parameter, returns 1 unless value equals 1 | C |
| 0x7000d0d49c | handles argument cases 1 and 3 through f_7000439678 | I |
| 0x7000d0d808 | constructor: sets vtable from +0xf98 and memsets 0x300 | C |
| 0x7000d0d844 | updates +0xf78 state field then calls f_700043a5e8 chain | I |
| 0x7000d0e438 | converts +0x1c8 value into %d.%d string via f_7000d0edec | C |
| 0x7000d0e4b0 | checks mode 0x13 equals 4 then formats %d.%d string | C |
| 0x7000d0e55c | divides +0x1c8 by +0x1cc and formats %d.%d | I |
| 0x7000d0e5f0 | divides +0x1c8 by +0x1cc when above 2, formats | I |
| 0x7000d0e674 | returns +0x1d0 clamped to 3 when +0x1cc >= 2 | I |
| 0x7000d0e6b4 | returns +0x1d0 minus one clamped, gated on +0x1cc | I |
| 0x7000d0e6f8 | sets +0xf88 target to 2 when f_700040f21c holds | I |
| 0x7000d0e72c | tests whether +0x1c8 and +0x1cc differ from +0x1d4 and +0x1d8 | I |
| 0x7000d0e768 | returns boolean from f_70018199e4 | I |
| 0x7000d0e780 | passes +0x1d4 and the +0xf80 value to f_7000439430 | I |
| 0x7000d0e7bc | virtual init: sets up via f_7000df0e34 and tests mode flags | I |
| 0x7000d0ecd4 | constructor: clears +0x1b8, initialises and formats a string | C |
| 0x7000d0ef24 | destructor: calls f_70007e10f0 then frees object | C |
| 0x7000d0ef7c | destructor: calls f_70007e10f0 then frees object | C |
| 0x7000d0f250 | large list builder allocating entries with operator new | C |
| 0x7000d11e54 | initialises via f_7000df0e34 and calls f_700183dbe0 when arg present | I |
| 0x7000d11fd0 | tests packed bits at +0x26 against 0x1d | I |
| 0x7000d12140 | parses and validates a key with strcmp and f_70008bb200 | C |
| 0x7000d12818 | wrapper calling f_70004902c4 and returning 0 | I |
| 0x7000d12830 | wrapper calling f_7000490540 and returning 0 | I |
| 0x7000d12848 | toggles byte at +0xb48 and refreshes via f_7000d13b60 | I |
| 0x7000d1286c | toggles byte at [+0x318]+0x30 then calls f_7000d13530 | I |
| 0x7000d128a0 | returns boolean from f_700040f390 | I |
| 0x7000d128b8 | constructor: allocates 0xa6a-byte buffer and stores at +0xb4c | C |
| 0x7000d12950 | destructor-like teardown freeing member and calling f_70007e10f0 | C |
| 0x7000d129d0 | destroying destructor: calls f_7000d12950 then frees | C |
| 0x7000d129f4 | sets byte at +0xb48 from f_700043b308 and refreshes | I |
| 0x7000d13530 | refresh from 0xd06 lookup at +0x760, calls f_700074554c | I |
| 0x7000d13b60 | rebuilds string list from +0x9a8 using strncpy and EMPTY | C |
| 0x7000d144e4 | creates helper object for +0x610 slot via operator new | C |
| 0x7000d1455c | releases helper at +0x610 through virtual slot 1 | I |
| 0x7000d14594 | constructor setting vtable via f_70004ef294 (Help) | C |
| 0x7000d145c8 | destructor: calls f_7000d145c4 then frees object | C |
| 0x7000d1529c | constructor: inits member at +0x2ce0 and clears +0x4a08 | I |
| 0x7000d1530c | teardown releasing member at +0x44b0 and storing -1.0f | I |
| 0x7000d1581c | stores float at +0x8 based on +0x64 and +0x4a00 flags | I |
| 0x7000d15870 | walks 0x70-stride records and calls f_70003d83f8 when +0x2cd1 set | I |
| 0x7000d159d8 | handles codes 0xb1 and 0xb2 for manual fade | C |
| 0x7000d15abc | handles request type 2 at +0x4, logs manual fade | C |
| 0x7000d15b40 | handles type 6 at +0x0: issues manual stop | C |
| 0x7000d15bc4 | handles event 0x10e and logs fade transition | C |
| 0x7000d164f8 | allocates 0x790-byte object and stores it at +0x618 | C |
| 0x7000d1652c | frees the object at +0x618 after calling f_7000d168a8 | C |
| 0x7000d16578 | constructor: calls f_7000d16640 then registers sounds 0x89 and 0x224 | I |
| 0x7000d16640 | constructor: zeroes 0x780 bytes and clears +0x780 and +0x784 | C |
| 0x7000d168a8 | unregisters sound handles 0x89, 0x224 and 0x157 | I |
| 0x7000d16944 | dispatches on event code ranges to f_7000d169b8 or f_7000d16fd0 | I |
| 0x7000d169b8 | records event into 0x3c0-stride table field +0x3b8 | I |
| 0x7000d16fd0 | lookup in 0x3c0-stride table, calls f_700181cbdc | I |
| 0x7000d1743c | finds table entry by id, matching +0x8 and +0x3a8 | I |
| 0x7000d17a54 | reads field +0x3ac from 0x3c0-stride table entry | I |
| 0x7000d18070 | returns pointer field from 0x3c0-stride entry matched by id | I |
| 0x7000d185a0 | resolves id via f_7000d18070 then reads +0xb8 | I |
| 0x7000d1868c | iterates list at +0xb8 calling f_7000d18070 | I |
| 0x7000d18774 | updates 0x3c0-stride entry via f_700020623c and f_70005e6b40 | I |
| 0x7000d18cac | large 0x3c0-table update matching ids at +0x8 and +0x3a8 | I |
| 0x7000d19424 | checks byte +0x27 then calls f_7000d17a54 | I |
| 0x7000d194a0 | dispatches event to f_7000d18cac and f_7000d1743c | I |
| 0x7000d195a0 | forwards to f_7000d18cac for entry x2 in 0x3c0 table | I |
| 0x7000d19630 | scans 0x3c0-stride table for id at +0x130 | I |
| 0x7000d19674 | tests whether table entry x1 matches id x2 | I |
| 0x7000d199c0 | scans 0x3c0-stride table and returns a compare result | I |
| 0x7000d19a4c | scans 0x3c0-stride table and returns field +0xc | I |
| 0x7000d19ea0 | stores x2 into +0x3cc of matching 0x3c0-stride entry | I |
| 0x7000d19f20 | scans 0x3c0-stride table, returns 1 or 2 on match | I |
| 0x7000d19fd0 | sets state 2 at +0x0 of 0x3c0-stride entry | I |
| 0x7000d1a0e0 | initialises 0x3c0 table entries writing +0x3cc | I |
| 0x7000d1a2cc | counts how many fields of 0x3c0 entry equal 2 | I |
| 0x7000d1a440 | lookup in 0x3c0-stride table returning field +0x18 | I |
| 0x7000d1ab50 | sets flag byte +0x784 then calls f_70005e8834 | I |
| 0x7000d1abd4 | initialises transform-like struct: 1.0f pair at +0x3c | I |
| 0x7000d1aca4 | increments int at +0x0 up to 0x32 | I |
| 0x7000d1acb8 | decrements int at +0x0, wrapping to 0x33 | I |
| 0x7000d1acd0 | increments int at +0x4 up to cap | I |
| 0x7000d1ace4 | decrements int at +0x4, wrapping at 2 | I |
| 0x7000d1b51c | allocates sub-object with operator new, zeroes +0xc4 and +0xcc | C |
| 0x7000d1b8d8 | destructor: frees members at +0x78 and +0x28 | C |
| 0x7000d1bb04 | destroying destructor: calls f_7000d1b8d8 then frees | C |
| 0x7000d1bb28 | virtual reset: resets f_7001671588 handle and zeroes counters | C |
| 0x7000d1bddc | forwards member +0x88 to f_70002353bc if non-null | I |
| 0x7000d1bf44 | compares event range then logs working ring | C |
| 0x7000d1c1d4 | reads +0x728 object field +0xa8 sign and +0x998 value | I |
| 0x7000d1c224 | forwards to f_70003c23f0 with member +0x98 if set | I |
| 0x7000d1c254 | branches on f_70000a8ef0 and f_7001824f30 to two tails | I |
| 0x7000d1c2b0 | releases sound handles 0x41 and 0x98, zeroes +0xd0 block | I |
| 0x7000d1c3ac | virtual update: resets pitch state and logs no pitches thrown | C |
| 0x7000d1cc04 | returns whether f_7001824f30 on member +0x350 indicates invalid | I |
| 0x7000d1cc50 | updates +0xa8 value and refreshes via f_700181c83c | I |
| 0x7000d1ccfc | invokes f_7000203bb0 on entry +0x18 of list at +0x128 | I |
| 0x7000d1cd78 | picks member from +0x728 table by byte +0x124 | I |
| 0x7000d1cdc0 | sets state bytes +0xbc and +0xcc then starts pitch via f_7001688770 | I |
| 0x7000d1d190 | clears byte +0xbd and resets via f_7001671720(0) | I |
| 0x7000d1d1ac | reads object at +0x428 and toggles f_70016617c0 twice | I |
| 0x7000d1d314 | sets 0.5 float parameter and calls f_70005e6b40 with code 0x75 | I |
| 0x7000d1d3bc | loads global object at +0xfd0, calls f_7000219fb0, tails f_7000183cf4 | I |
| 0x7000d1d484 | stores flag byte +0xbc, calls f_7000d1d610 and f_7000d1d1ac, tails f_70003aaed8 | I |
| 0x7000d1d610 | memsets 0x11c bytes at +0xa90 to 0xff, clears +0x94/+0xb8 | C |
| 0x7000d1d8bc | selects +0x128 array slot by byte +0x124, tails f_700015540c | I |
| 0x7000d1d980 | releases child objects at +0x18 and +0x20, tails f_70001559e8 | I |
| 0x7000d1db34 | 437-op body reading the +0x128 array, tails f_70001559e8 | I |
| 0x7000d1e244 | bounds-checks index 0x20, returns element +0x18 or +0x48 | I |
| 0x7000d1e2bc | vtable slot 7 update; tests f_70000a7430 then calls f_7001824b74 | I |
| 0x7000d1e798 | returns 1 when global +0x728 object byte +0x124 is zero | I |
| 0x7000d1e7b8 | returns byte +0x124 of the global +0x728 object | I |
| 0x7000d1e7d0 | clamps index under 3, returns +0x128 element field +0x18 | I |
| 0x7000d1e89c | clamps index under 3, indexes +0x128, returns element +0x18 | I |
| 0x7000d1e970 | returns byte +0x125 of the +0x128 slot chosen by +0x124 | I |
| 0x7000d1e99c | returns byte +0x125 of the indexed +0x728 array entry | I |
| 0x7000d1e9c0 | validates +0x258 index against 0x20, returns array element +0x48 | I |
| 0x7000d1ea3c | tests index+1 and the 0x20 bound, returns element +0x10 | I |
| 0x7000d1eaf4 | null-checks object, bounds +0x258/+0x25c indices, returns +0x10 | I |
| 0x7000d1ebb0 | bounds-checks index then tails f_70003488e0 | I |
| 0x7000d1ec74 | bounds-checks index and returns the entry field +0x148 | I |
| 0x7000d1ed3c | selects +0x728 slot by byte +0x124, tails f_7000206034 | I |
| 0x7000d1ed64 | reads +0x18 handle, returns field +0x10 at index x1-0x25 | I |
| 0x7000d1edc0 | returns 1 when f_70000a7870 true, else tails f_7000280404 | I |
| 0x7000d1ee18 | returns 1 when f_70000a77f0 true, else tails f_7000206468 | I |
| 0x7000d1ee5c | clears byte +0xb8 and the +0x428 child byte +0x22 | I |
| 0x7000d1ee78 | tests +0xba flag and six mode predicates, compares byte 0xc | I |
| 0x7000d1eef4 | game-state update: reads +0xb70 child byte +0x5b, calls six handlers | I |
| 0x7000d1f504 | tests five mode predicates then dispatches vtable slot +0x38 | I |
| 0x7000d1f5a4 | vtable slot 46: loads +0xd50, memsets, tails f_7000394680 | I |
| 0x7000d1f624 | wraps f_7000d1f640 and returns its +0x10 field | I |
| 0x7000d1f640 | resolves an entry from +0xa8/+0xac/+0xb0 fields | I |
| 0x7000d1f75c | returns the +0x10 field plus 0x158, tails f_70017a0b4c | I |
| 0x7000d1f7f4 | returns +0x998 member of the +0x128 entry unless flag set | I |
| 0x7000d1f840 | tests singleton f_70008e0510 byte +0x1169, reads +0xfd0 | I |
| 0x7000d1f898 | tests singleton byte +0x1169 then reads global +0xfd0 | I |
| 0x7000d1f8e8 | tests singleton byte +0x1169, forwards to f_7000a17740 | I |
| 0x7000d1f938 | guards the +0x1169 flag then calls f_7000a166f0 (reward_item_id) | C |
| 0x7000d1f998 | returns 1 when the global +0x70 pointer is non-null | I |
| 0x7000d1f9b0 | forwards the +0x70 pointer and a bool to f_70009faac0 | I |
| 0x7000d1f9cc | returns byte +0x6c minus byte +0x69 of the +0x70 object | I |
| 0x7000d1f9f4 | returns byte +0x69 of the +0x70 object | I |
| 0x7000d1fa14 | returns the dword +0x6c of the +0x70 object | I |
| 0x7000d1fa34 | returns dword +0x70 minus byte +0x68 of the +0x70 object | I |
| 0x7000d1fa5c | forwards the +0x70 object +0x60 to f_70009ffc70 | I |
| 0x7000d1fa7c | forwards the +0x70 object +0x60 to f_70009ffdf0 | I |
| 0x7000d1fa98 | calls f_70009ff5d0 then f_70009ff5e8 on the +0x60 sub-object | I |
| 0x7000d1fadc | calls f_70009ff600 on +0x60 and returns 2 when absent | I |
| 0x7000d1fb0c | null-guards x1 and the object, tails f_70009ff540 | I |
| 0x7000d1fb2c | forwards the +0x60 sub-object to f_70009ff630, returns 0 if absent | I |
| 0x7000d1fb4c | builds a 3-byte stack arg and calls f_70009ffea0 on +0x60 | I |
| 0x7000d1fb8c | forwards the +0x60 sub-object to f_70009ffcf0 | I |
| 0x7000d1fbac | resolves the node via f_7000d1f640, returns bool from f_7000302848 | I |
| 0x7000d1fcd0 | resolves the node then reads f_70001b0418 field +0x124 | I |
| 0x7000d1fd84 | returns 1 when the node field +0x170 equals 0xc | I |
| 0x7000d1fdb8 | returns 1 when the node field +0x170 equals 0x14 | I |
| 0x7000d1fdec | returns 1 when the node field +0x170 equals 0x10 | I |
| 0x7000d1fe20 | tests node field +0x170 masked with 0xfffffffb equals 0x10 | I |
| 0x7000d1fe5c | compares field +0xac with the +0x728 byte +0x124, returns match | I |
| 0x7000d1fea0 | resolves the current +0x728 slot, calls f_700076e640 then f_70017651d0 | I |
| 0x7000d1ff90 | resolves +0x728 slot and calls f_700076e3b0/f_700076e640/f_70017651d0 | I |
| 0x7000d20080 | selects the slot by +0x124 then calls f_7001822a34/f_7001822ab8 | I |
| 0x7000d20180 | empty body; no operations recovered | H |
| 0x7000d20190 | indexes 0xba8-byte records at +0xc88, reads word +0x30 | I |
| 0x7000d20238 | sets byte +0xbd and calls f_7001671720(1) and f_7000d1d1ac | I |
| 0x7000d20260 | tests f_70000a7f40 mode, applies values via f_7000a59174 | I |
| 0x7000d2042c | returns 1 when the f_7000d81dd8 result dword +0x40 is set | I |
| 0x7000d2045c | calls f_7000d16568 then f_7000d18070 on the saved args | I |
| 0x7000d20494 | dispatches virtual +0x138 on the +0xb70 object, then +0x90 | I |
| 0x7000d20518 | dispatches virtual +0x138 on the +0xb70 manager, tails f_7000280404 | I |
| 0x7000d2068c | reads the +0x6d0 object at offset 0xa5ec, calls f_7000239204 | I |
| 0x7000d20788 | tests the +0xb70 object dword +0x48 then calls f_7000238ef4 | I |
| 0x7000d20a10 | compares the +0xcc index then calls f_70001b0bec and presentation helpers | I |
| 0x7000d20bd0 | clamps the index under 4 then calls f_70018688e4/f_70013402e0 | I |
| 0x7000d20c64 | clamps the index under 4, forwards to f_70018688e4 then f_70013402e0 | I |
| 0x7000d20cdc | indexes 0x790-byte records, ORs fields +0x14/+0xf34/+0x16c4 | I |
| 0x7000d20d2c | indexes 0x790-byte records, ORs fields +0xc/+0xf2c/+0x16bc | I |
| 0x7000d20d7c | tests bits of +0x14/+0x7a4/+0x16c4, returns 3 or -1 | I |
| 0x7000d20dd8 | selects slot 0 or 1 by byte +0x124, returns dword +0x12c | I |
| 0x7000d20e18 | forwards the +0x970 object to f_7000d55c14 | I |
| 0x7000d20e28 | forwards the +0x970 object to f_7000d55ae4 | I |
| 0x7000d20e38 | loads the +0xa08 object and calls f_7000d55688 with false | I |
| 0x7000d20e4c | tests f_7000d55b00 on +0xa08 then resolves f_7000d1f640 | I |
| 0x7000d20ec0 | dispatches virtual +0x30 then +0xd8 on the +0x1e8 object | I |
| 0x7000d21014 | constructs descriptor: vtable from +0x238, zeroes +0x18..+0x34 | I |
| 0x7000d21048 | resets descriptor bytes +0x18/+0x19 and dwords +0x30/+0x34 | I |
| 0x7000d21090 | sets vtable from +0xf80 and releases +0x28 via f_70015410b4 | I |
| 0x7000d210fc | loads the pointer at +0x48 and stores x1 at its +0x30 | I |
| 0x7000d21328 | builds descriptor from the +0x240 table, clears +0x38/+0x50/+0x68 | I |
| 0x7000d21b98 | virtual ctor: vtable from +0x240, calls f_7000d21090/f_7001541118 | I |
| 0x7000d21c80 | bounds-checks byte index at most 0x1d, returns dword +0x80 | I |
| 0x7000d21ce8 | bounds-checks byte index at most 0x1d, returns dword +0xf8 | I |
| 0x7000d21d4c | scans entries, counts field +0x174, calls f_70006aba54 | I |
| 0x7000d22634 | builds descriptor from the +0x248 table, calls f_70008e5760 | I |
| 0x7000d229d0 | virtual ctor: vtable from +0x248, calls f_7000d21090/f_7001541118 | I |
| 0x7000d22aa4 | bounds-checks byte index against the +0x70 vector, tails f_7000d256a0 | I |
| 0x7000d22ce4 | builds descriptor from +0x250, clears +0x38/+0x50/+0x7c, calls f_7000d22da0 | I |
| 0x7000d23168 | virtual ctor: vtable from +0x250, calls f_7000d21090 then f_7001541118 | I |
| 0x7000d23218 | bounds-checks byte index at most 0x13, returns dword at +0xbc+4i | I |
| 0x7000d23238 | bounds-checks byte index at most 0x13, returns dword at +0x10c+4i | I |
| 0x7000d23258 | counts non-negative dwords in the +0xbc..+0xc4 array | I |
| 0x7000d235cc | copies +0x18/+0x50 members into +0x58/+0x88 via f_70000e3b50 | I |
| 0x7000d236a0 | builds descriptor with table +0x260, clears +0x38/+0x50/+0x68 | I |
| 0x7000d236f4 | builds descriptor storing the -1 pattern at +0x80, calls f_7000d23774 | I |
| 0x7000d23bb8 | virtual ctor: vtable from +0x260, calls f_7000d21090/f_7001541118 | I |
| 0x7000d23c90 | builds a basic_string from a name-table entry via strlen/memmove | C |
| 0x7000d23d68 | bounds-checks byte index at most 4, returns dword at +0x90+4i | I |
| 0x7000d23d88 | bounds-checks byte index at most 4, returns dword at +0xa4+4i | I |
| 0x7000d23da8 | counts set dwords at +0x90..+0xa0 and returns the total | I |
| 0x7000d23de0 | resets item descriptor bytes +0x38/+0x39/+0x50 | I |
| 0x7000d242c4 | packs item descriptor from six accessors into +0x8/+0xc/+0xc8 | I |
| 0x7000d243ec | builds descriptor from the +0x270 table and tails f_7000a63c90 | I |
| 0x7000d24598 | virtual ctor: vtable from +0x270, tails f_7000a63c90 | I |
| 0x7000d247f0 | releases the +0x30 member via f_70015410b4 when +0x20 is set | I |
| 0x7000d2485c | zeroes a 0xf0-byte structure and clears the +0xa0 pointer | I |
| 0x7000d248b0 | copies the +0xe0 range into +0xe8, calls f_70008d9520 | I |
| 0x7000d25390 | compares two f_7000d210f4 results, returns first >= second | I |
| 0x7000d253d0 | compares two f_7000d210f4 results, returns first <= second | I |
| 0x7000d25404 | binary-searches a vector for the key via f_7000d27090 | I |
| 0x7000d25470 | bounds-checks the index against vector +0x8 and returns the element | I |
| 0x7000d254e0 | scans the vector until f_7000d210e4 matches, returns the iterator | I |
| 0x7000d25570 | divides the +0x20 vector count by 24 and returns element x1 | I |
| 0x7000d255c0 | divides the +0x50 vector count by 24 and returns element x1 | I |
| 0x7000d25610 | bounds-checks the 0x38-stride vector +0x50, returns element or null | I |
| 0x7000d25650 | divides the +0x68 vector count by 24 and returns element x1 | I |
| 0x7000d256a0 | divides the +0x80 vector count by 24 and returns element x1 | I |
| 0x7000d256f0 | searches the tree at +0xa0 by key +0x1c, returns found | I |
| 0x7000d25740 | walks the 0x38-stride vector +0x50 calling f_7000d282e0 | I |
| 0x7000d25870 | destroys vector +0x8 entries via f_7000d247f0, then f_70008d9520 | I |
| 0x7000d259bc | parses inventory JSON via f_7000d25f90, logs the parse-failure string | C |
| 0x7000d25ca4 | parses quantity/items JSON via f_7000d25010, logs parse failure | C |
| 0x7000d26ea4 | lazily allocates the +0x730 object and constructs it with f_7000d2485c | I |
| 0x7000d26eec | destroys and frees the +0x730 object, clears the pointer | I |
| 0x7000d26f28 | resets the +0xe8 read cursor to the begin pointer +0xe0 | I |
| 0x7000d26f40 | looks up an id in vector +0xe0 with wmemchr, throws on miss | C |
| 0x7000d279e0 | sorts a vector of at most 5 elements via f_7000d27d30 | I |
| 0x7000d27d30 | invokes the comparator vtable slot 0 on two elements | I |
| 0x7000d27e80 | reorders the element range x0..x1 with a 255-op rotation loop | I |
| 0x7000d282e0 | large container rebuild using f_7000d29cf0 and f_7000d2a300 | I |
| 0x7000d29ac0 | erases container elements, calling f_7000d2a300 and f_7000d2a1c0 | I |
| 0x7000d29cf0 | compares sort keys +0x4 of three elements, calls f_7000d2a1c0 | I |
| 0x7000d29f50 | partitions a 0x38-stride range by key, calls f_7000d29cf0 | I |
| 0x7000d2a1c0 | copies a string element (inline or heap) and calls f_7000d2a300 | C |
| 0x7000d2a300 | relinks elements comparing +0x4 keys, calls f_7000d29cf0 | I |
| 0x7000d2a4b0 | builds a sorted vector copy via f_7000d2a618 then f_7000d2a62c | C |
| 0x7000d2a640 | builds descriptor from the +0x268 table, tails f_7000a64d90 | I |
| 0x7000d2a7a0 | virtual ctor: vtable from +0x268, calls f_7000a65150 | I |
| 0x7000d2a904 | builds descriptor from +0x258 for supported_archetypes, calls f_70008e5760 | C |
| 0x7000d2ad18 | virtual ctor: vtable from +0x258, calls f_7000d21090 | I |
| 0x7000d2ae58 | stores two vtable pointers from +0xc0 and calls f_70008a8954 | I |
| 0x7000d2aee4 | destructor: restores vtable +0x2b0, frees +0x10 via f_700178a5a4 | I |
| 0x7000d2af50 | deleting destructor: calls f_7000d2aee4 then frees the object | I |
| 0x7000d2af74 | deleting destructor of the base at -0x8, then frees | I |
| 0x7000d2b024 | vtable slot 16: frees the owned +0x10 object | I |
| 0x7000d2b7a4 | checks menu byte +0x170 then calls f_70004cc400 (Exit) | C |
| 0x7000d2c494 | calls f_7000db6afc then f_7000db6e54 (Exit) when true | C |
| 0x7000d2c610 | rebuilds an array from the +0x20 count, calls f_7000d55e08 | I |
| 0x7000d2cb54 | compares +0x740 state with x2/x3 words, calls f_70004bc4f0 | I |
| 0x7000d2cda4 | huge switch dispatching virtual +0x30 on the +0xff0 object | I |
| 0x7000d30bc4 | vtable slot 6 state update switching on event code 0x3ea | I |
| 0x7000d320c8 | allocates an 8-byte object holding vtable from +0x2d8 | I |
| 0x7000d32100 | constructs object with vtable from +0x3d8 and calls f_70018c16b0 | I |
| 0x7000d32200 | destructor restoring vtable +0x2d8, frees members, tails f_700179e340 | I |
| 0x7000d32360 | deleting destructor: calls f_7000d32200 then frees the object | I |
| 0x7000d323ac | allocates a 0x2a8b0-byte object and constructs ARHomeColorSecondary | C |
| 0x7000d32458 | allocates a 0x38-byte object and constructs it via f_7000d3df64 | I |
| 0x7000d32490 | builds an upper-case crowd-body path and allocates aligned memory | C |
| 0x7000d32660 | frees and rebuilds objects at +0xd08 using the memory-pool init | C |
| 0x7000d333b8 | allocates 0xb8 and 0x11c buffers and calls f_7000d32940 | I |
| 0x7000d33448 | forwards the +0x308 member to f_7001765070 with flags 0,1 | I |
| 0x7000d33568 | resolves a node via f_70001b0c6c and reads its +0x8 dword | I |
| 0x7000d336f4 | copies +0x158/+0x15c into +0x130/+0x134 then dispatches +0x50 | I |
| 0x7000d33798 | resolves a handle and compares dwords, calls f_7001798dfc | I |
| 0x7000d33890 | guards the +0xb8 handle and dispatches virtual +0x2e0 | I |
| 0x7000d3399c | forwards the +0xb8/+0x20 handle through f_7001797cec | I |
| 0x7000d339c0 | forwards the +0xb8/+0x20 handle to f_7001797c8c | I |
| 0x7000d339dc | dispatches virtual +0x60 then calls f_7000d2cda4 and f_7001356190 | I |
| 0x7000d33a6c | tests f_7001796b78 on the +0x18 object's +0x40 handle | I |
| 0x7000d33b24 | dispatches virtual +0x140 on the +0xb8 handle | I |
| 0x7000d33b58 | dispatches virtual +0x300 on the +0x18 object's +0x20 handle | I |
| 0x7000d33c64 | defaults the argument to the +0xb8 handle, tails f_700179c3e8 | I |
| 0x7000d33c88 | defaults the argument to the +0xb8 handle, tails f_700179c410 | I |
| 0x7000d33ca8 | defaults the argument to the +0xb8 handle, tails f_700179c4b4 | I |
| 0x7000d33cc4 | calls f_7001797c60 on the +0xb8 handle and returns its dword | I |
| 0x7000d33cf8 | defaults the argument to the +0xb8 handle, tails f_7001797c48 | I |
| 0x7000d34340 | deleting destructor: calls f_7000d34090 then frees the object | I |
| 0x7000d34364 | deleting destructor of the base at -0x8, then frees | I |
| 0x7000d3438c | deleting destructor of the base at -0x10, then frees | I |
| 0x7000d343b4 | deleting destructor of the base at -0x108, then frees | I |
| 0x7000d34f0c | clears the large +0x23000..+0x29000 buffers and calls f_7000d352c0 | I |
| 0x7000d352c0 | streams buffers at +0x17e8 via f_700196e998 and f_7001756b80 | I |
| 0x7000d35abc | walks the +0xc8 to +0xb0 handle chain, tails f_7000d1cd78 | I |
| 0x7000d37d10 | large scene update reading +0x728 flags and calling f_70016703f0 | I |
| 0x7000d38394 | creates two resources (0x12, 0xc) then calls f_7001674708 | I |
| 0x7000d38e10 | rebuilds an array sized by the +0x20 object's +0x50 count | I |
| 0x7000d391a0 | rebuilds an array sized by the +0x20 object's +0x60 count | I |
| 0x7000d39528 | clears float sign bit 23, branches on flag bits 6-8 | I |
| 0x7000d39f38 | copies 16 bytes from x1 then chains to f_7001878ef0 | I |
| 0x7000d3a190 | updates the resolved scene object, calls f_700135359c and f_7001674708 | I |
| 0x7000d3ae90 | frame update reading +0x118/+0x11c, calls f_7000d3b680 | I |
| 0x7000d3b680 | resolves handles via f_7001797c48/f_7001797c60 and updates objects | I |
| 0x7000d3b9d0 | builds GPU buffers via f_700197da64/f_7001951a50, dispatches +0x58 | I |
| 0x7000d3c2b0 | guard on lookup f_7001797c48, then 1767-op walk of +0xc8 container | I |
| 0x7000d3df64 | constructor: base f_700179fc04, stores pointer at +0x0, x19 at +0x30 | I |
| 0x7000d3df9c | allocates 0x2a8b0 bytes then calls f_7000d33d14 | I |
| 0x7000d3e260 | dereferences +0xc8 then +0xb0 chain and calls f_7000d2cda4 | I |
| 0x7000d3e404 | unless +0x28 slot is null, queries it via f_7001797c60 | I |
| 0x7000d3e520 | computes an angle using atan2f and f_70019c7bf0 helpers | I |
| 0x7000d3eba0 | reads +0x0 field, saves x2, then calls f_7000d3eda0 | I |
| 0x7000d3eda0 | 601-op routine keyed on boolean x1, reads +0x128, calls f_700184ad00 | I |
| 0x7000d3f844 | initialises +0x17d0 and +0x17c8 after f_7001754ff0, stores +0x10 | I |
| 0x7000d3f894 | zeroes +0xe58, +0x10c0 and +0x1678 fields then tail f_70017550b4 | I |
| 0x7000d3f8c4 | deleting destructor: calls f_7000d3f894 then free | I |
| 0x7000d3fc40 | deleting destructor: calls f_700179fc20 then free | I |
| 0x7000d3fdcc | deleting destructor: calls f_7001383878 then free | I |
| 0x7000d3fe2c | constructs object from +0x398/+0x388 bases, zeroes +0x10 block | I |
| 0x7000d3ffb0 | initialiser: sets +0x0 from +0xc08, f_7000d4c940, zeroes +0x818 | I |
| 0x7000d3ffe4 | deleting destructor: calls f_7000d3ffb0 then free | I |

</details>
<details>
<summary>0x7000d40000 – 0x7000d7ffff · 505 functions</summary>

| Address | Role | Tag |
|---|---|---|
| 0x7000d40080 | zeroes +0x158 then tail-calls f_7000d47d50 | I |
| 0x7000d40138 | calls f_7001824b74 with 4, stores masked result at +0x24 | I |
| 0x7000d40368 | checks +0x170 flag, clears +0x188, calls f_70000c44b0 | I |
| 0x7000d40504 | reads flag +0x167 and float +0x3bc, calls f_70005e6b40 | I |
| 0x7000d40630 | 315-line update gated on +0x18 field compared with 2, calls f_7001664f40 | I |
| 0x7000d40aa0 | bails when +0x18 > 2, else calls f_7001664f40 after 156 ops | I |
| 0x7000d40d80 | gated on f_70000a77f0 result, then 399 ops and f_7000206020 | I |
| 0x7000d41438 | sets +0x170=1 and +0x171=arg, then calls f_70016703f0 | I |
| 0x7000d4156c | sets +0x176=1 then calls f_7000d41660 with 5 args | I |
| 0x7000d41660 | bails when +0xe5c > 19, else 626-op state routine | I |
| 0x7000d42004 | stores f_700166f8f4 result at +0x176 then calls f_7000d41660 | I |
| 0x7000d42074 | reads +0x1f0 guard, then +0x1e8->+0x6c count compared with 4 | I |
| 0x7000d420e0 | indexes +0x660 table then calls f_70000c1230 with index 3 | I |
| 0x7000d421e0 | looks up +0x660 entry with key 3, then f_7000329ff4 | I |
| 0x7000d422e0 | calls f_7000339338 on +0x6a8+0x32a0 record, returns comparison | I |
| 0x7000d423a0 | invokes f_7000339338 on the +0x32a0 sub-record and returns result | I |
| 0x7000d42450 | looks up +0x6a8+0x3210 via f_70001c7360, tests byte +0x41 | I |
| 0x7000d42488 | reads frame byte +0x68 then forwards to f_70005e8834/f_70005e6b40 | I |
| 0x7000d42554 | writes LD32[+0xe64] through x1, returns x+1 != 0 | I |
| 0x7000d4256c | sets +0xe60=1, then update unless flag bit x2 set | I |
| 0x7000d42618 | issues event id 0x2a1 via f_70005e8834 and f_70005e6b40 | I |
| 0x7000d42678 | returns +0xe5c only when byte +0xe62 is non-zero | I |
| 0x7000d4268c | indexes 0x9c-stride array at +0x22c, compares float fields | I |
| 0x7000d426dc | compares +0x18 with +0x14, then 513-op loop via f_7000206020 | I |
| 0x7000d42e6c | linear search of 16-byte entries between +0x18c and +0x1cc | I |
| 0x7000d42f20 | 246-op update of vector at +0x1d0, gated on arg bit | I |
| 0x7000d43350 | returns whether float x1 appears in vector at +0x1d0 | I |
| 0x7000d433b0 | walks the +0x1d0 vector via f_700032a000/f_7000329ecc/f_7000329ff4 | I |
| 0x7000d43560 | returns whether x1 matches an entry of the +0x148 vector | I |
| 0x7000d435e0 | bails unless +0x22c == 5, then reads +0x172, 174 ops | I |
| 0x7000d438d4 | tests +0x170 flag plus value at +0x700 against 25 and 9..11 | I |
| 0x7000d43950 | compares +0x310 minus 9 range, calls f_7000d49010 | I |
| 0x7000d43b90 | iterates +0xe5c entries of the +0x1d0 vector via f_7000d433b0 | I |
| 0x7000d43ce0 | large 1235-op routine gated on +0x165/+0x166 flags | I |
| 0x7000d45100 | container build via f_7000329f5c, f_700032a138, f_700032b648 | I |
| 0x7000d45240 | 443-op rebuild over +0x1d0 entries comparing +0x18c field | I |
| 0x7000d45944 | looks up +0x6a8+0x3210 and tests byte +0x42 | I |
| 0x7000d4598c | forwards four args to f_7000d41660 when flag x2 is set | I |
| 0x7000d45a60 | invokes f_7000339338 on +0x6a8+0x32a0 record, returns 0 | I |
| 0x7000d45ae0 | invokes f_7000339338 on the +0x32a0 sub-record, returns 0 | I |
| 0x7000d45b60 | queries container via f_7000206020 then f_7000329fb8/f_700032b640 | I |
| 0x7000d45cb0 | 529-op update over vector at +0x148, clears node +0x38 | I |
| 0x7000d465c8 | increments +0x184, stores x2 at +0x220, tail f_7000d45cb0 | I |
| 0x7000d465f4 | for arg 1 or 5 calls f_70000a7360 family, tail f_7000d4ba20 | I |
| 0x7000d468b8 | returns whether game field +0x308 equals 2 | I |
| 0x7000d46cd8 | UI update on +0xfc0 list, compares a float with 3.0 | I |
| 0x7000d47198 | combines +0x177 flag with x1 +0x310 and +0x32a | I |
| 0x7000d471bc | if +0x128 is clear, virtual call through vtable +0x58 | I |
| 0x7000d47544 | calls f_70000a7fb0, virtual vtable+0x40, stores +0x136 | I |
| 0x7000d47660 | true when f_7000d1e798 returns 1 and +0x20 >= x9 | I |
| 0x7000d476bc | reads floats at +0x710->+0x14 and selects between -1.0 and 1.0 | I |
| 0x7000d4783c | calls f_7000d476bc and f_7000658994 on the +0xda0 object | I |
| 0x7000d478dc | queries via f_7000206094 and f_7000202030, reads result field | I |
| 0x7000d479b8 | gated on +0x165/+0x166, compares field +0xb with 0x1f | I |
| 0x7000d47c40 | reads vtable field +0xc and +0x808 table, compares ids | I |
| 0x7000d47cd0 | logs HInning then stores +0x20 and calls f_7001824c18 | C |
| 0x7000d47d14 | tail-calls f_7000d80688 with inverted flag from +0x20 | I |
| 0x7000d47d50 | copies +0x144 into +0x18c and +0x19c, calls f_70000c3780 | I |
| 0x7000d47e5c | queries +0x128 owner via f_7000d1f9b0 and returns bool | I |
| 0x7000d47ed0 | branches on f_7000329fb8 result <= 3, returns 5 or 0 | I |
| 0x7000d47ff0 | checks bytes +0x160/+0x161/+0x162 then calls f_7000d45cb0 | I |
| 0x7000d480b4 | sets +0x168=1 and +0x16c=arg, tests +0x144/+0x177 | I |
| 0x7000d48110 | 690-op routine taking min of +0x198 and x23 | I |
| 0x7000d48bd0 | gated on +0x144/+0x177, calls f_70000c1230 and f_70005e6b40 | I |
| 0x7000d48f30 | ORs bit 2 into each 0x9c-stride entry counted by +0xe5c | I |
| 0x7000d48f80 | if +0x1e0 empty, calls f_70000c3780 with 5 and 6 | I |
| 0x7000d49010 | bails when +0x19c is empty, else queries f_7000206020 | I |
| 0x7000d49170 | record lookup +0x6a8+0x32a0 then f_70000c44b0 with 6 | I |
| 0x7000d493a0 | logs Score: %d to %d then 193-op state update | C |
| 0x7000d49734 | returns early when +0x18 <= 2 and +0x128 clear | I |
| 0x7000d49920 | guarded lookup through +0x818 testing byte +0x164 | I |
| 0x7000d49a9c | 4404-byte routine: 1064 ops, f_70000bebe4 and f_70000beca0 | I |
| 0x7000d4abd0 | reads +0x148 node, validates fields +0x8/+0x10 against 0x1c | I |
| 0x7000d4ad30 | tests type +0xbc == 0xf and nested byte +0x5 | I |
| 0x7000d4add0 | checks f_7000329c38 result type 6 and byte +0x10 | I |
| 0x7000d4ae90 | predicate combining f_70013f843c with LD32[+0xbc] | I |
| 0x7000d4aee0 | returns whether type is 6 and byte +0x10 set | I |
| 0x7000d4af8c | issues event 0x286 via f_70005e8834 and f_70005e6b40 | I |
| 0x7000d4afdc | reads +0x660 table field +0xe0, calls f_70000c2edc | I |
| 0x7000d4b280 | bails when arg > 9, else finds +0x1d0 entry, calls f_7000d4afdc | I |
| 0x7000d4b3e0 | searches 0x9c-stride array at +0x22c for value x1 | I |
| 0x7000d4b430 | 302-op call with count 0x11 on the +0xda0 object | I |
| 0x7000d4b934 | state setup calling f_70002077d8, stores flag +0xe6c | I |
| 0x7000d4ba20 | checks +0x158 count then calls f_7000d45cb0 | I |
| 0x7000d4bbbc | sets +0x14 to 2 when arg is 2 and current differs | I |
| 0x7000d4bc18 | advances inning counter +0x20 then logs HInning | C |
| 0x7000d4bcc8 | predicate chain f_700032c9c0/f_70000a77f0 then clears +0x218 | I |
| 0x7000d4be3c | returns LD32[x0 + x1*16 + 0x190] when x1 <= 3 | I |
| 0x7000d4be58 | returns float at x0 + x1*16 + 0x194 when x1 <= 3 | I |
| 0x7000d4be70 | returns +0x138-indexed dword chosen by f_7000d1e798 result | I |
| 0x7000d4be9c | picks f_7000d1e7b8 or f_7000d1e798 from +0x200 value and x1 | I |
| 0x7000d4bec0 | tests LD32[x0 + x1*4 + 0x12c] > 0 | I |
| 0x7000d4cbf0 | sign-extends low byte, +1, bounds 0x13, reads +0xe04, tail | I |
| 0x7000d4cc1c | reads +0x58 count and float +0x50, converts to int | I |
| 0x7000d4cd50 | deleting destructor: calls f_7000d4cd4c then free | I |
| 0x7000d4cd74 | logs Full load time then calls the LoadingScreens_IG loader | C |
| 0x7000d4d070 | hid setup: SetSupportedNpadStyleSet(0) after f_7000007b10 | C |
| 0x7000d4db0c | checks resource 0xbbbdd089 via f_70005398c0, compares with 6 | I |
| 0x7000d4db50 | initialises thread pools via TLS g_currentMemoryPool/g_currentGraphicsPool | C |
| 0x7000d4e294 | reads byte +0x1e of f_7000a6edc0 result | I |
| 0x7000d4e2c4 | loads the +0x1e8 object, runs f_7000d50928, calls f_7000592f30 | I |
| 0x7000d4e950 | loads home umpire index array via Kinematics::CreateLoadHomeUmpIndexArrayAnd | C |
| 0x7000d4ea70 | virtual dispatch vtable+0x1c0 then 683 ops, tail f_7000d88b18 | I |
| 0x7000d4f5c8 | 1114-op scene setup gated on +0xb70 object byte +0x5a | I |
| 0x7000d50928 | initialises subsystem from +0xdc8, +0xd08 and +0xd30 slots | I |
| 0x7000d50ab8 | thunk: loads +0x1e8 field and tail-calls f_7000d50ac8 | I |
| 0x7000d50ac8 | clears +0xc, calls f_700058a9f0/f_700058a9e0 and f_70005a1700 | I |
| 0x7000d50dac | starts SPFX Dissolve effect, passing 0x3c/0x2d/0x1e | C |
| 0x7000d50df0 | spawns SPFX Fade with seven forwarded arguments | C |
| 0x7000d50e94 | calls f_70012f44a8 with 0.25/0.75/0.5 float arguments | I |
| 0x7000d51280 | duplicates a string (max 0x3f chars) into +0xe08 | C |
| 0x7000d512c4 | duplicates a string into +0xe10 with the same 0x3f clamp | C |
| 0x7000d51364 | calls f_70005e6830 for ids 0x61/0x65, tail f_700058a940 | I |
| 0x7000d51748 | calls f_70005e69d0 for ids 0x61 and 0x65 | I |
| 0x7000d51a10 | switch on id 0x12c/0x121/0x11e dispatching two handlers | I |
| 0x7000d51a6c | reads get_LiveGameStats and calls f_700184aca0 | C |
| 0x7000d51c68 | handler calling get_LiveGameStats twice, then f_700184aca0 | C |
| 0x7000d51e1c | calls f_70005e6830 for ids 0x11e/0x12c/0x121 on +0x2a0 | I |
| 0x7000d51e74 | calls f_70005e69d0 for ids 0x11e/0x12c/0x121 on +0x2a0 | I |
| 0x7000d51ec0 | reads away_pitcher_num and live stats, calls f_7001830398 | C |
| 0x7000d52100 | 200-op update via f_700182e3d4 and f_70017cef24 | I |
| 0x7000d52460 | allocates a 0xa88-byte object and stores it at +0x9e8 | I |
| 0x7000d52494 | constructor: sets vtable at +0x0, zeroes +0xa78 and +0xa80 | I |
| 0x7000d524cc | destructor: releases +0xa78/+0xa80 then calls f_700136d4d0 | I |
| 0x7000d52514 | deleting destructor: calls f_7000d524cc then free | I |
| 0x7000d52680 | mode/UI setup calling f_700184e4bc and f_7000d529c0 | I |
| 0x7000d529c0 | compares float at +0x468 with epsilon via f_70018c16b0 | I |
| 0x7000d52b1c | stores value in +0x4c8/+0x4d0 then virtual dispatch +0x50 | I |
| 0x7000d52b7c | copies 16-byte blocks between records at +0x18/+0x38/+0x48 | I |
| 0x7000d53578 | copies record fields from +0xa38 source into +0x10 destination | I |
| 0x7000d53fcc | writes x1 into +0xb80[index], notifies f_7000d543e0 | I |
| 0x7000d53ff0 | switch on arg-0x25 (0..3) dispatching f_7000d54070 | I |
| 0x7000d54070 | dispatch handler: f_70005a1b80, f_70005e86c0, f_7001385a9c | I |
| 0x7000d5422c | returns field +0x30 of object selected by arg-0x25 | I |
| 0x7000d5428c | returns field +0x20 of object selected by arg-0x25 | I |
| 0x7000d542ec | calls SetView then writes the +0xb80 slot | C |
| 0x7000d543b4 | stores x1 into +0x4c8[flag], notifies f_7000d543e0 | I |
| 0x7000d54a8c | indexes +0x7d8 table with x1 & 0x7f, stride 0x790 | I |
| 0x7000d54be0 | allocates 0x3ae0 bytes and constructs Camera via f_7000d55fe8 | C |
| 0x7000d54c68 | destructor: calls f_7000d54ce0 then free | I |
| 0x7000d54ce0 | destroys sub-objects at +0x3310/+0x3260/+0x31d0 | I |
| 0x7000d54de0 | calls f_70003f15d4 then virtual dispatch via f_70003f1650 | I |
| 0x7000d54ea4 | stores byte flag at object+0x8 -> +0x1690 | I |
| 0x7000d54eb4 | vtable ctor: allocates 0xc00-stride slots, calls f_7000d64c90 | I |
| 0x7000d551a0 | constructor zeroing +0x28/+0x2c/+0x33 and writing 6 | I |
| 0x7000d55688 | checks state +0x10 == 3 then dispatches f_7000d5f184 | I |
| 0x7000d55768 | if +0x1690 flag set, calls f_7000d5628c(1) | I |
| 0x7000d557f0 | calls f_7000d56324 on +0x10 then tests +0x1690 | I |
| 0x7000d55838 | forwards x1 to f_7000d563a4 on +0x10, tests +0x1690 | I |
| 0x7000d55888 | clears counter +0x3ad0 on object and +0x18 unit | I |
| 0x7000d558b0 | thunk: tail-calls f_7000d562b4 on the +0x10 object | I |
| 0x7000d558b8 | resets child via f_7000d65518 then f_7000d562b4(1,1) | I |
| 0x7000d558f8 | second reset thunk: f_7000d65518 then f_7000d562b4(1,1) | I |
| 0x7000d55938 | resets +0x18 unit then tail-calls f_700000bc00 | I |
| 0x7000d5599c | selects 0xc00-stride slot +0x1808 then calls f_70003f9f14 | I |
| 0x7000d559d8 | stores flag byte into current 0xc00-stride slot and +0x34 | I |
| 0x7000d559f8 | stores boolean at nested object field +0x5a | I |
| 0x7000d55a14 | resets via f_7000d6550c then tail-calls f_7000d5a670 | I |
| 0x7000d55ae4 | returns whether nested +0x10 object byte +0x30 is nonzero | I |
| 0x7000d55b00 | predicate on state 4 and flags +0x28/+0x2a | I |
| 0x7000d55b48 | returns whether byte at +0x278 is set | I |
| 0x7000d55b60 | tests state 3/4 and returns a masked bit | I |
| 0x7000d55bc4 | thunk: tail-calls f_7000d5b1c4 on nested object | I |
| 0x7000d55bd8 | returns nested byte +0x30 when state is 4 | I |
| 0x7000d55c28 | checks state 2 and nested value in 5..7 | I |
| 0x7000d55c5c | tests f_7000d5b3c8, otherwise tail-calls f_7000d5e870 | I |
| 0x7000d55ca8 | returns LD32[+0x28] of nested object when state is 1 | I |
| 0x7000d55e08 | forwards camera lookup to f_7000d55cd0, the no-camera warning | C |
| 0x7000d55e20 | copies float pair +0x140/+0x148 of current slot into x1 | I |
| 0x7000d55e48 | copies float pair +0x130/+0x138 of current slot into x1 | I |
| 0x7000d55e70 | returns +0x28 of the +0xa40 slot, or zero | I |
| 0x7000d55e94 | returns float at +0x4fc of the slot object | I |
| 0x7000d560a4 | reallocates the +0x10 array with operator new[]/free | I |
| 0x7000d56108 | stores x2 in slot array then virtual call vtable+0x10 | I |
| 0x7000d56140 | frees an array of entries counted by byte +0x0 | I |
| 0x7000d56210 | iterates counted entries then virtual dispatch vtable +0x28 | I |
| 0x7000d562b4 | compares +0x10 with x1 then virtual call vtable +0x18 | I |
| 0x7000d56324 | early-out when counter +0x3ad0 > 2, else compares +0x10 | I |
| 0x7000d563a4 | decrements +0x3ad0 and dispatches entry at stride 0x1390 | I |
| 0x7000d56460 | iterates units counted by byte +0x0 | I |
| 0x7000d564b8 | constructor: calls f_7000d52b1c, zeroes +0x28/+0x38/+0x48 | I |
| 0x7000d564f8 | deleting destructor: calls f_7000d564f4 then free | I |
| 0x7000d566cc | reads +0x120 object and allocates via operator new | I |
| 0x7000d56a84 | stores two ints at +0x1c/+0x20, tail f_7000d56460 | I |
| 0x7000d56c00 | installs pointer to global +0x1a8 at object +0x0 | I |
| 0x7000d56c34 | deleting destructor: calls f_7000d56c30 then frees this | I |
| 0x7000d56ccc | zeroes +0x1c..+0x2c, stores flag at +0x38, tail f_7000d56d64 | I |
| 0x7000d56d44 | bounds-checks index from global +0xb30 (1..10), tail f_7000d581b4 | I |
| 0x7000d5707c | switches on state +0x3c (6 or 3) to update handlers | I |
| 0x7000d57198 | state switch at +0x3c routes to f_7000d6a288 and f_7000d6cf78 | I |
| 0x7000d57330 | when state +0x3c is 1, sets label 0x5e33 at +0x14 | I |
| 0x7000d574bc | state-5 branch loads +0x790 array and calls f_7000d6a02c | I |
| 0x7000d575f8 | state-7 branch writes label 0x5ec4 at +0x14 | I |
| 0x7000d576c0 | reads two ints at +0x18/+0x1c, drives f_7000d57ee8 update | I |
| 0x7000d57964 | handles states 2 and 4, storing label 0x5e34, clearing +0x10 | I |
| 0x7000d57a88 | formats string id 0x5e26 with int from +0x550 into +0x3c | I |
| 0x7000d57b54 | formats string id 0x5e28 with int from +0x550 into +0x3c | I |
| 0x7000d57c54 | stores label 0x5e28 at +0x14, formats via +0x18 object | I |
| 0x7000d57d40 | stores label 0x5ec5 at +0x14 and formats text into +0x3c | I |
| 0x7000d57dfc | queries replay state via f_7000d6dc28/f_7000d57ee8, clears +0x3c | I |
| 0x7000d57ee8 | builds float angle 1.5708 into text row, tail f_7000d542ec | I |
| 0x7000d58090 | state-1 branch sets label 0x5e32 and emits a row | I |
| 0x7000d581b4 | state-1 branch sets label 0x5e34 and posts event 0x60 | I |
| 0x7000d58324 | packs two bytes from x1 into bitfield at +0x34 | I |
| 0x7000d5834c | copies three ints into +0x1c..+0x24, clears flag bit | I |
| 0x7000d583c0 | reads global +0x558, installs pointer at +0x0, walks table | I |
| 0x7000d58618 | sets label 0x64dc then emits text through f_7000d54a8c | I |
| 0x7000d587fc | virtual call via vtable+0x148, then branches on state +0x10 | I |
| 0x7000d589c4 | virtual call vtable+0x148 gates f_700029b5c8 and f_7000293424 | I |
| 0x7000d58aac | virtual vtable+0x148 then emits text and calls f_7000d5a784 | I |
| 0x7000d58ba0 | publishes float 15.0 and calls f_7000d59078, f_7000d5a9cc | I |
| 0x7000d58dc4 | tests flag at +0x31c0+0x24 then runs two update tails | I |
| 0x7000d59078 | large replay-vault update calling f_70000bd358 and f_7000d59948 | I |
| 0x7000d59e24 | tests whether a pointer falls in table range 0x197ca+ | I |
| 0x7000d59e38 | bounds-checked int lookup in table at +0xa8, index <=0x33 | I |
| 0x7000d59e5c | compares input with 0xaf0e and returns a bool | I |
| 0x7000d5a008 | forwards to two init calls, then tail f_700027c760 | I |
| 0x7000d5a020 | computes float ratio then returns 0 or 1 from sign | I |
| 0x7000d5a05c | clears +0x30 when state +0x10 equals 4, loops on float | I |
| 0x7000d5a168 | reads +0x128 sub-object then calls f_7000d20518 and helpers | I |
| 0x7000d5a670 | tests flag +0x30, either returns early or emits a row | I |
| 0x7000d5a784 | when f_70000a75a0 true, reads +0xc00 object field +0x8 | I |
| 0x7000d5a9cc | virtual call via +0x118 gates an update, returns 1 | I |
| 0x7000d5ab60 | switches on arg-1 (0..3) reading table via +0xda8 | I |
| 0x7000d5adf0 | looks up index from +0xc58, emits row, calls f_7000d1cd98 | I |
| 0x7000d5af90 | forwards flag to f_70019c7c24 as 0x19 or 0x1d | I |
| 0x7000d5afd0 | table lookup at +0x178 for result of f_700076c6b0 | I |
| 0x7000d5b008 | switch over 26 codes returning hashed label values | I |
| 0x7000d5b1c4 | range-checks an id against 0x1ae79, returns 0 or 1 | I |
| 0x7000d5b3c8 | checks field +0xa30+0x8 lies in table range 0x2ae1e | I |
| 0x7000d5b3e8 | tests raw pointer against table range 0x2ae1e..0x2ae21 | I |
| 0x7000d5b3fc | destructor: virtual calls vtable+0x78 twice, then frees | I |
| 0x7000d5b6a0 | constructor stores 8 at +0x38 and +0x3c, inits fields | I |
| 0x7000d5cbc0 | fills +0x2c/+0x30 and drives update via f_7000d5d604 | I |
| 0x7000d5d468 | queries f_7001824b74 for value 6 then gathers five values | I |
| 0x7000d5d81c | guards on f_7000d5d468 then checks f_7000d20e18 | I |
| 0x7000d5d94c | builds bitmask 1<<field+0x300 and calls f_7000d5dd7c | I |
| 0x7000d5db00 | gates on f_7001664f40 and sets text row to 0x14 | I |
| 0x7000d5dc58 | sets state +0x20 to 3 and posts event 0xb026 | I |
| 0x7000d5dd7c | copies +0x560 sub-object field +0xe8 into +0x44 | I |
| 0x7000d5e870 | returns whether +0xa30+0x8 lies in the 0x2ae1e range | I |
| 0x7000d5e904 | state step sets mode 4 after f_7000d5d468 and f_70000aa6c0 | I |
| 0x7000d5ed24 | computes an angle with atanf for a measured text row | I |
| 0x7000d5f02c | builds an entry with stride 0xc00 and calls f_70003efdf0 | I |
| 0x7000d5f144 | maps a float to index 0x42-0x44 and reads table +0x2a4 | I |
| 0x7000d5f184 | when +0x1c is 0x57 posts event 0xb026 with +0xa30 data | I |
| 0x7000d5f3ac | 3.9 KB replay-state routine calling f_7000d1f640 and f_7000202030 | I |
| 0x7000d606f4 | 4.2 KB routine calling f_70003488e0 and f_70001551bc | I |
| 0x7000d61794 | 13 KB state-machine body calling f_70003488e0 and f_70001551bc | I |
| 0x7000d64b68 | virtual calls vtable+0x78/+0x98, then tail-forwards vtable+0xb0 | I |
| 0x7000d64bc8 | virtual calls then tail-forwards through vtable+0xa8 | I |
| 0x7000d64c90 | constructor zeroes fields and tail-calls f_7000d64f64 | I |
| 0x7000d64f64 | large update reading +0xa08 object with six helper calls | I |
| 0x7000d659d0 | vtable slot 18: stores arg at +0x1c, calls f_7000d65b74 | I |
| 0x7000d65b74 | reads descriptor word from x3 and calls five d33c accessors | I |
| 0x7000d6602c | wrapper calling f_7000d65b74 then posting event 0x163 | I |
| 0x7000d66130 | switch on code 0x3f/0x61/0x6d/0x11d returning +0x20/+0x24 | I |
| 0x7000d66430 | constructor zeroes fields, installs pointer from global +0x510 | I |
| 0x7000d6647c | destructor frees buffer at +0x20 and reinstalls base pointer | I |
| 0x7000d664b8 | deleting destructor: calls f_7000d6647c then frees this | I |
| 0x7000d664dc | allocates 0x50-byte object and stores it at +0x20 | I |
| 0x7000d66b5c | gates on f_70003e8730 and drives f_7000d675e0, f_7000d6746c | I |
| 0x7000d66ecc | checks f_700076ce78 result equals 6, then lays out text | I |
| 0x7000d6727c | if +0x30 set, adds floats and calls f_7001925d54 | I |
| 0x7000d6746c | stores value at +0x30 and two flags at +0x3d/+0x3e | I |
| 0x7000d675e0 | 2.1 KB text-layout routine using f_7001768370 and f_700176629c | I |
| 0x7000d67e2c | resets +0x30/+0x3d and releases +0x28 sub-object | I |
| 0x7000d67ea8 | handles codes 0x267/0x26e, copies arg+4 into +0x38 | I |
| 0x7000d67f3c | initialises a 0x150-byte structure with memset and 0xff | I |
| 0x7000d680fc | forwards to f_7000d68120 then tail-calls f_7000d683ec | I |
| 0x7000d68120 | resets +0x40 and rebuilds a string through f_700181c83c | I |
| 0x7000d683ec | registers handlers 0x61 and 0x6d, then tail f_7000d68730 | I |
| 0x7000d68730 | unregisters handlers 0x61, 0x6d and 0x29d | I |
| 0x7000d689cc | guards on f_7000d68ae0 and state +0x40, then updates | I |
| 0x7000d68ae0 | state-machine step comparing +0x194 with 2, calls f_7000d69b14 | I |
| 0x7000d6931c | range-checks state +0x40 then builds a text row | I |
| 0x7000d69500 | sets float fields and dispatches on state +0x40 | I |
| 0x7000d69608 | returns whether state +0x40 is at least 0x1d | I |
| 0x7000d69620 | maps state +0x40 (5..10) through table at +0x58d | I |
| 0x7000d69760 | switch on state +0x40 values 0xb..0x10 via table 0x593 | I |
| 0x7000d69a20 | compares timer +0x4c with 0.0166 s and resets +0x4 | I |
| 0x7000d69acc | stores a 16-byte record at +0x360 + index*0x10 | I |
| 0x7000d69af4 | increments counter +0x460 up to 0x10, returns done flag | I |
| 0x7000d69b14 | clears flag bits at +0x464 and syncs several subsystems | I |
| 0x7000d69c80 | iterates entries via +0x6b8, advancing index +0x30c | I |
| 0x7000d69e1c | switch over 32 codes via table +0x599, returns byte +0x168 | I |
| 0x7000d69fb8 | compares bytes +0x6af and +0xd70 for an off-by-one | I |
| 0x7000d6a02c | bounds-checked float read at +0x348+index*4, else -1.0f | I |
| 0x7000d6a04c | reads float at +0xd8 + index*0x18, defaults -1.0f | I |
| 0x7000d6a070 | reads float at +0x150 + index*4, defaults -1.0f | I |
| 0x7000d6a098 | reads float from +0x188 array when index below +0x194 | I |
| 0x7000d6a0b8 | computes a float from flags +0x1b4, +0x1b8 and +0x1c8 | I |
| 0x7000d6a1a0 | inverse branch: float from flags +0x1b4, +0x1b8, +0x1c8 | I |
| 0x7000d6a288 | reads float at +0x60 + index*0x18, defaults -1.0f | I |
| 0x7000d6a2ac | reads one of three floats at +0x198 behind flag +0x1a4 | I |
| 0x7000d6a2d0 | returns one of three bytes at +0x195 + index | I |
| 0x7000d6a2f8 | ring-buffer slot lookup at +0x31c then reads field +0x40 | I |
| 0x7000d6b0b8 | returns cached +0x228 or queries f_70013a5118 when flag set | I |
| 0x7000d6b0dc | bit test of mask 0x017d3c00 for codes below 0x19 | I |
| 0x7000d6b0f8 | index modulo 3 into int array at +0x310 | I |
| 0x7000d6b11c | index modulo 6 into int array at +0x16c | I |
| 0x7000d6b148 | reads floats +0x224 and +0x28, calls f_70017651d0 | I |
| 0x7000d6b208 | reads float at +0x27c + (index mod 6)*4 | I |
| 0x7000d6b234 | reads float at +0x264 + (index mod 6)*4 | I |
| 0x7000d6b260 | counts +0x14c up to 9 then clears float +0x2c0 | I |
| 0x7000d6b2fc | reads float at +0x234 + (index mod 6)*4 | I |
| 0x7000d6b328 | reads float at +0x24c + (index mod 6)*4 | I |
| 0x7000d6b354 | reads floats +0x2b4 and +0x2b8 after a mod-6 index | I |
| 0x7000d6b3a0 | writes double 32.0 at +0xe4 and +0x74 for a slot | I |
| 0x7000d6b560 | acquires the drawing lock then tail-calls f_70013a38d0 | I |
| 0x7000d6b574 | constructor installs vtable and inits +0x530 buffers via f_7000d67f3c | I |
| 0x7000d6b658 | destructor releases +0x560 buffer and the +0x530 list | I |
| 0x7000d6b6c8 | deleting destructor via f_7000d6b658 then free | I |
| 0x7000d6b6ec | initialises replay subsystem: registers pointers, builds sub-objects | I |
| 0x7000d6b84c | virtual call vtable+0x20 then clears subsystem pointers | I |
| 0x7000d6b8a4 | calls f_7000d6b8bc then tail-calls f_70013a3770 | I |
| 0x7000d6b8bc | ORs two global flags and spawns PuffSprite sprites | I |
| 0x7000d6b994 | replay-frame step keyed on +0x518 using f_70013a6bac/f_70013a6238 | I |
| 0x7000d6c0b0 | draws replay UI: sets transforms then calls f_7000d73a60 | I |
| 0x7000d6c2a8 | enables replay mode: sets +0x518 to 0x200000002 | I |
| 0x7000d6c33c | if +0x528 set, rebuilds +0x530 list then tail f_70012d1dd0 | I |
| 0x7000d6c414 | clears +0x541 and re-lays-out the replay UI rows | I |
| 0x7000d6c784 | turns replay off: clears +0x520 and calls ReplayOff helper | C |
| 0x7000d6c8e8 | if +0x528 set, rebuilds entries via f_7000d704c0 and f_7000d71518 | I |
| 0x7000d6caec | toggle: when replay active rebuilds rows via f_7000d6c33c | I |
| 0x7000d6cbe0 | if replay active, calls f_7000d73750 and the ReplayOn helper | C |
| 0x7000d6ccc0 | replay-off path calling ReplayOff then f_7000d6c8e8 | C |
| 0x7000d6cdc4 | single-shot replay on: calls ReplayOn and rebuilds rows | C |
| 0x7000d6ce90 | reads key +0x7b0 and enables replay when code is 2 | I |
| 0x7000d6cf44 | tail-calls f_7000d73030 with mode 1 on +0xf30 object | I |
| 0x7000d6cf58 | tail-forwards the global +0xb60 object to f_7000d73750 | I |
| 0x7000d6cf68 | tail-forwards the global +0xb60 object to f_7000d739c4 | I |
| 0x7000d6cf78 | reads setting 0x2020 then calls f_7000d71274 | I |
| 0x7000d6cfd8 | reads setting 0x2020 then calls f_7000d7126c | I |
| 0x7000d6d034 | reads setting 0x2020 then calls f_7000d71440 | I |
| 0x7000d6d0a8 | reads setting 0x2020 then calls f_7000d71494 | I |
| 0x7000d6d108 | reads setting 0x2020 then calls f_7000d7149c | I |
| 0x7000d6d164 | reads setting 0x2020 then calls f_7000d714a4 | I |
| 0x7000d6d1c0 | reads setting 0x2020 then calls f_7000d714ac | I |
| 0x7000d6d22c | checks +0x3e8 byte and +0x529, rebuilds UI via f_7000d68120 | I |
| 0x7000d6d4c8 | updates state then tail-forwards to f_7000d71c60 with 1 | I |
| 0x7000d6d4fc | guards on flag +0xc48 then releases lock and redraws | I |
| 0x7000d6d530 | builds inning and outs status text from +0x998 scores | I |
| 0x7000d6d83c | predicate: replay enabled and flag +0x3e8 is zero | I |
| 0x7000d6d85c | forwards two ints to f_70013a5130 under the drawing lock | I |
| 0x7000d6d888 | forwards one value to f_70013a47d4 under the drawing lock | I |
| 0x7000d6d8ac | creates a 4-entry buffer record with memset and f_7000536690 | I |
| 0x7000d6d9fc | advances a cursor at +0x238 then reads several settings | I |
| 0x7000d6dbe4 | adds float fields +0x10fc and +0x10ec into +0x10e0/+0xb68 | I |
| 0x7000d6dc40 | looks up +0x10e0 via f_7000d730c0, returns -1 if missing | I |
| 0x7000d6dc7c | predicate on mode +0x1194 using f_7000def924 | I |
| 0x7000d6dd28 | checks mode +0x1194 equals 2 with f_7000def924 result | I |
| 0x7000d6dd80 | when mode is 1 and f_7000def924 true, calls f_7000def934(0) | I |
| 0x7000d6ddb4 | clears mode +0x1194 and toggles focus sprite state | I |
| 0x7000d6de44 | initialises 0x1a28-byte record: clears fields, sets type 0x1f680005 | I |
| 0x7000d6de74 | allocates 0x1a28 bytes, constructs record, stores it at +0xb58 | I |
| 0x7000d6def0 | copies record fields at +0xb58 when the record is active | I |
| 0x7000d6df50 | vtable slot 10: serialises record via 0x10-byte memcpy | I |
| 0x7000d6e1c0 | vtable slot 16: memcpy then virtual dispatch to vtable+0x10 | I |
| 0x7000d6e590 | allocates 0x420-byte object, builds replay UI, registers handler | I |
| 0x7000d6e84c | if f_7001410340 non-null, sets a flag from f_7000d1e7b8 | I |
| 0x7000d6e898 | constructor: clears +0x8, installs vtable, inits +0x284 | I |
| 0x7000d6e8fc | destructor clears +0x18 then recurses on this-0x10 | I |
| 0x7000d6e938 | deleting destructor via f_7000d6e8fc then frees this | I |
| 0x7000d6e95c | deleting destructor on this-0x10 via f_7000d6e8fc | I |
| 0x7000d6ed8c | vtable slot 29: rebuilds +0x18 sub-object with memset and memcpy | I |
| 0x7000d6f1b8 | constructor installs vtable, zeroes +0x20/+0x30, deep body | I |
| 0x7000d6fa68 | constructor sets two 1.0f floats at +0x18 and +0x20 | I |
| 0x7000d6fbfc | constructor installs vtable and clears byte +0x60 | I |
| 0x7000d700c0 | initialises a 0xb68-byte buffer: header 7 then memset | I |
| 0x7000d700e8 | initialises a 0xb68-byte buffer: header 7 then memset | I |
| 0x7000d70114 | initialises buffer header then calls f_7000d70170 and f_7000d70360 | I |
| 0x7000d70170 | measures text at +0x14c with width 0x158 into f_7000d70d8c | I |
| 0x7000d70360 | lays out text: checks code +0x18 against 0x42, tail f_7000d70780 | I |
| 0x7000d70570 | loops 33 times calling f_70017651d0 | I |
| 0x7000d705e0 | checks header bytes then calls f_7000d71284 and f_700181cc30 | I |
| 0x7000d70780 | large text-layout pass over the list at +0x18 | I |
| 0x7000d70d8c | measures and draws wrapped text, ends with a guard release | I |
| 0x7000d71440 | scans records of stride 0x2c, returns field +0x14 | I |
| 0x7000d714ac | measures a string from record +0x998 into a result | I |
| 0x7000d71520 | allocates 0x50 bytes and stores count 10 at +0x0 | I |
| 0x7000d71570 | iterates the list at +0xda0 measuring each row | I |
| 0x7000d71800 | allocator init: warns if already initialised, news an arena | C |
| 0x7000d7199c | thread-safe lazy init using __cxa_guard_acquire and guard release | C |
| 0x7000d71aa0 | destructor: installs vtable at +0x0 and chains base destructors | I |
| 0x7000d71b34 | deleting destructor: calls f_7000d71aa0 then frees the block | I |
| 0x7000d71b58 | deleting destructor on this-0x10: runs f_7000d71aa0 then frees | I |
| 0x7000d71b80 | deleting destructor on this-0x18: runs f_7000d71aa0 then frees | I |
| 0x7000d71ba8 | deleting destructor on this-0x20: runs f_7000d71aa0 then frees | I |
| 0x7000d71be0 | clears the global at +0xf30 and resets the object at +0x28 | I |
| 0x7000d71c14 | returns 1 when counters at +0x6a0 and +0x8d0 match | I |
| 0x7000d71c60 | copies a replay name after checking state at +0x698 | I |
| 0x7000d71e04 | resets then calls the virtual at +0x160 and f_7000d71ea0 | I |
| 0x7000d726f0 | rebuilds a heap buffer from the length stored at +0x0 | I |
| 0x7000d728e0 | grows the 0x1b4-byte replay entry array and copies entries | I |
| 0x7000d72cc0 | decrements the refcount at +0x590 and copies a string | I |
| 0x7000d72e70 | decrements the counter at +0x590, strcpy, thunk at -0x10 | I |
| 0x7000d73020 | clears +0x6a0, +0x8d0 and +0xa98 then tails f_7000d7199c | I |
| 0x7000d73770 | resets +0x698 then calls the virtual method at +0x160 | I |
| 0x7000d739c4 | resets +0x698 and tail-dispatches the virtual at +0x160 | I |
| 0x7000d73a60 | returns a dword from the last 0x1b4-byte replay entry | I |
| 0x7000d73bf0 | returns the address of an entry in the 0x1b4-byte array | I |
| 0x7000d73c40 | zeroes the 0x1b4-byte entry chosen from count +0x6a0 | I |
| 0x7000d73c90 | walks the +0x998 list while count at +0x9d0 is set | I |
| 0x7000d7412c | returns 1 if f_70000aa500 is true, else tails f_70000aa6c0 | I |
| 0x7000d74150 | destructor: installs the vtable at +0x0 and clears +0x688 | I |
| 0x7000d74270 | deleting destructor: calls f_7000d74150 then frees the block | I |
| 0x7000d74440 | destructor frees the element array at +0x8 when flagged | I |
| 0x7000d74558 | constructor: sets the vtable at +0x0 and zeroes +0x8..+0x24 | I |
| 0x7000d74584 | reallocates the array at +0x10 and copies the old items | I |
| 0x7000d745f0 | indexes the array at +0x10 and dispatches vtable slot +0x40 | I |
| 0x7000d746d0 | compares counts at +0x8 and +0x9 and rebuilds the array | I |
| 0x7000d74844 | stores state at +0x1c and +0x24 then logs the flow exit | C |
| 0x7000d74920 | gets a slot object, calls its vtable+0x30 and clears it | I |
| 0x7000d74964 | lazily creates the object cached at +0xb80 with MemAlign | C |
| 0x7000d749c8 | copies the pointer at +0x7a0 to the out-param when non-null | I |
| 0x7000d749f0 | calls f_7000d77d64 then dispatches the virtual at vtable+0x0 | I |
| 0x7000d74a38 | lazily allocates the singleton cached at +0xb78 | C |
| 0x7000d74a80 | zeroes +0xc..+0x34 and constructs the sub-object at +0x390 | I |
| 0x7000d74b1c | handles message ids 0x2e4-0x2e6 setting +0xc and +0xe0 | I |
| 0x7000d74b80 | deleting destructor: calls f_7000d74b7c then frees the block | I |
| 0x7000d74bd4 | copies the singleton at +0xb78 out, returns 1 if set | I |
| 0x7000d74c04 | queries global 0x13 and returns 0 for mode 4 else 8 | I |
| 0x7000d74e4c | stores the callback at +0xd8, formats the name, clears +0xc0 | I |
| 0x7000d74f20 | zeroes the object then snprintfs 0x80 bytes at offset 0xa2d | I |
| 0x7000d74f60 | starts a save: stores mode in +0x20/+0xe9 then runs pipeline | I |
| 0x7000d750f0 | stores the handler at +0xd8 and reports the vtable call result | I |
| 0x7000d75160 | runs the save job for mode at +0x20 after memset | I |
| 0x7000d75900 | returns early when +0xe0 is 2, else advances the save state | I |
| 0x7000d75b14 | copies a name after testing flags at +0x6c0 and +0x44 | I |
| 0x7000d75c78 | runs the save pipeline: f_7000d761dc, f_70011f70e0, f_7000d76b4c | I |
| 0x7000d760e8 | maps f_700076bd10 result 3..5 to a save mode and starts it | I |
| 0x7000d76134 | checks the job mode at +0x20 and resets the buffer | I |
| 0x7000d761dc | indexes the size table at +0x894 by mode at +0x20 | I |
| 0x7000d7630c | advances the save state machine on +0xe0 states 1 and 2 | I |
| 0x7000d764a0 | stores job mode in the global at +0xf98 and copies the name | I |
| 0x7000d76590 | dispatches on flags +0xe8/+0xe9 and the state at +0xc | I |
| 0x7000d76a4c | resumes a save from state +0xc using the callback at +0x10 | I |
| 0x7000d76b4c | builds LE%s file names and fills the save buffer via +0xd8 | C |
| 0x7000d76ee0 | serialises the save with memmove after the +0xd8 callback | I |
| 0x7000d774c8 | copies a 0x20-byte name to +0x1d8 then notifies listeners | I |
| 0x7000d775ac | writes +0x18 and +0xcc into optional out-pointers | I |
| 0x7000d775c8 | creates a 0x188-byte thread-local task at +0xe20 | I |
| 0x7000d77798 | queues a save job when the ready bit is set, querying 0x13 | I |
| 0x7000d77904 | snprintfs the formatted name into +0x24, returns 1 | C |
| 0x7000d77948 | returns the pointer to the buffer at +0xee8 | I |
| 0x7000d77960 | scans the 0x20-byte entries at +0xda0 for a match | I |
| 0x7000d779a8 | sets mode 6 and tails f_7000d7543c with +0xc0/+0xc8 | I |
| 0x7000d779c4 | decodes image bytes through libwebp into the target buffer | C |
| 0x7000d77d64 | inserts new nodes into the list at +0x7e8 via operator new | C |
| 0x7000d77e04 | returns the free space of the mount at +0x800 | C |
| 0x7000d7813c | unmounts the nn::fs volume when the flag at +0xc is set | C |
| 0x7000d78670 | splits a path with strlen/strncmp and stores kind 0xb | I |
| 0x7000d79050 | opens or creates a file and moves its bytes through nn::fs | C |
| 0x7000d798a0 | formats a path with snprintf under a one-time initialiser guard | C |
| 0x7000d79a08 | snprintfs the formatted string when the argument is non-null, returns 1 | C |
| 0x7000d79a4c | returns the byte flag at +0x80d after one-time initialisation | I |
| 0x7000d79ae4 | returns the byte flag at +0x80d (slot 22) after one-time init | I |
| 0x7000d79b7c | returns the byte flag at +0x80d (slot 23) after one-time init | I |
| 0x7000d79c14 | formats the mount path string when the flag at +0xc is set | I |
| 0x7000d79de0 | deleting destructor: calls f_7000d7e694 then frees the block | I |
| 0x7000d79e44 | resets the object with memset/strncpy and sets type 7 | I |
| 0x7000d7a1f4 | deleting destructor for vtable 0x70021d1620, frees after f_7000d7e694 | I |
| 0x7000d7a4c0 | deleting destructor for vtable 0x70021d16d0, frees after f_7000d7e694 | I |
| 0x7000d7a4f0 | stores the input byte at +0xc18 and runs the save step | I |
| 0x7000d7a570 | initialises the +0x1f000 region and allocates list nodes | I |
| 0x7000d7a804 | clears +0xc1a when +0xc19 is set, then releases handle 0x156 | I |
| 0x7000d7a8b8 | sorts and copies save entries into the buffer at +0x1fe08 | C |
| 0x7000d7a9e8 | compares two objects by the +0xf8 field, returns -1/0/1 | I |
| 0x7000d7b4b4 | builds the directory listing string with snprintf under a static guard | C |
| 0x7000d7c800 | resolves a path against the mount table using strncmp | C |
| 0x7000d7d180 | builds a savedata/%s path and opens the save container | C |
| 0x7000d7d554 | zeroes the output then fills it when the +0x5 flag is set | I |
| 0x7000d7d698 | constructs from the singletons at +0x888/+0x890 and clears +0xf80 | I |
| 0x7000d7d87c | constructor: installs the vtable from +0x8a0 then calls f_7000573a90 | I |
| 0x7000d7d960 | deleting destructor: calls f_7000d7d87c then frees the block | I |
| 0x7000d7d984 | copies the pointer at +0x8a8 out, returns 1 when non-null | I |
| 0x7000d7d9b0 | sets type 4 at +0x8 and posts message 0x2e8 | I |
| 0x7000d7d9cc | handles message 0x2e8 by setting the flag at +0x90 | I |
| 0x7000d7d9e0 | zeroes the 0x7f8-byte save object and runs the New_Save_File sequence | C |
| 0x7000d7dcb4 | runs the task on the thread-local allocator at +0xe20 | I |
| 0x7000d7de38 | queues a 0x188 task through the thread-local slot at +0xe20 | I |
| 0x7000d7e040 | drives the save state machine from the pointer at +0x8a8 | I |
| 0x7000d7e220 | constructs the sub-object at +0x260 and calls f_7000d7a570 | I |
| 0x7000d7e290 | constructor: sets the vtable from +0x870 then tails f_7000d7a804 | I |
| 0x7000d7e2d4 | formats the %s%016X key then yields the thread | C |
| 0x7000d7e58c | constructs from the singletons at +0xad0/+0xaa8, sets +0x8 | I |
| 0x7000d7e620 | constructs with the +0xaa8 singleton and sets the +0x60 slot | I |
| 0x7000d7e694 | installs the vtable and releases the +0x680 member when +0x58 set | I |
| 0x7000d7e6e0 | frees the +0x680 member and clears the +0x58 flag | I |
| 0x7000d7e728 | lazily builds the +0x680 member while +0x58/+0x59 are clear | I |
| 0x7000d7e7a0 | returns early without +0x48, else reads archive version 1.2.12 | C |
| 0x7000d7e868 | reads archive entries and memmoves them when +0x48 is set | I |
| 0x7000d7ea44 | loads the D_CSTM_SETTINGS custom settings archive and LE%s names | C |
| 0x7000d7ed40 | snprintfs the formatted string into the given buffer, returns 1 | C |
| 0x7000d7ed84 | deleting destructor: calls f_7000d7e694 then frees the block | I |
| 0x7000d7edb0 | resets the object with memset/strncpy and sets type 6 | I |
| 0x7000d7f220 | handles command 1 by memmoving one element out of the array | C |
| 0x7000d7f900 | deleting destructor: calls f_7000d7e694 then frees the block | I |
| 0x7000d7f92c | copies a name into the +0x68 buffer after memset | C |
| 0x7000d7f9ac | tests six predicate calls f_70000a7360..f_70000a8dd0 short-circuiting | I |
| 0x7000d7fae0 | guarded by f_7000d7f9ac, then runs f_70001db950 and f_70001e3f98 | I |
| 0x7000d7fc00 | updates the +0x10 field when the f_7000d7f9ac predicate holds | I |
| 0x7000d7fdf4 | constructs: stores kind at +0x10 and count 0x100 at +0x14 | I |
| 0x7000d7ffe8 | advances the cursor over the array at +0x8 bounded by +0x10 | I |

</details>
<details>
<summary>0x7000d80000 – 0x7000dbffff · 391 functions</summary>

| Address | Role | Tag |
|---|---|---|
| 0x7000d80688 | increments the counter at +0x8 and resets the +0xc entry | I |
| 0x7000d80728 | tests f_7000d807d8 and f_7000d8087c then updates the +0x8 vector | I |
| 0x7000d807d8 | queries action 0xa1 through f_70018688e4 and returns the flag | I |
| 0x7000d8087c | calls the virtual at +0x178 of the object at +0xb70 | I |
| 0x7000d80aec | checks mode 0x19 at +0x5b0 then runs the input predicate chain | I |
| 0x7000d80c80 | returns f_70000a7360 AND whether +0xc is at most 2 | I |
| 0x7000d80cd0 | queries global 0x13 and indexes +0x128 when it is 6 | I |
| 0x7000d80d60 | acquires resources 0x2a0 and 0x2a1, then a third | I |
| 0x7000d80dd0 | reads two ints at x1, calls f_7000d1e798, tails f_7000d81570 | I |
| 0x7000d80e10 | reads ints at x1+8/+0x10, calls f_7000d1e7b8, tails f_7000d81570 | I |
| 0x7000d80e50 | forwards the +0x0/+0x8 message via f_7000d1e798 to f_7000d81570 | I |
| 0x7000d80e90 | builds the +0x8 message reply from the stats accessors | I |
| 0x7000d81510 | releases resources 0x29f, 0x2a0, 0x2a1 and 0x2a2 | I |
| 0x7000d81570 | large reply builder reading +0x688 and the stats getters | I |
| 0x7000d81d4c | allocates a 0x148-byte object and stores it at +0x228 | C |
| 0x7000d81d9c | destroys and clears the singleton cached at +0xb68 | I |
| 0x7000d81de8 | allocates a 0x168-byte array and stores count 10 at +0x4 | C |
| 0x7000d81e1c | frees the +0x900 object and releases resources 0x5f/0x71 | I |
| 0x7000d81ee0 | acquires resources 0x5f and 0x71 then tails f_7000d821c0 | I |
| 0x7000d820a8 | stores the +0x908 pointer into the +0x6f8 global slot at +0xa1e8 | I |
| 0x7000d820d0 | resets the message: zeroes +0x19..+0x40 and the pointers | I |
| 0x7000d821c0 | fills the table from the +0xda0 object using the card getters | I |
| 0x7000d82570 | dispatches on (x0-1) at most 3 through the +0x20 table | I |
| 0x7000d82690 | clears the message fields at +0x19, +0x21 and +0x40 | I |
| 0x7000d826b0 | scans the list at +0x0 comparing entries while counting | I |
| 0x7000d82738 | resets the flags at +0x18 and +0x14 | I |
| 0x7000d82750 | runs the state update when f_70000a8ef0 is true | I |
| 0x7000d82db0 | core message handler dispatching on the id in x1..x3 | I |
| 0x7000d832f0 | forwards x1..x3 to f_7000d82db0 then f_7000d85204 | I |
| 0x7000d83330 | reads the +0x9e4 count of the +0x6a0 object then forwards | I |
| 0x7000d835b4 | walks the +0x998 list at 0x50 stride collecting entries | I |
| 0x7000d83a60 | switches on action ids 0x154-0x1ff for bullpen changes | I |
| 0x7000d83cb0 | applies the pitcher change to the +0xda0 roster object | I |
| 0x7000d840b0 | appends an entry to the vector at +0x8 when the count allows | I |
| 0x7000d84380 | updates every entry in the +0x8 array via f_7000d1e798/f_7000d1e7b8 | I |
| 0x7000d845c0 | big dispatcher over the message array at +0x8 with count +0x10 | I |
| 0x7000d84f40 | indexes the +0x128 pointer table by (x1>0) and reads +0x18 | I |
| 0x7000d84fd8 | iterates the 0x24-byte elements at +0x8 and applies an update | I |
| 0x7000d85204 | resolves the entry through the +0x128 table then broadcasts it | I |
| 0x7000d85350 | iterates 0x24-byte entries and posts resource 0x2ac | I |
| 0x7000d855fc | runs the six sub-updates of the pre-play state | I |
| 0x7000d857b0 | large pre-play update gated by f_70000a82e0, ends in f_7000d840b0 | I |
| 0x7000d86250 | reads the +0x120 count and updates the pitcher rows | I |
| 0x7000d863d4 | handles the +0x120 selection for the pre-play prompt | I |
| 0x7000d86820 | processes the pending action list when the +0x21 flag is set | I |
| 0x7000d86b04 | handles the +0x26 flag path then tails f_7000d18774 | I |
| 0x7000d86e04 | queries entry availability at +0x9e4 for the +0xda0 object | I |
| 0x7000d86ea0 | sends type 3 to the +0x660 object via f_70000c1230 | I |
| 0x7000d86f50 | fills a bullpen row by walking the +0x998 list | I |
| 0x7000d87120 | fills the next bullpen row from the same +0x998 list | I |
| 0x7000d8721c | returns whether the 0x24-byte entry at +0x10 is inside +0x0 | I |
| 0x7000d8728c | calls f_7000d840b0 then tails f_7000d19fd0 with flag 1 | I |
| 0x7000d87370 | checks pitcher availability and shows the no-pitchers screen | I |
| 0x7000d874ec | lazily creates the help overlay cached at +0xb70 | C |
| 0x7000d87564 | destroys the +0xb70 object through vtable slot 1 and clears it | I |
| 0x7000d8759c | constructs the Help object whose vtable comes from +0xcb0 | C |
| 0x7000d875d0 | deleting destructor: calls f_7000d875cc then frees the block | I |
| 0x7000d878e0 | clears the 0x4100-byte table based at +0x9f8 | I |
| 0x7000d88258 | looks up entry x0 (max 0x4f) in the 0xd0-byte table | I |
| 0x7000d88630 | loads from the +0xa20 object and runs the menu update | I |
| 0x7000d88b20 | reads slot +0x23c8 of the +0x9f8 table and notifies | I |
| 0x7000d88d58 | returns the 0x18-byte entry at +0xa08 indexed by x0 | I |
| 0x7000d88db4 | copies the pointer at +0xf38 to the out-param, returns 1 | I |
| 0x7000d88de4 | gets entry x0 from the 0xd0 table and moves its +0x10 | I |
| 0x7000d88ea4 | gets entry x0 from the 0xd0 table and moves its +0x40 | I |
| 0x7000d88f64 | gets entry x0 and hands its +0xa0 to f_700033e974 | I |
| 0x7000d89024 | walks the +0xa08 list writing per-entry data | I |
| 0x7000d89db0 | swaps two list nodes via f_7000d8a2e0 when both are non-null | I |
| 0x7000d89f20 | splices nodes between the three linked lists at x0/x1/x2 | I |
| 0x7000d8a080 | sorts a bucket chain, switching on (x1-x0)/8 at most 5 | I |
| 0x7000d8a2e0 | merges two sorted lists by comparing the keys at node+0x0 | I |
| 0x7000d8a3f4 | compares two objects by their +0x20 back-links | I |
| 0x7000d8a530 | matches the id at +0x918 then calls the f_70008b84b0 helpers | I |
| 0x7000d8a604 | returns true when global query 0x13 yields 4 | I |
| 0x7000d8a628 | maps query 0 results 3..9 through the +0xaf0 table | I |
| 0x7000d8a664 | returns true when global query 0 yields 9 | I |
| 0x7000d8a684 | returns true when global query 0 yields 3 | I |
| 0x7000d8a6a4 | returns true when global query 0 yields 8 | I |
| 0x7000d8a6c4 | returns true when global query 0 yields 3 or 8 | I |
| 0x7000d8a700 | returns f_70000a8220() result as a low bit | I |
| 0x7000d8a718 | returns f_70000a8df0() result as a low bit | I |
| 0x7000d8a730 | returns f_70000a8e40() result as a low bit | I |
| 0x7000d8a748 | returns f_70000a8f20() result as a low bit | I |
| 0x7000d8a760 | returns negated flag bit at +0xa8 from +0x728 object | I |
| 0x7000d8a77c | tests getter f_7001824b74(0x15) against zero | I |
| 0x7000d8a79c | tests getter f_7001824b74(0x48) greater than zero | I |
| 0x7000d8a7bc | returns f_70000a7360() result as a low bit | I |
| 0x7000d8a7d4 | checks byte getter f_7001824b74(0x13) equals 6 | I |
| 0x7000d8a7f8 | if f_7000d1f998 true, sets flag via f_7000d1f9b0(obj,1) | I |
| 0x7000d8a844 | dispatches virtual [vtable+0xd0] on object at +0xb70 | I |
| 0x7000d8a880 | returns inverted f_7000d1e970() on +0x728 object | I |
| 0x7000d8a8a8 | returns inverted f_7000d1e99c() on +0x728 object | I |
| 0x7000d8a8d0 | returns inverted f_7000d1edc0() on +0x728 object | I |
| 0x7000d8a8f8 | tests f_7000d1ee18 then f_70001b0bb4 on field +0x20 | I |
| 0x7000d8a940 | guarded call to f_700088e520 and f_700089de28, returns 0 | I |
| 0x7000d8a9d8 | guarded call to f_700088e520 and f_700089de28, returns 0 | I |
| 0x7000d8aa70 | calls f_70008898c4 then tests byte at +0x7e92 | I |
| 0x7000d8ab98 | returns 0, an empty stub | I |
| 0x7000d8aba0 | sets x0=0 and tail-jumps to f_7000d8a530 | I |
| 0x7000d8abb0 | compares field +0x918 with argument, clears +0x1c8 | I |
| 0x7000d8aef8 | returns pointer at +0x110 through out parameter | I |
| 0x7000d8af28 | reads subobject +0x8 of pointer at +0x110, dispatches [vtable+0x40] | I |
| 0x7000d8bd34 | returns pointer at +0x118 through out parameter | I |
| 0x7000d8bd6c | returns pointer at +0x118 through out parameter | I |
| 0x7000d8bd9c | lazily allocates and memsets object stored at +0x118 | I |
| 0x7000d8bde4 | frees object at +0x118 and clears the pointer | I |
| 0x7000d8be20 | memsets 0x1380 bytes and clears byte at +0x1380 | I |
| 0x7000d8c080 | memsets 0x780 bytes then builds data via f_70001db950 | I |
| 0x7000d8c388 | long routine calling f_70003fde34 and saving 16 registers | I |
| 0x7000d8c960 | indexes table by byte at +0x1380, tail-calls f_7000d8d210 | I |
| 0x7000d8c98c | indexes table by byte at +0x1380, tail-calls f_7000d8e8a0 | I |
| 0x7000d8c9b8 | indexes table by byte at +0x1380, tail-calls f_7000d8ff40 | I |
| 0x7000d8c9e4 | indexes table by byte at +0x1380, tail-calls f_7000d91560 | I |
| 0x7000d8ca10 | bounds-checks index x1 against +0x1380, returns entry | I |
| 0x7000d8ca44 | selects string pointer by comparing x0 against 0x3b/0x45/0x59 | I |
| 0x7000d8ca90 | writes byte at +0x1394 and calls f_700066cc70, f_700069148c | I |
| 0x7000d8cd20 | tests f_700185bc80 then touches region at +0x1394 | I |
| 0x7000d8cd94 | formats '%d-%d' into buffer at +0x13b2, size 0x100 | C |
| 0x7000d8cdcc | large dispatcher comparing keys 0x87 and 0x88 near +0x1381 | I |
| 0x7000d8e250 | computes element count by 0x18 division, calls f_7000d8e720 | I |
| 0x7000d8e720 | compares float keys at +0x8 across three records | I |
| 0x7000d8f8f0 | computes element count by 0x18 division, calls f_7000d8fdc0 | I |
| 0x7000d8fdc0 | compares float keys at +0xc across three records | I |
| 0x7000d90f20 | computes element count by 0x18 division, calls f_7000d913e0 | I |
| 0x7000d913e0 | compares float keys at +0x10 across three records | I |
| 0x7000d92560 | computes element count by 0x18 division, calls f_7000d92a30 | I |
| 0x7000d92a30 | compares int keys at +0x14 and stores merged record | I |
| 0x7000d92bb0 | frees list head and stores pointer at +0x8 | I |
| 0x7000d92bd0 | resets counters at +0xaa8/+0xab0 and rebuilds list at +0xab8 | I |
| 0x7000d92c38 | allocates 0x358-byte object and initialises fields | I |
| 0x7000d930c0 | vector-like insert using operator new, frees old storage | C |
| 0x7000d931e0 | looks up entry at +0xaa8 and dispatches [vtable+0x18] | I |
| 0x7000d93260 | walks vector bounds at +0x128 comparing begin and end | I |
| 0x7000d93320 | inserts into vector at +0x128, tail-calls f_70000001d0 | I |
| 0x7000d93454 | two virtual calls, f_7000d88258, tail dispatch [vtable+0x48] | I |
| 0x7000d934c8 | chains virtual calls via [vtable+0x88], +0x50, +0x60 | I |
| 0x7000d93580 | dispatches on bit flags 0x4000/0x2000/0x400/0x200 of x0 | I |
| 0x7000d93d80 | builds ACT_PITCH_FILL_%d action, resets +0x18 and +0x88 | C |
| 0x7000d93fd4 | copies field +0xa4 into +0xa0, clears +0xc0 | I |
| 0x7000d94004 | branches on field +0xc8 == 2, calls f_7000dc8760 | I |
| 0x7000d9408c | sets +0xb0 to 8 or 9 from field +0xa8 == 12 | I |
| 0x7000d940b4 | maps flag bits in +0x110 to state written at +0xb0 | I |
| 0x7000d94164 | indexes array at +0x720 by counter +0xa8 | I |
| 0x7000d941e8 | walks array at +0x720 calling f_70000dc68c and f_7000238ef4 | I |
| 0x7000d94420 | returns 0, an empty stub | I |
| 0x7000d94428 | returns object at +0x288 then tail-calls f_700089d4e0 | I |
| 0x7000d94848 | bounds-checks index x1 <= 0x10 in table at +0x18 | I |
| 0x7000d9489c | computes angle with cosf over pitch data at +0x720 | C |
| 0x7000d94ab4 | updates +0xa4 when flag +0x160 set via f_7000dc8bf8 | I |
| 0x7000d94b50 | recomputes +0xa4 with f_7000dc886c when +0x160 set | I |
| 0x7000d94c4c | validates +0x18/+0x20 pointers then calls f_70016703f0 | I |
| 0x7000d94f14 | calls f_70013f1050 when flag +0x160 is set | I |
| 0x7000d94fe0 | large pitch-feedback routine ending in tail f_70005e6830 | I |
| 0x7000d95f9c | routes event 0x93/0x91 to f_7000d9350c/f_7000d93530 | I |
| 0x7000d96738 | writes state constants at +0x10, +0x359 and +0x368 | I |
| 0x7000d9677c | returns f_7000d1fcd0(object from +0x128, 0) as bool | I |
| 0x7000d9840c | returns pointer at +0x550 through out parameter | I |
| 0x7000d985fc | tests virtual [vtable+0xd8] on +0x728 object then f_7000d1ed3c | I |
| 0x7000d99ed0 | sets state +0x10=2 and branches on getter equal 6 | I |
| 0x7000d9a114 | parses atoi argument into field +0x33c | C |
| 0x7000d9a318 | combines two predicates and tests field +0x9cc == 3 | I |
| 0x7000d9a36c | tail-calls atoi on the first string argument | C |
| 0x7000d9a38c | parses atoi then calls f_7000a57d6c, clears +0x6c | C |
| 0x7000d9a490 | queries table at +0x680 for key 0x71 | I |
| 0x7000d9a51c | returns pointer at +0x780 through out parameter | I |
| 0x7000d9a550 | assign/copy operator using operator new, strcpy and memset | C |
| 0x7000d9aa7c | branches on +0x10 == 2, indexes dwords at x0 + x1*4 | I |
| 0x7000d9ac20 | copies string and walks list from +0x18 setting flags | C |
| 0x7000d9ae70 | tests dword at +0x30 + x0*4 equals 2 | I |
| 0x7000d9ae9c | if object at +0x780 has +0x10 == 2, calls f_700089d4e0 | I |
| 0x7000d9af58 | walks +0x780 object entries with +0x10 == 2 | I |
| 0x7000d9b008 | copies name with strncpy/strcpy into object at +0x780 | C |
| 0x7000d9b10c | copies name with strncpy/strcpy into object at +0x780 | C |
| 0x7000d9b21c | assigns name fields at +0x8 via strncpy and strcpy | C |
| 0x7000d9b318 | assigns string fields, clears stack buffer at sp+0x208 | C |
| 0x7000d9b424 | gated by f_70000a7360, checks +0x10 == 2, calls f_700089d4e0 | I |
| 0x7000d9b4b0 | gated by f_70000a7360, checks +0x10 == 2, calls f_700089d4e0 | I |
| 0x7000d9b550 | tail-calls f_7000d9b56c(obj from +0x780, 1) | I |
| 0x7000d9b6f8 | tail-calls f_7000d9b56c(obj from +0x780, 0) | I |
| 0x7000d9b9ac | sets +0x33c and flag +0x340, compares +0x10 == 2 | I |
| 0x7000d9ba48 | stores id +0x33c and copies 0xff bytes to +0x134 | C |
| 0x7000d9c230 | handles event 0xdc, stores +0x344, tail f_70005e69d0 | I |
| 0x7000d9c3a4 | destructor: sets vtable slot 0 and frees pointer at +0x18 | I |
| 0x7000d9c3cc | deleting destructor: sets vtable from +0xac0, frees +0x20 | I |
| 0x7000d9c4a0 | vector-like grow/copy using operator new, strcpy and f_7000d9c630 | C |
| 0x7000d9dba0 | parses atoi with negative check, compares pair at +0x20 | C |
| 0x7000d9dc30 | parses atoi argument into field +0x18 | C |
| 0x7000d9dcd0 | returns 0, an empty stub | I |
| 0x7000d9dcd8 | validates atoi argument then returns 0 | C |
| 0x7000d9dd24 | validates atoi argument then returns 0 | C |
| 0x7000d9dd6c | validates atoi argument then returns 0 | C |
| 0x7000d9ddb4 | atoi then f_7000426eac, returns its low byte | C |
| 0x7000d9de10 | atoi then returns field +0x48 | C |
| 0x7000d9de54 | returns pointer at +0xcd8 through out parameter | I |
| 0x7000d9e5e0 | action handler calling f_7000944008 and f_7000503f80 | I |
| 0x7000d9e8b0 | action handler calling f_7000dbb674 and f_70001db950 | I |
| 0x7000d9eb2c | copies string and reads object at +0x5d8 | C |
| 0x7000d9ecc0 | memsets then formats text with sprintf and f_7000440bb0 | C |
| 0x7000d9f1e0 | copies names and calls f_7000d1e244 with three arguments | C |
| 0x7000d9f630 | builds 'On Base' label via f_7000a17e10 and f_7000d1b870 | C |
| 0x7000d9fc5c | computes index difference x20-x21 and formats with sprintf | C |
| 0x7000d9fdf0 | gated by byte +0x71b, formats then tail-calls f_7000da4070 | C |
| 0x7000da0918 | looks up via f_70008e0510 then tail-calls f_7000da0fc4 | I |
| 0x7000da0fc4 | lookup-and-build routine using f_70008e0510 and f_700181a81c | I |
| 0x7000da1438 | large routine returning via tail f_70005e69d0 key 0x2c8 | I |
| 0x7000da24dc | destructor: sets vtable from +0xb68 and frees pointer at +0x20 | I |
| 0x7000da2504 | deleting destructor: vtable from +0xac8, frees pointer +0x20 | I |
| 0x7000da25c0 | container builder with 0xaf8b tag calling f_7000da38b0 and f_7000da3ae0 | I |
| 0x7000da3040 | copies key string with strcpy into node at +0x18 | C |
| 0x7000da31c0 | inserts node: f_7000da38b0 then f_7000da3040 | I |
| 0x7000da3300 | rebalances container calling f_7000da3e10, constant 0xea1 | I |
| 0x7000da38b0 | orders nodes by float key at +0x220, calls f_7000da3040 | I |
| 0x7000da3964 | copies key string with strcpy into node at +0x18 | C |
| 0x7000da3ae0 | tree insert using strcpy and f_7000da31c0 | C |
| 0x7000da3e10 | tree rotation/copy when count >= 2, uses strcpy | C |
| 0x7000da4070 | second container builder with 0xaf8b tag, f_7000da51c0/f_7000da5280 | I |
| 0x7000da4ad0 | inserts node: f_7000da51c0 then f_7000da3040 | I |
| 0x7000da4c10 | rebalances container calling f_7000da55b0, constant 0xea1 | I |
| 0x7000da51c0 | orders nodes by int key at +0x21c | I |
| 0x7000da5280 | tree insert with strcpy and f_7000da4ad0 | C |
| 0x7000da55b0 | tree rotation/copy when count >= 2, uses strcpy | C |
| 0x7000da5808 | vector assign/insert with operator new, memcpy and memmove | C |
| 0x7000da5ecc | returns true when f_700024c084() equals 4 | I |
| 0x7000da6344 | checks flag +0x9d then dispatches event 0x21d | I |
| 0x7000da6428 | event 0x21d handler building 'PitchFeedback' UI | C |
| 0x7000da6764 | selects table entry at +0x60 indexed by x0 | I |
| 0x7000da70ac | builds a 'Callout' when f_700166a3c0 passes and +0x304 != 4 | C |
| 0x7000da879c | builds pitch parameters from +0x710/+0x920 then f_7000db7210 | I |
| 0x7000da8a00 | branch calling f_7000d1ed3c and f_700028f760 on +0x728 object | I |
| 0x7000da9a34 | routes events 0x224/0x230/0x29d using f_700148ecf0 | I |
| 0x7000da9b60 | destructor: sets vtable from +0x158 and frees pointer at +0x40 | I |
| 0x7000da9b88 | deleting destructor: vtable from +0xaf8, frees pointer +0x40 | I |
| 0x7000da9c50 | vector-like copy using operator new, strcpy, then f_7000da9db4 | C |
| 0x7000da9dc8 | virtual method allocating 0x28 bytes, calls f_70008b84b0 | I |
| 0x7000da9f44 | stores field +0x18 then calls Tick_Flash | C |
| 0x7000da9f80 | parses atoi into +0x10 when value <= 3 | C |
| 0x7000da9fbc | returns pointer at +0xc0, then dispatches event 0x21d | I |
| 0x7000daa488 | event 0x21d handler comparing ids at +0x8 and +0x10 | I |
| 0x7000dab3f4 | copies up to 0xff chars, terminates, then strcat | C |
| 0x7000dab428 | queries virtual [vtable+0xd8] on +0x728 object then f_700028f760 | I |
| 0x7000dab488 | branches on x1 <= 4 then reads table at +0x6f0 | I |
| 0x7000dac8d4 | sets state +0x10=2 and dispatches [vtable+0xf8] on +0xb70 object | I |
| 0x7000dac950 | shows two widgets via f_7000db2b80 and f_7000db6368 | C |
| 0x7000dac96c | hides two widgets via f_7000db2bac and f_7000db6394 | C |
| 0x7000dac988 | returns 0, an empty stub | I |
| 0x7000dac990 | copies field +0x20 to +0x1c | I |
| 0x7000dac9a0 | atoi-bounded setter calling f_7000238ef4 and f_70002317b8 | C |
| 0x7000daca1c | atoi setter that also calls f_70005e6b40 | C |
| 0x7000dacb38 | checks byte +0x39 and f_70000a7fa0 then compares 2 | I |
| 0x7000dacb88 | compares ids around table at +0x998 and returns index | I |
| 0x7000dacc40 | virtual [vtable+0xd8] check then f_7000d1ed3c and f_700028f760 | I |
| 0x7000dacca0 | looks up id from +0x788 in map at +0xda0 | I |
| 0x7000dacdc4 | selects object by +0xcc < 5, reads bytes +0x38/+0x39 | I |
| 0x7000dacdf4 | returns inverted f_7000d1edc0() on +0x728 object | I |
| 0x7000dace1c | returns f_700027c760() after f_70002803f0() as bool | I |
| 0x7000dace38 | if f_7000d1ee18 false returns inverted f_70000b770c | I |
| 0x7000dace8c | queries virtual [vtable+0x68] then table at +0x680 key 6 | I |
| 0x7000dacee0 | atoi argument then f_7000d20a10, returns bool | C |
| 0x7000dacf20 | dispatches [vtable+0x110], reads +0x660, calls f_70000c1230 | I |
| 0x7000dacfac | same dispatch [vtable+0x110] with argument 2, f_70000c1230 | I |
| 0x7000dad044 | tests bit 0xa of field +0xc via f_70001b0bb4 | I |
| 0x7000dad0cc | guards on +0x24 then chains f_70002e8160 and f_700028f760 | I |
| 0x7000dad184 | combines f_70002e8160, f_70002eaca0, f_70002e6b74 into bool | I |
| 0x7000dad230 | returns inverted f_7000d1edc0 result on +0x728 object | I |
| 0x7000dad280 | returns getter 0x13 == 6 when field +0x58 is zero | I |
| 0x7000dad2c0 | if f_7000d1ee18 false returns inverted f_70000a8190 | I |
| 0x7000dad2fc | returns f_70002eaca0() only when f_70002e2348() non-null | I |
| 0x7000dad31c | chains checks f_70002803f0, f_7000280404 and f_7000289480 | I |
| 0x7000dad388 | queries [vtable+0x50] then f_7001340470 and f_7000d1e7b8 | I |
| 0x7000dad454 | returns inverted f_70000a8190() | I |
| 0x7000dad470 | calls f_70000c1230 with 2 and tests result > 0 | I |
| 0x7000dad4b0 | returns 0, an empty stub | I |
| 0x7000dad4c8 | queries table at +0x680 for key 3 | I |
| 0x7000dad4f0 | if f_7000d1edc0 false, chains f_70002803f0 and f_700028f760 | I |
| 0x7000dad568 | tests table lookup key 0xac equals 1 | I |
| 0x7000dad598 | if f_70000a82d0 false, dispatches [vtable+0x100] on +0xb70 | I |
| 0x7000dad5f0 | parses atoi into +0x28 when value <= 3 | C |
| 0x7000dad62c | returns field +0x28 when 1..3, else 0 | I |
| 0x7000dad640 | parses atoi into +0x2c when value <= 3 | C |
| 0x7000dad67c | clamps field +0x2c to 1..3 else returns 0 | I |
| 0x7000dad690 | atoi stored at +0x30 when value 3 or less | C |
| 0x7000dad6cc | clamps field +0x30 to 1..3 else returns 0 | I |
| 0x7000dad6e0 | copies pointer at obj+0x4b0 into out param | I |
| 0x7000dae390 | ORs 0x40000 into flags word, clears field -0x1e | I |
| 0x7000daea44 | stores bool at element +0x3a and index at +0x39 | I |
| 0x7000daf8c0 | tests byte +0x34 then tail-calls one of two handlers | I |
| 0x7000daf908 | dispatches event 0xc through object at +0x998 | I |
| 0x7000daf964 | dispatches event 0xd through object at +0x998 | I |
| 0x7000daf9c0 | runner helper clearing +0x24 fields after argument check | I |
| 0x7000db053c | guard chain over +0x728 object returning boolean | I |
| 0x7000db07d8 | reads +0xb4 of +0x128 object, compares with 14 | I |
| 0x7000db08f4 | indexes table at +0x32a0 by field +0x30, tail-calls | I |
| 0x7000db0934 | returns 100 when field +0x8 equals 2 | I |
| 0x7000db0994 | passes field +0x128 to predicate f_70000b45a0 | I |
| 0x7000db09b4 | compares virtual +0x110 result with a threshold | I |
| 0x7000db0a58 | returns whether sign bit of +0x4 is clear | I |
| 0x7000db0af8 | stores object at +0x58, reads +0x6a8 table | I |
| 0x7000db0b80 | empty stub returning 0 | H |
| 0x7000db0b88 | returns 2 if byte +0x20 set, else parses atoi | I |
| 0x7000db0bfc | large option handler parsing atoi then storing state at +0 | I |
| 0x7000db132c | calls the Show pair on both subobjects | C |
| 0x7000db1348 | calls the Hide pair on both subobjects | C |
| 0x7000db1364 | forwards to f_70000b4720 then returns 0 | I |
| 0x7000db1380 | empty stub returning 0 | H |
| 0x7000db1388 | forwards to f_7001386044 then returns 0 | I |
| 0x7000db13a0 | forwards to f_7001386058 then returns 0 | I |
| 0x7000db13c8 | copies pointer at obj+0x7c8 into out param | I |
| 0x7000db1750 | builds runner arrow widget, stores byte at +0x20 | I |
| 0x7000db2bdc | state switch on +0x728 object then virtual dispatch | I |
| 0x7000db367c | allocates 0x10-byte object holding +0x4b0 pointer and qword | C |
| 0x7000db36dc | allocates 0x10-byte object holding +0x4f8 pointer and qword | C |
| 0x7000db58b0 | sets state +0x10 to 2, tests +0x32a, resets | I |
| 0x7000db591c | atoi stored at +0x24 when value 3 or less | C |
| 0x7000db5958 | clamps field +0x24 to 1..3 else returns 0 | I |
| 0x7000db5a2c | tests +0x128 predicate and returns byte +0x38 | I |
| 0x7000db5a84 | negates f_700149053c result on object +0x1d0 | I |
| 0x7000db5aac | checks flag bits 5 and 6 of a runner object | I |
| 0x7000db5b4c | returns whether helper float reaches 1.0f | I |
| 0x7000db5b74 | calls the Hide pair on both subobjects | C |
| 0x7000db5b90 | calls the Show pair on both subobjects | C |
| 0x7000db5bac | copies pointer at obj+0xad8 into out param | I |
| 0x7000db5d60 | invokes vtable +0xe8 then f_70005e6830 with 3 | I |
| 0x7000db6448 | routes event ids 0xa4/0xa5/0x11a to Perfect handling | C |
| 0x7000db6afc | copies pointer at +0xbc8 into out and clears +0x30 | I |
| 0x7000db6d2c | reads 16-bit value via f_70008bb110 into +0x2c | I |
| 0x7000db6d6c | reads 16-bit value and stores it at +0x28/+0x2c | I |
| 0x7000db6db4 | copies a name string then finds the matching widget | C |
| 0x7000db6eac | allocates and copies a 0x100-byte buffer, frees old | C |
| 0x7000db7018 | destructor resetting vtable pointer, clearing +0x10, calling f_7000dc8610 | I |
| 0x7000db7074 | deleting destructor calling f_7000dc8610 then freeing | C |
| 0x7000db7154 | constructor installing vtable at +0x0 and back-pointer +0xbd0 | I |
| 0x7000db7174 | destructor reinstalling base vtable and clearing back-pointer +0xbd0 | I |
| 0x7000db7194 | deleting destructor calling f_7000db7174 then freeing | C |
| 0x7000db7210 | copies pointer at obj+0xbf0 into out param | I |
| 0x7000db723c | constructor clearing fields and storing self at +0xbf0 | I |
| 0x7000db7268 | destructor reinstalling base vtable, clearing +0xbf0 | I |
| 0x7000db7288 | deleting destructor calling f_7000db7268 then freeing | C |
| 0x7000db72ac | clears byte +0x8 of child at +0x70 | I |
| 0x7000db7360 | runs three update passes then notifies listener at +0x5f8 | I |
| 0x7000db73a4 | largest update pass over the +0x70 object graph | I |
| 0x7000db81fc | second update pass walking +0x70 lists | I |
| 0x7000db8624 | third update pass looping over +0x128 entries | I |
| 0x7000db8aa4 | invokes virtual +0x20 then stores flag at +0x8 | I |
| 0x7000db8ae4 | calls f_70014aac1c with float constant 0.01 | I |
| 0x7000db8b78 | invokes virtual +0x20 then stores flag at +0x8 | I |
| 0x7000db8bb8 | calls f_70014aac1c with float constant 0.01 | I |
| 0x7000db8c4c | clears byte +0x8 of object at +0x428 | I |
| 0x7000db8c64 | gated update touching the +0x5e8 and +0x728 objects | I |
| 0x7000db8dbc | sets float pairs at +0x560 to 1.0f | I |
| 0x7000db8e08 | gathers values then writes float +0x560 | I |
| 0x7000db8fa8 | timeline check then drives drawing object +0xd58 | I |
| 0x7000db91cc | builds packed colour word ending 0xff000000 | I |
| 0x7000db96bc | conditional update of the draw object at +0xd58 | I |
| 0x7000db98f4 | updates widget float +0x560 when state differs | I |
| 0x7000db9af8 | checks game state then routes to f_7000db9ca8 | I |
| 0x7000db9ca8 | queries flag 0x16 through f_70018688e4 on byte +0x680 | I |
| 0x7000db9df4 | guarded call to f_7000db9af8 then f_700148ed8c | I |
| 0x7000db9fa8 | if helper nonzero, runs the UI setup call chain | I |
| 0x7000dba0e8 | queries mode 0x13 equals 3 then reads state | I |
| 0x7000dba2f4 | updates dialog when the +0x128 predicate holds | I |
| 0x7000dba53c | negates predicate f_7000d1ee18 on object +0x728 | I |
| 0x7000dba564 | lays out panel using f_70002e2348 and f_700149c950 | I |
| 0x7000dba970 | state-gated cleanup resetting the object at +0x0 | I |
| 0x7000dbaa38 | posts UI command 4 to object +0xd58 | I |
| 0x7000dbaa74 | posts command 0x14 and zeroes field +0x14 | I |
| 0x7000dbaab4 | clears negative +0x14 float and posts command 0x14 | I |
| 0x7000dbab5c | sets command 0xa with float 0.0 on +0xd58 | I |
| 0x7000dbac6c | sine-driven animation pass using sinf and f_700148ed58 | C |
| 0x7000dbb464 | posts command 0x11 to object +0xd58 | I |
| 0x7000dbb49c | reads float at +0x3268 and tail-calls f_700148fcf0 | I |
| 0x7000dbb5f0 | posts command 0x12 with the flag argument | I |
| 0x7000dbb628 | copies 12 bytes at +0x1908 into call arguments | I |
| 0x7000dbb674 | tests game flag 0x9b through f_70018688e4 | I |
| 0x7000dbb6a8 | negates predicate f_7000d1edc0 on object +0x728 | I |
| 0x7000dbb6d0 | checks two +0x128 predicates then tail-calls f_70000a7360 | I |
| 0x7000dbb728 | returns negated UI-active flag from f_70000b4650 | I |
| 0x7000dbb784 | enables four flags on +0x128 object when inactive | I |
| 0x7000dbb7d8 | combines two predicates and compares result with 0 | I |
| 0x7000dbb838 | registers element ids 0x47/0x43 with group 3 | I |
| 0x7000dbb998 | layout pass computing 4.0f scale, calls f_7000d9b318 | I |
| 0x7000dbc008 | unregisters ids 0x47/0x43/0x293 with zero argument | I |
| 0x7000dbc130 | builds packed colour 0x80ff6002 for element type 0x1f | I |
| 0x7000dbc2fc | resets 12-byte param block at +0x2e then calls f_7000df0950 | I |
| 0x7000dbc394 | resets stream fields +0x410/+0x19 and reprograms it | I |
| 0x7000dbc760 | initialises vectors at +0x40/+0x50 from +0xd28 | I |
| 0x7000dbc7bc | empty stub returning 0 | H |
| 0x7000dbc7c4 | empty stub returning 0 | H |
| 0x7000dbd4e4 | returns zeroed 4-float vector after optional UI lookup | I |
| 0x7000dbd554 | returns 4-float vector, zeroed unless lookup succeeds | I |
| 0x7000dbd5c8 | interpolates two 2D points at 0.5 into local vector | I |
| 0x7000dbd61c | tests float +0x50 above zero then updates glow | I |

</details>
<details>
<summary>0x7000dc0000 – 0x7000dfffff · 610 functions</summary>

| Address | Role | Tag |
|---|---|---|
| 0x7000dc0690 | builds options-table entry from index at +0x0 | I |
| 0x7000dc0d20 | deleting destructor clearing +0xcd0, calling f_7000dc8610, freeing | C |
| 0x7000dc0da0 | copies pointer at obj+0xd48 into out param | I |
| 0x7000dc0dc4 | constructor wiring vtable, help panel and +0xa08 child | I |
| 0x7000dc0e80 | constructs subobjects: installs three vtable pointers at +0/+8/+0xa0 | I |
| 0x7000dc0eec | deleting destructor calling f_7000dc0e80 then freeing | C |
| 0x7000dc0f10 | destructor adjusting this by -8 then freeing | C |
| 0x7000dc0f38 | destructor adjusting this by -0xa0 then freeing | C |
| 0x7000dc1938 | combines menu predicates and reads byte +0x348 | I |
| 0x7000dc19b0 | calls f_70005398c0 with constant 0xbbbdd089, returns bool | I |
| 0x7000dc1aac | resets option indices +0x338/+0x348/+0x438 then queries | I |
| 0x7000dc1b6c | reads 16-bit value and applies f_7000dc6b0c to +0x378 list | I |
| 0x7000dc1c18 | fetches object via f_70008a78ac, returns 1 on success | I |
| 0x7000dc1c64 | parses atoi up to 2 and triggers simulate-to-end action | C |
| 0x7000dc1cb8 | parses atoi then calls the menu-focus helper | C |
| 0x7000dc1cf8 | computes (field +0x920 minus +0x918) divided by 28 | I |
| 0x7000dc1d30 | reads int +0x5a4 after f_7001320b30 | I |
| 0x7000dc1d70 | queries ids via f_7001320b30/f_700132307c and advances UI state | I |
| 0x7000dc1e78 | parses atoi and forwards it to f_7001340450 | I |
| 0x7000dc1eb4 | parses atoi and sets supported controller styles | C |
| 0x7000dc1ee8 | reads bit 4 of byte +0x1 when +0xf30 is at least 1 | I |
| 0x7000dc1f1c | empty stub returning 0 | H |
| 0x7000dc1f24 | empty stub returning 0 | H |
| 0x7000dc1f2c | empty stub returning 0 | H |
| 0x7000dc1f34 | empty stub returning 0 | H |
| 0x7000dc1f3c | reads 16-bit value, parses atoi, stores the option | I |
| 0x7000dc1fd4 | sets two option values from the parsed argument | I |
| 0x7000dc210c | parses atoi index up to 4 then rebuilds the table | I |
| 0x7000dc2200 | reads 16-bit value, calls f_7000dc4c7c and f_7000dc4a10 | I |
| 0x7000dc2280 | reads 16-bit value and applies option change f_7000dc4a10 | I |
| 0x7000dc2304 | parses atoi and clamps to 0x18 before setting option | I |
| 0x7000dc24e8 | reads and returns a 16-bit option via f_70008bbb90 | I |
| 0x7000dc2514 | guarded option write only when +0x43c is nonzero | I |
| 0x7000dc2654 | clamps field +0x5b4 into the range 3..5 | I |
| 0x7000dc2674 | reads 16-bit value and calls f_7000dc4c7c with +0x3d0 | I |
| 0x7000dc2728 | checks mode 0x13 equals 4 then fires practice action | I |
| 0x7000dc27a0 | returns table entry +0x5b8[+0x3d8] when index in range | I |
| 0x7000dc27f8 | sets busy flag +0x3cc and configures practice type | C |
| 0x7000dc2a38 | reads int +0xc of looked-up object then rebuilds table | I |
| 0x7000dc2a8c | looks up object then calls f_700188a41c | I |
| 0x7000dc2ac0 | virtual call vtable +0x58 with arguments 0 and 1 | I |
| 0x7000dc2af4 | looks up object then calls f_700188a314 | I |
| 0x7000dc2b28 | virtual call vtable +0x58 with arguments 1 and 1 | I |
| 0x7000dc2b5c | toggles state +0x33c and refreshes two UI parts | I |
| 0x7000dc2c58 | jump table over ids 0..13 then calls f_7000dc4730 with 4 | I |
| 0x7000dc2f34 | teardown clearing help override, lists and field +0x378 | C |
| 0x7000dc3750 | empty 16-byte stub with no operations | H |
| 0x7000dc3760 | large rebuild of the options table and menu list | I |
| 0x7000dc4690 | updates score widgets from the panel at +0x308 | I |
| 0x7000dc480c | dispatches entry +0x5b8[+0x3d8] via f_700183bb44 | I |
| 0x7000dc4a10 | maps option id through table +0x42f to action, stores +0x438 | I |
| 0x7000dc4bdc | switch over option id 0..4 returning 10 or 2 | I |
| 0x7000dc4c7c | applies option change for id up to 4 via table +0x44a | I |
| 0x7000dc4e2c | tests option id 9/16/25 against field +0x3f8 | I |
| 0x7000dc4e8c | tests option id bits then virtual dispatch | I |
| 0x7000dc69d8 | copies 0x20-byte name and stores int at +0x80 | C |
| 0x7000dc6aa0 | counts array entries in the +0x8 list and clears +0x78 | I |
| 0x7000dc6b0c | sets selected index +0x78 when below the count | I |
| 0x7000dc6b60 | destroys array: frees entries and zeroes slots | C |
| 0x7000dc6be0 | iterates array calling f_7000dc6aa0 per entry | I |
| 0x7000dc6c3c | selects entry x1: stores index +0x18 and pointer +0x10 | I |
| 0x7000dc6c70 | allocates 0x88-byte entry, copies name, appends to list | C |
| 0x7000dc6f40 | advances cursor +0x10 to the next node via +0x30 | I |
| 0x7000dc6f60 | allocates 0x50-byte node, copies string, links list | C |
| 0x7000dc72a0 | deleting destructor clearing the entry list then freeing | C |
| 0x7000dc74e8 | copies pointer at obj+0x620 into out param | I |
| 0x7000dc7520 | creates the object at +0x620 when the slot is empty | C |
| 0x7000dc7574 | frees and clears the object at +0x620 | C |
| 0x7000dc75a4 | initialises descriptor fields, mapping type 0x18..0x1a to +0x10 | I |
| 0x7000dc75c8 | activates widget: sets flags then tail-calls f_700133fcc0 | I |
| 0x7000dc769c | deactivates widget and posts command via f_700133fcc0 | I |
| 0x7000dc773c | switch on state +0x20 tail-calling one of two renderers | I |
| 0x7000dc7760 | large draw pass setting up layout and rendering | I |
| 0x7000dc7da0 | alternate draw pass reading +0x14 and node +0xda8 | I |
| 0x7000dc7fec | writes the selected index into +0xc8 of node chain | I |
| 0x7000dc8064 | updates child widget reached through the +0xa08 chain | I |
| 0x7000dc8140 | loads custom camera file CustomCams_%d.cam | C |
| 0x7000dc8278 | stores mode +0x20 and mirrors flag into +0x9c/+0x9d | I |
| 0x7000dc82ac | clamps +0x10 change to 4 then tail-calls f_7000d5ab60 | I |
| 0x7000dc8304 | routes sign of argument to two +0x620 setters | I |
| 0x7000dc835c | routes sign of argument to f_7000d1acd0/f_7000d1ace4 | I |
| 0x7000dc84cc | copies up to 255-byte camera name then virtual call | C |
| 0x7000dc85e8 | attaches element 0x2c7 to help panel +0x550 | I |
| 0x7000dc8610 | detaches element 0x2c7 from panel +0x550 | I |
| 0x7000dc8638 | deleting destructor calling f_7000dc8610 then freeing | C |
| 0x7000dc865c | finds named UI element and returns its int id | I |
| 0x7000dc86ac | returns 3D position of named UI element or zero | I |
| 0x7000dc870c | scales +0x10 float by -0.5, sets 0x40000 when +0x4 nonzero | I |
| 0x7000dc8760 | guards two pointers then calls f_700089e010 and two helpers | I |
| 0x7000dc886c | divides float field +0x30 and stores two out floats | I |
| 0x7000dc88b0 | tests f_700089a3dc predicate, calls f_70007d52bc, clears +0x0 | I |
| 0x7000dc8964 | reorders arguments and forwards to f_7000480138 | I |
| 0x7000dc8a30 | formats text with sprintf and copies it via memcpy | C |
| 0x7000dc8bf8 | calls four helpers, stores 1 or 2 from +0x98 compare | I |
| 0x7000dc8d5c | reads +0x98 pointer and +0x30, multiplies floats | I |
| 0x7000dc8e94 | scales a float by 0.5 then calls f_700089a3dc | I |
| 0x7000dc8fb0 | releases subobjects at +0x78/+0xc0 and clears fields | I |
| 0x7000dc90a4 | vtable slot 0 destructor: destroys members, tails f_70003d3d70 | I |
| 0x7000dc9160 | constructor: allocates 0x1c bytes, builds audio members | I |
| 0x7000dc9a98 | clears field +0x364 via f_70003eb818 when set | I |
| 0x7000dcbfc8 | bounds-checks index+1 against 3 and loads table +0xd74 | I |
| 0x7000dcc184 | tests bit x8 in mask 0x15f, tails f_70003e83fc | I |
| 0x7000dcc1c0 | calls f_7000dcfcd4, dispatches virtual +0xc8, then f_70003e9a18 | I |
| 0x7000dcc4bc | sets audio parameter 0x29/0x2a from a byte flag | I |
| 0x7000dcc4f8 | clears field +0x318 via f_70003eb818 with arg 1 | I |
| 0x7000dcc84c | clears field +0x374 and flag byte at +0x4e | I |
| 0x7000dcc884 | copies byte from x1+0x8 to object +0x340 | I |
| 0x7000dcc8a0 | clears +0x348 and tails audio f_7001aa1de0(0xb) | I |
| 0x7000dcc8b0 | copies byte and writes 16-bit 0x101 at +0x346 | I |
| 0x7000dcc8cc | checks index against 0xd, table +0xda8, tails f_70003e83fc | I |
| 0x7000dccc48 | tests two predicates, returns 1 or clears byte +0x4e | I |
| 0x7000dccc94 | clears field +0x36c via f_70003eb818 when set | I |
| 0x7000dcccc4 | resets state bytes +0x346..+0x34a and releases +0x35c | I |
| 0x7000dccd30 | reads flag +0x46, drives audio and member updates | I |
| 0x7000dcd330 | builds settings object and copies a name with strncpy | C |
| 0x7000dcd518 | accumulates float at +0x320 while flag +0x390 set | I |
| 0x7000dcd97c | chains ambiance predicates and selects via f_70010ad2c0 | I |
| 0x7000dcdb8c | gates on byte +0x341 then calls f_70001b0bb4 | I |
| 0x7000dcdbe4 | tests +0x341 and delegates to f_70002e8160/f_70002e6b74 | I |
| 0x7000dcdc44 | looks up an object via f_70003e53e0 and re-calls it | I |
| 0x7000dcdc7c | dispatches through +0x180 and clears byte +0x34 | I |
| 0x7000dcde98 | computes an angle with acosf and updates sound members | C |
| 0x7000dce130 | finds object and sets a flag via f_70003e56bc | I |
| 0x7000dce170 | vtable slot 1 destructor: destroys members then frees | C |
| 0x7000dce19c | initialises members at +0x2cd8/+0x32b0 with default string | C |
| 0x7000dce3c0 | vtable slot 0 destructor at +0x3148, tails f_70003d3d70 | I |
| 0x7000dce510 | constructor: zeroes +0x38f8, writes 1.0f pair at +0x3268 | I |
| 0x7000dce778 | maps a mode (cmp 8) through table +0xde4, fires sounds | I |
| 0x7000dce8f4 | releases members at +0x2cd8/+0x2f18, tails f_70003d3d70 | I |
| 0x7000dcec5c | clamps float +0x3270 and tails f_7000dced40(0xd) | I |
| 0x7000dced40 | calls f_70005e6b40(0xf), f_7000dcfcd4, f_7000dd5b20 | I |
| 0x7000dcef8c | classifies two floats into an index 0 to 3 | I |
| 0x7000dcefcc | reads game state +0x308 and queries six state helpers | I |
| 0x7000dcf218 | buckets a float by thresholds 30, 20, 15 | I |
| 0x7000dcf288 | returns low 16 bits unless low bits match, else 4 | I |
| 0x7000dcf29c | returns low 16 bits or 2, tails f_7000dd36f0 | I |
| 0x7000dcf2b4 | checks mode via f_7001824b74 then calls f_700185bc80 | I |
| 0x7000dcf314 | reads pointer +0x313c, compares float +0x838, returns 5 or 1 | I |
| 0x7000dcf3b4 | reads +0x998 container, field +0xc, tails f_70003e92f4 | I |
| 0x7000dcf3d4 | reads +0x998 container, field +0xc, tails f_70003e92f4 | I |
| 0x7000dcf3f4 | checks flag +0x47f, reads 16-bit value and compares | I |
| 0x7000dcf4cc | reads +0x998 container, field +0xc, tails f_70003e92f4 | I |
| 0x7000dcf4ec | buckets float field +0x1c against thresholds, returns 2 | I |
| 0x7000dcf55c | bounds-checks x1-1 against 0x38 and indexes table +0xe54 | I |
| 0x7000dcf580 | queries six UI/audio helpers and combines their results | I |
| 0x7000dcf670 | clamps argument to 0..4 after f_7001824b74(0x14) | I |
| 0x7000dcf6b8 | stores x1 into +0x3134 when x1 <= 0x96 | I |
| 0x7000dcf6d4 | computes float from +0x28..+0x30, returns 0x79 threshold | I |
| 0x7000dcf73c | returns x1 when equal to 4, else x8 | I |
| 0x7000dcf74c | returns x1 when 3 or 2, else x8 | I |
| 0x7000dcf764 | calls f_7000dcfcd4, virtual +0xf8, compares with 5 | I |
| 0x7000dcf7b8 | clamps x1 to the range 0 to 11 | I |
| 0x7000dcf7d4 | checks mode 0x13 equals 6 and walks list at x19 | I |
| 0x7000dcf8a0 | virtual dispatch via +0xf8 then compares state | I |
| 0x7000dcf940 | combines predicates f_70000a7360/f_7000dd6898 and calls f_7000dd4280 | I |
| 0x7000dcfa24 | returns 2 when f_7000dd679c is true, else f_7000dcf940 | I |
| 0x7000dcfa64 | tests whether f_7001824b74(9) lies in 0x53..0x77 | I |
| 0x7000dcfc54 | vtable slot 1 destructor: destroys members then frees | C |
| 0x7000dcfc78 | vtable slot 1 destructor: destroys members then frees | C |
| 0x7000dcfc9c | destroys object at +0x630 via virtual +0x8, clears pointer | I |
| 0x7000dcfce4 | initialises scorer: writes doubles +0x398/+0x3a0, clears +0x48f | I |
| 0x7000dcff28 | vtable slot 0 destructor releasing +0xc8, tails f_70003d3d70 | I |
| 0x7000dd0070 | initialises object: zeroes +0x10..+0x18, sets +0x20=1 | I |
| 0x7000dd061c | checks mode 0x13 equals 6 then queries four UI helpers | I |
| 0x7000dd06f0 | maps events 0x6b/0x69 to flag bytes +0x482/+0x481 | I |
| 0x7000dd0720 | increments the counter at +0x46c | I |
| 0x7000dd0730 | resets -2 pair at +0x40 and refreshes via f_70002059d0 | I |
| 0x7000dd083c | clears several state fields, copies byte from x1+0x12 | I |
| 0x7000dd08f0 | dispatches virtual +0xf8 on object from +0x688 | I |
| 0x7000dd0ba0 | indexes table +0x30 with byte x1+0x8 into +0xc | I |
| 0x7000dd0bc8 | virtual call via +0x48, stores +0x370 and clears +0x4e8 | I |
| 0x7000dd0c80 | queries f_7000289458 and stores its id+1 at +0x404 | I |
| 0x7000dd0cb8 | detects change of id +0x404 and counts repeats in +0x410 | I |
| 0x7000dd0cf8 | maps byte x1+0x1b8 through table +0x7c into +0x24 | I |
| 0x7000dd0d20 | handles events 0xa6/0xa5 and resets +0x1c | I |
| 0x7000dd0dd4 | feeds floats +0x3c0/+0x3c4 to f_7000dd2914, stores +0x18 | I |
| 0x7000dd0e10 | large branch routine reading +0x6a8/+0x1730, calls three calculators | I |
| 0x7000dd132c | clears flag +0x35f when +0x35d is set | I |
| 0x7000dd133c | validates 8-entry id at x1+0x14 then calls f_7000de8094 | I |
| 0x7000dd1500 | increments the counter at +0x408 | I |
| 0x7000dd1510 | decrements +0x408 when it is non-zero | I |
| 0x7000dd1524 | sets flag +0x35f when +0x35d is set | I |
| 0x7000dd1538 | copies flag +0x20, converts coordinates via f_7000dd2914 | I |
| 0x7000dd1640 | sets +0x350 and chooses state 2 or 0 from +0x482 | I |
| 0x7000dd16b8 | scores a request: checks +0x1c sign and +0x20==2 | I |
| 0x7000dd1848 | clears +0x3fc and sets state flag +0x478 | I |
| 0x7000dd1864 | reads screen sizes +0x258/+0x25c, tails f_7000dd26b4 | I |
| 0x7000dd19e8 | validates id >=1, looks up +0x998, stores id-5 at +0x4ac | I |
| 0x7000dd1b94 | counts events 0x52/0x4f in +0x414 and +0x41c | I |
| 0x7000dd1bd0 | two virtual calls (+0xc8, +0xc0), stores result at +0x454 | I |
| 0x7000dd1ca0 | copies payload of event 0x4c into +0x45c | I |
| 0x7000dd1cb8 | dispatches virtual +0xc8 and tests byte at x20 | I |
| 0x7000dd1d28 | resets +0x4f8/+0x48a and reads counter +0x3f4 via +0x630 | I |
| 0x7000dd1d80 | on a pair change resets +0x498, +0x4a0, +0x4b8 | I |
| 0x7000dd1e00 | matches id +0x158 then queries f_7000206020/f_700032a7e4 | I |
| 0x7000dd1ee8 | copies word from x1+0x8 to +0x378 | I |
| 0x7000dd1ef4 | refreshes object via f_70002059d0 and f_700181c83c | I |
| 0x7000dd1f6c | increments one of two counters at +0x4f0 chosen by +0x120 bit | I |
| 0x7000dd1fd0 | copies pointer from +0xa60/+0x1730 to +0x500 | I |
| 0x7000dd1fec | sets flag +0x492 when x1+0x4 is non-zero | I |
| 0x7000dd2000 | vtable slot 3: registers many objects via f_70005e69d0 | I |
| 0x7000dd2348 | vtable slot 4: walks +0xc8/+0xc0 lists, updates +0x47b | I |
| 0x7000dd2674 | computes a table index from x1,x2 and clears *x3 | I |
| 0x7000dd26b4 | branches on +0x470/+0x48b and calls four sim helpers | I |
| 0x7000dd2914 | large lookup/convert routine calling f_70002803f0 and f_700168856c | I |
| 0x7000dd2f68 | returns f_70003c60f0 result clamped to 1..5, default 6 | I |
| 0x7000dd2fa0 | computes branch result from f_7001678648 floats and f_70002803f0 | I |
| 0x7000dd33ec | reads x1+0x14 and queries game state helpers f_700166f15c | I |
| 0x7000dd36f0 | computes atan2 heading from floats +0x30/+0x38, calls f_7000de8094 | C |
| 0x7000dd40a8 | bounds-checks x1 against 0x49 and loads table +0x90 | I |
| 0x7000dd40c8 | compares float from f_7001661328 +0x48 and returns 1 | I |
| 0x7000dd413c | maps event id <=0x22 through bitmask to table +0x1b8 | I |
| 0x7000dd41b0 | indexes table +0x274 with x1+1, returns 0x17 for 0x32 | I |
| 0x7000dd41dc | validates pair bounds then queries f_7000206468 | I |
| 0x7000dd4280 | validates ids then tests f_7000206468 runner state | I |
| 0x7000dd4304 | clamps field +0x354 minus one to at most 4 | I |
| 0x7000dd431c | maps field +0x358 range 2..5 to 1..4, else 0 | I |
| 0x7000dd4334 | looks up entity via +0x660 and compares +0x700 with f_7000329ebc | I |
| 0x7000dd4404 | returns low 16 bits of f_7001824f80 compared with 0x7ec | I |
| 0x7000dd4448 | reads object at +0x100d88, returns f_700126a750 result <=6 | I |
| 0x7000dd4474 | reads stats at +0x100d88 and blends a float via f_700185a230 | I |
| 0x7000dd45c0 | clamps field +0x40c to the range 0 to 14 | I |
| 0x7000dd45f0 | queries entity +0x6b0 and calls f_70001b0c44/f_70016703f0 | I |
| 0x7000dd47bc | returns the minimum of x1 and 0x12 | I |
| 0x7000dd47cc | stores x1 in +0x508 when 1..9, else 0 | I |
| 0x7000dd47e0 | virtual call +0x100 then maps +0x508-1 into 0..8 | I |
| 0x7000dd4950 | ball-bounce handler: entity +0x660, five physics helpers | I |
| 0x7000dd4b70 | throw-release handler updating entity +0x660 via four physics helpers | I |
| 0x7000dd4d40 | reads byte from 4x4 grid at +0x304 indexed by x1,x2 | I |
| 0x7000dd4d60 | ball-fielded handler updating entity +0x660 via physics helpers | I |
| 0x7000dd4f30 | reads byte from 4x4 grid at +0x314 indexed by x1,x2 | I |
| 0x7000dd4f50 | ball-bounce variant updating entity +0x660 through four sim calls | I |
| 0x7000dd5120 | copies grid bytes +0x304..+0x313 down to +0x2f5 | I |
| 0x7000dd5164 | ANDs eight flag bytes +0x2f4..+0x2fb, tests 0xff | I |
| 0x7000dd51f0 | bounce handler updating entity +0x660 via three sim calls | I |
| 0x7000dd5330 | fielding handler: entity +0x660, runs sim step helpers | I |
| 0x7000dd5480 | returns 0xff for null, else maps f_7000329fb8 result | I |
| 0x7000dd54d8 | returns 0xff for null, else maps f_7000329fb8 result | I |
| 0x7000dd5530 | returns the minimum of field +0x410 and 5 | I |
| 0x7000dd5544 | dispatcher on x1+0x30 node calling six UI/state helpers | I |
| 0x7000dd583c | returns float +0x3e8 or +0x3ec chosen by flag +0x34c | I |
| 0x7000dd5858 | reads hit data at +0x560 (+0xe0, +0xe8, +0x78c) | I |
| 0x7000dd594c | returns a value only for type 4 with non-zero +0x3ec | I |
| 0x7000dd5a70 | tails f_7000de95d0 with hit struct +0x560,+0xe0 | I |
| 0x7000dd5a90 | virtual call +0xe0 on entity +0x6b0, compares with 1 | I |
| 0x7000dd5b20 | branches on virtual +0xe0 result and calls f_70007454f4 | I |
| 0x7000dd5ce0 | two virtual calls (+0xf8, +0x0), clamps result to 0xb | I |
| 0x7000dd5d38 | dispatcher for event id -2 walking a list to f_70018450e8 | I |
| 0x7000dd5e7c | virtual +0x30 on object +0x630 then UI helpers | I |
| 0x7000dd5f90 | checks flag +0x478 then runs four sim calls, clamps 4 | I |
| 0x7000dd609c | copies a string into std::string at +0x380 via operator new | C |
| 0x7000dd6180 | reads a value through f_7001a20af4 and compares with 0xc35 | I |
| 0x7000dd61fc | builds a UI structure: f_70006e1d48 and five layout helpers | I |
| 0x7000dd6380 | walks list at +0x900 and clamps a count to 10 | I |
| 0x7000dd6400 | searches list at +0x900 for a matching index, returns flag | I |
| 0x7000dd6558 | virtual +0xf8 query returning a boolean flag | I |
| 0x7000dd65e8 | copies a name string (tail strncpy) when float +0x330 > 0 | C |
| 0x7000dd679c | returns true when f_70008dc780 field +0xc0 is not 3 | I |
| 0x7000dd67d4 | checks +0xc0 differs from 3 then combines argument flag | I |
| 0x7000dd6898 | reads field +0x8 of object at +0xc00, tests < 2 | I |
| 0x7000dd68d4 | virtual +0xd0 query then a chain returning 0 | I |
| 0x7000dd6b64 | tests music buffer at +0xfd0 against 0x62 via f_7000a6d050 | I |
| 0x7000dd6bd0 | large presentation routine driving six UI/audio helpers | I |
| 0x7000dd7124 | three-way float compare of [x0] against [x1] | I |
| 0x7000dd7650 | reads id +0x464 then calls f_70018450e8 with x1 | I |
| 0x7000dd7cf0 | packed event decoder calling six helpers including f_70001db950 | I |
| 0x7000dd7e00 | bounds-checks an index <=1 then runs three lookup helpers | I |
| 0x7000dd8150 | same three lookup helpers; stores 8 into an array slot | I |
| 0x7000dd8440 | looks up +0x998 entry, calls f_700184b3a0 on +0x50 | I |
| 0x7000dd8498 | returns the minimum of field +0x46c and 5 | I |
| 0x7000dd84ac | returns +0x998 entry field +0xc when < 0x9a, else -1 | I |
| 0x7000dd84d4 | returns 1 or 2 comparing f_7001824b74(1) with argument | I |
| 0x7000dd8518 | virtual call +0x60 on entity +0x6b0, returns 0 | I |
| 0x7000dd85b4 | compares two f_700185c230 results after mode queries 1 and 2 | I |
| 0x7000dd85f4 | combines f_7001824b74(1)/(2) values over range 0x23..0x7c | I |
| 0x7000dd87c4 | maps ids 5, 0x20, 0x24 to field +0x49c | I |
| 0x7000dd883c | sends 0xffff via f_7001812590 when flag +0x47f set | I |
| 0x7000dd8858 | returns 6 minus f_7000a6ed7c result from buffer +0xfd0 | I |
| 0x7000dd8898 | checks mode 0 then calls five music/UI helpers | I |
| 0x7000dd8aec | compares 16-bit counter with f_7001853010 result when gated | I |
| 0x7000dd8b60 | string-keyed lookup: strcasecmp against table via f_70018bad50 | C |
| 0x7000dd8c10 | second string-keyed lookup by name (strcasecmp) at +0x9e | C |
| 0x7000dd8cb0 | searches a name table with strcasecmp over x0 entries | C |
| 0x7000dd8d2c | reads indexed field +0x424 or +0x44c for id 0x25 | I |
| 0x7000dd8d5c | when +0x47f set, clamps id via f_7001824b74/f_7000768334 | I |
| 0x7000dd8e10 | looks up music/UI entry at +0x998 and calls four helpers | I |
| 0x7000dd8f64 | scales by 0.1 via f_700185a230 and buckets at 10.0 | I |
| 0x7000dd8ff0 | gated +0x998 lookup, reads field +0xc, blends via f_700185a230 | I |
| 0x7000dd90b8 | returns one of two values, gated by byte +0x47f and +0x998 subobject | I |
| 0x7000dd9180 | subtracts clamped +0x33c and +0x340, compares difference with 7.0 | I |
| 0x7000dd91e0 | gated by byte +0x47f, calls f_700181c83c then compares two floats | I |
| 0x7000dd9320 | returns 1 or 2 after comparing argument with 1 | I |
| 0x7000dd9374 | clamps argument to 0 through 9 | I |
| 0x7000dd9390 | maps argument to bucket 6, 5, 2 or 1 by thresholds | I |
| 0x7000dd93ec | reads +0x728 object's +0xa8 sign and +0xac, returns enum | I |
| 0x7000dd9448 | returns 1 when +0x728 object's +0xac equals 1 | I |
| 0x7000dd94d4 | clamps argument to 0 through 9 | I |
| 0x7000dd94f0 | returns 0 if byte +0x47f set, else clamps to 7 | I |
| 0x7000dd9514 | tests argument pairs 2/0x11, 0x11 and 0x1b/0xa | I |
| 0x7000dd959c | checks type word +0x1c4 equals 0x2743 after f_70008dc780 | I |
| 0x7000dd965c | clears temp slot, calls f_700181c83c on +0xda0 object | I |
| 0x7000dd96d0 | increments counter +0x400 when the argument differs | I |
| 0x7000dd96e4 | increments counter +0x3fc when the argument differs | I |
| 0x7000dd96f8 | reads word at +0x40 plus index*4, index <= 3 | I |
| 0x7000dd9714 | writes word at +0x40 plus index*4, index <= 3 | I |
| 0x7000dd9728 | iterates entries reading +0x10 pointer and +0x30 count | I |
| 0x7000dd9884 | when type byte is 3 calls f_7001328ee4, else returns 0 | I |
| 0x7000dd9910 | reads +0xbb0 object's +0x580, calls f_7001323654 when type 3 | I |
| 0x7000dd99b0 | calls f_700066cdf0 then f_70006aba54, returns low bit | I |
| 0x7000dd99f8 | returns constant 0 | I |
| 0x7000dd9a00 | calls f_700043b2d8 and returns 1 or -2 from low bit | I |
| 0x7000dd9a30 | reads halfword +0x9a of +0x998 subobject, runs five helpers | I |
| 0x7000dd9c28 | checks sign bit of +0xa8 on object fetched from +0x128 | I |
| 0x7000dd9cec | gates on +0x728 flag, counts via f_700066c9d0, returns n+1 | I |
| 0x7000dd9d48 | returns low bit of f_70006aba54 when argument nonzero | I |
| 0x7000dd9d70 | when type byte is 3 returns compare result 0 or 1 | I |
| 0x7000dd9e0c | type-3 path rebuilding entries by calling f_7000dd9728 | I |
| 0x7000dda0a4 | reads +0xab0 object, calls f_7000e533e0, clamps result to 5 | I |
| 0x7000dda238 | returns +0xab0 object's +0x4c clamped to 9 | I |
| 0x7000dda25c | returns +0xab0 object's +0x48 clamped to 5 | I |
| 0x7000dda280 | calls f_7000e533e0 and buckets result at 0x50 and 0x14 | I |
| 0x7000dda2e8 | resolves +0x660 object, calls f_70000c4650 and f_700032a000 | I |
| 0x7000dda358 | virtual dispatch through +0x6b0 object's vtable slot +0x100 | I |
| 0x7000dda5f0 | compares argument to 1, dispatches vtable +0x100, calls f_700032a60c | I |
| 0x7000dda710 | reads table +0x4c8 indexed by argument, default 6 | I |
| 0x7000dda738 | reads and clamps word +0x60 plus index*4 into 0..4 | I |
| 0x7000dda75c | rounds float +0x6c and clamps result to 0..4 | I |
| 0x7000dda7d4 | rounds float +0x70 and clamps result to 0..4 | I |
| 0x7000dda84c | rounds float +0x74 and clamps result to 0..4 | I |
| 0x7000dda8c4 | checks +0x105c <= 6 after two object getters | I |
| 0x7000dda918 | combines sign flags +0x170, +0x194 and inverted +0x2b4 | I |
| 0x7000dda9c4 | mod-10 index then stores +0x178, +0x184, +0x185, +0x18c | I |
| 0x7000ddaa18 | mod-10 index, clears +0x180 and sets +0x18c to 1 | I |
| 0x7000ddaa68 | writes word +0x170 of the mod-10 indexed entry | I |
| 0x7000ddaa94 | clears word +0x188 of the mod-10 indexed entry | I |
| 0x7000ddaac0 | writes word +0x178 of the mod-10 indexed entry | I |
| 0x7000ddaaec | writes byte +0x184 of the mod-10 indexed entry | I |
| 0x7000ddab18 | writes byte +0x17c of the mod-10 indexed entry | I |
| 0x7000ddab44 | writes byte +0x185 of the mod-10 indexed entry | I |
| 0x7000ddab70 | writes word +0x180 of the mod-10 indexed entry | I |
| 0x7000ddab9c | accesses +0xda0 object, tail-calls f_70003d3d50 with 0x80 | I |
| 0x7000ddad18 | resets state block +0xc..+0xc0 to 0xfffffffe sentinel | I |
| 0x7000ddad94 | resets state block +0xc..+0xc0 to 0xfffffffe sentinel | I |
| 0x7000ddae10 | sets id +0xc, resetting cached state when the id changes | I |
| 0x7000ddae9c | shifts +0x18 into +0x1c, sets +0x18, clears +0x4c | I |
| 0x7000ddaf74 | on id change resets state and calls f_7000dcfcd4 | I |
| 0x7000ddb4e8 | rebuilds state via f_7000dcfcd4 when id +0xc changes | I |
| 0x7000ddb5dc | moves byte +0x20 to +0x21, sets +0x20, clears +0x50 | I |
| 0x7000ddb6c0 | compares id +0xc and rebuilds through f_7000dcfcd4 | I |
| 0x7000ddb7bc | sets id +0xc and marks byte +0x38 as 1 | I |
| 0x7000ddb850 | sets id +0xc and stores word +0x64 | I |
| 0x7000ddb8e0 | sets id +0xc and stores word +0x6c | I |
| 0x7000ddb970 | sets id +0xc and stores word +0x60 | I |
| 0x7000ddba08 | sets id +0xc and stores word +0x68 | I |
| 0x7000ddba98 | sets id +0xc and stores word +0x70 | I |
| 0x7000ddbb28 | sets id +0xc and stores word +0x74 | I |
| 0x7000ddbbb8 | sets id +0xc and stores word +0xd4 | I |
| 0x7000ddbc48 | sets id +0xc and stores word +0xd8 | I |
| 0x7000ddbcd8 | sets id +0xc, byte +0x39 from argument, caches +0x5c | I |
| 0x7000ddbdb0 | sets id +0xc, byte +0x3a from argument, caches +0x5c | I |
| 0x7000ddbe88 | resets state on id change and caches f_7000dcfcd4 at +0x5c | I |
| 0x7000ddbf48 | sets id +0xc and marks byte +0x3c as 1 | I |
| 0x7000ddbfdc | sets id +0xc and byte +0x3d from argument bit | I |
| 0x7000ddc070 | sets id +0xc and stores word +0x54 | I |
| 0x7000ddc100 | sets id +0xc and stores word +0x58 | I |
| 0x7000ddc190 | sets id +0xc and stores word +0xcc | I |
| 0x7000ddc220 | increments +0xd0 when id or word +0x40 changed | I |
| 0x7000ddc2dc | sets id +0xc and stores word +0x9c | I |
| 0x7000ddc370 | sets id +0xc and stores word +0x88 | I |
| 0x7000ddc40c | sets id +0xc and stores word +0x8c | I |
| 0x7000ddc4a0 | sets id +0xc and stores word +0xa0 | I |
| 0x7000ddc534 | increments +0x44 when id or word +0x40 changed | I |
| 0x7000ddc5f0 | sets id +0xc and stores word +0xc0 | I |
| 0x7000ddc680 | sets id +0xc and stores word +0xc4 | I |
| 0x7000ddc710 | sets id +0xc and stores word +0xc8 | I |
| 0x7000ddc7a0 | sets id +0xc and stores word +0x0 | I |
| 0x7000ddc82c | sets id +0xc and stores word +0x4 | I |
| 0x7000ddc8bc | sets id +0xc and byte +0x3e from argument bit | I |
| 0x7000ddc950 | stores the argument pair at +0x8 and +0xc | I |
| 0x7000ddc9d8 | sets id +0xc and byte +0x3f from argument bit | I |
| 0x7000ddca6c | increments word +0x24 of the entry at a computed index | I |
| 0x7000ddcb24 | increments +0x7c, clears blocks +0x60 and +0x70 | I |
| 0x7000ddcbc8 | increments +0x80, clears blocks +0x70 and +0x60 | I |
| 0x7000ddcc74 | returns word +0x18 when id +0xc matches, else resets | I |
| 0x7000ddcd14 | returns word +0x1c when id +0xc matches, else resets | I |
| 0x7000ddcdb4 | returns word +0x10 when id +0xc matches, else resets | I |
| 0x7000ddce50 | returns word +0x14 when id +0xc matches, else resets | I |
| 0x7000ddceec | returns whether byte +0x20 is set, else resets | I |
| 0x7000ddcf94 | returns whether byte +0x21 is set, else resets | I |
| 0x7000ddd03c | returns whether byte +0x38 is set, else resets | I |
| 0x7000ddd0e4 | returns word +0x64 when id +0xc matches | I |
| 0x7000ddd184 | returns word +0x6c when id +0xc matches | I |
| 0x7000ddd224 | returns word +0x60 when id +0xc matches | I |
| 0x7000ddd2c4 | returns word +0x68 when id +0xc matches | I |
| 0x7000ddd364 | returns word +0x70 when id +0xc matches | I |
| 0x7000ddd404 | returns word +0x74 when id +0xc matches | I |
| 0x7000ddd4a4 | returns word +0xd4 when id +0xc matches | I |
| 0x7000ddd544 | returns word +0xd8 when id +0xc matches | I |
| 0x7000ddd5e4 | returns whether byte +0x39 is set, else resets | I |
| 0x7000ddd68c | returns whether byte +0x3a is set, else resets | I |
| 0x7000ddd734 | compares id and a field with both arguments, returns 1/0 | I |
| 0x7000ddd7e8 | returns whether byte +0x3c is set, else resets | I |
| 0x7000ddd890 | returns whether byte +0x3d is set, else resets | I |
| 0x7000ddd938 | returns word +0x54 when id +0xc matches | I |
| 0x7000ddd9d8 | returns word +0x58 when id +0xc matches | I |
| 0x7000ddda78 | returns word +0xcc when id +0xc matches | I |
| 0x7000dddb18 | returns word +0xd0 when id +0xc matches | I |
| 0x7000dddbb8 | returns word +0x84 when id +0xc matches | I |
| 0x7000dddc58 | returns word +0x78 when id +0xc matches | I |
| 0x7000dddcf8 | returns word +0x44 when id +0xc matches | I |
| 0x7000dddd94 | returns word +0x0 when id +0xc matches | I |
| 0x7000ddde30 | returns whether byte +0x3e is set, else resets | I |
| 0x7000ddded8 | returns whether byte +0x3f is set, else resets | I |
| 0x7000dddf80 | returns word +0x8 when id +0xc matches | I |
| 0x7000dde01c | returns word +0x88 when id +0xc matches | I |
| 0x7000dde0b8 | returns word +0x8c when id +0xc matches | I |
| 0x7000dde154 | returns word +0x90 when id +0xc matches | I |
| 0x7000dde1f0 | returns word +0x94 when id +0xc matches | I |
| 0x7000dde28c | returns word +0x98 when id +0xc matches | I |
| 0x7000dde328 | returns word +0x9c when id +0xc matches | I |
| 0x7000dde3c4 | returns word +0xa0 when id +0xc matches | I |
| 0x7000dde460 | returns word +0xa4 when id +0xc matches | I |
| 0x7000dde4fc | returns word +0xa8 when id +0xc matches | I |
| 0x7000dde598 | returns word +0xac when id +0xc matches | I |
| 0x7000dde634 | returns word +0xb0 when id +0xc matches | I |
| 0x7000dde6d0 | returns word +0xb4 when id +0xc matches | I |
| 0x7000dde76c | returns word +0xb8 when id +0xc matches | I |
| 0x7000dde808 | returns word +0xbc when id +0xc matches | I |
| 0x7000dde8a4 | returns word +0xc0 when id +0xc matches | I |
| 0x7000dde940 | returns word +0xc4 when id +0xc matches | I |
| 0x7000dde9dc | returns word +0xc8 when id +0xc matches | I |
| 0x7000ddea78 | returns word +0x24 of the entry indexed by second argument | I |
| 0x7000ddeb1c | returns word +0x7c when id +0xc matches | I |
| 0x7000ddebbc | returns word +0x80 when id +0xc matches | I |
| 0x7000ddec5c | copies pointer from +0x638 object into the out parameter | I |
| 0x7000ddeec0 | sets state word +0x10 to 2 and returns 0 | I |
| 0x7000ddeed8 | clears +0x10 and field +0x1828 of +0x6a8 object | I |
| 0x7000ddeef4 | parses text with atoi and stores small result at +0x14 | C |
| 0x7000ddef38 | sets +0x18 to 5 then calls the MeasureMinMax helper f_7000ddefac | I |
| 0x7000ddf430 | forces state word +0x14 to 2 | I |
| 0x7000ddf448 | clears +0x14, unlinks +0x8, tail-calls f_7000dc8610 | I |
| 0x7000ddf73c | destructor: sets vtable from +0x848, clears +0x638, frees | I |
| 0x7000ddf960 | when f_7000dc74e8 holds, calls f_7000dc8278 with 0 | I |
| 0x7000ddf998 | when f_7000dc74e8 holds, calls f_7000dc8278 with 1 | I |
| 0x7000ddf9d0 | when f_7000dc74e8 holds, calls f_7000dc82ac with 1 | I |
| 0x7000ddfa08 | when f_7000dc74e8 holds, calls f_7000dc82ac plain | I |
| 0x7000ddfa40 | when f_7000dc74e8 holds, calls f_7000dc8304 with 1 | I |
| 0x7000ddfa78 | when f_7000dc74e8 holds, calls f_7000dc8304 plain | I |
| 0x7000ddfab0 | when f_7000dc74e8 holds, calls f_7000dc835c with 1 | I |
| 0x7000ddfae8 | when f_7000dc74e8 holds, calls f_7000dc835c plain | I |
| 0x7000ddfb20 | when f_7000dc74e8 holds, calls f_7000dc7fec | I |
| 0x7000ddfb54 | when f_7000dc74e8 holds, calls f_7000dc8064 | I |
| 0x7000ddfb88 | when f_7000dc74e8 holds, calls f_7000dc8140, clears byte +0x98 | I |
| 0x7000ddfbe0 | constructor: sets vtable from +0x6d0, clears +0x98, calls f_7000dc769c | I |
| 0x7000ddfc74 | destructor: calls f_70007e10f0 then frees the object | I |
| 0x7000ddffc4 | clears byte +0x2e61 and compares +0x1470 with +0x2d5c | I |
| 0x7000de00b8 | bounded lookup by +0x2d5c against +0x1470, reads +0xa8 entry | I |
| 0x7000de019c | clears halfword +0x2e62 and calls f_70008bb110 | I |
| 0x7000de01c8 | passes halfword +0x2e62 to f_70008bb1a0 | I |
| 0x7000de01f0 | clears +0x2e61 through +0x2e63, tail-calls f_7000d563a4 | I |
| 0x7000de02f0 | destructor: sets vtable, frees +0x2d40 buffer, calls f_70007e10f0 | I |
| 0x7000de0380 | destructor path: sets vtable, releases +0x2d40 buffer | I |
| 0x7000de0884 | large virtual update calling six state helper functions | I |
| 0x7000de0e94 | strncpy 0xff bytes from +0x744, then compares with 0x59 | C |
| 0x7000de0fbc | strncpy 0xff bytes from +0x744, NUL at +0xff, calls f_7000de0e94 | C |
| 0x7000de10f4 | clears +0xa0..+0xf0 block then strncpy from +0x744 | C |
| 0x7000de1280 | after predicate guard calls f_7000deab58, f_7000de9cd0 and f_70000a7360 | I |
| 0x7000de13f4 | after predicate guard calls f_70017c2378 and f_70018688e4 | I |
| 0x7000de14f0 | large initialiser: operator new, memcpy, writes +0x2d58 block | C |
| 0x7000de207c | resets +0x2d58 flags and allocates 4 bytes | C |
| 0x7000de21cc | clears +0x2d58 flags then reallocates via operator new | C |
| 0x7000de2270 | allocates 4 bytes and clears the +0x2d58 header fields | C |
| 0x7000de2300 | copies halfword +0x14 to +0x48 and calls six helpers | I |
| 0x7000de2a70 | computes element count from pointer difference divided by 0x18 | I |
| 0x7000de2a98 | checks element count <= 4 and byte +0x2d58 | I |
| 0x7000de2ae8 | predicate f_7000deb60c then f_70000a75a0 and f_7000deba10 | I |
| 0x7000de2bc4 | queries id 0x2c5, tests byte +0x310, calls five helpers | I |
| 0x7000de2fd8 | after predicate calls f_7000debbd0 with ids 0x1474 and 0x13d | I |
| 0x7000de3058 | reads element count and byte +0x2d58, calls f_70005e6b40 | I |
| 0x7000de30ec | returns constant 0 | I |
| 0x7000de30f4 | after f_700088e530, returns 0 or -2 from +0x98 minus 1 | I |
| 0x7000de3148 | parses index with atoi then calls f_7000de3f68 | C |
| 0x7000de31e4 | atoi index, then f_7000de3f68 over the +0x2d40 array | C |
| 0x7000de32b0 | converts halfword at stack+0x1c and calls f_7000de3f68 | I |
| 0x7000de3334 | converts halfword then calls f_7000de3f68 with count | I |
| 0x7000de33d4 | atoi argument, converts it, then calls f_7000de40a0 | C |
| 0x7000de3474 | converts halfword +0x1c then calls f_7000de40a0 | I |
| 0x7000de34ec | reads element count and byte +0x2d58, calls f_70005e6b40 | I |
| 0x7000de3920 | clears memory and initialises sub-object at +0x2d60 | I |
| 0x7000de3c00 | null-guarded helper clearing +0x0 and calling f_70018a38a0 | I |
| 0x7000de3c8c | same null-guarded helper, clears +0x0 then f_70018a38a0 | I |
| 0x7000de3d18 | vtable slot 7: resets +0x18 handle and clears +0x28 | I |
| 0x7000de3d58 | vector copy: zeroes fields then memmove or tail to f_7000de3dc4 | I |
| 0x7000de3dc4 | vector range constructor: zeroes fields then memcpy path | I |
| 0x7000de3e30 | iterates option records via f_7000deb60c, f_7000dea860, f_7000de9cd0 | I |
| 0x7000de3f68 | compares two bytes at +0x2d58 and branches on a float test | I |
| 0x7000de40a0 | looks up entry at +0x8 and calls f_7000de3e30, returns 1 | I |
| 0x7000de42d0 | destructor: frees +0x2d40 allocation, resets vtable at +0x0 | I |
| 0x7000de466c | bulk-builds variant records starting with f_7000df0e34 and f_7000df0dd4 | I |
| 0x7000de4a2c | boolean wrapper returning the low bit of f_70003fe074 | I |
| 0x7000de4a44 | parses integer with atoi, rejects values above 3 | I |
| 0x7000de4b04 | atoi setter storing 0 at +0x3538 when value is 3 or less | I |
| 0x7000de4b40 | atoi parse then f_700088e520 and f_700089de28 when value at most 3 | I |
| 0x7000de4c3c | atoi parse then large option setup keyed on x2 equal 1 | I |
| 0x7000de5004 | increments the 32-bit counter at +0x3538 by one | I |
| 0x7000de5360 | vtable destructor: calls f_70007e10f0 then frees this | I |
| 0x7000de5f0c | boolean wrapper returning low bit of f_70003fe074 | I |
| 0x7000de5f58 | atoi parse then returns field +0x300 as the value | I |
| 0x7000de5fb0 | atoi setter stores parsed value at +0x304 | I |
| 0x7000de6014 | atoi setter stores parsed value at +0x308 | I |
| 0x7000de6070 | guarded call to f_700188a41c through object at +0x18 | I |
| 0x7000de60c0 | virtual call through +0x1e8 then dissolve effect helper f_70012f3af4 | I |
| 0x7000de6174 | checks f_70012f44ac then issues a 0x1e-argument call | I |
| 0x7000de61ec | dispatch when byte behind +0x998 is non-zero | I |
| 0x7000de6238 | returns 0; eight-byte stub with no work | H |
| 0x7000de6ae8 | destructor: destroys member at +0x98 then frees this | I |
| 0x7000de6b6c | destructor adjusting this by -0x98 before destroying and freeing | I |
| 0x7000de7780 | compares two pointers distance against 5 and indexes byte table +0x572 | I |
| 0x7000de7aa0 | sorts two records by float key at +0x4, swapping +0x0 | I |
| 0x7000de7bac | indexes 33-byte records at +0x9a0, falls back to +0xc29 | I |
| 0x7000de7bd8 | checks bytes at +0x7a4 and +0x990 then calls f_7000d74ba4 | I |
| 0x7000de7c28 | same byte guard then f_700065eff0 and f_7000bb29a0 | I |
| 0x7000de7c88 | memsets 0x16b bytes at +0x9a0 and clears byte at +0x770 | I |
| 0x7000de7ca8 | queries f_7000aa60e4 then dispatches virtual slot before f_7000d74ba4 | I |
| 0x7000de7d2c | copies a name with strncpy after f_7001345ffc, index at most 10 | I |
| 0x7000de7e00 | switch on 2/3/5 returning a float threshold 1.0 | I |
| 0x7000de7ec8 | selects a float vector for cases 2/3/5 from table +0xa48 | I |
| 0x7000de7f70 | indexes 8-byte table at +0x7f8 and calls f_70013f0308 | I |
| 0x7000de8030 | clamps index to 1..4 then reads 12-byte records at +0x718 | I |
| 0x7000de8094 | tests absolute x against 63.5 minus y, floats at +0x0/+0x8 | I |
| 0x7000de80bc | same 63.5 float test plus call to f_70013f0574 | I |
| 0x7000de816c | adds 63.5 to +0x8 and compares vector with +0xdc8+0x30 | I |
| 0x7000de81d0 | computes fma with -62.5 offset and returns absolute float | I |
| 0x7000de8238 | picks table +0x340 or +0x718 and indexes 12-byte rows | I |
| 0x7000de825c | same table pick, returns float at row + 0x8 | I |
| 0x7000de8290 | atan2f of floats at +0x0/+0x8 then stores at +0xcc/+0xd4 | I |
| 0x7000de84b0 | checks state at +0x18c then strcpys via f_70017cd144 and f_70017cd174 | I |
| 0x7000de87c0 | returns the constant 1 | I |
| 0x7000de87d0 | returns the constant 1 | I |
| 0x7000de87e0 | float range test on +0x0 against 4.625 and 84.0 | I |
| 0x7000de8820 | scales float by 9.0 and 0.166 then compares with 4.625 | I |
| 0x7000de8870 | grass border math using three f_70013f00xx helpers over vertex floats | I |
| 0x7000de8c30 | float math with 9.0 offset over pair at +0x0 | I |
| 0x7000de8de0 | long float routine calling f_7000de9300 and building vectors | I |
| 0x7000de9300 | computes absolute differences then f_70013ed5fc, tail f_7000de8de0 | I |
| 0x7000de94c0 | returns 3 or 4 from a plus or minus 62.75 float test | I |
| 0x7000de9560 | tests float at +0x8 against plus or minus 62.75 | I |
| 0x7000de95d0 | dot product of +0x0/+0x4 with +0x8 returns a sign flag | I |
| 0x7000de9600 | computes -62.75 scaled dot and returns 0 or -1 | I |
| 0x7000de96a0 | one-time static initialisation building a table via f_70019c7290 | C |
| 0x7000de9974 | calls f_7000de96a0 then resets the float at +0x4 | I |
| 0x7000de99d0 | calls f_7000de96a0 with +0x10/+0x20 then f_70005b15f0 | I |
| 0x7000de9a30 | resolves a name from index at +0x94/+0x96, default +0xc29 | I |
| 0x7000de9a84 | packs flag 0x100 from +0x96 with index at +0x94 | I |
| 0x7000de9a9c | snprintf of the name into a 0x40-byte caller buffer | C |
| 0x7000de9ad0 | counts linked nodes following +0x68 until null | I |
| 0x7000de9aec | applies relative offset fixups to pointers at +0x40 through +0x60 | I |
| 0x7000de9b70 | bounds-checked 16-bit table lookup at +0x70 | I |
| 0x7000de9b94 | bounds-checked 16-bit lookup in table +0x78 | I |
| 0x7000de9bb8 | bounds-checked 16-bit lookup in table +0x80 | I |
| 0x7000de9be0 | validates index against +0x94 and table +0x80, returns flag | I |
| 0x7000de9c8c | bounds-checked 32-bit lookup into table +0x88 | I |
| 0x7000de9cb8 | reports whether pointer at +0x88 is set | I |
| 0x7000de9cd0 | iterates 16-bit count at +0x8 calling f_7000de9d60 | I |
| 0x7000de9d60 | matches key at +0x0 and checks flag byte at +0x2a | I |
| 0x7000de9e00 | loops over 16-bit count calling f_7000de9e90 per entry | I |
| 0x7000de9e90 | per-entry callback using child +0x20 and f_70007454f4 | I |
| 0x7000dea11c | fixes the self-relative pointer stored at +0x0 | I |
| 0x7000dea130 | bounds-checked 16-bit lookup returning 0xffff when out of range | I |
| 0x7000dea154 | fixes the self-relative pointer stored at +0x0 | I |
| 0x7000dea168 | applies self-relative fixups at +0x0, +0x8 and +0x10 | I |
| 0x7000dea19c | compares 32-bit key at +0x0 and stores into +0x1c | I |
| 0x7000dea1f0 | same 32-bit key compare and store to +0x1c | I |
| 0x7000dea244 | fixes +0x0, stores x2+0x10 at +0x8, calls f_7000dea290 | I |
| 0x7000dea290 | object loader: relocates pointers then runs six fixup helpers | I |
| 0x7000dea814 | bounds-checks index against +0x6a and returns 0x98-byte record | I |
| 0x7000dea860 | computes record index from pointer minus base +0x10 over 0x98 | I |
| 0x7000dea884 | returns address of 16-byte record from table +0x30 into x2 | I |
| 0x7000dea8c8 | returns 16-byte record address from the +0x38 table | I |
| 0x7000dea90c | bounds check then tail-calls f_7000de9e00 on record +0x30 | I |
| 0x7000dea940 | returns 16-byte record address from the +0x40 table | I |
| 0x7000dea984 | returns 32-byte record address from the +0x48 table | I |
| 0x7000dea9cc | returns 16-byte record address from the +0x58 table | I |
| 0x7000deaa10 | returns 4-byte record address from the +0x60 table | I |
| 0x7000deaa60 | finds 32-bit key in +0x50 table and frees scratch | I |
| 0x7000deaae0 | constructor: builds map via f_7000deb680 and sets vtable +0x158 | I |
| 0x7000deab1c | vtable destructor: calls f_7000deab18 then frees this | I |
| 0x7000deab40 | forwards to f_7000dea814 when member +0x18 is set | I |
| 0x7000deab58 | forwards to f_7000dea884 when member +0x18 is set | I |
| 0x7000deab70 | forwards to f_7000dea8c8 when member +0x18 is set | I |
| 0x7000deaebc | vtable slot 7: large update over f_70008e0510 and f_70008dc780 | I |
| 0x7000deb550 | lazily creates the object at +0x288 with operator new | I |
| 0x7000deb5d4 | releases object at +0x288 through its virtual slot 1 | I |
| 0x7000deb60c | returns object at +0x288 through out-param plus non-null flag | I |
| 0x7000deb63c | same +0x288 handle getter writing through out-param | I |
| 0x7000deb680 | constructor: allocates array and copies bounds from +0x6a | I |
| 0x7000deb6fc | constructs an empty record with vtable from +0x1c0 | I |
| 0x7000deb720 | constructor allocating count from +0x6a with operator new[] | I |
| 0x7000deb78c | destructor freeing the +0x20 and +0x8 arrays | I |
| 0x7000deb7ec | destructor: resets vtable then frees +0x20 and +0x8 | I |
| 0x7000deb85c | vtable slot 4: switches on the +0x96 type and calls f_7000de9a84 | I |
| 0x7000deb8e0 | 16-bit setter into table +0x20 bounded by +0x6a | I |
| 0x7000deb900 | 16-bit getter from table +0x20 bounded by +0x6a | I |
| 0x7000deb930 | range-checks x2 against +0x6a then calls f_7000dea814 | I |
| 0x7000deba10 | range check then bulk write through f_7000dea814 | I |
| 0x7000debbd0 | range check then bulk update via f_7000dea814 | I |
| 0x7000debd00 | copies a name with strncpy after the f_7000dea9cc lookup | I |
| 0x7000debe60 | vtable slot 2: rejects index 0xffff then calls f_7000deaa10 | I |
| 0x7000debf44 | resolves entry at +0x10 then applies f_70007454f4 | I |
| 0x7000dec320 | wrapper over f_7000debf44 with cached register arguments | I |

</details>
