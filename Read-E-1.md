_Tags: C string, symbol or import; I inferred via shape of code or call graph; H inferred via neighbours._

Region E, part 1 of 3: 3,500 functions read from their own code (215 confirmed by a string or a named callee, 3,275 inferred from the operations, 10 guesses). The roles are unverified; the audit is on [Read roles](Read-roles).

Rows are in address order, folded in 256 KB bands. The columns are the address, the role in plain words, and the tag that records what the reader relied on.

<details>
<summary><code>0x7001400000</code> to <code>0x700143ffff</code> · 381 functions</summary>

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
| `0x700142e080` | id test using unsigned compare (`CC_CS`) | I |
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
<summary><code>0x7001440000</code> to <code>0x700147ffff</code> · 800 functions</summary>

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
<summary><code>0x7001480000</code> to <code>0x70014bffff</code> · 425 functions</summary>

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
<summary><code>0x70014c0000</code> to <code>0x70014fffff</code> · 501 functions</summary>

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
<summary><code>0x7001500000</code> to <code>0x700153ffff</code> · 673 functions</summary>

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
<summary><code>0x7001540000</code> to <code>0x700157ffff</code> · 336 functions</summary>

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
<summary><code>0x7001580000</code> to <code>0x70015bffff</code> · 384 functions</summary>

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

</details>

---

_Generated by `tools/map_functions_doc.py` from `work/map/index/` (and `work/map/saves/schema.json` for Save schema). `tools/map_roles.py` and `tools/save_schema.py` build that input from the game's code and saves. The pages are rebuilt on every run, so edit the tools, not the output._
