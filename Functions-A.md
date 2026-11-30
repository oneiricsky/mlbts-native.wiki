Region A holds 15,237 functions from `0x7000000000` to `0x70005fffff`. 3,072 carry their own evidence: 32 are named by a symbol or an import, and the rest quote a string, a file name or a library. The other 12,165 are known only by their shape or their callers; they are counted at the foot of this page and per 256 KB window on [Function census](Function-census).

## Evidenced functions

3,072 functions, in address order, folded in 256 KB bands.

<details>
<summary><code>0x7000000000</code> to <code>0x700003ffff</code> · 229 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| `0x7000000010` | `0x160` | 0 | `_init`: runs musl DSO init, then `nn::ro::ProtectRelro`, and returns | body read (batch main-000) |
| `0x7000000170` | `0x60` | 0 | `_fini`: calls `f_7000000260` with `x0+0x8`, then subtracts the `+0xc10` and `+0xc18` fields | body read (batch main-000) |
| `0x7000000250` | `0x10` | 0 | tail-forwards to `__nnDetailNintendoSdkRuntimeObjectFile` | body read (batch main-000) |
| `0x7000000320` | `0x10` | 0 | nndetailRoGetRoDataStart: returns `x0 + 0xd40` | body read (batch main-000) |
| `0x7000000330` | `0x10` | 0 | nndetailRoGetRoDataEnd: returns `x0 + 0xa40` | body read (batch main-000) |
| `0x7000000340` | `0x10` | 1 | unreachable trap stub, 3 `rt_udf` sites, no operations; exported as the SDK runtime object-file marker | body read (batch main-000) |
| `0x7000000880` | `0x70` | 0 | nnMain: reads host argc/argv, allocates `0x40` bytes, calls `f_7000002e58`, then tail-dispatches | body read (batch main-000) |
| `0x70000008f0` | `0x18c` | 0 | frontend outer loop (slot 3): prints the FE banner and drives the frontend load and process steps | body read (batch main-000) |
| `0x7000000b5c` | 0xc | 0 | returns the "`Front End`" state-name pointer at `x0 + 0xd9f` | body read (batch main-000) |
| `0x7000000bcc` | `0x344` | 0 | `GameSystem` process (slot 3): logs `Game Load` / `Game Process` and the low-mem block size while s... | body read (batch main-000) |
| `0x7000000f10` | `0x84` | 443 | formats a message into a buffer with vsnprintf, returns its status | body read (batch salvage) |
| `0x70000010c8` | 0x4 | 0 | tail-calls free, the delete of the `GameSystem` object | body read (batch main-000) |
| `0x70000010d4` | 0xc | 0 | returns the "`HRDerby`" mode-name pointer at `x0 + 0x769` | body read (batch main-000) |
| `0x70000010f0` | `0x50` | 1 | fills the descriptor at `x1` with the "`RANK`"/"`ONLINE`" label pointers and sizes, then tail-calls... | body read (batch main-000) |
| `0x70000011d0` | `0x1ac` | 0 | `OnlineQueryView` render (slot 2): builds and formats the query rows through `f_700048c3e4` and f_700... | body read (batch main-000) |
| `0x7000001398` | 0x8 | 0 | slot 4: tail-forwards to `f_7000def9b0`, the formatter that emits the NAME= text | body read (batch main-000) |
| `0x7000001490` | `0x180` | 1 | loading-screen background loader: uses the `LoadingScreenBackgrounds`/`LoadingScreens` path and bumps... | body read (batch main-000) |
| `0x7000001610` | `0x100` | 1 | increments a counter at `+0x10`, builds a `LoadingScreenBackgrounds` path | body read (batch salvage) |
| `0x7000001710` | `0x310` | 1 | loads one loading-screen texture, taking `LoadingTextureLock` and comparing the index with strcmp | body read (batch main-000) |
| `0x7000001bc8` | `0x124` | 1 | creates the load-screen object with operator new + memset and registers it from the `+0xcb0` slot | body read (batch main-000) |
| `0x7000001da8` | `0x350` | 1 | engine state copy: initialises the memory and graphics pools, then memcpy's the block; also holds... | body read (batch main-000) |
| `0x70000022dc` | `0x1b4` | 1 | waits on the `GraphicsContext` at `+0xd90` then calls `f_70000027fc` | body read (batch salvage) |
| `0x70000027fc` | `0x17c` | 1 | renders `ElementRendererBG` from the object at `+0xd98` | body read (batch salvage) |
| `0x7000002a88` | `0xbc` | 38 | asserts the `GraphicsContext` at `+0xd90` then calls `f_70011d78c0` | body read (batch salvage) |
| `0x7000002e58` | `0x78` | 1 | allocates a `0xa20` block, zeroes it, logs the Built banner | body read (batch salvage) |
| `0x7000002f70` | `0x5c` | 2 | lazily initialises the object at `+0x28` under `__cxa_guard` | body read (batch salvage) |
| `0x700000309c` | `0x1dc` | 0 | slot 11: allocates and loads the frontend stats bins (`gamedata_%s_at_%s.bin`) into the `+0xdf8` slot | body read (batch main-000) |
| `0x7000003378` | `0xd8` | 0 | slot 8: runs the `Before ScreenFlip Init` / `Texture::Global_Init` step once, guarded by `__cxa_gu`... | body read (batch main-000) |
| `0x7000003450` | `0x1e8` | 0 | slot 7: snprintf's the `UI/Movies/intro/SonyStudio_INTRO.BIK` path from $(`PLATFORM`) and starts th... | body read (batch main-000) |
| `0x70000036f8` | `0x72c` | 1 | main-thread bootstrap: logs `Begin Main Thread` / `mainThread`, loads `GameTextures` and `GeneralTex`... | body read (batch main-000) |
| `0x7000004170` | `0x430` | 0 | startup (slot 2): reads the `BOOT/CONFIG_MAIN_USER.TXT` and `BOOT/CONFIG_MAIN.TXT` flags and sets... | body read (batch main-000) |
| `0x7000004680` | `0x168` | 0 | slot 6: allocates from the UI Engine Mem Pool and prints the module line during UI engine bring-up | body read (batch main-000) |
| `0x70000049e0` | `0xf4` | 0 | one-time static initialisation guarded by `__cxa_guard_acquire` | body read (batch salvage) |
| `0x7000004ad4` | `0x2c` | 0 | sets byte `+0x180` to 1, calls `f_70005b2290` (the Global scope), then clears `+0x180` | body read (batch main-000) |
| `0x7000004b14` | 0xc | 0 | tail-calls free, the delete of vtable `0x700215e308` slot 1 | body read (batch main-000) |
| `0x7000004c6c` | 0x4 | 0 | tail-calls free, the delete of vtable `0x700215e350` slot 1 | body read (batch main-000) |
| `0x7000004c78` | 0xc | 0 | returns the "`Game`" state-name pointer at `x0 + 0xdc4` | body read (batch main-000) |
| `0x70000056d0` | `0xc0` | 1 | destructor: releases `+0xd00`/`+0xd08` and the `RenderUITask` | body read (batch salvage) |
| `0x7000005790` | `0x310` | 1 | UI render-task setup (slot 6): fills the `RenderUITask` block at `+0xd78` and its `Render 0` /... | body read (batch main-000) |
| `0x7000005c20` | `0x450` | 2 | logs the `ENTERING` banner, `Dan Enter` and `RANDOM POOL SEEDS %lx %lx` when a mode is entered | body read (batch main-000) |
| `0x7000006070` | `0x550` | 2 | per-frame camera render: builds the `RenderCamera` and `RenderCamera2` passes | body read (batch main-000) |
| `0x70000065c0` | `0x178` | 1 | option lookup: reads the byte flag at `+0x48` and evaluates the `TRUE`/`FALSE` setting strings | body read (batch main-000) |
| `0x7000006738` | `0x48c` | 1 | checks the `phbunt` parameter, then compares a returned value against `0x35` | body read (batch main-000) |
| `0x7000006d28` | `0x3c8` | 1 | stadium load: builds the stadiums/`%s` path and the Props path, then loads the stadium | body read (batch main-000) |
| `0x7000007114` | `0x41c` | 2 | logs the `EXITING` banner and tears down the current mode | body read (batch main-000) |
| `0x7000007530` | `0xb0` | 2 | frontend-menu screen: virtual call then `f_70005c49a0` on `+0x1c0` | body read (batch salvage) |
| `0x7000007954` | `0x100` | 2 | prints `Full load time %3.2f` and finishes the load after clearing the `+0x168` flag | body read (batch main-000) |
| `0x7000007b10` | `0x44` | 2 | runs the `FRONTEND` task `f_7000007b54` after `f_70005398c0` | body read (batch salvage) |
| `0x7000007b54` | `0x374` | 1 | selects a `0x20`-byte slot by the low bit at `+0x158`, runs the `FRONTEND`/`PATCHING` kick path, tail... | body read (batch main-000) |
| `0x7000007ed0` | `0x2a98` | 6 | the frame render walk: `Render_GroundPlane` then `Render_BeforePlayers` (2959 lines, 114 indirect... | body read (batch main-000) |
| `0x700000a9a0` | `0x358` | 1 | dither pass (`phdither`) called from Render_BeforePlayers; it calls Method_Render | body read (batch main-000) |
| `0x700000ad84` | `0x68` | 1 | signals the condition variable at `+0x58b8` | body read (batch salvage) |
| `0x700000adec` | `0x68` | 1 | signals the same `+0x58b8` condition under the lock | body read (batch salvage) |
| `0x700000ae54` | `0x68` | 1 | third copy: signals the condition at `+0x58b8` | body read (batch salvage) |
| `0x700000af50` | `0x1f0` | 1 | per-frame setup (`PerFrameSetup`) run before the render walk | body read (batch main-000) |
| `0x700000b140` | `0x120` | 0 | slot 23: when the counter at `+0x10` is 1 it runs `PtxWear`, then the baked night rig step and the MR... | body read (batch main-000) |
| `0x700000b3c8` | `0x160` | 11 | loads a PS4Wear masterfile path, reads `+0x328` | body read (batch salvage) |
| `0x700000b528` | `0x1c4` | 1 | runs Method_PreRender (`f_70006073f0`) then `f_7000600fbc` | body read (batch salvage) |
| `0x700000b770` | `0x230` | 1 | command-line handler (slot 11): scans argv for `debugall`, `stancedb=`, `pitchdb=`, `homeumpdb=`... | body read (batch main-000) |
| `0x700000bd50` | `0x29c` | 1 | renders the player list: calls `f_700174a8f0` `PlayerManager`:`RenderPlayers` | body read (batch salvage) |
| `0x700000bfec` | `0x1c0` | 1 | renders players then lighting: calls `f_70012d5bd0` and `f_70011a0560` | body read (batch salvage) |
| `0x700000c360` | `0x7d8` | 0 | waits then broadcasts the condition, using g_currentGraphicsPool | body read (batch salvage) |
| `0x700000cb38` | `0x2b8` | 1 | the `RenderUI` pass: copies UI draw state with memcpy and submits it through the Display Engine | body read (batch main-000) |
| `0x700000d008` | `0x1c4` | 2 | runs Method_Render (`f_70006072d0`) then `f_7000600fbc` | body read (batch salvage) |
| `0x700000d1ec` | `0x110` | 1 | locks the mutex at `+0xe20` for the current thread | body read (batch salvage) |
| `0x700000d2fc` | `0xf8` | 0 | tries to lock the mutex at `+0xe20` with `f_7000573c44` | body read (batch salvage) |
| `0x700000d5a0` | 0xc | 0 | returns the "`MAIN`" state-name pointer at `x0 + 0xea1` | body read (batch main-000) |
| `0x700000da84` | `0xcc` | 0 | slot 12: resets the region at `+0x109c1d` through `f_70005a91f4` (the Null object) and calls `f_700000`... | body read (batch main-000) |
| `0x700000e4c8` | `0x174` | 5 | grows a buffer: `MemAlign` then memmove, throws basic_string | body read (batch salvage) |
| `0x700000e63c` | `0x14` | 10 | raises the `basic_string` length_error through `f_700000e650` at message offset `0x73b` | body read (batch main-000) |
| `0x700000e650` | `0x18` | 592 | aborts through `std::__1::__libcpp_verbose_abort` with the message at offset `0x1b6`, then tail-calls... | body read (batch main-000) |
| `0x700000ebb0` | `0x254` | 5 | writes `command_buffer_%d.bin`, calls `f_70005adc60` | body read (batch salvage) |
| `0x700000eef8` | `0x70` | 1 | allocates a `0x10`-byte swkbd inline-keyboard holder | body read (batch salvage) |
| `0x700000ef68` | `0x4c` | 1 | destructor: frees the keyboard copy at `+0x368` | body read (batch salvage) |
| `0x700000f020` | `0x414` | 0 | slot 4: opens the on-screen keyboard (`nn::swkbd::MakePreset` / `InlineKeyboard`) for modes 1 to 3 | body read (batch main-000) |
| `0x700000f6d0` | `0xe0` | 0 | converts characters with wctob after memset | body read (batch salvage) |
| `0x700000f7b0` | `0xe0` | 0 | second wctob conversion loop over the keyboard text | body read (batch salvage) |
| `0x700000f890` | `0x17c` | 0 | keyboard text update: wctob loop then `f_70008ad698` | body read (batch salvage) |
| `0x700000faa0` | `0xc0` | 1 | loads the Com Player through `f_700175e190` from `+0xe90` | body read (batch salvage) |
| `0x700000fbec` | `0x344` | 0 | slot 27: takes `nn::os::LockMutex` and runs the 182-op asset flush keyed on the `+0x458` table | body read (batch main-000) |
| `0x700000ff30` | `0x1c8` | 0 | UI script setup (slot 7): registers the `ScriptAnimTexture` / `ScriptUVAnim` / `ScriptUIElem` ani... | body read (batch main-000) |
| `0x7000010174` | 0x4 | 0 | tail-calls free, the delete of vtable `0x7002162ae8` slot 1 (Training) | body read (batch main-000) |
| `0x7000010180` | `0x10` | 0 | returns the "`Training`" mode-name pointer at `x0 + 0x3e9` | body read (batch main-000) |
| `0x7000011390` | `0x1f0` | 1 | reads a `POSITION` buffer into the vector via `f_7000011840` | body read (batch salvage) |
| `0x7000011658` | `0x14` | 24 | raises the `vector` length_error at message offset `0x4c0`, then tail-calls `f_700001166c` | body read (batch main-000) |
| `0x7000011820` | `0x20` | 4 | raises the `vector` length_error at offset `0x4c0` and returns without a tail call | body read (batch main-000) |
| `0x70000119f0` | `0x128` | 5 | vector rebuild: allocates, memsets, can throw bad_array_new_length | body read (batch salvage) |
| `0x7000011b18` | `0x18` | 37 | raises the `vector` length_error at offset `0x4c0`; 37 callers | body read (batch main-000) |
| `0x7000011b30` | `0x20` | 696 | aborts with the bad_array_new_length no-exceptions message at offset `0x2aa` | body read (batch main-000) |
| `0x7000011d00` | `0x14` | 7 | raises the `vector` length_error at `0x4c0`, then tail-calls `f_7000011d14` | body read (batch main-000) |
| `0x7000011d14` | `0x1c` | 4 | vector out_of_range path: adds `0x4c0` to `x0` and calls `f_7000011d30` | body read (batch main-000) |
| `0x7000011d30` | `0x18` | 48 | aborts with the out_of_range no-exceptions message at offset `0x55b`, then tail-calls `f_7000011d48` | body read (batch main-000) |
| `0x7000011eb8` | `0x18` | 8 | raises the `vector` length_error at offset `0x4c0`; 8 callers, one of them `SCREAM` audio | body read (batch main-000) |
| `0x70000124b8` | `0x14` | 2 | raises the `vector` length_error at `0x4c0`, then tail-calls `f_70000124cc` | body read (batch main-000) |
| `0x70000124cc` | `0x14` | 11 | raises the `vector` length_error at `0x4c0`, then tail-calls `f_70000124e0`; 11 callers | body read (batch main-000) |
| `0x7000012630` | `0x14` | 313 | aborts with the bad_function_call no-exceptions message at offset `0x3e3`, then tail-calls `f_700001`... | body read (batch main-000) |
| `0x7000012788` | `0x14` | 3 | vector out_of_range path: adds `0x4c0`, calls `f_7000011d30`, then tail-calls `f_700001279c` | body read (batch main-000) |
| `0x70000131e8` | `0x14` | 2 | vector out_of_range path: adds `0x4c0`, calls `f_7000011d30`, then tail-calls `f_70000131fc` | body read (batch main-000) |
| `0x700001331c` | `0x11c` | 61 | nlohmann JSON `assert_invariant`: checks m_type against object/array/string/binary and calls `__as`... | body read (batch main-000) |
| `0x7000013438` | `0xc8` | 78 | second nlohmann JSON `assert_invariant` form, reading m_type from `x0` and ending in `f_7000013500` | body read (batch main-000) |
| `0x7000013500` | `0x14` | 18 | raises the `vector` length_error at `0x4c0`, then tail-calls `f_7000013514`; 18 callers | body read (batch main-000) |
| `0x7000013600` | `0x188` | 1 | JSON object lookup: memcmp key then `f_7000013788` | body read (batch salvage) |
| `0x7000013788` | `0xdc` | 10 | nlohmann JSON: initialises through `f_7000013864` with `x1` = 0, then runs the `assert_invariant` checks | body read (batch main-000) |
| `0x7000013864` | `0xdc` | 6 | nlohmann JSON invariant check: writes the type byte at `+0x0`, calls `f_7000013514`, then reaches __a... | body read (batch main-001) |
| `0x7000013940` | `0x20` | 203 | throw helper for the "`basic_string`" container: adds `0x73b` to `x0` and calls `f_700000e650` to repor... | body read (batch main-001) |
| `0x7000013960` | `0x740` | 1 | large nlohmann JSON routine (541 lines): spills ten callee registers, allocates through operator... | body read (batch main-001) |
| `0x70000140a0` | `0xe8` | 1 | JSON array copy: new, `f_7000014188`, `f_7000013438` | body read (batch salvage) |
| `0x7000014188` | `0x118` | 18 | nlohmann value copy: copies the type byte at `+0x0` and the pointer at `+0x8` from `x1` to `x0`, then re-... | body read (batch main-001) |
| `0x70000142a0` | `0x12c` | 9 | JSON value assign: allocates and copies with `f_7000013438` | body read (batch salvage) |
| `0x7000014430` | `0x160` | 4 | parses a .dds container, uses `BC1_UNORM_NO_ALPHA` | body read (batch salvage) |
| `0x7000015af8` | `0xa8` | 1 | name dispatch for the "`.dds`" extension: resolves the name with `f_70018c7600`, compares with strc... | body read (batch main-001) |
| `0x7000015ba0` | `0x53c` | 1 | texture file loader body (362 lines): tests the .hdr/.exr case with `f_7000068830`, then calls f_70... | body read (batch main-001) |
| `0x70000160dc` | `0x8c` | 1 | destroys a `std::iostream:` basic_iostream plus basic_ios | body read (batch salvage) |
| `0x7000016168` | `0x84` | 0 | destroys a `std::ostream` (basic_ostream plus basic_ios) | body read (batch salvage) |
| `0x70000161ec` | `0x54` | 0 | destroys a `std::ifstream` (basic_filebuf plus basic_istream) | body read (batch salvage) |
| `0x7000016240` | `0x8c` | 0 | iostream destructor variant testing the byte at `+0x48` | body read (batch salvage) |
| `0x70000162cc` | `0x94` | 0 | virtual-base iostream destructor, adjusts this by `-0x18` | body read (batch salvage) |
| `0x7000016360` | `0x94` | 0 | iostream destructor then frees the object | body read (batch salvage) |
| `0x70000163f4` | `0x94` | 0 | iostream destructor (`+0x48` test) then frees | body read (batch salvage) |
| `0x7000016488` | `0x9c` | 0 | virtual-base iostream destructor then frees | body read (batch salvage) |
| `0x7000016524` | `0x40` | 0 | destroys a `std::streambuf`, testing the byte at `+0x40` | body read (batch salvage) |
| `0x7000016564` | `0x48` | 0 | streambuf destructor variant with the `+0x40` guard | body read (batch salvage) |
| `0x70000165ac` | `0x118` | 0 | basic_stringbuf seek helper: clamps the position at `+0x58` against the base at `+0x30` and returns 0... | body read (batch main-001) |
| `0x70000166d8` | `0x50` | 0 | basic_stringbuf helper: resets the `+0x58` position, tests bit 3 of the `+0x60` flags and returns the... | body read (batch main-001) |
| `0x7000016728` | `0x6c` | 0 | basic_stringbuf helper: restores the `+0x58` position, compares the `+0x10` range and stores a decrem... | body read (batch main-001) |
| `0x7000016794` | `0x1a0` | 0 | basic_stringbuf seekoff path (116 lines): calls the two `std::__1::basic_string` helpers and writes... | body read (batch main-001) |
| `0x7000016934` | `0x8c` | 0 | virtual-base ostream destructor (table at `+0x4f0`) | body read (batch salvage) |
| `0x70000169c0` | `0x8c` | 0 | ostream destructor then frees the object | body read (batch salvage) |
| `0x7000016a4c` | `0x94` | 0 | virtual-base ostream destructor then frees | body read (batch salvage) |
| `0x7000016ae0` | `0x60` | 0 | ifstream destructor using the static at `+0xc40` | body read (batch salvage) |
| `0x7000016b40` | `0x5c` | 0 | ifstream destructor then frees the object | body read (batch salvage) |
| `0x7000016b9c` | `0x68` | 0 | ifstream destructor (static `+0xc40`) then frees | body read (batch salvage) |
| `0x7000016c04` | `0x8c` | 10 | basic_filebuf destructor (vtable slot 0): sets the vtable, closes the `+0x78` file with fclose and... | body read (batch main-001) |
| `0x7000016c90` | `0x24` | 0 | deleting destructor (vtable slot 1): calls the slot-0 destructor `0x7000016c04` then tail-calls ope... | body read (batch main-001) |
| `0x7000016cb4` | `0x100` | 0 | basic_filebuf open/imbue (slot 2): virtual call through vtable`+0x30`, stores the locale at `+0x80` a... | body read (batch main-001) |
| `0x7000016db4` | `0x118` | 0 | basic_filebuf buffer reset (slot 3): zeroes the `+0x10`, `+0x20` and `+0x30` ranges, then frees and rea... | body read (batch main-001) |
| `0x7000016ecc` | `0xcc` | 0 | basic_filebuf seekoff (slot 4): dispatches through vtable`+0x30`, then repositions the `+0x80` stream... | body read (batch main-001) |
| `0x7000016f98` | `0x88` | 1 | basic_filebuf seekpos (slot 5): checks the `+0x78` FILE*, makes the virtual call and repositions wi... | body read (batch main-001) |
| `0x7000017020` | `0x218` | 1 | basic_filebuf overflow (slot 6): flushes the `+0x80` buffer with fwrite and fflush, repositions wit... | body read (batch main-001) |
| `0x7000017238` | `0x288` | 1 | basic_filebuf underflow (186 lines): refills through fread and memmove on the `+0x78` FILE* and end... | body read (batch main-001) |
| `0x70000174c0` | `0x60` | 1 | basic_filebuf pbackfail: returns 0 unless the `+0x78` FILE* is open, then stores a decremented poin... | body read (batch main-001) |
| `0x7000017520` | `0x240` | 0 | basic_filebuf xsputn (165 lines): writes the block with fwrite after checking the `+0x78` FILE* and... | body read (batch main-001) |
| `0x7000017760` | `0x20` | 4 | abort helper: adds `0xf8c` to `x0` and calls `std::__1::__libcpp_verbose_abort` with the bad_cast message | body read (batch main-001) |
| `0x7000017780` | `0x110` | 31 | sets up stream state: locale plus ios_base, `f_7000017890` | body read (batch salvage) |
| `0x70000179f0` | `0x204` | 22 | basic_stringbuf constructor (151 lines): branches on the `+0x60` flag bits, allocates with operator... | body read (batch main-001) |
| `0x7000017bf4` | `0xdc` | 2 | basic_filebuf constructor: calls the basic_streambuf and four locale constructors, zeroing the +0... | body read (batch main-001) |
| `0x7000017cd0` | `0x20` | 18 | throw helper: adds `0x73b` to `x0` and calls `f_7000011d30` to report out_of_range for the "... | body read (batch main-001) |
| `0x7000017cf0` | `0x30c` | 1 | ASTC `DecompressToImage` (223 lines): validates non-zero block and grid sizes, then runs the imag... | body read (batch main-001) |
| `0x7000018200` | `0x9c` | 3 | decodes: `f_7000018dc0` then the ASTC decoder `f_7000017cf0` | body read (batch salvage) |
| `0x700001829c` | `0x14` | 2 | throw helper: adds `0x4c0` to `x0`, calls the length_error reporter with the "`vector`" message, then... | body read (batch main-001) |
| `0x70000182b0` | `0x20` | 35 | vector length_error throw helper: adds `0x4c0` to `x0` and calls `f_700000e650` (13 lines, 35 callers,... | body read (batch main-001) |
| `0x70000182d0` | `0x970` | 1 | ASTC `DecodeColorsForMode` (628 lines): decodes the endpoint colours, calls `f_700001e2e0` and asse... | body read (batch main-001) |
| `0x7000018c40` | `0x128` | 2 | ASTC helper: allocates, clears, then `f_7000018d68` | body read (batch salvage) |
| `0x7000018d68` | `0x58` | 2 | ASTC `GetWidthForFootprint`: stores the block mode at `+0x0`, indexes the width table and tail-call... | body read (batch main-001) |
| `0x7000018f6c` | `0x14` | 7 | vector throw helper: reports length_error at `+0x4c0` with the "`vector`" message, then tail-calls... | body read (batch main-001) |
| `0x7000018f80` | `0x46c` | 6 | ASTC `GetCountsForRange`: validates the trits/quints/bits pointers and a range of 1..255, then ca... | body read (batch main-001) |
| `0x70000193ec` | `0xdc` | 5 | ASTC `CHECK_COUNTS`: validates that trits and quints are each 0 or 1, then calls `f_70000194c8` | body read (batch main-001) |
| `0x70000194c8` | `0xd8` | 2 | ASTC count helper: calls `f_7000018f80` with three stack addresses and asserts the returned trits/q... | body read (batch main-001) |
| `0x70000195a0` | `0x620` | 1 | ASTC `DecodeISEBlock` (421 lines): fills the `result` vector through operator new and asserts eac... | body read (batch main-001) |
| `0x7000019e40` | `0xa0` | 0 | sorts with __1::`__sort` and resets the pairs at `+0xf80` | body read (batch salvage) |
| `0x7000019ee0` | `0x720` | 1 | ASTC block decode (495 lines): checks the block flags, walks the colour list and calls `f_700001ca`... | body read (batch main-001) |
| `0x700001a600` | `0x220` | 1 | block parse: calls `f_7000018f80` and `f_70000193ec` | body read (batch salvage) |
| `0x700001a820` | `0x1d0` | 1 | ASTC `UnpackVoidExtent`: tests the block flags, reads the four colour values and calls `f_700001ca`... | body read (batch main-001) |
| `0x700001ae48` | `0x18` | 1 | vector throw helper: adds `0x4c0` to `x0` and calls the length_error reporter with the "`vector`" mes... | body read (batch main-001) |
| `0x700001ae60` | `0x2a0` | 1 | ASTC `DecodeEndpoints`: rejects endpoint_range <= 0, allocates, and calls `f_70000182d0` and f_7000... | body read (batch main-001) |
| `0x700001b100` | `0x3a8` | 1 | ASTC `CalculateWeights` (270 lines): allocates the weight vector and calls `f_700001e830` and f_700... | body read (batch main-001) |
| `0x700001b610` | `0x470` | 2 | ASTC `ColorAt`: bounds-checks p0 and p1 against the `+0x34` and `+0x38` sizes and asserts both stay b... | body read (batch main-001) |
| `0x700001ba80` | `0x264` | 1 | block header parse: `f_700001ca18` then `f_700001a820` | body read (batch salvage) |
| `0x700001be28` | `0x18` | 4 | out_of_range throw helper: adds `0x4c0` to `x0` and calls `f_7000011d30` with the "`vector`" message (4... | body read (batch main-001) |
| `0x700001be40` | `0x458` | 1 | ASTC `GetASTCPartition`: validates num_parts and the partition id, allocates the partition table... | body read (batch main-001) |
| `0x700001c2ac` | `0x424` | 16 | ASTC block-mode classifier: tests the `0x1fc` void-extent marker, reports reserved bits or too many... | body read (batch main-001) |
| `0x700001c6d0` | `0x2ac` | 4 | ASTC weight-grid validation (199 lines): checks the weight bit count against the range and report... | body read (batch main-001) |
| `0x700001c97c` | `0x9c` | 10 | constructs a `std::string` from a C string | body read (batch salvage) |
| `0x700001ca18` | `0xb0` | 4 | block decode: `f_700001c2ac` then checks the result bytes | body read (batch salvage) |
| `0x700001cdb0` | `0xe4` | 5 | checks the weight-grid bit budget via `f_700001c6d0` | body read (batch salvage) |
| `0x700001cfdc` | `0x1c0` | 1 | ASTC `GetBits`: extracts a bit field at an offset and asserts offset + count stays within total_bits | body read (batch main-001) |
| `0x700001d530` | `0x1cc` | 2 | ASTC `GetColorValuesInfo`: saves the block header from `+0x0` and fills the colour-`value` info via... | body read (batch main-001) |
| `0x700001da90` | `0x2b0` | 3 | ASTC `DecodeEndpointMode`: bounds-checks the partition against the 2-bit count and calls `f_700001`... | body read (batch main-001) |
| `0x700001dd40` | `0x5a0` | 2 | ASTC `GetQuantMapForValueRange`: builds the 256-entry value quantisation tables once, guarded by... | body read (batch main-001) |
| `0x700001e2e0` | `0xf0` | 1 | ASTC `UnquantizeCEValueFromRange`: validates the range 4..255 and the value bound, then maps the... | body read (batch main-001) |
| `0x700001e3d0` | `0x460` | 1 | ASTC `GetQuantMapForWeightRange`: builds the 32-entry weight quantisation tables once under `__cxa`... | body read (batch main-001) |
| `0x700001e830` | `0x120` | 1 | ASTC `UnquantizeWeightFromRange`: validates the weight and the range 1..kWeightRangeMaxValue, the... | body read (batch main-001) |
| `0x700001e950` | `0x680` | 1 | ASTC `TritQuantizationMap`: fills the unquantised trit table with operator new and asserts... | body read (batch main-001) |
| `0x700001efd0` | `0x4e0` | 1 | ASTC `BitQuantizationMap` for colour values: builds the bit-range map and asserts the total unqua... | body read (batch main-001) |
| `0x700001f4b0` | `0x380` | 1 | ASTC `QuintQuantizationMap`: fills the unquantised quint table and asserts `(range + 1) % 5 == 0` | body read (batch main-001) |
| `0x700001f9c0` | `0x60` | 2 | shared-pointer release: atomically decrements the refcount at `+0x8`, dispatches the deleter, then... | body read (batch main-001) |
| `0x700001fa20` | `0x60` | 2 | second shared-pointer release: decrements the refcount at `+0x8` with a compare-store loop, then ta... | body read (batch main-001) |
| `0x700001fa80` | `0x1ac` | 4 | ASTC `GenerateQuantizationMap`: checks that the map at `+0x18` holds more than one entry, then rebu... | body read (batch main-001) |
| `0x700001fc2c` | `0x24` | 1 | shared_ptr destructor: `__shared_weak_count` then frees | body read (batch salvage) |
| `0x700001fca4` | `0x24` | 0 | shared_ptr destructor: `__shared_weak_count` then frees | body read (batch salvage) |
| `0x700001fd1c` | `0x24` | 0 | shared_ptr destructor: `__shared_weak_count` then frees | body read (batch salvage) |
| `0x700001fda0` | `0x4e0` | 1 | ASTC `BitQuantizationMap` for weights: builds the weight bit map and asserts the unquantised tota... | body read (batch main-001) |
| `0x7000020280` | `0x570` | 1 | ASTC `TritQuantizationMap` for weight ranges: allocates the table and asserts `(range + 1) % 3 == 0` | body read (batch main-001) |
| `0x70000207f0` | `0x320` | 1 | ASTC `QuintQuantizationMap` for weight ranges: allocates the quint map and asserts... | body read (batch main-001) |
| `0x7000020b10` | `0x24` | 1 | shared_ptr destructor: `__shared_weak_count` then frees | body read (batch salvage) |
| `0x7000020b88` | `0x24` | 0 | shared_ptr destructor: `__shared_weak_count` then frees | body read (batch salvage) |
| `0x7000020c00` | `0x24` | 0 | shared_ptr destructor: `__shared_weak_count` then frees | body read (batch salvage) |
| `0x7000020c80` | `0x420` | 1 | ASTC `BilerpGridPointFactorsForWeight` (299 lines): computes the grid coordinates and asserts the... | body read (batch main-001) |
| `0x70000217e0` | `0x890` | 1 | 602-line segment interpolation: reads the tables at `+0x1aa`, `+0x1b4` and `+0x178` and lerps with deno... | body read (batch main-001) |
| `0x7000024330` | `0x2b0` | 2 | decodes a block by partition count, asserting denom 3/7/15 | body read (batch salvage) |
| `0x7000029ce8` | `0x18` | 1 | vector throw helper: adds `0x4c0` to `x0` and calls `f_700000e650` for the length_error report | body read (batch main-001) |
| `0x7000029e80` | `0x20` | 1 | vector length_error helper, 13 lines with 3 trap sites: adds `0x4c0` and calls `f_700000e650` | body read (batch main-001) |
| `0x700002a0d0` | `0x14` | 1 | vector throw helper: calls the length_error reporter at `+0x4c0`, then tail-calls `f_700002a0e4` | body read (batch main-001) |
| `0x700002a49c` | `0x14` | 2 | vector throw helper: reports length_error at `+0x4c0` and tail-calls `f_700002a4b0` | body read (batch main-001) |
| `0x700002a4f0` | `0x6b0` | 1 | msdfgen: builds an arc table using sin and doubles | body read (batch salvage) |
| `0x700002da10` | `0x100` | 4 | computes a distance with sqrt and double math | body read (batch salvage) |
| `0x700002db10` | `0x390` | 1 | arc evaluation using acos, cos, pow and sqrt | body read (batch salvage) |
| `0x7000032988` | `0x18` | 4 | vector throw helper: adds `0x4c0` to `x0` and calls `f_700000e650` to report length_error | body read (batch main-001) |
| `0x7000034b4c` | `0x14` | 3 | vector throw helper: reports length_error at `+0x4c0`, then tail-calls `f_7000034b60` | body read (batch main-001) |
| `0x7000035144` | `0x1c` | 1 | vector throw helper: adds `0x4c0` to `x0` and calls `f_700000e650` (2 trap sites) | body read (batch main-001) |
| `0x7000035380` | `0xf0` | 3 | decoder cleanup: frees `+0x610` and the temp buffers | body read (batch salvage) |
| `0x7000035470` | `0x2c0` | 2 | image decode output copy: allocates, memcpy, frees state | body read (batch salvage) |
| `0x7000035780` | `0x1a0` | 1 | printf-style writer: builds the argument block for the "`11 4 22 44 44 22 444444`" spec and calls... | body read (batch main-001) |
| `0x7000035920` | `0x50` | 2 | argument marshal wrapper for the "111 221 2222 11" format: stashes four args and calls `f_7000035970` | body read (batch main-001) |
| `0x7000035970` | `0x680` | 1 | 463-line variable-argument formatter: matches each spec character with memcmp and calls `f_7000041`... | body read (batch main-001) |
| `0x7000035ff0` | `0x50` | 2 | argument marshal wrapper: stashes four args, zeroes the stack slots and calls `f_7000036040` | body read (batch main-001) |
| `0x7000036040` | `0x6f0` | 1 | 489-line float formatting routine: uses sprintf and frexpf to render the numbers, asserting with... | body read (batch main-001) |
| `0x7000036730` | `0x1150` | 2 | stb_image_write's `stbi_zlib_compress`: 1269-line `DEFLATE` encoder that finds the best match and e... | body read (batch main-001) |
| `0x7000037880` | `0x9d0` | 1 | stbi_write_png_to_mem: 670-line PNG encoder that filters the rows and calls `f_7000036730` to compr... | body read (batch main-001) |
| `0x7000038680` | `0x60` | 2 | loads an image with stb_image then converts it | body read (batch salvage) |
| `0x7000039a70` | `0x390` | 2 | stbi__load_and_postprocess_8bit: 259 lines converting the loaded image to 8 bits after asserting... | body read (batch main-001) |
| `0x7000039e00` | `0x50` | 1 | runs the stb_image decoder over a memory stream | body read (batch salvage) |
| `0x7000039e50` | `0x50` | 1 | image loader entry: `f_7000039ea0` with unknown image type | body read (batch salvage) |
| `0x7000039ea0` | `0x520` | 1 | HDR image loader: 368 lines that probe the header, convert with powf and report "... | body read (batch main-001) |
| `0x700003a3c0` | `0x4a0` | 3 | Radiance HDR header parser: matches "`#?RADIANCE`" at `x23+0xcf6` and returns the image descriptor... | body read (batch main-001) |
| `0x700003a860` | `0xe0` | 1 | PNG row handling: allocates rows at `+0x610` | body read (batch salvage) |
| `0x700003a940` | `0x1210` | 2 | zlib inflate: 1334-line decoder that seeds the window from the header and rejects "... | body read (batch main-001) |
| `0x700003be00` | `0x140` | 1 | file image loader: fopen the path, ftell for the size, decode through `f_700003bf40` and fclose, re... | body read (batch main-001) |
| `0x700003bf40` | `0x600` | 2 | image loader core: allocates a `0x4888`-byte context with operator new[] and identifies the format,... | body read (batch main-001) |

</details>
<details>
<summary><code>0x7000040000</code> to <code>0x700007ffff</code> · 160 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| `0x7000040b50` | `0x1d0` | 2 | stb_image helper: `f_7000040d20` then `f_7000040e90` | body read (batch salvage) |
| `0x7000040d20` | `0x170` | 2 | stbiw__writefv: 114-line printf-style writer that walks the format string at `x1` and asserts on un... | body read (batch main-001) |
| `0x7000041080` | `0x70` | 1 | 34-line adapter that builds the argument block for the "`111 221 2222 11`" spec and calls f_70000... | body read (batch main-001) |
| `0x7000041e90` | `0x30` | 0 | stream read at vtable slot 16 using fread | body read (batch salvage) |
| `0x7000041ec0` | `0x50` | 0 | stream skip at slot 17: fseek, fgetc, ungetc | body read (batch salvage) |
| `0x7000041f10` | `0x50` | 0 | stream end test at slot 18: feof then ferror | body read (batch salvage) |
| `0x7000041f60` | `0x2890` | 1 | stb_image format dispatcher: 2908 lines probing PNG, BMP, PSD, GIF, JPEG and TGA with 28 indirect... | body read (batch main-001) |
| `0x7000044b90` | `0xe0` | 1 | PICT probe: calls `f_7000051760` to match "`PICT`" and rewinds the input cursor at `+0xc0` | body read (batch main-001) |
| `0x7000044c70` | `0xa50` | 1 | 764-line image loader: validates the header, rejects "`bad file`"/"`bad format`" and reports "... | body read (batch main-001) |
| `0x70000456c0` | `0x250` | 1 | JPEG start-of-image setup: allocates the `0x4888`-byte context with operator new[] and rejects inpu... | body read (batch main-001) |
| `0x7000045910` | `0x24b0` | 1 | JPEG decoder core: 2583 lines parsing the SOS and DHT/DQT markers, rejecting "`bad SOS`" and "... | body read (batch main-001) |
| `0x7000047f30` | `0x240` | 1 | 163-line image loader: checks the input size against "`too large`" and converts the pixels throug... | body read (batch main-001) |
| `0x7000048170` | `0xc10` | 2 | Radiance HDR loader: 878 lines parsing the header and rejecting "`not HDR`" and "... | body read (batch main-001) |
| `0x7000048d80` | `0x3e0` | 1 | 281-line float-to-8-bit conversion: scales the pixels with powf and reports "`outofmem`" when a b... | body read (batch main-001) |
| `0x70000495f0` | `0xea0` | 1 | TGA loader: 1062 lines reading the header and palette, rejecting "`bad palette`" and asserting th... | body read (batch main-001) |
| `0x700004a550` | `0x1980` | 2 | PNG decoder: 1822 lines checking the signature and the IHDR, then the PLTE and chunk type fields | body read (batch main-001) |
| `0x700004bed0` | `0xb40` | 4 | stbi__convert_format: converts the pixel format, asserting req_comp is 1..4 and reallocating thro... | body read (batch main-001) |
| `0x700004ca10` | `0xae0` | 1 | stbi__convert_format16: the 16-bit variant of the format conversion, asserting req_comp is 1..4 a... | body read (batch main-001) |
| `0x700004d790` | `0x100` | 1 | stbi__compute_transparency16: applies the 16-bit colour key and asserts the output channel count... | body read (batch main-001) |
| `0x700004d890` | `0x100` | 1 | stbi__compute_transparency: applies the 8-bit colour key and asserts the output channel count is... | body read (batch main-001) |
| `0x700004d990` | `0x1c0` | 1 | stbi__de_iphone: reorders the colour bytes of iPhone screenshots after checking img_out_n is 4 | body read (batch main-001) |
| `0x700004db50` | `0x1530` | 2 | PNG row decoder: 1500 lines unfiltering each row and rejecting "`invalid filter`" and "... | body read (batch main-001) |
| `0x700004f4e0` | `0x670` | 2 | BMP loader: 446 lines distinguishing `BMP RLE` from `BMP JPEG/PNG` and rejecting "`not BMP`" and... | body read (batch main-001) |
| `0x700004fc00` | `0x60` | 1 | BMP header parse switching on bit depth `0x20`/`0x10` | body read (batch salvage) |
| `0x700004fc60` | `0xf10` | 1 | GIF decoder: 1084 lines parsing the image descriptor and colour table, rejecting "... | body read (batch main-001) |
| `0x7000050b70` | `0x610` | 2 | GIF loader: 433 lines reading the screen descriptor and rejecting input with "`not GIF`" | body read (batch main-001) |
| `0x7000051760` | `0x250` | 2 | row decode: reads via `+0xc0`, flags at `+0x38` | body read (batch salvage) |
| `0x70000519b0` | `0x330` | 1 | 243-line header reader: reports "`bad file`" while parsing the header fields and the interleave g... | body read (batch main-001) |
| `0x7000051ce0` | `0x180` | 2 | JPEG frame setup: reads the frame header and rejects input with "`no SOI`" or "`no SOF`" | body read (batch main-001) |
| `0x7000052400` | `0x1b0` | 3 | JPEG marker scan reading the table at `+0x4828` | body read (batch salvage) |
| `0x70000525b0` | `0xe00` | 2 | JPEG marker loop: 1013 lines parsing DQT, DHT and SOF markers and reporting "`bad DHT header`" or... | body read (batch main-001) |
| `0x70000533b0` | `0x7c0` | 1 | JPEG SOF parser: 553 lines validating the frame length and rejecting "`only 8-bit`" and "`0 width`" | body read (batch main-001) |
| `0x7000053b70` | `0x5b0` | 1 | Huffman table builder: 425 lines counting the code lengths with memset and rejecting "... | body read (batch main-001) |
| `0x70000545f0` | `0x2a0` | 1 | 188-line Huffman decode loop that reports "`bad huffman code`" and calls `f_7000054890` for the nex... | body read (batch main-001) |
| `0x7000054ab0` | `0x170` | 2 | stbi__jpeg_huff_decode: walks the Huffman tree from the `+0x4820` state, asserting the code length... | body read (batch main-001) |
| `0x7000054c20` | `0x560` | 2 | 393-line image loader: resets the `+0xc0` cursor from `+0xd0` and rejects sample ranges where "... | body read (batch main-001) |
| `0x7000055350` | `0x1f0` | 1 | scales samples by the max value fields at `+0x38` | body read (batch salvage) |
| `0x70000557c0` | `0x140` | 1 | converts samples to float with ldexpf | body read (batch salvage) |
| `0x7000055900` | `0x500` | 1 | `DEFLATE` Huffman builder: 356 lines zeroing the `0x400`-entry table and rejecting "`bad codelengths`... | body read (batch main-001) |
| `0x7000056380` | `0x190` | 1 | parses a Radiance HDR header with strtol and strncmp | body read (batch salvage) |
| `0x7000057610` | `0xb8` | 1 | node equality: memcmp of the key at `+0x8` | body read (batch salvage) |
| `0x70000576c8` | `0x28` | 1 | constructs a `std::string` from the stored key | body read (batch salvage) |
| `0x70000576f0` | `0x84` | 1 | string map lookup for the Uniform/Athletic/... style enum | body read (batch salvage) |
| `0x7000057774` | `0x5c` | 1 | ofstream destructor using the static at `+0x5c0` | body read (batch salvage) |
| `0x70000577d0` | `0x210` | 1 | JSON failure path: frees the value then aborts | body read (batch salvage) |
| `0x70000579e0` | `0x200` | 3 | locale setup: localeconv then allocates `0x28` bytes | body read (batch salvage) |
| `0x7000057be0` | `0xd4` | 8 | nlohmann iterator dereference: switches on the value type byte and asserts the iterator still bel... | body read (batch main-001) |
| `0x7000057cb4` | `0xbc` | 2 | initialises an ostream: ios_base plus streambuf at `+0x78` | body read (batch salvage) |
| `0x7000057d70` | `0x80` | 1 | ostream cleanup: ios_base and locale then frees | body read (batch salvage) |
| `0x7000057df0` | `0x2f8` | 4 | nlohmann value copy: 224 lines duplicating the container behind `+0x8` with operator new and memcpy... | body read (batch main-001) |
| `0x70000580e8` | `0x14` | 23 | vector throw helper: reports length_error at `+0x4c0` then tail-calls `f_70000580fc` (23 callers) | body read (batch main-001) |
| `0x7000058430` | `0x2b0` | 1 | EXR metadata copy: allocates, memcpy, then `f_70000580e8` | body read (batch salvage) |
| `0x70000586e0` | `0x60` | 1 | ofstream destructor using the static at `+0x8` | body read (batch salvage) |
| `0x7000058740` | `0x5c` | 0 | ofstream destructor then frees the object | body read (batch salvage) |
| `0x700005879c` | `0x68` | 0 | ofstream destructor (static `+0x8`) then frees | body read (batch salvage) |
| `0x7000058860` | `0x1e0` | 2 | JSON object find: memcmp keys then `f_7000013788` | body read (batch salvage) |
| `0x7000058a40` | `0x140` | 1 | builds a key string and vector for a lookup | body read (batch salvage) |
| `0x7000058b80` | `0x1fc` | 6 | JSON insert: allocates the node, memmove, frees the old | body read (batch salvage) |
| `0x7000058d7c` | `0x14` | 8 | vector throw helper: adds `0x4c0` and calls `f_700000e650`, then tail-calls `f_7000058d90` (8 callers) | body read (batch main-001) |
| `0x7000058d90` | `0x114` | 2 | 83-line json value initialiser: zeroes `+0x0` through `+0x58`, then raises the length_error throw hel... | body read (batch main-001) |
| `0x7000058ea4` | `0x234` | 4 | nlohmann `parse_error` builder: formats the "`parse error`" text with the adapter's line and colu... | body read (batch main-001) |
| `0x70000590d8` | `0x38` | 0 | runtime_error destructor (vtable slot 0) | body read (batch salvage) |
| `0x7000059218` | `0x18` | 7 | noreturn throw helper for nlohmann's `std::vector:` reports length_error for the json container at... | body read (batch main-000) |
| `0x7000059230` | `0x230` | 1 | nlohmann JSON sax callback: grows the stack vector at `x21+0x78` then dispatches a parsed value, al... | body read (batch main-000) |
| `0x7000059460` | `0x2ac` | 2 | nlohmann JSON: closes a JSON object - checks ref_stack and keep_stack are non-empty, then pops th... | body read (batch main-000) |
| `0x700005970c` | `0x1f4` | 2 | JSON array append via `f_7000058860` | body read (batch salvage) |
| `0x7000059900` | `0x23c` | 1 | same sax dispatch as `0x7000059230` but on the array path: resizes the vector at `x21+0x78` then tail... | body read (batch main-000) |
| `0x7000059b3c` | `0x144` | 2 | nlohmann JSON: closes a JSON array - asserts ref_stack and keep_stack are non-empty before poppin... | body read (batch main-000) |
| `0x7000059c80` | `0x118` | 3 | builds and throws a nlohmann json `out_of_range` exception that carries the library's [json.excep... | body read (batch main-000) |
| `0x7000059d98` | `0x23c` | 2 | nlohmann JSON `handle_value` / `object_element`: pops the key_keep_stack frame and stores the par... | body read (batch main-000) |
| `0x7000059fd4` | `0x14` | 5 | vector length_error throw for the json value at `x0+0x4c0`, then a tail into the [json.exception. m... | body read (batch main-000) |
| `0x7000059fe8` | `0x14c` | 3 | formats a nlohmann json exception message: writes the fixed prefix "`[json.exception.`" and appen... | body read (batch main-000) |
| `0x700005a134` | `0x3c` | 0 | runtime_error deleting destructor | body read (batch salvage) |
| `0x700005a170` | 0x8 | 0 | what() override of the json exception object: adds `0x10` to the this pointer and forwards to std::... | body read (batch main-000) |
| `0x700005a178` | `0x3c` | 0 | runtime_error deleting destructor (second class) | body read (batch salvage) |
| `0x700005a1b4` | `0x23c` | 1 | nlohmann sax `handle_value` overload: verifies keep_stack and key_keep_stack, then tails to the n... | body read (batch main-000) |
| `0x700005a3f0` | `0x23c` | 2 | another `handle_value` overload of the same sax parser: identical stack checks, but continues at... | body read (batch main-000) |
| `0x700005a62c` | `0x23c` | 2 | handle_value overload that also calls the fourth stack helper `f_7000013788` before continuing into... | body read (batch main-000) |
| `0x700005a868` | `0x238` | 2 | handle_value path for a 4-byte value type: same four json calls, one op shorter than its siblings... | body read (batch main-000) |
| `0x700005aaa0` | `0x2dc` | 2 | grows the nlohmann json array: operator new plus memmove of the element block, then continues the... | body read (batch main-000) |
| `0x700005ad7c` | `0x23c` | 2 | last `handle_value` overload of the chain: stack checks then a tail to the error-message builder... | body read (batch main-000) |
| `0x700005afb8` | `0x140` | 2 | builds the parse-error location text from the input adapter's line and column counters, via to_st... | body read (batch main-000) |
| `0x700005b0f8` | `0x48` | 0 | runtime_error deleting destructor (third class) | body read (batch salvage) |
| `0x700005b140` | `0x170` | 1 | JSON variant visit with tag 1, aborts on error | body read (batch salvage) |
| `0x700005b2b0` | `0x170` | 2 | JSON variant visit with tag 2, aborts on error | body read (batch salvage) |
| `0x700005b420` | `0x150` | 2 | handle_value overload taken when the value-type byte at `+0x0` is 1; checks the stacks and calls f_... | body read (batch main-000) |
| `0x700005b570` | `0x12c` | 1 | JSON array copy-assign via `f_7000014188` and `f_7000013438` | body read (batch salvage) |
| `0x700005b69c` | `0x154` | 2 | handle_value overload for a 32-bit value type: compares the type byte to 1 twice, then calls f_70... | body read (batch main-000) |
| `0x700005b7f0` | `0x128` | 1 | JSON array copy-assign variant | body read (batch salvage) |
| `0x700005b918` | `0x148` | 2 | handle_value overload for the 8-byte value type: two compare-and-branch assert pairs, then a tail... | body read (batch main-000) |
| `0x700005ba60` | `0x128` | 1 | JSON array move-assign variant | body read (batch salvage) |
| `0x700005bb88` | `0x158` | 2 | handle_value overload that first calls `f_7000013788`, then continues into the object path at f_700... | body read (batch main-000) |
| `0x700005bce0` | `0x120` | 1 | JSON array copy cloning each element with `f_7000013788` | body read (batch salvage) |
| `0x700005be00` | `0x150` | 2 | handle_value overload for the 4-byte type with two assert branches, continuing at `f_700005bf50` | body read (batch main-000) |
| `0x700005bf50` | `0x128` | 1 | JSON array assign that also builds a string key | body read (batch salvage) |
| `0x700005c078` | `0x2a8` | 2 | allocates and memmoves storage for the nlohmann json object being built, then tails to `f_700005c3`... | body read (batch main-000) |
| `0x700005c320` | `0x1e0` | 1 | JSON array resize-assign with memmove | body read (batch salvage) |
| `0x700005c500` | `0x150` | 2 | handle_value overload for the 4-byte type with two assert branches, continuing at `f_700005c650` | body read (batch main-000) |
| `0x700005c650` | `0x128` | 1 | JSON array assign variant (element-wise copy) | body read (batch salvage) |
| `0x700005c778` | `0x148` | 2 | JSON document copy: memcpy plus `f_70000580e8` | body read (batch salvage) |
| `0x700005c8c0` | `0x14` | 8 | `std::vector` length_error throw for the container at `x0+0x4c0`, tailing into the iterator check at... | body read (batch main-000) |
| `0x700005c8d4` | `0xdc` | 5 | nlohmann iter_impl::operator*: asserts `m_object != nullptr`, then returns the array or object el... | body read (batch main-000) |
| `0x700005c9b0` | `0x10ac` | 1 | nlohmann binary input reader parse_binary: reads one typed value (float, integer, string, bytes)... | body read (batch main-000) |
| `0x700005da5c` | `0x14` | 1 | shared_ptr destructor: `__shared_weak_count`, clears `+0x0` | body read (batch salvage) |
| `0x700005dab4` | 0x8 | 0 | virtual thunk calling basic_string helper on member at `+0x8` | body read (batch 000) |
| `0x700005dabc` | 0x8 | 0 | virtual thunk calling basic_string helper on member at `+0x8` | body read (batch 000) |
| `0x700005dbf0` | `0x440` | 1 | nlohmann serializer::dump_escaped: UTF-8 decodes each byte and writes its escaped form into the 4... | body read (batch main-000) |
| `0x700005e030` | `0x210` | 1 | nlohmann serializer::dump_integer for signed 64-bit: writes the sign and decimal digits into the... | body read (batch main-000) |
| `0x700005e240` | `0x180` | 1 | nlohmann serializer::dump_integer, unsigned variant: no sign test, writes the digits starting at... | body read (batch main-000) |
| `0x700005e3c0` | `0x200` | 2 | nlohmann `to_chars` entry: checks the value is finite then runs `grisu2` to get the shortest deci... | body read (batch main-000) |
| `0x700005e5c0` | `0x350` | 1 | nlohmann to_chars::format_buffer: lays the digits and exponent out in the destination buffer usin... | body read (batch main-000) |
| `0x700005e910` | `0x190` | 2 | nlohmann to_chars::compute_boundaries: splits a finite double into upper and lower boundary value... | body read (batch main-000) |
| `0x700005eaa0` | `0x1a0` | 1 | nlohmann `grisu2` outer step: asserts the cached-power exponents agree, then calls `0x700005ec40` a... | body read (batch main-000) |
| `0x700005ec40` | `0x160` | 1 | nlohmann `get_cached_power_for_binary_exponent`: asserts e in [-1500,1500] then indexes the cache... | body read (batch main-000) |
| `0x700005eda0` | `0x380` | 1 | nlohmann `grisu2_digit_gen`: generates the decimal digits and exponent from the boundary values,... | body read (batch main-000) |
| `0x700005f120` | `0x140` | 1 | nlohmann `grisu2_round`: rounds the generated digits against delta while enforcing `len >= 1` and... | body read (batch main-000) |
| `0x70000601b0` | `0x160` | 1 | opens a file at name`+0x75` and reads it | body read (batch 000) |
| `0x7000060310` | `0x1d0` | 1 | tinyexr `ParseEXRHeaderFromFile`: validates the three pointers, reads the file and parses the EXR h... | body read (batch main-000) |
| `0x70000605d0` | `0x2b0` | 1 | tinyexr `LoadEXRImageFromFile`: opens the EXR, checks its size, parses version/header and decodes p... | body read (batch main-000) |
| `0x70000609c0` | `0x350` | 3 | tinyexr `ParseEXRHeaderFromMemory`: checks the buffer is longer than 7 bytes then parses the header... | body read (batch main-000) |
| `0x7000060d10` | `0xd40` | 1 | tinyexr header attribute loop: matches `tiles`, `compression`, `channels`, `dataWindow`,... | body read (batch main-000) |
| `0x7000061a50` | `0x6d0` | 1 | tinyexr `ConvertHeader`: validates info.type against tiledimage/deeptile and copies the fields into... | body read (batch main-000) |
| `0x7000062120` | `0x930` | 1 | tinyexr `LoadEXRFromMemory`: parses an in-memory EXR and returns RGBA float pixels, warning when th... | body read (batch main-000) |
| `0x7000062a50` | `0xba0` | 3 | tinyexr `DecodeEXRImage`: decodes the channels into the requested pixel buffer, validating the data... | body read (batch main-000) |
| `0x70000635f0` | `0x100` | 2 | reads a whole file with fopen, ftell and fread | body read (batch 000) |
| `0x70000636f0` | `0x2860` | 1 | tinyexr `SaveEXRNPartImageToMemory`: serialises an EXR header plus pixel data into an in-memory EXR... | body read (batch main-000) |
| `0x7000065f50` | `0x380` | 2 | assigns a `std::string` member from a C `string`: strnlen for the length, operator new, memset/memc... | body read (batch main-000) |
| `0x70000676c0` | `0xa50` | 2 | tinyexr tile/data-window validation ahead of decoding: checks tile width and height and the data... | body read (batch main-000) |
| `0x7000068110` | `0x720` | 2 | texture loader branch that rejects a component count above 4, then decodes through the format-spe... | body read (batch main-000) |
| `0x7000068830` | `0x60` | 4 | case-insensitive extension test: returns 1 when the file name ends in `.hdr` or `.exr`, 0 otherwise | body read (batch main-000) |
| `0x7000068890` | `0x230` | 2 | loads an image file by extension: `.dds` through `f_7000073050`, `.exr`/`.hdr` through `LoadEXRFromM`... | body read (batch main-000) |
| `0x7000068ac0` | `0x230` | 1 | same extension dispatch as `0x7000068890` but routing the `.dds` case through `f_700007cf00`, the blo... | body read (batch main-000) |
| `0x7000068cf0` | `0x7a0` | 3 | image-loader front end: picks the decoder from the file extension (`.astc`, `.jpeg`, `.jpg`,... | body read (batch main-000) |
| `0x7000069790` | `0x7c0` | 1 | second image-loader entry point: same extension switch, allocates the destination and decodes thr... | body read (batch main-000) |
| `0x700006b3c0` | `0x450` | 1 | file-path image loader: opens the file, then parses the EXR version and header, logging both fail... | body read (batch main-000) |
| `0x700006b810` | `0x370` | 5 | memory-buffer image loader: sniffs the extension then parses an EXR version and header straight o... | body read (batch main-000) |
| `0x700006c07c` | `0x14` | 1 | vector length_error throw on the container at `x0+0x4c0`, tailing into `f_700006c090`; 11 lines | body read (batch main-000) |
| `0x700006c874` | `0x1c` | 1 | vector length_error throw on the container at `x0+0x4c0` with no continuation; 12 lines, trap=2 | body read (batch main-000) |
| `0x700006cd80` | `0x2040` | 1 | tinyexr `SaveEXRImageToMemory` compression dispatch: zip, RLE or ZFP per tile before the data is wr... | body read (batch main-000) |
| `0x700006efac` | `0x14` | 1 | vector length_error throw, tailing into the `vector` helper at `f_700006efc0`; 20 bytes | body read (batch main-000) |
| `0x700006efc0` | `0x20` | 15 | vector length_error throw helper reached from 15 call sites; no tail because the throw never returns | body read (batch main-000) |
| `0x700006f3c4` | `0x14` | 14 | vector length_error throw tailing into `f_700006f3d8`; one link in the noreturn chain used by the E... | body read (batch main-000) |
| `0x700006f3d8` | `0x14` | 3 | vector length_error throw tailing into `f_700006f3ec`; sits in the same chain the EXR writer uses | body read (batch main-000) |
| `0x700006f3ec` | `0x14` | 3 | `std::vector` out_of_range throw for the container at `x0+0x4c0`, tailing into `f_700006f400` | body read (batch main-000) |
| `0x700006f99c` | `0x14` | 1 | vector length_error throw tailing into `f_700006f9b0`; a single-caller noreturn path in the EXR code | body read (batch main-000) |
| `0x700006fb9c` | `0x14` | 2 | vector length_error throw tailing into `f_700006fbb0`; two callers from the EXR decode paths | body read (batch main-000) |
| `0x700006fce0` | `0x430` | 1 | tinyexr tile decoder: checks the compressed tile length then inflates it into the tile buffer, pr... | body read (batch main-000) |
| `0x7000072c78` | `0x14` | 1 | `std::vector` out_of_range throw for the container at `x0+0x4c0`, tailing into `f_7000072c8c` | body read (batch main-000) |
| `0x7000072c8c` | `0x14` | 2 | second out_of_range throw of the pair: same container offset, tailing into `f_7000072ca0` | body read (batch main-000) |
| `0x7000072ef8` | `0x14` | 9 | vector length_error throw with 9 callers (image loaders and `FaceScan` code), tailing into `f_700007`... | body read (batch main-000) |
| `0x7000072f0c` | `0x14` | 2 | out_of_range throw for the container at `x0+0x4c0`, tailing into the `LoadEXRFromMemory` error routin... | body read (batch main-000) |
| `0x7000072f20` | `0x130` | 4 | loads an `.exr` image via `LoadEXRFromMemory`, prints "`ERROR: LoadEXRFromMemory - %s`" on failure... | body read (batch main-000) |
| `0x7000073050` | `0x400` | 2 | loads a `.webp` or `.astc` file into a new buffer and forwards the `.exr` case to `f_700006b810` | body read (batch main-000) |
| `0x7000073574` | `0x1c` | 1 | vector length_error throw for the container at `x0+0x4c0`; 12 lines, no continuation, trap=2 | body read (batch main-000) |
| `0x70000736b4` | `0x14` | 2 | vector length_error throw tailing into `f_70000736c8`; two callers from the image/format code | body read (batch main-000) |
| `0x7000074440` | `0x20` | 2 | vector length_error throw, 13 lines with trap=3 and no tail; called from `0x7000074280` and `0x70000`... | body read (batch main-000) |
| `0x70000747a0` | `0x14` | 2 | vector length_error throw tailing into `f_70000747b4`; used by the two nearby routines `0x7000074460`... | body read (batch main-000) |
| `0x70000747b4` | `0x1c` | 2 | vector length_error throw for the same container offset; 12 lines, no tail, trap=2 | body read (batch main-000) |
| `0x7000074bb4` | `0xac` | 1 | builds a texture-format record: id at `+0x8`, then copies the format name after stripping the... | body read (batch main-000) |
| `0x7000074c60` | `0x4910` | 26 | one-time table build mapping every eTextureFormat name (`BC1_UNORM_NO_ALPHA`, `R8G8B8A8_UNORM`, .... | body read (batch main-000) |

</details>
<details>
<summary><code>0x7000080000</code> to <code>0x70000bffff</code> · 58 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| `0x7000090100` | `0x14` | 1 | vector length_error throw tailing into `f_7000090114`; a mesh-loading noreturn path | body read (batch main-000) |
| `0x7000090164` | `0x1c` | 1 | out_of_range throw for the container at `x0+0x4c0`; 12 lines, trap=2, single caller `0x7000097210` | body read (batch main-000) |
| `0x70000912ac` | `0x14` | 4 | vector length_error throw tailing into `f_70000912c0`; reached from the msdfgen paths | body read (batch main-000) |
| `0x7000091ee0` | `0x20` | 1 | vector length_error throw, 13 lines with trap=3 and no continuation; single caller `0x7000097c40` | body read (batch main-000) |
| `0x7000092ec8` | `0x18` | 3 | vector length_error throw used three times by the mesh code (`0x7000091f80`, `0x7000092da0`, `0x700009`... | body read (batch main-000) |
| `0x7000095390` | `0xf70` | 1 | msdfgen generateMSDF with timing: prints per-step times (edge coloring, conservative raster) for... | body read (batch main-000) |
| `0x7000096440` | `0x520` | 1 | msdfgen SDF generator with timing: reports conservative raster, inside/outside fill and total SDF... | body read (batch main-000) |
| `0x7000096960` | `0x8b0` | 1 | msdf mesh repair: welds coincident vertices, reports how many were welded or removed, then fixes... | body read (batch main-000) |
| `0x70000979e0` | `0x14` | 4 | vector length_error throw tailing into `f_70000979f4`; one of the mesh helper noreturn paths | body read (batch main-000) |
| `0x70000979f4` | `0x1c` | 2 | vector length_error throw with two callers (`0x70000942e0` and `0x70000979e0`); 12 lines, no tail | body read (batch main-000) |
| `0x7000097bfc` | `0x14` | 1 | vector length_error throw tailing into `f_7000097c10`; single caller `0x7000097a10` | body read (batch main-000) |
| `0x7000097c10` | `0x14` | 2 | out_of_range throw for the container at `x0+0x4c0`, tailing into `f_7000097c24`; called from the msdf... | body read (batch main-000) |
| `0x7000097c24` | `0x1c` | 2 | vector length_error throw; 12 lines, trap=2, called from the msdfgen pass and from the throw abov... | body read (batch main-000) |
| `0x70000982dc` | `0x14` | 1 | vector length_error throw tailing into `f_70000982f0`; a mesh-loading noreturn path | body read (batch main-000) |
| `0x70000982f0` | `0x20` | 2 | vector length_error throw, 13 lines with trap=3, two callers from the mesh code at `0x7000097210` | body read (batch main-000) |
| `0x7000098310` | `0x3e0` | 1 | spawns `std::thread` workers for the BVH build | body read (batch 000) |
| `0x7000099230` | `0x100` | 1 | `std::__1` thread constructor: allocates the `__thread_struct`, sets the bytes at `+0x30`/`+0x31`, starts... | body read (batch main-000) |
| `0x7000099630` | `0x120` | 1 | `std::__1` thread teardown: locks the mutex at `x0+0x30`, sets the stop byte at `+0x48`, notifies the c... | body read (batch main-000) |
| `0x7000099b00` | `0xe0` | 1 | spawns a `std::thread` worker running `f_7000099be0` | body read (batch 000) |
| `0x7000099be0` | `0x20` | 2 | vector length_error throw, 13 lines with trap=3; called from the thread construction helpers | body read (batch main-000) |
| `0x7000099c00` | `0x170` | 1 | thread constructor tail: sizes the task vector from (end-begin)/8, allocates and calls pthread_cr... | body read (batch main-000) |
| `0x7000099d70` | `0x60` | 0 | thread entry point setting thread-local data, runs `f_7000099dd0` | body read (batch 000) |
| `0x7000099dd0` | `0x220` | 1 | runs a queued callable under a mutex and condition variable | body read (batch 000) |
| `0x700009d614` | `0x14` | 3 | vector length_error throw tailing into `f_700009d628`, which is an empty vtable slot 0 destructor | body read (batch main-000) |
| `0x700009d7ac` | `0x14` | 1 | vector length_error throw tailing into `f_700009d7c0`; part of the worker-loop noreturn path | body read (batch main-000) |
| `0x700009d7c0` | `0x20` | 3 | vector length_error throw with three callers (`0x700009d7ac`, `0x700009d7e0`, `0x700009d980`); 32B body... | body read (batch main-000) |
| `0x700009db68` | `0x14` | 4 | vector length_error throw tailing into `f_700009db7c`; used by the `DynamicSceneBVH` update code | body read (batch main-000) |
| `0x700009db7c` | `0x14` | 2 | vector length_error throw tailing into `f_700009db90`; two callers from the BVH code | body read (batch main-000) |
| `0x700009dd1c` | `0x418` | 1 | instance-transform check: reports an instance whose scale is non-uniform or whose transform has a... | body read (batch main-000) |
| `0x70000a0008` | `0x18` | 3 | vector length_error throw; 24B body with trap=1, three callers from the prop/flux code | body read (batch main-000) |
| `0x70000a0564` | `0x1c` | 3 | vector length_error throw with three callers (`0x700009f520`, `0x700009f880`, `0x70000a0020`); 12 lines... | body read (batch main-000) |
| `0x70000a1114` | `0x1c` | 1 | vector length_error throw; 12 lines, trap=2, single caller `0x70000a0020` | body read (batch main-000) |
| `0x70000a1618` | `0x14` | 2 | vector length_error throw tailing into `f_70000a162c`; called from `0x700009e200` and `0x70000a1430` | body read (batch main-000) |
| `0x70000a162c` | `0x14` | 3 | vector length_error throw tailing into `f_70000a1640`; three callers including the invalid flux-han... | body read (batch main-000) |
| `0x70000a183c` | `0x14` | 1 | vector length_error throw tailing into `f_70000a1850`; single caller `0x70000a1640`; 20 bytes | body read (batch main-000) |
| `0x70000a1868` | `0x18` | 2 | vector length_error throw (24B, trap=1) called from `0x70019c0fa0` and `0x70019c10b0` | body read (batch main-000) |
| `0x70000a25b0` | `0x1550` | 2 | builds boundary edge loops over a mesh: walks each vertex's edges and warns when an edge is missi... | body read (batch main-000) |
| `0x70000a3b00` | `0x1730` | 1 | mesh cleanup: detects and removes duplicate triangles, then rebuilds the boundary loops through f... | body read (batch main-000) |
| `0x70000a56d8` | `0x8d8` | 1 | selects field-drawing submeshes by name: `phchalklines`, `phdepthonly`, `phmounddepthonly`,... | body read (batch main-000) |
| `0x70000a8fe0` | `0x1a0` | 1 | weighted random pick over an array of weights, asserting when the weights sum to zero | body read (batch main-000) |
| `0x70000aa2e0` | `0x100` | 1 | calls `f_7001824c18`(0xf,2) then releases the cxa guard | body read (batch 001) |
| `0x70000aabf0` | `0x110` | 15 | lazy init via `__cxa_guard_acquire` then dispatches vtable `+0x160` | body read (batch 001) |
| `0x70000aced0` | `0x7c` | 1 | allocates a `0xc190`-byte object, constructs members, tails `f_7000d820d0` | body read (batch 001) |
| `0x70000acfac` | `0x3c` | 1 | frees the `+0xf18` member then runs the long destructor | body read (batch 001) |
| `0x70000acfe8` | `0x18c8` | 2 | fielder AI decision: chooses `SUPPORT`, `PUPPET`, `CUTOFF` or `COVER` for a ball in play and logs... | body read (batch main-000) |
| `0x70000ae8b0` | `0x8d0` | 2 | menu action handler: emits the `ACT_OpponentsBullpen` entry plus the `ACT_Slot1Out` and... | body read (batch main-000) |
| `0x70000afda0` | `0xfa0` | 4 | memsets a `0x96cc`-byte region then fills it via `f_7000262b68` | body read (batch 001) |
| `0x70000b0d40` | `0x290` | 2 | memsets the `+0x26c4` region and clears `+0xc0` | body read (batch 001) |
| `0x70000b1dc4` | `0x8c` | 1 | allocates a `0x264`-byte array at `+0x97d8` and constructs it | body read (batch 001) |
| `0x70000b1e50` | `0x14` | 1 | frees the pointer stored at `+0x97d8` | body read (batch 001) |
| `0x70000b2a10` | `0x744` | 1 | memsets then walks `f_70000b2000` results, tails `f_7000d4bcc8` | body read (batch 001) |
| `0x70000b3154` | `0xa94` | 1 | baserunner AI decision: chooses whether the runner advances and handles the runner-touched-base n... | body read (batch main-000) |
| `0x70000b938c` | `0x74` | 0 | guarded wmemchr: returns 1 when `x1`==3,`x2`==2 and value absent | body read (batch 002) |
| `0x70000bd2f8` | `0x34` | 1 | allocates a `0x40`-byte object, constructs it, stores at `0x7002b140d8` | body read (batch 002) |
| `0x70000bd32c` | `0x2c` | 1 | frees the global at `0x7002b140d8` and clears it | body read (batch 002) |
| `0x70000bebe4` | `0x58` | 22 | guarded getter for static `0x7002b14f0`, built by `f_70000bec3c` | body read (batch 002) |
| `0x70000bec3c` | `0x64` | 1 | guarded init: static `0x7002b14e0` becomes a self-linked sentinel | body read (batch 002) |
| `0x70000bff54` | `0x418` | 2 | Loco Ring handler: branches on the `+0x40` selector (5 or 3) and builds its `0x70`-byte payload with... | body read (batch main-003) |

</details>
<details>
<summary><code>0x70000c0000</code> to <code>0x70000fffff</code> · 123 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| `0x70000c28f0` | `0x300` | 1 | memsets a work record then calls `f_70000c2d48`, `f_70000c0e10`, `f_70000c2c14` | body read (batch 002) |
| `0x70000c31c8` | `0x150` | 1 | allocates `0x1f8` bytes, calls `f_70000c577c`, sets fields, tail `f_70005e6830` | body read (batch 002) |
| `0x70000c3318` | `0x74` | 1 | frees and clears global `0x7002b13f10`, tail `f_70005e69d0` | body read (batch 002) |
| `0x70000c338c` | `0x100` | 5 | copies `0x170` bytes, clears `+0x1f1`, calls `f_70000c28f0` | body read (batch 002) |
| `0x70000c544c` | `0xd4` | 19 | tests flags at `[x0]`, frees object via tail free | body read (batch r2-000) |
| `0x70000c5520` | 0x4 | 0 | deleting destructor for the small analyzer object: tail to operator delete | body read (batch main-003) |
| `0x70000c5574` | 0x4 | 0 | deleting destructor: tail to `f_70005b19d0` (operator delete) | body read (batch main-003) |
| `0x70000c5790` | `0x3c` | 0 | copies `0x170` bytes to result`+0x168` after `f_70000bb658` | body read (batch r2-000) |
| `0x70000c586c` | `0x10` | 1 | destructor: frees pointer at object+0 when non-null | body read (batch r2-000) |
| `0x70000c6f20` | `0x36c` | 1 | re-analyses the current pitch for the AI batter: gathers the `+0x98`/`+0x6a8` state and re-runs the a... | body read (batch main-003) |
| `0x70000c9f94` | `0x42c` | 1 | pitcher sanity assert `f_70000d5c38`, stores float at `+0x5c` | body read (batch r2-000) |
| `0x70000cc4bc` | `0x234` | 1 | zeros a `0x198`-byte struct then clears `+0x158` | body read (batch r2-000) |
| `0x70000cc6f0` | `0x478` | 1 | AI pitch decision: ccb68, cd1ec, cd570 then choice log | body read (batch r2-000) |
| `0x70000cd1ec` | `0x384` | 1 | computes pitchout chance, logs {`PITCHING`-`PITCHOUTCHANCE`} | body read (batch r2-000) |
| `0x70000cd760` | `0x1ed4` | 1 | AI choice routine: scores and picks the AI batter's action and logs the pick with the "... | body read (batch main-003) |
| `0x70000d0934` | `0x794` | 1 | `Weight2Chance`: sinf/cosf maths with assert on bad weights | body read (batch r2-000) |
| `0x70000d29c0` | `0x6ac` | 1 | chance-estimate alert: evaluates the pitch odds, prints the "`Bma: ChanceEstimate alert.`" debug... | body read (batch main-003) |
| `0x70000d4510` | `0x19c` | 1 | ASTC texture codec routine (the block encode/decode loop); library code, not game logic | body read (batch main-003) |
| `0x70000d46ac` | `0x220` | 1 | computes the pitchout-vs-squeeze chance and logs it with "... | body read (batch main-003) |
| `0x70000d48cc` | `0x368` | 1 | pitcher-state check through assert `f_70000d5c38` | body read (batch r2-000) |
| `0x70000d4f3c` | `0xcfc` | 1 | `Weight2Chance`(): weighted random choice over the supplied weights, with a virtual assert when the... | body read (batch main-003) |
| `0x70000d5c38` | `0x424` | 3 | reports a pitcher-logic virtual assert through puts, then continues the analyzer's weighted choice | body read (batch main-004) |
| `0x70000d605c` | `0x3e4` | 1 | pitcher assert path then float maths | body read (batch r2-000) |
| `0x70000d6c3c` | `0x1f4` | 6 | logs state with puts and returns a boolean flag | body read (batch r2-000) |
| `0x70000d74c0` | `0x8f0` | 1 | builds and prints a message: memmove then puts | body read (batch r2-000) |
| `0x70000d7db0` | `0xec0` | 1 | detects a big patience pattern in the batter's pitches, prints it, and tails puts | body read (batch main-004) |
| `0x70000da194` | `0x654` | 0 | virtual working-ring handler: gates on byte `+0xac` of the object at `[x0+0x10]` and runs the ring an... | body read (batch main-004) |
| `0x70000dc414` | `0x114` | 3 | classifies the batted ball as `Catch`, `Hot-Shot` or `Shorthop` for the play analyzer | body read (batch main-004) |
| `0x70000dc6b0` | `0x508` | 4 | builds the `Fielding_QTE` record with `plate_appearance_id` and `Fail`/`Pass`, copying it with me... | body read (batch main-004) |
| `0x70000dd488` | `0x65c` | 1 | `SwimMoveQTE` play record: writes `+0x160`/`+0x164` and stores `target_base`, `runner_player_id`,... | body read (batch main-004) |
| `0x70000dec88` | `0x14` | 0 | Catcher-Cutoff slot 7 predicate: true when the `+0x160` field of the play sub-object is non-zero | body read (batch main-004) |
| `0x70000df070` | `0xac` | 0 | Catcher-Cutoff virtual update: gated on `+0xac`, returns 1 when the throw evaluation through f_7001... | body read (batch main-004) |
| `0x70000df11c` | `0xb8` | 0 | Catcher Cutoff trigger: stores the request at `+0x160` and the old `+0xa8` at `+0x164`, then calls f_70... | body read (batch main-004) |
| `0x70000df1d4` | `0xac` | 0 | Corner-Cutoff virtual update gated on `+0xac`; returns 1 when its throw check succeeds | body read (batch main-004) |
| `0x70000df280` | `0xb0` | 0 | Corner Cutoff trigger: writes `+0x160`/`+0x164` and calls the fielding-QTE builder `f_70000dc6b0` | body read (batch main-004) |
| `0x70000df330` | `0x2b4` | 0 | player-controlled fielding update: reads the Button Combo/Analog input and runs the throw QTE | body read (batch main-004) |
| `0x70000e0188` | `0xcd0` | 1 | builds the `Button Combo`/`Analog` fielding record (`plate_appearance_id`, `position_id`,... | body read (batch main-004) |
| `0x70000e0e58` | `0x184` | 105 | string helper: strlen and memmove, buffer `0x2202` | body read (batch r2-000) |
| `0x70000e1be0` | `0xa4` | 2 | dispatches a throw cancel: logs thrower, target and original base, then posts event `0xf9` | body read (batch main-004) |
| `0x70000e1d7c` | `0x4ec` | 1 | allocates `0x20` bytes and initialises sub-object via `f_70000c577c` | body read (batch r2-000) |
| `0x70000e2868` | `0x44` | 1 | copies `0xa0` bytes then calls `f_70000e238c` with `0x14` | body read (batch r2-000) |
| `0x70000e3674` | 0x4 | 0 | deleting destructor for the working-ring class: tails operator delete (free) | body read (batch main-004) |
| `0x70000e3700` | 0x4 | 0 | deleting destructor (vtable `0x700216f758` slot 1): tails operator delete | body read (batch main-004) |
| `0x70000e3740` | 0x4 | 0 | deleting destructor (vtable `0x700216f810` slot 1): tails operator delete | body read (batch main-004) |
| `0x70000e374c` | 0x4 | 0 | deleting destructor (vtable `0x700216f8b0` slot 1): tails operator delete | body read (batch main-004) |
| `0x70000e3760` | 0x8 | 0 | constant virtual: returns 1 (Catcher-Cutoff slot 3) | body read (batch main-004) |
| `0x70000e3768` | 0x8 | 0 | constant virtual: returns 1 (Catcher-Cutoff slot 16) | body read (batch main-004) |
| `0x70000e3770` | 0x4 | 0 | deleting destructor for the Catcher-Cutoff class: tails operator delete | body read (batch main-004) |
| `0x70000e3774` | 0x4 | 0 | deleting destructor for the Corner-Cutoff class: tails operator delete | body read (batch main-004) |
| `0x70000e3778` | 0x4 | 0 | deleting destructor for the button-combo class: tails operator delete | body read (batch main-004) |
| `0x70000e37e8` | 0x4 | 0 | deleting destructor (vtable `0x700216fb40` slot 1): tails operator delete | body read (batch main-004) |
| `0x70000e3894` | `0x14` | 1119 | cold-path throw helper: raises `std::string` length_error through `f_700000e650` for the container at... | body read (batch main-004) |
| `0x70000e38a8` | `0x14c` | 342 | string append: memmove then tail `f_70000e39f4` | body read (batch r2-000) |
| `0x70000e39f4` | `0x15c` | 148 | string insert: length `x8`-`x1` then tail `f_70000e3b50` | body read (batch r2-000) |
| `0x70000e3b50` | `0x124` | 440 | string assign or compare by length then `f_70000e3c74` | body read (batch r2-000) |
| `0x70000e3c74` | `0x120` | 4 | string storage release: tagged pointer then operator delete | body read (batch r2-000) |
| `0x70000e3d94` | 0x4 | 1 | deleting destructor (vtable `0x700216fbe0` slot 1): tails operator delete | body read (batch main-004) |
| `0x70000e3f60` | `0x310` | 0 | virtual slot 11: computes rates, logs OFF IDFF RATE | body read (batch r2-000) |
| `0x70000e4270` | 0x4 | 0 | deleting destructor (vtable `0x700216fc80` slot 1): tails operator delete | body read (batch main-004) |
| `0x70000e4bfc` | 0x4 | 0 | deleting destructor (vtable `0x700216fd20` slot 1): tails operator delete | body read (batch main-004) |
| `0x70000e4e90` | 0x4 | 0 | deleting destructor (vtable `0x700216fdc0` slot 1): tails operator delete | body read (batch main-004) |
| `0x70000e54ec` | 0x4 | 0 | deleting destructor (vtable `0x700216fe78` slot 1): tails operator delete | body read (batch main-004) |
| `0x70000e5c34` | 0x4 | 0 | deleting destructor (vtable `0x700216ff38` slot 1): tails operator delete | body read (batch main-004) |
| `0x70000e5d78` | 0x4 | 0 | deleting destructor (vtable `0x700216fff8` slot 1): tails operator delete | body read (batch main-004) |
| `0x70000e64bc` | 0x4 | 0 | deleting destructor for the Pickoff class: tails operator delete | body read (batch main-004) |
| `0x70000e664c` | `0xe8` | 0 | slot 9: drives the `BulletTime` state through `f_7000329c5c` and queues its update with `f_70005e6b40` | body read (batch main-004) |
| `0x70000e6734` | `0x234` | 0 | Pickoff/`BulletTime` action: starts the bullet-time sequence with the `+0x130` timing (`f_70000e0e58`... | body read (batch main-004) |
| `0x70000e6968` | 0x4 | 0 | deleting destructor (vtable `0x7002170138` slot 1): tails operator delete | body read (batch main-004) |
| `0x70000e6d28` | 0x4 | 0 | deleting destructor (vtable `0x70021701d8` slot 1): tails operator delete | body read (batch main-004) |
| `0x70000e6f04` | 0x4 | 0 | deleting destructor (vtable `0x7002170278` slot 1): tails operator delete | body read (batch main-004) |
| `0x70000e7478` | `0xb6c` | 1 | builds the runner-sent play record: `plate_appearance_id`, `player_id`, `BASE_NULL`,... | body read (batch main-004) |
| `0x70000e7fe4` | 0x4 | 1 | deleting destructor (vtable `0x7002170318` slot 1): tails operator delete | body read (batch main-004) |
| `0x70000e8a00` | `0x190` | 125 | compares strings with memcmp then calls `f_7000011b50` | body read (batch r2-000) |
| `0x70000e92d0` | `0x5c` | 0 | lazy singleton init guarded by `__cxa_guard` | body read (batch r2-000) |
| `0x70000e9340` | `0x1c00` | 1 | container rebuild: allocates via `MemAlign` `f_700055a820` | body read (batch r2-000) |
| `0x70000eaf40` | `0xe0` | 1 | array growth: count from `[x0+0x10]` minus `[x0]`, `MemAlign` | body read (batch r2-000) |
| `0x70000eb020` | `0xd8` | 1 | array growth then tail `f_70000eb0f8` | body read (batch r2-000) |
| `0x70000eb0f8` | `0x248` | 2 | pool-backed container construction via `f_70000e9340` | body read (batch r2-000) |
| `0x70000eb578` | `0xb8` | 3 | replaces owned pointer at `[x0]` and frees the old | body read (batch r2-000) |
| `0x70000ebe90` | `0x130` | 2 | clears intervals and logs `ClearIntervals` through `f_70001065e8` | body read (batch r2-000) |
| `0x70000ec930` | `0x60` | 3 | calls `f_70001074a0` then logs `UpdateClient` | body read (batch r2-000) |
| `0x70000ed028` | `0x14` | 1 | `std::vector` cold path: throws length_error through `f_700000e650` for the container at `+0x4c0` | body read (batch main-004) |
| `0x70000ed158` | `0x14` | 2 | `std::vector` cold path (second site): length_error through `f_700000e650` for the container at `+0x4c0` | body read (batch main-004) |
| `0x70000ed16c` | `0x14` | 3 | `std::vector` cold path (third site): length_error through `f_700000e650` for the container at `+0x4c0` | body read (batch main-004) |
| `0x70000ed7a4` | 0x4 | 0 | empty vtable slot 0 of the interval-refresh client ("pClient->NeedsRefresh = %d, nIntervals = %d") | body read (batch main-004) |
| `0x70000ed7a8` | 0x4 | 0 | deleting destructor of the interval-refresh client: tails operator delete | body read (batch main-004) |
| `0x70000ed7d8` | 0x8 | 0 | deleting destructor with one unreachable trap site: tails operator delete | body read (batch main-004) |
| `0x70000ee524` | 0x4 | 0 | deleting destructor (vtable `0x70021704d8` slot 1): tails operator delete | body read (batch main-004) |
| `0x70000ee530` | 0x4 | 0 | deleting destructor (vtable `0x7002170510` slot 1): tails operator delete | body read (batch main-004) |
| `0x70000ee58c` | 0x4 | 0 | deleting destructor (vtable `0x7002170510` slot 5): tails operator delete | body read (batch main-004) |
| `0x70000ee5a0` | `0x200` | 1 | operator new path: takes `0x18` bytes from the thread-local g_currentMemoryPool, then tails f_70001... | body read (batch main-004) |
| `0x70000ef3d0` | `0xa90` | 1 | interval validation pass of the EXRN part-image-to-memory uploader; logs when part data is not in... | body read (batch main-004) |
| `0x70000efe60` | `0x83c` | 1 | validates analyzer intervals and skips a pickup catch that fails the `ValidateInterval` check, logg... | body read (batch main-005) |
| `0x70000f0f70` | `0x1c0` | 1 | `BounceAnalyzer` slot 6: refreshes the `NeedsRefresh` byte at [`[x1+0x28]+0x14`] and logs the bounce po... | body read (batch main-005) |
| `0x70000f11d0` | `0x414` | 2 | selects pickup intervals for the client at `x1+0x20`, logging dead time and start time | body read (batch main-005) |
| `0x70000f3700` | 0x4 | 0 | vtable slot 1 deleter of `0x7002170558`: tail-calls free on the analyzer object | body read (batch main-005) |
| `0x70000f371c` | 0x4 | 0 | vtable slot 1 deleter of `0x70021705e8`: tail-calls free on the analyzer object | body read (batch main-005) |
| `0x70000f4100` | `0x310` | 1 | runs one analyzer update, logging the analyzer name and the needsAnalysis/hasAnalyzed/needsSort f... | body read (batch main-005) |
| `0x70000f4410` | `0x1b0` | 1 | grows list buffer with `MemAlign` then calls `f_70000f45c0` | body read (batch 004) |
| `0x70000f4c50` | `0xf0` | 4 | `UpdateClient`: refreshes one analyzer client under a log prefix, calling the interval-clearing pat... | body read (batch main-005) |
| `0x70000f4d40` | `0x1b0` | 1 | clears a player's analyzer intervals after a stadium collision and logs the player index | body read (batch main-005) |
| `0x70000f5400` | `0xa0` | 0 | vtable slot 3 of `0x7002170678`: logs the analyzer choice flags then tail-calls the shared report f... | body read (batch main-005) |
| `0x70000f64f4` | 0x4 | 0 | vtable slot 1 deleter of `0x7002170678`: tail-calls free | body read (batch main-005) |
| `0x70000f64f8` | 0x4 | 0 | vtable slot 1 deleter of `0x70021706b0`: tail-calls free | body read (batch main-005) |
| `0x70000f64fc` | 0x4 | 0 | vtable slot 1 deleter of `0x70021706e8`: tail-calls free | body read (batch main-005) |
| `0x70000f6500` | 0x4 | 0 | vtable slot 1 deleter of `0x7002170720`: tail-calls free | body read (batch main-005) |
| `0x70000f6504` | 0x4 | 0 | vtable slot 1 deleter of `0x7002170758`: tail-calls free | body read (batch main-005) |
| `0x70000f6508` | 0x4 | 0 | vtable slot 1 deleter of `0x7002170790`: tail-calls free | body read (batch main-005) |
| `0x70000f650c` | 0x4 | 0 | vtable slot 1 deleter of `0x70021707c8`: tail-calls free | body read (batch main-005) |
| `0x70000f6510` | 0x4 | 0 | vtable slot 1 deleter of `0x7002170800`: tail-calls free | body read (batch main-005) |
| `0x70000f6514` | 0x4 | 0 | vtable slot 1 deleter of `0x7002170838`: tail-calls free | body read (batch main-005) |
| `0x70000f6518` | 0x4 | 0 | vtable slot 1 deleter of `0x7002170870`: tail-calls free | body read (batch main-005) |
| `0x70000f651c` | 0x4 | 0 | vtable slot 1 deleter of `0x70021708a8`: tail-calls free | body read (batch main-005) |
| `0x70000f6520` | 0x4 | 0 | vtable slot 1 deleter of `0x70021708e0`: tail-calls free | body read (batch main-005) |
| `0x70000f6524` | 0x4 | 0 | vtable slot 1 deleter of `0x7002170918`: tail-calls free | body read (batch main-005) |
| `0x70000f6528` | `0x584` | 1 | clears a `0x198`-byte block with memset then inits via `f_70000f6aac` | body read (batch 004) |
| `0x70000f6b20` | `0x14` | 2 | `std::vector` helper: runs the length_error guard on the container at object`+0x4c0` then tails into... | body read (batch main-005) |
| `0x70000f7770` | `0x120` | 6 | computes aim angle with atan2f then asinf | body read (batch 004) |
| `0x70000fb30c` | `0x574` | 1 | builds the '`Working ring`' interval list from the vector at `x0+0x38` and drives the change-of-dir... | body read (batch main-005) |
| `0x70000fd5e0` | `0x3dc` | 5 | computes catch angle with atan2f, then calls `f_700143c0e0` | body read (batch 004) |
| `0x70000fdfa4` | `0x2d8` | 0 | vtable slot 10 of `0x70021703b8`: evaluates the client's intervals, logging hasIntervals and bCanEv... | body read (batch main-005) |
| `0x70000fe27c` | `0x40` | 0 | vtable slot 5: writes the `NeedsRefresh` byte at [`[x1+0x28]+0x14`] and reports the interval count | body read (batch main-005) |
| `0x70000ff3e0` | `0x2f0` | 1 | allocates and clears a table with `MemAlign`/memset, fills via `f_70000ff6d0` | body read (batch 004) |

</details>
<details>
<summary><code>0x7000100000</code> to <code>0x700013ffff</code> · 93 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| `0x7000100440` | `0x160` | 1 | grows vector by count/3 using `MemAlign`, frees old via `f_7000102d18` | body read (batch 004) |
| `0x70001005a0` | `0xe0` | 3 | reserves vector capacity for `x1` elements via `MemAlign` | body read (batch 004) |
| `0x7000101090` | `0x5bc` | 0 | vtable slot 8: sorts a player's intervals, logging `CanResort`/bFirstSort, bFoundBetter and the int... | body read (batch main-005) |
| `0x7000101658` | `0xbe8` | 2 | clears and rebuilds intervals, logging via `f_70001065e8` | body read (batch 004) |
| `0x70001023c4` | 0x8 | 1 | fixed-size copy helper: moves `0x68` bytes, tail into memmove | body read (batch main-005) |
| `0x7000102a64` | `0x14` | 2 | `std::vector` teardown on `x0+0x4c0` (length_error guard) then tail into operator delete | body read (batch main-005) |
| `0x7000102a78` | 0x4 | 1 | vtable slot 1 deleter of `0x7002170a48`: tail-calls free | body read (batch main-005) |
| `0x7000102acc` | 0x4 | 0 | vtable slot 5 of `0x7002170a48`: tail-calls free | body read (batch main-005) |
| `0x7000102b84` | `0x14` | 8 | `std::vector` teardown on `x0+0x4c0` then tail into `f_7000102b98`; eight callers | body read (batch main-005) |
| `0x7000102b98` | `0x14` | 2 | `std::vector` teardown on `x0+0x4c0` then tail into `f_7000102bac`; two callers | body read (batch main-005) |
| `0x7000102c14` | 0x4 | 0 | vtable slot 1 deleter of `0x7002170a90`: tail-calls free | body read (batch main-005) |
| `0x7000102c68` | 0x8 | 0 | vtable slot 5 of `0x7002170a90`: 6-line body that tail-calls free, one unreachable trap site | body read (batch main-005) |
| `0x7000102d18` | `0x14` | 2 | `std::vector` teardown on `x0+0x4c0` then tail into `f_7000102d2c` | body read (batch main-005) |
| `0x7000102d2c` | `0x14` | 7 | `std::vector` teardown on `x0+0x4c0` then tail into `f_7000102d40`; seven callers | body read (batch main-005) |
| `0x7000102d40` | `0x18c` | 2 | copies vector with `MemAlign`, deleting old buffer via operator delete | body read (batch 004) |
| `0x7000102ecc` | 0x4 | 1 | vtable slot 1 deleter of `0x7002170ad8`: tail-calls free; called from `f_7000102d40` | body read (batch main-005) |
| `0x7000102f20` | `0x10` | 0 | vtable slot 5 of `0x7002170ad8`: 8-line body that tail-calls free, three unreachable trap sites | body read (batch main-005) |
| `0x7000104340` | `0x140` | 1 | computes atan2f angle between two float pairs | body read (batch 004) |
| `0x7000104990` | `0xb2c` | 13 | 774-line pass that runs the change-of-direction test over the working intervals and writes a resu... | body read (batch main-005) |
| `0x70001065e8` | `0xd0` | 15 | `ClearIntervals`: when the two-word id at `[x0+0x70]` is non-zero, resets the interval ring and logs... | body read (batch main-005) |
| `0x7000108f24` | `0x8c` | 10 | builds working-ring animation through `f_70001090fc` | body read (batch 005) |
| `0x70001090fc` | `0xb2c` | 1 | 739-line rebuild of the '`Working ring`' entry list: memsets then calls `f_700140db3c`, `f_7001443f1`... | body read (batch main-005) |
| `0x7000109c28` | `0x3a8` | 1 | recomputes the '`working`' ring: compares `[x0+0x48]` to zero and rebuilds through `f_700010a3d4` and... | body read (batch main-005) |
| `0x7000109fd0` | `0x404` | 1 | rebuilds '`working ring`' entries from the `+0x4c` field with memset, `f_70013f16e0` and `f_7001437010` | body read (batch main-005) |
| `0x700010a5d0` | `0x74` | 1 | operator new[] allocates buffer, clears byte at `+0xc08` | body read (batch 005) |
| `0x700010a644` | `0x48` | 1 | frees pointer at `+0x318` and clears it | body read (batch 005) |
| `0x700010a780` | `0x150` | 1 | grows vector: `MemAlign` allocation and copy via `f_700010ad04` | body read (batch 005) |
| `0x700010aa00` | `0xe0` | 3 | reserves vector capacity from (end-begin)>>3 elements | body read (batch 005) |
| `0x700010aae0` | `0xe0` | 1 | reserves vector capacity from (end-begin)>>3 elements | body read (batch 005) |
| `0x700010abc0` | `0x130` | 2 | rebuilds vector storage and reinitialises internals via `f_700010ad18` | body read (batch 005) |
| `0x700010acf0` | `0x14` | 3 | `std::vector` teardown on `x0+0x4c0` then tail into `f_700010ad04`; three callers | body read (batch main-005) |
| `0x700010ad04` | `0x14` | 3 | `std::vector` teardown on `x0+0x4c0` then tail into `f_700010ad18`; three callers | body read (batch main-005) |
| `0x700010ad50` | 0x4 | 0 | vtable slot 1 deleter of `0x7002170b20`: tail-calls free | body read (batch main-005) |
| `0x700010b5c0` | `0x330` | 1 | selects fly-ball intervals for a player and logs which player it is selecting them for | body read (batch main-005) |
| `0x700010b8f0` | `0x350` | 1 | virtual reset: clears intervals and memsets analyzer state | body read (batch 005) |
| `0x700010e4c0` | `0x11c` | 1 | destroys vector storage through `f_7000102d2c` | body read (batch 005) |
| `0x700010e5dc` | `0xa4` | 2 | frees `+0x48` buffer through allocator at `+0xf38` | body read (batch 005) |
| `0x700010e680` | `0x108` | 1 | compares two pointers and frees the old buffer | body read (batch 005) |
| `0x700010e788` | 0x4 | 0 | vtable slot 1 deleter of `0x7002170bb0`: tail-calls free | body read (batch main-005) |
| `0x700010e7b0` | `0x130` | 2 | grows vector storage: allocates then calls `f_700010e8e0` | body read (batch 005) |
| `0x700010ec84` | `0x126c` | 1 | 1236-line rebuild of the '`Working`' interval set with 23 virtual calls; the largest routine of t... | body read (batch main-005) |
| `0x7000112de0` | `0x168` | 1 | compares two bounds then frees a buffer | body read (batch 005) |
| `0x7000112f48` | 0x4 | 0 | vtable slot 1 deleter of `0x7002170c40`: tail-calls free | body read (batch main-005) |
| `0x7000112f4c` | `0x34` | 0 | allocates `0x10`-byte object with vtable at `+0xc40` | body read (batch 005) |
| `0x7000112f9c` | 0x4 | 0 | vtable slot 5 of `0x7002170c40`: tail-calls free | body read (batch main-005) |
| `0x7000112ff8` | 0x4 | 0 | vtable slot 1 deleter of `0x7002170c88`: tail-calls free | body read (batch main-005) |
| `0x7000112ffc` | `0x34` | 0 | allocates `0x10`-byte object, inits via `f_70001110b0` | body read (batch 005) |
| `0x700011304c` | 0x4 | 0 | vtable slot 5 of `0x7002170c88`: tail-calls free | body read (batch main-005) |
| `0x70001130e0` | `0x120` | 0 | selects the intervals of one player and logs the player index | body read (batch main-005) |
| `0x70001132f4` | `0x11c` | 1 | virtual reset clearing intervals then calls `f_7000113410` | body read (batch 005) |
| `0x70001164cc` | 0x4 | 0 | vtable slot 1 deleter of `0x7002170cd0`: tail-calls free | body read (batch main-005) |
| `0x70001164d0` | 0x4 | 0 | vtable slot 1 deleter of `0x7002170d60`: tail-calls free | body read (batch main-005) |
| `0x70001164d4` | `0x34` | 0 | allocates `0x10`-byte object with vtable at `+0xd60` | body read (batch 005) |
| `0x7000116524` | 0xc | 0 | vtable slot 5 of `0x7002170d60`: 7-line body that tail-calls free, two unreachable trap sites | body read (batch main-005) |
| `0x7000116ce0` | `0x1c0` | 1 | builds vector of pose samples using `f_7000116620` | body read (batch 005) |
| `0x7000117010` | `0x6f0` | 0 | vtable slot 2 of `0x7002170da8`: builds the '`moving working ring`', rejecting bad intervals and me... | body read (batch main-005) |
| `0x7000117700` | `0x15d4` | 1 | validates candidate intervals and logs each rejection with index and time range; uses sinf | body read (batch main-005) |
| `0x7000118cd4` | `0x160` | 1 | frees `+0xf0` buffer through allocator at `+0xf38` | body read (batch 005) |
| `0x7000118e34` | `0x18` | 0 | tails `f_700010b5c0` selecting intervals when `+0x40` is `0x18`/0xb | body read (batch 005) |
| `0x700011a220` | `0x1d4` | 1 | computes angle with asinf then converts via `f_70013f1200` | body read (batch 005) |
| `0x700011af00` | `0x304` | 1 | resets the '`Working`' ring when its `+0x10` pointer is present, memsetting and calling `f_700144cd84` | body read (batch main-005) |
| `0x700011be50` | `0x630` | 2 | computes sinusoidal path via sinf when flag byte set | body read (batch 005) |
| `0x700011c904` | `0x1a1c` | 1 | large animation driver: blends the catch-ring puppet between '`prepitch clap idle`' and the puppe... | body read (batch main-005) |
| `0x700011e5fc` | `0xa0` | 1 | virtual reset: clears `+0x1c0` and memsets state | body read (batch 005) |
| `0x700011ea54` | 0x4 | 0 | vtable slot 1 deleter of `0x7002170da8`: tail-calls free | body read (batch main-005) |
| `0x700011ead0` | 0x4 | 0 | vtable slot 1 deleter of `0x7002170e38`: tail-calls free | body read (batch main-005) |
| `0x700011eae4` | 0x4 | 0 | vtable slot 1 deleter of `0x7002170f18`: tail-calls free | body read (batch main-005) |
| `0x700011eae8` | `0x34` | 0 | allocates `0x10`-byte object with vtable at `+0xf18` | body read (batch 005) |
| `0x700011eb38` | 0x4 | 0 | vtable slot 5 of `0x7002170f18`: tail-calls free | body read (batch main-005) |
| `0x7000121c30` | `0x52c` | 1 | computes heading with atan2f and calls `f_7000122ec0` | body read (batch 005) |
| `0x700012215c` | `0x8ec` | 1 | combines target by fma and heading via atan2f | body read (batch 005) |
| `0x7000123670` | `0x88` | 1 | sets vtable `+0xc90` and frees `+0x208` buffer | body read (batch 005) |
| `0x70001236f8` | `0x3a0` | 2 | computes angle with asinf from `+0x10` data | body read (batch 005) |
| `0x70001249b0` | `0x4e0` | 1 | sorts candidate catch points with qsort then evaluates | body read (batch 005) |
| `0x7000127860` | `0x3a0` | 1 | hash-table insert using `__next_prime` and bucket allocation | body read (batch 005) |
| `0x7000127c00` | `0x2a0` | 1 | allocates and initialises a hash bucket list | body read (batch 005) |
| `0x7000127fe0` | `0x504` | 1 | runs the turn-to-catch end transition with atan2f heading | body read (batch 005) |
| `0x70001284e4` | `0x408` | 1 | drives the '`turn-to-catch end trans`' transition, rotating the body with sinf/cosf | body read (batch main-005) |
| `0x7000128a00` | `0x300` | 1 | checks change of direction via `f_7000104990` | body read (batch 005) |
| `0x7000128d00` | `0x140` | 1 | dispatches to Working ring handler `f_7000128e40` | body read (batch 005) |
| `0x7000128e40` | `0x8b0` | 1 | 592-line rebuild of the '`Working ring`' entries through the `f_700143f114` and `f_700143f254` rig he... | body read (batch main-005) |
| `0x700012b328` | `0x12dc` | 1 | 1278-line working-ring update with 13 virtual calls, recomputing the catch path and interval ring | body read (batch main-005) |
| `0x700012d020` | `0x220` | 66 | lazily initialises an allocator under a thread guard, sleeping on contention | body read (batch 006) |
| `0x700012d240` | `0x6d0` | 1 | builds the '`run distance cache ring`': memsets it, then fills it via `f_700012dc3c` and `f_7001385fb8` | body read (batch main-005) |
| `0x700012dc3c` | `0x420` | 1 | updates the run-distance cache ring; reads `+0x10`, six helpers | body read (batch 006) |
| `0x700012ee2c` | 0x4 | 0 | vtable slot 1 deleter of the allocator `0x7002170fd8`: tail-calls free | body read (batch main-005) |
| `0x7000136018` | `0xa08` | 1 | change-of-direction test step calling `f_7000104990` and five helpers | body read (batch 006) |
| `0x700013742c` | `0x6d8` | 0 | vtable slot 15: rebuilds the '`Working ring`' while issuing the catch-loco-ring and stopped-picku... | body read (batch main-005) |
| `0x7000137b58` | 0x4 | 0 | vtable slot 1 deleter of `0x7002171038`: tail-calls free | body read (batch main-005) |
| `0x7000137c18` | 0x4 | 0 | vtable slot 1 deleter of `0x70021710c8`: tail-calls free | body read (batch main-005) |
| `0x7000137c28` | 0x4 | 0 | vtable slot 1 deleter of `0x7002171158`: tail-calls free | body read (batch main-005) |
| `0x700013d280` | `0x130` | 2 | vector-like container operation using `MemAlign` allocator, 64-bit compares | body read (batch 006) |
| `0x700013eac8` | 0x4 | 0 | vtable slot 1 deleter of `0x70021711e8`: tail-calls free | body read (batch main-005) |

</details>
<details>
<summary><code>0x7000140000</code> to <code>0x700017ffff</code> · 16 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| `0x70001525a4` | `0x5a0` | 1 | pitch-count tracking step; caller logs `PitchesThisAB` | body read (batch 006) |
| `0x70001549c8` | `0x2d4` | 1 | windup start handling calling `f_7000154c9c` and five helpers | body read (batch 006) |
| `0x7000155ad0` | `0x144` | 3 | lazy static initialisation guarded by `__cxa_guard_acquire` | body read (batch 006) |
| `0x7000155c14` | `0x124` | 3 | guarded static init then tail-calls `f_7000155434` | body read (batch 006) |
| `0x7000155f4c` | `0x174` | 2 | guarded static init then tail-calls `f_70001560c0` | body read (batch 006) |
| `0x7000158650` | `0xda4` | 2 | online fielder decision; loads `+0x1730` through `+0xa60` | body read (batch 006) |
| `0x700015d400` | `0x6bc` | 1 | builds and updates the "`User cutoff ring`" fielder avoidance ring (ring setup plus the `f_7000205`... | body read (batch main-006) |
| `0x7000168a24` | 0xc | 0 | deleting destructor: tail-calls operator delete (2 unreachable trap sites) | body read (batch main-006) |
| `0x700016bdf0` | `0x2a0` | 0 | vtable slot 17: initialises the batter-hit prediction record at `+0x570` (`FairCall`/`BallAttach`/... | body read (batch main-006) |
| `0x700016c460` | `0x14` | 1 | `std::vector` helper: throws length_error for the `vector` at `+0x4c0`, then tail `f_700016c474` | body read (batch main-006) |
| `0x7000172590` | `0xc38` | 19 | builds the "`Working Ring`" fielder ring and runs the "`Moving avoid`" case (memset plus `f_700143`... | body read (batch main-006) |
| `0x70001731c8` | `0x1908` | 1 | large runner-animation dispatcher for the `run-to-stand` transition (1544 elided ops, 1710 lines) | body read (batch main-006) |
| `0x70001754dc` | `0x520` | 1 | handles the "`canceled catch ring`" state and the "`Avoid OF collision`" path (memset plus f_7001... | body read (batch main-006) |
| `0x7000175b0c` | `0x698` | 2 | builds the "`Loco Ring`" locomotion ring (memset plus `f_70014258f0` and `f_700144cd84`) | body read (batch main-006) |
| `0x7000178ca0` | `0x2e4` | 9 | the "`Working ring`" ring solver over the `+0x148` character (memset plus `f_7001435b40`) | body read (batch main-006) |
| `0x700017c9d0` | `0x7bc` | 4 | runs the "`Canned deflection`" play and returns the deflection result (`f_70013fabb8`, `f_700017d330`) | body read (batch main-006) |

</details>
<details>
<summary><code>0x7000180000</code> to <code>0x70001bffff</code> · 54 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| `0x70001810cc` | `0x574` | 5 | computes the "`Throw Ring`" and "`Catch Ring`" rings for the fielder (`f_70013f8210`, `f_7001469d50`) | body read (batch main-006) |
| `0x7000188a40` | `0xc8` | 3 | validates throw-ring argument then calls `f_700025a7c0` | body read (batch 008) |
| `0x700018b2b8` | `0x260` | 1 | plays the "`Emotion pitcher back up`" animation over the `+0x148` character | body read (batch main-006) |
| `0x700018b518` | `0x20c` | 1 | plays the "`Emotion pitcher start to dugout`" animation (reads the `+0x718` floats at `+0x3c` and `+0x44`) | body read (batch main-006) |
| `0x700018c160` | `0x8cc` | 5 | handles the "`stopped moving loc`" case of the "`Working Ring`" (memset plus `f_70014258f0`) | body read (batch main-006) |
| `0x700018cee4` | `0x2490` | 5 | the largest "`Working ring`" handler: full ring solve with 2183 elided ops in 2448 lines | body read (batch main-006) |
| `0x700018f510` | `0xd00` | 5 | Working-ring variant that returns `0x41` or `0x42` from a state compare (`f_70003a6af0`, `f_7000329fb8`) | body read (batch main-006) |
| `0x7000194b74` | `0x1bac` | 2 | the fielder `working`-ring state machine: handles the "`idle`" and "`fake throw`" states (1615 el... | body read (batch main-006) |
| `0x7000196758` | `0x98` | 1 | copies a buffer with memcpy between `f_70005e8834` calls | body read (batch 008) |
| `0x7000196f78` | `0x250` | 1 | loco ring update calling `f_7000265380` and `f_70000c577c` | body read (batch 008) |
| `0x7000197870` | `0x14` | 3 | `std::vector` length_error thrower for the `vector` at `+0x4c0`, then tail `f_7000197884` | body read (batch main-006) |
| `0x7000197884` | `0x174` | 2 | grows a vector: allocates, memmoves, re-inits | body read (batch 008) |
| `0x7000197d10` | `0x1c0` | 0 | allocates and zeroes an array: new[] then memset | body read (batch 008) |
| `0x7000197ed0` | `0x30` | 0 | thunk into `f_70002fb688` (Prepitch Ring) | body read (batch 008) |
| `0x7000198090` | `0x30` | 0 | thunk into `f_70002e235c` (Pitcher Prepitch) | body read (batch 008) |
| `0x70001980c0` | `0x30` | 0 | thunk into `f_700029c448` (`SCREAM` audio) | body read (batch 008) |
| `0x70001980f0` | `0x30` | 0 | thunk into `f_700028ff1c` (Bullpen Catcher Receive) | body read (batch 008) |
| `0x7000198150` | `0x30` | 0 | thunk into `f_7000304604` (Runner reaction ring) | body read (batch 008) |
| `0x7000198210` | `0x30` | 0 | thunk into `f_70002845c4` (`BatterPostPitchRing`) | body read (batch 008) |
| `0x7000198240` | `0x30` | 0 | thunk into `f_7000265b5c` (LFBallboyStool) | body read (batch 008) |
| `0x7000198294` | `0x68` | 1 | memsets `0x64c` bytes and stores result at `+0x670` | body read (batch 008) |
| `0x7000198300` | `0x178` | 1 | memsets `0x64c` bytes then sets count `+0x674` | body read (batch 008) |
| `0x7000198bf0` | `0x110` | 1 | grows a `0x20`-byte-stride vector, tail `f_7000198d00` | body read (batch 008) |
| `0x70001993c8` | `0xccc` | 1 | builds the "`working avoid ring`" and handles the "`Moving avoid`" case (779 elided ops) | body read (batch main-006) |
| `0x700019a094` | `0x37c` | 1 | handles the "`AVOID BREAKDOWN`" and "`POST AVOID IDLE`" animation states | body read (batch main-006) |
| `0x700019a530` | `0x37c` | 3 | initialises the ring block at object `+0x8480` with memset | body read (batch 008) |
| `0x700019b020` | `0x140` | 1 | ring rebuild using memmove and `f_700019b160` | body read (batch 008) |
| `0x700019b500` | `0x200` | 1 | builds ring block at `+0x8480`, calls `f_70001993c8` | body read (batch 008) |
| `0x700019e9e0` | `0x20` | 3 | `std::vector` length_error thrower for the `vector` at `+0x4c0` (3 trap sites) | body read (batch main-006) |
| `0x700019ea00` | `0x160` | 2 | reallocates ring vector storage then calls `f_700019e9e0` | body read (batch 008) |
| `0x70001a06b8` | `0x18` | 4 | `std::vector` length_error thrower for the `vector` at `+0x4c0`, 4 callers, one trap site | body read (batch main-006) |
| `0x70001a0b00` | `0x22bc` | 1 | the big "`Working`" state fielder routine (2214 elided ops, 2419 lines) built on `f_7000184870`/f_7... | body read (batch main-006) |
| `0x70001a3870` | `0x610` | 2 | Working-state catching handler built on `f_700026b5e0` (moving catch transition) and `f_7001437410` | body read (batch main-006) |
| `0x70001a5648` | `0x668` | 1 | Working-state transition: memsets the ring and calls `f_700135027c`/`f_70014258f0` | body read (batch main-006) |
| `0x70001a5cb0` | `0x90` | 6 | entry running `f_70001a0890`, `f_70001a0b00`, `f_70001a3514` in order | body read (batch 008) |
| `0x70001a5d40` | `0x9c4` | 2 | Working-state update using `f_700016f0c0` (a `f_7000378560` wrapper) and the f_700144xxxx animation h... | body read (batch main-006) |
| `0x70001a6ae4` | `0x338` | 1 | Working-state catch routine calling `f_700026b5e0` and `f_700146c628` | body read (batch main-006) |
| `0x70001a6e1c` | `0x478` | 1 | Working-state routine calling `f_700017fa50` and the f_70014362xx ring helpers | body read (batch main-006) |
| `0x70001a7294` | `0x66c` | 1 | Working-state routine solving a pose through `f_700144338c`/`f_700145e788` and zeroing a vector | body read (batch main-006) |
| `0x70001a9590` | `0x9d0` | 1 | Working-state handler for the temp pitcher WP end transition (572 elided ops) | body read (batch main-006) |
| `0x70001aa2f0` | `0x9f0` | 2 | Working-state ring builder: returns early when `x2` is null, else runs `f_700144343c`/`f_7001442e18` | body read (batch main-006) |
| `0x70001ab060` | `0x1140` | 0 | the "`rundown catch`" handler with 21 indirect dispatch sites (1049 elided ops) | body read (batch main-006) |
| `0x70001ac268` | `0x508` | 0 | vtable slot 2 method that sets up a double play ("`setup DP`") on the `working` animation | body read (batch main-006) |
| `0x70001ae260` | `0x77c` | 1 | catch-ring setup: memsets data then calls `f_70013f912c` | body read (batch 008) |
| `0x70001ae9f0` | `0x480` | 1 | the `DP bobble catch` animation handler returning 1 (`f_70013fd260`, `f_700017df20`) | body read (batch main-006) |
| `0x70001af39c` | 0x4 | 0 | deleting destructor: tail-calls operator delete (vtable `0x70021759c8` slot 1) | body read (batch main-006) |
| `0x70001af3a0` | 0x4 | 0 | deleting destructor: tail-calls operator delete (vtable `0x70021759f0` slot 1) | body read (batch main-006) |
| `0x70001af784` | `0x13c` | 0 | vtable slot 14 computes atan2f heading, tail `f_70013f1090` | body read (batch 008) |
| `0x70001afc58` | 0x4 | 0 | deleting destructor: tail-calls operator delete (vtable `0x7002175a18` slot 1) | body read (batch main-006) |
| `0x70001b16dc` | 0x4 | 0 | deleting destructor: tail-calls operator delete (vtable `0x7002175b60` slot 1) | body read (batch main-006) |
| `0x70001b50a0` | `0x370` | 1 | base-runner event handler: emits a "`BASE_NULL`" log line for the state at `+0x1e530` and advances... | body read (batch main-006) |
| `0x70001b811c` | `0x108` | 1 | tests the `working throw ring` bit at `+0x541` and returns the throw distance from `f_7000181788` | body read (batch main-006) |
| `0x70001bb674` | `0x14c` | 2 | resolves the `working throw ring` entry at `+0x6a8+0x8` and calls `f_70001b202c`/`f_7001460f8c` | body read (batch main-006) |
| `0x70001bb974` | `0x1eb0` | 1 | large `Working`-state fielder driver (2123 lines, 1923 elided ops) built on `f_7000394930`/`f_700015`... | body read (batch main-006) |

</details>
<details>
<summary><code>0x70001c0000</code> to <code>0x70001fffff</code> · 35 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| `0x70001c0c9c` | `0x40` | 1 | rebuilds the record with `f_70001b3ea0` then formats a from-to message | body read (batch 009) |
| `0x70001c0cdc` | `0x18c` | 2 | resets the three play-candidate tag rings at `+0x0`, `+0xf28`, `+0x1e50` | body read (batch 009) |
| `0x70001c0e68` | `0x25c` | 1 | constructs a play candidate tag record: clears `+0x0`/`+0x8`, stores the id at `+0x4` and memsets the ring | body read (batch main-006) |
| `0x70001c10c4` | `0x2b8` | 1 | initialises the play candidate tag from `x1`/`x2` and builds its nested ring (`f_700033a5f0`) | body read (batch main-006) |
| `0x70001c1540` | `0x770` | 0 | handles the `STEAL`/HIT/`BATTER`-`SWING` candidate set for event `0x11e` (`f_70001c1d90`, `f_7000231000`) | body read (batch main-006) |
| `0x70001c891c` | `0x1c0` | 1 | decides and logs the squeeze play, returning the resulting field choice | body read (batch main-006) |
| `0x70001d8038` | `0xb4` | 1 | formats the runner-inheritance log line with the "`for runner from %s`" format, using "... | body read (batch main-007) |
| `0x70001db600` | `0x44` | 1 | logs "`Pitch History Initialized!`", allocates the `0xfa8`-byte pitch-history object and stores it... | body read (batch main-007) |
| `0x70001dc0d4` | `0x44c` | 1 | rebuilds the pitch history at `+0x19f8`, calling `f_70001dc520` for the empty case | body read (batch 009) |
| `0x70001dc520` | `0x300` | 2 | memsets the pitch list and writes the "`no pitches thrown`" notice, then tails to `f_70001ded70` | body read (batch main-007) |
| `0x70001dc820` | `0x4c0` | 0 | copies simulated plays into the game log, printing "Fast forward: `%d` plays copied from `SimLog` to... | body read (batch main-007) |
| `0x70001dcce0` | `0x758` | 0 | `SetPitchInfo`: asserts the game state is valid, writes the pitch record and tails to `f_70001e2498` | body read (batch main-007) |
| `0x70001dd438` | `0x1938` | 0 | main at-bat resolution: the pickoff/prediction checks, logging "Runner was out on a pickoff, even... | body read (batch main-007) |
| `0x70001e0e90` | `0xbf4` | 1 | walks the `SimLog`/`SimHistory` stream applying each event, warning "`Unhandled SimHistory event!`" f... | body read (batch main-007) |
| `0x70001e1ab8` | `0x16c` | 2 | validates a substitution event, printing "Invalid sub attempted! Bad event sent" and "... | body read (batch main-007) |
| `0x70001e2498` | `0x18f0` | 1 | classifies swing timing ("`Just Early`", "`Perfect`", "`Late`") and fills the contact record for... | body read (batch main-007) |
| `0x70001e4018` | `0x4e8` | 1 | `StartPlay`: warns on a double start and begins the play from the `+0xef0` state and the `+0x19f8` flag | body read (batch main-007) |
| `0x70001e4500` | `0x1fbc` | 1 | resolves a batted ball into its play result and checks the scorer, warning "... | body read (batch main-007) |
| `0x70001e6c3c` | `0x798` | 1 | runs the steal-attempt resolution and stops at the "`Forced steal breakpoint`" | body read (batch main-007) |
| `0x70001e8834` | `0x1dcc` | 3 | builds the play-by-play sentence for an at-bat ("`fouls off`", "`stole 3rd.`", "... | body read (batch main-007) |
| `0x70001ea690` | `0x84` | 60 | formats text into a 128-byte buffer with vsnprintf | body read (batch 010) |
| `0x70001eb150` | `0x9fc` | 1 | builds a string with strlen/memmove, then tail-calls `f_70001ebb4c` | body read (batch 010) |
| `0x70001ecb90` | `0x8470` | 1 | library code the map labels tinyexr (EXR writer), not game logic | body read (batch main-007) |
| `0x70001f5000` | `0x3c8` | 1 | clears `+0xb0`, measures strings with strlen, tail `f_70001f53c8` | body read (batch 010) |
| `0x70001f58e0` | `0x1b70` | 2 | formats the game-log inning header "`Inning %d:`" and per-play text with "`(Throw Hand: %d).`" | body read (batch main-007) |
| `0x70001f7bd0` | `0x18f0` | 6 | 3209-line resumable state machine with a `pc` jump table via `rt_dispatch`; obfuscated literals "... | body read (batch main-007) |
| `0x70001f9560` | `0x2050` | 2 | clears a large block with memset and initialises lists | body read (batch 010) |
| `0x70001fb5b0` | `0x624` | 1 | memset then builds a text descriptor via `f_7000d1e798` | body read (batch 010) |
| `0x70001fbd80` | `0x31c` | 1 | writes the pitch description into `x1`: pitch type ("`fastball`", "`splitter`") and location ("... | body read (batch main-007) |
| `0x70001fc168` | `0x3e8` | 2 | pitch-info writer that validates the state through `f_70001fc654` (`GetSectorInfo`) and stores its re... | body read (batch main-007) |
| `0x70001fc654` | `0x19c` | 2 | `GetSectorInfo`: resolves the current batter/sector and asserts when there is no batter | body read (batch main-007) |
| `0x70001fe1e8` | `0x1fc` | 1 | maps a hit result code to its text ("`Single`", "`Double`", "`Triple`", "`Home Run`") into the ca... | body read (batch main-007) |
| `0x70001fe3e4` | `0x2dc` | 1 | maps an out/walk result code to its text ("`Groundout`", "`Popout`", "`Intentional Walk`", "... | body read (batch main-007) |
| `0x70001fe6c0` | `0x1900` | 1 | assembles the completed at-bat's result text ("`Two-Run Home Run`") and pushes it into the game log | body read (batch main-007) |
| `0x70001fffc0` | `0x84` | 30 | formats into a 32-byte buffer with vsnprintf | body read (batch 010) |

</details>
<details>
<summary><code>0x7000200000</code> to <code>0x700023ffff</code> · 60 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| `0x7000200044` | `0x84` | 113 | formats into a 64-byte buffer with vsnprintf | body read (batch 010) |
| `0x70002000c8` | `0xd0` | 1 | zeroes a `0x108`-byte block, frees it, tail `f_70005e6830` | body read (batch 010) |
| `0x70002001a0` | `0xc0` | 1 | resets the vector at `+0x218`/`+0x210` and frees `+0x228` | body read (batch 010) |
| `0x7000200260` | `0x78` | 1 | zeroes `0x108` bytes and frees the array at `+0x228` | body read (batch 010) |
| `0x7000200300` | `0x370` | 1 | zeroes a `0x528`-byte state block and resets fields | body read (batch 010) |
| `0x7000200f20` | `0x1ac` | 1 | allocates and zeroes a new object with operator new | body read (batch 010) |
| `0x7000203964` | `0xf4` | 2 | copies a string with memmove and rethrows through `f_70000e3894` | body read (batch 010) |
| `0x7000204e50` | `0x450` | 3 | throw-cancel dispatcher logging the thrower and dispatching | body read (batch 010) |
| `0x70002052a0` | `0x1a4` | 2 | dispatches a throw cancel, logging "--- `DISPATCHING` throw cancel - thrower = %s, target = %s" | body read (batch main-007) |
| `0x7000207f1c` | 0x4 | 0 | deleting destructor for vtable `0x7002175f78` (slot 1): tail to operator delete | body read (batch main-007) |
| `0x7000207f20` | `0x34` | 0 | vtable slot 2 factory allocating `0x10` bytes, returns 1 | body read (batch 010) |
| `0x7000207f70` | 0x4 | 0 | second deleting destructor of `0x7002175f78` (slot 5): tail to operator delete | body read (batch main-007) |
| `0x7000208004` | 0x4 | 0 | deleting destructor for vtable `0x7002175fc0` (slot 1): tail to operator delete | body read (batch main-007) |
| `0x7000208008` | `0x34` | 0 | vtable slot 2 factory allocating `0x10` bytes for `+0xfc0` | body read (batch 010) |
| `0x7000208058` | 0x4 | 0 | deleting destructor, slot 5 of `0x7002175fc0`: tail to operator delete | body read (batch main-007) |
| `0x70002080d8` | 0x4 | 0 | deleting destructor for vtable `0x7002176008` (slot 1): tail to operator delete | body read (batch main-007) |
| `0x70002080dc` | `0x34` | 0 | vtable slot 2 factory allocating `0x10` bytes for `+0x8` | body read (batch 010) |
| `0x700020812c` | 0x4 | 0 | deleting destructor, slot 5 of `0x7002176008`: tail to operator delete | body read (batch main-007) |
| `0x700020b8f0` | `0x6c0` | 1 | resolves the "`Loco Ring`" locator and drives the `f_70013fd570` animation path; returns 1 | body read (batch main-007) |
| `0x700020ff48` | 0x4 | 0 | deleting destructor, slot 1 of `0x7002176050`: tail to operator delete | body read (batch main-007) |
| `0x700020ff50` | 0x4 | 0 | deleting destructor, slot 1 of `0x7002176078`: tail to operator delete | body read (batch main-007) |
| `0x700020ff54` | 0x4 | 0 | deleting destructor, slot 1 of `0x70021760a0`: tail to operator delete | body read (batch main-007) |
| `0x700020ff5c` | 0x4 | 0 | deleting destructor, slot 1 of the 12-slot `0x70021760c8` table: tail to operator delete | body read (batch main-007) |
| `0x700020ff84` | 0x4 | 0 | deleting destructor, slot 1 of `0x7002176138`: tail to operator delete | body read (batch main-007) |
| `0x700020ff9c` | 0x4 | 0 | deleting destructor, slot 1 of `0x7002176160`: tail to operator delete | body read (batch main-007) |
| `0x7000210cf8` | 0x4 | 0 | deleting destructor, slot 1 of `0x7002176248`: tail to operator delete | body read (batch main-007) |
| `0x7000210d00` | 0x4 | 0 | deleting destructor, slot 1 of `0x70021762b8`: tail to operator delete | body read (batch main-007) |
| `0x7000210d08` | 0x4 | 0 | deleting destructor, slot 1 of `0x7002176188`: tail to operator delete | body read (batch main-007) |
| `0x700021501c` | `0x31c` | 1 | computes sin/cos of an angle and calls `f_700023103c` | body read (batch 011) |
| `0x700021bd64` | 0x4 | 0 | deleting stub with no vtable: tail to operator delete, 5 lines, no callers | body read (batch main-007) |
| `0x700021c6a0` | `0xd0` | 0 | loads the "`$(PLATFORM)/PRESENTATION/EmoSitchTree.sit`" situation tree into the name buffer at +0... | body read (batch main-007) |
| `0x700021f904` | 0x4 | 0 | tail-call thunk into `f_7001127b08`, the routine whose strings mention "base" | body read (batch main-008) |
| `0x700021fae0` | `0x1c0` | 1 | schedules work on the `+0xe20` worker using `nn::os::GetCurrentThread` | body read (batch 011) |
| `0x700021fed0` | `0x58` | 0 | allocates `0x1f0`-byte object and constructs it via `f_700016db7c` | body read (batch 012) |
| `0x700021ff28` | `0x48` | 0 | allocates `0x1f0`-byte object via `f_700016db4c`, stores pointer | body read (batch 012) |
| `0x7000220588` | `0xd0` | 1 | fires the mound-visit notification, formatting the "`Mound Visit: %d`" line once the game-state c... | body read (batch main-008) |
| `0x70002233f8` | `0x17c` | 1 | builds the base label with sprintf: "`(PassThru %s)`" for a live object, "`BASE_NULL`" when the s... | body read (batch main-008) |
| `0x7000225488` | `0x24` | 0 | deleting destructor: calls `f_7000225450` then frees the object | body read (batch 012) |
| `0x70002255a4` | `0x24` | 0 | deleting destructor: calls `f_70002255a0` then frees the object | body read (batch 012) |
| `0x7000229830` | `0x4dc` | 0 | virtual update computing an angle with atan2f, stores `+0x20` | body read (batch 012) |
| `0x700022c490` | `0x4fc` | 0 | registers the ball-event names ("`BackPick`", "`BallHomerun`", "`PitchReleased`", ...) and fills... | body read (batch main-008) |
| `0x700022da54` | `0x24` | 0 | deleting destructor calling `f_700022d810` then free | body read (batch 012) |
| `0x7000230e40` | `0x16c` | 1 | loads floats at `+0x78c+0x30`/`0x38` and calls atan2f | body read (batch 012) |
| `0x7000231a80` | `0x1b8` | 1 | resets object at `+0x4b000` with strcpy, memset and `f_7000235924` | body read (batch 012) |
| `0x7000232530` | `0x2e20` | 2 | loads the in-game tutorial XML and builds the `OnRamp` tutorial pages (`header`, `body`, `footer`,... | body read (batch main-008) |
| `0x7000235eb8` | `0x788` | 4 | composes the tutorial text that replaces the swing text model ("`^replace^`", "`REPLACESWINGTEXT`... | body read (batch main-008) |
| `0x7000236690` | `0x260` | 14 | string builder: concatenates and searches with strcat/strstr | body read (batch 012) |
| `0x70002368f0` | `0x260` | 2 | string builder: strcat/strstr/strcpy on a `0x208`-byte buffer | body read (batch 012) |
| `0x7000236c20` | `0x60` | 1 | returns 0 for an empty string, else strlen/strstr lookup | body read (batch 012) |
| `0x7000236c80` | `0xcc` | 1 | appends `x1` to a buffer with strlen/strcat when non-empty | body read (batch 012) |
| `0x7000237278` | `0x604` | 1 | builds the HOLD/stick control hints and tail-calls `f_7000235eb8` to emit them | body read (batch main-008) |
| `0x700023b0d0` | `0x2e0` | 1 | tutorial setup reading byte `+0x680` and loading `OnRamp`.xml | body read (batch 012) |
| `0x700023b3c0` | `0x38d4` | 1 | builds the plate-coverage and PCI tutorial widgets from the `OnRamp` definitions ("`Zone_Prepitch`"... | body read (batch main-008) |
| `0x700023ec94` | `0x45c` | 1 | maps controller button names ("`accept`", "`triangle`", "`circle`", "`square`", "`left`") to glyp... | body read (batch main-008) |
| `0x700023f2f0` | `0x20` | 1 | `std::vector` accessor on the container at `+0x4c0`; its callee is the length_error throw path (libra... | body read (batch main-008) |
| `0x700023f310` | `0x130` | 1 | string-keyed node insert using strcmp, strcpy and `f_700055a820` | body read (batch 012) |
| `0x700023f440` | `0x130` | 1 | string-keyed map insert using strcmp and strcpy | body read (batch 012) |
| `0x700023f7b0` | `0x1e0` | 1 | allocates an aligned array, parses values via `f_700023fb80`/`f_700023fe60` | body read (batch 012) |
| `0x700023f990` | `0x150` | 1 | scans a string and allocates an array of its length | body read (batch 012) |
| `0x700023fb80` | `0x2e0` | 1 | allocates an array then decodes via `f_7000240110` and `f_70002403d0` | body read (batch 012) |

</details>
<details>
<summary><code>0x7000240000</code> to <code>0x700027ffff</code> · 75 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| `0x7000241160` | `0x230` | 1 | computes a rotation with sinf/cosf and `f_70013f16e0` | body read (batch 012) |
| `0x7000241c00` | `0x3b0` | 2 | advances the baserunner "`crouch-to-run`" transition, blending radially and choosing the next ani... | body read (batch main-008) |
| `0x7000243b30` | `0x78` | 1 | constructs `0x18`-byte object with `+0xc`=`0x7ffffffff`, calls `f_70000cc4bc` | body read (batch 013) |
| `0x7000243ba8` | `0x10` | 1 | frees the pointer at `+0x0` if set | body read (batch 013) |
| `0x7000245bb8` | `0xff8` | 1 | animation blend-tree evaluator: clears `+0xe0` and walks the weighted children, guarded by the Weig... | body read (batch main-008) |
| `0x7000247004` | `0x210` | 1 | computes sinf/cosf from `+0xb8` and stores at `+0x138` | body read (batch 013) |
| `0x7000247214` | `0x104` | 2 | logs the stored pitch accuracy ("`pitchstoreaccuracy x %.6f y %.6f, PAR %.2f`") and stores the co... | body read (batch main-008) |
| `0x7000248ea8` | `0xaa0` | 4 | pitch-meter update: accumulates into the float at `+0x94` and labels the result "... | body read (batch main-008) |
| `0x7000249e38` | `0xce0` | 1 | AI pitch-accuracy solver; honours the debug widget that forces the AI to throw inside the strike... | body read (batch main-008) |
| `0x700024b6a8` | `0x150` | 3 | if state `+0x12` is not 7, converts entry with sinf/cosf | body read (batch 013) |
| `0x700024ba80` | `0x390` | 1 | searches for a valid inaccuracy spot for the guess zone, retrying and printing the two `CalcValidI`... | body read (batch main-008) |
| `0x700024ca64` | `0x154` | 1 | computes vector length with sqrtf, calls `f_70000aa7c0` | body read (batch 013) |
| `0x700024e8e8` | `0x4f8` | 1 | turns the analog stick into a pitch angle with sinf/cosf and logs "Analog Pitching Resolved Stick... | body read (batch main-008) |
| `0x700024f7c8` | `0x258` | 2 | computes the pitch-meter position and pixel and logs "... | body read (batch main-008) |
| `0x70002501b4` | `0xd0` | 1 | prints "`Pitch Meter Initialized!`", allocates the `0x96c8`-byte meter object and zeroes its small... | body read (batch main-008) |
| `0x7000250284` | `0x30` | 1 | frees pointer at `+0x8a8` and clears the slot | body read (batch 013) |
| `0x7000250a60` | `0x100` | 1 | formats a three-character key with snprintf "`%c%c%c`" from the meter fields and looks up its glyph | body read (batch main-008) |
| `0x7000251470` | `0x6e0` | 2 | projects table entry with sinf/cosf, calls `f_70002ea384` | body read (batch 013) |
| `0x7000252110` | `0x12c` | 1 | zeroes output vector, builds with sinf/cosf and `f_70002ea384` | body read (batch 013) |
| `0x70002523c8` | `0x440` | 2 | draws meter arc with sinf/cosf, tails `f_7000252110` | body read (batch 013) |
| `0x7000256530` | `0x2cc` | 1 | picks the "`Working throw ring`" or "`Working catch ring`" animation state for the fielder object... | body read (batch main-008) |
| `0x70002569b0` | `0x590` | 1 | builds the "`Throw Ring`"/"`Catch Ring`" overlay rings; the map's ASTC-codec label looks wrong fo... | body read (batch main-008) |
| `0x700025a280` | `0x350` | 1 | per-frame "`working`" state update: reads the interpolant at `x2`, calls `f_700025a5d0` and dispatche... | body read (batch main-008) |
| `0x700025a7c0` | `0x2e0` | 5 | compares the `+0x40` state words of two ring objects and updates the "`working throw ring`" animation | body read (batch main-008) |
| `0x700025aaa0` | `0x690` | 1 | advances the "`working`" animation: calls `f_70013576dc`, `f_7001440d60` and the `f_70000bebe4`/f_70000... | body read (batch main-008) |
| `0x700025c220` | `0x168` | 1 | grows `+0xc` toward 0.0498 limit with sinf/cosf, calls `f_700025c388` | body read (batch 013) |
| `0x700025c388` | `0xe8` | 2 | uses `+0xa48` sub-object, sinf/cosf, calls `f_700135027c` | body read (batch 013) |
| `0x700025d39c` | `0xf0` | 1 | computes sinf/cosf placement, calls `f_700135027c` and `f_700167557c` | body read (batch 013) |
| `0x700025e3b4` | `0x99c` | 4 | the "`working ring`" per-frame update: resolves the ring via `f_7001453dec` and `f_7000260c70` and re... | body read (batch main-008) |
| `0x7000264c70` | `0x40` | 0 | vtable slot 5 computes cosf(x) scaled by pi | body read (batch 014) |
| `0x7000265380` | `0x6ec` | 1 | builds the "`Loco Ring`" locomotion overlay and returns state `0x12` or `0x13` from the branch test | body read (batch main-008) |
| `0x7000265b5c` | `0x344` | 1 | instantiates the bat-boy and ball-boy stools ("`LFBatboyStool`", "`RFBatboyStool`", "... | body read (batch main-008) |
| `0x7000265f14` | `0x24` | 0 | deleting destructor: calls `f_7000265ea0` then free | body read (batch 014) |
| `0x7000266360` | `0x330` | 1 | ballboy/working-ring state dispatcher: reads child `+0x148` and `+0x540`, then calls the stand and si... | body read (batch main-009) |
| `0x7000266690` | `0x288` | 2 | sets up the `SITTING IDLE` pose on the player reached through `[x0+0x8]` and its child `+0x148` | body read (batch main-009) |
| `0x700026691c` | `0x1b4` | 1 | runs the sit-to-stand transition (`SIT 2 STAND`) back into the standing idle pose | body read (batch main-009) |
| `0x7000266ad0` | `0x6d8` | 1 | SIT 2 `STAND` transition state: full v8-v15 save plus 482 lines of pose and turn work | body read (batch main-009) |
| `0x70002671a8` | `0x408` | 1 | FOUL OVER WALL reaction: drives the standing idle pose while the foul ball is out of play | body read (batch main-009) |
| `0x70002675b0` | `0x930` | 1 | return-to-position sequence: handles the `RETURN` TO POS delay and turn phases | body read (batch main-009) |
| `0x7000267ee0` | `0x2f0` | 1 | stand-to-sit transition into the `SITTING IDLE` pose | body read (batch main-009) |
| `0x70002681d0` | `0xa90` | 1 | working-ring state step: memsets the scratch block, reads child `+0x148` and calls the ring pose he... | body read (batch main-009) |
| `0x7000268c60` | `0x7c8` | 1 | second working-ring step with only a v8 save: memset plus the `f_700135027c`/`f_7001435640` sequence... | body read (batch main-009) |
| `0x70002696a0` | `0xb98` | 22 | shared ARB working-ring update with 22 callers: stores `x4` at `sp+0xdc` and runs `f_700143bf44`/f_7001... | body read (batch main-009) |
| `0x700026b5e0` | `0x5144` | 8 | huge loco-ring/moving-catch transition state machine (5520 lines) that builds temp and placeholde... | body read (batch main-009) |
| `0x7000271448` | `0x22e8` | 2 | Get ball in ring state (2370 lines): fetches the ball into the `working ring` and writes the `+0x8`... | body read (batch main-009) |
| `0x7000273798` | `0x1ec` | 4 | vtable slot 3 memsets a buffer and tail-calls `f_700055a810` twice | body read (batch 014) |
| `0x7000274360` | `0x114` | 1 | throw-cancel dispatch: reads `LD8[x0+0x540]` and logs the thrower and target of the cancelled throw | body read (batch main-009) |
| `0x7000274a60` | `0x74c` | 1 | loco-ring rebuild: gathers the working-ring child via `f_7000178ca0` and retargets, testing the 0x5... | body read (batch main-009) |
| `0x7000275888` | `0x178` | 2 | walks list at `[x1]`, self-tails to `f_7000275888`, then frees | body read (batch 014) |
| `0x7000275aa8` | `0x24` | 0 | deleting destructor: calls `f_7000275aa4` then free | body read (batch 014) |
| `0x7000275acc` | `0x88` | 0 | vtable slot 3: on state `+0x10` == 5 computes atan2f | body read (batch 014) |
| `0x7000275cdc` | `0x530` | 1 | working-ring message handler dispatching to the hips-idle, face-runner and face-batter pose helpers | body read (batch main-009) |
| `0x700027620c` | `0x4c0` | 1 | working-ring handler that falls back to the standing idle pose through `f_7000279a80` | body read (batch main-009) |
| `0x7000276904` | `0x340` | 2 | decides between standing idle and post-play idle after a play; 2 callers, indirect=17 | body read (batch main-009) |
| `0x700027701c` | `0x118` | 1 | requests the `STAND_TO_HIPS` into `HIPS IDLE` pose with timing args `0x14` / `0xb4` / `0x1e` | body read (batch main-009) |
| `0x7000277134` | `0x52c` | 1 | stance selector: picks a hips / turn / crouch / facing transition from the child `+0x148` state byte | body read (batch main-009) |
| `0x7000277660` | `0x528` | 1 | batter-facing idle: handles `CROUCH_TO_FACE_BATTER` and drives `FACE_BATTER IDLE` with the ARB ri... | body read (batch main-009) |
| `0x7000277b88` | `0x218` | 1 | falls back from the batter-facing crouch to standing idle when the `+0x660` query says so | body read (batch main-009) |
| `0x7000277da0` | `0x11c` | 1 | pickoff out: plays `CROUCH_TO_PICKOFF_OUT` (args `0x2a`, 0x7, `0xb4`) then returns to standing idle | body read (batch main-009) |
| `0x7000277ebc` | `0x124` | 1 | pickoff safe variant of the crouch-to-stand recovery, same `0x2a` / 0x7 argument setup | body read (batch main-009) |
| `0x7000277fe0` | `0x430` | 1 | post-play sequence: `PRE_POST_PLAY` then `POST_PLAY` phases before standing idle | body read (batch main-009) |
| `0x7000278410` | `0x4b0` | 1 | reaction state: turn-to-face, `PRE REACTION IDLE` and `HR_REACTION` clips for the home-run reaction | body read (batch main-009) |
| `0x70002788c0` | `0x6d0` | 1 | slap-hands celebration, then back to the standing idle pose | body read (batch main-009) |
| `0x7000278f90` | `0x718` | 1 | second return-to-position handler (delay then turn) for the working-ring player | body read (batch main-009) |
| `0x70002796a8` | `0x3d8` | 1 | post-play idle pose update reading the child `+0x148` chain | body read (batch main-009) |
| `0x7000279a80` | `0x730` | 2 | crouch-to-stand recovery into standing idle or turn-to-face; 500 lines and 2 callers | body read (batch main-009) |
| `0x700027a1b0` | `0x188` | 1 | post-play stand-to-hips pose request using the same 2 / 2 / `0x1e` timing arguments | body read (batch main-009) |
| `0x700027a338` | `0x31c` | 1 | post-play idle: chooses `STAND_TO_FAIR` or `STAND_TO_FOUL` after the play | body read (batch main-009) |
| `0x700027a654` | `0x29c` | 1 | large update computing atan2f and calling `f_700135027c` and `f_70013f1200` | body read (batch 014) |
| `0x700027a8f0` | `0x4c0` | 1 | avoid-ball dodge state that afterwards turns to face the ball | body read (batch main-009) |
| `0x700027adb0` | `0x670` | 1 | avoid-player sidestep state driven by the same pose helpers as the avoid-ball state | body read (batch main-009) |
| `0x700027b420` | `0xaf0` | 1 | signal sequence state machine: pre-signal idle, signal turn, signal runner and post-signal idle | body read (batch main-009) |
| `0x700027e570` | `0x3cc` | 3 | stride state: sets up `STRIDE IDLE` and handles `STRIDE CANCEL`; 258 lines, 3 callers | body read (batch main-009) |
| `0x700027ee3c` | `0xbe8` | 2 | step-out state machine: stores the owner at `+0x3f0` and cycles the `StepOut` pres/idle clips | body read (batch main-009) |
| `0x700027fdf0` | `0x340` | 1 | bunt stance state machine: `Bunt Set`, `Bunt Idle` and `Bunt Unset` clips, owner stored at `+0x3f0` | body read (batch main-009) |

</details>
<details>
<summary><code>0x7000280000</code> to <code>0x70002bffff</code> · 70 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| `0x700028053c` | `0x730` | 2 | swing classification: picks `Swing WayIn` / `Early Swing` / `WayOut`, `Swing Practice` or... | body read (batch main-009) |
| `0x7000280ce4` | `0x718` | 1 | take-pitch and miss classification: `Take Pitch`, Bunt Miss, Bunt `Take Pitch`, Swing Miss Bat Slip | body read (batch main-009) |
| `0x70002814a8` | `0x15c` | 1 | creates the `BatterCheckSwingRing` state: operator new, clears `+0xc0` and initialises the ring | body read (batch main-009) |
| `0x7000281604` | `0x440` | 1 | check-swing handler: reads `[x0+0x400]`, requests clip `0x2e` and can fall back to `STRIDE IDLE` | body read (batch main-009) |
| `0x7000281c3c` | `0x480` | 1 | hit-by-pitch reaction clips: `Stride HBP`, `Stride HBP Miss`, `Bunt HBP`, `Bunt HBP Miss` and... | body read (batch main-009) |
| `0x7000282550` | `0x1cd0` | 1 | walk and appeal-walk departure: plays `Walk`, `Walk Run`, Bunt Swing Miss Run and Bunt Swing Out;... | body read (batch main-009) |
| `0x70002845c4` | `0xa00` | 1 | builds the whole batter ring set: Batter Main, `StepIn`, `StepOut`, Bunt, Swing and `PostPitch` rings | body read (batch main-009) |
| `0x700028501c` | `0x1ac` | 5 | multi-base destructor: stores vtable pointers, self-tails, frees | body read (batch 014) |
| `0x70002851d8` | `0x24` | 0 | deleting destructor: calls `f_700028501c` then free | body read (batch 014) |
| `0x70002851fc` | `0x28` | 0 | deleting destructor for this`-0x10`: `f_700028501c` then free | body read (batch 014) |
| `0x7000285224` | `0x28` | 0 | deleting destructor for this`-0x18`: `f_700028501c` then free | body read (batch 014) |
| `0x700028524c` | `0x480` | 0 | batter state step keyed on the stance: reads `[x0+0x8]` through `f_70001b0418` and the `+0x14c` counter | body read (batch main-009) |
| `0x7000285a34` | `0x44` | 0 | debug callback: prints the ring-callback marker with puts and tails the swing-zero update | body read (batch main-009) |
| `0x7000285a78` | `0x468` | 2 | batter walk-up presentation: Walk Up, Presenation In and Step In clips (1128 bytes) | body read (batch main-009) |
| `0x7000286a1c` | `0x3b8` | 0 | batter per-pitch bookkeeping: counts pitches this AB and inning and formats the pitch-count line | body read (batch main-009) |
| `0x7000286f30` | `0x17fc` | 1 | large at-bat resolution: adds the run, updates the score state and calls `f_7000289740`; 1687 lines | body read (batch main-009) |
| `0x700028872c` | `0xd2c` | 2 | zeroes the swing motion after the pitch and logs the transition; 957 lines, 2 callers | body read (batch main-009) |
| `0x700028a8e0` | `0x89c` | 1 | check-swing timing evaluation: compares swing against check timing, logs it and memcpys the resul... | body read (batch main-009) |
| `0x700028d01c` | `0x238` | 1 | asserts game state via `f_70001fc168` then runs the reaction | body read (batch 014) |
| `0x700028d254` | `0x758` | 1 | large copy-and-animate pass: memcpy plus a 5.0 float | body read (batch 014) |
| `0x700028e4c8` | `0x2c8` | 10 | memsets its output and fills it via `f_70000c8a40` | body read (batch 014) |
| `0x700028ec24` | `0x4e8` | 1 | copies a struct with memcpy then calls `f_7001687d50` | body read (batch 014) |
| `0x700028fc48` | `0x124` | 0 | slot 4: loads and applies the batting_ik.pose IK data to the batter | body read (batch main-009) |
| `0x700028ff1c` | `0x41c` | 1 | builds the bullpen catcher's ring set: `Bullpen Catcher Receive`, Throw, Catch and... | body read (batch main-009) |
| `0x70002905b8` | `0x94c` | 0 | `SCREAM` (Sony audio engine) cue step for the pre-pitch wait and walk-back states; 623 lines, indir... | body read (batch main-009) |
| `0x7000292f60` | 0x4 | 0 | deleting destructor: tail-calls operator delete on this (vtable `0x70021786c0` slot 1) | body read (batch main-010) |
| `0x700029307c` | `0x110` | 1 | creates the "`Catcher Ring`" reaction entry: names it through `f_7001443f10` and zeroes the `+0xc0` pair | body read (batch main-010) |
| `0x700029416c` | `0x12c` | 2 | creates the "`Catcher Catch`" reaction entry with `f_7001443f10` and registers it through `f_700055a810` | body read (batch main-010) |
| `0x700029597c` | `0x17c` | 1 | creates the "`Catcher Trans Ring`" entry, allocating with operator new and a "Radial" transition | body read (batch main-010) |
| `0x7000295e88` | `0x25c8` | 0 | 9672-byte animator (vtable slot 4) that selects the "`Hit Reaction`", "`HR Watch`" and "... | body read (batch main-010) |
| `0x700029b1a0` | `0x294` | 1 | allocates a `0x100`-byte block (align 8) from the `+0x918` pool and fills it; body quotes "`333@`" | body read (batch main-010) |
| `0x700029b734` | `0x8c` | 1 | creates the "`Catcher Signs`" clip with `f_7001443f10` and stores the result at `+0x28` | body read (batch main-010) |
| `0x700029be24` | `0x12c` | 1 | creates the "`Catcher Start`" clip through `f_7001443f10` and stores it at the result pointer | body read (batch main-010) |
| `0x700029c448` | `0x514` | 1 | `SCREAM` audio: builds the catcher reaction bank, calling `f_700029307c`, `f_700029be24` and `f_700029597c` | body read (batch main-010) |
| `0x700029caf0` | `0xa20` | 0 | catcher stance machine: drives "`SQUAT`", "`PRE_SET`", "`TO_SET`", "`SET_IDLE`" and "`PRE_CATCH`"... | body read (batch main-010) |
| `0x700029d820` | 0x8 | 0 | thunk: subtracts `0x10` from this and tails `f_700029d6b0`, the transform updater of the same class | body read (batch main-010) |
| `0x700029de80` | `0x1c10` | 3 | 7184-byte fielder play-resolution routine; the body quotes "`erCardNextAskPlayer`" | body read (batch main-010) |
| `0x70002a1d5c` | 0x4 | 0 | deleting destructor: tail-calls operator delete (vtable `0x70021786e8` slot 1) | body read (batch main-010) |
| `0x70002a1d68` | 0x4 | 0 | deleting destructor: tail-calls operator delete (vtable `0x7002178de8` slot 1) | body read (batch main-010) |
| `0x70002a1d6c` | 0x4 | 0 | deleting destructor: tail-calls operator delete (vtable `0x7002178808` slot 1) | body read (batch main-010) |
| `0x70002a1d78` | 0x4 | 0 | deleting destructor: tail-calls operator delete (vtable `0x7002178ed0` slot 1) | body read (batch main-010) |
| `0x70002a1d7c` | 0x4 | 0 | deleting destructor: tail-calls operator delete (vtable `0x7002178fb8` slot 1) | body read (batch main-010) |
| `0x70002a1d80` | 0x4 | 0 | deleting destructor: tail-calls operator delete (vtable `0x7002178b50` slot 1) | body read (batch main-010) |
| `0x70002a1d84` | 0x4 | 0 | deleting destructor: tail-calls operator delete (vtable `0x7002178c38` slot 1) | body read (batch main-010) |
| `0x70002a1d94` | 0x4 | 0 | deleting destructor: tail-calls operator delete (vtable `0x70021790a0` slot 1) | body read (batch main-010) |
| `0x70002a1e78` | 0x4 | 0 | deleting destructor: tail-calls operator delete (vtable `0x7002179188` slot 1) | body read (batch main-010) |
| `0x70002a2bac` | 0x4 | 0 | deleting destructor: tail-calls operator delete (vtable `0x70021791b0` slot 1) | body read (batch main-010) |
| `0x70002a2bb4` | 0x4 | 0 | deleting destructor: tail-calls operator delete (vtable `0x70021792d0` slot 1) | body read (batch main-010) |
| `0x70002a2bb8` | `0x18` | 1 | `std::vector` range check: throws through `f_700000e650` for the `vector` at `+0x4c0` (library code) | body read (batch main-010) |
| `0x70002a8470` | `0x4b0` | 0 | builds the "`working ring`" target object (memset plus `f_7001443f10`) for the `RoleCover` machine | body read (batch main-010) |
| `0x70002a8920` | `0x33fc` | 4 | 13308-byte fielder state machine driving the "`Working ring`" poses with "`Hit reaction`" and "... | body read (batch main-010) |
| `0x70002ad324` | `0x68c` | 2 | `RoleCover` dispatcher: chooses among the working-ring, hit-reaction and tag-setup routines | body read (batch main-010) |
| `0x70002ad9b0` | `0x11f8` | 1 | 4600-byte "`Working ring`" blend calling `f_700032cf44` and `f_70002bb430`; also quotes "`1_Off`" | body read (batch main-010) |
| `0x70002aef88` | `0x738` | 1 | plays the "`hold runner shuffle to tag setup`" sequence and writes the resulting transforms at +0... | body read (batch main-010) |
| `0x70002af6c0` | `0x4708` | 3 | 18184-byte fielder routine covering the "`offset-to-cover 3B`" and "`catch-ready-to-stand`" moves | body read (batch main-010) |
| `0x70002b3dc8` | `0x47c` | 1 | aims at the "`pitcher point`" for a `hit reaction`, then dispatches the object's vtable `+0x18` | body read (batch main-010) |
| `0x70002b4244` | `0xdd4` | 1 | hit-reaction player that stores the chosen clip at `+0x70`/`+0x6e` and the pose at `+0x28` | body read (batch main-010) |
| `0x70002b5018` | `0x548` | 1 | hit-reaction setup reading the `+0x148` record; calls `f_700143c0e0` and `f_7000183230` | body read (batch main-010) |
| `0x70002b5560` | `0x104c` | 1 | the "`back away on TIY`" reaction: backs the fielder off through `f_7001469620`/`f_70014699e0` | body read (batch main-010) |
| `0x70002b6834` | `0x438` | 1 | duck animation selector: picks the "`duck anim`"/"`duck idle`" clip and assigns state 3 or 5 | body read (batch main-010) |
| `0x70002b6c6c` | `0x278` | 1 | plays the "`Un-duck`" clip and restores the stance through `f_70014344f0` | body read (batch main-010) |
| `0x70002b6ffc` | `0x218` | 1 | one-time init guarded by `__cxa_guard_acquire` around `f_7001436c00` | body read (batch 015) |
| `0x70002b8260` | `0x3160` | 2 | 12640-byte catcher force/tag machine covering "`catcher-force-to-tag-setup`" and "... | body read (batch main-010) |
| `0x70002bc668` | 0x4 | 0 | deleting destructor: tail-calls operator delete (vtable `0x70021793f0` slot 1) | body read (batch main-010) |
| `0x70002bcd60` | `0x1310` | 5 | post-catch handling: plays "`post-catch-miss`" and then resumes the "`Working ring`" | body read (batch main-010) |
| `0x70002be070` | `0x5a8` | 2 | plays the "`Celebrate Great Catch`" animation and dispatches a virtual call afterwards | body read (batch main-010) |
| `0x70002be828` | `0x900` | 3 | turns the fielder to face the ball ("`Turn to face ball`") using `f_7001468f04` and `f_700146d5f4` | body read (batch main-010) |
| `0x70002bf1f4` | `0x214` | 2 | "`Avoid outfielder`" step: offsets the fielder away from the `+0x1728` blocking outfielder | body read (batch main-010) |
| `0x70002bf884` | `0x53c` | 2 | `RoleCutoff` entry: switches on the `+0x4` sub-state (1..3) and dispatches the cutoff state machine | body read (batch main-010) |
| `0x70002bfdc0` | `0xccc` | 1 | transitions the cutoff fielder "`to idle`" through `f_70002c2e30` and `f_700018310c` | body read (batch main-010) |

</details>
<details>
<summary><code>0x70002c0000</code> to <code>0x70002fffff</code> · 102 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| `0x70002c0a8c` | `0x7cc` | 1 | hit-reaction pose built from sinf/cosf offsets and applied through `f_70014733b4` | body read (batch main-010) |
| `0x70002c1258` | `0x150` | 1 | "`Duck idle`" entry: plays the duck clip through `f_70016703f0` and stores its length | body read (batch main-010) |
| `0x70002c13a8` | `0x144` | 1 | plays the "`Un-duck`" clip to stand the fielder back up | body read (batch main-010) |
| `0x70002c14ec` | `0x378` | 1 | the "`Fake cutoff catch`" animation: builds the fake-catch pose via `f_700166f8f4` | body read (batch main-010) |
| `0x70002c1864` | `0x17c` | 1 | the "`OLE catch`" miss animation; tests flag `0xc361` through `f_700143bf44` | body read (batch main-010) |
| `0x70002c19e0` | `0x950` | 1 | the "`Trailer shuffle to ball`" move toward a "`Working ring`" target | body read (batch main-010) |
| `0x70002c2e30` | `0xda0` | 1 | full "`Working ring`" routine calling `f_700143c0e0` and `f_70002c2d60` for the running catch | body read (batch main-010) |
| `0x70002c3bd0` | `0x378` | 1 | starts a transition ("`start-trans test`"), building a large float constant at `sp+0x8` | body read (batch main-010) |
| `0x70002c3fb0` | 0x4 | 0 | deleting destructor: tail-calls operator delete (vtable `0x7002179440` slot 1) | body read (batch main-010) |
| `0x70002c87a4` | `0x50` | 0 | deleting destructor: releases the `+0x58` sub-object then tails operator delete | body read (batch main-010) |
| `0x70002c882c` | `0x50` | 0 | deleting destructor for the this`-0x10` form: releases `+0x48` then tails operator delete | body read (batch main-010) |
| `0x70002cc550` | 0x4 | 0 | deleting destructor: tail-calls operator delete (vtable `0x7002179518` slot 1) | body read (batch main-010) |
| `0x70002cc904` | `0x478` | 1 | batting-stance router calling the "POST APPEAL NO SWING IDLE" and "AVOID PLAYER START" state entries | body read (batch main-010) |
| `0x70002ccd7c` | `0x2f8` | 1 | second stance router: calls `f_70002d3bb0`, `f_70002d6b30` and `f_70002d58c0` for the watch-play states | body read (batch main-010) |
| `0x70002cd074` | 0x8 | 0 | thunk: clears `x1` and tails the "Crouch Trans" routine `f_70002cd07c` | body read (batch main-010) |
| `0x70002cd07c` | `0x424` | 3 | the "`Crouch Trans`" routine: checks the `+0x10` state and calls `f_700022c478`/`f_700143b550` | body read (batch main-010) |
| `0x70002cde88` | `0x358` | 1 | appeal animation set: "`APPEAL SWING`"/"`APPEAL NO SWING`" plus their post-appeal idle poses | body read (batch main-010) |
| `0x70002ce1e0` | `0x5d0` | 1 | avoid-player start sequence with "`AVOID PLAYER START`" and the "`INF FLY OUT`"/"`STANDING IDLE`"... | body read (batch main-010) |
| `0x70002ce7b0` | `0xc70` | 1 | fair/foul call sequences: "`PRE FAIR IDLE`" to "`FAIR CALL`" to "`POST FAIR IDLE`", and the foul... | body read (batch main-010) |
| `0x70002cf420` | `0x620` | 1 | home-run sequence: "`PRE HOMERUN IDLE`" to "`HOMERUN STAND`"/"`HOMERUN TURN`" to "`HOMERUN IDLE`" | body read (batch main-010) |
| `0x70002cfa40` | `0x9c0` | 1 | pickoff sequence: "`PICKOFF DUCK`", "`PICKOFF TURN`", "`PICKOFF PRE_TURN_IDLE`" and the crouch/kn... | body read (batch main-010) |
| `0x70002d0400` | `0x640` | 1 | batting-stance "`Working Ring`" variant that keys the resulting pose on the `x2` argument | body read (batch main-010) |
| `0x70002d0a40` | `0x196c` | 1 | umpire call machine: "`SAFE TURN`" to "`SAFE CALL`" to "`POST SAFE IDLE`", and the out equivalents | body read (batch main-010) |
| `0x70002d30a8` | `0x2c8` | 1 | "`PITCH COMPLETED STAND`" then "`PITCH COMPLETED IDLE`" transition for the batter | body read (batch main-010) |
| `0x70002d3370` | `0x840` | 1 | batter stance "`Working Ring`" routine that also drives "`BREAKDOWN`" and "`WATCH PLAY IDLE`" | body read (batch main-010) |
| `0x70002d3bb0` | `0x1d10` | 2 | 7440-byte reposition cycle: "`REPOSITION`" to "`REPOSITION TURN`"/"`AVOID BALL`" to "... | body read (batch main-010) |
| `0x70002d58c0` | `0x1018` | 2 | return-to-position cycle: "`WATCH PLAY STAND`" to "`RETURN TO POS TURN`" to "`RETURN TO POS IDLE`" | body read (batch main-010) |
| `0x70002d6b30` | `0x181c` | 2 | 6172-byte watch-play cycle through "`WATCH PLAY TURN`", "`WATCH PLAY DUCK`" and the knees/hips-to... | body read (batch main-010) |
| `0x70002d834c` | `0x1f8` | 1 | the "`Crouch Trans`" transition for the batter, dispatched through the `+0x688` sub-object | body read (batch main-010) |
| `0x70002d8544` | 0x4 | 0 | deleting destructor: tail-calls operator delete (vtable `0x70021795d0` slot 1) | body read (batch main-010) |
| `0x70002d8548` | `0x458` | 0 | umpire call sequence: "`SAFE CALL`"/"`OUT CALL`" then "`POST CALL IDLE`"; sets flag `0x2000` at `+0x28` | body read (batch main-010) |
| `0x70002d8f90` | `0x75c` | 0 | batter stance dispatcher on the `x1` event id (`0xde`, `0xbc`, ...) that plays the matching clip | body read (batch main-010) |
| `0x70002d9b6c` | `0x158` | 1 | "`APPEAL STAND`" then "`APPEAL IDLE`" pose for the batter's appeal | body read (batch main-010) |
| `0x70002d9cc4` | `0x148` | 4 | "`BALL STAND`" / "`BALL IDLE`" pose with code 4 or 2 chosen from bit 0 of `x2` | body read (batch main-010) |
| `0x70002d9e0c` | `0x224` | 1 | "`HAND BALL`" and "`HAND BALL IDLE`" poses using the `+0x148` record | body read (batch main-010) |
| `0x70002da204` | `0x1ac` | 1 | "`BALK STAND`" / "`BALK IDLE`" pose, gated on the `f_70002803f0` and `f_700027c760` checks | body read (batch main-010) |
| `0x70002da3b0` | `0x1c8` | 1 | "`CHECK SWING POINT`" and "`CHECK SWING IDLE`" poses driven by `f_700032c8c4` | body read (batch main-010) |
| `0x70002da578` | `0x16c` | 1 | "`DROP 3RD STRIKE STAND`" then "`DROP 3RD STRIKE IDLE`" poses | body read (batch main-010) |
| `0x70002da6e4` | `0x6d4` | 2 | "`HIT REACT`" then "`HIT REACT IDLE`" batter reaction, choosing code `0x19` or 0xc | body read (batch main-010) |
| `0x70002dafd4` | `0x13c` | 1 | "`HBP POINT`" and "`HBP IDLE`" reaction to being hit by a pitch | body read (batch main-010) |
| `0x70002db110` | `0x1dc` | 1 | "`BALL HIT UMP`" and "`BALL HIT UMP IDLE`" umpire reactions | body read (batch main-010) |
| `0x70002db2ec` | `0x1ac` | 1 | "`WALK STAND`"/"`WALK IDLE`" and "`IBB POINT`"/"`IBB IDLE`" batter poses | body read (batch main-010) |
| `0x70002db498` | `0x144` | 1 | "`FAIR CALL`" and "`FAIR CALL IDLE`" umpire call, code `0x21` or `0x22` from `x2` | body read (batch main-010) |
| `0x70002db5dc` | `0x13c` | 1 | "`FOUL CALL`" and "`FOUL CALL IDLE`" umpire call | body read (batch main-010) |
| `0x70002db718` | `0x438` | 1 | "`SAFE CALL`"/"`OUT CALL`" umpire call with the close variants and "`MAKE CALL IDLE`"; uses atan2f | body read (batch main-010) |
| `0x70002dbb50` | `0x5ec` | 1 | "`MOVE TO CALL`" walk-in then "`MOVE TO CALL IDLE`", facing "`FACE HOME`" | body read (batch main-010) |
| `0x70002dc13c` | `0x360` | 1 | "`PASSED BALL`" / "`PASSED BALL STRIKE`" then "`PASSED BALL IDLE`" for the batter | body read (batch main-010) |
| `0x70002dc49c` | `0x22c` | 1 | "`PICKOFF STAND`"/"`PICKOFF AVOID`"/"`PICKOFF IDLE`" batter reaction to a pickoff attempt | body read (batch main-010) |
| `0x70002dc6c8` | `0x168` | 1 | "`PITCH CLOCK VIOLATION REACTION`" then "`PITCH CLOCK VIOLATION IDLE`" | body read (batch main-010) |
| `0x70002dc830` | `0x220` | 1 | "`Crouch Trans`" entry that resolves the `+0x688` sub-object and ends in "`SET IDLE`" | body read (batch main-010) |
| `0x70002dca50` | `0x398` | 1 | "`RETURN TO POS FACE HOME`" to "`RETURN TO POS`" to "`RETURN TO POS EOI`"/"`RETURN TO POS IDLE`"... | body read (batch main-010) |
| `0x70002dcde8` | `0x1d8` | 1 | "`STEPOFF`" then "`STEPOFF IDLE`" for the batter after a step-off | body read (batch main-010) |
| `0x70002dcfc0` | `0x148` | 1 | builds the `STRIKE IDLE` strike stance: sets vector constants and calls `f_70018c1360` with 0xb and... | body read (batch main-011) |
| `0x70002dd108` | `0x238` | 1 | strikeout reaction: walks `x0+0x8` to `+0x148` to `+0xb0` and selects the `STRIKEOUT 3RD OUT` variant | body read (batch main-011) |
| `0x70002dd390` | `0x574` | 3 | watch-play stance state machine: chooses `WATCH PLAY STAND`/TURN/IDLE and drives the fielder ring... | body read (batch main-011) |
| `0x70002dd92c` | `0x2e0` | 1 | initialises the working-ring buffer (memset) and registers the `AVOID TRANS` transition to f_7000... | body read (batch main-011) |
| `0x70002ddd00` | `0x610` | 2 | batter walkup/pre-set stance dispatch (`WARMUP`, `CLEAN PLATE`, `PRE_SET`, `WALKUP`); ends by set... | body read (batch main-011) |
| `0x70002de988` | `0x104` | 1 | computes atan2f facing angle and calls `f_70013f1200` | body read (batch 016) |
| `0x70002dea98` | `0x3f4` | 2 | out-of-play working-ring handler: switches on the event code at `x1+0x8` (compare 0xc) and rebuilds... | body read (batch main-011) |
| `0x70002df308` | `0xf10` | 1 | large out-of-play `working ring` evaluator (1005 lines): blends the ring poses through `f_700165c6`... | body read (batch main-011) |
| `0x70002e0444` | `0x22c` | 1 | plays the `foul reaction` ring on the fielder at `+0x148`, keyed by the `+0x258` animation id | body read (batch main-011) |
| `0x70002e0a8c` | `0x12c` | 4 | plays the `Hit reaction` ring when both ring ids are non-null; guards `x1`/`x2` then reads the kind a... | body read (batch main-011) |
| `0x70002e1888` | `0x708` | 1 | `StartWindup` handler: prints "`StartWindup - %s (#%d)`" and drives the pitcher's windup ring (408... | body read (batch main-011) |
| `0x70002e2330` | `0x18` | 1 | sqrt wrapper: computes `FOP_SQRT` and returns 1.0 for negative input, otherwise tail-calls sqrtf | body read (batch main-011) |
| `0x70002e235c` | `0xa88` | 1 | builds the pitcher prepitch state graph: `Pitcher Loop` / `Pitcher Signs` / `Pitcher Prepitch` /... | body read (batch main-011) |
| `0x70002e2fb4` | `0x12d4` | 2 | memsets `0x1254` bytes and clears `+0xa0` of a state block | body read (batch 016) |
| `0x70002e436c` | `0x24` | 0 | destructor: calls `f_70002e4288` then frees the object | body read (batch 016) |
| `0x70002e47d4` | `0x780` | 0 | Post pitch idle entry: clears `+0x13c` and selects among the `Pitch` / `To Catch` / `Catch` /... | body read (batch main-011) |
| `0x70002e51d4` | `0xabc` | 2 | pickoff AI: rolls the pickoff and back-pick chances and logs them under the {`PITCHING`-... | body read (batch main-011) |
| `0x70002e77ec` | `0x32c` | 1 | To `Catch` / `Catch` / `Walk back` state: reads the `+0x148` player and dispatches the catcher ring... | body read (batch main-011) |
| `0x70002e8528` | `0x34c` | 1 | formats the pitcher debug text (topspeed, energy/confidence, pitch type and speed) with sprintf | body read (batch main-011) |
| `0x70002e91d8` | `0x1f0` | 2 | compares `+0x5b0` with `0x18` and prints via puts | body read (batch 016) |
| `0x70002e9a20` | `0x3a4` | 4 | memcpy of `0x170` bytes then calls `f_70016703f0` | body read (batch 016) |
| `0x70002e9dc4` | `0x35c` | 2 | prints the at-bat debug block: the count/outs line plus the pitcher H-K-BB line, through puts | body read (batch main-011) |
| `0x70002ec780` | `0x794` | 0 | AI batter pitch accounting: logs the GPC pitch tally and tail-calls `f_70002450b0` | body read (batch main-011) |
| `0x70002efe40` | `0x60c` | 0 | vtable slot 32 pose step: sets `+0x410` = 1 and `+0x412` = 0 and indexes the `+0xc0` array by `+0x108` | body read (batch main-011) |
| `0x70002f0468` | `0x450` | 0 | vtable slot 4: enters the `Stepoff` / `Stepoff Ready` ring, registering it with `f_7001443f10` and... | body read (batch main-011) |
| `0x70002f0e70` | `0x110` | 1 | logs the `WindupTimeMult` warning and zeroes both out parameters | body read (batch main-011) |
| `0x70002f1108` | `0x2f4` | 1 | zeroes `0x10c` bytes with memset and clears `+0x120` | body read (batch 016) |
| `0x70002f3b00` | `0x24` | 0 | destructor calling `f_70002f3afc` then freeing | body read (batch 016) |
| `0x70002f3f50` | `0x634` | 2 | builds the `RolePostPlay working ring`: memsets the ring, wires the branch-out and pitcher-emo tr... | body read (batch main-011) |
| `0x70002f4584` | `0x2e4` | 1 | post-play catcher emotion ring: chooses between `catcher emo`, `catcher knees emo` and... | body read (batch main-011) |
| `0x70002f4868` | `0x28c` | 1 | pitcher emotion transition: blends the pitcher emo ring, using the transition variant when the co... | body read (batch main-011) |
| `0x70002f4af4` | `0x3b8` | 1 | post-play `crouch-to-stand` transition for the catcher, event id `0xc377` | body read (batch main-011) |
| `0x70002f54b4` | `0x10c` | 1 | post-play hit-reaction branch: looks the ring up through `f_7000190498` and plays the... | body read (batch main-011) |
| `0x70002f55c0` | `0x100` | 1 | strikeout reaction: tests bit `0x10` of the `+0x104` flags on the `+0x148` player before playing the re... | body read (batch main-011) |
| `0x70002f56c0` | `0x1960` | 1 | post-play positional ring chooser: picks `Catcher at position` or `Fielder at position` and drive... | body read (batch main-011) |
| `0x70002f7cc8` | `0x2f8` | 1 | post-play clap entry: runs `f_70002f8e9c` then plays the clap with throw-ring blending | body read (batch main-011) |
| `0x70002f81ec` | `0x1dc` | 1 | timing variant of the `post-play clap`, seeded with the `0x461c0000` constant and -1.0 sentinels | body read (batch main-011) |
| `0x70002f86f0` | `0x204` | 1 | post-play branch-out transition: gates on the `+0x148` actor and its `+0x8` field, then runs `f_700143`... | body read (batch main-011) |
| `0x70002f88f4` | `0x5a8` | 1 | post-play `Working` ring evaluator (383 lines) built around `f_70013f850c` and the `f_7000349ad8` hel... | body read (batch main-011) |
| `0x70002f9d14` | `0xb48` | 1 | catcher `Working Ring` builder (755 lines): lays out the ring nodes and blends them through f_700... | body read (batch main-011) |
| `0x70002fad20` | `0x334` | 1 | hold-runner ring: reads the actor at `+0x148` and the `+0x660` table entry, plays `hold runner stand`... | body read (batch main-011) |
| `0x70002fb688` | `0x2bc` | 1 | constructor of the `Prepitch Ring`: zeroes `+0x10`/`+0x18`, allocates with operator new and builds th... | body read (batch main-011) |
| `0x70002fb944` | `0x2cc` | 1 | loads `+0x1a0` and `+0xdc8`, calls TLS init `f_7001c1fb80` | body read (batch 016) |
| `0x70002fbc10` | `0x24` | 0 | destructor calling `f_70002fb944` then freeing | body read (batch 016) |
| `0x70002fbc34` | `0x654` | 0 | `PREPITCH` `WAIT` emotion state: initialises the `EMO_PRE_WAIT` ring via `f_70002fc288` and hands the p... | body read (batch main-011) |
| `0x70002fda5c` | `0x48c` | 1 | the `PREPITCH WAIT` work loop (304 lines, 11 indirect calls) that samples the input/pose state ea... | body read (batch main-011) |
| `0x70002fecf8` | `0x60c` | 1 | Working Ring evaluation after the prepitch wait (402 lines): `f_7000184dc8` and `f_7000de7ec8` drive... | body read (batch main-011) |
| `0x70002ff960` | `0xf4` | 1 | reads `+0x8f0` and `+0xd08`, allocates with operator new | body read (batch 016) |
| `0x70002ffaf4` | `0x130` | 0 | computes atan2f for a heading | body read (batch 016) |
| `0x70002ffc24` | `0xa0` | 0 | atan2f on vectors read from `+0x718` | body read (batch 016) |

</details>
<details>
<summary><code>0x7000300000</code> to <code>0x700033ffff</code> · 162 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| `0x70003016e0` | `0xec` | 1 | destroys `+0x20` sub-object then frees via tail | body read (batch 016) |
| `0x700030182c` | `0xd20` | 0 | base-running reaction dispatcher: picks among `Branch reaction at base` / at home / tagged out /... | body read (batch main-011) |
| `0x700030254c` | `0x2fc` | 1 | Branch reaction at base: branches on the `+0x1c` kind against 1 and plays the base-runner reaction | body read (batch main-011) |
| `0x7000303054` | `0x22c` | 14 | validates `x1` in 1..4 then calls atan2f | body read (batch 016) |
| `0x7000304604` | `0x3bc` | 1 | constructs the `Runner reaction ring`: zeroes `+0x20`/`+0x50`/`+0x60`, registers it with `f_7001443f10` a... | body read (batch main-011) |
| `0x7000305748` | `0x24` | 0 | destructor calling `f_70003056a8` then freeing | body read (batch 016) |
| `0x7000307690` | `0x1e0` | 1 | memcpy into `+0xa0` buffer, calls `f_7000303280` | body read (batch 016) |
| `0x7000307870` | `0x5bc` | 1 | Working Ring blend pass (380 lines): `f_7000de8290` and `f_7001355820` build the ring weights | body read (batch main-011) |
| `0x7000308780` | `0x1cd4` | 1 | the large runner animation selector (1928 lines): chooses among `Working`, `Working ring 2` and... | body read (batch main-011) |
| `0x700030a804` | `0x166c` | 2 | runner slide/`avoid` decision: chooses `avoid`, `jump run`, `hesitate` or `TouchedBase` and ends... | body read (batch main-011) |
| `0x700030c1c8` | `0x2408` | 11 | the `Change-of-direction test`: the largest runner steering routine (2456 lines), choosing... | body read (batch main-011) |
| `0x700030e630` | `0x840` | 13 | the shared `Working ring` driver used by 13 callers (563 lines): dispatches through a virtual +0x... | body read (batch main-011) |
| `0x700030f008` | `0xd0` | 2 | reads `+0x148` type, memcpy, tails `f_7000303530` | body read (batch 016) |
| `0x700030f760` | `0x9a8` | 2 | working-ring pose blend (662 lines) that selects between two weights when the code equals 4 | body read (batch main-011) |
| `0x7000311b44` | `0x87c` | 1 | Working ring builder variant: subtracts `0x8f` from the message id, memsets the ring and hashes it... | body read (batch main-011) |
| `0x7000313c30` | `0x694` | 1 | Working ring variant that measures the path with `f_70000c2d40` and `f_70001b202c` (377 ops elided) | body read (batch main-011) |
| `0x70003142c4` | `0x344` | 1 | Working ring index seed: writes the 1,2,3 index array on the stack and calls `f_7000313254` and f_7... | body read (batch main-011) |
| `0x7000314608` | `0x868` | 2 | Working ring evaluation on the `+0x148` actor, returning 1 through an indirect `+0x20` dispatch (470... | body read (batch main-011) |
| `0x7000316458` | `0x4f8` | 1 | Working ring variant keyed off the `+0x80` handle of the `+0x148` actor (269 ops elided) | body read (batch main-011) |
| `0x7000317b30` | `0x2c0` | 1 | Working ring build taking the two tag arguments `x1`/`x2` and the `+0x148` actor (147 ops elided) | body read (batch main-011) |
| `0x7000317df0` | `0x744` | 7 | Working Ring dispatcher: subtracts `0x6d` from the id and calls the change-of-direction test f_7000... | body read (batch main-011) |
| `0x7000318534` | `0x29c` | 1 | return-to-dugout ring builder: ORs the `+0x50` and `+0x51` flags to skip the walk-back and installs t... | body read (batch main-011) |
| `0x70003187ec` | `0x5cc` | 1 | Swim move ring state: sets up the swim-move animation with `f_700143cc88` and `f_700144b270` (313 ops... | body read (batch main-011) |
| `0x70003190a8` | `0x260` | 1 | clears `+0x16c`/`+0x120` then computes atan2f angle | body read (batch 017) |
| `0x7000319fc0` | `0xc40` | 1 | large `Working Ring` builder (846 lines): builds a temporary ring through `f_70003115ec` and f_7000... | body read (batch main-011) |
| `0x700031adf8` | `0x418` | 1 | working-ring sampling step: reads the `+0x1728` entry off the `+0x60` context and uses the `f_7000348a`... | body read (batch main-011) |
| `0x700031bc4c` | `0x17ec` | 0 | working-ring vtable step (1641 lines, 14 indirect) that runs the whole fielder ring graph and cal... | body read (batch main-011) |
| `0x700031ef3c` | `0x6c0` | 1 | Working ring evaluator that treats the id `0x6d` specially (L_700031f5f4) around `f_700032b648` and f... | body read (batch main-011) |
| `0x700031fc28` | `0x498` | 1 | Working ring evaluation taking four arguments that reuses the `f_700030be70` mask test (260 ops eli... | body read (batch main-011) |
| `0x70003200c0` | `0x3c0` | 1 | builds a `Working Ring` through `f_70003115ec`, then runs the change-of-direction test `f_700030c1c8`... | body read (batch main-011) |
| `0x7000320480` | `0x430` | 1 | working-ring pair sampler: calls `f_7000329c24` and `f_7000329c38` for the two halves and compares th... | body read (batch main-011) |
| `0x7000320f18` | `0x528` | 2 | builds the `RoleSupport working ring`: registers it with `f_7001443f10` and wires `f_70003256d8` and... | body read (batch main-011) |
| `0x70003221ac` | `0x498` | 1 | support hit reaction: resolves the `+0x148` actor and its `+0x6a8` table, then sets byte `+0x1c7` to `x22` | body read (batch main-011) |
| `0x7000322644` | `0x1d8` | 1 | Avoid Throw reaction: chooses the avoid-throw variant by comparing the `+0x40` kind to 4 | body read (batch main-011) |
| `0x700032281c` | `0x5f8` | 1 | Duck reaction state: chooses between `Duck` and `Duck idle` and runs the ducked idle loop (341 op... | body read (batch main-011) |
| `0x7000322e14` | `0x2f8` | 1 | Un-duck reaction: ends the ducked pose using the `+0x40` kind through `f_700146e4e4` and `f_700146fd54` | body read (batch main-011) |
| `0x700032310c` | `0x16dc` | 1 | avoid-puppet steering routine (1551 lines): drives the `Duck` / `Hit reaction` avoidance and retu... | body read (batch main-011) |
| `0x70003247e8` | `0x2a8` | 1 | work-ring state routine for the "`Hit reaction`" node: reads the `+0x148` object off `x0+0x8` and run... | body read (batch main-002) |
| `0x7000324a90` | `0x3f0` | 1 | work-ring state routine for the "`stand after pitch`" node: `+0x148` object off `x0+0x8`, then f_7001... | body read (batch main-002) |
| `0x7000324e80` | `0x1ec` | 1 | computes atan2f angle then `f_70003488c8` and `f_70002be618` | body read (batch 017) |
| `0x70003251fc` | `0x4dc` | 1 | work-ring state routine for the "`pitcher emo trans`" node: reads `+0x148` and ends in a float comp... | body read (batch main-002) |
| `0x70003258ec` | `0x140` | 1 | work-ring routine for "`Move out of baseline`": loads the `+0x148` object and the `+0x6a8` field off... | body read (batch main-002) |
| `0x7000325a2c` | `0x32c` | 1 | work-ring routine for "`Point ball in dirt`": walks `+0x148`, tests `LD32[x8+0x8]` and calls `f_700146`... | body read (batch main-002) |
| `0x70003265f0` | `0x2b4` | 1 | reads `+0x258` then time-to-location via `f_7001436950` | body read (batch 017) |
| `0x70003268a4` | `0x3ec` | 1 | work-ring routine for "`pitcher move off mound`", reached from the avoid-puppet steering routine... | body read (batch main-002) |
| `0x7000326e10` | 0x4 | 0 | destructor, vtable `0x700217a280` slot 1: 5-line body that is only a tail jump to operator delete | body read (batch main-002) |
| `0x7000326e30` | `0x24` | 0 | destructor: calls `f_7000326e2c` then frees object | body read (batch 017) |
| `0x7000326e70` | `0xff4` | 0 | slot 4 state update for the "`Test trans`" node: 1090 lines, memset and 9 indirect calls, ends st... | body read (batch main-002) |
| `0x7000327e70` | `0x3fc` | 1 | builds the "`working`" ring node from `x0+0x8`: memset, registers it via `f_7001443f10`, then f_70014... | body read (batch main-002) |
| `0x70003298e8` | 0x4 | 0 | destructor, vtable `0x700217a320` slot 1: 5-line tail jump to operator delete | body read (batch main-002) |
| `0x700032d89c` | 0x4 | 0 | destructor, vtable `0x700217a370` slot 1 of 26: bare 4-byte tail jump to operator delete | body read (batch main-002) |
| `0x700032db50` | `0x104` | 1 | logs runner base change through `f_700032dc54`, updates base | body read (batch 018) |
| `0x700032dc54` | `0x1fc` | 3 | formats the runner/base report via sprintf (`ON %s`, `BETWEEN %s and %s`, `(FREE BASE)`) after te... | body read (batch main-002) |
| `0x700032fd94` | `0x41c0` | 2 | the 8427-line runner decision machine: emits the foul decision and foul-ball command log lines, c... | body read (batch main-002) |
| `0x7000335a24` | `0xe0` | 1 | logs a base description via sprintf (`BETWEEN %s and %s` / `ON %s`) after range-checking the base... | body read (batch main-002) |
| `0x7000335b04` | `0x528` | 1 | steal timing routine: rolls the steal attempt success/timing, logs the `STEAL`-`JUMPTIMING` line,... | body read (batch main-002) |
| `0x700033602c` | `0x1f4` | 2 | runner-overtaking notification: compares the base at `+0x10` with `x20` and calls `f_70001c2384` on the... | body read (batch main-002) |
| `0x7000337d70` | `0x498` | 1 | formats a base description via sprintf and clears the byte at `+0x4c` when the base lookup succeeded | body read (batch main-002) |
| `0x70003386e0` | `0x110` | 2 | prints `BETWEEN` range check through `f_7000337d70` | body read (batch 018) |
| `0x700033c96c` | 0x4 | 0 | destructor, vtable `0x700217a480` slot 1: 4-byte tail jump to operator delete | body read (batch main-002) |
| `0x700033c980` | 0x4 | 0 | destructor, vtable `0x700217a4a8` slot 1: tail jump to operator delete | body read (batch main-002) |
| `0x700033c994` | 0x4 | 0 | destructor, vtable `0x700217a4d0` slot 1: tail jump to operator delete | body read (batch main-002) |
| `0x700033ca20` | 0x4 | 0 | destructor, vtable `0x700217a4f8` slot 1: 4-byte body, tail to operator delete | body read (batch main-002) |
| `0x700033ca34` | 0x4 | 0 | destructor, vtable `0x700217a520` slot 1: tail to operator delete | body read (batch main-002) |
| `0x700033cac8` | 0x4 | 0 | destructor, vtable `0x700217a548` slot 1: 4-byte tail to operator delete | body read (batch main-002) |
| `0x700033cb64` | 0x4 | 0 | destructor, vtable `0x700217a570` slot 1: tail to operator delete | body read (batch main-002) |
| `0x700033cb78` | 0x4 | 0 | destructor, vtable `0x700217a598` slot 1: tail to operator delete | body read (batch main-002) |
| `0x700033cb8c` | 0x4 | 0 | destructor, vtable `0x700217a5c0` slot 1: tail to operator delete | body read (batch main-002) |
| `0x700033cba0` | 0x4 | 0 | destructor, vtable `0x700217a5e8` slot 1: tail to operator delete | body read (batch main-002) |
| `0x700033cbb4` | 0x4 | 0 | destructor, vtable `0x700217a610` slot 1: 4-byte tail to operator delete | body read (batch main-002) |
| `0x700033cbc8` | 0x4 | 0 | destructor, vtable `0x700217a638` slot 1: tail to operator delete | body read (batch main-002) |
| `0x700033cbdc` | 0x4 | 0 | destructor, vtable `0x700217a660` slot 1: tail to operator delete | body read (batch main-002) |
| `0x700033cbf0` | 0x4 | 0 | destructor, vtable `0x700217a688` slot 1: 4-byte tail to operator delete | body read (batch main-002) |
| `0x700033cc04` | 0x4 | 0 | destructor, vtable `0x700217a6b0` slot 1: tail to operator delete | body read (batch main-002) |
| `0x700033cc78` | 0x4 | 0 | destructor, vtable `0x700217a6d8` slot 1: tail to operator delete | body read (batch main-002) |
| `0x700033ccec` | 0x4 | 0 | destructor, vtable `0x700217a700` slot 1: 4-byte tail to operator delete | body read (batch main-002) |
| `0x700033cd60` | 0x4 | 0 | destructor, vtable `0x700217a728` slot 1: tail to operator delete | body read (batch main-002) |
| `0x700033ce34` | 0x4 | 0 | destructor, vtable `0x700217a750` slot 1: tail to operator delete | body read (batch main-002) |
| `0x700033cea4` | 0x4 | 0 | destructor, vtable `0x700217a778` slot 1: tail to operator delete | body read (batch main-002) |
| `0x700033cf20` | 0x4 | 0 | destructor, vtable `0x700217a7a0` slot 1: 4-byte tail to operator delete | body read (batch main-002) |
| `0x700033cfc8` | 0x4 | 0 | destructor, vtable `0x700217a7c8` slot 1: tail to operator delete | body read (batch main-002) |
| `0x700033d070` | 0x4 | 0 | destructor, vtable `0x700217a7f0` slot 1: 4-byte tail to operator delete | body read (batch main-002) |
| `0x700033d080` | 0x4 | 0 | destructor, vtable `0x700217a818` slot 1: tail to operator delete | body read (batch main-002) |
| `0x700033d090` | 0x4 | 0 | destructor, vtable `0x700217a840` slot 1: tail to operator delete | body read (batch main-002) |
| `0x700033d1a8` | 0x4 | 0 | destructor, vtable `0x700217a868` slot 1: tail to operator delete | body read (batch main-002) |
| `0x700033d274` | 0x4 | 0 | destructor, vtable `0x700217a890` slot 1: tail to operator delete | body read (batch main-002) |
| `0x700033d340` | 0x4 | 0 | destructor, vtable `0x700217a8b8` slot 1: 4-byte tail to operator delete | body read (batch main-002) |
| `0x700033d420` | 0x4 | 0 | destructor, vtable `0x700217a8e0` slot 1: tail to operator delete | body read (batch main-002) |
| `0x700033d448` | 0x4 | 0 | destructor, vtable `0x700217a908` slot 1: tail to operator delete | body read (batch main-002) |
| `0x700033d464` | 0x4 | 0 | destructor, vtable `0x700217a930` slot 1: tail to operator delete | body read (batch main-002) |
| `0x700033d480` | 0x4 | 0 | destructor, vtable `0x700217a958` slot 1: 4-byte tail to operator delete | body read (batch main-002) |
| `0x700033d494` | 0x4 | 0 | destructor, vtable `0x700217a980` slot 1: tail to operator delete | body read (batch main-002) |
| `0x700033d4b0` | 0x4 | 0 | destructor, vtable `0x700217a9a8` slot 1: 4-byte tail to operator delete | body read (batch main-002) |
| `0x700033d4c4` | 0x4 | 0 | destructor, vtable `0x700217a9d0` slot 1: tail to operator delete | body read (batch main-002) |
| `0x700033d544` | 0x4 | 0 | destructor, vtable `0x700217a9f8` slot 1: tail to operator delete | body read (batch main-002) |
| `0x700033d5c8` | 0x4 | 0 | destructor, vtable `0x700217aa20` slot 1: 4-byte tail to operator delete | body read (batch main-002) |
| `0x700033d680` | 0x4 | 0 | destructor, vtable `0x700217aa48` slot 1: tail to operator delete | body read (batch main-002) |
| `0x700033d738` | 0x4 | 0 | destructor, vtable `0x700217aa70` slot 1: tail to operator delete | body read (batch main-002) |
| `0x700033d75c` | 0x4 | 0 | destructor, vtable `0x700217aa98` slot 1: tail to operator delete | body read (batch main-002) |
| `0x700033d780` | 0x4 | 0 | destructor, vtable `0x700217aac0` slot 1: 4-byte tail to operator delete | body read (batch main-002) |
| `0x700033d7a4` | 0x4 | 0 | destructor, vtable `0x700217aae8` slot 1: tail to operator delete | body read (batch main-002) |
| `0x700033d7c8` | 0x4 | 0 | destructor, vtable `0x700217ab10` slot 1: tail to operator delete | body read (batch main-002) |
| `0x700033d7cc` | `0x100` | 0 | virtual slot 2: atan2f angle then `f_70003406a0` | body read (batch 018) |
| `0x700033d8cc` | 0x4 | 0 | destructor, vtable `0x700217ab38` slot 1: tail to operator delete; its sibling slot 2 does atan2f t... | body read (batch main-002) |
| `0x700033d8d0` | `0x144` | 0 | virtual call vtable`+0xb8`, atan2f, then `f_70003406a0` | body read (batch 018) |
| `0x700033da14` | 0x4 | 0 | destructor, vtable `0x700217ab60` slot 1: 4-byte tail to operator delete | body read (batch main-002) |
| `0x700033da34` | 0x4 | 0 | destructor, vtable `0x700217ab88` slot 1: tail to operator delete; sibling slot 2 is atan2f with a... | body read (batch main-002) |
| `0x700033da38` | `0x118` | 0 | atan2f with 0.6 constant then `f_70003406a0` | body read (batch 018) |
| `0x700033db50` | 0x4 | 0 | destructor, vtable `0x700217abb0` slot 1: tail to operator delete; sibling slot 2 tests that float... | body read (batch main-002) |
| `0x700033dbf0` | 0x4 | 0 | destructor, vtable `0x700217abd8` slot 1: tail to operator delete; sibling slot 2 tests that float... | body read (batch main-002) |
| `0x700033dc90` | 0x4 | 0 | destructor, vtable `0x700217ac00` slot 1: tail to operator delete; sibling slot 2 tests that float... | body read (batch main-002) |
| `0x700033dd30` | 0x4 | 0 | destructor, vtable `0x700217ac28` slot 1: 4-byte tail to operator delete | body read (batch main-002) |
| `0x700033ddd0` | 0x4 | 0 | destructor, vtable `0x700217ac50` slot 1: tail to operator delete | body read (batch main-002) |
| `0x700033dde4` | 0x4 | 0 | destructor, vtable `0x700217ac78` slot 1: tail to operator delete | body read (batch main-002) |
| `0x700033ddf8` | 0x4 | 0 | destructor, vtable `0x700217aca0` slot 1: 4-byte tail to operator delete | body read (batch main-002) |
| `0x700033de1c` | 0x4 | 0 | destructor, vtable `0x700217acc8` slot 1: tail to operator delete | body read (batch main-002) |
| `0x700033de80` | 0x4 | 0 | destructor, vtable `0x700217acf0` slot 1: tail to operator delete | body read (batch main-002) |
| `0x700033dee4` | 0x4 | 0 | destructor, vtable `0x700217ad18` slot 1: 4-byte tail to operator delete | body read (batch main-002) |
| `0x700033df48` | 0x4 | 0 | destructor, vtable `0x700217ad40` slot 1: tail to operator delete | body read (batch main-002) |
| `0x700033dfc4` | 0x4 | 0 | destructor, vtable `0x700217ad68` slot 1: tail to operator delete | body read (batch main-002) |
| `0x700033e03c` | 0x4 | 0 | destructor, vtable `0x700217ad90` slot 1: 4-byte tail to operator delete | body read (batch main-002) |
| `0x700033e0d4` | 0x4 | 0 | destructor, vtable `0x700217adb8` slot 1: tail to operator delete | body read (batch main-002) |
| `0x700033e0ec` | 0x4 | 0 | destructor, vtable `0x700217ade0` slot 1: tail to operator delete | body read (batch main-002) |
| `0x700033e0f8` | 0x4 | 0 | destructor, vtable `0x700217ae08` slot 1: 4-byte tail to operator delete | body read (batch main-002) |
| `0x700033e104` | 0x4 | 0 | destructor, vtable `0x700217ae30` slot 1: tail to operator delete | body read (batch main-002) |
| `0x700033e120` | 0x4 | 0 | destructor, vtable `0x700217ae58` slot 1: 4-byte tail to operator delete | body read (batch main-002) |
| `0x700033e13c` | 0x4 | 0 | destructor, vtable `0x700217ae80` slot 1: tail to operator delete | body read (batch main-002) |
| `0x700033e158` | 0x4 | 0 | destructor, vtable `0x700217aea8` slot 1: tail to operator delete | body read (batch main-002) |
| `0x700033e174` | 0x4 | 0 | destructor, vtable `0x700217aed0` slot 1: 4-byte tail to operator delete | body read (batch main-002) |
| `0x700033e1f4` | 0x4 | 0 | destructor, vtable `0x700217aef8` slot 1: tail to operator delete | body read (batch main-002) |
| `0x700033e274` | 0x4 | 0 | destructor, vtable `0x700217af20` slot 1: 4-byte tail to operator delete | body read (batch main-002) |
| `0x700033e2f4` | 0x4 | 0 | destructor, vtable `0x700217af48` slot 1: tail to operator delete | body read (batch main-002) |
| `0x700033e374` | 0x4 | 0 | destructor, vtable `0x700217af70` slot 1: 4-byte tail to operator delete | body read (batch main-002) |
| `0x700033e3f4` | 0x4 | 0 | destructor, vtable `0x700217af98` slot 1: tail to operator delete | body read (batch main-002) |
| `0x700033e474` | 0x4 | 0 | destructor, vtable `0x700217afc0` slot 1: 4-byte tail to operator delete | body read (batch main-002) |
| `0x700033e4f4` | 0x4 | 0 | destructor, vtable `0x700217afe8` slot 1: tail to operator delete | body read (batch main-002) |
| `0x700033e574` | 0x4 | 0 | destructor, vtable `0x700217b010` slot 1: tail to operator delete | body read (batch main-002) |
| `0x700033e5f4` | 0x4 | 0 | destructor, vtable `0x700217b038` slot 1: 4-byte tail to operator delete | body read (batch main-002) |
| `0x700033e674` | 0x4 | 0 | destructor, vtable `0x700217b060` slot 1: tail to operator delete | body read (batch main-002) |
| `0x700033e6f4` | 0x4 | 0 | destructor, vtable `0x700217b088` slot 1: 4-byte tail to operator delete | body read (batch main-002) |
| `0x700033e774` | 0x4 | 0 | deleting thunk, vtable `0x700217b0b0` slot 1: the whole body is a tail call to operator delete | body read (batch main-003) |
| `0x700033e7f4` | 0x4 | 0 | deleting thunk, vtable `0x700217b0d8` slot 1: frees through operator delete | body read (batch main-003) |
| `0x700033e874` | 0x4 | 0 | deleting thunk, vtable `0x700217b100` slot 1: frees through operator delete | body read (batch main-003) |
| `0x700033e8f4` | 0x4 | 0 | deleting thunk, vtable `0x700217b128` slot 1: frees through operator delete | body read (batch main-003) |
| `0x700033eab0` | 0x4 | 0 | deleting thunk, vtable `0x700217b150` slot 1: frees through operator delete | body read (batch main-003) |
| `0x700033eb04` | 0x4 | 0 | deleting thunk, vtable `0x700217b150` slot 5: frees through operator delete | body read (batch main-003) |
| `0x700033eb28` | 0x4 | 0 | deleting thunk, vtable `0x700217b198` slot 5: frees through operator delete | body read (batch main-003) |
| `0x700033eb7c` | 0x4 | 0 | deleting thunk, vtable `0x700217b198` slot 5: frees through operator delete | body read (batch main-003) |
| `0x700033eba0` | 0x4 | 0 | deleting thunk, vtable `0x700217b1e0` slot 1: frees through operator delete | body read (batch main-003) |
| `0x700033ebf4` | 0x4 | 0 | deleting thunk, vtable `0x700217b1e0` slot 5: frees through operator delete | body read (batch main-003) |
| `0x700033ec18` | 0x4 | 0 | deleting thunk, vtable `0x700217b228` slot 1: frees through operator delete | body read (batch main-003) |
| `0x700033ec6c` | 0x4 | 0 | deleting thunk, vtable `0x700217b228` slot 5: frees through operator delete | body read (batch main-003) |
| `0x700033ec90` | 0x4 | 0 | deleting thunk, vtable `0x700217b270` slot 1: frees the `+0x728` functor through operator delete | body read (batch main-003) |
| `0x700033ece4` | 0x4 | 0 | deleting thunk, vtable `0x700217b270` slot 5: frees through operator delete | body read (batch main-003) |
| `0x700033ed08` | 0x4 | 0 | deleting thunk, vtable `0x700217b2b8` slot 1: frees through operator delete | body read (batch main-003) |
| `0x700033ed5c` | 0x4 | 0 | deleting thunk, vtable `0x700217b2b8` slot 5: frees through operator delete | body read (batch main-003) |
| `0x700033ed80` | 0x4 | 0 | deleting thunk, vtable `0x700217b300` slot 1: frees the `+0x300` functor through operator delete | body read (batch main-003) |
| `0x700033edbc` | 0x4 | 0 | deleting thunk, vtable `0x700217b300` slot 5: frees through operator delete | body read (batch main-003) |
| `0x700033edec` | 0x4 | 0 | deleting thunk, vtable `0x700217b348` slot 1: frees the `+0x348` functor through operator delete | body read (batch main-003) |
| `0x700033ee28` | 0x4 | 0 | deleting thunk, vtable `0x700217b348` slot 5: frees through operator delete | body read (batch main-003) |
| `0x700033ee58` | 0x4 | 0 | deleting thunk, vtable `0x700217b390` slot 1: frees the `+0x390` functor through operator delete | body read (batch main-003) |
| `0x700033ee94` | 0x4 | 0 | deleting thunk, vtable `0x700217b390` slot 5: frees through operator delete | body read (batch main-003) |

</details>
<details>
<summary><code>0x7000340000</code> to <code>0x700037ffff</code> · 74 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| `0x70003400a4` | `0x94` | 0 | tests the bytes at `+0x41`/`+0x42`/`+0x43` and logs the "OFF IDFF RATE %f" line through `f_70000c4580` | body read (batch main-003) |
| `0x700034101c` | `0x1a4` | 1 | virtual call vtable`+0xb0`, atan2f, then `f_70003406a0` | body read (batch 018) |
| `0x70003419d8` | `0x1e4` | 9 | computes atan2f angle pair, stores result at `+0x28` | body read (batch 018) |
| `0x700034276c` | `0xb4` | 0 | slot 24: two virtual calls on the `+0xff0` object, then the shared Working ring driver `f_700030e630`... | body read (batch main-003) |
| `0x7000342960` | `0x608` | 0 | the Working Ring handler behind its own "`Working ring`" string: 407 lines calling the Working Ri... | body read (batch main-003) |
| `0x7000342fc4` | 0x4 | 0 | deleting thunk, vtable `0x700217b598` slot 1: frees through operator delete | body read (batch main-003) |
| `0x70003431d0` | `0x2b0` | 1 | vtable slot 17: moves buffer with memmove then `f_700144ce30` | body read (batch 018) |
| `0x7000343710` | `0x2f0` | 1 | zeroes a record, allocates through `f_700055a820` and memmoves the clip data (213 lines; sole calle... | body read (batch main-003) |
| `0x7000344134` | `0x580` | 1 | constructs the "`Runner Leadoff Ring`": registers it with `f_7001443f10`, clears `+0x100` and allocat... | body read (batch main-003) |
| `0x70003448b8` | 0x4 | 0 | deleting thunk, vtable `0x700217b6a0` slot 1: the body is a tail call to operator delete | body read (batch main-003) |
| `0x70003448bc` | 0x4 | 0 | deleting thunk, vtable `0x700217b790` slot 1: the body is a tail call to operator delete | body read (batch main-003) |
| `0x7000344aec` | `0x14` | 3 | vector error path: reports through `f_700000e650` at `x0+0x4c0`, then tails `f_7000344b00` (3 callers) | body read (batch main-003) |
| `0x7000345c90` | `0x3f0` | 1 | sorts with qsort and formats text with snprintf and memmove | body read (batch 019) |
| `0x70003462f0` | `0x930` | 1 | AI swing result handler: switches on (`x1` & `0xffff`) in the `0x86`..`0x93` range and logs "... | body read (batch main-003) |
| `0x7000346c20` | `0x159c` | 1 | 1496-line arena/minigame setup reading "`arena_submode`", "`minigame_type`" and "`player_ids`" fi... | body read (batch main-003) |
| `0x70003481d0` | `0x224` | 1 | 159-line report builder that snprintfs a "`NERFED!!!`" line and appends its strlen (caller `0x7000`... | body read (batch main-003) |
| `0x7000348810` | `0x74` | 2 | destructor body: installs vtable `+0x2b8+0x10` and frees the `+0x148` pointer and its array | body read (batch main-003) |
| `0x7000349b14` | `0x60` | 0 | slot 4: on the `f_70000a82f0` gate it asks `f_7001824b74` for `0x15` and tails the front-end substitute... | body read (batch main-003) |
| `0x7000349b8c` | `0x60` | 0 | slot 2: same `f_70000a82f0` gate and `0x15` request, but calls the pinch-hit path `f_700186df44` and re... | body read (batch main-003) |
| `0x700034a020` | 0x4 | 0 | deleting thunk, vtable `0x700217b9d0` slot 1: the body is a tail call to operator delete | body read (batch main-003) |
| `0x700034a078` | `0x148` | 2 | memsets a block and fills fields from `+0x1c` and `-0x14` | body read (batch 019) |
| `0x700034e2b0` | `0x192c` | 1 | 1713-line `Working`-state handler; uses the `+0x148` getter `f_70003488e0` and `f_70001b2190`/`f_70001b1f50` | body read (batch main-003) |
| `0x700035150c` | `0x1024` | 1 | 1106-line "`Loco Ring`" handler: calls `f_7000348c08` and `f_700146e590`/`f_700165b6d8` for the locomot... | body read (batch main-003) |
| `0x70003536c8` | `0x674` | 1 | large routine calling `f_70000a77f0` and memset | body read (batch 019) |
| `0x7000353d3c` | `0x3a4` | 1 | zeroes 16 bytes at `+0x40`, uses memchr, tail `f_70003542b0` | body read (batch 019) |
| `0x7000355dac` | `0x344` | 1 | trigonometry: acos, sinf, cosf on the input angle | body read (batch 019) |
| `0x70003560f0` | `0x1414` | 1 | 1380-line PCI timing adjuster that prints "`{PCIYAdjustFromTiming: %.2f}`" through puts | body read (batch main-003) |
| `0x7000358520` | `0x244` | 1 | 168-line swing hitchance/tipping evaluator: clears `+0x84`, loads `+0x78`/`+0xf8` and tails `f_7000574c40` | body read (batch main-003) |
| `0x70003593d4` | `0x9f4` | 1 | 683-line hit-chance computation that prints "`HIT CHANCE HERE??? %f`" and calls `f_7000359dc8` | body read (batch main-003) |
| `0x700035a0f8` | `0xaf4` | 1 | 760-line broken-bat eligibility check that ends by storing 4 at `+0x78` | body read (batch main-003) |
| `0x700035abec` | `0x17c` | 1 | computes the broken-bat chance from `LD8[x1+0x140 +0x4d]` and logs the chance/speed/location/timing... | body read (batch main-003) |
| `0x700035ad68` | `0xf8` | 1 | 71-line logger for "`OFF IDFF RATE %f`": reads the float at `+0xb8` and the field at `x0+0x8d5` | body read (batch main-003) |
| `0x700035ae60` | `0x46c` | 1 | 306-line timing-frame evaluator printing "`TIMING FRAMES A %f offdiff %f`" and the B/C/D variants | body read (batch main-003) |
| `0x700035b868` | `0x168` | 1 | memsets `0x90` bytes then loads float at `+0x34` | body read (batch 019) |
| `0x700035c0a0` | `0x3c0` | 0 | the "`Baez tag branch`" tag handler: tests the tag id `x1` against `0x3f` and runs `f_7001350530`/f_700... | body read (batch main-003) |
| `0x700035d0c0` | `0x260` | 1 | copies `0xd4`-byte records in a loop with memcpy | body read (batch 019) |
| `0x700035d320` | `0x5c` | 0 | guarded one-time initialisation with `__cxa_guard_acquire` and release | body read (batch 019) |
| `0x700035ffbc` | `0x304` | 1 | 206-line `Working`-state update on the `+0xc018` block, setting its `+0x74` byte at the end | body read (batch main-003) |
| `0x70003602c0` | `0x68c` | 7 | 444-line catcher tag transition: picks the tag-to-idle or catch-to-turn transition and sets the +... | body read (batch main-003) |
| `0x7000360c10` | `0x31c` | 1 | 209-line "`swim move miss`" handler on the `+0xc030` block, starting with `f_700032b3d0`(`LD64[+0x18]`, 0) | body read (batch main-003) |
| `0x7000360f2c` | `0xe4` | 3 | 63-line "`Post-tag idle`" transition reading the `+0xc030` block's `+0x48` ring and its `+0x104` count | body read (batch main-003) |
| `0x7000363320` | `0x190` | 1 | rotates with sinf and cosf then calls `f_7000367038` | body read (batch 019) |
| `0x7000365c80` | `0x590` | 2 | 387-line "`temp tag`" transition gated on the float at `x3` and the byte at `x1+0xf` | body read (batch main-003) |
| `0x7000366210` | `0x69c` | 2 | 469-line "`Pre-tag idle`" ring setup that returns early when the clip count at `x1+0x104` is below 1 | body read (batch main-003) |
| `0x7000368360` | `0x1498` | 3 | 1402-line `working`/idle/trans clip builder under the `+0xc018` block that sets bit 1 in the `+0x28`... | body read (batch main-003) |
| `0x70003698e4` | `0x18c` | 1 | computes heading with atan2f over `+0xc038` state | body read (batch 019) |
| `0x7000369a70` | `0x1a80` | 2 | large "`Working`" tag-ring state machine (1809 lines): calls `f_700036b4f0` and the catcher tag-to-... | body read (batch main-004) |
| `0x700036b4f0` | `0x81c` | 1 | working tag-ring step (542 lines): memsets a temp, calls `f_70003602c0` (catcher tag-to-tag-idle tr... | body read (batch main-004) |
| `0x700036bd0c` | `0x234` | 1 | initialises `0xc361` bytes and stores a word at `+0x18` | body read (batch 019) |
| `0x700036d2ec` | `0x174` | 2 | allocates and zeroes a vector via `MemAlign` and memset | body read (batch 019) |
| `0x700036d5d0` | `0xe0` | 1 | grows a vector: `MemAlign` then `f_70003747d0` | body read (batch 019) |
| `0x700036d91c` | `0x3a4` | 1 | writes the int `x3` to `x1+0x0` and drives the `working tag ring` through `f_7000369a70` | body read (batch main-004) |
| `0x700036dcc0` | `0x1080` | 1 | "`Working running tag ring`" controller (1123 lines): memsets a temp and calls `f_7000329c44` plus... | body read (batch main-004) |
| `0x7000371a94` | `0x1fc` | 1 | handles the "`bobbled tag pickup`" event: bails when the pointer at `x0+0xc030` has a null `+0x48` field | body read (batch main-004) |
| `0x7000371c90` | `0x9d0` | 1 | sets up the catch-branch transition: calls `f_700144b3c0`/`f_700032a130` and folds a compare result i... | body read (batch main-004) |
| `0x7000373a40` | `0x434` | 1 | cancels the tag ring: loads the `+0x148` pointer, memsets a temp and calls `f_700144b270`/`f_700144cd84` | body read (batch main-004) |
| `0x7000373e74` | `0x618` | 3 | queries the "`Working tag ring`" for the `G_FOCUS_CATEGORY_IDX` focus category and returns 0 when... | body read (batch main-004) |
| `0x700037469c` | 0x4 | 0 | deleting destructor slot 1 of vtable `0x700217bab8`: tail-calls operator delete | body read (batch main-004) |
| `0x70003746a0` | `0x130` | 1 | vector reserve via `MemAlign` and `f_70003747d0` | body read (batch 019) |
| `0x70003747d0` | `0x14` | 2 | reports a `std::vector` length_error for the container at `+0x4c0`, then tail-calls `f_70003747e4` | body read (batch main-004) |
| `0x70003749c0` | `0x38c` | 1 | array assignment using memmove | body read (batch 019) |
| `0x7000374d4c` | `0x14` | 1 | reports the `vector` length_error at `+0x4c0` and then tail-calls the deallocator `f_7000374d60` | body read (batch main-004) |
| `0x7000374d60` | 0x4 | 1 | deleting destructor slot 1 of vtable `0x700217bae0`: tail-calls operator delete | body read (batch main-004) |
| `0x7000374db4` | 0x4 | 0 | deleting destructor slot 5 of vtable `0x700217bae0`: tail-calls operator delete | body read (batch main-004) |
| `0x7000374e04` | `0x14` | 1 | reports the `vector` length_error at `+0x4c0` then tail-calls `f_7000374e18` | body read (batch main-004) |
| `0x7000374e18` | 0x4 | 1 | deleting destructor slot 1 of vtable `0x700217bb28`: tail-calls operator delete | body read (batch main-004) |
| `0x7000374e6c` | 0x4 | 0 | deleting destructor slot 5 of vtable `0x700217bb28`: tail-calls operator delete | body read (batch main-004) |
| `0x7000377230` | `0xce0` | 1 | "`Pre-catch`" state handler (876 lines): runs the pre-catch step through `f_70001b1f50` and f_70003... | body read (batch main-004) |
| `0x7000377f70` | `0x4d0` | 1 | working-ring sub-step comparing the `+0x28` value against 2 and calling the loco-ring transition bu... | body read (batch main-004) |
| `0x7000378440` | `0xa0` | 1 | creates the object held at `+0x9f0` and tail-forwards to `f_70005e6830` | body read (batch 020) |
| `0x70003784e0` | `0x80` | 1 | releases the `+0x9f0` object via `f_70005e69d0` then operator delete | body read (batch 020) |
| `0x7000378c64` | `0x29c` | 11 | copies a `0xa0`-byte record then runs two catch update paths | body read (batch 020) |
| `0x7000379ea0` | `0x14d0` | 5 | main canned-catch state machine (1436 lines, 29 indirect calls): copies `x26+0x8` into `x21+0x10` the... | body read (batch main-004) |
| `0x700037db00` | `0x18d4` | 2 | catcher-to-ready transition driver (1746 lines): handles the "`predictive catch`" and "... | body read (batch main-004) |

</details>
<details>
<summary><code>0x7000380000</code> to <code>0x70003bffff</code> · 60 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| `0x7000384a60` | `0x8c0` | 2 | throw decision routine: calls `f_700135027c` and `f_700037f3d4`, then sets bit `0x10000000000` in a fla... | body read (batch main-004) |
| `0x7000385a04` | `0x7dc` | 2 | working-ring evaluation: calls the `0x41`/`0x42` state-compare helper `f_700018f510` and compares a mul... | body read (batch main-004) |
| `0x7000386640` | `0x1290` | 2 | pre-canned-catch idle handler (1280 lines, 21 indirect calls): covers "`stand-to-catch-ready`" an... | body read (batch main-004) |
| `0x7000387ca8` | `0x328` | 1 | "`Pre-throw idle`" handler: reads the `+0xc0` pointer's `+0x104` field, makes one virtual call and re... | body read (batch main-004) |
| `0x7000387fd0` | `0x410` | 1 | "`Post-throw trans to idle`": returns 1 early when the byte at `+0xe0` is set, else runs the idle t... | body read (batch main-004) |
| `0x70003883e0` | `0xa30` | 1 | clears a struct with memset then runs effect handlers `f_7001657330`/`f_700168940c` | body read (batch 020) |
| `0x70003892d4` | `0x37c` | 1 | searches for a lower catch: logs "`Already had low catch %d.`" / "... | body read (batch main-004) |
| `0x700038a97c` | `0x854` | 1 | working catch ring handler: memcpys ring data, sets the `+0xd0` pair to 0/1 and `+0xd8` to 2 | body read (batch main-004) |
| `0x700038b57c` | `0x1690` | 1 | "`Deflection catch`" player (1538 lines): calls `f_700038cc0c`/`f_700038ce10` and re-runs the ring qu... | body read (batch main-004) |
| `0x700038e04c` | `0x12e4` | 1 | second working catch ring handler (1285 lines): calls `f_7001467fd0`/`f_7001444d10` and frees a temp... | body read (batch main-004) |
| `0x700038f470` | `0x284` | 1 | copies a record and calls `f_70013f82b8` then `f_7000378c64` | body read (batch 020) |
| `0x7000391000` | `0x5c8` | 1 | dispatcher over the catch substates: gates on the `+0x2c` byte and calls `f_700037db00` (catcher-to-r... | body read (batch main-004) |
| `0x70003915c8` | `0x198` | 7 | checks canned catch `f_7000379ea0` then dispatches catch work with memcpy | body read (batch 020) |
| `0x7000391bb0` | `0x580` | 1 | format-tag path using "`#*1F`": calls `f_7000378f00`/`f_700037d680` and `f_700032af00`, testing bit 0 o... | body read (batch main-004) |
| `0x7000392604` | `0x2c` | 0 | destructor calling `f_7000392388` then releasing the object | body read (batch 020) |
| `0x7000392fbc` | `0x5ec` | 2 | throw re-direct handler: builds the throw and catch re-direct rings and calls `f_7000181788` and f_... | body read (batch main-004) |
| `0x70003947b0` | `0x12c` | 1 | copies the object and calls `f_7001439ea4` then `f_7000393e20` | body read (batch 020) |
| `0x7000396960` | `0x1e0` | 1 | inserts into the `+0x80` buffer using memmove to shift elements | body read (batch 020) |
| `0x700039ebf0` | `0x1b0` | 2 | memsets `0x1818` bytes at `+0x70` and clears `+0x20a8` | body read (batch 020) |
| `0x700039f398` | `0x4d4` | 2 | predictive-idle helper: builds the "`temp catch ring`" into the `working throw ring`, calling the... | body read (batch main-004) |
| `0x700039fb90` | `0x7e0` | 2 | builds the "`Predictive target ring`" for catch slot `x3`-1 and calls `f_70003488a8`/`f_70003490f4` | body read (batch main-004) |
| `0x70003a0410` | `0xfe0` | 4 | writes the `working throw ring` at slot `x3`-1 and touches the "`Working ring`" flags; calls f_7000... | body read (batch main-004) |
| `0x70003a1610` | `0x3fc` | 7 | computes the working throw ring for "`Working ring 0`"/"`Working ring 1`" with a 10.0 float const... | body read (batch main-004) |
| `0x70003a1a0c` | `0x29c` | 5 | working catch ring query taking `x3` as slot: calls `f_70003a1df8`/`f_70003488c8` and returns 0 when th... | body read (batch main-004) |
| `0x70003a2360` | `0x1418` | 3 | predicted-catch builder (1385 lines): picks 9 or 1 from a float compare and calls `f_70003a3ad4`/f_... | body read (batch main-004) |
| `0x70003a388c` | `0x34` | 1 | allocates `0x2170` bytes and constructs it with `f_700039eb1c` | body read (batch 020) |
| `0x70003a38c0` | `0x18` | 1 | clears the owner slot and frees the object | body read (batch 020) |
| `0x70003a3a00` | `0x44` | 1 | resets a `0x20b0`-byte block at `+0x40` under the guard | body read (batch 020) |
| `0x70003a3a50` | `0x48` | 1 | creates the `+0xf20` singleton via `f_70003a388c` | body read (batch 020) |
| `0x70003a3a98` | `0x3c` | 1 | destroys the `+0xf20` singleton then frees it | body read (batch 020) |
| `0x70003a4714` | `0x2e0` | 5 | TIY ring builder: creates the TIY throw/catch/loco rings (id `0xc361`, `x3+0x2cb`) via `f_7000181788` a... | body read (batch main-004) |
| `0x70003a49f4` | `0x24c` | 1 | "`Pre-pending catch idle`": reads the `+0x3200` pointer and sets the pending catch through `f_700034`... | body read (batch main-004) |
| `0x70003a5350` | `0x9f4` | 1 | TIY working-ring / DP-relay-throw handler: calls `f_7000184870` and `f_700038a6a0`, zeroes `+0x321c` an... | body read (batch main-004) |
| `0x70003a6af0` | `0x3e0` | 3 | working-ring copy routine: memsets a temp, uses the `0x4000` flag and calls `f_7000de8030` | body read (batch main-004) |
| `0x70003a6f90` | `0x480` | 1 | "`Working Ring`" variant for `x1`==2: calls `f_70003a6af0` and `f_700143f114`, returns 1 when 0 < 4.0f | body read (batch main-004) |
| `0x70003a7410` | `0x53c` | 1 | "`Working Ring`" variant for `x1`==1: calls `f_70003a6af0`/`f_7000217a30` and returns 1 when 0 < 6.25f | body read (batch main-004) |
| `0x70003a7b98` | `0x10c` | 1 | allocates from the thread-local pool and tail-calls `f_70005e6830` | body read (batch 020) |
| `0x70003a7ca4` | `0xe8` | 1 | destroys the `+0x3b8` listener with `f_70005e69d0` then frees | body read (batch 020) |
| `0x70003a8140` | `0x7f0` | 0 | motion foot-placement validator (557 lines): calls `f_7000d1eaf4`, then reads the `+0x148` object and... | body read (batch main-004) |
| `0x70003a8aa0` | `0x170` | 0 | logs "Avg pre-pitch drift: %.2f Max Drift: %.2f" and tail-calls `f_70003a8c10` | body read (batch main-004) |
| `0x70003aa348` | `0x2c` | 0 | vtable slot 11: computes powf(3.0, x) minus 1.0 | body read (batch 021) |
| `0x70003aac20` | `0x40` | 3 | memcpy `0x450` bytes and rewrites masked flag at `+0x38` | body read (batch 021) |
| `0x70003aae44` | `0x48` | 1 | allocates `0x37850`-byte object, sets vtable `+0xb98`, calls `f_70003ab228` | body read (batch 021) |
| `0x70003ab058` | `0x30` | 0 | destructor: sets vtable, calls `f_70003ab788` then frees | body read (batch 021) |
| `0x70003ab204` | `0x24` | 0 | destructor: calls `f_70003ab0f4` then frees | body read (batch 021) |
| `0x70003ab788` | `0x354` | 3 | destructor clearing vtable, freeing and calling `f_70003aeef8` | body read (batch 021) |
| `0x70003abadc` | `0x24` | 0 | deleting destructor: calls `f_70003ab788` then frees | body read (batch 021) |
| `0x70003abb00` | `0x10a0` | 1 | large init: memset then builds sub-objects via `f_70003b12a8` | body read (batch 021) |
| `0x70003ad170` | `0x1d0` | 1 | memset clear then releases handles through `f_70005e69d0` | body read (batch 021) |
| `0x70003ad340` | `0x3bc` | 2 | copies and rebuilds a descriptor list calling `f_70003ad6fc` | body read (batch 021) |
| `0x70003aeefc` | `0x13c` | 2 | copies descriptor, calls `f_700135fec0` and `f_700136f790` | body read (batch 021) |
| `0x70003af038` | `0x44` | 2 | memset `0x1000` bytes at `+0x50` and zero the header | body read (batch 021) |
| `0x70003af080` | `0x120` | 2 | clears `0x1000` bytes then rebuilds via `f_70003af1a0` | body read (batch 021) |
| `0x70003af4d0` | `0x580` | 1 | large builder with memset that returns 1 | body read (batch 021) |
| `0x70003afc30` | `0x214` | 2 | copies descriptors and calls `f_70003afe44` | body read (batch 021) |
| `0x70003b09e0` | `0x150` | 2 | computes an angle with acosf from a normalised dot product | body read (batch 021) |
| `0x70003b12a8` | `0x80` | 2 | tests `+0x8`==`0x17` then memcpy and virtual tail dispatch | body read (batch 021) |
| `0x70003bac38` | `0x134` | 1 | queries three getters, builds an object, then frees it | body read (batch 021) |
| `0x70003bad6c` | 0x4 | 0 | deleting destructor slot 1 of vtable `0x700217bde0`: tail-calls operator delete | body read (batch main-004) |
| `0x70003bf600` | `0x500` | 2 | 1280B formatter that bails on the `f_70000a7f40`/`f_70000a86a0` guards, then builds the `/135+` text | body read (batch main-005) |

</details>
<details>
<summary><code>0x70003c0000</code> to <code>0x70003fffff</code> · 208 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| `0x70003c07d0` | `0x20` | 1 | clears the `0x104`-stride entry at `+0x1f4` via memset | body read (batch 021) |
| `0x70003c07f0` | `0xe0` | 1 | walks a `0x5cf8`-byte STAD block at `x0+0x4`, then tail-calls memset to clear it | body read (batch main-005) |
| `0x70003c08d0` | `0x50` | 1 | memset `0x320` bytes at `+0x5d88` then a big rebuild | body read (batch 021) |
| `0x70003c0920` | `0xa5c` | 2 | sprintf-builds `STAD_` names with the `.bin` suffix inside the `RTTS_AHD` folder and loads them | body read (batch main-005) |
| `0x70003c137c` | `0x48` | 3 | memset `0x5cf8` bytes at `+0x4` then calls `f_70003c0920` | body read (batch 021) |
| `0x70003c28c0` | `0x112c` | 1 | per-record setup with memset over the `0xd48`-stride array | body read (batch 021) |
| `0x70003c3bb0` | `0x2d0` | 0 | range-tests `x0` against `0x11d` and `0x11e`..`0x13e` and handles the batter-increment message | body read (batch main-005) |
| `0x70003c42a0` | `0x878` | 0 | handles events `0x21a` and `0x20e`, filling a payload with `plate_appearance_id`, `pitcher_id` and... | body read (batch main-005) |
| `0x70003c4cb0` | `0x770` | 0 | per-frame update dispatch: calls `f_70002e2348`, then the fatigue-slider helper `f_70003c5680` | body read (batch main-005) |
| `0x70003c5680` | `0x380` | 1 | logs the fatigue slider value with the fatigue message and calls `f_70003c5a00` | body read (batch main-005) |
| `0x70003c5a00` | `0xec` | 1 | tests the `+0x72` flag bits (mask `0xe0`) and reports the long-relief fatigue warning | body read (batch main-005) |
| `0x70003c5f3c` | `0x48` | 1 | lazily allocates and constructs the object at `+0xdb0` | body read (batch 021) |
| `0x70003c5f84` | `0x3c` | 1 | destroys and frees the object at `+0xdb0` | body read (batch 021) |
| `0x70003c63e0` | `0x100` | 1 | warns that the stream is not enabled for incoming stream; Canceling transition. before the `+0x20`... | body read (batch main-005) |
| `0x70003c65e8` | `0x38` | 0 | releases the buffer at `+0x8` through `f_70005b30e0` | body read (batch 021) |
| `0x70003c9600` | `0xb80` | 1 | large routine: memcpy plus atan2f angle computation | body read (batch 021) |
| `0x70003cba30` | `0x13c` | 0 | fills the constant block at `+0x410` (1.0f pairs) and stores the `Speed And Look` table pointer at... | body read (batch main-005) |
| `0x70003cc110` | `0xfc` | 1 | unpacks a blend-graph buffer, printing the `BlendGraphDb`::Unpack complaint when the header is wrong | body read (batch main-005) |
| `0x70003ce038` | `0x1fc` | 1 | tests bits 13 and 14 of the flag word at `+0x8` and prints the BAD ANIM programmer complaint | body read (batch main-005) |
| `0x70003d0838` | `0x80` | 1 | constructs music object, naming it via `f_70003e2400` and `f_70003d4110` | body read (batch 022) |
| `0x70003d08c8` | `0x5c` | 5 | lazily creates the `Music` object at `+0xee0` and stores it there | body read (batch main-005) |
| `0x70003d09b4` | `0x398` | 0 | loads the `MUSIC` audio bank: copies the name, calls `f_70003e1d00` then the `MUSIC` marker loader | body read (batch main-005) |
| `0x70003d0d60` | `0x1d4` | 1 | opens and registers the `MUSIC` bank files (marker, table, control, stream) and sets the `+0x319` m... | body read (batch main-005) |
| `0x70003d0f34` | `0xb0` | 0 | manual stop path moving fade state to `WAITIN` | body read (batch 022) |
| `0x70003d0fe4` | `0x47c` | 0 | stops pending manual sounds in a loop until none | body read (batch 022) |
| `0x70003d15a4` | `0x40` | 0 | registers the `MLBAudio_FE` channel together with the `SL_EXIT_STOP_ALL` request name | body read (batch main-005) |
| `0x70003d180c` | `0x168` | 0 | opens Audio bank by name and sets state 3 | body read (batch 022) |
| `0x70003d1974` | `0x174` | 0 | stops sound when request byte `+0x1` set and state 3 | body read (batch 022) |
| `0x70003d1c48` | `0x1f4` | 0 | handles fade request value 2 by moving to `WAITIN` | body read (batch 022) |
| `0x70003d1eec` | `0x38` | 0 | handles request `0xaf` on the `MLBAudio_FE No Music` channel, calling `SCREAM` `f_7001aa2790` | body read (batch main-005) |
| `0x70003d1f24` | `0x130` | 0 | handles command `0x298` with flag 1 by issuing stop | body read (batch 022) |
| `0x70003d263c` | `0xf8` | 1 | builds the bank name with sprintf from the `Jukebox_%02d` pattern and hands it to `f_70003eb834` | body read (batch main-005) |
| `0x70003d2ca4` | `0x640` | 6 | starts PA or jukebox music: reads the `PA Music Boost` setting and requests the bank from `SCREAM` | body read (batch main-005) |
| `0x70003d3370` | `0x30` | 2 | resets the `MLBAudio_FE` channel: clears the `+0x17` byte and the `+0x24` float, then `f_70003e97f4` | body read (batch main-005) |
| `0x70003d33e0` | `0xb4` | 7 | clamps index `x1` to 1 and issues stop | body read (batch 022) |
| `0x70003d34b0` | `0x2ec` | 0 | copies `0x840` bytes of PA music state with memcpy and re-issues the manual stop request | body read (batch main-005) |
| `0x70003d3800` | `0x3e8` | 1 | parses a `SCRIPT` string to start a jukebox song | body read (batch 022) |
| `0x70003d3bf8` | `0x1c` | 0 | constructor: stores the `AuditionEditTaskClass` vtable pointer at `+0x28` and a word at `+0x30`, retu... | body read (batch main-005) |
| `0x70003d4110` | `0x28` | 16 | constructor: sets the vtable at `+0x0`, zeroes `+0x8`..`+0x20` and points `+0x28` at the default name | body read (batch main-005) |
| `0x70003d4170` | `0xc8` | 1 | fills the jukebox metadata string fields at `+0x0`..`+0xb8` with `SONG_NAME`/`ARTIST_NAME`/... | body read (batch main-005) |
| `0x70003d45b0` | `0x3b0` | 4 | picks the next jukebox song from the `Music Genre` and `Jukebox Song` entries and starts it via f... | body read (batch main-005) |
| `0x70003d4a1c` | `0x88` | 1 | converts a float duration into hours/minutes/seconds and sprintf-formats it as a timecode | body read (batch main-005) |
| `0x70003d4aa4` | `0xc0` | 1 | parses a `%d:%02d.%02d` time string with sscanf after copying at most `0xff` bytes | body read (batch main-005) |
| `0x70003d66b0` | `0x90` | 1 | walks the list at `+0x364`, emitting the refreshing-thread-value diagnostic per entry | body read (batch main-005) |
| `0x70003dd348` | `0x98` | 0 | formats a SKAT diagnostic with vsprintf and forwards the text to `f_7000574c40` | body read (batch main-005) |
| `0x70003dd3e0` | `0x34` | 0 | prints the `ASSERTION` `FAILURE` text through vtable `+0x68`, then halts in an infinite loop | body read (batch main-005) |
| `0x70003ddaf0` | `0x1c4` | 1 | interleave-group handler: logs the -il option hint on overflow and tail-calls `f_70003d559c` | body read (batch main-005) |
| `0x70003ddcb4` | `0x128` | 50 | issues the stop request for stream `x1`, logging the manual-stop transition | body read (batch main-005) |
| `0x70003de940` | `0xd0` | 0 | releases a stream after querying the `+0x4e8` object, logging the continuing release | body read (batch main-005) |
| `0x70003dea10` | `0xa4` | 0 | marks the sound finished: clears `+0x4c0` and stores the result code in `+0x4c4` | body read (batch main-005) |
| `0x70003dead0` | `0x744` | 2 | builds a `%s%d.%s` marker name and starts the SKAT sound through `f_70003e0960` | body read (batch main-005) |
| `0x70003df214` | `0x170` | 0 | reports running out of stream handles and dispatches through the `+0x4e8` object slot `+0x60` | body read (batch main-005) |
| `0x70003df384` | `0x110` | 0 | handles a failed queued-stream start, logging that 989snd failed to start the queued stream | body read (batch main-005) |
| `0x70003df4b8` | `0x14c` | 48 | starts a manual fade: logs the move to the waiting state and calls `SCREAM` `f_7001aa3ba0` | body read (batch main-005) |
| `0x70003df650` | `0x4ec` | 1 | loads the smrk marker resource, then voices via `f_70003d556c` | body read (batch 022) |
| `0x70003dfb3c` | `0xd0` | 1 | loads the `smrk` marker set: uses the object at `+0x6c8` and registers the chunk handler | body read (batch main-005) |
| `0x70003dfc84` | `0x7c` | 1 | verifies SM magic bytes and stores record at `+0x440` | body read (batch 022) |
| `0x70003e0960` | `0xf50` | 1 | loads a SKAT sound by group name into a `0x400`-byte buffer through the `SCREAM` calls | body read (batch main-005) |
| `0x70003e1b10` | `0x38` | 0 | finalizes the mutex at `+0x8` when the `+0x0` flag is set | body read (batch 023) |
| `0x70003e1b48` | `0x38` | 1 | finalizes the mutex at `+0x8` then calls `f_70003d3d70` | body read (batch 023) |
| `0x70003e1b80` | `0x68` | 1 | initialises the `SKAT` object: creates a mutex and calls `f_70003d3d50` | body read (batch main-005) |
| `0x70003e1bf0` | `0x14` | 4 | locks the mutex at `+0x8` when the `+0x0` flag is set | body read (batch 023) |
| `0x70003e1c04` | `0x14` | 4 | unlocks the mutex at `+0x8` when the `+0x0` flag is set | body read (batch 023) |
| `0x70003e1c90` | `0x70` | 2 | clears `+0x4c0`/`+0x4e0`/`+0x4f0` then strcpy's `x1` into `+0x4e0` | body read (batch 023) |
| `0x70003e1d00` | `0x34` | 4 | copies `x1` into `+0x4e0` via strcpy and zeroes `+0x508` | body read (batch 023) |
| `0x70003e1db8` | `0x1c` | 0 | issues the `SKAT_MLB` event via `f_70003d3d50` with size `0x80` and the id read from `+0x510` | body read (batch main-005) |
| `0x70003e1e5c` | `0x24` | 0 | forwards the assertion message (`x1` biased by `0x74a`) to vtable slot `+0x68` | body read (batch main-005) |
| `0x70003e1e80` | `0x74` | 0 | vtable slot 13: formats a log line with vsprintf | body read (batch 023) |
| `0x70003e1ff0` | `0x284` | 18 | allocates from the `Audio Marker Pool` and loads the marker file for the requesting subsystem | body read (batch main-005) |
| `0x70003e22e0` | `0x84` | 0 | vtable slot 7: formats a log line with vsprintf | body read (batch 023) |
| `0x70003e2364` | `0x74` | 1 | vtable slot 6: formats a log line with vsprintf | body read (batch 023) |
| `0x70003e23dc` | `0x24` | 0 | vtable slot 1 destructor: calls `f_70003d4e8c` then frees this | body read (batch 023) |
| `0x70003e2400` | `0x64` | 1 | lazily creates and caches the `SKAT_Music` object at `+0xdd0` | body read (batch main-005) |
| `0x70003e2620` | `0xc8` | 1 | looks up the script entry at `+0x440` by index and compares its text with strncasecmp | body read (batch main-005) |
| `0x70003e2800` | `0x490` | 1 | validates the event id (logging `Bad event sent`) and sets up the `AUDIO_MEM_MAPS/MemMap_NSW` memmap | body read (batch main-005) |
| `0x70003e2c90` | `0x800` | 4 | writes the audio memory map to the `AUDIO_MEM_MAPS` folder with a `_GAME_%d.txt` suffix | body read (batch main-005) |
| `0x70003e35f0` | `0xb0` | 2 | formats an assertion message into a stack buffer with vsnprintf | body read (batch 023) |
| `0x70003e36a0` | `0xe4` | 0 | formats the assertion-fired message with vsnprintf and reports it via `f_7000574c40` | body read (batch main-005) |
| `0x70003e3784` | `0x118` | 2 | sets up the `Master` and `Master Ambi` mix buses and the `MLBAudio_Mono` channel via `SCREAM` | body read (batch main-005) |
| `0x70003e389c` | `0x24c` | 1 | Bink video audio setup: clears four `0xa0`-stride slots of the `+0x570` object and allocates `0x80`-byt... | body read (batch main-005) |
| `0x70003e3ae8` | `0x23c` | 1 | `SCREAM` audio init: opens `SCREAMINIT`.INI and the `MLBAUDIO` bus, DML and GMX descriptor files | body read (batch main-005) |
| `0x70003e3d24` | `0x16c` | 1 | sets up the `SCREAM` stream set: fills a (0u, `0x34`) argument block and calls `f_70003e402c` with th... | body read (batch main-006) |
| `0x70003e3e90` | `0x19c` | 0 | when `x6` equals 1, memcpy's the block and calls `f_7001b2d150` | body read (batch 023) |
| `0x70003e402c` | `0x334` | 9 | builds the NSW sound bank path behind a `__cxa_guard` once-init | body read (batch 023) |
| `0x70003e4360` | `0x140` | 0 | registers the "`MyScreamAlloc`" allocator: indexes the byte table at `+0x787` and tails `f_70003d3d5`... | body read (batch main-006) |
| `0x70003e44b0` | `0x80` | 0 | switches on `x2` values 6/`0x11`/`0x12` calling `SCREAM` ambience helpers | body read (batch 023) |
| `0x70003e4534` | `0x16c` | 1 | maps the speaker-mode index at `LD32[+0x10]` of the `+0x7d8` object to names such as "... | body read (batch main-006) |
| `0x70003e46a0` | `0x120` | 0 | builds a NSW-prefixed path in a `0x400` buffer with memset/strncmp/strcpy/strcat under a `__cxa_guard` | body read (batch main-006) |
| `0x70003e4b60` | `0x1d0` | 0 | second NSW path builder: memset `0x400`, strncmp, strcpy, strcat, then calls `f_7001b42670` on the re... | body read (batch main-006) |
| `0x70003e4d50` | `0x10` | 0 | tail-calls the `AsyncOp` executor tick `f_7001b426d0` | body read (batch 023) |
| `0x70003e4dac` | `0xc4` | 1 | resets the `SCREAM` voice block at `+0xbf0` via `f_7001aa21b0` | body read (batch 023) |
| `0x70003e4e70` | `0x178` | 5 | matches an NSW-prefixed name with strncmp(`x1+0x813`, 3) then builds the cached path with strncpy/s... | body read (batch main-006) |
| `0x70003e50dc` | `0x20` | 1 | if the field at `+0xb9c` equals 4, tail-calls `f_7001aa2350` | body read (batch 023) |
| `0x70003e56bc` | `0x5c` | 8 | starts a manual fade on the cue at `+0x18` | body read (batch 023) |
| `0x70003e5718` | `0x48` | 1 | issues a manual stop on the cue at `+0x18` | body read (batch 023) |
| `0x70003e57d0` | `0x64` | 3 | lazily creates the "`SKAT_PXP`" helper at this`+0x230`: if the pointer is null, calls `f_70003e5834`... | body read (batch main-006) |
| `0x70003e5894` | `0x298` | 0 | vtable slot 24: strncmp's 8 bytes of script text, tags "`Jon:`" / "`Chris:`" / "`RoFlo:`" lines a... | body read (batch main-006) |
| `0x70003e5c94` | `0x38` | 0 | frees the `+0x8` pointer and clears the pair at `+0x0` | body read (batch 023) |
| `0x70003e5ccc` | `0x18` | 0 | frees the list head at `+0x0` and unlinks it | body read (batch 023) |
| `0x70003e5ce4` | `0x18` | 1 | registers the "`SoundMan`" audio object: `x1` = 1, `x4` = `0x80`, tail-calls `f_70003d3d50` | body read (batch main-006) |
| `0x70003e5d00` | `0x4c0` | 2 | loads the umpire parameter set ("`SKAT_Umpire_Distance`") and installs "`ExternalScreamHandler`"... | body read (batch main-006) |
| `0x70003e64f8` | `0x748` | 1 | computes per-bus levels for "`PitchCom`", "`Crowd`", "`Fan Yells`", "`PA Music`", "`PA SFX`" and... | body read (batch main-006) |
| `0x70003e6c40` | `0x1c4` | 0 | walks the fade-handler list for "`Loading Screen Fade Out`" and "... | body read (batch main-006) |
| `0x70003e6f34` | `0x5c` | 0 | fade-handler state machine on `LD32[x1]`, values 1 and 2 | body read (batch 023) |
| `0x70003e6fac` | `0xb4` | 0 | tests `LD32[+0x8c0]` and `LD32[+0x8d0]`, then plays the "`TUTORIAL_DUMMY`" / "`BINK_INTRO_DUMMY`" eve... | body read (batch main-006) |
| `0x70003e70fc` | `0x294` | 0 | switches on the event id at `x1` (`0x2f`..`0x41`) and plays cues such as "`MUS_RTTS_Awards`" or "... | body read (batch main-006) |
| `0x70003e76c0` | `0xd3c` | 4 | loads the front-end sound banks ("`FE_InitSettings`", "`GAMEFX_FE`.BNK", "Crowd_Major_League_Stad... | body read (batch main-006) |
| `0x70003e8414` | `0x10c` | 1 | sprintf's "`../CROSS/Stadiums/Audio/%s/AudioEmitter.bin`" from the stadium id at `+0x7b8` and regis... | body read (batch main-006) |
| `0x70003e8520` | `0x1b0` | 1 | builds "`Jukebox_%02d`" / bank names from a signed song index into the "`Mobile Song Buffer`" via... | body read (batch main-006) |
| `0x70003e8974` | `0x41c` | 4 | pushes game state ("`Rain Intensity`", "`Attendance`", "`Hit_Height`", "`Jet Progress`") into the... | body read (batch main-006) |
| `0x70003e91a4` | `0x130` | 1 | enters the Sound Effects group and tail-calls `f_7000000f10` | body read (batch 023) |
| `0x70003e92d4` | `0x20` | 16 | logs the "Uninitialized SKAT parameter" warning: passes the format at `+0xac5` and (eventID, parame... | body read (batch main-006) |
| `0x70003e94a0` | `0x354` | 2 | drains the audio: `SCREAM` calls plus usleep | body read (batch 023) |
| `0x70003e97f4` | `0x78` | 14 | returns a `SCREAM` voice handle, else 0 | body read (batch 023) |
| `0x70003e986c` | `0x54` | 1 | starts the 0.5-second fade handler with id `0x29a` | body read (batch 023) |
| `0x70003e9ba0` | `0x310` | 1 | builds a movie path string with strlen, new, memcpy, memchr | body read (batch 023) |
| `0x70003ea07c` | `0x54` | 1 | loads the "`UTILITY`.bnk" record: checks `LD32[+0x9c]` against 4, then fills `+0x84`/`+0x10`/`+0x8` and t... | body read (batch main-006) |
| `0x70003ea398` | `0x188` | 2 | computes emitter angles with acosf and atan2f | body read (batch 023) |
| `0x70003ea66c` | `0x220` | 1 | formats the "`AudioUnlockables`" file name with snprintf, then calls `f_70003ea88c` and `f_70003eabac` | body read (batch main-006) |
| `0x70003ea88c` | `0x320` | 2 | loads "`AudioUnlockables`": zeroes four `0x100` stack buffers, snprintf's the name and parses once... | body read (batch main-006) |
| `0x70003eabac` | `0x38c` | 2 | saves "`AudioUnlockables`": gates on `f_70005398c0`'s result, snprintf's the name and writes the re... | body read (batch main-006) |
| `0x70003eb024` | `0x24` | 0 | vtable slot 1 destructor: `f_70003eb020` then frees this | body read (batch 023) |
| `0x70003eb048` | `0x2c` | 2 | copies a 16-byte sound name into `+0x28` via strncpy | body read (batch 023) |
| `0x70003eb158` | `0xa8` | 0 | vtable slot 2: clears `0x258` bytes and frees the `+0x40` handle | body read (batch 023) |
| `0x70003eb200` | `0xd4` | 18 | checks slot `x0` at most 0xe then starts a `SCREAM` sound | body read (batch 023) |
| `0x70003eb2d4` | `0xd0` | 7 | same slot check at most 0xe, starts a `SCREAM` sound of `0xa0` | body read (batch 023) |
| `0x70003eb3a4` | `0xcc` | 1 | same slot check at most 0xe, starts a `SCREAM` sound of `0xa0` | body read (batch 023) |
| `0x70003eb470` | `0xec` | 5 | same slot check at most 0xe, starts a `SCREAM` sound | body read (batch 023) |
| `0x70003eb55c` | `0xe0` | 6 | same slot check at most 0xe, starts a `SCREAM` sound | body read (batch 023) |
| `0x70003eb63c` | `0xfc` | 1 | same slot check at most 0xe, starts a `SCREAM` sound | body read (batch 023) |
| `0x70003eb738` | `0xe0` | 1 | slot check at most 0xe then tails `f_7001aa2cd0` and `f_7001aa2c30` | body read (batch 023) |
| `0x70003eb9a4` | `0x6c` | 1 | validates size at most `0x200` then memcpy's and tail-calls `f_70003eba10` | body read (batch 023) |
| `0x70003eba10` | `0x5b0` | 2 | large crowd update: `SCREAM` call plus `f_70003eb818` and `f_70018c16b0` | body read (batch 023) |
| `0x70003ec564` | `0x51c` | 2 | vtable slot 5: large crowd-audio update with `SCREAM` calls | body read (batch 023) |
| `0x70003ece90` | `0x48` | 1 | allocates the "`UmpireBaseAudio`" object (`0x5b0` bytes) with `f_70003d3d50` and initialises it via f... | body read (batch main-006) |
| `0x70003ed074` | `0x30` | 0 | issues a manual stop on the sub-object at `+0x58` | body read (batch 023) |
| `0x70003ed0a4` | `0x80` | 0 | builds a small arg block from `LD8[x1+0x1]` and issues the "`Safe`" request whose text sits at `+0x349` | body read (batch main-006) |
| `0x70003ed124` | `0xc8` | 0 | switches on the result code (`x1`-4, 0..5) and dispatches to the "`Strikeout`" / "`Walk`" / "... | body read (batch main-006) |
| `0x70003ed380` | `0xa4` | 0 | vtable slot 8: loads the umpire marker set ("`UMPIRE`.MRK", .TBL, .CTL, .SKX) through the marker... | body read (batch main-006) |
| `0x70003ed500` | `0x24` | 0 | vtable slot 1 destructor: `f_70003d4e8c` then frees this | body read (batch 023) |
| `0x70003ed5a0` | `0x48` | 1 | allocates the "`PA_Announcer`" object (`0x558` bytes) with `f_70003d3d50` and initialises it via f_70... | body read (batch main-006) |
| `0x70003ed690` | `0x118` | 0 | loads the `PA_ADRI`.MRK marker file and stores the flag at `+0x538` | body read (batch 023) |
| `0x70003ed7a8` | `0x268` | 1 | loads the PA voice banks ("`PA_BEN`.MRK" through "`PA_ADRI`.MRK") unless `f_70000a7fa0` reports the... | body read (batch main-006) |
| `0x70003ee2ec` | `0x34` | 0 | fades the sub-object at `+0x8` to 1.0 via `f_70003df4b8` | body read (batch 023) |
| `0x70003ee550` | `0x48` | 0 | stops the cue at `+0x8` when the `+0x538` flag is set | body read (batch 023) |
| `0x70003ee67c` | `0x18` | 1 | issues a manual stop when the `+0x538` flag is set | body read (batch 023) |
| `0x70003ee694` | `0x34` | 9 | restarts the fade to 1.0 on the cue at `+0x8` | body read (batch 023) |
| `0x70003eea70` | `0x224` | 2 | "`ReloadSaveData`": reopens "`PA_SAVE.BIN`" and reparses the PA save under a `__cxa_guard` | body read (batch main-006) |
| `0x70003eec94` | `0x120` | 6 | saves the "`paSave`" records to "`PA_SAVE.BIN`": opens with `f_70003d5a00` and writes through f_700... | body read (batch main-006) |
| `0x70003eee74` | `0x24` | 0 | vtable slot 1 destructor: `f_70003d4e8c` then frees this | body read (batch 023) |
| `0x70003eef1c` | `0x24` | 0 | vtable slot 1 destructor: `f_70003d4e8c` then frees this | body read (batch 023) |
| `0x70003ef1a0` | `0x24` | 0 | vtable slot 1 destructor: `f_70003d4e8c` then frees this | body read (batch 023) |
| `0x70003ef7a8` | `0x84` | 0 | destructor: clears the `+0x770` block then frees this | body read (batch 023) |
| `0x70003ef910` | `0x24` | 0 | vtable slot 1 destructor: `f_70003d4e8c` then frees this | body read (batch 023) |
| `0x70003ef934` | `0x64` | 1 | lazily creates the "`SKAT_PGPXPPG`" parameter object at this`+0x270` via `f_70003ef9d0` | body read (batch main-006) |
| `0x70003efa1c` | `0x230` | 0 | vtable slot 24: strncmp's 8 bytes of script prefix, handles "`NoPrefix`" / "`Coach:`" and builds... | body read (batch main-006) |
| `0x70003efd0c` | `0xbc` | 2 | reallocates the buffer held at `+0x40` with new[] and free | body read (batch 023) |
| `0x70003efdf0` | `0x390` | 8 | large camera build: allocates arrays and resolves entries via `f_70003f1ad8` | body read (batch 023) |
| `0x70003f0180` | `0x80c` | 2 | camera/dissolve step: logs the "`ALERT: Context at (%3.3f,%3.3f,%3.3f) is %s (%u)`" case and driv... | body read (batch main-006) |
| `0x70003f09c0` | `0x1e0` | 1 | camera context update reaching the `f_70003f0180` `ALERT` diagnostic | body read (batch 023) |
| `0x70003f1428` | `0x48` | 1 | allocates and constructs a `CameraCore` at `+0x278` | body read (batch 023) |
| `0x70003f1470` | `0xc4` | 1 | builds the camera system: installs the `+0xaa0` vtable and loads "`CameraCore`" / "$(`PLATFORM`)/CAME... | body read (batch main-006) |
| `0x70003f15b0` | `0x24` | 0 | destructor: `f_70003f1534` then frees this | body read (batch 023) |
| `0x70003f1650` | `0x68` | 2 | builds a `CAMERAS`/`%s`.CAM path via strncpy and `f_70003f2310` | body read (batch 023) |
| `0x70003f18f0` | `0x1e8` | 1 | reallocates an array with operator new[] and free, copies entries | body read (batch 023) |
| `0x70003f1bb0` | `0x390` | 1 | camera search: logs "`Warning! Could NOT find a qualified Camera`" when no candidate matches and... | body read (batch main-006) |
| `0x70003f1f40` | `0x1cc` | 2 | divides `x1` by the stride at `x0` and reallocates with new[] | body read (batch 023) |
| `0x70003f212c` | `0x74` | 1 | frees the buffer at `+0x30` when the `+0x2c` count is nonzero | body read (batch 023) |
| `0x70003f21a0` | `0xdc` | 2 | frees the header-adjusted array at `+0x38` and clears it | body read (batch 023) |
| `0x70003f227c` | `0x94` | 1 | reallocates the buffer owned by `+0x8` with new[] and free | body read (batch 023) |
| `0x70003f2310` | `0xa50` | 2 | loads a camera set: sprintf's "`$(PLATFORM)/CAMERAS/%s.CAM`" and the .PLB variant, allocating wit... | body read (batch main-006) |
| `0x70003f2de0` | `0x138` | 1 | memsets a record then runs the playlist setup helpers | body read (batch 023) |
| `0x70003f2fb8` | `0x118` | 1 | creates the "`Game Camera`": operator new(`0x7c0`), `f_70003f3900` on `+0x8`, and a `+0xac8` blob | body read (batch main-006) |
| `0x70003f3580` | `0x24` | 0 | destructor: calls `f_700119dc40` then frees this | body read (batch 024) |
| `0x70003f38dc` | `0x24` | 0 | destructor: calls `f_70003f3890` then frees this | body read (batch 024) |
| `0x70003f3fe8` | `0x454` | 6 | "`SetView`": applies a camera `view`, writing `+0xa40`/`+0xa4c` and the "`view`" field through f_7000... | body read (batch main-006) |
| `0x70003f443c` | `0x318` | 1 | "`SetDelta`": stores the incoming "`transition`" at `+0xa28` and sets the delta fields via `f_70003f`... | body read (batch main-006) |
| `0x70003f4c60` | `0x68` | 2 | frees buffer at `+0x40` when flag `+0x38` is set | body read (batch 024) |
| `0x70003f4e04` | `0x344` | 3 | playlist fallback for a batter mismatch: logs "... | body read (batch main-006) |
| `0x70003f5ad8` | `0xe0` | 0 | vtable slot 4: computes sinf curve into `+0x10`/`+0x14` | body read (batch 024) |
| `0x70003f5be0` | `0xe4` | 0 | vtable slot 4: sinf and pow curve, writes `+0x24` | body read (batch 024) |
| `0x70003f5da4` | `0x15c` | 0 | vtable slot 4: sinf/powf curve from `+0x18`, frees temporaries | body read (batch 024) |
| `0x70003f622c` | `0x24` | 0 | destructor: calls `f_70003f6228` then frees this | body read (batch 024) |
| `0x70003f6790` | `0x24` | 0 | destructor: calls `f_70003f674c` then frees this | body read (batch 024) |
| `0x70003f6ab4` | `0x2c` | 0 | destructor: calls `f_70003f6ab0` then frees this | body read (batch 024) |
| `0x70003f71cc` | `0x24` | 0 | destructor: calls `f_70003f7170` then frees this | body read (batch 024) |
| `0x70003f7bcc` | `0x60` | 5 | wraps angle into range using fmodf | body read (batch 024) |
| `0x70003f7c2c` | `0x70` | 1 | wraps with fmodf then scales by 0.0173 | body read (batch 024) |
| `0x70003f7c9c` | `0x70` | 10 | wraps with fmodf and scales by 57.25 | body read (batch 024) |
| `0x70003f7d28` | `0x1e8` | 17 | computes heading from `+0x0`/`+0x8` using atan2f | body read (batch 024) |
| `0x70003f7f10` | `0x194` | 22 | evaluates spline angle via fmodf, cosf and sinf | body read (batch 024) |
| `0x70003f80e0` | `0x24` | 0 | vtable destructor: calls `f_70003f80dc` then frees this | body read (batch 024) |
| `0x70003f8644` | `0x24` | 0 | vtable destructor: calls `f_70003f8640` then frees this | body read (batch 024) |
| `0x70003f9738` | `0x24` | 0 | vtable destructor: calls `f_70003f9734` then frees this | body read (batch 024) |
| `0x70003f9a98` | `0x24` | 0 | vtable destructor: calls `f_70003f9a94` then frees this | body read (batch 024) |
| `0x70003f9ff8` | `0x9d0` | 2 | large camera matrix build with sinf/cosf and `f_70003f7c2c` | body read (batch 024) |
| `0x70003fa9c8` | `0x78c` | 1 | large angle solver gated on byte `+0x8`, uses asinf | body read (batch 024) |
| `0x70003fb160` | `0x360` | 2 | builds hash map of Vec3 entries using operator new | body read (batch 024) |
| `0x70003fb4c0` | `0x70` | 0 | walks list at `+0x10`, freeing nodes | body read (batch 024) |
| `0x70003fb530` | `0x380` | 1 | hash table rehash: `__next_prime` then `f_70003fb8b0` | body read (batch 024) |
| `0x70003fb8b0` | `0x260` | 1 | allocates aligned bucket array, throws on misalignment | body read (batch 024) |
| `0x70003fbb10` | `0x380` | 2 | hash table rehash: `__next_prime` then `f_70003fbe90` | body read (batch 024) |
| `0x70003fbe90` | `0x260` | 1 | allocates aligned bucket array, tail `f_70003fc0f0` | body read (batch 024) |
| `0x70003fc44c` | `0x64` | 2 | loads `DraftModifiers`.xml, sets ids `0x13` at `+0xc40`/`+0xc48` | body read (batch 024) |
| `0x70003fc4b0` | `0x520` | 1 | loads `frontend//rtts//DraftModifiers.xml` into the `RTTS` draft-modifier data | body read (batch main-007) |
| `0x70003fc9d0` | `0xae0` | 1 | memsets `0x1600` bytes then loads RTTS data | body read (batch 024) |
| `0x70003fd558` | `0x290` | 1 | validates player position, reports via `f_70006ac344` | body read (batch 024) |
| `0x70003fd900` | `0xdc` | 1 | reads player slot `+0x38`, validates, error via `f_70006ac344` | body read (batch 024) |

</details>
<details>
<summary><code>0x7000400000</code> to <code>0x700043ffff</code> · 62 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| `0x7000401450` | `0x1e68` | 1 | loads `frontend//rtts//AmateurRewards.xml` and logs the HSC and CWS tokens won | body read (batch main-007) |
| `0x700040353c` | `0xc4` | 1 | clears `0x240` bytes, formats game time and teams, calls `f_70004046f0` | body read (batch 025-a) |
| `0x7000403600` | `0x10f0` | 2 | loads `frontend//rtts//AmateurSchedules.xml` with its `Highschool`, `College` and `Combine` stages | body read (batch main-007) |
| `0x70004048d4` | `0x7c` | 1 | fills match header then calls `f_7000404ca0` and `f_700075aaac` | body read (batch 025-a) |
| `0x700040876c` | `0x94` | 2 | loads `Colleges.xml` via `f_7000408800` and clears college fields | body read (batch 025-a) |
| `0x7000408800` | `0x21d4` | 1 | loads `frontend//rtts//Colleges.xml` and closes by writing 0 through the pointer at `+0xcc8` | body read (batch main-007) |
| `0x700040aae4` | `0x1a4` | 1 | validates highschool team id, warns via `f_700040cd68` | body read (batch 025-a) |
| `0x700040b190` | `0xba0` | 2 | highschool record builder, warns then tail-calls `f_7000408754` | body read (batch 025-a) |
| `0x700040c920` | `0x3e8` | 2 | reads the `ballplayer_type`, `pitching_duty` and `position_player_duty` fields for `CBPOnboarding` | body read (batch main-007) |
| `0x700040cd68` | `0x3c` | 2 | maps a highschool team index (`x0-0x83`, below 4) through a table and returns 5 | body read (batch main-007) |
| `0x700040cf30` | `0x410` | 2 | logs name, playstyle, tokens via `f_700040d340`, tail `f_700040be08` | body read (batch 025-a) |
| `0x700040d340` | `0xd10` | 1 | loads `frontend//rtts//AttributeCategories.xml`, logging name, playstyle and showTokens per entry | body read (batch main-007) |
| `0x700040e050` | `0xec0` | 1 | loads `frontend//rtts//CategoryPresets.xml`, logging name and playstyle per entry | body read (batch main-007) |
| `0x70004102c0` | `0x628` | 5 | creates player options via `f_70004121a0` then `f_7000412680` | body read (batch 025-b) |
| `0x7000410950` | `0xdb4` | 3 | reads and updates the RTTS draft save fields (`user_selected_team`, `draft_grade`, `draft_round`,... | body read (batch main-007) |
| `0x70004121a0` | `0x484` | 2 | builds the "`createplayeroptions`" request string from "$(PLATFORM)" with snprintf and operator n... | body read (batch main-007) |
| `0x7000412800` | `0xac` | 1 | compares list at `+0x730` against `INV_ANON`, calls `f_7000d254e0` | body read (batch 025-b) |
| `0x70004128ac` | `0x44` | 2 | logs item boost via `f_70004128f0` then calls `f_7000412800` | body read (batch 025-b) |
| `0x70004128f0` | `0xe6c` | 1 | loads `frontend//rtts//EquipmentDescriptions.xml`, logging itemID, percentBoost and attributesAff... | body read (batch main-007) |
| `0x70004137f4` | `0x50` | 2 | loads `Perks.xml` and clears the perk table with memset | body read (batch 025-b) |
| `0x7000413870` | `0x1fc` | 1 | loads `frontend//rtts//Perks.xml`, allocating through the net-heap pool path | body read (batch main-007) |
| `0x7000414480` | `0x100` | 5 | index at most `0x3a`, calls `f_700045808c` and `f_70004145d0` | body read (batch 025-b) |
| `0x70004145d0` | `0x7e4` | 1 | builds and records an RTTS unlock event carrying `calendar_date` and `unlock_criteria_source_id` | body read (batch main-007) |
| `0x7000414e80` | `0x780` | 1 | records a `PerkActivated` event with `perk_level` and `plate_appearance_id` | body read (batch main-007) |
| `0x7000416a40` | `0x100` | 2 | formats a "`%s: %d%%`" label into a buffer with strncpy after an index check against `0x3a` | body read (batch main-007) |
| `0x7000416b40` | `0x94` | 62 | formats a string into the caller buffer with vsnprintf | body read (batch 025-b) |
| `0x7000416bd4` | `0x12c` | 2 | formats a "`%s %d`" label into a buffer with strncpy, guarded by the same `0x3a` index test | body read (batch main-007) |
| `0x7000417520` | `0x24c8` | 1 | parses `frontend/rtts/Perks.xml` with atoi, atof and strncpy | body read (batch 026) |
| `0x7000419b30` | `0x620` | 2 | loads goal arrays at `+0xd70`..`+0xd88` and calls `Goals.xml` loader | body read (batch 026) |
| `0x700041a290` | `0x384` | 1 | loads `frontend//rtts//Goals.xml` | body read (batch main-007) |
| `0x700041a96c` | `0xc4` | 1 | writes attribute `0xd06` on object`+0x760`, logs failures | body read (batch 026) |
| `0x700041ac20` | `0x74c` | 1 | dispatches one goal by type, warning on inactive goal types and calling the evaluation_duration h... | body read (batch main-007) |
| `0x700041c3a8` | `0x9a8` | 4 | builds a goal evaluation record with `is_success`, `is_cancellation`, `evaluation_duration` and... | body read (batch main-007) |
| `0x700041cefc` | `0x9c` | 2 | fetches evaluation record then calls `f_700041d824` and duration helper | body read (batch 026) |
| `0x700041d504` | `0x58` | 1 | guarded call to duration helper and `f_7000451668` | body read (batch 026) |
| `0x700041df5c` | `0x634` | 2 | main RTTS evaluation pass calling `f_700041dba0`, `f_700041d824`, `f_700041e590` | body read (batch 026) |
| `0x700041e590` | `0x5ec` | 1 | records an `RTTSGoalActivation` event with `evaluation_duration` and `is_user_selected` | body read (batch main-007) |
| `0x700041eb7c` | `0x218` | 1 | adds a goal to the selectable slot list, warning when no slot is free; reads the array at `+0xe48` | body read (batch main-007) |
| `0x7000421870` | `0x1430` | 1 | parses `Goals.xml` goal records with atoi and atof | body read (batch 026) |
| `0x7000422ca0` | `0x9e0` | 1 | parses goals with snprintf, atoi, atof then tail-calls `f_7000419b1c` | body read (batch 026) |
| `0x7000423680` | `0x1108` | 1 | parses `Goals.xml` goal records with atoi and warns on invalid goal id, type, position, stat or dur... | body read (batch main-007) |
| `0x7000424788` | `0x4a8` | 1 | builds the `RTTSEndOfYearSummary` with hof scores, `years_of_service` and `in_game_year` | body read (batch main-007) |
| `0x700042544c` | `0x64` | 2 | memsets buffer from field `+0xf70` then logs criteria via `f_70004254b0` | body read (batch 026) |
| `0x70004254b0` | `0x1830` | 1 | loads `frontend//rtts//GameQuests.xml` with its criteria type, comparison, stat and value columns | body read (batch main-007) |
| `0x700042db60` | `0x200` | 2 | rebuilds `0xf3c`-byte team table at `+0xf98` and logs maxima | body read (batch 026) |
| `0x700042e050` | `0x9f0` | 1 | loads `frontend//rtts//Relationship.xml` and the AA/AAA/MLB relationship coefficients | body read (batch main-007) |
| `0x700042ea40` | `0x10d4` | 1 | loads `frontend//rtts//PassiveRelationships.xml` with its gain and influence rows | body read (batch main-007) |
| `0x7000431d1c` | `0xd0` | 1 | writes attribute when valid else tail-calls error logger `f_700183c0c8` | body read (batch 026) |
| `0x7000433234` | `0x84` | 2 | when flag `+0xe1a` set, runs player removal path and clears it | body read (batch 026) |
| `0x70004332b8` | `0x64` | 2 | when flag `+0xe1b` set, runs `f_7000436d28` removal and clears it | body read (batch 026) |
| `0x7000434098` | `0x430` | 1 | player swap: attribute `0xd06`, `f_7000725020`, error log `f_700073c220` | body read (batch 026) |
| `0x7000436d28` | `0x1dc` | 1 | removes player from team, logging via `f_70007a77a0` on failure | body read (batch 026) |
| `0x7000437560` | `0x40` | 1 | logs "`Initializing RttsPlayerData..`" and prints the `RttsPlayerData` size | body read (batch main-007) |
| `0x7000437610` | `0x80` | 1 | looks up the "`RTTS`" object through the registry accessors and tail-calls `f_7000a86230` | body read (batch main-007) |
| `0x700043b4a0` | `0xf20` | 2 | writes the contract tables (`D_CNTRCT_OFFRS`, `D_CR_CNTRCT`*, `D_PLR_CNTRCT_BAS`, `D_CR_HISTORY`)... | body read (batch main-007) |
| `0x700043c3c0` | `0x970` | 1 | loads `frontend//rtts//MilestoneRewards.xml` and stores the atoi'd count at `+0x4` of the `+0x808` re... | body read (batch main-007) |
| `0x700043cd30` | `0x280` | 1 | records an `RTTSMilestoneCompletion` event with `milestone_id` and `calendar_date` | body read (batch main-007) |
| `0x700043cfb0` | `0x290` | 1 | parses a milestone reward row (requiredCount, tokenReward, hofReward) with atoi | body read (batch main-007) |
| `0x700043d240` | `0x70` | 2 | zeros reward counters then loads `MilestoneRewards`.xml via `f_700043c3c0` | body read (batch 027) |
| `0x700043e518` | `0xfc` | 3 | triggers client mission for non-negative id, calls `f_7000a317ec` | body read (batch 027) |
| `0x700043ec60` | `0x520` | 2 | large attribute apply with no-attribute error log | body read (batch 027) |
| `0x700043fe00` | `0x324` | 3 | clears stat block, loads attributes, logs amounts via `f_7000441c60` | body read (batch 027) |

</details>
<details>
<summary><code>0x7000440000</code> to <code>0x700047ffff</code> · 203 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| `0x70004410c0` | `0xba0` | 4 | records a training event with `training_id`, `milestone_id`, `mini_game_id` and `dynamic_source_id` | body read (batch main-007) |
| `0x7000441c60` | `0x700` | 1 | loads `frontend//rtts//ShowPoints.xml` with amount, attribute and desc per row | body read (batch main-007) |
| `0x7000442360` | `0xbf0` | 1 | loads `frontend//rtts//DefaultAttributes.xml` including pitch attributes and their starting values | body read (batch main-007) |
| `0x7000442f50` | `0xc54` | 1 | loads `frontend//rtts//AttributeCosts.xml` with per-attribute and per-pitch training costs | body read (batch main-007) |
| `0x7000443de8` | `0x130` | 3 | applies dynamic_source_id stat via `f_7000e23ca0` | body read (batch 027) |
| `0x7000443fec` | `0x64` | 1 | awards token progress points through `f_7000444050` hook | body read (batch 027) |
| `0x7000444050` | `0x7b8` | 3 | records an RTTSTokenProgressPointEarned event with `situation_id` and `progress_points_earned` | body read (batch main-007) |
| `0x7000444a50` | `0x420` | 1 | logs the computed strike and first-strike percentages as debug lines | body read (batch main-007) |
| `0x7000445e20` | `0xaa0` | 4 | fills a training-session record (`training_id`, `attr_vals`, `years_played`) when... | body read (batch main-007) |
| `0x7000448dc0` | `0xc00` | 1 | one-time builds a large heap table with operator new[] and memset | body read (batch 027) |
| `0x700044a8e0` | `0x40` | 1 | vtable slot 54: registers the "`ORGANIZATION`" field at this`+0xfb0` with the table writer `f_7000df`... | body read (batch main-007) |
| `0x700044a920` | `0x264` | 1 | reads a "`s9Amp`" player-data element and writes it into the record, logging through `f_7000df1d30` | body read (batch main-007) |
| `0x700044abd0` | `0xe0` | 2 | reads the `D_PLR_CNTRCT_BAS` record through `f_700044a920` and serialises it with `f_7000df2818` | body read (batch main-007) |
| `0x700044acc0` | `0x60` | 1 | vtable slot 55: registers the `CHANCE_TO_REJECT` and `EXTEN_CONTRACT` fields of this`+0x18` | body read (batch main-007) |
| `0x700044ad20` | `0x354` | 1 | reads a "`s9Amp`" array element into the record through `f_7000df0ce0` and logs it | body read (batch main-007) |
| `0x700044b0c0` | `0xd4` | 1 | reads the `D_CR_CNTRCT_BAS` record through `f_700044ad20` and then chains into `f_700044abd0` | body read (batch main-007) |
| `0x700044b334` | `0x28` | 5 | zeroes array at `+0x5e90` when kind==3, else calls helper | body read (batch 028) |
| `0x700044b660` | `0x40` | 1 | vtable slot 56: registers the "`CURRENT`" field at this`+0x48`, reading the pointer at `+0x510` | body read (batch main-007) |
| `0x700044b6a0` | `0x284` | 1 | large self-recursive record routine calling puts and field helpers | body read (batch 028) |
| `0x700044baf0` | `0x150` | 1 | vtable slot 57: registers the college-interest block (`PREF_ORG` through `MLB_INTEREST`) at this+... | body read (batch main-007) |
| `0x700044bc40` | `0x1c0` | 1 | reads a "`s9Amp`" amateur-games element through `f_700044be00` and logs each field | body read (batch main-007) |
| `0x700044c160` | `0x2f0` | 1 | reads the `D_AMATEUR_GAMES` record via `f_700044bc40`, then the `D_SCHEDULE_DATA` table via `f_700044c800` | body read (batch main-007) |
| `0x700044c460` | `0x60` | 1 | vtable slot 58: registers `COLLEGE_BRACKET`, `OPP_RUNS` and `US_RUNS` at this`+0x238` | body read (batch main-007) |
| `0x700044c4c0` | `0x340` | 1 | large schedule record routine writing fields and calling puts | body read (batch 028) |
| `0x700044c800` | `0x154` | 1 | reads the `D_SCHEDULE_DATA` record through `f_700044c4c0` and pulls `D_SEAS_PIT_INFO` for each row | body read (batch main-007) |
| `0x700044ca40` | `0x40` | 1 | vtable slot 59: registers the "`DATA`" blob (element size `0x20`) at this`+0x268` | body read (batch main-007) |
| `0x700044ca80` | `0x254` | 1 | serialises record fields, tagging 64-bit value at `+0x30` | body read (batch 028) |
| `0x700044cd20` | `0x60` | 1 | vtable slot 60: registers the `COOL_DOWN` and `PLAYER_ID` fields at this`+0x2b0` | body read (batch main-007) |
| `0x700044cd80` | `0x2d4` | 1 | serialises fields then formats `0x20` bytes at `+0x2e0` | body read (batch 028) |
| `0x700044d070` | `0x40` | 1 | vtable slot 61: registers the `NUM_OFF_CNTRCTS` field at this`+0x2e0` | body read (batch main-007) |
| `0x700044d0b0` | `0x290` | 1 | contract-offer record routine with puts and field helpers | body read (batch 028) |
| `0x700044d340` | `0x118` | 1 | reads the `D_CR_CNTRCT_OFFR` record through `f_700044d0b0` and then the BAS table through `f_700044b0c0` | body read (batch main-007) |
| `0x700044d590` | `0x70` | 1 | vtable slot 62: registers the `HTIS`, `RBIS` and `ABS_RESOLVED` fields at this`+0x368` | body read (batch main-007) |
| `0x700044d600` | `0x1c0` | 1 | reads a "`s9Amp`" counter-stats element through `f_700044d7c0` and logs it | body read (batch main-007) |
| `0x700044d890` | `0x70` | 1 | vtable slot 63: registers `CAREER_BTR_CNT_STATS` and `CAREER_PTCHR_CNT_STATS` at this`+0x3c0` | body read (batch main-007) |
| `0x700044d900` | `0x1b0` | 1 | batter-count-status record routine with puts and field writers | body read (batch 028) |
| `0x700044dac0` | `0x3c0` | 1 | reads the batter and pitcher career counter-stat tables (`D_C_BTR_CNT_STS`, `D_C_PTR_CNT_STS`) an... | body read (batch main-007) |
| `0x700044e050` | `0x40` | 1 | vtable slot 64: registers the `EQUIPMENT_IDS` array (`0x80` entries of `0x20`) at this`+0x3e0` | body read (batch main-007) |
| `0x700044e090` | `0x284` | 1 | large self-recursive record routine calling puts and writers | body read (batch 028) |
| `0x700044e400` | `0x60` | 1 | vtable slot 65: registers the `FACESCAN_GUID` and `FACESCAN_ID` fields at this`+0x430` | body read (batch main-007) |
| `0x700044e460` | `0x2d4` | 1 | record routine over many `f_7000df0`* field helpers and puts | body read (batch 028) |
| `0x700044e7d0` | `0x1c` | 1 | zeroes record then copies at most `0x27` bytes | body read (batch 028) |
| `0x700044e7ec` | `0x24` | 1 | copies `0x20` bytes into field at `+0x10` after clearing | body read (batch 028) |
| `0x700044e820` | `0x360` | 1 | vtable slot 66: registers the goal and score block (`HOF_SCORE`, `SEASON_GOALS`, `NUM_GOAL_SLOTS`... | body read (batch main-007) |
| `0x700044eb80` | `0x1c0` | 1 | reads a "`s9Amp`" goal-data element through `f_700044ed40` and logs it | body read (batch main-007) |
| `0x700044ef90` | `0x1b90` | 1 | reads the `D_GOALS_DATA` table through `f_700044eb80` and serialises all of its rows | body read (batch main-007) |
| `0x7000452880` | `0x70` | 1 | vtable slot 67: registers the `SUCCESS` and `DATE` fields at this`+0x860` | body read (batch main-007) |
| `0x70004528f0` | `0x334` | 1 | large record routine with puts plus five field helpers | body read (batch 028) |
| `0x7000452c90` | `0xc0` | 1 | vtable slot 68: registers a stats row (`TYPE`, `YEAR`, `TEAM`, `FLOAT_DATA`, `OPPONENT`) at this+... | body read (batch main-007) |
| `0x7000452d50` | `0x1c0` | 1 | reads a "`s9Amp`" highlight element through `f_7000452f10` and logs it | body read (batch main-007) |
| `0x7000453060` | `0x60` | 1 | vtable slot 69: registers the `NUM_HIGHLIGHTS` and `NUM_TOKENS` fields at this`+0x998` | body read (batch main-007) |
| `0x70004530c0` | `0x2e0` | 1 | highlight-data record routine with puts and field writers | body read (batch 028) |
| `0x7000453480` | `0x160` | 1 | reads the `D_HIGHLIGHT_DATA` table through `f_7000453044`, then the `D_MILESTONES` table through f_... | body read (batch main-007) |
| `0x70004535f0` | `0x1f0` | 1 | vtable slot 70: registers the player-state block (`CR_PLYR_OWNS_REC`, `RETIRED`,... | body read (batch main-007) |
| `0x70004537e0` | `0x1c0` | 1 | reads a "`s9Amp`" pitcher-stat element through `f_70004539a0` and logs it | body read (batch main-007) |
| `0x7000453c00` | `0x200` | 1 | reads the `D_PLAYER_STATS`, `D_PITCHER_STATS` and `D_TEAM_STATS` tables | body read (batch main-007) |
| `0x7000453e00` | `0xb60` | 1 | very large constructor memsetting regions at `+0x5fd8` and `+0x18` | body read (batch 028) |
| `0x7000454960` | `0x150` | 2 | constructor clearing object bytes and region at `+0x5fd8` | body read (batch 028) |
| `0x7000454af0` | `0x1c` | 1 | copies at most 15 bytes into field at `+0x649e` | body read (batch 028) |
| `0x7000454b0c` | `0x1c` | 1 | copies at most 15 bytes into field at `+0x64ae` | body read (batch 028) |
| `0x7000454b80` | `0x420` | 1 | vtable slot 71: registers the bench/games block (`GAMES_BENCHED`, `GAMES_STARTING`,... | body read (batch main-007) |
| `0x7000454fa0` | `0x1c0` | 1 | reads a "`s9Amp`" team-stat element through `f_7000455160` and logs it | body read (batch main-007) |
| `0x70004554e0` | `0x158` | 1 | reads the `D_TEAM_STATS` record through `f_7000454fa0` and returns 0 for a null input | body read (batch main-007) |
| `0x7000455698` | `0xa8` | 1 | memsets two regions and initialises sub-object at `+0x148` | body read (batch 028) |
| `0x7000455740` | `0x90` | 1 | constructor writing `0x1e00` limits, clears `+0x1d8` to `+0x217` | body read (batch 028) |
| `0x7000455910` | `0x110` | 1 | vtable slot 72: registers the batting line (`HITS`, `AT_BATS`, `HOMERUNS`, `RUNS_BATTED_IN`,... | body read (batch main-007) |
| `0x7000455a20` | `0x1c0` | 1 | reads a "`s9Amp`" matchup element through `f_7000455be0` and logs it | body read (batch main-007) |
| `0x7000455d00` | `0x58` | 1 | vtable slot 73: registers `MATCHUP_DATA` at this`+0x348`, reading the count at `LD64[x8+0x9f0]` | body read (batch main-007) |
| `0x7000455ec0` | `0x164` | 1 | reads the `D_MATCHUP_DATA` table through `f_7000455ce8` and returns 0 for a null record | body read (batch main-007) |
| `0x7000456050` | `0x60` | 1 | vtable slot 74: registers the `SCENE_ID` and `DAYS_REMAINING` fields at this`+0x390` | body read (batch main-007) |
| `0x70004560b0` | `0x2d4` | 1 | large record routine with puts and five field writers | body read (batch 028) |
| `0x70004563a0` | `0xd0` | 1 | vtable slot 75: registers the message and contact block (`MESSAGE_CNT`, `MESSAGES`, `CONTACTS`) a... | body read (batch main-007) |
| `0x7000456470` | `0x340` | 1 | `SCREAM` audio: writes the "`1Sync`"/"`v1Sync`" sync fields of a record and logs the write | body read (batch main-007) |
| `0x70004567b0` | `0x6b8` | 1 | reads the `D_MESSAGE_DATA` and `D_CONTACT_DATA` tables, delegating the row write to `f_7000456470` | body read (batch main-007) |
| `0x70004577b0` | `0x40` | 1 | vtable slot 76: registers the `MILESTONES` table at this`+0x460` | body read (batch main-007) |
| `0x70004577f0` | `0x254` | 1 | large record routine with puts and five field helpers | body read (batch 028) |
| `0x7000457a60` | `0xb0` | 1 | vtable slot 77: registers the upgrade block (`CRIT_PROG`, `UPGRADE_CHOICE`, `CRIT_UNLOCKED`) at t... | body read (batch main-007) |
| `0x7000457b10` | `0x1c0` | 1 | reads a "`s9Amp`" upgrade element through `f_7000457cd0` and logs it | body read (batch main-007) |
| `0x7000457df8` | `0x7c` | 1 | memsets `0x2c4` bytes and initialises field at `+0x384` | body read (batch 028) |
| `0x7000457e74` | `0x7c` | 1 | duplicate `0x2c4`-byte clear and `+0x384` initialisation | body read (batch 028) |
| `0x70004580d0` | `0x50` | 1 | vtable slot 78: registers the `QUEST` and `DATE` fields at this`+0x550` | body read (batch main-007) |
| `0x7000458120` | `0x2d4` | 1 | large record routine with puts and field writers | body read (batch 028) |
| `0x7000458410` | `0x60` | 1 | vtable slot 79: registers `QUESTS` at this`+0x580`, reading the count at `LD64[x8+0xa08]` | body read (batch main-007) |
| `0x7000458470` | `0x154` | 1 | walks the `D_QUESTS` table through `f_70004583f4` and returns 0 for a null record | body read (batch main-007) |
| `0x70004586a0` | `0xa0` | 1 | vtable slot 80: registers the schedule block (`NUM_GAMES`, `OPPONENTS`, `DATES`, `GRADES`) at thi... | body read (batch main-007) |
| `0x7000458740` | `0x1c0` | 1 | reads a "`s9Amp`" pitcher-stat element through `f_7000458900` and logs it | body read (batch main-007) |
| `0x70004589ec` | `0xec` | 1 | constructor: two sub-objects, memset, then `f_7000458ad8` | body read (batch 028) |
| `0x7000458e50` | `0x468` | 1 | reads the `D_PLAYER_STATS` and `D_PITCHER_STATS` tables through `f_7000458740` | body read (batch main-007) |
| `0x70004592e0` | `0x70` | 1 | vtable slot 81: registers the `VALUE`, `TYPE` and `CONFIDENCE` fields at this`+0x678` | body read (batch main-007) |
| `0x7000459350` | `0x334` | 1 | large record routine with puts and five field writers | body read (batch 028) |
| `0x70004596a0` | `0x60` | 1 | vtable slot 82: registers `RELATIONSHIPS` at this`+0x6a8`, reading the count at `LD64[x8+0xa18]` | body read (batch main-007) |
| `0x7000459740` | `0xf0` | 1 | walks the `D_RELATIONSHIPS` table in `0x40`-byte steps through `f_7000459684` | body read (batch main-007) |
| `0x70004598d0` | `0x180` | 1 | vtable slot 83: registers the trade/agent block (`PITCH_BASE_GAIN`, `TRADE_CHANCE`, `AGENT_ORDER`... | body read (batch main-007) |
| `0x7000459a50` | `0x1c0` | 1 | reads a "`s9Amp`" media element through `f_7000459c10` and logs it | body read (batch main-007) |
| `0x700045a140` | `0x110` | 1 | vtable slot 84: registers the per-level stats block (`AAA_STATS`, `MLB_STATS`, `AA_STATS`, `DATE`... | body read (batch main-007) |
| `0x700045a250` | `0x2e0` | 1 | event-date record routine with puts and field writers | body read (batch 028) |
| `0x700045a530` | `0x324` | 1 | reads a "`s9Amp`" single-A event element through `f_70018615b0` and logs it | body read (batch main-007) |
| `0x700045a970` | `0x194` | 1 | builds the season-line event entry: saves `x4`/`x0`, calls `f_700045a530`, then the season writers f_70... | body read (batch main-008) |
| `0x700045ab04` | `0x1d8` | 1 | initialises three sub-objects via `f_700045a10c` then tail memset | body read (batch 029) |
| `0x700045acdc` | `0x64` | 2 | zeroes 16-byte blocks at `+0x58`..`+0x98` then memsets | body read (batch 029) |
| `0x700045ad50` | `0x60` | 1 | vtable slot 85: writes the `STATS_VS_TEAM` field pair into the record at `x1+0x360` (count `0x20`) an... | body read (batch main-008) |
| `0x700045adb0` | `0x100` | 1 | adds up the elements of the `D_TEAM_STATS` array (`fadd64` per step) and emits the row through f_70... | body read (batch main-008) |
| `0x700045aeb0` | `0x50` | 1 | loops `0x5f` records of `0x148` bytes, then memset `0x79b8` | body read (batch 029) |
| `0x700045af00` | `0x34` | 1 | clears `0x5f` records of `0x148` bytes with memset | body read (batch 029) |
| `0x700045afd0` | `0x210` | 1 | vtable slot 86: writes the six condition fields (`TYPE`, `STAT_OR_TYPE`, `TAGET_VAL`, `CONDITION`... | body read (batch main-008) |
| `0x700045b1e0` | `0x1c0` | 1 | amp condition test #1: evaluates `fsub32`(`x3`, 1) and the `x4` low bit, then reports through `f_7000df1`... | body read (batch main-008) |
| `0x700045b4c0` | `0x1c0` | 1 | amp condition test #2: same `fsub32`(`x3`, 1) and `x4`-bit-0 test as its twin, but reports via `f_700045`... | body read (batch main-008) |
| `0x700045b770` | `0x1c0` | 1 | amp condition test #3: `fsub32`(`x3`, 1) plus `x4` low-bit branch, reporting with `f_700045b930` and f_70... | body read (batch main-008) |
| `0x700045bae0` | `0x190` | 1 | runs the three s9Amp condition tests (`f_700045b770`, `f_700045b1e0`, `f_700045b4c0`) and registers the... | body read (batch main-008) |
| `0x700045c8c0` | `0x40` | 1 | vtable slot 87: writes the `PACKED_DATA` entry into the record at `x1+0x390` (source `x0+0xcc8`, size... | body read (batch main-008) |
| `0x700045c900` | `0x254` | 1 | recursive walk emitting fields via `f_7000df1d00`/1b00 and puts | body read (batch 029) |
| `0x700045cbb0` | `0x1d0` | 1 | vtable slot 88: writes the multi-row batting line (`PITCHES`, `AT_BATS`, `STRIKES`, `BALLS`,... | body read (batch main-008) |
| `0x700045cd80` | `0x1c0` | 1 | amp condition test #4: `fsub32`(`x3`, 1) and `x4` low-bit branch, reporting through `f_700045cf40` and f_... | body read (batch main-008) |
| `0x700045da08` | `0x2ec` | 2 | clears sub-objects at `+0x6670` and `+0x5ebc` then memset | body read (batch 029) |
| `0x700045dd54` | `0x38` | 1 | memsets `0x384` bytes at `+0x8784`, zeroes `+0x5eb4` | body read (batch 029) |
| `0x700045dff0` | `0x70` | 1 | vtable slot 89: writes the `SHOW_POINTS` / `POINTS` / `INNING` entries into the record at `x1+0xa2`... | body read (batch main-008) |
| `0x700045e070` | `0x50` | 1 | vtable slot 90: fills the four slots of the table at `x1+0x380` (stride `0x10`, total `0x40`) with... | body read (batch main-008) |
| `0x700045e0c0` | `0x2e0` | 1 | serialises `D_USER_P_DATA` fields via `f_7000df1d00` and puts | body read (batch 029) |
| `0x700045e3a0` | `0x1c0` | 1 | writes `D_USER_P_DATA` and `D_USER_SPLIT`, then calls the two sub-builders `f_700045cb54` and f_700... | body read (batch main-008) |
| `0x700045e560` | `0xac` | 1 | loops `0x2ee0` bytes clearing sub-objects via memset and `f_700045cb58` | body read (batch 029) |
| `0x700045e60c` | `0x3c` | 1 | memsets `0x5dc8` bytes at `+0x5dc8` then clears sub-objects | body read (batch 029) |
| `0x700045e670` | `0xa0` | 1 | vtable slot 91: writes the session row (`TYPE`, `MODE`, `SCORE`, `LEVEL`, `STREAK`, `SESSIONS`) i... | body read (batch main-008) |
| `0x700045e720` | `0x70` | 1 | vtable slot 92: writes `TRAINING_LEVELS`, `TRAINING_STATUS` and `TRAINING_MEDALS` (`0x24` rows, str... | body read (batch main-008) |
| `0x700045e790` | `0x318` | 1 | recursive field emitter using `f_7000df1d00`/1b00 and puts | body read (batch 029) |
| `0x700045ffd4` | `0x9c` | 2 | memsets `0x24b8` bytes then loads `TrainingFocus`.xml | body read (batch 029) |
| `0x7000460070` | `0x2300` | 1 | loads the `RTTS` `TrainingFocus.xml` table: allocates and zeroes the entry array and walks the +0... | body read (batch main-008) |
| `0x7000462570` | `0xba0` | 3 | builds the training-focus `attribute` list (`attribute`, `years_played`,... | body read (batch main-008) |
| `0x7000463250` | `0x15d4` | 2 | builds the focus key strings `offered_category_%d` and `offered_category_%d_focuses` with `std::to`... | body read (batch main-008) |
| `0x7000464ed0` | `0xb80` | 1 | picks the training-focus choice category (`off_season` / `regular_season` / `invalid`) and writes... | body read (batch main-008) |
| `0x7000466950` | `0x5f8` | 1 | formats the agent summary text (default "`Unknown`") with strncpy into the caller's buffer, via f... | body read (batch main-008) |
| `0x7000467400` | `0x1c0` | 1 | checks `f_700043b2d8`, then fills in the episode name (default "`Unknown`") through `f_7000457364` an... | body read (batch main-008) |
| `0x7000467bd8` | `0x114` | 0 | default switch arm: prints "`Not handled in switch statement`" and returns 0 after looking up the... | body read (batch main-008) |
| `0x70004682b0` | `0x54c` | 3 | formats and logs the game grade with the "`Game Grade %.2f (B %.2f/%d, F %.2f/%d P %.2f/%d)`" format | body read (batch main-008) |
| `0x7000468f58` | `0x28` | 0 | destructor: calls `f_7000468f54` then tail free | body read (batch 029) |
| `0x7000468f80` | `0x118` | 3 | loads `+0x730` object then builds `INV_ANON` item | body read (batch 029) |
| `0x70004690e8` | `0x74` | 0 | disables recording and screenshots then runs RTTS startup | body read (batch 029) |
| `0x700046bee0` | `0xc8` | 0 | type`-0x16` handler producing Game Grade text via `f_70004682b0` | body read (batch 030) |
| `0x700046c290` | `0x98` | 0 | disables recording and screenshots, then runs `f_700044ca04` path | body read (batch 030) |
| `0x700046c328` | `0xb4` | 0 | creates player options through `f_70004121a0` with createplayeroptions | body read (batch 030) |
| `0x700046c3dc` | `0x20` | 0 | re-enables recording and screenshots, then calls `f_7000431440` | body read (batch 030) |
| `0x700046c424` | `0xe0` | 0 | loops all teams to find a player (`f_7000770900`) | body read (batch 030) |
| `0x700046c588` | `0x9c` | 0 | sets attribute by index, logs error when index invalid | body read (batch 030) |
| `0x700046cd0c` | `0x1bc` | 0 | resolves the player node at `x0+0x6c0` and logs "`ERROR`! Could not find player %s %s on team %d!"... | body read (batch main-008) |
| `0x700046d120` | `0x354` | 0 | tests the `RTTS_Player_Made_MLB` `season_date` flag; returns 0 early when `x0` is null or `LD32[x0]`... | body read (batch main-008) |
| `0x700046e228` | `0xd4` | 0 | schedules the career-arbitration popup: resolves the `+0x6c0` node, tests `f_700183aa74`, then fires... | body read (batch main-008) |
| `0x700046fd48` | `0x1c` | 3 | maps an index up to 6 to its table row through `f_70004b8994`, otherwise returns the default at `+0x30d` | body read (batch main-008) |
| `0x700046fd64` | `0x1c` | 18 | index lookup for values up to 11 that tail-calls `f_70004b8960` with `x1` = 0, else returns `x0 + 0x30d` | body read (batch main-008) |
| `0x700046fd80` | `0x29c` | 1 | formats one labelled name/value line with snprintf, resolving indices through `f_70004b8994` and f_... | body read (batch main-008) |
| `0x700047001c` | `0x1bc` | 5 | builds a two-field text line with `f_7000559eac` and snprintf, mapping the second index through f_7... | body read (batch main-008) |
| `0x70004701d8` | `0x15c` | 11 | formats the "`%d%s%d%s%d`" score-like line with snprintf after two preparation calls (`f_7000559f9`... | body read (batch main-008) |
| `0x7000470334` | `0x170` | 1 | registers the dynamic loading-screen root (`DynLoadScrRoot`, `DynamicLoadingScreens`) for the ui... | body read (batch main-008) |
| `0x70004704a4` | `0x12c` | 4 | toggles the loading-screen view: reads the `+0xe88` pointer and drives the `LoadingScreens` and... | body read (batch main-008) |
| `0x7000470674` | `0x148` | 3 | builds the "`Texture`" asset binding, taking the pointer at `x8+0xec8` and finishing with `f_70008b8`... | body read (batch main-008) |
| `0x70004707bc` | `0x104` | 2 | rebinds the "`Texture`" asset entry, taking the pointer at `x21+0xe0` and releasing through f_70008... | body read (batch main-008) |
| `0x70004708c0` | `0x2d8` | 2 | builds the "`EnterGame`" loading-screen asset (with the "`Texture`" entry) and finalises it via f... | body read (batch main-008) |
| `0x7000471ee0` | `0x3a0` | 1 | creates a `DynamicLoadingScreens` entry: snprints the "$(PLATFORM)" name, allocates it with opera... | body read (batch main-008) |
| `0x7000472284` | `0x6c` | 1 | checks `+0xe50`/`+0xe40` slots, builds `DynamicLoadingScreens` path | body read (batch 030) |
| `0x7000472710` | `0x5a4` | 1 | vtable slot 95: writes the chat-pie and voice-chat block (`TEXTCHAT_ENABLED`, `VOICECHAT_ENABLED`... | body read (batch main-008) |
| `0x7000472cb4` | `0xa0` | 0 | turns the voice-chat slides on: checks `f_700089e8c4` on the `+0x20` view, focuses via `f_7000475bc0` a... | body read (batch main-008) |
| `0x7000472d54` | `0x54` | 0 | turns the voice-chat slides off: sends the `+0x9b7` message (`0xff`) with `f_700089d4e0` and clears the... | body read (batch main-008) |
| `0x7000472da8` | `0x44` | 0 | activates the chat window: sends the `+0x1d0` message (`0xff`) and clears the byte at `+0x40` | body read (batch main-008) |
| `0x7000472eac` | `0x164` | 0 | parses the id with atoi and creates a player_complaint object through operator new and `f_70004766f8` | body read (batch main-008) |
| `0x7000473010` | `0x360` | 0 | `CoOpLobby` roster walk guarded by int at `+0x3c` | body read (batch 030) |
| `0x7000473370` | `0xf8` | 1 | `CoOpLobby`: decrements count at `+0x3c` and branches | body read (batch 030) |
| `0x7000473468` | `0x198` | 0 | `CoOpLobby`: reads `+0x3c`, calls `f_7000b725c0` | body read (batch 030) |
| `0x7000473600` | `0x90` | 0 | `CoOpLobby`: follows `+0x30` to `+0xc00` object | body read (batch 030) |
| `0x7000473690` | `0x2fc` | 0 | `CoOpLobby`: 170-op loop over `+0x3c` entries | body read (batch 030) |
| `0x7000473994` | `0x1a8` | 0 | resets the chat highlight: branches on the mode at `+0x34` and calls the activate, show-messages, r... | body read (batch main-008) |
| `0x7000473c2c` | `0x84` | 0 | jump-table dispatcher: switches on `x0 - 0x12e` using the byte table at `+0x4a8` and calls `f_700089d4`... | body read (batch main-008) |
| `0x7000473cb4` | `0x8c` | 18 | clears the `OnlineChatView` pointer and posts message `0x12` via `f_7000aa617c`; 18 callers | body read (batch main-008) |
| `0x7000473e14` | `0xb88` | 1 | vtable slot 12: zeroes the text block with `f_7000df0e34` and then writes the `^b0^` and `^b16^` li... | body read (batch main-008) |
| `0x700047499c` | `0xa8` | 62 | builds a basic_string from a C string | body read (batch 030) |
| `0x7000474a84` | `0x90` | 1 | `CoOpLobby`: `+0x30` to `+0xc00` then `f_7000b728b0` | body read (batch 030) |
| `0x7000474b14` | `0x7c` | 1 | `CoOpLobby`: returns int at `+0x8` of `+0xc00` object | body read (batch 030) |
| `0x7000474b90` | `0x84` | 1 | `CoOpLobby` lookup, reads int at `+0x8` | body read (batch 030) |
| `0x7000474d58` | `0xb0` | 1 | `CoOpLobby` set or clear then tail-calls `f_70004b9754` | body read (batch 030) |
| `0x7000474f4c` | `0xd4` | 1 | returns `CoOpLobby` record pointer plus `0xb0` | body read (batch 030) |
| `0x7000475130` | `0x84` | 3 | returns int at `+0x2c` of `CoOpLobby` `+0xc00` object | body read (batch 030) |
| `0x70004751f4` | `0x1fc` | 1 | activates the chat window for a message id: masks `x1` to 7 bits, indexes the `+0x7d8` table and send... | body read (batch main-008) |
| `0x70004753f0` | `0x3b4` | 1 | scrolls the chat table one step: drives `SetFocus_VCT` and `Scroll Chat Table Up`/Down and re-sen... | body read (batch main-008) |
| `0x70004757a4` | `0x41c` | 1 | rebuilds the `VoiceChatTable` rows and resets their focus (`SetFocus_VCT`) after checking the +0x... | body read (batch main-008) |
| `0x7000475bc0` | `0x1b0` | 5 | resets focus in the chat view at `+0x20`: the mode at `+0x34` picks `f_7000898620` or `f_700089e8c4` and... | body read (batch main-008) |
| `0x7000475d70` | `0x3f8` | 1 | shows one, two or three chat messages and pushes them into the `TextBox`: Messages builder `f_700047`... | body read (batch main-008) |
| `0x7000476168` | `0x114` | 6 | deactivates the chat window when the mode at `+0x34` is not 1, sending the `+0x1d0` message (`0xff`) | body read (batch main-008) |
| `0x700047629c` | `0x60` | 2 | `CoOpLobby` routine passing `x1`,`x2`,`x3` to `f_7000b73c70` | body read (batch 030) |
| `0x70004762fc` | `0x3fc` | 0 | assembles the `GAME COMPLAINT` and `FE COMPLAINT` payload with `player_id`, `uuid` and... | body read (batch main-008) |
| `0x70004768dc` | `0x164` | 3 | runs a service and logs Could not run service on failure | body read (batch 030) |
| `0x7000476a40` | `0x110` | 2 | checks `ArenaCoOpPitcherSelect`, then strcmps the name at `+0x90` and returns the id at `+0xc0` | body read (batch main-008) |
| `0x7000476b50` | `0x530` | 1 | builds the `TextBox: Messages` string with sprintf from the ^j2^ and ^j0^ colour templates and co... | body read (batch main-008) |
| `0x7000477864` | `0xfc` | 0 | sets `OnlineChatView` flag byte at `+0x4c8` | body read (batch 030) |
| `0x70004780c0` | `0x1ac` | 0 | clears `OnlineChatView` flag and dispatches on communication_type | body read (batch 030) |
| `0x70004785c0` | `0xe90` | 2 | serialises a `CoOpCommunication` message: writes `communication_type` plus the `quick_chat_pie`/p... | body read (batch main-008) |
| `0x7000479900` | `0x4c0` | 1 | keyboard chat submit: checks the `+0x18` state, builds the text via `f_7000478390` and `f_70010a5544`,... | body read (batch main-008) |
| `0x700047a8fc` | `0x14` | 15 | clears the `std::vector` at `x0+0x4c0` via `f_700000e650` and frees its buffer with `f_700047a910` | body read (batch main-008) |
| `0x700047aae0` | `0xc8` | 1 | vtable slot 96: writes the vs-player stat table layout (`VS_TEAM_STAT_HEADER`, `VS_PLAYER`,... | body read (batch main-008) |
| `0x700047af10` | `0x88c` | 3 | resets the `+0xe70` counter and rebuilds the stat block with the "`%d-%d`" pair formatter (`f_700181`... | body read (batch main-008) |
| `0x700047b81c` | `0x124` | 2 | builds the "`%s %s`" name line: zeroes the buffer using the size at `+0x8`, then fills it via f_700... | body read (batch main-008) |
| `0x700047b950` | `0x150` | 1 | vtable slot 97: writes the pitch-type and ordinal labels (`FIRST` to `FIFTH`, `NAME`) into the re... | body read (batch main-008) |
| `0x700047be70` | `0x874` | 1 | vtable slot 98: writes the attribute table (`RANK`, `CONTACT`, `POWER`, `SPEED`, `POTENTIAL`,... | body read (batch main-008) |
| `0x700047d610` | `0x924` | 1 | vtable slot 99: writes the secondary-position and bench table (`SEC_POS_STR`, `BENCH_POS_STR`,... | body read (batch main-008) |
| `0x700047df34` | `0x1068` | 1 | writes the player bio block (weight with "`%d lbs`") into the target after zeroing it with f_7000... | body read (batch main-008) |
| `0x700047f10c` | `0x84` | 66 | printf-style formatter calling vsnprintf then NUL-terminating | body read (batch 030) |
| `0x700047f4e4` | `0x5c` | 4 | converts `x0` into feet and inches (magic multiply by `0xaaab`) and formats the string at `x1+0x21a` th... | body read (batch main-008) |

</details>
<details>
<summary><code>0x7000480000</code> to <code>0x70004bffff</code> · 258 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| `0x70004807d8` | `0x88` | 2 | formats a signed number with snprintf | body read (batch 030) |
| `0x7000480860` | `0x120` | 3 | builds contract text with $%.1fM via `f_70004babc8` | body read (batch 030) |
| `0x7000480980` | `0x3d8` | 3 | formats a "`%s %s`" line from the structure at `x1` (bails out when its first field is null) via f_... | body read (batch main-008) |
| `0x7000480db0` | `0x50` | 7 | formats `%s`%d%d player key after name resolution | body read (batch 030) |
| `0x7000480e00` | `0x3d4` | 3 | builds and registers the "`%s%d%d`" asset key with snprintf, then binds it through `f_70018a38a0` a... | body read (batch main-008) |
| `0x70004811f0` | `0x600` | 26 | formats a "`%s. %s`" sentence into the caller's buffer: zeroes it, snprintfs and strncpys the pieces | body read (batch main-008) |
| `0x70004817f0` | `0x6ac` | 4 | second "`%s. %s`" formatter: appends through `f_70008aa900` and `f_70008acc70` and copies with strncpy | body read (batch main-008) |
| `0x7000482830` | `0x3490` | 1 | parses the player appearance block (`cap_style`, `pants_type`, `batting_gloves`, `turtle_neck`,... | body read (batch main-008) |
| `0x7000485cc0` | `0x33d0` | 1 | parses the facial and body appearance block (`eye_color`, `brow_style`, `feature_neck_size`,... | body read (batch main-008) |
| `0x70004890a0` | `0x142c` | 1 | vtable slot 100: writes the RTTS stat-page layout (`RTTS_DATA`, `RTTS_VS_STATS`, `HALL_OF_FAME`,... | body read (batch main-008) |
| `0x700048a500` | `0x1ee4` | 5 | main stat-line text emitter (28 indirect calls): lays out the text applying the "`^c%d^^b44^^c0^`... | body read (batch main-008) |
| `0x700048c440` | `0x1d80` | 1 | vtable slot 101: writes the pitching split table (`PITCHING_AT_BATS_RHB`/LHB/RSP,... | body read (batch main-008) |
| `0x700048ee00` | `0x170` | 1 | formats a stat row with %1.2f | body read (batch 030) |
| `0x700048f210` | `0x9c` | 2 | formats two stat floats with %1.2f | body read (batch 030) |
| `0x700048f2ac` | `0x94` | 1 | formats tied-rank stat line with %1.2f | body read (batch 030) |
| `0x700048f340` | `0x84` | 1 | formats one float with %1.2f via `f_700048fb60` | body read (batch 030) |
| `0x700048f3c4` | `0x7c` | 1 | formats one float with %1.2f, second variant | body read (batch 030) |
| `0x700048f440` | `0xfc` | 1 | formats games-started stat line with %1.2f | body read (batch 030) |
| `0x700048f53c` | `0x64` | 1 | formats float at [obj`+0x68`] with %1.2f | body read (batch 030) |
| `0x700048f5a0` | `0x60` | 1 | formats a float with %1.2f, second accessor pair | body read (batch 030) |
| `0x700048f610` | `0xe0` | 1 | vtable slot 102: writes the rate-stat columns (`HR_PER_9`, `H_PER_9`, `BB_PER_9`, `BB_PERC`,... | body read (batch main-008) |
| `0x700048f820` | `0xf0` | 16 | formats a "`%d%s`" value with the suffix table at `+0xa32`/`+0x719` for a 4 to `0x14` index, through sn... | body read (batch main-008) |
| `0x700048fa10` | `0x150` | 1 | formats a three-decimal average, returning the literal "`1.000`" when the value is at least 1.0 | body read (batch main-008) |
| `0x700048fb60` | `0x278` | 18 | 18-caller converter: picks one of four cases from `x1` and copies the resulting stat string with st... | body read (batch main-008) |
| `0x700048ff10` | `0xdc` | 2 | builds the half-inning label: chooses "Top" or "`Bottom`" from `x1`'s low bit and formats "`%s%dth`... | body read (batch main-008) |
| `0x700048ffec` | `0x84` | 2 | picks the ordinal suffix (base at `+0xbad`) for `x0` equal to 1, 3 or 2 and tail-calls snprintf with... | body read (batch main-008) |
| `0x7000490070` | `0x1d0` | 39 | 39 callers: appends the "`,00%d`" or "`,0%d`" numeric token to a name with strcat | body read (batch main-008) |
| `0x7000490308` | `0x30` | 2 | frees the pointer at `+0x878` and clears it | body read (batch 031) |
| `0x7000490358` | `0x194` | 1 | formats a float with %1.2f and strncpy's it out | body read (batch 031) |
| `0x7000490570` | `0x1a0` | 1 | vtable slot 103: writes the batting count-stat columns (`COUNT_STAT`, `BATTER_HITS`,... | body read (batch main-008) |
| `0x7000490ad0` | `0x68` | 1 | vtable slot 104: writes the position row (`POSITION_STR`, `POS_LONG_ROLE`, `TEAM`) into the recor... | body read (batch main-008) |
| `0x7000490ce0` | `0x3cc` | 1 | vtable slot 105: writes `CHAMP_SERIES_VIC` rows and float-pair constants into the object at `x1+0xf0`... | body read (batch main-009) |
| `0x7000491618` | `0x70` | 10 | emits a `%s`. `%s` label then tail-calls `f_7000df0950` | body read (batch 031) |
| `0x7000491688` | `0x78` | 12 | clears `x2`&`0xffff` bytes with memset, calls `f_7000c9d478` when the length exceeds 5, then tail-calls... | body read (batch main-009) |
| `0x7000491710` | `0x1c0` | 1 | vtable slot 106: writes the `PLAYER`/`FA_TARGET`/`IS_MULTI_YR` rows into the object at `x1+0xf00`,... | body read (batch main-009) |
| `0x7000491e30` | `0x2bc` | 1 | vtable slot 107: writes the contract-negotiation rows (`ASKING_SALARY`, `ASKING_TERM`,... | body read (batch main-009) |
| `0x70004920ec` | `0x7c4` | 1 | UI panel builder with $%.1fM salary text and `0x100` buffer | body read (batch 031) |
| `0x7000492da0` | `0x38` | 1 | vtable slot 108: registers the single `GIP_NOTABLE` entry with a flag at `+0x16` and `0x20`-byte size... | body read (batch main-009) |
| `0x700049303c` | `0x1f4` | 1 | builds an ER/RBI stat line, ends with tail `f_7000df0950` | body read (batch 031) |
| `0x7000493240` | `0x118` | 1 | vtable slot 109: writes the equipment rows (`RARITY`, `IS_NEW`, `EQUIPMENT_TEXTURE`,... | body read (batch main-009) |
| `0x7000493690` | `0x23c` | 1 | vtable slot 110: writes the bracket rows (`TEAM_1_WINS`, `TEAM_2_WINS`, `WINNER`, `AL_WC_1`) at x... | body read (batch main-009) |
| `0x7000493d00` | `0x80` | 1 | vtable slot 111: writes the league rows (`LEAGUE_FROM_TEAM_STR`, `IS_LEAGUE_VALID`,... | body read (batch main-009) |
| `0x7000493f70` | `0x98` | 1 | vtable slot 112: writes the name rows (`FIRST_NAME`, `LAST_NAME`, `FULL_NAME`, `NICKNAME`,... | body read (batch main-009) |
| `0x70004940b0` | `0xe0` | 1 | vtable slot 113: writes the perk-summary rows (`NUM_PERK_CATEGORIES`, `HAS_PERKS`,... | body read (batch main-009) |
| `0x70004944b0` | `0x5dc` | 1 | vtable slot 114: builds a `0x620`-byte perk table (`NAME`, `DESC`, `TEXTURE`, `CATEGORY`) at `x1+0x8`... | body read (batch main-009) |
| `0x7000495a00` | `0x63c` | 1 | vtable slot 115: builds a `0x680`-byte training/sim-rank table (`AUTO_TRAIN_ENABLED`,... | body read (batch main-009) |
| `0x700049603c` | `0x6b4` | 1 | 504-line text builder: sets up `f_7000df0e34`, formats numbers through `f_700048fb60` (a `"%1.2f"`) and... | body read (batch main-009) |
| `0x7000496700` | `0x41c` | 1 | vtable slot 116: writes the player-status rows (`LAST_POSITION`, `SUGGESTED_POSITION`,... | body read (batch main-009) |
| `0x7000497130` | `0x320` | 3 | builds a "`%s/%s`" path pair from the object at `x22+0xda0`, with a counter of 5 and calls to f_700... | body read (batch main-009) |
| `0x7000497820` | `0x94` | 1 | sets attribute on record `0xd06`, logs an error otherwise | body read (batch 031) |
| `0x70004978e0` | `0xc8` | 1 | vtable slot 117: writes the league-type rows (`CURRENT_LEAGUE_TYPE`, `CURRENT_LEAGUE_TYPE_STR`,... | body read (batch main-009) |
| `0x7000497ce0` | `0x1e0` | 1 | copies a bounded string with strncpy after memset, sets `+0x98` | body read (batch 031) |
| `0x7000497ed0` | `0xc8` | 1 | vtable slot 118: writes the points rows (`SHOW_POINTS`, `SHOW_TOKEN_COST`, `SHOW_TOKENS`,... | body read (batch main-009) |
| `0x7000497fbc` | `0x164` | 2 | UI panel builder emitting a ,00%d label via `f_7000490070` | body read (batch 031) |
| `0x7000498150` | `0x1b8` | 1 | vtable slot 119: writes the perk rows (`TYPE`, `VALUE`, `VALUE_FMT`, `PERK_ID`, `PERK_CATEGORY`,... | body read (batch main-009) |
| `0x7000498308` | `0x1d8` | 1 | formats a "`+%d%%`" or "`+%d %s`" bonus suffix through `f_7000df0e34`/`f_7000df0aa0` and calls f_7000... | body read (batch main-009) |
| `0x70004987f0` | `0x37c` | 1 | vtable slot 120: writes the college rows (`COLLEGE_STR_ABBR`/`SHORT`/LONG, `IS_COLLEGE_VALID`,... | body read (batch main-009) |
| `0x7000499110` | `0x110` | 1 | formats a "`%d - %d`" range: memsets a local buffer, then calls `f_7000408718`/`f_7000405e4c` and fin... | body read (batch main-009) |
| `0x7000499230` | `0x134` | 1 | vtable slot 121: writes the high-school rows (`IS_HIGHSCHOOL_VALID`, `HIGHSCHOOL_STR_SHORT`/LONG,... | body read (batch main-009) |
| `0x7000499610` | `0x80` | 1 | vtable slot 122: writes the type-text rows (`EQUIP_TYPE_TEXT`, `PERK_TYPE_TEXT`, `NIL_EQUIP_TYPE`... | body read (batch main-009) |
| `0x70004998c0` | `0x2fc` | 1 | vtable slot 123: writes the goal/progress rows (`CUR_VAL`, `TARGET_VAL`, `CUR_VAL_STR`,... | body read (batch main-009) |
| `0x700049a4a0` | `0x140` | 2 | formats a stat with %1.2f into a zeroed buffer | body read (batch 031) |
| `0x700049a5e0` | `0x128` | 2 | formats `LD64[x1+0x0]` with %1.2f into a buffer | body read (batch 031) |
| `0x700049ae98` | `0x11c` | 1 | zeroes a struct and strncpy's a label into it | body read (batch 031) |
| `0x700049aff0` | `0x16c` | 1 | vtable slot 124: calls `f_700049afb4` on `x19+0x7`/`+0xe`/`+0x15` to clear slots, then writes the... | body read (batch main-009) |
| `0x700049b334` | `0x9c` | 1 | clears a buffer and strncpy's the element label | body read (batch 031) |
| `0x700049bb00` | `0x230` | 1 | vtable slot 125: writes the occurrence rows (`ACTOR`, `DRAFT_TEAM`, `ORDINAL_STR`,... | body read (batch main-009) |
| `0x700049bd30` | `0x540` | 1 | upcases text with toupper then builds a panel row | body read (batch 031) |
| `0x700049c280` | `0x68` | 1 | vtable slot 126: writes the `TEAM`/`NUM_TEAMS`/`DIV_INX` rows at `x1+0xe20` with index `0xed0`, then... | body read (batch main-009) |
| `0x700049c4e0` | `0x59c` | 1 | vtable slot 127: writes the scouting rows (`CERTAINTY`, `SCOUT_ATTR_MAX`/MIN, `FUTURE_ATTR_MAX`)... | body read (batch main-009) |
| `0x700049ddf0` | `0x50` | 1 | vtable slot 128: writes the two debug toggles (`SHOW_FRAN_EXP_UI`, `SHOW_DEBUG_UI`) as `0x40` bytes... | body read (batch main-009) |
| `0x700049def0` | `0x274` | 1 | vtable slot 129: writes the draft rows (`CURRENT_PICK`, `CURRENT_PICK_TEAM`, `BONUS_TOTAL`,... | body read (batch main-009) |
| `0x700049e164` | `0x810` | 1 | 562-line clock-text builder: initialises `f_7000df0e34` then calls `f_7000666200`/`f_700071c850` to pro... | body read (batch main-009) |
| `0x700049ea70` | `0x68` | 1 | vtable slot 130: writes the budget rows (`AVAIL_BUDGET`, `PROJ_CASH_FLOW`, `SALARY_STR`) at `x1`+0x... | body read (batch main-009) |
| `0x700049ead8` | `0x1c8` | 1 | huge UI builder with $%.1fM salary text, 1781 ops omitted | body read (batch 031) |
| `0x700049ecb0` | `0x940` | 1 | vtable slot 131: builds the goal-criteria table (`NAME`, `DESCRIPTION`, `LENGTH_REMAINING`,... | body read (batch main-009) |
| `0x700049f5f0` | `0x12e0` | 1 | large UI builder that logs "`pNetSoloGame is NULL in TOK_ASYNC_BREAKDOWN_SIZE`" when the net game... | body read (batch main-009) |
| `0x70004a08d0` | `0x150` | 1 | builds a basic_string from the `+0x318` pointer with memmove | body read (batch 031) |
| `0x70004a0c40` | `0x320` | 1 | builds the On Base status text via `f_7000a17e10` | body read (batch 031) |
| `0x70004a1178` | `0xa8` | 9 | moves a small basic_string then tail-calls `f_70004a1220` | body read (batch 031) |
| `0x70004a1288` | `0x34` | 16 | measures string length then tail `f_70000e38a8` | body read (batch 031) |
| `0x70004a12bc` | `0xb4` | 1 | moves the `+0x6c8` basic_string member | body read (batch 031) |
| `0x70004a1550` | `0xfc` | 1 | vtable slot 132: writes the stadium rows (`CAPACITY`, `CITY`, `ABBR`, `ELEVATION`, `NAME`,... | body read (batch main-009) |
| `0x70004a164c` | `0x1b0` | 1 | maps a field-surface code to text: compares `x20` with 2 and returns "`Grass`" or "`Turf`" via the... | body read (batch main-009) |
| `0x70004a1830` | `0x29c` | 1 | vtable slot 133: writes the custom-stadium rows (`CREATOR_NAME`, `DOWNLOAD_COUNT`,... | body read (batch main-009) |
| `0x70004a1acc` | `0x4fc` | 1 | long surface-line builder: appends the "`Grass`"/"`Turf`" text through `f_7000df0dd4`/`f_7000df0ed0`... | body read (batch main-009) |
| `0x70004a21b0` | `0x2ec` | 3 | stores mode at `+0xce0` and loads the ui art textures path | body read (batch 031) |
| `0x70004a249c` | `0xf4` | 3 | loads the stadium logo art: tests the pointers at `x20+0x250`/`+0x258`, allocates the texture path an... | body read (batch main-009) |
| `0x70004a268c` | `0x98` | 3 | frees the object at `+0x250` and resets the field | body read (batch 031) |
| `0x70004a27b0` | `0x460` | 8 | rebuilds the stadium list inserting `EMPTY` rows | body read (batch 031) |
| `0x70004a2c10` | `0x50` | 0 | orders objects by the string at `+0x28` using strcmp | body read (batch 031) |
| `0x70004a2c70` | `0x38` | 1 | vtable slot 134: registers the single `BATTER_INDEX` entry (flag at `+0x16`, `0x20` bytes) and tail-c... | body read (batch main-009) |
| `0x70004a2e20` | `0x1c0` | 1 | vtable slot 135: writes the franchise-option rows (`FRAN_IS_AUTO`, `FRAN_LINEUPS`,... | body read (batch main-009) |
| `0x70004a33b0` | `0x16c` | 1 | vtable slot 136: writes the input rows (`BUTTON_MASK_UI_ACCEPT`, `BTN_HOLD_TIME_MAX`,... | body read (batch main-009) |
| `0x70004a3914` | `0xe0` | 0 | parses the argument string with atof, 0 when absent | body read (batch 031) |
| `0x70004a3bac` | `0x1e4` | 0 | strcmp's a named argument then dispatches to `f_70008bbc30` | body read (batch 031) |
| `0x70004a3ed8` | `0xd8` | 0 | parses a key/value setting: strcasecmp of the key at `x1+0x490` against "`true`", otherwise atoi of... | body read (batch main-009) |
| `0x70004a3fb0` | `0x124` | 0 | parses floats with atof into the value converter | body read (batch 031) |
| `0x70004a40d4` | `0x3e0` | 0 | parses an int argument with atoi then applies it | body read (batch 031) |
| `0x70004a46b0` | `0x8e0` | 0 | snprintf's a composed string into a basic_string buffer | body read (batch 031) |
| `0x70004a4f90` | `0x2d0` | 0 | zeroes a `0x1000`-byte buffer then memcpy's into it | body read (batch 031) |
| `0x70004a5578` | `0x4d4` | 0 | query-evaluator branch for the "`contains`" operator: strlen/memmove over the terms and a call to... | body read (batch main-009) |
| `0x70004a5a4c` | `0x4d4` | 1 | duplicate of the "`contains`"-operator evaluator at `0x70004a5578`, reached only from it and ending... | body read (batch main-009) |
| `0x70004a5f20` | `0x320` | 0 | builds the "`value`" query fragment: memset, strlen, memcpy/memmove of the string at `x2+0x0` and a... | body read (batch main-009) |
| `0x70004a6240` | `0x320` | 1 | second copy of the "`value`" query-fragment builder, called only from `f_70004a5f20` | body read (batch main-009) |
| `0x70004a65dc` | `0x268` | 0 | handles the `CURRENT_TABLE_COL` argument, building a string | body read (batch 031) |
| `0x70004a6844` | `0x2bc` | 1 | evaluates a "`value`" term: strlen/memmove on the argument, nested query through `f_70004a87e0`, th... | body read (batch main-009) |
| `0x70004a6b00` | `0x2c0` | 1 | copy of the "`value`"-term evaluator at `0x70004a6844`, called from it, with one unreachable trap site | body read (batch main-009) |
| `0x70004a7340` | `0x5c` | 0 | parses a string as an unsigned long with strtoul | body read (batch 031) |
| `0x70004a73a4` | `0x38` | 0 | returns whether strcasecmp of the argument equals zero | body read (batch 031) |
| `0x70004a7460` | `0x308` | 0 | zeroes a `0x1000` buffer, copies query text, tail `f_70004a7768` | body read (batch 031) |
| `0x70004a77a4` | `0x64` | 0 | converts the argument with atoi into an enum 1/2 | body read (batch 031) |
| `0x70004a7850` | `0x88` | 0 | strcmp's the argument against a literal then `f_7001824b74` | body read (batch 031) |
| `0x70004a7a90` | `0x408` | 0 | allocates with operator new and copies the argument string | body read (batch 031) |
| `0x70004a7e98` | `0x420` | 1 | parses the argument with atoi after copying it | body read (batch 031) |
| `0x70004a82b8` | `0x15c` | 1 | converts the argument index with atoi for `f_70012f3f38` | body read (batch 031) |
| `0x70004a8414` | `0x15c` | 0 | same atoi conversion path feeding `f_70012f3f38` | body read (batch 031) |
| `0x70004a8570` | `0x68` | 0 | maps a parsed index into the SPFX Dissolve lookup | body read (batch 031) |
| `0x70004a85d8` | `0x68` | 0 | second variant mapping an atoi index to SPFX Dissolve | body read (batch 031) |
| `0x70004a86f0` | `0xf0` | 2 | searches the string for a substring with memchr and memcmp | body read (batch 031) |
| `0x70004a87e0` | `0x100` | 23 | evaluates a query term, reporting mismatched brackets | body read (batch 031) |
| `0x70004a88e0` | `0xc0` | 4 | compares two counted strings with memcmp | body read (batch 031) |
| `0x70004a89a0` | `0xf0` | 2 | finds a substring with memchr then memcmp | body read (batch 031) |
| `0x70004a8a90` | `0x4b0` | 1 | rebuilds the "`CURRENT_TABLE_COL`" query token with memchr/strlen/sprintf and `f_700085c454`, then... | body read (batch main-009) |
| `0x70004a9390` | `0xe5c` | 1 | query parser: checks bracket matching, logs "`CheckAndEvalQuery() mismatched [] in query: %s`" an... | body read (batch main-009) |
| `0x70004aa30c` | `0x1cc` | 8 | moves a small string then tail-calls `f_70004aa4d8` | body read (batch 031) |
| `0x70004aa4d8` | `0x18` | 40 | throws the `std::basic_string` out_of_range error: `x0` += `0x73b` then calls `f_7000011d30`; 40 call sites | body read (batch main-009) |
| `0x70004aa5fc` | `0x14` | 1 | throws the `std::vector` out_of_range error via `f_7000011d30`, then tail-calls `f_70004aa610` | body read (batch main-009) |
| `0x70004aa610` | `0x130` | 18 | copies a counted string then walks children via `f_70004aa740` | body read (batch 031) |
| `0x70004aad70` | `0x38` | 1 | vtable slot 138: registers the single `IS_SPRING_TRAINING` entry (`0x20` bytes, flag at `+0x16`) and... | body read (batch main-009) |
| `0x70004aae50` | `0x38` | 1 | vtable slot 139: registers the single `POS_STR` entry (`0x20` bytes, table index `0xd60`) and tail-ca... | body read (batch main-009) |
| `0x70004ab140` | `0x500` | 29 | large panel builder formatting stats with %1.2f and strncpy | body read (batch 031) |
| `0x70004ab650` | `0x8bc` | 1 | vtable slot 140: writes the batting-stat rows (`AT_BATS`, `HITS`, `HOME_RUNS`, `STOLEN_BASES`,... | body read (batch main-009) |
| `0x70004abf90` | `0x670` | 29 | large panel builder with %1.2f and strncpy text rows | body read (batch 031) |
| `0x70004ac6b0` | `0x93c` | 1 | vtable slot 141: writes a `0x980`-byte batting-stat block (`AT_BATS`, `HITS`, `RUNS_BATTED_IN`,... | body read (batch main-009) |
| `0x70004ad8d0` | `0x27c` | 1 | vtable slot 142: writes the awards rows (`CY_YOUNG`, `ROTY`, `HANK_AARON`, `ALL_STAR`,... | body read (batch main-009) |
| `0x70004adb4c` | `0x41c` | 1 | UI panel builder appending a comma `%d` list text | body read (batch 031) |
| `0x70004adfc0` | `0xd0` | 1 | appends formatted text: calls `f_700065e484` then strcat of "`, %d`" into the buffer, only when `x0`... | body read (batch main-009) |
| `0x70004af2c0` | `0x49c` | 1 | vtable slot 143: writes the schedule rows (`DATE_STR`, `OPP_TEAM_INDEX`, `NUM_GAMES`,... | body read (batch main-009) |
| `0x70004af75c` | `0x544` | 1 | formats a "`%d-%d`" record line: initialises `f_7000df0e34`, then calls `f_70006e1df0`/`f_70006e2b10` a... | body read (batch main-009) |
| `0x70004afcb0` | `0x68` | 1 | vtable slot 144: writes the `AWAY`/`HOME`/`STARTER` rows at `x1+0xf58` and tail-calls `f_7000df0950` | body read (batch main-009) |
| `0x70004afea0` | `0xbc4` | 1 | vtable slot 145: writes the UI parent/selection rows (`SELECTED_ELEMENT`, `PARENT_GRAPH`, PARENT_... | body read (batch main-009) |
| `0x70004b0a64` | `0x1888` | 2 | 1776-line text builder: emits colour-tagged "`^c%d^`" runs through `f_7000df0eb0` and the `f_700088`... | body read (batch main-009) |
| `0x70004b2730` | `0x188` | 1 | vtable slot 146: writes the game-day rows (`GAME_IDX`, `IS_IN_GAMEDAY`, `GAME_NAME`, `GAME_TYPE`)... | body read (batch main-009) |
| `0x70004b2e10` | `0x114` | 3 | formats a "`%d-%d`" record: reads the byte at (`x8+0xc90`), then calls `f_700181a6bc`/`f_70003fee58` an... | body read (batch main-009) |
| `0x70004b3230` | `0x2d4` | 1 | vtable slot 147: writes the extra-base-hit rows (`DOUBLES`, `TRIPLES`, `RUNS_BATTED_IN`, `HITS`)... | body read (batch main-009) |
| `0x70004b3e00` | `0x98` | 1 | vtable slot 148: writes the quirk rows (`NUM_QUIRKS`, `NUM_QUIRKS_TAB`, `NAME`, `DESC`) at `x1+0xfe0` | body read (batch main-009) |
| `0x70004b4190` | `0x68` | 1 | vtable slot 149: writes the championship rows (`NUM_WS_WINS`, `NUM_DT_WINS`, `NUM_LC_WINS`) at `x1`... | body read (batch main-009) |
| `0x70004b4c74` | `0xcc` | 2 | formats player text through six string helpers and %1.2f | body read (batch 032) |
| `0x70004b4d50` | `0x754` | 1 | vtable slot 150: writes the team/city record rows (`CITY_TEAM`, `CITY_RECORD`, `TEAM_RECORD`) plu... | body read (batch main-009) |
| `0x70004b54a4` | `0x884` | 1 | stat-line builder: uses the "`^c%d^`" colour tags and the "`EMPTY`" placeholder, calling `f_70004b`... | body read (batch main-009) |
| `0x70004b61cc` | `0x6c` | 3 | clears target and copies a string with strncpy | body read (batch 032) |
| `0x70004b6238` | `0xec` | 3 | copies name with strncpy then reads two property getters | body read (batch 032) |
| `0x70004b641c` | `0x4c` | 91 | looks up the record text at the object's `+0x760` field via `f_700181aeec` and returns it or the fall... | body read (batch main-009) |
| `0x70004b6468` | `0x84` | 1 | copies name then converts through `f_7001825e40` and three helpers | body read (batch 032) |
| `0x70004b64ec` | `0x60` | 3 | copies string then formats with property getter `f_70004b9644` | body read (batch 032) |
| `0x70004b654c` | `0x80` | 1 | copies the caller's string with strncpy then formats a "`%.1f`" number through `f_70007677fc` and f... | body read (batch main-009) |
| `0x70004b65cc` | `0x80` | 1 | the same strncpy plus "`%.1f`" formatter but through `f_70007677b4`, for a different stat slot | body read (batch main-009) |
| `0x70004b664c` | `0x80` | 1 | third copy of the strncpy plus "`%.1f`" formatter, this one through `f_70007677d8` | body read (batch main-009) |
| `0x70004b66cc` | `0x114` | 1 | copies count from `+0x8` and characters at `+0xf1d` | body read (batch 032) |
| `0x70004b67e0` | `0x10c` | 1 | copies count-1 entries starting at `+0xf1d` through two helpers | body read (batch 032) |
| `0x70004b68ec` | `0x68` | 1 | formats date text via `f_70004b6d90` on object`+0x760` | body read (batch 032) |
| `0x70004b6954` | `0x70` | 1 | formats date then returns string chosen by flag at `+0x2e` | body read (batch 032) |
| `0x70004b69c4` | `0x48` | 69 | returns the record text at `x0+0x760` (`f_700181aeec`) or the fallback at `x9+0x30d`; 69 callers | body read (batch main-009) |
| `0x70004b6a0c` | `0xa8` | 1 | memsets the buffer, strncpy's the input and snprintfs a "`%.1f`" value, then tail-calls `f_7001c1fbf0` | body read (batch main-009) |
| `0x70004b6ab4` | `0x48` | 1 | reads the `+0x998` record through `f_700181c96c` and returns its text or the fallback at `x9+0x30d` wit... | body read (batch main-009) |
| `0x70004b6afc` | `0x48` | 26 | returns the text of the `+0x760` record (`f_700181aeec`) or the fallback at `x9+0x30d`, offset `+0x1a`; 2... | body read (batch main-009) |
| `0x70004b6b44` | `0x4c` | 6 | global-record variant: `f_700185c110` then the `+0x760` lookup by `f_700181aeec`, fallback offset `+0x1a`... | body read (batch main-009) |
| `0x70004b6b90` | `0x4c` | 13 | global-record variant of the `+0x760` lookup with the `+0x42` fallback offset; 13 callers | body read (batch main-009) |
| `0x70004b6bdc` | `0x48` | 18 | the non-global `+0x760` lookup variant with the `+0x42` fallback offset; 18 callers | body read (batch main-009) |
| `0x70004b6c24` | `0x48` | 11 | reads the `+0x998` record via `f_700181c96c` and returns it or the `+0x2e` fallback offset; 11 callers | body read (batch main-009) |
| `0x70004b6c6c` | `0x124` | 0 | compares computed name from `f_70004b5ffc` using strcmp | body read (batch 032) |
| `0x70004b6d90` | `0x178` | 2 | clears the first byte of the output buffer at `x2+0x0`, then formats an ordinal "`%dst`" through f_... | body read (batch main-009) |
| `0x70004b6f08` | `0x68` | 1 | long builder copying text then tail-calling `f_70004b8eb8` | body read (batch 032) |
| `0x70004b6f70` | `0x184c` | 1 | serialises a custom franchise team: writes the `team_identifier`/`custom_type`/`team_name` fields... | body read (batch main-009) |
| `0x70004b87bc` | `0x28` | 1 | clone-screen binder for "`allstargameinfo`": stores the object at `x8+0x0` and forwards to `f_70004b`... | body read (batch main-009) |
| `0x70004b8848` | `0x28` | 1 | clone-screen binder for "`battingstats`": stores the object at `x8+0x10` and forwards to `f_70004b8eb8` | body read (batch main-009) |
| `0x70004b8908` | `0x28` | 1 | clone-screen binder for "`calendar`": stores the object at `x8+0x20` and forwards to `f_70004b8eb8` | body read (batch main-009) |
| `0x70004b89c8` | `0x28` | 1 | clone-screen binder for "`careerawards`": stores the object at `x8+0x30` and forwards to `f_70004b8eb8` | body read (batch main-009) |
| `0x70004b8a20` | `0x28` | 1 | clone-screen binder for "`colleges`": stores the object at `x8+0x40` and forwards to `f_70004b8eb8` | body read (batch main-009) |
| `0x70004b8ab8` | `0x28` | 1 | clone-screen binder for "`commonui`": stores the object at `x8+0x50` and forwards to `f_70004b8eb8` | body read (batch main-009) |
| `0x70004b8b44` | `0x28` | 1 | clone-screen binder for "`countstats`": stores the object at `x8+0x80` and forwards to `f_70004b8eb8` | body read (batch main-009) |
| `0x70004b8ba0` | `0x10` | 4 | nulls pointer then tails display-text constructor `f_70004b8bb0` | body read (batch 032) |
| `0x70004b8bb0` | `0x2d0` | 1 | `DisplayText` asset path builder: null-checks `x0` and builds the text path with snprintf plus the As... | body read (batch main-009) |
| `0x70004b8e80` | `0x38` | 3 | unlocks mutex and frees buffer, returning success flag | body read (batch 032) |
| `0x70004b8eb8` | `0x7c` | 88 | resolves the "`DisplayText`" asset: returns 0 when `x8` is null, else looks it up at `x0+0x9cb` via f... | body read (batch main-009) |
| `0x70004b9200` | 0x4 | 0 | vtable slot 1 of `0x700217e268`: 4-byte body tail-calling the operator delete at `f_70005b19d0` | body read (batch main-009) |
| `0x70004b9470` | `0x28` | 1 | clone-screen binder for "`division`": stores the object at `x8+0xa8` and forwards to `f_70004b8eb8` | body read (batch main-009) |
| `0x70004b94cc` | `0x28` | 1 | clone-screen binder for "`duration`": stores the object at `x8+0xb8` and forwards to `f_70004b8eb8` | body read (batch main-009) |
| `0x70004b9528` | `0x28` | 1 | clone-screen binder for "`hand`": stores the object at `x8+0xe8` and forwards to `f_70004b8eb8` | body read (batch main-009) |
| `0x70004b9584` | `0x28` | 1 | clone-screen binder for "`highschools`": stores the object at `x8+0xf8` and forwards to `f_70004b8eb8` | body read (batch main-009) |
| `0x70004b961c` | `0x28` | 1 | clone-screen binder for "`league`": stores the object at `x8+0x138` and forwards to `f_70004b8eb8` | body read (batch main-009) |
| `0x70004b9678` | `0x28` | 1 | clone-screen binder for "`leaguetype`": stores the object at `x8+0x148` and forwards to `f_70004b8eb8` | body read (batch main-009) |
| `0x70004b96d4` | `0x28` | 1 | clone-screen binder for "`mlbteamnicknametext`": stores the object at `x8+0x158` and forwards to f_... | body read (batch main-009) |
| `0x70004b972c` | `0x28` | 1 | clone-screen binder for "`online`": stores the object at `x8+0x168` and forwards to `f_70004b8eb8` | body read (batch main-009) |
| `0x70004b97f4` | `0x28` | 1 | clone-screen binder for "`pitchingstats`": stores the object at `x8+0x198` and forwards to `f_70004b`... | body read (batch main-009) |
| `0x70004b98b4` | `0x28` | 1 | clone-screen binder for "`pitchtypes`": stores the object at `x8+0x1a8` and forwards to `f_70004b8eb8` | body read (batch main-009) |
| `0x70004b9910` | `0x28` | 1 | clone-screen binder for "`playerattributes`": stores the object at `x8+0x1b8` and forwards to f_700... | body read (batch main-009) |
| `0x70004b996c` | `0x28` | 1 | clone-screen binder for "`playerui`": stores the object at `x8+0x1c8` and forwards to `f_70004b8eb8` | body read (batch main-009) |
| `0x70004b99c4` | `0x28` | 1 | clone-screen binder for "`playoffround`": stores the object at `x8+0x1d8` and forwards to `f_70004b8eb8` | body read (batch main-009) |
| `0x70004b9a20` | `0x28` | 1 | clone-screen binder for "`position`": stores the object at `x8+0x1f8` and forwards to `f_70004b8eb8` | body read (batch main-009) |
| `0x70004b9ae0` | `0x28` | 1 | clone-screen binder for "`rttsagent`": stores the object at `x8+0x208` and forwards to `f_70004b8eb8` | body read (batch main-009) |
| `0x70004b9b44` | `0x28` | 1 | clone-screen binder for "`rttsamateurgame`": stores the object at `x8+0x218` and forwards to f_7000... | body read (batch main-009) |
| `0x70004b9b9c` | `0x28` | 1 | clone-screen binder for "`rttsgoals`": stores the object at `x8+0x228` and forwards to `f_70004b8eb8` | body read (batch main-009) |
| `0x70004b9bf4` | `0x28` | 1 | clone-screen binder for "`rttsrelationships`": stores the object at `x8+0x288` and forwards to f_70... | body read (batch main-009) |
| `0x70004b9c4c` | `0x28` | 1 | clone-screen binder for "`rttsrewards`": stores the object at `x8+0x298` and forwards to `f_70004b8eb8` | body read (batch main-009) |
| `0x70004b9cc0` | `0x38` | 1 | vtable slot 151: registers the single `RECOMM_STRATEGY` entry (`0x20` bytes, index `0x270`) and tail... | body read (batch main-009) |
| `0x70004b9dac` | `0x23c` | 2 | 164-line helper: gates on `f_70008a78ac`, then calls `f_70004ba010` and `f_7000c9ec84`/`f_70008a7d30` to... | body read (batch main-009) |
| `0x70004b9fe8` | `0x28` | 1 | clone-screen binder for "`selectionbox`": stores the object at `x8+0x2c8` and forwards to `f_70004b8eb8` | body read (batch main-009) |
| `0x70004ba0b4` | `0x3c` | 5 | allocates one byte at `+0x288` and sets a flag | body read (batch 032) |
| `0x70004ba0f0` | `0x3c` | 5 | frees pointer at `+0x288` and clears flag at `+0x290` | body read (batch 032) |
| `0x70004ba62c` | `0x70` | 3 | parses count with atoi then forwards to `f_70004ba4ec` | body read (batch 032) |
| `0x70004ba720` | `0xb0` | 1 | vtable slot 152: writes the uniform rows (`UNIFORM_PANT_NAME`, `UNIFORM_HAT_NAME`,... | body read (batch main-009) |
| `0x70004ba7d0` | `0x3f8` | 1 | 278-line helper for the "`Custom`" case: `f_7000df0e34` setup, then `f_70004ba12c`/`f_70007a3c30` and f... | body read (batch main-009) |
| `0x70004babc8` | `0x70` | 26 | formats a money string: compares `x0` with `0xf0000` and emits "`$%.1fM`" or "`$%dK`" through f_70004... | body read (batch main-009) |
| `0x70004bac38` | `0xe4` | 21 | signed money formatter: picks "`$%.2fM`"/"`-$%.2fM`" or "`$%dK`"/"`-$%dK`" and writes via f_70004... | body read (batch main-009) |
| `0x70004bad1c` | `0x264` | 3 | pitching-line formatter appending "`, %d R`", "`, %d ER`", "`, %d BB`" and "`, %d H`" through f_7... | body read (batch main-009) |
| `0x70004baf80` | `0x26c` | 3 | batting-line formatter appending "`, %d R`", "`, %d HR`", "`, HR`", "`, RBI`" and "`, %d RBI`" th... | body read (batch main-009) |
| `0x70004bb1ec` | `0xec` | 10 | formats a "`%d%s`" ordinal suffix: bounds-checks (`x0`-4) against `0x10` and picks the suffix before... | body read (batch main-009) |
| `0x70004bb2d8` | `0xd8` | 2 | builds a "`%d/%d`" string: calls `f_70004bb884`, then strncpy of the result and finishes with f_700... | body read (batch main-009) |
| `0x70004bb3b0` | `0x4ac` | 223 | big menu switch formatting text with snprintf and atoi | body read (batch 032) |
| `0x70004bb85c` | `0x28` | 1 | clone-screen binder for "`contractoptions`": stores the object at `x8+0x60` and forwards to f_70004... | body read (batch main-009) |
| `0x70004bb8b8` | `0x28` | 1 | clone-screen binder for "`saveutil`": stores the object at `x8+0x2a8` and forwards to `f_70004b8eb8` | body read (batch main-009) |
| `0x70004bb970` | `0xa2c` | 1 | vtable slot 153: stores float/const fields into the attribute object at `+0xcc8` (`ST64[x19+0x64]`) a... | body read (batch main-010) |
| `0x70004bc494` | `0x5c` | 1 | replaces object at `+0x608`, constructing via `f_70004be0e8` | body read (batch 032) |
| `0x70004bc514` | `0x5c` | 1 | decrements refcount at `+0x8` then frees object at `+0x480` | body read (batch 032) |
| `0x70004bc5a0` | `0x1b0` | 0 | parses argument with atoi then applies four setters | body read (batch 032) |
| `0x70004bc770` | `0x114` | 0 | reads RTTSTrainingFocusSelected key and sets focus fields | body read (batch 032) |
| `0x70004bc884` | `0x18` | 0 | calls RTTSTrainingFocusAttrCAPMet helper and returns zero | body read (batch 032) |
| `0x70004bc940` | `0x78` | 0 | parses value with atoi and updates record at `+0x5e0` | body read (batch 032) |
| `0x70004bca5c` | `0x26c` | 0 | RTTS minigame check: calls `f_70006cda04`, stringifies fields with `std::to_string` and frees the tem... | body read (batch main-010) |
| `0x70004bcd00` | `0x74` | 0 | compares the byte at `+0x28` with `0xff`, then calls `f_7000aa6248` and `f_70004c6f30` for a... | body read (batch main-010) |
| `0x70004bcd74` | `0x170` | 0 | parses float with atof and applies it through `f_70007d48bc` | body read (batch 032) |
| `0x70004bcee4` | `0x168` | 0 | parses index with atoi then walks table at `+0xd98` | body read (batch 032) |
| `0x70004be140` | `0x18c` | 0 | `CareerDecisionView` pool builder: reads the pool pointer at `+0x1c8` and makes records via `f_700055b`... | body read (batch main-010) |
| `0x70004be2cc` | `0x60` | 0 | releases object at `+0x308` then memsets the empty record | body read (batch 032) |
| `0x70004be32c` | `0x4c` | 1 | fires the `Exit` event: loads the object at `+0x20` and calls `f_700089e8c4` then `f_700089d4e0` | body read (batch main-010) |
| `0x70004be410` | `0x4c` | 2 | fires the `ExitTrainingFocusSelection` event: loads the object at `+0x20`, calls `f_700089e8c4` with... | body read (batch main-010) |
| `0x70004be4bc` | `0x4c` | 1 | fires the `ExitTrainingFocusResults` event from the object at `+0x20` via `f_700089e8c4`/`f_700089d4e0` | body read (batch main-010) |
| `0x70004be570` | `0x4c` | 1 | fires the `ExitMiniGameSelection` event from the object at `+0x20`, one caller `0x70006c7660` | body read (batch main-010) |
| `0x70004be630` | `0x2f0` | 1 | memsets record then fills it via four option setters | body read (batch 032) |
| `0x70004bea7c` | `0x90` | 0 | looks up a `gift`/`stubs` record with `f_7000a659c0` and copies it to `+0xe8`, else returns 0 | body read (batch main-010) |
| `0x70004beb0c` | `0xbc` | 0 | selects `BottomShade` widget 1 in Selection Box 2 | body read (batch 032) |
| `0x70004bebc8` | `0x94` | 0 | selects `BottomShade` widget 2 in Selection Box 2 | body read (batch 032) |
| `0x70004bec5c` | `0x94` | 0 | selects `BottomShade` widget 3 in Selection Box 2 | body read (batch 032) |
| `0x70004becf0` | `0xb8` | 0 | increments counter at `+0xfc` then refreshes Selection Box 2 | body read (batch 032) |
| `0x70004beda8` | `0x94` | 0 | selects `BottomShade` widget 5 in Selection Box 2 | body read (batch 032) |
| `0x70004bee3c` | `0x94` | 0 | selects `BottomShade` widget 6 in Selection Box 2 | body read (batch 032) |
| `0x70004beed0` | `0x94` | 0 | selects `BottomShade` widget 7 in Selection Box 2 | body read (batch 032) |
| `0x70004bef64` | `0x94` | 0 | selects `BottomShade` widget 8 in Selection Box 2 | body read (batch 032) |
| `0x70004beff8` | `0x94` | 0 | selects `BottomShade` widget 9 in Selection Box 2 | body read (batch 032) |
| `0x70004bf08c` | `0x94` | 0 | selects `BottomShade` widget 10 in Selection Box 2 | body read (batch 032) |
| `0x70004bf120` | `0x94` | 0 | selects `BottomShade` widget 11 in Selection Box 2 | body read (batch 032) |
| `0x70004bf1b4` | `0x94` | 0 | selects `BottomShade` widget 12 in Selection Box 2 | body read (batch 032) |
| `0x70004bf248` | `0x98` | 0 | selects `BottomShade` widget 13 then runs 1603 ops | body read (batch 032) |
| `0x70004bf2e0` | `0x740` | 0 | FE tutorial stepper: reads `+0xa1`, drives `Show`/`Hide` with `Current_Step`/`Total_Steps` and remo... | body read (batch main-010) |
| `0x70004bfa20` | `0x3e4` | 0 | tutorial quit handler: strcmp against `GameModesMain` and tests `exit_dd_on_quit` /... | body read (batch main-010) |
| `0x70004bfe08` | `0x10a4` | 1 | screen input driver: stores the widget at `+0xbb8`/`+0x10`, runs `run_actions` and applies... | body read (batch main-010) |

</details>
<details>
<summary><code>0x70004c0000</code> to <code>0x70004fffff</code> · 280 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| `0x70004c1048` | `0x24` | 0 | destroys node then frees it in vtable slot 1 | body read (batch 032) |
| `0x70004c106c` | `0x34` | 0 | adjusts `-0x8`, destroys, frees, tails `f_70004c10a0` | body read (batch 032) |
| `0x70004c1440` | `0x8c` | 1 | reads vtable slot `+0x20` of `+0x2a0` then strncpy | body read (batch 032) |
| `0x70004c15b4` | `0xd4` | 1 | compares string key then repaints `BottomShade` widget | body read (batch 032) |
| `0x70004c1688` | `0x684` | 15 | tutorial overlay layout: tests the float at `+0xd8` and places the Top/Right/Bottom/Left shade widgets | body read (batch main-010) |
| `0x70004c1d0c` | `0xa4` | 14 | Selection Box 2 handler: loads the widget at `+0x188`, checks it and fires `SelBoxAccept` | body read (batch main-010) |
| `0x70004c1e9c` | `0x224` | 4 | builds the tutorial XML path from the two Frontend/Tutorial format strings into the caller's buffer | body read (batch main-010) |
| `0x70004c51c0` | `0x1b0` | 2 | formats `Hide_%s` with sprintf for a widget and drives the callout through `f_70004c5370` | body read (batch main-010) |
| `0x70004c5370` | `0x176c` | 1 | tutorial callout controller: applies `Show_Callout`/`Hide_Callout` and animates the `TopShade`/... | body read (batch main-010) |
| `0x70004c6adc` | `0xc4` | 1 | clamps the screen index to 1..13, reads the table at `+0x18c` and logs the invalid-input warning | body read (batch main-010) |
| `0x70004c6ba0` | `0x390` | 1 | advances frame counter and opens Leave_Tutorial window | body read (batch 032) |
| `0x70004c6f30` | `0x240` | 4 | opens the tutorial Screen chosen by strcmp (`r_Progress`/`ProfileHub`) and then calls `f_70004c20c0` | body read (batch main-010) |
| `0x70004c7170` | `0x100` | 3 | loads tutorial XML `Frontend/Tutorial/InGame/%s.xml` once, guarded | body read (batch 032) |
| `0x70004c7270` | `0x124` | 2 | opens tutorial XML for ol_RankedPlayNow and pushes dialog | body read (batch 032) |
| `0x70004c7394` | `0x58` | 2 | resets the tutorial fields `+0x104`/`+0xfc`/`+0xd8`/`+0x108` and clears the `Leave_Tutorial` widget at +0... | body read (batch main-010) |
| `0x70004c73ec` | `0x24` | 1 | clears the `Leave_Tutorial` widget at `+0x168` and returns 0 | body read (batch main-010) |
| `0x70004c7550` | `0x13c` | 1 | reads the `exit_dd_on_quit` option (via `f_70004b9754`) and copies its value string with memmove | body read (batch main-010) |
| `0x70004c77bc` | `0x15c` | 0 | builds the `%s_%d` widget name with snprintf, stores the index at `+0xf0` and calls `f_70004c1e9c` | body read (batch main-010) |
| `0x70004c7918` | `0xa8` | 0 | matches a node name against `Leave_Tutorial` with strlen/memcmp and clears the widget at `+0x168` | body read (batch main-010) |
| `0x70004c7ab0` | `0x54` | 1 | searches list at `+0x210` by 32-bit key, frees node | body read (batch 032) |
| `0x70004c7b48` | 0xc | 0 | returns the class-name pointer at `+0xb61` (`ol_Tutorial`) | body read (batch main-010) |
| `0x70004c7b54` | 0xc | 0 | returns the `ol_Tutorial` class-name pointer at `+0xb61` from vtable `0x700217e5f0` slot 4 | body read (batch main-010) |
| `0x70004c8040` | `0x110` | 338 | tree lookup comparing keys with memcmp | body read (batch 032) |
| `0x70004c8150` | `0x198` | 169 | tree insert or lookup using memcmp comparisons | body read (batch 032) |
| `0x70004c8880` | `0x1e4` | 2 | rebalances tree with memmove then inserts via `f_70004c8a64` | body read (batch 032) |
| `0x70004c8a64` | `0x21c` | 4 | copies `0x18`-byte node fields and rebalances with memmove | body read (batch 032) |
| `0x70004c8f78` | `0x18` | 3 | throws the `vector` length_error through `f_700000e650` for the container at `+0x4c0` | body read (batch main-010) |
| `0x70004c933c` | `0x14` | 2 | throws the `vector` length_error at `+0x4c0` and then tails `f_70004c9350` | body read (batch main-010) |
| `0x70004c9480` | `0x5c` | 2 | replaces object at `+0xcb0` via `f_70004cb934` Random | body read (batch 032) |
| `0x70004c9500` | `0x60` | 2 | decrements refcount then frees object at `+0xda0` | body read (batch 032) |
| `0x70004c9560` | `0x10` | 0 | tail-calls `f_70004c9570`, the `MUGSHOT_NPC_INDEX` attribute writer | body read (batch main-010) |
| `0x70004c9570` | `0xa94` | 1 | vtable slot 154: writes the phone/name attributes (`PHONE_POSITION`, `NAME`, `STYLE`, `TITLE`) at... | body read (batch main-010) |
| `0x70004ca004` | `0x24` | 0 | forwards to `f_70004ca028`, the mInit.maxModulationDests attribute writer | body read (batch main-010) |
| `0x70004ca028` | `0x804` | 1 | writes the `mInit.maxModulationDests.`NN keys, formatting the index with the `:%02d` pattern | body read (batch main-010) |
| `0x70004ca954` | `0x50` | 0 | parses attribute text with atoi and stores result | body read (batch 032) |
| `0x70004ca9a4` | `0x50` | 0 | parses attribute with atoi and sets byte `+0x172` | body read (batch 032) |
| `0x70004caa04` | `0x40` | 0 | frees buffer at `+0x148` and clears count `+0x140` | body read (batch 032) |
| `0x70004caa74` | `0x48` | 0 | converts attribute text with atoi and stores it | body read (batch 032) |
| `0x70004caabc` | `0x18c` | 0 | reads mode at `+0x30`, dispatches five setter helpers | body read (batch 032) |
| `0x70004cad60` | `0x6c` | 0 | parses attribute with atoi, skipping when zero | body read (batch 032) |
| `0x70004cb210` | `0xf0` | 0 | creates element via `f_700088fec0`, parses id with atoi | body read (batch 032) |
| `0x70004cb39c` | `0xc0` | 0 | copies name into buffer when `+0x4ac` is set | body read (batch 032) |
| `0x70004cb494` | `0x54` | 0 | parses attribute with atoi and applies it | body read (batch 032) |
| `0x70004cb4e8` | `0x58` | 0 | tests the `SHM_personality` lookup against the `0x3e000+0xa82` range and calls `f_70004c7270` | body read (batch main-010) |
| `0x70004cb5b4` | `0xe0` | 0 | plays tutorial movie chosen by atoi index via `f_7000892ae0` | body read (batch 032) |
| `0x70004cb694` | `0x10c` | 0 | copies movie path with strcpy and starts playback | body read (batch 032) |
| `0x70004cb850` | `0x90` | 0 | reads the pad button mask at `+0xd` (bit 5) and drives the `ConfirmPressed` widget | body read (batch main-010) |
| `0x70004cb934` | `0x178` | 1 | initialises a name record: count at `+0x8`, flag at `+0x174`, and fills the names from `Joanna`/`Random` | body read (batch main-010) |
| `0x70004cbaac` | `0x118` | 0 | clears flag `+0x4ac` then appends text with memmove | body read (batch 032) |
| `0x70004cbbc4` | `0x118` | 1 | same clear-and-append path, tails `f_70004cbcdc` | body read (batch 032) |
| `0x70004cbcdc` | `0x6c` | 2 | vtable destructor releasing object at `+0x158`, tails `f_70008a6f34` | body read (batch 032) |
| `0x70004cc304` | `0xa0` | 1 | shows the selection UI: fires `ShowSelections`/`ChangeStyle` through `f_700089e8c4` and `f_700089c720` | body read (batch main-010) |
| `0x70004cc3a4` | `0x5c` | 1 | hides the `ShowBoost` widget when the `+0x170` flag is clear | body read (batch main-010) |
| `0x70004cc400` | `0x2c` | 6 | hides the `Exit` widget (name at `+0x40`) when the `+0x170` flag is clear | body read (batch main-010) |
| `0x70004cc464` | `0x100` | 2 | movie playback control: copies the `PlayMovie`/`PlayMovieBkgd` names and toggles those widgets | body read (batch main-010) |
| `0x70004cc564` | `0x2c` | 2 | stops playback: hides the `StopMovie` widget at offset `+0xff` when `+0x8b4` is clear | body read (batch main-010) |
| `0x70004ccd10` | `0x10` | 0 | tail-calls `f_70004ccd20`, which writes the `SUCCESSFUL_GOALS_PERCENTAGE` attribute | body read (batch main-010) |
| `0x70004ccd20` | `0x264` | 1 | vtable slot 155: writes the goal attributes (`NUM_SUCCESSFUL_GOALS`, `GOAL_SLOT_STATE`) into the... | body read (batch main-010) |
| `0x70004ccf84` | `0x724` | 1 | slot 8: writes the `UserSelectedGoals` attribute block, formatting percentages through `f_70004ce4e4`... | body read (batch main-010) |
| `0x70004cd7c4` | `0x4c` | 2 | fires the `ExitGoalSelection` event from the object at `+0x600` via `f_700089e8c4`/`f_700089d4e0` | body read (batch main-010) |
| `0x70004cdc74` | 0xc | 0 | returns the `UserSelectedGoals` class-name pointer at `+0x603` | body read (batch main-010) |
| `0x70004cdfe4` | `0x14` | 4 | throws the `vector` length_error for the container at `+0x4c0`, then tails `f_70004cdff8` | body read (batch main-010) |
| `0x70004ce200` | `0x10` | 0 | tail-calls `f_70004ce210`, which writes the `PROGRESS_VALUE_STR` attribute | body read (batch main-010) |
| `0x70004ce210` | `0x2d4` | 1 | vtable slot 156: copies the goal descriptor at `+0xd20` (`NUM_GOALS`, `NUM_REWARDS`, `GAMES_LEFT`)... | body read (batch main-010) |
| `0x70004ce4e4` | `0x8f0` | 1 | slot 8: writes the RTTS_Goals attribute block, formatting the progress with `%d%%` via snprintf | body read (batch main-010) |
| `0x70004cf9cc` | 0xc | 0 | returns the `RTTS_Goals` class-name pointer at `+0xc1f` | body read (batch main-010) |
| `0x70004d0770` | `0x9a0` | 1 | builds a coloured text line from the ^c%d^The ^c%d^%1 format and joins it with `%s`. `%s` | body read (batch main-010) |
| `0x70004d1110` | `0x1380` | 2 | transaction description builder: composes names with `(%s %s)` and appends them through `f_70004811f0` | body read (batch main-010) |
| `0x70004d252c` | `0x28` | 1 | registers the `transactions` display text: stores the object at `+0x2d8` and forwards the string to... | body read (batch main-010) |
| `0x70004d2584` | `0x28` | 1 | registers the `injury` display text: stores the object at `+0x118` and forwards the string to f_700... | body read (batch main-010) |
| `0x70004d262c` | `0x28` | 1 | registers the `waivers` display text: stores the object at `+0x2e8` and forwards the string to f_70... | body read (batch main-010) |
| `0x70004d2684` | `0x28` | 1 | registers the `injuryduration` display text: stores the object at `+0x108` and forwards the string... | body read (batch main-010) |
| `0x70004d274c` | `0x12c` | 2 | formats a date/time with snprintf using the `%.2d%s%.2d%s%.2d %s` pattern | body read (batch main-010) |
| `0x70004d2878` | `0x28` | 1 | registers the `controller` display text: stores the object at `+0x70` and forwards the string to f_... | body read (batch main-010) |
| `0x70004d28d0` | `0x28` | 1 | registers the `difficulty` display text: stores the object at `+0x90` and forwards the string to f_... | body read (batch main-010) |
| `0x70004d28f8` | `0x28` | 1 | registers the `gameinprogresssituation` display text at `+0xc8` and forwards it to `f_70004b8eb8` | body read (batch main-010) |
| `0x70004d2950` | `0x28` | 1 | registers the `gameresult` display text at `+0xd8` and forwards it to `f_70004b8eb8` | body read (batch main-010) |
| `0x70004d29ac` | `0x28` | 1 | registers the `leagueleaders` display text at `+0x128` and forwards it to `f_70004b8eb8` | body read (batch main-010) |
| `0x70004d2a04` | `0x28` | 1 | registers the `options` display text at `+0x178` and forwards it to `f_70004b8eb8` | body read (batch main-010) |
| `0x70004d2a5c` | `0x28` | 1 | registers the `perpitchstats` display text at `+0x188` and forwards it to `f_70004b8eb8` | body read (batch main-010) |
| `0x70004d2a84` | `0x28` | 1 | registers the `playresult` display text at `+0x1e8` and forwards it to `f_70004b8eb8` | body read (batch main-010) |
| `0x70004d2adc` | `0x28` | 1 | registers the `rttshighlightsmilestones` display text at `+0x238` and forwards it to `f_70004b8eb8` | body read (batch main-010) |
| `0x70004d2b38` | `0x28` | 1 | registers the `rttshighlightssituations` display text at `+0x248` and forwards it to `f_70004b8eb8` | body read (batch main-010) |
| `0x70004d2bc4` | `0x28` | 1 | registers the `rttsmilestonecategory` display text at `+0x258` and forwards it to `f_70004b8eb8` | body read (batch main-010) |
| `0x70004d2bec` | `0x28` | 1 | registers the `rttspitchgrades` display text at `+0x268` and forwards it to `f_70004b8eb8` | body read (batch main-010) |
| `0x70004d2c44` | `0x28` | 1 | registers the `rttsquest` display text at `+0x278` and forwards it to `f_70004b8eb8` | body read (batch main-010) |
| `0x70004d2ca0` | `0x28` | 1 | registers the `seasonawards` display text at `+0x2b8` and forwards it to `f_70004b8eb8` | body read (batch main-010) |
| `0x70004d2e6c` | `0x54` | 1 | builds the save file name: calls `f_7000d749f0`, reads the id at `+0xf98` and formats it with the... | body read (batch main-010) |
| `0x70004d2ec0` | `0x640` | 3 | composes a two-name description with the `%s and %s %s` pattern, falling back to the `EMPTY` text | body read (batch main-010) |
| `0x70004d3c18` | `0xb4` | 1 | sets the `HelpDescription` text: reads the widget at `+0x38` and pushes the string through `f_700089`... | body read (batch main-010) |
| `0x70004d3fb8` | `0x28` | 0 | passes this`+0xe48` with flag 1 to `f_70004811d4` (`HitZone` toggle) and returns 0 | body read (batch main-011) |
| `0x70004d45a0` | `0x10` | 0 | 9-line tail-call thunk into `f_70004d45b0`, the `ATTRIBUTE_ORIG_VALUE` table writer | body read (batch main-011) |
| `0x70004d45b0` | `0x70c` | 1 | player attribute table (slot 158): fills the entries and zeroes `+0x6c8`/`+0x6e8`, then tail-calls f_... | body read (batch main-011) |
| `0x70004d4cbc` | `0x24` | 0 | vtable slot 8 wrapper: calls `f_70004d4ce0`, the Arena matchup panel builder | body read (batch main-011) |
| `0x70004d4ce0` | `0xf20` | 1 | large Arena matchup panel builder (slot 9): starts with `f_7000df0e34` and reads the `arena_player`... | body read (batch main-011) |
| `0x70004d5d44` | `0x198` | 2 | constructs `HitZone` panel: memset, `f_70004d65a4`, `f_70007d52bc` | body read (batch 033) |
| `0x70004d5edc` | `0x1a8` | 1 | constructs `HitZone` with operator new, `f_70004d65a4`, `f_700183a6f4` | body read (batch 033) |
| `0x70004d65a4` | `0x1f0` | 5 | clears the card fields `+0xa9`/`+0x83`/`+0x34d` and fills the `+0x34b` text buffer with memset/strncpy | body read (batch main-011) |
| `0x70004d6880` | `0x508` | 1 | builds a coloured "`^c%d^`" label from the `+0xa0` player, returning early when `+0xa0` is null | body read (batch main-011) |
| `0x70004d7550` | `0x180` | 3 | `PlayerCard` rebuild: frees the old card, runs `f_70004d65a4` and `f_70004dc620`, then tails `f_70007ddf00` | body read (batch main-011) |
| `0x70004d76d0` | `0x1a0` | 62 | 62-caller `PlayerCard` variant: frees, calls `f_70004d65a4` then `f_70004dc7e0`, and returns without... | body read (batch main-011) |
| `0x70004d7870` | `0x1b8` | 3 | third `PlayerCard` variant: runs `f_70004d65a4` then `f_70004dc9ac`, allocating the new card with ope... | body read (batch main-011) |
| `0x70004d7a28` | 0xc | 0 | vtable slot 4: returns the `PlayerCard` name pointer at this`+0xd36` | body read (batch main-011) |
| `0x70004d7a58` | 0x4 | 0 | deleting destructor: tail-calls operator delete on this (4-byte body) | body read (batch main-011) |
| `0x70004d7b88` | `0x28` | 0 | twin of `0x70004d3fb8`: same this`+0xe48` flag-1 call to `f_70004811d4` (`HitZone`), returns 0 | body read (batch main-011) |
| `0x70004d7bb0` | `0x150` | 0 | `PlayerCardTab` handler: gates on the `+0x493` byte (<2) and the `+0x26` &`0x3f` code, default return 2 | body read (batch main-011) |
| `0x70004d7d00` | `0x14c` | 0 | twin of `0x70004d7bb0` without the trap site: same `PlayerCardTab` `+0x493`/`+0x26` gate, default 2 | body read (batch main-011) |
| `0x70004d7e4c` | `0x1a4` | 0 | `PlayerCardTab` text handler: needs a non-null string, parses it with atoi and runs the tab-update... | body read (batch main-011) |
| `0x70004d80f0` | `0x2bc` | 0 | picks the attribute page: tests (`LD32[x1+0x26]` & `0x3f`) == `0x1c` and stores the choice at `+0x496` | body read (batch main-011) |
| `0x70004d83ac` | `0x120` | 0 | stat-page name matcher: strcmp against the "`Position Player Stats`"/"`Pitcher Stats`"/RG variant... | body read (batch main-011) |
| `0x70004d86d0` | `0x10` | 0 | tail-call thunk into `f_70004d86e0`, the `ATTRIBUTE_CATEGORY_IDX` table writer | body read (batch main-011) |
| `0x70004d86e0` | `0x82c` | 1 | attribute table slot 159: writes the entries and zeroes `+0x7c8`/`+0x7e8`/`+0x808`, then tail-calls f_7... | body read (batch main-011) |
| `0x70004d8f0c` | `0x24` | 0 | PlayerCard_Old vtable slot 8 wrapper: calls `f_70004d8f30`, the Arena matchup builder | body read (batch main-011) |
| `0x70004d8f30` | `0x12d0` | 1 | PlayerCard_Old Arena matchup builder (slot 9): 1205 ops elided, three trap sites and three indire... | body read (batch main-011) |
| `0x70004da30c` | `0x84` | 1 | copies the `+0x98` tab byte while formatting the text at this`+0xbee` against the `+0x500` list | body read (batch main-011) |
| `0x70004da390` | `0x180` | 2 | constructs `PlayerCardTab` panel: memset, `f_70004db000`, `f_70007d52bc` | body read (batch 033) |
| `0x70004da510` | `0x180` | 1 | constructs `PlayerCardTab` with operator new and `f_70004db000` | body read (batch 033) |
| `0x70004da6fc` | `0xf4` | 0 | slot 6 refresh: tests `+0x493` and reads `+0x48a` before calling `f_70004da7f0` with the `+0x500` list | body read (batch main-011) |
| `0x70004da7f0` | `0xd0` | 4 | writes the `+0xe48` selection through `f_7000480db0` over the `+0x500` list, then tails the stat-page b... | body read (batch main-011) |
| `0x70004da934` | `0x6cc` | 1 | rebuilds the available-tab name list at `+0x48a` and clears the `+0x493` state byte | body read (batch main-011) |
| `0x70004db000` | `0x250` | 5 | copies the `PlayerCardTab` header: reads `+0x493`/`+0x98`, then memset/strncpy from the `+0x500` list | body read (batch main-011) |
| `0x70004db250` | `0x4d4` | 2 | builds the `PreGame` lineup / `SelectStarter` page, gated on the `+0xa8` byte and the `+0xa0` card | body read (batch main-011) |
| `0x70004db820` | `0x4f0` | 1 | twin of `0x70004d6880`: coloured "`^c%d^`" label from the `+0xa0` player with the same null early-out | body read (batch main-011) |
| `0x70004dc40c` | `0x214` | 1 | maps the current stat category onto the season stat page names and stores the result byte at `+0xad` | body read (batch main-011) |
| `0x70004dc620` | `0x1c0` | 1 | PlayerCard_Old loader: strcmp on `ProfileHub`/`cbp_LoadOut`, frees the old card, calls `f_70004db0`... | body read (batch main-011) |
| `0x70004dc7e0` | `0x1cc` | 1 | PlayerCard_Old variant gated first on `f_7000aa60e4`, then loading through `ProfileHub`/... | body read (batch main-011) |
| `0x70004dc9ac` | `0x1dc` | 1 | PlayerCard_Old variant that allocates the new card with operator new before calling `f_70004db000` | body read (batch main-011) |
| `0x70004dcb88` | 0xc | 0 | vtable slot 4 of `PlayerCard_Old`: returns the name pointer at this`+0xc7f` | body read (batch main-011) |
| `0x70004dcbb8` | 0x4 | 0 | deleting destructor of vtable `0x700217f1e8`: tail-calls operator delete | body read (batch main-011) |
| `0x70004dcce8` | `0x174` | 3 | creates the cycling-help widget: `f_70004d3f54`, `f_70004dd4c8`, operator new[] for the text array, t... | body read (batch main-011) |
| `0x70004dd5a8` | 0x4 | 0 | deleting destructor of vtable `0x700217f298`: tail-calls operator delete | body read (batch main-011) |
| `0x70004dd770` | `0xb0` | 0 | queries Road to the Show save then calls `f_70004de290` | body read (batch 033) |
| `0x70004dd9b4` | `0x34` | 0 | `SaveUtil` slot 6: calls `f_70007df4cc`, dispatches the `+0x68` virtual and zeroes the state word at `+0xc8` | body read (batch main-011) |
| `0x70004dd9e8` | `0x78` | 0 | slot 7 mirror: calls `f_70007df4d0` and the `+0x70` virtual, then clears `+0xcc` and `+0xc8` | body read (batch main-011) |
| `0x70004dda60` | `0x25c` | 10 | `SaveUtil` helper for 10 callers: resolves this or the singleton at `+0xf18` and runs `f_70007e09c0`/f_... | body read (batch main-011) |
| `0x70004ddce0` | `0xf0` | 0 | tests the mode string against `ROAD TO THE SHOW`/`FRANCHISE`/`POSTSEASON` and returns a truth value | body read (batch main-011) |
| `0x70004dddd0` | `0x78` | 0 | queries Road to the Show flag via `f_7000d74ba4` and `f_70004ddffc` | body read (batch 033) |
| `0x70004dde54` | `0xec` | 10 | `SaveUtil` name dispatcher for 10 callers: resolves this via the `+0xf18` singleton and runs the name... | body read (batch main-011) |
| `0x70004ddffc` | `0x1dc` | 2 | maps a mode name (`SEASON`, `ROAD TO THE SHOW`, `FRANCHISE`, `POSTSEASON`, `ROSTER`, `AI_SLIDERS`... | body read (batch main-011) |
| `0x70004de1d8` | `0x60` | 0 | `SaveUtil` slot 11: gates on `f_7000d74ba4` and returns 1 on its fast path after `f_7000d76790` | body read (batch main-011) |
| `0x70004de238` | `0x58` | 0 | slot 12: same `f_7000d74ba4` check, then runs `f_7000d76790` with selector 2 and `x1` = 0 | body read (batch main-011) |
| `0x70004de5e0` | `0x10` | 0 | tail-call thunk into `f_70004de5f0`, the `IS_DELETE_MODE` file-entry writer | body read (batch main-011) |
| `0x70004de5f0` | `0x150` | 1 | file entry slot 160: writes the `MODE_INX`/`IS_DELETE_MODE`/`FILE_`* descriptor, zeroes `+0x118`/+0... | body read (batch main-011) |
| `0x70004de740` | `0x24` | 0 | vtable `0x700217f490` slot 6 wrapper that calls `f_70004de764`, the strcmp name lookup | body read (batch main-011) |
| `0x70004deda8` | 0xc | 0 | vtable slot 4 of `SaveUtil` (`0x700217f3f8`): returns the label pointer at this`+0x7a6` | body read (batch main-011) |
| `0x70004dedd8` | 0x4 | 0 | deleting destructor of vtable `0x700217f510`: tail-calls operator delete | body read (batch main-011) |
| `0x70004deec8` | 0x4 | 0 | deleting destructor of vtable `0x700217f550`: tail-calls operator delete | body read (batch main-011) |
| `0x70004df8d0` | `0x228` | 0 | progress-popup controller: shows and hides the popup and runs the thread-local init `f_7001c1fc00`... | body read (batch main-011) |
| `0x70004dfaf8` | `0x160` | 4 | queues a save-data operation: touches `+0x19f10`/`+0x19d58`, allocates a task and calls `f_7000d7e620` | body read (batch main-011) |
| `0x70004dfc58` | `0xa8` | 1 | `SaveUtil` teardown body: installs the vtable from `+0xaa0`, releases the `+0xa98` list and tails f_700... | body read (batch main-011) |
| `0x70004dfd30` | `0x254` | 0 | formats a save file's size ("`%d bytes`", "`%0.2f KB`", "`%0.2f MB`") and its ctime timestamp int... | body read (batch main-011) |
| `0x70004e0958` | 0xc | 0 | vtable slot 4 of `0x700217f7f0`: returns the label pointer at this`+0x7a6` | body read (batch main-011) |
| `0x70004e0988` | 0x4 | 0 | deleting destructor of vtable `0x700217f880`: tail-calls operator delete | body read (batch main-011) |
| `0x70004e0ab8` | 0x4 | 0 | deleting destructor of vtable `0x700217f8e8`: tail-calls operator delete | body read (batch main-011) |
| `0x70004e1490` | `0x70` | 0 | looks up `TeamTab` in the `+0x98` table and masks the found entry's `+0x26` word with `0x3f` | body read (batch main-011) |
| `0x70004e1510` | `0x310` | 0 | bullpen pitcher-removal handler gated on the `+0x9e0` flag; walks the `+0x5e0` list and calls f_7000d... | body read (batch main-011) |
| `0x70004e1984` | `0xe4` | 0 | checks the `+0xbd04` flag and raises the `SimManagerExitScreen` confirm when it is set | body read (batch main-011) |
| `0x70004e20c0` | `0x484` | 0 | in-game management menu: builds `Pinch Hitter`/`Pitching Change`/`Simulate to End of Game` entrie... | body read (batch main-011) |
| `0x70004e2808` | `0x134` | 1 | resolves a lineup slot by strcmp (`BATTER`/`PITCHER`/`BENCH`/`BULLPEN`/`LINEUP`) and returns the... | body read (batch main-011) |
| `0x70004e293c` | `0x1bc` | 0 | defensive-substitution validation: strcmp `DefensiveSub`, then reports the cannot-be-replaced tex... | body read (batch main-011) |
| `0x70004e2af8` | `0xc8` | 0 | resolves position name via `f_70004e712c`, default `NONE` | body read (batch 033) |
| `0x70004e2bd0` | `0xe4` | 0 | selects `PlayerCard` widget by kind 2, calls `f_70004d7550`/`f_70004d76d0` | body read (batch 033) |
| `0x70004e2cb4` | `0x4c` | 0 | opens `BoxScore` panel, reads `LD32[+0xc]` of handle `+0xda0` | body read (batch 033) |
| `0x70004e2d50` | `0x10` | 0 | tail-call thunk into `f_70004e2d60`, the `PLAYER_IN_ORDER` lineup table writer | body read (batch main-011) |
| `0x70004e2d60` | `0x5c8` | 1 | lineup table slot 161: fills `PLAYER_AT_POS`/`PLAYER_IN_ORDER` entries at `+0x5e8` and zeroes `+0x52`... | body read (batch main-011) |
| `0x70004e3328` | `0x24` | 0 | vtable slot 8 of `SportscastManager`: wrapper that calls `f_70004e334c` | body read (batch main-011) |
| `0x70004e438c` | `0xb4` | 0 | map-mode dispatcher: modes 3 and 2 run the `SimManagerExitScreen` and `GameOver` paths and return 1 | body read (batch main-011) |
| `0x70004e4440` | `0x44` | 1 | `SportscastManager` base destructor: installs the vtable from `+0xbc8`, releases the `+0xa0` child, tai... | body read (batch main-011) |
| `0x70004e44a8` | `0x348` | 0 | slot 6 setup: stores itself into the `+0xbb8` slot, links the manager at `+0x9d0` and zeroes `+0xd4` | body read (batch main-011) |
| `0x70004e4b6c` | `0x248` | 0 | runner animation step: sprintf `AnimateRunner_%d`, compares the `+0xec` index with the `+0xbcfe` tabl... | body read (batch main-011) |
| `0x70004e5000` | `0x900` | 5 | inning-over update: sprintf's the text and calls `f_7000886f2c`/`f_700088717c` to advance the half-in... | body read (batch main-011) |
| `0x70004e70d4` | `0x58` | 1 | mode switch: stores the new mode at `+0xa8`, zeroes `+0xcc`, calls `f_70004e5cf4` and re-textures the... | body read (batch main-011) |
| `0x70004e712c` | `0x9ec` | 2 | index dispatcher for `x1` up to `0x25`: picks the `game_mode` label (`Franchise`, `RTTS`, `Other`) an... | body read (batch main-011) |
| `0x70004e7be4` | `0x220` | 2 | game-over handler: tests the `+0x6c0` clock state and the `+0x44` byte, then runs the `GameOver` sequ... | body read (batch main-011) |
| `0x70004e7e04` | `0x6ac` | 2 | play-result line builder: picks `Single`/`Runner Out`/N Runs from the `+0x788` result code and form... | body read (batch main-011) |
| `0x70004e8604` | 0xc | 0 | vtable slot 4 of `SportscastManager`: returns the label pointer at this`+0xb2e` | body read (batch main-011) |
| `0x70004e8634` | 0x4 | 0 | deleting destructor of vtable `0x700217fef0`: tail-calls operator delete | body read (batch main-011) |
| `0x70004e8764` | 0x4 | 0 | deleting destructor of vtable `0x700217ff58`: tail-calls operator delete | body read (batch main-011) |
| `0x70004e8784` | `0x90` | 0 | box-score refresh: compares the `+0xb18` counter with `+0xc64` and rebuilds the panel via `f_70004eb76`... | body read (batch main-011) |
| `0x70004e9be0` | `0x1878` | 1 | at-bat summary builder: formats the "`^c%d^%s, %s`" and "`^c%d^ (%s, %d-%d)`" text, 1492 ops elided | body read (batch main-011) |
| `0x70004eb4b4` | `0xe8` | 3 | `BoxScore` widget factory: gates on `f_7000aa60e4`, allocates the widget, calls `f_70004eee14` and tail... | body read (batch main-011) |
| `0x70004eb59c` | `0xc4` | 1 | variant factory reached through `+0x10`: builds the `BoxScore` widget with the name at `x1+0xf2` | body read (batch main-011) |
| `0x70004eb660` | `0x100` | 1 | third `BoxScore` factory: `f_7000aa60e4` gate, then `f_70004eee14` and tail `f_70007ddf00`, one trap site | body read (batch main-011) |
| `0x70004eb760` | `0x1290` | 1 | attribute display builder: walks the equipment attribute values and formats "`^c%d^%d`" into the... | body read (batch main-011) |
| `0x70004ec9f0` | `0x1594` | 1 | sibling sportscast builder: the same `"^c%d^"` formats over string pairs, ending with a call to f_7... | body read (batch main-011) |
| `0x70004ee0f0` | `0x114` | 1 | reads the list at `+0xda0` and formats a float with %1.2f | body read (batch 034) |
| `0x70004ee204` | `0x47c` | 1 | formats two floats with %1.2f then hands off to `f_70004ee8ac` | body read (batch 034) |
| `0x70004ee680` | `0x10` | 0 | tail-call thunk into `f_70004ee690`, the `SHOWDATE_TAB` line-score writer | body read (batch main-011) |
| `0x70004ee690` | `0x1f8` | 1 | line-score table slot 162: fills the `IS_DIVIDER`/`TEXT`/`COL_TEXT` rows at `+0x830`, zeroes `+0x1e8`... | body read (batch main-011) |
| `0x70004ee888` | `0x24` | 0 | vtable slot 8 of `BoxScore`: wrapper that calls `f_70004ee8ac` | body read (batch main-011) |
| `0x70004eef44` | `0x6c` | 0 | `BoxScore` slot 6: when the `+0x9c` flag is set runs `f_7000ab1b14`, otherwise `f_7000ab0188`; three trap... | body read (batch main-011) |
| `0x70004eefb0` | `0x160` | 0 | `BoxScore` slot 7 teardown: clears `+0x9d`/`+0x9a` and the `+0xb30` flag, saves `+0xb18`, then the DLViewed... | body read (batch main-011) |
| `0x70004ef134` | 0xc | 0 | vtable slot 4 of `BoxScore`: returns the label pointer at this`+0xf2` | body read (batch main-011) |
| `0x70004ef164` | 0x4 | 0 | deleting destructor of vtable `0x70021800d8`: tail-calls operator delete | body read (batch main-011) |
| `0x70004ef294` | `0x25c` | 2 | builds a help popup: 8-byte operator new, resolves the "`Help`" asset through the `AssetBinder`, fo... | body read (batch main-012) |
| `0x70004ef9d4` | `0x54` | 3 | applies or clears the help override: guards null `x1`, offsets the name by `+0xfff`/`+0xced`, calls f_7... | body read (batch main-012) |
| `0x70004efa80` | `0x10` | 0 | trampoline that tail-calls `f_70004efa90`, the `TEXTURETEMPLATE_TAB` overlay builder | body read (batch main-012) |
| `0x70004efa90` | `0xd0` | 1 | fills the `TEXTURETEMPLATE_TAB` rows (list node `+0x18`/`+0x28`) and tail-calls the UI list builder f... | body read (batch main-012) |
| `0x70004efb60` | `0x400` | 0 | serialises the RTTS `TeamAssociation` record: indexes the `+0x98` byte table by the `+0xb6` selector,... | body read (batch main-012) |
| `0x70004f08e4` | `0x9c` | 0 | guarded static init: acquire, register via `f_70005485d0`, release | body read (batch 034) |
| `0x70004f0980` | `0x98` | 0 | guarded static init of a second list via `f_70005485d0` | body read (batch 034) |
| `0x70004f0bd0` | `0x2c` | 0 | `BootFlowConfig` slot 6: runs `f_70007df4cc` and, when the `+0x990` byte is clear, tails `f_70007b01c0` | body read (batch main-012) |
| `0x70004f0c00` | `0x514` | 1 | reads the first-boot answers (`favorite_team`, `gameplay_style`, `difficulty`,... | body read (batch main-012) |
| `0x70004f1114` | `0x564` | 2 | `BootFlowConfig` activation path (pause menu activated): resolves the `+0xf18` object and runs the wi... | body read (batch main-012) |
| `0x70004f1678` | `0x170` | 2 | pause-menu-deactivated path: applies the team and difficulty settings and saves the defaults | body read (batch main-012) |
| `0x70004f17e8` | `0x24` | 0 | `BootFlowConfig` slot 8: forwards to its own builder `f_70004f180c` | body read (batch main-012) |
| `0x70004f1a14` | 0xc | 0 | returns the widget name pointer `x0+0xb42` (`BootFlowConfig` slot 4) | body read (batch main-012) |
| `0x70004f1a44` | 0x4 | 0 | operator-delete thunk (vtable `0x7002180400` slot 1): tails `f_70005b19d0` so the storage is freed | body read (batch main-012) |
| `0x70004f1c20` | `0x98` | 0 | drives the `TOKEN_PROGRESS_FILL` bar: reads the `+0x918` count and `+0xf7a` flag, calls `f_700044018c`... | body read (batch main-012) |
| `0x70004f1cb8` | `0x1c4` | 0 | plays the token-earned tally: caches `TOKEN_PROGRESS_FILL`/`TOKEN_PROGRESS_END` and runs the... | body read (batch main-012) |
| `0x70004f1f60` | `0x10` | 0 | trampoline to `f_70004f1f70`, the `SHOW_TOKENS_TALLY_PREV` row builder | body read (batch main-012) |
| `0x70004f1f70` | `0x474` | 1 | fills the points/tokens tally panel rows (`0x480`-byte block, slot 164) and tails the UI list build... | body read (batch main-012) |
| `0x70004f23e4` | `0x24` | 0 | `PostGameProgression` slot 8: forwards to its own builder `f_70004f2408` | body read (batch main-012) |
| `0x70004f2b28` | `0x100` | 1 | renders a percentage label: formats the "`%d%%`" text with sprintf and hands it to the row via f_... | body read (batch main-012) |
| `0x70004f2c6c` | `0x114` | 0 | `PostGameProgression` refresh (slot 6): calls `f_70007df4cc` then the line builders `f_70004f2d80` and... | body read (batch main-012) |
| `0x70004f2d80` | `0x3a4` | 1 | builds one post-game comparison line ("`%d for %d`"): clears the `+0xa5`/`+0x100` bytes and formats b... | body read (batch main-012) |
| `0x70004f3124` | `0x254` | 1 | builds the innings-pitched line ("`%d.%d IP`"): clears `+0xa3`/`+0x2a5`/`+0x3a5` then formats the outs-... | body read (batch main-012) |
| `0x70004f33c8` | 0xc | 0 | returns the widget name pointer `x0+0xad8` (`PostGameProgression` slot 4) | body read (batch main-012) |
| `0x70004f33f8` | 0x4 | 0 | operator-delete thunk (vtable `0x7002180548` slot 1): tails `f_70005b19d0` | body read (batch main-012) |
| `0x70004f3530` | `0x640` | 0 | builds the box-score lines: walks the `+0x98` list and adds each row via `AddBattingListItem` /... | body read (batch main-012) |
| `0x70004f3b70` | `0x10` | 1 | trampoline to `f_70004f3b80`, the `PITCHING_LIST_TYPE` row builder | body read (batch main-012) |
| `0x70004f3b80` | `0xe4` | 1 | fills the pitching stat rows (`x11` = 1, `0xc0` bytes at `+0xe80`) with `PITCHING_LABEL`/... | body read (batch main-012) |
| `0x70004f3c64` | `0x30` | 0 | `AmateurGameStats` slot 6: caches the list bounds (`+0x98` to `+0xa0`, `+0xb0` to `+0xb8`) and calls f_7000... | body read (batch main-012) |
| `0x70004f3ca8` | `0x24` | 0 | `AmateurGameStats` slot 8: forwards to its own stat-table builder `f_70004f3ccc` | body read (batch main-012) |
| `0x70004f3ccc` | `0x444` | 1 | `AmateurGameStats` slot 9: lays out the stat table rows (`f_7000df0e34`/`f_7000df0aa0`) and formats the... | body read (batch main-012) |
| `0x70004f4230` | 0xc | 0 | returns the widget name pointer `x0+0x7d` (`AmateurGameStats` slot 4) | body read (batch main-012) |
| `0x70004f4260` | 0x4 | 0 | operator-delete thunk (vtable `0x7002180630` slot 1): tails `f_70005b19d0` | body read (batch main-012) |
| `0x70004f4390` | `0x14` | 1 | `std::vector` growth guard: raises length_error for the oversized request at `x0+0x4c0` then tails f_... | body read (batch main-012) |
| `0x70004f44a0` | `0x10` | 0 | trampoline to `f_70004f44b0`, the `TEAM_LIST_COUNT` row builder | body read (batch main-012) |
| `0x70004f44b0` | `0xb8` | 1 | fills the team list rows (`x11` = 3, `0x80` bytes at `+0xf30`) with `TEAM`/`COLLEGE_INDEX` and tails f_... | body read (batch main-012) |
| `0x70004f4568` | `0x24` | 0 | Celebration slot 8: forwards to its own builder `f_70004f458c` | body read (batch main-012) |
| `0x70004f4bc0` | 0xc | 0 | returns the widget name pointer `x0+0x9f5` (`Celebration` slot 4) | body read (batch main-012) |
| `0x70004f4bf0` | 0x4 | 0 | operator-delete thunk (vtable `0x7002180748` slot 1): tails `f_70005b19d0` | body read (batch main-012) |
| `0x70004f4d20` | `0x14` | 1 | second `std::vector` growth guard (Celebration list): length_error on the `+0x4c0` size then tails f_... | body read (batch main-012) |
| `0x70004f4dc0` | `0x10` | 0 | trampoline to `f_70004f4dd0`, the `MLB_TEAM_INTEREST_PLAYER` row builder | body read (batch main-012) |
| `0x70004f4dd0` | `0x160` | 1 | fills the team-interest rows (`x11` = 2, from `+0x60`) for `MLB_TEAM_INTEREST_PLAYER` and... | body read (batch main-012) |
| `0x70004f4f30` | `0x2a0` | 0 | writes the `missions_progress` record: snprintf's each `mission` id with its `is_complete` flag a... | body read (batch main-012) |
| `0x70004f51d0` | `0x24` | 0 | `InterestDetails` slot 8: forwards to its own builder `f_70004f51f4` | body read (batch main-012) |
| `0x70004f5c0c` | 0xc | 0 | returns the widget name pointer `x0+0x497` (`InterestDetails` slot 4) | body read (batch main-012) |
| `0x70004f5c3c` | 0x4 | 0 | operator-delete thunk (vtable `0x7002180860` slot 1): tails `f_70005b19d0` | body read (batch main-012) |
| `0x70004f5d6c` | 0x4 | 0 | operator-delete thunk for the basic_string helper (vtable `0x70021808c8` slot 1): tails `f_70005b19d0` | body read (batch main-012) |
| `0x70004f5d70` | `0x248` | 0 | basic_string slot 2: bounds check on `+0x18` then a strlen/memmove copy of the string through f_700... | body read (batch main-012) |
| `0x70004fcc30` | `0x10` | 0 | trampoline to `f_70004fcc40`, the `NUM_PERK_OPTIONS` reward row builder | body read (batch main-012) |
| `0x70004fcc40` | `0x1f0` | 1 | fills the reward/perk option rows (`x10` = 7, `0x1a0` bytes at `+0x250`) with `REWARD_NAME`/`REWARD_DESC` | body read (batch main-012) |
| `0x70004fce30` | `0x2a0` | 0 | second `missions_progress` writer: snprintfs `mission` ids and `is_complete` flags, same 186-line... | body read (batch main-012) |
| `0x70004fd0d0` | `0x1a4` | 0 | serialises one `missions_reward_info` record ("`Missions_Reward_Info`") with snprintf/memcpy, ski... | body read (batch main-012) |
| `0x70004fd274` | `0x124` | 0 | resolves `client_mission_ids`/`popper_item_ids` and appends the matching `item_archetype_id` entr... | body read (batch main-012) |
| `0x70004fd398` | `0x24` | 0 | RTTS_Rewards slot 8: forwards to its own row builder `f_70004fd3bc` | body read (batch main-012) |
| `0x70004fd3bc` | `0x2c8` | 1 | RTTS_Rewards slot 9: lays out the reward rows, calling the Missions_Reward_Info builder `f_70004fd`... | body read (batch main-012) |
| `0x70004fd684` | `0x224` | 1 | builds one `Missions_Reward_Info` row, switching on the selector byte (0..4) read from the `+0xaf7`... | body read (batch main-012) |
| `0x70004fdc94` | 0xc | 0 | returns the widget name pointer `x0+0xcdc` (`RTTS_Rewards` slot 4) | body read (batch main-012) |
| `0x70004fdcc4` | 0x4 | 0 | operator-delete thunk (vtable `0x7002180a98` slot 1): tails `f_70005b19d0` | body read (batch main-012) |
| `0x70004fddf4` | 0x4 | 0 | operator-delete thunk for the basic_string helper (vtable `0x7002180b00` slot 1): tails `f_70005b19d0` | body read (batch main-012) |
| `0x70004fddf8` | `0x248` | 0 | basic_string slot 2: guarded (`+0x18` vs `x3`) strlen/memmove copy of the string, 584-byte body | body read (batch main-012) |
| `0x70004fe280` | `0x10` | 0 | trampoline to `f_70004fe290`, the `COLLEGE_TEAM_IDX` row builder | body read (batch main-012) |
| `0x70004fe290` | `0x110` | 1 | fills the college-team row block (`x11` = 1, `0xa0` bytes at `+0x340`) with `COLLEGE_TEAM_IDX`/... | body read (batch main-012) |
| `0x70004fe3a0` | `0x24` | 0 | `RttsCollegeBracket` slot 8: forwards to its own builder `f_70004fe3c4` | body read (batch main-012) |
| `0x70004fe3c4` | `0x2cc` | 1 | slot 9 row layout formatting `%d` - `%d` via `f_70004fe690` | body read (batch 034) |
| `0x70004fe690` | `0x124` | 1 | builds the bracket matchup rows: memsets the row and fills the seed pair rendered as "`%d - %d`" | body read (batch main-012) |
| `0x70004fea04` | 0xc | 0 | returns the widget name pointer `x0+0x937` (`RttsCollegeBracket` slot 4) | body read (batch main-012) |
| `0x70004fea34` | 0x4 | 0 | operator-delete thunk (vtable `0x7002180be0` slot 1): tails `f_70005b19d0` | body read (batch main-012) |
| `0x70004feb64` | 0x4 | 0 | operator-delete thunk for the basic_string helper (vtable `0x7002180c48` slot 1): tails `f_70005b19d0` | body read (batch main-012) |
| `0x70004feb68` | `0x248` | 0 | basic_string slot 2: guarded strlen/memmove copy of the string (584-byte body) | body read (batch main-012) |
| `0x70004ff120` | `0x10` | 0 | trampoline to `f_70004ff130`, the `RTTS_BASERUNNING` attribute row builder | body read (batch main-012) |
| `0x70004ff130` | `0x100` | 1 | fills the RTTS attribute rows (`x11` = 0xa, `0xe0` bytes at `+0x470`) from `CHK_SET` through... | body read (batch main-012) |
| `0x70004ff230` | `0x24` | 0 | `GameControls` slot 8: forwards to its own builder `f_70004ff254` | body read (batch main-012) |
| `0x70004ff4b8` | 0xc | 0 | returns the widget name pointer `x0+0x4b3` (`GameControls` slot 4) | body read (batch main-012) |
| `0x70004ff4e8` | 0x4 | 0 | operator-delete thunk (vtable `0x7002180e18` slot 1): tails `f_70005b19d0` | body read (batch main-012) |
| `0x70004ff618` | `0x44` | 0 | when byte `+0x270` is 0xa, formats `%s` `%s` from `+0x7a8` | body read (batch 034) |
| `0x70004ff694` | `0xa0` | 0 | atoi argument then sets end_date_selected via `f_700075e64c` | body read (batch 034) |
| `0x70004ff734` | `0xec` | 0 | builds ordinal date text with snprintf using `%s`%dth | body read (batch 034) |
| `0x70004ff820` | `0x10` | 0 | trampoline to `f_70004ff830`, the `CURRENT_BATTER_TARGET_HRS` row builder | body read (batch main-012) |
| `0x70004ff830` | `0x134` | 1 | fills the game-in-progress situation rows (`x11` = 5, `0x120` bytes at `+0x5c0`) and tails `f_7000df0950` | body read (batch main-012) |
| `0x70004ff964` | `0x24` | 0 | `GameInProgressView` slot 8: forwards to its own builder `f_70004ff988` | body read (batch main-012) |
| `0x70004ff988` | `0x1f0` | 1 | `GameInProgressView` slot 9: rebuilds the inning rows via `f_7000df0e34`/df0aa0 and formats the ordinal | body read (batch main-012) |
| `0x70004ffc1c` | `0x154` | 1 | clears the four 16-byte header strings at `x0+0x22c` and snprintf's the "`%s %s`" stat text into them | body read (batch main-012) |
| `0x70004ffd94` | 0xc | 0 | returns the widget name pointer `x0+0x71e` (`GameInProgressView` slot 4) | body read (batch main-012) |
| `0x70004ffdc4` | 0x4 | 0 | operator-delete thunk (vtable `0x7002180f60` slot 1): tails `f_70005b19d0` | body read (batch main-012) |
| `0x70004fff50` | `0x10` | 1 | trampoline to `f_70004fff60`, the `NUM_FILES_DEVICE`/`NUM_FILES_HOST` file-list builder | body read (batch main-012) |
| `0x70004fff60` | `0x190` | 1 | fills the save-transfer file list rows (`TITLE`/`TIME`/`SIZE`/`TYPE` columns, slot 172) and tails... | body read (batch main-012) |

</details>
<details>
<summary><code>0x7000500000</code> to <code>0x700053ffff</code> · 197 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| `0x70005002ac` | `0x190` | 0 | matches a "`DEVICE`"/"`HOST`" name with strcmp and returns the list element found at `x3` | body read (batch main-012) |
| `0x7000500458` | `0x24` | 0 | `DebugSaveDataTransfer` slot 8: forwards to its own builder `f_700050047c` | body read (batch main-012) |
| `0x70005006f4` | `0x100` | 0 | `DebugSaveDataTransfer` slot 6 reset: zeroes its `0x96d8` field, then refreshes through `f_7001340950`... | body read (batch main-012) |
| `0x7000500920` | `0x498` | 0 | formats the save-transfer timestamp for display: localtime then strftime with the date format, pr... | body read (batch main-013) |
| `0x7000500ddc` | 0xc | 0 | returns the address of the widget's save-data-transfer label text at `x0+0x731` | body read (batch main-013) |
| `0x7000500e0c` | 0x4 | 0 | deleting destructor tail: frees the object at `x0` | body read (batch main-013) |
| `0x70005011c0` | `0x10` | 0 | tail forwarder to the `TRANSITION_MOVIE` event sender `f_70005011d0` | body read (batch main-013) |
| `0x70005011d0` | `0xb4` | 1 | fills and sends the `TRANSITION_MOVIE` packet: string constant at `+0x0`, flag at `+0x16`, tail-call... | body read (batch main-013) |
| `0x7000501678` | `0xe0` | 1 | constructs the closed-caption state object: installs the vtable from `+0xc00+0x10`, clears the flag... | body read (batch main-013) |
| `0x7000501758` | 0x4 | 0 | tail forwarder to the closed-caption constructor `f_7000501678` | body read (batch main-013) |
| `0x70005019f0` | `0x118` | 0 | closed-caption text handler: reads the caption track pointer at `+0x2020`, strcpy's the cue text to... | body read (batch main-013) |
| `0x7000501b08` | `0x244` | 0 | closed-caption action dispatcher: switches on codes `0x30`, `0x36` and `0x11e` and pushes text through... | body read (batch main-013) |
| `0x7000501d4c` | `0x130` | 1 | refreshes the caption display: loads the enabled byte at `+0x3002` and rebuilds the text with id 0x... | body read (batch main-013) |
| `0x7000501e7c` | `0x1ec` | 1 | advances the caption line: strncpy/strcat the `CC_Next` text into `CC_Text` when the flag at `+0x2`... | body read (batch main-013) |
| `0x7000502068` | `0x1e4` | 1 | parses caption text for `SCRIPT` tags with strncmp and feeds the parsed line to the caption renderer | body read (batch main-013) |
| `0x700050224c` | 0x4 | 0 | tail forwarder to the caption refresh `f_7000501d4c` | body read (batch main-013) |
| `0x7000502250` | `0x10` | 0 | tail forwarder to the `MOVIE_CC` message builder `f_7000502260` | body read (batch main-013) |
| `0x7000502260` | `0x38` | 1 | posts the `0x20`-byte `MOVIE_CC` message built from the object at `+0x808` through `f_7000df0950` | body read (batch main-013) |
| `0x7000502298` | `0x24` | 0 | wrapper that calls the `MovieSprite` tick `f_70005022bc` and returns its value | body read (batch main-013) |
| `0x70005022bc` | `0xf8` | 1 | `MovieSprite` playback tick: zeroes the args, calls `f_7000df0f50` then walks the sprite list at `+0xc`... | body read (batch main-013) |
| `0x7000502410` | `0x10` | 1 | tail forwarder to the `ATTRIBUTE_CATEGORY` message builder `f_7000502420` | body read (batch main-013) |
| `0x7000502420` | `0x470` | 1 | builds the attribute-category UI payload, writing `MESSAGE`/`DETAIL`/`SIZE`/`TYPE_TAB` fields int... | body read (batch main-013) |
| `0x7000502d34` | `0xc4` | 0 | scans the list at `+0x218`..`+0x220` for `Exit` entries and tail-calls `f_7000503040` with the outcome | body read (batch main-013) |
| `0x7000503730` | `0x154` | 1 | queues the New Goal Added notification: copies the goal text with strncpy/strcpy and calls f_7000... | body read (batch main-013) |
| `0x7000503884` | `0x158` | 1 | queues the `Goal Complete` notification through the same queue helper `f_7000503f80` | body read (batch main-013) |
| `0x70005039dc` | `0x130` | 1 | queues the `Message Received` notification entry with strncpy/strcpy and `f_7000503f80` | body read (batch main-013) |
| `0x7000503b0c` | `0x54` | 0 | dispatches ids `0x274`..`0x276` to Goal Complete, Message Received, New Goal | body read (batch 034) |
| `0x7000504144` | `0x1c` | 2 | `std::vector` range-error path: raises the length_error for the `vector` at `+0x4c0` via `f_700000e650` | body read (batch main-013) |
| `0x7000504160` | `0x10` | 0 | tail forwarder to the `GAMES_AGAINST` career-stats message builder `f_7000504170` | body read (batch main-013) |
| `0x7000504170` | `0x188` | 1 | fills the career-stats message with the `HITS`/`HOME_RUNS`/`AT_BATS`/`STRIKEOUTS`/`WALKS`/... | body read (batch main-013) |
| `0x7000504614` | `0x86c` | 1 | builds the matchup text (`vs. %s %s`) for two teams, copying the names with strncpy and reading t... | body read (batch main-013) |
| `0x7000504e80` | `0x310` | 1 | appends `std::to_string` output to a buffer with strcat | body read (batch 034) |
| `0x7000505298` | `0x214` | 10 | formats a player reference as name plus error code into the caller's buffer, reading two bytes at `x0` | body read (batch main-013) |
| `0x7000505890` | `0x60` | 1 | Dear `ImGui` `GetKeyData`: indexes g.IO.`KeysData` at `+0x100` with the key, asserting the key range | body read (batch main-013) |
| `0x7000505a70` | `0x2720` | 5 | large `ImGui` text and format engine (10 KB body): hex digit tables plus the chat-table scrolling p... | body read (batch main-013) |
| `0x7000509388` | `0x188` | 5 | Dear `ImGui` vector `insert`: asserts the iterator, then memmoves the tail and memcpys the new elem... | body read (batch main-013) |
| `0x7000509648` | `0x2b8` | 3 | Dear `ImGui` container element copy with an index bounds assert; the selected element is memcpy'd out | body read (batch main-013) |
| `0x7000509ca0` | `0xc0` | 4 | Dear `ImGui` `pop_back` on the `+0x40d0` stack: asserts non-empty and decrements the size | body read (batch main-013) |
| `0x7000509d60` | `0x1b0` | 1 | Dear `ImGui` `PushStyleVar`: validates idx against ImGuiStyleVar_COUNT and copies the style value o... | body read (batch main-013) |
| `0x7000509f10` | `0x1c0` | 3 | second copy of the style-var push (assert line `0xba5`): same bounds test and value copy onto the s... | body read (batch main-013) |
| `0x700050a0d0` | `0x130` | 3 | Dear `ImGui` `PopStyleVar`: pops the `+0x40e0` style stack, restores the style var, then continues in f... | body read (batch main-013) |
| `0x700050a250` | `0x190` | 6 | measures a string then draws it with the %*s%.*s format | body read (batch 034) |
| `0x700050a3e0` | `0x200` | 7 | `ImGui` line formatter: pads and truncates a text line while scanning for line breaks with memchr | body read (batch main-013) |
| `0x700050a5e0` | `0x160` | 1 | draws a text row with %*s%.*s after strlen | body read (batch 034) |
| `0x700050b810` | `0x410` | 1 | Dear `ImGui` window move/tab handler: parses the MOVE and TAB label prefixes and reorders the dock tab | body read (batch main-013) |
| `0x700050bc20` | `0x170` | 9 | reads the window ID stack size at `+0x108` and the top entry at `+0x110`, then calls the window dump... | body read (batch main-013) |
| `0x700050bd90` | `0x3ac` | 9 | Dear `ImGui` window debug printer: formats the window pointer and the override-flag line into the log | body read (batch main-013) |
| `0x700050c13c` | `0x11c` | 2 | window-dump step: reads the `+0x108` stack top, repeats the dump through `f_700050bd90`, continues in... | body read (batch main-013) |
| `0x700050c258` | `0xcc` | 3 | third step of the window dump: same stack-top read, then tail-call to `f_700050c324` | body read (batch main-013) |
| `0x700050c324` | `0x18c` | 2 | subtracts the float at `+0x128` from the top stack element at `+0x110`[`x8`-1] | body read (batch main-013) |
| `0x700050c650` | `0x150` | 6 | Dear `ImGui` `SetActiveID`(0) path: cancels the moving-window state and logs the cancel trace | body read (batch main-013) |
| `0x700050c7a0` | `0x130` | 19 | Dear `ImGui` debug-log line writer: formats the frame counter and records the stack entry | body read (batch main-013) |
| `0x700050c8d0` | `0xf0` | 5 | clears the `ImGui` moving-window state at `+0x3f50`/`+0x3f84` and records the `SetActiveID` cancel trace | body read (batch main-013) |
| `0x700050ca50` | `0x70` | 6 | Dear `ImGui` `MarkItemEdited`: asserts the active-id/drag-drop precondition and sets the edited fla... | body read (batch main-013) |
| `0x700050cac0` | `0x180` | 4 | Dear `ImGui` `IsItemHovered`: reads the item flags at `+0x41c0`/`+0x3f91` and jumps into `f_700050cc40` w... | body read (batch main-013) |
| `0x700050cc40` | `0x270` | 5 | focuses the foreground window: compares the `+0x3f78` ids and brings the foreground window forward... | body read (batch main-013) |
| `0x700050d0e0` | `0x40` | 5 | Dear `ImGui` `GetIO`: returns the IO struct at context`+0x8`, asserting the context is non-null | body read (batch main-013) |
| `0x700050d260` | `0x150` | 1 | Dear `ImGui` `SetActiveIdUsingNavAndKeys`: asserts an active id, sets it via `f_700050d3b0` and cance... | body read (batch main-013) |
| `0x700050d3b0` | `0x320` | 9 | Dear `ImGui` window focus: moves the focused window and nav window to `x0`, logging the focus trace a... | body read (batch main-013) |
| `0x700050d7b0` | `0xe0` | 4 | Dear `ImGui` `IsMouseClicked`: indexes the mouse-down array at `+0x36e0` with `x0` and returns the flag | body read (batch main-013) |
| `0x700050d890` | `0x80` | 2 | Dear `ImGui` `IsMouseDragging`: reads the dragging byte at g.`ImGui`+`x0+0xde4` and compares the drag d... | body read (batch main-013) |
| `0x700050da70` | `0x70` | 7 | Dear `ImGui` `IsMousePosValid`: reads the mouse position pair at g.IO`+0xddc` and tests it | body read (batch main-013) |
| `0x700050dae0` | `0x130` | 2 | Dear `ImGui` `SetWindowPos`: validates cond as 0 or a power of two and stores the new position stat... | body read (batch main-013) |
| `0x700050de30` | `0x120` | 2 | Dear `ImGui` `IsPopupOpen`: scans the popup stack at `+0x4130` for id `x0` using the flag bits carried... | body read (batch main-013) |
| `0x700050df50` | `0x140` | 1 | Dear `ImGui` `ClosePopupsOverWindow`: walks the `+0x4130` popup stack and closes every popup above th... | body read (batch main-013) |
| `0x700050e090` | `0xf0` | 2 | Dear `ImGui` `SetCurrentFont`: validates the font is loaded with a positive scale, then installs it... | body read (batch main-013) |
| `0x700050e180` | `0x1c0` | 1 | Dear `ImGui` `FocusTopMostWindowUnderOne`: picks the top window under `x0` and focuses it via f_70005... | body read (batch main-013) |
| `0x700050e340` | `0x5d10` | 4 | `ImGui` frame and window-build core (23.8 KB body): the `NewFrame` to Begin path with focus-scope and... | body read (batch main-013) |
| `0x7000514050` | `0x90` | 1 | sets the `+0xcd` flag on the current `ImGui` window and passes its `+0x2c0` pointer to `f_7000522060` | body read (batch main-013) |
| `0x70005140e0` | `0x3b0` | 4 | Dear `ImGui` End: pops the `+0x3f00` window stack entry and runs the end-of-window bookkeeping and as... | body read (batch main-013) |
| `0x70005144c0` | `0x60` | 1 | mouse-click query variant: reads the `+0x36e0` array entry for `x0` and calls the hover test `f_700050`... | body read (batch main-013) |
| `0x7000514580` | `0x60` | 2 | clears the `ImGui` navigation request flags at g.`ImGui+0x41fc` to `+0x41fe` | body read (batch main-013) |
| `0x70005145e0` | `0x200` | 2 | window name and ID update: builds the debug name and re-runs nav init and focus for the window at... | body read (batch main-013) |
| `0x7000514840` | `0x1e0` | 2 | Dear `ImGui` `NavInitWindow`: asserts the window is g.`NavWindow` and initialises its navigation items | body read (batch main-013) |
| `0x7000514a20` | `0x130` | 1 | sets the current window's `+0xcd` flag then runs the nav and name update `f_70005145e0` on the stack top | body read (batch main-013) |
| `0x7000514b50` | `0x200` | 2 | Dear `ImGui` `EndChild`: asserts the child-window flag and closes the child window through `f_700051`... | body read (batch main-013) |
| `0x7000514e90` | `0x6f0` | 12 | Dear `ImGui` `ItemAdd`: registers the item rect in the current window and updates navigation state... | body read (batch main-013) |
| `0x7000515d40` | `0xd0` | 1 | Dear `ImGui` `UpdateWindowParentAndRootLinks`: writes the parent at `+0x390` and self-links `+0x3a0` to... | body read (batch main-013) |
| `0x7000515e10` | `0x290` | 1 | Dear `ImGui` `UpdateWindowInFocusOrderList`: erases the window from the focus order list and re-ins... | body read (batch main-013) |
| `0x70005160a0` | `0x140` | 2 | Dear `ImGui` `SetWindowDock`: clears the dock flag bits in the `+0xf0` flags and attaches the window... | body read (batch main-013) |
| `0x70005161e0` | `0xa30` | 1 | Dear `ImGui` `BeginDocked`: locates the dock node at `+0x5490`, checks its size and leaf state and be... | body read (batch main-013) |
| `0x7000516c10` | `0x120` | 2 | Dear `ImGui` `SetWindowSize`: validates the power-of-two condition and stores the new size through... | body read (batch main-013) |
| `0x7000516d30` | `0x460` | 1 | Dear `ImGui` `FindBestWindowPosForPopup`: scans the candidate rects to choose the popup anchor posi... | body read (batch main-013) |
| `0x7000517190` | `0x460` | 1 | Dear `ImGui` `AddUpdateViewport`: adds or updates the viewport in the platform list and logs its id... | body read (batch main-013) |
| `0x70005175f0` | `0x1c0` | 1 | Dear `ImGui` `BringWindowToDisplayBehind`: memmoves the window list so `x0` sits directly before `x1` | body read (batch main-013) |
| `0x70005179a0` | `0x470` | 1 | Dear `ImGui` `BeginDockableDragDropSource`: starts a dock drag from the window `MoveId` after checkin... | body read (batch main-013) |
| `0x7000517e10` | `0x490` | 1 | Dear `ImGui` `BeginDockableDragDropTarget`: accepts a dock drag, testing the payload and the `NoDock`... | body read (batch main-013) |
| `0x70005182a0` | `0x11c` | 2 | Dear `ImGui` `LogFinish`: flushes and closes the active log file and resets the log state | body read (batch main-013) |
| `0x70005183bc` | `0x1e4` | 2 | Dear `ImGui` settings handler `CompareWithCurrentState`: compares the saved setting block with the... | body read (batch main-013) |
| `0x70005185a0` | `0x190` | 1 | Dear `ImGui` `BringWindowToFocusFront`: moves the window to the front of g.`WindowsFocusOrder` at +0x... | body read (batch main-013) |
| `0x7000518bd0` | `0xe0` | 1 | Dear `ImGui` `EndDisabled`: decrements the disabled-stack size at `+0x1330` and pops the disabled alp... | body read (batch main-013) |
| `0x7000518cb0` | `0xb0` | 1 | Dear `ImGui` `SetNextWindowPos`: validates the corner/cond argument with a popcount test before sto... | body read (batch main-013) |
| `0x7000518da0` | `0x120` | 1 | checks the current window's `+0xd1` flag and calls the scroll-to-rect routine `f_7000518ec0` | body read (batch main-013) |
| `0x7000518ec0` | `0x4b0` | 1 | Dear `ImGui` `ScrollToRectEx`: computes the scroll delta that brings the given rect into view (297... | body read (batch main-013) |
| `0x70005198a0` | `0x50` | 8 | Dear `ImGui` `PopID`: decrements the window IDStack size at `+0x108` while it is above one | body read (batch main-013) |
| `0x7000519980` | `0x60` | 6 | Dear `ImGui` `GetKeyData` wrapper: validates the key range at `+0x100` then tail-calls `f_70005199e0` | body read (batch main-013) |
| `0x70005199f0` | `0x1b0` | 1 | key-state query: reads the key data at `+0x100`+`x0`*4, tests the down bits and asserts the key range | body read (batch main-013) |
| `0x7000519ba0` | `0x60` | 7 | Dear `ImGui` `IsMouseDragPastThreshold`: compares the drag distance against the threshold at `+0x38` | body read (batch main-013) |
| `0x7000519c00` | `0x2f0` | 3 | Dear `ImGui` `EndGroup`: closes the group rect stack at `+0x4120` and merges it into the parent item | body read (batch main-013) |
| `0x700051a780` | `0x10` | 1 | opens the default tooltip window by calling `f_700051a790` with a zero id | body read (batch main-013) |
| `0x700051a790` | `0x220` | 2 | Dear `ImGui` `BeginTooltipEx`: opens a tooltip window named by the tooltip format string and runs its... | body read (batch main-013) |
| `0x700051a9b0` | `0x50` | 1 | Dear `ImGui` `EndTooltip`: verifies the tooltip flag on the current window and ends it via `f_700051`... | body read (batch main-013) |
| `0x700051aa00` | `0x2d0` | 1 | Dear `ImGui` `OpenPopupEx`: logs the new popup id and pushes the entry onto the popup stack at `+0x4130` | body read (batch main-013) |
| `0x700051ae70` | `0x230` | 3 | Dear `ImGui` `ClosePopupToLevel`: pops the popup stack down to the given level and refocuses the ne... | body read (batch main-013) |
| `0x700051b0a0` | `0x110` | 1 | Dear `ImGui` `CloseCurrentPopup`: logs the level change and closes the top popup through `f_700051ae70` | body read (batch main-013) |
| `0x700051b1b0` | `0x100` | 3 | Dear `ImGui` `EndPopup`: checks the popup flag and the `+0x4140` stack size, then ends the window | body read (batch main-013) |
| `0x700051b880` | `0xc0` | 1 | `ImGui`: compares a window's `+0x44` nav field with the context counter at `+0x3818`, guarded by an... | body read (batch main-014) |
| `0x700051b940` | `0xa0` | 2 | `SetNavID`: writes a nav id into the context array at `+0x41b8` indexed by `x1` | body read (batch main-014) |
| `0x700051b9e0` | `0x190` | 3 | `SetFocusID`: validates the id, sets the nav window/focus id and logs the focus change | body read (batch main-014) |
| `0x700051be40` | `0x440` | 3 | `BeginDragDropSource`: opens a drag-drop source for the item under the cursor | body read (batch main-014) |
| `0x700051c280` | `0x160` | 4 | `EndDragDropSource`: closes the drag-drop source, ending the tooltip window it used | body read (batch main-014) |
| `0x700051c3e0` | `0x2f0` | 3 | `SetDragDropPayload`: copies the payload bytes and type into the drag-drop state | body read (batch main-014) |
| `0x700051c6d0` | `0x170` | 1 | `BeginDragDropTargetCustom`: starts a custom drag-drop target for the given id | body read (batch main-014) |
| `0x700051c840` | `0x260` | 1 | `AcceptDragDropPayload`: matches the payload type with strcmp and accepts the drop | body read (batch main-014) |
| `0x700051ccc0` | `0x140` | 1 | dock context: undocks a window from its dock node and emits the persistent-clear log | body read (batch main-014) |
| `0x700051ced0` | `0x1b0` | 1 | `DockContextQueueDock`: queues a dock operation, memcpying the target rectangle | body read (batch main-014) |
| `0x700051d080` | `0x7fc` | 1 | `DockNodePreviewDockSetup`: builds the preview rectangle for a prospective dock split | body read (batch main-014) |
| `0x700051da00` | `0x4d0` | 3 | `DockNodeRemoveWindow`: detaches a window from its dock node and logs the removal | body read (batch main-014) |
| `0x700051ded0` | `0x240` | 1 | `DockContextAddNode`: creates a dock node with the given id in the context node pool | body read (batch main-014) |
| `0x700051e110` | `0x300` | 1 | `DockContextRemoveNode`: removes a dock node and releases its children | body read (batch main-014) |
| `0x700051e410` | `0x2d0` | 1 | `DockNodeMoveWindows`: moves every window of the source dock node to the destination node | body read (batch main-014) |
| `0x700051e9f0` | `0xd5c` | 1 | `ImGui` end-of-frame render: walks the window and foreground lists, adds tab bars, pops the draw list | body read (batch main-014) |
| `0x700051f8a8` | `0x178` | 2 | `ImVector` `insert`-in-middle: memmoves the tail and copies the new element into the gap | body read (batch main-014) |
| `0x700051fa20` | `0x4a0` | 2 | `GetResizeBorderRect`: computes the grab rectangle used to resize the hovered window | body read (batch main-014) |
| `0x700051fec0` | `0x400` | 1 | `NavScoreItem`: scores a candidate item for gamepad/keyboard navigation distance | body read (batch main-014) |
| `0x7000520440` | `0x470` | 3 | `DockNodeAddWindow`: adds a window to a dock node and relinks its parent/root windows | body read (batch main-014) |
| `0x7000520930` | `0x430` | 1 | `DockNodeTreeUpdatePosSize`: recomputes a dock node's position and size from its split | body read (batch main-014) |
| `0x7000521c4c` | `0x128` | 5 | `AddDrawCmd`: appends a new draw command to the draw list's current channel | body read (batch main-014) |
| `0x7000521d74` | `0xe0` | 3 | `_OnChangedClipRect`: propagates a clip-rect change onto the pending draw commands | body read (batch main-014) |
| `0x7000521e54` | `0xec` | 3 | `_OnChangedTextureID`: propagates a texture-id change onto the pending draw commands | body read (batch main-014) |
| `0x7000522060` | `0x60` | 4 | pops the clip-rect stack (count at `+0x58`) and notifies `_OnChangedClipRect` | body read (batch main-014) |
| `0x7000522170` | `0x5c` | 1 | pops the texture-id stack (count at `+0x68`) and notifies `_OnChangedTextureID` | body read (batch main-014) |
| `0x7000523cec` | `0x650` | 2 | `FixRectCornerFlags`: recomputes which rounded corners are legal for a rectangle | body read (batch main-014) |
| `0x7000524994` | `0x14c` | 4 | `AddText`: draws a string into the draw list after the font-atlas texture check | body read (batch main-014) |
| `0x7000525210` | `0x210` | 2 | splits the current draw command at the cursor so a new command starts inside the channel | body read (batch main-014) |
| `0x7000525420` | `0x11c` | 7 | `SetCurrentChannel`: switches the draw list's active channel after a bounds check | body read (batch main-014) |
| `0x7000525bf0` | `0x170` | 3 | `RenderArrow`: emits the arrow glyph quad for combos and scrollbar directions | body read (batch main-014) |
| `0x7000526670` | `0x690` | 10 | `ButtonBehavior`: runs the press/hover/held state machine for one item id | body read (batch main-014) |
| `0x7000527350` | `0x1d0` | 1 | picks the `#SCROLLX` or `#SCROLLY` id and dispatches the window scrollbar to `ScrollbarEx` | body read (batch main-014) |
| `0x7000527520` | `0x470` | 1 | `ScrollbarEx`: draws one scrollbar and applies the resulting scroll delta | body read (batch main-014) |
| `0x7000527c90` | `0x450` | 1 | `BeginCombo`: opens a combo widget's popup window and formats the preview value | body read (batch main-014) |
| `0x70005280e0` | `0x280` | 1 | `BeginComboPopup`: lays out and draws the item list inside the combo popup | body read (batch main-014) |
| `0x7000528990` | `0xf0` | 2 | `DataTypeFormatString`: formats one scalar with its data type's printf format | body read (batch main-014) |
| `0x7000528a80` | `0x310` | 1 | `DataTypeApplyFromText`: sscanf's edited text back into the scalar after sanitising the format | body read (batch main-014) |
| `0x7000528d90` | `0x140` | 3 | `DataTypeCompare`: jump table over the ten scalar types comparing two values | body read (batch main-014) |
| `0x7000528ed0` | `0x240` | 1 | `DataTypeClamp`: jump table over the ten scalar types clamping a value to min and max | body read (batch main-014) |
| `0x7000529110` | `0x4c0` | 1 | `DragBehavior`: drag state machine for scalar widgets that writes the dragged value back | body read (batch main-014) |
| `0x700052c680` | `0x1a0` | 1 | builds the printf format for a drag widget from its prefix, width and suffix | body read (batch main-014) |
| `0x700052c820` | `0x310` | 1 | `TempInputText`: opens the in-place text editor on the active id and reads the edited value | body read (batch main-014) |
| `0x700052cde0` | `0x2d70` | 1 | `InputTextEx`: the whole text-input widget, scrolling, cursor, selection and drawing | body read (batch main-014) |
| `0x700052fb50` | `0x1798` | 1 | stb text-edit state machine: applies key operations to the edit state, cursor and undo stack | body read (batch main-014) |
| `0x7000531600` | `0x230` | 1 | `InputTextFilterCharacter`: filters one typed character by the input flags and emits its bytes | body read (batch main-014) |
| `0x7000531d70` | `0x770` | 2 | `TreeNodeBehavior`: draws and handles one tree node row (arrow, label, open/close) | body read (batch main-014) |
| `0x7000532680` | `0x11c` | 2 | `TreePop`: unwinds the tree stack, popping the id and the indent level | body read (batch main-014) |
| `0x7000532910` | `0x1b0` | 1 | `TabBarAddTab`: appends a window's tab to the tab bar's tab vector | body read (batch main-014) |
| `0x7000532ac0` | `0x110` | 1 | erases one `0x38`-byte element from a vector and memmoves the tail down | body read (batch main-014) |
| `0x7000532c60` | `0x3f0` | 1 | `TabItemBackground`: draws the tab strip background into the draw list | body read (batch main-014) |
| `0x7000533370` | `0x210` | 3 | stb `STB_TEXTEDIT_INSERTCHARS`: memmoves the tail and inserts new characters at pos | body read (batch main-014) |
| `0x70005342e0` | `0x270` | 1 | `RoundScalarWithFormatT`: rounds a float by printing it through its format and re-reading with atof | body read (batch main-014) |
| `0x7000534550` | `0x270` | 1 | second inlined copy of `RoundScalarWithFormatT` (format print plus atof round trip) | body read (batch main-014) |
| `0x7000534be0` | `0x270` | 1 | third inlined copy of `RoundScalarWithFormatT` for another drag scalar flavour | body read (batch main-014) |
| `0x7000534e50` | `0x270` | 1 | fourth inlined copy of `RoundScalarWithFormatT` (print through format, parse back) | body read (batch main-014) |
| `0x70005354a0` | `0x270` | 1 | fifth inlined copy of `RoundScalarWithFormatT`, used by one more drag scalar type | body read (batch main-014) |
| `0x7000535b50` | `0x260` | 1 | sixth inlined copy of `RoundScalarWithFormatT`; 179 generated C lines | body read (batch main-014) |
| `0x7000535e20` | `0xb0` | 1 | sets the draw list's current channel, then the table column offset for the current column | body read (batch main-014) |
| `0x7000535ed0` | `0x1d0` | 2 | `SetColumnOffset`: writes one table column's x offset into the column array | body read (batch main-014) |
| `0x70005361a0` | `0x4b8` | 1 | `GetColumnOffset`: returns a table column's x offset, laying out the columns when needed | body read (batch main-014) |
| `0x70005367c8` | `0x184` | 24 | initializes the memory allocator once: warns on a second init, allocates and memsets the pool | body read (batch main-014) |
| `0x7000536f88` | 0x4 | 0 | deleting destructor thunk: tail-calls operator delete (free) on `x0` | body read (batch main-014) |
| `0x700053715c` | `0x88c` | 1 | builds the platform/world texture extension table from `PLATFORM`, `EXT_TEX` and `MODC` name pairs | body read (batch main-014) |
| `0x7000537f88` | `0x14` | 110 | `std::string` length_error path: reports the error through the throw helper, then continues | body read (batch main-014) |
| `0x7000538478` | `0x248` | 1 | formats a value through `std::iostream` and locale calls | body read (batch 035) |
| `0x70005386c0` | `0x270` | 1 | JSON path parser calling `f_70005390f0` and `f_7000539520` | body read (batch 035) |
| `0x7000538930` | `0x42c` | 1 | builds a `std::string` from a string_view substring (regex/JSON text handling) | body read (batch main-014) |
| `0x7000538f24` | `0x1cc` | 1 | writes number to stringbuf stream then frees buffer | body read (batch 035) |
| `0x70005390f0` | `0x1c0` | 2 | nlohmann json iter_impl::operator->: checks the iterator's container kind, then returns the element | body read (batch main-014) |
| `0x70005392b0` | `0xf4` | 1 | asserts type byte 3 else aborts, moves string data | body read (batch 035) |
| `0x70005393a4` | `0x17c` | 21 | grows string buffer with `MemAlign`, memmove, frees old | body read (batch 035) |
| `0x700053a2c0` | `0x300` | 1 | compiles digit regex once under guard, calls `f_70005485d0` | body read (batch 035) |
| `0x700053a5c0` | `0xa8` | 1 | parses the config line starting with the spamfilter key and hands the pattern to the regex compiler | body read (batch main-014) |
| `0x700053a7d0` | `0x70` | 2 | releases the shared_ptr-style object at `+0x30` and destroys the `std::locale` member | body read (batch main-014) |
| `0x700053c240` | `0x20` | 3 | aborts with a regex_error in -fno-exceptions mode | body read (batch main-014) |
| `0x700053c260` | `0x20` | 3 | second copy of the regex_error abort helper (libc++ verbose abort) | body read (batch main-014) |
| `0x700053c46c` | `0x14` | 1 | `std::vector` length_error path, then tail to the allocator `f_700053c480` | body read (batch main-014) |
| `0x700053c68c` | `0x14` | 6 | another `std::vector` length_error path, tail-calling `f_700053c6a0` | body read (batch main-014) |
| `0x700053c7c8` | `0x18` | 5 | `std::vector` length_error abort with no tail call | body read (batch main-014) |
| `0x700053e204` | `0x1c` | 3 | `std::vector` length_error path for the regex character-class `vector` | body read (batch main-014) |
| `0x700053e540` | `0x20` | 9 | regex_error abort helper: libc++ verbose abort on the message at `+0x4ce` | body read (batch main-014) |
| `0x700053e710` | `0x190` | 2 | copies regex node: operator new, `f_7000544cb0`, throws regex_error | body read (batch 035) |
| `0x700053edc0` | `0x14` | 2 | regex_error abort, then tail-calls operator delete on the regex object | body read (batch main-014) |
| `0x700053edd4` | 0x4 | 1 | deleting destructor: tail-calls operator delete (free) on `x0` | body read (batch main-014) |
| `0x700053edec` | `0x24` | 0 | releases `std::__shared_weak_count` then frees memory | body read (batch 035) |
| `0x700053ee28` | 0x4 | 0 | 6-line stub that tail-calls operator delete (free) on `x0` | body read (batch main-014) |
| `0x700053f500` | `0x66c` | 3 | builds regex repetition node with operator new, throws regex_error | body read (batch 035) |
| `0x700053fb6c` | `0x54` | 3 | initialises locale facets and clears fields `+0x8`/`+0x30` | body read (batch 035) |
| `0x700053fc80` | `0x14` | 8 | regex_error abort helper used by the parser, then tail-calls `f_700053fc94` | body read (batch main-014) |
| `0x700053fe28` | `0x58` | 0 | destructor: restores vtable `+0x408`, destroys the `std::locale` member and frees | body read (batch main-014) |

</details>
<details>
<summary><code>0x7000540000</code> to <code>0x700057ffff</code> · 134 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| `0x7000540080` | `0xa0` | 0 | destructor: restores vtable `+0x438`, releases the shared count at `+0x40` and destroys the locale | body read (batch main-014) |
| `0x7000540580` | `0x14` | 2 | regex_error abort helper, then tail-calls `f_7000540594` | body read (batch main-014) |
| `0x7000540650` | `0x14` | 8 | regex_error abort helper used by the character-class code, tail-calling `f_7000540664` | body read (batch main-014) |
| `0x7000540c30` | `0x14` | 6 | regex_error abort helper, then tail to `f_7000540c44` | body read (batch main-014) |
| `0x7000540d6c` | `0x58` | 0 | destructor: restores vtable `+0x448`, destroys the locale, clears `+0x50`, frees | body read (batch main-014) |
| `0x7000540ea0` | `0x58` | 0 | destructor: restores vtable `+0x450` and destroys the `std::locale` member, then frees | body read (batch main-014) |
| `0x7000541028` | `0x58` | 0 | destructor: restores vtable `+0x460`, destroys the locale and clears the iterator fields | body read (batch main-014) |
| `0x70005411d4` | `0x5c` | 0 | destructor: restores vtable `+0x468` then frees the object | body read (batch main-014) |
| `0x7000542810` | `0x20` | 9 | regex_error abort with no tail call (13 lines) | body read (batch main-014) |
| `0x7000542ef0` | `0xd0` | 1 | two-char path throwing regex_error, calls `f_7000542fc0` | body read (batch 035) |
| `0x70005439c0` | `0x14` | 5 | regex_error abort helper on the message at `+0x4ce`, then tail `f_70005439d4` | body read (batch main-014) |
| `0x7000543d60` | `0x14` | 3 | regex_error abort helper, then tail to `f_7000543d74` | body read (batch main-014) |
| `0x7000544360` | `0x20` | 1 | regex_error abort with no tail call (character-class builder path) | body read (batch main-014) |
| `0x700054450c` | `0x14` | 1 | `std::vector` length_error path, then tail to `f_7000544520` | body read (batch main-014) |
| `0x7000544520` | `0x14` | 2 | `std::vector` length_error path, then tail to the allocator `f_7000544534` | body read (batch main-014) |
| `0x7000544810` | `0x20` | 4 | regex_error abort helper with no tail call | body read (batch main-014) |
| `0x7000544830` | `0x14` | 4 | regex_error abort helper, then tail to `f_7000544844` | body read (batch main-014) |
| `0x7000544b54` | 0x4 | 0 | deleting destructor: 5-line tail to operator delete (free) | body read (batch main-014) |
| `0x7000544c74` | 0x4 | 0 | delete-operator stub: vtable `0x7002181b18` slot 1 is a bare tail call to operator delete | body read (batch main-015) |
| `0x7000544c90` | `0x20` | 4 | aborts with the libc++ regex_error message; the shared 4-caller throw path for that diagnostic | body read (batch main-015) |
| `0x7000544cb0` | `0x220` | 1 | parses repetition via `f_70005452b0`/`f_7000544ed0`, throws regex_error | body read (batch 035) |
| `0x7000544ed0` | `0x3e0` | 2 | builds repetition node, throws regex_error on bad form | body read (batch 035) |
| `0x70005465e0` | `0x11c` | 1 | starts the `DataStream` process and callback threads after allocating a `0x1d8` object; logs creation... | body read (batch main-015) |
| `0x7000546ac0` | `0x274` | 1 | `DataStream` work-buffer setup: fills the `DS::WorkBufferAllocateLock` block, allocates the buffer... | body read (batch main-015) |
| `0x7000547524` | `0x5c` | 1 | forwards a length, the literal `user` and two stack fields into `f_7000546d60` (name/path request s... | body read (batch main-015) |
| `0x7000548478` | 0x4 | 0 | free stub for vtable `0x7002181b78` slot 1: tail to operator delete | body read (batch main-015) |
| `0x70005485d0` | `0x158` | 434 | allocates object and builds path with `f_70005702a0` | body read (batch 035) |
| `0x70005493d0` | `0x250` | 8 | archive stream reader: checks the `1.2.12` header tag and drives the inflate helpers (`PA_SAVE`.BIN... | body read (batch main-015) |
| `0x7000549770` | `0x300` | 1 | inflate into a `Zip Heap Pool` buffer: allocates the output, reads the `1.2.12` stream and copies... | body read (batch main-015) |
| `0x7000549a74` | 0x4 | 0 | free stub: vtable `0x7002181c00` slot 1 tail-calls operator delete | body read (batch main-015) |
| `0x7000549db4` | `0x1c` | 7 | throws the libc++ length_error for the `vector` whose header is at `x0+0x4c0` (7 callers) | body read (batch main-015) |
| `0x7000549e00` | `0x90` | 14 | returns the interned `FluxLabel` type name object at `+0x228`, built once under `__cxa_guard` | body read (batch main-015) |
| `0x7000549e90` | `0x90` | 14 | returns the interned type-name object for `float` at `+0x238`, built once under `__cxa_guard` | body read (batch main-015) |
| `0x7000549f20` | `0x90` | 14 | returns the interned type-name object for `int32` at `+0x248`, built once under `__cxa_guard` | body read (batch main-015) |
| `0x7000549fb0` | `0x90` | 17 | returns the interned type-name object for `bool` at `+0x288`, built once under `__cxa_guard` | body read (batch main-015) |
| `0x700054a040` | `0x90` | 11 | returns the interned type-name object for `std::string` at `+0x298`, built once under `__cxa_guard` | body read (batch main-015) |
| `0x700054b390` | `0x65e0` | 1 | the 26 KB label-registry pass: cycles the `+0x220` refcount and populates the `ROOT`/`SYSTEM`/... | body read (batch main-015) |
| `0x7000551c1c` | `0x98` | 1 | formats a `%s%c%s`-style key into the record at `+0x608` and hands it to the writer (called from nl... | body read (batch main-015) |
| `0x7000551e58` | `0x68` | 2 | builds an `FG:%s:%ld` formatted tag (`0x80`-byte buffer) and dispatches it through `f_700054b114` | body read (batch main-015) |
| `0x7000553010` | `0x260` | 1 | allocates an array and throws bad_array_new_length on misalignment | body read (batch 036) |
| `0x7000553270` | `0x20` | 2 | second copy of the length_error throw for the `vector` header at `x0+0x4c0` | body read (batch main-015) |
| `0x700055a3b0` | `0xe0` | 4 | formats the `Pool: %s,` statistics line (size/used/free) and appends it to the caller's buffer | body read (batch main-015) |
| `0x700055a820` | `0x7b0` | 544 | `MemAlign` pool allocator: carves the block from the named pool, prints the OOM diagnostic and fall... | body read (batch main-015) |
| `0x700055b900` | `0x400` | 51 | named-pool creation: memsets the header, copies the pool name (`TempPoolName` when unnamed) and l... | body read (batch main-015) |
| `0x700055bd00` | `0x760` | 1 | names a temp pool with strncpy and the current thread | body read (batch 036) |
| `0x700055d340` | `0x110` | 1 | assert reporter: vsnprintf-formats the `DyingAssert` line and hands it to `f_7000574c40` before the f... | body read (batch main-015) |
| `0x700055d910` | `0x120` | 1 | allocation-report row builder: fills the `Unnamed` fallback name and formats one entry via f_7000... | body read (batch main-015) |
| `0x700055da30` | `0x160` | 1 | formats one allocation-table row with the wide diff columns, printing `(diff)` for changed entries | body read (batch main-015) |
| `0x700055e3c0` | `0x2c` | 0 | vtable slot 8: returns the `(unknown)` placeholder or the name from the offset table at `+0xdc4` fo... | body read (batch main-015) |
| `0x7000567e84` | `0x108` | 1 | frees through the thread-local allocator, warning "... | body read (batch main-016) |
| `0x7000567f8c` | `0xd0` | 1 | second free path with the same read-only `DataAllocator` warning; 60 lines, 208-byte body | body read (batch main-016) |
| `0x700056805c` | `0x19c` | 1 | free-with-context path (116 lines): logs the read-only `DataAllocator` warning then calls `f_70005b2`... | body read (batch main-016) |
| `0x70005681f8` | `0x18` | 1 | throws the `std::vector` out-of-range error: hands the "`vector`" literal at `x0+0x4c0` to the throw... | body read (batch main-016) |
| `0x7000568210` | `0x1a0` | 3 | starts an MTQ task-processor thread ("`MTQRunTasks`"/"`MTQThreadIdle`") through the thread helper... | body read (batch main-016) |
| `0x7000569294` | `0x198` | 13 | nlohmann JSON object constructor that allocates in the current memory pool and logs "... | body read (batch main-016) |
| `0x700056942c` | `0x17c` | 12 | nlohmann JSON destructor: logs "`Destroying json object from %p`" and frees the node through the... | body read (batch main-016) |
| `0x70005697c0` | `0x140` | 2 | builds the JSON key "`label`": strlen then the nlohmann string helpers `f_700056a550` | body read (batch main-016) |
| `0x700056a550` | `0x1c8` | 8 | nlohmann JSON iter_impl::operator-> with the object/array end assertions | body read (batch main-016) |
| `0x700056a718` | `0x198` | 3 | nlohmann JSON lexer::get_decimal_point: takes the decimal point from localeconv | body read (batch main-016) |
| `0x700056a8b0` | `0x5a0` | 3 | nlohmann JSON serialiser: writes values out with "`<U+%.4X>`" escapes and `assert_invariant` checks | body read (batch main-016) |
| `0x700056ae50` | `0x280` | 4 | nlohmann JSON lexer::scan: BOM check then token dispatch | body read (batch main-016) |
| `0x700056b0d0` | `0x230` | 1 | nlohmann JSON lexer buffer growth: operator new/free around the token string, then `f_700056b300` (... | body read (batch main-016) |
| `0x700056b300` | `0x150` | 2 | nlohmann JSON lexer::scan_comment: handles the // and /* */ comment forms | body read (batch main-016) |
| `0x700056b450` | `0xc0` | 1 | nlohmann JSON lexer::scan_literal: compares the input against a literal such as true/false/null | body read (batch main-016) |
| `0x700056b510` | `0x1180` | 1 | nlohmann JSON lexer::scan_string: decodes escapes and UTF-8, raising the invalid-string diagnostics | body read (batch main-016) |
| `0x700056c690` | `0x700` | 2 | nlohmann JSON lexer::scan_number: parses digits with strtoll and errno and reports number syntax... | body read (batch main-016) |
| `0x700056cf7c` | `0x1e4` | 2 | nlohmann JSON lexer::get_codepoint: decodes a unicode escape after the 'u' | body read (batch main-016) |
| `0x700056d160` | `0x7e0` | 1 | nlohmann JSON sax parser: token loop over arrays and objects, keys and separators, with number-ov... | body read (batch main-016) |
| `0x700056d940` | `0xb0` | 2 | nlohmann JSON: formats one code point as a "`<U+%.4X>`" escape into the output string | body read (batch main-016) |
| `0x700056d9f0` | `0x550` | 3 | nlohmann JSON parse_error builder: assembles the parse error text from the parse position and the... | body read (batch main-016) |
| `0x700056df40` | `0x840` | 2 | second nlohmann JSON parser instantiation: same token loop, 590 lines | body read (batch main-016) |
| `0x700056e9c0` | `0x3c0` | 3 | `PackedPtrPool` allocator: walks the block chain at `+0xa58` and allocates the next block through the... | body read (batch main-016) |
| `0x700056ed80` | `0x170` | 1 | `PackedPtrPool` teardown: walks the list rooted at `+0xa58` and releases each block with `f_700055b040` | body read (batch main-016) |
| `0x700056eef0` | `0x3f0` | 1 | `PackedPtrPool` table rehash: picks the next prime bucket count and reinserts the entries via f_700... | body read (batch main-016) |
| `0x700056f2e0` | `0x3f0` | 1 | twin of `0x700056eef0`: another `PackedPtrPool` rehash with `__next_prime` over the map at `+0xa58` | body read (batch main-016) |
| `0x70005701d8` | `0x14` | 13 | `std::string` out-of-range throw setup: passes the "`basic_string`" literal then tail-calls f_70005... | body read (batch main-016) |
| `0x70005702a0` | `0x544` | 1 | mounts the `RomFS`: `nn::fs::QueryMountRomCacheSize`, allocates the cache, then `nn::fs::MountRom` | body read (batch main-016) |
| `0x7000570c70` | `0x33c` | 0 | vtable slot 20: expands the "`$(PLATFORM)`" token in a path and copies the result with strncpy | body read (batch main-016) |
| `0x700057159c` | `0x254` | 4 | path probe: substitutes `$(EXT_TEX)`/`$(EXT_WORLD_TEX)`, appends "`.fbn`" and checks `nn::fs::GetE`... | body read (batch main-016) |
| `0x7000572e88` | `0xf8` | 0 | slot 4: formats a "`%s/%s`" path into the guarded static buffer and returns the pointer at `+0xc88` | body read (batch main-016) |
| `0x7000572f80` | `0x1d8` | 0 | slot 5: same "`%s/%s`" path build as slot 4, gated on the `+0x724` == 1 mode | body read (batch main-016) |
| `0x7000573284` | `0x78` | 0 | patch-state predicate: 1 when the flag byte at `+0x231d4` is set and the field at `+0xd30` equals 1 | body read (batch main-016) |
| `0x7000573f7c` | 0x8 | 7 | signals the condition variable at `x0+0x18` (pthread_cond_signal) | body read (batch main-016) |
| `0x7000573f84` | 0x8 | 5 | wakes every waiter on the condition variable at `x0+0x18` (pthread_cond_broadcast) | body read (batch main-016) |
| `0x7000574620` | `0x210` | 9 | creates and starts a named engine thread ("`Display Engine`") with `nn::os::CreateThread`/`StartThread` | body read (batch main-016) |
| `0x7000574860` | `0x10` | 203 | returns the current thread handle through `nn::os::GetCurrentThread` (203 callers) | body read (batch main-016) |
| `0x7000574870` | `0x10` | 10 | yields the calling thread (`nn::os::YieldThread`) | body read (batch main-016) |
| `0x70005748ac` | `0x34` | 84 | reads system tick and converts it to a time span | body read (batch 037) |
| `0x70005748e0` | `0x34` | 88 | reads system tick, converts to time span, tails `f_7001c20ba0` | body read (batch 037) |
| `0x7000574918` | 0x4 | 22 | sleep helper: tail-calls usleep with the byte count in `x0` (22 callers) | body read (batch main-016) |
| `0x7000574940` | `0x300` | 1 | splits input with strtok, copies tokens, compares, inserts via `f_7000574eb0` | body read (batch 037) |
| `0x7000574c40` | `0x1fc` | 343 | formats variadic arguments with vsnprintf and prints with printf | body read (batch 037) |
| `0x70005750b0` | `0x1a0` | 1 | allocates a node with aligned allocator and links it into tree | body read (batch 037) |
| `0x70005752a0` | `0xd0` | 1 | creates `nn::socket` socket and maps error through `f_7000575280` | body read (batch 037) |
| `0x7000575370` | `0x80` | 1 | calls `nn::socket` Shutdown and maps the error | body read (batch 037) |
| `0x70005753f0` | `0x60` | 1 | calls `nn::socket` Close and maps the error | body read (batch 037) |
| `0x7000575450` | `0x60` | 1 | calls `nn::socket` Bind with 16-byte address and maps error | body read (batch 037) |
| `0x70005754b0` | `0x200` | 1 | builds fd sets and calls `nn::socket` Select | body read (batch 037) |
| `0x70005756b0` | `0xb0` | 1 | calls `nn::socket` `SendTo` and maps the error | body read (batch 037) |
| `0x7000575760` | `0xc0` | 1 | calls `nn::socket` `RecvFrom` and stores byte count at `[x0]` | body read (batch 037) |
| `0x7000575830` | `0x50` | 1 | parses IPv4 text with `nn::socket` `InetAton` into address field | body read (batch 037) |
| `0x7000575880` | `0x40` | 1 | formats address with `InetNtoa` and copies string with memcpy | body read (batch 037) |
| `0x70005758c0` | `0x10` | 1 | converts a port from network to host order (`nn::socket::InetNtohs`) | body read (batch main-016) |
| `0x70005758d0` | `0x10` | 2 | converts a port from host to network order (`nn::socket::InetHtons`) | body read (batch main-016) |
| `0x7000575990` | `0x70` | 1 | stores option value then calls `nn::socket` `SetSockOpt` | body read (batch 037) |
| `0x7000575a00` | `0x70` | 1 | masks input to one bit and calls `SetSockOpt` | body read (batch 037) |
| `0x7000575a70` | `0x70` | 1 | calls `SetSockOpt` with level `0x1001` then dispatches a vtable | body read (batch 037) |
| `0x7000575d20` | `0xe0` | 2 | validates identifier characters with isalpha and frees old buffer | body read (batch 037) |
| `0x7000575e00` | `0x310` | 19 | XML entity decoder: expands the "`quot`"/"`apos`" entities and trims with isspace | body read (batch main-016) |
| `0x7000576360` | `0x560` | 1 | XML reader: skips "`<!--`" comments and "`<![CDATA[`" sections and copies the text chunk | body read (batch main-016) |
| `0x7000576e00` | `0x528` | 1 | XML parse driver: tracks the nesting counter at `+0x104` and dispatches the element and declaration... | body read (batch main-016) |
| `0x7000577328` | `0x198` | 7 | XML error formatter: builds the error text (name, id, line number) with vsnprintf | body read (batch main-016) |
| `0x70005774c0` | `0x184` | 0 | compares tag name and reports error via `f_7000577328` | body read (batch 037) |
| `0x7000577950` | `0xdc` | 0 | compares name, reports error via `f_7000577328`, rebuilds via `f_7000577a94` | body read (batch 037) |
| `0x7000577d10` | `0xe8` | 0 | compares tag name at `x1`+2, frees, reports error | body read (batch 037) |
| `0x7000577e60` | `0x15c` | 1 | writes the UTF-8 XML declaration header into the output buffer | body read (batch main-016) |
| `0x70005780f0` | `0xb8` | 0 | parses tag name at `x1`+1 and reports error via `f_7000577328` | body read (batch 037) |
| `0x7000578930` | `0x2cc` | 1 | XML start-tag handler: validates the element name with isalpha/isspace and reports "... | body read (batch main-016) |
| `0x7000578ff0` | `0x120` | 0 | parses element name, skips spaces, checks nesting depth | body read (batch 037) |
| `0x700057aa94` | `0x74` | 1 | initializes decoder, checks libwebp version `f_700057b6fc`, calls `f_700057bfb0` | body read (batch 037) |
| `0x700057abe0` | `0xd0` | 2 | initializes bit reader state with memset and pointer stores | body read (batch 037) |
| `0x700057af1c` | `0x1e8` | 3 | lazily initializes a static and stores mode at `+0x10` | body read (batch 037) |
| `0x700057b6fc` | `0x154` | 9 | stream/decoder constructor: stores the version "`1.2.12`" and memsets its `0x20000`-byte state | body read (batch main-016) |
| `0x700057b850` | `0x1c0` | 1 | inflates a 128 KB window using zlib `f_7001a5dd00` | body read (batch 037) |
| `0x700057c290` | `0x150` | 1 | loads "`FRONTEND/SAVEDATA_KEY.BIN`" through the guarded file-system singleton | body read (batch main-016) |
| `0x700057d560` | `0x250` | 2 | builds a `std::string` record and sets flag at `+0x58` | body read (batch 037) |
| `0x700057d9b0` | `0x18c` | 7 | grows container storage with operator new and memcpy, calls `f_700057ea88` | body read (batch 037) |
| `0x700057e170` | `0x260` | 2 | lazily initializes a table sized from the count at `+0x1c` | body read (batch 037) |
| `0x700057e7e0` | `0x20` | 1 | throws the `std::vector` length_error: hands the "`vector`" literal at `x0+0x4c0` to `f_700000e650` | body read (batch main-016) |
| `0x700057ea88` | `0x14` | 2 | `std::vector` length_error helper: calls `__throw_length_error` with the "`vector`" tag at this`+0x4c0`... | body read (batch main-017) |
| `0x700057f0d4` | 0xc | 0 | deleting destructor: tail-calls free on the object at `x0` (vtable `0x7002182e40` slot 1) | body read (batch main-017) |
| `0x700057f1bc` | `0x264` | 1 | constructs a statistics object and registers its table via `f_700057f740` | body read (batch 037) |
| `0x700057f420` | `0x320` | 2 | builds stat-entry map with `std::string` keys starting at `+0x158` | body read (batch 037) |
| `0x700057f740` | `0x950` | 1 | JSON/expression tokenizer: regex-shaped literals for numbers, quoted strings and comments, buildi... | body read (batch main-017) |

</details>
<details>
<summary><code>0x7000580000</code> to <code>0x70005bffff</code> · 182 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| `0x7000580830` | `0x850` | 1 | second tokenizer body in the same family (guard at `+0xc10`); reports a bad event instead of a pars... | body read (batch main-017) |
| `0x7000581340` | `0x3a0` | 1 | rehashes table: picks next prime size and redistributes buckets | body read (batch 037) |
| `0x7000581eb0` | `0x3a0` | 1 | rehashes table: picks next prime and redistributes buckets | body read (batch 037) |
| `0x7000582b5c` | `0x14` | 2 | `std::vector` length_error path at this`+0x4c0`, then tail into `f_7000582b70` (the container's grow ro... | body read (batch main-017) |
| `0x7000582fc0` | `0x190` | 2 | compiles a regex atom, calls `f_7000583150`, throws via `f_7000544c90` | body read (batch 037) |
| `0x7000583150` | `0x180` | 4 | parses regex alternation terms, throws via `f_7000544c90` | body read (batch 037) |
| `0x7000583b60` | `0x5b0` | 3 | regex parser handles quantifiers, throws via `f_7000544810` | body read (batch 037) |
| `0x7000584110` | `0x1a0` | 1 | parses a regex escape atom, throws via `f_7000540c30` | body read (batch 037) |
| `0x70005842b0` | `0x13c` | 3 | parses a regex group node, throws via `f_7000542810` | body read (batch 037) |
| `0x7000584f00` | `0xc0` | 2 | validates a two-character range, throws via `f_7000542810` | body read (batch 037) |
| `0x7000584fc0` | `0xe0` | 1 | builds class node, frees temporary, throws on bad range | body read (batch 037) |
| `0x70005851f4` | `0x20c` | 3 | parses quoted literal in regex, throws via `f_7000540650` | body read (batch 037) |
| `0x7000585620` | `0x170` | 1 | allocates a class-name node and calls `std::__get_classname` | body read (batch 037) |
| `0x7000585790` | `0x210` | 1 | parses a regex escape sequence, throws via `f_7000540c30` | body read (batch 037) |
| `0x70005859a0` | `0x418` | 2 | builds a regex subtree, throws via `f_7000544810` | body read (batch 037) |
| `0x700058621c` | `0xc4` | 1 | advances past a quote and parses literal via `f_70005851f4` | body read (batch 037) |
| `0x7000586504` | `0x14` | 1 | `std::vector` length_error path at this`+0x4c0`, forwarded on to `f_7000586518` | body read (batch main-017) |
| `0x7000586518` | `0x18` | 2 | shortest variant: length_error with the "`vector`" tag at this`+0x4c0`, no tail call after it | body read (batch main-017) |
| `0x70005866d0` | `0x470` | 2 | inserts into hash table, rehashes with `__next_prime`, calls `f_70012059f0` | body read (batch 037) |
| `0x7000586b40` | `0x480` | 2 | inserts into hash table, rehashes with `__next_prime`, calls `f_7001206120` | body read (batch 037) |
| `0x7000587350` | `0xc0` | 0 | converts a time via mktime to chrono and stores it at `+0x8` | body read (batch 037) |
| `0x7000587478` | `0x18` | 0 | forwards field at `+0x48` to Dear `ImGui` helper `f_7000505950` | body read (batch 037) |
| `0x70005874c0` | `0x2d0` | 1 | `ImGui` debug panel tick: gated on byte `+0x838`, runs `f_7000587790` then tears down via `f_7000588740`... | body read (batch main-017) |
| `0x7000587790` | `0x380` | 1 | builds the `ImGui` node graph: allocates nodes, walks the list at `+0x38`, serializes group_size and... | body read (batch main-017) |
| `0x7000587b10` | `0x260` | 2 | `ImGui` node writer for the `group_size` field: builds a small name (bytes 6c 6f 63 61) and pushes... | body read (batch main-017) |
| `0x7000587e2c` | `0x1c4` | 1 | opens a file with fopen and parses it through `std::filebuf` | body read (batch 037) |
| `0x7000587ff0` | `0x724` | 1 | serializes one graph `node:` writes the node/link/pin/`selection` keys and `std::to_string` ids, th... | body read (batch main-017) |
| `0x7000588880` | `0x70` | 1 | calls Dear `ImGui` helper on objects at `+0x68` and `+0x80` | body read (batch 037) |
| `0x7000588b04` | `0x14` | 1 | `std::vector` length_error path at this`+0x4c0`, tail into `f_7000588b18` | body read (batch main-017) |
| `0x7000588b18` | `0x14` | 2 | `std::vector` length_error path at this`+0x4c0`, tail into `f_7000588b2c` (the `ImGui` container code) | body read (batch main-017) |
| `0x7000588ce4` | `0x7c` | 2 | library variant `operator[]`: switches on the tag at `+0x18` and asserts when the type is unsupported | body read (batch main-017) |
| `0x7000588d60` | `0x8c` | 2 | variant `push_back`: resets the tag at `+0x18` to 2, zeroes the payload pair and asserts on unsuppo... | body read (batch main-017) |
| `0x7000589120` | `0x5c4` | 1 | JSON value printer: emits `null`, `true`, `false` or the number through `std::ostream` | body read (batch main-017) |
| `0x7000589b08` | `0xc8` | 1 | fills the crash dying-message region: memsets `0x9e0` bytes with the build stamp and pool usage, th... | body read (batch main-017) |
| `0x7000589d18` | `0x14` | 2 | logs "`HInning: %d`": passes the inning number at `x1+0x5fc` to the formatter `f_700058a0e0` with the... | body read (batch main-017) |
| `0x7000589d2c` | `0x18` | 1 | logs "`Score: %d to %d`" from two ints, first zeroing the 16-byte string at `+0xd0` | body read (batch main-017) |
| `0x7000589d44` | `0xa4` | 1 | resets the screen-name block at `+0x160`: clears five `std::strings` from `+0x190` to `+0x1d0`, then writ... | body read (batch main-017) |
| `0x7000589de8` | `0x14` | 1 | formats "`Module: %s`" from the name at `x1+0x83e` into the buffer at `x0+0x40` | body read (batch main-017) |
| `0x7000589dfc` | `0xe8` | 1 | dumps the game-state header: inning, score and a stadium name with the `_Day`/`_Night` suffix cho... | body read (batch main-017) |
| `0x7000589ee4` | `0x1e8` | 1 | maps a game-mode/season code to its tag (`SEASON`, `PLYFFS`, `AMTEUR`, `HRDRBY`, `SPRNGT`), defau... | body read (batch main-017) |
| `0x700058a0cc` | `0x14` | 1 | logs "`Online: %d`" with the low bit of `x1` into the buffer at `x0+0x60` | body read (batch main-017) |
| `0x700058a164` | `0x9c` | 1 | resets the state block from `+0x8` to `+0xe0` to the none defaults and formats the `GameState`/`PauseSta`... | body read (batch main-017) |
| `0x700058a200` | `0x29c` | 0 | per-thread trace printer: formats the thread-tagged arrow line with `nn::os::GetCurrentThread`, the... | body read (batch main-017) |
| `0x700058a540` | `0x220` | 2 | loads `changelist.txt` into memory, atoi's the changelist number and prints the `ERROR` messages... | body read (batch main-017) |
| `0x700058a760` | `0xf0` | 0 | zeroes a chain of flag bytes reached through `+0xb88`, `+0xb90`, `+0xb98` up to `+0xbf8`; carries the pla... | body read (batch main-017) |
| `0x700058c368` | `0x2a0` | 4 | builds a texture file name with the `EXT_TEX` macro through snprintf and allocates it from the me... | body read (batch main-017) |
| `0x700058cb58` | `0x27c` | 3 | resolves a texture path with sprintf plus the `EXT_TEX` macro, allocates the aligned buffer, chec... | body read (batch main-017) |
| `0x700058cdd4` | `0xec` | 1 | one-time (`__cxa_guard`) setup of the texture-path helper: sprintf's the `EXT_TEX` name and caches it | body read (batch main-017) |
| `0x700058d770` | 0x4 | 1 | trampoline into `f_70005d14d0`, the two-string concatenator | body read (batch main-017) |
| `0x700058d908` | `0x18` | 6 | builds a `std::string` from `x1` but substitutes the `NONAME` literal when `x1` is null | body read (batch main-017) |
| `0x700058edb0` | `0x2b4` | 1 | lazily creates the `TemplateSetCache` hash map, sizing it with `std::__next_prime` and caching it a... | body read (batch main-017) |
| `0x7000590654` | `0x1c` | 2 | `std::vector` length_error path at this`+0x4c0` (`vector` tag), no tail call; 28-byte body with 2 traps | body read (batch main-017) |
| `0x7000590670` | `0x120` | 1 | `std::vector` growth: new capacity = size/8 + 1, allocates with operator new, aborts on overflow vi... | body read (batch main-017) |
| `0x7000590790` | `0x1ac` | 1 | `std::thread` launch helper: allocates the `0x10`-byte state, starts the thread and memsets the bookk... | body read (batch main-017) |
| `0x700059093c` | 0x4 | 1 | deleting destructor: tail-calls free on the object at `x0` (vtable `0x7002183f88` slot 1) | body read (batch main-017) |
| `0x7000590944` | 0x4 | 0 | deleting destructor of the twin vtable `0x7002183fb0` slot 1: tail-calls free | body read (batch main-017) |
| `0x7000590950` | 0x4 | 0 | deleting destructor: tail-calls free (vtable `0x7002183fd8` slot 1) | body read (batch main-017) |
| `0x70005909c0` | `0x294` | 1 | condition-variable wait loop under the mutex, raising `std::__throw_system_error` for an unlocked u... | body read (batch main-017) |
| `0x7000590c54` | `0x1c` | 46 | `std::string` length_error path: advances to this`+0x73b` and calls `__throw_length_error` with the... | body read (batch main-017) |
| `0x7000590ce0` | `0xa80` | 5 | `SCREAM` audio voice setup (712 lines): reads the fade-in offset and synth parameters, then dispatc... | body read (batch main-017) |
| `0x7000591760` | `0xa80` | 5 | twin of `0x7000590ce0`: identical 712-line `SCREAM` voice setup, but tail-calls `f_70005b1220` instead | body read (batch main-017) |
| `0x7000592220` | `0x214` | 1 | `SCREAM` audio: fills the descriptor at `+0x20`..`+0x38` and registers it through `f_700055df00` using th... | body read (batch main-017) |
| `0x7000592650` | `0x4e0` | 1 | creates the `Display Engine` object: `0x90`-byte allocation registered through `f_7000574620`, handle... | body read (batch main-017) |
| `0x7000592e70` | `0x80` | 5 | waits for the display kick, then releases with `f_70005a1d20` | body read (batch 038) |
| `0x7000593880` | `0x10` | 0 | deleting destructor stub: tail-calls free (vtable `0x7002184120` slot 1) | body read (batch main-017) |
| `0x70005948e0` | `0x190` | 1 | allocates memory with `MemAlign` and inserts the block under mutex | body read (batch 038) |
| `0x70005958fc` | `0x14` | 1 | `std::vector` length_error path at this`+0x4c0`, tail into `f_7000595910` | body read (batch main-017) |
| `0x7000595a9c` | `0x14` | 1 | `std::vector` length_error path at this`+0x4c0`, second hop to `f_7000595ab0` | body read (batch main-017) |
| `0x700059a690` | `0x3a84` | 1 | NVN device bring-up: resolves the `nvnDevice` entry points, builds and initialises the device, stor... | body read (batch main-017) |
| `0x700059e140` | `0x640` | 0 | handles kick completion and clears the fields at `+0x14` and `+0x1c` | body read (batch 038) |
| `0x700059e780` | `0x250` | 1 | vtable slot 195: resets the draw record at `+0xdb8` and recycles the `KickCompletion`/... | body read (batch main-017) |
| `0x700059f800` | `0x10e0` | 1 | system graphics init: sets the performance configuration, enables the file data cache, resolves N... | body read (batch main-017) |
| `0x70005a08e0` | `0x30` | 0 | allocator shim: `MemAlign` on the pool at `+0xf08` | body read (batch 038) |
| `0x70005a0960` | `0x140` | 3 | applies a performance-mode change, reading bytes at `+0xc55` | body read (batch 038) |
| `0x70005a0b00` | `0x190` | 1 | kick submission: takes the descriptor at `x2`, calls `f_70005a1100` and `f_70005aa190`, then starts the... | body read (batch main-017) |
| `0x70005a0ec0` | `0x100` | 1 | polls `nn::oe::TryPopNotificationMessage` for performance-mode changes (msg `0x1f`) and stores the ne... | body read (batch main-017) |
| `0x70005a1330` | `0x3d0` | 2 | ends a kick: frees the kick's resources, logs the end-kick and hang messages, then tails to f_700... | body read (batch main-017) |
| `0x70005a1700` | `0x2b0` | 179 | starts a kick (179 callers): logs the start-kick number, records the marker via `f_70005a2730` and... | body read (batch main-017) |
| `0x70005a19b0` | `0xe0` | 5 | clamps a requested kick slot against the counter at `+0xc68` and logs the hang warning when the rin... | body read (batch main-017) |
| `0x70005a1a90` | `0xe0` | 47 | ring-slot helper: tests the kick counter at `+0xc68`, warns when it is exhausted, then works on thi... | body read (batch main-017) |
| `0x70005a1da0` | `0x1b0` | 5 | submits a kick through the command context: ring check at `+0xc68`, `f_70005a1700` then finish in f_7... | body read (batch main-017) |
| `0x70005a2110` | `0x60` | 1 | creates Display Engine and System Graphics once, guarded by `+0xc48` | body read (batch 038) |
| `0x70005a25e0` | `0x150` | 1 | kick-completion bookkeeping: registers/unregisters the current thread and links the `FluxDependenc`... | body read (batch main-017) |
| `0x70005a2730` | `0x13c` | 1 | records the calling thread for a kick: takes `+0xc90` and `nn::os::GetCurrentThread`, then unregister... | body read (batch main-017) |
| `0x70005a286c` | `0x14` | 1 | `std::vector` length_error path at this`+0x4c0`, tail into `f_70005a2880` | body read (batch main-017) |
| `0x70005a3dc0` | `0x360` | 1 | creates the depth buffer and post-resolve display targets, then submits | body read (batch 038) |
| `0x70005a4120` | `0x534` | 1 | sets up the display buffers: stores width/height at [`+0xcd0`]`+0x28` and creates the colour/depth di... | body read (batch main-017) |
| `0x70005a4654` | `0xdc` | 2 | rebuilds the post-resolve target and resubmits the frame | body read (batch 038) |
| `0x70005a4ba8` | `0x7c8` | 2 | creates the render targets `MainRenderTarget`, `DepthTarget` and the `PostResolveTarget` pair, st... | body read (batch main-017) |
| `0x70005a5c10` | `0x6e0` | 1 | builds a pass/shader name with sprintf, memcpys it into a new buffer and registers it through f_7... | body read (batch main-017) |
| `0x70005a63d0` | `0x54c` | 15 | allocates and formats a two-part resource name from the entry at `+0x9c0` using `MemAlign` on the cur... | body read (batch main-017) |
| `0x70005a6970` | `0x280` | 3 | case-insensitive name lookup over an array, returns match or 0 | body read (batch 039) |
| `0x70005a6c40` | `0x3ac` | 5 | case-insensitive three-level lookup, returns int field at `+0xc` | body read (batch 039) |
| `0x70005a7080` | `0x14` | 2 | `std::vector` length_error path at this`+0x4c0`, tail into `f_70005a7094` | body read (batch main-017) |
| `0x70005a726c` | `0x18` | 0 | unlinks the pointer read from `x0` then frees it | body read (batch 039) |
| `0x70005a7284` | `0x18` | 0 | second unlink-and-free pair: stores next then frees node | body read (batch 039) |
| `0x70005a7690` | `0x30` | 0 | chooses command-buffer or control-memory allocator by mode | body read (batch 039) |
| `0x70005a76c0` | `0x1e0` | 1 | returns a command buffer's memory: reads the allocator at `+0xd00`/`+0xd38`, logs the free line and r... | body read (batch main-017) |
| `0x70005a78a0` | `0x260` | 1 | frees a control plus command buffer pair, gated on bytes `+0x150`/`+0x151`, logging its own free line | body read (batch main-017) |
| `0x70005a7d44` | `0x2dc` | 2 | dumps a command buffer to a numbered .bin file through the file vtable at `+0xd98`, copying the dat... | body read (batch main-017) |
| `0x70005a82f0` | `0x2f0` | 1 | allocates a command buffer from the pool at `+0xd00` and logs the alloc line with its size | body read (batch main-017) |
| `0x70005a85e0` | `0x2d4` | 2 | allocates the control-memory half of a command buffer and logs the matching alloc line | body read (batch main-017) |
| `0x70005a88b4` | `0x1cc` | 2 | copies data with memcpy then virtual-dispatches via `+0x908` | body read (batch 039) |
| `0x70005a8b30` | `0x2ac` | 1 | copies command-buffer bytes with memcpy then tail-calls `f_70005a8df0` | body read (batch 039) |
| `0x70005a8ddc` | `0x14` | 2 | `std::vector` length_error path at this`+0x4c0`, tail into `f_70005a8df0` | body read (batch main-017) |
| `0x70005a8e4c` | `0x68` | 1 | allocates a `0x230`-byte object, zeroes tail, stores at `+0x8` | body read (batch 039) |
| `0x70005a8eb4` | `0x1c` | 0 | vtable slot 10: frees the command buffer at `[x0+0x8]` through `f_70005a76c0` and returns 0 | body read (batch main-017) |
| `0x70005a8ed8` | `0x58` | 1 | creates the `FastClearCompute` and `SingleThreadClearCompute` programs via `f_70005a6c40` and cache... | body read (batch main-017) |
| `0x70005a8f40` | `0x78` | 0 | destructor releases children then frees, uses `+0x107000` region | body read (batch 039) |
| `0x70005a9070` | `0x54` | 0 | frees every node in the list reached from `+0x10` | body read (batch 039) |
| `0x70005a90c4` | `0xa8` | 3 | allocates a `0x230`-byte object and forwards to `f_70005a78a0` | body read (batch 039) |
| `0x70005a916c` | `0x80` | 0 | vtable slot 11: relinks the node (`x1+0x8` and `+0x158`), logs the `InitializeFrom` line and dispatches... | body read (batch main-017) |
| `0x70005a91f4` | `0xf8` | 1 | vtable slot 12: resets the allocator block at this`+0x108000+0xf58` with the null labels and frees... | body read (batch main-017) |
| `0x70005a948c` | `0x1c8` | 1 | loads the clear and copy compute programs (`Clear`, `Clear_FP32`, `DummyPrograms`,... | body read (batch main-017) |
| `0x70005a9654` | `0x1bc` | 1 | converts two colour components with powf and packs them | body read (batch 039) |
| `0x70005a9960` | `0x684` | 3 | full-screen quad pass: binds the quad constant buffer, issues the draw via `f_70005a8b18` and resto... | body read (batch main-017) |
| `0x70005aa510` | `0x3c0` | 1 | issues a quad draw through `f_70005a9960` (quadConstBuffer) | body read (batch 039) |
| `0x70005aa8d0` | `0xb70` | 2 | constructs a mutex-guarded container with thread-local destructor | body read (batch 039) |
| `0x70005acd30` | `0x98` | 0 | destructor storing a vtable-derived pointer at +0 then freeing | body read (batch 039) |
| `0x70005ad300` | `0x370` | 2 | copies a hash table, sizing buckets with `__next_prime` | body read (batch 039) |
| `0x70005ad670` | `0x260` | 1 | allocates 8-aligned bucket storage and constructs entries | body read (batch 039) |
| `0x70005adb80` | `0xe0` | 2 | copies `0xf4` bytes of record state with memcpy | body read (batch 039) |
| `0x70005af4f4` | `0x314` | 61 | allocates width*height graphics memory and fills the descriptor | body read (batch 039) |
| `0x70005afe4c` | `0x13c` | 8 | zero-fills a `0x4000`-byte region at `+0x410` | body read (batch 039) |
| `0x70005b0720` | `0x580` | 2 | GPU-state emission path building a command batch | body read (batch 039) |
| `0x70005b1220` | `0x60` | 8 | `SCREAM` voice dispatch: saves `x6`, calls `f_70005d8be0` then tail-calls `f_70005b0720` with `x5` = the sa... | body read (batch main-017) |
| `0x70005b1280` | `0x60` | 8 | `SCREAM` voice dispatch twin: same body but tail-calls `f_70005b0ca0` instead of `f_70005b0720` | body read (batch main-017) |
| `0x70005b12e0` | `0xb0` | 1 | attaches an object at `+0x380` to s_pEngineGraphicsContext | body read (batch 039) |
| `0x70005b19d0` | `0x10` | 7741 | free() shim: tail-calls the allocator's free at `f_70005b2da0` (7741 callers) | body read (batch main-017) |
| `0x70005b19e0` | `0x1b0` | 0 | nninitStartup: queries memory info, sets the heap size and allocates the memory blocks before the... | body read (batch main-017) |
| `0x70005b1b90` | `0x20` | 0 | forwards to the `nn::mem::StandardAllocator` routine at `f_7001c20e90` with this+0 as `x0` | body read (batch main-017) |
| `0x70005b1bb0` | `0x20` | 0 | null-guarded forwarder to the `nn::mem::StandardAllocator` routine at `f_7001c20ea0` | body read (batch main-017) |
| `0x70005b1bd0` | `0x3d0` | 1 | starts up the memory pools: `TEX GPU`, `LRU GPU`, `ShaderBank`, `Scratch` and the persistent onio... | body read (batch main-017) |
| `0x70005b1fb0` | `0x120` | 1 | lazily allocates the `0x1000`-byte "`Persistent Onion`" block with memalign and stores it in the po... | body read (batch main-018) |
| `0x70005b20d0` | `0x1c0` | 1 | copies the pointer at `+0x178` into the `+0xd18` record and allocates the "`Persistent Shader Memory`... | body read (batch main-018) |
| `0x70005b2290` | `0xd0` | 1 | releases the "`Global`" pool object held at `+0xdc8` and re-reads the g_currentMemoryPool thread local | body read (batch main-018) |
| `0x70005b2360` | `0x1f0` | 2 | graphics-pool allocation of the size in `x1` that reports failure through the `MemAlign` message; 3 i... | body read (batch main-018) |
| `0x70005b2550` | `0xb0` | 20 | graphics-pool allocation entry taking size `x1` plus `x2`/`x3`, short-circuited by the pointer at `+0xd1`... | body read (batch main-018) |
| `0x70005b2810` | `0x30` | 2 | aligned allocation from the allocator at `+0xd38` | body read (batch 039) |
| `0x70005b29c0` | `0x210` | 1 | writes the "`alloc_failed_report.txt`" dump for a failed allocation (strlen, `__cxa_guard`, file cl... | body read (batch main-018) |
| `0x70005b2bd0` | `0x130` | 33 | allocation wrapper reporting failure to `alloc_failed_report.txt` | body read (batch 039) |
| `0x70005b2da0` | `0xa0` | 69 | free path through `nn::mem::StandardAllocator` at `+0xd08` | body read (batch 039) |
| `0x70005b2f50` | `0x150` | 1 | prints allocator statistics and reports a failed allocation | body read (batch 039) |
| `0x70005b30a0` | `0x10` | 4060 | operator new: forwards the requested size straight to the C++ allocator at `0x70005b2bd0` | body read (batch main-018) |
| `0x70005b30b0` | `0x10` | 634 | operator new[]: the array form of the allocator, 634 callers, tail to `0x70005b2bd0` | body read (batch main-018) |
| `0x70005b30c0` | `0x10` | 2 | second operator new entry point in the image, only two call sites, same allocator tail | body read (batch main-018) |
| `0x70005b30d0` | `0x10` | 0 | operator new[] entry with no callers in the image, forwarding to the allocator | body read (batch main-018) |
| `0x70005b30e0` | `0x10` | 820 | free: forwards the block to the `StandardAllocator` free path at `0x70005b2da0` (820 callers) | body read (batch main-018) |
| `0x70005b30f0` | `0x10` | 0 | free alias with no callers, an 8-line tail into the free path `f_70005b2da0` | body read (batch main-018) |
| `0x70005b3100` | 0x4 | 0 | 4-byte free entry point: unconditional tail to the free path, no callers | body read (batch main-018) |
| `0x70005b3168` | `0x18` | 2 | copies a `0x84`-byte descriptor with memcpy | body read (batch 039) |
| `0x70005b35d0` | `0x100` | 4 | searches the program array at `+0xc8` by strcmp | body read (batch 039) |
| `0x70005b3770` | `0x2bf0` | 2 | resolves shader attribute and builtin names (`gl_PrimitiveID`, `gl_VertexIndex`,... | body read (batch main-018) |
| `0x70005b68d0` | `0x11a0` | 1 | builds an NVN shader input layout, matching the named attributes and reporting the `CreateInputLay`... | body read (batch main-018) |
| `0x70005b7b8c` | `0x274` | 2 | inserts an input-layout element, shifting the vector with memmove | body read (batch 039) |
| `0x70005b7e00` | `0x170` | 2 | destroys input-layout vector storage, deleting its array | body read (batch 039) |
| `0x70005b7f7c` | `0x14` | 1 | vector length_error throw helper for the `vector` at `x0+0x4c0`, chaining on to `f_70005b7f90` | body read (batch main-018) |
| `0x70005b7f90` | `0x14` | 2 | second link of the `vector` length_error chain: throws for the `vector` at `x0+0x4c0` then tails f_... | body read (batch main-018) |
| `0x70005b7fa4` | `0x14` | 3 | third link of the `vector` length_error chain, reached from the shader parser, tailing `f_70005b7fb8` | body read (batch main-018) |
| `0x70005b7fb8` | `0x18` | 2 | final link of the `vector` length_error chain: throws and returns, no chained tail call | body read (batch main-018) |
| `0x70005b9af8` | `0x18` | 1 | single-caller `vector` length_error throw at `+0x4c0` with no chained continuation, terminal throw | body read (batch main-018) |
| `0x70005b9b10` | `0x360` | 1 | grows a hash table, allocating buckets via `__next_prime` | body read (batch 039) |
| `0x70005b9e70` | `0x260` | 1 | allocates 8-aligned bucket array and constructs nodes | body read (batch 039) |
| `0x70005bad40` | `0x180` | 2 | compares two table entries by their name strings | body read (batch 039) |
| `0x70005baec0` | `0x190` | 3 | three-way key comparison using strcmp and an int field | body read (batch 039) |
| `0x70005bb050` | `0x260` | 1 | equality test combining the key comparison helpers | body read (batch 039) |
| `0x70005bb2b0` | `0x12c` | 3 | compares keys then reports mismatch via `f_700000e650` | body read (batch 039) |
| `0x70005bb3dc` | `0x14` | 2 | vector length_error throw at `+0x4c0` reached from the input-layout builder, chaining to `f_70005bb3f0` | body read (batch main-018) |
| `0x70005bb530` | `0x20` | 3 | terminal `vector` length_error throw at `+0x4c0` with three callers, 32-byte body and three traps | body read (batch main-018) |
| `0x70005bb550` | `0x250` | 5 | rebuilds the shader resource list, moving entries with memmove | body read (batch 039) |
| `0x70005bd170` | `0x80` | 173 | copies a `0xf4`-byte state block and mirrors flag `+0x1ec` | body read (batch 039) |
| `0x70005bd360` | `0xc0` | 2 | finds a program by name using strcmp | body read (batch 039) |
| `0x70005bddd0` | `0xd0` | 2 | name lookup then adjusts the `+0xf40` region pointer | body read (batch 039) |
| `0x70005bdea0` | `0xe0` | 3 | strcmp lookup walking the list at `+0xa8` | body read (batch 039) |
| `0x70005bdf80` | `0x1c0` | 1 | combines lookup helpers to match a shader by name | body read (batch 039) |
| `0x70005be140` | `0xb0` | 3 | name lookup wrapper adjusting the `+0xf40` pointer | body read (batch 039) |
| `0x70005be290` | `0x270` | 1 | interns a name string in the table at `+0xbc8` | body read (batch 039) |
| `0x70005be500` | `0x4a0` | 1 | hash-table lookup or insert comparing keys with memcmp | body read (batch 039) |
| `0x70005bec40` | `0x230` | 1 | key comparison via memcmp then tail into `f_70005c1610` | body read (batch 039) |
| `0x70005beec0` | `0x90` | 12 | guarded lazy initialisation of the "`Texture`" class object, returning the instance at `+0xd60` | body read (batch main-018) |
| `0x70005bf000` | `0x130` | 2 | constructs a Flux class-broker handle from `+0x1f8` | body read (batch 039) |
| `0x70005bf544` | `0x24` | 0 | deleting destructor: `f_70005bf130` then free | body read (batch 039) |

</details>
<details>
<summary><code>0x70005c0000</code> to <code>0x70005fffff</code> · 177 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| `0x70005c00e0` | `0xd4` | 4 | copies a `0x40`-byte name into `+0x98` with strncpy | body read (batch 039) |
| `0x70005c0260` | `0x518` | 1 | decodes a stream, logging failures with `%s` and `%d` | body read (batch 039) |
| `0x70005c0798` | `0x78` | 0 | broadcasts a method call via Method_Broadcaster at `+0x220` | body read (batch 039) |
| `0x70005c0810` | `0x308` | 1 | creates a `0x50`-byte "`Method_Broadcaster`" node with operator new and registers it via `f_7000607000` | body read (batch main-018) |
| `0x70005c0c1c` | `0x38` | 0 | invokes the callback at `+0x40` through its vtable slot `+0x30`, raising bad_function_call when it is... | body read (batch main-018) |
| `0x70005c0c54` | 0x4 | 1 | tail call into the `"Method_Describe"` helper `f_7000607000` | body read (batch main-018) |
| `0x70005c0c58` | `0x1c0` | 0 | creates a `0x50`-byte broadcast node and inserts it | body read (batch 039) |
| `0x70005c0f90` | `0x380` | 204 | inserts a node into the broadcaster map, growing when needed | body read (batch 039) |
| `0x70005c1310` | `0x260` | 1 | allocates the 8-aligned bucket array for the map | body read (batch 039) |
| `0x70005c1570` | `0x14` | 205 | vector length_error throw at `+0x4c0` chaining into the empty `f_70005c1584`; 205 callers | body read (batch main-018) |
| `0x70005c1588` | 0x4 | 0 | vtable slot 1 deleting-destructor thunk: tail into free | body read (batch main-018) |
| `0x70005c158c` | `0x28` | 0 | allocates a `0x10`-byte handle holding a vtable-derived pointer | body read (batch 039) |
| `0x70005c15cc` | 0x4 | 0 | vtable slot 5 deleting thunk: tail into free | body read (batch main-018) |
| `0x70005c15d0` | `0x40` | 0 | vtable slot 6: formats the "`%s %d x %d`" description, clamping the `+0x54`/`+0x56` dimensions to at... | body read (batch main-018) |
| `0x70005c1770` | `0x90` | 0 | vtable slot 1: guarded lazy init returning the "`Texture`" instance at `+0xd60` | body read (batch main-018) |
| `0x70005c1800` | `0xf4` | 0 | vtable slot 2: takes the lazy "`Texture`" instance and refreshes the `+0xa8` handle through f_70005... | body read (batch main-018) |
| `0x70005c1c70` | `0x1c0` | 1 | registers the class label produced by `DEFINE_CLASSLABEL` for "`Texture`" and prints it with puts | body read (batch main-018) |
| `0x70005c22bc` | `0x88c` | 3 | copies one texture surface into another with swizzling, logging source and destination names | body read (batch main-018) |
| `0x70005c2ce8` | `0x320` | 2 | maps a pixel format to `BC1_UNORM_NO_ALPHA` and creates the texture | body read (batch 039) |
| `0x70005c3270` | `0x1dc` | 1 | uploads a BC1 texture: creates it then commits via `f_7000595460` | body read (batch 039) |
| `0x70005c344c` | `0x174` | 1 | allocates a texture object and initialises its header | body read (batch 039) |
| `0x70005c3958` | `0x28` | 0 | deleting destructor: `f_70005c3690` then free | body read (batch 039) |
| `0x70005c3980` | `0x2a0` | 0 | locked insert into a mutex-guarded map via `f_70005c6a20` | body read (batch 039) |
| `0x70005c3c20` | `0x470` | 2 | mutex-protected map update calling `f_70005c6a20` | body read (batch 039) |
| `0x70005c4090` | `0x2f0` | 1 | locked lookup in the map at `+0x40000` via `f_70005c7dd0` | body read (batch 039) |
| `0x70005c49a0` | `0xa50` | 1 | long mutex-guarded rebuild of the `+0x40000` container | body read (batch 039) |
| `0x70005c57b0` | `0x270` | 1 | mutex-guarded insertion keyed by the `+0x20f` flag | body read (batch 039) |
| `0x70005c5a20` | `0x670` | 2 | streams a file, reporting failures as `%s` (`%d`) | body read (batch 039) |
| `0x70005c6090` | `0x8f0` | 1 | allocates a shared object and builds its control block | body read (batch 039) |
| `0x70005c6980` | `0xa0` | 1 | walks and frees a node chain starting at `x1` | body read (batch 039) |
| `0x70005c700c` | 0x4 | 0 | 4-byte thunk with no callers: tail into free | body read (batch main-018) |
| `0x70005c7194` | `0x1c` | 1 | terminal `vector` length_error throw at `+0x4c0`, 12 lines with two trap sites | body read (batch main-018) |
| `0x70005c71b0` | `0x3a0` | 1 | grows a hash map: allocates buckets and rehashes | body read (batch 039) |
| `0x70005c7550` | `0x260` | 2 | allocates 8-aligned bucket storage for the map | body read (batch 039) |
| `0x70005c77b0` | `0x3c0` | 2 | second map-growth path allocating buckets | body read (batch 039) |
| `0x70005c7b70` | `0x260` | 1 | allocates the bucket array and constructs nodes for growth | body read (batch 039) |
| `0x70005c81d0` | `0x3b0` | 1 | grows another map: allocate buckets then rehash | body read (batch 039) |
| `0x70005ca0c4` | `0x14` | 2 | vector length_error throw at `+0x4c0` chaining into `f_70005ca0d8`, reached from two sites | body read (batch main-018) |
| `0x70005ca0d8` | `0x18` | 2 | terminal `vector` length_error throw, 11 lines, 24-byte body with one trap site | body read (batch main-018) |
| `0x70005cb800` | `0x160` | 1 | constructs a thread with its mutex and condition variable | body read (batch 040) |
| `0x70005cc994` | 0x4 | 1 | vtable slot 1 deleting-destructor thunk: tail into free | body read (batch main-018) |
| `0x70005cc9d8` | 0x4 | 0 | vtable slot 1 thunk: tail into free | body read (batch main-018) |
| `0x70005cca6c` | 0x4 | 0 | 4-byte non-virtual thunk with no callers: tail into free | body read (batch main-018) |
| `0x70005cca70` | `0x20` | 1 | vector length_error throw at `+0x4c0`, 13 lines, 32-byte body with three traps | body read (batch main-018) |
| `0x70005ccc4c` | `0x14` | 3 | vector length_error throw at `+0x4c0` chaining into `f_70005ccc60`, three callers | body read (batch main-018) |
| `0x70005ccc60` | `0x20` | 3 | terminal `vector` length_error throw, 13 lines, 32-byte body with three traps | body read (batch main-018) |
| `0x70005ccc80` | `0x70` | 0 | destroys the `std::promise` at `+0x20` and releases the shared controls listed at `+0x10` | body read (batch main-018) |
| `0x70005cccf0` | `0x70` | 0 | deleting variant: destroys the promise at `+0x20` and the `+0x10` shared list, then frees the object | body read (batch main-018) |
| `0x70005cd9d0` | `0x20` | 1 | vector length_error throw at `+0x4c0`, 13 lines, 32-byte body with three traps | body read (batch main-018) |
| `0x70005cef54` | `0x6c` | 2 | validates the TX12 texture magic then tail-calls `f_70005cea40` | body read (batch 040) |
| `0x70005cefc0` | `0x190` | 6 | allocates and memsets vector storage from the pool | body read (batch 040) |
| `0x70005cf380` | `0x5e0` | 3 | loads a stadium texture, building the path from /Stadiums/ | body read (batch 040) |
| `0x70005cf960` | `0xf00` | 1 | loads stadium textures by building "`/Stadiums/`" paths and calling `f_700058c368` with the .$(EXT_... | body read (batch main-018) |
| `0x70005d0a2c` | `0x24` | 1 | constructs a `std::string` from the given string view | body read (batch 040) |
| `0x70005d0a50` | `0xf8` | 1 | upper-cases a string in place with toupper | body read (batch 040) |
| `0x70005d0b48` | `0x1e8` | 1 | allocates a `0x70`-byte asset named with .$(`EXT_TEX`) | body read (batch 040) |
| `0x70005d14d0` | `0x1f0` | 1 | composes a texture-set name with sprintf "`%s%s`" and activates it through `TextureSet`::s_pActiveT... | body read (batch main-018) |
| `0x70005d16c0` | `0x184` | 1 | allocates and memsets an array from the memory pool | body read (batch 040) |
| `0x70005d1844` | `0x14` | 1 | vector length_error throw at `+0x4c0` chaining into `f_70005d1858`, single caller | body read (batch main-018) |
| `0x70005d2744` | `0x140` | 1 | creates the "`ScratchTexturePool`" resources: `YonDepthTexture`, the texture hash cache, the blac... | body read (batch main-018) |
| `0x70005d2884` | `0x1d0` | 1 | builds the "`Tex Hash Cache`" LRU pools ("`LRU SMALL GPU`", "`LRU CPU`", "`TEX CPU`") through f_7... | body read (batch main-018) |
| `0x70005d2aa0` | `0x1348` | 1 | creates the built-in solid-colour textures (`BlackTexture`, `DarkTexture`, `Gray50`, `RedTexture`... | body read (batch main-018) |
| `0x70005d3de8` | `0x240` | 1 | creates the main render frame buffer, depth buffer and display depth buffer and registers them in... | body read (batch main-018) |
| `0x70005d4028` | `0x3e0` | 1 | names the per-thread scratch pools, formatting "`TextureScratchPool_WorkerThread #%d`" then copyi... | body read (batch main-018) |
| `0x70005d49c0` | `0x500` | 5 | decodes a texture stream, reporting failures via `f_70005d5db0` | body read (batch 040) |
| `0x70005d54f8` | 0x4 | 0 | vtable slot 1 deleting-destructor thunk: tail into free | body read (batch main-018) |
| `0x70005d55ac` | `0x14` | 3 | vector length_error throw at `+0x4c0` chaining into `f_70005d55c0`, three callers | body read (batch main-018) |
| `0x70005d5db0` | `0x250` | 7 | per-entry (stride `0x14`) zlib inflate and copy loop, reporting through the "Failed for `%s` (`%d`) str... | body read (batch main-018) |
| `0x70005d6140` | `0x184` | 1 | allocates and memsets vector storage from the pool | body read (batch 040) |
| `0x70005d62c4` | `0x14` | 1 | vector length_error throw at `+0x4c0` chaining into `f_70005d62d8`, single caller | body read (batch main-018) |
| `0x70005d6390` | `0x610` | 1 | decodes a compressed texture stream, size from `+0x1c0` | body read (batch 040) |
| `0x70005d69a0` | `0x270` | 1 | retries a stream decode, yielding with sched_yield | body read (batch 040) |
| `0x70005d7e60` | `0xaa0` | 1 | builds a vertex input layout from the `kFloat_32`/`kFloat_16`/kFP_* format names, taking it from... | body read (batch main-018) |
| `0x70005d8be0` | `0x2a0` | 6 | creates an NVN shader input layout, logging errors | body read (batch 040) |
| `0x70005d91a0` | `0x1a0` | 1 | parses a "`BufferDesc`" node: allocates a copy of its `name` (default "`<unnamed>`") with strcpy | body read (batch main-018) |
| `0x70005d9340` | `0x33c` | 1 | parses a `ProgressiveMesh` node: reads the `procedural`/`instancing`/`blendshapes` booleans and bui... | body read (batch main-018) |
| `0x70005d967c` | `0x174` | 1 | constructs an "`InputLayout`" object from its `BufferDesc` children via operator new and `f_70005d`... | body read (batch main-018) |
| `0x70005d9ab0` | `0x1e0` | 20 | registers an input layout, deduplicating through the pool | body read (batch 040) |
| `0x70005da810` | `0x400` | 1 | runs a deferred resource build when the flag byte at `+0x8` is set, using "`<empty>`" as the defaul... | body read (batch main-018) |
| `0x70005dad20` | `0x2b8` | 1 | parses a "`ComponentDesc`" node (`semantic`, `format`, `name`) and registers the component | body read (batch main-018) |
| `0x70005dd060` | `0x20` | 2 | vector length_error throw at `+0x4c0`, 13 lines, 32-byte body with three traps | body read (batch main-018) |
| `0x70005dd430` | `0x200` | 16 | nlohmann JSON iterator `operator->`: asserts the object/array iterator is not at end() before der... | body read (batch main-018) |
| `0x70005dd630` | `0x180` | 17 | serialises a component into nlohmann JSON | body read (batch 040) |
| `0x70005dd7b0` | `0x1d0` | 17 | second copy of the nlohmann iterator `operator->` assert path with the same object and array end(... | body read (batch main-018) |
| `0x70005dd980` | `0x180` | 18 | writes a component object into nlohmann JSON | body read (batch 040) |
| `0x70005dde6c` | `0x14` | 9 | vector length_error throw at `+0x4c0` chaining into `f_70005dde80`, nine callers | body read (batch main-018) |
| `0x70005ddf40` | `0x90` | 3 | guarded lazy init returning the "`Engine::ePrecompiledBlending`" object at `+0x430` | body read (batch main-018) |
| `0x70005ddfd0` | `0x220` | 0 | initialises render-state objects including blend mode kMODULATE_ALPHA_SATURATE | body read (batch 040) |
| `0x70005de1f0` | `0x560` | 1 | vtable slot 205: fills the blend-mode record at `+0xdc8` from the `kMODULATE`/`kDECAL`/`kADDITIVE`... | body read (batch main-018) |
| `0x70005ded00` | `0x90` | 5 | guarded lazy init returning the "`EventMan::SetInterfaceType`" object at `+0x648` | body read (batch main-018) |
| `0x70005dee24` | `0x78ec` | 1 | registers the game's event name table (`ABSChallengeStart`, `AISceneFinish`, `AmbushHitting`, ...... | body read (batch main-018) |
| `0x70005e7a9c` | `0x154` | 1 | debug knuckle-seed print: logs "`*(*(*(*(*(*( KNUCLE SEED %d`" and drives the seed path via f_700... | body read (batch main-018) |
| `0x70005e872c` | 0x4 | 0 | vtable slot 1 deleting thunk: tail into free | body read (batch main-018) |
| `0x70005e95d0` | `0x460` | 1 | registers a Flux entry class under a global label | body read (batch 040) |
| `0x70005e9a30` | `0x200` | 1 | creates the "`FluxEntryClassBroker`" singleton with operator new and registers the entry class th... | body read (batch main-018) |
| `0x70005e9e6c` | `0xb0` | 1 | guarded lazy init of the "`FluxEntryClassBroker`" instance, returning the object at `+0x6e8` | body read (batch main-018) |
| `0x70005eadd0` | `0x380` | 2 | grows hash table: `__next_prime` bucket count, then allocates nodes | body read (batch 041-a) |
| `0x70005eb5ec` | `0x14` | 8 | vector length_error throw at `+0x4c0` chaining into `f_70005eb600`, eight callers | body read (batch main-018) |
| `0x70005ed0f0` | `0x90` | 1 | guarded lazy init returning the "`FluxDependency`" object at `+0xbe8` | body read (batch main-018) |
| `0x70005ed220` | `0xcd4` | 1 | builds the debug/editor UI panels (`ColorTab`, `Visibility`, `EditableArchives`,... | body read (batch main-018) |
| `0x70005edef4` | `0x1ec` | 1 | one-time init of member `+0x5f8` under mutex and guard | body read (batch 041-a) |
| `0x70005eed00` | `0x190` | 1 | compares two "`FluxDependency`" handles by pointer and re-registers when they differ or are non-null | body read (batch main-018) |
| `0x70005eee90` | `0x470` | 1 | resolves the "`FluxDependency`" registry at `+0x5c0` and applies each dependency via `f_70005ec9ec` a... | body read (batch main-018) |
| `0x70005ef9a4` | `0x1d0` | 1 | calls `f_70005ef740` then scales the result with powf | body read (batch 041-a) |
| `0x70005f0278` | `0x1c8` | 2 | invokes Method_OnDestroyNode on the node then releases it | body read (batch 041-a) |
| `0x70005f1148` | `0x90` | 0 | guarded lazy init returning the singleton at `+0xbd8` | body read (batch 041-a) |
| `0x70005f11d8` | `0xf4` | 0 | guarded init at `+0xbd8` then tail `f_70005f14ec` | body read (batch 041-a) |
| `0x70005f1500` | `0x90` | 0 | guarded lazy init returning the singleton at `+0xbc8` | body read (batch 041-a) |
| `0x70005f1590` | `0xf4` | 0 | guarded init at `+0xbc8` then tail `f_70005f1c6c` and free | body read (batch 041-a) |
| `0x70005f18b0` | `0x10` | 0 | boolean getter on the `FluxDependency` object: 1 when the field at `+0x100` is non-zero | body read (batch main-019) |
| `0x70005f18c0` | `0x90` | 0 | guarded lazy init that returns the `std::string` "`FluxDependency`" at class data `+0xbe8` | body read (batch main-019) |
| `0x70005f1950` | `0xf4` | 0 | releases the `+0xa8` member of the `FluxDependency` name holder and closes the guarded init block | body read (batch main-019) |
| `0x70005f1c70` | 0x4 | 0 | frees the object at `x0` (tail to operator delete / free) | body read (batch main-019) |
| `0x70005f1c74` | `0x1c` | 2 | vector length-error helper: throws for the `std::vector` at `+0x4c0` of `x0` | body read (batch main-019) |
| `0x70005f3fd0` | `0xf0` | 1 | computes an atan2f angle and builds the rotation with sinf/cosf | body read (batch 041-a) |
| `0x70005f40c0` | `0x110` | 3 | computes a rotation from the angle at `x0+0x18` with sinf/cosf | body read (batch 041-a) |
| `0x70005f4380` | `0x60` | 2 | reports deleted-object misuse then constructs the object at frame`-0x8` | body read (batch 041-b) |
| `0x70005f43e0` | `0x40` | 2 | Flux float attribute conversion: converts the float at `x2` and appends it with the "`%.5f`" format... | body read (batch main-019) |
| `0x70005f4420` | `0x200` | 0 | convert-attribute slot 209: maps the hint enum "`NoHint`"/"`Translation`"/"`DirectionUp`"/"... | body read (batch main-019) |
| `0x70005f4620` | `0x90` | 2 | guarded lazy init returning the `std::string` "`Method_RecurseGroup`" at class data `+0xde0` | body read (batch main-019) |
| `0x70005f4800` | `0x570` | 3 | walks the "`NodeList`" at `+0x0` and serialises each node, borrowing temporaries from the memory/gr... | body read (batch main-019) |
| `0x70005f4ec0` | `0x90` | 22 | guarded lazy init returning the `std::string` "`FluxGroup`" at class data `+0xdf0` (plain call, 22 ca... | body read (batch main-019) |
| `0x70005f6644` | `0x11c` | 4 | tests bit 11 of the 24-bit flags at `+0x5c` of the "`FluxGroup`" at `+0x0`, then runs the guarded typ... | body read (batch main-019) |
| `0x70005f6fbc` | `0x208` | 2 | recursive group pass that first initialises the "`Method_RecurseGroup`" label at `+0xde0`, then wal... | body read (batch main-019) |
| `0x70005f7310` | `0x330` | 2 | recurse-group visitor that matches child nodes by handle through `f_7000604c60`/`f_7000604d30`/f_7000... | body read (batch main-019) |
| `0x70005f7640` | `0x230` | 2 | same handle-matching recursion, entering through the child list at `+0x8` of the group node | body read (batch main-019) |
| `0x70005f7ce0` | `0x220` | 1 | sorts the node array with qsort then visits it via `f_70005f7f00` | body read (batch 041-b) |
| `0x70005f86f0` | `0x260` | 0 | dispatches the `FluxNodeGroup` vtable at `+0x7a0` to build the group's node tree, calling `f_70005f8`... | body read (batch main-019) |
| `0x70005f8950` | `0x310` | 1 | clones a node: operator new of `0x50` bytes, children copied via `f_70005f9df0`, name from "Method_De... | body read (batch main-019) |
| `0x70005f8c60` | `0x210` | 1 | clones a `0x30`-byte node and forwards the "`Method_Broadcaster`" name via `f_70006076c0` | body read (batch main-019) |
| `0x70005f8e70` | `0x260` | 1 | clone that first initialises the "`Method_RecurseGroup`" label at `+0xde0`, then copies the node wi... | body read (batch main-019) |
| `0x70005f90d0` | `0x310` | 1 | clone of the `FluxNodeGroup` node: `0x50` bytes via operator new, children copied via `f_70005fa558` | body read (batch main-019) |
| `0x70005f93e0` | `0x310` | 1 | clone of the NLjson node: `0x50` bytes via operator new, children copied via `f_70005fa9e4` | body read (batch main-019) |
| `0x70005f96f0` | `0x204` | 1 | clone of the `ImGui`-tree node: `0x30` bytes via operator new, named through the Dear `ImGui` helper f_... | body read (batch main-019) |
| `0x70005f9a34` | 0x4 | 0 | frees the node object at `x0` (tail to free); slot 1 of vtable `0x70021847a0` | body read (batch main-019) |
| `0x70005f9a70` | 0x4 | 0 | frees the object at `x0` (tail to free); slot 5 of vtable `0x70021847a0` | body read (batch main-019) |
| `0x70005f9c2c` | 0x4 | 1 | tail-calls the `"Method_Describe"` name accessor `f_7000607000` (vtable slot 3) | body read (batch main-019) |
| `0x70005f9f48` | 0x4 | 0 | frees the object at `x0` (tail to free); slot 1 of vtable `0x7002184820` | body read (batch main-019) |
| `0x70005f9f84` | 0x4 | 0 | frees the object at `x0` (tail to free); slot 5 of vtable `0x7002184820` | body read (batch main-019) |
| `0x70005f9f88` | `0x1c` | 0 | formats the member count (masked `0x3ffff`) through the "`%d members.`" text based at `+0x96e` | body read (batch main-019) |
| `0x70005fa004` | 0x4 | 0 | tail-calls the `"Method_Broadcaster"` name accessor `f_70006076c0` (vtable slot 3) | body read (batch main-019) |
| `0x70005fa118` | `0x90` | 0 | returns the lazily built `std::string` "`Method_RecurseGroup`" at class data `+0xde0` | body read (batch main-019) |
| `0x70005fa258` | `0x7c` | 0 | destructor of the `FluxNodeGroup` interface: installs the vtable from `+0x6f8` and releases the `+0x40`... | body read (batch main-019) |
| `0x70005fa2d4` | `0x88` | 0 | deleting destructor for the same interface: `+0x6f8` vtable install, `+0x40` release, then free | body read (batch main-019) |
| `0x70005fa394` | 0x4 | 1 | slot 3 of the `FluxNodeGroup` vtable: tail-calls the `"Method_FluxNodeGroup"` name accessor `f_7000607120` | body read (batch main-019) |
| `0x70005fa698` | 0x4 | 0 | frees the object at `x0` (tail to free); slot 1 of vtable `0x7002184910` | body read (batch main-019) |
| `0x70005fa6d4` | 0x4 | 0 | frees the object at `x0` (tail to free); slot 5 of vtable `0x7002184910` | body read (batch main-019) |
| `0x70005fa6e4` | `0x7c` | 0 | destructor of the NLjson interface: installs the vtable from class data `+0x700`, releases `+0x40` | body read (batch main-019) |
| `0x70005fa760` | `0x88` | 0 | deleting destructor for the NLjson interface: `+0x700` vtable install, `+0x40` release, then free | body read (batch main-019) |
| `0x70005fa820` | 0x4 | 1 | tail-calls the `"Method_NLjson"` name accessor `f_70006075a0` | body read (batch main-019) |
| `0x70005fab24` | 0x4 | 0 | frees the object at `x0` (tail to free); slot 1 of the `NodeList` vtable | body read (batch main-019) |
| `0x70005fab60` | 0x4 | 0 | frees the object at `x0` (tail to free); slot 5 of the `NodeList` vtable | body read (batch main-019) |
| `0x70005fab64` | `0x18` | 0 | runs the "NodeList" walker `f_70005f4800` with the flag taken from `LD32[x2+0x8]` | body read (batch main-019) |
| `0x70005fabdc` | 0x4 | 0 | tail-calls the Dear `ImGui` helper `f_700061cd50` (slot 3 of the `ImGui` node vtable) | body read (batch main-019) |
| `0x70005fac90` | `0x10` | 0 | boolean getter on the `FluxGroup` object: 1 when the field at `+0x100` is non-zero | body read (batch main-019) |
| `0x70005faca0` | `0x90` | 0 | slot 1 of the `FluxGroup` vtable: returns the `std::string` "`FluxGroup`" lazily built at class dat... | body read (batch main-019) |
| `0x70005fad30` | `0xf4` | 0 | releases the `+0xa8` string member of the `FluxGroup` name holder and closes the guard block | body read (batch main-019) |
| `0x70005fb1d4` | `0x1c` | 5 | vector length-error helper for the `+0x4c0` container; five callers, all list rebuilds | body read (batch main-019) |
| `0x70005fb570` | `0x1c0` | 1 | class-broker accessor for "`FluxGroup`": registers the label once under the `+0xdf8` guard | body read (batch main-019) |
| `0x70005fb730` | `0x1c0` | 1 | nlohmann JSON iterator `operator->`: switches on the value type and asserts the object/array iter... | body read (batch main-019) |
| `0x70005fba60` | `0xe0` | 1 | nlohmann JSON value: default-initialises the type byte and pointer, then runs `assert_invariant` | body read (batch main-019) |
| `0x70005fbb90` | `0x1d0` | 1 | nlohmann JSON const_iterator `operator->`: same type switch, building the proxy via `f_70005fbd60` | body read (batch main-019) |
| `0x70005fbe80` | `0x1a0` | 1 | nlohmann JSON iterator `operator==`: compares the two m_object pointers and asserts they are non-... | body read (batch main-019) |
| `0x70005fc354` | `0x1c` | 1 | vector length-error helper for the `+0x4c0` container, called from `0x70005f6190` | body read (batch main-019) |
| `0x70005fc904` | `0x1c` | 1 | vector length-error helper for the `+0x4c0` container, called from `0x70005fc720` | body read (batch main-019) |
| `0x70005fca50` | `0x90` | 1 | guarded lazy init returning the `std::string` "`FluxFileGuid`" at class data `+0x80` | body read (batch main-019) |
| `0x70005fe5a0` | `0x10` | 0 | boolean getter on the `FluxFileGuid` object: 1 when the field at `+0x100` is non-zero | body read (batch main-019) |
| `0x70005fe5b0` | `0x90` | 0 | slot 1 of the `FluxFileGuid` vtable: returns the lazily built `std::string` "`FluxFileGuid`" at `+0x80` | body read (batch main-019) |
| `0x70005fe640` | `0xf4` | 0 | slot 2 of the `FluxFileGuid` vtable: releases the `+0xa8` string member and closes the guard | body read (batch main-019) |
| `0x70005fe960` | `0x10` | 0 | boolean getter on the `FluxFileGuidManager` object: 1 when the field at `+0x100` is non-zero | body read (batch main-019) |
| `0x70005fe970` | `0x90` | 0 | guarded lazy init returning the `std::string` "`FluxFileGuidManager`" at class data `+0x90` | body read (batch main-019) |
| `0x70005fea00` | `0xf4` | 0 | slot 2 of the `FluxFileGuidManager` vtable: releases the `+0xa8` string member and closes the guard | body read (batch main-019) |
| `0x70005fed20` | `0x1c0` | 5 | class-broker accessor for "`FluxFileGuid`": registers the label once under the `+0x88` guard | body read (batch main-019) |
| `0x70005feee0` | `0x1c0` | 15 | nlohmann JSON iterator `operator->`, second copy (15 callers), building the proxy via `f_7000569aa0` | body read (batch main-019) |
| `0x70005ff210` | `0xe0` | 2 | nlohmann JSON value default-init plus `assert_invariant`, then tail-calls `f_70005ff2f0` | body read (batch main-019) |
| `0x70005ff2f0` | `0x1b8` | 2 | class-broker accessor for "`FluxFileGuidManager`": registers the label once under the `+0x98` guard | body read (batch main-019) |
| `0x70005ff4f0` | `0x20` | 4 | vector length-error helper for the `+0x4c0` container; four callers, trap=3 | body read (batch main-019) |

</details>

## Shapes

These functions have no string and no symbol. The shape is read from the generated C: a getter loads a field and returns it, a forwarder tail-calls another function, an empty stub returns at once. They are counted here; listing them one by one would run to thousands of rows.

| Shape | Count | Meaning |
|---|---|---|
| unknown | 9768 | no simple shape; counted with its caller only |
| tailcall | 555 | tail-calls another function |
| empty | 420 | returns immediately; an empty virtual hook |
| dispatch | 364 | calls through a table |
| getter | 333 | reads a field and returns it |
| const | 322 | returns a constant |
| setter | 259 | writes a field |
| thunk | 131 | jumps through a function pointer |
| trap | 13 | unreachable trap (an assert stub) |

---

_Generated by `tools/map_functions_doc.py` from `work/map/index/` (and `work/map/saves/schema.json` for Save schema). `tools/map_roles.py` and `tools/save_schema.py` build that input from the game's code and saves. The pages are rebuilt on every run, so edit the tools, not the output._
