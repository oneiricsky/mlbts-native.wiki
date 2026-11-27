`_Generated` by `tools/map_functions_doc.py` from `work/map/index/` (and `work/map/saves/schema.json` for Save schema). `tools/map_roles.py` and `tools/save_schema.py` build that input from the game's code and saves. The pages are rebuilt on every run, so edit the tools, not the output._

Region E holds 17,451 functions from `0x7001400000` to `0x70017fffff`. 2,801 carry their own evidence: 0 are named by a symbol or an import, and the rest quote a string, a file name or a library. The other 14,650 are known only by their shape or their callers; they are counted at the foot of this page and per 256 KB window on [Function census](Function-census).

## Named and string-bearing functions

2,801 functions, in address order, folded in 256 KB bands.

<details>
<summary><code>0x7001400000</code> to <code>0x700143ffff</code> · 50 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| `0x7001406694` | `0x1c` | 1 | uses "`vector`" | string in the body |
| `0x7001407888` | `0x14` | 2 | uses "`vector`" | string in the body |
| `0x7001408888` | `0xdd8` | 1 | uses "`Working Ring`" | string in the body |
| `0x7001409660` | `0x254c` | 6 | uses "`Stopped pickup idle`" | string in the body |
| `0x700140e908` | `0x3a8` | 21 | uses "`Catch Loco Ring`" | string in the body |
| `0x700140ed18` | `0x50` | 1 | vtable slot 3 creates Catch Loco Ring via `f_700140e908` | body read (batch 167) |
| `0x700140f940` | `0x50` | 0 | uses "`ATT_SCREEN: Gameplay_ready` " | string in the body |
| `0x70014104bc` | `0xc0` | 1 | vtable slot 8: virtual check then Bad_Headgear_Request call | body read (batch 167) |
| `0x70014106b8` | 0xc | 0 | uses "`AnimatedMask`" | string in the body |
| `0x7001410728` | 0xc | 0 | uses "`AnimatedMask`" | string in the body |
| `0x7001410de8` | `0x350` | 1 | builds 0xb-element record with operator new and memset | body read (batch 168) |
| `0x70014112b0` | `0x30` | 0 | deleting destructor: calls `f_7001411138` then frees this | body read (batch 168) |
| `0x7001413da0` | `0x520` | 0 | uses "`Idles`" | string in the body |
| `0x7001414330` | `0x110` | 0 | copies list at `+0x18` with memcpy, frees old | body read (batch 168) |
| `0x7001414850` | `0x20` | 1 | uses "`vector`" | string in the body |
| `0x7001414a80` | `0x20` | 3 | uses "`vector`" | string in the body |
| `0x7001414bd0` | `0x20` | 2 | uses "`vector`" | string in the body |
| `0x7001415120` | `0x4b0` | 1 | reallocates `0x58`-byte records with operator new[] and free | body read (batch 168) |
| `0x7001415cb0` | `0x7f0` | 14 | builds `0xf8`-byte record with memcpy/memset, calls `f_7001441024` | body read (batch 168) |
| `0x700141a424` | `0x420` | 3 | uses "`LocoManager turn trans`" | string in the body |
| `0x700141aa1c` | `0x3a4` | 1 | uses "`LocoManager start trans`" | string in the body |
| `0x700141ade0` | `0x2b0` | 2 | computes heading with atan2f and builds turn transition | body read (batch 168) |
| `0x700141b090` | `0x1ac8` | 8 | uses "`LocoManager start trans`" | string in the body |
| `0x70014206e8` | `0x1b38` | 6 | uses "`LocoManager end trans`" | string in the body |
| `0x7001422220` | `0x780` | 6 | uses "`LocoManager throttle`" | string in the body |
| `0x70014229a0` | `0x418` | 2 | uses "`Catcher to popup`" | string in the body |
| `0x7001423410` | `0x185c` | 9 | uses "`LocoManager end trans`" | string in the body |
| `0x7001424c6c` | `0xbf0` | 1 | uses "`Loco Ring`" | string in the body |
| `0x7001425980` | `0x740` | 2 | sinf/cosf circular blend then calls `f_7001443db0` | body read (batch 168) |
| `0x70014260fc` | `0x314` | 1 | sin/cos path update from `+0xe0` flags, writes `+0x28` | body read (batch 168) |
| `0x7001426410` | `0xb60` | 1 | uses "`LocoManager end trans`" | string in the body |
| `0x7001427248` | `0x4e8` | 2 | uses "`Loco manager idle`" | string in the body |
| `0x7001427a4c` | `0xa84` | 1 | uses "`pre-pitch clap`" | string in the body |
| `0x700142a234` | `0x23c` | 1 | computes heading with atan2f then applies `f_70013f16e0` | body read (batch 168) |
| `0x700142a900` | `0x52c` | 2 | uses "`walk-to-jog`" | string in the body |
| `0x700142ae2c` | `0x8c0` | 1 | uses "`Loco Manager current motion`" | string in the body |
| `0x700142b8fc` | `0x100c` | 1 | uses "`pitcher delivery reaction idle`" | string in the body |
| `0x70014326a0` | `0x868` | 13 | uses "`Throttle`" | string in the body |
| `0x70014348e0` | `0xd60` | 3 | uses "`Working ring`" | string in the body |
| `0x7001436950` | `0x2b0` | 9 | uses "`GetTimeToLoc ring`" | string in the body |
| `0x7001437010` | `0x400` | 5 | uses "`Working ring`" | string in the body |
| `0x7001437a50` | `0x3b0` | 1 | uses "`Working`" | string in the body |
| `0x7001437e00` | `0x630` | 5 | uses "`working ring`" | string in the body |
| `0x700143851c` | `0x184` | 1 | grows a vector of 8-byte slots and memmoves the tail | body read (batch 169) |
| `0x70014386a0` | `0x2a0` | 1 | inserts or fills 8-byte slots in a vector with memmove | body read (batch 169) |
| `0x7001439ea4` | `0x338` | 68 | clears and rebuilds the motion ring at `+0x104` with memset and memcpy | body read (batch 169) |
| `0x700143a40c` | `0x1dc` | 7 | copies a motion record and merges its flag word at `+0x28` | body read (batch 169) |
| `0x700143a720` | `0x188` | 60 | removes the last ring entry at `+0xc0` and memmoves the table | body read (batch 169) |
| `0x700143a8bc` | `0xa0` | 0 | resets a loco object with memset, clears `+0x1fc`, tail `f_7001444d10` | body read (batch 169) |
| `0x700143b274` | `0x2dc` | 2 | uses "`Client`" | string in the body |

</details>
<details>
<summary><code>0x7001440000</code> to <code>0x700147ffff</code> · 115 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| `0x7001440540` | `0x90` | 1 | constructs a vector: zeroes the header, allocates and memmoves | body read (batch 169) |
| `0x70014413d4` | `0xbe8` | 0 | uses "`Loco Ring`" | string in the body |
| `0x70014421d4` | `0x1c` | 1 | uses "`vector`" | string in the body |
| `0x7001442a34` | `0x3e4` | 7 | computes a heading angle with atan2f and clamps to one | body read (batch 169) |
| `0x7001444088` | `0x6c` | 10 | copies a record via memcpy using the size at `+0x220` | body read (batch 169) |
| `0x700144d178` | `0x14` | 2 | uses "`vector`" | string in the body |
| `0x700144d18c` | `0x84` | 2 | uses "`Current Catch Ring`" | string in the body |
| `0x700144d5d0` | `0x3e0` | 1 | constructs object, memsets `0x48` bytes and allocates vector | body read (batch 170) |
| `0x700144d9b0` | `0x3e0` | 1 | constructs object, memsets `0x48` bytes and allocates vector | body read (batch 170) |
| `0x700144df70` | `0x690` | 1 | constructs large object with memset, operator new, 578 more ops | body read (batch 170) |
| `0x700144e940` | `0x40` | 1 | destroys and frees object at `+0x7d8`, clears pointer | body read (batch 170) |
| `0x700144ec30` | `0x14` | 1 | uses "`vector`" | string in the body |
| `0x700144ec44` | `0x14` | 2 | uses "`vector`" | string in the body |
| `0x700144ec58` | `0x14` | 3 | uses "`vector`" | string in the body |
| `0x700144ec6c` | `0x14` | 2 | uses "`vector`" | string in the body |
| `0x700144ec80` | `0x14` | 2 | uses "`vector`" | string in the body |
| `0x700144ec94` | `0x34` | 2 | allocates `0x28`-byte object and stores it at `+0x7e0` | body read (batch 170) |
| `0x700144ecc8` | `0x3c` | 1 | frees object at `+0x7e0` and clears the pointer | body read (batch 170) |
| `0x700144ed14` | `0x8bc` | 1 | uses "`EmotionActions`" | string in the body |
| `0x700144f8f0` | `0x170` | 1 | grows vector, memsets new storage, calls `f_700144fa60` | body read (batch 170) |
| `0x700144fb68` | `0x18` | 1 | uses "`vector`" | string in the body |
| `0x70014503ec` | `0x24` | 0 | deleting destructor, calls `f_7001450340` then free | body read (batch 170) |
| `0x7001450450` | `0x204` | 4 | copies entry from source `+0x18` using memcpy | body read (batch 170) |
| `0x7001450e30` | `0x60` | 0 | destructor body, frees owned pointer at `+0x18` | body read (batch 170) |
| `0x70014510b0` | `0x110` | 0 | copies or erases entries in range with memcpy | body read (batch 170) |
| `0x70014513c4` | `0x5c` | 0 | destructor body, frees owned pointer at `+0x18` | body read (batch 170) |
| `0x70014514e0` | `0x27c` | 2 | grows `0x40`-byte-element vector and copies old data | body read (batch 170) |
| `0x700145175c` | `0x14` | 1 | uses "`vector`" | string in the body |
| `0x7001451954` | `0x1d0` | 1 | uses "`Working puppet ring`" | string in the body |
| `0x7001451b24` | `0x478` | 1 | uses "`user dive`" | string in the body |
| `0x70014523d4` | `0x7c4` | 2 | uses "`Working ring`" | string in the body |
| `0x70014538f8` | `0x4f4` | 1 | uses "`Prepitch Clap`" | string in the body |
| `0x7001453dec` | `0x310` | 2 | uses "`Working ring`" | string in the body |
| `0x7001454258` | `0xd2c` | 1 | uses "`Working feel wall ring`" | string in the body |
| `0x70014552d0` | `0x908` | 1 | uses "`Stop ring`" | string in the body |
| `0x7001455bd8` | `0x344` | 1 | uses "`Working ring`" | string in the body |
| `0x7001456040` | `0x6c` | 32 | uses "`Radial`" | string in the body |
| `0x7001456240` | `0xbf0` | 1 | large container rebuild with memset, allocation and insertion | body read (batch 170) |
| `0x7001456e30` | `0x4b0` | 1 | computes atan2f angles over array, allocates with operator new[] | body read (batch 170) |
| `0x70014572e0` | `0xf0` | 1 | frees arrays at `+0x2c0` and `+0xdc8` in loop | body read (batch 170) |
| `0x70014574c0` | `0x220` | 1 | moves vector elements with memmove, tails `f_70014576e0` | body read (batch 170) |
| `0x70014578f0` | `0x9d0` | 3 | evaluates orientation from `+0xc0` with sinf and cosf | body read (batch 170) |
| `0x70014585c4` | `0x5e0` | 0 | slot-22 pose update using atan2f and `f_7001458ba4` | body read (batch 170) |
| `0x7001459160` | `0x14` | 3 | uses "`vector`" | string in the body |
| `0x7001459174` | `0x1c` | 4 | uses "`vector`" | string in the body |
| `0x700145a4c0` | `0x1d8` | 1 | resizes `0x20`-byte-element vector, tails `f_700145a698` | body read (batch 170) |
| `0x700145a698` | `0x18` | 1 | uses "`vector`" | string in the body |
| `0x700145a6b0` | `0x150` | 1 | resizes 8-byte-element vector, tails `f_7001459174` | body read (batch 170) |
| `0x700145a800` | `0x1d8` | 1 | allocates `0x20`-byte entries, writes `0xff` masks at `+0x1c` | body read (batch 170) |
| `0x700145a9d8` | `0x14` | 1 | uses "`vector`" | string in the body |
| `0x700145a9ec` | `0x14` | 2 | uses "`vector`" | string in the body |
| `0x700145aa00` | `0x14` | 4 | uses "`vector`" | string in the body |
| `0x700145aa14` | `0x1c` | 3 | uses "`vector`" | string in the body |
| `0x700145b730` | `0x410` | 2 | curve evaluation with sqrtf over `+0x60` data | body read (batch 170) |
| `0x700145e364` | `0x40` | 1 | allocates `0x18`-byte node and stores at `+0x0` | body read (batch 170) |
| `0x700145e3a4` | `0x18` | 1 | clears pointer at `x8` and frees it | body read (batch 170) |
| `0x700145eda0` | `0x20` | 3 | uses "`vector`" | string in the body |
| `0x7001460810` | `0x24` | 0 | deleting destructor, calls `f_7001460648` then free | body read (batch 170) |
| `0x70014608ac` | `0x54` | 0 | destructor body, frees owned pointer at `+0x18` | body read (batch 170) |
| `0x7001460cb4` | `0x5c` | 0 | destructor body, frees owned pointer at `+0x18` | body read (batch 170) |
| `0x7001460d10` | `0x210` | 1 | inserts `0x40`-byte element, copying via memcpy | body read (batch 170) |
| `0x7001460f20` | `0x14` | 1 | uses "`vector`" | string in the body |
| `0x700146336c` | `0x144` | 2 | computes distance with sqrtf from `+0xc8`/`+0xdc` | body read (batch 170) |
| `0x70014634b0` | `0x4e0` | 1 | blends motion with sqrtf and `f_7001463990` | body read (batch 170) |
| `0x7001464b38` | `0x238` | 1 | computes angle with atan2f, blends via `f_70013f1200` | body read (batch 170) |
| `0x7001467134` | `0x2c` | 0 | destructor: calls `f_70014670d0` then frees the object | body read (batch 171) |
| `0x7001467230` | `0x2f0` | 1 | computes an atan2f angle and updates the pose fields | body read (batch 171) |
| `0x7001467c24` | `0x32c` | 3 | builds yaw from atan2f, sinf and cosf into the pose | body read (batch 171) |
| `0x700146815c` | `0x10` | 1 | uses "`fff?`" | string in the body |
| `0x70014681a4` | `0x5c` | 0 | destructor: installs vtable`+0x10`, frees the `+0x20` pointer | body read (batch 171) |
| `0x7001468420` | `0x120` | 0 | copies the `+0x18` element range with memcpy, returns a count | body read (batch 171) |
| `0x7001468684` | `0x5c` | 0 | destructor: frees the `+0x18` pointer, calls `f_700055b040` | body read (batch 171) |
| `0x7001468720` | `0x230` | 1 | grows the vector at `+0x8` with `MemAlign` and memcpy | body read (batch 171) |
| `0x7001468950` | `0x14` | 1 | uses "`vector`" | string in the body |
| `0x700146d2b4` | `0x58` | 1 | searches the 6-wide table with wmemchr, compares result to `0x18` | body read (batch 171) |
| `0x70014756a0` | `0x20` | 1 | uses "`vector`" | string in the body |
| `0x7001475c10` | `0x30` | 1 | initialises the FMV player via `f_7001475c40` and returns 1 | body read (batch 172-b) |
| `0x7001475c40` | `0x940` | 1 | uses "`ATT_SCREEN: FMV player init.` " | string in the body |
| `0x7001476580` | `0x544` | 1 | Bink video code | strings name the library |
| `0x7001476ac4` | `0x23c` | 1 | uses "`Movie`" | string in the body |
| `0x7001476ea8` | `0x5c` | 1 | uses "`Global`" | string in the body |
| `0x7001477260` | `0x120` | 1 | uses "`InsertionPoint`" | string in the body |
| `0x7001477510` | `0xd0` | 1 | uses "`ObjectDeleted`" | string in the body |
| `0x70014777b0` | `0x160` | 3 | uses "`Global`" | string in the body |
| `0x7001477a00` | `0x3c0` | 1 | uses "`false`" | string in the body |
| `0x7001478584` | `0x64` | 8 | destructor: sets vptr from `+0x3a8`, notifies the event sink | body read (batch 172-b) |
| `0x7001478780` | `0x19c` | 6 | dispatches on event code 2 or 3 to the event sink | body read (batch 172-b) |
| `0x70014789dc` | `0x60` | 0 | uses "`Global`" | string in the body |
| `0x7001478af0` | `0x2fc` | 1 | uses "`Global`" | string in the body |
| `0x7001478e20` | `0x360` | 0 | uses "`able is not initialized.`" | string in the body |
| `0x7001479180` | `0x380` | 0 | uses "`Global`" | string in the body |
| `0x7001479a24` | 0xc | 0 | uses "`obVectorProperty`" | string in the body |
| `0x7001479b30` | `0x2bc` | 0 | uses "`obContextVector`" | string in the body |
| `0x700147a000` | `0x154` | 1 | uses "`%s_%d`" | string in the body |
| `0x700147a578` | 0xc | 0 | uses "`obBase`" | string in the body |
| `0x700147a684` | `0x10c` | 0 | uses "`Stream.IsWrite()`" | string in the body |
| `0x700147a790` | `0x64` | 4 | uses "`%-20s =`	" | string in the body |
| `0x700147a7f4` | `0x1c0` | 0 | uses "`false` " | string in the body |
| `0x700147a9b4` | `0xb8` | 0 | uses "`unknown`" | string in the body |
| `0x700147ab00` | `0x1d4` | 0 | uses "`Stream.IsWrite()`" | string in the body |
| `0x700147acd4` | `0x40` | 1 | uses "`"`%s`"` " | string in the body |
| `0x700147ad5c` | `0x40` | 0 | uses "`"`%s`"` " | string in the body |
| `0x700147adc0` | 0xc | 0 | uses "`string`" | string in the body |
| `0x700147adf0` | `0x10` | 0 | uses "`obDictionaryString`" | string in the body |
| `0x700147b0d0` | `0x180` | 4 | uses "`pDelegate`" | string in the body |
| `0x700147b250` | `0x98` | 5 | uses "`m_pEventSink`" | string in the body |
| `0x700147b300` | `0xc0` | 0 | uses "`obEventSource`" | string in the body |
| `0x700147bf40` | `0x160` | 2 | sets `FileInterface` working directory using strcpy and `f_700147d48c` | body read (batch 173) |
| `0x700147c2e0` | `0x208` | 2 | uses "`parent`" | string in the body |
| `0x700147c530` | `0x534` | 1 | uses "`false`" | string in the body |
| `0x700147e914` | `0xac` | 0 | uses "`System`" | string in the body |
| `0x700147e9e4` | 0xc | 0 | uses "`obEventSinkProperty`" | string in the body |
| `0x700147eaf0` | `0x2a0` | 1 | allocates object using graphics memory pools, reads config at `+0xe08` | body read (batch 173) |
| `0x700147eeb8` | `0x1e4` | 1 | uses `"brokenbat_bottom"` | string in the body |
| `0x700147f1a0` | `0xe4` | 4 | gets current thread and caches it at `+0xe20` | body read (batch 173) |

</details>
<details>
<summary><code>0x7001480000</code> to <code>0x70014bffff</code> · 114 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| `0x70014809ac` | `0x100` | 1 | uses "`BallObject`" | string in the body |
| `0x7001480ab8` | `0xdc` | 1 | uses "`GameBallLighting`" | string in the body |
| `0x7001480e9c` | `0x1bc` | 1 | uses "`$(PLATFORM)/Objects/Game/RttsBallMarker`" | string in the body |
| `0x70014810ac` | `0x3e8` | 3 | builds graphics state from handle `+0x58`, resets `+0x58`/`+0x60` | body read (batch 173) |
| `0x7001481a48` | `0x1028` | 1 | large render pass issuing draws through g_pGraphicsState and g_pGpuState | body read (batch 173) |
| `0x70014831a0` | `0x23c` | 1 | uses "`$(PLATFORM)/Objects/BrokenBatBottom`" | string in the body |
| `0x7001487e64` | `0x2b8` | 0 | render path: virtual dispatch then `f_700172e834` with render and gpu state | body read (batch 173) |
| `0x7001488c28` | `0x208` | 3 | computes acos angle from node `+0x280` into output pointer | body read (batch 173) |
| `0x7001488e30` | `0x1b4` | 2 | IK solve with powf falloff calling `f_7001488fe4` and `f_7001486b74` | body read (batch 173) |
| `0x7001488fe4` | `0x19c` | 2 | computes angle via `f_7001488c28` or acosf depending on flag `x4` | body read (batch 173) |
| `0x7001489180` | `0x130c` | 1 | very large IK solve using acosf and `f_70013ec250` | body read (batch 173) |
| `0x700148a810` | `0x1b0` | 1 | skeleton update gated on `+0x494`/`+0x170`, calls `f_700148a9c0` | body read (batch 173) |
| `0x700148ac58` | 0xc | 0 | uses "`BatObject`" | string in the body |
| `0x700148b890` | `0x230` | 1 | uses "`$(PLATFORM)/Objects/Game/PitchingBattingMeters`" | string in the body |
| `0x700148bac0` | `0x154` | 1 | loads texture set, calling `f_70012b805c` with a Null default | body read (batch 173) |
| `0x700148bd30` | `0x3ec` | 1 | render path reading global `+0xd50` and slot `+0x208`, calls `f_700148c11c` | body read (batch 173) |
| `0x700148e62c` | `0x1d4` | 1 | render submit: checks `f_700148e800` then calls `f_70012a215c` | body read (batch 173) |
| `0x700148f2f0` | `0x560` | 1 | render: places object using sinf/cosf and g_pRenderState | body read (batch 173) |
| `0x7001492834` | `0x698` | 1 | uses "`BAD!`" | string in the body |
| `0x7001493460` | `0x310` | 2 | compares flags, memcpy's a block, updates bounds | body read (batch 174) |
| `0x7001493df0` | `0x1b0` | 1 | uses "`BoundingObject`" | string in the body |
| `0x7001493ffc` | `0x4e4` | 2 | uses "`default`" | string in the body |
| `0x70014944e0` | `0x1c8` | 2 | computes orientation with atan2f/sinf/cosf from `+0x90` vectors | body read (batch 174) |
| `0x7001494a40` | `0x90` | 1 | uses "`BoundingObject`" | string in the body |
| `0x7001494b70` | `0x840` | 0 | uses "Magenta" | string in the body |
| `0x7001496728` | `0x288` | 0 | installs three Method_Broadcaster thunks at `+0x5c0` | body read (batch 174) |
| `0x70014969b0` | `0x310` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x7001496cc0` | `0x310` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x7001496fd0` | `0x210` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x70014971e0` | `0x210` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x70014973f0` | `0x210` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x7001497600` | `0x204` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x70014986a4` | `0x90` | 0 | uses "`BoundingObject`" | string in the body |
| `0x7001498734` | `0xf4` | 0 | uses "`BoundingObject`" | string in the body |
| `0x7001498af0` | `0x1b8` | 1 | uses "FluxClassBroker_T<YourClassName> s_YourClassName_ClassBroker([]\(FluxCl" | string in the body |
| `0x7001498d40` | `0x110` | 1 | string-keyed tree lookup using strcmp, allocates node | body read (batch 174) |
| `0x7001498e50` | `0x110` | 1 | second strcmp-keyed lookup building a new node | body read (batch 174) |
| `0x7001498f60` | `0x110` | 1 | strcmp-keyed lookup, resolves pointer at `+0xb10` | body read (batch 174) |
| `0x7001499070` | `0x338` | 0 | uses "`BoundingObject`" | string in the body |
| `0x7001499420` | `0x7c` | 1 | uses "`ribbon_line`" | string in the body |
| `0x7001499c30` | `0x390` | 1 | uses "`LOADED MODEL: %d.` " | string in the body |
| `0x700149a1d4` | `0x9c` | 1 | creates `0x4e0`-byte Null model object, stores at `+0x78` | body read (batch 174) |
| `0x700149af64` | `0x614` | 1 | updates sine/cosine animation arrays when `+0x630` set | body read (batch 174) |
| `0x700149b790` | `0x164` | 1 | uses "`$(PLATFORM)/Objects/Game/FieldingMeters`" | string in the body |
| `0x700149c960` | `0x430` | 1 | uses "`Game Objs`" | string in the body |
| `0x700149fa38` | `0xd0` | 1 | uses "`MasterPropLabel`" | string in the body |
| `0x700149fb08` | `0xc8` | 1 | uses "`phshell`" | string in the body |
| `0x700149fd00` | `0x230` | 2 | dispatches `PropInstance` update by type at `+0x10` | body read (batch 174) |
| `0x700149ff30` | `0x90` | 1 | uses "`LeasedPropObject`" | string in the body |
| `0x70014a0080` | `0x130` | 2 | `PropInstance` lookup by type `+0x10`, tail `f_70019ee494` | body read (batch 174) |
| `0x70014a0500` | `0x950` | 0 | converts Flux attributes, warns on unknown type via `f_7000616080` | body read (batch 174) |
| `0x70014a0e50` | `0x32c` | 2 | looks up `PropInstance` by strlen name at `+0x20` then updates | body read (batch 174) |
| `0x70014a11f8` | `0x298` | 0 | installs five Method_Broadcaster thunks at `+0xdb0` | body read (batch 174) |
| `0x70014a1490` | `0x310` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x70014a17a0` | `0x310` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x70014a1ab0` | `0x310` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x70014a1dc0` | `0x210` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x70014a1fd0` | `0x210` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x70014a21e0` | `0x210` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x70014a23f0` | `0x204` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x70014a2634` | `0x70` | 0 | factory creating `0xc0`-byte phshell object by type `+0x10` | body read (batch 174) |
| `0x70014a3944` | `0x90` | 0 | uses "`LeasedPropObject`" | string in the body |
| `0x70014a39d4` | `0xf4` | 0 | uses "`LeasedPropObject`" | string in the body |
| `0x70014a3cf0` | `0x14` | 3 | uses "`bad_variant_access was thrown in -fno-exceptions mode`" | string in the body |
| `0x70014a3e70` | `0x390` | 1 | grows hash table: `__next_prime` size, allocates via `f_70014a4200` | body read (batch 174) |
| `0x70014a4200` | `0x2a0` | 1 | aligns requested size and allocates via `f_700055b040` | body read (batch 174) |
| `0x70014a44a0` | `0x1c0` | 1 | uses "FluxClassBroker_T<YourClassName> s_YourClassName_ClassBroker([]\(FluxCl" | string in the body |
| `0x70014a4660` | `0x264` | 0 | uses "`MasterPropLabel`" | string in the body |
| 0x70014a4c20 | 0x3a0 | 3 | uses " `"$&(`" | string in the body |
| `0x70014a5160` | `0x508` | 1 | skinning pass uploading matrices through `f_70012a5740` | body read (batch 174) |
| `0x70014a56a4` | `0x18c` | 1 | uses "`$(PLATFORM)/Objects/Game/PitchingArc`" | string in the body |
| `0x70014a70f4` | `0x450` | 0 | uses "`/StrikeZoneMarksWhite/StrikeZoneMarksWhiteShape`" | string in the body |
| `0x70014a7544` | `0xac` | 0 | copies two items with memcpy, releases `+0x78` | body read (batch 174) |
| `0x70014a760c` | `0x414` | 0 | geometry update computing sqrtf distances from `+0x160` | body read (batch 174) |
| `0x70014a83f8` | `0x1c0` | 0 | uses "`$(PLATFORM)/objects/Game/PitchMeter`" | string in the body |
| `0x70014a85b8` | `0x88` | 0 | copies two items with memcpy and frees `+0x10` | body read (batch 174) |
| `0x70014a8640` | `0x170` | 1 | resizes 12-byte-stride vertex array with memcpy | body read (batch 174) |
| `0x70014a8fbc` | `0x234` | 0 | uses "`$(PLATFORM)/Objects/Game/GesturePitchMeter`" | string in the body |
| `0x70014aaa30` | `0x1a0` | 1 | computes powf-based value from fields at `+0x964`/`+0x8fc` | body read (batch 174) |
| `0x70014ac3c4` | `0x664` | 1 | angle-driven update using acosf, writes float at `+0x64` | body read (batch 174) |
| `0x70014acd20` | `0x3c0` | 1 | uses "`ribbon_line`" | string in the body |
| `0x70014ad650` | `0x3f0` | 1 | sqrtf-based geometry update over stride`-0x9c88` records | body read (batch 174) |
| `0x70014ada40` | `0x384` | 1 | cosine-driven update over records at `+0x9c54` | body read (batch 174) |
| `0x70014ae320` | `0x72c` | 1 | sets render/GPU state and submits skinned draw using skinning matrices | body read (batch 175) |
| `0x70014aea4c` | `0x54` | 11 | lazily allocates `0x148`-byte `PtxClump` object behind `+0xb70` | body read (batch 175) |
| `0x70014aeaa0` | `0x414` | 1 | uses "`$(PLATFORM)/Stadiums/Common/DirtClodAnimated`" | string in the body |
| `0x70014aef4c` | `0x140` | 1 | uses "`PtxClump`" | string in the body |
| `0x70014af0e0` | `0x350` | 4 | powf-driven float curve, then forwards to `f_70014afb18` | body read (batch 175) |
| `0x70014af430` | `0x220` | 4 | powf-based float interpolation, then calls `f_70014afb18` | body read (batch 175) |
| `0x70014af650` | `0x234` | 1 | uses "`Null`" | string in the body |
| `0x70014afd48` | `0x258` | 2 | walks object list at `+0x18` computing sqrtf distances | body read (batch 175) |
| `0x70014affa0` | `0x610` | 1 | computes sqrtf distances over list at `+0x48`, calls `f_70014afb18` | body read (batch 175) |
| `0x70014b05b0` | `0xa0` | 0 | gets `GraphicsContext` and tail-calls `DrawInstancedClump` with `0x1760` | body read (batch 175) |
| `0x70014b0650` | `0x510` | 2 | uses "`DrawInstancedClump`" | string in the body |
| `0x70014b0b80` | `0x204` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x70014b0ea8` | `0x90` | 0 | uses "`PtxClump`" | string in the body |
| `0x70014b0f38` | `0xf4` | 0 | uses "`PtxClump`" | string in the body |
| `0x70014b1250` | `0x1c0` | 1 | uses "FluxClassBroker_T<YourClassName> s_YourClassName_ClassBroker([]\(FluxCl" | string in the body |
| `0x70014b1558` | `0x58` | 4 | lazily creates `PtxGrass` object at `+0xc40`, sets byte `+0x34` | body read (batch 175) |
| `0x70014b15b0` | `0x18c` | 1 | uses "`$(PLATFORM)/Stadiums/Common/GrassBladesAnimated`" | string in the body |
| `0x70014b173c` | `0x68` | 1 | uses "`PtxGrass`" | string in the body |
| `0x70014b1e00` | `0x24c` | 17 | uses "`PuffSprite`" | string in the body |
| `0x70014b204c` | `0x74` | 1 | uses "`ptxPuff`" | string in the body |
| `0x70014b24b0` | `0x280` | 1 | submits skinned draw using count `+0x8` and object `+0x300` | body read (batch 175) |
| `0x70014b2a80` | `0x82c` | 1 | uses "`$(PLATFORM)/characters/masterfiles/PS4WearField`" | string in the body |
| `0x70014b3750` | `0x518` | 2 | uses "`PtxWear`" | string in the body |
| `0x70014b3dd0` | `0x204` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x70014b40f8` | `0x90` | 0 | uses "`PtxWear`" | string in the body |
| `0x70014b4188` | `0xf4` | 0 | uses "`PtxWear`" | string in the body |
| `0x70014b44a0` | `0x1c0` | 1 | uses "FluxClassBroker_T<YourClassName> s_YourClassName_ClassBroker([]\(FluxCl" | string in the body |
| `0x70014b4fc0` | `0x2b8` | 1 | uses "`GameBallLighting`" | string in the body |
| `0x70014b52f0` | `0x360` | 2 | builds sprite draws: `f_70014b5650` `SpriteRaw` then `f_70014b7360` | body read (batch 175) |
| `0x70014b5650` | `0x1d10` | 2 | uses "`SpriteRaw`" | string in the body |
| `0x70014b8330` | `0x18a0` | 1 | sorts sprite list with qsort and memcpys entries, 1595 ops | body read (batch 175) |

</details>
<details>
<summary><code>0x70014c0000</code> to <code>0x70014fffff</code> · 17 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| `0x70014cb144` | `0x14` | 1 | uses "`vector`" | string in the body |
| `0x70014cb158` | `0x144` | 2 | vector or string update: memmove plus `f_70000e3894` basic_string helper | body read (batch 176) |
| `0x70014cd2a0` | `0x748` | 2 | uses "`0,0,230,0,0,30,0,0,120,0,0,30,0,0,30,0,0,0,30,0,0,255,`" | string in the body |
| `0x70014dec14` | `0x14` | 1 | uses "`vector`" | string in the body |
| `0x70014dec28` | `0x158` | 2 | vector or string assignment: memmove plus `f_70000e3894` basic_string helper | body read (batch 176) |
| `0x70014e1db4` | `0x14c` | 2 | copies basic_string from `x1` using memmove and `f_70000e3894` | body read (batch 176) |
| `0x70014f13c0` | `0x130` | 23 | locks the `+0x8` mutex and inserts or finds a keyed `0x30`-byte node | body read (batch 177) |
| `0x70014f14f0` | `0x90` | 2 | locks the mutex and searches the tree map for key `x1` | body read (batch 177) |
| `0x70014f1580` | `0x90` | 3 | locks, searches the tree map for the key, then unlocks | body read (batch 177) |
| `0x70014f41b0` | `0x6c` | 3 | uses "`New Message`" | string in the body |
| `0x70014f79b8` | `0x14` | 2 | uses "`vector`" | string in the body |
| `0x70014f7e34` | `0x14` | 2 | uses "`vector`" | string in the body |
| `0x70014f8234` | `0x14` | 2 | uses "`vector`" | string in the body |
| `0x70014f85d4` | `0x14` | 2 | uses "`vector`" | string in the body |
| `0x70014f8958` | `0x18` | 1 | uses "`vector`" | string in the body |
| `0x70014ff2d8` | `0x18` | 1 | uses "`vector`" | string in the body |
| `0x70014ff4e4` | `0x1c` | 1 | uses "`vector`" | string in the body |

