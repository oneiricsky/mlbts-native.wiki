_This page is generated from `work/map/index/` (and `work/map/saves/schema.json` for Save schema) by `tools/map_functions_doc.py`, built from the game's own code and saves with `tools/map_roles.py` and `tools/save_schema.py`. Edit the tool, not this page._

Region A holds 15,237 functions from `0x7000000000` to `0x70005fffff`. 2,698 carry their own evidence: 32 are named by a symbol or an import, and the rest quote a string, a file name or a library. The other 12,539 are known only by their shape or their callers; they are counted at the foot of this page and per 256 KB window on [Function census](Function-census).

## Named and string-bearing functions

2,698 functions, in address order, folded in 256 KB bands. Open the band you need.

<details>
<summary>0x7000000000 – 0x700003ffff · 214 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| 0x7000000010 | 0x160 | 0 | _init | exported symbol |
| 0x7000000170 | 0x60 | 0 | _fini | exported symbol |
| 0x7000000320 | 0x10 | 0 | nndetailRoGetRoDataStart | exported symbol |
| 0x7000000330 | 0x10 | 0 | nndetailRoGetRoDataEnd | exported symbol |
| 0x7000000340 | 0x10 | 1 | __nnDetailNintendoSdkRuntimeObjectFile | exported symbol |
| 0x7000000880 | 0x70 | 0 | nnMain | exported symbol |
| 0x70000008f0 | 0x18c | 0 | uses "ATT_SCREEN: Frontend menu. " | string in the body |
| 0x7000000b5c | 0xc | 0 | uses "Front End" | string in the body |
| 0x7000000bcc | 0x344 | 0 | uses "Low Mem Data Block Size %i kb " | string in the body |
| 0x7000000f10 | 0x84 | 443 | formats a message into a buffer with vsnprintf, returns its status | body read (batch salvage) |
| 0x70000010d4 | 0xc | 0 | uses "HRDerby" | string in the body |
| 0x70000010f0 | 0x50 | 1 | uses "ONLINE" | string in the body |
| 0x70000011d0 | 0x1ac | 0 | uses "OnlineQueryView" | string in the body |
| 0x7000001490 | 0x180 | 1 | uses "$(PLATFORM)/LoadingScreenBackgrounds/LoadingScreens" | string in the body |
| 0x7000001610 | 0x100 | 1 | increments a counter at +0x10, builds a LoadingScreenBackgrounds path | body read (batch salvage) |
| 0x7000001710 | 0x310 | 1 | uses "$(PLATFORM)/LoadingScreenBackgrounds/LoadingScreens" | string in the body |
| 0x7000001bc8 | 0x124 | 1 | uses "LoadScreenSystem" | string in the body |
| 0x7000001da8 | 0x350 | 1 | uses "<empty>" | string in the body |
| 0x70000022dc | 0x1b4 | 1 | waits on the GraphicsContext at +0xd90 then calls f_70000027fc | body read (batch salvage) |
| 0x70000027fc | 0x17c | 1 | renders ElementRendererBG from the object at +0xd98 | body read (batch salvage) |
| 0x7000002a88 | 0xbc | 38 | asserts the GraphicsContext at +0xd90 then calls f_70011d78c0 | body read (batch salvage) |
| 0x7000002e58 | 0x78 | 1 | allocates a 0xa20 block, zeroes it, logs the Built banner | body read (batch salvage) |
| 0x7000002f70 | 0x5c | 2 | lazily initialises the object at +0x28 under __cxa_guard | body read (batch salvage) |
| 0x700000309c | 0x1dc | 0 | uses "Frontend\Stats\GameDataBins\gamedata_%s_at_%s.bin" | string in the body |
| 0x7000003378 | 0xd8 | 0 | uses "Before ScreenFlip Init" | string in the body |
| 0x7000003450 | 0x1e8 | 0 | uses "UI/Movies/intro/SonyStudio_INTRO.BIK" | string in the body |
| 0x70000036f8 | 0x72c | 1 | uses "loadscreen wait %d " | string in the body |
| 0x7000004170 | 0x430 | 0 | uses "Load ConfigFlags" | string in the body |
| 0x70000049e0 | 0xf4 | 0 | one-time static initialisation guarded by __cxa_guard_acquire | body read (batch salvage) |
| 0x7000004c78 | 0xc | 0 | uses "Game" | string in the body |
| 0x70000056d0 | 0xc0 | 1 | destructor: releases +0xd00/+0xd08 and the RenderUITask | body read (batch salvage) |
| 0x7000005790 | 0x310 | 1 | uses "RenderUITask" | string in the body |
| 0x7000005c20 | 0x450 | 2 | uses "##################    ENTERING    ##################" | string in the body |
| 0x7000006070 | 0x550 | 2 | uses "RenderCamera2" | string in the body |
| 0x70000065c0 | 0x178 | 1 | uses "FALSE" | string in the body |
| 0x7000006738 | 0x48c | 1 | uses "phbunt" | string in the body |
| 0x7000006d28 | 0x3c8 | 1 | SCREAM audio code | strings name the library |
| 0x7000007114 | 0x41c | 2 | uses "##################    EXITING     ##################" | string in the body |
| 0x7000007530 | 0xb0 | 2 | frontend-menu screen: virtual call then f_70005c49a0 on +0x1c0 | body read (batch salvage) |
| 0x7000007954 | 0x100 | 2 | uses "Full load time %3.2f" | string in the body |
| 0x7000007b10 | 0x44 | 2 | runs the FRONTEND task f_7000007b54 after f_70005398c0 | body read (batch salvage) |
| 0x7000007b54 | 0x374 | 1 | uses "FRONTEND" | string in the body |
| 0x7000007ed0 | 0x2a98 | 6 | uses "Render_BeforePlayers" | string in the body |
| 0x700000a9a0 | 0x358 | 1 | uses "phdither" | string in the body |
| 0x700000ad84 | 0x68 | 1 | signals the condition variable at +0x58b8 | body read (batch salvage) |
| 0x700000adec | 0x68 | 1 | signals the same +0x58b8 condition under the lock | body read (batch salvage) |
| 0x700000ae54 | 0x68 | 1 | third copy: signals the condition at +0x58b8 | body read (batch salvage) |
| 0x700000af50 | 0x1f0 | 1 | uses "PerFrameSetup" | string in the body |
| 0x700000b3c8 | 0x160 | 11 | loads a PS4Wear masterfile path, reads +0x328 | body read (batch salvage) |
| 0x700000b528 | 0x1c4 | 1 | runs Method_PreRender (f_70006073f0) then f_7000600fbc | body read (batch salvage) |
| 0x700000b770 | 0x230 | 1 | uses "MainSystem::HandleArgs() - argv[i] == nullptr" | string in the body |
| 0x700000bd50 | 0x29c | 1 | renders the player list: calls f_700174a8f0 PlayerManager:RenderPlayers | body read (batch salvage) |
| 0x700000bfec | 0x1c0 | 1 | renders players then lighting: calls f_70012d5bd0 and f_70011a0560 | body read (batch salvage) |
| 0x700000c360 | 0x7d8 | 0 | waits then broadcasts the condition, using g_currentGraphicsPool | body read (batch salvage) |
| 0x700000cb38 | 0x2b8 | 1 | uses "RenderUI" | string in the body |
| 0x700000d008 | 0x1c4 | 2 | runs Method_Render (f_70006072d0) then f_7000600fbc | body read (batch salvage) |
| 0x700000d1ec | 0x110 | 1 | locks the mutex at +0xe20 for the current thread | body read (batch salvage) |
| 0x700000d2fc | 0xf8 | 0 | tries to lock the mutex at +0xe20 with f_7000573c44 | body read (batch salvage) |
| 0x700000d5a0 | 0xc | 0 | uses "MAIN" | string in the body |
| 0x700000e4c8 | 0x174 | 5 | grows a buffer: MemAlign then memmove, throws basic_string | body read (batch salvage) |
| 0x700000e63c | 0x14 | 10 | uses "basic_string" | string in the body |
| 0x700000e650 | 0x18 | 592 | uses "length_error was thrown in -fno-exceptions mode with message "%s"" | string in the body |
| 0x700000ebb0 | 0x254 | 5 | writes command_buffer_%d.bin, calls f_70005adc60 | body read (batch salvage) |
| 0x700000eef8 | 0x70 | 1 | allocates a 0x10-byte swkbd inline-keyboard holder | body read (batch salvage) |
| 0x700000ef68 | 0x4c | 1 | destructor: frees the keyboard copy at +0x368 | body read (batch salvage) |
| 0x700000f020 | 0x414 | 0 | uses "ate enough stream handlers. " | string in the body |
| 0x700000f6d0 | 0xe0 | 0 | converts characters with wctob after memset | body read (batch salvage) |
| 0x700000f7b0 | 0xe0 | 0 | second wctob conversion loop over the keyboard text | body read (batch salvage) |
| 0x700000f890 | 0x17c | 0 | keyboard text update: wctob loop then f_70008ad698 | body read (batch salvage) |
| 0x700000faa0 | 0xc0 | 1 | loads the Com Player through f_700175e190 from +0xe90 | body read (batch salvage) |
| 0x700000ff30 | 0x1c8 | 0 | uses "ScriptAnimTexture" | string in the body |
| 0x7000010180 | 0x10 | 0 | uses "Training" | string in the body |
| 0x7000011390 | 0x1f0 | 1 | reads a POSITION buffer into the vector via f_7000011840 | body read (batch salvage) |
| 0x7000011658 | 0x14 | 24 | uses "vector" | string in the body |
| 0x7000011820 | 0x20 | 4 | uses "vector" | string in the body |
| 0x70000119f0 | 0x128 | 5 | vector rebuild: allocates, memsets, can throw bad_array_new_length | body read (batch salvage) |
| 0x7000011b18 | 0x18 | 37 | uses "vector" | string in the body |
| 0x7000011b30 | 0x20 | 696 | uses "bad_array_new_length was thrown in -fno-exceptions mode" | string in the body |
| 0x7000011d00 | 0x14 | 7 | uses "vector" | string in the body |
| 0x7000011d14 | 0x1c | 4 | uses "vector" | string in the body |
| 0x7000011d30 | 0x18 | 48 | uses "out_of_range was thrown in -fno-exceptions mode with message "%s"" | string in the body |
| 0x7000011eb8 | 0x18 | 8 | uses "vector" | string in the body |
| 0x70000124b8 | 0x14 | 2 | uses "vector" | string in the body |
| 0x70000124cc | 0x14 | 11 | uses "vector" | string in the body |
| 0x7000012630 | 0x14 | 313 | uses "bad_function_call was thrown in -fno-exceptions mode" | string in the body |
| 0x7000012788 | 0x14 | 3 | uses "vector" | string in the body |
| 0x70000131e8 | 0x14 | 2 | uses "vector" | string in the body |
| 0x700001331c | 0x11c | 61 | nlohmann JSON code | strings name the library |
| 0x7000013438 | 0xc8 | 78 | nlohmann JSON code | strings name the library |
| 0x7000013500 | 0x14 | 18 | uses "vector" | string in the body |
| 0x7000013600 | 0x188 | 1 | JSON object lookup: memcmp key then f_7000013788 | body read (batch salvage) |
| 0x7000013788 | 0xdc | 10 | nlohmann JSON code | strings name the library |
| 0x7000013864 | 0xdc | 6 | nlohmann JSON code | strings name the library |
| 0x7000013940 | 0x20 | 203 | uses "basic_string" | string in the body |
| 0x7000013960 | 0x740 | 1 | nlohmann JSON code | strings name the library |
| 0x70000140a0 | 0xe8 | 1 | JSON array copy: new, f_7000014188, f_7000013438 | body read (batch salvage) |
| 0x7000014188 | 0x118 | 18 | nlohmann JSON code | strings name the library |
| 0x70000142a0 | 0x12c | 9 | JSON value assign: allocates and copies with f_7000013438 | body read (batch salvage) |
| 0x7000014430 | 0x160 | 4 | parses a .dds container, uses BC1_UNORM_NO_ALPHA | body read (batch salvage) |
| 0x7000015af8 | 0xa8 | 1 | uses ".dds" | string in the body |
| 0x7000015ba0 | 0x53c | 1 | uses ".dds" | string in the body |
| 0x70000160dc | 0x8c | 1 | destroys a std::iostream: basic_iostream plus basic_ios | body read (batch salvage) |
| 0x7000016168 | 0x84 | 0 | destroys a std::ostream (basic_ostream plus basic_ios) | body read (batch salvage) |
| 0x70000161ec | 0x54 | 0 | destroys a std::ifstream (basic_filebuf plus basic_istream) | body read (batch salvage) |
| 0x7000016240 | 0x8c | 0 | iostream destructor variant testing the byte at +0x48 | body read (batch salvage) |
| 0x70000162cc | 0x94 | 0 | virtual-base iostream destructor, adjusts this by -0x18 | body read (batch salvage) |
| 0x7000016360 | 0x94 | 0 | iostream destructor then frees the object | body read (batch salvage) |
| 0x70000163f4 | 0x94 | 0 | iostream destructor (+0x48 test) then frees | body read (batch salvage) |
| 0x7000016488 | 0x9c | 0 | virtual-base iostream destructor then frees | body read (batch salvage) |
| 0x7000016524 | 0x40 | 0 | destroys a std::streambuf, testing the byte at +0x40 | body read (batch salvage) |
| 0x7000016564 | 0x48 | 0 | streambuf destructor variant with the +0x40 guard | body read (batch salvage) |
| 0x70000165ac | 0x118 | 0 | std::__1::basic_stringbuf | exported symbol |
| 0x70000166d8 | 0x50 | 0 | std::__1::basic_stringbuf | exported symbol |
| 0x7000016728 | 0x6c | 0 | std::__1::basic_stringbuf | exported symbol |
| 0x7000016794 | 0x1a0 | 0 | std::__1::basic_stringbuf | exported symbol |
| 0x7000016934 | 0x8c | 0 | virtual-base ostream destructor (table at +0x4f0) | body read (batch salvage) |
| 0x70000169c0 | 0x8c | 0 | ostream destructor then frees the object | body read (batch salvage) |
| 0x7000016a4c | 0x94 | 0 | virtual-base ostream destructor then frees | body read (batch salvage) |
| 0x7000016ae0 | 0x60 | 0 | ifstream destructor using the static at +0xc40 | body read (batch salvage) |
| 0x7000016b40 | 0x5c | 0 | ifstream destructor then frees the object | body read (batch salvage) |
| 0x7000016b9c | 0x68 | 0 | ifstream destructor (static +0xc40) then frees | body read (batch salvage) |
| 0x7000016c04 | 0x8c | 10 | std::__1::basic_filebuf | exported symbol |
| 0x7000016c90 | 0x24 | 0 | std::__1::basic_filebuf | exported symbol |
| 0x7000016cb4 | 0x100 | 0 | std::__1::basic_filebuf | exported symbol |
| 0x7000016db4 | 0x118 | 0 | std::__1::basic_filebuf | exported symbol |
| 0x7000016ecc | 0xcc | 0 | std::__1::basic_filebuf | exported symbol |
| 0x7000016f98 | 0x88 | 1 | std::__1::basic_filebuf | exported symbol |
| 0x7000017020 | 0x218 | 1 | std::__1::basic_filebuf | exported symbol |
| 0x7000017238 | 0x288 | 1 | std::__1::basic_filebuf | exported symbol |
| 0x70000174c0 | 0x60 | 1 | std::__1::basic_filebuf | exported symbol |
| 0x7000017520 | 0x240 | 0 | std::__1::basic_filebuf | exported symbol |
| 0x7000017760 | 0x20 | 4 | uses "bad_cast was thrown in -fno-exceptions mode" | string in the body |
| 0x7000017780 | 0x110 | 31 | sets up stream state: locale plus ios_base, f_7000017890 | body read (batch salvage) |
| 0x70000179f0 | 0x204 | 22 | std::__1::basic_stringbuf | exported symbol |
| 0x7000017bf4 | 0xdc | 2 | std::__1::basic_filebuf | exported symbol |
| 0x7000017cd0 | 0x20 | 18 | uses "basic_string" | string in the body |
| 0x7000017cf0 | 0x30c | 1 | ASTC codec code | strings name the library |
| 0x7000018200 | 0x9c | 3 | decodes: f_7000018dc0 then the ASTC decoder f_7000017cf0 | body read (batch salvage) |
| 0x700001829c | 0x14 | 2 | uses "vector" | string in the body |
| 0x70000182b0 | 0x20 | 35 | uses "vector" | string in the body |
| 0x70000182d0 | 0x970 | 1 | ASTC codec code | strings name the library |
| 0x7000018c40 | 0x128 | 2 | ASTC helper: allocates, clears, then f_7000018d68 | body read (batch salvage) |
| 0x7000018d68 | 0x58 | 2 | ASTC codec code | strings name the library |
| 0x7000018f6c | 0x14 | 7 | uses "vector" | string in the body |
| 0x7000018f80 | 0x46c | 6 | ASTC codec code | strings name the library |
| 0x70000193ec | 0xdc | 5 | ASTC codec code | strings name the library |
| 0x70000194c8 | 0xd8 | 2 | ASTC codec code | strings name the library |
| 0x70000195a0 | 0x620 | 1 | ASTC codec code | strings name the library |
| 0x7000019e40 | 0xa0 | 0 | sorts with __1::__sort and resets the pairs at +0xf80 | body read (batch salvage) |
| 0x7000019ee0 | 0x720 | 1 | ASTC codec code | strings name the library |
| 0x700001a600 | 0x220 | 1 | block parse: calls f_7000018f80 and f_70000193ec | body read (batch salvage) |
| 0x700001a820 | 0x1d0 | 1 | ASTC codec code | strings name the library |
| 0x700001ae48 | 0x18 | 1 | uses "vector" | string in the body |
| 0x700001ae60 | 0x2a0 | 1 | ASTC codec code | strings name the library |
| 0x700001b100 | 0x3a8 | 1 | ASTC codec code | strings name the library |
| 0x700001b610 | 0x470 | 2 | ASTC codec code | strings name the library |
| 0x700001ba80 | 0x264 | 1 | block header parse: f_700001ca18 then f_700001a820 | body read (batch salvage) |
| 0x700001be28 | 0x18 | 4 | uses "vector" | string in the body |
| 0x700001be40 | 0x458 | 1 | ASTC codec code | strings name the library |
| 0x700001c2ac | 0x424 | 16 | uses "Both four partitions and dual plane specified" | string in the body |
| 0x700001c6d0 | 0x2ac | 4 | uses "Too many bits required for weight grid" | string in the body |
| 0x700001c97c | 0x9c | 10 | constructs a std::string from a C string | body read (batch salvage) |
| 0x700001ca18 | 0xb0 | 4 | block decode: f_700001c2ac then checks the result bytes | body read (batch salvage) |
| 0x700001cdb0 | 0xe4 | 5 | checks the weight-grid bit budget via f_700001c6d0 | body read (batch salvage) |
| 0x700001cfdc | 0x1c0 | 1 | ASTC codec code | strings name the library |
| 0x700001d530 | 0x1cc | 2 | ASTC codec code | strings name the library |
| 0x700001da90 | 0x2b0 | 3 | ASTC codec code | strings name the library |
| 0x700001dd40 | 0x5a0 | 2 | ASTC codec code | strings name the library |
| 0x700001e2e0 | 0xf0 | 1 | ASTC codec code | strings name the library |
| 0x700001e3d0 | 0x460 | 1 | ASTC codec code | strings name the library |
| 0x700001e830 | 0x120 | 1 | ASTC codec code | strings name the library |
| 0x700001e950 | 0x680 | 1 | ASTC codec code | strings name the library |
| 0x700001efd0 | 0x4e0 | 1 | ASTC codec code | strings name the library |
| 0x700001f4b0 | 0x380 | 1 | ASTC codec code | strings name the library |
| 0x700001fa80 | 0x1ac | 4 | ASTC codec code | strings name the library |
| 0x700001fc2c | 0x24 | 1 | shared_ptr destructor: __shared_weak_count then frees | body read (batch salvage) |
| 0x700001fca4 | 0x24 | 0 | shared_ptr destructor: __shared_weak_count then frees | body read (batch salvage) |
| 0x700001fd1c | 0x24 | 0 | shared_ptr destructor: __shared_weak_count then frees | body read (batch salvage) |
| 0x700001fda0 | 0x4e0 | 1 | ASTC codec code | strings name the library |
| 0x7000020280 | 0x570 | 1 | ASTC codec code | strings name the library |
| 0x70000207f0 | 0x320 | 1 | ASTC codec code | strings name the library |
| 0x7000020b10 | 0x24 | 1 | shared_ptr destructor: __shared_weak_count then frees | body read (batch salvage) |
| 0x7000020b88 | 0x24 | 0 | shared_ptr destructor: __shared_weak_count then frees | body read (batch salvage) |
| 0x7000020c00 | 0x24 | 0 | shared_ptr destructor: __shared_weak_count then frees | body read (batch salvage) |
| 0x7000020c80 | 0x420 | 1 | ASTC codec code | strings name the library |
| 0x70000217e0 | 0x890 | 1 | uses "denom == 3 // denom == 7 // denom == 15" | string in the body |
| 0x7000024330 | 0x2b0 | 2 | decodes a block by partition count, asserting denom 3/7/15 | body read (batch salvage) |
| 0x7000029ce8 | 0x18 | 1 | uses "vector" | string in the body |
| 0x7000029e80 | 0x20 | 1 | uses "vector" | string in the body |
| 0x700002a0d0 | 0x14 | 1 | uses "vector" | string in the body |
| 0x700002a49c | 0x14 | 2 | uses "vector" | string in the body |
| 0x700002a4f0 | 0x6b0 | 1 | msdfgen: builds an arc table using sin and doubles | body read (batch salvage) |
| 0x700002da10 | 0x100 | 4 | computes a distance with sqrt and double math | body read (batch salvage) |
| 0x700002db10 | 0x390 | 1 | arc evaluation using acos, cos, pow and sqrt | body read (batch salvage) |
| 0x7000032988 | 0x18 | 4 | uses "vector" | string in the body |
| 0x7000034b4c | 0x14 | 3 | uses "vector" | string in the body |
| 0x7000035144 | 0x1c | 1 | uses "vector" | string in the body |
| 0x7000035380 | 0xf0 | 3 | decoder cleanup: frees +0x610 and the temp buffers | body read (batch salvage) |
| 0x7000035470 | 0x2c0 | 2 | image decode output copy: allocates, memcpy, frees state | body read (batch salvage) |
| 0x7000035780 | 0x1a0 | 1 | uses "11 4 22 44 44 22 444444 4444 4 444 444 444 444" | string in the body |
| 0x7000035970 | 0x680 | 1 | uses "111 221 2222 11" | string in the body |
| 0x7000036040 | 0x6f0 | 1 | uses "r_input.cpp" | string in the body |
| 0x7000036730 | 0x1150 | 2 | stb_image code | strings name the library |
| 0x7000037880 | 0x9d0 | 1 | stb_image code | strings name the library |
| 0x7000038680 | 0x60 | 2 | loads an image with stb_image then converts it | body read (batch salvage) |
| 0x7000039a70 | 0x390 | 2 | stb_image code | strings name the library |
| 0x7000039e00 | 0x50 | 1 | runs the stb_image decoder over a memory stream | body read (batch salvage) |
| 0x7000039e50 | 0x50 | 1 | image loader entry: f_7000039ea0 with unknown image type | body read (batch salvage) |
| 0x7000039ea0 | 0x520 | 1 | uses "unknown image type" | string in the body |
| 0x700003a3c0 | 0x4a0 | 3 | uses "#?RADIANCE " | string in the body |
| 0x700003a860 | 0xe0 | 1 | PNG row handling: allocates rows at +0x610 | body read (batch salvage) |
| 0x700003a940 | 0x1210 | 2 | SCREAM audio code | strings name the library |
| 0x700003be00 | 0x140 | 1 | uses "can't fopen" | string in the body |
| 0x700003bf40 | 0x600 | 2 | uses "unknown image type" | string in the body |

</details>
<details>
<summary>0x7000040000 – 0x700007ffff · 158 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| 0x7000040b50 | 0x1d0 | 2 | stb_image helper: f_7000040d20 then f_7000040e90 | body read (batch salvage) |
| 0x7000040d20 | 0x170 | 2 | stb_image code | strings name the library |
| 0x7000041080 | 0x70 | 1 | uses "111 221 2222 11" | string in the body |
| 0x7000041e90 | 0x30 | 0 | stream read at vtable slot 16 using fread | body read (batch salvage) |
| 0x7000041ec0 | 0x50 | 0 | stream skip at slot 17: fseek, fgetc, ungetc | body read (batch salvage) |
| 0x7000041f10 | 0x50 | 0 | stream end test at slot 18: feof then ferror | body read (batch salvage) |
| 0x7000041f60 | 0x2890 | 1 | uses "unsupported bit depth" | string in the body |
| 0x7000044b90 | 0xe0 | 1 | uses "PICT" | string in the body |
| 0x7000044c70 | 0xa50 | 1 | SCREAM audio code | strings name the library |
| 0x70000456c0 | 0x250 | 1 | uses "no SOI" | string in the body |
| 0x7000045910 | 0x24b0 | 1 | uses "bad SOS component count" | string in the body |
| 0x7000047f30 | 0x240 | 1 | uses "too large" | string in the body |
| 0x7000048170 | 0xc10 | 2 | uses "s in last interleave group. Try changing -il option. %s " | string in the body |
| 0x7000048d80 | 0x3e0 | 1 | uses "outofmem" | string in the body |
| 0x70000495f0 | 0xea0 | 1 | stb_image code | strings name the library |
| 0x700004a550 | 0x1980 | 2 | uses "XXXX PNG chunk not known" | string in the body |
| 0x700004bed0 | 0xb40 | 4 | stb_image code | strings name the library |
| 0x700004ca10 | 0xae0 | 1 | stb_image code | strings name the library |
| 0x700004d790 | 0x100 | 1 | stb_image code | strings name the library |
| 0x700004d890 | 0x100 | 1 | stb_image code | strings name the library |
| 0x700004d990 | 0x1c0 | 1 | stb_image code | strings name the library |
| 0x700004db50 | 0x1530 | 2 | stb_image code | strings name the library |
| 0x700004f4e0 | 0x670 | 2 | uses "unknown BMP" | string in the body |
| 0x700004fc00 | 0x60 | 1 | BMP header parse switching on bit depth 0x20/0x10 | body read (batch salvage) |
| 0x700004fc60 | 0xf10 | 1 | SCREAM audio code | strings name the library |
| 0x7000050b70 | 0x610 | 2 | SCREAM audio code | strings name the library |
| 0x7000051760 | 0x250 | 2 | row decode: reads via +0xc0, flags at +0x38 | body read (batch salvage) |
| 0x70000519b0 | 0x330 | 1 | uses "ames in last interleave group. Try changing -il option. %s " | string in the body |
| 0x7000051ce0 | 0x180 | 2 | uses "no SOI" | string in the body |
| 0x7000052400 | 0x1b0 | 3 | JPEG marker scan reading the table at +0x4828 | body read (batch salvage) |
| 0x70000525b0 | 0xe00 | 2 | SCREAM audio code | strings name the library |
| 0x70000533b0 | 0x7c0 | 1 | uses "lid deallocator is being reassigned to a different method. " | string in the body |
| 0x7000053b70 | 0x5b0 | 1 | uses "bad code lengths" | string in the body |
| 0x70000545f0 | 0x2a0 | 1 | uses "bad huffman code" | string in the body |
| 0x7000054ab0 | 0x170 | 2 | stb_image code | strings name the library |
| 0x7000054c20 | 0x560 | 2 | uses "max value > 65535" | string in the body |
| 0x7000055350 | 0x1f0 | 1 | scales samples by the max value fields at +0x38 | body read (batch salvage) |
| 0x70000557c0 | 0x140 | 1 | converts samples to float with ldexpf | body read (batch salvage) |
| 0x7000055900 | 0x500 | 1 | uses "bad codelengths" | string in the body |
| 0x7000056380 | 0x190 | 1 | parses a Radiance HDR header with strtol and strncmp | body read (batch salvage) |
| 0x7000057610 | 0xb8 | 1 | node equality: memcmp of the key at +0x8 | body read (batch salvage) |
| 0x70000576c8 | 0x28 | 1 | constructs a std::string from the stored key | body read (batch salvage) |
| 0x70000576f0 | 0x84 | 1 | string map lookup for the Uniform/Athletic/... style enum | body read (batch salvage) |
| 0x7000057774 | 0x5c | 1 | ofstream destructor using the static at +0x5c0 | body read (batch salvage) |
| 0x70000577d0 | 0x210 | 1 | JSON failure path: frees the value then aborts | body read (batch salvage) |
| 0x70000579e0 | 0x200 | 3 | locale setup: localeconv then allocates 0x28 bytes | body read (batch salvage) |
| 0x7000057be0 | 0xd4 | 8 | nlohmann JSON code | strings name the library |
| 0x7000057cb4 | 0xbc | 2 | initialises an ostream: ios_base plus streambuf at +0x78 | body read (batch salvage) |
| 0x7000057d70 | 0x80 | 1 | ostream cleanup: ios_base and locale then frees | body read (batch salvage) |
| 0x7000057df0 | 0x2f8 | 4 | nlohmann JSON code | strings name the library |
| 0x70000580e8 | 0x14 | 23 | uses "vector" | string in the body |
| 0x7000058430 | 0x2b0 | 1 | EXR metadata copy: allocates, memcpy, then f_70000580e8 | body read (batch salvage) |
| 0x70000586e0 | 0x60 | 1 | ofstream destructor using the static at +0x8 | body read (batch salvage) |
| 0x7000058740 | 0x5c | 0 | ofstream destructor then frees the object | body read (batch salvage) |
| 0x700005879c | 0x68 | 0 | ofstream destructor (static +0x8) then frees | body read (batch salvage) |
| 0x7000058860 | 0x1e0 | 2 | JSON object find: memcmp keys then f_7000013788 | body read (batch salvage) |
| 0x7000058a40 | 0x140 | 1 | builds a key string and vector for a lookup | body read (batch salvage) |
| 0x7000058b80 | 0x1fc | 6 | JSON insert: allocates the node, memmove, frees the old | body read (batch salvage) |
| 0x7000058d7c | 0x14 | 8 | uses "vector" | string in the body |
| 0x7000058ea4 | 0x234 | 4 | uses "parse error" | string in the body |
| 0x70000590d8 | 0x38 | 0 | runtime_error destructor (vtable slot 0) | body read (batch salvage) |
| 0x7000059218 | 0x18 | 7 | uses "vector" | string in the body |
| 0x7000059460 | 0x2ac | 2 | nlohmann JSON code | strings name the library |
| 0x700005970c | 0x1f4 | 2 | JSON array append via f_7000058860 | body read (batch salvage) |
| 0x7000059b3c | 0x144 | 2 | nlohmann JSON code | strings name the library |
| 0x7000059c80 | 0x118 | 3 | uses "out_of_range" | string in the body |
| 0x7000059d98 | 0x23c | 2 | nlohmann JSON code | strings name the library |
| 0x7000059fd4 | 0x14 | 5 | uses "vector" | string in the body |
| 0x7000059fe8 | 0x14c | 3 | uses "[json.exception." | string in the body |
| 0x700005a134 | 0x3c | 0 | runtime_error deleting destructor | body read (batch salvage) |
| 0x700005a178 | 0x3c | 0 | runtime_error deleting destructor (second class) | body read (batch salvage) |
| 0x700005a1b4 | 0x23c | 1 | nlohmann JSON code | strings name the library |
| 0x700005a3f0 | 0x23c | 2 | nlohmann JSON code | strings name the library |
| 0x700005a62c | 0x23c | 2 | nlohmann JSON code | strings name the library |
| 0x700005a868 | 0x238 | 2 | nlohmann JSON code | strings name the library |
| 0x700005aaa0 | 0x2dc | 2 | nlohmann JSON code | strings name the library |
| 0x700005ad7c | 0x23c | 2 | nlohmann JSON code | strings name the library |
| 0x700005afb8 | 0x140 | 2 | uses ", column " | string in the body |
| 0x700005b0f8 | 0x48 | 0 | runtime_error deleting destructor (third class) | body read (batch salvage) |
| 0x700005b140 | 0x170 | 1 | JSON variant visit with tag 1, aborts on error | body read (batch salvage) |
| 0x700005b2b0 | 0x170 | 2 | JSON variant visit with tag 2, aborts on error | body read (batch salvage) |
| 0x700005b420 | 0x150 | 2 | nlohmann JSON code | strings name the library |
| 0x700005b570 | 0x12c | 1 | JSON array copy-assign via f_7000014188 and f_7000013438 | body read (batch salvage) |
| 0x700005b69c | 0x154 | 2 | nlohmann JSON code | strings name the library |
| 0x700005b7f0 | 0x128 | 1 | JSON array copy-assign variant | body read (batch salvage) |
| 0x700005b918 | 0x148 | 2 | nlohmann JSON code | strings name the library |
| 0x700005ba60 | 0x128 | 1 | JSON array move-assign variant | body read (batch salvage) |
| 0x700005bb88 | 0x158 | 2 | nlohmann JSON code | strings name the library |
| 0x700005bce0 | 0x120 | 1 | JSON array copy cloning each element with f_7000013788 | body read (batch salvage) |
| 0x700005be00 | 0x150 | 2 | nlohmann JSON code | strings name the library |
| 0x700005bf50 | 0x128 | 1 | JSON array assign that also builds a string key | body read (batch salvage) |
| 0x700005c078 | 0x2a8 | 2 | nlohmann JSON code | strings name the library |
| 0x700005c320 | 0x1e0 | 1 | JSON array resize-assign with memmove | body read (batch salvage) |
| 0x700005c500 | 0x150 | 2 | nlohmann JSON code | strings name the library |
| 0x700005c650 | 0x128 | 1 | JSON array assign variant (element-wise copy) | body read (batch salvage) |
| 0x700005c778 | 0x148 | 2 | JSON document copy: memcpy plus f_70000580e8 | body read (batch salvage) |
| 0x700005c8c0 | 0x14 | 8 | uses "vector" | string in the body |
| 0x700005c8d4 | 0xdc | 5 | nlohmann JSON code | strings name the library |
| 0x700005c9b0 | 0x10ac | 1 | SCREAM audio code | strings name the library |
| 0x700005da5c | 0x14 | 1 | shared_ptr destructor: __shared_weak_count, clears +0x0 | body read (batch salvage) |
| 0x700005dab4 | 0x8 | 0 | virtual thunk calling basic_string helper on member at +0x8 | body read (batch 000) |
| 0x700005dabc | 0x8 | 0 | virtual thunk calling basic_string helper on member at +0x8 | body read (batch 000) |
| 0x700005db1c | 0x80 | 2 | uses "null" | string in the body |
| 0x700005dbf0 | 0x440 | 1 | nlohmann JSON code | strings name the library |
| 0x700005e030 | 0x210 | 1 | nlohmann JSON code | strings name the library |
| 0x700005e240 | 0x180 | 1 | nlohmann JSON code | strings name the library |
| 0x700005e3c0 | 0x200 | 2 | nlohmann JSON code | strings name the library |
| 0x700005e5c0 | 0x350 | 1 | nlohmann JSON code | strings name the library |
| 0x700005e910 | 0x190 | 2 | nlohmann JSON code | strings name the library |
| 0x700005eaa0 | 0x1a0 | 1 | nlohmann JSON code | strings name the library |
| 0x700005ec40 | 0x160 | 1 | nlohmann JSON code | strings name the library |
| 0x700005eda0 | 0x380 | 1 | nlohmann JSON code | strings name the library |
| 0x700005f120 | 0x140 | 1 | nlohmann JSON code | strings name the library |
| 0x70000601b0 | 0x160 | 1 | opens a file at name+0x75 and reads it | body read (batch 000) |
| 0x7000060310 | 0x1d0 | 1 | tinyexr code | strings name the library |
| 0x70000605d0 | 0x2b0 | 1 | uses "Invalid argument for LoadEXRImageFromFile" | string in the body |
| 0x70000609c0 | 0x350 | 3 | tinyexr code | strings name the library |
| 0x7000060d10 | 0xd40 | 1 | uses "screenWindowCenter" | string in the body |
| 0x7000061a50 | 0x6d0 | 1 | uses "(ConvertHeader) tiled bit must be on for `tiledimage` type. " | string in the body |
| 0x7000062120 | 0x930 | 1 | uses "Invalid argument for LoadEXRFromMemory" | string in the body |
| 0x7000062a50 | 0xba0 | 3 | tinyexr code | strings name the library |
| 0x70000635f0 | 0x100 | 2 | reads a whole file with fopen, ftell and fread | body read (batch 000) |
| 0x70000636f0 | 0x2860 | 1 | tinyexr code | strings name the library |
| 0x7000065f50 | 0x380 | 2 | uses "string" | string in the body |
| 0x70000676c0 | 0xa50 | 2 | uses "Invalid/Corrupted data found when decoding pixels. " | string in the body |
| 0x7000068110 | 0x720 | 2 | uses "Unsupported component value : " | string in the body |
| 0x7000068830 | 0x60 | 4 | uses ".hdr" | string in the body |
| 0x7000068890 | 0x230 | 2 | uses ".dds" | string in the body |
| 0x7000068ac0 | 0x230 | 1 | uses ".dds" | string in the body |
| 0x7000068cf0 | 0x7a0 | 3 | libwebp code | strings name the library |
| 0x7000069790 | 0x7c0 | 1 | libwebp code | strings name the library |
| 0x700006b3c0 | 0x450 | 1 | libwebp code | strings name the library |
| 0x700006b810 | 0x370 | 5 | libwebp code | strings name the library |
| 0x700006c07c | 0x14 | 1 | uses "vector" | string in the body |
| 0x700006c874 | 0x1c | 1 | uses "vector" | string in the body |
| 0x700006cd80 | 0x2040 | 1 | uses "ZFP compression is disabled in this build. " | string in the body |
| 0x700006efac | 0x14 | 1 | uses "vector" | string in the body |
| 0x700006efc0 | 0x20 | 15 | uses "vector" | string in the body |
| 0x700006f3c4 | 0x14 | 14 | uses "vector" | string in the body |
| 0x700006f3d8 | 0x14 | 3 | uses "vector" | string in the body |
| 0x700006f3ec | 0x14 | 3 | uses "vector" | string in the body |
| 0x700006f99c | 0x14 | 1 | uses "vector" | string in the body |
| 0x700006fb9c | 0x14 | 2 | uses "vector" | string in the body |
| 0x700006fce0 | 0x430 | 1 | uses "Failed to decode tile data. " | string in the body |
| 0x7000072c78 | 0x14 | 1 | uses "vector" | string in the body |
| 0x7000072c8c | 0x14 | 2 | uses "vector" | string in the body |
| 0x7000072ef8 | 0x14 | 9 | uses "vector" | string in the body |
| 0x7000072f0c | 0x14 | 2 | uses "vector" | string in the body |
| 0x7000072f20 | 0x130 | 4 | uses "ERROR: LoadEXRFromMemory - %s " | string in the body |
| 0x7000073050 | 0x400 | 2 | libwebp code | strings name the library |
| 0x7000073574 | 0x1c | 1 | uses "vector" | string in the body |
| 0x70000736b4 | 0x14 | 2 | uses "vector" | string in the body |
| 0x7000074440 | 0x20 | 2 | uses "vector" | string in the body |
| 0x70000747a0 | 0x14 | 2 | uses "vector" | string in the body |
| 0x70000747b4 | 0x1c | 2 | uses "vector" | string in the body |
| 0x7000074bb4 | 0xac | 1 | uses "eTextureFormat::k" | string in the body |
| 0x7000074c60 | 0x4910 | 26 | uses "BC1_UNORM_NO_ALPHA" | string in the body |
| 0x700007cf00 | 0x32b0 | 5 | uses "!A&,4" | string in the body |

