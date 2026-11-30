_Tags: C string, symbol or import; I inferred via shape of code or call graph; H inferred via neighbours._

Region A, part 1 of 5: 3,500 functions read from their own code (671 confirmed by a string or a named callee, 2,803 inferred from the operations, 26 guesses). The roles are unverified; the audit is on [Read roles](Read-roles).

Rows are in address order, folded in 256 KB bands. The columns are the address, the role in plain words, and the tag that records what the reader relied on.

<details>
<summary><code>0x7000000000</code> to <code>0x700003ffff</code> · 676 functions</summary>

| Address | Role | Tag |
|---|---|---|
| `0x7000000000` | unreachable trap stub: 8-byte span, 2 `rt_udf` sites, no operations | I |
| `0x7000000008` | second 8-byte trap stub immediately after `0x7000000000`; 2 `rt_udf` sites, no operations | I |
| `0x7000000010` | `_init`: runs musl DSO init, then `nn::ro::ProtectRelro`, and returns | C |
| `0x7000000170` | `_fini`: calls `f_7000000260` with `x0+0x8`, then subtracts the `+0xc10` and `+0xc18` fields | C |
| `0x70000001d0` | computes a 24-byte element count from two pointers and stores `x0`/`x1`/`x2` into the entry at `x9` | I |
| `0x7000000250` | tail-forwards to `__nnDetailNintendoSdkRuntimeObjectFile` | C |
| `0x7000000260` | called from `_fini`: walks a 24-byte-stride table and dispatches destructors through a function poi... | I |
| `0x7000000320` | nndetailRoGetRoDataStart: returns `x0 + 0xd40` | C |
| `0x7000000330` | nndetailRoGetRoDataEnd: returns `x0 + 0xa40` | C |
| `0x7000000340` | unreachable trap stub, 3 `rt_udf` sites, no operations; exported as the SDK runtime object-file marker | C |
| `0x7000000350` | allocates a `0x18`-byte object and stores it at `+0x28` | I |
| `0x7000000824` | empty function, 5 lines: prologue and return only (vtable `0x700215e020` slot 28) | I |
| `0x7000000828` | destroys the inner object via `f_7000002ed0` then frees this | I |
| `0x700000084c` | empty function, 5 lines: 4-byte span, no operations (vtable `0x700215e020` slot 22) | I |
| `0x7000000850` | returns the 32-bit field at `+0x30` of the object in `x0` | I |
| `0x7000000858` | writes `x1` into the 32-bit field at `+0x30` | I |
| `0x7000000860` | unreachable trap stub, 3 `rt_udf` sites; vtable `0x700215e020` slot 32 | I |
| `0x7000000870` | unreachable trap stub, 3 `rt_udf` sites; its only caller is nninitStartup | I |
| `0x7000000880` | nnMain: reads host argc/argv, allocates `0x40` bytes, calls `f_7000002e58`, then tail-dispatches | C |
| `0x70000008f0` | frontend outer loop (slot 3): prints the FE banner and drives the frontend load and process steps | C |
| `0x7000000a7c` | empty function, 5 lines: 4-byte span, no operations (vtable `0x70021bcf38` slot 2) | I |
| `0x7000000a80` | slot 4: tests byte `+0xa`, dispatches vtable `+0x50`, then tail-calls the `+0xe8` method | I |
| `0x7000000b14` | slot 7: zeroes a local at `+0x18`, calls `f_7000aa6ff4` and copies the value out on success | I |
| `0x7000000b50` | empty function, 5 lines: 4-byte span (`GameSystem` vtable `0x700215e148` slot 0) | I |
| `0x7000000b54` | returns the constant 1 (FE-loop vtable `0x70021bcf38` slot 5) | I |
| `0x7000000b5c` | returns the "`Front End`" state-name pointer at `x0 + 0xd9f` | C |
| `0x7000000b68` | thunk: clears the qword at `x8`, then tail-dispatches the object's `+0x8` method | I |
| `0x7000000b88` | slot 2: calls the object's `+0x40` method, stores `x0` at `+0x8`, then tail-dispatches `+0xf0` | I |
| `0x7000000bcc` | `GameSystem` process (slot 3): logs `Game Load` / `Game Process` and the low-mem block size while s... | C |
| `0x7000000f10` | formats a message into a buffer with vsnprintf, returns its status | C |
| `0x7000000f94` | `GameSystem` update (slot 4): dispatches the `+0xd8` method, then tail-calls `f_700055c980` | I |
| `0x7000001010` | slot 7: zeroes a local, calls `f_7000d88db4` and copies the result out on success | I |
| `0x700000104c` | allocates a `0xf8`-byte object, zeroes it, tail `f_7000df0950` | I |
| `0x70000010c8` | tail-calls free, the delete of the `GameSystem` object | C |
| `0x70000010cc` | returns the constant 3 (`GameSystem` vtable `0x700215e148` slot 5) | I |
| `0x70000010d4` | returns the "`HRDerby`" mode-name pointer at `x0 + 0x769` | C |
| `0x70000010e0` | tail-forwards to `f_70000010f0` with no operations of its own | I |
| `0x70000010f0` | fills the descriptor at `x1` with the "`RANK`"/"`ONLINE`" label pointers and sizes, then tail-calls... | C |
| `0x7000001140` | installs a vtable pointer derived from `f_700048a4cc` at `+0x0` | I |
| `0x7000001170` | slot 0 tail-call into `f_700048a4fc`, the `OnlineQueryView` base teardown | I |
| `0x7000001174` | destructor: calls `f_7000001170` then frees this | I |
| `0x7000001198` | slot 5 predicate: reads the object at `+0x140` and tests its `0x58cc` field against a small range | I |
| `0x70000011d0` | `OnlineQueryView` render (slot 2): builds and formats the query rows through `f_700048c3e4` and f_700... | C |
| `0x700000137c` | thunk: loads `x2` from `+0xcb8`, sets `x3` = 2 and `x4` = 0, then dispatches vtable `+0x20` | I |
| `0x7000001398` | slot 4: tail-forwards to `f_7000def9b0`, the formatter that emits the NAME= text | C |
| `0x70000013a0` | tests a flag, calls `f_700059f480`, compares a float field | I |
| `0x7000001490` | loading-screen background loader: uses the `LoadingScreenBackgrounds`/`LoadingScreens` path and bumps... | C |
| `0x7000001610` | increments a counter at `+0x10`, builds a `LoadingScreenBackgrounds` path | C |
| `0x7000001710` | loads one loading-screen texture, taking `LoadingTextureLock` and comparing the index with strcmp | C |
| `0x7000001a20` | stores `x9` into the 64-bit field at `+0x10` of the table entry in `x8` | I |
| `0x7000001a34` | returns the pointer this`+0x58e8` through the out-parameter `x1` | I |
| `0x7000001a4c` | checks the counter at `+0x58c8`, calls `f_7000470f1c` and `f_7000470ef8` | I |
| `0x7000001b64` | compares the counter at `+0x58cc` with 1, calls `f_70005398c0` | I |
| `0x7000001bc8` | creates the load-screen object with operator new + memset and registers it from the `+0xcb0` slot | C |
| `0x7000001cec` | forwards to `f_7000001d00` and returns | I |
| `0x7000001d00` | initialises the `+0x58c8` subsystem then calls `f_7000002490` | I |
| `0x7000001da8` | engine state copy: initialises the memory and graphics pools, then memcpy's the block; also holds... | C |
| `0x70000020f8` | calls `f_7000573964` and reads the fields at `+0xd48`/`+0xd78` | I |
| `0x70000022dc` | waits on the `GraphicsContext` at `+0xd90` then calls `f_70000027fc` | C |
| `0x7000002490` | GPU-state setup: calls `f_700119de5c` and `f_70011f7090` | I |
| `0x70000027fc` | renders `ElementRendererBG` from the object at `+0xd98` | C |
| `0x7000002978` | reads `+0xdb8` and `+0xd88`, calls `f_700128326c` | I |
| `0x7000002a88` | asserts the `GraphicsContext` at `+0xd90` then calls `f_70011d78c0` | C |
| `0x7000002b44` | copies fields `+0x0`/`+0x4`/`+0x8` then calls `f_7000002c64` | I |
| `0x7000002c64` | frees pool memory and dispatches through the object vtable | I |
| `0x7000002e38` | pointer-null-and-dispatch thunk: clears the qword at `x8`, then tail-dispatches the `+0x8` slot | I |
| `0x7000002e58` | allocates a `0xa20` block, zeroes it, logs the Built banner | C |
| `0x7000002ed0` | destructor: clears `+0x0` from the table at `+0xdd0`, frees | I |
| `0x7000002f6c` | unreachable trap stub, 1 `rt_udf` site (vtable `0x700215e1e0` slot 1) | I |
| `0x7000002f70` | lazily initialises the object at `+0x28` under `__cxa_guard` | C |
| `0x7000002fcc` | empty function, 5 lines: 4-byte span (vtable `0x700215e020` slot 25) | I |
| `0x7000002fd0` | empty function, 5 lines: 4-byte span (vtable `0x700215e020` slot 26) | I |
| `0x7000002fd4` | dispatches the `+0x20` method of the object at `+0xea0`, calls `f_7000573964`, then tail-calls `f_700059`... | I |
| `0x7000003004` | dispatches the `+0xea0` object's `+0x20` method, then runs the `f_7000573964` / `f_70012aadf4` / `f_700058`... | I |
| `0x700000309c` | slot 11: allocates and loads the frontend stats bins (`gamedata_%s_at_%s.bin`) into the `+0xdf8` slot | C |
| `0x7000003278` | constructs a subsystem: calls `f_7001340890` then operator new | I |
| `0x7000003378` | slot 8: runs the `Before ScreenFlip Init` / `Texture::Global_Init` step once, guarded by `__cxa_gu`... | C |
| `0x7000003450` | slot 7: snprintf's the `UI/Movies/intro/SonyStudio_INTRO.BIK` path from $(`PLATFORM`) and starts th... | C |
| `0x7000003638` | slot 3: takes the thread slot at `+0xe20` and calls the main-thread startup `f_70000036f8` | I |
| `0x70000036f8` | main-thread bootstrap: logs `Begin Main Thread` / `mainThread`, loads `GameTextures` and `GeneralTex`... | C |
| `0x7000003e24` | forwards the pointer at `+0x8f0` to `f_7001956550` | I |
| `0x7000003e48` | slot 10: 235-line routine calling `f_700053a690` with a 64-bit immediate and the `f_7000539920`/f_700... | I |
| `0x7000004170` | startup (slot 2): reads the `BOOT/CONFIG_MAIN_USER.TXT` and `BOOT/CONFIG_MAIN.TXT` flags and sets... | C |
| `0x70000045a0` | loops over the count at `+0x18` after a guarded init | I |
| `0x7000004654` | returns the `+0x28` method result of the object at `+0x170`, or 0 when either pointer is null | I |
| `0x7000004680` | slot 6: allocates from the UI Engine Mem Pool and prints the module line during UI engine bring-up | C |
| `0x70000047e8` | slot 12: releases the objects at `+0x560` and `+0xf50`, calls `f_70013520d0`(1), then tail-dispatches +... | I |
| `0x7000004838` | tail-forwards to `f_700138690c` (slot 33 of vtable `0x700215e020`) | I |
| `0x700000483c` | tail-forwards to `f_70013858e8` (slot 34 of vtable `0x700215e020`) | I |
| `0x7000004840` | empty function, 5 lines: 4-byte span (vtable `0x700215e020` slot 13) | I |
| `0x7000004844` | adds `0x5f0` to `x0` and tail-calls `f_70018c3168` (slot 15) | I |
| `0x7000004850` | empty function, 5 lines: 4-byte span (vtable `0x700215e020` slot 14) | I |
| `0x7000004854` | empty function, 5 lines: 4-byte span (vtable `0x700215e020` slot 16) | I |
| `0x7000004858` | empty function, 5 lines: 4-byte span (vtable `0x700215e020` slot 17) | I |
| `0x700000485c` | slot 18: one-time init (`__cxa_guard_acquire`) walking the `+0xc80` list and dispatching each `+0xf8` m... | I |
| `0x7000004908` | tail-forwards to `f_700000faa0` (slot 19 of vtable `0x700215e020`) | I |
| `0x700000490c` | slot 20: guarded one-time init testing two 64-bit immediates, then calling `f_70008dc780` and f_700... | I |
| `0x70000049e0` | one-time static initialisation guarded by `__cxa_guard_acquire` | C |
| `0x7000004ad4` | sets byte `+0x180` to 1, calls `f_70005b2290` (the Global scope), then clears `+0x180` | C |
| `0x7000004b00` | empty function, 5 lines: 4-byte span (vtable `0x700215e020` slot 30) | I |
| `0x7000004b04` | empty function, 5 lines: 4-byte span (vtable `0x700215e020` slot 31) | I |
| `0x7000004b08` | empty function, 5 lines: 4-byte span (vtable `0x700215e020` slot 21) | I |
| `0x7000004b0c` | empty function, 5 lines: 4-byte span (vtable `0x700215e208` slot 23) | I |
| `0x7000004b10` | empty function, 5 lines: 4-byte span (vtable `0x700215e308` slot 0) | I |
| `0x7000004b14` | tail-calls free, the delete of vtable `0x700215e308` slot 1 | C |
| `0x7000004b20` | atomically bumps the counter at `+0x14` and reports whether it stayed below the limit at `+0x10` | I |
| `0x7000004b7c` | returns the constant 1 (vtable `0x700215e308` slot 3) | I |
| `0x7000004b84` | returns the limit at `+0x10` minus the atomic counter at `+0x14` | I |
| `0x7000004b98` | resets `+0x8`, `+0x10` and the atomic counter at `+0x14` to zero | I |
| `0x7000004bac` | returns the constant 0 (vtable `0x700215e308` slot 6) | I |
| `0x7000004bb4` | releases the owned pointer at `+0x0` with `f_70005379e8` | I |
| `0x7000004bf0` | allocates a `0x100`-byte object and zeroes its first `0x30` bytes | I |
| `0x7000004c6c` | tail-calls free, the delete of vtable `0x700215e350` slot 1 | C |
| `0x7000004c70` | returns the constant 2 (vtable `0x700215e350` slot 5) | I |
| `0x7000004c78` | returns the "`Game`" state-name pointer at `x0 + 0xdc4` | C |
| `0x7000004c84` | destructor: calls `f_7000573a90` then frees this | I |
| `0x7000004cb0` | one-time init of the singleton at `+0xf88`, then virtual dispatch | I |
| `0x7000004d0c` | clears the qword at `x8` and tail-dispatches the object's `+0x8` slot (15-line thunk) | I |
| `0x7000004d30` | one-time init of the singleton at `+0xf98`, then virtual dispatch | I |
| `0x7000004d8c` | same clear-and-dispatch thunk: nulls `x8`, then tail-dispatches the `+0x8` method | I |
| `0x7000004dac` | sets up the render task at this`+0x108c48` via `f_700000db50` | I |
| `0x7000004fd0` | tears down render resources then tail `f_70000056a0` | I |
| `0x70000056a0` | destroys the containers at `+0xfd8` then forwards to `f_70000056d0` | I |
| `0x70000056d0` | destructor: releases `+0xd00`/`+0xd08` and the `RenderUITask` | C |
| `0x7000005790` | UI render-task setup (slot 6): fills the `RenderUITask` block at `+0xd78` and its `Render 0` /... | C |
| `0x7000005aa0` | constructor (slot 0): stores the `+0xfa8` pointer plus `0x10` at `+0x0` and initialises the `+0x109000` tree | I |
| `0x7000005b84` | adds `0x700` to `x0` and tail-calls `f_700000e42c` | I |
| `0x7000005b8c` | initialises the sub-object at `+0x48` and zeroes byte `+0x1e` | I |
| `0x7000005bdc` | destructor: clears `+0x0` from the table at `+0xfe0` | I |
| `0x7000005c10` | unreachable trap stub, 4 `rt_udf` sites (`MainSystem` vtable `0x700215e3a8` slot 1) | I |
| `0x7000005c20` | logs the `ENTERING` banner, `Dan Enter` and `RANDOM POOL SEEDS %lx %lx` when a mode is entered | C |
| `0x7000006070` | per-frame camera render: builds the `RenderCamera` and `RenderCamera2` passes | C |
| `0x70000065c0` | option lookup: reads the byte flag at `+0x48` and evaluates the `TRUE`/`FALSE` setting strings | C |
| `0x7000006738` | checks the `phbunt` parameter, then compares a returned value against `0x35` | C |
| `0x7000006bc4` | constructs a small object, sets byte `+0x0` to 1 | I |
| `0x7000006cc0` | writes 0xa into the status field at `+0xe0` | I |
| `0x7000006d28` | stadium load: builds the stadiums/`%s` path and the Props path, then loads the stadium | C |
| `0x70000070f0` | calls `f_7001674708` then tail `f_70016749f8` | I |
| `0x7000007114` | logs the `EXITING` banner and tears down the current mode | C |
| `0x7000007530` | frontend-menu screen: virtual call then `f_70005c49a0` on `+0x1c0` | C |
| `0x70000075e0` | thread and camera update: reads the thread slot at `+0xe20` and runs 15 indirect dispatches | I |
| `0x7000007954` | prints `Full load time %3.2f` and finishes the load after clearing the `+0x168` flag | C |
| `0x7000007a54` | clears the flags at `+0x160` and `+0x158`, calls `f_7001267d24` and tail-forwards to `f_700176df30` | I |
| `0x7000007b10` | runs the `FRONTEND` task `f_7000007b54` after `f_70005398c0` | C |
| `0x7000007b54` | selects a `0x20`-byte slot by the low bit at `+0x158`, runs the `FRONTEND`/`PATCHING` kick path, tail... | C |
| `0x7000007ec8` | returns the constant 1 (vtable `0x700215e438` slot 14) | I |
| `0x7000007ed0` | the frame render walk: `Render_GroundPlane` then `Render_BeforePlayers` (2959 lines, 114 indirect... | C |
| `0x700000a968` | calls `f_700058a9f0` with `LD32[+0x70]`, tests byte `+0x1d` | I |
| `0x700000a9a0` | dither pass (`phdither`) called from Render_BeforePlayers; it calls Method_Render | C |
| `0x700000acf8` | picks slot 0 or 1 of the table at `+0xfd8`, dispatches | I |
| `0x700000ad84` | signals the condition variable at `+0x58b8` | C |
| `0x700000adec` | signals the same `+0x58b8` condition under the lock | C |
| `0x700000ae54` | third copy: signals the condition at `+0x58b8` | C |
| `0x700000aebc` | slot 28: increments the counter at `+0x10`, stores `x0` at `+0xd70`, then tail-calls `f_7001225864` | I |
| `0x700000af50` | per-frame setup (`PerFrameSetup`) run before the render walk | C |
| `0x700000b140` | slot 23: when the counter at `+0x10` is 1 it runs `PtxWear`, then the baked night rig step and the MR... | C |
| `0x700000b260` | scans `0xf0`-byte records gated by the byte at `+0x1ec` | I |
| `0x700000b3c8` | loads a PS4Wear masterfile path, reads `+0x328` | C |
| `0x700000b528` | runs Method_PreRender (`f_70006073f0`) then `f_7000600fbc` | C |
| `0x700000b6ec` | virtual call through slot `+0x30` on the object at `+0x0` | I |
| `0x700000b740` | reads float `+0x14`, adds it, stores zero back | I |
| `0x700000b750` | thunk: loads the object at `+0xea0` and tail-dispatches its `+0x20` method (slot 4) | I |
| `0x700000b770` | command-line handler (slot 11): scans argv for `debugall`, `stancedb=`, `pitchdb=`, `homeumpdb=`... | C |
| `0x700000b9a0` | writes two 1.0f values at `+0x530`, tests the byte at `+0x574`, then tail-calls `f_7001227084` | I |
| `0x700000bbf8` | stores `x1` into the byte at `+0x1e`, with 9 callers | I |
| `0x700000bc00` | tests the pointer at `+0x30` and the field at `+0x98`, returns 1 or 2, then tail-calls `f_700058a940` | I |
| `0x700000bd50` | renders the player list: calls `f_700174a8f0` `PlayerManager`:`RenderPlayers` | C |
| `0x700000bfec` | renders players then lighting: calls `f_70012d5bd0` and `f_70011a0560` | C |
| `0x700000c1ac` | compares the flag bytes at `+0x2a0` and `+0x368`, calls `f_70012c54ec` | I |
| `0x700000c360` | waits then broadcasts the condition, using g_currentGraphicsPool | C |
| `0x700000cb38` | the `RenderUI` pass: copies UI draw state with memcpy and submits it through the Display Engine | C |
| `0x700000cdf0` | resolves `GraphicsContext`::s_pGraphicsContext and g_pRenderState, then runs the render-state setup | I |
| `0x700000d008` | runs Method_Render (`f_70006072d0`) then `f_7000600fbc` | C |
| `0x700000d1cc` | empty function, 5 lines: 4-byte span (vtable `0x700215e438` slot 21) | I |
| `0x700000d1d0` | thunk: calls the object's `+0x20` method with `x1` = 0 (slot 2) | I |
| `0x700000d1e0` | thunk: tail-dispatches the object's `+0x30` method (slot 3) | I |
| `0x700000d1ec` | locks the mutex at `+0xe20` for the current thread | C |
| `0x700000d2fc` | tries to lock the mutex at `+0xe20` with `f_7000573c44` | C |
| `0x700000d3f4` | unlocks the mutex at `+0xe20` with `f_7000573d04` | I |
| `0x700000d4d0` | reads `+0x8` and checks the mutex owner at `+0xe20` | I |
| `0x700000d588` | returns whether the 64-bit pointer at `+0x8` is non-null | I |
| `0x700000d598` | returns the pointer at `+0x8` (slot 9 getter) | I |
| `0x700000d5a0` | returns the "`MAIN`" state-name pointer at `x0 + 0xea1` | C |
| `0x700000d5ac` | selects the `+0x30` or `+0x20` table by `x1`'s low bit and returns its first pointer | I |
| `0x700000d5cc` | returns the pointer at `+0x30` (slot 4 getter) | I |
| `0x700000d5d4` | returns the constant 0 (`MainSystem` vtable `0x700215e3a8` slot 5) | I |
| `0x700000d5dc` | returns the constant 0 (`MainSystem` vtable `0x700215e3a8` slot 6) | I |
| `0x700000d5e4` | returns the constant 0 (`MainSystem` vtable `0x700215e3a8` slot 7) | I |
| `0x700000d5ec` | empty function, 5 lines: 4-byte span (`MainSystem` vtable `0x700215e3a8` slot 8) | I |
| `0x700000d5f0` | returns the constant 0 (`MainSystem` vtable `0x700215e3a8` slot 9) | I |
| `0x700000d5f8` | returns the constant 0 (`MainSystem` vtable `0x700215e3a8` slot 10) | I |
| `0x700000d600` | empty function, 5 lines: 4-byte span (vtable `0x70021a35d0` slot 16, the frontend/main vtable) | I |
| `0x700000d604` | empty function, 5 lines: 4-byte span (vtable `0x700215e438` slot 1) | I |
| `0x700000d608` | returns `x0 + 0xc29`, a state-name pointer (vtable `0x700215e438` slot 3) | I |
| `0x700000d614` | empty function, 5 lines: 4-byte span (vtable `0x700215e438` slot 5) | I |
| `0x700000d618` | empty function, 5 lines: 4-byte span (vtable `0x700215e438` slot 6) | I |
| `0x700000d61c` | empty function, 5 lines: 4-byte span (vtable `0x700215e438` slot 7) | I |
| `0x700000d620` | empty function, 5 lines: 4-byte span (vtable `0x700215e438` slot 8) | I |
| `0x700000d624` | returns the constant 0 (vtable `0x700215e438` slot 9) | I |
| `0x700000d62c` | empty function, 5 lines: 4-byte span (vtable `0x700215e438` slot 10) | I |
| `0x700000d630` | empty function, 5 lines: 4-byte span (vtable `0x700215e438` slot 11) | I |
| `0x700000d634` | empty function, 5 lines: 4-byte span (vtable `0x700215e438` slot 12) | I |
| `0x700000d638` | empty function, 5 lines: 4-byte span (vtable `0x700215e438` slot 13) | I |
| `0x700000d63c` | empty function, 5 lines: 4-byte span (vtable `0x700215e438` slot 16) | I |
| `0x700000d640` | empty function, 5 lines: 4-byte span (vtable `0x700215e438` slot 17) | I |
| `0x700000d644` | empty function, 5 lines: 4-byte span (vtable `0x700215e438` slot 18) | I |
| `0x700000d648` | clears the 32-bit field at `+0x8fc` | I |
| `0x700000d658` | empty function, 5 lines: 4-byte span (vtable `0x700215e438` slot 20) | I |
| `0x700000d65c` | empty function, 5 lines: 4-byte span (vtable `0x700215e438` slot 22) | I |
| `0x700000d660` | empty function, 5 lines: 4-byte span (vtable `0x700215e438` slot 24) | I |
| `0x700000d664` | returns the constant 1 (vtable `0x700215e438` slot 25) | I |
| `0x700000d66c` | empty function, 5 lines: 4-byte span (vtable `0x700215e438` slot 26) | I |
| `0x700000d670` | returns the constant 0 (vtable `0x700215e438` slot 27) | I |
| `0x700000d678` | empty function, 5 lines: 4-byte span (vtable `0x700215e438` slot 29) | I |
| `0x700000d67c` | empty function, 5 lines: 4-byte span (vtable `0x700215e438` slot 30) | I |
| `0x700000d680` | empty function, 5 lines: 4-byte span (vtable `0x700215e438` slot 31) | I |
| `0x700000d684` | returns the constant 0 (vtable `0x700215e438` slot 32) | I |
| `0x700000d68c` | unreachable trap stub (3 `rt_udf` sites) that would return 0; vtable `0x700215e438` slot 33 | I |
| `0x700000d6a0` | destructor: frees the tree at this`+0x109000`, then frees this | I |
| `0x700000d788` | returns the engine graphics context at this`+0x108208` | I |
| `0x700000d88c` | clears byte `+0xc3` after checking the context at `+0xd90` | I |
| `0x700000d978` | clears the 64-bit field at `+0x109c30` (the `0x9c30` index combined with the `0x100000` tag) | I |
| `0x700000d988` | clears the same `+0x109c30` field as slot 4 (slot 5 variant, 2 `rt_udf` sites) | I |
| `0x700000d9a0` | slot 6 predicate: reads the dword at `+0x109c18` and folds three range and bit tests into a bool | I |
| `0x700000da54` | returns the qword at `+0x108ef8` (slot 7 getter) | I |
| `0x700000da64` | returns the qword at `+0x108f00` (slot 8 getter) | I |
| `0x700000da74` | returns the qword at `+0x108f08` (slot 9 getter) | I |
| `0x700000da84` | slot 12: resets the region at `+0x109c1d` through `f_70005a91f4` (the Null object) and calls `f_700000`... | C |
| `0x700000db50` | clears `0xc38` bytes of the pool object, sets `+0x10` to 0 | I |
| `0x700000df70` | initialises the record at `+0x1e8` with `0x100` at `+0x1ec` | I |
| `0x700000e0d0` | constructor (slot 0): stores the `+0xfc0` table pointer plus `0x10` at `+0x0` and initialises the `+0x10`... | I |
| `0x700000e144` | unreachable trap stub, 1 `rt_udf` site, 5 lines, no operations | I |
| `0x700000e148` | empty function, 5 lines: 4-byte span (vtable `0x700215e658` slot 0) | I |
| `0x700000e14c` | returns the constant 1 (vtable `0x700215e658` slot 1) | I |
| `0x700000e154` | returns the constant 0 (vtable `0x700215e658` slot 2) | I |
| `0x700000e15c` | returns the constant 0 (vtable `0x700215e658` slot 3) | I |
| `0x700000e164` | returns the constant 0 (vtable `0x700215e658` slot 4) | I |
| `0x700000e16c` | frees the child at `+0x8` and its pool storage | I |
| `0x700000e2f0` | releases one table entry: compares the two keys, calls `f_7000600e50`/`f_7000600e5c` and nulls the po... | I |
| `0x700000e42c` | destroys four embedded containers at `+0x10`, `+0x390`, `+0x3d0` | I |
| `0x700000e4c8` | grows a buffer: `MemAlign` then memmove, throws basic_string | C |
| `0x700000e63c` | raises the `basic_string` length_error through `f_700000e650` at message offset `0x73b` | C |
| `0x700000e650` | aborts through `std::__1::__libcpp_verbose_abort` with the message at offset `0x1b6`, then tail-calls... | C |
| `0x700000e668` | constructs a struct: 1.0 pairs at `+0x0`, zeroed blocks | I |
| `0x700000e8a0` | fills an array at `0x18e90` and sets the byte `+0x2b5` | I |
| `0x700000ebb0` | writes `command_buffer_%d.bin`, calls `f_70005adc60` | C |
| `0x700000ee04` | builds a 3-D transform from floats at `+0x538`, calls `f_70012e778c` | I |
| `0x700000eef8` | allocates a `0x10`-byte swkbd inline-keyboard holder | C |
| `0x700000ef68` | destructor: frees the keyboard copy at `+0x368` | C |
| `0x700000efb4` | deleting destructor: calls `f_700000ef68` then frees | I |
| `0x700000efd8` | returns this`+0x260` through an out-parameter, reports success | I |
| `0x700000eff0` | slot 3: returns 1 if the dword at `+0x398` was already set, and writes `0x100000001` there | I |
| `0x700000f020` | slot 4: opens the on-screen keyboard (`nn::swkbd::MakePreset` / `InlineKeyboard`) for modes 1 to 3 | C |
| `0x700000f434` | copies text into the keyboard object with strlen/`f_70008b85b0` | I |
| `0x700000f674` | copies the keyboard field `+0x398` into `+0x39c` | I |
| `0x700000f6d0` | converts characters with wctob after memset | C |
| `0x700000f7b0` | second wctob conversion loop over the keyboard text | C |
| `0x700000f890` | keyboard text update: wctob loop then `f_70008ad698` | C |
| `0x700000fa0c` | sets the keyboard field `+0x39c` to 4 | I |
| `0x700000fa44` | slot 2: when the state at `+0x398` equals 2, writes 4 into `+0x39c` | I |
| `0x700000fa5c` | returns the pointer at `+0x378` through an out-parameter | I |
| `0x700000fa80` | copies the pointer at `+0xd00` into `+0xe90` | I |
| `0x700000faa0` | loads the Com Player through `f_700175e190` from `+0xe90` | C |
| `0x700000fb60` | allocates a `0xb8`-byte object then calls `f_7001a22d18` | I |
| `0x700000fb90` | allocates a `0x70`-byte object then calls `f_7001a2c3cc` | I |
| `0x700000fbc0` | allocates a `0x410`-byte object then calls `f_7001a25854` | I |
| `0x700000fbec` | slot 27: takes `nn::os::LockMutex` and runs the 182-op asset flush keyed on the `+0x458` table | C |
| `0x700000ff30` | UI script setup (slot 7): registers the `ScriptAnimTexture` / `ScriptUVAnim` / `ScriptUIElem` ani... | C |
| `0x70000100f8` | slot 8 factory: allocates and zeroes a `0x100`-byte object | I |
| `0x7000010174` | tail-calls free, the delete of vtable `0x7002162ae8` slot 1 (Training) | C |
| `0x7000010178` | returns the constant 4 (Training vtable `0x7002162ae8` slot 5) | I |
| `0x7000010180` | returns the "`Training`" mode-name pointer at `x0 + 0x3e9` | C |
| `0x7000010190` | scales the three floats at `+0x38` by 0.5 | I |
| `0x7000010270` | negates the float at `+0x10` and keeps `+0x18` | I |
| `0x70000102d0` | scans the `+0x20` array for a free slot | I |
| `0x7000010334` | computes a float offset with stride 0xc from `+0x1` | I |
| `0x7000010420` | scans for a slot then tail `f_7000010334` | I |
| `0x7000010490` | reads entry `x1`+1 from the `+0x20` array, calls `f_7000010658` | I |
| `0x7000010560` | sums the float components of entry `x1` with stride `+0x1` | I |
| `0x7000010658` | vector helper: saves V8-V15, calls `f_70013e91e4` | I |
| `0x7000010760` | scans for a slot then tail `f_7000010560` | I |
| `0x70000107d0` | large vector loop over entries using `f_7000010334` | I |
| `0x7000011390` | reads a `POSITION` buffer into the vector via `f_7000011840` | C |
| `0x7000011580` | grows a vector to `x1` elements: `MemAlign` then `f_7000011658` | I |
| `0x7000011658` | raises the `vector` length_error at message offset `0x4c0`, then tail-calls `f_700001166c` | C |
| `0x700001166c` | recursively frees both children then the node (`f_700055b040`) | I |
| `0x70000116c0` | vector growth path: `MemAlign`, `f_700055b040`, `f_7000011820` | I |
| `0x7000011820` | raises the `vector` length_error at offset `0x4c0` and returns without a tail call | C |
| `0x7000011840` | resizes a 16-byte-element vector (>>4) with `MemAlign` | I |
| `0x70000119f0` | vector rebuild: allocates, memsets, can throw bad_array_new_length | C |
| `0x7000011b18` | raises the `vector` length_error at offset `0x4c0`; 37 callers | C |
| `0x7000011b30` | aborts with the bad_array_new_length no-exceptions message at offset `0x2aa` | C |
| `0x7000011b50` | linked-list rewire: compares the `x0`/`x1` keys, sets the `+0x18` flag and splices nodes through `+0x8`/+... | I |
| `0x7000011d00` | raises the `vector` length_error at `0x4c0`, then tail-calls `f_7000011d14` | C |
| `0x7000011d14` | vector out_of_range path: adds `0x4c0` to `x0` and calls `f_7000011d30` | C |
| `0x7000011d30` | aborts with the out_of_range no-exceptions message at offset `0x55b`, then tail-calls `f_7000011d48` | C |
| `0x7000011d48` | vector insert/erase: memcpy and memmove the tail | I |
| `0x7000011eb8` | raises the `vector` length_error at offset `0x4c0`; 8 callers, one of them `SCREAM` audio | C |
| `0x7000011ed0` | vector constructor from a range: `MemAlign` then `f_7000011820` | I |
| `0x7000012010` | allocates `x1`*8 bytes at `+0xf38` via `MemAlign` | I |
| `0x70000122b0` | vector fill: `MemAlign` plus memset then `f_70000124b8` | I |
| `0x70000124b8` | raises the `vector` length_error at `0x4c0`, then tail-calls `f_70000124cc` | C |
| `0x70000124cc` | raises the `vector` length_error at `0x4c0`, then tail-calls `f_70000124e0`; 11 callers | C |
| `0x70000124e0` | vector resize: `MemAlign`, memset, `f_7000011658` | I |
| `0x7000012630` | aborts with the bad_function_call no-exceptions message at offset `0x3e3`, then tail-calls `f_700001`... | C |
| `0x7000012644` | vector reallocation: memcpy and memmove then `f_7000012788` | I |
| `0x7000012788` | vector out_of_range path: adds `0x4c0`, calls `f_7000011d30`, then tail-calls `f_700001279c` | C |
| `0x700001279c` | runs six f_70013exxxx vector helpers, stores at `+0x30` | I |
| `0x70000129f4` | builds a `0x38`-byte node from `x1` (vector loads, stores at `+0x30`/`+0x38`) using `f_70013e9240` and f_70... | I |
| `0x7000012c0c` | constructs a small struct: zeros `+0x0`/`+0x18`, stores 4 | I |
| `0x7000012c28` | initialises a descriptor: kind 1 at `+0x10` and table `+0x9ed` | I |
| `0x7000012cac` | maps a type 0..`0x1a` through two 32-bit tables | I |
| `0x7000012ccc` | returns the dword from the table at `+0x980`, indexed by `x0` | I |
| `0x7000012cdc` | constructs a descriptor with kind 1 at `+0x10` | I |
| `0x7000012d20` | constructs a descriptor with kind 2 at `+0x10` | I |
| `0x7000012d5c` | constructs a descriptor with kind 4 at `+0x10` | I |
| `0x7000012dc0` | fills a descriptor from the table at `+0x9ec` for `x1` entries | I |
| `0x7000012ec0` | hashes the descriptor: multiplies by 101 over `+0x10` entries | I |
| `0x7000012f20` | compares two descriptors' kind byte `+0x10` and contents | I |
| `0x7000012fe0` | validates a descriptor against the `0x460`-stride table | I |
| `0x7000013040` | maps a code 1..10 through the table at `+0x927` | I |
| `0x70000131e8` | vector out_of_range path: adds `0x4c0`, calls `f_7000011d30`, then tail-calls `f_70000131fc` | C |
| `0x70000131fc` | string copy: inline when short, else strlen plus memcpy | I |
| `0x700001331c` | nlohmann JSON `assert_invariant`: checks m_type against object/array/string/binary and calls `__as`... | C |
| `0x7000013438` | second nlohmann JSON `assert_invariant` form, reading m_type from `x0` and ending in `f_7000013500` | C |
| `0x7000013500` | raises the `vector` length_error at `0x4c0`, then tail-calls `f_7000013514`; 18 callers | C |
| `0x7000013514` | allocates a node keyed by a byte up to 8 from `+0x96f` | I |
| `0x7000013600` | JSON object lookup: memcmp key then `f_7000013788` | C |
| `0x7000013788` | nlohmann JSON: initialises through `f_7000013864` with `x1` = 0, then runs the `assert_invariant` checks | C |
| `0x7000013864` | nlohmann JSON invariant check: writes the type byte at `+0x0`, calls `f_7000013514`, then reaches __a... | C |
| `0x7000013940` | throw helper for the "`basic_string`" container: adds `0x73b` to `x0` and calls `f_700000e650` to repor... | C |
| `0x7000013960` | large nlohmann JSON routine (541 lines): spills ten callee registers, allocates through operator... | C |
| `0x70000140a0` | JSON array copy: new, `f_7000014188`, `f_7000013438` | C |
| `0x7000014188` | nlohmann value copy: copies the type byte at `+0x0` and the pointer at `+0x8` from `x1` to `x0`, then re-... | C |
| `0x70000142a0` | JSON value assign: allocates and copies with `f_7000013438` | C |
| `0x70000143cc` | recursively frees both children then the node | I |
| `0x7000014424` | getter: returns the pointer stored at `x0` plus 0x4, the field just after the first pointer | I |
| `0x7000014430` | parses a .dds container, uses `BC1_UNORM_NO_ALPHA` | C |
| `0x7000014590` | frees the owned buffer at `+0x0` when `+0x8` is set | I |
| `0x70000145d0` | walks container entries after `f_700008f518` | I |
| `0x70000147b4` | walks the .dds header comparing the four-CC at `+0x54` | I |
| `0x7000015050` | computes a byte size from the fields at `+0xc` and `+0x18` | I |
| `0x70000150e0` | resets the .dds object when the tag at `+0x54` differs | I |
| `0x7000015138` | returns `x0+0x94` when the 32-bit word at `+0x54` equals `0x58443031`, otherwise `x0+0x80` (a version-dep... | I |
| `0x7000015160` | zero-initialises three 8-byte fields at `+0x0`, `+0x8` and `+0x10` of `x0` (13 lines, 3 unreachable trap... | I |
| `0x7000015180` | adds a computed offset to the base pointer at `+0x0` | I |
| `0x70000152a0` | checks the header tag at `+0x54`, writes to `x2` | I |
| `0x70000152d0` | if the word at `+0x0` equals `0x44442053`, copies the `+0x10` and `+0xc` words to `x1` and `x2` and returns 1... | I |
| `0x7000015300` | decodes image data: allocates a buffer, memset, `f_700008f518` | I |
| `0x7000015af8` | name dispatch for the "`.dds`" extension: resolves the name with `f_70018c7600`, compares with strc... | C |
| `0x7000015ba0` | texture file loader body (362 lines): tests the .hdr/.exr case with `f_7000068830`, then calls f_70... | C |
| `0x70000160dc` | destroys a `std::iostream:` basic_iostream plus basic_ios | C |
| `0x7000016168` | destroys a `std::ostream` (basic_ostream plus basic_ios) | C |
| `0x70000161ec` | destroys a `std::ifstream` (basic_filebuf plus basic_istream) | C |
| `0x7000016240` | iostream destructor variant testing the byte at `+0x48` | C |
| `0x70000162cc` | virtual-base iostream destructor, adjusts this by `-0x18` | C |
| `0x7000016360` | iostream destructor then frees the object | C |
| `0x70000163f4` | iostream destructor (`+0x48` test) then frees | C |
| `0x7000016488` | virtual-base iostream destructor then frees | C |
| `0x7000016524` | destroys a `std::streambuf`, testing the byte at `+0x40` | C |
| `0x7000016564` | streambuf destructor variant with the `+0x40` guard | C |
| `0x70000165ac` | basic_stringbuf seek helper: clamps the position at `+0x58` against the base at `+0x30` and returns 0... | C |
| `0x70000166c4` | virtual thunk: loads the vtable at `+0x0`, zeroes `x2` and tail-dispatches to the slot at `+0x20` | I |
| `0x70000166d8` | basic_stringbuf helper: resets the `+0x58` position, tests bit 3 of the `+0x60` flags and returns the... | C |
| `0x7000016728` | basic_stringbuf helper: restores the `+0x58` position, compares the `+0x10` range and stores a decrem... | C |
| `0x7000016794` | basic_stringbuf seekoff path (116 lines): calls the two `std::__1::basic_string` helpers and writes... | C |
| `0x7000016934` | virtual-base ostream destructor (table at `+0x4f0`) | C |
| `0x70000169c0` | ostream destructor then frees the object | C |
| `0x7000016a4c` | virtual-base ostream destructor then frees | C |
| `0x7000016ae0` | ifstream destructor using the static at `+0xc40` | C |
| `0x7000016b40` | ifstream destructor then frees the object | C |
| `0x7000016b9c` | ifstream destructor (static `+0xc40`) then frees | C |
| `0x7000016c04` | basic_filebuf destructor (vtable slot 0): sets the vtable, closes the `+0x78` file with fclose and... | C |
| `0x7000016c90` | deleting destructor (vtable slot 1): calls the slot-0 destructor `0x7000016c04` then tail-calls ope... | C |
| `0x7000016cb4` | basic_filebuf open/imbue (slot 2): virtual call through vtable`+0x30`, stores the locale at `+0x80` a... | C |
| `0x7000016db4` | basic_filebuf buffer reset (slot 3): zeroes the `+0x10`, `+0x20` and `+0x30` ranges, then frees and rea... | C |
| `0x7000016ecc` | basic_filebuf seekoff (slot 4): dispatches through vtable`+0x30`, then repositions the `+0x80` stream... | C |
| `0x7000016f98` | basic_filebuf seekpos (slot 5): checks the `+0x78` FILE*, makes the virtual call and repositions wi... | C |
| `0x7000017020` | basic_filebuf overflow (slot 6): flushes the `+0x80` buffer with fwrite and fflush, repositions wit... | C |
| `0x7000017238` | basic_filebuf underflow (186 lines): refills through fread and memmove on the `+0x78` FILE* and end... | C |
| `0x70000174c0` | basic_filebuf pbackfail: returns 0 unless the `+0x78` FILE* is open, then stores a decremented poin... | C |
| `0x7000017520` | basic_filebuf xsputn (165 lines): writes the block with fwrite after checking the `+0x78` FILE* and... | C |
| `0x7000017760` | abort helper: adds `0xf8c` to `x0` and calls `std::__1::__libcpp_verbose_abort` with the bad_cast message | C |
| `0x7000017780` | sets up stream state: locale plus ios_base, `f_7000017890` | C |
| `0x7000017890` | allocates and clears a stream buffer, asserts on overflow | I |
| `0x70000179f0` | basic_stringbuf constructor (151 lines): branches on the `+0x60` flag bits, allocates with operator... | C |
| `0x7000017bf4` | basic_filebuf constructor: calls the basic_streambuf and four locale constructors, zeroing the +0... | C |
| `0x7000017cd0` | throw helper: adds `0x73b` to `x0` and calls `f_7000011d30` to report out_of_range for the "... | C |
| `0x7000017cf0` | ASTC `DecompressToImage` (223 lines): validates non-zero block and grid sizes, then runs the imag... | C |
| `0x7000017ffc` | copies a vector of blocks then calls `f_70000182b0` | I |
| `0x700001818c` | destroys the block store: frees `+0x78` when `+0x68` set | I |
| `0x7000018200` | decodes: `f_7000018dc0` then the ASTC decoder `f_7000017cf0` | C |
| `0x700001829c` | throw helper: adds `0x4c0` to `x0`, calls the length_error reporter with the "`vector`" message, then... | C |
| `0x70000182b0` | vector length_error throw helper: adds `0x4c0` to `x0` and calls `f_700000e650` (13 lines, 35 callers,... | C |
| `0x70000182d0` | ASTC `DecodeColorsForMode` (628 lines): decodes the endpoint colours, calls `f_700001e2e0` and asse... | C |
| `0x7000018c40` | ASTC helper: allocates, clears, then `f_7000018d68` | C |
| `0x7000018d68` | ASTC `GetWidthForFootprint`: stores the block mode at `+0x0`, indexes the width table and tail-call... | C |
| `0x7000018dc0` | bounds-checks a code up to 0xd then `f_7000018d68` | I |
| `0x7000018e10` | vector of blocks: allocates and calls `f_7000018f6c` | I |
| `0x7000018f6c` | vector throw helper: reports length_error at `+0x4c0` with the "`vector`" message, then tail-calls... | C |
| `0x7000018f80` | ASTC `GetCountsForRange`: validates the trits/quints/bits pointers and a range of 1..255, then ca... | C |
| `0x70000193ec` | ASTC `CHECK_COUNTS`: validates that trits and quints are each 0 or 1, then calls `f_70000194c8` | C |
| `0x70000194c8` | ASTC count helper: calls `f_7000018f80` with three stack addresses and asserts the returned trits/q... | C |
| `0x70000195a0` | ASTC `DecodeISEBlock` (421 lines): fills the `result` vector through operator new and asserts eac... | C |
| `0x7000019bc0` | grows the block vector: memmove plus memcpy, `f_70000182b0` | I |
| `0x7000019e40` | sorts with __1::`__sort` and resets the pairs at `+0xf80` | C |
| `0x7000019ee0` | ASTC block decode (495 lines): checks the block flags, walks the colour list and calls `f_700001ca`... | C |
| `0x700001a600` | block parse: calls `f_7000018f80` and `f_70000193ec` | C |
| `0x700001a820` | ASTC `UnpackVoidExtent`: tests the block flags, reads the four colour values and calls `f_700001ca`... | C |
| `0x700001a9f0` | erases one element (`x4`-1) from the block vector | I |
| `0x700001ac80` | copies block records with memcpy then `f_700001ae48` | I |
| `0x700001ae48` | vector throw helper: adds `0x4c0` to `x0` and calls the length_error reporter with the "`vector`" mes... | C |
| `0x700001ae60` | ASTC `DecodeEndpoints`: rejects endpoint_range <= 0, allocates, and calls `f_70000182d0` and f_7000... | C |
| `0x700001b100` | ASTC `CalculateWeights` (270 lines): allocates the weight vector and calls `f_700001e830` and f_700... | C |
| `0x700001b4a8` | compares a `0xff01` key at `x2` then `f_700001b610` | I |
| `0x700001b610` | ASTC `ColorAt`: bounds-checks p0 and p1 against the `+0x34` and `+0x38` sizes and asserts both stay b... | C |
| `0x700001ba80` | block header parse: `f_700001ca18` then `f_700001a820` | C |
| `0x700001bce4` | vector append: memcpy and memmove then `f_700001be28` | I |
| `0x700001be28` | out_of_range throw helper: adds `0x4c0` to `x0` and calls `f_7000011d30` with the "`vector`" message (4... | C |
| `0x700001be40` | ASTC `GetASTCPartition`: validates num_parts and the partition id, allocates the partition table... | C |
| `0x700001c298` | copies two 64-bit words from `x1` into the object at `x0` (`+0x0` and `+0x8`) | I |
| `0x700001c2ac` | ASTC block-mode classifier: tests the `0x1fc` void-extent marker, reports reserved bits or too many... | C |
| `0x700001c6d0` | ASTC weight-grid validation (199 lines): checks the weight bit count against the range and report... | C |
| `0x700001c97c` | constructs a `std::string` from a C string | C |
| `0x700001ca18` | block decode: `f_700001c2ac` then checks the result bytes | C |
| `0x700001cac8` | decodes a block and stores a result at `+0xc` | I |
| `0x700001cbe4` | decodes a block and returns zero | I |
| `0x700001cca8` | checks a `0x1fc` limit then `f_700001cdb0` | I |
| `0x700001cdb0` | checks the weight-grid bit budget via `f_700001c6d0` | C |
| `0x700001ce94` | decodes one block and stores the size at `+0x4` | I |
| `0x700001cf3c` | same block-decode path, compares the result with 8 | I |
| `0x700001cfdc` | ASTC `GetBits`: extracts a bit field at an offset and asserts offset + count stays within total_bits | C |
| `0x700001d19c` | decodes a block and stores `+0x4` | I |
| `0x700001d2e0` | decodes a block and stores `+0x4` (short form) | I |
| `0x700001d364` | decodes a block then `f_700001da90` with a `0x15e` assert | I |
| `0x700001d530` | ASTC `GetColorValuesInfo`: saves the block header from `+0x0` and fills the colour-`value` info via... | C |
| `0x700001d6fc` | decodes a block then `f_700001d530`, stores `+0x4` | I |
| `0x700001d824` | second copy of the `f_700001d530` block-decode stub | I |
| `0x700001d94c` | decodes a block and zeroes the field at `+0x4` | I |
| `0x700001d9dc` | decodes a block then `f_700001da90` with `x20`=`x1` | I |
| `0x700001da90` | ASTC `DecodeEndpointMode`: bounds-checks the partition against the 2-bit count and calls `f_700001`... | C |
| `0x700001dd40` | ASTC `GetQuantMapForValueRange`: builds the 256-entry value quantisation tables once, guarded by... | C |
| `0x700001e2e0` | ASTC `UnquantizeCEValueFromRange`: validates the range 4..255 and the value bound, then maps the... | C |
| `0x700001e3d0` | ASTC `GetQuantMapForWeightRange`: builds the 32-entry weight quantisation tables once under `__cxa`... | C |
| `0x700001e830` | ASTC `UnquantizeWeightFromRange`: validates the weight and the range 1..kWeightRangeMaxValue, the... | C |
| `0x700001e950` | ASTC `TritQuantizationMap`: fills the unquantised trit table with operator new and asserts... | C |
| `0x700001efd0` | ASTC `BitQuantizationMap` for colour values: builds the bit-range map and asserts the total unqua... | C |
| `0x700001f4b0` | ASTC `QuintQuantizationMap`: fills the unquantised quint table and asserts `(range + 1) % 5 == 0` | C |
| `0x700001f830` | allocates a shared weight object, zeroes `+0x10` | I |
| `0x700001f9c0` | shared-pointer release: atomically decrements the refcount at `+0x8`, dispatches the deleter, then... | C |
| `0x700001fa20` | second shared-pointer release: decrements the refcount at `+0x8` with a compare-store loop, then ta... | C |
| `0x700001fa80` | ASTC `GenerateQuantizationMap`: checks that the map at `+0x18` holds more than one entry, then rebu... | C |
| `0x700001fc2c` | shared_ptr destructor: `__shared_weak_count` then frees | C |
| `0x700001fc50` | destroys the child at `+0x18` then frees the node | I |
| `0x700001fca0` | empty deleting stub, 5 lines: the whole body is a tail-call to operator delete, so it frees `x0` an... | I |
| `0x700001fca4` | shared_ptr destructor: `__shared_weak_count` then frees | C |
| `0x700001fcc8` | destroys the child at `+0x18` then frees the node | I |
| `0x700001fd18` | 4-byte thunk: tail-calls the operator delete at `f_70005b19d0`, no other work | I |
| `0x700001fd1c` | shared_ptr destructor: `__shared_weak_count` then frees | C |
| `0x700001fd40` | destroys the child at `+0x18` then frees the node | I |
| `0x700001fd90` | deleting stub with 3 unreachable trap sites: tail-calls operator delete | I |
| `0x700001fda0` | ASTC `BitQuantizationMap` for weights: builds the weight bit map and asserts the unquantised tota... | C |
| `0x7000020280` | ASTC `TritQuantizationMap` for weight ranges: allocates the table and asserts `(range + 1) % 3 == 0` | C |
| `0x70000207f0` | ASTC `QuintQuantizationMap` for weight ranges: allocates the quint map and asserts... | C |
| `0x7000020b10` | shared_ptr destructor: `__shared_weak_count` then frees | C |
| `0x7000020b34` | destroys the child at `+0x18` then frees the node | I |
| `0x7000020b84` | deleting stub, 5 lines: body is only a tail-call to operator delete `f_70005b19d0` | I |
| `0x7000020b88` | shared_ptr destructor: `__shared_weak_count` then frees | C |
| `0x7000020bac` | destroys the child at `+0x18` then frees the node | I |
| `0x7000020bfc` | 5-line deleting stub at the end of the ASTC table code: jumps to operator delete with the argumen... | I |
| `0x7000020c00` | shared_ptr destructor: `__shared_weak_count` then frees | C |
| `0x7000020c24` | destroys the child at `+0x18` then frees the node | I |
| `0x7000020c74` | 7-line deleting stub: tail-calls operator delete, with 2 unreachable trap sites in the following... | I |
| `0x7000020c80` | ASTC `BilerpGridPointFactorsForWeight` (299 lines): computes the grid coordinates and asserts the... | C |
| `0x70000210a0` | reads the block header at `+0x1a8`, copies `+0x174` into `+0x1a4` | I |
| `0x7000021570` | reads the header at `+0x1a8` and the table at `+0x148` | I |
| `0x70000217e0` | 602-line segment interpolation: reads the tables at `+0x1aa`, `+0x1b4` and `+0x178` and lerps with deno... | C |
| `0x7000022070` | clears a `0xd18`-byte block table then `f_70000240e0` | I |
| `0x70000240e0` | initialises a 16-entry table, count at `+0x10` up to 0xf | I |
| `0x7000024330` | decodes a block by partition count, asserting denom 3/7/15 | C |
| `0x70000245e0` | advances the bit cursor at `+0x10` by `x1` bits | I |
| `0x7000024680` | block decode loop reading bits with `f_70000245e0` | I |
| `0x7000025c80` | reads a weight from the table at `+0xff8` | I |
| `0x7000025f20` | tests bit `0x34` of `x2` then writes `0xff` bytes | I |
| `0x70000260c0` | calls `f_7000027080` on `+0x8` and stores byte `+0x3f` | I |
| `0x70000262c0` | packs three bytes into a 16-bit weight at `x3` | I |
| `0x70000263a0` | packs three bytes into a 16-bit entry with base `0x78` | I |
| `0x7000026540` | tests a signed byte against `-0x80` and packs a weight | I |
| `0x7000026630` | packs another weight from three bytes, testing `-0x80` | I |
| `0x7000026820` | selects the weight decode mode from flag bits | I |
| `0x7000027080` | dispatches on bit 1 of `+0x3` to `f_7000026820` or `f_70000273e0` | I |
| `0x7000027160` | converts weights: compares `x1` with 4, table `+0x568` | I |
| `0x70000273e0` | dual-plane weight decode helper taking seven arguments | I |
| `0x7000027770` | decodes a trit/quint weight and stores to `+0x3c` | I |
| `0x70000280b0` | dispatches weight decoding through the mode table at `+0x798` | I |
| `0x7000028220` | weight path for `x1` == 4: table `+0x568`, `f_70000284c0` | I |
| `0x70000284b0` | 9-line forwarder: zeroes `x1` and `x2` and tail-calls `f_70000284c0` | I |
| `0x70000284c0` | decodes the `0x81`-mode weights, compares `+0x0` with `0x81` | I |
| `0x70000287d0` | wraps `f_70000284c0` then two tail calls | I |
| `0x7000028820` | initialiser: zeroes the 16 bytes at `+0x0` and stores the incoming pair at `+0x10` | I |
| `0x7000028830` | 4-byte forwarder used by `0x70000341a0`: tail-calls `f_700002c6f8` with the arguments unchanged | I |
| `0x7000028834` | empty function, 5 lines: no loads, stores or calls in the body, prologue and return only | I |
| `0x7000028838` | 4-byte forwarder: tail-calls `f_700002c84c`, the getter for the double at `+0x10` | I |
| `0x700002883c` | constructs two 2-D vectors then tail `f_700002c910` | I |
| `0x7000028860` | 4-byte forwarder: tail-calls `f_700002c910` for the caller at `0x7000032f00` | I |
| `0x7000028864` | empty function, 5 lines: the body holds no operations, just the return | I |
| `0x7000028868` | 4-byte forwarder: tail-calls `f_700002cdc0` | I |
| `0x700002886c` | constructs four 2-D vectors at `+0x0`/`+0x10`/`+0x40` | I |
| `0x70000288a0` | 4-byte forwarder: tail-calls `f_700002ce3c` | I |
| `0x70000288a4` | empty function, 5 lines: no operations at all in the body, prologue and return | I |
| `0x70000288a8` | 6-line forwarder with one unreachable trap site: tail-calls `f_700002d7f8` | I |
| `0x70000288b0` | builds the 32-byte-segment vector via `f_700002a130` | I |
| `0x7000028ad0` | copies a 2-D point and indexes 32-byte entries at `+0x28` | I |
| `0x7000028b2c` | getter: returns the pointer at `+0x28` advanced by index * `0x20` | I |
| `0x7000028b40` | evaluates a cubic segment with `f_700002c6f8`/`f_700002c84c` | I |
| `0x7000028de0` | builds the 64-byte-segment vector via `f_7000029d00` | I |
| `0x7000029000` | copies a point and indexes 64-byte entries at `+0x28` | I |
| `0x700002905c` | getter: returns the pointer at `+0x28` advanced by index * `0x40` | I |
| `0x7000029070` | quadratic segment evaluation using `f_700002c868` and `f_700002c880` | I |
| `0x7000029330` | builds the `0xa0`-byte-segment vector via `f_7000029ea0` | I |
| `0x7000029560` | copies a point and indexes `0xa0`-byte entries | I |
| `0x70000295bc` | getter: returns the pointer at `+0x28` advanced by index * `0xa0` | I |
| `0x70000295d0` | builds the index: `f_700002d664` and `f_700002d7f8` | I |
| `0x7000029b00` | vector resize for 32-byte elements (shift by 5) | I |
| `0x7000029ce8` | vector throw helper: adds `0x4c0` to `x0` and calls `f_700000e650` for the length_error report | C |
| `0x7000029d00` | vector resize for 64-byte elements (shift by 6) | I |
| `0x7000029e80` | vector length_error helper, 13 lines with 3 trap sites: adds `0x4c0` and calls `f_700000e650` | C |
| `0x7000029ea0` | vector copy with memcpy then `f_700002a0d0` | I |
| `0x700002a0d0` | vector throw helper: calls the length_error reporter at `+0x4c0`, then tail-calls `f_700002a0e4` | C |
| `0x700002a0e4` | frees old elements (`f_700002d940`) then `f_700002a370` | I |
| `0x700002a130` | vectorised transform over XMM registers via `f_700002d9f4` | I |
| `0x700002a370` | vector resize computing a divide, then `f_700002a49c` | I |
| `0x700002a49c` | vector throw helper: reports length_error at `+0x4c0` and tail-calls `f_700002a4b0` | C |
| `0x700002a4b0` | floating-point constant builder: divides 1.0 by a sign-flipped zero and stores the two results at... | I |
| `0x700002a4c8` | dot product of two 2-D doubles (mul then add) | I |
| `0x700002a4d8` | scales the double at `+0x0` by `x0` | I |
| `0x700002a4f0` | msdfgen: builds an arc table using sin and doubles | C |
| `0x700002aba0` | resizes the arc vector and frees the old contents | I |
| `0x700002accc` | virtual: normalises with 1.0/0.0 constants, compares `x2` | I |
| `0x700002ae38` | constructs a shape: vtable `+0xed0`, four points at `+0x10` | I |
| `0x700002ae60` | constructs an 8-point shape with vtable from `+0x588` | I |
| `0x700002ae98` | virtual clone: allocates `0x30` bytes and copies the shape | I |
| `0x700002aed4` | virtual clone: allocates `0x50` bytes for the 8-point shape | I |
| `0x700002af18` | virtual returns the constant 1 (vtable `0x7002163ee0` slot 3) | I |
| `0x700002af20` | virtual returns the constant 3 (vtable `0x7002163f70` slot 3, the 8-point shape) | I |
| `0x700002af28` | virtual returns `x0 + 0x10`, the address of the first point pair (slot 4) | I |
| `0x700002af30` | virtual returns `x0 + 0x10` for the 8-point shape (vtable `0x7002163f70` slot 4) | I |
| `0x700002af38` | virtual returns the midpoint of the points at `+0x10` and `+0x20` (0.5 weight each) | I |
| `0x700002af64` | 8-point virtual: 50-line weighted blend of the `+0x20` and `+0x30` point pairs with the 0.5 constant,... | I |
| `0x700002b010` | virtual returns the `+0x20` point minus the `+0x10` point, a difference vector | I |
| `0x700002b024` | 8-point virtual: 56-line subtraction over the `+0x10`, `+0x20` and `+0x30` point pairs with the 1.0 con... | I |
| `0x700002b0dc` | virtual returns the zero vector: sets v0 and v1 to 0.0 | I |
| `0x700002b0e8` | 8-point virtual: 30-line arithmetic composing the `+0x10`, `+0x20` and `+0x30` points into eight output... | I |
| `0x700002b144` | virtual: 84-line arithmetic with fused multiply-adds and an absolute-value mask over the `+0x10` point | I |
| `0x700002b260` | 8-point virtual: 422-line routine that spills v8-v15 and makes four indirect calls over the `+0x10`... | I |
| `0x700002b89c` | virtual: compares the doubles at `+0x18` and `+0x28` and writes an integer result through `x2` | I |
| `0x700002b920` | 8-point virtual: 261-line routine over the point data that calls `f_700002db10` | I |
| `0x700002bcac` | virtual: compares the `+0x10` coordinate with the doubles at `x1` and `x2` and stores the clamped resul... | I |
| `0x700002bda0` | 8-point virtual: 238-line comparison against the `x1`/`x2` doubles that calls `f_700002da10` and ends i... | I |
| `0x700002c0b4` | virtual swaps the 16-byte pairs at `+0x10` and `+0x20` | I |
| `0x700002c0d0` | 8-point virtual reverses the point pairs: swaps `+0x10` with `+0x40` and `+0x20` with `+0x30` | I |
| `0x700002c0fc` | virtual sets the double at `+0x10` to 0.0 and the one at `+0x18` to 1.0 | I |
| `0x700002c108` | 8-point virtual: sets `+0x10` to 0.0 and `+0x18` to 1.0, then rebuilds `+0x20`/`+0x28` from the old extents | I |
| `0x700002c134` | virtual sets the double at `+0x20` to 0.0 and the one at `+0x28` to 1.0 | I |
| `0x700002c140` | 8-point virtual: sets `+0x40` to 0.0 and `+0x48` to 1.0, then rebuilds `+0x30`/`+0x38` from the old extents | I |
| `0x700002c16c` | virtual slot 15: allocates a `0x30`-byte shape copy | I |
| `0x700002c2a0` | virtual slot 15: allocates a `0x50`-byte shape copy | I |
| `0x700002c638` | allocates and copies an 8-point shape, then frees | I |
| `0x700002c6e0` | deleting destructor (vtable `0x7002163ee0` slot 1): tail-calls operator delete | I |
| `0x700002c6e4` | empty destructor (vtable `0x7002163ee0` slot 0): 5 lines with no operations | I |
| `0x700002c6e8` | deleting destructor (vtable `0x7002163f70` slot 1): 4-byte tail-call to operator delete | I |
| `0x700002c6ec` | zeroes the 16 bytes at `+0x8` and the pointer at `+0x0` of `x0` | I |
| `0x700002c6f8` | initialises a 3-D point from `x1` with w = 1.0 | I |
| `0x700002c754` | initialises a point from `x1` with w = -1.0 | I |
| `0x700002c810` | compares absolute coordinates then zeroes three pairs | I |
| `0x700002c84c` | getter: returns the double stored at `+0x10` | I |
| `0x700002c854` | zeroes the four 16-byte ranges at `+0x0`, `+0x8`, `+0x18` and `+0x28` | I |
| `0x700002c868` | zero-initialises a 2-D vector structure | I |
| `0x700002c880` | compares absolute doubles and zeroes `+0x18` | I |
| `0x700002c910` | computes a point at `+0x30` from `x1` | I |
| `0x700002c97c` | compares the coordinate at `+0x18` against a bound | I |
| `0x700002cdc0` | selects `+0x10` or `+0x18` by sign and returns the pair | I |
| `0x700002ce3c` | initialises a point and stores the pair at `+0x80` | I |
| `0x700002cef0` | compares the field at `+0x88` in a large shape routine | I |
| `0x700002d664` | compares absolute coordinates and zeroes `+0x88` | I |
| `0x700002d7f8` | branches on the sign of `+0x10` and returns a pair | I |
| `0x700002d940` | calls the virtual destructors of the object at `[x1]` | I |
| `0x700002d974` | thunk: dereferences `x0` and tail-dispatches to the object's vtable slot `+0x8` | I |
| `0x700002d98c` | destroys the object at `[x19]` through its vtable | I |
| `0x700002d9e4` | getter: returns the 8-byte field at `+0x0` | I |
| `0x700002d9ec` | getter: loads and returns `LD64[x0 + 0x0]` for three callers including the msdfgen caller | I |
| `0x700002d9f4` | getter: returns the first 8-byte field of the object at `x0` | I |
| `0x700002d9fc` | getter: returns `LD64[x0 + 0x0]`; the 20-byte body adds 3 unreachable trap sites | I |
| `0x700002da10` | computes a distance with sqrt and double math | C |
| `0x700002db10` | arc evaluation using acos, cos, pow and sqrt | C |
| `0x700002dea0` | 8-line forwarder with 3 trap sites: tail-calls `f_700002deb0` | I |
| `0x700002deb0` | bitmap dispatch: allocates a buffer then `f_700002fd00` | I |
| `0x700002e0b0` | rasterises an edge: `f_7000034bb4` then `f_700002e860` | I |
| `0x700002e860` | converts pixel coordinates to doubles with a -0.5 offset | I |
| `0x700002ea60` | main edge rasteriser: `f_7000032390` and `f_700002fad0` | I |
| `0x700002fad0` | span filler calling `f_7000032510` across the row | I |
| `0x700002fd00` | builds the shape bitmap; `f_7000035110` and `f_700002c854` | I |
| `0x7000030c90` | span filler variant calling `f_7000033040` | I |
| `0x7000030ec0` | second bitmap builder using `f_7000028de0` and `f_7000035110` | I |
| `0x7000031e70` | span filler variant calling `f_70000339a0` | I |
| `0x70000320a0` | clears a w*h matrix computed from `+0x8` and `+0xc` | I |
| `0x7000032110` | initialises a bitmap: copies bounds, memsets the pixel buffer | I |
| `0x7000032158` | sets the double at `+0x40` to 0.0 | I |
| `0x7000032160` | sets the double at `+0x48` to 0.0 (10-line body with 2 trap sites) | I |
| `0x7000032170` | evaluates a transform using `f_700002d9fc` and `f_7000034b74` | I |
| `0x7000032350` | fills the w*h pixel buffer with a byte value | I |
| `0x7000032390` | computes first-pixel coverage with -0.5 offsets | I |
| `0x7000032510` | coverage accumulation calling `f_700002da10` | I |
| `0x7000032988` | vector throw helper: adds `0x4c0` to `x0` and calls `f_700000e650` to report length_error | C |
| `0x70000329a0` | span coverage: converts with s2d then tail `f_7000032b2c` | I |
| `0x7000032b2c` | dispatches two coverage paths by the bits of `x1` | I |
| `0x7000032cd0` | converts coverage to a pixel index, stores `+0x8` | I |
| `0x7000032f00` | clips a segment against the tile using `f_700002c97c` | I |
| `0x7000033040` | accumulates coverage with `f_700002da10` then `f_7000032b2c` | I |
| `0x7000033530` | row coverage: converts with s2d then tail `f_70000336bc` | I |
| `0x70000336bc` | dispatches coverage to `f_7000033860` by flag bits | I |
| `0x7000033860` | clips against the tile using `f_700002c97c` (quadratic form) | I |
| `0x70000339a0` | row coverage: chooses `f_7000033ea0` or `f_70000341a0` | I |
| `0x7000033e90` | dispatcher: tests the flag byte at `x3` and tail-calls `f_7000033ea0` when set, else `f_70000341a0` | I |
| `0x7000033ea0` | edge flattening: builds the segment list with `f_7000028b40` | I |
| `0x70000341a0` | edge flattening variant using `f_7000028838` | I |
| `0x7000034480` | dispatcher with a saved frame: calls `f_70000344f0` or `f_7000034830` on the `x3` flag, then tail-calls... | I |
| `0x70000344f0` | builds the `0xa0`-record list via `f_70000295d0` | I |
| `0x7000034830` | builds the box list via `f_70000288a8` | I |
| `0x7000034b4c` | vector throw helper: reports length_error at `+0x4c0`, then tail-calls `f_7000034b60` | C |
| `0x7000034b60` | copies the 16-byte block at `x1` to `+0x0` and the one at `x2` to `+0x10` | I |
| `0x7000034b74` | adds two double 2-D vectors componentwise | I |
| `0x7000034b94` | subtracts the normalised vectors componentwise | I |
| `0x7000034bb4` | componentwise divide forming a direction, then zeroes fields | I |
| `0x7000034bc8` | zeroes a `0x28`-byte structure: the `+0x0` pair, `+0x10`, the byte at `+0x18` and `+0x20` | I |
| `0x7000034be0` | destroys a vector of `0x18`-byte records via `f_7000035160` | I |
| `0x7000034cb0` | copies the arc list with `f_700002aba0` and `f_700002d9e4` | I |
| `0x7000035110` | returns whether the range at `+0x0` is non-empty | I |
| `0x7000035144` | vector throw helper: adds `0x4c0` to `x0` and calls `f_700000e650` (2 trap sites) | C |
| `0x7000035160` | vector resize: memset then `f_7000035144` | I |
| `0x7000035378` | frees the list at `+0x8` via `f_7000057178` | I |
| `0x7000035380` | decoder cleanup: frees `+0x610` and the temp buffers | C |
| `0x7000035470` | image decode output copy: allocates, memcpy, frees state | C |
| `0x7000035730` | argument marshal wrapper: stashes five args on the stack, zeroes four 16-byte slots and calls f_7... | I |
| `0x7000035780` | printf-style writer: builds the argument block for the "`11 4 22 44 44 22 444444`" spec and calls... | C |
| `0x7000035920` | argument marshal wrapper for the "111 221 2222 11" format: stashes four args and calls `f_7000035970` | C |
| `0x7000035970` | 463-line variable-argument formatter: matches each spec character with memcmp and calls `f_7000041`... | C |
| `0x7000035ff0` | argument marshal wrapper: stashes four args, zeroes the stack slots and calls `f_7000036040` | C |
| `0x7000036040` | 489-line float formatting routine: uses sprintf and frexpf to render the numbers, asserting with... | C |
| `0x7000036730` | stb_image_write's `stbi_zlib_compress`: 1269-line `DEFLATE` encoder that finds the best match and e... | C |
| `0x7000037880` | stbi_write_png_to_mem: 670-line PNG encoder that filters the rows and calls `f_7000036730` to compr... | C |
| `0x7000038250` | 304-line pixel row copy: picks a table by the `x4` flag and writes the converted bytes at the `x6`/`x1`... | I |
| `0x7000038680` | loads an image with stb_image then converts it | C |
| `0x70000386e0` | argument marshal wrapper: stashes four args plus `x6`, zeroes the stack slots and calls `f_7000038730` | I |
| `0x7000038730` | stb_image to texture converter calling `f_70000410f0` | I |
| `0x7000039a70` | stbi__load_and_postprocess_8bit: 259 lines converting the loaded image to 8 bits after asserting... | C |
| `0x7000039e00` | runs the stb_image decoder over a memory stream | C |
| `0x7000039e50` | image loader entry: `f_7000039ea0` with unknown image type | C |
| `0x7000039ea0` | HDR image loader: 368 lines that probe the header, convert with powf and report "... | C |
| `0x700003a3c0` | Radiance HDR header parser: matches "`#?RADIANCE`" at `x23+0xcf6` and returns the image descriptor... | C |
| `0x700003a860` | PNG row handling: allocates rows at `+0x610` | C |
| `0x700003a940` | zlib inflate: 1334-line decoder that seeds the window from the header and rejects "... | C |
| `0x700003bb50` | image decode finish: allocates the output then frees state | I |
| `0x700003bda0` | builds a memory reader window from `x2` to `x3` | I |
| `0x700003be00` | file image loader: fopen the path, ftell for the size, decode through `f_700003bf40` and fclose, re... | C |
| `0x700003bf40` | image loader core: allocates a `0x4888`-byte context with operator new[] and identifies the format,... | C |
| `0x700003c540` | memory-backed image wrapper: sets the input range [`x0`, `x0`+`x1`] on the stack and calls `f_700003bf40` | I |
| `0x700003c590` | SIMD colour transform: calls `f_700003d150` on four lanes | I |
| `0x700003d150` | SIMD: adds u16 lane pairs (packed transform) | I |
| `0x700003d620` | SIMD second variant selected when `x4` equals 2 | I |
| `0x700003e8a0` | image scaling: `f_700003f980` then `f_7000056a60` | I |
| `0x700003f980` | three-tap filter comparison over bytes at `x1` | I |
| `0x700003fc30` | 9-line forwarder: sets `x2` = 1 and tail-calls `f_700003f980` (2 trap sites) | I |
| `0x700003fc40` | applies the three-tap filter twice then `f_700003fc90` | I |
| `0x700003fc80` | forwarder: sets `x4` = 0 and tail-calls `f_700003fc90` | I |
| `0x700003fc90` | resamples a row with `f_7000056f20` | I |

</details>
<details>
<summary><code>0x7000040000</code> to <code>0x700007ffff</code> · 292 functions</summary>

| Address | Role | Tag |
|---|---|---|
| `0x7000040b40` | forwarder: sets `x4` = 1 and tail-calls `f_700003fc90`, the flag variant of `0x700003fc80` | I |
| `0x7000040b50` | stb_image helper: `f_7000040d20` then `f_7000040e90` | C |
| `0x7000040d20` | stbiw__writefv: 114-line printf-style writer that walks the format string at `x1` and asserts on un... | C |
| `0x7000040e90` | resampling loop calling `f_7000040d20` | I |
| `0x7000041080` | 34-line adapter that builds the argument block for the "`111 221 2222 11`" spec and calls f_70000... | C |
| `0x70000410f0` | converts decoded image rows into the texture layout | H |
| `0x7000041e90` | stream read at vtable slot 16 using fread | C |
| `0x7000041ec0` | stream skip at slot 17: fseek, fgetc, ungetc | C |
| `0x7000041f10` | stream end test at slot 18: feof then ferror | C |
| `0x7000041f60` | stb_image format dispatcher: 2908 lines probing PNG, BMP, PSD, GIF, JPEG and TGA with 28 indirect... | C |
| `0x70000447f0` | bit reader: advances the cursor at `+0xc0` | I |
| `0x7000044b90` | PICT probe: calls `f_7000051760` to match "`PICT`" and rewinds the input cursor at `+0xc0` | C |
| `0x7000044c70` | 764-line image loader: validates the header, rejects "`bad file`"/"`bad format`" and reports "... | C |
| `0x70000456c0` | JPEG start-of-image setup: allocates the `0x4888`-byte context with operator new[] and rejects inpu... | C |
| `0x7000045910` | JPEG decoder core: 2583 lines parsing the SOS and DHT/DQT markers, rejecting "`bad SOS`" and "... | C |
| `0x7000047dc0` | bit reader variant advancing `+0xc0` by one | I |
| `0x7000047f30` | 163-line image loader: checks the input size against "`too large`" and converts the pixels throug... | C |
| `0x7000048170` | Radiance HDR loader: 878 lines parsing the header and rejecting "`not HDR`" and "... | C |
| `0x7000048d80` | 281-line float-to-8-bit conversion: scales the pixels with powf and reports "`outofmem`" when a b... | C |
| `0x7000049160` | reads a 16-bit value advancing the `+0xc0` cursor | I |
| `0x70000495f0` | TGA loader: 1062 lines reading the header and palette, rejecting "`bad palette`" and asserting th... | C |
| `0x700004a490` | input getter: returns the byte at the `+0xc0` cursor and advances it, restoring the cursor when the... | I |
| `0x700004a550` | PNG decoder: 1822 lines checking the signature and the IHDR, then the PLTE and chunk type fields | C |
| `0x700004bed0` | stbi__convert_format: converts the pixel format, asserting req_comp is 1..4 and reallocating thro... | C |
| `0x700004ca10` | stbi__convert_format16: the 16-bit variant of the format conversion, asserting req_comp is 1..4 a... | C |
| `0x700004d4f0` | seeks the `+0xc0` cursor by `x1` bytes | I |
| `0x700004d540` | reads two bytes and combines them big-endian | I |
| `0x700004d570` | input getter: reads one byte from the `+0xc0` cursor with a bounds check and makes two indirect dis... | I |
| `0x700004d6c0` | copies n bytes from the stream, advancing `+0xc0` | I |
| `0x700004d790` | stbi__compute_transparency16: applies the 16-bit colour key and asserts the output channel count... | C |
| `0x700004d890` | stbi__compute_transparency: applies the 8-bit colour key and asserts the output channel count is... | C |
| `0x700004d990` | stbi__de_iphone: reorders the colour bytes of iPhone screenshots after checking img_out_n is 4 | C |
| `0x700004db50` | PNG row decoder: 1500 lines unfiltering each row and rejecting "`invalid filter`" and "... | C |
| `0x700004f080` | allocates an image buffer after overflow checks | I |
| `0x700004f1d0` | multiply-overflow check using udiv32 then compare | I |
| `0x700004f230` | allocates a 2-D image buffer with overflow checks | I |
| `0x700004f360` | reads a big-endian 16-bit value from the stream | I |
| `0x700004f390` | input byte reader: returns the byte at the `+0xc0` cursor, advancing it, with two indirect dispatch... | I |
| `0x700004f4e0` | BMP loader: 446 lines distinguishing `BMP RLE` from `BMP JPEG/PNG` and rejecting "`not BMP`" and... | C |
| `0x700004fb50` | counts the bits needed for a value | I |
| `0x700004fbc0` | population count of `x0` with a `0x3f` mask | I |
| `0x700004fc00` | BMP header parse switching on bit depth `0x20`/`0x10` | C |
| `0x700004fc60` | GIF decoder: 1084 lines parsing the image descriptor and colour table, rejecting "... | C |
| `0x7000050b70` | GIF loader: 433 lines reading the screen descriptor and rejecting input with "`not GIF`" | C |
| `0x7000051180` | GIF bit-stream helper: sets up the `+0x38`/`+0x39` reader state and makes three indirect calls while... | I |
| `0x7000051360` | 86-line table lookup: reads the 16-bit entry at `+0x834` + `x1`*4 against the table base at `+0x8838` | I |
| `0x7000051490` | decodes `x2` sample components into the row buffer | I |
| `0x7000051760` | row decode: reads via `+0xc0`, flags at `+0x38` | C |
| `0x70000519b0` | 243-line header reader: reports "`bad file`" while parsing the header fields and the interleave g... | C |
| `0x7000051ce0` | JPEG frame setup: reads the frame header and rejects input with "`no SOI`" or "`no SOF`" | C |
| `0x7000051e60` | fills a rectangle from a value pair, 268 ops | H |
| `0x7000052260` | writes a run of `x4` bytes with stride `x5` | I |
| `0x7000052340` | converts a 2-bit index to RGB and stores it | I |
| `0x7000052400` | JPEG marker scan reading the table at `+0x4828` | C |
| `0x70000525b0` | JPEG marker loop: 1013 lines parsing DQT, DHT and SOF markers and reporting "`bad DHT header`" or... | C |
| `0x70000533b0` | JPEG SOF parser: 553 lines validating the frame length and rejecting "`only 8-bit`" and "`0 width`" | C |
| `0x7000053b70` | Huffman table builder: 425 lines counting the code lengths with memset and rejecting "... | C |
| `0x7000054120` | frees the JPEG component planes | I |
| `0x7000054410` | no operations at all: 16-byte body of 9 C lines | H |
| `0x7000054420` | copies `x3` bytes with a 2-bit right shift | I |
| `0x7000054460` | expands a single byte across the output then interleaves | I |
| `0x7000054530` | planar-to-interleaved copy over `x3` by `x4` samples | I |
| `0x70000545f0` | 188-line Huffman decode loop that reports "`bad huffman code`" and calls `f_7000054890` for the nex... | C |
| `0x7000054890` | bit reader: refills from the `+0x4820` state and returns the next bits (2 indirect sites) | I |
| `0x7000054ab0` | stbi__jpeg_huff_decode: walks the Huffman tree from the `+0x4820` state, asserting the code length... | C |
| `0x7000054c20` | 393-line image loader: resets the `+0xc0` cursor from `+0xd0` and rejects sample ranges where "... | C |
| `0x7000055180` | checks `x0` divisible by `x1` and a size bound | I |
| `0x70000551f0` | allocates an image buffer for a w*h product | I |
| `0x7000055350` | scales samples by the max value fields at `+0x38` | C |
| `0x7000055540` | PNG row filter reading the `+0xc0` cursor | I |
| `0x70000557c0` | converts samples to float with ldexpf | C |
| `0x7000055900` | `DEFLATE` Huffman builder: 356 lines zeroing the `0x400`-entry table and rejecting "`bad codelengths`... | C |
| `0x7000055e00` | reads a big-endian 16-bit header field | I |
| `0x7000055f70` | image decode path calling `f_7000051760` and `f_700004d570` | I |
| `0x7000056380` | parses a Radiance HDR header with strtol and strncmp | C |
| `0x7000056510` | PNG decode loop reading through `f_700004f390` | I |
| `0x7000056a60` | horizontal resample tap weighting over bytes at `x1` | I |
| `0x7000056f20` | SIMD: masks 12-bit and 3-bit samples with `0x3000` | I |
| `0x7000057178` | recursively frees both children then the node | I |
| `0x70000571c0` | 116-caller allocator: walks the free list through `+0x0`/`+0x8` and links the block back into the lis... | I |
| `0x70000575e0` | vtable slot 9 method: rewires the list node at `+0x608` (`x1+0x0` and `+0x10`, `x8+0x8`) and tail-calls f... | I |
| `0x7000057610` | node equality: memcmp of the key at `+0x8` | C |
| `0x70000576c8` | constructs a `std::string` from the stored key | C |
| `0x70000576f0` | string map lookup for the Uniform/Athletic/... style enum | C |
| `0x7000057774` | ofstream destructor using the static at `+0x5c0` | C |
| `0x70000577d0` | JSON failure path: frees the value then aborts | C |
| `0x70000579e0` | locale setup: localeconv then allocates `0x28` bytes | C |
| `0x7000057be0` | nlohmann iterator dereference: switches on the value type byte and asserts the iterator still bel... | C |
| `0x7000057cb4` | initialises an ostream: ios_base plus streambuf at `+0x78` | C |
| `0x7000057d70` | ostream cleanup: ios_base and locale then frees | C |
| `0x7000057df0` | nlohmann value copy: 224 lines duplicating the container behind `+0x8` with operator new and memcpy... | C |
| `0x70000580e8` | vector throw helper: reports length_error at `+0x4c0` then tail-calls `f_70000580fc` (23 callers) | C |
| `0x70000580fc` | frees the tree at `+0x40`/`+0x58` via `f_70000582d0` | I |
| `0x7000058170` | destroys a node's children then frees the node | I |
| `0x7000058230` | frees the sub-tree at `+0x58` | I |
| `0x70000582d0` | recursively frees the tree at `[x1]` | I |
| `0x7000058430` | EXR metadata copy: allocates, memcpy, then `f_70000580e8` | C |
| `0x70000586e0` | ofstream destructor using the static at `+0x8` | C |
| `0x7000058740` | ofstream destructor then frees the object | C |
| `0x700005879c` | ofstream destructor (static `+0x8`) then frees | C |
| `0x7000058804` | recursively frees both children then the node | I |
| `0x7000058860` | JSON object find: memcmp keys then `f_7000013788` | C |
| `0x7000058a40` | builds a key string and vector for a lookup | C |
| `0x7000058b80` | JSON insert: allocates the node, memmove, frees the old | C |
| `0x7000058d7c` | vector throw helper: adds `0x4c0` and calls `f_700000e650`, then tail-calls `f_7000058d90` (8 callers) | C |
| `0x7000058d90` | 83-line json value initialiser: zeroes `+0x0` through `+0x58`, then raises the length_error throw hel... | C |
| `0x7000058ea4` | nlohmann `parse_error` builder: formats the "`parse error`" text with the adapter's line and colu... | C |
| `0x70000590d8` | runtime_error destructor (vtable slot 0) | C |
| `0x7000059110` | vector growth for 64-byte elements (`x8` shifted by 6) | I |
| `0x7000059218` | noreturn throw helper for nlohmann's `std::vector:` reports length_error for the json container at... | C |
| `0x7000059230` | nlohmann JSON sax callback: grows the stack vector at `x21+0x78` then dispatches a parsed value, al... | C |
| `0x7000059460` | nlohmann JSON: closes a JSON object - checks ref_stack and keep_stack are non-empty, then pops th... | C |
| `0x700005970c` | JSON array append via `f_7000058860` | C |
| `0x7000059900` | same sax dispatch as `0x7000059230` but on the array path: resizes the vector at `x21+0x78` then tail... | C |
| `0x7000059b3c` | nlohmann JSON: closes a JSON array - asserts ref_stack and keep_stack are non-empty before poppin... | C |
| `0x7000059c80` | builds and throws a nlohmann json `out_of_range` exception that carries the library's [json.excep... | C |
| `0x7000059d98` | nlohmann JSON `handle_value` / `object_element`: pops the key_keep_stack frame and stores the par... | C |
| `0x7000059fd4` | vector length_error throw for the json value at `x0+0x4c0`, then a tail into the [json.exception. m... | C |
| `0x7000059fe8` | formats a nlohmann json exception message: writes the fixed prefix "`[json.exception.`" and appen... | C |
| `0x700005a134` | runtime_error deleting destructor | C |
| `0x700005a170` | what() override of the json exception object: adds `0x10` to the this pointer and forwards to std::... | C |
| `0x700005a178` | runtime_error deleting destructor (second class) | C |
| `0x700005a1b4` | nlohmann sax `handle_value` overload: verifies keep_stack and key_keep_stack, then tails to the n... | C |
| `0x700005a3f0` | another `handle_value` overload of the same sax parser: identical stack checks, but continues at... | C |
| `0x700005a62c` | handle_value overload that also calls the fourth stack helper `f_7000013788` before continuing into... | C |
| `0x700005a868` | handle_value path for a 4-byte value type: same four json calls, one op shorter than its siblings... | C |
| `0x700005aaa0` | grows the nlohmann json array: operator new plus memmove of the element block, then continues the... | C |
| `0x700005ad7c` | last `handle_value` overload of the chain: stack checks then a tail to the error-message builder... | C |
| `0x700005afb8` | builds the parse-error location text from the input adapter's line and column counters, via to_st... | C |
| `0x700005b0f8` | runtime_error deleting destructor (third class) | C |
| `0x700005b140` | JSON variant visit with tag 1, aborts on error | C |
| `0x700005b2b0` | JSON variant visit with tag 2, aborts on error | C |
| `0x700005b420` | handle_value overload taken when the value-type byte at `+0x0` is 1; checks the stacks and calls f_... | C |
| `0x700005b570` | JSON array copy-assign via `f_7000014188` and `f_7000013438` | C |
| `0x700005b69c` | handle_value overload for a 32-bit value type: compares the type byte to 1 twice, then calls f_70... | C |
| `0x700005b7f0` | JSON array copy-assign variant | C |
| `0x700005b918` | handle_value overload for the 8-byte value type: two compare-and-branch assert pairs, then a tail... | C |
| `0x700005ba60` | JSON array move-assign variant | C |
| `0x700005bb88` | handle_value overload that first calls `f_7000013788`, then continues into the object path at f_700... | C |
| `0x700005bce0` | JSON array copy cloning each element with `f_7000013788` | C |
| `0x700005be00` | handle_value overload for the 4-byte type with two assert branches, continuing at `f_700005bf50` | C |
| `0x700005bf50` | JSON array assign that also builds a string key | C |
| `0x700005c078` | allocates and memmoves storage for the nlohmann json object being built, then tails to `f_700005c3`... | C |
| `0x700005c320` | JSON array resize-assign with memmove | C |
| `0x700005c500` | handle_value overload for the 4-byte type with two assert branches, continuing at `f_700005c650` | C |
| `0x700005c650` | JSON array assign variant (element-wise copy) | C |
| `0x700005c778` | JSON document copy: memcpy plus `f_70000580e8` | C |
| `0x700005c8c0` | `std::vector` length_error throw for the container at `x0+0x4c0`, tailing into the iterator check at... | C |
| `0x700005c8d4` | nlohmann iter_impl::operator*: asserts `m_object != nullptr`, then returns the array or object el... | C |
| `0x700005c9b0` | nlohmann binary input reader parse_binary: reads one typed value (float, integer, string, bytes)... | C |
| `0x700005da5c` | shared_ptr destructor: `__shared_weak_count`, clears `+0x0` | C |
| `0x700005da70` | deleting destructor releases shared count then frees the object | I |
| `0x700005daa4` | virtual thunk: reloads the control-block pointer at `x0+0x18` and dispatches through its vtable slo... | I |
| `0x700005dab0` | deleting-destructor stub: tail-calls the allocator's free/operator delete on `x0`; 5 lines, 4 bytes | I |
| `0x700005dab4` | virtual thunk calling basic_string helper on member at `+0x8` | C |
| `0x700005dabc` | virtual thunk calling basic_string helper on member at `+0x8` | C |
| `0x700005dac4` | empty function, 5 lines: 4-byte body with no operations (vtable `0x7002164188` slot 2 of 4) | I |
| `0x700005dac8` | deleting destructor for the basic_string-derived class: tail-calls operator delete; 5 lines, 4 bytes | I |
| `0x700005dacc` | switch on the value-type byte (`x0` minus 4, three cases) dispatching to three handlers; aborts on... | I |
| `0x700005db1c` | serialises a floating value: compares its magnitude with the limit at `x19+0x27c` then dispatches t... | I |
| `0x700005db9c` | dispatches on byte tag 5, 7 or 6 and aborts otherwise | I |
| `0x700005dbf0` | nlohmann serializer::dump_escaped: UTF-8 decodes each byte and writes its escaped form into the 4... | C |
| `0x700005e030` | nlohmann serializer::dump_integer for signed 64-bit: writes the sign and decimal digits into the... | C |
| `0x700005e240` | nlohmann serializer::dump_integer, unsigned variant: no sign test, writes the digits starting at... | C |
| `0x700005e3c0` | nlohmann `to_chars` entry: checks the value is finite then runs `grisu2` to get the shortest deci... | C |
| `0x700005e5c0` | nlohmann to_chars::format_buffer: lays the digits and exponent out in the destination buffer usin... | C |
| `0x700005e910` | nlohmann to_chars::compute_boundaries: splits a finite double into upper and lower boundary value... | C |
| `0x700005eaa0` | nlohmann `grisu2` outer step: asserts the cached-power exponents agree, then calls `0x700005ec40` a... | C |
| `0x700005ec40` | nlohmann `get_cached_power_for_binary_exponent`: asserts e in [-1500,1500] then indexes the cache... | C |
| `0x700005eda0` | nlohmann `grisu2_digit_gen`: generates the decimal digits and exponent from the boundary values,... | C |
| `0x700005f120` | nlohmann `grisu2_round`: rounds the generated digits against delta while enforcing `len >= 1` and... | C |
| `0x700005f260` | returns a pointer to the last character of the string at `x0` (base + size - 1), honouring nlohmann... | I |
| `0x700005f290` | compares a buffer with memcmp then allocates a copy | I |
| `0x700005f410` | grows a container with operator new and memmove, JSON helper | I |
| `0x700005f540` | long key comparison with memcmp over data at `+0x8` | I |
| `0x700005f950` | guarded cache lookup through fields `+0xc80` and `+0xc88` | I |
| `0x700005fac0` | guarded wrapper adds `0x110` to key then calls `f_700005fbf0` | I |
| `0x700005fbf0` | guarded cache lookup splitting the name with strchr | I |
| `0x700005fdd0` | guarded linear search of the list at `+0xc88` | I |
| `0x700005fe90` | guarded list scan ending in virtual call at `+0x40` | I |
| `0x700005ff50` | guarded iteration over entries fetched from `+0xc88` | I |
| `0x7000060010` | guarded lookup returning 1 when the entry pointer is non-null | I |
| `0x70000600d4` | predicate on a pointer field: returns 1 when `LD64[x0+0x0]` is non-null, else 0 | I |
| `0x70000600e4` | guarded lookup with null early-out over the `+0xc80` list | I |
| `0x70000601b0` | opens a file at name`+0x75` and reads it | C |
| `0x7000060310` | tinyexr `ParseEXRHeaderFromFile`: validates the three pointers, reads the file and parses the EXR h... | C |
| `0x70000604e0` | releases an EXR image structure, following pointer at `+0x68` | I |
| `0x70000605d0` | tinyexr `LoadEXRImageFromFile`: opens the EXR, checks its size, parses version/header and decodes p... | C |
| `0x7000060880` | recursively frees an image buffer tree of 2782 ops | I |
| `0x70000609c0` | tinyexr `ParseEXRHeaderFromMemory`: checks the buffer is longer than 7 bytes then parses the header... | C |
| `0x7000060d10` | tinyexr header attribute loop: matches `tiles`, `compression`, `channels`, `dataWindow`,... | C |
| `0x7000061a50` | tinyexr `ConvertHeader`: validates info.type against tiledimage/deeptile and copies the fields into... | C |
| `0x7000062120` | tinyexr `LoadEXRFromMemory`: parses an in-memory EXR and returns RGBA float pixels, warning when th... | C |
| `0x7000062a50` | tinyexr `DecodeEXRImage`: decodes the channels into the requested pixel buffer, validating the data... | C |
| `0x70000635f0` | reads a whole file with fopen, ftell and fread | C |
| `0x70000636f0` | tinyexr `SaveEXRNPartImageToMemory`: serialises an EXR header plus pixel data into an in-memory EXR... | C |
| `0x7000065f50` | assigns a `std::string` member from a C `string`: strnlen for the length, operator new, memset/memc... | C |
| `0x70000662d0` | copies a vector of records then tails `f_7000066570` | I |
| `0x7000066570` | copies N records into fresh storage, memsets, `f_700003bda0` | I |
| `0x70000666d4` | vector constructor zeroes head, allocates `x1` entries, throws | I |
| `0x7000066740` | destroys a decoder context freeing three member vectors | I |
| `0x70000668f0` | helper on two struct pointers: reads the 32-bit fields at `+0x8`, `+0x10` and `+0x44` of `x2` and forward... | I |
| `0x7000066d70` | allocates decode buffers, frees old ones, stores result | I |
| `0x70000676c0` | tinyexr tile/data-window validation ahead of decoding: checks tile width and height and the data... | C |
| `0x7000068110` | texture loader branch that rejects a component count above 4, then decodes through the format-spe... | C |
| `0x7000068830` | case-insensitive extension test: returns 1 when the file name ends in `.hdr` or `.exr`, 0 otherwise | C |
| `0x7000068890` | loads an image file by extension: `.dds` through `f_7000073050`, `.exr`/`.hdr` through `LoadEXRFromM`... | C |
| `0x7000068ac0` | same extension dispatch as `0x7000068890` but routing the `.dds` case through `f_700007cf00`, the blo... | C |
| `0x7000068cf0` | image-loader front end: picks the decoder from the file extension (`.astc`, `.jpeg`, `.jpg`,... | C |
| `0x7000069490` | reallocates vector storage and copies elements with memcpy | I |
| `0x7000069610` | rebuilds a string or vector buffer, copying characters | I |
| `0x7000069790` | second image-loader entry point: same extension switch, allocates the destination and decodes thr... | C |
| `0x7000069f50` | reallocates vector storage and copies elements with memcpy | I |
| `0x700006a0d0` | decodes one image via libwebp then releases scratch buffers | I |
| `0x700006a1a0` | decodes one image via libwebp variant then releases scratch | I |
| `0x700006a270` | DDS decode allocates the output array with operator new[] | I |
| `0x700006aab0` | computes a per-element float divisor from count and stride | I |
| `0x700006ab70` | second DDS decode path allocates buffers, calls `f_7000060880` | I |
| `0x700006b3c0` | file-path image loader: opens the file, then parses the EXR version and header, logging both fail... | C |
| `0x700006b810` | memory-buffer image loader: sniffs the extension then parses an EXR version and header straight o... | C |
| `0x700006bb80` | computes a byte count `x9` times `x8` | I |
| `0x700006bc50` | classifies block header bytes at +6, +4, +5 into 0xd/0xe | I |
| `0x700006bdc0` | grows the buffer at `[x0+0x8]` then tails `f_700006bf20` | I |
| `0x700006bf20` | copies records into new storage then tails `f_700006c07c` | I |
| `0x700006c07c` | vector length_error throw on the container at `x0+0x4c0`, tailing into `f_700006c090`; 11 lines | C |
| `0x700006c090` | inserts vector elements using operator new, memmove, memcpy | I |
| `0x700006c370` | inserts vector elements using operator new, memmove, memcpy | I |
| `0x700006c650` | reallocates a record array, moves elements, `f_700006c874` | I |
| `0x700006c874` | vector length_error throw on the container at `x0+0x4c0` with no continuation; 12 lines, trap=2 | C |
| `0x700006c890` | appends a run of records into new storage | I |
| `0x700006cb40` | allocates a `0x38`-byte node, copies a strlen-sized key | I |
| `0x700006cd30` | recursively frees a binary tree of nodes | I |
| `0x700006cd80` | tinyexr `SaveEXRImageToMemory` compression dispatch: zip, RLE or ZFP per tile before the data is wr... | C |
| `0x700006edc0` | rebuilds a block vector with operator new and memset | I |
| `0x700006efac` | vector length_error throw, tailing into the `vector` helper at `f_700006efc0`; 20 bytes | C |
| `0x700006efc0` | vector length_error throw helper reached from 15 call sites; no tail because the throw never returns | C |
| `0x700006efe0` | inserts records at index `x4` with memmove | I |
| `0x700006f2f8` | vector constructor zeroes head, allocates `x1` entries, throws | I |
| `0x700006f35c` | vector constructor doubling capacity, memset then allocate | I |
| `0x700006f3c4` | vector length_error throw tailing into `f_700006f3d8`; one link in the noreturn chain used by the E... | C |
| `0x700006f3d8` | vector length_error throw tailing into `f_700006f3ec`; sits in the same chain the EXR writer uses | C |
| `0x700006f3ec` | `std::vector` out_of_range throw for the container at `x0+0x4c0`, tailing into `f_700006f400` | C |
| `0x700006f400` | zero-fills a `0x1d8`-byte decode structure with memset | I |
| `0x700006f770` | reallocates vector storage and memsets the new block | I |
| `0x700006f99c` | vector length_error throw tailing into `f_700006f9b0`; a single-caller noreturn path in the EXR code | C |
| `0x700006f9b0` | reallocates vector storage and memsets the new block | I |
| `0x700006fb9c` | vector length_error throw tailing into `f_700006fbb0`; two callers from the EXR decode paths | C |
| `0x700006fbb0` | reserves capacity from element count (pointer difference >>3) | I |
| `0x700006fce0` | tinyexr tile decoder: checks the compressed tile length then inflates it into the tile buffer, pr... | C |
| `0x7000070110` | allocates and zeroes a decode buffer, releases the old | I |
| `0x7000070250` | main tile decoder allocating, copying and populating output tiles | I |
| `0x70000723f0` | allocates tile row buffers with operator new[] and zeroes | I |
| `0x7000072c78` | `std::vector` out_of_range throw for the container at `x0+0x4c0`, tailing into `f_7000072c8c` | C |
| `0x7000072c8c` | second out_of_range throw of the pair: same container offset, tailing into `f_7000072ca0` | C |
| `0x7000072ca0` | frees the vector storage owned at `[x0]` | I |
| `0x7000072dd0` | rebuilds a 4-byte element vector from its count | I |
| `0x7000072ef8` | vector length_error throw with 9 callers (image loaders and `FaceScan` code), tailing into `f_700007`... | C |
| `0x7000072f0c` | out_of_range throw for the container at `x0+0x4c0`, tailing into the `LoadEXRFromMemory` error routin... | C |
| `0x7000072f20` | loads an `.exr` image via `LoadEXRFromMemory`, prints "`ERROR: LoadEXRFromMemory - %s`" on failure... | C |
| `0x7000073050` | loads a `.webp` or `.astc` file into a new buffer and forwards the `.exr` case to `f_700006b810` | C |
| `0x7000073450` | rebuilds a 16-byte element vector from its count | I |
| `0x7000073574` | vector length_error throw for the container at `x0+0x4c0`; 12 lines, no continuation, trap=2 | C |
| `0x7000073590` | rebuilds a 4-byte element vector from its count | I |
| `0x70000736b4` | vector length_error throw tailing into `f_70000736c8`; two callers from the image/format code | C |
| `0x70000736c8` | guarded table build storing a two-word entry at `+0x1d8` | I |
| `0x7000074280` | constructs an empty container then calls `f_7000074460` | I |
| `0x7000074440` | vector length_error throw, 13 lines with trap=3 and no tail; called from `0x7000074280` and `0x70000`... | C |
| `0x7000074460` | allocates and initialises a bucket with constant `0x38e3` | I |
| `0x7000074644` | copies a strlen-sized C string into new storage | I |
| `0x70000747a0` | vector length_error throw tailing into `f_70000747b4`; used by the two nearby routines `0x7000074460`... | C |
| `0x70000747b4` | vector length_error throw for the same container offset; 12 lines, no tail, trap=2 | C |
| `0x70000747d0` | frees a chain of nodes starting at `[x0]` | I |
| `0x70000748b0` | rebuilds a vector from element count, `f_7000074aac` | I |
| `0x7000074aac` | recursively frees a binary node tree | I |
| `0x7000074aec` | recursively frees a binary node tree | I |
| `0x7000074b30` | large switch on a packed tag returning format ids | I |
| `0x7000074bb4` | builds a texture-format record: id at `+0x8`, then copies the format name after stripping the... | C |
| `0x7000074c60` | one-time table build mapping every eTextureFormat name (`BC1_UNORM_NO_ALPHA`, `R8G8B8A8_UNORM`, .... | C |
| `0x7000079570` | maps a texture-format id in 1..`0x62` to a block-size/channel code through a `0x61`-entry jump table,... | I |
| `0x7000079680` | adds 0xc after a descriptor lookup via `f_7000074c60` | I |
| `0x70000796a0` | multiplies fields `+0x1c` and `+0x24` into a byte size | I |
| `0x70000796d0` | divides an 8-byte-aligned field at `+0x28` into a count | I |
| `0x7000079720` | switch over command byte 5..`0x51` via `0x722` jump table | I |
| `0x7000079760` | tests format values: (`x0`&~7)==`0x30` or `x0-0x55`<=`0x1c` | I |
| `0x7000079770` | predicate on a texture-format id: returns 1 when `x0` is between `0x55` and `0x71` inclusive, else 0 | I |
| `0x7000079780` | checks `x0-0x55` <= 0xe then calls `f_7000079720` | I |
| `0x7000079790` | per-format size helper: calls `f_7000079720`, then picks between two masks of `x0` depending on wheth... | I |
| `0x70000797f0` | indexes a `0x1cc`-stride table at `+0x640` by lane | I |
| `0x7000079810` | tests format id `x0` against 2, `0x13`, `0x28`, `0x2b` | I |
| `0x7000079880` | large compressed-block decoder expanding blocks into the output image | I |
| `0x700007cec0` | argument-shuffling thunk: reloads four stack arguments (`sp+0x10` up to `sp+0x28`) and tail-calls f_7... | I |
| `0x700007cf00` | 6,502-line block-decompression kernel for texture data: per-format loop using the format table an... | I |

</details>
<details>
<summary><code>0x7000080000</code> to <code>0x70000bffff</code> · 1,167 functions</summary>

| Address | Role | Tag |
|---|---|---|
| `0x70000801b0` | large conversion loop with powf, allocate and memset | I |
| `0x7000087700` | stack-argument thunk: reloads the byte at `sp`+0 and the dword at `sp`+8 and tail-calls `f_70000801b0` | I |
| `0x7000087720` | second thunk of identical shape, tail-calling `f_7000087740` with the byte at `sp`+0 and the dword at... | I |
| `0x7000087740` | second large conversion loop with powf and geometry helpers | I |
| `0x700008dfc0` | decodes a texture calling `f_7000079880` then `f_7000087740` | I |
| `0x700008e1a0` | runs geometry rebuild steps then frees the object | I |
| `0x700008e66c` | empty function, 5 lines: 4-byte body, no operations (vtable `0x70021641b8` slot 0 of 7) | I |
| `0x700008e670` | deleting destructor of the class at vtable `0x70021641b8`: tail-calls operator delete on `x0`; 5 line... | I |
| `0x700008e674` | factory allocating `0x10` bytes and setting vtable at `+0x1a8` | I |
| `0x700008e6ac` | vtable slot 3: writes the iterator pair {vtable address + `0x1b8`, member `+0x8`} into the out parame... | I |
| `0x700008e6c8` | empty function, 5 lines: 4-byte body with no operations (vtable `0x70021641b8` slot 4 of 7) | I |
| `0x700008e6cc` | deleting destructor stub at vtable slot 5 of the same class: tail-calls operator delete; 5 lines,... | I |
| `0x700008e6d0` | virtual thunk at slot 6: dispatches through the function pointer at member `+0x8` with `x0` taken fro... | I |
| `0x700008e6e0` | expands two 16-bit block endpoints into RGBA at `+0x30` | I |
| `0x700008e9b0` | decodes a 3-colour block, sets flag byte at `+0x3f` | I |
| `0x700008eaa0` | decodes a 4-colour block with palette lookup | I |
| `0x700008ed60` | interpolates palette bytes and stores them at `+0xd`/`+0xf` | I |
| `0x700008efe0` | decodes two halves and packs 16 bits at `+0x1e` | I |
| `0x700008f130` | builds two 32-bit colour words storing at +0 and `+0x1c` | I |
| `0x700008f1c0` | packs two opaque RGBA words from bytes at +0..+2 | I |
| `0x700008f200` | packs two byteswapped RGBA words at +0 and +4 | I |
| `0x700008f230` | copies a 25-bit field from +0 and sets bit 7 | I |
| `0x700008f2f0` | averages two neighbour bytes into a 4-byte result | I |
| `0x700008f340` | averages bytes of two vertices into a 4-byte result | I |
| `0x700008f390` | returns 1 unless the low 16 bits of `x0` are zero | I |
| `0x700008f3a0` | looks up an 8-byte entry at `+0x68`, tails `f_7000074c60` | I |
| `0x700008f518` | guarded static table init filling texture descriptor entries | I |
| `0x7000090100` | vector length_error throw tailing into `f_7000090114`; a mesh-loading noreturn path | C |
| `0x7000090114` | recursively frees a node tree, then the root | I |
| `0x7000090164` | out_of_range throw for the container at `x0+0x4c0`; 12 lines, trap=2, single caller `0x7000097210` | C |
| `0x7000090180` | builds a hash table sized by `std::__next_prime` | I |
| `0x70000912ac` | vector length_error throw tailing into `f_70000912c0`; reached from the msdfgen paths | C |
| `0x70000912c0` | hash table allocate: checks capacity alignment, else throws | I |
| `0x7000091520` | rebuilds a hash table priming capacity with `__next_prime` | I |
| `0x700009189c` | recursively frees a hash-table node chain | I |
| `0x70000918e0` | allocates hash buckets after an alignment check | I |
| `0x7000091b40` | allocates 12-byte hash nodes and primes the bucket count | I |
| `0x7000091ee0` | vector length_error throw, 13 lines with trap=3 and no continuation; single caller `0x7000097c40` | C |
| `0x7000091f00` | computes 3.0*x plus 0.86 with an fma | I |
| `0x7000091f80` | generates grass tile geometry: allocates and fills triangles | I |
| `0x7000092da0` | rebuilds an 8-byte element vector from its count | I |
| `0x7000092ec8` | vector length_error throw used three times by the mesh code (`0x7000091f80`, `0x7000092da0`, `0x700009`... | C |
| `0x7000092ee0` | rebuilds an 8-byte element vector spanning +0 to `+0x10` | I |
| `0x70000930a0` | walks the container at `x0` element by element from L_70000930d0, calling six helpers from `f_700009`... | I |
| `0x7000093640` | compares two float2 records and returns the ordering | I |
| `0x70000937c0` | swap step comparing and storing a float2 pair | I |
| `0x7000093920` | linear search over float2 keys stepping by 8 | I |
| `0x7000093a70` | small-array sort comparing up to 5 float2 elements | I |
| `0x7000093d60` | merge step comparing two float2 keys after `f_7000093640` | I |
| `0x7000093f90` | range check then float comparison inside the sort | I |
| `0x70000940e0` | range-guarded linear scan comparing float keys | I |
| `0x700009425c` | recursively frees a node tree, tail free | I |
| `0x700009429c` | recursively frees a node tree, tail free | I |
| `0x70000942e0` | builds an msdfgen edge and contour list | I |
| `0x7000094ac0` | indexes a 2-D block: base = 7 + `x2`*`x1` off the pointer at `x0`, then calls `f_70000748b0`; used by the... | I |
| `0x7000094e70` | shorter variant of the same 2-D block addressing (151 lines), called only from the msdfgen MSDF p... | I |
| `0x7000095080` | msdfgen shape preparation calling `f_70000942e0` and freeing temporaries | I |
| `0x700009536c` | initialises three 64-bit fields of `x0` with the msdfgen flag values: 2, the `0x200000000` bit and 0x... | I |
| `0x7000095390` | msdfgen generateMSDF with timing: prints per-step times (edge coloring, conservative raster) for... | C |
| `0x7000096300` | msdfgen distance-field pass calling the msdf helpers | I |
| `0x7000096440` | msdfgen SDF generator with timing: reports conservative raster, inside/outside fill and total SDF... | C |
| `0x7000096960` | msdf mesh repair: welds coincident vertices, reports how many were welded or removed, then fixes... | C |
| `0x7000097210` | builds an msdfgen contour structure with vectors and splines | I |
| `0x700009774c` | reads the format code from `f_7000079680`'s result and stores it at `+0x5` of the object at `x19`, then... | I |
| `0x70000977d0` | validates a texture-format descriptor: byte `+0x4` must be non-zero and byte `+0x5` must lie in 8..0x... | I |
| `0x70000979e0` | vector length_error throw tailing into `f_70000979f4`; one of the mesh helper noreturn paths | C |
| `0x70000979f4` | vector length_error throw with two callers (`0x70000942e0` and `0x70000979e0`); 12 lines, no tail | C |
| `0x7000097a10` | rebuilds a record vector with memset then `f_7000097bfc` | I |
| `0x7000097bfc` | vector length_error throw tailing into `f_7000097c10`; single caller `0x7000097a10` | C |
| `0x7000097c10` | out_of_range throw for the container at `x0+0x4c0`, tailing into `f_7000097c24`; called from the msdf... | C |
| `0x7000097c24` | vector length_error throw; 12 lines, trap=2, called from the msdfgen pass and from the throw abov... | C |
| `0x7000097c40` | rebuilds a 16-byte element vector from its count | I |
| `0x7000097d70` | copies a record array into new storage, then frees | I |
| `0x7000098088` | vector insert: memmove and memcpy into a bigger block | I |
| `0x7000098200` | tests a float at `+0x28` and returns a flag | I |
| `0x70000982dc` | vector length_error throw tailing into `f_70000982f0`; a mesh-loading noreturn path | C |
| `0x70000982f0` | vector length_error throw, 13 lines with trap=3, two callers from the mesh code at `0x7000097210` | C |
| `0x7000098310` | spawns `std::thread` workers for the BVH build | C |
| `0x70000986f0` | BVH build entry zeroing scratch then running both passes | I |
| `0x7000098790` | collects BVH soft nodes into a vector, calls `f_70000986f0` | I |
| `0x7000098980` | builds model drawable BVH data via `f_70000986f0` | I |
| `0x7000098d70` | fills node bounds arrays calling `f_700009db90` | I |
| `0x70000991ec` | initialises two 64-bit constants at +0 and +8 | I |
| `0x7000099230` | `std::__1` thread constructor: allocates the `__thread_struct`, sets the bytes at `+0x30`/`+0x31`, starts... | C |
| `0x7000099330` | BVH build splitting nodes via `f_7000099ff0` and `f_700009a370` | I |
| `0x7000099630` | `std::__1` thread teardown: locks the mutex at `x0+0x30`, sets the stop byte at `+0x48`, notifies the c... | C |
| `0x7000099750` | alternate BVH pass reading `LD32[x2]` and splitting nodes | I |
| `0x7000099b00` | spawns a `std::thread` worker running `f_7000099be0` | C |
| `0x7000099be0` | vector length_error throw, 13 lines with trap=3; called from the thread construction helpers | C |
| `0x7000099c00` | thread constructor tail: sizes the task vector from (end-begin)/8, allocates and calls pthread_cr... | C |
| `0x7000099d70` | thread entry point setting thread-local data, runs `f_7000099dd0` | C |
| `0x7000099dd0` | runs a queued callable under a mutex and condition variable | C |
| `0x7000099ff0` | packs two computed values into one 64-bit result | I |
| `0x700009a370` | large BVH node build filling arrays via `f_700009c090` | I |
| `0x700009bc90` | worker loop over the task queue at `x0`: takes the mutex, allocates per-item state, calls `f_7000099`... | I |
| `0x700009c090` | 924-line raster pass: broadcasts the 0.5f constant and runs the three helpers `f_700009d0b0`, f_700... | I |
| `0x700009cde0` | walks node references calling `f_700009d0b0` | I |
| `0x700009d0b0` | fetches a `0x20`-byte node by index and stores bounds | I |
| `0x700009d240` | iterates 4-byte records calling `f_700009d0b0` and `f_700009cde0` | I |
| `0x700009d614` | vector length_error throw tailing into `f_700009d628`, which is an empty vtable slot 0 destructor | C |
| `0x700009d628` | empty function, 5 lines: 4-byte body with no operations; vtable `0x7002164200` slot 0 of 7 | I |
| `0x700009d62c` | deleting destructor at vtable slot 1: tail-calls operator delete; 5 lines, 4 bytes | I |
| `0x700009d630` | clones an `0x80`-byte object copying fields `+0x58` and `+0x68` | I |
| `0x700009d69c` | copy constructor of the `0x80`-byte object: sets the vtable address (`+0x200`) and copies the 8-byte... | I |
| `0x700009d6ec` | empty function, 5 lines: no operations (vtable `0x7002164200` slot 4 of 7) | I |
| `0x700009d6f0` | deleting destructor at vtable slot 5: tail-calls operator delete; 5 lines, 4 bytes | I |
| `0x700009d6f4` | vtable slot 6: packs the fields at `+0x5c`, `+0x64`, `+0x6c` and the pointers at `+0x8`/`+0x18` and forward... | I |
| `0x700009d7ac` | vector length_error throw tailing into `f_700009d7c0`; part of the worker-loop noreturn path | C |
| `0x700009d7c0` | vector length_error throw with three callers (`0x700009d7ac`, `0x700009d7e0`, `0x700009d980`); 32B body... | C |
| `0x700009d7e0` | resizes a hash set using multiplier `0xb6db` | I |
| `0x700009d934` | recursively frees a hash node chain | I |
| `0x700009d980` | rebuilds hash bucket array with `0xdb6d` mix constants | I |
| `0x700009db68` | vector length_error throw tailing into `f_700009db7c`; used by the `DynamicSceneBVH` update code | C |
| `0x700009db7c` | vector length_error throw tailing into `f_700009db90`; two callers from the BVH code | C |
| `0x700009db90` | rehashes records into new storage via `f_700009dd08` | I |
| `0x700009dd08` | default-initialiser: zeroes the `0x38`-byte range at `x0` and stores the argument `x1` in the first field | I |
| `0x700009dd1c` | instance-transform check: reports an instance whose scale is non-uniform or whose transform has a... | C |
| `0x700009e134` | composes a matrix scaling rows by a uniform factor | I |
| `0x700009e200` | builds grass instance buffers calling `f_700009f520` and `f_70000a1430` | I |
| `0x700009f520` | builds an instance array calling `f_70000a0020` | I |
| `0x700009f880` | builds a second instance array calling `f_70000a0020` | I |
| `0x700009fc20` | allocates a per-instance array and calls `f_70000a5230` | I |
| `0x70000a0008` | vector length_error throw; 24B body with trap=1, three callers from the prop/flux code | C |
| `0x70000a0020` | trims the instance list by calling `f_70000a0580` | I |
| `0x70000a0564` | vector length_error throw with three callers (`0x700009f520`, `0x700009f880`, `0x70000a0020`); 12 lines... | C |
| `0x70000a0580` | scatter pass walking instances calling `f_70000a1130` | I |
| `0x70000a1114` | vector length_error throw; 12 lines, trap=2, single caller `0x70000a0020` | C |
| `0x70000a1130` | computes a `0x18`-stride index from `x0` and `x1` | I |
| `0x70000a1430` | rebuilds a 4-byte element array then `f_70000a1618` | I |
| `0x70000a1618` | vector length_error throw tailing into `f_70000a162c`; called from `0x700009e200` and `0x70000a1430` | C |
| `0x70000a162c` | vector length_error throw tailing into `f_70000a1640`; three callers including the invalid flux-han... | C |
| `0x70000a1640` | rehashes into new storage using `0xdb6d` multiplier constants | I |
| `0x70000a183c` | vector length_error throw tailing into `f_70000a1850`; single caller `0x70000a1640`; 20 bytes | C |
| `0x70000a1850` | frees the buffer at `[x0]` after detaching it | I |
| `0x70000a1868` | vector length_error throw (24B, trap=1) called from `0x70019c0fa0` and `0x70019c10b0` | C |
| `0x70000a1880` | rebuilds a container from the count at `+0x8` | I |
| `0x70000a19e0` | rebuilds a vector with a memset poison fill | I |
| `0x70000a1bd0` | computes a max over two packed float lanes | I |
| `0x70000a1c20` | copies a vector of records and releases its nodes | I |
| `0x70000a2060` | looks up records with memcmp then copies them | I |
| `0x70000a2400` | hash-map lookup growing via `f_7000090180` and comparing keys | I |
| `0x70000a25b0` | builds boundary edge loops over a mesh: walks each vertex's edges and warns when an edge is missi... | C |
| `0x70000a3b00` | mesh cleanup: detects and removes duplicate triangles, then rebuilds the boundary loops through f... | C |
| `0x70000a5230` | fills instance data with 1.0f defaults in a loop | I |
| `0x70000a557c` | tail-forwards the handle at `[x0]` to `f_70012bcca0` | I |
| `0x70000a5590` | releases a handle via `f_70012bcca0` then frees it | I |
| `0x70000a5678` | fetches the `0x28`-byte record behind the handle at `+0x128` | I |
| `0x70000a56d8` | selects field-drawing submeshes by name: `phchalklines`, `phdepthonly`, `phmounddepthonly`,... | C |
| `0x70000a5fb0` | constructs a service holder and releases nodes | I |
| `0x70000a6114` | recursively frees a node tree, tail free | I |
| `0x70000a6160` | destroys a container walking the list at `+0x10` | I |
| `0x70000a6460` | allocates a `0x40`-byte node and copies its payload | I |
| `0x70000a6570` | copies a node list into new storage then frees | I |
| `0x70000a6754` | hash lookup by key calling `f_70000a6870` | I |
| `0x70000a6870` | compares keys at `+0x8` with memcmp in a long loop | I |
| `0x70000a6c80` | compares a key with memcmp then allocates a match | I |
| `0x70000a6df8` | computes the min and max bounds of two float boxes | I |
| `0x70000a6e50` | transforms a point by a box, storing one float | I |
| `0x70000a6fa0` | forwards to six game helpers including `f_7000d1cd98` | I |
| `0x70000a7160` | tail-call thunk to `f_70002e2348` that forwards the incoming registers; used from `0x70002f8e9c` | I |
| `0x70000a7170` | fetches the object at `+0x660` and calls `f_70000c3780` | I |
| `0x70000a7260` | tests mode field `+0x18c` == 1 then fetches data | I |
| `0x70000a7360` | global predicate with 403 callers: returns 1 when the object at global`+0xa98` is loaded and its +0... | I |
| `0x70000a7390` | returns field `+0x8` of the mode-1 state object | I |
| `0x70000a73d0` | fetches the object at `+0x18` then calls `f_70001b080c` | I |
| `0x70000a7430` | returns 1 when the state mode at `+0x18c` equals 2 | I |
| `0x70000a7460` | compares two game values from the accessor for inequality | I |
| `0x70000a74f0` | mode-1 guard then compares `f_70008dc780` result for equality | I |
| `0x70000a75a0` | returns 1 when mode is 1 and sub-value equals 3 | I |
| `0x70000a75e0` | returns 1 when mode is 1 and sub-value equals 4 | I |
| `0x70000a7620` | returns 1 when mode is 1 and sub-value equals 4 | I |
| `0x70000a7660` | tests a value for 0xc through `f_70008c9788` and returns 1 | I |
| `0x70000a76b0` | mode-1 guard then calls `f_7000a58c24` and `f_7000a57d6c` | I |
| `0x70000a7720` | returns a bit of the mode-1 state field | I |
| `0x70000a7770` | forwards field `+0x8` of the mode-1 state | I |
| `0x70000a77b0` | forwards field `+0x8` of the mode-1 state | I |
| `0x70000a77f0` | mode-1 state accessor calling `f_7000a59174` with extra args | I |
| `0x70000a7870` | mode-1 guard then compares a result against zero | I |
| `0x70000a78f0` | mode-1 guard then tests a state field | I |
| `0x70000a7990` | mode-1 guard then tests a state field | I |
| `0x70000a7a30` | mode-1 guard then compares a state field for equality | I |
| `0x70000a7ad0` | mode-1 guard then compares a state field for equality | I |
| `0x70000a7b70` | mode-2 guard then chat view calls `f_7000473cb4` | I |
| `0x70000a7c90` | mode-1 guard then deactivates the chat window | I |
| `0x70000a7d10` | checks state at `+0xc00` equals 3 then updates chat | I |
| `0x70000a7da0` | looks up attribute `0xcc` of the `+0x680` record, returns 0 | I |
| `0x70000a7e30` | checks `f_7000d1cd78` result and its `+0x8` field, returns 0 | I |
| `0x70000a7e80` | if manager `+0x18c` is 1, tails `f_7000a59174` with `+0x8` | I |
| `0x70000a7ec0` | returns whether global option 0 equals 4 | I |
| `0x70000a7ee0` | returns whether global option 0 equals 0 | I |
| `0x70000a7f00` | returns whether global option 0 equals 1 | I |
| `0x70000a7f20` | returns whether global option 0 equals 7 | I |
| `0x70000a7f40` | returns whether global option 0 equals 3 | I |
| `0x70000a7f60` | returns whether global option `0x13` equals 0 | I |
| `0x70000a7f80` | returns whether global option 0 equals 6 | I |
| `0x70000a7fa0` | returns 0 constant; empty virtual stub | I |
| `0x70000a7fb0` | returns whether global option `0x13` equals 6 | I |
| `0x70000a7fd0` | tail-calls `f_7001824b74` with the constant id 9, a service/mode query by number | I |
| `0x70000a7fe0` | manager `+0x18c` guard then masked value test, returns bool | I |
| `0x70000a8030` | manager `+0x18c` guard then inner field differs from 1 | I |
| `0x70000a8090` | manager `+0x18c` guard then inner field equals 1 | I |
| `0x70000a80f0` | reads the `+0x688` object and calls its vtable `+0xf8` method | I |
| `0x70000a8190` | returns whether global option 0 equals 8 | I |
| `0x70000a81b0` | virtual dispatch through vtable `+0xf8` of the `+0x688` object | I |
| `0x70000a8210` | tail-call thunk to `f_7000a700b8` with the incoming arguments; four callers | I |
| `0x70000a8220` | tail-call thunk to `f_7000a7007c` with the incoming arguments; 42 callers across the game code | I |
| `0x70000a8230` | chooses `f_7000a70024` or `f_7000a7007c` on a sentinel test | I |
| `0x70000a8240` | tests state ids `0x2baa` to `0x2baf` via `f_70000a70024` | I |
| `0x70000a82a0` | guards on `f_7000a7007c` then tails `f_70008e18f8` | I |
| `0x70000a82d0` | returns 0 constant | I |
| `0x70000a82e0` | returns 0 constant | I |
| `0x70000a82f0` | returns whether global option `0x15` is nonzero | I |
| `0x70000a8310` | reads option `0x15` byte and the `+0x6a0` member | I |
| `0x70000a8390` | reads option `0x15` and `+0x6a0` member, then branches | I |
| `0x70000a8410` | walks `f_7000d1cd78` `+0x18` then `+0x10`, returns 0 | I |
| `0x70000a8470` | walks the `f_7000d1cd78` `+0x18`/`+0x10` chain, returns 1 | I |
| `0x70000a8570` | computes a state code (0xa) from several engine queries | I |
| `0x70000a86a0` | returns true when option 0 is 8 and `0x18` matches | I |
| `0x70000a86e0` | returns float 0.5 or 0 after several sub-queries | I |
| `0x70000a8770` | manager guard then value from the `f_70000a8570` chain | I |
| `0x70000a8850` | returns 5 after reading the `+0x18`/`+0x10` object | I |
| `0x70000a88e0` | compares `f_70000a8570` result with its argument and 0xa | I |
| `0x70000a8930` | calls `f_70000a8570` then `f_70001e3ddc`, returns a vector | I |
| `0x70000a8980` | walks `+0x18`/`+0x10` chain and returns a vector pair | I |
| `0x70000a8a60` | returns 0.5 unless `f_7000d1cd78`'s `+0x18` object exists | I |
| `0x70000a8ae0` | reads `+0x120`, calls `f_700181c83c` on `+0x998`, tests `+0xc` | I |
| `0x70000a8b30` | returns the `+0xfd0` member when non-null, else 0 | I |
| `0x70000a8b90` | returns the `+0xfd0` member when non-null, else 0 | I |
| `0x70000a8bf0` | returns the `+0xfd0` member when non-null, else 0 | I |
| `0x70000a8c50` | returns 0 unconditionally: a 9-line constant stub with 46 callers | I |
| `0x70000a8c60` | returns the `+0xfd0` member when non-null, else 0 | I |
| `0x70000a8cc0` | returns the `+0xfd0` member when non-null, else 0 | I |
| `0x70000a8d20` | returns the `+0xfd0` member when non-null, else 0 | I |
| `0x70000a8d80` | range-tests option 1 minus `0x23` against `0x59` | I |
| `0x70000a8dd0` | returns whether global option 0 equals 2 | I |
| `0x70000a8df0` | range-tests option 1 minus `0x83` against 3 | I |
| `0x70000a8e40` | range-tests option 1 minus `0x7d` against 3 | I |
| `0x70000a8e90` | when option `0x13` is 4, runs further attribute checks | I |
| `0x70000a8ef0` | returns whether global option `0x13` equals 4 | I |
| `0x70000a8f20` | range-tests option 1 minus `0x87` against `0x12` | I |
| `0x70000a8f70` | branches on options 1 and 2 then 115 further ops | I |
| `0x70000a8fe0` | weighted random pick over an array of weights, asserting when the weights sum to zero | C |
| `0x70000a9180` | float routine: subtract and fused multiply-add, returns vector | I |
| `0x70000a91c0` | float helper on packed vectors: multiplies and fma's the input floats, compares against the `0x3c2`... | I |
| `0x70000a9360` | gathers `+0x818` state then tails `f_70000a94e0` | I |
| `0x70000a9420` | reads the `+0x6b8` member then tails `f_70000a94e0` | I |
| `0x70000a94e0` | large builder calling `f_70013f1090` and `f_70013f1050` with option reads | I |
| `0x70000a98f0` | loads `+0x818` pointer then tails `f_70000a99e0` | I |
| `0x70000a99e0` | large builder storing float `0x3ec70000`, calls `f_70013f1090` | I |
| `0x70000a9dc0` | reads `+0x818`, calls `f_70000c4290` then `f_70000a94e0` | I |
| `0x70000a9ee0` | forwards `x2`/`x3` arguments to `f_70000a94e0` with flag 1 | I |
| `0x70000a9f50` | flag test then calls several `f_70006e`* helpers | I |
| `0x70000aa160` | reads option 0 then calls `f_70001db950` and `f_70001f53dc` | I |
| `0x70000aa260` | returns whether option 0 is 8 or 3 | I |
| `0x70000aa290` | manager `+0x18c` guard then tails `f_70000b1e64` with member | I |
| `0x70000aa2d0` | unreachable trap stub: 8 lines, 16 bytes, every site is a trap (trap=3), no real operations | I |
| `0x70000aa2e0` | calls `f_7001824c18`(0xf,2) then releases the cxa guard | C |
| `0x70000aa3e0` | clears one byte at `+0xf08` of `x0`: a single-store reset | I |
| `0x70000aa3f0` | lazy one-time initialisation: reads the globals at `+0xc80`/`+0xc88` and runs the two setup calls onc... | I |
| `0x70000aa500` | tests `f_70000aa3f0` byte then forwards to `f_70000aa540` | I |
| `0x70000aa530` | returns 0 constant | I |
| `0x70000aa540` | reads options `0x3f` and `0x13`, compares with less-or-equal | I |
| `0x70000aa5f0` | reads `+0x128` member and calls `f_7000d1b870`/`f_7000a6d050` | I |
| `0x70000aa6c0` | queries id `0x48` through `f_7001824b74` and returns 1 when the answer is greater than zero; 146 callers | I |
| `0x70000aa6e0` | compares attribute `0x8d` with 2, returns 0 or 8 | I |
| `0x70000aa760` | returns whether attribute `0x8d` of the `+0x680` record is 2 | I |
| `0x70000aa790` | returns whether attribute `0x8d` of the `+0x680` record is 2 | I |
| `0x70000aa7c0` | returns whether attribute `0x8d` of the `+0x680` record is zero | I |
| `0x70000aa7f0` | returns whether attribute `0x8d` of the `+0x680` record is 1 | I |
| `0x70000aa820` | compares the `f_70000a8770` result with 1 then 2 | I |
| `0x70000aa860` | returns whether the `f_70000a8770` result equals 3 | I |
| `0x70000aa880` | manager `+0x18c` guard then compares `f_70000a8770` result | I |
| `0x70000aa8d0` | returns whether global option 4 equals 3 | I |
| `0x70000aa8f0` | returns bit 0 of `+0xa8` gated by the `+0x125` byte | I |
| `0x70000aa920` | reads `f_7000d1cd78`'s `+0x125` flag then bit 0 of `+0xa8` | I |
| `0x70000aa960` | reads bit 0 of `+0xa8` behind the `+0x20` object | I |
| `0x70000aa990` | `f_7000d1cd98` variant reading `+0x125` then bit 0 of `+0xa8` | I |
| `0x70000aa9d0` | reads `+0x128`, looks up `f_7000d1e7d0`, checks `+0x125` | I |
| `0x70000aaa20` | checks the `+0xea0+0x28` flag then calls `f_70017a0bf0` | I |
| `0x70000aaae0` | returns inverted bit 0 of the global `+0xa8` flags | I |
| `0x70000aab00` | tests global `+0xa8` for nonzero and against `x0` | I |
| `0x70000aab20` | returns whether global option `0x13` equals 3 | I |
| `0x70000aab50` | checks option `0x13` is 4, then compares option 8 | I |
| `0x70000aabb0` | returns whether global option 8 is 0 | I |
| `0x70000aabd0` | returns whether global option `0x61` reaches `0x6a4` | I |
| `0x70000aabf0` | lazy init via `__cxa_guard_acquire` then dispatches vtable `+0x160` | C |
| `0x70000aad00` | returns 0 constant | I |
| `0x70000aad10` | returns 0 constant | I |
| `0x70000aad20` | returns 0 constant | I |
| `0x70000aad30` | returns 1 constant | I |
| `0x70000aad40` | tests attribute `0x25` of the `+0x18`/`+0x10` object for zero | I |
| `0x70000aad70` | returns whether attribute 0xc of the `+0x680` record is zero | I |
| `0x70000aada0` | reads attribute `0x2d` then evaluates `f_70002e2348`/`f_700028e790` | I |
| `0x70000aaea0` | when option 0 equals 3, calls `f_70000aada0` and `f_70018688e4` | I |
| `0x70000ab000` | tests the `f_700024c084` result against 4, 6, 2, 8 | I |
| `0x70000ab030` | returns 0 constant | I |
| `0x70000ab040` | returns 1 constant | I |
| `0x70000ab050` | tests the `+0x998` field of the `+0x18`/`+0x10` object | I |
| `0x70000ab0a0` | returns 0 constant | I |
| `0x70000ab0b0` | passes `+0x6f8` member and a stack int to `f_70017afb70` | I |
| `0x70000ab150` | passes `+0x6f8` to `f_70017afb70`, then reads an option | I |
| `0x70000ab210` | passes the `+0x6f8` member and a stack int to `f_70017afb70` | I |
| `0x70000ab2b0` | checks the `+0x750` handle via `f_70017a0d80` then 117 ops | I |
| `0x70000ab4f0` | returns float constant 1.0 | I |
| `0x70000ab500` | reads two ints at `+0x5b0` and calls `f_70002310a4` | I |
| `0x70000ab6c0` | reads two floats at `+0x14` and calls `f_7001687d50` | I |
| `0x70000ab760` | builds a float from `x0`&1 with -1/3 constants | I |
| `0x70000ab7f0` | tests `f_70000bb414`(`0x2d`) then tails `f_70000ab920`/aba40 | I |
| `0x70000ab8e0` | virtual dispatch through the global object at `+0x728`: calls its vtable slot `+0x70`, then picks one... | I |
| `0x70000ab920` | reads index at `+0x8` and tests 1<<index against `0x1ffff` | I |
| `0x70000aba40` | tests index at `+0x8` in range 0xd..`0x16`, calls `f_7001671d94` | I |
| `0x70000abb0c` | returns float from table `+0x178` by index, 0.25 above 8 | I |
| `0x70000abb2c` | zeroes `0x38` bytes of `x0` then fills it; writes `+0x3a` | I |
| `0x70000abf10` | stores the argument at `+0xc` and a range flag at `+0x39` | I |
| `0x70000abf2c` | constructs the `+0xa61c` sub-object then tails `f_70005e6830` | I |
| `0x70000ac130` | large top-level routine looping `f_7000d9ae9c` and `f_70001559e8` | I |
| `0x70000acd58` | looks up records `0x39` and `0x49`, then frees `+0x97d8` | I |
| `0x70000aced0` | allocates a `0xc190`-byte object, constructs members, tails `f_7000d820d0` | C |
| `0x70000acf4c` | constructs members at `+0xc140` and `+0x97e8`, tails `f_7000d820d0` | I |
| `0x70000acfac` | frees the `+0xf18` member then runs the long destructor | C |
| `0x70000acfe8` | fielder AI decision: chooses `SUPPORT`, `PUPPET`, `CUTOFF` or `COVER` for a ball in play and logs... | C |
| `0x70000ae8b0` | menu action handler: emits the `ACT_OpponentsBullpen` entry plus the `ACT_Slot1Out` and... | C |
| `0x70000af180` | reads `+0x678` pointer and calls `f_70000b2000`/`f_70000b3d20` | I |
| `0x70000af320` | reads `+0x678` then evaluates `f_7000a57f40` and `f_7000a58368` | I |
| `0x70000af560` | large routine ending in tail `f_700144b7fc` | I |
| `0x70000afa94` | guard on byte `+0x1b` of `x2`: when set it runs the six-call path and tails into `f_700144b7fc`, otherw... | I |
| `0x70000afc90` | on the `x2` flag calls `f_70000a7360`/`f_70000a7720`, returns bool | I |
| `0x70000afda0` | memsets a `0x96cc`-byte region then fills it via `f_7000262b68` | C |
| `0x70000b0d40` | memsets the `+0x26c4` region and clears `+0xc0` | C |
| `0x70000b0fd0` | zeroes vectors then calls `f_700034a078` and `f_7000155218` | I |
| `0x70000b1190` | checks the counter at `+0x97d0` then tails `f_70002449ec` | I |
| `0x70000b1200` | resets a large state object: clears `+0x10`, `+0x1e` and the block at `+0x97e8`, then tail-calls f_7000... | I |
| `0x70000b1350` | large update calling `f_700135c7e4`/`f_700135c2b0` and `f_70000c1230` | I |
| `0x70000b1dc4` | allocates a `0x264`-byte array at `+0x97d8` and constructs it | C |
| `0x70000b1e50` | frees the pointer stored at `+0x97d8` | C |
| `0x70000b1e64` | indexes the `+0x97d8` array with a `0x44`-byte stride | I |
| `0x70000b1edc` | returns the address of element `x1` in the `0x44`-byte-stride array whose base pointer sits at `+0x97d8` | I |
| `0x70000b1ef0` | calls `f_70005e8834` with id `0x3a` then `f_70005e6b40` | I |
| `0x70000b1f40` | maps argument `x1` into the `0x16`..`0x1f` and 9 ranges | I |
| `0x70000b1f60` | tests `f_700143bf44` with ids `0xc364` and `0xc377` | I |
| `0x70000b1fa0` | zeroes the `+0x268` field then dispatches `f_7001350530` | I |
| `0x70000b2000` | branches on `+0x8` being 4 or 2, calls `f_70000b3d20` | I |
| `0x70000b2120` | branches on field `+0x8` (4 or 2) then calls `f_70000b3d20` | I |
| `0x70000b2220` | iterates the `+0x678` list calling `f_700025c004`/`f_700025ff30` | I |
| `0x70000b23f4` | large routine calling `f_70016703f0`, `f_7001664f40` and `f_7001667c80` | I |
| `0x70000b2a10` | memsets then walks `f_70000b2000` results, tails `f_7000d4bcc8` | C |
| `0x70000b3154` | baserunner AI decision: chooses whether the runner advances and handles the runner-touched-base n... | C |
| `0x70000b3be8` | calls `f_70005e8834` and `f_70005e6b40` with id `0x63` | I |
| `0x70000b3c60` | looks up the `+0x6a8` object, calls `f_700033954c` on `+0x32a0` | I |
| `0x70000b3cb0` | returns `f_700033954c`'s `+0xd0` member from the `+0x6a8` object | I |
| `0x70000b3d20` | reads the size fields at `+0xc` and clamps an index to 7 | I |
| `0x70000b3f20` | returns this`+0xc29` pointer | I |
| `0x70000b3f30` | returns this`+0xc29` pointer | I |
| `0x70000b3f40` | returns this`+0xc29` pointer | I |
| `0x70000b3f50` | returns this`+0xc29` pointer | I |
| `0x70000b3f60` | returns this`+0xc29` pointer | I |
| `0x70000b3f70` | returns this`+0xc29` pointer | I |
| `0x70000b3f80` | returns this`+0xc29` pointer | I |
| `0x70000b3f90` | returns this`+0xc29` pointer | I |
| `0x70000b3fa0` | returns this`+0xc29` pointer | I |
| `0x70000b3fb0` | returns whether the low byte of `x0` is in 1..6 | I |
| `0x70000b3fd0` | returns whether the low byte of `x0` is below 5 | I |
| `0x70000b3fe0` | bit-tests mask `0x252` for byte values from 0xa | I |
| `0x70000b4000` | bit-tests mask `0x928` for byte values from 0xc | I |
| `0x70000b4020` | bit-tests mask `0x170` for byte values from 9 | I |
| `0x70000b4040` | bit-tests mask `0xe0000` for byte values from `0x14` | I |
| `0x70000b4060` | returns whether `x0` is in the 0xe..`0x15` range | I |
| `0x70000b4070` | returns the inverted flag when `f_70000a7fa0` is false | I |
| `0x70000b40b0` | short-circuits to 1 on `f_70000a7fa0`, else compares a byte | I |
| `0x70000b4120` | compares `x0`'s low byte with the byte behind `+0x7d0` | I |
| `0x70000b4190` | when `x0` is negative, checks the `+0x728` object's `+0x1730` | I |
| `0x70000b4200` | combines `f_70000a7fa0` and `f_70000a7360` into a bool | I |
| `0x70000b4260` | combines `f_70000a7fa0` and `f_70000a7360`, then compares a field | I |
| `0x70000b42d0` | combines `f_70000a7fa0` and `f_70000a7360`, then compares a field | I |
| `0x70000b4340` | combines `f_70000a7fa0` and `f_70000a7360`, then compares a field | I |
| `0x70000b43b0` | reads `+0x128` from `f_7000d1cd98` then compares the lookups | I |
| `0x70000b4430` | checks `f_70000a7fa0` then compares `f_70000a8190`'s result | I |
| `0x70000b44b0` | guards on `f_70000a7fa0` and a bit-7 flag, returns 0 | I |
| `0x70000b4540` | tests `f_70000a7fa0` then a record attribute | I |
| `0x70000b4590` | returns 0 constant | I |
| `0x70000b45a0` | returns whether attribute `0x1d` is zero | I |
| `0x70000b45c0` | loops `f_70000b6b84` while true, ends tailing `f_70000a7fa0` | I |
| `0x70000b4650` | tail-call thunk to `f_70000a7fa0` with the incoming arguments; six callers | I |
| `0x70000b4660` | loops `f_70000b6b84` then tests attribute `0x71` | I |
| `0x70000b4720` | loops `f_70000b6b84` then tests attribute `0x71` | I |
| `0x70000b47a0` | guards on `f_70000a7fa0` and bit-7 with a `f_70000b6b84` loop | I |
| `0x70000b4870` | when `x0` is 5, tests `f_70000a77f0` and an attribute | I |
| `0x70000b48e0` | when `x0` is 5, tests `f_70000a77f0` and an attribute | I |
| `0x70000b4950` | returns 0 unless `f_70000a7fa0` and the bit-7 flag hold | I |
| `0x70000b49e0` | ORs `f_70000a8df0`/`f_70000a8f20`, then reads option `0x4e` | I |
| `0x70000b4a30` | returns whether attribute `0x32` of the `+0x680` record is 1 | I |
| `0x70000b4a60` | combines `f_70000a86a0`/`f_70000a8ef0` tests, returns a low byte | I |
| `0x70000b4ad4` | loads the vtable pointer and forwards to `f_70000b4b4c` with `x2` | I |
| `0x70000b4b4c` | calls through vtable `+0x10` then runs 306 further ops | I |
| `0x70000b4fb0` | loads the vtable and forwards `x2` to `f_70000b4b4c` | I |
| `0x70000b5020` | loads the vtable and forwards `x2` to `f_70000b4b4c` | I |
| `0x70000b5090` | loads the vtable and forwards `x2` to `f_70000b4b4c` | I |
| `0x70000b5100` | loads the vtable and forwards `x2` to `f_70000b4b4c` | I |
| `0x70000b5170` | zeroes a vector then forwards `x2` to `f_70000b4b4c` | I |
| `0x70000b51fc` | loads the vtable and forwards `x2` to `f_70000b4b4c` | I |
| `0x70000b5274` | loads the vtable and forwards `x2` to `f_70000b4b4c` | I |
| `0x70000b52e4` | loads the vtable and forwards `x3` to `f_70000b4b4c` | I |
| `0x70000b535c` | loads the vtable and forwards `x2` and `x3` to `f_70000b4b4c` | I |
| `0x70000b53d4` | forwards to vtable slot `0x1d8` when +0's slot-0 check passes | I |
| `0x70000b5444` | forwards to vtable slot `0x1e0` when +0's slot-0 check passes | I |
| `0x70000b54b4` | forwards to vtable slot `0x60` when +0's slot-0 check passes | I |
| `0x70000b552c` | forwards to vtable slot `0x68` when +0's slot-0 check passes | I |
| `0x70000b5588` | forwards to vtable slot `0x70` when +0's slot-0 check passes | I |
| `0x70000b5600` | forwards to vtable slot `0x110` when +0's slot-0 check passes | I |
| `0x70000b5678` | forwards to vtable slot `0x118` when +0's slot-0 check passes | I |
| `0x70000b56d0` | forwards to vtable slot `0x248` when +0's slot-0 check passes | I |
| `0x70000b572c` | forwards to vtable slot `0x250` when +0's slot-0 check passes | I |
| `0x70000b579c` | forwards to vtable slot `0x2e8` when +0's slot-0 check passes | I |
| `0x70000b57f8` | forwards to vtable slot `0x2f0` when +0's slot-0 check passes | I |
| `0x70000b5854` | forwards to vtable slot `0x2f8` when +0's slot-0 check passes | I |
| `0x70000b58b0` | forwards to vtable slot `0x300` when +0's slot-0 check passes | I |
| `0x70000b590c` | forwards to vtable slot `0x308` when +0's slot-0 check passes | I |
| `0x70000b5964` | forwards to vtable slot `0x310` when +0's slot-0 check passes | I |
| `0x70000b59bc` | forwards to vtable slot `0x318` when +0's slot-0 check passes | I |
| `0x70000b5a14` | forwards to vtable slot `0x30` when +0's slot-0 check passes | I |
| `0x70000b5a84` | forwards to vtable slot `0x3a8` when +0's slot-0 check passes | I |
| `0x70000b5b0c` | forwards to vtable slot `0x3b0` when +0's slot-0 check passes | I |
| `0x70000b5b78` | forwards to vtable slot `0x128` when +0's slot-0 check passes | I |
| `0x70000b5bd8` | forwards to vtable slot `0x130` when +0's slot-0 check passes | I |
| `0x70000b5c38` | forwards to vtable slot `0x160` when +0's slot-0 check passes | I |
| `0x70000b5c98` | forwards to vtable slot `0xa8` when +0's slot-0 check passes | I |
| `0x70000b5cf8` | forwards to vtable slot `0xb0` when +0's slot-0 check passes | I |
| `0x70000b5d58` | forwards to vtable slot `0xb8` when +0's slot-0 check passes | I |
| `0x70000b5db8` | forwards to vtable slot `0x168` when +0's slot-0 check passes | I |
| `0x70000b5e18` | forwards to vtable slot `0x170` when +0's slot-0 check passes | I |
| `0x70000b5e78` | forwards to vtable slot `0x10` when +0's slot-0 check passes | I |
| `0x70000b5ed8` | forwards to vtable slot `0x20` when +0's slot-0 check passes | I |
| `0x70000b5f38` | forwards to vtable slot `0x320` when +0's slot-0 check passes | I |
| `0x70000b5f90` | forwards to vtable slot `0x2a8` when +0's slot-0 check passes | I |
| `0x70000b5fe8` | forwards to vtable slot `0x2b0` when +0's slot-0 check passes | I |
| `0x70000b6040` | forwards to vtable slot `0x2b8` when +0's slot-0 check passes | I |
| `0x70000b6098` | forwards to vtable slot `0x1e8` when +0's slot-0 check passes | I |
| `0x70000b60f0` | forwards to vtable slot `0x80` when +0's slot-0 check passes | I |
| `0x70000b616c` | forwards to vtable slot `0x78` when +0's slot-0 check passes | I |
| `0x70000b61e8` | forwards to vtable slot `0xc0` when +0's slot-0 check passes | I |
| `0x70000b6264` | forwards to vtable slot `0xc8` when +0's slot-0 check passes | I |
| `0x70000b62bc` | forwards to vtable slot `0x138` when +0's slot-0 check passes | I |
| `0x70000b6338` | forwards to vtable slot `0x140` when +0's slot-0 check passes | I |
| `0x70000b6398` | forwards to vtable slot `0x148` when +0's slot-0 check passes | I |
| `0x70000b63f8` | forwards to vtable slot `0x150` when +0's slot-0 check passes | I |
| `0x70000b6458` | forwards to vtable slot `0x158` when +0's slot-0 check passes | I |
| `0x70000b64d4` | forwards to vtable slot `0x338` when +0's slot-0 check passes | I |
| `0x70000b6550` | forwards to vtable slot `0x330` when +0's slot-0 check passes | I |
| `0x70000b65cc` | forwards to vtable slot `0x178` when +0's slot-0 check passes | I |
| `0x70000b662c` | forwards to vtable slot `0x180` when +0's slot-0 check passes | I |
| `0x70000b66a0` | forwards to vtable slot `0x188` when +0's slot-0 check passes | I |
| `0x70000b6700` | forwards to vtable slot `0x190` when +0's slot-0 check passes | I |
| `0x70000b6758` | forwards to vtable slot `0x198` when +0's slot-0 check passes | I |
| `0x70000b67b0` | forwards to vtable slot `0x1a0` when +0's slot-0 check passes | I |
| `0x70000b6808` | forwards to vtable slot `0x1a8` when +0's slot-0 check passes | I |
| `0x70000b6860` | forwards to vtable slot `0x1b0` when +0's slot-0 check passes | I |
| `0x70000b68b8` | forwards to vtable slot `0x1b8` when +0's slot-0 check passes | I |
| `0x70000b6910` | forwards to vtable slot `0x38` when +0's slot-0 check passes | I |
| `0x70000b6984` | forwards to vtable slot `0x40` when +0's slot-0 check passes | I |
| `0x70000b69e4` | forwards to vtable slot `0x48` when +0's slot-0 check passes | I |
| `0x70000b6a44` | forwards to vtable slot `0x328` when +0's slot-0 check passes | I |
| `0x70000b6a9c` | forwards to vtable slot `0xd0` when +0's slot-0 check passes | I |
| `0x70000b6b10` | forwards to vtable slot `0xd8` when +0's slot-0 check passes | I |
| `0x70000b6b84` | forwards to vtable slot `0xe0` when +0's slot-0 check passes | I |
| `0x70000b6bdc` | forwards to vtable slot `0xe8` when +0's slot-0 check passes | I |
| `0x70000b6c34` | forwards to vtable slot `0xf0` when +0's slot-0 check passes | I |
| `0x70000b6c8c` | forwards to vtable slot `0xf8` when +0's slot-0 check passes | I |
| `0x70000b6ce4` | forwards to vtable slot `0x100` when +0's slot-0 check passes | I |
| `0x70000b6d44` | forwards to vtable slot `0x88` when +0's slot-0 check passes | I |
| `0x70000b6da4` | forwards to vtable slot `0x358` when +0's slot-0 check passes | I |
| `0x70000b6e04` | forwards to vtable slot `0x360` when +0's slot-0 check passes | I |
| `0x70000b6e5c` | forwards to vtable slot `0x368` when +0's slot-0 check passes | I |
| `0x70000b6eb4` | forwards to vtable slot `0x370` when +0's slot-0 check passes | I |
| `0x70000b6f0c` | forwards to vtable slot `0x290` when +0's slot-0 check passes | I |
| `0x70000b6f64` | forwards to vtable slot `0x298` when +0's slot-0 check passes | I |
| `0x70000b6fbc` | forwards to vtable slot `0x2a0` when +0's slot-0 check passes | I |
| `0x70000b7014` | forwards to vtable slot `0x270` when +0's slot-0 check passes | I |
| `0x70000b706c` | forwards to vtable slot `0x278` when +0's slot-0 check passes | I |
| `0x70000b70c4` | forwards to vtable slot `0x280` when +0's slot-0 check passes | I |
| `0x70000b711c` | forwards to vtable slot `0x288` when +0's slot-0 check passes | I |
| `0x70000b7174` | forwards to vtable slot `0x260` when +0's slot-0 check passes | I |
| `0x70000b71cc` | forwards to vtable slot `0x268` when +0's slot-0 check passes | I |
| `0x70000b7224` | forwards to vtable slot `0x120` when +0's slot-0 check passes | I |
| `0x70000b727c` | forwards to vtable slot `0x1f0` when +0's slot-0 check passes | I |
| `0x70000b72d4` | forwards to vtable slot `0x1f8` when +0's slot-0 check passes | I |
| `0x70000b732c` | forwards to vtable slot `0x200` when +0's slot-0 check passes | I |
| `0x70000b738c` | forwards to vtable slot `0x208` when +0's slot-0 check passes | I |
| `0x70000b73e4` | forwards to vtable slot `0x210` when +0's slot-0 check passes | I |
| `0x70000b7444` | forwards to vtable slot `0x218` when +0's slot-0 check passes | I |
| `0x70000b74a4` | forwards to vtable slot `0x220` when +0's slot-0 check passes | I |
| `0x70000b7504` | forwards to vtable slot `0x228` when +0's slot-0 check passes | I |
| `0x70000b7564` | forwards to vtable slot `0x230` when +0's slot-0 check passes | I |
| `0x70000b75c4` | forwards to vtable slot `0x238` when +0's slot-0 check passes | I |
| `0x70000b7638` | forwards to vtable slot `0x240` when +0's slot-0 check passes | I |
| `0x70000b7698` | forwards to vtable slot `0x350` when +0's slot-0 check passes | I |
| `0x70000b770c` | forwards to vtable slot `0x2c0` when +0's slot-0 check passes | I |
| `0x70000b7764` | forwards to vtable slot `0x2c8` when +0's slot-0 check passes | I |
| `0x70000b77bc` | forwards to vtable slot `0x2d0` when +0's slot-0 check passes | I |
| `0x70000b7830` | forwards to vtable slot `0x2d8` when +0's slot-0 check passes | I |
| `0x70000b7888` | forwards to vtable slot `0x2e0` when +0's slot-0 check passes | I |
| `0x70000b78e0` | forwards to vtable slot `0x378` when +0's slot-0 check passes | I |
| `0x70000b7938` | forwards to vtable slot `0x380` when +0's slot-0 check passes | I |
| `0x70000b7990` | forwards to vtable slot `0x388` when +0's slot-0 check passes | I |
| `0x70000b79f0` | forwards to vtable slot `0x390` when +0's slot-0 check passes | I |
| `0x70000b7a48` | forwards to vtable slot `0x398` when +0's slot-0 check passes | I |
| `0x70000b7aa4` | forwards to vtable slot `0x340` when +0's slot-0 check passes | I |
| `0x70000b7afc` | forwards to vtable slot `0x348` when +0's slot-0 check passes | I |
| `0x70000b7b54` | forwards to vtable slot `0x18` when +0's slot-0 check passes | I |
| `0x70000b7bac` | forwards to vtable slot `0x90` when +0's slot-0 check passes | I |
| `0x70000b7c04` | forwards to vtable slot `0x98` when +0's slot-0 check passes | I |
| `0x70000b7c64` | forwards to vtable slot `0xa0` when +0's slot-0 check passes | I |
| `0x70000b7cc4` | forwards to vtable slot `0x3a0` when +0's slot-0 check passes | I |
| `0x70000b7d34` | vtable `0x7002164248` slot 0 of 119: empty body, 5 lines, 4 bytes, so this interface method has no... | I |
| `0x70000b7d38` | vtable `0x7002164248` slot 1 of 119: empty body, 5 lines, 4 bytes, no override | I |
| `0x70000b7d3c` | vtable `0x7002164248` slot 2 of 119: interface stub returning 0 in 7 lines | I |
| `0x70000b7d44` | vtable `0x7002164248` slot 3 of 119: stub that returns 0 (8-byte body) | I |
| `0x70000b7d4c` | vtable `0x7002164248` slot 4 of 119: returns the constant 0; an 8-byte body | I |
| `0x70000b7d54` | vtable `0x7002164248` slot 5 of 119: empty body, 5 lines, 4 bytes, no override | I |
| `0x70000b7d58` | vtable `0x7002164248` slot 6 of 119: empty body, 5 lines, 4 bytes, no override | I |
| `0x70000b7d5c` | vtable `0x7002164248` slot 7 of 119: stub returning 0, 8-byte body | I |
| `0x70000b7d64` | vtable `0x7002164248` slot 8 of 119: returns 0; an 8-byte body | I |
| `0x70000b7d6c` | vtable `0x7002164248` slot 9 of 119: returns the constant 0, 8 bytes | I |
| `0x70000b7d74` | vtable `0x7002164248` slot 10 of 119: empty body, 5 lines, 4 bytes, no override | I |
| `0x70000b7d78` | vtable `0x7002164248` slot 11 of 119: empty body, 5 lines, 4 bytes, no override | I |
| `0x70000b7d7c` | vtable `0x7002164248` slot 12 of 119: empty body, 5 lines, 4 bytes, no override | I |
| `0x70000b7d80` | vtable `0x7002164248` slot 13 of 119: empty body, 5 lines, 4 bytes, no override | I |
| `0x70000b7d84` | vtable `0x7002164248` slot 14 of 119: empty body, 5 lines, 4 bytes, no override | I |
| `0x70000b7d88` | vtable `0x7002164248` slot 15 of 119: stub returning 0, 8-byte body | I |
| `0x70000b7d90` | vtable `0x7002164248` slot 16 of 119: returns 0 in an 8-byte body | I |
| `0x70000b7d98` | vtable `0x7002164248` slot 17 of 119: constant 0 stub, 8 bytes | I |
| `0x70000b7da0` | vtable `0x7002164248` slot 18 of 119: returns 0, 8-byte body | I |
| `0x70000b7da8` | vtable `0x7002164248` slot 19 of 119: stub returning 0, 8 bytes | I |
| `0x70000b7db0` | vtable `0x7002164248` slot 20 of 119: returns 0 in 8 bytes | I |
| `0x70000b7db8` | vtable `0x7002164248` slot 21 of 119: constant 0 stub, 8 bytes | I |
| `0x70000b7dc0` | vtable `0x7002164248` slot 22 of 119: returns 0, 8-byte body | I |
| `0x70000b7dc8` | vtable `0x7002164248` slot 23 of 119: stub returning 0, 8 bytes | I |
| `0x70000b7dd0` | vtable `0x7002164248` slot 24 of 119: returns 0 in an 8-byte body | I |
| `0x70000b7dd8` | vtable `0x7002164248` slot 25 of 119: constant 0 stub, 8 bytes | I |
| `0x70000b7de0` | vtable `0x7002164248` slot 26 of 119: returns 0, 8-byte body | I |
| `0x70000b7de8` | vtable `0x7002164248` slot 27 of 119: stub returning 0, 8 bytes | I |
| `0x70000b7df0` | vtable `0x7002164248` slot 28 of 119: returns 0 in 8 bytes; the last entry of this batch | I |
| `0x70000b7df8` | no-op virtual returning 0 (vtable `0x7002164248` slot 29, 8-byte body) | I |
| `0x70000b7e00` | zero-returning default override, slot 30 of the 119-slot table `0x7002164248` | I |
| `0x70000b7e08` | returns 0 in an 8-byte virtual body: slot 31 default | I |
| `0x70000b7e10` | constant-return stub whose ops are not printed, slot 32 (map shape=const) | I |
| `0x70000b7e18` | empty function, 5 lines: prologue and return only (slot 33 is a no-op virtual) | I |
| `0x70000b7e1c` | empty 4-byte body, so slot 34 of table `0x7002164248` does nothing | I |
| `0x70000b7e20` | constant-return stub, slot 35; map classified it const from the code shape | I |
| `0x70000b7e28` | returns 0 as an unused-looking override at slot 36 | I |
| `0x70000b7e30` | default 0 return for slot 37; the body touches no memory | I |
| `0x70000b7e38` | 8-byte stub returning 0 for slot 38 of vtable `0x7002164248` | I |
| `0x70000b7e40` | virtual override returning 0, slot 39 | I |
| `0x70000b7e48` | slot 40 default: a bare return 0 | I |
| `0x70000b7e50` | constant-zero return, slot 41 | I |
| `0x70000b7e58` | returns 0 for every call (slot 42) | I |
| `0x70000b7e60` | zero-return stub at slot 43 of table `0x7002164248` | I |
| `0x70000b7e68` | no-op virtual returning 0, slot 44 | I |
| `0x70000b7e70` | 8-byte body that only returns 0, slot 45 | I |
| `0x70000b7e78` | slot 46 default override returning 0 | I |
| `0x70000b7e80` | constant 0 return for slot 47; a dormant virtual | I |
| `0x70000b7e88` | zero-returning virtual, slot 48 of `0x7002164248` | I |
| `0x70000b7e90` | slot 49 stub: returns 0 and does nothing else | I |
| `0x70000b7e98` | default 0 return, slot 50 | I |
| `0x70000b7ea0` | returns 0 from an 8-byte body, slot 51 | I |
| `0x70000b7ea8` | no-op override returning 0 at slot 52 | I |
| `0x70000b7eb0` | constant-zero virtual for slot 53 | I |
| `0x70000b7eb8` | returns 0, slot 54 of the table | I |
| `0x70000b7ec0` | slot 55 zero-return stub, 8 bytes | I |
| `0x70000b7ec8` | empty function, 5 lines: prologue and return only (slot 56) | I |
| `0x70000b7ecc` | empty 4-byte slot 57: returns without touching state | I |
| `0x70000b7ed0` | empty body at slot 58, so the virtual is a no-op | I |
| `0x70000b7ed4` | empty function, prologue and return only, slot 59 | I |
| `0x70000b7ed8` | empty 4-byte slot 60; nothing but the return | I |
| `0x70000b7edc` | returns 0 in slot 61, another 8-byte default | I |
| `0x70000b7ee4` | zero-return virtual for slot 62 | I |
| `0x70000b7eec` | slot 63 default: return constant 0 | I |
| `0x70000b7ef4` | bare zero return, slot 64 of `0x7002164248` | I |
| `0x70000b7efc` | no-op virtual returning 0 at slot 65 | I |
| `0x70000b7f04` | returns 0, slot 66; the body reads no arguments | I |
| `0x70000b7f0c` | zero-return stub at slot 67 | I |
| `0x70000b7f14` | slot 68 constant return of 0 | I |
| `0x70000b7f1c` | default 0 override, slot 69 | I |
| `0x70000b7f24` | returns 0 from slot 70 of the 119-slot table | I |
| `0x70000b7f2c` | zero-returning stub, slot 71 | I |
| `0x70000b7f34` | slot 72: 8-byte body returning 0 | I |
| `0x70000b7f3c` | empty function, 5 lines, slot 73 does nothing | I |
| `0x70000b7f40` | empty virtual at slot 74: prologue and return only | I |
| `0x70000b7f44` | empty 4-byte slot 75, a no-op override | I |
| `0x70000b7f48` | returns 0 at slot 76 (unused default) | I |
| `0x70000b7f50` | constant-zero return for slot 77 | I |
| `0x70000b7f58` | slot 78 default: bare return 0 | I |
| `0x70000b7f60` | zero-return virtual, slot 79 | I |
| `0x70000b7f68` | 8-byte stub returning 0 at slot 80 | I |
| `0x70000b7f70` | slot 81 no-op override returning 0 | I |
| `0x70000b7f78` | returns 0 for slot 82; no other effect | I |
| `0x70000b7f80` | zero default for slot 83 | I |
| `0x70000b7f88` | slot 84 constant return of 0 | I |
| `0x70000b7f90` | zero-returning stub, slot 85 | I |
| `0x70000b7f98` | returns 0 at slot 86 of vtable `0x7002164248` | I |
| `0x70000b7fa0` | slot 87 default override: return 0 | I |
| `0x70000b7fa8` | constant-zero virtual, slot 88 | I |
| `0x70000b7fb0` | returns 0 from slot 89, another unused-looking virtual | I |
| `0x70000b7fb8` | slot 90 stub: constant 0 return | I |
| `0x70000b7fc0` | zero-return virtual at slot 91 | I |
| `0x70000b7fc8` | slot 92: bare return 0 | I |
| `0x70000b7fd0` | empty function, 5 lines, slot 93 is a no-op | I |
| `0x70000b7fd4` | empty 4-byte body at slot 94 | I |
| `0x70000b7fd8` | empty override, slot 95: prologue and return only | I |
| `0x70000b7fdc` | empty function at slot 96, 4 bytes of nothing | I |
| `0x70000b7fe0` | returns 0, slot 97 | I |
| `0x70000b7fe8` | default 0 return for slot 98 | I |
| `0x70000b7ff0` | zero-returning virtual, slot 99 | I |
| `0x70000b7ff8` | slot 100 constant 0 return | I |
| `0x70000b8000` | no-op virtual returning 0 at slot 101 | I |
| `0x70000b8008` | zero-return stub, slot 102 of `0x7002164248` | I |
| `0x70000b8010` | returns 0 for slot 103 | I |
| `0x70000b8018` | slot 104: 8-byte default returning 0 | I |
| `0x70000b8020` | constant-zero virtual, slot 105 | I |
| `0x70000b8028` | returns 0 at slot 106 | I |
| `0x70000b8030` | zero-return override for slot 107 | I |
| `0x70000b8038` | slot 108 default: return 0 and nothing else | I |
| `0x70000b8040` | returns 0 for slot 109 | I |
| `0x70000b8048` | slot 110 zero-return stub | I |
| `0x70000b8050` | constant 0 return, slot 111 | I |
| `0x70000b8058` | slot 112 virtual that just returns 0 | I |
| `0x70000b8060` | zero-returning default, slot 113 | I |
| `0x70000b8068` | slot 114 stub: return 0 | I |
| `0x70000b8070` | empty function, 5 lines: prologue and return (slot 115) | I |
| `0x70000b8074` | empty 4-byte body, slot 116, a no-op override | I |
| `0x70000b8078` | returns the pair (0, 0) in `x0` and `x1`, slot 117 of the table | I |
| `0x70000b8084` | zero pair return for slot 118: `x0` = 0 and `x1` = 0 | I |
| `0x70000b8090` | when the code in `x2` is 6, calls `x3`'s first virtual and tests the reply against `0x2cd8` | I |
| `0x70000b80e4` | maps a code in `x1`: 3 -> `0x216`, 1 -> `0x18a8`, anything else -> -1 | I |
| `0x70000b8100` | returns 1 (boolean-true default) for vtable `0x7002164610` slot 37 | I |
| `0x70000b8108` | returns 1 as the true-default of slot 38 in table `0x7002164610` | I |
| `0x70000b8110` | when `x3` == 2, writes 4 into `[x1]` and 0xa into the byte at `[x2]` | I |
| `0x70000b812c` | writes a float constant (`0x3eb3`/`0x3333`) into `[x1]` when the code in `x2` is 8 or 5 | I |
| `0x70000b814c` | maps the code in `x2` into `[x1]`: 3 -> 0xb, 5 -> 3, other codes untouched | I |
| `0x70000b8170` | returns 1 for vtable `0x70021649d8` slot 2 (true default) | I |
| `0x70000b8178` | constant-true virtual for slot 3 of the same table | I |
| `0x70000b8180` | for `x2` == 5 dispatches the first virtual of `x3` and stores the result (15 middle ops elided) | I |
| `0x70000b81f8` | for `x2` == 5 calls the second virtual of `x3` (`[x8 + 0x8]`) | I |
| `0x70000b824c` | for `x2` == 5 calls `x3`'s second virtual and stores its return into `[x19]` when bit 0 is set | I |
| `0x70000b828c` | for `x2` == 8 fills `[x1]` with the 64-bit constant `0x4140000000000000` and `[x1 + 0x8]` with `0xc1aa`/nnnn | I |
| `0x70000b82b0` | setter: stores `x8` into the 32-bit field at `[x1]` | I |
| `0x70000b82bc` | when `x1` == 5 and `x2` == 1, chains virtual calls on `x19` and returns 1 (25 middle ops elided) | I |
| `0x70000b8360` | returns 1 for slot 17 of vtable `0x70021649d8` | I |
| `0x70000b8368` | true-default virtual at slot 19 of the 119-slot table | I |
| `0x70000b8370` | returns 1 when the code in `x1` is 8, else 0 | I |
| `0x70000b837c` | type test for slot 22: 1 when `x1` == 8, otherwise 0 | I |
| `0x70000b8388` | returns `0x2d08` only when `x1` == 1 and `x2` == 0, else -1 | I |
| `0x70000b83a4` | returns 1 for slot 28 (true default) | I |
| `0x70000b83ac` | constant-true override at slot 29 | I |
| `0x70000b83b4` | slot 31 returns the constant 1 | I |
| `0x70000b83bc` | writes a float constant (`0x3f0f`/`0x5c29`) into `[x1]` when `x2` == 8 | I |
| `0x70000b83d4` | slot 37 returns 1 | I |
| `0x70000b83dc` | returns 1 when `x1` is not 2, 0 when it is | I |
| `0x70000b83e8` | type predicate over `x1`/`x2`: tests `x1` == 5 with `x2` == 1 and (`x1` & `0xfffffffe`) == 2 | I |
| `0x70000b8408` | returns 1 only when both `x2` and `x3` are 0 (`x0` = 1 & ~(`x2` / `x3`)) | I |
| `0x70000b8418` | returns 1 when the code in `x1` is 2 | I |
| `0x70000b8424` | returns 1 when the code in `x1` is 5 | I |
| `0x70000b8430` | second slot-49-style type test: 1 when `x1` == 5 | I |
| `0x70000b843c` | slot 54 constant-true return | I |
| `0x70000b8444` | writes the float built from `0x3dcc`/`0xcccd` into the field at `[x1]` | I |
| `0x70000b8454` | when `x3` == 1, writes 4 into `[x1]` and 0xf into the byte at `[x2]` | I |
| `0x70000b8470` | writes `0x82` into `[x1]` only when `x2` == 4 and `x3` == 1 | I |
| `0x70000b848c` | slot 61 returns the constant 1 | I |
| `0x70000b8494` | initialiser: calls `f_70016555e0` on `x1 + 0x30`, then sets constants at `[x19 + 0x30]` and `[x19 + 0x28]` | I |
| `0x70000b8518` | slot 78 true default | I |
| `0x70000b8520` | slot 84 returns 1 | I |
| `0x70000b8528` | constant-true virtual at slot 85 | I |
| `0x70000b8530` | slot 86 returns the constant 1 | I |
| `0x70000b8538` | slot 87 true default, 8 bytes | I |
| `0x70000b8540` | clears the byte at `[x1]`: a byte setter writing 0 | I |
| `0x70000b8548` | second byte-clearing setter (slot 96), writes 0 to `[x1]` | I |
| `0x70000b8550` | slot 100 returns 1 | I |
| `0x70000b8558` | slot 104 constant-true return | I |
| `0x70000b8560` | slot 110 true default | I |
| `0x70000b8568` | slot 113 returns 1 | I |
| `0x70000b8570` | slot 114 returns the constant 1 | I |
| `0x70000b8578` | returns the pair (`0x36d2`, 1) when `x1` == 5, else (`0x3600`, 0) | I |
| `0x70000b8590` | writes a constant float into `[x1]` for the codes `x2` == 4 and `x2` == 5 | I |
| `0x70000b85c0` | maps `x2` == 4 to 2 and `x2` == 5 to 5 in the field at `[x1]` | I |
| `0x70000b85e4` | for `x2` == 5 calls the first virtual of `x3` and compares the reply with `0x2922` | I |
| `0x70000b8638` | writes the float built from `0x3f7d`/`0x70a4` into `[x1]` when `x2` == 5 | I |
| `0x70000b8650` | slot 37 true default of vtable `0x7002164da0` | I |
| `0x70000b8658` | slot 38 returns 1 | I |
| `0x70000b8660` | slot 40 constant-true return | I |
| `0x70000b8668` | returns 1 when the code in `x1` is 5 | I |
| `0x70000b8674` | slot 43 returns 1 | I |
| `0x70000b867c` | returns 1 when `x1` is 4 or 6 ((`x1` & `0xfffffffd`) == 4) | I |
| `0x70000b868c` | for `x1` in {4, 6} dispatches `x2`'s first virtual and tests its reply against `0x2922`, else returns 0 | I |
| `0x70000b86cc` | slot 50 true default | I |
| `0x70000b86d4` | slot 55 returns the constant 1 | I |
| `0x70000b86dc` | initialiser variant: `f_70016555e0` on `x1 + 0x30`, then the double `0x4224`.. at `[x19 + 0x30]` and [`x19`... | I |
| `0x70000b874c` | multi-condition type predicate over `x1`/`x2`/`x3` that ends by testing a derived code against 4 | I |
| `0x70000b8788` | returns 1 only when `x1` == 6, `x3` == 0 and (`x2` & `0xfffffffd`) == 4 | I |
| `0x70000b87a8` | returns 1 when the code in `x1` is `0x23` | I |
| `0x70000b87b4` | slot 113 true default | I |
| `0x70000b87bc` | when `x1` == 5 and `x2` is odd it dispatches `x3`'s first virtual and tests for `0x2922`, always returnin... | I |
| `0x70000b8808` | maps `x1` == 4 to (`0x10fd`, 1), `x1` == 6 to (`0x10fe`, 1), everything else to (`0x1000`, 0) | I |
| `0x70000b8838` | writes a float constant (`0x3e19`/`0x999a`) into `[x1]` when `x2` == 5 | I |
| `0x70000b8850` | writes 5 into the field at `[x1]` when `x2` == 5 | I |
| `0x70000b8864` | for `x2` == 5 dispatches `x3`'s first virtual, then compares the reply with `0x1f` before storing (5 op... | I |
| `0x70000b88b4` | for `x2` == 5 dispatches `x3`'s first virtual and tests the reply against `0xb8` | I |
| `0x70000b88f8` | same `x2` == 5 dispatch shape as slot 10, again comparing the reply with `0xb8` | I |
| `0x70000b893c` | when `x1` == 5 and `x2` == 2 dispatches `x3`'s virtual at `+0x20` and returns 1 (12 ops elided) | I |
| `0x70000b89a8` | returns `0x31fc` when `x1` == 1 and `x2` == 0, else -1 | I |
| `0x70000b89c4` | slot 28 true default of vtable `0x7002165168` | I |
| `0x70000b89cc` | slot 29 returns the constant 1 | I |
| `0x70000b89d4` | slot 43 constant-true return | I |
| `0x70000b89dc` | slot 51 returns 1 | I |
| `0x70000b89e4` | initialiser: `f_70016555e0` on `x1 + 0x30`, then constants at `[x19 + 0x30]` (`0xb3f0`..) and `[x19 + 0x28]` | I |
| `0x70000b8a54` | writes the float built from `0x3f1e`/`0xb852` into `[x1]` | I |
| `0x70000b8a64` | writes a constant float into `[x1]` for the codes `x2` == 5 and `x2` == 6 | I |
| `0x70000b8a94` | writes 5 into the field at `[x1]` when `x2` == 5 | I |
| `0x70000b8aa8` | for `x2` == 5 or 6 dispatches the first virtual of `x3` and continues (15 middle ops elided) | I |
| `0x70000b8b20` | maps `x2` == 6 to 1 and `x2` == 5 to 2 in the int at `[x1]` | I |
| `0x70000b8b44` | for `x1` == 6 dispatches `x2`'s first virtual and returns whether the reply equals `0x3752` | I |
| `0x70000b8b80` | writes a constant into `[x1]` for both `x2` == 5 and `x2` == 6 (both branches share one store) | I |
| `0x70000b8ba8` | for `x2` == 5 dispatches `x3`'s first virtual and compares the reply with `0x11e9` (10 ops elided) | I |
| `0x70000b8c10` | for `x2` == 6 writes the double `0x40d0`.. at `[x1]` and the word at `[x1 + 0x8]` | I |
| `0x70000b8c30` | writes 4 into the int at `[x2]` when `x1` == 5 | I |
| `0x70000b8c44` | for `x1` == 5 and `x2` == 1 chains virtual calls on `x19` and returns 1 (33 middle ops elided) | I |
| `0x70000b8d0c` | returns 1 when the code in `x1` is 6 | I |
| `0x70000b8d18` | second 6-test: 1 when `x1` == 6, slot 23 | I |
| `0x70000b8d24` | returns `0x2d07` when `x1` == 1 and `x2` == 0, else -1 | I |
| `0x70000b8d40` | returns 1 when `x1` == 4 and `x2` == 1 | I |
| `0x70000b8d50` | returns 1 when `x1` == 5 and `x2` == 1 | I |
| `0x70000b8d60` | slot 28 true default of vtable `0x7002165530` | I |
| `0x70000b8d68` | slot 29 constant-true return | I |
| `0x70000b8d70` | slot 30 returns 1 | I |
| `0x70000b8d78` | for `x2` == 5 or 6 writes the float built from `0x3f7d`/`0x70a4` into `[x1]` | I |
| `0x70000b8d94` | unconditional setter: writes the 64-bit constant from `0xc7ae`/`0xc2ae` at `[x1]` and `[x1 + 0x8]` | I |
| `0x70000b8dac` | returns 1 when `x1` == 4 and `x3` == 3 | I |
| `0x70000b8dbc` | returns 1 when the code in `x1` is 6 | I |
| `0x70000b8dc8` | returns 1 only when `x2` and `x3` are both 0 | I |
| `0x70000b8dd8` | returns 1 when the code in `x1` is 5 | I |
| `0x70000b8de4` | writes the float built from `0x3e99`/`0x999a` into `[x1]` | I |
| `0x70000b8df4` | writes 4 into `[x1]` when `x3` == 1 | I |
| `0x70000b8e08` | initialiser: `f_70016555e0` on `x1 + 0x30`, then `0x41cc`.. at `[x19 + 0x30]` and a `0x42c6`/`0x999a` float a... | I |
| `0x70000b8e80` | returns constant 1 in `x0`; argument-free flag stub at slot 101 | I |
| `0x70000b8e88` | always-true answer: returns 1 and touches nothing else (slot 113) | I |
| `0x70000b8e90` | const 1 return for slot 112 of table `0x70021658f8` | I |
| `0x70000b8e98` | returns 1; const stub filling slot 36 of a sparse 119-slot table | I |
| `0x70000b8ea0` | constant 1 return, slot 62: default answer with no implementation | I |
| `0x70000b8ea8` | returns 1 from slot 63; identical to the neighbouring const stubs | I |
| `0x70000b8eb0` | stub reporting a true capability flag: returns 1 (slot 78) | I |
| `0x70000b8eb8` | const 1 for slot 85; nothing but a move to the return register | I |
| `0x70000b8ec0` | returns 1 in slot 86: unwritten default of the descriptor table | I |
| `0x70000b8ec8` | const 1 return; slot 87 ignores `x0`..`x3` completely | I |
| `0x70000b8ed0` | returns 1 from slot 105, the last const stub of this table's run | I |
| `0x70000b8ed8` | returns 1 only when the count in `x1` exceeds 1 (unsigned compare) | I |
| `0x70000b8ee4` | const 1 return for slot 108 | I |
| `0x70000b8eec` | returns 1; single-operation body in slot 109 | I |
| `0x70000b8ef4` | const 1 stub at slot 111 | I |
| `0x70000b8efc` | returns 1 and zeroes the 32-bit out field at `[x2]` | I |
| `0x70000b8f08` | returns 1 and clears `[x2]`; second table's copy of the slot-90 reset | I |
| `0x70000b8f14` | returns 1; slot 36 const stub of table `0x7002166be0` | I |
| `0x70000b8f1c` | range predicate: 1 for `x1` in 2..5, but `x1` = 2 or 3 also needs `x2` == 1 | I |
| `0x70000b8f48` | const 1 return for slot 108 of table `0x7002166be0` | I |
| `0x70000b8f50` | returns 1 from slot 109 | I |
| `0x70000b8f58` | const 1 stub at slot 111 of table `0x7002166be0` | I |
| `0x70000b8f60` | returns 1; const stub at slot 83 of table `0x7002166fa8` | I |
| `0x70000b8f68` | keyed default: for key 2 writes the float `0x3e4c0000` into `[x1]` | I |
| `0x70000b8f80` | keyed default: for key 2 writes the integer 1 into `[x1]` | I |
| `0x70000b8f94` | for key 2 calls the first virtual of the `x3` interface and tests the result against `0xbfc` | I |
| `0x70000b8fe4` | const 1 return at slot 50 | I |
| `0x70000b8fec` | range init on `x0`: calls `f_70016555e0` on `x0+0x30`, then stores double `0x4080000000000000` at `+0x30`/+... | I |
| `0x70000b9054` | returns constant 1 at slot 113 of table `0x7002167370` | I |
| `0x70000b905c` | keyed setter: for key 8 stores the 32-bit value in `x8` into `[x1]` | I |
| `0x70000b9070` | keyed default: for key 8 writes the integer 2 into `[x1]` | I |
| `0x70000b9084` | for key 8 dispatches the first virtual of `x3` and compares its result with `0xe74` | I |
| `0x70000b90d4` | keyed setter, key 8: copies `x8` into `[x1]` | I |
| `0x70000b90e8` | const 1 return at slot 18 | I |
| `0x70000b90f0` | returns `0x2cc6` when `x1` == 1 and bit 0 of `x2` is clear, else -1 | I |
| `0x70000b910c` | keyed default for key 8: writes float `0x3f730000` into `[x1]` | I |
| `0x70000b9124` | pure mask predicate: returns 1 only when both `x2` and `x3` are 0 | I |
| `0x70000b9134` | writes the float constant `0x3f590000` to `[x1]` with no argument test | I |
| `0x70000b9144` | writes 4 into `[x1]` when `x3` == 3 and the byte at `[x2]` is not 0xe | I |
| `0x70000b9164` | range init: `f_70016555e0` on `x0+0x30`, then double `0x4228000000000000` at `+0x30` and `+0x38` | I |
| `0x70000b91cc` | keyed setter key 7: stores `x8`'s 32-bit value into `[x1]` | I |
| `0x70000b91e0` | keyed default for key 7: writes the integer 3 into `[x1]` | I |
| `0x70000b91f4` | for key 7 calls virtual entry `+0x8` of `x3`; if true the body reads 32 bits from `x19` | I |
| `0x70000b9240` | keyed default for key 7: writes the integer 2 into `[x1]` | I |
| `0x70000b9254` | key predicate: returns 1 when `x1` == 7, else 0 | I |
| `0x70000b9260` | keyed default for key 7: float `0x3f730000` into `[x1]` | I |
| `0x70000b9278` | returns 1 only when both `x2` and `x3` are 0 | I |
| `0x70000b9288` | const 1 return at slot 50 | I |
| `0x70000b9290` | range init: `f_70016555e0` on `x0+0x30` then double `0x41c8000000000000` at `+0x30`/`+0x38` | I |
| `0x70000b92f8` | writes the byte constant 2 to `[x1]`; small enum setter at slot 95 | I |
| `0x70000b9304` | writes 0 to the byte at `[x1]`; flag clear at slot 96 | I |
| `0x70000b930c` | const 1 stub at slot 113 | I |
| `0x70000b9314` | keyed setter key 3: stores `x8`'s 32-bit value into `[x1]` | I |
| `0x70000b9328` | keyed default for key 3: writes the integer 2 into `[x1]` | I |
| `0x70000b933c` | for key 3 calls virtual entry `+0x38` of `x3` and reads 32 bits when it returns true | I |
| `0x70000b938c` | guarded wmemchr: returns 1 when `x1`==3,`x2`==2 and value absent | C |
| `0x70000b9400` | const 1 return at slot 28 | I |
| `0x70000b9408` | const 1 return at slot 29 | I |
| `0x70000b9410` | keyed default for key 3: writes float `0x3ed70000` into `[x1]` | I |
| `0x70000b9428` | const 1 return at slot 43 | I |
| `0x70000b9430` | const 1 return at slot 50 | I |
| `0x70000b9438` | range init on `x0`: calls `f_70016555e0` on `x0+0x30`, writes `+0x30`/`+0x38`, then folds `0x42f500000000000`... | I |
| `0x70000b949c` | stores the 32-bit value in `x8` to `[x1]` unconditionally (slot 75) | I |
| `0x70000b94a8` | const 1 stub at slot 113 of table `0x7002167ec8` | I |
| `0x70000b94b0` | const 1 return at slot 91 of table `0x7002168290` | I |
| `0x70000b94b8` | const 1 return at slot 91 of table `0x7002168658` | I |
| `0x70000b94c0` | keyed setter key 7: stores `x8`'s value into `[x1]` | I |
| `0x70000b94d4` | keyed default for key 7: writes the integer 3 into `[x1]` | I |
| `0x70000b94e8` | keyed entry for keys 5 and 7: two virtual dispatches through the object at `x3` | I |
| `0x70000b9560` | keyed default for key 7: writes the integer 2 into `[x1]` | I |
| `0x70000b9574` | for key 7 calls virtual entry 0 of `x3` and compares the result with `0x297a` | I |
| `0x70000b95bc` | when `x1` == 7 writes 4 to `[x2]` and 1 to the byte at `[x3]` | I |
| `0x70000b95d8` | when `x1` == 7 dispatches `x3` and returns whether the result equals `0x297a` | I |
| `0x70000b9614` | key predicate: returns 1 when `x1` == 3, else 0 | I |
| `0x70000b9620` | two-step test on `x1`: compares with 6 and computes nz(`x1` - 3) to build the 0/1 answer | I |
| `0x70000b9630` | id selector: `0x18a7`/`0xe8d` for `x1` == 1 and `0x6bb`/`0xbb0` for `x1` == 3, picked by bit 0 of `x2` | I |
| `0x70000b9664` | keyed default for key 7: float `0x3f730000` into `[x1]` | I |
| `0x70000b967c` | mask predicate: 1 only when both `x2` and `x3` are 0 | I |
| `0x70000b968c` | const 1 return at slot 50 | I |
| `0x70000b9694` | writes the 32-bit value in `x8` to `[x1]` unconditionally (slot 56) | I |
| `0x70000b96a0` | const 1 return at slot 64 | I |
| `0x70000b96a8` | const 1 return at slot 70 | I |
| `0x70000b96b0` | range init: `f_70016555e0` on `x0+0x30`, then double `0x41cc000000000000` at `+0x30` and a bound at `+0x38` | I |
| `0x70000b9724` | writes 0 to the byte at `[x1]`; flag clear at slot 95 | I |
| `0x70000b972c` | writes the byte constant 2 to `[x1]`; slot 96 setter | I |
| `0x70000b9738` | returns 1 & ~`x1`: true only when the argument is 0 | I |
| `0x70000b9744` | keyed default for key 7: writes float `0x3e990000` into `[x1]` | I |
| `0x70000b975c` | keyed default for key 7: writes the integer 4 into `[x1]` | I |
| `0x70000b9770` | for key 7 calls virtual entry `+0x8` of `x3` and reads 32 bits when it returns true | I |
| `0x70000b97bc` | keyed default for key 7: writes the integer 2 into `[x1]` | I |
| `0x70000b97d0` | key predicate: returns 1 when `x1` == 7 | I |
| `0x70000b97dc` | keyed default for key 7: writes float `0x3f190000` into `[x1]` | I |
| `0x70000b97f4` | mask predicate: 1 only when both `x2` and `x3` are 0 | I |
| `0x70000b9804` | const 1 return at slot 50 | I |
| `0x70000b980c` | range init: `f_70016555e0` on `x0+0x30`, then double `0x4188000000000000` at `+0x30` and a bound at `+0x38` | I |
| `0x70000b9874` | writes the byte value 1 to `[x1]`; slot 95 flag set | I |
| `0x70000b9880` | writes 0 to the byte at `[x1]`; slot 96 clear | I |
| `0x70000b9888` | const 1 return at slot 113 | I |
| `0x70000b9890` | keyed default getter for keys 7 and 8: both store a 32-bit default into `[x1]`, key 8 using `0x3eb30000` | I |
| `0x70000b98c0` | keyed default for key 7: writes the integer 3 into `[x1]` | I |
| `0x70000b98d4` | for key 7 dispatches virtual entry 0 of `x3` and compares the result with `0x4f` | I |
| `0x70000b9924` | keys 3 and 7 branch into two virtual dispatches through `x3`; most of the body elided | I |
| `0x70000b999c` | gated on `x1` == 7 and `x2` == 3: dispatches `x3` then compares the result with `0x102e` | I |
| `0x70000b9a20` | const 1 return at slot 21 | I |
| `0x70000b9a28` | id selector: `0x6bb` when bit 0 of `x2` is clear and `x1` is not 1, `0x2cc6` for `x1` == 1 with `x2` even, el... | I |
| `0x70000b9a5c` | keyed default for key 7: writes float `0x3f660000` into `[x1]` | I |
| `0x70000b9a74` | const 1 return at slot 38 | I |
| `0x70000b9a7c` | key predicate: returns 1 when `x1` == 7 | I |
| `0x70000b9a88` | writes `x8`'s 32-bit value to `[x1]` unconditionally (slot 56) | I |
| `0x70000b9a94` | const 1 return at slot 61 | I |
| `0x70000b9a9c` | const 1 return at slot 63 | I |
| `0x70000b9aa4` | key predicate: returns 1 when `x1` == 4 | I |
| `0x70000b9ab0` | range init: `f_70016555e0` on `x0+0x30`, then double `0x4118000000000000` at `+0x30` and a bound at `+0x38` | I |
| `0x70000b9b18` | writes 0 to the byte at `[x1]`; slot 95 clear | I |
| `0x70000b9b20` | writes 0 to the byte at `[x1]`; slot 96 clear | I |
| `0x70000b9b28` | empty function, 5 lines / 4 bytes: prologue and return only (slot 116 placeholder) | I |
| `0x70000b9b2c` | reads the record at `[x1+0x38]`; when its `+0xc` field is 2 it clears `[x2]` and returns 1 | I |
| `0x70000b9b4c` | keyed setter key 7: stores `x8`'s value into `[x1]` | I |
| `0x70000b9b60` | keyed default for key 7: writes the integer 2 into `[x1]` | I |
| `0x70000b9b74` | for key 7 dispatches virtual entry 0 of `x3` and tests the result against `0x3081` | I |
| `0x70000b9bc8` | for key 7 calls virtual entry `+0x40` of `x3` and, if true, stores `x8` into `[x19]` | I |
| `0x70000b9c08` | gated on `x1` == 7 and `x2` == 1: dispatches `x3` and returns the equality of the result | I |
| `0x70000b9c48` | const 1 return at slot 18 | I |
| `0x70000b9c50` | returns 1 when `x1` lies in 2..5, else 0 | I |
| `0x70000b9c60` | id selector for `x1` == 1: `0x18a7` or `0xe8d` chosen by nz(`x3` - 2 - 4) and bit 0 of `x2`; -1 otherwise | I |
| `0x70000b9c98` | returns 0 only when `x1` == 7 and `x2` differs from 1; nz(`x2` - 1) is evaluated only for `x1` == 7 | I |
| `0x70000b9ca8` | keyed default for key 7: writes float `0x3f5e0000`/`0xb852` into `[x1]` | I |
| `0x70000b9cc0` | mask predicate: 1 only when both `x2` and `x3` are 0 | I |
| `0x70000b9cd0` | writes `x8`'s 32-bit value to `[x1]` unconditionally (slot 56) | I |
| `0x70000b9cdc` | const 1 return at slot 69 | I |
| `0x70000b9ce4` | range init: `f_70016555e0` on `x0+0x30`, then double `0x41c8000000000000` at `+0x30` and a bound at `+0x38` | I |
| `0x70000b9d4c` | writes 0 to the byte at `[x1]`; slot 95 clear | I |
| `0x70000b9d54` | writes 0 to the byte at `[x1]`; slot 96 clear | I |
| `0x70000b9d5c` | empty function, 5 lines / 4 bytes: prologue and return only (slot 116 placeholder) | I |
| `0x70000b9d60` | keyed setter key 8: stores `x8`'s value into `[x1]` | I |
| `0x70000b9d74` | keyed default: 1 for key 8 and 0xa for key 3, written to `[x1]` | I |
| `0x70000b9d98` | for key 8 dispatches virtual entry 0 of `x3` and tests the result against `0x2dce` | I |
| `0x70000b9dec` | for key 8 calls virtual entry `+0x40` of `x3` and stores `x8` into `[x19]` when it returns true | I |
| `0x70000b9e2c` | gated on `x1` == 8 and `x2` == 1: dispatches `x3` and returns the equality answer | I |
| `0x70000b9e6c` | const 1 return at slot 18 | I |
| `0x70000b9e74` | const 1 return at slot 21 | I |
| `0x70000b9e7c` | returns `0x2d08` when `x1` == 1 and bit 0 of `x2` is clear, else -1 | I |
| `0x70000b9e98` | argument test: returns 1 when `x2` == 1, else 0 | I |
| `0x70000b9ea4` | keyed default for key 8: writes float `0x3f7d0000`/`0x70a4` into `[x1]` | I |
| `0x70000b9ebc` | mask predicate: 1 only when both `x2` and `x3` are 0 | I |
| `0x70000b9ecc` | const 1 return at slot 53 | I |
| `0x70000b9ed4` | writes float `0x3f660000`/`0x6666` to `[x1]`, no argument test | I |
| `0x70000b9ee4` | returns 0 when `x1` == 2, else 1 | I |
| `0x70000b9ef0` | returns 1 when `x1` == 2, else 0 | I |
| `0x70000b9efc` | range init: `f_70016555e0` on `x0+0x30`, then double `0xbf00000000000000` at `+0x30` and a bound at `+0x38` | I |
| `0x70000b9f64` | writes 0 to the byte at `[x1]`; slot 95 clear | I |
| `0x70000b9f6c` | writes 0 to the byte at `[x1]`; slot 96 clear | I |
| `0x70000b9f74` | empty function, 5 lines / 4 bytes: prologue and return only (slot 116 placeholder) | I |
| `0x70000b9f78` | keyed setter key 1: stores `x8`'s 32-bit value into `[x1]` | I |
| `0x70000b9f8c` | when `x1` == 1 dispatches virtual entry 0 of `x3` and returns whether the result equals `0x1f6c` | I |
| `0x70000b9fc8` | const 1 return at slot 28 | I |
| `0x70000b9fd0` | writes float `0x3f1e0000`/`0xb852` to `[x1]` | I |
| `0x70000b9fe0` | when `x1` == 1 stores `x8` into `[x2]`; out-parameter writer at slot 59 | I |
| `0x70000b9ff4` | constant 0 return; const-false stub at slot 63 | I |
| `0x70000b9ffc` | returns 1 when `x1` == 1, else 0 | I |
| `0x70000ba008` | zeroes the `+0x28` 32-bit field of the object at `x1` | I |
| `0x70000ba010` | const 1 return at slot 79 | I |
| `0x70000ba018` | empty function, 5 lines / 4 bytes: prologue and return only (slot 116 placeholder) | I |
| `0x70000ba01c` | keyed setter key 4: stores `x8`'s 32-bit value into `[x1]` | I |
| `0x70000ba030` | keyed default for key 4: writes the integer 3 into `[x1]` | I |
| `0x70000ba044` | for key 4 dispatches virtual entry 0 of `x3` and tests the result against `0x1ac4` | I |
| `0x70000ba098` | keyed setter key 4: copies `x8` into `[x1]` | I |
| `0x70000ba0ac` | when `x1` == 4 dispatches `x3` and returns whether the result equals `0x1a5c` | I |
| `0x70000ba0e8` | returns `0x80a` when `x1` == 2 and bit 0 of `x2` is clear, else -1 | I |
| `0x70000ba104` | const 1 return at slot 28 | I |
| `0x70000ba10c` | const 1 return at slot 29 | I |
| `0x70000ba114` | const 1 return at slot 43 | I |
| `0x70000ba11c` | const 1 return at slot 50 | I |
| `0x70000ba124` | range init: `f_70016555e0` on `x0+0x30`, then double `0xbf00000000000000` at `+0x30` and a bound at `+0x38` | I |
| `0x70000ba18c` | writes float `0x3f7d0000`/`0x70a4` to `[x1]` | I |
| `0x70000ba19c` | writes 0 to the byte at `[x1]`; slot 93 clear | I |
| `0x70000ba1a4` | writes 0 to the byte at `[x1]`; slot 94 clear | I |
| `0x70000ba1ac` | returns 1 & ~`x1`: true only when the argument is 0 | I |
| `0x70000ba1b8` | empty function, 5 lines / 4 bytes: prologue and return only (slot 116 placeholder) | I |
| `0x70000ba1bc` | keyed setter key 4: stores `x8`'s 32-bit value into `[x1]` | I |
| `0x70000ba1d0` | keyed default for key 4: writes the integer 3 into `[x1]` | I |
| `0x70000ba1e4` | keyed setter key 1: stores `x8` into `[x1]` | I |
| `0x70000ba1f8` | returns 1 when `x1` == 1, else 0 | I |
| `0x70000ba204` | returns `0x39e3` when `x1` == 4 and bit 0 of `x2` is clear, else -1 | I |
| `0x70000ba220` | const 1 return at slot 28 | I |
| `0x70000ba228` | const 1 return at slot 29 | I |
| `0x70000ba230` | returns the constant 3 in `x0`; kind marker stub at slot 35 | I |
| `0x70000ba238` | const 1 return at slot 43 | I |
| `0x70000ba240` | const 1 return at slot 52 | I |
| `0x70000ba248` | when `x1` == 3 stores the integer 3 into `[x2]` | I |
| `0x70000ba25c` | constant 0 return at slot 61 | I |
| `0x70000ba264` | const 1 return at slot 62 | I |
| `0x70000ba26c` | returns 1 when `x1` == 3, else 0 | I |
| `0x70000ba278` | writes the integer 1 into the `+0x28` field of the object at `x1` | I |
| `0x70000ba284` | const 1 return at slot 79 | I |
| `0x70000ba28c` | const 1 return at slot 92 | I |
| `0x70000ba294` | const 1 return at slot 113 | I |
| `0x70000ba29c` | stores `x8`'s 32-bit value to `[x1]` unconditionally (slot 115) | I |
| `0x70000ba2a8` | empty function, 5 lines / 4 bytes: prologue and return only (slot 116 placeholder) | I |
| `0x70000ba2ac` | validity check on the record at `[x1+0x38]`: `+0x8` must be at least 1 and `+0xc` must be 0 | I |
| `0x70000ba2d4` | keyed default for key 6: writes float `0x3e990000`/`0x999a` into `[x1]` | I |
| `0x70000ba2ec` | property dispatch stub: when the queried property `x2` == 6 it stores the integer 5 through `x1` | I |
| `0x70000ba300` | virtual property bridge for property 6: dispatches through the `x3` callback and copies a 4-byte va... | I |
| `0x70000ba34c` | property dispatch stub: stores 2 through `x1` when the queried property `x2` == 6 | I |
| `0x70000ba360` | property support query: returns 1 when the property index `x1` == 6, else 0 | I |
| `0x70000ba36c` | writes the float 0.86 (`0x3f5c28f6`) through `x1` when the queried property `x2` == 6 | I |
| `0x70000ba384` | two-flag query: returns 1 only when both `x2` and `x3` are zero | I |
| `0x70000ba394` | constant stub: always returns 1, so the property is reported as supported | I |
| `0x70000ba39c` | object initialiser: calls `f_70016555e0` on `x1 + 0x30`, then fills the `+0x28`/`+0x30`/`+0x38` double fields | I |
| `0x70000ba404` | constant stub: returns 1; the property table's always-true entry | I |
| `0x70000ba40c` | property setter stub: stores the incoming value `x8` through `x1` when the property index `x2` == 1 | I |
| `0x70000ba420` | property support query: returns 1 when the index `x1` == 1 | I |
| `0x70000ba42c` | always-true predicate: returns 1 for any input | I |
| `0x70000ba434` | property support query: returns 1 unless the index `x1` == 1 | I |
| `0x70000ba440` | writes the float 0.85 (`0x3f59999a`) through `x1` with no property check | I |
| `0x70000ba450` | writes the float 0.65 (`0x3f266666`) through `x2` when the queried property `x1` == 1 | I |
| `0x70000ba468` | constant stub: returns 0, the property is not applicable | I |
| `0x70000ba470` | property support query: returns 1 when `x1` == 1 | I |
| `0x70000ba47c` | clears the `+0x28` field of the object at `x1` | I |
| `0x70000ba484` | constant stub: returns 1 | I |
| `0x70000ba48c` | empty function, 5 lines / 4 bytes: prologue and return only | I |
| `0x70000ba490` | guarded float setter: stores `x8` through `x1` only when the compare of `x8` against 0.0 passes | I |
| `0x70000ba4b4` | property support query: returns 1 unless `x1` == 1 | I |
| `0x70000ba4c0` | constant stub: returns 1 | I |
| `0x70000ba4c8` | property support query: returns 1 unless `x1` == 1 | I |
| `0x70000ba4d4` | object initialiser: calls `f_70016555e0` on `x1 + 0x30` and writes the `+0x28`/`+0x30`/`+0x38` block with i... | I |
| `0x70000ba56c` | writes the float 0.9 (`0x3f666666`) through `x1` | I |
| `0x70000ba57c` | constant stub: returns 0 | I |
| `0x70000ba584` | constant stub: returns 1 | I |
| `0x70000ba58c` | always-true predicate: returns 1 | I |
| `0x70000ba594` | constant stub: returns 1 | I |
| `0x70000ba59c` | constant stub: returns 1 | I |
| `0x70000ba5a4` | property setter stub: stores the incoming value `x8` through `x1` when `x2` == 5 | I |
| `0x70000ba5b8` | stores `0x13` (19) through `x1` when the queried property `x2` == 5 | I |
| `0x70000ba5cc` | virtual property bridge for property 5: dispatches through `x3` and copies a 4-byte value from `x19`... | I |
| `0x70000ba644` | property support query: returns 1 when `x1` == 5 | I |
| `0x70000ba650` | guarded float setter for property 5: stores `x8` through `x1` only when its compare against 0.0 passes | I |
| `0x70000ba674` | constant stub: returns 1 | I |
| `0x70000ba67c` | writes the float 0.95 (`0x3f733333`) through `x1` for property 5 | I |
| `0x70000ba694` | object initialiser: calls `f_70016555e0` on `x1 + 0x30` and writes a negative constant into the `+0x30`... | I |
| `0x70000ba6fc` | writes the float 0.6 (`0x3f19999a`) through `x1` | I |
| `0x70000ba70c` | flag clear: zeroes the byte at `x1` | I |
| `0x70000ba714` | flag clear: zeroes the byte at `x1` | I |
| `0x70000ba71c` | writes the float 0.2 (`0x3e4ccccd`) through `x1` for property 5 | I |
| `0x70000ba734` | two-way property write: stores 7 for property 3 and `0x12` (18) for property 5 through `x1` | I |
| `0x70000ba758` | virtual property bridge for property 5: dispatches through `x3` and copies a 4-byte value from `x19`... | I |
| `0x70000ba7d0` | property support query: returns 1 when `x1` == 5 | I |
| `0x70000ba7dc` | writes 0.5 for property 3 and a packed float (`0x51ec` low half) for property 5 through `x1` | I |
| `0x70000ba808` | property support query: returns 1 when `x1` == 5 | I |
| `0x70000ba814` | object initialiser: calls `f_70016555e0` on `x1 + 0x30` then writes `0x4200`.../`0xfe73`... into the `+0x3`... | I |
| `0x70000ba87c` | flag clear: writes zero into the byte at `x1` | I |
| `0x70000ba884` | flag clear: writes zero into the byte at `x1` | I |
| `0x70000ba88c` | flag setter: writes 2 into the byte at `x1` | I |
| `0x70000ba898` | property setter stub: stores the incoming value `x8` through `x1` when `x2` == 6 | I |
| `0x70000ba8ac` | stores 5 through `x1` when the queried property `x2` == 6 | I |
| `0x70000ba8c0` | returns 4 when the property index `x1` == 6, else 0 (a bit-rotated boolean scaled to a 4-byte stride) | I |
| `0x70000ba8d0` | virtual property bridge for property 6: dispatches through `x3`, compares the result to `0xe46` and c... | I |
| `0x70000ba920` | stores 2 through `x1` when the queried property `x2` == 6 | I |
| `0x70000ba934` | property support query: returns 1 when `x1` == 6 | I |
| `0x70000ba940` | writes the float 0.95 (`0x3f733333`) through `x1` for property 6 | I |
| `0x70000ba958` | two-flag query: returns 1 only when `x2` and `x3` are both zero | I |
| `0x70000ba968` | constant stub: returns 1 | I |
| `0x70000ba970` | object initialiser: calls `f_70016555e0` on `x1 + 0x30` then writes the `0x41d8`... constants into `+0x3`... | I |
| `0x70000ba9d8` | writes the float 0.27 (`0x3e8a3d71`) through `x1` for property 7 | I |
| `0x70000ba9f0` | stores 2 through `x1` when the queried property `x2` == 7 | I |
| `0x70000baa04` | virtual property bridge for property 7: dispatches through `x3` and compares the result to `0x1dc1` | I |
| `0x70000baa58` | property accessor for property 7: exits early when `x2` == 3, otherwise dispatches through `x3` and c... | I |
| `0x70000baacc` | two-property query (7 and 3): dispatches through `x3`, compares the result to `0x2084` and returns 0... | I |
| `0x70000bab4c` | always-true predicate: returns 1 | I |
| `0x70000bab54` | picks `0x6bb`, `0x2cc8` or 0 from the `x1` enum (1 or 3) OR'd with `x2` | I |
| `0x70000bab88` | constant stub: returns 1 | I |
| `0x70000bab90` | writes the float 0.9 (`0x3f666666`) through `x1` for property 7 | I |
| `0x70000baba8` | constant stub: returns 1 | I |
| `0x70000babb0` | property support query: returns 1 when `x1` == 7 | I |
| `0x70000babbc` | writes the float 0.95 (`0x3f733333`) through `x1` | I |
| `0x70000babcc` | always-true predicate: returns 1 | I |
| `0x70000babd4` | constant stub: returns 1 | I |
| `0x70000babdc` | property support query: returns 1 when `x1` == 4 | I |
| `0x70000babe8` | object initialiser: calls `f_70016555e0` on `x1 + 0x30` and writes the `0x420f`.../`0x999a` tuning consta... | I |
| `0x70000bac54` | writes the float 0.99 (`0x3f7d70a4`) through `x1` | I |
| `0x70000bac64` | flag clear: zeroes the byte at `x1` | I |
| `0x70000bac6c` | empty function, 5 lines / 4 bytes: prologue and return only | I |
| `0x70000bac70` | property setter stub: stores the incoming value `x8` through `x1` when `x2` == 5 | I |
| `0x70000bac84` | property support query: returns 1 when `x1` == 5 | I |
| `0x70000bac90` | constant stub: returns 1 | I |
| `0x70000bac98` | always-true predicate: returns 1 | I |
| `0x70000baca0` | unconditional field setter: copies the incoming value `x8` through `x1` | I |
| `0x70000bacac` | constant stub: returns 1 | I |
| `0x70000bacb4` | object initialiser: calls `f_70016555e0` on `x1 + 0x30` and stores raw `x8` plus `0xfbeb`.../`0xc35d`... co... | I |
| `0x70000bad18` | unconditional field setter: copies `x8` through `x1` | I |
| `0x70000bad24` | flag setter: writes 1 into the byte at `x1` | I |
| `0x70000bad30` | flag clear: zeros the byte at `x1` | I |
| `0x70000bad38` | empty function, 5 lines / 4 bytes: prologue and return only | I |
| `0x70000bad3c` | writes the float 0.3 (`0x3e99999a`) through `x1` for property 6 | I |
| `0x70000bad54` | stores 5 through `x1` when the queried property `x2` == 6 | I |
| `0x70000bad68` | writes the float 0.8 (`0x3f4ccccd`) through `x1` for property 6 | I |
| `0x70000bad80` | object initialiser: calls `f_70016555e0` on `x1 + 0x30` and writes the `0x4216`.../`0xfcb2`... field block | I |
| `0x70000bade8` | constant stub: returns 1 | I |
| `0x70000badf0` | object initialiser: calls `f_70016555e0` on `x1 + 0x30` then fills `+0x30`/`+0x38`/`+0x28` with the `0x41a4`.... | I |
| `0x70000bae58` | always-true predicate: returns 1 | I |
| `0x70000bae60` | writes the float 0.17 (`0x3e2e147b`) through `x1` for property 4 | I |
| `0x70000bae78` | stores 5 through `x1` when the queried property `x2` == 4 | I |
| `0x70000bae8c` | virtual property bridge for property 4: dispatches through `x3` and compares the result to `0x17f9` | I |
| `0x70000baf00` | guarded float setter for property 4: stores `x8` through `x1` only when its compare against 0.0 passes | I |
| `0x70000baf24` | constant stub: returns 1 | I |
| `0x70000baf2c` | always-true predicate: returns 1 | I |
| `0x70000baf34` | writes the float 0.26 (`0x3e851eb8`) through `x1` for property 4 | I |
| `0x70000baf4c` | object initialiser: calls `f_70016555e0` on `x1 + 0x30` and fills the `+0x28`/`+0x30` block from `0x4219`..... | I |
| `0x70000bafd4` | writes the float 0.85 (`0x3f59999a`) through `x1` | I |
| `0x70000bafe4` | constant stub: returns 0 | I |
| `0x70000bafec` | constant stub: returns 1 | I |
| `0x70000baff4` | always-true predicate: returns 1 | I |
| `0x70000baffc` | constant stub: returns 1 | I |
| `0x70000bb004` | constant stub: returns 1 | I |
| `0x70000bb00c` | flag setter: writes 6 into the byte at `x1` | I |
| `0x70000bb018` | writes the float 0.15 (`0x3e19999a`) through `x1` for property 5 | I |
| `0x70000bb030` | stores `0x12` (18) through `x1` when the queried property `x2` == 5 | I |
| `0x70000bb044` | constant stub: returns 1 | I |
| `0x70000bb04c` | always-true predicate: returns 1 | I |
| `0x70000bb054` | writes the float 0.85 (`0x3f59999a`) through `x1` for property 5 | I |
| `0x70000bb06c` | object initialiser: calls `f_70016555e0` on `x1 + 0x30` and stores the `0xc148`.../`0xcc31`... constants... | I |
| `0x70000bb0d4` | unconditional field setter: copies `x8` through `x1` | I |
| `0x70000bb0e0` | flag clear: zeros the byte at `x1` | I |
| `0x70000bb0e8` | flag clear: zeros the byte at `x1` | I |
| `0x70000bb0f0` | writes the float 0.15 (`0x3e19999a`) through `x1` for property 5 or property 3 | I |
| `0x70000bb110` | stores `0x12` (18) through `x1` when the queried property `x2` == 5 | I |
| `0x70000bb124` | virtual property bridge for property 5: dispatches through `x3` and copies a 4-byte value from `x19`... | I |
| `0x70000bb1a0` | property support query: returns 1 when `x1` == 5 | I |
| `0x70000bb1ac` | property support query: returns 1 unless `x1` == 5 | I |
| `0x70000bb1b8` | returns `0x36b` when `x1` == 3 and the `x2` bit is clear, otherwise 0 | I |
| `0x70000bb1d4` | constant stub: returns 1 | I |
| `0x70000bb1dc` | always-true predicate: returns 1 | I |
| `0x70000bb1e4` | constant stub: returns 1 | I |
| `0x70000bb1ec` | writes 0.95 for property 3 and the float already in `x8` for property 5 through `x1` | I |
| `0x70000bb21c` | unconditional field setter: copies `x8` through `x1` | I |
| `0x70000bb228` | object initialiser: calls `f_70016555e0` on `x1 + 0x30` then writes the `0x4040`.../`0xcc31`... block int... | I |
| `0x70000bb290` | clears the 4-byte field at `x1` | I |
| `0x70000bb298` | flag setter: writes 1 into the byte at `x1` | I |
| `0x70000bb2a4` | constant stub: returns 1 | I |
| `0x70000bb2ac` | always-true predicate: returns 1 | I |
| `0x70000bb2b4` | constant stub: returns 1 | I |
| `0x70000bb2bc` | writes the float 0.29 (`0x3e947ae1`) through `x1` for property 7 | I |
| `0x70000bb2d4` | stores 2 through `x1` when the queried property `x2` == 7 | I |
| `0x70000bb2e8` | property setter stub: stores the incoming `x8` through `x1` when `x2` == 7 | I |
| `0x70000bb2fc` | property support query: returns 1 unless `x1` == 7 | I |
| `0x70000bb308` | constant stub: returns 1 | I |
| `0x70000bb310` | always-true predicate: returns 1 | I |
| `0x70000bb318` | writes the float 0.78 (`0x3f47ae14`) through `x1` for property 7 | I |
| `0x70000bb330` | unconditional field setter: copies `x8` through `x1` | I |
| `0x70000bb33c` | object initialiser: calls `f_70016555e0` on `x1 + 0x30` and writes `0x420e`.../`0x2b00`... into the `+0x30`... | I |
| `0x70000bb3a4` | constant stub: returns 1 | I |
| `0x70000bb3ac` | property setter stub: stores the incoming `x8` through `x1` when `x2` == 1 | I |
| `0x70000bb3c0` | constant stub: returns 1 | I |
| `0x70000bb3c8` | writes the float 0.62 (`0x3f1eb852`) through `x1` | I |
| `0x70000bb3d8` | writes the incoming `x8` through `x2` when the queried property `x1` == 2 | I |
| `0x70000bb3ec` | constant stub: returns 0 | I |
| `0x70000bb3f4` | property support query: returns 1 when `x1` == 2 | I |
| `0x70000bb400` | clears the `+0x28` field of the object at `x1` | I |
| `0x70000bb408` | constant stub: returns 1 | I |
| `0x70000bb410` | empty function, 5 lines / 4 bytes: prologue and return only | I |
| `0x70000bb414` | shared always-false predicate: returns 0, called from 30 sites | I |
| `0x70000bb41c` | builds a `0x68`-byte-element container, begin/end at `+0x158` | I |
| `0x70000bb658` | same container build, begin/end pair stored at `+0x160` | I |
| `0x70000bb990` | selects `+0x158` or `+0x160` using flag [`+0x38`]`+0x18` | I |
| `0x70000bb9b4` | null test: returns 1 when the pointer at `+0x30` of `x0` is non-null | I |
| `0x70000bb9c4` | null test: returns 1 when the pointer at `+0x38` of `x0` is non-null | I |
| `0x70000bb9d4` | null test: returns 1 when the pointer at `+0x40` of `x0` is non-null | I |
| `0x70000bb9e4` | returns bool [`+0x48`]`+0x2e`, false when pointer null | I |
| `0x70000bba04` | returns bool [`+0x78`]`+0x3a`, false when pointer null | I |
| `0x70000bba24` | tests state word [`+0xb0`]`+0x10c` against 5 | I |
| `0x70000bba44` | null test: returns 1 when the pointer at `+0xb8` of `x0` is non-null | I |
| `0x70000bba54` | tests pointer `+0xc0`+(`x1`&3)*8 non-zero | I |
| `0x70000bba6c` | tests pointer `+0x100`+abs(`x1`)%4*8 non-zero | I |
| `0x70000bba90` | tests float [`+0x148`]`+0x2c` <= -42.0 | I |
| `0x70000bbab8` | tests pointer `+0x158`+(int32)`x1`*8 non-zero | I |
| `0x70000bbad0` | returns second of pair `+0x148`/`+0x150` when `+0x2c` above -42.0 | I |
| `0x70000bbaf4` | comparison shim: returns 1 when `f_70000a8220` holds, otherwise tail-calls `f_70000a82e0` | I |
| `0x70000bbb18` | thin forwarder: tail-calls `f_70000a82e0` | I |
| `0x70000bbb1c` | thin forwarder: tail-calls `f_70000a8210` | I |
| `0x70000bbb20` | reads a 32-bit global: returns the word at the fixed offset `+0x5d4` from `x8` | I |
| `0x70000bbb30` | constant stub: returns 0 | I |
| `0x70000bbb38` | returns `x0 + 0x430`, a pointer to an embedded sub-object | I |
| `0x70000bbb44` | reads signed 16-bit value through +8 pointer, honours +0 | I |
| `0x70000bbb60` | decodes handle at +8 via table `0x7002cb39e8`, compares `+0xb` | I |
| `0x70000bbbac` | id getter: returns the 16-bit field at the selected node, following `+0x8` and the flag byte at `+0x10` | I |
| `0x70000bbbc8` | node check: reads the `+0xc` word behind the `+0x8` pointer, looks it up through the `+0x9e8` table and... | I |
| `0x70000bbc14` | forwarder: tail-calls `f_7001466adc` on the pointer at `+0x8` (release/destroy shape) | I |
| `0x70000bbc1c` | state test: returns 1 when the word at `+0xc0` of the node equals `0x2c` | I |
| `0x70000bbc30` | state test: returns 1 when the `+0xc0` word with its low bit masked equals `0x16` | I |
| `0x70000bbc48` | state test: returns 1 when the `+0xc0` word equals `0x5b` | I |
| `0x70000bbc5c` | range test: returns 1 when the `+0xc0` word minus `0x55` is below 2 unsigned (i.e. `0x55` or `0x56`) | I |
| `0x70000bbc74` | forwarder: tail-calls `f_7001466370` on the pointer at `+0x8` | I |
| `0x70000bbc7c` | duplicate node check for slot 8: same `+0xc` word lookup through the `+0x9e8` table tested against 4 | I |
| `0x70000bbcc8` | returns `x0 + 0xf28`, a pointer to an embedded sub-object | I |
| `0x70000bbcd4` | returns `x0 + 0xf28` for a caller that formats the batter-increment debug line | I |
| `0x70000bbce0` | calls `f_70000a8ef0` then compares [`0x7003aeb728+0xa8`] with arg | I |
| `0x70000bbd60` | compares arg with globals `0x7002b14058`/5c, calls `f_70000bbe50` | I |
| `0x70000bbe50` | large state update driving `f_700183e8e0` and `f_70000bc9a0` paths | I |
| `0x70000bc860` | reads `0x7002b13f70`/`0x7002b14058`, runs one `f_70000bbe50` update | I |
| `0x70000bc9a0` | jump-table dispatch on (`x0`-1) over `0x44` cases | I |
| `0x70000bcda0` | if global `0x7003ab5f40` set, loops `f_7000944008` and `f_70000bbe50` | I |
| `0x70000bce30` | if global `0x7003ab5f40` set, runs `f_70000bbe50` with two args | I |
| `0x70000bcedc` | iterates ids `0x21` and `0x20` calling `f_70000bbd60`, `f_70000bc860` | I |
| `0x70000bd1b0` | class field initialiser: writes a 16-byte default block at `+0xf74+0x50` from packed float constant... | I |
| `0x70000bd2f8` | allocates a `0x40`-byte object, constructs it, stores at `0x7002b140d8` | C |
| `0x70000bd32c` | frees the global at `0x7002b140d8` and clears it | C |
| `0x70000bd358` | leaf getter: returns the pointer at `+0xd8`, object passed in `x8`; 36 callers | I |
| `0x70000bd364` | leaf getter: returns the pointer at `+0xd8`; only callers are `0x700021ffb4` and `0x7000220480` | I |
| `0x70000bd370` | initialises +0..`+0x3c` to -1/0, tail `f_70000bd3a8` if arg | I |
| `0x70000bd3a8` | constructs, then evaluates 12 clamped weights `f_70013f1050` | I |
| `0x70000bdb88` | evaluates 18 clamped weights `f_70013f1050` with 0.332/0.5/4.0 | I |
| `0x70000be0bc` | large builder: 8x `f_700183e8e0` then `f_70000be8e0` over `+0x698` | I |
| `0x70000be8e0` | queries `f_700181cac4` then reads the 16-bit field at `+0x130` | I |
| `0x70000bea2c` | looks up `f_70001b1ffc` on `0x7002b14a60`+8, reads `+0x30c` | I |
| `0x70000bebe4` | guarded getter for static `0x7002b14f0`, built by `f_70000bec3c` | C |
| `0x70000bec3c` | guarded init: static `0x7002b14e0` becomes a self-linked sentinel | C |
| `0x70000beca0` | clears the flag at arg2+0 then updates `[x23+0x1730]` state | I |
| `0x70000beef0` | if [`0x7002b14a60+0x1730`] set, compares `0x7003aeb818` and calls `f_70000beca0` | I |
| `0x70000bf090` | saves 8 vector regs, 7x `f_7001657330`, then calls `f_70000beca0` | I |
| `0x70000bf600` | checks `[x21+0x31e0]` with `f_70003a7dcc` then calls `f_70000beca0` | I |
| `0x70000bf794` | tries `f_70000beca0`(this,-1,0), else tail `f_70000bf600` | I |
| `0x70000bf7c0` | reads `+0x300`/`+0x310` state words, calls `f_70000de8094` and `f_700165b6d8` | I |
| `0x70000bfa6c` | tests `+0x300`==1 and `+0x310`==2, masks `+0x30c` with ~1 | I |
| `0x70000bfbf0` | returns 0 without arg, else tests `f_70003488c8`(`x1`)`+0x300`==1 | I |
| `0x70000bfdf8` | reads `[x1+0x60]+0x1728`, filters via `f_70000bfbf0` and `+0x80+0x18` | I |
| `0x70000bff54` | Loco Ring handler: branches on the `+0x40` selector (5 or 3) and builds its `0x70`-byte payload with... | C |

</details>
<details>
<summary><code>0x70000c0000</code> to <code>0x70000fffff</code> · 675 functions</summary>

| Address | Role | Tag |
|---|---|---|
| `0x70000c036c` | writes -1/0 into a 16-byte record, tail-calls `f_70005e6830` | I |
| `0x70000c0424` | dispatches on [`0x700227e6a8`]`+0x1730` state over 16 cases | I |
| `0x70000c06a8` | initialises the 16-byte record at `x0` with the constant pair `0xffffffff00000000` / `0x1ffffffff` | I |
| `0x70000c06b8` | returns 0 when [`x0`+4] is -1, else tail `f_70001b1f50` | I |
| `0x70000c06e0` | returns 0 when [`x0`+8] is -1, else `f_70001c7360`(`+0x3210`) | I |
| `0x70000c0744` | copies `[x20+0x40]` into `x19`+4 when `f_70003488a8` passes | I |
| `0x70000c0814` | guards on `[x0+0xc]`, calls `f_70002310a4`, `f_70000c0744`, `f_70000c0994` | I |
| `0x70000c0994` | writes 3 at `x1`, resolves [`x0`+4], calls `f_70000c0aa4` | I |
| `0x70000c0aa4` | reads `+0x170`/`+0x148`/`+0x192` and calls `f_700146a85c`, `f_7001442e18` | I |
| `0x70000c0e04` | empty stub that returns immediately | H |
| `0x70000c0e10` | returns early when [`0x700227e8d8`] set, else rebuilds `0x660` state | I |
| `0x70000c1230` | packs a two-field record, collects matching listeners into caller buffer | I |
| `0x70000c12d0` | handles event `0x289`: reads `0x700227e8f0`/`0x8e8`, tails `f_700055a810` | I |
| `0x70000c13e0` | packs record type 3 and walks the `0x660` and `0x1e8` tables | I |
| `0x70000c1890` | searches the `+0x8` array (count `+0x28`) for `x1`, returns -1.0f | I |
| `0x70000c190c` | resolves [this`+0x18`]+index via `f_70001b202c`, then calls `f_70000c19d0` | I |
| `0x70000c19d0` | clears `[x1+0x28]`, evaluates `[x0+0x60]` weights, calls `f_70000beef0` | I |
| `0x70000c1c60` | compares a timer against `0x44770000` and `0x461c0000` constants | I |
| `0x70000c1f5c` | shifts a bitmask from `[x0+0x30]`+0 by bit index, calls `f_70002179d0` | I |
| `0x70000c22d0` | tests bytes `+0x32c`/`+0x32d` of `[x0+0x70]`, calls `f_70013f7280` | I |
| `0x70000c2490` | updates `+0x300`/`+0x358` timing fields via `f_70001b202c`, `f_700017fa50` | I |
| `0x70000c28f0` | memsets a work record then calls `f_70000c2d48`, `f_70000c0e10`, `f_70000c2c14` | C |
| `0x70000c2bf0` | tail `f_70002056d0` with this`+0x1c8` after `f_7000d1cd98` | I |
| `0x70000c2c14` | guards on [this`+0x60`], calls `f_70003497ac` then `f_70000c22d0`, `f_70000c2490` | I |
| `0x70000c2d40` | float getter: returns the value at `+0x58` of the object in `x0`; 52 callers | I |
| `0x70000c2d48` | zeros 16 bytes then fills `+0xc`/`+0x10` from `f_70001b20fc` | I |
| `0x70000c2edc` | clamps index `x1` against the `+0x28` count, returns array element | I |
| `0x70000c2f60` | searches the `+0x8` array for `x1`, returns 991.0f when absent | I |
| `0x70000c2ff0` | searches the `+0x8` array for `x1`, returns -1.0f when absent | I |
| `0x70000c3070` | searches the `+0x8` array for `x1`, returns 991.0f when absent | I |
| `0x70000c3100` | writes -1.0f at `x1` then searches the `+0x8` array | I |
| `0x70000c31c8` | allocates `0x1f8` bytes, calls `f_70000c577c`, sets fields, tail `f_70005e6830` | C |
| `0x70000c3318` | frees and clears global `0x7002b13f10`, tail `f_70005e69d0` | C |
| `0x70000c338c` | copies `0x170` bytes, clears `+0x1f1`, calls `f_70000c28f0` | C |
| `0x70000c348c` | clears `+0x1f1` and resets `0x8e0`/`0x8e8`/`0x8f0` to -1.0f | I |
| `0x70000c34dc` | calls `f_700055a810`(1) then resets the `0x70022b0440` record | I |
| `0x70000c3530` | packs `x2` into a record, filters `+0x1c8` listeners, calls `f_70002179f0` | I |
| `0x70000c36e0` | packs args into a record, collects matching listeners into caller buffer | I |
| `0x70000c3780` | clamps two args to 0..7, returns listener matching record type 2 | I |
| `0x70000c38a0` | packs record type 3, filters `+0x1c8` listeners, calls `f_700032be6c` | I |
| `0x70000c3a00` | packs record type 3, filters `+0x1c8` listeners, calls `f_700032be98` | I |
| `0x70000c3b60` | gated on `0x7003aeb818+0x18` <= 2, dispatches on `[x20+0x300]` bits | I |
| `0x70000c41a0` | packs a type 3 record, filters listeners, calls `f_7000329ebc` | I |
| `0x70000c4290` | packs record type 3, filters `+0x1c8` listeners, calls `f_700032be6c` | I |
| `0x70000c43f0` | builds a filter record from `x1`, collects matching listeners | I |
| `0x70000c44b0` | clamps `x1` to 7, filters listeners, returns a compare flag | I |
| `0x70000c4580` | clamps `x1` to 7, packs record, filters listeners, returns match | I |
| `0x70000c4650` | packs record type 3, collects matching listeners, returns match count | I |
| `0x70000c4720` | packs record type `0x10`, collects matching listeners up to 4 | I |
| `0x70000c47f0` | packs record type 3, filters `+0x1c8` listeners, calls `f_700032a218` | I |
| `0x70000c4940` | packs record type 3, filters `+0x1c8` listeners, calls `f_700032a218` | I |
| `0x70000c4a90` | packs record type 3, filters listeners, calls `f_700032be6c` five times | I |
| `0x70000c51a4` | stores `x1` at object+0 then calls `f_70000c51c0` | I |
| `0x70000c51c0` | updates analyzer state, reads count `+0x74`, calls `f_7000329ecc` | I |
| `0x70000c5390` | wrapper: calls `f_70000c51c0` then `f_70005e6b40` | I |
| `0x70000c544c` | tests flags at `[x0]`, frees object via tail free | C |
| `0x70000c5520` | deleting destructor for the small analyzer object: tail to operator delete | C |
| `0x70000c5524` | vtable slot 2 factory: allocates `0x10` bytes, calls `f_70000c190c` | I |
| `0x70000c5558` | copies the object header into the out slot at `x1`: writes the vtable at `+0x628` and the `+0x8` handle | I |
| `0x70000c5570` | empty function, 5 lines / 4 bytes: prologue and return only | I |
| `0x70000c5574` | deleting destructor: tail to `f_70005b19d0` (operator delete) | C |
| `0x70000c5578` | indexes the `0x70`-byte-stride entry array by the id at `x1`, calls `f_70000c190c` and returns 1 | I |
| `0x70000c566c` | requests size `0x141` with flag 6 from `f_70005e6830` | I |
| `0x70000c5700` | requests `0x141` and `0x11d` blocks from `f_70005e69d0` | I |
| `0x70000c577c` | installs a vtable/handler pointer: stores `x8 + 0x168` into the object at `x0`; one trap site | I |
| `0x70000c5790` | copies `0x170` bytes to result`+0x168` after `f_70000bb658` | C |
| `0x70000c57cc` | operator new `0x90`, stores field `+0x10` and clears `+0x40` | I |
| `0x70000c5834` | zeroes `+0x8`/`+0x10`/`+0x14`/`+0x1c`/`+0x40` and writes two words at `[x8+0x8]` | I |
| `0x70000c586c` | destructor: frees pointer at object+0 when non-null | C |
| `0x70000c587c` | calls `f_70002803f0` and stores result at `+0x8` | I |
| `0x70000c58d0` | reanalyses pitch: `f_70000b706c`/b70c4/c5bd8, sets `+0x38` | I |
| `0x70000c5bd8` | reads `+0xa0` object and its `+0x118`, scores via `f_70000c9b7c` | I |
| `0x70000c5d0c` | stores rotated count at `+0x30` after `f_70000a8310` | I |
| `0x70000c5f88` | pitch re-analysis branch with base `+0x818`, calls `f_70000bd358` | I |
| `0x70000c6124` | large analyzer update with float compares, calls `f_70001520bc` | I |
| `0x70000c6ba4` | returns float at `+0x9c` of the `+0x7d0` record | I |
| `0x70000c6c1c` | returns float at `+0x1c` of the `+0x7d0` record | I |
| `0x70000c6c94` | predicate: `f_7000280404` then `f_70000aa6c0` after `f_70002803f0` | I |
| `0x70000c6cf8` | compares float at `+0xc` with zero, calls `f_70000a7360` | I |
| `0x70000c6e5c` | returns `+0x8` count when `f_70000a7360` and `f_70000a7870` pass | I |
| `0x70000c6f08` | sets state word at `+0x8` to 9 | I |
| `0x70000c6f20` | re-analyses the current pitch for the AI batter: gathers the `+0x98`/`+0x6a8` state and re-runs the a... | C |
| `0x70000c728c` | advances word at `+0x8` and tests float at table `+0x28` | I |
| `0x70000c72c4` | converts `+0x2c` float pair using constant `0x3f000000` | I |
| `0x70000c73c4` | normalises floats to 0.5 baseline, returns three floats | I |
| `0x70000c75cc` | mode-1 predicate over `f_70000c76e4`/c79c4 with c7fd0 fallback | I |
| `0x70000c76e4` | classifies by byte `+0x10` and word `+0x4` against constants | I |
| `0x70000c79c4` | threshold path from floats at `+0x1c`, gated by byte `+0x10` | I |
| `0x70000c7fd0` | mirror of c79c4: float pair at `+0x1c` when `+0x10` zero | I |
| `0x70000c8618` | dispatches on byte `x1` up to 9, calls `f_7000d1e798` | I |
| `0x70000c89d8` | reads pointer at `+0x130` and forwards to `f_70000c8a40` | I |
| `0x70000c8a40` | compacts an array with memmove, calls `f_70000bba44`/bb9c4 | I |
| `0x70000c9430` | scales floats to int then calls `f_7000d1e7b8` | I |
| `0x70000c9b7c` | max of two floats, then two loads at `+0x8` | I |
| `0x70000c9f88` | two-level getter: returns the word at `+0x8` of the object reached through the `+0x8` pointer; 99 cal... | I |
| `0x70000c9f94` | pitcher sanity assert `f_70000d5c38`, stores float at `+0x5c` | C |
| `0x70000ca3c0` | returns floats gated on byte `+0x1e` of the `+0x78` object | I |
| `0x70000ca4ec` | pitch-reanalysis driver: `+0x728` object to `f_7000d1f640` | I |
| `0x70000cb970` | float comparison passing through `f_70018c1360` and `f_70018c1870` | I |
| `0x70000cc1d8` | compares value from `+0x38` and calls `f_70018c1870` | I |
| `0x70000cc4bc` | zeros a `0x198`-byte struct then clears `+0x158` | C |
| `0x70000cc6f0` | AI pitch decision: ccb68, cd1ec, cd570 then choice log | C |
| `0x70000ccb68` | scores candidate pitches via `f_70000a8220` and compares weights | I |
| `0x70000cd1ec` | computes pitchout chance, logs {`PITCHING`-`PITCHOUTCHANCE`} | C |
| `0x70000cd570` | reads `+0xb8` and `+0x120`, loads float at `+0xfc` | I |
| `0x70000cd760` | AI choice routine: scores and picks the AI batter's action and logs the pick with the "... | C |
| `0x70000cf634` | pitch-selection switchboard calling six sub-scorers | I |
| `0x70000cffd8` | clamps score against -6.0, calls `f_700168850c` | I |
| `0x70000d0934` | `Weight2Chance`: sinf/cosf maths with assert on bad weights | C |
| `0x70000d10c8` | chance estimate from float compare chains, returns four floats | I |
| `0x70000d13b4` | gates on word `+0x354` then sinf/cosf angle maths | I |
| `0x70000d15bc` | large decision routine calling `f_70000d95b4` and `f_70000d605c` | I |
| `0x70000d2584` | setup then tail call to chance estimator `f_70000d10c8` | I |
| `0x70000d29c0` | chance-estimate alert: evaluates the pitch odds, prints the "`Bma: ChanceEstimate alert.`" debug... | C |
| `0x70000d306c` | stores `f_70000d10c8` result at `+0x35c` | I |
| `0x70000d3368` | large AI routine loading `0x3eaa0000`, calls `f_70001db950` | I |
| `0x70000d40e0` | reads `+0x78` then calls `f_70018881c0` and `f_70018c1360` | I |
| `0x70000d4510` | ASTC texture codec routine (the block encode/decode loop); library code, not game logic | C |
| `0x70000d46ac` | computes the pitchout-vs-squeeze chance and logs it with "... | C |
| `0x70000d48cc` | pitcher-state check through assert `f_70000d5c38` | C |
| `0x70000d4c34` | sets flag byte `+0x64` when `f_70000d4c64` returns true | I |
| `0x70000d4c64` | reads `+0x120` and `+0x38`, calls `f_70000d6c3c` | I |
| `0x70000d4f3c` | `Weight2Chance`(): weighted random choice over the supplied weights, with a virtual assert when the... | C |
| `0x70000d5c38` | reports a pitcher-logic virtual assert through puts, then continues the analyzer's weighted choice | C |
| `0x70000d605c` | pitcher assert path then float maths | C |
| `0x70000d6440` | combines `f_7000329c24` results, calls `f_70000a8310` and `f_70000b4430` | I |
| `0x70000d6914` | reads `+0x120`, adds 7 before float compare, calls `f_70000d6c3c` | I |
| `0x70000d6c3c` | logs state with puts and returns a boolean flag | C |
| `0x70000d6e30` | summary computation over `f_7000329c24` and `f_700032acd0` | I |
| `0x70000d71dc` | reads `+0xa0` and calls `f_7000d1cd78` | I |
| `0x70000d74c0` | builds and prints a message: memmove then puts | C |
| `0x70000d7db0` | detects a big patience pattern in the batter's pitches, prints it, and tails puts | C |
| `0x70000d8c70` | checks counter `+0x1910` against 1 then computes floats | I |
| `0x70000d8e70` | indexes a table by `x1` and reads fields, no calls | I |
| `0x70000d9410` | reads table `+0x1940[x1]`, returns rounded 1 or 2 | I |
| `0x70000d9570` | clamps table value at -0.5 for index `x1` up to 4 | I |
| `0x70000d95b4` | returns four floats for index `x2` when up to 4 | I |
| `0x70000d9770` | takes max of floats then calls `f_70000d9a30` | I |
| `0x70000d9a30` | resumed continuation: dispatches on `pc` then float compares | I |
| `0x70000da0f0` | vtable slot 2 predicate: bails when `f_7000239014` is true, else dispatches the virtual at `+0x148` a... | I |
| `0x70000da194` | virtual working-ring handler: gates on byte `+0xac` of the object at `[x0+0x10]` and runs the ring an... | C |
| `0x70000da7e8` | returns whether word `+0xc` equals 10, gated on `+0x10` | I |
| `0x70000da8a4` | tests word `+0xbc` against 31 and 33 | I |
| `0x70000da9d4` | zero-fills `0xc361` bytes via `f_7001443f10`, stores pointer at `+0x1e0` | I |
| `0x70000daba0` | takes min/abs of `+0x104` and `+0x108` then `f_70014697cc` | I |
| `0x70000dac48` | getter: returns 1 when the `+0x1c` state field of the object equals 3 | I |
| `0x70000dac58` | slot 20: resolves the play object through `f_7000d1f640` and runs its teardown path `f_70000ece80` | I |
| `0x70000dad14` | slot 9: 417-line builder of the working-ring state that ends in a call to `f_70005e6b40` | I |
| `0x70000db300` | calls `f_70011a0300`/60/38 then sets `+0x1c` | I |
| `0x70000db3fc` | slot 10: seeds the `+0x13c` float (0.149) and the ball-approach timing on the play sub-object | I |
| `0x70000db54c` | slot 11: recomputes the `+0x1c` state field and re-enters the branch when it becomes 1 | I |
| `0x70000dbc98` | reads `+0x128` and calls `f_7000d1f640` and `f_7000d1cd78` | I |
| `0x70000dbf54` | uses `f_7000238ef4` then calls `f_700181a6bc` | I |
| `0x70000dc414` | classifies the batted ball as `Catch`, `Hot-Shot` or `Shorthop` for the play analyzer | C |
| `0x70000dc528` | resets five state words from `+0x13c` to `+0x150` | I |
| `0x70000dc540` | reads `+0x728` pointer and returns a two-word result | I |
| `0x70000dc68c` | indexes a table at `+0x8` by count `+0xa8` | I |
| `0x70000dc6b0` | builds the `Fielding_QTE` record with `plate_appearance_id` and `Fail`/`Pass`, copying it with me... | C |
| `0x70000dcbb8` | virtual update gated on byte `+0xac`, tails `f_70000dcd78` | I |
| `0x70000dccec` | empty stub, 5 lines: prologue and return only (vtable slot 20) | I |
| `0x70000dccf0` | virtual update gated on byte `+0xac` of the object at `[x0+0x10]`: returns 0, or tails `f_70000dcd78` | I |
| `0x70000dcd78` | event handler: `+0x728` object then `f_700146f320` | I |
| `0x70000dced4` | predicate: returns 1 when the `+0x160` field of the sub-object at `[x0+0x10]` is non-zero | I |
| `0x70000dcee8` | slot 9: resolves the `+0x660` sub-object, stores the result at `+0x20` and configures the play | I |
| `0x70000dd128` | slot 10: seeds the `+0x130` float (0.149) and resets the input window for this action | I |
| `0x70000dd240` | allocates `0xa0` via `f_7000238ef4` and reads `+0xb4` | I |
| `0x70000dd3ec` | slot 11: loads `+0x130`/`+0x134` into the throw vectors and hands off to the swim-move QTE setup f_70... | I |
| `0x70000dd488` | `SwimMoveQTE` play record: writes `+0x160`/`+0x164` and stores `target_base`, `runner_player_id`,... | C |
| `0x70000ddae4` | queues an event on `+0x128` object via `f_70013f9b44` | I |
| `0x70000ddcb8` | forwards to `+0x128` object, calls `f_70001b20fc` | I |
| `0x70000dddd4` | tests `f_70000ddf80`/ddff0 then calls `f_70001b20fc` | I |
| `0x70000ddf80` | predicate: `+0x148` record has type 0 and non-null `+0x10` | I |
| `0x70000ddff0` | predicate: `+0x148` record has type 4 and non-null `+0x10` | I |
| `0x70000de058` | reads `+0x8` and posts via `f_7000143cc88` | I |
| `0x70000de290` | checks word `+0xbc` in 39..40 then `+0x1c` equals 4 | I |
| `0x70000de2ec` | slot 6 update: gates on `f_70000b6808` and runs the dive/catch check `f_70000de058` | I |
| `0x70000de4d8` | getter: returns 1 when the `+0x1c` state field equals 4 | I |
| `0x70000de4e8` | virtual slot 9 handler calling `f_70001b219c` and `f_70000db300` | I |
| `0x70000de718` | slot 10: creates a `0x84`-byte object through `f_70005e6b40` from the `+0x760` state block | I |
| `0x70000de770` | slot 11: recomputes the dive timing and reissues the animation via `f_70000de950` and `f_70000deb00` | I |
| `0x70000de950` | reads `+0x10`, calls `f_700181a6bc` and `f_700013f00ac` | I |
| `0x70000deb00` | sets phase word `+0x1c` to 2 then calls `f_70000dc6b0` | I |
| `0x70000dec88` | Catcher-Cutoff slot 7 predicate: true when the `+0x160` field of the play sub-object is non-zero | C |
| `0x70000dec9c` | slot 9: fetches the cutoff throw target via `f_70016703f0`/`f_700166fe20` and queues the throw with -... | I |
| `0x70000dee1c` | slot 10: sets the `+0x130` float to 0.149 and starts the cutoff approach through `f_70005e6b40` | I |
| `0x70000def34` | slot 11: loads `+0x130`/`+0x134` and starts the cutoff throw animation (goto L_70000df068 with `x9` = 1) | I |
| `0x70000df070` | Catcher-Cutoff virtual update: gated on `+0xac`, returns 1 when the throw evaluation through f_7001... | C |
| `0x70000df11c` | Catcher Cutoff trigger: stores the request at `+0x160` and the old `+0xa8` at `+0x164`, then calls f_70... | C |
| `0x70000df1d4` | Corner-Cutoff virtual update gated on `+0xac`; returns 1 when its throw check succeeds | C |
| `0x70000df280` | Corner Cutoff trigger: writes `+0x160`/`+0x164` and calls the fielding-QTE builder `f_70000dc6b0` | C |
| `0x70000df330` | player-controlled fielding update: reads the Button Combo/Analog input and runs the throw QTE | C |
| `0x70000df5e4` | sign-extends low halfword of `x1`, compares with `0x73` | I |
| `0x70000df67c` | slot 9: resolves the runner via `f_7000d1f640` and runs the throw sequence `f_70000b4200`/`f_70000b6bdc` | I |
| `0x70000dfa04` | slot 10: resets the input block `+0xc8`..`+0x128` and copies a 16-byte stamp from `+0x760` into `+0xcc` | I |
| `0x70000dfa44` | slot 11: advances the button-combo QTE step and fires its feedback through `f_70000dffa0`/`f_70000dfdc0` | I |
| `0x70000dfdc0` | reads `+0x10` and `+0x30` then calls `f_7000186eac` | I |
| `0x70000dffa0` | uses size `0xa5` via `f_7000238ef4` then `f_70000b6b84` | I |
| `0x70000e0188` | builds the `Button Combo`/`Analog` fielding record (`plate_appearance_id`, `position_id`,... | C |
| `0x70000e0e58` | string helper: strlen and memmove, buffer `0x2202` | C |
| `0x70000e0fdc` | slot 6 update: early-outs while `f_70000aa6c0` is true, else runs the base-running decision f_70002... | I |
| `0x70000e1158` | requests `0x194` through `f_70005e8834` then `f_70005e6b40` | I |
| `0x70000e11a8` | slot 9: abandons the steal when the runner sub-object's `+0x350` field is null | I |
| `0x70000e1260` | predicate: in state 3, returns 1 when the `+0x13c` float is at least 1.0 (steal window open) | I |
| `0x70000e128c` | slot 10: clears a byte of the `+0x6a8` block (`+0x1728`) and rebuilds its runtime state via `f_70005e6b40` | I |
| `0x70000e131c` | slot 11: the 609-line steal/bunt resolution that finishes by storing 1 into the `+0x1c` state field | I |
| `0x70000e1be0` | dispatches a throw cancel: logs thrower, target and original base, then posts event `0xf9` | C |
| `0x70000e1c84` | constructs: zeroes `+0x98`/`+0xac` then tails `f_70000e2268` | I |
| `0x70000e1d7c` | allocates `0x20` bytes and initialises sub-object via `f_70000c577c` | C |
| `0x70000e2268` | requests `0x38` and `0x54` blocks from `f_70005e6830` | I |
| `0x70000e238c` | resets `+0x10`/`+0x98`/`+0xc8` then dispatches vtable entry `+0x40` | I |
| `0x70000e25b8` | clears `[x8+0x720]` then calls `f_70000e277c` | I |
| `0x70000e277c` | requests `0x38`, `0x54`, `0x2b6` blocks from `f_70005e69d0` | I |
| `0x70000e2868` | copies `0xa0` bytes then calls `f_70000e238c` with `0x14` | C |
| `0x70000e28ac` | returns 0 for key -1 else reads count at `+0xa8` | I |
| `0x70000e298c` | bounds-checked table lookup at `+0x8` for `x1` up to 19 | I |
| `0x70000e29a8` | handles count `+0xa8`, special case 2, calls `f_700023978c` | I |
| `0x70000e31ac` | when count `+0xa8` is 1, calls `f_70001b0bec` | I |
| `0x70000e3204` | calls ddcb8/dddd4 then tails `f_70000b4720` with `+0xb4` | I |
| `0x70000e3298` | event dispatcher over ids `0x13e`..`0x224`: compares `x0` and jumps to one of 12 indirect calls (one ar... | I |
| `0x70000e3618` | virtual slot 3 answer that is always 0: no action reported for this class | I |
| `0x70000e3620` | virtual stub returning 0 (swim-move slot 4, 8-byte body) | I |
| `0x70000e3628` | virtual stub returning 0 for the working-ring class (slot 5) | I |
| `0x70000e3630` | setter: clears the byte flag at `+0x18` of the working-ring object | I |
| `0x70000e3638` | empty stub, 5 lines (vtable `0x7002170278` slot 9): prologue and return only | I |
| `0x70000e363c` | empty stub, 5 lines (vtable `0x7002170278` slot 10): prologue and return only | I |
| `0x70000e3640` | empty stub, 5 lines (vtable `0x7002170098` slot 11): prologue and return only | I |
| `0x70000e3644` | getter: returns the byte flag at `+0x18` of the working-ring object | I |
| `0x70000e364c` | virtual stub returning 0 (working-ring slot 13, 8-byte body) | I |
| `0x70000e3654` | virtual stub returning 0 (swim-move slot 14, 8-byte body) | I |
| `0x70000e365c` | virtual stub returning 0 (swim-move slot 15, 8-byte body) | I |
| `0x70000e3664` | virtual stub returning 0 (working-ring slot 16, 8-byte body) | I |
| `0x70000e366c` | virtual stub returning 0 (working-ring slot 17, 8-byte body) | I |
| `0x70000e3674` | deleting destructor for the working-ring class: tails operator delete (free) | C |
| `0x70000e3678` | slot 3: checks ability `0x70` of the `+0x128` state and returns the `+0x58` sub-object through `f_70000b`... | I |
| `0x70000e36cc` | tail thunk: forwards straight to `f_70000a7fa0` without touching the arguments | I |
| `0x70000e36d0` | constant virtual: returns 1 (working-ring slot 14, the is-active answer) | I |
| `0x70000e36d8` | constant virtual: returns 1 (working-ring slot 15) | I |
| `0x70000e36e0` | returns the float constant 2.0 (`0x40000000`) from working-ring slot 18 | I |
| `0x70000e36e8` | returns {byte `+0x3d` == 0 as float, 5.0}: the blend parameters of this action | I |
| `0x70000e3700` | deleting destructor (vtable `0x700216f758` slot 1): tails operator delete | C |
| `0x70000e3704` | slot 2: returns 1 when `f_70000b6700` accepts the `+0x58` object, otherwise tails `f_70000b6758` | I |
| `0x70000e3740` | deleting destructor (vtable `0x700216f810` slot 1): tails operator delete | C |
| `0x70000e3744` | constant virtual: returns 1 (swim-move slot 3) | I |
| `0x70000e374c` | deleting destructor (vtable `0x700216f8b0` slot 1): tails operator delete | C |
| `0x70000e3750` | constant virtual: returns 1 (vtable `0x700216f8b0` slot 3) | I |
| `0x70000e3758` | constant virtual: returns 1 (vtable `0x700216f8b0` slot 16) | I |
| `0x70000e3760` | constant virtual: returns 1 (Catcher-Cutoff slot 3) | C |
| `0x70000e3768` | constant virtual: returns 1 (Catcher-Cutoff slot 16) | C |
| `0x70000e3770` | deleting destructor for the Catcher-Cutoff class: tails operator delete | C |
| `0x70000e3774` | deleting destructor for the Corner-Cutoff class: tails operator delete | C |
| `0x70000e3778` | deleting destructor for the button-combo class: tails operator delete | C |
| `0x70000e377c` | slot 3: tests byte `0xb4` of the `+0x728` state and forwards to `f_70000b6b84` when the check fails | I |
| `0x70000e37c4` | getter: returns 1 when the `+0x1c` state field equals 3 | I |
| `0x70000e37d4` | constant virtual: returns 1 (button-combo slot 13) | I |
| `0x70000e37dc` | constant virtual: returns 1 (button-combo slot 16) | I |
| `0x70000e37e4` | empty stub, 5 lines (working-ring vtable slot 0): prologue and return only | I |
| `0x70000e37e8` | deleting destructor (vtable `0x700216fb40` slot 1): tails operator delete | C |
| `0x70000e37ec` | tail thunk: passes byte `0xb4` of the `+0x728` state to `f_70000b4720` | I |
| `0x70000e3800` | constant virtual: returns 1 (vtable `0x700216fb40` slot 4) | I |
| `0x70000e3808` | constant virtual: returns 1 (vtable `0x700216fb40` slot 5) | I |
| `0x70000e3810` | guards byte `+0x10` then calls `f_700000e650` with `+0x73b` | I |
| `0x70000e3894` | cold-path throw helper: raises `std::string` length_error through `f_700000e650` for the container at... | C |
| `0x70000e38a8` | string append: memmove then tail `f_70000e39f4` | C |
| `0x70000e39f4` | string insert: length `x8`-`x1` then tail `f_70000e3b50` | C |
| `0x70000e3b50` | string assign or compare by length then `f_70000e3c74` | C |
| `0x70000e3c74` | string storage release: tagged pointer then operator delete | C |
| `0x70000e3d94` | deleting destructor (vtable `0x700216fbe0` slot 1): tails operator delete | C |
| `0x70000e3d98` | constant virtual: returns 1 (vtable `0x700216fbe0` slot 3) | I |
| `0x70000e3da0` | constant virtual: returns 1 (vtable `0x700216fbe0` slot 4) | I |
| `0x70000e3da8` | slot 6: when the play state at `+0x300` is 1, builds the interaction through `f_70002803f0`/`f_700028b`... | I |
| `0x70000e3e74` | getter: returns 1 when the `+0x1c` state field equals 2 | I |
| `0x70000e3e84` | thunk: clears `+0x1c` then tail-dispatches the virtual at vtable`+0x58` of the object | I |
| `0x70000e3e94` | slot 10: seeds the `+0x13c` float (0.149) and queues its follow-up through `f_70005e6b40` | I |
| `0x70000e3f60` | virtual slot 11: computes rates, logs OFF IDFF RATE | C |
| `0x70000e4270` | deleting destructor (vtable `0x700216fc80` slot 1): tails operator delete | C |
| `0x70000e4274` | virtual stub returning 0 (vtable `0x700216fc80` slot 3) | I |
| `0x70000e427c` | slot 6: dispatches virtual `+0x68` on the `+0x128` object and runs the `f_70013f7280` branch when it re... | I |
| `0x70000e433c` | getter: returns 1 when the `+0x1c` state field equals 2 | I |
| `0x70000e434c` | slot 9: uses the `+0x28` timer, clears `+0x1c` and advances the sequence with the 0.988 constant | I |
| `0x70000e4484` | slot 10: clears `+0x174` plus the `+0xc8`..`+0x128` input block and copies a 16-byte stamp into `+0xcc` | I |
| `0x70000e44cc` | slot 11: advances the sequence through `f_70003488c8`/`f_7000348b04` and re-arms the `+0x1c` timing | I |
| `0x70000e4868` | constant virtual: returns 1 (vtable `0x700216fc80` slot 15) | I |
| `0x70000e4870` | constant virtual: returns 1 (vtable `0x700216fc80` slot 16) | I |
| `0x70000e4878` | getter: returns 1 when the `+0x1c` state field is 0 | I |
| `0x70000e4888` | dispatches on kind `+0x40` in 2..5, calls ebbb0/ecd10 | I |
| `0x70000e4a80` | animated path: `+0x28` object with sinf/cosf, calls `f_70001b0c44` | I |
| `0x70000e4bfc` | deleting destructor (vtable `0x700216fd20` slot 1): tails operator delete | C |
| `0x70000e4c00` | slot 2: returns 1 when ability `0x76` of the `+0x128` state is set | I |
| `0x70000e4c34` | slot 6: resolves the `+0x728` state and returns 1 when the play check `f_7000155194` passes | I |
| `0x70000e4ce4` | slot 7: returns the `+0x30c` value when the `+0x300` play state exceeds 3, otherwise 1 | I |
| `0x70000e4d2c` | slot 9: resets `+0x160` for the current action and stamps the `+0x13c` timing field | I |
| `0x70000e4dd8` | slot 10: seeds the `+0x13c` window with 0.149 and finishes through `f_70005e6b40` | I |
| `0x70000e4e64` | slot 11: subtracts the `+0xd50` x `+0x768` rate product from the `+0x1c` countdown and stores it back | I |
| `0x70000e4e90` | deleting destructor (vtable `0x700216fdc0` slot 1): tails operator delete | C |
| `0x70000e4e94` | virtual stub returning 0 (vtable `0x700216fdc0` slot 6) | I |
| `0x70000e4e9c` | slot 9: 235-line reaction update using `f_7000205698`/`f_70001b080c` that finishes in `f_70000b4200` | I |
| `0x70000e51f8` | slot 11: paired reaction update that ends in `f_70000dbf54`, with two indirect calls | I |
| `0x70000e54c4` | constant virtual: returns 1 (vtable `0x700216fdc0` slot 16) | I |
| `0x70000e54cc` | returns the float constant 4.0 (`0x40800000`) from vtable `0x700216fdc0` slot 18 | I |
| `0x70000e54d4` | returns {byte `+0x3d` == 0 as float, 4.0} from vtable `0x700216fdc0` slot 19 | I |
| `0x70000e54ec` | deleting destructor (vtable `0x700216fe78` slot 1): tails operator delete | C |
| `0x70000e54f0` | constant virtual: returns 1 (vtable `0x700216fe78` slot 3) | I |
| `0x70000e54f8` | slot 6: gated on `+0xac`, then decides the catch/throw through `f_70000b67b0` and `f_70013f8148` | I |
| `0x70000e5658` | slot 9: 700-byte reaction variant (play object via `f_7000205698`) finishing in `f_70000b4200` | I |
| `0x70000e5914` | slot 11: 752-byte reaction variant that ends in `f_70000dbf54` | I |
| `0x70000e5c04` | constant virtual: returns 1 (vtable `0x700216fe78` slot 16) | I |
| `0x70000e5c0c` | returns the float constant 5.0 (`0x40a00000`) from vtable `0x700216fe78` slot 18 | I |
| `0x70000e5c14` | returns {byte `+0x3d` == 0 as float, 5.0} from vtable `0x700216fe78` slot 19 | I |
| `0x70000e5c2c` | virtual stub returning 0 (vtable `0x700216fe78` slot 21) | I |
| `0x70000e5c34` | deleting destructor (vtable `0x700216ff38` slot 1): tails operator delete | C |
| `0x70000e5c38` | slot 6: gated on `+0xac`, drives `f_70000ddae4`/`f_70000dbc98` with the `+0x728` state | I |
| `0x70000e5d50` | returns the float constant 5.0 (`0x40a00000`) from vtable `0x700216ff38` slot 18 | I |
| `0x70000e5d58` | returns {byte `+0x3d` == 0 as float, 5.0} from vtable `0x700216ff38` slot 19 | I |
| `0x70000e5d70` | constant virtual: returns 1 (vtable `0x700216ff38` slot 21) | I |
| `0x70000e5d78` | deleting destructor (vtable `0x700216fff8` slot 1): tails operator delete | C |
| `0x70000e5d7c` | slot 2 thunk: forwards the `+0x58` sub-object to `f_70000b6860` | I |
| `0x70000e5d88` | slot 6: with `+0xac` clear, dispatches the `+0x728` object's virtual `+0x68` and runs `f_70002131a8`/f_70... | I |
| `0x70000e5e30` | getter: returns 1 when the `+0x1c` state field equals 4 | I |
| `0x70000e5e40` | slot 9: resolves the play object through `f_7000d1f640` and completes the action via `f_70001b0bec`/f... | I |
| `0x70000e5fbc` | slot 10: resets the `+0x144`/`+0x150` block and the `+0x13c` timestamp for the next pitch | I |
| `0x70000e6044` | slot 11: 1136-byte variant chaining `f_7000348a88`/`f_70003488c8` through the `+0x728` state | I |
| `0x70000e64b4` | constant virtual: returns 1 (vtable `0x700216fff8` slot 16) | I |
| `0x70000e64bc` | deleting destructor for the Pickoff class: tails operator delete | C |
| `0x70000e64c0` | Pickoff slot 3: checks ability `0x70` and returns the `+0x58` sub-object through `f_70000b79f0` | I |
| `0x70000e6514` | Pickoff slot 6: reads `+0x170` and consults `f_70002e2348`/`f_70002e8518` before firing the pickoff | I |
| `0x70000e65dc` | slot 7: tests the `+0x130` float against 1.2 and tails `f_700032c8c4` when the pickoff is live | I |
| `0x70000e664c` | slot 9: drives the `BulletTime` state through `f_7000329c5c` and queues its update with `f_70005e6b40` | C |
| `0x70000e6734` | Pickoff/`BulletTime` action: starts the bullet-time sequence with the `+0x130` timing (`f_70000e0e58`... | C |
| `0x70000e6968` | deleting destructor (vtable `0x7002170138` slot 1): tails operator delete | C |
| `0x70000e696c` | slot 3: returns 1 when ability `0x70` of the `+0x128` state is not zero | I |
| `0x70000e699c` | slot 6: pickoff attempt driven by `f_7000d1f75c` with the throw chain `f_700032acb4`/`f_700032c8c4` | I |
| `0x70000e6aa8` | slot 7: once the `+0x130` timer has run out and `+0x300` matches, tails `f_700032c8c4` | I |
| `0x70000e6b24` | slot 9: sets the throw timing constant 0.398 on the `+0x20` object and queues its creation | I |
| `0x70000e6c50` | slot 10: seeds the `+0x130` float (0.149) and resets the input window for the pickoff | I |
| `0x70000e6d28` | deleting destructor (vtable `0x70021701d8` slot 1): tails operator delete | C |
| `0x70000e6d2c` | constant virtual: returns 1 (vtable `0x70021701d8` slot 3) | I |
| `0x70000e6d34` | constant virtual: returns 1 (vtable `0x70021701d8` slot 4) | I |
| `0x70000e6d3c` | virtual stub returning 0 (vtable `0x70021701d8` slot 6) | I |
| `0x70000e6d44` | slot 7: negates the boolean returned by the `+0x60` virtual of the `f_70002e2348` object | I |
| `0x70000e6d78` | slot 9: sets up a 3.0-second (`0x40400000`) timer for the pickoff throw and queues its update | I |
| `0x70000e6e38` | slot 10: seeds `+0x13c` with 0.149 and finishes the pickoff kick-off through `f_70005e6b40` | I |
| `0x70000e6f04` | deleting destructor (vtable `0x7002170278` slot 1): tails operator delete | C |
| `0x70000e6f08` | constant virtual: returns 1 (vtable `0x7002170278` slot 3) | I |
| `0x70000e6f10` | constant virtual: returns 1 (vtable `0x7002170278` slot 4) | I |
| `0x70000e6f18` | slot 6: base-running decision that clears `+0x1c` and evaluates `f_7000d1fdec`/`f_7000d1e970` | I |
| `0x70000e717c` | getter: returns the byte flag at `+0x18` | I |
| `0x70000e7184` | clears the flag at `+0x18` and the five 8-byte fields `+0x2c`..`+0x4c` | I |
| `0x70000e71a4` | slot 11: runner-sent logic that dispatches to `f_70000e7478` when the `+0x20` pointer exists | I |
| `0x70000e7478` | builds the runner-sent play record: `plate_appearance_id`, `player_id`, `BASE_NULL`,... | C |
| `0x70000e7fe4` | deleting destructor (vtable `0x7002170318` slot 1): tails operator delete | C |
| `0x70000e7fe8` | constant virtual: returns 1 (vtable `0x7002170318` slot 3) | I |
| `0x70000e7ff0` | constant virtual: returns 1 (vtable `0x7002170318` slot 4) | I |
| `0x70000e7ff8` | slot 6: clears `+0x1c` and runs the base-running branch reached through `f_70000a7fa0` | I |
| `0x70000e81f0` | getter: returns 1 when the `+0x1c` state field equals 4 | I |
| `0x70000e8200` | slot 9: tests the two pointers at `+0x20`/`+0x30` and sets up the throw when both are clear | I |
| `0x70000e8358` | slot 11: large runner-sent scoring branch that posts id `0x1bc` through `f_70005e6b40` | I |
| `0x70000e8814` | state check comparing `+0xc` against table at `+0x9e8` | I |
| `0x70000e895c` | recursively walks a linked list (`x1` = `[x1]`) and calls `f_70015410b4` on each node; 117 callers | I |
| `0x70000e8a00` | compares strings with memcmp then calls `f_7000011b50` | C |
| `0x70000e8b90` | checks word `+0x300` of object at `+0x8` equals 1 | I |
| `0x70000e8c9c` | large handler dispatching on byte `+0x12` equal 7 | I |
| `0x70000e92d0` | lazy singleton init guarded by `__cxa_guard` | C |
| `0x70000e932c` | thunk: enters `f_70000eb578` with `x1` = 0; three trap sites sit after the tail | I |
| `0x70000e9340` | container rebuild: allocates via `MemAlign` `f_700055a820` | C |
| `0x70000eaf40` | array growth: count from `[x0+0x10]` minus `[x0]`, `MemAlign` | C |
| `0x70000eb020` | array growth then tail `f_70000eb0f8` | C |
| `0x70000eb0f8` | pool-backed container construction via `f_70000e9340` | C |
| `0x70000eb340` | lazy per-object cache at `+0xd08` with TLS pool | I |
| `0x70000eb3d8` | pool-backed construct reading `+0xa80` and `+0xa88` | I |
| `0x70000eb578` | replaces owned pointer at `[x0]` and frees the old | C |
| `0x70000eb630` | builds a `0x12` object and registers it at `+0x2f0` | I |
| `0x70000eb700` | teardown: unregisters four handlers then tails `f_70000eb3d8` | I |
| `0x70000eb730` | forwards `[x8+0xa90]` object to `f_70000f4c1c` | I |
| `0x70000eb750` | forwards `[x8+0xa90]` object to `f_70000f4c24` | I |
| `0x70000eb780` | forwarding thunk to `f_70000f7e00` (single caller `0x70001c2d80`) | I |
| `0x70000eb790` | accessor: `[x8+0x308]` into `f_70000f3c58` | I |
| `0x70000eb7a0` | accessor: `[x8+0x308]` into `f_70000f3c64` | I |
| `0x70000eb7b0` | accessor: `[x8+0x308]` into `f_70000f3c4c` | I |
| `0x70000eb7c0` | shifts args and forwards `[x8+0xa90]` to `f_70000f3f74` | I |
| `0x70000eb7e0` | null-safe lookup: key `+0x258` through `[x8+0x308]` | I |
| `0x70000eb830` | null-safe lookup: key `+0x258` through `[x8+0x308]` | I |
| `0x70000eb880` | null-safe lookup then `f_7000108164` | I |
| `0x70000eb8d0` | null-safe lookup, returns object`+0x658` | I |
| `0x70000eb930` | null-safe lookup, returns object`+0x658` | I |
| `0x70000eb990` | null-safe lookup returning 0 when absent | I |
| `0x70000eb9e0` | resolves `+0xa90` then reads field `+0x30` | I |
| `0x70000eba20` | resolves `+0xa90` then reads field `+0x30` | I |
| `0x70000eba80` | null-safe lookup then boolean via `f_70000eeca8` | I |
| `0x70000ebae0` | lookup then returns three floats at `+0x0`/`+0x8` | I |
| `0x70000ebb50` | null-safe lookup returning a value pair | I |
| `0x70000ebbb0` | null-safe lookup returning value and flag | I |
| `0x70000ebc10` | null-safe lookup for the user cutoff ring | I |
| `0x70000ebc60` | null-safe lookup: key `+0x258` through `[x8+0x308]` | I |
| `0x70000ebcb0` | null-safe lookup: key `+0x258` through `[x8+0x308]` | I |
| `0x70000ebd00` | null-safe lookup: key `+0x258` through `[x8+0x308]` | I |
| `0x70000ebd50` | resolves `+0xa90` then tails `f_7000106f40` | I |
| `0x70000ebd90` | null-safe lookup: key `+0x258` through `[x8+0x308]` | I |
| `0x70000ebde0` | null-safe lookup: key `+0x258` through `[x8+0x308]` | I |
| `0x70000ebe30` | null-safe lookup: key `+0x258` through `[x8+0x308]` | I |
| `0x70000ebe80` | accessor: `[x8+0x308]` into `f_70000f3c70` | I |
| `0x70000ebe90` | clears intervals and logs `ClearIntervals` through `f_70001065e8` | C |
| `0x70000ebfc0` | forwarding thunk to `f_70000f7d70` | I |
| `0x70000ebfd0` | forwarding thunk to `f_70000f7d70` (caller `0x7000a45fdc`) | I |
| `0x70000ebfe0` | shifts args and forwards `[x8+0xa90]` to `f_70000f3d80` | I |
| `0x70000ec000` | null-safe lookup then tails `f_70001070b0` | I |
| `0x70000ec040` | null-safe lookup then tails `f_70001070d0` with 0 | I |
| `0x70000ec080` | null-safe lookup then tails `f_700010711c` | I |
| `0x70000ec0c0` | forwards `[x8+0xa90]` object to `f_70000f3e50` | I |
| `0x70000ec0e0` | forwards `[x8+0xa90]` object to `f_70000f3ee0` | I |
| `0x70000ec100` | forwards `[x8+0xa90]` object to `f_70000f4030` | I |
| `0x70000ec120` | null-safe lookup then tails `f_70014086e4` | I |
| `0x70000ec170` | interval bookkeeping via `f_7000106314` and `f_700010638c` | I |
| `0x70000ec300` | resolves `+0xa90` and updates intervals with `f_700010638c` | I |
| `0x70000ec4a0` | calls `f_70000ec300` and `f_7000106314`, then `f_70000ec660` | I |
| `0x70000ec660` | resolves lookup then reads `+0x28` and calls `f_7000107128` | I |
| `0x70000ec73c` | predicate on `+0x300` equal 1 and `+0x310` equal 2 | I |
| `0x70000ec810` | resolves `+0xa90` and calls `f_70000ec300` | I |
| `0x70000ec8c0` | empty body: no reads, writes or calls listed | H |
| `0x70000ec8d0` | null-safe lookup returning a float | I |
| `0x70000ec920` | accessor: `[x8+0x308]` into `f_70000f45c0` | I |
| `0x70000ec930` | calls `f_70001074a0` then logs `UpdateClient` | C |
| `0x70000ec990` | lookup then reads `+0x18` and calls `f_7000106c04` | I |
| `0x70000ec9e0` | reads float at `[x0+0x28]+0x8` and compares | I |
| `0x70000eca30` | resolves `+0xa90` then tails `f_7000106c74` | I |
| `0x70000eca60` | null-safe lookup: key `+0x258` through `[x8+0x308]` | I |
| `0x70000ecab0` | null-safe lookup: key `+0x258` through `[x8+0x308]` | I |
| `0x70000ecb00` | null-safe lookup: key `+0x258` through `[x8+0x308]` | I |
| `0x70000ecb50` | null-safe lookup, `x1` kept for the `f_70000f3c78` call | I |
| `0x70000ecba0` | null-safe lookup, `x1` kept for the `f_70000f3c78` call | I |
| `0x70000ecbf0` | null-safe lookup, `x1` kept for the `f_70000f3c78` call | I |
| `0x70000ecc40` | null-safe lookup, `x1` kept for the `f_70000f3c78` call | I |
| `0x70000ecc90` | null-safe lookup returning value and flag | I |
| `0x70000eccd0` | null-safe lookup returning value only | I |
| `0x70000ecd10` | null-safe lookup then `f_7000137d80`/`f_70001380f0`, boolean | I |
| `0x70000ecdc0` | null-safe lookup then `f_700013c978`, returns 0 | I |
| `0x70000ece20` | null-safe lookup then calls `f_700010b020` with `x1` | I |
| `0x70000ece80` | null-safe lookup then `f_700010b320` returning two floats | I |
| `0x70000ecf00` | null-safe lookup then `f_700013cea0`, returns 0 | I |
| `0x70000ecf70` | null-safe lookup then `f_700013c410`, returns 0 | I |
| `0x70000ecfd0` | null-safe lookup then `f_700013cb80` computes a value | I |
| `0x70000ed028` | `std::vector` cold path: throws length_error through `f_700000e650` for the container at `+0x4c0` | C |
| `0x70000ed03c` | constructs container: calls `f_700010a514` then tails `f_70000ed16c` and `f_70000ed180` | I |
| `0x70000ed158` | `std::vector` cold path (second site): length_error through `f_700000e650` for the container at `+0x4c0` | C |
| `0x70000ed16c` | `std::vector` cold path (third site): length_error through `f_700000e650` for the container at `+0x4c0` | C |
| `0x70000ed180` | allocates analyser object then initialises it via `f_70000ef398` | I |
| `0x70000ed240` | allocates analyser object then initialises it via `f_700010b584` | I |
| `0x70000ed300` | allocates analyser object then initialises it via `f_700013ea90` | I |
| `0x70000ed3c0` | allocates analyser object then initialises it via `f_70001130a4` | I |
| `0x70000ed480` | allocates analyser object then initialises it via `f_70001371cc` | I |
| `0x70000ed540` | allocates analyser object then initialises it via `f_7000137b5c` | I |
| `0x70000ed600` | allocates analyser object then initialises it via `f_7000137be0` | I |
| `0x70000ed6c0` | allocates via operator new, builds with `f_70000f8184`, then frees | I |
| `0x70000ed7a4` | empty vtable slot 0 of the interval-refresh client ("pClient->NeedsRefresh = %d, nIntervals = %d") | C |
| `0x70000ed7a8` | deleting destructor of the interval-refresh client: tails operator delete | C |
| `0x70000ed7ac` | empty stub, 5 lines (interval-refresh client slot 2): prologue and return only | I |
| `0x70000ed7b0` | constant virtual: returns 0 (interval-refresh client slot 3) | I |
| `0x70000ed7b8` | constant virtual: returns 0 (interval-refresh client slot 4) | I |
| `0x70000ed7c0` | virtual stub returning 0 (interval-refresh client slot 6) | I |
| `0x70000ed7c8` | empty stub, 5 lines (interval-refresh client slot 7) | I |
| `0x70000ed7cc` | empty stub, 5 lines (interval-refresh client slot 8) | I |
| `0x70000ed7d0` | empty stub, 5 lines (interval-refresh client slot 9) | I |
| `0x70000ed7d4` | empty stub, 5 lines (interval-refresh client slot 14) | I |
| `0x70000ed7d8` | deleting destructor with one unreachable trap site: tails operator delete | C |
| `0x70000ed7e0` | allocates analyser object then initialises it via `f_700010ad18` | I |
| `0x70000ed8a0` | allocates analyser object then initialises it via `f_70000f3698` | I |
| `0x70000ed960` | allocates analyser object then initialises it via `f_700010b584` | I |
| `0x70000eda50` | allocates analyser object then initialises it via `f_70000f8184` | I |
| `0x70000edb40` | allocates analyser object then initialises it via `f_70000f5f70` | I |
| `0x70000edc00` | allocates analyser object then initialises it via `f_70000f59f4` | I |
| `0x70000edcc0` | allocates analyser object then initialises it via `f_70000f62fc` | I |
| `0x70000edd80` | allocates analyser object then initialises it via `f_70000f5838` | I |
| `0x70000ede40` | allocates analyser object then initialises it via `f_70000f5e48` | I |
| `0x70000edf00` | allocates analyser object then initialises it via `f_70000f6134` | I |
| `0x70000edfc0` | allocates analyser object then initialises it via `f_70000f6218` | I |
| `0x70000ee080` | allocates analyser object then initialises it via `f_70000f5754` | I |
| `0x70000ee140` | allocates analyser object then initialises it via `f_70000f5da4` | I |
| `0x70000ee200` | allocates analyser object then initialises it via `f_70000f6410` | I |
| `0x70000ee2c0` | allocates analyser object then initialises it via `f_70000f598c` | I |
| `0x70000ee380` | allocates analyser object then initialises it via `f_70000f560c` | I |
| `0x70000ee440` | allocates object, constructs via `f_70000f53c8`, then frees twice | I |
| `0x70000ee520` | empty stub, 5 lines (vtable `0x70021704d8` slot 0): prologue and return only | I |
| `0x70000ee524` | deleting destructor (vtable `0x70021704d8` slot 1): tails operator delete | C |
| `0x70000ee528` | empty stub, 5 lines (vtable `0x70021704d8` slot 3) | I |
| `0x70000ee52c` | empty stub, 5 lines (vtable `0x7002170510` slot 0; its slot 2 is the constructor) | I |
| `0x70000ee530` | deleting destructor (vtable `0x7002170510` slot 1): tails operator delete | C |
| `0x70000ee534` | vtable slot 2 ctor: operator new(`0x10`), then tail `f_700010a644` | I |
| `0x70000ee56c` | fills a two-pointer pair: &this[`0x510`] into `x1`[0] and this->`+0x8` into `x1`[8] (iterator accessor) | I |
| `0x70000ee588` | empty stub, 5 lines (vtable `0x7002170510` slot 4) | I |
| `0x70000ee58c` | deleting destructor (vtable `0x7002170510` slot 5): tails operator delete | C |
| `0x70000ee590` | invoker thunk: loads the callable at `x0+0x8` and tail-dispatches it with `x0` = `x1`[0] (`std::function`... | I |
| `0x70000ee5a0` | operator new path: takes `0x18` bytes from the thread-local g_currentMemoryPool, then tails f_70001... | C |
| `0x70000ee7a0` | stores source pointer, copies `+0x18`/`+0x20`, then `f_70000ee85c` and `f_70000eeac0` | I |
| `0x70000ee85c` | walks container at `+0x0`/`+0x10`, calling `f_700165b6d8` and `f_700165c708` | I |
| `0x70000eeac0` | walks list from `+0x10`, appending via `f_700166d3c0` | I |
| `0x70000eeca8` | adopts handle `x1` and copies its `+0x18`/`+0x20` fields, else zeroes | I |
| `0x70000eed20` | rebuilds list via `f_70000eef50` and `f_70000ee7a0` when `+0x20` set | I |
| `0x70000eef50` | reads vtable slot `+0x70` of object, forwards to `f_70000ef07c` | I |
| `0x70000ef07c` | guards on bit0 of `+0x10`, then calls `f_70013fa0a4` | I |
| `0x70000ef1e0` | reads 12-byte record at `+0xa48`, tests `+0x20`, calls `f_70013f0308` | I |
| `0x70000ef398` | sets base pointer from `+0x548` then continues into large state machine | I |
| `0x70000ef3d0` | interval validation pass of the EXRN part-image-to-memory uploader; logs when part data is not in... | C |
| `0x70000efe60` | validates analyzer intervals and skips a pickup catch that fails the `ValidateInterval` check, logg... | C |
| `0x70000f069c` | tests state `+0xbc` in 6..`0x22` and flag byte `+0x13` | I |
| `0x70000f071c` | tests flag `+0x10` bit0 then byte `+0x13` masked `0xfe` | I |
| `0x70000f0780` | selects fly-ball intervals, calling `f_70000f1130` and `f_70000f3750` | I |
| `0x70000f0e7c` | bounds count `+0x140` to 10 and indexes 32-byte entries | I |
| `0x70000f0f70` | `BounceAnalyzer` slot 6: refreshes the `NeedsRefresh` byte at [`[x1+0x28]+0x14`] and logs the bounce po... | C |
| `0x70000f1130` | copies floats from `x1` into entry behind pointer `+0xa0` | I |
| `0x70000f1178` | tests flag `+0x10` and state bytes, returns boolean | I |
| `0x70000f11d0` | selects pickup intervals for the client at `x1+0x20`, logging dead time and start time | C |
| `0x70000f15e4` | large per-frame analyser update dispatching `f_70000f2c04` and `f_70014439b4` | I |
| `0x70000f2c04` | reads 32-bit pair at `+0x8` then calls `f_70000f3120` | I |
| `0x70000f2f3c` | returns true when byte at `+0xb` is `0x2b` or `0x2c` | I |
| `0x70000f2fb0` | returns true when byte at `+0x1` equals 0xb | I |
| `0x70000f302c` | returns true when probed state byte is zero | I |
| `0x70000f30bc` | returns true when state byte is `0x15` or `0x1f` | I |
| `0x70000f3120` | predicate over (`x0`,`x1`): 5/0xa and `0x25`/`0x16` pairs | I |
| `0x70000f33a0` | tests `+0x8` equals 1 then follows pointer at `+0x10` | I |
| `0x70000f3408` | checks `+0xbc` equals `0x1f` and byte `+0x10` equals 9 | I |
| `0x70000f3464` | checks `+0xbc` `0x1f`, flag `+0x10`, byte `+0x11` equals `0x16` | I |
| `0x70000f34fc` | returns true when state byte is `0x15` or `0x1f` | I |
| `0x70000f3558` | returns true when state byte equals 3 | I |
| `0x70000f35b0` | returns true when probed state byte is nonzero | I |
| `0x70000f3604` | checks `+0xbc` `0x1f` then byte offset equals 7 | I |
| `0x70000f3698` | constructs subtype via `f_70000f8184` with tag `0x15` | I |
| `0x70000f36d0` | vtable slot 6 of `0x70021705e8`: runs the pickup selector only when the client byte at `+0x14` is set... | I |
| `0x70000f3700` | vtable slot 1 deleter of `0x7002170558`: tail-calls free on the analyzer object | C |
| `0x70000f3704` | constant virtual (slot 3 of `0x7002170558`): no operations in the body | I |
| `0x70000f3710` | constant virtual (slot 4 of `0x7002170558`): no operations in the body | I |
| `0x70000f371c` | vtable slot 1 deleter of `0x70021705e8`: tail-calls free on the analyzer object | C |
| `0x70000f3720` | constant virtual (slot 3 of `0x70021705e8`): no operations in the body | I |
| `0x70000f372c` | unreachable trap stub, 2 `rt_udf` sites; slot 4 of vtable `0x70021705e8` | I |
| `0x70000f3740` | empty stub: no operations, returns immediately | H |
| `0x70000f3750` | returns 0 (false) unconditionally | I |
| `0x70000f3760` | saves argument registers and vector registers to stack | I |
| `0x70000f3790` | guards with `f_70013f7280`, then tails `f_700166fc0c` with `+0x8` | I |
| `0x70000f37c0` | saves argument and vector registers to stack, then returns | I |
| `0x70000f37f0` | empty stub: no operations, returns immediately | H |
| `0x70000f3800` | empty stub: no operations, returns immediately | H |
| `0x70000f3810` | empty stub: no operations, returns immediately | H |
| `0x70000f3820` | empty function, 5 lines: prologue and return only; called once from `0x70000f4a50` | I |
| `0x70000f3824` | allocates a `0xa0`-byte object and constructs it via `f_70000f3930` | I |
| `0x70000f38e8` | destroys field at `+0x308` via `f_70000f3b28`, frees and nulls it | I |
| `0x70000f3930` | constructs object storing `x1`..`x7` at `+0x0`/`+0x10`/`+0x20`/`+0x30` | I |
| `0x70000f39dc` | calls `f_70005e6830` for ids `0xe2` and `0xea`, then `f_70000f3b2c` | I |
| `0x70000f3b28` | one-instruction thunk: tail-jumps to `f_70000f3b2c` with arguments unchanged | I |
| `0x70000f3b2c` | calls `f_70005e69d0` for ids `0xe2` and `0xea`, returning a field | I |
| `0x70000f3c38` | passes its own argument as the second parameter and tail-calls `f_70000f4ef0` | I |
| `0x70000f3c4c` | getter: returns the 32-bit field at the address held in `[x0+0x18]` | I |
| `0x70000f3c58` | getter: returns the 32-bit field at `[x0+0x18]+0x4` | I |
| `0x70000f3c64` | getter: returns the address `[x0+0x18]+0x8` | I |
| `0x70000f3c70` | forwards field `+0x10` to `f_70000f7fb0` | I |
| `0x70000f3c78` | wraps `f_70013f7680`/`f_70013f76c0` guard, returning 0 on failure | I |
| `0x70000f3cd4` | reads `+0x258` of argument and passes it to `f_70013f7680` | I |
| `0x70000f3d38` | searches list at `+0x30` for entry whose `+0x18` double equals `x1` | I |
| `0x70000f3d80` | compares two doubles and selects an entry when `x2` bit set | I |
| `0x70000f3e50` | checks `f_70013f71ec` then clears field via `f_7000107128` | I |
| `0x70000f3ee0` | compares pair at `+0x30` then tails `f_70000f3f74` | I |
| `0x70000f3f74` | queries state via `f_70000f7cf0`/`f_70000a7360` and calls `f_70005e8834` | I |
| `0x70000f4030` | relinks entity between lists, calling `f_7000107148` and `f_70000f3f74` | I |
| `0x70000f4100` | runs one analyzer update, logging the analyzer name and the needsAnalysis/hasAnalyzed/needsSort f... | C |
| `0x70000f4410` | grows list buffer with `MemAlign` then calls `f_70000f45c0` | C |
| `0x70000f45c0` | runs update steps `f_70000f4680`, `f_70000f4790`, `f_70000f4890` in sequence | I |
| `0x70000f4680` | clears flag `+0x2` and evaluates intervals via `f_70000f4adc` | I |
| `0x70000f4790` | validates analyser via `f_70000f4100` then updates client `f_70000f4c50` | I |
| `0x70000f4890` | checks `f_70000f7e00` then re-links entry via `f_70000f3f74` | I |
| `0x70000f4a50` | calls stubs `f_70000f3800`/`f_70000f3810`/`f_70000f3820` then `f_70013f726c` | I |
| `0x70000f4adc` | tests type `+0xc` equals 0xa and rebuilds interval list | I |
| `0x70000f4c1c` | forwards object`+0x8` to `f_70001023e4` | I |
| `0x70000f4c24` | forwards `+0x8` to `f_7000102524` and stores result at `+0x28` | I |
| `0x70000f4c50` | `UpdateClient`: refreshes one analyzer client under a log prefix, calling the interval-clearing pat... | C |
| `0x70000f4d40` | clears a player's analyzer intervals after a stadium collision and logs the player index | C |
| `0x70000f4ef0` | resets interval state via `f_70001064cc` and `f_70014086e4` | I |
| `0x70000f53c8` | initialises interval node: parent `+0x10`, zero `+0x18`, type 0xb | I |
| `0x70000f53ec` | vtable ctor: stores the client at `+0x8`, copies its `+0xc` id into `+0x1c` and zeroes the `+0x18` halfword | I |
| `0x70000f5400` | vtable slot 3 of `0x7002170678`: logs the analyzer choice flags then tail-calls the shared report f... | C |
| `0x70000f54a0` | vtable slot 4: returns whether the stored id at `+0x1c` differs from the client's `+0xc` id, or the +... | I |
| `0x70000f54c8` | probes object `+0x8` via `f_7000107170` then `f_7000151370` | I |
| `0x70000f560c` | node ctor: type 0xb at `+0x1c`, then tails `f_70000f37c0` | I |
| `0x70000f5630` | vtable slot 3 of `0x70021706b0`: tests the client's `+0x300`/`+0x310` pair against 1 and 2 then tail-re... | I |
| `0x70000f5754` | node ctor variant with vtable `+0x6d8`, type 0xb | I |
| `0x70000f5778` | vtable slot 3 of `0x70021706e8`: dispatches through the client vtable slot `+0x50`, then tail-reports... | I |
| `0x70000f5838` | node ctor variant with vtable `+0x710`, type 0xb | I |
| `0x70000f585c` | vtable slot 3 of `0x7002170720`: same `+0x50` virtual dispatch plus a longer post-check through f_700... | I |
| `0x70000f598c` | node ctor variant with vtable `+0x748`, type 0xb | I |
| `0x70000f59b0` | vtable slot 3 of `0x7002170758`: stores the virtual dispatcher's boolean result into the object's +... | I |
| `0x70000f59f4` | node ctor: vtable from `+0xb78`, type 0xb, mode 4 | I |
| `0x70000f5a20` | vtable ctor: stores the client, copies id `+0xc` into `+0x1c` and sets the `+0x20` flag from the [`x1`+0x... | I |
| `0x70000f5a48` | vtable slot 3 of `0x7002170790`: 150-line evaluation that maps the dispatch result to a result code... | I |
| `0x70000f5c58` | tests `+0x300` equals 1 and `+0x310` not 2 | I |
| `0x70000f5da4` | node ctor variant with vtable `+0x7b8`, type 0xb | I |
| `0x70000f5dc8` | vtable slot 3 of `0x70021707c8`: virtual `+0x50` dispatch then a conditional call into `f_7000106584` | I |
| `0x70000f5e48` | node ctor variant with vtable `+0x7f0`, tails `f_70000f37c0` | I |
| `0x70000f5e6c` | vtable slot 3 of `0x7002170800`: `+0x50` virtual dispatch, then a flag compare and a tail-report thro... | I |
| `0x70000f5f70` | node ctor variant with vtable `+0x828`, compares `+0xc` fields | I |
| `0x70000f5f94` | vtable slot 3 of `0x7002170838`: compares the `+0xc` ids of two analyzer records and branches on the... | I |
| `0x70000f6134` | node ctor variant with vtable `+0x860`, tails `f_70000f37c0` | I |
| `0x70000f6158` | vtable slot 3 of `0x7002170870`: `+0x50` virtual dispatch then a single logging call, tail into f_700... | I |
| `0x70000f6218` | node ctor variant with vtable `+0x898`, tails `f_70000f37c0` | I |
| `0x70000f623c` | vtable slot 3 of `0x70021708a8`: identical `+0x50` dispatch and tail-report shape as its sibling over... | I |
| `0x70000f62fc` | node ctor variant with vtable `+0x8d0`, tails `f_70000f37c0` | I |
| `0x70000f6320` | vtable slot 3 of `0x70021708e0`: `+0x50` virtual dispatch then a 70-line check ending in the shared t... | I |
| `0x70000f6410` | node ctor variant with vtable `+0x908`, ends in free | I |
| `0x70000f6434` | vtable slot 3 of `0x7002170918`: `+0x50` virtual dispatch then a short flag check, tail into `f_70000f`... | I |
| `0x70000f64f4` | vtable slot 1 deleter of `0x7002170678`: tail-calls free | C |
| `0x70000f64f8` | vtable slot 1 deleter of `0x70021706b0`: tail-calls free | C |
| `0x70000f64fc` | vtable slot 1 deleter of `0x70021706e8`: tail-calls free | C |
| `0x70000f6500` | vtable slot 1 deleter of `0x7002170720`: tail-calls free | C |
| `0x70000f6504` | vtable slot 1 deleter of `0x7002170758`: tail-calls free | C |
| `0x70000f6508` | vtable slot 1 deleter of `0x7002170790`: tail-calls free | C |
| `0x70000f650c` | vtable slot 1 deleter of `0x70021707c8`: tail-calls free | C |
| `0x70000f6510` | vtable slot 1 deleter of `0x7002170800`: tail-calls free | C |
| `0x70000f6514` | vtable slot 1 deleter of `0x7002170838`: tail-calls free | C |
| `0x70000f6518` | vtable slot 1 deleter of `0x7002170870`: tail-calls free | C |
| `0x70000f651c` | vtable slot 1 deleter of `0x70021708a8`: tail-calls free | C |
| `0x70000f6520` | vtable slot 1 deleter of `0x70021708e0`: tail-calls free | C |
| `0x70000f6524` | vtable slot 1 deleter of `0x7002170918`: tail-calls free | C |
| `0x70000f6528` | clears a `0x198`-byte block with memset then inits via `f_70000f6aac` | C |
| `0x70000f6aac` | fills +0..`+0x180` with `0xbf800000` pattern, inits `+0x4c0` | I |
| `0x70000f6b20` | `std::vector` helper: runs the length_error guard on the container at object`+0x4c0` then tails into... | C |
| `0x70000f6b34` | copies source `+0x18`/`+0x20` then tails `f_70000f6b50` | I |
| `0x70000f6b4c` | one-line tail thunk into `f_70000f6b50`; single caller `0x70000f5a48` | I |
| `0x70000f6b50` | large bounce-path update calling `f_70000b5a14` and `f_70000e3810` | I |
| `0x70000f7010` | indexes 8-byte table at `+0x940`, returns entry plus `0xc29` | I |
| `0x70000f7040` | evaluates player state via `f_70000f73a0` and `f_70000f30bc` | I |
| `0x70000f73a0` | returns true when byte at `+0xb` equals `0x16` | I |
| `0x70000f7410` | clears 16 bytes at the returned pointer when predicate holds | I |
| `0x70000f7464` | zeroes the two 64-bit words at `+0x0` and `+0x8` of the object | I |
| `0x70000f746c` | adopts pointer `x1` and copies its first field, else zeroes `+0x8` | I |
| `0x70000f7488` | resolves object via `f_70001b1f50` then tails `f_70002e7b18` | I |
| `0x70000f74cc` | forwards field `+0x0` to `f_700140e688` when non-null | I |
| `0x70000f74dc` | tests nested pointers `+0x0`/`+0x10` and a byte at `+0x10` | I |
| `0x70000f7590` | queries context at `+0x718` then calls `f_70000f5c58` | I |
| `0x70000f7770` | computes aim angle with atan2f then asinf | C |
| `0x70000f7890` | reads context `+0xbb8`, calls `f_70013fb300`, stores 3 | I |
| `0x70000f7c00` | computes weighted float from `x1` and tests byte `+0x10` | I |
| `0x70000f7ca0` | computes (`x0`-1) divided by count*`x1` with udiv32 | I |
| `0x70000f7cf0` | queries `f_70000a7360` then calls `f_7000a41a24` | I |
| `0x70000f7d30` | returns true when nested field `+0x30` equals 6 | I |
| `0x70000f7d70` | decodes 16-bit id `0xa3` and dispatches to `f_70000eb7c0` | I |
| `0x70000f7e00` | combines `f_70000a7360` and `f_70000a7770` predicates | I |
| `0x70000f7e90` | tests flag bits `0xe000` at nested `+0x34` | I |
| `0x70000f7ed0` | tests whether flags `x9` are a subset of `x8` | I |
| `0x70000f7f60` | checks `+0x3a` flag then calls `f_7001667c80` | I |
| `0x70000f7fac` | empty function, 5 lines: prologue and return only; caller `0x70000e9340` | I |
| `0x70000f7fb0` | tests `+0x300`/`+0x310` then calls `f_70000f5c58` and `f_70000c1230` | I |
| `0x70000f8144` | returns 1 or calls virtual slot `+0xf8` reached from `+0xb70` | I |
| `0x70000f8184` | builds analyser: vtable `+0x9a8`, clears `+0x10`, calls `f_70000f8200` | I |
| `0x70000f819c` | vtable slot 15 of `0x70021703b8`: tests mask `0x224` of the record at `[x2+0x10]+0x8`, then calls f_700... | I |
| `0x70000f8200` | main analyser dispatcher calling `f_70000f90cc`, `f_70000f96f4`, `f_70000fa9e0` | I |
| `0x70000f8b20` | registers analyser, sets flag bit 2 at `+0x8`, calls `f_70000f8f0c` | I |
| `0x70000f8f0c` | checks flag `+0x32c` then calls `f_70013f8ab4` for states `0x15`/`0x1f` | I |
| `0x70000f90cc` | evaluates throw curve via `f_70013f7dac` and `f_70000f5c58` | I |
| `0x70000f96f4` | starts from +0/`+0x10`, calls `f_70000f9820` then `f_7000105c00` | I |
| `0x70000f9820` | large trajectory evaluator calling `f_70013f8ab4` and `f_70013f7be0` | I |
| `0x70000fa9e0` | scores catch candidates via `f_70000fd1a8` and `f_7000104990` | I |
| `0x70000fb17c` | reads floats `+0x78`/`+0x74` then calls `f_70000fd5e0` | I |
| `0x70000fb30c` | builds the '`Working ring`' interval list from the vector at `x0+0x38` and drives the change-of-dir... | C |
| `0x70000fb880` | builds catch options calling `f_70000fd5e0` and `f_7000105670` | I |
| `0x70000fc5a0` | calls `f_70000fd5e0` with option list at `+0x60` | I |
| `0x70000fca50` | prepares two option vectors then tails `f_70000fda00` | I |
| `0x70000fd1a8` | merges interval lists via `f_70000fe2bc` after `f_70000eb790` | I |
| `0x70000fd5e0` | computes catch angle with atan2f, then calls `f_700143c0e0` | C |
| `0x70000fd9bc` | passes height `+0x8` and flag bit3 of `+0x18` onward | I |
| `0x70000fda00` | builds interval list, dispatches, then tails `f_70000f37c0` | I |
| `0x70000fdfa4` | vtable slot 10 of `0x70021703b8`: evaluates the client's intervals, logging hasIntervals and bCanEv... | C |
| `0x70000fe27c` | vtable slot 5: writes the `NeedsRefresh` byte at [`[x1+0x28]+0x14`] and reports the interval count | C |
| `0x70000fe2bc` | fills interval vector via `f_7001670364` and `f_7001665e08` | I |
| `0x70000fe6c0` | tests `+0x300` equals 1 and `+0x310` not 2, then `f_7001670364` | I |
| `0x70000fe7f0` | large catch decision routine calling `f_70013f858c` and `f_70000da8a4` | I |
| `0x70000ff3e0` | allocates and clears a table with `MemAlign`/memset, fills via `f_70000ff6d0` | C |
| `0x70000ff6d0` | resizes vector from `+0x10`-`+0x0` count then calls `f_70000ffa20` | I |
| `0x70000ff7b0` | analyzer reset: allocates through the `MemAlign` pool, memsets the state and rebuilds it via f_7000... | I |
| `0x70000ffa20` | vtable slot 11: stores `x1` at `[x2]`, then three calls | I |
| `0x70000ffb9c` | vtable slot 12: reads `+0x10`, calls `f_7001469548` and `f_700146d3c4` | I |

</details>
<details>
<summary><code>0x7000100000</code> to <code>0x700013ffff</code> · 465 functions</summary>

| Address | Role | Tag |
|---|---|---|
| `0x7000100074` | vtable slot 13 of `0x70021703b8`: tests whether the `+0x70` client still holds its interval pointer a... | I |
| `0x7000100240` | sorts interval lists via `f_7000100440` and `f_70001005a0` into working ring | I |
| `0x7000100440` | grows vector by count/3 using `MemAlign`, frees old via `f_7000102d18` | C |
| `0x70001005a0` | reserves vector capacity for `x1` elements via `MemAlign` | C |
| `0x7000100680` | evaluates intervals via `f_70000f7040` and appends to vector | I |
| `0x70001008a0` | vtable slot 2: rebuilds working ring via `f_7000100240` and `f_7000100680` | I |
| `0x7000100d44` | reads `+0x70+0x20` target, calls `f_70000da8a4` and `f_7001469548` | I |
| `0x7000100e60` | clears container at `+0xc0` via `f_700055b040` | I |
| `0x7000100f88` | checks flag bit3 and `+0xac` float, tails `f_7000101658` | I |
| `0x700010102c` | vtable slot 7: forwards the client's `+0x50` and `+0x18`/`+0x70` fields into a virtual call on `[x0+0x8]` | I |
| `0x7000101090` | vtable slot 8: sorts a player's intervals, logging `CanResort`/bFirstSort, bFoundBetter and the int... | C |
| `0x700010164c` | vtable slot 9: takes the interval pointer at [`[x1+0x70]+0x20`] and tails into `f_7000101658` | I |
| `0x7000101658` | clears and rebuilds intervals, logging via `f_70001065e8` | C |
| `0x7000102240` | copies `0x68` bytes with `f_7001c1fc40` after reading `+0x3ac` | I |
| `0x70001023c4` | fixed-size copy helper: moves `0x68` bytes, tail into memmove | C |
| `0x70001023cc` | returns 8-byte table entry for index `x1` up to 0xc | I |
| `0x70001023e4` | stores `x1`/`x3` into records reached from `+0x48`/`+0x50` | I |
| `0x7000102524` | stores `x1`/`x5` into `+0x10` fields of records at `+0x48`/`+0x50` | I |
| `0x7000102664` | unreachable trap stub, 3 `rt_udf` sites; slot 1 of vtable `0x70021709b8` | I |
| `0x7000102670` | tests bit2 of `+0x8` then builds interval via `f_7000102970` | I |
| `0x7000102970` | reads `+0x808` state, resets `+0x4c0`, then frees | I |
| `0x7000102a64` | `std::vector` teardown on `x0+0x4c0` (length_error guard) then tail into operator delete | C |
| `0x7000102a78` | vtable slot 1 deleter of `0x7002170a48`: tail-calls free | C |
| `0x7000102a7c` | vtable ctor: operator new(`0x10`), initialises `+0xa48` then `+0x4c0` | I |
| `0x7000102ab0` | vtable slot 3: writes the vtable address `+0xa48` plus the object's `+0x8` field into the two-word re... | I |
| `0x7000102ac8` | empty function, 5 lines: prologue and return only; slot 4 of vtable `0x7002170a48` | I |
| `0x7000102acc` | vtable slot 5 of `0x7002170a48`: tail-calls free | C |
| `0x7000102ad0` | vtable slot 6: indexes the table at `[x0+0x8]` by the `+0x0` argument (stride at `+0x4`) and returns 1 | I |
| `0x7000102b84` | `std::vector` teardown on `x0+0x4c0` then tail into `f_7000102b98`; eight callers | C |
| `0x7000102b98` | `std::vector` teardown on `x0+0x4c0` then tail into `f_7000102bac`; two callers | C |
| `0x7000102bac` | fills +0..`+0x130` with `0x1c1c`/`0xff80` patterns then frees | I |
| `0x7000102c14` | vtable slot 1 deleter of `0x7002170a90`: tail-calls free | C |
| `0x7000102c18` | vtable ctor: operator new(`0x10`), initialises `+0xa90` then `+0x4c0` | I |
| `0x7000102c4c` | vtable slot 3 of `0x7002170a90`: writes the vtable address `+0xa90` and the object's `+0x8` field into... | I |
| `0x7000102c64` | empty function, 5 lines: prologue and return only; slot 4 of vtable `0x7002170a90` | I |
| `0x7000102c68` | vtable slot 5 of `0x7002170a90`: 6-line body that tail-calls free, one unreachable trap site | C |
| `0x7000102c70` | vtable slot 6 of `0x7002170a90`: computes stride×index into the table at `[x0+0x8]` and returns 1 | I |
| `0x7000102d18` | `std::vector` teardown on `x0+0x4c0` then tail into `f_7000102d2c` | C |
| `0x7000102d2c` | `std::vector` teardown on `x0+0x4c0` then tail into `f_7000102d40`; seven callers | C |
| `0x7000102d40` | copies vector with `MemAlign`, deleting old buffer via operator delete | C |
| `0x7000102ecc` | vtable slot 1 deleter of `0x7002170ad8`: tail-calls free; called from `f_7000102d40` | C |
| `0x7000102ed0` | vtable ctor: operator new(`0x10`) then large init of `+0xad8` object | I |
| `0x7000102f04` | vtable slot 3 of `0x7002170ad8`: writes the vtable address `+0xad8` and the object's `+0x8` field into... | I |
| `0x7000102f1c` | empty function, 5 lines: prologue and return only; slot 4 of vtable `0x7002170ad8` | I |
| `0x7000102f20` | vtable slot 5 of `0x7002170ad8`: 8-line body that tail-calls free, three unreachable trap sites | C |
| `0x7000102f30` | vtable slot 6 of `0x7002170ad8`: 127-line walk of the table at `[x0+0x8]` ending in a flag bit test | I |
| `0x70001030f0` | 670-line dispatcher over the interval list with 45 virtual calls; direct callees `f_7000103a40`, f_... | I |
| `0x7000103a40` | computes element count (`x1`-`x0`)/8 and calls `f_7000103d90` | I |
| `0x7000103d90` | loads and merges several pointer fields | I |
| `0x7000103ee0` | scans doubles `x0`..`x1` and keeps the best entry | I |
| `0x7000104340` | computes atan2f angle between two float pairs | C |
| `0x7000104480` | tests bit0 of `+0x10` and calls `f_70013f858c`, returning a flag | I |
| `0x70001045e0` | initialises interval record from `x1` and computes its angle | I |
| `0x7000104850` | initialises floats at `+0x60` from small constants | I |
| `0x70001048f0` | initialises `+0x64` floats then runs large interval selection | I |
| `0x7000104990` | 774-line pass that runs the change-of-direction test over the working intervals and writes a resu... | C |
| `0x70001054bc` | returns true when probed byte equals `0x1e` | I |
| `0x7000105530` | clamps 16-bit `x1` to `0x73` and forwards to `f_7001443144` | I |
| `0x70001055a0` | calls `f_70014560ac` then base `f_700055a810` with `x0`=1 | I |
| `0x7000105618` | sets flag bit 42 at `+0x28` then calls `f_70001060e4` | I |
| `0x7000105670` | computes landing angle via `f_70000f7770` then `f_70013f1200` | I |
| `0x7000105bac` | returns true when probed byte is nonzero | I |
| `0x7000105c00` | big vector test calling `f_70013f1050` and `f_700165fe40` | I |
| `0x70001060e4` | attaches object `x1`, resets `+0x1c`, calls `f_7001350c68` | I |
| `0x7000106200` | resets fields via `f_700010810c` and `f_70013f7528`, tails `f_70001064cc` | I |
| `0x7000106314` | releases `+0x28`/`+0x30`/`+0x38` then tails `f_70001064cc` | I |
| `0x7000106388` | empty function, 5 lines: prologue and return only; caller `0x70000ee5a0` | I |
| `0x700010638c` | binds `x1`: caches at `+0x20`/`+0x78`/`+0xb8`, tails `f_70000f746c` | I |
| `0x70001063c4` | setter: stores `x1` at `+0x20` of the object | I |
| `0x70001063cc` | setter: stores `x1` at `+0xb8` of the object | I |
| `0x70001063d4` | setter: stores `x1` at `+0x78` of the object | I |
| `0x70001063dc` | copies record from `[x1+0x40]` to `[x0+0x40]` | I |
| `0x7000106408` | copies `x1` fields into record `[x0+0x40]` | I |
| `0x7000106430` | forwards `[x0+0x18]` to `f_70000eb9e0` | I |
| `0x7000106438` | forwards `[x0+0x18]` to `f_70000eba20` | I |
| `0x7000106440` | resets `+0x30` resource and clears byte `+0x12` of `+0x28` | I |
| `0x700010646c` | copies four 16-byte constants at `+0x658` into `+0x40`..`+0x70` | I |
| `0x700010649c` | copies four 16-byte constants at `+0x658` into `+0x0`..`+0x30` | I |
| `0x70001064cc` | resets state `+0xc` to 0xb, releasing via `f_7000108140`/`f_70013f7528` | I |
| `0x7000106584` | stores arg into state `+0xc` and tails `f_70000f37c0` | I |
| `0x70001065e8` | `ClearIntervals`: when the two-word id at `[x0+0x70]` is non-zero, resets the interval ring and logs... | C |
| `0x70001066b8` | null-checks `+0x18` then tests byte `+0x1b` of `+0x28` object | I |
| `0x7000106808` | tests `+0xc` against 0xb and reads `+0x70` pointer | I |
| `0x700010688c` | returns 1 when `+0xc` is 9 and `+0x70` pair differs | I |
| `0x70001068b4` | setter: stores the 32-bit value `x1` at `+0xc` of the object | I |
| `0x70001068bc` | tests `+0x18` subobject via `f_700135c678` and compares | I |
| `0x7000106928` | forwards `+0x10` to `f_700143bf44` with id `0xc364` | I |
| `0x7000106a08` | walks `+0x70` list node into `+0x20`, calls `f_70013f7280` | I |
| `0x7000106af4` | guards `+0x18`, updates via `f_7000108158` on `+0x28` | I |
| `0x7000106c04` | returns 0 unless `+0x78` set; calls `f_700010a8d0` | I |
| `0x7000106c74` | reads float at `+0x28`+8 against `0x40490000` constant | I |
| `0x7000106da0` | queries working ring via `f_7001437010` and updates fields | I |
| `0x7000106f40` | returns whether `+0x8` state byte is 8 after guard | I |
| `0x7000106ff0` | compares float at `+0x20` subobject against zero | I |
| `0x7000107098` | sets byte +5 of `+0x38` object then tails `f_70001081c0` | I |
| `0x70001070b0` | sets `+0x1b` flag then tails interval clear `f_70001065e8` | I |
| `0x70001070d0` | tests `+0x10` pointer and `+0xc`==0xa, calls `f_70000a77f0` | I |
| `0x700010711c` | clears byte `+0x17` of the `+0x28` object | I |
| `0x7000107128` | sets byte `+0x18` of `+0x28` when `+0x10` clear | I |
| `0x7000107148` | resets via `f_70001064cc` then tails `f_70014086e4` with 1 | I |
| `0x7000107170` | dispatches on `+0x10` kind 6, calls four `f_700146` handlers | I |
| `0x70001073b8` | reads int `+0x258` of `+0x18` object, calls `f_70000f7488` | I |
| `0x7000107414` | forwards field `+0x60` to `f_70000f74cc` | I |
| `0x700010741c` | tests flag bits `+0x105` bit3 and `+0x264` bit2 | I |
| `0x70001074a0` | checks `+0x20` object kind `+0x300` in range 1 to 3 | I |
| `0x700010771c` | builds Working animation for states 6..8 via `f_700010ec84` | I |
| `0x7000107848` | returns whether `+0x58` then `+0x8` pointer is null | I |
| `0x700010785c` | indexes `+0xc0` array by `+0x104` in `+0x58` object | I |
| `0x70001078ac` | returns 0 unless the `+0x58` sub-object exists and its `+0x104` count is at least 1 | I |
| `0x7000107948` | getter: returns the pointer stored at [`[x0+0x58]+0x8`] | I |
| `0x7000107954` | getter: returns the pointer stored at [`[x0+0x58]+0x8`]; six callers | I |
| `0x7000107960` | returns array entry `+0xc0` at index `+0x104` | I |
| `0x700010798c` | clears pointer `+0x8` of the `+0x58` object | I |
| `0x70001079a0` | updates bounce analyzer samples, clamps floats at zero | I |
| `0x7000107d00` | evaluates one flyball interval from float above -1 | I |
| `0x70001080a4` | forwards `+0x68` to `f_700012e550` | I |
| `0x70001080ac` | forwards `+0x68` to `f_700012e7a0` | I |
| `0x70001080b4` | forwards `+0x68` to `f_700012e880` | I |
| `0x70001080bc` | forwards `+0x68` to `f_700012e890` | I |
| `0x70001080c4` | forwards `+0x68` to `f_700012e910` | I |
| `0x70001080cc` | forwards `+0x68` to `f_700012e4dc` | I |
| `0x70001080d8` | initialises record with zeros and constant `0x40c9` at `+0x4` | I |
| `0x700010810c` | initialises record with zeros and constant `0x40c9` at `+0x4` | I |
| `0x7000108140` | zeroes `+0x12` through `+0x20` fields, stores word at `+0x4` | I |
| `0x7000108158` | clears the object's `+0xc` dword and `+0x13` byte | I |
| `0x7000108164` | clears two records when byte `+0x12` is zero | I |
| `0x7000108194` | clears the `+0x4` halfword and the `+0x0` dword of the object | I |
| `0x70001081a0` | clears the `+0x4` halfword and the `+0x0` dword; two callers | I |
| `0x70001081ac` | clears the `+0x5` byte and the `+0x0` dword of the object | I |
| `0x70001081b8` | clears the single byte at `+0x5` of the object | I |
| `0x70001081c0` | large per-frame interval update calling `f_7001664f40` | I |
| `0x7000108ca0` | initialises record: -1.0 at +0, clears `+0xc` to `+0x20` | I |
| `0x7000108ce4` | initialises record: -1.0 at +0, clears `+0xc` to `+0x20` | I |
| `0x7000108d28` | writes `0x1c1c1c1c` sentinels and clears record tail | I |
| `0x7000108d54` | clears the `+0x28` halfword, the `+0x2a` byte and the `+0x0` dword | I |
| `0x7000108d64` | clears the dword at `+0x0` of the object | I |
| `0x7000108d6c` | computes 0.617 and 0.1 constants, stores byte `+0x28` | I |
| `0x7000108e2c` | copies global block `+0xa48` into record and zeroes rest | I |
| `0x7000108e84` | copies global block `+0xa48` into record and zeroes rest | I |
| `0x7000108edc` | sets -1.0 floats at `+0x48`/`+0x50`/`+0x58`, clears `+0x15` | I |
| `0x7000108f00` | sets -1.0 floats at `+0x48`/`+0x50`/`+0x58`, clears `+0x15` | I |
| `0x7000108f24` | builds working-ring animation through `f_70001090fc` | C |
| `0x7000108fb0` | path computation using `f_70013597c0` and `f_700146336c` out-params | I |
| `0x70001090fc` | 739-line rebuild of the '`Working ring`' entry list: memsets then calls `f_700140db3c`, `f_7001443f1`... | C |
| `0x7000109c28` | recomputes the '`working`' ring: compares `[x0+0x48]` to zero and rebuilds through `f_700010a3d4` and... | C |
| `0x7000109fd0` | rebuilds '`working ring`' entries from the `+0x4c` field with memset, `f_70013f16e0` and `f_7001437010` | C |
| `0x700010a3d4` | predicate: bit `+0x10` set and state `+0xc` not 0xc | I |
| `0x700010a4dc` | releases `+0x8` object after virtual call, clears pointer | I |
| `0x700010a514` | resets interval record and allocates storage via `f_700010aae0` | I |
| `0x700010a5bc` | stores begin pointer at `+0x8` and clears `+0x20` | I |
| `0x700010a5d0` | operator new[] allocates buffer, clears byte at `+0xc08` | C |
| `0x700010a644` | frees pointer at `+0x318` and clears it | C |
| `0x700010a68c` | compares +0/`+0x8` range and returns validity bit | I |
| `0x700010a730` | calls `f_70001030f0` with span +0..`+0x8` and `0x7e` | I |
| `0x700010a780` | grows vector: `MemAlign` allocation and copy via `f_700010ad04` | C |
| `0x700010a8d0` | hashes pointer `x1` against field `+0x18` | I |
| `0x700010a8f0` | inserts element into vector-backed container via `f_700010aa00` | I |
| `0x700010aa00` | reserves vector capacity from (end-begin)>>3 elements | C |
| `0x700010aae0` | reserves vector capacity from (end-begin)>>3 elements | C |
| `0x700010abc0` | rebuilds vector storage and reinitialises internals via `f_700010ad18` | C |
| `0x700010acf0` | `std::vector` teardown on `x0+0x4c0` then tail into `f_700010ad04`; three callers | C |
| `0x700010ad04` | `std::vector` teardown on `x0+0x4c0` then tail into `f_700010ad18`; three callers | C |
| `0x700010ad18` | constructs object with vtable at `+0xb10`, size 6 | I |
| `0x700010ad50` | vtable slot 1 deleter of `0x7002170b20`: tail-calls free | C |
| `0x700010ad54` | constant virtual (slot 4 of `0x7002170b20`): no operations in the body | I |
| `0x700010ad60` | forwards a four-argument call on the sub-object at `x0+0x1d0` to `f_7001445f7c` | I |
| `0x700010afa8` | sets bit `0x800000` in `+0x28` flags and notifies `f_7001442e18` | I |
| `0x700010b020` | per-frame client update calling `f_7000108f24` and `f_7000106430` | I |
| `0x700010b2c0` | when `+0xc` not 0xc, tests `+0x30` pointer via `f_7001408778` | I |
| `0x700010b320` | wrapper running `f_700010b020` update then `f_7001665e08` | I |
| `0x700010b584` | constructs object with vtable at `+0xba0` then long init | I |
| `0x700010b5c0` | selects fly-ball intervals for a player and logs which player it is selecting them for | C |
| `0x700010b8f0` | virtual reset: clears intervals and memsets analyzer state | C |
| `0x700010bc40` | large state-machine tick of the fielding client | I |
| `0x700010d2d0` | returns whether client state `+0xc` equals `0x92` | I |
| `0x700010d324` | compares state `+0xc` against global at `+0x9e8` | I |
| `0x700010d394` | predicate combining state `+0xc` and byte flag +5 | I |
| `0x700010d468` | checks state `+0xc` and flag byte +5, returns bool | I |
| `0x700010d4e8` | checks state `+0xc` and flag byte +5, returns bool | I |
| `0x700010d568` | checks state `+0xc` and flag byte +5, returns bool | I |
| `0x700010d5f4` | tests `+0x300`==1 and `+0x310`==2, returns bit | I |
| `0x700010d724` | returns whether state `+0xc` equals zero | I |
| `0x700010d77c` | checks `+0xbc`==0xb and nested state `+0xc`==5 | I |
| `0x700010d7e0` | virtual slot 14: allocates sample storage via `f_700010e7b0` | I |
| `0x700010e4c0` | destroys vector storage through `f_7000102d2c` | C |
| `0x700010e5dc` | frees `+0x48` buffer through allocator at `+0xf38` | C |
| `0x700010e680` | compares two pointers and frees the old buffer | C |
| `0x700010e788` | vtable slot 1 deleter of `0x7002170bb0`: tail-calls free | C |
| `0x700010e78c` | constant virtual (slot 3 of `0x7002170bb0`): no operations in the body | I |
| `0x700010e798` | unreachable trap stub, 3 `rt_udf` sites; slot 4 of vtable `0x7002170bb0` | I |
| `0x700010e7b0` | grows vector storage: allocates then calls `f_700010e8e0` | C |
| `0x700010e8e0` | copies an element range through `f_70018c16b0` | I |
| `0x700010ec04` | initialises record from global block at `+0xa48` | I |
| `0x700010ec34` | stores five args and copies floats from arg5`+0xc`/`+0x10` | I |
| `0x700010ec84` | 1236-line rebuild of the '`Working`' interval set with 23 virtual calls; the largest routine of t... | C |
| `0x700010fef0` | evaluates pose via virtual vtable `+0xf0`, then compares | I |
| `0x7000110390` | indexes `+0xc0` array by `+0x8` with bounds `+0x10c`/`+0x110` | I |
| `0x700011044c` | reads float `+0xac` and flag bit `+0x1a` bit2 | I |
| `0x70001104dc` | shuffles arguments and forwards to `f_700144b3c0` | I |
| `0x7000110530` | sets two fields `+0x1c`/`+0x24` to `0xff` sentinel | I |
| `0x7000110840` | table-entry initialiser: zeroes `+0x10` of the record at object`+0x328` and stores three packed 64-bi... | I |
| `0x7000110890` | compares two objects `+0x18` 16-bit fields scaled as floats | I |
| `0x7000110e40` | checks `+0xbc`==`0x1f` and two states, one `0x16` | I |
| `0x70001110b0` | matrix and pose compute via `f_700165c5a8` | I |
| `0x7000111370` | increments counter at +0 then calls `f_7000111574` | I |
| `0x7000111574` | iterates candidates, tests `x19+0x10` via `f_7000de8094` | I |
| `0x7000111aa0` | scores intervals via `f_70016703f0` and `f_70003488e0` | I |
| `0x7000111fd4` | scans all intervals calling `f_7000111aa0` for each | I |
| `0x7000112c48` | selects flyball intervals running `f_7000111aa0` then `f_7000111fd4` | I |
| `0x7000112de0` | compares two bounds then frees a buffer | C |
| `0x7000112f48` | vtable slot 1 deleter of `0x7002170c40`: tail-calls free | C |
| `0x7000112f4c` | allocates `0x10`-byte object with vtable at `+0xc40` | C |
| `0x7000112f80` | vtable slot 3 of `0x7002170c40`: writes the vtable address `+0xc40` and the object's `+0x8` field into... | I |
| `0x7000112f98` | empty function, 5 lines: prologue and return only; slot 4 of vtable `0x7002170c40` | I |
| `0x7000112f9c` | vtable slot 5 of `0x7002170c40`: tail-calls free | C |
| `0x7000112fa0` | vtable slot 6: indexes the table at `[x0+0x8]` (stride × index) and calls `f_7000111370` with type `0x2b` | I |
| `0x7000112ff8` | vtable slot 1 deleter of `0x7002170c88`: tail-calls free | C |
| `0x7000112ffc` | allocates `0x10`-byte object, inits via `f_70001110b0` | C |
| `0x7000113030` | vtable slot 3 of `0x7002170c88`: writes the vtable address `+0xc88` and the object's `+0x8` field into... | I |
| `0x7000113048` | empty function, 5 lines: prologue and return only; slot 4 of vtable `0x7002170c88` | I |
| `0x700011304c` | vtable slot 5 of `0x7002170c88`: tail-calls free | C |
| `0x7000113050` | vtable slot 6 of `0x7002170c88`: builds base+stride×index and its neighbour address, then calls f_7... | I |
| `0x70001130a4` | constructs object with vtable at `+0xcc0` then long init | I |
| `0x70001130e0` | selects the intervals of one player and logs the player index | C |
| `0x7000113200` | bounds-checks `+0x140` below 10 and indexes `0x20`-byte slots | I |
| `0x70001132f4` | virtual reset clearing intervals then calls `f_7000113410` | C |
| `0x7000113410` | large interval construction loop using `f_7001661328` | I |
| `0x7000113700` | vtable slot 15 of `0x7002170cd0`: the 2576-line catch-ring evaluation, biggest override of the table | I |
| `0x7000115c50` | tests `+0xbc`==`0x1f` and byte `+0x11`==`0x86` | I |
| `0x7000115ce8` | state check then long update freeing two buffers | I |
| `0x7000115d3c` | vtable slot 12: fills the `+0xb0` state block with type 6 and value 0, then runs the ring update | I |
| `0x7000115df0` | vtable slot 2 of `0x7002170cd0`: rebuilds the working ring via `f_7000100240` then reinitialises the... | I |
| `0x70001164cc` | vtable slot 1 deleter of `0x7002170cd0`: tail-calls free | C |
| `0x70001164d0` | vtable slot 1 deleter of `0x7002170d60`: tail-calls free | C |
| `0x70001164d4` | allocates `0x10`-byte object with vtable at `+0xd60` | C |
| `0x7000116508` | vtable slot 3 of `0x7002170d60`: writes the vtable address `+0xd60` and the object's `+0x8` field into... | I |
| `0x7000116520` | empty function, 5 lines: prologue and return only; slot 4 of vtable `0x7002170d60` | I |
| `0x7000116524` | vtable slot 5 of `0x7002170d60`: 7-line body that tail-calls free, two unreachable trap sites | C |
| `0x7000116530` | vtable slot 6 of `0x7002170d60`: indexes the table at `[x0+0x8]` then a 65-line per-element visit | I |
| `0x7000116610` | unreachable trap stub, 3 `rt_udf` sites; slot 16 of vtable `0x7002170e38` | I |
| `0x7000116620` | reads owner kind `+0xbc`, evaluates pose via `f_700165c5a8` | I |
| `0x7000116850` | computes moving working-ring geometry via `f_7000116bd0` | I |
| `0x7000116bd0` | samples curve at `+0x10` then calls `f_700144b3c0` | I |
| `0x7000116ce0` | builds vector of pose samples using `f_7000116620` | C |
| `0x7000116ea0` | iterates global list `+0x808` comparing `+0x90` range | I |
| `0x7000117010` | vtable slot 2 of `0x7002170da8`: builds the '`moving working ring`', rejecting bad intervals and me... | C |
| `0x7000117700` | validates candidate intervals and logs each rejection with index and time range; uses sinf | C |
| `0x7000118cd4` | frees `+0xf0` buffer through allocator at `+0xf38` | C |
| `0x7000118e34` | tails `f_700010b5c0` selecting intervals when `+0x40` is `0x18`/0xb | C |
| `0x7000118e4c` | vtable slot 6: clears the intervals, then runs bounce analysis and pickup selection when the clie... | I |
| `0x70001190b8` | branches into `f_700010bc40` unless `+0xbc`==0xb | I |
| `0x7000119140` | vtable slot 10: 266-line update over the working-ring entries with seven virtual calls and f_7000... | I |
| `0x70001194f0` | checks `+0x8` in 1 or 6 then tails `f_700146d640` | I |
| `0x7000119578` | builds interval view via `f_700011ec40` then updates state | I |
| `0x70001196f8` | large per-frame interval evaluation ending with `f_700011c904` | I |
| `0x700011a220` | computes angle with asinf then converts via `f_70013f1200` | C |
| `0x700011a3f4` | scores interval using `+0x258` value and maths helpers | I |
| `0x700011a660` | iterates intervals, builds vector, evaluates via `f_700011a220` | I |
| `0x700011af00` | resets the '`Working`' ring when its `+0x10` pointer is present, memsetting and calling `f_700144cd84` | C |
| `0x700011b204` | tests `+0x148` identity and kind `+0x8`==2 | I |
| `0x700011b4b0` | tests `+0xbc`==`0x12` and nested state==`0x16` | I |
| `0x700011b548` | evaluates catch attempt: `+0xa0` guard and state `0x1f` | I |
| `0x700011b8a0` | per-frame catch animation update calling `f_700011b548` | I |
| `0x700011be50` | computes sinusoidal path via sinf when flag byte set | C |
| `0x700011c480` | predicate on state `+0xc` and byte flag +5 | I |
| `0x700011c524` | evaluates interval then tails `f_7000119578` | I |
| `0x700011c5b0` | vtable slot 8 of `0x7002170da8`: runs the sort via `f_70001030f0` only when the client's `+0x1c` and +0... | I |
| `0x700011c800` | vtable slot 9: chooses between `f_700010649c` and `f_7000119578` from the client's `+0x13` flag | I |
| `0x700011c88c` | builds unit transform and stores result at `+0x8` | I |
| `0x700011c904` | large animation driver: blends the catch-ring puppet between '`prepitch clap idle`' and the puppe... | C |
| `0x700011e320` | null-guarded state test against global at `+0x9e8` | I |
| `0x700011e37c` | dispatches on 16-bit id `0x73` to two `f_700143f` helpers | I |
| `0x700011e400` | returns zeroed vector unless 16-bit id exceeds `0x73` | I |
| `0x700011e498` | fills +0 and `+0xc8` via two `f_700055a810` calls | I |
| `0x700011e594` | forwards to `f_7001443f10` after `f_700055a810` setup | I |
| `0x700011e5fc` | virtual reset: clears `+0x1c0` and memsets state | C |
| `0x700011e69c` | checks client state then calls `f_7000102970` | I |
| `0x700011e810` | tests kind `+0x8`==1 and pointer `+0x10` | I |
| `0x700011e878` | state predicate returning the `+0x8` object | I |
| `0x700011e8d0` | vtable slot 9 of `0x7002170e38`: returns the constant 0, no memory access | I |
| `0x700011e8d8` | vtable slot 10: virtual `+0x60` lookup on the object; returns -1.0f when the lookup yields null | I |
| `0x700011e918` | vtable slot 11: multiplies the float fields at `+0x58`, `+0x5c` and `+0x60` and returns them in v0-v2 | I |
| `0x700011e934` | vtable slot 14: returns bit 3 of the byte at `+0x29` as a 0/1 flag | I |
| `0x700011e940` | vtable slot 22 of `0x7002170e38`: returns the float constant 0.0 | I |
| `0x700011e948` | vtable slot 25: two virtual `+0x60` lookups combined into one 64-bit return value | I |
| `0x700011e9c8` | empty function, 5 lines: prologue and return only; slot 0 (destructor slot) of `0x7002170e38` | I |
| `0x700011e9cc` | getter: returns the value stored at `+0x8` of the object | I |
| `0x700011e9d4` | virtual cleanup: masks `+0x28`, releases, returns 0x2 | I |
| `0x700011ea50` | empty function, 5 lines: prologue and return only; slot 24 of vtable `0x7002170e38` | I |
| `0x700011ea54` | vtable slot 1 deleter of `0x7002170da8`: tail-calls free | C |
| `0x700011ea58` | constant virtual (slot 3 of `0x7002170da8`): no operations in the body | I |
| `0x700011ea64` | constant virtual (slot 4 of `0x7002170da8`): no operations in the body | I |
| `0x700011ea70` | empty function, 5 lines: prologue and return only; slot 14 of vtable `0x7002170da8` | I |
| `0x700011ea74` | vtable slot 3 of `0x7002170e38`: releases the buffer pair at `+0x8` and the count at `+0x18` through f_... | I |
| `0x700011ead0` | vtable slot 1 deleter of `0x7002170e38`: tail-calls free | C |
| `0x700011ead4` | vtable slot 7: returns the constant `0x4d` | I |
| `0x700011eadc` | vtable slot 8: returns the constant 2 | I |
| `0x700011eae4` | vtable slot 1 deleter of `0x7002170f18`: tail-calls free | C |
| `0x700011eae8` | allocates `0x10`-byte object with vtable at `+0xf18` | C |
| `0x700011eb1c` | vtable slot 3 of `0x7002170f18`: writes the vtable address `+0xf18` and the object's `+0x8` field into... | I |
| `0x700011eb34` | empty function, 5 lines: prologue and return only; slot 4 of vtable `0x7002170f18` | I |
| `0x700011eb38` | vtable slot 5 of `0x7002170f18`: tail-calls free | C |
| `0x700011eb3c` | vtable slot 6: clamps the index against the array end pointer at `+0x5000`, then writes through the... | I |
| `0x700011ebf0` | table-entry initialiser: zeroes `+0x10` of the record at object`+0x354` and stores three packed 64-bi... | I |
| `0x700011ec40` | captures view of `x1` through `+0x10` to `+0xb0`, calls `f_700011ec78` | I |
| `0x700011ec78` | dispatches by kind `+0x8`==6 to four `f_700011e` helpers | I |
| `0x700011edb4` | tests `+0x300`==1 and `+0x310`==2 on `+0x10` | I |
| `0x700011eed0` | kind `+0x8`==1 takes `+0x10`, calls `f_700146d5f4` | I |
| `0x700011f000` | repeats `+0x300`/`+0x310` state test on `+0x10` object | I |
| `0x700011f130` | kind-1 branch running five `f_700146` curve calls | I |
| `0x700011f31c` | kind-1 branch computing values via `f_7001469b30` | I |
| `0x700011f558` | tests bit 6 of `+0x19` then calls `f_700011f688` | I |
| `0x700011f620` | tests kind `+0x8`==6 and `+0x10` pointer | I |
| `0x700011f688` | kind-6 branch through `f_700146c118`, tails `f_7001469974` | I |
| `0x700011f728` | kind-6 branch using `f_700146d980` and `f_700146d938` | I |
| `0x700011f840` | tests sign of float at +0 and compares two floats | I |
| `0x700011f878` | computes aim point and stores it at `+0x10` | I |
| `0x700011fe18` | calls virtual at vtable `+0x10` and combines `+0xdc` positions | I |
| `0x70001200b0` | computes float difference via `f_700166ed40` and compares | I |
| `0x70001203f4` | tests whether `+0xd4` lies before `+0xa8`/`+0xd8` window | I |
| `0x70001204f0` | blends pose floats over a time window | I |
| `0x7000120a6c` | computes target then checks reachability via `f_7000120e6c` | I |
| `0x7000120e6c` | null-guarded evaluation calling `f_700010a3d4` and `f_7001469a5c` | I |
| `0x7000121088` | dispatches six geometry evaluations from its flag byte | I |
| `0x7000121220` | computes transform via `f_700144b3c0` then `f_7000122bd0` | I |
| `0x7000121740` | interpolates pose via `f_7000122d14` and `f_700165e710` | I |
| `0x7000121c30` | computes heading with atan2f and calls `f_7000122ec0` | C |
| `0x700012215c` | combines target by fma and heading via atan2f | C |
| `0x7000122a48` | converts position through `f_700165e710` and `f_700144b3c0` | I |
| `0x7000122bd0` | returns animation id `0x74` unless `x1` supplies one | I |
| `0x7000122d14` | interpolates float between `+0x98` and `+0x114` | I |
| `0x7000122ec0` | computes value and writes it through out-pointer `x2` | I |
| `0x700012310c` | first vtable entry of `0x7002170f88`: interpolates the `+0x80`, `+0x98` and `+0x114` floats into a result | I |
| `0x70001232d0` | vtable slot 1: computes a value from `+0x118`, `+0x11c` and `+0x80`, then writes it through the `x2` pointer | I |
| `0x7000123348` | resets `+0x104` and rebuilds spline via `f_700146336c` | I |
| `0x7000123670` | sets vtable `+0xc90` and frees `+0x208` buffer | C |
| `0x70001236f8` | computes angle with asinf from `+0x10` data | C |
| `0x7000123a98` | dispatches six catch-path steps when `+0xf4` non-negative | I |
| `0x7000123c50` | converts `+0x50` position via `f_700165e710` then shades | I |
| `0x7000123d94` | computes path point from `+0x20`/`+0x10` via `f_70001045e0` | I |
| `0x7000123ee0` | computes landing geometry via `f_70001236f8` then `f_70001276b0` | I |
| `0x70001243a4` | stores two-float result at `+0xa8`, runs `f_70000f7590` | I |
| `0x70001248f4` | computes a point and tests it with `f_7000105c00` | I |
| `0x70001249b0` | sorts candidate catch points with qsort then evaluates | C |
| `0x7000124e90` | compares floats `+0x84` and `+0x9c` then blends | I |
| `0x7000124f50` | evaluates two candidate points via `f_7000126450` and `f_70001266b0` | I |
| `0x7000125430` | large catch solver testing `+0x300`==1 and scoring candidates | I |
| `0x7000126450` | evaluates one catch candidate and stores its pose | I |
| `0x70001266b0` | returns 2 or 4 from a float comparison | I |
| `0x7000126ba0` | first vtable entry of `0x7002170fb0`: 187-line evaluation over the `+0x50` sub-object that stores a r... | I |
| `0x7000126e30` | vtable slot 1: selects result code 4 or 2 from a float comparison over the `+0x50` sub-object | I |
| `0x7000127100` | recursive search over catch candidates | I |
| `0x70001276b0` | tries both candidates and picks one | I |
| `0x7000127848` | vtable slot 2 of `0x7002170f88`: returns the constant 1 | I |
| `0x7000127850` | vtable slot 2 of `0x7002170fb0`: returns 0; two unreachable trap sites | I |
| `0x7000127860` | hash-table insert using `__next_prime` and bucket allocation | C |
| `0x7000127c00` | allocates and initialises a hash bucket list | C |
| `0x7000127ea0` | table-entry initialiser: zeroes `+0x10` of the record at object`+0x380` and stores three packed 64-bi... | I |
| `0x7000127ef0` | copies three fields from `x1` into a new record | I |
| `0x7000127fe0` | runs the turn-to-catch end transition with atan2f heading | C |
| `0x70001284e4` | drives the '`turn-to-catch end trans`' transition, rotating the body with sinf/cosf | C |
| `0x70001288ec` | captures ball reference and clears tracking fields | I |
| `0x7000128a00` | checks change of direction via `f_7000104990` | C |
| `0x7000128d00` | dispatches to Working ring handler `f_7000128e40` | C |
| `0x7000128e40` | 592-line rebuild of the '`Working ring`' entries through the `f_700143f114` and `f_700143f254` rig he... | C |
| `0x70001296f0` | large per-frame catch simulation clamping floats to 0/1 | I |
| `0x700012a8e0` | large fielding step; saves v8-v15/`x19`-`x28`, calls six helpers | H |
| `0x700012b328` | 1278-line working-ring update with 13 virtual calls, recomputing the catch path and interval ring | C |
| `0x700012c604` | copies caller fields into a small struct, zeroing it when null | I |
| `0x700012c630` | compares state at `+0x8` with 6, then calls `f_700012c700` | I |
| `0x700012c700` | returns 1 when type at `+0xc` equals `0x36`, flag-gated | I |
| `0x700012c758` | reads `+0x8`/`+0x10` state and forwards to `f_700012cedc` | I |
| `0x700012c8a0` | setter: stores `x1` at `+0x0` and clears the `+0x8` word | I |
| `0x700012c8a8` | loads object via `+0x0`, reads `+0x64`, calls `f_700146dae8` | I |
| `0x700012ca28` | clears the stored pointer and dispatches to one of three handlers | I |
| `0x700012ca8c` | calls `f_700012c630` then branches on state field equal 2 | I |
| `0x700012cc60` | reads `+0x8` state then forwards to `f_700012c758` | I |
| `0x700012ce00` | zeroes `+0x8`/`+0xc` and calls four cleanup helpers | I |
| `0x700012cedc` | flag-gated type check at `+0xc`; calls `f_70013f9d28`, returns 1 | I |
| `0x700012d020` | lazily initialises an allocator under a thread guard, sleeping on contention | C |
| `0x700012d240` | builds the '`run distance cache ring`': memsets it, then fills it via `f_700012dc3c` and `f_7001385fb8` | C |
| `0x700012d910` | computes sin/cos direction and calls four fielding helpers | I |
| `0x700012dc3c` | updates the run-distance cache ring; reads `+0x10`, six helpers | C |
| `0x700012e05c` | allocates `0x5e8` bytes, memsets `0x5c8`, stores pointer at `+0x0` | I |
| `0x700012e4c4` | clears the stored pointer then frees it | I |
| `0x700012e4dc` | dereferences `+0x0` and tail-dispatches virtual method at `+0x30` | I |
| `0x700012e550` | dereferences `+0x0` and tail-calls `f_700012e560` | I |
| `0x700012e560` | returns 1 when the count at `+0x5c8` is non-zero | I |
| `0x700012e7a0` | reads count at `+0x5c8` and compares object fields | I |
| `0x700012e880` | getter: returns the pointer stored at `+0x0`; two unreachable trap sites | I |
| `0x700012e890` | builds float constants pi and 0.0349 into a vector result | I |
| `0x700012e910` | indexes a `0x48`-stride record array by count at `+0x5c8` | I |
| `0x700012e9c4` | allocates via `f_700055a810`, memsets, frees on the tail | I |
| `0x700012ee28` | empty function, 5 lines: prologue and return only; slot 0 of the allocator vtable `0x7002170fd8` | I |
| `0x700012ee2c` | vtable slot 1 deleter of the allocator `0x7002170fd8`: tail-calls free | C |
| `0x700012ee30` | vtable slot returning `0x188` after thread-local init | I |
| `0x700012ef34` | vtable slot running thread-local init then tail-calling `f_7000574830` | I |
| `0x700012f020` | vtable slot reading `+0x8`; 2057-op body omitted | H |
| `0x700012f0d8` | allocator test: returns 1 when the `+0x8` pointer is non-null (initialised flag) | I |
| `0x700012f0e8` | getter: returns the allocator pointer stored at `+0x8` | I |
| `0x700012f0f0` | 8 KB helper called from the run-distance ring builder: 2110 lines, two direct callees `f_700013107`... | I |
| `0x7000131070` | computes a pointer difference then calls `f_7000131aa0` | I |
| `0x7000131aa0` | compares float keys at `+0x8` of three records | I |
| `0x7000131f00` | twin 8 KB helper to `0x700012f0f0`: 2110 lines, calls `f_7000133e80` and `f_70001348b0` | I |
| `0x7000133e80` | computes a pointer difference then calls `f_70001348b0` | I |
| `0x70001348b0` | compares `+0x8` float keys and writes the swapped pair | I |
| `0x7000134d10` | large arithmetic update with sqrt and six helper calls | I |
| `0x7000135a0c` | tests flag bits 5 and 10 of `+0x18` then calls two helpers | I |
| `0x7000135b50` | multiplies a float and calls six fielding transform helpers | I |
| `0x7000135f0c` | returns 1 when flag clear and type at `+0xc` is zero | I |
| `0x7000135f64` | scales a two-float value then tail-calls `f_7001443144` | I |
| `0x7000135fa0` | returns whether byte `+0xb` lies in `0x2b`..`0x2d` | I |
| `0x7000136018` | change-of-direction test step calling `f_7000104990` and five helpers | C |
| `0x7000136a20` | flag-gated compare of type at `+0xc`, returning 0 or 1 | I |
| `0x7000136a80` | selects one of two pointers from a boolean test | I |
| `0x7000136b30` | compares a tag byte and forwards to `f_7001443144` | I |
| `0x7000136b9c` | fielding state step with `0x2a` constant and six helper calls | I |
| `0x70001371cc` | builds a sub-object pointer at `+0x38` and calls `f_70001008a0` | I |
| `0x7000137204` | vtable slot 6 of `0x7002170b20`: measures from the `+0x50` sub-object, calls the reset `f_70001132f4` a... | I |
| `0x7000137270` | vtable slot 12 of `0x7002170b20`: fills the `+0xb0` state block with 6 and 0 after `f_70000ffb9c` | I |
| `0x7000137338` | vtable slot 13: clears bit 2 of the flag word at `+0x8` of the pointer from [`[x1+0x70]+0x20`] | I |
| `0x700013742c` | vtable slot 15: rebuilds the '`Working ring`' while issuing the catch-loco-ring and stopped-picku... | C |
| `0x7000137b04` | vtable slot 2: maps the state code at `+0x300` through a `0x46` bitmask, then clears the intervals an... | I |
| `0x7000137b58` | vtable slot 1 deleter of `0x7002171038`: tail-calls free | C |
| `0x7000137b5c` | stores a `+0xc8` pointer and tag 0xb on the object | I |
| `0x7000137b94` | flag-gated compare then tail-call `f_700010bc40` | I |
| `0x7000137be0` | stores a `+0x158` pointer and tag 0xc | I |
| `0x7000137c18` | vtable slot 1 deleter of `0x70021710c8`: tail-calls free | C |
| `0x7000137c1c` | constant virtual (slot 3 of `0x70021710c8`): no operations in the body | I |
| `0x7000137c28` | vtable slot 1 deleter of `0x7002171158`: tail-calls free | C |
| `0x7000137c2c` | unreachable trap stub, 2 `rt_udf` sites; slot 3 of vtable `0x7002171158` | I |
| `0x7000137c40` | indexes a `0xc8`-stride array after `f_70013fb300`(0xb) | I |
| `0x7000137d58` | clears three pointers at `+0xce8`, `+0xcf0`, `+0xcf8` | I |
| `0x7000137d80` | calls `f_7001664f40` then forwards to `f_7000108f24` | I |
| `0x7000137e90` | ANDs two tests on the object reached at `+0x300` | I |
| `0x70001380f0` | very large fielding routine; 4318 ops omitted, six helpers | H |
| `0x700013c2e0` | requires state `+0x8` == 1 then calls two helpers | I |
| `0x700013c410` | multiplies `+0x10` by a stack float; six helper calls | I |
| `0x700013c8a0` | requires state `+0x8` == 1 then compares `+0x10` | I |
| `0x700013c910` | requires state `+0x8` == 6 then compares `+0x10` | I |
| `0x700013c978` | tests bit 2 of a nested object at `+0x10`; six helpers | I |
| `0x700013cb00` | returns whether `+0x9c` is 1 and flag `+0x10` clear | I |
| `0x700013cb80` | computes a heading with atan2f then calls five helpers | I |
| `0x700013cea0` | fielding update; 226 ops omitted, six helper calls | H |
| `0x700013d280` | vector-like container operation using `MemAlign` allocator, 64-bit compares | C |
| `0x700013d3b0` | 1012-line dispatcher over an ordered list, looping while two 64-bit values compare; drives the f_... | I |
| `0x700013e210` | calls `f_700013e8c0` then asserts through `f_7001442e18` | I |
| `0x700013e400` | compares 64-bit values loaded from `x0` and `x1` | I |
| `0x700013e640` | returns 1 when `x24+0x8` equals `x20`, 64-bit compare | I |
| `0x700013e8c0` | writes two 8-byte masks at `+0x1c` and `+0x24` | I |
| `0x700013ea40` | table-entry initialiser: zeroes `+0x10` of the record at object`+0x3c8` and stores three packed 64-bi... | I |
| `0x700013ea90` | stores a `+0x1e8` pointer and tag `0x12` | I |
| `0x700013eac8` | vtable slot 1 deleter of `0x70021711e8`: tail-calls free | C |
| `0x700013eacc` | copies three fields from `x1` into `x0` | I |
| `0x700013eae4` | loads `+0x10` then calls `f_700165c5a8` and `f_700013eb78` | I |
| `0x700013eb78` | checks type 1 at `+0xc` then tests a bit in `+0x70` | I |
| `0x700013ecc0` | tests `+0x300` == 1 then calls four helpers | I |
| `0x700013eec0` | requires `+0x300` == 1 and `+0x310` == 2, then three calls | I |
| `0x700013f0e0` | switch on the state code 0xc calling six helpers | I |
| `0x700013f560` | calls `f_70013f8750` then `f_7000105530`, returning 0 if non-positive | I |
| `0x700013f780` | stores a packed float constant and copies a 12-byte record from `+0xa48` | I |
| `0x700013f7a8` | stores a packed float constant and copies a 12-byte record from `+0xa48` | I |
| `0x700013f7d0` | multi-step state decision; 255 ops omitted, six helpers | H |
| `0x700013fc20` | calls `f_70016703f0` then five helpers; 144 ops omitted | I |
| `0x700013feb0` | reads `+0x300` of the object at `+0x8` then six helper calls | I |

</details>
<details>
<summary><code>0x7000140000</code> to <code>0x700017ffff</code> · 225 functions</summary>

| Address | Role | Tag |
|---|---|---|
| `0x7000140030` | calls `f_70016703f0` then four play-event helpers | I |
| `0x7000140300` | play-event decision; 1520 ops omitted, ends in float equality | H |
| `0x7000141aa4` | flag gate then returns 1 when type at `+0xc` matches | I |
| `0x7000141b14` | flag gate then returns 0 when byte `+0x5` is set | I |
| `0x7000141ba0` | large routine with six helper calls; 737 ops omitted | H |
| `0x7000142714` | returns whether type at `+0xc` equals `0x4b` | I |
| `0x7000142770` | compares two floats and selects a result after six helpers | I |
| `0x7000143138` | converts a 9-byte record through the table at `+0xa48` | I |
| `0x7000143184` | returns whether type at `+0xc` equals `0x91` | I |
| `0x70001431e0` | huge play-event routine; 6698 ops omitted, calls `f_70018c1360` | H |
| `0x70001496a0` | huge play-event routine; 4453 ops omitted, byte mask test | H |
| `0x700014d98c` | returns whether type at `+0xc` equals `0x16` | I |
| `0x700014d9e4` | returns whether type at `+0xc` equals `0x16` | I |
| `0x700014da40` | validates type 1 and pointer at `+0x148`, calls `f_700146d640` | I |
| `0x700014dac4` | flag gate then compares the type field at `+0xc` | I |
| `0x700014db5c` | converts 16-bit `+0x1a` to float and scales by 0.01 | I |
| `0x700014dc60` | flag gate then returns 1 when the type matches | I |
| `0x700014dcd8` | returns whether type at `+0xc` is zero | I |
| `0x700014dd2c` | requires `+0xbc` == `0x12` then compares a second field | I |
| `0x700014dde0` | returns whether type at `+0xc` equals `0x16` | I |
| `0x700014de70` | early-outs on equal 64-bit values; 690-op body omitted | H |
| `0x700014e960` | early-outs on equal 64-bit values then calls `f_7001661328` | I |
| `0x700014eaa0` | play-event dispatch with six helper calls | I |
| `0x700014ec64` | returns 1 unless type at `+0xc` equals 4 | I |
| `0x700014ecc8` | requires `+0xbc` == 0xb then calls `f_70013f7b88` | I |
| `0x700014ed54` | returns whether byte at `+0x11` equals 6 | I |
| `0x700014eda4` | returns whether byte at `+0x1` equals 0xa | I |
| `0x700014edf8` | flag gate, tests byte `+0x5`, calls `f_7001442e18` | I |
| `0x700014ee98` | flag gate then returns 0 when byte `+0x5` is set | I |
| `0x700014ef18` | returns whether type at `+0xc` equals 6 | I |
| `0x700014ef6c` | returns whether byte `+0x13` masked `0xfe` equals `0x30` | I |
| `0x700014efc4` | loads a 12-byte value from `x2` then calls `f_700014eaa0` | I |
| `0x700014f0c4` | rotates the type word from `+0xc` and compares with 2 | I |
| `0x700014f190` | dispatches to `f_70001496a0` or `f_70001431e0` | I |
| `0x700014f770` | very large play-event routine; 1639 ops omitted | H |
| `0x7000151060` | requires `+0xbc` == `0x1f` then tests byte `+0xd` == 5 | I |
| `0x70001510f8` | tests bit 12 of `+0x8` and compares 16-bit `+0x1a` | I |
| `0x70001511fc` | requires `+0xbc` == `0x1f` then compares type with `0x16` | I |
| `0x70001512ac` | requires `+0xbc` == `0x1f` then calls `f_7001442e18` | I |
| `0x7000151370` | tests flags `0x500` in `x4+0x8` then a 711-op body | I |
| `0x7000151e7c` | constructor zeroing `+0xf0` and writing 0.5 pairs at `+0x34` | I |
| `0x7000151fbc` | calls `f_70005e69d0` with ids `0x13f`, `0x21f`, `0x1b0` | I |
| `0x700015204c` | allocates `0x114` bytes, constructs it, stores at `+0x3f8` | I |
| `0x7000152080` | destroys and frees the object at `+0x3f8` | I |
| `0x70001520bc` | getter: returns the 64-bit field at window offset `+0x3f8`; 48 callers | I |
| `0x70001520cc` | initialises state at `+0xf4`/`+0xfc`, six helper calls | I |
| `0x7000152250` | initialisation routine calling six helpers, starting `f_7000d1cd78` | I |
| `0x7000152384` | calls two helpers and combines their boolean results | I |
| `0x70001523cc` | reads object at `+0x128` and invokes its virtual `+0xd8` | I |
| `0x70001525a4` | pitch-count tracking step; caller logs `PitchesThisAB` | C |
| `0x7000152b44` | invokes virtual `+0xd8` on the object at `+0x728` | I |
| `0x7000152bb8` | float multiply-add combination then calls `f_7000d20e18` | I |
| `0x7000152dd0` | large routine; 1121 ops omitted, copies `+0x18` to `+0x2c` | H |
| `0x7000153f40` | bounds-checks index 7 then loads from the table at `+0x348` | I |
| `0x7000153f60` | calls `f_70002803f0` then tail-calls `f_700028f760` | I |
| `0x7000153f74` | calls `f_70018688e4` with id `0x97` plus five helpers | I |
| `0x7000154008` | calls `f_70018688e4` with id 4 and masks a byte | I |
| `0x70001540c0` | invokes virtual `+0xd8` then tests the result != 2 | I |
| `0x7000154114` | invokes virtual `+0xd8` then tests the result == 2 | I |
| `0x7000154170` | large routine reading `+0x30`, six helper calls | I |
| `0x7000154898` | tests bit 1 of a flag byte reached through `+0x78` | I |
| `0x70001549c8` | windup start handling calling `f_7000154c9c` and five helpers | C |
| `0x7000154c9c` | computes sin/cos around the counter at `+0xf8`, returns a sign test | I |
| `0x7000154e1c` | reads a 12-byte struct from `x1` and calls `f_70013f1050` | I |
| `0x7000154f80` | passes the pointer `+0xd60+0x10` to `f_7000154fb4` | I |
| `0x7000154fb4` | writes a 12-byte value at `x0` and calls six helpers | I |
| `0x70001550c0` | dispatches through `+0x998` using the id at `+0xc` | I |
| `0x7000155134` | thunk: takes the object at `+0x10`, zeroes its `+0x10` field, then dispatches its vtable `+0x8` method | I |
| `0x7000155154` | resolves a handle, forwards two calls, then a virtual dispatch | I |
| `0x700015518c` | dereferences `+0x10` and tail-calls `f_70003488e0` | I |
| `0x7000155194` | compares handle at `+0xc` against `f_7000d1e7b8` result | I |
| `0x70001551bc` | compares handle at `+0xc` against `f_7000d1e798` result | I |
| `0x70001551e4` | resets a handle then tail-calls `f_700016df74` | I |
| `0x7000155218` | tests 16-bit flag at `+0x4` then calls two helpers | I |
| `0x70001552d0` | five-helper update using the `f_70016703f0` result | I |
| `0x700015540c` | stores a boolean at `+0x4` then sets a value via `f_7001388f74` | I |
| `0x7000155434` | six-helper routine; 303 ops omitted, list handling | H |
| `0x7000155928` | stores a computed 16-bit value at `+0x6` | I |
| `0x70001559e8` | play-event handler for ids `0x25`..`0x28`: stores the 16-bit result at `+0x6` and calls `f_70003488e0` | I |
| `0x7000155ad0` | lazy static initialisation guarded by `__cxa_guard_acquire` | C |
| `0x7000155c14` | guarded static init then tail-calls `f_7000155434` | C |
| `0x7000155d38` | same `0x25`..`0x28` event range check, then tail-calls `f_70001560c0` with the owner's `+0x18` object | I |
| `0x7000155e80` | `0x25`..`0x28` range check, writes `ST16[x20+0x6]`, then tail-calls `f_7000155434` (single caller) | I |
| `0x7000155f4c` | guarded static init then tail-calls `f_70001560c0` | C |
| `0x70001560c0` | dispatches through the sub-object at `+0x268`: calls its vtable `+0x20` with 0, then tail-dispatches... | I |
| `0x7000156138` | identical `0x25`..`0x28` event handler: stores `ST16[x20+0x6]` and tail-calls `f_7000155434` | I |
| `0x7000156204` | `0x25`..`0x28` event handler that also calls `f_7001775480`, then tail-calls `f_70001560c0` with 0 | I |
| `0x70001562f4` | returns 1 when the 16-bit field at `+0x4` is non-zero, else 0 | I |
| `0x7000156304` | loads the object at `+0x128` then calls two helpers | I |
| `0x700015647c` | vtable constructor: memsets, sets `+0x3f`/`+0x48`, three calls | I |
| `0x70001566dc` | resets the flag at `+0x210` from `+0x20f`, four helper calls | I |
| `0x7000156960` | five-helper routine including three f_70019c7xxx calls | I |
| `0x7000156c00` | zeroes counters and stores one pointer at four offsets | I |
| `0x7000156c2c` | vtable slot 3: if byte `+0x124` of the object at `+0x48` is set, dispatches `+0x58` on its `+0x728` sub-o... | I |
| `0x7000156d00` | six-helper routine starting from `f_70016703f0` | I |
| `0x7000156ec0` | action dispatcher: the `0xdc` case writes `ST16[x19+0x40]` = `0x101` and runs the f_700029xxxx sub-hand... | I |
| `0x7000157304` | reads two handles and calls four helpers | I |
| `0x7000157490` | switch on the code `0x17` after six helper calls | I |
| `0x7000157acc` | reads the record at `+0x148` and tests code `0x14` | I |
| `0x7000157e84` | play-event step calling six helpers including `f_7000158054` | I |
| `0x7000158054` | tests a bit mask (1 << n) after six helper calls | I |
| `0x70001585f0` | builds a begin/end pointer pair from `+0x18`/`+0x19`, two calls | I |
| `0x7000158650` | online fielder decision; loads `+0x1730` through `+0xa60` | C |
| `0x70001593f4` | getter: returns the 64-bit field at `+0x1730` of the global object reached through `+0xa60` | I |
| `0x7000159408` | picks a candidate after six helpers; 462 ops omitted | H |
| `0x7000159c10` | chooses id `0xc377` or `x9` by the flag at `+0x98` | I |
| `0x7000159c50` | ANDs two boolean args then calls four helpers | I |
| `0x7000159d5c` | sorts candidates with qsort then picks one | I |
| `0x700015a268` | uses the object at `+0x1730` and tests code `0x45` | I |
| `0x700015a530` | validates the record at `+0x148` (type 5, byte `0x26`) | I |
| `0x700015a5d0` | returns 0 only when `x0` equals 4; calls `f_7001442e18` | I |
| `0x700015a640` | reads `+0x300` of the object at `+0x8`, four helper calls | I |
| `0x700015a760` | compares two objects via `f_700015a640` then updates `+0x78c` | I |
| `0x700015a8e0` | requires (`+0x184` minus 1) below 3 then calls `f_7001469e84` | I |
| `0x700015a95c` | bounds-checks an index against `0x20` in a table at `+0x1c` | I |
| `0x700015a990` | gated on byte `+0xbd` then five helper calls | I |
| `0x700015aacc` | six-helper routine that re-calls `f_700015b02c` | I |
| `0x700015b02c` | tests `+0x2c` == 0xa then calls six helpers | I |
| `0x700015b278` | large routine; 1921 ops omitted, ends comparing with 6 | H |
| `0x700015d058` | compares counts at `+0x10` and `+0x40`, three helper calls | I |
| `0x700015d134` | compares counts at `+0x14` and `+0x40`, two helper calls | I |
| `0x700015d1a0` | invokes virtual `+0x158` on the object at `+0x128` | I |
| `0x700015d2d0` | reads `+0x8` and calls four helpers with constant 6 | I |
| `0x700015d400` | builds and updates the "`User cutoff ring`" fielder avoidance ring (ring setup plus the `f_7000205`... | C |
| `0x700015dabc` | tests `+0x300` == 3 and `+0x30c` masked == 2 | I |
| `0x700015dbac` | calls `f_7000d1edac` with id `0x25` on the object at `+0x128` | I |
| `0x700015dca8` | reads `+0x8`, calls `f_700015e608` then tail `f_70000ec000` | I |
| `0x700015dfd4` | same shape as `f_700015dca8` with constant `0x21` | I |
| `0x700015e520` | validates a type-1 record then tail-calls `f_700146d640` | I |
| `0x700015e5a8` | returns 1 or 4 by matching `+0x40` against `+0x1c` | I |
| `0x700015e608` | six-helper routine; 289 ops omitted | H |
| `0x700015ead0` | resolves an object via `f_700140f098` then tests `+0xbc` == `0x1f` | I |
| `0x700015eb70` | flag gate then returns 1 when the type at `+0xc` matches | I |
| `0x700015ebc8` | adds `0x1728` to a global reached through `+0x6a8` | I |
| `0x700015ec08` | state check with six helpers; 214 ops omitted | H |
| `0x700015ef90` | reads byte at `+0x32b` then tail-calls `f_7000de8094` | I |
| `0x700015f0a0` | six-helper routine reading `f_70016703f0`'s object | I |
| `0x700015f2c0` | guards `x0`, calls `f_70003490f4` twice, returns 0 | I |
| `0x700015f470` | tests `+0x148` record kind against 1 and forwards | I |
| `0x700015f500` | tests flag bit `+0x10` then type field `+0xc` equals zero | I |
| `0x700015f560` | tests `+0x10` flag then compares type field `+0xc` with 0 | I |
| `0x700015f5f0` | reads byte from `0x14`-stride array row at `+0x201` | I |
| `0x700015f610` | tests byte `+0xb` minus `0x2b` is below 2 | I |
| `0x700015f688` | dispatches play event indexed by `LD32[x1+0x40]` | I |
| `0x700015f86c` | medium play-event handler calling `f_7000d42554` and `f_70001b091c` | I |
| `0x700015ff94` | maps index 1..4 through byte table at `+0x4ad` | I |
| `0x7000160020` | reads object `+0x48`, pointer `+0x30`, then branchy update | I |
| `0x7000160290` | calls `f_70001c8500` on global `+0x6a8` plus `0x3210` | I |
| `0x7000160308` | copies three bytes out of `0xc8`-stride record | I |
| `0x70001603a4` | writes three bytes into `0xc8`-stride record fields | I |
| `0x7000160440` | copies four bytes from `0x14`-stride record offsets `0x200`..`0x20f` | I |
| `0x70001604d4` | copies `0xc8`-stride record fields including 16-bit at `+0xd` | I |
| `0x70001605b8` | copies block then forwards to `f_70000bb41c` | I |
| `0x7000160718` | indexes `0x24`-stride table at `+0xd80` by byte argument | I |
| `0x7000160768` | reads 32-bit table entry at `+0x7c8` indexed by `x1` | I |
| `0x70001607a0` | reads `+0x7ec` table then stores byte at `+0x210` | I |
| `0x70001607d8` | table getter: byte at `+0x200` of record `x1` in the `0x14`-byte-stride array | I |
| `0x70001607e8` | table getter: byte at `+0x209` + `x2` of record `x1` (`0x14`-byte stride) | I |
| `0x70001607fc` | table getter: byte at `+0x205` + `x2` of record `x1` (`0x14`-byte stride) | I |
| `0x7000160810` | table getter: byte at `+0x20c` + `x2` of record `x1` (`0x14`-byte stride) | I |
| `0x7000160824` | table setter: writes `x2` into the byte at `+0x210` of record `x1` (`0x14`-byte stride) | I |
| `0x7000160834` | bounds-checks `x2` and tests an entry of `0xc8`-stride record | I |
| `0x7000160864` | clears byte `+0x7f` of indexed `0xc8`/`0x14` record | I |
| `0x7000160880` | large play-event update calling `f_70002059bc` and `f_70002803f0` | I |
| `0x7000160f90` | compares two 32-bit counters in ring at `+0x818` | I |
| `0x7000160fd0` | large routine incrementing loop counter at `sp+0x14` | I |
| `0x7000162560` | largest play-event routine calling `f_7000d42554` and `f_7001664f40` | I |
| `0x70001650f0` | tests `+0x148` record kind equals 0 | I |
| `0x7000165160` | sets up timer values and calls `f_70003a2350` | I |
| `0x7000165354` | checks state `+0xbc` 0xf and flag `+0x10`, calls `f_70013f82b8` | I |
| `0x7000165480` | tests `+0x148` kind 5 and value 0xd | I |
| `0x70001654c0` | iterates pointer list at `+0x20` calling `f_700032abb0` | I |
| `0x7000165550` | tests `+0x148` record kind equals 6 | I |
| `0x70001655c0` | tests `+0x148` kind 6 with unsigned comparison | I |
| `0x7000165628` | tests state `+0xbc` against mask `0x8600` then value 6 | I |
| `0x7000165694` | checks state `+0xbc` bitmask and byte `+0x11` equals `0x1c` | I |
| `0x7000165810` | tests `+0x148` record kind equals 1 | I |
| `0x700016588c` | checks state `0x26` and type value `0x1d` | I |
| `0x70001658e0` | sets float 1.0 then reads `+0x760` | I |
| `0x7000165c54` | lookup of pointer table at `+0x48`, entry `+0x10` | I |
| `0x7000165c80` | lookup of pointer table at `+0x48` using `+0x14` index | I |
| `0x7000165cac` | medium handler calling `f_7001667c80` and `f_70003a38e0` | I |
| `0x7000165f30` | tests counter `+0x120` and ring count equal to 3 | I |
| `0x7000165fb0` | play-event setup tail-calling `f_70017ccbe4` | I |
| `0x70001664c0` | loads manager at `+0x660` and tail-calls `f_70017ccb30` | I |
| `0x70001665a0` | handles fielder action via `f_70001671c4` and `f_70001674ec` | I |
| `0x7000166748` | iterates `0x14`-stride entries then calls `f_7000184a04` | I |
| `0x70001668e0` | branchy handler on byte `+0x125` calling `f_70018881c0` | I |
| `0x7000166d38` | handles `+0x125` flag path and calls `f_70000b58b0` | I |
| `0x7000167014` | prepares arguments then tail-calls `f_70001680ac` | I |
| `0x70001671c4` | creates object id `0x2f` then calls `f_70000a88e0` | I |
| `0x70001674ec` | creates object id `0x2e` then updates pose | I |
| `0x700016766c` | walks `+0x48` to nested `+0x18` and tests `+0x1b5` | I |
| `0x7000167790` | resolves manager at `+0x18` then calls `f_700166a640` | I |
| `0x7000167924` | reads via `f_70016703f0` then calls `f_7001664f40` | I |
| `0x7000167b10` | calls `f_7000329fb8` and `f_70000c2d40` with `x1`=3 | I |
| `0x7000167c4c` | tests four 32-bit fields `+0x1c`..`+0x28` against `x1` | I |
| `0x7000167c6c` | range-checks `x1` in 6..8 and compares `+0x1c` pair | I |
| `0x7000167ca0` | checks action id `+0x50` <= 6 then calls `f_70000b579c` | I |
| `0x7000167e90` | clears byte `+0x20f` of entry selected by `+0x120` | I |
| `0x7000168068` | queries `f_700181c83c` on `+0x998` array, tests result 2 | I |
| `0x70001680ac` | large animation update storing byte at `+0x20e` | I |
| `0x70001686e4` | forwards object field `+0x8` to `f_70000ccb68` | I |
| `0x70001686ec` | reads child `+0x40` then tests float at `+0x418` | I |
| `0x7000168764` | calls `f_70001c8d1c` on subobject at `+0x3270` | I |
| `0x70001687e8` | tail-calls `f_70000be0bc` with fields `+0x8` and `+0x120` | I |
| `0x70001687fc` | manager `+0x660` dispatch through `f_70000c38a0` | I |
| `0x70001688c8` | guards with `f_70000a8c50` then tests `f_70001c8d1c` result | I |
| `0x700016890c` | early-outs via `f_70000a8c50` then tails `f_70000be0bc` | I |
| `0x7000168950` | runs `f_70000c38a0` chain and returns low bit | I |
| `0x70001689c8` | initialises structure via `f_70001c8f44`, stores `+0x60` and `+0x68` | I |
| `0x7000168a20` | empty function, 5 lines: no operations, vtable `0x7002171278` slot 0 stub | I |
| `0x7000168a24` | deleting destructor: tail-calls operator delete (2 unreachable trap sites) | C |
| `0x7000168a30` | vtable slot 16 override: fills the record at `+0x544` with packed constant fields (`0x6b55`..., `0xff5`... | I |
| `0x7000168be8` | calls `f_700016c1f8` then stores pointer `x8+0x6b8` at +0 | I |
| `0x7000168c24` | overwrites vtable pointer and calls `f_700055b040` on child `+0x18` | I |
| `0x7000168c5c` | destructor calling `f_7000168c24` then freeing object | I |
| `0x7000168c80` | initialises object, sets `+0x8` to `0x2ed` and `+0x540` to 8 | I |
| `0x7000168d40` | empty function, 5 lines: prologue and return only; the slot 2 destructor calls it first | I |
| `0x7000168d44` | destructor calling `f_7000168d40` then freeing object | I |
| `0x7000168d68` | large update using `f_7000de8238` and `f_700167557c` | I |
| `0x7000169260` | resolves the `+0x540`-indexed entry of the `+0x6a8` table, memsets it and calls `f_700016d25c` | I |
| `0x70001693d8` | copies block and updates via `f_70000ec000` reading `+0x538` | I |
| `0x70001694b4` | attribute lookup: key `0x21`..`0x24` indexes the 32-bit table at `+0xa90` and fills the out record at `x2` | I |
| `0x7000169550` | large handler combining `f_70017651d0` and `f_7000d1cd98` | I |

</details>

---

_Generated by `tools/map_functions_doc.py` from `work/map/index/` (and `work/map/saves/schema.json` for Save schema). `tools/map_roles.py` and `tools/save_schema.py` build that input from the game's code and saves. The pages are rebuilt on every run, so edit the tools, not the output._