</details>
<details>
<summary><code>0x7001500000</code> to <code>0x700153ffff</code> · 175 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| `0x7001503944` | `0x14` | 1 | uses "`vector`" | string in the body |
| `0x7001503e60` | `0xf0` | 1 | uses "`map::at:  key not found`" | string in the body |
| `0x7001505ecc` | `0x14` | 1 | uses "`vector`" | string in the body |
| `0x700150e550` | `0x20` | 1 | uses "`vector`" | string in the body |
| `0x700150e82c` | `0x14` | 1 | uses "`vector`" | string in the body |
| `0x700150f448` | `0x14` | 1 | uses "`vector`" | string in the body |
| `0x70015167c0` | `0x110` | 1 | uses "`CPluginAuth::HashMobileLoginData : hasher is null` " | string in the body |
| `0x7001516cc0` | `0x270` | 1 | uses "`CPluginAuth::RSAEncrypt : Failed to encrypt the session key message.` " | string in the body |
| `0x7001517304` | `0x40` | 0 | error reporter: `LD32[x0+0x10]` selects `nn::err::ShowError` variant | body read (batch 179) |
| `0x70015173d8` | `0x40` | 0 | network error handler: `nn::nifm::HandleNetworkRequestErrorResult`, frees `+0x18` | body read (batch 179) |
| `0x7001517440` | `0x6c8` | 0 | uses "`HTTP/%d.%d %d`" | string in the body |
| `0x7001517bf0` | `0x90` | 0 | uses "`ret_size >= 0`" | string in the body |
| `0x70015185f0` | `0x108` | 1 | logs Http Result and advances request state via `f_7001519960` | body read (batch 179) |
| `0x7001518e40` | `0xab0` | 0 | polls sockets with select, processes results, tail `f_700151a1c4` | body read (batch 179) |
| `0x70015198f0` | `0x70` | 1 | logs Http Result under lock, then unlocks | body read (batch 179) |
| `0x7001519960` | `0x240` | 1 | locks, reads `LD64[x20+0xe0]`, logs Http Result | body read (batch 179) |
| `0x7001519ba0` | `0x1e8` | 0 | tests `LD64[x9+0xd8]`, logs Http Result under lock, returns 1 | body read (batch 179) |
| `0x700151a1c4` | `0x1c` | 1 | uses "`vector`" | string in the body |
| `0x700151a26c` | `0x268` | 6 | uses "`"`%s`":`" | string in the body |
| `0x700151a70c` | `0x268` | 9 | uses "`"`%s`":`" | string in the body |
| `0x700151aa40` | `0xf0` | 9 | uses "`"`%s`":`" | string in the body |
| `0x700151c1dc` | `0x4e8` | 3 | uses "`[olClient] Failed to allocate %d bytes for the send buffer.` " | string in the body |
| `0x700151c798` | `0xa4` | 9 | closes socket at `+0x278`, logs closesocket failure, clears `+0x8` | body read (batch 179) |
| `0x700151ca80` | `0x2c0` | 3 | uses "`[olClient] TLS handshake failed due to null secure channel.` " | string in the body |
| `0x700151cd40` | `0x230` | 1 | uses "`[olClient] Failed to serialize stream header` " | string in the body |
| `0x700151cf70` | `0x180` | 1 | uses "`[olClient] Failed to advance send buffer by %d.` " | string in the body |
| `0x700151d0f0` | `0x1b0` | 1 | uses "`[olClient] Receive buffer exhausted!` " | string in the body |
| `0x700151d2a0` | `0x26c` | 1 | uses "`[olClient] Stream delimeter deserialization failure` " | string in the body |
| `0x700151d50c` | `0x14` | 3 | logs no-factory-method error when state `+0x8` differs from 2 | body read (batch 179) |
| `0x700151d520` | `0x2b0` | 1 | uses "`[olClient] No factory method is registered for msgId 0x%x`" | string in the body |
| `0x700151d7d0` | `0x144` | 1 | uses "`[olClient] Stream block size(%d) exceeds maximum(%d)!` " | string in the body |
| `0x700151dc30` | `0x100` | 2 | uses "`%02x`" | string in the body |
| `0x700151ea78` | `0x40` | 7 | allocates `0x20`-byte mutex and calls `nn::os::InitializeMutex` | body read (batch 179) |
| `0x700151eab8` | `0x38` | 8 | destructor: `nn::os::FinalizeMutex` then frees the mutex | body read (batch 179) |
| `0x700151eb1c` | 0x8 | 61 | locks mutex at `+0x8` via `nn::os::LockMutex` | body read (batch 179) |
| `0x700151eb24` | 0x8 | 61 | unlocks mutex at `+0x8` via `nn::os::UnlockMutex` | body read (batch 179) |
| `0x700151ef5c` | `0x104` | 1 | uses "`[olPlatform] Error: nn::nifm::Initialize() failed (error %d).` " | string in the body |
| `0x700151f144` | `0xa0` | 0 | network state machine: switch on `LD32[x0+0x80]`-1, calls nifm APIs | body read (batch 179) |
| `0x700151f1e4` | `0xf4` | 1 | uses "`[olPlatform] Error: The network is not available.` " | string in the body |
| `0x700151f2e8` | `0xa8` | 0 | queries `nn::pl::IsRunningOnOunce` and sets state byte `+0x0` | body read (batch 179) |
| `0x700151f390` | `0xe4` | 1 | uses "`[olPlatform] Nintendo Switch: my ip address %s` " | string in the body |
| `0x700151f474` | `0x5c` | 0 | uses "`[olPlatform] Error: The network is not available.` " | string in the body |
| `0x7001520110` | `0x20` | 2 | uses "`vector`" | string in the body |
| `0x7001521b7c` | `0x14` | 2 | uses "`vector`" | string in the body |
| `0x7001521cc8` | `0x10` | 1 | uses "`olPlayerCommerce::ShowStoreIcon` " | string in the body |
| `0x7001521cd8` | `0x10` | 2 | uses "`olPlayerCommerce::HideStoreIcon` " | string in the body |
| `0x7001521ce8` | `0xf4` | 2 | uses "`olPlayerCommerce::BrowseStore %s` " | string in the body |
| `0x7001521e28` | `0xf0` | 2 | uses "`olPlayerCommerce::FetchCatalog` " | string in the body |
| `0x7001521f64` | `0x28` | 1 | uses "`olPlayerCommerce::ConsumeEntitlement %s` " | string in the body |
| `0x7001522050` | `0x680` | 2 | uses "`frontend//vf_patterns.xml`" | string in the body |
| `0x70015226d0` | `0x270` | 0 | uses "`buuuut, it's allowed (%s)` " | string in the body |
| `0x7001522940` | `0xd50` | 1 | uses "`Replaced %s with %s`" | string in the body |
| `0x7001523bcc` | `0x14` | 1 | uses "`vector`" | string in the body |
| `0x7001523d40` | `0x22c` | 1 | initialises shop-service accessor: calls `f_7001523f6c`, allocates `0x18` | body read (batch 179) |
| `0x7001523f6c` | `0x1c4` | 1 | uses "`nn::ec::InitializeForShopServiceAccessor failed : %d-%d` " | string in the body |
| `0x7001524130` | `0x390` | 1 | constructs shared owner: sets flag `+0x88+0x10`, `std::locale` refs | body read (batch 179) |
| `0x7001524610` | `0x94` | 49 | locks olAtomic at `+0x48` and drains list head `+0x18` | body read (batch 179) |
| `0x7001524c20` | `0x22c` | 1 | tears down shop accessor: `nn::ec::FinalizeForShopServiceAccessors`, frees members | body read (batch 179) |
| `0x7001525178` | `0x14` | 1 | uses "`vector`" | string in the body |
| `0x70015251d0` | `0x14` | 1 | uses "`vector`" | string in the body |
| `0x7001525270` | `0xbc` | 1 | waits for purchase event and pops item info | body read (batch 179) |
| `0x7001525d20` | `0x160` | 1 | iterates map entries building strings, sentinel `0xaaaaaaaaaaaaaaaa` | body read (batch 179) |
| `0x7001525f20` | `0x5d0` | 1 | uses "not parse segment header" | string in the body |
| `0x700152751c` | `0x104` | 2 | uses "`olFriendInfo::SetPresence : friend %s presence: %s onlinePlatform: %s` " | string in the body |
| `0x7001527730` | `0x80` | 1 | sets friend presence: linear search then `f_700152751c` | body read (batch 179) |
| `0x700152bc00` | `0xc4` | 3 | checks nickname and network account, returns 1 | body read (batch 180) |
| `0x700152be60` | `0x1d4` | 0 | uses "`platform`" | string in the body |
| `0x700152c1f0` | `0x2e8` | 0 | uses "`eshop://application/`" | string in the body |
| `0x700152d46c` | `0x10c` | 0 | uses "`nn::account::EnsureNetworkServiceAccountAvailable failed : %d-%d` " | string in the body |
| `0x700152d578` | `0x84` | 1 | builds `nn::account` async request context | body read (batch 180) |
| `0x700152d5fc` | `0xf8` | 0 | uses "nn::account::IsNetworkServiceAccountAvailable failed : %d-%d. Availabi" | string in the body |
| `0x700152d6f4` | `0x234` | 1 | uses "`nn::account::AsyncContext::GetResult failed : %d-%d` " | string in the body |
| `0x700152d9c8` | `0x88` | 2 | constructs account async context, tail `f_700152dea0` | body read (batch 180) |
| `0x700152da50` | `0xf8` | 0 | uses "nn::account::IsNetworkServiceAccountAvailable failed : %d-%d. Availabi" | string in the body |
| `0x700152db48` | `0x358` | 1 | uses "`nn::account::AsyncContext::GetResult failed : %d-%d` " | string in the body |
| `0x700152e130` | `0x4c` | 0 | tests licence bit at `+0x258`, shows licence requirements | body read (batch 180) |
| `0x700152e254` | `0x68` | 1 | opens eShop web page via `nn::web::ShowWebPage` | body read (batch 180) |
| `0x700152e2e4` | `0x80` | 0 | fills locale then calls `ShowUserDetailInfo` | body read (batch 180) |
| `0x700152e4b4` | `0xb8` | 1 | parses user id with strtoull, shows user detail | body read (batch 180) |
| `0x700152e6bc` | `0xb8` | 1 | parses id with strtoull and shows user detail | body read (batch 180) |
| `0x700152e774` | `0x20` | 0 | calls `ShowFriendList` on object at `+0x20` | body read (batch 180) |
| `0x700152e844` | `0x2dc` | 1 | uses "`nn::ec::ShopServiceAccessor::Initialize failed : %d-%d` " | string in the body |
| `0x700152eb20` | `0x2f0` | 1 | uses "`nn::ec::ShopServiceAccessor::Initialize failed : %d-%d` " | string in the body |
| `0x700152ee10` | `0x2b0` | 1 | uses "`NSW Consumable Id %s` " | string in the body |
| `0x700152f0c0` | `0x4a4` | 2 | uses "NSW Store Product %s %s %s %s " | string in the body |
| `0x700152f710` | `0xa0` | 1 | switches on type at `+0x38` to show item details | body read (batch 180) |
| `0x700152f7b0` | `0x100` | 1 | parses item id and shows consumable detail | body read (batch 180) |
| `0x700152f8b0` | `0x244` | 1 | splits product id list, calls `ShowShopProductDetails` | body read (batch 180) |
| `0x700152faf4` | `0x2ec` | 1 | uses "`nn::ec::ShopServiceAccessor::Initialize failed : %d-%d` " | string in the body |
| `0x700152fde0` | `0x134` | 1 | uses "`title_items`" | string in the body |
| `0x700152ff3c` | `0x98` | 0 | ends free communication, clears bit `0x400` at `+0x258` | body read (batch 180) |
| `0x70015310d0` | `0x1b0` | 2 | parses date text with strtol and timegm | body read (batch 180) |
| `0x70015312c0` | `0x60` | 5 | `OpenSSL` code | strings name the library |
| `0x7001531340` | `0x220` | 1 | initialises SSL context and network session | body read (batch 180) |
| `0x70015315e0` | `0x1c0` | 2 | `OpenSSL` code | strings name the library |
| `0x70015317a0` | `0x1f0` | 2 | `OpenSSL` code | strings name the library |
| `0x7001531990` | `0x100` | 1 | finalises SSL context and `OpenSSL` state | body read (batch 180) |
| `0x7001531ce0` | `0x540` | 4 | `OpenSSL` code | strings name the library |
| `0x7001532380` | `0x240` | 2 | downloads and parses certificate into trust store | body read (batch 180) |
| `0x70015336e0` | 0xc | 0 | uses "`Blowfish`" | string in the body |
| `0x70015337d4` | `0x144` | 0 | `OpenSSL` code | strings name the library |
| `0x7001533a54` | `0xd0` | 1 | uses "`olSecureChannelTcpBio`" | string in the body |
| `0x7001533b24` | `0x100` | 1 | uses "`olSecureChannelUdpBio`" | string in the body |
| `0x7001536100` | `0x130` | 0 | uses "`Server is not compatible with %s - %d` " | string in the body |
| `0x7001536314` | `0x14` | 1 | uses "`vector`" | string in the body |
| `0x70015364b0` | `0x60` | 1 | uses "`Warning: clamping socket manager to a maximum of %d sockets` " | string in the body |
| `0x7001536cf4` | `0xbc` | 1 | uses "`Socket[%x]: closesocket failure[%d]` " | string in the body |
| `0x7001536db0` | `0x7c` | 1 | uses "`Socket[%x]: closesocket failure[%d]` " | string in the body |
| `0x7001536e58` | `0xe8` | 2 | queries local socket name into address struct | body read (batch 180) |
| `0x7001536f40` | `0x244` | 2 | uses "`Socket[%x]: setsockopt SO_REUSEADDR failure[%d]` " | string in the body |
| `0x7001537184` | `0x58` | 1 | sets socket receive buffer size option `0x1001` | body read (batch 180) |
| `0x70015371dc` | `0x58` | 1 | sets socket send buffer size option `0x1002` | body read (batch 180) |
| `0x7001537234` | `0x23c` | 1 | uses "`Socket[%x]: connect invalid handle` " | string in the body |
| `0x7001537470` | `0x1ec` | 1 | uses "`Socket[%x]: bind invalid handle` " | string in the body |
| `0x700153765c` | `0xf8` | 2 | uses "`Socket[%x]: recv invalid handle` " | string in the body |
| `0x7001537754` | `0xe0` | 2 | uses "`Socket[%x]: send invalid handle` " | string in the body |
| `0x7001537834` | `0xe8` | 1 | uses "`Socket[%x]: recvfrom invalid handle` " | string in the body |
| `0x700153791c` | `0x1d8` | 2 | uses "`Socket[%x]: sendto invalid handle` " | string in the body |
| `0x7001537af4` | `0x94` | 2 | uses "`Socket[%x]: fcntl F_SETFL failure[%d]` " | string in the body |
| `0x7001537b88` | `0xcc` | 1 | uses "`Socket[%x]: ioctl invalid handle` " | string in the body |
| `0x7001537d68` | `0x48` | 10 | uses "`1u == olAtomic::Load(&m_nLockVar)`" | string in the body |
| `0x7001537e54` | `0x54` | 105 | uses "`1u == olAtomic::Load(&m_nLockVar)`" | string in the body |
| `0x7001538088` | `0xb8` | 1 | uses "`m_eState == kStateStopped`" | string in the body |
| `0x7001538140` | `0x84` | 7 | stops worker thread, destroying it after timeout | body read (batch 180) |
| `0x70015381f0` | `0xd8` | 1 | stops timer thread then releases its object | body read (batch 180) |
| `0x70015383a0` | `0xc0` | 1 | reads wall clock and fills calendar struct | body read (batch 180) |
| `0x7001538460` | `0x30` | 4 | returns network system clock timestamp | body read (batch 180) |
| `0x7001538490` | `0x30` | 1 | returns network system clock timestamp, second entry | body read (batch 180) |
| `0x70015384c0` | `0xd0` | 2 | converts network clock to local calendar time | body read (batch 180) |
| `0x7001538590` | `0x80` | 1 | converts network clock to local calendar time, second form | body read (batch 180) |
| `0x7001538610` | `0x38` | 1 | uses "`%hu-%hu-%huT%hu:%hu:%hu`" | string in the body |
| `0x700153865c` | `0x74` | 42 | stamps current time in microseconds at `+0x8` | body read (batch 180) |
| `0x70015386d0` | `0x80` | 103 | returns microseconds elapsed since stamp at `+0x8` | body read (batch 180) |
| `0x7001538a18` | `0x298` | 63 | uses "`0123456789abcdef`" | string in the body |
| `0x7001538d68` | `0x38` | 6 | stores port in network byte order at `+0x8` | body read (batch 180) |
| `0x7001538db0` | `0x114` | 2 | formats address as ip:port text with sprintf | body read (batch 180) |
| `0x7001538ed0` | 0x8 | 5 | returns port number in host byte order | body read (batch 180) |
| `0x7001538f40` | `0xe4` | 1 | parses IPv4 text into 16-byte address | body read (batch 180) |
| `0x7001539080` | `0x120` | 2 | formats the address at `+0x8` with inet_ntop into `0x80` bytes | body read (batch 181) |
| `0x700153931c` | `0x124` | 3 | resolves a host name via `GetHostEntByName` and reports strerror | body read (batch 181) |
| `0x7001539740` | `0x150` | 3 | modifies a basic_string with memmove and allocator calls | body read (batch 181) |
| `0x7001539890` | `0x3f0` | 69 | assigns and concatenates basic_strings, copying via memmove | body read (batch 181) |
| `0x7001539cf0` | `0x120` | 3 | uses "`ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789+/`" | string in the body |
| `0x7001539e10` | `0x330` | 4 | uses "/$/$}rstuvwxyz{$$$$$$$>?@`ABCDEFGHIJKLMNOPQRSTUVW`$$$$}$XYZ[\]^_`abcdefg" | string in the body |
| `0x700153a140` | `0x50` | 3 | tests the string flag and uppercases one character with toupper | body read (batch 181) |
| `0x700153a400` | `0xd0` | 1 | uses "`PSWEB`" | string in the body |
| `0x700153a4d0` | `0xd0` | 14 | uses "`XBLWEB`" | string in the body |
| `0x700153a640` | `0xa0` | 2 | uses "`NSWWEB`" | string in the body |
| `0x700153a6e0` | `0x170` | 3 | uses "`XBLWEB`" | string in the body |
| `0x700153a850` | `0x1f0` | 5 | uses "`XBLWEB`" | string in the body |
| `0x700153aa40` | `0x1c0` | 34 | branches on provider name via `f_700153a850` (`XBLWEB`), copies string | body read (batch 181) |
| `0x700153ac00` | `0x510` | 34 | uses "`XBLWEB`" | string in the body |
| `0x700153bfe0` | `0x290` | 1 | uses "`strlen(sEncoderBuffer) <= 3`" | string in the body |
| `0x700153c5cc` | `0xb4` | 1 | indexes the `+0x9a8` table by field `+0x3c` and logs Http Result | body read (batch 181) |
| `0x700153c680` | `0x5c` | 7 | uses "`Http Result [%d]` " | string in the body |
| `0x700153cb30` | `0x270` | 0 | uses "`Transaction completed` " | string in the body |
| `0x700153cda0` | `0xf0` | 0 | uses "`Transaction processed` " | string in the body |
| `0x700153dc50` | `0x10c` | 18 | looks up a name in the `0x14`-stride table with strncmp | body read (batch 181) |
| `0x700153e1d0` | `0x8c` | 2 | uses "`true`" | string in the body |
| `0x700153e25c` | `0x84` | 3 | parses entry `x1` as int with strtol and returns it | body read (batch 181) |
| `0x700153e2e0` | `0x84` | 1 | parses entry `x1` as unsigned with strtoul | body read (batch 181) |
| `0x700153e364` | `0x84` | 2 | parses entry `x1` as int with strtol | body read (batch 181) |
| `0x700153e3e8` | `0x84` | 6 | parses entry `x1` as unsigned with strtoul | body read (batch 181) |
| `0x700153e46c` | `0x88` | 1 | parses entry `x1` as 64-bit int with strtoll | body read (batch 181) |
| `0x700153e4f4` | `0x88` | 2 | parses entry `x1` as float with strtod | body read (batch 181) |
| `0x700153e57c` | `0x90` | 1 | parses entry `x1` as double with strtod | body read (batch 181) |
| `0x700153e60c` | `0x178` | 5 | copies entry `x1` into a basic_string with strlen and memmove | body read (batch 181) |
| `0x700153e784` | `0x70` | 4 | parses entry `x1` with strtol when its kind is 8 | body read (batch 181) |
| `0x700153e7f4` | `0x70` | 1 | parses entry `x1` with strtoul when its kind is 8 | body read (batch 181) |
| `0x700153ee70` | `0x120` | 1 | grows a vector of `0x20`-byte elements | body read (batch 181) |
| `0x700153f370` | `0x530` | 3 | JSON number parsing stage: atof, strtoll, dispatch labels | body read (batch 181) |
| `0x700153f8a0` | `0x410` | 2 | second number-parsing stage using atof and strtoll | body read (batch 181) |
| `0x700153fcb0` | `0xd0` | 37 | finds a `0x20`-byte node by name with strcmp | body read (batch 181) |
| `0x700153fda0` | `0x60` | 9 | searches a list comparing keys with strcmp | body read (batch 181) |
| `0x700153ffe0` | `0x15c` | 2 | uses "`false`" | string in the body |

</details>
<details>
<summary><code>0x7001540000</code> to <code>0x700157ffff</code> · 334 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| `0x700154013c` | `0x14` | 1 | uses "`vector`" | string in the body |
| `0x7001540150` | `0x14` | 3 | uses "`vector`" | string in the body |
| `0x7001540f28` | `0xbc` | 5 | uses "`%02x%02x%02x%02x%02x%02x%02x%02x%02x%02x%02x%02x%02x%02x%02x%02x`" | string in the body |
| `0x7001541170` | `0x60` | 1 | allocates via operator new then initialises with `f_7001540fe4` | body read (batch 181) |
| `0x7001541300` | `0xc0` | 6 | uses "`olPlatform::SetState %s => %s` " | string in the body |
| `0x7001541be0` | `0x2ac` | 2 | uses "`[RDP] Failed to extract connect id from olRDPHeader` " | string in the body |
| `0x7001541e8c` | `0x44` | 3 | handles RDP secure-channel recv, send and handshake errors | body read (batch 181) |
| `0x7001541ed0` | `0x110` | 1 | uses "`[RDP] Secure channel handshake error encountered.` " | string in the body |
| `0x7001541fe0` | `0x100` | 1 | uses "`[RDP] Secure channel Recv error encountered.` " | string in the body |
| `0x70015420e0` | `0x1b0` | 1 | uses "`[RDP] Secure channel send failed.` " | string in the body |
| `0x7001542290` | `0x220` | 1 | uses "`[RDP] Disconnected from %s in state %d` " | string in the body |
| `0x70015435d0` | `0x360` | 1 | uses "`[RDP] Didn't Process All Data - offset %u size %u` " | string in the body |
| `0x7001543a50` | `0x340` | 1 | uses "`[RDP] Connection to %s is valid` " | string in the body |
| `0x70015446a0` | `0x14` | 1 | uses "`vector`" | string in the body |
| `0x7001545aa0` | `0x350` | 2 | uses "`[RDP] Failed to set socket receive buffer size to %d` " | string in the body |
| `0x7001545e00` | `0x288` | 3 | uses "`false`" | string in the body |
| `0x70015460f0` | `0x128` | 1 | uses "`false`" | string in the body |
| `0x7001546244` | `0x6c` | 1 | creates a connection, logging 'Attempting to connect to `%s`' | body read (batch 181) |
| `0x70015462b0` | `0xd0` | 2 | uses "`[RDP] Attempting to connect to %s` " | string in the body |
| `0x7001546500` | `0x100` | 1 | uses "`false`" | string in the body |
| `0x7001546600` | `0x200` | 1 | disconnects an RDP connection and logs its state | body read (batch 181) |
| `0x7001546800` | `0x200` | 3 | uses "`[RDP] Created new connection for %s` " | string in the body |
| `0x7001546e34` | `0x1c` | 2 | uses "`vector`" | string in the body |
| `0x70015474cc` | `0x634` | 1 | uses "`false`" | string in the body |
| `0x7001547de8` | `0x538` | 1 | uses "`https://%s:%d/games/%s/telemetry`" | string in the body |
| `0x7001548320` | `0x34c` | 2 | uses "Console: Event List JSON failed to parse" | string in the body |
| `0x70015496d0` | `0x710` | 7 | uses "`:?FJbd`" | string in the body |
| `0x7001549de0` | `0x150` | 2 | uses "`%04d%02d%02d%02d%02d%02dZ`" | string in the body |
| `0x7001549f30` | `0xb0` | 1 | `OpenSSL` code | strings name the library |
| `0x700154a070` | `0xf0` | 2 | prints an ASN.1 value using format ':?FJbd' | body read (batch 181) |
| `0x700154a160` | `0x190` | 1 | uses "`Bad time value`" | string in the body |
| `0x700154a450` | `0x90` | 1 | formats a timestamp as `%04d`%02d%02d%02d%02d%02dZ | body read (batch 181) |
| `0x700154a4e0` | `0x20` | 4 | prints a type`-0x18` time, else reports 'Bad time value' | body read (batch 181) |
| `0x700154a520` | `0x250` | 7 | `OpenSSL` code | strings name the library |
| `0x700154a9e0` | `0x130` | 15 | `OpenSSL` code | strings name the library |
| `0x700154ab10` | `0x100` | 4 | `OpenSSL` code | strings name the library |
| `0x700154ac10` | `0x70` | 10 | `OpenSSL` code | strings name the library |
| `0x700154ac80` | `0x60` | 20 | `OpenSSL` code | strings name the library |
| `0x700154ace0` | `0x50` | 5 | `OpenSSL` code | strings name the library |
| `0x700154ad30` | `0x70` | 11 | `OpenSSL` code | strings name the library |
| `0x700154ada0` | `0x60` | 1 | `OpenSSL` code | strings name the library |
| `0x700154ae00` | `0x80` | 5 | `OpenSSL` code | strings name the library |
| `0x700154b010` | `0x8d0` | 3 | `OpenSSL` code | strings name the library |
| `0x700154b8e0` | `0x1f0` | 1 | `OpenSSL` code | strings name the library |
| `0x700154bad0` | `0x6e0` | 1 | `OpenSSL` code | strings name the library |
| `0x700154c1b0` | `0x230` | 4 | `OpenSSL` code | strings name the library |
| `0x700154c3e0` | `0x360` | 1 | `OpenSSL` code | strings name the library |
| `0x700154c740` | `0x220` | 1 | `OpenSSL` code | strings name the library |
| `0x700154cbb0` | `0x160` | 6 | `OpenSSL` code | strings name the library |
| `0x700154cd10` | `0x70` | 2 | `OpenSSL` code | strings name the library |
| `0x700154cff0` | `0x220` | 1 | `OpenSSL` code | strings name the library |
| `0x700154d210` | `0x1c0` | 2 | `OpenSSL` code | strings name the library |
| `0x700154d3e0` | `0x190` | 3 | `OpenSSL` code | strings name the library |
| `0x700154d570` | `0x180` | 1 | `OpenSSL` code | strings name the library |
| `0x700154d7d0` | `0x180` | 1 | `OpenSSL` code | strings name the library |
| `0x700154d950` | `0xc0` | 10 | `OpenSSL` code | strings name the library |
| `0x700154da80` | `0xc0` | 1 | `OpenSSL` code | strings name the library |
| `0x700154db40` | `0x210` | 2 | `OpenSSL` code | strings name the library |
| `0x700154e100` | `0x180` | 1 | `OpenSSL` code | strings name the library |
| `0x700154e280` | `0x160` | 3 | `OpenSSL` code | strings name the library |
| `0x700154e430` | `0x460` | 1 | `OpenSSL` code | strings name the library |
| `0x700154e8a0` | `0x160` | 7 | `OpenSSL` code | strings name the library |
| `0x700154ea00` | `0xb0` | 1 | `OpenSSL` code | strings name the library |
| `0x700154eab0` | `0x320` | 2 | `OpenSSL` code | strings name the library |
| `0x700154edd0` | `0xb0` | 22 | `OpenSSL` code | strings name the library |
| `0x700154ee80` | `0x70` | 1 | `OpenSSL` code | strings name the library |
| `0x700154eef0` | `0x100` | 1 | `OpenSSL` code | strings name the library |
| `0x700154f000` | `0x410` | 4 | `OpenSSL` code | strings name the library |
| `0x700154f410` | `0x4d0` | 1 | `OpenSSL` code | strings name the library |
| `0x700154fcc0` | `0x280` | 4 | `OpenSSL` code | strings name the library |
| `0x7001550030` | `0x140` | 3 | `OpenSSL` code | strings name the library |
| `0x70015501c0` | `0x3a0` | 2 | `OpenSSL` code | strings name the library |
| `0x7001550560` | `0x1e0` | 1 | `OpenSSL` code | strings name the library |
| `0x70015509a0` | `0x120` | 2 | `OpenSSL` code | strings name the library |
| `0x7001550b00` | `0x60` | 1 | `OpenSSL` code | strings name the library |
| `0x7001550b60` | `0xf0` | 1 | `OpenSSL` code | strings name the library |
| `0x7001550d20` | `0x110` | 3 | `OpenSSL` code | strings name the library |
| `0x7001551bb0` | `0x2a0` | 1 | uses "`%*s%04x -` " | string in the body |
| `0x7001551e90` | `0x130` | 1 | uses "`%02X:`" | string in the body |
| `0x7001552030` | `0xf0` | 1 | `OpenSSL` code | strings name the library |
| `0x7001552120` | `0xb50` | 2 | uses "`<NULL>`" | string in the body |
| `0x7001552d20` | `0x170` | 3 | `OpenSSL` code | strings name the library |
| `0x7001552e90` | `0x2c0` | 1 | uses "`0123456789abcdef`" | string in the body |
| `0x7001553150` | `0x870` | 1 | uses "`0123456789`" | string in the body |
| `0x70015539c0` | `0x170` | 15 | `OpenSSL` code | strings name the library |
| `0x7001553b30` | `0x100` | 24 | `OpenSSL` code | strings name the library |
| `0x7001553d00` | `0x200` | 1 | `OpenSSL` code | strings name the library |
| `0x7001553f40` | `0x220` | 1 | `OpenSSL` code | strings name the library |
| `0x7001554160` | `0x220` | 19 | `OpenSSL` code | strings name the library |
| `0x7001554380` | `0x1f0` | 2 | `OpenSSL` code | strings name the library |
| `0x7001554620` | `0x170` | 30 | `OpenSSL` code | strings name the library |
| `0x7001554790` | `0x160` | 1 | `OpenSSL` code | strings name the library |
| `0x7001554a70` | `0xb0` | 2 | `OpenSSL` code | strings name the library |
| `0x7001554b20` | `0x50` | 4 | `OpenSSL` code | strings name the library |
| `0x7001554ce0` | `0xc0` | 3 | `OpenSSL` code | strings name the library |
| `0x7001554da0` | `0x140` | 1 | `OpenSSL` code | strings name the library |
| `0x7001555380` | `0x80` | 0 | `OpenSSL` code | strings name the library |
| `0x7001555400` | `0xf0` | 2 | `OpenSSL` code | strings name the library |
| `0x7001555730` | `0x90` | 37 | `OpenSSL` code | strings name the library |
| `0x70015557d0` | `0x90` | 74 | `OpenSSL` code | strings name the library |
| `0x7001555870` | `0x70` | 50 | `OpenSSL` code | strings name the library |
| `0x70015558e0` | `0x70` | 10 | `OpenSSL` code | strings name the library |
| `0x7001555950` | `0x140` | 8 | `OpenSSL` code | strings name the library |
| `0x7001555a90` | `0x190` | 15 | `OpenSSL` code | strings name the library |
| `0x7001555da0` | `0x230` | 36 | `OpenSSL` code | strings name the library |
| `0x7001556ac0` | `0x70` | 3 | `OpenSSL` code | strings name the library |
| `0x7001557030` | `0x90` | 11 | `OpenSSL` code | strings name the library |
| `0x70015570c0` | `0x60` | 19 | `OpenSSL` code | strings name the library |
| `0x7001557460` | `0x180` | 9 | `OpenSSL` code | strings name the library |
| `0x70015575e0` | `0x70` | 75 | `OpenSSL` code | strings name the library |
| `0x7001557650` | `0x80` | 4 | `OpenSSL` code | strings name the library |
| `0x70015576d0` | `0x1a0` | 79 | `OpenSSL` code | strings name the library |
| `0x7001557870` | `0x130` | 81 | `OpenSSL` code | strings name the library |
| `0x7001557a40` | `0x360` | 82 | `OpenSSL` code | strings name the library |
| `0x70015586a0` | `0xe0` | 7 | `OpenSSL` code | strings name the library |
| `0x7001558e70` | `0x1a0` | 3 | `OpenSSL` code | strings name the library |
| `0x7001559470` | `0x120` | 3 | `OpenSSL` code | strings name the library |
| `0x7001559590` | `0xf0` | 21 | `OpenSSL` code | strings name the library |
| `0x7001559e30` | `0x150` | 6 | `OpenSSL` code | strings name the library |
| `0x700155b170` | `0x9f0` | 2 | `OpenSSL` code | strings name the library |
| `0x700155c110` | `0x430` | 1 | `OpenSSL` code | strings name the library |
| `0x700155c540` | `0x6f0` | 11 | `OpenSSL` code | strings name the library |
| `0x700155cc30` | `0x550` | 1 | `OpenSSL` code | strings name the library |
| `0x700155d180` | `0x9c0` | 2 | `OpenSSL` code | strings name the library |
| `0x700155e610` | `0x230` | 3 | `OpenSSL` code | strings name the library |
| `0x700155e860` | `0x1d0` | 1 | `OpenSSL` code | strings name the library |
| `0x700155ea40` | `0x1d0` | 2 | `OpenSSL` code | strings name the library |
| `0x700155ec50` | `0x50` | 1 | `OpenSSL` code | strings name the library |
| `0x700155eda0` | `0x310` | 1 | `OpenSSL` code | strings name the library |
| `0x700155f250` | `0x60` | 9 | `OpenSSL` code | strings name the library |
| `0x700155f3d0` | `0x1a0` | 9 | `OpenSSL` code | strings name the library |
| `0x7001560120` | `0x70` | 1 | `OpenSSL` code | strings name the library |
| `0x7001560190` | `0x70` | 8 | `OpenSSL` code | strings name the library |
| `0x7001560200` | `0x70` | 18 | `OpenSSL` code | strings name the library |
| `0x7001560270` | `0x160` | 17 | `OpenSSL` code | strings name the library |
| `0x70015603d0` | `0x170` | 7 | `OpenSSL` code | strings name the library |
| `0x7001560720` | `0x80` | 1 | `OpenSSL` code | strings name the library |
| `0x70015607a0` | `0xc0` | 1 | `OpenSSL` code | strings name the library |
| `0x7001560860` | `0x760` | 1 | `OpenSSL` code | strings name the library |
| `0x7001560fc0` | `0x140` | 2 | `OpenSSL` code | strings name the library |
| `0x7001561100` | `0x800` | 1 | `OpenSSL` code | strings name the library |
| `0x7001561900` | `0x130` | 2 | `OpenSSL` code | strings name the library |
| `0x7001561a30` | `0x130` | 1 | `OpenSSL` code | strings name the library |
| `0x7001561b60` | `0xb0` | 1 | `OpenSSL` code | strings name the library |
| `0x7001561c10` | `0x250` | 2 | `OpenSSL` code | strings name the library |
| `0x7001561e60` | `0x240` | 2 | `OpenSSL` code | strings name the library |
| `0x70015620a0` | `0x40` | 2 | `OpenSSL` code | strings name the library |
| `0x70015620e0` | `0x160` | 2 | `OpenSSL` code | strings name the library |
| `0x7001562240` | `0xb0` | 2 | `OpenSSL` code | strings name the library |
| `0x70015622f0` | `0x160` | 2 | `OpenSSL` code | strings name the library |
| `0x7001562470` | `0x70` | 4 | `OpenSSL` code | strings name the library |
| `0x70015624e0` | `0x50` | 5 | `OpenSSL` code | strings name the library |
| `0x7001562650` | `0x70` | 0 | `OpenSSL` code | strings name the library |
| `0x70015626c0` | `0x40` | 0 | `OpenSSL` code | strings name the library |
| `0x7001562710` | `0x170` | 0 | `OpenSSL` code | strings name the library |
| `0x70015628f0` | `0x70` | 0 | `OpenSSL` code | strings name the library |
| `0x7001562960` | `0x40` | 0 | `OpenSSL` code | strings name the library |
| `0x70015629b0` | `0x130` | 0 | `OpenSSL` code | strings name the library |
| `0x7001562e10` | `0x2c0` | 1 | `OpenSSL` code | strings name the library |
| `0x70015630d0` | `0x250` | 2 | `OpenSSL` code | strings name the library |
| `0x7001563710` | `0x440` | 1 | uses "`0123456789ABCDEF`" | string in the body |
| `0x7001563b50` | `0x4a0` | 6 | `OpenSSL` code | strings name the library |
| `0x70015640b0` | `0x1e0` | 4 | uses "`B-163`" | string in the body |
| `0x7001564290` | `0x400` | 1 | `OpenSSL` code | strings name the library |
| `0x7001565bc0` | `0x110` | 0 | `OpenSSL` code | strings name the library |
| `0x7001565d60` | `0xc0` | 0 | `OpenSSL` code | strings name the library |
| `0x7001565fa0` | `0xc0` | 0 | `OpenSSL` code | strings name the library |
| `0x7001566060` | `0xe0` | 0 | `OpenSSL` code | strings name the library |
| `0x7001566af0` | `0x1a0` | 0 | `OpenSSL` code | strings name the library |
| `0x7001566c90` | `0x70` | 0 | `OpenSSL` code | strings name the library |
| `0x7001566d00` | `0x220` | 0 | `OpenSSL` code | strings name the library |
| `0x7001567110` | `0x380` | 0 | `OpenSSL` code | strings name the library |
| `0x7001567490` | `0x3a0` | 1 | `OpenSSL` code | strings name the library |
| `0x7001567c30` | `0x150` | 1 | `OpenSSL` code | strings name the library |
| `0x7001568ef0` | `0x1c0` | 2 | `OpenSSL` code | strings name the library |
| `0x7001569880` | `0x540` | 1 | `OpenSSL` code | strings name the library |
| `0x7001569e50` | `0xe0` | 15 | `OpenSSL` code | strings name the library |
| `0x7001569f30` | `0x1e0` | 1 | `OpenSSL` code | strings name the library |
| `0x700156a190` | `0x80` | 1 | `OpenSSL` code | strings name the library |
| `0x700156a370` | `0x80` | 2 | `OpenSSL` code | strings name the library |
| `0x700156a3f0` | `0x230` | 0 | `OpenSSL` code | strings name the library |
| `0x700156a810` | `0xb0` | 0 | `OpenSSL` code | strings name the library |
| `0x700156a8c0` | `0x50` | 1 | `OpenSSL` code | strings name the library |
| `0x700156a910` | `0xc0` | 0 | `OpenSSL` code | strings name the library |
| `0x700156a9d0` | `0x160` | 2 | `OpenSSL` code | strings name the library |
| `0x700156ab70` | `0x1a0` | 3 | `OpenSSL` code | strings name the library |
| `0x700156ad10` | `0x110` | 2 | `OpenSSL` code | strings name the library |
| `0x700156ae20` | `0x150` | 4 | `OpenSSL` code | strings name the library |
| `0x700156af70` | `0xc0` | 15 | `OpenSSL` code | strings name the library |
| `0x700156b030` | `0x50` | 17 | `OpenSSL` code | strings name the library |
| `0x700156b080` | `0xe0` | 2 | `OpenSSL` code | strings name the library |
| `0x700156b160` | `0x60` | 4 | `OpenSSL` code | strings name the library |
| `0x700156b1c0` | `0x2c0` | 2 | `OpenSSL` code | strings name the library |
| `0x700156b480` | `0x110` | 20 | `OpenSSL` code | strings name the library |
| `0x700156b590` | `0xb0` | 9 | `OpenSSL` code | strings name the library |
| `0x700156b6c0` | `0x1e0` | 2 | `OpenSSL` code | strings name the library |
| `0x700156bbe0` | `0xc0` | 2 | `OpenSSL` code | strings name the library |
| `0x700156bcc0` | `0x40` | 2 | `OpenSSL` code | strings name the library |
| `0x700156bd00` | `0x40` | 5 | `OpenSSL` code | strings name the library |
| `0x700156bd40` | `0x40` | 6 | `OpenSSL` code | strings name the library |
| `0x700156bd80` | `0x40` | 1 | `OpenSSL` code | strings name the library |
| `0x700156bfb0` | `0xc0` | 4 | `OpenSSL` code | strings name the library |
| `0x700156c070` | `0x80` | 7 | `OpenSSL` code | strings name the library |
| `0x700156c0f0` | `0x90` | 1 | `OpenSSL` code | strings name the library |
| `0x700156c180` | `0x150` | 8 | `OpenSSL` code | strings name the library |
| `0x700156c2d0` | `0x90` | 2 | `OpenSSL` code | strings name the library |
| `0x700156c360` | `0x150` | 15 | `OpenSSL` code | strings name the library |
| `0x700156c4b0` | `0x90` | 18 | `OpenSSL` code | strings name the library |
| `0x700156c540` | `0xf0` | 3 | `OpenSSL` code | strings name the library |
| `0x700156c630` | `0xc0` | 4 | `OpenSSL` code | strings name the library |
| `0x700156c6f0` | `0x90` | 3 | `OpenSSL` code | strings name the library |
| `0x700156c780` | `0x90` | 2 | `OpenSSL` code | strings name the library |
| `0x700156c810` | `0xb0` | 1 | `OpenSSL` code | strings name the library |
| `0x700156c8c0` | `0x1d0` | 1 | `OpenSSL` code | strings name the library |
| `0x700156cc50` | `0xb0` | 2 | `OpenSSL` code | strings name the library |
| `0x700156cd00` | `0x650` | 2 | `OpenSSL` code | strings name the library |
| `0x700156d480` | `0xb60` | 2 | `OpenSSL` code | strings name the library |
| `0x700156dfe0` | `0xc0` | 2 | `OpenSSL` code | strings name the library |
| `0x700156e0a0` | `0xc0` | 2 | `OpenSSL` code | strings name the library |
| `0x700156e160` | `0xc0` | 2 | `OpenSSL` code | strings name the library |
| `0x700156e220` | `0xf0` | 3 | `OpenSSL` code | strings name the library |
| `0x700156e310` | `0x270` | 1 | `OpenSSL` code | strings name the library |
| `0x700156e580` | `0x330` | 1 | `OpenSSL` code | strings name the library |
| `0x700156e8b0` | `0x340` | 1 | `OpenSSL` code | strings name the library |
| `0x700156ebf0` | `0x50` | 0 | `OpenSSL` code | strings name the library |
| `0x700156ec40` | `0x2d0` | 0 | `OpenSSL` code | strings name the library |
| `0x700156efa0` | `0x440` | 2 | `OpenSSL` code | strings name the library |
| `0x700156f3e0` | `0x500` | 0 | `OpenSSL` code | strings name the library |
| `0x700156f8e0` | `0xf0` | 0 | `OpenSSL` code | strings name the library |
| `0x700156f9d0` | `0x410` | 0 | `OpenSSL` code | strings name the library |
| `0x700156fde0` | `0x40` | 1 | `OpenSSL` code | strings name the library |
| `0x700156fe20` | `0x50` | 1 | `OpenSSL` code | strings name the library |
| `0x700156fe70` | `0x40` | 1 | `OpenSSL` code | strings name the library |
| `0x700156feb0` | `0x40` | 1 | `OpenSSL` code | strings name the library |
| `0x7001570060` | `0x160` | 0 | `OpenSSL` code | strings name the library |
| `0x70015701c0` | `0x50` | 0 | `OpenSSL` code | strings name the library |
| `0x7001570210` | `0x50` | 0 | `OpenSSL` code | strings name the library |
| `0x7001570260` | `0x120` | 0 | `OpenSSL` code | strings name the library |
| `0x7001570380` | `0x50` | 0 | `OpenSSL` code | strings name the library |
| `0x70015703d0` | `0x50` | 0 | `OpenSSL` code | strings name the library |
| `0x7001570420` | `0x60` | 0 | `OpenSSL` code | strings name the library |
| `0x70015704a0` | `0x160` | 0 | `OpenSSL` code | strings name the library |
| `0x7001570600` | `0xe0` | 0 | `OpenSSL` code | strings name the library |
| `0x70015706e0` | `0xd0` | 0 | `OpenSSL` code | strings name the library |
| `0x70015707b0` | `0x3c0` | 1 | `OpenSSL` code | strings name the library |
| `0x7001570b70` | `0x2f0` | 1 | `OpenSSL` code | strings name the library |
| `0x7001570e60` | `0x2c0` | 1 | `OpenSSL` code | strings name the library |
| `0x7001571120` | `0x6f0` | 1 | `OpenSSL` code | strings name the library |
| `0x7001571be0` | `0x1b0` | 2 | `OpenSSL` code | strings name the library |
| `0x7001571ee0` | `0x200` | 0 | `OpenSSL` code | strings name the library |
| `0x7001572530` | `0xa0` | 0 | `OpenSSL` code | strings name the library |
| `0x70015725d0` | `0x300` | 0 | `OpenSSL` code | strings name the library |
| `0x7001573820` | `0x140` | 0 | `OpenSSL` code | strings name the library |
| `0x7001573960` | `0x440` | 0 | `OpenSSL` code | strings name the library |
| `0x7001573da0` | `0x150` | 0 | `OpenSSL` code | strings name the library |
| `0x7001573ef0` | `0x190` | 0 | `OpenSSL` code | strings name the library |
| `0x7001574d20` | `0xd0` | 3 | `OpenSSL` code | strings name the library |
| `0x7001574df0` | `0x100` | 14 | `OpenSSL` code | strings name the library |
| `0x7001574ef0` | `0x110` | 26 | `OpenSSL` code | strings name the library |
| `0x7001575060` | `0xe0` | 3 | `OpenSSL` code | strings name the library |
| `0x7001575170` | `0xe0` | 3 | `OpenSSL` code | strings name the library |
| `0x7001575250` | `0xb0` | 6 | `OpenSSL` code | strings name the library |
| `0x7001575300` | `0x90` | 1 | `OpenSSL` code | strings name the library |
| `0x7001575390` | `0xc0` | 1 | `OpenSSL` code | strings name the library |
| `0x7001575470` | `0x40` | 2 | `OpenSSL` code | strings name the library |
| `0x70015754b0` | `0x40` | 2 | `OpenSSL` code | strings name the library |
| `0x7001575750` | `0xb0` | 1 | `OpenSSL` code | strings name the library |
| `0x7001575800` | `0xa0` | 1 | `OpenSSL` code | strings name the library |
| `0x70015758a0` | `0x1c0` | 3 | `OpenSSL` code | strings name the library |
| `0x7001575a60` | `0x150` | 1 | `OpenSSL` code | strings name the library |
| `0x7001575bb0` | `0x320` | 1 | `OpenSSL` code | strings name the library |
| `0x7001575f10` | `0x3b0` | 1 | `OpenSSL` code | strings name the library |
| `0x70015762c0` | `0x260` | 2 | `OpenSSL` code | strings name the library |
| `0x7001576650` | `0x70` | 1 | `OpenSSL` code | strings name the library |
| `0x7001576750` | `0xe0` | 1 | `OpenSSL` code | strings name the library |
| `0x7001576830` | `0xe0` | 0 | compares a name using strlen and strncasecmp | body read (batch 182) |
| `0x7001576910` | `0x290` | 18 | `OpenSSL` code | strings name the library |
| `0x7001576bf0` | `0x50` | 0 | `OpenSSL` code | strings name the library |
| `0x7001577080` | `0x70` | 1 | `OpenSSL` code | strings name the library |
| `0x7001577160` | `0x1c0` | 2 | `OpenSSL` code | strings name the library |
| `0x7001577320` | `0x340` | 3 | uses "subgroup factor:" | string in the body |
| `0x7001577660` | `0x1b0` | 0 | `OpenSSL` code | strings name the library |
| `0x7001577810` | `0x170` | 0 | `OpenSSL` code | strings name the library |
| `0x7001577a60` | `0x180` | 0 | `OpenSSL` code | strings name the library |
| `0x7001577be0` | `0x180` | 0 | `OpenSSL` code | strings name the library |
| `0x7001577da0` | `0xa0` | 0 | `OpenSSL` code | strings name the library |
| `0x7001577fd0` | `0x40` | 0 | `OpenSSL` code | strings name the library |
| `0x7001578020` | `0x880` | 0 | `OpenSSL` code | strings name the library |
| `0x70015788b0` | `0x1a0` | 1 | `OpenSSL` code | strings name the library |
| `0x7001578a50` | `0xf0` | 16 | `OpenSSL` code | strings name the library |
| `0x7001578ed0` | `0x240` | 0 | `OpenSSL` code | strings name the library |
| `0x7001579110` | `0x1c0` | 0 | `OpenSSL` code | strings name the library |
| `0x7001579440` | `0x130` | 1 | `OpenSSL` code | strings name the library |
| `0x7001579760` | `0xa0` | 1 | `OpenSSL` code | strings name the library |
| `0x7001579930` | `0x150` | 3 | uses "`%02x%s`" | string in the body |
| `0x7001579a80` | `0x1d0` | 5 | `OpenSSL` code | strings name the library |
| `0x7001579e60` | `0xd0` | 4 | `OpenSSL` code | strings name the library |
| `0x7001579f50` | `0x120` | 4 | `OpenSSL` code | strings name the library |
| `0x700157a2f0` | `0x70` | 1 | `OpenSSL` code | strings name the library |
| `0x700157a440` | `0x320` | 2 | `OpenSSL` code | strings name the library |
| `0x700157acb0` | `0x4a0` | 0 | `OpenSSL` code | strings name the library |
| `0x700157b150` | `0x100` | 0 | `OpenSSL` code | strings name the library |
| `0x700157b250` | `0x80` | 0 | `OpenSSL` code | strings name the library |
| `0x700157b2e0` | `0x40` | 1 | uses "`(unknown)`" | string in the body |
| `0x700157b740` | `0x360` | 1 | `OpenSSL` code | strings name the library |
| `0x700157bb60` | `0x320` | 1 | `OpenSSL` code | strings name the library |
| `0x700157be80` | `0x290` | 1 | uses "`\W%08lX`" | string in the body |
| `0x700157c120` | `0x490` | 2 | `OpenSSL` code | strings name the library |
| `0x700157cde0` | `0x70` | 2 | `OpenSSL` code | strings name the library |
| `0x700157ce50` | `0x100` | 2 | `OpenSSL` code | strings name the library |
| `0x700157cf90` | `0x1c0` | 0 | `OpenSSL` code | strings name the library |
| `0x700157d150` | `0x1a0` | 0 | `OpenSSL` code | strings name the library |
| `0x700157d330` | `0x200` | 0 | `OpenSSL` code | strings name the library |
| `0x700157d530` | `0x180` | 0 | `OpenSSL` code | strings name the library |
| `0x700157d6f0` | `0x70` | 0 | `OpenSSL` code | strings name the library |
| `0x700157d900` | `0x130` | 0 | uses "r:   " | string in the body |
| `0x700157dbd0` | `0x70` | 0 | `OpenSSL` code | strings name the library |
| `0x700157dc50` | `0x160` | 3 | uses "`Private-Key`" | string in the body |
| `0x700157ddc0` | `0x70` | 1 | `OpenSSL` code | strings name the library |
| `0x700157de30` | `0x50` | 2 | `OpenSSL` code | strings name the library |
| `0x700157dee0` | `0x90` | 1 | `OpenSSL` code | strings name the library |
| `0x700157df70` | `0x170` | 1 | `OpenSSL` code | strings name the library |
| `0x700157e180` | `0x1b0` | 1 | `OpenSSL` code | strings name the library |
| `0x700157e330` | `0xd0` | 7 | `OpenSSL` code | strings name the library |
| `0x700157e680` | `0x320` | 0 | `OpenSSL` code | strings name the library |
| `0x700157e9b0` | `0x300` | 0 | `OpenSSL` code | strings name the library |
| `0x700157ecf0` | `0x320` | 2 | `OpenSSL` code | strings name the library |
| `0x700157f0d0` | `0x640` | 1 | `OpenSSL` code | strings name the library |
| `0x700157f710` | `0x100` | 0 | `OpenSSL` code | strings name the library |
| `0x700157f810` | `0x150` | 0 | `OpenSSL` code | strings name the library |
| `0x700157f9f0` | `0x110` | 0 | `OpenSSL` code | strings name the library |
| `0x700157fb00` | `0x1c0` | 0 | `OpenSSL` code | strings name the library |
| `0x700157fd90` | `0x70` | 0 | `OpenSSL` code | strings name the library |
| `0x700157ff50` | `0x910` | 0 | `OpenSSL` code | strings name the library |