</details>
<details>
<summary>0x7000080000 – 0x70000bffff · 57 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| 0x7000090100 | 0x14 | 1 | uses "vector" | string in the body |
| 0x7000090164 | 0x1c | 1 | uses "vector" | string in the body |
| 0x70000912ac | 0x14 | 4 | uses "vector" | string in the body |
| 0x7000091ee0 | 0x20 | 1 | uses "vector" | string in the body |
| 0x7000092ec8 | 0x18 | 3 | uses "vector" | string in the body |
| 0x7000095390 | 0xf70 | 1 | msdfgen code | strings name the library |
| 0x7000096440 | 0x520 | 1 | msdfgen code | strings name the library |
| 0x7000096960 | 0x8b0 | 1 | SCREAM audio code | strings name the library |
| 0x70000979e0 | 0x14 | 4 | uses "vector" | string in the body |
| 0x70000979f4 | 0x1c | 2 | uses "vector" | string in the body |
| 0x7000097bfc | 0x14 | 1 | uses "vector" | string in the body |
| 0x7000097c10 | 0x14 | 2 | uses "vector" | string in the body |
| 0x7000097c24 | 0x1c | 2 | uses "vector" | string in the body |
| 0x70000982dc | 0x14 | 1 | uses "vector" | string in the body |
| 0x70000982f0 | 0x20 | 2 | uses "vector" | string in the body |
| 0x7000098310 | 0x3e0 | 1 | spawns std::thread workers for the BVH build | body read (batch 000) |
| 0x7000099230 | 0x100 | 1 | uses "thread constructor failed" | string in the body |
| 0x7000099b00 | 0xe0 | 1 | spawns a std::thread worker running f_7000099be0 | body read (batch 000) |
| 0x7000099be0 | 0x20 | 2 | uses "vector" | string in the body |
| 0x7000099c00 | 0x170 | 1 | uses "thread constructor failed" | string in the body |
| 0x7000099d70 | 0x60 | 0 | thread entry point setting thread-local data, runs f_7000099dd0 | body read (batch 000) |
| 0x7000099dd0 | 0x220 | 1 | runs a queued callable under a mutex and condition variable | body read (batch 000) |
| 0x700009d614 | 0x14 | 3 | uses "vector" | string in the body |
| 0x700009d7ac | 0x14 | 1 | uses "vector" | string in the body |
| 0x700009d7c0 | 0x20 | 3 | uses "vector" | string in the body |
| 0x700009db68 | 0x14 | 4 | uses "vector" | string in the body |
| 0x700009db7c | 0x14 | 2 | uses "vector" | string in the body |
| 0x700009dd1c | 0x418 | 1 | uses " non-uniform scale (%f,%f,%f)" | string in the body |
| 0x70000a0008 | 0x18 | 3 | uses "vector" | string in the body |
| 0x70000a0564 | 0x1c | 3 | uses "vector" | string in the body |
| 0x70000a1114 | 0x1c | 1 | uses "vector" | string in the body |
| 0x70000a1618 | 0x14 | 2 | uses "vector" | string in the body |
| 0x70000a162c | 0x14 | 3 | uses "vector" | string in the body |
| 0x70000a183c | 0x14 | 1 | uses "vector" | string in the body |
| 0x70000a1868 | 0x18 | 2 | uses "vector" | string in the body |
| 0x70000a25b0 | 0x1550 | 2 | uses "GetBoundaryEdgeIdxLoops: edge missing during loop traversal" | string in the body |
| 0x70000a3b00 | 0x1730 | 1 | uses "WARNING: mesh contains duplicate triangles" | string in the body |
| 0x70000a56d8 | 0x8d8 | 1 | uses "phpreplayerdepthonly" | string in the body |
| 0x70000a8fe0 | 0x1a0 | 1 | uses "VIRTUAL ASSERT: Weight2Chance() was given weights that summed to 0, co" | string in the body |
| 0x70000aa2e0 | 0x100 | 1 | calls f_7001824c18(0xf,2) then releases the cxa guard | body read (batch 001) |
| 0x70000aabf0 | 0x110 | 15 | lazy init via __cxa_guard_acquire then dispatches vtable +0x160 | body read (batch 001) |
| 0x70000aced0 | 0x7c | 1 | allocates a 0xc190-byte object, constructs members, tails f_7000d820d0 | body read (batch 001) |
| 0x70000acfac | 0x3c | 1 | frees the +0xf18 member then runs the long destructor | body read (batch 001) |
| 0x70000acfe8 | 0x18c8 | 2 | uses "ONLINE FIELDER DECISION" | string in the body |
| 0x70000ae8b0 | 0x8d0 | 2 | uses "ACT_OpponentsBullpen" | string in the body |
| 0x70000afda0 | 0xfa0 | 4 | memsets a 0x96cc-byte region then fills it via f_7000262b68 | body read (batch 001) |
| 0x70000b0d40 | 0x290 | 2 | memsets the +0x26c4 region and clears +0xc0 | body read (batch 001) |
| 0x70000b1dc4 | 0x8c | 1 | allocates a 0x264-byte array at +0x97d8 and constructs it | body read (batch 001) |
| 0x70000b1e50 | 0x14 | 1 | frees the pointer stored at +0x97d8 | body read (batch 001) |
| 0x70000b2a10 | 0x744 | 1 | memsets then walks f_70000b2000 results, tails f_7000d4bcc8 | body read (batch 001) |
| 0x70000b3154 | 0xa94 | 1 | uses "RUNNER touched base" | string in the body |
| 0x70000b938c | 0x74 | 0 | guarded wmemchr: returns 1 when x1==3,x2==2 and value absent | body read (batch 002) |
| 0x70000bd2f8 | 0x34 | 1 | allocates a 0x40-byte object, constructs it, stores at 0x7002b140d8 | body read (batch 002) |
| 0x70000bd32c | 0x2c | 1 | frees the global at 0x7002b140d8 and clears it | body read (batch 002) |
| 0x70000bebe4 | 0x58 | 22 | guarded getter for static 0x7002b14f0, built by f_70000bec3c | body read (batch 002) |
| 0x70000bec3c | 0x64 | 1 | guarded init: static 0x7002b14e0 becomes a self-linked sentinel | body read (batch 002) |
| 0x70000bff54 | 0x418 | 2 | uses "Loco Ring" | string in the body |

</details>
<details>
<summary>0x70000c0000 – 0x70000fffff · 82 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| 0x70000c28f0 | 0x300 | 1 | memsets a work record then calls f_70000c2d48, f_70000c0e10, f_70000c2c14 | body read (batch 002) |
| 0x70000c31c8 | 0x150 | 1 | allocates 0x1f8 bytes, calls f_70000c577c, sets fields, tail f_70005e6830 | body read (batch 002) |
| 0x70000c3318 | 0x74 | 1 | frees and clears global 0x7002b13f10, tail f_70005e69d0 | body read (batch 002) |
| 0x70000c338c | 0x100 | 5 | copies 0x170 bytes, clears +0x1f1, calls f_70000c28f0 | body read (batch 002) |
| 0x70000c544c | 0xd4 | 19 | tests flags at [x0], frees object via tail free | body read (batch r2-000) |
| 0x70000c5790 | 0x3c | 0 | copies 0x170 bytes to result+0x168 after f_70000bb658 | body read (batch r2-000) |
| 0x70000c586c | 0x10 | 1 | destructor: frees pointer at object+0 when non-null | body read (batch r2-000) |
| 0x70000c6f20 | 0x36c | 1 | uses "GRIFFEY REANALYZE PITCH" | string in the body |
| 0x70000c9f94 | 0x42c | 1 | pitcher sanity assert f_70000d5c38, stores float at +0x5c | body read (batch r2-000) |
| 0x70000cc4bc | 0x234 | 1 | zeros a 0x198-byte struct then clears +0x158 | body read (batch r2-000) |
| 0x70000cc6f0 | 0x478 | 1 | AI pitch decision: ccb68, cd1ec, cd570 then choice log | body read (batch r2-000) |
| 0x70000cd1ec | 0x384 | 1 | computes pitchout chance, logs {PITCHING-PITCHOUTCHANCE} | body read (batch r2-000) |
| 0x70000cd760 | 0x1ed4 | 1 | uses "AI Chose #%d (%s) " | string in the body |
| 0x70000d0934 | 0x794 | 1 | Weight2Chance: sinf/cosf maths with assert on bad weights | body read (batch r2-000) |
| 0x70000d29c0 | 0x6ac | 1 | uses "Bma: ChanceEstimate alert." | string in the body |
| 0x70000d4510 | 0x19c | 1 | ASTC codec code | strings name the library |
| 0x70000d46ac | 0x220 | 1 | uses "{PITCHING-PITCHOUTCHANCE} Pitchout Vs Squeeze Chance: %.2f" | string in the body |
| 0x70000d48cc | 0x368 | 1 | pitcher-state check through assert f_70000d5c38 | body read (batch r2-000) |
| 0x70000d4f3c | 0xcfc | 1 | uses "VIRTUAL ASSERT: Weight2Chance() was given weights that summed to 0, co" | string in the body |
| 0x70000d5c38 | 0x424 | 3 | uses "VIRTUAL ASSERT: Minor problem with pitcher logic.  Let bma know." | string in the body |
| 0x70000d605c | 0x3e4 | 1 | pitcher assert path then float maths | body read (batch r2-000) |
| 0x70000d6c3c | 0x1f4 | 6 | logs state with puts and returns a boolean flag | body read (batch r2-000) |
| 0x70000d74c0 | 0x8f0 | 1 | builds and prints a message: memmove then puts | body read (batch r2-000) |
| 0x70000d7db0 | 0xec0 | 1 | uses "Big patience pattern found" | string in the body |
| 0x70000da194 | 0x654 | 0 | uses "working ring" | string in the body |
| 0x70000dc414 | 0x114 | 3 | uses "Hot-Shot" | string in the body |
| 0x70000dc6b0 | 0x508 | 4 | uses "plate_appearance_id" | string in the body |
| 0x70000dd488 | 0x65c | 1 | uses "plate_appearance_id" | string in the body |
| 0x70000df11c | 0xb8 | 0 | uses "Catcher Cutoff" | string in the body |
| 0x70000df280 | 0xb0 | 0 | uses "Corner Cutoff" | string in the body |
| 0x70000e0188 | 0xcd0 | 1 | uses "Button Combo" | string in the body |
| 0x70000e0e58 | 0x184 | 105 | string helper: strlen and memmove, buffer 0x2202 | body read (batch r2-000) |
| 0x70000e1be0 | 0xa4 | 2 | uses "--- DISPATCHING throw cancel - thrower = %s, target = %s, orig base = " | string in the body |
| 0x70000e1d7c | 0x4ec | 1 | allocates 0x20 bytes and initialises sub-object via f_70000c577c | body read (batch r2-000) |
| 0x70000e2868 | 0x44 | 1 | copies 0xa0 bytes then calls f_70000e238c with 0x14 | body read (batch r2-000) |
| 0x70000e3894 | 0x14 | 1119 | uses "basic_string" | string in the body |
| 0x70000e38a8 | 0x14c | 342 | string append: memmove then tail f_70000e39f4 | body read (batch r2-000) |
| 0x70000e39f4 | 0x15c | 148 | string insert: length x8-x1 then tail f_70000e3b50 | body read (batch r2-000) |
| 0x70000e3b50 | 0x124 | 440 | string assign or compare by length then f_70000e3c74 | body read (batch r2-000) |
| 0x70000e3c74 | 0x120 | 4 | string storage release: tagged pointer then operator delete | body read (batch r2-000) |
| 0x70000e3f60 | 0x310 | 0 | virtual slot 11: computes rates, logs OFF IDFF RATE | body read (batch r2-000) |
| 0x70000e6734 | 0x234 | 0 | uses "BulletTime" | string in the body |
| 0x70000e7478 | 0xb6c | 1 | uses "plate_appearance_id" | string in the body |
| 0x70000e8a00 | 0x190 | 125 | compares strings with memcmp then calls f_7000011b50 | body read (batch r2-000) |
| 0x70000e92d0 | 0x5c | 0 | lazy singleton init guarded by __cxa_guard | body read (batch r2-000) |
| 0x70000e9340 | 0x1c00 | 1 | container rebuild: allocates via MemAlign f_700055a820 | body read (batch r2-000) |
| 0x70000eaf40 | 0xe0 | 1 | array growth: count from [x0+0x10] minus [x0], MemAlign | body read (batch r2-000) |
| 0x70000eb020 | 0xd8 | 1 | array growth then tail f_70000eb0f8 | body read (batch r2-000) |
| 0x70000eb0f8 | 0x248 | 2 | pool-backed container construction via f_70000e9340 | body read (batch r2-000) |
| 0x70000eb578 | 0xb8 | 3 | replaces owned pointer at [x0] and frees the old | body read (batch r2-000) |
| 0x70000ebe90 | 0x130 | 2 | clears intervals and logs ClearIntervals through f_70001065e8 | body read (batch r2-000) |
| 0x70000ec930 | 0x60 | 3 | calls f_70001074a0 then logs UpdateClient | body read (batch r2-000) |
| 0x70000ed028 | 0x14 | 1 | uses "vector" | string in the body |
| 0x70000ed158 | 0x14 | 2 | uses "vector" | string in the body |
| 0x70000ed16c | 0x14 | 3 | uses "vector" | string in the body |
| 0x70000ef3d0 | 0xa90 | 1 | uses "able is not initialized." | string in the body |
| 0x70000efe60 | 0x83c | 1 | uses "%s: ValidateInterval skipping pickup catch %d %.3f %.3f " | string in the body |
| 0x70000f0f70 | 0x1c0 | 1 | uses "BounceAnalyzer: Pos %d pClient->NeedsRefresh = %d " | string in the body |
| 0x70000f11d0 | 0x414 | 2 | uses "%s: SelectPickups DeadTime=%.3f StartTime=%.3f " | string in the body |
| 0x70000f4100 | 0x310 | 1 | uses "%s, analyzer = %s, needsAnalysis = %d, hasAnalyzed = %d, needsSort = %" | string in the body |
| 0x70000f4410 | 0x1b0 | 1 | grows list buffer with MemAlign then calls f_70000f45c0 | body read (batch 004) |
| 0x70000f4c50 | 0xf0 | 4 | uses "UpdateClient() %s " | string in the body |
| 0x70000f4d40 | 0x1b0 | 1 | uses "Player %d: Clearing intervals because of Stadium Collision " | string in the body |
| 0x70000f5400 | 0xa0 | 0 | uses "pBest = %d  slow PP untested = %d   using slow PP = %d   slow PP disal" | string in the body |
| 0x70000f5630 | 0x124 | 0 | uses "pBest = %d  slow PP untested = %d   using slow PP = %d   slow PP disal" | string in the body |
| 0x70000f5778 | 0xc0 | 0 | uses "pBest = %d  slow PP untested = %d   using slow PP = %d   slow PP disal" | string in the body |
| 0x70000f585c | 0x130 | 0 | uses "pBest = %d  slow PP untested = %d   using slow PP = %d   slow PP disal" | string in the body |
| 0x70000f5a48 | 0x210 | 0 | uses "pBest = %d  slow PP untested = %d   using slow PP = %d   slow PP disal" | string in the body |
| 0x70000f5e6c | 0x104 | 0 | uses "pBest = %d  slow PP untested = %d   using slow PP = %d   slow PP disal" | string in the body |
| 0x70000f5f94 | 0x1a0 | 0 | uses "pBest = %d  slow PP untested = %d   using slow PP = %d   slow PP disal" | string in the body |
| 0x70000f6158 | 0xc0 | 0 | uses "pBest = %d  slow PP untested = %d   using slow PP = %d   slow PP disal" | string in the body |
| 0x70000f623c | 0xc0 | 0 | uses "pBest = %d  slow PP untested = %d   using slow PP = %d   slow PP disal" | string in the body |
| 0x70000f6320 | 0xf0 | 0 | uses "pBest = %d  slow PP untested = %d   using slow PP = %d   slow PP disal" | string in the body |
| 0x70000f6434 | 0xc0 | 0 | uses "pBest = %d  slow PP untested = %d   using slow PP = %d   slow PP disal" | string in the body |
| 0x70000f6528 | 0x584 | 1 | clears a 0x198-byte block with memset then inits via f_70000f6aac | body read (batch 004) |
| 0x70000f6b20 | 0x14 | 2 | uses "vector" | string in the body |
| 0x70000f7770 | 0x120 | 6 | computes aim angle with atan2f then asinf | body read (batch 004) |
| 0x70000fb30c | 0x574 | 1 | uses "Working ring" | string in the body |
| 0x70000fd5e0 | 0x3dc | 5 | computes catch angle with atan2f, then calls f_700143c0e0 | body read (batch 004) |
| 0x70000fdfa4 | 0x2d8 | 0 | uses "hasIntervals = %d, bCanEval = %d " | string in the body |
| 0x70000fe27c | 0x40 | 0 | uses "pClient->NeedsRefresh = %d, nIntervals = %d " | string in the body |
| 0x70000ff3e0 | 0x2f0 | 1 | allocates and clears a table with MemAlign/memset, fills via f_70000ff6d0 | body read (batch 004) |

</details>
<details>
<summary>0x7000100000 – 0x700013ffff · 68 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| 0x7000100440 | 0x160 | 1 | grows vector by count/3 using MemAlign, frees old via f_7000102d18 | body read (batch 004) |
| 0x70001005a0 | 0xe0 | 3 | reserves vector capacity for x1 elements via MemAlign | body read (batch 004) |
| 0x7000101090 | 0x5bc | 0 | uses "pClient->CanResort = %d, bFirstSort = %d " | string in the body |
| 0x7000101658 | 0xbe8 | 2 | clears and rebuilds intervals, logging via f_70001065e8 | body read (batch 004) |
| 0x7000102a64 | 0x14 | 2 | uses "vector" | string in the body |
| 0x7000102b84 | 0x14 | 8 | uses "vector" | string in the body |
| 0x7000102b98 | 0x14 | 2 | uses "vector" | string in the body |
| 0x7000102d18 | 0x14 | 2 | uses "vector" | string in the body |
| 0x7000102d2c | 0x14 | 7 | uses "vector" | string in the body |
| 0x7000102d40 | 0x18c | 2 | copies vector with MemAlign, deleting old buffer via operator delete | body read (batch 004) |
| 0x7000104340 | 0x140 | 1 | computes atan2f angle between two float pairs | body read (batch 004) |
| 0x7000104990 | 0xb2c | 13 | uses "test change-of-dir" | string in the body |
| 0x70001065e8 | 0xd0 | 15 | uses "ClearIntervals() %s " | string in the body |
| 0x7000108f24 | 0x8c | 10 | builds working-ring animation through f_70001090fc | body read (batch 005) |
| 0x70001090fc | 0xb2c | 1 | uses "Working ring" | string in the body |
| 0x7000109c28 | 0x3a8 | 1 | uses "working" | string in the body |
| 0x7000109fd0 | 0x404 | 1 | uses "working ring" | string in the body |
| 0x700010a5d0 | 0x74 | 1 | operator new[] allocates buffer, clears byte at +0xc08 | body read (batch 005) |
| 0x700010a644 | 0x48 | 1 | frees pointer at +0x318 and clears it | body read (batch 005) |
| 0x700010a780 | 0x150 | 1 | grows vector: MemAlign allocation and copy via f_700010ad04 | body read (batch 005) |
| 0x700010aa00 | 0xe0 | 3 | reserves vector capacity from (end-begin)>>3 elements | body read (batch 005) |
| 0x700010aae0 | 0xe0 | 1 | reserves vector capacity from (end-begin)>>3 elements | body read (batch 005) |
| 0x700010abc0 | 0x130 | 2 | rebuilds vector storage and reinitialises internals via f_700010ad18 | body read (batch 005) |
| 0x700010acf0 | 0x14 | 3 | uses "vector" | string in the body |
| 0x700010ad04 | 0x14 | 3 | uses "vector" | string in the body |
| 0x700010b5c0 | 0x330 | 1 | uses "Selecting flyball intervals for %d " | string in the body |
| 0x700010b8f0 | 0x350 | 1 | virtual reset: clears intervals and memsets analyzer state | body read (batch 005) |
| 0x700010e4c0 | 0x11c | 1 | destroys vector storage through f_7000102d2c | body read (batch 005) |
| 0x700010e5dc | 0xa4 | 2 | frees +0x48 buffer through allocator at +0xf38 | body read (batch 005) |
| 0x700010e680 | 0x108 | 1 | compares two pointers and frees the old buffer | body read (batch 005) |
| 0x700010e7b0 | 0x130 | 2 | grows vector storage: allocates then calls f_700010e8e0 | body read (batch 005) |
| 0x700010ec84 | 0x126c | 1 | uses "Working" | string in the body |
| 0x7000112de0 | 0x168 | 1 | compares two bounds then frees a buffer | body read (batch 005) |
| 0x7000112f4c | 0x34 | 0 | allocates 0x10-byte object with vtable at +0xc40 | body read (batch 005) |
| 0x7000112ffc | 0x34 | 0 | allocates 0x10-byte object, inits via f_70001110b0 | body read (batch 005) |
| 0x70001130e0 | 0x120 | 0 | uses "Selecting intervals for %d " | string in the body |
| 0x70001132f4 | 0x11c | 1 | virtual reset clearing intervals then calls f_7000113410 | body read (batch 005) |
| 0x70001164d4 | 0x34 | 0 | allocates 0x10-byte object with vtable at +0xd60 | body read (batch 005) |
| 0x7000116ce0 | 0x1c0 | 1 | builds vector of pose samples using f_7000116620 | body read (batch 005) |
| 0x7000117010 | 0x6f0 | 0 | uses "moving working ring" | string in the body |
| 0x7000117700 | 0x15d4 | 1 | uses "Rejecting interval: %d [%.2f-%.2f] " | string in the body |
| 0x7000118cd4 | 0x160 | 1 | frees +0xf0 buffer through allocator at +0xf38 | body read (batch 005) |
| 0x7000118e34 | 0x18 | 0 | tails f_700010b5c0 selecting intervals when +0x40 is 0x18/0xb | body read (batch 005) |
| 0x700011a220 | 0x1d4 | 1 | computes angle with asinf then converts via f_70013f1200 | body read (batch 005) |
| 0x700011af00 | 0x304 | 1 | uses "Working" | string in the body |
| 0x700011be50 | 0x630 | 2 | computes sinusoidal path via sinf when flag byte set | body read (batch 005) |
| 0x700011c904 | 0x1a1c | 1 | uses "prepitch clap idle" | string in the body |
| 0x700011e5fc | 0xa0 | 1 | virtual reset: clears +0x1c0 and memsets state | body read (batch 005) |
| 0x700011eae8 | 0x34 | 0 | allocates 0x10-byte object with vtable at +0xf18 | body read (batch 005) |
| 0x7000121c30 | 0x52c | 1 | computes heading with atan2f and calls f_7000122ec0 | body read (batch 005) |
| 0x700012215c | 0x8ec | 1 | combines target by fma and heading via atan2f | body read (batch 005) |
| 0x7000123670 | 0x88 | 1 | sets vtable +0xc90 and frees +0x208 buffer | body read (batch 005) |
| 0x70001236f8 | 0x3a0 | 2 | computes angle with asinf from +0x10 data | body read (batch 005) |
| 0x70001249b0 | 0x4e0 | 1 | sorts candidate catch points with qsort then evaluates | body read (batch 005) |
| 0x7000127860 | 0x3a0 | 1 | hash-table insert using __next_prime and bucket allocation | body read (batch 005) |
| 0x7000127c00 | 0x2a0 | 1 | allocates and initialises a hash bucket list | body read (batch 005) |
| 0x7000127fe0 | 0x504 | 1 | runs the turn-to-catch end transition with atan2f heading | body read (batch 005) |
| 0x70001284e4 | 0x408 | 1 | uses "turn-to-catch end trans" | string in the body |
| 0x7000128a00 | 0x300 | 1 | checks change of direction via f_7000104990 | body read (batch 005) |
| 0x7000128d00 | 0x140 | 1 | dispatches to Working ring handler f_7000128e40 | body read (batch 005) |
| 0x7000128e40 | 0x8b0 | 1 | uses "Working ring" | string in the body |
| 0x700012b328 | 0x12dc | 1 | uses "Working ring" | string in the body |
| 0x700012d020 | 0x220 | 66 | lazily initialises an allocator under a thread guard, sleeping on contention | body read (batch 006) |
| 0x700012d240 | 0x6d0 | 1 | uses "run distance cache ring" | string in the body |
| 0x700012dc3c | 0x420 | 1 | updates the run-distance cache ring; reads +0x10, six helpers | body read (batch 006) |
| 0x7000136018 | 0xa08 | 1 | change-of-direction test step calling f_7000104990 and five helpers | body read (batch 006) |
| 0x700013742c | 0x6d8 | 0 | uses "Working ring" | string in the body |
| 0x700013d280 | 0x130 | 2 | vector-like container operation using MemAlign allocator, 64-bit compares | body read (batch 006) |

</details>
<details>
<summary>0x7000140000 – 0x700017ffff · 15 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| 0x70001525a4 | 0x5a0 | 1 | pitch-count tracking step; caller logs PitchesThisAB | body read (batch 006) |
| 0x70001549c8 | 0x2d4 | 1 | windup start handling calling f_7000154c9c and five helpers | body read (batch 006) |
| 0x7000155ad0 | 0x144 | 3 | lazy static initialisation guarded by __cxa_guard_acquire | body read (batch 006) |
| 0x7000155c14 | 0x124 | 3 | guarded static init then tail-calls f_7000155434 | body read (batch 006) |
| 0x7000155f4c | 0x174 | 2 | guarded static init then tail-calls f_70001560c0 | body read (batch 006) |
| 0x7000158650 | 0xda4 | 2 | online fielder decision; loads +0x1730 through +0xa60 | body read (batch 006) |
| 0x700015d400 | 0x6bc | 1 | uses "User cutoff ring" | string in the body |
| 0x700016bdf0 | 0x2a0 | 0 | uses "BatterHitPredictionInfo" | string in the body |
| 0x700016c460 | 0x14 | 1 | uses "vector" | string in the body |
| 0x7000172590 | 0xc38 | 19 | uses "Working Ring" | string in the body |
| 0x70001731c8 | 0x1908 | 1 | uses "run-to-stand" | string in the body |
| 0x70001754dc | 0x520 | 1 | uses "canceled catch ring" | string in the body |
| 0x7000175b0c | 0x698 | 2 | uses "Loco Ring" | string in the body |
| 0x7000178ca0 | 0x2e4 | 9 | uses "Working ring" | string in the body |
| 0x700017c9d0 | 0x7bc | 4 | uses "Canned deflection" | string in the body |

</details>
<details>
<summary>0x7000180000 – 0x70001bffff · 50 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| 0x70001810cc | 0x574 | 5 | uses "Throw Ring" | string in the body |
| 0x7000188a40 | 0xc8 | 3 | validates throw-ring argument then calls f_700025a7c0 | body read (batch 008) |
| 0x700018b2b8 | 0x260 | 1 | uses "Emotion pitcher back up" | string in the body |
| 0x700018b518 | 0x20c | 1 | uses "Emotion pitcher start to dugout" | string in the body |
| 0x700018c160 | 0x8cc | 5 | uses "stopped moving loc" | string in the body |
| 0x700018cee4 | 0x2490 | 5 | uses "Working ring" | string in the body |
| 0x700018f510 | 0xd00 | 5 | uses "Working ring" | string in the body |
| 0x7000194b74 | 0x1bac | 2 | uses "working ring" | string in the body |
| 0x7000196758 | 0x98 | 1 | copies a buffer with memcpy between f_70005e8834 calls | body read (batch 008) |
| 0x7000196f78 | 0x250 | 1 | loco ring update calling f_7000265380 and f_70000c577c | body read (batch 008) |
| 0x7000197870 | 0x14 | 3 | uses "vector" | string in the body |
| 0x7000197884 | 0x174 | 2 | grows a vector: allocates, memmoves, re-inits | body read (batch 008) |
| 0x7000197d10 | 0x1c0 | 0 | allocates and zeroes an array: new[] then memset | body read (batch 008) |
| 0x7000197ed0 | 0x30 | 0 | thunk into f_70002fb688 (Prepitch Ring) | body read (batch 008) |
| 0x7000198090 | 0x30 | 0 | thunk into f_70002e235c (Pitcher Prepitch) | body read (batch 008) |
| 0x70001980c0 | 0x30 | 0 | thunk into f_700029c448 (SCREAM audio) | body read (batch 008) |
| 0x70001980f0 | 0x30 | 0 | thunk into f_700028ff1c (Bullpen Catcher Receive) | body read (batch 008) |
| 0x7000198150 | 0x30 | 0 | thunk into f_7000304604 (Runner reaction ring) | body read (batch 008) |
| 0x7000198210 | 0x30 | 0 | thunk into f_70002845c4 (BatterPostPitchRing) | body read (batch 008) |
| 0x7000198240 | 0x30 | 0 | thunk into f_7000265b5c (LFBallboyStool) | body read (batch 008) |
| 0x7000198294 | 0x68 | 1 | memsets 0x64c bytes and stores result at +0x670 | body read (batch 008) |
| 0x7000198300 | 0x178 | 1 | memsets 0x64c bytes then sets count +0x674 | body read (batch 008) |
| 0x7000198bf0 | 0x110 | 1 | grows a 0x20-byte-stride vector, tail f_7000198d00 | body read (batch 008) |
| 0x70001993c8 | 0xccc | 1 | uses "working avoid ring" | string in the body |
| 0x700019a094 | 0x37c | 1 | uses "AVOID BREAKDOWN" | string in the body |
| 0x700019a530 | 0x37c | 3 | initialises the ring block at object +0x8480 with memset | body read (batch 008) |
| 0x700019b020 | 0x140 | 1 | ring rebuild using memmove and f_700019b160 | body read (batch 008) |
| 0x700019b500 | 0x200 | 1 | builds ring block at +0x8480, calls f_70001993c8 | body read (batch 008) |
| 0x700019e9e0 | 0x20 | 3 | uses "vector" | string in the body |
| 0x700019ea00 | 0x160 | 2 | reallocates ring vector storage then calls f_700019e9e0 | body read (batch 008) |
| 0x70001a06b8 | 0x18 | 4 | uses "vector" | string in the body |
| 0x70001a0b00 | 0x22bc | 1 | uses "Working" | string in the body |
| 0x70001a3870 | 0x610 | 2 | uses "Working" | string in the body |
| 0x70001a5648 | 0x668 | 1 | uses "Working" | string in the body |
| 0x70001a5cb0 | 0x90 | 6 | entry running f_70001a0890, f_70001a0b00, f_70001a3514 in order | body read (batch 008) |
| 0x70001a5d40 | 0x9c4 | 2 | uses "Working" | string in the body |
| 0x70001a6ae4 | 0x338 | 1 | uses "Working" | string in the body |
| 0x70001a6e1c | 0x478 | 1 | uses "Working" | string in the body |
| 0x70001a7294 | 0x66c | 1 | uses "Working" | string in the body |
| 0x70001a9590 | 0x9d0 | 1 | uses "temp pitcher WP end trans" | string in the body |
| 0x70001aa2f0 | 0x9f0 | 2 | uses "working" | string in the body |
| 0x70001ab060 | 0x1140 | 0 | uses "rundown catch" | string in the body |
| 0x70001ac268 | 0x508 | 0 | uses "setup DP" | string in the body |
| 0x70001ae260 | 0x77c | 1 | catch-ring setup: memsets data then calls f_70013f912c | body read (batch 008) |
| 0x70001ae9f0 | 0x480 | 1 | uses "DP bobble catch" | string in the body |
| 0x70001af784 | 0x13c | 0 | vtable slot 14 computes atan2f heading, tail f_70013f1090 | body read (batch 008) |
| 0x70001b50a0 | 0x370 | 1 | uses "%s at %s -> %s at %s " | string in the body |
| 0x70001b811c | 0x108 | 1 | uses "working throw ring" | string in the body |
| 0x70001bb674 | 0x14c | 2 | uses "working throw ring" | string in the body |
| 0x70001bb974 | 0x1eb0 | 1 | uses "Working" | string in the body |

</details>
<details>
<summary>0x70001c0000 – 0x70001fffff · 35 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| 0x70001c0c9c | 0x40 | 1 | rebuilds the record with f_70001b3ea0 then formats a from-to message | body read (batch 009) |
| 0x70001c0cdc | 0x18c | 2 | resets the three play-candidate tag rings at +0x0, +0xf28, +0x1e50 | body read (batch 009) |
| 0x70001c0e68 | 0x25c | 1 | uses "play candidate tag ring" | string in the body |
| 0x70001c10c4 | 0x2b8 | 1 | uses "play candidate tag ring" | string in the body |
| 0x70001c1540 | 0x770 | 0 | uses "STEAL HIT BATTER SWING" | string in the body |
| 0x70001c891c | 0x1c0 | 1 | uses "*Squeeze play decided." | string in the body |
| 0x70001d8038 | 0xb4 | 1 | uses " for runner from %s" | string in the body |
| 0x70001db600 | 0x44 | 1 | uses "Pitch History Initialized!" | string in the body |
| 0x70001dc0d4 | 0x44c | 1 | rebuilds the pitch history at +0x19f8, calling f_70001dc520 for the empty case | body read (batch 009) |
| 0x70001dc520 | 0x300 | 2 | uses "no pitches thrown" | string in the body |
| 0x70001dc820 | 0x4c0 | 0 | uses "Fast forward: %d plays copied from SimLog to GameLog, with AB pitches " | string in the body |
| 0x70001dcce0 | 0x758 | 0 | uses "VIRTUAL ASSERT: The game state was invalid when SetPitchInfo() was cal" | string in the body |
| 0x70001dd438 | 0x1938 | 0 | uses "Runner was out on a pickoff, even though he was predicted to be safe. " | string in the body |
| 0x70001e0e90 | 0xbf4 | 1 | uses "Unhandled SimHistory event!" | string in the body |
| 0x70001e1ab8 | 0x16c | 2 | uses "Invalid sub attempted!  Bad event sent" | string in the body |
| 0x70001e2498 | 0x18f0 | 1 | uses "Just Early" | string in the body |
| 0x70001e4018 | 0x4e8 | 1 | uses "{WARNING} StartPlay() called twice (might be bullpen visits, pickoffs," | string in the body |
| 0x70001e4500 | 0x1fbc | 1 | uses "Verify: Linedrive out was not scored as a line out (Bunt?)." | string in the body |
| 0x70001e6c3c | 0x798 | 1 | uses "Forced steal breakpoint" | string in the body |
| 0x70001e8834 | 0x1dcc | 3 | uses " was caught stealing, ending the inning. " | string in the body |
| 0x70001ea690 | 0x84 | 60 | formats text into a 128-byte buffer with vsnprintf | body read (batch 010) |
| 0x70001eb150 | 0x9fc | 1 | builds a string with strlen/memmove, then tail-calls f_70001ebb4c | body read (batch 010) |
| 0x70001ecb90 | 0x8470 | 1 | tinyexr code | strings name the library |
| 0x70001f5000 | 0x3c8 | 1 | clears +0xb0, measures strings with strlen, tail f_70001f53c8 | body read (batch 010) |
| 0x70001f58e0 | 0x1b70 | 2 | uses "(Throw Hand: %d). " | string in the body |
| 0x70001f7bd0 | 0x18f0 | 6 | uses "VEJNJLV P" | string in the body |
| 0x70001f9560 | 0x2050 | 2 | clears a large block with memset and initialises lists | body read (batch 010) |
| 0x70001fb5b0 | 0x624 | 1 | memset then builds a text descriptor via f_7000d1e798 | body read (batch 010) |
| 0x70001fbd80 | 0x31c | 1 | uses " down the middle" | string in the body |
| 0x70001fc168 | 0x3e8 | 2 | uses "VIRTUAL ASSERT: The game state was invalid when SetPitchInfo() was cal" | string in the body |
| 0x70001fc654 | 0x19c | 2 | uses "VIRTUAL ASSERT: minor issue - GetSectorInfo() called when no batter at" | string in the body |
| 0x70001fe1e8 | 0x1fc | 1 | uses "Sacrifice Bunt" | string in the body |
| 0x70001fe3e4 | 0x2dc | 1 | uses "Intentional Walk" | string in the body |
| 0x70001fe6c0 | 0x1900 | 1 | uses "Two-Run Home Run" | string in the body |
| 0x70001fffc0 | 0x84 | 30 | formats into a 32-byte buffer with vsnprintf | body read (batch 010) |

