`_Generated` by `tools/map_functions_doc.py` from `work/map/index/` (and `work/map/saves/schema.json` for Save schema). `tools/map_roles.py` and `tools/save_schema.py` build that input from the game's code and saves. The pages are rebuilt on every run, so edit the tools, not the output._

`_Tags`: C string, symbol or import; I inferred via shape of code or call graph; H inferred via neighbours._

Region E: 7,346 functions read from their own code (652 confirmed by a string or a named callee, 6,675 inferred from the operations, 19 guesses). The roles are unverified; the audit is on [Read roles](Read-roles).

Rows are in address order, folded in 256 KB bands. The columns are the address, the role in plain words, and the tag that records what the reader relied on.

<details>
<summary><code>0x7001400000</code> – <code>0x700143ffff</code> · 381 functions</summary>

| Address | Role | Tag |
|---|---|---|
| `0x7001400470` | loco end-transition handler calling `f_70018c1360` | I |
| `0x7001400800` | large loco end transition calling five helpers | I |
| `0x7001401ae0` | loco transition variant, 280 omitted ops | I |
| `0x7001401f40` | loco transition helper with single `f_70018c1360` call | I |
| `0x7001402230` | computes heading with atan2f then updates loco state | I |
| `0x70014030d0` | atan2f heading update for loco transition | I |
| `0x7001403550` | computes heading via atan2f for transition | I |
| `0x70014036b0` | pitcher wild-pitch end transition builder | I |
| `0x7001403ae0` | builds transition record then tail-calls `f_7001403ee0` | I |
| `0x7001403ee0` | transition step calling `f_70018c1360` | I |
| `0x70014040d0` | computes heading then tail-calls `f_70014066b0` | I |
| `0x7001404660` | working-state heading update with atan2f | I |
| `0x70014047e0` | transition setup calling four helpers | I |
| `0x7001404a60` | atan2f heading helper for working state | I |
| `0x7001404be0` | working-state update calling five helpers | I |
| `0x7001404e30` | indexes list at `+0xd0` and returns element | I |
| `0x7001404ef0` | loco update, 306 omitted ops | I |
| `0x70014053b0` | replaces catch interval, 432 omitted ops | I |
| `0x7001405a40` | working-state interval update with four helpers | I |
| `0x7001405e40` | grows vector of `0x10`-byte elements via allocator | I |
| `0x7001405f18` | vector destructor releasing buffer via `f_700055b040` | I |
| `0x7001405f50` | deleting destructor freeing buffer then self | I |
| `0x7001406130` | copies vector elements with memcpy | I |
| `0x7001406394` | destructor freeing buffer at `+0x18` then self | I |
| `0x70014063f0` | vector reserve and copy using memcpy after allocation | I |
| `0x7001407210` | vector insert helper calling `f_7001407760` | I |
| `0x7001407390` | compares vector elements and calls `f_7001442e18` | I |
| `0x7001407540` | vector insert/erase shuffling with four helpers | I |
| `0x7001407760` | vector element compare helper calling `f_7001407390` | I |
| `0x700140789c` | initialises `0x40`-byte record from object at `+0x760` | I |
| `0x70014078dc` | clears `0x11f` bytes and rebuilds sub-objects | I |
| `0x7001407b78` | handles state ids `0x13e`/`0x122` with table setup | I |
| `0x7001407e7c` | remaps state id then tail-calls `f_700143d760` | I |
| `0x7001408084` | large loco routine, 376 omitted ops | I |
| `0x70014086e4` | validates player, calls `f_700144e9f0`, checks `+0x650` | I |
| `0x7001408778` | guards interval clear on `+0x650` being non-null | I |
| `0x70014087e0` | normalises two ints at `+0x2d4`/`+0x2d8` then long routine | I |
| `0x700140bbac` | stopped-pickup idle handler, 348 omitted ops | I |
| `0x700140c190` | compares two counts at `+0x104` and `+0x108` | I |
| `0x700140c2a0` | gates on state `+0x258` above 8 then large update | I |
| `0x700140d118` | loco update with six helper calls | I |
| `0x700140d780` | lazily allocates `+0x650` sub-object via operator new | I |
| `0x700140d7c8` | destroys `+0x650` sub-object and clears pointer | I |
| `0x700140d804` | frees pointers at `+0x100` and `+0x108` | I |
| `0x700140d918` | resets flag bytes and quadwords of `+0x650` object | I |
| `0x700140d95c` | tail-calls `f_7001407e7c` on `+0x80` member | I |
| `0x700140d98c` | returns 1.0f after tail-calling `f_70013f1090` | I |
| `0x700140da20` | returns 7 or 1 from interval code range test | I |
| `0x700140db3c` | checks flags at `+0xb0+0x300` then calls `f_7001678648` | I |
| `0x700140dc2c` | initialises player intervals, stores handle at `+0x1b8` | I |
| `0x700140dd14` | state `0xc377` handler, 333 omitted ops | I |
| `0x700140e34c` | virtual call through `+0x268` then `f_7001354920` | I |
| `0x700140e3a4` | update with virtual dispatch through vtable`+0x8` | I |
| `0x700140e614` | returns float from `+0x80` member, 0 when null | I |
| `0x700140e688` | tests interval ids `0xc364` and `0xc377` | I |
| `0x700140e744` | tests interval ids `0xc364` and `0xc377` | I |
| `0x700140e830` | dispatches virtual at `+0x650+0x10` after `f_700144afa8` | I |
| `0x700140ecb0` | vtable slot builds interval `0xc363` via `f_7001443f10` | I |
| `0x700140ed18` | vtable slot 3 creates Catch Loco Ring via `f_700140e908` | C |
| `0x700140eda8` | updates ring state with five helper calls | I |
| `0x700140f098` | looks up interval via `f_700144b3c0` and checks `+0x60` | I |
| `0x700140f0e0` | tests interval `0xc361` flag `0x2000` | I |
| `0x700140f14c` | virtual call through `+0x98` with handle at `+0x1b8` | I |
| `0x700140f190` | linear search of array `+0xc0`, stores index at `+0x110` | I |
| `0x700140f220` | interval removal and cleanup with three helpers | I |
| `0x700140f420` | builds player animation object calling seven routines | I |
| `0x700140f800` | queries `+0xd70` object twice via `f_700136b834` | I |
| `0x700140f850` | resets members `+0x8e8` and `+0xd70` | I |
| `0x700140fe40` | virtual call through `+0x70` guarded by `+0x6b8`/`+0xaa0` | I |
| `0x700140ffb0` | returns constant 1 | I |
| `0x700140ffc0` | compares `+0x280` handle then calls `f_7001385a9c` | I |
| `0x70014100b0` | handles state `0x25-0x29` with six helpers | I |
| `0x70014102b0` | dispatches to `+0x6b8` object with flag from `+0x104` | I |
| `0x70014104bc` | vtable slot 8: virtual check then Bad_Headgear_Request call | C |
| `0x7001410590` | virtual check then calls `f_70012c3c00` | I |
| `0x7001410684` | deleting destructor calling `f_700147f09c` then free | I |
| `0x70014106d8` | deleting destructor calling `f_700147f09c` then free | I |
| `0x7001410734` | calls `f_70014422f0` and sets flag `+0x9c` | I |
| `0x700141075c` | tests interval id equals `0x719` | I |
| `0x70014107bc` | tests interval id equals `0x1490` | I |
| `0x70014107e0` | tests table lookup entry byte +7 equals 5 | I |
| `0x70014108d0` | tests table lookup value equals `0x26` | I |
| `0x7001410918` | tests table lookup value equals 1 | I |
| `0x700141096c` | tests flag bit and halfword +2 equals 4 | I |
| `0x7001410a40` | compares tagged handle fields +8 and `+0xc` | I |
| `0x7001410b28` | tests table lookup value equals 1 | I |
| `0x7001410b7c` | tests table lookup value equals `0x21` | I |
| `0x7001410bd0` | returns 1 when guarded `+0xc` id equals 1 | I |
| `0x7001410c30` | returns 1 when guarded `+0xc` id equals 2 | I |
| `0x7001410c90` | tests guarded `+0xc` id against 2, returns 0/1 | I |
| `0x7001410d10` | checks guarded `+0xc` id equals 2, returns 1 | I |
| `0x7001410d68` | returns `0x10` when `+0xc` id is 4, else `0x13` | I |
| `0x7001410de8` | builds 0xb-element record with operator new and memset | C |
| `0x7001411138` | destructor: installs vtable at +0 and releases `+0x140` member | I |
| `0x70014112b0` | deleting destructor: calls `f_7001411138` then frees this | C |
| `0x7001411460` | grows vector at `+0x0`/`+0x10` by `MemAlign`, tails `f_7001414bd0` | I |
| `0x7001411ba0` | scans 8-byte list from `+0x9e8`, stores count at `+0x400` | I |
| `0x7001411c40` | hashes 32-bit field `+0x418` with 64-bit mix constants | I |
| `0x7001411d30` | walks list at `+0x9e8` while counter at `x2` is nonzero | I |
| `0x7001411de0` | advances 8-byte iterator after checking `+0x808` counter 0xf | I |
| `0x7001411e70` | indexes up to 16 slots by id, returns slot pointer | I |
| `0x7001412010` | walks list under `+0x140`/`+0x40` computing an element index | I |
| `0x7001412120` | walks list comparing key field, reads byte at entry+7 | I |
| `0x7001412220` | steps bounded list at `+0x9e8` until counter exhausted | I |
| `0x70014122f0` | looks up slot `x1` in table `+0x760`, returns live entry | I |
| `0x7001412360` | maps state `0x26`..`0x29` to 6/7, forwards `f_70018c16b0` | I |
| `0x70014126b0` | counts entries under `+0x140`/`+0x18`, returns index+1 | I |
| `0x7001412820` | rebuilds list at `+0x760` via `f_7001412a00` and `f_7001414bf0` | I |
| `0x7001412a00` | inserts 8-byte element, reallocates vector, tails `f_7001412ad8` | I |
| `0x7001412ad8` | calls `f_7001412820` with 9 and `0x21`, then `f_70018c1360` | I |
| `0x7001412b80` | builds 4-argument transition entry, calls `f_7001414bf0` | I |
| `0x7001412da0` | walks entries via `+0x140`/`+0x50`, returns one | I |
| `0x7001412e90` | walks entries via `+0x140`/`+0x20`, returns one | I |
| `0x7001412fa0` | maps states 1/3/4 to clip 9 then table lookup | I |
| `0x7001413080` | maps clip index: below 5 to 4/10, else +5 | I |
| `0x7001413170` | dispatches on state byte via table at `+0x3f2`, calls `f_7001411540` | I |
| `0x7001413860` | clears four pointer fields at `+0x188`..`+0x1a0` | I |
| `0x70014138a0` | looks up entry in container `+0x140`, calls `f_70018c1360` | I |
| `0x70014139a0` | returns 1 when list at `+0x758` has a matching entry | I |
| `0x7001413a10` | searches `+0x758` list, calls `f_7001443d24` per entry | I |
| `0x7001413ab0` | searches `+0x758` list then calls `f_7001443d24` | I |
| `0x7001413c20` | destructor: vtable from `+0x158`, releases member `+0x560` | I |
| `0x7001414330` | copies list at `+0x18` with memcpy, frees old | C |
| `0x70014145bc` | destructor: installs vtable from `+0x1a8`, frees `+0x18` buffer | I |
| `0x7001414650` | grows vector at `+0x8` with memcpy, tails `f_7001414850` | I |
| `0x7001414870` | inserts 8-byte element and calls `f_7001414a80` | I |
| `0x7001414950` | grows vector reached via `[x0]`, tails `f_7001414a80` | I |
| `0x7001414aa0` | grows vector at `+0x0` and tails `f_7001414bd0` | I |
| `0x7001414bf0` | grows vector, calls `f_7000344aec` then `f_7001414d20` | I |
| `0x7001414d20` | frees 8-byte element buffer after checking count | I |
| `0x7001414d98` | resets `+0x1e8` buffer then allocates `0x98` bytes | I |
| `0x7001414e00` | iterates count at `+0x7b8` calling `f_700141599c` | I |
| `0x7001414e70` | frees `+0x7b8` entries then tails `f_70005e69d0` with `0xc1` | I |
| `0x7001414f50` | iterates count at `+0x7b8` calling `f_700141599c` | I |
| `0x7001414fc0` | grows count at `+0x1e8` and rebuilds via `f_7001415120` | I |
| `0x7001415120` | reallocates `0x58`-byte records with operator new[] and free | C |
| `0x70014155d0` | removes entry: decrements `+0x7b8` count, calls `f_70014159f8` | I |
| `0x7001415740` | reallocates buffer at `+0x1e0` then tails `f_70000001d0` | I |
| `0x7001415890` | allocates `0x50` bytes and stores handle at `+0x30` | I |
| `0x7001415958` | checks fields `+0x0`/`+0x8`/`+0x24` nonzero, returns 1 | I |
| `0x700141599c` | tests `+0x0`/`+0x8`/`+0x24` fields then calls `f_70013872e4` | I |
| `0x70014159f8` | validates handle then calls `f_7001356190` and `f_70013576dc` | I |
| `0x7001415cb0` | builds `0xf8`-byte record with memcpy/memset, calls `f_7001441024` | C |
| `0x7001416928` | picks current clip from `+0x490`/`+0xc0`, calls `f_700143ddd4` | I |
| `0x7001416a24` | evaluates clip index `+0x104` and calls `f_7001418d34` | I |
| `0x7001416c88` | large pose update over 403 ops calling `f_700135027c` | I |
| `0x7001417370` | chain of boolean queries `f_700146c5c8`.. returning 0/1 | I |
| `0x7001417440` | null-checked `+0xc` id test returning 0/1 | I |
| `0x70014174b0` | if type `+0x8` is 6 builds transition via `f_7001412ad8` | I |
| `0x7001418030` | virtual dispatch at vtable`+0x60` then tests `+0x9c`==1 | I |
| `0x70014180b0` | tests type `+0x8`==1 and gate byte `+0x10` | I |
| `0x7001418170` | virtual dispatch then tests field `+0x9c`==6 | I |
| `0x7001418200` | null-checked `+0xc` id test returning 0/1 | I |
| `0x7001418264` | computes pose from `f_7001440dd0`, applies via `f_70013f0260` | I |
| `0x7001418380` | virtual dispatch, `+0x9c`==6, calls `f_7001469620` | I |
| `0x70014183f0` | interpolates weights `+0x480`..`+0x488` and blends poses | I |
| `0x7001418890` | blends pose weights at `+0x474`/`+0x478`, calls `f_700145aa80` | I |
| `0x7001418d34` | 4156-byte per-frame pose evaluation over clips, calls `f_7001469620` | I |
| `0x7001419d70` | tests wrapper `+0x8`==1 and nested id 3 | I |
| `0x7001419e10` | tests `+0x9c`==6 then byte table entry [`x8`+1] | I |
| `0x7001419eb0` | tests `+0x9c`==6 then `f_7001469620` and `f_70014699e0` | I |
| `0x7001419f10` | tests `+0x9c`==1 and id in `+0x9e8` table | I |
| `0x7001419f70` | tests `+0x9c`==6 and id in `+0x9e8` table | I |
| `0x7001419fd0` | tests `+0x9c`==1 then compares `+0xc` id | I |
| `0x700141a040` | tests `+0x9c`==6 and id in `+0x9e8` table | I |
| `0x700141a0a0` | tests `+0x9c`==1 and id in `+0x9e8` table | I |
| `0x700141a100` | tests `+0x9c`==6 and id in `+0x9e8` table | I |
| `0x700141a160` | tests `+0x9c`==1 and id in `+0x9e8` table | I |
| `0x700141a1c0` | tests `+0x9c`==6 then compares `+0xc` id | I |
| `0x700141a240` | checks `+0x9c` is zero then `+0x10` gate and id | I |
| `0x700141a2b0` | tests `+0x9c`==6 then id in `+0x9e8` table | I |
| `0x700141a330` | tests `+0x9c`==6 then id in `+0x9e8` table | I |
| `0x700141a3b0` | tests `+0x9c`==6 then runs 264-op transition block | I |
| `0x700141a844` | sums six boolean animation queries, tails `f_70013f1200` | I |
| `0x700141a998` | interpolates `+0x18`/`+0x108` against `+0x20`/`+0x110` | I |
| `0x700141adc0` | returns 1 if `x0` in `0x16e-0x171` or `0x68-0x6b` | I |
| `0x700141ade0` | computes heading with atan2f and builds turn transition | C |
| `0x700141cb58` | main `LocoManager` update: 2120 ops choosing transitions | I |
| `0x700141ead0` | writes blend float `+0x45c` then calls `f_70014307d0` | I |
| `0x700141ebb4` | guarded `+0xc` id test returning inverted 0/1 | I |
| `0x700141ec50` | small state <=8 writes float `+0x114`, calls `f_700181c83c` | I |
| `0x700141ed24` | id test then compares byte table entry | I |
| `0x700141edc0` | virtual dispatch then tests field `+0x9c`==6 | I |
| `0x700141ee90` | virtual dispatch then tests field `+0x9c`==6 | I |
| `0x700141ef44` | checks `+0x459` then calls `f_7001442e18` and `f_700143de88` | I |
| `0x700141f354` | tests bits 19/20 of `+0x18` then float check | I |
| `0x700141f3b4` | if `+0x8` set and speed >0 builds motion path | I |
| `0x700141fdc0` | gated on `+0x122`: per-frame update calling `f_70014183f0` | I |
| `0x700142585c` | clears `+0x90` block and stores flag at `+0x60` | I |
| `0x70014258a4` | clears `+0xa0` block and zeroes `+0x64` | I |
| `0x70014258f0` | transition entry: `f_7001415cb0` then throttle and `f_700141736c` | I |
| `0x7001425980` | sinf/cosf circular blend then calls `f_7001443db0` | C |
| `0x70014260fc` | sin/cos path update from `+0xe0` flags, writes `+0x28` | C |
| `0x7001426f70` | guarded `+0xc` id test with inverted result | I |
| `0x7001426fd0` | guarded `+0xc` id test returning 1 on match | I |
| `0x7001427030` | guarded `+0xc` id test returning 1 on match | I |
| `0x7001427090` | guarded `+0xc` id test returning 1 on match | I |
| `0x70014270f0` | id test then compares byte table entry | I |
| `0x7001427190` | guarded `+0xc` id test returning 1 on match | I |
| `0x70014271f0` | id test then runs 310-op body | I |
| `0x7001427730` | tests `+0x9c`==6 then byte table entry [`x8`+1] | I |
| `0x70014277d0` | if speed `+0x30` >0 does virtual call and `f_7001442e18` | I |
| `0x7001427960` | tests `+0x9c`==6 then runs 668-op reaction logic | I |
| `0x7001428510` | virtual dispatch then tests field `+0x9c`==6 | I |
| `0x70014285d8` | clamps with FP `MAXNM` then resolves reaction idle | I |
| `0x700142875c` | virtual dispatch, `+0x9c`==6, calls `f_7001469620` | I |
| `0x70014288d0` | aim/blend update: `f_700144b3c0` then radial `f_7001456040` | I |
| `0x7001428d24` | rebuilds animation set and frees old entries | I |
| `0x7001429374` | handles state `0x16`/`0x17` (id&~1), calls `f_700143c22c` | I |
| `0x7001429b60` | tests `+0x9c`==6 then compares field with 4 | I |
| `0x7001429c20` | virtual dispatch then tests field `+0x9c`==6 | I |
| `0x7001429c90` | reads `+0x470`, radial aim update calling `f_700135027c` | I |
| `0x700142a050` | builds foot/IK query chain, calls `f_70013a8e08` | I |
| `0x700142a1e4` | returns last `+0xc0` entry's virtual `+0x60` result | I |
| `0x700142a234` | computes heading with atan2f then applies `f_70013f16e0` | C |
| `0x700142a470` | if nested type==1 evaluates `f_7001385acc` and floats | I |
| `0x700142a598` | clip-based blend update calling `f_7001445f7c` | I |
| `0x700142b6ec` | `+0x9c`==1 branch: delivery reaction, calls `f_7001443e84` | I |
| `0x700142c908` | if `+0x120` blend via `f_70014183f0`, tails `f_7001445f00` | I |
| `0x700142dc10` | guarded `+0xc` id test returning 1 on match | I |
| `0x700142dc80` | guarded `+0xc` id test returning 1 on match | I |
| `0x700142dcf0` | guarded `+0xc` id test against 2 | I |
| `0x700142dd5c` | guarded `+0xc` id test against 2 | I |
| `0x700142ddb0` | guarded `+0xc` id test returning 1 on match | I |
| `0x700142de20` | guarded `+0xc` id test returning 1 on match | I |
| `0x700142de84` | guarded `+0xc` id test against `0x21` | I |
| `0x700142dee4` | guarded `+0xc` id test against `0x21` | I |
| `0x700142df50` | id test then compares byte `+0xb` with `0x21` | I |
| `0x700142dfc0` | id test then float compare, returns 0/1 | I |
| `0x700142e080` | id test using unsigned compare (CC_CS) | I |
| `0x700142e0d0` | guarded `+0xc` id test returning 1 on match | I |
| `0x700142e140` | guarded `+0xc` id test returning 1 on match | I |
| `0x700142e1b0` | guarded `+0xc` id test returning 1 on match | I |
| `0x700142e210` | id test then compares byte +5 with `0x13` | I |
| `0x700142e2e0` | guarded `+0xc` id test returning 1 on match | I |
| `0x700142e350` | guarded `+0xc` id test returning 1 on match | I |
| `0x700142e3c0` | builds view: owner at `+0x0`/`+0x8`, `+0x490` at `+0x10` | I |
| `0x700142e468` | applies blend when `+0xac` <=0 and `+0x1a` bit2 clear | I |
| `0x700142e588` | per-frame update of nested clip, calls `f_700146adc8` | I |
| `0x700142e6a0` | clears `+0xc0` then tails `f_7001438940` with phase | I |
| `0x700142e840` | tests low 16 bits ==3 then applies `f_700146dae8` | I |
| `0x700142e924` | checks `+0x320` below `0x31` then interpolates `+0x20` float | I |
| `0x700142ea80` | passes `0x12` to `f_7001443010` then long state compare | I |
| `0x700142f370` | returns bit selected by id from a table word | I |
| `0x700142f460` | guarded `+0xc` id test returning 1 on match | I |
| `0x700142f4d0` | helper taking 4 args: float>0 then `f_7001354a64` | I |
| `0x700142f654` | clip event handler chain over `f_70014697cc`, gated `+0x120` | I |
| `0x700142f9f0` | if `+0x60` set and field `+0x4` >=5 calls `f_700142f4d0` | I |
| `0x700142fdb4` | composes flags from `+0x4`/`+0x70`, tails `f_700142f4d0` | I |
| `0x70014302f0` | tests `f_700146f018` then tails `f_700146efb8` | I |
| `0x7001430330` | guarded `+0xc` id test returning 1 on match | I |
| `0x7001430388` | computes pose then tails `f_700142f4d0` with `0x38` | I |
| `0x70014307d0` | per-frame motion dispatcher on `+0x20`/`+0x9c`, calls five helpers | I |
| `0x70014308f4` | branches on field `+0x4` ==8/2 and applies blend | I |
| `0x7001430ae4` | branches on `+0xbc` in `0x27`..`0x28` then id test | I |
| `0x7001430b60` | state handler selecting motion from `+0x104` list | I |
| `0x7001431010` | if type `+0x8`==1 forwards match to `f_700144cba0` with 0xe | I |
| `0x7001431170` | maps `+0xbc` range to mask test, compares byte `+0x13` | I |
| `0x7001431200` | id test then compares byte `+0x9` with 0xa | I |
| `0x70014312f4` | guarded `+0xc` id test against 6 | I |
| `0x70014313ac` | guarded `+0xc` id test against `0x13` | I |
| `0x7001431470` | guarded `+0xc` id test returning 1 on match | I |
| `0x70014314f0` | guarded `+0xc` id test returning 1 on match | I |
| `0x7001431570` | guarded `+0xc` id test returning 1 on match | I |
| `0x70014315f0` | id test returning `x8` flag from table lookup | I |
| `0x70014316a4` | id test then nonzero compare of `x9` with 4 | I |
| `0x7001431720` | id test comparing table word `x9` with id | I |
| `0x70014317a0` | id test then nonzero compare of `x9` with 4 | I |
| `0x7001431820` | guarded `+0xc` id test returning 1 on match | I |
| `0x7001431880` | id test, early exit when values are equal | I |
| `0x70014318f0` | guarded `+0xc` id test against 2 | I |
| `0x700143195c` | guarded `+0xc` id test against 0 | I |
| `0x70014319c8` | guarded `+0xc` id test against `0x50` | I |
| `0x7001431a30` | guarded `+0xc` id test returning 1 on match | I |
| `0x7001431aa0` | id test then nonzero compare, returns 0/1 | I |
| `0x7001431b50` | guarded `+0xc` id test returning 1 on match | I |
| `0x7001431bc0` | guarded `+0xc` id test returning 1 on match | I |
| `0x7001431c30` | needs `+0x9c`==0 then mask test and byte `+0x13` | I |
| `0x7001431cc0` | walk-to-jog blend using `+0x104` list, calls `f_700143a720` | I |
| `0x7001431ea0` | virtual slot 3: reads `+0xe0`/`+0x18` then calls `f_70014560ac` | I |
| `0x7001431f5c` | throttle: gated on `+0x125`, calls `f_700141cb58` | I |
| `0x700143258c` | compares pose floats against 10000.0f, calls `f_7001418890` | I |
| `0x7001432f08` | blend update when `x1` list exists, calls `f_700135027c` | I |
| `0x70014333d0` | throttle branch when `+0x38` >0, calls `f_700011044c` | I |
| `0x7001433ce8` | if `+0xd1` or `+0xf1` set calls `f_7001429c90` | I |
| `0x7001433eb0` | dispatches on `+0x10` with `f_7001385fc0` and `f_700142875c` tests | I |
| `0x7001434230` | calls `f_7001439ea4` then `f_700144afa8` with `+0x1f0`, tails | I |
| `0x70014342a0` | if arg non-null, loads handler at `+0x1f0` and tail-calls `f_700144afa8` | I |
| `0x70014342d0` | zeroes call args and runs the transition via `f_7001415cb0` and `f_70014326a0` | I |
| `0x70014344f0` | compares a float with 1e-5 then dispatches virtual call at `+0xf0` | I |
| `0x7001434640` | fills a nine-argument call with id `0x27` and float 9984.0 | I |
| `0x7001434760` | builds the sub-object at `+0xc29` through `f_7001443f10` and `f_700143a5e8` | I |
| `0x7001435640` | queries state `0xc361` then updates via `f_700146cd20` and `f_700144b270` | I |
| `0x7001435b40` | enqueues a working-ring entry with priority 2 and 9984.0 | I |
| `0x7001435f60` | same id `0x27` and 9984.0 argument block, returns `x19` | I |
| `0x7001436090` | empty stub, returns immediately | H |
| `0x70014360a0` | empty stub, returns immediately | H |
| `0x70014360b0` | empty stub, returns immediately | H |
| `0x70014360c0` | finds a motion via `f_700144eb20` and resets it through `f_7001439ea4` | I |
| `0x7001436190` | when state `0xc361` matches, samples the ring via `f_700144b270` | I |
| `0x7001436280` | reads the float at `+0x768` and evaluates state `0xc361` | I |
| `0x7001436460` | checks state codes `0xc361` and `0xc378` | I |
| `0x7001436500` | tests state `0xc361` and reads the ring entry | I |
| `0x7001436640` | loops the `0xc361` test over an int array, ANDs results | I |
| `0x70014366a0` | large state `0xc361` query and ring-entry update | I |
| `0x7001436c00` | guards null, tests state `0xc361`, registers a ring entry | I |
| `0x7001436d20` | tests `f_7001436c00` then tail-calls the `0xc361` query | I |
| `0x7001436d60` | loops the `0xc361` query over the count in `x21` | I |
| `0x7001436de0` | sets up the `0xc361` record and calls `f_70013f16e0` | I |
| `0x7001436f60` | queries state `0xc361` and processes the ring entry | I |
| `0x7001437410` | resolves state `0xc361` and updates the curve via `f_700141075c` | I |
| `0x70014376c0` | copies a 12-byte struct from `+0x760` into `f_7001437410` args | I |
| `0x7001437710` | pushes a motion via `f_7001435640` and sets flags at `+0x28` | I |
| `0x7001438430` | computes a transform from the header via `f_7001355340` and `f_70013540cc` | I |
| `0x700143851c` | grows a vector of 8-byte slots and memmoves the tail | C |
| `0x70014386a0` | inserts or fills 8-byte slots in a vector with memmove | C |
| `0x70014393c0` | compares entries by the +4 float, delegating to `f_70014395c0` | I |
| `0x70014395c0` | compares two entries by float at +4 then int16 at +0 | I |
| `0x70014396e0` | sorts at most five 8-byte entries with the two comparators | I |
| `0x70014399b0` | switches on argument 2 and evaluates the curve via `f_7001442e18` | I |
| `0x7001439c84` | virtual update: flag `+0x1f9` gates `f_700144d094`, then tail `f_7001445e18` | I |
| `0x7001439de4` | advances the ring index and checks counts at `+0x100`..`+0x108` | I |
| `0x7001439ea4` | clears and rebuilds the motion ring at `+0x104` with memset and memcpy | C |
| `0x700143a40c` | copies a motion record and merges its flag word at `+0x28` | C |
| `0x700143a720` | removes the last ring entry at `+0xc0` and memmoves the table | C |
| `0x700143a8bc` | resets a loco object with memset, clears `+0x1fc`, tail `f_7001444d10` | C |
| `0x700143ac10` | calls virtual `+0x30` then builds a pose via `f_7001443db0` | I |
| `0x700143b04c` | stores kind at `+0x8` and pointer at `+0x10`, then queries type 7 | I |
| `0x700143b550` | reinitialises a timer record and tail-calls `f_700145e3a4` | I |
| `0x700143b664` | iterates pose nodes, handling state `0x24` through `f_700143ba48` | I |
| `0x700143ba48` | walks the `+0x10` child of the bound node and evaluates its pose | I |
| `0x700143bbd0` | skips when the float at `+0x8c` is at or below 1.19e-7 | I |
| `0x700143bd3c` | when flag `+0x100` is set, registers the motion and stores its head | I |
| `0x700143bf3c` | forwards the sub-object at `+0x98` to `f_700144cba0` | I |
| `0x700143bf44` | forwards the sub-object at `+0x98` to the tag query `f_700144ccb0` | I |
| `0x700143bf4c` | forwards `+0x98` and the arg field `+0x18` to `f_700144ccb0` | I |
| `0x700143bf58` | reports whether the motion lookup for the id succeeds | I |
| `0x700143bf8c` | branches on kind 1 or 6 at `+0x8` and calls `f_700146a764` | I |
| `0x700143c0e0` | tries tag codes `0xc351` and `0xc359` after `f_700143bf8c` | I |
| `0x700143c13c` | queries the ring for tag code `0xc359` | I |
| `0x700143c148` | checks code `0xc359` present and scans another ring entry | I |
| `0x700143c22c` | resolves the target from `+0x10` and `+0x258` then dispatches `f_700146b7f8` | I |
| `0x700143c3f0` | queries the ring with code `0x221` and calls `f_700146b77c` | I |
| `0x700143c4a0` | predicate on header type at `+0x258` offset by `0x21` and non-null arg | I |
| `0x700143c51c` | same `+0x258` type predicate for a different caller set | I |
| `0x700143c5a4` | same `+0x258` type predicate, single caller | I |
| `0x700143c62c` | normalises the target then switches on kind at `+0x9c` | I |
| `0x700143c924` | returns true when kind `+0x9c` is 1 and byte `+0x10` is 3 | I |
| `0x700143ca00` | accepts kind 6 or 1 at `+0x9c` then calls `f_7001410b7c` | I |
| `0x700143caf8` | predicate: kind `+0x9c` is 1 and byte `+0x10` set | I |
| `0x700143cb5c` | checks kind `+0x9c` then queries code `0xc378` | I |
| `0x700143cc7c` | queries the ring for tag code `0xc35a` | I |
| `0x700143cc88` | if code `0xc375` is held, updates the motion and calls `f_7001460f74` | I |
| `0x700143ce80` | large locomotion evaluator computing the pose and blends | I |
| `0x700143d760` | prepends `x1` to the list at `+0xa8` when absent | I |
| `0x700143d78c` | loads a pose reference from `+0x1c` and resets `+0x84` | I |
| `0x700143db54` | returns 0.0 or the slot value for the given id | I |
| `0x700143dbb0` | multiplies the two floats of the looked-up slot | I |
| `0x700143dc24` | passes bit 4 of `+0x104` as a bool to `f_700135027c` | I |
| `0x700143dc78` | divides values from `+0x268` and `+0x270` after a tag query | I |
| `0x700143dd48` | reads the `+0x10` child flag and calls `f_7001385b5c` | I |
| `0x700143ddd4` | kind 6 case: calls `f_700146dae8` then `f_700019cdc8` | I |
| `0x700143de88` | main per-frame loco update branching on flags into many helpers | I |
| `0x700143e888` | reads a byte from the node table at `+0x808` and compares | I |
| `0x700143e91c` | tests the `+0x808` table entry against `0x21` | I |
| `0x700143e97c` | tests the `+0x808` table byte at `+0xf` against `0x5d` | I |
| `0x700143e9e4` | tests the `+0x808` table entry against 5 | I |
| `0x700143ea44` | second copy of the `+0x808` table test against `0x21` | I |
| `0x700143eaa4` | third copy of the `+0x808` table test against `0x21` | I |
| `0x700143eb14` | requires `f_7001469d50` true then tests the `+0x808` table | I |
| `0x700143edd4` | same `f_7001469d50` guard then a different table compare | I |
| `0x700143f054` | maps ids other than `0x74` to a motion slot value | I |
| `0x700143f114` | resolves a 16-bit state id and sets the motion float | I |
| `0x700143f254` | if enabled, compares id `0x73` and writes the value | I |
| `0x700143f2f8` | same `0x73` id check without the pose call | I |
| `0x700143f370` | evaluates the motion curve selected by kind at `+0x8` | I |
| `0x700143f6e4` | large state-machine step through the f_700146bxxx helpers | I |
| `0x700143fba0` | compares a byte from the node table at `+0x9e8` | I |
| `0x700143fc00` | tests the `+0x808` table entry and calls `f_700012cedc` | I |
| `0x700143fd00` | checks kind 6 then a nested byte equal to `0x0a` | I |
| `0x700143fe10` | large dispatcher rebuilding motion objects by kind at `+0x8` | I |

</details>
<details>
<summary><code>0x7001440000</code> – <code>0x700147ffff</code> · 800 functions</summary>

| Address | Role | Tag |
|---|---|---|
| `0x70014404f0` | tests the `+0x9e8` table byte for the node | I |
| `0x7001440540` | constructs a vector: zeroes the header, allocates and memmoves | C |
| `0x70014405d0` | predicate: kind `+0x8` is 1 and nested byte set, variant 1 | I |
| `0x7001440640` | same kind==1 nested-byte predicate, variant 2 | I |
| `0x70014406b0` | same kind==1 nested-byte predicate, variant 3 | I |
| `0x7001440720` | same kind==1 nested-byte predicate, variant 4 | I |
| `0x7001440790` | same kind==1 nested-byte predicate, variant 5 | I |
| `0x7001440800` | same kind==1 nested-byte predicate, variant 6 | I |
| `0x7001440870` | walks the variant and compares a 16-bit code with `0xd78` | I |
| `0x7001440910` | calls `f_70013583e4` on the `+0x10` node and returns 1 or 0 | I |
| `0x7001440988` | reads the `+0x10` node and calls `f_700135359c` with `0x1a` | I |
| `0x7001440a5c` | evaluates the `+0x10` node through five animation helpers | I |
| `0x7001440d60` | looks up a motion slot and returns its pointer at `+0x4c` | I |
| `0x7001440dd0` | looks up a motion slot by the given id | I |
| `0x7001440e30` | resolves a slot and updates its blend through five helpers | I |
| `0x7001441024` | computes the base pose at `+0x10` and clears flag `+0x100` | I |
| `0x7001441110` | calls `f_7001441140` with a stack bool out-parameter | I |
| `0x7001441140` | clamps the index at `+0x108` to zero through the count at `+0x104` | I |
| `0x700144121c` | accumulates a 3-float vector into `+0xe0`..`+0xe8` and zeroes it | I |
| `0x70014412a4` | accumulates into `+0xfc` and applies it via `f_70013f1200` | I |
| `0x7001441368` | resolves a motion slot then tail-dispatches vtable at `+0x18` | I |
| `0x7001442024` | constructs the loco object with the `+0xc29` sub-object | I |
| `0x70014421f0` | tests bit n of two constant masks for the 16-bit id | I |
| `0x7001442240` | returns true for ids `0x1d` and `0x1e` with inverted flags | I |
| `0x7001442268` | initialises a motion record: kind `+0x9c`, id `0x74` at `+0xa8` | I |
| `0x70014422f0` | per-frame motion updater advancing the `+0x10` record | I |
| `0x7001442740` | blends the pose depending on bits at `+0x18` and `+0x3` | I |
| `0x7001442a34` | computes a heading angle with atan2f and clamps to one | C |
| `0x7001442e18` | accessor mapping a 16-bit motion id to a float, default -1.0 | I |
| `0x7001442f44` | constructs a motion record and runs the per-frame update | I |
| `0x7001442f9c` | constructs a record, calls `f_7001443cf0` then tail `f_70014422f0` | I |
| `0x7001443010` | returns the float at `+0x18` for ids above `0x73` | I |
| `0x7001443144` | returns a float for ids up to `0x8c` | I |
| `0x7001443264` | scales the three floats at `+0x760` by record factors | I |
| `0x700144338c` | checks id ranges `0x73`..`0x8b` then calls `f_7001385abc` | I |
| `0x700144343c` | when bit 7 at `+0x18` is set, reads `+0x2f` and calls `f_7001385abc` | I |
| `0x70014434d0` | transfers the record at `+0xa0` to another object and clears it | I |
| `0x70014434e8` | computes a length with sqrt from the `+0x10` variant | I |
| `0x70014435d4` | computes a pose transform from a variant record over six helpers | I |
| `0x7001443978` | tests the variant 16-bit code against `0x2cf1` | I |
| `0x70014439b4` | masked variant code test around `0x2cf1` | I |
| `0x7001443a4c` | returns -988.0 when `+0xb8` is `0xfc23`, else converts to float | I |
| `0x7001443a84` | same -988.0 conversion for the field at `+0xba` | I |
| `0x7001443abc` | sets the variant pointer at `+0x0` and tail-calls `f_7001443ac8` | I |
| `0x7001443ac8` | evaluates a motion record transform through six helpers | I |
| `0x7001443cf0` | stores two 16-bit ids and marks the record valid | I |
| `0x7001443d08` | writes a 16-bit id into the shared variant and the record | I |
| `0x7001443d24` | same 16-bit id setter, second copy | I |
| `0x7001443d40` | reads the variant id and byte `+0x8`, tail-calls `f_7001387034` | I |
| `0x7001443d68` | tail-calls `f_7001385d80` with the variant id and two flags | I |
| `0x7001443db0` | tail-calls `f_7001385d88` with a flag set to 1 | I |
| `0x7001443dfc` | tail-calls `f_7001385d88` passing the caller float | I |
| `0x7001443e44` | queries `f_7001353d30` and returns bit 6 | I |
| `0x7001443e84` | queries `f_7001353d30` and returns bit 7 | I |
| `0x7001443ec4` | binds a record to the `+0x278` owner and clears `+0x80` | I |
| `0x7001444034` | resets a pose record: masks `+0x28`, clears `+0x1c`/`+0x64`/`+0x78`, sets 1.0 | I |
| `0x7001444088` | copies a record via memcpy using the size at `+0x220` | C |
| `0x70014440f4` | virtual per-frame pose update branching on flags at `+0x28` | I |
| `0x700144465c` | applies the `+0x74` pose when bit 0 of `+0x28` is set | I |
| `0x70014448b0` | large pose mixer calling six animation helpers | I |
| `0x7001444ca0` | checks a normalised float at `+0x0` against 0 and 1.0 | I |
| `0x7001444da4` | virtual `+0x60` dispatch then compares the id with `0x73` | I |
| `0x7001444dfc` | evaluates a pose entry chosen by the pointer at `+0x268` | I |
| `0x7001444f34` | major virtual update resetting and evaluating the whole pose graph | I |
| `0x7001445c2c` | when bit 44 of `+0x28` is set, tail-calls `f_7001383d14` | I |
| `0x7001445f00` | samples the float at `+0x20` and stores a flag word at `+0x28` | I |
| `0x7001445f7c` | virtual pose query at `+0x60` then blends via `f_7001442e18` | I |
| `0x70014464c0` | very large virtual step of the pose state machine | I |
| `0x7001446ef4` | checks the pose at `+0xac` and bit 2 of `+0x1a` | I |
| `0x7001446fa4` | large per-frame update with a virtual `+0x60` dispatch | I |
| `0x70014479a8` | resolves a motion by kind `+0x9c` and calls `f_7001469620` | I |
| `0x7001447b0c` | virtual entry clearing `+0x1c` then recomputing the pose | I |
| `0x7001447dc8` | virtual step through the `+0x68` sub-object then `f_70014479a8` | I |
| `0x70014485b8` | tests the `+0x808` table value equal to zero | I |
| `0x7001448624` | tail-calls `f_7001350c68` with a packed id and byte | I |
| `0x7001448654` | interpolates between the floats at `+0x90` and `+0x94` with `+0x60` | I |
| `0x70014486c4` | tests bit 30 of `+0x28` and evaluates the pose at `+0x760` | I |
| `0x700144942c` | virtual `+0x60` result mapped through `f_7001442e18` | I |
| `0x70014494dc` | advances a timer at `+0x74` by 0.25 steps and returns it | I |
| `0x70014495cc` | advances the timer at `+0x78` by `+0x1c` minus `+0x20`, clamped | I |
| `0x7001449618` | stores the base`+0x3f0` pointer and the argument at `+0x8` | I |
| `0x7001449630` | virtual entry reading `+0x8` and forwarding a size argument | I |
| `0x7001449710` | writes a default through two out-pointers then reads the node | I |
| `0x70014497f0` | iterates the `+0x10` array resetting `+0x14`, destructor loop | I |
| `0x70014498d0` | applies a keyframe through virtual `+0x90` to two records | I |
| `0x7001449e10` | finishes a blend: updates `+0x38` and calls `f_7001444d10` | I |
| `0x700144a140` | virtual `+0x60` on the `+0x28` owner, returns 1.0 | I |
| `0x700144a230` | clone: copies ring counts `+0x100`..`+0x108` and the `+0xe8` pointer | I |
| `0x700144a2d0` | advances the ring of active motions and updates poses | I |
| `0x700144a8d0` | steps one motion record and advances its ring index | I |
| `0x700144ad3c` | returns a 1.0/0.0 pair when the `+0xd0` motion exists | I |
| `0x700144ade0` | virtual entry checking kind `+0x14` is 1 then `f_7001444f34` | I |
| `0x700144b270` | compares the ring kind at `+0x18` with the argument and rescans | I |
| `0x700144b790` | returns the newest ring entry at index `+0x104` minus one | I |
| `0x700144b7fc` | guards on ring flags and stores a masked flag word at `+0x28` | I |
| `0x700144b96c` | returns bit 1 of the current ring entry flag at `+0x28` | I |
| `0x700144b984` | advances the ring index modulo `+0x100` and dispatches virtual `+0xa8` | I |
| `0x700144ba28` | stores the owner pointer at `+0x7d0` | I |
| `0x700144ba40` | clamps the ring index using `+0x10c` then tail `f_700144bbb0` | I |
| `0x700144bbb0` | runs a scratch record at `+0x20`..`+0x38` through two helpers | I |
| `0x700144bc60` | virtual entry blending a ring entry, defaulting to -1.0 | I |
| `0x700144bee0` | picks the current ring entry and virtual-calls `+0x98` | I |
| `0x700144c090` | keyed by the byte at `+0xe` of the argument, calls `f_7001449f80` | I |
| `0x700144c3dc` | virtual entry at `+0x70` returning a float, default 0 | I |
| `0x700144cba0` | scans the motion ring at `+0xc0` while flag `+0x28` is set | I |
| `0x700144ccb0` | tests whether the tag code in `x1` is held by the ring | I |
| `0x700144cd84` | compares field `+0x100` with virtual-call result, returns bool | I |
| `0x700144ce30` | reads counters `+0x108`/`+0x10c` then frees owned buffer | I |
| `0x700144d0a0` | grows vector from `+0x0`..`+0x10` to `x1` entries | I |
| `0x700144d210` | constructs catch ring, zeroing vector and allocating 8 elements | I |
| `0x700144d3f0` | constructs catch loco ring with zeroed vector and 8-element alloc | I |
| `0x700144d5d0` | constructs object, memsets `0x48` bytes and allocates vector | C |
| `0x700144d9b0` | constructs object, memsets `0x48` bytes and allocates vector | C |
| `0x700144dd90` | constructs object then calls `f_7001451770` initialiser | I |
| `0x700144df70` | constructs large object with memset, operator new, 578 more ops | C |
| `0x700144e8f0` | lazily creates object at `+0x7d8` via operator new | I |
| `0x700144e940` | destroys and frees object at `+0x7d8`, clears pointer | C |
| `0x700144e980` | returns table entry at `+0x7d8` indexed by `LD32[x9+0x258]` | I |
| `0x700144e9f0` | returns entry at `+0x7d8` selected by flag `x1` and `+0x288` | I |
| `0x700144eab0` | returns table entry at `+0x7d8` indexed by `LD32[x9+0x258]` | I |
| `0x700144eb20` | bounds-checks index at `+0x258`, returns entry from `+0x7d8` | I |
| `0x700144ebc0` | returns entry from list `+0x78` at index `+0x258` | I |
| `0x700144ec00` | indexes array at `+0x90` by `x0`&1, returns element | I |
| `0x700144ec94` | allocates `0x28`-byte object and stores it at `+0x7e0` | C |
| `0x700144ecc8` | frees object at `+0x7e0` and clears the pointer | C |
| `0x700144f6e8` | resets container at `+0x18` then calls `f_700144f720` | I |
| `0x700144f838` | replaces pointer at `+0x0`, freeing the old value | I |
| `0x700144f8f0` | grows vector, memsets new storage, calls `f_700144fa60` | C |
| `0x700144fb80` | loads slot `+0x8f0`, constructs `f_70013f1e60` object | I |
| `0x700144fc40` | loads slot `+0x8f0`, constructs `f_70013fb340` object | I |
| `0x700144fd00` | loads slot `+0x8f0`, constructs `f_7001410de8` object | I |
| `0x700144fdc0` | loads slot `+0x8f0`, constructs `f_70014501d4` object | I |
| `0x700144fe80` | loads slot `+0x8f0`, constructs `f_7001460344` object | I |
| `0x700144ff40` | loads slot `+0x8f0`, constructs `f_7001467030` object | I |
| `0x7001450000` | loads slot `+0x8f0`, constructs `f_700146f528` object | I |
| `0x70014500c0` | loads slot `+0x8f0`, constructs `f_7001450174` object | I |
| `0x7001450174` | calls three initialisers then tails `f_700144e8f0` | I |
| `0x7001450190` | runs destructor chain then tails `f_70014572e0` | I |
| `0x70014501ac` | caches flag at `+0xbc` then forwards to `f_70014422f0` | I |
| `0x70014501d4` | sets vtable from `+0x298` and constructs object with `x2`=6 | I |
| `0x7001450340` | destructor body, releases owned object at `+0x20` | I |
| `0x70014503ec` | deleting destructor, calls `f_7001450340` then free | C |
| `0x7001450410` | forwards container at `+0x20` with tag 0xa | I |
| `0x7001450450` | copies entry from source `+0x18` using memcpy | C |
| `0x7001450654` | initialises slot from `+0xbc` byte and memcpy payload | I |
| `0x7001450ab8` | clears list at `+0x18` and re-adds entries | I |
| `0x7001450c00` | forwards container at `+0x40` with tag 0xa | I |
| `0x7001450c34` | forwards container at `+0x40` with tag 0 | I |
| `0x7001450c70` | derives index from count `+0x48`, calls `f_70018c1360` | I |
| `0x7001450dc8` | calls `f_700144ed04` then returns `LD64[x8+0x18]` | I |
| `0x7001450de4` | tests `LD32[x8+0x30]` then stores vtable at `+0x0` | I |
| `0x7001450e30` | destructor body, frees owned pointer at `+0x18` | C |
| `0x70014510b0` | copies or erases entries in range with memcpy | C |
| `0x70014513c4` | destructor body, frees owned pointer at `+0x18` | C |
| `0x70014514e0` | grows `0x40`-byte-element vector and copies old data | C |
| `0x7001451770` | resets ring state via `f_7001443f10` with size `0xc361` | I |
| `0x7001451f9c` | updates puppet ring using 10000.0 constant and `f_7001657330` | I |
| `0x7001452b98` | reads manager `+0x6a8`/`+0x1730`, calls `f_70016703f0` | I |
| `0x7001452d74` | large ring update calling six subsystem functions | I |
| `0x70014537d0` | checks state `+0x8` equals 1, updates via `f_7001385acc` | I |
| `0x70014540fc` | dispatches on `LD32[x8+0x258]` minus 9 state | I |
| `0x7001454f84` | sets `ST8[x4+0xef]`=1, calls `f_70014552d0` and `f_70014348e0` | I |
| `0x70014560ac` | zero-fills object via `f_7001443f10`, writes pair at `+0xd8` | I |
| `0x7001456130` | checks type `+0x9c` equals 6, forwards `f_7001474d80` | I |
| `0x7001456240` | large container rebuild with memset, allocation and insertion | C |
| `0x7001456e30` | computes atan2f angles over array, allocates with operator new[] | C |
| `0x70014572e0` | frees arrays at `+0x2c0` and `+0xdc8` in loop | C |
| `0x70014573d0` | slices `0x40`-byte entries from table `+0x2c0` | I |
| `0x70014574c0` | moves vector elements with memmove, tails `f_70014576e0` | C |
| `0x70014576e0` | resizes `0x10`-byte-element vector, tails `f_70014577bc` | I |
| `0x70014577bc` | points `+0xc0` at entry `LD32[x0+0xe0]` of table `+0x2c0` | I |
| `0x70014578f0` | evaluates orientation from `+0xc0` with sinf and cosf | C |
| `0x70014582c0` | checks type 6 at `+0x9c`, calls `f_700146c568` | I |
| `0x70014585c4` | slot-22 pose update using atan2f and `f_7001458ba4` | C |
| `0x7001458ba4` | virtual call through `+0x60`, compares result with 4.0 | I |
| `0x7001458d68` | tests masked state `+0xe0` against `0x21`, frees temp | I |
| `0x7001459030` | rebuilds inner vector owned by object at `+0x0` | I |
| `0x7001459dd0` | inserts element via `f_700145a380` and shifts buffer | I |
| `0x7001459f70` | compares element pointers then calls `f_7001469a5c` | I |
| `0x700145a140` | rebalances element buffer, returns whether size changed | I |
| `0x700145a380` | merges two element buffers via `f_7001459f70` | I |
| `0x700145a4c0` | resizes `0x20`-byte-element vector, tails `f_700145a698` | C |
| `0x700145a6b0` | resizes 8-byte-element vector, tails `f_7001459174` | C |
| `0x700145a800` | allocates `0x20`-byte entries, writes `0xff` masks at `+0x1c` | C |
| `0x700145aa80` | checks flags `+0x72` and count `+0x70`, calls `f_70013f0260` | I |
| `0x700145ab98` | appends float from `x1` while count `+0x70` below 2 | I |
| `0x700145ac6c` | appends 12-byte entry at index `+0x70` and increments | I |
| `0x700145acf8` | resets curve state and calls `f_700145ad60`/`f_700145afa4` | I |
| `0x700145ad60` | updates curve samples, calling `f_70013f060c` | I |
| `0x700145afa4` | advances blend factor from `+0x74`, calls `f_700145b2d0` | I |
| `0x700145b0a0` | steps curve interpolation via `f_70013f1050` and `f_70013f16e0` | I |
| `0x700145b2d0` | walks entries up to count `+0x70`, tails `f_700145b400` | I |
| `0x700145b400` | recomputes curve, clears `+0x7c`, calls `f_700145c780` | I |
| `0x700145b730` | curve evaluation with sqrtf over `+0x60` data | C |
| `0x700145bb40` | builds curve from `+0x60` data, advances state machine | I |
| `0x700145c050` | interpolates 4-sample curve via `f_700145ad60` | I |
| `0x700145c4a0` | samples curve at `+0x60`/`+0x88` through `f_700145c780` | I |
| `0x700145c780` | evaluates channel at `+0x14` with `f_70013f060c` | I |
| `0x700145cd30` | merges curve channels and advances state | I |
| `0x700145d0c0` | adds sample from `+0x60` to curve via `f_700145ad60` | I |
| `0x700145d354` | initialises node with float -1.0 and count 1 | I |
| `0x700145d370` | large update calling six systems, returns 1 | I |
| `0x700145d980` | guarded update on `x22` object through `f_700143bf44` chain | I |
| `0x700145dc00` | updates state via `f_7001458d68` and `f_700146f260` | I |
| `0x700145e188` | tests floats `+0x8`/`+0xc` and calls six helpers | I |
| `0x700145e364` | allocates `0x18`-byte node and stores at `+0x0` | C |
| `0x700145e3a4` | clears pointer at `x8` and frees it | C |
| `0x700145e3bc` | refreshes node via `f_700145d354` between `f_700055a810` calls | I |
| `0x700145e3f0` | returns whether float at `+0x8` exceeds zero | I |
| `0x700145e404` | forwards owned object to `f_700145d370` | I |
| `0x700145e40c` | forwards owned object to `f_700145d980` | I |
| `0x700145e414` | forwards owned object to `f_700145e188` | I |
| `0x700145e41c` | returns -1.0 when object null, else `f_7001354288` chain | I |
| `0x700145e4b4` | validates inputs, calls `f_700144338c` with `0x12` | I |
| `0x700145e550` | scans array `+0x0`/`+0x8` backwards, returns 0 or 2 | I |
| `0x700145e630` | combines three floats with fma and compares | I |
| `0x700145e788` | returns 0.5f when `x0` equals `0x16` | I |
| `0x700145e7a0` | collects matching entries into output vector, counting loop | I |
| `0x700145eb90` | resizes 8-byte vector, tails `f_700145eda0` | I |
| `0x700145ec70` | rebuilds element array owned at `+0x0`, 757 more ops | I |
| `0x700145f850` | sorts two floats by swapping stored values | I |
| `0x700145fa00` | insertion sort of up to 5 elements, returns flag | I |
| `0x700145fd50` | inserts element into vector, growing by one | I |
| `0x700145fee0` | stores `f_7001442268` result at `+0xbc` | I |
| `0x700145ff08` | stores `f_7001442f44` result at `+0xbc` | I |
| `0x700145ff34` | resets entity with type 4 at `+0x9c` and id `+0xb6` | I |
| `0x700145ff6c` | checks type `+0xbc` against 8 and 0xf | I |
| `0x700145ffc8` | compares masked id `+0xc` with `0x987` | I |
| `0x700146001c` | compares two masked ids derived from `+0xc` | I |
| `0x7001460074` | decodes id and tests bitfield for `0x77b` | I |
| `0x7001460170` | returns whether id at `+0x0` equals `0x22e` | I |
| `0x7001460190` | checks flag `+0x18` and id `0x28d6` | I |
| `0x70014601c8` | maps id `0x28d6` to `0x3d`, else `0x38` | I |
| `0x70014601f8` | tests whether id plus flag byte is at most 4 | I |
| `0x7001460238` | returns whether id is within 3 of `0x114a` | I |
| `0x7001460268` | checks id `0x30bc` and secondary byte `0x6a` | I |
| `0x70014602cc` | returns whether id equals `0x30bc` | I |
| `0x70014602f4` | tests id plus flag against 2 | I |
| `0x700146031c` | tests id plus flag against 2 | I |
| `0x7001460344` | constructs `0x30`-byte object into table at `+0x2d0` | I |
| `0x7001460648` | destructor body, destroys object in table `+0x2d0` | I |
| `0x7001460810` | deleting destructor, calls `f_7001460648` then free | C |
| `0x7001460834` | clamps index to `0x10` and looks up table `+0x2d0` | I |
| `0x70014608ac` | destructor body, frees owned pointer at `+0x18` | C |
| `0x7001460a70` | walks entries at `+0x18`, divides count by `0x2a` | I |
| `0x7001460cb4` | destructor body, frees owned pointer at `+0x18` | C |
| `0x7001460d10` | inserts `0x40`-byte element, copying via memcpy | C |
| `0x7001460f34` | calls `f_7001439d44` then `f_700143b5cc` with null | I |
| `0x7001460f8c` | looks up kind `0x13` object and checks its type | I |
| `0x7001460fd4` | tests whether object of kind `0x13` exists | I |
| `0x7001461038` | looks up kind `0x12` object and tests state | I |
| `0x70014610c0` | calls virtual slot `0x90` for kind `0x13`, returns bool | I |
| `0x7001461118` | calls virtual slot `0x90` for kind `0x13`, tests sign | I |
| `0x700146115c` | looks up kind 2 object, writes constant at `+0x18` | I |
| `0x7001461230` | resets object via `f_7001443f10` with size `0xc361`, writes `+0xee8` | I |
| `0x7001461474` | large update: `f_7001357a64`, `f_7001438430`, `f_700146ff90`, 502 more ops | I |
| `0x7001461c70` | if state `+0x160` >= 3, updates and zeroes `+0xd8` | I |
| `0x7001462cb8` | invokes virtual `+0x30` of object at `+0x268` | I |
| `0x7001462d30` | checks candidate kind 6 and compares bytes | I |
| `0x7001462dd0` | validates kind 6 then calls `f_7001385fb8` with `+0xcc` | I |
| `0x7001462eb0` | blends motion via `f_70013f16e0`, `f_70013f1200` and `f_70013f1050` | I |
| `0x700146336c` | computes distance with sqrtf from `+0xc8`/`+0xdc` | C |
| `0x70014634b0` | blends motion with sqrtf and `f_7001463990` | C |
| `0x7001463990` | guards state `+0x160` <= 2 then blends via `f_70013f1200` | I |
| `0x7001463ae8` | samples curve at `+0xf0`, forwards to `f_70013f16e0` | I |
| `0x7001463fa0` | reads vector at `+0x34`, evaluates curve via `f_700145bb40` | I |
| `0x7001464200` | checks float sign then tails virtual slot `0xf0` | I |
| `0x7001464358` | computes distance from `+0xdc` with sqrtf | I |
| `0x7001464550` | validates two objects, calls `f_7001353dd4` and `f_70013f1050` | I |
| `0x70014646a4` | returns the constant 12.0f | I |
| `0x70014646ac` | slot-21 update: virtual `+0x70` then `f_70014719e8` | I |
| `0x7001464908` | guarded motion update, zeroes out param, calls `f_700145d0c0` | I |
| `0x7001464a5c` | dispatches entry at `+0x98` when flag `+0xe4` set | I |
| `0x7001464b38` | computes angle with atan2f, blends via `f_70013f1200` | C |
| `0x7001464d70` | starts animation on object at `+0x268`, calls `f_700018bca8` | I |
| `0x7001465d90` | queries object via virtual `+0x60`, writes `0xff` mask | I |
| `0x7001465ea0` | stores `f_7001442268` result at `+0xbc` | I |
| `0x7001465ec8` | stores `x3` result at `+0xc0` | I |
| `0x7001465ef0` | resets entity with type 5 at `+0x9c` and id `+0xb6` | I |
| `0x7001465f90` | tests sign of table float `+0x9e8` for object id | I |
| `0x7001465fe8` | returns float from table `+0x3f0` by object id | I |
| `0x7001466040` | returns float from table `+0x43c` by object id | I |
| `0x7001466098` | returns float from table `+0x4cc` by object id | I |
| `0x70014660f0` | classifies state `+0xc0` into three cases | I |
| `0x700146611c` | tests state range 0xf..`0x30` via bitmask | I |
| `0x7001466184` | compares table value `+0x9e8` with 2 | I |
| `0x70014661d0` | checks state `+0xc0` equals `0x69` | I |
| `0x7001466228` | checks state `+0xc0` equals `0x6a` | I |
| `0x7001466290` | tests id `0x1069` and a few nearby ids | I |
| `0x7001466370` | tests ids `0x16eb` and `0xbc0` | I |
| `0x70014663fc` | compares masked id against `0x716` | I |
| `0x7001466618` | tests whether id is within 2 of `0xcc1` | I |
| `0x7001466644` | calls `f_7001385acc` with id and byte `+0x8` | I |
| `0x700146668c` | tests id plus flag against 2 | I |
| `0x70014666b4` | tests whether id is within 2 of `0xcc1` | I |
| `0x70014666d8` | matches id against `0x485` and `0x8bd` | I |
| `0x7001466874` | tests id plus offset against 2 | I |
| `0x70014668e4` | tests whether id is within 8 of `0x219` | I |
| `0x7001466920` | compares table value `+0x9e8` with `0x11` | I |
| `0x7001466968` | compares table value `+0x9e8` with `0x10` | I |
| `0x70014669b0` | tests id offset by `0x55` against 2 | I |
| `0x7001466a1c` | compares table value `+0x808` with `0x46` | I |
| `0x7001466a74` | tests id variants `0x4dd` and `0x539` | I |
| `0x7001466aa0` | tests whether id is within 3 of `0xe6b` | I |
| `0x7001466adc` | checks id in table `+0x808`, calls `f_7001385acc` | I |
| `0x7001466b64` | compares table value `+0x9e8` with 0xf | I |
| `0x7001466bac` | tests one bit of the `+0x808` mask for the handle id | I |
| `0x7001466c04` | true when the `+0x9e8` table entry equals 0xe | I |
| `0x7001466c4c` | true when `+0xc0` counter is 1 or kind word matches `0x19cd` | I |
| `0x7001466cac` | true when the `+0xc0` counter equals `0x49` | I |
| `0x7001466cfc` | range test: kind word between `0x5d5` and `0x5d9` | I |
| `0x7001466d54` | range test: kind word between `0xd0a` and `0xd0d` | I |
| `0x7001466db0` | bitmask test over kind values `0x811` to `0x824` | I |
| `0x7001466de4` | true when the kind word equals `0x297a` | I |
| `0x7001466e08` | kind `0x297a` check then calls `f_70014439b4` | I |
| `0x7001466e60` | resolves the handle then walks the `+0x9e8` table, returns 0 | I |
| `0x7001466f9c` | switch dispatch on state `+0xc0` minus 7, table `+0x33a` | I |
| `0x7001466fd4` | true when the kind word equals `0x3764` | I |
| `0x7001466ff8` | switch dispatch on state `+0xc0` minus 8, table `+0x38c` | I |
| `0x7001467030` | allocates a node while scanning the list at `+0x2f8` | I |
| `0x70014670d0` | constructor: stores [payload`+0x300`]`+0x10` into the object | I |
| `0x7001467134` | destructor: calls `f_70014670d0` then frees the object | C |
| `0x7001467160` | returns element `x1` of the `+0x2f8` vector, stride `0x18` | I |
| `0x70014671f0` | element count of the `+0x2f8` vector, stride `0x18` | I |
| `0x7001467230` | computes an atan2f angle and updates the pose fields | C |
| `0x7001467520` | null-safe node lookup with kind high-bit test, returns 0 on miss | I |
| `0x700146764c` | checks `+0xc0` equals `0x1d` then reads the `+0x9e8` bit | I |
| `0x7001467880` | gates on `f_700146764c` then calls `f_70018c1360` | I |
| `0x7001467980` | walks the `+0x2f8` elements calling `f_70013f1200` | I |
| `0x7001467c24` | builds yaw from atan2f, sinf and cosf into the pose | C |
| `0x7001467f50` | divides by 10.0, clamps to 8, returns a table entry | I |
| `0x7001467fd0` | clamps a float then tail-calls `f_700055b040` | I |
| `0x70014681a4` | destructor: installs vtable`+0x10`, frees the `+0x20` pointer | C |
| `0x7001468420` | copies the `+0x18` element range with memcpy, returns a count | C |
| `0x7001468684` | destructor: frees the `+0x18` pointer, calls `f_700055b040` | C |
| `0x7001468720` | grows the vector at `+0x8` with `MemAlign` and memcpy | C |
| `0x7001468964` | releases via `f_7001439d44` then tail-calls `f_700143b5cc` with 0 | I |
| `0x700146898c` | calls the virtual at vtable`+0x90` then adds float `+0xf60` | I |
| `0x70014689d0` | looks up record `0x11` via `f_700144b3c0` and checks its type | I |
| `0x7001468a18` | looks up record `0x12` via `f_700144b3c0` and stores a field | I |
| `0x7001468b00` | large state update calling `f_700010a3d4`, `f_7001468f04`, `f_7001442e18` | I |
| `0x70014690cc` | state machine step: sets `+0x9c` to 6 and calls six helpers | I |
| `0x7001469548` | true when byte `+0x3` of the resolved row is zero | I |
| `0x7001469620` | dispatcher: masked kind `0xfffc` against `0x520` plus four predicates | I |
| `0x70014697cc` | state predicate: true when the id equals 4 | I |
| `0x7001469824` | state predicate: true when the id equals 5 | I |
| `0x7001469878` | state predicate: true when the id equals 0 | I |
| `0x70014698cc` | state predicate: true when the id equals `0x4a` | I |
| `0x7001469920` | state predicate: true when the id equals `0x6d` | I |
| `0x7001469974` | two-part test: state id `0x6d` with an extra condition | I |
| `0x70014699e0` | state predicate: true when the id equals 2 | I |
| `0x7001469a34` | calls `f_7001442f44` then stores argument 3 at `+0xbc` | I |
| `0x7001469a5c` | loads float from the `+0x9e8` row and flips its sign | I |
| `0x7001469ab4` | scales floats at `+0xc0` and `+0xc4` by the `x1` flag | I |
| `0x7001469adc` | state predicate: true when the id equals 0xb | I |
| `0x7001469b30` | state predicate: true when the id equals 1 | I |
| `0x7001469b90` | state predicate: true when the id equals 8 | I |
| `0x7001469be4` | state predicate: true when the id equals 8 | I |
| `0x7001469c3c` | state predicate: true when the id equals `0x1a` | I |
| `0x7001469c90` | state predicate: true when the id equals `0x33` | I |
| `0x7001469ce4` | state predicate: true when the id equals `0x6c` | I |
| `0x7001469d50` | multi-condition state test returning 1 on match | I |
| `0x7001469ddc` | state predicate: true when the id equals 0xe | I |
| `0x7001469e30` | state predicate: true when the id equals 0xe | I |
| `0x7001469e84` | state predicate with extra condition, id 0xe | I |
| `0x7001469f30` | true when byte `+0xf` of the row equals `0x46` | I |
| `0x7001469fb8` | state predicate with extra condition, id 2 | I |
| `0x700146a034` | compares table byte at row+1 with the state value | I |
| `0x700146a140` | state predicate: true when the id equals `0x52` | I |
| `0x700146a194` | state predicate: true when the id equals `0x4d` | I |
| `0x700146a1f4` | true when the state id differs from 5 | I |
| `0x700146a268` | true when byte `+0x3` of the `+0x9e8` row is 0xd | I |
| `0x700146a2b8` | state predicate: true when the id equals 0xd | I |
| `0x700146a30c` | state predicate: true when the id equals `0x6d` | I |
| `0x700146a360` | state predicate: true when the id equals 0 | I |
| `0x700146a3b4` | true when byte `+0x3` of the `+0x9e8` row is `0x6d` | I |
| `0x700146a404` | two-part test ending with byte `+0xb` equal to 7 | I |
| `0x700146a48c` | true when the `+0x9e8` row value equals 7 | I |
| `0x700146a4f4` | state predicate: true when the id equals `0x33` | I |
| `0x700146a554` | state predicate: true when the id equals `0x33` | I |
| `0x700146a5b4` | true when the `+0x9e8` row value is below 2 | I |
| `0x700146a610` | true when the state id is below 2 | I |
| `0x700146a668` | state predicate: true when the id equals 2 | I |
| `0x700146a6bc` | state predicate: true when the id equals 7 | I |
| `0x700146a710` | state predicate: true when the id equals 2 | I |
| `0x700146a764` | compares table byte at row+1 with the state value | I |
| `0x700146a7f8` | state predicate: true when the id equals `0x5e` | I |
| `0x700146a85c` | state predicate: true when the id equals 2 | I |
| `0x700146a8b0` | state predicate: true when the id equals 5 | I |
| `0x700146a904` | adds kind word and flag byte, compares to `0x14c2` | I |
| `0x700146a940` | state predicate: true when the id equals 5 | I |
| `0x700146a994` | state predicate with extra check, returns 1 on match | I |
| `0x700146a9f8` | state predicate: true when the id equals 3 | I |
| `0x700146aa58` | state predicate: true when the id equals 0xe | I |
| `0x700146aac4` | state predicate: true when the id equals `0x1d` | I |
| `0x700146ab24` | true when the `+0x9e8` row value equals 2 | I |
| `0x700146ab6c` | state predicate: true when the id equals 3 | I |
| `0x700146abcc` | state predicate: true when the id equals `0x1e` | I |
| `0x700146ac30` | state predicate: true when the id equals 3 | I |
| `0x700146ac90` | state predicate: true when the id equals 3 | I |
| `0x700146acf0` | tests bit `x1` of mask `0x23` for `x1` up to 5 | I |
| `0x700146adc8` | state predicate: true when the id equals 3 | I |
| `0x700146ae1c` | state predicate: true when the id equals 0 | I |
| `0x700146ae7c` | true when id is `0x4a` and a second field is below 2 | I |
| `0x700146af04` | true when the `+0x9e8` row value equals 3 | I |
| `0x700146af4c` | state predicate: true when the id equals 3 | I |
| `0x700146afa0` | state predicate: true when the id equals 2 | I |
| `0x700146aff4` | state predicate: true when the id equals 2 | I |
| `0x700146b048` | state predicate: true when the id equals `0x23` | I |
| `0x700146b0a8` | state predicate: true when the id equals `0x39` | I |
| `0x700146b0fc` | state predicate: true when the id equals 4 | I |
| `0x700146b150` | state predicate: true when the id equals 2 | I |
| `0x700146b1a4` | state predicate: true when the id equals 3 | I |
| `0x700146b1f8` | state predicate: true when the id equals 3 | I |
| `0x700146b258` | state predicate: true when the id equals `0x1b` | I |
| `0x700146b2ac` | state predicate: true when the id equals 2 | I |
| `0x700146b300` | true when the state id exceeds 1 | I |
| `0x700146b360` | state predicate: true when the id equals 5 | I |
| `0x700146b3b4` | state predicate: true when the id equals 1 | I |
| `0x700146b414` | state predicate: true when the id equals `0x30` | I |
| `0x700146b480` | state predicate: true when the id equals `0x31` | I |
| `0x700146b4ec` | state predicate: true when the id equals `0x30` | I |
| `0x700146b558` | state predicate: true when the id equals `0x31` | I |
| `0x700146b5c4` | state predicate: true when the id equals 4 | I |
| `0x700146b618` | state predicate: true when the id equals 4 | I |
| `0x700146b66c` | state predicate: true when the id equals `0x1e` | I |
| `0x700146b6cc` | true when the `+0x9e8` row value equals `0x4f` | I |
| `0x700146b728` | state predicate: true when the id equals 6 | I |
| `0x700146b77c` | state predicate: true when the id equals 6 | I |
| `0x700146b7d0` | true when the kind word is `0xc36` or `0xc4d` | I |
| `0x700146b7f8` | state predicate: true when the id equals 1 | I |
| `0x700146b84c` | state predicate: true when the id equals `0x28` | I |
| `0x700146b8ac` | state predicate with extra condition, id 2 | I |
| `0x700146b920` | state predicate: true when the id equals 5 | I |
| `0x700146b974` | state predicate: true when the id equals 6 | I |
| `0x700146b9e0` | state predicate: true when the id equals 2 | I |
| `0x700146ba34` | state predicate: true when the id equals 0xb | I |
| `0x700146ba88` | true when the state id equals 0xb | I |
| `0x700146bae0` | state predicate with extra condition, id `0x58` | I |
| `0x700146bbac` | state predicate: true when the id equals `0x58` | I |
| `0x700146bc1c` | state predicate: true when the id equals `0x58` | I |
| `0x700146bc8c` | true when the `+0x9e8` row value is below 3 | I |
| `0x700146bcd8` | true when the `+0x9e8` row value is below 3 | I |
| `0x700146bd24` | state predicate: true when the id equals `0x58` | I |
| `0x700146bd90` | true when the `+0x9e8` row value equals 2 | I |
| `0x700146bde8` | true when byte `+0xb` of the row equals 6 | I |
| `0x700146be50` | state predicate: true when the id equals 6 | I |
| `0x700146bea4` | state predicate: true when the id equals 0xc | I |
| `0x700146bf10` | true when the state id differs from `0x4d` | I |
| `0x700146bf70` | state predicate: true when the id equals 6 | I |
| `0x700146bfdc` | state predicate: true when the id equals `0x13` | I |
| `0x700146c048` | true when the state id differs from `0x20` | I |
| `0x700146c0b4` | state predicate: true when the id equals 4 | I |
| `0x700146c118` | tests masked kind word `0xfffc` equals `0x520` | I |
| `0x700146c13c` | state predicate with extra condition, id `0x23` | I |
| `0x700146c1c4` | kind range `0xf69` to `0xf73` then state 2 | I |
| `0x700146c264` | state predicate: true when the id equals `0x37` | I |
| `0x700146c2c4` | state predicate: true when the id equals `0x37` | I |
| `0x700146c324` | true when byte `+0xb` of the row differs from 5 | I |
| `0x700146c390` | state predicate: true when the id equals `0x31` | I |
| `0x700146c3fc` | returns bit 0 of the flag byte at `+0x25` | I |
| `0x700146c468` | state predicate with extra condition, id `0x26` | I |
| `0x700146c508` | state predicate: true when the id equals `0x15` | I |
| `0x700146c568` | state predicate: true when the id equals `0x25` | I |
| `0x700146c5c8` | state predicate: true when the id equals `0x26` | I |
| `0x700146c628` | true when the `+0x9e8` row value equals `0x26` | I |
| `0x700146c684` | true when the `+0x9e8` row value equals `0x26` | I |
| `0x700146c6dc` | state predicate: true when the id equals 5 | I |
| `0x700146c730` | true when the `+0x9e8` row value equals `0x13` | I |
| `0x700146c788` | state predicate: true when the id equals 0 | I |
| `0x700146c7e8` | true when the `+0x9e8` row value equals 0 | I |
| `0x700146c844` | true when the `+0x9e8` row value equals 4 | I |
| `0x700146c8a0` | state predicate: true when the id equals 0 | I |
| `0x700146c90c` | state predicate: true when the id equals 0xc | I |
| `0x700146c960` | state predicate: true when the id equals `0x4f` | I |
| `0x700146c9b4` | state predicate: true when the id equals `0x41` | I |
| `0x700146ca08` | true when byte `+0x3` of the row equals `0x7e` | I |
| `0x700146ca70` | state predicate: true when the id equals `0x7d` | I |
| `0x700146cac4` | true when the `+0x9e8` row value equals `0x5c` | I |
| `0x700146cb0c` | true when the `+0x9e8` row value equals `0x5d` | I |
| `0x700146cb54` | true when the `+0x9e8` row value equals `0x5e` | I |
| `0x700146cb9c` | true when the state id is below 3 | I |
| `0x700146cbf4` | true when the `+0x9e8` row value equals `0x5f` | I |
| `0x700146cc3c` | true when the `+0x9e8` row value equals `0x60` | I |
| `0x700146cc84` | true when the `+0x9e8` row value equals `0x61` | I |
| `0x700146cccc` | state predicate: true when the id equals 7 | I |
| `0x700146cd20` | state predicate with extra condition, id `0x2a` | I |
| `0x700146cdc8` | state predicate: true when the id equals `0x2a` | I |
| `0x700146ce1c` | state predicate: true when the id equals `0x40` | I |
| `0x700146ce70` | state predicate: true when the id equals `0x40` | I |
| `0x700146cec4` | state predicate: true when the id equals 2 | I |
| `0x700146cf18` | state predicate: true when the id equals `0x1e` | I |
| `0x700146cf6c` | state predicate: true when the id equals 0xb | I |
| `0x700146cfc0` | state predicate: true when the id equals `0x17` | I |
| `0x700146d020` | state predicate: true when the id equals 2 | I |
| `0x700146d074` | state predicate: true when the id equals 2 | I |
| `0x700146d0c8` | state predicate: true when the id equals 3 | I |
| `0x700146d11c` | state predicate: true when the id equals 7 | I |
| `0x700146d170` | state predicate: true when the id equals 1 | I |
| `0x700146d1d0` | true when the `+0x9e8` row value equals `0x34` | I |
| `0x700146d218` | true when the `+0x9e8` row value equals `0x34` | I |
| `0x700146d260` | state predicate: true when the id equals `0x2f` | I |
| `0x700146d2b4` | searches the 6-wide table with wmemchr, compares result to `0x18` | C |
| `0x700146d30c` | state predicate with extra condition, id 0xb | I |
| `0x700146d378` | true when the `+0x9e8` row value equals `0x20` | I |
| `0x700146d3c4` | state predicate: true when the id equals 0xb | I |
| `0x700146d418` | tests id at *(`x0`)`+0xc` against 3 behind flag guard | I |
| `0x700146d478` | tests id at *(`x0`)`+0xc` against `0x52` | I |
| `0x700146d4d4` | tests id at *(`x0`)`+0xc` against `0x2a` | I |
| `0x700146d51c` | tests id at *(`x0`)`+0xc` against 3 | I |
| `0x700146d564` | tests id at *(`x0`)`+0xc` against 4 | I |
| `0x700146d5ac` | tests id at *(`x0`)`+0xc` against 5 | I |
| `0x700146d5f4` | tests id at *(`x0`)`+0xc` is below 3 | I |
| `0x700146d640` | tests id at *(`x0`)`+0xc` against 8 | I |
| `0x700146d688` | tests id at *(`x0`)`+0xc` against 9 | I |
| `0x700146d6d0` | tests id at *(`x0`)`+0xc` against `0x1f` | I |
| `0x700146d718` | tests id at *(`x0`)`+0xc` against 8 | I |
| `0x700146d770` | tests id at *(`x0`)`+0xc` against `0x71` | I |
| `0x700146d7c4` | tests id at *(`x0`)`+0xc` against `0x4a` | I |
| `0x700146d80c` | tests id at *(`x0`)`+0xc` against 2 | I |
| `0x700146d854` | tests id at *(`x0`)`+0xc` against `0x53` | I |
| `0x700146d8a8` | tests id at *(`x0`)`+0xc` against 6 | I |
| `0x700146d8f0` | tests id at *(`x0`)`+0xc` against 3 | I |
| `0x700146d938` | tests id at *(`x0`)`+0xc` against 4 | I |
| `0x700146d980` | tests id at *(`x0`)`+0xc` against 5 | I |
| `0x700146d9c8` | tests id at *(`x0`)`+0xc` against 3, longer table walk | I |
| `0x700146da34` | tests id at *(`x0`)`+0xc` against `0x59` | I |
| `0x700146da94` | tests id at *(`x0`)`+0xc` against 2 | I |
| `0x700146dae8` | combines track predicates `f_700146de48` and `f_700146dea0` | I |
| `0x700146dd3c` | tests u16 at +0 against `0x45a` range or `0x130` | I |
| `0x700146dd7c` | tests resolved record byte `+0xb` against 5 | I |
| `0x700146dde8` | requires `LD32[x0+0xbc]`==4 then tests id 2 | I |
| `0x700146de48` | tests id at *(`x0`)`+0xc` is below 2 | I |
| `0x700146dea0` | tests id at *(`x0`)`+0xc` against `0x45` | I |
| `0x700146def8` | tests resolved record byte `+0x9` against 0xb | I |
| `0x700146df60` | tests resolved record byte `+0x9` against 0xb | I |
| `0x700146dfc8` | returns true when id at *(`x0`)`+0xc` differs from `0x23` | I |
| `0x700146e0d4` | returns true when id at *(`x0`)`+0xc` differs from `0x23` | I |
| `0x700146e134` | tests resolved record byte `+0xb` against 9 | I |
| `0x700146e1a0` | tests id at *(`x0`)`+0xc` against 4 | I |
| `0x700146e1f4` | tests id at *(`x0`)`+0xc` against `0x3f` | I |
| `0x700146e274` | tests id at *(`x0`)`+0xc` against `0x26` | I |
| `0x700146e2f4` | tests id at *(`x0`)`+0xc` against `0x51` | I |
| `0x700146e33c` | tests id at *(`x0`)`+0xc` against 2 | I |
| `0x700146e390` | tests id at *(`x0`)`+0xc` against `0x10` | I |
| `0x700146e3e4` | tests id at *(`x0`)`+0xc` against 2 | I |
| `0x700146e438` | tests id at *(`x0`)`+0xc` against 2 | I |
| `0x700146e48c` | tests u16 +0 equals `0x256` then byte +3 equals `0x10` | I |
| `0x700146e4e4` | tests id at *(`x0`)`+0xc` against `0x10` | I |
| `0x700146e538` | tests id at *(`x0`)`+0xc` is below 2 | I |
| `0x700146e590` | tests (u16 +0 >> 2) against `0x458` range then 2 | I |
| `0x700146e62c` | tests u16 at +0 against `0x49a` | I |
| `0x700146e64c` | tests u16 at +0 against `0x5ba` | I |
| `0x700146e66c` | tests id at *(`x0`)`+0xc` against `0x63` | I |
| `0x700146e6b4` | tests id at *(`x0`)`+0xc` against `0x62` | I |
| `0x700146e708` | tests id at *(`x0`)`+0xc` against `0xb1` | I |
| `0x700146e75c` | tests id at *(`x0`)`+0xc` against 0xf | I |
| `0x700146e7b0` | tests u16 at +0 against `0x6c7` | I |
| `0x700146e7d0` | walks bytes at stride two and compares entry byte +1 | I |
| `0x700146e868` | tests resolved record byte `+0xb` against 5 | I |
| `0x700146e8c8` | tests id at *(`x0`)`+0xc` against 5 | I |
| `0x700146e940` | tests id at *(`x0`)`+0xc` against 5 | I |
| `0x700146e9bc` | tests resolved record byte `+0xb` against 5 | I |
| `0x700146ea30` | scans entries for byte `+0xb` equal 5, returns bool | I |
| `0x700146eb88` | tests id at *(`x0`)`+0xc` against `0x36` | I |
| `0x700146ec04` | tests id at *(`x0`)`+0xc` against 6 | I |
| `0x700146ec64` | tests u16 at +0 against `0x581` range or `0x354` | I |
| `0x700146ec98` | returns 1 if `f_700146ecd0` else tail-calls `f_700146c1c4` | I |
| `0x700146ecd0` | checks id `0xadd` then tests a bit of `LD32[x0+0x10]` | I |
| `0x700146ed8c` | tests u16 at +0 against `0xd0f`..`0xd11` range | I |
| `0x700146edd0` | resolves track via `+0x9e8` and returns 1 on match | I |
| `0x700146ee48` | tests track value against 4 and returns bool | I |
| `0x700146eec0` | tests id at *(`x0`)`+0xc` against 5 | I |
| `0x700146ef20` | tests u16+flag against 4 or `0x8e9` | I |
| `0x700146ef64` | tests id at *(`x0`)`+0xc` against 2 | I |
| `0x700146efb8` | tests id at *(`x0`)`+0xc` against 6 | I |
| `0x700146f018` | tests id at *(`x0`)`+0xc` against 2 | I |
| `0x700146f070` | tests id at *(`x0`)`+0xc` against 5, longer path | I |
| `0x700146f0f8` | tests id at *(`x0`)`+0xc` against 5 | I |
| `0x700146f14c` | tests id at *(`x0`)`+0xc` against 6 | I |
| `0x700146f1ac` | tests u16 at +0 against `0x14ab` | I |
| `0x700146f1d0` | tests id at *(`x0`)`+0xc` against `0x5d` | I |
| `0x700146f230` | tests u16 at +0 against `0x3118`, carry result | I |
| `0x700146f260` | resolves track and returns 1 when value equals | I |
| `0x700146f2dc` | tests u16 at +0 against `0x3634` | I |
| `0x700146f300` | tests u16 at +0 against `0xdfc` | I |
| `0x700146f320` | tests u16 at +0 against `0x158a` or `0x180c` | I |
| `0x700146f34c` | combines `f_700146f450` and `f_700146f4bc` results | I |
| `0x700146f450` | tests id at *(`x0`)`+0xc` against `0x21` | I |
| `0x700146f4bc` | tests id at *(`x0`)`+0xc` against `0x21` | I |
| `0x700146f528` | builds an animation record: new `0x30`, `f_7001449618`, `f_7001443ec4` | I |
| `0x700146f910` | destructor: sets vptr from `+0x320` table and frees members | I |
| `0x700146fb90` | deleting destructor: calls `f_700146f910` then frees object | I |
| `0x700146fd3c` | tests pointer at `+0xc50` for null | I |
| `0x700146fd54` | forwards args through `+0x318` into `f_700146fd90` | I |
| `0x700146fd90` | central animation play: unpacks args, stores mode, calls `f_70014756c0` | I |
| `0x700146ff90` | indexes table at `+0xc50` and tail-calls `f_700146fd90` | I |
| `0x700146ffa0` | computes container entry count from vector at `+0x18` with `0x5c29` magic | I |
| `0x7001470050` | allocates storage and appends animation entries via `f_7001475970` | I |
| `0x7001470390` | grows the entry vector then tail-calls `f_700146fd90` | I |
| `0x70014706d4` | computes yaw with atan2f then plays clip from `+0x98` | I |
| `0x70014707b0` | computes yaw with atan2f then plays clip from `+0x70` | I |
| `0x700147088c` | computes yaw with atan2f and starts a clip via `f_700146fd90` | I |
| `0x7001470a04` | computes yaw with atan2f and starts a clip via `f_700146fd90` | I |
| `0x7001470b20` | computes yaw with atan2f then plays clip from `+0x98` | I |
| `0x7001470c20` | computes yaw with atan2f then starts clip via `f_700146fd90` | I |
| `0x7001470d10` | builds an entry from two angles, appends via `f_7001470390` | I |
| `0x7001470fe0` | looks up slot at `+0xc50` then builds entry via `f_7001470390` | I |
| `0x70014710e0` | large blend setup: transforms, easing, and entry creation | I |
| `0x70014714e8` | loads slot `+0xa0` and plays it with mode 7 | I |
| `0x7001471530` | looks up a record by type `0xdfc` and returns it | I |
| `0x7001471600` | computes angle then appends an entry via `f_7001443144` | I |
| `0x70014717e0` | builds entry via `f_7001443144` then plays it through `f_700146fd90` | I |
| `0x70014719e8` | computes angle then plays clip loaded from `+0x80` | I |
| `0x7001471ac0` | maps two flags to mode ids 2/`0x23` and 4/0xb, then plays | I |
| `0x7001471b30` | scans tracks at `+0x318` and calls `f_70018c1360` | I |
| `0x7001471e10` | dispatches on code `0x10` or 0xe then searches tracks | I |
| `0x7001471f70` | large blend search calling `f_70018c1360` and `f_700146d2b4` | I |
| `0x7001472268` | computes angle with `f_70013f1200` and plays clip `0xfdb` | I |
| `0x7001472358` | computes angle with `f_70013f1200` then plays via `f_700146fd90` | I |
| `0x70014724f8` | picks frame `0x78` with angle then plays animation | I |
| `0x7001472710` | queries `f_7001475aa0` after flag tests, returns entry | I |
| `0x7001472820` | selects mode `0x19` or 0xc from flags and plays from `+0x68` | I |
| `0x7001472890` | maps flags to mode id 0, 0xd or `0x13` and plays | I |
| `0x70014728fc` | plays animation `0x1c` with mode 2 or 4 | I |
| `0x7001472934` | plays animation `0x31` with fixed mode args | I |
| `0x7001472960` | chooses animation id from flags then tail-calls `f_700146fd90` | I |
| `0x70014729fc` | maps two flags to animation ids `0x18`/`0x1f` and modes | I |
| `0x7001472a80` | plays animation `0x23` using clip slot `+0x58` | I |
| `0x7001472ad0` | computes angle with atan2f then plays via `f_700146fd90` | I |
| `0x7001472cd4` | plays animation 2 with mode 2 or 4 | I |
| `0x7001472d0c` | maps flags to animation ids 2/3 and `0x13`/0 | I |
| `0x7001472d8c` | selects animation id `0x67`, `0x68` or `0x69` from flags | I |
| `0x7001472df4` | selects id from flags, loads base `+0x68`, plays | I |
| `0x7001472e40` | scans the `+0x318` track container and calls `f_70018c1870` | I |
| `0x7001472ff8` | plays animation `0x7d` or `0x7e` with fixed modes | I |
| `0x7001473030` | picks `0x7d` or `0x7e` using clip base `+0x98` | I |
| `0x7001473070` | plays animation `0x4a` using clip base `+0x98` | I |
| `0x70014731ec` | plays animation 2 with the caller argument and mode 6 | I |
| `0x7001473218` | plays animation 7 with argument `0x26` | I |
| `0x7001473244` | selects animation id `0x67`, `0x68` or `0x69` from flags | I |
| `0x70014732a8` | computes angle from two vectors then plays animation | I |
| `0x70014733b4` | transforms a point, computes angle, then plays animation | I |
| `0x70014734dc` | computes angle from two vectors then plays animation | I |
| `0x70014735b8` | plays animation `0x1b` with two caller arguments | I |
| `0x70014735e4` | maps a flag to `0x13` or 6 and plays animation 5 | I |
| `0x700147362c` | plays animation `0x29` using clip slot `+0x78` | I |
| `0x7001473674` | chooses 3 or 4 and looks up the `+0xc50` table | I |
| `0x7001473750` | builds an entry when the track flag is set via `f_7001470390` | I |
| `0x70014738a0` | searches the list at `+0xd00` for a match, returns bool | I |
| `0x7001473910` | searches the `+0xd00` list and calls `f_7001443d24` on match | I |
| `0x70014739b0` | searches the `+0xd00` list and calls `f_7001443d24` on match | I |
| `0x7001473a50` | searches the `+0xd00` list and calls `f_7001443d24` on match | I |
| `0x7001473af0` | searches the `+0xd00` list and calls `f_7001443d24` on match | I |
| `0x7001473b90` | searches the `+0xd00` list and calls `f_7001443d24` on match | I |
| `0x7001473c30` | searches the `+0xd00` list and calls `f_7001443d24` on match | I |
| `0x7001473cd0` | transforms a point then computes angle with `f_70013f1200` | I |
| `0x7001473e50` | iterates the `+0x318` track container with `0x5c29` stride | H |
| `0x7001474b90` | maps the code at +0 to a byte from a `0x2bc`..`0x2e1` table | I |
| `0x7001474cc0` | counts entries in the vector at `+0x30` using `0x5c29` division | I |
| `0x7001474d80` | searches the vector at `+0x60` stepping `0xc8` bytes | I |
| `0x7001474e60` | builds an entry with `f_7001443d68` and frees the old one | I |
| `0x7001474fcc` | destructor: sets vptr from `+0x340`, frees buffer at `+0x18` | I |
| `0x70014751a0` | copies or erases elements of the `+0x18` container with memcpy | I |
| `0x7001475404` | destructor: sets vptr from `+0x340`, frees buffer at `+0x18` | I |
| `0x7001475460` | grows and copies a vector, then calls `f_70014756a0` | I |
| `0x70014756c0` | evaluates track validity via `f_70014757e0` and `f_70000a7360` | I |
| `0x70014757e0` | compares a track handle against the `+0x9e8` global table | I |
| `0x7001475970` | allocates vector storage and calls `f_7001475aa0` per entry | I |
| `0x7001475aa0` | resolves a track and computes its weight via `f_70013f1200` | I |
| `0x7001475c10` | initialises the FMV player via `f_7001475c40` and returns 1 | C |
| `0x7001476d00` | shuts down the movie player, clears field `+0xa0` | I |
| `0x7001476da4` | frees the buffer at `+0x8` and zeroes the 16-byte header | I |
| `0x7001476ddc` | constructs a node: new, stores `+0x40`, clears `+0x58` | I |
| `0x7001476e58` | returns the cached object at `+0xfe8` else builds `f_7001476f50` | I |
| `0x7001476f04` | gets or creates the object at `+0x40` then calls `f_700147b600` | I |
| `0x7001476f50` | builds a named object: new `0x38` bytes, name matched by strcasecmp | I |
| `0x7001477190` | walks the `+0xd10` list comparing names with strcasecmp | I |
| `0x7001477380` | searches the list at `+0xd10` by name with strcasecmp | I |
| `0x7001477400` | constructs a child object and inserts it via `f_7001479e60` | I |
| `0x70014775e0` | copies text with new[] and free, count from `+0x28` | I |
| `0x7001477910` | searches the array at `+0xd18` by name with strcasecmp | I |
| `0x7001477994` | pushes a pointer onto the stack at `+0x378` | I |
| `0x70014779c4` | pops the stack: decrements count at `+0x378`, returns top | I |
| `0x7001477dc0` | reads a boolean option via `f_700147a584` and stores it | I |
| `0x7001477e20` | parses an integer option with atol and strtoul, stores byte | I |
| `0x7001477eb0` | parses an integer option with atol and strtoul, stores byte | I |
| `0x7001477f40` | parses an integer option with atol and strtoul, stores byte | I |
| `0x7001477fd0` | parses an integer option with atol and strtoul, stores byte | I |
| `0x7001478060` | parses an integer option with atol and strtoul, stores byte | I |
| `0x70014780f0` | parses an integer option with atol and strtoul, stores byte | I |
| `0x7001478180` | parses an integer option with atol and strtoul, stores byte | I |
| `0x7001478210` | reads a float option with atof, defaulting to 0.0 | I |
| `0x7001478280` | reads a float option with atof and stores it | I |
| `0x70014782e0` | reads a string or pointer option via `f_700147a584` | I |
| `0x7001478340` | sets capacity `0x20` and allocates a `0x100`-byte buffer with new[] | I |
| `0x70014783d8` | initialises object: vptr from `+0x3a8`, clears field `+0x8` | I |
| `0x700147840c` | virtual call then releases the member fetched by `f_70014784c0` | I |
| `0x70014784c0` | returns the member pointer behind a handle, or null | I |
| `0x7001478584` | destructor: sets vptr from `+0x3a8`, notifies the event sink | C |
| `0x70014785e8` | deleting destructor: calls `f_7001478584` then frees | I |
| `0x7001478610` | creates a child object with new and links it via `f_7001479e60` | I |
| `0x70014786f8` | virtual lookup then resolves the member via `f_70014784c0` | I |
| `0x7001478780` | dispatches on event code 2 or 3 to the event sink | C |
| `0x700147891c` | virtual lookup, creates an object via `f_7001476f50`, then tears down | I |
| `0x7001478a40` | constructs an object with vptr from `+0x3b8` and a name node | I |
| `0x7001478dec` | scalar deleting destructor: calls `f_7001478af0` then frees the object | I |
| `0x7001479630` | scans name table at `+0x38` comparing entries with strcasecmp | I |
| `0x70014796c0` | nested search of string tables at `+0x38` using strcasecmp | I |
| `0x7001479dec` | allocates two buffers, one `0x8000` bytes, stores at `+0x0`/`+0x8` | I |
| `0x7001479e20` | frees buffers at `+0x0` and `+0x8` of the object | I |
| `0x7001479e60` | resolves node by name with strcmp and strcpy, recursing on children | I |
| `0x700147a154` | lazily creates a singleton with new, stores it at `+0xfe8` | I |
| `0x700147a1a4` | constructor: installs vtable at `+0x0`, zeroes `+0x18`, calls `f_7001479dec` | I |
| `0x700147a1dc` | destructor: reinstalls vtable, destroys members, tail-calls `f_7001478584` | I |
| `0x700147a210` | scalar deleting destructor: calls `f_700147a1dc`, then frees the object | I |
| `0x700147a268` | allocates `0x38`-byte node, constructs it, registers it by name | I |
| `0x700147a2f4` | creates `0x38`-byte object and registers it under a name | I |
| `0x700147a370` | allocates `0x38`-byte object, registers with name from `f_700147a000` | I |
| `0x700147a3e0` | stores `x1` at `+0x0` then tail-calls `f_7001477260` as insertion point | I |
| `0x700147a3f8` | builds subobject through `f_700147a5a8` with flags `0x100` and `0x80` | I |
| `0x700147a554` | scalar deleting destructor: calls `f_700147a65c`, then frees the object | I |
| `0x700147a584` | resolves string pointer at `+0x18` using flag bits at `+0x11` | I |
| `0x700147a5a8` | allocates and constructs a named object, passing flags `x2`/`x3`/`x5` | I |
| `0x700147a660` | scalar deleting destructor: calls `f_700147a65c`, then frees the object | I |
| `0x700147aac0` | builds subobject with flags `0x300`/0x4, tail-calls `f_700147bf10` | I |
| `0x700147ad14` | builds subobject with flags `0xa00`/0x4, tail-calls `f_700147bf10` | I |
| `0x700147ad9c` | scalar deleting destructor: calls `f_700147a65c`, then frees the object | I |
| `0x700147adcc` | scalar deleting destructor: calls `f_700147a65c`, then frees the object | I |
| `0x700147ae00` | allocates `0x28`-byte object, calls `f_700147ad14`, stores it at `+0x0` | I |
| `0x700147ae50` | allocates `0x30`-byte object and calls `f_700147ae7c` on it | I |
| `0x700147ae7c` | constructor: installs vtable, writes byte 1 at `+0x18`, zeroes `+0x20` | I |
| `0x700147aec0` | destructor: frees element buffer at `+0x20`, reinstalls vtable, frees | I |
| `0x700147afe0` | searches pointer array at `+0x28`, count at `+0x20`, for `x1` | I |
| `0x700147b0a4` | scalar deleting destructor: calls `f_700147aec0`, then frees the object | I |
| `0x700147b2e8` | forwards `+0x28` field and offset `0xa66` into `f_700147a3e0` | I |
| `0x700147b3c0` | constructor: stores kind at `+0x0`, pointer/size at `+0x8`, probes map `0x398` | I |
| `0x700147b530` | sorts 8-byte-element array at `+0x8` using qsort | I |
| `0x700147b600` | loops over count at `+0x0`, clearing each entry pointer at `+0x8` | I |
| `0x700147b684` | compares two 8-byte keys and returns -1, 0 or 1 | I |
| `0x700147b6a0` | constructor: calls `f_700147bdd0`, installs vtable, zeroes `+0x10` | I |
| `0x700147b798` | scalar deleting destructor: calls `f_700147b6d4`, then frees the object | I |
| `0x700147b7bc` | guarded static init dispatching vtable slot `+0x18`, stores `x21` at `+0x8` | I |
| `0x700147b930` | guarded update of globals at `0xc80`/`0xc88` when `+0x10` is set | I |
| `0x700147b9e0` | switches on `x2` equal to 8 or 4, updates guarded `0xc80` state | I |
| `0x700147bb68` | guarded walk of list at `0xc80`, reading field `+0x10` | I |
| `0x700147bc20` | guarded static access dispatching with flag 1 and `x2` | I |
| `0x700147bcf8` | guarded static access dispatching with flag 1 and `x2` | I |
| `0x700147bdd0` | constructor: installs vtable at `+0x0` and zeroes `+0x8` | I |
| `0x700147bf10` | saves `x2`-`x7` and vector registers as varargs on the stack | I |
| `0x700147bf40` | sets `FileInterface` working directory using strcpy and `f_700147d48c` | C |
| `0x700147c0a0` | builds object from root at `+0x360` via `f_700147a370` and `f_700147c2e0` | I |
| `0x700147c1f0` | opens named stream: copies with strcpy into `0x23`-byte field, calls `f_700147c0a0` | I |
| `0x700147c27c` | checks pointer at `+0x10` then calls `f_700147a370` | I |
| `0x700147c4e8` | resolves value at `+0x0` honouring flag bits at `+0x11` | I |
| `0x700147ca64` | resolves `+0x0` then calls `f_700147d850` and `f_7001477400`(1) | I |
| `0x700147cadc` | reads value with `f_700147a584`, writes it via `f_700147d6a0` | I |
| `0x700147cb74` | copies string into a new[] buffer and stores it via `f_700147d6a0` | I |
| `0x700147cc1c` | parses value with atof and stores float at `+0x4` | I |
| `0x700147cc94` | parses value with atof and stores float at `+0x8` | I |
| `0x700147cd20` | parses value with atof and stores float at `+0xc` | I |
| `0x700147cdc0` | parses value with atof and stores float at `+0x20` | I |
| `0x700147cec4` | parses value with atof and stores float at `+0x2c` | I |
| `0x700147d004` | parses value with atof and stores float at `+0x3c` | I |
| `0x700147d194` | assigns a delegate: `f_700147e8e4` then tail-calls `f_700147b0d0` | I |
| `0x700147d2a0` | compares count at `+0x0` then rebuilds array with new[] and free | I |
| `0x700147d48c` | constructor: sets capacity `0x4000` at `+0x8`, path at `+0x150`, vtable | I |
| `0x700147d4d4` | destructor: frees buffer at `+0x28`, zeroes `+0x30`, reinstalls vtable | I |
| `0x700147d54c` | releases object at `+0x30` through virtual call, reads flag `+0x15c` | I |
| `0x700147d5a0` | scalar deleting destructor: calls `f_700147d4d4`, then frees the object | I |
| `0x700147d5c4` | sets flag `+0x15c`=1 and allocates `0x18`-byte helper object | I |
| `0x700147d644` | closes stream: clears `+0x15c`, stores size, frees buffer at `+0x28` | I |
| `0x700147d6a0` | allocates array, resets byte `+0x38` and sets stride `+0x104`=`0x30` | I |
| `0x700147d7a8` | reads block: compares position `+0xc`, uses buffer at `+0x30` | I |
| `0x700147e4d0` | compares string at `+0x38` using strlen and strcmp | I |
| `0x700147e5e0` | reads next block into a new[] buffer, tracking offset `+0xc` | I |
| `0x700147e750` | reads block into new[] buffer, advancing pointer by `0x48` | I |
| `0x700147e8e4` | allocates `0x18`-byte node and copies two pointers plus zero | I |
| `0x700147e9c0` | scalar deleting destructor: calls `f_700147a65c`, then frees the object | I |
| `0x700147e9f0` | builds subobject with flags `0x801`/4 then tail-calls `f_700147a2e8` | I |
| `0x700147ea34` | destructor: installs vtable, calls `f_700147a2f0`, tail-calls `f_700147a65c` | I |
| `0x700147ea68` | scalar deleting destructor: calls `f_700147ea34`, then frees the object | I |
| `0x700147eae8` | forwards pointer field at `+0x8` to `f_700009d934` | I |
| `0x700147eaf0` | allocates object using graphics memory pools, reads config at `+0xe08` | C |
| `0x700147ed90` | creates pooled object, checks list at `+0x50` and count `+0x64` | I |
| `0x700147f09c` | frees object at `+0x68` when flag `+0xe3` is set, clears it | I |
| `0x700147f0e0` | frees object at `+0x68` under flag `+0xe3`, then clears pointer | I |
| `0x700147f1a0` | gets current thread and caches it at `+0xe20` | C |
| `0x700147f284` | stores handle at `+0x80`, size at `+0x78`, calls `f_7001346e24` | I |
| `0x700147f2cc` | calls `f_700147eeb8` then releases object at `+0x68` | I |
| `0x700147f328` | looks up object by ids at `+0x258`/`+0x25c`, stores at `+0x88` | I |
| `0x700147f36c` | assigns owner at `+0x88`, caches `+0xe58` at `+0x90`, state `+0x60` | I |
| `0x700147f390` | returns 32-bit field `+0x25c` of object at `+0x90` | I |
| `0x700147f3a8` | returns 32-bit field `+0x258` of object at `+0x90` | I |
| `0x700147f3f4` | tests three predicate helpers then builds a result at `+0x20` | I |
| `0x700147f4e4` | forwards object at `+0x68` and offset `+0x20` to `f_70012b6ea0` | I |
| `0x700147f500` | when state `+0x60` and pointers set, calls `f_700147f5a0` | I |
| `0x700147f5a0` | advances state `+0x60` and runs `f_700147f3f4`/`f_700147f694` helpers | I |
| `0x700147f694` | large animation tick calling `f_7001385bcc` and `f_7001346e24` | I |
| `0x700147fbc0` | heavy update reading `+0x80`/`+0x98`, writing state `+0x60` | I |

</details>
<details>
<summary><code>0x7001480000</code> – <code>0x70014bffff</code> · 425 functions</summary>

| Address | Role | Tag |
|---|---|---|
| `0x7001480290` | sets flag `+0xe1` and calls predicates `f_70014803f0`/510/630 | I |
| `0x7001480348` | destructor: installs vtable, frees `+0x68` when `+0xe3` set | I |
| `0x700148039c` | scalar deleting destructor: frees `+0x68` then the object | I |
| `0x70014803f0` | allocates pooled `0x50`-stride node, checks list and count `+0x64` | I |
| `0x7001480510` | allocates pooled `0x50`-stride node, checks list and count `+0x64` | I |
| `0x7001480630` | allocates pooled node and updates list at `+0x50` | I |
| `0x700148088c` | copies 16 bytes from `x1` into global block at `+0x6bc` | I |
| `0x70014808a0` | shutdown: clears byte at `0x4c8`, frees list at `0x4d0`, calls `f_7001765070` | I |
| `0x7001480b94` | releases object at `+0xf8` via virtual call, clears byte `+0x10` | I |
| `0x7001481058` | stores byte `+0xf1`, mirrors it at `+0x0`/`+0x160`, sets mask `+0xc` | I |
| `0x7001481090` | stores handle at `+0x58`, sets flags `+0x60`/`+0x10`, tail `f_70014810ac` | I |
| `0x70014810ac` | builds graphics state from handle `+0x58`, resets `+0x58`/`+0x60` | C |
| `0x70014814a8` | compares global entry at `0x500` then updates scene via `f_7001824b74` | I |
| `0x70014816c8` | allocates `0x54`-byte object kind 3/1/`0x20`, copies block `+0x6d8` | I |
| `0x7001481704` | copies transform fields from `x1` into `+0xb8`..`+0xe8` then `f_70014814a8` | I |
| `0x7001481750` | resets orientation fields `+0xb4`..`+0xec` and re-runs `f_70014810ac` | I |
| `0x7001481798` | copies matrix rows from `x1` into object `+0xb0`..`+0xe0` | I |
| `0x70014817cc` | before-players render gated by byte `+0x160`, uses sinf | I |
| `0x7001481a48` | large render pass issuing draws through g_pGraphicsState and g_pGpuState | C |
| `0x7001482a70` | resets `+0x10`/`+0x34`/`+0x2c0` then tail-calls `f_7001482bc4` | I |
| `0x7001482bc4` | constructs `0x48`-stride array via new[], calls `f_70012ef630`/`f_70013a8920` | I |
| `0x7001482f44` | scalar deleting destructor: calls `f_7001482e30`, then frees the object | I |
| `0x7001482f68` | adjustor thunk destructor: subtracts `0x20`, calls `f_7001482e30`, frees | I |
| `0x7001482f90` | adjustor thunk destructor: subtracts `0x28`, calls `f_7001482e30`, frees | I |
| `0x7001482fb8` | releases pointer at `+0x1a0` and zeroes it after `f_70016ca744` | I |
| `0x7001483040` | builds unnamed object from pools, reads `+0x1c8` and `0xd00` | I |
| `0x70014833dc` | copies `0x1f` chars to `+0x34`, sets mode `+0x30`, allocates `0x4f0` | I |
| `0x70014835dc` | resolves id at `+0x2b4`, caches result at `+0x640` | I |
| `0x700148365c` | resets many state fields: `+0xf0`, `+0xb0`=1, `+0x1b4`, `+0x470` | I |
| `0x70014837a0` | clears `+0x1b4`/`+0x470` then runs `f_7001483888` animation update | I |
| `0x7001483888` | large skeleton update clamping floats via `f_70014849a4` and `f_70013583e4` | I |
| `0x70014848e0` | updates from object at `+0x280` calling `f_70013583e4` and `f_7001385198` | I |
| `0x70014849a4` | selects node at `+0x280`, calls `f_70017651d0` and `f_700138643c` | I |
| `0x7001484aa4` | large pose evaluation calling `f_7001385fc8` and `f_70003ca8a0` | I |
| `0x70014857b4` | sets pointer `+0x170`, clears flag `+0x1a0`, tail `f_70016830f0` | I |
| `0x700148583c` | detaches: clears `+0x170`/`+0x1b4`/`+0x470` and calls `f_70016830f0` | I |
| `0x70014858ac` | virtual update computing matrix via `f_70014861e8` and `f_7001385fc8` | I |
| `0x70014861e8` | computes transform from node `+0x280` then tail-calls `f_70014858ac` | I |
| `0x70014865a4` | virtual dispatch then updates node `+0x280` via `f_7001686ed8` | I |
| `0x700148673c` | computes sin/cos arc transform and calls `f_70018c1360` | I |
| `0x7001486964` | virtual-gated transform update calling `f_7001486b74` and `f_7001386434` | I |
| `0x7001486b74` | copies orientation block `+0x90`..`+0xa0` to `+0x500`, gated by `0xaa0` | I |
| `0x70014871f0` | virtual update: memmove bones, calls `f_7001487884` and `f_7001486b74` | I |
| `0x7001487884` | IK pose solve calling `f_7001488c28` and `f_7001488e30` | I |
| `0x7001487d10` | caches handle at `+0x640` then dispatches virtual slot `+0x88` | I |
| `0x7001487da0` | picks bat colour map flag from `+0x1d8` and forwards it | I |
| `0x7001487e64` | render path: virtual dispatch then `f_700172e834` with render and gpu state | C |
| `0x700148831c` | updates skeleton using node `+0x280` or fallback `x1` | I |
| `0x7001488560` | walks 5- and 9-entry arrays at `+0x20` calling `f_7001386444` | I |
| `0x70014888e8` | virtual-gated update: checks `+0x470` then calls `f_7001385198` | I |
| `0x7001488aa8` | computes 3-float vector from `+0x70`/`+0x80`/`+0x90` by FMA | I |
| `0x7001488b70` | computes 3-float vector from `+0x70`/`+0x80`/`+0x90` by FMA | I |
| `0x7001488c28` | computes acos angle from node `+0x280` into output pointer | C |
| `0x7001488e30` | IK solve with powf falloff calling `f_7001488fe4` and `f_7001486b74` | C |
| `0x7001488fe4` | computes angle via `f_7001488c28` or acosf depending on flag `x4` | C |
| `0x7001489180` | very large IK solve using acosf and `f_70013ec250` | C |
| `0x700148a48c` | tests flags `+0x1a0`/`+0x1ac` then byte `0x4d9` of object `+0x68` | I |
| `0x700148a4bc` | virtual update gated on `+0x494`/`+0x170`, calls `f_7001489180` | I |
| `0x700148a810` | skeleton update gated on `+0x494`/`+0x170`, calls `f_700148a9c0` | C |
| `0x700148a9c0` | IK chain update: calls `f_7001488fe4` and `f_7001488e30` per entry | I |
| `0x700148abb0` | returns 1 when `+0x494` set, else queries `f_700137f0d8` | I |
| `0x700148ac64` | destructor: frees pointer at `+0x10`, reinstalls vtable, zeroes `+0x8` | I |
| `0x700148acac` | scalar deleting destructor: frees `+0x10` then frees the object | I |
| `0x700148b030` | constructor: zeroes many fields, allocates, calls `f_7001491dfc` | I |
| `0x700148b7f8` | initialises `+0x874`..`+0x8d8` block, reads global `+0x760` | I |
| `0x700148b878` | zeroes pointer at global `+0x1d0` | I |
| `0x700148bac0` | loads texture set, calling `f_70012b805c` with a Null default | C |
| `0x700148bc14` | destroys members: frees `+0x20` and `+0x28`, calls `f_7001499fc0` | I |
| `0x700148bd30` | render path reading global `+0xd50` and slot `+0x208`, calls `f_700148c11c` | C |
| `0x700148c11c` | very large render/update routine reading `+0x28` building buffers | I |
| `0x700148de08` | gated by `+0x82c`; builds render buffers via `f_70012bba50`/`f_70012bc4c0` | I |
| `0x700148e62c` | render submit: checks `f_700148e800` then calls `f_70012a215c` | C |
| `0x700148e800` | checks count `+0x70` of object `+0x20` then builds geometry | I |
| `0x700148ec84` | tests flags `+0x4a4` and `+0x4ab`==2 then calls `f_700149a270` | I |
| `0x700148ed00` | stores count at index*`0x34+0x64` and scaled byte at `+0x67` | I |
| `0x700148ed38` | writes byte at index*`0x34+0x67` from a scaled float | I |
| `0x700148ed58` | returns byte at index*`0x34+0x67` divided by `x8` float | I |
| `0x700148ed78` | loads three floats at index*`0x34+0x68`/`+0x6c`/`+0x70` | I |
| `0x700148ed9c` | computes pitch speed floats from `+0x920` into `+0x358`/`+0x90` | I |
| `0x700148eea4` | stat update converting `+0x3a7` and clearing `+0x3a0`/`+0x3a7` | I |
| `0x700148efc0` | initialises widget state via `f_700181a6bc` and `f_70018450e8` | I |
| `0x700148f2f0` | render: places object using sinf/cosf and g_pRenderState | C |
| `0x700148f850` | copies a position into `+0x1cc`..`+0x1f4`, stores `x2` float at `+0x1d0` | I |
| `0x700148f884` | UI update building widget tree, writes flag `+0x86c` | I |
| `0x700148fad0` | creates UI element from table `+0x128`, calls `f_7000d1ed3c` | I |
| `0x700148fbf4` | maps two float arguments to constants 4/7 or 6/2 | I |
| `0x700148fc80` | sets mode at `+0x398` to 3 or 1, clears `+0x39c`, sets `+0x36c` | I |
| `0x700148fcf0` | initialises `+0x3d4`..`+0x3e4` block and sets colour byte `+0x3db` | I |
| `0x700148fd5c` | copies vector into `+0x410`..`+0x418` and calls `f_7000d20e18` | I |
| `0x700148fdec` | sets flag `+0x130`=1, copies `x1` vector, tail `f_700149b61c` | I |
| `0x700148fedc` | stores flag `+0x43c` then calls `f_70005e6b40` with scaled float | I |
| `0x700148ffb4` | selects `+0x410` or `+0x444` sub-block by flag, sets `+0x64`=1 | I |
| `0x700148fffc` | computes callout timer with `f_700024c084` then tail `f_700149b578` | I |
| `0x7001490124` | stores id at `+0x538` and copies global `+0x1e0` to `+0x510` | I |
| `0x7001490138` | copies block at `+0x78c` into `+0x548`..`+0x550`, sets `+0x56c` | I |
| `0x700149019c` | writes colour and scale constants into `+0x578`..`+0x5a0` | I |
| `0x7001490238` | fills descriptor block `+0x874`..`+0x8a4` from arguments | I |
| `0x7001490274` | copies two vectors into `+0x8ac` and `+0x8c4`, clears `+0x8a8` | I |
| `0x70014902b4` | copies 12-byte vector from `x1` to `+0x8d0` | I |
| `0x70014902d0` | compares counts `+0x8dc`/`+0x920` then renders via `f_70013f1050` | I |
| `0x70014904b0` | checks `+0x878`/`+0x87c` then calls `f_700181a81c` on `+0xda0` | I |
| `0x700149051c` | compares floats at `+0x13ec`/`+0x13f0`/`+0x13f4`, returns flag | I |
| `0x700149053c` | compares floats at `+0x13ec`..`+0x13f8`, returns flag | I |
| `0x7001490570` | builds render item list from count `+0x8dc` via `f_70013ea9fc` | I |
| `0x7001490720` | HUD update: checks `+0x878`, writes timing fields `+0x13ec`/`+0x13fc` | I |
| `0x700149132c` | dispatches list at `+0x268` through virtual slot `+0x20` | I |
| `0x700149138c` | clamps floats at `+0x13f0`/`+0x13f4`, stores index at `+0x13ec` | I |
| `0x7001491440` | large draw pass using `GraphicsContext` TLS and six helper calls | I |
| `0x7001491dfc` | copies 12-byte vector from `+0x210` into output at `+0x8` | I |
| `0x7001491fd8` | frees pointers at `+0x8` and `+0x10`, zeroing them | I |
| `0x7001492034` | tail-calls `f_70019efb20` on pointer at `+0x70` | I |
| `0x7001492ecc` | gathers three floats, calls `f_70016703f0` with object`+0x6a8` | I |
| `0x70014931f0` | allocates `0x266` bytes, then releases via `f_7001491fd8` | I |
| `0x7001493380` | checks flag at `+0x0`, sets bounds from `+0x6b8` | I |
| `0x7001493454` | empty body, returns immediately | H |
| `0x7001493460` | compares flags, memcpy's a block, updates bounds | C |
| `0x7001493770` | if flag set, tests float against 1.0 then updates | I |
| `0x7001493850` | resets `0x50`-byte state block at `x0+0x1b0` | I |
| `0x7001493ad0` | per-frame update reading `+0x490`/`+0x468`, calls `f_7001493460` | I |
| `0x7001493da8` | copies `0x40`-byte matrix from `+0x6b8` into output | I |
| `0x7001493de4` | polls acquire byte at `+0x4a0` before proceeding | I |
| `0x7001493fa0` | allocates `0xe0`-byte object, constructs via `f_7001493ffc` | I |
| `0x7001493fd0` | destroys via `f_7001494950` then frees the `0xe0` object | I |
| `0x70014944e0` | computes orientation with atan2f/sinf/cosf from `+0x90` vectors | C |
| `0x70014946a8` | sets enable bit at `+0xd4` and calls `f_7001244260` | I |
| `0x7001494950` | destructor: releases `+0x78`/`+0x80`/`+0x88` and frees trees | I |
| `0x70014953bc` | returns zero | I |
| `0x70014953c4` | render-state guard then draws via `f_7001495700` | I |
| `0x7001495700` | transforms point through matrix at `+0x0` into `+0x54` | I |
| `0x7001495940` | render-state guarded draw calling `f_7001227dd8` | I |
| `0x7001495be0` | render-state guarded draw calling `f_7001227d94` | I |
| `0x7001495e80` | render-state guarded draw using `f_7001228da0`/`f_7001229580` | I |
| `0x7001496240` | iterates container at `+0x5f0`, draws entries via `f_70014953c4` | I |
| `0x70014963d0` | finds entry at `+0x7b0`, calls `f_70014964fc` | I |
| `0x70014964fc` | compares key at `+0x10` against `+0x7d8` before drawing | I |
| `0x7001496698` | fills `0x20`-byte iterator from `+0x828` and `+0x888` | I |
| `0x70014966bc` | fills `0x20`-byte iterator from `+0x828` and `+0x830` | I |
| `0x70014966e0` | fills `0x20`-byte iterator from `+0x828` and `+0x840` | I |
| `0x7001496704` | fills `0x20`-byte iterator from `+0x828` and `+0x848` | I |
| `0x7001496728` | installs three Method_Broadcaster thunks at `+0x5c0` | C |
| `0x7001497808` | allocates `0x10`-byte handle pointing at `+0x5c0` table | I |
| `0x7001497844` | factory: allocates `0xe0` object by type at `+0x10`, else destroys | I |
| `0x70014979f4` | allocates `0x50`-byte tree node inserted via `f_7001497bb4` | I |
| `0x7001497bb4` | compares keys at `+0x20` in tree, frees removed node | I |
| `0x7001497cf8` | allocates `0x10`-byte handle pointing at `+0x640` table | I |
| `0x7001497e78` | allocates `0x50`-byte tree node inserted via `f_7001498038` | I |
| `0x7001498038` | compares keys at `+0x20` in tree, frees node | I |
| `0x700149817c` | allocates `0x10`-byte handle at `+0x6c0`, calls `f_70005f5fe0` | I |
| `0x7001498244` | destroys two members, frees, dispatches `f_70006104f0` | I |
| `0x70014982a8` | allocates `0x30`-byte pair node mirroring `+0x228` table | I |
| `0x7001498358` | destroys members, frees, dispatches `f_700061ccc0` | I |
| `0x70014983bc` | allocates `0x30`-byte pair node for the `+0x228` table | I |
| `0x700149846c` | destroys members, frees, dispatches `f_700064ee60` | I |
| `0x70014984d0` | allocates `0x30`-byte pair node for the `+0x228` table | I |
| `0x7001498580` | destroys members, frees, dispatches `f_700064eef0` | I |
| `0x70014985e4` | allocates `0x30`-byte node, builds contents, frees temp | I |
| `0x7001498a50` | allocates `0x20`-byte node linking the `+0x820` table | I |
| `0x7001498ca8` | recursively destroys left/right subtree then frees node | I |
| `0x7001498cf0` | recursively frees second tree, releasing buffer at `+0x20` | I |
| `0x7001498d40` | string-keyed tree lookup using strcmp, allocates node | C |
| `0x7001498e50` | second strcmp-keyed lookup building a new node | C |
| `0x7001498f60` | strcmp-keyed lookup, resolves pointer at `+0xb10` | C |
| `0x70014993a8` | initialises `0x48`-byte object, zeroing counters `+0x8`..`+0x44` | I |
| `0x70014993fc` | destroys via `f_70014993f8` then frees | I |
| `0x70014994a0` | branches on state ints `+0x300`/`+0x30c` against 3 and 2 | I |
| `0x7001499548` | clears flags `+0x18`/`+0x44`, tests float then `f_700165b6d8` | I |
| `0x7001499694` | if flag `+0x18` set, updates and raises flag `+0x44` | I |
| `0x7001499920` | submit path: reads `+0x28`, calls `f_700149b9e0` and c5d4 | I |
| `0x7001499b00` | initialises four `0x90`-byte sub-blocks via `f_700149b654` | I |
| `0x7001499ba8` | resets three sub-blocks via `f_700149b65c`, clears `+0xf60` | I |
| `0x7001499fc0` | releases object at `+0x78` and zeroes block at `+0x40` | I |
| `0x700149a1d4` | creates `0x4e0`-byte Null model object, stores at `+0x78` | C |
| `0x700149a270` | if flag `+0x630` set, loops calling `f_70013eb484` | I |
| `0x700149a3c0` | large model draw when `+0x630` set, uses `RenderState` | I |
| `0x700149af48` | sets per-slot byte flag at `x0 + 0x90`*`x1` | I |
| `0x700149af64` | updates sine/cosine animation arrays when `+0x630` set | C |
| `0x700149b578` | clamps value at `+0x634`, clears flag at `+0x510` | I |
| `0x700149b61c` | copies 12-byte key to `+0x30`, writes float via `+0x918` | I |
| `0x700149b678` | lazily creates singleton stored at `+0x580` | I |
| `0x700149b6d0` | releases resource at `+0x0` via `f_70005bf9c4`, nulls it | I |
| `0x700149b6fc` | destroys singleton at `+0x580` and clears the slot | I |
| `0x700149b740` | constructs via `f_700149c76c` and registers at `+0x588` | I |
| `0x700149b774` | clears slot `+0x588` and calls `f_7001c20f20` on `+0x270` | I |
| `0x700149b8f4` | frees object at `+0x928` and its members | I |
| `0x700149b970` | accumulates float at `+0x4`, returns object at `+0x590` | I |
| `0x700149b9bc` | forwards the `+0x590` object to `f_700149bc30` | I |
| `0x700149b9e0` | loops nodes at `+0x38` calling `f_70012b6fe0` with `+0x148` | I |
| `0x700149ba8c` | render-state block calling `f_70012ef238` then `f_70012a2284` | I |
| `0x700149bc30` | guarded submission of nodes via `f_700119fe18`/`f_700119ffc4` | I |
| `0x700149c3d4` | render-state block with extra `f_7000de99d0` call | I |
| `0x700149c574` | indexes table at `+0x50`, forwards to `f_70012b6fe0` | I |
| `0x700149c588` | indexes table at `+0x50`, tail-calls `f_70012bc4c0` | I |
| `0x700149c59c` | indexes table at `+0x50`, tail-calls `f_70012bba50` with arg | I |
| `0x700149c5b4` | packs a byte of `x2` then tail-calls `f_70012bba50` | I |
| `0x700149c5d4` | writes 0,1,2,index into `0x40`-byte record | I |
| `0x700149c604` | resolves record from `+0x40` table, tail-calls `f_70013ec52c` | I |
| `0x700149c620` | resolves record from `+0x40` table, tail-calls `f_70013ec458` | I |
| `0x700149c63c` | resolves record from `+0x40` table, tail-calls `f_70013ebc04` | I |
| `0x700149c658` | resolves record from `+0x40` table, tail-calls `f_70013ec4c4` | I |
| `0x700149c674` | scales record floats at `+0x0`/`+0x4` into `+0x28` | I |
| `0x700149c6f0` | scales two record floats into `+0x20` and `+0x28` | I |
| `0x700149c76c` | initialises `0x34`-byte object with -1.0 and 1.0 constants | I |
| `0x700149c7b0` | sets ints 0,1,2 at `+0x14`..`+0x1c` and stores `+0x24` | I |
| `0x700149c7cc` | range-tests float `+0x24` against 0.0148/0.035 bounds, resets it | I |
| `0x700149c828` | range-tests float `+0x14` against `+0x10`, returns 0 or value | I |
| `0x700149c880` | interpolates `+0x14`/`+0x18` then tail-calls `f_70013f1050` | I |
| `0x700149c934` | range-checks `+0x10` against `+0x18`, returns 0 or 1 | I |
| `0x700149cd90` | tears down subsystem: frees `+0x5b0` object, five cleanup calls | I |
| `0x700149d3d8` | stores `+0x938` vptr then tail-calls `f_70014bc134` | I |
| `0x700149d3ec` | destructor storing `+0x970` vptr, calls `f_70014bc134`, frees | I |
| `0x700149d438` | calls `f_700149d434` then frees the object | I |
| `0x700149d45c` | fills `0x188`-byte object with -1.0 defaults at `+0x8`..`+0x184` | I |
| `0x700149d554` | validates pointer via `f_70013f9f68`, then `f_70016703f0`/`f_7001669d88` | I |
| `0x700149d62c` | largest routine: per-frame update accumulating float at `+0x8` | I |
| `0x700149eef4` | computes 2D cross product of vectors at `x1+0x4`, `x2+0x4` | I |
| `0x700149ef3c` | if flag `+0x120` set, submits indexed nodes via c574/c59c/c5d4 | I |
| `0x700149f790` | guarded submit path that stores result at `+0x94` | I |
| `0x700149fbd0` | releases payload at `+0xa8` when `+0xb0`/`+0x98` flags set | I |
| `0x700149fd00` | dispatches `PropInstance` update by type at `+0x10` | C |
| `0x70014a0058` | compares `+0x30` with global `+0x2b0`, then calls `f_70014a0080` | I |
| `0x70014a0080` | `PropInstance` lookup by type `+0x10`, tail `f_70019ee494` | C |
| `0x70014a01b0` | dispatches on state 2 at `+0x10`, computes modulo of sizes | I |
| `0x70014a0480` | iterates container at `+0xd00` over items from `+0x10` | I |
| `0x70014a0500` | converts Flux attributes, warns on unknown type via `f_7000616080` | C |
| `0x70014a0e50` | looks up `PropInstance` by strlen name at `+0x20` then updates | C |
| `0x70014a11f8` | installs five Method_Broadcaster thunks at `+0xdb0` | C |
| `0x70014a25f8` | allocates `0x10`-byte handle pointing at `+0xdb0` table | I |
| `0x70014a2634` | factory creating `0xc0`-byte phshell object by type `+0x10` | C |
| `0x70014a27e4` | allocates `0x50`-byte tree node inserted via `f_70014a29a4` | I |
| `0x70014a29a4` | compares keys at `+0x20` in tree, frees node | I |
| `0x70014a2ae8` | allocates `0x10`-byte handle at `+0xe30`, calls `f_70005ded00` | I |
| `0x70014a2c7c` | allocates `0x50`-byte tree node inserted via `f_70014a2e3c` | I |
| `0x70014a2e3c` | compares keys at `+0x20` in tree, frees node | I |
| `0x70014a2f80` | allocates `0x10`-byte handle at `+0xeb0`, calls `f_7000607a80` | I |
| `0x70014a3114` | allocates `0x50`-byte tree node inserted via `f_70014a32d4` | I |
| `0x70014a32d4` | compares keys at `+0x20` in tree, frees node | I |
| `0x70014a3418` | allocates `0x10`-byte handle at `+0xf30`, calls `f_70005f5fe0` | I |
| `0x70014a34e4` | destroys members, frees, dispatches `f_70006104f0` | I |
| `0x70014a3548` | allocates `0x30`-byte pair node for the `+0x228` table | I |
| `0x70014a35f8` | destroys members, frees, dispatches `f_7000607510` | I |
| `0x70014a365c` | allocates `0x30`-byte pair node for the `+0x228` table | I |
| `0x70014a370c` | destroys members, frees, dispatches `f_70006072d0` | I |
| `0x70014a3770` | allocates `0x30`-byte pair node for the `+0x228` table | I |
| `0x70014a3820` | destroys members, frees, dispatches `f_700061ccc0` | I |
| `0x70014a3884` | allocates `0x30`-byte node, calls `f_7001c1fce0`, tail `f_70014a3d04` | I |
| `0x70014a3d04` | swaps pointer at `+0x0`, releases old via `f_70012b8300` | I |
| `0x70014a3e70` | grows hash table: `__next_prime` size, allocates via `f_70014a4200` | C |
| `0x70014a4200` | aligns requested size and allocates via `f_700055b040` | C |
| `0x70014a48c4` | initialises `0x100`-byte object, sets flag `+0xfc` = 1 | I |
| `0x70014a4920` | builds state from `+0xec`/`+0x28` fields, sets `+0xfc` | I |
| `0x70014a4b14` | forwards `+0x5b0` object to `f_70014a4c20` | I |
| `0x70014a4b2c` | forwards `+0x5b0` object to `f_70014a4c20` | I |
| `0x70014a4b50` | creates/frees the `+0x5b0` object via `f_70014a48c4` | I |
| `0x70014a4fc0` | per-frame update: if `+0x20`, calls `f_70014a4920` | I |
| `0x70014a50f0` | if `+0x20`, loops count at `+0x18` calling `f_70014a5160` | I |
| `0x70014a5160` | skinning pass uploading matrices through `f_70012a5740` | C |
| `0x70014a5668` | initialises from `+0x760` defaults, tail-calls `f_70012bc7b0` | I |
| `0x70014a5830` | frees owned pointer and members at `+0x8` | I |
| `0x70014a58a4` | stores key from `x1` at `+0x34`, adds 0.333 to `+0x30` | I |
| `0x70014a58e0` | big submit: if `+0x24` set, walks nodes and marks `+0x0` | I |
| `0x70014a669c` | constructs object with 1.0 defaults at `+0xd0`, calls `f_70014a8f9c` | I |
| `0x70014a6824` | writes 1.0 constants at `+0xd0`/`+0xc0`, zeroes `+0xa0` | I |
| `0x70014a6844` | releases `+0x10` through its virtual destructor then nulls it | I |
| `0x70014a68d8` | interpolates a `0x2c`-stride record at `+0xde0` into output floats | I |
| `0x70014a691c` | sets type at `+0x98` and defaults `+0xdc`..`+0xec`, calls `f_70014a8640` | I |
| `0x70014a6998` | guarded render pass when `+0x9c`/`+0x9d` set, submits nodes | I |
| `0x70014a7544` | copies two items with memcpy, releases `+0x78` | C |
| `0x70014a75f0` | clears bookkeeping fields `+0x8c` through `+0xf8` | I |
| `0x70014a760c` | geometry update computing sqrtf distances from `+0x160` | C |
| `0x70014a85b8` | copies two items with memcpy and frees `+0x10` | C |
| `0x70014a8640` | resizes 12-byte-stride vertex array with memcpy | C |
| `0x70014a87c0` | builds vertex stream: recomputes buffer, memcpy, calls `f_70014a8f00` | I |
| `0x70014a8f00` | lerps between two bytes, rounds, stores result at `+0x3` | I |
| `0x70014a8f9c` | initialises `0x60`-byte object pointing at `+0x128` table | I |
| `0x70014a91f0` | frees `+0x8` then tests global int at `+0x965c` | I |
| `0x70014a9334` | large draw: submits nodes via `f_70012b6fe0`/`f_70012bba50` | I |
| `0x70014a9bac` | submits buffer entry at `+0x148` by index `+0x20` then `+0x3c` | I |
| `0x70014a9cf0` | big pass: memset scratch then renders via `f_7000252850`/`f_7000252864` | I |
| `0x70014aa804` | builds render command block for `f_70012b37c0`/`f_70012b3910` | I |
| `0x70014aaa30` | computes powf-based value from fields at `+0x964`/`+0x8fc` | C |
| `0x70014aac1c` | clamps index at 7, copies 8-byte entry from `+0xab0` | I |
| `0x70014aac48` | stores four params then animates float at `+0x2c` | I |
| `0x70014ab1c8` | large submit using `f_700149b9e0` and indexed helpers c5b4/c574 | I |
| `0x70014ab9b0` | if flags `+0x41`/`+0x42` set, forwards `+0x44` to `f_70014bc51c` | I |
| `0x70014ab9e0` | copies 12-byte entry into `+0x74` and sets flag `+0x70` | I |
| `0x70014aba20` | writes flag-derived 0 or 1.5 into float at `+0x2c` | I |
| `0x70014aba38` | sets mode byte `+0xa4`, clears `+0xa8` when it changes | I |
| `0x70014aba64` | stores id at `+0x8c` and code at `+0xa0`, default 5 | I |
| `0x70014aba90` | table lookup at `+0xebc` clamped to index 4 | I |
| `0x70014abab0` | virtual render entry: submits nodes, writes `+0x1c` | I |
| `0x70014ac35c` | gated update: calls `f_70014bc51c` and `f_70014ac3c4` | I |
| `0x70014ac3c4` | angle-driven update using acosf, writes float at `+0x64` | C |
| `0x70014acc40` | initialises `0x24`-byte record at `+0x7567c` with constants | I |
| `0x70014acc90` | allocates `0x29d` and `0x229` buffers via `f_70005e69d0` | I |
| `0x70014accfc` | calls `f_70014acc90` then frees the object | I |
| `0x70014ad0e0` | indexes `x0-0x215` within `0x1b`, memset then `f_70014ad4e0` | I |
| `0x70014ad4e0` | resolves record at `+0x75678` for id `x1`, calls `f_70014ad650` | I |
| `0x70014ad650` | sqrtf-based geometry update over stride`-0x9c88` records | C |
| `0x70014ada40` | cosine-driven update over records at `+0x9c54` | C |
| `0x70014addc4` | reads byte field `0x9c80` of record (`x0`+1)*`0x9c88` | I |
| `0x70014ade14` | reads float field `0x9c84` of an indexed record | I |
| `0x70014ade5c` | reads float at record`+0x9c88` of an indexed record | I |
| `0x70014adea0` | compares product of two record floats at `0x9c94` against zero | I |
| `0x70014adf00` | reads two record floats, subtracts them from 3.0, else 0 | I |
| `0x70014adf50` | reads float field `0x9c98` of an indexed record | I |
| `0x70014adfa8` | per-frame update using record at `+0x75630` | I |
| `0x70014ae320` | sets render/GPU state and submits skinned draw using skinning matrices | C |
| `0x70014aea4c` | lazily allocates `0x148`-byte `PtxClump` object behind `+0xb70` | C |
| `0x70014af08c` | scales index by `0x5a` then tail-calls `f_70014af430` | I |
| `0x70014af0e0` | powf-driven float curve, then forwards to `f_70014afb18` | C |
| `0x70014af430` | powf-based float interpolation, then calls `f_70014afb18` | C |
| `0x70014af884` | destroys object at `+0xa60` and frees it | I |
| `0x70014af8c0` | reads four globals at `+0xac8`..`+0xae0` then tail-calls `f_70014af430` | I |
| `0x70014af940` | increments counter at `+0xac8` and appends value to `+0xaa4` array | I |
| `0x70014af978` | copies three counters from `+0xac8`/`+0xad0`/`+0xad8` into out params | I |
| `0x70014af9ac` | writes three int params to globals at `+0xae0`/`+0xae8`/`+0xaf0` | I |
| `0x70014af9d4` | when byte at `+0xae0` set, fills record and tail-calls `f_70014afb18` | I |
| `0x70014afb18` | guards on byte at `+0x498` and `x2` bit, then calls `f_7000de8de0` | I |
| `0x70014afd48` | walks object list at `+0x18` computing sqrtf distances | C |
| `0x70014affa0` | computes sqrtf distances over list at `+0x48`, calls `f_70014afb18` | C |
| `0x70014b05b0` | gets `GraphicsContext` and tail-calls `DrawInstancedClump` with `0x1760` | C |
| `0x70014b0b60` | forwards field at `+0xb30` to `f_70014b0b80` with index 0 | I |
| `0x70014b0d84` | destructor: resets vtable, releases two members, frees | I |
| `0x70014b0de8` | vtable slot 4 factory: allocates `0x30` bytes from template at `+0x20` | I |
| `0x70014b1558` | lazily creates `PtxGrass` object at `+0xc40`, sets byte `+0x34` | C |
| `0x70014b17a4` | frees member at `+0x8` and resets grass list at `+0xc48` | I |
| `0x70014b180c` | deletes singleton at `+0xc40` and frees it | I |
| `0x70014b1850` | updates geometry when flag byte `+0x34` is clear, using 18.0f | I |
| `0x70014b1b40` | updates state when `+0x34` unset, writes byte at `+0x38` | I |
| `0x70014b1ca0` | render path guarded by `+0x34`, reads `+0x10` and `+0xb68`, submits draw | I |
| `0x70014b20c0` | walks list at `+0x18` via `+0x48` and frees each node | I |
| `0x70014b2154` | destroys and frees singleton at `+0xc58` | I |
| `0x70014b2194` | skips negative float arg, walks list at `+0x18` calling `f_7000de8de0` | I |
| `0x70014b2320` | rebuilds draw list: resets `+0x28`, relinks `+0x10` into `+0x18` | I |
| `0x70014b24b0` | submits skinned draw using count `+0x8` and object `+0x300` | C |
| `0x70014b2730` | decrements reference count at `+0x58` in list from `+0x88` | I |
| `0x70014b2830` | resets render state at `+0x890` and `+0x8a0` after compare with `+0xbb0` | I |
| `0x70014b32c0` | tears down memory pools and marks object at `+0x878` dirty | I |
| `0x70014b356c` | builds transform from constants 1.0 and 2.0 via `f_70018c1360` | I |
| `0x70014b3744` | early-returns when `+0x870` null, else long 315-op update | I |
| `0x70014b3c68` | submits sprite batch when counter `+0x890` is at most `0x7f` | I |
| `0x70014b3d80` | resets broadcaster buffers `+0xbb0`/`+0xbc0` and rebuilds them | I |
| `0x70014b3fd4` | destructor: resets vtable, frees two members, dispatch tail | I |
| `0x70014b4038` | vtable slot 4 factory: allocates `0x30` bytes, copies template | I |
| `0x70014b47c0` | clears fields of the big object at `+0x5de0` and `+0x5df8` | I |
| `0x70014b4e40` | memsets sub-object at `+0x5e000` and installs vtable `0x5dc8` | I |
| `0x70014b4ed0` | stores vtable at `+0x358` then tail-calls `f_70014b4ee4` | I |
| `0x70014b4ee4` | destroys sub-object at `+0x5e18` and tail-calls `f_70005e69d0` | I |
| `0x70014b4f9c` | destructor: runs `f_70014b4ed0` then frees the object | I |
| `0x70014b528c` | memsets count-by`-0x5e10` entry array and resets count at `+0x5e20` | I |
| `0x70014b52c8` | accumulates float at `+0xc` of `0x61fdc` block then zeroes it | I |
| `0x70014b52f0` | builds sprite draws: `f_70014b5650` `SpriteRaw` then `f_70014b7360` | C |
| `0x70014b7360` | GPU-state setup and sprite vertex submission, 962-op body | I |
| `0x70014b82f0` | returns int of float difference at `+0xc` | I |
| `0x70014b8310` | returns int of float difference at `+0x54` | I |
| `0x70014b8330` | sorts sprite list with qsort and memcpys entries, 1595 ops | C |
| `0x70014b9bd0` | sets render state and submits sprite draw via `f_70016703f0` | I |
| `0x70014b9e64` | classifies three floats at +0/+4/+8 into byte at out`+0x2` | I |
| `0x70014ba010` | resets `0x5dc8` block then emits a quad via `f_70016703f0` | I |
| `0x70014ba140` | emits quad into `0x5dc8` block with `f_70016703f0` | I |
| `0x70014ba230` | emits indexed quad, reads `+0x8`, calls four `0x5dc8` helpers | I |
| `0x70014ba40c` | initialises `0x5dc8` block: mode 2 at `+0x40`, copies params | I |
| `0x70014ba460` | fills `0x5dc8` block with zeros and emits geometry | I |
| `0x70014ba5a0` | advances `0x5dc8` block counter, emits six-vertex fan | I |
| `0x70014ba878` | validates index against 0..8 and looks up entry at `+0x5e20` | I |
| `0x70014babcc` | returns entry from `+0x5e20` list or calls `f_70014bac20` | I |
| `0x70014bac20` | rebuilds `0x5e20` list entry and emits geometry via `f_70016703f0` | I |
| `0x70014bb0d0` | re-renders `0x5e20` entry, emits strips via `f_700165c9fc` | I |
| `0x70014bb330` | processes `+0x5e118` sub-block via `f_70002e2348` and `f_70002e99f4` | I |
| `0x70014bb784` | rebuilds `+0x5e20` list: memset, two `f_70013a`* calls, `f_70014bbaa0` | I |
| `0x70014bbaa0` | tests field at `+0x61fd8` against 2 and returns flag | I |
| `0x70014bbce0` | sets state block at `+0x61fe4`: flag 1 and two zeros | I |
| `0x70014bbcfc` | bounds-checked store of `x2` into per-entry struct at `+0x5de8` | I |
| `0x70014bbd4c` | clears byte at `+0x61fe4` of entry chosen by index and parity | I |
| `0x70014bbd80` | sets `0x5dc0` block size then emits multi-part geometry | I |
| `0x70014bc0ac` | memcpys count difference entries into the `+0x5e18` array | I |
| `0x70014bc0fc` | sets flags at `+0x800cc45` and `+0x61fdf`, mode 6 at `+0x5e148` | I |
| `0x70014bc138` | adds scaled delta to float at `+0x1c` when flag `+0x8` set | I |
| `0x70014bc160` | advances playback: reads handle `+0x10`, calls `f_700149b9e0` and helpers | I |
| `0x70014bc3f0` | initialises record: pointer `+0x10`, zeros `+0x18` and `+0x1c` | I |
| `0x70014bc418` | advances float timer at `+0xc` and calls `f_700039c920` | I |
| `0x70014bc51c` | large dispatcher calling six `f_700039d`* handlers by mode | I |
| `0x70014bd5ac` | clamps `x1` to 0..5, stores it and two 3s at +8/`+0xc` | I |
| `0x70014bd5cc` | if state and ~1 equals 2, resets counter and sets state 1 | I |
| `0x70014bd5f0` | frees `0x4b8`-byte array at `+0x980` and zeroes its head | I |
| `0x70014bd678` | initialises fields: -1.0f at `+0x48`, 1 at `+0x50`, `0x100` at `+0x54` | I |
| `0x70014bd790` | returns zero constant, empty body | I |
| `0x70014bd798` | lazily allocates singleton behind `+0x3f8` via `f_70014bd7e8` | I |
| `0x70014bd7e8` | memsets `0x170` bytes and zeroes pointer at `+0x178` | I |
| `0x70014bd814` | releases resource at `+0x178` and clears the pointer | I |
| `0x70014bd840` | destroys and frees singleton at `+0x3f8` | I |
| `0x70014bd880` | updates two `0xb8`-byte sub-records via `f_70014bd8b4` | I |
| `0x70014bd8b4` | advances float timer at `+0xc` and fires events above threshold | I |
| `0x70014bdbb8` | constructor: vtable from `+0x718`, zeroes handle block at `+0x48` | I |
| `0x70014bdc08` | validates record counts then calls `f_70015351a4`, returns bool | I |
| `0x70014bdd80` | compares element counts and returns 0 or 1 | I |
| `0x70014bde34` | writes record via `f_700153520c` and `f_7001538770`, then `f_70014be0f0` | I |
| `0x70014be0f0` | grows buffer and copies entries via `f_7000926d90` | I |
| `0x70014be208` | constructs state object: vtable from `+0x958`, sets flag `+0x70` | I |
| `0x70014be328` | constructs state object with vtable `+0x958` and initialiser `f_70014c28e4` | I |
| `0x70014be550` | constructs state with vtable `+0x958` and clears block `+0x78` | I |
| `0x70014be6a8` | stores vtable from `+0x550` then tail-calls `f_70014bdbb8` | I |
| `0x70014be734` | stores vtable `+0xc18`, calls `f_70014bdbb8`, clears byte `+0xa0` | I |
| `0x70014be8dc` | stores vtable from `+0x5c0` and tail-calls `f_70014bdbb8` | I |
| `0x70014be900` | stores vtable `+0x5f8`, zeroes `+0x10`/`+0x20`, tail `f_700092ae20` | I |
| `0x70014be9a4` | constructs view with vtable `+0x9a8` then runs `f_70014c28e4` | I |
| `0x70014bea64` | constructor: vtable `+0x668`, advances read cursor by `+0xc` | I |
| `0x70014beb10` | forwards `+0xc40`/`+0xc50`/`+0xcb0` fields to `f_70014f13c0` | I |
| `0x70014bec20` | allocates `0x78` bytes and constructs via `f_70014be208` | I |
| `0x70014bec4c` | allocates `0x80` bytes and constructs via `f_70014be328` | I |
| `0x70014bec78` | allocates `0xa8` bytes and constructs via `f_70014be550` | I |
| `0x70014beca4` | allocates `0xa0` bytes and constructs via `f_70014be6a8` | I |
| `0x70014becd0` | allocates `0xa8` bytes and constructs via `f_70014be734` | I |
| `0x70014becfc` | allocates `0x98` bytes and constructs via `f_70014be8dc` | I |
| `0x70014bed28` | allocates `0x28` bytes and constructs via `f_70014be900` | I |
| `0x70014bed54` | allocates `0x100` bytes and constructs via `f_70014be9a4` | I |
| `0x70014bed80` | allocates `0x10` bytes and constructs via `f_70014bea64` | I |
| `0x70014bf268` | constructor: vtable from `+0x6a0`, zeroes fields `+0x8`..`+0x3c` | I |
| `0x70014bf298` | validates serialised buffer at `x1` through `f_700092ce50` | I |
| `0x70014bf508` | reads record via `f_700092ae20` and stores cursor at `+0xc` | I |
| `0x70014bf8d4` | constructor: vtable `+0x6d0`, zeroes fields `+0x10`..`+0xbc` | I |
| `0x70014bf948` | validates buffer via `f_7000a006f0` then `f_70014bfb20` | I |
| `0x70014bfb20` | compares element counts and returns 0/1 status | I |
| `0x70014bfc24` | writes record via `f_7000a00ea8` then `f_70014bfed0` | I |
| `0x70014bfed0` | appends entries with `f_70008e5630` and grows capacity | I |

</details>
<details>
<summary><code>0x70014c0000</code> – <code>0x70014fffff</code> · 501 functions</summary>

| Address | Role | Tag |
|---|---|---|
| `0x70014c001c` | memsets `0x151` bytes and installs vtable from `+0xc90` | I |
| `0x70014c0038` | validates record: `f_700092ce50` then `f_7000a006f0` | I |
| `0x70014c0260` | reads record via `f_700092ae20` then `f_7000a00ea8` | I |
| `0x70014c050c` | constructor: vtable `+0x730`, zeros `+0x10` and `+0x20` | I |
| `0x70014c0528` | validates via `f_700092ce50` on `+0x8` and advances `+0xc` | I |
| `0x70014c05bc` | reads via `f_700092ae20` on `+0x8`, returns 0/1 | I |
| `0x70014c0668` | constructor: vtable `+0x760`, zeroes `+0x10`..`+0x50` | I |
| `0x70014c0694` | validates record via `f_7000a006f0` and returns 0/1 | I |
| `0x70014c08d0` | reads record via `f_7000a00ea8` into fields `+0x8`..`+0x68` | I |
| `0x70014c0c00` | constructor: vtable `+0x790`, zeroes fields `+0x10`..`+0x68` | I |
| `0x70014c0c30` | validates via `f_700092ce50` then `f_7000a006f0`, returns 0/1 | I |
| `0x70014c0e00` | reads via `f_700092ae20` and `f_7000a00ea8`, updates cursor | I |
| `0x70014c10f0` | constructor: vtable `+0x7c0`, zeroes `+0x10` | I |
| `0x70014c1108` | consumes 4 bytes and advances read cursor at `+0xc` | I |
| `0x70014c11c0` | reads record, zeroes `+0x8`, returns 0 on short buffer | I |
| `0x70014c12f8` | constructor: vtable `+0x7f0`, zeros `+0x20` and `+0x28` | I |
| `0x70014c1318` | validates via `f_700092ce50` and advances cursor `+0xc` | I |
| `0x70014c140c` | reads via `f_700092ae20` and returns 0/1 | I |
| `0x70014c1580` | constructor: vtable `+0x820`, zeroes fields `+0x8`..`+0x74` | I |
| `0x70014c184c` | constructor: vtable `+0x850`, zeros `+0x10` and `+0x20` | I |
| `0x70014c1870` | validates 4-byte record and advances the read cursor | I |
| `0x70014c19d0` | reads `0x80`-byte entries via `f_70014c2740` in a loop | I |
| `0x70014c1b74` | constructor: vtable `+0xc60`, chains six sub-object constructors | I |
| `0x70014c1c0c` | validates six sub-records in turn and returns 0/1 | I |
| `0x70014c1e3c` | reads six sub-records in turn, advancing the read cursor | I |
| `0x70014c28e4` | constructor: vtable `+0x8f0`, `f_7001538750`, zeros `+0x38`..`+0x58` | I |
| `0x70014c2930` | validates `0x10`-byte block at `+0x28` via `f_70015351a4` | I |
| `0x70014c2b00` | copies `0x10` bytes via `f_700153520c` and advances cursor | I |
| `0x70014c2d60` | constructor: vtable `+0x8e0`, then read cursor `+0xc` | I |
| `0x70014c2f0c` | constructor: vtable `+0x918` then `f_700092ce50` read | I |
| `0x70014c3068` | constructor: vtable `+0x950` then `f_700092ce50` read | I |
| `0x70014c3208` | constructor: vtable `+0xce0`, clears `+0x24`, zeros `+0x1d`/`+0x26` | I |
| `0x70014c3450` | constructor: vtable `+0xce8`, zeros `+0x20` and `+0x24` | I |
| `0x70014c3624` | constructor: vtable `+0xcf0`, zeros `+0x10`..`+0x28` | I |
| `0x70014c3708` | vtable slot 4: reads record via `f_700092ae20`, returns status | I |
| `0x70014c3828` | constructor: vtable `+0xa30`, zeros `+0x10`..`+0x40` | I |
| `0x70014c393c` | constructor: vtable `+0xa68` then tail `f_700092ae20` | I |
| `0x70014c3a4c` | constructor: vtable `+0xaa0`, zeroes `+0x10`..`+0x98` | I |
| `0x70014c3a88` | validates three sub-records then calls `f_7000a05914` | I |
| `0x70014c3b20` | reads three sub-records via `f_700092ae20` then `f_7000a0609c` | I |
| `0x70014c3bb8` | constructor: vtable `+0xad8`, tail-calls `f_700092ce50` | I |
| `0x70014c3bf0` | constructor: vtable `+0xb10`, tail-calls `f_70014c28e4` | I |
| `0x70014c3c84` | constructor: vtable `+0xd08`, `f_70014c28e4`, clears `+0x78` | I |
| `0x70014c3d78` | reads a byte at the cursor then forwards to `f_70014c2b00` | I |
| `0x70014c3e54` | constructor: vtable `+0xd08`, `f_70014c28e4`, clears `+0x78`/`+0x80` | I |
| `0x70014c4094` | constructor: vtable `+0xbb8`, zeroes `+0x10`..`+0x60` | I |
| `0x70014c4190` | constructor: vtable `+0xbf0` then tail `f_700092ae20` | I |
| `0x70014c4274` | constructor: vtable `+0xc28`, zeros `+0x10`..`+0x30` | I |
| `0x70014c4324` | constructor: vtable `+0xc60` then tail `f_700092ae20` | I |
| `0x70014c4408` | constructor: vtable `+0xc98`, zeros `+0x10`..`+0x30` | I |
| `0x70014c44b8` | constructor: vtable `+0xcd0`, zeros `+0x10`..`+0x38` | I |
| `0x70014c4624` | constructor: vtable `+0xd08` then tail `f_70014c28e4` | I |
| `0x70014c4768` | constructor: vtable `+0xd40`, zeros `+0x10`..`+0x30` | I |
| `0x70014c4818` | constructor: vtable `+0xd78`, zeros `+0x10`..`+0x40` | I |
| `0x70014c48ec` | constructor: vtable `+0xdb0`, zeros `+0x10`..`+0x68` | I |
| `0x70014c4b94` | constructor: vtable `+0xde8`, zeros `+0x10`..`+0x68` | I |
| `0x70014c4e88` | constructor: vtable `+0xe20`, zeros `+0x10`..`+0x30` | I |
| `0x70014c5198` | constructor: vtable `+0xe58`, zeros `+0x10`..`+0x30` | I |
| `0x70014c53f8` | constructor: vtable `+0xe90`, zeros `+0x10`..`+0x40` | I |
| `0x70014c5420` | vtable slot 3: validates two sub-records via `f_700092ce50` | I |
| `0x70014c5530` | vtable slot 4: reads two sub-records then `f_7000926d90` | I |
| `0x70014c5678` | constructor: vtable `+0xd78`, zeros `+0x20`..`+0xb0` | I |
| `0x70014c56bc` | validates via `f_70014c5420` then `f_700092ce50` on `+0x50` | I |
| `0x70014c5790` | reads via `f_70014c5530` then `f_700092ae20` on `+0x50` | I |
| `0x70014c58d0` | zeroes a wide block from `+0x10` through `+0xb0` | I |
| `0x70014c59c0` | constructor: vtable `+0xf38`, zeroes `+0x10`..`+0x170` | I |
| `0x70014c5a34` | validates three sub-records then calls `f_700092fe24` | I |
| `0x70014c5bf0` | reads three sub-records then calls `f_700092ffac` | I |
| `0x70014c5e18` | zeroes fields `+0x10` through `+0x148` of the object | I |
| `0x70014c5f14` | constructor: vtable `+0xf98` then tail `f_70014c59c0` | I |
| `0x70014c5f38` | constructor: vtable `+0xfd0` then tail `f_70014c5e18` | I |
| `0x70014c5fd4` | constructor: vtable `+0xd90`, zeros `+0x10`..`+0x30` | I |
| `0x70014c5ff8` | constructor: vtable `+0xd98`, `f_70014c59c0`, zeroes `+0x188`..`+0x190` | I |
| `0x70014c6268` | constructor: vtable `+0x9b0`, `f_70014c5e18`, zeroes `+0x1a0`..`+0x1a8` | I |
| `0x70014c64f8` | zeros `+0x20`..`+0x98` then calls `f_70014c59c0` | I |
| `0x70014c65bc` | zeros `+0x20`..`+0x98` then calls `f_70014c5e18` | I |
| `0x70014c66a0` | constructor: vtable `+0x120`, advances read cursor `+0xc` | I |
| `0x70014c678c` | constructor: vtable `+0x158`, `f_700092ce50`, stores `+0xc` | I |
| `0x70014c692c` | constructor: vtable `+0x190`, advances read cursor `+0xc` | I |
| `0x70014c6a18` | constructor: vtable `+0x1c8`, zeros `+0x10`..`+0x30` | I |
| `0x70014c6bdc` | constructor: vtable `+0x1f8`, zeros `+0x10`, loops `0x40` strides | I |
| `0x70014c6e40` | stream constructor: installs vtable, reads a field, advances cursor `+0xc` | I |
| `0x70014c6f2c` | constructor: vtable `+0x278`, zeroes `+0x10` and `+0x20`, inits `+0x8` via `f_700092ce50` | I |
| `0x70014c7088` | installs vtable `+0x2b0` and tail-calls `f_700092ce50` on member `+0x8` | I |
| `0x70014c70c0` | constructor: vtable `+0x2e8`, zeroes four 16-byte members `+0x10` to `+0x40` | I |
| `0x70014c7208` | installs vtable `+0x320` and tail-calls `f_700092ce50` on member `+0x8` | I |
| `0x70014c7240` | stream constructor: vtable `+0x358`, consumes 4 bytes, tail `f_700092ae20` | I |
| `0x70014c7324` | constructor: vtable `+0x398`, zeroes four 16-byte members `+0x10` to `+0x40` | I |
| `0x70014c73f8` | stream constructor: vtable `+0x3c8`, consumes 4 bytes, tail `f_700092ae20` | I |
| `0x70014c74e0` | calls `f_70014f13c0` on statics `+0xdf8` to `+0xa8`, then tail-calls it | I |
| `0x70014c7a34` | allocates `0x28` bytes then calls constructor `f_70014c2d60` | I |
| `0x70014c7a60` | allocates `0x28` bytes then calls constructor `f_70014c2f0c` | I |
| `0x70014c7a8c` | allocates `0x28` bytes then calls constructor `f_70014c3068` | I |
| `0x70014c7ab8` | allocates `0x28` bytes then calls constructor `f_70014c3208` | I |
| `0x70014c7ae4` | allocates `0x28` bytes then calls constructor `f_70014c3450` | I |
| `0x70014c7b10` | allocates `0x30` bytes then calls constructor `f_70014c3624` | I |
| `0x70014c7b3c` | allocates `0x48` bytes then calls constructor `f_70014c3828` | I |
| `0x70014c7b68` | allocates `0x28` bytes then calls constructor `f_70014c393c` | I |
| `0x70014c7b94` | allocates `0xa0` bytes then calls constructor `f_70014c3a4c` | I |
| `0x70014c7bc0` | allocates `0x20` bytes then calls constructor `f_70014c3bb8` | I |
| `0x70014c7bec` | allocates `0x78` bytes then calls constructor `f_70014c3bf0` | I |
| `0x70014c7c18` | allocates `0x98` bytes then calls constructor `f_70014c3c84` | I |
| `0x70014c7c44` | allocates `0xa0` bytes then calls constructor `f_70014c3e54` | I |
| `0x70014c7c70` | allocates `0x68` bytes then calls constructor `f_70014c4094` | I |
| `0x70014c7c9c` | allocates `0x28` bytes then calls constructor `f_70014c4190` | I |
| `0x70014c7cc8` | allocates `0x38` bytes then calls constructor `f_70014c4274` | I |
| `0x70014c7cf4` | allocates `0x28` bytes then calls constructor `f_70014c4324` | I |
| `0x70014c7d20` | allocates `0x38` bytes then calls constructor `f_70014c4408` | I |
| `0x70014c7d4c` | allocates `0x40` bytes then calls constructor `f_70014c44b8` | I |
| `0x70014c7d78` | allocates `0x90` bytes then calls constructor `f_70014c4624` | I |
| `0x70014c7da4` | allocates `0x38` bytes then calls constructor `f_70014c4768` | I |
| `0x70014c7dd0` | allocates `0x50` bytes then calls constructor `f_70014c4818` | I |
| `0x70014c7dfc` | allocates `0xc0` bytes then calls constructor `f_70014c48ec` | I |
| `0x70014c7e28` | allocates `0xf0` bytes then calls constructor `f_70014c4b94` | I |
| `0x70014c7e54` | allocates `0x40` bytes then calls constructor `f_70014c4e88` | I |
| `0x70014c7e80` | allocates `0x38` bytes then calls constructor `f_70014c5198` | I |
| `0x70014c7eac` | allocates `0x50` bytes then calls constructor `f_70014c53f8` | I |
| `0x70014c7ed8` | allocates `0xc0` bytes then calls constructor `f_70014c5678` | I |
| `0x70014c7f04` | allocates `0xf0` bytes then calls constructor `f_70014c58d0` | I |
| `0x70014c7f30` | allocates `0x188` bytes then calls constructor `f_70014c5f14` | I |
| `0x70014c7f5c` | allocates `0x1a0` bytes then calls constructor `f_70014c5f38` | I |
| `0x70014c7f88` | allocates `0x40` bytes then calls constructor `f_70014c5fd4` | I |
| `0x70014c7fb4` | allocates `0x1a0` bytes then calls constructor `f_70014c5ff8` | I |
| `0x70014c7fe0` | allocates `0x1b8` bytes then calls constructor `f_70014c6268` | I |
| `0x70014c800c` | allocates `0x220` bytes then calls constructor `f_70014c64f8` | I |
| `0x70014c8038` | allocates `0x238` bytes then calls constructor `f_70014c65bc` | I |
| `0x70014c8064` | allocates 16 bytes then calls constructor `f_70014c66a0` | I |
| `0x70014c8090` | allocates `0x28` bytes then calls constructor `f_70014c678c` | I |
| `0x70014c80bc` | allocates 16 bytes then calls constructor `f_70014c692c` | I |
| `0x70014c80e8` | allocates `0x20` bytes then calls constructor `f_70014c6bdc` | I |
| `0x70014c8114` | allocates 16 bytes then calls constructor `f_70014c6e40` | I |
| `0x70014c8140` | allocates `0x28` bytes then calls constructor `f_70014c6f2c` | I |
| `0x70014c816c` | allocates `0x20` bytes then calls constructor `f_70014c7088` | I |
| `0x70014c8198` | allocates `0x40` bytes then calls constructor `f_70014c70c0` | I |
| `0x70014c81c4` | allocates `0x20` bytes then calls constructor `f_70014c7208` | I |
| `0x70014c81f0` | allocates `0x28` bytes then calls constructor `f_70014c7240` | I |
| `0x70014c821c` | allocates `0x50` bytes then calls constructor `f_70014c7324` | I |
| `0x70014c8248` | allocates `0x28` bytes then calls constructor `f_70014c73f8` | I |
| `0x70014c8bc8` | destructor slot 0: installs vtable `+0xd20`, frees member if flag `+0x80` set | I |
| `0x70014c91e0` | destructor slot 0: installs vtables at +0 and `+0x28`, destroys members | I |
| `0x70014c9558` | destructor slot 0: vtable `+0xd60`, frees member when flag `+0xa8` set | I |
| `0x70014c96d8` | destructor slot 0: vtable `+0xd68`, frees member when flag `+0xd8` set | I |
| `0x70014c9ba4` | destructor slot 0: vtable `+0xd88`, frees member when flag `+0xa8` set | I |
| `0x70014cb158` | vector or string update: memmove plus `f_70000e3894` basic_string helper | C |
| `0x70014cb9d0` | calls `f_70014f13c0` on five static id and pointer pairs | I |
| `0x70014cba70` | allocates `0x98` bytes, zeroes eight 16-byte members, calls `f_70014bdbb8` | I |
| `0x70014cbad4` | allocates 16 bytes and stores vtable image`+0x438` | I |
| `0x70014cbafc` | allocates 16 bytes and stores vtable image`+0x470` | I |
| `0x70014cbb24` | allocates 16 bytes and stores vtable image`+0x4a8` | I |
| `0x70014cbb4c` | allocates `0x838` bytes, memsets `0x830` at +8, installs vtable | I |
| `0x70014cbcc4` | constructor: vtable `+0x518`, zeroes members `+0x10` to `+0x98` | I |
| `0x70014cbd00` | vtable slot 2: combines `f_700092ce50` results for +8, `+0x20`, `+0x38` | I |
| `0x70014cbdbc` | vtable slot 3: writes members +8, `+0x20`, `+0x38` via `f_700092ae20` | I |
| `0x70014cbe90` | constructor: vtable `+0x548`, zeroes members `+0x10` to `+0x88` | I |
| `0x70014cbf88` | stream read: needs 2 bytes left at `x0+0x8`, else returns 0 | I |
| `0x70014cc0b8` | stream read of one byte: checks remaining, writes 2 bytes to `x1` | I |
| `0x70014cc120` | stream read loop via `f_7000a077f0`, clears byte `+0x8` when empty | I |
| `0x70014cc308` | constructor: vtable `+0x5b0`, zeroes members `+0x10` to `+0x35` | I |
| `0x70014cc3d8` | vtable slot 4: writes members +8 and `+0x20` via `f_700092ae20` | I |
| `0x70014cc4dc` | constructor: vtable `+0x5e8`, zeroes members +8 to `+0x50` | I |
| `0x70014cc5f8` | constructor: flag `+0x8`=1, vtable `+0x110`, then calls `f_70014cbcc4` | I |
| `0x70014cc820` | walks `0x90`-byte-stride array from `x1`, calling `f_70014cce90` per element | I |
| `0x70014ccd40` | destructor slot 0: vtable `+0x110`, frees member when flag `+0xe0` set | I |
| `0x70014cd084` | vtable slot 2: reads 8-byte token from stream `x1`, then inits members | I |
| `0x70014cd9e8` | vtable slot 2: deserialises object from `x1` via `f_700092ce50` and `f_700092fe24` | I |
| `0x70014ce058` | stream read helper: 8-byte bounds check, advances `+0xc`, returns 1 | I |
| `0x70014ce0b8` | vtable slot 3: serialises object to `x1` via `f_700092ae20` and `f_700092ffac` | I |
| `0x70014ce850` | stream write helper: checks 7 bytes, writes 8 zero bytes at `x1` | I |
| `0x70014ce90c` | constructor: writes id `0x3002` at `+0x10` and `+0x28`, initialises | I |
| `0x70014cf194` | constructor variant: id `0x3002` at `+0x10` and `+0x28`, zeroes `+0x40` | I |
| `0x70014cf830` | constructor variant: id `0x3002` at `+0x10` and `+0x28`, zeroes `+0x40` block | I |
| `0x70014d0084` | constructor variant: id `0x3002` at `+0x10` and `+0x28`, zeroes `+0x70` | I |
| `0x70014d0528` | constructor: vtable `+0x750`, memsets `0x454` bytes, zeroes `+0xe4` | I |
| `0x70014d0684` | vtable slot 2: deserialises object with 4-byte tokens via `f_7000a006f0` | I |
| `0x70014d2334` | vtable slot 3: serialises object with 4-byte tokens via `f_7000a00ea8` | I |
| `0x70014d408c` | constructor: memsets `0x14c` bytes at `+0x1e4`, vtable `+0x758` | I |
| `0x70014d4128` | vtable slot 2: reads members with 4-byte tokens via `f_7000a05914` | I |
| `0x70014d4654` | vtable slot 3: writes members with 4-byte tokens via `f_7000a0609c` | I |
| `0x70014d4c74` | constructor: vtable `+0x740`, memsets `0x18c` bytes at `+0x198` | I |
| `0x70014d4cf4` | vtable slot 2: reads object via `f_7000a01298` and `f_7000a05914` | I |
| `0x70014d5944` | vtable slot 3: writes object via `f_7000a00ea8` and `f_7000a0609c` | I |
| `0x70014d6c18` | constructor: vtable `+0x808`, zeroes members `+0x18` to `+0x68` | I |
| `0x70014d7020` | constructor: zeroes blocks `+0x214`, `+0x2cc`, `+0x300`, `+0x348` | I |
| `0x70014d7180` | vtable slot 2: reads object, tests bit in `+0x8` and value `+0x10` | I |
| `0x70014d7ba0` | vtable slot 3: writes object via `f_700092bc8c`, clears `+0x350` | I |
| `0x70014d86a8` | constructor: vtable `+0x768`, memsets `0x164` bytes at `+0x170` | I |
| `0x70014d870c` | vtable slot 2: reads object with 4-byte tokens via `f_7000a01298` | I |
| `0x70014d92f8` | vtable slot 3: writes object with 4-byte tokens via `f_7000a00ea8` | I |
| `0x70014da248` | constructor: fills float 1.0 into `+0x10` to `+0x40`, vtable `+0x760` | I |
| `0x70014da2f4` | vtable slot 2: reads object via `f_7000a01298`, calls `f_70014da760` | I |
| `0x70014da760` | stream read helper: 8-byte bounds check, advances `+0xc`, returns 1 | I |
| `0x70014da7c0` | vtable slot 3: writes object via `f_700092ae20` and `f_700092ffac` | I |
| `0x70014db790` | constructor: vtable `+0x8c8`, zeroes members `+0x10` to `+0x98` | I |
| `0x70014db7d0` | vtable slot 2: reads object via `f_7000a006f0` and `f_7000a05914` | I |
| `0x70014dbacc` | vtable slot 3: writes object via `f_7000a00ea8`, calls `f_7001541118` | I |
| `0x70014dc120` | destructor slot 0: vtable `+0x750`, frees member `+0x630`, calls `f_7001541118` | I |
| `0x70014dc268` | destructor slot 0: vtable `+0x758`, frees member `+0x238`, calls `f_7001541118` | I |
| `0x70014dc744` | destructor slot 0: vtable `+0x748`, frees member `+0x368`, calls `f_7001541118` | I |
| `0x70014dcdf0` | stream loop: per 4-byte record calls `f_70014dd650` and advances | I |
| `0x70014dcf70` | constructor: vtable `+0x5f0`, stores `x8` at `+0x10`, zeroes `+0x18` to `+0x28` | I |
| `0x70014dcf98` | vtable slot 2: reads 8-byte token then calls `f_70014dd070` | I |
| `0x70014dd070` | deserialises object body, comparing values loaded from `x1+0x10` | I |
| `0x70014dd200` | vtable slot 3: writes 8-byte token then calls `f_70014dd350` | I |
| `0x70014dd350` | serialises object members to stream `x1` via `f_7000011b50` | I |
| `0x70014dd50c` | installs vtable `+0x928`, tail-calls constructors `f_70014dcf70`, `f_70014dcf98`, `f_70014dd200` | I |
| `0x70014dd530` | allocates `0x38` bytes then calls `f_70014dd50c` | I |
| `0x70014dd650` | iterates 8-byte-element vector, calls `f_700047a8fc` and `f_70014dd780` | I |
| `0x70014dd780` | installs vtable `+0x960`, tail-calls `f_70014bdbb8`, `f_70014bdc08`, `f_70014bde34` | I |
| `0x70014dd8c8` | constructor: vtable `+0x9d0`, zeroes members +8 to `+0x40` | I |
| `0x70014dda10` | constructor: vtable `+0xa00`, then walks `0x40`-byte records from `x1` | I |
| `0x70014ddc70` | constructor: vtable `+0xa38`, tail `f_70014dd8c8`, then parses stream | I |
| `0x70014dde34` | constructor: vtable `+0xa70`, zeroes `+0x10` to `+0x28`, tail `f_700092ae20` | I |
| `0x70014de028` | constructor: vtable `+0xaa0`, consumes 4-byte token, tail `f_70014de200` | I |
| `0x70014de200` | walks `0x30`-byte-stride array from `x1` calling `f_70014ded80` | I |
| `0x70014de360` | installs vtable `+0xad8`, tail-calls three member ctors, frees via `f_7001541118` | I |
| `0x70014dec28` | vector or string assignment: memmove plus `f_70000e3894` basic_string helper | C |
| `0x70014df8e0` | computes element index with `0xaaab` magic, walks container, calls `f_70014dfa2c` | I |
| `0x70014dfa2c` | vtable slot 3: compares 16 bytes at `+0x10` via `f_70015351a4` | I |
| `0x70014e0028` | stream read helper: 8-byte bounds check, advances `+0xc`, returns 1 | I |
| `0x70014e00f0` | deserialises a large object from stream `x1`, returns several fields | I |
| `0x70014e0508` | constructor: vtable `+0x708`, flag `+0x8`=0, calls `f_70014cd2a0` on `+0x10` | I |
| `0x70014e08c0` | walks input after stream read, tail-calls `f_70014e0ba0` | I |
| `0x70014e0ba0` | walks list from `x1` calling `f_70014e20a0` per element | I |
| `0x70014e0d10` | calls `f_70014f13c0` on static entries `+0x150` to `+0x1e0` | I |
| `0x70014e0ec8` | allocates `0x1a0` bytes, memsets `0x188` at `+0x18`, calls `f_70014e22a0` | I |
| `0x70014e0f8c` | allocates `0x1a0` bytes, memsets `0x188` at `+0x18`, calls `f_70014e22a0` | I |
| `0x70014e1060` | allocates `0x1a0` bytes, memsets `0x188` at `+0x18`, calls `f_70014e22a0` | I |
| `0x70014e1134` | allocates `0x1a0` bytes, memsets `0x188` at `+0x18`, calls `f_70014e22a0` | I |
| `0x70014e1208` | allocates `0x1a0` bytes, memsets `0x188` at `+0x18`, calls `f_70014e22a0` | I |
| `0x70014e12dc` | allocates `0x20` bytes and stores vtable image`+0xb80` | I |
| `0x70014e1308` | allocates `0xa8` bytes, zeroes members, calls `f_7001538ed8` | I |
| `0x70014e13a4` | allocates `0x20` bytes, stores vtable image`+0xc28`, zeroes `+0x10` | I |
| `0x70014e13d0` | allocates `0x700` bytes, memsets `0x6f8` at +8, calls `f_7000a0031c` | I |
| `0x70014e1480` | allocates `0x20` bytes and stores vtable image`+0xbf0` | I |
| `0x70014e14ac` | allocates `0x80` bytes, zeroes members, calls `f_7001538750` | I |
| `0x70014e151c` | allocates 16 bytes and stores vtable image`+0xcd0` | I |
| `0x70014e1544` | allocates `0x28` bytes, vtable `+0xd08`, zeroes `+0x10` to `+0x20` | I |
| `0x70014e1574` | allocates `0x38` bytes, zeroes fields, vtable image`+0xdc8` | I |
| `0x70014e15c8` | allocates `0x408` bytes then calls `f_70014e0508` | I |
| `0x70014e1db4` | copies basic_string from `x1` using memmove and `f_70000e3894` | C |
| `0x70014e1f00` | vector copy: element count by `0xaaab` magic, memsets, calls `f_7000a1d3d4` | I |
| `0x70014e20a0` | walks vector from `x0`+8, calls `f_70014f4fa4` per element | I |
| `0x70014e22a0` | shared initialiser: zeroes `+0x28` and `+0x38`, calls `f_7001538768`, `f_70008f99a0` | I |
| `0x70014e2400` | checks `f_70015395cc` then reads 16 bytes at `x20+0x48` | I |
| `0x70014e2640` | validates 16-byte block via `f_7001539684` and `f_7001538770` | I |
| `0x70014e2a74` | checks `f_70014e2400` then compares `0x40` bytes at `+0x158` | I |
| `0x70014e2ab8` | checks `f_70014e2640` then handles `0x40` bytes at `+0x158` via `f_700153520c` | I |
| `0x70014e2b00` | reads a member via `f_70014bdc08` then parses the remaining stream | I |
| `0x70014e2db0` | writes member via `f_70014bde34` then copies strings with `f_70014e1db4` | I |
| `0x70014e30d4` | vtable slot 3: reads object, iterates comparing via `f_70015351a4` | I |
| `0x70014e36c8` | vtable slot 4: writes object via `f_70014e2db0` plus per-field writers | I |
| `0x70014e55c0` | reads container from stream then tail-calls `f_70014e5710` | I |
| `0x70014e5710` | iterates `0x4f0`-byte records calling `f_70014e9bf0` and `f_70014e589c` | I |
| `0x70014e589c` | writes record to stream `x1` via `f_700153520c` and `f_7001538770` | I |
| `0x70014e6830` | stream read helper: 8-byte check, calls `f_700092ce50` and `f_7000934ec4` | I |
| `0x70014e690c` | stream write helper: 8-byte check, calls `f_70009350a0` | I |
| `0x70014e6c10` | walks a container calling `f_70014e6830` per element | I |
| `0x70014e6f80` | iterates `0x4f0`-byte records calling `f_70014e9ee0` and `f_70014e690c` | I |
| `0x70014e75d0` | calls `f_70014f13c0` on static entries `+0x218` to `+0x368` | I |
| `0x70014e78d8` | allocates `0x210` bytes, memsets `0x208` at +8, vtable `+0xa48` | I |
| `0x70014e79a8` | allocates `0x238` bytes, memsets `0x230` at +8, vtable `+0xa48` | I |
| `0x70014e7a94` | allocates `0xf8` bytes, zeroes members, calls `f_7001538750` | I |
| `0x70014e7b38` | allocates `0xd8` bytes, zeroes members, calls `f_70014bdbb8` | I |
| `0x70014e7bc8` | allocates `0xe0` bytes, zeroes members, calls `f_70014bdbb8` | I |
| `0x70014e7c58` | allocates `0x130` bytes, memsets `0x128` at +8, vtable `+0xa48` | I |
| `0x70014e7cd4` | allocates `0x130` bytes, memsets `0x128` at +8, zeroes `+0x118` | I |
| `0x70014e7d58` | allocates `0x200` bytes, memsets `0x1f8` at +8, vtable `+0xa48` | I |
| `0x70014e7e30` | allocates `0x58` bytes, zeroes members, calls `f_7001538750` | I |
| `0x70014e7e90` | allocates `0x58` bytes, zeroes members, calls `f_7001538750` | I |
| `0x70014e7ef0` | allocates `0x18` bytes, stores vtable image`+0x1d8` | I |
| `0x70014e7f1c` | allocates 16 bytes and stores vtable image`+0x210` | I |
| `0x70014e7f44` | allocates `0x1e0` bytes, memsets `0x1d8` at +8, calls `f_70014e22a0` | I |
| `0x70014e8004` | allocates 16 bytes and stores vtable image`+0x280` | I |
| `0x70014e802c` | allocates `0x28` bytes, vtable `+0xa10`, calls `f_7001538750` | I |
| `0x70014e8074` | allocates `0x28` bytes, vtable `+0xa18`, calls `f_7001538750` | I |
| `0x70014e80bc` | allocates `0x1a0` bytes, memsets `0x188` at `+0x18`, calls `f_70014e22a0` | I |
| `0x70014e8180` | allocates `0x50` bytes, stores vtable `+0x360`, zeroes members | I |
| `0x70014e81b8` | allocates `0xa0` bytes, zeroes members, calls `f_7001538750` | I |
| `0x70014e8230` | allocates `0x20` bytes, stores vtable `+0xf70`, zeroes `+0x10` | I |
| `0x70014e825c` | allocates `0x1b8` bytes, memsets `0x1b0` at +8, calls `f_70014e22a0` | I |
| `0x70014e8320` | allocates 8 bytes and stores vtable image`+0x18` | I |
| `0x70014e8348` | allocates `0x20` bytes, stores base`+0x50` table pointer at `+0x0` | I |
| `0x70014e8374` | allocates `0x28` bytes, stores table pointer loaded from `+0xaf0`, calls `f_7001538750` | I |
| `0x70014e83b8` | allocates `0x10` bytes, stores base`+0xc0` table pointer at `+0x0` | I |
| `0x70014e83e0` | allocates `0x1b8` bytes, memsets `0x1b0`, builds sub-objects, calls `f_70014e22a0` | I |
| `0x70014e84a4` | allocates 8 bytes, stores base`+0x130` table pointer at `+0x0` | I |
| `0x70014e9bf0` | copies an 8-byte-element container, calls basic_string and vector helpers | I |
| `0x70014e9ee0` | copies a 16-byte-element container, calls basic_string then tails `f_70014ea29c` | I |
| `0x70014ea29c` | bounds-checks the record buffer and advances the `+0xc` read cursor by 4 | I |
| `0x70014ea324` | reads an 8-byte value after the bounds check, advancing the `+0xc` cursor | I |
| `0x70014ea89c` | reads three fields with `f_70014ebc28`, aborting when one read fails | I |
| `0x70014ead74` | validates and reads a field via `f_70014ebd18`, then calls `f_7000a00ea8` | I |
| `0x70014eb6c0` | registers ID/name/handler entries by repeated `f_70014f13c0` calls | I |
| `0x70014eb7d0` | allocates `0x18` bytes, stores base`+0x398` table pointer at `+0x0` | I |
| `0x70014eb7fc` | allocates `0x38` bytes, zeroes `+0x10`..`+0x30`, stores base`+0x3d0` pointer | I |
| `0x70014eb830` | allocates `0x38` bytes, zeroes `+0x10`..`+0x30`, stores base`+0x408` pointer | I |
| `0x70014eb864` | allocates `0xf0` bytes and zeroes every field before storing a table pointer | I |
| `0x70014eb8c8` | allocates `0x18` bytes, stores base`+0x478` table pointer at `+0x0` | I |
| `0x70014eb8f4` | allocates `0x18` bytes, stores base`+0x528` table pointer at `+0x0` | I |
| `0x70014eb920` | allocates `0x18` bytes, stores base`+0x560` table pointer at `+0x0` | I |
| `0x70014eb94c` | allocates `0x20` bytes, zeroes `+0x10`, stores base`+0x4b0` table pointer | I |
| `0x70014eb978` | allocates `0x18` bytes, stores base`+0x4e8` table pointer at `+0x0` | I |
| `0x70014ebc28` | bounds-checks then advances the `+0xc` cursor by 4, returning success | I |
| `0x70014ebd18` | validates the record buffer then advances the `+0xc` cursor, returning a flag | I |
| `0x70014ec150` | reads an 8-byte value after the bounds check, advancing the `+0xc` cursor | I |
| `0x70014ec6c8` | reads three fields with `f_70014ebc28`, aborting when one read fails | I |
| `0x70014ecba0` | validates and reads a field via `f_70014ebd18`, then calls `f_7000a00ea8` | I |
| `0x70014ed4f0` | registers entries from the `+0x418` and `+0xda8` tables via `f_70014f13c0` | I |
| `0x70014ed600` | allocates `0x18` bytes, stores base`+0x520` table pointer at `+0x0` | I |
| `0x70014ed62c` | allocates `0x38` bytes, zeroes `+0x10`..`+0x30`, stores base`+0x558` pointer | I |
| `0x70014ed660` | allocates `0x38` bytes, zeroes `+0x10`..`+0x30`, stores base`+0x590` pointer | I |
| `0x70014ed694` | allocates `0xf0` bytes and zeroes every field before storing a table pointer | I |
| `0x70014ed6f8` | allocates `0x18` bytes, stores base`+0x600` table pointer at `+0x0` | I |
| `0x70014ed724` | allocates `0x18` bytes, stores base`+0x100` table pointer at `+0x0` | I |
| `0x70014ed750` | allocates `0x18` bytes, stores base`+0x138` table pointer at `+0x0` | I |
| `0x70014ed77c` | allocates `0x20` bytes, zeroes `+0x10`, stores base`+0x638` table pointer | I |
| `0x70014ed7a8` | allocates `0x18` bytes, stores base`+0x670` table pointer at `+0x0` | I |
| `0x70014f0340` | registers many ID/handler entries via `f_70014f13c0` from tables `+0x3a0`..`+0x558` | I |
| `0x70014f062c` | allocates `0x10` bytes, stores base`+0x6a8` table pointer at `+0x0` | I |
| `0x70014f0654` | allocates `0x10` bytes, stores base`+0x6e0` table pointer at `+0x0` | I |
| `0x70014f067c` | allocates `0x40` bytes, zeroes `+0x10`..`+0x30`, stores base`+0x718` pointer | I |
| `0x70014f06b0` | allocates `0x10` bytes, stores base`+0x750` table pointer at `+0x0` | I |
| `0x70014f06d8` | allocates `0x10` bytes, stores base`+0x788` table pointer at `+0x0` | I |
| `0x70014f0700` | allocates `0x10` bytes, stores base`+0x7c0` table pointer at `+0x0` | I |
| `0x70014f0728` | allocates `0x10` bytes, stores base`+0x7f8` table pointer at `+0x0` | I |
| `0x70014f0750` | allocates `0x10` bytes, stores base`+0x830` table pointer at `+0x0` | I |
| `0x70014f0778` | allocates `0x10` bytes, stores base`+0x868` table pointer at `+0x0` | I |
| `0x70014f07a0` | allocates `0x10` bytes, stores base`+0x8a0` table pointer at `+0x0` | I |
| `0x70014f07c8` | allocates `0x18` bytes, stores base`+0x8d8` table pointer at `+0x0` | I |
| `0x70014f07f4` | allocates `0x38` bytes, zeroes fields, stores `+0x888` table pointer, calls `f_7001538750` | I |
| `0x70014f083c` | allocates `0x10` bytes, stores base`+0x9b8` table pointer at `+0x0` | I |
| `0x70014f0864` | allocates `0x10` bytes, stores base`+0x980` table pointer at `+0x0` | I |
| `0x70014f088c` | allocates `0x10` bytes, stores base`+0x948` table pointer at `+0x0` | I |
| `0x70014f08b4` | allocates `0x10` bytes, stores base`+0x9f0` table pointer at `+0x0` | I |
| `0x70014f08dc` | allocates `0x10` bytes, stores base`+0xa28` table pointer at `+0x0` | I |
| `0x70014f0904` | allocates `0x98` bytes, zeroes `+0x10`..`+0x80`, stores `+0x968` table pointer | I |
| `0x70014f0950` | allocates `0x10` bytes, stores base`+0xa98` table pointer at `+0x0` | I |
| `0x70014f0978` | allocates `0x30` bytes, zeroes `+0x10` and `+0x20`, stores base`+0xad0` | I |
| `0x70014f09a8` | allocates `0x10` bytes, stores base`+0xb08` table pointer at `+0x0` | I |
| `0x70014f09d0` | allocates `0x10` bytes, stores base`+0xb40` table pointer at `+0x0` | I |
| `0x70014f09f8` | allocates `0x10` bytes, stores base`+0xb78` table pointer at `+0x0` | I |
| `0x70014f0a20` | allocates `0x58` bytes, clears `+0x50` and fields, stores base`+0xbb0` | I |
| `0x70014f0a5c` | allocates `0x10` bytes, stores base`+0xbe8` table pointer at `+0x0` | I |
| `0x70014f0a84` | allocates `0x10` bytes, stores base`+0xc20` table pointer at `+0x0` | I |
| `0x70014f1384` | constructor storing base`+0xb38` pointer, calls `f_7001537c84`, writes self at `-0x8` | I |
| `0x70014f13c0` | locks the `+0x8` mutex and inserts or finds a keyed `0x30`-byte node | C |
| `0x70014f14f0` | locks the mutex and searches the tree map for key `x1` | C |
| `0x70014f1580` | locks, searches the tree map for the key, then unlocks | C |
| `0x70014f1610` | in-place constructor: stores base`+0xc58` table pointer, clears `+0x10`..`+0x78` | I |
| `0x70014f1644` | virtual read: bounds-checks 8 bytes, calls `f_700092ce50` and `f_7000a04da0` | I |
| `0x70014f1738` | virtual write: validates 8 bytes, calls `f_700092ae20` and `f_7000a05170` | I |
| `0x70014f18e4` | stores base`+0x578` pointer, calls `f_7001538750` then `f_70014f1610` | I |
| `0x70014f19e0` | stores base`+0x580` pointer, calls `f_7001538750`, clears `+0x20` and `+0x28` | I |
| `0x70014f1c08` | stores base`+0x588` pointer, calls `f_70014f1610`, clears `+0x88` | I |
| `0x70014f1d74` | in-place constructor: stores base`+0xd30` table pointer, clears byte `+0x8` | I |
| `0x70014f1e2c` | stores base`+0x598` pointer, calls `f_7001538750` and `f_7001538ed8` on `+0x28` | I |
| `0x70014f1f4c` | stores base`+0xbf8` pointer, calls `f_70014bdbb8`, clears `+0x98`..`+0xb0` | I |
| `0x70014f21a8` | stores base`+0xdd8` pointer then tails `f_7001538750` | I |
| `0x70014f222c` | stores base`+0xc00` pointer, calls `f_70014bdbb8` and `f_7001538750` | I |
| `0x70014f2450` | in-place constructor: stores base`+0xe48` pointer, clears `+0x8`..`+0x10` | I |
| `0x70014f260c` | in-place constructor: stores base`+0xeb8` pointer, clears `+0x8`..`+0x28` | I |
| `0x70014f2920` | deserialises a record then calls `f_700094f480`, `f_700153520c`, `f_7001538770` | I |
| `0x70014f2cdc` | in-place constructor: stores base`+0xf98` pointer, clears `+0x10` and `+0x20` | I |
| `0x70014f2ff8` | in-place constructor: stores base`+0xfd0` pointer, clears `+0x10`..`+0x28` | I |
| `0x70014f3380` | registers entries from tables `+0x5c0`..`+0x678` via `f_70014f13c0` | I |
| `0x70014f3554` | allocates `0xa0` bytes and calls `f_70014f18e4` to construct it | I |
| `0x70014f3580` | allocates `0x30` bytes and calls `f_70014f19e0` to construct it | I |
| `0x70014f35ac` | allocates `0x90` bytes and calls `f_70014f1c08` to construct it | I |
| `0x70014f35d8` | allocates `0x10` bytes and calls `f_70014f1d74` to construct it | I |
| `0x70014f3604` | allocates `0x58` bytes and calls `f_70014f1e2c` to construct it | I |
| `0x70014f3630` | allocates `0xb8` bytes and calls `f_70014f1f4c` to construct it | I |
| `0x70014f365c` | allocates `0x20` bytes and calls `f_70014f21a8` to construct it | I |
| `0x70014f3688` | allocates `0xc8` bytes and calls `f_70014f222c` to construct it | I |
| `0x70014f36b4` | allocates `0x18` bytes and calls `f_70014f2450` to construct it | I |
| `0x70014f36e0` | allocates 8 bytes and calls `f_70014f25e8` to construct it | I |
| `0x70014f370c` | allocates `0x30` bytes and calls `f_70014f260c` to construct it | I |
| `0x70014f3738` | allocates `0x10` bytes and calls `f_70014f2a70` to construct it | I |
| `0x70014f3764` | allocates `0x10` bytes and calls `f_70014f2b94` to construct it | I |
| `0x70014f3790` | allocates 8 bytes and calls `f_70014f2cb8` to construct it | I |
| `0x70014f37bc` | allocates `0x28` bytes and calls `f_70014f2cdc` to construct it | I |
| `0x70014f37e8` | allocates `0x30` bytes and calls `f_70014f2ff8` to construct it | I |
| `0x70014f3fcc` | stores base`+0xc98` pointer, calls `f_70014bdbb8`, clears `+0x98` and `+0xa0` | I |
| `0x70014f4370` | converts a source record via `f_7000895ec4`, then calls `f_700092ce50` | I |
| `0x70014f4690` | converts and writes a record via `f_700092ae20` and `f_70008e52b0` | I |
| `0x70014f47d8` | in-place constructor: stores base`+0xa8` table pointer, clears `+0x10` | I |
| `0x70014f4900` | iterates `0xb0`-byte-stride elements calling `f_70014f4db0` | I |
| `0x70014f4a70` | stores base`+0xe0` table pointer then tails `f_70014bdbb8` | I |
| `0x70014f4fa4` | initialises the `+0xa8` and `+0x418` sub-objects, clears `+0x1380` | I |
| `0x70014f5014` | calls six sub-object handlers `f_70014db7d0`..`f_70014d4cf4`, stopping on false | I |
| `0x70014f50c0` | bounds-checks a record then dispatches the virtual call at `+0x10` | I |
| `0x70014f51c4` | calls six sub-object handlers `f_70014dbacc`..`f_70014d5944`, stopping on false | I |
| `0x70014f5270` | iterates `0x70`-byte-stride elements calling `f_70014f75d0` | I |
| `0x70014f53e0` | in-place constructor: stores base`+0x148` pointer, clears `+0x10` and `+0x20` | I |
| `0x70014f572c` | initialises the `+0xa8` and `+0x418` sub-objects, clears `+0x1380` | I |
| `0x70014f57cc` | calls six sub-object handlers, stopping when one returns false | I |
| `0x70014f58d0` | bounds-checks then dispatches the virtual call through the `+0x10` slot | I |
| `0x70014f59e0` | bounds-checks then dispatches the virtual call through the `+0x10` slot | I |
| `0x70014f5af0` | bounds-checks then dispatches the virtual call through the `+0x10` slot | I |
| `0x70014f5bf0` | bounds-checks then dispatches the virtual call through the `+0x10` slot | I |
| `0x70014f5ce4` | calls six sub-object handlers `f_70014dbacc`.., stopping when one fails | I |
| `0x70014f5de0` | iterates `0x108`-byte-stride elements calling `f_70014f77d0` | I |
| `0x70014f5f50` | iterates `0xc8`-byte-stride elements calling `f_70014f7c40` | I |
| `0x70014f60c0` | iterates `0xf0`-byte-stride elements calling `f_70014f8050` | I |
| `0x70014f6220` | iterates `0x80`-byte-stride elements calling `f_70014f8430` | I |
| `0x70014f6370` | in-place constructor: stores base`+0x1a8` pointer, clears `+0x8` | I |
| `0x70014f645c` | stores base`+0x1e0` pointer then tails `f_70014f4fa4` | I |
| `0x70014f6480` | in-place constructor: stores base`+0x218` pointer, clears `+0x8`..`+0x20` | I |
| `0x70014f6630` | iterates the container calling `f_70014f8760` for each element | I |
| `0x70014f67a0` | in-place constructor: stores base`+0x250` pointer, clears `+0x8` | I |
| `0x70014f688c` | stores base`+0x288` pointer then tails `f_70014f572c` | I |
| `0x70014f68b0` | in-place constructor: stores base`+0x2c0` pointer, clears `+0x8`..`+0x20` | I |
| `0x70014f6a60` | constructs the `+0x11e0` and `+0x1350` sub-objects of the object in place | I |
| `0x70014f6d90` | in-place constructor: stores table pointer, initialises `+0x13e0` and `+0x11e0` sub-objects | I |
| `0x70014f75d0` | copies a 16-byte-element vector, calls `f_70014d6c18` and `f_70008f8b80` | I |
| `0x70014f79cc` | copy-constructs a struct, copying its string and vector members | I |
| `0x70014f7e48` | copies the `+0x10` member then calls `f_70014f8050` | I |
| `0x70014f8248` | copies the `+0x20` member with memcpy and memmove | I |
| `0x70014f85e8` | copies the `+0x30` member then calls `f_70014f8958` | I |
| `0x70014f8970` | copies the `+0x48` sub-containers using `f_70008f6f08`..`f_70008f874c` and memmove | I |
| `0x70014f8e9c` | in-place constructor: stores base`+0x2f8` pointer, clears `+0x8` | I |
| `0x70014f8f88` | stores base`+0x330` pointer then tails `f_70014bdbb8` | I |
| `0x70014f8fac` | in-place constructor: stores base`+0x368` pointer, clears byte `+0x8` | I |
| `0x70014f9064` | in-place constructor: stores base`+0x3a0` pointer, clears `+0x8`..`+0x20` | I |
| `0x70014f9240` | iterates `0x110`-byte-stride elements calling `f_70014ff100` | I |
| `0x70014f93a0` | in-place constructor: stores base`+0x3d8` pointer, clears `+0x8` | I |
| `0x70014f948c` | stores base`+0x410` pointer then tails `f_7001501000` | I |
| `0x70014f95dc` | in-place constructor: stores base`+0x448` pointer, clears `+0x8` | I |
| `0x70014f96c8` | stores base`+0x480` pointer then tails `f_7001501000` | I |
| `0x70014f9818` | in-place constructor: stores base`+0x4b8` pointer, clears `+0x8` | I |
| `0x70014f9904` | in-place constructor: stores base`+0x4f0` pointer, clears `+0x8`..`+0x24` | I |
| `0x70014f9b60` | iterates `0x28`-byte-stride elements calling `f_70014ff2f0` | I |
| `0x70014f9cc0` | in-place constructor: stores base`+0x528` pointer, clears `+0x8` and `+0xc` | I |
| `0x70014f9e04` | in-place constructor: stores base`+0x560` pointer, clears `+0x10`..`+0x20`, tails `f_70015003a4` | I |
| `0x70014fa0c4` | in-place constructor: stores base`+0x598` pointer, clears `+0x8`..`+0x20` | I |
| `0x70014fa380` | in-place constructor: stores base`+0x5d0` pointer, clears `+0xf`..`+0x20`, tails `f_70014fffc4` | I |
| `0x70014fa6e8` | in-place constructor: stores base`+0x608` pointer, clears `+0x8` and `+0xc` | I |
| `0x70014fa82c` | in-place constructor: stores base`+0x640` pointer, clears `+0x10`..`+0x20` | I |
| `0x70014fab30` | in-place constructor: stores base`+0x678` pointer, clears `+0x8` and `+0xb` | I |
| `0x70014fad0c` | in-place constructor: stores base`+0x6b0` pointer, clears `+0xf`..`+0x20` | I |
| `0x70014fb06c` | in-place constructor: stores base`+0x6e8` pointer, clears `+0x8` and `+0xc` | I |
| `0x70014fb1b0` | in-place constructor: stores base`+0x720` pointer, clears `+0xc`..`+0x18`, tails `f_70015003a4` | I |
| `0x70014fb42c` | in-place constructor: stores base`+0x758` pointer, clears `+0x8` and `+0xb` | I |
| `0x70014fb608` | in-place constructor: stores base`+0x790` pointer, clears `+0xf`..`+0x20`, tails `f_70014fffc4` | I |
| `0x70014fb970` | in-place constructor: stores base`+0x7c8` pointer, clears `+0x8` and `+0xc` | I |
| `0x70014fbab4` | in-place constructor: stores base`+0x800` pointer, clears `+0xc`..`+0x18`, tails `f_70015003a4` | I |
| `0x70014fbd30` | in-place constructor: stores base`+0x838` pointer, clears `+0x8` and `+0xb` | I |
| `0x70014fbf0c` | in-place constructor: stores base`+0x870` pointer, clears `+0xf`..`+0x20`, tails `f_70014fffc4` | I |
| `0x70014fc274` | in-place constructor: stores base`+0x8a8` pointer, clears `+0x8` and `+0xb` | I |
| `0x70014fc450` | in-place constructor: stores base`+0x8e0` pointer, clears `+0xf`, tails `f_7001513044` | I |
| `0x70014fc6b4` | in-place constructor: stores base`+0x950` pointer, clears `+0x8`..`+0x20` | I |
| `0x70014fc88c` | in-place constructor: stores base`+0x988` pointer, clears `+0x8` | I |
| `0x70014fc978` | in-place constructor: stores base`+0x9c0` pointer, clears `+0x8`..`+0x24` | I |
| `0x70014fcbd0` | iterates `0x28`-byte-stride elements calling `f_70014ff500` | I |
| `0x70014fcea8` | stores base`+0xa30` pointer then tails `f_7001500c78` | I |
| `0x70014fcff8` | stores base`+0xa68` pointer then tails `f_7001501000` | I |
| `0x70014fd01c` | in-place constructor: stores base`+0xaa0` pointer, clears `+0x8`..`+0x18`, tails `f_70015003a4` | I |
| `0x70014fd208` | in-place constructor: stores base`+0xad8` pointer, clears `+0x10`..`+0x18`, tails `f_70014fffc4` | I |
| `0x70014fd490` | registers many entries via `f_70014f13c0` from tables `+0x810`..`+0x9b8` | I |
| `0x70014fd8b0` | allocates `0x10` bytes and calls `f_70014f8e9c` to construct it | I |
| `0x70014fd8dc` | allocates `0x98` bytes and calls `f_70014f8f88` to construct it | I |
| `0x70014fd908` | allocates `0x10` bytes and calls `f_70014f8fac` to construct it | I |
| `0x70014fd934` | allocates `0x28` bytes and calls `f_70014f9064` to construct it | I |
| `0x70014fd960` | allocates `0x10` bytes and calls `f_70014f93a0` to construct it | I |
| `0x70014fd98c` | allocates `0x120` bytes and calls `f_70014f948c` to construct it | I |
| `0x70014fd9b8` | allocates `0x10` bytes and calls `f_70014f95dc` to construct it | I |
| `0x70014fd9e4` | allocates `0x120` bytes and calls `f_70014f96c8` to construct it | I |
| `0x70014fda10` | allocates `0x10` bytes and calls `f_70014f9818` to construct it | I |
| `0x70014fda3c` | allocates `0x28` bytes and calls `f_70014f9904` to construct it | I |
| `0x70014fda68` | allocates `0x10` bytes and calls `f_70014f9cc0` to construct it | I |
| `0x70014fda94` | allocates `0x50` bytes and calls `f_70014f9e04` to construct it | I |
| `0x70014fdac0` | allocates `0x28` bytes and calls `f_70014fa0c4` to construct it | I |
| `0x70014fdaec` | allocates `0x80` bytes and calls `f_70014fa380` to construct it | I |
| `0x70014fdb18` | allocates `0x10` bytes and calls `f_70014fa6e8` to construct it | I |
| `0x70014fdb44` | allocates `0x28` bytes and calls `f_70014fa82c` to construct it | I |
| `0x70014fdb70` | allocates `0x10` bytes and calls `f_70014fab30` to construct it | I |
| `0x70014fdb9c` | allocates `0x28` bytes and calls `f_70014fad0c` to construct it | I |
| `0x70014fdbc8` | allocates `0x10` bytes and calls `f_70014fb06c` to construct it | I |
| `0x70014fdbf4` | allocates `0x48` bytes and calls `f_70014fb1b0` to construct it | I |
| `0x70014fdc20` | allocates `0x10` bytes and calls `f_70014fb42c` to construct it | I |
| `0x70014fdc4c` | allocates `0x80` bytes and calls `f_70014fb608` to construct it | I |
| `0x70014fdc78` | allocates `0x10` bytes and calls `f_70014fb970` to construct it | I |
| `0x70014fdca4` | allocates `0x48` bytes and calls constructor `f_70014fbab4` | I |
| `0x70014fdcd0` | allocates `0x10` bytes and calls constructor `f_70014fbd30` | I |
| `0x70014fdcfc` | allocates `0x80` bytes and calls constructor `f_70014fbf0c` | I |
| `0x70014fdd28` | allocates `0x10` bytes and calls constructor `f_70014fc274` | I |
| `0x70014fdd54` | allocates `0x168` bytes and calls constructor `f_70014fc450` | I |
| `0x70014fdd80` | allocates 8 bytes and calls constructor `f_70014fc690` | I |
| `0x70014fddac` | allocates `0x28` bytes and calls constructor `f_70014fc6b4` | I |
| `0x70014fddd8` | allocates `0x10` bytes and calls constructor `f_70014fc88c` | I |
| `0x70014fde04` | allocates `0x28` bytes and calls constructor `f_70014fc978` | I |
| `0x70014fde30` | allocates `0x10` bytes and calls constructor `f_70014fcd30` | I |
| `0x70014fde5c` | allocates `0x38` bytes and calls constructor `f_70014fcea8` | I |
| `0x70014fde88` | allocates `0x118` bytes and calls constructor `f_70014fcff8` | I |
| `0x70014fdeb4` | allocates `0x48` bytes and calls constructor `f_70014fd01c` | I |
| `0x70014fdee0` | allocates `0x78` bytes, calls `f_70014fd208`; big body follows | I |
| `0x70014ff718` | element constructor: stores vtable, zeroes `+0x8` to `+0x10`, reads source | I |
| `0x70014ff890` | constructor zeroing `+0x8` to `+0x20` then tail `f_70014ffaf0` | I |
| `0x70014ffaf0` | walks element list from `x1`, constructing via `f_7001502040` | I |
| `0x70014ffc50` | constructor: vtable at +0, zeroes `+0x8` through `+0x1c` | I |
| `0x70014fffc4` | constructor: vtable at +0, zeroes `+0x8` through `+0x50` | I |
| `0x70014ffff8` | vtable slot 2: serialises byte `+0x8` into stream buffer | I |

</details>
<details>
<summary><code>0x7001500000</code> – <code>0x700153ffff</code> · 673 functions</summary>

| Address | Role | Tag |
|---|---|---|
| `0x7001500194` | vtable slot 3: deserialises a byte into `+0x8`, forwards `f_70014ce850` | I |
| `0x70015003a4` | constructor: vtable at +0, zeroes `+0x8` through `+0x20` | I |
| `0x70015003c4` | vtable slot 2: writes byte `+0x8`, advances stream by 8 | I |
| `0x70015004c4` | vtable slot 3: reads a byte from stream into `+0x8` | I |
| `0x7001500860` | constructor with vtable then reads serialised value from `x1` | I |
| `0x7001500c78` | constructor: zeroes 2 bytes at `+0x8`, word `+0x20`, sets vtable | I |
| `0x7001500ca0` | vtable slot 2: writes a byte then dispatches a virtual method | I |
| `0x7001500e04` | vtable slot 3: byte into `+0x8`, then vector at `+0x10` | I |
| `0x7001500ea0` | grows vector of `0x30`-byte elements through `f_70015023e0` | I |
| `0x7001501000` | constructor zeroing `0x80` bytes of fields, tail `f_7001500c78` | I |
| `0x7001501074` | vtable slot 2: serialises four fields via `f_7001501260` and `f_7001501360` | I |
| `0x7001501260` | serialises a vector, dispatching a virtual writer per element | I |
| `0x7001501360` | serialises a vector, dispatching a virtual writer per element | I |
| `0x7001501460` | serialises a vector, dispatching a virtual writer per element | I |
| `0x7001501554` | vtable slot 3: deserialises four fields and two vectors | I |
| `0x70015017c0` | grows vector of `0x28`-byte elements through `f_7001502680` | I |
| `0x7001501920` | grows vector of `0x20`-byte elements through `f_7001502950` | I |
| `0x7001502040` | grows an 8-byte-element vector, constructing each by `f_70014ff718` | I |
| `0x7001502230` | grows a 16-byte-element vector through `f_70015006e8` | I |
| `0x70015023e0` | grows a 16-byte-element vector constructed by `f_7001500860` | I |
| `0x7001502680` | grows an 8-byte-element vector constructed by `f_70014ff890` | I |
| `0x7001502b08` | stores two 32-bit arguments at `+0x8` and `+0xc`, sets vtable | I |
| `0x7001502b20` | builds zeroed pair through `f_7001502b08` and returns 8 | I |
| `0x7001502b4c` | serialises the 32-bit field `+0x8`, advancing the stream by 4 | I |
| `0x7001502bd4` | reads a 32-bit value from the stream into `+0x8` | I |
| `0x7001502cb0` | constructor: vtable at +0, zeroes word `+0x8` and byte `+0xc` | I |
| `0x7001502ccc` | constructor storing argument `x1` at `+0x8` and `x2` at `+0xc` | I |
| `0x7001502ce8` | builds a zeroed value through `f_7001502ccc`, returns 6 | I |
| `0x7001502d14` | writes a `0xa5` marker byte and a 4-byte field to stream | I |
| `0x7001502db4` | reads a marker byte from the stream and advances position | I |
| `0x7001502fa0` | grows vector of `0x28`-byte elements through `f_70015034f0` | I |
| `0x70015034a0` | forwards straight to `f_7001541118` and returns | I |
| `0x70015034c4` | forwards to `f_7001541118`, then a large body follows | I |
| `0x7001503894` | destructor: sets vtable then frees member at `+0x18` | I |
| `0x70015038e4` | destructor-like: sets vtable, frees `+0x18` member, calls `f_7001541118` | I |
| `0x7001503958` | vtable slot 3: reads `0x10` bytes at `+0xa0` via `f_70015351a4` | I |
| `0x70015043a0` | runs `f_70014f13c0` over several data-table offset pairs | I |
| `0x7001504494` | allocates `0xb0`-byte object, zeroes fields, calls `f_7001538750` | I |
| `0x700150450c` | allocates `0x10`-byte object and stores vtable at +0 | I |
| `0x7001504534` | allocates `0x98`-byte object, zeroes `+0x10` to `+0x58`, `f_70014bdbb8` | I |
| `0x7001504598` | allocates `0x38`-byte object and zeroes its fields | I |
| `0x70015045cc` | allocates `0x70`-byte object zeroing fields through `+0x68` | I |
| `0x7001504614` | allocates `0x40`-byte object zeroing fields through `+0x38` | I |
| `0x7001504648` | allocates `0x28`-byte object zeroing `+0x10` through `+0x20` | I |
| `0x7001504a90` | constructor then deserialises a value from the stream | I |
| `0x7001504bdc` | constructor zeroing fields, then exchanges data with stream `x1` | I |
| `0x7001504ed8` | constructor: vtable and zeroed `+0x8` through `+0x50`, then body | I |
| `0x70015052d0` | grows vector of `0x30`-byte elements through `f_7001505c60` | I |
| `0x7001505430` | sets vtable, zeroes `+0x10`, then exchanges fields with stream | I |
| `0x7001505648` | sets vtable, zeroes `+0x8` and `+0xc`, forwards `f_7001513044` | I |
| `0x7001505770` | runs `f_70014f13c0` over several data-table offset pairs | I |
| `0x70015057f4` | allocates `0x40` bytes and calls constructor `f_7001504bdc` | I |
| `0x7001505820` | allocates `0x58` bytes and calls constructor `f_7001504ed8` | I |
| `0x700150584c` | allocates `0x18` bytes and calls constructor `f_7001505430` | I |
| `0x7001505878` | allocates `0x160` bytes and calls constructor `f_7001505648` | I |
| `0x70015059e0` | vtable slot 0: destructor releasing member `+0x40` and subobjects | I |
| `0x7001505ef0` | serialises the byte at `+0x8` then tail `f_70015395cc` | I |
| `0x7001505f28` | reads a byte flag from stream into `+0x8`, calls `f_7001539684` | I |
| `0x7001506250` | runs `f_70014f13c0` over several data-table offset pairs | I |
| `0x70015062d4` | allocates `0x98`-byte object, zeroes `+0x10` to `+0x58`, `f_70014bdbb8` | I |
| `0x7001506348` | allocates `0x68`-byte object, zeroes fields, calls `f_7001538750` | I |
| `0x70015063e0` | allocates `0x98`-byte object, zeroes fields, calls `f_70014bdbb8` | I |
| `0x7001506454` | allocates `0x48`-byte object, zeroes `+0x18` to `+0x30` | I |
| `0x7001506618` | constructor then reads a string field from stream via `f_700092ae20` | I |
| `0x7001506780` | constructor storing arguments, zeroing `+0x10` through `+0x1c`, then stream reads | I |
| `0x7001506b0c` | constructor: vtable, zeroed fields, then checks string at `+0x8` | I |
| `0x7001506cac` | constructor: vtable at +0, zeroes `+0x10` through `+0x60` | I |
| `0x7001506da8` | constructor: vtable, byte `+0x18` set to 1, rest zeroed | I |
| `0x7001507130` | constructor: vtable, zeroes `+0x8` through `+0x30`, then stream body | I |
| `0x7001507440` | sets vtable then thunks to `f_70014bdbb8`, `f_70014bdc08`, `f_70014bde34` | I |
| `0x7001507588` | constructor zeroing fields through `+0x40`, then large body | I |
| `0x7001507af0` | grows vector of `0x28`-byte elements through `f_700150e570` | I |
| `0x7001507c50` | sets vtable, zeroes `+0x10`, then stream field loop | I |
| `0x7001507ea0` | constructor zeroing `+0x10` through `+0x40`, then body | I |
| `0x7001508290` | constructor: vtable at +0, zeroes `+0x10`, `+0x18`, byte `+0x20` | I |
| `0x70015082ac` | vtable slot 2: serialises a 4-byte field into the stream | I |
| `0x7001508404` | vtable slot 3: deserialises a 4-byte field into `+0x8` | I |
| `0x7001508698` | sets vtable, calls `f_7001508290`, zeroes `+0x30` | I |
| `0x7001508848` | sets vtable, zeroes `+0x10`, then `f_70014cc120` on `+0x8` | I |
| `0x700150895c` | constructor zeroing `+0x8` through `+0x28`, then stream body | I |
| `0x7001508cfc` | builds `+0x18` subobject then handles `+0x20` via `f_70014cc120` | I |
| `0x7001508fac` | builds subobject at `+0x10`, then `f_70014cc120` on that field | I |
| `0x70015090bc` | constructor then deserialises vector at `+0x10` via `f_70015092c0` | I |
| `0x70015092c0` | grows vector of `0x28`-byte elements through `f_700150e9f0` | I |
| `0x7001509420` | sets vtable, zeroes `+0x10`, then `f_70014cc120` on `+0x8` | I |
| `0x700150953c` | constructor then builds vector at `+0x10` via `f_70015092c0` | I |
| `0x7001509740` | sets vtable, zeroes `+0x10`, then `f_70014cc120` on `+0x8` | I |
| `0x700150985c` | sets vtable then builds object through `f_7001506cac` | I |
| `0x7001509a04` | sets vtable, calls `f_7001506cac`, checks string at `+0x10` | I |
| `0x7001509ae8` | constructor: vtable at +0, zeroes `+0x10` through `+0x30` | I |
| `0x7001509b10` | vtable slot 2: writes a byte then dispatches virtual write per element | I |
| `0x7001509d00` | vtable slot 3: deserialises vector of `0x40`-byte elements via `f_700150ecc0` | I |
| `0x700150a01c` | sets vtable, builds `+0x8` object, forwards to `f_7001509d00` | I |
| `0x700150a114` | sets vtable, builds object then thunks serialise and deserialise | I |
| `0x700150a138` | constructor: vtable at +0, zeroes `+0x10` through `+0x40` | I |
| `0x700150a15c` | vtable slot 2: serialises two 8-byte fields at `+0x8` and `+0x20` | I |
| `0x700150a230` | vtable slot 3: deserialises two 8-byte fields via `f_700092ae20` | I |
| `0x700150a3cc` | sets vtable, calls `f_700150a138`, zeroes `+0x58` | I |
| `0x700150a658` | sets vtable, builds object, thunks both serialise and deserialise | I |
| `0x700150a67c` | constructor then deserialises a length-prefixed array into `+0x10` | I |
| `0x700150a820` | constructor then reads an array element count into `+0x8` | I |
| `0x700150a90c` | constructor: vtable at +0, zeroes `+0x10` through `+0x50` | I |
| `0x700150adb0` | grows vector of `0x38`-byte elements through `f_700150ef60` | I |
| `0x700150af20` | constructor zeroing `+0x10` through `+0x30`, then body | I |
| `0x700150b2dc` | constructor: vtable at +0, zeroes `+0x10`, `+0x18`, `+0x20` | I |
| `0x700150b300` | vtable slot 2: serialises an 8-byte field, tail `f_70014bfed0` | I |
| `0x700150b4dc` | sets vtable, builds object, serialises both 8-byte members | I |
| `0x700150b5a0` | sets vtable, builds object, serialises both 8-byte members | I |
| `0x700150b664` | constructor: sets vtable then reads string at `+0x10` | I |
| `0x700150b774` | constructor building subobjects at `+0x38` and `+0x78` and later fields | I |
| `0x700150b940` | iterates the buffer at `+0x0` using count at `+0x8` | I |
| `0x700150bbf0` | grows vector of `0x30`-byte elements through `f_700150f250` | I |
| `0x700150bd50` | constructor then deserialises fields at `+0x8` through `+0x18` | I |
| `0x700150bf54` | constructor zeroing `+0x8` through `+0x18`, then very large body | I |
| `0x700150d690` | vtable slot 0: destructor releasing member `+0x28` and more | I |
| `0x700150e170` | vtable slot 0: destructor checking byte `+0x120`, freeing `+0x130` | I |
| `0x700150e420` | resizes a 4-byte-element vector, memsetting the new storage | I |
| `0x700150e840` | grows a 32-byte-element vector via `f_7001506780` | I |
| `0x700150e9f0` | grows an 8-byte-element vector with memmove and `f_7001506b0c` | I |
| `0x700150ecc0` | grows a 64-byte-element vector via `f_7001506da8` and `f_7000949578` | I |
| `0x700150ef60` | grows an 8-byte-element vector via `f_7001507130` | I |
| `0x700150f45c` | sets vtable, zeroes byte `+0x8`, forwards to `f_70014bdbb8` | I |
| `0x700150f50c` | constructor: vtable, zeroed fields, then string check at `+0x8` | I |
| `0x700150f670` | constructor: vtable, calls `f_7001538750`, zeroes `+0x20` to `+0x30` | I |
| `0x700150f790` | constructor: vtable, zeroes `+0x10` and `+0x20`, then stream body | I |
| `0x700150f9a8` | constructor: vtable, calls `f_70014bdbb8`, zeroes `+0xa0` | I |
| `0x700150fbf4` | sets vtable then thunks to three helpers on `+0x8` | I |
| `0x700150fc18` | constructor with vtable then checks string at `+0x8` | I |
| `0x700150fd74` | constructor then deserialises vector at `+0x8` via `f_700150fea0` | I |
| `0x700150fea0` | grows vector of `0x28`-byte elements through `f_7001510830` | I |
| `0x7001510000` | runs `f_70014f13c0` over several data-table offset pairs | I |
| `0x7001510110` | allocates `0xa0` bytes and calls constructor `f_700150f45c` | I |
| `0x700151013c` | allocates 8 bytes and calls constructor `f_700150f4e8` | I |
| `0x7001510168` | allocates `0x28` bytes and calls constructor `f_700150f50c` | I |
| `0x7001510194` | allocates `0x38` bytes and calls constructor `f_700150f670` | I |
| `0x70015101c0` | allocates 8 bytes and calls constructor `f_700150f76c` | I |
| `0x70015101ec` | allocates `0x28` bytes and calls constructor `f_700150f790` | I |
| `0x7001510218` | allocates `0xa8` bytes and calls constructor `f_700150f9a8` | I |
| `0x7001510244` | allocates `0x98` bytes and calls constructor `f_700150fbf4` | I |
| `0x7001510270` | allocates `0x20` bytes and calls constructor `f_700150fd74` | I |
| `0x7001510af4` | constructor: vtable at +0, zeroes `+0x10` through `+0x54` | I |
| `0x7001510d50` | constructor: vtable at +0, zeroes `+0x8` through `+0x20` | I |
| `0x7001510d78` | vtable slot 2: serialises byte `+0x8`, forwards `+0x20` to `f_70014ce058` | I |
| `0x7001510e9c` | vtable slot 3: deserialises byte into `+0x8`, forwards `+0x20` to `f_70014ce850` | I |
| `0x7001511068` | constructor: vtable, `f_7001538750`, builds subobject at `+0xa0` | I |
| `0x70015110c8` | vtable slot 2: serialises fields, delegating to `f_70015112d0` and `f_7001510d78` | I |
| `0x70015112d0` | serialises a vector, dispatching a virtual writer per element | I |
| `0x70015113c4` | vtable slot 3: deserialises fields, delegating to `f_70015116e0` | I |
| `0x70015116e0` | grows vector of `0x60`-byte elements through `f_7001512e60` | I |
| `0x7001511840` | constructor: vtable, `f_70014bdbb8`, zeroes `+0x98` and `+0xa0` | I |
| `0x7001511ae0` | constructor then builds vector at `+0x8` via `f_7001511c00` | I |
| `0x7001511c00` | grows vector of `0x18`-byte elements via `f_700094f480` | I |
| `0x7001511e1c` | constructor: vtable, `f_70014bdbb8`, builds subobject at `+0x98` | I |
| `0x7001511e64` | sets vtable, builds base then thunks serialise and deserialise | I |
| `0x7001511e88` | constructor: vtable, `f_70014bdbb8`, builds subobject at `+0x98` | I |
| `0x7001511ed0` | constructor: vtable, base `f_7001513044`, zeroes `+0x158` to `+0x168` | I |
| `0x7001511f90` | constructor: vtable, `f_70014bdbb8`, builds subobject at `+0x98` | I |
| `0x7001511fd8` | sets vtable then checks or reads string at `+0x8` | I |
| `0x7001512010` | constructor: vtable, `f_70014bdbb8`, builds subobject at `+0x98` | I |
| `0x7001512058` | constructor: vtable, `f_7001538750`, builds subobject at `+0x20` | I |
| `0x70015121d0` | constructor: vtable, `f_70014bdbb8`, builds subobject at `+0x98` | I |
| `0x7001512218` | constructor: vtable, `f_7001538750`, zeroes `+0x20` through `+0x38` | I |
| `0x7001512388` | constructor: vtable, `f_70014bdbb8`, builds subobject at `+0x98` | I |
| `0x70015123d0` | constructor: vtable at +0, forwards `f_7001538750` on `+0x8` | I |
| `0x7001513044` | constructor: two vtables, calls `f_7001538ed8`, zeroes `+0x138` | I |
| `0x70015130d4` | vtable slot 2: serialises `0x10` bytes at `+0x48` via `f_70015351a4` | I |
| `0x7001513220` | vtable slot 3: deserialises `0x10` bytes via `f_700153520c` | I |
| `0x70015133f8` | sets vtable, builds base then thunks serialise and deserialise | I |
| `0x700151341c` | constructor: vtable, two `f_7001538750` calls, zeroes `+0x38` | I |
| `0x7001513728` | constructor: vtable, zeroes `+0x8`, `+0x10`, `+0x20`, reads string | I |
| `0x70015137cc` | constructor zeroing fields then calls `f_70014cd2a0` on `+0x48` | I |
| `0x7001513b50` | constructor: vtable at +0, zeroes `+0x10` through `+0x30` | I |
| `0x7001513c00` | constructor zeroing `+0x10` through `+0x60`, then body | I |
| `0x7001513d80` | iterates the buffer at `+0x0` using count at `+0x8` | I |
| `0x70015140a0` | grows vector of `0x38`-byte elements through `f_7001516150` | I |
| `0x7001514388` | constructor: vtable, calls `f_70014c1b74`, builds subobject at `+0x478` | I |
| `0x700151478c` | constructor then reads a 16-bit field into `+0x8` | I |
| `0x7001514894` | constructor zeroing fields through `+0x68`, then body | I |
| `0x7001514cd0` | constructor then deserialises fields at `+0x8` and `+0xc` | I |
| `0x7001514e98` | constructor then reads a byte field into `+0x8` | I |
| `0x7001514f44` | constructs object: vtable at `+0x0`, zeroes `+0x10` and `+0x20` | I |
| `0x70015150ac` | installs vtable, zeroes fields, stores `x1+0xc`, tail `f_7001515280` | I |
| `0x7001515280` | walks `0x28`-byte element list calling `f_7001516500` | I |
| `0x70015153e0` | constructs object: vtable at `+0x0`, zeroes `+0x10`, compares `LD32[x1+0x8]` | I |
| `0x7001516150` | vector helper: counts with >>3 and magic `0x6db7`, calls `f_7000941dcc` | I |
| `0x7001516350` | counts 16-byte-stride elements (>>4) then calls `f_7000943c64` | I |
| `0x7001516500` | compares string and vector members, memmove, returns 0 or 1 | I |
| `0x70015168d0` | services mobile auto-login request: `0x400` buffer, calls `f_700151a70c` | I |
| `0x7001516f30` | RSA encrypt helper: copies vector bytes, tail-calls `f_7001c21520` | I |
| `0x7001517304` | error reporter: `LD32[x0+0x10]` selects `nn::err::ShowError` variant | C |
| `0x7001517344` | initialises error state: `+0x8`=1, zeroes `+0xc`, table at `+0x0` | I |
| `0x7001517374` | destructor: vtable at `+0x0`, releases member at `+0x18` | I |
| `0x70015173d8` | network error handler: `nn::nifm::HandleNetworkRequestErrorResult`, frees `+0x18` | C |
| `0x7001517b08` | parses HTTP status line: checks `LD8[x3+0xc0]`, allocates `0x20` | I |
| `0x7001517bb0` | clamps float to 0..2 range and converts to integer | I |
| `0x7001517c80` | builds HTTP request: zeroes `+0x68`, wires `+0x110`, calls `f_700153c46c` | I |
| `0x7001517fdc` | destructor: frees `+0xa0` and `+0x98`, installs vtable | I |
| `0x7001518060` | copies members at `+0xa8` and `+0xb0`, tail-calls `f_7001a817e0` | I |
| `0x70015182e8` | assigns from `std::string:` short-flag at `x1+0x0`, memmove | I |
| `0x700151854c` | initialises request: `ST16[x19+0x8c]`=`0x101`, `ST32[x19+0x90]`=1, tail `f_700153865c` | I |
| `0x70015185f0` | logs Http Result and advances request state via `f_7001519960` | C |
| `0x7001518730` | locks mutex, issues request via `f_7001517c80`, stores span at `+0x68` | I |
| `0x7001518e40` | polls sockets with select, processes results, tail `f_700151a1c4` | C |
| `0x70015198f0` | logs Http Result under lock, then unlocks | C |
| `0x7001519960` | locks, reads `LD64[x20+0xe0]`, logs Http Result | C |
| `0x7001519ba0` | tests `LD64[x9+0xd8]`, logs Http Result under lock, returns 1 | C |
| `0x7001519e00` | returns 1 when `f_7001a69c5c`(0) is non-zero | I |
| `0x7001519e50` | forwards global `+0x958` object to `f_700154104c` | I |
| `0x7001519e70` | forwards global `+0x958` object to `f_70015410b4` | I |
| `0x7001519ea0` | tail-calls `f_700154102c` on global object at `+0x958` | I |
| `0x7001519ec0` | copies C string into global `+0x958` object with strcpy | I |
| `0x7001519f00` | zero-fills buffer of `x0`*`x1` bytes with memset | I |
| `0x7001519f50` | allocates `0x138`-byte object and constructs it via `f_700151854c` | I |
| `0x700151a084` | returns field from `+0x108+0xe0`, reads `+0x88`, flag at `+0xa0` | I |
| `0x700151a16c` | recursively frees binary tree nodes at `+0x0` and `+0x8` | I |
| `0x700151a1e4` | constructs small object: `ST16[x0]`=0, `ST8[x0+0x28]`=0 | I |
| `0x700151a1f8` | frees owned pointer at `+0x10` when flag bit set | I |
| `0x700151a238` | resets container fields `+0x18` and `+0x28`, tail `f_700151a26c` | I |
| `0x700151a4d4` | appends string values while count at `+0x18` is non-zero | I |
| `0x700151a640` | appends entry for count `+0x18`, increments counter at `+0x24` | I |
| `0x700151a974` | appends entry for count `+0x1c` like `f_700151a640` | I |
| `0x700151ab30` | writes member key from table `+0x578`, formats with snprintf | I |
| `0x700151ad00` | writes member key from table `+0x578`, no extra argument | I |
| `0x700151aed0` | writes member key from table `+0x578` with `x2` value, snprintf | I |
| `0x700151b0a0` | writes member key from table `+0x578`, single value form | I |
| `0x700151b270` | writes list member for key at `+0x28`, calls `f_70004aa610` | I |
| `0x700151b5f8` | writes member key at `+0x28` and copies string value | I |
| `0x700151b7b0` | writes list member with extra arg `x3`, calls `f_70004aa610` | I |
| `0x700151bb48` | writes member key at `+0x28` with `x2` value, snprintf | I |
| `0x700151bd28` | writes member key at `+0x28`, zeroes stack vector, snprintf | I |
| `0x700151bef8` | initialises request object: tables `+0x50`/`+0x60`, `ST16[+0x70]`=`0x101` | I |
| `0x700151bf50` | constructs object at `+0x90`, installs table, tail `f_70014f13c0` | I |
| `0x700151c078` | allocates `0x10`-byte object, installs vtable from `+0xcf0` | I |
| `0x700151c0a0` | allocates `0x10`-byte object, installs vtable from `+0xd28` | I |
| `0x700151c1b0` | deleting destructor: calls `f_700151c0c8` then frees self | I |
| `0x700151c6c4` | stores size at `+0x8` and notifies listener `+0x220` via vtable`+0x10` | I |
| `0x700151c6f4` | releases buffer at `+0x8`, then allocates `0x20` via virtual call | I |
| `0x700151c798` | closes socket at `+0x278`, logs closesocket failure, clears `+0x8` | C |
| `0x700151c83c` | tests session state at `+0x18` via `f_700153b308`, returns 0/1 | I |
| `0x700151c884` | sends game-session request: `LD32[x0+0xc]`, builds at `+0x108` | I |
| `0x700151d50c` | logs no-factory-method error when state `+0x8` differs from 2 | C |
| `0x700151db2c` | creates one of eight sub-objects via jump table `+0xf90` | I |
| `0x700151de50` | copies arguments then forwards to `f_700151db2c` with memcpy | I |
| `0x700151e1b8` | constructs wrapper: table `+0xdd8`, allocates `0x80` bytes at `+0x8` | I |
| `0x700151e1f0` | destructor: table `+0x6c8`, frees member at `+0x8` | I |
| `0x700151e258` | resets sub-object at `+0x8` via `f_70015e32e0`, clears `+0x68` | I |
| `0x700151e288` | forwards member `+0x8` to `f_70015e20a0` as tail call | I |
| `0x700151e298` | calls `f_70015e31f0` with `+0x68` and `+0x8`, returns 1 | I |
| `0x700151e2d0` | constructs wrapper: table `+0xde0`, allocates `0x98` bytes at `+0x8` | I |
| `0x700151e308` | destructor: table `+0x710`, frees member at `+0x8` | I |
| `0x700151e3ec` | constructs wrapper: table `+0xde8`, allocates `0x120` bytes at `+0x8` | I |
| `0x700151e424` | destructor: table `+0x758`, frees member at `+0x8` | I |
| `0x700151e504` | records mode `x1` at `+0x8`, zeroes `+0xc`/`+0x20`, branches on 3 | I |
| `0x700151e690` | walks arrays at `+0x88` and `+0xa8` copying entries to output | I |
| `0x700151ea78` | allocates `0x20`-byte mutex and calls `nn::os::InitializeMutex` | C |
| `0x700151eab8` | destructor: `nn::os::FinalizeMutex` then frees the mutex | C |
| `0x700151eaf0` | deleting destructor: calls `f_700151eab8` then frees self | I |
| `0x700151eb1c` | locks mutex at `+0x8` via `nn::os::LockMutex` | C |
| `0x700151eb24` | unlocks mutex at `+0x8` via `nn::os::UnlockMutex` | C |
| `0x700151eb2c` | tests flag at `+0x400`, allocates via `f_700151eb7c`, returns 1 | I |
| `0x700151eb7c` | initialises object: table `+0x808`, zeroes `+0x10`/`+0x20`/`+0x30` | I |
| `0x700151eba0` | if member `+0x30` set, calls `f_70009d4560` with `+0x10` | I |
| `0x700151ec90` | deleting destructor: calls `f_700151eba0` then frees self | I |
| `0x700151ecc0` | grows vector: reads `+0x10`/`+0x28` spans, writes `+0x30` | I |
| `0x700151ed70` | computes element count from pointers `+0x10` and `+0x28` with masks | I |
| `0x700151ee60` | guards on `+0x30` then clears field `+0x60` of element | I |
| `0x700151f060` | returns 1 if global pointer at `+0x4f8` is non-null | I |
| `0x700151f080` | calls virtual `+0x18` on global `+0x4f8`, then virtual `+0x10` | I |
| `0x700151f0e0` | initialises platform state: table `+0x828`, `ST16[+0xa8]`=0 | I |
| `0x700151f144` | network state machine: switch on `LD32[x0+0x80]`-1, calls nifm APIs | C |
| `0x700151f2e8` | queries `nn::pl::IsRunningOnOunce` and sets state byte `+0x0` | C |
| `0x700151f630` | compares `+0x90` with `+0x98`, stores result, returns 0/1 | I |
| `0x700151f7f0` | constructs session: tables `+0xed0`/`+0x330`, zeroes `+0x298` | I |
| `0x700151f910` | destroys session if `+0x260` set, calls four destructors | I |
| `0x700151fbe0` | releases member `+0x8`, then virtual call through `+0x10` | I |
| `0x700151fcc0` | looks up entry at `+0x70` via `f_70015277b0`, returns found | I |
| `0x700151fcf0` | pushes `x1` onto intrusive list at `+0x260`/`+0x268` | I |
| `0x700151fd28` | destructor: tears down `+0x1b0` then member at `+0x1f8` | I |
| `0x700151fd50` | calls virtual `+0x10` on object at `+0x260` if present | I |
| `0x700151fe00` | returns 0; empty stub with no real body | I |
| `0x7001520060` | destructor helper: table `+0xee0`, frees members `+0x8`/`+0x10` | I |
| `0x7001520130` | copies string/vector container, installs table `+0x1f8`, memmove | I |
| `0x7001520568` | initialises two-field object: table `+0xb20`, zeroes `+0x10` | I |
| `0x7001520580` | destructor: table `+0xb20`, frees member at `+0x8` | I |
| `0x7001520634` | deleting destructor: calls `f_7001520580` then frees self | I |
| `0x7001520660` | allocates `0xb8`-byte store-product entry and appends to vector | I |
| `0x70015206d8` | constructs store product from string `x1`: table `+0x7e0`, memmove | I |
| `0x7001520930` | compares product ids by memcmp over list, magic `0x37a7` | I |
| `0x7001520a60` | compares product id lists with memcmp, returns ordering | I |
| `0x7001520bd0` | compares second product field over list with memcmp | I |
| `0x7001520d40` | returns element count: >>3 times magic `0xe9bd` | I |
| `0x7001520d60` | copies store-product string member, short-string flag at `x1+0x0` | I |
| `0x70015210d4` | initialises object: table `+0xb40`, zeroes `+0x10` | I |
| `0x70015210f0` | destructor: table `+0xb40`, frees member at `+0x8` | I |
| `0x70015211a4` | deleting destructor: calls `f_70015210f0` then frees self | I |
| `0x70015211d0` | bounds-checks index, returns base+index*`0x48` or null | I |
| `0x7001521210` | iterates `0x48`-byte entries backwards reading `LD64[x22]` | I |
| `0x7001521270` | returns entry count: >>3 times magic `0x8e38` | I |
| `0x7001521290` | copies entitlement string member, appends via `f_70000e39f4` | I |
| `0x7001521790` | copies product vector: table `+0x7e0`, memmove strings | I |
| `0x7001521b90` | constructs members at `+0x0`/`+0x30`, stores `x1` at `+0x8` | I |
| `0x7001521c9c` | deleting destructor: calls `f_7001521bec` then frees self | I |
| `0x7001521ddc` | virtual `+0x10` on object at `+0x60`, returns comparison | I |
| `0x7001521f18` | virtual `+0x10` on object at `+0x70`, returns comparison | I |
| `0x7001523690` | replaces substring: memmove and memset over string buffers | I |
| `0x70015238a0` | lazily creates object via `f_70015246ac`, returns bits `+0xe0`/`+0x340` | I |
| `0x7001523998` | sets flag `+0xe1` from `x1`, resets member `+0xe8` and `+0xe0` | I |
| `0x7001523be0` | deleting destructor: frees self via `f_7001541118` | I |
| `0x7001523ca8` | creates accessor at `+0x408` via `f_7001523d40` if absent | I |
| `0x7001523d00` | calls virtual `+0x8` on `+0x408` object then clears pointer | I |
| `0x7001523d40` | initialises shop-service accessor: calls `f_7001523f6c`, allocates `0x18` | C |
| `0x7001524130` | constructs shared owner: sets flag `+0x88+0x10`, `std::locale` refs | C |
| `0x70015244c0` | walks list from `+0x8` releasing nodes, resets `+0x10` | I |
| `0x7001524550` | erases list nodes from `+0x8` and frees them via `f_7001541118` | I |
| `0x7001524610` | locks olAtomic at `+0x48` and drains list head `+0x18` | C |
| `0x70015246a4` | returns 0; empty stub | I |
| `0x70015246ac` | locked lookup in list `+0x18`, returns node field `LD64[x8]` | I |
| `0x7001524700` | locked list update with argument `x1`, unlocks `f_7001537e54` | I |
| `0x70015247b0` | locked list update storing `x1`, unlocks `f_7001537e54` | I |
| `0x7001524860` | locked empty-list test on `+0x18`, returns 1 | I |
| `0x70015248d0` | destroys list nodes at `+0x8` with free, resets `+0x10` | I |
| `0x7001524970` | destroys second list, frees each node, resets `+0x10` | I |
| `0x7001524a10` | allocates `0x20`-byte registry object and inserts via `f_70015251d0` | I |
| `0x7001524c20` | tears down shop accessor: `nn::ec::FinalizeForShopServiceAccessors`, frees members | C |
| `0x7001524f30` | allocates `0x10`-byte object: table `+0xc90`, copies `+0x8` | I |
| `0x700152518c` | allocates `0x20`-byte object: table `+0xcd8`, copies `+0x8` | I |
| `0x70015251e4` | deleting destructor: frees self via `f_7001541118` | I |
| `0x7001525270` | waits for purchase event and pops item info | C |
| `0x700152532c` | initialises event object: `+0x8`=1, `+0x28`=8, table `+0xcc8` | I |
| `0x700152536c` | initialises sub-object: table `+0xd10`, zeroes `+0x10`..`+0x38` | I |
| `0x70015253a0` | list insert/erase helper on span `+0x10`, table `+0xf68` | I |
| `0x7001525464` | deleting destructor: calls `f_70015253a0` then frees self | I |
| `0x70015255f0` | linear search over vector `+0x10`, returns `LD64[x8]` | I |
| `0x7001525640` | assigns vector: compares `+0x10` spans of two objects, copies | I |
| `0x7001525820` | finds entry by memcmp over vector `+0x10`, key `x1`+1 | I |
| `0x7001525924` | initialises sub-object: table `+0xd30`, zeroes `+0x10`..`+0x40` | I |
| `0x700152594c` | releases entry at `+0x28` via `f_70008f5ea0`, table `+0xf70` | I |
| `0x70015259ac` | deleting destructor: calls `f_700152594c` then frees self | I |
| `0x70015259e0` | finds key string in vector `+0x10` via strlen/memcmp, copies | I |
| `0x7001525b44` | parses deeplink URL segments into string fields | I |
| `0x7001525d20` | iterates map entries building strings, sentinel `0xaaaaaaaaaaaaaaaa` | C |
| `0x7001525e80` | loops map entries, sentinel end marker, calls `f_70015264f0` | I |
| `0x70015264f0` | hashes and inserts entry into vector, magic `0xaaab` | I |
| `0x700152666c` | initialises friend entry: table `+0x3d0`, zeroes `+0x10`..`+0xb0` | I |
| `0x70015266e0` | adds buddy entry when flag `+0x410` set, calls `f_700153aa40` | I |
| `0x7001526940` | updates buddy entry when flag `+0x418` set, calls `f_700153aa40` | I |
| `0x7001526b00` | walks buddy list span `+0x28` hashing names into output | I |
| `0x7001526c70` | inserts current-player buddy entry, flag `+0x420`, memcmp names | I |
| `0x7001526fc0` | processes buddy when flag `+0x428` set, calls `f_700153aa40` | I |
| `0x70015271e0` | iterates buddy entries span `+0x28`, rebuilds strings | I |
| `0x70015273a0` | builds buddy string, short/long limit len`+0x10` vs `0x17` | I |
| `0x70015274e8` | returns int from `+0x88` or `+0xc4` chosen by flag `+0xc0` | I |
| `0x7001527504` | formats presence text: selects `+0x90`/`+0xc8` by `+0xc0`, tail `f_7001539c80` | I |
| `0x7001527620` | iterates `0xe8`-byte friend entries, stores count at `+0x20` | I |
| `0x700152768c` | processes friend list: `f_7001520130` then `f_7001527c00`, stores `+0x10` | I |
| `0x7001527730` | sets friend presence: linear search then `f_700152751c` | C |
| `0x70015277b0` | finds `0xe8`-byte entry whose key `+0x8` equals `x1` | I |
| `0x70015277ec` | builds entry string, short-string limit `0x17`, calls `f_70015278f0` | I |
| `0x70015278f0` | compares entry key with string via memcmp and length pair | I |
| `0x7001527a4c` | computes entry count from `+0x8` span with magic `0x34f7` | I |
| `0x7001527c00` | map sort/search over `+0x10`/`+0x48` using tolower comparator | I |
| `0x7001528270` | lowercase key comparison pass over map entries | I |
| `0x7001528590` | second lowercase comparison pass over map entries | I |
| `0x7001528880` | map rebalance/insert: tolower keys, `f_70009a67c0` ordering | I |
| `0x7001528ff0` | rebuilds map from `+0x8`/`+0x18` ranges with tolower compares | I |
| `0x7001529650` | copies map entries folding keys with tolower, `f_70009a67c0` | I |
| `0x7001529bf0` | recursive map node walk merging via `f_7001528880`/`f_700152a470` | I |
| `0x700152a1c0` | relinks map node: copies key at `x1+0x8` and value | I |
| `0x700152a470` | rebalances map after insert with tolower key compare | I |
| `0x700152a910` | rotates map nodes calling `f_700152a470` on children | I |
| `0x700152af30` | erases map range: compare `x2` with 2, tolower keys | I |
| `0x700152b380` | inserts map range: compare `x3` with 2, relinks `+0x8`/`+0x18` | I |
| `0x700152b500` | copies one map node selected by `x2`-1, tolower copy | I |
| `0x700152b650` | map node rotate for `x3` range using tolower compare | I |
| `0x700152b8fc` | tests map emptiness via `f_700152b9a0` on member `+0x8` | I |
| `0x700152b930` | searches vector at `+0x20` for value `x1`, returns found | I |
| `0x700152b9a0` | string-key compare helper: memcmp node key, short/long flag | I |
| `0x700152bab0` | returns 0; empty stub | I |
| `0x700152bab8` | returns 0; empty stub | I |
| `0x700152bac4` | returns 0; empty stub | I |
| `0x700152bacc` | returns constant 0 | I |
| `0x700152bad4` | returns constant 0 | I |
| `0x700152badc` | returns constant 0 | I |
| `0x700152bae4` | stores `x1` at `+0x2a0`, tail-calls `f_7001c21710` | I |
| `0x700152bc00` | checks nickname and network account, returns 1 | C |
| `0x700152bdd0` | waits on system event, drives accessor state machine | I |
| `0x700152c4d8` | allocates `0x70` bytes, builds request, returns 1 | I |
| `0x700152c56c` | dispatches virtual method on object at `+0x60` | I |
| `0x700152c59c` | checks slot `+0x350`, forwards to `f_700152d578` | I |
| `0x700152c670` | if word at `+0x28` is 2, calls `f_700152bc00` | I |
| `0x700152c6d4` | disposes object at `+0x350` after virtual call | I |
| `0x700152c708` | checks object at `+0x360` then calls `f_700152d9c8` | I |
| `0x700152c9c4` | disposes object at `+0x360` and returns 1 | I |
| `0x700152ca80` | sets bit `0x4000000` at `+0x258` when flags set | I |
| `0x700152caf4` | builds key string at `+0x370` and inserts entry | I |
| `0x700152ccfc` | appends string to `+0x380`, sets bit 0x2 at `+0x258` | I |
| `0x700152ce6c` | recursively walks tree comparing stored key bytes | I |
| `0x700152cfd0` | searches string list by memcmp of key | I |
| `0x700152d0e0` | walks linked list to tail then calls `f_70000571c0` | I |
| `0x700152d1c0` | allocates `0x58`-byte node and inserts into list | I |
| `0x700152d444` | builds vtable pair, clears bit `0x10000000` at `+0x258` | I |
| `0x700152d578` | builds `nn::account` async request context | C |
| `0x700152d928` | builds small string and stores flag byte | I |
| `0x700152d9c8` | constructs account async context, tail `f_700152dea0` | C |
| `0x700152dea0` | builds string result object and returns 1 | I |
| `0x700152e100` | initialises functor with argument at `+0x20` | I |
| `0x700152e130` | tests licence bit at `+0x258`, shows licence requirements | C |
| `0x700152e17c` | copies string into object then tail `f_700152e254` | I |
| `0x700152e254` | opens eShop web page via `nn::web::ShowWebPage` | C |
| `0x700152e2bc` | initialises functor header with two pointer args | I |
| `0x700152e2e4` | fills locale then calls `ShowUserDetailInfo` | C |
| `0x700152e364` | copies user id string, tail `f_700152e4b4` | I |
| `0x700152e4b4` | parses user id with strtoull, shows user detail | C |
| `0x700152e56c` | copies second user id string, tail `f_700152e6bc` | I |
| `0x700152e6bc` | parses id with strtoull and shows user detail | C |
| `0x700152e774` | calls `ShowFriendList` on object at `+0x20` | C |
| `0x700152e79c` | builds `FetchCatalog` callback functor, tail `f_700152f564` | I |
| `0x700152f564` | copies browse-store URL then tail `f_700152f634` | I |
| `0x700152f634` | builds product-detail string, tail `f_700152f710` | I |
| `0x700152f710` | switches on type at `+0x38` to show item details | C |
| `0x700152f7b0` | parses item id and shows consumable detail | C |
| `0x700152f8b0` | splits product id list, calls `ShowShopProductDetails` | C |
| `0x700152ff14` | initialises callback functor with argument at `+0x20` | I |
| `0x700152ff3c` | ends free communication, clears bit `0x400` at `+0x258` | C |
| `0x700153002c` | async completion: stores result then posts event | I |
| `0x70015300b8` | async completion: posts result and frees context | I |
| `0x7001530150` | async completion for second request, posts result | I |
| `0x7001530204` | async completion with large copy path, then frees | I |
| `0x7001530d54` | initialises wrapper holding `x1` at `+0x8` | I |
| `0x7001530d74` | destroys wrapper then frees its memory | I |
| `0x7001530dbc` | lazily builds static object, returns pointer at `+0x498` | I |
| `0x7001530e38` | clears two `std::string` objects including long buffers | I |
| `0x7001530e78` | builds four string views from `+0x30` `+0x38` `+0x348` | I |
| `0x7001530ebc` | sets vtable and `+0x28`, dispatches virtual on `+0x30` | I |
| `0x7001530fb0` | forwards object at `+0x38` to `f_7001536284` | I |
| `0x70015310d0` | parses date text with strtol and timegm | C |
| `0x7001531280` | computes elapsed time from network clock, clamped | I |
| `0x7001531340` | initialises SSL context and network session | C |
| `0x7001531560` | releases pool object at `+0x958` | I |
| `0x7001531580` | frees object at `+0x958`, variant chosen by `x1` | I |
| `0x70015315b0` | destroys and frees object at `+0x958` | I |
| `0x7001531990` | finalises SSL context and `OpenSSL` state | C |
| `0x7001531a90` | allocates `0x18` bytes and constructs byte-buffer holder | I |
| `0x7001531ae0` | allocates `0x48` bytes and builds RSA cipher blob | I |
| `0x7001531b60` | switches on variant 0/1/2 and allocates `0x48` bytes | I |
| `0x7001531c20` | lazily constructs static locked object at `+0x4d8` | I |
| `0x7001531cc0` | forwards server object at `+0x4c0` to `f_7001531ce0` | I |
| `0x7001532220` | forwards second server object at `+0x4c8` to `f_7001531ce0` | I |
| `0x7001532240` | connects certificate downloader server at `+0x4c0` | I |
| `0x70015322e0` | connects second certificate server at `+0x4c8` | I |
| `0x7001532380` | downloads and parses certificate into trust store | C |
| `0x70015325c0` | parses certificate text into DER buffer | I |
| `0x7001532b80` | allocates `0x30`-byte wrapper around handle at `+0x4c0` | I |
| `0x7001532bc0` | allocates `0x30`-byte wrapper around handle at `+0x4c8` | I |
| `0x7001532bf4` | copies key material and calls `OpenSSL` helper | I |
| `0x7001532df8` | zeroes buffer and copies 16-byte id string | I |
| `0x7001532e50` | destroys `OpenSSL` object at `+0x8` and frees it | I |
| `0x7001532f24` | allocates `x2`-byte copy of `x1` into `+0x8` | I |
| `0x7001532f6c` | destructor freeing buffer at `+0x8` | I |
| `0x7001533150` | constructs `0x40`-byte object with null `+0x38` | I |
| `0x7001533188` | destroys object at `+0x38` then tail `f_70015352a0` | I |
| `0x70015333d8` | constructs object with single null `+0x38` pointer | I |
| `0x7001533410` | destroys object at `+0x38`, returns null test | I |
| `0x70015335ac` | copies buffer at `+0x38` into SSL sink | I |
| `0x7001533610` | copies buffer at `+0x38` into second SSL sink | I |
| `0x70015336ec` | initialises SSL handle wrapper with memory pool | I |
| `0x7001533918` | destroys handle at `+0x18` then unlocks | I |
| `0x7001533cdc` | locked write of buffer via `f_700161d880` | I |
| `0x7001533d9c` | locked append of buffer via `f_700161da00` | I |
| `0x7001533e5c` | checks error mask `0x22222222` at `+0x28` then reads | I |
| `0x7001533f4c` | locked read of `x2` bytes via `f_700161dd90` | I |
| `0x700153403c` | updates flag bit `0x10` at `+0x28` after read | I |
| `0x70015341d0` | validates socket handle then sends buffer | I |
| `0x7001534284` | wraps send, stores non-negative result | I |
| `0x70015342b8` | validates socket handle then receives into buffer | I |
| `0x7001534354` | wraps receive, stores non-negative result | I |
| `0x7001534388` | sends NUL-terminated string via `f_70015341d0` | I |
| `0x70015343bc` | returns constant 0 | I |
| `0x70015343c4` | sets socket option after range check on `x1` | I |
| `0x7001534460` | enables socket option and returns 1 | I |
| `0x700153447c` | disables socket option and returns 1 | I |
| `0x7001534498` | destructor freeing object at `+0x10` | I |
| `0x70015344b8` | destructor frees object at `+0x10` then memory | I |
| `0x70015344fc` | tests socket validity flags at `+0x18` and `+0x20` | I |
| `0x700153458c` | validates handle then sends datagram to address | I |
| `0x7001534628` | wraps sendto, stores non-negative result | I |
| `0x700153465c` | receives datagram, copies sender address out | I |
| `0x7001534700` | receives datagram with extra address argument | I |
| `0x70015347bc` | sends NUL-terminated string as datagram | I |
| `0x70015347f0` | returns constant 0 | I |
| `0x70015347f8` | sets datagram socket option after range check | I |
| `0x7001534894` | enables datagram socket option, returns 1 | I |
| `0x70015348b0` | disables datagram socket option, returns 1 | I |
| `0x70015348cc` | destructor freeing datagram object at `+0x10` | I |
| `0x7001534920` | destructor frees datagram object then memory | I |
| `0x7001534978` | tests datagram socket state and returns boolean | I |
| `0x7001534ac8` | constructs locked buffer object with vtable `+0xe90` | I |
| `0x7001534b40` | frees buffer at `+0x28` under spinlock | I |
| `0x7001534b98` | destructor: releases buffer then frees object | I |
| `0x7001534bd4` | appends bytes, updates buffer length at `+0x38` | I |
| `0x7001534c40` | ring-buffer write: copies bytes, bumps cursor `+0x3c` | I |
| `0x7001534e88` | appends to ring buffer and updates length | I |
| `0x7001534ee8` | writes `x3` bytes, returns cursor comparison | I |
| `0x7001534f6c` | returns data pointer `+0x10` when buffer non-empty | I |
| `0x7001534fe0` | finds free chunk slot and advances cursor | I |
| `0x70015350c0` | looks up buffer slot by index `+0x38`, cursor `+0x3c` | I |
| `0x7001535120` | searches ring buffer for entry matching `x1-0x10` | I |
| `0x7001535160` | returns entry at current cursor or null | I |
| `0x70015351a4` | appends `x2` bytes, checking capacity at `+0x8` | I |
| `0x700153520c` | appends `x2` bytes with grow-on-overflow check | I |
| `0x700153527c` | initialises list head, vtable `+0x560`, ready flag | I |
| `0x70015352a0` | destroys list at `+0x18`, poisons memory with `0xa5` | I |
| `0x7001535410` | clears then copies items, growing via memcpy | I |
| `0x7001535680` | copies buffer then tail `f_700151dd30` with `x0`=3 | I |
| `0x7001535880` | constructs connection object, zeroes fields `+0x10` to `+0x50` | I |
| `0x7001535988` | allocates `0x20`-byte holder with vtable `+0xd60` | I |
| `0x70015359c0` | moves stored buffer and frees old allocation | I |
| `0x7001535b40` | shifts list elements down with memmove loop | I |
| `0x7001535be0` | destroys connection object at `+0x50` and clears it | I |
| `0x7001535e00` | tears down connection and rebuilds, logging allocation failure | I |
| `0x7001536040` | handles connection states 3 to 5, rebuilding list | I |
| `0x7001536230` | returns whether connection state at `+0x8` is 2 | I |
| `0x7001536260` | returns whether connection state lies in 3 to 5 | I |
| `0x7001536284` | forwards connection at `+0x50` to `f_700151c884` | I |
| `0x7001536304` | forwards connection at `+0x50` to `f_700151d50c` | I |
| `0x7001536328` | destructor freeing the timer object | I |
| `0x7001536510` | initialises timer at `+0x20`, tail `f_7001536c04` | I |
| `0x7001536590` | advances timer and reschedules via `f_7001547420` | I |
| `0x70015366cc` | destructor: destroys timer then frees object | I |
| `0x7001536700` | converts milliseconds to nanoseconds and sleeps | I |
| `0x7001536b48` | allocates `0x30`-byte socket manager clamping socket count | I |
| `0x7001536bc0` | destroys socket manager object and frees it | I |
| `0x7001536bec` | forwards member at `+0x8` to `f_7001536700` | I |
| `0x7001536bf4` | forwards member at `+0x8` to `f_7001536590` | I |
| `0x7001536bfc` | forwards member at `+0x8` to `f_7001536940` | I |
| `0x7001536c04` | recursively frees list nodes, releases object at `+0x38` | I |
| `0x7001536c80` | allocates `0x10`-byte socket entry storing fd at `+0x8` | I |
| `0x7001536e2c` | closes socket then frees its handle object | I |
| `0x7001536e58` | queries local socket name into address struct | C |
| `0x7001537184` | sets socket receive buffer size option `0x1001` | C |
| `0x70015371dc` | sets socket send buffer size option `0x1002` | C |
| `0x7001537c60` | destructor freeing the object itself | I |
| `0x7001537c84` | initialises reference-counted header with vtable `+0x6f0` | I |
| `0x7001537ca0` | spins on lock word at `+0x8` then sleeps | I |
| `0x7001537d40` | acquires atomic lock flag at `+0x8`, asserts on failure | I |
| `0x7001537db0` | waits on lock, stores owner `x1` at `+0x8` | I |
| `0x7001537ea8` | destructor releasing lock then freeing object | I |
| `0x7001537ed4` | destructor freeing the object itself | I |
| `0x7001537ef8` | allocates and initialises socket with host and port | I |
| `0x7001537f64` | stores port and timeout fields then copies host name | I |
| `0x7001538080` | forwards member at `+0x8` to `f_7001538088` | I |
| `0x7001538140` | stops worker thread, destroying it after timeout | C |
| `0x70015381f0` | stops timer thread then releases its object | C |
| `0x70015382c8` | destructor: stops timer thread then frees | I |
| `0x7001538300` | initialises thread-local memory pool for this timer | I |
| `0x70015383a0` | reads wall clock and fills calendar struct | C |
| `0x7001538460` | returns network system clock timestamp | C |
| `0x7001538490` | returns network system clock timestamp, second entry | C |
| `0x70015384c0` | converts network clock to local calendar time | C |
| `0x7001538590` | converts network clock to local calendar time, second form | C |
| `0x700153865c` | stamps current time in microseconds at `+0x8` | C |
| `0x70015386d0` | returns microseconds elapsed since stamp at `+0x8` | C |
| `0x7001538750` | initialises empty `0x18`-byte timestamp holder | I |
| `0x7001538770` | copies at most 16 bytes into fixed 16-byte field | I |
| `0x7001538798` | constructs encoded id from optional source string | I |
| `0x70015387b8` | encodes bytes through lookup table into id text | I |
| `0x7001538964` | extracts id string then encodes via `f_70015387b8` | I |
| `0x7001538cb0` | returns whether either 64-bit id half is non-zero | I |
| `0x7001538cc4` | orders two ids by byte-swapped 64-bit halves | I |
| `0x7001538d10` | compares two 128-bit ids for equality | I |
| `0x7001538d28` | compares two 128-bit ids, returns equal flag | I |
| `0x7001538d68` | stores port in network byte order at `+0x8` | C |
| `0x7001538da0` | clears `0x18`-byte address struct then formats it | I |
| `0x7001538db0` | formats address as ip:port text with sprintf | C |
| `0x7001538ec4` | copies 16-bit port field from source address | I |
| `0x7001538ed0` | returns port number in host byte order | C |
| `0x7001538ed8` | initialises `0x20`-byte address wrapper with vtable `+0x778` | I |
| `0x7001538ef4` | copies address bytes and port from source | I |
| `0x7001538f18` | builds address wrapper from string, tail `f_7001538f40` | I |
| `0x7001538f40` | parses IPv4 text into 16-byte address | C |
| `0x7001539024` | reads word at `+0x8` and byte-swaps it with ntohl | I |
| `0x700153902c` | sets `+0x8` to `x1`, `+0xc` flag, derives word at `+0x18` | I |
| `0x7001539070` | zeroes `0x18` bytes then tail-calls `f_7001539080` | I |
| `0x7001539080` | formats the address at `+0x8` with inet_ntop into `0x80` bytes | C |
| `0x70015391a0` | copies `0x18`-byte struct: 16 bytes at `+0x8`, word `+0x18` | I |
| `0x70015391b4` | deserialises a value from buffer `x1`, advancing cursor `+0xc` | I |
| `0x700153931c` | resolves a host name via `GetHostEntByName` and reports strerror | C |
| `0x7001539440` | allocates `0x20` bytes, constructs sub-objects at +8 and `+0x28` | I |
| `0x7001539538` | copies fields `+0x10`, `+0x20`, `+0x30` with self-assignment guard | I |
| `0x700153955c` | compares the `+0x10` pair and `+0x30`, returns equality | I |
| `0x700153958c` | orders two objects by `+0x10` pair then `+0x30` | I |
| `0x70015395cc` | deserialises a small field from `x1`, advancing `+0xc` | I |
| `0x7001539684` | reads two length-prefixed fields via `f_70015391b4` on `x0`+8 | I |
| `0x7001539714` | releases the object through `f_7001541118` | I |
| `0x7001539740` | modifies a basic_string with memmove and allocator calls | C |
| `0x7001539890` | assigns and concatenates basic_strings, copying via memmove | C |
| `0x7001539cb0` | 16-byte stub with no operations | H |
| `0x7001539cc0` | variadic prologue spilling `x3`-`x7` and V0-V7 to stack | I |
| `0x700153a140` | tests the string flag and uppercases one character with toupper | C |
| `0x700153a190` | unpacks string pointer and length, tail-calls `f_700153a1b0` | I |
| `0x700153a1b0` | scans string bytes against `ASCII` constants `0x41`,`0x4e`,`0x61`,`0x75` | I |
| `0x700153a260` | constructs a string copy of `x0`, allocating via `f_70008e1574` | I |
| `0x700153a5a0` | compares a string with the field at `x1+0xbac` via memcmp | I |
| `0x700153aa40` | branches on provider name via `f_700153a850` (`XBLWEB`), copies string | C |
| `0x700153b110` | returns the this pointer plus `0x4fc` | I |
| `0x700153b120` | grows a container from its `+0x0`/`+0x8` pair via `f_700097e8f0` | I |
| `0x700153b1a4` | constructs members: installs vtable, calls `f_7001537c84` and `f_700153b5f0` | I |
| `0x700153b1e8` | vtable slot 0: installs vtable, destroys `+0x48`, releases | I |
| `0x700153b24c` | locks mutex at +8, calls the `+0x18` handler, unlocks | I |
| `0x700153b2b0` | locks, calls `+0x48` and `+0x18` helpers, returns `+0x30` plus `+0x60` | I |
| `0x700153b308` | vtable slot 3: locks, reads `+0x1c`, calls the `+0x48` helper | I |
| `0x700153b364` | vtable slot 5: locks, tests `+0x60`, dispatches to `+0x18` | I |
| `0x700153b3e8` | vtable slot 6: locks, reads `+0x1c`, copies via `f_700153b89c` | I |
| `0x700153b49c` | vtable slot 7: locks, reads `+0x1c`, copies via `f_700153b95c` | I |
| `0x700153b550` | vtable slot 8: locks, compares `f_700153ba38` result with the argument | I |
| `0x700153b5f0` | constructs: vtable from global`+0x1d0`, zeroes `+0x18` to `+0x28` | I |
| `0x700153b66c` | locks, tests `+0x28`, returns the `f_700154104c` result | I |
| `0x700153b6e4` | locks, copies `+0x28` into `+0x18`, unlocks | I |
| `0x700153b740` | returns field `+0x1c` under the lock | I |
| `0x700153b7c4` | vtable slot 5: locks, memcpy at offset `+0x18`, unlocks | I |
| `0x700153b89c` | vtable slot 6: locks, compares `+0x1c` with length, memcpy | I |
| `0x700153b95c` | vtable slot 7: locks, copies data bounded by `+0x1c` | I |
| `0x700153ba38` | vtable slot 8: locks, compares index `+0x1c`, reads `+0x20` | I |
| `0x700153baac` | constructs: vtable from global`+0x1d8`, zeroes `+0x18` to `+0x30` | I |
| `0x700153bb14` | resets `+0x18` to `+0x28` under lock, returns 1 | I |
| `0x700153bb60` | locks, walks the container at `+0x20` with stride `0x4f0` | I |
| `0x700153bbfc` | vtable slot 3: locks, returns `+0x1c` or field `+0x20`+4 | I |
| `0x700153bc4c` | vtable slot 5: locks, allocates via `f_700154104c`, memcpy data | I |
| `0x700153bd20` | vtable slot 6: locks, null-guards, memcpy from `+0x20` | I |
| `0x700153bdd0` | vtable slot 7: locks, memcpy element of stride `0x4f0` | I |
| `0x700153bee0` | vtable slot 8: locks, scans elements of stride `0x4f0` | I |
| `0x700153c270` | constructs: vtable global`+0x8a0`, capacity `x2` at `+0x10` | I |
| `0x700153c290` | constructs with memset: vtable, length `x1` at `+0x10`, flag `+0x1c` | I |
| `0x700153c2f8` | vtable slot 0: destructor, frees the buffer when `+0x1c` set | I |
| `0x700153c36c` | vtable slot 2: memcpy `x2` bytes bounded by the `+0x10` size | I |
| `0x700153c46c` | constructs: sets `+0x8`=1, `+0x10`=`x3`, copies string, tails `f_700153c544` | I |
| `0x700153c544` | vtable global`+0x1f0`, destroys `+0x28`, stores the new pointer | I |
| `0x700153c5cc` | indexes the `+0x9a8` table by field `+0x3c` and logs Http Result | C |
| `0x700153c710` | constructs an empty list at `+0x20`, tails `f_700151ea78` on `+0x78` | I |
| `0x700153c770` | initialises the `+0x78` sub-object: vtable `+0x1f8`, calls `f_700151eb1c` | I |
| `0x700153d310` | compares `+0x0` with `x2` and works a `0x2600`-byte buffer | I |
| `0x700153d92c` | initialises a container: capacity `0x400` at `+0x8`, stores at `+0x10` | I |
| `0x700153d980` | allocates `x1` elements of `0x14` bytes via `f_7001541064` | I |
| `0x700153d9d4` | vtable slot 0: destructor, frees the buffer at `+0x10` | I |
| `0x700153da6c` | resizes the element array after comparing count `x2` with `0x17` | I |
| `0x700153db70` | indexes the `0x14`-stride table at `+0x10`, validates kind 1 to 7 | I |
| `0x700153dc50` | looks up a name in the `0x14`-stride table with strncmp | C |
| `0x700153dd5c` | returns whether entry `x1` has kind 2 | I |
| `0x700153dd8c` | reads entry `x1` field `+0xc` from the `0x14`-stride table | I |
| `0x700153ddb4` | returns the entry value or the `+0x8` default | I |
| `0x700153de04` | finds an entry with `f_700153db70` and returns its `+0xc` field | I |
| `0x700153de54` | returns the entry value or the `+0x8` default | I |
| `0x700153dea0` | finds an entry then returns the `+0x8` default | I |
| `0x700153df00` | fills `0x14`-stride table entries from a JSON event list | I |
| `0x700153e25c` | parses entry `x1` as int with strtol and returns it | C |
| `0x700153e2e0` | parses entry `x1` as unsigned with strtoul | C |
| `0x700153e364` | parses entry `x1` as int with strtol | C |
| `0x700153e3e8` | parses entry `x1` as unsigned with strtoul | C |
| `0x700153e46c` | parses entry `x1` as 64-bit int with strtoll | C |
| `0x700153e4f4` | parses entry `x1` as float with strtod | C |
| `0x700153e57c` | parses entry `x1` as double with strtod | C |
| `0x700153e60c` | copies entry `x1` into a basic_string with strlen and memmove | C |
| `0x700153e784` | parses entry `x1` with strtol when its kind is 8 | C |
| `0x700153e7f4` | parses entry `x1` with strtoul when its kind is 8 | C |
| `0x700153e900` | parses JSON into `0x14`-byte table entries, allocating their strings | I |
| `0x700153ee70` | grows a vector of `0x20`-byte elements | C |
| `0x700153f370` | JSON number parsing stage: atof, strtoll, dispatch labels | C |
| `0x700153f8a0` | second number-parsing stage using atof and strtoll | C |
| `0x700153fcb0` | finds a `0x20`-byte node by name with strcmp | C |
| `0x700153fda0` | searches a list comparing keys with strcmp | C |
| `0x700153fe00` | sets vtable global`+0x208`, tests flag `+0x20`, walks `+0x30` | I |
| `0x700153fee0` | sets vtable, tests the `+0x20` flag, releases the object | I |
| `0x700153ffbc` | releases the object via `f_7001541118` | I |

</details>
<details>
<summary><code>0x7001540000</code> – <code>0x700157ffff</code> · 336 functions</summary>

| Address | Role | Tag |
|---|---|---|
| `0x7001540164` | initialises MD5 state: constants `0x67452301` and `0xefcdab89` at `+0x10` | I |
| `0x700154019c` | initialises MD5 state words `+0x10` and `+0x18`, clears `+0x8` | I |
| `0x70015401cc` | frees the MD5 context after `f_70015401c8` | I |
| `0x70015401f0` | MD5 update: hashes `x2` bytes, counter mod 64 at `+0x8` | I |
| `0x70015402f8` | MD5 block compression over the state at `+0x10` and `+0x18` | I |
| `0x7001540d00` | MD5 final: pads `0x80`, appends bit length `0x37`, then hex | I |
| `0x7001540fe4` | copies source `x1` into `+0x28`, zeroes the other fields | I |
| `0x7001541118` | releases a reference, calling the virtual deleter at `+0x18` | I |
| `0x7001541170` | allocates via operator new then initialises with `f_7001540fe4` | C |
| `0x70015411d0` | atomically increments the counter at `+0x8` | I |
| `0x70015411f0` | decrements refcount `+0x8`, calls virtual destructor at zero | I |
| `0x7001541220` | constructs: vtable global`+0xec8`, calls `f_7001538ed8` twice | I |
| `0x70015413c0` | walks the `+0x958` list, detaching nodes into `+0x10` | I |
| `0x7001541450` | walks the `+0x958` list and frees its nodes | I |
| `0x70015414f0` | destroys the object at `+0x508` and clears the slot | I |
| `0x7001541540` | reads a flag via the `+0x508` virtual call and masks the sign | I |
| `0x70015415a0` | forwards to the virtual method at `+0x508` slot `+0x10` | I |
| `0x70015415e0` | dispatches to the `+0x508` virtual method, else tails `f_70000001d0` | I |
| `0x700154167c` | zeroes fields `+0x0` to `+0x40`, fills `0x32` markers at `+0x58` | I |
| `0x70015416cc` | sums counters `+0x58` to `+0x88`, stores float 20.0 at `+0x50` | I |
| `0x7001541770` | constructs: vtable global`+0xff8`, zeroes `+0x30` to `+0x58`, adds `0x3e8` | I |
| `0x70015417d0` | constructor: sets `+0x8`=1, calls `f_700154167c` and `f_7001541540` | I |
| `0x7001541aa8` | vtable global`+0x238`, destroys `+0x108` through a virtual call | I |
| `0x7001541b70` | calls `f_7001541aa8` then releases via `f_7001541118` | I |
| `0x7001541b9c` | stores a pointer at `+0x158`, tests flag bit 5 of `+0x184` | I |
| `0x7001541e8c` | handles RDP secure-channel recv, send and handshake errors | C |
| `0x7001542780` | subtracts `+0x1e8` from the `f_70015386d0` result | I |
| `0x70015427b0` | dispatches RDP packet work to `f_70015429f0` and `f_70015428b0` | I |
| `0x70015428b0` | handles packet flag word `x3` via `f_7001534bc4`/bd4/bcc | I |
| `0x70015429f0` | large RDP handler reading `+0x510` state, calls `f_7001544fa0` | I |
| `0x7001543000` | reads `+0x120` and `+0x128`, calls channel helper `f_70015350c0` | I |
| `0x7001543180` | reads `+0x120`, calls `f_70015350c0` and `f_7001535120` | I |
| `0x70015432e0` | RDP send dispatch: calls `f_70015447c0`, `f_7001544b30`, `f_7001543000` | I |
| `0x7001543560` | sets state `+0x180` to 2, calls the channel helpers | I |
| `0x7001543930` | reads one byte via `f_7001544a00`, dispatches, reads `+0x178` | I |
| `0x7001543d90` | reads a `0xffff` length marker, dispatches via `f_70015452b0` | I |
| `0x7001543ff0` | grows a vector when the `+0x140` span exceeds `0x3fc` | I |
| `0x7001544120` | sends data from `+0x130` using `f_70015350c0` and `f_7001535160` | I |
| `0x7001544234` | writes a `0x14`-byte header from `+0x138` with length at `x1`+2 | I |
| `0x7001544294` | copies header fields into `+0x17c`, calls `f_70015454f0` and `f_7001545840` | I |
| `0x7001544430` | processes the buffer at `+0x130` with `f_70015350c0` and `f_70015454f0` | I |
| `0x70015446b4` | one-shot flag: tests `+0x514`, sets it, returns 2 | I |
| `0x70015446dc` | deserialises a 2-byte value, advancing cursor `+0xc` | I |
| `0x7001544734` | reads a 1-byte value, advances the `+0xc` cursor | I |
| `0x7001544798` | one-shot flag: tests `+0x518`, sets it, returns 4 | I |
| `0x70015447c0` | deserialises a 4-byte value, advancing `+0xc` | I |
| `0x7001544818` | reads a 3-byte value into `x0`, advancing `+0xc` | I |
| `0x70015448a0` | serialises one byte, advancing the `+0xc` cursor | I |
| `0x7001544a00` | reads one byte from stream `x1` into `x0` | I |
| `0x7001544b30` | serialises a counted block with memmove | I |
| `0x7001544d10` | builds a vector from the data in stream `x1` | I |
| `0x7001544fa0` | deserialises a variable-length block from stream `x1` | I |
| `0x70015452b0` | deserialises a length-prefixed block, updates `+0xc` | I |
| `0x70015454f0` | copies vectors: allocates via `f_700154104c`, calls `f_70015457e0` | I |
| `0x70015457e0` | compares the `+0x20` to `+0x28` element range, returns bool | I |
| `0x7001545840` | copies `x1` entries with memcpy using stride from `+0x3c` | I |
| `0x7001545910` | returns whether `x0` is greater than `x1` | I |
| `0x700154591c` | vtable global`+0x230`, clears `+0x20` and the `+0x958` slot | I |
| `0x7001545990` | vtable global`+0x230`, clears `+0x20`, releases the object | I |
| `0x7001545a10` | constructs: two vtables (`+0x240`, `+0xff8`), zeroes `+0x38` | I |
| `0x7001545df0` | sets vtable global`+0x250`, then calls `f_70015460f0` | I |
| `0x7001546234` | forwards member `+0x8d0` to `f_7001536e58` when non-null | I |
| `0x7001546244` | creates a connection, logging 'Attempting to connect to `%s`' | C |
| `0x7001546380` | builds a new RDP connection object via `f_70015417d0` | I |
| `0x7001546600` | disconnects an RDP connection and logs its state | C |
| `0x7001546b84` | releases the object via `f_7001541118` | I |
| `0x7001546ba8` | releases the object via `f_7001541118` | I |
| `0x7001546bcc` | recursively destroys the node tree reachable from `x1` | I |
| `0x7001546cf0` | destroys connection queue entries, calling `f_700153958c` | I |
| `0x7001546e50` | frees a vector of connection entries, calls `f_7001546e34` | I |
| `0x7001547040` | destroys another connection list, calls `f_700153958c` | I |
| `0x7001547190` | walks a list calling `f_700153958c` on each `+0x20` entry | I |
| `0x70015472a0` | copies an address into a socket struct, tails `f_700153791c` | I |
| `0x7001547350` | atomically ORs `x1` into the flags at `+0x18` | I |
| `0x7001547370` | atomically clears the `+0x18` word while it equals `x0` | I |
| `0x70015473ac` | sets retry flags when state `+0x10` is 2 and `x1`&3 | I |
| `0x7001547400` | atomically increments the counter at `+0x50` | I |
| `0x7001547420` | atomically decrements the counter at `+0x50` | I |
| `0x7001547438` | constructs a widget: vtable global`+0x268`, binds `x21` at `+0xb8` | I |
| `0x7001547b00` | handles command `0x41` by calling several f_700151exxx helpers | I |
| `0x700154866c` | vtable slot 0: sets two interface pointers from global`+0xcf0` | I |
| `0x7001548724` | destroys `+0xa0`/`+0xa8`, frees `+0x98` when the `+0x88` flag is set | I |
| `0x7001549060` | byte-swaps 32-bit lanes and XORs the stream into `+0x0` | I |
| `0x70015493a0` | byte-swaps four 32-bit streams and XORs them | I |
| `0x700154a070` | prints an ASN.1 value using format ':?FJbd' | C |
| `0x700154a2f0` | prints an ASN.1 item, falling back to `f_700160b4e0` when null | I |
| `0x700154a3c0` | dispatches to `f_70015496d0` when the ASN.1 type is `0x18` | I |
| `0x700154a3e0` | prints a type`-0x18` ASN.1 value with a string prefix | I |
| `0x700154a450` | formats a timestamp as `%04d`%02d%02d%02d%02d%02dZ | C |
| `0x700154a4e0` | prints a type`-0x18` time, else reports 'Bad time value' | C |
| `0x700154a500` | dispatches to `f_70015496d0` when the ASN.1 type is `0x17` | I |
| `0x700154a970` | copies an ASN.1 object (type at +4, data at +8) via `f_700154a9e0` | I |
| `0x700154ae80` | compares two counted byte strings with memcmp | I |
| `0x700154af20` | calls `OpenSSL` `f_700154b010` and `f_700154ff40`, returns 0 | I |
| `0x700154afa0` | builds and prints an ASN.1 value through `f_700154b010` | I |
| `0x700154c990` | releases an ASN.1 item via `f_7001550030` and clears `+0x8` | I |
| `0x700154ca20` | compares two ASN.1 items by type then content | I |
| `0x700154ca90` | duplicates then frees an ASN.1 item | I |
| `0x700154cb80` | walks a `SEQUENCE` (type `0x10`) via `f_700154cd10` | I |
| `0x700154cdf0` | encodes the item at `+0x8` and rewrites `+0x0`, returns 1 | I |
| `0x700154d6f0` | writes `x1` as 8 big-endian bytes then calls `f_700154a9e0` | I |
| `0x700154d780` | reads an ASN.1 value with `f_700154d3e0` using type 2 | I |
| `0x700154da10` | checks ASN.1 type 0xa (`ENUMERATED`) and size 8 | I |
| `0x700154dd50` | writes an integer as big-endian bytes via `f_700154a9e0` | I |
| `0x700154df80` | copies an ASN.1 string payload (type +0, data `+0x10`) | I |
| `0x700154e3e0` | tests the `x1` sign bit and compares `+0x0` with `x1`>>3 | I |
| `0x700154fa30` | compares two length-prefixed byte strings with memcmp | I |
| `0x700154fa70` | reads `x3+0x20`, checks its `+0x30`, copies with memcpy | I |
| `0x700154fc90` | forwards to `f_700154fcc0` with `x2`=0, also tail-calls it | I |
| `0x700154ff50` | tests flag bit `0x1000` in `[x1]` then calls `f_700154fcc0` | I |
| `0x7001550170` | zero-inits slot then calls `f_70015501c0`, returns slot or 0 | I |
| `0x7001550c50` | null-checks three pointers, reads byte `[x9+0x8]`, copies with memcpy | I |
| `0x7001550e30` | XORs `x1` blocks at `+0x48` into `x0` state and stores back | I |
| `0x7001551270` | XORs `x1` blocks at `+0x40` into `x0` state and stores back | I |
| `0x70015516b0` | byte-swaps eight words, calls `f_7001550e30` and `f_7001551270` | I |
| `0x7001551a10` | copies `0x1048` bytes from `x1+0x91c` then calls `f_7001550e30` | I |
| `0x7001551fc0` | ORs bit into `LD32[x0+0x28]` after long inlined table loop | I |
| `0x7001553cc0` | calls `f_7001553d00` when `x2` non-negative, returns slot if positive | I |
| `0x7001553f00` | calls `f_7001553f40` when `x2` non-negative, returns slot if positive | I |
| `0x7001554570` | clamps two lengths, loops over base `x20+0x744` using `f_7001554160` | I |
| `0x70015545f0` | stores `x3` in a stack slot and passes its address to `f_7001554620` | I |
| `0x70015548f0` | appends a node at the tail of a `+0x40` chain, links `+0x48` | I |
| `0x7001554960` | calls `f_7001554620` with index 7, then reads `+0x2c` | I |
| `0x7001554a00` | iterates nodes through `+0x40`/`+0x50`, calls `f_7001553b30` for each | I |
| `0x7001554b70` | virtual call via `[x0]+0x18`, stores max(result,0) at `[x19]` | I |
| `0x7001554bc0` | stores two pointers at `+0x10` and returns 1 | I |
| `0x7001554bf0` | virtual call via `[x0]+0x28`, stores max(result,0) at `[x19]` | I |
| `0x7001554c40` | stores pointers at `+0x20`, `+0x30` and `+0x38`, returns 1 | I |
| `0x7001554ee0` | reads flag `0x200` and pointer `+0x38`, copies into buffer via memcpy | I |
| `0x7001554fa0` | computes strlen of `x0` then tail-calls `f_7001554da0` | I |
| `0x7001554fe0` | reads flag `0x200` and `+0x38`, copies then calls `f_7001553cb0` | I |
| `0x7001555150` | memset/memmove buffer for input `0x71`, tail `f_7001555400` | I |
| `0x7001555510` | rotates `x0` by 32 and 16 bits while testing zero bytes | I |
| `0x7001555c20` | picks 8 or 0xc from bit 2 of `[x1+0x14]`, then memcpy | I |
| `0x7001555cf0` | bounds-checks index against `+0xc` and `+0x8`, returns element | I |
| `0x7001555d40` | tests `+0xc` > 0 then calls `f_7001555950` with 1 | I |
| `0x7001556040` | converts length with `f_7001555590`, adds 7 and 0xe padding | I |
| `0x70015563f0` | compares `+0x8` with `x1`>>6, sets flag at `+0x10` | I |
| `0x70015566a0` | compares 8-byte words of `x0` and `x1`, returns difference | I |
| `0x7001556700` | scans words of `x1` for a non-zero entry, returns index | I |
| `0x70015568a0` | branches on `x0`<=`0x3bff` and `x1` versus `0xa0`, returns `0x100` | I |
| `0x7001556c30` | sums sizes at +8 and compares with twice `LD32[x3+0x28]` | I |
| `0x7001556d10` | swaps count at `+0x28`, calls `f_7001555cf0` and `f_700164b0d0` | I |
| `0x7001556f00` | lock pair `f_7001557870`/`f_7001557a40` then compares via `f_7001555c20` | I |
| `0x7001556f90` | lock pair, compare `f_7001555c20`, error tail `f_70015c3cd0` | I |
| `0x7001557120` | guard `f_7001555720` then dispatch to `f_7001556b50` | I |
| `0x7001557da0` | large handler calling `f_7001556950`, `f_7001555720` and `f_7001555870` | I |
| `0x7001558780` | guards `f_7001555720`, compares via `f_7001555c20`, then `f_700155f0b0` | I |
| `0x7001558d50` | resolves handle via `f_7001559590`, reads `+0x340` and `+0x348` | I |
| `0x7001558dd0` | checks `f_7001559b90` then `f_7001559590`, reads field `+0x10` | I |
| `0x7001559010` | calls `f_7001558e70`, then `f_7001555fd0` when it returns non-null | I |
| `0x7001559050` | validates via `f_7001559f80` and `f_7001559590`, reads `+0x10` | I |
| `0x70015590f0` | reads count `+0x8` then looks the element up with `f_7001555cf0` | I |
| `0x70015592c0` | locks, compares `x23` with `x24`, calls `f_700155ae50` and `f_700155f6d0` | I |
| `0x70015593b0` | calls `f_700155f6d0` then `f_7001559590` with error `0xe1` | I |
| `0x7001559680` | orchestrates `f_7001555510` and `f_700155f2b0` under lock | I |
| `0x7001559b90` | compares field `+0x10` then merges nodes via `f_7001559e30` | I |
| `0x7001559d20` | orders two nodes by field +8 then merges them | I |
| `0x7001559f80` | compares fields `+0x10` and `+0x8`, merges with `f_7001559e30` | I |
| `0x700155a110` | indexes a limb array by `x23`<<3 after `f_700164b0d0` | I |
| `0x700155a830` | orders `x2`/`x4` then calls `f_700164ac40` and `f_700164ab30` | I |
| `0x700155ae80` | large count arithmetic on +8 fields calling `f_700164b1d0` | I |
| `0x700155bb60` | sets `x1`=2 and `x3`=0, tail-calls itself after `f_700155fbc0` | I |
| `0x700155bf10` | checks `f_700155c540` and `f_7001556990`, then calls `f_70015592c0` | I |
| `0x700155c010` | large body: checks count +8 equals 1, calls `f_700155c540` | I |
| `0x700155ece0` | lock-paired routine calling `f_700155ae50`, `f_700155f6d0` and `f_700155eda0` | I |
| `0x700155f2b0` | rounds `x2` up to a `0x40` multiple then memsets the buffer | I |
| `0x700155f570` | computes `x2`>>6 block count, calls `f_7001555cf0` and `f_7001556940` | I |
| `0x700155f700` | guards size +8 > 0, calls `f_700164c100` and `f_700164bb10` | I |
| `0x700155f8a0` | zeroes bignum `[x0]` then tail-calls `f_700164afd0` | I |
| `0x700155f9a0` | converts number via `f_700164c100`, compares with `f_70015566a0` | I |
| `0x700155fbc0` | tests `x1` against `0x100000001`, calls `f_700155fc90` | I |
| `0x700155fc90` | reads field +8, calls `f_7001555510` then `f_700164adf0` | I |
| `0x7001560680` | tests whether byte `x0` is an `ASCII` digit 0-9 | I |
| `0x70015606a0` | reads `+0x48`/`+0x4c` after `f_700156b6b0`, checks value `0x197` | I |
| `0x7001562550` | frees pointers at +0/+8 then tail-calls `f_7001551fc0` | I |
| `0x7001562b50` | allocates via `f_7001555870` and stores result at `[x19]` | I |
| `0x7001562b80` | frees `[x0]` unless flag bit 0 of `[x1+0x28]` is set | I |
| `0x7001562bc0` | vtable ctor allocating object at `+0x0` via `f_7001555870` | I |
| `0x7001562cf0` | vtable slot 2: `f_7001563710` then length check `f_7001554160` | I |
| `0x7001562d30` | allocates via `f_70015558e0` and stores result at `[x19]` | I |
| `0x7001562d60` | vtable ctor using `f_70015558e0`, also calls `f_7001556b50` | I |
| `0x7001563320` | parses string `x1`, writes parsed count at `+0x10` | I |
| `0x70015634a0` | parses string `x1`, allocates `0x10` bytes via `f_70015932d0` | I |
| `0x7001563ff0` | range-checks `x0-0x2c9` <= `0x15` and indexes table at `+0xb9b` | I |
| `0x7001564690` | initialises sub-objects via `f_7001565920`, `f_7001570480` and `f_700156fef0` | I |
| `0x7001564740` | calls `f_7001566ae0` then inspects fields `+0x750` through `+0x798` | I |
| `0x7001564820` | reads pointer `[x1]` and size +8, calls `f_7001556a50` | I |
| `0x70015655f0` | reads pointer `[x1]` and size +8, uses table `+0x810` | I |
| `0x7001565920` | walks sub-objects at `+0x738`/`+0x750`/`+0x768` via `f_70015562c0` | I |
| `0x7001565a00` | vtable ctor: allocates three objects at `+0x40`/`+0x60`/`+0x68` | I |
| `0x7001565a80` | vtable dtor freeing objects at `+0x40`/`+0x60`/`+0x68` | I |
| `0x7001565ab0` | vtable slot 2: frees `+0x40`/`+0x60`/`+0x68` with `f_7001555730` | I |
| `0x7001565e20` | vtable slot 9: allocates objects at `+0x10`/`+0x18`/`+0x20` | I |
| `0x7001565ea0` | vtable slot 10: frees `+0x10`/`+0x18`/`+0x20` | I |
| `0x7001565ed0` | vtable slot 11: frees `+0x10`/`+0x18`/`+0x20`, clears `+0x28` | I |
| `0x7001566140` | vtable init calling `f_700156c4b0` and `f_700156b590`, tail itself | I |
| `0x7001566540` | vtable slot 2: guard `f_700156c4b0` then tail `f_7001567880` | I |
| `0x70015665e0` | vtable slot 4: lock-wrapped call to `f_7001567880` | I |
| `0x7001566750` | vtable slot 5: twice `f_700156c4b0` then compare via `f_7001556330` | I |
| `0x70015668e0` | vtable slot 6: branches to `f_7001568b70` or `f_70015695d0` on `+0x28` | I |
| `0x7001566ae0` | adds `0x828` to `x0` then runs a 1049-op block | I |
| `0x7001567e90` | large 814-op routine calling `f_7001568b70` and `f_7001567970` | I |
| `0x7001568b70` | iterates entries sized at +8, calls `f_7001555cf0` and `f_7001567970` | I |
| `0x70015690b0` | compares sizes via `f_7001555590`, calls `f_700155e840` and `f_7001568ef0` | I |
| `0x70015695d0` | lock pair then calls `f_70015690b0`, returns its result | I |
| `0x7001569670` | guarded wrapper calling `f_7001555d40`, `f_7001556950` and `f_7001555c20` | I |
| `0x70015697c0` | checks `[x2]`, locks, calls `f_7001569670`, tail `f_700156ab70` | I |
| `0x7001569dd0` | lookup via `f_700156ab70`, stores resulting object at `+0x18` | I |
| `0x700156a110` | uses [`x0`+8] via `f_700156ab70` then `f_7001569f30` | I |
| `0x700156a170` | atomically increments `LD32[x0+0x38]` and returns old value > 0 | I |
| `0x700156a220` | vtable init allocating via `f_7001555870`, calls `f_700156bb00` | I |
| `0x700156a630` | virtual call at `[x0]+0x28` then calls `f_700156b640` | I |
| `0x700156a730` | checks `+0x18` and `+0x20` non-null then tail `f_700156e220` | I |
| `0x700156a760` | reads child at `+0x18` and `+0x20`, calls `f_700156e160` | I |
| `0x700156b640` | tests `f_700156ae20`, `f_700156b1c0` and `f_700156af70` in sequence | I |
| `0x700156b8a0` | reads lengths at `+0x10` and `+0x40`, compares size plus one | I |
| `0x700156ba10` | frees handle at `+0x90` and re-inits via `f_7001557120` | I |
| `0x700156bdc0` | reads vtable field +4 and validates with `f_700156bfb0` | I |
| `0x700156ca90` | checks `x3` and `x4` are not both zero, calls `f_700156c8c0` | I |
| `0x700156cae0` | dispatches through `[x0]+0x188`, calls `f_7001559f80` and `f_700155c540` | I |
| `0x700156d350` | checks vtable field `+0x198`, calls `f_700156b590` and `f_700156c630` | I |
| `0x700156d3e0` | checks vtable field `+0x1a0`, calls `f_700156c540` and `f_700156c630` | I |
| `0x700156ef10` | vtable slot 2: allocates `0x10` bytes, calls `f_700156fde0` | I |
| `0x700156fef0` | calls `f_7001571aa0` on `+0xa50`, then clears `+0x78` | I |
| `0x700156ff30` | vtable dtor: frees `+0x78` and `+0x80`, tail `f_7001571b20` | I |
| `0x700156ff70` | vtable slot 2: frees `+0x78` and `+0x80`, tail `f_7001571b50` | I |
| `0x700156ffb0` | vtable slot 3: frees handles then calls `f_7001571b80` | I |
| `0x7001570480` | copies `+0x88` field and tail-calls `f_7001571b80` | I |
| `0x7001571810` | locks, compares via `f_7001555c20`, calls `f_7001556a20` and `f_7001556950` | I |
| `0x7001571aa0` | vtable ctor allocating objects at `+0x40`/`+0x60`/`+0x68` | I |
| `0x7001571b20` | vtable dtor freeing `+0x40`/`+0x60`/`+0x68` via `f_70015557d0` | I |
| `0x7001571b50` | vtable slot 2 freeing `+0x40`/`+0x60`/`+0x68` via `f_7001555730` | I |
| `0x7001571b80` | compares `+0x40` then `+0x60` fields with `f_7001555c20` | I |
| `0x7001571d90` | vtable slot 5: compares `+0x40` then calls `f_70015576d0` | I |
| `0x70015720e0` | vtable slot 9 ctor allocating at `+0x10`/`+0x18`/`+0x20` | I |
| `0x7001572160` | vtable slot 10 dtor freeing `+0x10`/`+0x18`/`+0x20` | I |
| `0x7001572190` | vtable slot 11: frees `+0x10`/`+0x18`/`+0x20`, clears `+0x28` | I |
| `0x7001572260` | vtable slot 14: calls `f_7001558d50` and `f_70015576d0` | I |
| `0x70015723e0` | vtable slot 15: checks vtable `+0x130`, compares via `f_7001555c20` | I |
| `0x7001572e20` | vtable slot 1: guard `f_700156c4b0` then calls `f_7001559410` | I |
| `0x7001573240` | vtable slot 2: tails `f_7001559e30` or `f_7001555720` | I |
| `0x70015732a0` | vtable slot 4: calls `f_7001559010` then `f_70015562c0` | I |
| `0x7001573580` | vtable slot 5: compares via `f_7001556330`, walks with `f_70015579a0` | I |
| `0x7001574080` | vtable slot 1: clears count `+0x28` after `f_7001559470` | I |
| `0x7001574300` | vtable slot 2: calls `f_7001559470`, `f_7001559410` and `f_7001559270` | I |
| `0x7001575000` | calls `f_70015a88b0`, stores result through pointer at `+0x4c8` | I |
| `0x7001575ed0` | walks list at `+0x550` calling `f_7001575a60` per node | I |
| `0x7001576520` | virtual call through `[x0+0x50]`, then tail `f_7001576ba0` | I |
| `0x70015765b0` | virtual call through `+0x50`, error path via `f_70015932d0` | I |
| `0x70015766c0` | virtual call through `+0x50`, checks result equals 1, calls `f_7001577080` | I |
| `0x7001576830` | compares a name using strlen and strncasecmp | C |
| `0x7001576ba0` | locks via `f_70015ed5d0`, calls `f_70015c2180` and `f_70015c1ac0` | I |
| `0x7001576c40` | compares LD32 keys, calls `f_7001574cc0` and `f_70015942b0` | I |
| `0x7001576df0` | walks `0x14` entries from `x21+0x120`, calls `f_7001576630` | I |
| `0x7001576f10` | name lookup via `f_7001574df0`, raises error `0x124` | I |
| `0x70015770f0` | copies two 32-bit fields from `x5` to `[x0]` and `[x1]` | I |
| `0x7001577140` | subtracts `LD32[x1]` from `LD32[x0]` and returns difference | I |
| `0x7001577980` | compares `+0x28`+8 fields of two objects with `f_7001556330` | I |
| `0x7001577a50` | tail-calls `f_7001577320` with mode 1 on child `+0x28` | I |
| `0x7001577d60` | tail-calls `f_7001577320` with mode 2 on child `+0x28` | I |
| `0x7001577d70` | tail-calls `f_7001578b60` on child at `+0x28` | I |
| `0x7001577d80` | returns length of child +8 via `f_7001555590` | I |
| `0x7001577d90` | tail-calls `f_7001578b90` on child at `+0x28` | I |
| `0x7001577e40` | compares `+0x10` with `+0x470`, tails `f_7001579f40` or `f_700157a070` | I |
| `0x7001577e70` | checks fields +8 and `+0x10` of child at `+0x28` | I |
| `0x7001577ea0` | allocates child at `+0x28` via `f_70015788a0`, then `f_7001577160` | I |
| `0x7001577f00` | compares +8 fields of two children with `f_7001556330` | I |
| `0x7001577fb0` | tail-calls `f_7001577320` with mode 0 on child `+0x28` | I |
| `0x7001577fc0` | tail-calls `f_7001578a50` on child at `+0x28` | I |
| `0x7001578010` | tail-calls `f_7001579440` on child at `+0x28` | I |
| `0x7001578b40` | atomically increments `LD32[x0+0x68]` and derives a 3-bit index | I |
| `0x7001578b90` | reads length of `+0x40` and validates it with `f_70015568a0` | I |
| `0x7001578c20` | frees or replaces pointer at +8 via `f_70015557d0` | I |
| `0x7001578cf0` | replaces pointer at `+0x20` after freeing it with `f_7001555730` | I |
| `0x7001578d60` | memmove/memset then virtual call through `[x2+0x78]+0x10` | I |
| `0x7001578e20` | virtual call through `+0x78`, memmove, tail `f_700155c540` | I |
| `0x70015792f0` | sets bit 0 of `LD32[x0+0x30]` and returns 1 | I |
| `0x7001579310` | frees handle at `+0x38` and returns 1 | I |
| `0x7001579330` | zeroes `[x1]`, probes `f_7001556a20` and `f_7001556a50` | I |
| `0x7001579570` | calls `f_7001579330` then `f_7001555500` and `f_7001556330` | I |
| `0x7001579800` | zeroes `[x2]`, compares then tails `f_7001550170` or `f_700154fc90` | I |
| `0x7001579c90` | resolves an entry, writes pointer to `[x2]` and count to `[x1]` | I |
| `0x7001579d60` | reads selector `+0x10`, calls `f_700159dae0` and `f_70015cabd0` | I |
| `0x7001579e00` | compares two pointers with `f_70015cc110` and `f_700154ca20` | I |
| `0x700157a0f0` | handles mode 0 and 2, allocates via `f_70015788a0` | I |
| `0x700157a180` | lookup via `f_7001579c90` then calls `f_700154ace0` | I |
| `0x700157a280` | mode-2 path reading `[x1]+0x10`, calls `f_700164ab10` | I |
| `0x700157a3c0` | parses via `f_700157a440` then calls `f_7001560200` | I |
| `0x700157a760` | parses via `f_700157a440` then calls `f_700154af20` | I |
| `0x700157a7f0` | memcpy-copies `x1` bytes and calls `f_7001553f00` and `f_7001554a40` | I |
| `0x700157a9b0` | reads `+0x38`, memcpy-copies, calls `f_7001553cc0` and `f_7001554a40` | I |
| `0x700157aaf0` | computes strlen then tail-calls `f_700157a7f0` | I |
| `0x700157ab30` | writes length 0xf, uses `+0x38` buffer via `f_7001553c90` | I |
| `0x700157b2d0` | tail-calls `f_7001554790` on pointer at `+0x40` | I |
| `0x700157c730` | clamps to min(`x0`,`x8`) then calls `f_7001560630` with 4 | I |
| `0x700157c810` | stores one byte at `[x1]` and advances the pointer | I |
| `0x700157c830` | stores a byte-swapped 16-bit value and advances by 2 | I |
| `0x700157c860` | stores a byte-swapped 32-bit value and advances by 4 | I |
| `0x700157c880` | adds `f_700157cba0` result into `LD32[x19]` | I |
| `0x700157c8c0` | adds `f_700157cba0` result into `LD64[x19]` | I |
| `0x700157d2f0` | compares `+0x20` fields of two children, returns equality flag | I |
| `0x700157d320` | tail-calls `f_700157dc50` with mode 1 on child `+0x28` | I |
| `0x700157d6b0` | tail-calls `f_700157dc50` with mode 2 on child `+0x28` | I |
| `0x700157d6c0` | tail-calls `f_700157e400` on child at `+0x28` | I |
| `0x700157d6d0` | tail-calls `f_700157e660` on child at `+0x28` | I |
| `0x700157d6e0` | tail-calls `f_700157e470` on child at `+0x28` | I |
| `0x700157d760` | loads field `+0x28` and tail-calls `f_700157ded0` | I |
| `0x700157d770` | null-checks `+0x8`,`+0x10`,`+0x18` then tests `+0x18` against zero | I |
| `0x700157d7a0` | creates `+0x28` object via `f_700157e170` and fills fields `+0x8`..`+0x18` | I |
| `0x700157d860` | compares field `+0x8` of both objects, then `+0x10`, via `f_7001556330` | I |
| `0x700157d8f0` | forwards `x1+0x28` and zero flag to `f_700157dc50` | I |
| `0x700157da30` | forwards field `+0x28` to `f_700157e330` | I |
| `0x700157da40` | switch on argument 1-7, writes status `0x2a0`, calls `f_700157cda0` | I |
| `0x700157dc40` | forwards field `+0x28` to `f_700157deb0` | I |
| `0x700157e0e0` | creates object at `+0x0` via `f_700157e170` for arg 0, else `f_700157e330` | I |
| `0x700157e400` | reads `+0x10`, computes padded length, calls `f_700154a8e0` with `0x10` | I |
| `0x700157e470` | guards `+0x8` and `+0x10`, joins both results via `f_70015568a0` | I |
| `0x700157e4d0` | builds object: reads input `+0x8`/`+0x10`/`+0x18` and sets fields via `f_70015557d0` | I |
| `0x700157e660` | forwards field `+0x8` to `f_7001555590` | I |
| `0x700157e9a0` | passes value at `x3` and zero flags to `f_700157ecf0` | I |
| `0x700157ecb0` | sets bit 0 of flags at `+0x30`, returns 1 | I |
| `0x700157ecd0` | frees field `+0x38` via `f_70015570c0`, returns 1 | I |
| `0x700157f010` | allocates via `f_7001555870`, initialises fields, calls `f_7001555d40` and `f_7001559f80` | I |
| `0x700157f960` | reads `+0x28` of three objects via `f_700156a620` and `f_700156a6a0` | I |
| `0x700157f9e0` | forwards `+0x28` and flag 1 to `f_7001580980` | I |
| `0x700157fcc0` | forwards `+0x28` and flag 0 to `f_7001580980` | I |
| `0x700157fcd0` | forwards field `+0x28` to `f_70015625a0` | I |
| `0x700157fce0` | calls `f_700156a620` on `+0x28` then tails `f_700156bb10` | I |
| `0x700157fd00` | clamps result of `f_700156bb10` to `0x100`, `0xc0`, `0xff` | I |
| `0x700157fe00` | forwards field `+0x28` to `f_70015620a0` | I |
| `0x700157fe10` | returns 1 when `+0x28` is null, else tests `f_700156a620` result | I |
| `0x700157fe40` | creates `+0x28` via `f_7001569dc0` when `f_700156b640` finds none | I |
| `0x700157fed0` | reads `+0x28` of two objects then calls `f_700156bdc0` | I |
| `0x700157ff30` | forwards `+0x28` and flag 2 to `f_7001580980` | I |
| `0x700157ff40` | vtable slot 0 forwards `+0x28` to `f_7001569e50` | I |

</details>
<details>
<summary><code>0x7001580000</code> – <code>0x70015bffff</code> · 554 functions</summary>

| Address | Role | Tag |
|---|---|---|
| `0x70015808d0` | vtable slot 3 forwards `+0x28` to `f_7001561e60` | I |
| `0x7001580920` | vtable slot 1 forwards `+0x28` to `f_700156a370` | I |
| `0x70015816a0` | returns constant 32 | I |
| `0x70015816b0` | calls `f_70015a07c0` then tails `f_7001581770` | I |
| `0x70015817f0` | guards counter `+0x88`, then copies key via `f_700159cf90` and memcpy | I |
| `0x70015818a0` | initialises crypto context with memset and `f_700159cb60`/`f_700159d4f0` | I |
| `0x7001581ba0` | copies context bytes guarded by `+0x88` counter, using memcpy | I |
| `0x7001581ce0` | clears and copies context buffer with memset and `f_700164ab10` | I |
| `0x7001581e90` | parses two stack words with `f_70015f7ef0` then calls `f_7001582f50` | I |
| `0x7001582040` | compares `0x20`-byte buffers at `+0x28` via `f_7001583460` | I |
| `0x70015820c0` | decodes two stack ints via `f_700157a210` then `f_700154aef0`/`f_7001582f50` | I |
| `0x70015822e0` | maps curve id at `+0x10` to size `0x20`, `0x38` or `0x39` | I |
| `0x7001582310` | maps curve id at `+0x10` to `0xfd`, `0x1c0` or `0x1c8` | I |
| `0x7001582350` | returns `0x80` when curve id `+0x10` is `0x43f` else `0xe0` | I |
| `0x7001582380` | returns constant 1 | I |
| `0x70015825c0` | vtable slot 0 passes key id from `+0x10` to `f_7001582f50` | I |
| `0x70015826d0` | vtable slot 2 copies `0x20`-byte key from `+0x28+0x40` | I |
| `0x70015827a0` | vtable slot 3 copies `0x20`-byte key sized by curve id at `+0x10` | I |
| `0x7001582870` | returns constant `0x40` | I |
| `0x7001582880` | returns 2 and stores 0 when arg is 3, else -2 | I |
| `0x7001582950` | allocates `0x43f` object via `f_70015cabd0` then initialises via `f_7001579c90` | I |
| `0x70015829e0` | returns constant `0x72` | I |
| `0x70015829f0` | vtable slot 1 allocates `0x440` object via `f_70015cabd0` then initialises it | I |
| `0x7001582a80` | forwards argument `x1` with key id from `[x0]` and flag 2 | I |
| `0x7001582ba0` | compares argument 1 with 2 and returns 1 or -2 | I |
| `0x7001582dc0` | when arg is `0x40`, converts key via `f_700159dc10` then calls `f_7001584dc0` | I |
| `0x7001582ee0` | when arg is `0x72`, converts via `f_700159dc10` then calls `f_7001592a20` | I |
| `0x7001583440` | empty stub with one caller, returns immediately | H |
| `0x7001583450` | aborts the process via abort(), never returns | C |
| `0x70015841c0` | parses packed 16/8-bit key fields into stack words, shifts by 24 | I |
| `0x7001584800` | splits input bytes into low and high nibbles in a stack table | I |
| `0x7001584dc0` | decodes a key: checks length/type bytes then converts limbs via `f_700158a610` | I |
| `0x7001589a30` | multiplies field elements with `f_700158b420` using stack temporaries | I |
| `0x700158a270` | mixes 25/26-bit limbs with factor 19, stores at `+0x20` | I |
| `0x700158a610` | serialises limbs to bytes, multiplying by 19 and carrying 25/26 bits | I |
| `0x700158a7a0` | initialises a field element from input bytes, strips sign bit, calls `f_700158b170` | I |
| `0x700158a9a0` | adds field elements limb-wise, writes nine words at `+0x0` | I |
| `0x700158ace0` | subtracts field elements via `f_700158b420`, storing differences at `+0x9c` | I |
| `0x700158b170` | constant-time copies field words selected by a byte mask | I |
| `0x700158b420` | multiplies field limbs by 19/38, reduces, writes `+0x20` | I |
| `0x700158b680` | sums two field elements, memmoves `0x28` bytes, tails `f_700158a270` | I |
| `0x700158b800` | adds field elements and stores 32-bit sums at `+0x94` | I |
| `0x700158bb50` | multiplies big-number limbs with 128-bit products, stores at `+0x10`/`+0x20` | I |
| `0x700158bd60` | point addition: converts operands via `f_7001590070`, calls `f_700158e800` and `f_700158fbe0` | I |
| `0x700158c330` | converts two points via `f_700158fbe0` then compares via `f_70015909e0` | I |
| `0x700158c390` | point arithmetic using table `0x7001dba000+0xd90` and `f_7001591620` | I |
| `0x700158c940` | doubles a point using `f_700158e800` and `f_700158fbe0` | I |
| `0x700158cd70` | copies `0x100`-byte buffer, converts points, clears with `f_700164ab10` | I |
| `0x700158cf70` | builds a point via `f_7001590620` and checks it with `f_700158ff30` | I |
| `0x700158d310` | long point routine calling `f_7001590620` and `f_700158fbe0` repeatedly | I |
| `0x700158e800` | subtracts nine 32-bit limbs, masking with `0x1ffffffc` | I |
| `0x700158ea00` | rebuilds a point, masking a byte with `0xfc` and calling `f_700158c390` | I |
| `0x700158eb70` | large point routine calling `f_700158bd60`, `f_700158c940` and `f_70015907e0` | I |
| `0x700158f770` | doubles a point via `f_700158e800` and `f_700158fbe0`, same as `0x700158c940` | I |
| `0x700158fbe0` | field multiplication: multiplies limb pairs from `+0x0`/`+0x20` and reduces | I |
| `0x700158ff30` | scales field limbs by scalar `x2` with 28-bit carries | I |
| `0x7001590080` | reduces a four-limb value through `f_7001590130` | I |
| `0x7001590130` | carry-propagates 28-bit limbs and stores the result at `+0x38` | I |
| `0x7001590420` | adds two field elements limb-wise into `+0x0` and `+0x20` | I |
| `0x70015905d0` | tests a field element's low bit and returns 0 or -1 | I |
| `0x7001590620` | table-driven limb combination calling `f_7001590420` and `f_7001590130` | I |
| `0x70015907e0` | subtracts two field elements limb-wise, masking with `0x1ffffffc` | I |
| `0x70015909e0` | subtracts two field elements then ORs all limbs to test equality | I |
| `0x7001590a80` | point conversion calling `f_7001590070`, `f_700158fbe0` and `f_7001590130` | I |
| `0x70015911d0` | inverts via two `f_7001591200` calls with exponent table `0x7001dba000+0xf00` | I |
| `0x7001591200` | 64-bit limb arithmetic using `f_70015914a0` with fixed constants | I |
| `0x70015914a0` | subtracts 64-bit limbs with borrow and stores to `x0` | I |
| `0x7001591620` | adds 64-bit limbs with carry and stores to `x0` | I |
| `0x70015916e0` | loads up to eight bytes little-endian into 64-bit words | I |
| `0x7001591c10` | divides byte length by 8 to count limbs then calls `f_70015916e0` | I |
| `0x7001591f40` | writes 64-bit limbs as little-endian bytes at `x0` | I |
| `0x7001592180` | copies five 64-bit words from `x1` to `x0` unless bit 0 set | I |
| `0x70015922b0` | creates a provider method: allocates via `f_70015945f0`, names it, registers via `f_7001594670` | I |
| `0x7001592a20` | reorders arguments into `f_70015927c0` and returns true unless it returns -1 | I |
| `0x7001592a80` | raises a provider error via `f_7001576910` when field `+0x20` is null | I |
| `0x7001592ad0` | raises the same `+0x20` null error with argument 1 | I |
| `0x7001592b40` | raises a provider error via `f_7001576910` when field `+0x18` is null | I |
| `0x7001592b90` | raises the `+0x18` null error with argument 1 | I |
| `0x7001592c00` | raises a provider error via `f_7001576910` when field `+0x28` is null | I |
| `0x7001592c50` | raises the `+0x28` null error with argument 1 | I |
| `0x7001592cc0` | calls function pointer at `+0x48`, raises error when result is 0 | I |
| `0x7001592d50` | calls function pointer at `+0x48` and raises an error on failure | I |
| `0x7001592e60` | calls function pointer `+0x48` then `f_70015a24e0` with a 4-aligned size | I |
| `0x70015931c0` | creates global table at `0x70045c05b8` with callbacks `0x70015944a0` and `0x70015944f0` | I |
| `0x7001593260` | walks a global table under lock, calling a callback per entry | I |
| `0x7001593b00` | locks table `0x70045c05a4` and looks up an entry | I |
| `0x7001593ba0` | locks table `0x70045c05a4`, looks up an entry, reports errors | I |
| `0x7001593c80` | locks global at `0x70045c05a0`, calls `f_7001593cd0`, then unlocks | I |
| `0x7001594000` | initialises the global lock object at `0x70045c0598` | I |
| `0x7001594040` | saves vector registers then calls `f_70015940c0` | I |
| `0x7001594260` | sets flag 1 in the thread-local error state entry at `+0x240` | I |
| `0x70015943e0` | scans up to 15 thread-local error entries and sets a flag | I |
| `0x7001594450` | sets an error-state bit derived from the argument (0 or 2) | I |
| `0x70015944a0` | hashes a 64-bit value with shifts and a large multiplier | I |
| `0x70015944f0` | compares two 64-bit values, returning -1, 0 or 1 | I |
| `0x7001594640` | calls `f_7001594510` then tails `f_7001594670` with zero | I |
| `0x7001594b30` | calls `f_7001594510` then tails `f_7001594b60` | I |
| `0x7001594eb0` | calls function pointer at `+0x40` and raises error on failure | I |
| `0x7001594f40` | calls function pointer at `+0x40` then raises error via `f_7001576910` | I |
| `0x7001595060` | returns pointer to static descriptor at `0x700220b9e8` | I |
| `0x7001595070` | returns pointer to static descriptor at `0x700220ba40` | I |
| `0x7001595080` | returns pointer to static descriptor at `0x700220ba98` | I |
| `0x7001595090` | returns pointer to static descriptor at `0x700220baf0` | I |
| `0x70015950a0` | returns pointer to static descriptor at `0x700220bb48` | I |
| `0x70015950b0` | returns pointer to static descriptor at `0x700220bba0` | I |
| `0x70015950c0` | returns pointer to static descriptor at `0x700220bbf8` | I |
| `0x70015950d0` | returns pointer to static descriptor at `0x700220bc50` | I |
| `0x70015950e0` | returns pointer to static descriptor at `0x700220bca8` | I |
| `0x70015950f0` | returns pointer to static descriptor at `0x700220bd00` | I |
| `0x7001595100` | returns pointer to static descriptor at `0x700220bd58` | I |
| `0x7001595110` | returns pointer to static descriptor at `0x700220bdb0` | I |
| `0x7001595120` | returns pointer to static descriptor at `0x700220be08` | I |
| `0x7001595130` | returns pointer to static descriptor at `0x700220be60` | I |
| `0x7001595150` | returns pointer to static descriptor at `0x700220bf10` | I |
| `0x7001595160` | returns pointer to static descriptor at `0x700220bf68` | I |
| `0x7001595170` | returns pointer to static descriptor at `0x700220bfc0` | I |
| `0x7001595180` | returns pointer to static descriptor at `0x700220c018` | I |
| `0x7001595190` | returns pointer to static descriptor at `0x700220c070` | I |
| `0x70015951a0` | returns pointer to static descriptor at `0x700220c0c8` | I |
| `0x70015951b0` | returns pointer to static descriptor at `0x700220c120` | I |
| `0x70015951c0` | returns pointer to static descriptor at `0x700220c178` | I |
| `0x70015951d0` | returns pointer to static descriptor at `0x700220c1d0` | I |
| `0x70015951e0` | returns pointer to static descriptor at `0x700220c228` | I |
| `0x70015951f0` | returns pointer to static descriptor at `0x700220c280` | I |
| `0x7001595200` | returns pointer to static descriptor at `0x700220c2d8` | I |
| `0x7001595210` | returns pointer to static descriptor at `0x700220c330` | I |
| `0x7001595220` | returns pointer to static descriptor at `0x700220c388` | I |
| `0x7001595230` | returns pointer to static descriptor at `0x700220c3e0` | I |
| `0x7001595240` | returns pointer to static descriptor at `0x700220c438` | I |
| `0x7001595250` | returns pointer to static descriptor at `0x700220c490` | I |
| `0x7001595260` | returns pointer to static descriptor at `0x700220c4e8` | I |
| `0x7001595270` | returns pointer to static descriptor at `0x700220c540` | I |
| `0x7001595280` | returns pointer to static descriptor at `0x700220c598` | I |
| `0x7001595290` | returns pointer to static descriptor at `0x700220c5f0` | I |
| `0x70015952a0` | returns pointer to static descriptor at `0x700220c648` | I |
| `0x70015952b0` | returns pointer to static descriptor at `0x700220c6a0` | I |
| `0x70015953b0` | reads `+0x100` pointer and `+0x10` count, then calls `f_70015c4030` or `f_70015c4270` | I |
| `0x7001595480` | compares argument with the count returned by `f_700159da10` and loops | I |
| `0x7001595500` | reads sub-object `+0x58` and `+0x28` fields, calls `f_70015c8ac0` | I |
| `0x7001595590` | reads `+0x78` sub-object fields then calls `f_70015c5280` | I |
| `0x7001595630` | allocates via `f_700159dc90` with `0x2000` then calls `f_70015c5630` | I |
| `0x70015957b0` | reads `+0x78` sub-object fields then calls `f_70015c5870` | I |
| `0x7001595850` | reads `+0x100` pointer then calls `f_70015c5c60` and `f_70015c5960` | I |
| `0x7001595920` | vtable slot 0 copies key bytes: masked length, memcpy, `f_70015c5f60` | I |
| `0x7001595a20` | vtable slot 1 checks flags `+0xf8` and `+0x2cc` then calls `f_70015c6500` | I |
| `0x7001596300` | checks pointers `+0x1f0` and `+0x1f8` then calls `f_70015c9700` | I |
| `0x70015963e0` | checks the `+0x1f0` pointer and argument against 8 before re-acquiring | I |
| `0x70015964c0` | reads `+0x68` length, masks it and memcpy's, then calls `f_70015c44a0` | I |
| `0x7001596570` | checks flags `+0xf8` and `+0x110` then calls `f_70015c44d0`/`f_70015c4550` | I |
| `0x70015968d0` | maps argument below `0x25` through table `0x7001dc3a2`, calls `f_70015c5220` | I |
| `0x7001596b70` | reads `+0x10` and `+0x68` then calls `f_7001548840` and `f_7001548e20` | I |
| `0x7001596e50` | vtable slot 0: length from `+0x68`, memcpy, `f_70015c76b0` and `f_70015c7e90` | I |
| `0x70015972b0` | vtable slot 2 passes `+0x1f8` to `f_70015c8a70` and returns 1 | I |
| `0x7001597480` | tail-calls `f_70015c4030` or `f_70015c4270` with a callback chosen by `x5` | I |
| `0x70015974a0` | returns pointer to static descriptor at `0x700220c6f8` | I |
| `0x70015974b0` | returns pointer to static descriptor at `0x700220c750` | I |
| `0x70015974c0` | returns pointer to static descriptor at `0x700220c7a8` | I |
| `0x70015974d0` | returns pointer to static descriptor at `0x700220c858` | I |
| `0x70015974e0` | returns pointer to static descriptor at `0x700220c8b0` | I |
| `0x70015974f0` | returns pointer to static descriptor at `0x700220c908` | I |
| `0x7001597500` | returns pointer to static descriptor at `0x700220c9b8` | I |
| `0x7001597510` | returns pointer to static descriptor at `0x700220ca10` | I |
| `0x7001597520` | returns pointer to static descriptor at `0x700220c800` | I |
| `0x7001597530` | returns pointer to static descriptor at `0x700220c960` | I |
| `0x7001597540` | returns pointer to static descriptor at `0x700220ca68` | I |
| `0x7001597550` | clears `+0x180`, copies two fields via `f_70015982c0`, stores pair at `+0x160` | I |
| `0x7001597720` | when arg is 6, calls `f_700159dac0` then `f_70015d3d40` and checks result | I |
| `0x70015977c0` | loops over 2-bit groups of `x3`, calling `f_700159a9c0` each time | I |
| `0x7001597940` | loops over 2-bit groups of `x3`, calling `f_700159b1b0` each time | I |
| `0x7001597aa0` | compares argument with dword `+0x4` of the structure from `f_700159d4f0` | I |
| `0x7001597b80` | clears `+0x180` then copies fields `+0x80` and `+0x100` via `f_70015982c0` | I |
| `0x7001597bd0` | reserves `0x2000`-byte buffer then calls `f_700159ab60` | I |
| `0x7001597d00` | branches on 2-bit tag then calls `f_700164ab10` | I |
| `0x7001598250` | maps 8 bytes at `x0` through table at `+0x3ee` | I |
| `0x70015982c0` | mixes 8-byte block with masks and `+0x4f0` table, stores `x1` | I |
| `0x7001598460` | 936-op bit-permutation network over 8-byte state at `x0` | I |
| `0x7001599330` | table-driven 64-bit rounds using tables at `+0x200` steps | I |
| `0x700159a140` | loads state then calls permutation `f_7001599330` with `x2`=1 | I |
| `0x700159a250` | same state load, calls `f_7001599330` with `x2`=0 | I |
| `0x700159a360` | sets up 64-bit args and calls permutation `f_7001598460` | I |
| `0x700159a9c0` | reads ctx field `+0x60` and calls `f_700159a140` | I |
| `0x700159ab60` | handles up to `0x40` bytes: memmove then byte stores | I |
| `0x700159b1b0` | saves byte from `x6` and calls `f_700159a140` | I |
| `0x700159b340` | copies state to stack and calls `f_700159a140` or `f_700159a250` | I |
| `0x700159bb90` | checks flag bit at `+0x5c` then reports via `f_70015932d0` | I |
| `0x700159c450` | dispatches on field `+0x10` to `f_700159cba0` or `f_700159c4a0` | I |
| `0x700159c770` | dispatches on field `+0x10` to `f_700159c780` or `f_700159c900` | I |
| `0x700159d190` | calls callback at `+0x38`, else tail `f_7001576ba0` | I |
| `0x700159d220` | calls callback at `+0x38` with frame`+0x18` argument | I |
| `0x700159d830` | reads flag bit at `+0x11` and field `+0xc`, returns object or -1 | I |
| `0x700159d880` | classifies type at `[x0]` against `0x1a8` and `0x60` | I |
| `0x700159da60` | returns `x0 + 0x18` (member accessor) | I |
| `0x700159dca0` | checks `f_7001550820` and `f_7001562640` results, frees on failure | I |
| `0x700159ddd0` | builds argument block then calls `f_700154ca90` | I |
| `0x700159e1c0` | compares two 64-bit values, returns 64-bit difference | I |
| `0x700159e470` | returns `x0 + 0x40` (member accessor) | I |
| `0x700159e480` | returns `x0 + 0x90` (member accessor) | I |
| `0x700159e490` | returns `x0 + 0xe0` (member accessor) | I |
| `0x700159e4a0` | returns `x0 + 0x130` (member accessor) | I |
| `0x700159e530` | checks selector `0x1d` then calls `f_70015e20a0` and `f_70015e31f0` | I |
| `0x700159e8b0` | returns `x0 + 0x180` (member accessor) | I |
| `0x700159e930` | vtable method: copies buffer at `+0xc8` sized `+0xd8`, returns 1 | C |
| `0x700159ea20` | vtable method: memset buffer at `+0xe0`, checks `+0xd0` | C |
| `0x700159eac0` | returns `x0 + 0x1d0` (member accessor) | I |
| `0x700159ead0` | returns `x0 + 0x220` (member accessor) | I |
| `0x700159eae0` | returns `x0 + 0x270` (member accessor) | I |
| `0x700159eaf0` | returns `x0 + 0x2c0` (member accessor) | I |
| `0x700159eb70` | control 3 stores sign-extended arg at [ctx`+0x18`]`+0xd0` | I |
| `0x700159eba0` | tail-calls `f_700159ebc0` on member at `+0x310` | I |
| `0x700159edf0` | reads wrapped object `+0x20`, tests flag and `+0x78` method | I |
| `0x700159f150` | invokes method at `+0x88` of object at `+0x20` | I |
| `0x700159f360` | resolves id at `[x0]` through `f_70015cad00` with type 2 | I |
| `0x700159f3c0` | resolves id through `f_70015cad00` with type 1, calls `f_70015cae00` | I |
| `0x700159f460` | looks up type 4 via `f_70015a88b0` then `f_70015ca4f0` | I |
| `0x700159f4b0` | looks up type 8 via `f_70015a88b0` then `f_70015ca4f0` | I |
| `0x700159f810` | parses a name with strlen and fills fields via `f_70015a7f90` | C |
| `0x70015a06b0` | lookup by string in frame`+0x18` table, returns first int | I |
| `0x70015a0710` | lookup by integer key, returns first int field | I |
| `0x70015a0770` | forwards to `f_70015a0460` with zeroed flags, reports failure | I |
| `0x70015a0870` | creates table entry with arg 6, stores at `+0x28` | I |
| `0x70015a0990` | creates `0x198`-byte table entry, stores at `+0x28` | I |
| `0x70015a0a80` | selects size `0x398` or `0x1c` then calls `f_70015a0460` | I |
| `0x70015a2340` | stores two ints into block at `+0x40`, returns 0 | I |
| `0x70015a2ab0` | measures string with strlen and tests it non-empty | C |
| `0x70015a2c10` | compares first int of two dereferenced objects, returns difference | I |
| `0x70015a2e70` | builds descriptor from table at `+0x28`, sets `+0x18` = `0x190` | I |
| `0x70015a3900` | loads pointers at `+0x600` and `+0x618` into object`+0x8` | I |
| `0x70015a3990` | loads pointers at `+0x648` and `+0x660` into object`+0x8` | I |
| `0x70015a3a20` | loads pointers at `+0x690` and `+0x6a8` into object`+0x8` | I |
| `0x70015a52b0` | teardown: frees buffer at `+0x38` and rebuilds table | I |
| `0x70015a5420` | reads fields `+0x28` and `+0x10`, then calls `f_700157dee0` | I |
| `0x70015a54d0` | reads fields `+0x28` and `+0x10`, then calls `f_700157df70` | I |
| `0x70015a58f0` | walks structure at `+0x50`, reads `+0x58`, builds result | I |
| `0x70015a5f00` | reads pointer at [ctx`+0x28`]`+0x8`, calls `f_700156feb0` | I |
| `0x70015a6870` | compares length `x3` with limit `x8`, copies with memcpy | I |
| `0x70015a6a10` | vtable ctor: allocates handle at `+0x28`, clears `+0x48` | I |
| `0x70015a6a40` | vtable ctor: allocates `+0x28` then applies `f_70015817f0` | I |
| `0x70015a6a80` | forwards field `+0x28` to `f_7001581770` | I |
| `0x70015a6a90` | allocates handle, sets option `0x37e`, registers via `f_70015a0770` | I |
| `0x70015a6b00` | initialises `0x100`-byte buffer, returns 1 | I |
| `0x70015a6b40` | forwards field `+0x28` to `f_7001581ce0` | I |
| `0x70015a6b50` | maps control 1/0xc/6 and tail-calls `f_70015a2b20` | I |
| `0x70015a6d20` | returns whether handle at `+0x28` is non-zero | I |
| `0x70015a7140` | grows vector at `[x0]` to `x1` via `f_70015ed3e0` | I |
| `0x70015a7790` | clears fields `+0xdf0` and `+0xdec` after setup | I |
| `0x70015a77e0` | returns 0 or getenv(`x0`) depending on `f_70015ee0b0` | C |
| `0x70015a7820` | compares two `f_70015a07c0` lookups, returns boolean | I |
| `0x70015a7860` | returns constant `0x40` | I |
| `0x70015a7870` | frees buffer at `+0x8` via free and `f_700164ab10` | I |
| `0x70015a78c0` | control 3 writes `0x2a0` to `x3`, returns 1 | I |
| `0x70015a78e0` | returns 0 when `+0x28` null, else frees via free | I |
| `0x70015a7960` | copies into buffer at `+0x28` with bounds check | C |
| `0x70015a7cc0` | checks `+0x10`, calls `f_7001562620`, reports error `0x357` | I |
| `0x70015a7d20` | allocates `0x100` buffer and zeroes fields via `f_70015a86f0` | I |
| `0x70015a7d80` | queries value via `f_70015a8210`, stores it, fails if negative | I |
| `0x70015a7e00` | maps control 1/7/6 and tail-calls `f_70015a2b20` | I |
| `0x70015a7f50` | calls `f_70015a81f0` with [ctx`+0x28`]`+0x20`, returns boolean | I |
| `0x70015a7f90` | builds object from length-delimited input using memcpy | C |
| `0x70015a8210` | converts field at `+0x8` using temporary at frame`+0x1c` | I |
| `0x70015a82c0` | returns non-negative `f_70015daf0`(`LD64[x0]`) value | I |
| `0x70015a8380` | frees fields `+0x10`, `+0x18` and `+0x8` via `f_7001594510` | I |
| `0x70015a84b0` | allocates missing `+0x10` and resizes `+0x18` via `f_7001594b60` | I |
| `0x70015a86f0` | zeroes fields `+0x10`, `+0x18`, `+0x8` via `f_700159dc30` | I |
| `0x70015a8c90` | sets up local allocator: handle `+0xf30`, flags `+0xec8`/`+0xef8` | I |
| `0x70015a8d60` | stores `f_70015acb40` result at `+0xef8` | I |
| `0x70015a8d90` | enables algorithm set via `f_70015ad0f0`, sets `+0xecc` | I |
| `0x70015a8dc0` | calls `f_70015b8f00` then sets flag byte `+0xed0` | I |
| `0x70015a8de0` | calls `f_70015bc8b0` and sets word `+0xf08` to 1 | I |
| `0x70015a8e00` | stores `f_70015bc830` result of field `+0x30` into `+0xf08` | I |
| `0x70015a8e30` | sets `+0xf10` from `f_70015a93b0` result, plus `+0xec0` | I |
| `0x70015a8e70` | calls `f_70015beed0` and sets flag byte `+0xed4` | I |
| `0x70015a8e90` | calls `f_70015bf6a0` and sets flag byte `+0xed8` | I |
| `0x70015a8eb0` | enables dynamic engine loading, sets flag byte `+0xedc` | I |
| `0x70015a8ed0` | calls `f_700160b520` and sets flag byte `+0xee0` | I |
| `0x70015a93b0` | checks and enables flags at `+0xf40` and `+0xf44` | I |
| `0x70015a9740` | fetches type`-0x100` context and reads field `+0xf40` | I |
| `0x70015a9a90` | iterates entries via `f_7001575750`/`f_7001575800` calling `f_70015a9b30` | I |
| `0x70015a9b30` | invokes callback at `+0x10` with argument `+0xf48` | I |
| `0x70015a9b80` | same callback at `+0x10` with `x5`=1 | I |
| `0x70015a9bf0` | invokes callback at `+0x30` with argument `+0xf50` | I |
| `0x70015a9c40` | same callback at `+0x30` with `x5`=1 | I |
| `0x70015aa290` | returns whether `f_70015aa2c0`() is non-zero | I |
| `0x70015aa9b0` | sign-extends low byte of `x1`, subtracts `0x30` | I |
| `0x70015aaa50` | fills struct with table pointers `+0x8e8`/`+0x75c`, clears `+0x10` | I |
| `0x70015aaac0` | calls `f_70015ac0c0` and returns 1 | I |
| `0x70015ab640` | forwards field `+0x10` to `f_70015c2200`, returns 1 | I |
| `0x70015ab670` | reads 16-bit flag word at `[x0+0x8]` indexed by `x1` | I |
| `0x70015ab690` | sign-extends low byte of `x1`, subtracts `0x30` | I |
| `0x70015abfa0` | lazily creates `+0x10` field via `f_70015c1960` | I |
| `0x70015abff0` | hashes two pointers with `f_70015c1a50` and combines shifted | I |
| `0x70015ac030` | compares two names: pointer equality then strcmp | C |
| `0x70015ac0c0` | releases field `+0x10` via `f_70015c2330` and `f_70015c2200` | I |
| `0x70015ac130` | tail-calls `f_70015c1e10` when field `+0x8` is set | I |
| `0x70015ac360` | empty stub: no operations in body | H |
| `0x70015ac370` | empty stub: no operations in body | H |
| `0x70015ac380` | empty stub: no operations in body | H |
| `0x70015ac390` | returns constant 0 | I |
| `0x70015ac3a0` | returns constant 0 | I |
| `0x70015ac3b0` | returns constant 0 | I |
| `0x70015ac3c0` | returns constant 0 | I |
| `0x70015acb40` | registers a chain of algorithm modules, stops on first failure | I |
| `0x70015acc40` | registers module id `0x3070000` via `f_7001593b00` | I |
| `0x70015acc90` | registers module id `0x5060000` via `f_7001593b00` | I |
| `0x70015acce0` | registers module id `0x60a0000` via `f_7001593b00` | I |
| `0x70015acd30` | registers module id `0x7060000` via `f_7001593b00` | I |
| `0x70015acd80` | registers module id `0xa060000` via `f_7001593b00` | I |
| `0x70015acdd0` | registers module id `0xd060000` via `f_7001593b00` | I |
| `0x70015ace20` | registers module id `0xe060000` via `f_7001593b00` | I |
| `0x70015ace70` | registers module id `0xf070000` via `f_7001593b00` | I |
| `0x70015acec0` | registers module at descriptor`+0x548` via `f_7001593b00` | I |
| `0x70015acf10` | registers module id `0x20060000` via `f_7001593b00` | I |
| `0x70015acf60` | registers module id `0x25060000` via `f_7001593b00` | I |
| `0x70015acfb0` | registers module id `0x260c0000` via `f_7001593b00` | I |
| `0x70015ad000` | registers module id `0x2e060000` via `f_7001593b00` | I |
| `0x70015ad050` | registers module id `0x32070000` via `f_7001593b00` | I |
| `0x70015ad0a0` | registers module id `0x33060000` via `f_7001593b00` | I |
| `0x70015ada10` | returns `x0 + 0xb8` (member accessor) | I |
| `0x70015ada20` | returns `x0 + 0x110` (member accessor) | I |
| `0x70015ada30` | returns `x0 + 0x168` (member accessor) | I |
| `0x70015ada40` | returns `x0 + 0x1c0` (member accessor) | I |
| `0x70015ada50` | returns `x0 + 0x218` (member accessor) | I |
| `0x70015ada60` | returns `x0 + 0x270` (member accessor) | I |
| `0x70015ada70` | clears `+0x80` and applies permutation `f_70015982c0` | I |
| `0x70015adab0` | runs permutation `f_700159a360` over buffer at `+0x80` | I |
| `0x70015adbe0` | vtable control 6: gets 8-byte key, applies `f_7001598250` | I |
| `0x70015adc40` | control dispatch on 2-bit mode to `f_70015ae180` | I |
| `0x70015add80` | control dispatch on 2-bit mode to `f_70015ae2a0` | I |
| `0x70015adea0` | reads block size `+0x4`, calls `f_70015ae400` with remaining length | I |
| `0x70015adf40` | calls `f_70015ae440` with min(`x3`, `x8`) length | I |
| `0x70015ae070` | mode dispatch that calls `f_70015ae440` | I |
| `0x70015ae180` | loops permutation `f_7001598460` over blocks, counter at `x5` | I |
| `0x70015ae2a0` | applies permutation `f_7001598460` block by block | I |
| `0x70015ae400` | permutes 8-byte block at `x0` in place via `f_7001598460` | I |
| `0x70015ae440` | pads length to 8/16 boundary then calls `f_7001598460` | I |
| `0x70015aea70` | returns `x0 + 0x2c8` (member accessor) | I |
| `0x70015aea80` | initialises `+0x80` from IV fields and permutes with `f_70015982c0` | I |
| `0x70015aeae0` | mode dispatch to `f_70015aec20` | I |
| `0x70015aec20` | block loop calling `f_7001598460` with counters at `x5`/`x6` | I |
| `0x70015aef90` | returns `x0 + 0x320` (member accessor) | I |
| `0x70015aefa0` | returns `x0 + 0x378` (member accessor) | I |
| `0x70015aefb0` | reads block size via `f_700159dac0` then calls `f_700164d9b0` | I |
| `0x70015af000` | forwards context to `f_700164d570`, returns 1 | I |
| `0x70015af050` | returns `x0 + 0x990` (member accessor) | I |
| `0x70015af060` | initialises list at `+0x408` and count at `+0x520` | I |
| `0x70015af170` | compares length with list count `+0x520`, grows list | I |
| `0x70015af390` | compares arg with `0x16`, memcpy and list operations | I |
| `0x70015afb70` | returns `x0 + 0x3d0` (member accessor) | I |
| `0x70015afb80` | returns `x0 + 0x428` (member accessor) | I |
| `0x70015afb90` | returns `x0 + 0x480` (member accessor) | I |
| `0x70015afba0` | returns `x0 + 0x4d8` (member accessor) | I |
| `0x70015afbb0` | loads structure with `f_70015b0000` and fields with `f_70015b0340` | I |
| `0x70015afc80` | mode dispatch to `f_70015b04b0` | I |
| `0x70015afd80` | mode dispatch to `f_70015b0e70` with min(`x3`, `x8`) | I |
| `0x70015afe50` | mode dispatch to `f_70015b0fb0` | I |
| `0x70015aff70` | reads block size `+0x4` and calls `f_70015b1110` | I |
| `0x70015b0000` | unpacks 8-bit fields into big-endian words at `x1` | I |
| `0x70015b0340` | computes division constants over array at `x0+0xc0` | I |
| `0x70015b04b0` | byte-swaps input then calls round function `f_70015b07d0` | I |
| `0x70015b07d0` | core mixing loop over 8-byte state and input words | I |
| `0x70015b0e70` | block loop calling `f_70015b07d0` with counter at `x5` | I |
| `0x70015b0fb0` | applies `f_70015b07d0` per block, reads byte at `x4` | I |
| `0x70015b1110` | byte-swaps 8 bytes around a call to `f_70015b07d0` | I |
| `0x70015b1170` | returns `x0 + 0x530` (member accessor) | I |
| `0x70015b1180` | returns `x0 + 0x588` (member accessor) | I |
| `0x70015b1190` | returns `x0 + 0x5e0` (member accessor) | I |
| `0x70015b11a0` | returns `x0 + 0x638` (member accessor) | I |
| `0x70015b11b0` | initialises context via `f_70015e0050`, returns 1 | I |
| `0x70015b11e0` | mode dispatch to `f_70015e1fb0` | I |
| `0x70015b12e0` | mode dispatch to `f_70015e1fd0` with min(`x3`, `x8`) | I |
| `0x70015b13b0` | mode dispatch to `f_70015e1ff0` | I |
| `0x70015b14d0` | reads block size `+0x4` and calls `f_70015e1fe0` | I |
| `0x70015b1570` | returns first argument plus `0x690`, a table-slot pointer | I |
| `0x70015b1580` | returns `x0 + 0x6e8` (fixed table-slot pointer) | I |
| `0x70015b1590` | returns `x0 + 0x740` (fixed table-slot pointer) | I |
| `0x70015b15a0` | returns `x0 + 0x798` (fixed table-slot pointer) | I |
| `0x70015b15b0` | returns `x0 + 0x7f0` (fixed table-slot pointer) | I |
| `0x70015b15c0` | calls `f_700159da40` and `f_70015eb4f0` then returns 1 | I |
| `0x70015b15f0` | tests top two bits of `x3`, reads `[x23+0x528]`, calls `f_70015c4270`/`f_70015c4030` | I |
| `0x70015b1760` | guards `x3`==0, reads `[x24+0x530]`, calls `f_70015c5280`, returns 1 | I |
| `0x70015b1840` | tests top two bits of `x3`, reads `[x23+0x530]`, calls `f_70015c8ac0` | I |
| `0x70015b1970` | subtracts `LD32[x0+0x4]` from a length, calls `f_70015ebf90`/`f_70015eb610` | I |
| `0x70015b1a30` | zeroes and compares state through four helpers, then `f_70015c5960` | I |
| `0x70015b1ad0` | returns `x0 + 0x848` (fixed table-slot pointer) | I |
| `0x70015b1ae0` | returns `x0 + 0x8a0` (fixed table-slot pointer) | I |
| `0x70015b1af0` | returns `x0 + 0x8f8` (fixed table-slot pointer) | I |
| `0x70015b1b00` | returns `x0 + 0x950` (fixed table-slot pointer) | I |
| `0x70015b1b10` | returns `x0 + 0x9a8` (fixed table-slot pointer) | I |
| `0x70015b1b20` | returns `x0 + 0xa00` (fixed table-slot pointer) | I |
| `0x70015b1b30` | passes `x0`+4 and `LD32[x0]` to `f_70015d4520` | I |
| `0x70015b1b90` | tests top two bits of `x3` and calls `f_70015d3e60` | I |
| `0x70015b1c90` | vtable slot 0: calls `f_700159c3a0`(`x1`=2) then `f_700159d830` and `f_700159ddd0` | I |
| `0x70015b1f90` | guard `x3`==0 then calls `f_70015d4750` over the state | I |
| `0x70015b2060` | tests top two bits of `x3` then calls `f_70015d4860` | I |
| `0x70015b2180` | subtracts `LD32[x0+0x4]` from a length and calls `f_70015d44c0` | I |
| `0x70015b2220` | returns `x0 + 0xa58` (fixed table-slot pointer) | I |
| `0x70015b2230` | returns `x0 + 0xab0` (fixed table-slot pointer) | I |
| `0x70015b2240` | returns `x0 + 0xb08` (fixed table-slot pointer) | I |
| `0x70015b2250` | returns `x0 + 0xb60` (fixed table-slot pointer) | I |
| `0x70015b2260` | passes the result of `f_700159dac0` to `f_7001551a10` | I |
| `0x70015b22b0` | tests top two bits of `x3` then calls `f_70015516b0` | I |
| `0x70015b23b0` | guard `x3`==0 then calls `f_70015b2640` and returns 1 | I |
| `0x70015b2480` | tests top two bits of `x3` then calls `f_70015b2770` | I |
| `0x70015b25a0` | subtracts `LD32[x0+0x4]` from a length and calls `f_70015b28d0` | I |
| `0x70015b2640` | reads `LD32[x5]`, branches on `x6`, calls `f_7001550e30` | I |
| `0x70015b2770` | copies `LD8[x4]` to the stack then calls `f_7001550e30` | I |
| `0x70015b28d0` | byte-swaps two 32-bit words and calls `f_7001550e30`/`f_7001551270` | I |
| `0x70015b2930` | returns `x0 + 0xbb8` (fixed table-slot pointer) | I |
| `0x70015b2940` | returns `x0 + 0xc10` (fixed table-slot pointer) | I |
| `0x70015b2950` | returns `x0 + 0xc68` (fixed table-slot pointer) | I |
| `0x70015b2960` | returns `x0 + 0xcc0` (fixed table-slot pointer) | I |
| `0x70015b2970` | passes the result of `f_700159dac0` to `f_70015b2d50` | I |
| `0x70015b29c0` | tests top two bits of `x3` then calls `f_70015b3ef0` | I |
| `0x70015b2ac0` | guard `x3`==0 then calls `f_70015b4250` and returns 1 | I |
| `0x70015b2b90` | tests top two bits of `x3` then calls `f_70015b4380` | I |
| `0x70015b2cb0` | subtracts `LD32[x0+0x4]` from a length and calls `f_70015b44e0` | I |
| `0x70015b2d50` | clamps the length to `0x10` then fills state words at `+0x70`/`+0x78` | I |
| `0x70015b3670` | mixes 32-bit state with rotations, byte lookups and xor | I |
| `0x70015b3ab0` | mixes state with round keys read from `+0x438` to `+0x450` | I |
| `0x70015b3ef0` | walks 8-byte blocks calling `f_70015b3670` and `f_70015b3ab0` | I |
| `0x70015b4250` | reads `LD32[x5]`, branches on `x6`, calls `f_70015b3670` | I |
| `0x70015b4380` | copies `LD8[x4]` to the stack then calls `f_70015b3670` | I |
| `0x70015b44e0` | byte-swaps the block then calls `f_70015b3670` and `f_70015b3ab0` | I |
| `0x70015b4540` | returns 0 (empty method slot) | I |
| `0x70015b4550` | returns 0 (empty method slot) | I |
| `0x70015b4560` | returns 0 (empty method slot) | I |
| `0x70015b4570` | returns 0 (empty method slot) | I |
| `0x70015b4580` | returns `x0 + 0xd18` (fixed table-slot pointer) | I |
| `0x70015b4590` | returns `x0 + 0xd70` (fixed table-slot pointer) | I |
| `0x70015b45a0` | returns `x0 + 0xdc8` (fixed table-slot pointer) | I |
| `0x70015b45b0` | returns `x0 + 0xe20` (fixed table-slot pointer) | I |
| `0x70015b45c0` | returns `x0 + 0xe78` (fixed table-slot pointer) | I |
| `0x70015b45d0` | returns `x0 + 0xed0` (fixed table-slot pointer) | I |
| `0x70015b45e0` | returns `x0 + 0xf28` (fixed table-slot pointer) | I |
| `0x70015b45f0` | returns `x0 + 0xf80` (fixed table-slot pointer) | I |
| `0x70015b4600` | returns `x0 + 0xfd8` (fixed table-slot pointer) | I |
| `0x70015b4610` | returns `x0 + 0x30` (first table slot) | I |
| `0x70015b4620` | returns `x0 + 0x88` (fixed table-slot pointer) | I |
| `0x70015b4630` | returns `x0 + 0xe0` (fixed table-slot pointer) | I |
| `0x70015b4640` | returns `x0 + 0x138` (fixed table-slot pointer) | I |
| `0x70015b4650` | returns `x0 + 0x190` (fixed table-slot pointer) | I |
| `0x70015b4660` | returns `x0 + 0x1e8` (fixed table-slot pointer) | I |
| `0x70015b4670` | returns `x0 + 0x240` (fixed table-slot pointer) | I |
| `0x70015b4680` | returns `x0 + 0x298` (fixed table-slot pointer) | I |
| `0x70015b4690` | returns `x0 + 0x2f0` (fixed table-slot pointer) | I |
| `0x70015b46a0` | returns `x0 + 0x348` (fixed table-slot pointer) | I |
| `0x70015b46b0` | returns `x0 + 0x3a0` (fixed table-slot pointer) | I |
| `0x70015b46c0` | returns `x0 + 0x3f8` (fixed table-slot pointer) | I |
| `0x70015b46d0` | returns `x0 + 0x450` (fixed table-slot pointer) | I |
| `0x70015b46e0` | returns `x0 + 0x4a8` (fixed table-slot pointer) | I |
| `0x70015b46f0` | returns `x0 + 0x500` (fixed table-slot pointer) | I |
| `0x70015b4700` | returns `x0 + 0x558` (fixed table-slot pointer) | I |
| `0x70015b4710` | returns `x0 + 0x5b0` (fixed table-slot pointer) | I |
| `0x70015b4720` | returns `x0 + 0x608` (fixed table-slot pointer) | I |
| `0x70015b4800` | tests top two bits of `x3`, reads `[x23+0x278]`, calls `f_70015c4270`/`f_70015c4030` | I |
| `0x70015b4970` | guards `x3`==0, reads `[x24+0x278]`, calls `f_70015c5280`, returns 1 | I |
| `0x70015b4a50` | tests top two bits of `x3`, reads `[x23+0x278]`, calls `f_70015c8ac0` | I |
| `0x70015b4b80` | subtracts `LD32[x0+0x4]` from a length and calls `f_70015b6a80` | I |
| `0x70015b4c20` | tests top two bits of `x3`, reads `[x23+0x278]`, calls `f_70015c4270`/`f_70015c4030` | I |
| `0x70015b4d90` | guards `x3`==0, reads `[x24+0x278]`, calls `f_70015c5280`, returns 1 | I |
| `0x70015b4e70` | tests top two bits of `x3`, reads `[x23+0x278]`, calls `f_70015c8ac0` | I |
| `0x70015b4fa0` | subtracts `LD32[x0+0x4]` from a length and calls `f_70015b6a80` | I |
| `0x70015b5040` | tests top two bits of `x3`, reads `[x23+0x278]`, calls `f_70015c4270`/`f_70015c4030` | I |
| `0x70015b51b0` | guards `x3`==0, reads `[x24+0x278]`, calls `f_70015c5280`, returns 1 | I |
| `0x70015b5290` | tests top two bits of `x3`, reads `[x23+0x278]`, calls `f_70015c8ac0` | I |
| `0x70015b53c0` | subtracts `LD32[x0+0x4]` from a length and calls `f_70015b6a80` | I |
| `0x70015b5460` | guards `x3`==0, reads `[x23+0x278]`, calls `f_70015c5630` | I |
| `0x70015b5550` | guards `x3`==0, reads `[x23+0x278]`, calls `f_70015c5630` | I |
| `0x70015b5640` | guards `x3`==0, reads `[x23+0x278]`, calls `f_70015c5630` | I |
| `0x70015b5730` | guards `x3`==0, reads `[x24+0x278]`, calls `f_70015c5870` | I |
| `0x70015b5810` | guards `x3`==0, reads `[x24+0x278]`, calls `f_70015c5870` | I |
| `0x70015b58f0` | guards `x3`==0, reads `[x24+0x278]`, calls `f_70015c5870` | I |
| `0x70015b59d0` | zeroes and compares state through four helpers, then `f_70015c5960` | I |
| `0x70015b5bb0` | vtable slot 1: checks `[x0+0x118]` and `[x0+0x2ec]`, calls `f_70015c6500`/`f_70015c67e0` | I |
| `0x70015b6480` | checks `[x0+0x118]` and the sign of `[x0+0x130]`, then `f_70015c44d0` | I |
| `0x70015b67e0` | copies up to `0x25` bytes with memcpy after `f_70015c5220` | I |
| `0x70015b6a80` | validates three pointers and `[x2+0x110]`<=`0x10`, then writes `0x5000` | I |
| `0x70015b79c0` | returns `x0 + 0x660` (fixed table-slot pointer) | I |
| `0x70015b79d0` | returns `x0 + 0x6b8` (fixed table-slot pointer) | I |
| `0x70015b79e0` | returns `x0 + 0x710` (fixed table-slot pointer) | I |
| `0x70015b79f0` | returns `x0 + 0x768` (fixed table-slot pointer) | I |
| `0x70015b7a00` | returns `x0 + 0x7c0` (fixed table-slot pointer) | I |
| `0x70015b7a10` | returns `x0 + 0x818` (fixed table-slot pointer) | I |
| `0x70015b7a20` | returns `x0 + 0x870` (fixed table-slot pointer) | I |
| `0x70015b7a30` | returns `x0 + 0x8c8` (fixed table-slot pointer) | I |
| `0x70015b7a40` | returns `x0 + 0x920` (fixed table-slot pointer) | I |
| `0x70015b7a50` | returns `x0 + 0x978` (fixed table-slot pointer) | I |
| `0x70015b7a60` | returns `x0 + 0x9d0` (fixed table-slot pointer) | I |
| `0x70015b7a70` | returns `x0 + 0xa28` (fixed table-slot pointer) | I |
| `0x70015b7a80` | returns `x0 + 0xa80` (fixed table-slot pointer) | I |
| `0x70015b7a90` | returns `x0 + 0xad8` (fixed table-slot pointer) | I |
| `0x70015b7aa0` | returns `x0 + 0xb30` (fixed table-slot pointer) | I |
| `0x70015b7ab0` | returns `x0 + 0xb88` (fixed table-slot pointer) | I |
| `0x70015b7ac0` | returns `x0 + 0xbe0` (fixed table-slot pointer) | I |
| `0x70015b7ad0` | returns `x0 + 0xc38` (fixed table-slot pointer) | I |
| `0x70015b7ae0` | returns `x0 + 0xc90` (fixed table-slot pointer) | I |
| `0x70015b7af0` | returns `x0 + 0xce8` (fixed table-slot pointer) | I |
| `0x70015b7b00` | returns `x0 + 0xd40` (fixed table-slot pointer) | I |
| `0x70015b7c00` | loads `[x0+0x120]` and calls `f_70015c4030`/`f_70015c4270` when set | I |
| `0x70015b7cd0` | sign-extends the `f_700159da10` result and subtracts it from a length | I |
| `0x70015b7d50` | spills the helper result and passes `[x23+0x118]` to `f_70015c8ac0` | I |
| `0x70015b7de0` | stores the helper result on the stack then calls `f_70015c5280` | I |
| `0x70015b7e80` | requests `0x2000` via `f_700159dc90` then calls `f_70015c5630` | I |
| `0x70015b8000` | spills the helper result then calls `f_70015c5870` | I |
| `0x70015b80a0` | loads `[x0+0x120]` and calls `f_70015c5c60`/`f_70015c5960` | I |
| `0x70015b81e0` | loads `[x2+0x110]` and tail-calls `f_700164c9b0` | I |
| `0x70015b81f0` | loads `[x2+0x110]` and tail-calls `f_700164cd90` | I |
| `0x70015b8200` | returns `x0 + 0xd98` (fixed table-slot pointer) | I |
| `0x70015b8210` | returns `x0 + 0x9e8` (fixed table-slot pointer) | I |
| `0x70015b8220` | copies twelve words from `x1` into the buffer at `[x0+0x78]` | I |
| `0x70015b82a0` | reads `[x0+0x78]` and its `+0x70` word, then `f_700164d190` | I |
| `0x70015b84b0` | vtable slot 0: zeroes `+0xa8`..`+0xc8` then memcpy into the context | I |
| `0x70015b85f0` | vtable slot 1: drives state via `f_70015b82a0` and tails `f_700159f3c0` | I |
| `0x70015b9040` | returns `x0 + 0xdf0` (fixed table-slot pointer) | I |
| `0x70015b9160` | returns `x0 + 0xe90` (fixed table-slot pointer) | I |
| `0x70015b9170` | vtable slot 0: initialises via `f_70015c3720` then tails `f_70015e32e0` on `+0x5c` | I |
| `0x70015b91b0` | vtable slot 1: updates via `f_70015c2b30` then `f_70015e20a0` on `+0x5c` | I |
| `0x70015b9260` | control dispatcher: compares command `x1` with `0x1d`, calls digest update/final helpers | I |
| `0x70015b9430` | returns `x0 + 0xee0` (fixed table-slot pointer) | I |
| `0x70015b94c0` | returns `x0 + 0xf30` (fixed table-slot pointer) | I |
| `0x70015b9550` | returns `x0 + 0xf80` (fixed table-slot pointer) | I |
| `0x70015b95e0` | returns `x0 + 0xfd0` (fixed table-slot pointer) | I |
| `0x70015b9670` | initialises 64-bit hash IV constants and zeroes the counters | I |
| `0x70015b9740` | hash update: fills the `0x80`-byte block then calls `f_70015b9820` | I |
| `0x70015b9820` | `0x80`-byte-block transform mixing the 64-bit state at `[x0+0x40]` | I |
| `0x70015bb080` | hash final: zero-fills the tail, calls `f_70015b9820` and `f_700164ab10` | I |
| `0x70015bb130` | returns `x0 + 0x20` (first table slot) | I |
| `0x70015bb1c0` | initialises 64-bit hash IV constants and zeroes counters at `+0x28`..`+0x68` | I |
| `0x70015bb230` | hash update: fills the `0x40`-byte block then calls `f_70015bb310` | I |
| `0x70015bb310` | `0x40`-byte-block transform mixing the 32-bit state at `[x0+0x20]` | I |
| `0x70015bc780` | hash final: zero-fills the tail, calls `f_70015bb310` and `f_700164ab10` | I |
| `0x70015bc830` | one-shot init guard on byte `+0xf78` running module initialisers | I |
| `0x70015bc8c0` | calls five config initialisers: oid_section, stbl_section, engines, alg_section, ssl_conf | C |
| `0x70015bcad0` | tails `f_70015aa290` with the string at `+0xcac` | I |
| `0x70015bd700` | clears a field then tails `f_70015aa400`(`0x7c`, 1) | I |
| `0x70015bd720` | compares section names with strncmp then calls `f_700154af00` | C |
| `0x70015be000` | loads `[x23+0xf88]` and calls `f_70015ed170`/`f_70015ed3e0`/`f_700157c110` | I |
| `0x70015be2f0` | frees the object at `+0xf88` and clears the field | I |
| `0x70015be340` | compares the first 32-bit word of two objects and returns the difference | I |
| `0x70015be7f0` | walks the list at `+0xf90` freeing entries with `f_7001574ef0` | I |
| `0x70015bea10` | finds an entry by name with strcmp over the list at `+0xf98` | C |
| `0x70015beff0` | frees the three fields of the `+0xfb8` block and zeroes them | I |
| `0x70015bf040` | dispatch on `x3` equal to `0x61` or 5, stores helper results | I |
| `0x70015bf160` | dispatch on `x3` == `0x40`, stores the `f_70015bf490` result | I |
| `0x70015bf240` | creates a 5-entry object via `f_70015bf5f0` and stores it at `+0xfc0` | I |
| `0x70015bf300` | creates a 5-entry object via `f_70015bf5f0` and stores it at `+0xfc8` | I |
| `0x70015bf3c0` | memcpy of a length into ctx`+0x10` then calls `f_700164d9b0` | I |
| `0x70015bf440` | forwards ctx`+0x10` to `f_700164d570` | I |
| `0x70015bf490` | creates a `0x41`-entry object via `f_700159db30` and stores it at `+0xfb8` | I |
| `0x70015bf570` | calls `f_700159dc70` then tails `f_70015e32e0` | I |
| `0x70015bf590` | calls `f_700159dc70` then tails `f_70015e20a0` | I |
| `0x70015bf5c0` | calls `f_700159dc70` then tails `f_70015e31f0` | I |
| `0x70015bf6a0` | tries successive config lookups `f_7001575060`, `f_7001575470`, `f_70015754b0` | I |
| `0x70015bf790` | returns 0 (empty method slot) | I |
| `0x70015bf7a0` | returns 0 (empty method slot) | I |

</details>
<details>
<summary><code>0x70015c0000</code> – <code>0x70015fffff</code> · 328 functions</summary>

| Address | Role | Tag |
|---|---|---|
| `0x70015c06b0` | assembles an output structure with `f_70015a7f90`/`f_70015a81f0` and memcpy | I |
| `0x70015c0840` | looks up OID `0x3406` via `f_7001593b00`, falls back to `f_7001593260` | I |
| `0x70015c1690` | checks the type from `f_700159daf0` then calls `f_70015945f0`/`f_70015a0300` | I |
| `0x70015c1a50` | parses a NUL-terminated string byte by byte with bounds `0x100`/`0x20` | I |
| `0x70015c2180` | walks the array at `[x0+0x18]` down to its last entry | I |
| `0x70015c2200` | walks the array at `[x0+0x18]` scanning entries | I |
| `0x70015c2280` | iterates the string at `x0` calling `f_7001560660` per entry | I |
| `0x70015c2350` | adds the byte count to the counter at `+0x10`, memcpy, `f_70015c2460` | I |
| `0x70015c2460` | 64-byte block transform mixing the hash state at `x0` | I |
| `0x70015c2a10` | pads the message with `0x80` at buffer+`[x1+0x58]` then finalises | I |
| `0x70015c2ae0` | initialises MD-style state (`0x67452301`, `0xefcdab89`) and zeroes `+0x58` | I |
| `0x70015c2b30` | update: advances the counter at `+0x10`, memcpy, calls `f_70015c2c40` | I |
| `0x70015c2c40` | 64-byte block transform (2560 bytes) over the state at `x0` | I |
| `0x70015c3650` | pads with `0x80` at buffer+`[x1+0x58]` then calls `f_70015c2c40` | I |
| `0x70015c3720` | initialises MD-style state words and zeroes the counters (as `f_70015c2ae0`) | I |
| `0x70015c3770` | initialises state words `0x52525252`/`0x25252525` and sets `+0x1c` = 1 | I |
| `0x70015c37b0` | pads to an 8-byte boundary, memcpy, calls `f_70015c3890` | I |
| `0x70015c3890` | guards `x2`, reads byte `x22+0xc`, calls three `f_7001598` helpers | I |
| `0x70015c39f0` | checks dwords `x1+0x0` and `x1+0x1c`, memsets, calls `f_70015c3890` | I |
| `0x70015c3a80` | tests bit 0 of byte `+0xfe8`, stores `x0` at `+0xa50` | I |
| `0x70015c3b40` | compares `+0xa50` with `+0x2e0`, tests `+0xfe8`, forwards to `f_70015c3cd0` | I |
| `0x70015c4030` | validates `x2`, compares it with `0x10`, then 120-op block body | I |
| `0x70015c4270` | compares two pointers, packs flag bits into `+0x0`, clears `+0x20` | I |
| `0x70015c44d0` | computes 0xe minus the 3-bit field, then memcpy | I |
| `0x70015c4550` | reads flag byte `+0x0` and length `+0x28`, walks `+0x10` data | I |
| `0x70015c4720` | branches on bit 6 of `+0x0`, memsets, walks the `+0x28` buffer | I |
| `0x70015c4a00` | second bit-6 branch over the `+0x28` buffer, with memset | I |
| `0x70015c4c80` | bit-6 branch updating the byte counters through `f_70015c4f20` | I |
| `0x70015c4f20` | adds `x1` to byte counter `+0xf`, carries into `+0x8` | I |
| `0x70015c5030` | bit-6 branch running `f_70015c4f20` over the `+0x28` buffer | I |
| `0x70015c5220` | derives element size 2..16 from `+0x0` bits, memcpys from `+0x10` | I |
| `0x70015c5280` | guards `x2` and the dword at `x5`, then 206-op loop | I |
| `0x70015c5630` | guards null `x2`, keeps `x6`, runs 120-op body | I |
| `0x70015c5870` | guards `x2` and `x6`, sets bit 0 of `x8`, loops | I |
| `0x70015c5960` | reads the count at `x6`, runs a 165-op loop | I |
| `0x70015c5c60` | reads count at `x6`, spills `x7`, 165-op loop | I |
| `0x70015c5f60` | memsets `0x1b8` bytes, then stores a pointer at `+0x178` | I |
| `0x70015c6500` | adds `x2` to the qword counter at `+0x30`, calls `f_70015c6710` | I |
| `0x70015c6710` | transforms 16-byte blocks through nibble-indexed tables at `x1` | I |
| `0x70015c67e0` | walks `+0x38` data in blocks through `f_70015c6710` | I |
| `0x70015c6b40` | second `+0x38` block walker using `f_70015c6710` | I |
| `0x70015c6ea0` | adds `x3` to the `+0x38` offset, transforms via `f_70015c6710` | I |
| `0x70015c71a0` | third offset-plus-transform variant over `+0x38` data | I |
| `0x70015c74a0` | rounds the `+0x30` offset to 8, transforms, calls `f_7001583460` | I |
| `0x70015c7660` | calls `f_70015c74a0` with zero args, sets up `0x10`-byte copy | I |
| `0x70015c7e90` | rejects `x2` below `0x10` and `x3` below `0x11`, then memcpy | I |
| `0x70015c8120` | maps `x2`>>4 into the flags at `+0x60`, calls `f_70015c8290` | I |
| `0x70015c8440` | indexes the `+0x68` flag map by `x3`>>4, calls `f_70015c8290` | I |
| `0x70015c86a0` | second `+0x68` flag-map indexer, calls `f_70015c8290` and memcpy | I |
| `0x70015c89c0` | size-checks `x2`, then tail-copies `0xb0` bytes via `f_700164ab10` | I |
| `0x70015c8ac0` | guards `x2` and the count at `x5`, then 91-op loop | I |
| `0x70015c8c90` | branches on the low 3 bits of `x4`, memmoves the buffer | I |
| `0x70015c90e0` | second low-3-bit variant that memmoves the buffer | I |
| `0x70015c9490` | clamps `x4` to the signed 31-bit range, calls `f_70015c8c90` | I |
| `0x70015c9700` | rejects `x4` below `0x10` and returns through the shared tail | I |
| `0x70015c9960` | duplicates a C string with strlen, `f_70015c3b00` and strcpy | C |
| `0x70015c99b0` | copies a bounded string into a newly allocated buffer | I |
| `0x70015c9a60` | scans at most `x1` bytes for the terminating NUL | I |
| `0x70015c9b30` | copies up to `x2`-1 characters, returns the end pointer | I |
| `0x70015c9bc0` | counts characters up to a NUL or the limit `x2` | I |
| `0x70015c9ef0` | wraps strerror_r and reports success as 1 | C |
| `0x70015c9f10` | wraps gmtime_r and returns NULL on failure | C |
| `0x70015ca200` | scales the hour and minute fields at `x2` by `0xe10` and `0x3c` | I |
| `0x70015ca450` | reserves slot 3, allocates via `f_70015ed550`, stores at `+0x0` | I |
| `0x70015ca4f0` | guards a null context, adjusts `x22` by `0xff8`, calls four helpers | I |
| `0x70015ca840` | compares two counts, tail-calls `f_7001c1fc50` | I |
| `0x70015ca940` | lazily creates the object at `+0x20` via `f_70015c1960` | I |
| `0x70015caef0` | looks up an entry by the dword at `+0x10`, uses memcmp | I |
| `0x70015cb310` | two-pass name lookup ending in strcmp | C |
| `0x70015cb400` | name lookup with strcmp and mode 2, 353-op body | C |
| `0x70015cba00` | guards `x2` then walks the list chained at `+0x18` | I |
| `0x70015cbde0` | switches on the dword at `+0x0` (0..3), indexes a table | I |
| `0x70015cbf80` | calls `f_7001593b00` with code `0x08069000` and returns 1 | I |
| `0x70015cc110` | compares two objects at `+0x14`, `+0x18` then `+0x0` | I |
| `0x70015cc290` | compares indirect objects at `+0x4` then `+0x8` | I |
| `0x70015cc2c0` | calls `f_7001593b00` with code `0x27066000` and returns 1 | I |
| `0x70015cc340` | resolves a digest name via `f_70015ce620`, initialises the context | I |
| `0x70015cc470` | raises code `0x0907f000`, then tail-dispatches to `f_70015cd790` | I |
| `0x70015ce040` | compares name lengths then strcmp against the table at `+0x38` | C |
| `0x70015ce1e0` | table dispatch: reads byte `+0x38`, 601 ops, tail `f_700154eff0` | I |
| `0x70015cedd0` | stores the qwords at `+0x0` and `+0x8` into `x1` and `x2` | I |
| `0x70015cf620` | passes the two qwords to `f_70015cf830` with flag 1 | I |
| `0x70015cfbb0` | calls `f_7001593b00` with `0x23079000`, copies `+0x10` out | I |
| `0x70015cfc40` | calls `f_7001593b00` with code `0x21088000` and returns 1 | I |
| `0x70015cfca0` | copies four dwords to `+0xc0`..`+0xcc`, packs flags into `+0x20` | I |
| `0x70015cfcf0` | tracks a `0x10`-byte partial block at `+0xe0`, calls `f_70015cfe60` | I |
| `0x70015cfe60` | adds `x3` to a 64-bit counter in a loop | I |
| `0x70015cff20` | flushes the pending block: sets `+0xd0`, stores length at `+0xf` | I |
| `0x70015d00f0` | calls `f_70015a07c0` twice, returns 1 when `f_7001562630` returns 0 | I |
| `0x70015d0130` | returns the constant `0x10` (block size) | I |
| `0x70015d0140` | frees the buffer at `+0x8` after the `f_70015a07c0` lookup | C |
| `0x70015d0190` | empty body, returns immediately with no work | H |
| `0x70015d01a0` | accepts only a `0x20`-byte request when `+0x28` is null | I |
| `0x70015d0220` | handles a `0x20`-byte request against the object at `+0x28` | I |
| `0x70015d0500` | chains `f_70015a2be0`, `f_700154aef0`, `f_7001562620` and reports code `0x425` | I |
| `0x70015d0560` | checks the inner type `0x20`, then calls `f_70015cfca0` | I |
| `0x70015d05e0` | reports a `0x10`-byte output and flushes via `f_70015cff20` | I |
| `0x70015d0610` | dispatches on `x1`==1, reports code 6 via `f_70015a2b20` | I |
| `0x70015d07b0` | advances the `+0x18` sub-object by calling `f_70015cfcf0` | I |
| `0x70015d1470` | walks the `+0x28` list freeing entries, reports error `0x117` | I |
| `0x70015d16e0` | looks up a store by name and reads its `+0x90` field | I |
| `0x70015d18f0` | finds a method by name, checks the dword at `+0x98`+4 | I |
| `0x70015d19b0` | vtable slot 1: method lookup by name, tests `+0x98`+4 | I |
| `0x70015d1a60` | vtable slot 0: zeroes 64 bytes of vector state, then lookup | I |
| `0x70015d1c10` | switches on the NID at `+0x14` (`0x388-0x38a`) | I |
| `0x70015d1e00` | vtable slot 0: clears `+0xd8` and `+0x8`, tail `f_70015d2520` | I |
| `0x70015d2060` | vtable slot 2: validates two pointers, then tail `f_70015d2520` | I |
| `0x70015d24d0` | vtable slot 3: frees the `+0xa8`, `+0x8` and `+0x10` members | I |
| `0x70015d2520` | key schedule: reads the `+0xf8` state and `+0xf` length | I |
| `0x70015d2df0` | builds a sub-schedule from `x1` and `x2`, returns 1 | I |
| `0x70015d3050` | raises code `0x2407f000`, then a 318-op body | I |
| `0x70015d3600` | compares block pointers, reports error `0x114` | I |
| `0x70015d3940` | moves the `+0x0` pointer out, clears `+0x0` and `+0x30` | I |
| `0x70015d3990` | releases the buffer at `+0x8` and sets it null | I |
| `0x70015d39d0` | allocates two locks at `+0xc8` and `+0xd0`, clears `+0xb4` | I |
| `0x70015d3a90` | locks `+0xb0` while looking up the method for `+0xc0` | I |
| `0x70015d3e60` | reads count at `x4`, drives `f_70015d4140` and `f_70015d4390` | I |
| `0x70015d4140` | GF(2^128) multiply: 16-bit limb mask-and-shift loop | I |
| `0x70015d4390` | shifts and reduces the 128-bit accumulator in five steps | I |
| `0x70015d44c0` | multiplies the accumulator, writes 8 bytes to `x19` | I |
| `0x70015d4520` | clamps lengths to `0x80` and `0x400`, clears byte `+0x0` | I |
| `0x70015d4750` | conditionally multiplies the block via `f_70015d4140` | I |
| `0x70015d4860` | copies the flag byte to `+0x18`, multiplies via `f_70015d4140` | I |
| `0x70015d49b0` | adds `x19`<<3 to the bit counter at `+0x14`, calls `f_70015d4ac0` | I |
| `0x70015d4ac0` | block compression core: 1434 inline ops, no calls | I |
| `0x70015d6170` | writes the `0x80` pad byte, stores length at `+0x10` | I |
| `0x70015d6250` | initialises the SHA-1 IV (`0x67452301`) at `+0x10` | I |
| `0x70015d62b0` | requires `x2`==`0x14`, dispatches over five library helpers | I |
| `0x70015d63a0` | checks type `0x40`, forwards to six library helpers | I |
| `0x70015d67f0` | tests two `f_70015d8de0` results, tail-calls `f_70015d7890` | I |
| `0x70015d6ae0` | tail-forwards the object at `+0x28` to `f_70015d8d70` | I |
| `0x70015d6af0` | tail-forwards `+0x28`'s `+0x18` field to `f_7001555590` | I |
| `0x70015d6b00` | tail-forwards the object at `+0x28` to `f_70015da3e0` | I |
| `0x70015d6b10` | vtable slot 0: checks NID `0x390`, then the PSS parameter check | C |
| `0x70015d6c50` | vtable slot 1: tail-forwards `+0x28` to `f_70015da2a0` | I |
| `0x70015d74a0` | vtable slot 6: runs `f_70015da450` with code `0x1006` | I |
| `0x70015d75b0` | vtable slot 7: checks NID `0x390`, then `f_70015d64b0` | I |
| `0x70015d7710` | vtable slot 8: tail-forwards `+0x28` with `x1`=0 | I |
| `0x70015d7840` | checks NID `0x38f`, then reads `+0x30` and `+0x8` | I |
| `0x70015d7f90` | runs the PSS verify with a `0xf8`-byte buffer | I |
| `0x70015d8510` | switches on `x0` in {0,2,5}, calls `f_70015da0f0` or `f_70015da5c0` | I |
| `0x70015d85b0` | when `x0`==2, releases the `+0x20` member | I |
| `0x70015d85e0` | when `x0`==2, releases the `+0x18` member | I |
| `0x70015d97d0` | locks the mutex at `+0x20` using pthread_self | C |
| `0x70015d9800` | locks the mutex at `+0x48` | I |
| `0x70015d9810` | unlocks the mutex at `+0x48` | I |
| `0x70015d9820` | raises code `0x0408c000`, then a 675-op loop using stx32 | I |
| `0x70015da3e0` | checks the count at `+0x4` equals 1, returns `+0x18` | I |
| `0x70015da450` | verifies the key type is `0x390`, calls `f_70015a2910` | I |
| `0x70015da5c0` | reads the `+0x58` count, runs an 823-op body | I |
| `0x70015db540` | calls `f_7001557870` and twice `f_7001557a40`, then 382 ops | I |
| `0x70015dbdf0` | sets bits 1-2 of the flags dword at `+0x74` | I |
| `0x70015dbe10` | frees the `+0x78`, `+0x80`, `+0x88` and `+0x58` members | I |
| `0x70015dbe90` | locks `+0xa8` and lazily creates the `+0x98` object | I |
| `0x70015dbf30` | runs `f_70015d9590` under the `+0x48` mutex | I |
| `0x70015dc370` | copies key material into a newly allocated slot | I |
| `0x70015dc4b0` | forwards to `f_70015dc4e0` with a zero flag | I |
| `0x70015dd2f0` | vtable slot 0: iterates the `+0x28` list freeing entries | I |
| `0x70015e0050` | hash round using tables at `+0x828`, writes the `+0x7c` state | I |
| `0x70015e0970` | block transform: bswaps `x2` input, uses tables at `+0x828` | I |
| `0x70015e1490` | same transform fed from the `+0x78` key words | I |
| `0x70015e1fb0` | selects `f_70015c4030` or `f_70015c4270` by `x5` | I |
| `0x70015e1fe0` | selects transform `f_70015e0970` or `f_70015e1490` by `x3` | I |
| `0x70015e20a0` | adds `x19`<<3 to the bit counter at `+0x14`, calls `f_70015e21b0` | I |
| `0x70015e21b0` | SHA-1 compression: 1022 ops with constant K=`0xca62c1d6` | I |
| `0x70015e31f0` | SHA-1 final: `0x80` pad, bit length at `+0x10`, compression | I |
| `0x70015e32e0` | initialises the SHA-1 IV (`0x67452301`) at `+0x10` | I |
| `0x70015e3340` | initialises the SHA-224 IV (`0xc1059ed8`) at `+0x10` | I |
| `0x70015e33b0` | initialises the SHA-256 IV (`0x6a09e667`) at `+0x10` | I |
| `0x70015e3420` | adds `x19`<<3 to `+0x20`, then calls `f_70015e39c0` | I |
| `0x70015e3530` | pads the `+0x28` buffer, length from `+0x6c`, compression | I |
| `0x70015e38a0` | second update variant adding to `+0x20`, calls `f_70015e39c0` | I |
| `0x70015e39c0` | SHA-512-family compression: 760 inline ops on `+0x28` state | I |
| `0x70015e4600` | initialises the SHA-512/224 IV (`0x8c3d37c819544da2`) at `+0x30` | I |
| `0x70015e46b0` | initialises the SHA-512/256 IV (`0x22312194fc2bf72c`) at `+0x30` | I |
| `0x70015e4760` | initialises the SHA-384 IV (`0xcbbb9d5dc1059ed8`) at `+0x30` | I |
| `0x70015e48c0` | finalises a SHA-2 hash: `0x80` pad into `+0x50` | I |
| `0x70015e4b70` | large compression core: 1088 ops, tail `f_70015e48c0` | I |
| `0x70015e5cd0` | adds `x2`<<3 to the `+0x40` counter, absorbs at `+0x50` | I |
| `0x70015e5dc0` | second `+0x40` counter update variant | I |
| `0x70015e5ec0` | seeds the hash state with 64-bit constants, then finalises | I |
| `0x70015e6010` | calls `f_70015a07c0` twice, returns 1 when `f_7001562630` returns 0 | I |
| `0x70015e6050` | returns the constant `0x10` (block size) | I |
| `0x70015e6060` | frees the buffer at `+0x8` after a lookup | C |
| `0x70015e60b0` | empty body, returns immediately with no work | H |
| `0x70015e60c0` | accepts only a `0x10`-byte request when `+0x28` is null | I |
| `0x70015e6140` | copies `0x10` bytes through the `+0x28` object | I |
| `0x70015e6430` | chains four helpers, reports code `0x426` | I |
| `0x70015e6490` | copies the `+0x18` key reference, calls `f_70015e6830` | I |
| `0x70015e6520` | looks up the `+0x18` sub-object, reports code 6 on failure | I |
| `0x70015e6780` | forwards to `f_70015e68e0` on the `+0x18` member | I |
| `0x70015e67d0` | accepts only a `0x10` or 0x8 digest size | I |
| `0x70015e6830` | mixes constant text qwords `0x736f6d6570736575` into the state at `+0x10` | I |
| `0x70015e68e0` | mixes the two state qword pairs, memcpys the result | I |
| `0x70015e6af0` | checks the tag length at `+0x2c`, then a 273-op compare | I |
| `0x70015e6fa0` | tail-forwards `+0x10`'s `+0x28` handler to `f_70015e8e10` | I |
| `0x70015e6fd0` | reads the `+0x28` sub-object's `+0x8` length, calls `f_70015e75f0` | I |
| `0x70015e7070` | second length reader, calls `f_70015e7560` | I |
| `0x70015e75f0` | three-step signature path `f_700156a620`, `f_70015e76a0`, `f_70015e8f80` | I |
| `0x70015e76a0` | 1200-op verify body ending in error report `0x1d4` | I |
| `0x70015e8f80` | tail-forwards `+0x330` to `f_70015eb480` after `f_700159dc70` | I |
| `0x70015e9010` | adds `x19`<<3 to `+0x20`, absorbs via `f_70015e9120` | I |
| `0x70015e9120` | largest block core: 2173 inline ops, no calls | I |
| `0x70015eb360` | writes pad `0x80`, stores length at `+0x1c`, calls `f_70015e9120` | I |
| `0x70015eb480` | initialises the SM3 IV (`0x7380166f`) at `+0x18` | I |
| `0x70015eb4f0` | expands the 8-byte key into dword round keys at `x1` | I |
| `0x70015eb610` | block cipher round: bswaps state, 592 ops, writes 16 bytes | I |
| `0x70015ebf90` | second round function fed by the `+0x78` key words | I |
| `0x70015ed030` | drops the first element from the vector at `+0x8` | I |
| `0x70015ed0e0` | indexes the vector at `+0x8` by `x1` | I |
| `0x70015ed170` | sorts the stack with qsort and returns the count | C |
| `0x70015ed270` | tail-forwards the vector and its count to `f_70015eced0` | I |
| `0x70015ed290` | removes the last element of the vector at `+0x8` | I |
| `0x70015ed450` | sorts with qsort only when the `+0x10` marker is clear | C |
| `0x70015ed4a0` | returns the count at `+0x10`, else 1 | I |
| `0x70015ed4c0` | calls `f_7001593b00` and `f_7001593260` with code `0x2c081000` | I |
| `0x70015ed510` | sets errno to `0x16` (`EINVAL`) and returns NULL | C |
| `0x70015ed530` | sets errno to `0x16` then returns 0 | C |
| `0x70015ed5b0` | read-locks the rwlock, returns 1 on success | C |
| `0x70015ed5d0` | write-locks the rwlock, returns 1 on success | C |
| `0x70015ed5f0` | unlocks the rwlock, returns 1 on success | C |
| `0x70015ed650` | runs pthread_once, returns 1 when it succeeds | C |
| `0x70015ed670` | creates a pthread key, returns 1 on success | C |
| `0x70015ed690` | reads key at `+0x0` then gets thread-specific value | C |
| `0x70015ed6a0` | sets thread-specific value for the key at `+0x0` | C |
| `0x70015ed6c0` | deletes the pthread key stored at `+0x0` | C |
| `0x70015ed6f0` | atomically adds `x1` to *`x0` and stores sum to *`x2` | I |
| `0x70015ed740` | calls `f_7001593b00`(`0x2f06e000`); on zero calls `f_7001593260`, returns 1 | I |
| `0x70015ed790` | calls `f_7001593b00`(`0x28073000`); on zero calls `f_7001593260`, returns 1 | I |
| `0x70015eda30` | forwards to `f_70015eda70` with `x2`=0 and `x3`=1 | I |
| `0x70015edc90` | forwards to `f_70015eda70` with `x3`=2, `x6` saved on stack | I |
| `0x70015edf50` | builds a stack template (tag 5) with zeroed scratch fields | I |
| `0x70015ee0b0` | returns constant 0 | I |
| `0x70015ee0c0` | zeroes `0xa8` bytes of the object in 16-byte stores | I |
| `0x70015ee100` | loops over the top-4-bit count calling `f_70015ee180` | I |
| `0x70015ee180` | byte-aligns data and memcpys it, count read at `+0x80` | C |
| `0x70015ee450` | memsets then sets bits from the index at `+0x80` | C |
| `0x70015ee6b0` | compares objects via `f_70015f6cf0` and memcmp, checks `+0x18` | C |
| `0x70015ee750` | compares the `+0x48` fields of both objects with memcmp | C |
| `0x70015ee7f0` | compares the `+0x18` fields of both objects with memcmp | C |
| `0x70015ee890` | compares byte-swapped fields at `+0xb8` then `+0xc0` | I |
| `0x70015ee900` | releases the `+0x18` value and clears the `+0x20` length | I |
| `0x70015ee980` | compares objects: `f_70016075b0` then tail memcmp | C |
| `0x70015eead0` | walks the `+0x50` chain via `f_70015f7a60`, returns count>0 | I |
| `0x70015eebc0` | flag dispatcher on `x3`&`0x30000` calling `f_70015a0b50` | I |
| `0x70015eef10` | handles the `x2`&`0x30000` path via `f_70015caef0` | I |
| `0x70015ef020` | loops clearing entries while `f_70015ed3c0` stays >= 1 | I |
| `0x70015ef120` | calls `f_7001593b00`(`0x0b064000`), else `f_7001593260`; relocks `+0x90` | I |
| `0x70015ef190` | loads the `+0x8` object and dispatches its `+0x28` method | I |
| `0x70015ef300` | compares two objects using `f_70015ee750` and `f_70015ee7f0` | I |
| `0x70015f08a0` | forwards *`x0` to `f_700154d780` | I |
| `0x70015f0990` | encoding routine: stores `+0x30`, zeroes `+0x28`, calls `f_70015caef0` | I |
| `0x70015f21c0` | branches on the type at `+0x4` (`0x17`/`0x18`), reads clock | I |
| `0x70015f2440` | queries the `+0x38` object via `f_70015f4b10`, checks sign | I |
| `0x70015f2a10` | returns 1 when `f_7001608000` reports non-zero | I |
| `0x70015f2a30` | iterates the `+0x98` collection using its element count | I |
| `0x70015f2ca0` | tests a flag bit then calls `f_70015f3ea0` per entry | I |
| `0x70015f2f40` | reads count `+0xac` and calls the `+0x38` method of `+0xc0` | I |
| `0x70015f3260` | sets flags at `+0x18` through `f_70015f5350` | I |
| `0x70015f3550` | releases the object at `+0x20` when `f_70015f53f0` succeeds | I |
| `0x70015f3750` | walks the `+0x98` table comparing entries with `f_70015ee980` | I |
| `0x70015f3ea0` | large key comparison over `+0xb8` using `f_70015ee6b0` | I |
| `0x70015f4680` | tests flag bits 1 and 21 then calls `f_70015f21c0` | I |
| `0x70015f48c0` | uses the `+0x148` list and calls `f_70016075b0` with flags | I |
| `0x70015f4a90` | checks `f_70016075b0` returned 1 and flag bit `+0xe1` | I |
| `0x70015f4af0` | sets flag bits `0x18` then tails `f_70015f48c0` | I |
| `0x70015f4b00` | clears flag bits `0x18` then tails `f_70015f48c0` | I |
| `0x70015f4b10` | forwards the `+0x38` field to `f_70015f4bb0` | I |
| `0x70015f4b20` | forwards the `+0x38` field to `f_70015f4ca0` | I |
| `0x70015f4b30` | forwards the `+0x38` field to `f_7001601690` | I |
| `0x70015f4b40` | forwards the `+0x68` field to `f_70015f4ba0` | I |
| `0x70015f4b90` | forwards the `+0x20` field to `f_7001601690` | I |
| `0x70015f4bb0` | looks up a name with `f_70015cabd0` then writes via `f_70015cc110` | I |
| `0x70015f4ca0` | returns whether the count from `f_70015ed3c0` exceeds `x1` | I |
| `0x70015f4cf0` | compares the `f_70015ed3c0` count with `x1`, calls `f_70015ed0e0` | I |
| `0x70015f4d40` | compares the `+0x10` buffer against the length at `+0x0` | I |
| `0x70015f4d80` | returns object`+0x10`, or 0 for a null object | I |
| `0x70015f4d90` | tests that the count at `+0x8` is greater than 0 | I |
| `0x70015f5240` | compares keys `+0x30` vs `+0x280`, frees via `f_70015ecc30` | I |
| `0x70015f5320` | temporarily sets flag bit `+0x10` around `f_70015f4ed0` | I |
| `0x70015f5350` | ORs `x1` into the flags at `+0x18`, adding `0x80` | I |
| `0x70015f5470` | compares *`x0` with *`x1` using strcmp | C |
| `0x70015f5550` | resolves a name with `f_70015cabd0` then writes via `f_70015cc110` | I |
| `0x70015f5900` | builds an object via `f_70015f5960` then `f_70015f5760` | I |
| `0x70015f5a80` | resolves text with strlen and `f_70015be000` then `f_70015f5b80` | C |
| `0x70015f5b80` | validates index `x1` then calls `f_7001560630` | I |
| `0x70015f5d80` | initialises fields `+0x20` and `+0x88` via `f_7001579e00` | I |
| `0x70015f5e30` | merges `+0xe0` flag bits (masks `0x1fff00`/`0xfff001ff`) into peer | I |
| `0x70015f5ed0` | compares the `+0x84` flag mask `0x180` with `0x100` | I |
| `0x70015f63b0` | forwards *`x0` and *`x1` to `f_700154ae80` | I |
| `0x70015f63e0` | reads `+0xd0` and calls `f_70015ee970`/`f_70015ee8f0` on `+0x18` | I |
| `0x70015f6460` | handles type 5 using the `+0x30` value via `f_70015ec910` | I |
| `0x70015f64a0` | frees the entry list and merges into a peer via `f_70015f5ed0` | C |
| `0x70015f6a40` | write-locks the `+0x90` rwlock while rebuilding the `+0x30` list | I |
| `0x70015f6cc0` | forwards the `+0x6a0` field to `f_7001579e60` | I |
| `0x70015f6d20` | forwards the `+0x4f8` field to `f_7001579e60` | I |
| `0x70015f6d40` | compares *`x0` with `x1`, then works on `+0x5b0` | I |
| `0x70015f7cc0` | copies the pair via `f_700154af20`/`f_700154fc90`, calls `f_70015a0920` | I |
| `0x70015f7f30` | branches on type `x0` equal to 5 or 3, calls `f_70015a05f0` | I |
| `0x70015f7ff0` | forwards the `+0x500` field to `f_7001579e60` | I |
| `0x70015f8010` | copies the object pair via `f_700154af20` then `f_700154fc90` | I |
| `0x70015f8160` | forwards the `+0x88` field to `f_70015caef0` | I |
| `0x70015f8170` | switches on opcode 1/3/4 and frees blocks with free | C |
| `0x70015f8690` | locks `+0x8` and updates it via `f_70015ed170`/`f_70015ed3e0` | I |
| `0x70015f86d0` | compares the inner `+0x8` pointers via `f_70015cc110` | I |
| `0x70015f88c0` | rehashes the `+0x100` list entries with `f_70015f8690` | I |
| `0x70015f96c0` | compares doubly-indirect `+0x8` pointers via `f_70015cc110` | I |
| `0x70015f9ae0` | compares entries with a byte-swapped 16-bit key and memcmp | I |
| `0x70015f9c40` | looks up with `f_70015f9ae0` then frees the entry | I |
| `0x70015f9d70` | copies a block rounded up to 8 bytes at `+0xc58` | I |
| `0x70015f9ec0` | looks up with `f_70015f9ae0` then updates via `f_70015f9ff0` | I |
| `0x70015fa3c0` | copies or clears string data with memcpy and memset | C |
| `0x70015fa5b0` | walks the collection comparing bytes with memcmp | C |
| `0x70015fa9f0` | compares two indirect entries: length then memcmp | C |
| `0x70015faa40` | byte loop compares two buffers, returns mismatch offset<<3 | I |
| `0x70015fab70` | walks the collection comparing items under lock `f_70015ed450` | I |
| `0x70015fb920` | returns 1 unless `x1` matches, comparing via memcmp | C |
| `0x70015fba70` | guards on `+0x98` and `+0x38` then calls `f_70015fbad0` | I |
| `0x70015fbf30` | calls `f_70015fbf50` with mode 4 on two objects | I |
| `0x70015fbf40` | calls `f_70015fbf50` with mode `0x10` on two objects | I |
| `0x70015fbf50` | handles mode at `+0x0` (0 or 1) with memcpy and memcmp | C |
| `0x70015fc760` | frees a buffer then copies via `f_700154fc90` | C |
| `0x70015fc8b0` | compares two typed objects then calls `f_700154cd90` | I |
| `0x70015fd430` | compares and stores the resulting count at `+0xb0` | I |
| `0x70015fd610` | walks the collection calling `f_70015fd430` per entry | I |
| `0x70015ff2e0` | checks `+0x0`==1 then rebuilds `+0x8` via `f_70015f6d20` | I |
| `0x70015ff8f0` | resets `+0x10` for opcode 1 or 3, calls `f_7001554160` | I |
| `0x70015ffd10` | iterates entries formatting Registered ID via `f_7001600260` | C |

</details>
<details>
<summary><code>0x7001600000</code> – <code>0x700163ffff</code> · 231 functions</summary>

| Address | Role | Tag |
|---|---|---|
| `0x7001601690` | applies `f_7001601580` to each element of the collection | I |
| `0x7001601800` | returns the difference of two int fields reached by pointers | I |
| `0x7001601820` | walks the list at `+0x60` comparing names via `f_7001609160` | I |
| `0x70016022c0` | iterates `0x50`-byte entries matching with `f_7001609160` | I |
| `0x70016026a0` | calls `f_7001551fc0` with two strings then `f_700154a4e0` | I |
| `0x7001602710` | calls `f_7001551fc0` with two strings then `f_700154e8a0` | I |
| `0x7001602860` | vtable slot 3: memcpy of `+0x0` length, returns the length | C |
| `0x70016028b0` | calls `f_7001551fc0` then `f_7001602aa0` | I |
| `0x7001602930` | returns constant 1 | I |
| `0x7001602c80` | returns 1 after configuring `f_7001604de0` with string `+0xfe7` | I |
| `0x7001603930` | allocates and fills the `+0x58` field via `f_7001603410` | I |
| `0x7001603d40` | iterates and prints the extension list via `f_7001604710` | I |
| `0x70016040e0` | linear search comparing entries with memcmp | C |
| `0x7001604710` | decodes an item with `f_70015f7c00` then `f_70016045f0` | I |
| `0x7001604de0` | prints the Signed Certificate Timestamp block via `f_7001604ad0` | C |
| `0x70016060d0` | parses a `0x33`-byte structure using strncmp and memchr | C |
| `0x7001607310` | iterates `0x50`-stride entries calling `f_7001609160` | I |
| `0x7001607fc0` | selects `0x20`, `0x27` or 0 from flags `+0xe0`/`+0xe1`/`+0xe4` | I |
| `0x7001608000` | compares via `f_70015ee6b0` and returns severity `0x1d` | I |
| `0x70016080b0` | compares the `+0xf0` buffer via `f_7001562630` | I |
| `0x70016081d0` | builds a lookup via `f_70015a0710` and `f_70015cc140` | I |
| `0x7001608300` | returns 0 or 1 from flag bits at `+0xe0`, `+0xe4`, `+0xe8` | I |
| `0x7001608390` | tests `+0xe8` against `0x11111111` and returns 0 or 1 | I |
| `0x7001608420` | tests `+0xe8` & `0x11111111` with `+0xe0` bits, returns 0 or 1 | I |
| `0x70016084c0` | checks `+0xe8` bit 2 with the `+0xe0` and `+0xe4` flags | I |
| `0x7001608560` | checks `+0xe8` bit 2 and `+0xe4` bit 2, returns 0 or 1 | I |
| `0x7001608600` | returns bit 4 of `+0xe0` after the `+0xe4` flag check | I |
| `0x7001608670` | returns constant 1 | I |
| `0x7001608680` | returns a flag from the `+0xe0` and `+0xe4` tests | I |
| `0x70016086f0` | queries flags then calls `f_70015f4b50` and `f_70015f4b60` | I |
| `0x7001608810` | passes the `+0x8` pointer and `+0x0` length to `f_70015c9e10` | C |
| `0x7001608e60` | walks entries matching with `f_7001609160` then `f_700154d780` | I |
| `0x7001609160` | calls strlen on `x1` then `f_70016091d0` | C |
| `0x7001609f80` | prefix test: strlen then strncmp | C |
| `0x7001609ff0` | finds a separator with memchr then `f_700160a0a0` | C |
| `0x700160a420` | splits with memchr then `f_700160a0a0` with `x4`=7 | C |
| `0x700160a4e0` | parses dotted-quad text after strchr(':') using `f_700160a800` | C |
| `0x700160a670` | parses an address then allocates and copies the text | C |
| `0x700160a9e0` | compares two byte ranges with a loop and memcmp | C |
| `0x700160aaa0` | `ASCII` case-folding compare loop over two buffers | I |
| `0x700160b000` | buffer compare via LD8 loop and memcmp with case-folding flags | C |
| `0x700160b240` | parses a dotted quad when the type at `+0x10` is `0x10` | I |
| `0x700160b360` | calls `f_7001593b00`(`0x220a4000`); on zero calls `f_7001593260`, returns 1 | I |
| `0x700160b3b0` | returns constant 1 | I |
| `0x700160b3c0` | generates `0x80` random bytes then calls `f_70015d3810` | C |
| `0x700160b440` | fills `0x80` bytes with random bytes then `f_70015d3810` | C |
| `0x700160b490` | fills `0x80` bytes with random bytes then `f_70015d3810` | C |
| `0x700160b4e0` | reads the nn network clock and stores it at *`x19` | C |
| `0x700160b520` | returns `x0 + 0x170` | I |
| `0x700160b540` | returns `x0 + 0x250` | I |
| `0x700160b550` | returns `x0 + 0x330` | I |
| `0x700160b560` | returns `x0 + 0x410` | I |
| `0x700160b570` | returns `x0 + 0x4f0` | I |
| `0x700160b580` | returns `x0 + 0x5d0` | I |
| `0x700160b590` | returns `x0 + 0x6b0` | I |
| `0x700160b5a0` | returns `x0 + 0x790` | I |
| `0x700160b5b0` | returns `x0 + 0x870` | I |
| `0x700160b5d0` | returns `x0 + 0xa30` | I |
| `0x700160b5e0` | returns `x0 + 0xb10` | I |
| `0x700160b5f0` | returns `x0 + 0xbf0` | I |
| `0x700160b600` | returns `x0 + 0xcd0` | I |
| `0x700160b610` | returns `x0 + 0xdb0` | I |
| `0x700160b720` | releases the `+0xb0` object's `+0x118` list | I |
| `0x700160b780` | releases the `+0x120` list and clears `+0xb0` | I |
| `0x700160b860` | clears the `+0x118` list under `+0xb0`, freeing entries | I |
| `0x700160b8f0` | vtable slot 1: resets `+0x840` and the `+0xb0` state | I |
| `0x700160b9e0` | vtable slot 14: handles timer opcodes `0x49`/`0x4a`/`0x78`/`0x79` | C |
| `0x700160bec0` | checks the `+0xb0` timers `+0x1f8`/`+0x200` against gettimeofday | C |
| `0x700160bf90` | clears the `+0xb0` timer block then frees its lists | C |
| `0x700160c0f0` | reads the `+0x128` callback and calls `f_700161d7a0` | I |
| `0x700160c230` | returns `0x100` minus the `f_7001554620` result | I |
| `0x700160c330` | vtable slot 13: clears `+0xa8`/`+0xfc` and drives `f_700160d750` | I |
| `0x700160c680` | copies the `+0x10` field of *`x0` to *`x8` | I |
| `0x700160cf40` | looks up an entry by 16-bit key at `+0x17f0`, stores index | I |
| `0x700160dd90` | initialises the `0xf0`-byte timer block at `+0xf48` | I |
| `0x700160de40` | releases two sub-objects via `f_70016114f0` and `f_7001611470` | I |
| `0x700160df00` | indexes the `0x28`-byte table at `+0x18` and tests `+0x40` | I |
| `0x70016100c0` | bounds query over the `+0x18`/`+0x28` range via `f_7001560270` | I |
| `0x70016101a0` | checks `x1` lies inside the `+0x18`/`+0x28` range, returns 1 | I |
| `0x7001610260` | validates via `f_7001610340` then returns `+0x8` plus `+0x10` | I |
| `0x7001610650` | range check of `x1`+`x3` against the `+0x18`/`+0x28` buffer | I |
| `0x7001610730` | validates arguments then fills 16 bytes at `x0` | I |
| `0x7001610c80` | bounds-checked write of `x2` bytes using `f_7001560270` | I |
| `0x7001610df0` | memsets `x2` bytes inside the `+0x18`/`+0x28` buffer | C |
| `0x7001610ee0` | memcpys `x2` bytes inside the `+0x18`/`+0x28` buffer | C |
| `0x7001610fd0` | copies via memcpy after the `f_7001610340` range check | C |
| `0x7001611530` | loops over `x1` entries, two per iteration | I |
| `0x7001611610` | copies *`x1` into `+0x48` and branches on `+0x38`/`+0x718` state | I |
| `0x7001612430` | resets a <=`0x40`-byte structure with memset after a size check | C |
| `0x7001612fa0` | reads `+0x138`, calls error helpers, raises lib `0x44` reason `0x6d7` | C |
| `0x7001613640` | returns early if `f_700160ccf0` null, else error `0xbd` | C |
| `0x7001613e20` | uses `f_700159dae0` result minus `0x2a0`, scans queue | I |
| `0x7001613e70` | tests `ROR64`(`x6`,20) mask, then large `0x7e0`-byte handler | I |
| `0x7001614650` | unpacks fields at `+0x0` into individual bytes at `x1` | I |
| `0x70016146f0` | reverse-order unpack of fields at `+0x0`..`+0x10` into `x1` | I |
| `0x70016147b0` | reverse-order unpack of `+0x0`..`+0x1c` into 32 bytes at `x1` | I |
| `0x70016148e0` | reverse-order unpack of 64-byte header at `+0x0` into `x1` | I |
| `0x7001614b70` | sorts 5-entry table at `+0xa0` and 2-entry table via qsort | C |
| `0x7001614be0` | three-way compares int fields at `+0x18`, returns -1/0/1 | I |
| `0x7001614c00` | dispatches via `f_7001610c80` with sign-extended `x2` after `0x101` test | C |
| `0x70016157d0` | skips when `x0` null, else tests `f_70015a0a80` result against 0 | C |
| `0x70016158d0` | switches on `x1` (`0x4f`/`0x38`/0x6), reports error at line `0xd3a` | I |
| `0x7001616120` | jump-table switch on `x1`-6 up to `0x49`, calls `f_700161f6b0` | I |
| `0x7001616230` | strcmp against names at `+0x6c0` and `+0x710`, stores match | C |
| `0x70016164f0` | reads `+0x490`, calls `f_7001647250`/`f_70016436f0`, returns 1 | C |
| `0x7001616ad0` | checks flag at `+0x40`, calls `f_7001630870`, returns 1 | I |
| `0x7001616bf0` | clears errno, checks `+0xa8`->`+0x104`, tails `f_7001616d70` | C |
| `0x7001616d70` | clears errno, sets `+0xa8`->`+0x104` to 1 | C |
| `0x7001616f00` | maps code at `+0xa8`/`+0x238`/`+0x40`, `0x909` becomes `0x404` | I |
| `0x7001616f60` | checks `x3` below 4, reads `+0x5d8`, calls `f_700164ab10` | C |
| `0x7001617290` | calls `f_70015a2500` and `f_70015a21a0`, tests result against 1 | C |
| `0x7001617490` | checks `LD16[x0+8]` low 2 bits equal 2 after `f_7001642d60` | C |
| `0x70016178e0` | frees `+0xa8`->`+0xe0` via `f_7001553b30`, then virtual-dispatches | C |
| `0x7001617d20` | clears `+0xa8`->`+0xfc`, calls `f_700160e8c0` with `0x15` | C |
| `0x7001617fa0` | saves `x2`/`x3`/`x4`, calls `f_700161f670` when `x1` non-null | I |
| `0x70016188d0` | requires `x2`, chains `f_70015ef020` and `f_70016187c0`, returns 1 | C |
| `0x7001619080` | replaces pointer at `+0x5c0` with `+0x650` value via `f_70015ed330` | C |
| `0x70016190c0` | replaces pointer at `+0x118` with `+0x650` value via `f_70015ed330` | C |
| `0x7001619100` | walks `+0x5c0`/`+0x5a0`/`+0x118` chain checking flag `+0x38` | I |
| `0x7001619330` | dereferences both arguments then tails `f_7001619170` | I |
| `0x7001619840` | selects offset `0x1c8`/`0x1d0` by `x2`, stores LD64 at `x1` | C |
| `0x70016198c0` | clamps `f_700161f670` result to 5, indexes table at `+0x10` | I |
| `0x700161a730` | calls `f_70015ecc30` then `f_700161a7e0` with `0x3a` | C |
| `0x700161a7e0` | reads `+0x0`, calls `f_70015ec930` then tests `f_70015ed3c0` equal 1 | C |
| `0x700161a900` | iterates list via `f_70015ec930`, calls `f_700161e5d0` per item | C |
| `0x700161c340` | replaces `+0x0` via `f_70015eca30`, then calls `f_70015ec910` | C |
| `0x700161c420` | decodes field at `+0x24` in 1/2/3-byte ranges below `0x7ff` | I |
| `0x700161c6d0` | returns address of field `+0x750` | I |
| `0x700161c6e0` | returns constant 1 | I |
| `0x700161c6f0` | skips memcpy when `x2` equals `x1`, then returns 1 | C |
| `0x700161d110` | rejects length below `0x20`, memcpy, returns bit 0 | C |
| `0x700161d530` | duplicates `+0x18` via `f_7001554960`, frees `+0x20` via `f_7001553b30` | C |
| `0x700161d710` | releases pointer at `+0x10` via `f_7001554a00` | I |
| `0x700161d740` | copies `+0x18`, stores `x1` at `+0x560`, `x2` at `+0x568` | I |
| `0x700161d7d0` | virtual-calls slot `+0x8`->`+0xa0` and returns its value | I |
| `0x700161d880` | tails `f_700161d910` when `+0x30` non-null, else returns 1 | C |
| `0x700161da00` | tails `f_700161d910` or clears `+0x38` when `+0x30` null | C |
| `0x700161dd40` | switches on type at `+0x18` and dispatches through object | I |
| `0x700161dd90` | returns absolute value of `f_700161daa0` result | C |
| `0x700161df30` | returns absolute value of `f_700161ddb0` result | C |
| `0x700161e170` | compares `x0`/`x1` against `0x100` and `0xfe`, then 288 ops | I |
| `0x700161e5b0` | three-way compares `+0x18` of two double-dereferenced objects | I |
| `0x700161e600` | reads `+0x120`, calls `f_70016443a0`, raises error `0xf3` line `0xc22` | C |
| `0x700161ec90` | copies up to 4 bytes from `+0x158` into a local int | C |
| `0x700161ecd0` | compares ints and `+0x150` lengths, then tails memcmp on `+0x158` | C |
| `0x700161ed10` | reads `+0x490` and `+0xa8`, walks list, returns 1 | I |
| `0x700161ef90` | returns `+0xa8`->`+0x2e0`->`+0x18` value, zeroes `x2` | I |
| `0x700161f140` | looks up by `x1`, walks `+0x44`/`+0x5f4`, tails `f_7001620870` | I |
| `0x700161f3f0` | rejects length above `0x100`, memcpy into `+0x50`, tails `f_70015a7440` | C |
| `0x700161f460` | sets `+0x3c0` from `x1` (0 or at most `0x4000`) | I |
| `0x700161f490` | sets `+0x1840`/`+0x1850`/`+0x3e0` from `x1` bounded by `0x4000` | I |
| `0x700161f4e0` | frees `+0x0`, reallocates via `f_70015945f0`, stores flags `+0x128` | C |
| `0x700161f6c0` | three-way compares int fields at `+0x18` | I |
| `0x700161f6e0` | checks `+0x768` then frees list at `+0x760` with free | C |
| `0x700161fc80` | tails `f_700161fb20` with `+0xa8+0xb8` and length `0x20` | C |
| `0x70016207e0` | calls `f_7001620820` then sets byte `+0x2f0` to 1 | I |
| `0x7001620800` | sets byte flag at `+0x2ec` if not already set | I |
| `0x7001620820` | calls `f_7001593b00` with `0x141b6000`, then `f_7001593260` | I |
| `0x7001620870` | calls `f_70016209b0`/`f_70015ef520`, then `f_70016216f0` args 1,0,3 | C |
| `0x70016208f0` | requires `x1`, calls `f_70016209b0`/`f_70015ef520` then `f_70016216f0` `x3`=1 | C |
| `0x70016209b0` | returns address of field `+0x878` | I |
| `0x70016216f0` | returns address of field `+0x8c8` | I |
| `0x7001622020` | three-way compares LD64 of double-dereferenced `+0x0` | I |
| `0x70016220e0` | tails `f_70015ed3c0` on `+0x20` if non-null | C |
| `0x7001622100` | tails `f_70015ed3e0` on `+0x20` if non-null | C |
| `0x7001622110` | tails `f_7001601690` on field `+0x20` | I |
| `0x70016227b0` | checks flag bits at `+0x0`, compares names with strcmp/strcasecmp | C |
| `0x7001622a00` | reads `+0x18`->`+0x140`, calls `f_7001619080` and `f_70016190c0` | C |
| `0x7001622db0` | clears `+0x28` and `+0x78`..`+0x88` block after `f_7001624380` | C |
| `0x7001622fd0` | checks field `+0x62` of `+0x20` via `f_700161d1a0`, returns bool | I |
| `0x7001623030` | checks field `+0x66` of `+0x20` via `f_700161d1a0`, returns bool | I |
| `0x7001623090` | checks field `+0x5c` of `+0x20` via `f_700161d1a0`, returns bool | I |
| `0x70016230f0` | checks field `+0x5c` of `+0x20`, longer follow-up work | I |
| `0x7001623260` | iterates `+0x20` list, freeing entries via `f_700161e810` | I |
| `0x70016232c0` | iterates `+0x20` list calling `f_700161a900` per entry | I |
| `0x7001623320` | stores string pointer and length 9 at `+0x98` | C |
| `0x7001623350` | tails `f_7001623bb0` with length from `+0x88` | C |
| `0x7001623360` | tails `f_7001623bb0` with length from `+0x90` | C |
| `0x7001623370` | stores string and length 0xf at `+0x98` | C |
| `0x70016233b0` | stores string and length 6 at `+0x98` | C |
| `0x70016234d0` | returns whether `f_7001624a80` on `+0x18` reports above 0 | C |
| `0x7001623500` | calls `f_70015ef1c0`, tests `+0x140`->`+0x1c8`, calls `f_70016208f0` | C |
| `0x7001623580` | calls `f_70015ef1c0`, rechecks `+0x140`->`+0x1c8`, calls `f_70016208f0` | C |
| `0x7001623600` | calls `f_70015ef1c0`, tests `+0x140`->`+0x1d0`, calls `f_70016208f0` | C |
| `0x7001623680` | calls `f_70015ef1c0`, rechecks `+0x140`->`+0x1d0`, calls `f_70016208f0` | C |
| `0x7001623700` | allocates `+0xa8` via `f_70015ecc30` when null, then `f_7001619200` | C |
| `0x7001623750` | allocates `+0xa8` via `f_70015ecc30`, stores it, calls `f_7001619200` | C |
| `0x70016237a0` | allocates `+0xa8` via `f_70015ecc30` when null, then `f_7001619340` | C |
| `0x70016237f0` | allocates `+0xa8` via `f_70015ecc30`, stores it, calls `f_7001619340` | C |
| `0x7001623840` | checks `+0x18` and `+0x20` then calls `f_70015ac340` | C |
| `0x7001623950` | atoi argument then applies limits via `f_700161f460`/`f_700161f490` | C |
| `0x70016239b0` | atoi argument then calls `f_700161f4d0` on `+0x18` | C |
| `0x7001623a10` | scans option name with strncasecmp/strcmp over 1102 ops | C |
| `0x7001624e50` | zeroes a local option buffer then calls `f_700161ef90` | I |
| `0x7001624f40` | writes error `0x32` at `x4` and returns 0 when `x3` set | I |
| `0x7001624f60` | checks `x2` bit 12 and `x6`, then calls `f_700161ef90` | I |
| `0x7001625060` | writes error `0x32` at `x7` when `x4` set, returns 0/1 | I |
| `0x7001625090` | atomically increments counter at `+0x1d0`, returns previous above 0 | I |
| `0x7001625700` | checks version via `f_70015d3df0` then calls `f_700161d110` | C |
| `0x7001625a60` | reads `+0x770` mode, memcpy when length at least `0x20` | C |
| `0x7001625bd0` | increments `+0x1d0` counter then processes record, tails `f_70016261a0` | C |
| `0x70016261a0` | requires `+0x150` length and `x2` before processing buffer | C |
| `0x70016266a0` | reads `+0x1f0`, calls strlen, runs 1944-op body | C |
| `0x7001628770` | checks `+0x38` and `+0x510`->`+0x240`, stores `+0x718` | C |
| `0x7001628d70` | frees `+0xa8`->`+0x260` via `f_70015ed330` then clears it | C |
| `0x7001629380` | skips when `LD32[x0]` equals `0x300`, else calls `f_700161e600` | C |
| `0x700162cb30` | dispatches through callback at [`sp`]`+0x8`, else returns 1 | I |
| `0x700162cdd0` | reorders arguments and calls `f_700162ce10` with selector 2 | C |
| `0x700162d000` | dispatches via [`sp`]`+0x8`, stores `0x13` at `+0x60` | I |
| `0x70016308c0` | common error reporter: `f_70015932d0` with lib `0x14`, field `+0x64` | C |
| `0x7001630980` | adjusts count at `+0x6c` by `x1` and tests `+0x718` | I |
| `0x7001631780` | sets `+0x28` to 2 and calls `f_7001554620` with 0xb | C |
| `0x7001631830` | tests `+0x5c` against `0x24` when `+0xa8`->`+0x3d0` set | I |
| `0x70016321f0` | jump-table on (`+0x5c` - 0xc) up to `0x24`, clears `+0x98` | C |
| `0x70016338f0` | jump-table on (`+0x5c` - 2) up to `0x2b` | I |
| `0x7001636c30` | calls `f_700160c0f0` then `0x380`-byte handler returning `x19` | C |
| `0x7001637b50` | iterates `+0xb0`->`+0x120` list via `f_700160c670`/`f_700160c680` | C |
| `0x70016381a0` | on code `0x101` copies `LD16[+0xb0+0x10e]` into `+0x10c` | C |
| `0x7001638270` | calls `f_70016104d0` unless `x2` is `0x101`, then `f_7001637d70` | C |
| `0x70016387e0` | passes `+0x88`->`+0x8` and `+0x98` pair to `f_700160e2f0` | C |
| `0x7001638930` | calls `f_70016104d0` unless `x2` is `0x101`, then `f_70016110d0` | C |
| `0x700163aa70` | checks `+0xa8`->`+0x230` against `0x101`, then further field | C |
| `0x700163ad60` | checks `LD32[+0x8]` against `0x10000` then key-schedule calls | C |
| `0x700163b220` | validates `x1` ranges near `0x300`/`0x100`, fills `x20` | I |
| `0x700163b5d0` | maps `0x303` to `0x304` and calls `f_700163ad60` | I |
| `0x700163bcf0` | builds `0xfe` state, calls `f_7001617830` and `f_70016308c0` | C |
| `0x700163bfe0` | dereferences both arguments then tails `f_70015ee6b0` | I |
| `0x700163cfd0` | jump-table on (`+0x5c` - `0x13`) up to `0x17`, clears `+0x98` | C |
| `0x700163e790` | checks `+0xa8`->`+0x2a0`, else calls `f_7001617a20` with 0 | C |
| `0x700163f0b0` | calls `f_70016279e0` with `0x400` and returns whether nonzero | C |
| `0x700163f0e0` | jump-table on (`+0x5c` - `0x14`) up to `0x18`, returns 1 | I |

</details>
<details>
<summary><code>0x7001640000</code> – <code>0x700167ffff</code> · 371 functions</summary>

| Address | Role | Tag |
|---|---|---|
| `0x7001642520` | calls `f_7001617a20` then reads `0x40` bytes via `f_700161f550` | C |
| `0x7001642c50` | jump-table maps `x0` up to `0x78` to `0x28` or `0x1c20` | I |
| `0x7001642ca0` | calls `f_7001614cb0`, virtual-dispatches `+0x18`, tails `f_7001614d10` | C |
| `0x7001642d20` | calls `f_7001614e40`, maps protocol `0x10000` to codes `0x13`/`0x1d` | C |
| `0x7001643370` | calls `f_70015aa400` with `0x3a` then `f_7001643100` | C |
| `0x70016433f0` | validates `x1` up to `0x13` and length `0x1e` before memcpy | C |
| `0x70016436f0` | reads `+0x490`->`+0x1e` low bits, compares `x1` to `0x3000000c02c` | I |
| `0x7001643b30` | reads `+0x490`->`+0x198`/`+0x1a0`, calls `f_7001643bd0` | I |
| `0x7001644220` | runs key-schedule helpers when `f_70015a0b50` equals `0x198` | C |
| `0x7001644320` | chains `f_700156a620` and `f_700156bb90` then tails `f_7001643230` | C |
| `0x7001644350` | checks `+0xc`/`+0x10`, calls `f_700161a680` then `f_700159daf0` | C |
| `0x7001644480` | tests flags `0x30000` at `+0x490`->`+0x1c`, calls `f_70016454b0` | I |
| `0x7001644f40` | clears `+0x680`, checks version `0x301` and byte `+0x5d5` | C |
| `0x70016454b0` | requires `x2` and `+0xc`, calls `f_700161a680` and `f_70016445d0` | C |
| `0x70016459a0` | checks flag bit 1 at `+0x8`->`+0xc0`->`+0x60`, then `+0x490` | C |
| `0x7001645b40` | parses option string up to `0x27` with strchr and memcpy | C |
| `0x7001646e20` | checks `+0x1880` then calls `f_7001647e50` and key-schedule helpers | C |
| `0x7001647010` | calls `f_70015f8160` with `x2`+1 then `f_7001643bd0` | C |
| `0x7001647140` | checks `f_70015a0b50` equals `0x198` then calls `f_7001644220` | C |
| `0x7001647250` | calls `f_70016467b0` with zero args, then with `x4`=8 | I |
| `0x7001647340` | branches on `+0x490`->`+0x18` equal 2 into 647-op handler | C |
| `0x7001647e50` | runs `f_7001594260`/`f_70015a0b60` and branches on result 2 | C |
| `0x7001648600` | passes `+0x13c` and `+0x17c` to `f_7001648340` after `f_700161a6b0` | C |
| `0x7001648650` | calls `f_700161a6b0`/`f_700159daf0`, clears `+0x2e8`, returns value | C |
| `0x70016499e0` | stores error `0x73`, invokes callback `+0x7c0`, calls `f_700164a220` | C |
| `0x7001649f50` | checks group `0x30` size at least 1 then calls `f_7001555da0` | C |
| `0x700164a120` | requires `x1`/`x3`/`x4` then runs EC group helper chain | C |
| `0x700164a220` | requires `x0`/`x1`/`x2` then runs point-conversion helper chain | C |
| `0x700164a520` | requires `x0`/`x1`/`x2` then calls `f_70015575e0` group helper | C |
| `0x700164a5d0` | requires `x3`/`x4` then EC point helpers `f_7001556a70`/`f_7001556b50` | C |
| `0x700164a7f0` | requires `x0`/`x1` then `f_70015575e0` and `f_7001558d50` | C |
| `0x700164a8b0` | requires `x0`/`x1` then EC helpers `f_7001558d50`/`f_7001555720` | C |
| `0x700164ab30` | carries 64-bit sums across `x2` limbs of two arrays | I |
| `0x700164ac40` | propagates borrow across `x2` limbs of two arrays | I |
| `0x700164ad20` | adds limbs and stores 128-bit results through `x9` | I |
| `0x700164adf0` | shifts a 128-bit value right by `x0` bits | I |
| `0x700164afd0` | carries 64-bit sums across `x3` limbs, returns carry | I |
| `0x700164b1d0` | multiplies two 4-limb big integers into `+0x0` and `+0x70` | I |
| `0x700164b930` | multiplies 4-limb integers, stores product at `+0x30` | I |
| `0x700164bb10` | squares 4-limb integer `x1` into `+0x0` and `+0x70` | I |
| `0x700164c100` | squares 4-limb integer `x1` into `+0x30` | I |
| `0x700164c280` | assembles big-endian words from `x1` into `x2` permuted slots | I |
| `0x700164c9b0` | byte-swaps 16-byte block indexed by `x0`>>4, writes `x3` bytes | I |
| `0x700164cd90` | byte-swaps indexed block from `x1`/`x2`, writes 16 bytes at `x3` | I |
| `0x700164d170` | tails `f_70015c4030` or `f_70015c4270` depending on `x5` | I |
| `0x700164d190` | returns early when `x2` zero, else `0x3e0`-byte block routine | I |
| `0x700164d570` | XORs `x1` bytes with keystream into `x3`, updates counter `+0x0` | I |
| `0x700164d9b0` | fills index table at `+0x8` and links entries through `+0x14` | I |
| `0x700164dad0` | validates `x3`-`x2` length up to 7 then calls `f_700164dc20` | I |
| `0x700164dc20` | applies `f_700164df10` to columns 0..3 as a round | I |
| `0x700164ddd0` | returns when `x2` zero, needs `x3` at least 8, calls `f_700164dc20` | I |
| `0x700164df10` | mixes 64-bit lanes at `+0x20`/`+0x50`/`+0x70`/`+0xa0`, stores `+0xb0` | I |
| `0x700164e1d0` | processes `x1` & 7 bytes from `x0`+3, tails `f_700164ed30` | I |
| `0x700164fcf4` | calls `f_70009b6a1c` then `f_7001521270` on `+0x100`, returns bool | I |
| `0x700164fd1c` | virtual-calls `+0x120` vtable slot `+0x10`, tests result bit 0 | I |
| `0x70016500bc` | calls `f_7001655338`, `f_70009b6cc4`, `f_70009beba4`, returns 0 | I |
| `0x70016500dc` | reads `+0xa0` flag, checks `f_70009b6cc4` state `+0x8` against `0x19` | I |
| `0x700165027c` | checks `f_70009b6cc4` state `+0x8` against `0x19` and `0x2c` | I |
| `0x70016502a4` | calls `f_70009b6cc4` and tests field `+0x8` against `0x2c` | I |
| `0x70016502f0` | returns whether `+0x8` of `f_70009b6cc4` result equals `0x19` | I |
| `0x7001650310` | returns whether `+0x8` of `f_70009b6cc4` result equals `0x28` | I |
| `0x70016503b8` | dispatches virtual method at slot `+0x10` on object from `+0x30` | I |
| `0x7001650764` | forwards singleton sub-objects at `+0x210` and `+0x228` to `f_70000e3b50` | I |
| `0x7001650830` | releases object at `+0xb0` through its vtable slot `+0x10` | I |
| `0x70016508bc` | parses decimal string with strtol, forwards to `f_7000a8d6cc` | C |
| `0x7001650a40` | releases object at `+0xe0` through vtable slot `+0x10` | I |
| `0x7001650a8c` | releases object at `+0x60` through vtable slot `+0x10` | I |
| `0x7001650ad8` | empty stub returning zero | H |
| `0x7001650ae0` | clears byte flag `+0x2d0` and touches member at `+0x2e0` | I |
| `0x7001650b2c` | releases object at `+0xa0`, clears pointer at `+0x80` | I |
| `0x7001650cc0` | releases `+0x90` object and sets bytes at `+0x3a8` to one | I |
| `0x7001650e0c` | clears flags `+0x300`/`+0x318` and zeroes target from `+0x328` | I |
| `0x7001650eb4` | clears flags `+0x2b8`/`+0x2d0` and zeroes byte via `+0x2e0` | I |
| `0x7001650f4c` | consumes one-shot flag at `+0x3ad`, returns true once | I |
| `0x7001650f68` | returns byte `+0x7a` of object from `f_70009b6cc4` | I |
| `0x7001650fa8` | tests byte `+0x21` of `f_70009b8cf8` result | I |
| `0x7001650fd8` | compares byte `+0x40` and qword `+0x8` of `f_70009b8cf8` result | I |
| `0x7001651034` | empty stub returning zero | H |
| `0x700165103c` | assigns C string argument to member `+0x198` | C |
| `0x7001651078` | assigns C string argument to member `+0x1b0` | C |
| `0x70016510b4` | assigns C string argument to member `+0x1c8` | C |
| `0x70016510f0` | assigns C string argument to member `+0x1e0` | C |
| `0x700165112c` | assigns C string argument to member `+0x240` | C |
| `0x7001651168` | assigns C string argument to member `+0x258` | C |
| `0x70016511a4` | assigns C string argument to member `+0x2a0` | C |
| `0x70016511e0` | assigns C string argument to member `+0x2b8` | C |
| `0x700165121c` | assigns C string argument to member `+0x2e8` | C |
| `0x7001651258` | assigns C string argument to member `+0x300` | C |
| `0x7001651294` | assigns C string argument to member `+0x318` | C |
| `0x70016512d0` | assigns C string argument to member `+0x330` | C |
| `0x700165130c` | clears flag bytes at `+0x0` and `+0x18`, tears down nested objects | I |
| `0x7001652eec` | logs invalid online point, calls `nn::os::GetCurrentThread` and `f_7000573d04` | C |
| `0x7001654428` | stores comparison of arg `+0x50` at `+0x171` and sets `+0x170` | I |
| `0x7001655338` | resets `+0x3a8`..`+0x3ac`, calls `f_700165130c` and compares ranges | I |
| `0x70016555e0` | initialises small struct with zeros and float constants at `+0x14` | I |
| `0x7001655634` | converts five floats at +0..`+0x2c` to doubles, calls `f_7000574c40` | I |
| `0x700165569c` | compares float `+0x30` with `0xba5e` constant, reads `+0xc` | I |
| `0x70016556bc` | one-time static init of `RTTS_AHD` data under `__cxa_guard` | C |
| `0x7001655c38` | fills struct `+0x0`..`+0x48` with zeros and constants, stores `+0x27c` | I |
| `0x7001655ed4` | reads `+0x10`/`+0x28`, calls `f_7001678654`, writes 16 bytes at `+0x80` | I |
| `0x7001655ff4` | copies `0x40` bytes to `+0x30` then tail memmove to `+0x70` | I |
| `0x7001656048` | zeroes header fields then tail-calls `f_7001655c38` | I |
| `0x7001656310` | scales float vector from arg by scalar, exits when non-positive | I |
| `0x7001656460` | computes scaled float vector with fma using constant `0x4104` | I |
| `0x70016564c8` | zeroes field `+0x24` then tail-calls memset | I |
| `0x70016566c4` | copies 16-byte fields from `+0x760` holder into this | I |
| `0x7001656814` | copies `+0x760` holder fields and clears byte `+0x293` | I |
| `0x700165698c` | copies `+0x760` holder fields and stores arg at `+0x2b8` | I |
| `0x7001656b10` | state machine on `+0x188` calling `f_700165e274` and `f_7001657420` | I |
| `0x7001656c10` | looks up table entry by `+0x184` and reads `+0x188` | I |
| `0x7001656cd8` | loops `0x70`-stride over `+0x110`/`+0x114`, calls `f_7001656310` | I |
| `0x7001656ec4` | copies float vector from arg, stores at `+0x178`/`+0x180` | I |
| `0x7001656fa4` | computes tan-based angle and sets state `+0x188` to 1 | I |
| `0x70016571f4` | if state `+0x188` is not 1, calls `f_70016604f0` | I |
| `0x7001657330` | returns table entry indexed by `+0x184` from `f_7001661328` | I |
| `0x7001657370` | resolves indexed entry or fallback `+0x2e8`, stores at `+0x2d8` | I |
| `0x7001657400` | resets state `+0x188` to 0, clearing `+0x2b8` and `+0x2c1` | I |
| `0x7001657420` | state-gated update dispatching to `f_700165d370` and `f_7001678654` | I |
| `0x7001657690` | state update reading `+0x184`/`+0x188`, calls four helpers | I |
| `0x700165839c` | compares floats `+0x8` and `+0x2c6`, writes flags to `+0x174` | I |
| `0x7001658448` | large per-frame update over `+0x110`, calls five subsystems | I |
| `0x7001658b78` | large physics update with nested loop, calls `f_700165981c` | I |
| `0x700165981c` | inner float solver reading arg `+0x8`, returns vector | I |
| `0x7001659c70` | large state update ending with store of 1 at `+0xb4` | I |
| `0x700165a5b4` | big virtual update using asinf angles and `f_70013f1050` | I |
| `0x700165b6d8` | returns float `+0x94` of indexed entry's `+0x3040` object | I |
| `0x700165b768` | iterates `+0x184`-indexed entries calling `f_700165bd38` | I |
| `0x700165baa0` | clears `+0x2b4`, stores `f_70018c16b0` result at `+0x2bc` | I |
| `0x700165bd38` | tests byte `+0x2c5` then tail-calls `f_700165d370` | I |
| `0x700165c02c` | reads `+0x6e0` holder (`+0x28`/`+0x5c`), calls `f_7001824b74` | I |
| `0x700165c40c` | resets `+0x18c`, calls `f_7001824b74`(9) then `f_700165c160` | I |
| `0x700165c5a8` | returns pointer `+0x3048` of indexed entry | I |
| `0x700165c5f0` | tail-calls `f_70016604bc` on `+0x184`-indexed table entry | I |
| `0x700165c63c` | tail-calls `f_700165ee5c` on `+0x184`-indexed table entry | I |
| `0x700165c67c` | tail-calls `f_70016604d4` on `+0x184`-indexed table entry | I |
| `0x700165c6bc` | tail-calls `f_700165e680` with zeroed vector on indexed entry | I |
| `0x700165c708` | returns `+0x7c` inside indexed entry's `+0x3040` object | I |
| `0x700165c79c` | tail-calls `f_7001660430` on `+0x184`-indexed table entry | I |
| `0x700165c7e8` | virtual handler reading float vector at arg`+0x18`, tests `+0x94` | I |
| `0x700165c9fc` | compares indexed entry with `+0x2e8` fallback, returns flag | I |
| `0x700165ca58` | advances state `+0x188` from 1 to 0, calls `f_700165bd38` | I |
| `0x700165cecc` | copies struct from arg and writes doubles `0x4040` at `+0x74` | I |
| `0x700165d370` | dispatches over `+0x3010` list (max `0x3f`) to five handlers | I |
| `0x700165d780` | guards on `+0x3010` count then calls `f_70013ed340` | I |
| `0x700165dafc` | branches on `+0xa4` equal `0x34`, calls `f_7000de8094` | I |
| `0x700165dcf4` | links entry into `+0x3028` list and sets `+0xa0` bit | I |
| `0x700165ddf0` | tests `+0x3028`/`+0x3038` links, calls `f_7001675870` | I |
| `0x700165e0b4` | sets byte `+0x30a0` to 1, calls `f_700165e334`, clears `+0x30b4` | I |
| `0x700165e274` | compares `+0x8` with arg then calls `f_70013ee578` | I |
| `0x700165e334` | walks `+0x3030` list comparing `+0x3040`, calls `f_70016702f8` | I |
| `0x700165e4a0` | iterates `0xc0`-stride array at `+0x10` calling `f_700165e710` | I |
| `0x700165e680` | returns last `0xc0`-stride element whose `+0x88` float is positive | I |
| `0x700165e710` | computes interpolated float over `+0xc` count, calls `f_700165f170` | I |
| `0x700165ea10` | iterates `+0x3010` elements calling `f_700165e710` and `f_700165ee6c` | I |
| `0x700165ee6c` | builds event record id `0x4d` and calls `f_70005e6b40` | I |
| `0x700165eec0` | iterates `+0x3010` array calling `f_700165e710` | I |
| `0x700165f0a0` | converts float position over `+0xc` count to index | I |
| `0x700165f170` | clamps normalized position from `+0xc`, returns 0 when empty | I |
| `0x700165f23c` | writes `+0x3010` count out and returns base `+0x10` | I |
| `0x700165f260` | computes float curve through four `f_70013ee` helpers | I |
| `0x700165f760` | clamps float to -1.0 and blends with multiply chain | I |
| `0x700165fc00` | converts `+0xc` count and float to clamped integer index | I |
| `0x700165fe40` | samples `0x60`-stride element using float weight over `+0xc` | I |
| `0x7001660050` | wraps `f_700165fe40` with -1.0 float defaults | I |
| `0x7001660160` | weighted index from `+0xc` count, returns 3 when empty | I |
| `0x7001660320` | constructs object: stores owner, clears `+0x30a0`..`+0x30c4` | I |
| `0x7001660430` | reads float `+0x8c` of last `0xc0`-stride element | I |
| `0x70016604bc` | returns base `+0x10` when `+0x3010` count is nonzero | I |
| `0x70016604d4` | loads count `+0x3010` and base `+0x10` for caller | I |
| `0x70016604f0` | clears array and fills floats with 0.1-step interpolation | I |
| `0x70016607d8` | tests bit1 of `+0xb3` in last element, calls `f_70013f1050` | I |
| `0x7001660900` | stores first word to arg, tail memset `0x264` bytes at `+0x4` | I |
| `0x7001660920` | serialises state to arg, calls `f_70016604bc` and `f_70013ee578` | I |
| `0x7001660d4c` | bumps counter at `+0x0` up to 8, writes ring slot `+0x4c` | I |
| `0x7001660dd0` | pops `0x4c`-stride ring entries down to the index | I |
| `0x7001660e30` | memsets `0x198` bytes and initialises four counters | I |
| `0x7001660e70` | memsets `0x198` bytes then stores arg at `+0x14` | I |
| `0x7001660f10` | sets flag `+0x69` and copies 12-byte vector to `+0x70` | I |
| `0x7001660f30` | initialises count fields and tail-copies array to `+0x90` | I |
| `0x7001660f54` | fills `0x2a8` block with packed byte constants | I |
| `0x7001660fb0` | allocates `0x1c060` bytes, constructs, stores back-pointer at `+0x2d8` | I |
| `0x7001660ff0` | initialises large object with zeroed vector fields | I |
| `0x7001661328` | returns owner pointer stored at `+0x2d8` | I |
| `0x7001661340` | constructs sub-objects then tail-calls `f_7001660320` with `0x800` | I |
| `0x7001661520` | loops filling from `+0x760` source, clears `+0x3050` | I |
| `0x70016616e0` | installs `GameBallLighting` component and sets byte `+0x329` | C |
| `0x700166180c` | resets object via `f_7001480b94` and `f_7001660e30`, clears `+0x328` | I |
| `0x7001661b14` | checks state `+0x300`/`+0x310` then calls `f_7001678648` | I |
| `0x7001661c24` | state gate on `+0x300`/`+0x310` forwarding to `f_7001661b14` | I |
| `0x7001661d1c` | dispatches virtual method `+0x48` of object at `+0x329+0xe0` | I |
| `0x7001661de0` | fetches indexed entry twice and calls `f_700055a810` | I |
| `0x7001662140` | virtual update gated on `+0x175` bit6, runs `f_70016625b0`/`f_7001662804` | I |
| `0x7001662598` | returns `+0x258` of player object at `+0x350` | I |
| `0x70016625b0` | state-gated animation update calling `f_7001481798` and `f_7001481088` | I |
| `0x7001662804` | per-frame update reading `+0x3ac`, calls `f_7001664f8c`/`f_70016657f0` | I |
| `0x7001662f70` | state-2 branch calling `f_70016648d0`/`f_7001659c70`, stores `+0x2e0` | I |
| `0x7001663690` | runs `f_7001664440` then `f_7001664600` when `+0x329`/`+0x320` | I |
| `0x70016637b0` | scales float `+0x394` by 0.833 and tests `+0x32b` | I |
| `0x7001663878` | looks up `+0x1730` in `+0xa60` manager, calls six helpers | I |
| `0x7001663a40` | state-4 path calling six gameplay helpers when `+0x328` set | I |
| `0x7001664220` | player-state query using `+0x350`/`+0x258`, calls six helpers | I |
| `0x7001664440` | resets `+0x318`/`+0x320` and branches on `+0x300`/`+0x30c` | I |
| `0x7001664600` | state-3 distance computation with sqrt, calls `f_70016702f8` | I |
| `0x70016648d0` | large mode handler calling `f_700166b0b8` and `f_700165ca58`, stores `+0x331` | I |
| `0x7001664f40` | tests masked state `+0x300`==4 and compares arg with +1 | I |
| `0x7001664f8c` | per-frame dispatch of six calls gated by two predicates | I |
| `0x7001665090` | switches state `+0x300` to 3, calls `f_7001481494`/`f_700165f260` | I |
| `0x70016651a0` | state-dependent update pushing events via `f_70005e6b40` | I |
| `0x70016657f0` | queries player id `+0x258` through `f_70017651d0`/`f_700176612c` | I |
| `0x70016658bc` | compares id minus `0x25` through `f_70017651d0` helpers | I |
| `0x7001665970` | resolves entry then tail-calls `f_70016607d8` | I |
| `0x70016659d4` | state-4 branch driving five gameplay sub-calls | I |
| `0x7001665d10` | tests bit0 of `+0x10` and compares virtual id `+0xc` | I |
| `0x7001665d60` | calls `f_700166b0b8` and returns whether float is positive | I |
| `0x7001665e08` | tail-calls `f_700165e710` on entry indexed by `+0x184` | I |
| `0x7001665e48` | tail-calls `f_700165fe40` on entry indexed by `+0x184` | I |
| `0x7001665e80` | tail-calls `f_7001660160` on entry indexed by `+0x184` | I |
| `0x7001665ec0` | state-5 handler copying bytes and calling `f_70016662d0` | I |
| `0x70016662d0` | computes ratio of two floats from indexed entry | I |
| `0x7001666438` | gates on `f_70000a7870` then calls `f_70016662d0`/`f_700165569c` | I |
| `0x7001666588` | blends two float vectors through `f_70013eebbc`/`f_70013f1200` | I |
| `0x7001666798` | sets `+0x310` to 1 and tail-calls `f_7001664f8c` | I |
| `0x70016667c8` | resets `+0x310` and reinitialises via `f_7001666930` | I |
| `0x7001666930` | reinitialises trajectory: clears `+0x2c4`, calls `f_7001656fa4`/`f_7001656ec4` | I |
| `0x7001666b80` | copies player id to `+0x46c` and sets `+0x174` bit `0x2000` | I |
| `0x7001666bc0` | large setup routine calling six trajectory helpers | I |
| `0x7001667aa8` | compares float `+0x410` with arg via `f_700165f760` | I |
| `0x7001667b2c` | predicate over state `+0x300`, `+0x310` and `+0x30c` | I |
| `0x7001667ba4` | if `+0x348` set, calls `f_7001660f54` then `f_700165e4a0` | I |
| `0x7001667c80` | returns `+0x258` of object at `+0x358` | I |
| `0x7001667c98` | clears `+0x358` and writes -1.0f sentinels at `+0x368`/`+0x370` | I |
| `0x7001667ccc` | locomotion update calling `f_7001481494`, clears `+0x3b0` | I |
| `0x7001667fc4` | large anim blend calling `f_700165fe40` and `f_70013f1050` | I |
| `0x700166844c` | pose blend through `f_7001660160`/`f_700165fe40` then guard release | I |
| `0x7001668ba0` | resets `+0xc` then calls five helpers including `f_700165ca58` | I |
| `0x7001668dc0` | reads count `+0x1c` then indexes `0xc0`-stride array | I |
| `0x7001668e28` | dispatches pointer at `+0x300` or tests `+0x258` equal 1 | I |
| `0x7001669754` | reads `+0x718` block `+0x30`/`+0x38`, scales float `+0x39c` | I |
| `0x7001669928` | compares `+0x398` with `0x12`, queries three id helpers | I |
| `0x7001669a00` | stores two words at `+0x0`/`+0x3c`, calls `f_70013ec52c` | I |
| `0x7001669ae8` | matches player id `+0x258` and checks `+0x25c` equals 4 | I |
| `0x7001669b2c` | queries `+0x3038` holder and calls `f_70003490f4` | I |
| `0x7001669d88` | returns whether indexed entry has `+0x3038` pointer | I |
| `0x7001669da8` | tail-calls `f_70016607d8` on indexed entry | I |
| `0x7001669dbc` | returns whether 16-bit field `+0x30c8` is nonzero | I |
| `0x7001669de0` | returns whether float `+0x30b8` is not positive | I |
| `0x7001669e0c` | state-gated update calling `f_7001675b00` and `f_7001675870` | I |
| `0x7001669fd0` | finds matching `0xc0`-stride entry index, returns bool | I |
| `0x700166a040` | finds matching `0xc0`-stride entry, returns bool | I |
| `0x700166a0a4` | state-gated fair-ball prediction calling `f_700165b6d8`/`f_700165c708` | I |
| `0x700166a248` | state-gated positional query via `f_700165b6d8`/`f_700165c708` | I |
| `0x700166a3c0` | returns whether masked `+0x304` equals 4 | I |
| `0x700166a3d4` | tests sign of float `+0x3ac`, calls `f_700165b6d8` | I |
| `0x700166a51c` | checks `+0x32a` then reads `+0xa4` of `+0x3038` object | I |
| `0x700166a640` | large fielder decision looping list, calls `f_700166af5c` | I |
| `0x700166af5c` | state-gated (1 or 3) lookup returning 0 fallback | I |
| `0x700166b08c` | stores arg at `+0x358` and copies `0xb0` bytes to `+0x3e0` | I |
| `0x700166b0b8` | validates arg then queries indexed entry, returns 0 on bad input | I |
| `0x700166b264` | saves `x19`-`x28` then calls six helpers and returns vector | I |
| `0x700166b51c` | reads `+0x3ac` then calls `f_7001657330` and two helpers | I |
| `0x700166b61c` | calls `f_700166b264` then clears `+0x3ac` to zero | I |
| `0x700166b828` | reads `+0x148` record and subtracts 5 from its `+0x8` | I |
| `0x700166ba84` | computes a float via divide and fused multiply-add | I |
| `0x700166bb54` | polar coordinate helper using cosf, sinf and sqrtf | C |
| `0x700166c000` | clamps arguments in floats then calls `f_700166bb54` | I |
| `0x700166c170` | clears out-struct `+0x0`/`+0x8` and calls five helpers | I |
| `0x700166c534` | compares `+0x0`/`+0x8` fields of `x3`, returns 0 or 1 | I |
| `0x700166c600` | takes square roots of a vector then tails `f_70013f1050` | I |
| `0x700166c7a0` | calls `f_7001661328`, `f_7001657330` then `f_70013f1050` | I |
| `0x700166ca50` | loops over records counted at `+0xc`, decrementing the index | I |
| `0x700166d3c0` | 600-op routine calling `f_700166af5c` and four helpers | I |
| `0x700166dbbc` | reads `+0x370` then tails `f_700165eec0` | I |
| `0x700166dbf0` | copies data into member `+0x3e0` with memcpy | C |
| `0x700166dfb0` | 700-op routine calling `f_70013f1050`, `f_70013f16e0`, `f_7001666930` | I |
| `0x700166ea60` | branches on `+0x450` then calls `f_700166ed40` and five helpers | I |
| `0x700166ed40` | shared 63-caller helper calling `f_7001657330` and `f_70013f13b0` | I |
| `0x700166f15c` | returns 0 unless `+0x30c`==2 and `+0x3038` set | I |
| `0x700166f1d0` | reads state `+0x300`/`+0x310` and calls sqrtf | C |
| `0x700166f400` | calls `f_7001661328`, reads its `+0x0`, then `f_700165fe40` | I |
| `0x700166f524` | sets state `+0x304`=2 and `+0x310`=14, then `f_70000a7360` | I |
| `0x700166f640` | tests two predicates then reads the `+0x304` state | I |
| `0x700166f6d0` | checks `+0x30c`==4 and `+0x304`==2, calls `f_70005e6b40` | I |
| `0x700166f790` | returns early unless `+0x300`==1 and `+0x310`==2 | I |
| `0x700166f8f4` | returns `+0x258` of the object at `+0x360` | I |
| `0x700166f90c` | compares records at `+0x710` and `+0x760`, returns 0/1 | I |
| `0x700166f99c` | returns the `+0x8c` field, or minus one on miss | I |
| `0x700166f9c4` | reads a count from stack and scales by `0xc0` stride | I |
| `0x700166fab4` | zeroes stack `+0x1c` and reads float pair of `+0x760` | I |
| `0x700166fbc0` | returns `+0x8c` of a helper lookup, clamped by `+0x3ac` | I |
| `0x700166fc0c` | computes (`+0x39c` - max(`+0x3ac`,0)) divided by `+0x3cc` | I |
| `0x700166fd80` | returns 1 when `+0x308`==2, else checks `+0x3010` | I |
| `0x700166fdd0` | returns 1 when `+0x308`==1, else checks `+0x3010` | I |
| `0x700166fe20` | subtracts clamp of `+0x3ac` from `+0x36c`, floors at -1 | I |
| `0x700166fe48` | gated by `+0x329`; tests `+0x300`==1 and `+0x310`==2 | I |
| `0x700166ff38` | stores vtable`+0x10` at `+0x0` then tails `f_70016700c8` | I |
| `0x700167008c` | destructor: sets vtable, calls `f_70016700c8`, then frees | C |
| `0x70016700c8` | replaces the pointer at `+0x0` and frees the old one | C |
| `0x70016702f8` | copies `+0x40`/`+0x48` floats unless `+0xa2` bits `0x60` | I |
| `0x7001670378` | allocates `0x80`-byte object, calls `f_70016708dc`, dispatches virtual | C |
| `0x70016703b8` | virtual-calls slot `+0x10` of the object at `+0x428` | I |
| `0x7001670400` | allocates `0x3100`-byte array with 9-entry header, builds contents | C |
| `0x7001670660` | initialises state `+0x300`/`+0x308`/`+0x310` and field `+0x4f4` | I |
| `0x70016708dc` | constructs object: stores vtable, operator new[], memset | C |
| `0x7001670f44` | reads `+0x329` flag, calls six helpers, tails `f_7000a60a3c` | I |
| `0x7001671588` | sets fields `+0x24`=`0x2ed` and `+0x70`=`0x12`, zeroes neighbours | I |
| `0x70016715b0` | destructor: resets vtable, frees `+0x8`, tails `f_70005e69d0` | C |
| `0x70016716fc` | deleting destructor: calls `f_70016715b0` then frees the object | C |
| `0x7001671720` | selects `0x260` or `0x5a8` offset from flag bit, tails `f_7001660320` | I |
| `0x700167191c` | clears `+0x184` of object at `+0x8`, tails `f_7001660320` | I |
| `0x7001671b40` | render setup reading `+0x560` pointer, `+0x329` flag, offset `0x23c9` | I |
| `0x7001671c90` | clears byte `+0x41` of 30 records at `+0x10`, stride `0xa0` | I |
| `0x7001671d94` | appends a 20-byte entry at `+0x10` while count `+0x18` < 30 | I |
| `0x7001671e14` | sets byte `+0x42` of record count-1, stride `0xa0` | I |
| `0x7001671e50` | clears byte `+0x40` of 30 records with stride `0xa0` | I |
| `0x7001671e98` | reads `+0x300`/`+0x310` state and takes a square root | I |
| `0x7001671f7c` | walks pointer chain `+0x230` to `+0x560`, compares `+0xe0` | I |
| `0x7001672000` | wrapper guarding on `+0x22` then calling `f_70016720a0` | I |
| `0x70016720a0` | very large per-frame update, 1508 ops, six helper calls | I |
| `0x7001673894` | reads game state then calls `f_7001664f40` and `f_70000a7360` | I |
| `0x7001673db0` | posts event `0x5e` with three arguments | I |
| `0x7001673e14` | posts event `0x10d` with argument 0 | I |
| `0x7001673e54` | posts event `0xda` with argument 1 | I |
| `0x7001673e98` | posts event `0x43` with no argument | I |
| `0x7001673ee0` | compares the `+0xc` type id against the table at `+0x9e8` | I |
| `0x7001673f30` | tests byte `+0xb` in range `0x2b`..`0x2d` against table `+0x808` | I |
| `0x7001673fa8` | builds an event payload from the caller frame, calls `f_70005e6b40` | I |
| `0x70016740a8` | posts event `0x66` carrying two object handles | I |
| `0x7001674100` | accumulates floats starting from -1.0, 236 ops | I |
| `0x70016744c0` | constructs a `BallObject` and stores double 32.0 at `+0xe4` | C |
| `0x7001674708` | lazily allocates the `0x1950`-byte object at `+0x520` | C |
| `0x70016748c8` | constructs three `0x650`-byte sub-objects at +0/`+0x650`/`+0xca0` | I |
| `0x7001674920` | destroys sub-objects at `+0xca0`/`+0x12f0` and frees them | C |
| `0x7001674974` | reads the `+0xaa0` flag then dispatches virtual slot `+0x50` | I |
| `0x70016749f8` | virtual-calls slot `+0x20` on three sub-objects | I |
| `0x7001674a60` | indexes the `0x650`-stride array and forwards to `f_70014835dc` | I |
| `0x7001674ac8` | calls `f_7001488560` on the `+0x520` sub-objects | I |
| `0x7001674bf0` | allocates `0xab0` bytes, constructs it, registers with `f_70005e6830` | C |
| `0x7001674ccc` | destroys object at `+0x528` via `f_70005e69d0` then frees | C |
| `0x7001674d8c` | resets three `0x390`-stride records of the object at `+0x528` | I |
| `0x7001674dc4` | gated by `f_70000a8190`, resets three `0x390`-stride records | I |
| `0x7001674e10` | constructor: zeroes `+0x300`..`+0x314`, stores `+0xa94` | I |
| `0x7001674f9c` | resets records at +0, `+0x390` and `+0x720` | I |
| `0x7001674fc8` | indexes `0x390`-stride record, calls `f_700167608c` and `f_7001676174` | I |
| `0x700167500c` | dispatches virtual slot `+0x148` on the object at `+0x688` | I |
| `0x7001675098` | compares owner `+0x308` field `+0xe58` with `x1`, then flags | I |
| `0x7001675120` | returns immediately when `x2` is null, else 267-op body | I |
| `0x700167557c` | 36-caller float helper with no direct calls | I |
| `0x7001675870` | 29-caller wrapper reading `+0x760` and calling `f_700167557c` | I |
| `0x7001675a0c` | measures 2D offset against `+0x30`/`+0x38`, calls `f_700167557c` | I |
| `0x7001675b00` | calls `f_7000de8094` then `f_700167557c` over 250 ops | I |
| `0x7001675f40` | clears `+0x14`/`+0x1c` of a record after two lookups | I |
| `0x7001676008` | clears `+0x1c` of the object reached via `+0x308`/`+0x10c0` | I |
| `0x700167608c` | fills the `+0x360` record with constants 1..6, tails `f_7001657370` | I |
| `0x70016760c4` | reads record `+0x360` fields `+0x258`/`+0x25c`, calls five helpers | I |
| `0x7001676174` | updates record `+0x360` using `+0x25c`, five helper calls | I |
| `0x7001676644` | computes an angle with acosf over `0x70`-byte rows at `+0x114` | C |
| `0x7001676884` | large update using `+0x314` mode and the `+0x360` record | I |
| `0x70016770f4` | vtable slot 2: sin/acos maths then frees itself | C |
| `0x7001677ca0` | sets flag `+0x50` and computes cos/sin when `x3`==`0x13` | C |
| `0x7001677f8c` | clears `+0x4f`/`+0x50` then cos/sin placement maths | C |
| `0x700167823c` | builds a 3D vector at `+0x0` with cos/sin helpers | I |
| `0x7001678654` | picks `+0x64` or `+0xea0+0x28` then calls `f_7001822a34` | I |
| `0x7001678e20` | returns true when `+0x56` and `+0x4e` are both zero | I |
| `0x70016791f8` | checks masked type `+0x8`==4 and `+0x1c` against 0.25 | I |
| `0x70016792b8` | checks `+0x8` in 9..12 and compares `+0x20` to 0.25 | I |
| `0x70016793c8` | pulls sub-objects from `x1` `+0x78`/`+0xc0`/`+0xf8`, tests `+0x35` | I |
| `0x700167963c` | thresholds `+0x1c`/`+0x20` at 0.1672, tails `f_70013f1090` | I |
| `0x7001679b2c` | scales `+0x40` by 57.5, clamps at -4, then cos/sin | C |
| `0x7001679cdc` | zeroes `0x50`-byte struct, copies `x1` fields, tails `f_7001679d18` | I |
| `0x7001679d18` | huge ball-flight routine, 1929 ops, six helper calls | I |
| `0x700167fdd4` | indexes a 128-entry table from `+0x418`*3 and `x1` | I |

</details>
<details>
<summary><code>0x7001680000</code> – <code>0x70016bffff</code> · 337 functions</summary>

| Address | Role | Tag |
|---|---|---|
| `0x7001680870` | azimuth computation with sinf/cosf, returns 1 or 15 | C |
| `0x7001680b34` | gated on `+0x4e`, calls `f_70018c1870` and `f_70000bbad0` | I |
| `0x7001680f44` | large hit routine indexing the `+0xd68` table by signed int | I |
| `0x700168237c` | reads record `+0x78` and branches on byte `+0x15` | I |
| `0x7001682574` | sets flag bit 1<<(`+0x8`) at `+0x1b0` and `+0x1c0` | I |
| `0x7001682840` | zero-initialises `+0x0`..`+0x38` and `+0x7c0`..`+0x7d0` | I |
| `0x70016828f0` | walks the `+0x38` count down then resets it to 0 | I |
| `0x7001682950` | appends `x1` at `+0x0` while count `+0x38` is under 7 | I |
| `0x7001682990` | tails `f_70016829b0` only when `+0x7cc`==1 | I |
| `0x70016829b0` | main update: memcpy plus `f_7001687700`/`f_70016875b0`, sets `+0x7cc` | C |
| `0x70016830fc` | clears the `+0x7cc` busy flag to 0 | I |
| `0x7001683110` | gated on `+0x4d8`, resets child container `+0x7c0`..`+0x7d0` | I |
| `0x7001683488` | frees the buffer at `+0x8` and clears `+0x0` | C |
| `0x70016834c0` | frees the buffer at `+0x8` and clears `+0x0` | C |
| `0x70016834f8` | frees the buffer at `+0x8` and clears `+0x0` | C |
| `0x7001683530` | reallocates the buffer owned by `+0xff0` then tails `f_7001387008` | C |
| `0x70016836c0` | builds a `0x140`-byte record via `f_7001686244`, branches on `x2`==5 | I |
| `0x7001683ae0` | queries geometry with flags/4 and takes sqrtf of the result | C |
| `0x7001683c40` | writes byte `x1` into the `+0xff0` buffer at offset `x0`*32 | I |
| `0x7001683c60` | reads `+0xef8` and logs via puts and `f_7000574c40` | C |
| `0x7001683f90` | iterates the null-terminated list at `x20`, calls `f_70005e6b40` | I |
| `0x7001684070` | 2112-op builder; allocates via `f_700055a820`, ends freeing | C |
| `0x7001686244` | memcpy of the `0x140`-byte record `x1` from the `+0x38` table | C |
| `0x70016864c8` | builds a transform, storing `+0x30` and `+0x38` from helpers | I |
| `0x70016867dc` | copies the float pair at `x1+0x1c`, calls `f_70013f060c` | I |
| `0x7001686af8` | initialises the `+0x150` block, clears `+0x6c` and `+0x26c`/`+0x274` | I |
| `0x7001686ed8` | variant initialiser of the `+0x150` block, clears `+0x4db` | I |
| `0x700168715c` | sets basis vectors `+0xe8`/`+0xf0` and copies `+0x128` to `+0xc8` | I |
| `0x70016872a0` | virtual update: memcpy `0x140` bytes from `+0x150` | C |
| `0x70016875b0` | gated by `+0x4d9`, stores `+0x480`, calls `f_70016867dc` | I |
| `0x7001687700` | state machine on `+0x438` using a 9961472.0 threshold | I |
| `0x7001687d50` | computes signed distance of the `+0x8` pair, compares to 0.5 | I |
| `0x7001687dd8` | hit computation using `x1+0x78`/`+0xf8`, calls `f_7001688344` | I |
| `0x7001688344` | computes square root of distance from record `+0x78` | I |
| `0x700168850c` | interpolates `+0x8`/`+0xc`/`+0x24` by 0.75 and 0.5 | I |
| `0x7001688538` | normalises `+0x8`/`+0xc` differences by 0.75 and 0.5 | I |
| `0x700168856c` | tests `+0x8` against a ±0.75 window with 0.1206 slop | I |
| `0x7001688650` | zeroes `+0x8`/`+0x24` and derives a scale from 0.0831 | I |
| `0x70016886a8` | allocates `0x48`-byte object and sets float `+0x10`=62.9 | C |
| `0x7001688740` | frees the pointer at `+0x58` and clears the slot | C |
| `0x7001688770` | copies the `+0x760` timestamp into `+0x14` and `+0x1c` | I |
| `0x7001688830` | stamps time from `+0x760` with `x1`/`x2` arguments | I |
| `0x7001688998` | builds a spline object and sets type `+0x60`=2 | I |
| `0x7001688c78` | builder variant setting type `+0x60`=2 | I |
| `0x7001688e6c` | builder setting type `+0x60`=1 and double 0.0078125 | I |
| `0x7001689140` | builder variant setting type `+0x60`=1 | I |
| `0x7001689328` | computes squared distance between `+0x40` points with gravity term | I |
| `0x700168940c` | copies the `+0x40` pair to `+0x4c`, sets flag `+0x9c` | I |
| `0x70016894d0` | measures `+0x40` vs `+0x30` distance or clears the state block | I |
| `0x700168958c` | releases the object at `+0x28` via `f_700058d1e0` | I |
| `0x70016895c4` | destroys and frees the object at `+0x28` | C |
| `0x7001689630` | walks the list at `+0x28` with `f_700055b040` | I |
| `0x70016896b4` | resets skin fields: masks `+0x10`&`0xf000` and `+0x12`&`0xfc00` | I |
| `0x7001689720` | tears down the node list at `+0x38`, freeing nodes | C |
| `0x70016898e8` | zero-initialises `+0x28`..`+0x48` and stores `x8` at `+0x40` | I |
| `0x7001689910` | unlinks and destroys nodes of the list at `+0x28` | I |
| `0x7001689994` | zero-initialises a `0x20`-byte header then tails `f_70016899b0` | I |
| `0x70016899b0` | frees the array stored at `+0x10` of a record | C |
| `0x7001689b34` | copies records indexed by byte `+0x20e`; new[] and memset | C |
| `0x7001689c68` | evaluates a curve with powf over the list at `+0x10` | C |
| `0x7001689ef8` | curve wrapper calling `f_7001689c68` and powf | C |
| `0x700168a154` | blends curve values via `f_70013f01b0` and `f_70013f0190`, 302 ops | I |
| `0x700168a6a8` | scales input by 0.5859/0.2988 then calls `f_700168a154` | I |
| `0x700168a970` | re-parameterises a curve: memcpy, powf, tail `f_70012fcae4` | C |
| `0x700168ac10` | zero-initialises `+0x0`..`+0x110` and writes -1.0 doubles | I |
| `0x700168ac68` | same zero-init then builds a list head at `+0x124` | I |
| `0x700168ae1c` | sets header constants at `+0xd4` and tails `f_700168aed0` | I |
| `0x700168aed0` | tears down buffers at `+0x130` via `f_70012ab290` and free | C |
| `0x700168b300` | looks up `x1` in tables at `+0x8`/`+0x18`, clears `+0xc` | I |
| `0x700168b590` | rebuilds the table stored at `+0x120` | I |
| `0x700168bf20` | inserts a 16-byte entry into the `+0x100` array with memmove | C |
| `0x700168c2f8` | toggles byte `+0x104` of the object at `+0x310`, returns changed | I |
| `0x700168c3ac` | validates `x1` then calls `f_700168b300` and `f_700168bf20` | I |
| `0x700168c530` | queries the entry for `x1` and writes the result to `x2+0x0` | I |
| `0x700168c69c` | stores a 16-byte pair at `+0x130` and flag `+0x318` | I |
| `0x700168c94c` | memsets `0x142` bytes to `0xff` then calls `f_70017c33b4` | C |
| `0x700168d1a0` | guards on the `+0xfd8` flag then calls `f_700168d510` | I |
| `0x700168d244` | constructs a player record at stride `0x2018` via `f_700168ac68` | I |
| `0x700168d510` | destroys the object at `+0x310` then frees its sub-buffers | C |
| `0x700168e390` | allocates a 4-element vector via `f_70011ce3d0`, tail `f_700168e5c4` | C |
| `0x700168e5c4` | builds a list from `+0xd00` using operator new | C |
| `0x700168ecb8` | gated on `+0x2880`, allocates via `f_700168e5c4` | C |
| `0x700168ee20` | face-scan unpack: flags 1 and 100, calls `f_700168e750` | I |
| `0x700168ee80` | runs six player setters and sets `+0xf0`=`0xff` | I |
| `0x700168f2f0` | tokenises a name with strtok and compares via strcasecmp | C |
| `0x700168f360` | tokenises, strcasecmp match, then strncpy copy | C |
| `0x700168f470` | tokenises and forwards the matched token to `f_700168e0e0` | C |
| `0x700168f790` | parses a quad string with strtok, strcasecmp and strncpy | C |
| `0x7001691da0` | loops storing scaled floats with constants 0.7969/0.3984/0.5 | I |
| `0x700169256c` | conditionally destroys the sub-object at `+0x2038` | I |
| `0x7001692a10` | destroys each vector element then frees the buffer | I |
| `0x7001692f80` | destroys a vector of 24-byte elements and frees it | I |
| `0x7001693064` | grows a 24-byte element vector with new and memmove | I |
| `0x70016931fc` | constructs a `std::string` copy from strlen and memmove | C |
| `0x7001693318` | constructs a `std::string` copy then chains to `f_7001693434` | C |
| `0x7001693440` | conditionally destroys the sub-object at `+0x2018` | I |
| `0x700169345c` | conditionally destroys the sub-object at `+0x2058` | I |
| `0x7001693478` | sets the flag byte at `+0x21cc` for record `x1` | I |
| `0x7001693a64` | releases the two owned pointers at `+0x2710` and `+0x2718` | I |
| `0x7001693ae0` | forwards the pointer at `+0x310` when it is set | I |
| `0x7001693af4` | allocates a `0x800`-byte aligned block then constructs the object | I |
| `0x7001693bc0` | large `CreatePlayer` constructor filling fields and building player parts | I |
| `0x7001695be8` | dispatches part construction to `f_700169abb0`, `f_700169b150`, `f_700169b8b0` | I |
| `0x7001695da4` | submits geometry through the renderer handle at `+0x2750` | I |
| `0x70016967d0` | builds a render state for a part then submits it | I |
| `0x70016971a0` | calls `f_7001695da4` then dispatches virtual slot `+0x18` | I |
| `0x70016973b8` | builds a GPU draw state and submits the part | I |
| `0x7001697610` | resizes a vector with `MemAlign` and fills it | I |
| `0x7001697758` | normalises colour bytes and packs 10-bit fields at `+0x4` | I |
| `0x7001697950` | formats the eye-accessory controller name and looks it up | C |
| `0x7001697a10` | builds a part from six 0x17c2xxx mesh accessors | I |
| `0x7001697e28` | copies and unpacks 9-bit and 2-bit fields from `+0x70` | I |
| `0x7001697f80` | maps the descriptor at `+0xb8` into slots `+0x30` and `+0x68` | I |
| `0x7001698360` | large part builder converting colours and fixing up meshes | I |
| `0x7001699420` | table-driven range test on `x0` minus `0x88` returning 0 or 1 | I |
| `0x7001699470` | table-driven classify of `x0` minus `0x20` returning 0 to 3 | I |
| `0x70016994b0` | walks a list by `+0x48` looking for a value in range | I |
| `0x7001699590` | large part builder using the range classify helpers to pick a mesh | I |
| `0x700169ab70` | table-driven classify of `x0` minus 0xa returning 0 or 1 | I |
| `0x700169abb0` | builds a mesh from the descriptor indexed at `+0xb8` | I |
| `0x700169b150` | forwards a prepared buffer to `f_70017c2fb8` | I |
| `0x700169b730` | stores a 4-byte and 2-byte value into `+0x10` and `+0x14` | I |
| `0x700169b8b0` | builds colour and vertex data then stores it via `f_700169b730` | I |
| `0x700169c338` | forwards a buffer to `f_70013f1050` with the `+0xff8` pointer | I |
| `0x700169c4f0` | clears a buffer with memset then builds via `f_700169c338` | I |
| `0x700169c94c` | writes defaults `0x100`, `0x80`, 1, `0x13` to four outputs | I |
| `0x700169c970` | sets `0x200`/`0x100`/9/5 then copies `0x114` bytes | I |
| `0x700169c9c4` | builds a cache key from two hashes and loads the part | I |
| `0x700169cc80` | frees each node in the list bounded by `+0x0` and `+0x8` | I |
| `0x700169cd50` | destroys a list of elements with free | I |
| `0x700169ce20` | compares a string key with memcmp for a map lookup | I |
| `0x700169d050` | reallocates a 24-byte element vector and moves the elements | I |
| `0x700169d4b0` | loads hair colour presets from JSON into a map | C |
| `0x700169d8c0` | allocates and fills a vector of hair colour presets | I |
| `0x700169dbd0` | frees a vector of preset strings | I |
| `0x700169dcb0` | destroys a hash map, running string destructors then freeing buckets | I |
| `0x700169de30` | hashes a string key then searches via `f_700169df90` | I |
| `0x700169df90` | probes hash buckets with memcmp and grows via `__next_prime` | C |
| `0x700169e2d0` | allocates a bucket array sized by rounding up | I |
| `0x700169e530` | inserts a string key into the map, growing when full | I |
| `0x700169e990` | resets a `0x29e`-byte block to `0xff` and sets floats at `+0x320` | I |
| `0x700169ead8` | converts a byte to a float by dividing by 255 | I |
| `0x700169ec14` | packs three 0-255 channel bytes into a 3-bit field at `+0x2` | I |
| `0x700169ed30` | initialises the colour descriptor fields at `+0x20`, `+0x24`, `+0x34` | I |
| `0x700169f2bc` | returns the constant `0x12` | I |
| `0x700169f2d0` | sums counts across an index range bounded by `0x11` | I |
| `0x700169f340` | maps a layer and index pair to a flat table offset | I |
| `0x700169f440` | clamps the index against the count at `+0x98` and stores it | I |
| `0x700169f500` | loads the entry at `+0x848` and forwards it | I |
| `0x700169f530` | decrements the per-entry counter at `+0x4` | I |
| `0x700169f600` | pushes or pops a node on the free list at `+0x100` | I |
| `0x700169f7f0` | validates the entry count at `+0x108` then tail-calls `f_700169f930` | I |
| `0x700169f930` | sets the busy flag at `+0xa8` from the count comparison | I |
| `0x700169fa40` | checks the entry count against `+0xac` and reports status | I |
| `0x700169fb80` | counts selected entries by summing bit 0 at `+0x127` | I |
| `0x700169fc8c` | sets the dirty flags `+0xb0` and `+0xb2` when the index changes | I |
| `0x700169fcf0` | updates the 2-float field at `+0xcc` from the `+0xa8` state | I |
| `0x70016a0030` | builds a transform and submits it to `f_70013f0078` | I |
| `0x70016a0420` | writes a repeated 16-bit value into the layer descriptor | I |
| `0x70016a0780` | clamps layer values and clears the field at `+0x9c` | I |
| `0x70016a09f0` | adjusts a value and sets the dirty flag `+0xb0` | I |
| `0x70016a0b10` | adjusts a layer value and marks `+0xb0` dirty | I |
| `0x70016a0cf0` | stores three channel bytes at `+0xc6` and clears two bits at `+0xcb` | I |
| `0x70016a0ee0` | stores `+0xc9` and sets bit 6 of `+0xcb` | I |
| `0x70016a1000` | handles layer types 1 and 2 and marks `+0xb0` and `+0xb2` | I |
| `0x70016a11d0` | redraws a layer, clearing `+0x5eda` and rebuilding geometry | I |
| `0x70016a1650` | emits a transformed quad through the 0x13f0xxx draw helpers | I |
| `0x70016a1f10` | draws using the 16-bit pair at `+0x2` and `+0x4` | I |
| `0x70016a2080` | draws the geometry of the active entry at `+0x100` | I |
| `0x70016a2400` | builds a matrix with `f_70016a5560` and returns rounded ints | I |
| `0x70016a2504` | returns the 16-bit id at `+0x110` plus `0x18` times n | I |
| `0x70016a2550` | converts the 16-bit pair at `+0xb6` and `+0xb8` to floats | I |
| `0x70016a26d0` | sums the 16-bit entries starting at `+0xba` | I |
| `0x70016a27e0` | reads and converts the 16-bit values from `+0xbe` | I |
| `0x70016a28e0` | sums the 16-bit entries at `+0xc0` and `+0xc2` | I |
| `0x70016a29f0` | converts the 16-bit value at `+0xc4` to a float | I |
| `0x70016a2af0` | writes a 4-byte colour from the entry selected at `+0xac` | I |
| `0x70016a2d10` | returns 0, 1 or 2 from bits 5 and 4 of `+0xcb` | I |
| `0x70016a2e00` | returns 1 when bit 6 of `+0xcb` is set | I |
| `0x70016a2ee0` | iterates the layer list at `+0x100` up to the count | I |
| `0x70016a3024` | calls the clipboard reset then refreshes with zero | I |
| `0x70016a3050` | clears the list at `+0xbc90`, sets `+0xb1`, then redraws | I |
| `0x70016a3160` | marks both dirty flags and refreshes the entry counts | I |
| `0x70016a3710` | rebuilds the layer list at `+0xbc90` and draws it | I |
| `0x70016a3bf0` | emits the list geometry through the `0x13f0` helpers | I |
| `0x70016a4194` | tests whether the `+0xbc90` count exceeds 1000 minus `+0x108` | I |
| `0x70016a41d0` | pops the list at `+0xbc90` and rebuilds it | I |
| `0x70016a44a0` | tests whether the entry count is below 1000 | I |
| `0x70016a4560` | pops an entry and redraws the remaining list | I |
| `0x70016a4b68` | returns whether `+0x108` is below `0x3e8` | I |
| `0x70016a4b80` | checks the list head count then refreshes the state | I |
| `0x70016a4d80` | moves a 16-bit entry within the table at `+0x100` | I |
| `0x70016a5560` | builds a quad from the 16-bit pair and draws it | I |
| `0x70016a57a0` | toggles a per-layer flag and redraws the layer | I |
| `0x70016a5a40` | moves an entry up when at least two exist | I |
| `0x70016a6140` | moves an entry down when at least one exists | I |
| `0x70016a6320` | reports whether the layer list holds a valid indexed entry | I |
| `0x70016a6460` | looks up the entry at `+0xac` in the list at `+0x100` | I |
| `0x70016a65d0` | looks up a list entry with bounds checks on `+0xac` | I |
| `0x70016a66ec` | applies a rotation step and marks `+0xb0` dirty | I |
| `0x70016a678c` | adjusts the float at `+0x68` by a sign and clamps near 0.5 | I |
| `0x70016a6838` | computes a clamped 0-to-1 ratio pair stored at `+0x74` | I |
| `0x70016a6870` | scales a point by 0.5 and dispatches virtual slot `+0x20` | I |
| `0x70016a69fc` | computes a scaled offset then tail-calls `f_70016a6870` | I |
| `0x70016a6a3c` | clamps two ratios then tail-calls the transform helper | I |
| `0x70016a6ac0` | submits the rect at `+0x74` through `f_70012e778c` | I |
| `0x70016a6d2c` | builds a type-2 render state from `+0x300` and submits it | I |
| `0x70016a71c0` | validates the index then draws entry `x1` | I |
| `0x70016a7360` | builds geometry and warns when the technique is null | C |
| `0x70016a7bb0` | draws entry `x1` through `f_70016a7360` | I |
| `0x70016a7dd0` | reports entry flags at `+0x1e` and an inversion byte | I |
| `0x70016a7f80` | passes the object at `+0x208` to `f_70016a71c0` | I |
| `0x70016a81d8` | iterates `0x18`-byte entries at `+0x108` and draws each | I |
| `0x70016a8630` | matches a type field at `+0xc` and draws matching entries | I |
| `0x70016a8ef0` | draws the edit selection when `+0xa4` equals 1 | I |
| `0x70016a9244` | switches the edit mode at `+0xa4` and marks `+0xb0` | I |
| `0x70016a9280` | resumes editing mode using the stored `+0x9c` state | I |
| `0x70016a98f0` | renders all layers in the list at `+0xbc90` | I |
| `0x70016a9d9c` | draws one layer by index after the `+0x98` bounds check | I |
| `0x70016a9ed0` | byte-swaps `x1` 16-bit records with `0x18` stride | I |
| `0x70016a9f80` | returns the constant `0x8cf4` | I |
| `0x70016a9f90` | computes a byte offset of `0x83` bytes per index | I |
| `0x70016aa000` | copies a logo bitmap with memcpy and draws it | I |
| `0x70016aa518` | initialises a `0x168`-byte colour record with defaults | I |
| `0x70016aa728` | validates the 3 bytes at `+0x23` and sets `+0x122` | I |
| `0x70016aad84` | validates a DUNI header: magic `0x494e5544`, `0x168`, 3 | I |
| `0x70016aadbc` | reinitialises the four uniform records at `+0x464`, `+0x844`, `+0xc24`, `+0xd98` | I |
| `0x70016aae90` | clears a `0x1e8`-byte block and resets one record | I |
| `0x70016ab044` | releases the sub-objects at `+0xdf8` and `+0xd98` | I |
| `0x70016ab4bc` | resolves the graphics resource at `+0xd10` and rebuilds it | I |
| `0x70016aba20` | loads uniform assets by building a two-part path | C |
| `0x70016ad7d8` | builds a draw call with six 0x12bxxxx render helpers | I |
| `0x70016ae038` | selects the slot at `+0xf10` and submits its geometry | I |
| `0x70016ae478` | initialises the Create-A-Uniform editor state | C |
| `0x70016ae990` | dispatches uniform save and load to `f_70016aee90` | I |
| `0x70016aeb0c` | sets a per-layer flag byte at `+0x39e` from a table | I |
| `0x70016aec30` | sets the visible and enabled bits at `+0x399` and `+0x3af` | I |
| `0x70016aed90` | gathers four flag bytes at `+0x31d`, `+0x31e`, `+0x392`, `+0x393` | I |
| `0x70016aee90` | large uniform record serialiser walking the entries at `+0x24` | I |
| `0x70016afb5c` | prepares a `0x60`-byte descriptor and calls `f_70016aee90` | I |
| `0x70016b03e0` | converts the layer colour and uploads it via `f_70012fcae4` | I |
| `0x70016b0868` | clears bit `x1` of the mask at `+0x37c` for layer `x3` | I |
| `0x70016b08a8` | stores bit 0 of `x1` into the layer mask at `+0x37c` | I |
| `0x70016b08d0` | large layer-state update branching on `x2` against 3 | I |
| `0x70016b1098` | copies the `UNIFORMS`/`EXTRA`/`ALLRISE` path into a name buffer | C |
| `0x70016b1244` | copies the `UNIFORMS`/`EXTRA`/`GONEYARD` path into a name buffer | C |
| `0x70016b13bc` | rebuilds the three uniform layers at `+0x1f0`, `+0x5d0`, `+0x9b0` | I |
| `0x70016b1b78` | chooses texture compression flags from the format at `+0x1c4` | C |
| `0x70016b1bc8` | ensures the GPU job at `+0xd90` was kicked, waiting if needed | C |
| `0x70016b1c80` | draws the composite rough and metal pass for the `+0xc8` texture | C |
| `0x70016b1f10` | draws the rough and metal composite for the `+0x100` object | C |
| `0x70016b2380` | draws the rough and metal composite for the `+0x120` object | C |
| `0x70016b29a0` | draws the composite pass for the nested object at `+0x128` | C |
| `0x70016b2ae0` | draws the composite pass for the `+0x140` texture | C |
| `0x70016b2ed0` | draws the composite pass for the `+0x148` texture | C |
| `0x70016b33d0` | emits uniform pass 3 with the `0x8080` constant | I |
| `0x70016b34b0` | emits uniform pass 4 with the `0x8080` constant | I |
| `0x70016b3590` | emits uniform pass `0x11` with an `0xff8080` constant | I |
| `0x70016b3730` | emits uniform pass 0xd through `f_70016adf70` | I |
| `0x70016b3850` | builds the composite uniform pass for the `+0x18` texture set | C |
| `0x70016b42b0` | builds the composite pass for the `+0x50` texture | C |
| `0x70016b49f0` | builds the composite pass for the `+0x58` texture | C |
| `0x70016b5210` | builds the largest composite pass for the `+0x70` texture | C |
| `0x70016b5f40` | fills an 18-entry texture pointer array from `+0x78` | I |
| `0x70016b6140` | builds the pass for the `+0x90` texture | C |
| `0x70016b63a0` | builds the pass for the `+0x98` texture | C |
| `0x70016b68a0` | passes the colour byte at `+0x37e` as a uniform | I |
| `0x70016b6a20` | passes the colour byte at `+0x387` as a uniform | I |
| `0x70016b6b90` | passes the 3-byte colour at `+0x372` as a uniform | I |
| `0x70016b6e74` | emits the composite pass with the given blend state | C |
| `0x70016b7100` | passes the colour byte at `+0x3a3` as a uniform | I |
| `0x70016b72c0` | reads the 4-byte colour at `+0x3ca` for a uniform | I |
| `0x70016b7484` | packs a 3-byte colour with `0xff` alpha into an RGBA word | I |
| `0x70016b7510` | selects a texture pointer by index and draws with it | I |
| `0x70016b7a20` | draws the `+0x30` sub-object of the texture at `x2` | I |
| `0x70016b7c0c` | forwards the handle at `+0x1d8` to `f_700058e8bc` | I |
| `0x70016b8cec` | zeroes a `0x30`-byte state block and sets `+0x20` | I |
| `0x70016b8d0c` | stores the scroll position and clamps it through the list | I |
| `0x70016b8df4` | computes the scroll page count by integer division | I |
| `0x70016b8eac` | clamps the scroll position into the visible window | I |
| `0x70016b8f7c` | steps the scroll position down and flags `+0x20` | I |
| `0x70016b8fd8` | steps the scroll position up and flags `+0x20` | I |
| `0x70016b9028` | advances the scroll by one row and clamps at the end | I |
| `0x70016b907c` | moves the scroll back one row and clamps at zero | I |
| `0x70016b90d0` | converts the scroll cell into a flat index and forwards it | I |
| `0x70016b9110` | resolves a row offset and forwards to `f_700169f500` | I |
| `0x70016b916c` | splits the item count into page count and remainder | I |
| `0x70016b91e0` | zeroes fields `+0x0`..`+0x40` then tails `f_70016b9208` | I |
| `0x70016b9208` | frees `+0x18` and `+0x20` members via `f_70005bf9c4` | I |
| `0x70016b95d0` | reads child at `+0x20` and calls `f_700169ead8` | I |
| `0x70016b96e0` | reads child at `+0x38` and calls `f_700169ead8` | I |
| `0x70016b98fc` | packs bytes `+0x0`..`+0x3` into colour word, clamps `+0x2` | I |
| `0x70016b9930` | copies 4 colour bytes from `x1` then refreshes widgets | I |
| `0x70016b9aac` | stores `x1` at `+0x4` and calls `f_70016b95d0` when changed | I |
| `0x70016b9ae0` | clamps value to `0x100` then updates widgets from `x2` bit | I |
| `0x70016b9c70` | clamps `x1` to `0xff` and writes colour byte `+0x1` | I |
| `0x70016b9e80` | clamps `x1` to `0xf1` and writes colour byte `+0x2` | I |
| `0x70016ba06c` | adds to byte `+0x3` and clamps result to `0xff` | I |
| `0x70016ba0a8` | clears fields `+0x0`..`+0x28` of the colour object | I |
| `0x70016ba0c0` | frees pointer at `+0x8` and clears `+0x18`..`+0x28` | I |
| `0x70016ba120` | reallocates a byte array with operator new[] and memsets it | I |
| `0x70016ba320` | checks flag `+0x0` and compares counters `+0x10` against `+0x4` | I |
| `0x70016ba550` | validates offset `x1` against counter range at `+0x10`/`+0x4` | I |
| `0x70016bb560` | releases members `+0x2c8` and `+0x2d0` through `f_70005bf9c4` | I |
| `0x70016bbac0` | walks `+0xa80`/`+0xc50` records and calls `f_70012b2a20` | I |
| `0x70016bc160` | frees `+0x310`/`+0x338` members then tails `f_70016bbac0` | I |
| `0x70016bc3b0` | frees `+0xac0`/`+0xad0` and clears `+0xab8`..`+0xae0` | I |
| `0x70016bc4b0` | allocates a logo slot object then tails `f_70016ba6b0` | I |
| `0x70016bc530` | creates the `CreatePlayer` screen behind `+0x5b8` and its widgets | I |
| `0x70016bcbd0` | destroys the `+0x5b8` screen and frees it | I |
| `0x70016bcc90` | sets state byte `+0x2f1` then forwards to `f_70016bcd10` | I |
| `0x70016bcd10` | dispatches on index `x0` (0..4) over the `+0x5b8` screen | I |
| `0x70016bce20` | stores flag `+0x2f2`, clears `+0x2f4`, reports change | I |
| `0x70016bce50` | stores three-field value at `+0x38`..`+0x3c` | I |
| `0x70016bce70` | stores three-field value at `+0x48`..`+0x4c` | I |
| `0x70016bce90` | stores value into 16-byte entry `x3` at `+0x58` | I |
| `0x70016bcec0` | stores value into `0x60`-stride entry `x3` at `+0xe8` | I |
| `0x70016bcf00` | returns field `+0x40` of the `+0x5b8` screen | I |
| `0x70016bcf20` | checks virtual table size then returns field `+0x50` | I |
| `0x70016bcf50` | returns table entry `x19` of the screen via `f_70016a65d0` | I |
| `0x70016bcfb0` | bounds-checked 4x5 lookup through `f_700169f340` | I |
| `0x70016bd310` | bounds-checks three indices then tails `f_70016aec30` with memcpy | I |
| `0x70016bd400` | validates style index and reads flags `+0x370` and `+0x460` | I |
| `0x70016bd590` | index check then memcmp of names via `f_70016a9f80` | I |
| `0x70016bd600` | maps two boolean arguments to indices, calls `f_7001c1fb20` | I |
| `0x70016bd830` | computes logo work colours then calls `f_70016be394` | I |
| `0x70016be394` | uploads a logo layer after index checks, calls `f_70016a67dc` | I |
| `0x70016be650` | uploads the logo texture, waits, then calls `f_70016bd830` | I |
| `0x70016bec30` | switches four cases and packs colour bytes into a word | I |
| `0x70016bed50` | tails `f_70012fcae4` on the `+0x468` object with zero | I |
| `0x70016bed70` | returns field `+0x0` of the `+0x5b8` screen | I |
| `0x70016bed90` | returns the screen plus 0x8, or null | I |
| `0x70016bedb0` | returns field `+0x718` of the `+0x5b8` screen | I |
| `0x70016bedd0` | calls `f_70016bacec` then returns field `+0x730` | I |
| `0x70016bee00` | selects `+0xa64` or `+0xa8c` by flag bit `x0` | I |
| `0x70016bee30` | large layout pass over `+0x5b8`, tails `f_7001762194` | I |
| `0x70016bfe50` | rebuilds the preview list from `+0x5c0` with memcpy | I |

</details>
<details>
<summary><code>0x70016c0000</code> – <code>0x70016fffff</code> · 283 functions</summary>

| Address | Role | Tag |
|---|---|---|
| `0x70016c04a0` | tails `f_70016bd630` when the screen exists | I |
| `0x70016c04c0` | returns 1 when the screen and nested pointers are set | I |
| `0x70016c0540` | copies the `+0xab8` buffer when its flag byte is set | I |
| `0x70016c0640` | validates nested pointers then clears a `0x1a`-byte record | I |
| `0x70016c0a30` | copies a record into the `+0x5b8` owner with memcpy | I |
| `0x70016c0bb0` | returns 0 | I |
| `0x70016c0bc0` | bounds-checks index `x1` then reads the `+0x5c0` entry | I |
| `0x70016c0ce0` | checks the `+0x5b8` handle and byte `+0x19`, returns bool | I |
| `0x70016c0dd4` | builds a draw batch from a record and tails `f_700052cd00` | I |
| `0x70016c10a0` | updates render state from the `+0x20` array | I |
| `0x70016c1508` | zero-initialises fields `+0x10` through `+0xa8` | I |
| `0x70016c1550` | runs `0x14`-stride state updates over `+0x8`/`+0x20` lists | I |
| `0x70016c1990` | resets `+0x2c`/`+0x58` when state is 6, increments `+0xa8` | I |
| `0x70016c1ac0` | switches on state `+0x2c` driving `f_70016c1f00` | I |
| `0x70016c1dd0` | resets `+0x2c`/`+0x58` when state is 3, increments `+0xa8` | I |
| `0x70016c1f00` | draws loaded model parts via `f_70013542d0` and `f_7001346e24` | I |
| `0x70016c22b0` | drains the state loop while `+0x2c` is non-zero | I |
| `0x70016c23d0` | checks handle pair `+0xb0`/`+0x98` then calls `f_70016c1550` | I |
| `0x70016c2620` | tears down the 2D camera rig at `+0x20`/`+0x10c0` | I |
| `0x70016c2954` | initialises rig fields, calls `f_70016c2a60`, tails `f_70016c2be8` | I |
| `0x70016c2be8` | updates rig transforms through `f_7001693478` and `f_70017647ec` | I |
| `0x70016c2f10` | per-frame rig update calling `f_70016c22b0` and `f_700135c2a8` | I |
| `0x70016c33f4` | classifies input `x1` (1 or 0xc) against mask `0x1c` | I |
| `0x70016c3484` | reads a colour palette entry through vtable `+0x170` | I |
| `0x70016c35d8` | resolves palette colours and calls `f_70016c37a4` | I |
| `0x70016c37a4` | looks up a named model, virtual dispatch through `+0x170` | I |
| `0x70016c38cc` | sets visible flags `+0x158`/`+0x159` and refreshes transforms | I |
| `0x70016c39a0` | matches a name with strcmp then applies the model | I |
| `0x70016c3d58` | virtual dispatch `+0x88` then tail `+0x170` on `+0x20` | I |
| `0x70016c3dc0` | builds a transform from `+0x2c`/`+0x34` vectors into output | I |
| `0x70016c3f08` | sets style `+0x14c`, clears `+0x1aa` bytes, sets flags | I |
| `0x70016c3f34` | time-based update guarded by byte `+0x1b4` and pointer `+0x80` | I |
| `0x70016c40c8` | draws only when `+0x140` is 1, sets render state | I |
| `0x70016c4490` | virtual `+0x88` lookup then tails `f_70005c1610` | I |
| `0x70016c46c4` | constructs the 2D camera manager and calls `f_70016c479c` | I |
| `0x70016c4ec8` | shuts down the player manager and tails `f_70017616b0` | I |
| `0x70016c5298` | returns 1 when `x1` matches `+0x48`/`+0x50`/`+0x58` | I |
| `0x70016c52d4` | resolves entry colours and calls `f_7001773790` with `x4`/`x6` | I |
| `0x70016c5844` | clears `+0xed0` of slot `+0x50` or `+0x48` by index | I |
| `0x70016c587c` | applies a colour preset through `f_70016c52d4` and `f_7001745bd0` | I |
| `0x70016c5a30` | compares the object pair then updates through `f_7001715380` | I |
| `0x70016c5f2c` | applies the camera path at `+0x10c0` via `f_70017074a4` | I |
| `0x70016c61a0` | top-level rig update calling six sub-updates in order | I |
| `0x70016c66a4` | runs `f_70016c3f34` when byte `+0x90` is set | I |
| `0x70016c6714` | swaps byte `+0x90` with `x1` and returns the old | I |
| `0x70016c6724` | input handler dispatch on `x1` over the `+0x70` table | I |
| `0x70016c6cdc` | computes a signed direction from two 2D points | I |
| `0x70016c6e60` | computes direction with threshold constant `0x3f35` | I |
| `0x70016c6fdc` | render-state setup for the `+0x208` resource | I |
| `0x70016c7368` | writes `0xf0000003c` into `+0x1a0` of two objects | I |
| `0x70016c738c` | tests `+0x1a0` of two objects then converts a float | I |
| `0x70016c7990` | composes a 4-float transform via `f_70012b3910` | I |
| `0x70016c7a28` | copies eye and accessory attachments into the list | I |
| `0x70016c7ca0` | large per-frame player draw and update routine | I |
| `0x70016c8ab0` | returns field `+0x2010` or fallback `+0xd8` | I |
| `0x70016c8ae0` | returns field `+0x2000` of the object | I |
| `0x70016c8afc` | returns field `+0x2008` of the object | I |
| `0x70016c8c5c` | tails `f_70016c8c80` with arguments from `+0xa0`/`+0x8` | I |
| `0x70016c8e84` | destructor: restores vtable base then frees subobjects | I |
| `0x70016c8ee8` | allocates a `0x30`-byte handler and registers three callbacks | I |
| `0x70016c95a8` | tails `f_7000058804` with field `+0x8` | I |
| `0x70016c96dc` | constructs a subobject with vtable base `+0xf8` | I |
| `0x70016c9714` | destructor calling `f_70016c96dc` then freeing this | I |
| `0x70016c9a54` | rejects ids above `0x16c` then does an atoi lookup | I |
| `0x70016c9d9c` | finds or creates a named entry with strcmp and atoi | I |
| `0x70016ca6f8` | stores `x0` at `+0xc00` and calls `f_70016ca3f0` | I |
| `0x70016ca754` | releases the `+0xbf0` pointer via `f_700058d1e0` | I |
| `0x70016ca790` | assigns string `x1` to `+0x20` and clears `+0x10` | I |
| `0x70016ca7a4` | assigns string `x2` to `+0x10` and clears `+0x20` | I |
| `0x70016ca7b8` | binds GPU state and draws through `f_700130daa0` | I |
| `0x70016cd554` | registers bat grip materials through three callbacks | I |
| `0x70016cd680` | releases the `+0x660` pointer owned by `+0x670` | I |
| `0x70016cd6dc` | handles op codes `0x64`/`0x65`/`0x66`, writes result to `x2` | I |
| `0x70016cd7ec` | forwards to virtual `+0x88` then tails `+0x170` | I |
| `0x70016cd840` | inserts a string using memcmp and operator new | I |
| `0x70016cda20` | writes two double constants into a table then allocates | I |
| `0x70016cdc30` | destroys two subobjects then tails `f_70016cdc60` | I |
| `0x70016cdc60` | destroys the `+0x480` subobject then tails `f_70016cdc90` | I |
| `0x70016cdc90` | releases `+0x900` resources through `f_70016e78fc` | I |
| `0x70016ce10c` | registers the buffer at `+0x0` with `f_700055b040` | I |
| `0x70016ce134` | loads the body model and reports dg mismatches | I |
| `0x70016cec68` | releases the `+0xc50` resource when its high bit is set | I |
| `0x70016cee00` | loads player body parts through `f_70018a77fc` and `f_70016cef3c` | I |
| `0x70016cef3c` | builds cleats and catcher leg guards through named loaders | C |
| `0x70016cf108` | selects a bat or grip variant by `+0xc0` in {1,7} | I |
| `0x70016cf2c8` | stores the `+0x328` value into the `+0xf98` slot | I |
| `0x70016d0190` | guards on `+0xa90` then frees through `f_70016f0b70` | I |
| `0x70016d01c4` | tails `f_70016e9f08` on the object at `+0x278` | I |
| `0x70016d01e0` | grows the vector, `MemAlign` on (end-begin)>>3 elements | I |
| `0x70016d1060` | stores texture handle `+0x350`/`+0x35c` and binds it | I |
| `0x70016d1520` | stores a second texture handle at `+0x340`/`+0x348` | I |
| `0x70016d2510` | walks model blocks at `+0x1124` and `+0x213c` | I |
| `0x70016d2f6c` | walks tables at `+0x11c0`, `+0x1fa0` and `+0x21f0` | I |
| `0x70016d3b54` | builds a dynamic mesh from `+0xd08` with the graphics pool | I |
| `0x70016d3ecc` | reads the `+0x3f8` slot and returns a vector | I |
| `0x70016d3f34` | updates the mesh at `+0x860` then calls `f_70016d2f6c` | I |
| `0x70016d40d4` | reloads the mesh at `+0x860` and reads `+0x2450` | I |
| `0x70016d4258` | bounds-checks index `x0` against the vector at `+0x3c8` | I |
| `0x70016d4694` | allocates a `0x50`/`0x60`-byte node and inserts it | I |
| `0x70016d4be0` | calls `f_70016cea60` and returns 1 | I |
| `0x70016d4bf8` | walks objects at `+0x290` and frees through `f_70005af808` | I |
| `0x70016d5038` | resets three sub-lists: `+0x1d8`=5, `+0x1e0`, `+0x3c0` | I |
| `0x70016d51c4` | deleting destructor freeing `+0x80` and clearing `+0x480` | I |
| `0x70016d5338` | destroys subobjects at `+0x3c0`, `+0x11a8` and `+0x1388` | I |
| `0x70016d5478` | deleting destructor calling `f_70016d51c4` then free | I |
| `0x70016d6c80` | stores four incoming floats at `+0x400`..`+0x40c` | I |
| `0x70016d7670` | allocates and copies a string with strlen and memmove | I |
| `0x70016d77c0` | assigns a string with memmove and reallocation | I |
| `0x70016d7940` | appends a string with strlen and memmove | I |
| `0x70016d81ac` | computes an angle with atan2f and acosf into `+0x114` | I |
| `0x70016dc920` | selects `+0x520` or `+0x538` by `x1` (0/1/2) | I |
| `0x70016dcc94` | builds and uploads vertex data via `f_70016dcdf0` and `f_70016ddaa0` | I |
| `0x70016de800` | large render pass: binds GPU state, calls `f_700177ae20` | I |
| `0x70016df7f4` | tails `f_70012c4a90` for slot `x1` of the `+0x70` table | I |
| `0x70016df844` | bounds-checks `x1` then calls `f_70012c4a90` | I |
| `0x70016dfae8` | calls `f_70012c3ea0` when `x1` is at most `0x2a` | I |
| `0x70016dfbcc` | reads `+0x1b0` of entry `x1` then tails `f_70012c4a90` | I |
| `0x70016dfc90` | copies the string at `+0x28` with strlen and memmove | I |
| `0x70016e0274` | packs style index `x1` into a byte of `+0x38` | I |
| `0x70016e02b0` | packs the second style byte into `+0x38` | I |
| `0x70016e02e8` | applies both stored texture sets through `f_70016dfc90` | I |
| `0x70016e031c` | sets style `+0xa4` and switches three cases to `f_70012c4c78` | I |
| `0x70016e07ac` | clears `+0x454[x1]` and calls `f_70012c4c78` | I |
| `0x70016e087c` | returns 0 | I |
| `0x70016e0884` | tails `f_70012c4980` for slot `x1` of the `+0x70` table | I |
| `0x70016e08d0` | returns 1 when the `+0xcf8` field is non-zero | I |
| `0x70016e0928` | toggles two flags via `f_70016eb8d0` at `+0x408` | I |
| `0x70016e0960` | clears string vectors `+0x30`..`+0xa0` then frees | I |
| `0x70016e0acc` | allocates a `0x18`-byte accessor holding `+0x8` fields | I |
| `0x70016e0d64` | allocates a `0x30`-byte node from `+0x8`/`+0x18`/`+0x28` | I |
| `0x70016e1760` | allocates an array of `x1` pointers from the `+0xf38` pool | I |
| `0x70016e1a00` | rehashes the table with `__next_prime` into `+0xf38` | I |
| `0x70016e1de0` | hash-table destructor freeing buckets referenced by `+0xa8` | I |
| `0x70016e1ea0` | hash-table destructor freeing buckets referenced by `+0xa8` | I |
| `0x70016e1f60` | destructor freeing the `+0x78` array | I |
| `0x70016e2068` | deleting destructor calling `f_70016e1f60` then free | I |
| `0x70016e2090` | frees each node in the bucket chain at `[x0]` | I |
| `0x70016e2140` | unlinks a node matching key `+0x8` and frees it | I |
| `0x70016e2230` | copies a string with strlen and memmove then `f_70016e23c0` | I |
| `0x70016e23c0` | searches the string with memchr and compares by memcmp | I |
| `0x70016e2594` | allocates a `0x20`-byte iterator copying `+0x8` and `+0x18` | I |
| `0x70016e3390` | fills a dynamic vertex batch, reads the `+0x17c` count | I |
| `0x70016e4a50` | adds vertices to the dynamic buffer from `+0x18` | I |
| `0x70016e4c84` | submits the batch through `f_70012bb57c` | I |
| `0x70016e4de0` | reserves buffer space and copies the batch from `+0x18` | I |
| `0x70016e5018` | allocates a `0x50`-byte copy of eight fields | I |
| `0x70016e5398` | allocates a `0x38`-byte object copying `+0x18`/`+0x28` fields | I |
| `0x70016e55e0` | fills a dynamic vertex batch, reads the `+0x17c` count | I |
| `0x70016e6d10` | adds vertices to the dynamic buffer from `+0x18` | I |
| `0x70016e6f64` | submits the batch through `f_70012bb57c` | I |
| `0x70016e70c0` | builds a cloth path string from `+0x18` and frees temporaries | I |
| `0x70016e72f8` | allocates a `0x50`-byte object copying fields from `+0x28` and `+0x38` | I |
| `0x70016e767c` | allocates a `0x38`-byte node copying `+0x18`/`+0x28` and adding `0xe00` | I |
| `0x70016e78fc` | constructor: stores vtable from `+0xf20` and zeroes `+0x150` | I |
| `0x70016e7a50` | destructor: stores vtable, calls `f_70016e7b10`, frees buffer at `+0x150` | I |
| `0x70016e7b10` | teardown: tests byte `+0x39` and pointer `+0x18`, frees and releases | I |
| `0x70016e7f30` | vector grow: compares (end-begin)/8 with requested count | I |
| `0x70016e9a0c` | frees the pointer at `+0x10` and clears `+0x0` | I |
| `0x70016e9b14` | releases buffer at `+0x38` and zeroes the `+0x38` fields | I |
| `0x70016e9b80` | moves pointers out of `+0x0`/`+0x10` and frees the old `+0x0` | I |
| `0x70016e9c30` | clears the `+0x3c8`/`+0x3d0` array then tails `f_70016e7b10` | I |
| `0x70016e9cd0` | destructor: vtable from `+0xf40`, frees `+0x3c8` array, tails `f_70016e7a50` | I |
| `0x70016e9ddc` | deleting destructor: calls `f_70016e9cd0` then frees the object | I |
| `0x70016e9ed0` | formats a /`%s`/%sShape name when `+0x18` is present | C |
| `0x70016e9f08` | indexes `0x18`-byte records at `+0x3c8` by `LD16[x0+0x3e0]` | I |
| `0x70016ea350` | large cloth builder: allocates strings and fills records from `x2` | I |
| `0x70016eb078` | zeroes `+0x3b0`..`+0x3c0` and calls `f_70012b6fe0` twice | I |
| `0x70016eb2b0` | dispatches on `LD32[x0+0x24]`, reads `+0x690`, tails `f_70016ebbd0` | I |
| `0x70016eb8d0` | compares `f_7001750854` result with 1.0 and updates list at `+0x398` | I |
| `0x70016eb9fc` | calls `f_70012b6fe0` on counters `+0x238` and `+0x23c` with zero | I |
| `0x70016ec1bc` | creates a class chosen by type field `+0x20` (1, 2, 3) | I |
| `0x70016ec2c4` | constructor storing vtable from `+0xf20` and clearing `+0x198` | I |
| `0x70016ec4b0` | releases the object at `+0x170` via `f_70016ec620` then frees it | I |
| `0x70016ec620` | frees `+0xd0` when flag `+0xc0` is set, tails `f_70016e7b10` | I |
| `0x70016ec720` | destructor: vtable from `+0xf70`, releases `+0x210`, tails `f_70016e7a50` | I |
| `0x70016ec844` | deleting destructor: calls `f_70016ec720` then frees the object | I |
| `0x70016ec870` | reads the name at `+0x18`, stores `x8` at `+0x198`, copies strings | I |
| `0x70016ecf50` | copies float fields from `+0x80`/`+0x84` and tails `f_70016ed1b4` | I |
| `0x70016ed1b4` | allocates a `0x1d8`-byte cloth and reads `CoefficientOfKineticFriction` | C |
| `0x70016ed360` | copies a `std::string` using the SSO flag, length and memmove | C |
| `0x70016ed4a0` | builds cloth names via `f_70016e8730`/`f_70016e9920` and fills the object | C |
| `0x70016ed7b0` | loads cloth asset named by `f_70016ecde4`(`MasterFiles`/Cloth/`%s`) into `+0x28` | C |
| `0x70016ee690` | allocates and zeroes cloth objects sourced at `+0xa80` and `+0xa88` | I |
| `0x70016ee930` | builds cloth objects from managers at `+0xa80`, `+0xa88` and `+0xd00` | I |
| `0x70016eeb60` | searches the list at `+0x890` comparing the node key at `+0x18` | I |
| `0x70016eeba8` | builds the cloth list, calling `f_70016ee690` after vtable `+0x30` lookups | I |
| `0x70016eedc8` | reads managers at `+0xd00`/`+0xa80` and calls `f_70016ee690` | I |
| `0x70016eef70` | resolves the `+0x18` name and dispatches via `f_70016ef650` | C |
| `0x70016ef650` | case-insensitive name compare with strncasecmp using flag `+0x19c` | C |
| `0x70016ef894` | matches an index against the list length at `+0x890` | I |
| `0x70016ef8f0` | scans the `+0x890` list with memchr/memcmp and frees the matches | C |
| `0x70016efa90` | sets vtable from `+0xf80` and tails `f_70016ec720` | I |
| `0x70016efaa4` | deleting destructor: calls `f_70016efa90` then frees the object | I |
| `0x70016efaf0` | loads the adoFF idle cloth via `f_70016e9410` and `f_70016ecde4` | C |
| `0x70016efe68` | sets vtable from `+0xfd8` and tails `f_70016ec720` | I |
| `0x70016efe7c` | deleting destructor: calls `f_70016efe68` then frees the object | I |
| `0x70016f0010` | sets vtable from `+0x30` and tails `f_70016ec720` | I |
| `0x70016f0024` | deleting destructor: calls `f_70016f0010` then frees the object | I |
| `0x70016f0074` | allocates a cloth object from the manager at `+0xd08` | I |
| `0x70016f01f0` | frees the manager list at `+0xa90` including its `+0x20` entries | I |
| `0x70016f03cc` | stores a 16-byte pair at `+0xa98` then tails `f_70016f0074` | I |
| `0x70016f03e0` | clears `+0xa98` then calls `f_70016f01f0` | I |
| `0x70016f0400` | copies a name via strlen/memcpy and inserts it into a map | C |
| `0x70016f0990` | loads body texture set via `f_70016f04ec` and builds cloth from `+0xd08` | C |
| `0x70016f0b70` | walks the `+0xf88` list and appends entries with `f_70016f0f30` | I |
| `0x70016f0f30` | vector grow for 8-byte elements comparing count with the request | I |
| `0x70016f1010` | finds or inserts a name into the map at `+0xa90` | I |
| `0x70016f1420` | reserves room in the `+0xd08` map then calls `f_70016f1010` | I |
| `0x70016f1700` | builds the `+0xd08` cloth table, allocating and freeing a temp array | I |
| `0x70016f1d90` | iterates the range `+0x0`..`+0x8` calling `f_70012c3ea0` per element | I |
| `0x70016f1df8` | releases the list at `+0x228` then tails `f_70016ec720` | I |
| `0x70016f1e50` | clears the `+0x228` list, sets vtable `+0xf80`, tails `f_70016ec720` | I |
| `0x70016f1ea0` | walks the `+0xd00` list freeing each node | I |
| `0x70016f1f80` | constructor storing vtable from `+0xf20` and clearing `+0x1e0` | I |
| `0x70016f2160` | compares `+0x8` with the argument and rebuilds the buffer | I |
| `0x70016f2250` | takes ownership of the `+0x0` pointers and frees the old value | I |
| `0x70016f2368` | moves ownership of the `+0x0` pointers and tails `f_70016f2494` | I |
| `0x70016f24b0` | hash rehash: reads bucket count `+0x8` and sizes via `__next_prime` | C |
| `0x70016f2830` | allocates the 8-byte bucket array, throwing bad_array_new_length on bad size | C |
| `0x70016f2a90` | second hash rehash using `__next_prime` and `f_70016f2e10` | C |
| `0x70016f2e10` | allocates 8-byte buckets; throws bad_array_new_length on a bad size | C |
| `0x70016f3070` | vector grow for 2-byte elements comparing count/2 with the request | I |
| `0x70016f32a0` | reallocates the record vector and moves the old entries into it | I |
| `0x70016f34b0` | copies records into a new buffer with memcpy and frees the old | I |
| `0x70016f3600` | rebuilds the record vector: memset, memcpy from old, frees old | I |
| `0x70016f3880` | allocates a `0x10`-byte functor holding vtable `+0x108` and `+0x8` | I |
| `0x70016f391c` | allocates a `0x10`-byte pair and formats a shape name | C |
| `0x70016f39b0` | grows the vector of 32-byte records and copies old ones | I |
| `0x70016f3b40` | reallocates the 7-element-record vector and copies it | I |
| `0x70016f3e20` | hashes or compares a `std::string` key with memcmp | C |
| `0x70016f4050` | releases the `+0x1b8`/`+0x1c0` range and tails `f_70016e1f60` | I |
| `0x70016f4210` | deleting destructor: calls `f_70016f4050` then frees the object | I |
| `0x70016f4240` | frees the node list between `+0x68` and `+0x70` | I |
| `0x70016f43e0` | inserts a string-keyed entry into a hash map with rehash | C |
| `0x70016f4850` | allocates the 8-byte bucket array; throws bad_array_new_length | C |
| `0x70016f4ab0` | takes ownership of the `+0x0` pointers and frees the old value | I |
| `0x70016f4bd0` | computes a popcount-based hash mix over the keys at `+0x8` | I |
| `0x70016f5880` | compares the `+0x58` keys of two nodes and swaps them | I |
| `0x70016f5a30` | sift step: indexes the `+0x898` table and calls `f_70016f5880` | I |
| `0x70016f6db0` | reallocates the vector at `+0x0`/`+0x10` (11-byte elements) | I |
| `0x70016f6f30` | uppercases and stores string keys in the map at `+0x18` | C |
| `0x70016f7160` | copies an uppercased key into the map at `+0xb98` | C |
| `0x70016f7320` | advances the write cursor at node`+0x8` by 4-byte elements | I |
| `0x70016f7430` | frees the map entries at `+0xb98` via `f_70016fc4e0` | I |
| `0x70016f74a8` | updates the 16-byte record at index `x2` and adds floats | I |
| `0x70016f75ac` | indexes `0x58`-byte records at `+0x18` and tails `f_70016f74a8` | I |
| `0x70016f8090` | grows the vector of 16-byte records behind `+0x0`/`+0x10` | I |
| `0x70016f81b0` | copies a name string and inserts it into the `+0xf38` dictionary | I |
| `0x70016f8420` | iterates a container of `0x7e` entries and rebuilds texture names | I |
| `0x70016f8580` | rebuilds a name list: frees old strings and copies new names | I |
| `0x70016f8ad0` | grows the 16-byte-record vector and copies via `f_70016fd7dc` | I |
| `0x70016f8ff0` | grows a vector of 14-byte records (magic `0x8e38`) | I |
| `0x70016f9830` | grows the 7-element-record vector calling `f_70016e2090` per entry | I |
| `0x70016f9990` | grows the 14-element-record vector calling `f_70016e2140` per entry | I |
| `0x70016f9b10` | parses texture-set filenames into records, allocating and copying strings | I |
| `0x70016fa4a0` | second texture-set filename parser filling the same record vector | I |
| `0x70016fb220` | grows the 32-byte-record vector calling `f_70016f4240` for copies | I |
| `0x70016fb3d0` | parses an uppercased name list into the 32-byte out struct at `x2` | C |
| `0x70016fbdf0` | allocates the 8-byte bucket array; throws bad_array_new_length | C |
| `0x70016fc050` | hash-map insert for a string key with `__next_prime` rehash | C |
| `0x70016fc4e0` | frees the node list between `+0x30` and `+0x38` | I |
| `0x70016fc5b0` | grows the 11-byte-record vector and moves elements | I |
| `0x70016fc7e0` | compares a `std::string` key with memcmp after SSO check | C |
| `0x70016fca10` | builds a 4-byte-tagged string key and inserts it into a map | I |
| `0x70016fce20` | same 4-tag key insertion called from `f_70016fca10` | I |
| `0x70016fd230` | third 4-tag key insertion variant calling `f_70016fd640` | I |
| `0x70016fd660` | grows the vector at `+0x0` and copies entries via `f_70016fd7dc` | I |
| `0x70016fd7f0` | reallocates the 16-byte-entry vector and deletes the old buffer | I |
| `0x70016fd980` | copies 16-byte entries into a new buffer via `f_70016fdc38` | I |
| `0x70016fdc38` | copies a string and appends it to the vector via `f_70016fdd58` | C |
| `0x70016fdd70` | grows the 14-byte-record vector and moves entries | I |
| `0x70016fdfe0` | grows the 7-element-record vector, copying via `f_70016e2090` | I |
| `0x70016fe1e0` | grows the 14-element-record vector, copying via `f_70016e2140` | I |
| `0x70016fe3e0` | reserves the 8-byte-element vector and calls `f_70013143f8` | I |
| `0x70016fe550` | inserts into a vector: allocates via `MemAlign` then calls `f_7000549db4` | I |
| `0x70016fe6f0` | builds a 4-tag key and inserts it into the cloth map | I |
| `0x70016feb20` | grows the 32-byte-record vector calling `f_70016f4240` for copies | I |
| `0x70016feda0` | builds a name list from `x4` entries, allocating strings | I |
| `0x70016ff2b8` | compares two string keys and re-inserts via `f_70016ff460` | I |
| `0x70016ff460` | builds a string key and stores the result at `+0x70` | I |
| `0x70016ffa20` | sets vtable from `+0x558` then tails `f_700000e16c` | I |
| `0x70016ffa58` | forwards the `+0x8` pointer to the recursive free `f_7001705f0c` | I |
| `0x70016ffa60` | builds a glove-part name string and inserts it into the cache | I |

</details>
<details>
<summary><code>0x7001700000</code> – <code>0x700173ffff</code> · 266 functions</summary>

| Address | Role | Tag |
|---|---|---|
| `0x7001700390` | looks up a name in the table at `+0x5b0` using memcmp | I |
| `0x70017004c0` | looks up a name in the table at `+0x598` via memcmp | I |
| `0x70017005e8` | parses a glove name with atoi across the `+0xa48` table | C |
| `0x70017026f8` | one-time init flag at `+0xa60` then tails `f_70017025c0` | I |
| `0x700170271c` | releases the glove objects at `+0xbb8` and `+0xbc0` | I |
| `0x700170280c` | selects a slot at `+0x618` by mode 2 or 3, tails `f_700058e7b4` | I |
| `0x7001702890` | maps a value 9..28 through the byte table at `+0x89e` | I |
| `0x7001702a38` | walks records calling `f_7001762460` and writing `+0x1c`/`+0x2c` | I |
| `0x7001703210` | builds /`%s`/%sShape%c names and fetches the model records | C |
| `0x7001704090` | large per-frame model update dispatching six f_7001757xxx callbacks | I |
| `0x7001705d94` | sets `+0x8c` and `+0x10` then dispatches through vtable `+0x88` | I |
| `0x7001705e20` | copies and lowercases a `std::string` with tolower | C |
| `0x7001705f0c` | recursively frees a two-child tree node and its string | I |
| `0x7001705f60` | inserts a string into a tree, allocating a node via operator new | C |
| `0x70017062bc` | initialises fields: `+0x40`/`+0x54`/`+0x68` to 1.0f, zeroes `+0x98` | I |
| `0x700170634c` | fills a 16-entry table and tails `f_70017179c0` with indices 2 and 5 | I |
| `0x70017068ec` | unpacks a packed dword into nibble, byte and low-nibble outputs | I |
| `0x700170690c` | returns the high nibble when the low nibble is 3, else -1 | I |
| `0x7001706920` | constructs the player model: inits fields, calls `f_70017062bc`, sets `+0xac0` | I |
| `0x7001706dc0` | applies a 0.5f factor and clears `+0xab8` on the model | I |
| `0x700170722c` | returns the object at `+0xab8` when its `+0x1f0` matches | I |
| `0x70017072a4` | one-shot flag `+0xac6`: clears it and runs the deferred update | I |
| `0x700170739c` | deleting destructor: calls `f_70017070fc` then frees the object | I |
| `0x70017073c0` | if flag `+0xac6` is set, updates the `+0x880` object at `+0x64`/`+0x6c` | I |
| `0x70017074a4` | zeroes slot `x1` (0..6) of the `+0x4d0` pointer array | I |
| `0x70017074b8` | rebuilds the model: releases `+0x880`, calls `f_7001706dc0`, uses $(EXT_MOD) | C |
| `0x70017079b8` | sends the `+0x60` object the id at `+0x4a8` via `f_70012bba50` | I |
| `0x7001707a38` | copies a 32-byte name into `+0xb00` with strncpy | C |
| `0x7001707a64` | builds a geometry batch for the `+0x2b0` resource with mode 7 | I |
| `0x70017081e0` | initialises a player draw object: flags `+0xea`/`+0xec` and `+0x208` | I |
| `0x7001708968` | reconfigures the model when `+0x948` differs from the argument | I |
| `0x7001708e84` | blends parts `+0x180`/`+0x188` into the draw state, writes `+0x38` | I |
| `0x7001709254` | clears `+0xb24` and tails `f_7001709260` with a zero argument | I |
| `0x7001709260` | recursive traversal updating render state gated on `+0xcd0` | I |
| `0x7001709b24` | returns `+0x2d0` of the object at `+0x2a0`, else null | I |
| `0x7001709b40` | updates the `+0x2a0` resource when bit 2 of `+0x264` is clear | I |
| `0x7001709ce8` | checks the `+0x258` resource and current thread then calls `f_700170634c` | C |
| `0x7001709ef4` | saves 12 vector registers and calls `f_70013f1050` | I |
| `0x700170a090` | per-frame submit: powf colour curve, memcpy buffers, calls `f_7001709ce8` | C |
| `0x700170b430` | updates the transform at `+0x8e8` from the `+0x238` resource | I |
| `0x700170b678` | draws the player: copies the matrix at `+0x20` and calls `f_70017134dc` | I |
| `0x700170b9e8` | applies the `+0x948` outfit variant when the low nibble is 3 | I |
| `0x700170bae0` | kicks GPU work through `f_700170e8b0` and `f_700170f210` | C |
| `0x700170be34` | sets up the barymap camera pass via `f_700170fd50` | C |
| `0x700170cd30` | returns zero | I |
| `0x700170cd38` | reports whether hair dynamics are forced via `+0x738` and a global | C |
| `0x700170cda0` | runs the part job at `+0x4d0[x1]` and tails `f_70012abe5c` | I |
| `0x700170d1a0` | resolves the head model dependency list for a named head | C |
| `0x700170d4a4` | large update gated on `+0x2c8`, calls `f_70012a2284` at the end | I |
| `0x700170e8b0` | render path A: builds name strings and draws the `+0xb0` object | I |
| `0x700170f210` | render path B: same string build and draw for `+0xb0` | I |
| `0x700170faf0` | copies the `+0x608` state block and tails `f_700170bae0` | I |
| `0x700170fbd4` | builds a 32-entry pass table from `+0x5f8` and writes `+0x1ed` | I |
| `0x7001710fcc` | submits a draw of size `0x11c0` through `f_70017179c0` | I |
| `0x70017110c0` | creates the player draw pass and tails `f_7001711354` | I |
| `0x7001711354` | renders the `+0xab8` character object with its `+0x200` sub-list | I |
| `0x7001711fb4` | dispatches on the `+0x948` outfit nibble, tails `f_70012e9294` | I |
| `0x7001712878` | submits the `+0x840` block through `f_70017179c0` with GPU state | I |
| `0x7001712a40` | returns the high nibble of `+0x948` when the low nibble is 2 | I |
| `0x7001712ac8` | looks up the `+0x948` variant (low nibble 3) via `f_70017177f0` | I |
| `0x7001712b70` | fills a 16-entry texture-index block from `+0x948` and calls `f_7001709ce8` | I |
| `0x700171312c` | builds a 16-entry index list when the `+0x948` low nibble is 1 | I |
| `0x70017134dc` | computes variant indices from `+0x948` and calls `f_70017178b0` | I |
| `0x700171393c` | switch on outfit-1 in 0..4 calling four f_7001717xxx helpers | I |
| `0x7001713b10` | copies a head parameter from `+0xeac` into the `+0x830` sink | I |
| `0x7001713e44` | one-time head texture setup gated on flag `+0xf49` | C |
| `0x70017141ac` | tears down head caches when flags `+0xf49` and `+0xf4a` are set | I |
| `0x7001714250` | builds a head string from literal `+0x702` and stores it at `x8` | H |
| `0x7001715210` | releases the nested object at `+0x8f8` then frees it | I |
| `0x7001715380` | pushes scratch state, tests flag `+0x189`, calls `f_7001c1fc20` | I |
| `0x7001715444` | decodes nibbles of `+0x948` and tail-calls `f_7001717380` with 3 | I |
| `0x7001715608` | sets bit 0 at `+0x328` of the `+0x2a0` object | I |
| `0x7001715634` | clears bit 0 at `+0x328` of the `+0x2a0` object | I |
| `0x7001715694` | forwards the `+0x2a0` sub-object to `f_7001370fd4` | I |
| `0x70017156a4` | runs six engine updates on the `+0x2a0` object with zeroed vectors | I |
| `0x7001715998` | passes float constants 0.025 and -988 to `f_7001383d14` | I |
| `0x70017159c0` | iterates the `+0x268` list calling `f_7001354ad4` and `f_7001354920` | I |
| `0x7001715a8c` | optionally resets via `f_7001386f40` then updates the `+0x268` list | I |
| `0x7001715afc` | one-shot guard at `+0xf44` then tail-calls `f_7001708968` | I |
| `0x7001715bf0` | copies seven qwords from `+0x4d0` into `x1` | I |
| `0x7001715c30` | writes back changed transform fields `+0x4d0`..`+0x500` from `x1` | I |
| `0x7001715cc4` | stores `x1` at `+0x2d0` and copies `x2` words into `+0x508` | I |
| `0x7001715d6c` | getter: reads `+0x2d0` and the `+0x508` block out | I |
| `0x7001715df0` | initialises eye and eyelash accessories at `+0xcd0` with named parts | C |
| `0x7001716050` | initialises the `+0xfc8` transform block with float constants and zeroes | I |
| `0x7001716200` | constructs three `0x40`-step sub-objects and sets a scale float | I |
| `0x70017162e4` | virtual update: dispatches vtable`+0x10`, initialises GPU state, frees | I |
| `0x700171660c` | allocates a `0x10`-byte two-pointer node | I |
| `0x7001716680` | reads the `+0x8d0` audio slot and calls the `SCREAM` audio mixer | C |
| `0x7001716890` | second audio path reading `+0x8d0` with mixer calls | I |
| `0x7001716af0` | indexes the table at `+0x690` by field `+0x100` and calls `f_700129f1e4` | I |
| `0x7001716c10` | destructor: tests three flags, frees `+0x6f8`, tail `f_7001716d20` | I |
| `0x7001716d20` | resets the `+0x570` block flags and floats then tail `f_70000001d0` | I |
| `0x7001717188` | memsets `0x10e` bytes at `+0x120` and clears `+0xfc` and `+0x104` | I |
| `0x7001717270` | allocates a copy of the `+0x928` pool block and frees the old | I |
| `0x7001717380` | searches the `0x1b0`-stride table for a matching float | I |
| `0x70017173e0` | case-insensitive name lookup in the `+0x938` table | I |
| `0x7001717480` | walks `+0x938` entries and returns the 16-bit field at `+0x1c` | I |
| `0x70017174f0` | finds an entry in the `+0x1b0` table and returns index+1 | I |
| `0x7001717560` | reads an 8-byte `+0x938` entry and adds `0x864` | I |
| `0x70017176a0` | reads a 16-bit field from the `0x38`-stride `+0x938` entry | I |
| `0x7001717770` | returns the 16-bit field of a `+0x938` entry matching a flag | I |
| `0x70017177f0` | returns bit 0 of `+0x14` in the `+0x1b0` table entry | I |
| `0x7001717850` | second read of bit 0 at `+0x14` in the `+0x1b0` entry | I |
| `0x70017178b0` | scans `+0x938` entries and returns a boolean bit | I |
| `0x7001717940` | third read of bit 0 at `+0x14` in the `+0x1b0` entry | I |
| `0x700171799c` | returns 1 for `x0`==5, or `x0`==2 and `x1`==2 | I |
| `0x70017179c0` | parses head-name strings with sscanf, strstr and sprintf | C |
| `0x7001718ee8` | forwards the `+0x8` pointer to `f_700171c2a0` | I |
| `0x7001718ef0` | loads a head: parses names and walks the `+0x550` list | I |
| `0x7001719358` | maps enum `x0` 0..8 to output bytes `0x12` and 1 | I |
| `0x70017193c0` | allocates from the `+0x968` pool and copies the `x22` buffer | I |
| `0x7001719700` | zeroes the `+0x960` table entries and frees them | I |
| `0x7001719760` | resets 30 entries of the `+0x960` table to Untextured | C |
| `0x70017197b4` | releases the pointers stored from `+0x460` | I |
| `0x7001719950` | scans the `+0x550` list for a matching pointer and updates it | I |
| `0x7001719c50` | stores a nibble-encoded id at `+0x104` and rebuilds via `f_7001719cd0` | I |
| `0x7001719cd0` | builds a head part by id up to `0x1d` (mask, decal) | C |
| `0x700171a0a8` | rebuilds 30 parts from 16-bit ids at `0x38` stride | I |
| `0x700171a22c` | rebuilds the 30-part list and stores `x21` at `+0x20` | H |
| `0x700171afd0` | allocates and fills a render object via `f_70017578b0` and `f_7001759850` | I |
| `0x700171badc` | tests type `0x13` and id `0x7bd` then sets the `x2` flag | I |
| `0x700171bb34` | decodes 3-bit and 2-bit fields of `LD32[x1+0x8]` for helmet params | I |
| `0x700171bfcc` | calls `f_70012c3c00` on the `+0x118` sub-object when present | I |
| `0x700171c26c` | latches flag `+0x1c9` and stores `x1` at `x0+0x8` | I |
| `0x700171c2a0` | recursively releases a linked structure then notifies at `+0xd00` | I |
| `0x700171c300` | calls `f_700176fe94` on three regions of the `+0x7a8` block | I |
| `0x700171c480` | resets the `+0x5dc` block with float constants, tail `f_70000001d0` | I |
| `0x700171c730` | invokes `f_7001824b74` with `0x13` and clears the `+0x9a0` byte | I |
| `0x700171c94c` | gated on `+0x128`: calls `f_700181c83c` with 1 and reads `+0xda0` | I |
| `0x700171cea0` | builds a list at `+0x70` from `f_70017c1888` results | I |
| `0x700171dd54` | gated on `+0x128`: calls `f_700171dd88` then stores `x9` at `+0xc8` | I |
| `0x700171dd88` | state step when `+0x5d8` equals 1, calls `f_7001774804` | I |
| `0x700171ec08` | clears `+0x128` when the type field equals 4 or 5 | I |
| `0x700171eea0` | dispatches on part id 1..`0x23` to `f_7001712a40` and `f_7001712ac8` | I |
| `0x700171f06c` | handles ids 1 and 2 up to `0x31` via `f_7001712a40` | I |
| `0x700171f1b0` | stores `x9` at `+0xca0` when field `+0xcd4` is 10 to 12 | I |
| `0x700171f1dc` | prints two fixed strings via puts | C |
| `0x700171f200` | constructs sub-objects at `+0x2cc8` and `+0x1ce8`, tail `f_700175ac48` | I |
| `0x700171f28c` | destroys six sub-objects then tail-calls `f_700175ac60` | I |
| `0x700171f2b4` | variant destructor pass over six sibling sub-objects | I |
| `0x700171f820` | destructor: fixes vptrs, frees `+0x1648`, calls `f_7001717270` | I |
| `0x700171fb60` | queries `f_7001384124` then reads flags at `+0x490` and `+0x468` | I |
| `0x700171fbd0` | copy-constructs a basic_string and vector from `x2` | C |
| `0x700171fd60` | releases the buffer at `+0x0` and notifies through `+0xd00` | I |
| `0x70017200d8` | allocates `0xa3` bytes and memcpys the `+0x1400` block | I |
| `0x70017201bc` | copies the GPU buffer at `+0x1530` into a fresh allocation | I |
| `0x70017203c8` | resets the `+0xed0` block when `+0xea0` is present | I |
| `0x70017204dc` | updates the `+0xed0` block and tail-calls `f_70012d9a10` | I |
| `0x70017206b4` | creates per-part `TransformTexture`%d textures with operator new | C |
| `0x7001720818` | releases the `+0xa28` texture list then rebuilds via `f_70017206b4` | I |
| `0x7001720aa0` | rebuilds textures then clears counters at `+0xa30` to `+0xa48` | I |
| `0x7001720ae8` | lazily initialises the 14-entry static table at `+0x440` | I |
| `0x7001721948` | destructor: sets vptrs, frees members, clears `+0xe58` and `+0xd0` | I |
| `0x7001721ba4` | deleting destructor: runs `f_7001721948` then frees the object | I |
| `0x7001721bd0` | walks a list while `+0x7e8` pointer and `+0x7f0` count allow | I |
| `0x7001722b24` | matches the `+0x1680` cache entry via `f_7001697e28` | I |
| `0x7001722d44` | reads a float at `+0xc` through `+0x10c0`/`+0x60`/`+0x218` | I |
| `0x7001722fdc` | builds a texture name with .$(EXT_TEX) and loads it | C |
| `0x70017232e0` | formats a `%s`/`%s`/`%s`%s path and loads the asset | C |
| `0x70017234ec` | sets the `+0x1660` part from a `%s`-normal name and stores it | C |
| `0x7001723934` | chooses a variant when style `+0xc0` equals 7, reads byte `+0x21` | I |
| `0x7001723d90` | validates asset magic `0x34f6` and sets up name strings | C |
| `0x7001723ea8` | applies a style change unless the two objects are equal | C |
| `0x70017240b8` | applies render style: rebuilds parts and calls `f_7001730c18` | I |
| `0x70017252cc` | virtual dispatch on the `+0x1668` part then calls `f_70017619dc` | I |
| `0x7001725e58` | looks up the `+0xb28` entry and forwards its `+0x1d8` object | I |
| `0x7001725eb0` | transforms a point by the `0x40`-byte matrix at `x0`+`x2`*`0x40` | I |
| `0x7001726ecc` | copies vertex data reached through `+0xe58`/`+0x48`/`+0x28` | I |
| `0x7001727150` | large mesh upload through `+0xe58` with memcpy and `f_70016d81ac` | I |
| `0x7001727860` | sets up floats -1 and 1e-5 then calls `f_70013f1050` | I |
| `0x7001727a4c` | gated on `+0x288` bit 2 and `+0xf29`, calls `f_70013e9870` | I |
| `0x7001728028` | selects LOD by `+0x174` and the `+0x3f8` flag, calls `f_700138628c` | I |
| `0x7001728874` | GPU draw setup with `f_7001772544` and `f_7001772568` | I |
| `0x7001728d1c` | per-frame update: checks magic `0x34f6`, calls `f_7001715694` | I |
| `0x7001728fe0` | calls `f_70018c1360` with 0.0 and 1.0 then indexes a table | I |
| `0x7001729080` | builds a draw descriptor with a 12.0 float, calls `f_70011a01b8` | I |
| `0x70017291e4` | wraps `f_7001729080` with -1.0, sets `+0xe0` and `+0xe8` | I |
| `0x700172929c` | rebuilds the descriptor via `f_7001729080`, tail `f_70017bd240` | I |
| `0x7001729570` | sets dirty bits `+0xe56` and `+0xe57` and clears `+0x100` | I |
| `0x70017295ac` | returns whether the float at `+0x104` is greater than zero | I |
| `0x70017295c0` | loads the `+0xd0` object when `+0x20` flag bits match | I |
| `0x700172a0d8` | if `+0xfc` is positive calls `f_700174b9b0` with 1 and 0 | I |
| `0x700172a13c` | updates the `+0x1668` part when `+0x1590` is present | I |
| `0x700172a3f4` | prepares render state then tail-dispatches through `x2` | I |
| `0x700172a6c0` | increments the `+0x938` count, calls `f_70011f8190`, sets bit `0x20` | I |
| `0x700172a768` | returns the render-state thread field at `+0x820` | I |
| `0x700172a7f0` | allocates a `0x24`-by`-0x50` render buffer and zeroes it | I |
| `0x700172a840` | runs WookieStandardDeviationPass_H for the `+0x10c0` context | C |
| `0x700172a924` | compares a float and calls `f_70012b4170` on the `+0x4e0` block | I |
| `0x700172abe0` | large render batch submitting draws via `f_7000de8de0` and `f_70012d875c` | I |
| `0x700172bf70` | render stage issuing `f_70013f0100`/`f_70013f0190` and `f_70012b4170` | I |
| `0x700172c6e0` | render stage: `f_70012b41e0` with 5 then `f_70012b4170` | I |
| `0x700172e130` | passes a three-element index array to `f_70014aea4c` | I |
| `0x700172e240` | renders the `PuffSprite` effect via `f_70014b1e00` | C |
| `0x700172e514` | applies style bitmask `x1` to the `+0xd0` object | I |
| `0x700172e724` | ensures the cached object at `x19+0x20` then tail-calls `f_70016cd554` | I |
| `0x700172e7cc` | indexes the `0x650`-stride player table and processes `+0x288` | I |
| `0x700172f2fc` | selects one of four floats by `x1`-1 and tail-calls `f_7001761940` | I |
| `0x70017304fc` | maps the style id `x1` to `f_70017bd700` and `f_70017bd7b0` calls | I |
| `0x7001730730` | ensures the cached object at `x2+0x20` then tail-calls `f_7001704090` | I |
| `0x70017307b4` | reads the 16-bit id at `+0x9a` defaulting to `0x432e` | I |
| `0x700173084c` | decodes 3-bit field of `+0x8` and calls `f_700171badc` | I |
| `0x7001730ae0` | creates render items for a part then tail-calls `f_70017068e8` | I |
| `0x7001730de8` | lazily builds the `+0x7c0` shared cache and calls `f_700076ce78` | I |
| `0x7001731100` | frees the `+0x1678` texture handle and clears the field | I |
| `0x7001731150` | rebuilds render items of the `+0x1668` part via `f_70017c2ba4` | I |
| `0x700173169c` | tears down the `+0xa80` state after `f_7001715210` | I |
| `0x7001731968` | allocates a render object from the `+0xd90` target | I |
| `0x7001731ae8` | builds the draw list when the `+0xcd0` flag is set | H |
| `0x7001732494` | destructor: sets vptrs and forwards to `f_7001721948` | I |
| `0x7001732500` | deleting destructor: `f_7001732494` then free | I |
| `0x7001732558` | copies a `0x100`-byte name block and applies the style | C |
| `0x70017327a0` | destroys the two members at `+0x4b8` and `+0x4c8` | I |
| `0x7001733fe4` | creates then initialises the accessory object | I |
| `0x7001734010` | lazily allocates `0x50` bytes at `+0x438` and calls `f_7001735830` | I |
| `0x7001734130` | constructs a container from `x2` and frees on failure | I |
| `0x70017342b0` | frees the `+0x438` cache and its sub-objects | I |
| `0x7001734534` | forwards the `+0x9f0` method table to `f_7001734550` | I |
| `0x7001734754` | destructor: destroys two members then tail-calls `f_700061ccc0` | I |
| `0x70017347b8` | allocates a `0x30`-byte object with three constructed members | I |
| `0x7001734c1c` | forwards the `+0xa68` method table to `f_7001734c40` | I |
| `0x7001734e44` | destructor for the second broadcaster: two member destructors | I |
| `0x7001734ea8` | allocates the second broadcaster's `0x30`-byte object | I |
| `0x7001735310` | copies skeleton data then calls `f_70013e9590` and `f_70013e9ac4` | I |
| `0x7001735830` | builds the hash map at `+0xd08` with `__next_prime` | C |
| `0x7001735b40` | vector growth: allocates and copies, rejects bad lengths | I |
| `0x7001735da0` | grows the vector and frees the old block | I |
| `0x7001735f40` | rehashes the map into new buckets | I |
| `0x7001737a8c` | latches `+0x768` then zeroes the `+0x208` and `+0x220` counters | I |
| `0x7001737ac4` | frees the `+0x758` handle and related texture resources | I |
| `0x7001738168` | submits the `+0xc0` mesh through `f_70012c3ea0` and `f_70012c4980` | I |
| `0x7001738550` | second submit path drawing the `+0x68` buffer | I |
| `0x7001738b68` | per-frame draw: runs `f_7001738bc0`, `f_7001738fa0`, `f_7001738550`, `f_7001738168` | I |
| `0x7001738bc0` | builds render items via `f_70017578b0` and `f_7001759850` | I |
| `0x7001738fa0` | alternate draw path calling `f_70017bd700` and `f_70017bd69c` | I |
| `0x70017394c0` | zero-initialises the object, copying `+0x510` into `+0x4c` | I |
| `0x7001739510` | initialises the `+0x2d0` array and vptr from `+0x510` | I |
| `0x7001739bb0` | latches `+0x3d8` then tail-calls `f_70017395b0` | I |
| `0x7001739bd8` | virtual update reading the `+0x18` part state and byte `+0x23` | I |
| `0x7001739f50` | draws the `+0x88` mesh via `f_70012c3ea0` and `f_70012c4980` | I |
| `0x700173a0b0` | builds render items for the `+0x18` part | I |
| `0x700173abe4` | virtual slot 4: dispatches `+0x88` then stores a new node | I |
| `0x700173ad80` | destroys three lists in the `+0xd30` block | I |
| `0x700173ae40` | constructs the `+0x8b8` block with floats and two helpers | I |
| `0x700173b03c` | sets vptr from `+0x8d0` and clears fields `+0x10` and `+0x20` | I |
| `0x700173b058` | destructor: sets vptr and releases the `+0x8` element | I |
| `0x700173b0b8` | destructor variant releasing both the `+0x0` and `+0x8` elements | I |
| `0x700173b10c` | deleting destructor: runs `f_700173b058` then frees | I |
| `0x700173b1e4` | zero-initialises a `0x168`-byte structure | I |
| `0x700173b214` | zero-initialises a second `0x160`-byte structure | I |
| `0x700173bdc0` | builds a %08X_%08X cache key and looks it up | C |
| `0x700173bf28` | gated on `+0x888`: builds a key then tail-calls `f_700173bf70` | I |
| `0x700173bf70` | resolves the `+0xda0` cache entry via `f_700173c0f0` | I |
| `0x700173c0f0` | loads a cached head entry and copies its transform via `f_7001715bf0` | I |
| `0x700173c5a4` | clears `+0x40`..`+0x60` when `+0x12d` is set, then calls `f_700173efe0` | I |
| `0x700173c640` | resolves a cached asset by the %08X_%08X key | C |
| `0x700173cff8` | clears cached entries when the `+0xda0` flag is set | I |
| `0x700173d074` | allocates a `0x4e0`-byte head object, default name Null | C |
| `0x700173e630` | builds a `%s`/`%s`/%s_head path and loads the head textures | C |
| `0x700173ec34` | releases two cached head handles when `+0xda0` is set | I |
| `0x700173ec8c` | lazily creates the shared resource via `f_700173edd8` | I |
| `0x700173edd8` | allocates a GPU resource defaulting to the empty name | I |
| `0x700173efe0` | frees a GPU resource then calls `f_70017403c0` | I |
| `0x700173f390` | loads a model asset by key with the .$(EXT_TEX) variant | C |
| `0x700173f970` | copies a name with strncpy and loads its .$(EXT_TEX) variant | C |

</details>
<details>
<summary><code>0x7001740000</code> – <code>0x700177ffff</code> · 377 functions</summary>

| Address | Role | Tag |
|---|---|---|
| `0x70017400f8` | registers a resource with the loader, creating it via `f_700173edd8` | I |
| `0x70017403c0` | checks three pointer fields then runs uniform setup | I |
| `0x700174073c` | zeroes a `0x30`-byte struct when the flag byte is set | I |
| `0x700174076c` | builds a texture file name and loads it | C |
| `0x70017416e0` | gates head-cache build on the counter at `+0x898` | I |
| `0x70017419e0` | loads a head object and builds its materials | I |
| `0x7001741dc0` | compares two flag bytes and combines the outcome into a bool | I |
| `0x7001741e90` | reads manager flag at `+0xda0` and builds the texture set | I |
| `0x70017421a0` | returns whether the counter at `+0x898` reached 1 | I |
| `0x7001742220` | when state `0x894`==2 loads a .$(EXT_TEX) texture | C |
| `0x7001742350` | drives head and face model setup from the `+0xda0` state | C |
| `0x7001742580` | generates a cached head asset named %08X_%08X | C |
| `0x70017428dc` | allocates and fills the MLBPlayerManager object on first use | C |
| `0x7001742a50` | walks entries counted at `+0x410` and clears them | I |
| `0x7001745bd0` | allocates aligned memory and appends an entry to a vector | C |
| `0x7001746090` | loads `extraPlayers.csv` and adds the extra players | C |
| `0x7001746494` | forwards the pool pointer at `+0x320` with flag 1 | I |
| `0x7001746a90` | builds a player from the `ColorPalette` colour table | C |
| `0x7001747480` | times a frame against a tick budget, returns early | I |
| `0x7001747500` | empty body, returns immediately | H |
| `0x7001747510` | per-frame player render: sets state then renders | I |
| `0x7001747d60` | dispatches a camera vtable call and returns 1 | I |
| `0x70017480c8` | waits on a lock then strides over head clone entries | C |
| `0x70017481e0` | locks the head clone list and walks its stride | I |
| `0x70017483a0` | stores the computed entry count at `[x19]` under lock | I |
| `0x70017485a0` | renders all players for the frame, team by team | C |
| `0x70017498a0` | submits one player draw then tails `f_700170bfc0` | I |
| `0x700174a1c0` | kicks off the player render job via `f_70017533a0` | I |
| `0x700174a310` | renders players under lock and waits for the kick | I |
| `0x700174a570` | waits for player render jobs to finish | C |
| `0x700174a680` | waits on the render kick then jumps to `x1` | I |
| `0x700174a790` | runs the render wait loop and tests a flag | I |
| `0x700174aea0` | renders the player list when the `+0xe70` flag is set | I |
| `0x700174b200` | submits a render pass when byte `+0x12f` is set | I |
| `0x700174b450` | dispatches vtable slot `+0x20` of the `+0xc0` object | I |
| `0x700174b4d0` | dispatches the object held at `+0xff0` | I |
| `0x700174b560` | gates on flag bits at `+0x7b5` then dispatches `+0x4f8` | I |
| `0x700174b8cc` | waits on the render kick when `+0x6bc` is set | I |
| `0x700174b978` | clears the slot at `[x9+0x118]` plus index*8 | I |
| `0x700174b9b0` | submits a GPU job carrying the argument at `sp+0x4c` | I |
| `0x700174c470` | stores a graphics-state byte at `+0x2c` | I |
| `0x700174c550` | forwards the `+0xe70` flag and `+0x88` data to the job | I |
| `0x700174c5a0` | linear search of 16-bit keys at `+0x9a` for `x0` | I |
| `0x700174c5e4` | builds a player object when the index is at most `0x1ff` | I |
| `0x700174c79c` | parses a CSV line into a player record | C |
| `0x700174cd78` | unsubscribes the two broadcaster methods at `+0xe80` and `+0xe78` | I |
| `0x700174d1b8` | destructor: releases two members then frees the object | C |
| `0x700174d20c` | clone: allocates and fills a `0x28`-byte copy | I |
| `0x700174d82c` | allocates a `0x10`-byte pair holding vtable and argument | I |
| `0x700174d8c0` | grows a vector, moving 8-byte elements with memmove | C |
| `0x700174de9c` | clears three sub-objects at `+0x70`, `+0x190` and `+0x2b0` | I |
| `0x700174df70` | installs the vtable from `+0x178` and prepares `+0x510` | I |
| `0x700174e5c0` | sets the once-only warning byte then logs the dgrp error | C |
| `0x700174e5f0` | updates the character sub-object at `+0x1688` | I |
| `0x700174ec48` | reads dimensions at `+0x110` and `+0x114` into an output rect | I |
| `0x700174ecf8` | returns the 16-bit field at `+0x4` of object`+0x68` | I |
| `0x700174ed10` | tests the 16-bit field at `+0x2` then reads `+0x8f8` | I |
| `0x70017506d8` | combines two flag bytes into one output bool | I |
| `0x70017507e8` | releases a referenced object and clears three fields | I |
| `0x70017509bc` | initialises float constants around `+0x48` and clears bytes | I |
| `0x7001750a40` | installs vtable from `+0x1c0` and dispatches sub-object `+0x30` | I |
| `0x7001750e6c` | one-shot flag then loads a `MasterFiles` character asset | C |
| `0x7001750e8c` | releases and clears the object pointer at `+0x650` | I |
| `0x7001750ec4` | GPU path: sets up the model then virtual call `+0x28` | I |
| `0x70017511b0` | applies the dirt-channel material from texture set `+0x180` | I |
| `0x7001751968` | frees the object at `+0x660` and clears the pointer | C |
| `0x7001751bc0` | applies the cleat shoe model at `+0x660` | C |
| `0x7001751cd0` | forwards model`+0x38` with id `0x11b` | I |
| `0x7001751cf0` | sets the shoe variant using `+0x158` and a flag bit | I |
| `0x7001751e2c` | creates and registers a model when flag bit 3 is clear | I |
| `0x70017528d0` | builds the _%08X key from the object at `+0x1f0` | C |
| `0x7001752dec` | formats a _%08X key for the object at `+0x1f0` | C |
| `0x7001752e9c` | creates a player model, defaulting the argument to `+0x1f0` | I |
| `0x70017532d0` | destroys the `+0x918` object and clears the pointer | C |
| `0x7001753308` | creates the `+0x918` helper object on first use | I |
| `0x70017533a0` | builds an array argument advancing by 8 bytes | I |
| `0x7001753410` | loads the subsystem pointers at `+0xdc8`, `+0xd18` and `+0xd30` | I |
| `0x70017536f8` | sets a pending byte then runs the per-frame update | I |
| `0x7001753720` | sleep-polls the flag at `+0x910` on this thread | C |
| `0x700175388c` | runs a compute pass sized from `+0x2b8` | I |
| `0x7001753d14` | computes a float pair at `+0x165c` and `+0x1668` | I |
| `0x7001754010` | constructor: installs two vtables from `+0x258` | I |
| `0x700175406c` | destructor: runs `f_7001754010` then frees the object | C |
| `0x7001754090` | setter for `+0x1670` that queries the new object | I |
| `0x7001754144` | reads the `+0x1670` object and updates `+0x166c` | I |
| `0x70017541e8` | clears state bit 4 and dispatches vtable `+0x40` | I |
| `0x700175430c` | initialises a scene object and stores its id at `+0x3228` | I |
| `0x7001754370` | constructor: vtable from `+0x260`, then init child `+0x3238` | I |
| `0x7001754414` | destructor: `f_7001754370` then frees the object | C |
| `0x7001754438` | allocates a `0xb0`-byte ball-boy character and links it | I |
| `0x7001754ac0` | sorts an array of 8-byte entries with qsort | C |
| `0x7001754b40` | comparator: floats at `+0x4`, falling back to ints at `+0x0` | I |
| `0x7001754b7c` | computes an angle with acosf from two vectors | C |
| `0x7001754c8c` | angle helper: acosf of a dot product clamped to 1 | C |
| `0x7001754ff0` | resets byte `+0x16c4` and stores state 4 at `+0xc0` | I |
| `0x7001755210` | destructor thunk: `f_70017550b4` then free | C |
| `0x70017569ec` | matches a scene name with strcmp and sets mode 5 | C |
| `0x7001756b80` | creates the scene object at `+0x16b0` from `+0xd08` | I |
| `0x7001756d64` | frees the buffer at `+0xb00` and clears a byte | C |
| `0x7001756e84` | clears `+0x17c4` then updates and submits two sub-objects | I |
| `0x7001756fe0` | renders only when alive and `+0x17c4` is set | I |
| `0x7001757330` | updates render state under a lock | I |
| `0x700175742c` | publishes the draw when both low flag bits are set | I |
| `0x7001757820` | returns whether the byte at `+0xb48` is zero | I |
| `0x7001757840` | returns the first entry of the `+0x2e0` table | I |
| `0x70017578b0` | returns a 32-bit entry from the `+0xb50` table | I |
| `0x7001757920` | returns table byte `+0x6` unless it is `0x63` | I |
| `0x7001757990` | returns the 16-bit value at table entry `+0x6` | I |
| `0x7001757a00` | looks up an accessory by name using strcmp | C |
| `0x7001757a84` | returns `+0x8` of the `0x20`-stride array entry `x0` | I |
| `0x7001757aa0` | returns `+0x10` of the `0x20`-stride array entry `x0` | I |
| `0x7001757ac0` | searches the `+0x2e0` table for a matching value | I |
| `0x7001757b20` | returns whether the table entry byte equals 1 | I |
| `0x7001757b80` | returns the 16-bit field just before table entry `+0x8` | I |
| `0x7001757bf0` | returns bit 0 of field `+0x10` of the entry | I |
| `0x7001757c50` | builds a name string then dispatches a command | C |
| `0x7001759330` | returns `+0x30` of the table entry or default `+0xc29` | I |
| `0x70017593a0` | returns `+0x38` of the table entry or default `+0xc29` | I |
| `0x7001759410` | returns a table byte and fills several defaults | I |
| `0x7001759850` | applies the mtl=1 material to the accessory parts | C |
| `0x7001759b04` | clears the `0x1a8`-byte block at `+0x1b8` and resets fields | I |
| `0x7001759bc0` | installs vtable `+0x300` and frees children at `+0x1c8` | C |
| `0x7001759c30` | tears down and reinitialises the list at `+0x308` | I |
| `0x700175a154` | one-shot flag then rebuilds the `+0xc38` list | I |
| `0x700175aa28` | clears byte `+0x8` then runs the material update | I |
| `0x700175b298` | constructor: zeroes `+0x1660` and `+0x1668`, installs vtables | C |
| `0x700175b340` | destructor: `f_700175b2ec` then frees the object | C |
| `0x700175b364` | detaches: clears `+0xe58`, `+0xd0` and the alive bit | I |
| `0x700175ba54` | loads the renderer at `+0xd08` for the `+0x1670` object | I |
| `0x700175bb14` | indexes the `+0xdb0` table by id at most `0x1d` | I |
| `0x700175bd90` | picks a variant from the list at `+0x330` | I |
| `0x700175be18` | maps a value 0xe..`0x15` to a mesh via `+0x10c0` | I |
| `0x700175c408` | forwards the `+0xe58` object when the alive bit is set | I |
| `0x700175c490` | solves pose/IK chains and stores angles at `+0x14` | C |
| `0x700175cd70` | converts a small mode enum into interpolated clamped values | I |
| `0x700175d0d0` | rebuilds pose arrays with operator new[] and IK | I |
| `0x700175daf4` | indexes the 32-bit table at `+0x648` for ids at most `0x31` | I |
| `0x700175db14` | tests bit `x0` of the constant `0x1000000000` | I |
| `0x700175db30` | tests bit `x0` of the constant `0x71fe00000000` | I |
| `0x700175db50` | tests bit `x0` of the constant `0x8e0100000000` | I |
| `0x700175db70` | setter for the alive bit that updates `+0xe58` | I |
| `0x700175dd88` | forwards a zeroed vector to the `+0xe58` object | I |
| `0x700175df2c` | virtual call through vtable `+0x98` then pose update | I |
| `0x700175e29c` | loads the player texture master file and compute shader | C |
| `0x700175e3fc` | checks magic `0x34f6`/`0x1e0001` then runs `f_700171f1dc` | I |
| `0x700175e754` | updates the model at `+0xea0` with two transform helpers | I |
| `0x700175e7c0` | runs the mesh build when alive and shaped | I |
| `0x700175ebcc` | branches on mode `+0x23`==7 and updates `+0x1940` | I |
| `0x700175ed18` | full pose update calling the bone and IK helpers | I |
| `0x700175f2f0` | computes joint angles with acosf and applies the pose | I |
| `0x700175fd24` | builds the character mesh vertices and bones | I |
| `0x7001760344` | transforms a vertex and tests a threshold | I |
| `0x7001760480` | computes a 3-float vector from `+0x18` to `+0x20` | I |
| `0x7001760680` | iterates the three mesh ranges `+0x2b0`, `+0x330`, `+0x5b0` | I |
| `0x7001760974` | sets default scalars in the thread-local block at `+0x1814` | I |
| `0x7001760c00` | generates a `0x4f4`-slot float curve table | I |
| `0x7001760f30` | samples a curve at t and interpolates two floats | I |
| `0x7001761310` | forwards float arguments to `f_70013edc2c` | I |
| `0x7001761548` | returns whether the character is alive and shaped | I |
| `0x70017616b0` | queries two vtable slots then forwards to `f_70017bd540` | I |
| `0x70017619ac` | clamps a float to 0..1 and stores it at `+0x1528` | I |
| `0x70017619dc` | attaches a head model and resets `+0x14f0` | C |
| `0x7001761c40` | resets the head texture transform to identity | I |
| `0x7001761cb0` | loads the dirt/complexion material and starts its draw | I |
| `0x7001762218` | transforms a 3-float vector with fma and writes it | I |
| `0x70017623b0` | decodes an RGBA byte word to floats and applies powf | C |
| `0x7001762460` | maps an enum through the byte table at `+0x8de` | I |
| `0x70017624d0` | returns a table byte at `+0x2a4` or `x0`-4 | I |
| `0x70017624f0` | empty body, no operations | H |
| `0x70017628d0` | adds the model at `+0xea0` to the draw list | I |
| `0x7001762970` | releases the model at `+0xea0` and unregisters it | I |
| `0x7001762c40` | writes code 0 or 4 to two output ints | I |
| `0x7001762cd0` | byte-swaps the packed colour word at `+0xfc8` | I |
| `0x7001762f38` | checks accessory index at most `0x1b` against the `+0x1668` flags | I |
| `0x7001762fdc` | for accessory id at most `0x76` forwards model `+0xbc` | I |
| `0x700176308c` | resolves accessory lookups and submits the material draw | I |
| `0x7001764500` | packs per-part fields from the accessory lookups | I |
| `0x7001764708` | computes a UV scale from the pair at `+0xec` and `+0xee` | I |
| `0x7001764780` | returns the renderer handle at `+0xd30` or `+0xed0` | I |
| `0x70017647ec` | returns the constant 0 | I |
| `0x70017647f4` | zeroes five fields and stores `x8` at `+0x40` | I |
| `0x7001764810` | clears bits of the flags at `+0x44` and detaches | I |
| `0x70017648c0` | tears down the `+0x988` block then its `+0xa90` children | I |
| `0x70017648d0` | frees four sub-blocks at `+0xa90` and reinitialises | I |
| `0x7001764920` | constructor: sets defaults at `+0x98` and copies a name | C |
| `0x7001764b58` | copies up to `0x3f` characters into `+0x78` | C |
| `0x7001764b84` | sets the position template from field `+0x8c` | C |
| `0x7001764ed4` | sets flag `+0x16` when mode `+0x23` is at most 1 | I |
| `0x7001764f28` | sets flag `+0x15` when mode `+0x23` equals 3 | I |
| `0x7001764f7c` | stores `x1` at `+0x22` only when it is at most 0xd | I |
| `0x7001764f8c` | accumulates a clamped float into the per-part table `+0x48` | I |
| `0x7001764fcc` | reads a float at `+0x48` of the per-part entry | I |
| `0x7001764fe0` | clamps a value to at least 0 into the table | I |
| `0x7001765010` | allocates a `0x18`-byte node and pushes it on `+0xfe8` | I |
| `0x7001765070` | allocates a `0x28`-byte object and increments a counter | I |
| `0x70017650f8` | event handler for code `0x45` touching `+0xfc8` | I |
| `0x70017651d0` | 2-D accessor: base `+0xeb8`, stride `0x108`, index `x1`*8 | I |
| `0x7001765200` | handles command codes `0x3d` and `0x4e` under the `0xe0` limit | I |
| `0x70017655d4` | clears one flag byte and sets another | I |
| `0x7001765600` | sets the `+0xfc0` flag then walks the `+0xeb8` array | I |
| `0x70017656f4` | handles three event codes by setting bits at `+0x190` | I |
| `0x7001765768` | mode ids `0x6d`/`0x6e`/`0x28e` branch, then tail `f_70017616b0` | I |
| `0x700176610c` | returns table entry at `+0x958` indexed by `x0` clamped to 6 | I |
| `0x700176612c` | returns table entry at `+0xd28`, index clamped to 3 | I |
| `0x700176614c` | returns table entry at `+0x948`, index clamped to 1 | I |
| `0x700176616c` | bounds-checks indices, loads `+0xeb8` record, dispatches slot `+0x58` | I |
| `0x70017661b0` | loops over the `+0xeb8` entry array, counting in `x22` | I |
| `0x700176629c` | returns table entry at `+0x928`, index clamped to 3 | I |
| `0x70017662bc` | returns table entry at `+0xd48`, index clamped to 4 | I |
| `0x70017662dc` | validates `x0`/`x1` and index `x2`, calls `f_7001764708` and `f_7001742580` | I |
| `0x70017663b0` | very large update batch calling `f_700184ad00`, `f_70011f70e0`, `f_7001742580` | I |
| `0x7001767fc0` | calls `f_700181a6bc` on `+0x998` then tails `f_7001768030` | I |
| `0x7001768030` | rejects null and id `0x1a`, then calls `f_7001723ea8` and `f_7001742580` | I |
| `0x70017681bc` | bounds-checked read of `+0xe58` from the `+0xeb8` table | I |
| `0x70017681fc` | reads `+0xe58` of the `+0x928` entry, else 0 | I |
| `0x7001768224` | reads `+0xe58` of the `+0xd28` entry, else 0 | I |
| `0x700176824c` | stores byte `x1` at `+0x22` of the `+0x928` entry | I |
| `0x700176827c` | virtual call on the `+0xd28` entry with flag `x1` | I |
| `0x70017682a8` | virtual call on the `+0xd48` entry with flag `x1` | I |
| `0x70017682d4` | clamps the float at `[x8]` against constant `0x3dcc0000` | I |
| `0x700176830c` | gates on the `+0xa70` byte then tails `f_70013897f0` | I |
| `0x7001768330` | compares the floats at `+0x8` and returns -1, 0 or 1 | I |
| `0x7001768370` | replaces a `+0xf98` slot pointer and notifies `f_70017203c8` | I |
| `0x7001768398` | clears the first `+0xf98` slot via `f_70017204dc` | I |
| `0x7001768404` | sets a `+0xf60` slot pointer and notifies `f_70017203c8` | I |
| `0x7001768420` | clears the first `+0xf60` slot via `f_70017204dc` | I |
| `0x70017685e0` | scans the `+0x6a0` list for key `x0`, caches result at `+0x6b0` | I |
| `0x7001768640` | resets `+0xc0`/`+0xc8` counters and walks the `+0xff0` list | I |
| `0x70017686d0` | loops five `+0xeb8` entries, calling `f_7001764fe0` | I |
| `0x700176894c` | checks the `+0xf30` byte then walks `+0xeb8` with `0x108` stride | I |
| `0x7001768ba0` | bounds-checked `+0xeb8` element then tail `f_700175e7c0`, else 1 | I |
| `0x7001768be0` | builds transform params with -1.0 constant, calls `f_700175c408` | I |
| `0x7001768f00` | builds transform params from `+0x760` and calls `f_700175c408` | I |
| `0x7001769028` | indexes `+0xe08` and `+0xd40` tables by `x2`, calls `f_7001712ac8` | I |
| `0x7001769184` | allocates an 8-byte node for the list at `+0x1340` | I |
| `0x70017691b8` | on mode 3 feeds `+0x698` and stores into `+0x378` | I |
| `0x700176927c` | returns whether the `+0xc1c` state is 1 or 2 | I |
| `0x70017692ac` | returns true when the `+0xc1c` state equals 1 | I |
| `0x70017692ec` | destructor clearing the `+0xbd0` node then frees | I |
| `0x7001769568` | tears down via `f_700176958c` then releases member `+0x30` | I |
| `0x700176958c` | resets the object, clears `+0x800`/`+0x900`, frees via `f_70012b8300` | I |
| `0x7001769750` | regenerates mugshots through `f_70017699f8` (GeneratedMug_%d) with new[] | C |
| `0x70017698f0` | frees the mugshot list and reloads the `+0xd98` buffer | I |
| `0x700176a534` | copies eye-accessory controller setup via memcpy and `f_70017084c0` | C |
| `0x700176a630` | drops the `+0x804` lock, warning hang in kick via `f_70005a1a90` | C |
| `0x700176a744` | decodes `+0x70` bitfields into the parent scene node | I |
| `0x700176a830` | matches `+0xe8` scene nodes against `x8+0x18`, calls `f_700184e4bc` | I |
| `0x700176ac30` | loads the head asset via the `+0xc30` table, clears `+0x818` | I |
| `0x700176af20` | fills the head descriptor at `+0x32`, `+0x34`, `+0x38` | I |
| `0x700176b31c` | sets or clears flag `0x20` in the `+0x7fc` bitfield | I |
| `0x700176b33c` | sets or clears flag `0x40` in the `+0x7fc` bitfield | I |
| `0x700176b35c` | sets or clears flag `0x10` in the `+0x800` bitfield | I |
| `0x700176b37c` | sets or clears flag `0x20` in the `+0x800` bitfield | I |
| `0x700176b39c` | sets or clears flag `0x40` in the `+0x800` bitfield | I |
| `0x700176b3bc` | sets or clears flag `0x80` in the `+0x800` bitfield | I |
| `0x700176b3dc` | sets or clears flag 0x2 in the `+0x810` bitfield | I |
| `0x700176b3fc` | builds the head path via `f_700173e880` (`%s`/`%s`/%s_head) and strncpy | C |
| `0x700176bc24` | recreates mouth/eye parts via `f_70017076f8` and `f_70017076d0` | C |
| `0x700176bcf4` | releases the named part at `+0x8e0` via `f_70017076f8` | C |
| `0x700176bd84` | tests the `+0x1648` object float at `+0x20`, calls `f_70017772e0` | I |
| `0x700176c050` | large head rebuild calling `f_700176b3fc` and `f_70016c0bb0` | I |
| `0x700176c7c0` | uploads `+0x908` data via `f_7001844424` after `f_7001843ca8` | I |
| `0x700176cd90` | per-frame character build calling `f_700176bc24` and `f_700168d234` | I |
| `0x700176d4d0` | dispatches virtual slot `+0x88` of the `+0x20` object | I |
| `0x700176d814` | resolves render state for the `+0x208` resource | I |
| `0x700176da10` | hair setup gated on `HairCompute`::s_bForceMaskHairDynamics | C |
| `0x700176dd00` | allocates the mugshot manager buffer, logs `MemAlign` failure | C |
| `0x700176dde4` | constructs `MugshotManager` m_RtgtCam into the `+0xc40` slot | C |
| `0x700176de64` | destroys the mugshot manager at `+0xc40` and frees it | I |
| `0x700176de9c` | updates the manager `+0x8` field, notifies `f_70017234ec` | I |
| `0x700176decc` | forwards to `f_700176c050` if the `+0xc40` manager exists | I |
| `0x700176dee0` | forwards to `f_700176cd90` when `+0xc40` is set | I |
| `0x700176def4` | shifts arguments and tails `f_700176ac30` through `+0xc40` | I |
| `0x700176df10` | forwards to `f_700176af20` through the `+0xc40` manager | I |
| `0x700176df30` | builds the `+0xc20` entry, emitting via `f_70016c0bb0` | I |
| `0x700176dfd0` | checks the `+0xc20` entry count and returns a boolean | I |
| `0x700176e03c` | stores `x0` at manager`+0x20` then forwards to `f_700176a744` | I |
| `0x700176e060` | returns `LD16[x11+0xd8]` from the `+0x390` list node | I |
| `0x700176e0c0` | zero-fills and initialises the `0xf0`-byte descriptor fields | I |
| `0x700176e350` | frees the `+0x8` payload and its `-0x8` header | I |
| `0x700176e418` | clears descriptor fields and re-inits `+0xd0` via `f_700183a6f4` | I |
| `0x700176e570` | large descriptor setup calling `f_7001824b74` and `f_7000ded380` | I |
| `0x700176f400` | verifies the `[x0]`/`+0x8` header then calls `f_700176f544` | I |
| `0x700176f544` | per-entry update gated on `+0x18`, sets the `+0x20` flag | I |
| `0x700176fb00` | loops the count at `[x0]`, calls `f_70016c3da8` and `f_70016c5844` | I |
| `0x700176fbf0` | lazily allocates the `+0xc50` subsystem via `f_700176e0c0` | I |
| `0x700176fcc4` | destroys the `+0xc50` subsystem and frees it | I |
| `0x700176fcfc` | forwards to `f_700176f400` through `+0xc50` | I |
| `0x700176fd10` | forwards to `f_700176e570` through `+0xc50` | I |
| `0x700176fd30` | stores `x0` at `+0x18` of the `+0xc50` subsystem | I |
| `0x700176fd44` | forwards to `f_700176fb00` through `+0xc50` | I |
| `0x700176fd58` | constructor: inits `+0x2f0`, `+0xed8`, `+0xf10`, memsets `0x188` bytes | I |
| `0x700176fe94` | destroy: `f_700176fec0` then releases `+0x2f0` via `f_7001778a4c` | I |
| `0x700176fec0` | refreshes appearance: requires `+0xec8`==`0x1c`, clears `+0xf4d` | I |
| `0x7001770028` | if `+0xf59` set, memsets `0x160` bytes and frees `+0x160` | I |
| `0x70017700e0` | validates appearance id `+0xec8`, `+0x98` asset and `+0x2cf` flags | I |
| `0x70017712a8` | builds a string via strcpy, bounds-checking `x1` against `0xfd` | I |
| `0x7001772468` | rebuilds the `+0xf60` texture from `+0xeac`, `+0xea0`, `+0xec0` | I |
| `0x70017724a8` | tests `f_70018260f0` then reports via `f_7001824b74` | I |
| `0x7001772544` | material lookup with `+0xa8` override for slot `0x15`, tail `f_70005d4564` | I |
| `0x7001772568` | texture lookup with `+0x158` override for slot `0x15`, tail `f_70005d45d4` | I |
| `0x70017742ec` | writes 2 or 3 at `[x0]` from the boolean `x1` | I |
| `0x7001774304` | resets the `+0xed8` then `+0xf10` containers via `f_70007a1990` | I |
| `0x7001774678` | compares the 8-byte tag at `+0xe98` with strncmp | I |
| `0x70017746ac` | returns whether `+0xf4f` is set and `+0xeac` in `0x23`..`0x9a` | I |
| `0x70017746cc` | returns 4 when `+0xeac` in range and `+0xf4f` set | I |
| `0x70017746ec` | calls `f_70007a2dec` and returns the low 16 bits | I |
| `0x700177472c` | compares the `+0xed8` accessor result with `0x200` | I |
| `0x7001774754` | compares the `+0xed8` accessor result with `0x40` | I |
| `0x700177477c` | compares the `+0xed8` accessor result with 4 | I |
| `0x70017747d4` | returns 0 | I |
| `0x70017747dc` | returns the `+0x1e0` slot texture via `f_70005d4564` | I |
| `0x70017747f0` | returns the `+0x230` slot texture via `f_70005d45d4` | I |
| `0x7001774d04` | destructor clearing `+0xe58` and the vtable-base `+0x10` pointer | I |
| `0x7001774db4` | deleting destructor: `f_7001774d04` then free | I |
| `0x7001774f10` | slot 31: bails unless the `+0x10c0` scene and `+0x2e0` exist | I |
| `0x70017761ec` | frees the list head at `+0x400` and clears it | I |
| `0x700177663c` | slot 39: draws when the `+0x20` flag bits equal 3 | I |
| `0x7001776ad8` | slot 40: applies the `PlayerShaderSpecFresnel` `+0xb80` material | C |
| `0x7001776d0c` | slot 42: applies the `+0xb80` material, tails `f_70017295c0` | C |
| `0x7001776e78` | re-inits the `+0x8` buffers and sets the `+0x2b8` byte | I |
| `0x7001776f74` | releases the child object and clears its pointer | I |
| `0x7001777254` | zeroes the `0x80`-byte descriptor from `+0x0` to `+0x78` | I |
| `0x7001777278` | zeroes the descriptor tail from `+0x20` to `+0x78` | I |
| `0x7001777298` | copies up to `0x1f` chars, zero-filling the `+0x4f` tail | I |
| `0x70017772ec` | reads a `0x20`-stride table at `+0x790`, stores a float compare | I |
| `0x7001777324` | clamps a float into -1..1 with mul/fma, stores at `+0x20` | I |
| `0x7001777398` | matches names with strcasecmp and negates the float at `+0x20` | I |
| `0x70017778e0` | builds a NULL%d-named node via `f_70013839d0` | C |
| `0x7001777a70` | installs three sub-object vtables taken from `+0x440` | I |
| `0x7001777b10` | deleting destructor: `f_7001777a70` then free | I |
| `0x7001777b34` | adjusting deleting destructor at `-0x60`, then free | I |
| `0x7001777b5c` | adjusting deleting destructor at `-0x2f8`, then free | I |
| `0x7001778160` | builds a NULL%d-named node under the `+0x60` owner | C |
| `0x70017782f4` | deleting destructor: `f_7001777a70` then free | I |
| `0x7001778318` | adjusting deleting destructor at `-0x60`, then free | I |
| `0x7001778340` | adjusting deleting destructor at `-0x2f8`, then free | I |
| `0x7001778a24` | zeroes the arrays at `+0x314`, `+0x5ec`, `+0x8c4`, `+0xb9c` | I |
| `0x7001778a50` | tails `f_7001778a70` with a count from the `+0xa20` table | I |
| `0x7001778a70` | allocates and memsets a `0x2d8`-byte uniform set | I |
| `0x7001778fc0` | gathers `+0xa80`/`+0xa88` and builds resources via `f_70012fbc20` | I |
| `0x70017792e0` | copies a uniform set: `f_7001772544`, memcpy, `f_7001778a70` | I |
| `0x7001779694` | assigns `+0x10` and rebuilds sub-objects via `f_7001778a70` | I |
| `0x7001779824` | locates grass/dirt textures, builds helmetScratchesMask%d via `f_700177a3bc` | C |
| `0x700177a5a4` | clears the `+0x458`/`+0x460`/`+0x468` caches | I |
| `0x700177a5f8` | creates a `0x200`-wide texture and uploads via `f_70012fbc20` | I |
| `0x700177a78c` | creates a 16x16 texture and calls `f_700129ec48` | I |
| `0x700177ac9c` | allocates `0x170` bytes from the graphics pool for `+0xf60` | I |
| `0x700177ae20` | stores a `+0x384` vtable pointer at `+0x98` and sets `+0xa0` | I |
| `0x700177ae40` | builds a draw packet for `x2` and calls `f_70013e91ac` | I |
| `0x700177b140` | assembles five-argument draw data, forwards to `f_700177ae40` | I |
| `0x700177b9f0` | large parser: strncasecmp, strlen, toupper, then `f_700177b140` | I |
| `0x700177c978` | scans `0x14`-stride records matching `x2`/`x3`, tails `f_700177c9e0` | I |
| `0x700177c9e0` | fills a texture with 1.0f via `f_700129ec48` | I |
| `0x700177caf8` | binds the `+0xd30` device and two textures via `f_70005d4564` | I |
| `0x700177d6b8` | GPU state setup on the `+0xd30` device at offset `0x11c0` | I |
| `0x700177db20` | clears the render-node fields `+0x0`..`+0x30`, calls `f_70005d45e4` | I |
| `0x700177dc9c` | decodes a record into `+0x1c` from `+0x60`/`+0x68` | I |
| `0x700177dde0` | copies the `+0x480` handle into `x0` and returns a flag | I |
| `0x700177de08` | constructor: zeroes counters and installs sub-objects from `+0x488` | I |
| `0x700177df60` | destructor clearing the `+0x480` handle, calls `f_700147f09c` | I |
| `0x700177e05c` | deleting destructor: `f_700177df60` then free | I |
| `0x700177e080` | adjusting deleting destructor at `-0x8`, then free | I |
| `0x700177e0a8` | reallocates the `+0x60` buffer with new[] and `f_7001786db0` | I |
| `0x700177e460` | handles command `0x144`, reading `+0x68` and calling `f_700147ed90` | I |
| `0x700177e600` | dispatches on the `+0x70` byte through `f_700177e770` | I |
| `0x700177e860` | update gated on `+0x28`==1, calls `f_700177eca0` and `f_700178253c` | I |
| `0x700177eb04` | virtual `+0xb0` query then allocates via `f_7001a40538` | I |
| `0x700177eba0` | defaults to the `+0x20` object and copies `+0x38` into `+0x88` | I |
| `0x700177eca0` | loads `StandardFemale`/`BodyMeta` via `f_7001781dd0`, clears `+0x58` | C |
| `0x700177eec0` | loads the described part, clears `+0x50`, calls `f_7001780c6c` | I |
| `0x700177f154` | central update: `f_700177f5e0`, `f_700177f6b0`, `f_700178aba0` | I |
| `0x700177f4b0` | sets state 1..3 and `+0x18`, then tails `f_700177f154` | I |
| `0x700177f4e0` | virtual `+0xb0` query then resolves the default object | I |
| `0x700177f5e0` | clears the `0x200`-byte `+0xd4` buffer and copies its name | I |
| `0x700177f6b0` | drives the `+0x38` child tree via `f_7001780040` and `f_70017802c0` | I |
| `0x700177fb70` | allocates a `0xc0` node then tails `f_7001780040` | I |

</details>
<details>
<summary><code>0x7001780000</code> – <code>0x70017bffff</code> · 480 functions</summary>

| Address | Role | Tag |
|---|---|---|
| `0x7001780040` | renders the `+0x38` child through `f_7001781370` and `f_7001781730` | I |
| `0x70017802c0` | walks the `+0x38` child via `f_7001788ba0` and `f_7001788cc0` | I |
| `0x70017805c0` | requires `+0x20` and `+0x38`, then calls `f_70013576dc` | I |
| `0x7001780690` | when the state at `+0x28` is 4, draws with helmet-normal | C |
| `0x7001780afc` | tests `+0x28` and `+0x20` of `x1`, binds via `f_700187923c` | I |
| `0x7001780bb4` | binds the `+0x10` part once, setting bit2 of `+0x9` | I |
| `0x7001780c6c` | maps a 0..7 type through `+0x552` to SPFX Dissolve | C |
| `0x7001780e50` | stores `f_70018c16b0` result at `+0x7c`, rebuilds via `f_7001782c00` | I |
| `0x70017811c0` | rebuilds from the `+0x18` list via `f_70017882e0` and `f_7001782ee0` | I |
| `0x7001781370` | loads the `+0x58` mesh via `f_700135bf0c` and sets a flag | I |
| `0x7001781730` | submits the `+0x58` mesh through `f_7001346e24` and `f_7001356190` | I |
| `0x700178194c` | binds the `+0x10` part and sets the `+0x9` bit2 flag | I |
| `0x7001781a18` | sets `+0x33` then re-dispatches `f_700177f154` | I |
| `0x7001781a90` | rebuilds the array with operator new[] and tails `f_70017242d0` | I |
| `0x70017821d8` | bounds-checked `0x60`-stride element fetch, returns `+0x8` | I |
| `0x7001782208` | bounds-checked `0x60`-stride element fetch, returns `+0xe58` | I |
| `0x7001782248` | returns the `0x60`-stride element pointer, gated on `+0x20` | I |
| `0x7001782290` | walks the `0xf0`-stride array at `+0x70` when `+0x68` set | I |
| `0x700178253c` | applies the `+0x18` transform via `f_70019c7290` and `f_70013ebc04` | I |
| `0x7001782620` | copies the array with new[] and memcpy, freeing the old | I |
| `0x7001782910` | draws one element: `f_7001346e24` then `f_7001349608` | I |
| `0x7001782c00` | rebuilds the `+0x18`-count buffer with new[] and `f_70017882e0` | I |
| `0x7001782ee0` | per-element draw setup: validates the index, calls `f_7001782910` | I |
| `0x7001783560` | formats fields with %.2f via `f_7001784730` and strncmp | C |
| `0x70017848ec` | bounds-checks `x1` against `LD8[x8+0x58]`, indexes `0x60`-stride table, tail `f_7001786210` | I |
| `0x7001786210` | compares `LD32[x2]` with global `+0x3c4`, calls `f_700178650c` and `f_700187910c` | I |
| `0x700178650c` | returns a byte after `f_70018790e8` result compares with 2 | I |
| `0x7001786580` | calls `f_700178ade0` and tests bit 0 of its result | I |
| `0x70017867e4` | memsets a length-prefixed string buffer then measures it with strlen | I |
| `0x7001786870` | clears a string buffer then dispatches a virtual call via `f_70018a38a0` | I |
| `0x7001786db0` | grows a buffer with operator new[] and frees the old one | I |
| `0x7001786ee0` | tree search comparing `LD8[x1+0x19]`, stores the node at `[x2]` | I |
| `0x70017870a8` | recursively frees both children of a tree node then frees it | I |
| `0x70017870f0` | tree search comparing `LD32[x1+0x1c]`, stores the node at `[x2]` | I |
| `0x70017872b8` | recursively destroys tree children then releases the owner at `+0x4a8` | I |
| `0x7001788000` | forwards the pointer at `+0x8` to `f_700178b894` | I |
| `0x7001788008` | forwards the pointer at `+0x8` to `f_700178be14` | I |
| `0x7001788010` | linear-searches the pointer array at `+0x68` for `x1` | I |
| `0x7001788050` | reads descriptor fields at `+0x20`/`+0x24` and calls `f_70017881d0` | I |
| `0x70017881d0` | rebuilds an array with operator new[] and free like `f_7001786db0` | I |
| `0x70017882e0` | linear-searches the pointer array at `+0x58` for `x1` | I |
| `0x70017883b0` | linear-searches the pointer array at `+0x78` for `x1` | I |
| `0x70017883f0` | copies a descriptor array into a new operator new[] buffer | I |
| `0x7001788b6c` | bounds-checks `LD8[x0+0x8]` against 13 then indexes jump table `+0x7a0` | I |
| `0x7001788ba0` | reads the `+0x8` and `+0x9` flags of the first element at `+0x18` | I |
| `0x7001788c10` | scans elements at `+0x18` testing the byte at `+0x8` | I |
| `0x7001788c60` | tests the first element byte `+0x8` against 5 and an upper bound | I |
| `0x7001788cc0` | tests the first element byte `+0x8` against 8 | I |
| `0x7001788d20` | tests the first element byte `+0x8` against 10 | I |
| `0x7001788d80` | scans elements for the one whose byte at `+0x9` is set | I |
| `0x7001788dc0` | linear-searches the pointer array at `+0x18` for `x1` | I |
| `0x7001788e00` | copies a 16-bit-counted descriptor table into a new buffer | I |
| `0x70017895d0` | indexes the `+0x78` array by `LD32[x0+8]`, stores at result `+0x18` | I |
| `0x70017897dc` | returns `LD32[x0+0x28]+0x77`, or -1 when zero | I |
| `0x70017897f0` | maps bits 11-17 of `LD32[x0+0x24]` to an enum 1-8 | I |
| `0x7001789864` | returns 2-5 from bits 21-23 of `LD32[x0+0x24]` | I |
| `0x7001789894` | destroys members at `+0x8`/`+0x10`/`+0x18` and zeroes `+0x70` | I |
| `0x70017898f0` | copies a record and rebuilds three member containers | I |
| `0x700178a1f0` | frees the pointer at `+0x8` and clears the 16-byte header | I |
| `0x700178a230` | rebuilds the `LD8[x1+0x70]`-guarded array with operator new[] and free | I |
| `0x700178a568` | zero-initialises fields `+0x10`..`+0x60` and the global at `+0x988` | I |
| `0x700178a5a4` | releases the pointer at `+0x8` and clears the global at `+0x980` | I |
| `0x700178a5fc` | constructs a guarded allocator singleton | C |
| `0x700178aba0` | rebuilds the object from its `+0x60` record and resets members | I |
| `0x700178ad6c` | compares `x1` with `+0x28`/`+0x38` then tail-dispatches vtable`+0x20` | I |
| `0x700178ade0` | returns the count from the `+0x60` record, zero when absent | I |
| `0x700178ae70` | walks the `LD32[x0+0x20]`-count array of bytes at `+0x18` | I |
| `0x700178aeb4` | destructor: vtable from `+0x990`, frees `+0x20`, clears `+0x18` | I |
| `0x700178af00` | deleting destructor: frees `+0x20` then the object | I |
| `0x700178af48` | destructor: vtable from `+0x998`, frees `+0x18`, clears `+0x10` | I |
| `0x700178af94` | destructor variant: frees `+0x18` then calls `f_7001878d84` | I |
| `0x700178b000` | deleting destructor: `f_7001878d84` then frees the object | I |
| `0x700178b054` | destructor: vtable from `+0x9a8`, frees `+0x28`, clears `+0x20` | I |
| `0x700178b0a0` | deleting destructor variant with two `f_7001878d84` calls | I |
| `0x700178b130` | destructor: vtable from `+0x9b0` then destroys two members | I |
| `0x700178b1a8` | deleting destructor: destroys a member then frees the object | I |
| `0x700178b25c` | deleting destructor: vtable from `+0x9c0` then `f_7001878d84` | I |
| `0x700178b320` | deleting destructor with two member destroys then free | I |
| `0x700178b368` | inserts a `std::string` key into a tree | C |
| `0x700178b490` | searches or inserts a tree node by memcmp of the key | I |
| `0x700178b894` | recursively frees both children of a tree node then frees it | I |
| `0x700178b8e4` | inserts a key into the second string tree | C |
| `0x700178ba10` | searches the second tree by memcmp of the key | I |
| `0x700178be14` | recursively frees tree nodes then checks the payload flag | I |
| `0x700178d8a0` | initialises a presentation buffer and stores -1 at `+0x2cc` | I |
| `0x700178dea8` | destructor: restores two vtables from `+0xa08`, calls `f_70017955d0` | I |
| `0x700178df0c` | deleting destructor: `f_700178dea8` then frees the object | I |
| `0x700178df30` | deleting destructor for the `-0x8` base subobject | I |
| `0x700178df58` | frees the buffer at `+0x318` then tail-dispatches vtable`+0x488` | I |
| `0x700178dfc0` | allocates two 8-byte objects and initialises them | I |
| `0x700178e388` | dispatches vtable`+0x1e0` and `+0x580` then rebuilds via `f_700178f3d0` | I |
| `0x700178e8a4` | resets state fields `+0x20`/`+0x2c`/`+0x2c0` for the `+0x2c4` block | I |
| `0x700178e92c` | reads state at `+0x2c0`/`+0x2f4` and dispatches on the `+0x78` object | I |
| `0x700178f070` | returns a float offset from `LD32[x0+0xfc]` plus -0.5 | I |
| `0x700178f1e0` | loops over the `0x62` entries at `+0x21c` calling `f_700178f9b0` | I |
| `0x700178f3d0` | resets slot flags at `+0x4d`/`+0x50`/`+0x70` and refills via `f_7001792a60` | I |
| `0x700178f640` | calls `f_7001781a18` on the `+0xc0` object then `f_700178e388` | I |
| `0x700178f6d0` | resets `+0x20` and rebuilds the `0x210`-stride table | I |
| `0x700178fb30` | checks the `UNSKIPPABLE` flag and returns a 0-5 skip state | C |
| `0x700178ff00` | copies byte `+0x2` of each `+0x18` record into `+0x34` | I |
| `0x7001790a60` | compares `+0xf8`+1 with the `+0x18` record count and fills a struct | I |
| `0x7001790c68` | branches on record type 0xc then dispatches vtable`+0x548` | I |
| `0x7001791b94` | logs hang in kick and dispatches `+0x58` on the `+0x78` object | C |
| `0x7001791df0` | memsets a work buffer and processes the `+0x80` object | I |
| `0x7001792320` | advances the `+0xf8` counter when the `+0xf0` record exists | I |
| `0x7001792998` | matches `LD32[+0x108+4]` and sets `+0xfc`/`+0xf4` to 7 | I |
| `0x7001792a44` | forwards field `+0x110` of the `x1`-th `0x18`-stride slot | I |
| `0x7001792a60` | expands the `x1`-th `0x18`-stride slot at `+0x180` via `f_7001792c00` | I |
| `0x7001792c00` | grows the `+0x310` capacity, threshold `0x40`, with operator new[]/free | I |
| `0x7001792d84` | checks the `+0x180` and `+0x198` slots state against 3 | I |
| `0x7001792e00` | walks the `+0x18` record list then sets `+0x6d` and `+0x30c` | I |
| `0x7001793208` | initialises the timing fields at `+0x380`/`+0x388`/`+0x390` | I |
| `0x7001793220` | updates the timed value at `+0x390` via `f_700058a9e0` | I |
| `0x7001793458` | reports whether the `+0xc0` object has a nonzero `+0x28` | I |
| `0x700179357c` | ORs the flag bytes of the `+0x320` and `+0x328` sub-objects | I |
| `0x7001793608` | zeroes `+0x18`/`+0x48` and memsets the block at `+0x5d000` | I |
| `0x70017936c0` | destructor: frees `+0x50`, vtable from `+0xa10`, calls `f_7001794b28` | I |
| `0x70017937e0` | deleting destructor: `f_70017936c0` then frees the object | I |
| `0x7001793804` | stores `x1` at `+0x68` and `+0x1f4a0`, zeroes `+0x18`, stores `x2` | I |
| `0x7001793830` | allocates a `0x20`-byte header and builds the presentation list | I |
| `0x7001793b00` | allocates a `0x30`-byte node and fills a memset buffer | I |
| `0x7001793d70` | releases the `+0x10` resource when `+0x2c` equals 1, then memset | I |
| `0x7001793dc8` | zeroes two out-params and reports whether the `+0x28` list is empty | I |
| `0x7001793eb0` | starts streaming a requested present, warns when the file is missing | C |
| `0x7001794268` | sets the `+0x3e8c8` streaming flag then forwards to `f_7001793eb0` | I |
| `0x7001794660` | copies the byte at `+0x3e8d0` into the following 32-bit field | I |
| `0x700179467c` | rebuilds the present queue when `+0x84` is 1, copying the next item | I |
| `0x70017948bc` | returns whether `+0x84` and `+0x3e8c8` both equal 1 | I |
| `0x7001794900` | returns whether `+0x84` and `+0x3e8c8` both equal 2 | I |
| `0x7001794944` | returns whether `+0x84` and `+0x3e8c8` both equal 4 | I |
| `0x7001794988` | memsets `0x1f421` bytes at `+0x10` and installs the `+0xa18` vtable | I |
| `0x7001794b28` | frees the `+0x0` and `+0x20` buffers when `+0x10` is clear | I |
| `0x7001794b94` | initialises: vtable `+0x8f8`, clears `+0xc`/`+0x150`, sets `+0x8` to 1 | I |
| `0x7001794bb8` | destructor: frees the `+0x150` table and clears `+0x8`/`+0xc` | I |
| `0x7001794c18` | deleting destructor: `f_7001794bb8` then frees the object | I |
| `0x7001794c40` | allocates and fills a hash table under `__cxa_guard_acquire` | I |
| `0x7001795040` | looks up slot `x1` modulo the size in the `+0x10` table | I |
| `0x7001795298` | clears field `+0xc` of the `0x14`-stride slot `x1` | I |
| `0x70017952b8` | frees the `+0x20` and `+0x10` buffers of the `+0x0` entry | I |
| `0x7001795300` | returns zero | I |
| `0x7001795308` | returns whether `LD32[[x0]+0x18`] is nonzero | I |
| `0x7001795330` | looks up slot `x1` modulo the table size then frees | I |
| `0x7001795390` | encodes the type byte at `+0x0` using the `+0x834` length table | I |
| `0x70017954fc` | initialises a 6-byte header: `ST16[+0]`=6, `ST8[+2]`=1 | I |
| `0x7001795514` | sets the type byte at `+0x0` and allocates the payload array | I |
| `0x700179558c` | initialises a `0x2c`-byte descriptor: header 0xc, size `0x45` | I |
| `0x70017955d0` | clears the `LD8[+0x8]`-count array at `+0x0` and the header | I |
| `0x7001795650` | walks the `LD8[+0x8]`-count list at `+0x10` | I |
| `0x7001795710` | rebuilds the list at `+0x10` through `f_7001795930` | I |
| `0x7001795930` | merges two `LD8[+0x8]`-count lists via `f_7001795b20` | I |
| `0x7001795b20` | rebuilds a length-prefixed byte buffer when +0 differs from +1 | I |
| `0x7001795d40` | comparator on `LD32[+0x8]` returning -1, 0 or 1 | I |
| `0x7001795d60` | bounds-checks the length at `+0x0` against `0x186a0` then encodes it | I |
| `0x7001795e3c` | frees the `+0x8` and `+0x20` buffers | I |
| `0x7001795e80` | builds a 0xc-stride array at `+0x28` and encodes it | I |
| `0x7001795fb4` | sorts the 0xc-stride array with qsort then encodes it | C |
| `0x700179602c` | builds a sorted table of `0x30`-byte entries under a guard | C |
| `0x7001796348` | reference-counted release: decrements `LD32[+0x0]` and frees at zero | I |
| `0x70017963a0` | constructs a `0x1a8`-byte object with empty lists at `+0x128`/`+0x140` | I |
| `0x7001796470` | destroys the list at `+0x128`, freeing its blocks | I |
| `0x70017965ac` | returns zero | I |
| `0x70017965b4` | calls `f_7001796760` when `LD32[+0x4]` with bit 0 cleared is 2 | I |
| `0x7001796760` | starts a read: logs hang in kick then calls `f_70012ba7c8` | C |
| `0x7001796ae4` | returns zero | I |
| `0x7001796aec` | range-checks `x0` against `0xcebb` and returns a boolean | I |
| `0x7001796b78` | returns whether `LD32[+0x4]` is 1, with a scaled timer tail call | I |
| `0x7001796cd0` | frees the `+0x18` buffer when the `+0x14` count is set | I |
| `0x7001796d24` | initialises: vtable `+0xa48`, capacity `0x20`, empty list at `+0x38` | I |
| `0x7001796d6c` | destructor: frees the `+0x30` buffer and clears `+0x28` | I |
| `0x7001796db4` | deleting destructor: `f_7001796d6c` then frees the object | I |
| `0x7001796de0` | appends to the list at `+0x38`, growing it via `f_7001879324` | I |
| `0x70017972e8` | maps a state id in `x1` to a value stored at `[x2]` | I |
| `0x7001797578` | counts nonzero 32-bit fields at `+0x18` upward and sets a flag | I |
| `0x70017976cc` | binary-searches the table at `+0x18` with bsearch | C |
| `0x7001797748` | comparator on the 32-bit value behind each pointer | I |
| `0x700179776c` | stores `LD32[+0x98]`+`x1` at `+0xa0` | I |
| `0x700179777c` | clears `+0xd8`/`+0xe0`/`+0xf0` then tail-dispatches vtable`+0x28` | I |
| `0x7001797830` | destructor: sets three vtables from `+0xa58` and destroys member lists | I |
| `0x7001797914` | deleting destructor: `f_7001797830` then frees the object | I |
| `0x7001797938` | deleting destructor for the `-0x8` base subobject | I |
| `0x7001797960` | deleting destructor for the `-0x10` base subobject | I |
| `0x7001797988` | allocates a `0x1a8`-byte object and constructs it via `f_70017963a0` | I |
| `0x7001797a1c` | calls vtable`+0x30` then clears `+0x38`..`+0x49` and sets `+0xf8` | I |
| `0x7001797a68` | initialises `+0x48`..`+0xe8` and copies 12 bytes from `+0xa48` | I |
| `0x7001797a98` | stores two handles and computes a float scale into `+0x58` | I |
| `0x7001797ae0` | drives the `+0xd8` state machine via `f_70019faf0c` and `f_70017965b4` | I |
| `0x7001797bc0` | queries `f_700179d570` on the `+0x20` object and compares with 2 | I |
| `0x7001797c14` | tail-calls `f_700179d570` on the `+0x20` object | I |
| `0x7001797c24` | returns true when `f_700179d570` of the `+0x20` object is 2 | I |
| `0x7001797c48` | returns `LD32[[x0+0x20]+0x20`], or zero | I |
| `0x7001797c60` | tail-calls `f_700179d550` on the `+0x20` object | I |
| `0x7001797c68` | returns LD32 of the `x1`-th `0x60`-stride entry in [[`+0x20`]`+0x28`] | I |
| `0x7001797c8c` | gets the first record via `f_700179d550` and copies its `LD32[+0x0]` | I |
| `0x7001797cec` | copies `LD32[+0x0]` of the first record into `+0x60` | I |
| `0x7001797dc0` | iterates the `+0x20` object records and dispatches vtable`+0x178` | I |
| `0x7001797f8c` | forwards to `f_700179d538` on the `+0x20` object | I |
| `0x7001797ff4` | memsets the scratch area then runs `f_70017980b0` and `f_700134` helpers | I |
| `0x70017980b0` | fills an out struct, type 3 at `+0x28`, from the `+0x20` object | I |
| `0x700179821c` | virtual wrapper: memsets then runs `f_70017980b0` for the `-0x10` subobject | I |
| `0x70017983f0` | sets up the Model and mascot allocator pools | C |
| `0x7001798dbc` | tests bit 6 of [`[x0+0x20]+0xe3`] and inverts a virtual result | I |
| `0x7001798dfc` | forwards to `f_700179d540` on the `+0x20` object | I |
| `0x70017992e0` | copies the vector at `+0x0` into a new operator new[] buffer | I |
| `0x70017995c0` | loads the ar_comparisonscene resource and sizes the `+0x20` record list | C |
| `0x70017999e0` | iterates the record count at [[`+0x20`]`+0x20`] calling `f_700179e000` | I |
| `0x7001799b70` | resolves a record via `f_700179d550`/`f_700179d548` and queries `f_700179e000` | I |
| `0x7001799c30` | runs the scene pass: `f_70017995c0`, `f_70017983f0`, `f_700179a070` per item | I |
| `0x700179a070` | calls vtable`+0x138` then `f_700179acf0` over the record list | I |
| `0x700179a17c` | returns zero | I |
| `0x700179a188` | guards on the flag at `+0x7dc` then works on the `+0x20` object | I |
| `0x700179a280` | dispatches vtable`+0x108` then builds render data via `f_7001356190` | I |
| `0x700179ab08` | queries `f_700179d594` and `f_700179d5a0` when `x4` is set | I |
| `0x700179ac80` | clears `+0x4c`/`+0x54`, re-resolves the `+0x20` object via `f_70019c7290` | I |
| `0x700179acf0` | resolves the record then submits data via `f_7001355e6c`/`f_70013553f0` | I |
| `0x700179aea0` | emits render state through `f_7001349448` and `f_700134a054` | I |
| `0x700179b440` | builds matrix and vertex data with the `f_700134`/`f_700138` helpers | I |
| `0x700179b99c` | submits a `0x2c0`-byte block via `f_7001356190` and `f_700134a0c0` | I |
| `0x700179bd30` | updates the renderable when state `+0x60` is 5 and `+0x48` is set | I |
| `0x700179bf4c` | adds a float offset and updates the transform via `f_70013576dc` | I |
| `0x700179c200` | copies a float from `+0xcd0` into the transform near `+0x64` | I |
| `0x700179c2d4` | tail-calls `f_700179d57c` on the `+0x20` object | I |
| `0x700179c2e4` | tail-calls `f_700179d588` on the `+0x20` object | I |
| `0x700179c2f4` | tail-calls `f_7001878ee8` with a field reached through `+0x20` | I |
| `0x700179c340` | reads bits 0 and 1 of the `+0x20` object `+0xe1` flags | I |
| `0x700179c378` | bit accessor: returns bit 6 of child byte `+0xe1` | I |
| `0x700179c394` | bit accessor: returns bit 7 of child byte `+0xe1` | I |
| `0x700179c3b0` | bit accessor: returns bit 1 of child byte `+0xe2` | I |
| `0x700179c3cc` | bit accessor: returns bit 2 of child byte `+0xe2` | I |
| `0x700179c3e8` | returns child `+0xf0` or `+0xec` depending on flag `x1` | I |
| `0x700179c410` | walks the list at `+0x20` calling `f_700179d550` per node | I |
| `0x700179c4b4` | increments the counter at `+0x104` after `f_70018c1360` | I |
| `0x700179c520` | when field `+0x60` equals 5, runs `f_700179d550` and helpers | I |
| `0x700179c620` | on state 5 clears byte `+0x48` and calls `f_7001350f44` | I |
| `0x700179c6f0` | vtable slot 19: when flag `+0x49` set, calls `f_700135d118` | I |
| `0x700179cd6c` | reads manager field `+0xd90`, then inits thread-local `GraphicsContext` | I |
| `0x700179ce20` | vtable slot 71: builds the helmet-normal asset when `+0xd8` set | C |
| `0x700179d2e0` | regrows the buffer: frees, operator new[], refills via `f_700147f0e0` | I |
| `0x700179d400` | resizes arrays and reinitialises sub-objects with `f_700179dce0` | I |
| `0x700179d5ac` | returns `+0xe4` when bit 5 of `+0xe1` is set, else -1 | I |
| `0x700179d5c0` | returns this+8, the first member sub-object | I |
| `0x700179d5d0` | classifies a type id against `0xf5`, `0x131` and `0x13b` | I |
| `0x700179d610` | tests count `+0x20` against entry `+0x28` whose first word is `0x130` | I |
| `0x700179d668` | tests bit `x1` of the 32-bit mask at `+0x90` | I |
| `0x700179d690` | returns 1 when the mask words from `+0x90` upward are all ones | I |
| `0x700179d6dc` | tests bit `x1` of the 32-bit mask at `+0xb4` | I |
| `0x700179d704` | returns 1 when masks at `+0xb4` through `+0xd0` are all ones | I |
| `0x700179d740` | memsets `0x200` bytes then rebuilds the table via `f_7001796ae4` | I |
| `0x700179dbf0` | range test on type id `x0-0x36` against `0x3f` and a mask | I |
| `0x700179dc30` | computes a size from `+0xe8`, clamped to `0x200` or `0x27f` | I |
| `0x700179dce0` | destroys sub-objects at `+0x10` and `+0x18`, zeroes `+0x0` | I |
| `0x700179dd64` | sets the low byte of the field at `+0x3c` | I |
| `0x700179dd78` | sets the second byte of the field at `+0x3c` | I |
| `0x700179dd8c` | sets the third byte of the field at `+0x3c` | I |
| `0x700179dda0` | sets the low byte of the field at `+0x40` | I |
| `0x700179ddb4` | sets the second byte of the field at `+0x40` | I |
| `0x700179ddc8` | sets the third byte of the field at `+0x40` | I |
| `0x700179ddf0` | classifies type id by ranges around `0x32` and `0x3f2` | I |
| `0x700179def0` | tests `x0` equals `0x38` or the range `0x5b`..`0x5f` | I |
| `0x700179df10` | tests `x0` equals `0x44` or `0x130` | I |
| `0x700179df30` | tests `x0` in `0x5f`..`0x64` or `0xf5`..`0xf7` | I |
| `0x700179df50` | tests `x0` equals `0x39` | I |
| `0x700179df60` | tests `x0` in `0x131`..`0x139` or `0x13b`..`0x146` | I |
| `0x700179df80` | tests `x0` in the range `0x75`..`0x79` | I |
| `0x700179df90` | tests `x0` in the range `0x32`..`0x36` | I |
| `0x700179dfa0` | tests `x0` equals `0xdd`, `0x11`..`0x13` or 0x6..0xe | I |
| `0x700179dfd0` | tests `x0` in `0x147`..`0x14b` or `0xb0`..`0xd8` | I |
| `0x700179dff0` | tests `x0` in the range `0x79`..`0x8d` | I |
| `0x700179e000` | classifies ids `0x13`, 0xe and the range `0x113`..`0x14c` | I |
| `0x700179e050` | jump-table dispatch on `x0` while `x0` is at most `0x13a` | I |
| `0x700179e090` | reserves memory by advancing the cursors at `+0x8` and `+0x100` | I |
| `0x700179e2a0` | decrements the refcount at `+0x0` and frees the `+0x8` object | I |
| `0x700179e2ec` | clears `+0xa8` and zeroes the block at `+0x10` through `+0x5f` | I |
| `0x700179e340` | destructor: stores the vtable, releases the buffer at `+0x50` | I |
| `0x700179e4b4` | deleting destructor: runs `f_700179e340` then frees | I |
| `0x700179e4d8` | factory: allocates `0x110` bytes, constructs via `f_700179777c` | I |
| `0x700179e504` | factory: allocates `0x30` bytes, constructs via `f_700179fc04` | I |
| `0x700179e530` | vtable slot 2: copies the string at `+0x30` into a new buffer | I |
| `0x700179ec20` | returns element `x1` of the `0x18`-stride array at `+0xa0` | I |
| `0x700179ec40` | vtable slot 29: allocates an array from the count at `x1` | I |
| `0x700179f2ac` | slot 39: calls virtual `+0xe0` and `+0x140`, forwards to `+0x78` | I |
| `0x700179f900` | slot 7: dispatches on flag `x2` via `f_700181c83c` and `f_700184afa0` | I |
| `0x700179fab0` | tests whether the object at `+0x78` has field `+0x60` equal 1 | I |
| `0x700179fb9c` | forwards the child at `+0x18` to `f_7001798dfc` | I |
| `0x700179fc04` | constructor: installs the vtable pointer, clears `+0x10` through `+0x2f` | I |
| `0x700179fc20` | destructor: stores the vtable, releases the object at `+0x28` | I |
| `0x700179fcec` | deleting destructor: runs `f_700179fc20` then frees | I |
| `0x700179fd10` | factory: allocates `0x110` bytes, constructs via `f_700179777c` | I |
| `0x700179fd3c` | slot 2: resizes the array at `+0x10` with free and new[] | I |
| `0x700179fe10` | slot 4: reallocates the `+0x10` buffer and copies from `x1` | I |
| `0x70017a0090` | slot 5: rebuilds the buffer when size `+0x18` differs from `0x20` | I |
| `0x70017a06fc` | constructor: runs `f_700179777c`, zeroes `+0x110`, stores the vtable | I |
| `0x70017a0760` | deleting destructor: runs `f_70017a0744` then frees | I |
| `0x70017a0784` | deleting destructor for the this-8 sub-object | I |
| `0x70017a07ac` | deleting destructor for the this`-0x10` sub-object | I |
| `0x70017a07d4` | deleting destructor for the this`-0x108` sub-object | I |
| `0x70017a0a60` | clears `0x220` bytes at `+0x28` then tails `f_70017a0e30` | I |
| `0x70017a0ad4` | lazily allocates and caches an object at owner`+0x750` | I |
| `0x70017a0b1c` | frees the cached object at `+0x750` and clears the pointer | I |
| `0x70017a0b4c` | constructor initialises `+0x0` through `+0x24` then tails `f_70017a0f94` | I |
| `0x70017a0b94` | clamps `x1` to 3, `x2` to 2; stores `+0x4` and `+0x10` | I |
| `0x70017a0bf0` | jump-table switch on the value at `+0x0` minus 2 | I |
| `0x70017a0c80` | returns whether state `+0x0` is 3 or 2 with flag `x1` | I |
| `0x70017a0cf4` | tests bytes `+0x21`, `+0x22` and `+0x23` for nonzero | I |
| `0x70017a0d38` | true when `+0x1d` is zero and `+0x4` is zero | I |
| `0x70017a0da0` | tests field `+0x14` equals `0x12` or 5 | I |
| `0x70017a0db4` | sets `+0x14` to `0x12` and rebuilds via `f_70017a0f9c` | I |
| `0x70017a0df0` | sets `+0x14` to 5 and rebuilds via `f_70017a0f9c` | I |
| `0x70017a0e30` | initialises a `0x78`-entry table with 1.0 and 0.5 defaults | I |
| `0x70017a0ed4` | clears per-slot counters at stride `0x18` from `+0xc` to `+0x214` | I |
| `0x70017a0f9c` | increments the `0x18`-stride slot counter for index `x1` up to `0x15` | I |
| `0x70017a1000` | handles indices 1..4 via `f_70018c1870` and `f_7001824b74` | I |
| `0x70017a1164` | handles indices 6..10 via `f_70018c1870` and `f_7001824b74` | I |
| `0x70017a12b4` | handles indices 11..17 and returns a bool result | I |
| `0x70017a1428` | handles only index `0x12` through `f_70018c1870` | I |
| `0x70017a1558` | tests bit `x1` in the `0x380001` mask for `x1` up to `0x15` | I |
| `0x70017a15fc` | clears the slot counter for `x1` and stores `x1` at `+0x218` | I |
| `0x70017a17d0` | forwards through the callback at `+0xa8`, else `+0x100` | I |
| `0x70017a18f4` | forwards to `f_700183de98` when callback `+0x140` is set | I |
| `0x70017a2420` | switch on `x0`-5 up to `0x23`; one case adds a byte | I |
| `0x70017a27d4` | calls `f_70017a46cc` with the index at `+0xbcc8`, then `f_700186c4d0` | I |
| `0x70017a28b8` | dispatches a play event through `f_700183aad4` and `f_700183e8e0` | I |
| `0x70017a2d30` | large constructor: sets the header, memsets tables, calls `f_7001838f3c` | I |
| `0x70017a40d4` | resets fields at `+0xa338` and `+0xbd0f`, memsets the `+0xa170` block | I |
| `0x70017a410c` | stores `x1` at `+0xa338`, initialises it, tails `f_70017a0b80` | I |
| `0x70017a4140` | queues a record: reads id `+0x6`, calls `f_700181a7e8` then `f_70017a42d0` | I |
| `0x70017a42d0` | copies `0x5108`-byte records out of the `+0xda0` table with memcpy | I |
| `0x70017a4590` | when the counter at `+0xbcc8` is at most 1, runs four updates | I |
| `0x70017a46cc` | looks up a `0x20`-stride entry for `x1` and zeroes the `x2` out-param | I |
| `0x70017a49b4` | tests whether the 16-bit masks at `+0xe` and `+0x14` are all ones | I |
| `0x70017a4f64` | returns the 16-bit field at `+0x8` for index `x1` up to 2 | I |
| `0x70017a4f88` | reads attribute `0x2d` via `f_70018688e4` and compares it with 2 | I |
| `0x70017a5010` | tails `f_7001844100` when the handler at `+0x0` is set | I |
| `0x70017a5058` | advances a runner to base `x1` using a `0x48`-stride table | I |
| `0x70017a51d0` | runs the play resolution loop, ending in `f_70017a5058` | I |
| `0x70017a60fc` | validates two 16-bit ids against `0xff` then runs six updates | I |
| `0x70017a62a8` | when counter `+0x6c` is set, emits breaks for via `f_70017a6314` | C |
| `0x70017a6494` | returns the `+0x78` float indexed by type id `x0` (max `0x13`) | I |
| `0x70017a64b8` | returns the `+0x28` float indexed by type id `x0` (max `0x13`) | I |
| `0x70017a64e0` | large play handler calling `f_700183b3c0` and `f_700185a080` | I |
| `0x70017a6b30` | handles state `+0x14` at most 2 and calls `f_7001853e40` | I |
| `0x70017a6e08` | checks flags at `+0xbd01` and `+0xbd11`, calls `f_70017a0d50` | I |
| `0x70017a6ec4` | compares `+0xbcc8+0x30` with a `f_7001824b74` draw, then memcpy | I |
| `0x70017a7018` | copies `0xd82` bytes and stores the `+0x10` counter at `+0x72` | I |
| `0x70017a70c4` | resolves out state by calling `f_700181a81c` on object`+0x998` | I |
| `0x70017a727c` | builds a commentary line via `f_70017a7414` when `+0x14` is at least 3 | C |
| `0x70017a77b8` | adds to the byte counter at `+0xbcfe`+6 and calls `f_7001830338` | I |
| `0x70017a79b8` | virtual test at `+0x758`, then emits replaces via `f_70017a7a98` | C |
| `0x70017a8178` | announces a pitcher change with `f_70017a8268` using id `+0x34` | C |
| `0x70017a86a4` | pitcher swap: virtual `+0x30` on the `+0xc48` object, emits replaces | C |
| `0x70017a88c8` | calls virtual `+0x18` on `+0xc48`, then announces via `f_70017a7a98` | C |
| `0x70017a8b24` | substitution dispatcher at `+0xbd0e` choosing the pitcher-change helpers | C |
| `0x70017a8e3c` | rolls two draws via `f_7001824b74` then runs `f_70017a8f74` | I |
| `0x70017a8f74` | logs advances to via `f_70017a4700` and moves the runner | C |
| `0x70017a968c` | ends the game: plays audio via `f_70017ae684`, clears flags | C |
| `0x70017a9718` | when state `+0x10c` is 4, calls `f_70017bcfc8` then `f_70017a727c` | I |
| `0x70017a9810` | zeroes the queue flag at `+0xbd09+0xb` and drains via `f_70017a9f70` | I |
| `0x70017a9910` | pre-play step: zeroes a flag then calls `f_70017a9da8` and `f_70017a1854` | I |
| `0x70017a9f70` | advances the at-bat through `f_70017b7b10`, sets flag `+0xbcb8+0x51` | I |
| `0x70017aa1ac` | clears `+0x1a24` and emits bbb via `f_70017b3614` | C |
| `0x70017aa2ec` | indexes a 16-bit table by field `+0xbcc4` and tails `f_70017a17b8` | I |
| `0x70017aa40c` | dispatches on state `+0x10c` through `f_70017bcfc8` and `f_70017b9c60` | I |
| `0x70017aa6f0` | iterates `0x5108`-stride records from `+0xda0` and clears them | I |
| `0x70017aa790` | big play handler at `+0xbd17` using `f_70018c1360` and `f_70018c16b0` | I |
| `0x70017acfc0` | main per-pitch update around `+0xa338`, calls `f_70017a4f88` | I |
| `0x70017aec88` | compares the six 16-bit counters at `+0x8` through `+0x6c`, returns bool | I |
| `0x70017aee5c` | copies a play record when flag `+0xbd11` is set, via memcpy | I |
| `0x70017aef70` | substitutes a player: memcpy plus `f_7001823610` and `f_7001823914` | I |
| `0x70017af3a8` | chooses `f_70017a9718` or `f_70017a42d0` by flag and state 6 | I |
| `0x70017af3d0` | clears `+0xbcdc`, optionally calls `f_70017a9718`, tails `f_70018547b0` | I |
| `0x70017af3f0` | rolls a random, compares with 0.5, stores the result at `+0x1c` | I |
| `0x70017af590` | runs a plate-appearance step over `+0xbcc4` and `+0xa170` | I |
| `0x70017afb70` | common event dispatcher: returns 0 when `x3` is null | I |
| `0x70017b008c` | scores a run: random roll then `f_700183bb94` with base `+0xbcfe` | I |
| `0x70017b01b8` | simulates a plate appearance: `f_700181c7f8` on `+0x998` then `f_70017a28b8` | I |
| `0x70017b09ec` | counts the two 16-bit fields `+0x8` and `+0xe` against 4 | I |
| `0x70017b0c18` | probability check against 0.8, then `f_700183bb94`, clears `+0x24` | I |
| `0x70017b0d4c` | rolls a random and branches on `+0x1c` being at most 5 | I |
| `0x70017b1534` | home-run handler: negates a float and emits hits a home run | C |
| `0x70017b2540` | pitch-result switch: at `+0x1a00` state 0xb emits Swinging Strike | C |
| `0x70017b290c` | handles code `0x4f` and sets the flag at `+0xbcfe+0x3c` | I |
| `0x70017b2fb4` | resolves a fielded play through `f_700181c83c` and `f_700184aca0` | I |
| `0x70017b3284` | checks runner flags and calls `f_70017b65b4` on second base | C |
| `0x70017b3314` | steal handler around `+0xbcc4` calling `f_700183eafc` and `f_7001824b74` | I |
| `0x70017b3e00` | pitch outcome handler: announces a pickoff via `f_70017a49d0` | C |
| `0x70017b4ca4` | batted-ball handler using the 0.167 constant and `f_700181c83c` | I |
| `0x70017b5158` | base-hit handler: rolls a random, sets flags `+0x39` and `+0x3b` | I |
| `0x70017b55f8` | returns the byte flag at `+0xbd15` | I |
| `0x70017b5610` | play state step: clears `+0xc` then calls `f_700184e4bc` and `f_700183acb4` | I |
| `0x70017b5bec` | pitcher change: builds a record, calls `f_7001823704` and `f_7001823724` | I |
| `0x70017b6134` | starts an at-bat: reads `+0xbcbc+0x8` and calls `f_700184abb4` | I |
| `0x70017b639c` | validates record `x1`: the id at `+0x98` must equal `0xd06` | I |
| `0x70017b641c` | looks up the `0x48`-stride slot at `+0x78` for index `x1` | I |
| `0x70017b68e0` | resets `+0xbcec` and drains `f_70017a9f70` until it returns false | I |
| `0x70017b6920` | resets `+0xbcf8`, loops `f_70017a9f70`, tails `f_70017b6984` | I |
| `0x70017b6984` | when flag `+0xbcc8+0x3c` is set, calls the pitcher-change path | C |
| `0x70017b6a44` | replaces the pitcher record at `+0xa338` via `f_70017b5bec` | I |
| `0x70017b6df0` | resets timers with `f_70018547b0` then `f_70017a9f70` for 0xa | I |
| `0x70017b6f20` | installs a new pitcher at `+0xa338` and schedules the change | I |
| `0x70017b74a0` | updates the pitcher in the `+0xa338` slot and checks for a change | I |
| `0x70017b7a48` | reads attribute `0x2c` via `f_70018688e4` and applies it to `+0x698` | I |
| `0x70017b7b10` | large at-bat resolution driving `f_70017afb70` over state `+0xbcf4` | I |
| `0x70017b86f0` | resolves a play event read from the object at `+0xe00` | I |
| `0x70017b8e60` | rolls a random then calls `f_70017bcb00` with a stack buffer | I |
| `0x70017b8f40` | play text dispatcher that can emit intentionally walks | C |
| `0x70017b94b0` | clears the play state at `+0xbd09` and plays audio | C |
| `0x70017b9528` | resets the pending-play flags at `+0xbd09` and runs `f_700185d9d0` | I |
| `0x70017b95b8` | calls `f_70017afb70` with two stack out-params and returns them | I |
| `0x70017b967c` | calls `f_70017afb70` with an out-param, base `+0xbcc4` | I |
| `0x70017b978c` | sets flag `+0xbd0f`, runs the sim step, tails `f_700186aa90` | I |
| `0x70017b97ec` | handles record `x1` for `x2` at most 2, flag `+0x36` clear | I |
| `0x70017b9880` | when `f_7001834930` is true, updates the mask at `+0xbcfc` | I |
| `0x70017b9a8c` | installs the pitcher record from `+0x690` into `+0xa338` and resets | I |
| `0x70017b9bc4` | maps the request to 3 when `+0x34` equals 3, tails `f_70017a0bd8` | I |
| `0x70017b9bf8` | chooses 4 or 7 from bytes `+0x1d` and `+0x1e`, tails `f_70017a0be0` | I |
| `0x70017b9c30` | calls `f_70017aa40c` then `f_70017aef70` with index 0 | I |
| `0x70017b9c60` | resolves an out: calls `f_7001853e40`, `f_7001854a70` and `f_70017a28b8` | I |
| `0x70017b9e80` | handles a runner event at `+0xbcf4` and calls `f_70017ba100` | I |
| `0x70017ba100` | runs an event through `f_70017afb70` then `f_70017ba7f4` and `f_70017ba82c` | I |
| `0x70017ba6d0` | calls `f_70017afb70`, then `f_70017ba82c` on success | I |
| `0x70017ba7f4` | calls `f_70017afb70`, then `f_7000427c10` with the out value | I |
| `0x70017ba82c` | awards an RTTS token via `f_7000444050` for event `x1` up to `0x10a` | C |
| `0x70017ba908` | advances the play after a batted ball using `+0xbcc4+0x4` | I |
| `0x70017baab0` | when flag `+0xbd0f` is clear, resets the pitcher record at `+0xa338` | I |
| `0x70017bab60` | runner decision handler calling `f_700183eafc` and `f_70017a0d60` | I |
| `0x70017bb158` | tests `+0xbcc4` subobject via `f_700181a81c` and returns 0 or 1 | I |
| `0x70017bb3e4` | reads shorts `+0x60`/`+0x66`, indexes `+0xa338+0x198c` by `x1` | I |
| `0x70017bb570` | writes `+0x18`, calls `f_70017afb70` then `f_70017a187c` | I |
| `0x70017bb608` | writes `+0x18`, calls `f_70017afb70`, then uses `+0xa170` subobject | I |
| `0x70017bb6a8` | calls `f_70017afb70` on `+0xbcd8` subobject then `f_70017a187c` | I |
| `0x70017bb75c` | forwards `+0xa338` subobject to `f_70017afb70` and `f_70017a18c0` | I |
| `0x70017bb858` | large update: clears *`x1`, reads `+0x60`, calls `f_70017ccb30` group | I |
| `0x70017bbdc0` | same update path plus `f_70017a18d0` on `+0xa338` subobject | I |
| `0x70017bc04c` | processes `+0xa170` subobject through `f_70017ccb30` group, `f_70017a1000` | I |
| `0x70017bc4c8` | follows global `+0xfd0` and `+0xd8`, calls `f_7000a18900` | I |
| `0x70017bc520` | calls `f_7001824b74`(4) and reads short `+0xbcd8+0x20` | I |
| `0x70017bc698` | clears `+0xbcdc`:`0x33` then calls `f_70017b5610` and `f_70017b01b8` | I |
| `0x70017bc758` | loads pointer `+0xda0`, calls `f_700181c884` then `f_700185d9d0` | I |
| `0x70017bcb00` | calls `f_7001824b74`(0xf) then `f_7001878220` and `f_700183f6e4` | I |
| `0x70017bcde4` | builds stack temp then calls `f_70017bcb00` and `f_700075f3e0` | I |
| `0x70017bce78` | checks bytes `+0xbd0f` and `+0xddb` bit 31, tail dispatch | I |
| `0x70017bcf3c` | zeroes +0, +4 and `+0xccd`, stores at `+0xcc5`, calls memset | I |
| `0x70017bcf94` | bounds-checks index <= 0xc, returns array element at `+0x818` | I |
| `0x70017bcfc8` | same bounds-checked element getter, array base `+0x818`, limit 0xc | I |
| `0x70017bcffc` | initialises `0x20` counts at `+0x3c5` stride `0x100`, stores `x1` | I |
| `0x70017bd09c` | frees buffer at +0, then zeroes pointer and size at `+0x8` | I |
| `0x70017bd0d0` | returns early when count at `+0x8` is below 1 | I |
| `0x70017bd190` | guards on count at `+0x8` before clearing a 16-byte vector | I |
| `0x70017bd240` | loops with counter up to count at `+0x8` after guard | I |
| `0x70017bd2b0` | returns unless flag at `+0x8fc` set, then walks `+0x8` array | I |
| `0x70017bd478` | returns 1 when `x3` is inside count at `+0x8` with `+0x8fc` set | I |
| `0x70017bd540` | guarded accessor over array using count at `+0x8` and `x1` | I |
| `0x70017bd5f0` | allocates `x1`*8 bytes via operator new[], stores pointer | I |
| `0x70017bd660` | zeroes dword `+0xc` of each entry up to count at `+0x8` | I |
| `0x70017bd69c` | bounds-checks `x1` against `+0x8` count, updates count at `x2+0x8` | I |
| `0x70017bd700` | returns element `x1` of array at +0 when in bounds | I |
| `0x70017bd730` | scans array of names with strcasecmp to find a match | C |
| `0x70017bd7b0` | sets bit 0 of `+0x8` on element `x1` after bounds check | I |
| `0x70017bd7e0` | iterates count at `+0x8` with a running index `x22` | I |
| `0x70017bd854` | sets pointer at +0 and clears `+0x18` | I |
| `0x70017bd870` | initialises fields `+0x10` to `+0x70` with zeroes and vtable | I |
| `0x70017bd8c0` | resets vtable at +0, clears `+0x78`, releases `+0x38` | I |
| `0x70017bd958` | deleting destructor: calls `f_70017bd8c0` then tail frees | C |
| `0x70017bd97c` | allocates `0x80` bytes, constructs via `f_70017bd870`, registers handler | I |
| `0x70017bda60` | sets or clears bit `x1` of flag word at `+0x58` | I |
| `0x70017bda8c` | rejects `x1` above 2 then indexes `x20` + `x1`*8 | I |
| `0x70017bdb0c` | guards `+0x50` <= 2, allocates `0x108` bytes, tail `f_70012c4c78` | I |
| `0x70017bdcd0` | returns when flag bit 4 at `+0x8` is set, else creates object | I |
| `0x70017bdf80` | returns unless flag at `+0x8fc` is set, then renders | I |
| `0x70017be34c` | 8-byte vtable stub returning 0 | I |
| `0x70017be770` | releases `+0x20` and `+0x30` buffers with free, clears `+0x80` | I |
| `0x70017be838` | lazily allocates singleton stored at `+0x5a8` | I |
| `0x70017be888` | destroys singleton at `+0x5a8` and frees it | I |
| `0x70017be96c` | virtual dispatch then draws via `f_70017c00bc` | I |
| `0x70017bea60` | virtual dispatch then operator new[] result stored at `+0x28` | I |
| `0x70017bebe0` | parses strings with strlen and `f_70017bea60`, caches int at `+0x5b0` | I |
| `0x70017bef30` | builds strings via strlen and `f_70017bea60` for `f_70017bffd8` | I |
| `0x70017bf26c` | loads byte `+0x60`, forwards to `f_70017bea60` and tail `f_70017bffd8` | I |
| `0x70017bf3a0` | large string copy building path with strlen, operator new and memcpy | I |
| `0x70017bfe90` | strncpy `0x3f` bytes and memset a fresh buffer at +0 | I |
| `0x70017bffd8` | virtual dispatch then increments counter at `+0x30` | I |

</details>
<details>
<summary><code>0x70017c0000</code> – <code>0x70017fffff</code> · 1,003 functions</summary>

| Address | Role | Tag |
|---|---|---|
| `0x70017c00bc` | checks `+0x20` pointer then forwards to `f_70017c0160` | I |
| `0x70017c0160` | large render setup calling `f_70012a5e50` and `f_70012e7450` | I |
| `0x70017c0c80` | compares floats at `+0x8` of both objects, returns 1 or 0 | I |
| `0x70017c0ca0` | render-state setup calling `f_70012a2b44` and `f_70005d45e4` | I |
| `0x70017c1200` | returns when `+0xd90` pointer null, else tail `f_70012a2284` | I |
| `0x70017c1404` | bounds-checked byte get at `+0xe`, index limit `0x3b` | I |
| `0x70017c1424` | byte get at `+0xe` with limit `0x3b` then tail `f_70017d4050` | I |
| `0x70017c1448` | bounds-checked byte set at `+0xe` with value below `0x20` | I |
| `0x70017c146c` | one-time init guarded at `+0x5c8` then tail `f_7000df0950` | I |
| `0x70017c1550` | writes fields via `f_7000df0ce0` and `f_7000df1d30`, prints with puts | I |
| `0x70017c1888` | reads global `+0x628` into out pointer and reports non-zero | I |
| `0x70017c18c0` | stores `x0` into global `+0x628` then walks table via `f_700181b370` | I |
| `0x70017c1940` | clears `0x60`-byte structure fields with `x8` | I |
| `0x70017c1964` | switches on `x1` values 1 to 3 after byte bounds check | I |
| `0x70017c1ee0` | compares id at +0 with `+0x698+0x1c` then tails | I |
| `0x70017c2350` | bounds-checks index <= `0x26` and returns byte from `+0xb80` table | I |
| `0x70017c2378` | same bounded byte get from table at `+0xb80` | I |
| `0x70017c23a0` | byte lookup at `+0xb80` converted to float, tail `f_700185a080` | I |
| `0x70017c23d8` | raises byte at `+0xb80` index `x0` to at least 5 | I |
| `0x70017c2420` | same clamp: stores max(value, 5) into `+0xb80` table | I |
| `0x70017c2468` | stores max(`x1`, 5) into `+0xb80` table at index `x0` | I |
| `0x70017c24a4` | clears table at `+0xb80` and dispatches handler at `+0xb88` | I |
| `0x70017c24d8` | calls `f_700185a150` on `0x27`-entry table at `+0xb80` | I |
| `0x70017c2500` | returns 0 for `x0` in `0x81` to `0x82`, else 1 | I |
| `0x70017c2510` | indexes dword table `+0x178` by `x0` <= 6, tail `f_70017da864` | I |
| `0x70017c2534` | forwards object + `0x200` to `f_700183bb94` | I |
| `0x70017c254c` | byte get at `+0x29e`, index limit `0x1d` | I |
| `0x70017c2568` | byte set at `+0x29e`, index limit `0x1d` | I |
| `0x70017c257c` | byte get at `+0x316`, index limit `0x1d` | I |
| `0x70017c2598` | byte set at `+0x316`, index limit `0x1d` | I |
| `0x70017c25ac` | byte set at `+0x2da`, index limit `0x1d` | I |
| `0x70017c25c0` | byte get at `+0x2da`, index limit `0x1d` | I |
| `0x70017c25dc` | byte set at `+0x280`, index limit `0x1d` | I |
| `0x70017c25f0` | byte get at `+0x280`, index limit `0x1d` | I |
| `0x70017c260c` | byte set at `+0x2f8`, index limit `0x1d` | I |
| `0x70017c2620` | byte get at `+0x2f8`, index limit `0x1d` | I |
| `0x70017c263c` | byte set at `+0x2bc`, index limit `0x1d` | I |
| `0x70017c2650` | returns whether byte `+0x2bc` at index `x1` is non-zero | I |
| `0x70017c2674` | writes record `x0` (stride `0x340`) from table `+0xb48` to out | I |
| `0x70017c26c0` | same `0x340`-stride record lookup, tails `f_70017dab80` and `f_70017dadd0` | I |
| `0x70017c2714` | computes rounded int from `x8` float using 0.5 fma | I |
| `0x70017c2740` | same rounding with -1.0 bias, returns int from float | I |
| `0x70017c2770` | returns (`x0` and `0xff`) as float divided by `x8` | I |
| `0x70017c2788` | returns byte at `+0x10` as float divided by `x8` | I |
| `0x70017c27a0` | stores rounded float into byte at `+0x10` | I |
| `0x70017c27d0` | returns byte at `+0x11` as float divided by `x8` | I |
| `0x70017c27e8` | stores rounded float into byte at `+0x11` | I |
| `0x70017c2818` | copies two floats from `+0x19c` table into byte `+0x11` | I |
| `0x70017c2880` | returns byte at `+0x1d` as float divided by `x8` | I |
| `0x70017c2898` | stores rounded float into byte at `+0x1d` | I |
| `0x70017c28c8` | returns byte at `+0x1e` as float divided by `x8` | I |
| `0x70017c28e0` | stores rounded float into byte at `+0x1e` | I |
| `0x70017c2910` | returns zeros unless `x0` >= 8, else loads pair from `+0x4c0` | I |
| `0x70017c2964` | returns byte at `+0x1f` as float divided by `x8` | I |
| `0x70017c297c` | stores rounded float into byte at `+0x1f` | I |
| `0x70017c29ac` | returns byte at `+0x20` as float divided by `x8` | I |
| `0x70017c29c4` | stores rounded float into byte at `+0x20` | I |
| `0x70017c29f4` | returns byte at `+0x29` as float divided by `x8` | I |
| `0x70017c2a0c` | returns byte at `+0x2a` as float divided by `x8` | I |
| `0x70017c2a24` | stores rounded float into byte at `+0x29` | I |
| `0x70017c2a54` | stores rounded float into byte at `+0x2a` | I |
| `0x70017c2a84` | returns byte at `+0x21` as float divided by `x8` | I |
| `0x70017c2a9c` | returns byte at `+0x22` as float divided by `x8` | I |
| `0x70017c2ab4` | stores rounded float into byte at `+0x21` | I |
| `0x70017c2ae4` | stores rounded float into byte at `+0x22` | I |
| `0x70017c2b14` | returns byte at `+0x23` as float divided by `x8` | I |
| `0x70017c2b2c` | stores rounded float into byte at `+0x23` | I |
| `0x70017c2b5c` | returns byte at `+0x24` as float divided by `x8` | I |
| `0x70017c2b74` | stores rounded float into byte at `+0x24` | I |
| `0x70017c2ba4` | returns byte at `+0x12` divided by `x8`, minus 0.5 | I |
| `0x70017c2bc8` | stores biased rounding of float into byte at `+0x12` | I |
| `0x70017c2bfc` | returns byte at `+0x13` divided by `x8`, minus 0.5 | I |
| `0x70017c2c20` | stores biased rounding of float into byte at `+0x13` | I |
| `0x70017c2c54` | returns byte at `+0x14` divided by `x8`, minus 0.5 | I |
| `0x70017c2c78` | stores biased rounding of float into byte at `+0x14` | I |
| `0x70017c2cac` | returns byte at `+0x15` divided by `x8`, minus 0.5 | I |
| `0x70017c2cd0` | stores biased rounding of float into byte at `+0x15` | I |
| `0x70017c2d04` | returns byte at `+0x16` divided by `x8`, minus 0.5 | I |
| `0x70017c2d28` | stores biased rounding of float into byte at `+0x16` | I |
| `0x70017c2d5c` | returns byte at `+0x17` divided by `x8`, minus 0.5 | I |
| `0x70017c2d80` | stores biased rounding of float into byte at `+0x17` | I |
| `0x70017c2db4` | returns byte at `+0x18` divided by `x8`, minus 0.5 | I |
| `0x70017c2dd8` | stores biased rounding of float into byte at `+0x18` | I |
| `0x70017c2e0c` | returns byte at `+0x19` divided by `x8`, minus 0.5 | I |
| `0x70017c2e30` | stores biased rounding of float into byte at `+0x19` | I |
| `0x70017c2e64` | returns byte at `+0x1a` divided by `x8`, minus 0.5 | I |
| `0x70017c2e88` | stores biased rounding of float into byte at `+0x1a` | I |
| `0x70017c2ebc` | returns byte at `+0x1b` divided by `x8`, minus 0.5 | I |
| `0x70017c2ee0` | stores biased rounding of float into byte at `+0x1b` | I |
| `0x70017c2f14` | returns byte at `+0x1c` divided by `x8`, minus 0.5 | I |
| `0x70017c2f38` | stores biased rounding of float into byte at `+0x1c` | I |
| `0x70017c2f6c` | indexes 16-byte table `+0x470` by `x0` <= 4, stores result | I |
| `0x70017c2fb8` | byte get at `+0x2e`, index limit `0xc1` | I |
| `0x70017c2fd8` | same byte get at `+0x2e`, index limit `0xc1` | I |
| `0x70017c2ff8` | lazy init guarded at `+0xba0`, returns `+0xba8` | I |
| `0x70017c3060` | initialises appearance tables via `f_70017db76c` and `f_70017db7ec` | I |
| `0x70017c313c` | byte set at `+0x2e`, index limit `0xc1` | I |
| `0x70017c3154` | same byte set at `+0x2e` with value `x2` | I |
| `0x70017c316c` | computes `x1` mod 10 then returns it plus `0x28` | I |
| `0x70017c33b4` | copies `0x142` bytes into `+0xb98+0x104` and sets flag | C |
| `0x70017c33f0` | copies appearance bytes from `+0x50` into cached block at `+0xb98` | I |
| `0x70017c34a0` | calls `f_70018c16b0` then indexes via `f_70017c316c` | I |
| `0x70017c36a8` | large table walk calling `f_70018c16b0`, writes out pointer | I |
| `0x70017c3b94` | scales `f_70018c16b0` result by magic multiply `0x5556` | I |
| `0x70017c3d00` | reads byte `+0x21` and blends it with 0.5 via `f_70018c16b0` | I |
| `0x70017c4060` | writes `x2` to stack slot, loops from `+0x7b` via `f_70018c16b0` | I |
| `0x70017c42d0` | loops from `+0x91` writing entries via `f_70018c16b0` | I |
| `0x70017c44c4` | checks `+0xb98` flag, reads mask `+0xd42`, walks via `f_70018c16b0` | I |
| `0x70017c4a00` | scales `f_70018c16b0` result by magic multiply `0x51eb851f` | I |
| `0x70017c4b54` | scans at most `0x15` entries with flag checks, calls `f_70018c16b0` | I |
| `0x70017c5138` | reads 16-bit mask at `+0xd80` and complements its bytes | I |
| `0x70017c53f0` | seeds RNG with `f_70018c1870` then applies via `f_70018c16b0` | I |
| `0x70017c5808` | reads 4-entry table after `f_70018c16b0` when `x20` <= 4 | I |
| `0x70017c58bc` | guards on cached flag `+0xb98` == 1 then rebuilds appearance | I |
| `0x70017c5e3c` | clears bits 12-31 of +0 and field `+0xc`, then memcpy | I |
| `0x70017c60c0` | byte set at `+0xc`, index limit 3 | I |
| `0x70017c60d8` | builds descriptor from 2-bit selector table at `+0x194` | I |
| `0x70017c617c` | drives six appearance writers and stores byte at `+0x1e` | I |
| `0x70017c6390` | compares random from `f_70018c1870` against double 0.4375 | I |
| `0x70017c6444` | switches on 2-bit selector from `+0x198`, returns one of four | I |
| `0x70017c64a4` | byte get at `+0xc`, index limit 3 | I |
| `0x70017c64d0` | refreshes appearance block then stores dword at `+0x19` | I |
| `0x70017c6594` | looks up dword table at `+0xae0` for `x0` <= 0xd | I |
| `0x70017c65b4` | returns dword `x1` (max 2) from array at +0 | I |
| `0x70017c65d4` | stores `x2` into dword array at index `x1` (max 2) | I |
| `0x70017c65f0` | JSON face-appearance parser reading numbers with strtol | C |
| `0x70017cb410` | writes colour fields via `f_7000df0dd4` and `f_7000df1d30`, reports | I |
| `0x70017cb704` | applies `f_70017cdc18` to four 3-byte consecutive entries | I |
| `0x70017cb738` | clears +0 and `+0x10` then tail `f_70017cb760` | I |
| `0x70017cb9c0` | reads id from `x1` and writes fields via `f_7000df0aa0` | I |
| `0x70017cbcb0` | applies `f_70017cdc18` four times then writes further fields | I |
| `0x70017cbf70` | reads id and writes 4 fields via `f_7000df0aa0` | I |
| `0x70017cc21c` | applies `f_70017cdc18` four times then tail `f_7000df0950` | I |
| `0x70017cc2e0` | writes colour fields via `f_7000df1d30` and `f_7000df0dd4`, reports | I |
| `0x70017cc6a0` | applies `f_70017cdc18` to entries at +0, +3, +6, +9, `+0x1b` | I |
| `0x70017cc704` | rebuilds appearance by calling `f_70017e296c` and `f_70018193e0` | I |
| `0x70017cc990` | returns record `x1` (max 8) of stride `0x8cf4` via out | I |
| `0x70017cc9c4` | same `0x8cf4`-stride record lookup, tail `f_70017d0f00` | I |
| `0x70017cc9fc` | calls `f_70017d1100` then tail `f_70017d14d8` | I |
| `0x70017cca24` | calls `f_70017ccadc` then handles `+0x2d0` via `f_70017cca20` | I |
| `0x70017cca4c` | returns record `x1` (max 1) of stride `0x168` via out | I |
| `0x70017cca80` | same `0x168`-stride record lookup, tail `f_70017e2df0` | I |
| `0x70017ccab8` | calls `f_70017e2ee0` then tail `f_70017e2fc8` | I |
| `0x70017ccae0` | clamps three-way comparison of `x0` and `x1` into 0 to 3 | I |
| `0x70017ccb0c` | computes `x0`-`x1` offsets 4/5 and a flag shifted by 3, conditional select | I |
| `0x70017ccb30` | counts matching low-bit flags of `x0`,`x1`,`x2` and adds `x3` | I |
| `0x70017ccbb8` | reads byte at table`+0xb70`+`x0`*36+`x1`*9+`x2`, tests 4 | I |
| `0x70017ccbe4` | returns 7 unless `x0`<=21,`x1`<=3,`x2`<=8, then table byte | I |
| `0x70017ccc28` | returns global object at `+0xfa0` through out pointer, as bool | I |
| `0x70017ccc58` | returns global object at `+0xfa0` through out pointer, as bool | I |
| `0x70017ccc88` | returns byte of a 5x30 grid at +4, bounds `x1`<=4 `x2`<=29 | I |
| `0x70017cccc0` | stores `x3` into the 5x30 grid byte at +4 | I |
| `0x70017cccf0` | counts set high bits of 30 flag bytes at `+0x9a` to `+0xb7` | I |
| `0x70017cce60` | counts set high bits of 30 flag bytes at `+0xb8` to `+0xd5` | I |
| `0x70017ccfd0` | returns flag byte at `+0x9a`+`x1` when `x1`<=29 | I |
| `0x70017ccff0` | stores `x2` into the `+0x9a`+`x1` flag byte when `x1`<=29 | I |
| `0x70017cd008` | returns flag byte at `+0xb8`+`x1` when `x1`<=29 | I |
| `0x70017cd03c` | stores `x2` into `+0xb8`+`x1` flag byte, tails `f_70017e3324` | I |
| `0x70017cd058` | thunk calling `f_70017e36f8` then tail `f_70017e3708` | I |
| `0x70017cd080` | returns element of table at `+0xfa8` for `x0`<=29 via out pointer | I |
| `0x70017cd0c4` | returns element of table at `+0xfa8` for `x0`<=29 via out pointer | I |
| `0x70017cd108` | returns byte `x0[x1]` when `x1`<=9 | I |
| `0x70017cd128` | stores `x2` into byte `x0[x1]`, tails `f_70017e36f4` | I |
| `0x70017cd144` | tests bit `x0` of the flag dword at global`+0xfb0` | I |
| `0x70017cd174` | sets or clears bit `x0` in flags at global`+0xfb0` | I |
| `0x70017cd1b4` | thunk calling two memsets `f_70017d1894` and `f_70017d18a0` | C |
| `0x70017cd1dc` | returns byte at +2+`x1` when `x1`<=1023 | I |
| `0x70017cd1fc` | stores `x2` at +2+`x1`, tails `f_70017d18ac` | I |
| `0x70017cd218` | thunk calling `f_70017e3b04` then tail `f_70017e3b1c` | I |
| `0x70017cd244` | thunk calling `f_70017e3ca0` then tail `f_70017e3cf0` | I |
| `0x70017cd26c` | returns record `x0`+`x1`*16 via out pointer, `x1`<=149 | I |
| `0x70017cd298` | returns record `x0`+`x1`*16, `x1`<=149, tails `f_70017e3bb0` | I |
| `0x70017cd2c8` | returns element at table`+0xfb8` for `x0`<=29 via out pointer | I |
| `0x70017cd314` | range-checks two indices <=149 then calls `f_70017cd218` | I |
| `0x70017cd380` | clears `0x100` bytes at +0 after calling `f_70017e4418` | I |
| `0x70017cd3dc` | zeroes the object's first `0x100` bytes, +0 to `+0xe8` | I |
| `0x70017cd41c` | returns global object at `+0xfc0` through out pointer | I |
| `0x70017cd44c` | returns global object at `+0xfc0` through out pointer | I |
| `0x70017cd47c` | stores `x2` at `+0xa0`+i and copies `x3` word `+0x130` | I |
| `0x70017cd4a4` | stores `x2` at `+0xa0`+i and `0xffff` in u16 slot | I |
| `0x70017cd4c8` | true when slot `+0xa0`+i marked and u16 is `0xffff` | I |
| `0x70017cd4fc` | returns mark byte at `+0xa0`+i when index in range | I |
| `0x70017cd790` | writes 6-byte field via `f_7000df0aa0` and `f_7000df0dd4` | I |
| `0x70017cd8e0` | large field visitor: dispatch on `x3` and `x4` bit, puts path | I |
| `0x70017cde70` | writes 4-byte field and `0x20`-byte block at `+0x1a0` | I |
| `0x70017cdf90` | HSV field visitor: calls `f_7000df0dd4`, `f_7000df1d30`, `f_7000df1b00`, puts | I |
| `0x70017ce264` | initialises three sub-objects at +0,+3,+6 via `f_70017cdc18` | I |
| `0x70017ce290` | zeroes `0x34` bytes at +0, tails `f_70017ce2c0` | I |
| `0x70017ce510` | writes a 6-byte field, calls `f_7000df0aa0` and `f_7000df0dd4` | I |
| `0x70017ce89c` | inits five +3-strided sub-objects via `f_70017cdc18`, zeroes `+0x2d` | I |
| `0x70017ce934` | constructs u16 fields at `+0x10` and `+0x16` via `f_70017cdc24` | I |
| `0x70017cec30` | writes an 11-byte field, calls `f_7000df0d00` and `f_7000df0ce0` | I |
| `0x70017cee14` | constructs u16 fields at `+0x10` and `+0x16` via `f_70017cdf30` | I |
| `0x70017cee44` | copies up to 15 characters from `x1` into `x0`+1 via strncpy | C |
| `0x70017cee5c` | copies up to 15 characters from `x1` into `x0+0x11` via strncpy | C |
| `0x70017cee9c` | thunk calling `f_70017e9c18` then tail `f_70017e9e28` | I |
| `0x70017ceec4` | returns byte at `+0x3d` of a 28x2 grid | I |
| `0x70017ceef4` | returns byte at `+0x5` of a 28x2 grid | I |
| `0x70017cef24` | stores `x1` into the 28x2 grid byte at `+0x3d` | I |
| `0x70017cef4c` | range-checks grid index then updates global at `+0xf70` | I |
| `0x70017cf078` | thunk calling `f_70017ea3f0` then tail `f_70017ea400` | I |
| `0x70017cf0b0` | initialises function-local static at `+0x3e8` under `__cxa_guard` | C |
| `0x70017cf124` | zeroes `0x380` bytes at `+0x410` then copies from `x1` | C |
| `0x70017cf184` | array field writer: bounds `x0`<=13, tails `f_7000df0950` | I |
| `0x70017cf290` | logo-header field visitor: calls `f_7000df0dd4`, `f_7000df1d30`, puts | I |
| `0x70017cf440` | returns element `x0`+`x1`*24`+0x54` for `x1`<=999 via out pointer | I |
| `0x70017cf478` | returns element `x0`+`x1`*24`+0x54` for `x1`<=999 via out pointer | I |
| `0x70017cf4b0` | returns 24-byte element for `x1`<=499 through out pointer | I |
| `0x70017cf4ec` | returns 24-byte element for `x1`<=499 through out pointer | I |
| `0x70017cf6c0` | constructs 1000 elements at `+0x54`, stride `0x18`, via `f_70017cee14` | I |
| `0x70017cf724` | zeros `+0x20`, constructs members at `+0x24` and `+0x3c` | I |
| `0x70017cf9f0` | writes a 9-byte field, calls `f_7000df0aa0` and `f_7000df0d40` | I |
| `0x70017cfc20` | zeros `+0x20`, constructs `+0x24` via `f_70017cee14` and `f_70017cd860` | I |
| `0x70017cfeb0` | writes a 5-byte field, calls `f_7000df0aa0` and `f_7000df0ce0` | I |
| `0x70017d016c` | inits four sub-objects via `f_70017cdc18`, writes `0x20` bytes at `+0x9f0` | I |
| `0x70017d0230` | field visitor: dispatch on `x3` mode, calls `f_7000df1d30` and puts | I |
| `0x70017d0484` | returns global object at `+0x9c8` through out pointer | I |
| `0x70017d0520` | HSV field visitor: calls `f_7000df0dd4`, `f_7000df1d30`, `f_7000df1b00`, puts | I |
| `0x70017d0858` | inits four sub-objects then writes flag bit `0x1000000000000` | I |
| `0x70017d0910` | large HSV visitor: calls `f_7000df0dd4`, `f_7000df0aa0`, `f_7000df0ce0`, puts | I |
| `0x70017d0e00` | inits four sub-objects via `f_70017cdc18`, zeroes u16 at `+0x1e` | I |
| `0x70017d0e6c` | returns float at table`+0x818`+`x0`*4, else 1.0 | I |
| `0x70017d1100` | constructor of a `0x5e14`-byte object, calls `f_70017cf724` and `f_70017cf6c0` | I |
| `0x70017d14d8` | constructs element arrays at `+0x8cf4` and `+0x119e8` via `f_70017cf6c0` | I |
| `0x70017d15d0` | field visitor: calls `f_7000df0d20`, `f_7000df1d30`, `f_7000df0aa0`, puts | I |
| `0x70017d1920` | field visitor: calls `f_7000df0d20`, `f_7000df0d60`, `f_7000df1d30`, puts | I |
| `0x70017d1c04` | thunk calling `f_70017feea8` then tail `f_70017feeb4` | I |
| `0x70017d1c28` | returns 16-bit entry `x0`+`x1`*2 when `x1`<=2 | I |
| `0x70017d1c48` | stores `x2` at `x0`+`x1`*2, tails `f_70017feea4` | I |
| `0x70017d1c64` | returns element of table at `+0xb20` for id<`0xd07` | I |
| `0x70017d1cb0` | copies the dword at `x1` into `x0`, tails `f_70018086a4` | I |
| `0x70017d1f20` | writes a 6-byte field, calls `f_7000df0dd4` and `f_7000df0ce0` | I |
| `0x70017d2250` | writes a 5-byte field, calls `f_7000df0aa0` and `f_7000df0ce0` | I |
| `0x70017d26c0` | returns 6-byte record `x0`+`x1`*6+5 via out pointer | I |
| `0x70017d26f8` | returns 6-byte record `x0`+`x1`*6+5 via out pointer | I |
| `0x70017d2730` | returns 6-byte record `x0`+`x1`*6`+0x30` via out pointer | I |
| `0x70017d2768` | returns 6-byte record `x0`+`x1`*6`+0x30` via out pointer | I |
| `0x70017d27a0` | sets +0/+4 flags and `0xffff` at `+0x34`, calls `f_70017d1fec` | I |
| `0x70017d2920` | playoff-round field visitor: calls `f_7000df0dd4`, `f_7000df1d30`, puts | I |
| `0x70017d2ad0` | returns global object at `+0xc98` through out pointer | I |
| `0x70017d2b00` | returns global object at `+0xc98` through out pointer | I |
| `0x70017d2b30` | returns record `x0`+`x1`*230 for `x1`<=22 via out pointer | I |
| `0x70017d2b64` | returns record `x0`+`x1`*230 for `x1`<=22, tails `f_70017d30b4` | I |
| `0x70017d2ca4` | thunk calling `f_70017d30b8` then tail `f_70017d3140` | I |
| `0x70017d2cc8` | returns element of table at `+0xcc8` for id<`0xd07` | I |
| `0x70017d2d14` | returns byte `x0[x1]` when `x1`<=58 | I |
| `0x70017d2d34` | returns float at `+0x3c`+`x1`*4, else 0.0 | I |
| `0x70017d2d50` | stores `x2` into byte `x0[x1]` when `x1`<=58 | I |
| `0x70017d2d68` | zeroes float at `+0x3c`+`x1`*4, tails `f_70017d2d90` | I |
| `0x70017d2df0` | field visitor: calls `f_7000df0ce0`, `f_7000df0db4`, `f_7000df1d30`, puts | I |
| `0x70017d30b8` | zeroes scalar fields at `+0x37` through `+0xd8` | I |
| `0x70017d3140` | zeroes scalar fields `+0x37`..`+0xd8`, tails `f_7001808994` | I |
| `0x70017d31cc` | switch over property id `x1`<=18 using byte table at `+0x2b8` | I |
| `0x70017d32e0` | switch over property id via byte table `+0x2cb`, tails `f_70017d3830` | I |
| `0x70017d3420` | thunk calling `f_70017d3a70` then tail `f_70017d3b68` | I |
| `0x70017d3448` | copies a `0x78`-byte struct from `x1` to `x0` by 16-byte blocks | I |
| `0x70017d348c` | returns 12-byte record `x0`+`x1`*12 for `x1`<=9 | I |
| `0x70017d34c0` | returns 12-byte record `x0`+`x1`*12 for `x1`<=9, tails `f_7000df0950` | I |
| `0x70017d3570` | single-game-data visitor: calls `f_7000df0dd4`, `f_7000df1d30`, puts | I |
| `0x70017d3a70` | constructs members at +0 and `+0xc`, tails `f_7001855210` | I |
| `0x70017d3b68` | constructs members at +0,`+0xc`,`+0x18`,`+0x24` via `f_7001855210` | I |
| `0x70017d3ef0` | writes a 15-byte field, calls `f_7000df0d60` and `f_7000df0d20` | I |
| `0x70017d4034` | zeroes the inline buffer at +0 through `+0x4e` | I |
| `0x70017d4050` | zeroes the inline buffer at +0 through `+0x4e` | I |
| `0x70017d715c` | getter: allocates `0x10` wrapper, returns object bit 0 | I |
| `0x70017d71c4` | setter: allocates `0x10` wrapper, writes object bit 0 | I |
| `0x70017d7234` | getter: allocates `0x10` wrapper, returns object bits 1-3 | I |
| `0x70017d729c` | setter: allocates `0x10` wrapper, writes object bits 1-3 | I |
| `0x70017d7314` | getter: allocates `0x10` wrapper, returns object bit 4 | I |
| `0x70017d737c` | setter: allocates `0x10` wrapper, writes object bit 4 | I |
| `0x70017d73f4` | getter: allocates `0x10` wrapper, returns object bits 5-6 | I |
| `0x70017d745c` | setter: allocates `0x10` wrapper, writes object bits 5-6 | I |
| `0x70017d74d4` | getter: allocates `0x10` wrapper, returns object bit 7 | I |
| `0x70017d753c` | setter: allocates `0x10` wrapper, writes object bit 7 | I |
| `0x70017d75b4` | getter: allocates `0x10` wrapper, returns object bit 8 | I |
| `0x70017d761c` | setter: allocates `0x10` wrapper, writes object bit 8 | I |
| `0x70017d7694` | getter: allocates `0x10` wrapper, returns object bits 9-10 | I |
| `0x70017d76fc` | setter: allocates `0x10` wrapper, writes object bits 9-10 | I |
| `0x70017d7774` | getter: allocates `0x10` wrapper, returns object bits 11-12 | I |
| `0x70017d77dc` | setter: allocates `0x10` wrapper, writes object bits 11-12 | I |
| `0x70017d7854` | getter: allocates `0x10` wrapper, returns object bits 13-14 | I |
| `0x70017d78bc` | setter: allocates `0x10` wrapper, writes object bits 13-14 | I |
| `0x70017d7934` | getter: allocates `0x10` wrapper, returns object bits 15-16 | I |
| `0x70017d799c` | setter: allocates `0x10` wrapper, writes object bits 15-16 | I |
| `0x70017d7a14` | getter: allocates `0x10` wrapper, returns object bits 17-18 | I |
| `0x70017d7a7c` | setter: allocates `0x10` wrapper, writes object bits 17-18 | I |
| `0x70017d7af4` | getter: allocates `0x10` wrapper, returns object bits 19-20 | I |
| `0x70017d7b5c` | setter: allocates `0x10` wrapper, writes object bits 19-20 | I |
| `0x70017d7bd4` | getter: allocates `0x10` wrapper, returns object bits 21-22 | I |
| `0x70017d7c3c` | setter: allocates `0x10` wrapper, writes object bits 21-22 | I |
| `0x70017d7cb4` | getter: allocates `0x10` wrapper, returns object bits 23-24 | I |
| `0x70017d7d1c` | setter: allocates `0x10` wrapper, writes object bits 23-24 | I |
| `0x70017d7d94` | getter: allocates `0x10` wrapper, returns object bits 25-26 | I |
| `0x70017d7dfc` | setter: allocates `0x10` wrapper, writes object bits 25-26 | I |
| `0x70017d7e74` | getter: allocates `0x10` wrapper, returns object bits 27-28 | I |
| `0x70017d7edc` | setter: allocates `0x10` wrapper, writes object bits 27-28 | I |
| `0x70017d7f54` | getter: allocates `0x10` wrapper, returns object bits 29-30 | I |
| `0x70017d7fbc` | setter: allocates `0x10` wrapper, writes object bits 29-30 | I |
| `0x70017d8034` | getter: allocates `0x10` wrapper, returns object bit 31 | I |
| `0x70017d809c` | setter: allocates `0x10` wrapper, writes object bit 31 | I |
| `0x70017d8114` | getter: allocates `0x10` wrapper, returns object bits 32-33 | I |
| `0x70017d817c` | setter: allocates `0x10` wrapper, writes object bits 32-33 | I |
| `0x70017d81f0` | getter: allocates `0x10` wrapper, returns object bits 34-35 | I |
| `0x70017d8258` | setter: allocates `0x10` wrapper, writes object bits 34-35 | I |
| `0x70017d82cc` | getter: allocates `0x10` wrapper, returns object bits 36-37 | I |
| `0x70017d8334` | setter: allocates `0x10` wrapper, writes object bits 36-37 | I |
| `0x70017d83a8` | getter: allocates `0x10` wrapper, returns object bits 38-39 | I |
| `0x70017d8410` | setter: allocates `0x10` wrapper, writes object bits 38-39 | I |
| `0x70017d8484` | getter: allocates `0x10` wrapper, returns object bits 40-41 | I |
| `0x70017d84ec` | setter: allocates `0x10` wrapper, writes object bits 40-41 | I |
| `0x70017d8560` | getter: allocates `0x10` wrapper, returns object bits 42-44 | I |
| `0x70017d85c8` | setter: allocates `0x10` wrapper, writes object bits 42-44 | I |
| `0x70017d863c` | getter: allocates `0x10` wrapper, returns object bits 45-46 | I |
| `0x70017d86a4` | setter: allocates `0x10` wrapper, writes object bits 45-46 | I |
| `0x70017d8718` | getter: allocates `0x10` wrapper, returns object bit 47 | I |
| `0x70017d8780` | setter: allocates `0x10` wrapper, writes object bit 47 | I |
| `0x70017d87f4` | getter: allocates `0x10` wrapper, returns object bits 48-49 | I |
| `0x70017d885c` | setter: allocates `0x10` wrapper, writes object bits 48-49 | I |
| `0x70017d88d0` | getter: allocates `0x10` wrapper, returns object bits 50-51 | I |
| `0x70017d8938` | setter: allocates `0x10` wrapper, writes object bits 50-51 | I |
| `0x70017d89ac` | getter: allocates `0x10` wrapper, returns object bits 52-53 | I |
| `0x70017d8a14` | setter: allocates `0x10` wrapper, writes object bits 52-53 | I |
| `0x70017d8a88` | getter: allocates `0x10` wrapper, returns object bits 54-55 | I |
| `0x70017d8af0` | setter: allocates `0x10` wrapper, writes object bits 54-55 | I |
| `0x70017d8b64` | getter: allocates `0x10` wrapper, returns object bit 56 | I |
| `0x70017d8bcc` | setter: allocates `0x10` wrapper, writes object bit 56 | I |
| `0x70017d8c40` | getter: allocates `0x10` wrapper, returns object bits 57-58 | I |
| `0x70017d8ca8` | setter: allocates `0x10` wrapper, writes object bits 57-58 | I |
| `0x70017d8d1c` | getter: allocates `0x10` wrapper, returns object bit 59 | I |
| `0x70017d8d84` | setter: allocates `0x10` wrapper, writes object bit 59 | I |
| `0x70017d8df8` | getter: allocates `0x10` wrapper, returns object bit 60 | I |
| `0x70017d8e60` | setter: allocates `0x10` wrapper, writes object bit 60 | I |
| `0x70017d8ed4` | getter: allocates `0x10` wrapper, returns object bits 61-62 | I |
| `0x70017d8f3c` | setter: allocates `0x10` wrapper, writes object bits 61-62 | I |
| `0x70017d8fb0` | getter: allocates `0x10` wrapper, returns object bit 63 | I |
| `0x70017d9018` | setter: allocates `0x10` wrapper, writes object bit 63 | I |
| `0x70017d9088` | getter: allocates `0x10` wrapper, returns dword+8 bits 0-2 | I |
| `0x70017d90f0` | setter: allocates `0x10` wrapper, writes dword+8 bits 0-2 | I |
| `0x70017d9160` | getter: allocates `0x10` wrapper, returns dword+8 bits 3-5 | I |
| `0x70017d91c8` | setter: allocates `0x10` wrapper, writes dword+8 bits 3-5 | I |
| `0x70017d9238` | getter: allocates `0x10` wrapper, returns dword+8 bit 6 | I |
| `0x70017d92a0` | setter: allocates `0x10` wrapper, writes dword+8 bit 6 | I |
| `0x70017d9310` | getter: allocates `0x10` wrapper, returns dword+8 bits 7-8 | I |
| `0x70017d9378` | setter: allocates `0x10` wrapper, writes dword+8 bits 7-8 | I |
| `0x70017d93e8` | slot-2 clone: new `0x10`, vtable `0x700223bbd0`, copies ctx from `+0x8` | I |
| `0x70017d9450` | slot-2 clone: new `0x10`, vtable `0x700223bc18`, copies ctx from `+0x8` | I |
| `0x70017d94c0` | slot-2 clone: new `0x10`, vtable `0x700223bc60`, copies ctx from `+0x8` | I |
| `0x70017d9528` | slot-2 clone: new `0x10`, vtable `0x700223bca8`, copies ctx from `+0x8` | I |
| `0x70017d9598` | slot-2 clone: new `0x10`, vtable `0x700223bcf0`, copies ctx from `+0x8` | I |
| `0x70017d9600` | slot-2 clone: new `0x10`, vtable `0x700223bd38`, copies ctx from `+0x8` | I |
| `0x70017d9670` | slot-2 clone: new `0x10`, vtable `0x700223bd80`, copies ctx from `+0x8` | I |
| `0x70017d96d8` | slot-2 clone: new `0x10`, vtable `0x700223bdc8`, copies ctx from `+0x8` | I |
| `0x70017d9748` | slot-2 clone: new `0x10`, vtable `0x700223be10`, copies ctx from `+0x8` | I |
| `0x70017d97b0` | slot-2 clone: new `0x10`, vtable `0x700223be58`, copies ctx from `+0x8` | I |
| `0x70017d9820` | slot-2 clone: new `0x10`, vtable `0x700223bea0`, copies ctx from `+0x8` | I |
| `0x70017d9888` | slot-2 clone: new `0x10`, vtable `0x700223bee8`, copies ctx from `+0x8` | I |
| `0x70017d98fc` | slot-2 clone: new `0x10`, vtable `0x700223bf30`, copies ctx from `+0x8` | I |
| `0x70017d9968` | slot-2 clone: new `0x10`, vtable `0x700223bf78`, copies ctx from `+0x8` | I |
| `0x70017d99dc` | slot-2 clone: new `0x10`, vtable `0x700223bfc0`, copies ctx from `+0x8` | I |
| `0x70017d9a44` | slot-2 clone: new `0x10`, vtable `0x700223c008`, copies ctx from `+0x8` | I |
| `0x70017d9aac` | slot-2 clone: new `0x10`, vtable `0x700223c050`, copies ctx from `+0x8` | I |
| `0x70017d9b10` | slot-2 clone: new `0x10`, vtable `0x700223c098`, copies ctx from `+0x8` | I |
| `0x70017d9b78` | slot-2 clone: new `0x10`, vtable `0x700223c0e0`, copies ctx from `+0x8` | I |
| `0x70017d9bdc` | slot-2 clone: new `0x10`, vtable `0x700223c128`, copies ctx from `+0x8` | I |
| `0x70017d9c44` | slot-2 clone: new `0x10`, vtable `0x700223c170`, copies ctx from `+0x8` | I |
| `0x70017d9ca8` | slot-2 clone: new `0x10`, vtable `0x700223c1b8`, copies ctx from `+0x8` | I |
| `0x70017d9d10` | slot-2 clone: new `0x10`, vtable `0x700223c200`, copies ctx from `+0x8` | I |
| `0x70017d9d74` | slot-2 clone: new `0x10`, vtable `0x700223c248`, copies ctx from `+0x8` | I |
| `0x70017d9ddc` | slot-2 clone: new `0x10`, vtable `0x700223c290`, copies ctx from `+0x8` | I |
| `0x70017d9e40` | slot-2 clone: new `0x10`, vtable `0x700223c2d8`, copies ctx from `+0x8` | I |
| `0x70017d9ea8` | slot-2 clone: new `0x10`, vtable `0x700223c320`, copies ctx from `+0x8` | I |
| `0x70017d9f0c` | slot-2 clone: new `0x10`, vtable `0x700223c368`, copies ctx from `+0x8` | I |
| `0x70017d9f74` | slot-2 clone: new `0x10`, vtable `0x700223c3b0`, copies ctx from `+0x8` | I |
| `0x70017d9fd8` | slot-2 clone: new `0x10`, vtable `0x700223c3f8`, copies ctx from `+0x8` | I |
| `0x70017da040` | slot-2 clone: new `0x10`, vtable `0x700223c440`, copies ctx from `+0x8` | I |
| `0x70017da0a4` | slot-2 clone: new `0x10`, vtable `0x700223c488`, copies ctx from `+0x8` | I |
| `0x70017da10c` | slot-2 clone: new `0x10`, vtable `0x700223c4d0`, copies ctx from `+0x8` | I |
| `0x70017da170` | slot-2 clone: new `0x10`, vtable `0x700223c518`, copies ctx from `+0x8` | I |
| `0x70017da1d8` | slot-2 clone: new `0x10`, vtable `0x700223c560`, copies ctx from `+0x8` | I |
| `0x70017da23c` | slot-2 clone: new `0x10`, vtable `0x700223c5a8`, copies ctx from `+0x8` | I |
| `0x70017da2a4` | slot-2 clone: new `0x10`, vtable `0x700223c5f0`, copies ctx from `+0x8` | I |
| `0x70017da308` | slot-2 clone: new `0x10`, vtable `0x700223c638`, copies ctx from `+0x8` | I |
| `0x70017da374` | slot-2 clone: new `0x10`, vtable `0x700223c680`, copies ctx from `+0x8` | I |
| `0x70017da3dc` | slot-2 clone: new `0x10`, vtable `0x700223c6c8`, copies ctx from `+0x8` | I |
| `0x70017da440` | initialises a `0x10`-byte record with -1 sentinels | I |
| `0x70017da45c` | initialises a `0x10`-byte record with -1 sentinels | I |
| `0x70017da750` | copies a 12-field block (int16 +0/+2/+4, bytes +6..+14) via `f_7000df0d00` | I |
| `0x70017dab80` | copies that 12-field block plus `LD32[x20+0x278]` via `f_7000df0d60` | I |
| `0x70017daff0` | constructs sub-objects at `+0xb0` and `+0x108`, zeroes fields up to `+0x338` | I |
| `0x70017db590` | copies header fields plus a `0xf0`-byte array through `f_7000df0dd4` | I |
| `0x70017db76c` | clears a `0x100`-byte struct and sets byte `+0xf0` to `0xff` | I |
| `0x70017db7ec` | clears `0xf8` bytes in 16-byte stores, sets `+0xf0` to `0xff` | I |
| `0x70017dddc4` | slot-2 clone: new `0x10`, vtable `0x700223c710`, copies ctx from `+0x8` | I |
| `0x70017dde2c` | slot-2 clone: new `0x10`, vtable `0x700223c758`, copies ctx from `+0x8` | I |
| `0x70017dde9c` | slot-2 clone: new `0x10`, vtable `0x700223c7a0`, copies ctx from `+0x8` | I |
| `0x70017ddf04` | slot-2 clone: new `0x10`, vtable `0x700223c7e8`, copies ctx from `+0x8` | I |
| `0x70017ddf7c` | slot-2 clone: new `0x10`, vtable `0x700223c830`, copies ctx from `+0x8` | I |
| `0x70017ddfe4` | slot-2 clone: new `0x10`, vtable `0x700223c878`, copies ctx from `+0x8` | I |
| `0x70017de05c` | slot-2 clone: new `0x10`, vtable `0x700223c8c0`, copies ctx from `+0x8` | I |
| `0x70017de0c4` | slot-2 clone: new `0x10`, vtable `0x700223c908`, copies ctx from `+0x8` | I |
| `0x70017de13c` | slot-2 clone: new `0x10`, vtable `0x700223c950`, copies ctx from `+0x8` | I |
| `0x70017de1a4` | slot-2 clone: new `0x10`, vtable `0x700223c998`, copies ctx from `+0x8` | I |
| `0x70017de21c` | slot-2 clone: new `0x10`, vtable `0x700223c9e0`, copies ctx from `+0x8` | I |
| `0x70017de284` | slot-2 clone: new `0x10`, vtable `0x700223ca28`, copies ctx from `+0x8` | I |
| `0x70017de2fc` | slot-2 clone: new `0x10`, vtable `0x700223ca70`, copies ctx from `+0x8` | I |
| `0x70017de364` | slot-2 clone: new `0x10`, vtable `0x700223cab8`, copies ctx from `+0x8` | I |
| `0x70017de3dc` | slot-2 clone: new `0x10`, vtable `0x700223cb00`, copies ctx from `+0x8` | I |
| `0x70017de444` | slot-2 clone: new `0x10`, vtable `0x700223cb48`, copies ctx from `+0x8` | I |
| `0x70017de4bc` | slot-2 clone: new `0x10`, vtable `0x700223cb90`, copies ctx from `+0x8` | I |
| `0x70017de524` | slot-2 clone: new `0x10`, vtable `0x700223cbd8`, copies ctx from `+0x8` | I |
| `0x70017de59c` | slot-2 clone: new `0x10`, vtable `0x700223cc20`, copies ctx from `+0x8` | I |
| `0x70017de604` | slot-2 clone: new `0x10`, vtable `0x700223cc68`, copies ctx from `+0x8` | I |
| `0x70017de67c` | slot-2 clone: new `0x10`, vtable `0x700223ccb0`, copies ctx from `+0x8` | I |
| `0x70017de6e4` | slot-2 clone: new `0x10`, vtable `0x700223ccf8`, copies ctx from `+0x8` | I |
| `0x70017de75c` | slot-2 clone: new `0x10`, vtable `0x700223cd40`, copies ctx from `+0x8` | I |
| `0x70017de7c4` | slot-2 clone: new `0x10`, vtable `0x700223cd88`, copies ctx from `+0x8` | I |
| `0x70017de838` | slot-2 clone: new `0x10`, vtable `0x700223cdd0`, copies ctx from `+0x8` | I |
| `0x70017de8a0` | slot-2 clone: new `0x10`, vtable `0x700223ce18`, copies ctx from `+0x8` | I |
| `0x70017de914` | slot-2 clone: new `0x10`, vtable `0x700223ce60`, copies ctx from `+0x8` | I |
| `0x70017de97c` | slot-2 clone: new `0x10`, vtable `0x700223cea8`, copies ctx from `+0x8` | I |
| `0x70017de9f0` | slot-2 clone: new `0x10`, vtable `0x700223cef0`, copies ctx from `+0x8` | I |
| `0x70017dea58` | slot-2 clone: new `0x10`, vtable `0x700223cf38`, copies ctx from `+0x8` | I |
| `0x70017deacc` | slot-2 clone: new `0x10`, vtable `0x700223cf80`, copies ctx from `+0x8` | I |
| `0x70017deb34` | slot-2 clone: new `0x10`, vtable `0x700223cfc8`, copies ctx from `+0x8` | I |
| `0x70017deba8` | slot-2 clone: new `0x10`, vtable `0x700223d010`, copies ctx from `+0x8` | I |
| `0x70017dec0c` | slot-2 clone: new `0x10`, vtable `0x700223d058`, copies ctx from `+0x8` | I |
| `0x70017dec74` | slot-2 clone: new `0x10`, vtable `0x700223d0a0`, copies ctx from `+0x8` | I |
| `0x70017decd8` | slot-2 clone: new `0x10`, vtable `0x700223d0e8`, copies ctx from `+0x8` | I |
| `0x70017ded40` | slot-2 clone: new `0x10`, vtable `0x700223d130`, copies ctx from `+0x8` | I |
| `0x70017deda4` | slot-2 clone: new `0x10`, vtable `0x700223d178`, copies ctx from `+0x8` | I |
| `0x70017dee0c` | slot-2 clone: new `0x10`, vtable `0x700223d1c0`, copies ctx from `+0x8` | I |
| `0x70017dee70` | slot-2 clone: new `0x10`, vtable `0x700223d208`, copies ctx from `+0x8` | I |
| `0x70017deed8` | slot-2 clone: new `0x10`, vtable `0x700223d250`, copies ctx from `+0x8` | I |
| `0x70017def3c` | slot-2 clone: new `0x10`, vtable `0x700223d298`, copies ctx from `+0x8` | I |
| `0x70017defa4` | slot-2 clone: new `0x10`, vtable `0x700223d2e0`, copies ctx from `+0x8` | I |
| `0x70017df008` | slot-2 clone: new `0x10`, vtable `0x700223d328`, copies ctx from `+0x8` | I |
| `0x70017df070` | slot-2 clone: new `0x10`, vtable `0x700223d370`, copies ctx from `+0x8` | I |
| `0x70017df0d4` | slot-2 clone: new `0x10`, vtable `0x700223d3b8`, copies ctx from `+0x8` | I |
| `0x70017df13c` | slot-2 clone: new `0x10`, vtable `0x700223d400`, copies ctx from `+0x8` | I |
| `0x70017df1a0` | slot-2 clone: new `0x10`, vtable `0x700223d448`, copies ctx from `+0x8` | I |
| `0x70017df208` | slot-2 clone: new `0x10`, vtable `0x700223d490`, copies ctx from `+0x8` | I |
| `0x70017df26c` | slot-2 clone: new `0x10`, vtable `0x700223d4d8`, copies ctx from `+0x8` | I |
| `0x70017df2d4` | slot-2 clone: new `0x10`, vtable `0x700223d520`, copies ctx from `+0x8` | I |
| `0x70017df338` | slot-2 clone: new `0x10`, vtable `0x700223d568`, copies ctx from `+0x8` | I |
| `0x70017df3a0` | slot-2 clone: new `0x10`, vtable `0x700223d5b0`, copies ctx from `+0x8` | I |
| `0x70017df404` | slot-2 clone: new `0x10`, vtable `0x700223d5f8`, copies ctx from `+0x8` | I |
| `0x70017df46c` | slot-2 clone: new `0x10`, vtable `0x700223d640`, copies ctx from `+0x8` | I |
| `0x70017df4d0` | slot-2 clone: new `0x10`, vtable `0x700223d688`, copies ctx from `+0x8` | I |
| `0x70017df538` | slot-2 clone: new `0x10`, vtable `0x700223d6d0`, copies ctx from `+0x8` | I |
| `0x70017df59c` | slot-2 clone: new `0x10`, vtable `0x700223d718`, copies ctx from `+0x8` | I |
| `0x70017df604` | slot-2 clone: new `0x10`, vtable `0x700223d760`, copies ctx from `+0x8` | I |
| `0x70017df668` | slot-2 clone: new `0x10`, vtable `0x700223d7a8`, copies ctx from `+0x8` | I |
| `0x70017df6d0` | slot-2 clone: new `0x10`, vtable `0x700223d7f0`, copies ctx from `+0x8` | I |
| `0x70017df734` | slot-2 clone: new `0x10`, vtable `0x700223d838`, copies ctx from `+0x8` | I |
| `0x70017df79c` | slot-2 clone: new `0x10`, vtable `0x700223d880`, copies ctx from `+0x8` | I |
| `0x70017df800` | slot-2 clone: new `0x10`, vtable `0x700223d8c8`, copies ctx from `+0x8` | I |
| `0x70017df868` | slot-2 clone: new `0x10`, vtable `0x700223d910`, copies ctx from `+0x8` | I |
| `0x70017df8cc` | slot-2 clone: new `0x10`, vtable `0x700223d958`, copies ctx from `+0x8` | I |
| `0x70017df934` | slot-2 clone: new `0x10`, vtable `0x700223d9a0`, copies ctx from `+0x8` | I |
| `0x70017df998` | slot-2 clone: new `0x10`, vtable `0x700223d9e8`, copies ctx from `+0x8` | I |
| `0x70017dfa00` | slot-2 clone: new `0x10`, vtable `0x700223da30`, copies ctx from `+0x8` | I |
| `0x70017dfa64` | slot-2 clone: new `0x10`, vtable `0x700223da78`, copies ctx from `+0x8` | I |
| `0x70017dfacc` | slot-2 clone: new `0x10`, vtable `0x700223dac0`, copies ctx from `+0x8` | I |
| `0x70017dfb30` | slot-2 clone: new `0x10`, vtable `0x700223db08`, copies ctx from `+0x8` | I |
| `0x70017dfb98` | slot-2 clone: new `0x10`, vtable `0x700223db50`, copies ctx from `+0x8` | I |
| `0x70017dfbfc` | slot-2 clone: new `0x10`, vtable `0x700223db98`, copies ctx from `+0x8` | I |
| `0x70017dfc64` | slot-2 clone: new `0x10`, vtable `0x700223dbe0`, copies ctx from `+0x8` | I |
| `0x70017dfcc8` | slot-2 clone: new `0x10`, vtable `0x700223dc28`, copies ctx from `+0x8` | I |
| `0x70017dfd30` | slot-2 clone: new `0x10`, vtable `0x700223dc70`, copies ctx from `+0x8` | I |
| `0x70017dfd94` | slot-2 clone: new `0x10`, vtable `0x700223dcb8`, copies ctx from `+0x8` | I |
| `0x70017dfdfc` | slot-2 clone: new `0x10`, vtable `0x700223dd00`, copies ctx from `+0x8` | I |
| `0x70017dfe60` | slot-2 clone: new `0x10`, vtable `0x700223dd48`, copies ctx from `+0x8` | I |
| `0x70017dfec8` | slot-2 clone: new `0x10`, vtable `0x700223dd90`, copies ctx from `+0x8` | I |
| `0x70017dff2c` | slot-2 clone: new `0x10`, vtable `0x700223ddd8`, copies ctx from `+0x8` | I |
| `0x70017dff94` | slot-2 clone: new `0x10`, vtable `0x700223de20`, copies ctx from `+0x8` | I |
| `0x70017dfff8` | slot-2 clone: new `0x10`, vtable `0x700223de68`, copies ctx from `+0x8` | I |
| `0x70017e0060` | slot-2 clone: new `0x10`, vtable `0x700223deb0`, copies ctx from `+0x8` | I |
| `0x70017e00c4` | slot-2 clone: new `0x10`, vtable `0x700223def8`, copies ctx from `+0x8` | I |
| `0x70017e012c` | slot-2 clone: new `0x10`, vtable `0x700223df40`, copies ctx from `+0x8` | I |
| `0x70017e0190` | slot-2 clone: new `0x10`, vtable `0x700223df88`, copies ctx from `+0x8` | I |
| `0x70017e01f8` | slot-2 clone: new `0x10`, vtable `0x700223dfd0`, copies ctx from `+0x8` | I |
| `0x70017e025c` | slot-2 clone: new `0x10`, vtable `0x700223e018`, copies ctx from `+0x8` | I |
| `0x70017e02c4` | slot-2 clone: new `0x10`, vtable `0x700223e060`, copies ctx from `+0x8` | I |
| `0x70017e0328` | slot-2 clone: new `0x10`, vtable `0x700223e0a8`, copies ctx from `+0x8` | I |
| `0x70017e0394` | slot-2 clone: new `0x10`, vtable `0x700223e0f0`, copies ctx from `+0x8` | I |
| `0x70017e03fc` | slot-2 clone: new `0x10`, vtable `0x700223e138`, copies ctx from `+0x8` | I |
| `0x70017e04b0` | copies descriptor-table fields into the object via `f_7000df1d30`, logs errors | I |
| `0x70017e1404` | slot-2 clone: new `0x10`, vtable `0x700223e180`, copies ctx from `+0x8` | I |
| `0x70017e146c` | slot-2 clone: new `0x10`, vtable `0x700223e1c8`, copies ctx from `+0x8` | I |
| `0x70017e14dc` | slot-2 clone: new `0x10`, vtable `0x700223e210`, copies ctx from `+0x8` | I |
| `0x70017e1544` | slot-2 clone: new `0x10`, vtable `0x700223e258`, copies ctx from `+0x8` | I |
| `0x70017e15b4` | slot-2 clone: new `0x10`, vtable `0x700223e2a0`, copies ctx from `+0x8` | I |
| `0x70017e161c` | slot-2 clone: new `0x10`, vtable `0x700223e2e8`, copies ctx from `+0x8` | I |
| `0x70017e168c` | slot-2 clone: new `0x10`, vtable `0x700223e330`, copies ctx from `+0x8` | I |
| `0x70017e16f4` | slot-2 clone: new `0x10`, vtable `0x700223e378`, copies ctx from `+0x8` | I |
| `0x70017e1764` | slot-2 clone: new `0x10`, vtable `0x700223e3c0`, copies ctx from `+0x8` | I |
| `0x70017e17cc` | slot-2 clone: new `0x10`, vtable `0x700223e408`, copies ctx from `+0x8` | I |
| `0x70017e183c` | slot-2 clone: new `0x10`, vtable `0x700223e450`, copies ctx from `+0x8` | I |
| `0x70017e18a4` | slot-2 clone: new `0x10`, vtable `0x700223e498`, copies ctx from `+0x8` | I |
| `0x70017e1914` | slot-2 clone: new `0x10`, vtable `0x700223e4e0`, copies ctx from `+0x8` | I |
| `0x70017e197c` | slot-2 clone: new `0x10`, vtable `0x700223e528`, copies ctx from `+0x8` | I |
| `0x70017e19ec` | slot-2 clone: new `0x10`, vtable `0x700223e570`, copies ctx from `+0x8` | I |
| `0x70017e1a54` | slot-2 clone: new `0x10`, vtable `0x700223e5b8`, copies ctx from `+0x8` | I |
| `0x70017e1ac4` | slot-2 clone: new `0x10`, vtable `0x700223e600`, copies ctx from `+0x8` | I |
| `0x70017e1b2c` | slot-2 clone: new `0x10`, vtable `0x700223e648`, copies ctx from `+0x8` | I |
| `0x70017e1b9c` | slot-2 clone: new `0x10`, vtable `0x700223e690`, copies ctx from `+0x8` | I |
| `0x70017e1c04` | slot-2 clone: new `0x10`, vtable `0x700223e6d8`, copies ctx from `+0x8` | I |
| `0x70017e1c74` | slot-2 clone: new `0x10`, vtable `0x700223e720`, copies ctx from `+0x8` | I |
| `0x70017e1cdc` | slot-2 clone: new `0x10`, vtable `0x700223e768`, copies ctx from `+0x8` | I |
| `0x70017e1d4c` | slot-2 clone: new `0x10`, vtable `0x700223e7b0`, copies ctx from `+0x8` | I |
| `0x70017e1db4` | slot-2 clone: new `0x10`, vtable `0x700223e7f8`, copies ctx from `+0x8` | I |
| `0x70017e1e24` | slot-2 clone: new `0x10`, vtable `0x700223e840`, copies ctx from `+0x8` | I |
| `0x70017e1e8c` | slot-2 clone: new `0x10`, vtable `0x700223e888`, copies ctx from `+0x8` | I |
| `0x70017e1efc` | slot-2 clone: new `0x10`, vtable `0x700223e8d0`, copies ctx from `+0x8` | I |
| `0x70017e1f64` | slot-2 clone: new `0x10`, vtable `0x700223e918`, copies ctx from `+0x8` | I |
| `0x70017e1fd4` | slot-2 clone: new `0x10`, vtable `0x700223e960`, copies ctx from `+0x8` | I |
| `0x70017e203c` | slot-2 clone: new `0x10`, vtable `0x700223e9a8`, copies ctx from `+0x8` | I |
| `0x70017e20ac` | slot-2 clone: new `0x10`, vtable `0x700223e9f0`, copies ctx from `+0x8` | I |
| `0x70017e2114` | slot-2 clone: new `0x10`, vtable `0x700223ea38`, copies ctx from `+0x8` | I |
| `0x70017e2650` | copies many fields, then calls `f_70017c14d8` and `f_70017c3134` | I |
| `0x70017e290c` | constructs the `+0x58` sub-object and clears `0x50` bytes at `+0x14c` | I |
| `0x70017e296c` | initialises the `+0x14c` record and sizes arrays via `f_70017c1448` | I |
| `0x70017e2ee0` | constructs sub-objects at `+0x27`, `+0x5a` and `+0x8e` | I |
| `0x70017e2fc8` | destroys sub-objects at +0 and `+0x168` via `f_70018668fc` | I |
| `0x70017e3250` | copies 4 fields through `f_7000df0`* after null/size guards, tails `f_70017e3090` | I |
| `0x70017e3328` | fills a `0xd8`-byte record with 0 and -1 sentinels | I |
| `0x70017e33a0` | fills a `0xd8`-byte record with 0 and -1 sentinels | I |
| `0x70017e3470` | copies descriptor-table fields via `f_7000df1d30`, opens a section with `f_7000df1d00` | I |
| `0x70017e3708` | initialises a `0x10`-byte record to -1 | I |
| `0x70017e3a00` | copies 7 fields through `f_7000df0`* after null and size guards | I |
| `0x70017e3b04` | initialises a `0x10`-byte record, -1 at +4 and `+0xc` | I |
| `0x70017e3b1c` | initialises a `0x10`-byte record, -1 at +4 and `+0xc` | I |
| `0x70017e3ca0` | loops 150 entries calling `f_70017cd218` at +0 step `0x10` | I |
| `0x70017e3cf0` | loops 150 entries calling `f_70017cd23c`, then `f_7000df0950` | I |
| `0x70017e3db0` | sets descriptor-table fields, reads them back via `f_7000df1b00` to verify | I |
| `0x70017e40e8` | initialises a 0xa-byte record: zero at +0, -1 at +2 | I |
| `0x70017e4170` | syncs descriptor fields: sets `f_7000df1d30`, reads `f_7000df1b00`, logs mismatches | I |
| `0x70017e4418` | clears `0xf0` bytes in 15 16-byte stores; two undecoded ops | I |
| `0x70017e4710` | copies struct fields including byte `+0x10`, then calls `f_700183fac0` | I |
| `0x70017e4990` | resets the `+0xb0` sub-object and sets sentinels at `+0x108`/`+0x10a` | I |
| `0x70017e49c4` | resets the `+0xb0` sub-object with a null arg, sets `+0x108` sentinel | I |
| `0x70017e49fc` | clears a `0x46`-byte record in 16-byte stores | I |
| `0x70017e4a18` | clears `0x46` bytes then hits two undecoded instructions | I |
| `0x70017e4fa0` | copies fields and the u16 at `+0x54` through `f_7000df0d20` | I |
| `0x70017e71e4` | clones a `0x10`-byte getter functor for field `+0x0` (32-bit, class `0x700223ea80`) | I |
| `0x70017e7248` | clones a `0x10`-byte setter functor for field `+0x0` (32-bit, class `0x700223eac8`) | I |
| `0x70017e72b0` | clones a `0x10`-byte getter functor for field `+0x4` (32-bit, class `0x700223eb10`) | I |
| `0x70017e7314` | clones a `0x10`-byte setter functor for field `+0x4` (32-bit, class `0x700223eb58`) | I |
| `0x70017e737c` | clones a `0x10`-byte getter functor for field `+0x8` (16-bit, class `0x700223eba0`) | I |
| `0x70017e73e0` | clones a `0x10`-byte setter functor for field `+0x8` (16-bit, class `0x700223ebe8`) | I |
| `0x70017e7448` | clones a `0x10`-byte getter functor for field `+0xa` (16-bit, class `0x700223ec30`) | I |
| `0x70017e74ac` | clones a `0x10`-byte setter functor for field `+0xa` (16-bit, class `0x700223ec78`) | I |
| `0x70017e7514` | clones a `0x10`-byte getter functor for field `+0xc` (16-bit, class `0x700223ecc0`) | I |
| `0x70017e7578` | clones a `0x10`-byte setter functor for field `+0xc` (16-bit, class `0x700223ed08`) | I |
| `0x70017e75e0` | clones a `0x10`-byte getter functor for field `+0xe` (16-bit, class `0x700223ed50`) | I |
| `0x70017e7644` | clones a `0x10`-byte setter functor for field `+0xe` (16-bit, class `0x700223ed98`) | I |
| `0x70017e76ac` | clones a `0x10`-byte getter functor for field `+0x10` (16-bit, class `0x700223ede0`) | I |
| `0x70017e7710` | clones a `0x10`-byte setter functor for field `+0x10` (16-bit, class `0x700223ee28`) | I |
| `0x70017e7778` | clones a `0x10`-byte getter functor for field `+0x12` (16-bit, class `0x700223ee70`) | I |
| `0x70017e77dc` | clones a `0x10`-byte setter functor for field `+0x12` (16-bit, class `0x700223eeb8`) | I |
| `0x70017e7844` | clones a `0x10`-byte getter functor for field `+0x14` (16-bit, class `0x700223ef00`) | I |
| `0x70017e78a8` | clones a `0x10`-byte setter functor for field `+0x14` (16-bit, class `0x700223ef48`) | I |
| `0x70017e7910` | clones a `0x10`-byte getter functor for field `+0x16` (16-bit, class `0x700223ef90`) | I |
| `0x70017e7974` | clones a `0x10`-byte setter functor for field `+0x16` (16-bit, class `0x700223efd8`) | I |
| `0x70017e79dc` | clones a `0x10`-byte getter functor for field `+0x18` (16-bit, class `0x700223f020`) | I |
| `0x70017e7a40` | clones a `0x10`-byte setter functor for field `+0x18` (16-bit, class `0x700223f068`) | I |
| `0x70017e7aa8` | clones a `0x10`-byte getter functor for field `+0x1a` (16-bit, class `0x700223f0b0`) | I |
| `0x70017e7b0c` | clones a `0x10`-byte setter functor for field `+0x1a` (16-bit, class `0x700223f0f8`) | I |
| `0x70017e7b74` | clones a `0x10`-byte getter functor for field `+0x1c` (16-bit, class `0x700223f140`) | I |
| `0x70017e7bd8` | clones a `0x10`-byte setter functor for field `+0x1c` (16-bit, class `0x700223f188`) | I |
| `0x70017e7c40` | clones a `0x10`-byte getter functor for field `+0x1e` (16-bit, class `0x700223f1d0`) | I |
| `0x70017e7ca4` | clones a `0x10`-byte setter functor for field `+0x1e` (16-bit, class `0x700223f218`) | I |
| `0x70017e7d0c` | clones a `0x10`-byte getter functor for field `+0x20` (16-bit, class `0x700223f260`) | I |
| `0x70017e7d70` | clones a `0x10`-byte setter functor for field `+0x20` (16-bit, class `0x700223f2a8`) | I |
| `0x70017e7dd8` | clones a `0x10`-byte getter functor for field `+0x22` (16-bit, class `0x700223f2f0`) | I |
| `0x70017e7e3c` | clones a `0x10`-byte setter functor for field `+0x22` (16-bit, class `0x700223f338`) | I |
| `0x70017e7ea4` | clones a `0x10`-byte getter functor for field `+0x24` (16-bit, class `0x700223f380`) | I |
| `0x70017e7f08` | clones a `0x10`-byte setter functor for field `+0x24` (16-bit, class `0x700223f3c8`) | I |
| `0x70017e7f70` | clones a `0x10`-byte getter functor for field `+0x26` (16-bit, class `0x700223f410`) | I |
| `0x70017e7fd4` | clones a `0x10`-byte setter functor for field `+0x26` (16-bit, class `0x700223f458`) | I |
| `0x70017e803c` | clones a `0x10`-byte getter functor for field `+0x28` (16-bit, class `0x700223f4a0`) | I |
| `0x70017e80a0` | clones a `0x10`-byte setter functor for field `+0x28` (16-bit, class `0x700223f4e8`) | I |
| `0x70017e8108` | clones a `0x10`-byte getter functor for field `+0x2a` (16-bit, class `0x700223f530`) | I |
| `0x70017e816c` | clones a `0x10`-byte setter functor for field `+0x2a` (16-bit, class `0x700223f578`) | I |
| `0x70017e81d4` | clones a `0x10`-byte getter functor for field `+0x2c` (16-bit, class `0x700223f5c0`) | I |
| `0x70017e8238` | clones a `0x10`-byte setter functor for field `+0x2c` (16-bit, class `0x700223f608`) | I |
| `0x70017e82a0` | clones a `0x10`-byte getter functor for field `+0x2e` (16-bit, class `0x700223f650`) | I |
| `0x70017e8304` | clones a `0x10`-byte setter functor for field `+0x2e` (16-bit, class `0x700223f698`) | I |
| `0x70017e836c` | clones a `0x10`-byte getter functor for field `+0x30` (16-bit, class `0x700223f6e0`) | I |
| `0x70017e83d0` | clones a `0x10`-byte setter functor for field `+0x30` (16-bit, class `0x700223f728`) | I |
| `0x70017e8438` | clones a `0x10`-byte getter functor for field `+0x32` (16-bit, class `0x700223f770`) | I |
| `0x70017e849c` | clones a `0x10`-byte setter functor for field `+0x32` (16-bit, class `0x700223f7b8`) | I |
| `0x70017e8504` | clones a `0x10`-byte getter functor for field `+0x34` (16-bit, class `0x700223f800`) | I |
| `0x70017e8568` | clones a `0x10`-byte setter functor for field `+0x34` (16-bit, class `0x700223f848`) | I |
| `0x70017e85d0` | clones a `0x10`-byte getter functor for field `+0x36` (16-bit, class `0x700223f890`) | I |
| `0x70017e8634` | clones a `0x10`-byte setter functor for field `+0x36` (16-bit, class `0x700223f8d8`) | I |
| `0x70017e869c` | clones a `0x10`-byte getter functor for field `+0x38` (16-bit, class `0x700223f920`) | I |
| `0x70017e8700` | clones a `0x10`-byte setter functor for field `+0x38` (16-bit, class `0x700223f968`) | I |
| `0x70017e8768` | clones a `0x10`-byte getter functor for field `+0x3a` (16-bit, class `0x700223f9b0`) | I |
| `0x70017e87cc` | clones a `0x10`-byte setter functor for field `+0x3a` (16-bit, class `0x700223f9f8`) | I |
| `0x70017e8834` | clones a `0x10`-byte getter functor for field `+0x3c` (16-bit, class `0x700223fa40`) | I |
| `0x70017e8898` | clones a `0x10`-byte setter functor for field `+0x3c` (16-bit, class `0x700223fa88`) | I |
| `0x70017e8900` | clones a `0x10`-byte getter functor for field `+0x3e` (16-bit, class `0x700223fad0`) | I |
| `0x70017e8964` | clones a `0x10`-byte setter functor for field `+0x3e` (16-bit, class `0x700223fb18`) | I |
| `0x70017e89cc` | clones a `0x10`-byte getter functor for field `+0x40` (16-bit, class `0x700223fb60`) | I |
| `0x70017e8a30` | clones a `0x10`-byte setter functor for field `+0x40` (16-bit, class `0x700223fba8`) | I |
| `0x70017e8a98` | clones a `0x10`-byte getter functor for field `+0x42` (16-bit, class `0x700223fbf0`) | I |
| `0x70017e8afc` | clones a `0x10`-byte setter functor for field `+0x42` (16-bit, class `0x700223fc38`) | I |
| `0x70017e8b64` | clones a `0x10`-byte getter functor for field `+0x44` (16-bit, class `0x700223fc80`) | I |
| `0x70017e8bc8` | clones a `0x10`-byte setter functor for field `+0x44` (16-bit, class `0x700223fcc8`) | I |
| `0x70017e8c30` | clones a `0x10`-byte getter functor for field `+0x46` (16-bit, class `0x700223fd10`) | I |
| `0x70017e8c94` | clones a `0x10`-byte setter functor for field `+0x46` (16-bit, class `0x700223fd58`) | I |
| `0x70017e8cfc` | clones a `0x10`-byte getter functor for field `+0x48` (16-bit, class `0x700223fda0`) | I |
| `0x70017e8d60` | clones a `0x10`-byte setter functor for field `+0x48` (16-bit, class `0x700223fde8`) | I |
| `0x70017e8dc8` | clones a `0x10`-byte getter functor for field `+0x4a` (16-bit, class `0x700223fe30`) | I |
| `0x70017e8e2c` | clones a `0x10`-byte setter functor for field `+0x4a` (16-bit, class `0x700223fe78`) | I |
| `0x70017e8e94` | clones a `0x10`-byte getter functor for field `+0x4c` (16-bit, class `0x700223fec0`) | I |
| `0x70017e8ef8` | clones a `0x10`-byte setter functor for field `+0x4c` (16-bit, class `0x700223ff08`) | I |
| `0x70017e8f60` | clones a `0x10`-byte getter functor for field `+0x4e` (16-bit, class `0x700223ff50`) | I |
| `0x70017e8fc4` | clones a `0x10`-byte setter functor for field `+0x4e` (16-bit, class `0x700223ff98`) | I |
| `0x70017e902c` | clones a `0x10`-byte getter functor for field `+0x50` (16-bit, class `0x700223ffe0`) | I |
| `0x70017e9090` | clones a `0x10`-byte setter functor for field `+0x50` (16-bit, class `0x7002240028`) | I |
| `0x70017e90f8` | clones a `0x10`-byte getter functor for field `+0x52` (16-bit, class `0x7002240070`) | I |
| `0x70017e915c` | clones a `0x10`-byte setter functor for field `+0x52` (16-bit, class `0x70022400b8`) | I |
| `0x70017e91c4` | clones a `0x10`-byte getter functor for field `+0x54` (16-bit, class `0x7002240100`) | I |
| `0x70017e9228` | news a `0x10`-byte accessor clone, class `0x7002240148`, no accessor op | I |
| `0x70017e9540` | boxes the member selected by key from an 8-entry table | I |
| `0x70017e9680` | zero-initialises a `0x2d`-byte record, bytes 41-43 set to -1 | I |
| `0x70017e96a4` | zero-initialises the same `0x2d` record, stores in other order | I |
| `0x70017e9950` | boxes the member selected by key from a 6-entry table | I |
| `0x70017e9c18` | destroys 61 38-byte slots from `+0x76`, then tail `f_70017e9e28` | I |
| `0x70017e9e28` | clears the `0x6d` header and all 61 38-byte element slots | I |
| `0x70017ea2d0` | boxes the member selected by key from a 7-entry table | I |
| `0x70017eab54` | boxes the member selected by key from an 80-entry table | I |
| `0x70017eae84` | zeroes a `0x60`-byte record: six 16-byte blocks plus `+0x5e` | I |
| `0x70017ef150` | clones a `0x10`-byte getter functor for field `+0x0` (16-bit, class `0x7002240190`) | I |
| `0x70017ef1b4` | clones a `0x10`-byte setter functor for field `+0x0` (16-bit, class `0x70022401d8`) | I |
| `0x70017ef21c` | clones a `0x10`-byte getter functor for field `+0x2` (16-bit, class `0x7002240220`) | I |
| `0x70017ef280` | clones a `0x10`-byte setter functor for field `+0x2` (16-bit, class `0x7002240268`) | I |
| `0x70017ef2e8` | clones a `0x10`-byte getter functor for field `+0x4` (16-bit, class `0x70022402b0`) | I |
| `0x70017ef34c` | clones a `0x10`-byte setter functor for field `+0x4` (16-bit, class `0x70022402f8`) | I |
| `0x70017ef3b4` | clones a `0x10`-byte getter functor for field `+0x6` (16-bit, class `0x7002240340`) | I |
| `0x70017ef418` | clones a `0x10`-byte setter functor for field `+0x6` (16-bit, class `0x7002240388`) | I |
| `0x70017ef480` | clones a `0x10`-byte getter functor for field `+0x8` (16-bit, class `0x70022403d0`) | I |
| `0x70017ef4e4` | clones a `0x10`-byte setter functor for field `+0x8` (16-bit, class `0x7002240418`) | I |
| `0x70017ef54c` | clones a `0x10`-byte getter functor for field `+0xa` (16-bit, class `0x7002240460`) | I |
| `0x70017ef5b0` | clones a `0x10`-byte setter functor for field `+0xa` (16-bit, class `0x70022404a8`) | I |
| `0x70017ef618` | clones a `0x10`-byte getter functor for field `+0xc` (16-bit, class `0x70022404f0`) | I |
| `0x70017ef67c` | clones a `0x10`-byte setter functor for field `+0xc` (16-bit, class `0x7002240538`) | I |
| `0x70017ef6e4` | clones a `0x10`-byte getter functor for field `+0xe` (16-bit, class `0x7002240580`) | I |
| `0x70017ef748` | clones a `0x10`-byte setter functor for field `+0xe` (16-bit, class `0x70022405c8`) | I |
| `0x70017ef7b0` | clones a `0x10`-byte getter functor for field `+0x10` (16-bit, class `0x7002240610`) | I |
| `0x70017ef814` | clones a `0x10`-byte setter functor for field `+0x10` (16-bit, class `0x7002240658`) | I |
| `0x70017ef87c` | clones a `0x10`-byte getter functor for field `+0x12` (16-bit, class `0x70022406a0`) | I |
| `0x70017ef8e0` | clones a `0x10`-byte setter functor for field `+0x12` (16-bit, class `0x70022406e8`) | I |
| `0x70017ef948` | clones a `0x10`-byte getter functor for field `+0x14` (16-bit, class `0x7002240730`) | I |
| `0x70017ef9ac` | clones a `0x10`-byte setter functor for field `+0x14` (16-bit, class `0x7002240778`) | I |
| `0x70017efa14` | clones a `0x10`-byte getter functor for field `+0x16` (16-bit, class `0x70022407c0`) | I |
| `0x70017efa78` | clones a `0x10`-byte setter functor for field `+0x16` (16-bit, class `0x7002240808`) | I |
| `0x70017efae0` | clones a `0x10`-byte getter functor for field `+0x18` (16-bit, class `0x7002240850`) | I |
| `0x70017efb44` | clones a `0x10`-byte setter functor for field `+0x18` (16-bit, class `0x7002240898`) | I |
| `0x70017efbac` | clones a `0x10`-byte getter functor for field `+0x1a` (16-bit, class `0x70022408e0`) | I |
| `0x70017efc10` | clones a `0x10`-byte setter functor for field `+0x1a` (16-bit, class `0x7002240928`) | I |
| `0x70017efc78` | clones a `0x10`-byte getter functor for field `+0x1c` (16-bit, class `0x7002240970`) | I |
| `0x70017efcdc` | clones a `0x10`-byte setter functor for field `+0x1c` (16-bit, class `0x70022409b8`) | I |
| `0x70017efd44` | clones a `0x10`-byte getter functor for field `+0x1e` (16-bit, class `0x7002240a00`) | I |
| `0x70017efda8` | clones a `0x10`-byte setter functor for field `+0x1e` (16-bit, class `0x7002240a48`) | I |
| `0x70017efe10` | clones a `0x10`-byte getter functor for field `+0x20` (16-bit, class `0x7002240a90`) | I |
| `0x70017efe74` | clones a `0x10`-byte setter functor for field `+0x20` (16-bit, class `0x7002240ad8`) | I |
| `0x70017efedc` | clones a `0x10`-byte getter functor for field `+0x22` (16-bit, class `0x7002240b20`) | I |
| `0x70017eff40` | clones a `0x10`-byte setter functor for field `+0x22` (16-bit, class `0x7002240b68`) | I |
| `0x70017effa8` | clones a `0x10`-byte getter functor for field `+0x24` (16-bit, class `0x7002240bb0`) | I |
| `0x70017f000c` | clones a `0x10`-byte setter functor for field `+0x24` (16-bit, class `0x7002240bf8`) | I |
| `0x70017f0074` | clones a `0x10`-byte getter functor for field `+0x26` (16-bit, class `0x7002240c40`) | I |
| `0x70017f00d8` | clones a `0x10`-byte setter functor for field `+0x26` (16-bit, class `0x7002240c88`) | I |
| `0x70017f0140` | clones a `0x10`-byte getter functor for field `+0x28` (16-bit, class `0x7002240cd0`) | I |
| `0x70017f01a4` | clones a `0x10`-byte setter functor for field `+0x28` (16-bit, class `0x7002240d18`) | I |
| `0x70017f020c` | clones a `0x10`-byte getter functor for field `+0x2a` (16-bit, class `0x7002240d60`) | I |
| `0x70017f0270` | clones a `0x10`-byte setter functor for field `+0x2a` (16-bit, class `0x7002240da8`) | I |
| `0x70017f02d8` | clones a `0x10`-byte getter functor for field `+0x2c` (8-bit, class `0x7002240df0`) | I |
| `0x70017f033c` | clones a `0x10`-byte setter functor for field `+0x2c` (8-bit, class `0x7002240e38`) | I |
| `0x70017f03a4` | clones a `0x10`-byte getter functor for field `+0x2d` (8-bit, class `0x7002240e80`) | I |
| `0x70017f0408` | clones a `0x10`-byte setter functor for field `+0x2d` (8-bit, class `0x7002240ec8`) | I |
| `0x70017f0470` | clones a `0x10`-byte getter functor for field `+0x2e` (8-bit, class `0x7002240f10`) | I |
| `0x70017f04d4` | clones a `0x10`-byte setter functor for field `+0x2e` (8-bit, class `0x7002240f58`) | I |
| `0x70017f053c` | clones a `0x10`-byte getter functor for field `+0x2f` (8-bit, class `0x7002240fa0`) | I |
| `0x70017f05a0` | clones a `0x10`-byte setter functor for field `+0x2f` (8-bit, class `0x7002240fe8`) | I |
| `0x70017f0608` | clones a `0x10`-byte getter functor for field `+0x30` (8-bit, class `0x7002241030`) | I |
| `0x70017f066c` | clones a `0x10`-byte setter functor for field `+0x30` (8-bit, class `0x7002241078`) | I |
| `0x70017f06d4` | clones a `0x10`-byte getter functor for field `+0x31` (8-bit, class `0x70022410c0`) | I |
| `0x70017f0738` | clones a `0x10`-byte setter functor for field `+0x31` (8-bit, class `0x7002241108`) | I |
| `0x70017f07a0` | clones a `0x10`-byte getter functor for field `+0x32` (8-bit, class `0x7002241150`) | I |
| `0x70017f0804` | clones a `0x10`-byte setter functor for field `+0x32` (8-bit, class `0x7002241198`) | I |
| `0x70017f086c` | clones a `0x10`-byte getter functor for field `+0x33` (8-bit, class `0x70022411e0`) | I |
| `0x70017f08d0` | clones a `0x10`-byte setter functor for field `+0x33` (8-bit, class `0x7002241228`) | I |
| `0x70017f0938` | clones a `0x10`-byte getter functor for field `+0x34` (8-bit, class `0x7002241270`) | I |
| `0x70017f099c` | clones a `0x10`-byte setter functor for field `+0x34` (8-bit, class `0x70022412b8`) | I |
| `0x70017f0a04` | clones a `0x10`-byte getter functor for field `+0x35` (8-bit, class `0x7002241300`) | I |
| `0x70017f0a68` | clones a `0x10`-byte setter functor for field `+0x35` (8-bit, class `0x7002241348`) | I |
| `0x70017f0ad0` | clones a `0x10`-byte getter functor for field `+0x36` (8-bit, class `0x7002241390`) | I |
| `0x70017f0b34` | clones a `0x10`-byte setter functor for field `+0x36` (8-bit, class `0x70022413d8`) | I |
| `0x70017f0b9c` | clones a `0x10`-byte getter functor for field `+0x37` (8-bit, class `0x7002241420`) | I |
| `0x70017f0c00` | clones a `0x10`-byte setter functor for field `+0x37` (8-bit, class `0x7002241468`) | I |
| `0x70017f0c68` | clones a `0x10`-byte getter functor for field `+0x38` (8-bit, class `0x70022414b0`) | I |
| `0x70017f0ccc` | clones a `0x10`-byte setter functor for field `+0x38` (8-bit, class `0x70022414f8`) | I |
| `0x70017f0d34` | clones a `0x10`-byte getter functor for field `+0x39` (8-bit, class `0x7002241540`) | I |
| `0x70017f0d98` | clones a `0x10`-byte setter functor for field `+0x39` (8-bit, class `0x7002241588`) | I |
| `0x70017f0e00` | clones a `0x10`-byte getter functor for field `+0x3a` (8-bit, class `0x70022415d0`) | I |
| `0x70017f0e64` | clones a `0x10`-byte setter functor for field `+0x3a` (8-bit, class `0x7002241618`) | I |
| `0x70017f0ecc` | clones a `0x10`-byte getter functor for field `+0x3b` (8-bit, class `0x7002241660`) | I |
| `0x70017f0f30` | clones a `0x10`-byte setter functor for field `+0x3b` (8-bit, class `0x70022416a8`) | I |
| `0x70017f0f98` | clones a `0x10`-byte getter functor for field `+0x3c` (8-bit, class `0x70022416f0`) | I |
| `0x70017f0ffc` | clones a `0x10`-byte setter functor for field `+0x3c` (8-bit, class `0x7002241738`) | I |
| `0x70017f1064` | clones a `0x10`-byte getter functor for field `+0x3d` (8-bit, class `0x7002241780`) | I |
| `0x70017f10c8` | clones a `0x10`-byte setter functor for field `+0x3d` (8-bit, class `0x70022417c8`) | I |
| `0x70017f1130` | clones a `0x10`-byte getter functor for field `+0x3e` (8-bit, class `0x7002241810`) | I |
| `0x70017f1194` | clones a `0x10`-byte setter functor for field `+0x3e` (8-bit, class `0x7002241858`) | I |
| `0x70017f11fc` | clones a `0x10`-byte getter functor for field `+0x3f` (8-bit, class `0x70022418a0`) | I |
| `0x70017f1260` | clones a `0x10`-byte setter functor for field `+0x3f` (8-bit, class `0x70022418e8`) | I |
| `0x70017f12c8` | clones a `0x10`-byte getter functor for field `+0x40` (8-bit, class `0x7002241930`) | I |
| `0x70017f132c` | clones a `0x10`-byte setter functor for field `+0x40` (8-bit, class `0x7002241978`) | I |
| `0x70017f1394` | clones a `0x10`-byte getter functor for field `+0x41` (8-bit, class `0x70022419c0`) | I |
| `0x70017f13f8` | clones a `0x10`-byte setter functor for field `+0x41` (8-bit, class `0x7002241a08`) | I |
| `0x70017f1460` | clones a `0x10`-byte getter functor for field `+0x42` (8-bit, class `0x7002241a50`) | I |
| `0x70017f14c4` | clones a `0x10`-byte setter functor for field `+0x42` (8-bit, class `0x7002241a98`) | I |
| `0x70017f152c` | clones a `0x10`-byte getter functor for field `+0x43` (8-bit, class `0x7002241ae0`) | I |
| `0x70017f1590` | clones a `0x10`-byte setter functor for field `+0x43` (8-bit, class `0x7002241b28`) | I |
| `0x70017f15f8` | clones a `0x10`-byte getter functor for field `+0x44` (8-bit, class `0x7002241b70`) | I |
| `0x70017f165c` | clones a `0x10`-byte setter functor for field `+0x44` (8-bit, class `0x7002241bb8`) | I |
| `0x70017f16c4` | clones a `0x10`-byte getter functor for field `+0x45` (8-bit, class `0x7002241c00`) | I |
| `0x70017f1728` | clones a `0x10`-byte setter functor for field `+0x45` (8-bit, class `0x7002241c48`) | I |
| `0x70017f1790` | clones a `0x10`-byte getter functor for field `+0x46` (8-bit, class `0x7002241c90`) | I |
| `0x70017f17f4` | clones a `0x10`-byte setter functor for field `+0x46` (8-bit, class `0x7002241cd8`) | I |
| `0x70017f185c` | clones a `0x10`-byte getter functor for field `+0x47` (8-bit, class `0x7002241d20`) | I |
| `0x70017f18c0` | clones a `0x10`-byte setter functor for field `+0x47` (8-bit, class `0x7002241d68`) | I |
| `0x70017f1928` | clones a `0x10`-byte getter functor for field `+0x48` (8-bit, class `0x7002241db0`) | I |
| `0x70017f198c` | clones a `0x10`-byte setter functor for field `+0x48` (8-bit, class `0x7002241df8`) | I |
| `0x70017f19f4` | clones a `0x10`-byte getter functor for field `+0x49` (8-bit, class `0x7002241e40`) | I |
| `0x70017f1a58` | clones a `0x10`-byte setter functor for field `+0x49` (8-bit, class `0x7002241e88`) | I |
| `0x70017f1ac0` | clones a `0x10`-byte getter functor for field `+0x4a` (8-bit, class `0x7002241ed0`) | I |
| `0x70017f1b24` | clones a `0x10`-byte setter functor for field `+0x4a` (8-bit, class `0x7002241f18`) | I |
| `0x70017f1b8c` | clones a `0x10`-byte getter functor for field `+0x4b` (8-bit, class `0x7002241f60`) | I |
| `0x70017f1bf0` | clones a `0x10`-byte setter functor for field `+0x4b` (8-bit, class `0x7002241fa8`) | I |
| `0x70017f1c58` | clones a `0x10`-byte getter functor for field `+0x4c` (8-bit, class `0x7002241ff0`) | I |
| `0x70017f1cbc` | allocates `0x10`-byte adapter for byte `+0x4c` setter (vptr `0x7002242038`) | I |
| `0x70017f1d24` | allocates `0x10`-byte adapter for byte `+0x4d` getter (vptr `0x7002242080`) | I |
| `0x70017f1d88` | allocates `0x10`-byte adapter for byte `+0x4d` setter (vptr `0x70022420c8`) | I |
| `0x70017f1df0` | allocates `0x10`-byte adapter for byte `+0x4e` getter (vptr `0x7002242110`) | I |
| `0x70017f1e54` | allocates `0x10`-byte adapter for byte `+0x4e` setter (vptr `0x7002242158`) | I |
| `0x70017f1ebc` | allocates `0x10`-byte adapter for byte `+0x4f` getter (vptr `0x70022421a0`) | I |
| `0x70017f1f20` | allocates `0x10`-byte adapter for byte `+0x4f` setter (vptr `0x70022421e8`) | I |
| `0x70017f1f88` | allocates `0x10`-byte adapter for byte `+0x50` getter (vptr `0x7002242230`) | I |
| `0x70017f1fec` | allocates `0x10`-byte adapter for byte `+0x50` setter (vptr `0x7002242278`) | I |
| `0x70017f2054` | allocates `0x10`-byte adapter for byte `+0x51` getter (vptr `0x70022422c0`) | I |
| `0x70017f20b8` | allocates `0x10`-byte adapter for byte `+0x51` setter (vptr `0x7002242308`) | I |
| `0x70017f2120` | allocates `0x10`-byte adapter for byte `+0x52` getter (vptr `0x7002242350`) | I |
| `0x70017f2184` | allocates `0x10`-byte adapter for byte `+0x52` setter (vptr `0x7002242398`) | I |
| `0x70017f21ec` | allocates `0x10`-byte adapter for byte `+0x53` getter (vptr `0x70022423e0`) | I |
| `0x70017f2250` | allocates `0x10`-byte adapter for byte `+0x53` setter (vptr `0x7002242428`) | I |
| `0x70017f22b8` | allocates `0x10`-byte adapter for byte `+0x54` getter (vptr `0x7002242470`) | I |
| `0x70017f231c` | allocates `0x10`-byte adapter for byte `+0x54` setter (vptr `0x70022424b8`) | I |
| `0x70017f2384` | allocates `0x10`-byte adapter for byte `+0x55` getter (vptr `0x7002242500`) | I |
| `0x70017f23e8` | allocates `0x10`-byte adapter for byte `+0x55` setter (vptr `0x7002242548`) | I |
| `0x70017f2450` | allocates `0x10`-byte adapter for byte `+0x56` getter (vptr `0x7002242590`) | I |
| `0x70017f24b4` | allocates `0x10`-byte adapter for byte `+0x56` setter (vptr `0x70022425d8`) | I |
| `0x70017f251c` | allocates `0x10`-byte adapter for byte `+0x57` getter (vptr `0x7002242620`) | I |
| `0x70017f2580` | allocates `0x10`-byte adapter for byte `+0x57` setter (vptr `0x7002242668`) | I |
| `0x70017f25e8` | allocates `0x10`-byte adapter for byte `+0x58` getter (vptr `0x70022426b0`) | I |
| `0x70017f264c` | allocates `0x10`-byte adapter for byte `+0x58` setter (vptr `0x70022426f8`) | I |
| `0x70017f26b4` | allocates `0x10`-byte adapter for byte `+0x59` getter (vptr `0x7002242740`) | I |
| `0x70017f2718` | allocates `0x10`-byte adapter for byte `+0x59` setter (vptr `0x7002242788`) | I |
| `0x70017f2780` | allocates `0x10`-byte adapter for byte `+0x5a` getter (vptr `0x70022427d0`) | I |
| `0x70017f27e4` | allocates `0x10`-byte adapter for byte `+0x5a` setter (vptr `0x7002242818`) | I |
| `0x70017f284c` | allocates `0x10`-byte adapter for byte `+0x5b` getter (vptr `0x7002242860`) | I |
| `0x70017f28b0` | allocates `0x10`-byte adapter for byte `+0x5b` setter (vptr `0x70022428a8`) | I |
| `0x70017f2918` | allocates `0x10`-byte adapter for byte `+0x5c` getter (vptr `0x70022428f0`) | I |
| `0x70017f297c` | allocates `0x10`-byte adapter for byte `+0x5c` setter (vptr `0x7002242938`) | I |
| `0x70017f29e4` | allocates `0x10`-byte adapter for byte `+0x5d` getter (vptr `0x7002242980`) | I |
| `0x70017f2a48` | allocates `0x10`-byte adapter for byte `+0x5d` setter (vptr `0x70022429c8`) | I |
| `0x70017f2ab0` | allocates `0x10`-byte adapter for byte `+0x5e` getter (vptr `0x7002242a10`) | I |
| `0x70017f2b14` | allocates `0x10`-byte adapter for byte `+0x5e` setter (vptr `0x7002242a58`) | I |
| `0x70017f2b7c` | allocates `0x10`-byte adapter for byte `+0x5f` getter (vptr `0x7002242aa0`) | I |
| `0x70017f2be0` | allocates `0x10`-byte adapter for byte `+0x5f` setter (vptr `0x7002242ae8`) | I |
| `0x70017f2c48` | allocates `0x10`-byte adapter for byte `+0x60` getter (vptr `0x7002242b30`) | I |
| `0x70017f2cac` | allocates `0x10`-byte adapter for byte `+0x60` setter (vptr `0x7002242b78`) | I |
| `0x70017f2d14` | allocates `0x10`-byte adapter for byte `+0x61` getter (vptr `0x7002242bc0`) | I |
| `0x70017f2d78` | allocates `0x10`-byte adapter for byte `+0x61` setter (vptr `0x7002242c08`) | I |
| `0x70017f2de0` | allocates `0x10`-byte adapter for byte `+0x62` getter (vptr `0x7002242c50`) | I |
| `0x70017f2e44` | allocates `0x10`-byte adapter for byte `+0x62` setter (vptr `0x7002242c98`) | I |
| `0x70017f2eac` | allocates `0x10`-byte adapter for byte `+0x63` getter (vptr `0x7002242ce0`) | I |
| `0x70017f2f10` | allocates `0x10`-byte adapter for byte `+0x63` setter (vptr `0x7002242d28`) | I |
| `0x70017f2f78` | allocates `0x10`-byte adapter for byte `+0x64` getter (vptr `0x7002242d70`) | I |
| `0x70017f2fdc` | allocates `0x10`-byte adapter for byte `+0x64` setter (vptr `0x7002242db8`) | I |
| `0x70017f3044` | allocates `0x10`-byte adapter for byte `+0x65` getter (vptr `0x7002242e00`) | I |
| `0x70017f30a8` | allocates `0x10`-byte adapter binding vptr `0x7002242e48` to subject *(this+8) | I |
| `0x70017f3390` | switches on a 7-entry key lookup, calling typed field handlers `f_7000df0d00`/df0ce0 | I |
| `0x70017f3a50` | allocates `0x10`-byte adapter for halfword `+0x0` getter (vptr `0x7002242e90`) | I |
| `0x70017f3ab4` | allocates `0x10`-byte adapter for halfword `+0x0` setter (vptr `0x7002242ed8`) | I |
| `0x70017f3b1c` | allocates `0x10`-byte adapter for halfword `+0x2` getter (vptr `0x7002242f20`) | I |
| `0x70017f3b80` | allocates `0x10`-byte adapter for halfword `+0x2` setter (vptr `0x7002242f68`) | I |
| `0x70017f3be8` | allocates `0x10`-byte adapter for halfword `+0x4` getter (vptr `0x7002242fb0`) | I |
| `0x70017f3c4c` | allocates `0x10`-byte adapter for halfword `+0x4` setter (vptr `0x7002242ff8`) | I |
| `0x70017f3cb4` | allocates `0x10`-byte adapter for halfword `+0x6` getter (vptr `0x7002243040`) | I |
| `0x70017f3d18` | allocates `0x10`-byte adapter for halfword `+0x6` setter (vptr `0x7002243088`) | I |
| `0x70017f3d84` | allocates `0x10`-byte adapter for halfword `+0x8` getter (vptr `0x70022430d0`) | I |
| `0x70017f3dec` | allocates `0x10`-byte adapter for halfword `+0x8` setter (vptr `0x7002243118`) | I |
| `0x70017f3e54` | allocates `0x10`-byte adapter for byte `+0xa` getter (vptr `0x7002243160`) | I |
| `0x70017f3eb8` | allocates `0x10`-byte adapter for byte `+0xa` setter (vptr `0x70022431a8`) | I |
| `0x70017f3f20` | allocates `0x10`-byte adapter for byte `+0xb` getter (vptr `0x70022431f0`) | I |
| `0x70017f3f84` | allocates `0x10`-byte adapter binding vptr `0x7002243238` to subject *(this+8) | I |
| `0x70017f4680` | walks `0x20`-byte records formatting a summary, puts warnings on mismatch | C |
| `0x70017f4938` | zero-fills `0x1e`-byte record and stamps -1 id fields | I |
| `0x70017f4954` | constructs record with `0xff060200` header and id from `0x7001ddd4c8` | I |
| `0x70017f4c18` | switches on a 67-entry key lookup, calling typed field handlers | I |
| `0x70017f4f00` | zero-initialises `0x50`-byte record, -1 at `+0x48` and `+0x4c` | I |
| `0x70017f4f24` | constructs record: `0xff060200` at `+0x48`, packed defaults at `+0x10` | I |
| `0x70017f7434` | allocates `0x10`-byte adapter for byte `+0x24` getter (vptr `0x7002243280`) | I |
| `0x70017f7498` | allocates `0x10`-byte adapter for byte `+0x24` setter (vptr `0x70022432c8`) | I |
| `0x70017f7500` | allocates `0x10`-byte adapter for byte `+0x25` getter (vptr `0x7002243310`) | I |
| `0x70017f7564` | allocates `0x10`-byte adapter for byte `+0x25` setter (vptr `0x7002243358`) | I |
| `0x70017f75cc` | allocates `0x10`-byte adapter for byte `+0x26` getter (vptr `0x70022433a0`) | I |
| `0x70017f7630` | allocates `0x10`-byte adapter for byte `+0x26` setter (vptr `0x70022433e8`) | I |
| `0x70017f7698` | allocates `0x10`-byte adapter for byte `+0x27` getter (vptr `0x7002243430`) | I |
| `0x70017f76fc` | allocates `0x10`-byte adapter for byte `+0x27` setter (vptr `0x7002243478`) | I |
| `0x70017f7764` | allocates `0x10`-byte adapter for byte `+0x0` getter (vptr `0x70022434c0`) | I |
| `0x70017f77c8` | allocates `0x10`-byte adapter for byte `+0x0` setter (vptr `0x7002243508`) | I |
| `0x70017f7830` | allocates `0x10`-byte adapter for byte `+0x1` getter (vptr `0x7002243550`) | I |
| `0x70017f7894` | allocates `0x10`-byte adapter for byte `+0x1` setter (vptr `0x7002243598`) | I |
| `0x70017f78fc` | allocates `0x10`-byte adapter for byte `+0x2` getter (vptr `0x70022435e0`) | I |
| `0x70017f7960` | allocates `0x10`-byte adapter for byte `+0x2` setter (vptr `0x7002243628`) | I |
| `0x70017f79c8` | allocates `0x10`-byte adapter for byte `+0x3` getter (vptr `0x7002243670`) | I |
| `0x70017f7a2c` | allocates `0x10`-byte adapter for byte `+0x3` setter (vptr `0x70022436b8`) | I |
| `0x70017f7a94` | allocates `0x10`-byte adapter for byte `+0x4` getter (vptr `0x7002243700`) | I |
| `0x70017f7af8` | allocates `0x10`-byte adapter for byte `+0x4` setter (vptr `0x7002243748`) | I |
| `0x70017f7b60` | allocates `0x10`-byte adapter for byte `+0x5` getter (vptr `0x7002243790`) | I |
| `0x70017f7bc4` | allocates `0x10`-byte adapter for byte `+0x5` setter (vptr `0x70022437d8`) | I |
| `0x70017f7c2c` | allocates `0x10`-byte adapter for byte `+0x6` getter (vptr `0x7002243820`) | I |
| `0x70017f7c90` | allocates `0x10`-byte adapter for byte `+0x6` setter (vptr `0x7002243868`) | I |
| `0x70017f7cf8` | allocates `0x10`-byte adapter for byte `+0x7` getter (vptr `0x70022438b0`) | I |
| `0x70017f7d5c` | allocates `0x10`-byte adapter for byte `+0x7` setter (vptr `0x70022438f8`) | I |
| `0x70017f7dc4` | allocates `0x10`-byte adapter for byte `+0x8` getter (vptr `0x7002243940`) | I |
| `0x70017f7e28` | allocates `0x10`-byte adapter for byte `+0x8` setter (vptr `0x7002243988`) | I |
| `0x70017f7e90` | allocates `0x10`-byte adapter for byte `+0x9` getter (vptr `0x70022439d0`) | I |
| `0x70017f7ef4` | allocates `0x10`-byte adapter for byte `+0x9` setter (vptr `0x7002243a18`) | I |
| `0x70017f7f5c` | allocates `0x10`-byte adapter for byte `+0xa` getter (vptr `0x7002243a60`) | I |
| `0x70017f7fc0` | allocates `0x10`-byte adapter for byte `+0xa` setter (vptr `0x7002243aa8`) | I |
| `0x70017f8028` | allocates `0x10`-byte adapter for byte `+0xb` getter (vptr `0x7002243af0`) | I |
| `0x70017f808c` | allocates `0x10`-byte adapter for byte `+0xb` setter (vptr `0x7002243b38`) | I |
| `0x70017f80f4` | allocates `0x10`-byte adapter for byte `+0xc` getter (vptr `0x7002243b80`) | I |
| `0x70017f8158` | allocates `0x10`-byte adapter for byte `+0xc` setter (vptr `0x7002243bc8`) | I |
| `0x70017f81c0` | allocates `0x10`-byte adapter for byte `+0xd` getter (vptr `0x7002243c10`) | I |
| `0x70017f8224` | allocates `0x10`-byte adapter for byte `+0xd` setter (vptr `0x7002243c58`) | I |
| `0x70017f828c` | allocates `0x10`-byte adapter for byte `+0xe` getter (vptr `0x7002243ca0`) | I |
| `0x70017f82f0` | allocates `0x10`-byte adapter for byte `+0xe` setter (vptr `0x7002243ce8`) | I |
| `0x70017f8358` | allocates `0x10`-byte adapter for byte `+0xf` getter (vptr `0x7002243d30`) | I |
| `0x70017f83bc` | allocates `0x10`-byte adapter for byte `+0xf` setter (vptr `0x7002243d78`) | I |
| `0x70017f8424` | allocates `0x10`-byte adapter for byte `+0x10` getter (vptr `0x7002243dc0`) | I |
| `0x70017f8488` | allocates `0x10`-byte adapter for byte `+0x10` setter (vptr `0x7002243e08`) | I |
| `0x70017f84f0` | allocates `0x10`-byte adapter for byte `+0x11` getter (vptr `0x7002243e50`) | I |
| `0x70017f8554` | allocates `0x10`-byte adapter for byte `+0x11` setter (vptr `0x7002243e98`) | I |
| `0x70017f85bc` | allocates `0x10`-byte adapter for byte `+0x12` getter (vptr `0x7002243ee0`) | I |
| `0x70017f8620` | allocates `0x10`-byte adapter for byte `+0x12` setter (vptr `0x7002243f28`) | I |
| `0x70017f8688` | allocates `0x10`-byte adapter for byte `+0x13` getter (vptr `0x7002243f70`) | I |
| `0x70017f86ec` | allocates `0x10`-byte adapter for byte `+0x13` setter (vptr `0x7002243fb8`) | I |
| `0x70017f8754` | allocates `0x10`-byte adapter for byte `+0x14` getter (vptr `0x7002244000`) | I |
| `0x70017f87b8` | allocates `0x10`-byte adapter for byte `+0x14` setter (vptr `0x7002244048`) | I |
| `0x70017f8820` | allocates `0x10`-byte adapter for byte `+0x15` getter (vptr `0x7002244090`) | I |
| `0x70017f8884` | allocates `0x10`-byte adapter for byte `+0x15` setter (vptr `0x70022440d8`) | I |
| `0x70017f88ec` | allocates `0x10`-byte adapter for byte `+0x16` getter (vptr `0x7002244120`) | I |
| `0x70017f8950` | allocates `0x10`-byte adapter for byte `+0x16` setter (vptr `0x7002244168`) | I |
| `0x70017f89b8` | allocates `0x10`-byte adapter for byte `+0x17` getter (vptr `0x70022441b0`) | I |
| `0x70017f8a1c` | allocates `0x10`-byte adapter for byte `+0x17` setter (vptr `0x70022441f8`) | I |
| `0x70017f8a84` | allocates `0x10`-byte adapter for packed field `+0x18` getter (vptr `0x7002244240`) | I |
| `0x70017f8aec` | allocates `0x10`-byte adapter for packed field `+0x18` setter (vptr `0x7002244288`) | I |
| `0x70017f8b5c` | allocates `0x10`-byte adapter for packed field `+0x18` getter (vptr `0x70022442d0`) | I |
| `0x70017f8bc4` | allocates `0x10`-byte adapter for packed field `+0x18` setter (vptr `0x7002244318`) | I |
| `0x70017f8c3c` | allocates `0x10`-byte adapter for packed field `+0x18` getter (vptr `0x7002244360`) | I |
| `0x70017f8ca4` | allocates `0x10`-byte adapter for packed field `+0x18` setter (vptr `0x70022443a8`) | I |
| `0x70017f8d1c` | allocates `0x10`-byte adapter for packed field `+0x18` getter (vptr `0x70022443f0`) | I |
| `0x70017f8d84` | allocates `0x10`-byte adapter for packed field `+0x18` setter (vptr `0x7002244438`) | I |
| `0x70017f8dfc` | allocates `0x10`-byte adapter for packed field `+0x18` getter (vptr `0x7002244480`) | I |
| `0x70017f8e64` | allocates `0x10`-byte adapter for packed field `+0x18` setter (vptr `0x70022444c8`) | I |
| `0x70017f8edc` | allocates `0x10`-byte adapter for packed field `+0x18` getter (vptr `0x7002244510`) | I |
| `0x70017f8f44` | allocates `0x10`-byte adapter for packed field `+0x18` setter (vptr `0x7002244558`) | I |
| `0x70017f8fbc` | allocates `0x10`-byte adapter for packed field `+0x1c` getter (vptr `0x70022445a0`) | I |
| `0x70017f9024` | allocates `0x10`-byte adapter for packed field `+0x18` setter (vptr `0x70022445e8`) | I |
| `0x70017f9098` | allocates `0x10`-byte adapter for packed field `+0x18` getter (vptr `0x7002244630`) | I |
| `0x70017f9100` | allocates `0x10`-byte adapter for packed field `+0x18` setter (vptr `0x7002244678`) | I |
| `0x70017f9174` | allocates `0x10`-byte adapter for packed field `+0x18` getter (vptr `0x70022446c0`) | I |
| `0x70017f91dc` | allocates `0x10`-byte adapter for packed field `+0x18` setter (vptr `0x7002244708`) | I |
| `0x70017f9250` | allocates `0x10`-byte adapter for packed field `+0x18` getter (vptr `0x7002244750`) | I |
| `0x70017f92b8` | allocates `0x10`-byte adapter for packed field `+0x18` setter (vptr `0x7002244798`) | I |
| `0x70017f932c` | allocates `0x10`-byte adapter for packed field `+0x18` getter (vptr `0x70022447e0`) | I |
| `0x70017f9394` | allocates `0x10`-byte adapter for packed field `+0x18` setter (vptr `0x7002244828`) | I |
| `0x70017f9408` | allocates `0x10`-byte adapter for packed field `+0x18` getter (vptr `0x7002244870`) | I |
| `0x70017f9470` | allocates `0x10`-byte adapter for packed field `+0x18` setter (vptr `0x70022448b8`) | I |
| `0x70017f94e4` | allocates `0x10`-byte adapter for packed field `+0x20` getter (vptr `0x7002244900`) | I |
| `0x70017f954c` | allocates `0x10`-byte adapter for packed field `+0x20` setter (vptr `0x7002244948`) | I |
| `0x70017f95bc` | allocates `0x10`-byte adapter for packed field `+0x20` getter (vptr `0x7002244990`) | I |
| `0x70017f9624` | allocates `0x10`-byte adapter for packed field `+0x20` setter (vptr `0x70022449d8`) | I |
| `0x70017f9694` | allocates `0x10`-byte adapter for packed field `+0x20` getter (vptr `0x7002244a20`) | I |
| `0x70017f96fc` | allocates `0x10`-byte adapter for packed field `+0x20` setter (vptr `0x7002244a68`) | I |
| `0x70017f976c` | allocates `0x10`-byte adapter for packed field `+0x20` getter (vptr `0x7002244ab0`) | I |
| `0x70017f97d4` | allocates `0x10`-byte adapter for packed field `+0x20` setter (vptr `0x7002244af8`) | I |
| `0x70017f9844` | allocates `0x10`-byte adapter for packed field `+0x20` getter (vptr `0x7002244b40`) | I |
| `0x70017f98ac` | allocates `0x10`-byte adapter for packed field `+0x20` setter (vptr `0x7002244b88`) | I |
| `0x70017f991c` | allocates `0x10`-byte adapter for packed field `+0x20` getter (vptr `0x7002244bd0`) | I |
| `0x70017f9984` | allocates `0x10`-byte adapter binding vptr `0x7002244c18` to subject *(this+8) | I |
| `0x70017f9c60` | switches on a 6-entry key lookup, calling typed field handlers | I |
| `0x70017fa260` | allocates `0x10`-byte adapter for halfword `+0x0` getter (vptr `0x7002244c60`) | I |
| `0x70017fa2c4` | allocates `0x10`-byte adapter for halfword `+0x0` setter (vptr `0x7002244ca8`) | I |
| `0x70017fa32c` | allocates `0x10`-byte adapter for halfword `+0x2` getter (vptr `0x7002244cf0`) | I |
| `0x70017fa390` | allocates `0x10`-byte adapter for halfword `+0x2` setter (vptr `0x7002244d38`) | I |
| `0x70017fa3f8` | allocates `0x10`-byte adapter for halfword `+0x4` getter (vptr `0x7002244d80`) | I |
| `0x70017fa45c` | allocates `0x10`-byte adapter for halfword `+0x4` setter (vptr `0x7002244dc8`) | I |
| `0x70017fa4c4` | allocates `0x10`-byte adapter for byte `+0x6` getter (vptr `0x7002244e10`) | I |
| `0x70017fa528` | allocates `0x10`-byte adapter for byte `+0x6` setter (vptr `0x7002244e58`) | I |
| `0x70017fa590` | allocates `0x10`-byte adapter for byte `+0x7` getter (vptr `0x7002244ea0`) | I |
| `0x70017fa5f4` | allocates `0x10`-byte adapter for byte `+0x7` setter (vptr `0x7002244ee8`) | I |
| `0x70017fa65c` | allocates `0x10`-byte adapter for byte `+0x8` getter (vptr `0x7002244f30`) | I |
| `0x70017fa6c0` | allocates `0x10`-byte adapter binding vptr `0x7002244f78` to subject *(this+8) | I |
| `0x70017fa9a0` | switches on a 4-entry key lookup, calling typed field handlers | I |
| `0x70017fb364` | allocates `0x10`-byte adapter for word `+0x0` getter (vptr `0x7002244fc0`) | I |
| `0x70017fb3c8` | allocates `0x10`-byte adapter for word `+0x0` setter (vptr `0x7002245008`) | I |
| `0x70017fb434` | allocates `0x10`-byte adapter for word `+0x4` getter (vptr `0x7002245050`) | I |
| `0x70017fb49c` | allocates `0x10`-byte adapter for word `+0x4` setter (vptr `0x7002245098`) | I |
| `0x70017fb504` | allocates `0x10`-byte adapter for packed field `+0x8` getter (vptr `0x70022450e0`) | I |
| `0x70017fb56c` | allocates `0x10`-byte adapter for packed field `+0x8` setter (vptr `0x7002245128`) | I |
| `0x70017fb5dc` | allocates `0x10`-byte adapter for packed field `+0x8` getter (vptr `0x7002245170`) | I |
| `0x70017fb644` | allocates `0x10`-byte adapter for packed field `+0x8` setter (vptr `0x70022451b8`) | I |
| `0x70017fb6bc` | allocates `0x10`-byte adapter for packed field `+0x9` getter (vptr `0x7002245200`) | I |
| `0x70017fb724` | allocates `0x10`-byte adapter for packed field `+0x8` setter (vptr `0x7002245248`) | I |
| `0x70017fb79c` | allocates `0x10`-byte adapter for packed field `+0x8` getter (vptr `0x7002245290`) | I |
| `0x70017fb804` | allocates `0x10`-byte adapter for packed field `+0x8` setter (vptr `0x70022452d8`) | I |
| `0x70017fb87c` | allocates `0x10`-byte adapter for packed field `+0x8` getter (vptr `0x7002245320`) | I |
| `0x70017fb8e4` | allocates `0x10`-byte adapter for packed field `+0x8` setter (vptr `0x7002245368`) | I |
| `0x70017fb95c` | allocates `0x10`-byte adapter for packed field `+0x8` getter (vptr `0x70022453b0`) | I |
| `0x70017fb9c4` | allocates `0x10`-byte adapter for packed field `+0x8` setter (vptr `0x70022453f8`) | I |
| `0x70017fba3c` | allocates `0x10`-byte adapter for packed field `+0x8` getter (vptr `0x7002245440`) | I |
| `0x70017fbaa4` | allocates `0x10`-byte adapter for packed field `+0x8` setter (vptr `0x7002245488`) | I |
| `0x70017fbb1c` | allocates `0x10`-byte adapter for packed field `+0x8` getter (vptr `0x70022454d0`) | I |
| `0x70017fbb84` | allocates `0x10`-byte adapter for packed field `+0x8` setter (vptr `0x7002245518`) | I |
| `0x70017fbbf4` | allocates `0x10`-byte adapter for packed field `+0xa` getter (vptr `0x7002245560`) | I |
| `0x70017fbc5c` | allocates `0x10`-byte adapter binding vptr `0x70022455a8` to subject *(this+8) | I |
| `0x70017fbd20` | dumps a value as text via puts and five format helpers | C |
| `0x70017fd504` | vtable getter thunk extracting bit 0 at record`+0x0` | I |
| `0x70017fd56c` | vtable setter thunk inserting bit 0 at record`+0x0` | I |
| `0x70017fd5dc` | vtable getter thunk extracting bit 1 at record`+0x0` | I |
| `0x70017fd644` | vtable setter thunk inserting bit 1 at record`+0x0` | I |
| `0x70017fd6b4` | vtable getter thunk extracting bit 2 at record`+0x0` | I |
| `0x70017fd71c` | vtable setter thunk inserting bit 2 at record`+0x0` | I |
| `0x70017fd78c` | vtable getter thunk extracting bit 3 at record`+0x0` | I |
| `0x70017fd7f4` | vtable setter thunk inserting bit 3 at record`+0x0` | I |
| `0x70017fd864` | vtable getter thunk extracting bit 4 at record`+0x0` | I |
| `0x70017fd8cc` | vtable setter thunk inserting bit 4 at record`+0x0` | I |
| `0x70017fd93c` | vtable getter thunk extracting bit 5 at record`+0x0` | I |
| `0x70017fd9a4` | vtable setter thunk inserting bit 5 at record`+0x0` | I |
| `0x70017fda14` | vtable getter thunk extracting bit 6 at record`+0x0` | I |
| `0x70017fda7c` | vtable setter thunk inserting bit 6 at record`+0x0` | I |
| `0x70017fdaec` | vtable getter thunk extracting bit 7 at record`+0x0` | I |
| `0x70017fdb54` | vtable setter thunk inserting bit 7 at record`+0x0` | I |
| `0x70017fdbc4` | vtable getter thunk extracting bit 8 at record`+0x0` | I |
| `0x70017fdc2c` | vtable setter thunk inserting bit 8 at record`+0x0` | I |
| `0x70017fdc9c` | vtable getter thunk extracting bit 9 at record`+0x0` | I |
| `0x70017fdd04` | vtable setter thunk inserting bit 9 at record`+0x0` | I |
| `0x70017fdd74` | vtable getter thunk extracting bit 10 at record`+0x0` | I |
| `0x70017fdddc` | vtable setter thunk inserting bit 10 at record`+0x0` | I |
| `0x70017fde4c` | vtable getter thunk extracting bit 11 at record`+0x0` | I |
| `0x70017fdeb4` | vtable setter thunk inserting bit 11 at record`+0x0` | I |
| `0x70017fdf24` | vtable getter thunk extracting bit 12 at record`+0x0` | I |
| `0x70017fdf8c` | vtable setter thunk inserting bit 12 at record`+0x0` | I |
| `0x70017fdffc` | vtable getter thunk extracting bit 13 at record`+0x0` | I |
| `0x70017fe064` | vtable setter thunk inserting bit 13 at record`+0x0` | I |
| `0x70017fe0d4` | vtable getter thunk extracting bit 14 at record`+0x0` | I |
| `0x70017fe13c` | vtable setter thunk inserting bit 14 at record`+0x0` | I |
| `0x70017fe1ac` | vtable getter thunk extracting bit 15 at record`+0x0` | I |
| `0x70017fe214` | vtable setter thunk inserting bit 15 at record`+0x0` | I |
| `0x70017fe284` | vtable getter thunk extracting bit 16 at record`+0x0` | I |
| `0x70017fe2ec` | vtable setter thunk inserting bit 16 at record`+0x0` | I |
| `0x70017fe35c` | vtable getter thunk extracting bit 17 at record`+0x0` | I |
| `0x70017fe3c4` | vtable setter thunk inserting bit 17 at record`+0x0` | I |
| `0x70017fe434` | vtable getter thunk extracting bit 18 at record`+0x0` | I |
| `0x70017fe49c` | vtable setter thunk inserting bit 18 at record`+0x0` | I |
| `0x70017fe50c` | vtable getter thunk extracting bit 19 at record`+0x0` | I |
| `0x70017fe574` | vtable setter thunk inserting bit 19 at record`+0x0` | I |
| `0x70017fe5e4` | vtable getter thunk extracting bit 20 at record`+0x0` | I |
| `0x70017fe64c` | vtable setter thunk inserting bit 20 at record`+0x0` | I |
| `0x70017fe6bc` | vtable getter thunk extracting bit 21 at record`+0x0` | I |
| `0x70017fe724` | vtable setter thunk inserting bit 21 at record`+0x0` | I |
| `0x70017fe794` | vtable getter thunk extracting bit 22 at record`+0x0` | I |
| `0x70017fe7fc` | vtable setter thunk inserting bit 22 at record`+0x0` | I |
| `0x70017fe86c` | vtable getter thunk extracting bit 23 at record`+0x0` | I |
| `0x70017fe8d4` | vtable setter thunk inserting bit 23 at record`+0x0` | I |
| `0x70017fe944` | vtable getter thunk extracting bit 24 at record`+0x0` | I |
| `0x70017fe9ac` | vtable setter thunk inserting bit 24 at record`+0x0` | I |
| `0x70017fea1c` | vtable getter thunk extracting bit 25 at record`+0x0` | I |
| `0x70017fea84` | vtable setter thunk inserting bit 25 at record`+0x0` | I |
| `0x70017feaf4` | vtable getter thunk extracting bit 26 at record`+0x0` | I |
| `0x70017feb5c` | vtable setter thunk inserting bit 26 at record`+0x0` | I |
| `0x70017febe0` | writes a 16-byte header at `x1`, tail-calls `f_7000df0950` with this`+0xb50` | I |
| `0x70017fec20` | prints via puts, writes 16-byte pairs at `+0x150`..`+0x1f0` | C |
| `0x70017ff664` | guards null and float >= 1, then processes a `0x54`-sized buffer | I |
| `0x70017ff9b8` | zeroes `0x60` bytes of the object then runs an inlined virtual dispatch | I |

</details>