</details>
<details>
<summary><code>0x7001580000</code> to <code>0x70015bffff</code> · 244 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| `0x7001580860` | `0x70` | 0 | `OpenSSL` code | strings name the library |
| `0x70015808e0` | `0x40` | 0 | `OpenSSL` code | strings name the library |
| `0x7001580930` | `0x50` | 0 | `OpenSSL` code | strings name the library |
| `0x7001580980` | `0x260` | 3 | `OpenSSL` code | strings name the library |
| `0x7001580be0` | `0x140` | 3 | `OpenSSL` code | strings name the library |
| `0x7001580d20` | `0x140` | 2 | `OpenSSL` code | strings name the library |
| `0x7001580e60` | `0x1c0` | 1 | `OpenSSL` code | strings name the library |
| `0x7001581020` | `0x490` | 1 | uses "Generator (uncompressed):" | string in the body |
| `0x70015814b0` | `0x180` | 1 | uses "`%02x%s`" | string in the body |
| `0x7001581630` | `0x70` | 1 | `OpenSSL` code | strings name the library |
| `0x70015816d0` | `0xa0` | 3 | `OpenSSL` code | strings name the library |
| `0x7001581770` | `0x80` | 3 | `OpenSSL` code | strings name the library |
| `0x7001581ef0` | `0x150` | 0 | `OpenSSL` code | strings name the library |
| `0x7001582190` | `0x140` | 0 | `OpenSSL` code | strings name the library |
| `0x7001582390` | `0x90` | 0 | `OpenSSL` code | strings name the library |
| `0x7001582420` | `0x1a0` | 0 | `OpenSSL` code | strings name the library |
| `0x70015825e0` | `0xf0` | 0 | `OpenSSL` code | strings name the library |
| `0x70015828a0` | `0xb0` | 0 | `OpenSSL` code | strings name the library |
| `0x7001582ab0` | `0xf0` | 0 | `OpenSSL` code | strings name the library |
| `0x7001582bb0` | `0xf0` | 0 | `OpenSSL` code | strings name the library |
| `0x7001582ca0` | `0x80` | 0 | `OpenSSL` code | strings name the library |
| `0x7001582d20` | `0xa0` | 0 | `OpenSSL` code | strings name the library |
| `0x7001582e30` | `0xb0` | 0 | `OpenSSL` code | strings name the library |
| `0x7001582f50` | `0x310` | 4 | `OpenSSL` code | strings name the library |
| `0x7001583260` | `0x1e0` | 2 | uses "`%*s%s Private-Key:` " | string in the body |
| `0x7001583450` | `0x10` | 16 | aborts the process via abort(), never returns | body read (batch 183) |
| `0x70015923f0` | `0x3d0` | 1 | uses "`SigEd448`" | string in the body |
| `0x70015927c0` | `0x220` | 1 | uses "`SigEd448`" | string in the body |
| `0x7001592df0` | `0x70` | 1 | `OpenSSL` code | strings name the library |
| `0x7001592ef0` | `0x2d0` | 2 | uses "`unknown`" | string in the body |
| `0x70015932d0` | `0xf0` | 714 | `OpenSSL` code | strings name the library |
| `0x70015933c0` | `0x150` | 8 | `OpenSSL` code | strings name the library |
| `0x7001593510` | `0xb0` | 26 | `OpenSSL` code | strings name the library |
| `0x70015935e0` | `0x2d0` | 4 | `OpenSSL` code | strings name the library |
| `0x7001593910` | `0x1f0` | 5 | uses "`error:%08lX:%s:%s:%s`" | string in the body |
| `0x7001593cd0` | `0x330` | 2 | `OpenSSL` code | strings name the library |
| `0x70015940c0` | `0x1a0` | 1 | `OpenSSL` code | strings name the library |
| `0x70015942b0` | `0x130` | 7 | `OpenSSL` code | strings name the library |
| `0x7001594510` | `0xe0` | 11 | `OpenSSL` code | strings name the library |
| `0x70015945f0` | `0x20` | 42 | `OpenSSL` code | strings name the library |
| `0x7001594610` | `0x30` | 51 | `OpenSSL` code | strings name the library |
| `0x7001594670` | `0x280` | 24 | `OpenSSL` code | strings name the library |
| `0x7001594910` | `0xb0` | 6 | `OpenSSL` code | strings name the library |
| `0x70015949c0` | `0xa0` | 19 | `OpenSSL` code | strings name the library |
| `0x7001594a60` | `0xd0` | 4 | `OpenSSL` code | strings name the library |
| `0x7001594b60` | `0x1c0` | 11 | `OpenSSL` code | strings name the library |
| `0x7001594d20` | `0x150` | 11 | `OpenSSL` code | strings name the library |
| `0x7001594fe0` | `0x70` | 1 | `OpenSSL` code | strings name the library |
| `0x70015952c0` | `0xf0` | 0 | `OpenSSL` code | strings name the library |
| `0x7001595cd0` | `0x70` | 0 | `OpenSSL` code | strings name the library |
| `0x7001595d40` | `0x460` | 0 | `OpenSSL` code | strings name the library |
| `0x70015961a0` | `0x160` | 0 | `OpenSSL` code | strings name the library |
| `0x7001596c50` | `0x200` | 0 | `OpenSSL` code | strings name the library |
| `0x7001596fd0` | `0x2e0` | 0 | `OpenSSL` code | strings name the library |
| `0x7001597e50` | `0x400` | 0 | `OpenSSL` code | strings name the library |
| `0x700159b3c0` | `0x20` | 2 | `OpenSSL` code | strings name the library |
| `0x700159b400` | `0x3a0` | 1 | `OpenSSL` code | strings name the library |
| `0x700159b7a0` | `0x150` | 1 | uses "`veRig_Proxies`" | string in the body |
| `0x700159bdc0` | `0xb0` | 3 | `OpenSSL` code | strings name the library |
| `0x700159be70` | `0x20` | 9 | `OpenSSL` code | strings name the library |
| `0x700159be90` | `0xb0` | 17 | `OpenSSL` code | strings name the library |
| `0x700159bf40` | `0x460` | 15 | `OpenSSL` code | strings name the library |
| `0x700159c3a0` | `0xb0` | 14 | `OpenSSL` code | strings name the library |
| `0x700159c460` | `0x40` | 2 | `OpenSSL` code | strings name the library |
| `0x700159c4a0` | `0x2d0` | 3 | `OpenSSL` code | strings name the library |
| `0x700159c780` | `0x180` | 3 | `OpenSSL` code | strings name the library |
| `0x700159c900` | `0x240` | 3 | `OpenSSL` code | strings name the library |
| `0x700159cba0` | `0x300` | 3 | `OpenSSL` code | strings name the library |
| `0x700159cea0` | `0xf0` | 3 | `OpenSSL` code | strings name the library |
| `0x700159cf90` | `0x200` | 1 | `OpenSSL` code | strings name the library |
| `0x700159d2c0` | `0x70` | 1 | `OpenSSL` code | strings name the library |
| `0x700159d340` | `0x1a0` | 2 | `OpenSSL` code | strings name the library |
| `0x700159d500` | `0xb0` | 0 | `OpenSSL` code | strings name the library |
| `0x700159d5b0` | `0x180` | 3 | `OpenSSL` code | strings name the library |
| `0x700159d730` | `0x100` | 1 | `OpenSSL` code | strings name the library |
| `0x700159daf0` | `0x40` | 59 | `OpenSSL` code | strings name the library |
| `0x700159db30` | `0x40` | 1 | `OpenSSL` code | strings name the library |
| `0x700159dd20` | `0xb0` | 2 | `OpenSSL` code | strings name the library |
| `0x700159de20` | `0xe0` | 1 | `OpenSSL` code | strings name the library |
| `0x700159df00` | `0x200` | 1 | `OpenSSL` code | strings name the library |
| `0x700159e1f0` | `0x210` | 0 | `OpenSSL` code | strings name the library |
| `0x700159e930` | `0xf0` | 0 | vtable method: copies buffer at `+0xc8` sized `+0xd8`, returns 1 | body read (batch 184) |
| `0x700159ea20` | `0xa0` | 0 | vtable method: memset buffer at `+0xe0`, checks `+0xd0` | body read (batch 184) |
| `0x700159ebc0` | `0x220` | 2 | `OpenSSL` code | strings name the library |
| `0x700159f330` | `0x30` | 0 | `OpenSSL` code | strings name the library |
| `0x700159f500` | `0x300` | 0 | `OpenSSL` code | strings name the library |
| `0x700159f810` | `0x3a0` | 2 | parses a name with strlen and fills fields via `f_70015a7f90` | body read (batch 184) |
| `0x700159fbb0` | `0x170` | 0 | `OpenSSL` code | strings name the library |
| `0x700159fd20` | `0x250` | 0 | `OpenSSL` code | strings name the library |
| `0x700159ffd0` | `0x130` | 8 | `OpenSSL` code | strings name the library |
| `0x70015a0210` | `0xd0` | 16 | `OpenSSL` code | strings name the library |
| `0x70015a0300` | `0x160` | 5 | `OpenSSL` code | strings name the library |
| `0x70015a0460` | `0x190` | 7 | `OpenSSL` code | strings name the library |
| `0x70015a05f0` | `0xc0` | 55 | `OpenSSL` code | strings name the library |
| `0x70015a07d0` | `0x50` | 1 | `OpenSSL` code | strings name the library |
| `0x70015a0820` | `0x50` | 2 | `OpenSSL` code | strings name the library |
| `0x70015a08d0` | `0x50` | 2 | `OpenSSL` code | strings name the library |
| `0x70015a0920` | `0x70` | 2 | `OpenSSL` code | strings name the library |
| `0x70015a09f0` | `0x90` | 12 | `OpenSSL` code | strings name the library |
| `0x70015a0b00` | `0x50` | 3 | `OpenSSL` code | strings name the library |
| `0x70015a0c30` | `0x4f0` | 2 | `OpenSSL` code | strings name the library |
| `0x70015a14d0` | `0xa0` | 1 | `OpenSSL` code | strings name the library |
| `0x70015a1570` | `0x170` | 2 | `OpenSSL` code | strings name the library |
| `0x70015a16e0` | `0xa0` | 1 | `OpenSSL` code | strings name the library |
| `0x70015a1780` | `0x80` | 1 | `OpenSSL` code | strings name the library |
| `0x70015a1800` | `0xa0` | 1 | `OpenSSL` code | strings name the library |
| `0x70015a18a0` | `0x170` | 1 | `OpenSSL` code | strings name the library |
| `0x70015a1a10` | `0xa0` | 1 | `OpenSSL` code | strings name the library |
| `0x70015a1ab0` | `0x170` | 1 | `OpenSSL` code | strings name the library |
| `0x70015a1c20` | `0xa0` | 4 | `OpenSSL` code | strings name the library |
| `0x70015a1cc0` | `0x1f0` | 4 | `OpenSSL` code | strings name the library |
| `0x70015a1eb0` | `0x150` | 4 | `OpenSSL` code | strings name the library |
| `0x70015a2000` | `0xa0` | 1 | `OpenSSL` code | strings name the library |
| `0x70015a20a0` | `0x100` | 1 | `OpenSSL` code | strings name the library |
| `0x70015a21a0` | `0xa0` | 2 | `OpenSSL` code | strings name the library |
| `0x70015a2240` | `0xf0` | 2 | `OpenSSL` code | strings name the library |
| `0x70015a2380` | `0x160` | 1 | `OpenSSL` code | strings name the library |
| `0x70015a24e0` | `0x20` | 1 | `OpenSSL` code | strings name the library |
| `0x70015a2510` | `0x210` | 2 | `OpenSSL` code | strings name the library |
| `0x70015a2730` | `0x170` | 2 | `OpenSSL` code | strings name the library |
| `0x70015a28a0` | `0x70` | 12 | `OpenSSL` code | strings name the library |
| `0x70015a2910` | `0x110` | 23 | `OpenSSL` code | strings name the library |
| `0x70015a2a20` | `0x90` | 2 | `OpenSSL` code | strings name the library |
| `0x70015a2ab0` | `0x70` | 7 | measures string with strlen and tests it non-empty | body read (batch 184) |
| `0x70015a2b20` | `0xa0` | 7 | `OpenSSL` code | strings name the library |
| `0x70015a2c30` | `0xa0` | 0 | `OpenSSL` code | strings name the library |
| `0x70015a2cd0` | `0x140` | 0 | `OpenSSL` code | strings name the library |
| `0x70015a2e10` | `0x60` | 0 | `OpenSSL` code | strings name the library |
| `0x70015a30c0` | `0xc0` | 0 | `OpenSSL` code | strings name the library |
| `0x70015a3180` | `0x1a0` | 0 | `OpenSSL` code | strings name the library |
| `0x70015a3320` | `0x2c0` | 0 | `OpenSSL` code | strings name the library |
| `0x70015a35e0` | `0x1f0` | 0 | `OpenSSL` code | strings name the library |
| `0x70015a37d0` | `0x130` | 2 | `OpenSSL` code | strings name the library |
| `0x70015a3ab0` | `0x1f0` | 1 | `OpenSSL` code | strings name the library |
| `0x70015a3ca0` | `0x810` | 2 | `OpenSSL` code | strings name the library |
| `0x70015a44b0` | `0x9d0` | 1 | `OpenSSL` code | strings name the library |
| `0x70015a4e80` | `0x320` | 1 | `OpenSSL` code | strings name the library |
| `0x70015a51a0` | `0x60` | 0 | `OpenSSL` code | strings name the library |
| `0x70015a5200` | `0x90` | 0 | `OpenSSL` code | strings name the library |
| `0x70015a5290` | `0x20` | 0 | `OpenSSL` code | strings name the library |
| `0x70015a53a0` | `0x80` | 0 | `OpenSSL` code | strings name the library |
| `0x70015a5560` | `0x270` | 0 | `OpenSSL` code | strings name the library |
| `0x70015a57d0` | `0x120` | 0 | `OpenSSL` code | strings name the library |
| `0x70015a5a60` | `0x70` | 0 | `OpenSSL` code | strings name the library |
| `0x70015a5ad0` | `0x110` | 0 | `OpenSSL` code | strings name the library |
| `0x70015a5be0` | `0x70` | 0 | `OpenSSL` code | strings name the library |
| `0x70015a5c50` | `0xb0` | 0 | `OpenSSL` code | strings name the library |
| `0x70015a5d00` | `0xf0` | 0 | `OpenSSL` code | strings name the library |
| `0x70015a5df0` | `0x110` | 0 | `OpenSSL` code | strings name the library |
| `0x70015a5f70` | `0x1f0` | 0 | `OpenSSL` code | strings name the library |
| `0x70015a6160` | `0x450` | 0 | `OpenSSL` code | strings name the library |
| `0x70015a65b0` | `0x1c0` | 0 | `OpenSSL` code | strings name the library |
| `0x70015a6770` | `0x100` | 1 | `OpenSSL` code | strings name the library |
| `0x70015a6c20` | `0x100` | 0 | uses "`cipher`" | string in the body |
| `0x70015a6d60` | `0x1d0` | 3 | `OpenSSL` code | strings name the library |
| `0x70015a6f30` | `0x210` | 14 | `OpenSSL` code | strings name the library |
| `0x70015a7190` | `0x2b0` | 2 | `OpenSSL` code | strings name the library |
| `0x70015a7440` | `0xd0` | 4 | `OpenSSL` code | strings name the library |
| `0x70015a7510` | `0x280` | 20 | `OpenSSL` code | strings name the library |
| `0x70015a77e0` | `0x40` | 5 | returns 0 or getenv(`x0`) depending on `f_70015ee0b0` | body read (batch 184) |
| `0x70015a7960` | `0xb0` | 0 | copies into buffer at `+0x28` with bounds check | body read (batch 184) |
| `0x70015a7a10` | `0xb0` | 0 | `OpenSSL` code | strings name the library |
| `0x70015a7ac0` | `0x180` | 0 | `OpenSSL` code | strings name the library |
| `0x70015a7c40` | `0x80` | 0 | `OpenSSL` code | strings name the library |
| `0x70015a7ea0` | `0xb0` | 0 | uses "`hexkey`" | string in the body |
| `0x70015a7f90` | `0x260` | 6 | builds object from length-delimited input using memcpy | body read (batch 184) |
| `0x70015a82e0` | `0xa0` | 7 | `OpenSSL` code | strings name the library |
| `0x70015a8440` | `0x70` | 7 | `OpenSSL` code | strings name the library |
| `0x70015a8580` | `0x170` | 1 | `OpenSSL` code | strings name the library |
| `0x70015a8730` | `0x180` | 5 | `OpenSSL` code | strings name the library |
| `0x70015a88b0` | `0x3e0` | 12 | `OpenSSL` code | strings name the library |
| `0x70015a8ef0` | `0x80` | 1 | `OpenSSL` code | strings name the library |
| `0x70015a8f70` | `0x60` | 0 | `OpenSSL` code | strings name the library |
| `0x70015a8fd0` | `0x3e0` | 1 | `OpenSSL` code | strings name the library |
| `0x70015a9410` | `0x230` | 1 | `OpenSSL` code | strings name the library |
| `0x70015a9640` | `0x100` | 1 | `OpenSSL` code | strings name the library |
| `0x70015a9850` | `0xa0` | 1 | `OpenSSL` code | strings name the library |
| `0x70015a98f0` | `0x1a0` | 0 | uses "`PKEY_CRYPTO`" | string in the body |
| `0x70015a9cb0` | `0x440` | 1 | `OpenSSL` code | strings name the library |
| `0x70015aa0f0` | `0x100` | 1 | `OpenSSL` code | strings name the library |
| `0x70015aa1f0` | `0xa0` | 1 | `OpenSSL` code | strings name the library |
| `0x70015aa2c0` | `0x130` | 2 | `OpenSSL` code | strings name the library |
| `0x70015aa400` | `0x1b0` | 11 | `OpenSSL` code | strings name the library |
| `0x70015aa5b0` | `0x70` | 6 | `OpenSSL` code | strings name the library |
| `0x70015aa620` | `0xc0` | 1 | `OpenSSL` code | strings name the library |
| `0x70015aa6e0` | `0x190` | 1 | `OpenSSL` code | strings name the library |
| `0x70015aa8d0` | `0x70` | 1 | `OpenSSL` code | strings name the library |
| `0x70015aa960` | `0x40` | 1 | `OpenSSL` code | strings name the library |
| `0x70015aa9d0` | `0x80` | 0 | `OpenSSL` code | strings name the library |
| `0x70015aaa80` | `0x40` | 0 | `OpenSSL` code | strings name the library |
| `0x70015aaae0` | `0xb60` | 1 | `OpenSSL` code | strings name the library |
| `0x70015ab6a0` | `0xd0` | 0 | `OpenSSL` code | strings name the library |
| `0x70015ab7f0` | `0x530` | 1 | `OpenSSL` code | strings name the library |
| `0x70015abd80` | `0x30` | 0 | uses "`[%s] %s=%s` " | string in the body |
| `0x70015abe30` | `0xa0` | 1 | `OpenSSL` code | strings name the library |
| `0x70015abed0` | `0xd0` | 3 | uses "`default`" | string in the body |
| `0x70015ac030` | `0x90` | 0 | compares two names: pointer equality then strcmp | body read (batch 184) |
| `0x70015ac150` | `0xf0` | 0 | `OpenSSL` code | strings name the library |
| `0x70015ac240` | `0x100` | 1 | `OpenSSL` code | strings name the library |
| `0x70015ac3e0` | `0x150` | 2 | `OpenSSL` code | strings name the library |
| `0x70015ac530` | `0x140` | 5 | `OpenSSL` code | strings name the library |
| `0x70015ac670` | `0x1e0` | 2 | `OpenSSL` code | strings name the library |
| `0x70015ac850` | `0xe0` | 1 | `OpenSSL` code | strings name the library |
| `0x70015ac930` | `0xb0` | 2 | `OpenSSL` code | strings name the library |
| `0x70015ac9e0` | `0x60` | 1 | `OpenSSL` code | strings name the library |
| `0x70015aca40` | `0xf0` | 1 | `OpenSSL` code | strings name the library |
| `0x70015ad0f0` | `0x920` | 1 | uses "des-ede-ecb" | string in the body |
| `0x70015b1d50` | `0x170` | 0 | `OpenSSL` code | strings name the library |
| `0x70015b4730` | `0xd0` | 0 | `OpenSSL` code | strings name the library |
| `0x70015b5a70` | `0x140` | 0 | `OpenSSL` code | strings name the library |
| `0x70015b5e60` | `0x60` | 0 | `OpenSSL` code | strings name the library |
| `0x70015b5ec0` | `0x4c0` | 0 | `OpenSSL` code | strings name the library |
| `0x70015b6380` | `0x100` | 0 | `OpenSSL` code | strings name the library |
| `0x70015b7b10` | `0xf0` | 0 | `OpenSSL` code | strings name the library |
| `0x70015b8c30` | `0x2d0` | 0 | `OpenSSL` code | strings name the library |
| `0x70015b8f00` | `0x140` | 1 | uses "`RSA-SHA1-2`" | string in the body |
| `0x70015bc8c0` | `0x20` | 1 | calls five config initialisers: oid_section, stbl_section, engines, alg_section, ssl_conf | body read (batch 185) |
| `0x70015bc8e0` | `0x20` | 1 | uses "`oid_section`" | string in the body |
| `0x70015bc900` | `0x1d0` | 0 | `OpenSSL` code | strings name the library |
| `0x70015bcae0` | `0x20` | 1 | uses "`stbl_section`" | string in the body |
| `0x70015bcb00` | `0x370` | 0 | `OpenSSL` code | strings name the library |
| `0x70015bce80` | `0x50` | 1 | `OpenSSL` code | strings name the library |
| `0x70015bced0` | `0x830` | 1 | `OpenSSL` code | strings name the library |
| `0x70015bd720` | `0x140` | 0 | compares section names with strncmp then calls `f_700154af00` | body read (batch 185) |
| `0x70015bd860` | `0x4a0` | 0 | `OpenSSL` code | strings name the library |
| `0x70015bdd00` | `0x140` | 1 | `OpenSSL` code | strings name the library |
| `0x70015bde40` | `0xf0` | 1 | `OpenSSL` code | strings name the library |
| `0x70015bdf30` | `0xd0` | 0 | `OpenSSL` code | strings name the library |
| `0x70015be130` | `0x1c0` | 1 | `OpenSSL` code | strings name the library |
| `0x70015be310` | `0x20` | 0 | `OpenSSL` code | strings name the library |
| `0x70015be360` | `0x20` | 1 | uses "`engines`" | string in the body |
| `0x70015be380` | `0x470` | 0 | `OpenSSL` code | strings name the library |
| `0x70015be840` | `0x20` | 1 | uses "`alg_section`" | string in the body |
| `0x70015be860` | `0x180` | 0 | `OpenSSL` code | strings name the library |
| `0x70015bea10` | `0x90` | 1 | finds an entry by name with strcmp over the list at `+0xf98` | body read (batch 185) |
| `0x70015beac0` | `0x20` | 1 | uses "`ssl_conf`" | string in the body |
| `0x70015beae0` | `0x2a0` | 0 | `OpenSSL` code | strings name the library |
| `0x70015bed80` | `0x140` | 1 | `OpenSSL` code | strings name the library |
| `0x70015beed0` | `0x120` | 1 | `OpenSSL` code | strings name the library |
| `0x70015bf5f0` | `0x50` | 2 | `OpenSSL` code | strings name the library |
| `0x70015bf6b0` | `0xe0` | 1 | uses "`Dynamic engine loading support`" | string in the body |
| `0x70015bf7b0` | `0x760` | 0 | `OpenSSL` code | strings name the library |
| `0x70015bff10` | `0x70` | 0 | `OpenSSL` code | strings name the library |
| `0x70015bff90` | `0x70` | 0 | `OpenSSL` code | strings name the library |