</details>
<details>
<summary>0x7000200000 – 0x700023ffff · 44 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| 0x7000200044 | 0x84 | 113 | formats into a 64-byte buffer with vsnprintf | body read (batch 010) |
| 0x70002000c8 | 0xd0 | 1 | zeroes a 0x108-byte block, frees it, tail f_70005e6830 | body read (batch 010) |
| 0x70002001a0 | 0xc0 | 1 | resets the vector at +0x218/+0x210 and frees +0x228 | body read (batch 010) |
| 0x7000200260 | 0x78 | 1 | zeroes 0x108 bytes and frees the array at +0x228 | body read (batch 010) |
| 0x7000200300 | 0x370 | 1 | zeroes a 0x528-byte state block and resets fields | body read (batch 010) |
| 0x7000200f20 | 0x1ac | 1 | allocates and zeroes a new object with operator new | body read (batch 010) |
| 0x70002022f0 | 0xc50 | 0 | uses "KRRRRRRRRRRRRRRRR" | string in the body |
| 0x7000203964 | 0xf4 | 2 | copies a string with memmove and rethrows through f_70000e3894 | body read (batch 010) |
| 0x7000204e50 | 0x450 | 3 | throw-cancel dispatcher logging the thrower and dispatching | body read (batch 010) |
| 0x70002052a0 | 0x1a4 | 2 | uses "--- DISPATCHING throw cancel - thrower = %s, target = %s, orig base = " | string in the body |
| 0x7000207f20 | 0x34 | 0 | vtable slot 2 factory allocating 0x10 bytes, returns 1 | body read (batch 010) |
| 0x7000208008 | 0x34 | 0 | vtable slot 2 factory allocating 0x10 bytes for +0xfc0 | body read (batch 010) |
| 0x70002080dc | 0x34 | 0 | vtable slot 2 factory allocating 0x10 bytes for +0x8 | body read (batch 010) |
| 0x700020b8f0 | 0x6c0 | 1 | uses "Loco Ring" | string in the body |
| 0x700021501c | 0x31c | 1 | computes sin/cos of an angle and calls f_700023103c | body read (batch 011) |
| 0x700021c6a0 | 0xd0 | 0 | uses "$(PLATFORM)/PRESENTATION/EmoSitchTree.sit" | string in the body |
| 0x700021fae0 | 0x1c0 | 1 | schedules work on the +0xe20 worker using nn::os::GetCurrentThread | body read (batch 011) |
| 0x700021fed0 | 0x58 | 0 | allocates 0x1f0-byte object and constructs it via f_700016db7c | body read (batch 012) |
| 0x700021ff28 | 0x48 | 0 | allocates 0x1f0-byte object via f_700016db4c, stores pointer | body read (batch 012) |
| 0x7000220588 | 0xd0 | 1 | uses "Mound Visit: %d " | string in the body |
| 0x70002233f8 | 0x17c | 1 | uses " (PassThru %s)" | string in the body |
| 0x7000225488 | 0x24 | 0 | deleting destructor: calls f_7000225450 then frees the object | body read (batch 012) |
| 0x70002255a4 | 0x24 | 0 | deleting destructor: calls f_70002255a0 then frees the object | body read (batch 012) |
| 0x7000229830 | 0x4dc | 0 | virtual update computing an angle with atan2f, stores +0x20 | body read (batch 012) |
| 0x700022c490 | 0x4fc | 0 | uses "DisplayInfieldFlyRule" | string in the body |
| 0x700022da54 | 0x24 | 0 | deleting destructor calling f_700022d810 then free | body read (batch 012) |
| 0x7000230e40 | 0x16c | 1 | loads floats at +0x78c+0x30/0x38 and calls atan2f | body read (batch 012) |
| 0x7000231a80 | 0x1b8 | 1 | resets object at +0x4b000 with strcpy, memset and f_7000235924 | body read (batch 012) |
| 0x7000232530 | 0x2e20 | 2 | uses "FRONTEND\tutorial\InGame\OnRamp.xml" | string in the body |
| 0x7000235eb8 | 0x788 | 4 | uses "a perfect throw and the blue region for" | string in the body |
| 0x7000236690 | 0x260 | 14 | string builder: concatenates and searches with strcat/strstr | body read (batch 012) |
| 0x70002368f0 | 0x260 | 2 | string builder: strcat/strstr/strcpy on a 0x208-byte buffer | body read (batch 012) |
| 0x7000236c20 | 0x60 | 1 | returns 0 for an empty string, else strlen/strstr lookup | body read (batch 012) |
| 0x7000236c80 | 0xcc | 1 | appends x1 to a buffer with strlen/strcat when non-empty | body read (batch 012) |
| 0x7000237278 | 0x604 | 1 | uses "^n^^b17^ to disable all baserunning tutorials" | string in the body |
| 0x700023b0d0 | 0x2e0 | 1 | tutorial setup reading byte +0x680 and loading OnRamp.xml | body read (batch 012) |
| 0x700023b3c0 | 0x38d4 | 1 | uses "Directional_Swing_Button" | string in the body |
| 0x700023ec94 | 0x45c | 1 | uses "triangle" | string in the body |
| 0x700023f2f0 | 0x20 | 1 | uses "vector" | string in the body |
| 0x700023f310 | 0x130 | 1 | string-keyed node insert using strcmp, strcpy and f_700055a820 | body read (batch 012) |
| 0x700023f440 | 0x130 | 1 | string-keyed map insert using strcmp and strcpy | body read (batch 012) |
| 0x700023f7b0 | 0x1e0 | 1 | allocates an aligned array, parses values via f_700023fb80/f_700023fe60 | body read (batch 012) |
| 0x700023f990 | 0x150 | 1 | scans a string and allocates an array of its length | body read (batch 012) |
| 0x700023fb80 | 0x2e0 | 1 | allocates an array then decodes via f_7000240110 and f_70002403d0 | body read (batch 012) |

</details>
<details>
<summary>0x7000240000 – 0x700027ffff · 75 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| 0x7000241160 | 0x230 | 1 | computes a rotation with sinf/cosf and f_70013f16e0 | body read (batch 012) |
| 0x7000241c00 | 0x3b0 | 2 | uses "crouch-to-run" | string in the body |
| 0x7000243b30 | 0x78 | 1 | constructs 0x18-byte object with +0xc=0x7ffffffff, calls f_70000cc4bc | body read (batch 013) |
| 0x7000243ba8 | 0x10 | 1 | frees the pointer at +0x0 if set | body read (batch 013) |
| 0x7000245bb8 | 0xff8 | 1 | uses "VIRTUAL ASSERT: Weight2Chance() was given weights that summed to 0, co" | string in the body |
| 0x7000247004 | 0x210 | 1 | computes sinf/cosf from +0xb8 and stores at +0x138 | body read (batch 013) |
| 0x7000247214 | 0x104 | 2 | uses "pitchstoreaccuracy x %.6f y %.6f, PAR %.2f " | string in the body |
| 0x7000248ea8 | 0xaa0 | 4 | uses "Meter slightly early/late" | string in the body |
| 0x7000249e38 | 0xce0 | 1 | uses "Widget forces the Ai to throw inside the strike zone" | string in the body |
| 0x700024b6a8 | 0x150 | 3 | if state +0x12 is not 7, converts entry with sinf/cosf | body read (batch 013) |
| 0x700024ba80 | 0x390 | 1 | uses "CalcValidInaccuracyForGuessZone() did not find an ideal spot" | string in the body |
| 0x700024ca64 | 0x154 | 1 | computes vector length with sqrtf, calls f_70000aa7c0 | body read (batch 013) |
| 0x700024e8e8 | 0x4f8 | 1 | uses "Analog Pitching Resolved Stick: %.2f,%.2f, Mag: %.2f, Angle: %.2f, Ang" | string in the body |
| 0x700024f7c8 | 0x258 | 2 | uses "PITCH METER PositionPct: %.3f, Meter pixel: %.2f, Perfect: %.2f " | string in the body |
| 0x70002501b4 | 0xd0 | 1 | uses "Pitch Meter Initialized!" | string in the body |
| 0x7000250284 | 0x30 | 1 | frees pointer at +0x8a8 and clears the slot | body read (batch 013) |
| 0x7000250a60 | 0x100 | 1 | uses "%c%c%c" | string in the body |
| 0x7000251470 | 0x6e0 | 2 | projects table entry with sinf/cosf, calls f_70002ea384 | body read (batch 013) |
| 0x7000252110 | 0x12c | 1 | zeroes output vector, builds with sinf/cosf and f_70002ea384 | body read (batch 013) |
| 0x70002523c8 | 0x440 | 2 | draws meter arc with sinf/cosf, tails f_7000252110 | body read (batch 013) |
| 0x7000256530 | 0x2cc | 1 | uses "Working throw ring" | string in the body |
| 0x70002569b0 | 0x590 | 1 | ASTC codec code | strings name the library |
| 0x700025a280 | 0x350 | 1 | uses "working" | string in the body |
| 0x700025a7c0 | 0x2e0 | 5 | uses "working throw ring" | string in the body |
| 0x700025aaa0 | 0x690 | 1 | uses "working" | string in the body |
| 0x700025c220 | 0x168 | 1 | grows +0xc toward 0.0498 limit with sinf/cosf, calls f_700025c388 | body read (batch 013) |
| 0x700025c388 | 0xe8 | 2 | uses +0xa48 sub-object, sinf/cosf, calls f_700135027c | body read (batch 013) |
| 0x700025d39c | 0xf0 | 1 | computes sinf/cosf placement, calls f_700135027c and f_700167557c | body read (batch 013) |
| 0x700025e3b4 | 0x99c | 4 | uses "working ring" | string in the body |
| 0x7000264c70 | 0x40 | 0 | vtable slot 5 computes cosf(x) scaled by pi | body read (batch 014) |
| 0x7000265380 | 0x6ec | 1 | uses "Loco Ring" | string in the body |
| 0x7000265b5c | 0x344 | 1 | uses "LFBallboyStool" | string in the body |
| 0x7000265f14 | 0x24 | 0 | deleting destructor: calls f_7000265ea0 then free | body read (batch 014) |
| 0x7000266360 | 0x330 | 1 | uses "HandleBallboyDecision Working ring" | string in the body |
| 0x7000266690 | 0x288 | 2 | uses "SITTING IDLE" | string in the body |
| 0x700026691c | 0x1b4 | 1 | uses "STANDING IDLE" | string in the body |
| 0x7000266ad0 | 0x6d8 | 1 | uses "STANDING IDLE" | string in the body |
| 0x70002671a8 | 0x408 | 1 | uses "FOUL OVER WALL" | string in the body |
| 0x70002675b0 | 0x930 | 1 | uses "RETURN TO POS DELAY" | string in the body |
| 0x7000267ee0 | 0x2f0 | 1 | uses "SITTING IDLE" | string in the body |
| 0x70002681d0 | 0xa90 | 1 | uses "Working Ring" | string in the body |
| 0x7000268c60 | 0x7c8 | 1 | uses "Working Ring" | string in the body |
| 0x70002696a0 | 0xb98 | 22 | uses "ARB Working ring" | string in the body |
| 0x700026b5e0 | 0x5144 | 8 | uses "moving catch as transition" | string in the body |
| 0x7000271448 | 0x22e8 | 2 | uses "Get ball in ring" | string in the body |
| 0x7000273798 | 0x1ec | 4 | vtable slot 3 memsets a buffer and tail-calls f_700055a810 twice | body read (batch 014) |
| 0x7000274360 | 0x114 | 1 | uses "--- DISPATCHING throw cancel - thrower = %s, target = %s, orig base = " | string in the body |
| 0x7000274a60 | 0x74c | 1 | uses "Loco Ring" | string in the body |
| 0x7000275888 | 0x178 | 2 | walks list at [x1], self-tails to f_7000275888, then frees | body read (batch 014) |
| 0x7000275aa8 | 0x24 | 0 | deleting destructor: calls f_7000275aa4 then free | body read (batch 014) |
| 0x7000275acc | 0x88 | 0 | vtable slot 3: on state +0x10 == 5 computes atan2f | body read (batch 014) |
| 0x7000275cdc | 0x530 | 1 | uses "Working ring" | string in the body |
| 0x700027620c | 0x4c0 | 1 | uses "Working ring" | string in the body |
| 0x7000276904 | 0x340 | 2 | uses "POST_PLAY IDLE" | string in the body |
| 0x700027701c | 0x118 | 1 | uses "HIPS IDLE" | string in the body |
| 0x7000277134 | 0x52c | 1 | uses "FACE_RUNNER IDLE" | string in the body |
| 0x7000277660 | 0x528 | 1 | uses "FACE_BATTER IDLE" | string in the body |
| 0x7000277b88 | 0x218 | 1 | uses "STANDING IDLE" | string in the body |
| 0x7000277da0 | 0x11c | 1 | uses "STANDING IDLE" | string in the body |
| 0x7000277ebc | 0x124 | 1 | uses "STANDING IDLE" | string in the body |
| 0x7000277fe0 | 0x430 | 1 | uses "STANDING IDLE" | string in the body |
| 0x7000278410 | 0x4b0 | 1 | uses "PRE REACTION IDLE" | string in the body |
| 0x70002788c0 | 0x6d0 | 1 | uses "STANDING IDLE" | string in the body |
| 0x7000278f90 | 0x718 | 1 | uses "RETURN TO POS DELAY" | string in the body |
| 0x70002796a8 | 0x3d8 | 1 | uses "POST_PLAY IDLE" | string in the body |
| 0x7000279a80 | 0x730 | 2 | uses "STANDING IDLE" | string in the body |
| 0x700027a1b0 | 0x188 | 1 | uses "STANDING IDLE" | string in the body |
| 0x700027a338 | 0x31c | 1 | uses "POST_PLAY IDLE" | string in the body |
| 0x700027a654 | 0x29c | 1 | large update computing atan2f and calling f_700135027c and f_70013f1200 | body read (batch 014) |
| 0x700027a8f0 | 0x4c0 | 1 | uses "STANDING IDLE" | string in the body |
| 0x700027adb0 | 0x670 | 1 | uses "STANDING IDLE" | string in the body |
| 0x700027b420 | 0xaf0 | 1 | uses "POST_SIGNAL IDLE" | string in the body |
| 0x700027e570 | 0x3cc | 3 | uses "STRIDE CANCEL" | string in the body |
| 0x700027ee3c | 0xbe8 | 2 | uses "StepOut Idle" | string in the body |
| 0x700027fdf0 | 0x340 | 1 | uses "Bunt Unset" | string in the body |

</details>
<details>
<summary>0x7000280000 – 0x70002bffff · 57 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| 0x700028053c | 0x730 | 2 | uses "Swing Practice" | string in the body |
| 0x7000280ce4 | 0x718 | 1 | uses "Take Pitch Walk Mistake" | string in the body |
| 0x70002814a8 | 0x15c | 1 | uses "BatterCheckSwingRing" | string in the body |
| 0x7000281604 | 0x440 | 1 | uses "Check Swing" | string in the body |
| 0x7000281c3c | 0x480 | 1 | uses "Stride HBP Miss" | string in the body |
| 0x7000282550 | 0x1cd0 | 1 | uses "REMOVE: transring start from swing" | string in the body |
| 0x70002845c4 | 0xa00 | 1 | uses "BatterPostPitchRing" | string in the body |
| 0x700028501c | 0x1ac | 5 | multi-base destructor: stores vtable pointers, self-tails, frees | body read (batch 014) |
| 0x70002851d8 | 0x24 | 0 | deleting destructor: calls f_700028501c then free | body read (batch 014) |
| 0x70002851fc | 0x28 | 0 | deleting destructor for this-0x10: f_700028501c then free | body read (batch 014) |
| 0x7000285224 | 0x28 | 0 | deleting destructor for this-0x18: f_700028501c then free | body read (batch 014) |
| 0x700028524c | 0x480 | 0 | uses "Stance" | string in the body |
| 0x7000285a34 | 0x44 | 0 | uses "REMOVE: ring cb" | string in the body |
| 0x7000285a78 | 0x468 | 2 | uses "PRESENATION IN" | string in the body |
| 0x70002860d4 | 0x394 | 0 | uses "xmmmmmm" | string in the body |
| 0x7000286a1c | 0x3b8 | 0 | uses "PitchesThisAB: %d (%d), PitchesThisInning: %d" | string in the body |
| 0x7000286f30 | 0x17fc | 1 | uses "REMOVE: add run" | string in the body |
| 0x700028872c | 0xd2c | 2 | uses "REMOVE: update motions swing to zero from %d " | string in the body |
| 0x700028a8e0 | 0x89c | 1 | uses "BATTER CHECK SWING TIMING - SwingTiming: %.2f, CheckTiming: %.2f, Unti" | string in the body |
| 0x700028d01c | 0x238 | 1 | asserts game state via f_70001fc168 then runs the reaction | body read (batch 014) |
| 0x700028d254 | 0x758 | 1 | large copy-and-animate pass: memcpy plus a 5.0 float | body read (batch 014) |
| 0x700028e4c8 | 0x2c8 | 10 | memsets its output and fills it via f_70000c8a40 | body read (batch 014) |
| 0x700028ec24 | 0x4e8 | 1 | copies a struct with memcpy then calls f_7001687d50 | body read (batch 014) |
| 0x700028ff1c | 0x41c | 1 | uses "Bullpen Catcher Receive" | string in the body |
| 0x70002905b8 | 0x94c | 0 | SCREAM audio code | strings name the library |
| 0x700029307c | 0x110 | 1 | uses "Catcher Ring" | string in the body |
| 0x700029416c | 0x12c | 2 | uses "Catcher Catch" | string in the body |
| 0x700029597c | 0x17c | 1 | uses "Catcher Trans Ring" | string in the body |
| 0x7000295e88 | 0x25c8 | 0 | uses "der variable is not initialized." | string in the body |
| 0x700029b1a0 | 0x294 | 1 | uses "333@" | string in the body |
| 0x700029b734 | 0x8c | 1 | uses "Catcher Signs" | string in the body |
| 0x700029be24 | 0x12c | 1 | uses "Catcher Start" | string in the body |
| 0x700029c448 | 0x514 | 1 | SCREAM audio code | strings name the library |
| 0x700029caf0 | 0xa20 | 0 | uses "Catcher Pitchout" | string in the body |
| 0x700029de80 | 0x1c10 | 3 | uses "erCardNextAskPlayer" | string in the body |
| 0x70002a1c80 | 0xdc | 1 | uses "333@" | string in the body |
| 0x70002a2bb8 | 0x18 | 1 | uses "vector" | string in the body |
| 0x70002a8470 | 0x4b0 | 0 | uses "working ring" | string in the body |
| 0x70002a8920 | 0x33fc | 4 | uses "Working ring" | string in the body |
| 0x70002ad324 | 0x68c | 2 | uses "RoleCover working ring" | string in the body |
| 0x70002ad9b0 | 0x11f8 | 1 | uses "Working ring" | string in the body |
| 0x70002aef88 | 0x738 | 1 | uses "hold runner shuffle to tag setup" | string in the body |
| 0x70002af6c0 | 0x4708 | 3 | uses "offset-to-cover 3B" | string in the body |
| 0x70002b3dc8 | 0x47c | 1 | uses "pitcher point" | string in the body |
| 0x70002b4244 | 0xdd4 | 1 | uses "Hit reaction" | string in the body |
| 0x70002b5018 | 0x548 | 1 | uses "Hit reaction" | string in the body |
| 0x70002b5560 | 0x104c | 1 | uses "back away on TIY" | string in the body |
| 0x70002b6834 | 0x438 | 1 | uses "duck anim" | string in the body |
| 0x70002b6c6c | 0x278 | 1 | uses "Un-duck" | string in the body |
| 0x70002b6ffc | 0x218 | 1 | one-time init guarded by __cxa_guard_acquire around f_7001436c00 | body read (batch 015) |
| 0x70002b8260 | 0x3160 | 2 | uses "catch-ready to 1B catch-ready" | string in the body |
| 0x70002bcd60 | 0x1310 | 5 | uses "Working ring" | string in the body |
| 0x70002be070 | 0x5a8 | 2 | uses "Celebrate Great Catch" | string in the body |
| 0x70002be828 | 0x900 | 3 | uses "Turn to face ball" | string in the body |
| 0x70002bf1f4 | 0x214 | 2 | uses "Avoid outfielder" | string in the body |
| 0x70002bf884 | 0x53c | 2 | uses "RoleCutoff working ring" | string in the body |
| 0x70002bfdc0 | 0xccc | 1 | uses "to idle" | string in the body |

</details>
<details>
<summary>0x70002c0000 – 0x70002fffff · 95 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| 0x70002c0a8c | 0x7cc | 1 | uses "Hit reaction" | string in the body |
| 0x70002c1258 | 0x150 | 1 | uses "Duck idle" | string in the body |
| 0x70002c13a8 | 0x144 | 1 | uses "Un-duck" | string in the body |
| 0x70002c14ec | 0x378 | 1 | uses "Fake cutoff catch" | string in the body |
| 0x70002c1864 | 0x17c | 1 | uses "OLE catch" | string in the body |
| 0x70002c19e0 | 0x950 | 1 | uses "Trailer shuffle to ball" | string in the body |
| 0x70002c2e30 | 0xda0 | 1 | uses "Working ring" | string in the body |
| 0x70002c3bd0 | 0x378 | 1 | uses "start-trans test" | string in the body |
| 0x70002cc904 | 0x478 | 1 | uses "Working ring" | string in the body |
| 0x70002ccd7c | 0x2f8 | 1 | uses "Working ring" | string in the body |
| 0x70002cd07c | 0x424 | 3 | uses "Crouch Trans" | string in the body |
| 0x70002cde88 | 0x358 | 1 | uses "POST APPEAL NO SWING IDLE" | string in the body |
| 0x70002ce1e0 | 0x5d0 | 1 | uses "AVOID PLAYER START" | string in the body |
| 0x70002ce7b0 | 0xc70 | 1 | uses "POST FAIR IDLE" | string in the body |
| 0x70002cf420 | 0x620 | 1 | uses "PRE HOMERUN IDLE" | string in the body |
| 0x70002cfa40 | 0x9c0 | 1 | uses "PICKOFF PRE_TURN_IDLE" | string in the body |
| 0x70002d0400 | 0x640 | 1 | uses "Working Ring" | string in the body |
| 0x70002d0a40 | 0x196c | 1 | uses "WATCH PLAY CROUCH->STAND" | string in the body |
| 0x70002d30a8 | 0x2c8 | 1 | uses "PITCH COMPLETED STAND" | string in the body |
| 0x70002d3370 | 0x840 | 1 | uses "Working Ring" | string in the body |
| 0x70002d3bb0 | 0x1d10 | 2 | uses "Working Ring" | string in the body |
| 0x70002d58c0 | 0x1018 | 2 | uses "RETURN TO POS IDLE" | string in the body |
| 0x70002d6b30 | 0x181c | 2 | uses "WATCH PLAY CROUCH->STAND" | string in the body |
| 0x70002d834c | 0x1f8 | 1 | uses "Crouch Trans" | string in the body |
| 0x70002d8548 | 0x458 | 0 | uses "POST CALL IDLE" | string in the body |
| 0x70002d8f90 | 0x75c | 0 | uses "Working ring" | string in the body |
| 0x70002d9b6c | 0x158 | 1 | uses "APPEAL STAND" | string in the body |
| 0x70002d9cc4 | 0x148 | 4 | uses "BALL STAND" | string in the body |
| 0x70002d9e0c | 0x224 | 1 | uses "HAND BALL IDLE" | string in the body |
| 0x70002da204 | 0x1ac | 1 | uses "BALK STAND" | string in the body |
| 0x70002da3b0 | 0x1c8 | 1 | uses "CHECK SWING POINT" | string in the body |
| 0x70002da578 | 0x16c | 1 | uses "DROP 3RD STRIKE STAND" | string in the body |
| 0x70002da6e4 | 0x6d4 | 2 | uses "HIT REACT IDLE" | string in the body |
| 0x70002dafd4 | 0x13c | 1 | uses "HBP POINT" | string in the body |
| 0x70002db110 | 0x1dc | 1 | uses "BALL HIT UMP IDLE" | string in the body |
| 0x70002db2ec | 0x1ac | 1 | uses "WALK STAND" | string in the body |
| 0x70002db498 | 0x144 | 1 | uses "FAIR CALL IDLE" | string in the body |
| 0x70002db5dc | 0x13c | 1 | uses "FOUL CALL IDLE" | string in the body |
| 0x70002db718 | 0x438 | 1 | uses "SAFE CALL CLOSE" | string in the body |
| 0x70002dbb50 | 0x5ec | 1 | uses "MOVE TO CALL IDLE" | string in the body |
| 0x70002dc13c | 0x360 | 1 | uses "PASSED BALL STRIKE" | string in the body |
| 0x70002dc49c | 0x22c | 1 | uses "PICKOFF STAND" | string in the body |
| 0x70002dc6c8 | 0x168 | 1 | uses "PITCH CLOCK VIOLATION REACTION" | string in the body |
| 0x70002dc830 | 0x220 | 1 | uses "Crouch Trans" | string in the body |
| 0x70002dca50 | 0x398 | 1 | uses "RETURN TO POS FACE HOME" | string in the body |
| 0x70002dcde8 | 0x1d8 | 1 | uses "STEPOFF IDLE" | string in the body |
| 0x70002dcfc0 | 0x148 | 1 | uses "STRIKE IDLE" | string in the body |
| 0x70002dd108 | 0x238 | 1 | uses "STRIKEOUT 3RD OUT" | string in the body |
| 0x70002dd390 | 0x574 | 3 | uses "WATCH PLAY STAND" | string in the body |
| 0x70002dd92c | 0x2e0 | 1 | uses "Working ring" | string in the body |
| 0x70002ddd00 | 0x610 | 2 | uses "CLEAN PLATE" | string in the body |
| 0x70002de988 | 0x104 | 1 | computes atan2f facing angle and calls f_70013f1200 | body read (batch 016) |
| 0x70002dea98 | 0x3f4 | 2 | uses "RoleOutOfPlay working ring" | string in the body |
| 0x70002df308 | 0xf10 | 1 | uses "working ring" | string in the body |
| 0x70002e0444 | 0x22c | 1 | uses "foul reaction" | string in the body |
| 0x70002e0a8c | 0x12c | 4 | uses "Hit reaction" | string in the body |
| 0x70002e1888 | 0x708 | 1 | uses "StartWindup - %s (#%d) " | string in the body |
| 0x70002e235c | 0xa88 | 1 | uses "Pitcher Prepitch" | string in the body |
| 0x70002e2fb4 | 0x12d4 | 2 | memsets 0x1254 bytes and clears +0xa0 of a state block | body read (batch 016) |
| 0x70002e436c | 0x24 | 0 | destructor: calls f_70002e4288 then frees the object | body read (batch 016) |
| 0x70002e47d4 | 0x780 | 0 | uses "Post pitch idle" | string in the body |
| 0x70002e51d4 | 0xabc | 2 | uses "{PITCHING-PICKOFFCHANCE} Back Pick Chance: %.2f, Roll: %.2f " | string in the body |
| 0x70002e77ec | 0x32c | 1 | uses "Walk back" | string in the body |
| 0x70002e8528 | 0x34c | 1 | uses "Type: %s, Spd: %.1f (%d mph), CrossNorm: (%.2f, %.2f)" | string in the body |
| 0x70002e91d8 | 0x1f0 | 2 | compares +0x5b0 with 0x18 and prints via puts | body read (batch 016) |
| 0x70002e9a20 | 0x3a4 | 4 | memcpy of 0x170 bytes then calls f_70016703f0 | body read (batch 016) |
| 0x70002e9dc4 | 0x35c | 2 | uses "	Pitcher Name %s H-K-BB %.2f-%.2f-%.2f, Confidence %.2f " | string in the body |
| 0x70002ec780 | 0x794 | 0 | uses "AIBat: 'GPC Pitches Added: %d, TotalThisInning: %d' " | string in the body |
| 0x70002efe40 | 0x60c | 0 | uses "Post pitch idle" | string in the body |
| 0x70002f0468 | 0x450 | 0 | uses "Stepoff Ready" | string in the body |
| 0x70002f0e70 | 0x110 | 1 | uses "{WARNING} Warning! WindupTimeMult cannot be supported this pitch becau" | string in the body |
| 0x70002f1108 | 0x2f4 | 1 | zeroes 0x10c bytes with memset and clears +0x120 | body read (batch 016) |
| 0x70002f3b00 | 0x24 | 0 | destructor calling f_70002f3afc then freeing | body read (batch 016) |
| 0x70002f3f50 | 0x634 | 2 | uses "RolePostPlay working ring" | string in the body |
| 0x70002f4584 | 0x2e4 | 1 | uses "catcher knees emo" | string in the body |
| 0x70002f4868 | 0x28c | 1 | uses "pitcher emo trans" | string in the body |
| 0x70002f4af4 | 0x3b8 | 1 | uses "crouch-to-stand" | string in the body |
| 0x70002f54b4 | 0x10c | 1 | uses "Hit reaction" | string in the body |
| 0x70002f55c0 | 0x100 | 1 | uses "strikeout reaction" | string in the body |
| 0x70002f56c0 | 0x1960 | 1 | uses "Catcher at position" | string in the body |
| 0x70002f7cc8 | 0x2f8 | 1 | uses "post-play clap" | string in the body |
| 0x70002f81ec | 0x1dc | 1 | uses "post-play clap" | string in the body |
| 0x70002f86f0 | 0x204 | 1 | uses "branch out" | string in the body |
| 0x70002f88f4 | 0x5a8 | 1 | uses "Working" | string in the body |
| 0x70002f9d14 | 0xb48 | 1 | uses "Working Ring" | string in the body |
| 0x70002fad20 | 0x334 | 1 | uses "return to hold runner stand" | string in the body |
| 0x70002fb688 | 0x2bc | 1 | uses "Prepitch Ring" | string in the body |
| 0x70002fb944 | 0x2cc | 1 | loads +0x1a0 and +0xdc8, calls TLS init f_7001c1fb80 | body read (batch 016) |
| 0x70002fbc10 | 0x24 | 0 | destructor calling f_70002fb944 then freeing | body read (batch 016) |
| 0x70002fbc34 | 0x654 | 0 | uses "PREPITCH WAIT" | string in the body |
| 0x70002fda5c | 0x48c | 1 | uses "PREPITCH WAIT" | string in the body |
| 0x70002fecf8 | 0x60c | 1 | uses "Working Ring" | string in the body |
| 0x70002ff960 | 0xf4 | 1 | reads +0x8f0 and +0xd08, allocates with operator new | body read (batch 016) |
| 0x70002ffaf4 | 0x130 | 0 | computes atan2f for a heading | body read (batch 016) |
| 0x70002ffc24 | 0xa0 | 0 | atan2f on vectors read from +0x718 | body read (batch 016) |

</details>
<details>
<summary>0x7000300000 – 0x700033ffff · 59 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| 0x70003016e0 | 0xec | 1 | destroys +0x20 sub-object then frees via tail | body read (batch 016) |
| 0x700030182c | 0xd20 | 0 | uses "Branch reaction tagged out" | string in the body |
| 0x700030254c | 0x2fc | 1 | uses "Branch reaction at base" | string in the body |
| 0x7000303054 | 0x22c | 14 | validates x1 in 1..4 then calls atan2f | body read (batch 016) |
| 0x7000304604 | 0x3bc | 1 | uses "Runner reaction ring" | string in the body |
| 0x7000305748 | 0x24 | 0 | destructor calling f_70003056a8 then freeing | body read (batch 016) |
| 0x7000307690 | 0x1e0 | 1 | memcpy into +0xa0 buffer, calls f_7000303280 | body read (batch 016) |
| 0x7000307870 | 0x5bc | 1 | uses "Working Ring" | string in the body |
| 0x7000308780 | 0x1cd4 | 1 | uses "nrecognized custom output destination %d! " | string in the body |
| 0x700030a804 | 0x166c | 2 | uses "Working ring" | string in the body |
| 0x700030c1c8 | 0x2408 | 11 | uses "Change-of-direction test" | string in the body |
| 0x700030e630 | 0x840 | 13 | uses "Working ring" | string in the body |
| 0x700030f008 | 0xd0 | 2 | reads +0x148 type, memcpy, tails f_7000303530 | body read (batch 016) |
| 0x700030f760 | 0x9a8 | 2 | uses "working" | string in the body |
| 0x7000311b44 | 0x87c | 1 | uses "Working ring" | string in the body |
| 0x7000313c30 | 0x694 | 1 | uses "Working ring" | string in the body |
| 0x70003142c4 | 0x344 | 1 | uses "Working ring" | string in the body |
| 0x7000314608 | 0x868 | 2 | uses "Working ring" | string in the body |
| 0x7000316458 | 0x4f8 | 1 | uses "Working ring" | string in the body |
| 0x7000317b30 | 0x2c0 | 1 | uses "Working" | string in the body |
| 0x7000317df0 | 0x744 | 7 | uses "Working Ring" | string in the body |
| 0x7000318534 | 0x29c | 1 | uses "return to dugout ring" | string in the body |
| 0x70003187ec | 0x5cc | 1 | uses "Swim move ring" | string in the body |
| 0x70003190a8 | 0x260 | 1 | clears +0x16c/+0x120 then computes atan2f angle | body read (batch 017) |
| 0x7000319fc0 | 0xc40 | 1 | uses "Working Ring" | string in the body |
| 0x700031adf8 | 0x418 | 1 | uses "working" | string in the body |
| 0x700031bc4c | 0x17ec | 0 | uses "working ring" | string in the body |
| 0x700031ef3c | 0x6c0 | 1 | uses "Working ring" | string in the body |
| 0x700031fc28 | 0x498 | 1 | uses "Working ring" | string in the body |
| 0x70003200c0 | 0x3c0 | 1 | uses "Working Ring " | string in the body |
| 0x7000320480 | 0x430 | 1 | uses "working" | string in the body |
| 0x7000320f18 | 0x528 | 2 | uses "RoleSupport working ring" | string in the body |
| 0x70003221ac | 0x498 | 1 | uses "Hit reaction" | string in the body |
| 0x7000322644 | 0x1d8 | 1 | uses "Avoid Throw" | string in the body |
| 0x700032281c | 0x5f8 | 1 | uses "Duck idle" | string in the body |
| 0x7000322e14 | 0x2f8 | 1 | uses "Un-duck" | string in the body |
| 0x700032310c | 0x16dc | 1 | uses "avoid puppet" | string in the body |
| 0x70003247e8 | 0x2a8 | 1 | uses "Hit reaction" | string in the body |
| 0x7000324a90 | 0x3f0 | 1 | uses "stand after pitch" | string in the body |
| 0x7000324e80 | 0x1ec | 1 | computes atan2f angle then f_70003488c8 and f_70002be618 | body read (batch 017) |
| 0x70003251fc | 0x4dc | 1 | uses "pitcher emo trans" | string in the body |
| 0x70003258ec | 0x140 | 1 | uses "Move out of baseline" | string in the body |
| 0x7000325a2c | 0x32c | 1 | uses "Point ball in dirt" | string in the body |
| 0x70003265f0 | 0x2b4 | 1 | reads +0x258 then time-to-location via f_7001436950 | body read (batch 017) |
| 0x70003268a4 | 0x3ec | 1 | uses "pitcher move off mound" | string in the body |
| 0x7000326e30 | 0x24 | 0 | destructor: calls f_7000326e2c then frees object | body read (batch 017) |
| 0x7000326e70 | 0xff4 | 0 | uses "Test trans" | string in the body |
| 0x7000327e70 | 0x3fc | 1 | uses "working" | string in the body |
| 0x700032db50 | 0x104 | 1 | logs runner base change through f_700032dc54, updates base | body read (batch 018) |
| 0x700032dc54 | 0x1fc | 3 | uses "  Runner (original base %s) now %s is %sFORCEABLE%s " | string in the body |
| 0x700032fd94 | 0x41c0 | 2 | uses "Prehistoric Flood" | string in the body |
| 0x7000335a24 | 0xe0 | 1 | uses "BETWEEN %s and %s" | string in the body |
| 0x7000335b04 | 0x528 | 1 | uses "[STEAL-JUMPTIMING] Steal attempt success/timing roll: FinalStealtime %" | string in the body |
| 0x700033602c | 0x1f4 | 2 | uses "RUNNER OVERTAKING NEXT" | string in the body |
| 0x7000337d70 | 0x498 | 1 | uses "BETWEEN %s and %s" | string in the body |
| 0x70003386e0 | 0x110 | 2 | prints BETWEEN range check through f_7000337d70 | body read (batch 018) |
| 0x700033d7cc | 0x100 | 0 | virtual slot 2: atan2f angle then f_70003406a0 | body read (batch 018) |
| 0x700033d8d0 | 0x144 | 0 | virtual call vtable+0xb8, atan2f, then f_70003406a0 | body read (batch 018) |
| 0x700033da38 | 0x118 | 0 | atan2f with 0.6 constant then f_70003406a0 | body read (batch 018) |

