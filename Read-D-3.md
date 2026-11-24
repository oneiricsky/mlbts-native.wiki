_This page is generated from `work/map/index/` (and `work/map/saves/schema.json` for Save schema) by `tools/map_functions_doc.py`, built from the game's own code and saves with `tools/map_roles.py` and `tools/save_schema.py`. Edit the tool, not this page._

Region D, part 3 of 3: **834 functions** read from their own code (52 confirmed by a string or a named callee, 781 inferred from the operations, 1 guesses). These are leads, not verified facts; the audit is on [Read roles](Read-roles).

Rows are in address order and folded in 256 KB bands; open the band you need. The columns are the address, the role in plain words, and the tag that says how the reader justified it.

<details>
<summary>0x7001380000 – 0x70013bffff · 400 functions</summary>

| Address | Role | Tag |
|---|---|---|
| 0x700138a830 | frees the array at +0x8, destroying its elements | I |
| 0x700138a94c | bounds-checks index x1 against 0x28, dispatches table +0xed0 | I |
| 0x700138a9b4 | writes constant floats 0x3d088889 and 0xc4770000 at +0x8 | I |
| 0x700138a9d0 | compares the f_70013a4d4c result with 0x2930c, returns flag | I |
| 0x700138aa24 | computes an interval from f_70013a4d4c against 0x2930c | I |
| 0x700138acf8 | virtual call slot +0x70 then f_70003c8cb0 and f_70012ef228 | I |
| 0x700138aed8 | large pose blend applying f_700138a94c and f_70013eafc8 | I |
| 0x700138b324 | matches type nibbles at [x1] and [x19], tails f_7000574c40 | I |
| 0x700138b5f8 | scales two float4 vectors in place | I |
| 0x700138b674 | zeroes a 0x28-byte struct and stores x8 at +0x24 | I |
| 0x700138b69c | initialises a 0x38-byte struct with type 1 | I |
| 0x700138b6c4 | guards on byte +0x3a then evaluates the pose via f_700138aed8 | I |
| 0x700138b7d4 | copies a 0xa6-byte state struct including byte flags | I |
| 0x700138b900 | zeroes a 0x2a0-byte struct, sets type 4 at +0x0 | I |
| 0x700138b930 | interpolates between two keyframes with a float subtract | I |
| 0x700138bcd4 | builds a 2-entry keyframe list with memcpy, type 2 | I |
| 0x700138bfe0 | initialises a struct with type 3 at +0x0 | I |
| 0x700138c000 | stores a 7-byte name at +0x44 and id at +0x40 | I |
| 0x700138c064 | tests whether the type at +0x18 lies in 6..9 | I |
| 0x700138c088 | tests whether the type at +0x18 lies in 0xa..0xd | I |
| 0x700138c0a4 | copies a 7-byte name to the buffer at +0x8 | I |
| 0x700138c0d0 | walks list at +0x20 computing a division, calls f_70013ea9fc | I |
| 0x700138c620 | builds a pose from float4 at +0x30/+0x38 into +0x8 | I |
| 0x700138cab0 | vtable slot 8: copies name from +0x14, fills via f_700138cd94 | I |
| 0x700138cd94 | switch on low nibble of [x1] builds the entry, memcpy | I |
| 0x700138cfa0 | copies the 7-byte name at +0x44 and the id at +0x40 | I |
| 0x700138d1f4 | calls f_700138cd94 then masks the type nibble at +0x0 | I |
| 0x700138d360 | walks the array at +0x20 accumulating 16-bit entries | I |
| 0x700138d470 | returns the entry at +0x20 in *x1 after a type check | I |
| 0x700138d5c0 | computes a float from the packed field word at [+0x20] | I |
| 0x700138d7d0 | converts pointer fields at +0x20/+0x28 to self-relative offsets | I |
| 0x700138d7f0 | sets +0x38 and converts +0x20/+0x28 offsets back to pointers | I |
| 0x700138d830 | iterates children at +0x20 calling f_700138b6c4, virtual +0x20 | I |
| 0x700138d980 | vtable slot 4: rebuilds all pose tracks after memset | I |
| 0x700138def8 | walks the object at +0x38 dispatching vtable slot +0x28 | I |
| 0x700138e2b0 | if flag byte +0x4d set, samples keyframes via f_700138bcd4 | I |
| 0x700138e718 | creates a track with length 0x3c and flags 4,1 | I |
| 0x700138ead8 | zeroes 0x250 bytes and copies a track block | I |
| 0x700138f320 | iterates the array at +0x20 computing per-element values | I |
| 0x700138f6e0 | walks array at +0x20 with weights 0x13/0x42, writes +0xf0 | I |
| 0x700138f834 | clears fields, sets -1.0f at +0xb4, calls f_700138c620 | I |
| 0x700138fc7c | dispatch slot +0x188 on +0x38 then f_700138fd74 | I |
| 0x700138fd74 | creates a 0x3c-long track and applies f_700138a94c | I |
| 0x7001390154 | if bit 0 of +0x36 clear, evaluates with f_7001385ae0 | I |
| 0x7001390260 | checks float at +0x50 positive then applies f_7001385acc | I |
| 0x7001390368 | builds a request with id 0x5d and calls f_7001385acc | I |
| 0x70013904a0 | walks nodes by kind byte +0x1 collecting values into +0xb0 | I |
| 0x7001391034 | if the float at +0x54 is positive, builds pose entries | I |
| 0x7001391418 | fills a 0x3c-length track with 4 sub-channels | I |
| 0x7001391b80 | creates a 0x3c track, writes -1 sentinels at +0x1c/+0x24 | I |
| 0x7001391e70 | converts a float with the scale at +0xdd8, clamps to 0x3fffff | I |
| 0x7001391eb0 | branches on kind byte +0x1 (0x17/0x18), tails f_70013931d8 | I |
| 0x7001392340 | copies curve data at +0x10 via f_700139b870, masks +0x28 | I |
| 0x7001392480 | samples floats at +0x110/+0x114 and memcpys the result | I |
| 0x70013927d4 | composes several curve evaluations into the outputs | I |
| 0x7001392b20 | tests flag bits at +0x4 then evaluates via f_70013927d4 | I |
| 0x7001392c74 | evaluates curves with flag arguments 0 and 1 | I |
| 0x7001392dc4 | reads a 16-bit pair at +0x28 and evaluates curve pairs | I |
| 0x70013931d8 | calls f_7001392dc4 then finishes with f_700139cd20 | I |
| 0x7001393380 | initialises a 0x28-byte descriptor with x8 at +0x10/+0x24 | I |
| 0x7001393480 | initialises a 0x44-byte descriptor with x8 at three offsets | I |
| 0x70013937a0 | reads packed index at +0x4, scale at +0x530, tails f_7001393894 | I |
| 0x7001393894 | large curve sampler emitting values via f_700139cd20 | I |
| 0x7001394144 | classifies kind byte +0x1 in 0x10..0x1b, calls f_7001394250 | I |
| 0x7001394250 | unpacks three 22-bit indices from +0x18 and scales | I |
| 0x70013942c0 | rebases the packed offset at +0x4 when x1 is in range | I |
| 0x700139430c | returns base pointer plus the offset at +0x4, or null | I |
| 0x7001394328 | handles kinds 0x15..0x18, returns a scaled 16-bit value | I |
| 0x70013943fc | handles kinds 0x15..0x18 then calls f_70013f1050 | I |
| 0x70013945b8 | zeroes a 0x100-byte struct and sets kind 0x10 | I |
| 0x7001394604 | zeroes 0x1e4 bytes and sets kind 0x11 | I |
| 0x7001394640 | samples the curve into outputs with the float helpers | I |
| 0x70013949d4 | zeroes a 0x8c-byte struct and sets kind 0x13 | I |
| 0x7001394a10 | evaluates a blend and negates the three float outputs | I |
| 0x7001394d4c | zeroes 0x118 bytes and sets kind 0x12 | I |
| 0x7001394d80 | large curve evaluation writing the float outputs | I |
| 0x7001395380 | evaluates a curve and clamps the result | I |
| 0x70013955a4 | samples using the 16-bit count at +0xc, branch on +0x0 | I |
| 0x7001395a0c | samples the curve using the 16-bit value at +0x12 | I |
| 0x7001395ae8 | converts a float into the scaled 16-bit value at +0x12 | I |
| 0x7001395bd0 | zeroes a small struct and sets kind 0x15 | I |
| 0x7001395bf0 | large evaluation path for one curve kind | I |
| 0x7001396310 | packs two 32-bit outputs and tails f_70013a9440 | I |
| 0x70013963c8 | samples the curve and packs the two outputs | I |
| 0x700139659c | zeroes a 0xc0-byte struct and sets kind 0x16 | I |
| 0x70013965d8 | zeroes a 0x30-byte struct and sets kind 0x1a | I |
| 0x70013965f4 | scales by 65535.0f and calls f_700139b780 | I |
| 0x7001396820 | zeroes a 0xd0-byte struct and sets kind 0x1b | I |
| 0x7001396860 | initialises a 0x3c-byte struct with byte 1 at +0x0 | I |
| 0x7001396884 | evaluates three curves with indices 3, 2, 1 | I |
| 0x7001396b40 | evaluates the spline at +0xc0, stores 16-bit at +0x18 | I |
| 0x70013970d4 | evaluates curve values then calls f_70013f1200 | I |
| 0x7001397388 | large curve evaluation via f_70013f1200 and f_70013f1700 | I |
| 0x7001397824 | zeroes a small struct and sets 16-bit kind 2 | I |
| 0x7001397840 | initialises a struct with byte kind 3 at +0x0 | I |
| 0x700139785c | sets byte +0x1c, ORs flag 2, calls f_7001396b40 | I |
| 0x7001397a74 | allocates a 0x1e4-byte curve entry and evaluates it | I |
| 0x7001397bf4 | clears the high index bits at +0x4, optional f_70013583e4 | I |
| 0x7001397d80 | allocates a kind 0x13 entry and evaluates it | I |
| 0x7001397f24 | allocates a kind 0x12 entry and evaluates it | I |
| 0x70013983b0 | builds and evaluates a kind 0x15 curve entry | I |
| 0x7001398680 | builds a kind 2 entry and evaluates f_7001396b40 | I |
| 0x70013989e0 | evaluates a curve entry, stores a 16-bit count at +0xe | I |
| 0x7001398f5c | evaluates a curve entry then calls f_7001397bf4 | I |
| 0x7001399234 | indexes the pointer array at +0x8 by +0x30, tails f_7001386348 | I |
| 0x7001399270 | evaluates a kind 0x10 entry, stores 16-bit value at +0xe | I |
| 0x7001399430 | builds a kind 0x1a entry and evaluates f_70013965f4 | I |
| 0x70013998ac | builds a kind 0x1b entry and evaluates it | I |
| 0x700139999c | zeroes *x1 then tails f_70013999b0 | I |
| 0x70013999b0 | main curve dispatcher: switches on the kind byte | I |
| 0x700139aa40 | compares curve kinds 0x16/0x1a and a byte at +0xbd8 | I |
| 0x700139ab40 | reads a packed float index from [x0+0x18]+0x4 | I |
| 0x700139acf0 | multiplies the packed index at +0x20 by the scale at +0x530 | I |
| 0x700139ad2c | returns the scale for the packed index at +0x20, else 0 | I |
| 0x700139ad70 | constructs a curve object by kind via the +0xb48 jump table | I |
| 0x700139b1a0 | searches against the scale at +0xdd8, writes two outputs | I |
| 0x700139b2b8 | constructs a curve via f_700139ad70 and returns its scaled value | I |
| 0x700139b414 | sets -1.0f at +0x8 and rebases +0x18/+0x20 offsets | I |
| 0x700139b440 | rebases the offsets at +0x18/+0x20 into pointers | I |
| 0x700139b540 | collects entries from +0x18, calls f_7001394144, frees | I |
| 0x700139b614 | returns 0.5*sin(pi*x) (vtable slot 6) | I |
| 0x700139b640 | computes cosf envelope then stores packed byte limits at +0x1c and +0x24 | I |
| 0x700139b6f0 | zero-initialises fields +0x10 to +0x60 and stores 0x1b at +0x5c | I |
| 0x700139b780 | repacks the header words at +0x0/+0x8/+0xc into the output object | I |
| 0x700139b870 | sign-extends a 12-bit field from x1 and converts it to float | I |
| 0x700139b9a8 | decodes a 22-bit signed field from x1 into floats | I |
| 0x700139bcb8 | runs three SIMD helpers then multiplies two float pairs at +0x28 | I |
| 0x700139bd70 | blends pose data through f_70013f1700, f_70013f1200 and f_70013f1950 | I |
| 0x700139c2a0 | second pose blend using the same f_70013f1 helper trio | I |
| 0x700139c7d0 | third pose blend variant through f_70013f1700/f_70013f1200/f_70013f1950 | I |
| 0x700139cd20 | loops count at +0x5c calling f_700139cde8 for each index | I |
| 0x700139cde8 | updates one entry of the +0x8 array via six helper calls | I |
| 0x700139d1e0 | writes the +0x64 value into the +0x8 bone then tails f_70013acf20 | I |
| 0x700139d32c | forwards to f_70013acf20 with a pointer to +0x10 | I |
| 0x700139d33c | tests flags at x1+0x2b0 via f_700137f0d8 then updates state | I |
| 0x700139da38 | reads two floats from x1+0x2b0 and stores halves at +0x44 | I |
| 0x700139dc1c | same two-float read from x1+0x10, stores halves at +0x62 | I |
| 0x700139de00 | sets up temporary state and calls f_700139e0fc and f_700139e484 | I |
| 0x700139e0fc | initialises the output struct at x1 and reads table at +0x760 | I |
| 0x700139e484 | second variant: initialises the struct and calls f_700139f95c | I |
| 0x700139e7e8 | drives both pose variants, calling f_700139edf4 and f_700139f4a4 | I |
| 0x700139edf4 | compares byte +0x11 of two objects and early-outs | I |
| 0x700139f4a4 | compares byte +0x12 of two objects and stores the result byte | I |
| 0x700139f6f4 | scales the uint16 at +0x2a by 0.002 then takes sqrtf | C |
| 0x700139f95c | same 0.002 scaling and sqrtf using the uint16 field at +0x48 | C |
| 0x700139fbc4 | caches sub-objects from +0xaa8 and +0xfc8 into +0x78 and +0xa0 | I |
| 0x700139fc84 | frees the buffer at +0x70 and clears the range at +0x68 | I |
| 0x700139fd20 | teardown: clears fields +0x38 to +0x68 and frees pool blocks | I |
| 0x70013a07f0 | resets +0x4 and re-registers buffers through the f_7000536 pool calls | I |
| 0x70013a0980 | searches the array at +0x70 by id x1, returns entry fields | I |
| 0x70013a09c4 | sets flag +0xbc when the global at +0x568 is at least 13 | I |
| 0x70013a09e4 | caches objects from +0xaa8 and +0xcb0 then starts at x1+0x7f | I |
| 0x70013a0aa4 | guard on +0x38 then blend via f_7001397d80 and f_7001397f24 | I |
| 0x70013a0bfc | guarded blend calling f_700135aeb4, f_7001399270 and f_70013989e0 | I |
| 0x70013a0dcc | third guarded blend variant calling f_700135aeb4 and f_7001398680 | I |
| 0x70013a0f40 | returns 1 early when +0x38 is zero, else applies f_70013999b0 | I |
| 0x70013a10f0 | virtual call through +0x30 when the +0x48 count is set | I |
| 0x70013a1260 | array insert or resize using operator new[] and free | C |
| 0x70013a1490 | large frame update calling f_700138f320, f_7001391034 and f_70013a1b20 | I |
| 0x70013a1b20 | null-checks x1, reads +0x230 and calls six evaluation helpers | I |
| 0x70013a1dbc | sibling of 0x70013a1b20 processing another body with the same callees | I |
| 0x70013a1fe0 | guarded call to f_7001397fd8 using the table at +0xfe0 | I |
| 0x70013a21c0 | memset plus pool calls rebuild the container at +0x78 | C |
| 0x70013a28c0 | iterates the +0x38 entries writing the array pointer at +0x70 | I |
| 0x70013a2a5c | compares uint16 fields +0x0/+0x2 against 12345 and 27 | I |
| 0x70013a2ac0 | walks the table at +0x40/+0x70 and returns the +0xc40 global | I |
| 0x70013a2f60 | reallocates the buffer at +0x78 unless +0x58 equals 0x28a | C |
| 0x70013a30a4 | constructor: clears +0x78, links +0xcb0 and fills +0x160 | I |
| 0x70013a31c0 | destroy path: dispatches +0x160 slot 0x20 then calls f_700139fd20 | I |
| 0x70013a32ac | destroys the global object at +0xc40 and clears its pointer | I |
| 0x70013a32f0 | resets state: calls f_7001389910 then a virtual method at +0x160 | I |
| 0x70013a34f0 | virtual call on the +0x160 object then calls f_7000559c3c | I |
| 0x70013a3580 | looks up BALLWU1 via f_700139fe50 then calls f_70013a2f60 | I |
| 0x70013a3770 | resets the sub-object at +0x98 after a virtual call | I |
| 0x70013a37b8 | calls f_70013a0aa4 when the +0x3e8 flag is set | I |
| 0x70013a38d0 | virtual call on +0x160 and returns the float result | I |
| 0x70013a392c | calls f_70013a0bfc when the flag at +0x3e8 is set | I |
| 0x70013a3a80 | calls the f_70013a0dcc pose variant behind the +0x3e8 flag | I |
| 0x70013a3be4 | blend variant calling f_700135aeb4 and f_70013983b0 | I |
| 0x70013a3dec | blend variant calling f_700139acf0 and f_7001399430 | I |
| 0x70013a4008 | blend variant calling f_700139acf0 and f_70013998ac | I |
| 0x70013a41d0 | virtual forward when the +0x3e8 flag and the +0x88 pointer are set | I |
| 0x70013a4340 | calls f_700138aa1c guarded by the +0x3e8 flag and +0x88 pointer | I |
| 0x70013a4528 | double virtual dispatch on the object at +0x160 | I |
| 0x70013a4578 | virtual call then returns the constant 1 | I |
| 0x70013a45e0 | virtual dispatch then calls f_70013999b0 and f_70013acf20 | I |
| 0x70013a46e4 | forwards to f_70013a10f0 after a virtual dispatch | I |
| 0x70013a4750 | tail-calls f_700139b540 with the +0x90 and +0x230 keys | I |
| 0x70013a47b0 | null-guarded tail call to f_700138c0d0 via +0x90 and +0x50 | I |
| 0x70013a47d4 | virtual call through +0x160 and returns its result | I |
| 0x70013a4880 | virtual dispatch then checks the +0x90 pointer of x20 | I |
| 0x70013a4900 | iterates entries and calls f_70013a1490 for each one | I |
| 0x70013a4ba0 | applies f_70013897f0 and the f_700138c09c/f_700138c0a4 pair | I |
| 0x70013a4d4c | virtual dispatch then reads the +0x88 pointer | I |
| 0x70013a4dc0 | virtual dispatch then forwards on the +0x88 sub-object | I |
| 0x70013a4e98 | indexes a table by the +0x88 field and returns the entry | I |
| 0x70013a4ed0 | virtual dispatch then forwards on the +0x90 sub-object | I |
| 0x70013a4fb0 | virtual call through +0x160 then updates state from caller data | I |
| 0x70013a5118 | returns the float at +0x90 to +0x10, or zero when null | I |
| 0x70013a5130 | virtual dispatch then calls f_700138d470 on the +0x90 object | I |
| 0x70013a51e4 | virtual dispatch and tail forward through the +0x160 object | I |
| 0x70013a5240 | virtual dispatch then rebuilds buffers via f_70013a2f60 with new[] | I |
| 0x70013a54f0 | virtual call through +0x160 followed by a long state update | I |
| 0x70013a5794 | calls f_7001389910 then f_70013a1fe0 plus two small helpers | I |
| 0x70013a58a0 | guarded by the +0x3e8 flag, calls f_700138a9d0 | I |
| 0x70013a5978 | reads +0xa80 and +0xa88 then calls f_70013a1260 | I |
| 0x70013a5b50 | common virtual dispatch wrapper on the +0x160 object | I |
| 0x70013a5c00 | second common virtual dispatch wrapper with one argument | I |
| 0x70013a5ca4 | rebuilds the container: f_70013a21c0 then f_70013a28c0 | I |
| 0x70013a5d90 | virtual dispatch then f_700139ab40, tails f_700012d020 | I |
| 0x70013a5e88 | lazily creates a thread and stores it at +0xe20 | C |
| 0x70013a5f70 | returns 1 when the global pointer at +0xc40 is non-null | I |
| 0x70013a5f88 | allocates 0x178 bytes, memsets it and stores globals | C |
| 0x70013a6044 | tail-calls f_70013a3580 with the global fetched from +0xf88 | I |
| 0x70013a6058 | virtual dispatch wrapper around f_700139fd20 | I |
| 0x70013a60a8 | one-shot flag at +0x3e8 then calls f_70013a32f0 | I |
| 0x70013a60f4 | returns a float through +0xf88 when the +0x3e8 flag is set | I |
| 0x70013a6180 | combines byte flags at +0x88 and +0x6d8 then calls f_70013a5794 | I |
| 0x70013a61f8 | moves a byte flag from +0x88 to +0x6d8 and clears the source | I |
| 0x70013a6218 | moves the flag from +0x6d8 back to +0x88 and returns +0x3ec | I |
| 0x70013a6248 | guarded update using the +0xf98 flag and the +0xf90 table | I |
| 0x70013a63b0 | runs only when the flag at +0x3f5 is set | I |
| 0x70013a6504 | compares the +0x6c8 float with 0.75 and tails f_7001385e20 | I |
| 0x70013a6870 | reads the +0xf88 global and forwards a virtual call at +0x160 | I |
| 0x70013a6ad4 | virtual dispatch via the +0xf88 object, returns it in x0 | I |
| 0x70013a6b40 | virtual dispatch via the +0xf88 object, returns a float | I |
| 0x70013a6bac | virtual dispatch via the +0xf88 object plus extra state update | I |
| 0x70013a6c58 | reads the float at +0x3ec then calls f_700138d5c0 | I |
| 0x70013a6cf0 | fills the constant table at +0x404 and zeroes +0x130 | I |
| 0x70013a6e40 | opens a file: strncpy path then f_70018c66d0 in rbFS mode | C |
| 0x70013a6f28 | clamped read: checks the offset against +0x114 then tail-reads | I |
| 0x70013a6f60 | early-outs unless the +0x130 object has a positive +0x1c float | I |
| 0x70013a7200 | decodes from the stream object at +0x130 gated by +0x1d4 | I |
| 0x70013a7428 | checks flag bit 5 at x3+0x9 then calls f_70013a7200 | I |
| 0x70013a7580 | allocates a 0x48-byte object, registers it, tails f_700134e1bc | C |
| 0x70013a78d8 | destructor: calls f_70013a77a0 then frees the object | I |
| 0x70013a816c | destructor: releases the container at +0x140 then frees | I |
| 0x70013a81c0 | allocates the array of x1 elements with operator new[] | C |
| 0x70013a8234 | frees the pointer at +0x8, else reads the halfword at +0x10 | I |
| 0x70013a8410 | iterates the linked list at +0x8 calling f_70003cc314 | I |
| 0x70013a85f8 | releases members +0x28 and +0x30 then clears +0x28 | I |
| 0x70013a866c | initialises three 0x14-byte records at the global +0xe38 | I |
| 0x70013a86a0 | zero-initialises members and stores 5 at +0x68 | I |
| 0x70013a86c4 | sets or clears bit 1 of the flags at +0x4a | I |
| 0x70013a86e4 | sets or clears bit 2 of the flags at +0x4a | I |
| 0x70013a8704 | sets or clears bit 6 of the flags at +0x4a | I |
| 0x70013a8724 | sets or clears bit 3 of the flags at +0x4a | I |
| 0x70013a8744 | conditionally sets bit 0 of +0x42 when +0x30 is set | I |
| 0x70013a875c | sets or clears bit 11 of the flags at +0x4a | I |
| 0x70013a877c | sets the bit 10 flag then rebuilds the buffer at +0x50 | I |
| 0x70013a886c | when flag bit 10 is set, copies +0x4c into the +0x570 global | I |
| 0x70013a8914 | empty body with no operations | H |
| 0x70013a8920 | copies x1 into the object, allocating via f_70013a81c0 | I |
| 0x70013a8a00 | constructor: clears members and allocates through f_70013a81c0 | I |
| 0x70013a8ac0 | guarded tail call to f_70012ef220 through the +0x28 pointer | I |
| 0x70013a8ae0 | virtual dispatch then clears the state at -0x40 | I |
| 0x70013a8bc4 | virtual dispatch and returns the packed float results | I |
| 0x70013a8c2c | tail-calls f_70003ce470 with the index at +0x68 | I |
| 0x70013a8c40 | updates via +0x70 virtual then f_7001349448, tails f_700012d020 | I |
| 0x70013a8d1c | lazily creates the thread kept at +0xe20 | C |
| 0x70013a8e08 | virtual dispatch then calls f_70013a8ea4 with a stack flag | I |
| 0x70013a8ea4 | starts an animation: writes ids to +0x4c and +0x4e | I |
| 0x70013a8fd8 | compares the requested anim id with +0x40 before switching | I |
| 0x70013a90d0 | gated by bit 8 of +0x4a, runs three pose updates | I |
| 0x70013a9294 | drives the pose sub-evaluators f_70013a9c20 through f_70013abcb0 | I |
| 0x70013a9440 | sets flag bit 2 at +0x4a and applies the pose | I |
| 0x70013a9844 | requests pose 0x186a0 then calls f_70013a9440 | I |
| 0x70013a9900 | clears bit 9 at +0x1a then calls six size helpers | I |
| 0x70013a9b20 | validates the animation record then calls f_70013a9900 | I |
| 0x70013a9c20 | applies one pose channel after the f_70013a9b20 guard | I |
| 0x70013a9f80 | second pose channel, gated by bit 0 of +0x4a | I |
| 0x70013aa2e0 | third pose channel with a f_70003ce030 pre-step | I |
| 0x70013aa510 | fourth pose channel over the same guard and dump calls | I |
| 0x70013aa740 | larger pose channel using sqrtf behind the f_70013a9b20 guard | I |
| 0x70013aac30 | sibling of 0x70013aa740, another sqrtf pose channel | I |
| 0x70013ab110 | large channel: blends via f_70013f0a80 and f_7001347fbc | I |
| 0x70013ab750 | pose channel applying f_70013ef4a4 after the usual guard | I |
| 0x70013abcb0 | largest channel: sqrtf plus f_70013eea6c quaternion blend | I |
| 0x70013ac27c | drives four channels after a virtual dispatch | I |
| 0x70013ac324 | drives the other four pose channels after virtual dispatch | I |
| 0x70013ac3e0 | copies the pose block with memcpy, size x8 times four | C |
| 0x70013ac5a4 | wrapper calling f_70013ac5d0 with an extra argument 1 | I |
| 0x70013ac5d0 | computes and writes a three-float result at x14 | I |
| 0x70013ac8e0 | returns early when LD16[x1+0x40] is zero, else quaternion math | I |
| 0x70013aca20 | second quaternion blend gated by the +0x40 count | I |
| 0x70013accc0 | virtual dispatch then f_70012ef228 on the state at -0x48 | I |
| 0x70013acd80 | virtual dispatch then f_70012ef228, returns a float pair | I |
| 0x70013ace20 | calls the virtual method on +0x10 then f_70012ef444 | I |
| 0x70013acf20 | common pose commit: memcpy plus f_70012f0fa0 and f_70013ed70c | I |
| 0x70013ad1dc | releases the reference at +0xc4008 and clears its flag | I |
| 0x70013ad280 | lazy init: aligns the stack and calls f_70013ad640 | I |
| 0x70013ad3d4 | bump-allocates a 0x10-byte record tagged 0x19 | I |
| 0x70013ad46c | reads the counter at +0xa4 under the +0xc4008 lock | I |
| 0x70013ad4cc | guarded query of the queue at +0xc4008 | I |
| 0x70013ad5a0 | appends a record to the queue at +0xc4018 | I |
| 0x70013ad5e8 | bump-allocates a 0x30-byte record tagged 0x15 | I |
| 0x70013ad640 | zeroes the first 0x70 bytes of the object in 16-byte pairs | I |
| 0x70013ad668 | rewinds the write cursor at +0x20 by +0x2c | I |
| 0x70013ad67c | copies a record with stride +0x2c and advances the cursor | C |
| 0x70013ad6a0 | copies fields from x1 into +0x28 through +0x40 | I |
| 0x70013ad6c8 | stores the pointer at x1+0x8 into +0x58 | I |
| 0x70013ad6d4 | stores a pointer at +0x48 and a count at +0x50 | I |
| 0x70013ad6e8 | points the cursor at +0x20 to +0x80 and sets the end | I |
| 0x70013ad704 | copies +0x2c bytes from x1+0x8, advancing the cursor | C |
| 0x70013ad720 | copies a record at negative stride from the +0x20 cursor | C |
| 0x70013ad740 | zero-fills the count(+0x28) records of 0x20 bytes | I |
| 0x70013ad778 | inserts a variable-length record: header then payload | I |
| 0x70013ad7c4 | inserts a record whose payload comes from x1+0x8 | I |
| 0x70013ad810 | walks the count(+0x28) records of 0x40 bytes and updates each | I |
| 0x70013add8c | copies count times 0x40 bytes from +0x60 to x1+0x8 | C |
| 0x70013adda4 | indexes the 0x40-byte record at +0x60 by id, uses sqrtf | I |
| 0x70013ae0ec | fills the record at +0x60+(id<<6), sets +0x30 and +0x38 | I |
| 0x70013ae1a0 | allocates 0x20 bytes per entry at +0x10 for count +0x50 | I |
| 0x70013ae320 | copies 0x20 bytes from +0x70 to x1+0x8 | I |
| 0x70013ae33c | copies the count(+0x50) times 16 bytes from +0x68 | C |
| 0x70013ae360 | iterates (count and ~1) records of 0x70 bytes at +0x60 | I |
| 0x70013ae410 | compares two record arrays based at +0x60 and +0x30 | I |
| 0x70013ae560 | largest record routine: rebuilds via f_70013af580 with sqrtf | I |
| 0x70013aec70 | computes the record address from stride and writes 5 at +0x0 | I |
| 0x70013aed10 | zeroes the run of records between the two byte indices | I |
| 0x70013aed70 | converts the record table to angles with acosf then sinf | C |
| 0x70013aef40 | dispatches on a byte table entry at +0xb54, stores result at x2+0xc | I |
| 0x70013af120 | reads count +0x28, advances pointer +0x10 by count<<6, stores +0x60 | I |
| 0x70013af338 | multiplies two float pairs from x1 and x0, stores at +0x28 | I |
| 0x70013af580 | reads count +0x28 and pointer x1+0x8, calls f_70003cc314 | I |
| 0x70013af750 | initialises fields +0x0/+0x10/+0x18 then walks a list of x1 elements | I |
| 0x70013afb14 | clears bit 6 of +0x10, adds x1 to counter at +0x28 | I |
| 0x70013afbec | copies flag byte and short fields to x1, tails f_70013af7fc | I |
| 0x70013afc50 | compares x4 qwords of x0 and x1, returns 1 if equal | I |
| 0x70013afcd0 | xors x3 qwords of x0 into x1, writes to x2 | I |
| 0x70013afd20 | unpacks nibble-encoded bytes into output, stores length at x3 | I |
| 0x70013afec0 | memsets x3>>4*16 bytes to zero then adds base and length | I |
| 0x70013aff78 | tests flag at x1, selects x2 or 0, calls f_7001346e24 | I |
| 0x70013b00dc | subtracts two vec4s and stores result at +0x10 and +0x18 | I |
| 0x70013b0170 | tests low nibble of x1, then calls f_70013b81f4 and f_70013b0410 | I |
| 0x70013b0410 | clears +0x1c10 and runs 3346-op update loop calling f_70013b82a0 | I |
| 0x70013b3270 | fills 0x30-stride slots up to +0x840 then sets +0xcd8 to 1.0 | I |
| 0x70013b3360 | guards null and alignment, stores index+1 at x1+0x0 | I |
| 0x70013b33e0 | transforms vec3 by stored matrix rows, stores at +0x1c18 | I |
| 0x70013b3580 | calls f_70013b9660 and returns 1 | I |
| 0x70013b35b0 | tests flag bit 0 of +0xcc4, builds pose down to f_70013d0b70 | I |
| 0x70013b36a0 | tests bits 3/4/18 of +0xcc4 and runs pose sub-passes | I |
| 0x70013b3910 | tests bits 9/11/12 of +0xcc4 then tails f_70013d436c | I |
| 0x70013b39e0 | clears +0xcc0 and dispatches pose passes on +0xcc6 bits | I |
| 0x70013b3c00 | tests bit 5 of +0xcc6 then tails f_70013cc6a0 | I |
| 0x70013b3e00 | transforms vec3 using 0x30-stride matrix at index x1 | I |
| 0x70013b3fa0 | scales basis rows of 0x30-stride entry by -0.5 into x2 | I |
| 0x70013b40e0 | clamps float to 0..1 and stores at +0x840+16*index | I |
| 0x70013b4100 | clamps float to 0..1 and stores at +0x844+16*index | I |
| 0x70013b4120 | clamps float to 0..1 storing at +0x848, plus matching getter | I |
| 0x70013b4170 | resolves pool pointers at +0x1c00/+0x1c08 then tails f_70013cde90 | I |
| 0x70013b4270 | resolves pool pointers then tails f_70013ce170 | I |
| 0x70013b43a0 | checks count at x2+0, then runs f_70013b4170 and f_70013bf8e0 | I |
| 0x70013b4820 | compares mode at x2+0 with 1, runs f_70013bf470 pass | I |
| 0x70013b4c30 | clamps float to 0..1 and stores at +0x84c+16*index | I |
| 0x70013b4c60 | counts 2-bit fields, returns 0x1ee0 plus 0xf0*count | I |
| 0x70013b4cd0 | counts set bits over 0x2b0 bytes, returns packed count | I |
| 0x70013b4d30 | returns the constant size 0xce0 | I |
| 0x70013b4d40 | initialises block at +0x15f0 with base-relative pointers and zeros | I |
| 0x70013b4f50 | resolves 0xb0-stride entry at +0x15f0 and stores field at +0xa0 | I |
| 0x70013b53c8 | main 2228-op pose update over 0xb0 entries via three helpers | I |
| 0x70013b7470 | indexes 0x178-stride entry by x4 and updates its fields | I |
| 0x70013b77dc | copies pool entry fields into +0x90 and +0x80 | I |
| 0x70013b7b9c | picks 9 or 12 by flag, stores -1 or x9 at +0x528 | I |
| 0x70013b81f4 | initialises sub-blocks with f_70013b92d0 three times then memsets | I |
| 0x70013b82a0 | sets +0x1c00=0x10 and runs f_70013b8374 then f_70013b53c8 | I |
| 0x70013b8374 | initialises 0x1c00 pool, writes 0x2a/0x2b at +0x1b80 | I |
| 0x70013b92d0 | initialises four 0xb0-stride blocks and stores at +0x544 | I |
| 0x70013b939c | copies struct via f_70013c09d0, then f_70013c36bc | I |
| 0x70013b9660 | large 3338-op pose solver using sinf and cosf | C |
| 0x70013bc900 | evaluates rotation from angle x3 through f_70013c0c50 | I |
| 0x70013bcc3c | resets transform fields +0x70 to +0xa8 | I |
| 0x70013bcc78 | resolves 0xb0 and 0x60-stride entries then tails f_70013bcca0 | I |
| 0x70013bcca0 | interpolates 0x60-stride matrix entry with weight 1.0 | I |
| 0x70013bcefc | resolves entry pointers then tails f_70013bcf30 | I |
| 0x70013bcf30 | applies scaling to 0x60-stride transform taken from x3 | I |
| 0x70013bd1b0 | negates float into +0x48 of the resolved 0x60-stride entry | I |
| 0x70013bd398 | negates product of two entry floats, stores at +0x10/+0x18 | I |
| 0x70013bd564 | stores negated 4 and 1 into entry +0x40/+0x48 | I |
| 0x70013bd61c | guards index then stores -0.0 and 5 at +0x48 | I |
| 0x70013bd858 | divides two floats and stores the quotient at +0x58 | I |
| 0x70013bdad4 | guards index match then stores float pair at +0x10/+0x18 | I |
| 0x70013bdcf4 | stores 3 and -2 pair at +0x10/+0x18 of the entry | I |
| 0x70013bddb0 | computes entry pointer from +0x98 then calls f_70013c15c8 | I |
| 0x70013bde50 | compares +0x90 with 1 then blends eight transforms | I |
| 0x70013be480 | large 420-op matrix blend over 0x60-stride entries | I |
| 0x70013bead8 | checks counter at +0x70 then evaluates pose components | I |
| 0x70013becd0 | ORs f_70013bead8 result with the x4 flag, tails f_70013bed90 | I |
| 0x70013bed90 | computes zero-centred transform from 0xb0 and 0x60 entries | I |
| 0x70013bf02c | copies transform fields then tails f_70013bcca0 | I |
| 0x70013bf07c | snapshots transform fields, zeroes +0x30/+0x3c, tails f_70013bf0c0 | I |
| 0x70013bf0c0 | composes a transform from two vec4 pairs | I |
| 0x70013bf214 | restores transform fields then tails f_70013bcf30 | I |
| 0x70013bf270 | tests a bitmask for the index then tails f_70013bf2d0 | I |
| 0x70013bf2d0 | composes the indexed entry transform into the output | I |
| 0x70013bf470 | compares +0x90 with 1 then runs f_70013bde50 | I |
| 0x70013bf8e0 | wrapper that runs the f_70013be480 matrix blend | I |
| 0x70013bfdd0 | guards +0x90 >= 1 then runs f_70013becd0 | I |
| 0x70013bfe54 | copies vec4 then applies mode bits from +0x18 | I |
| 0x70013bfef8 | builds rotation from angle with sinf/cosf, mode 0xc branch | C |