</details>
<details>
<summary><code>0x70015c0000</code> to <code>0x70015fffff</code> · 301 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| `0x70015c0000` | `0x60` | 0 | `OpenSSL` code | strings name the library |
| `0x70015c0060` | `0x70` | 0 | `OpenSSL` code | strings name the library |
| `0x70015c00d0` | `0x1d0` | 0 | `OpenSSL` code | strings name the library |
| `0x70015c02a0` | `0x1d0` | 0 | `OpenSSL` code | strings name the library |
| `0x70015c0470` | `0x240` | 0 | `OpenSSL` code | strings name the library |
| `0x70015c0890` | `0x90` | 0 | `OpenSSL` code | strings name the library |
| `0x70015c0920` | `0x50` | 0 | `OpenSSL` code | strings name the library |
| `0x70015c0970` | `0xb0` | 0 | `OpenSSL` code | strings name the library |
| `0x70015c0a20` | `0x270` | 1 | `OpenSSL` code | strings name the library |
| `0x70015c0c90` | `0x320` | 0 | `OpenSSL` code | strings name the library |
| `0x70015c0fb0` | `0xb0` | 1 | `OpenSSL` code | strings name the library |
| `0x70015c1060` | `0x70` | 0 | `OpenSSL` code | strings name the library |
| `0x70015c10d0` | `0x50` | 0 | `OpenSSL` code | strings name the library |
| `0x70015c1120` | `0x260` | 0 | `OpenSSL` code | strings name the library |
| `0x70015c1380` | `0x160` | 0 | `OpenSSL` code | strings name the library |
| `0x70015c14e0` | `0x1b0` | 0 | `OpenSSL` code | strings name the library |
| `0x70015c1960` | `0xf0` | 6 | `OpenSSL` code | strings name the library |
| `0x70015c1ac0` | `0xc0` | 3 | `OpenSSL` code | strings name the library |
| `0x70015c1b80` | `0x290` | 8 | `OpenSSL` code | strings name the library |
| `0x70015c1e10` | `0x240` | 3 | `OpenSSL` code | strings name the library |
| `0x70015c76b0` | `0x720` | 1 | `OpenSSL` code | strings name the library |
| `0x70015c7dd0` | `0xc0` | 1 | `OpenSSL` code | strings name the library |
| `0x70015c8290` | `0x1b0` | 3 | `OpenSSL` code | strings name the library |
| `0x70015c8a70` | `0x50` | 1 | `OpenSSL` code | strings name the library |
| `0x70015c9960` | `0x50` | 31 | duplicates a C string with strlen, `f_70015c3b00` and strcpy | body read (batch 186) |
| `0x70015c9a90` | `0xa0` | 33 | `OpenSSL` code | strings name the library |
| `0x70015c9cb0` | `0x160` | 5 | `OpenSSL` code | strings name the library |
| `0x70015c9e10` | `0xe0` | 2 | `OpenSSL` code | strings name the library |
| `0x70015c9ef0` | `0x20` | 1 | wraps strerror_r and reports success as 1 | body read (batch 186) |
| `0x70015c9f10` | `0x30` | 5 | wraps gmtime_r and returns NULL on failure | body read (batch 186) |
| `0x70015ca700` | `0x140` | 5 | `OpenSSL` code | strings name the library |
| `0x70015ca950` | `0x280` | 1 | `OpenSSL` code | strings name the library |
| `0x70015cabd0` | `0x130` | 32 | `OpenSSL` code | strings name the library |
| `0x70015cad00` | `0x100` | 20 | `OpenSSL` code | strings name the library |
| `0x70015cae00` | `0xf0` | 7 | `OpenSSL` code | strings name the library |
| `0x70015cb070` | `0x2a0` | 9 | `OpenSSL` code | strings name the library |
| `0x70015cb310` | `0xf0` | 7 | two-pass name lookup ending in strcmp | body read (batch 186) |
| `0x70015cb400` | `0xf0` | 5 | name lookup with strcmp and mode 2, 353-op body | body read (batch 186) |
| `0x70015cb4f0` | `0x470` | 5 | `OpenSSL` code | strings name the library |
| `0x70015cbb30` | `0x290` | 1 | `OpenSSL` code | strings name the library |
| `0x70015cbfd0` | `0x140` | 6 | `OpenSSL` code | strings name the library |
| `0x70015cc310` | `0x30` | 1 | uses "`X509 CRL`" | string in the body |
| `0x70015cc3c0` | `0x30` | 1 | uses "`RSA PUBLIC KEY`" | string in the body |
| `0x70015cc3f0` | `0x30` | 1 | uses "`PUBLIC KEY`" | string in the body |
| `0x70015cc420` | `0x50` | 1 | uses "`PUBLIC KEY`" | string in the body |
| `0x70015cc4c0` | `0xf0` | 2 | `OpenSSL` code | strings name the library |
| `0x70015cc5c0` | `0x4f0` | 2 | `OpenSSL` code | strings name the library |
| `0x70015ccac0` | `0x400` | 1 | `OpenSSL` code | strings name the library |
| `0x70015ccec0` | `0x290` | 1 | `OpenSSL` code | strings name the library |
| `0x70015cd150` | `0x260` | 2 | `OpenSSL` code | strings name the library |
| `0x70015cd3b0` | `0x2f0` | 2 | `OpenSSL` code | strings name the library |
| `0x70015cd6a0` | `0xf0` | 1 | `OpenSSL` code | strings name the library |
| `0x70015cd790` | `0x840` | 2 | `OpenSSL` code | strings name the library |
| `0x70015cdfd0` | `0x30` | 1 | `OpenSSL` code | strings name the library |
| `0x70015ce000` | `0x30` | 1 | `OpenSSL` code | strings name the library |
| `0x70015ce040` | `0x80` | 1 | compares name lengths then strcmp against the table at `+0x38` | body read (batch 186) |
| `0x70015ce2d0` | `0x290` | 2 | `OpenSSL` code | strings name the library |
| `0x70015ce560` | `0xc0` | 5 | `OpenSSL` code | strings name the library |
| `0x70015ce620` | `0x230` | 3 | `OpenSSL` code | strings name the library |
| `0x70015ce850` | `0x100` | 1 | `OpenSSL` code | strings name the library |
| `0x70015ce950` | `0x190` | 3 | `OpenSSL` code | strings name the library |
| `0x70015ceae0` | `0x170` | 0 | `OpenSSL` code | strings name the library |
| `0x70015cec50` | `0x150` | 3 | `OpenSSL` code | strings name the library |
| `0x70015cedf0` | `0x30` | 4 | uses "`CERTIFICATE`" | string in the body |
| `0x70015cee20` | `0x1b0` | 0 | `OpenSSL` code | strings name the library |
| `0x70015cefd0` | `0x560` | 1 | `OpenSSL` code | strings name the library |
| `0x70015cf530` | `0xf0` | 1 | `OpenSSL` code | strings name the library |
| `0x70015cf670` | `0x1c0` | 1 | `OpenSSL` code | strings name the library |
| `0x70015cf830` | `0xf0` | 1 | `OpenSSL` code | strings name the library |
| `0x70015cf920` | `0x290` | 1 | `OpenSSL` code | strings name the library |
| `0x70015d0140` | `0x50` | 0 | frees the buffer at `+0x8` after the `f_70015a07c0` lookup | body read (batch 186) |
| `0x70015d02b0` | `0x90` | 0 | `OpenSSL` code | strings name the library |
| `0x70015d0340` | `0x140` | 0 | `OpenSSL` code | strings name the library |
| `0x70015d0480` | `0x80` | 0 | `OpenSSL` code | strings name the library |
| `0x70015d0700` | `0xb0` | 0 | uses "`hexkey`" | string in the body |
| `0x70015d07f0` | `0x130` | 2 | `OpenSSL` code | strings name the library |
| `0x70015d0920` | `0x240` | 1 | `OpenSSL` code | strings name the library |
| `0x70015d0b60` | `0x2b0` | 2 | `OpenSSL` code | strings name the library |
| `0x70015d0e10` | `0x1d0` | 2 | `OpenSSL` code | strings name the library |
| `0x70015d0fe0` | `0x240` | 2 | `OpenSSL` code | strings name the library |
| `0x70015d1220` | `0x250` | 2 | `OpenSSL` code | strings name the library |
| `0x70015d1590` | `0x150` | 1 | `OpenSSL` code | strings name the library |
| `0x70015d1770` | `0x180` | 3 | `OpenSSL` code | strings name the library |
| `0x70015d30a0` | `0x330` | 0 | `OpenSSL` code | strings name the library |
| `0x70015d33d0` | `0x150` | 3 | `OpenSSL` code | strings name the library |
| `0x70015d3520` | `0xe0` | 1 | `OpenSSL` code | strings name the library |
| `0x70015d3630` | `0x70` | 5 | `OpenSSL` code | strings name the library |
| `0x70015d36a0` | `0x50` | 0 | `OpenSSL` code | strings name the library |
| `0x70015d36f0` | `0x120` | 0 | `OpenSSL` code | strings name the library |
| `0x70015d3810` | `0x110` | 4 | `OpenSSL` code | strings name the library |
| `0x70015d3b40` | `0x90` | 1 | `OpenSSL` code | strings name the library |
| `0x70015d3bd0` | `0x170` | 3 | `OpenSSL` code | strings name the library |
| `0x70015d3d40` | `0xb0` | 9 | `OpenSSL` code | strings name the library |
| `0x70015d3df0` | `0x70` | 20 | `OpenSSL` code | strings name the library |
| `0x70015d64b0` | `0x160` | 4 | `OpenSSL` code | strings name the library |
| `0x70015d6610` | `0xd0` | 0 | `OpenSSL` code | strings name the library |
| `0x70015d66e0` | `0x110` | 0 | `OpenSSL` code | strings name the library |
| `0x70015d6890` | `0xd0` | 0 | `OpenSSL` code | strings name the library |
| `0x70015d6960` | `0x170` | 0 | `OpenSSL` code | strings name the library |
| `0x70015d6b10` | `0x140` | 0 | vtable slot 0: checks NID `0x390`, then the PSS parameter check | body read (batch 186) |
| `0x70015d6c60` | `0x730` | 0 | `OpenSSL` code | strings name the library |
| `0x70015d7390` | `0x70` | 0 | `OpenSSL` code | strings name the library |
| `0x70015d7410` | `0x90` | 0 | `OpenSSL` code | strings name the library |
| `0x70015d7720` | `0x120` | 2 | `OpenSSL` code | strings name the library |
| `0x70015d7890` | `0x3b0` | 2 | uses "`Private-Key: (%d bit, %d primes)` " | string in the body |
| `0x70015d7c40` | `0x350` | 2 | uses "`No PSS parameter restrictions` " | string in the body |
| `0x70015d80f0` | `0x220` | 2 | `OpenSSL` code | strings name the library |
| `0x70015d8310` | `0x180` | 3 | uses "`0123456789ABCDEF`" | string in the body |
| `0x70015d8610` | `0x750` | 1 | `OpenSSL` code | strings name the library |
| `0x70015d8df0` | `0x270` | 1 | `OpenSSL` code | strings name the library |
| `0x70015d9060` | `0x170` | 1 | `OpenSSL` code | strings name the library |
| `0x70015d9200` | `0x60` | 1 | `OpenSSL` code | strings name the library |
| `0x70015d9260` | `0x140` | 1 | `OpenSSL` code | strings name the library |
| `0x70015d93a0` | `0x1f0` | 2 | `OpenSSL` code | strings name the library |
| `0x70015d9590` | `0xf0` | 1 | `OpenSSL` code | strings name the library |
| `0x70015d9680` | `0x150` | 2 | `OpenSSL` code | strings name the library |
| `0x70015d97d0` | `0x30` | 1 | locks the mutex at `+0x20` using pthread_self | body read (batch 186) |
| `0x70015d9870` | `0x880` | 1 | `OpenSSL` code | strings name the library |
| `0x70015da100` | `0x1a0` | 1 | `OpenSSL` code | strings name the library |
| `0x70015da2a0` | `0x120` | 11 | `OpenSSL` code | strings name the library |
| `0x70015da490` | `0x50` | 0 | `OpenSSL` code | strings name the library |
| `0x70015da4e0` | `0xe0` | 1 | `OpenSSL` code | strings name the library |
| `0x70015da6e0` | `0x2f0` | 0 | `OpenSSL` code | strings name the library |
| `0x70015da9d0` | `0x330` | 0 | `OpenSSL` code | strings name the library |
| `0x70015dad00` | `0x400` | 0 | `OpenSSL` code | strings name the library |
| `0x70015db100` | `0x440` | 0 | `OpenSSL` code | strings name the library |
| `0x70015dbfb0` | `0x80` | 2 | `OpenSSL` code | strings name the library |
| `0x70015dc040` | `0x330` | 2 | `OpenSSL` code | strings name the library |
| `0x70015dc4e0` | `0x590` | 2 | `OpenSSL` code | strings name the library |
| `0x70015dca70` | `0xb0` | 1 | `OpenSSL` code | strings name the library |
| `0x70015dcb20` | `0x180` | 1 | `OpenSSL` code | strings name the library |
| `0x70015dcca0` | `0x110` | 1 | `OpenSSL` code | strings name the library |
| `0x70015dcdb0` | `0x350` | 1 | `OpenSSL` code | strings name the library |
| `0x70015dd100` | `0x80` | 0 | `OpenSSL` code | strings name the library |
| `0x70015dd180` | `0x100` | 0 | `OpenSSL` code | strings name the library |
| `0x70015dd280` | `0x70` | 0 | `OpenSSL` code | strings name the library |
| `0x70015dd450` | `0x2c0` | 0 | `OpenSSL` code | strings name the library |
| `0x70015dd710` | `0x250` | 0 | `OpenSSL` code | strings name the library |
| `0x70015dd960` | `0x200` | 1 | `OpenSSL` code | strings name the library |
| `0x70015ddb60` | `0x150` | 0 | `OpenSSL` code | strings name the library |
| `0x70015ddcb0` | `0x140` | 0 | `OpenSSL` code | strings name the library |
| `0x70015dddf0` | `0x580` | 0 | `OpenSSL` code | strings name the library |
| `0x70015de370` | `0x4b0` | 0 | `OpenSSL` code | strings name the library |
| `0x70015de820` | `0x100` | 0 | `OpenSSL` code | strings name the library |
| `0x70015de920` | `0x140` | 1 | `OpenSSL` code | strings name the library |
| `0x70015dea60` | `0x3d0` | 1 | `OpenSSL` code | strings name the library |
| `0x70015dee30` | `0x380` | 1 | `OpenSSL` code | strings name the library |
| `0x70015df1b0` | `0x130` | 1 | `OpenSSL` code | strings name the library |
| `0x70015df2e0` | `0x180` | 1 | `OpenSSL` code | strings name the library |
| `0x70015df460` | `0xf0` | 2 | `OpenSSL` code | strings name the library |
| `0x70015df550` | `0x380` | 2 | `OpenSSL` code | strings name the library |
| `0x70015df900` | `0x110` | 1 | `OpenSSL` code | strings name the library |
| `0x70015dfa10` | `0x400` | 1 | `OpenSSL` code | strings name the library |
| `0x70015dfe10` | `0xd0` | 1 | `OpenSSL` code | strings name the library |
| `0x70015dfee0` | `0x120` | 1 | `OpenSSL` code | strings name the library |
| `0x70015e6060` | `0x50` | 0 | frees the buffer at `+0x8` after a lookup | body read (batch 186) |
| `0x70015e61d0` | `0x90` | 0 | `OpenSSL` code | strings name the library |
| `0x70015e6260` | `0x150` | 0 | `OpenSSL` code | strings name the library |
| `0x70015e63b0` | `0x80` | 0 | `OpenSSL` code | strings name the library |
| `0x70015e6690` | `0xf0` | 0 | uses "`digestsize`" | string in the body |
| `0x70015e6c90` | `0x70` | 0 | `OpenSSL` code | strings name the library |
| `0x70015e6d00` | `0x160` | 0 | `OpenSSL` code | strings name the library |
| `0x70015e6e60` | `0x60` | 0 | `OpenSSL` code | strings name the library |
| `0x70015e6ec0` | `0xe0` | 0 | `OpenSSL` code | strings name the library |
| `0x70015e7110` | `0x240` | 0 | `OpenSSL` code | strings name the library |
| `0x70015e7350` | `0x130` | 0 | `OpenSSL` code | strings name the library |
| `0x70015e7480` | `0xe0` | 0 | `OpenSSL` code | strings name the library |
| `0x70015e7560` | `0x90` | 1 | `OpenSSL` code | strings name the library |
| `0x70015e7750` | `0x680` | 1 | `OpenSSL` code | strings name the library |
| `0x70015e7dd0` | `0x5a0` | 1 | `OpenSSL` code | strings name the library |
| `0x70015e8370` | `0x430` | 1 | `OpenSSL` code | strings name the library |
| `0x70015e87a0` | `0x320` | 1 | `OpenSSL` code | strings name the library |
| `0x70015e8ac0` | `0x290` | 1 | `OpenSSL` code | strings name the library |
| `0x70015e8d50` | `0xc0` | 1 | `OpenSSL` code | strings name the library |
| `0x70015e8e10` | `0x170` | 1 | `OpenSSL` code | strings name the library |
| `0x70015ec930` | `0x100` | 8 | `OpenSSL` code | strings name the library |
| `0x70015eca30` | `0x50` | 44 | `OpenSSL` code | strings name the library |
| `0x70015eca80` | `0x1b0` | 1 | `OpenSSL` code | strings name the library |
| `0x70015ecc30` | `0x30` | 58 | `OpenSSL` code | strings name the library |
| `0x70015ecc60` | `0x140` | 11 | `OpenSSL` code | strings name the library |
| `0x70015ecda0` | `0x40` | 9 | `OpenSSL` code | strings name the library |
| `0x70015ecde0` | `0xf0` | 1 | `OpenSSL` code | strings name the library |
| `0x70015eced0` | `0x160` | 4 | `OpenSSL` code | strings name the library |
| `0x70015ed170` | `0x100` | 27 | sorts the stack with qsort and returns the count | body read (batch 186) |
| `0x70015ed330` | `0x90` | 77 | `OpenSSL` code | strings name the library |
| `0x70015ed450` | `0x50` | 6 | sorts with qsort only when the `+0x10` marker is clear | body read (batch 186) |
| `0x70015ed510` | `0x20` | 1 | sets errno to `0x16` (`EINVAL`) and returns NULL | body read (batch 186) |
| `0x70015ed530` | `0x20` | 1 | sets errno to `0x16` then returns 0 | body read (batch 187) |
| `0x70015ed550` | `0x60` | 26 | `OpenSSL` code | strings name the library |
| `0x70015ed5b0` | `0x20` | 9 | read-locks the rwlock, returns 1 on success | body read (batch 187) |
| `0x70015ed5d0` | `0x20` | 46 | write-locks the rwlock, returns 1 on success | body read (batch 187) |
| `0x70015ed5f0` | `0x20` | 53 | unlocks the rwlock, returns 1 on success | body read (batch 187) |
| `0x70015ed610` | `0x40` | 28 | `OpenSSL` code | strings name the library |
| `0x70015ed650` | `0x20` | 27 | runs pthread_once, returns 1 when it succeeds | body read (batch 187) |
| `0x70015ed670` | `0x20` | 4 | creates a pthread key, returns 1 on success | body read (batch 187) |
| `0x70015ed690` | `0x10` | 9 | reads key at `+0x0` then gets thread-specific value | body read (batch 187) |
| `0x70015ed6a0` | `0x20` | 9 | sets thread-specific value for the key at `+0x0` | body read (batch 187) |
| `0x70015ed6c0` | `0x20` | 3 | deletes the pthread key stored at `+0x0` | body read (batch 187) |
| `0x70015ed7f0` | `0x130` | 1 | `OpenSSL` code | strings name the library |
| `0x70015ed920` | `0x80` | 1 | `OpenSSL` code | strings name the library |
| `0x70015ed9a0` | `0x90` | 0 | `OpenSSL` code | strings name the library |
| `0x70015eda70` | `0x220` | 2 | `OpenSSL` code | strings name the library |
| `0x70015edcd0` | `0x280` | 1 | `OpenSSL` code | strings name the library |
| `0x70015edfc0` | `0xd0` | 1 | uses "`%lu:%s:%s:%d:%s` " | string in the body |
| `0x70015ee180` | `0x2d0` | 1 | byte-aligns data and memcpys it, count read at `+0x80` | body read (batch 187) |
| `0x70015ee450` | `0x140` | 1 | memsets then sets bits from the index at `+0x80` | body read (batch 187) |
| `0x70015ee590` | `0x120` | 2 | uses "`%02x%s`" | string in the body |
| `0x70015ee6b0` | `0xa0` | 10 | compares objects via `f_70015f6cf0` and memcmp, checks `+0x18` | body read (batch 187) |
| `0x70015ee750` | `0xa0` | 3 | compares the `+0x48` fields of both objects with memcmp | body read (batch 187) |
| `0x70015ee7f0` | `0xa0` | 3 | compares the `+0x18` fields of both objects with memcmp | body read (batch 187) |
| `0x70015ee980` | `0x150` | 6 | compares objects: `f_70016075b0` then tail memcmp | body read (batch 187) |
| `0x70015eeae0` | `0xe0` | 3 | `OpenSSL` code | strings name the library |
| `0x70015ef0e0` | `0x10` | 1 | uses "`ssl/certs`" | string in the body |
| `0x70015ef0f0` | `0x10` | 1 | uses "`ssl/cert.pem`" | string in the body |
| `0x70015ef100` | `0x10` | 1 | uses "`SSL_CERT_DIR`" | string in the body |
| `0x70015ef110` | `0x10` | 1 | uses "`SSL_CERT_FILE`" | string in the body |
| `0x70015ef1c0` | `0x140` | 6 | `OpenSSL` code | strings name the library |
| `0x70015ef350` | `0x150` | 4 | `OpenSSL` code | strings name the library |
| `0x70015ef4a0` | `0x60` | 0 | `OpenSSL` code | strings name the library |
| `0x70015ef520` | `0x190` | 2 | `OpenSSL` code | strings name the library |
| `0x70015ef870` | `0x50` | 4 | `OpenSSL` code | strings name the library |
| `0x70015ef8c0` | `0x170` | 2 | `OpenSSL` code | strings name the library |
| `0x70015efa30` | `0x60` | 2 | `OpenSSL` code | strings name the library |
| `0x70015efbb0` | `0x210` | 0 | `OpenSSL` code | strings name the library |
| `0x70015efdc0` | `0x1f0` | 0 | `OpenSSL` code | strings name the library |
| `0x70015f00d0` | `0x300` | 0 | `OpenSSL` code | strings name the library |
| `0x70015f03d0` | `0x4a0` | 3 | `OpenSSL` code | strings name the library |
| `0x70015f0a90` | `0x30` | 2 | uses "`unknown certificate verification error`" | string in the body |
| `0x70015f0ac0` | `0x1c0` | 4 | `OpenSSL` code | strings name the library |
| `0x70015f0e60` | `0x11c0` | 2 | `OpenSSL` code | strings name the library |
| `0x70015f2310` | `0x130` | 2 | `OpenSSL` code | strings name the library |
| `0x70015f25f0` | `0x70` | 3 | `OpenSSL` code | strings name the library |
| `0x70015f2660` | `0xa0` | 3 | `OpenSSL` code | strings name the library |
| `0x70015f2700` | `0x310` | 4 | `OpenSSL` code | strings name the library |
| `0x70015f3320` | `0x210` | 0 | `OpenSSL` code | strings name the library |
| `0x70015f35b0` | `0x1a0` | 2 | `OpenSSL` code | strings name the library |
| `0x70015f3bb0` | `0x2f0` | 3 | `OpenSSL` code | strings name the library |
| `0x70015f4db0` | `0x80` | 4 | `OpenSSL` code | strings name the library |
| `0x70015f4e30` | `0x90` | 7 | `OpenSSL` code | strings name the library |
| `0x70015f4ed0` | `0x370` | 4 | `OpenSSL` code | strings name the library |
| `0x70015f5310` | `0x10` | 0 | `OpenSSL` code | strings name the library |
| `0x70015f5380` | `0x70` | 2 | `OpenSSL` code | strings name the library |
| `0x70015f5470` | `0x10` | 0 | compares *`x0` with *`x1` using strcmp | body read (batch 187) |
| `0x70015f5760` | `0x1a0` | 2 | `OpenSSL` code | strings name the library |
| `0x70015f5960` | `0x120` | 1 | `OpenSSL` code | strings name the library |
| `0x70015f5a80` | `0xe0` | 1 | resolves text with strlen and `f_70015be000` then `f_70015f5b80` | body read (batch 187) |
| `0x70015f5f90` | `0x2e0` | 2 | `OpenSSL` code | strings name the library |
| `0x70015f62d0` | `0xb0` | 2 | `OpenSSL` code | strings name the library |
| `0x70015f64a0` | `0x5a0` | 0 | frees the entry list and merges into a peer via `f_70015f5ed0` | body read (batch 187) |
| `0x70015f6da0` | `0x180` | 1 | `OpenSSL` code | strings name the library |
| `0x70015f6f20` | `0xd0` | 1 | `OpenSSL` code | strings name the library |
| `0x70015f6ff0` | `0x80` | 0 | `OpenSSL` code | strings name the library |
| `0x70015f7070` | `0x220` | 0 | `OpenSSL` code | strings name the library |
| `0x70015f7290` | `0x1d0` | 0 | `OpenSSL` code | strings name the library |
| `0x70015f7490` | `0x4a0` | 2 | `OpenSSL` code | strings name the library |
| `0x70015f7970` | `0xf0` | 2 | `OpenSSL` code | strings name the library |
| `0x70015f7a60` | `0x80` | 3 | `OpenSSL` code | strings name the library |
| `0x70015f7ae0` | `0x120` | 3 | `OpenSSL` code | strings name the library |
| `0x70015f7c00` | `0xc0` | 2 | `OpenSSL` code | strings name the library |
| `0x70015f7d80` | `0xe0` | 0 | `OpenSSL` code | strings name the library |
| `0x70015f7e60` | `0x90` | 5 | `OpenSSL` code | strings name the library |
| `0x70015f8170` | `0x140` | 0 | switches on opcode 1/3/4 and frees blocks with free | body read (batch 187) |
| `0x70015f82d0` | `0x50` | 1 | `OpenSSL` code | strings name the library |
| `0x70015f8320` | `0x370` | 1 | `OpenSSL` code | strings name the library |
| `0x70015f86f0` | `0x70` | 4 | `OpenSSL` code | strings name the library |
| `0x70015f8760` | `0x160` | 3 | `OpenSSL` code | strings name the library |
| `0x70015f8a20` | `0xd0` | 4 | `OpenSSL` code | strings name the library |
| `0x70015f8af0` | `0x30` | 0 | `OpenSSL` code | strings name the library |
| `0x70015f8b20` | `0xb90` | 1 | `OpenSSL` code | strings name the library |
| `0x70015f97f0` | `0x1f0` | 1 | `OpenSSL` code | strings name the library |
| `0x70015fa3c0` | `0x1f0` | 3 | copies or clears string data with memcpy and memset | body read (batch 187) |
| `0x70015fa5b0` | `0x440` | 2 | walks the collection comparing bytes with memcmp | body read (batch 187) |
| `0x70015fa9f0` | `0x50` | 0 | compares two indirect entries: length then memcmp | body read (batch 187) |
| `0x70015fae50` | `0x740` | 0 | `OpenSSL` code | strings name the library |
| `0x70015fb590` | `0x390` | 0 | uses " `(MPLS-labeled VPN)`" | string in the body |
| `0x70015fb920` | `0x150` | 1 | returns 1 unless `x1` matches, comparing via memcmp | body read (batch 187) |
| `0x70015fbad0` | `0x460` | 1 | `OpenSSL` code | strings name the library |
| `0x70015fbf50` | `0x320` | 2 | handles mode at `+0x0` (0 or 1) with memcpy and memcmp | body read (batch 187) |
| `0x70015fc270` | `0x4c0` | 1 | uses "`%s%02x`" | string in the body |
| `0x70015fc760` | `0x150` | 1 | frees a buffer then copies via `f_700154fc90` | body read (batch 187) |
| `0x70015fc960` | `0x230` | 2 | `OpenSSL` code | strings name the library |
| `0x70015fcb90` | `0x380` | 1 | `OpenSSL` code | strings name the library |
| `0x70015fcf10` | `0x4b0` | 0 | `OpenSSL` code | strings name the library |
| `0x70015fd3c0` | `0x70` | 0 | uses "`Routing Domain Identifiers`" | string in the body |
| `0x70015fdab0` | `0x1d0` | 1 | `OpenSSL` code | strings name the library |
| `0x70015fdc80` | `0x50` | 7 | `OpenSSL` code | strings name the library |
| `0x70015fdd00` | `0xf0` | 0 | uses "`%*sPolicy:` " | string in the body |
| `0x70015fddf0` | `0xa20` | 0 | `OpenSSL` code | strings name the library |
| `0x70015fe830` | `0x2e0` | 1 | `OpenSSL` code | strings name the library |
| `0x70015feb10` | `0x2c0` | 0 | `OpenSSL` code | strings name the library |
| `0x70015fedd0` | `0x170` | 0 | uses "`%*sCRL Issuer:` " | string in the body |
| `0x70015fef70` | `0x200` | 0 | `OpenSSL` code | strings name the library |
| `0x70015ff170` | `0x170` | 0 | uses "`Only Some Reasons`" | string in the body |
| `0x70015ff3c0` | `0x230` | 2 | `OpenSSL` code | strings name the library |
| `0x70015ff5f0` | `0x220` | 2 | uses "`cessationOfOperation`" | string in the body |
| `0x70015ff810` | `0xe0` | 2 | `OpenSSL` code | strings name the library |
| `0x70015ff930` | `0x150` | 2 | uses "`%*sFull Name:` " | string in the body |
| `0x70015ffa80` | `0x290` | 2 | uses "`Cessation Of Operation`" | string in the body |
| `0x70015ffd10` | `0xd0` | 1 | iterates entries formatting Registered ID via `f_7001600260` | body read (batch 187) |
| `0x70015ffde0` | `0x1b0` | 0 | `OpenSSL` code | strings name the library |
| `0x70015fff90` | `0x2d0` | 0 | `OpenSSL` code | strings name the library |