</details>
<details>
<summary>0x7000340000 – 0x700037ffff · 59 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| 0x700034101c | 0x1a4 | 1 | virtual call vtable+0xb0, atan2f, then f_70003406a0 | body read (batch 018) |
| 0x70003419d8 | 0x1e4 | 9 | computes atan2f angle pair, stores result at +0x28 | body read (batch 018) |
| 0x7000342960 | 0x608 | 0 | uses "Working ring" | string in the body |
| 0x70003431d0 | 0x2b0 | 1 | vtable slot 17: moves buffer with memmove then f_700144ce30 | body read (batch 018) |
| 0x7000344134 | 0x580 | 1 | uses "Leadoff lean backward Idle" | string in the body |
| 0x7000344aec | 0x14 | 3 | uses "vector" | string in the body |
| 0x7000345c90 | 0x3f0 | 1 | sorts with qsort and formats text with snprintf and memmove | body read (batch 019) |
| 0x70003462f0 | 0x930 | 1 | uses "AI SWING RESULT" | string in the body |
| 0x7000346c20 | 0x159c | 1 | uses "player_selected_momentum" | string in the body |
| 0x70003481d0 | 0x224 | 1 | uses "NERFED!!!  " | string in the body |
| 0x700034a078 | 0x148 | 2 | memsets a block and fills fields from +0x1c and -0x14 | body read (batch 019) |
| 0x700034e2b0 | 0x192c | 1 | uses "Working" | string in the body |
| 0x700035150c | 0x1024 | 1 | uses "Loco Ring" | string in the body |
| 0x70003536c8 | 0x674 | 1 | large routine calling f_70000a77f0 and memset | body read (batch 019) |
| 0x7000353d3c | 0x3a4 | 1 | zeroes 16 bytes at +0x40, uses memchr, tail f_70003542b0 | body read (batch 019) |
| 0x7000355dac | 0x344 | 1 | trigonometry: acos, sinf, cosf on the input angle | body read (batch 019) |
| 0x70003560f0 | 0x1414 | 1 | uses "        {PCIYAdjustFromTiming: %.2f} " | string in the body |
| 0x7000358520 | 0x244 | 1 | uses "        {Hitchance: %.2f, Hitroll: %.2f, Tipfoulchance: %.2f, Tipfoul " | string in the body |
| 0x70003593d4 | 0x9f4 | 1 | uses "HIT CHANCE HERE??? %f " | string in the body |
| 0x700035a0f8 | 0xaf4 | 1 | uses "BATTER BROKEN BAT ELIGIBLE - Broken Bat (still requires batter swung, " | string in the body |
| 0x700035abec | 0x17c | 1 | uses "Broken Bat Chance: %.3f, Speed %.2f, Location %.2f, Timing %.2f " | string in the body |
| 0x700035ad68 | 0xf8 | 1 | uses "OFF IDFF RATE %f " | string in the body |
| 0x700035ae60 | 0x46c | 1 | uses "TIMING FRAMES A %f offdiff %f " | string in the body |
| 0x700035b868 | 0x168 | 1 | memsets 0x90 bytes then loads float at +0x34 | body read (batch 019) |
| 0x700035c0a0 | 0x3c0 | 0 | uses "Baez tag branch" | string in the body |
| 0x700035d0c0 | 0x260 | 1 | copies 0xd4-byte records in a loop with memcpy | body read (batch 019) |
| 0x700035d320 | 0x5c | 0 | guarded one-time initialisation with __cxa_guard_acquire and release | body read (batch 019) |
| 0x700035ffbc | 0x304 | 1 | uses "Working" | string in the body |
| 0x70003602c0 | 0x68c | 7 | uses "Catcher tag-to-tag-idle trans" | string in the body |
| 0x7000360c10 | 0x31c | 1 | uses "swim move miss" | string in the body |
| 0x7000360f2c | 0xe4 | 3 | uses "Post-tag idle" | string in the body |
| 0x7000363320 | 0x190 | 1 | rotates with sinf and cosf then calls f_7000367038 | body read (batch 019) |
| 0x7000365c80 | 0x590 | 2 | uses "temp tag" | string in the body |
| 0x7000366210 | 0x69c | 2 | uses "Pre-tag idle" | string in the body |
| 0x7000368360 | 0x1498 | 3 | uses "working" | string in the body |
| 0x70003698e4 | 0x18c | 1 | computes heading with atan2f over +0xc038 state | body read (batch 019) |
| 0x7000369a70 | 0x1a80 | 2 | uses "Working" | string in the body |
| 0x700036b4f0 | 0x81c | 1 | uses "Working" | string in the body |
| 0x700036bd0c | 0x234 | 1 | initialises 0xc361 bytes and stores a word at +0x18 | body read (batch 019) |
| 0x700036d2ec | 0x174 | 2 | allocates and zeroes a vector via MemAlign and memset | body read (batch 019) |
| 0x700036d5d0 | 0xe0 | 1 | grows a vector: MemAlign then f_70003747d0 | body read (batch 019) |
| 0x700036d91c | 0x3a4 | 1 | uses "working tag ring" | string in the body |
| 0x700036dcc0 | 0x1080 | 1 | uses "Working running tag ring" | string in the body |
| 0x7000371a94 | 0x1fc | 1 | uses "bobbled tag pickup" | string in the body |
| 0x7000371c90 | 0x9d0 | 1 | uses "Setup catch branch trans" | string in the body |
| 0x7000373a40 | 0x434 | 1 | uses "Cancel tag ring" | string in the body |
| 0x7000373e74 | 0x618 | 3 | uses "Working tag ring" | string in the body |
| 0x70003746a0 | 0x130 | 1 | vector reserve via MemAlign and f_70003747d0 | body read (batch 019) |
| 0x70003747d0 | 0x14 | 2 | uses "vector" | string in the body |
| 0x70003749c0 | 0x38c | 1 | array assignment using memmove | body read (batch 019) |
| 0x7000374d4c | 0x14 | 1 | uses "vector" | string in the body |
| 0x7000374e04 | 0x14 | 1 | uses "vector" | string in the body |
| 0x7000377230 | 0xce0 | 1 | uses "Pre-catch" | string in the body |
| 0x7000377f70 | 0x4d0 | 1 | uses "Working" | string in the body |
| 0x7000378440 | 0xa0 | 1 | creates the object held at +0x9f0 and tail-forwards to f_70005e6830 | body read (batch 020) |
| 0x70003784e0 | 0x80 | 1 | releases the +0x9f0 object via f_70005e69d0 then operator delete | body read (batch 020) |
| 0x7000378c64 | 0x29c | 11 | copies a 0xa0-byte record then runs two catch update paths | body read (batch 020) |
| 0x7000379ea0 | 0x14d0 | 5 | uses "Canned catch" | string in the body |
| 0x700037db00 | 0x18d4 | 2 | uses "Catcher to-ready trans" | string in the body |

</details>
<details>
<summary>0x7000380000 – 0x70003bffff · 58 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| 0x7000384a60 | 0x8c0 | 2 | uses "Throw" | string in the body |
| 0x7000385a04 | 0x7dc | 2 | uses "Working" | string in the body |
| 0x7000386640 | 0x1290 | 2 | uses "Pre-canned-catch duration idle" | string in the body |
| 0x7000387ca8 | 0x328 | 1 | uses "Pre-throw idle" | string in the body |
| 0x7000387fd0 | 0x410 | 1 | uses "Post-throw trans to idle" | string in the body |
| 0x70003883e0 | 0xa30 | 1 | clears a struct with memset then runs effect handlers f_7001657330/f_700168940c | body read (batch 020) |
| 0x70003892d4 | 0x37c | 1 | uses "Replacing catch %d with low catch %d. " | string in the body |
| 0x700038a97c | 0x854 | 1 | uses "Working catch ring" | string in the body |
| 0x700038b57c | 0x1690 | 1 | uses "Deflection catch" | string in the body |
| 0x700038e04c | 0x12e4 | 1 | uses "Working catch ring" | string in the body |
| 0x700038f470 | 0x284 | 1 | copies a record and calls f_70013f82b8 then f_7000378c64 | body read (batch 020) |
| 0x70003915c8 | 0x198 | 7 | checks canned catch f_7000379ea0 then dispatches catch work with memcpy | body read (batch 020) |
| 0x7000391bb0 | 0x580 | 1 | uses "#*1F" | string in the body |
| 0x7000392604 | 0x2c | 0 | destructor calling f_7000392388 then releasing the object | body read (batch 020) |
| 0x7000392fbc | 0x5ec | 2 | uses "throw re-direct throw ring" | string in the body |
| 0x70003947b0 | 0x12c | 1 | copies the object and calls f_7001439ea4 then f_7000393e20 | body read (batch 020) |
| 0x7000396960 | 0x1e0 | 1 | inserts into the +0x80 buffer using memmove to shift elements | body read (batch 020) |
| 0x700039ebf0 | 0x1b0 | 2 | memsets 0x1818 bytes at +0x70 and clears +0x20a8 | body read (batch 020) |
| 0x700039f398 | 0x4d4 | 2 | uses "working throw ring" | string in the body |
| 0x700039fb90 | 0x7e0 | 2 | uses "Predictive target ring" | string in the body |
| 0x70003a0410 | 0xfe0 | 4 | uses "working throw ring" | string in the body |
| 0x70003a1610 | 0x3fc | 7 | uses "Working throw Ring" | string in the body |
| 0x70003a1a0c | 0x29c | 5 | uses "Working catch ring" | string in the body |
| 0x70003a2360 | 0x1418 | 3 | uses "Predicted catch" | string in the body |
| 0x70003a388c | 0x34 | 1 | allocates 0x2170 bytes and constructs it with f_700039eb1c | body read (batch 020) |
| 0x70003a38c0 | 0x18 | 1 | clears the owner slot and frees the object | body read (batch 020) |
| 0x70003a3a00 | 0x44 | 1 | resets a 0x20b0-byte block at +0x40 under the guard | body read (batch 020) |
| 0x70003a3a50 | 0x48 | 1 | creates the +0xf20 singleton via f_70003a388c | body read (batch 020) |
| 0x70003a3a98 | 0x3c | 1 | destroys the +0xf20 singleton then frees it | body read (batch 020) |
| 0x70003a4714 | 0x2e0 | 5 | uses "TIY Throw ring" | string in the body |
| 0x70003a49f4 | 0x24c | 1 | uses "Pre-pending catch idle" | string in the body |
| 0x70003a5350 | 0x9f4 | 1 | uses "Pre-pending catch idle" | string in the body |
| 0x70003a6af0 | 0x3e0 | 3 | uses "Working ring" | string in the body |
| 0x70003a6f90 | 0x480 | 1 | uses "Working Ring" | string in the body |
| 0x70003a7410 | 0x53c | 1 | uses "Working Ring" | string in the body |
| 0x70003a7b98 | 0x10c | 1 | allocates from the thread-local pool and tail-calls f_70005e6830 | body read (batch 020) |
| 0x70003a7ca4 | 0xe8 | 1 | destroys the +0x3b8 listener with f_70005e69d0 then frees | body read (batch 020) |
| 0x70003a8140 | 0x7f0 | 0 | uses "Error: Motion %d has feet too far from current foot location to use an" | string in the body |
| 0x70003a8aa0 | 0x170 | 0 | uses "Avg pre-pitch drift: %.2f   Max Drift: %.2f " | string in the body |
| 0x70003aa348 | 0x2c | 0 | vtable slot 11: computes powf(3.0, x) minus 1.0 | body read (batch 021) |
| 0x70003aac20 | 0x40 | 3 | memcpy 0x450 bytes and rewrites masked flag at +0x38 | body read (batch 021) |
| 0x70003aae44 | 0x48 | 1 | allocates 0x37850-byte object, sets vtable +0xb98, calls f_70003ab228 | body read (batch 021) |
| 0x70003ab058 | 0x30 | 0 | destructor: sets vtable, calls f_70003ab788 then frees | body read (batch 021) |
| 0x70003ab204 | 0x24 | 0 | destructor: calls f_70003ab0f4 then frees | body read (batch 021) |
| 0x70003ab788 | 0x354 | 3 | destructor clearing vtable, freeing and calling f_70003aeef8 | body read (batch 021) |
| 0x70003abadc | 0x24 | 0 | deleting destructor: calls f_70003ab788 then frees | body read (batch 021) |
| 0x70003abb00 | 0x10a0 | 1 | large init: memset then builds sub-objects via f_70003b12a8 | body read (batch 021) |
| 0x70003ad170 | 0x1d0 | 1 | memset clear then releases handles through f_70005e69d0 | body read (batch 021) |
| 0x70003ad340 | 0x3bc | 2 | copies and rebuilds a descriptor list calling f_70003ad6fc | body read (batch 021) |
| 0x70003aeefc | 0x13c | 2 | copies descriptor, calls f_700135fec0 and f_700136f790 | body read (batch 021) |
| 0x70003af038 | 0x44 | 2 | memset 0x1000 bytes at +0x50 and zero the header | body read (batch 021) |
| 0x70003af080 | 0x120 | 2 | clears 0x1000 bytes then rebuilds via f_70003af1a0 | body read (batch 021) |
| 0x70003af4d0 | 0x580 | 1 | large builder with memset that returns 1 | body read (batch 021) |
| 0x70003afc30 | 0x214 | 2 | copies descriptors and calls f_70003afe44 | body read (batch 021) |
| 0x70003b09e0 | 0x150 | 2 | computes an angle with acosf from a normalised dot product | body read (batch 021) |
| 0x70003b12a8 | 0x80 | 2 | tests +0x8==0x17 then memcpy and virtual tail dispatch | body read (batch 021) |
| 0x70003bac38 | 0x134 | 1 | queries three getters, builds an object, then frees it | body read (batch 021) |
| 0x70003bf600 | 0x500 | 2 | uses "/135+" | string in the body |

</details>
<details>
<summary>0x70003c0000 – 0x70003fffff · 210 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| 0x70003c07d0 | 0x20 | 1 | clears the 0x104-stride entry at +0x1f4 via memset | body read (batch 021) |
| 0x70003c07f0 | 0xe0 | 1 | uses "CROSS\AI\RTTS_AHD\" | string in the body |
| 0x70003c08d0 | 0x50 | 1 | memset 0x320 bytes at +0x5d88 then a big rebuild | body read (batch 021) |
| 0x70003c0920 | 0xa5c | 2 | uses "CROSS\AI\RTTS_AHD\" | string in the body |
| 0x70003c137c | 0x48 | 3 | memset 0x5cf8 bytes at +0x4 then calls f_70003c0920 | body read (batch 021) |
| 0x70003c28c0 | 0x112c | 1 | per-record setup with memset over the 0xd48-stride array | body read (batch 021) |
| 0x70003c3bb0 | 0x2d0 | 0 | uses "#$#$#$#$#$ BATTER INCREMENT " | string in the body |
| 0x70003c42a0 | 0x878 | 0 | uses "plate_appearance_id" | string in the body |
| 0x70003c5680 | 0x380 | 1 | uses "Slider settings adjust fatigue.  Setting = %.2f " | string in the body |
| 0x70003c5a00 | 0xec | 1 | uses "Reliever has pitched more than 50 pitches or at least 3 times in the l" | string in the body |
| 0x70003c5f3c | 0x48 | 1 | lazily allocates and constructs the object at +0xdb0 | body read (batch 021) |
| 0x70003c5f84 | 0x3c | 1 | destroys and frees the object at +0xdb0 | body read (batch 021) |
| 0x70003c63e0 | 0x100 | 1 | uses " not enabled for incoming stream. Canceling transition. " | string in the body |
| 0x70003c65e8 | 0x38 | 0 | releases the buffer at +0x8 through f_70005b30e0 | body read (batch 021) |
| 0x70003c9600 | 0xb80 | 1 | large routine: memcpy plus atan2f angle computation | body read (batch 021) |
| 0x70003cba30 | 0x13c | 0 | uses "Speed And Look" | string in the body |
| 0x70003cc110 | 0xfc | 1 | uses "BlendGraphDb::Unpack() was attempted on a file which was not a blend g" | string in the body |
| 0x70003ce038 | 0x1fc | 1 | uses "BAD ANIM!!!! LET A PROGRAMMER KNOW HOW TO REPRODUCE THIS!!!!" | string in the body |
| 0x70003d0838 | 0x80 | 1 | constructs music object, naming it via f_70003e2400 and f_70003d4110 | body read (batch 022) |
| 0x70003d08c8 | 0x5c | 5 | uses "Music" | string in the body |
| 0x70003d09b4 | 0x398 | 0 | uses "MUSIC" | string in the body |
| 0x70003d0d60 | 0x1d4 | 1 | uses "Audio\MUSIC.MRK" | string in the body |
| 0x70003d0f34 | 0xb0 | 0 | manual stop path moving fade state to WAITIN | body read (batch 022) |
| 0x70003d0fe4 | 0x47c | 0 | stops pending manual sounds in a loop until none | body read (batch 022) |
| 0x70003d15a4 | 0x40 | 0 | uses "MLBAudio_FE" | string in the body |
| 0x70003d15e4 | 0x228 | 0 | uses "SL_EXIT_STOP_ALL" | string in the body |
| 0x70003d180c | 0x168 | 0 | opens Audio bank by name and sets state 3 | body read (batch 022) |
| 0x70003d1974 | 0x174 | 0 | stops sound when request byte +0x1 set and state 3 | body read (batch 022) |
| 0x70003d1c48 | 0x1f4 | 0 | handles fade request value 2 by moving to WAITIN | body read (batch 022) |
| 0x70003d1eec | 0x38 | 0 | uses "MLBAudio_FE No Music" | string in the body |
| 0x70003d1f24 | 0x130 | 0 | handles command 0x298 with flag 1 by issuing stop | body read (batch 022) |
| 0x70003d263c | 0xf8 | 1 | uses "Audio\%s.bnk" | string in the body |
| 0x70003d2ca4 | 0x640 | 6 | uses "PA Music Boost" | string in the body |
| 0x70003d3370 | 0x30 | 2 | uses "MLBAudio_FE" | string in the body |
| 0x70003d33e0 | 0xb4 | 7 | clamps index x1 to 1 and issues stop | body read (batch 022) |
| 0x70003d34b0 | 0x2ec | 0 | uses "PA Music Boost" | string in the body |
| 0x70003d3800 | 0x3e8 | 1 | parses a SCRIPT string to start a jukebox song | body read (batch 022) |
| 0x70003d3bf8 | 0x1c | 0 | uses "AuditionEditTaskClass" | string in the body |
| 0x70003d4110 | 0x28 | 16 | uses "(none)" | string in the body |
| 0x70003d4170 | 0xc8 | 1 | uses "ARTIST_NAME" | string in the body |
| 0x70003d45b0 | 0x3b0 | 4 | uses "Jukebox Song" | string in the body |
| 0x70003d4a1c | 0x88 | 1 | uses "%d:%02d:%02d.%02d" | string in the body |
| 0x70003d4aa4 | 0xc0 | 1 | uses "%d:%02d.%02d" | string in the body |
| 0x70003d66b0 | 0x90 | 1 | uses "[Refreshing Thread Value] " | string in the body |
| 0x70003dd348 | 0x98 | 0 | uses "<SKAT>" | string in the body |
| 0x70003dd3e0 | 0x34 | 0 | uses "ASSERTION FAILURE: %s, %s, %s, line: %d " | string in the body |
| 0x70003ddaf0 | 0x1c4 | 1 | uses "ames in last interleave group. Try changing -il option. %s " | string in the body |
| 0x70003ddcb4 | 0x128 | 50 | uses "%010d, Manual Stop: Issuing stop request to audio system. " | string in the body |
| 0x70003dde10 | 0x934 | 2 | uses "%010d, Manual Stop: Issuing stop request to audio system. " | string in the body |
| 0x70003de940 | 0xd0 | 0 | uses "%010d, Releasing stream (continuing) " | string in the body |
| 0x70003dea10 | 0xa4 | 0 | uses "%010d, Sound finished " | string in the body |
| 0x70003dead0 | 0x744 | 2 | uses "%s%d.%s" | string in the body |
| 0x70003df214 | 0x170 | 0 | uses "Audio is running out of stream handles. Please alert! " | string in the body |
| 0x70003df384 | 0x110 | 0 | uses "%010d, 989snd failed to start queued stream! " | string in the body |
| 0x70003df4b8 | 0x14c | 48 | uses "%010d, Manual fade: Moving to STATE_WAITING_TO_ISSUE_STOP " | string in the body |
| 0x70003df650 | 0x4ec | 1 | loads the smrk marker resource, then voices via f_70003d556c | body read (batch 022) |
| 0x70003dfb3c | 0xd0 | 1 | uses "smrk" | string in the body |
| 0x70003dfc84 | 0x7c | 1 | verifies SM magic bytes and stores record at +0x440 | body read (batch 022) |
| 0x70003e0960 | 0xf50 | 1 | uses "SKAT_Umpire_Distance" | string in the body |
| 0x70003e1b10 | 0x38 | 0 | finalizes the mutex at +0x8 when the +0x0 flag is set | body read (batch 023) |
| 0x70003e1b48 | 0x38 | 1 | finalizes the mutex at +0x8 then calls f_70003d3d70 | body read (batch 023) |
| 0x70003e1b80 | 0x68 | 1 | uses "SKAT" | string in the body |
| 0x70003e1bf0 | 0x14 | 4 | locks the mutex at +0x8 when the +0x0 flag is set | body read (batch 023) |
| 0x70003e1c04 | 0x14 | 4 | unlocks the mutex at +0x8 when the +0x0 flag is set | body read (batch 023) |
| 0x70003e1c90 | 0x70 | 2 | clears +0x4c0/+0x4e0/+0x4f0 then strcpy's x1 into +0x4e0 | body read (batch 023) |
| 0x70003e1d00 | 0x34 | 4 | copies x1 into +0x4e0 via strcpy and zeroes +0x508 | body read (batch 023) |
| 0x70003e1db8 | 0x1c | 0 | uses "SKAT_MLB" | string in the body |
| 0x70003e1e5c | 0x24 | 0 | uses "ASSERTION FAILURE: %s, %s, %s, line: %d " | string in the body |
| 0x70003e1e80 | 0x74 | 0 | vtable slot 13: formats a log line with vsprintf | body read (batch 023) |
| 0x70003e1ff0 | 0x284 | 18 | uses "Audio Marker Pool" | string in the body |
| 0x70003e22e0 | 0x84 | 0 | vtable slot 7: formats a log line with vsprintf | body read (batch 023) |
| 0x70003e2364 | 0x74 | 1 | vtable slot 6: formats a log line with vsprintf | body read (batch 023) |
| 0x70003e23dc | 0x24 | 0 | vtable slot 1 destructor: calls f_70003d4e8c then frees this | body read (batch 023) |
| 0x70003e2400 | 0x64 | 1 | uses "SKAT_Music" | string in the body |
| 0x70003e2620 | 0xc8 | 1 | uses "<SCRIPT>" | string in the body |
| 0x70003e2800 | 0x490 | 1 | uses "tempted!  Bad event sent" | string in the body |
| 0x70003e2c90 | 0x800 | 4 | uses "Addr     Size     Handle   Track " | string in the body |
| 0x70003e35f0 | 0xb0 | 2 | formats an assertion message into a stack buffer with vsnprintf | body read (batch 023) |
| 0x70003e36a0 | 0xe4 | 0 | uses "An assertion fired in: %s @ line: %d " | string in the body |
| 0x70003e3784 | 0x118 | 2 | uses "Master Ambi" | string in the body |
| 0x70003e389c | 0x24c | 1 | Bink video code | strings name the library |
| 0x70003e3ae8 | 0x23c | 1 | SCREAM audio code | strings name the library |
| 0x70003e3d24 | 0x16c | 1 | SCREAM audio code | strings name the library |
| 0x70003e3e90 | 0x19c | 0 | when x6 equals 1, memcpy's the block and calls f_7001b2d150 | body read (batch 023) |
| 0x70003e402c | 0x334 | 9 | builds the NSW sound bank path behind a __cxa_guard once-init | body read (batch 023) |
| 0x70003e4360 | 0x140 | 0 | SCREAM audio code | strings name the library |
| 0x70003e44b0 | 0x80 | 0 | switches on x2 values 6/0x11/0x12 calling SCREAM ambience helpers | body read (batch 023) |
| 0x70003e4534 | 0x16c | 1 | uses "Discrete 6-channel surround sound output mode" | string in the body |
| 0x70003e46a0 | 0x120 | 0 | uses "NSW\" | string in the body |
| 0x70003e4b60 | 0x1d0 | 0 | uses "NSW\" | string in the body |
| 0x70003e4d50 | 0x10 | 0 | tail-calls the AsyncOp executor tick f_7001b426d0 | body read (batch 023) |
| 0x70003e4dac | 0xc4 | 1 | resets the SCREAM voice block at +0xbf0 via f_7001aa21b0 | body read (batch 023) |
| 0x70003e4e70 | 0x178 | 5 | uses "NSW\" | string in the body |
| 0x70003e50dc | 0x20 | 1 | if the field at +0xb9c equals 4, tail-calls f_7001aa2350 | body read (batch 023) |
| 0x70003e56bc | 0x5c | 8 | starts a manual fade on the cue at +0x18 | body read (batch 023) |
| 0x70003e5718 | 0x48 | 1 | issues a manual stop on the cue at +0x18 | body read (batch 023) |
| 0x70003e57d0 | 0x64 | 3 | uses "SKAT_PXP" | string in the body |
| 0x70003e5894 | 0x298 | 0 | uses "<FILEPATH> - (" | string in the body |
| 0x70003e5c94 | 0x38 | 0 | frees the +0x8 pointer and clears the pair at +0x0 | body read (batch 023) |
| 0x70003e5ccc | 0x18 | 0 | frees the list head at +0x0 and unlinks it | body read (batch 023) |
| 0x70003e5ce4 | 0x18 | 1 | uses "SoundMan" | string in the body |
| 0x70003e5d00 | 0x4c0 | 2 | SCREAM audio code | strings name the library |
| 0x70003e64f8 | 0x748 | 1 | uses "Sound Effects" | string in the body |
| 0x70003e6c40 | 0x1c4 | 0 | uses "Loading Screen Fade Out" | string in the body |
| 0x70003e6e04 | 0x130 | 2 | uses "Fade_Handler_Fade_Out_075_Seconds" | string in the body |
| 0x70003e6f34 | 0x5c | 0 | fade-handler state machine on LD32[x1], values 1 and 2 | body read (batch 023) |
| 0x70003e6fac | 0xb4 | 0 | Bink video code | strings name the library |
| 0x70003e70fc | 0x294 | 0 | uses "MUS_RTTS_Awards" | string in the body |
| 0x70003e76c0 | 0xd3c | 4 | uses "Mobile Song Buffer" | string in the body |
| 0x70003e8414 | 0x10c | 1 | uses "../CROSS/Stadiums/Audio/%s/AudioEmitter.bin" | string in the body |
| 0x70003e8520 | 0x1b0 | 1 | uses "Mobile Song Buffer" | string in the body |
| 0x70003e8974 | 0x41c | 4 | uses "Rain Intensity" | string in the body |
| 0x70003e91a4 | 0x130 | 1 | enters the Sound Effects group and tail-calls f_7000000f10 | body read (batch 023) |
| 0x70003e92d4 | 0x20 | 16 | uses "%s Warning: Uninitialized SKAT parameter!!! - eventID: %d, parameter, " | string in the body |
| 0x70003e94a0 | 0x354 | 2 | drains the audio: SCREAM calls plus usleep | body read (batch 023) |
| 0x70003e97f4 | 0x78 | 14 | returns a SCREAM voice handle, else 0 | body read (batch 023) |
| 0x70003e986c | 0x54 | 1 | starts the 0.5-second fade handler with id 0x29a | body read (batch 023) |
| 0x70003e9ba0 | 0x310 | 1 | builds a movie path string with strlen, new, memcpy, memchr | body read (batch 023) |
| 0x70003ea07c | 0x54 | 1 | uses "Audio\UTILITY.bnk" | string in the body |
| 0x70003ea398 | 0x188 | 2 | computes emitter angles with acosf and atan2f | body read (batch 023) |
| 0x70003ea66c | 0x220 | 1 | uses "AudioUnlockables" | string in the body |
| 0x70003ea88c | 0x320 | 2 | uses "AudioUnlockables" | string in the body |
| 0x70003eabac | 0x38c | 2 | uses "AudioUnlockables" | string in the body |
| 0x70003eb024 | 0x24 | 0 | vtable slot 1 destructor: f_70003eb020 then frees this | body read (batch 023) |
| 0x70003eb048 | 0x2c | 2 | copies a 16-byte sound name into +0x28 via strncpy | body read (batch 023) |
| 0x70003eb158 | 0xa8 | 0 | vtable slot 2: clears 0x258 bytes and frees the +0x40 handle | body read (batch 023) |
| 0x70003eb200 | 0xd4 | 18 | checks slot x0 at most 0xe then starts a SCREAM sound | body read (batch 023) |
| 0x70003eb2d4 | 0xd0 | 7 | same slot check at most 0xe, starts a SCREAM sound of 0xa0 | body read (batch 023) |
| 0x70003eb3a4 | 0xcc | 1 | same slot check at most 0xe, starts a SCREAM sound of 0xa0 | body read (batch 023) |
| 0x70003eb470 | 0xec | 5 | same slot check at most 0xe, starts a SCREAM sound | body read (batch 023) |
| 0x70003eb55c | 0xe0 | 6 | same slot check at most 0xe, starts a SCREAM sound | body read (batch 023) |
| 0x70003eb63c | 0xfc | 1 | same slot check at most 0xe, starts a SCREAM sound | body read (batch 023) |
| 0x70003eb738 | 0xe0 | 1 | slot check at most 0xe then tails f_7001aa2cd0 and f_7001aa2c30 | body read (batch 023) |
| 0x70003eb9a4 | 0x6c | 1 | validates size at most 0x200 then memcpy's and tail-calls f_70003eba10 | body read (batch 023) |
| 0x70003eba10 | 0x5b0 | 2 | large crowd update: SCREAM call plus f_70003eb818 and f_70018c16b0 | body read (batch 023) |
| 0x70003ec564 | 0x51c | 2 | vtable slot 5: large crowd-audio update with SCREAM calls | body read (batch 023) |
| 0x70003ece90 | 0x48 | 1 | uses "UmpireBaseAudio" | string in the body |
| 0x70003ed074 | 0x30 | 0 | issues a manual stop on the sub-object at +0x58 | body read (batch 023) |
| 0x70003ed0a4 | 0x80 | 0 | uses "Safe" | string in the body |
| 0x70003ed124 | 0xc8 | 0 | uses "Hit By Pitch" | string in the body |
| 0x70003ed380 | 0xa4 | 0 | uses "Audio\UMPIRE.MRK" | string in the body |
| 0x70003ed500 | 0x24 | 0 | vtable slot 1 destructor: f_70003d4e8c then frees this | body read (batch 023) |
| 0x70003ed5a0 | 0x48 | 1 | uses "PA_Announcer" | string in the body |
| 0x70003ed690 | 0x118 | 0 | loads the PA_ADRI.MRK marker file and stores the flag at +0x538 | body read (batch 023) |
| 0x70003ed7a8 | 0x268 | 1 | uses "Audio\PA_ADRI.MRK" | string in the body |
| 0x70003ee2ec | 0x34 | 0 | fades the sub-object at +0x8 to 1.0 via f_70003df4b8 | body read (batch 023) |
| 0x70003ee550 | 0x48 | 0 | stops the cue at +0x8 when the +0x538 flag is set | body read (batch 023) |
| 0x70003ee67c | 0x18 | 1 | issues a manual stop when the +0x538 flag is set | body read (batch 023) |
| 0x70003ee694 | 0x34 | 9 | restarts the fade to 1.0 on the cue at +0x8 | body read (batch 023) |
| 0x70003eea70 | 0x224 | 2 | uses "ReloadSaveData" | string in the body |
| 0x70003eec94 | 0x120 | 6 | uses "PA_SAVE.BIN" | string in the body |
| 0x70003eee74 | 0x24 | 0 | vtable slot 1 destructor: f_70003d4e8c then frees this | body read (batch 023) |
| 0x70003eef1c | 0x24 | 0 | vtable slot 1 destructor: f_70003d4e8c then frees this | body read (batch 023) |
| 0x70003ef1a0 | 0x24 | 0 | vtable slot 1 destructor: f_70003d4e8c then frees this | body read (batch 023) |
| 0x70003ef7a8 | 0x84 | 0 | destructor: clears the +0x770 block then frees this | body read (batch 023) |
| 0x70003ef910 | 0x24 | 0 | vtable slot 1 destructor: f_70003d4e8c then frees this | body read (batch 023) |
| 0x70003ef934 | 0x64 | 1 | uses "SKAT_PGPXPPG" | string in the body |
| 0x70003efa1c | 0x230 | 0 | uses "<FILEPATH> - (" | string in the body |
| 0x70003efd0c | 0xbc | 2 | reallocates the buffer held at +0x40 with new[] and free | body read (batch 023) |
| 0x70003efdf0 | 0x390 | 8 | large camera build: allocates arrays and resolves entries via f_70003f1ad8 | body read (batch 023) |
| 0x70003f0180 | 0x80c | 2 | uses "ALERT: Context at (%3.3f,%3.3f,%3.3f) is %s (%u) " | string in the body |
| 0x70003f09c0 | 0x1e0 | 1 | camera context update reaching the f_70003f0180 ALERT diagnostic | body read (batch 023) |
| 0x70003f1428 | 0x48 | 1 | allocates and constructs a CameraCore at +0x278 | body read (batch 023) |
| 0x70003f1470 | 0xc4 | 1 | uses "CameraCore" | string in the body |
| 0x70003f15b0 | 0x24 | 0 | destructor: f_70003f1534 then frees this | body read (batch 023) |
| 0x70003f1650 | 0x68 | 2 | builds a CAMERAS/%s.CAM path via strncpy and f_70003f2310 | body read (batch 023) |
| 0x70003f18f0 | 0x1e8 | 1 | reallocates an array with operator new[] and free, copies entries | body read (batch 023) |
| 0x70003f1bb0 | 0x390 | 1 | uses "Warning! Could NOT find a qualified Camera" | string in the body |
| 0x70003f1f40 | 0x1cc | 2 | divides x1 by the stride at x0 and reallocates with new[] | body read (batch 023) |
| 0x70003f212c | 0x74 | 1 | frees the buffer at +0x30 when the +0x2c count is nonzero | body read (batch 023) |
| 0x70003f21a0 | 0xdc | 2 | frees the header-adjusted array at +0x38 and clears it | body read (batch 023) |
| 0x70003f227c | 0x94 | 1 | reallocates the buffer owned by +0x8 with new[] and free | body read (batch 023) |
| 0x70003f2310 | 0xa50 | 2 | uses "$(PLATFORM)/CAMERAS/%s.CAM" | string in the body |
| 0x70003f2de0 | 0x138 | 1 | memsets a record then runs the playlist setup helpers | body read (batch 023) |
| 0x70003f2fb8 | 0x118 | 1 | uses "Game Camera" | string in the body |
| 0x70003f3580 | 0x24 | 0 | destructor: calls f_700119dc40 then frees this | body read (batch 024) |
| 0x70003f38dc | 0x24 | 0 | destructor: calls f_70003f3890 then frees this | body read (batch 024) |
| 0x70003f3fe8 | 0x454 | 6 | uses "SetView" | string in the body |
| 0x70003f443c | 0x318 | 1 | uses "transition" | string in the body |
| 0x70003f4c60 | 0x68 | 2 | frees buffer at +0x40 when flag +0x38 is set | body read (batch 024) |
| 0x70003f4e04 | 0x344 | 3 | uses "Could not play playlist because the batter isn't left-handed " | string in the body |
| 0x70003f5ad8 | 0xe0 | 0 | vtable slot 4: computes sinf curve into +0x10/+0x14 | body read (batch 024) |
| 0x70003f5be0 | 0xe4 | 0 | vtable slot 4: sinf and pow curve, writes +0x24 | body read (batch 024) |
| 0x70003f5da4 | 0x15c | 0 | vtable slot 4: sinf/powf curve from +0x18, frees temporaries | body read (batch 024) |
| 0x70003f622c | 0x24 | 0 | destructor: calls f_70003f6228 then frees this | body read (batch 024) |
| 0x70003f6790 | 0x24 | 0 | destructor: calls f_70003f674c then frees this | body read (batch 024) |
| 0x70003f6ab4 | 0x2c | 0 | destructor: calls f_70003f6ab0 then frees this | body read (batch 024) |
| 0x70003f71cc | 0x24 | 0 | destructor: calls f_70003f7170 then frees this | body read (batch 024) |
| 0x70003f7bcc | 0x60 | 5 | wraps angle into range using fmodf | body read (batch 024) |
| 0x70003f7c2c | 0x70 | 1 | wraps with fmodf then scales by 0.0173 | body read (batch 024) |
| 0x70003f7c9c | 0x70 | 10 | wraps with fmodf and scales by 57.25 | body read (batch 024) |
| 0x70003f7d28 | 0x1e8 | 17 | computes heading from +0x0/+0x8 using atan2f | body read (batch 024) |
| 0x70003f7f10 | 0x194 | 22 | evaluates spline angle via fmodf, cosf and sinf | body read (batch 024) |
| 0x70003f80e0 | 0x24 | 0 | vtable destructor: calls f_70003f80dc then frees this | body read (batch 024) |
| 0x70003f8644 | 0x24 | 0 | vtable destructor: calls f_70003f8640 then frees this | body read (batch 024) |
| 0x70003f9738 | 0x24 | 0 | vtable destructor: calls f_70003f9734 then frees this | body read (batch 024) |
| 0x70003f9a98 | 0x24 | 0 | vtable destructor: calls f_70003f9a94 then frees this | body read (batch 024) |
| 0x70003f9ff8 | 0x9d0 | 2 | large camera matrix build with sinf/cosf and f_70003f7c2c | body read (batch 024) |
| 0x70003fa9c8 | 0x78c | 1 | large angle solver gated on byte +0x8, uses asinf | body read (batch 024) |
| 0x70003fb160 | 0x360 | 2 | builds hash map of Vec3 entries using operator new | body read (batch 024) |
| 0x70003fb4c0 | 0x70 | 0 | walks list at +0x10, freeing nodes | body read (batch 024) |
| 0x70003fb530 | 0x380 | 1 | hash table rehash: __next_prime then f_70003fb8b0 | body read (batch 024) |
| 0x70003fb8b0 | 0x260 | 1 | allocates aligned bucket array, throws on misalignment | body read (batch 024) |
| 0x70003fbb10 | 0x380 | 2 | hash table rehash: __next_prime then f_70003fbe90 | body read (batch 024) |
| 0x70003fbe90 | 0x260 | 1 | allocates aligned bucket array, tail f_70003fc0f0 | body read (batch 024) |
| 0x70003fc44c | 0x64 | 2 | loads DraftModifiers.xml, sets ids 0x13 at +0xc40/+0xc48 | body read (batch 024) |
| 0x70003fc4b0 | 0x520 | 1 | uses "frontend//rtts//DraftModifiers.xml" | string in the body |
| 0x70003fc9d0 | 0xae0 | 1 | memsets 0x1600 bytes then loads RTTS data | body read (batch 024) |
| 0x70003fd558 | 0x290 | 1 | validates player position, reports via f_70006ac344 | body read (batch 024) |
| 0x70003fd900 | 0xdc | 1 | reads player slot +0x38, validates, error via f_70006ac344 | body read (batch 024) |

