_This page is generated from `work/map/index/` (and `work/map/saves/schema.json` for Save schema) by `tools/map_functions_doc.py`, built from the game's own code and saves with `tools/map_roles.py` and `tools/save_schema.py`. Edit the tool, not this page._

Region A, part 1 of 3: **3,500 functions** read from their own code (313 confirmed by a string or a named callee, 3,119 inferred from the operations, 68 guesses). These are leads, not verified facts; the audit is on [Read roles](Read-roles).

Rows are in address order and folded in 256 KB bands; open the band you need. The columns are the address, the role in plain words, and the tag that says how the reader justified it.

<details>
<summary>0x7000000000 – 0x700003ffff · 321 functions</summary>

| Address | Role | Tag |
|---|---|---|
| 0x7000000350 | allocates a 0x18-byte object and stores it at +0x28 | I |
| 0x7000000828 | destroys the inner object via f_7000002ed0 then frees this | I |
| 0x7000000f10 | formats a message into a buffer with vsnprintf, returns its status | C |
| 0x700000104c | allocates a 0xf8-byte object, zeroes it, tail f_7000df0950 | I |
| 0x7000001140 | installs a vtable pointer derived from f_700048a4cc at +0x0 | I |
| 0x7000001174 | destructor: calls f_7000001170 then frees this | I |
| 0x70000013a0 | tests a flag, calls f_700059f480, compares a float field | I |
| 0x7000001610 | increments a counter at +0x10, builds a LoadingScreenBackgrounds path | C |
| 0x7000001a34 | returns the pointer this+0x58e8 through the out-parameter x1 | I |
| 0x7000001a4c | checks the counter at +0x58c8, calls f_7000470f1c and f_7000470ef8 | I |
| 0x7000001b64 | compares the counter at +0x58cc with 1, calls f_70005398c0 | I |
| 0x7000001cec | forwards to f_7000001d00 and returns | I |
| 0x7000001d00 | initialises the +0x58c8 subsystem then calls f_7000002490 | I |
| 0x70000020f8 | calls f_7000573964 and reads the fields at +0xd48/+0xd78 | I |
| 0x70000022dc | waits on the GraphicsContext at +0xd90 then calls f_70000027fc | C |
| 0x7000002490 | GPU-state setup: calls f_700119de5c and f_70011f7090 | I |
| 0x70000027fc | renders ElementRendererBG from the object at +0xd98 | C |
| 0x7000002978 | reads +0xdb8 and +0xd88, calls f_700128326c | I |
| 0x7000002a88 | asserts the GraphicsContext at +0xd90 then calls f_70011d78c0 | C |
| 0x7000002b44 | copies fields +0x0/+0x4/+0x8 then calls f_7000002c64 | I |
| 0x7000002c64 | frees pool memory and dispatches through the object vtable | I |
| 0x7000002e58 | allocates a 0xa20 block, zeroes it, logs the Built banner | C |
| 0x7000002ed0 | destructor: clears +0x0 from the table at +0xdd0, frees | I |
| 0x7000002f70 | lazily initialises the object at +0x28 under __cxa_guard | C |
| 0x7000003278 | constructs a subsystem: calls f_7001340890 then operator new | I |
| 0x7000003e24 | forwards the pointer at +0x8f0 to f_7001956550 | I |
| 0x70000045a0 | loops over the count at +0x18 after a guarded init | I |
| 0x70000049e0 | one-time static initialisation guarded by __cxa_guard_acquire | C |
| 0x7000004bb4 | releases the owned pointer at +0x0 with f_70005379e8 | I |
| 0x7000004bf0 | allocates a 0x100-byte object and zeroes its first 0x30 bytes | I |
| 0x7000004c84 | destructor: calls f_7000573a90 then frees this | I |
| 0x7000004cb0 | one-time init of the singleton at +0xf88, then virtual dispatch | I |
| 0x7000004d30 | one-time init of the singleton at +0xf98, then virtual dispatch | I |
| 0x7000004dac | sets up the render task at this+0x108c48 via f_700000db50 | I |
| 0x7000004fd0 | tears down render resources then tail f_70000056a0 | I |
| 0x70000056a0 | destroys the containers at +0xfd8 then forwards to f_70000056d0 | I |
| 0x70000056d0 | destructor: releases +0xd00/+0xd08 and the RenderUITask | C |
| 0x7000005b8c | initialises the sub-object at +0x48 and zeroes byte +0x1e | I |
| 0x7000005bdc | destructor: clears +0x0 from the table at +0xfe0 | I |
| 0x7000006bc4 | constructs a small object, sets byte +0x0 to 1 | I |
| 0x7000006cc0 | writes 0xa into the status field at +0xe0 | I |
| 0x70000070f0 | calls f_7001674708 then tail f_70016749f8 | I |
| 0x7000007530 | frontend-menu screen: virtual call then f_70005c49a0 on +0x1c0 | C |
| 0x7000007b10 | runs the FRONTEND task f_7000007b54 after f_70005398c0 | C |
| 0x700000a968 | calls f_700058a9f0 with LD32[+0x70], tests byte +0x1d | I |
| 0x700000acf8 | picks slot 0 or 1 of the table at +0xfd8, dispatches | I |
| 0x700000ad84 | signals the condition variable at +0x58b8 | C |
| 0x700000adec | signals the same +0x58b8 condition under the lock | C |
| 0x700000ae54 | third copy: signals the condition at +0x58b8 | C |
| 0x700000b260 | scans 0xf0-byte records gated by the byte at +0x1ec | I |
| 0x700000b3c8 | loads a PS4Wear masterfile path, reads +0x328 | C |
| 0x700000b528 | runs Method_PreRender (f_70006073f0) then f_7000600fbc | C |
| 0x700000b6ec | virtual call through slot +0x30 on the object at +0x0 | I |
| 0x700000b740 | reads float +0x14, adds it, stores zero back | I |
| 0x700000bd50 | renders the player list: calls f_700174a8f0 PlayerManager:RenderPlayers | C |
| 0x700000bfec | renders players then lighting: calls f_70012d5bd0 and f_70011a0560 | C |
| 0x700000c1ac | compares the flag bytes at +0x2a0 and +0x368, calls f_70012c54ec | I |
| 0x700000c360 | waits then broadcasts the condition, using g_currentGraphicsPool | C |
| 0x700000d008 | runs Method_Render (f_70006072d0) then f_7000600fbc | C |
| 0x700000d1ec | locks the mutex at +0xe20 for the current thread | C |
| 0x700000d2fc | tries to lock the mutex at +0xe20 with f_7000573c44 | C |
| 0x700000d3f4 | unlocks the mutex at +0xe20 with f_7000573d04 | I |
| 0x700000d4d0 | reads +0x8 and checks the mutex owner at +0xe20 | I |
| 0x700000d6a0 | destructor: frees the tree at this+0x109000, then frees this | I |
| 0x700000d788 | returns the engine graphics context at this+0x108208 | I |
| 0x700000d88c | clears byte +0xc3 after checking the context at +0xd90 | I |
| 0x700000db50 | clears 0xc38 bytes of the pool object, sets +0x10 to 0 | I |
| 0x700000df70 | initialises the record at +0x1e8 with 0x100 at +0x1ec | I |
| 0x700000e16c | frees the child at +0x8 and its pool storage | I |
| 0x700000e42c | destroys four embedded containers at +0x10, +0x390, +0x3d0 | I |
| 0x700000e4c8 | grows a buffer: MemAlign then memmove, throws basic_string | C |
| 0x700000e668 | constructs a struct: 1.0 pairs at +0x0, zeroed blocks | I |
| 0x700000e8a0 | fills an array at 0x18e90 and sets the byte +0x2b5 | I |
| 0x700000ebb0 | writes command_buffer_%d.bin, calls f_70005adc60 | C |
| 0x700000ee04 | builds a 3-D transform from floats at +0x538, calls f_70012e778c | I |
| 0x700000eef8 | allocates a 0x10-byte swkbd inline-keyboard holder | C |
| 0x700000ef68 | destructor: frees the keyboard copy at +0x368 | C |
| 0x700000efb4 | deleting destructor: calls f_700000ef68 then frees | I |
| 0x700000efd8 | returns this+0x260 through an out-parameter, reports success | I |
| 0x700000f434 | copies text into the keyboard object with strlen/f_70008b85b0 | I |
| 0x700000f674 | copies the keyboard field +0x398 into +0x39c | I |
| 0x700000f6d0 | converts characters with wctob after memset | C |
| 0x700000f7b0 | second wctob conversion loop over the keyboard text | C |
| 0x700000f890 | keyboard text update: wctob loop then f_70008ad698 | C |
| 0x700000fa0c | sets the keyboard field +0x39c to 4 | I |
| 0x700000fa5c | returns the pointer at +0x378 through an out-parameter | I |
| 0x700000fa80 | copies the pointer at +0xd00 into +0xe90 | I |
| 0x700000faa0 | loads the Com Player through f_700175e190 from +0xe90 | C |
| 0x700000fb60 | allocates a 0xb8-byte object then calls f_7001a22d18 | I |
| 0x700000fb90 | allocates a 0x70-byte object then calls f_7001a2c3cc | I |
| 0x700000fbc0 | allocates a 0x410-byte object then calls f_7001a25854 | I |
| 0x70000100f8 | slot 8 factory: allocates and zeroes a 0x100-byte object | I |
| 0x7000010190 | scales the three floats at +0x38 by 0.5 | I |
| 0x7000010270 | negates the float at +0x10 and keeps +0x18 | I |
| 0x70000102d0 | scans the +0x20 array for a free slot | I |
| 0x7000010334 | computes a float offset with stride 0xc from +0x1 | I |
| 0x7000010420 | scans for a slot then tail f_7000010334 | I |
| 0x7000010490 | reads entry x1+1 from the +0x20 array, calls f_7000010658 | I |
| 0x7000010560 | sums the float components of entry x1 with stride +0x1 | I |
| 0x7000010658 | vector helper: saves V8-V15, calls f_70013e91e4 | I |
| 0x7000010760 | scans for a slot then tail f_7000010560 | I |
| 0x70000107d0 | large vector loop over entries using f_7000010334 | I |
| 0x7000011390 | reads a POSITION buffer into the vector via f_7000011840 | C |
| 0x7000011580 | grows a vector to x1 elements: MemAlign then f_7000011658 | I |
| 0x700001166c | recursively frees both children then the node (f_700055b040) | I |
| 0x70000116c0 | vector growth path: MemAlign, f_700055b040, f_7000011820 | I |
| 0x7000011840 | resizes a 16-byte-element vector (>>4) with MemAlign | I |
| 0x70000119f0 | vector rebuild: allocates, memsets, can throw bad_array_new_length | C |
| 0x7000011d48 | vector insert/erase: memcpy and memmove the tail | I |
| 0x7000011ed0 | vector constructor from a range: MemAlign then f_7000011820 | I |
| 0x7000012010 | allocates x1*8 bytes at +0xf38 via MemAlign | I |
| 0x70000122b0 | vector fill: MemAlign plus memset then f_70000124b8 | I |
| 0x70000124e0 | vector resize: MemAlign, memset, f_7000011658 | I |
| 0x7000012644 | vector reallocation: memcpy and memmove then f_7000012788 | I |
| 0x700001279c | runs six f_70013exxxx vector helpers, stores at +0x30 | I |
| 0x7000012c0c | constructs a small struct: zeros +0x0/+0x18, stores 4 | I |
| 0x7000012c28 | initialises a descriptor: kind 1 at +0x10 and table +0x9ed | I |
| 0x7000012cac | maps a type 0..0x1a through two 32-bit tables | I |
| 0x7000012cdc | constructs a descriptor with kind 1 at +0x10 | I |
| 0x7000012d20 | constructs a descriptor with kind 2 at +0x10 | I |
| 0x7000012d5c | constructs a descriptor with kind 4 at +0x10 | I |
| 0x7000012dc0 | fills a descriptor from the table at +0x9ec for x1 entries | I |
| 0x7000012ec0 | hashes the descriptor: multiplies by 101 over +0x10 entries | I |
| 0x7000012f20 | compares two descriptors' kind byte +0x10 and contents | I |
| 0x7000012fe0 | validates a descriptor against the 0x460-stride table | I |
| 0x7000013040 | maps a code 1..10 through the table at +0x927 | I |
| 0x70000131fc | string copy: inline when short, else strlen plus memcpy | I |
| 0x7000013514 | allocates a node keyed by a byte up to 8 from +0x96f | I |
| 0x7000013600 | JSON object lookup: memcmp key then f_7000013788 | C |
| 0x70000140a0 | JSON array copy: new, f_7000014188, f_7000013438 | C |
| 0x70000142a0 | JSON value assign: allocates and copies with f_7000013438 | C |
| 0x70000143cc | recursively frees both children then the node | I |
| 0x7000014430 | parses a .dds container, uses BC1_UNORM_NO_ALPHA | C |
| 0x7000014590 | frees the owned buffer at +0x0 when +0x8 is set | I |
| 0x70000145d0 | walks container entries after f_700008f518 | I |
| 0x70000147b4 | walks the .dds header comparing the four-CC at +0x54 | I |
| 0x7000015050 | computes a byte size from the fields at +0xc and +0x18 | I |
| 0x70000150e0 | resets the .dds object when the tag at +0x54 differs | I |
| 0x7000015180 | adds a computed offset to the base pointer at +0x0 | I |
| 0x70000152a0 | checks the header tag at +0x54, writes to x2 | I |
| 0x7000015300 | decodes image data: allocates a buffer, memset, f_700008f518 | I |
| 0x70000160dc | destroys a std::iostream: basic_iostream plus basic_ios | C |
| 0x7000016168 | destroys a std::ostream (basic_ostream plus basic_ios) | C |
| 0x70000161ec | destroys a std::ifstream (basic_filebuf plus basic_istream) | C |
| 0x7000016240 | iostream destructor variant testing the byte at +0x48 | C |
| 0x70000162cc | virtual-base iostream destructor, adjusts this by -0x18 | C |
| 0x7000016360 | iostream destructor then frees the object | C |
| 0x70000163f4 | iostream destructor (+0x48 test) then frees | C |
| 0x7000016488 | virtual-base iostream destructor then frees | C |
| 0x7000016524 | destroys a std::streambuf, testing the byte at +0x40 | C |
| 0x7000016564 | streambuf destructor variant with the +0x40 guard | C |
| 0x7000016934 | virtual-base ostream destructor (table at +0x4f0) | C |
| 0x70000169c0 | ostream destructor then frees the object | C |
| 0x7000016a4c | virtual-base ostream destructor then frees | C |
| 0x7000016ae0 | ifstream destructor using the static at +0xc40 | C |
| 0x7000016b40 | ifstream destructor then frees the object | C |
| 0x7000016b9c | ifstream destructor (static +0xc40) then frees | C |
| 0x7000017780 | sets up stream state: locale plus ios_base, f_7000017890 | C |
| 0x7000017890 | allocates and clears a stream buffer, asserts on overflow | I |
| 0x7000017ffc | copies a vector of blocks then calls f_70000182b0 | I |
| 0x700001818c | destroys the block store: frees +0x78 when +0x68 set | I |
| 0x7000018200 | decodes: f_7000018dc0 then the ASTC decoder f_7000017cf0 | C |
| 0x7000018c40 | ASTC helper: allocates, clears, then f_7000018d68 | C |
| 0x7000018dc0 | bounds-checks a code up to 0xd then f_7000018d68 | I |
| 0x7000018e10 | vector of blocks: allocates and calls f_7000018f6c | I |
| 0x7000019bc0 | grows the block vector: memmove plus memcpy, f_70000182b0 | I |
| 0x7000019e40 | sorts with __1::__sort and resets the pairs at +0xf80 | C |
| 0x700001a600 | block parse: calls f_7000018f80 and f_70000193ec | C |
| 0x700001a9f0 | erases one element (x4-1) from the block vector | I |
| 0x700001ac80 | copies block records with memcpy then f_700001ae48 | I |
| 0x700001b4a8 | compares a 0xff01 key at x2 then f_700001b610 | I |
| 0x700001ba80 | block header parse: f_700001ca18 then f_700001a820 | C |
| 0x700001bce4 | vector append: memcpy and memmove then f_700001be28 | I |
| 0x700001c97c | constructs a std::string from a C string | C |
| 0x700001ca18 | block decode: f_700001c2ac then checks the result bytes | C |
| 0x700001cac8 | decodes a block and stores a result at +0xc | I |
| 0x700001cbe4 | decodes a block and returns zero | I |
| 0x700001cca8 | checks a 0x1fc limit then f_700001cdb0 | I |
| 0x700001cdb0 | checks the weight-grid bit budget via f_700001c6d0 | C |
| 0x700001ce94 | decodes one block and stores the size at +0x4 | I |
| 0x700001cf3c | same block-decode path, compares the result with 8 | I |
| 0x700001d19c | decodes a block and stores +0x4 | I |
| 0x700001d2e0 | decodes a block and stores +0x4 (short form) | I |
| 0x700001d364 | decodes a block then f_700001da90 with a 0x15e assert | I |
| 0x700001d6fc | decodes a block then f_700001d530, stores +0x4 | I |
| 0x700001d824 | second copy of the f_700001d530 block-decode stub | I |
| 0x700001d94c | decodes a block and zeroes the field at +0x4 | I |
| 0x700001d9dc | decodes a block then f_700001da90 with x20=x1 | I |
| 0x700001f830 | allocates a shared weight object, zeroes +0x10 | I |
| 0x700001fc2c | shared_ptr destructor: __shared_weak_count then frees | C |
| 0x700001fc50 | destroys the child at +0x18 then frees the node | I |
| 0x700001fca4 | shared_ptr destructor: __shared_weak_count then frees | C |
| 0x700001fcc8 | destroys the child at +0x18 then frees the node | I |
| 0x700001fd1c | shared_ptr destructor: __shared_weak_count then frees | C |
| 0x700001fd40 | destroys the child at +0x18 then frees the node | I |
| 0x7000020b10 | shared_ptr destructor: __shared_weak_count then frees | C |
| 0x7000020b34 | destroys the child at +0x18 then frees the node | I |
| 0x7000020b88 | shared_ptr destructor: __shared_weak_count then frees | C |
| 0x7000020bac | destroys the child at +0x18 then frees the node | I |
| 0x7000020c00 | shared_ptr destructor: __shared_weak_count then frees | C |
| 0x7000020c24 | destroys the child at +0x18 then frees the node | I |
| 0x70000210a0 | reads the block header at +0x1a8, copies +0x174 into +0x1a4 | I |
| 0x7000021570 | reads the header at +0x1a8 and the table at +0x148 | I |
| 0x7000022070 | clears a 0xd18-byte block table then f_70000240e0 | I |
| 0x70000240e0 | initialises a 16-entry table, count at +0x10 up to 0xf | I |
| 0x7000024330 | decodes a block by partition count, asserting denom 3/7/15 | C |
| 0x70000245e0 | advances the bit cursor at +0x10 by x1 bits | I |
| 0x7000024680 | block decode loop reading bits with f_70000245e0 | I |
| 0x7000025c80 | reads a weight from the table at +0xff8 | I |
| 0x7000025f20 | tests bit 0x34 of x2 then writes 0xff bytes | I |
| 0x70000260c0 | calls f_7000027080 on +0x8 and stores byte +0x3f | I |
| 0x70000262c0 | packs three bytes into a 16-bit weight at x3 | I |
| 0x70000263a0 | packs three bytes into a 16-bit entry with base 0x78 | I |
| 0x7000026540 | tests a signed byte against -0x80 and packs a weight | I |
| 0x7000026630 | packs another weight from three bytes, testing -0x80 | I |
| 0x7000026820 | selects the weight decode mode from flag bits | I |
| 0x7000027080 | dispatches on bit 1 of +0x3 to f_7000026820 or f_70000273e0 | I |
| 0x7000027160 | converts weights: compares x1 with 4, table +0x568 | I |
| 0x70000273e0 | dual-plane weight decode helper taking seven arguments | I |
| 0x7000027770 | decodes a trit/quint weight and stores to +0x3c | I |
| 0x70000280b0 | dispatches weight decoding through the mode table at +0x798 | I |
| 0x7000028220 | weight path for x1 == 4: table +0x568, f_70000284c0 | I |
| 0x70000284c0 | decodes the 0x81-mode weights, compares +0x0 with 0x81 | I |
| 0x70000287d0 | wraps f_70000284c0 then two tail calls | I |
| 0x700002883c | constructs two 2-D vectors then tail f_700002c910 | I |
| 0x700002886c | constructs four 2-D vectors at +0x0/+0x10/+0x40 | I |
| 0x70000288b0 | builds the 32-byte-segment vector via f_700002a130 | I |
| 0x7000028ad0 | copies a 2-D point and indexes 32-byte entries at +0x28 | I |
| 0x7000028b40 | evaluates a cubic segment with f_700002c6f8/f_700002c84c | I |
| 0x7000028de0 | builds the 64-byte-segment vector via f_7000029d00 | I |
| 0x7000029000 | copies a point and indexes 64-byte entries at +0x28 | I |
| 0x7000029070 | quadratic segment evaluation using f_700002c868 and f_700002c880 | I |
| 0x7000029330 | builds the 0xa0-byte-segment vector via f_7000029ea0 | I |
| 0x7000029560 | copies a point and indexes 0xa0-byte entries | I |
| 0x70000295d0 | builds the index: f_700002d664 and f_700002d7f8 | I |
| 0x7000029b00 | vector resize for 32-byte elements (shift by 5) | I |
| 0x7000029d00 | vector resize for 64-byte elements (shift by 6) | I |
| 0x7000029ea0 | vector copy with memcpy then f_700002a0d0 | I |
| 0x700002a0e4 | frees old elements (f_700002d940) then f_700002a370 | I |
| 0x700002a130 | vectorised transform over XMM registers via f_700002d9f4 | I |
| 0x700002a370 | vector resize computing a divide, then f_700002a49c | I |
| 0x700002a4c8 | dot product of two 2-D doubles (mul then add) | I |
| 0x700002a4d8 | scales the double at +0x0 by x0 | I |
| 0x700002a4f0 | msdfgen: builds an arc table using sin and doubles | C |
| 0x700002aba0 | resizes the arc vector and frees the old contents | I |
| 0x700002accc | virtual: normalises with 1.0/0.0 constants, compares x2 | I |
| 0x700002ae38 | constructs a shape: vtable +0xed0, four points at +0x10 | I |
| 0x700002ae60 | constructs an 8-point shape with vtable from +0x588 | I |
| 0x700002ae98 | virtual clone: allocates 0x30 bytes and copies the shape | I |
| 0x700002aed4 | virtual clone: allocates 0x50 bytes for the 8-point shape | I |
| 0x700002c16c | virtual slot 15: allocates a 0x30-byte shape copy | I |
| 0x700002c2a0 | virtual slot 15: allocates a 0x50-byte shape copy | I |
| 0x700002c638 | allocates and copies an 8-point shape, then frees | I |
| 0x700002c6f8 | initialises a 3-D point from x1 with w = 1.0 | I |
| 0x700002c754 | initialises a point from x1 with w = -1.0 | I |
| 0x700002c810 | compares absolute coordinates then zeroes three pairs | I |
| 0x700002c868 | zero-initialises a 2-D vector structure | I |
| 0x700002c880 | compares absolute doubles and zeroes +0x18 | I |
| 0x700002c910 | computes a point at +0x30 from x1 | I |
| 0x700002c97c | compares the coordinate at +0x18 against a bound | I |
| 0x700002cdc0 | selects +0x10 or +0x18 by sign and returns the pair | I |
| 0x700002ce3c | initialises a point and stores the pair at +0x80 | I |
| 0x700002cef0 | compares the field at +0x88 in a large shape routine | I |
| 0x700002d664 | compares absolute coordinates and zeroes +0x88 | I |
| 0x700002d7f8 | branches on the sign of +0x10 and returns a pair | I |
| 0x700002d940 | calls the virtual destructors of the object at [x1] | I |
| 0x700002d98c | destroys the object at [x19] through its vtable | I |
| 0x700002da10 | computes a distance with sqrt and double math | C |
| 0x700002db10 | arc evaluation using acos, cos, pow and sqrt | C |
| 0x700002deb0 | bitmap dispatch: allocates a buffer then f_700002fd00 | I |
| 0x700002e0b0 | rasterises an edge: f_7000034bb4 then f_700002e860 | I |
| 0x700002e860 | converts pixel coordinates to doubles with a -0.5 offset | I |
| 0x700002ea60 | main edge rasteriser: f_7000032390 and f_700002fad0 | I |
| 0x700002fad0 | span filler calling f_7000032510 across the row | I |
| 0x700002fd00 | builds the shape bitmap; f_7000035110 and f_700002c854 | I |
| 0x7000030c90 | span filler variant calling f_7000033040 | I |
| 0x7000030ec0 | second bitmap builder using f_7000028de0 and f_7000035110 | I |
| 0x7000031e70 | span filler variant calling f_70000339a0 | I |
| 0x70000320a0 | clears a w*h matrix computed from +0x8 and +0xc | I |
| 0x7000032110 | initialises a bitmap: copies bounds, memsets the pixel buffer | I |
| 0x7000032170 | evaluates a transform using f_700002d9fc and f_7000034b74 | I |
| 0x7000032350 | fills the w*h pixel buffer with a byte value | I |
| 0x7000032390 | computes first-pixel coverage with -0.5 offsets | I |
| 0x7000032510 | coverage accumulation calling f_700002da10 | I |
| 0x70000329a0 | span coverage: converts with s2d then tail f_7000032b2c | I |
| 0x7000032b2c | dispatches two coverage paths by the bits of x1 | I |
| 0x7000032cd0 | converts coverage to a pixel index, stores +0x8 | I |
| 0x7000032f00 | clips a segment against the tile using f_700002c97c | I |
| 0x7000033040 | accumulates coverage with f_700002da10 then f_7000032b2c | I |
| 0x7000033530 | row coverage: converts with s2d then tail f_70000336bc | I |
| 0x70000336bc | dispatches coverage to f_7000033860 by flag bits | I |
| 0x7000033860 | clips against the tile using f_700002c97c (quadratic form) | I |
| 0x70000339a0 | row coverage: chooses f_7000033ea0 or f_70000341a0 | I |
| 0x7000033ea0 | edge flattening: builds the segment list with f_7000028b40 | I |
| 0x70000341a0 | edge flattening variant using f_7000028838 | I |
| 0x70000344f0 | builds the 0xa0-record list via f_70000295d0 | I |
| 0x7000034830 | builds the box list via f_70000288a8 | I |
| 0x7000034b74 | adds two double 2-D vectors componentwise | I |
| 0x7000034b94 | subtracts the normalised vectors componentwise | I |
| 0x7000034bb4 | componentwise divide forming a direction, then zeroes fields | I |
| 0x7000034be0 | destroys a vector of 0x18-byte records via f_7000035160 | I |
| 0x7000034cb0 | copies the arc list with f_700002aba0 and f_700002d9e4 | I |
| 0x7000035110 | returns whether the range at +0x0 is non-empty | I |
| 0x7000035160 | vector resize: memset then f_7000035144 | I |
| 0x7000035378 | frees the list at +0x8 via f_7000057178 | I |
| 0x7000035380 | decoder cleanup: frees +0x610 and the temp buffers | C |
| 0x7000035470 | image decode output copy: allocates, memcpy, frees state | C |
| 0x7000038680 | loads an image with stb_image then converts it | C |
| 0x7000038730 | stb_image to texture converter calling f_70000410f0 | I |
| 0x7000039e00 | runs the stb_image decoder over a memory stream | C |
| 0x7000039e50 | image loader entry: f_7000039ea0 with unknown image type | C |
| 0x700003a860 | PNG row handling: allocates rows at +0x610 | C |
| 0x700003bb50 | image decode finish: allocates the output then frees state | I |
| 0x700003bda0 | builds a memory reader window from x2 to x3 | I |
| 0x700003c590 | SIMD colour transform: calls f_700003d150 on four lanes | I |
| 0x700003d150 | SIMD: adds u16 lane pairs (packed transform) | I |
| 0x700003d620 | SIMD second variant selected when x4 equals 2 | I |
| 0x700003e8a0 | image scaling: f_700003f980 then f_7000056a60 | I |
| 0x700003f980 | three-tap filter comparison over bytes at x1 | I |
| 0x700003fc40 | applies the three-tap filter twice then f_700003fc90 | I |
| 0x700003fc90 | resamples a row with f_7000056f20 | I |

</details>
<details>
<summary>0x7000040000 – 0x700007ffff · 154 functions</summary>

| Address | Role | Tag |
|---|---|---|
| 0x7000040b50 | stb_image helper: f_7000040d20 then f_7000040e90 | C |
| 0x7000040e90 | resampling loop calling f_7000040d20 | I |
| 0x70000410f0 | converts decoded image rows into the texture layout | H |
| 0x7000041e90 | stream read at vtable slot 16 using fread | C |
| 0x7000041ec0 | stream skip at slot 17: fseek, fgetc, ungetc | C |
| 0x7000041f10 | stream end test at slot 18: feof then ferror | C |
| 0x70000447f0 | bit reader: advances the cursor at +0xc0 | I |
| 0x7000047dc0 | bit reader variant advancing +0xc0 by one | I |
| 0x7000049160 | reads a 16-bit value advancing the +0xc0 cursor | I |
| 0x700004d4f0 | seeks the +0xc0 cursor by x1 bytes | I |
| 0x700004d540 | reads two bytes and combines them big-endian | I |
| 0x700004d6c0 | copies n bytes from the stream, advancing +0xc0 | I |
| 0x700004f080 | allocates an image buffer after overflow checks | I |
| 0x700004f1d0 | multiply-overflow check using udiv32 then compare | I |
| 0x700004f230 | allocates a 2-D image buffer with overflow checks | I |
| 0x700004f360 | reads a big-endian 16-bit value from the stream | I |
| 0x700004fb50 | counts the bits needed for a value | I |
| 0x700004fbc0 | population count of x0 with a 0x3f mask | I |
| 0x700004fc00 | BMP header parse switching on bit depth 0x20/0x10 | C |
| 0x7000051490 | decodes x2 sample components into the row buffer | I |
| 0x7000051760 | row decode: reads via +0xc0, flags at +0x38 | C |
| 0x7000051e60 | fills a rectangle from a value pair, 268 ops | H |
| 0x7000052260 | writes a run of x4 bytes with stride x5 | I |
| 0x7000052340 | converts a 2-bit index to RGB and stores it | I |
| 0x7000052400 | JPEG marker scan reading the table at +0x4828 | C |
| 0x7000054120 | frees the JPEG component planes | I |
| 0x7000054410 | no operations at all: 16-byte body of 9 C lines | H |
| 0x7000054420 | copies x3 bytes with a 2-bit right shift | I |
| 0x7000054460 | expands a single byte across the output then interleaves | I |
| 0x7000054530 | planar-to-interleaved copy over x3 by x4 samples | I |
| 0x7000055180 | checks x0 divisible by x1 and a size bound | I |
| 0x70000551f0 | allocates an image buffer for a w*h product | I |
| 0x7000055350 | scales samples by the max value fields at +0x38 | C |
| 0x7000055540 | PNG row filter reading the +0xc0 cursor | I |
| 0x70000557c0 | converts samples to float with ldexpf | C |
| 0x7000055e00 | reads a big-endian 16-bit header field | I |
| 0x7000055f70 | image decode path calling f_7000051760 and f_700004d570 | I |
| 0x7000056380 | parses a Radiance HDR header with strtol and strncmp | C |
| 0x7000056510 | PNG decode loop reading through f_700004f390 | I |
| 0x7000056a60 | horizontal resample tap weighting over bytes at x1 | I |
| 0x7000056f20 | SIMD: masks 12-bit and 3-bit samples with 0x3000 | I |
| 0x7000057178 | recursively frees both children then the node | I |
| 0x7000057610 | node equality: memcmp of the key at +0x8 | C |
| 0x70000576c8 | constructs a std::string from the stored key | C |
| 0x70000576f0 | string map lookup for the Uniform/Athletic/... style enum | C |
| 0x7000057774 | ofstream destructor using the static at +0x5c0 | C |
| 0x70000577d0 | JSON failure path: frees the value then aborts | C |
| 0x70000579e0 | locale setup: localeconv then allocates 0x28 bytes | C |
| 0x7000057cb4 | initialises an ostream: ios_base plus streambuf at +0x78 | C |
| 0x7000057d70 | ostream cleanup: ios_base and locale then frees | C |
| 0x70000580fc | frees the tree at +0x40/+0x58 via f_70000582d0 | I |
| 0x7000058170 | destroys a node's children then frees the node | I |
| 0x7000058230 | frees the sub-tree at +0x58 | I |
| 0x70000582d0 | recursively frees the tree at [x1] | I |
| 0x7000058430 | EXR metadata copy: allocates, memcpy, then f_70000580e8 | C |
| 0x70000586e0 | ofstream destructor using the static at +0x8 | C |
| 0x7000058740 | ofstream destructor then frees the object | C |
| 0x700005879c | ofstream destructor (static +0x8) then frees | C |
| 0x7000058804 | recursively frees both children then the node | I |
| 0x7000058860 | JSON object find: memcmp keys then f_7000013788 | C |
| 0x7000058a40 | builds a key string and vector for a lookup | C |
| 0x7000058b80 | JSON insert: allocates the node, memmove, frees the old | C |
| 0x70000590d8 | runtime_error destructor (vtable slot 0) | C |
| 0x7000059110 | vector growth for 64-byte elements (x8 shifted by 6) | I |
| 0x700005970c | JSON array append via f_7000058860 | C |
| 0x700005a134 | runtime_error deleting destructor | C |
| 0x700005a178 | runtime_error deleting destructor (second class) | C |
| 0x700005b0f8 | runtime_error deleting destructor (third class) | C |
| 0x700005b140 | JSON variant visit with tag 1, aborts on error | C |
| 0x700005b2b0 | JSON variant visit with tag 2, aborts on error | C |
| 0x700005b570 | JSON array copy-assign via f_7000014188 and f_7000013438 | C |
| 0x700005b7f0 | JSON array copy-assign variant | C |
| 0x700005ba60 | JSON array move-assign variant | C |
| 0x700005bce0 | JSON array copy cloning each element with f_7000013788 | C |
| 0x700005bf50 | JSON array assign that also builds a string key | C |
| 0x700005c320 | JSON array resize-assign with memmove | C |
| 0x700005c650 | JSON array assign variant (element-wise copy) | C |
| 0x700005c778 | JSON document copy: memcpy plus f_70000580e8 | C |
| 0x700005da5c | shared_ptr destructor: __shared_weak_count, clears +0x0 | C |
| 0x700005da70 | deleting destructor releases shared count then frees the object | I |
| 0x700005dab4 | virtual thunk calling basic_string helper on member at +0x8 | C |
| 0x700005dabc | virtual thunk calling basic_string helper on member at +0x8 | C |
| 0x700005db9c | dispatches on byte tag 5, 7 or 6 and aborts otherwise | I |
| 0x700005f290 | compares a buffer with memcmp then allocates a copy | I |
| 0x700005f410 | grows a container with operator new and memmove, JSON helper | I |
| 0x700005f540 | long key comparison with memcmp over data at +0x8 | I |
| 0x700005f950 | guarded cache lookup through fields +0xc80 and +0xc88 | I |
| 0x700005fac0 | guarded wrapper adds 0x110 to key then calls f_700005fbf0 | I |
| 0x700005fbf0 | guarded cache lookup splitting the name with strchr | I |
| 0x700005fdd0 | guarded linear search of the list at +0xc88 | I |
| 0x700005fe90 | guarded list scan ending in virtual call at +0x40 | I |
| 0x700005ff50 | guarded iteration over entries fetched from +0xc88 | I |
| 0x7000060010 | guarded lookup returning 1 when the entry pointer is non-null | I |
| 0x70000600e4 | guarded lookup with null early-out over the +0xc80 list | I |
| 0x70000601b0 | opens a file at name+0x75 and reads it | C |
| 0x70000604e0 | releases an EXR image structure, following pointer at +0x68 | I |
| 0x7000060880 | recursively frees an image buffer tree of 2782 ops | I |
| 0x70000635f0 | reads a whole file with fopen, ftell and fread | C |
| 0x70000662d0 | copies a vector of records then tails f_7000066570 | I |
| 0x7000066570 | copies N records into fresh storage, memsets, f_700003bda0 | I |
| 0x70000666d4 | vector constructor zeroes head, allocates x1 entries, throws | I |
| 0x7000066740 | destroys a decoder context freeing three member vectors | I |
| 0x7000066d70 | allocates decode buffers, frees old ones, stores result | I |
| 0x7000069490 | reallocates vector storage and copies elements with memcpy | I |
| 0x7000069610 | rebuilds a string or vector buffer, copying characters | I |
| 0x7000069f50 | reallocates vector storage and copies elements with memcpy | I |
| 0x700006a0d0 | decodes one image via libwebp then releases scratch buffers | I |
| 0x700006a1a0 | decodes one image via libwebp variant then releases scratch | I |
| 0x700006a270 | DDS decode allocates the output array with operator new[] | I |
| 0x700006aab0 | computes a per-element float divisor from count and stride | I |
| 0x700006ab70 | second DDS decode path allocates buffers, calls f_7000060880 | I |
| 0x700006bb80 | computes a byte count x9 times x8 | I |
| 0x700006bc50 | classifies block header bytes at +6, +4, +5 into 0xd/0xe | I |
| 0x700006bdc0 | grows the buffer at [x0+0x8] then tails f_700006bf20 | I |
| 0x700006bf20 | copies records into new storage then tails f_700006c07c | I |
| 0x700006c090 | inserts vector elements using operator new, memmove, memcpy | I |
| 0x700006c370 | inserts vector elements using operator new, memmove, memcpy | I |
| 0x700006c650 | reallocates a record array, moves elements, f_700006c874 | I |
| 0x700006c890 | appends a run of records into new storage | I |
| 0x700006cb40 | allocates a 0x38-byte node, copies a strlen-sized key | I |
| 0x700006cd30 | recursively frees a binary tree of nodes | I |
| 0x700006edc0 | rebuilds a block vector with operator new and memset | I |
| 0x700006efe0 | inserts records at index x4 with memmove | I |
| 0x700006f2f8 | vector constructor zeroes head, allocates x1 entries, throws | I |
| 0x700006f35c | vector constructor doubling capacity, memset then allocate | I |
| 0x700006f400 | zero-fills a 0x1d8-byte decode structure with memset | I |
| 0x700006f770 | reallocates vector storage and memsets the new block | I |
| 0x700006f9b0 | reallocates vector storage and memsets the new block | I |
| 0x700006fbb0 | reserves capacity from element count (pointer difference >>3) | I |
| 0x7000070110 | allocates and zeroes a decode buffer, releases the old | I |
| 0x7000070250 | main tile decoder allocating, copying and populating output tiles | I |
| 0x70000723f0 | allocates tile row buffers with operator new[] and zeroes | I |
| 0x7000072ca0 | frees the vector storage owned at [x0] | I |
| 0x7000072dd0 | rebuilds a 4-byte element vector from its count | I |
| 0x7000073450 | rebuilds a 16-byte element vector from its count | I |
| 0x7000073590 | rebuilds a 4-byte element vector from its count | I |
| 0x70000736c8 | guarded table build storing a two-word entry at +0x1d8 | I |
| 0x7000074280 | constructs an empty container then calls f_7000074460 | I |
| 0x7000074460 | allocates and initialises a bucket with constant 0x38e3 | I |
| 0x7000074644 | copies a strlen-sized C string into new storage | I |
| 0x70000747d0 | frees a chain of nodes starting at [x0] | I |
| 0x70000748b0 | rebuilds a vector from element count, f_7000074aac | I |
| 0x7000074aac | recursively frees a binary node tree | I |
| 0x7000074aec | recursively frees a binary node tree | I |
| 0x7000074b30 | large switch on a packed tag returning format ids | I |
| 0x7000079680 | adds 0xc after a descriptor lookup via f_7000074c60 | I |
| 0x70000796a0 | multiplies fields +0x1c and +0x24 into a byte size | I |
| 0x70000796d0 | divides an 8-byte-aligned field at +0x28 into a count | I |
| 0x7000079720 | switch over command byte 5..0x51 via 0x722 jump table | I |
| 0x7000079760 | tests format values: (x0&~7)==0x30 or x0-0x55<=0x1c | I |
| 0x7000079780 | checks x0-0x55 <= 0xe then calls f_7000079720 | I |
| 0x70000797f0 | indexes a 0x1cc-stride table at +0x640 by lane | I |
| 0x7000079810 | tests format id x0 against 2, 0x13, 0x28, 0x2b | I |
| 0x7000079880 | large compressed-block decoder expanding blocks into the output image | I |

</details>
<details>
<summary>0x7000080000 – 0x70000bffff · 475 functions</summary>

| Address | Role | Tag |
|---|---|---|
| 0x70000801b0 | large conversion loop with powf, allocate and memset | I |
| 0x7000087740 | second large conversion loop with powf and geometry helpers | I |
| 0x700008dfc0 | decodes a texture calling f_7000079880 then f_7000087740 | I |
| 0x700008e1a0 | runs geometry rebuild steps then frees the object | I |
| 0x700008e674 | factory allocating 0x10 bytes and setting vtable at +0x1a8 | I |
| 0x700008e6e0 | expands two 16-bit block endpoints into RGBA at +0x30 | I |
| 0x700008e9b0 | decodes a 3-colour block, sets flag byte at +0x3f | I |
| 0x700008eaa0 | decodes a 4-colour block with palette lookup | I |
| 0x700008ed60 | interpolates palette bytes and stores them at +0xd/+0xf | I |
| 0x700008efe0 | decodes two halves and packs 16 bits at +0x1e | I |
| 0x700008f130 | builds two 32-bit colour words storing at +0 and +0x1c | I |
| 0x700008f1c0 | packs two opaque RGBA words from bytes at +0..+2 | I |
| 0x700008f200 | packs two byteswapped RGBA words at +0 and +4 | I |
| 0x700008f230 | copies a 25-bit field from +0 and sets bit 7 | I |
| 0x700008f2f0 | averages two neighbour bytes into a 4-byte result | I |
| 0x700008f340 | averages bytes of two vertices into a 4-byte result | I |
| 0x700008f390 | returns 1 unless the low 16 bits of x0 are zero | I |
| 0x700008f3a0 | looks up an 8-byte entry at +0x68, tails f_7000074c60 | I |
| 0x700008f518 | guarded static table init filling texture descriptor entries | I |
| 0x7000090114 | recursively frees a node tree, then the root | I |
| 0x7000090180 | builds a hash table sized by std::__next_prime | I |
| 0x70000912c0 | hash table allocate: checks capacity alignment, else throws | I |
| 0x7000091520 | rebuilds a hash table priming capacity with __next_prime | I |
| 0x700009189c | recursively frees a hash-table node chain | I |
| 0x70000918e0 | allocates hash buckets after an alignment check | I |
| 0x7000091b40 | allocates 12-byte hash nodes and primes the bucket count | I |
| 0x7000091f00 | computes 3.0*x plus 0.86 with an fma | I |
| 0x7000091f80 | generates grass tile geometry: allocates and fills triangles | I |
| 0x7000092da0 | rebuilds an 8-byte element vector from its count | I |
| 0x7000092ee0 | rebuilds an 8-byte element vector spanning +0 to +0x10 | I |
| 0x7000093640 | compares two float2 records and returns the ordering | I |
| 0x70000937c0 | swap step comparing and storing a float2 pair | I |
| 0x7000093920 | linear search over float2 keys stepping by 8 | I |
| 0x7000093a70 | small-array sort comparing up to 5 float2 elements | I |
| 0x7000093d60 | merge step comparing two float2 keys after f_7000093640 | I |
| 0x7000093f90 | range check then float comparison inside the sort | I |
| 0x70000940e0 | range-guarded linear scan comparing float keys | I |
| 0x700009425c | recursively frees a node tree, tail free | I |
| 0x700009429c | recursively frees a node tree, tail free | I |
| 0x70000942e0 | builds an msdfgen edge and contour list | I |
| 0x7000095080 | msdfgen shape preparation calling f_70000942e0 and freeing temporaries | I |
| 0x7000096300 | msdfgen distance-field pass calling the msdf helpers | I |
| 0x7000097210 | builds an msdfgen contour structure with vectors and splines | I |
| 0x7000097a10 | rebuilds a record vector with memset then f_7000097bfc | I |
| 0x7000097c40 | rebuilds a 16-byte element vector from its count | I |
| 0x7000097d70 | copies a record array into new storage, then frees | I |
| 0x7000098088 | vector insert: memmove and memcpy into a bigger block | I |
| 0x7000098200 | tests a float at +0x28 and returns a flag | I |
| 0x7000098310 | spawns std::thread workers for the BVH build | C |
| 0x70000986f0 | BVH build entry zeroing scratch then running both passes | I |
| 0x7000098790 | collects BVH soft nodes into a vector, calls f_70000986f0 | I |
| 0x7000098980 | builds model drawable BVH data via f_70000986f0 | I |
| 0x7000098d70 | fills node bounds arrays calling f_700009db90 | I |
| 0x70000991ec | initialises two 64-bit constants at +0 and +8 | I |
| 0x7000099330 | BVH build splitting nodes via f_7000099ff0 and f_700009a370 | I |
| 0x7000099750 | alternate BVH pass reading LD32[x2] and splitting nodes | I |
| 0x7000099b00 | spawns a std::thread worker running f_7000099be0 | C |
| 0x7000099d70 | thread entry point setting thread-local data, runs f_7000099dd0 | C |
| 0x7000099dd0 | runs a queued callable under a mutex and condition variable | C |
| 0x7000099ff0 | packs two computed values into one 64-bit result | I |
| 0x700009a370 | large BVH node build filling arrays via f_700009c090 | I |
| 0x700009cde0 | walks node references calling f_700009d0b0 | I |
| 0x700009d0b0 | fetches a 0x20-byte node by index and stores bounds | I |
| 0x700009d240 | iterates 4-byte records calling f_700009d0b0 and f_700009cde0 | I |
| 0x700009d630 | clones an 0x80-byte object copying fields +0x58 and +0x68 | I |
| 0x700009d7e0 | resizes a hash set using multiplier 0xb6db | I |
| 0x700009d934 | recursively frees a hash node chain | I |
| 0x700009d980 | rebuilds hash bucket array with 0xdb6d mix constants | I |
| 0x700009db90 | rehashes records into new storage via f_700009dd08 | I |
| 0x700009e134 | composes a matrix scaling rows by a uniform factor | I |
| 0x700009e200 | builds grass instance buffers calling f_700009f520 and f_70000a1430 | I |
| 0x700009f520 | builds an instance array calling f_70000a0020 | I |
| 0x700009f880 | builds a second instance array calling f_70000a0020 | I |
| 0x700009fc20 | allocates a per-instance array and calls f_70000a5230 | I |
| 0x70000a0020 | trims the instance list by calling f_70000a0580 | I |
| 0x70000a0580 | scatter pass walking instances calling f_70000a1130 | I |
| 0x70000a1130 | computes a 0x18-stride index from x0 and x1 | I |
| 0x70000a1430 | rebuilds a 4-byte element array then f_70000a1618 | I |
| 0x70000a1640 | rehashes into new storage using 0xdb6d multiplier constants | I |
| 0x70000a1850 | frees the buffer at [x0] after detaching it | I |
| 0x70000a1880 | rebuilds a container from the count at +0x8 | I |
| 0x70000a19e0 | rebuilds a vector with a memset poison fill | I |
| 0x70000a1bd0 | computes a max over two packed float lanes | I |
| 0x70000a1c20 | copies a vector of records and releases its nodes | I |
| 0x70000a2060 | looks up records with memcmp then copies them | I |
| 0x70000a2400 | hash-map lookup growing via f_7000090180 and comparing keys | I |
| 0x70000a5230 | fills instance data with 1.0f defaults in a loop | I |
| 0x70000a557c | tail-forwards the handle at [x0] to f_70012bcca0 | I |
| 0x70000a5590 | releases a handle via f_70012bcca0 then frees it | I |
| 0x70000a5678 | fetches the 0x28-byte record behind the handle at +0x128 | I |
| 0x70000a5fb0 | constructs a service holder and releases nodes | I |
| 0x70000a6114 | recursively frees a node tree, tail free | I |
| 0x70000a6160 | destroys a container walking the list at +0x10 | I |
| 0x70000a6460 | allocates a 0x40-byte node and copies its payload | I |
| 0x70000a6570 | copies a node list into new storage then frees | I |
| 0x70000a6754 | hash lookup by key calling f_70000a6870 | I |
| 0x70000a6870 | compares keys at +0x8 with memcmp in a long loop | I |
| 0x70000a6c80 | compares a key with memcmp then allocates a match | I |
| 0x70000a6df8 | computes the min and max bounds of two float boxes | I |
| 0x70000a6e50 | transforms a point by a box, storing one float | I |
| 0x70000a6fa0 | forwards to six game helpers including f_7000d1cd98 | I |
| 0x70000a7170 | fetches the object at +0x660 and calls f_70000c3780 | I |
| 0x70000a7260 | tests mode field +0x18c == 1 then fetches data | I |
| 0x70000a7390 | returns field +0x8 of the mode-1 state object | I |
| 0x70000a73d0 | fetches the object at +0x18 then calls f_70001b080c | I |
| 0x70000a7430 | returns 1 when the state mode at +0x18c equals 2 | I |
| 0x70000a7460 | compares two game values from the accessor for inequality | I |
| 0x70000a74f0 | mode-1 guard then compares f_70008dc780 result for equality | I |
| 0x70000a75a0 | returns 1 when mode is 1 and sub-value equals 3 | I |
| 0x70000a75e0 | returns 1 when mode is 1 and sub-value equals 4 | I |
| 0x70000a7620 | returns 1 when mode is 1 and sub-value equals 4 | I |
| 0x70000a7660 | tests a value for 0xc through f_70008c9788 and returns 1 | I |
| 0x70000a76b0 | mode-1 guard then calls f_7000a58c24 and f_7000a57d6c | I |
| 0x70000a7720 | returns a bit of the mode-1 state field | I |
| 0x70000a7770 | forwards field +0x8 of the mode-1 state | I |
| 0x70000a77b0 | forwards field +0x8 of the mode-1 state | I |
| 0x70000a77f0 | mode-1 state accessor calling f_7000a59174 with extra args | I |
| 0x70000a7870 | mode-1 guard then compares a result against zero | I |
| 0x70000a78f0 | mode-1 guard then tests a state field | I |
| 0x70000a7990 | mode-1 guard then tests a state field | I |
| 0x70000a7a30 | mode-1 guard then compares a state field for equality | I |
| 0x70000a7ad0 | mode-1 guard then compares a state field for equality | I |
| 0x70000a7b70 | mode-2 guard then chat view calls f_7000473cb4 | I |
| 0x70000a7c90 | mode-1 guard then deactivates the chat window | I |
| 0x70000a7d10 | checks state at +0xc00 equals 3 then updates chat | I |
| 0x70000a7da0 | looks up attribute 0xcc of the +0x680 record, returns 0 | I |
| 0x70000a7e30 | checks f_7000d1cd78 result and its +0x8 field, returns 0 | I |
| 0x70000a7e80 | if manager +0x18c is 1, tails f_7000a59174 with +0x8 | I |
| 0x70000a7ec0 | returns whether global option 0 equals 4 | I |
| 0x70000a7ee0 | returns whether global option 0 equals 0 | I |
| 0x70000a7f00 | returns whether global option 0 equals 1 | I |
| 0x70000a7f20 | returns whether global option 0 equals 7 | I |
| 0x70000a7f40 | returns whether global option 0 equals 3 | I |
| 0x70000a7f60 | returns whether global option 0x13 equals 0 | I |
| 0x70000a7f80 | returns whether global option 0 equals 6 | I |
| 0x70000a7fa0 | returns 0 constant; empty virtual stub | I |
| 0x70000a7fb0 | returns whether global option 0x13 equals 6 | I |
| 0x70000a7fe0 | manager +0x18c guard then masked value test, returns bool | I |
| 0x70000a8030 | manager +0x18c guard then inner field differs from 1 | I |
| 0x70000a8090 | manager +0x18c guard then inner field equals 1 | I |
| 0x70000a80f0 | reads the +0x688 object and calls its vtable +0xf8 method | I |
| 0x70000a8190 | returns whether global option 0 equals 8 | I |
| 0x70000a81b0 | virtual dispatch through vtable +0xf8 of the +0x688 object | I |
| 0x70000a8230 | chooses f_7000a70024 or f_7000a7007c on a sentinel test | I |
| 0x70000a8240 | tests state ids 0x2baa to 0x2baf via f_70000a70024 | I |
| 0x70000a82a0 | guards on f_7000a7007c then tails f_70008e18f8 | I |
| 0x70000a82d0 | returns 0 constant | I |
| 0x70000a82e0 | returns 0 constant | I |
| 0x70000a82f0 | returns whether global option 0x15 is nonzero | I |
| 0x70000a8310 | reads option 0x15 byte and the +0x6a0 member | I |
| 0x70000a8390 | reads option 0x15 and +0x6a0 member, then branches | I |
| 0x70000a8410 | walks f_7000d1cd78 +0x18 then +0x10, returns 0 | I |
| 0x70000a8470 | walks the f_7000d1cd78 +0x18/+0x10 chain, returns 1 | I |
| 0x70000a8570 | computes a state code (0xa) from several engine queries | I |
| 0x70000a86a0 | returns true when option 0 is 8 and 0x18 matches | I |
| 0x70000a86e0 | returns float 0.5 or 0 after several sub-queries | I |
| 0x70000a8770 | manager guard then value from the f_70000a8570 chain | I |
| 0x70000a8850 | returns 5 after reading the +0x18/+0x10 object | I |
| 0x70000a88e0 | compares f_70000a8570 result with its argument and 0xa | I |
| 0x70000a8930 | calls f_70000a8570 then f_70001e3ddc, returns a vector | I |
| 0x70000a8980 | walks +0x18/+0x10 chain and returns a vector pair | I |
| 0x70000a8a60 | returns 0.5 unless f_7000d1cd78's +0x18 object exists | I |
| 0x70000a8ae0 | reads +0x120, calls f_700181c83c on +0x998, tests +0xc | I |
| 0x70000a8b30 | returns the +0xfd0 member when non-null, else 0 | I |
| 0x70000a8b90 | returns the +0xfd0 member when non-null, else 0 | I |
| 0x70000a8bf0 | returns the +0xfd0 member when non-null, else 0 | I |
| 0x70000a8c60 | returns the +0xfd0 member when non-null, else 0 | I |
| 0x70000a8cc0 | returns the +0xfd0 member when non-null, else 0 | I |
| 0x70000a8d20 | returns the +0xfd0 member when non-null, else 0 | I |
| 0x70000a8d80 | range-tests option 1 minus 0x23 against 0x59 | I |
| 0x70000a8dd0 | returns whether global option 0 equals 2 | I |
| 0x70000a8df0 | range-tests option 1 minus 0x83 against 3 | I |
| 0x70000a8e40 | range-tests option 1 minus 0x7d against 3 | I |
| 0x70000a8e90 | when option 0x13 is 4, runs further attribute checks | I |
| 0x70000a8ef0 | returns whether global option 0x13 equals 4 | I |
| 0x70000a8f20 | range-tests option 1 minus 0x87 against 0x12 | I |
| 0x70000a8f70 | branches on options 1 and 2 then 115 further ops | I |
| 0x70000a9180 | float routine: subtract and fused multiply-add, returns vector | I |
| 0x70000a9360 | gathers +0x818 state then tails f_70000a94e0 | I |
| 0x70000a9420 | reads the +0x6b8 member then tails f_70000a94e0 | I |
| 0x70000a94e0 | large builder calling f_70013f1090 and f_70013f1050 with option reads | I |
| 0x70000a98f0 | loads +0x818 pointer then tails f_70000a99e0 | I |
| 0x70000a99e0 | large builder storing float 0x3ec70000, calls f_70013f1090 | I |
| 0x70000a9dc0 | reads +0x818, calls f_70000c4290 then f_70000a94e0 | I |
| 0x70000a9ee0 | forwards x2/x3 arguments to f_70000a94e0 with flag 1 | I |
| 0x70000a9f50 | flag test then calls several f_70006e* helpers | I |
| 0x70000aa160 | reads option 0 then calls f_70001db950 and f_70001f53dc | I |
| 0x70000aa260 | returns whether option 0 is 8 or 3 | I |
| 0x70000aa290 | manager +0x18c guard then tails f_70000b1e64 with member | I |
| 0x70000aa2e0 | calls f_7001824c18(0xf,2) then releases the cxa guard | C |
| 0x70000aa500 | tests f_70000aa3f0 byte then forwards to f_70000aa540 | I |
| 0x70000aa530 | returns 0 constant | I |
| 0x70000aa540 | reads options 0x3f and 0x13, compares with less-or-equal | I |
| 0x70000aa5f0 | reads +0x128 member and calls f_7000d1b870/f_7000a6d050 | I |
| 0x70000aa6e0 | compares attribute 0x8d with 2, returns 0 or 8 | I |
| 0x70000aa760 | returns whether attribute 0x8d of the +0x680 record is 2 | I |
| 0x70000aa790 | returns whether attribute 0x8d of the +0x680 record is 2 | I |
| 0x70000aa7c0 | returns whether attribute 0x8d of the +0x680 record is zero | I |
| 0x70000aa7f0 | returns whether attribute 0x8d of the +0x680 record is 1 | I |
| 0x70000aa820 | compares the f_70000a8770 result with 1 then 2 | I |
| 0x70000aa860 | returns whether the f_70000a8770 result equals 3 | I |
| 0x70000aa880 | manager +0x18c guard then compares f_70000a8770 result | I |
| 0x70000aa8d0 | returns whether global option 4 equals 3 | I |
| 0x70000aa8f0 | returns bit 0 of +0xa8 gated by the +0x125 byte | I |
| 0x70000aa920 | reads f_7000d1cd78's +0x125 flag then bit 0 of +0xa8 | I |
| 0x70000aa960 | reads bit 0 of +0xa8 behind the +0x20 object | I |
| 0x70000aa990 | f_7000d1cd98 variant reading +0x125 then bit 0 of +0xa8 | I |
| 0x70000aa9d0 | reads +0x128, looks up f_7000d1e7d0, checks +0x125 | I |
| 0x70000aaa20 | checks the +0xea0+0x28 flag then calls f_70017a0bf0 | I |
| 0x70000aaae0 | returns inverted bit 0 of the global +0xa8 flags | I |
| 0x70000aab00 | tests global +0xa8 for nonzero and against x0 | I |
| 0x70000aab20 | returns whether global option 0x13 equals 3 | I |
| 0x70000aab50 | checks option 0x13 is 4, then compares option 8 | I |
| 0x70000aabb0 | returns whether global option 8 is 0 | I |
| 0x70000aabd0 | returns whether global option 0x61 reaches 0x6a4 | I |
| 0x70000aabf0 | lazy init via __cxa_guard_acquire then dispatches vtable +0x160 | C |
| 0x70000aad00 | returns 0 constant | I |
| 0x70000aad10 | returns 0 constant | I |
| 0x70000aad20 | returns 0 constant | I |
| 0x70000aad30 | returns 1 constant | I |
| 0x70000aad40 | tests attribute 0x25 of the +0x18/+0x10 object for zero | I |
| 0x70000aad70 | returns whether attribute 0xc of the +0x680 record is zero | I |
| 0x70000aada0 | reads attribute 0x2d then evaluates f_70002e2348/f_700028e790 | I |
| 0x70000aaea0 | when option 0 equals 3, calls f_70000aada0 and f_70018688e4 | I |
| 0x70000ab000 | tests the f_700024c084 result against 4, 6, 2, 8 | I |
| 0x70000ab030 | returns 0 constant | I |
| 0x70000ab040 | returns 1 constant | I |
| 0x70000ab050 | tests the +0x998 field of the +0x18/+0x10 object | I |
| 0x70000ab0a0 | returns 0 constant | I |
| 0x70000ab0b0 | passes +0x6f8 member and a stack int to f_70017afb70 | I |
| 0x70000ab150 | passes +0x6f8 to f_70017afb70, then reads an option | I |
| 0x70000ab210 | passes the +0x6f8 member and a stack int to f_70017afb70 | I |
| 0x70000ab2b0 | checks the +0x750 handle via f_70017a0d80 then 117 ops | I |
| 0x70000ab4f0 | returns float constant 1.0 | I |
| 0x70000ab500 | reads two ints at +0x5b0 and calls f_70002310a4 | I |
| 0x70000ab6c0 | reads two floats at +0x14 and calls f_7001687d50 | I |
| 0x70000ab760 | builds a float from x0&1 with -1/3 constants | I |
| 0x70000ab7f0 | tests f_70000bb414(0x2d) then tails f_70000ab920/aba40 | I |
| 0x70000ab920 | reads index at +0x8 and tests 1<<index against 0x1ffff | I |
| 0x70000aba40 | tests index at +0x8 in range 0xd..0x16, calls f_7001671d94 | I |
| 0x70000abb0c | returns float from table +0x178 by index, 0.25 above 8 | I |
| 0x70000abb2c | zeroes 0x38 bytes of x0 then fills it; writes +0x3a | I |
| 0x70000abf10 | stores the argument at +0xc and a range flag at +0x39 | I |
| 0x70000abf2c | constructs the +0xa61c sub-object then tails f_70005e6830 | I |
| 0x70000ac130 | large top-level routine looping f_7000d9ae9c and f_70001559e8 | I |
| 0x70000acd58 | looks up records 0x39 and 0x49, then frees +0x97d8 | I |
| 0x70000aced0 | allocates a 0xc190-byte object, constructs members, tails f_7000d820d0 | C |
| 0x70000acf4c | constructs members at +0xc140 and +0x97e8, tails f_7000d820d0 | I |
| 0x70000acfac | frees the +0xf18 member then runs the long destructor | C |
| 0x70000af180 | reads +0x678 pointer and calls f_70000b2000/f_70000b3d20 | I |
| 0x70000af320 | reads +0x678 then evaluates f_7000a57f40 and f_7000a58368 | I |
| 0x70000af560 | large routine ending in tail f_700144b7fc | I |
| 0x70000afc90 | on the x2 flag calls f_70000a7360/f_70000a7720, returns bool | I |
| 0x70000afda0 | memsets a 0x96cc-byte region then fills it via f_7000262b68 | C |
| 0x70000b0d40 | memsets the +0x26c4 region and clears +0xc0 | C |
| 0x70000b0fd0 | zeroes vectors then calls f_700034a078 and f_7000155218 | I |
| 0x70000b1190 | checks the counter at +0x97d0 then tails f_70002449ec | I |
| 0x70000b1350 | large update calling f_700135c7e4/f_700135c2b0 and f_70000c1230 | I |
| 0x70000b1dc4 | allocates a 0x264-byte array at +0x97d8 and constructs it | C |
| 0x70000b1e50 | frees the pointer stored at +0x97d8 | C |
| 0x70000b1e64 | indexes the +0x97d8 array with a 0x44-byte stride | I |
| 0x70000b1ef0 | calls f_70005e8834 with id 0x3a then f_70005e6b40 | I |
| 0x70000b1f40 | maps argument x1 into the 0x16..0x1f and 9 ranges | I |
| 0x70000b1f60 | tests f_700143bf44 with ids 0xc364 and 0xc377 | I |
| 0x70000b1fa0 | zeroes the +0x268 field then dispatches f_7001350530 | I |
| 0x70000b2000 | branches on +0x8 being 4 or 2, calls f_70000b3d20 | I |
| 0x70000b2120 | branches on field +0x8 (4 or 2) then calls f_70000b3d20 | I |
| 0x70000b2220 | iterates the +0x678 list calling f_700025c004/f_700025ff30 | I |
| 0x70000b23f4 | large routine calling f_70016703f0, f_7001664f40 and f_7001667c80 | I |
| 0x70000b2a10 | memsets then walks f_70000b2000 results, tails f_7000d4bcc8 | C |
| 0x70000b3be8 | calls f_70005e8834 and f_70005e6b40 with id 0x63 | I |
| 0x70000b3c60 | looks up the +0x6a8 object, calls f_700033954c on +0x32a0 | I |
| 0x70000b3cb0 | returns f_700033954c's +0xd0 member from the +0x6a8 object | I |
| 0x70000b3d20 | reads the size fields at +0xc and clamps an index to 7 | I |
| 0x70000b3f20 | returns this+0xc29 pointer | I |
| 0x70000b3f30 | returns this+0xc29 pointer | I |
| 0x70000b3f40 | returns this+0xc29 pointer | I |
| 0x70000b3f50 | returns this+0xc29 pointer | I |
| 0x70000b3f60 | returns this+0xc29 pointer | I |
| 0x70000b3f70 | returns this+0xc29 pointer | I |
| 0x70000b3f80 | returns this+0xc29 pointer | I |
| 0x70000b3f90 | returns this+0xc29 pointer | I |
| 0x70000b3fa0 | returns this+0xc29 pointer | I |
| 0x70000b3fb0 | returns whether the low byte of x0 is in 1..6 | I |
| 0x70000b3fd0 | returns whether the low byte of x0 is below 5 | I |
| 0x70000b3fe0 | bit-tests mask 0x252 for byte values from 0xa | I |
| 0x70000b4000 | bit-tests mask 0x928 for byte values from 0xc | I |
| 0x70000b4020 | bit-tests mask 0x170 for byte values from 9 | I |
| 0x70000b4040 | bit-tests mask 0xe0000 for byte values from 0x14 | I |
| 0x70000b4060 | returns whether x0 is in the 0xe..0x15 range | I |
| 0x70000b4070 | returns the inverted flag when f_70000a7fa0 is false | I |
| 0x70000b40b0 | short-circuits to 1 on f_70000a7fa0, else compares a byte | I |
| 0x70000b4120 | compares x0's low byte with the byte behind +0x7d0 | I |
| 0x70000b4190 | when x0 is negative, checks the +0x728 object's +0x1730 | I |
| 0x70000b4200 | combines f_70000a7fa0 and f_70000a7360 into a bool | I |
| 0x70000b4260 | combines f_70000a7fa0 and f_70000a7360, then compares a field | I |
| 0x70000b42d0 | combines f_70000a7fa0 and f_70000a7360, then compares a field | I |
| 0x70000b4340 | combines f_70000a7fa0 and f_70000a7360, then compares a field | I |
| 0x70000b43b0 | reads +0x128 from f_7000d1cd98 then compares the lookups | I |
| 0x70000b4430 | checks f_70000a7fa0 then compares f_70000a8190's result | I |
| 0x70000b44b0 | guards on f_70000a7fa0 and a bit-7 flag, returns 0 | I |
| 0x70000b4540 | tests f_70000a7fa0 then a record attribute | I |
| 0x70000b4590 | returns 0 constant | I |
| 0x70000b45a0 | returns whether attribute 0x1d is zero | I |
| 0x70000b45c0 | loops f_70000b6b84 while true, ends tailing f_70000a7fa0 | I |
| 0x70000b4660 | loops f_70000b6b84 then tests attribute 0x71 | I |
| 0x70000b4720 | loops f_70000b6b84 then tests attribute 0x71 | I |
| 0x70000b47a0 | guards on f_70000a7fa0 and bit-7 with a f_70000b6b84 loop | I |
| 0x70000b4870 | when x0 is 5, tests f_70000a77f0 and an attribute | I |
| 0x70000b48e0 | when x0 is 5, tests f_70000a77f0 and an attribute | I |
| 0x70000b4950 | returns 0 unless f_70000a7fa0 and the bit-7 flag hold | I |
| 0x70000b49e0 | ORs f_70000a8df0/f_70000a8f20, then reads option 0x4e | I |
| 0x70000b4a30 | returns whether attribute 0x32 of the +0x680 record is 1 | I |
| 0x70000b4a60 | combines f_70000a86a0/f_70000a8ef0 tests, returns a low byte | I |
| 0x70000b4ad4 | loads the vtable pointer and forwards to f_70000b4b4c with x2 | I |
| 0x70000b4b4c | calls through vtable +0x10 then runs 306 further ops | I |
| 0x70000b4fb0 | loads the vtable and forwards x2 to f_70000b4b4c | I |
| 0x70000b5020 | loads the vtable and forwards x2 to f_70000b4b4c | I |
| 0x70000b5090 | loads the vtable and forwards x2 to f_70000b4b4c | I |
| 0x70000b5100 | loads the vtable and forwards x2 to f_70000b4b4c | I |
| 0x70000b5170 | zeroes a vector then forwards x2 to f_70000b4b4c | I |
| 0x70000b51fc | loads the vtable and forwards x2 to f_70000b4b4c | I |
| 0x70000b5274 | loads the vtable and forwards x2 to f_70000b4b4c | I |
| 0x70000b52e4 | loads the vtable and forwards x3 to f_70000b4b4c | I |
| 0x70000b535c | loads the vtable and forwards x2 and x3 to f_70000b4b4c | I |
| 0x70000b53d4 | forwards to vtable slot 0x1d8 when +0's slot-0 check passes | I |
| 0x70000b5444 | forwards to vtable slot 0x1e0 when +0's slot-0 check passes | I |
| 0x70000b54b4 | forwards to vtable slot 0x60 when +0's slot-0 check passes | I |
| 0x70000b552c | forwards to vtable slot 0x68 when +0's slot-0 check passes | I |
| 0x70000b5588 | forwards to vtable slot 0x70 when +0's slot-0 check passes | I |
| 0x70000b5600 | forwards to vtable slot 0x110 when +0's slot-0 check passes | I |
| 0x70000b5678 | forwards to vtable slot 0x118 when +0's slot-0 check passes | I |
| 0x70000b56d0 | forwards to vtable slot 0x248 when +0's slot-0 check passes | I |
| 0x70000b572c | forwards to vtable slot 0x250 when +0's slot-0 check passes | I |
| 0x70000b579c | forwards to vtable slot 0x2e8 when +0's slot-0 check passes | I |
| 0x70000b57f8 | forwards to vtable slot 0x2f0 when +0's slot-0 check passes | I |
| 0x70000b5854 | forwards to vtable slot 0x2f8 when +0's slot-0 check passes | I |
| 0x70000b58b0 | forwards to vtable slot 0x300 when +0's slot-0 check passes | I |
| 0x70000b590c | forwards to vtable slot 0x308 when +0's slot-0 check passes | I |
| 0x70000b5964 | forwards to vtable slot 0x310 when +0's slot-0 check passes | I |
| 0x70000b59bc | forwards to vtable slot 0x318 when +0's slot-0 check passes | I |
| 0x70000b5a14 | forwards to vtable slot 0x30 when +0's slot-0 check passes | I |
| 0x70000b5a84 | forwards to vtable slot 0x3a8 when +0's slot-0 check passes | I |
| 0x70000b5b0c | forwards to vtable slot 0x3b0 when +0's slot-0 check passes | I |
| 0x70000b5b78 | forwards to vtable slot 0x128 when +0's slot-0 check passes | I |
| 0x70000b5bd8 | forwards to vtable slot 0x130 when +0's slot-0 check passes | I |
| 0x70000b5c38 | forwards to vtable slot 0x160 when +0's slot-0 check passes | I |
| 0x70000b5c98 | forwards to vtable slot 0xa8 when +0's slot-0 check passes | I |
| 0x70000b5cf8 | forwards to vtable slot 0xb0 when +0's slot-0 check passes | I |
| 0x70000b5d58 | forwards to vtable slot 0xb8 when +0's slot-0 check passes | I |
| 0x70000b5db8 | forwards to vtable slot 0x168 when +0's slot-0 check passes | I |
| 0x70000b5e18 | forwards to vtable slot 0x170 when +0's slot-0 check passes | I |
| 0x70000b5e78 | forwards to vtable slot 0x10 when +0's slot-0 check passes | I |
| 0x70000b5ed8 | forwards to vtable slot 0x20 when +0's slot-0 check passes | I |
| 0x70000b5f38 | forwards to vtable slot 0x320 when +0's slot-0 check passes | I |
| 0x70000b5f90 | forwards to vtable slot 0x2a8 when +0's slot-0 check passes | I |
| 0x70000b5fe8 | forwards to vtable slot 0x2b0 when +0's slot-0 check passes | I |
| 0x70000b6040 | forwards to vtable slot 0x2b8 when +0's slot-0 check passes | I |
| 0x70000b6098 | forwards to vtable slot 0x1e8 when +0's slot-0 check passes | I |
| 0x70000b60f0 | forwards to vtable slot 0x80 when +0's slot-0 check passes | I |
| 0x70000b616c | forwards to vtable slot 0x78 when +0's slot-0 check passes | I |
| 0x70000b61e8 | forwards to vtable slot 0xc0 when +0's slot-0 check passes | I |
| 0x70000b6264 | forwards to vtable slot 0xc8 when +0's slot-0 check passes | I |
| 0x70000b62bc | forwards to vtable slot 0x138 when +0's slot-0 check passes | I |
| 0x70000b6338 | forwards to vtable slot 0x140 when +0's slot-0 check passes | I |
| 0x70000b6398 | forwards to vtable slot 0x148 when +0's slot-0 check passes | I |
| 0x70000b63f8 | forwards to vtable slot 0x150 when +0's slot-0 check passes | I |
| 0x70000b6458 | forwards to vtable slot 0x158 when +0's slot-0 check passes | I |
| 0x70000b64d4 | forwards to vtable slot 0x338 when +0's slot-0 check passes | I |
| 0x70000b6550 | forwards to vtable slot 0x330 when +0's slot-0 check passes | I |
| 0x70000b65cc | forwards to vtable slot 0x178 when +0's slot-0 check passes | I |
| 0x70000b662c | forwards to vtable slot 0x180 when +0's slot-0 check passes | I |
| 0x70000b66a0 | forwards to vtable slot 0x188 when +0's slot-0 check passes | I |
| 0x70000b6700 | forwards to vtable slot 0x190 when +0's slot-0 check passes | I |
| 0x70000b6758 | forwards to vtable slot 0x198 when +0's slot-0 check passes | I |
| 0x70000b67b0 | forwards to vtable slot 0x1a0 when +0's slot-0 check passes | I |
| 0x70000b6808 | forwards to vtable slot 0x1a8 when +0's slot-0 check passes | I |
| 0x70000b6860 | forwards to vtable slot 0x1b0 when +0's slot-0 check passes | I |
| 0x70000b68b8 | forwards to vtable slot 0x1b8 when +0's slot-0 check passes | I |
| 0x70000b6910 | forwards to vtable slot 0x38 when +0's slot-0 check passes | I |
| 0x70000b6984 | forwards to vtable slot 0x40 when +0's slot-0 check passes | I |
| 0x70000b69e4 | forwards to vtable slot 0x48 when +0's slot-0 check passes | I |
| 0x70000b6a44 | forwards to vtable slot 0x328 when +0's slot-0 check passes | I |
| 0x70000b6a9c | forwards to vtable slot 0xd0 when +0's slot-0 check passes | I |
| 0x70000b6b10 | forwards to vtable slot 0xd8 when +0's slot-0 check passes | I |
| 0x70000b6b84 | forwards to vtable slot 0xe0 when +0's slot-0 check passes | I |
| 0x70000b6bdc | forwards to vtable slot 0xe8 when +0's slot-0 check passes | I |
| 0x70000b6c34 | forwards to vtable slot 0xf0 when +0's slot-0 check passes | I |
| 0x70000b6c8c | forwards to vtable slot 0xf8 when +0's slot-0 check passes | I |
| 0x70000b6ce4 | forwards to vtable slot 0x100 when +0's slot-0 check passes | I |
| 0x70000b6d44 | forwards to vtable slot 0x88 when +0's slot-0 check passes | I |
| 0x70000b6da4 | forwards to vtable slot 0x358 when +0's slot-0 check passes | I |
| 0x70000b6e04 | forwards to vtable slot 0x360 when +0's slot-0 check passes | I |
| 0x70000b6e5c | forwards to vtable slot 0x368 when +0's slot-0 check passes | I |
| 0x70000b6eb4 | forwards to vtable slot 0x370 when +0's slot-0 check passes | I |
| 0x70000b6f0c | forwards to vtable slot 0x290 when +0's slot-0 check passes | I |
| 0x70000b6f64 | forwards to vtable slot 0x298 when +0's slot-0 check passes | I |
| 0x70000b6fbc | forwards to vtable slot 0x2a0 when +0's slot-0 check passes | I |
| 0x70000b7014 | forwards to vtable slot 0x270 when +0's slot-0 check passes | I |
| 0x70000b706c | forwards to vtable slot 0x278 when +0's slot-0 check passes | I |
| 0x70000b70c4 | forwards to vtable slot 0x280 when +0's slot-0 check passes | I |
| 0x70000b711c | forwards to vtable slot 0x288 when +0's slot-0 check passes | I |
| 0x70000b7174 | forwards to vtable slot 0x260 when +0's slot-0 check passes | I |
| 0x70000b71cc | forwards to vtable slot 0x268 when +0's slot-0 check passes | I |
| 0x70000b7224 | forwards to vtable slot 0x120 when +0's slot-0 check passes | I |
| 0x70000b727c | forwards to vtable slot 0x1f0 when +0's slot-0 check passes | I |
| 0x70000b72d4 | forwards to vtable slot 0x1f8 when +0's slot-0 check passes | I |
| 0x70000b732c | forwards to vtable slot 0x200 when +0's slot-0 check passes | I |
| 0x70000b738c | forwards to vtable slot 0x208 when +0's slot-0 check passes | I |
| 0x70000b73e4 | forwards to vtable slot 0x210 when +0's slot-0 check passes | I |
| 0x70000b7444 | forwards to vtable slot 0x218 when +0's slot-0 check passes | I |
| 0x70000b74a4 | forwards to vtable slot 0x220 when +0's slot-0 check passes | I |
| 0x70000b7504 | forwards to vtable slot 0x228 when +0's slot-0 check passes | I |
| 0x70000b7564 | forwards to vtable slot 0x230 when +0's slot-0 check passes | I |
| 0x70000b75c4 | forwards to vtable slot 0x238 when +0's slot-0 check passes | I |
| 0x70000b7638 | forwards to vtable slot 0x240 when +0's slot-0 check passes | I |
| 0x70000b7698 | forwards to vtable slot 0x350 when +0's slot-0 check passes | I |
| 0x70000b770c | forwards to vtable slot 0x2c0 when +0's slot-0 check passes | I |
| 0x70000b7764 | forwards to vtable slot 0x2c8 when +0's slot-0 check passes | I |
| 0x70000b77bc | forwards to vtable slot 0x2d0 when +0's slot-0 check passes | I |
| 0x70000b7830 | forwards to vtable slot 0x2d8 when +0's slot-0 check passes | I |
| 0x70000b7888 | forwards to vtable slot 0x2e0 when +0's slot-0 check passes | I |
| 0x70000b78e0 | forwards to vtable slot 0x378 when +0's slot-0 check passes | I |
| 0x70000b7938 | forwards to vtable slot 0x380 when +0's slot-0 check passes | I |
| 0x70000b7990 | forwards to vtable slot 0x388 when +0's slot-0 check passes | I |
| 0x70000b79f0 | forwards to vtable slot 0x390 when +0's slot-0 check passes | I |
| 0x70000b7a48 | forwards to vtable slot 0x398 when +0's slot-0 check passes | I |
| 0x70000b7aa4 | forwards to vtable slot 0x340 when +0's slot-0 check passes | I |
| 0x70000b7afc | forwards to vtable slot 0x348 when +0's slot-0 check passes | I |
| 0x70000b7b54 | forwards to vtable slot 0x18 when +0's slot-0 check passes | I |
| 0x70000b7bac | forwards to vtable slot 0x90 when +0's slot-0 check passes | I |
| 0x70000b7c04 | forwards to vtable slot 0x98 when +0's slot-0 check passes | I |
| 0x70000b7c64 | forwards to vtable slot 0xa0 when +0's slot-0 check passes | I |
| 0x70000b7cc4 | forwards to vtable slot 0x3a0 when +0's slot-0 check passes | I |
| 0x70000b938c | guarded wmemchr: returns 1 when x1==3,x2==2 and value absent | C |
| 0x70000bb41c | builds a 0x68-byte-element container, begin/end at +0x158 | I |
| 0x70000bb658 | same container build, begin/end pair stored at +0x160 | I |
| 0x70000bb990 | selects +0x158 or +0x160 using flag [+0x38]+0x18 | I |
| 0x70000bb9e4 | returns bool [+0x48]+0x2e, false when pointer null | I |
| 0x70000bba04 | returns bool [+0x78]+0x3a, false when pointer null | I |
| 0x70000bba24 | tests state word [+0xb0]+0x10c against 5 | I |
| 0x70000bba54 | tests pointer +0xc0+(x1&3)*8 non-zero | I |
| 0x70000bba6c | tests pointer +0x100+abs(x1)%4*8 non-zero | I |
| 0x70000bba90 | tests float [+0x148]+0x2c <= -42.0 | I |
| 0x70000bbab8 | tests pointer +0x158+(int32)x1*8 non-zero | I |
| 0x70000bbad0 | returns second of pair +0x148/+0x150 when +0x2c above -42.0 | I |
| 0x70000bbb44 | reads signed 16-bit value through +8 pointer, honours +0 | I |
| 0x70000bbb60 | decodes handle at +8 via table 0x7002cb39e8, compares +0xb | I |
| 0x70000bbce0 | calls f_70000a8ef0 then compares [0x7003aeb728+0xa8] with arg | I |
| 0x70000bbd60 | compares arg with globals 0x7002b14058/5c, calls f_70000bbe50 | I |
| 0x70000bbe50 | large state update driving f_700183e8e0 and f_70000bc9a0 paths | I |
| 0x70000bc860 | reads 0x7002b13f70/0x7002b14058, runs one f_70000bbe50 update | I |
| 0x70000bc9a0 | jump-table dispatch on (x0-1) over 0x44 cases | I |
| 0x70000bcda0 | if global 0x7003ab5f40 set, loops f_7000944008 and f_70000bbe50 | I |
| 0x70000bce30 | if global 0x7003ab5f40 set, runs f_70000bbe50 with two args | I |
| 0x70000bcedc | iterates ids 0x21 and 0x20 calling f_70000bbd60, f_70000bc860 | I |
| 0x70000bd2f8 | allocates a 0x40-byte object, constructs it, stores at 0x7002b140d8 | C |
| 0x70000bd32c | frees the global at 0x7002b140d8 and clears it | C |
| 0x70000bd370 | initialises +0..+0x3c to -1/0, tail f_70000bd3a8 if arg | I |
| 0x70000bd3a8 | constructs, then evaluates 12 clamped weights f_70013f1050 | I |
| 0x70000bdb88 | evaluates 18 clamped weights f_70013f1050 with 0.332/0.5/4.0 | I |
| 0x70000be0bc | large builder: 8x f_700183e8e0 then f_70000be8e0 over +0x698 | I |
| 0x70000be8e0 | queries f_700181cac4 then reads the 16-bit field at +0x130 | I |
| 0x70000bea2c | looks up f_70001b1ffc on 0x7002b14a60+8, reads +0x30c | I |
| 0x70000bebe4 | guarded getter for static 0x7002b14f0, built by f_70000bec3c | C |
| 0x70000bec3c | guarded init: static 0x7002b14e0 becomes a self-linked sentinel | C |
| 0x70000beca0 | clears the flag at arg2+0 then updates [x23+0x1730] state | I |
| 0x70000beef0 | if [0x7002b14a60+0x1730] set, compares 0x7003aeb818 and calls f_70000beca0 | I |
| 0x70000bf090 | saves 8 vector regs, 7x f_7001657330, then calls f_70000beca0 | I |
| 0x70000bf600 | checks [x21+0x31e0] with f_70003a7dcc then calls f_70000beca0 | I |
| 0x70000bf794 | tries f_70000beca0(this,-1,0), else tail f_70000bf600 | I |
| 0x70000bf7c0 | reads +0x300/+0x310 state words, calls f_70000de8094 and f_700165b6d8 | I |
| 0x70000bfa6c | tests +0x300==1 and +0x310==2, masks +0x30c with ~1 | I |
| 0x70000bfbf0 | returns 0 without arg, else tests f_70003488c8(x1)+0x300==1 | I |
| 0x70000bfdf8 | reads [x1+0x60]+0x1728, filters via f_70000bfbf0 and +0x80+0x18 | I |

</details>
<details>
<summary>0x70000c0000 – 0x70000fffff · 403 functions</summary>

| Address | Role | Tag |
|---|---|---|
| 0x70000c036c | writes -1/0 into a 16-byte record, tail-calls f_70005e6830 | I |
| 0x70000c0424 | dispatches on [0x700227e6a8]+0x1730 state over 16 cases | I |
| 0x70000c06b8 | returns 0 when [x0+4] is -1, else tail f_70001b1f50 | I |
| 0x70000c06e0 | returns 0 when [x0+8] is -1, else f_70001c7360(+0x3210) | I |
| 0x70000c0744 | copies [x20+0x40] into x19+4 when f_70003488a8 passes | I |
| 0x70000c0814 | guards on [x0+0xc], calls f_70002310a4, f_70000c0744, f_70000c0994 | I |
| 0x70000c0994 | writes 3 at x1, resolves [x0+4], calls f_70000c0aa4 | I |
| 0x70000c0aa4 | reads +0x170/+0x148/+0x192 and calls f_700146a85c, f_7001442e18 | I |
| 0x70000c0e04 | empty stub that returns immediately | H |
| 0x70000c0e10 | returns early when [0x700227e8d8] set, else rebuilds 0x660 state | I |
| 0x70000c1230 | packs a two-field record, collects matching listeners into caller buffer | I |
| 0x70000c12d0 | handles event 0x289: reads 0x700227e8f0/0x8e8, tails f_700055a810 | I |
| 0x70000c13e0 | packs record type 3 and walks the 0x660 and 0x1e8 tables | I |
| 0x70000c1890 | searches the +0x8 array (count +0x28) for x1, returns -1.0f | I |
| 0x70000c190c | resolves [this+0x18]+index via f_70001b202c, then calls f_70000c19d0 | I |
| 0x70000c19d0 | clears [x1+0x28], evaluates [x0+0x60] weights, calls f_70000beef0 | I |
| 0x70000c1c60 | compares a timer against 0x44770000 and 0x461c0000 constants | I |
| 0x70000c1f5c | shifts a bitmask from [x0+0x30]+0 by bit index, calls f_70002179d0 | I |
| 0x70000c22d0 | tests bytes +0x32c/+0x32d of [x0+0x70], calls f_70013f7280 | I |
| 0x70000c2490 | updates +0x300/+0x358 timing fields via f_70001b202c, f_700017fa50 | I |
| 0x70000c28f0 | memsets a work record then calls f_70000c2d48, f_70000c0e10, f_70000c2c14 | C |
| 0x70000c2bf0 | tail f_70002056d0 with this+0x1c8 after f_7000d1cd98 | I |
| 0x70000c2c14 | guards on [this+0x60], calls f_70003497ac then f_70000c22d0, f_70000c2490 | I |
| 0x70000c2d48 | zeros 16 bytes then fills +0xc/+0x10 from f_70001b20fc | I |
| 0x70000c2edc | clamps index x1 against the +0x28 count, returns array element | I |
| 0x70000c2f60 | searches the +0x8 array for x1, returns 991.0f when absent | I |
| 0x70000c2ff0 | searches the +0x8 array for x1, returns -1.0f when absent | I |
| 0x70000c3070 | searches the +0x8 array for x1, returns 991.0f when absent | I |
| 0x70000c3100 | writes -1.0f at x1 then searches the +0x8 array | I |
| 0x70000c31c8 | allocates 0x1f8 bytes, calls f_70000c577c, sets fields, tail f_70005e6830 | C |
| 0x70000c3318 | frees and clears global 0x7002b13f10, tail f_70005e69d0 | C |
| 0x70000c338c | copies 0x170 bytes, clears +0x1f1, calls f_70000c28f0 | C |
| 0x70000c348c | clears +0x1f1 and resets 0x8e0/0x8e8/0x8f0 to -1.0f | I |
| 0x70000c34dc | calls f_700055a810(1) then resets the 0x70022b0440 record | I |
| 0x70000c3530 | packs x2 into a record, filters +0x1c8 listeners, calls f_70002179f0 | I |
| 0x70000c36e0 | packs args into a record, collects matching listeners into caller buffer | I |
| 0x70000c3780 | clamps two args to 0..7, returns listener matching record type 2 | I |
| 0x70000c38a0 | packs record type 3, filters +0x1c8 listeners, calls f_700032be6c | I |
| 0x70000c3a00 | packs record type 3, filters +0x1c8 listeners, calls f_700032be98 | I |
| 0x70000c3b60 | gated on 0x7003aeb818+0x18 <= 2, dispatches on [x20+0x300] bits | I |
| 0x70000c41a0 | packs a type 3 record, filters listeners, calls f_7000329ebc | I |
| 0x70000c4290 | packs record type 3, filters +0x1c8 listeners, calls f_700032be6c | I |
| 0x70000c43f0 | builds a filter record from x1, collects matching listeners | I |
| 0x70000c44b0 | clamps x1 to 7, filters listeners, returns a compare flag | I |
| 0x70000c4580 | clamps x1 to 7, packs record, filters listeners, returns match | I |
| 0x70000c4650 | packs record type 3, collects matching listeners, returns match count | I |
| 0x70000c4720 | packs record type 0x10, collects matching listeners up to 4 | I |
| 0x70000c47f0 | packs record type 3, filters +0x1c8 listeners, calls f_700032a218 | I |
| 0x70000c4940 | packs record type 3, filters +0x1c8 listeners, calls f_700032a218 | I |
| 0x70000c4a90 | packs record type 3, filters listeners, calls f_700032be6c five times | I |
| 0x70000c51a4 | stores x1 at object+0 then calls f_70000c51c0 | I |
| 0x70000c51c0 | updates analyzer state, reads count +0x74, calls f_7000329ecc | I |
| 0x70000c5390 | wrapper: calls f_70000c51c0 then f_70005e6b40 | I |
| 0x70000c544c | tests flags at [x0], frees object via tail free | C |
| 0x70000c5524 | vtable slot 2 factory: allocates 0x10 bytes, calls f_70000c190c | I |
| 0x70000c566c | requests size 0x141 with flag 6 from f_70005e6830 | I |
| 0x70000c5700 | requests 0x141 and 0x11d blocks from f_70005e69d0 | I |
| 0x70000c5790 | copies 0x170 bytes to result+0x168 after f_70000bb658 | C |
| 0x70000c57cc | operator new 0x90, stores field +0x10 and clears +0x40 | I |
| 0x70000c5834 | zeroes +0x8/+0x10/+0x14/+0x1c/+0x40 and writes two words at [x8+0x8] | I |
| 0x70000c586c | destructor: frees pointer at object+0 when non-null | C |
| 0x70000c587c | calls f_70002803f0 and stores result at +0x8 | I |
| 0x70000c58d0 | reanalyses pitch: f_70000b706c/b70c4/c5bd8, sets +0x38 | I |
| 0x70000c5bd8 | reads +0xa0 object and its +0x118, scores via f_70000c9b7c | I |
| 0x70000c5d0c | stores rotated count at +0x30 after f_70000a8310 | I |
| 0x70000c5f88 | pitch re-analysis branch with base +0x818, calls f_70000bd358 | I |
| 0x70000c6124 | large analyzer update with float compares, calls f_70001520bc | I |
| 0x70000c6ba4 | returns float at +0x9c of the +0x7d0 record | I |
| 0x70000c6c1c | returns float at +0x1c of the +0x7d0 record | I |
| 0x70000c6c94 | predicate: f_7000280404 then f_70000aa6c0 after f_70002803f0 | I |
| 0x70000c6cf8 | compares float at +0xc with zero, calls f_70000a7360 | I |
| 0x70000c6e5c | returns +0x8 count when f_70000a7360 and f_70000a7870 pass | I |
| 0x70000c6f08 | sets state word at +0x8 to 9 | I |
| 0x70000c728c | advances word at +0x8 and tests float at table +0x28 | I |
| 0x70000c72c4 | converts +0x2c float pair using constant 0x3f000000 | I |
| 0x70000c73c4 | normalises floats to 0.5 baseline, returns three floats | I |
| 0x70000c75cc | mode-1 predicate over f_70000c76e4/c79c4 with c7fd0 fallback | I |
| 0x70000c76e4 | classifies by byte +0x10 and word +0x4 against constants | I |
| 0x70000c79c4 | threshold path from floats at +0x1c, gated by byte +0x10 | I |
| 0x70000c7fd0 | mirror of c79c4: float pair at +0x1c when +0x10 zero | I |
| 0x70000c8618 | dispatches on byte x1 up to 9, calls f_7000d1e798 | I |
| 0x70000c89d8 | reads pointer at +0x130 and forwards to f_70000c8a40 | I |
| 0x70000c8a40 | compacts an array with memmove, calls f_70000bba44/bb9c4 | I |
| 0x70000c9430 | scales floats to int then calls f_7000d1e7b8 | I |
| 0x70000c9b7c | max of two floats, then two loads at +0x8 | I |
| 0x70000c9f94 | pitcher sanity assert f_70000d5c38, stores float at +0x5c | C |
| 0x70000ca3c0 | returns floats gated on byte +0x1e of the +0x78 object | I |
| 0x70000ca4ec | pitch-reanalysis driver: +0x728 object to f_7000d1f640 | I |
| 0x70000cb970 | float comparison passing through f_70018c1360 and f_70018c1870 | I |
| 0x70000cc1d8 | compares value from +0x38 and calls f_70018c1870 | I |
| 0x70000cc4bc | zeros a 0x198-byte struct then clears +0x158 | C |
| 0x70000cc6f0 | AI pitch decision: ccb68, cd1ec, cd570 then choice log | C |
| 0x70000ccb68 | scores candidate pitches via f_70000a8220 and compares weights | I |
| 0x70000cd1ec | computes pitchout chance, logs {PITCHING-PITCHOUTCHANCE} | C |
| 0x70000cd570 | reads +0xb8 and +0x120, loads float at +0xfc | I |
| 0x70000cf634 | pitch-selection switchboard calling six sub-scorers | I |
| 0x70000cffd8 | clamps score against -6.0, calls f_700168850c | I |
| 0x70000d0934 | Weight2Chance: sinf/cosf maths with assert on bad weights | C |
| 0x70000d10c8 | chance estimate from float compare chains, returns four floats | I |
| 0x70000d13b4 | gates on word +0x354 then sinf/cosf angle maths | I |
| 0x70000d15bc | large decision routine calling f_70000d95b4 and f_70000d605c | I |
| 0x70000d2584 | setup then tail call to chance estimator f_70000d10c8 | I |
| 0x70000d306c | stores f_70000d10c8 result at +0x35c | I |
| 0x70000d3368 | large AI routine loading 0x3eaa0000, calls f_70001db950 | I |
| 0x70000d40e0 | reads +0x78 then calls f_70018881c0 and f_70018c1360 | I |
| 0x70000d48cc | pitcher-state check through assert f_70000d5c38 | C |
| 0x70000d4c34 | sets flag byte +0x64 when f_70000d4c64 returns true | I |
| 0x70000d4c64 | reads +0x120 and +0x38, calls f_70000d6c3c | I |
| 0x70000d605c | pitcher assert path then float maths | C |
| 0x70000d6440 | combines f_7000329c24 results, calls f_70000a8310 and f_70000b4430 | I |
| 0x70000d6914 | reads +0x120, adds 7 before float compare, calls f_70000d6c3c | I |
| 0x70000d6c3c | logs state with puts and returns a boolean flag | C |
| 0x70000d6e30 | summary computation over f_7000329c24 and f_700032acd0 | I |
| 0x70000d71dc | reads +0xa0 and calls f_7000d1cd78 | I |
| 0x70000d74c0 | builds and prints a message: memmove then puts | C |
| 0x70000d8c70 | checks counter +0x1910 against 1 then computes floats | I |
| 0x70000d8e70 | indexes a table by x1 and reads fields, no calls | I |
| 0x70000d9410 | reads table +0x1940[x1], returns rounded 1 or 2 | I |
| 0x70000d9570 | clamps table value at -0.5 for index x1 up to 4 | I |
| 0x70000d95b4 | returns four floats for index x2 when up to 4 | I |
| 0x70000d9770 | takes max of floats then calls f_70000d9a30 | I |
| 0x70000d9a30 | resumed continuation: dispatches on pc then float compares | I |
| 0x70000da7e8 | returns whether word +0xc equals 10, gated on +0x10 | I |
| 0x70000da8a4 | tests word +0xbc against 31 and 33 | I |
| 0x70000da9d4 | zero-fills 0xc361 bytes via f_7001443f10, stores pointer at +0x1e0 | I |
| 0x70000daba0 | takes min/abs of +0x104 and +0x108 then f_70014697cc | I |
| 0x70000db300 | calls f_70011a0300/60/38 then sets +0x1c | I |
| 0x70000dbc98 | reads +0x128 and calls f_7000d1f640 and f_7000d1cd78 | I |
| 0x70000dbf54 | uses f_7000238ef4 then calls f_700181a6bc | I |
| 0x70000dc528 | resets five state words from +0x13c to +0x150 | I |
| 0x70000dc540 | reads +0x728 pointer and returns a two-word result | I |
| 0x70000dc68c | indexes a table at +0x8 by count +0xa8 | I |
| 0x70000dcbb8 | virtual update gated on byte +0xac, tails f_70000dcd78 | I |
| 0x70000dcd78 | event handler: +0x728 object then f_700146f320 | I |
| 0x70000dd240 | allocates 0xa0 via f_7000238ef4 and reads +0xb4 | I |
| 0x70000ddae4 | queues an event on +0x128 object via f_70013f9b44 | I |
| 0x70000ddcb8 | forwards to +0x128 object, calls f_70001b20fc | I |
| 0x70000dddd4 | tests f_70000ddf80/ddff0 then calls f_70001b20fc | I |
| 0x70000ddf80 | predicate: +0x148 record has type 0 and non-null +0x10 | I |
| 0x70000ddff0 | predicate: +0x148 record has type 4 and non-null +0x10 | I |
| 0x70000de058 | reads +0x8 and posts via f_7000143cc88 | I |
| 0x70000de290 | checks word +0xbc in 39..40 then +0x1c equals 4 | I |
| 0x70000de4e8 | virtual slot 9 handler calling f_70001b219c and f_70000db300 | I |
| 0x70000de950 | reads +0x10, calls f_700181a6bc and f_700013f00ac | I |
| 0x70000deb00 | sets phase word +0x1c to 2 then calls f_70000dc6b0 | I |
| 0x70000df5e4 | sign-extends low halfword of x1, compares with 0x73 | I |
| 0x70000dfdc0 | reads +0x10 and +0x30 then calls f_7000186eac | I |
| 0x70000dffa0 | uses size 0xa5 via f_7000238ef4 then f_70000b6b84 | I |
| 0x70000e0e58 | string helper: strlen and memmove, buffer 0x2202 | C |
| 0x70000e1158 | requests 0x194 through f_70005e8834 then f_70005e6b40 | I |
| 0x70000e1c84 | constructs: zeroes +0x98/+0xac then tails f_70000e2268 | I |
| 0x70000e1d7c | allocates 0x20 bytes and initialises sub-object via f_70000c577c | C |
| 0x70000e2268 | requests 0x38 and 0x54 blocks from f_70005e6830 | I |
| 0x70000e238c | resets +0x10/+0x98/+0xc8 then dispatches vtable entry +0x40 | I |
| 0x70000e25b8 | clears [x8+0x720] then calls f_70000e277c | I |
| 0x70000e277c | requests 0x38, 0x54, 0x2b6 blocks from f_70005e69d0 | I |
| 0x70000e2868 | copies 0xa0 bytes then calls f_70000e238c with 0x14 | C |
| 0x70000e28ac | returns 0 for key -1 else reads count at +0xa8 | I |
| 0x70000e298c | bounds-checked table lookup at +0x8 for x1 up to 19 | I |
| 0x70000e29a8 | handles count +0xa8, special case 2, calls f_700023978c | I |
| 0x70000e31ac | when count +0xa8 is 1, calls f_70001b0bec | I |
| 0x70000e3204 | calls ddcb8/dddd4 then tails f_70000b4720 with +0xb4 | I |
| 0x70000e3810 | guards byte +0x10 then calls f_700000e650 with +0x73b | I |
| 0x70000e38a8 | string append: memmove then tail f_70000e39f4 | C |
| 0x70000e39f4 | string insert: length x8-x1 then tail f_70000e3b50 | C |
| 0x70000e3b50 | string assign or compare by length then f_70000e3c74 | C |
| 0x70000e3c74 | string storage release: tagged pointer then operator delete | C |
| 0x70000e3f60 | virtual slot 11: computes rates, logs OFF IDFF RATE | C |
| 0x70000e4888 | dispatches on kind +0x40 in 2..5, calls ebbb0/ecd10 | I |
| 0x70000e4a80 | animated path: +0x28 object with sinf/cosf, calls f_70001b0c44 | I |
| 0x70000e8814 | state check comparing +0xc against table at +0x9e8 | I |
| 0x70000e8a00 | compares strings with memcmp then calls f_7000011b50 | C |
| 0x70000e8b90 | checks word +0x300 of object at +0x8 equals 1 | I |
| 0x70000e8c9c | large handler dispatching on byte +0x12 equal 7 | I |
| 0x70000e92d0 | lazy singleton init guarded by __cxa_guard | C |
| 0x70000e9340 | container rebuild: allocates via MemAlign f_700055a820 | C |
| 0x70000eaf40 | array growth: count from [x0+0x10] minus [x0], MemAlign | C |
| 0x70000eb020 | array growth then tail f_70000eb0f8 | C |
| 0x70000eb0f8 | pool-backed container construction via f_70000e9340 | C |
| 0x70000eb340 | lazy per-object cache at +0xd08 with TLS pool | I |
| 0x70000eb3d8 | pool-backed construct reading +0xa80 and +0xa88 | I |
| 0x70000eb578 | replaces owned pointer at [x0] and frees the old | C |
| 0x70000eb630 | builds a 0x12 object and registers it at +0x2f0 | I |
| 0x70000eb700 | teardown: unregisters four handlers then tails f_70000eb3d8 | I |
| 0x70000eb730 | forwards [x8+0xa90] object to f_70000f4c1c | I |
| 0x70000eb750 | forwards [x8+0xa90] object to f_70000f4c24 | I |
| 0x70000eb790 | accessor: [x8+0x308] into f_70000f3c58 | I |
| 0x70000eb7a0 | accessor: [x8+0x308] into f_70000f3c64 | I |
| 0x70000eb7b0 | accessor: [x8+0x308] into f_70000f3c4c | I |
| 0x70000eb7c0 | shifts args and forwards [x8+0xa90] to f_70000f3f74 | I |
| 0x70000eb7e0 | null-safe lookup: key +0x258 through [x8+0x308] | I |
| 0x70000eb830 | null-safe lookup: key +0x258 through [x8+0x308] | I |
| 0x70000eb880 | null-safe lookup then f_7000108164 | I |
| 0x70000eb8d0 | null-safe lookup, returns object+0x658 | I |
| 0x70000eb930 | null-safe lookup, returns object+0x658 | I |
| 0x70000eb990 | null-safe lookup returning 0 when absent | I |
| 0x70000eb9e0 | resolves +0xa90 then reads field +0x30 | I |
| 0x70000eba20 | resolves +0xa90 then reads field +0x30 | I |
| 0x70000eba80 | null-safe lookup then boolean via f_70000eeca8 | I |
| 0x70000ebae0 | lookup then returns three floats at +0x0/+0x8 | I |
| 0x70000ebb50 | null-safe lookup returning a value pair | I |
| 0x70000ebbb0 | null-safe lookup returning value and flag | I |
| 0x70000ebc10 | null-safe lookup for the user cutoff ring | I |
| 0x70000ebc60 | null-safe lookup: key +0x258 through [x8+0x308] | I |
| 0x70000ebcb0 | null-safe lookup: key +0x258 through [x8+0x308] | I |
| 0x70000ebd00 | null-safe lookup: key +0x258 through [x8+0x308] | I |
| 0x70000ebd50 | resolves +0xa90 then tails f_7000106f40 | I |
| 0x70000ebd90 | null-safe lookup: key +0x258 through [x8+0x308] | I |
| 0x70000ebde0 | null-safe lookup: key +0x258 through [x8+0x308] | I |
| 0x70000ebe30 | null-safe lookup: key +0x258 through [x8+0x308] | I |
| 0x70000ebe80 | accessor: [x8+0x308] into f_70000f3c70 | I |
| 0x70000ebe90 | clears intervals and logs ClearIntervals through f_70001065e8 | C |
| 0x70000ebfc0 | forwarding thunk to f_70000f7d70 | I |
| 0x70000ebfe0 | shifts args and forwards [x8+0xa90] to f_70000f3d80 | I |
| 0x70000ec000 | null-safe lookup then tails f_70001070b0 | I |
| 0x70000ec040 | null-safe lookup then tails f_70001070d0 with 0 | I |
| 0x70000ec080 | null-safe lookup then tails f_700010711c | I |
| 0x70000ec0c0 | forwards [x8+0xa90] object to f_70000f3e50 | I |
| 0x70000ec0e0 | forwards [x8+0xa90] object to f_70000f3ee0 | I |
| 0x70000ec100 | forwards [x8+0xa90] object to f_70000f4030 | I |
| 0x70000ec120 | null-safe lookup then tails f_70014086e4 | I |
| 0x70000ec170 | interval bookkeeping via f_7000106314 and f_700010638c | I |
| 0x70000ec300 | resolves +0xa90 and updates intervals with f_700010638c | I |
| 0x70000ec4a0 | calls f_70000ec300 and f_7000106314, then f_70000ec660 | I |
| 0x70000ec660 | resolves lookup then reads +0x28 and calls f_7000107128 | I |
| 0x70000ec73c | predicate on +0x300 equal 1 and +0x310 equal 2 | I |
| 0x70000ec810 | resolves +0xa90 and calls f_70000ec300 | I |
| 0x70000ec8c0 | empty body: no reads, writes or calls listed | H |
| 0x70000ec8d0 | null-safe lookup returning a float | I |
| 0x70000ec920 | accessor: [x8+0x308] into f_70000f45c0 | I |
| 0x70000ec930 | calls f_70001074a0 then logs UpdateClient | C |
| 0x70000ec990 | lookup then reads +0x18 and calls f_7000106c04 | I |
| 0x70000ec9e0 | reads float at [x0+0x28]+0x8 and compares | I |
| 0x70000eca30 | resolves +0xa90 then tails f_7000106c74 | I |
| 0x70000eca60 | null-safe lookup: key +0x258 through [x8+0x308] | I |
| 0x70000ecab0 | null-safe lookup: key +0x258 through [x8+0x308] | I |
| 0x70000ecb00 | null-safe lookup: key +0x258 through [x8+0x308] | I |
| 0x70000ecb50 | null-safe lookup, x1 kept for the f_70000f3c78 call | I |
| 0x70000ecba0 | null-safe lookup, x1 kept for the f_70000f3c78 call | I |
| 0x70000ecbf0 | null-safe lookup, x1 kept for the f_70000f3c78 call | I |
| 0x70000ecc40 | null-safe lookup, x1 kept for the f_70000f3c78 call | I |
| 0x70000ecc90 | null-safe lookup returning value and flag | I |
| 0x70000eccd0 | null-safe lookup returning value only | I |
| 0x70000ecd10 | null-safe lookup then f_7000137d80/f_70001380f0, boolean | I |
| 0x70000ecdc0 | null-safe lookup then f_700013c978, returns 0 | I |
| 0x70000ece20 | null-safe lookup then calls f_700010b020 with x1 | I |
| 0x70000ece80 | null-safe lookup then f_700010b320 returning two floats | I |
| 0x70000ecf00 | null-safe lookup then f_700013cea0, returns 0 | I |
| 0x70000ecf70 | null-safe lookup then f_700013c410, returns 0 | I |
| 0x70000ecfd0 | null-safe lookup then f_700013cb80 computes a value | I |
| 0x70000ed03c | constructs container: calls f_700010a514 then tails f_70000ed16c and f_70000ed180 | I |
| 0x70000ed180 | allocates analyser object then initialises it via f_70000ef398 | I |
| 0x70000ed240 | allocates analyser object then initialises it via f_700010b584 | I |
| 0x70000ed300 | allocates analyser object then initialises it via f_700013ea90 | I |
| 0x70000ed3c0 | allocates analyser object then initialises it via f_70001130a4 | I |
| 0x70000ed480 | allocates analyser object then initialises it via f_70001371cc | I |
| 0x70000ed540 | allocates analyser object then initialises it via f_7000137b5c | I |
| 0x70000ed600 | allocates analyser object then initialises it via f_7000137be0 | I |
| 0x70000ed6c0 | allocates via operator new, builds with f_70000f8184, then frees | I |
| 0x70000ed7e0 | allocates analyser object then initialises it via f_700010ad18 | I |
| 0x70000ed8a0 | allocates analyser object then initialises it via f_70000f3698 | I |
| 0x70000ed960 | allocates analyser object then initialises it via f_700010b584 | I |
| 0x70000eda50 | allocates analyser object then initialises it via f_70000f8184 | I |
| 0x70000edb40 | allocates analyser object then initialises it via f_70000f5f70 | I |
| 0x70000edc00 | allocates analyser object then initialises it via f_70000f59f4 | I |
| 0x70000edcc0 | allocates analyser object then initialises it via f_70000f62fc | I |
| 0x70000edd80 | allocates analyser object then initialises it via f_70000f5838 | I |
| 0x70000ede40 | allocates analyser object then initialises it via f_70000f5e48 | I |
| 0x70000edf00 | allocates analyser object then initialises it via f_70000f6134 | I |
| 0x70000edfc0 | allocates analyser object then initialises it via f_70000f6218 | I |
| 0x70000ee080 | allocates analyser object then initialises it via f_70000f5754 | I |
| 0x70000ee140 | allocates analyser object then initialises it via f_70000f5da4 | I |
| 0x70000ee200 | allocates analyser object then initialises it via f_70000f6410 | I |
| 0x70000ee2c0 | allocates analyser object then initialises it via f_70000f598c | I |
| 0x70000ee380 | allocates analyser object then initialises it via f_70000f560c | I |
| 0x70000ee440 | allocates object, constructs via f_70000f53c8, then frees twice | I |
| 0x70000ee534 | vtable slot 2 ctor: operator new(0x10), then tail f_700010a644 | I |
| 0x70000ee7a0 | stores source pointer, copies +0x18/+0x20, then f_70000ee85c and f_70000eeac0 | I |
| 0x70000ee85c | walks container at +0x0/+0x10, calling f_700165b6d8 and f_700165c708 | I |
| 0x70000eeac0 | walks list from +0x10, appending via f_700166d3c0 | I |
| 0x70000eeca8 | adopts handle x1 and copies its +0x18/+0x20 fields, else zeroes | I |
| 0x70000eed20 | rebuilds list via f_70000eef50 and f_70000ee7a0 when +0x20 set | I |
| 0x70000eef50 | reads vtable slot +0x70 of object, forwards to f_70000ef07c | I |
| 0x70000ef07c | guards on bit0 of +0x10, then calls f_70013fa0a4 | I |
| 0x70000ef1e0 | reads 12-byte record at +0xa48, tests +0x20, calls f_70013f0308 | I |
| 0x70000ef398 | sets base pointer from +0x548 then continues into large state machine | I |
| 0x70000f069c | tests state +0xbc in 6..0x22 and flag byte +0x13 | I |
| 0x70000f071c | tests flag +0x10 bit0 then byte +0x13 masked 0xfe | I |
| 0x70000f0780 | selects fly-ball intervals, calling f_70000f1130 and f_70000f3750 | I |
| 0x70000f0e7c | bounds count +0x140 to 10 and indexes 32-byte entries | I |
| 0x70000f1130 | copies floats from x1 into entry behind pointer +0xa0 | I |
| 0x70000f1178 | tests flag +0x10 and state bytes, returns boolean | I |
| 0x70000f15e4 | large per-frame analyser update dispatching f_70000f2c04 and f_70014439b4 | I |
| 0x70000f2c04 | reads 32-bit pair at +0x8 then calls f_70000f3120 | I |
| 0x70000f2f3c | returns true when byte at +0xb is 0x2b or 0x2c | I |
| 0x70000f2fb0 | returns true when byte at +0x1 equals 0xb | I |
| 0x70000f302c | returns true when probed state byte is zero | I |
| 0x70000f30bc | returns true when state byte is 0x15 or 0x1f | I |
| 0x70000f3120 | predicate over (x0,x1): 5/0xa and 0x25/0x16 pairs | I |
| 0x70000f33a0 | tests +0x8 equals 1 then follows pointer at +0x10 | I |
| 0x70000f3408 | checks +0xbc equals 0x1f and byte +0x10 equals 9 | I |
| 0x70000f3464 | checks +0xbc 0x1f, flag +0x10, byte +0x11 equals 0x16 | I |
| 0x70000f34fc | returns true when state byte is 0x15 or 0x1f | I |
| 0x70000f3558 | returns true when state byte equals 3 | I |
| 0x70000f35b0 | returns true when probed state byte is nonzero | I |
| 0x70000f3604 | checks +0xbc 0x1f then byte offset equals 7 | I |
| 0x70000f3698 | constructs subtype via f_70000f8184 with tag 0x15 | I |
| 0x70000f3740 | empty stub: no operations, returns immediately | H |
| 0x70000f3750 | returns 0 (false) unconditionally | I |
| 0x70000f3760 | saves argument registers and vector registers to stack | I |
| 0x70000f3790 | guards with f_70013f7280, then tails f_700166fc0c with +0x8 | I |
| 0x70000f37c0 | saves argument and vector registers to stack, then returns | I |
| 0x70000f37f0 | empty stub: no operations, returns immediately | H |
| 0x70000f3800 | empty stub: no operations, returns immediately | H |
| 0x70000f3810 | empty stub: no operations, returns immediately | H |
| 0x70000f3824 | allocates a 0xa0-byte object and constructs it via f_70000f3930 | I |
| 0x70000f38e8 | destroys field at +0x308 via f_70000f3b28, frees and nulls it | I |
| 0x70000f3930 | constructs object storing x1..x7 at +0x0/+0x10/+0x20/+0x30 | I |
| 0x70000f39dc | calls f_70005e6830 for ids 0xe2 and 0xea, then f_70000f3b2c | I |
| 0x70000f3b2c | calls f_70005e69d0 for ids 0xe2 and 0xea, returning a field | I |
| 0x70000f3c70 | forwards field +0x10 to f_70000f7fb0 | I |
| 0x70000f3c78 | wraps f_70013f7680/f_70013f76c0 guard, returning 0 on failure | I |
| 0x70000f3cd4 | reads +0x258 of argument and passes it to f_70013f7680 | I |
| 0x70000f3d38 | searches list at +0x30 for entry whose +0x18 double equals x1 | I |
| 0x70000f3d80 | compares two doubles and selects an entry when x2 bit set | I |
| 0x70000f3e50 | checks f_70013f71ec then clears field via f_7000107128 | I |
| 0x70000f3ee0 | compares pair at +0x30 then tails f_70000f3f74 | I |
| 0x70000f3f74 | queries state via f_70000f7cf0/f_70000a7360 and calls f_70005e8834 | I |
| 0x70000f4030 | relinks entity between lists, calling f_7000107148 and f_70000f3f74 | I |
| 0x70000f4410 | grows list buffer with MemAlign then calls f_70000f45c0 | C |
| 0x70000f45c0 | runs update steps f_70000f4680, f_70000f4790, f_70000f4890 in sequence | I |
| 0x70000f4680 | clears flag +0x2 and evaluates intervals via f_70000f4adc | I |
| 0x70000f4790 | validates analyser via f_70000f4100 then updates client f_70000f4c50 | I |
| 0x70000f4890 | checks f_70000f7e00 then re-links entry via f_70000f3f74 | I |
| 0x70000f4a50 | calls stubs f_70000f3800/f_70000f3810/f_70000f3820 then f_70013f726c | I |
| 0x70000f4adc | tests type +0xc equals 0xa and rebuilds interval list | I |
| 0x70000f4c1c | forwards object+0x8 to f_70001023e4 | I |
| 0x70000f4c24 | forwards +0x8 to f_7000102524 and stores result at +0x28 | I |
| 0x70000f4ef0 | resets interval state via f_70001064cc and f_70014086e4 | I |
| 0x70000f53c8 | initialises interval node: parent +0x10, zero +0x18, type 0xb | I |
| 0x70000f54c8 | probes object +0x8 via f_7000107170 then f_7000151370 | I |
| 0x70000f560c | node ctor: type 0xb at +0x1c, then tails f_70000f37c0 | I |
| 0x70000f5754 | node ctor variant with vtable +0x6d8, type 0xb | I |
| 0x70000f5838 | node ctor variant with vtable +0x710, type 0xb | I |
| 0x70000f598c | node ctor variant with vtable +0x748, type 0xb | I |
| 0x70000f59f4 | node ctor: vtable from +0xb78, type 0xb, mode 4 | I |
| 0x70000f5c58 | tests +0x300 equals 1 and +0x310 not 2 | I |
| 0x70000f5da4 | node ctor variant with vtable +0x7b8, type 0xb | I |
| 0x70000f5e48 | node ctor variant with vtable +0x7f0, tails f_70000f37c0 | I |
| 0x70000f5f70 | node ctor variant with vtable +0x828, compares +0xc fields | I |
| 0x70000f6134 | node ctor variant with vtable +0x860, tails f_70000f37c0 | I |
| 0x70000f6218 | node ctor variant with vtable +0x898, tails f_70000f37c0 | I |
| 0x70000f62fc | node ctor variant with vtable +0x8d0, tails f_70000f37c0 | I |
| 0x70000f6410 | node ctor variant with vtable +0x908, ends in free | I |
| 0x70000f6528 | clears a 0x198-byte block with memset then inits via f_70000f6aac | C |
| 0x70000f6aac | fills +0..+0x180 with 0xbf800000 pattern, inits +0x4c0 | I |
| 0x70000f6b34 | copies source +0x18/+0x20 then tails f_70000f6b50 | I |
| 0x70000f6b50 | large bounce-path update calling f_70000b5a14 and f_70000e3810 | I |
| 0x70000f7010 | indexes 8-byte table at +0x940, returns entry plus 0xc29 | I |
| 0x70000f7040 | evaluates player state via f_70000f73a0 and f_70000f30bc | I |
| 0x70000f73a0 | returns true when byte at +0xb equals 0x16 | I |
| 0x70000f7410 | clears 16 bytes at the returned pointer when predicate holds | I |
| 0x70000f746c | adopts pointer x1 and copies its first field, else zeroes +0x8 | I |
| 0x70000f7488 | resolves object via f_70001b1f50 then tails f_70002e7b18 | I |
| 0x70000f74cc | forwards field +0x0 to f_700140e688 when non-null | I |
| 0x70000f74dc | tests nested pointers +0x0/+0x10 and a byte at +0x10 | I |
| 0x70000f7590 | queries context at +0x718 then calls f_70000f5c58 | I |
| 0x70000f7770 | computes aim angle with atan2f then asinf | C |
| 0x70000f7890 | reads context +0xbb8, calls f_70013fb300, stores 3 | I |
| 0x70000f7c00 | computes weighted float from x1 and tests byte +0x10 | I |
| 0x70000f7ca0 | computes (x0-1) divided by count*x1 with udiv32 | I |
| 0x70000f7cf0 | queries f_70000a7360 then calls f_7000a41a24 | I |
| 0x70000f7d30 | returns true when nested field +0x30 equals 6 | I |
| 0x70000f7d70 | decodes 16-bit id 0xa3 and dispatches to f_70000eb7c0 | I |
| 0x70000f7e00 | combines f_70000a7360 and f_70000a7770 predicates | I |
| 0x70000f7e90 | tests flag bits 0xe000 at nested +0x34 | I |
| 0x70000f7ed0 | tests whether flags x9 are a subset of x8 | I |
| 0x70000f7f60 | checks +0x3a flag then calls f_7001667c80 | I |
| 0x70000f7fb0 | tests +0x300/+0x310 then calls f_70000f5c58 and f_70000c1230 | I |
| 0x70000f8144 | returns 1 or calls virtual slot +0xf8 reached from +0xb70 | I |
| 0x70000f8184 | builds analyser: vtable +0x9a8, clears +0x10, calls f_70000f8200 | I |
| 0x70000f8200 | main analyser dispatcher calling f_70000f90cc, f_70000f96f4, f_70000fa9e0 | I |
| 0x70000f8b20 | registers analyser, sets flag bit 2 at +0x8, calls f_70000f8f0c | I |
| 0x70000f8f0c | checks flag +0x32c then calls f_70013f8ab4 for states 0x15/0x1f | I |
| 0x70000f90cc | evaluates throw curve via f_70013f7dac and f_70000f5c58 | I |
| 0x70000f96f4 | starts from +0/+0x10, calls f_70000f9820 then f_7000105c00 | I |
| 0x70000f9820 | large trajectory evaluator calling f_70013f8ab4 and f_70013f7be0 | I |
| 0x70000fa9e0 | scores catch candidates via f_70000fd1a8 and f_7000104990 | I |
| 0x70000fb17c | reads floats +0x78/+0x74 then calls f_70000fd5e0 | I |
| 0x70000fb880 | builds catch options calling f_70000fd5e0 and f_7000105670 | I |
| 0x70000fc5a0 | calls f_70000fd5e0 with option list at +0x60 | I |
| 0x70000fca50 | prepares two option vectors then tails f_70000fda00 | I |
| 0x70000fd1a8 | merges interval lists via f_70000fe2bc after f_70000eb790 | I |
| 0x70000fd5e0 | computes catch angle with atan2f, then calls f_700143c0e0 | C |
| 0x70000fd9bc | passes height +0x8 and flag bit3 of +0x18 onward | I |
| 0x70000fda00 | builds interval list, dispatches, then tails f_70000f37c0 | I |
| 0x70000fe2bc | fills interval vector via f_7001670364 and f_7001665e08 | I |
| 0x70000fe6c0 | tests +0x300 equals 1 and +0x310 not 2, then f_7001670364 | I |
| 0x70000fe7f0 | large catch decision routine calling f_70013f858c and f_70000da8a4 | I |
| 0x70000ff3e0 | allocates and clears a table with MemAlign/memset, fills via f_70000ff6d0 | C |
| 0x70000ff6d0 | resizes vector from +0x10-+0x0 count then calls f_70000ffa20 | I |
| 0x70000ffa20 | vtable slot 11: stores x1 at [x2], then three calls | I |
| 0x70000ffb9c | vtable slot 12: reads +0x10, calls f_7001469548 and f_700146d3c4 | I |

</details>
<details>
<summary>0x7000100000 – 0x700013ffff · 323 functions</summary>

| Address | Role | Tag |
|---|---|---|
| 0x7000100240 | sorts interval lists via f_7000100440 and f_70001005a0 into working ring | I |
| 0x7000100440 | grows vector by count/3 using MemAlign, frees old via f_7000102d18 | C |
| 0x70001005a0 | reserves vector capacity for x1 elements via MemAlign | C |
| 0x7000100680 | evaluates intervals via f_70000f7040 and appends to vector | I |
| 0x70001008a0 | vtable slot 2: rebuilds working ring via f_7000100240 and f_7000100680 | I |
| 0x7000100d44 | reads +0x70+0x20 target, calls f_70000da8a4 and f_7001469548 | I |
| 0x7000100e60 | clears container at +0xc0 via f_700055b040 | I |
| 0x7000100f88 | checks flag bit3 and +0xac float, tails f_7000101658 | I |
| 0x7000101658 | clears and rebuilds intervals, logging via f_70001065e8 | C |
| 0x7000102240 | copies 0x68 bytes with f_7001c1fc40 after reading +0x3ac | I |
| 0x70001023cc | returns 8-byte table entry for index x1 up to 0xc | I |
| 0x70001023e4 | stores x1/x3 into records reached from +0x48/+0x50 | I |
| 0x7000102524 | stores x1/x5 into +0x10 fields of records at +0x48/+0x50 | I |
| 0x7000102670 | tests bit2 of +0x8 then builds interval via f_7000102970 | I |
| 0x7000102970 | reads +0x808 state, resets +0x4c0, then frees | I |
| 0x7000102a7c | vtable ctor: operator new(0x10), initialises +0xa48 then +0x4c0 | I |
| 0x7000102bac | fills +0..+0x130 with 0x1c1c/0xff80 patterns then frees | I |
| 0x7000102c18 | vtable ctor: operator new(0x10), initialises +0xa90 then +0x4c0 | I |
| 0x7000102d40 | copies vector with MemAlign, deleting old buffer via operator delete | C |
| 0x7000102ed0 | vtable ctor: operator new(0x10) then large init of +0xad8 object | I |
| 0x7000103a40 | computes element count (x1-x0)/8 and calls f_7000103d90 | I |
| 0x7000103d90 | loads and merges several pointer fields | I |
| 0x7000103ee0 | scans doubles x0..x1 and keeps the best entry | I |
| 0x7000104340 | computes atan2f angle between two float pairs | C |
| 0x7000104480 | tests bit0 of +0x10 and calls f_70013f858c, returning a flag | I |
| 0x70001045e0 | initialises interval record from x1 and computes its angle | I |
| 0x7000104850 | initialises floats at +0x60 from small constants | I |
| 0x70001048f0 | initialises +0x64 floats then runs large interval selection | I |
| 0x70001054bc | returns true when probed byte equals 0x1e | I |
| 0x7000105530 | clamps 16-bit x1 to 0x73 and forwards to f_7001443144 | I |
| 0x70001055a0 | calls f_70014560ac then base f_700055a810 with x0=1 | I |
| 0x7000105618 | sets flag bit 42 at +0x28 then calls f_70001060e4 | I |
| 0x7000105670 | computes landing angle via f_70000f7770 then f_70013f1200 | I |
| 0x7000105bac | returns true when probed byte is nonzero | I |
| 0x7000105c00 | big vector test calling f_70013f1050 and f_700165fe40 | I |
| 0x70001060e4 | attaches object x1, resets +0x1c, calls f_7001350c68 | I |
| 0x7000106200 | resets fields via f_700010810c and f_70013f7528, tails f_70001064cc | I |
| 0x7000106314 | releases +0x28/+0x30/+0x38 then tails f_70001064cc | I |
| 0x700010638c | binds x1: caches at +0x20/+0x78/+0xb8, tails f_70000f746c | I |
| 0x70001063dc | copies record from [x1+0x40] to [x0+0x40] | I |
| 0x7000106408 | copies x1 fields into record [x0+0x40] | I |
| 0x7000106430 | forwards [x0+0x18] to f_70000eb9e0 | I |
| 0x7000106438 | forwards [x0+0x18] to f_70000eba20 | I |
| 0x7000106440 | resets +0x30 resource and clears byte +0x12 of +0x28 | I |
| 0x700010646c | copies four 16-byte constants at +0x658 into +0x40..+0x70 | I |
| 0x700010649c | copies four 16-byte constants at +0x658 into +0x0..+0x30 | I |
| 0x70001064cc | resets state +0xc to 0xb, releasing via f_7000108140/f_70013f7528 | I |
| 0x7000106584 | stores arg into state +0xc and tails f_70000f37c0 | I |
| 0x70001066b8 | null-checks +0x18 then tests byte +0x1b of +0x28 object | I |
| 0x7000106808 | tests +0xc against 0xb and reads +0x70 pointer | I |
| 0x700010688c | returns 1 when +0xc is 9 and +0x70 pair differs | I |
| 0x70001068bc | tests +0x18 subobject via f_700135c678 and compares | I |
| 0x7000106928 | forwards +0x10 to f_700143bf44 with id 0xc364 | I |
| 0x7000106a08 | walks +0x70 list node into +0x20, calls f_70013f7280 | I |
| 0x7000106af4 | guards +0x18, updates via f_7000108158 on +0x28 | I |
| 0x7000106c04 | returns 0 unless +0x78 set; calls f_700010a8d0 | I |
| 0x7000106c74 | reads float at +0x28+8 against 0x40490000 constant | I |
| 0x7000106da0 | queries working ring via f_7001437010 and updates fields | I |
| 0x7000106f40 | returns whether +0x8 state byte is 8 after guard | I |
| 0x7000106ff0 | compares float at +0x20 subobject against zero | I |
| 0x7000107098 | sets byte +5 of +0x38 object then tails f_70001081c0 | I |
| 0x70001070b0 | sets +0x1b flag then tails interval clear f_70001065e8 | I |
| 0x70001070d0 | tests +0x10 pointer and +0xc==0xa, calls f_70000a77f0 | I |
| 0x700010711c | clears byte +0x17 of the +0x28 object | I |
| 0x7000107128 | sets byte +0x18 of +0x28 when +0x10 clear | I |
| 0x7000107148 | resets via f_70001064cc then tails f_70014086e4 with 1 | I |
| 0x7000107170 | dispatches on +0x10 kind 6, calls four f_700146 handlers | I |
| 0x70001073b8 | reads int +0x258 of +0x18 object, calls f_70000f7488 | I |
| 0x7000107414 | forwards field +0x60 to f_70000f74cc | I |
| 0x700010741c | tests flag bits +0x105 bit3 and +0x264 bit2 | I |
| 0x70001074a0 | checks +0x20 object kind +0x300 in range 1 to 3 | I |
| 0x700010771c | builds Working animation for states 6..8 via f_700010ec84 | I |
| 0x7000107848 | returns whether +0x58 then +0x8 pointer is null | I |
| 0x700010785c | indexes +0xc0 array by +0x104 in +0x58 object | I |
| 0x7000107960 | returns array entry +0xc0 at index +0x104 | I |
| 0x700010798c | clears pointer +0x8 of the +0x58 object | I |
| 0x70001079a0 | updates bounce analyzer samples, clamps floats at zero | I |
| 0x7000107d00 | evaluates one flyball interval from float above -1 | I |
| 0x70001080a4 | forwards +0x68 to f_700012e550 | I |
| 0x70001080ac | forwards +0x68 to f_700012e7a0 | I |
| 0x70001080b4 | forwards +0x68 to f_700012e880 | I |
| 0x70001080bc | forwards +0x68 to f_700012e890 | I |
| 0x70001080c4 | forwards +0x68 to f_700012e910 | I |
| 0x70001080cc | forwards +0x68 to f_700012e4dc | I |
| 0x70001080d8 | initialises record with zeros and constant 0x40c9 at +0x4 | I |
| 0x700010810c | initialises record with zeros and constant 0x40c9 at +0x4 | I |
| 0x7000108140 | zeroes +0x12 through +0x20 fields, stores word at +0x4 | I |
| 0x7000108164 | clears two records when byte +0x12 is zero | I |
| 0x70001081c0 | large per-frame interval update calling f_7001664f40 | I |
| 0x7000108ca0 | initialises record: -1.0 at +0, clears +0xc to +0x20 | I |
| 0x7000108ce4 | initialises record: -1.0 at +0, clears +0xc to +0x20 | I |
| 0x7000108d28 | writes 0x1c1c1c1c sentinels and clears record tail | I |
| 0x7000108d6c | computes 0.617 and 0.1 constants, stores byte +0x28 | I |
| 0x7000108e2c | copies global block +0xa48 into record and zeroes rest | I |
| 0x7000108e84 | copies global block +0xa48 into record and zeroes rest | I |
| 0x7000108edc | sets -1.0 floats at +0x48/+0x50/+0x58, clears +0x15 | I |
| 0x7000108f00 | sets -1.0 floats at +0x48/+0x50/+0x58, clears +0x15 | I |
| 0x7000108f24 | builds working-ring animation through f_70001090fc | C |
| 0x7000108fb0 | path computation using f_70013597c0 and f_700146336c out-params | I |
| 0x700010a3d4 | predicate: bit +0x10 set and state +0xc not 0xc | I |
| 0x700010a4dc | releases +0x8 object after virtual call, clears pointer | I |
| 0x700010a514 | resets interval record and allocates storage via f_700010aae0 | I |
| 0x700010a5bc | stores begin pointer at +0x8 and clears +0x20 | I |
| 0x700010a5d0 | operator new[] allocates buffer, clears byte at +0xc08 | C |
| 0x700010a644 | frees pointer at +0x318 and clears it | C |
| 0x700010a68c | compares +0/+0x8 range and returns validity bit | I |
| 0x700010a730 | calls f_70001030f0 with span +0..+0x8 and 0x7e | I |
| 0x700010a780 | grows vector: MemAlign allocation and copy via f_700010ad04 | C |
| 0x700010a8d0 | hashes pointer x1 against field +0x18 | I |
| 0x700010a8f0 | inserts element into vector-backed container via f_700010aa00 | I |
| 0x700010aa00 | reserves vector capacity from (end-begin)>>3 elements | C |
| 0x700010aae0 | reserves vector capacity from (end-begin)>>3 elements | C |
| 0x700010abc0 | rebuilds vector storage and reinitialises internals via f_700010ad18 | C |
| 0x700010ad18 | constructs object with vtable at +0xb10, size 6 | I |
| 0x700010afa8 | sets bit 0x800000 in +0x28 flags and notifies f_7001442e18 | I |
| 0x700010b020 | per-frame client update calling f_7000108f24 and f_7000106430 | I |
| 0x700010b2c0 | when +0xc not 0xc, tests +0x30 pointer via f_7001408778 | I |
| 0x700010b320 | wrapper running f_700010b020 update then f_7001665e08 | I |
| 0x700010b584 | constructs object with vtable at +0xba0 then long init | I |
| 0x700010b8f0 | virtual reset: clears intervals and memsets analyzer state | C |
| 0x700010bc40 | large state-machine tick of the fielding client | I |
| 0x700010d2d0 | returns whether client state +0xc equals 0x92 | I |
| 0x700010d324 | compares state +0xc against global at +0x9e8 | I |
| 0x700010d394 | predicate combining state +0xc and byte flag +5 | I |
| 0x700010d468 | checks state +0xc and flag byte +5, returns bool | I |
| 0x700010d4e8 | checks state +0xc and flag byte +5, returns bool | I |
| 0x700010d568 | checks state +0xc and flag byte +5, returns bool | I |
| 0x700010d5f4 | tests +0x300==1 and +0x310==2, returns bit | I |
| 0x700010d724 | returns whether state +0xc equals zero | I |
| 0x700010d77c | checks +0xbc==0xb and nested state +0xc==5 | I |
| 0x700010d7e0 | virtual slot 14: allocates sample storage via f_700010e7b0 | I |
| 0x700010e4c0 | destroys vector storage through f_7000102d2c | C |
| 0x700010e5dc | frees +0x48 buffer through allocator at +0xf38 | C |
| 0x700010e680 | compares two pointers and frees the old buffer | C |
| 0x700010e7b0 | grows vector storage: allocates then calls f_700010e8e0 | C |
| 0x700010e8e0 | copies an element range through f_70018c16b0 | I |
| 0x700010ec04 | initialises record from global block at +0xa48 | I |
| 0x700010ec34 | stores five args and copies floats from arg5+0xc/+0x10 | I |
| 0x700010fef0 | evaluates pose via virtual vtable +0xf0, then compares | I |
| 0x7000110390 | indexes +0xc0 array by +0x8 with bounds +0x10c/+0x110 | I |
| 0x700011044c | reads float +0xac and flag bit +0x1a bit2 | I |
| 0x70001104dc | shuffles arguments and forwards to f_700144b3c0 | I |
| 0x7000110530 | sets two fields +0x1c/+0x24 to 0xff sentinel | I |
| 0x7000110890 | compares two objects +0x18 16-bit fields scaled as floats | I |
| 0x7000110e40 | checks +0xbc==0x1f and two states, one 0x16 | I |
| 0x70001110b0 | matrix and pose compute via f_700165c5a8 | I |
| 0x7000111370 | increments counter at +0 then calls f_7000111574 | I |
| 0x7000111574 | iterates candidates, tests x19+0x10 via f_7000de8094 | I |
| 0x7000111aa0 | scores intervals via f_70016703f0 and f_70003488e0 | I |
| 0x7000111fd4 | scans all intervals calling f_7000111aa0 for each | I |
| 0x7000112c48 | selects flyball intervals running f_7000111aa0 then f_7000111fd4 | I |
| 0x7000112de0 | compares two bounds then frees a buffer | C |
| 0x7000112f4c | allocates 0x10-byte object with vtable at +0xc40 | C |
| 0x7000112ffc | allocates 0x10-byte object, inits via f_70001110b0 | C |
| 0x70001130a4 | constructs object with vtable at +0xcc0 then long init | I |
| 0x7000113200 | bounds-checks +0x140 below 10 and indexes 0x20-byte slots | I |
| 0x70001132f4 | virtual reset clearing intervals then calls f_7000113410 | C |
| 0x7000113410 | large interval construction loop using f_7001661328 | I |
| 0x7000115c50 | tests +0xbc==0x1f and byte +0x11==0x86 | I |
| 0x7000115ce8 | state check then long update freeing two buffers | I |
| 0x70001164d4 | allocates 0x10-byte object with vtable at +0xd60 | C |
| 0x7000116620 | reads owner kind +0xbc, evaluates pose via f_700165c5a8 | I |
| 0x7000116850 | computes moving working-ring geometry via f_7000116bd0 | I |
| 0x7000116bd0 | samples curve at +0x10 then calls f_700144b3c0 | I |
| 0x7000116ce0 | builds vector of pose samples using f_7000116620 | C |
| 0x7000116ea0 | iterates global list +0x808 comparing +0x90 range | I |
| 0x7000118cd4 | frees +0xf0 buffer through allocator at +0xf38 | C |
| 0x7000118e34 | tails f_700010b5c0 selecting intervals when +0x40 is 0x18/0xb | C |
| 0x70001190b8 | branches into f_700010bc40 unless +0xbc==0xb | I |
| 0x70001194f0 | checks +0x8 in 1 or 6 then tails f_700146d640 | I |
| 0x7000119578 | builds interval view via f_700011ec40 then updates state | I |
| 0x70001196f8 | large per-frame interval evaluation ending with f_700011c904 | I |
| 0x700011a220 | computes angle with asinf then converts via f_70013f1200 | C |
| 0x700011a3f4 | scores interval using +0x258 value and maths helpers | I |
| 0x700011a660 | iterates intervals, builds vector, evaluates via f_700011a220 | I |
| 0x700011b204 | tests +0x148 identity and kind +0x8==2 | I |
| 0x700011b4b0 | tests +0xbc==0x12 and nested state==0x16 | I |
| 0x700011b548 | evaluates catch attempt: +0xa0 guard and state 0x1f | I |
| 0x700011b8a0 | per-frame catch animation update calling f_700011b548 | I |
| 0x700011be50 | computes sinusoidal path via sinf when flag byte set | C |
| 0x700011c480 | predicate on state +0xc and byte flag +5 | I |
| 0x700011c524 | evaluates interval then tails f_7000119578 | I |
| 0x700011c88c | builds unit transform and stores result at +0x8 | I |
| 0x700011e320 | null-guarded state test against global at +0x9e8 | I |
| 0x700011e37c | dispatches on 16-bit id 0x73 to two f_700143f helpers | I |
| 0x700011e400 | returns zeroed vector unless 16-bit id exceeds 0x73 | I |
| 0x700011e498 | fills +0 and +0xc8 via two f_700055a810 calls | I |
| 0x700011e594 | forwards to f_7001443f10 after f_700055a810 setup | I |
| 0x700011e5fc | virtual reset: clears +0x1c0 and memsets state | C |
| 0x700011e69c | checks client state then calls f_7000102970 | I |
| 0x700011e810 | tests kind +0x8==1 and pointer +0x10 | I |
| 0x700011e878 | state predicate returning the +0x8 object | I |
| 0x700011e9d4 | virtual cleanup: masks +0x28, releases, returns 0x2 | I |
| 0x700011eae8 | allocates 0x10-byte object with vtable at +0xf18 | C |
| 0x700011ec40 | captures view of x1 through +0x10 to +0xb0, calls f_700011ec78 | I |
| 0x700011ec78 | dispatches by kind +0x8==6 to four f_700011e helpers | I |
| 0x700011edb4 | tests +0x300==1 and +0x310==2 on +0x10 | I |
| 0x700011eed0 | kind +0x8==1 takes +0x10, calls f_700146d5f4 | I |
| 0x700011f000 | repeats +0x300/+0x310 state test on +0x10 object | I |
| 0x700011f130 | kind-1 branch running five f_700146 curve calls | I |
| 0x700011f31c | kind-1 branch computing values via f_7001469b30 | I |
| 0x700011f558 | tests bit 6 of +0x19 then calls f_700011f688 | I |
| 0x700011f620 | tests kind +0x8==6 and +0x10 pointer | I |
| 0x700011f688 | kind-6 branch through f_700146c118, tails f_7001469974 | I |
| 0x700011f728 | kind-6 branch using f_700146d980 and f_700146d938 | I |
| 0x700011f840 | tests sign of float at +0 and compares two floats | I |
| 0x700011f878 | computes aim point and stores it at +0x10 | I |
| 0x700011fe18 | calls virtual at vtable +0x10 and combines +0xdc positions | I |
| 0x70001200b0 | computes float difference via f_700166ed40 and compares | I |
| 0x70001203f4 | tests whether +0xd4 lies before +0xa8/+0xd8 window | I |
| 0x70001204f0 | blends pose floats over a time window | I |
| 0x7000120a6c | computes target then checks reachability via f_7000120e6c | I |
| 0x7000120e6c | null-guarded evaluation calling f_700010a3d4 and f_7001469a5c | I |
| 0x7000121088 | dispatches six geometry evaluations from its flag byte | I |
| 0x7000121220 | computes transform via f_700144b3c0 then f_7000122bd0 | I |
| 0x7000121740 | interpolates pose via f_7000122d14 and f_700165e710 | I |
| 0x7000121c30 | computes heading with atan2f and calls f_7000122ec0 | C |
| 0x700012215c | combines target by fma and heading via atan2f | C |
| 0x7000122a48 | converts position through f_700165e710 and f_700144b3c0 | I |
| 0x7000122bd0 | returns animation id 0x74 unless x1 supplies one | I |
| 0x7000122d14 | interpolates float between +0x98 and +0x114 | I |
| 0x7000122ec0 | computes value and writes it through out-pointer x2 | I |
| 0x7000123348 | resets +0x104 and rebuilds spline via f_700146336c | I |
| 0x7000123670 | sets vtable +0xc90 and frees +0x208 buffer | C |
| 0x70001236f8 | computes angle with asinf from +0x10 data | C |
| 0x7000123a98 | dispatches six catch-path steps when +0xf4 non-negative | I |
| 0x7000123c50 | converts +0x50 position via f_700165e710 then shades | I |
| 0x7000123d94 | computes path point from +0x20/+0x10 via f_70001045e0 | I |
| 0x7000123ee0 | computes landing geometry via f_70001236f8 then f_70001276b0 | I |
| 0x70001243a4 | stores two-float result at +0xa8, runs f_70000f7590 | I |
| 0x70001248f4 | computes a point and tests it with f_7000105c00 | I |
| 0x70001249b0 | sorts candidate catch points with qsort then evaluates | C |
| 0x7000124e90 | compares floats +0x84 and +0x9c then blends | I |
| 0x7000124f50 | evaluates two candidate points via f_7000126450 and f_70001266b0 | I |
| 0x7000125430 | large catch solver testing +0x300==1 and scoring candidates | I |
| 0x7000126450 | evaluates one catch candidate and stores its pose | I |
| 0x70001266b0 | returns 2 or 4 from a float comparison | I |
| 0x7000127100 | recursive search over catch candidates | I |
| 0x70001276b0 | tries both candidates and picks one | I |
| 0x7000127860 | hash-table insert using __next_prime and bucket allocation | C |
| 0x7000127c00 | allocates and initialises a hash bucket list | C |
| 0x7000127ef0 | copies three fields from x1 into a new record | I |
| 0x7000127fe0 | runs the turn-to-catch end transition with atan2f heading | C |
| 0x70001288ec | captures ball reference and clears tracking fields | I |
| 0x7000128a00 | checks change of direction via f_7000104990 | C |
| 0x7000128d00 | dispatches to Working ring handler f_7000128e40 | C |
| 0x70001296f0 | large per-frame catch simulation clamping floats to 0/1 | I |
| 0x700012a8e0 | large fielding step; saves v8-v15/x19-x28, calls six helpers | H |
| 0x700012c604 | copies caller fields into a small struct, zeroing it when null | I |
| 0x700012c630 | compares state at +0x8 with 6, then calls f_700012c700 | I |
| 0x700012c700 | returns 1 when type at +0xc equals 0x36, flag-gated | I |
| 0x700012c758 | reads +0x8/+0x10 state and forwards to f_700012cedc | I |
| 0x700012c8a8 | loads object via +0x0, reads +0x64, calls f_700146dae8 | I |
| 0x700012ca28 | clears the stored pointer and dispatches to one of three handlers | I |
| 0x700012ca8c | calls f_700012c630 then branches on state field equal 2 | I |
| 0x700012cc60 | reads +0x8 state then forwards to f_700012c758 | I |
| 0x700012ce00 | zeroes +0x8/+0xc and calls four cleanup helpers | I |
| 0x700012cedc | flag-gated type check at +0xc; calls f_70013f9d28, returns 1 | I |
| 0x700012d020 | lazily initialises an allocator under a thread guard, sleeping on contention | C |
| 0x700012d910 | computes sin/cos direction and calls four fielding helpers | I |
| 0x700012dc3c | updates the run-distance cache ring; reads +0x10, six helpers | C |
| 0x700012e05c | allocates 0x5e8 bytes, memsets 0x5c8, stores pointer at +0x0 | I |
| 0x700012e4c4 | clears the stored pointer then frees it | I |
| 0x700012e4dc | dereferences +0x0 and tail-dispatches virtual method at +0x30 | I |
| 0x700012e550 | dereferences +0x0 and tail-calls f_700012e560 | I |
| 0x700012e560 | returns 1 when the count at +0x5c8 is non-zero | I |
| 0x700012e7a0 | reads count at +0x5c8 and compares object fields | I |
| 0x700012e890 | builds float constants pi and 0.0349 into a vector result | I |
| 0x700012e910 | indexes a 0x48-stride record array by count at +0x5c8 | I |
| 0x700012e9c4 | allocates via f_700055a810, memsets, frees on the tail | I |
| 0x700012ee30 | vtable slot returning 0x188 after thread-local init | I |
| 0x700012ef34 | vtable slot running thread-local init then tail-calling f_7000574830 | I |
| 0x700012f020 | vtable slot reading +0x8; 2057-op body omitted | H |
| 0x7000131070 | computes a pointer difference then calls f_7000131aa0 | I |
| 0x7000131aa0 | compares float keys at +0x8 of three records | I |
| 0x7000133e80 | computes a pointer difference then calls f_70001348b0 | I |
| 0x70001348b0 | compares +0x8 float keys and writes the swapped pair | I |
| 0x7000134d10 | large arithmetic update with sqrt and six helper calls | I |
| 0x7000135a0c | tests flag bits 5 and 10 of +0x18 then calls two helpers | I |
| 0x7000135b50 | multiplies a float and calls six fielding transform helpers | I |
| 0x7000135f0c | returns 1 when flag clear and type at +0xc is zero | I |
| 0x7000135f64 | scales a two-float value then tail-calls f_7001443144 | I |
| 0x7000135fa0 | returns whether byte +0xb lies in 0x2b..0x2d | I |
| 0x7000136018 | change-of-direction test step calling f_7000104990 and five helpers | C |
| 0x7000136a20 | flag-gated compare of type at +0xc, returning 0 or 1 | I |
| 0x7000136a80 | selects one of two pointers from a boolean test | I |
| 0x7000136b30 | compares a tag byte and forwards to f_7001443144 | I |
| 0x7000136b9c | fielding state step with 0x2a constant and six helper calls | I |
| 0x70001371cc | builds a sub-object pointer at +0x38 and calls f_70001008a0 | I |
| 0x7000137b5c | stores a +0xc8 pointer and tag 0xb on the object | I |
| 0x7000137b94 | flag-gated compare then tail-call f_700010bc40 | I |
| 0x7000137be0 | stores a +0x158 pointer and tag 0xc | I |
| 0x7000137c40 | indexes a 0xc8-stride array after f_70013fb300(0xb) | I |
| 0x7000137d58 | clears three pointers at +0xce8, +0xcf0, +0xcf8 | I |
| 0x7000137d80 | calls f_7001664f40 then forwards to f_7000108f24 | I |
| 0x7000137e90 | ANDs two tests on the object reached at +0x300 | I |
| 0x70001380f0 | very large fielding routine; 4318 ops omitted, six helpers | H |
| 0x700013c2e0 | requires state +0x8 == 1 then calls two helpers | I |
| 0x700013c410 | multiplies +0x10 by a stack float; six helper calls | I |
| 0x700013c8a0 | requires state +0x8 == 1 then compares +0x10 | I |
| 0x700013c910 | requires state +0x8 == 6 then compares +0x10 | I |
| 0x700013c978 | tests bit 2 of a nested object at +0x10; six helpers | I |
| 0x700013cb00 | returns whether +0x9c is 1 and flag +0x10 clear | I |
| 0x700013cb80 | computes a heading with atan2f then calls five helpers | I |
| 0x700013cea0 | fielding update; 226 ops omitted, six helper calls | H |
| 0x700013d280 | vector-like container operation using MemAlign allocator, 64-bit compares | C |
| 0x700013e210 | calls f_700013e8c0 then asserts through f_7001442e18 | I |
| 0x700013e400 | compares 64-bit values loaded from x0 and x1 | I |
| 0x700013e640 | returns 1 when x24+0x8 equals x20, 64-bit compare | I |
| 0x700013e8c0 | writes two 8-byte masks at +0x1c and +0x24 | I |
| 0x700013ea90 | stores a +0x1e8 pointer and tag 0x12 | I |
| 0x700013eacc | copies three fields from x1 into x0 | I |
| 0x700013eae4 | loads +0x10 then calls f_700165c5a8 and f_700013eb78 | I |
| 0x700013eb78 | checks type 1 at +0xc then tests a bit in +0x70 | I |
| 0x700013ecc0 | tests +0x300 == 1 then calls four helpers | I |
| 0x700013eec0 | requires +0x300 == 1 and +0x310 == 2, then three calls | I |
| 0x700013f0e0 | switch on the state code 0xc calling six helpers | I |
| 0x700013f560 | calls f_70013f8750 then f_7000105530, returning 0 if non-positive | I |
| 0x700013f780 | stores a packed float constant and copies a 12-byte record from +0xa48 | I |
| 0x700013f7a8 | stores a packed float constant and copies a 12-byte record from +0xa48 | I |
| 0x700013f7d0 | multi-step state decision; 255 ops omitted, six helpers | H |
| 0x700013fc20 | calls f_70016703f0 then five helpers; 144 ops omitted | I |
| 0x700013feb0 | reads +0x300 of the object at +0x8 then six helper calls | I |

</details>
<details>
<summary>0x7000140000 – 0x700017ffff · 305 functions</summary>

| Address | Role | Tag |
|---|---|---|
| 0x7000140030 | calls f_70016703f0 then four play-event helpers | I |
| 0x7000140300 | play-event decision; 1520 ops omitted, ends in float equality | H |
| 0x7000141aa4 | flag gate then returns 1 when type at +0xc matches | I |
| 0x7000141b14 | flag gate then returns 0 when byte +0x5 is set | I |
| 0x7000141ba0 | large routine with six helper calls; 737 ops omitted | H |
| 0x7000142714 | returns whether type at +0xc equals 0x4b | I |
| 0x7000142770 | compares two floats and selects a result after six helpers | I |
| 0x7000143138 | converts a 9-byte record through the table at +0xa48 | I |
| 0x7000143184 | returns whether type at +0xc equals 0x91 | I |
| 0x70001431e0 | huge play-event routine; 6698 ops omitted, calls f_70018c1360 | H |
| 0x70001496a0 | huge play-event routine; 4453 ops omitted, byte mask test | H |
| 0x700014d98c | returns whether type at +0xc equals 0x16 | I |
| 0x700014d9e4 | returns whether type at +0xc equals 0x16 | I |
| 0x700014da40 | validates type 1 and pointer at +0x148, calls f_700146d640 | I |
| 0x700014dac4 | flag gate then compares the type field at +0xc | I |
| 0x700014db5c | converts 16-bit +0x1a to float and scales by 0.01 | I |
| 0x700014dc60 | flag gate then returns 1 when the type matches | I |
| 0x700014dcd8 | returns whether type at +0xc is zero | I |
| 0x700014dd2c | requires +0xbc == 0x12 then compares a second field | I |
| 0x700014dde0 | returns whether type at +0xc equals 0x16 | I |
| 0x700014de70 | early-outs on equal 64-bit values; 690-op body omitted | H |
| 0x700014e960 | early-outs on equal 64-bit values then calls f_7001661328 | I |
| 0x700014eaa0 | play-event dispatch with six helper calls | I |
| 0x700014ec64 | returns 1 unless type at +0xc equals 4 | I |
| 0x700014ecc8 | requires +0xbc == 0xb then calls f_70013f7b88 | I |
| 0x700014ed54 | returns whether byte at +0x11 equals 6 | I |
| 0x700014eda4 | returns whether byte at +0x1 equals 0xa | I |
| 0x700014edf8 | flag gate, tests byte +0x5, calls f_7001442e18 | I |
| 0x700014ee98 | flag gate then returns 0 when byte +0x5 is set | I |
| 0x700014ef18 | returns whether type at +0xc equals 6 | I |
| 0x700014ef6c | returns whether byte +0x13 masked 0xfe equals 0x30 | I |
| 0x700014efc4 | loads a 12-byte value from x2 then calls f_700014eaa0 | I |
| 0x700014f0c4 | rotates the type word from +0xc and compares with 2 | I |
| 0x700014f190 | dispatches to f_70001496a0 or f_70001431e0 | I |
| 0x700014f770 | very large play-event routine; 1639 ops omitted | H |
| 0x7000151060 | requires +0xbc == 0x1f then tests byte +0xd == 5 | I |
| 0x70001510f8 | tests bit 12 of +0x8 and compares 16-bit +0x1a | I |
| 0x70001511fc | requires +0xbc == 0x1f then compares type with 0x16 | I |
| 0x70001512ac | requires +0xbc == 0x1f then calls f_7001442e18 | I |
| 0x7000151370 | tests flags 0x500 in x4+0x8 then a 711-op body | I |
| 0x7000151e7c | constructor zeroing +0xf0 and writing 0.5 pairs at +0x34 | I |
| 0x7000151fbc | calls f_70005e69d0 with ids 0x13f, 0x21f, 0x1b0 | I |
| 0x700015204c | allocates 0x114 bytes, constructs it, stores at +0x3f8 | I |
| 0x7000152080 | destroys and frees the object at +0x3f8 | I |
| 0x70001520cc | initialises state at +0xf4/+0xfc, six helper calls | I |
| 0x7000152250 | initialisation routine calling six helpers, starting f_7000d1cd78 | I |
| 0x7000152384 | calls two helpers and combines their boolean results | I |
| 0x70001523cc | reads object at +0x128 and invokes its virtual +0xd8 | I |
| 0x70001525a4 | pitch-count tracking step; caller logs PitchesThisAB | C |
| 0x7000152b44 | invokes virtual +0xd8 on the object at +0x728 | I |
| 0x7000152bb8 | float multiply-add combination then calls f_7000d20e18 | I |
| 0x7000152dd0 | large routine; 1121 ops omitted, copies +0x18 to +0x2c | H |
| 0x7000153f40 | bounds-checks index 7 then loads from the table at +0x348 | I |
| 0x7000153f60 | calls f_70002803f0 then tail-calls f_700028f760 | I |
| 0x7000153f74 | calls f_70018688e4 with id 0x97 plus five helpers | I |
| 0x7000154008 | calls f_70018688e4 with id 4 and masks a byte | I |
| 0x70001540c0 | invokes virtual +0xd8 then tests the result != 2 | I |
| 0x7000154114 | invokes virtual +0xd8 then tests the result == 2 | I |
| 0x7000154170 | large routine reading +0x30, six helper calls | I |
| 0x7000154898 | tests bit 1 of a flag byte reached through +0x78 | I |
| 0x70001549c8 | windup start handling calling f_7000154c9c and five helpers | C |
| 0x7000154c9c | computes sin/cos around the counter at +0xf8, returns a sign test | I |
| 0x7000154e1c | reads a 12-byte struct from x1 and calls f_70013f1050 | I |
| 0x7000154f80 | passes the pointer +0xd60+0x10 to f_7000154fb4 | I |
| 0x7000154fb4 | writes a 12-byte value at x0 and calls six helpers | I |
| 0x70001550c0 | dispatches through +0x998 using the id at +0xc | I |
| 0x7000155154 | resolves a handle, forwards two calls, then a virtual dispatch | I |
| 0x700015518c | dereferences +0x10 and tail-calls f_70003488e0 | I |
| 0x7000155194 | compares handle at +0xc against f_7000d1e7b8 result | I |
| 0x70001551bc | compares handle at +0xc against f_7000d1e798 result | I |
| 0x70001551e4 | resets a handle then tail-calls f_700016df74 | I |
| 0x7000155218 | tests 16-bit flag at +0x4 then calls two helpers | I |
| 0x70001552d0 | five-helper update using the f_70016703f0 result | I |
| 0x700015540c | stores a boolean at +0x4 then sets a value via f_7001388f74 | I |
| 0x7000155434 | six-helper routine; 303 ops omitted, list handling | H |
| 0x7000155928 | stores a computed 16-bit value at +0x6 | I |
| 0x7000155ad0 | lazy static initialisation guarded by __cxa_guard_acquire | C |
| 0x7000155c14 | guarded static init then tail-calls f_7000155434 | C |
| 0x7000155f4c | guarded static init then tail-calls f_70001560c0 | C |
| 0x7000156304 | loads the object at +0x128 then calls two helpers | I |
| 0x700015647c | vtable constructor: memsets, sets +0x3f/+0x48, three calls | I |
| 0x70001566dc | resets the flag at +0x210 from +0x20f, four helper calls | I |
| 0x7000156960 | five-helper routine including three f_70019c7xxx calls | I |
| 0x7000156c00 | zeroes counters and stores one pointer at four offsets | I |
| 0x7000156d00 | six-helper routine starting from f_70016703f0 | I |
| 0x7000157304 | reads two handles and calls four helpers | I |
| 0x7000157490 | switch on the code 0x17 after six helper calls | I |
| 0x7000157acc | reads the record at +0x148 and tests code 0x14 | I |
| 0x7000157e84 | play-event step calling six helpers including f_7000158054 | I |
| 0x7000158054 | tests a bit mask (1 << n) after six helper calls | I |
| 0x70001585f0 | builds a begin/end pointer pair from +0x18/+0x19, two calls | I |
| 0x7000158650 | online fielder decision; loads +0x1730 through +0xa60 | C |
| 0x7000159408 | picks a candidate after six helpers; 462 ops omitted | H |
| 0x7000159c10 | chooses id 0xc377 or x9 by the flag at +0x98 | I |
| 0x7000159c50 | ANDs two boolean args then calls four helpers | I |
| 0x7000159d5c | sorts candidates with qsort then picks one | I |
| 0x700015a268 | uses the object at +0x1730 and tests code 0x45 | I |
| 0x700015a530 | validates the record at +0x148 (type 5, byte 0x26) | I |
| 0x700015a5d0 | returns 0 only when x0 equals 4; calls f_7001442e18 | I |
| 0x700015a640 | reads +0x300 of the object at +0x8, four helper calls | I |
| 0x700015a760 | compares two objects via f_700015a640 then updates +0x78c | I |
| 0x700015a8e0 | requires (+0x184 minus 1) below 3 then calls f_7001469e84 | I |
| 0x700015a95c | bounds-checks an index against 0x20 in a table at +0x1c | I |
| 0x700015a990 | gated on byte +0xbd then five helper calls | I |
| 0x700015aacc | six-helper routine that re-calls f_700015b02c | I |
| 0x700015b02c | tests +0x2c == 0xa then calls six helpers | I |
| 0x700015b278 | large routine; 1921 ops omitted, ends comparing with 6 | H |
| 0x700015d058 | compares counts at +0x10 and +0x40, three helper calls | I |
| 0x700015d134 | compares counts at +0x14 and +0x40, two helper calls | I |
| 0x700015d1a0 | invokes virtual +0x158 on the object at +0x128 | I |
| 0x700015d2d0 | reads +0x8 and calls four helpers with constant 6 | I |
| 0x700015dabc | tests +0x300 == 3 and +0x30c masked == 2 | I |
| 0x700015dbac | calls f_7000d1edac with id 0x25 on the object at +0x128 | I |
| 0x700015dca8 | reads +0x8, calls f_700015e608 then tail f_70000ec000 | I |
| 0x700015dfd4 | same shape as f_700015dca8 with constant 0x21 | I |
| 0x700015e520 | validates a type-1 record then tail-calls f_700146d640 | I |
| 0x700015e5a8 | returns 1 or 4 by matching +0x40 against +0x1c | I |
| 0x700015e608 | six-helper routine; 289 ops omitted | H |
| 0x700015ead0 | resolves an object via f_700140f098 then tests +0xbc == 0x1f | I |
| 0x700015eb70 | flag gate then returns 1 when the type at +0xc matches | I |
| 0x700015ebc8 | adds 0x1728 to a global reached through +0x6a8 | I |
| 0x700015ec08 | state check with six helpers; 214 ops omitted | H |
| 0x700015ef90 | reads byte at +0x32b then tail-calls f_7000de8094 | I |
| 0x700015f0a0 | six-helper routine reading f_70016703f0's object | I |
| 0x700015f2c0 | guards x0, calls f_70003490f4 twice, returns 0 | I |
| 0x700015f470 | tests +0x148 record kind against 1 and forwards | I |
| 0x700015f500 | tests flag bit +0x10 then type field +0xc equals zero | I |
| 0x700015f560 | tests +0x10 flag then compares type field +0xc with 0 | I |
| 0x700015f5f0 | reads byte from 0x14-stride array row at +0x201 | I |
| 0x700015f610 | tests byte +0xb minus 0x2b is below 2 | I |
| 0x700015f688 | dispatches play event indexed by LD32[x1+0x40] | I |
| 0x700015f86c | medium play-event handler calling f_7000d42554 and f_70001b091c | I |
| 0x700015ff94 | maps index 1..4 through byte table at +0x4ad | I |
| 0x7000160020 | reads object +0x48, pointer +0x30, then branchy update | I |
| 0x7000160290 | calls f_70001c8500 on global +0x6a8 plus 0x3210 | I |
| 0x7000160308 | copies three bytes out of 0xc8-stride record | I |
| 0x70001603a4 | writes three bytes into 0xc8-stride record fields | I |
| 0x7000160440 | copies four bytes from 0x14-stride record offsets 0x200..0x20f | I |
| 0x70001604d4 | copies 0xc8-stride record fields including 16-bit at +0xd | I |
| 0x70001605b8 | copies block then forwards to f_70000bb41c | I |
| 0x7000160718 | indexes 0x24-stride table at +0xd80 by byte argument | I |
| 0x7000160768 | reads 32-bit table entry at +0x7c8 indexed by x1 | I |
| 0x70001607a0 | reads +0x7ec table then stores byte at +0x210 | I |
| 0x7000160834 | bounds-checks x2 and tests an entry of 0xc8-stride record | I |
| 0x7000160864 | clears byte +0x7f of indexed 0xc8/0x14 record | I |
| 0x7000160880 | large play-event update calling f_70002059bc and f_70002803f0 | I |
| 0x7000160f90 | compares two 32-bit counters in ring at +0x818 | I |
| 0x7000160fd0 | large routine incrementing loop counter at sp+0x14 | I |
| 0x7000162560 | largest play-event routine calling f_7000d42554 and f_7001664f40 | I |
| 0x70001650f0 | tests +0x148 record kind equals 0 | I |
| 0x7000165160 | sets up timer values and calls f_70003a2350 | I |
| 0x7000165354 | checks state +0xbc 0xf and flag +0x10, calls f_70013f82b8 | I |
| 0x7000165480 | tests +0x148 kind 5 and value 0xd | I |
| 0x70001654c0 | iterates pointer list at +0x20 calling f_700032abb0 | I |
| 0x7000165550 | tests +0x148 record kind equals 6 | I |
| 0x70001655c0 | tests +0x148 kind 6 with unsigned comparison | I |
| 0x7000165628 | tests state +0xbc against mask 0x8600 then value 6 | I |
| 0x7000165694 | checks state +0xbc bitmask and byte +0x11 equals 0x1c | I |
| 0x7000165810 | tests +0x148 record kind equals 1 | I |
| 0x700016588c | checks state 0x26 and type value 0x1d | I |
| 0x70001658e0 | sets float 1.0 then reads +0x760 | I |
| 0x7000165c54 | lookup of pointer table at +0x48, entry +0x10 | I |
| 0x7000165c80 | lookup of pointer table at +0x48 using +0x14 index | I |
| 0x7000165cac | medium handler calling f_7001667c80 and f_70003a38e0 | I |
| 0x7000165f30 | tests counter +0x120 and ring count equal to 3 | I |
| 0x7000165fb0 | play-event setup tail-calling f_70017ccbe4 | I |
| 0x70001664c0 | loads manager at +0x660 and tail-calls f_70017ccb30 | I |
| 0x70001665a0 | handles fielder action via f_70001671c4 and f_70001674ec | I |
| 0x7000166748 | iterates 0x14-stride entries then calls f_7000184a04 | I |
| 0x70001668e0 | branchy handler on byte +0x125 calling f_70018881c0 | I |
| 0x7000166d38 | handles +0x125 flag path and calls f_70000b58b0 | I |
| 0x7000167014 | prepares arguments then tail-calls f_70001680ac | I |
| 0x70001671c4 | creates object id 0x2f then calls f_70000a88e0 | I |
| 0x70001674ec | creates object id 0x2e then updates pose | I |
| 0x700016766c | walks +0x48 to nested +0x18 and tests +0x1b5 | I |
| 0x7000167790 | resolves manager at +0x18 then calls f_700166a640 | I |
| 0x7000167924 | reads via f_70016703f0 then calls f_7001664f40 | I |
| 0x7000167b10 | calls f_7000329fb8 and f_70000c2d40 with x1=3 | I |
| 0x7000167c4c | tests four 32-bit fields +0x1c..+0x28 against x1 | I |
| 0x7000167c6c | range-checks x1 in 6..8 and compares +0x1c pair | I |
| 0x7000167ca0 | checks action id +0x50 <= 6 then calls f_70000b579c | I |
| 0x7000167e90 | clears byte +0x20f of entry selected by +0x120 | I |
| 0x7000168068 | queries f_700181c83c on +0x998 array, tests result 2 | I |
| 0x70001680ac | large animation update storing byte at +0x20e | I |
| 0x70001686e4 | forwards object field +0x8 to f_70000ccb68 | I |
| 0x70001686ec | reads child +0x40 then tests float at +0x418 | I |
| 0x7000168764 | calls f_70001c8d1c on subobject at +0x3270 | I |
| 0x70001687e8 | tail-calls f_70000be0bc with fields +0x8 and +0x120 | I |
| 0x70001687fc | manager +0x660 dispatch through f_70000c38a0 | I |
| 0x70001688c8 | guards with f_70000a8c50 then tests f_70001c8d1c result | I |
| 0x700016890c | early-outs via f_70000a8c50 then tails f_70000be0bc | I |
| 0x7000168950 | runs f_70000c38a0 chain and returns low bit | I |
| 0x70001689c8 | initialises structure via f_70001c8f44, stores +0x60 and +0x68 | I |
| 0x7000168be8 | calls f_700016c1f8 then stores pointer x8+0x6b8 at +0 | I |
| 0x7000168c24 | overwrites vtable pointer and calls f_700055b040 on child +0x18 | I |
| 0x7000168c5c | destructor calling f_7000168c24 then freeing object | I |
| 0x7000168c80 | initialises object, sets +0x8 to 0x2ed and +0x540 to 8 | I |
| 0x7000168d44 | destructor calling f_7000168d40 then freeing object | I |
| 0x7000168d68 | large update using f_7000de8238 and f_700167557c | I |
| 0x70001693d8 | copies block and updates via f_70000ec000 reading +0x538 | I |
| 0x7000169550 | large handler combining f_70017651d0 and f_7000d1cd98 | I |
| 0x700016a848 | vtable slot 5 handler using index at +0x590 | I |
| 0x700016b2ac | constructs three subobjects at +0x50, +0x5f8 and +0xba0 | I |
| 0x700016b2f0 | allocates 0x58 bytes and constructs through f_7000168be8 | I |
| 0x700016b644 | initialises object, sets +0x5e0 to 0x21, tails f_70005e6830 | I |
| 0x700016b7a4 | zeroes buffer and builds 0x10-aligned records | I |
| 0x700016b9ac | guards argument then forwards through f_70001693d8 to f_700016bd14 | I |
| 0x700016bbb0 | calls f_70005e69d0 twice on manager at +0x660 | I |
| 0x700016bc84 | checks two guards then calls f_7000169260 | I |
| 0x700016bd14 | calls f_700176612c on subobject at +0x16f0 | I |
| 0x700016bdc4 | computes address of 0x5a8-stride record plus offset | I |
| 0x700016bdd8 | resets fields of 0x5a8-stride record with many stores | I |
| 0x700016c090 | advances counter +0x18 then dispatches through f_7000206020 | I |
| 0x700016c1f8 | stores two 32-bit arguments and a vtable pointer at +0 | I |
| 0x700016c298 | destructor resetting vtable from +0x840 and freeing | I |
| 0x700016c2ec | grows buffer, allocates and memmoves existing elements | I |
| 0x700016c474 | builds two-int key and calls f_70013eda54 | I |
| 0x700016c538 | resolves object at +0x190 then calls f_700166ed40 | I |
| 0x700016c7c4 | computes zeroed vectors then calls f_70013f0260 | I |
| 0x700016c9b8 | large handler branching on f_70003488d4 result | I |
| 0x700016d198 | tests field +0x700 of transform result equals 0x13 | I |
| 0x700016d20c | checks field +0x300 equals 6 after f_70016703f0 | I |
| 0x700016d25c | reads via f_70016703f0 then calls f_700165c708 | I |
| 0x700016d374 | tests x0 masked with 1, writes constants at +0x1c/+0x24 | I |
| 0x700016d5d0 | stores packed byte constants into record at +0x794 | I |
| 0x700016d630 | allocates 0x5c bytes then calls f_7000197884 and f_700016da20 | I |
| 0x700016da20 | reallocates list node then tails f_700016db4c | I |
| 0x700016db4c | loads container at +0x7c8 and calls f_700016db7c | I |
| 0x700016db7c | frees nodes with f_70005b30e0 and rebuilds entries | I |
| 0x700016dec0 | destructor calling f_700016dcc0 then freeing object | I |
| 0x700016df74 | resets flags at +0x193 and +0x1b4 then calls f_70001b0418 | I |
| 0x700016e104 | sets flag +0x190 and float -1.0 then tails f_700016ece8 | I |
| 0x700016e468 | acts when +0x148 kind is 5, calls f_700016f0c8 | I |
| 0x700016e628 | large handler ending in tail call to f_7000171634 | I |
| 0x700016edd4 | guards index against 0x16 then calls f_70005e77a0 | I |
| 0x700016f034 | bounds-checks index then tails f_7000378560 or f_7000378670 | I |
| 0x700016f0c8 | large handler calling f_700016f770 and f_700143cc88 | I |
| 0x700016f6e4 | checks state 0x14 and byte +0xd equals 7 | I |
| 0x700016f770 | update calling f_700032c2d8 and f_700032b320 | I |
| 0x700016fad0 | returns whether +0x148 record kind is 5 | I |
| 0x700016fae4 | checks state 0x14 plus flag and value 7 | I |
| 0x700016fb38 | large routine calling f_70013f8878 and f_7001469be4 | I |
| 0x70001706e4 | large routine calling f_700146a30c and f_7001411540 | I |
| 0x7000170b9c | virtual dispatch through +0x268 slots 0x20 and 0x30 | I |
| 0x7000170bec | virtual dispatch through +0x268 then tails f_7000348988 | I |
| 0x7000170c44 | uses sinf and cosf then calls f_7001441024 | I |
| 0x7000171634 | huge state machine calling f_70014366a0 at 3596B | I |
| 0x7000172440 | queries action ids 0xc361 and 0xc378 via f_700143bf44 | I |
| 0x7000172480 | resolves node via flag bit then calls f_7001385abc | I |
| 0x70001724e8 | resolves node then reads 16-bit id for dispatch | I |
| 0x7000174ad0 | tests state +0xbc equals 0x1f | I |
| 0x7000174b30 | tests flag and type value +0xc against zero | I |
| 0x7000174b98 | tests type value +0xc equals 7 | I |
| 0x7000174bf8 | builds constant floats and calls f_7001443db0 | I |
| 0x7000174ca8 | tests state +0xbc against bitmask below 0x28 | I |
| 0x7000174d2c | checks state bitmask and byte +0x11 equals 0x1c | I |
| 0x7000174e90 | queries action id 0xc375 then calls f_700144b270 | I |
| 0x7000174ef4 | calls f_70001b0b68 and f_70000bebe4 after f_70000c2edc | I |
| 0x7000175090 | handles +0x148 record, calls f_700143de88 | I |
| 0x700017535c | checks guard then calls f_7000185d6c for +0x700 object | I |
| 0x70001759fc | compares nodes at +0x40 then calls f_700146ffa0 | I |
| 0x7000177b7c | large play-event routine calling f_700135027c | I |
| 0x7000178950 | resolves node and calls f_70001b1f50 with found target | I |
| 0x7000178a1c | forwards through f_70005e8834 and f_70005e6b40 | I |
| 0x7000178ab0 | tests byte +0xb minus 0x2b below 2 | I |
| 0x7000178b28 | fielding check calling f_700018310c, returns low bit | I |
| 0x7000178c40 | tests type value +0xc equals 7 | I |
| 0x7000178c94 | tails f_700143cbe0 with +0x148 record and 1 | I |
| 0x7000178f84 | runs action with four arguments through f_7001470468 | I |
| 0x7000179080 | huge routine updating via f_70000b1f40 and f_700135027c | I |
| 0x700017b4fc | compares f_70013f7b88 float result with 1.0 | I |
| 0x700017b584 | runs f_700017e400 then f_700165fe40 animation | I |
| 0x700017b8cc | large decision routine calling f_70018c1360 | I |
| 0x700017c218 | tests type value +0xc equals 10 | I |
| 0x700017c278 | large routine computing vectors via f_7001442e18 | I |
| 0x700017c888 | checks state 0x1f then byte +0xb in 0x2b..0x2d | I |
| 0x700017c94c | looks up array at +0x9e8 after flag test | I |
| 0x700017d18c | builds from list at +0x128 and calls f_7001869df4 | I |
| 0x700017d330 | jump table dispatch on x0-4 in range 0..0x64 | I |
| 0x700017d364 | computes float difference from f_70013f7b88 result | I |
| 0x700017d6b8 | checks +0x148 record then calls f_70013576dc | I |
| 0x700017d86c | checks action id 0xc375 and calls f_7000373e74 | I |
| 0x700017d8d4 | reads +0xa8 of object at +0x2d8 then calls f_700017c9d0 | I |
| 0x700017da44 | sets constant 0.08f then calls f_7001824b74 | I |
| 0x700017dc0c | bounds-checks +0x40 then calls f_7001824b74 with 0x13 | I |
| 0x700017dc88 | indexes 0x1f-based table then calls f_700184b3a0 | I |
| 0x700017df20 | large routine calling f_700017dc88 and f_7000186eac | I |
| 0x700017e400 | validates node then calls f_70000b5b78 | I |
| 0x700017e6e0 | checks guard then calls f_70018450e8 | I |
| 0x700017e814 | catch check calling f_70013f8148 and f_700017ecbc | I |
| 0x700017ecbc | tests state 0xf and flag +0x10 | I |
| 0x700017ed4c | range-tests state +0xbc below 0x29 with bitmask | I |
| 0x700017edbc | tests state +0xbc against mask for value 0x1b | I |
| 0x700017ee30 | calls sinf and cosf then tails f_7000170c44 | I |
| 0x700017efa0 | reads +0xf8 node after f_700166fe48 test | I |
| 0x700017effc | builds vectors from +0x560 object when +0x3bc positive | I |
| 0x700017f054 | indexes +0x40 and calls f_7001869df4 | I |
| 0x700017f1cc | builds from list at +0x128 calling f_7001869df4 | I |
| 0x700017f334 | same list build variant ending in f_70005e6b40 | I |
| 0x700017f480 | computes float via fma using value at +0x7f0 | I |
| 0x700017f4e8 | large handler tail-calling f_700025a5d0 | I |
| 0x700017fa60 | calls f_700025a5d0 and f_70001b0b68 in sequence | I |
| 0x700017ff30 | queries action id 0xc361 then calls f_700144b270 | I |
| 0x700017ffa8 | returns constant zero | I |
| 0x700017ffb0 | guards then tail-calls f_70000ebb50 | I |

</details>
<details>
<summary>0x7000180000 – 0x70001bffff · 377 functions</summary>

| Address | Role | Tag |
|---|---|---|
| 0x7000180050 | large ring handler calling f_700143ee50 and f_7001441368 | I |
| 0x7000180e78 | walks +0x358 container and returns 1 on match | I |
| 0x7000180ed4 | computes ring vectors with sinf and cosf | I |
| 0x7000180f90 | updates ring through f_7000203b5c and f_70001b0c6c | I |
| 0x7000181640 | validates node +0x8 and +0x10 then tests a value | I |
| 0x70001816c0 | tests node kind 1 at +0x8 with nonzero +0x10 | I |
| 0x7000181730 | tests node kind 6 then computes via f_7001469620 | I |
| 0x7000181788 | resets throw ring object to id 0xc361 and zeroes fields | I |
| 0x7000181a58 | ring query calling f_7000180f90 and f_700032a130 | I |
| 0x7000181bc4 | computes sqrt and calls f_700032a7e4 | I |
| 0x7000181eb4 | resolves +0x350 and +0x1a0 objects then checks +0xbc | I |
| 0x7000182690 | tests f_700135359c result sign on +0x10 subobject | I |
| 0x7000182730 | large routine storing 12-byte result at object start | I |
| 0x7000182cb4 | tests +0x18 bits 9 and 6 then tails f_7001443144 | I |
| 0x7000182d08 | sets counts 3 and 2 then calls f_700167557c | I |
| 0x7000182e40 | medium handler building an animation request | I |
| 0x700018310c | zeroes vectors and checks flag +0x1c6 | I |
| 0x7000183230 | max of f_70003488c8 result with zero | I |
| 0x70001832e8 | reaction routine calling f_700017dc88 and f_70007a9d74 | I |
| 0x7000183540 | checks state +0x40 in 0x1f..0x29, then calls six helpers | I |
| 0x70001836c4 | gets +0x728 singleton, tests +0xa8 == 0, tails f_70001761a4 | I |
| 0x7000183708 | clears byte and vector outputs, then calls f_7000179080 | I |
| 0x7000183774 | resolves object at +0x0; on miss tails f_7000348988, else reads +0x5b0+0x10 | I |
| 0x70001837b0 | ring update: six helper calls across 1188 bytes | H |
| 0x7000183cf4 | warm-up state update, builds sub-object at +0x193 via six calls | H |
| 0x7000184218 | virtual dispatch through +0x268 vtable slot +0x20, then reads +0x30 | I |
| 0x7000184260 | null-checks argument, then runs a five-call ring routine | I |
| 0x7000184490 | throw-ring setup calling f_700032a130 and f_70013f13b0 | H |
| 0x70001846d8 | stores comparison result at +0x178 and flag byte at +0x190 | I |
| 0x70001846f4 | indexes ring state by arg-1, calls f_70013f13b0 | H |
| 0x7000184844 | true when state +0x170 is 8 and +0x80+0x2c equals arg | I |
| 0x7000184870 | true when state +0x170 is 8 and action +0x2c is 5 | I |
| 0x7000184898 | true when state +0x170 is 8 and action +0x2c is 6 | I |
| 0x70001848c0 | true when state +0x170 is 8 and action +0x2c is 10 | I |
| 0x70001848e8 | true when state +0x170 is 8 and +0x30 is 5 | I |
| 0x7000184910 | true when state +0x170 is 8 and +0x30 is 3 | I |
| 0x7000184938 | true when state +0x170 is 8 and +0x30 is 4 | I |
| 0x7000184960 | true when state +0x170 is 8 and action +0x2c is 2 | I |
| 0x7000184988 | true when state is 8 and action +0x2c is 3..5 | I |
| 0x70001849b4 | true when state +0x170 is 8 and action +0x2c is 3 | I |
| 0x70001849dc | true when state +0x170 is 8 and action +0x2c is 7 | I |
| 0x7000184a04 | pre-pitch wait update, inverts f_70000c44b0 result into x25 | I |
| 0x7000184dc8 | pickoff chance: reads +0x660, calls f_70000c1230 with 3, branches 0..2 | I |
| 0x7000184eb4 | returns +0xc0 object for state 6 or 8, tails f_7000320da4 | I |
| 0x7000184eec | for state 5 or 8 loads +0xd0 and calls f_70002a8228 | I |
| 0x7000184f3c | for state 5 or 8 loads +0xd0 and calls f_70002a8228 | I |
| 0x7000184f8c | for state 5 or 8 loads +0xd0 and calls f_70002a8228 | I |
| 0x7000184ff8 | for state 5 or 8 loads +0xd0 and calls f_70002a8228 | I |
| 0x7000185048 | for state 5 or 8 loads +0xd0 and calls f_70002a8228 | I |
| 0x7000185098 | for state 5 or 8 loads +0xd0 and calls f_70002a8228 | I |
| 0x70001850e8 | when +0x174 is 5, passes +0x88 object to f_70002a8228 | I |
| 0x700018514c | true when state +0x170 is 1 and byte +0x80+0x37 is 0 | I |
| 0x7000185174 | validates +0x148 handle type 0, then masked +0xc0 equals 0x1c | I |
| 0x70001851c8 | validates +0x148 handle then runs f_7000349ad8 over the pair | I |
| 0x70001852e4 | returns 0 unless +0x148 handle type +0x8 is set | I |
| 0x7000185378 | scans +0x148 handle of nonzero type via f_7000349ad8 | I |
| 0x7000185448 | requires +0x148 handle type 1 then calls f_7001410bd0 | I |
| 0x70001854f8 | true when +0x148 handle type +0x8 is 1 | I |
| 0x700018550c | classifies +0x148 handle type 1, 4 and 0x11 in a switch | I |
| 0x7000185794 | tests handle at +0x148 for type 4, then ring update | I |
| 0x7000185948 | predicted-catch ring update calling f_7001469620 and f_70014699e0 | H |
| 0x7000185d6c | tests +0x40 in 0x21..0x24, drives ring state | I |
| 0x70001864c0 | checks global +0x818 slot +0x18, returns bool | I |
| 0x700018662c | guards three predicates then calls f_70001884a4 | I |
| 0x70001866e0 | tests flag 0xa via f_7001442e18, reads +0x18 | I |
| 0x7000186790 | checks byte +0x540 and handle type 4, returns bool | I |
| 0x70001868b0 | returns true when handle type id equals 1 | I |
| 0x7000186918 | if state +0x1818 is 5, tail f_7000348988 | I |
| 0x7000186974 | compares two actors handles +0x148, runs ring logic | I |
| 0x7000186bf8 | returns constant 5 after f_70001b0bb4 test | I |
| 0x7000186c8c | picks ring target via f_7000165c80 and f_7000165cac | I |
| 0x7000186eac | range-checks +0x40 in 0x1f..0x29, dispatches pose helper | I |
| 0x700018712c | working-ring path update via f_7001385acc and f_700143bf44 | H |
| 0x7000187528 | builds animation pose targets via f_7001465fe8 family | H |
| 0x7000187a8c | range-checks +0x40 then calls f_700181a6bc, f_700181c83c | I |
| 0x7000187d20 | calls f_7000187528 with -1.0f then 6.0f | I |
| 0x7000187d50 | clears +0x178 then loops ring test f_700018662c | I |
| 0x700018832c | returns 0 or 1 around f_70001b0bb4 | I |
| 0x700018840c | returns inverse of f_70000aaae0 result | I |
| 0x7000188458 | byte-tests f_70001b080c then calls f_70001864c0 | I |
| 0x70001884a4 | three-arg working-ring update picking one of two candidates | H |
| 0x7000188a40 | validates throw-ring argument then calls f_700025a7c0 | C |
| 0x7000188b08 | working-ring refresh: f_700018662c then f_700025a5d0 | H |
| 0x7000188e7c | ring geometry build via f_700143cbe0 and f_700143de88 | H |
| 0x700018949c | checks field +0x170 then accumulates a float | I |
| 0x7000189acc | if arg +0xc0 is 0x45, tests f_70000a7170 | I |
| 0x7000189b4c | tests sign bit of +0xa8 then tail f_70013f1090 | I |
| 0x7000189bc8 | throw-start action step, driven by ACT_THROW_START caller | H |
| 0x700018aa04 | throw follow-through step calling f_7000186c8c | H |
| 0x700018af80 | true when handle type 1 holds non-null payload | I |
| 0x700018aff0 | true when handle type 6, then tail f_700025a5d0 | I |
| 0x700018b098 | ring visual update via f_7001436c00 and f_7001436de0 | H |
| 0x700018b250 | forwards object +0x0 to f_70001b0c6c, reads +0x8 | I |
| 0x700018b724 | true when +0xbc is 0x23, byte +0x10 clear | I |
| 0x700018b778 | true when +0xbc is 0x29 and +0x0 is 2 | I |
| 0x700018b7d0 | handle type 6 predicate with payload compare | I |
| 0x700018b840 | handle type 6 predicate, payload variant | I |
| 0x700018b8c0 | handle type 6 predicate, third payload variant | I |
| 0x700018b940 | type 6 predicate comparing payload with the argument | I |
| 0x700018b9b0 | tests byte +0x10 and id +0xc against table +0x9e8 | I |
| 0x700018ba0c | compares id +0xc with 0x48 after table lookup | I |
| 0x700018ba64 | compares id +0xc with 0x49 after table lookup | I |
| 0x700018bac0 | handle type 6 predicate, fourth payload variant | I |
| 0x700018bb4c | resolves object via f_70003488e0 then updates ring pose | H |
| 0x700018bca8 | virtual call through +0x268 object, slot +0x30 | I |
| 0x700018bd00 | ring query reading object +0x48, then pose compare | H |
| 0x700018c0e4 | bitmask switch on +0x40 minus 5, calls f_700021b290 | I |
| 0x700018ca2c | large per-action dispatch calling f_700021b290, f_700021a568 | H |
| 0x700018f374 | compares float +0x1dc with state float +0x710 | I |
| 0x700018f39c | selects code 0x41 or 0x42 from a state compare | I |
| 0x7000190210 | resolves event via f_700012cedc, reads byte +0x10 | I |
| 0x7000190498 | hit reaction: picks constant 0xc then calls f_700146fd54 | I |
| 0x7000190fa0 | returns whether handle type id is 1 | I |
| 0x7000191008 | queries two globals then compares the pair | I |
| 0x7000191150 | three f_7000349ad8 lookups then byte test | I |
| 0x7000191390 | range-checks +0x40 then calls f_700181a6bc pose helpers | I |
| 0x7000191670 | calls f_70014366a0 with 3 on handle +0x148 | I |
| 0x70001916f8 | action update comparing a field with zero | I |
| 0x7000191ac4 | very large action dispatcher, 11.7 KB body | H |
| 0x7000194864 | range test on +0xbc between 0x1f and 0x25 | I |
| 0x70001948fc | matches id +0xc 5 while global +0x808 count is low | I |
| 0x7000194974 | true when +0xbc is 0xb and +0x0 is 0x1f | I |
| 0x70001949d0 | large ring evaluator tail-calling f_70013f7a80 | H |
| 0x7000196758 | copies a buffer with memcpy between f_70005e8834 calls | C |
| 0x70001967f0 | ring geometry from f_700175db14, f_700175db30, f_700175db50 | H |
| 0x7000196d60 | switches on +0x40 then applies ring transform | I |
| 0x7000196f28 | compares byte +0x7 with 6 after id lookup | I |
| 0x7000196f78 | loco ring update calling f_7000265380 and f_70000c577c | C |
| 0x70001971c8 | wraps f_70005e8834 using field +0x38 | I |
| 0x7000197234 | ring update calling f_700032b648 and f_7001469d50 | H |
| 0x70001973a4 | sets value 0x2b through f_700018688e4 | I |
| 0x70001973c4 | sets value 0x35 through f_700018688e4 | I |
| 0x70001973e8 | stores byte +0x1c4 then tail f_7000d4598c | I |
| 0x7000197424 | high-traffic state query calling f_70013f9b44 | H |
| 0x7000197724 | compares float +0x1e0 with state float +0x710 | I |
| 0x700019774c | resolves id 0xc375 then calls f_700144b270 | I |
| 0x70001977a0 | type 1 handle with non-null payload predicate | I |
| 0x7000197804 | wrapper reading +0x268, tail f_7000197884 | I |
| 0x7000197884 | grows a vector: allocates, memmoves, re-inits | C |
| 0x70001979f8 | handles +0xbc 0x23 then writes pose fields +0xe4, +0x74 | I |
| 0x7000197d00 | returns constant zero | I |
| 0x7000197d10 | allocates and zeroes an array: new[] then memset | C |
| 0x7000197ed0 | thunk into f_70002fb688 (Prepitch Ring) | C |
| 0x7000197f00 | stores a 16-byte argument pair at +0x0 | I |
| 0x7000197f20 | initialises object from global +0xe28, zeroes +0x18 | I |
| 0x7000197f40 | thunk into f_70002a7fc8 | I |
| 0x7000197f70 | initialises object from global +0xe30, stores +0x10 | I |
| 0x7000197f90 | constructor storing global +0xe38 and self pointer +0x10 | I |
| 0x7000197fd0 | constructor storing global +0xe40, self at +0x20 | I |
| 0x7000198020 | thunk into f_70002f3ae8 | I |
| 0x7000198050 | zeroes +0x10 and stores argument pair at +0x0 | I |
| 0x7000198070 | stores the argument pair at +0x0 | I |
| 0x7000198090 | thunk into f_70002e235c (Pitcher Prepitch) | C |
| 0x70001980c0 | thunk into f_700029c448 (SCREAM audio) | C |
| 0x70001980f0 | thunk into f_700028ff1c (Bullpen Catcher Receive) | C |
| 0x7000198120 | thunk into f_70002c3fb4 | I |
| 0x7000198150 | thunk into f_7000304604 (Runner reaction ring) | C |
| 0x7000198180 | thunk into f_70002d8b28 | I |
| 0x70001981b0 | thunk into f_70002cc554 | I |
| 0x70001981e0 | thunk into f_7000275a74 | I |
| 0x7000198210 | thunk into f_70002845c4 (BatterPostPitchRing) | C |
| 0x7000198240 | thunk into f_7000265b5c (LFBallboyStool) | C |
| 0x7000198270 | thunk into f_7000326e14 | I |
| 0x7000198294 | memsets 0x64c bytes and stores result at +0x670 | C |
| 0x7000198300 | memsets 0x64c bytes then sets count +0x674 | C |
| 0x7000198478 | fills int32 table with 0..4 at +0x8 | I |
| 0x7000198498 | zero-fills 0xc0 bytes of the object | I |
| 0x70001984cc | zero-fills 0xc0 bytes, has no callers | I |
| 0x7000198500 | resets ring state and sets field +0x9c to 2 | I |
| 0x7000198710 | rewrites +0xa0 from itself, calls f_70013f1200 | I |
| 0x7000198b28 | initialises ring object and clears +0x688, +0x698 | I |
| 0x7000198b70 | releases ring buffers +0x688, +0x690, tail f_70001982fc | I |
| 0x7000198bf0 | grows a 0x20-byte-stride vector, tail f_7000198d00 | C |
| 0x7000198d00 | switches on element type 3 or 4 building ring pose | I |
| 0x7000199060 | large ring build loop calling f_7000198d00 | H |
| 0x700019a410 | initialises three ring objects then tail f_700019a530 | I |
| 0x700019a530 | initialises the ring block at object +0x8480 with memset | C |
| 0x700019a8ac | reads ring block +0x8480 field +0x30, tails f_7000198b70 | I |
| 0x700019aa20 | empty 16-byte stub with one caller | H |
| 0x700019aa30 | ring rebuild driver calling f_700019a530 | H |
| 0x700019ae60 | reads pointer at +0x858 then a hidden update | I |
| 0x700019b020 | ring rebuild using memmove and f_700019b160 | C |
| 0x700019b160 | works on ring block at +0x84b0, tails f_700019b300 | I |
| 0x700019b300 | works on ring block at +0x8498, calls f_700019b930 | I |
| 0x700019b500 | builds ring block at +0x8480, calls f_70001993c8 | C |
| 0x700019b700 | updates ring block at +0x8480, calls f_7000199060 | I |
| 0x700019b8f0 | scans the list at +0x8480 in 8-byte steps for a match | I |
| 0x700019b930 | ring entry update reading LD64[x1] | H |
| 0x700019bdd0 | handle type 0 with non-null payload predicate | I |
| 0x700019be40 | large ring evaluator, 914 hidden operations | H |
| 0x700019ccf0 | handle type 1 predicate | I |
| 0x700019cd60 | handle type 1 predicate, second copy | I |
| 0x700019cdc8 | tests flag bit 3 at +0x18 and float +0xac | I |
| 0x700019ce80 | type 6 test then reads payload +0x10 | I |
| 0x700019cf50 | handle type 6 predicate with payload | I |
| 0x700019cfd0 | handle type 6 predicate, another payload variant | I |
| 0x700019d048 | compares float +0xac then calls f_7001442e18, second copy | I |
| 0x700019d0f0 | type 1 test then byte +0x10 of second argument | I |
| 0x700019d14c | calls f_700146a2b8 then tests byte +0x10 | I |
| 0x700019d1bc | ring update with type-3 branch, reads LD64[x1] | I |
| 0x700019d564 | matches id +0xc 0x21 guarded by global +0x808 | I |
| 0x700019d5c4 | calls f_700146b360 then tests byte +0x10 | I |
| 0x700019d650 | ring allocate and init ending in f_700019e9e0 | H |
| 0x700019dd80 | rebuilds ring block +0x8498, stores span at +0x30 | I |
| 0x700019e480 | rebuilds ring block +0x84b0, stores span at +0x18 | I |
| 0x700019ea00 | reallocates ring vector storage then calls f_700019e9e0 | C |
| 0x700019eb60 | very large ring build, 1236 hidden operations | H |
| 0x700019fec0 | ring interpolation pass calling f_70001a0440 | H |
| 0x70001a0440 | lerps three floats at +0x14, tail f_70000001d0 | I |
| 0x70001a0890 | constructs object from three args, zeroes +0x34 | I |
| 0x70001a0930 | reads type-6 handle +0x148 then huge 2321-op body | I |
| 0x70001a2dbc | range test above 3 selecting constant 0x18 | I |
| 0x70001a2e20 | calls f_700140f098 then tests +0xbc 0x11 | I |
| 0x70001a2e90 | type 5 predicate then tail f_70014661d0 | I |
| 0x70001a2eb8 | switch on action id 3, reads global +0x6a8 | I |
| 0x70001a2f70 | type 1 or 6 test, tail f_700146d688 | I |
| 0x70001a3000 | type 1 or 6 test, tail f_700146d640 | I |
| 0x70001a3090 | resolves ids 0xc378 and 0xc361, tails f_700143bf3c(4) | I |
| 0x70001a30d0 | handle type 1 predicate with payload check | I |
| 0x70001a3140 | resolves id 0xc377 then calls f_700144b270 | I |
| 0x70001a31f0 | handle type 1 predicate, payload variant | I |
| 0x70001a3260 | type 1 then pose calls f_700146d7c4, f_700146ef64 | I |
| 0x70001a3360 | type 1 test then tail f_700146d7c4 | I |
| 0x70001a33dc | tests id +0xc non-zero with global +0x808 guard | I |
| 0x70001a3430 | handle type 1 predicate, third payload variant | I |
| 0x70001a34b0 | type 1 test then tail f_7001403ee0 with 0x21 check | I |
| 0x70001a3e80 | action step with 748 hidden ops, calls f_700021fce0 | H |
| 0x70001a4a40 | action step calling f_7000184870 and f_70001848e8 | H |
| 0x70001a4e50 | large action step, 873 hidden operations | H |
| 0x70001a5cb0 | entry running f_70001a0890, f_70001a0b00, f_70001a3514 in order | C |
| 0x70001a6704 | resolves type-1 handle payload then tail f_7001404e30 | I |
| 0x70001a67ec | reads two floats at +0x14, tail f_70014040d0 | I |
| 0x70001a684c | big action step, 943 hidden ops, ends in f_700144338c | H |
| 0x70001a7900 | 631-line action step reading byte +0x336 | I |
| 0x70001a8220 | action step with 413 hidden ops calling f_7000329c4c | H |
| 0x70001a88d0 | action step calling f_7000188a40 and f_7000187d20 | I |
| 0x70001a9138 | reads handle +0x148 then calls f_700032c764 | I |
| 0x70001a9270 | tail-calls f_7001401ae0 after 73 hidden ops | H |
| 0x70001a93b4 | reads handle +0x148 then a 686-op body | H |
| 0x70001a9f60 | handle +0x148 lookup then 44 hidden ring ops | I |
| 0x70001aa054 | compares bytes +0x6 and +0x7 of the object | I |
| 0x70001aa0b4 | tests byte +0x1f0 then calls f_7000329cec | I |
| 0x70001aa140 | reads handle +0x148 then 644-op body calling f_70014047e0 | H |
| 0x70001aace0 | small wrapper calling f_700144b3c0 | I |
| 0x70001aad30 | catch update setting x0 = 4 and computing two bools | I |
| 0x70001aaef0 | type 6 predicate then tail f_700146a7f8 | I |
| 0x70001aaf20 | 1118 hidden ops, reads pointer at +0x20 | H |
| 0x70001ac1a0 | reads third-argument handle +0x148 then a 684-op body | H |
| 0x70001acd38 | matches id +0xc 0x61 guarded by global +0x808 | I |
| 0x70001acd98 | true when +0xbc is 0x17 and +0x0 is 0 | I |
| 0x70001acdf0 | resolves id 0xc377, stores result at +0x3b8 | I |
| 0x70001ace50 | huge catch-selection routine, 1345 hidden operations | H |
| 0x70001ae260 | catch-ring setup: memsets data then calls f_70013f912c | C |
| 0x70001ae9e0 | offsets the first argument by +0x9d8, 16-byte leaf | I |
| 0x70001aee70 | calls f_70000a7770 then 50 hidden ops | I |
| 0x70001aefc0 | deflection catch: 210 hidden ops, tail f_70005b19d0 | H |
| 0x70001af3a8 | ctor storing argument at +0x8 and global +0x880 at +0x0 | I |
| 0x70001af784 | vtable slot 14 computes atan2f heading, tail f_70013f1090 | C |
| 0x70001afc5c | virtual dispatch through slot +0xd0 then f_70001afdcc | I |
| 0x70001afdcc | guarded loop over entries at +0x10, exits when float count <=0 | I |
| 0x70001aff50 | zeroes stack temporaries then calls f_70001afc5c with two args | I |
| 0x70001aff80 | clears the x1 output block and tail-calls the +0xd0 vtable slot | I |
| 0x70001affc8 | clears a 32-byte output then fills it from the +0x8 object | I |
| 0x70001b0250 | clears x1 output block then builds result from the +0x8 child | I |
| 0x70001b0308 | constructs the child at +0x8, clears +0x20, stores a count at +0x34 | I |
| 0x70001b0394 | indexes the +0x128 table by the float key at +0x44 | I |
| 0x70001b0448 | finds the entry in the +0x728 array keyed by +0x44, updates it | I |
| 0x70001b05f4 | clears the +0x50 flag and starts a 15.0f timer via f_700015518c | I |
| 0x70001b06c0 | fetches the +0x38 sub-object and dispatches through the +0x760 table | I |
| 0x70001b0840 | reads state words +0x190/+0x198 and returns the +0x4c0 table entry | I |
| 0x70001b08f4 | returns byte +0x124 of the entry selected by the float at +0x44 | I |
| 0x70001b091c | multiply plus fma over the 12-byte +0x718 rows, returns a float | I |
| 0x70001b0970 | returns sqrt of an fma over the 12-byte +0x718 rows | I |
| 0x70001b09c8 | walks the +0x128 array calling f_7000160768 and f_70001607a0 per entry | I |
| 0x70001b0b68 | returns pointer +0x8 of the entry selected by the float at +0x44 | I |
| 0x70001b0b90 | multiplies the +0x7d4 array value at index +0x40 by a constant | I |
| 0x70001b0bb4 | returns a value only when index +0x40 <= 9, else 0 | I |
| 0x70001b0bf8 | resolves the +0x998 handle and returns its u16 at +0x9a | I |
| 0x70001b0c44 | chains the +0x38 lookup, f_700135359c on +0x10, returns pointer +0x190 | I |
| 0x70001b0c88 | tail-calls f_700135027c on the +0x10 field of the +0x38 child | I |
| 0x70001b0ca4 | tail-calls f_700135751c on the +0x10 field of the +0x38 child | I |
| 0x70001b0cdc | calls f_70001b05f4, sets byte +0x50 to 1, then f_70002803f0 | I |
| 0x70001b0d1c | advances the +0x48/+0x50 two-phase state using sinf and cosf | I |
| 0x70001b1064 | runs the ring phase update through f_70001b12a0, f_70001b1460, f_70001b15a4 | I |
| 0x70001b12a0 | vector math over five f_7000010xxx helpers building a result | I |
| 0x70001b1460 | computes a heading with sinf/cosf/atan2f then calls f_70013553f0 | I |
| 0x70001b15a4 | reads the float at +0x4, releases a temporary, runs the ring helpers | I |
| 0x70001b16e0 | ring constructor: builds the base then every +0x8f0 member component | I |
| 0x70001b1b48 | destructor: releases +0x28 members then tail-calls base destructor f_700016b53c | I |
| 0x70001b1e10 | deleting destructor: calls f_70001b1b48 then frees the object | I |
| 0x70001b1e74 | forwards the +0x31c8 member pointer to f_700035429c | I |
| 0x70001b1e7c | forwards the +0x31c8 member pointer to f_700035429c | I |
| 0x70001b1fa4 | compares the +0x8 game-state value with 8 and returns 0 | I |
| 0x70001b1ffc | returns pointer +0x10 of the +0x18 child, or 0 | I |
| 0x70001b202c | forwards the +0x8 child and the caller key to f_700015a95c | I |
| 0x70001b2064 | forwards the +0x8 child to f_700015e5a8 | I |
| 0x70001b20a0 | calls f_7000205f00 with the caller key when the singleton exists | I |
| 0x70001b20fc | tail-forwards the +0x8 child to f_7000165c54 | I |
| 0x70001b2120 | tail-forwards the +0x8 child to f_7000165c80 | I |
| 0x70001b2144 | passes the +0x40 key of the second object to f_7000167c4c | I |
| 0x70001b21b4 | tail-forwards the +0x8 child to f_700015ef90 | I |
| 0x70001b21e4 | dispatches on the 0x13f key and clears a flag byte afterwards | I |
| 0x70001b27ec | fielder decision: tests f_70000a7620 flags then runs f_70001b29c4 and f_70001b39c0 | I |
| 0x70001b29c4 | checks f_70000a7360 then reads the +0xf18 slot | I |
| 0x70001b2a90 | returns the +0x1728 fallback when the +0x3188 pointer is null | I |
| 0x70001b2aa8 | returns the +0x1728 fallback when the +0x3188 pointer is null | I |
| 0x70001b2ac0 | allocates the +0x8f0 component and initialises it with f_70001d80ec | I |
| 0x70001b2b74 | replaces the pointer at +0x0 and releases the old via f_70001d8ab4 | I |
| 0x70001b2c20 | allocates the +0x8f0 component and initialises it with f_700020c3cc | I |
| 0x70001b2cd4 | replaces the pointer at +0x0 and destroys the old with f_700020c7bc | I |
| 0x70001b2d80 | allocates the +0x8f0 component and initialises it with f_7000259ac0 | I |
| 0x70001b2e40 | allocates the +0x8f0 component and initialises it with f_70002432d0 | I |
| 0x70001b2f00 | allocates the +0x8f0 component and initialises it with f_7000243b30 | I |
| 0x70001b2fb4 | replaces the pointer at +0x0 and destroys the old with f_7000243ba8 | I |
| 0x70001b3060 | allocates the +0x8f0 component and initialises it with f_7000262b68 | I |
| 0x70001b3120 | allocates the +0x8f0 component and initialises it with f_70003540e0 | I |
| 0x70001b31d4 | replaces the pointer at +0x0 and destroys the old with f_7000354110 | I |
| 0x70001b3280 | allocates the +0x8f0 component and initialises it with f_700020e144 | I |
| 0x70001b3334 | replaces the pointer at +0x0 and destroys the old with f_700020e1e8 | I |
| 0x70001b33e0 | allocates the +0x8f0 component and initialises it with f_70003a7b98 | I |
| 0x70001b3494 | replaces the pointer at +0x0 and destroys the old with f_70003a7ca4 | I |
| 0x70001b3540 | emits two f_70005e6830 messages, ids 0xa3 and 0xe2 | I |
| 0x70001b36c0 | tests bit (1<<id at +0x700) against a 0x1a-wide mask | I |
| 0x70001b3960 | resets +0x10/+0x14 then dispatches through [x8+0x18] | I |
| 0x70001b39c0 | switches on byte +0x30 and calls f_70001b3d78 and f_70001c0c9c | I |
| 0x70001b3d78 | resolves a global with f_70000a77f0 then queries f_7000203b5c and f_7000203b7c | I |
| 0x70001b3ea0 | memsets a large record then fills it by the +0xb kind switch | I |
| 0x70001b4650 | builds a record and checks the f_7000349ad8 lookup before finishing | I |
| 0x70001b4a3c | converts the event and stores a byte through the pointer at +0x14 | I |
| 0x70001b4e1c | dispatches on the +0x16 kind byte and tail-calls f_7000574c40 | I |
| 0x70001b5410 | main ring per-frame update driving f_70001b7760, f_70001b7ac4, f_70001b7d80, f_70001b7ec0 | I |
| 0x70001b7370 | runs the +0x1e520 sub-object through f_70001b7ec0 | I |
| 0x70001b74c8 | evaluates the +0x1e000 sub-state and returns code 4 on one path | I |
| 0x70001b7760 | guard test via f_700032b648 then updates the +0x1e558 state | I |
| 0x70001b7ac4 | switches on the +0xbc action id, case 0xf | I |
| 0x70001b7c9c | reads the pointer at +0x1e548 and calls f_7000185794 | I |
| 0x70001b7d80 | reads the +0x818 slot and updates through f_7000329ec4 and f_7000329cc4 | I |
| 0x70001b7e80 | compares distances via f_7000de8290 and returns 0 or 1 | I |
| 0x70001b7ec0 | dispatches on the byte at x2 into the ring sub-updaters | I |
| 0x70001b8224 | runs the catch and hold update, choosing a value by float test | I |
| 0x70001b8600 | reads the argument id at +0x4 and calls f_70001b89a0 and f_70001b8a40 | I |
| 0x70001b89a0 | returns true when +0xbc is 0x1f and the +0x10 bit is set | I |
| 0x70001b8a40 | tests +0xbc equals 0x1f plus the +0x10 bit, second variant | I |
| 0x70001b8acc | picks a candidate by comparing its +0x18 field with 3 | I |
| 0x70001b8e94 | tests +0x174 equals 3 then tail-calls f_7000184938 | I |
| 0x70001b8f14 | early-outs on the +0x1e byte then switches over a 4-way action code | I |
| 0x70001b94c0 | compares byte +0x15 of the +0x10 child with x1[0] | I |
| 0x70001b9510 | updates the +0x1e000 state through f_700032a3c4 and f_700033a5f0 | I |
| 0x70001b967c | sets the +0x4f flag after running the ring phase helpers | I |
| 0x70001b9b64 | largest ring updater: switches on action, calls f_700032a9e4 and f_700032b640 | I |
| 0x70001bb29c | compares the +0x1e558 pointer with x1 and rebuilds it | I |
| 0x70001bb3c0 | range-checks +0xbc minus 6 and tests byte +0x13 against 0x58 | I |
| 0x70001bb444 | resets the +0x1e538 block and queries f_70001b20fc and f_70001b2120 | I |
| 0x70001bb580 | takes the kind-6 +0x148 record then tail-calls f_7001469ddc | I |
| 0x70001bb5b0 | takes the kind-6 +0x148 record then tail-calls f_7001469e84 | I |
| 0x70001bb5e0 | chains f_7001460f8c then tail-calls f_70014602f4 | I |
| 0x70001bb610 | handles the +0x148 record with kind 1, then further work | I |
| 0x70001bb7c0 | computes an angle with atan2f when the +0x4c0 state equals 1 | I |
| 0x70001bb8b0 | checks +0x310 in 9..10 then compares a 1.5f threshold | I |
| 0x70001bd824 | returns 1 when the +0x1e000 state float test succeeds | I |
| 0x70001bda4c | reads the +0x1e558 pointer and calls f_70001b0c6c when set | I |
| 0x70001bdb00 | tests the +0x148 record with kind 0 and non-null data | I |
| 0x70001bdb70 | takes the kind-6 +0x148 record then tail-calls f_7001469d50 | I |
| 0x70001bdba0 | tests a flag bit in byte +0x10 of the f_7001460f8c result | I |
| 0x70001bdc10 | takes the kind-0 +0x148 record then tail-calls f_70013f8878 | I |
| 0x70001bdc40 | converts the f_7000329fb8 result to float and compares via f_7000de8290 | I |
| 0x70001bdc80 | compares the +0xc child field with the +0x9e8 value | I |
| 0x70001bdcd0 | wraps the +0x8 index modulo the +0x100 limit and reads +0xc0[index] | I |
| 0x70001bdd6c | returns true unless the child kind equals 7 near +0x9e8 | I |
| 0x70001bdee0 | requires kind 0 with a +0x10 pointer and the +0x13 byte mask | I |
| 0x70001bdf80 | picks a flag by comparing the action id with 4 | I |
| 0x70001be1fc | counts ring entries, incrementing except for states 1 and 8 | I |
| 0x70001be8c0 | checks the u16 tag 0xd78 on the +0x10 child | I |
| 0x70001be960 | gates on bytes +0x1c and +0x20 then compares f_70001a2dbc with 6 | I |
| 0x70001bea30 | updates the ring state, checking the masked byte against 0x58 | I |
| 0x70001bec5c | early-outs unless +0x1e558 has byte +0x1c and a pointer | I |
| 0x70001bedf4 | huge ring decision routine comparing against the f_700033a5f0 result | I |

</details>
<details>
<summary>0x70001c0000 – 0x70001fffff · 259 functions</summary>

| Address | Role | Tag |
|---|---|---|
| 0x70001c0a8c | queries f_7000185794 with 0 and 1, returns bit 0 | I |
| 0x70001c0ad0 | scales the f_7000217a30 float by the value at x19 | I |
| 0x70001c0b30 | virtual call via +0x60 then checks byte +0x9 equals 0xa | I |
| 0x70001c0c40 | scales the f_7000217a30 float using the f_70002179d0 getter | I |
| 0x70001c0c9c | rebuilds the record with f_70001b3ea0 then formats a from-to message | C |
| 0x70001c0cdc | resets the three play-candidate tag rings at +0x0, +0xf28, +0x1e50 | C |
| 0x70001c137c | constructor: base, ring at +0x8, memset, then the +0x3210 block | I |
| 0x70001c143c | destructor: frees +0x35c0 and +0x35f0 then tail-calls f_70001b1b48 | I |
| 0x70001c1490 | allocates 0x35f8 bytes then runs the constructor f_70001c137c | I |
| 0x70001c1cb0 | destroys the +0xa60 object then tail-calls f_700023114c | I |
| 0x70001c1d90 | range-checks the id 6..0x2d6 then switches via a +0xf06 table | I |
| 0x70001c2384 | checks the +0x3010 counter and dispatches on the +0x700 id | I |
| 0x70001c246c | reads byte +0x2a and the +0x3210 block, calls f_70001c8500 | I |
| 0x70001c2630 | event handler driving f_70001c3a4c and f_70001c39dc plus global lookups | I |
| 0x70001c2d80 | loads the +0x0 handler then calls f_70001c2630 and f_7000348f8c | I |
| 0x70001c2f74 | clears pointers +0x8..+0xd8 and stamps a constant at +0x8 | I |
| 0x70001c2fb8 | clears +0x14 and sets state +0xd0=2 when the +0xd18 mask matches | I |
| 0x70001c315c | returns early unless the +0xd18 bit is set, then tests below 2 | I |
| 0x70001c32d8 | clears +0x14 and +0xd4/+0xd8 and stores a new +0xd0 state | I |
| 0x70001c34c0 | resets +0x10/+0x14 and the +0xd0 state block | I |
| 0x70001c3620 | indexes 0x790-byte rows by (x9 & 0x7f) then calls f_7001341c20 | I |
| 0x70001c3710 | on flag, calls f_70002062e8 then clears the +0xb8/+0xc8 pairs | I |
| 0x70001c3820 | same flag-gated f_70002062e8 call, returns 0 | I |
| 0x70001c3930 | increments the counter then reinitialises the +0x28..+0x48 handles | I |
| 0x70001c39dc | bumps the 0x790-row counter and calls f_70001c3620 | I |
| 0x70001c3a4c | chooses a phase code from +0x16e then calls f_70001c3b44 | I |
| 0x70001c4460 | big per-frame update calling f_70001c3820 and the global accessors | I |
| 0x70001c65c4 | returns 1 when the f_700032a130 record differs from the argument | I |
| 0x70001c6694 | builds a 0x1000/0x4000/0x8000 mask for the +0xd18 flags | I |
| 0x70001c6714 | tests bit 0x400 via f_70001c315c and masks the result out | I |
| 0x70001c6764 | gated by f_70000a77b0, walks the +0x128 list via f_70003387f0 | I |
| 0x70001c68e0 | sub-constructor: base at +0x8, clears +0x10, builds +0x18 | I |
| 0x70001c69f8 | stores x1 into +0x210[x2] or clears the +0x210..+0x228 block | I |
| 0x70001c6a5c | destructor: installs the +0xea0+0x10 vtable and frees +0x278 | I |
| 0x70001c6ac0 | deleting destructor: calls f_70001c6a5c then frees the object | I |
| 0x70001c6ae4 | tests flag bits in the +0xd60 dword array indexed by x0 | I |
| 0x70001c6b10 | uses the +0x90 sub-object and updates through f_7000339338 | I |
| 0x70001c6bc0 | reads the +0x700 id, calls f_70000a82e0, compares +0x14 above 0 | I |
| 0x70001c6d80 | if +0x1f0 is set, forwards the +0x90 sub-object to f_7000339338 | I |
| 0x70001c6de0 | stores the resulting byte into +0x288 after the global lookup | I |
| 0x70001c6fb8 | range-checks the id against 0x21e and 0x292 then tail-calls f_700033940c | I |
| 0x70001c7368 | ANDs the f_70000b43b0 result with x1 and stores byte +0x2a9 | I |
| 0x70001c78d0 | tests flag +0x1f0, saves registers, stores x20 at +0x210 | I |
| 0x70001c8390 | reads +0x1f0 and +0x8 flags, returns boolean | I |
| 0x70001c8444 | calls f_70000b43b0 then tests byte +0x2a9, returns bool | I |
| 0x70001c8474 | tests f_70000a75a0 result, reads 16-bit field at +0xe | I |
| 0x70001c8500 | classifies state from +0x1f0, +0x8 and byte +0xdb | I |
| 0x70001c8adc | returns (x20 and 1) after checking f_70000a7f40 | I |
| 0x70001c8b30 | squeeze play: clears +0x28, scales floats, calls f_70001c8d1c | I |
| 0x70001c8d1c | computes squeeze-play motion floats, calls f_70001ebd90 | I |
| 0x70001c8f30 | calls f_7000d1cd98 then tail-calls f_7000205960 | I |
| 0x70001c8f44 | advances runner state, calls f_70001c94c4 and f_70001b1f4c | I |
| 0x70001c9304 | reads vector at +0x710, calls f_7001687d50 and f_70013f1050 | I |
| 0x70001c94c4 | tests object +0x818 field +0x18 and returns boolean | I |
| 0x70001c9594 | zeroes +0x4 and +0x8, calls f_70000bd358 and f_700032a148 | I |
| 0x70001c97e0 | forwards object at +0x278 to f_70001cf420 | I |
| 0x70001c97e8 | forwards object at +0x278 to f_70001cf374 | I |
| 0x70001c97f0 | forwards +0x278 to f_70001cf388, then f_7000d1cd98 | I |
| 0x70001c9804 | calls f_700016c1f8 with 1 and stores result at [x19] | I |
| 0x70001c9840 | destructor body: resets vtable, frees member at +0x18 | I |
| 0x70001c9878 | destructor: calls f_70001c9840 then frees the object | I |
| 0x70001c989c | initialises struct fields +0x10 through +0x4c | I |
| 0x70001c9908 | memsets 0x528 bytes and sets dword +0x8 to 0x2ed | I |
| 0x70001c9968 | destructor: calls f_70001c9964 then frees the object | I |
| 0x70001c998c | reads state +0x590, calls f_7000d1cd98 and f_70005e72c0 | I |
| 0x70001c9cdc | copies records with memcpy after a sign test on x3 | I |
| 0x70001caab8 | vtable handler: compares +0x8 with 0x60, stores result at +0x18 | I |
| 0x70001cc7ac | queries f_70016703f0 and f_7001678648, calls f_700016d198 | I |
| 0x70001cd79c | queries f_70016703f0 then branches on a float compare | I |
| 0x70001cda90 | queries object then calls f_70003497ac with (1,0) | I |
| 0x70001cdc14 | checks byte +0x32d then calls f_700032a9e4 and f_70000c38a0 | I |
| 0x70001cdfa0 | allocates 0x58-byte node, calls f_70001c9804 and f_700016c248 | I |
| 0x70001ce4b4 | calls f_7000276d88(0x14) and f_7001442e18 on a local | I |
| 0x70001ce638 | constructs sub-object: memset, f_70001c9908, tail f_70001ce4b4 | I |
| 0x70001ce970 | memsets a region then tail-calls f_70001c9964 | I |
| 0x70001cf094 | gates on f_70000a7360 then calls f_70001c998c and f_70001cf1c0 | I |
| 0x70001cf1c0 | ring buffer maintenance: memmove then memset via f_70001c97f0 | I |
| 0x70001cf374 | indexes array of 0x5a8-byte elements | I |
| 0x70001cf388 | indexes array of 0x5a8-byte elements | I |
| 0x70001cf39c | reads dword +0x120 and calls f_70017651d0(0x1f) | I |
| 0x70001cf428 | forwards object +0x60 and id +0x40 to f_70001b1e44 | I |
| 0x70001cf470 | clears a 0x14-byte struct and calls f_700055a810(1) | I |
| 0x70001cf4e4 | forwards +0xa60 object and dword +0x10 to f_70001b1f50 | I |
| 0x70001cf500 | looks up table +0x6a8 and calls f_700143c0e0 | I |
| 0x70001cf714 | returns early when +0x1730 is null, else calls f_70001cf500 | I |
| 0x70001cf860 | validates group record and calls f_70001cf714, f_70001b0b68 | I |
| 0x70001cfb64 | large play state machine branching on play type and pitch state | I |
| 0x70001d2ba4 | tests dword +0xc against 5 and 3, returns boolean | I |
| 0x70001d2cec | tests byte +0x3b after f_70003488ec lookup | I |
| 0x70001d2f88 | compares floats and drives f_7000185448 and f_7001442e18 | I |
| 0x70001d364c | loads table +0x6a8 and forwards dword +0x10 | I |
| 0x70001d37dc | forwards +0x6a8 object with dword +0x10 to f_70001b1f50 | I |
| 0x70001d3864 | compares two floats and returns boolean via f_700032a7ec | I |
| 0x70001d3b94 | stores argument at [x0] and byte result at +0x50 | I |
| 0x70001d3cec | reads +0x30 object, zeroes +0x1c, calls f_700166a640 | I |
| 0x70001d3ed4 | branches on +0x1c==2 and calls f_7000349ad8, f_70001d4950 | I |
| 0x70001d42c8 | checks +0x18==2 and count, tail-calls f_700032b790 | I |
| 0x70001d43f8 | loops calling f_70003497ac while +0x18 is 3 | I |
| 0x70001d44a8 | waits on +0x18==0 and a 3.0 float, calls f_70001d4bb0 | I |
| 0x70001d455c | loads +0x20 object and calls f_70001849b4, f_7001436c00 | I |
| 0x70001d4788 | tests +0x18==1 with +0x1c==4, calls f_70000c1230 | I |
| 0x70001d4868 | tests +0x18==4, +0x4c==6 and calls f_700032a7f4 | I |
| 0x70001d4950 | validates object at +0x40 then calls f_7000349ad8 | I |
| 0x70001d4a8c | reads byte +0x48 and object +0x40, calls f_700032cf44 | I |
| 0x70001d4bb0 | stores arguments at +0x20 and +0x28, calls f_7000348a88 | I |
| 0x70001d4ce0 | compares a float with 0 and calls f_700143bf44 | I |
| 0x70001d4f70 | gates on f_7000197234 then calls f_7000349ad8 and f_70001b21a8 | I |
| 0x70001d51e0 | early-outs on argument checks then calls f_700143cc88 | I |
| 0x70001d5260 | calls f_70013f16e0 on object at +0x718+0x30 | I |
| 0x70001d5390 | reads float +0x3ac and calls f_700166ed40, clears [x19] | I |
| 0x70001d5490 | queries f_70016703f0 then f_70003488a8 and f_7000348c08 | I |
| 0x70001d5750 | tests +0x300==3 and +0x30c bits, calls f_7000349ad8 | I |
| 0x70001d57f0 | large dispatcher on byte +0xb over play events | I |
| 0x70001d73a0 | checks +0xc==3 then calls f_70000c2edc and f_7000197234 | I |
| 0x70001d7440 | follows +0x8 and +0x60, tests pointer +0x1728 | I |
| 0x70001d7500 | tests type +0x8==6 then tail-calls f_7001468f04 | I |
| 0x70001d7560 | tests sub-object +0x148 for type 6 and non-null | I |
| 0x70001d75d0 | walks vtable slot +0xc and pointer +0x808 | I |
| 0x70001d7660 | checks byte +0xb in range 0x2b to 0x2d | I |
| 0x70001d76e0 | reads +0x128 and calls f_7000d1f624, f_7000205698 | I |
| 0x70001d7760 | tests argument 1 and +0x300==3, calls f_70000c4290 | I |
| 0x70001d7900 | compares f_7001667c80 result with 8 and stores dword | I |
| 0x70001d7980 | null-checks object then calls f_700166ed40 and f_7000de8094 | I |
| 0x70001d7c60 | tests +0x8==6 then calls f_70014697cc | I |
| 0x70001d7ca0 | checks object flag and vtable slot +0xc value | I |
| 0x70001d7d30 | walks +0x8 and calls f_7001657330, f_70000c4290 | I |
| 0x70001d7e90 | tests +0x8==1 and walks object at +0x10 | I |
| 0x70001d7fe0 | tests +0x148 type 5 then tails f_70014661d0 | I |
| 0x70001d8010 | tests +0x148 type 5 then tails f_7001466228 | I |
| 0x70001d80ec | zeroes fields and calls f_70005e6830 with mode 6 | I |
| 0x70001d8534 | builds request record and calls f_70001d80ec, f_70001c8500 | I |
| 0x70001d8ab4 | creates UI elements 0x38, 0x3e, 0x2b7 via f_70005e69d0 | I |
| 0x70001d8ce0 | locks, calls f_70001d80ec, then unlocks with f_700055a810 | I |
| 0x70001d8d10 | scans bytes with memchr then rebuilds runners via f_70001d8fd0 | I |
| 0x70001d8fd0 | memsets a buffer and calls f_7000206020, f_70005e6b40 | I |
| 0x70001d9158 | computes heading with atan2f and calls f_700146ff90 | I |
| 0x70001d95f0 | computes a base-runner position from the 12-byte +0x718 rows | I |
| 0x70001d967c | computes fielder and runner geometry via six f_700146xxxx helpers | I |
| 0x70001d9c60 | calls f_70001da16c and blends positions through f_7001443d68 | I |
| 0x70001da16c | atan2f heading computation with the f_70013f0xxx vector helpers | I |
| 0x70001da5cc | updates runner progress via the f_70000c2xxx helpers | I |
| 0x70001da850 | takes the kind-6 +0x148 record and calls f_700146cac4 | I |
| 0x70001da900 | takes the kind-6 +0x148 record and calls f_700146cc84 | I |
| 0x70001da9b0 | takes the kind-6 +0x148 record and calls f_700146cb54 | I |
| 0x70001daa60 | takes the kind-6 +0x148 record and calls f_700146cc3c | I |
| 0x70001dab10 | takes the kind-6 +0x148 record and calls f_700146cb0c | I |
| 0x70001dabc0 | returns early when the +0x48 field equals 0x11, else runs geometry | I |
| 0x70001dacfc | builds a heading from sinf and cosf then calls f_70001da16c | I |
| 0x70001daff0 | shared runner-position update calling f_70001d9c60 and f_70001da16c | I |
| 0x70001db434 | calls f_70001d967c after f_700055a810, reading +0x0 | I |
| 0x70001db5d4 | calls f_70001da5cc with a stack flag byte set to 1 | I |
| 0x70001db644 | frees the +0xc70 object then calls f_70001db6a4 | I |
| 0x70001db6a4 | rebuilds the +0x19f8 pitch-history block through f_70005e69d0 | I |
| 0x70001db970 | clears the +0x19f8 pitch-history block with memset and f_70001dbcd0 | I |
| 0x70001dbcd0 | memsets a 0x40002-byte region then stores a pointer at +0xfb | I |
| 0x70001dc0d4 | rebuilds the pitch history at +0x19f8, calling f_70001dc520 for the empty case | C |
| 0x70001ded70 | walks the record once and calls f_70018c1360 | I |
| 0x70001def74 | reads the +0x1eaac4 sim block and calls f_70002059d0 | I |
| 0x70001df0fc | indexes 0x2ed4-byte sim rows by bit 0, reads +0x1eb204 | I |
| 0x70001df150 | copies byte +0x34 of the selected sim row out to x4 | I |
| 0x70001df238 | large sim-history event handler updating the +0x1e9000 record | I |
| 0x70001e0a2c | reads the event type at +0xe and branches on 0x4f | I |
| 0x70001e1a84 | packs two fields into the u16 at +0x9 then tail-calls f_70001f54d4 | I |
| 0x70001e1c24 | hashes the +0x8 value into bytes +0x0 and +0x3, tail-calls f_70001f54d4 | I |
| 0x70001e1ca8 | packs hash and 7-bit field into +0x1 and +0x9, tail f_70001f54d4 | I |
| 0x70001e1d40 | walks the +0x900 list via four f_7001854xxx readers | I |
| 0x70001e23d8 | clamps the dword at +0x0 or +0x4 chosen by x1 to 0x1fff | I |
| 0x70001e23f8 | decodes flags packed in the 64-bit word at +0x21 | I |
| 0x70001e244c | tests the +0x1e9ac4 count and a second argument then indexes | I |
| 0x70001e3d88 | returns the pitch-history base +0x925c while +0x19f8 is set | I |
| 0x70001e3ddc | builder reading the +0x688 table via the f_70000axxxx helpers | I |
| 0x70001e3f98 | returns an offset into the +0x1e9ac4 block, 0 when +0x19f8 is clear | I |
| 0x70001e64bc | returns x0-1 for non-negative input, else the complement of x0 | I |
| 0x70001e64cc | early-outs unless the flags at +0x8 and +0x5b are set | I |
| 0x70001e73d4 | builds the at-bat record then tail-calls f_70001ded70 | I |
| 0x70001e7b40 | large at-bat event handler calling f_70002e2348 and f_70000bb658 | I |
| 0x70001e86e8 | walks play-record entries, calling f_70002008b0 and f_7000200a50 per entry | I |
| 0x70001ea600 | predicate comparing x1 with 7, 1, 0 and x0 with 3 | I |
| 0x70001ea690 | formats text into a 128-byte buffer with vsnprintf | C |
| 0x70001ea714 | stores 1 at +0x1eb021 unless x1 is nonzero | I |
| 0x70001ea740 | pickoff-out handler reading [x+0x688], calls f_7000d1cd98 and subhandlers | I |
| 0x70001eaa00 | converts a float to int, stores it at +0x60 | I |
| 0x70001eb150 | builds a string with strlen/memmove, then tail-calls f_70001ebb4c | C |
| 0x70001ebb4c | returns 0 when two f_70000a8770 codes are 3 or 0 | I |
| 0x70001ebbc0 | returns constant zero; no operations | I |
| 0x70001ebbc8 | maps ids 8..0x19 through a 0xab-byte table | I |
| 0x70001ebc20 | maps x0 to a 0x19-byte record offset, special-cases 0xf and 0x10 | I |
| 0x70001ebc58 | bit-tests arguments, walks records, returns x8+5 | I |
| 0x70001ebd4c | returns 0.5f unless f_70001ebc58 yields 16, else tail f_70013f1090 | I |
| 0x70001ebd90 | compares an f_70000a8930 result against -0.25f, returns boolean | I |
| 0x70001ebdcc | checks sign bit at +0x1eb1b4 then updates play records | I |
| 0x70001ebfdc | dispatch keyed on x0-8, calls f_70002e2348 and f_70000ab050 | I |
| 0x70001ec180 | rounds a float to int via plus/minus 0.5f then truncates | I |
| 0x70001ec2b4 | guarded update of the structure at +0x1eb1c4 | I |
| 0x70001ec3ec | computes play results via f_70001ec600, compares with 0.5f | I |
| 0x70001ec600 | sums floats across the array starting at +0x925c | I |
| 0x70001ec970 | sets flag bits at +0x9, then tail-calls f_70001f54d4 | I |
| 0x70001eca20 | negates a value from [x0] and calls f_7000202030 | I |
| 0x70001ecb08 | increments batter records via f_7001824b74 with 5 then 6 | I |
| 0x70001f5000 | clears +0xb0, measures strings with strlen, tail f_70001f53c8 | C |
| 0x70001f53dc | indexes a count at +0x1e9ac4 and returns +0x925c offset | I |
| 0x70001f5410 | clamps a count to 0x1fff then computes an array index | I |
| 0x70001f5454 | returns the record at +0x925c after a rank check | I |
| 0x70001f5480 | counts non-null pointers at +0x10, +0x18, +0x20 | I |
| 0x70001f54d4 | updates the runner record at +0x1e9ac4 via f_7000d1e798 | I |
| 0x70001f5658 | stores a byte at +0x4 and flag bits at +0x9 | I |
| 0x70001f56f0 | sets fields at +0x0 and +0x9 then tail-calls f_70001f54d4 | I |
| 0x70001f5790 | writes bytes at +0x0, +0x5, +0x8 then tail f_70001f54d4 | I |
| 0x70001f5820 | packs argument bits into +0x6 then tail-calls f_70001f54d4 | I |
| 0x70001f58b4 | clamps the index to 15 and loads a pointer from +0xf68 | I |
| 0x70001f7450 | bounds-checked pointer lookup in the array at +0x228 | I |
| 0x70001f7478 | reads a counter at +0x1e9b18 and returns count+1 | I |
| 0x70001f7720 | forwards four arguments to f_7000d1e798 and f_7000d1e7b8 | I |
| 0x70001f78c0 | large event transition calling f_7000d1e798 and f_70013f1050 | I |
| 0x70001f94c0 | converts a signed 16-bit value to float and divides by 10000 | I |
| 0x70001f94dc | returns a 16-bit field plus a float-dependent offset | I |
| 0x70001f9560 | clears a large block with memset and initialises lists | C |
| 0x70001fb5b0 | memset then builds a text descriptor via f_7000d1e798 | C |
| 0x70001fbbd4 | event handler testing flags at +0x8, copying fields into x1 | I |
| 0x70001fc09c | indexes the pointer array at +0xf90 by a byte at +0xf08 | I |
| 0x70001fc0c0 | walks 0x50-byte entries at +0x1e9984, stores a count at +0x24 | I |
| 0x70001fc550 | computes a record address with strides 0x2ed4/0x8e38, loads 32 bits | I |
| 0x70001fc598 | bounds-checks arguments then returns the +0x1eb20c record | I |
| 0x70001fc5f4 | divides x2 by 10 via 0xcccccccd and indexes 0x50-byte records | I |
| 0x70001fc7f0 | table lookup at +0x4d0 for x0 in 1..4, default 0x4000 | I |
| 0x70001fc820 | converts a signed 16-bit value to float and divides it | I |
| 0x70001fc838 | reads bit 58 of the flags word at +0x21 | I |
| 0x70001fc8c4 | reads bit 59 of the flags word at +0x21 | I |
| 0x70001fc950 | reads bit 62 of the flags word at +0x21 | I |
| 0x70001fc9dc | reads bit 50 of the flags word at +0x21 | I |
| 0x70001fca68 | tests bits 60-61 of the flags word at +0x21 | I |
| 0x70001fcb4c | returns true when bits 60-61 at +0x21 equal x9 | I |
| 0x70001fcbf0 | second test of bits 60-61 at +0x21 | I |
| 0x70001fcc94 | returns true when all x9 bits are clear at +0x21 | I |
| 0x70001fcd30 | tests the 0x38 mask of the byte at +0x41 | I |
| 0x70001fcdc4 | reads bit 57 of the flags word at +0x21 | I |
| 0x70001fce50 | reads bit 51 of the flags word at +0x21 | I |
| 0x70001fcedc | reads bit 1 of the byte at +0x42 | I |
| 0x70001fcf68 | reads bit 3 of the byte at +0x43 | I |
| 0x70001fcff4 | reads bit 7 of the byte at +0x42 | I |
| 0x70001fd080 | reads bit 6 of the byte at +0x42 | I |
| 0x70001fd0ec | reads bit 3 of +0x5b unless the +0x40 flag is set | I |
| 0x70001fd1bc | reads bit 4 of +0x5b unless the +0x3a flag is set | I |
| 0x70001fd2a4 | reads bit 2 of the byte at +0x43 | I |
| 0x70001fd330 | reads bit 4 of the 16-bit field at +0x50 | I |
| 0x70001fd3bc | reads bit 5 of the 16-bit field at +0x50 | I |
| 0x70001fd448 | reads bit 7 of the 16-bit field at +0x50 | I |
| 0x70001fd4d4 | reads bit 6 of the 16-bit field at +0x50 | I |
| 0x70001fd560 | reads bit 8 of the 16-bit field at +0x50 | I |
| 0x70001fd5ec | reads bit 5 of the byte at +0x3e | I |
| 0x70001fd678 | tests the 0xe0 mask of the byte at +0x40 | I |
| 0x70001fd70c | compound predicate over +0x21 bits and +0x5b bit 3 | I |
| 0x70001fd9a0 | compound predicate over the +0x21, +0x41, +0x43 flags | I |
| 0x70001fdb94 | reads bit 9 of the flag word at +0xa7b | I |
| 0x70001fdbcc | tests bits 0x480 of the flag word at +0xa7b | I |
| 0x70001fdbf0 | forwards x1/x2 into f_7000d1e798 and post-processes | I |
| 0x70001fdd50 | looks up the object at +0xda0 and calls f_700181cac4 | I |
| 0x70001fdeb0 | large scoring routine walking box-score entries via f_700184abb4 | I |
| 0x70001fffc0 | formats into a 32-byte buffer with vsnprintf | C |

</details>
<details>
<summary>0x7000200000 – 0x700023ffff · 501 functions</summary>

| Address | Role | Tag |
|---|---|---|
| 0x7000200044 | formats into a 64-byte buffer with vsnprintf | C |
| 0x70002000c8 | zeroes a 0x108-byte block, frees it, tail f_70005e6830 | C |
| 0x70002001a0 | resets the vector at +0x218/+0x210 and frees +0x228 | C |
| 0x7000200260 | zeroes 0x108 bytes and frees the array at +0x228 | C |
| 0x70002002d8 | bounds-checked lookup in the pointer array at +0x238 | I |
| 0x7000200300 | zeroes a 0x528-byte state block and resets fields | C |
| 0x7000200670 | copies 0x2c-byte records in a loop | I |
| 0x70002008b0 | indexes the stride-0x20000 table at +0x40108, returns a pair | I |
| 0x7000200a50 | writes the 0x70-offset record in the stride-0x20000 table | I |
| 0x7000200f14 | empty body, no operations | H |
| 0x7000200f20 | allocates and zeroes a new object with operator new | C |
| 0x70002010cc | state routine querying subsystem 0xc377 via f_700143bf44 | I |
| 0x70002018c0 | iterates the list at +0xfb0 and frees entries | I |
| 0x7000201b00 | checks flags at +0x126/+0x127 then updates UI panels | I |
| 0x7000201dbc | clears +0x174 and tail-calls f_700186aa90 with id +0x120 | I |
| 0x7000201e64 | calls f_70019c7290 and reads +0x18 of the result | I |
| 0x7000202040 | guarded teardown of the sub-object at +0x18 | I |
| 0x7000202230 | loops 33 slots from +0x18 to +0x120 calling f_70001550c0 | I |
| 0x7000202290 | loops +0x18..+0x120 calling f_7000284fc4 | I |
| 0x7000202f40 | stores an id at +0x584 of a hash-computed node | I |
| 0x70002030d0 | reads the id at +0x120 and re-registers it | I |
| 0x7000203238 | guarded call through +0x28 then +0x10 into f_700018514c | I |
| 0x7000203310 | iterates the list at [x0] dispatching events | I |
| 0x7000203890 | copies the list at +0x130 via f_700154104c | I |
| 0x7000203964 | copies a string with memmove and rethrows through f_70000e3894 | C |
| 0x7000203a58 | stores a pointer at +0x0 then destroys via f_70015410b4 | I |
| 0x7000203ab0 | reads +0x124/+0x126 then calls f_70003057c0 and f_7000317098 | I |
| 0x7000203b5c | returns +0x126 when +0x124 is zero or x1 is set | I |
| 0x7000203b7c | returns 8 or 9 based on the +0x124/+0x126 flags | I |
| 0x7000203bb0 | large menu action handler dispatching through f_7000569060 | I |
| 0x7000204804 | checks the flag at +0x17c and calls f_700016edd4 | I |
| 0x70002048d0 | builds a UI list from +0x15c using f_7001730ec4 | I |
| 0x7000204bc0 | walks the list at +0x230 building menu entries | I |
| 0x7000204dd8 | guarded call to f_700016f034 when +0x18 and +0x20 are set | I |
| 0x7000204e50 | throw-cancel dispatcher logging the thrower and dispatching | C |
| 0x7000205444 | returns the pointer at +0x1730 of the global at +0xa60 | I |
| 0x7000205460 | builds a flag query from +0x124/+0x126, calls f_7000569060 | I |
| 0x700020557c | resolves +0xd8 then +0x10 and calls f_7000569060 | I |
| 0x7000205698 | checks +0x128 and +0x130 ranges then tail-calls f_70002081b0 | I |
| 0x700020584c | per-player update keyed on id+1 through the +0x6b8 object | I |
| 0x7000205960 | selects slot 8 or 9 from flags then reads +0x130 | I |
| 0x70002059d0 | reduces +0x150 plus x1 with a magic-multiply remainder | I |
| 0x70002059f8 | sets +0x14c to 1 and dispatches id +0x120 | I |
| 0x7000205afc | advances the index at +0x158 and clears +0x154 | I |
| 0x7000205b74 | resolves the object at +0x998 for id +0x120 | I |
| 0x7000205bd0 | looks up slot x1 at +0x18 and null-checks it | I |
| 0x7000205d2c | reads flags at +0x300/+0x30c and calls f_70003497ac | I |
| 0x7000205ec8 | tail-calls f_70001b21d8 on the global's +0x8 | I |
| 0x7000205ee8 | returns the byte at +0x1a of the object at [x0+0x8] | I |
| 0x7000205f00 | indexes 12-byte records and calls f_70001b0c6c | I |
| 0x7000205ff8 | returns the 12-byte record at +0x184 + x1*12 | I |
| 0x7000206008 | resolves the object at +0x6a8 then returns +0x158 | I |
| 0x7000206034 | resolves the slot index at +0x158 to its +0x130 object | I |
| 0x700020604c | resolves index +0x164 down to the +0xf8 field | I |
| 0x7000206074 | returns +0x148 of slot x1, else +0xf0 of slot 0 | I |
| 0x70002060a4 | returns +0x100 of slot x1, else zero | I |
| 0x70002060c4 | calls f_7000206118 with (0x18,0x1a) when +0x17c set | I |
| 0x7000206118 | builds a panel from slot x1 then tail-calls f_70002048d0 | I |
| 0x700020623c | chooses panel ids 0x19/0x1b then tail-calls f_70002048d0 | I |
| 0x70002062c4 | closes one of two panels, clearing +0x180 or +0x17c | I |
| 0x70002062e8 | reads +0x128 and re-registers the mode with f_7001824b74 | I |
| 0x7000206438 | stores mode +0x125, count +0x128 and limit +0x130 | I |
| 0x700020645c | clears +0x126 and tail-calls f_7000202f40 with +0x150 | I |
| 0x7000206468 | per-slot update using the mode byte at +0x125 | I |
| 0x7000206654 | resolves the +0x998 object for id +0x120 and reads back | I |
| 0x7000206698 | ball update reading +0x700 and calling f_7000d438d4 | I |
| 0x7000206920 | resets the list at +0x90 with count +0x1f0 | I |
| 0x70002069dc | tail-calls f_70001c8500 on the global at +0x3210 | I |
| 0x70002069f8 | toggles the boolean byte at +0x124 | I |
| 0x7000206a08 | notifies the +0x18 sub-object via f_700015540c | I |
| 0x7000206c3c | reads bit 1 of the byte at +0x15 after f_70001b080c | I |
| 0x7000206c78 | large UI state update driven by f_70001667c80 | I |
| 0x700020764c | tail-calls f_700017ffa8 on the +0x18 sub-object | I |
| 0x7000207720 | resolves id +0x120 and updates the node at +0x150 | I |
| 0x70002077d8 | reads the 16-bit field at +0x130 of the +0x998 object | I |
| 0x700020782c | true when slot x1's +0x170 field equals 0x10 | I |
| 0x7000207860 | checks the +0x148 entry type 6 then calls f_7000146bd24 | I |
| 0x7000207920 | validates a record: type 0, non-null, +0x5 nonzero | I |
| 0x70002079d0 | returns true for records whose type at +0x8 is 1 | I |
| 0x7000207a40 | checks type 1 at +0x8 then a payload field | I |
| 0x7000207ab0 | third validator for type-1 records | I |
| 0x7000207b20 | fourth validator for type-1 records | I |
| 0x7000207b88 | compares a position against the +0x78c vector | I |
| 0x7000207be4 | returns constant zero; no operations | I |
| 0x7000207bec | or-combines two predicates from f_70002ea378 | I |
| 0x7000207cf4 | true when slot x1's +0x170 field equals 0x14 | I |
| 0x7000207d20 | tail-calls f_7000280404 on +0x130 of the +0x158 slot | I |
| 0x7000207d40 | tail-calls f_70001b0bb4 on the +0xf0 pointer | I |
| 0x7000207d5c | forwards x1/x2 to f_700032d2e8 after f_70001559e8 | I |
| 0x7000207dc0 | resets the controller at +0x660 to state 3 | I |
| 0x7000207e60 | loops slots +0x18..+0x120 calling f_70001441108 | I |
| 0x7000207ebc | destructor storing a vtable pointer then deleting members | I |
| 0x7000207f20 | vtable slot 2 factory allocating 0x10 bytes, returns 1 | C |
| 0x7000208008 | vtable slot 2 factory allocating 0x10 bytes for +0xfc0 | C |
| 0x70002080dc | vtable slot 2 factory allocating 0x10 bytes for +0x8 | C |
| 0x7000208a70 | container helper calling f_7000208ea0 then f_7000329fb8 | I |
| 0x7000208b80 | container node link helper calling f_7000329fb8 | I |
| 0x7000208cc0 | ordered-container insert comparing node keys then relinking | I |
| 0x7000208ea0 | tree insertion helper calling f_7000208b80 | I |
| 0x7000208f6c | initialises a record with four 1000.0f keys | I |
| 0x7000208fa8 | initialises a record with sort keys of 1000.0 | I |
| 0x7000208fe4 | tail-calls f_70001b1f50 with the id at +0x8 | I |
| 0x7000209000 | throw state update on the +0x6a8 object | I |
| 0x7000209380 | guarded sequence driven by f_700013f7280 | I |
| 0x7000209578 | dispatches on the id at +0x8 of the +0x6a8 object | I |
| 0x7000209650 | large fielder animation driver reading the flag at +0x32d | I |
| 0x700020a3e0 | checks subsystem 0xc378 then tail-calls f_700143bf3c | I |
| 0x700020a420 | builds a catch request from animation data | I |
| 0x700020a63c | reads the fielder at +0x6a8 and cues animation | I |
| 0x700020a7f0 | swing timing comparing a delta against 0.5f | I |
| 0x700020aad4 | fake-cutoff catch routine building blend weights | I |
| 0x700020b024 | arms the fielder at +0x6a8 with a throw target | I |
| 0x700020b240 | reads a 0x70-stride record and sets fielder animation | I |
| 0x700020b430 | branches on an f_70001667c80 result of 0..8 | I |
| 0x700020b5e0 | handles an f_70001662598 result of 0..8 | I |
| 0x700020b6a0 | true when f_70001664f40 and f_70001667c80 both succeed | I |
| 0x700020b700 | tests bitmask 0x46 against the state at +0x300 | I |
| 0x700020b830 | checks +0x20 then forwards LD64[x1+0x128] to f_70000bfdf8 | I |
| 0x700020bfb0 | flag test then calls f_70000c1230 and f_7000329cc4 | I |
| 0x700020c130 | reads [x0+0x10]+0x560 and calls f_70002179d0 with x0=4 | I |
| 0x700020c240 | reads byte flags +0x41 and +0x43 then returns 0 | I |
| 0x700020c2a0 | reads ints +0x300 and +0x310 then calls f_7001668dc0 | I |
| 0x700020c3cc | calls f_7000208f6c at +0/+0x30/+0x60 then tail f_70005e6830 | I |
| 0x700020c598 | initialises records at +0x110..+0x190 and zeroes +0x121/+0x151 | I |
| 0x700020c6dc | builds id 0x11b2 and calls f_70002310a4 | I |
| 0x700020c7bc | requests objects 0x3e, 0x41 and 0x2b7 via f_70005e69d0 | I |
| 0x700020c8c0 | large frame step: memset, init via f_700020c598, loops entries | I |
| 0x700020d2b0 | calls f_70002310a4 and sets byte +0x3c to 1 | I |
| 0x700020d330 | resolves an entry from +0xa60 via f_70001b21d8, returns index | I |
| 0x700020d450 | calls f_700020d330 and f_70000c2edc over a list | I |
| 0x700020d76c | if byte +0x3c set, runs f_700020d450 then f_700020d96c | I |
| 0x700020d96c | calls f_700055a810, f_70000c577c then f_700020dd0c | I |
| 0x700020dd0c | switches on LD32[x1+0x40] dispatching to f_700020e4b4 | I |
| 0x700020e144 | calls f_700020e3d0 then tail-constructs element 0x54 | I |
| 0x700020e1e8 | destroys element 0x54 and frees it | I |
| 0x700020e2f0 | zeroes the 0x20-byte record at LD64[x0] and clears +0x1c | I |
| 0x700020e374 | forwards the object at +0 to f_700020d76c | I |
| 0x700020e37c | selects +0x8 or +0x14 field then reads +0x34 to +0x20 | I |
| 0x700020e3d0 | allocates a node copying object+0x8f0 and +0xd08 | I |
| 0x700020e4b4 | large per-frame update ending in tail f_700020f298 | I |
| 0x700020f298 | walks a list via LD64[x0] and recurses to f_700020f298 | I |
| 0x700020f54c | virtual call through slot +0xa8 then f_7000349ad8 | I |
| 0x700020f630 | compares a float and returns 0 or 1 after f_700020fd28 | I |
| 0x700020f990 | maps f_700020fd28 result to 3 or 5 | I |
| 0x700020f9b4 | virtual dispatch +0xa8 then f_7001657330 and f_700165e710 | I |
| 0x700020fbe0 | virtual call through +0x18 on LD64[x0] | I |
| 0x700020fd28 | queries f_700020fdc8 and f_7000d1cd78, returns float compare | I |
| 0x700020fdc8 | tests +0x300==1 and +0x310==2, calls f_70013f16e0 | I |
| 0x700020fe6c | reads +0xe70 object's +0x24 and calls f_70001b09c8 | I |
| 0x7000210068 | vtable slot 3 reader of +0x1728, returns -1.0f | I |
| 0x7000210498 | stores [+0x50]+0x10 at +0 and compares a float | I |
| 0x7000210900 | vtable slot 9: lookup via f_70001b21d8 then frees itself | I |
| 0x7000210d28 | dispatcher choosing f_70002110c4 or f_7000211cc8 by state | I |
| 0x70002110c4 | increments a counter at LD64[x0+0x10] and packs a pair | I |
| 0x7000211290 | reads +0x1730 under the +0xa60 object, calls f_70013f7280 | I |
| 0x700021146c | reads +0x1730 of the +0x6a8 object, calls f_7000211dfc | I |
| 0x700021160c | resolves an id via f_70001b21d8 then calls f_700020fa64 | I |
| 0x70002117d4 | builds a vector from +0x1730 with f_70003488a8 | I |
| 0x7000211b44 | maps input id 2..8 through a byte table at +0x44 | I |
| 0x7000211bd8 | returns whether the +0x1730 slot is populated, via f_700020fbe0 | I |
| 0x7000211c30 | reads +0x1730 under +0x6a8 then calls f_70003a38e0 | I |
| 0x7000211cc8 | copies LD32[x0+0x10] into a vector, calls f_70001b091c | I |
| 0x7000211dfc | returns a vector difference for the +0x1730 object | I |
| 0x7000211f0c | reads [+0]+0x60 object and clamps via f_70002179d0 | I |
| 0x7000211fd8 | reads +0x1728 through [+0]+0x60 and calls f_700017fa50 | I |
| 0x700021217c | clamps +0x1728 value then calls f_700166fe48 | I |
| 0x70002122a0 | large per-frame update over the +0x6a8 object | I |
| 0x70002127e8 | dispatches on an id near 0x22a and calls f_700039ccd4 | I |
| 0x7000212bfc | stores LD64[[+0xf18]] at +0xec then tail f_700039c964 | I |
| 0x7000212c80 | sorts entries with qsort then calls f_70002131e0 | I |
| 0x7000212ed4 | fielder decision helper calling f_7000158054 and f_70001585f0 | I |
| 0x7000213168 | reads two ints at +0/+0x8 and returns a boolean | I |
| 0x70002131a8 | indexes a 0x18-stride table and returns its +0x10 | I |
| 0x70002131e0 | qsort comparator over samples comparing f_7000d1fcd0 values | I |
| 0x7000213c74 | clears +0xf6 and calls f_70018688e4 and f_70000a7360 | I |
| 0x7000213f34 | very large per-frame runner calling the f_7000239xxx helpers | I |
| 0x700021501c | computes sin/cos of an angle and calls f_700023103c | C |
| 0x7000215338 | reads the +0x5b0 sub-object and calls f_7000184dc8 | I |
| 0x70002156e0 | returns true for a type-1 +0x148 entry with a pointer | I |
| 0x7000215750 | frames a virtual call via +0x48 then f_700144b270 | I |
| 0x7000215bec | creates element 0x39 and copies state via f_70005e8834 | I |
| 0x7000215c58 | clears +0xec, sets a 1.0f weight, calls f_70013f1090 | I |
| 0x7000215da8 | switches on LD32[x0+4]==4 then calls f_70016703f0 | I |
| 0x7000216070 | large branch table ending in tail f_7000260c28 | I |
| 0x700021667c | iterates a 0x46-entry array copying floats at +0x40 | I |
| 0x7000216bd0 | switches on state +4 (1 or 5) calling f_700030054c | I |
| 0x7000216ce4 | resets state +4 and stores a pointer at +0xd0 | I |
| 0x7000216dd8 | runs the +0xc00 sub-object's animation step | I |
| 0x7000216f38 | mid-size update calling f_700143bf44 and f_700144b270 | I |
| 0x70002172e4 | builds a mask from +0x700 and sorts entries with qsort | I |
| 0x7000217770 | counts int at +0x3010 and compares floats to branch | I |
| 0x7000217860 | returns true for a type-0 +0x148 entry with a pointer | I |
| 0x70002178c4 | dispatches on id offset 0xea to f_700032a130 | I |
| 0x7000217a10 | computes a 0xc-byte element pointer from +0x718 | I |
| 0x7000217a44 | initialises struct fields at +0x50, +0x2d0, +0x310 | I |
| 0x7000217c80 | indexes 0x58-stride records and shrinks a size via f_70018c1a40 | I |
| 0x7000217e10 | allocates 0x1768 bytes and constructs via f_7000217ea0 | I |
| 0x7000217e4c | releases the +0xc88 singleton and frees its +0x1758 buffer | I |
| 0x7000217ea0 | constructs sub-object at +0x10 and stores tag at +0x1760 | I |
| 0x7000217ee0 | destroys sub-objects at +0x10 and +0xbb8 via f_7000217f20 | I |
| 0x7000217f20 | huge table builder: memset, qsort, f_70019c7290 and f_70019c7c24 | I |
| 0x7000218e58 | memsets scratch then tail f_70002193b0 to build entries | I |
| 0x70002193b0 | large loader filling records via f_700183e8e0 and f_700184cb80 | I |
| 0x7000219fb0 | sets up a temporary then tail-calls f_70002193b0 | I |
| 0x700021a290 | returns 1 when float at +0x8 of x0 is greater | I |
| 0x700021a2b0 | returns 1 when float at +0x20 of x0 is greater | I |
| 0x700021a2d0 | zeroes a header then constructs its +0xa48 buffer | I |
| 0x700021a3c0 | compares float at +4 and fills +0x74/+0xe4 constants | I |
| 0x700021a568 | vtable slot 0 constructor installing table from +0x610 | I |
| 0x700021a5f8 | vtable slot 1 deleting destructor: f_700021a568 then free | I |
| 0x700021a61c | returns +0x18 object when its state +0x9c is 6 | I |
| 0x700021a63c | returns +0x18 object when its state +0x9c is 1 | I |
| 0x700021a65c | tests flag +0x10 and reads a count at +4 | I |
| 0x700021a7d0 | allocates a 0x8949-keyed node then tail f_700021d474 | I |
| 0x700021a90c | deleting destructor: f_700021a568 then free | I |
| 0x700021a970 | factory writing fields at +8/+0xc, calls f_70002803f0 | I |
| 0x700021acc0 | deleting destructor: f_700021a568 then free | I |
| 0x700021ad28 | creates a type-2 node then tail f_700021d474 | I |
| 0x700021ae90 | deleting destructor: f_700021a568 then free | I |
| 0x700021aef8 | creates a type-3 node keyed 0x8949, tail f_700021d474 | I |
| 0x700021b024 | installs table from +0x5c8 and stores arg at +0x10 | I |
| 0x700021b228 | deleting destructor: f_700021a568 then free | I |
| 0x700021b290 | creates a type-4 node then tail f_700021d474 | I |
| 0x700021b41c | deleting destructor then tests +0x450 equal 3 | I |
| 0x700021b460 | creates a 0x8949-keyed node with arg 2, tail f_700021d474 | I |
| 0x700021b5f0 | deleting destructor then tests +0x450 equal 9 | I |
| 0x700021b634 | creates a type-6 node then tail f_700021d474 | I |
| 0x700021b794 | deleting destructor then tests +0x450 equal 4 | I |
| 0x700021b7d8 | creates a type-7 node then tail f_700021d474 | I |
| 0x700021b918 | initialises a type-7 record and calls f_70002e7b18 | I |
| 0x700021ba48 | deleting destructor: f_700021a568 then free | I |
| 0x700021bab4 | creates a type-8 node and calls f_70018c3290 | I |
| 0x700021bc84 | deleting destructor: f_700021a568 then free | I |
| 0x700021bcf4 | detaches the +0x10 pointer and writes flag +0x1ae98 | I |
| 0x700021bd28 | writes flag at +0x1ae98 then frees the object | I |
| 0x700021bd44 | resets vtable to +0x578 then frees the object | I |
| 0x700021bd68 | resets vtable to +0x598 and clears +0x2658c | I |
| 0x700021be78 | destructor clearing +0x2658c flag bits then free | I |
| 0x700021bf70 | detaches +0x10 pointer and writes flag +0x1ae98 | I |
| 0x700021bfa4 | writes flag at +0x1ae98 then frees the object | I |
| 0x700021bfc0 | resets vtable to +0x5d8 and clears +0x2658c | I |
| 0x700021c09c | destructor clearing +0x2658c flags then free | I |
| 0x700021c160 | resets vtable to +0x5f8 and clears +0x1ae98 | I |
| 0x700021c1bc | destructor clearing +0x1ae98 bits then free | I |
| 0x700021c200 | detaches +0x10 pointer and writes flag +0x1ae98 | I |
| 0x700021c234 | writes flag at +0x1ae98 then frees the object | I |
| 0x700021c250 | resets vtable to +0x638 and clears +0x1ae98 | I |
| 0x700021c300 | destructor clearing +0x1ae98 bits then free | I |
| 0x700021c398 | resets vtable to +0x658 and clears +0x2658c | I |
| 0x700021c404 | destructor clearing a +0x2658c bit then free | I |
| 0x700021c458 | constructs sub-object at +0x328 and zeroes the +0x6b0 block | I |
| 0x700021c518 | vtable slot 0 constructor installing table from +0xc0 | I |
| 0x700021c590 | maps ids 0x11c/0x221 to a base then tail f_700021c518 | I |
| 0x700021c654 | deleting destructor: f_700021c518 then free | I |
| 0x700021c678 | deleting destructor for shifted base: f_700021c518 then free | I |
| 0x700021c770 | vtable slot 8: rebuilds arrays with operator new[] and free | I |
| 0x700021d474 | stores a mode at +0x3ec then calls f_70018c4830 | I |
| 0x700021d554 | copies a flag from the +0x620 object to an out param | I |
| 0x700021d624 | reads a count near the +0x460 object's +0x26000 block | I |
| 0x700021d6d8 | reads +0x128's virtual +0x90 slot and returns a count | I |
| 0x700021d8f0 | returns bit 0 of +0x2658c of the +0x620 object | I |
| 0x700021d920 | zeroes the out param and queries the +0x6b8 object | I |
| 0x700021dae0 | computes with a 0.5f scale from f_70002803f0 and f_700027c760 | I |
| 0x700021dcb8 | copies a flag from the +0x620 object to the out param | I |
| 0x700021de40 | returns int at [+0x818]+0x10 of the +0x620 object | I |
| 0x700021de80 | returns int at [+0x818]+0x14 of the +0x620 object | I |
| 0x700021dec8 | reads a byte at +0x2658c and derives a flag | I |
| 0x700021df34 | tests f_700016d198 and optionally calls f_700016d25c | I |
| 0x700021df90 | stores the 0/1 comparison of LD32[[+0x700]] at the out param | I |
| 0x700021dfc8 | reads byte flag at [+0xd8] and calls f_70001db950 | I |
| 0x700021e058 | zeroes the out param and reads the +0x620 object | I |
| 0x700021e0e0 | reads flag +0x1ae98 of the +0x620 object, calls f_700018f39c | I |
| 0x700021e1ac | reads a byte at +0x3f0 and calls f_700168856c | I |
| 0x700021e254 | reads a nested +0x26000 value and calls f_7000281480 | I |
| 0x700021e310 | returns 1 when f_70002803f0's object yields via f_700027c760 | I |
| 0x700021e34c | reads the nested +0x26000 value and calls f_7000281480 | I |
| 0x700021e408 | compares +0x38 of the f_70002803f0 object against zero | I |
| 0x700021e444 | reads nested state and stores 0 into the out param | I |
| 0x700021e500 | reads a nested +0x26000 field and returns it | I |
| 0x700021e5d0 | reads nested state and calls f_7001687d50 | I |
| 0x700021e6d4 | returns int at +0x261e8 of the +0x620 object | I |
| 0x700021e6f4 | reads a mode via f_70016703f0 and returns 1 | I |
| 0x700021e92c | returns +0x262ec value when under 4, else 0xffffffff | I |
| 0x700021e95c | returns 1 when none of bits 0xc0 are set | I |
| 0x700021e9a4 | returns a value when bit 0x400 is set at +0x262ec | I |
| 0x700021e9f8 | reads byte +0x458 of the +0x728 object's +0x90 | I |
| 0x700021ea9c | reads byte +0x458 of the nested +0x90 object | I |
| 0x700021eb08 | returns int at +0x262f0 of the +0x620 object | I |
| 0x700021eb30 | reads the +0x26000 block via f_70016703f0 and f_700166f8f4 | I |
| 0x700021ebc0 | queries the +0x660 object via f_70000c38a0 | I |
| 0x700021ec74 | reads +0x128's +0x90 object and calls f_700181a6fc | I |
| 0x700021ed78 | reads +0x128's +0x90 object and calls f_700183eafc | I |
| 0x700021ee38 | reads state via f_7000d1e798 and packs a constant | I |
| 0x700021eff8 | queries selector 0xc5 via f_7000e600f0 and returns +0x728 | I |
| 0x700021f048 | queries selector 0xc6 via f_7000e600f0 | I |
| 0x700021f098 | queries selector 0xc7 with size 0x1c | I |
| 0x700021f0d8 | queries selector 0xc8 via f_7000e600f0 | I |
| 0x700021f118 | returns a value from +0x18/+0x10, else 0xff | I |
| 0x700021f1a0 | returns a value from +0x20/+0x10, else 0xff | I |
| 0x700021f21c | reads +0x148 through +0x8 of the f_70002803f0 object | I |
| 0x700021f294 | reads byte +0x458 of +0x128's +0x90 object | I |
| 0x700021f35c | reads +0x728's +0x90 object and calls f_700146001c | I |
| 0x700021f444 | returns 1 when f_70000aa920 or f_70000aa990 is true | I |
| 0x700021f47c | queries the +0xa08 object via f_7000d55ae4 | I |
| 0x700021f4b8 | sets the out param to 1 when f_70007454f4 is true | I |
| 0x700021f4e8 | reads byte +0x3f0 then stores 0 in the out param | I |
| 0x700021f570 | reads bit +0x21 of the f_70001e3d88 result | I |
| 0x700021f5d4 | reads +0x728's +0x90 object and calls f_700181a6bc | I |
| 0x700021f658 | reads byte +0x3f0 and tail-calls f_70010f168c | I |
| 0x700021f6d4 | reads +0x728's +0x90 object and calls f_700165c708 | I |
| 0x700021f854 | reads +0x728's +0x90 object and smooths a float | I |
| 0x700021f91c | tests f_700029b5c8 then reads [+0x8] fields | I |
| 0x700021fa34 | returns the int from the +0x6b8 object via f_7000d42678 | I |
| 0x700021fa68 | clears +0x18 and calls f_700184aca0 on the +0x998 buffer | I |
| 0x700021fae0 | schedules work on the +0xe20 worker using nn::os::GetCurrentThread | C |
| 0x700021fca0 | virtual call through slot +0x58 of the +0x818 object | I |
| 0x700021fce0 | gathers arguments via f_7000d1e7b8 then virtual-calls slot +0x58 | I |
| 0x700021fd30 | tests byte +0x128 of object reached via +0x6b8, returns 0 | I |
| 0x700021fe20 | compares field +0x0 with 9, passes 0x29 to f_70001b1f50 | I |
| 0x700021fe90 | forwards LD32[x0] and vtable member +0x8 to f_70001b1f50 | I |
| 0x700021fea4 | tail-calls f_70001b1f50 with LD32[x0], else indirect dispatch | I |
| 0x700021fed0 | allocates 0x1f0-byte object and constructs it via f_700016db7c | C |
| 0x700021ff28 | allocates 0x1f0-byte object via f_700016db4c, stores pointer | C |
| 0x700021ff70 | resolves global+0x100d88 via f_7001269bfc then ORs bit at +0xc44 | I |
| 0x700021ffb4 | resets state via f_70000bd364/f_70000bd370 and memsets a block near +0xf10 | I |
| 0x70002200b8 | clears counters at +0x618/+0x614/+0x60c and sets byte +0x604 | I |
| 0x70002200f4 | large reset routine calling f_70000bb41c, memset and f_700021ffb4 | I |
| 0x7000220428 | writes 0x101 to +0x604 and sets flags +0x620/+0x608 | I |
| 0x7000220440 | queries two predicates, clears byte +0x620, calls f_700021ffb4 | I |
| 0x7000220480 | copies 0x170 bytes then resets sub-objects via f_70000bd3a8 | I |
| 0x70002204d8 | increments counter +0x60c, clears +0x606/+0x604, calls f_700168856c | I |
| 0x7000220658 | forwards pointer at global+0x428 to f_7001671e50 | I |
| 0x7000220668 | compares x0 with 7 and calls f_700183f6e4/f_700183eafc | I |
| 0x7000220898 | calls f_700181a6bc on this+0x998, null-checks +0x8, returns 0.5 | I |
| 0x70002209a4 | stores 1 at [x19] and runs mound-visit update chain | I |
| 0x7000220d30 | virtual reset: memsets 0x128 bytes, writes -1 to +0x624 | I |
| 0x7000220f7c | flags x2 sign then tail-calls f_7000246bb0 with 0x6c | I |
| 0x7000221010 | copies 0x170 bytes then calls f_7000221210 and f_7000221448 | I |
| 0x7000221210 | reads LD32[x0], packs constant 0x38e3, calls f_70000c89d8 | I |
| 0x7000221448 | derives flag from LD32[x0] vs 0 and stores at +0x38 | I |
| 0x700022155c | copies 0xd8 bytes and tests bit 0 of [[x1+0x38]+0x18] | I |
| 0x700022171c | posts events 0x38 and 0x3e through f_70005e6830 | I |
| 0x70002219d0 | reads +0x128 and calls f_70002310a4, f_700143bf44 | I |
| 0x7000221b10 | removes events 0x38/0x3e/0x2b7 via f_70005e69d0 | I |
| 0x7000221d3c | posts event 0xed then calls f_70002220d0 and f_7000222640 | I |
| 0x70002220d0 | copies fields from [x1+0x60] into +0x6c/+0x74 | I |
| 0x7000222640 | large per-frame update calling f_7000223960 and f_70003488ec | I |
| 0x7000223574 | compares x24 with 5 and calls the f_7000329xxx animation helpers | I |
| 0x7000223960 | compares two 64-bit values and stores the bool at [x19] | I |
| 0x7000224210 | tests bit +0x10 and byte +0xb minus 0x2b in range 2 | I |
| 0x7000224288 | walks +0x728 to +0x8 to +0x60 then reads +0x31b0 | I |
| 0x700022430c | very large update; calls f_70003488c8 and f_700033a5f0 | I |
| 0x700022519c | calls f_7001667b2c(2) and branches on [+0x300]==1 | I |
| 0x70002252f0 | reads +0x300/+0x310 and calls f_7001657330 with vectors | I |
| 0x7000225414 | looks up slot 2 via f_700016c1f8 and stores object+0x7a0 | I |
| 0x7000225450 | destructor body: sets vtable, releases member +0x18 via f_700055b040 | I |
| 0x7000225488 | deleting destructor: calls f_7000225450 then frees the object | C |
| 0x70002254ac | initialises object header and fields +0x10/+0x30/+0x38/+0x50 | I |
| 0x7000225530 | memsets 0x528 bytes at +0x10, writes id 0x2ed | I |
| 0x70002255a4 | deleting destructor: calls f_70002255a0 then frees the object | C |
| 0x70002255c8 | updates with constants 2.0f/3.0f and calls f_70018c1360 | I |
| 0x7000225a24 | maps [+0x590]==1 to 1 else 3, tails f_700016d374 | I |
| 0x7000225a38 | virtual update using length 0xca, calls f_70019c7290/f_7001080700 | I |
| 0x7000225f04 | compares x1 with 0xa6, copies, calls f_7000226008 | I |
| 0x7000226008 | derives id from +0x590+0x25, stores vec2 (2,0), byte +0x5ac | I |
| 0x7000226c14 | virtual update reading +0x590, checks +0x38, calls f_7000d1cd78 | I |
| 0x70002271c0 | virtual: state from +0x590, calls f_7001678648 and f_700165b6d8 | I |
| 0x70002276d4 | virtual: stores x21 at +0x20, calls f_700176629c, returns 1 | I |
| 0x7000227cdc | queries event 0x27 through the +0x6a8/+0x728 manager | I |
| 0x7000227e70 | initialises record: +0x14=0, +0x18=f_700032a000(), calls f_7000329f5c | I |
| 0x7000228600 | tests LD32[x8+0x8]==6 and field +0x10 | I |
| 0x700022867c | large update calling f_7000d1cd78 and f_7001678648 | I |
| 0x7000229798 | reads record at +0x148, tests type 6, returns bool | I |
| 0x7000229830 | virtual update computing an angle with atan2f, stores +0x20 | C |
| 0x7000229d0c | tests bit at [x1+0x10], calls f_70013f7b88/f_70013f9f68 | I |
| 0x7000229f58 | virtual update comparing 0x224, stores +0x14, calls f_7000227e70 | I |
| 0x700022adf8 | initialises sub-objects at +0x90 and +0x640, tails f_700022b6e4 | I |
| 0x700022b0fc | resets state, stores x21 at +0x5fc and memsets | I |
| 0x700022b2f8 | guarded by f_70000a8190 predicate, then runs f_7000225f04 | I |
| 0x700022b6e4 | allocates 0x58 bytes, builds handler via f_7000225414, tails f_70002255a0 | I |
| 0x700022c040 | branches on value 2 at +0x818, calls f_700022c1ec | I |
| 0x700022c1ec | memmoves a block and clears the byte at +0x11a3 | I |
| 0x700022c464 | computes element address x0 + index*0x5b0 + x9 | I |
| 0x700022c478 | clears fields across the 0x5b0-byte element of array at x0 | I |
| 0x700022c98c | looks up slot 3 via f_700016c1f8 and stores object+0x7f8 | I |
| 0x700022c9c8 | memsets 0x528 bytes, writes id 0x2ed, tails f_700022cff0 | I |
| 0x700022cce0 | guarded by f_70000a8190, copies a record, calls f_70005e6820 | I |
| 0x700022cff0 | allocates helper via operator new and f_700022c98c, reads +0xcb8 | I |
| 0x700022d810 | sets vtable pointer and removes event 0x38 via f_70005e69d0 | I |
| 0x700022da54 | deleting destructor calling f_700022d810 then free | C |
| 0x700022da78 | initialises block at +0x540 and clears byte +0x59c | I |
| 0x700022db1c | moves and clears state then calls f_70005e7320 | I |
| 0x700022defc | reads +0x8 and calls f_7001678648/f_7001657330 | I |
| 0x700022e06c | gated by f_700016d198 predicate, reads byte +0x50, returns 0 | I |
| 0x700022e0fc | picks a vec3 by byte +0x3058 and tails f_70002cd76c | I |
| 0x700022e15c | reads +0x6a8 manager and calls f_7000d1cd98/f_7000329c30 | I |
| 0x700022e540 | shared state query returning a flag from a float compare with 0 | I |
| 0x700022f1c4 | virtual: tests state id 0x10d, memsets, calls f_70002cd76c | I |
| 0x700022f3ec | virtual: reads +0x8, queries id 0x25, calls f_700022f5b8 | I |
| 0x700022f5b8 | branches on [+0x308]==2 and calls f_70003488e0 | I |
| 0x7000230bcc | range-tests an id against 0xc55 and 0xe1e, returns 2 | I |
| 0x7000230e40 | loads floats at +0x78c+0x30/0x38 and calls atan2f | C |
| 0x7000230fac | destructor: sets vtable from +0x840 and frees member +0x18 | I |
| 0x7000231000 | classifies state id 2/0x15, writes x1 and 0x1e to +0x8/+0xc | I |
| 0x700023103c | null-guards object at +0x230 and compares its +0x8 field | I |
| 0x70002310a4 | returns 1 or packed constant 0x6f00ddfb from f_70000a77f0 | I |
| 0x7000231100 | sets state +0xc=0x1e for id class, tails f_700023114c | I |
| 0x700023114c | state machine step on id +0x8 (down to 0x1c), posts events | I |
| 0x70002314f0 | writes classification to +0x8/+0xc and tails f_700023114c | I |
| 0x700023152c | loops while state +0x8 is 0xf or 0x1a, tails f_700023114c | I |
| 0x70002315a8 | builds a record: zeros +0x0/+0x10, loads +0x6a8 then +0x31c0 | I |
| 0x70002315fc | stores x1 at +0x10 and forwards +0xa60 to +0x31c0 | I |
| 0x7000231614 | zeroes +0x0/+0x10 then tail-dispatches through f_70000001d0 | I |
| 0x70002316ac | clears five globals at +0x80/+0x910/+0x918/+0xa20/+0xce8 | I |
| 0x7000231700 | clears byte at +0x85c and word at +0x860 | I |
| 0x700023171c | writes x9 to +0xa20 and +0x5d0, clears pair after +0xe28 | I |
| 0x7000231750 | recomputes mask at +0x854 from +0x850/+0x858, clears +0x860 | I |
| 0x70002317b8 | sets flag byte at global+0x910 and links +0x918 to it | I |
| 0x70002317dc | ORs x0 into the bitmask at +0x850 | I |
| 0x70002317f4 | ORs x0 into the bitmask at +0x858 | I |
| 0x7000231810 | stores x8 at [+0x800], gated by f_70000a8220 | I |
| 0x70002319c4 | calls f_70018688e4 with byte [+0x680] and lengths 0xf/0x32 | I |
| 0x7000231a80 | resets object at +0x4b000 with strcpy, memset and f_7000235924 | C |
| 0x7000231c38 | zeroes +0x234/+0x23c/+0x244 then tails f_7000235924 | I |
| 0x7000231cc0 | releases container at +0x4b9c8 via f_700023f29c/f_700023f248 | I |
| 0x7000231d60 | checks byte +0x230, loads tutorial XML, compares string +0xc80 | I |
| 0x7000231e88 | posts events 0x45 and 0x82 via f_70005e6830 while building state | I |
| 0x7000235350 | predicate returning 0 when f_70000a7f40 is set, else 1 | I |
| 0x70002353bc | if byte +0x230 set, runs f_70002353e8 and clears it | I |
| 0x70002353e8 | removes events 0x45/0x82/0x2df via f_70005e69d0 | I |
| 0x7000235924 | builds a text record from +0x234 using strlen/strcpy and f_70002803f0 | I |
| 0x7000236640 | null-guards [x0] then calls f_7001843da0 and tails f_700183bb44 | I |
| 0x7000236690 | string builder: concatenates and searches with strcat/strstr | C |
| 0x70002368f0 | string builder: strcat/strstr/strcpy on a 0x208-byte buffer | C |
| 0x7000236b50 | checks x1-0x8f within 3 after f_70000aaae0 and returns bool | I |
| 0x7000236c20 | returns 0 for an empty string, else strlen/strstr lookup | C |
| 0x7000236c80 | appends x1 to a buffer with strlen/strcat when non-empty | C |
| 0x7000236d4c | range-tests field +0x234 (5..0xad, 0xf9) and returns a bool | I |
| 0x7000236d94 | calls f_7000205444 when [+0x234] is at most 0x112 | I |
| 0x7000236f90 | looks up via f_7000238938, allocates with f_700055a820, tails f_70002370d4 | I |
| 0x70002370d4 | compares x1 with 0x112 and a count at +0x25c | I |
| 0x7000237134 | guarded by f_70000aaae0, reads +0x728 manager, tails f_7000235eb8 | I |
| 0x700023787c | scans tutorial entries in the 5..0xad id range at +0x641 | I |
| 0x7000237e84 | reads [x8+0x20] and calls f_70012e7450/f_7001768ba0 | I |
| 0x70002381b8 | tutorial trigger: ANDs two masks, calls f_7000237134/f_700023868c | I |
| 0x700023868c | range-tests +0x234 (0x66..0x100) then tails f_7000243db8 | I |
| 0x7000238938 | reads list at +0x798, calls f_70002370d4 and f_70000a8210 | I |
| 0x7000238eb4 | returns element x0+id*0x464+0x258 when id below 0x113 | I |
| 0x7000238ed0 | checks global+0x868 non-null and tests bit 0 of x0 | I |
| 0x7000238f30 | returns 1 when id at +0x234 is at most 0x112 | I |
| 0x7000238f78 | returns 1 when id at +0x234 is within the 0x112 bound | I |
| 0x7000238fc8 | validates id not above 0x112 then calls f_7000236d4c | I |
| 0x7000239014 | shifts a bitmask by in-range id from +0x234 and tests the bit | I |
| 0x700023905c | tests whether the id at +0x234 equals 0x9d | I |
| 0x7000239088 | returns true when id <= 0x112 and has bits outside 0x2 | I |
| 0x70002390bc | validates id <= 0x112 and a second field, returns 1 | I |
| 0x7000239104 | returns true when id <= 0x112 and id has bits outside 0x2 | I |
| 0x7000239138 | tests id at +0x234 equals 0xaa and another value | I |
| 0x7000239170 | returns 1 when id at +0x234 passes a <=0x112 range test | I |
| 0x70002391b8 | returns 1 when id at +0x234 is in an upper-bound range | I |
| 0x7000239204 | flags whether id at +0x234 sits above a bound and in range | I |
| 0x7000239254 | tests whether id-0xab stays within 2 | I |
| 0x7000239284 | tests whether id-0x88 stays within 3 | I |
| 0x70002392b4 | tests whether the id at +0x234 equals 0x19 | I |
| 0x70002392e0 | tests whether the id at +0x234 equals 0x18 | I |
| 0x700023930c | tests whether the id at +0x234 equals 0x1b | I |
| 0x7000239338 | tests whether the id at +0x234 equals 0x1a | I |
| 0x7000239364 | tests whether the id at +0x234 equals 0x1c | I |
| 0x7000239390 | tests whether the id at +0x234 equals 0x85 | I |
| 0x70002393bc | compares id at +0x234 with 0x14 using mask 0x5220 | I |
| 0x7000239418 | tests whether the id at +0x234 is 0x98 or 0x97 | I |
| 0x7000239478 | tests field +0x238 against 0x99 with mask 0x8cc0 | I |
| 0x70002394c0 | tests whether id-0x2a stays within 0x36 | I |
| 0x70002394f0 | tests whether id with low 2 bits cleared equals 0x70 | I |
| 0x7000239520 | tests whether id-0xee stays within 0x25 | I |
| 0x7000239550 | shifts a bitmask by id-0xf1 when within 0xa | I |
| 0x7000239588 | tests whether the id at +0x234 equals 0x7f | I |
| 0x70002395b4 | tests whether the id at +0x234 equals 0x81 | I |
| 0x70002395e0 | tests whether the id at +0x234 equals 0x82 | I |
| 0x700023960c | tests the id at +0x234 against 0x8b and an upper bound | I |
| 0x700023965c | tests whether the id at +0x234 equals 0x64 | I |
| 0x7000239688 | validates id <= 0x112 and a second field, returns 1 | I |
| 0x70002396c8 | tests whether field +0x238 equals 0x1d | I |
| 0x70002396fc | tests the id at +0x234 against 0x96 and 0x14 | I |
| 0x700023976c | returns float field +0x248, default 1.0f | I |
| 0x700023978c | returns float field +0x24c, default 1.0f | I |
| 0x70002397ac | returns float field +0x240, default 0.0f | I |
| 0x70002397cc | large switch on tutorial id +0x234, returns 0x39 | I |
| 0x700023b0d0 | tutorial setup reading byte +0x680 and loading OnRamp.xml | C |
| 0x700023b3b0 | indexes 0x464-byte tutorial records and runs a long routine | I |
| 0x700023f0f0 | stores x1 at +0x18 and flag 1, calls f_700023f570 | I |
| 0x700023f248 | recursive tree free: walks both children then releases the node | I |
| 0x700023f29c | recursive tree free: walks children, releases node, calls f_700000e650 | I |
| 0x700023f310 | string-keyed node insert using strcmp, strcpy and f_700055a820 | C |
| 0x700023f440 | string-keyed map insert using strcmp and strcpy | C |
| 0x700023f570 | parser dispatch on ! and ? bytes at the cursor | I |
| 0x700023f7b0 | allocates an aligned array, parses values via f_700023fb80/f_700023fe60 | C |
| 0x700023f990 | scans a string and allocates an array of its length | C |
| 0x700023fae0 | scans bytes until the 0x3e delimiter, writing a flag | I |
| 0x700023fb80 | allocates an array then decodes via f_7000240110 and f_70002403d0 | C |
| 0x700023fe60 | recursive parser decoding a token with f_7000240690 | I |

</details>
<details>
<summary>0x7000240000 – 0x700027ffff · 318 functions</summary>

| Address | Role | Tag |
|---|---|---|
| 0x7000240110 | table-driven byte decoder using tables at -1 and +0x2bd | I |
| 0x70002403d0 | table-driven byte decoder using the second table at +0x3bd | I |
| 0x7000240690 | table-driven byte decoder using the table at +0x4bd | I |
| 0x7000240948 | stores x1 and reads +0xb0, calls f_700166f99c/f_700166f9c4 | I |
| 0x70002409f0 | blends pose channels: calls f_7000240fd0, f_7000241160, f_7000241390 | I |
| 0x7000240fd0 | per-limb blend gated by byte +0x38, calls f_7000241780/f_70002414f0 | I |
| 0x7000241160 | computes a rotation with sinf/cosf and f_70013f16e0 | C |
| 0x7000241390 | builds a transform with constant 9984.0f from +0x710 | I |
| 0x70002414f0 | copies a 12-vector pose block and calls f_7001675870 | I |
| 0x7000241780 | checks float +0x1c and selects state 7 or 0x2f | I |
| 0x70002418e0 | packs pose vectors and calls f_700167557c | I |
| 0x7000241bd0 | maps state id x0 to indices 7/0x2f then builds a pose | I |
| 0x7000241fb0 | copies pose parameters from x1 into x8 and calls f_7000240948 | I |
| 0x7000242060 | forwards LD32[x0+0x4] and [+0xa60]+8 to f_70001b1f50 | I |
| 0x700024207c | resolves player by index +0x4 in +0x6a8, calls f_7000242184 | I |
| 0x7000242184 | resolves player by +0x4 index and drives animation via f_7001668dc0 | I |
| 0x70002423cc | loads +0x6a8, calls f_70001b1f50 on +0x4 field, returns 1 | I |
| 0x7000242528 | guards on +0x8 state, then calls f_700166a51c and f_70018c1870 | I |
| 0x70002426c0 | checks +0x8, calls f_70003488e0 and f_700166a51c | I |
| 0x70002427b0 | guards +0x8, loops calling f_700165c6bc, returns 1 | I |
| 0x7000242ab4 | reads +0x8 flag, calls f_7001669d88, returns 0 | I |
| 0x7000242b38 | loads table at +0xa60, calls f_70001b1f50, returns 0 | I |
| 0x7000242bc0 | if f_7000242d28 true, calls f_7001678648 and f_700143cc7c | I |
| 0x7000242d28 | loads +0x6a8, calls f_70001b1f50 then f_7001665e08 | I |
| 0x7000242e2c | if +0x8 equals 6, calls f_7000de8094 and f_700143cbe0 | I |
| 0x7000242f0c | loads +0x6a8, calls f_70001b1f50, tails f_7000242fc0 | I |
| 0x7000242fc0 | animation step on table +0xa60, calls f_700165b6d8 and f_7001668dc0 | I |
| 0x70002432d0 | zeroes 0x28-byte struct, calls f_700024347c, tails f_70005e6830 | I |
| 0x700024347c | allocates via f_700055a810(1) and zeroes fields up to +0xe0 | I |
| 0x7000243668 | looks up registry at +0x700, calls f_70002310a4 then f_700055a810 | I |
| 0x70002437a0 | if flag +0xd8 set, runs f_700024207c and f_700024347c | I |
| 0x7000243b30 | constructs 0x18-byte object with +0xc=0x7ffffffff, calls f_70000cc4bc | C |
| 0x7000243ba8 | frees the pointer at +0x0 if set | C |
| 0x7000243bb8 | builds a request, calls f_7000a8325c and f_7000243db8 | I |
| 0x7000243db8 | fielder decision helper calling f_70002e4650, f_70002e8160, f_70002eaca0 | I |
| 0x7000244008 | large update calling f_70002449ec and f_70000a7fa0 | I |
| 0x70002449ec | sets byte +0x25 from f_70005e89a8 and calls f_70002e8160 | I |
| 0x7000244d0c | unless +0xc is -1, calls f_70002e8160 and f_70000aa6c0 | I |
| 0x7000244d70 | resets +0x8 and sets +0x10=7, calls f_70005e6b40 | I |
| 0x7000244ddc | calls f_70002e2348, then tails f_7000243bb8 with 0 | I |
| 0x7000244e70 | accumulates counter +0xd8 over weight table at +0xd4 | I |
| 0x70002450b0 | clamps arg3 against 4, draws via f_70013f1050 and f_70013f1090 | I |
| 0x7000245520 | renders widget through f_70013f1050 and f_70013f1090 | I |
| 0x700024586c | builds float args from +0x1c and constants, calls f_70013f1130 | I |
| 0x70002458c4 | reads +0x78, emits via f_70013f1130, clears +0xfc | I |
| 0x7000245a1c | big widget update calling f_7000253dcc, clears +0x38 | I |
| 0x7000246bb0 | switches on pointer, calls f_70018450e8 and f_7000245bb8 | I |
| 0x7000246f94 | sets +0xbc=1, calls f_7000247318 then tails f_7000248000 | I |
| 0x7000247004 | computes sinf/cosf from +0xb8 and stores at +0x138 | C |
| 0x7000247318 | large pitch resolution calling f_70018450e8 and f_700183bf50 | I |
| 0x7000248000 | large pitch follow-through, calls f_70018c1cf0 and f_70001ebbc0 | I |
| 0x70002489b8 | sets up arguments then tails f_7000247318 | I |
| 0x7000248a78 | pitcher reset calling f_700024c084, f_70000bbd60; clears +0x24 | I |
| 0x7000248e08 | stores release flags at +0x5c..+0x5f and pointer +0x44 | I |
| 0x7000248e5c | copies 12-byte vector from x2 to +0x38, tails f_7000247318 | I |
| 0x7000248e70 | indexes table via f_7000253dcc, returns float at +0x24 | I |
| 0x7000248e8c | indexes table via f_7000253dcc, returns float at +0x14 | I |
| 0x7000249948 | if flag +0x12 set, blends +0x50 pair via f_70013f1050 | I |
| 0x7000249cc8 | reads +0x78 and +0xe0, calls f_700024b6a8 and f_70018c1360 | I |
| 0x700024ab18 | indexed by +0x12, calls f_700024b7f8 and f_70018c1870 | I |
| 0x700024b0d0 | returns 1.0f when +0x12 clear, else draws via f_70013f1050 | I |
| 0x700024b230 | draws meter via f_70013f1050, defaulting to 1.0f | I |
| 0x700024b3a0 | computes max blend weight for state +0x12, draws f_70013f1050 | I |
| 0x700024b6a8 | if state +0x12 is not 7, converts entry with sinf/cosf | C |
| 0x700024b7f8 | builds shape from table entry +0x12, calls f_70013f1050 | I |
| 0x700024be10 | copies 16 bytes from [x1+0x88] to +0x68 | I |
| 0x700024be20 | reads +0x40, calls f_70017c23a0 and f_70000a8df0 | I |
| 0x700024c01c | maps field +0x418 to table index, tails f_70018c1360 | I |
| 0x700024c084 | returns code 3 when f_70000a80f0 true, else f_70001520bc | I |
| 0x700024c27c | zeroes +0x8/+0xb8/+0xa8, copies 12 bytes to +0x98 | I |
| 0x700024c2fc | resets +0x8 and +0xc4, calls f_700024c3e4 and f_70013f1050 | I |
| 0x700024c3e4 | interpolates value at +0x18 via f_70000a8d80 and f_70002ed844 | I |
| 0x700024c560 | windup update calling f_700024c7e4, tails f_70014a691c | I |
| 0x700024c7e4 | branches on f_700024c084 result 4, tails f_70002ebe18 | I |
| 0x700024ca64 | computes vector length with sqrtf, calls f_70000aa7c0 | C |
| 0x700024cbb8 | enters state 2 at +0x8, calls f_700024ccac and f_70005e6b40 | I |
| 0x700024ccac | tests float +0xd8, calls f_700144343c and f_7001442e18 | I |
| 0x700024ce10 | advances +0x10 by 0.5, tails f_70000a8c50, sets state 3 | I |
| 0x700024cf58 | windup start: f_700024c084 then f_7000252cc4 and f_70002eb608 | I |
| 0x700024d208 | gated by f_7000238ef4, computes aim vector, calls f_70013f1050 | I |
| 0x700024d540 | runs f_700024c084 then f_700024e060 over buffer f_70000bb658 | I |
| 0x700024d730 | gated by f_7000239390, calls f_700024d208 and f_70005e6b40 | I |
| 0x700024e060 | if flag +0xcc set, calls f_700024fe08 and f_7000239520 | I |
| 0x700024e17c | large aim update calling f_70002395e0 and f_700024ccac | I |
| 0x700024e7cc | reads flag +0xa6, calls f_70002e9a20 and f_700024c084 | I |
| 0x700024ede0 | tests +0xcc then calls f_70002803f0 and f_700027c760 | I |
| 0x700024efa0 | large update calling f_7000d1ee18 and f_7000d45984 | I |
| 0x700024fccc | uses sub-object at +0x9654, calls f_7000251b50 and f_700025223c | I |
| 0x700024fe08 | reads +0x54 pair, calls f_70018c16b0 and f_7000252c18 | I |
| 0x70002500b8 | reads [+8]+0x148, calls f_700143dbb0, clears +0xd4 | I |
| 0x7000250148 | sets flag +0xcc=1 and state 3, zeroes 0x20 bytes | I |
| 0x7000250284 | frees pointer at +0x8a8 and clears the slot | C |
| 0x70002502b4 | initialises state at +0x8..+0x40, clears +0x8b0 | I |
| 0x70002502f4 | large pitch-meter update: f_7000250b60, f_7000250f28, f_7000251470 | I |
| 0x7000250b60 | loops calling f_7000250f28 and f_70000a8c50 | I |
| 0x7000250f28 | indexes 0x14-stride table at +0xdb0 by byte +0xc, returns count+1 | I |
| 0x700025121c | indexes 0x14-stride table at +0xdb0 and sums float fields | I |
| 0x7000251470 | projects table entry with sinf/cosf, calls f_70002ea384 | C |
| 0x7000251b50 | computes normals via f_70000aa760, calls f_7000251470 | I |
| 0x7000252110 | zeroes output vector, builds with sinf/cosf and f_70002ea384 | C |
| 0x700025223c | increments counter at +0x9654+0x48 limited to 10/11 | I |
| 0x70002523c8 | draws meter arc with sinf/cosf, tails f_7000252110 | C |
| 0x7000252808 | returns +0x10 minus 0.0996 minus incoming float | I |
| 0x7000252824 | scales f_700025121c result by float at +0x20 | I |
| 0x7000252850 | writes x0+0x50 to out pointer, returns +0x48 | I |
| 0x7000252864 | writes x0+0x4b50 to out pointer, returns +0x4c | I |
| 0x700025287c | fills command struct type 1 from x1 vector | I |
| 0x70002528a8 | fills command struct type 2, selects code 3 or 4 | I |
| 0x7000252908 | fills command struct type 3, draws via f_70013f1090 | I |
| 0x7000252a30 | fills command struct type 4 with 0.5 blend flag | I |
| 0x7000252a98 | fills command struct type 5 from x1 vector | I |
| 0x7000252ac0 | copies x1 vector to +0x28 and +0x30, sets +0x36 | I |
| 0x7000252af4 | fills command struct type 6, draws via f_70013f1090 | I |
| 0x7000252c18 | fills command struct type 8, calls f_70018c1360 | I |
| 0x7000252cc4 | scales and draws command structs via f_70013f1130 | I |
| 0x7000253014 | fills command struct type 7 from x1 vector | I |
| 0x7000253040 | tests mode 0xb, calls f_7000253204 and stores bool | I |
| 0x7000253204 | compares pose index with 7, calls f_700181a6bc and f_7000253640 | I |
| 0x7000253640 | converts float to int and negates, calls f_700181a6bc | I |
| 0x7000253768 | update calling f_70016703f0, f_70002803f0 and f_70001db950 | I |
| 0x7000253b1c | classifies value near 9 into flag x21, calls f_70002803f0 | I |
| 0x7000253d00 | stores pose fields +0x14/+0x1c, calls f_7001687d50 and f_7001687dd8 | I |
| 0x7000253d5c | clears flag +0x9b0 for event ids 0x2a2/0x29f/0x71 | I |
| 0x7000253dcc | returns cleared slot of 0x28-stride table at +0x850 | I |
| 0x7000253e04 | if +0xc set, loads +0x20 entry, tails f_70001b1f50 | I |
| 0x7000253e78 | dispatches animation update through f_7000d1cd98 and f_7001356190 | I |
| 0x7000254060 | large action dispatch on +0x0/+0xc calling f_7000259850 | I |
| 0x700025489c | reads +0xc, calls f_7000165f30 and f_700032a4b0, returns bool | I |
| 0x7000254b10 | gated by f_7000165f30, tails f_7000d47198 with +0x70 | I |
| 0x7000254bd0 | true only when [+0x148]+8 zero and +0x10 nonzero | I |
| 0x7000254c40 | checks [+0x148]+8 equals 6, tails f_700146d1d0 | I |
| 0x7000254c68 | action case 0xf: calls f_70001b0d14 and f_7000349ad8 | I |
| 0x7000255144 | classifies id against 0x73, calls f_7001442e18 and f_7001350c68 | I |
| 0x7000255204 | reads +0xc, calls f_700146d688 and f_700146d640 | I |
| 0x7000255440 | action update calling f_7001667c80, returns AND of tests | I |
| 0x70002557f4 | true only for state 3 or 6, calls f_7001469620 | I |
| 0x7000255864 | needs state 1 with +0x14 set, calls f_700021ad28 | I |
| 0x70002559dc | action update calling f_700143bf44 and f_700146d218 | I |
| 0x7000255d20 | returns whether [+0x148]+8 is zero and +0x10 set | I |
| 0x7000255d90 | inverted test of [+0x148]+8 and +0x10 | I |
| 0x7000255e00 | checks [+0x148]+8 equals 6, tails f_700146d8a8 | I |
| 0x7000255e30 | loads +0x6a8 and calls f_70001b1f50 with id 6 | I |
| 0x7000255f4c | reads +0xc, calls f_70002560d0 and f_70000b66a0 | I |
| 0x70002560d0 | tests id 0xc361 then calls f_700144b270 and f_700146abcc | I |
| 0x70002561f0 | reads [+0x818]+0x220, tails f_7000197724 with 2.0f | I |
| 0x7000256270 | checks [+0x148]+8 equals 6, calls f_7001468f04 | I |
| 0x70002562d0 | runs only when +0x8 and +0x14 are zero, calls f_7001667c80 | I |
| 0x70002567fc | calls f_700016f0c0 and f_700143bf44 after f_7000d1cd98 | I |
| 0x7000257274 | compares field with 0x20 after +0xc gate, calls f_7000378560 | I |
| 0x70002572f0 | calls f_70001b0418 and f_7000205edc, returns 1 | I |
| 0x70002573e0 | action update calling f_70001b0c6c and f_700143bf44 | I |
| 0x7000257688 | calls f_70001b0b68 and f_700143cc7c, returns 0 | I |
| 0x7000257828 | calls f_700146ea30 and f_7001667c80 after f_7000d1cd98 | I |
| 0x700025796c | action update calling f_700146e074 and f_7001468f04 | I |
| 0x7000257c04 | calls f_7000257e8c and f_700143f114, returns 1 | I |
| 0x7000257e8c | tests id against 0x73, tails f_700143f254 | I |
| 0x7000257f1c | tests +0xc then extracts bit 2, calls f_700016fad0 | I |
| 0x7000258034 | action update tail-calling f_700135ed4c, calls f_7001469d50 | I |
| 0x70002583c4 | returns false unless +0x14 equals 0x11 | I |
| 0x7000258570 | compares +0x14 with 0x12, calls f_700143f114 and f_700143f254 | I |
| 0x7000258680 | large action update calling f_700143bf44 and f_700144b270 | I |
| 0x7000258e24 | calls f_700143db54 and f_7001442740, returns bool | I |
| 0x7000259078 | gated by f_70002567fc, then calls f_700016f0c0 | I |
| 0x7000259130 | for event 0x2a reads +0x148, calls f_7001356190 | I |
| 0x7000259220 | iterates objects via f_700140f098, tests flag +0x10 | I |
| 0x7000259280 | returns whether [+8] zero and [+0x10] set | I |
| 0x70002592f0 | returns true when state +0x8 is 6, calls f_7001469620 | I |
| 0x7000259348 | action update calling f_70001b1e74 and f_700143bf44 | I |
| 0x7000259550 | calls f_700146adc8 and f_70001b09c8, returns false | I |
| 0x70002596d8 | calls f_700143bf44 and f_700144b3c0 | I |
| 0x7000259850 | calls f_70013583e4 and f_7001440dd0 after f_7000d1cd98 | I |
| 0x7000259ac0 | initialises three 0x1c-stride sub-objects, tails f_70005e6830 | I |
| 0x7000259c4c | zeroes fields across a 0x120-byte structure | I |
| 0x7000259cc4 | registry lookup at +0x700, calls f_70002310a4 then f_7000253e04 | I |
| 0x7000259fa0 | registry lookup +0x700, calls f_7000253e78, virtual +0x30 | I |
| 0x700025a5d0 | initialises +0xc0..+0xd4 fields, calls f_700025aaa0 | I |
| 0x700025b1e0 | reads [+0]+0x258, tails f_70000b4070 with +0x128 | I |
| 0x700025b210 | tests id 0xc364, calls f_700144b270 and f_7001469620 | I |
| 0x700025b478 | propagates +0x4 state via f_7000d1e7b8 and f_7000d1ea3c, loads +0xd0 | I |
| 0x700025b4d0 | propagates +0x4 state, calls f_70001cf4e4 | I |
| 0x700025b5a4 | propagates +0x4 state, calls f_7000208fe4 | I |
| 0x700025b6ac | propagates +0x4 state, calls f_700034a314 and f_700016fad0 | I |
| 0x700025b798 | large update: f_700030054c, f_7000d1ec74, f_700026125c | I |
| 0x700025c004 | propagates +0x4 state and returns field +0xd0 | I |
| 0x700025c05c | reads flag +0x10 and vtable +0xc, compares with 0xa | I |
| 0x700025c100 | checks flag +0x10 and vtable field, returns 0 | I |
| 0x700025c1a0 | virtual call through vtable +0x60, reads +0x9c | I |
| 0x700025c220 | grows +0xc toward 0.0498 limit with sinf/cosf, calls f_700025c388 | C |
| 0x700025c388 | uses +0xa48 sub-object, sinf/cosf, calls f_700135027c | C |
| 0x700025c480 | large update: f_700030054c, f_70000a7770, f_700146adc8 | I |
| 0x700025c9a4 | propagates +0x4 through f_7000d1ec74, calls f_700023103c | I |
| 0x700025cad0 | forwards +0x4 through f_7000d1ea3c, calls f_70003a6aa0 | I |
| 0x700025cb80 | true when arg is 4 and flag +0x10 matches | I |
| 0x700025cbe0 | reads +0x8 and +0x10 of object, calls f_700012cedc | I |
| 0x700025ccf0 | checks [+0x148]+8 equals 6, tails f_700146d1d0 | I |
| 0x700025cd20 | reads +0x8/+0x10 pair, calls f_700146a85c and f_7001469824 | I |
| 0x700025cee4 | for state 0xd calls f_70016703f0 and f_7001664f40 | I |
| 0x700025cf6c | propagates +0x4 state, calls f_700030083c | I |
| 0x700025d324 | inverts f_700025c9a4 result and returns it | I |
| 0x700025d39c | computes sinf/cosf placement, calls f_700135027c and f_700167557c | C |
| 0x700025d48c | compares +0x4 with 0x1e, calls f_700025d57c and f_700025d654 | I |
| 0x700025d57c | propagates +0x4, calls f_700026379c, tails f_70000ec4a0 | I |
| 0x700025d654 | calls f_7001460f74, tails f_70014610c0 with 1.0f | I |
| 0x700025d770 | tests bit (1<<+0x300) of a mask, calls f_70001b0c6c | I |
| 0x700025d878 | large update using fma, calls f_700146b2ac and f_700143f114 | I |
| 0x700025dd94 | propagates +0x4 state, calls f_70000ecdc0 and f_7001664f40 | I |
| 0x700025df58 | calls f_7001469adc and f_700146ba34 for the +0x4 state | I |
| 0x700025e350 | checks [+0x148]+8 equals 1, calls f_7000262aa0 | I |
| 0x700025ed50 | large update: f_700165c5a8, f_700166fbc0, tests +0x1 against 0x1e | I |
| 0x700025f530 | large update selecting code 0x1a/0x1b, calls f_7001664f40 | I |
| 0x700025fe90 | true when +0x8 is 6 and +0x1 matches | I |
| 0x700025ff30 | very large update: f_70002131a8, f_70001b1e44, tests +0x8 vs 3 | I |
| 0x7000260b5c | propagates +0x4, calls f_70014086e4 and f_70002dea98 | I |
| 0x7000260c28 | tracks byte +0x0 change and stores state at +0x1c | I |
| 0x7000260c70 | when +0x8 is 1, compares floats via f_7001385acc and f_700135751c | I |
| 0x7000260d98 | tests +0x8 against 9, calls f_70002ad2e8 and f_700025d57c | I |
| 0x7000260ff4 | reads state word at +0x4 and calls f_70002bf884 | I |
| 0x70002610ec | advances state at +0x4 then tails f_7000320f18 | I |
| 0x70002611f0 | clears flag bytes +0x2 and +0x42, stores +0x1c, returns 0 | I |
| 0x700026125c | state check: compares +0x4, calls f_700143bf44, returns bool | I |
| 0x7000261320 | reads two values via f_70002179d0 and f_7000217a30 and blends them | I |
| 0x700026137c | animation state step writing state byte at +0x1, calls f_7000264030 | I |
| 0x7000261780 | stores LD64[x8+0xb78] at [x0] and calls f_7001657330 | I |
| 0x7000261c14 | update: square-roots a distance and branches on its sign | I |
| 0x700026255c | builds a bit mask from +0x700, tests byte table at +0x11 | I |
| 0x7000262860 | checks state at +0x4 and tails f_700025cf6c | I |
| 0x70002628f4 | tests flag word at +0x5b0 against 0x1c then runs a handler | I |
| 0x7000262aa0 | virtual dispatch through vtable slot +0x60, reads +0x9c | I |
| 0x7000262b68 | initialiser clearing +0x2/+0x42 and setting +0x4, +0x18, +0x3c | I |
| 0x7000262bc0 | checks mode at +0x258 for 4 or 2 and returns 0.5 | I |
| 0x7000262ca4 | main update: reads child +0x8, calls f_700026125c and f_7000262bc0 | I |
| 0x7000263680 | dispatches to f_70002638fc or f_7000263b08 after f_700025c480 | I |
| 0x700026379c | checks state at +0x4 against -1 then calls f_70003a6aa0 | I |
| 0x70002638fc | clears +0x24 then calls f_70002628f4 and tests its bool | I |
| 0x7000263b08 | runs f_7000264528 then f_700026137c to drive the next state | I |
| 0x7000263da4 | update calling f_700025dd94 and f_700135027c with float state | I |
| 0x7000264030 | computes a 0/1 flag from a float compare and updates channels | I |
| 0x7000264424 | switches on byte at +0x0 (0xd or 0x9) then tails f_700025d57c | I |
| 0x7000264528 | checks state at +0x4, calls f_70002649b4, tests byte +0x0 | I |
| 0x7000264960 | range-tests byte +0x0 (8..0xe, under 0x1e), calls f_700025d654 | I |
| 0x70002649b4 | reads floats at +0xc/+0x18 and sign of +0xa8, calls f_700025f530 | I |
| 0x7000264bd8 | range-checks argument against 0x200, 0x3c..0xfa, 0x6; returns bool | I |
| 0x7000264c70 | vtable slot 5 computes cosf(x) scaled by pi | C |
| 0x7000265064 | reads globals at +0xde8 and +0xdf0, calls f_70000a7360 | I |
| 0x700026517c | forwards the +0xde8/+0xdf0 pair with offset +0x10 | I |
| 0x7000265224 | same shape as f_700026517c: forwards +0xde8/+0xdf0 with +0x10 | I |
| 0x70002652cc | gathers +0xde8/+0xdf0 scene data and processes it at length | I |
| 0x7000265ea0 | vtable slot 0 stores object base at [x0] and tests +0x1f8 | I |
| 0x7000265f14 | deleting destructor: calls f_7000265ea0 then free | C |
| 0x7000265f50 | large pose update reading +0x8 and writing 32.0 constants | I |
| 0x70002695cc | vtable slot 8 reads child +0x8 and +0x148, calls f_700146e0d4 | I |
| 0x700026a240 | type handler on +0x9c calling catch predicates f_700146d688/f_700146d5f4 | I |
| 0x700026a4f4 | predicate: true when +0x10 flag clear and type +0xc == 0xe | I |
| 0x700026a548 | predicate: true when +0x10 flag clear and type +0xc == 0xf | I |
| 0x700026a59c | predicate: true when +0x10 flag clear and type +0xc == 0x10 | I |
| 0x700026a5f0 | predicate: same shape as A4F4, type +0xc == 0xe | I |
| 0x700026a644 | predicate: same shape as A548, type +0xc == 0xf | I |
| 0x700026a698 | predicate: same shape as A59C, type +0xc == 0x10 | I |
| 0x700026a6ec | predicate: true when +0x10 clear and type +0xc == 3 | I |
| 0x700026a740 | predicate: true when +0x10 clear and type +0xc == 2 | I |
| 0x700026a794 | checks type +0x9c and argument x2, calls f_700026a91c | I |
| 0x700026a91c | predicate: true when +0x10 clear and type +0xc == 5 | I |
| 0x700026a970 | reaction handler keyed on +0xbc == 0xd, calls f_700026af0c | I |
| 0x700026af0c | predicate: type +0xc == 7 and +0xbc == 0x26 | I |
| 0x700026af78 | returns true when +0xbc == 0x14 and flag +0x10 set | I |
| 0x700026afd4 | predicate: true when +0x10 clear and type +0xc == 1 | I |
| 0x700026b028 | checks +0xbc == 0x24 and byte +0xb == 1 | I |
| 0x700026b0b0 | returns true when +0xbc == 0x23 and flag +0x10 set | I |
| 0x700026b10c | guards x1 then calls f_7000165354 and f_7001469620 | I |
| 0x700026b274 | large update calling f_7000184870 and f_70001848e8 on two objects | I |
| 0x7000270724 | guards null, zeroes vector, sets w=1, calls f_7001437e00 | I |
| 0x70002708a0 | loops on counter at +0x104 calling f_700143a720 | I |
| 0x7000270920 | computes delta between +0x104 and +0x108, calls f_7001444d10 | I |
| 0x70002709c0 | predicate: non-null, type at +0x8 is 6, +0x10 checked | I |
| 0x7000270a30 | predicate: +0xbc is 0x1c or 0x1a | I |
| 0x7000270ad4 | predicate: +0xbc is 0x1c/0x1a plus byte +0x10 checks | I |
| 0x7000270d40 | range test on +0xbc (0x6..0x23) returning one bit | I |
| 0x7000270de0 | predicate: non-null, flag +0x10 clear, type check on vptr+0xc | I |
| 0x7000270e50 | predicate: type at +0x8 is 1 and +0x10 non-null | I |
| 0x7000270ec0 | predicate: type at +0x8 is 1 with extra field checks | I |
| 0x7000270fac | clears +0x8 then tails f_70000c06a8 on global +0xa60 | I |
| 0x7000270fcc | handler for mode +0x5b0 == 0x15, calls f_70003488a8 | I |
| 0x70002713f0 | guards +0xbc == 0x23 then runs a 2069-op body | I |
| 0x7000273730 | predicate: non-null, type at +0x8 is 1 and +0x10 set | I |
| 0x7000273798 | vtable slot 3 memsets a buffer and tail-calls f_700055a810 twice | C |
| 0x7000273984 | shifts four arguments into x2..x5 and calls f_700144b3c0 | I |
| 0x70002739d0 | predicate: non-null, type at +0x8 is 1 | I |
| 0x7000273a40 | checks child +0x148 has type 1 and non-null +0x10 | I |
| 0x7000273ab0 | guard predicate then large body that calls f_70005e6b40 | I |
| 0x7000274124 | saves +0x1c into +0x20 then calls five sub-handlers | I |
| 0x7000274210 | reads child +0x8, calls f_7000185d6c then a setup chain | I |
| 0x7000274474 | large state handler masking a status word and comparing with 0x58 | I |
| 0x70002751ac | checks child +0x8 type +0x40 == 1 and reads +0x1c | I |
| 0x700027529c | reads +0x148 and requests clip 0xc371 via f_700143bf44 | I |
| 0x70002753d4 | requests clip 0xc371 then calls f_7001466c4c and f_7000191150 | I |
| 0x7000275528 | reads child +0x8, calls f_70003488c8 then f_700016fad0 | I |
| 0x7000275654 | gates through f_700018f510/f_7000172590 then calls f_7001434290 | I |
| 0x7000275860 | predicate on child +0x148 type 6 then tails f_700146d478 | I |
| 0x7000275888 | walks list at [x1], self-tails to f_7000275888, then frees | C |
| 0x7000275a74 | initialiser: stores vtable at +0x0, arg at +0x8, sets +0x10=5 | I |
| 0x7000275aa8 | deleting destructor: calls f_7000275aa4 then free | C |
| 0x7000275acc | vtable slot 3: on state +0x10 == 5 computes atan2f | C |
| 0x7000276c44 | sets flag bits at +0x28 and calls f_70013f1200 | I |
| 0x7000276d88 | jump-table dispatch on x0-0x14 (nine cases), calls f_700146ff90 | I |
| 0x700027a654 | large update computing atan2f and calling f_700135027c and f_70013f1200 | C |
| 0x700027bf80 | setter storing both arguments at +0x3cc and +0x3d0 | I |
| 0x700027bf9c | returns constant 0 | I |
| 0x700027bfb0 | returns -1.0f or zero from the x2 < 1 compare, calls f_7001385ae8 | I |
| 0x700027c000 | returns -1.0f when the high word of x2 is under 0x12 | I |
| 0x700027c050 | sets vector constants 1 and 0 then calls f_700027c348 | I |
| 0x700027c348 | large composite build that writes state 2 at +0xd8 | I |
| 0x700027de00 | returns a pointer to global +0x778 plus 0x8 | I |
| 0x700027de10 | reads child pointer at +0x8 and tails f_70001b0bec | I |
| 0x700027de18 | reads child +0x8, picks 0 or 9, calls f_700135a3f4 | I |
| 0x700027df68 | writes float 0.1 to +0xc0 and refreshes animation | I |
| 0x700027e29c | guards +0x18 == 0x2da then calls f_7001386d40/f_7001386e48 | I |
| 0x700027eaa4 | at-bat handler calling f_700027de18 and f_700135359c | I |
| 0x700027fa24 | reads child +0x8 and computes a value via f_7001444d10 | I |

</details>
<details>
<summary>0x7000280000 – 0x70002bffff · 64 functions</summary>

| Address | Role | Tag |
|---|---|---|
| 0x70002803f0 | shared accessor: f_7000d1cd98 then tail f_7000206034 | I |
| 0x7000280404 | reads child at +0x8 and tails f_70001b0bb4 | I |
| 0x7000280c6c | forwards child +0x8 to f_70003488e0 | I |
| 0x7000280c74 | starts a batched call using ids 0x271 and 0x2cb | I |
| 0x70002813fc | wrapper: sets up 1 and calls f_700055a810 and f_7001443f10 | I |
| 0x7000281480 | reads battery state at +0x7a8 and byte +0x86, compares a float | I |
| 0x70002820bc | tests argument against 3..5, stores +0x108, calls f_70013f2478 | I |
| 0x70002822e0 | reads child +0x8 and its +0x148, calls f_700181a6bc | I |
| 0x70002824ec | reads child +0x8 then global +0x998 and calls f_700181a6bc | I |
| 0x7000284220 | adds the float at +0x114 and writes it to +0x10c | I |
| 0x7000284348 | walks +0x260 to +0x68 to +0x18 and calls f_70013f1200 | I |
| 0x7000284470 | calls virtual slot at +0x268 then clears +0x148 and +0x134 | I |
| 0x7000284fc4 | stores result at +0x58, calls f_70014857b4, clears +0x134 | I |
| 0x700028501c | multi-base destructor: stores vtable pointers, self-tails, frees | C |
| 0x70002851d8 | deleting destructor: calls f_700028501c then free | C |
| 0x70002851fc | deleting destructor for this-0x10: f_700028501c then free | C |
| 0x7000285224 | deleting destructor for this-0x18: f_700028501c then free | C |
| 0x70002856cc | sets up floats 0.5 and 0.6 then tails f_700028581c | I |
| 0x700028581c | zeroes a large struct at global +0x7a0 and resets the at-bat | I |
| 0x70002859dc | chains f_7000d1e798 then f_70001db950 then f_70001e23d8 | I |
| 0x7000285f84 | clears +0x3250, +0x134, +0x164 then tails f_700027e570 | I |
| 0x7000286070 | reads +0x78, builds a vector, then tails f_7001367be0 | I |
| 0x7000286468 | initialises vectors to 0 and 1 then calls f_70018c1360 | I |
| 0x70002865c4 | guards +0x100 against -1 then calls f_7001869df4 | I |
| 0x7000286718 | walks global +0x688 and calls f_70000a77b0 and f_70000a7460 | I |
| 0x7000286954 | reads +0x688 and negates a bool from f_70000a7fa0 | I |
| 0x7000286dd4 | huge handler branching on clip 0xc368 through f_700143bf44 | I |
| 0x7000289458 | sums counters at +0x144/+0x140 and fields at +0x10 | I |
| 0x7000289480 | returns whether f_700028949c() result is below 3 | I |
| 0x700028949c | shared accessor: f_7000d1cd98, f_7000206034, then reads result +0x8 | I |
| 0x7000289724 | returns whether f_700028949c() result is below 6 | I |
| 0x7000289740 | huge play-result handler masking flags at +0x3250 | I |
| 0x700028b17c | reads child +0x8 and calls f_700028cfc0 and f_70000ab500 | I |
| 0x700028b418 | requests clips 0xc369 and 0xc36a via f_700143bf3c | I |
| 0x700028b4a4 | guards f_70000a7870 then refreshes animation with f_7001678648 | I |
| 0x700028b64c | fires event 0x5a through f_70005e8834 and f_70005e6b40 | I |
| 0x700028b688 | composite calling f_70018c16b0 and f_70013f2478 on the batter | I |
| 0x700028ba84 | returns true when f_700028949c() is 0xe, 2, 5, 8 or 0xb | I |
| 0x700028bab0 | requests clip 0xc366 at line 0x2be via tail f_700143bf3c | I |
| 0x700028bac4 | requests clip 0xc366 twice at lines 0x2bf and 0x2c0 | I |
| 0x700028bb14 | double virtual call through vtable +0x78 then musttail slot +0xb0 | I |
| 0x700028bc14 | requests clip 0xc36e at lines 0x2df and 0x2d3 | I |
| 0x700028bc64 | requests clip 0xc36e at lines 0x2dd and 0x2ea | I |
| 0x700028bd04 | guards f_70000a7360 then calls f_70002396c8 with 0xa5ec | I |
| 0x700028bf70 | requests clip 0xc36a at lines 0x2c3 and 0x2c4 | I |
| 0x700028bfb8 | tails f_7001486408(1,0) when child +0x58 and +0x170 exist | I |
| 0x700028c024 | reads +0x58 and +0x280 then tails f_700148364c | I |
| 0x700028c070 | indexes float table +0x478 by +0x4c, adds 0.04 and halves | I |
| 0x700028c0a0 | returns the float constant 0.0399 | I |
| 0x700028c0b0 | returns float at table +0x478 indexed by +0x4c | I |
| 0x700028c0c8 | tests argument against 3..5 and +0x118+0x10, tails f_70013f2478 | I |
| 0x700028c10c | calls f_70013f2478 with 0x3c, copying x2 into x3..x6 | I |
| 0x700028c140 | runs a reaction sequence when a float is non-negative | I |
| 0x700028c354 | loops while a float pair stays below 2, tests byte at +0x78+0xc | I |
| 0x700028c3d0 | returns whether the 16-bit field at +0x38+0x6 is non-zero | I |
| 0x700028c3e8 | requests clips 0xc366 then 0xc369 via f_700143bf3c | I |
| 0x700028c49c | same shape as f_700028c3e8: clips 0xc366 then 0xc369 | I |
| 0x700028c550 | queries clip 0xc368 with f_700143bf44 and returns its result | I |
| 0x700028c618 | requests clip 0xc368 at line 0x2e2 via tail f_700143bf3c | I |
| 0x700028c62c | checks +0x170 == 0x10 then requests clip 0xc36e at 0x2de | I |
| 0x700028c6bc | requests clip 0xc36e at line 0x2d0 | I |
| 0x700028c6d0 | requests clip 0xc36b at lines 0x2cb and 0x2ce | I |
| 0x700028c734 | requests clip 0xc36d at lines 0x2e3 and 0x2e6 | I |
| 0x700028c784 | returns 0 unless clip 0xc36d is active, then calls f_70016703f0 | I |

</details>