</details>
<details>
<summary><code>0x7001600000</code> to <code>0x700163ffff</code> · 509 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| `0x7001600260` | `0x3c0` | 2 | uses "Registered ID" | string in the body |
| `0x7001600620` | `0x220` | 5 | uses "IP Address:<invalid>" | string in the body |
| `0x7001600840` | `0x110` | 1 | `OpenSSL` code | strings name the library |
| `0x7001600970` | `0x190` | 6 | `OpenSSL` code | strings name the library |
| `0x7001600b00` | `0x330` | 1 | `OpenSSL` code | strings name the library |
| `0x7001600e30` | `0x1f0` | 1 | `OpenSSL` code | strings name the library |
| `0x70016011a0` | `0x1b0` | 0 | `OpenSSL` code | strings name the library |
| `0x7001601350` | `0x220` | 0 | `OpenSSL` code | strings name the library |
| `0x70016018a0` | `0x180` | 0 | `OpenSSL` code | strings name the library |
| `0x7001601a20` | `0xa0` | 0 | `OpenSSL` code | strings name the library |
| `0x7001601ac0` | `0xd0` | 0 | `OpenSSL` code | strings name the library |
| `0x7001601b90` | `0x50` | 0 | uses "`pathlen`" | string in the body |
| `0x7001601be0` | `0x160` | 0 | `OpenSSL` code | strings name the library |
| `0x7001601d60` | `0x200` | 0 | `OpenSSL` code | strings name the library |
| `0x7001601f60` | `0x360` | 0 | `OpenSSL` code | strings name the library |
| `0x7001602360` | `0x150` | 0 | `OpenSSL` code | strings name the library |
| `0x70016024b0` | `0x90` | 0 | `OpenSSL` code | strings name the library |
| `0x7001602540` | `0x160` | 0 | uses "`%*scrlTime:` " | string in the body |
| `0x70016027a0` | `0xc0` | 0 | `OpenSSL` code | strings name the library |
| `0x7001602860` | `0x50` | 0 | vtable slot 3: memcpy of `+0x0` length, returns the length | body read (batch 187) |
| `0x7001602940` | `0x160` | 0 | uses "`%*sIssuer:` " | string in the body |
| `0x7001602aa0` | `0x140` | 1 | uses "`0123456789ABCDEF`" | string in the body |
| `0x7001602cc0` | `0x20` | 0 | `OpenSSL` code | strings name the library |
| `0x7001602d90` | `0x140` | 1 | `OpenSSL` code | strings name the library |
| `0x7001602ed0` | `0x200` | 1 | `OpenSSL` code | strings name the library |
| `0x70016030d0` | `0x130` | 1 | `OpenSSL` code | strings name the library |
| `0x7001603200` | `0x210` | 1 | `OpenSSL` code | strings name the library |
| `0x7001603410` | `0x1e0` | 2 | `OpenSSL` code | strings name the library |
| `0x70016035f0` | `0x340` | 1 | `OpenSSL` code | strings name the library |
| `0x70016039e0` | `0x80` | 0 | `OpenSSL` code | strings name the library |
| `0x7001603a60` | `0x70` | 1 | `OpenSSL` code | strings name the library |
| `0x7001603ad0` | `0x80` | 2 | `OpenSSL` code | strings name the library |
| `0x7001603b60` | `0xb0` | 1 | `OpenSSL` code | strings name the library |
| `0x7001603f80` | `0xa0` | 1 | `OpenSSL` code | strings name the library |
| `0x7001604020` | `0x50` | 1 | `OpenSSL` code | strings name the library |
| `0x7001604070` | `0x50` | 0 | `OpenSSL` code | strings name the library |
| `0x70016040e0` | `0xb0` | 2 | linear search comparing entries with memcmp | body read (batch 187) |
| `0x7001604190` | `0x70` | 1 | `OpenSSL` code | strings name the library |
| `0x7001604200` | `0x80` | 1 | `OpenSSL` code | strings name the library |
| `0x7001604280` | `0x1c0` | 1 | `OpenSSL` code | strings name the library |
| `0x70016045f0` | `0x120` | 2 | `OpenSSL` code | strings name the library |
| `0x70016047a0` | `0x190` | 1 | `OpenSSL` code | strings name the library |
| `0x7001604ad0` | `0x310` | 1 | uses "`%*sSigned Certificate Timestamp:`" | string in the body |
| `0x7001604de0` | `0xc0` | 1 | prints the Signed Certificate Timestamp block via `f_7001604ad0` | body read (batch 187) |
| `0x7001604ea0` | `0x460` | 0 | uses "`%*s  Profession Info Entry %0d:` " | string in the body |
| `0x7001605300` | `0x1e0` | 1 | uses "`%*s  admissionAuthorityId:` " | string in the body |
| `0x70016054e0` | `0x1d0` | 0 | `OpenSSL` code | strings name the library |
| `0x70016056b0` | `0x60` | 0 | uses "`Permitted`" | string in the body |
| `0x7001605a80` | `0x290` | 1 | `OpenSSL` code | strings name the library |
| `0x7001605d10` | `0x3c0` | 1 | uses "`IP Address:<invalid>`" | string in the body |
| `0x70016060d0` | `0x650` | 1 | parses a `0x33`-byte structure using strncmp and memchr | body read (batch 187) |
| `0x7001606720` | `0xf0` | 0 | uses "`%*sPath Length Constraint:` " | string in the body |
| `0x7001606810` | `0x290` | 0 | `OpenSSL` code | strings name the library |
| `0x7001606aa0` | `0x5a0` | 1 | `OpenSSL` code | strings name the library |
| `0x7001607060` | `0x50` | 0 | uses "`Require Explicit Policy`" | string in the body |
| `0x70016070b0` | `0x1a0` | 0 | `OpenSSL` code | strings name the library |
| `0x7001607260` | `0xb0` | 0 | uses "`Not Before:` " | string in the body |
| `0x70016073c0` | `0x1e0` | 0 | `OpenSSL` code | strings name the library |
| `0x7001608810` | `0x10` | 0 | passes the `+0x8` pointer and `+0x0` length to `f_70015c9e10` | body read (batch 187) |
| `0x7001608820` | `0x1e0` | 0 | `OpenSSL` code | strings name the library |
| `0x7001608a00` | `0xd0` | 0 | `OpenSSL` code | strings name the library |
| `0x7001608ad0` | `0x160` | 0 | `OpenSSL` code | strings name the library |
| `0x7001608c30` | `0x230` | 1 | `OpenSSL` code | strings name the library |
| `0x7001608f40` | `0x220` | 0 | `OpenSSL` code | strings name the library |
| `0x7001609160` | `0x70` | 6 | calls strlen on `x1` then `f_70016091d0` | body read (batch 187) |
| `0x70016091d0` | `0x1a0` | 5 | `OpenSSL` code | strings name the library |
| `0x7001609380` | `0x70` | 0 | `OpenSSL` code | strings name the library |
| `0x70016093f0` | `0x30` | 1 | uses "`FALSE`" | string in the body |
| `0x7001609420` | `0x80` | 1 | `OpenSSL` code | strings name the library |
| `0x70016094a0` | `0x140` | 3 | `OpenSSL` code | strings name the library |
| `0x70016095e0` | `0x80` | 3 | `OpenSSL` code | strings name the library |
| `0x7001609660` | `0x1a0` | 6 | `OpenSSL` code | strings name the library |
| `0x7001609800` | `0xe0` | 3 | `OpenSSL` code | strings name the library |
| `0x70016098e0` | `0x1a0` | 4 | `OpenSSL` code | strings name the library |
| `0x7001609a80` | `0x70` | 4 | uses "`section:`" | string in the body |
| `0x7001609af0` | `0x490` | 5 | `OpenSSL` code | strings name the library |
| `0x7001609f80` | `0x70` | 6 | prefix test: strlen then strncmp | body read (batch 187) |
| `0x7001609ff0` | `0xb0` | 1 | finds a separator with memchr then `f_700160a0a0` | body read (batch 187) |
| `0x700160a0a0` | `0x380` | 3 | `OpenSSL` code | strings name the library |
| `0x700160a420` | `0xa0` | 1 | splits with memchr then `f_700160a0a0` with `x4`=7 | body read (batch 187) |
| `0x700160a4e0` | `0x190` | 3 | parses dotted-quad text after strchr(':') using `f_700160a800` | body read (batch 187) |
| `0x700160a670` | `0x80` | 1 | parses an address then allocates and copies the text | body read (batch 187) |
| `0x700160a6f0` | `0x110` | 1 | `OpenSSL` code | strings name the library |
| `0x700160a800` | `0xe0` | 2 | uses "`%d.%d.%d.%d%n`" | string in the body |
| `0x700160a9e0` | `0xc0` | 0 | compares two byte ranges with a loop and memcmp | body read (batch 187) |
| `0x700160ab90` | `0x470` | 0 | uses "`xn--`" | string in the body |
| `0x700160b000` | `0xc0` | 0 | buffer compare via LD8 loop and memcmp with case-folding flags | body read (batch 187) |
| `0x700160b0c0` | `0x180` | 1 | `OpenSSL` code | strings name the library |
| `0x700160b3c0` | `0x80` | 1 | generates `0x80` random bytes then calls `f_70015d3810` | body read (batch 187) |
| `0x700160b440` | `0x50` | 1 | fills `0x80` bytes with random bytes then `f_70015d3810` | body read (batch 187) |
| `0x700160b490` | `0x50` | 1 | fills `0x80` bytes with random bytes then `f_70015d3810` | body read (batch 187) |
| `0x700160b4e0` | `0x40` | 19 | reads the nn network clock and stores it at *`x19` | body read (batch 187) |
| `0x700160b640` | `0xe0` | 0 | `OpenSSL` code | strings name the library |
| `0x700160b7e0` | `0x80` | 0 | `OpenSSL` code | strings name the library |
| `0x700160b9e0` | `0x1f0` | 0 | vtable slot 14: handles timer opcodes `0x49`/`0x4a`/`0x78`/`0x79` | body read (batch 187) |
| `0x700160bbd0` | `0x200` | 3 | `OpenSSL` code | strings name the library |
| `0x700160bec0` | `0xd0` | 1 | checks the `+0xb0` timers `+0x1f8`/`+0x200` against gettimeofday | body read (batch 187) |
| `0x700160bf90` | `0x90` | 1 | clears the `+0xb0` timer block then frees its lists | body read (batch 187) |
| `0x700160c020` | `0xc0` | 1 | `OpenSSL` code | strings name the library |
| `0x700160c260` | `0xd0` | 0 | `OpenSSL` code | strings name the library |
| `0x700160c420` | `0x90` | 4 | `OpenSSL` code | strings name the library |
| `0x700160c4c0` | `0x70` | 2 | `OpenSSL` code | strings name the library |
| `0x700160c6d0` | `0xe0` | 1 | `OpenSSL` code | strings name the library |
| `0x700160c7b0` | `0x70` | 1 | `OpenSSL` code | strings name the library |
| `0x700160c820` | `0x170` | 3 | `OpenSSL` code | strings name the library |
| `0x700160c9f0` | `0x210` | 3 | `OpenSSL` code | strings name the library |
| `0x700160cc00` | `0xf0` | 1 | `OpenSSL` code | strings name the library |
| `0x700160ccf0` | `0x250` | 1 | `OpenSSL` code | strings name the library |
| `0x700160cfb0` | `0x750` | 0 | `OpenSSL` code | strings name the library |
| `0x700160d700` | `0x50` | 2 | `OpenSSL` code | strings name the library |
| `0x700160d750` | `0x450` | 2 | `OpenSSL` code | strings name the library |
| `0x700160e010` | `0x2e0` | 2 | `OpenSSL` code | strings name the library |
| `0x700160e2f0` | `0x420` | 1 | `OpenSSL` code | strings name the library |
| `0x700160e710` | `0x1b0` | 3 | `OpenSSL` code | strings name the library |
| `0x700160e8c0` | `0xc90` | 2 | `OpenSSL` code | strings name the library |
| `0x700160f550` | `0xad0` | 0 | `OpenSSL` code | strings name the library |
| `0x7001610340` | `0x190` | 45 | `OpenSSL` code | strings name the library |
| `0x70016104d0` | `0x150` | 46 | `OpenSSL` code | strings name the library |
| `0x7001610780` | `0x150` | 1 | `OpenSSL` code | strings name the library |
| `0x70016108d0` | `0x90` | 1 | `OpenSSL` code | strings name the library |
| `0x7001610a70` | `0x180` | 5 | `OpenSSL` code | strings name the library |
| `0x7001610bf0` | `0x90` | 1 | `OpenSSL` code | strings name the library |
| `0x7001610df0` | `0xf0` | 1 | memsets `x2` bytes inside the `+0x18`/`+0x28` buffer | body read (batch 187) |
| `0x7001610ee0` | `0xf0` | 12 | memcpys `x2` bytes inside the `+0x18`/`+0x28` buffer | body read (batch 187) |
| `0x7001610fd0` | `0xe0` | 26 | copies via memcpy after the `f_7001610340` range check | body read (batch 187) |
| `0x7001611100` | `0x60` | 5 | `OpenSSL` code | strings name the library |
| `0x7001611170` | `0x40` | 3 | `OpenSSL` code | strings name the library |
| `0x70016111b0` | `0xb0` | 2 | `OpenSSL` code | strings name the library |
| `0x7001611260` | `0x150` | 2 | `OpenSSL` code | strings name the library |
| `0x70016113b0` | `0xc0` | 4 | `OpenSSL` code | strings name the library |
| `0x7001611470` | `0x80` | 3 | `OpenSSL` code | strings name the library |
| `0x70016114f0` | `0x40` | 3 | `OpenSSL` code | strings name the library |
| `0x70016115b0` | `0x60` | 1 | `OpenSSL` code | strings name the library |
| `0x7001611620` | `0x100` | 3 | `OpenSSL` code | strings name the library |
| `0x7001611720` | `0xd10` | 1 | `OpenSSL` code | strings name the library |
| `0x7001612430` | `0x1a0` | 2 | resets a <=`0x40`-byte structure with memset after a size check | body read (batch 187) |
| `0x70016125e0` | `0x840` | 0 | `OpenSSL` code | strings name the library |
| `0x7001612fa0` | `0x2c0` | 0 | reads `+0x138`, calls error helpers, raises lib `0x44` reason `0x6d7` | body read (batch 188) |
| `0x7001613260` | `0x3e0` | 2 | `OpenSSL` code | strings name the library |
| `0x7001613640` | `0x2d0` | 1 | returns early if `f_700160ccf0` null, else error `0xbd` | body read (batch 188) |
| `0x7001613910` | `0x510` | 1 | `OpenSSL` code | strings name the library |
| `0x7001614b70` | `0x70` | 1 | sorts 5-entry table at `+0xa0` and 2-entry table via qsort | body read (batch 188) |
| `0x7001614c00` | `0x60` | 0 | dispatches via `f_7001610c80` with sign-extended `x2` after `0x101` test | body read (batch 188) |
| `0x7001614cb0` | `0x60` | 2 | `OpenSSL` code | strings name the library |
| `0x7001614d10` | `0x130` | 3 | `OpenSSL` code | strings name the library |
| `0x7001614e40` | `0x130` | 2 | `OpenSSL` code | strings name the library |
| `0x7001614f70` | `0x860` | 1 | `OpenSSL` code | strings name the library |
| `0x70016157d0` | `0x60` | 3 | skips when `x0` null, else tests `f_70015a0a80` result against 0 | body read (batch 188) |
| `0x7001615830` | `0xa0` | 1 | `OpenSSL` code | strings name the library |
| `0x7001615910` | `0x7f0` | 0 | `OpenSSL` code | strings name the library |
| `0x7001616100` | `0x20` | 0 | `OpenSSL` code | strings name the library |
| `0x7001616230` | `0x1e0` | 1 | strcmp against names at `+0x6c0` and `+0x710`, stores match | body read (batch 188) |
| `0x70016164f0` | `0x470` | 1 | reads `+0x490`, calls `f_7001647250`/`f_70016436f0`, returns 1 | body read (batch 188) |
| `0x7001616bf0` | `0xc0` | 0 | clears errno, checks `+0xa8`->`+0x104`, tails `f_7001616d70` | body read (batch 188) |
| `0x7001616d70` | `0x160` | 2 | clears errno, sets `+0xa8`->`+0x104` to 1 | body read (batch 188) |
| `0x7001616f60` | `0x110` | 2 | checks `x3` below 4, reads `+0x5d8`, calls `f_700164ab10` | body read (batch 188) |
| `0x7001617070` | `0x220` | 6 | `OpenSSL` code | strings name the library |
| `0x7001617290` | `0x70` | 3 | calls `f_70015a2500` and `f_70015a21a0`, tests result against 1 | body read (batch 188) |
| `0x7001617300` | `0x190` | 2 | `OpenSSL` code | strings name the library |
| `0x7001617490` | `0x110` | 2 | checks `LD16[x0+8]` low 2 bits equal 2 after `f_7001642d60` | body read (batch 188) |
| `0x70016175a0` | `0x240` | 4 | `OpenSSL` code | strings name the library |
| `0x70016177e0` | `0x50` | 4 | `OpenSSL` code | strings name the library |
| `0x7001617830` | `0xb0` | 4 | `OpenSSL` code | strings name the library |
| `0x70016178e0` | `0x50` | 2 | frees `+0xa8`->`+0xe0` via `f_7001553b30`, then virtual-dispatches | body read (batch 188) |
| `0x7001617930` | `0xf0` | 6 | `OpenSSL` code | strings name the library |
| `0x7001617a20` | `0x130` | 12 | `OpenSSL` code | strings name the library |
| `0x7001617b50` | `0xc0` | 1 | `OpenSSL` code | strings name the library |
| `0x7001617d20` | `0x100` | 0 | clears `+0xa8`->`+0xfc`, calls `f_700160e8c0` with `0x15` | body read (batch 188) |
| `0x7001617e70` | `0x50` | 0 | uses "`SSL for verify callback`" | string in the body |
| `0x7001617ec0` | `0xe0` | 1 | `OpenSSL` code | strings name the library |
| `0x7001618180` | `0x300` | 1 | `OpenSSL` code | strings name the library |
| `0x7001618480` | `0xe0` | 3 | `OpenSSL` code | strings name the library |
| `0x7001618560` | `0x260` | 1 | `OpenSSL` code | strings name the library |
| `0x70016187c0` | `0x110` | 3 | `OpenSSL` code | strings name the library |
| `0x70016188d0` | `0x90` | 2 | requires `x2`, chains `f_70015ef020` and `f_70016187c0`, returns 1 | body read (batch 188) |
| `0x7001618960` | `0xb0` | 2 | `OpenSSL` code | strings name the library |
| `0x7001618a10` | `0xc0` | 2 | `OpenSSL` code | strings name the library |
| `0x7001618e10` | `0x270` | 2 | `OpenSSL` code | strings name the library |
| `0x7001619080` | `0x40` | 1 | replaces pointer at `+0x5c0` with `+0x650` value via `f_70015ed330` | body read (batch 188) |
| `0x70016190c0` | `0x40` | 1 | replaces pointer at `+0x118` with `+0x650` value via `f_70015ed330` | body read (batch 188) |
| `0x7001619170` | `0x90` | 1 | `OpenSSL` code | strings name the library |
| `0x7001619200` | `0x130` | 3 | `OpenSSL` code | strings name the library |
| `0x7001619340` | `0x170` | 2 | `OpenSSL` code | strings name the library |
| `0x70016194b0` | `0x390` | 2 | `OpenSSL` code | strings name the library |
| `0x7001619840` | `0x60` | 2 | selects offset `0x1c8`/`0x1d0` by `x2`, stores LD64 at `x1` | body read (batch 188) |
| `0x7001619b70` | `0x6c0` | 1 | uses "`gost-mac-12`" | string in the body |
| `0x700161a230` | `0x450` | 2 | uses "`AES-128-CBC-HMAC-SHA256`" | string in the body |
| `0x700161a730` | `0xb0` | 2 | calls `f_70015ecc30` then `f_700161a7e0` with `0x3a` | body read (batch 188) |
| `0x700161a7e0` | `0x120` | 2 | reads `+0x0`, calls `f_70015ec930` then tests `f_70015ed3c0` equal 1 | body read (batch 188) |
| `0x700161a900` | `0x100` | 1 | iterates list via `f_70015ec930`, calls `f_700161e5d0` per item | body read (batch 188) |
| `0x700161aa00` | `0xf80` | 3 | `OpenSSL` code | strings name the library |
| `0x700161bc80` | `0x1b0` | 2 | `OpenSSL` code | strings name the library |
| `0x700161be30` | `0x510` | 1 | `OpenSSL` code | strings name the library |
| `0x700161c340` | `0x60` | 1 | replaces `+0x0` via `f_70015eca30`, then calls `f_70015ec910` | body read (batch 188) |
| `0x700161c5f0` | `0xe0` | 0 | `OpenSSL` code | strings name the library |
| `0x700161c6f0` | `0x30` | 0 | skips memcpy when `x2` equals `x1`, then returns 1 | body read (batch 188) |
| `0x700161c720` | `0x30` | 0 | `OpenSSL` code | strings name the library |
| `0x700161c750` | `0x1e0` | 2 | `OpenSSL` code | strings name the library |
| `0x700161c930` | `0x400` | 1 | `OpenSSL` code | strings name the library |
| `0x700161cd30` | `0xa0` | 1 | `OpenSSL` code | strings name the library |
| `0x700161cdd0` | `0x340` | 2 | `OpenSSL` code | strings name the library |
| `0x700161d110` | `0x90` | 2 | rejects length below `0x20`, memcpy, returns bit 0 | body read (batch 188) |
| `0x700161d530` | `0x40` | 2 | duplicates `+0x18` via `f_7001554960`, frees `+0x20` via `f_7001553b30` | body read (batch 188) |
| `0x700161d570` | `0x1a0` | 8 | `OpenSSL` code | strings name the library |
| `0x700161d800` | `0x80` | 1 | `OpenSSL` code | strings name the library |
| `0x700161d880` | `0x90` | 1 | tails `f_700161d910` when `+0x30` non-null, else returns 1 | body read (batch 188) |
| `0x700161d910` | `0xf0` | 2 | `OpenSSL` code | strings name the library |
| `0x700161da00` | `0x90` | 1 | tails `f_700161d910` or clears `+0x38` when `+0x30` null | body read (batch 188) |
| `0x700161daa0` | `0x160` | 1 | `OpenSSL` code | strings name the library |
| `0x700161dc00` | `0x140` | 4 | `OpenSSL` code | strings name the library |
| `0x700161dd90` | `0x20` | 1 | returns absolute value of `f_700161daa0` result | body read (batch 188) |
| `0x700161ddb0` | `0x180` | 1 | `OpenSSL` code | strings name the library |
| `0x700161df30` | `0x20` | 1 | returns absolute value of `f_700161ddb0` result | body read (batch 188) |
| `0x700161df50` | `0xe0` | 1 | `OpenSSL` code | strings name the library |
| `0x700161e030` | `0xa0` | 1 | `OpenSSL` code | strings name the library |
| `0x700161e0d0` | `0xa0` | 1 | `OpenSSL` code | strings name the library |
| `0x700161e600` | `0x110` | 1 | reads `+0x120`, calls `f_70016443a0`, raises error `0xf3` line `0xc22` | body read (batch 188) |
| `0x700161e740` | `0xd0` | 3 | `OpenSSL` code | strings name the library |
| `0x700161e810` | `0xd0` | 1 | `OpenSSL` code | strings name the library |
| `0x700161e8e0` | `0x3b0` | 2 | `OpenSSL` code | strings name the library |
| `0x700161ec90` | `0x40` | 0 | copies up to 4 bytes from `+0x158` into a local int | body read (batch 188) |
| `0x700161ecd0` | `0x40` | 0 | compares ints and `+0x150` lengths, then tails memcmp on `+0x158` | body read (batch 188) |
| `0x700161ef30` | `0x60` | 1 | `OpenSSL` code | strings name the library |
| `0x700161f2f0` | `0x30` | 0 | `OpenSSL` code | strings name the library |
| `0x700161f320` | `0xa0` | 1 | `OpenSSL` code | strings name the library |
| `0x700161f3f0` | `0x40` | 2 | rejects length above `0x100`, memcpy into `+0x50`, tails `f_70015a7440` | body read (batch 188) |
| `0x700161f4e0` | `0x70` | 1 | frees `+0x0`, reallocates via `f_70015945f0`, stores flags `+0x128` | body read (batch 188) |
| `0x700161f550` | `0x110` | 9 | `OpenSSL` code | strings name the library |
| `0x700161f6e0` | `0x1e0` | 1 | checks `+0x768` then frees list at `+0x760` with free | body read (batch 188) |
| `0x700161f8d0` | `0x1e0` | 1 | `OpenSSL` code | strings name the library |
| `0x700161fab0` | `0x70` | 1 | `OpenSSL` code | strings name the library |
| `0x700161fb20` | `0x160` | 2 | `OpenSSL` code | strings name the library |
| `0x700161fc80` | `0x30` | 2 | tails `f_700161fb20` with `+0xa8+0xb8` and length `0x20` | body read (batch 188) |
| `0x700161fcb0` | `0x270` | 1 | `OpenSSL` code | strings name the library |
| `0x700161ff20` | `0x350` | 1 | `OpenSSL` code | strings name the library |
| `0x70016202f0` | `0x50` | 0 | `OpenSSL` code | strings name the library |
| `0x7001620340` | `0x110` | 1 | `OpenSSL` code | strings name the library |
| `0x7001620450` | `0x20` | 1 | `OpenSSL` code | strings name the library |
| `0x7001620470` | `0xa0` | 1 | `OpenSSL` code | strings name the library |
| `0x7001620510` | `0x130` | 2 | `OpenSSL` code | strings name the library |
| `0x7001620640` | `0x190` | 0 | uses "`RSA-SHA1-2`" | string in the body |
| `0x7001620870` | `0x80` | 1 | calls `f_70016209b0`/`f_70015ef520`, then `f_70016216f0` args 1,0,3 | body read (batch 188) |
| `0x70016208f0` | `0xc0` | 4 | requires `x1`, calls `f_70016209b0`/`f_70015ef520` then `f_70016216f0` `x3`=1 | body read (batch 188) |
| `0x70016209c0` | `0x1c0` | 3 | `OpenSSL` code | strings name the library |
| `0x7001620b80` | `0x1c0` | 1 | `OpenSSL` code | strings name the library |
| `0x7001620d40` | `0x1b0` | 1 | `OpenSSL` code | strings name the library |
| `0x7001620ef0` | `0xf0` | 0 | `OpenSSL` code | strings name the library |
| `0x7001620fe0` | `0x30` | 2 | uses "`TRUSTED CERTIFICATE`" | string in the body |
| `0x7001621010` | `0x4d0` | 1 | `OpenSSL` code | strings name the library |
| `0x70016214e0` | `0x70` | 1 | `OpenSSL` code | strings name the library |
| `0x7001621550` | `0x60` | 1 | `OpenSSL` code | strings name the library |
| `0x70016215b0` | `0xd0` | 1 | `OpenSSL` code | strings name the library |
| `0x7001621680` | `0x70` | 1 | `OpenSSL` code | strings name the library |
| `0x7001621700` | `0xe0` | 0 | `OpenSSL` code | strings name the library |
| `0x70016217e0` | `0x50` | 0 | `OpenSSL` code | strings name the library |
| `0x7001621830` | `0xb0` | 0 | `OpenSSL` code | strings name the library |
| `0x70016218e0` | `0x450` | 0 | `OpenSSL` code | strings name the library |
| `0x7001621d30` | `0x50` | 0 | `OpenSSL` code | strings name the library |
| `0x7001621d90` | `0x290` | 1 | `OpenSSL` code | strings name the library |
| `0x7001622040` | `0xa0` | 1 | `OpenSSL` code | strings name the library |
| `0x70016220e0` | `0x20` | 1 | tails `f_70015ed3c0` on `+0x20` if non-null | body read (batch 188) |
| `0x7001622100` | `0x10` | 1 | tails `f_70015ed3e0` on `+0x20` if non-null | body read (batch 188) |
| `0x7001622120` | `0x80` | 1 | `OpenSSL` code | strings name the library |
| `0x70016221a0` | `0x50` | 1 | `OpenSSL` code | strings name the library |
| `0x7001622290` | `0x220` | 1 | `OpenSSL` code | strings name the library |
| `0x70016224d0` | `0x2e0` | 1 | `OpenSSL` code | strings name the library |
| `0x70016227b0` | `0x230` | 1 | checks flag bits at `+0x0`, compares names with strcmp/strcasecmp | body read (batch 188) |
| `0x70016229e0` | `0x20` | 1 | `OpenSSL` code | strings name the library |
| `0x7001622a00` | `0x3b0` | 1 | reads `+0x18`->`+0x140`, calls `f_7001619080` and `f_70016190c0` | body read (batch 188) |
| `0x7001622db0` | `0x80` | 0 | clears `+0x28` and `+0x78`..`+0x88` block after `f_7001624380` | body read (batch 188) |
| `0x7001622e30` | `0x100` | 1 | `OpenSSL` code | strings name the library |
| `0x7001623150` | `0x110` | 0 | uses "`+automatic`" | string in the body |
| `0x7001623320` | `0x30` | 0 | stores string pointer and length 9 at `+0x98` | body read (batch 188) |
| `0x7001623350` | `0x10` | 0 | tails `f_7001623bb0` with length from `+0x88` | body read (batch 188) |
| `0x7001623360` | `0x10` | 0 | tails `f_7001623bb0` with length from `+0x90` | body read (batch 188) |
| `0x7001623370` | `0x40` | 0 | stores string and length 0xf at `+0x98` | body read (batch 188) |
| `0x70016233b0` | `0x40` | 0 | stores string and length 6 at `+0x98` | body read (batch 188) |
| `0x70016233f0` | `0xe0` | 0 | `OpenSSL` code | strings name the library |
| `0x70016234d0` | `0x30` | 0 | returns whether `f_7001624a80` on `+0x18` reports above 0 | body read (batch 188) |
| `0x7001623500` | `0x80` | 0 | calls `f_70015ef1c0`, tests `+0x140`->`+0x1c8`, calls `f_70016208f0` | body read (batch 188) |
| `0x7001623580` | `0x80` | 0 | calls `f_70015ef1c0`, rechecks `+0x140`->`+0x1c8`, calls `f_70016208f0` | body read (batch 188) |
| `0x7001623600` | `0x80` | 0 | calls `f_70015ef1c0`, tests `+0x140`->`+0x1d0`, calls `f_70016208f0` | body read (batch 188) |
| `0x7001623680` | `0x80` | 0 | calls `f_70015ef1c0`, rechecks `+0x140`->`+0x1d0`, calls `f_70016208f0` | body read (batch 188) |
| `0x7001623700` | `0x50` | 0 | allocates `+0xa8` via `f_70015ecc30` when null, then `f_7001619200` | body read (batch 188) |
| `0x7001623750` | `0x50` | 0 | allocates `+0xa8` via `f_70015ecc30`, stores it, calls `f_7001619200` | body read (batch 188) |
| `0x70016237a0` | `0x50` | 0 | allocates `+0xa8` via `f_70015ecc30` when null, then `f_7001619340` | body read (batch 188) |
| `0x70016237f0` | `0x50` | 0 | allocates `+0xa8` via `f_70015ecc30`, stores it, calls `f_7001619340` | body read (batch 188) |
| `0x7001623840` | `0x110` | 0 | checks `+0x18` and `+0x20` then calls `f_70015ac340` | body read (batch 188) |
| `0x7001623950` | `0x60` | 0 | atoi argument then applies limits via `f_700161f460`/`f_700161f490` | body read (batch 188) |
| `0x70016239b0` | `0x60` | 0 | atoi argument then calls `f_700161f4d0` on `+0x18` | body read (batch 188) |
| `0x7001623a10` | `0x1a0` | 0 | scans option name with strncasecmp/strcmp over 1102 ops | body read (batch 188) |
| `0x7001623bb0` | `0x150` | 2 | uses `"DTLSv1.2"` | string in the body |
| `0x7001623d00` | `0xa0` | 1 | `OpenSSL` code | strings name the library |
| `0x7001623da0` | `0x170` | 3 | `OpenSSL` code | strings name the library |
| `0x7001623f10` | `0x140` | 4 | `OpenSSL` code | strings name the library |
| `0x7001624050` | `0x40` | 1 | `OpenSSL` code | strings name the library |
| `0x7001624090` | `0x140` | 2 | `OpenSSL` code | strings name the library |
| `0x70016241d0` | `0xb0` | 1 | `OpenSSL` code | strings name the library |
| `0x7001624280` | `0x100` | 1 | `OpenSSL` code | strings name the library |
| `0x7001624380` | `0x140` | 2 | `OpenSSL` code | strings name the library |
| `0x70016244d0` | `0x2d0` | 2 | `OpenSSL` code | strings name the library |
| `0x70016247b0` | `0x2d0` | 1 | `OpenSSL` code | strings name the library |
| `0x7001624a80` | `0x3d0` | 1 | `OpenSSL` code | strings name the library |
| `0x70016250b0` | `0x120` | 4 | `OpenSSL` code | strings name the library |
| `0x70016251d0` | `0x230` | 4 | `OpenSSL` code | strings name the library |
| `0x7001625400` | `0x130` | 18 | `OpenSSL` code | strings name the library |
| `0x7001625530` | `0x1d0` | 3 | `OpenSSL` code | strings name the library |
| `0x7001625700` | `0x1f0` | 0 | checks version via `f_70015d3df0` then calls `f_700161d110` | body read (batch 188) |
| `0x70016258f0` | `0x170` | 3 | `OpenSSL` code | strings name the library |
| `0x7001625a60` | `0x170` | 2 | reads `+0x770` mode, memcpy when length at least `0x20` | body read (batch 188) |
| `0x7001625bd0` | `0x270` | 2 | increments `+0x1d0` counter then processes record, tails `f_70016261a0` | body read (batch 188) |
| `0x7001625e40` | `0x350` | 1 | `OpenSSL` code | strings name the library |
| `0x70016261a0` | `0x180` | 4 | requires `+0x150` length and `x2` before processing buffer | body read (batch 188) |
| `0x7001626580` | `0x120` | 1 | `OpenSSL` code | strings name the library |
| `0x70016266a0` | `0x2b0` | 1 | reads `+0x1f0`, calls strlen, runs 1944-op body | body read (batch 188) |
| `0x7001626950` | `0x3b0` | 2 | `OpenSSL` code | strings name the library |
| `0x7001626d00` | `0x70` | 1 | `OpenSSL` code | strings name the library |
| `0x7001626f50` | `0x780` | 8 | `OpenSSL` code | strings name the library |
| `0x70016279e0` | `0x260` | 6 | `OpenSSL` code | strings name the library |
| `0x7001627c40` | `0x4b0` | 2 | `OpenSSL` code | strings name the library |
| `0x70016280f0` | `0x80` | 0 | `OpenSSL` code | strings name the library |
| `0x7001628170` | `0x50` | 0 | `OpenSSL` code | strings name the library |
| `0x70016281c0` | `0x2d0` | 0 | `OpenSSL` code | strings name the library |
| `0x7001628490` | `0xa0` | 0 | `OpenSSL` code | strings name the library |
| `0x7001628530` | `0x40` | 0 | `OpenSSL` code | strings name the library |
| `0x7001628570` | `0x40` | 0 | `OpenSSL` code | strings name the library |
| `0x70016285b0` | `0xb0` | 0 | `OpenSSL` code | strings name the library |
| `0x7001628680` | `0x60` | 0 | `OpenSSL` code | strings name the library |
| `0x70016286f0` | `0x80` | 0 | `OpenSSL` code | strings name the library |
| `0x7001628770` | `0x50` | 0 | checks `+0x38` and `+0x510`->`+0x240`, stores `+0x718` | body read (batch 188) |
| `0x7001628820` | `0x90` | 0 | `OpenSSL` code | strings name the library |
| `0x70016288b0` | `0x50` | 0 | `OpenSSL` code | strings name the library |
| `0x7001628910` | `0x50` | 0 | `OpenSSL` code | strings name the library |
| `0x7001628960` | `0x70` | 0 | `OpenSSL` code | strings name the library |
| `0x70016289e0` | `0x2a0` | 0 | `OpenSSL` code | strings name the library |
| `0x7001628c80` | `0xf0` | 0 | `OpenSSL` code | strings name the library |
| `0x7001628d70` | `0x40` | 0 | frees `+0xa8`->`+0x260` via `f_70015ed330` then clears it | body read (batch 188) |
| `0x7001628db0` | `0x70` | 0 | `OpenSSL` code | strings name the library |
| `0x7001628e20` | `0xe0` | 0 | `OpenSSL` code | strings name the library |
| `0x7001628f00` | `0x60` | 0 | `OpenSSL` code | strings name the library |
| `0x7001628f60` | `0xb0` | 0 | `OpenSSL` code | strings name the library |
| `0x7001629010` | `0x100` | 0 | `OpenSSL` code | strings name the library |
| `0x7001629110` | `0xb0` | 0 | `OpenSSL` code | strings name the library |
| `0x70016291c0` | `0xf0` | 0 | `OpenSSL` code | strings name the library |
| `0x70016292b0` | `0xd0` | 0 | `OpenSSL` code | strings name the library |
| `0x7001629380` | `0x140` | 2 | skips when `LD32[x0]` equals `0x300`, else calls `f_700161e600` | body read (batch 188) |
| `0x70016294c0` | `0x170` | 0 | `OpenSSL` code | strings name the library |
| `0x7001629630` | `0x170` | 0 | `OpenSSL` code | strings name the library |
| `0x70016297a0` | `0x120` | 0 | `OpenSSL` code | strings name the library |
| `0x70016298c0` | `0x250` | 0 | `OpenSSL` code | strings name the library |
| `0x7001629b10` | `0xb0` | 0 | `OpenSSL` code | strings name the library |
| `0x7001629bc0` | `0xe0` | 0 | `OpenSSL` code | strings name the library |
| `0x7001629ca0` | `0x150` | 0 | `OpenSSL` code | strings name the library |
| `0x7001629df0` | `0x90` | 0 | `OpenSSL` code | strings name the library |
| `0x7001629e80` | `0x90` | 0 | `OpenSSL` code | strings name the library |
| `0x7001629f10` | `0x80` | 0 | `OpenSSL` code | strings name the library |
| `0x7001629f90` | `0x170` | 0 | `OpenSSL` code | strings name the library |
| `0x700162a100` | `0xf0` | 0 | `OpenSSL` code | strings name the library |
| `0x700162a1f0` | `0x2b0` | 0 | `OpenSSL` code | strings name the library |
| `0x700162a4a0` | `0xd0` | 0 | `OpenSSL` code | strings name the library |
| `0x700162a570` | `0x420` | 0 | `OpenSSL` code | strings name the library |
| `0x700162a990` | `0x160` | 0 | `OpenSSL` code | strings name the library |
| `0x700162aaf0` | `0x460` | 0 | `OpenSSL` code | strings name the library |
| `0x700162af50` | `0xa0` | 0 | `OpenSSL` code | strings name the library |
| `0x700162aff0` | `0x190` | 0 | `OpenSSL` code | strings name the library |
| `0x700162b180` | `0xd0` | 0 | `OpenSSL` code | strings name the library |
| `0x700162b250` | `0x140` | 0 | `OpenSSL` code | strings name the library |
| `0x700162b390` | `0x120` | 0 | `OpenSSL` code | strings name the library |
| `0x700162b4b0` | `0xf0` | 0 | `OpenSSL` code | strings name the library |
| `0x700162b5a0` | `0xe0` | 0 | `OpenSSL` code | strings name the library |
| `0x700162b680` | `0x190` | 0 | `OpenSSL` code | strings name the library |
| `0x700162b810` | `0x190` | 0 | `OpenSSL` code | strings name the library |
| `0x700162b9a0` | `0x260` | 0 | `OpenSSL` code | strings name the library |
| `0x700162bc00` | `0x160` | 0 | `OpenSSL` code | strings name the library |
| `0x700162bdf0` | `0xb0` | 0 | `OpenSSL` code | strings name the library |
| `0x700162bea0` | `0x2c0` | 0 | `OpenSSL` code | strings name the library |
| `0x700162c160` | `0xf0` | 0 | `OpenSSL` code | strings name the library |
| `0x700162c250` | `0x110` | 0 | `OpenSSL` code | strings name the library |
| `0x700162c360` | `0x180` | 0 | `OpenSSL` code | strings name the library |
| `0x700162c5d0` | `0x1a0` | 2 | `OpenSSL` code | strings name the library |
| `0x700162c770` | `0x1f0` | 1 | `OpenSSL` code | strings name the library |
| `0x700162c960` | `0x1d0` | 1 | `OpenSSL` code | strings name the library |
| `0x700162cb60` | `0xc0` | 1 | `OpenSSL` code | strings name the library |
| `0x700162cc80` | `0x130` | 1 | `OpenSSL` code | strings name the library |
| `0x700162cdd0` | `0x40` | 1 | reorders arguments and calls `f_700162ce10` with selector 2 | body read (batch 188) |
| `0x700162ce10` | `0x170` | 2 | `OpenSSL` code | strings name the library |
| `0x700162d030` | `0x100` | 0 | `OpenSSL` code | strings name the library |
| `0x700162d130` | `0x210` | 0 | `OpenSSL` code | strings name the library |
| `0x700162d340` | `0x60` | 1 | `OpenSSL` code | strings name the library |
| `0x700162d3a0` | `0xd0` | 0 | `OpenSSL` code | strings name the library |
| `0x700162d470` | `0xf0` | 0 | `OpenSSL` code | strings name the library |
| `0x700162d560` | `0x110` | 0 | `OpenSSL` code | strings name the library |
| `0x700162d670` | `0x80` | 0 | `OpenSSL` code | strings name the library |
| `0x700162d6f0` | `0xe0` | 0 | `OpenSSL` code | strings name the library |
| `0x700162d7d0` | `0xe0` | 0 | `OpenSSL` code | strings name the library |
| `0x700162d8b0` | `0x2f0` | 0 | `OpenSSL` code | strings name the library |
| `0x700162dbd0` | `0x1a0` | 0 | `OpenSSL` code | strings name the library |
| `0x700162dd70` | `0x1c0` | 0 | `OpenSSL` code | strings name the library |
| `0x700162df50` | `0xb0` | 0 | `OpenSSL` code | strings name the library |
| `0x700162e000` | `0x2b0` | 0 | `OpenSSL` code | strings name the library |
| `0x700162e2b0` | `0x620` | 0 | `OpenSSL` code | strings name the library |
| `0x700162e980` | `0x120` | 0 | `OpenSSL` code | strings name the library |
| `0x700162eaa0` | `0x50` | 0 | `OpenSSL` code | strings name the library |
| `0x700162eaf0` | `0x80` | 0 | `OpenSSL` code | strings name the library |
| `0x700162eb70` | `0x650` | 0 | `OpenSSL` code | strings name the library |
| `0x700162f1c0` | `0x50` | 0 | `OpenSSL` code | strings name the library |
| `0x700162f210` | `0xf0` | 0 | `OpenSSL` code | strings name the library |
| `0x700162f300` | `0xd0` | 0 | `OpenSSL` code | strings name the library |
| `0x700162f3d0` | `0xc0` | 0 | `OpenSSL` code | strings name the library |
| `0x700162f490` | `0xf0` | 0 | `OpenSSL` code | strings name the library |
| `0x700162f580` | `0x1b0` | 0 | `OpenSSL` code | strings name the library |
| `0x700162f730` | `0xb0` | 0 | `OpenSSL` code | strings name the library |
| `0x700162f7e0` | `0x130` | 0 | `OpenSSL` code | strings name the library |
| `0x700162f910` | `0xf0` | 0 | `OpenSSL` code | strings name the library |
| `0x700162fa00` | `0xe0` | 0 | `OpenSSL` code | strings name the library |
| `0x700162fae0` | `0xe0` | 0 | `OpenSSL` code | strings name the library |
| `0x700162fbc0` | `0xd0` | 0 | `OpenSSL` code | strings name the library |
| `0x700162fc90` | `0xa0` | 0 | `OpenSSL` code | strings name the library |
| `0x700162fd30` | `0xd0` | 0 | `OpenSSL` code | strings name the library |
| `0x700162fe00` | `0x2f0` | 0 | `OpenSSL` code | strings name the library |
| `0x70016300f0` | `0x4b0` | 0 | `OpenSSL` code | strings name the library |
| `0x70016305a0` | `0xd0` | 0 | `OpenSSL` code | strings name the library |
| `0x7001630670` | `0x110` | 0 | `OpenSSL` code | strings name the library |
| `0x7001630780` | `0xb0` | 0 | `OpenSSL` code | strings name the library |
| `0x70016308c0` | `0x90` | 213 | common error reporter: `f_70015932d0` with lib `0x14`, field `+0x64` | body read (batch 188) |
| `0x7001630a90` | `0xce0` | 2 | `OpenSSL` code | strings name the library |
| `0x7001631780` | `0x60` | 2 | sets `+0x28` to 2 and calls `f_7001554620` with 0xb | body read (batch 188) |
| `0x7001631860` | `0x4f0` | 0 | `OpenSSL` code | strings name the library |
| `0x7001631d50` | `0x3f0` | 0 | `OpenSSL` code | strings name the library |
| `0x70016321f0` | `0x270` | 0 | jump-table on (`+0x5c` - 0xc) up to `0x24`, clears `+0x98` | body read (batch 188) |
| `0x7001632460` | `0x100` | 1 | `OpenSSL` code | strings name the library |
| `0x7001632560` | `0x180` | 0 | `OpenSSL` code | strings name the library |
| `0x70016326e0` | `0x480` | 0 | `OpenSSL` code | strings name the library |
| `0x7001632b60` | `0x50` | 0 | `OpenSSL` code | strings name the library |
| `0x7001632bb0` | `0x1a0` | 0 | `OpenSSL` code | strings name the library |
| `0x7001632d50` | `0xae0` | 0 | `OpenSSL` code | strings name the library |
| `0x7001633830` | `0xc0` | 0 | `OpenSSL` code | strings name the library |
| `0x70016339b0` | `0x3f0` | 0 | `OpenSSL` code | strings name the library |
| `0x7001633da0` | `0x730` | 1 | `OpenSSL` code | strings name the library |
| `0x70016344d0` | `0x4f0` | 1 | `OpenSSL` code | strings name the library |
| `0x70016349c0` | `0xac0` | 1 | `OpenSSL` code | strings name the library |
| `0x7001635480` | `0x4b0` | 1 | `OpenSSL` code | strings name the library |
| `0x7001635930` | `0x4e0` | 1 | `OpenSSL` code | strings name the library |
| `0x7001635e10` | `0x50` | 0 | `OpenSSL` code | strings name the library |
| `0x7001635e60` | `0x2f0` | 1 | `OpenSSL` code | strings name the library |
| `0x7001636150` | `0x2e0` | 1 | `OpenSSL` code | strings name the library |
| `0x7001636430` | `0x200` | 1 | `OpenSSL` code | strings name the library |
| `0x7001636630` | `0x130` | 1 | `OpenSSL` code | strings name the library |
| `0x7001636760` | `0x130` | 2 | `OpenSSL` code | strings name the library |
| `0x7001636890` | `0x160` | 2 | `OpenSSL` code | strings name the library |
| `0x70016369f0` | `0xd0` | 2 | `OpenSSL` code | strings name the library |
| `0x7001636ac0` | `0x100` | 1 | `OpenSSL` code | strings name the library |
| `0x7001636bc0` | `0x70` | 4 | `OpenSSL` code | strings name the library |
| `0x7001636c30` | `0x4a0` | 3 | calls `f_700160c0f0` then `0x380`-byte handler returning `x19` | body read (batch 188) |
| `0x70016370d0` | `0x940` | 1 | `OpenSSL` code | strings name the library |
| `0x7001637a10` | `0x90` | 0 | `OpenSSL` code | strings name the library |
| `0x7001637aa0` | `0xb0` | 1 | `OpenSSL` code | strings name the library |
| `0x7001637b50` | `0x80` | 2 | iterates `+0xb0`->`+0x120` list via `f_700160c670`/`f_700160c680` | body read (batch 188) |
| `0x7001637bd0` | `0x1a0` | 1 | `OpenSSL` code | strings name the library |
| `0x7001637d70` | `0x240` | 1 | `OpenSSL` code | strings name the library |
| `0x7001637fb0` | `0x160` | 1 | `OpenSSL` code | strings name the library |
| `0x70016381a0` | `0xd0` | 0 | on code `0x101` copies `LD16[+0xb0+0x10e]` into `+0x10c` | body read (batch 188) |
| `0x7001638270` | `0xb0` | 0 | calls `f_70016104d0` unless `x2` is `0x101`, then `f_7001637d70` | body read (batch 188) |
| `0x7001638320` | `0x370` | 1 | `OpenSSL` code | strings name the library |
| `0x7001638690` | `0x150` | 1 | `OpenSSL` code | strings name the library |
| `0x70016387e0` | `0x150` | 2 | passes `+0x88`->`+0x8` and `+0x98` pair to `f_700160e2f0` | body read (batch 188) |
| `0x7001638930` | `0x70` | 0 | calls `f_70016104d0` unless `x2` is `0x101`, then `f_70016110d0` | body read (batch 188) |
| `0x70016389a0` | `0x330` | 3 | `OpenSSL` code | strings name the library |
| `0x7001638ed0` | `0x380` | 0 | `OpenSSL` code | strings name the library |
| `0x7001639250` | `0x180` | 2 | `OpenSSL` code | strings name the library |
| `0x70016393d0` | `0x540` | 2 | `OpenSSL` code | strings name the library |
| `0x7001639910` | `0x1f0` | 0 | `OpenSSL` code | strings name the library |
| `0x7001639b00` | `0x70` | 0 | `OpenSSL` code | strings name the library |
| `0x7001639b70` | `0x100` | 2 | `OpenSSL` code | strings name the library |
| `0x7001639cf0` | `0x170` | 2 | `OpenSSL` code | strings name the library |
| `0x7001639e60` | `0x2b0` | 2 | `OpenSSL` code | strings name the library |
| `0x700163a110` | `0xd0` | 2 | `OpenSSL` code | strings name the library |
| `0x700163a1e0` | `0x70` | 0 | `OpenSSL` code | strings name the library |
| `0x700163a250` | `0x2d0` | 2 | `OpenSSL` code | strings name the library |
| `0x700163a520` | `0x2b0` | 2 | `OpenSSL` code | strings name the library |
| `0x700163a7d0` | `0x2a0` | 1 | `OpenSSL` code | strings name the library |
| `0x700163aa70` | `0x2c0` | 1 | checks `+0xa8`->`+0x230` against `0x101`, then further field | body read (batch 188) |
| `0x700163ad60` | `0x270` | 3 | checks `LD32[+0x8]` against `0x10000` then key-schedule calls | body read (batch 188) |
| `0x700163b720` | `0x380` | 1 | `OpenSSL` code | strings name the library |
| `0x700163bcf0` | `0x100` | 3 | builds `0xfe` state, calls `f_7001617830` and `f_70016308c0` | body read (batch 188) |
| `0x700163bdf0` | `0x1f0` | 2 | `OpenSSL` code | strings name the library |
| `0x700163c040` | `0x150` | 2 | `OpenSSL` code | strings name the library |
| `0x700163c190` | `0xe0` | 2 | `OpenSSL` code | strings name the library |
| `0x700163c270` | `0x70` | 2 | `OpenSSL` code | strings name the library |
| `0x700163c2e0` | `0x120` | 1 | `OpenSSL` code | strings name the library |
| `0x700163c400` | `0x390` | 0 | `OpenSSL` code | strings name the library |
| `0x700163c820` | `0x560` | 0 | `OpenSSL` code | strings name the library |
| `0x700163cde0` | `0x1f0` | 0 | `OpenSSL` code | strings name the library |
| `0x700163cfd0` | `0x380` | 0 | jump-table on (`+0x5c` - `0x13`) up to `0x17`, clears `+0x98` | body read (batch 188) |
| `0x700163d350` | `0x210` | 0 | `OpenSSL` code | strings name the library |
| `0x700163d560` | `0x100` | 0 | `OpenSSL` code | strings name the library |
| `0x700163d660` | `0x290` | 0 | `OpenSSL` code | strings name the library |
| `0x700163d8f0` | `0xe0` | 0 | `OpenSSL` code | strings name the library |
| `0x700163d9d0` | `0xb40` | 0 | `OpenSSL` code | strings name the library |
| `0x700163e510` | `0x280` | 0 | `OpenSSL` code | strings name the library |
| `0x700163e790` | `0x30` | 0 | checks `+0xa8`->`+0x2a0`, else calls `f_7001617a20` with 0 | body read (batch 188) |
| `0x700163e7c0` | `0x870` | 0 | `OpenSSL` code | strings name the library |
| `0x700163f030` | `0x80` | 0 | `OpenSSL` code | strings name the library |
| `0x700163f0b0` | `0x30` | 0 | calls `f_70016279e0` with `0x400` and returns whether nonzero | body read (batch 188) |
| `0x700163f150` | `0x80` | 0 | `OpenSSL` code | strings name the library |
| `0x700163f1d0` | `0x5c0` | 1 | `OpenSSL` code | strings name the library |
| `0x700163f790` | `0x100` | 1 | `OpenSSL` code | strings name the library |
| `0x700163f890` | `0x5b0` | 1 | `OpenSSL` code | strings name the library |
| `0x700163fe40` | `0x890` | 1 | `OpenSSL` code | strings name the library |