</details>
<details>
<summary>0x7000400000 – 0x700043ffff · 62 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| 0x7000401450 | 0x1e68 | 1 | uses "College equipment reward type (college %d): %d " | string in the body |
| 0x700040353c | 0xc4 | 1 | clears 0x240 bytes, formats game time and teams, calls f_70004046f0 | body read (batch 025-a) |
| 0x7000403600 | 0x10f0 | 2 | uses "gameTime: %s, homeTeam: %s, awayTeam: %s " | string in the body |
| 0x70004048d4 | 0x7c | 1 | fills match header then calls f_7000404ca0 and f_700075aaac | body read (batch 025-a) |
| 0x700040876c | 0x94 | 2 | loads Colleges.xml via f_7000408800 and clears college fields | body read (batch 025-a) |
| 0x7000408800 | 0x21d4 | 1 | uses "frontend//rtts//Colleges.xml" | string in the body |
| 0x700040aae4 | 0x1a4 | 1 | validates highschool team id, warns via f_700040cd68 | body read (batch 025-a) |
| 0x700040b190 | 0xba0 | 2 | highschool record builder, warns then tail-calls f_7000408754 | body read (batch 025-a) |
| 0x700040c920 | 0x3e8 | 2 | uses "position_player_duty" | string in the body |
| 0x700040cd68 | 0x3c | 2 | uses "WARNING: Invalid highschool team, defaulting to invalid HS region." | string in the body |
| 0x700040cf30 | 0x410 | 2 | logs name, playstyle, tokens via f_700040d340, tail f_700040be08 | body read (batch 025-a) |
| 0x700040d340 | 0xd10 | 1 | uses "name: %s, playstyle: %s, showTokens: %s " | string in the body |
| 0x700040e050 | 0xec0 | 1 | uses "name: %s, playstyle: %s " | string in the body |
| 0x70004102c0 | 0x628 | 5 | creates player options via f_70004121a0 then f_7000412680 | body read (batch 025-b) |
| 0x7000410950 | 0xdb4 | 3 | uses "user_selected_team" | string in the body |
| 0x70004121a0 | 0x484 | 2 | uses "createplayeroptions" | string in the body |
| 0x7000412800 | 0xac | 1 | compares list at +0x730 against INV_ANON, calls f_7000d254e0 | body read (batch 025-b) |
| 0x70004128ac | 0x44 | 2 | logs item boost via f_70004128f0 then calls f_7000412800 | body read (batch 025-b) |
| 0x70004128f0 | 0xe6c | 1 | uses "itemID: %s, percentBoost: %s, attributesAffectedString: %s " | string in the body |
| 0x70004137f4 | 0x50 | 2 | loads Perks.xml and clears the perk table with memset | body read (batch 025-b) |
| 0x7000413870 | 0x1fc | 1 | uses "frontend//rtts//Perks.xml" | string in the body |
| 0x7000414480 | 0x100 | 5 | index at most 0x3a, calls f_700045808c and f_70004145d0 | body read (batch 025-b) |
| 0x70004145d0 | 0x7e4 | 1 | uses "unlock_criteria_source_id" | string in the body |
| 0x7000414e80 | 0x780 | 1 | uses "plate_appearance_id" | string in the body |
| 0x7000416a40 | 0x100 | 2 | uses "%s: %d%%" | string in the body |
| 0x7000416b40 | 0x94 | 62 | formats a string into the caller buffer with vsnprintf | body read (batch 025-b) |
| 0x7000416bd4 | 0x12c | 2 | uses "%s %d" | string in the body |
| 0x7000417520 | 0x24c8 | 1 | parses frontend/rtts/Perks.xml with atoi, atof and strncpy | body read (batch 026) |
| 0x7000419b30 | 0x620 | 2 | loads goal arrays at +0xd70..+0xd88 and calls Goals.xml loader | body read (batch 026) |
| 0x700041a290 | 0x384 | 1 | uses "frontend//rtts//Goals.xml" | string in the body |
| 0x700041a96c | 0xc4 | 1 | writes attribute 0xd06 on object+0x760, logs failures | body read (batch 026) |
| 0x700041ac20 | 0x74c | 1 | uses "WARNING!!! Attempting to process inactive Goal Type: %d ID: %d. " | string in the body |
| 0x700041c3a8 | 0x9a8 | 4 | uses "evaluation_duration" | string in the body |
| 0x700041cefc | 0x9c | 2 | fetches evaluation record then calls f_700041d824 and duration helper | body read (batch 026) |
| 0x700041d504 | 0x58 | 1 | guarded call to duration helper and f_7000451668 | body read (batch 026) |
| 0x700041df5c | 0x634 | 2 | main RTTS evaluation pass calling f_700041dba0, f_700041d824, f_700041e590 | body read (batch 026) |
| 0x700041e590 | 0x5ec | 1 | uses "evaluation_duration" | string in the body |
| 0x700041eb7c | 0x218 | 1 | uses "WARNING!!! Goal ID: %d trying to be added with %d selectable Goal slot" | string in the body |
| 0x7000421870 | 0x1430 | 1 | parses Goals.xml goal records with atoi and atof | body read (batch 026) |
| 0x7000422ca0 | 0x9e0 | 1 | parses goals with snprintf, atoi, atof then tail-calls f_7000419b1c | body read (batch 026) |
| 0x7000423680 | 0x1108 | 1 | uses "WARNING!!! Invalid stat for Half/Season Goal for Goal ID %d." | string in the body |
| 0x7000424788 | 0x4a8 | 1 | uses "RTTSEndOfYearSummary" | string in the body |
| 0x700042544c | 0x64 | 2 | memsets buffer from field +0xf70 then logs criteria via f_70004254b0 | body read (batch 026) |
| 0x70004254b0 | 0x1830 | 1 | uses "criteria type: %s, comparison: %s, stat: %s, value: %s " | string in the body |
| 0x700042db60 | 0x200 | 2 | rebuilds 0xf3c-byte team table at +0xf98 and logs maxima | body read (batch 026) |
| 0x700042e050 | 0x9f0 | 1 | uses "AA max: %s, AAA max: %s, MLB max %s, minors coeff: %s, MLB coeff: %s, " | string in the body |
| 0x700042ea40 | 0x10d4 | 1 | uses "influence id: %d, level 1: %s, level 2: %s, level 3: %s " | string in the body |
| 0x7000431d1c | 0xd0 | 1 | writes attribute when valid else tail-calls error logger f_700183c0c8 | body read (batch 026) |
| 0x7000433234 | 0x84 | 2 | when flag +0xe1a set, runs player removal path and clears it | body read (batch 026) |
| 0x70004332b8 | 0x64 | 2 | when flag +0xe1b set, runs f_7000436d28 removal and clears it | body read (batch 026) |
| 0x7000434098 | 0x430 | 1 | player swap: attribute 0xd06, f_7000725020, error log f_700073c220 | body read (batch 026) |
| 0x7000436d28 | 0x1dc | 1 | removes player from team, logging via f_70007a77a0 on failure | body read (batch 026) |
| 0x7000437560 | 0x40 | 1 | uses "Initializing RttsPlayerData.." | string in the body |
| 0x7000437610 | 0x80 | 1 | uses "RTTS" | string in the body |
| 0x700043b4a0 | 0xf20 | 2 | uses "D_CR_CNTRCT_OFFR" | string in the body |
| 0x700043c3c0 | 0x970 | 1 | uses "frontend//rtts//MilestoneRewards.xml" | string in the body |
| 0x700043cd30 | 0x280 | 1 | uses "RTTSMilestoneCompletion" | string in the body |
| 0x700043cfb0 | 0x290 | 1 | uses "requiredCount: %s, tokenReward: %s, hofReward: %s " | string in the body |
| 0x700043d240 | 0x70 | 2 | zeros reward counters then loads MilestoneRewards.xml via f_700043c3c0 | body read (batch 027) |
| 0x700043e518 | 0xfc | 3 | triggers client mission for non-negative id, calls f_7000a317ec | body read (batch 027) |
| 0x700043ec60 | 0x520 | 2 | large attribute apply with no-attribute error log | body read (batch 027) |
| 0x700043fe00 | 0x324 | 3 | clears stat block, loads attributes, logs amounts via f_7000441c60 | body read (batch 027) |

</details>
<details>
<summary>0x7000440000 – 0x700047ffff · 204 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| 0x70004410c0 | 0xba0 | 4 | uses "dynamic_source_id" | string in the body |
| 0x7000441c60 | 0x700 | 1 | uses "amount: %s, attribute: %s, desc: %s " | string in the body |
| 0x7000442360 | 0xbf0 | 1 | uses "pitch ID: %s, pitch attr ID: %s, pitch attr starting val: %s " | string in the body |
| 0x7000442f50 | 0xc54 | 1 | uses "pitch ID: %s, velocity cost: %s, pitch movement cost: %s " | string in the body |
| 0x7000443de8 | 0x130 | 3 | applies dynamic_source_id stat via f_7000e23ca0 | body read (batch 027) |
| 0x7000443fec | 0x64 | 1 | awards token progress points through f_7000444050 hook | body read (batch 027) |
| 0x7000444050 | 0x7b8 | 3 | uses "RTTSTokenProgressPointEarned" | string in the body |
| 0x7000444a50 | 0x420 | 1 | uses "#####  FIRST STRIKE PERCENT is %.2f " | string in the body |
| 0x7000445e20 | 0xaa0 | 4 | uses "if_training_session" | string in the body |
| 0x7000448dc0 | 0xc00 | 1 | one-time builds a large heap table with operator new[] and memset | body read (batch 027) |
| 0x700044a8e0 | 0x40 | 1 | uses "ORGANIZATION" | string in the body |
| 0x700044a920 | 0x264 | 1 | uses "s9Amp" | string in the body |
| 0x700044abd0 | 0xe0 | 2 | uses "D_PLR_CNTRCT_BAS" | string in the body |
| 0x700044acc0 | 0x60 | 1 | uses "CHANCE_TO_REJECT" | string in the body |
| 0x700044ad20 | 0x354 | 1 | uses "s9Amp" | string in the body |
| 0x700044b0c0 | 0xd4 | 1 | uses "D_CR_CNTRCT_BAS" | string in the body |
| 0x700044b334 | 0x28 | 5 | zeroes array at +0x5e90 when kind==3, else calls helper | body read (batch 028) |
| 0x700044b660 | 0x40 | 1 | uses "CURRENT" | string in the body |
| 0x700044b6a0 | 0x284 | 1 | large self-recursive record routine calling puts and field helpers | body read (batch 028) |
| 0x700044baf0 | 0x150 | 1 | uses "COLLEGE_INTEREST" | string in the body |
| 0x700044bc40 | 0x1c0 | 1 | uses "s9Amp" | string in the body |
| 0x700044c160 | 0x2f0 | 1 | uses "D_AMATEUR_GAMES" | string in the body |
| 0x700044c460 | 0x60 | 1 | uses "COLLEGE_BRACKET" | string in the body |
| 0x700044c4c0 | 0x340 | 1 | large schedule record routine writing fields and calling puts | body read (batch 028) |
| 0x700044c800 | 0x154 | 1 | uses "D_SCHEDULE_DATA" | string in the body |
| 0x700044ca40 | 0x40 | 1 | uses "DATA" | string in the body |
| 0x700044ca80 | 0x254 | 1 | serialises record fields, tagging 64-bit value at +0x30 | body read (batch 028) |
| 0x700044cd20 | 0x60 | 1 | uses "COOL_DOWN" | string in the body |
| 0x700044cd80 | 0x2d4 | 1 | serialises fields then formats 0x20 bytes at +0x2e0 | body read (batch 028) |
| 0x700044d070 | 0x40 | 1 | uses "NUM_OFF_CNTRCTS" | string in the body |
| 0x700044d0b0 | 0x290 | 1 | contract-offer record routine with puts and field helpers | body read (batch 028) |
| 0x700044d340 | 0x118 | 1 | uses "D_CR_CNTRCT_OFFR" | string in the body |
| 0x700044d590 | 0x70 | 1 | uses "ABS_RESOLVED" | string in the body |
| 0x700044d600 | 0x1c0 | 1 | uses "s9Amp" | string in the body |
| 0x700044d890 | 0x70 | 1 | uses "CAREER_PTCHR_CNT_STATS" | string in the body |
| 0x700044d900 | 0x1b0 | 1 | batter-count-status record routine with puts and field writers | body read (batch 028) |
| 0x700044dac0 | 0x3c0 | 1 | uses "D_C_BTR_CNT_STS" | string in the body |
| 0x700044e050 | 0x40 | 1 | uses "EQUIPMENT_IDS" | string in the body |
| 0x700044e090 | 0x284 | 1 | large self-recursive record routine calling puts and writers | body read (batch 028) |
| 0x700044e400 | 0x60 | 1 | uses "FACESCAN_GUID" | string in the body |
| 0x700044e460 | 0x2d4 | 1 | record routine over many f_7000df0* field helpers and puts | body read (batch 028) |
| 0x700044e7d0 | 0x1c | 1 | zeroes record then copies at most 0x27 bytes | body read (batch 028) |
| 0x700044e7ec | 0x24 | 1 | copies 0x20 bytes into field at +0x10 after clearing | body read (batch 028) |
| 0x700044e820 | 0x360 | 1 | uses "NUM_GOAL_SLOTS" | string in the body |
| 0x700044eb80 | 0x1c0 | 1 | uses "s9Amp" | string in the body |
| 0x700044ef90 | 0x1b90 | 1 | uses "D_GOALS_DATA" | string in the body |
| 0x7000452880 | 0x70 | 1 | uses "SUCCESS" | string in the body |
| 0x70004528f0 | 0x334 | 1 | large record routine with puts plus five field helpers | body read (batch 028) |
| 0x7000452c90 | 0xc0 | 1 | uses "FLOAT_DATA" | string in the body |
| 0x7000452d50 | 0x1c0 | 1 | uses "s9Amp" | string in the body |
| 0x7000453060 | 0x60 | 1 | uses "NUM_HIGHLIGHTS" | string in the body |
| 0x70004530c0 | 0x2e0 | 1 | highlight-data record routine with puts and field writers | body read (batch 028) |
| 0x7000453480 | 0x160 | 1 | uses "D_HIGHLIGHT_DATA" | string in the body |
| 0x70004535f0 | 0x1f0 | 1 | uses "CR_PLYR_OWNS_REC" | string in the body |
| 0x70004537e0 | 0x1c0 | 1 | uses "s9Amp" | string in the body |
| 0x7000453c00 | 0x200 | 1 | uses "D_PITCHER_STATS" | string in the body |
| 0x7000453e00 | 0xb60 | 1 | very large constructor memsetting regions at +0x5fd8 and +0x18 | body read (batch 028) |
| 0x7000454960 | 0x150 | 2 | constructor clearing object bytes and region at +0x5fd8 | body read (batch 028) |
| 0x7000454af0 | 0x1c | 1 | copies at most 15 bytes into field at +0x649e | body read (batch 028) |
| 0x7000454b0c | 0x1c | 1 | copies at most 15 bytes into field at +0x64ae | body read (batch 028) |
| 0x7000454b80 | 0x420 | 1 | uses "LOSS_WHILE_BNCHD" | string in the body |
| 0x7000454fa0 | 0x1c0 | 1 | uses "s9Amp" | string in the body |
| 0x70004554e0 | 0x158 | 1 | uses "D_PITCHER_STATS" | string in the body |
| 0x7000455698 | 0xa8 | 1 | memsets two regions and initialises sub-object at +0x148 | body read (batch 028) |
| 0x7000455740 | 0x90 | 1 | constructor writing 0x1e00 limits, clears +0x1d8 to +0x217 | body read (batch 028) |
| 0x7000455910 | 0x110 | 1 | uses "RUNS_BATTED_IN" | string in the body |
| 0x7000455a20 | 0x1c0 | 1 | uses "s9Amp" | string in the body |
| 0x7000455d00 | 0x58 | 1 | uses "MATCHUP_DATA" | string in the body |
| 0x7000455ec0 | 0x164 | 1 | uses "D_MATCHUP_DATA" | string in the body |
| 0x7000456050 | 0x60 | 1 | uses "DAYS_REMAINING" | string in the body |
| 0x70004560b0 | 0x2d4 | 1 | large record routine with puts and five field writers | body read (batch 028) |
| 0x70004563a0 | 0xd0 | 1 | uses "TOK_PLYR_CNT" | string in the body |
| 0x7000456470 | 0x340 | 1 | SCREAM audio code | strings name the library |
| 0x70004567b0 | 0x6b8 | 1 | uses "D_MESSAGE_DATA" | string in the body |
| 0x70004577b0 | 0x40 | 1 | uses "MILESTONES" | string in the body |
| 0x70004577f0 | 0x254 | 1 | large record routine with puts and five field helpers | body read (batch 028) |
| 0x7000457a60 | 0xb0 | 1 | uses "UPGRADE_CHOICE" | string in the body |
| 0x7000457b10 | 0x1c0 | 1 | uses "s9Amp" | string in the body |
| 0x7000457df8 | 0x7c | 1 | memsets 0x2c4 bytes and initialises field at +0x384 | body read (batch 028) |
| 0x7000457e74 | 0x7c | 1 | duplicate 0x2c4-byte clear and +0x384 initialisation | body read (batch 028) |
| 0x70004580d0 | 0x50 | 1 | uses "QUEST" | string in the body |
| 0x7000458120 | 0x2d4 | 1 | large record routine with puts and field writers | body read (batch 028) |
| 0x7000458410 | 0x60 | 1 | uses "QUESTS" | string in the body |
| 0x7000458470 | 0x154 | 1 | uses "D_QUESTS" | string in the body |
| 0x70004586a0 | 0xa0 | 1 | uses "NUM_GAMES" | string in the body |
| 0x7000458740 | 0x1c0 | 1 | uses "s9Amp" | string in the body |
| 0x70004589ec | 0xec | 1 | constructor: two sub-objects, memset, then f_7000458ad8 | body read (batch 028) |
| 0x7000458e50 | 0x468 | 1 | uses "D_PITCHER_STATS" | string in the body |
| 0x70004592e0 | 0x70 | 1 | uses "CONFIDENCE" | string in the body |
| 0x7000459350 | 0x334 | 1 | large record routine with puts and five field writers | body read (batch 028) |
| 0x70004596a0 | 0x60 | 1 | uses "RELATIONSHIPS" | string in the body |
| 0x7000459740 | 0xf0 | 1 | uses "D_RELATIONSHIPS" | string in the body |
| 0x70004598d0 | 0x180 | 1 | uses "MEDIA_VIDEO_DATE" | string in the body |
| 0x7000459a50 | 0x1c0 | 1 | uses "s9Amp" | string in the body |
| 0x700045a140 | 0x110 | 1 | uses "MLB_STATS" | string in the body |
| 0x700045a250 | 0x2e0 | 1 | event-date record routine with puts and field writers | body read (batch 028) |
| 0x700045a530 | 0x324 | 1 | uses "s9Amp" | string in the body |
| 0x700045a970 | 0x194 | 1 | uses "D_SL_EVENT_DATE" | string in the body |
| 0x700045ab04 | 0x1d8 | 1 | initialises three sub-objects via f_700045a10c then tail memset | body read (batch 029) |
| 0x700045acdc | 0x64 | 2 | zeroes 16-byte blocks at +0x58..+0x98 then memsets | body read (batch 029) |
| 0x700045ad50 | 0x60 | 1 | uses "STATS_VS_TEAM" | string in the body |
| 0x700045adb0 | 0x100 | 1 | uses "D_TEAM_STATS" | string in the body |
| 0x700045aeb0 | 0x50 | 1 | loops 0x5f records of 0x148 bytes, then memset 0x79b8 | body read (batch 029) |
| 0x700045af00 | 0x34 | 1 | clears 0x5f records of 0x148 bytes with memset | body read (batch 029) |
| 0x700045afd0 | 0x210 | 1 | uses "VAL_OR_RESULT" | string in the body |
| 0x700045b1e0 | 0x1c0 | 1 | uses "s9Amp" | string in the body |
| 0x700045b4c0 | 0x1c0 | 1 | uses "s9Amp" | string in the body |
| 0x700045b770 | 0x1c0 | 1 | uses "s9Amp" | string in the body |
| 0x700045bae0 | 0x190 | 1 | uses "D_T_TOKEN_AWARD" | string in the body |
| 0x700045c8c0 | 0x40 | 1 | uses "PACKED_DATA" | string in the body |
| 0x700045c900 | 0x254 | 1 | recursive walk emitting fields via f_7000df1d00/1b00 and puts | body read (batch 029) |
| 0x700045cbb0 | 0x1d0 | 1 | uses "STRIKEOUTS" | string in the body |
| 0x700045cd80 | 0x1c0 | 1 | uses "s9Amp" | string in the body |
| 0x700045da08 | 0x2ec | 2 | clears sub-objects at +0x6670 and +0x5ebc then memset | body read (batch 029) |
| 0x700045dd54 | 0x38 | 1 | memsets 0x384 bytes at +0x8784, zeroes +0x5eb4 | body read (batch 029) |
| 0x700045dff0 | 0x70 | 1 | uses "SHOW_POINTS" | string in the body |
| 0x700045e070 | 0x50 | 1 | uses "N_PITCHER_STATS" | string in the body |
| 0x700045e0c0 | 0x2e0 | 1 | serialises D_USER_P_DATA fields via f_7000df1d00 and puts | body read (batch 029) |
| 0x700045e3a0 | 0x1c0 | 1 | uses "D_USER_P_DATA" | string in the body |
| 0x700045e560 | 0xac | 1 | loops 0x2ee0 bytes clearing sub-objects via memset and f_700045cb58 | body read (batch 029) |
| 0x700045e60c | 0x3c | 1 | memsets 0x5dc8 bytes at +0x5dc8 then clears sub-objects | body read (batch 029) |
| 0x700045e670 | 0xa0 | 1 | uses "SESSIONS" | string in the body |
| 0x700045e720 | 0x70 | 1 | uses "TRAINING_LEVELS" | string in the body |
| 0x700045e790 | 0x318 | 1 | recursive field emitter using f_7000df1d00/1b00 and puts | body read (batch 029) |
| 0x700045ffd4 | 0x9c | 2 | memsets 0x24b8 bytes then loads TrainingFocus.xml | body read (batch 029) |
| 0x7000460070 | 0x2300 | 1 | uses "frontend//rtts//TrainingFocus.xml" | string in the body |
| 0x7000462570 | 0xba0 | 3 | uses "RTTSTrainingFocusAttrCAPMet" | string in the body |
| 0x7000463250 | 0x15d4 | 2 | uses "offered_category_%d_focuses" | string in the body |
| 0x7000464ed0 | 0xb80 | 1 | uses "RTTSTrainingFocusSelected" | string in the body |
| 0x7000466950 | 0x5f8 | 1 | uses "Unknown" | string in the body |
| 0x7000467400 | 0x1c0 | 1 | uses "Unknown" | string in the body |
| 0x7000467bd8 | 0x114 | 0 | uses "Not handled in switch statement" | string in the body |
| 0x70004682b0 | 0x54c | 3 | uses "Game Grade %.2f (B %.2f/%d, F %.2f/%d P %.2f/%d)" | string in the body |
| 0x7000468f58 | 0x28 | 0 | destructor: calls f_7000468f54 then tail free | body read (batch 029) |
| 0x7000468f80 | 0x118 | 3 | loads +0x730 object then builds INV_ANON item | body read (batch 029) |
| 0x70004690e8 | 0x74 | 0 | disables recording and screenshots then runs RTTS startup | body read (batch 029) |
| 0x700046bee0 | 0xc8 | 0 | type-0x16 handler producing Game Grade text via f_70004682b0 | body read (batch 030) |
| 0x700046c290 | 0x98 | 0 | disables recording and screenshots, then runs f_700044ca04 path | body read (batch 030) |
| 0x700046c328 | 0xb4 | 0 | creates player options through f_70004121a0 with createplayeroptions | body read (batch 030) |
| 0x700046c3dc | 0x20 | 0 | re-enables recording and screenshots, then calls f_7000431440 | body read (batch 030) |
| 0x700046c424 | 0xe0 | 0 | loops all teams to find a player (f_7000770900) | body read (batch 030) |
| 0x700046c588 | 0x9c | 0 | sets attribute by index, logs error when index invalid | body read (batch 030) |
| 0x700046cd0c | 0x1bc | 0 | uses "ERROR!  Could not find player %s %s on team %d! " | string in the body |
| 0x700046d120 | 0x354 | 0 | uses "RTTS_Player_Made_MLB" | string in the body |
| 0x700046e228 | 0xd4 | 0 | uses "ScheduleShowCareerArbitrationPopup" | string in the body |
| 0x700046fd48 | 0x1c | 3 | uses "EMPTY" | string in the body |
| 0x700046fd64 | 0x1c | 18 | uses "EMPTY" | string in the body |
| 0x700046fd80 | 0x29c | 1 | uses "%s, %s %d, %d" | string in the body |
| 0x700047001c | 0x1bc | 5 | uses "EMPTY" | string in the body |
| 0x70004701d8 | 0x15c | 11 | uses "%d%s%d%s%d" | string in the body |
| 0x7000470334 | 0x170 | 1 | uses "programmerui\topscreen\LaunchGame" | string in the body |
| 0x70004704a4 | 0x12c | 4 | uses "LoadingScreens_IG" | string in the body |
| 0x7000470674 | 0x148 | 3 | uses "Texture" | string in the body |
| 0x70004707bc | 0x104 | 2 | uses "Texture" | string in the body |
| 0x70004708c0 | 0x2d8 | 2 | uses "EnterGame" | string in the body |
| 0x7000471ee0 | 0x3a0 | 1 | uses "DynamicLoadingScreens" | string in the body |
| 0x7000472284 | 0x6c | 1 | checks +0xe50/+0xe40 slots, builds DynamicLoadingScreens path | body read (batch 030) |
| 0x7000472710 | 0x5a4 | 1 | uses "CURR_PIE_BUTTON_PROMPT" | string in the body |
| 0x7000472cb4 | 0xa0 | 0 | uses "TurnOnVoiceChatSlides" | string in the body |
| 0x7000472d54 | 0x54 | 0 | uses "TurnOffVoiceChatSlides" | string in the body |
| 0x7000472da8 | 0x44 | 0 | uses "ActivateChatWindow" | string in the body |
| 0x7000472eac | 0x164 | 0 | uses "player_complaint.create" | string in the body |
| 0x7000473010 | 0x360 | 0 | CoOpLobby roster walk guarded by int at +0x3c | body read (batch 030) |
| 0x7000473370 | 0xf8 | 1 | CoOpLobby: decrements count at +0x3c and branches | body read (batch 030) |
| 0x7000473468 | 0x198 | 0 | CoOpLobby: reads +0x3c, calls f_7000b725c0 | body read (batch 030) |
| 0x7000473600 | 0x90 | 0 | CoOpLobby: follows +0x30 to +0xc00 object | body read (batch 030) |
| 0x7000473690 | 0x2fc | 0 | CoOpLobby: 170-op loop over +0x3c entries | body read (batch 030) |
| 0x7000473994 | 0x1a8 | 0 | uses "Reset_Highlight" | string in the body |
| 0x7000473c2c | 0x84 | 0 | uses "TurnOffVoiceChatSlides" | string in the body |
| 0x7000473cb4 | 0x8c | 18 | uses "OnlineChatView" | string in the body |
| 0x7000473e14 | 0xb88 | 1 | uses "^b16^" | string in the body |
| 0x700047499c | 0xa8 | 62 | builds a basic_string from a C string | body read (batch 030) |
| 0x7000474a84 | 0x90 | 1 | CoOpLobby: +0x30 to +0xc00 then f_7000b728b0 | body read (batch 030) |
| 0x7000474b14 | 0x7c | 1 | CoOpLobby: returns int at +0x8 of +0xc00 object | body read (batch 030) |
| 0x7000474b90 | 0x84 | 1 | CoOpLobby lookup, reads int at +0x8 | body read (batch 030) |
| 0x7000474d58 | 0xb0 | 1 | CoOpLobby set or clear then tail-calls f_70004b9754 | body read (batch 030) |
| 0x7000474f4c | 0xd4 | 1 | returns CoOpLobby record pointer plus 0xb0 | body read (batch 030) |
| 0x7000475130 | 0x84 | 3 | returns int at +0x2c of CoOpLobby +0xc00 object | body read (batch 030) |
| 0x70004751f4 | 0x1fc | 1 | uses "ActivateChatWindow" | string in the body |
| 0x70004753f0 | 0x3b4 | 1 | uses "Scroll Chat Table Down" | string in the body |
| 0x70004757a4 | 0x41c | 1 | uses "VoiceChatTable" | string in the body |
| 0x7000475bc0 | 0x1b0 | 5 | uses "ResetFocus" | string in the body |
| 0x7000475d70 | 0x3f8 | 1 | uses "ShowThreeMessages" | string in the body |
| 0x7000476168 | 0x114 | 6 | uses "DeactivateChatWindow" | string in the body |
| 0x700047629c | 0x60 | 2 | CoOpLobby routine passing x1,x2,x3 to f_7000b73c70 | body read (batch 030) |
| 0x70004762fc | 0x3fc | 0 | uses "GAME COMPLAINT" | string in the body |
| 0x70004768dc | 0x164 | 3 | runs a service and logs Could not run service on failure | body read (batch 030) |
| 0x7000476a40 | 0x110 | 2 | uses "ArenaCoOpPitcherSelect" | string in the body |
| 0x7000476b50 | 0x530 | 1 | uses "TextBox: Messages" | string in the body |
| 0x7000477864 | 0xfc | 0 | sets OnlineChatView flag byte at +0x4c8 | body read (batch 030) |
| 0x70004780c0 | 0x1ac | 0 | clears OnlineChatView flag and dispatches on communication_type | body read (batch 030) |
| 0x70004785c0 | 0xe90 | 2 | uses "communication_type" | string in the body |
| 0x7000479900 | 0x4c0 | 1 | uses "Keyboard" | string in the body |
| 0x700047a8fc | 0x14 | 15 | uses "vector" | string in the body |
| 0x700047aae0 | 0xc8 | 1 | uses "VS_PLAYER_STAT_HEADER" | string in the body |
| 0x700047af10 | 0x88c | 3 | uses "%d-%d" | string in the body |
| 0x700047b81c | 0x124 | 2 | uses "%s %s" | string in the body |
| 0x700047b950 | 0x150 | 1 | uses "PITCH_TYPE_NAME" | string in the body |
| 0x700047be70 | 0x874 | 1 | uses "FIELDING_ABILITY" | string in the body |
| 0x700047d610 | 0x924 | 1 | uses "HAS_SECONDARY_POSITION" | string in the body |
| 0x700047df34 | 0x1068 | 1 | uses "%d lbs" | string in the body |
| 0x700047f10c | 0x84 | 66 | printf-style formatter calling vsnprintf then NUL-terminating | body read (batch 030) |
| 0x700047f4ac | 0x38 | 2 | uses "%d lbs" | string in the body |
| 0x700047f4e4 | 0x5c | 4 | uses "%d'%d''" | string in the body |