</details>
<details>
<summary>0x70013c0000 – 0x70013fffff · 434 functions</summary>

| Address | Role | Tag |
|---|---|---|
| 0x70013c0310 | extracts Euler angles from a matrix using atan2f and asinf | C |
| 0x70013c09a0 | zero-initialises the 0x60-byte transform structure | I |
| 0x70013c09d0 | copies eight floats from x1 into x0 fields | I |
| 0x70013c0a9c | tests four floats for zero, writes zero components | I |
| 0x70013c0b0c | tests vec4 components and zeroes +0x18/+0x1c | I |
| 0x70013c0c50 | builds a rotation from an angle using sinf and cosf | C |
| 0x70013c10b0 | calls f_70013bfef8 on +0x50 and applies +0x6c flags | I |
| 0x70013c125c | copies vec4 to stack then calls f_70013c0310 at +0x50 | I |
| 0x70013c13d0 | projects vec3 by multiplying and dividing, stores +0x50/+0x58 | I |
| 0x70013c15c8 | multiplies two vec2 pairs into +0x20/+0x28 | I |
| 0x70013c17bc | initialises transform fields with 1.0 pairs and zeros | I |
| 0x70013c1824 | copies 0x30-stride entry selected by +0xc0 into x0 | I |
| 0x70013c1970 | copies entry at x2+0xb00 indexed by +0x118 into +0x78 | I |
| 0x70013c1aa8 | stores +0x78 fields back into the indexed 0x30 entry | I |
| 0x70013c1be0 | adds two vec2s scaled by a factor into +0x30/+0x38 | I |
| 0x70013c1dd0 | multiplies vec2 by transform and negates into +0x40/+0x48 | I |
| 0x70013c1efc | copies about 0xa0 bytes of floats from x1 to x0 | I |
| 0x70013c2000 | copies indexed 0x30 entry into +0x1f8 to +0x204 | I |
| 0x70013c23c0 | fills 0x30-stride slots with vec2 pairs from x2 | I |
| 0x70013c24e0 | fills eight 0x30-stride slots at +0x14 from x1 | I |
| 0x70013c25a0 | returns x0 plus 0x2c0 | I |
| 0x70013c25b0 | computes lengths between 0x60-stride entries using sqrtf | C |
| 0x70013c2a90 | computes joint angle with acosf then rotates via sinf/cosf | C |
| 0x70013c32cc | divides by table value at +0x840+(idx<<4), guards +0x4e0 | I |
| 0x70013c3454 | runs f_70013c2a90 for the two indices at +0x508/+0x50c | I |
| 0x70013c36bc | derives 0 or 1 from two flags, stores +0x4d8/+0x4dc | I |
| 0x70013c391c | assembles a frame record through six copy helpers | I |
| 0x70013c3bd4 | copies 0x60-stride entry fields into x1 up to +0x26c | I |
| 0x70013c3f04 | copies counts and a table entry into x1+0xfc/+0x10c | I |
| 0x70013c40f0 | guards +0x534 then copies 0x30-stride entries via f_70013cb420 | I |
| 0x70013c4208 | compares +0x6b4/+0x6bc then copies transform via f_70013bcc78 | I |
| 0x70013c4824 | writes 0x2c bytes from x2 into a 0x60-stride slot | I |
| 0x70013c4b54 | second frame-record assembler built on six helpers | I |
| 0x70013c4e30 | per-bone frame builder, 1101 ops calling six helpers | I |
| 0x70013c6098 | builds a frame record and calls f_70013bd61c last | I |
| 0x70013c63f0 | converts Euler angles and copies transforms between entries | I |
| 0x70013c68dc | maps index through the +0x514 table then updates entry | I |
| 0x70013c6b2c | computes length with sqrtf then updates the 0x60-stride entry | C |
| 0x70013c6f40 | calls f_70013c63f0 then indexes the 0xa0-stride table | I |
| 0x70013c6ff8 | checks flag byte +0x114 then solves with sqrtf | C |
| 0x70013c759c | evaluates six sub-transforms into one record | I |
| 0x70013c77e0 | computes dot products of vec pairs, stores +0x60/+0x68 | I |
| 0x70013c7ae0 | computes a multi-joint pose record through six helpers | I |
| 0x70013c8010 | computes a pose record with a five-way blend | I |
| 0x70013c82ec | computes squared length of a vec3, stores at +0x284 | I |
| 0x70013c84f8 | dot products of +0x40/+0x48 fields, stores at +0x280 | I |
| 0x70013c8980 | updates an entry then tails f_70013bcefc | I |
| 0x70013c8d5c | computes vec3 length with sqrtf against x1+0x220 | C |
| 0x70013c8fe0 | maps index through +0x514 and computes length with sqrtf | C |
| 0x70013c9274 | evaluates a joint angle with acosf, sinf and cosf | C |
| 0x70013c9764 | computes an angle via asinf and powf | C |
| 0x70013c995c | computes pose angles with acosf/sinf/cosf from +0x240 | C |
| 0x70013ca0e8 | large angle solver, 678 ops, using acosf and sinf | C |
| 0x70013caba8 | normalises direction from +0x1e0 with sqrtf and -0.9375 | C |
| 0x70013caf98 | normalises direction from +0x120 with sqrtf and -0.9375 | C |
| 0x70013cb388 | initialises record with 1.0 pairs and zeroed blocks | I |
| 0x70013cb420 | returns x0 plus 0xb38 | I |
| 0x70013cb430 | resolves +0x15f0 and +0x1c00 entries and copies a field | I |
| 0x70013cb50c | updates the +0x15f0 record through four transform helpers | I |
| 0x70013cb79c | indexes the +0x15f0 record by counter at +0x1600 | I |
| 0x70013cb800 | computes an angle with acosf then tails f_70013bd564 | C |
| 0x70013cbcb0 | applies a 1e-6 epsilon with acosf, tails f_70013bd564 | C |
| 0x70013cc008 | zeroes two transform blocks then calls f_70013cc4c8 | I |
| 0x70013cc4c8 | computes an indexed vec3 in the +0x15f0 record | I |
| 0x70013cc6a0 | loops f_70013cc008 over the x21 sub-blocks | I |
| 0x70013cc714 | calls f_70013cc008 for two sub-blocks | I |
| 0x70013cc798 | calls f_70013cc008 with the index from +0xe8 | I |
| 0x70013cc810 | branches on flag, scales by plus/minus 1.0, calls f_70013cc008 | I |
| 0x70013ccbe0 | builds a transform chain from the +0x1ed8 offset | I |
| 0x70013cd6c0 | loops f_70013c25a0 over 0x30-stride slots starting at +0x1c | I |
| 0x70013cd810 | updates the +0x15f0 records through three helpers | I |
| 0x70013cdad0 | large record update calling six helpers at +0x15f0 | I |
| 0x70013cde90 | resolves 0x40-stride pool entry and divides into x3+0x8 | I |
| 0x70013ce170 | resolves pool entry and scales into x3+0x0/+0x8 | I |
| 0x70013ce37c | resolves a pool record and composes two transforms | I |
| 0x70013ce60c | indexes by counter +0x1600 and stores entry via f_70013bdad4 | I |
| 0x70013ce854 | resolves a 0xb0-stride record then calls f_70013ce60c | I |
| 0x70013ce968 | updates the +0x15f0 record through three transform helpers | I |
| 0x70013cebb0 | large record builder using sqrtf and six helpers | C |
| 0x70013cf5c4 | scales two vec2 products by 0x3c230000 into +0x8 | I |
| 0x70013cf7d4 | pose record assembler calling six helpers | I |
| 0x70013cfe64 | tests two x4 floats positive then calls f_70013ce968 | I |
| 0x70013d0494 | indexes a bit table from +0x164 then tails f_70013d48dc | I |
| 0x70013d0594 | copies a record then runs five transform helpers | I |
| 0x70013d09a0 | computes length with sqrtf from +0x930/+0x938 | C |
| 0x70013d0b70 | largest builder, 2738 ops calling seven helpers | I |
| 0x70013d3730 | selects mode 0x12/0x13 and converts two angles | I |
| 0x70013d3b10 | indexes 0x178-stride entry by +0x544 and runs five helpers | I |
| 0x70013d3d6c | builds a 0x178-stride record through six helpers | I |
| 0x70013d436c | resolves entry flags then tails f_70013d0494 | I |
| 0x70013d43c4 | computes vec2 difference products, stores at +0x40/+0x48 | I |
| 0x70013d45d0 | computes vec2 difference products, stores at +0x70/+0x78 | I |
| 0x70013d48dc | dispatches three joint sub-solvers for joint x6 | I |
| 0x70013d496c | checks joint code >= 2 then solves with sqrtf | C |
| 0x70013d4df8 | solves joint angles through six helpers | I |
| 0x70013d53cc | big joint solver, 1340 ops, using sqrtf | C |
| 0x70013d69b4 | computes an angle via acosf and sqrtf for the joint entry | C |
| 0x70013d6db8 | solves joint rotation with acosf, sinf and cosf | C |
| 0x70013d7428 | computes an angle with acosf/sinf/cosf, stores at +0x8 | C |
| 0x70013d7980 | dispatches on x3 value 0, 1 or 2 to two solvers | I |
| 0x70013d7a1c | compares two floats and zeroes a vec3 at +0x34 | I |
| 0x70013d7a90 | runs the two IK sub-solvers f_70013d8204 and f_70013d9eec | I |
| 0x70013d8090 | checks the +0x13c sign then calls f_70013db7d4 | I |
| 0x70013d8204 | huge IK chain solver, 1843 ops, calls f_70013dadc0 | I |
| 0x70013d9eec | IK solver with sqrtf calling f_70013dadc0 | C |
| 0x70013dadc0 | computes vec3 difference and products into +0x30/+0x38 | I |
| 0x70013daf70 | resolves joint entry from +0x15f8 and normalises with sqrtf | C |
| 0x70013db128 | uses the +0x16c index and 0.5 weight then f_70013daf70 | I |
| 0x70013db320 | wraps f_70013db128 with saved registers | I |
| 0x70013db7d4 | selects 0xb or 0xe from +0x10c, stores at +0x8 | I |
| 0x70013dbd20 | solves with asinf, sinf and cosf plus sqrtf | C |
| 0x70013dc6f4 | selects offset 0x48 or 0x4c from a flag, indexes pool | I |
| 0x70013dc7f8 | pose solver using six helpers and sqrtf | C |
| 0x70013dd208 | guards +0x4bc nonzero then builds the record | I |
| 0x70013dd304 | builds a record then runs the final f_70013dd770 solver | I |
| 0x70013dd770 | final-stage solver, 620 ops, with sqrtf | C |
| 0x70013de190 | accumulates the +0x15f0 entry selected by counter +0x1604 | I |
| 0x70013de2c0 | indexes a 0x40-stride pool entry then returns counter+3 | I |
| 0x70013de420 | computes a joint transform with sqrtf then tails f_70013bcefc | C |
| 0x70013de810 | calls f_70013de8f0 and returns its result | I |
| 0x70013de840 | bounds-checks index against 0xcf and returns a table value | I |
| 0x70013de870 | indexes dword table at +0x4f0 by id x1 below 0xcf | I |
| 0x70013de8e0 | returns constant 0x790 | I |
| 0x70013de8f0 | loops copying dwords from +0x2d4c into array at x0+0x4 | I |
| 0x70013de940 | strcmp name match then tests flags at +0x0 and +0x38 | I |
| 0x70013df4e0 | saves x1 on stack and calls f_70013deb60 | I |
| 0x70013e0240 | checks bytes left versus limit, tails f_70013df510 when full | I |
| 0x70013e0a80 | strncpy 0x20 bytes then compares counter at +0x5f8 with 1 | I |
| 0x70013e0b40 | strcmp scan of table at +0x898 then tails f_70013e1930 | I |
| 0x70013e0dc0 | allocates 0x48-byte node and stores type 5 | I |
| 0x70013e0e80 | allocates 0x48-byte node, type 0, attaches text | I |
| 0x70013e0f60 | allocates 0x48-byte node holding x1 as value | I |
| 0x70013e1020 | allocates 0x48-byte node and stores type 2 | I |
| 0x70013e1100 | allocates 0x48-byte node and stores type 3 | I |
| 0x70013e11c0 | allocates 0x48-byte node then appends text via f_7001c203e0 | I |
| 0x70013e1380 | returns constant 2 | I |
| 0x70013e1390 | validates args, strcmp-matches and adds a node | I |
| 0x70013e1660 | walks list through +0x8 and +0x20 comparing node with x1 | I |
| 0x70013e16b0 | duplicates a string with strlen, alloc and strcpy | C |
| 0x70013e16f0 | formats text with vsnprintf into 0x100 buffer then duplicates it | C |
| 0x70013e17c0 | returns allocator handle kept at tpidr+0x40 | I |
| 0x70013e17f0 | links node x8 into a three-pointer list, returns 0 | I |
| 0x70013e1850 | tail-dispatches through function pointer at TLS +0x40 | I |
| 0x70013e1890 | calloc: multiplies sizes, allocates via TLS, then memsets | I |
| 0x70013e18f0 | two dispatches through TLS pointers +0x8 and +0x10 | I |
| 0x70013e1970 | huge routine: memcpy/memset then bit-reversed byte packing | I |
| 0x70013e2ea0 | wrapper calling f_70013e1970 with x5 set to 1 | I |
| 0x70013e2ef0 | very large routine over 0x4000-offset state, memcpy/memset | I |
| 0x70013e5f50 | memmove block routine on +0xbf8 arrays, returns 0 or -1 | I |
| 0x70013e6270 | memmove block routine using +0xf38 offsets, returns 0 or -1 | I |
| 0x70013e65d0 | block copy and move of x4+x5 bytes, returns 0 or -1 | I |
| 0x70013e6a30 | initialises 0x20-byte begin/end descriptor, returns 1 | I |
| 0x70013e6a50 | large buffer routine driven by pointer at +0x18 | I |
| 0x70013e6fb0 | memmove routine with x1-x4 offset, returns 0 or -1 | I |
| 0x70013e72e0 | builds 64-bit multiplier constants then tails f_70013e7750 | I |
| 0x70013e7440 | fills 0x40-byte state with constants derived from base x1 | I |
| 0x70013e74a0 | advances byte counter at +0x0 by x2 and copies data | I |
| 0x70013e7660 | rotates state halves then tails f_70013e7750 | I |
| 0x70013e7750 | table-driven mixing loop returning a 32-bit hash | I |
| 0x70013e7ba0 | hash entry choosing path by length x1, above 0x10 or 9 | I |
| 0x70013e7f40 | hashes 1..0x400 bytes reading four 128-bit tables | I |
| 0x70013e8350 | length-dispatched hash calling f_70013e8760 | I |
| 0x70013e8760 | updates three counters at +0x880 by x2 and mixes | I |
| 0x70013e8fb0 | accumulates hash over two ranges with rotate-xor mixing | I |
| 0x70013e91ac | unpacks 10-bit and 8-bit fields, tests 0x8f and 0x71 | I |
| 0x70013e91e4 | repacks x0 bits into the 0x1fffe000 field of a new word | I |
| 0x70013e9204 | copies three 12-byte records from x1 into x0 | I |
| 0x70013e9240 | dot products then writes indices 21/1/2/3 to record | I |
| 0x70013e963c | computes vector length and sign flag, returns 0 or 1 | I |
| 0x70013e9720 | normalises a 3-vector and stores scaled components | I |
| 0x70013e9a1c | builds vector record via f_70013eafc8 then copies it back | I |
| 0x70013e9a78 | copies eight floats from x1 into x0 fields | I |
| 0x70013e9ac4 | computes cross product of x1 and x2 vectors | I |
| 0x70013e9c64 | copies 0x20 bytes then adds float into +0x2c | I |
| 0x70013e9d54 | builds transform from fields +0x18 and +0x20, stores +0x28 | I |
| 0x70013ea07c | scales nine floats of x0 by a scalar register in place | I |
| 0x70013ea0dc | interpolates two 3-vectors using -1 and 1 constants | I |
| 0x70013ea228 | copies floats from x1 then 12 bytes from x2 | I |
| 0x70013ea2d0 | packs fields +0x0/+0x8/+0x28 then calls f_70013f19b0 | I |
| 0x70013ea7ac | initialises 0x38-byte record with identity constants | I |
| 0x70013ea8bc | interpolates 3-vectors with -1 and 1 into fields past +0x20 | I |
| 0x70013ea9fc | quaternion helper calling f_70013ee578 then f_70013eea6c | I |
| 0x70013eae8c | computes two 3-vector lengths with sqrt | I |
| 0x70013eaef0 | rearranges and negates quaternion fields in place | I |
| 0x70013eafc8 | builds 0x40-byte record from x1 floats and zeroes fields | I |
| 0x70013eb074 | interpolates 3-vectors then loops with stride 0x40 | I |
| 0x70013eb484 | computes sinf/cosf weights then fma-blends orientation values | I |
| 0x70013eb854 | builds rotation from sinf/cosf of angle at x1+0 | I |
| 0x70013eb994 | converts a direction to yaw and pitch using atan2f, asinf | I |
| 0x70013eb9ec | selects axis from byte 0x7a/0x79/0x78, calls asinf | I |
| 0x70013ebc04 | computes cos and sin pair into x19+0x0 and +0x3c | I |
| 0x70013ebc74 | builds 0x40-byte rotation record from x1 vectors | I |
| 0x70013ebd48 | writes x0 columns as rows into x1, sets 0/1/2 | I |
| 0x70013ebdac | multiplies 3x3 matrix rows by vector, stores +0x28 | I |
| 0x70013ebe5c | rotation build with angle constant 0x3c8e and sinf/cosf | I |
| 0x70013ec01c | repeat of the rotation build for a printf-style caller | I |
| 0x70013ec1dc | calls f_70013e9ac4 then zeroes fields and stores +0x3c | I |
| 0x70013ec250 | rotation with cosf/sinf writing fields +0x8/+0x10/+0x20 | I |
| 0x70013ec458 | cos and sin pair into x19+0x18 and +0x3c | I |
| 0x70013ec4c4 | negated cos and sin pair, zeroes the 0x18 block | I |
| 0x70013ec52c | rotation using sinf/cosf then tails f_7000574c40 | I |
| 0x70013ec754 | dot products over x0 fields then calls f_70013ee578 | I |
| 0x70013ec848 | fills 0x40-byte record from two 3-vectors and 1.0 | I |
| 0x70013ec974 | multiplies quaternion x0 by x1 in place | I |
| 0x70013ecab8 | transforms vector by matrix rows at +0x30 and +0x38 | I |
| 0x70013ecb50 | writes x0 columns as three rows into x1, sets +0x38 | I |
| 0x70013ecc10 | tolerance compare of two 3-vectors, returns 0 or 1 | I |
| 0x70013ecd60 | point-in-bounds test writing result to x5, returns 1 | I |
| 0x70013ed028 | bounds test via f_70013ecd60, returns 0 or 1 | I |
| 0x70013ed28c | closest-point distance between two segments, writes x4+4 | I |
| 0x70013ed340 | 2D box overlap test returning a bool | I |
| 0x70013ed408 | segment intersection maths with sqrtf, returns bool | I |
| 0x70013ed5fc | normalises x1 with sqrtf, returns 0 when zero length | I |
| 0x70013ed70c | fills 0x40-byte record at x1, scaling fields by 2.0 | I |
| 0x70013ed7c4 | distance from x1 to plane at x0+0x30 using sqrt | I |
| 0x70013ed8e4 | squared-distance variant subtracting the result into v8 | I |
| 0x70013eda54 | subtracts two vectors then calls f_70013f0364 | I |
| 0x70013edb9c | radial containment test using radius field +0xc | I |
| 0x70013edc2c | derives a frame from fields +0x20 through +0x2c | I |
| 0x70013edd80 | builds an output record with sinf/cosf, 353 ops | I |
| 0x70013ee310 | blends x1/x2 by weight at x2+0x28, calls f_70013edd80 | I |
| 0x70013ee514 | multiplies two 3-vectors element-wise into x8 | I |
| 0x70013ee578 | normalises with sqrtf and clamps to 1.0/0.25/-0.5 | I |
| 0x70013ee808 | copies x1 fields to stack record, calls f_70013ee578 | I |
| 0x70013ee870 | scales four floats by 1e-5 and stores them back | I |
| 0x70013ee8e0 | orientation to angles using asinf then atan2f | I |
| 0x70013ee99c | half-angle cos and sin then sets +0x8 of x20 | I |
| 0x70013eea6c | axis-angle from acosf and sinf, stores +0xc=3 | I |
| 0x70013eeb80 | normalises 3-vector by reciprocal dot product | I |
| 0x70013eebbc | sin and cos of half angle written into x20 | I |
| 0x70013eec28 | angle between vectors via f_70013f04d8 then sinf/cosf | I |
| 0x70013eed50 | quaternion angle: sqrt then acosf, reads +0x1c | I |
| 0x70013eedfc | dot products of two 4-float vectors, stores +0xc | I |
| 0x70013eee90 | slerp entry calling f_70013ef1c0 and acosf, tails sinf | I |
| 0x70013ef1c0 | slerp inner: acosf angle then sinf/cosf weights | I |
| 0x70013ef4a4 | combines x1, x2, x3 and 1.0 into x0 | I |
| 0x70013ef75c | limit or curve computation using powf, acosf and sinf | I |
| 0x70013efdb4 | angle via dot product and acosf, zeroes +0x18 | I |
| 0x70013efe2c | copies two 12-byte vectors from x1 and x2, zeroes +0x18 | I |
| 0x70013efe54 | dot of x2 with vector at +0xc, returns bool | I |
| 0x70013efec8 | subtracts x1 from x2, blends with x3, writes at x6 | I |
| 0x70013efff0 | selects +0x0 or +0x4 float by index x2 | I |
| 0x70013f0038 | adds 2D vector x1 into x0 in place | I |
| 0x70013f0058 | subtracts 2D vector x1 from x0 in place | I |
| 0x70013f0078 | scales 2D vector at x0 by scalar v0 | I |
| 0x70013f0090 | divides 2D vector at x0 by scalar v0 | I |
| 0x70013f00ac | 2D vector length via multiply, fma and sqrt | I |
| 0x70013f00c0 | squared length of 2D vector at x0 | I |
| 0x70013f00d0 | normalises 2D vector in place with 1/sqrt | I |
| 0x70013f0100 | scales 2D vector x0 by v0, result into x8 | I |
| 0x70013f0118 | cos and sin pair stored to x19+0x0 | I |
| 0x70013f0170 | negates both components at x0 in place | I |
| 0x70013f0190 | adds 2D vectors x0 and x1 into x8 | I |
| 0x70013f01b0 | scales 2D vector x0 into x8 by v0 | I |
| 0x70013f01d0 | divides 2D vector x0 by v0 into x8 | I |
| 0x70013f01f0 | 2D vector equality test returning 0 or 1 | I |
| 0x70013f020c | rotates vector at x19 using cosf and sinf | I |
| 0x70013f0260 | rotates 2D vector at x19 by an angle with cosf/sinf | I |
| 0x70013f02b4 | second rotation variant applying cosf/sinf to x19 | I |
| 0x70013f0308 | cos and sin rotation storing +0x8 of x19 | I |
| 0x70013f0364 | transforms vector x0 by 3x3 rows at x1 | I |
| 0x70013f03a0 | dot products of x0 and x1 into +0x0 and +0x8 | I |
| 0x70013f03e0 | swaps 12-byte vector contents of x0 and x1 | I |
| 0x70013f040c | applies matrix at x1 to produce three output floats | I |
| 0x70013f0458 | applies matrix at x1 including row +0x18 | I |
| 0x70013f04a8 | adds x1 scaled by v0 into x0's three floats | I |
| 0x70013f04d8 | angle between vectors: dot, clamp, tail acosf | I |
| 0x70013f0574 | clamped acosf angle variant, tails acosf | I |
| 0x70013f060c | transforms x1 by matrix rows at x2+0x0 and +0x20 | I |
| 0x70013f0684 | interval overlap test over x2, x3, x4, returns bool | I |
| 0x70013f0870 | blends with constants 5.0, 4.0 and 3.0 into x0 | I |
| 0x70013f09a4 | cubic evaluation with constants 3, 2 and 1 | I |
| 0x70013f0a80 | compares field +0x0 with -1e6, returns bool | I |
| 0x70013f0af8 | power and log curve over ratio x8, result to x19+0x8 | I |
| 0x70013f0dd8 | wraps angle using modf into x19 fields | I |
| 0x70013f0f2c | transforms x1 by matrix rows at x2, stores +0xc | I |
| 0x70013f0fc8 | copies two floats from x1 and writes 0/1 flags | I |
| 0x70013f0ff0 | copies 12-byte vector to stack then calls f_70013f1510 | I |
| 0x70013f1020 | copies 12-byte vector to stack then calls f_70013f15e0 | I |
| 0x70013f1050 | inverse lerp (a-b)/(c-b) clamped to zero | I |
| 0x70013f1090 | clamped two-sided inverse lerp between bounds | I |
| 0x70013f1130 | weighted lerp with early-out comparison of v0 and v3 | I |
| 0x70013f1200 | angle helper using sign test, sinf, cosf and atan2f | I |
| 0x70013f13b0 | subtracts two vectors then calls f_70013f0364 | I |
| 0x70013f1510 | clamps two floats and writes the selected value to x1 | I |
| 0x70013f15e0 | chooses a bounds record (0, 1, 2) into x1 | I |
| 0x70013f16e0 | atan2f of the 2D difference between two vectors | I |
| 0x70013f1700 | copies 0x20-byte state to stack then calls f_70013f1790 | I |
| 0x70013f1790 | quaternion dot then acosf angle with clamping | I |
| 0x70013f1950 | builds stack quaternion via f_70013e9a1c, calls f_70013f1790 | I |
| 0x70013f1990 | zeroes 0x20 bytes and writes x9 into three dwords | I |
| 0x70013f19b0 | initialises 0x40-byte record with x9 at four offsets | I |
| 0x70013f19dc | calls f_7001442f9c with 8, stores state at +0xbc | I |
| 0x70013f1a10 | reads four runtime values into +0xb6 and +0x9c | I |
| 0x70013f1ae0 | calls f_7001442f44, stores x3 at +0xbc, tails setup | I |
| 0x70013f1b0c | checks flag bit 0 at +0x10 then calls f_7001385acc | I |
| 0x70013f1ca4 | tests flag bit and type 4, calls f_7001368060 | I |
| 0x70013f1d50 | same flag and type-4 test variant, calls f_7001368060 | I |
| 0x70013f1e18 | bitmask test on state value minus 5, below 0x40 | I |
| 0x70013f1e40 | calls f_700144ed04 and returns its first pointer field | I |
| 0x70013f1e60 | calls operator new and prepares a 0x49-byte copy | I |
| 0x70013f2118 | vtable slot 1 destructor calling f_70013f2020 then free | I |
| 0x70013f2140 | walks list at +0x18 with float step, calls f_70013f1a10 | I |
| 0x70013f2478 | forwards six arguments to f_70013f25a0 after f_70018c16b0 | I |
| 0x70013f2524 | reorders six arguments then calls f_70013f25a0 | I |
| 0x70013f25a0 | large routine calling f_700144ed04 and f_7001443d24 in a loop | I |
| 0x70013f2a58 | state machine on x1 up to 0xb calling five helpers | I |
| 0x70013f2cf0 | vtable slot 1 destructor resetting +0x0 and freeing | I |
| 0x70013f2ed0 | vtable slot 5: mul-xor over list elements at +0x18 | I |
| 0x70013f3134 | vtable slot 1 destructor freeing the member at +0x18 | I |
| 0x70013f3190 | grows a vector: allocates, copies elements, frees old | C |
| 0x70013f3440 | operator new[] of 0x280 and fills record header fields | I |
| 0x70013f36ac | tails f_70013872d4 on member +0x20 with constants | I |
| 0x70013f36d0 | releases member +0x20 then clears the field | I |
| 0x70013f3700 | walks count at +0x0 over array +0x8, resets +0x38 | I |
| 0x70013f3a50 | selects codes 0x16 or 0x1a from flag, writes x1+4 | I |
| 0x70013f3d40 | large pose builder: operator new[] plus five skeletal helpers | I |
| 0x70013f4ee0 | compares keys at +0x0 of two arrays, stores a record | I |
| 0x70013f5010 | walks five-dword records selecting codes 0x12/0x15/0x16 | I |
| 0x70013f5090 | large routine calling f_700187966c on a 0x610-offset buffer | I |
| 0x70013f59ec | reads limb data at +0x20, calls f_700135359c and f_70013f1700 | I |
| 0x70013f5bb0 | resets interval fields at +0x0, +0x4 and +0x10 | I |
| 0x70013f5eb0 | loops until list at +0x20 drains, then clears +0x4d0 | I |
| 0x70013f5fd0 | initialises subsystem, clears flag byte and stores self pointer | I |
| 0x70013f6018 | clears pointer at +0x4d0 then runs long routine | I |
| 0x70013f6e68 | fills 0x28 bytes with 0 and 0x100000001 constants | I |
| 0x70013f6e84 | builds interval entries from argument and zeroes descriptors | I |
| 0x70013f71ec | returns whether field +0x300 equals 1, stores self at +0x4e0 | I |
| 0x70013f726c | increments counter at +0x8 capped at 0xd | I |
| 0x70013f7280 | reads +0x4e0 pointer and returns its first byte | I |
| 0x70013f7310 | stores argument bit at +0x4e0+0x2 | I |
| 0x70013f7330 | reads flag byte +0x4e0+0x3 as boolean | I |
| 0x70013f7360 | sets flag byte at +0x4e0+0x3 | I |
| 0x70013f7380 | reads flag byte +0x4e0+0x4 as boolean | I |
| 0x70013f73b0 | sets flag byte at +0x4e0+0x4 | I |
| 0x70013f73d0 | reads flag byte +0x4e0+0x5 as boolean | I |
| 0x70013f7400 | sets flag byte at +0x4e0+0x5 | I |
| 0x70013f7418 | constructs interval record and copies vector from +0x760 | I |
| 0x70013f7528 | initialises interval record then frees via f_700055a810 | I |
| 0x70013f75d8 | stores argument pointer at +0x4e8 | I |
| 0x70013f75f0 | remaps state code +0x258 and dispatches interval setter | I |
| 0x70013f7680 | remaps animation state id 0x21..0x25 to compact index | I |
| 0x70013f76b0 | tests whether argument value is at most 0xf | I |
| 0x70013f76c0 | tests whether argument value is at most 0xf | I |
| 0x70013f76d0 | tests whether argument minus 0xf is at most 3 | I |
| 0x70013f76e0 | calls f_7001442f44 and stores result at +0xbc | I |
| 0x70013f7708 | rebuilds state from tagged handle, writes +0xb6 | I |
| 0x70013f7a80 | branches on state code +0xbc values 0x11 and 0x23 | I |
| 0x70013f7b88 | looks up handle at +0xc in table +0xb38, returns float | I |
| 0x70013f7be0 | tests handle lookup in table +0xb38 is nonzero | I |
| 0x70013f7c38 | looks up tagged handle in table +0xb38 and compares | I |
| 0x70013f7cac | tests whether bit at +0xc4 matches argument bit | I |
| 0x70013f7cc0 | computes scaled float from tagged interval handle | I |
| 0x70013f7dac | tests whether object at +0xa0 has kind 0x12 | I |
| 0x70013f7dcc | combines state 0xe with table lookup equal to 7 | I |
| 0x70013f7e24 | matches interval handle against table and flag bits | I |
| 0x70013f8148 | tests lookup value in table +0x9e8 is at most 2 | I |
| 0x70013f8194 | tests interval id equals 0x4b6 | I |
| 0x70013f81b4 | tests interval id 0x2333 or 0x232b | I |
| 0x70013f81e0 | tests masked interval id 0x2332 or 0x232a | I |
| 0x70013f8210 | tests state code +0xbc against bit mask 0xc680 | I |
| 0x70013f82b8 | tests state code +0xbc against bit mask 0xc680 | I |
| 0x70013f8360 | tests interval id in 0x524-0x527 or 0x2d2 | I |
| 0x70013f8398 | tests interval id in range 0xeef-0xef2 | I |
| 0x70013f83c0 | tests masked interval ids with bit patterns and 0x2c0e | I |
| 0x70013f843c | tests interval id in range 0x80b-0x826 | I |
| 0x70013f846c | tests interval id 0x318-0x31d via shifted mask | I |
| 0x70013f849c | tests interval id in range 0x7bb-0x7bf | I |
| 0x70013f84d8 | tests interval id 0x811-0x824 via shifted mask | I |
| 0x70013f850c | tests interval id in range 0x81f-0x821 | I |
| 0x70013f8530 | tests interval id near 0x25 after adding tag bit | I |
| 0x70013f858c | tests interval id 0x484 or 0x211e | I |
| 0x70013f85b4 | checks signed 16-bit interval id against 0x1780 table | I |
| 0x70013f8750 | tests interval id in range 0xc8d-0xc90 | I |
| 0x70013f8778 | tests interval flags in table +0x808 against mask 0x47 | I |
| 0x70013f8878 | tests bit from state +0xbc against mask 0x7ffffffc0 | I |
| 0x70013f892c | tests interval id in range 0xf8e-0xf93 | I |
| 0x70013f898c | tests interval id 0x96e or 0x971 | I |
| 0x70013f89b4 | tests table lookup value equals 6 | I |
| 0x70013f89fc | tests state +0xbc equals 0xb and id at most 3 | I |
| 0x70013f8a38 | tests interval handle against ids 0x776 and variant | I |
| 0x70013f8ab4 | large interval validation calling six helpers | I |
| 0x70013f9014 | tests interval id equals 0x2b7 | I |
| 0x70013f9034 | tests table lookup value equals 0x28 | I |
| 0x70013f9080 | tests table lookup value equals 0 | I |
| 0x70013f90d4 | tests table lookup value equals 0x16 | I |
| 0x70013f912c | scales table lookup value into a float by multiply | I |
| 0x70013f9188 | checks table lookup entry and returns boolean | I |
| 0x70013f9244 | tests interval id 0x7bc or 0x7bd | I |
| 0x70013f92b0 | state 0x14 handler calling f_7001442e18 | I |
| 0x70013f93fc | state 0x1f handler calling f_700017d330 and f_700011e878 | I |
| 0x70013f96d0 | tests interval id equals 0x2b7 | I |
| 0x70013f96f0 | state 0x1f branch calling f_700017d330 | I |
| 0x70013f9868 | reads interval id and byte +8, calls f_7001385acc | I |
| 0x70013f9948 | tests interval id 0x2d and state 0xb | I |
| 0x70013f9970 | tests interval id equals 0x42 | I |
| 0x70013f9990 | tests state code +0xbc against shifted mask x11 | I |
| 0x70013f9a24 | tests interval id 0x2b4 then extracts shifted bit | I |
| 0x70013f9ad0 | tests interval handle equals 4 or 0x36 | I |
| 0x70013f9b44 | table lookup test with extra flag checks | I |
| 0x70013f9c24 | returns 8.0f when helper true and state 0x11 | I |
| 0x70013f9cbc | tests table lookup value in range around 0x12 | I |
| 0x70013f9d28 | tests interval id equals 0x18bd | I |
| 0x70013f9d4c | tests interval id 0x390 or 0x193a | I |
| 0x70013f9d74 | tests interval id within small range and 0x28e7 | I |
| 0x70013f9db8 | state 0xb handler doing tagged table lookup | I |
| 0x70013f9ea8 | tests state 0xa with table lookup | I |
| 0x70013f9f08 | tests state 0xa with table lookup | I |
| 0x70013f9f68 | reads tagged interval record and returns float pair | I |
| 0x70013fa0a4 | large interval evaluation calling two struct helpers | I |
| 0x70013fa8dc | tests interval id equals 0x865 | I |
| 0x70013fa8fc | searches wide string via wmemchr when state 0x12 | I |
| 0x70013faa0c | tests interval id plus tag bit is at most 2 | I |
| 0x70013faa34 | tests interval id in range 0x774-0x777 | I |
| 0x70013faa70 | tests interval id in range 0x57d-0x580 | I |
| 0x70013faa98 | state 0x1b/0x1f handler clearing +0xc0 | I |
| 0x70013fabb8 | constructs transition record from argument, calls f_7001443f10 | I |
| 0x70013fb300 | computes element count of list at +0x18 by divide | I |
| 0x70013fb340 | allocates object with operator new after lookup 0x2a | I |
| 0x70013fb400 | destroys object, freeing list based at +0x38 | I |
| 0x70013fb4a4 | deleting destructor calling f_70013fb400 then free | I |
| 0x70013fb4e0 | allocates 0x2f-element vector through f_7001405e40 | I |
| 0x70013fb720 | large state update, 730 omitted ops | I |
| 0x70013fc260 | large loco state update calling six helpers | I |
| 0x70013fd260 | computes durations from list at +0x38 and forwards | I |
| 0x70013fd4b0 | indexes list at +0x528 and returns element | I |
| 0x70013fd570 | bounds-checks index at most 0x29 then returns element | I |
| 0x70013fd630 | indexes list at +0x520 and returns element | I |
| 0x70013fd6f0 | large loco transition routine, 428 omitted ops | I |
| 0x70013fddf0 | returns element for state code +0xbc from list | I |
| 0x70013fded0 | indexes list at +0x68 and returns element | I |
| 0x70013fe000 | very large state update, 1639 omitted ops | I |
| 0x70013ff900 | builds transition list and allocates via MemAlign path | I |
| 0x70013ffd20 | large update calling f_70013f1200 and f_70013f9c24 | I |

</details>