</details>
<details>
<summary><code>0x7001640000</code> to <code>0x700167ffff</code> · 169 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| `0x70016406d0` | `0x110` | 1 | `OpenSSL` code | strings name the library |
| `0x70016407e0` | `0xd0` | 0 | `OpenSSL` code | strings name the library |
| `0x70016408b0` | `0xbf0` | 1 | `OpenSSL` code | strings name the library |
| `0x70016414a0` | `0x200` | 2 | `OpenSSL` code | strings name the library |
| `0x70016416a0` | `0x190` | 1 | `OpenSSL` code | strings name the library |
| `0x7001641830` | `0x280` | 1 | `OpenSSL` code | strings name the library |
| `0x7001641ab0` | `0x80` | 1 | `OpenSSL` code | strings name the library |
| `0x7001641c00` | `0x150` | 1 | `OpenSSL` code | strings name the library |
| `0x7001641d50` | `0x5d0` | 0 | `OpenSSL` code | strings name the library |
| `0x7001642320` | `0x200` | 0 | `OpenSSL` code | strings name the library |
| `0x7001642520` | `0xd0` | 0 | calls `f_7001617a20` then reads `0x40` bytes via `f_700161f550` | body read (batch 188) |
| `0x70016425f0` | `0x260` | 4 | `OpenSSL` code | strings name the library |
| `0x7001642850` | `0x160` | 0 | uses "`extended master secret`" | string in the body |
| `0x70016429b0` | `0x2a0` | 0 | `OpenSSL` code | strings name the library |
| `0x7001642ca0` | `0x40` | 0 | calls `f_7001614cb0`, virtual-dispatches `+0x18`, tails `f_7001614d10` | body read (batch 188) |
| `0x7001642ce0` | `0x40` | 0 | `OpenSSL` code | strings name the library |
| `0x7001642d20` | `0x40` | 0 | calls `f_7001614e40`, maps protocol `0x10000` to codes `0x13`/`0x1d` | body read (batch 188) |
| `0x7001643100` | `0x130` | 3 | `OpenSSL` code | strings name the library |
| `0x7001643370` | `0x80` | 3 | calls `f_70015aa400` with `0x3a` then `f_7001643100` | body read (batch 188) |
| `0x70016433f0` | `0xe0` | 0 | validates `x1` up to `0x13` and length `0x1e` before memcpy | body read (batch 188) |
| `0x7001643e10` | `0x410` | 2 | `OpenSSL` code | strings name the library |
| `0x7001644220` | `0x100` | 2 | runs key-schedule helpers when `f_70015a0b50` equals `0x198` | body read (batch 188) |
| `0x7001644320` | `0x30` | 1 | chains `f_700156a620` and `f_700156bb90` then tails `f_7001643230` | body read (batch 188) |
| `0x7001644350` | `0x50` | 1 | checks `+0xc`/`+0x10`, calls `f_700161a680` then `f_700159daf0` | body read (batch 188) |
| `0x70016446f0` | `0x4c0` | 1 | `OpenSSL` code | strings name the library |
| `0x7001644bb0` | `0x390` | 2 | `OpenSSL` code | strings name the library |
| `0x7001644f40` | `0xa0` | 1 | clears `+0x680`, checks version `0x301` and byte `+0x5d5` | body read (batch 188) |
| `0x7001644fe0` | `0x4d0` | 2 | `OpenSSL` code | strings name the library |
| `0x70016454b0` | `0x270` | 4 | requires `x2` and `+0xc`, calls `f_700161a680` and `f_70016445d0` | body read (batch 188) |
| `0x7001645720` | `0x120` | 2 | `OpenSSL` code | strings name the library |
| `0x7001645840` | `0x160` | 2 | `OpenSSL` code | strings name the library |
| `0x70016459a0` | `0x60` | 3 | checks flag bit 1 at `+0x8`->`+0xc0`->`+0x60`, then `+0x490` | body read (batch 188) |
| `0x7001645a00` | `0x140` | 3 | `OpenSSL` code | strings name the library |
| `0x7001645b40` | `0x830` | 0 | parses option string up to `0x27` with strchr and memcpy | body read (batch 188) |
| `0x7001646370` | `0x440` | 2 | `OpenSSL` code | strings name the library |
| `0x7001646e20` | `0x1f0` | 2 | checks `+0x1880` then calls `f_7001647e50` and key-schedule helpers | body read (batch 188) |
| `0x7001647010` | `0x130` | 1 | calls `f_70015f8160` with `x2`+1 then `f_7001643bd0` | body read (batch 188) |
| `0x7001647140` | `0x110` | 1 | checks `f_70015a0b50` equals `0x198` then calls `f_7001644220` | body read (batch 188) |
| `0x7001647340` | `0x180` | 1 | branches on `+0x490`->`+0x18` equal 2 into 647-op handler | body read (batch 188) |
| `0x70016477a0` | `0x590` | 2 | `OpenSSL` code | strings name the library |
| `0x7001647d30` | `0x120` | 1 | uses "`RSA-PSS`" | string in the body |
| `0x7001647e50` | `0x110` | 2 | runs `f_7001594260`/`f_70015a0b60` and branches on result 2 | body read (batch 188) |
| `0x7001648000` | `0x300` | 9 | `OpenSSL` code | strings name the library |
| `0x7001648300` | `0x40` | 1 | uses "`finished`" | string in the body |
| `0x7001648340` | `0x2c0` | 4 | `OpenSSL` code | strings name the library |
| `0x7001648600` | `0x50` | 3 | passes `+0x13c` and `+0x17c` to `f_7001648340` after `f_700161a6b0` | body read (batch 188) |
| `0x7001648650` | `0x70` | 0 | calls `f_700161a6b0`/`f_700159daf0`, clears `+0x2e8`, returns value | body read (batch 188) |
| `0x70016486c0` | `0x1c0` | 0 | `OpenSSL` code | strings name the library |
| `0x7001648880` | `0xb0` | 0 | `OpenSSL` code | strings name the library |
| `0x7001648930` | `0x6f0` | 2 | uses "e exp master" | string in the body |
| `0x7001649020` | `0x280` | 2 | `OpenSSL` code | strings name the library |
| `0x70016492a0` | `0x100` | 3 | uses "`traffic upd`" | string in the body |
| `0x70016493c0` | `0x180` | 0 | uses "`exporter`" | string in the body |
| `0x7001649540` | `0xe0` | 1 | `OpenSSL` code | strings name the library |
| `0x7001649620` | `0xe0` | 1 | `OpenSSL` code | strings name the library |
| `0x7001649700` | `0x280` | 1 | `OpenSSL` code | strings name the library |
| `0x70016499e0` | `0xf0` | 1 | stores error `0x73`, invokes callback `+0x7c0`, calls `f_700164a220` | body read (batch 188) |
| `0x7001649ad0` | `0x120` | 1 | `OpenSSL` code | strings name the library |
| `0x7001649bf0` | `0x200` | 1 | `OpenSSL` code | strings name the library |
| `0x7001649df0` | `0x160` | 1 | `OpenSSL` code | strings name the library |
| `0x7001649f50` | `0x90` | 1 | checks group `0x30` size at least 1 then calls `f_7001555da0` | body read (batch 188) |
| `0x7001649ff0` | `0x130` | 3 | `OpenSSL` code | strings name the library |
| `0x700164a120` | `0x100` | 1 | requires `x1`/`x3`/`x4` then runs EC group helper chain | body read (batch 188) |
| `0x700164a220` | `0x140` | 1 | requires `x0`/`x1`/`x2` then runs point-conversion helper chain | body read (batch 188) |
| `0x700164a360` | `0x1c0` | 1 | `OpenSSL` code | strings name the library |
| `0x700164a520` | `0xb0` | 1 | requires `x0`/`x1`/`x2` then calls `f_70015575e0` group helper | body read (batch 188) |
| `0x700164a5d0` | `0x220` | 1 | requires `x3`/`x4` then EC point helpers `f_7001556a70`/`f_7001556b50` | body read (batch 188) |
| `0x700164a7f0` | `0xc0` | 1 | requires `x0`/`x1` then `f_70015575e0` and `f_7001558d50` | body read (batch 188) |
| `0x700164a8b0` | `0xc0` | 1 | requires `x0`/`x1` then EC helpers `f_7001558d50`/`f_7001555720` | body read (batch 188) |
| `0x700164ed30` | `0xb98` | 1 | uses `"REGISTER_USERNAME_ERR_MSG"` | string in the body |
| `0x700164f8c8` | `0x38` | 0 | uses "`EnableSessionManager`" | string in the body |
| `0x700164f900` | `0x30` | 0 | uses "`DisableSessionManager`" | string in the body |
| `0x700164f930` | `0x6c` | 0 | uses "`WaitServerSelection` " | string in the body |
| `0x700164f99c` | `0x40` | 0 | uses "`IsOfflineMode: %d` " | string in the body |
| `0x700164fa04` | `0x78` | 0 | uses "`NetDialogs`" | string in the body |
| `0x700164fa7c` | `0x278` | 0 | uses "`PurchaseProgramItem failed, invalid product id` " | string in the body |
| `0x700164fd50` | `0x36c` | 0 | uses "`SetAuthmode %s` " | string in the body |
| `0x7001650180` | `0xfc` | 0 | uses "`IsDeviceLoginDataPresent ret:%d` " | string in the body |
| `0x7001650330` | `0x88` | 0 | uses "`NetDialogView::SetServer %s` " | string in the body |
| `0x7001650420` | `0x344` | 0 | uses "`Username not allowed. Please choose another username.`" | string in the body |
| `0x700165087c` | `0x40` | 0 | uses "`ShowEula`" | string in the body |
| `0x70016508bc` | `0x8c` | 0 | parses decimal string with strtol, forwards to `f_7000a8d6cc` | body read (batch 189) |
| `0x7001650948` | `0x3c` | 0 | uses "`---- AB Wait ----` " | string in the body |
| `0x7001650984` | `0xbc` | 0 | uses "`PostLoginComplete`" | string in the body |
| `0x7001650b80` | `0x140` | 0 | uses "`Passwords do not match.`" | string in the body |
| `0x7001650d0c` | `0x4c` | 0 | uses "`%s: callback is null!` " | string in the body |
| `0x7001650d58` | `0xa0` | 0 | uses "`FlipHidePassword`" | string in the body |
| `0x700165103c` | `0x3c` | 0 | assigns C string argument to member `+0x198` | body read (batch 189) |
| `0x7001651078` | `0x3c` | 0 | assigns C string argument to member `+0x1b0` | body read (batch 189) |
| `0x70016510b4` | `0x3c` | 0 | assigns C string argument to member `+0x1c8` | body read (batch 189) |
| `0x70016510f0` | `0x3c` | 0 | assigns C string argument to member `+0x1e0` | body read (batch 189) |
| `0x700165112c` | `0x3c` | 0 | assigns C string argument to member `+0x240` | body read (batch 189) |
| `0x7001651168` | `0x3c` | 0 | assigns C string argument to member `+0x258` | body read (batch 189) |
| `0x70016511a4` | `0x3c` | 0 | assigns C string argument to member `+0x2a0` | body read (batch 189) |
| `0x70016511e0` | `0x3c` | 0 | assigns C string argument to member `+0x2b8` | body read (batch 189) |
| `0x700165121c` | `0x3c` | 0 | assigns C string argument to member `+0x2e8` | body read (batch 189) |
| `0x7001651258` | `0x3c` | 0 | assigns C string argument to member `+0x300` | body read (batch 189) |
| `0x7001651294` | `0x3c` | 0 | assigns C string argument to member `+0x318` | body read (batch 189) |
| `0x70016512d0` | `0x3c` | 0 | assigns C string argument to member `+0x330` | body read (batch 189) |
| `0x70016513fc` | `0x1ec` | 1 | uses "`NetDialogs`" | string in the body |
| `0x70016515e8` | `0x1bc` | 9 | uses "`NetDialogs`" | string in the body |
| `0x70016517a4` | `0x210` | 1 | uses "`NetDialogs`" | string in the body |
| `0x70016519b4` | `0x244` | 1 | uses "`NetDialogs`" | string in the body |
| `0x7001651bf8` | `0x320` | 1 | uses "`NetDialogs`" | string in the body |
| `0x7001651f18` | `0x1c0` | 1 | uses "`NetDialogs`" | string in the body |
| `0x70016520d8` | `0x1c0` | 1 | uses "`NetDialogs`" | string in the body |
| `0x7001652298` | `0x1c0` | 1 | uses "`NetDialogs`" | string in the body |
| `0x7001652458` | `0x1c0` | 1 | uses "`NetDialogs`" | string in the body |
| `0x7001652618` | `0x1c0` | 1 | uses "`NetDialogs`" | string in the body |
| `0x70016527d8` | `0x1d4` | 1 | uses "`NetDialogs`" | string in the body |
| `0x70016529ac` | `0x1c0` | 1 | uses "`NetDialogs`" | string in the body |
| `0x7001652b6c` | `0x1c0` | 1 | uses "`NetDialogs`" | string in the body |
| `0x7001652d2c` | `0x1c0` | 1 | uses "`NetDialogs`" | string in the body |
| `0x7001652eec` | `0x1a4` | 1 | logs invalid online point, calls `nn::os::GetCurrentThread` and `f_7000573d04` | body read (batch 189) |
| `0x7001653090` | `0x1c8` | 1 | uses "`NetDialogs`" | string in the body |
| `0x7001653258` | `0x1c8` | 1 | uses "`NetDialogs`" | string in the body |
| `0x7001653420` | `0x1c8` | 1 | uses "`NetDialogs`" | string in the body |
| `0x70016535e8` | `0x1c4` | 1 | uses "`NetDialogs`" | string in the body |
| `0x70016537ac` | `0x1f8` | 1 | uses "`CheckMaintenance`" | string in the body |
| `0x70016539a4` | `0x21c` | 1 | uses "`NetDialogs`" | string in the body |
| `0x7001653bc0` | `0x210` | 1 | uses "`NetDialogs`" | string in the body |
| `0x7001653dd0` | `0x218` | 1 | uses "`NetDialogs`" | string in the body |
| `0x7001653fe8` | `0x1ec` | 1 | uses "`CancelEula`" | string in the body |
| `0x70016541d4` | `0x218` | 1 | uses "`NetDialogs`" | string in the body |
| `0x70016543ec` | `0x3c` | 1 | uses "`InitOffline`" | string in the body |
| `0x7001654444` | `0x210` | 1 | uses "`NetDialogs`" | string in the body |
| `0x7001654654` | `0x210` | 1 | uses "`NetDialogs`" | string in the body |
| `0x7001654864` | `0x238` | 1 | uses "`NetDialogs`" | string in the body |
| `0x7001654a9c` | `0x22c` | 1 | uses "`Attempting to cancel network error dialog.`" | string in the body |
| `0x7001654cc8` | `0x1f8` | 8 | uses "`NetDialogs`" | string in the body |
| `0x7001654ec0` | `0x238` | 1 | uses "`NetDialogs`" | string in the body |
| `0x70016550f8` | `0x240` | 1 | uses "`NetDialogs`" | string in the body |
| `0x70016556bc` | `0x57c` | 1 | one-time static init of `RTTS_AHD` data under `__cxa_guard` | body read (batch 189) |
| `0x700165d5e0` | `0x1a0` | 1 | uses "`#*1F`" | string in the body |
| `0x70016616e0` | `0xe0` | 1 | installs `GameBallLighting` component and sets byte `+0x329` | body read (batch 189) |
| `0x70016671a0` | `0x908` | 0 | uses "`Actual Pitch Movement: %.3f, .%.3f, (%.3f ft)` " | string in the body |
| `0x700166b774` | `0xb4` | 1 | uses "`ACTUAL RELEASE MAT %f %f %f` " | string in the body |
| `0x700166bb54` | `0x4ac` | 19 | polar coordinate helper using cosf, sinf and sqrtf | body read (batch 190) |
| `0x700166dbf0` | `0x3c0` | 1 | copies data into member `+0x3e0` with memcpy | body read (batch 190) |
| `0x700166f1d0` | `0x230` | 3 | reads state `+0x300`/`+0x310` and calls sqrtf | body read (batch 190) |
| `0x700167008c` | `0x3c` | 0 | destructor: sets vtable, calls `f_70016700c8`, then frees | body read (batch 190) |
| `0x70016700c8` | `0xb8` | 5 | replaces the pointer at `+0x0` and frees the old one | body read (batch 190) |
| `0x7001670378` | `0x40` | 1 | allocates `0x80`-byte object, calls `f_70016708dc`, dispatches virtual | body read (batch 190) |
| `0x7001670400` | `0x260` | 0 | allocates `0x3100`-byte array with 9-entry header, builds contents | body read (batch 190) |
| `0x70016708dc` | `0x14c` | 1 | constructs object: stores vtable, operator new[], memset | body read (batch 190) |
| `0x70016715b0` | `0x14c` | 1 | destructor: resets vtable, frees `+0x8`, tails `f_70005e69d0` | body read (batch 190) |
| `0x70016716fc` | `0x24` | 0 | deleting destructor: calls `f_70016715b0` then frees the object | body read (batch 190) |
| `0x70016744c0` | `0xc0` | 1 | constructs a `BallObject` and stores double 32.0 at `+0xe4` | body read (batch 190) |
| `0x7001674708` | `0x68` | 44 | lazily allocates the `0x1950`-byte object at `+0x520` | body read (batch 190) |
| `0x700167477c` | `0x14c` | 1 | uses "`BAT_REPLAY_AND_DUGOUT`" | string in the body |
| `0x7001674920` | `0x54` | 1 | destroys sub-objects at `+0xca0`/`+0x12f0` and frees them | body read (batch 190) |
| `0x7001674bf0` | `0xdc` | 1 | allocates `0xab0` bytes, constructs it, registers with `f_70005e6830` | body read (batch 190) |
| `0x7001674ccc` | `0xb0` | 1 | destroys object at `+0x528` via `f_70005e69d0` then frees | body read (batch 190) |
| `0x7001676644` | `0x240` | 2 | computes an angle with acosf over `0x70`-byte rows at `+0x114` | body read (batch 190) |
| `0x70016770f4` | `0x950` | 0 | vtable slot 2: sin/acos maths then frees itself | body read (batch 190) |
| `0x7001677ca0` | `0x2ec` | 1 | sets flag `+0x50` and computes cos/sin when `x3`==`0x13` | body read (batch 190) |
| `0x7001677f8c` | `0x2b0` | 1 | clears `+0x4f`/`+0x50` then cos/sin placement maths | body read (batch 190) |
| `0x70016786a4` | `0x30` | 2 | uses "`NO HIT`" | string in the body |
| `0x70016786d4` | `0x74c` | 12 | uses "`Perfect`" | string in the body |
| `0x7001678e38` | `0x3c0` | 4 | uses "Rolled Over" | string in the body |
| `0x7001679378` | `0x50` | 6 | uses "`NO CONTACT`" | string in the body |
| `0x70016794e0` | `0x15c` | 1 | uses "`IN/OUT NOTBURGER %f %f` " | string in the body |
| `0x7001679764` | `0xdc` | 1 | uses "`NO CONTACT`" | string in the body |
| `0x7001679840` | `0xdc` | 1 | uses "`NO CONTACT`" | string in the body |
| `0x700167991c` | `0xdc` | 1 | uses "`NO CONTACT`" | string in the body |
| `0x70016799f8` | `0x134` | 1 | uses "`Check swing fPowerMult = %.6f` " | string in the body |
| `0x7001679b2c` | `0x1a4` | 2 | scales `+0x40` by 57.5, clamps at -4, then cos/sin | body read (batch 190) |
| `0x700167bb7c` | `0x4258` | 1 | uses " `Foul Limit: Az %.1f -> %.1f (Limit %.1f, RampStart %.1f)` " | string in the body |
| `0x700167fe28` | `0xa48` | 1 | uses "`HIT CUTOFF %f LOW CUTOFF %f` " | string in the body |

</details>
<details>
<summary><code>0x7001680000</code> to <code>0x70016bffff</code> · 113 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| `0x7001680870` | `0x2c4` | 2 | azimuth computation with sinf/cosf, returns 1 or 15 | body read (batch 190) |
| `0x7001681314` | `0x1068` | 1 | uses "{HIT-`DIAGNOSTICS`} Extreme azimuth {Azimuth: %.0f, Timing: %.2f, MPHOld" | string in the body |
| `0x70016829b0` | `0x740` | 1 | main update: memcpy plus `f_7001687700`/`f_70016875b0`, sets `+0x7cc` | body read (batch 190) |
| `0x7001683488` | `0x38` | 0 | frees the buffer at `+0x8` and clears `+0x0` | body read (batch 190) |
| `0x70016834c0` | `0x38` | 0 | frees the buffer at `+0x8` and clears `+0x0` | body read (batch 190) |
| `0x70016834f8` | `0x38` | 0 | frees the buffer at `+0x8` and clears `+0x0` | body read (batch 190) |
| `0x7001683530` | `0xe0` | 2 | reallocates the buffer owned by `+0xff0` then tails `f_7001387008` | body read (batch 190) |
| `0x7001683ae0` | `0x160` | 6 | queries geometry with flags/4 and takes sqrtf of the result | body read (batch 190) |
| `0x7001683c60` | `0x330` | 1 | reads `+0xef8` and logs via puts and `f_7000574c40` | body read (batch 190) |
| `0x7001684070` | `0xc60` | 1 | 2112-op builder; allocates via `f_700055a820`, ends freeing | body read (batch 190) |
| `0x7001686244` | `0xdc` | 1 | memcpy of the `0x140`-byte record `x1` from the `+0x38` table | body read (batch 190) |
| `0x7001686320` | `0x20` | 1 | uses "`vector`" | string in the body |
| `0x70016872a0` | `0x310` | 0 | virtual update: memcpy `0x140` bytes from `+0x150` | body read (batch 190) |
| `0x70016886a8` | `0x98` | 1 | allocates `0x48`-byte object and sets float `+0x10`=62.9 | body read (batch 190) |
| `0x7001688740` | `0x30` | 1 | frees the pointer at `+0x58` and clears the slot | body read (batch 190) |
| `0x70016895c4` | `0x38` | 2 | destroys and frees the object at `+0x28` | body read (batch 190) |
| `0x7001689720` | `0x1c8` | 1 | tears down the node list at `+0x38`, freeing nodes | body read (batch 190) |
| `0x70016899b0` | `0x184` | 3 | frees the array stored at `+0x10` of a record | body read (batch 190) |
| `0x7001689b34` | `0x134` | 3 | copies records indexed by byte `+0x20e`; new[] and memset | body read (batch 190) |
| `0x7001689c68` | `0x290` | 7 | evaluates a curve with powf over the list at `+0x10` | body read (batch 190) |
| `0x7001689ef8` | `0x25c` | 5 | curve wrapper calling `f_7001689c68` and powf | body read (batch 190) |
| `0x700168a970` | `0x2a0` | 2 | re-parameterises a curve: memcpy, powf, tail `f_70012fcae4` | body read (batch 190) |
| `0x700168aed0` | `0x2a0` | 1 | tears down buffers at `+0x130` via `f_70012ab290` and free | body read (batch 190) |
| `0x700168b170` | `0x190` | 1 | uses "`CAP_HairStreaming`" | string in the body |
| `0x700168b7e0` | `0x740` | 1 | uses "`$(PLATFORM)/CreatePlayer`" | string in the body |
| `0x700168bf20` | `0x3d8` | 2 | inserts a 16-byte entry into the `+0x100` array with memmove | body read (batch 190) |
| `0x700168c330` | `0x7c` | 1 | uses "`$(PLATFORM)/CreatePlayer`" | string in the body |
| `0x700168c6c0` | `0x28c` | 3 | uses "`CreatePlayer`" | string in the body |
| `0x700168c94c` | `0x130` | 1 | memsets `0x142` bytes to `0xff` then calls `f_70017c33b4` | body read (batch 190) |
| `0x700168ca7c` | `0x724` | 1 | uses "e Rescaler (grain #%d) in sound '%s' does not have a target local vari" | string in the body |
| `0x700168d418` | `0xf8` | 0 | uses "`CreatePlayer_CompositeFourChannelMask`" | string in the body |
| `0x700168d510` | `0xa50` | 1 | destroys the object at `+0x310` then frees its sub-buffers | body read (batch 190) |
| `0x700168df60` | `0x180` | 1 | uses "`$(PLATFORM)/CreatePlayer`" | string in the body |
| `0x700168e0e0` | `0x130` | 2 | uses "`$(PLATFORM)/CreatePlayer`" | string in the body |
| `0x700168e210` | `0x180` | 1 | uses "`$(PLATFORM)/CreatePlayer`" | string in the body |
| `0x700168e390` | `0x234` | 1 | allocates a 4-element vector via `f_70011ce3d0`, tail `f_700168e5c4` | body read (batch 190) |
| `0x700168e5c4` | `0x18c` | 2 | builds a list from `+0xd00` using operator new | body read (batch 190) |
| `0x700168e750` | `0x568` | 2 | uses "face_scan unpack complete! " | string in the body |
| `0x700168ecb8` | `0x168` | 3 | gated on `+0x2880`, allocates via `f_700168e5c4` | body read (batch 190) |
| `0x700168f2f0` | `0x70` | 1 | tokenises a name with strtok and compares via strcasecmp | body read (batch 190) |
| `0x700168f360` | `0x110` | 1 | tokenises, strcasecmp match, then strncpy copy | body read (batch 190) |
| `0x700168f470` | `0x90` | 1 | tokenises and forwards the matched token to `f_700168e0e0` | body read (batch 190) |
| `0x700168f500` | `0x290` | 2 | uses " `( %d , %d ) ( %d , %d )` " | string in the body |
| `0x700168f790` | `0xf0` | 1 | parses a quad string with strtok, strcasecmp and strncpy | body read (batch 191) |
| `0x700168f880` | `0x930` | 1 | uses "FacialHairColor" | string in the body |
| `0x70016901b0` | `0xf80` | 1 | uses `"CurveSets_FacialHairStraight"` | string in the body |
| `0x7001691130` | `0x8c0` | 1 | uses "d) `WARNING`: Variable Smoother (grain #%d) in sound '%s' cannot find lo" | string in the body |
| `0x70016919f0` | `0x3b0` | 1 | uses "`CreatePlayerHairSettings.txt`" | string in the body |
| `0x7001691fb0` | `0x11c` | 1 | uses "`%f , %f , %f , %f` " | string in the body |
| `0x70016920cc` | `0x4a0` | 1 | uses "`Preset` " | string in the body |
| `0x7001692590` | `0x190` | 1 | uses "`Preset`" | string in the body |
| `0x7001692720` | `0x190` | 1 | uses "`Preset`" | string in the body |
| `0x70016928b0` | `0x160` | 1 | uses "`m_preset`" | string in the body |
| `0x7001692ae0` | `0x170` | 1 | uses "`Count`" | string in the body |
| `0x7001692c50` | `0x330` | 1 | uses "`CAPHairColorationPresets.json`" | string in the body |
| `0x70016931fc` | `0x11c` | 2 | constructs a `std::string` copy from strlen and memmove | body read (batch 191) |
| `0x7001693318` | `0x11c` | 2 | constructs a `std::string` copy then chains to `f_7001693434` | body read (batch 191) |
| `0x7001693490` | `0x5d4` | 1 | uses "`CAP_WorkLayer`" | string in the body |
| `0x700169578c` | `0x45c` | 1 | uses "`CreatePlayer_CompositeFourChannelMask`" | string in the body |
| `0x7001697950` | `0xa8` | 1 | formats the eye-accessory controller name and looks it up | body read (batch 191) |
| `0x700169d2d8` | `0x18` | 1 | uses "`vector`" | string in the body |
| `0x700169d2f0` | `0x1c0` | 1 | nlohmann JSON code | strings name the library |
| `0x700169d4b0` | `0x170` | 1 | loads hair colour presets from JSON into a map | body read (batch 191) |
| `0x700169d620` | `0xe0` | 1 | nlohmann JSON code | strings name the library |
| `0x700169d700` | `0x1c0` | 2 | nlohmann JSON code | strings name the library |
| `0x700169dc9c` | `0x14` | 1 | uses "`vector`" | string in the body |
| `0x700169df90` | `0x340` | 1 | probes hash buckets with memcmp and grows via `__next_prime` | body read (batch 191) |
| `0x700169f030` | `0x248` | 1 | uses "`LB_Locker_Room`" | string in the body |
| `0x700169f278` | `0x44` | 1 | uses "`LogoCreator`" | string in the body |
| `0x70016a7360` | `0x850` | 5 | builds geometry and warns when the technique is null | body read (batch 191) |
| `0x70016ab2a8` | `0x214` | 1 | uses "`UniCreator Persistent Work Pool`" | string in the body |
| `0x70016ab6a0` | `0x380` | 1 | uses "`UniCreatorCamera`" | string in the body |
| `0x70016aba20` | `0x3d0` | 1 | loads uniform assets by building a two-part path | body read (batch 191) |
| `0x70016abdf0` | `0x490` | 1 | uses "`%s/%s`" | string in the body |
| `0x70016ac280` | `0x4f0` | 1 | uses "`ColorPalette`" | string in the body |
| `0x70016ac770` | `0x410` | 1 | uses "`%s_NORMAL`" | string in the body |
| `0x70016acb80` | `0x950` | 1 | uses "`%s/%s`" | string in the body |
| `0x70016ad4d0` | `0x308` | 1 | uses " `( %d , %d ) ( %d , %d )` " | string in the body |
| `0x70016ad98c` | `0x5e4` | 23 | uses "`CreateUniform_Composite_RoughAndMetal_BC4`" | string in the body |
| `0x70016ae270` | `0x208` | 4 | uses "`Create-A-Uniform`" | string in the body |
| `0x70016ae478` | `0x518` | 7 | initialises the Create-A-Uniform editor state | body read (batch 191) |
| `0x70016affc8` | `0x214` | 2 | uses "`UniCreatorWork`" | string in the body |
| `0x70016b01dc` | `0x204` | 1 | uses "`UniCreatorDXTWork`" | string in the body |
| `0x70016b1098` | `0x1ac` | 2 | copies the `UNIFORMS`/`EXTRA`/`ALLRISE` path into a name buffer | body read (batch 191) |
| `0x70016b1244` | `0x178` | 2 | copies the `UNIFORMS`/`EXTRA`/`GONEYARD` path into a name buffer | body read (batch 191) |
| `0x70016b1b78` | `0x50` | 4 | chooses texture compression flags from the format at `+0x1c4` | body read (batch 191) |
| `0x70016b1bc8` | `0xb8` | 5 | ensures the GPU job at `+0xd90` was kicked, waiting if needed | body read (batch 191) |
| `0x70016b1c80` | `0x290` | 1 | draws the composite rough and metal pass for the `+0xc8` texture | body read (batch 191) |
| `0x70016b1f10` | `0x470` | 1 | draws the rough and metal composite for the `+0x100` object | body read (batch 191) |
| `0x70016b2380` | `0x620` | 1 | draws the rough and metal composite for the `+0x120` object | body read (batch 191) |
| `0x70016b29a0` | `0x140` | 1 | draws the composite pass for the nested object at `+0x128` | body read (batch 191) |
| `0x70016b2ae0` | `0x3f0` | 1 | draws the composite pass for the `+0x140` texture | body read (batch 191) |
| `0x70016b2ed0` | `0x500` | 1 | draws the composite pass for the `+0x148` texture | body read (batch 191) |
| `0x70016b3850` | `0xa60` | 1 | builds the composite uniform pass for the `+0x18` texture set | body read (batch 191) |
| `0x70016b42b0` | `0x740` | 1 | builds the composite pass for the `+0x50` texture | body read (batch 191) |
| `0x70016b49f0` | `0x820` | 1 | builds the composite pass for the `+0x58` texture | body read (batch 191) |
| `0x70016b5210` | `0xd30` | 1 | builds the largest composite pass for the `+0x70` texture | body read (batch 191) |
| `0x70016b6140` | `0x260` | 1 | builds the pass for the `+0x90` texture | body read (batch 191) |
| `0x70016b63a0` | `0x500` | 1 | builds the pass for the `+0x98` texture | body read (batch 191) |
| `0x70016b6e74` | `0x28c` | 1 | emits the composite pass with the given blend state | body read (batch 191) |
| `0x70016b7c20` | `0x10cc` | 1 | uses "`UniCreatorDXTWork`" | string in the body |
| `0x70016b9290` | `0x340` | 1 | uses "`AlphaTexture`" | string in the body |
| `0x70016ba6b0` | `0x63c` | 1 | uses "`UILogoSlot_%d_%d`" | string in the body |
| `0x70016bacec` | `0x224` | 2 | uses "`Random`" | string in the body |
| `0x70016baf10` | `0x650` | 1 | uses "`Logo Scratch Pool`" | string in the body |
| `0x70016bb868` | `0x258` | 1 | uses "`Logo Persistent Scratch Pool`" | string in the body |
| `0x70016bbc90` | `0x4d0` | 1 | uses "`LogoTex%d`" | string in the body |
| `0x70016bc8c0` | `0x310` | 1 | uses "`UILogoColor%d`" | string in the body |
| `0x70016bd630` | `0x200` | 1 | uses "`HOME`" | string in the body |
| `0x70016bdaf0` | `0x704` | 1 | uses "`LogoHash.bin`" | string in the body |
| `0x70016be1f4` | `0x1a0` | 1 | uses "`LogoUploadWorkColor`" | string in the body |
| `0x70016bf824` | `0x240` | 1 | uses "`LogoWorkColor`" | string in the body |
| `0x70016bfa64` | `0x2dc` | 1 | uses "`LogoUIWorkColor`" | string in the body |