</details>
<details>
<summary>0x7000480000 – 0x70004bffff · 259 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| 0x70004807d8 | 0x88 | 2 | formats a signed number with snprintf | body read (batch 030) |
| 0x7000480860 | 0x120 | 3 | builds contract text with $%.1fM via f_70004babc8 | body read (batch 030) |
| 0x7000480980 | 0x3d8 | 3 | uses "%s %s" | string in the body |
| 0x7000480db0 | 0x50 | 7 | formats %s%d%d player key after name resolution | body read (batch 030) |
| 0x7000480e00 | 0x3d4 | 3 | uses "%s%d%d" | string in the body |
| 0x70004811f0 | 0x600 | 26 | uses "%s. %s" | string in the body |
| 0x70004817f0 | 0x6ac | 4 | uses "%s. %s" | string in the body |
| 0x7000482830 | 0x3490 | 1 | uses "right_wrist_band_style" | string in the body |
| 0x7000485cc0 | 0x33d0 | 1 | uses "facial_hair_length_0" | string in the body |
| 0x70004890a0 | 0x142c | 1 | uses "RTTS_COUNT_STATS" | string in the body |
| 0x700048a500 | 0x1ee4 | 5 | uses "^c%d^^b44^^c0^" | string in the body |
| 0x700048c440 | 0x1d80 | 1 | uses "RUNS_BATTED_IN_LAST_MONTH" | string in the body |
| 0x700048ee00 | 0x170 | 1 | formats a stat row with %1.2f | body read (batch 030) |
| 0x700048f210 | 0x9c | 2 | formats two stat floats with %1.2f | body read (batch 030) |
| 0x700048f2ac | 0x94 | 1 | formats tied-rank stat line with %1.2f | body read (batch 030) |
| 0x700048f340 | 0x84 | 1 | formats one float with %1.2f via f_700048fb60 | body read (batch 030) |
| 0x700048f3c4 | 0x7c | 1 | formats one float with %1.2f, second variant | body read (batch 030) |
| 0x700048f440 | 0xfc | 1 | formats games-started stat line with %1.2f | body read (batch 030) |
| 0x700048f53c | 0x64 | 1 | formats float at [obj+0x68] with %1.2f | body read (batch 030) |
| 0x700048f5a0 | 0x60 | 1 | formats a float with %1.2f, second accessor pair | body read (batch 030) |
| 0x700048f610 | 0xe0 | 1 | uses "GAMES_WITH_3PA" | string in the body |
| 0x700048f820 | 0xf0 | 16 | uses "%d%s" | string in the body |
| 0x700048fa10 | 0x150 | 1 | uses "1.000" | string in the body |
| 0x700048fb60 | 0x278 | 18 | uses "%1.2f" | string in the body |
| 0x700048ff10 | 0xdc | 2 | uses "%s%dth" | string in the body |
| 0x700048ffec | 0x84 | 2 | uses "%dst" | string in the body |
| 0x7000490070 | 0x1d0 | 39 | uses ",00%d" | string in the body |
| 0x7000490308 | 0x30 | 2 | frees the pointer at +0x878 and clears it | body read (batch 031) |
| 0x7000490358 | 0x194 | 1 | formats a float with %1.2f and strncpy's it out | body read (batch 031) |
| 0x7000490570 | 0x1a0 | 1 | uses "TABLE_COUNT_STATS" | string in the body |
| 0x7000490ad0 | 0x68 | 1 | uses "POS_LONG_ROLE" | string in the body |
| 0x7000490ce0 | 0x3cc | 1 | uses "CHAMP_SERIES_VIC" | string in the body |
| 0x7000491618 | 0x70 | 10 | emits a %s. %s label then tail-calls f_7000df0950 | body read (batch 031) |
| 0x7000491688 | 0x78 | 12 | uses "EMPTY" | string in the body |
| 0x7000491710 | 0x1c0 | 1 | uses "SHOW_RUMOR_DEBUG_INFO" | string in the body |
| 0x7000491e30 | 0x2bc | 1 | uses "CONTRACT_OFFER_SALARY" | string in the body |
| 0x70004920ec | 0x7c4 | 1 | UI panel builder with $%.1fM salary text and 0x100 buffer | body read (batch 031) |
| 0x7000492da0 | 0x38 | 1 | uses "GIP_NOTABLE" | string in the body |
| 0x700049303c | 0x1f4 | 1 | builds an ER/RBI stat line, ends with tail f_7000df0950 | body read (batch 031) |
| 0x7000493240 | 0x118 | 1 | uses "EQUIPMENT_ATTRIBUTE_VALUE" | string in the body |
| 0x7000493690 | 0x23c | 1 | uses "TEAM_1_WINS" | string in the body |
| 0x7000493d00 | 0x80 | 1 | uses "LEAGUE_FROM_TEAM_STR" | string in the body |
| 0x7000493f70 | 0x98 | 1 | uses "FIRST_NAME" | string in the body |
| 0x70004940b0 | 0xe0 | 1 | uses "ATTRIBUTES_AFFECTED_STR" | string in the body |
| 0x70004944b0 | 0x5dc | 1 | uses "NUM_UNLOCKED_INGAME_PERKS" | string in the body |
| 0x7000495a00 | 0x63c | 1 | uses "AUTO_TRAIN_ENABLED" | string in the body |
| 0x700049603c | 0x6b4 | 1 | uses "%s %s" | string in the body |
| 0x7000496700 | 0x41c | 1 | uses "ACTIVE_PLAYER_PREFERRED_POS" | string in the body |
| 0x7000497130 | 0x320 | 3 | uses "%s/%s" | string in the body |
| 0x7000497820 | 0x94 | 1 | sets attribute on record 0xd06, logs an error otherwise | body read (batch 031) |
| 0x70004978e0 | 0xc8 | 1 | uses "CURRENT_LEAGUE_TYPE_STR" | string in the body |
| 0x7000497ce0 | 0x1e0 | 1 | copies a bounded string with strncpy after memset, sets +0x98 | body read (batch 031) |
| 0x7000497ed0 | 0xc8 | 1 | uses "SHOW_POINTS_EARNED_IG" | string in the body |
| 0x7000497fbc | 0x164 | 2 | UI panel builder emitting a ,00%d label via f_7000490070 | body read (batch 031) |
| 0x7000498150 | 0x1b8 | 1 | uses "PERK_CATEGORY" | string in the body |
| 0x7000498308 | 0x1d8 | 1 | uses "+%d %s" | string in the body |
| 0x70004987f0 | 0x37c | 1 | uses "INTEREST_NOTABLE_ALUMNI" | string in the body |
| 0x7000499110 | 0x110 | 1 | uses "%d - %d" | string in the body |
| 0x7000499230 | 0x134 | 1 | uses "HIGHSCHOOL_STR_SHORT" | string in the body |
| 0x7000499610 | 0x80 | 1 | uses "EQUIP_TYPE_TEXT" | string in the body |
| 0x70004998c0 | 0x2fc | 1 | uses "SLUGGING_PERCENTAGE_THIS_MONTH" | string in the body |
| 0x700049a4a0 | 0x140 | 2 | formats a stat with %1.2f into a zeroed buffer | body read (batch 031) |
| 0x700049a5e0 | 0x128 | 2 | formats LD64[x1+0x0] with %1.2f into a buffer | body read (batch 031) |
| 0x700049ae98 | 0x11c | 1 | zeroes a struct and strncpy's a label into it | body read (batch 031) |
| 0x700049aff0 | 0x16c | 1 | uses "NUM_FRIENDS" | string in the body |
| 0x700049b334 | 0x9c | 1 | clears a buffer and strncpy's the element label | body read (batch 031) |
| 0x700049bb00 | 0x230 | 1 | uses "OCCURRENCE_UPPER_STR" | string in the body |
| 0x700049bd30 | 0x540 | 1 | upcases text with toupper then builds a panel row | body read (batch 031) |
| 0x700049c280 | 0x68 | 1 | uses "NUM_TEAMS" | string in the body |
| 0x700049c4e0 | 0x59c | 1 | uses "FUTURE_ATTR_MAX" | string in the body |
| 0x700049ddf0 | 0x50 | 1 | uses "SHOW_FRAN_EXP_UI" | string in the body |
| 0x700049def0 | 0x274 | 1 | uses "CURRENT_PICK_TEAM" | string in the body |
| 0x700049e164 | 0x810 | 1 | uses "%.2d:%.2d" | string in the body |
| 0x700049ea70 | 0x68 | 1 | uses "PROJ_CASH_FLOW" | string in the body |
| 0x700049ead8 | 0x1c8 | 1 | huge UI builder with $%.1fM salary text, 1781 ops omitted | body read (batch 031) |
| 0x700049ecb0 | 0x940 | 1 | uses "CRITERIA_PROGRESS" | string in the body |
| 0x700049f5f0 | 0x12e0 | 1 | uses "pNetSoloGame is NULL in TOK_ASYNC_BREAKDOWN_SIZE " | string in the body |
| 0x70004a08d0 | 0x150 | 1 | builds a basic_string from the +0x318 pointer with memmove | body read (batch 031) |
| 0x70004a0c40 | 0x320 | 1 | builds the On Base status text via f_7000a17e10 | body read (batch 031) |
| 0x70004a1178 | 0xa8 | 9 | moves a small basic_string then tail-calls f_70004a1220 | body read (batch 031) |
| 0x70004a1288 | 0x34 | 16 | measures string length then tail f_70000e38a8 | body read (batch 031) |
| 0x70004a12bc | 0xb4 | 1 | moves the +0x6c8 basic_string member | body read (batch 031) |
| 0x70004a1550 | 0xfc | 1 | uses "NAME_NO_TM" | string in the body |
| 0x70004a164c | 0x1b0 | 1 | uses "Grass" | string in the body |
| 0x70004a1830 | 0x29c | 1 | uses "IS_TEAM_STADIUM" | string in the body |
| 0x70004a1acc | 0x4fc | 1 | uses "Grass" | string in the body |
| 0x70004a21b0 | 0x2ec | 3 | stores mode at +0xce0 and loads the ui art textures path | body read (batch 031) |
| 0x70004a249c | 0xf4 | 3 | uses "ui\art\textures" | string in the body |
| 0x70004a268c | 0x98 | 3 | frees the object at +0x250 and resets the field | body read (batch 031) |
| 0x70004a27b0 | 0x460 | 8 | rebuilds the stadium list inserting EMPTY rows | body read (batch 031) |
| 0x70004a2c10 | 0x50 | 0 | orders objects by the string at +0x28 using strcmp | body read (batch 031) |
| 0x70004a2c70 | 0x38 | 1 | uses "BATTER_INDEX" | string in the body |
| 0x70004a2e20 | 0x1c0 | 1 | uses "FRAN_ROSTER_MOVES" | string in the body |
| 0x70004a33b0 | 0x16c | 1 | uses "BUTTON_MASK_UI_ALT_ACCEPT" | string in the body |
| 0x70004a3914 | 0xe0 | 0 | parses the argument string with atof, 0 when absent | body read (batch 031) |
| 0x70004a3bac | 0x1e4 | 0 | strcmp's a named argument then dispatches to f_70008bbc30 | body read (batch 031) |
| 0x70004a3ed8 | 0xd8 | 0 | uses "true" | string in the body |
| 0x70004a3fb0 | 0x124 | 0 | parses floats with atof into the value converter | body read (batch 031) |
| 0x70004a40d4 | 0x3e0 | 0 | parses an int argument with atoi then applies it | body read (batch 031) |
| 0x70004a46b0 | 0x8e0 | 0 | snprintf's a composed string into a basic_string buffer | body read (batch 031) |
| 0x70004a4f90 | 0x2d0 | 0 | zeroes a 0x1000-byte buffer then memcpy's into it | body read (batch 031) |
| 0x70004a5578 | 0x4d4 | 0 | uses "contains" | string in the body |
| 0x70004a5a4c | 0x4d4 | 1 | uses "contains" | string in the body |
| 0x70004a5f20 | 0x320 | 0 | uses "value" | string in the body |
| 0x70004a6240 | 0x320 | 1 | uses "value" | string in the body |
| 0x70004a65dc | 0x268 | 0 | handles the CURRENT_TABLE_COL argument, building a string | body read (batch 031) |
| 0x70004a6844 | 0x2bc | 1 | uses "value" | string in the body |
| 0x70004a6b00 | 0x2c0 | 1 | uses "value" | string in the body |
| 0x70004a7340 | 0x5c | 0 | parses a string as an unsigned long with strtoul | body read (batch 031) |
| 0x70004a73a4 | 0x38 | 0 | returns whether strcasecmp of the argument equals zero | body read (batch 031) |
| 0x70004a7460 | 0x308 | 0 | zeroes a 0x1000 buffer, copies query text, tail f_70004a7768 | body read (batch 031) |
| 0x70004a77a4 | 0x64 | 0 | converts the argument with atoi into an enum 1/2 | body read (batch 031) |
| 0x70004a7850 | 0x88 | 0 | strcmp's the argument against a literal then f_7001824b74 | body read (batch 031) |
| 0x70004a7a90 | 0x408 | 0 | allocates with operator new and copies the argument string | body read (batch 031) |
| 0x70004a7e98 | 0x420 | 1 | parses the argument with atoi after copying it | body read (batch 031) |
| 0x70004a82b8 | 0x15c | 1 | converts the argument index with atoi for f_70012f3f38 | body read (batch 031) |
| 0x70004a8414 | 0x15c | 0 | same atoi conversion path feeding f_70012f3f38 | body read (batch 031) |
| 0x70004a8570 | 0x68 | 0 | maps a parsed index into the SPFX Dissolve lookup | body read (batch 031) |
| 0x70004a85d8 | 0x68 | 0 | second variant mapping an atoi index to SPFX Dissolve | body read (batch 031) |
| 0x70004a86f0 | 0xf0 | 2 | searches the string for a substring with memchr and memcmp | body read (batch 031) |
| 0x70004a87e0 | 0x100 | 23 | evaluates a query term, reporting mismatched brackets | body read (batch 031) |
| 0x70004a88e0 | 0xc0 | 4 | compares two counted strings with memcmp | body read (batch 031) |
| 0x70004a89a0 | 0xf0 | 2 | finds a substring with memchr then memcmp | body read (batch 031) |
| 0x70004a8a90 | 0x4b0 | 1 | uses "CURRENT_TABLE_COL" | string in the body |
| 0x70004a9390 | 0xe5c | 1 | uses "CheckAndEvalQuery() mismatched [] in query: %s " | string in the body |
| 0x70004aa30c | 0x1cc | 8 | moves a small string then tail-calls f_70004aa4d8 | body read (batch 031) |
| 0x70004aa4d8 | 0x18 | 40 | uses "basic_string" | string in the body |
| 0x70004aa5fc | 0x14 | 1 | uses "vector" | string in the body |
| 0x70004aa610 | 0x130 | 18 | copies a counted string then walks children via f_70004aa740 | body read (batch 031) |
| 0x70004aad70 | 0x38 | 1 | uses "IS_SPRING_TRAINING" | string in the body |
| 0x70004aae50 | 0x38 | 1 | uses "POS_STR" | string in the body |
| 0x70004ab140 | 0x500 | 29 | large panel builder formatting stats with %1.2f and strncpy | body read (batch 031) |
| 0x70004ab650 | 0x8bc | 1 | uses "INTENTIONAL_WALKS" | string in the body |
| 0x70004abf90 | 0x670 | 29 | large panel builder with %1.2f and strncpy text rows | body read (batch 031) |
| 0x70004ac6b0 | 0x93c | 1 | uses "INTENTIONAL_WALKS" | string in the body |
| 0x70004ad8d0 | 0x27c | 1 | uses "AL_RELIEVER_OF_THE_YEAR" | string in the body |
| 0x70004adb4c | 0x41c | 1 | UI panel builder appending a comma %d list text | body read (batch 031) |
| 0x70004adfc0 | 0xd0 | 1 | uses ", %d" | string in the body |
| 0x70004af2c0 | 0x49c | 1 | uses "SAVE_OPPORTUNITIES" | string in the body |
| 0x70004af75c | 0x544 | 1 | uses "%d-%d" | string in the body |
| 0x70004afcb0 | 0x68 | 1 | uses "STARTER" | string in the body |
| 0x70004afea0 | 0xbc4 | 1 | uses "PARENT_HORIZONTAL_LIST" | string in the body |
| 0x70004b0a64 | 0x1888 | 2 | uses "^c%d^" | string in the body |
| 0x70004b2730 | 0x188 | 1 | uses "RECEIVED_COLLEGE_PACKAGE" | string in the body |
| 0x70004b2e10 | 0x114 | 3 | uses "%d-%d" | string in the body |
| 0x70004b3230 | 0x2d4 | 1 | uses "RUNS_BATTED_IN" | string in the body |
| 0x70004b3e00 | 0x98 | 1 | uses "NUM_QUIRKS_TAB" | string in the body |
| 0x70004b4190 | 0x68 | 1 | uses "NUM_WS_WINS" | string in the body |
| 0x70004b4c74 | 0xcc | 2 | formats player text through six string helpers and %1.2f | body read (batch 032) |
| 0x70004b4d50 | 0x754 | 1 | uses "TEAM_WITH_ALLSTARS" | string in the body |
| 0x70004b54a4 | 0x884 | 1 | uses "EMPTY" | string in the body |
| 0x70004b614c | 0x80 | 1 | uses "%d-%d" | string in the body |
| 0x70004b61cc | 0x6c | 3 | clears target and copies a string with strncpy | body read (batch 032) |
| 0x70004b6238 | 0xec | 3 | copies name with strncpy then reads two property getters | body read (batch 032) |
| 0x70004b6324 | 0x88 | 1 | uses "%d-%d" | string in the body |
| 0x70004b641c | 0x4c | 91 | uses "EMPTY" | string in the body |
| 0x70004b6468 | 0x84 | 1 | copies name then converts through f_7001825e40 and three helpers | body read (batch 032) |
| 0x70004b64ec | 0x60 | 3 | copies string then formats with property getter f_70004b9644 | body read (batch 032) |
| 0x70004b654c | 0x80 | 1 | uses "%.1f" | string in the body |
| 0x70004b65cc | 0x80 | 1 | uses "%.1f" | string in the body |
| 0x70004b664c | 0x80 | 1 | uses "%.1f" | string in the body |
| 0x70004b66cc | 0x114 | 1 | copies count from +0x8 and characters at +0xf1d | body read (batch 032) |
| 0x70004b67e0 | 0x10c | 1 | copies count-1 entries starting at +0xf1d through two helpers | body read (batch 032) |
| 0x70004b68ec | 0x68 | 1 | formats date text via f_70004b6d90 on object+0x760 | body read (batch 032) |
| 0x70004b6954 | 0x70 | 1 | formats date then returns string chosen by flag at +0x2e | body read (batch 032) |
| 0x70004b69c4 | 0x48 | 69 | uses "EMPTY" | string in the body |
| 0x70004b6a0c | 0xa8 | 1 | uses "%.1f" | string in the body |
| 0x70004b6ab4 | 0x48 | 1 | uses "EMPTY" | string in the body |
| 0x70004b6afc | 0x48 | 26 | uses "EMPTY" | string in the body |
| 0x70004b6b44 | 0x4c | 6 | uses "EMPTY" | string in the body |
| 0x70004b6b90 | 0x4c | 13 | uses "EMPTY" | string in the body |
| 0x70004b6bdc | 0x48 | 18 | uses "EMPTY" | string in the body |
| 0x70004b6c24 | 0x48 | 11 | uses "EMPTY" | string in the body |
| 0x70004b6c6c | 0x124 | 0 | compares computed name from f_70004b5ffc using strcmp | body read (batch 032) |
| 0x70004b6d90 | 0x178 | 2 | uses "%dst" | string in the body |
| 0x70004b6f08 | 0x68 | 1 | long builder copying text then tail-calling f_70004b8eb8 | body read (batch 032) |
| 0x70004b6f70 | 0x184c | 1 | uses "team_name_audio_id" | string in the body |
| 0x70004b87bc | 0x28 | 1 | uses "allstargameinfo" | string in the body |
| 0x70004b8848 | 0x28 | 1 | uses "battingstats" | string in the body |
| 0x70004b8908 | 0x28 | 1 | uses "calendar" | string in the body |
| 0x70004b89c8 | 0x28 | 1 | uses "careerawards" | string in the body |
| 0x70004b8a20 | 0x28 | 1 | uses "colleges" | string in the body |
| 0x70004b8ab8 | 0x28 | 1 | uses "commonui" | string in the body |
| 0x70004b8b44 | 0x28 | 1 | uses "countstats" | string in the body |
| 0x70004b8ba0 | 0x10 | 4 | nulls pointer then tails display-text constructor f_70004b8bb0 | body read (batch 032) |
| 0x70004b8bb0 | 0x2d0 | 1 | uses "DisplayText" | string in the body |
| 0x70004b8e80 | 0x38 | 3 | unlocks mutex and frees buffer, returning success flag | body read (batch 032) |
| 0x70004b8eb8 | 0x7c | 88 | uses "DisplayText" | string in the body |
| 0x70004b9470 | 0x28 | 1 | uses "division" | string in the body |
| 0x70004b94cc | 0x28 | 1 | uses "duration" | string in the body |
| 0x70004b9528 | 0x28 | 1 | uses "hand" | string in the body |
| 0x70004b9584 | 0x28 | 1 | uses "highschools" | string in the body |
| 0x70004b961c | 0x28 | 1 | uses "league" | string in the body |
| 0x70004b9678 | 0x28 | 1 | uses "leaguetype" | string in the body |
| 0x70004b96d4 | 0x28 | 1 | uses "mlbteamnicknametext" | string in the body |
| 0x70004b972c | 0x28 | 1 | uses "online" | string in the body |
| 0x70004b97f4 | 0x28 | 1 | uses "pitchingstats" | string in the body |
| 0x70004b98b4 | 0x28 | 1 | uses "pitchtypes" | string in the body |
| 0x70004b9910 | 0x28 | 1 | uses "playerattributes" | string in the body |
| 0x70004b996c | 0x28 | 1 | uses "playerui" | string in the body |
| 0x70004b99c4 | 0x28 | 1 | uses "playoffround" | string in the body |
| 0x70004b9a20 | 0x28 | 1 | uses "position" | string in the body |
| 0x70004b9ae0 | 0x28 | 1 | uses "rttsagent" | string in the body |
| 0x70004b9b44 | 0x28 | 1 | uses "rttsamateurgame" | string in the body |
| 0x70004b9b9c | 0x28 | 1 | uses "rttsgoals" | string in the body |
| 0x70004b9bf4 | 0x28 | 1 | uses "rttsrelationships" | string in the body |
| 0x70004b9c4c | 0x28 | 1 | uses "rttsrewards" | string in the body |
| 0x70004b9cc0 | 0x38 | 1 | uses "RECOMM_STRATEGY" | string in the body |
| 0x70004b9dac | 0x23c | 2 | uses "%s %d" | string in the body |
| 0x70004b9fe8 | 0x28 | 1 | uses "selectionbox" | string in the body |
| 0x70004ba0b4 | 0x3c | 5 | allocates one byte at +0x288 and sets a flag | body read (batch 032) |
| 0x70004ba0f0 | 0x3c | 5 | frees pointer at +0x288 and clears flag at +0x290 | body read (batch 032) |
| 0x70004ba62c | 0x70 | 3 | parses count with atoi then forwards to f_70004ba4ec | body read (batch 032) |
| 0x70004ba720 | 0xb0 | 1 | uses "UNIFORM_JERSEY_NAME" | string in the body |
| 0x70004ba7d0 | 0x3f8 | 1 | uses "Custom" | string in the body |
| 0x70004babc8 | 0x70 | 26 | uses "$%.1fM" | string in the body |
| 0x70004bac38 | 0xe4 | 21 | uses "-$%.2fM" | string in the body |
| 0x70004bad1c | 0x264 | 3 | uses ", %d ER" | string in the body |
| 0x70004baf80 | 0x26c | 3 | uses ", %d RBI" | string in the body |
| 0x70004bb1ec | 0xec | 10 | uses "%d%s" | string in the body |
| 0x70004bb2d8 | 0xd8 | 2 | uses "%d/%d" | string in the body |
| 0x70004bb3b0 | 0x4ac | 223 | big menu switch formatting text with snprintf and atoi | body read (batch 032) |
| 0x70004bb85c | 0x28 | 1 | uses "contractoptions" | string in the body |
| 0x70004bb8b8 | 0x28 | 1 | uses "saveutil" | string in the body |
| 0x70004bb970 | 0xa2c | 1 | uses "TRAINING_FOCUS_CATEGORY_NAME" | string in the body |
| 0x70004bc494 | 0x5c | 1 | replaces object at +0x608, constructing via f_70004be0e8 | body read (batch 032) |
| 0x70004bc514 | 0x5c | 1 | decrements refcount at +0x8 then frees object at +0x480 | body read (batch 032) |
| 0x70004bc5a0 | 0x1b0 | 0 | parses argument with atoi then applies four setters | body read (batch 032) |
| 0x70004bc770 | 0x114 | 0 | reads RTTSTrainingFocusSelected key and sets focus fields | body read (batch 032) |
| 0x70004bc884 | 0x18 | 0 | calls RTTSTrainingFocusAttrCAPMet helper and returns zero | body read (batch 032) |
| 0x70004bc940 | 0x78 | 0 | parses value with atoi and updates record at +0x5e0 | body read (batch 032) |
| 0x70004bca5c | 0x26c | 0 | uses "RTTSMiniGame" | string in the body |
| 0x70004bcd00 | 0x74 | 0 | uses "CareerDecision_AttributeTraining" | string in the body |
| 0x70004bcd74 | 0x170 | 0 | parses float with atof and applies it through f_70007d48bc | body read (batch 032) |
| 0x70004bcee4 | 0x168 | 0 | parses index with atoi then walks table at +0xd98 | body read (batch 032) |
| 0x70004be140 | 0x18c | 0 | uses "CareerDecisionView Pool" | string in the body |
| 0x70004be2cc | 0x60 | 0 | releases object at +0x308 then memsets the empty record | body read (batch 032) |
| 0x70004be32c | 0x4c | 1 | uses "Exit" | string in the body |
| 0x70004be410 | 0x4c | 2 | uses "ExitTrainingFocusSelection" | string in the body |
| 0x70004be4bc | 0x4c | 1 | uses "ExitTrainingFocusResults" | string in the body |
| 0x70004be570 | 0x4c | 1 | uses "ExitMiniGameSelection" | string in the body |
| 0x70004be630 | 0x2f0 | 1 | memsets record then fills it via four option setters | body read (batch 032) |
| 0x70004bea7c | 0x90 | 0 | uses "stubs" | string in the body |
| 0x70004beb0c | 0xbc | 0 | selects BottomShade widget 1 in Selection Box 2 | body read (batch 032) |
| 0x70004bebc8 | 0x94 | 0 | selects BottomShade widget 2 in Selection Box 2 | body read (batch 032) |
| 0x70004bec5c | 0x94 | 0 | selects BottomShade widget 3 in Selection Box 2 | body read (batch 032) |
| 0x70004becf0 | 0xb8 | 0 | increments counter at +0xfc then refreshes Selection Box 2 | body read (batch 032) |
| 0x70004beda8 | 0x94 | 0 | selects BottomShade widget 5 in Selection Box 2 | body read (batch 032) |
| 0x70004bee3c | 0x94 | 0 | selects BottomShade widget 6 in Selection Box 2 | body read (batch 032) |
| 0x70004beed0 | 0x94 | 0 | selects BottomShade widget 7 in Selection Box 2 | body read (batch 032) |
| 0x70004bef64 | 0x94 | 0 | selects BottomShade widget 8 in Selection Box 2 | body read (batch 032) |
| 0x70004beff8 | 0x94 | 0 | selects BottomShade widget 9 in Selection Box 2 | body read (batch 032) |
| 0x70004bf08c | 0x94 | 0 | selects BottomShade widget 10 in Selection Box 2 | body read (batch 032) |
| 0x70004bf120 | 0x94 | 0 | selects BottomShade widget 11 in Selection Box 2 | body read (batch 032) |
| 0x70004bf1b4 | 0x94 | 0 | selects BottomShade widget 12 in Selection Box 2 | body read (batch 032) |
| 0x70004bf248 | 0x98 | 0 | selects BottomShade widget 13 then runs 1603 ops | body read (batch 032) |
| 0x70004bf2e0 | 0x740 | 0 | uses "universal_profile.update_currency" | string in the body |
| 0x70004bfa20 | 0x3e4 | 0 | uses "Failed to exit screen. Stack count greater than expected [%d]" | string in the body |
| 0x70004bfe08 | 0x10a4 | 1 | uses "free_input_start" | string in the body |

</details>
<details>
<summary>0x70004c0000 – 0x70004fffff · 212 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| 0x70004c1048 | 0x24 | 0 | destroys node then frees it in vtable slot 1 | body read (batch 032) |
| 0x70004c106c | 0x34 | 0 | adjusts -0x8, destroys, frees, tails f_70004c10a0 | body read (batch 032) |
| 0x70004c1440 | 0x8c | 1 | reads vtable slot +0x20 of +0x2a0 then strncpy | body read (batch 032) |
| 0x70004c15b4 | 0xd4 | 1 | compares string key then repaints BottomShade widget | body read (batch 032) |
| 0x70004c1688 | 0x684 | 15 | uses "BottomShade" | string in the body |
| 0x70004c1d0c | 0xa4 | 14 | uses "Selection Box 2" | string in the body |
| 0x70004c1e9c | 0x224 | 4 | uses "Frontend/Tutorial/InGame/%s.xml" | string in the body |
| 0x70004c20c0 | 0x2fb0 | 2 | uses "true" | string in the body |
| 0x70004c51c0 | 0x1b0 | 2 | uses "Leave_Tutorial" | string in the body |
| 0x70004c5370 | 0x176c | 1 | uses "Hide_Callout" | string in the body |
| 0x70004c6adc | 0xc4 | 1 | uses "TUTORIAL: Invalid input forced to screen[%d]" | string in the body |
| 0x70004c6ba0 | 0x390 | 1 | advances frame counter and opens Leave_Tutorial window | body read (batch 032) |
| 0x70004c6f30 | 0x240 | 4 | uses "ol_RankedPlayNow" | string in the body |
| 0x70004c7170 | 0x100 | 3 | loads tutorial XML Frontend/Tutorial/InGame/%s.xml once, guarded | body read (batch 032) |
| 0x70004c7270 | 0x124 | 2 | opens tutorial XML for ol_RankedPlayNow and pushes dialog | body read (batch 032) |
| 0x70004c7394 | 0x58 | 2 | uses "Leave_Tutorial" | string in the body |
| 0x70004c73ec | 0x24 | 1 | uses "Leave_Tutorial" | string in the body |
| 0x70004c7550 | 0x13c | 1 | uses "exit_dd_on_quit" | string in the body |
| 0x70004c77bc | 0x15c | 0 | uses "%s_%d" | string in the body |
| 0x70004c7918 | 0xa8 | 0 | uses "Leave_Tutorial" | string in the body |
| 0x70004c7ab0 | 0x54 | 1 | searches list at +0x210 by 32-bit key, frees node | body read (batch 032) |
| 0x70004c7b48 | 0xc | 0 | uses "ol_Tutorial" | string in the body |
| 0x70004c7b54 | 0xc | 0 | uses "ol_Tutorial" | string in the body |
| 0x70004c8040 | 0x110 | 338 | tree lookup comparing keys with memcmp | body read (batch 032) |
| 0x70004c8150 | 0x198 | 169 | tree insert or lookup using memcmp comparisons | body read (batch 032) |
| 0x70004c8880 | 0x1e4 | 2 | rebalances tree with memmove then inserts via f_70004c8a64 | body read (batch 032) |
| 0x70004c8a64 | 0x21c | 4 | copies 0x18-byte node fields and rebalances with memmove | body read (batch 032) |
| 0x70004c8f78 | 0x18 | 3 | uses "vector" | string in the body |
| 0x70004c933c | 0x14 | 2 | uses "vector" | string in the body |
| 0x70004c9480 | 0x5c | 2 | replaces object at +0xcb0 via f_70004cb934 Random | body read (batch 032) |
| 0x70004c9500 | 0x60 | 2 | decrements refcount then frees object at +0xda0 | body read (batch 032) |
| 0x70004c9570 | 0xa94 | 1 | uses "MUGSHOT_NPC_INDEX" | string in the body |
| 0x70004ca028 | 0x804 | 1 | uses "mInit.maxModulationDests. " | string in the body |
| 0x70004ca954 | 0x50 | 0 | parses attribute text with atoi and stores result | body read (batch 032) |
| 0x70004ca9a4 | 0x50 | 0 | parses attribute with atoi and sets byte +0x172 | body read (batch 032) |
| 0x70004caa04 | 0x40 | 0 | frees buffer at +0x148 and clears count +0x140 | body read (batch 032) |
| 0x70004caa74 | 0x48 | 0 | converts attribute text with atoi and stores it | body read (batch 032) |
| 0x70004caabc | 0x18c | 0 | reads mode at +0x30, dispatches five setter helpers | body read (batch 032) |
| 0x70004cad60 | 0x6c | 0 | parses attribute with atoi, skipping when zero | body read (batch 032) |
| 0x70004cb210 | 0xf0 | 0 | creates element via f_700088fec0, parses id with atoi | body read (batch 032) |
| 0x70004cb39c | 0xc0 | 0 | copies name into buffer when +0x4ac is set | body read (batch 032) |
| 0x70004cb494 | 0x54 | 0 | parses attribute with atoi and applies it | body read (batch 032) |
| 0x70004cb4e8 | 0x58 | 0 | uses "SHM_personality" | string in the body |
| 0x70004cb5b4 | 0xe0 | 0 | plays tutorial movie chosen by atoi index via f_7000892ae0 | body read (batch 032) |
| 0x70004cb694 | 0x10c | 0 | copies movie path with strcpy and starts playback | body read (batch 032) |
| 0x70004cb850 | 0x90 | 0 | uses "ConfirmPressed" | string in the body |
| 0x70004cb934 | 0x178 | 1 | uses "Random" | string in the body |
| 0x70004cbaac | 0x118 | 0 | clears flag +0x4ac then appends text with memmove | body read (batch 032) |
| 0x70004cbbc4 | 0x118 | 1 | same clear-and-append path, tails f_70004cbcdc | body read (batch 032) |
| 0x70004cbcdc | 0x6c | 2 | vtable destructor releasing object at +0x158, tails f_70008a6f34 | body read (batch 032) |
| 0x70004cc304 | 0xa0 | 1 | uses "ShowSelections" | string in the body |
| 0x70004cc3a4 | 0x5c | 1 | uses "ShowBoost" | string in the body |
| 0x70004cc400 | 0x2c | 6 | uses "Exit" | string in the body |
| 0x70004cc464 | 0x100 | 2 | uses "PlayMovieBkgd" | string in the body |
| 0x70004cc564 | 0x2c | 2 | uses "StopMovie" | string in the body |
| 0x70004ccd20 | 0x264 | 1 | uses "SUCCESSFUL_GOALS_PERCENTAGE" | string in the body |
| 0x70004ccf84 | 0x724 | 1 | uses "%d%%" | string in the body |
| 0x70004cd7c4 | 0x4c | 2 | uses "ExitGoalSelection" | string in the body |
| 0x70004cdc74 | 0xc | 0 | uses "UserSelectedGoals" | string in the body |
| 0x70004cdfe4 | 0x14 | 4 | uses "vector" | string in the body |
| 0x70004ce210 | 0x2d4 | 1 | uses "PROGRESS_VALUE_STR" | string in the body |
| 0x70004ce4e4 | 0x8f0 | 1 | uses "%d%%" | string in the body |
| 0x70004cf9cc | 0xc | 0 | uses "RTTS_Goals" | string in the body |
| 0x70004d0770 | 0x9a0 | 1 | uses "^c%d^The ^c%d^%1 ^c%d^release ^c%d^%2 %3^c%d^." | string in the body |
| 0x70004d1110 | 0x1380 | 2 | uses "(%s %s) " | string in the body |
| 0x70004d252c | 0x28 | 1 | uses "transactions" | string in the body |
| 0x70004d2584 | 0x28 | 1 | uses "injury" | string in the body |
| 0x70004d262c | 0x28 | 1 | uses "waivers" | string in the body |
| 0x70004d2684 | 0x28 | 1 | uses "injuryduration" | string in the body |
| 0x70004d274c | 0x12c | 2 | uses "%.2d%s%.2d%s%.2d %s" | string in the body |
| 0x70004d2878 | 0x28 | 1 | uses "controller" | string in the body |
| 0x70004d28d0 | 0x28 | 1 | uses "difficulty" | string in the body |
| 0x70004d28f8 | 0x28 | 1 | uses "gameinprogresssituation" | string in the body |
| 0x70004d2950 | 0x28 | 1 | uses "gameresult" | string in the body |
| 0x70004d29ac | 0x28 | 1 | uses "leagueleaders" | string in the body |
| 0x70004d2a04 | 0x28 | 1 | uses "options" | string in the body |
| 0x70004d2a5c | 0x28 | 1 | uses "perpitchstats" | string in the body |
| 0x70004d2a84 | 0x28 | 1 | uses "playresult" | string in the body |
| 0x70004d2adc | 0x28 | 1 | uses "rttshighlightsmilestones" | string in the body |
| 0x70004d2b38 | 0x28 | 1 | uses "rttshighlightssituations" | string in the body |
| 0x70004d2bc4 | 0x28 | 1 | uses "rttsmilestonecategory" | string in the body |
| 0x70004d2bec | 0x28 | 1 | uses "rttspitchgrades" | string in the body |
| 0x70004d2c44 | 0x28 | 1 | uses "rttsquest" | string in the body |
| 0x70004d2ca0 | 0x28 | 1 | uses "seasonawards" | string in the body |
| 0x70004d2e6c | 0x54 | 1 | uses "%s%016X" | string in the body |
| 0x70004d2ec0 | 0x640 | 3 | uses "%s and %s %s" | string in the body |
| 0x70004d3c18 | 0xb4 | 1 | uses "HelpDescription" | string in the body |
| 0x70004d3fb8 | 0x28 | 0 | uses "HitZone" | string in the body |
| 0x70004d45b0 | 0x70c | 1 | uses "ATTRIBUTE_ORIG_VALUE" | string in the body |
| 0x70004d4ce0 | 0xf20 | 1 | uses "Arena_Matchup_Info" | string in the body |
| 0x70004d5d44 | 0x198 | 2 | constructs HitZone panel: memset, f_70004d65a4, f_70007d52bc | body read (batch 033) |
| 0x70004d5edc | 0x1a8 | 1 | constructs HitZone with operator new, f_70004d65a4, f_700183a6f4 | body read (batch 033) |
| 0x70004d65a4 | 0x1f0 | 5 | uses "HitZone" | string in the body |
| 0x70004d6880 | 0x508 | 1 | uses "ice. " | string in the body |
| 0x70004d7550 | 0x180 | 3 | uses "PlayerCard" | string in the body |
| 0x70004d76d0 | 0x1a0 | 62 | uses "PlayerCard" | string in the body |
| 0x70004d7870 | 0x1b8 | 3 | uses "PlayerCard" | string in the body |
| 0x70004d7a28 | 0xc | 0 | uses "PlayerCard" | string in the body |
| 0x70004d7b88 | 0x28 | 0 | uses "HitZone" | string in the body |
| 0x70004d7bb0 | 0x150 | 0 | uses "PlayerCardTab" | string in the body |
| 0x70004d7d00 | 0x14c | 0 | uses "PlayerCardTab" | string in the body |
| 0x70004d7e4c | 0x1a4 | 0 | uses "PlayerCardTab" | string in the body |
| 0x70004d80f0 | 0x2bc | 0 | uses "ShowPositionPlayerAttributes" | string in the body |
| 0x70004d83ac | 0x120 | 0 | uses "Position Player Stats Season" | string in the body |
| 0x70004d86e0 | 0x82c | 1 | uses "ATTRIBUTE_CATEGORY_IDX" | string in the body |
| 0x70004d8f30 | 0x12d0 | 1 | uses "Arena_Matchup_Info" | string in the body |
| 0x70004da30c | 0x84 | 1 | uses "PlayerCardTab" | string in the body |
| 0x70004da390 | 0x180 | 2 | constructs PlayerCardTab panel: memset, f_70004db000, f_70007d52bc | body read (batch 033) |
| 0x70004da510 | 0x180 | 1 | constructs PlayerCardTab with operator new and f_70004db000 | body read (batch 033) |
| 0x70004da6fc | 0xf4 | 0 | uses "PlayerCardTab" | string in the body |
| 0x70004da7f0 | 0xd0 | 4 | uses "Career Stats Player Injury OUT" | string in the body |
| 0x70004da934 | 0x6cc | 1 | uses "AvailableTabNamesList" | string in the body |
| 0x70004db000 | 0x250 | 5 | uses "PlayerCardTab" | string in the body |
| 0x70004db250 | 0x4d4 | 2 | uses "SelectStarter" | string in the body |
| 0x70004db820 | 0x4f0 | 1 | uses "ice. " | string in the body |
| 0x70004dc40c | 0x214 | 1 | uses "Position Player Stats Season" | string in the body |
| 0x70004dc620 | 0x1c0 | 1 | uses "PlayerCard_Old" | string in the body |
| 0x70004dc7e0 | 0x1cc | 1 | uses "PlayerCard_Old" | string in the body |
| 0x70004dc9ac | 0x1dc | 1 | uses "PlayerCard_Old" | string in the body |
| 0x70004dcb88 | 0xc | 0 | uses "PlayerCard_Old" | string in the body |
| 0x70004dcce8 | 0x174 | 3 | uses "CyclingHelp Hide QuickMenu BoldText" | string in the body |
| 0x70004dd770 | 0xb0 | 0 | queries Road to the Show save then calls f_70004de290 | body read (batch 033) |
| 0x70004dda60 | 0x25c | 10 | uses "SaveUtil" | string in the body |
| 0x70004ddce0 | 0xf0 | 0 | uses "ROAD TO THE SHOW" | string in the body |
| 0x70004dddd0 | 0x78 | 0 | queries Road to the Show flag via f_7000d74ba4 and f_70004ddffc | body read (batch 033) |
| 0x70004dde54 | 0xec | 10 | uses "ResetOnlineKeyboardState" | string in the body |
| 0x70004ddffc | 0x1dc | 2 | uses "ROAD TO THE SHOW" | string in the body |
| 0x70004de5f0 | 0x150 | 1 | uses "IS_DELETE_MODE" | string in the body |
| 0x70004deda8 | 0xc | 0 | uses "SaveUtil" | string in the body |
| 0x70004df8d0 | 0x228 | 0 | uses "HideProgressPopup_Immediate" | string in the body |
| 0x70004dfaf8 | 0x160 | 4 | uses "SaveDataOperationQueue" | string in the body |
| 0x70004dfd30 | 0x254 | 0 | uses "%d bytes" | string in the body |
| 0x70004e0958 | 0xc | 0 | uses "SaveUtil" | string in the body |
| 0x70004e1490 | 0x70 | 0 | uses "TeamTab" | string in the body |
| 0x70004e1510 | 0x310 | 0 | uses "Pitcher %s was removed from the bullpen due to FF event.  Make sure hi" | string in the body |
| 0x70004e1984 | 0xe4 | 0 | uses "Are you sure you want to exit Quick Manage? The remainder of this game" | string in the body |
| 0x70004e20c0 | 0x484 | 0 | uses "The %s have a position player on the mound." | string in the body |
| 0x70004e2808 | 0x134 | 1 | uses "PITCHER" | string in the body |
| 0x70004e293c | 0x1bc | 0 | uses "%s %s cannot be replaced." | string in the body |
| 0x70004e2af8 | 0xc8 | 0 | resolves position name via f_70004e712c, default NONE | body read (batch 033) |
| 0x70004e2bd0 | 0xe4 | 0 | selects PlayerCard widget by kind 2, calls f_70004d7550/f_70004d76d0 | body read (batch 033) |
| 0x70004e2cb4 | 0x4c | 0 | opens BoxScore panel, reads LD32[+0xc] of handle +0xda0 | body read (batch 033) |
| 0x70004e2d60 | 0x5c8 | 1 | uses "PLAYER_IN_ORDER" | string in the body |
| 0x70004e438c | 0xb4 | 0 | uses "SimManagerExitScreen" | string in the body |
| 0x70004e44a8 | 0x348 | 0 | uses "SimManagerView Pool" | string in the body |
| 0x70004e4b6c | 0x248 | 0 | uses "AnimateRunner_%d" | string in the body |
| 0x70004e5000 | 0x900 | 5 | uses "UpdateInningOver" | string in the body |
| 0x70004e70d4 | 0x58 | 1 | uses "SwitchMode" | string in the body |
| 0x70004e712c | 0x9ec | 2 | uses "Position Player" | string in the body |
| 0x70004e7be4 | 0x220 | 2 | uses "GameOver" | string in the body |
| 0x70004e7e04 | 0x6ac | 2 | uses "Caught Stealing" | string in the body |
| 0x70004e8604 | 0xc | 0 | uses "SportscastManager" | string in the body |
| 0x70004e8784 | 0x90 | 0 | uses "BoxScore" | string in the body |
| 0x70004e9be0 | 0x1878 | 1 | uses "^c%d^ (%s, %d-%d)" | string in the body |
| 0x70004eb4b4 | 0xe8 | 3 | uses "BoxScore" | string in the body |
| 0x70004eb59c | 0xc4 | 1 | uses "BoxScore" | string in the body |
| 0x70004eb660 | 0x100 | 1 | uses "BoxScore" | string in the body |
| 0x70004eb760 | 0x1290 | 1 | uses "QUIPMENT_ATTRIBUTE_VALUE" | string in the body |
| 0x70004ec9f0 | 0x1594 | 1 | uses "^c%d^ (%s, %d-%d)" | string in the body |
| 0x70004ee0f0 | 0x114 | 1 | reads the list at +0xda0 and formats a float with %1.2f | body read (batch 034) |
| 0x70004ee204 | 0x47c | 1 | formats two floats with %1.2f then hands off to f_70004ee8ac | body read (batch 034) |
| 0x70004ee690 | 0x1f8 | 1 | uses "SHOWDATE_TAB" | string in the body |
| 0x70004ef134 | 0xc | 0 | uses "BoxScore" | string in the body |
| 0x70004ef294 | 0x25c | 2 | uses "Help" | string in the body |
| 0x70004ef9d4 | 0x54 | 3 | uses "Help_ClearOverride" | string in the body |
| 0x70004efa90 | 0xd0 | 1 | uses "TEXTURETEMPLATE_TAB" | string in the body |
| 0x70004efb60 | 0x400 | 0 | uses "TeamAssociation" | string in the body |
| 0x70004f08e4 | 0x9c | 0 | guarded static init: acquire, register via f_70005485d0, release | body read (batch 034) |
| 0x70004f0980 | 0x98 | 0 | guarded static init of a second list via f_70005485d0 | body read (batch 034) |
| 0x70004f0c00 | 0x514 | 1 | uses "dynamic_difficulty" | string in the body |
| 0x70004f1114 | 0x564 | 2 | uses "BootFlowConfig" | string in the body |
| 0x70004f1678 | 0x170 | 2 | uses "UpdateDifficultyIndex" | string in the body |
| 0x70004f1a14 | 0xc | 0 | uses "BootFlowConfig" | string in the body |
| 0x70004f1c20 | 0x98 | 0 | uses "TOKEN_PROGRESS_FILL" | string in the body |
| 0x70004f1cb8 | 0x1c4 | 0 | uses "Inc_Tokens" | string in the body |
| 0x70004f1f70 | 0x474 | 1 | uses "SHOW_TOKENS_TALLY_PREV" | string in the body |
| 0x70004f2b28 | 0x100 | 1 | uses "%d%%" | string in the body |
| 0x70004f2d80 | 0x3a4 | 1 | uses "%d for %d" | string in the body |
| 0x70004f3124 | 0x254 | 1 | uses "%d.%d IP" | string in the body |
| 0x70004f33c8 | 0xc | 0 | uses "PostGameProgression" | string in the body |
| 0x70004f3530 | 0x640 | 0 | uses "AddPitchingListItem" | string in the body |
| 0x70004f3b80 | 0xe4 | 1 | uses "PITCHING_LIST_TYPE" | string in the body |
| 0x70004f3ccc | 0x444 | 1 | uses "%s %s" | string in the body |
| 0x70004f4230 | 0xc | 0 | uses "AmateurGameStats" | string in the body |
| 0x70004f4390 | 0x14 | 1 | uses "vector" | string in the body |
| 0x70004f44b0 | 0xb8 | 1 | uses "TEAM_LIST_COUNT" | string in the body |
| 0x70004f4bc0 | 0xc | 0 | uses "Celebration" | string in the body |
| 0x70004f4d20 | 0x14 | 1 | uses "vector" | string in the body |
| 0x70004f4dd0 | 0x160 | 1 | uses "MLB_TEAM_INTEREST_PLAYER" | string in the body |
| 0x70004f4f30 | 0x2a0 | 0 | uses "missions_progress" | string in the body |
| 0x70004f5c0c | 0xc | 0 | uses "InterestDetails" | string in the body |
| 0x70004fcc40 | 0x1f0 | 1 | uses "NUM_PERK_OPTIONS" | string in the body |
| 0x70004fce30 | 0x2a0 | 0 | uses "missions_progress" | string in the body |
| 0x70004fd0d0 | 0x1a4 | 0 | uses "missions_reward_info" | string in the body |
| 0x70004fd274 | 0x124 | 0 | uses "client_mission_ids" | string in the body |
| 0x70004fd3bc | 0x2c8 | 1 | uses "%s %s" | string in the body |
| 0x70004fd684 | 0x224 | 1 | uses "Missions_Reward_Info" | string in the body |
| 0x70004fdc94 | 0xc | 0 | uses "RTTS_Rewards" | string in the body |
| 0x70004fe290 | 0x110 | 1 | uses "COLLEGE_TEAM_IDX" | string in the body |
| 0x70004fe3c4 | 0x2cc | 1 | slot 9 row layout formatting %d - %d via f_70004fe690 | body read (batch 034) |
| 0x70004fe690 | 0x124 | 1 | uses "%d - %d" | string in the body |
| 0x70004fea04 | 0xc | 0 | uses "RttsCollegeBracket" | string in the body |
| 0x70004ff130 | 0x100 | 1 | uses "RTTS_BASERUNNING" | string in the body |
| 0x70004ff4b8 | 0xc | 0 | uses "GameControls" | string in the body |
| 0x70004ff618 | 0x44 | 0 | when byte +0x270 is 0xa, formats %s %s from +0x7a8 | body read (batch 034) |
| 0x70004ff694 | 0xa0 | 0 | atoi argument then sets end_date_selected via f_700075e64c | body read (batch 034) |
| 0x70004ff734 | 0xec | 0 | builds ordinal date text with snprintf using %s%dth | body read (batch 034) |
| 0x70004ff830 | 0x134 | 1 | uses "CURRENT_BATTER_TARGET_HRS" | string in the body |
| 0x70004ff988 | 0x1f0 | 1 | uses "%dth" | string in the body |
| 0x70004ffc1c | 0x154 | 1 | uses "%s %s" | string in the body |
| 0x70004ffd94 | 0xc | 0 | uses "GameInProgressView" | string in the body |
| 0x70004fff60 | 0x190 | 1 | uses "NUM_FILES_DEVICE" | string in the body |