</details>
<details>
<summary><code>0x70016c0000</code> to <code>0x70016fffff</code> · 132 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| `0x70016c0f3c` | `0x164` | 1 | uses "`CameraLookAt`" | string in the body |
| `0x70016c2438` | `0x1e8` | 1 | uses "`EASY`" | string in the body |
| `0x70016c26cc` | `0x288` | 1 | uses "`EasyPlayer RT`" | string in the body |
| `0x70016c2a60` | `0x188` | 1 | uses "`EASY`" | string in the body |
| `0x70016c44f0` | `0x13c` | 0 | uses "`Display Modifiers`" | string in the body |
| `0x70016c479c` | `0x72c` | 1 | uses "`EasyPlayerManager m_p2DCamera`" | string in the body |
| `0x70016c73c4` | `0x5cc` | 1 | uses "`CreatePlayer_CompositeDefault`" | string in the body |
| `0x70016c8c80` | `0x204` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x70016c8fa8` | `0x90` | 0 | uses "`EasyPlayerManager`" | string in the body |
| `0x70016c9038` | `0xf4` | 0 | uses "`EasyPlayerManager`" | string in the body |
| `0x70016c95b0` | `0x12c` | 2 | uses "`<empty>`" | string in the body |
| `0x70016c9738` | `0x31c` | 1 | uses "`bat_nocup`" | string in the body |
| `0x70016ca040` | `0x280` | 1 | uses "`$(PLATFORM)/Characters/MasterFiles/Accessories/%s.csv`" | string in the body |
| `0x70016ca2c0` | `0x130` | 1 | uses "`$(PLATFORM)/Objects/`" | string in the body |
| `0x70016ca3f0` | `0x120` | 1 | uses "`accmodels_batskins`" | string in the body |
| `0x70016ca510` | `0x1e8` | 1 | uses "`unexpected dg %d %s` " | string in the body |
| `0x70016caa64` | `0xe5c` | 1 | uses `"batGrip_LizardSkin_Solid-color"` | string in the body |
| `0x70016cb8c0` | `0x680` | 1 | uses "`Lizard Skins`" | string in the body |
| `0x70016cbf40` | `0x6b0` | 1 | uses "`bat_nocup`" | string in the body |
| `0x70016cc5f0` | `0xf64` | 1 | uses "`Lizard Skins`" | string in the body |
| `0x70016cd580` | `0xb4` | 1 | uses "`$(PLATFORM)/Objects/BatWeights/BatWeight_%s`" | string in the body |
| `0x70016cd634` | `0x4c` | 1 | uses "`BatWeight_varoCorDefault-color`" | string in the body |
| `0x70016ce2a0` | `0x7c0` | 2 | uses "`Body dg %d mismatch lo: %s hi: %s` " | string in the body |
| `0x70016cef3c` | `0x1cc` | 1 | builds cleats and catcher leg guards through named loaders | body read (batch 192) |
| `0x70016d02c0` | `0xda0` | 4 | uses "`whatevs`" | string in the body |
| `0x70016d1860` | `0x954` | 2 | uses "`zMlbCleats`" | string in the body |
| `0x70016d21b4` | `0x35c` | 5 | uses "`Arm_AllTones-normal`" | string in the body |
| `0x70016d3028` | `0xc8` | 1 | uses "`Legacy Clothing GPU SubPool`" | string in the body |
| `0x70016d30f0` | `0x2a0` | 1 | uses "`$(PLATFORM)/Characters/MasterFiles/Cloth/`" | string in the body |
| `0x70016d3390` | `0x7c4` | 2 | uses "`$(PLATFORM)/Characters/MasterFiles/Cloth/`" | string in the body |
| `0x70016d4290` | `0x404` | 1 | uses "`$(PLATFORM)/Characters/MasterFiles/`" | string in the body |
| `0x70016d4770` | `0x2dc` | 1 | uses "`$(PLATFORM)/Characters/MasterFiles/Bodies/`" | string in the body |
| `0x70016d4a4c` | `0x194` | 1 | uses "`$(PLATFORM)/Characters/MasterFiles/`" | string in the body |
| `0x70016d4c8c` | `0x3ac` | 1 | uses "`Null`" | string in the body |
| `0x70016d549c` | `0xf64` | 1 | uses "`GloveFirstBase_Tan-color`" | string in the body |
| `0x70016d6bbc` | `0xc4` | 2 | uses "`BatGlove-normal`" | string in the body |
| `0x70016d6e50` | `0x820` | 6 | uses "`catcherLegGuards_`" | string in the body |
| `0x70016d86e0` | `0x40e4` | 0 | `OpenSSL` code | strings name the library |
| `0x70016dc7c4` | `0x15c` | 5 | uses "`zMlbCleats`" | string in the body |
| `0x70016dcdf0` | `0xcb0` | 1 | uses "`<empty>`" | string in the body |
| `0x70016ddaa0` | `0xcb0` | 1 | uses "`<empty>`" | string in the body |
| `0x70016e0998` | `0x130` | 1 | uses "`Null`" | string in the body |
| `0x70016e0b30` | `0x22c` | 0 | uses "`/%s/%sShape`" | string in the body |
| `0x70016e0de0` | `0x96c` | 0 | uses "`BatterShinGuard_Toe_`" | string in the body |
| `0x70016e174c` | `0x14` | 4 | uses "`vector`" | string in the body |
| `0x70016e1dcc` | `0x14` | 4 | uses "`vector`" | string in the body |
| `0x70016e2214` | `0x1c` | 1 | uses "`vector`" | string in the body |
| `0x70016e25f8` | `0xd98` | 0 | uses "`/%s_collision/%s_collisionShape`" | string in the body |
| `0x70016e3920` | `0x1130` | 1 | uses "`<empty>`" | string in the body |
| `0x70016e50d0` | `0x2c4` | 1 | uses "`<empty>`" | string in the body |
| `0x70016e542c` | `0x1b4` | 1 | uses "`<empty>`" | string in the body |
| `0x70016e5b70` | `0x11a0` | 1 | uses "`<empty>`" | string in the body |
| `0x70016e73b0` | `0x2c4` | 1 | uses "`<empty>`" | string in the body |
| `0x70016e7710` | `0x1ec` | 1 | uses "`<empty>`" | string in the body |
| `0x70016e82d0` | `0x244` | 2 | uses "`%s.%d%s`" | string in the body |
| `0x70016e8514` | `0x21c` | 3 | uses "`%s%s`" | string in the body |
| `0x70016e8730` | `0x2f0` | 2 | uses "`.$(EXT_TEX)`" | string in the body |
| `0x70016e8a20` | `0x148` | 3 | uses "`.$(EXT_TEX)`" | string in the body |
| `0x70016e8b68` | `0xe8` | 1 | uses "`%s%s`" | string in the body |
| `0x70016e8c50` | `0x7c0` | 1 | uses "`<NULL>`" | string in the body |
| `0x70016e9410` | `0x510` | 3 | uses "`adoff idle`" | string in the body |
| `0x70016e9920` | `0xec` | 2 | uses "`.$(EXT_TEX)`" | string in the body |
| `0x70016e9ec4` | 0xc | 0 | uses "`$(PLATFORM)/Characters/MasterFiles/Bodies/`" | string in the body |
| `0x70016e9ed0` | `0x38` | 1 | formats a /`%s`/%sShape name when `+0x18` is present | body read (batch 193) |
| `0x70016ea1b0` | `0x1a0` | 1 | uses "`%s%s`" | string in the body |
| `0x70016ebbd0` | `0x5ec` | 3 | uses "`<NULL>`" | string in the body |
| `0x70016ecb90` | `0x254` | 2 | uses "`ghts: %.2f,%.2f,%.2f,%.2f,%.2f,%.2f,%.2f,%.2f` " | string in the body |
| `0x70016ecde4` | `0x16c` | 3 | uses "`MasterFiles/Cloth/%s`" | string in the body |
| `0x70016ed1b4` | `0x180` | 1 | allocates a `0x1d8`-byte cloth and reads `CoefficientOfKineticFriction` | body read (batch 193) |
| `0x70016ed354` | 0xc | 0 | uses "`$(PLATFORM)/Characters/MasterFiles/Cloth/`" | string in the body |
| `0x70016ed360` | `0x140` | 1 | copies a `std::string` using the SSO flag, length and memmove | body read (batch 193) |
| `0x70016ed4a0` | `0x310` | 3 | builds cloth names via `f_70016e8730`/`f_70016e9920` and fills the object | body read (batch 193) |
| `0x70016ed7b0` | `0x7d0` | 0 | loads cloth asset named by `f_70016ecde4`(`MasterFiles`/Cloth/`%s`) into `+0x28` | body read (batch 193) |
| `0x70016edf80` | `0x710` | 0 | uses "`.$(EXT_TEX)`" | string in the body |
| `0x70016eef70` | `0x620` | 0 | resolves the `+0x18` name and dispatches via `f_70016ef650` | body read (batch 193) |
| `0x70016ef590` | `0xc0` | 1 | uses "`CollisionSkinned`" | string in the body |
| `0x70016ef650` | `0x244` | 3 | case-insensitive name compare with strncasecmp using flag `+0x19c` | body read (batch 193) |
| `0x70016ef8f0` | `0x17c` | 1 | scans the `+0x890` list with memchr/memcmp and frees the matches | body read (batch 193) |
| `0x70016efaf0` | `0xc0` | 2 | loads the adoFF idle cloth via `f_70016e9410` and `f_70016ecde4` | body read (batch 193) |
| `0x70016efbb0` | `0x294` | 0 | uses `"hipsForward_BothShape"` | string in the body |
| `0x70016efec4` | `0x128` | 0 | uses "`butt_TestShape`" | string in the body |
| `0x70016f0400` | `0xec` | 1 | copies a name via strlen/memcpy and inserts it into a map | body read (batch 193) |
| `0x70016f04ec` | `0x4a4` | 2 | uses "`$(PLATFORM)/Characters/MasterFiles/Bodies/`" | string in the body |
| `0x70016f0990` | `0x1e0` | 3 | loads body texture set via `f_70016f04ec` and builds cloth from `+0xd08` | body read (batch 193) |
| `0x70016f2480` | `0x14` | 3 | uses "`vector`" | string in the body |
| `0x70016f2494` | `0x1c` | 3 | uses "`vector`" | string in the body |
| `0x70016f24b0` | `0x380` | 1 | hash rehash: reads bucket count `+0x8` and sizes via `__next_prime` | body read (batch 193) |
| `0x70016f2830` | `0x260` | 1 | allocates the 8-byte bucket array, throwing bad_array_new_length on bad size | body read (batch 193) |
| `0x70016f2a90` | `0x380` | 2 | second hash rehash using `__next_prime` and `f_70016f2e10` | body read (batch 193) |
| `0x70016f2e10` | `0x260` | 1 | allocates 8-byte buckets; throws bad_array_new_length on a bad size | body read (batch 193) |
| `0x70016f3248` | `0x14` | 1 | uses "`vector`" | string in the body |
| `0x70016f325c` | `0x14` | 2 | uses "`vector`" | string in the body |
| `0x70016f3270` | `0x14` | 2 | uses "`vector`" | string in the body |
| `0x70016f3284` | `0x1c` | 4 | uses "`vector`" | string in the body |
| `0x70016f3490` | `0x20` | 1 | uses "`vector`" | string in the body |
| `0x70016f35e0` | `0x20` | 2 | uses "`vector`" | string in the body |
| `0x70016f391c` | `0x34` | 0 | allocates a `0x10`-byte pair and formats a shape name | body read (batch 193) |
| `0x70016f3b28` | `0x18` | 1 | uses "`vector`" | string in the body |
| `0x70016f3dc4` | `0x14` | 1 | uses "`vector`" | string in the body |
| `0x70016f3dd8` | `0x14` | 2 | uses "`vector`" | string in the body |
| `0x70016f3dec` | `0x14` | 2 | uses "`vector`" | string in the body |
| `0x70016f3e00` | `0x20` | 2 | uses "`vector`" | string in the body |
| `0x70016f3e20` | `0x230` | 2 | hashes or compares a `std::string` key with memcmp | body read (batch 193) |
| `0x70016f43e0` | `0x470` | 1 | inserts a string-keyed entry into a hash map with rehash | body read (batch 193) |
| `0x70016f4850` | `0x260` | 1 | allocates the 8-byte bucket array; throws bad_array_new_length | body read (batch 193) |
| `0x70016f4d24` | `0x1c` | 1 | uses "`vector`" | string in the body |
| `0x70016f5f20` | `0xe90` | 1 | uses "useForPoseMatching" | string in the body |
| `0x70016f6f30` | `0x230` | 1 | uppercases and stores string keys in the map at `+0x18` | body read (batch 193) |
| `0x70016f7160` | `0x1c0` | 3 | copies an uppercased key into the map at `+0xb98` | body read (batch 193) |
| `0x70016f75c0` | `0xad0` | 2 | uses "`Uniform/Athletic/Casual/Semi-Formal/Formal`" | string in the body |
| `0x70016f8714` | `0xcc` | 3 | uses "`<None>`" | string in the body |
| `0x70016f87e0` | `0x2f0` | 2 | uses "`TextureAssignments`" | string in the body |
| `0x70016f8c00` | `0x3f0` | 1 | uses "`InitialVisibility`" | string in the body |
| `0x70016f91c0` | `0x670` | 2 | uses "TextureSetFilenames" | string in the body |
| `0x70016f9f50` | `0x550` | 1 | uses "TextureSetFilenames" | string in the body |
| `0x70016fa8c0` | `0x960` | 2 | uses "`CoefficientOfKineticFriction`" | string in the body |
| `0x70016fb3d0` | `0xa20` | 1 | parses an uppercased name list into the 32-byte out struct at `x2` | body read (batch 193) |
| `0x70016fbdf0` | `0x260` | 2 | allocates the 8-byte bucket array; throws bad_array_new_length | body read (batch 193) |
| `0x70016fc050` | `0x490` | 2 | hash-map insert for a string key with `__next_prime` rehash | body read (batch 193) |
| `0x70016fc598` | `0x18` | 2 | uses "`vector`" | string in the body |
| `0x70016fc7c4` | `0x1c` | 2 | uses "`vector`" | string in the body |
| `0x70016fc7e0` | `0x230` | 1 | compares a `std::string` key with memcmp after SSO check | body read (batch 193) |
| `0x70016fd640` | `0x20` | 3 | uses "`vector`" | string in the body |
| `0x70016fd7dc` | `0x14` | 5 | uses "`vector`" | string in the body |
| `0x70016fdc38` | `0x120` | 2 | copies a string and appends it to the vector via `f_70016fdd58` | body read (batch 193) |
| `0x70016fdd58` | `0x18` | 3 | uses "`vector`" | string in the body |
| `0x70016fdfcc` | `0x14` | 3 | uses "`vector`" | string in the body |
| `0x70016fe1c4` | `0x1c` | 3 | uses "`vector`" | string in the body |
| `0x70016feb00` | `0x20` | 3 | uses "`vector`" | string in the body |
| `0x70016ff870` | `0xd0` | 2 | uses "`<empty>`" | string in the body |
| `0x70016ff940` | `0xe0` | 2 | uses `"FemaleHand_L1_fingerIn"` | string in the body |
| `0x70016ffbc0` | `0x7d0` | 2 | uses "`glove part %d %s` " | string in the body |

</details>
<details>
<summary><code>0x7001700000</code> to <code>0x700173ffff</code> · 150 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| `0x70017005e8` | `0x5d4` | 1 | parses a glove name with atoi across the `+0xa48` table | body read (batch 193) |
| `0x7001700bbc` | `0x784` | 2 | uses "`DG_WEBNIKET4`" | string in the body |
| `0x7001701340` | `0x2b4` | 1 | uses "`$(PLATFORM)/Characters/MasterFiles/Accessories/%s.csv`" | string in the body |
| `0x70017015f4` | `0x4ac` | 1 | uses "`$(PLATFORM)/Characters/Masterfiles/Bodies`" | string in the body |
| `0x7001701aa0` | `0x400` | 1 | uses "`$(PLATFORM)/stadiums/props/catcherglove`" | string in the body |
| `0x7001701ea0` | `0x720` | 2 | uses "`dummy`" | string in the body |
| `0x70017025c0` | `0x138` | 1 | uses "`accmodels_fieldgloves`" | string in the body |
| `0x7001703210` | `0xe80` | 1 | builds /`%s`/%sShape%c names and fetches the model records | body read (batch 193) |
| `0x7001705e20` | `0xec` | 1 | copies and lowercases a `std::string` with tolower | body read (batch 193) |
| `0x7001705f60` | `0x1e0` | 3 | inserts a string into a tree, allocating a node via operator new | body read (batch 193) |
| `0x70017074b8` | `0x210` | 1 | rebuilds the model: releases `+0x880`, calls `f_7001706dc0`, uses $(EXT_MOD) | body read (batch 193) |
| `0x70017076d0` | `0x28` | 4 | uses "`eye0`" | string in the body |
| `0x70017076f8` | `0x148` | 7 | uses "`mouth_low-normal`" | string in the body |
| `0x7001707840` | `0x178` | 2 | uses "`allEyeLashes`" | string in the body |
| `0x7001707a38` | `0x2c` | 2 | copies a 32-byte name into `+0xb00` with strncpy | body read (batch 193) |
| `0x7001707b80` | `0x140` | 3 | uses "`watney_heidi`" | string in the body |
| `0x70017084c0` | `0x4a8` | 4 | uses `"Eye_accessories_Controller1"` | string in the body |
| `0x7001708a90` | `0x3f4` | 1 | uses "`Eye_accessories_Controller%d`" | string in the body |
| `0x70017097b0` | `0x374` | 6 | uses `"Eye_accessories_Controller1"` | string in the body |
| `0x7001709ce8` | `0x20c` | 2 | checks the `+0x258` resource and current thread then calls `f_700170634c` | body read (batch 193) |
| `0x700170a090` | `0x13a0` | 0 | per-frame submit: powf colour curve, memcpy buffers, calls `f_7001709ce8` | body read (batch 193) |
| `0x700170bae0` | `0x150` | 1 | kicks GPU work through `f_700170e8b0` and `f_700170f210` | body read (batch 193) |
| `0x700170bc30` | `0x204` | 1 | uses "`<empty>`" | string in the body |
| `0x700170be34` | `0x18c` | 2 | sets up the barymap camera pass via `f_700170fd50` | body read (batch 193) |
| `0x700170c0ac` | `0xc84` | 1 | uses "`CreatePlayerOpaque`" | string in the body |
| `0x700170cd38` | `0x68` | 0 | reports whether hair dynamics are forced via `+0x738` and a global | body read (batch 193) |
| `0x700170d1a0` | `0x304` | 5 | resolves the head model dependency list for a named head | body read (batch 193) |
| `0x700170d4b0` | `0x1400` | 1 | uses `"WookieStandardDeviationPass_H"` | string in the body |
| `0x700170fd50` | `0xf10` | 2 | uses "Work `BaryMap Camera`" | string in the body |
| `0x7001710c60` | `0x36c` | 1 | uses "`GrowBaryMap`" | string in the body |
| `0x7001711510` | `0xaa4` | 0 | uses "`Eyelash`" | string in the body |
| `0x7001713d50` | `0xf4` | 0 | uses "`Eyelash`" | string in the body |
| `0x7001713e44` | `0x154` | 1 | one-time head texture setup gated on flag `+0xf49` | body read (batch 193) |
| `0x7001713f98` | `0x214` | 2 | uses "`$(PLATFORM)/characters/heads`" | string in the body |
| `0x7001714410` | `0x2a0` | 3 | uses "`UV_color`" | string in the body |
| `0x70017146b0` | `0x67c` | 1 | uses "`Lean forward to leadoff idle`" | string in the body |
| `0x7001714d30` | `0x4e0` | 1 | uses "`PS4/Animation/FacialAnimation_Crowd.xbn`" | string in the body |
| `0x70017153dc` | `0x68` | 1 | uses "`INVALID_TEXTURE`" | string in the body |
| `0x7001715df0` | `0x250` | 1 | initialises eye and eyelash accessories at `+0xcd0` with named parts | body read (batch 194) |
| `0x70017165f8` | 0xc | 0 | uses "`CapHelmetObject`" | string in the body |
| `0x7001716680` | `0x210` | 1 | reads the `+0x8d0` audio slot and calls the `SCREAM` audio mixer | body read (batch 194) |
| `0x70017175d0` | `0x68` | 1 | uses "`Bad_Headgear_Request`" | string in the body |
| `0x7001717638` | `0x68` | 1 | uses "`Bad_Option`" | string in the body |
| `0x70017179c0` | `0x180` | 5 | parses head-name strings with sscanf, strstr and sprintf | body read (batch 194) |
| `0x7001717b40` | `0x450` | 2 | uses "`catcherMaskNew_EVO_logos-color`" | string in the body |
| `0x7001717f90` | `0x200` | 1 | uses "`Bad_Headgear_Request`" | string in the body |
| `0x7001718190` | `0x420` | 6 | uses "`catcherMaskNew_EVO_logos-color`" | string in the body |
| `0x70017185b0` | `0x938` | 1 | uses "`rightguard`" | string in the body |
| `0x70017194b0` | `0x250` | 1 | uses "`$(PLATFORM)/Characters/MasterFiles/`" | string in the body |
| `0x7001719760` | `0x54` | 1 | resets 30 entries of the `+0x960` table to Untextured | body read (batch 194) |
| `0x7001719a00` | `0x250` | 1 | uses "`$(PLATFORM)/Characters/MasterFiles/HeadGearCollide_%03X`" | string in the body |
| `0x7001719cd0` | `0x244` | 5 | builds a head part by id up to `0x1d` (mask, decal) | body read (batch 194) |
| `0x700171a630` | `0x560` | 4 | uses "`helmetNew-roughness`" | string in the body |
| `0x700171ab90` | `0x440` | 4 | uses "`capDecal-color`" | string in the body |
| `0x700171b360` | `0x360` | 4 | uses "`catcherMaskOld-color`" | string in the body |
| `0x700171b900` | `0x104` | 1 | uses "`cap-normal`" | string in the body |
| `0x700171bcb0` | `0x30c` | 1 | uses `"CatcherMaskOld_UA_Logos-color-color"` | string in the body |
| `0x700171cc18` | `0x288` | 3 | uses "`future %s: %d mlb %d` " | string in the body |
| `0x700171d400` | `0x430` | 1 | uses "`future %s: %d mlb %d` " | string in the body |
| `0x700171d830` | `0x220` | 1 | uses "`asgSlot %d tm %d  %s  uid=%d` " | string in the body |
| `0x700171da50` | `0x180` | 1 | uses "`tm %d  %s  uid=%d` " | string in the body |
| `0x700171dbd0` | `0x184` | 1 | uses "`tm %d  %s  uid=%d` " | string in the body |
| `0x700171e360` | `0x3ac` | 1 | uses "`future %s: %d mlb %d` " | string in the body |
| `0x700171e70c` | `0x1f8` | 1 | uses "`future %s: %d mlb %d` " | string in the body |
| `0x700171e904` | `0x190` | 1 | uses "`future %s: %d mlb %d` " | string in the body |
| `0x700171ea94` | `0x174` | 1 | uses "`future %s: %d mlb %d` " | string in the body |
| `0x700171ec30` | `0x270` | 1 | uses "`future %s: %d mlb %d` " | string in the body |
| `0x700171f1dc` | `0x24` | 2 | prints two fixed strings via puts | body read (batch 194) |
| `0x700171f374` | `0x4ac` | 4 | uses "`<empty>`" | string in the body |
| `0x700171fa00` | `0x100` | 6 | uses "`Gortarez`" | string in the body |
| `0x700171fb00` | `0x1c` | 0 | uses "`Unknown`" | string in the body |
| `0x700171fbd0` | `0x190` | 1 | copy-constructs a basic_string and vector from `x2` | body read (batch 194) |
| `0x700171fe00` | `0x2d8` | 1 | uses "`Default AccessoryParams`" | string in the body |
| `0x7001720588` | `0x12c` | 6 | uses "`PlayerCommonUnknown`" | string in the body |
| `0x70017206b4` | `0x164` | 2 | creates per-part `TransformTexture`%d textures with operator new | body read (batch 194) |
| `0x70017209a4` | `0xfc` | 1 | uses "`$(PLATFORM)/Characters/MasterFiles/`" | string in the body |
| `0x7001720d30` | `0xc18` | 8 | uses "`<empty>`" | string in the body |
| `0x7001721c5c` | `0x5ec` | 2 | uses "`$(PLATFORM)/characters/MasterFiles/PlayerTune.bin`" | string in the body |
| `0x7001722248` | `0x1c8` | 1 | uses "`GroundOcclusion_FOOT`" | string in the body |
| `0x7001722410` | `0x714` | 2 | uses "`$(PLATFORM)/characters/masterfiles/`" | string in the body |
| `0x7001722bb8` | `0x18c` | 1 | uses "`Face-normal`" | string in the body |
| `0x7001722d90` | `0x24c` | 7 | uses "`Face-Normal`" | string in the body |
| `0x7001722fdc` | `0xf8` | 3 | builds a texture name with .$(EXT_TEX) and loads it | body read (batch 194) |
| `0x70017230d4` | `0x20c` | 4 | uses "`Face-normal`" | string in the body |
| `0x70017232e0` | `0x20c` | 2 | formats a `%s`/`%s`/`%s`%s path and loads the asset | body read (batch 194) |
| `0x70017234ec` | `0x40` | 9 | sets the `+0x1660` part from a `%s`-normal name and stores it | body read (batch 194) |
| `0x700172352c` | `0x408` | 7 | uses "`Gortarez`" | string in the body |
| `0x7001723ab0` | `0x2e0` | 3 | uses "`Face-haircolor`" | string in the body |
| `0x7001723d90` | `0xac` | 5 | validates asset magic `0x34f6` and sets up name strings | body read (batch 194) |
| `0x7001723ea8` | `0x210` | 1 | applies a style change unless the two objects are equal | body read (batch 194) |
| `0x70017242d0` | `0xffc` | 19 | uses "`Call to setstyle from render thread!`" | string in the body |
| `0x7001725484` | `0x79c` | 1 | uses "`WristBand-normal`" | string in the body |
| `0x7001725c20` | `0x238` | 1 | uses "`eyelash_%d-normal`" | string in the body |
| `0x7001725fb0` | `0x570` | 1 | uses "`Gortarez`" | string in the body |
| `0x70017280c4` | `0x7b0` | 1 | uses "`Gortarez`" | string in the body |
| `0x700172986c` | `0x86c` | 0 | uses "`UseShadowMapMedLodNight`" | string in the body |
| `0x700172a840` | `0x64` | 3 | runs WookieStandardDeviationPass_H for the `+0x10c0` context | body read (batch 194) |
| `0x700172cadc` | `0x164` | 2 | uses "`DumpEnergyPresentationCrowd`" | string in the body |
| `0x700172cc40` | `0x14f0` | 0 | uses " `not match`" | string in the body |
| `0x700172e240` | `0x238` | 1 | renders the `PuffSprite` effect via `f_70014b1e00` | body read (batch 194) |
| `0x700172e850` | `0x1c0` | 1 | uses "`MOMOQSQS`" | string in the body |
| `0x700172ea10` | `0x310` | 4 | uses "`Invalid 'name' attribute for a multi-part file`" | string in the body |
| `0x700172ed5c` | `0x5a0` | 2 | uses "`Gortarez`" | string in the body |
| `0x700172f3b0` | `0x1018` | 3 | uses "`Arm_AllTones-normal`" | string in the body |
| `0x70017303c8` | `0x134` | 1 | uses "`Gortarez`" | string in the body |
| `0x7001730ec4` | `0x44` | 1 | uses "`Undefined`" | string in the body |
| `0x7001730f10` | `0x1f0` | 1 | uses "`head`" | string in the body |
| `0x70017314ec` | `0x1b0` | 2 | uses "`$(PLATFORM)/Characters/MasterFiles/`" | string in the body |
| `0x7001731890` | `0xd8` | 8 | uses "`HD%s`" | string in the body |
| `0x7001731fc0` | `0x374` | 1 | uses "`<unknown>`" | string in the body |
| `0x7001732334` | `0x160` | 1 | uses "`NPC%d`" | string in the body |
| `0x7001732558` | `0x118` | 3 | copies a `0x100`-byte name block and applies the style | body read (batch 194) |
| `0x70017327e0` | `0x1804` | 1 | uses "fRightElbowBendAngle" | string in the body |
| `0x7001734550` | `0x204` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x7001734878` | `0x90` | 0 | uses "`MlbPlayerCommon`" | string in the body |
| `0x7001734908` | `0xf4` | 0 | uses "`MlbPlayerCommon`" | string in the body |
| `0x7001734c40` | `0x204` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x7001734f68` | `0x90` | 0 | uses "`MlbPlayer`" | string in the body |
| `0x7001734ff8` | `0xf4` | 0 | uses "`MlbPlayer`" | string in the body |
| `0x7001735830` | `0x310` | 1 | builds the hash map at `+0xd08` with `__next_prime` | body read (batch 194) |
| `0x70017362c0` | `0x1b8` | 1 | uses "FluxClassBroker_T<YourClassName> s_YourClassName_ClassBroker([]\(FluxCl" | string in the body |
| `0x7001736478` | `0x18` | 1 | uses "`vector`" | string in the body |
| `0x7001736490` | `0x1b8` | 1 | uses "FluxClassBroker_T<YourClassName> s_YourClassName_ClassBroker([]\(FluxCl" | string in the body |
| `0x7001736648` | `0xd4` | 1 | uses "`<empty>`" | string in the body |
| `0x7001736780` | `0x640` | 1 | uses "$(`PLATFORM`)/Characters/Accessories/BattingGloves" | string in the body |
| `0x7001736dc0` | `0xccc` | 1 | uses "`dg=%s` uv=%d txa=t%d dga=t%d" | string in the body |
| `0x7001737b90` | `0x4c8` | 1 | uses "`slidingMitt_Logos-normal`" | string in the body |
| `0x7001738058` | `0x110` | 1 | uses "`CreateShadowMap`" | string in the body |
| `0x70017395b0` | `0x600` | 1 | uses "`$(PLATFORM)/Characters/Accessories/`" | string in the body |
| `0x700173a3f0` | `0x2a0` | 2 | uses "`kt=(-100,10,0,0,0.05,-0.2) tt=(-50,-10,0,0,0.1,0.05)`" | string in the body |
| `0x700173a690` | `0x474` | 1 | uses "`kt=(-100,10,0,0,0.05,-0.2) tt=(-50,-10,0,0,0.1,0.05)`" | string in the body |
| `0x700173b240` | `0x81c` | 1 | uses "`FaceCache%d%s`" | string in the body |
| `0x700173ba5c` | `0x144` | 2 | uses "`HairSetsOnion`" | string in the body |
| `0x700173bba0` | `0x144` | 1 | uses "`GfxMemPoolBakeHead`" | string in the body |
| `0x700173bce4` | `0xdc` | 9 | uses "`%08X_%08X`" | string in the body |
| `0x700173bdc0` | `0x168` | 4 | builds a %08X_%08X cache key and looks it up | body read (batch 194) |
| `0x700173c640` | `0xb0` | 7 | resolves a cached asset by the %08X_%08X key | body read (batch 194) |
| `0x700173c6f0` | `0x3d4` | 1 | uses "`%s/%s/%s%s`" | string in the body |
| `0x700173cac4` | `0x36c` | 13 | uses "`.$(EXT_TEX)`" | string in the body |
| `0x700173ce30` | `0x1c8` | 3 | uses "`%s.$(EXT_TEX)`" | string in the body |
| `0x700173d074` | `0x5c` | 1 | allocates a `0x4e0`-byte head object, default name Null | body read (batch 194) |
| `0x700173d0d0` | `0x960` | 2 | uses "`%s/%s/%s_head`" | string in the body |
| `0x700173da30` | `0x1c0` | 2 | uses "`%s.1.$(EXT_MOD)`" | string in the body |
| `0x700173dbf0` | `0x758` | 2 | uses "`%s.1.$(EXT_MOD)`" | string in the body |
| `0x700173e348` | `0x2e8` | 0 | uses "`head01`" | string in the body |
| `0x700173e630` | `0x250` | 1 | builds a `%s`/`%s`/%s_head path and loads the head textures | body read (batch 194) |
| `0x700173e880` | `0x3b4` | 4 | uses "`%s/%s/%s_head`" | string in the body |
| `0x700173f260` | `0x130` | 1 | uses "`$(EXT_MOD)`" | string in the body |
| `0x700173f390` | `0x5e0` | 1 | loads a model asset by key with the .$(EXT_TEX) variant | body read (batch 194) |
| `0x700173f970` | `0x788` | 2 | copies a name with strncpy and loads its .$(EXT_TEX) variant | body read (batch 194) |

</details>
<details>
<summary><code>0x7001740000</code> to <code>0x700177ffff</code> · 158 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| `0x700174076c` | `0x214` | 2 | builds a texture file name and loads it | body read (batch 195) |
| `0x7001740980` | `0x6ac` | 2 | uses "`Generated %s.1`" | string in the body |
| `0x7001741040` | `0x1e0` | 1 | uses "`Head Cache`" | string in the body |
| `0x7001741220` | `0x4c0` | 1 | uses "`%08X_%08X`" | string in the body |
| `0x7001742220` | `0x130` | 1 | when state `0x894`==2 loads a .$(EXT_TEX) texture | body read (batch 195) |
| `0x7001742350` | `0x230` | 1 | drives head and face model setup from the `+0xda0` state | body read (batch 195) |
| `0x7001742580` | `0x26c` | 6 | generates a cached head asset named %08X_%08X | body read (batch 195) |
| `0x7001742890` | `0x4c` | 1 | uses "`MLBPlayerManager Object`" | string in the body |
| `0x70017428dc` | `0x168` | 2 | allocates and fills the MLBPlayerManager object on first use | body read (batch 195) |
| `0x7001742b24` | `0x43c` | 2 | uses "`Street Character Graphics Pool`" | string in the body |
| `0x7001742f60` | `0x180` | 1 | uses "`$(PLATFORM)/Characters/extraPlayers.csv`" | string in the body |
| `0x70017430e0` | `0x22d0` | 1 | uses "`umps etc`" | string in the body |
| `0x7001745bd0` | `0x4c0` | 4 | allocates aligned memory and appends an entry to a vector | body read (batch 195) |
| `0x7001746090` | `0x3fc` | 2 | loads `extraPlayers.csv` and adds the extra players | body read (batch 195) |
| `0x70017464b0` | `0x5e0` | 1 | uses "`PLR%d`" | string in the body |
| `0x7001746a90` | `0x9f0` | 1 | builds a player from the `ColorPalette` colour table | body read (batch 195) |
| `0x70017480c8` | `0x118` | 0 | waits on a lock then strides over head clone entries | body read (batch 195) |
| `0x70017485a0` | `0x12ec` | 1 | renders all players for the frame, team by team | body read (batch 195) |
| `0x700174a570` | `0x110` | 2 | waits for player render jobs to finish | body read (batch 195) |
| `0x700174a8f0` | `0x5b0` | 2 | uses "`PlayerManager:RenderPlayers %s`" | string in the body |
| `0x700174c79c` | `0x3e4` | 1 | parses a CSV line into a player record | body read (batch 195) |
| `0x700174cb80` | `0x1f8` | 1 | uses "`$(PLATFORM)/Characters/extraPlayers.json`" | string in the body |
| `0x700174cdc0` | `0x200` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x700174cfc0` | `0x1f8` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x700174d1b8` | `0x44` | 1 | destructor: releases two members then frees the object | body read (batch 195) |
| `0x700174d2c4` | `0x90` | 0 | uses "`PlayerManagerObject`" | string in the body |
| `0x700174d354` | `0xf4` | 0 | uses "`PlayerManagerObject`" | string in the body |
| `0x700174d670` | `0x1b8` | 1 | uses "FluxClassBroker_T<YourClassName> s_YourClassName_ClassBroker([]\(FluxCl" | string in the body |
| `0x700174d8c0` | `0x2a0` | 1 | grows a vector, moving 8-byte elements with memmove | body read (batch 195) |
| `0x700174e080` | `0x540` | 1 | uses "`ERROR: eg %s needs 2 dgrps! (has %d)` " | string in the body |
| `0x700174e5c0` | `0x20` | 1 | sets the once-only warning byte then logs the dgrp error | body read (batch 195) |
| `0x700174ed50` | `0x3b8` | 1 | uses "`BatterShinGuard_Evo_Logos-normal`" | string in the body |
| `0x700174f108` | `0x584` | 1 | uses "`tx=%[^,]%c blendwt=%f`" | string in the body |
| `0x700174f68c` | `0x630` | 1 | uses "`bulky=%d, blendwt=%f, tx=$%s`" | string in the body |
| `0x700174fcbc` | `0x68c` | 1 | uses "`battershinguard_%s_logos-normal`" | string in the body |
| `0x7001750348` | `0x390` | 1 | uses "`noLogo=%d`" | string in the body |
| `0x7001750ac0` | `0x3a8` | 1 | uses "`$(PLATFORM)/Characters/MasterFiles/`" | string in the body |
| `0x7001750e6c` | `0x20` | 1 | one-shot flag then loads a `MasterFiles` character asset | body read (batch 195) |
| `0x7001751320` | `0x114` | 1 | uses "`dirtCh=%d`" | string in the body |
| `0x7001751434` | `0x3f8` | 1 | uses "`dirtCh=%d`" | string in the body |
| `0x700175182c` | `0x13c` | 1 | uses "`$(PLATFORM)/Characters/MasterFiles/Cloth/Shoes/`" | string in the body |
| `0x7001751968` | `0x54` | 1 | frees the object at `+0x660` and clears the pointer | body read (batch 195) |
| `0x70017519bc` | `0x204` | 3 | uses "`$(PLATFORM)/Characters/MasterFiles/Cloth/Shoes/`" | string in the body |
| `0x7001751bc0` | `0x110` | 4 | applies the cleat shoe model at `+0x660` | body read (batch 195) |
| `0x7001751d74` | `0x24` | 2 | uses "`<no name>`" | string in the body |
| `0x7001751da8` | `0x84` | 6 | uses "`<no name>`" | string in the body |
| `0x7001751fc0` | `0x810` | 1 | uses "`<empty>`" | string in the body |
| `0x70017527d0` | `0x100` | 1 | uses "`un-inited`" | string in the body |
| `0x70017528d0` | `0xc0` | 3 | builds the _%08X key from the object at `+0x1f0` | body read (batch 195) |
| `0x7001752990` | `0x45c` | 2 | uses "`_%08X`" | string in the body |
| `0x7001752dec` | `0xb0` | 1 | formats a _%08X key for the object at `+0x1f0` | body read (batch 195) |
| `0x70017532d0` | `0x38` | 1 | destroys the `+0x918` object and clears the pointer | body read (batch 195) |
| `0x7001753720` | `0x16c` | 3 | sleep-polls the flag at `+0x910` on this thread | body read (batch 195) |
| `0x7001753990` | `0x384` | 0 | uses "`BakeThreadLock`" | string in the body |
| `0x7001753f50` | `0xc0` | 2 | uses "`ExtraActorObject`" | string in the body |
| `0x700175406c` | `0x24` | 0 | destructor: runs `f_7001754010` then frees the object | body read (batch 195) |
| `0x70017542e8` | `0x20` | 0 | uses "`NULL`" | string in the body |
| `0x7001754414` | `0x24` | 0 | destructor: `f_7001754370` then frees the object | body read (batch 195) |
| `0x700175469c` | `0x180` | 1 | uses "`Ball Boy`" | string in the body |
| `0x700175481c` | `0x2a4` | 1 | uses "`$(PLATFORM)/Characters/Heads`" | string in the body |
| `0x7001754ac0` | `0x80` | 1 | sorts an array of 8-byte entries with qsort | body read (batch 195) |
| `0x7001754b7c` | `0x110` | 1 | computes an angle with acosf from two vectors | body read (batch 195) |
| `0x7001754c8c` | `0x210` | 1 | angle helper: acosf of a dot product clamped to 1 | body read (batch 195) |
| `0x7001755210` | `0x24` | 0 | destructor thunk: `f_70017550b4` then free | body read (batch 195) |
| `0x70017553c0` | `0x210` | 2 | uses "$(`PLATFORM`)/Characters/MasterFiles/UmpireTextures%s" | string in the body |
| `0x70017555d0` | `0x1ac` | 2 | uses "`$(PLATFORM)/characters/Mascots/%s/%s_Mascot_%c`" | string in the body |
| `0x700175577c` | `0x2a8` | 2 | uses "`Arm_D0-color`" | string in the body |
| `0x7001755a24` | `0x304` | 2 | uses "`head-color`" | string in the body |
| `0x7001755d28` | `0x37c` | 1 | uses "`Du%s`" | string in the body |
| `0x70017560a4` | `0x3fc` | 2 | uses "`$(PLATFORM)/Characters/Heads`" | string in the body |
| `0x70017564f0` | `0x4fc` | 1 | uses "`MLB Dude Mem Pool`" | string in the body |
| `0x70017569ec` | `0x194` | 1 | matches a scene name with strcmp and sets mode 5 | body read (batch 195) |
| `0x7001756d64` | `0x120` | 1 | frees the buffer at `+0xb00` and clears a byte | body read (batch 195) |
| `0x7001757a00` | `0x84` | 4 | looks up an accessory by name using strcmp | body read (batch 195) |
| `0x7001757c50` | `0x10c` | 2 | builds a name string then dispatches a command | body read (batch 195) |
| `0x7001757d5c` | `0x514` | 1 | uses "mkSlMitt" | string in the body |
| `0x7001758270` | `0x790` | 2 | uses "`enb_mobile`" | string in the body |
| `0x7001758a00` | `0x930` | 2 | nlohmann JSON code | strings name the library |
| `0x7001759480` | `0x3d0` | 1 | uses "`mtl=1`" | string in the body |
| `0x7001759850` | `0x180` | 14 | applies the mtl=1 material to the accessory parts | body read (batch 195) |
| `0x7001759bc0` | `0x70` | 1 | installs vtable `+0x300` and frees children at `+0x1c8` | body read (batch 195) |
| `0x7001759e10` | `0x344` | 1 | uses "`$(PLATFORM)/Characters/Accessories/Eyewear`" | string in the body |
| `0x700175a184` | `0x1fc` | 1 | uses "`UseShadowMapGlass`" | string in the body |
| `0x700175a380` | `0x16c` | 1 | uses "`loc=%d, cl=%c, ds=%c, oca=%f`" | string in the body |
| `0x700175a4ec` | `0x2f8` | 1 | uses "`loc=%d, cl=%c, ds=%c, oca=%f`" | string in the body |
| `0x700175a7e4` | `0x244` | 1 | uses "`glasses_1-color`" | string in the body |
| `0x700175b298` | `0x54` | 1 | constructor: zeroes `+0x1660` and `+0x1668`, installs vtables | body read (batch 195) |
| `0x700175b340` | `0x24` | 0 | destructor: `f_700175b2ec` then frees the object | body read (batch 195) |
| `0x700175b450` | `0x2d8` | 1 | uses "`$(PLATFORM)/characters/mascots/`" | string in the body |
| `0x700175b740` | `0x314` | 1 | uses "`MLB Mascot Mem Pool`" | string in the body |
| `0x700175bee0` | `0x528` | 5 | uses "`&LLL`" | string in the body |
| `0x700175c490` | `0x8e0` | 2 | solves pose/IK chains and stores angles at `+0x14` | body read (batch 195) |
| `0x700175e190` | `0x10c` | 2 | uses "`Com Player`" | string in the body |
| `0x700175e29c` | `0x160` | 1 | loads the player texture master file and compute shader | body read (batch 195) |
| `0x7001761940` | `0x6c` | 8 | uses "`Arm_Female-color`" | string in the body |
| `0x70017619dc` | `0x264` | 2 | attaches a head model and resets `+0x14f0` | body read (batch 195) |
| `0x70017623b0` | `0xb0` | 1 | decodes an RGBA byte word to floats and applies powf | body read (batch 195) |
| `0x7001762500` | `0x3d0` | 2 | uses "`PlyrAccColorLookup`" | string in the body |
| `0x70017629e0` | `0x260` | 9 | uses "`ColorPalette`" | string in the body |
| `0x7001764920` | `0x184` | 1 | constructor: sets defaults at `+0x98` and copies a name | body read (batch 195) |
| `0x7001764aa8` | `0x9c` | 7 | uses "`Unnamed Asset`" | string in the body |
| `0x7001764b58` | `0x2c` | 1 | copies up to `0x3f` characters into `+0x78` | body read (batch 195) |
| `0x7001764b84` | `0x38` | 2 | sets the position template from field `+0x8c` | body read (batch 195) |
| `0x7001764bbc` | `0x318` | 7 | uses "`Ichiro`" | string in the body |
| `0x7001768480` | `0x160` | 1 | uses "`Team %d, player %d` " | string in the body |
| `0x700176941c` | `0x14c` | 1 | uses "`MugshotManager m_RtgtCam`" | string in the body |
| `0x7001769750` | `0x1a0` | 1 | regenerates mugshots through `f_70017699f8` (GeneratedMug_%d) with new[] | body read (batch 196) |
| `0x70017699f8` | `0x1c8` | 1 | uses "`GeneratedMug_%d`" | string in the body |
| `0x7001769bc0` | `0x790` | 1 | uses "`Not Loaded`" | string in the body |
| `0x700176a534` | `0xfc` | 2 | copies eye-accessory controller setup via memcpy and `f_70017084c0` | body read (batch 196) |
| `0x700176a630` | `0x114` | 5 | drops the `+0x804` lock, warning hang in kick via `f_70005a1a90` | body read (batch 196) |
| `0x700176b3fc` | `0x1d0` | 1 | builds the head path via `f_700173e880` (`%s`/`%s`/%s_head) and strncpy | body read (batch 196) |
| `0x700176b5cc` | `0x318` | 1 | uses "`%s-color`" | string in the body |
| `0x700176b8e4` | `0x17c` | 1 | uses "`%s-color`" | string in the body |
| `0x700176bc24` | `0xd0` | 1 | recreates mouth/eye parts via `f_70017076f8` and `f_70017076d0` | body read (batch 196) |
| `0x700176bcf4` | `0x90` | 1 | releases the named part at `+0x8e0` via `f_70017076f8` | body read (batch 196) |
| `0x700176da10` | `0x2f0` | 2 | hair setup gated on `HairCompute`::s_bForceMaskHairDynamics | body read (batch 196) |
| `0x700176dd00` | `0xbc` | 1 | allocates the mugshot manager buffer, logs `MemAlign` failure | body read (batch 196) |
| `0x700176dde4` | `0x80` | 2 | constructs `MugshotManager` m_RtgtCam into the `+0xc40` slot | body read (batch 196) |
| `0x70017702d0` | `0xfd8` | 7 | uses "eteDDSeasonDetails" | string in the body |
| `0x7001771404` | `0x26c` | 3 | uses "`UNIFORMS/EXTRA/GONEYARD`" | string in the body |
| `0x7001771670` | `0x550` | 2 | uses "`%s-normal`" | string in the body |
| `0x7001771bc0` | `0x50` | 1 | uses "`UNIFORMS/EXTRA/ALLRISE`" | string in the body |
| `0x7001771c10` | `0x858` | 4 | uses "worldSeriesCap-normal" | string in the body |
| `0x7001772590` | `0x10d0` | 1 | uses "`ric Flood`" | string in the body |
| `0x7001773660` | `0x130` | 1 | uses "`%s-normal`" | string in the body |
| `0x7001773790` | `0xb5c` | 4 | uses "ColorPalette" | string in the body |
| `0x7001774340` | `0x110` | 3 | uses "`%s-normal`" | string in the body |
| `0x7001774450` | `0xf4` | 2 | uses "`%s-normal`" | string in the body |
| `0x7001774544` | `0x134` | 3 | uses "`Uniforms25`" | string in the body |
| `0x700177481c` | `0x4e8` | 1 | uses "`old_ump_body`" | string in the body |
| `0x7001774dd8` | `0x138` | 1 | uses "`%s_%s`" | string in the body |
| `0x7001774fac` | `0x1c0` | 1 | uses "`shoes_umpire_field`" | string in the body |
| `0x700177516c` | `0x248` | 1 | uses "`$(PLATFORM)/Characters/Heads`" | string in the body |
| `0x70017753b4` | `0xcc` | 1 | uses "`HD%s`" | string in the body |
| `0x7001775480` | `0x34c` | 3 | uses "`umpireBlueBallsack-color`" | string in the body |
| `0x70017757cc` | `0x174` | 1 | uses "`eyelash_%d-normal`" | string in the body |
| `0x7001775940` | `0x2e0` | 1 | uses "`Unnamed Asset`" | string in the body |
| `0x7001775c24` | `0x360` | 1 | uses "`$(PLATFORM)/Characters/MasterFiles/UmpireTextures%s`" | string in the body |
| `0x7001775f84` | `0x268` | 1 | uses "`$(PLATFORM)/characters/masterfiles/Umpire`" | string in the body |
| `0x7001776ad8` | `0x1c0` | 0 | slot 40: applies the `PlayerShaderSpecFresnel` `+0xb80` material | body read (batch 196) |
| `0x7001776d0c` | `0x158` | 0 | slot 42: applies the `+0xb80` material, tails `f_70017295c0` | body read (batch 196) |
| `0x7001776fa8` | `0x2ac` | 1 | uses "`OffS`" | string in the body |
| `0x7001777680` | `0x144` | 0 | uses "`Female_2025Uniforms_`" | string in the body |
| `0x70017778e0` | `0x190` | 3 | builds a NULL%d-named node via `f_70013839d0` | body read (batch 196) |
| `0x70017780f4` | `0x6c` | 0 | uses "`%sH%s`" | string in the body |
| `0x7001778160` | `0x184` | 1 | builds a NULL%d-named node under the `+0x60` owner | body read (batch 196) |
| `0x7001778368` | `0x64` | 0 | uses "`%sG%s`" | string in the body |
| `0x7001779824` | `0x7c4` | 1 | locates grass/dirt textures, builds helmetScratchesMask%d via `f_700177a3bc` | body read (batch 196) |
| `0x7001779fe8` | `0x3d4` | 1 | uses "`WARNING: LocateGrassOrDirtTexture: Failed to locate texture "`%s`"...` " | string in the body |
| `0x700177a3bc` | `0x1e8` | 1 | uses "`helmetScratchesMask%d`" | string in the body |
| `0x700177a938` | `0x364` | 3 | uses "`TransformTexture%d`" | string in the body |
| `0x700177b590` | `0x130` | 1 | uses "`'-.aeiouldcrsntNAEIOUEAEIOU`" | string in the body |
| `0x700177b6c0` | `0x330` | 1 | uses "`ficate policy extension`" | string in the body |
| `0x700177cc5c` | `0x54c` | 1 | uses "`<empty>`" | string in the body |
| `0x700177d1a8` | `0x510` | 1 | uses "`<empty>`" | string in the body |
| `0x700177d778` | `0x3a8` | 2 | uses "`<empty>`" | string in the body |
| `0x700177eca0` | `0x220` | 1 | loads `StandardFemale`/`BodyMeta` via `f_7001781dd0`, clears `+0x58` | body read (batch 196) |

</details>
<details>
<summary><code>0x7001780000</code> to <code>0x70017bffff</code> · 93 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| `0x7001780690` | `0x46c` | 1 | when the state at `+0x28` is 4, draws with helmet-normal | body read (batch 196) |
| `0x7001780c6c` | `0x1e4` | 2 | maps a 0..7 type through `+0x552` to SPFX Dissolve | body read (batch 196) |
| `0x70017814f0` | `0x240` | 1 | uses "`Input Answer for Question %d using Presentation > Send Answer widget`" | string in the body |
| `0x7001781dd0` | `0x408` | 1 | uses "`StandardFemale/BodyMeta_StandardFemale_LowLod`" | string in the body |
| `0x70017822f0` | `0x24c` | 1 | uses "`leasedalpha`" | string in the body |
| `0x7001783560` | `0x300` | 4 | formats fields with %.2f via `f_7001784730` and strncmp | body read (batch 196) |
| `0x7001783860` | `0x968` | 0 | uses "`2X PERFORMANCE GAINS ACTIVATED:` " | string in the body |
| `0x70017841c8` | `0x4dc` | 0 | uses "`calendar_date`" | string in the body |
| `0x7001784730` | `0x1bc` | 2 | uses "`%.2f`" | string in the body |
| `0x7001784930` | `0xb44` | 2 | uses "TsunamiEpisodePlayed" | string in the body |
| `0x70017869a0` | `0x3a4` | 1 | uses "`Dialog Scene %d`" | string in the body |
| `0x7001787300` | `0xd00` | 0 | uses "`EpisodeUnplayed`" | string in the body |
| `0x700178a5fc` | `0x5a4` | 2 | constructs a guarded allocator singleton | body read (batch 197) |
| `0x700178b368` | `0x128` | 1 | inserts a `std::string` key into a tree | body read (batch 197) |
| `0x700178b8e4` | `0x12c` | 1 | inserts a key into the second string tree | body read (batch 197) |
| `0x700178be70` | `0x1a30` | 0 | uses "MissionCompleted" | string in the body |
| `0x700178e6c0` | `0xd8` | 0 | uses "`ERROR: Why are there no pres. items in` " | string in the body |
| `0x700178e798` | `0x10c` | 1 | uses "`ERROR: Why are there no pres. items in` " | string in the body |
| `0x700178ebc0` | `0x4b0` | 0 | uses "`ROPFILEFNAMJSON_XMLLODSLRIGLMAPUDTA_MIDBVHPBVHRLAYRFSCNMETAMESHMTRLCMA`" | string in the body |
| `0x700178fb30` | `0x328` | 1 | checks the `UNSKIPPABLE` flag and returns a 0-5 skip state | body read (batch 197) |
| `0x700178fe58` | `0xa8` | 1 | uses "`:UNSKIPPABLE`" | string in the body |
| `0x7001791b94` | `0x8c` | 1 | logs hang in kick and dispatches `+0x58` on the `+0x78` object | body read (batch 197) |
| `0x7001793eb0` | `0x180` | 3 | starts streaming a requested present, warns when the file is missing | body read (batch 197) |
| `0x7001794030` | `0x238` | 2 | uses " `doesn't exist, but was requested to play.`" | string in the body |
| `0x70017942f0` | `0x338` | 0 | uses " `because we're already streaming a presentation, BAILING`" | string in the body |
| `0x7001794a98` | `0x80` | 0 | uses "`Load FAILED!!!! pres id` " | string in the body |
| `0x7001795378` | `0x18` | 0 | uses "`StreamingPres`" | string in the body |
| `0x7001795fb4` | `0x78` | 1 | sorts the 0xc-stride array with qsort then encodes it | body read (batch 197) |
| `0x700179602c` | `0x31c` | 1 | builds a sorted table of `0x30`-byte entries under a guard | body read (batch 197) |
| `0x7001796760` | `0x10c` | 1 | starts a read: logs hang in kick then calls `f_70012ba7c8` | body read (batch 197) |
| `0x7001796870` | `0x274` | 3 | uses "`helmet-normal`" | string in the body |
| `0x7001796f8c` | `0x35c` | 0 | uses `"Transitions\TransChallenge"` | string in the body |
| `0x70017976cc` | `0x7c` | 7 | binary-searches the table at `+0x18` with bsearch | body read (batch 197) |
| `0x70017983f0` | `0x9cc` | 1 | sets up the Model and mascot allocator pools | body read (batch 197) |
| `0x7001798f30` | `0x3b0` | 1 | uses `"ar_comparisonscene"` | string in the body |
| `0x70017995c0` | `0x324` | 1 | loads the ar_comparisonscene resource and sizes the `+0x20` record list | body read (batch 197) |
| `0x700179a420` | `0x640` | 1 | uses "`WARNING, StartActor failed to get kinematics [`" | string in the body |
| `0x700179bc7c` | `0xb4` | 0 | uses "`ERROR`, Bailing on this canned scene! Appears rosters are not in sync w" | string in the body |
| `0x700179c318` | `0x28` | 1 | uses "`none`" | string in the body |
| `0x700179ca94` | `0xdc` | 2 | uses "`FYI! Scene could not find a valid camera. Is this intentional?`" | string in the body |
| `0x700179ce20` | `0x480` | 0 | vtable slot 71: builds the helmet-normal asset when `+0xd8` set | body read (batch 198) |
| `0x700179f3c8` | `0x248` | 0 | uses "`ERROR>>> Canned Scene Load Failed: UID` " | string in the body |
| `0x700179f610` | `0x154` | 0 | uses "`ERROR>>> Canned Scene Load Failed: UID` " | string in the body |
| `0x700179fb84` | `0x18` | 0 | uses "`none`" | string in the body |
| `0x70017a4700` | `0x2b4` | 12 | uses "`advances to`" | string in the body |
| `0x70017a49d0` | `0x594` | 1 | uses "`has been picked off at`" | string in the body |
| `0x70017a5554` | `0x408` | 1 | uses "`has been tagged out attempting to steal home!`" | string in the body |
| `0x70017a595c` | `0x178` | 1 | uses "`has safely stolen`" | string in the body |
| `0x70017a5ad4` | `0x628` | 3 | uses "`out on a sacrifice fly to`" | string in the body |
| `0x70017a62a8` | `0x6c` | 1 | when counter `+0x6c` is set, emits breaks for via `f_70017a6314` | body read (batch 198) |
| `0x70017a6314` | `0x180` | 3 | uses "`breaks for`" | string in the body |
| `0x70017a727c` | `0x198` | 1 | builds a commentary line via `f_70017a7414` when `+0x14` is at least 3 | body read (batch 198) |
| `0x70017a7414` | `0x3a4` | 1 | uses "`^c%d^%s %s %d%s %s:^c0^`" | string in the body |
| `0x70017a79b8` | `0xe0` | 2 | virtual test at `+0x758`, then emits replaces via `f_70017a7a98` | body read (batch 198) |
| `0x70017a7a98` | `0x6e0` | 4 | uses "`replaces`" | string in the body |
| `0x70017a8178` | `0xf0` | 3 | announces a pitcher change with `f_70017a8268` using id `+0x34` | body read (batch 198) |
| `0x70017a8268` | `0x43c` | 2 | uses "`Pitcher Change:`" | string in the body |
| `0x70017a86a4` | `0x224` | 1 | pitcher swap: virtual `+0x30` on the `+0xc48` object, emits replaces | body read (batch 198) |
| `0x70017a88c8` | `0x25c` | 2 | calls virtual `+0x18` on `+0xc48`, then announces via `f_70017a7a98` | body read (batch 198) |
| `0x70017a8b24` | `0x318` | 1 | substitution dispatcher at `+0xbd0e` choosing the pitcher-change helpers | body read (batch 198) |
| `0x70017a8f74` | `0xe0` | 1 | logs advances to via `f_70017a4700` and moves the runner | body read (batch 198) |
| `0x70017a9054` | `0x410` | 2 | uses "`grounds into a double play,`" | string in the body |
| `0x70017a9464` | `0x228` | 1 | uses "`INVALID`" | string in the body |
| `0x70017a968c` | `0x8c` | 1 | ends the game: plays audio via `f_70017ae684`, clears flags | body read (batch 198) |
| `0x70017aa1ac` | `0x140` | 1 | clears `+0x1a24` and emits bbb via `f_70017b3614` | body read (batch 198) |
| `0x70017aac1c` | `0x860` | 3 | uses "`reaches base on a dropped throw error by`" | string in the body |
| `0x70017ab47c` | `0x143c` | 4 | uses "grounds into a force out," | string in the body |
| `0x70017ac9f0` | `0x1c4` | 8 | uses "`P%d: Swinging Strike (%d-%d)`" | string in the body |
| `0x70017acbb4` | `0x310` | 1 | uses "`%s%s^n^%s%s`" | string in the body |
| `0x70017acec4` | `0xfc` | 3 | uses "`Found career player` " | string in the body |
| `0x70017ae684` | `0x604` | 3 | `SCREAM` audio code | strings name the library |
| `0x70017b0e08` | `0x444` | 1 | uses "`%s %s (%d) %s %s%s`" | string in the body |
| `0x70017b1534` | `0x4d0` | 4 | home-run handler: negates a float and emits hits a home run | body read (batch 198) |
| `0x70017b1a04` | `0x34c` | 1 | uses "`hits a home run`" | string in the body |
| `0x70017b1d50` | `0x2dc` | 1 | uses "`%s %s (%d) %s %s%s`" | string in the body |
| `0x70017b202c` | `0x514` | 1 | uses "reaches first on an infield hit." | string in the body |
| `0x70017b2540` | `0x3cc` | 1 | pitch-result switch: at `+0x1a00` state 0xb emits Swinging Strike | body read (batch 198) |
| `0x70017b2978` | `0x228` | 3 | uses " `^c%d^%s %s^c0^`" | string in the body |
| `0x70017b3284` | `0x90` | 1 | checks runner flags and calls `f_70017b65b4` on second base | body read (batch 198) |
| `0x70017b3614` | `0x1fc` | 1 | uses " bbb" | string in the body |
| `0x70017b3810` | `0x5f0` | 1 | uses "`, but the runner is back safely.`" | string in the body |
| `0x70017b3e00` | `0x540` | 2 | pitch outcome handler: announces a pickoff via `f_70017a49d0` | body read (batch 198) |
| `0x70017b4340` | `0x3f0` | 3 | uses "`intentionally walks`" | string in the body |
| `0x70017b4730` | `0x360` | 3 | uses "`called out on strikes.`" | string in the body |
| `0x70017b4a90` | `0x214` | 2 | uses "`is hit by the pitch.`" | string in the body |
| `0x70017b65b4` | `0x32c` | 2 | uses "`second base`" | string in the body |
| `0x70017b6984` | `0xc0` | 2 | when flag `+0xbcc8+0x3c` is set, calls the pitcher-change path | body read (batch 198) |
| `0x70017b8f40` | `0x570` | 1 | play text dispatcher that can emit intentionally walks | body read (batch 198) |
| `0x70017b94b0` | `0x78` | 1 | clears the play state at `+0xbd09` and plays audio | body read (batch 198) |
| `0x70017ba82c` | `0xdc` | 2 | awards an RTTS token via `f_7000444050` for event `x1` up to `0x10a` | body read (batch 198) |
| `0x70017bd730` | `0x80` | 1 | scans array of names with strcasecmp to find a match | body read (batch 199) |
| `0x70017bd958` | `0x24` | 0 | deleting destructor: calls `f_70017bd8c0` then tail frees | body read (batch 199) |
| `0x70017be360` | `0x410` | 1 | uses "`$(PLATFORM)/stadiums/common/fieldlogos/fieldlogofont`" | string in the body |

</details>
<details>
<summary><code>0x70017c0000</code> to <code>0x70017fffff</code> · 127 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| `0x70017c14f0` | `0x60` | 1 | uses "`AAA_AFFILIATES`" | string in the body |
| `0x70017c19d0` | `0x350` | 1 | uses `"S_WEAK_HITS_CPU"` | string in the body |
| `0x70017c1d20` | `0x1c0` | 1 | uses "`s9Amp`" | string in the body |
| `0x70017c33b4` | `0x3c` | 1 | copies `0x142` bytes into `+0xb98+0x104` and sets flag | body read (batch 199) |
| `0x70017c65f0` | `0x150` | 1 | JSON face-appearance parser reading numbers with strtol | body read (batch 199) |
| `0x70017c6740` | `0x1cc` | 1 | uses "GetFaceAppearanceFromSerialized_FROMJSON : `ERROR` : Failed to process J" | string in the body |
| `0x70017c690c` | `0x4ab4` | 1 | uses "GetFaceAppearanceFromSerialized_FROMJSON : `ERROR` : Failed to process J" | string in the body |
| `0x70017cb3d0` | `0x40` | 1 | uses "`BAT_GLOVES_DESC`" | string in the body |
| `0x70017cb5c0` | `0x144` | 1 | uses "`D_HSV`" | string in the body |
| `0x70017cb760` | `0xa0` | 1 | uses "`NAME_FONT_STYLE`" | string in the body |
| `0x70017cb800` | `0x1c0` | 1 | uses "`s9Amp`" | string in the body |
| `0x70017cbaa0` | `0x210` | 1 | uses "`D_HSV`" | string in the body |
| `0x70017cbd40` | `0x70` | 1 | uses "`LOGO_FINISH_STYL`" | string in the body |
| `0x70017cbdb0` | `0x1c0` | 1 | uses "`s9Amp`" | string in the body |
| `0x70017cc030` | `0x1ec` | 1 | uses "`D_HSV`" | string in the body |
| `0x70017cc2a0` | `0x40` | 1 | uses "`CAT_GEAR_DESC`" | string in the body |
| `0x70017cc490` | `0x210` | 1 | uses "`D_HSV`" | string in the body |
| `0x70017cd1b4` | `0x24` | 1 | thunk calling two memsets `f_70017d1894` and `f_70017d18a0` | body read (batch 200) |
| `0x70017cd540` | `0x90` | 1 | uses "`CENTER_Y`" | string in the body |
| `0x70017cd5d0` | `0x1c0` | 1 | uses "`s9Amp`" | string in the body |
| `0x70017cd880` | `0x60` | 1 | uses "`H_VAL`" | string in the body |
| `0x70017cdc40` | `0x70` | 1 | uses "`H_VAL`" | string in the body |
| `0x70017cdcb0` | `0x1c0` | 1 | uses "`s9Amp`" | string in the body |
| `0x70017cdf50` | `0x40` | 1 | uses "`JACKET_DESC`" | string in the body |
| `0x70017ce140` | `0x124` | 1 | uses "`D_HSV`" | string in the body |
| `0x70017ce2c0` | `0x90` | 1 | uses "`PINSTRIPES_STYLE`" | string in the body |
| `0x70017ce350` | `0x1c0` | 1 | uses "`s9Amp`" | string in the body |
| `0x70017ce5e0` | `0x2bc` | 1 | uses "`D_HSV`" | string in the body |
| `0x70017ce980` | `0xf0` | 1 | uses "`UNION_DATA`" | string in the body |
| `0x70017cea70` | `0x1c0` | 1 | uses "`s9Amp`" | string in the body |
| `0x70017ced40` | `0xd4` | 2 | uses "`D_HSVA`" | string in the body |
| `0x70017cee44` | `0x18` | 4 | copies up to 15 characters from `x1` into `x0`+1 via strncpy | body read (batch 200) |
| `0x70017cee5c` | `0x18` | 4 | copies up to 15 characters from `x1` into `x0+0x11` via strncpy | body read (batch 200) |
| `0x70017cf0b0` | `0x70` | 4 | initialises function-local static at `+0x3e8` under `__cxa_guard` | body read (batch 200) |
| `0x70017cf124` | `0x60` | 1 | zeroes `0x380` bytes at `+0x410` then copies from `x1` | body read (batch 200) |
| `0x70017cf1e0` | `0xb0` | 1 | uses "`LOGO_FILE_HEADER`" | string in the body |
| `0x70017cf530` | `0x190` | 1 | uses "`D_LOGO_HEADER`" | string in the body |
| `0x70017cf770` | `0xc0` | 1 | uses "`TOT_LAYER_STORED`" | string in the body |
| `0x70017cf830` | `0x1c0` | 1 | uses "`s9Amp`" | string in the body |
| `0x70017cfae0` | `0x140` | 1 | uses "`D_LAYER_INFO`" | string in the body |
| `0x70017cfc70` | `0x80` | 1 | uses "`SLEEVE_NUM_STYLE`" | string in the body |
| `0x70017cfcf0` | `0x1c0` | 1 | uses "`s9Amp`" | string in the body |
| `0x70017cff80` | `0x1ec` | 1 | uses "`D_HSV`" | string in the body |
| `0x70017d01f0` | `0x40` | 1 | uses "`ORT_COUNTERS`" | string in the body |
| `0x70017d04e0` | `0x40` | 1 | uses "`OTHER_ITEM_DESC`" | string in the body |
| `0x70017d06d0` | `0x188` | 1 | uses "`D_HSV`" | string in the body |
| `0x70017d08c0` | `0x50` | 1 | uses "`PINSTRIPES_STYLE`" | string in the body |
| `0x70017d0bf0` | `0x210` | 1 | uses "`D_HSV`" | string in the body |
| `0x70017d0ea0` | `0x60` | 1 | uses "`LOGO_DATA`" | string in the body |
| `0x70017d0f00` | `0x200` | 1 | uses "`D_LOGO_DATA`" | string in the body |
| `0x70017d1570` | `0x60` | 1 | uses "`EPISODDE_ID`" | string in the body |
| `0x70017d18c0` | `0x60` | 1 | uses "`PACKED_DATA`" | string in the body |
| `0x70017d1cd0` | `0x90` | 1 | uses "`ERRORS1`" | string in the body |
| `0x70017d1d60` | `0x1c0` | 1 | uses "`s9Amp`" | string in the body |
| `0x70017d2010` | `0x80` | 1 | uses "`WINNER`" | string in the body |
| `0x70017d2090` | `0x1c0` | 1 | uses "`s9Amp`" | string in the body |
| `0x70017d2330` | `0x390` | 1 | uses "`D_SEAS_PIT_INFO`" | string in the body |
| `0x70017d28c0` | `0x60` | 1 | uses "`PLAYOFF_ROUNDS`" | string in the body |
| `0x70017d2ba0` | `0x100` | 1 | uses "`D_PLAYOFF_ROUND`" | string in the body |
| `0x70017d2d90` | `0x60` | 1 | uses "`INIT_VALUES`" | string in the body |
| `0x70017d3510` | `0x60` | 1 | uses "`GAME_DATA`" | string in the body |
| `0x70017d3730` | `0x100` | 1 | uses "`D_SINGLE_G_DATA`" | string in the body |
| `0x70017d3830` | `0x240` | 1 | uses "`m_singleGameData`" | string in the body |
| `0x70017d3be0` | `0x150` | 1 | uses "`ACCESSORY_COLORS`" | string in the body |
| `0x70017d3d30` | `0x1c0` | 1 | uses "`s9Amp`" | string in the body |
| `0x70017d406c` | `0x30e8` | 1 | uses `"m_nElbowGuardPattern"` | string in the body |
| `0x70017da490` | `0x100` | 1 | uses "`WINNING_PIT`" | string in the body |
| `0x70017da590` | `0x1c0` | 1 | uses "`s9Amp`" | string in the body |
| `0x70017da880` | `0x140` | 1 | uses "`PHYSICAL_RESULT`" | string in the body |
| `0x70017da9c0` | `0x1c0` | 1 | uses "`s9Amp`" | string in the body |
| `0x70017dadd0` | `0x220` | 1 | uses "`D_PLR_PROFILE`" | string in the body |
| `0x70017db0c0` | `0x310` | 1 | uses `"COLLARBONE_SCALE"` | string in the body |
| `0x70017db3d0` | `0x1c0` | 1 | uses "`s9Amp`" | string in the body |
| `0x70017db834` | `0x2588` | 1 | uses "`ession connection established!` " | string in the body |
| `0x70017e0470` | `0x40` | 1 | uses "`AWARDS_DATA`" | string in the body |
| `0x70017e0734` | `0xcb8` | 1 | uses `"m_nALRelieverOfTheYear"` | string in the body |
| `0x70017e2190` | `0x300` | 1 | uses "`YRS_REMAINING`" | string in the body |
| `0x70017e2490` | `0x1c0` | 1 | uses "`s9Amp`" | string in the body |
| `0x70017e2a50` | `0x160` | 1 | uses "`D_PLAYER_ACC`" | string in the body |
| `0x70017e2bc0` | `0x90` | 1 | uses "`CUSTOM_UNIFORMS`" | string in the body |
| `0x70017e2c50` | `0x130` | 1 | uses "`D_CUSTOM_LOGOS`" | string in the body |
| `0x70017e2d90` | `0x60` | 1 | uses "`UNIFOM_DESC`" | string in the body |
| `0x70017e2df0` | `0xf0` | 1 | uses "`D_UNIFORM_DESC`" | string in the body |
| `0x70017e3000` | `0x90` | 1 | uses "`DRAFT_ORDER`" | string in the body |
| `0x70017e3090` | `0x1c0` | 1 | uses "`s9Amp`" | string in the body |
| `0x70017e3430` | `0x40` | 1 | uses "`PICKS`" | string in the body |
| `0x70017e3730` | `0x40` | 1 | uses "`EGGS`" | string in the body |
| `0x70017e3780` | `0xc0` | 1 | uses "`DATABASE_INDEX`" | string in the body |
| `0x70017e3840` | `0x1c0` | 1 | uses "`s9Amp`" | string in the body |
| `0x70017e3b50` | `0x60` | 1 | uses "`FREE_AGENTS`" | string in the body |
| `0x70017e3bb0` | `0xf0` | 1 | uses "`D_FREE_AGENTS`" | string in the body |
| `0x70017e3d40` | `0x70` | 1 | uses "`PACKED_DATA`" | string in the body |
| `0x70017e4110` | `0x60` | 1 | uses "`PLAYERS_REPLACED`" | string in the body |
| `0x70017e4470` | `0xe0` | 1 | uses "`INDUCTION_YEAR`" | string in the body |
| `0x70017e4550` | `0x1c0` | 1 | uses "`s9Amp`" | string in the body |
| `0x70017e4850` | `0x140` | 1 | uses "`D_CAREER_TOTALS`" | string in the body |
| `0x70017e4a50` | `0x390` | 1 | uses "`GAMES_PLAYED`" | string in the body |
| `0x70017e4de0` | `0x1c0` | 1 | uses "`s9Amp`" | string in the body |
| `0x70017e51a0` | `0x2040` | 1 | uses "`m_nInningsPitched`" | string in the body |
| `0x70017e92a0` | `0xe0` | 1 | uses "`FIRST_NAME`" | string in the body |
| `0x70017e9380` | `0x1c0` | 1 | uses "`s9Amp`" | string in the body |
| `0x70017e96e0` | `0xb0` | 1 | uses "`INNINGS_PLAYED`" | string in the body |
| `0x70017e9790` | `0x1c0` | 1 | uses "`s9Amp`" | string in the body |
| `0x70017e9a50` | `0x1c8` | 1 | uses "`D_LS_NOTABLE`" | string in the body |
| `0x70017ea060` | `0xb0` | 1 | uses "`8_BIT_DATA_1`" | string in the body |
| `0x70017ea110` | `0x1c0` | 1 | uses "`s9Amp`" | string in the body |
| `0x70017ea420` | `0x734` | 1 | uses `"P_COMPLETEGAMES"` | string in the body |
| `0x70017eaea4` | `0x42a8` | 1 | uses "ile Pitching Difficulty option, using ANY for matchmaking " | string in the body |
| `0x70017f3120` | `0xb0` | 1 | uses `"CLOSER_ENTRANCE"` | string in the body |
| `0x70017f31d0` | `0x1c0` | 1 | uses "`s9Amp`" | string in the body |
| `0x70017f3494` | `0x5b8` | 1 | uses "`m_nCloserEntrance`" | string in the body |
| `0x70017f4010` | `0x670` | 1 | uses "`BAT_PRC_L_FIELD`" | string in the body |
| `0x70017f4680` | `0x2b4` | 1 | walks `0x20`-byte records formatting a summary, puts warnings on mismatch | body read (batch 203) |
| `0x70017f4980` | `0x298` | 1 | uses "`s9Amp`" | string in the body |
| `0x70017f4f8c` | `0x24a4` | 1 | uses "`is Gill - DATE: %02d/%02d/%02d` " | string in the body |
| `0x70017f9a00` | `0xa0` | 1 | uses "`MOUND_MUSIC_HNDL`" | string in the body |
| `0x70017f9aa0` | `0x1c0` | 1 | uses "`s9Amp`" | string in the body |
| `0x70017f9d68` | `0x4f4` | 1 | uses "`m_nBatterWalkupMusicStartIndex`" | string in the body |
| `0x70017fa750` | `0x90` | 1 | uses "`CURR_SALARY`" | string in the body |
| `0x70017fa7e0` | `0x1c0` | 1 | uses "`s9Amp`" | string in the body |
| `0x70017faa8c` | `0x8d0` | 1 | uses "`m_nContractLength`" | string in the body |
| `0x70017fbce0` | `0x40` | 1 | uses "`FLAGS`" | string in the body |
| `0x70017fbd20` | `0x284` | 1 | dumps a value as text via puts and five format helpers | body read (batch 204) |
| `0x70017fbfb0` | `0x1550` | 1 | uses `"m_bWorldBaseballClassic"` | string in the body |
| `0x70017fec20` | `0x284` | 1 | prints via puts, writes 16-byte pairs at `+0x150`..`+0x1f0` | body read (batch 204) |
| `0x70017feed0` | `0x794` | 1 | uses `"AT_BATS_TMON_RHP"` | string in the body |
| `0x70017ff9d8` | `0x4638` | 1 | uses "LiveRosterEngine::ActivateRosterFile executing (%s) " | string in the body |

</details>

## Functions by shape

These functions have no string and no symbol. The shape is read from the generated C: a getter loads a field and returns it, a forwarder tail-calls another function, an empty stub returns at once. They are counted here; listing them one by one would run to thousands of rows.

| Shape | Count | Meaning |
|---|---|---|
| unknown | 9911 | no simple shape; counted with its caller only |
| tailcall | 2030 | tail-calls another function |
| getter | 934 | reads a field and returns it |
| empty | 928 | returns immediately; an empty virtual hook |
| dispatch | 299 | calls through a table |
| setter | 297 | writes a field |
| thunk | 132 | jumps through a function pointer |
| const | 92 | returns a constant |
| trap | 27 | unreachable trap (an assert stub) |