</details>
<details>
<summary>0x7000500000 – 0x700053ffff · 205 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| 0x70005002ac | 0x190 | 0 | uses "DEVICE" | string in the body |
| 0x7000500920 | 0x498 | 0 | uses "%a %b %d %H:%M:%S %Y" | string in the body |
| 0x7000500ddc | 0xc | 0 | uses "DebugSaveDataTransfer" | string in the body |
| 0x70005011d0 | 0xb4 | 1 | uses "TRANSITION_MOVIE" | string in the body |
| 0x7000501678 | 0xe0 | 1 | uses "ACT_ClosedCaption_OFF" | string in the body |
| 0x70005019f0 | 0x118 | 0 | uses "ACT_QuickOn" | string in the body |
| 0x7000501b08 | 0x244 | 0 | uses "ACT_ClosedCaption_OFF" | string in the body |
| 0x7000501d4c | 0x130 | 1 | uses "ACT_ClosedCaption_OFF" | string in the body |
| 0x7000501e7c | 0x1ec | 1 | uses "ACT_CurrentToNext" | string in the body |
| 0x7000502068 | 0x1e4 | 1 | uses "CC_Text" | string in the body |
| 0x7000502260 | 0x38 | 1 | uses "MOVIE_CC" | string in the body |
| 0x70005022bc | 0xf8 | 1 | uses "MovieSprite" | string in the body |
| 0x7000502420 | 0x470 | 1 | uses "ATTRIBUTE_CATEGORY" | string in the body |
| 0x7000502d34 | 0xc4 | 0 | uses "Exit" | string in the body |
| 0x7000503730 | 0x154 | 1 | uses "New Goal Added!" | string in the body |
| 0x7000503884 | 0x158 | 1 | uses "Goal Complete" | string in the body |
| 0x70005039dc | 0x130 | 1 | uses "Message Received" | string in the body |
| 0x7000503b0c | 0x54 | 0 | dispatches ids 0x274..0x276 to Goal Complete, Message Received, New Goal | body read (batch 034) |
| 0x7000504144 | 0x1c | 2 | uses "vector" | string in the body |
| 0x7000504170 | 0x188 | 1 | uses "GAMES_AGAINST" | string in the body |
| 0x7000504614 | 0x86c | 1 | uses " vs. %s %s" | string in the body |
| 0x7000504e80 | 0x310 | 1 | appends std::to_string output to a buffer with strcat | body read (batch 034) |
| 0x7000505298 | 0x214 | 10 | uses "%s(E%d)" | string in the body |
| 0x7000505890 | 0x60 | 1 | Dear ImGui code | strings name the library |
| 0x7000505a70 | 0x2720 | 5 | uses "Scroll Chat Table Up" | string in the body |
| 0x7000509388 | 0x188 | 5 | Dear ImGui code | strings name the library |
| 0x7000509648 | 0x2b8 | 3 | Dear ImGui code | strings name the library |
| 0x7000509ca0 | 0xc0 | 4 | Dear ImGui code | strings name the library |
| 0x7000509d60 | 0x1b0 | 1 | Dear ImGui code | strings name the library |
| 0x7000509f10 | 0x1c0 | 3 | Dear ImGui code | strings name the library |
| 0x700050a0d0 | 0x130 | 3 | Dear ImGui code | strings name the library |
| 0x700050a250 | 0x190 | 6 | measures a string then draws it with the %*s%.*s format | body read (batch 034) |
| 0x700050a3e0 | 0x200 | 7 | uses "%*s%.*s" | string in the body |
| 0x700050a5e0 | 0x160 | 1 | draws a text row with %*s%.*s after strlen | body read (batch 034) |
| 0x700050b810 | 0x410 | 1 | Dear ImGui code | strings name the library |
| 0x700050bc20 | 0x170 | 9 | Dear ImGui code | strings name the library |
| 0x700050bd90 | 0x3ac | 9 | Dear ImGui code | strings name the library |
| 0x700050c13c | 0x11c | 2 | Dear ImGui code | strings name the library |
| 0x700050c258 | 0xcc | 3 | Dear ImGui code | strings name the library |
| 0x700050c324 | 0x18c | 2 | Dear ImGui code | strings name the library |
| 0x700050c650 | 0x150 | 6 | uses "SetActiveID() cancel MovingWindow " | string in the body |
| 0x700050c7a0 | 0x130 | 19 | Dear ImGui code | strings name the library |
| 0x700050c8d0 | 0xf0 | 5 | uses "SetActiveID() cancel MovingWindow " | string in the body |
| 0x700050ca50 | 0x70 | 6 | Dear ImGui code | strings name the library |
| 0x700050cac0 | 0x180 | 4 | Dear ImGui code | strings name the library |
| 0x700050cc40 | 0x270 | 5 | uses "##Foreground" | string in the body |
| 0x700050d0e0 | 0x40 | 5 | Dear ImGui code | strings name the library |
| 0x700050d260 | 0x150 | 1 | Dear ImGui code | strings name the library |
| 0x700050d3b0 | 0x320 | 9 | Dear ImGui code | strings name the library |
| 0x700050d7b0 | 0xe0 | 4 | Dear ImGui code | strings name the library |
| 0x700050d890 | 0x80 | 2 | Dear ImGui code | strings name the library |
| 0x700050da70 | 0x70 | 7 | Dear ImGui code | strings name the library |
| 0x700050dae0 | 0x130 | 2 | Dear ImGui code | strings name the library |
| 0x700050de30 | 0x120 | 2 | Dear ImGui code | strings name the library |
| 0x700050df50 | 0x140 | 1 | Dear ImGui code | strings name the library |
| 0x700050e090 | 0xf0 | 2 | Dear ImGui code | strings name the library |
| 0x700050e180 | 0x1c0 | 1 | Dear ImGui code | strings name the library |
| 0x700050e340 | 0x5d10 | 4 | Dear ImGui code | strings name the library |
| 0x7000514050 | 0x90 | 1 | Dear ImGui code | strings name the library |
| 0x70005140e0 | 0x3b0 | 4 | Dear ImGui code | strings name the library |
| 0x70005144c0 | 0x60 | 1 | Dear ImGui code | strings name the library |
| 0x7000514580 | 0x60 | 2 | Dear ImGui code | strings name the library |
| 0x70005145e0 | 0x200 | 2 | uses "%s/%s_%08X" | string in the body |
| 0x7000514840 | 0x1e0 | 2 | Dear ImGui code | strings name the library |
| 0x7000514a20 | 0x130 | 1 | Dear ImGui code | strings name the library |
| 0x7000514b50 | 0x200 | 2 | Dear ImGui code | strings name the library |
| 0x7000514e90 | 0x6f0 | 12 | Dear ImGui code | strings name the library |
| 0x7000515d40 | 0xd0 | 1 | Dear ImGui code | strings name the library |
| 0x7000515e10 | 0x290 | 1 | Dear ImGui code | strings name the library |
| 0x70005160a0 | 0x140 | 2 | Dear ImGui code | strings name the library |
| 0x70005161e0 | 0xa30 | 1 | Dear ImGui code | strings name the library |
| 0x7000516c10 | 0x120 | 2 | Dear ImGui code | strings name the library |
| 0x7000516d30 | 0x460 | 1 | Dear ImGui code | strings name the library |
| 0x7000517190 | 0x460 | 1 | Dear ImGui code | strings name the library |
| 0x70005175f0 | 0x1c0 | 1 | Dear ImGui code | strings name the library |
| 0x70005179a0 | 0x470 | 1 | Dear ImGui code | strings name the library |
| 0x7000517e10 | 0x490 | 1 | Dear ImGui code | strings name the library |
| 0x70005182a0 | 0x11c | 2 | Dear ImGui code | strings name the library |
| 0x70005183bc | 0x1e4 | 2 | Dear ImGui code | strings name the library |
| 0x70005185a0 | 0x190 | 1 | Dear ImGui code | strings name the library |
| 0x7000518730 | 0x110 | 3 | Dear ImGui code | strings name the library |
| 0x7000518840 | 0x170 | 1 | Dear ImGui code | strings name the library |
| 0x70005189b0 | 0xd0 | 1 | Dear ImGui code | strings name the library |
| 0x7000518bd0 | 0xe0 | 1 | Dear ImGui code | strings name the library |
| 0x7000518cb0 | 0xb0 | 1 | Dear ImGui code | strings name the library |
| 0x7000518da0 | 0x120 | 1 | Dear ImGui code | strings name the library |
| 0x7000518ec0 | 0x4b0 | 1 | Dear ImGui code | strings name the library |
| 0x7000519370 | 0x1c0 | 2 | Dear ImGui code | strings name the library |
| 0x70005198a0 | 0x50 | 8 | Dear ImGui code | strings name the library |
| 0x7000519980 | 0x60 | 6 | Dear ImGui code | strings name the library |
| 0x70005199f0 | 0x1b0 | 1 | Dear ImGui code | strings name the library |
| 0x7000519ba0 | 0x60 | 7 | Dear ImGui code | strings name the library |
| 0x7000519c00 | 0x2f0 | 3 | Dear ImGui code | strings name the library |
| 0x700051a370 | 0x70 | 2 | Dear ImGui code | strings name the library |
| 0x700051a570 | 0x1e0 | 2 | Dear ImGui code | strings name the library |
| 0x700051a790 | 0x220 | 2 | uses "##Tooltip_%02d" | string in the body |
| 0x700051a9b0 | 0x50 | 1 | Dear ImGui code | strings name the library |
| 0x700051aa00 | 0x2d0 | 1 | Dear ImGui code | strings name the library |
| 0x700051ae70 | 0x230 | 3 | Dear ImGui code | strings name the library |
| 0x700051b0a0 | 0x110 | 1 | Dear ImGui code | strings name the library |
| 0x700051b1b0 | 0x100 | 3 | Dear ImGui code | strings name the library |
| 0x700051b880 | 0xc0 | 1 | Dear ImGui code | strings name the library |
| 0x700051b940 | 0xa0 | 2 | Dear ImGui code | strings name the library |
| 0x700051b9e0 | 0x190 | 3 | Dear ImGui code | strings name the library |
| 0x700051be40 | 0x440 | 3 | Dear ImGui code | strings name the library |
| 0x700051c280 | 0x160 | 4 | Dear ImGui code | strings name the library |
| 0x700051c3e0 | 0x2f0 | 3 | Dear ImGui code | strings name the library |
| 0x700051c6d0 | 0x170 | 1 | Dear ImGui code | strings name the library |
| 0x700051c840 | 0x260 | 1 | Dear ImGui code | strings name the library |
| 0x700051ccc0 | 0x140 | 1 | uses "[docking] DockContextProcessUndockWindow window '%s', clear_persistent" | string in the body |
| 0x700051ced0 | 0x1b0 | 1 | Dear ImGui code | strings name the library |
| 0x700051d080 | 0x7fc | 1 | Dear ImGui code | strings name the library |
| 0x700051da00 | 0x4d0 | 3 | Dear ImGui code | strings name the library |
| 0x700051ded0 | 0x240 | 1 | Dear ImGui code | strings name the library |
| 0x700051e110 | 0x300 | 1 | Dear ImGui code | strings name the library |
| 0x700051e410 | 0x2d0 | 1 | Dear ImGui code | strings name the library |
| 0x700051e6e0 | 0x140 | 2 | Dear ImGui code | strings name the library |
| 0x700051e820 | 0x180 | 2 | Dear ImGui code | strings name the library |
| 0x700051e9f0 | 0xd5c | 1 | Dear ImGui code | strings name the library |
| 0x700051f7b0 | 0xf8 | 1 | Dear ImGui code | strings name the library |
| 0x700051f8a8 | 0x178 | 2 | Dear ImGui code | strings name the library |
| 0x700051fa20 | 0x4a0 | 2 | Dear ImGui code | strings name the library |
| 0x700051fec0 | 0x400 | 1 | Dear ImGui code | strings name the library |
| 0x70005203f0 | 0x50 | 1 | Dear ImGui code | strings name the library |
| 0x7000520440 | 0x470 | 3 | Dear ImGui code | strings name the library |
| 0x7000520930 | 0x430 | 1 | Dear ImGui code | strings name the library |
| 0x7000520d60 | 0x598 | 1 | Dear ImGui code | strings name the library |
| 0x70005215b0 | 0x590 | 2 | Dear ImGui code | strings name the library |
| 0x7000521b40 | 0x10c | 2 | Dear ImGui code | strings name the library |
| 0x7000521c4c | 0x128 | 5 | Dear ImGui code | strings name the library |
| 0x7000521d74 | 0xe0 | 3 | Dear ImGui code | strings name the library |
| 0x7000521e54 | 0xec | 3 | Dear ImGui code | strings name the library |
| 0x7000522060 | 0x60 | 4 | Dear ImGui code | strings name the library |
| 0x7000522170 | 0x5c | 1 | Dear ImGui code | strings name the library |
| 0x7000523cec | 0x650 | 2 | Dear ImGui code | strings name the library |
| 0x7000524994 | 0x14c | 4 | Dear ImGui code | strings name the library |
| 0x7000524ae0 | 0x730 | 1 | Dear ImGui code | strings name the library |
| 0x7000525210 | 0x210 | 2 | Dear ImGui code | strings name the library |
| 0x7000525420 | 0x11c | 7 | Dear ImGui code | strings name the library |
| 0x7000525bf0 | 0x170 | 3 | Dear ImGui code | strings name the library |
| 0x70005261e0 | 0x3c0 | 2 | SCREAM audio code | strings name the library |
| 0x7000526670 | 0x690 | 10 | Dear ImGui code | strings name the library |
| 0x7000527350 | 0x1d0 | 1 | Dear ImGui code | strings name the library |
| 0x7000527520 | 0x470 | 1 | Dear ImGui code | strings name the library |
| 0x7000527c90 | 0x450 | 1 | Dear ImGui code | strings name the library |
| 0x70005280e0 | 0x280 | 1 | Dear ImGui code | strings name the library |
| 0x7000528990 | 0xf0 | 2 | Dear ImGui code | strings name the library |
| 0x7000528a80 | 0x310 | 1 | Dear ImGui code | strings name the library |
| 0x7000528d90 | 0x140 | 3 | Dear ImGui code | strings name the library |
| 0x7000528ed0 | 0x240 | 1 | Dear ImGui code | strings name the library |
| 0x7000529110 | 0x4c0 | 1 | Dear ImGui code | strings name the library |
| 0x700052c1b0 | 0x4d0 | 3 | Dear ImGui code | strings name the library |
| 0x700052c680 | 0x1a0 | 1 | uses "%.*s%%d%s" | string in the body |
| 0x700052c820 | 0x310 | 1 | Dear ImGui code | strings name the library |
| 0x700052cde0 | 0x2d70 | 1 | Dear ImGui code | strings name the library |
| 0x700052fb50 | 0x1798 | 1 | Dear ImGui code | strings name the library |
| 0x70005313f0 | 0x50 | 1 | Dear ImGui code | strings name the library |
| 0x7000531440 | 0xf0 | 2 | Dear ImGui code | strings name the library |
| 0x7000531600 | 0x230 | 1 | Dear ImGui code | strings name the library |
| 0x7000531ad0 | 0x230 | 1 | Dear ImGui code | strings name the library |
| 0x7000531d70 | 0x770 | 2 | Dear ImGui code | strings name the library |
| 0x7000532680 | 0x11c | 2 | Dear ImGui code | strings name the library |
| 0x7000532910 | 0x1b0 | 1 | Dear ImGui code | strings name the library |
| 0x7000532ac0 | 0x110 | 1 | Dear ImGui code | strings name the library |
| 0x7000532c60 | 0x3f0 | 1 | Dear ImGui code | strings name the library |
| 0x7000533370 | 0x210 | 3 | Dear ImGui code | strings name the library |
| 0x7000533580 | 0x300 | 1 | Dear ImGui code | strings name the library |
| 0x7000533880 | 0x130 | 3 | Dear ImGui code | strings name the library |
| 0x7000533bf0 | 0xe0 | 1 | Dear ImGui code | strings name the library |
| 0x7000533cd0 | 0x240 | 3 | Dear ImGui code | strings name the library |
| 0x70005342e0 | 0x270 | 1 | Dear ImGui code | strings name the library |
| 0x7000534550 | 0x270 | 1 | Dear ImGui code | strings name the library |
| 0x7000534be0 | 0x270 | 1 | Dear ImGui code | strings name the library |
| 0x7000534e50 | 0x270 | 1 | Dear ImGui code | strings name the library |
| 0x70005354a0 | 0x270 | 1 | Dear ImGui code | strings name the library |
| 0x7000535b50 | 0x260 | 1 | Dear ImGui code | strings name the library |
| 0x7000535e20 | 0xb0 | 1 | Dear ImGui code | strings name the library |
| 0x7000535ed0 | 0x1d0 | 2 | Dear ImGui code | strings name the library |
| 0x70005361a0 | 0x4b8 | 1 | Dear ImGui code | strings name the library |
| 0x70005367c8 | 0x184 | 24 | uses "Warning: Cannot initialize allocator twice!" | string in the body |
| 0x700053715c | 0x88c | 1 | uses "Vulkan/SHADERS" | string in the body |
| 0x7000537f88 | 0x14 | 110 | uses "basic_string" | string in the body |
| 0x7000538478 | 0x248 | 1 | formats a value through std::iostream and locale calls | body read (batch 035) |
| 0x70005386c0 | 0x270 | 1 | JSON path parser calling f_70005390f0 and f_7000539520 | body read (batch 035) |
| 0x7000538930 | 0x42c | 1 | uses "string_view::substr" | string in the body |
| 0x7000538f24 | 0x1cc | 1 | writes number to stringbuf stream then frees buffer | body read (batch 035) |
| 0x70005390f0 | 0x1c0 | 2 | nlohmann JSON code | strings name the library |
| 0x70005392b0 | 0xf4 | 1 | asserts type byte 3 else aborts, moves string data | body read (batch 035) |
| 0x70005393a4 | 0x17c | 21 | grows string buffer with MemAlign, memmove, frees old | body read (batch 035) |
| 0x7000539be0 | 0x6e0 | 2 | uses "((\+/-)?[[:digit:]]+)(\.(([[:digit:]]+)?))?" | string in the body |
| 0x700053a2c0 | 0x300 | 1 | compiles digit regex once under guard, calls f_70005485d0 | body read (batch 035) |
| 0x700053a5c0 | 0xa8 | 1 | uses "spamfilter=" | string in the body |
| 0x700053c240 | 0x20 | 3 | uses "regex_error was thrown in -fno-exceptions mode" | string in the body |
| 0x700053c260 | 0x20 | 3 | uses "regex_error was thrown in -fno-exceptions mode" | string in the body |
| 0x700053c46c | 0x14 | 1 | uses "vector" | string in the body |
| 0x700053c68c | 0x14 | 6 | uses "vector" | string in the body |
| 0x700053c7c8 | 0x18 | 5 | uses "vector" | string in the body |
| 0x700053e204 | 0x1c | 3 | uses "vector" | string in the body |
| 0x700053e540 | 0x20 | 9 | uses "regex_error was thrown in -fno-exceptions mode" | string in the body |
| 0x700053e710 | 0x190 | 2 | copies regex node: operator new, f_7000544cb0, throws regex_error | body read (batch 035) |
| 0x700053edc0 | 0x14 | 2 | uses "regex_error was thrown in -fno-exceptions mode" | string in the body |
| 0x700053edec | 0x24 | 0 | releases std::__shared_weak_count then frees memory | body read (batch 035) |
| 0x700053f500 | 0x66c | 3 | builds regex repetition node with operator new, throws regex_error | body read (batch 035) |
| 0x700053fb6c | 0x54 | 3 | initialises locale facets and clears fields +0x8/+0x30 | body read (batch 035) |
| 0x700053fc80 | 0x14 | 8 | uses "regex_error was thrown in -fno-exceptions mode" | string in the body |

</details>
<details>
<summary>0x7000540000 – 0x700057ffff · 117 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| 0x7000540580 | 0x14 | 2 | uses "regex_error was thrown in -fno-exceptions mode" | string in the body |
| 0x7000540650 | 0x14 | 8 | uses "regex_error was thrown in -fno-exceptions mode" | string in the body |
| 0x7000540c30 | 0x14 | 6 | uses "regex_error was thrown in -fno-exceptions mode" | string in the body |
| 0x7000542810 | 0x20 | 9 | uses "regex_error was thrown in -fno-exceptions mode" | string in the body |
| 0x7000542ef0 | 0xd0 | 1 | two-char path throwing regex_error, calls f_7000542fc0 | body read (batch 035) |
| 0x70005439c0 | 0x14 | 5 | uses "regex_error was thrown in -fno-exceptions mode" | string in the body |
| 0x7000543d60 | 0x14 | 3 | uses "regex_error was thrown in -fno-exceptions mode" | string in the body |
| 0x7000544360 | 0x20 | 1 | uses "regex_error was thrown in -fno-exceptions mode" | string in the body |
| 0x700054450c | 0x14 | 1 | uses "vector" | string in the body |
| 0x7000544520 | 0x14 | 2 | uses "vector" | string in the body |
| 0x7000544810 | 0x20 | 4 | uses "regex_error was thrown in -fno-exceptions mode" | string in the body |
| 0x7000544830 | 0x14 | 4 | uses "regex_error was thrown in -fno-exceptions mode" | string in the body |
| 0x7000544c90 | 0x20 | 4 | uses "regex_error was thrown in -fno-exceptions mode" | string in the body |
| 0x7000544cb0 | 0x220 | 1 | parses repetition via f_70005452b0/f_7000544ed0, throws regex_error | body read (batch 035) |
| 0x7000544ed0 | 0x3e0 | 2 | builds repetition node, throws regex_error on bad form | body read (batch 035) |
| 0x70005465e0 | 0x11c | 1 | uses "DataStream callback thread create failed. " | string in the body |
| 0x7000546ac0 | 0x274 | 1 | uses "DS::WorkBufferAllocateLock" | string in the body |
| 0x7000547524 | 0x5c | 1 | uses "user" | string in the body |
| 0x70005485d0 | 0x158 | 434 | allocates object and builds path with f_70005702a0 | body read (batch 035) |
| 0x70005493d0 | 0x250 | 8 | uses "1.2.12" | string in the body |
| 0x7000549770 | 0x300 | 1 | uses "Zip Heap Pool" | string in the body |
| 0x7000549db4 | 0x1c | 7 | uses "vector" | string in the body |
| 0x7000549e00 | 0x90 | 14 | uses "FluxLabel" | string in the body |
| 0x7000549e90 | 0x90 | 14 | uses "float" | string in the body |
| 0x7000549f20 | 0x90 | 14 | uses "int32" | string in the body |
| 0x7000549fb0 | 0x90 | 17 | uses "bool" | string in the body |
| 0x700054a040 | 0x90 | 11 | uses "std::string" | string in the body |
| 0x700054b390 | 0x65e0 | 1 | uses "GlobalLabel" | string in the body |
| 0x7000551c1c | 0x98 | 1 | uses "%s%c%s" | string in the body |
| 0x7000551e58 | 0x68 | 2 | uses "FG:%s:%ld" | string in the body |
| 0x7000553010 | 0x260 | 1 | allocates an array and throws bad_array_new_length on misalignment | body read (batch 036) |
| 0x7000553270 | 0x20 | 2 | uses "vector" | string in the body |
| 0x700055a3b0 | 0xe0 | 4 | uses "Size: %.1f MB, Used: %.1f MB, Free: %.1f MB / Size: %zu bytes, Used: %" | string in the body |
| 0x700055a820 | 0x7b0 | 544 | uses "MemAlign - Unable to allocate %zu bytes from the %s pool" | string in the body |
| 0x700055b900 | 0x400 | 51 | uses "TempPoolName" | string in the body |
| 0x700055bd00 | 0x760 | 1 | names a temp pool with strncpy and the current thread | body read (batch 036) |
| 0x700055d340 | 0x110 | 1 | uses "DyingAssert: %s(%d) : %s -> %s " | string in the body |
| 0x700055d910 | 0x120 | 1 | uses "Unnamed" | string in the body |
| 0x700055da30 | 0x160 | 1 | uses "%-32s  (%$$11.3jd) %$$11.3jd %10s  %14s %14s  %+$$11.3jd %+10lld  %+$$" | string in the body |
| 0x700055db90 | 0x370 | 1 | uses "%s (Parent)" | string in the body |
| 0x700055e3c0 | 0x2c | 0 | uses "(unknown)" | string in the body |
| 0x7000567e84 | 0x108 | 1 | uses "Attempting to Free memory from a read-only DataAllocator..." | string in the body |
| 0x7000567f8c | 0xd0 | 1 | uses "Attempting to Free memory from a read-only DataAllocator..." | string in the body |
| 0x700056805c | 0x19c | 1 | uses "Attempting to Free memory from a read-only DataAllocator..." | string in the body |
| 0x70005681f8 | 0x18 | 1 | uses "vector" | string in the body |
| 0x7000568210 | 0x1a0 | 3 | uses "MTQThreadIdle" | string in the body |
| 0x7000569294 | 0x198 | 13 | uses "JSON Object will be in pool %p " | string in the body |
| 0x700056942c | 0x17c | 12 | uses "Destroying json object from %p " | string in the body |
| 0x70005697c0 | 0x140 | 2 | uses "label" | string in the body |
| 0x700056a550 | 0x1c8 | 8 | nlohmann JSON code | strings name the library |
| 0x700056a718 | 0x198 | 3 | nlohmann JSON code | strings name the library |
| 0x700056a8b0 | 0x5a0 | 3 | nlohmann JSON code | strings name the library |
| 0x700056ae50 | 0x280 | 4 | nlohmann JSON code | strings name the library |
| 0x700056b300 | 0x150 | 2 | nlohmann JSON code | strings name the library |
| 0x700056b450 | 0xc0 | 1 | nlohmann JSON code | strings name the library |
| 0x700056b510 | 0x1180 | 1 | uses "invalid string: forbidden character after backslash" | string in the body |
| 0x700056c690 | 0x700 | 2 | nlohmann JSON code | strings name the library |
| 0x700056cf7c | 0x1e4 | 2 | nlohmann JSON code | strings name the library |
| 0x700056d160 | 0x7e0 | 1 | nlohmann JSON code | strings name the library |
| 0x700056d940 | 0xb0 | 2 | uses "<U+%.4X>" | string in the body |
| 0x700056d9f0 | 0x550 | 3 | uses "; last read: '" | string in the body |
| 0x700056df40 | 0x840 | 2 | nlohmann JSON code | strings name the library |
| 0x700056e9c0 | 0x3c0 | 3 | uses "PackedPtrPool" | string in the body |
| 0x700056ed80 | 0x170 | 1 | uses "PackedPtrPool" | string in the body |
| 0x700056eef0 | 0x3f0 | 1 | uses "PackedPtrPool" | string in the body |
| 0x700056f2e0 | 0x3f0 | 1 | uses "PackedPtrPool" | string in the body |
| 0x70005701d8 | 0x14 | 13 | uses "basic_string" | string in the body |
| 0x70005702a0 | 0x544 | 1 | uses "%s:/NSW/%s" | string in the body |
| 0x7000570c70 | 0x33c | 0 | uses "$(PLATFORM)" | string in the body |
| 0x700057159c | 0x254 | 4 | uses "$(WORLD_PLATFORM)" | string in the body |
| 0x7000572e88 | 0xf8 | 0 | uses "%s/%s" | string in the body |
| 0x7000572f80 | 0x1d8 | 0 | uses "%s/%s" | string in the body |
| 0x7000573284 | 0x78 | 0 | uses "NSW/PatchLoaded.txt" | string in the body |
| 0x7000574620 | 0x210 | 9 | uses "Display Engine" | string in the body |
| 0x70005748ac | 0x34 | 84 | reads system tick and converts it to a time span | body read (batch 037) |
| 0x70005748e0 | 0x34 | 88 | reads system tick, converts to time span, tails f_7001c20ba0 | body read (batch 037) |
| 0x7000574940 | 0x300 | 1 | splits input with strtok, copies tokens, compares, inserts via f_7000574eb0 | body read (batch 037) |
| 0x7000574c40 | 0x1fc | 343 | formats variadic arguments with vsnprintf and prints with printf | body read (batch 037) |
| 0x70005750b0 | 0x1a0 | 1 | allocates a node with aligned allocator and links it into tree | body read (batch 037) |
| 0x70005752a0 | 0xd0 | 1 | creates nn::socket socket and maps error through f_7000575280 | body read (batch 037) |
| 0x7000575370 | 0x80 | 1 | calls nn::socket Shutdown and maps the error | body read (batch 037) |
| 0x70005753f0 | 0x60 | 1 | calls nn::socket Close and maps the error | body read (batch 037) |
| 0x7000575450 | 0x60 | 1 | calls nn::socket Bind with 16-byte address and maps error | body read (batch 037) |
| 0x70005754b0 | 0x200 | 1 | builds fd sets and calls nn::socket Select | body read (batch 037) |
| 0x70005756b0 | 0xb0 | 1 | calls nn::socket SendTo and maps the error | body read (batch 037) |
| 0x7000575760 | 0xc0 | 1 | calls nn::socket RecvFrom and stores byte count at [x0] | body read (batch 037) |
| 0x7000575830 | 0x50 | 1 | parses IPv4 text with nn::socket InetAton into address field | body read (batch 037) |
| 0x7000575880 | 0x40 | 1 | formats address with InetNtoa and copies string with memcpy | body read (batch 037) |
| 0x7000575990 | 0x70 | 1 | stores option value then calls nn::socket SetSockOpt | body read (batch 037) |
| 0x7000575a00 | 0x70 | 1 | masks input to one bit and calls SetSockOpt | body read (batch 037) |
| 0x7000575a70 | 0x70 | 1 | calls SetSockOpt with level 0x1001 then dispatches a vtable | body read (batch 037) |
| 0x7000575d20 | 0xe0 | 2 | validates identifier characters with isalpha and frees old buffer | body read (batch 037) |
| 0x7000575e00 | 0x310 | 19 | uses "quot" | string in the body |
| 0x7000576360 | 0x560 | 1 | uses "<![CDATA[" | string in the body |
| 0x7000576e00 | 0x528 | 1 | uses "Element nesting is too deep." | string in the body |
| 0x7000577328 | 0x198 | 7 | uses "Error=%s ErrorID=%d (0x%x) Line number=%d" | string in the body |
| 0x70005774c0 | 0x184 | 0 | compares tag name and reports error via f_7000577328 | body read (batch 037) |
| 0x7000577950 | 0xdc | 0 | compares name, reports error via f_7000577328, rebuilds via f_7000577a94 | body read (batch 037) |
| 0x7000577d10 | 0xe8 | 0 | compares tag name at x1+2, frees, reports error | body read (batch 037) |
| 0x7000577e60 | 0x15c | 1 | uses "xml version="1.0" encoding="UTF-8"" | string in the body |
| 0x70005780f0 | 0xb8 | 0 | parses tag name at x1+1 and reports error via f_7000577328 | body read (batch 037) |
| 0x7000578930 | 0x2cc | 1 | uses "XMLElement name=%s" | string in the body |
| 0x7000578ff0 | 0x120 | 0 | parses element name, skips spaces, checks nesting depth | body read (batch 037) |
| 0x700057aa94 | 0x74 | 1 | initializes decoder, checks libwebp version f_700057b6fc, calls f_700057bfb0 | body read (batch 037) |
| 0x700057abe0 | 0xd0 | 2 | initializes bit reader state with memset and pointer stores | body read (batch 037) |
| 0x700057af1c | 0x1e8 | 3 | lazily initializes a static and stores mode at +0x10 | body read (batch 037) |
| 0x700057b6fc | 0x154 | 9 | uses "1.2.12" | string in the body |
| 0x700057b850 | 0x1c0 | 1 | inflates a 128 KB window using zlib f_7001a5dd00 | body read (batch 037) |
| 0x700057c290 | 0x150 | 1 | uses "FRONTEND/SAVEDATA_KEY.BIN" | string in the body |
| 0x700057d560 | 0x250 | 2 | builds a std::string record and sets flag at +0x58 | body read (batch 037) |
| 0x700057d9b0 | 0x18c | 7 | grows container storage with operator new and memcpy, calls f_700057ea88 | body read (batch 037) |
| 0x700057e170 | 0x260 | 2 | lazily initializes a table sized from the count at +0x1c | body read (batch 037) |
| 0x700057e7e0 | 0x20 | 1 | uses "vector" | string in the body |
| 0x700057ea88 | 0x14 | 2 | uses "vector" | string in the body |
| 0x700057f1bc | 0x264 | 1 | constructs a statistics object and registers its table via f_700057f740 | body read (batch 037) |
| 0x700057f420 | 0x320 | 2 | builds stat-entry map with std::string keys starting at +0x158 | body read (batch 037) |
| 0x700057f740 | 0x950 | 1 | uses "Contact Hits (Perfect-Perfect)^n^" | string in the body |

</details>
<details>
<summary>0x7000580000 – 0x70005bffff · 161 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| 0x7000580830 | 0x850 | 1 | uses "Contact Hits (Perfect-Perfect)^n^" | string in the body |
| 0x7000581340 | 0x3a0 | 1 | rehashes table: picks next prime size and redistributes buckets | body read (batch 037) |
| 0x7000581eb0 | 0x3a0 | 1 | rehashes table: picks next prime and redistributes buckets | body read (batch 037) |
| 0x7000582b5c | 0x14 | 2 | uses "vector" | string in the body |
| 0x7000582fc0 | 0x190 | 2 | compiles a regex atom, calls f_7000583150, throws via f_7000544c90 | body read (batch 037) |
| 0x7000583150 | 0x180 | 4 | parses regex alternation terms, throws via f_7000544c90 | body read (batch 037) |
| 0x7000583b60 | 0x5b0 | 3 | regex parser handles quantifiers, throws via f_7000544810 | body read (batch 037) |
| 0x7000584110 | 0x1a0 | 1 | parses a regex escape atom, throws via f_7000540c30 | body read (batch 037) |
| 0x70005842b0 | 0x13c | 3 | parses a regex group node, throws via f_7000542810 | body read (batch 037) |
| 0x7000584f00 | 0xc0 | 2 | validates a two-character range, throws via f_7000542810 | body read (batch 037) |
| 0x7000584fc0 | 0xe0 | 1 | builds class node, frees temporary, throws on bad range | body read (batch 037) |
| 0x70005851f4 | 0x20c | 3 | parses quoted literal in regex, throws via f_7000540650 | body read (batch 037) |
| 0x7000585620 | 0x170 | 1 | allocates a class-name node and calls std::__get_classname | body read (batch 037) |
| 0x7000585790 | 0x210 | 1 | parses a regex escape sequence, throws via f_7000540c30 | body read (batch 037) |
| 0x70005859a0 | 0x418 | 2 | builds a regex subtree, throws via f_7000544810 | body read (batch 037) |
| 0x700058621c | 0xc4 | 1 | advances past a quote and parses literal via f_70005851f4 | body read (batch 037) |
| 0x7000586504 | 0x14 | 1 | uses "vector" | string in the body |
| 0x7000586518 | 0x18 | 2 | uses "vector" | string in the body |
| 0x70005866d0 | 0x470 | 2 | inserts into hash table, rehashes with __next_prime, calls f_70012059f0 | body read (batch 037) |
| 0x7000586b40 | 0x480 | 2 | inserts into hash table, rehashes with __next_prime, calls f_7001206120 | body read (batch 037) |
| 0x7000587350 | 0xc0 | 0 | converts a time via mktime to chrono and stores it at +0x8 | body read (batch 037) |
| 0x7000587478 | 0x18 | 0 | forwards field at +0x48 to Dear ImGui helper f_7000505950 | body read (batch 037) |
| 0x7000587b10 | 0x260 | 2 | uses "group_size" | string in the body |
| 0x7000587e2c | 0x1c4 | 1 | opens a file with fopen and parses it through std::filebuf | body read (batch 037) |
| 0x7000587ff0 | 0x724 | 1 | uses "visible_rect" | string in the body |
| 0x7000588880 | 0x70 | 1 | calls Dear ImGui helper on objects at +0x68 and +0x80 | body read (batch 037) |
| 0x7000588b04 | 0x14 | 1 | uses "vector" | string in the body |
| 0x7000588b18 | 0x14 | 2 | uses "vector" | string in the body |
| 0x7000588ce4 | 0x7c | 2 | Dear ImGui code | strings name the library |
| 0x7000588d60 | 0x8c | 2 | Dear ImGui code | strings name the library |
| 0x7000589120 | 0x5c4 | 1 | uses "false" | string in the body |
| 0x7000589b08 | 0xc8 | 1 | uses "Built: %s %s " | string in the body |
| 0x7000589d18 | 0x14 | 2 | uses "HInning: %d " | string in the body |
| 0x7000589d2c | 0x18 | 1 | uses "Score: %d to %d " | string in the body |
| 0x7000589d44 | 0xa4 | 1 | uses "Screen: none " | string in the body |
| 0x7000589de8 | 0x14 | 1 | uses "Module: %s " | string in the body |
| 0x7000589dfc | 0xe8 | 1 | uses "Score: %d to %d " | string in the body |
| 0x7000589ee4 | 0x1e8 | 1 | uses "unknown" | string in the body |
| 0x700058a0cc | 0x14 | 1 | uses "Online: %d " | string in the body |
| 0x700058a164 | 0x9c | 1 | uses "PauseState: none " | string in the body |
| 0x700058a200 | 0x29c | 0 | uses "%s [%d]: %s()-> %s " | string in the body |
| 0x700058a540 | 0x220 | 2 | uses "ERROR>>> could not load the changelist file." | string in the body |
| 0x700058a760 | 0xf0 | 0 | uses " SD-MLBMOBWIN-10" | string in the body |
| 0x700058c368 | 0x2a0 | 4 | uses ".$(EXT_TEX)" | string in the body |
| 0x700058cb58 | 0x27c | 3 | uses ".$(EXT_TEX)" | string in the body |
| 0x700058cdd4 | 0xec | 1 | uses ".$(EXT_TEX)" | string in the body |
| 0x700058edb0 | 0x2b4 | 1 | uses "TemplateSetCache" | string in the body |
| 0x7000590654 | 0x1c | 2 | uses "vector" | string in the body |
| 0x7000590790 | 0x1ac | 1 | uses "thread constructor failed" | string in the body |
| 0x70005909c0 | 0x294 | 1 | uses "unique_lock::unlock: not locked" | string in the body |
| 0x7000590c54 | 0x1c | 46 | uses "basic_string" | string in the body |
| 0x7000590ce0 | 0xa80 | 5 | SCREAM audio code | strings name the library |
| 0x7000591760 | 0xa80 | 5 | SCREAM audio code | strings name the library |
| 0x7000592220 | 0x214 | 1 | uses "<empty>" | string in the body |
| 0x7000592650 | 0x4e0 | 1 | uses "Display Engine" | string in the body |
| 0x7000592e70 | 0x80 | 5 | waits for the display kick, then releases with f_70005a1d20 | body read (batch 038) |
| 0x70005948e0 | 0x190 | 1 | allocates memory with MemAlign and inserts the block under mutex | body read (batch 038) |
| 0x70005958fc | 0x14 | 1 | uses "vector" | string in the body |
| 0x7000595a9c | 0x14 | 1 | uses "vector" | string in the body |
| 0x700059a690 | 0x3a84 | 1 | uses "nvnDeviceGetCurrentTimestampInNanoseconds" | string in the body |
| 0x700059e140 | 0x640 | 0 | handles kick completion and clears the fields at +0x14 and +0x1c | body read (batch 038) |
| 0x700059e780 | 0x250 | 1 | uses "KickCompletion" | string in the body |
| 0x700059f800 | 0x10e0 | 1 | uses "System Graphics" | string in the body |
| 0x70005a08e0 | 0x30 | 0 | allocator shim: MemAlign on the pool at +0xf08 | body read (batch 038) |
| 0x70005a0960 | 0x140 | 3 | applies a performance-mode change, reading bytes at +0xc55 | body read (batch 038) |
| 0x70005a0ec0 | 0x100 | 1 | uses "************** Performance Mode change detected: received msg Invalid " | string in the body |
| 0x70005a1330 | 0x3d0 | 2 | uses "hang in kick %u " | string in the body |
| 0x70005a1700 | 0x2b0 | 179 | uses "hang in kick %u " | string in the body |
| 0x70005a19b0 | 0xe0 | 5 | uses "hang in kick %u " | string in the body |
| 0x70005a1a90 | 0xe0 | 47 | uses "hang in kick %u " | string in the body |
| 0x70005a1da0 | 0x1b0 | 5 | uses "hang in kick %u " | string in the body |
| 0x70005a2110 | 0x60 | 1 | creates Display Engine and System Graphics once, guarded by +0xc48 | body read (batch 038) |
| 0x70005a286c | 0x14 | 1 | uses "vector" | string in the body |
| 0x70005a3dc0 | 0x360 | 1 | creates the depth buffer and post-resolve display targets, then submits | body read (batch 038) |
| 0x70005a4120 | 0x534 | 1 | uses "DisplayDepthBuffer" | string in the body |
| 0x70005a4654 | 0xdc | 2 | rebuilds the post-resolve target and resubmits the frame | body read (batch 038) |
| 0x70005a4ba8 | 0x7c8 | 2 | uses "PostResolveTarget" | string in the body |
| 0x70005a5c10 | 0x6e0 | 1 | uses "%s_%s_%s" | string in the body |
| 0x70005a63d0 | 0x54c | 15 | uses "%s.%s" | string in the body |
| 0x70005a6970 | 0x280 | 3 | case-insensitive name lookup over an array, returns match or 0 | body read (batch 039) |
| 0x70005a6c40 | 0x3ac | 5 | case-insensitive three-level lookup, returns int field at +0xc | body read (batch 039) |
| 0x70005a7080 | 0x14 | 2 | uses "vector" | string in the body |
| 0x70005a726c | 0x18 | 0 | unlinks the pointer read from x0 then frees it | body read (batch 039) |
| 0x70005a7284 | 0x18 | 0 | second unlink-and-free pair: stores next then frees node | body read (batch 039) |
| 0x70005a7690 | 0x30 | 0 | chooses command-buffer or control-memory allocator by mode | body read (batch 039) |
| 0x70005a76c0 | 0x1e0 | 1 | uses "free: command buffer: %p command memory: %p size: %zu " | string in the body |
| 0x70005a78a0 | 0x260 | 1 | uses "free: command buffer: 0x%p command memory: 0x%p size: %zu " | string in the body |
| 0x70005a7d44 | 0x2dc | 2 | uses "command_buffer_%d.bin" | string in the body |
| 0x70005a82f0 | 0x2f0 | 1 | uses "alloc: command buffer: %p command memory: %p size: %zu " | string in the body |
| 0x70005a85e0 | 0x2d4 | 2 | uses "alloc: command buffer: %p control memory: %p size: %zu " | string in the body |
| 0x70005a88b4 | 0x1cc | 2 | copies data with memcpy then virtual-dispatches via +0x908 | body read (batch 039) |
| 0x70005a8b30 | 0x2ac | 1 | copies command-buffer bytes with memcpy then tail-calls f_70005a8df0 | body read (batch 039) |
| 0x70005a8ddc | 0x14 | 2 | uses "vector" | string in the body |
| 0x70005a8e4c | 0x68 | 1 | allocates a 0x230-byte object, zeroes tail, stores at +0x8 | body read (batch 039) |
| 0x70005a8ed8 | 0x58 | 1 | ASTC codec code | strings name the library |
| 0x70005a8f40 | 0x78 | 0 | destructor releases children then frees, uses +0x107000 region | body read (batch 039) |
| 0x70005a9070 | 0x54 | 0 | frees every node in the list reached from +0x10 | body read (batch 039) |
| 0x70005a90c4 | 0xa8 | 3 | allocates a 0x230-byte object and forwards to f_70005a78a0 | body read (batch 039) |
| 0x70005a916c | 0x80 | 0 | uses "InitializeFrom: %p GC From: %p To: %p " | string in the body |
| 0x70005a91f4 | 0xf8 | 1 | uses "Null" | string in the body |
| 0x70005a948c | 0x1c8 | 1 | ASTC codec code | strings name the library |
| 0x70005a9654 | 0x1bc | 1 | converts two colour components with powf and packs them | body read (batch 039) |
| 0x70005a9960 | 0x684 | 3 | uses "quadConstBuffer" | string in the body |
| 0x70005aa510 | 0x3c0 | 1 | issues a quad draw through f_70005a9960 (quadConstBuffer) | body read (batch 039) |
| 0x70005aa8d0 | 0xb70 | 2 | constructs a mutex-guarded container with thread-local destructor | body read (batch 039) |
| 0x70005acd30 | 0x98 | 0 | destructor storing a vtable-derived pointer at +0 then freeing | body read (batch 039) |
| 0x70005ad300 | 0x370 | 2 | copies a hash table, sizing buckets with __next_prime | body read (batch 039) |
| 0x70005ad670 | 0x260 | 1 | allocates 8-aligned bucket storage and constructs entries | body read (batch 039) |
| 0x70005adb80 | 0xe0 | 2 | copies 0xf4 bytes of record state with memcpy | body read (batch 039) |
| 0x70005af4f4 | 0x314 | 61 | allocates width*height graphics memory and fills the descriptor | body read (batch 039) |
| 0x70005afe4c | 0x13c | 8 | zero-fills a 0x4000-byte region at +0x410 | body read (batch 039) |
| 0x70005b0720 | 0x580 | 2 | GPU-state emission path building a command batch | body read (batch 039) |
| 0x70005b12e0 | 0xb0 | 1 | attaches an object at +0x380 to s_pEngineGraphicsContext | body read (batch 039) |
| 0x70005b19e0 | 0x1b0 | 0 | nninitStartup | exported symbol |
| 0x70005b1bd0 | 0x3d0 | 1 | uses "ShaderBank" | string in the body |
| 0x70005b1fb0 | 0x120 | 1 | uses "Persistent Onion" | string in the body |
| 0x70005b20d0 | 0x1c0 | 1 | uses "Persistent Shader Memory" | string in the body |
| 0x70005b2290 | 0xd0 | 1 | uses "Global" | string in the body |
| 0x70005b2360 | 0x1f0 | 2 | uses "Graphics Allocation" | string in the body |
| 0x70005b2550 | 0xb0 | 20 | uses "Graphics Allocation" | string in the body |
| 0x70005b2810 | 0x30 | 2 | aligned allocation from the allocator at +0xd38 | body read (batch 039) |
| 0x70005b29c0 | 0x210 | 1 | uses "alloc_failed_report.txt" | string in the body |
| 0x70005b2bd0 | 0x130 | 33 | allocation wrapper reporting failure to alloc_failed_report.txt | body read (batch 039) |
| 0x70005b2da0 | 0xa0 | 69 | free path through nn::mem::StandardAllocator at +0xd08 | body read (batch 039) |
| 0x70005b2f50 | 0x150 | 1 | prints allocator statistics and reports a failed allocation | body read (batch 039) |
| 0x70005b30a0 | 0x10 | 4060 | operator new | exported symbol |
| 0x70005b30b0 | 0x10 | 634 | operator new[] | exported symbol |
| 0x70005b30c0 | 0x10 | 2 | operator new | exported symbol |
| 0x70005b30d0 | 0x10 | 0 | operator new[] | exported symbol |
| 0x70005b3168 | 0x18 | 2 | copies a 0x84-byte descriptor with memcpy | body read (batch 039) |
| 0x70005b35d0 | 0x100 | 4 | searches the program array at +0xc8 by strcmp | body read (batch 039) |
| 0x70005b3770 | 0x2bf0 | 2 | uses "gl_GlobalInvocationID" | string in the body |
| 0x70005b68d0 | 0x11a0 | 1 | uses "ERROR: NVN_ShaderProgram::CreateInputLayout: InputLayout "%s" contains" | string in the body |
| 0x70005b7b8c | 0x274 | 2 | inserts an input-layout element, shifting the vector with memmove | body read (batch 039) |
| 0x70005b7e00 | 0x170 | 2 | destroys input-layout vector storage, deleting its array | body read (batch 039) |
| 0x70005b7f7c | 0x14 | 1 | uses "vector" | string in the body |
| 0x70005b7f90 | 0x14 | 2 | uses "vector" | string in the body |
| 0x70005b7fa4 | 0x14 | 3 | uses "vector" | string in the body |
| 0x70005b7fb8 | 0x18 | 2 | uses "vector" | string in the body |
| 0x70005b9af8 | 0x18 | 1 | uses "vector" | string in the body |
| 0x70005b9b10 | 0x360 | 1 | grows a hash table, allocating buckets via __next_prime | body read (batch 039) |
| 0x70005b9e70 | 0x260 | 1 | allocates 8-aligned bucket array and constructs nodes | body read (batch 039) |
| 0x70005bad40 | 0x180 | 2 | compares two table entries by their name strings | body read (batch 039) |
| 0x70005baec0 | 0x190 | 3 | three-way key comparison using strcmp and an int field | body read (batch 039) |
| 0x70005bb050 | 0x260 | 1 | equality test combining the key comparison helpers | body read (batch 039) |
| 0x70005bb2b0 | 0x12c | 3 | compares keys then reports mismatch via f_700000e650 | body read (batch 039) |
| 0x70005bb3dc | 0x14 | 2 | uses "vector" | string in the body |
| 0x70005bb530 | 0x20 | 3 | uses "vector" | string in the body |
| 0x70005bb550 | 0x250 | 5 | rebuilds the shader resource list, moving entries with memmove | body read (batch 039) |
| 0x70005bd170 | 0x80 | 173 | copies a 0xf4-byte state block and mirrors flag +0x1ec | body read (batch 039) |
| 0x70005bd360 | 0xc0 | 2 | finds a program by name using strcmp | body read (batch 039) |
| 0x70005bddd0 | 0xd0 | 2 | name lookup then adjusts the +0xf40 region pointer | body read (batch 039) |
| 0x70005bdea0 | 0xe0 | 3 | strcmp lookup walking the list at +0xa8 | body read (batch 039) |
| 0x70005bdf80 | 0x1c0 | 1 | combines lookup helpers to match a shader by name | body read (batch 039) |
| 0x70005be140 | 0xb0 | 3 | name lookup wrapper adjusting the +0xf40 pointer | body read (batch 039) |
| 0x70005be290 | 0x270 | 1 | interns a name string in the table at +0xbc8 | body read (batch 039) |
| 0x70005be500 | 0x4a0 | 1 | hash-table lookup or insert comparing keys with memcmp | body read (batch 039) |
| 0x70005bec40 | 0x230 | 1 | key comparison via memcmp then tail into f_70005c1610 | body read (batch 039) |
| 0x70005beec0 | 0x90 | 12 | uses "Texture" | string in the body |
| 0x70005bf000 | 0x130 | 2 | constructs a Flux class-broker handle from +0x1f8 | body read (batch 039) |
| 0x70005bf544 | 0x24 | 0 | deleting destructor: f_70005bf130 then free | body read (batch 039) |

</details>
<details>
<summary>0x70005c0000 – 0x70005fffff · 142 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| 0x70005c00e0 | 0xd4 | 4 | copies a 0x40-byte name into +0x98 with strncpy | body read (batch 039) |
| 0x70005c0260 | 0x518 | 1 | decodes a stream, logging failures with %s and %d | body read (batch 039) |
| 0x70005c0798 | 0x78 | 0 | broadcasts a method call via Method_Broadcaster at +0x220 | body read (batch 039) |
| 0x70005c0810 | 0x308 | 1 | uses "Method_Broadcaster" | string in the body |
| 0x70005c0c58 | 0x1c0 | 0 | creates a 0x50-byte broadcast node and inserts it | body read (batch 039) |
| 0x70005c0f90 | 0x380 | 204 | inserts a node into the broadcaster map, growing when needed | body read (batch 039) |
| 0x70005c1310 | 0x260 | 1 | allocates the 8-aligned bucket array for the map | body read (batch 039) |
| 0x70005c1570 | 0x14 | 205 | uses "vector" | string in the body |
| 0x70005c158c | 0x28 | 0 | allocates a 0x10-byte handle holding a vtable-derived pointer | body read (batch 039) |
| 0x70005c15d0 | 0x40 | 0 | uses "%s %d x %d" | string in the body |
| 0x70005c1770 | 0x90 | 0 | uses "Texture" | string in the body |
| 0x70005c1800 | 0xf4 | 0 | uses "Texture" | string in the body |
| 0x70005c1c70 | 0x1c0 | 1 | uses "FluxClassBroker_T<YourClassName> s_YourClassName_ClassBroker([](FluxCl" | string in the body |
| 0x70005c22bc | 0x88c | 3 | uses "CopyTextureWithSwizzle: source %s:%d:%d dest %s:%d:%d" | string in the body |
| 0x70005c2ce8 | 0x320 | 2 | maps a pixel format to BC1_UNORM_NO_ALPHA and creates the texture | body read (batch 039) |
| 0x70005c3270 | 0x1dc | 1 | uploads a BC1 texture: creates it then commits via f_7000595460 | body read (batch 039) |
| 0x70005c344c | 0x174 | 1 | allocates a texture object and initialises its header | body read (batch 039) |
| 0x70005c3958 | 0x28 | 0 | deleting destructor: f_70005c3690 then free | body read (batch 039) |
| 0x70005c3980 | 0x2a0 | 0 | locked insert into a mutex-guarded map via f_70005c6a20 | body read (batch 039) |
| 0x70005c3c20 | 0x470 | 2 | mutex-protected map update calling f_70005c6a20 | body read (batch 039) |
| 0x70005c4090 | 0x2f0 | 1 | locked lookup in the map at +0x40000 via f_70005c7dd0 | body read (batch 039) |
| 0x70005c49a0 | 0xa50 | 1 | long mutex-guarded rebuild of the +0x40000 container | body read (batch 039) |
| 0x70005c57b0 | 0x270 | 1 | mutex-guarded insertion keyed by the +0x20f flag | body read (batch 039) |
| 0x70005c5a20 | 0x670 | 2 | streams a file, reporting failures as %s (%d) | body read (batch 039) |
| 0x70005c6090 | 0x8f0 | 1 | allocates a shared object and builds its control block | body read (batch 039) |
| 0x70005c6980 | 0xa0 | 1 | walks and frees a node chain starting at x1 | body read (batch 039) |
| 0x70005c7194 | 0x1c | 1 | uses "vector" | string in the body |
| 0x70005c71b0 | 0x3a0 | 1 | grows a hash map: allocates buckets and rehashes | body read (batch 039) |
| 0x70005c7550 | 0x260 | 2 | allocates 8-aligned bucket storage for the map | body read (batch 039) |
| 0x70005c77b0 | 0x3c0 | 2 | second map-growth path allocating buckets | body read (batch 039) |
| 0x70005c7b70 | 0x260 | 1 | allocates the bucket array and constructs nodes for growth | body read (batch 039) |
| 0x70005c81d0 | 0x3b0 | 1 | grows another map: allocate buckets then rehash | body read (batch 039) |
| 0x70005ca0c4 | 0x14 | 2 | uses "vector" | string in the body |
| 0x70005ca0d8 | 0x18 | 2 | uses "vector" | string in the body |
| 0x70005cb800 | 0x160 | 1 | constructs a thread with its mutex and condition variable | body read (batch 040) |
| 0x70005cca70 | 0x20 | 1 | uses "vector" | string in the body |
| 0x70005ccc4c | 0x14 | 3 | uses "vector" | string in the body |
| 0x70005ccc60 | 0x20 | 3 | uses "vector" | string in the body |
| 0x70005cd9d0 | 0x20 | 1 | uses "vector" | string in the body |
| 0x70005cef54 | 0x6c | 2 | validates the TX12 texture magic then tail-calls f_70005cea40 | body read (batch 040) |
| 0x70005cefc0 | 0x190 | 6 | allocates and memsets vector storage from the pool | body read (batch 040) |
| 0x70005cf380 | 0x5e0 | 3 | loads a stadium texture, building the path from /Stadiums/ | body read (batch 040) |
| 0x70005cf960 | 0xf00 | 1 | uses "/Stadiums/" | string in the body |
| 0x70005d0a2c | 0x24 | 1 | constructs a std::string from the given string view | body read (batch 040) |
| 0x70005d0a50 | 0xf8 | 1 | upper-cases a string in place with toupper | body read (batch 040) |
| 0x70005d0b48 | 0x1e8 | 1 | allocates a 0x70-byte asset named with .$(EXT_TEX) | body read (batch 040) |
| 0x70005d14d0 | 0x1f0 | 1 | uses "%s%s" | string in the body |
| 0x70005d16c0 | 0x184 | 1 | allocates and memsets an array from the memory pool | body read (batch 040) |
| 0x70005d1844 | 0x14 | 1 | uses "vector" | string in the body |
| 0x70005d2744 | 0x140 | 1 | uses "ScratchTexturePool" | string in the body |
| 0x70005d2884 | 0x1d0 | 1 | uses "Tex Hash Cache" | string in the body |
| 0x70005d2aa0 | 0x1348 | 1 | uses "BlackOpaqueTexture" | string in the body |
| 0x70005d3de8 | 0x240 | 1 | uses "MainDisplayDepthBuffer" | string in the body |
| 0x70005d4028 | 0x3e0 | 1 | uses "TextureScratchPool_WorkerThread #%d" | string in the body |
| 0x70005d49c0 | 0x500 | 5 | decodes a texture stream, reporting failures via f_70005d5db0 | body read (batch 040) |
| 0x70005d55ac | 0x14 | 3 | uses "vector" | string in the body |
| 0x70005d5db0 | 0x250 | 7 | uses "Failed for %s (%d) stream %d  comp: %d  uncomp: %d  src: 0x%x dest: 0x" | string in the body |
| 0x70005d6140 | 0x184 | 1 | allocates and memsets vector storage from the pool | body read (batch 040) |
| 0x70005d62c4 | 0x14 | 1 | uses "vector" | string in the body |
| 0x70005d6390 | 0x610 | 1 | decodes a compressed texture stream, size from +0x1c0 | body read (batch 040) |
| 0x70005d69a0 | 0x270 | 1 | retries a stream decode, yielding with sched_yield | body read (batch 040) |
| 0x70005d7e60 | 0xaa0 | 1 | uses "InputLayoutPool" | string in the body |
| 0x70005d8be0 | 0x2a0 | 6 | creates an NVN shader input layout, logging errors | body read (batch 040) |
| 0x70005d91a0 | 0x1a0 | 1 | uses "BufferDesc" | string in the body |
| 0x70005d9340 | 0x33c | 1 | uses "ProgressiveMesh" | string in the body |
| 0x70005d967c | 0x174 | 1 | uses "InputLayout" | string in the body |
| 0x70005d9ab0 | 0x1e0 | 20 | registers an input layout, deduplicating through the pool | body read (batch 040) |
| 0x70005da810 | 0x400 | 1 | uses "<empty>" | string in the body |
| 0x70005dad20 | 0x2b8 | 1 | uses "ComponentDesc" | string in the body |
| 0x70005dd060 | 0x20 | 2 | uses "vector" | string in the body |
| 0x70005dd430 | 0x200 | 16 | nlohmann JSON code | strings name the library |
| 0x70005dd630 | 0x180 | 17 | serialises a component into nlohmann JSON | body read (batch 040) |
| 0x70005dd7b0 | 0x1d0 | 17 | nlohmann JSON code | strings name the library |
| 0x70005dd980 | 0x180 | 18 | writes a component object into nlohmann JSON | body read (batch 040) |
| 0x70005dde6c | 0x14 | 9 | uses "vector" | string in the body |
| 0x70005ddf40 | 0x90 | 3 | uses "Engine::ePrecompiledBlending" | string in the body |
| 0x70005ddfd0 | 0x220 | 0 | initialises render-state objects including blend mode kMODULATE_ALPHA_SATURATE | body read (batch 040) |
| 0x70005de1f0 | 0x560 | 1 | uses "kMODULATE_ALPHA_SATURATE" | string in the body |
| 0x70005ded00 | 0x90 | 5 | uses "EventMan::SetInterfaceType" | string in the body |
| 0x70005dee24 | 0x78ec | 1 | uses "AudioBallGetsPastFielder" | string in the body |
| 0x70005e7a9c | 0x154 | 1 | uses "*(*(*(*(*(*( KNUCLE SEED %d " | string in the body |
| 0x70005e95d0 | 0x460 | 1 | registers a Flux entry class under a global label | body read (batch 040) |
| 0x70005e9a30 | 0x200 | 1 | uses "FluxEntryClassBroker" | string in the body |
| 0x70005e9e6c | 0xb0 | 1 | uses "FluxEntryClassBroker" | string in the body |
| 0x70005eadd0 | 0x380 | 2 | grows hash table: __next_prime bucket count, then allocates nodes | body read (batch 041-a) |
| 0x70005eb5ec | 0x14 | 8 | uses "vector" | string in the body |
| 0x70005ed0f0 | 0x90 | 1 | uses "FluxDependency" | string in the body |
| 0x70005ed220 | 0xcd4 | 1 | uses "test message, pls igonre" | string in the body |
| 0x70005edef4 | 0x1ec | 1 | one-time init of member +0x5f8 under mutex and guard | body read (batch 041-a) |
| 0x70005eed00 | 0x190 | 1 | uses "FluxDependency" | string in the body |
| 0x70005eee90 | 0x470 | 1 | uses "FluxDependency" | string in the body |
| 0x70005ef9a4 | 0x1d0 | 1 | calls f_70005ef740 then scales the result with powf | body read (batch 041-a) |
| 0x70005f0278 | 0x1c8 | 2 | invokes Method_OnDestroyNode on the node then releases it | body read (batch 041-a) |
| 0x70005f1148 | 0x90 | 0 | guarded lazy init returning the singleton at +0xbd8 | body read (batch 041-a) |
| 0x70005f11d8 | 0xf4 | 0 | guarded init at +0xbd8 then tail f_70005f14ec | body read (batch 041-a) |
| 0x70005f1500 | 0x90 | 0 | guarded lazy init returning the singleton at +0xbc8 | body read (batch 041-a) |
| 0x70005f1590 | 0xf4 | 0 | guarded init at +0xbc8 then tail f_70005f1c6c and free | body read (batch 041-a) |
| 0x70005f18c0 | 0x90 | 0 | uses "FluxDependency" | string in the body |
| 0x70005f1950 | 0xf4 | 0 | uses "FluxDependency" | string in the body |
| 0x70005f1c74 | 0x1c | 2 | uses "vector" | string in the body |
| 0x70005f3fd0 | 0xf0 | 1 | computes an atan2f angle and builds the rotation with sinf/cosf | body read (batch 041-a) |
| 0x70005f40c0 | 0x110 | 3 | computes a rotation from the angle at x0+0x18 with sinf/cosf | body read (batch 041-a) |
| 0x70005f4380 | 0x60 | 2 | reports deleted-object misuse then constructs the object at frame-0x8 | body read (batch 041-b) |
| 0x70005f43e0 | 0x40 | 2 | uses "%.5f" | string in the body |
| 0x70005f4420 | 0x200 | 0 | uses "Please Add label to GetFluxConvertAttributeLabel" | string in the body |
| 0x70005f4620 | 0x90 | 2 | uses "Method_RecurseGroup" | string in the body |
| 0x70005f4800 | 0x570 | 3 | uses "NodeList" | string in the body |
| 0x70005f4ec0 | 0x90 | 22 | uses "FluxGroup" | string in the body |
| 0x70005f6644 | 0x11c | 4 | uses "FluxGroup" | string in the body |
| 0x70005f6fbc | 0x208 | 2 | uses "Method_RecurseGroup" | string in the body |
| 0x70005f7310 | 0x330 | 2 | uses "Method_RecurseGroup" | string in the body |
| 0x70005f7640 | 0x230 | 2 | uses "Method_RecurseGroup" | string in the body |
| 0x70005f7ce0 | 0x220 | 1 | sorts the node array with qsort then visits it via f_70005f7f00 | body read (batch 041-b) |
| 0x70005f86f0 | 0x260 | 0 | uses "FluxNodeGroup" | string in the body |
| 0x70005f8950 | 0x310 | 1 | uses "Method_Broadcaster" | string in the body |
| 0x70005f8c60 | 0x210 | 1 | uses "Method_Broadcaster" | string in the body |
| 0x70005f8e70 | 0x260 | 1 | uses "Method_RecurseGroup" | string in the body |
| 0x70005f90d0 | 0x310 | 1 | uses "Method_Broadcaster" | string in the body |
| 0x70005f93e0 | 0x310 | 1 | uses "Method_Broadcaster" | string in the body |
| 0x70005f96f0 | 0x204 | 1 | uses "Method_Broadcaster" | string in the body |
| 0x70005f9f88 | 0x1c | 0 | uses "%d members." | string in the body |
| 0x70005fa118 | 0x90 | 0 | uses "Method_RecurseGroup" | string in the body |
| 0x70005faca0 | 0x90 | 0 | uses "FluxGroup" | string in the body |
| 0x70005fad30 | 0xf4 | 0 | uses "FluxGroup" | string in the body |
| 0x70005fb1d4 | 0x1c | 5 | uses "vector" | string in the body |
| 0x70005fb570 | 0x1c0 | 1 | uses "FluxClassBroker_T<YourClassName> s_YourClassName_ClassBroker([](FluxCl" | string in the body |
| 0x70005fb730 | 0x1c0 | 1 | nlohmann JSON code | strings name the library |
| 0x70005fba60 | 0xe0 | 1 | nlohmann JSON code | strings name the library |
| 0x70005fbb90 | 0x1d0 | 1 | nlohmann JSON code | strings name the library |
| 0x70005fbe80 | 0x1a0 | 1 | nlohmann JSON code | strings name the library |
| 0x70005fc354 | 0x1c | 1 | uses "vector" | string in the body |
| 0x70005fc904 | 0x1c | 1 | uses "vector" | string in the body |
| 0x70005fca50 | 0x90 | 1 | uses "FluxFileGuid" | string in the body |
| 0x70005fe5b0 | 0x90 | 0 | uses "FluxFileGuid" | string in the body |
| 0x70005fe640 | 0xf4 | 0 | uses "FluxFileGuid" | string in the body |
| 0x70005fe970 | 0x90 | 0 | uses "FluxFileGuidManager" | string in the body |
| 0x70005fea00 | 0xf4 | 0 | uses "FluxFileGuidManager" | string in the body |
| 0x70005fed20 | 0x1c0 | 5 | uses "FluxClassBroker_T<YourClassName> s_YourClassName_ClassBroker([](FluxCl" | string in the body |
| 0x70005feee0 | 0x1c0 | 15 | nlohmann JSON code | strings name the library |
| 0x70005ff210 | 0xe0 | 2 | nlohmann JSON code | strings name the library |
| 0x70005ff2f0 | 0x1b8 | 2 | uses "FluxClassBroker_T<YourClassName> s_YourClassName_ClassBroker([](FluxCl" | string in the body |
| 0x70005ff4f0 | 0x20 | 4 | uses "vector" | string in the body |

</details>

## Functions by shape

These functions have no string and no symbol. The shape is read from the generated C: a getter loads a field and returns it, a forwarder tail-calls another function, an empty stub returns at once. They are counted here rather than listed one by one.

| Shape | Count | Meaning |
|---|---|---|
| unknown | 9782 | no simple shape; counted with its caller only |
| tailcall | 882 | tail-calls another function |
| empty | 421 | returns immediately; an empty virtual hook |
| dispatch | 390 | calls through a table |
| getter | 337 | reads a field and returns it |
| const | 324 | returns a constant |
| setter | 259 | writes a field |
| thunk | 131 | jumps through a function pointer |
| trap | 13 | unreachable trap (an assert stub) |
