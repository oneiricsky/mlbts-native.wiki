_Tags: C string, symbol or import; I inferred via shape of code or call graph; H inferred via neighbours._

Region A, part 2 of 5: 3,500 functions read from their own code (454 confirmed by a string or a named callee, 3,004 inferred from the operations, 42 guesses). The roles are unverified; the audit is on [Read roles](Read-roles).

Rows are in address order, folded in 256 KB bands. The columns are the address, the role in plain words, and the tag that records what the reader relied on.

<details>
<summary><code>0x7000140000</code> to <code>0x700017ffff</code> · 141 functions</summary>

| Address | Role | Tag |
|---|---|---|
| `0x7000169a48` | vtable slot 0 of the `+0x590`-keyed class: resolves the `+0x128` entry and computes the curve value w... | I |
| `0x7000169cbc` | vtable slot 1: same `+0x590`/`+0x128` lookup, then `f_7000d1ed98` plus `f_700143bf44` for the position re... | I |
| `0x7000169e9c` | vtable slot 2: large `+0x590`-indexed evaluation ending in a 0/1 result (411 elided ops) | I |
| `0x700016a574` | vtable slot 3: reads the `+0x590` object via `f_70000ebd50` and returns a float comparison result | I |
| `0x700016a814` | vtable slot 4 predicate: ANDs `f_70000ebd50`'s bool with the test that `+0x8` equals `0x60` | I |
| `0x700016a848` | vtable slot 5 handler using index at `+0x590` | I |
| `0x700016aae4` | vtable slot 6: `+0x590` lookup, then `f_70003488e0` and the f_7000348xxx vector helpers when the entr... | I |
| `0x700016acbc` | vtable slot 7: `+0x590` lookup then the `f_70001b1f50`/`f_70001b0c6c` owner accessors and `f_70016703f0` | I |
| `0x700016aed0` | vtable slot 8: branches on state 9 then runs the `+0x590`-keyed pose code (`f_700135027c`, `f_70013f1200`) | I |
| `0x700016b058` | vtable slot 9: handles objects whose `+0x8` type is `0x60`, calling `f_700016d198` and `f_700016d25c` | I |
| `0x700016b2ac` | constructs three subobjects at `+0x50`, `+0x5f8` and `+0xba0` | I |
| `0x700016b2f0` | allocates `0x58` bytes and constructs through `f_7000168be8` | I |
| `0x700016b53c` | release helper: calls the `+0x18` virtual on `x0` and on `+0x8`, then the empty base destructor f_70001... | I |
| `0x700016b644` | initialises object, sets `+0x5e0` to `0x21`, tails `f_70005e6830` | I |
| `0x700016b7a4` | zeroes buffer and builds `0x10`-aligned records | I |
| `0x700016b9ac` | guards argument then forwards through `f_70001693d8` to `f_700016bd14` | I |
| `0x700016bbb0` | calls `f_70005e69d0` twice on manager at `+0x660` | I |
| `0x700016bc84` | checks two guards then calls `f_7000169260` | I |
| `0x700016bd14` | calls `f_700176612c` on subobject at `+0x16f0` | I |
| `0x700016bdc4` | computes address of `0x5a8`-stride record plus offset | I |
| `0x700016bdd8` | resets fields of `0x5a8`-stride record with many stores | I |
| `0x700016bdf0` | vtable slot 17: initialises the batter-hit prediction record at `+0x570` (`FairCall`/`BallAttach`/... | C |
| `0x700016c090` | advances counter `+0x18` then dispatches through `f_7000206020` | I |
| `0x700016c0d0` | vtable slot 0: walks the pair of 64-bit pointers at `+0x18` while they differ (container iteration) | I |
| `0x700016c178` | vtable slot 1: copies the `+0xa48` record into `+0x4`/`+0xc` and tail-dispatches the callback stored at... | I |
| `0x700016c1b0` | maps the event id read from `+0x8` through the byte table at `+0x834` and tail-calls `f_70000b3f70`/f_7... | I |
| `0x700016c1f8` | stores two 32-bit arguments and a vtable pointer at +0 | I |
| `0x700016c248` | rebuilds a 61-bit tagged pointer from (`x2`, `x1`) and tail-calls `f_700016c2ec` with `x0+0x18` | I |
| `0x700016c260` | vtable slot 2: installs the `+0x720` vtable and registers the `+0x18` object through `f_700055b040` | I |
| `0x700016c298` | destructor resetting vtable from `+0x840` and freeing | I |
| `0x700016c2ec` | grows buffer, allocates and memmoves existing elements | I |
| `0x700016c460` | `std::vector` helper: throws length_error for the `vector` at `+0x4c0`, then tail `f_700016c474` | C |
| `0x700016c474` | builds two-int key and calls `f_70013eda54` | I |
| `0x700016c538` | resolves object at `+0x190` then calls `f_700166ed40` | I |
| `0x700016c7c4` | computes zeroed vectors then calls `f_70013f0260` | I |
| `0x700016c9b8` | large handler branching on `f_70003488d4` result | I |
| `0x700016d198` | tests field `+0x700` of transform result equals `0x13` | I |
| `0x700016d20c` | checks field `+0x300` equals 6 after `f_70016703f0` | I |
| `0x700016d25c` | reads via `f_70016703f0` then calls `f_700165c708` | I |
| `0x700016d374` | tests `x0` masked with 1, writes constants at `+0x1c`/`+0x24` | I |
| `0x700016d580` | vtable slot 18 override: resets the constant parameter block at `+0x768` (packed float pairs at +0x... | I |
| `0x700016d5d0` | stores packed byte constants into record at `+0x794` | I |
| `0x700016d5e0` | vtable slot 19 override: the same constant block reset as slot 18, at `+0x794` instead of `+0x768` | I |
| `0x700016d630` | allocates `0x5c` bytes then calls `f_7000197884` and `f_700016da20` | I |
| `0x700016da20` | reallocates list node then tails `f_700016db4c` | I |
| `0x700016db4c` | loads container at `+0x7c8` and calls `f_700016db7c` | I |
| `0x700016db7c` | frees nodes with `f_70005b30e0` and rebuilds entries | I |
| `0x700016dcc0` | destructor body: installs the `+0xdb0+0x10` vtable, clears `+0xb0` and releases the `+0x90` member befo... | I |
| `0x700016dec0` | destructor calling `f_700016dcc0` then freeing object | I |
| `0x700016dee4` | vtable slot 2: reaches the `+0x98` object under `+0x148`, calls its `+0xd8` virtual, then the `+0x7c0` ca... | I |
| `0x700016df74` | resets flags at `+0x193` and `+0x1b4` then calls `f_70001b0418` | I |
| `0x700016e104` | sets flag `+0x190` and float -1.0 then tails `f_700016ece8` | I |
| `0x700016e17c` | clears the 64-bit field at `+0x188` | I |
| `0x700016e184` | rebuilds the `+0x428` list: clears the low bits of the `+0x40` flags and calls `f_70001b0418`/`f_7000349a84` | I |
| `0x700016e268` | vtable slot 4: for objects with `+0x124` set, drives the `+0x40`-keyed pose update and tail-calls f_7... | I |
| `0x700016e468` | acts when `+0x148` kind is 5, calls `f_700016f0c8` | I |
| `0x700016e628` | large handler ending in tail call to `f_7000171634` | I |
| `0x700016ece8` | runs the animation step only when `f_700140e688` reports a hit, then tail-calls `f_7000171634` | I |
| `0x700016edd4` | guards index against `0x16` then calls `f_70005e77a0` | I |
| `0x700016ef0c` | fires a play event through `f_70001559e8` then handles state `0x14`, copying the `+0x90` pointer into +... | I |
| `0x700016f034` | bounds-checks index then tails `f_7000378560` or `f_7000378670` | I |
| `0x700016f0c0` | thin tail-call wrapper to `f_7000378560` (11 call sites) | I |
| `0x700016f0c4` | thin tail-call wrapper to `f_7000378670` (6 call sites) | I |
| `0x700016f0c8` | large handler calling `f_700016f770` and `f_700143cc88` | I |
| `0x700016f6e4` | checks state `0x14` and byte `+0xd` equals 7 | I |
| `0x700016f770` | update calling `f_700032c2d8` and `f_700032b320` | I |
| `0x700016fad0` | returns whether `+0x148` record kind is 5 | I |
| `0x700016fae4` | checks state `0x14` plus flag and value 7 | I |
| `0x700016fb38` | large routine calling `f_70013f8878` and `f_7001469be4` | I |
| `0x70001706e4` | large routine calling `f_700146a30c` and `f_7001411540` | I |
| `0x7000170b9c` | virtual dispatch through `+0x268` slots `0x20` and `0x30` | I |
| `0x7000170bec` | virtual dispatch through `+0x268` then tails `f_7000348988` | I |
| `0x7000170c3c` | convenience wrapper: calls `f_7000348988` with `x1` forced to 0 | I |
| `0x7000170c44` | uses sinf and cosf then calls `f_7001441024` | I |
| `0x7000171634` | huge state machine calling `f_70014366a0` at 3596B | I |
| `0x7000172440` | queries action ids `0xc361` and `0xc378` via `f_700143bf44` | I |
| `0x7000172480` | resolves node via flag bit then calls `f_7001385abc` | I |
| `0x70001724e8` | resolves node then reads 16-bit id for dispatch | I |
| `0x7000172590` | builds the "`Working Ring`" fielder ring and runs the "`Moving avoid`" case (memset plus `f_700143`... | C |
| `0x70001731c8` | large runner-animation dispatcher for the `run-to-stand` transition (1544 elided ops, 1710 lines) | C |
| `0x7000174ad0` | tests state `+0xbc` equals `0x1f` | I |
| `0x7000174b30` | tests flag and type value `+0xc` against zero | I |
| `0x7000174b98` | tests type value `+0xc` equals 7 | I |
| `0x7000174bf8` | builds constant floats and calls `f_7001443db0` | I |
| `0x7000174ca8` | tests state `+0xbc` against bitmask below `0x28` | I |
| `0x7000174d2c` | checks state bitmask and byte `+0x11` equals `0x1c` | I |
| `0x7000174e90` | queries action id `0xc375` then calls `f_700144b270` | I |
| `0x7000174ef4` | calls `f_70001b0b68` and `f_70000bebe4` after `f_70000c2edc` | I |
| `0x7000175090` | handles `+0x148` record, calls `f_700143de88` | I |
| `0x700017535c` | checks guard then calls `f_7000185d6c` for `+0x700` object | I |
| `0x70001754dc` | handles the "`canceled catch ring`" state and the "`Avoid OF collision`" path (memset plus f_7001... | C |
| `0x70001759fc` | compares nodes at `+0x40` then calls `f_700146ffa0` | I |
| `0x7000175b0c` | builds the "`Loco Ring`" locomotion ring (memset plus `f_70014258f0` and `f_700144cd84`) | C |
| `0x70001761a4` | large fielder animation driver over the `+0x148` character: looks up `f_700146ffa0`(`0x13`) and runs th... | I |
| `0x7000177b7c` | large play-event routine calling `f_700135027c` | I |
| `0x7000178950` | resolves node and calls `f_70001b1f50` with found target | I |
| `0x7000178a1c` | forwards through `f_70005e8834` and `f_70005e6b40` | I |
| `0x7000178ab0` | tests byte `+0xb` minus `0x2b` below 2 | I |
| `0x7000178b28` | fielding check calling `f_700018310c`, returns low bit | I |
| `0x7000178c40` | tests type value `+0xc` equals 7 | I |
| `0x7000178c94` | tails `f_700143cbe0` with `+0x148` record and 1 | I |
| `0x7000178ca0` | the "`Working ring`" ring solver over the `+0x148` character (memset plus `f_7001435b40`) | C |
| `0x7000178f84` | runs action with four arguments through `f_7001470468` | I |
| `0x7000179080` | huge routine updating via `f_70000b1f40` and `f_700135027c` | I |
| `0x700017b4fc` | compares `f_70013f7b88` float result with 1.0 | I |
| `0x700017b584` | runs `f_700017e400` then `f_700165fe40` animation | I |
| `0x700017b8cc` | large decision routine calling `f_70018c1360` | I |
| `0x700017c218` | tests type value `+0xc` equals 10 | I |
| `0x700017c278` | large routine computing vectors via `f_7001442e18` | I |
| `0x700017c888` | checks state `0x1f` then byte `+0xb` in `0x2b`..`0x2d` | I |
| `0x700017c94c` | looks up array at `+0x9e8` after flag test | I |
| `0x700017c9d0` | runs the "`Canned deflection`" play and returns the deflection result (`f_70013fabb8`, `f_700017d330`) | C |
| `0x700017d18c` | builds from list at `+0x128` and calls `f_7001869df4` | I |
| `0x700017d330` | jump table dispatch on `x0`-4 in range 0..`0x64` | I |
| `0x700017d364` | computes float difference from `f_70013f7b88` result | I |
| `0x700017d6b8` | checks `+0x148` record then calls `f_70013576dc` | I |
| `0x700017d86c` | checks action id `0xc375` and calls `f_7000373e74` | I |
| `0x700017d8d4` | reads `+0xa8` of object at `+0x2d8` then calls `f_700017c9d0` | I |
| `0x700017da44` | sets constant 0.08f then calls `f_7001824b74` | I |
| `0x700017dc0c` | bounds-checks `+0x40` then calls `f_7001824b74` with `0x13` | I |
| `0x700017dc88` | indexes `0x1f`-based table then calls `f_700184b3a0` | I |
| `0x700017df20` | large routine calling `f_700017dc88` and `f_7000186eac` | I |
| `0x700017e400` | validates node then calls `f_70000b5b78` | I |
| `0x700017e6e0` | checks guard then calls `f_70018450e8` | I |
| `0x700017e814` | catch check calling `f_70013f8148` and `f_700017ecbc` | I |
| `0x700017ecbc` | tests state 0xf and flag `+0x10` | I |
| `0x700017ed4c` | range-tests state `+0xbc` below `0x29` with bitmask | I |
| `0x700017edbc` | tests state `+0xbc` against mask for value `0x1b` | I |
| `0x700017ee30` | calls sinf and cosf then tails `f_7000170c44` | I |
| `0x700017efa0` | reads `+0xf8` node after `f_700166fe48` test | I |
| `0x700017effc` | builds vectors from `+0x560` object when `+0x3bc` positive | I |
| `0x700017f054` | indexes `+0x40` and calls `f_7001869df4` | I |
| `0x700017f1cc` | builds from list at `+0x128` calling `f_7001869df4` | I |
| `0x700017f334` | same list build variant ending in `f_70005e6b40` | I |
| `0x700017f480` | computes float via fma using value at `+0x7f0` | I |
| `0x700017f4e8` | large handler tail-calling `f_700025a5d0` | I |
| `0x700017fa50` | one-line forwarder with 3 trap sites: tail-calls `f_700025a5d0` for 74 callers | I |
| `0x700017fa60` | calls `f_700025a5d0` and `f_70001b0b68` in sequence | I |
| `0x700017ff30` | queries action id `0xc361` then calls `f_700144b270` | I |
| `0x700017ffa8` | returns constant zero | I |
| `0x700017ffb0` | guards then tail-calls `f_70000ebb50` | I |

</details>
<details>
<summary><code>0x7000180000</code> to <code>0x70001bffff</code> · 482 functions</summary>

| Address | Role | Tag |
|---|---|---|
| `0x7000180050` | large ring handler calling `f_700143ee50` and `f_7001441368` | I |
| `0x7000180670` | fielder avoidance-ring solver: computes the ring for the `+0x148` character and calls `f_7001667c80` | I |
| `0x7000180e78` | walks `+0x358` container and returns 1 on match | I |
| `0x7000180ed4` | computes ring vectors with sinf and cosf | I |
| `0x7000180f90` | updates ring through `f_7000203b5c` and `f_70001b0c6c` | I |
| `0x70001810cc` | computes the "`Throw Ring`" and "`Catch Ring`" rings for the fielder (`f_70013f8210`, `f_7001469d50`) | C |
| `0x7000181640` | validates node `+0x8` and `+0x10` then tests a value | I |
| `0x70001816c0` | tests node kind 1 at `+0x8` with nonzero `+0x10` | I |
| `0x7000181730` | tests node kind 6 then computes via `f_7001469620` | I |
| `0x7000181788` | resets throw ring object to id `0xc361` and zeroes fields | I |
| `0x7000181a58` | ring query calling `f_7000180f90` and `f_700032a130` | I |
| `0x7000181bc4` | computes sqrt and calls `f_700032a7e4` | I |
| `0x7000181eb4` | resolves `+0x350` and `+0x1a0` objects then checks `+0xbc` | I |
| `0x7000181ef4` | avoidance-throw helper: returns early on `f_70003488a8`'s flag, else builds a 4.1875-scaled vector | I |
| `0x7000182690` | tests `f_700135359c` result sign on `+0x10` subobject | I |
| `0x7000182730` | large routine storing 12-byte result at object start | I |
| `0x7000182cb4` | tests `+0x18` bits 9 and 6 then tails `f_7001443144` | I |
| `0x7000182d08` | sets counts 3 and 2 then calls `f_700167557c` | I |
| `0x7000182e40` | medium handler building an animation request | I |
| `0x700018310c` | zeroes vectors and checks flag `+0x1c6` | I |
| `0x7000183230` | max of `f_70003488c8` result with zero | I |
| `0x70001832e8` | reaction routine calling `f_700017dc88` and `f_70007a9d74` | I |
| `0x7000183540` | checks state `+0x40` in `0x1f`..`0x29`, then calls six helpers | I |
| `0x70001836c4` | gets `+0x728` singleton, tests `+0xa8` == 0, tails `f_70001761a4` | I |
| `0x70001836fc` | null-guarded tail-call: forwards `x0` to `f_70001761a4` only when it is non-null | I |
| `0x7000183708` | clears byte and vector outputs, then calls `f_7000179080` | I |
| `0x7000183774` | resolves object at `+0x0`; on miss tails `f_7000348988`, else reads `+0x5b0+0x10` | I |
| `0x70001837a0` | getter: returns the float at `+0x5b0` + `0x10` on `x8` | I |
| `0x70001837b0` | ring update: six helper calls across 1188 bytes | H |
| `0x7000183c54` | guarded call: only when `x1`/`x3` are set, `x2` is null and `+0x18` == `0xc350` does it call `f_70001761a4` | I |
| `0x7000183cf4` | warm-up state update, builds sub-object at `+0x193` via six calls | H |
| `0x7000184218` | virtual dispatch through `+0x268` vtable slot `+0x20`, then reads `+0x30` | I |
| `0x7000184260` | null-checks argument, then runs a five-call ring routine | I |
| `0x7000184490` | throw-ring setup calling `f_700032a130` and `f_70013f13b0` | H |
| `0x70001846d8` | stores comparison result at `+0x178` and flag byte at `+0x190` | I |
| `0x70001846f4` | indexes ring state by arg-1, calls `f_70013f13b0` | H |
| `0x7000184844` | true when state `+0x170` is 8 and `+0x80+0x2c` equals arg | I |
| `0x7000184870` | true when state `+0x170` is 8 and action `+0x2c` is 5 | I |
| `0x7000184898` | true when state `+0x170` is 8 and action `+0x2c` is 6 | I |
| `0x70001848c0` | true when state `+0x170` is 8 and action `+0x2c` is 10 | I |
| `0x70001848e8` | true when state `+0x170` is 8 and `+0x30` is 5 | I |
| `0x7000184910` | true when state `+0x170` is 8 and `+0x30` is 3 | I |
| `0x7000184938` | true when state `+0x170` is 8 and `+0x30` is 4 | I |
| `0x7000184960` | true when state `+0x170` is 8 and action `+0x2c` is 2 | I |
| `0x7000184988` | true when state is 8 and action `+0x2c` is 3..5 | I |
| `0x70001849b4` | true when state `+0x170` is 8 and action `+0x2c` is 3 | I |
| `0x70001849dc` | true when state `+0x170` is 8 and action `+0x2c` is 7 | I |
| `0x7000184a04` | pre-pitch wait update, inverts `f_70000c44b0` result into `x25` | I |
| `0x7000184dc8` | pickoff chance: reads `+0x660`, calls `f_70000c1230` with 3, branches 0..2 | I |
| `0x7000184eb4` | returns `+0xc0` object for state 6 or 8, tails `f_7000320da4` | I |
| `0x7000184eec` | for state 5 or 8 loads `+0xd0` and calls `f_70002a8228` | I |
| `0x7000184f3c` | for state 5 or 8 loads `+0xd0` and calls `f_70002a8228` | I |
| `0x7000184f8c` | for state 5 or 8 loads `+0xd0` and calls `f_70002a8228` | I |
| `0x7000184ff8` | for state 5 or 8 loads `+0xd0` and calls `f_70002a8228` | I |
| `0x7000185048` | for state 5 or 8 loads `+0xd0` and calls `f_70002a8228` | I |
| `0x7000185098` | for state 5 or 8 loads `+0xd0` and calls `f_70002a8228` | I |
| `0x70001850e8` | when `+0x174` is 5, passes `+0x88` object to `f_70002a8228` | I |
| `0x700018514c` | true when state `+0x170` is 1 and byte `+0x80+0x37` is 0 | I |
| `0x7000185174` | validates `+0x148` handle type 0, then masked `+0xc0` equals `0x1c` | I |
| `0x70001851c8` | validates `+0x148` handle then runs `f_7000349ad8` over the pair | I |
| `0x70001852e4` | returns 0 unless `+0x148` handle type `+0x8` is set | I |
| `0x7000185378` | scans `+0x148` handle of nonzero type via `f_7000349ad8` | I |
| `0x7000185448` | requires `+0x148` handle type 1 then calls `f_7001410bd0` | I |
| `0x70001854f8` | true when `+0x148` handle type `+0x8` is 1 | I |
| `0x700018550c` | classifies `+0x148` handle type 1, 4 and `0x11` in a switch | I |
| `0x7000185794` | tests handle at `+0x148` for type 4, then ring update | I |
| `0x7000185948` | predicted-catch ring update calling `f_7001469620` and `f_70014699e0` | H |
| `0x7000185d6c` | tests `+0x40` in `0x21`..`0x24`, drives ring state | I |
| `0x70001864c0` | checks global `+0x818` slot `+0x18`, returns bool | I |
| `0x700018662c` | guards three predicates then calls `f_70001884a4` | I |
| `0x70001866e0` | tests flag 0xa via `f_7001442e18`, reads `+0x18` | I |
| `0x7000186790` | checks byte `+0x540` and handle type 4, returns bool | I |
| `0x70001868b0` | returns true when handle type id equals 1 | I |
| `0x7000186918` | if state `+0x1818` is 5, tail `f_7000348988` | I |
| `0x700018696c` | calls `f_7000348988` with `x1` = 0 from the user-cutoff-ring path | I |
| `0x7000186974` | compares two actors handles `+0x148`, runs ring logic | I |
| `0x7000186bf8` | returns constant 5 after `f_70001b0bb4` test | I |
| `0x7000186c8c` | picks ring target via `f_7000165c80` and `f_7000165cac` | I |
| `0x7000186eac` | range-checks `+0x40` in `0x1f`..`0x29`, dispatches pose helper | I |
| `0x700018712c` | working-ring path update via `f_7001385acc` and `f_700143bf44` | H |
| `0x7000187528` | builds animation pose targets via `f_7001465fe8` family | H |
| `0x7000187a8c` | range-checks `+0x40` then calls `f_700181a6bc`, `f_700181c83c` | I |
| `0x7000187d20` | calls `f_7000187528` with -1.0f then 6.0f | I |
| `0x7000187d50` | clears `+0x178` then loops ring test `f_700018662c` | I |
| `0x700018832c` | returns 0 or 1 around `f_70001b0bb4` | I |
| `0x700018840c` | returns inverse of `f_70000aaae0` result | I |
| `0x7000188458` | byte-tests `f_70001b080c` then calls `f_70001864c0` | I |
| `0x70001884a4` | three-arg working-ring update picking one of two candidates | H |
| `0x7000188a40` | validates throw-ring argument then calls `f_700025a7c0` | C |
| `0x7000188b08` | working-ring refresh: `f_700018662c` then `f_700025a5d0` | H |
| `0x7000188e7c` | ring geometry build via `f_700143cbe0` and `f_700143de88` | H |
| `0x700018949c` | checks field `+0x170` then accumulates a float | I |
| `0x7000189acc` | if arg `+0xc0` is `0x45`, tests `f_70000a7170` | I |
| `0x7000189b4c` | tests sign bit of `+0xa8` then tail `f_70013f1090` | I |
| `0x7000189bc8` | throw-start action step, driven by `ACT_THROW_START` caller | H |
| `0x700018aa04` | throw follow-through step calling `f_7000186c8c` | H |
| `0x700018af80` | true when handle type 1 holds non-null payload | I |
| `0x700018aff0` | true when handle type 6, then tail `f_700025a5d0` | I |
| `0x700018b08c` | tail-calls `f_700025a5d0` with `x1` = 1 (6 call sites) | I |
| `0x700018b098` | ring visual update via `f_7001436c00` and `f_7001436de0` | H |
| `0x700018b250` | forwards object `+0x0` to `f_70001b0c6c`, reads `+0x8` | I |
| `0x700018b2b8` | plays the "`Emotion pitcher back up`" animation over the `+0x148` character | C |
| `0x700018b518` | plays the "`Emotion pitcher start to dugout`" animation (reads the `+0x718` floats at `+0x3c` and `+0x44`) | C |
| `0x700018b724` | true when `+0xbc` is `0x23`, byte `+0x10` clear | I |
| `0x700018b778` | true when `+0xbc` is `0x29` and `+0x0` is 2 | I |
| `0x700018b7d0` | handle type 6 predicate with payload compare | I |
| `0x700018b840` | handle type 6 predicate, payload variant | I |
| `0x700018b8c0` | handle type 6 predicate, third payload variant | I |
| `0x700018b940` | type 6 predicate comparing payload with the argument | I |
| `0x700018b9b0` | tests byte `+0x10` and id `+0xc` against table `+0x9e8` | I |
| `0x700018ba0c` | compares id `+0xc` with `0x48` after table lookup | I |
| `0x700018ba64` | compares id `+0xc` with `0x49` after table lookup | I |
| `0x700018bac0` | handle type 6 predicate, fourth payload variant | I |
| `0x700018bb4c` | resolves object via `f_70003488e0` then updates ring pose | H |
| `0x700018bca8` | virtual call through `+0x268` object, slot `+0x30` | I |
| `0x700018bd00` | ring query reading object `+0x48`, then pose compare | H |
| `0x700018c0e4` | bitmask switch on `+0x40` minus 5, calls `f_700021b290` | I |
| `0x700018c160` | handles the "`stopped moving loc`" case of the "`Working Ring`" (memset plus `f_70014258f0`) | C |
| `0x700018ca2c` | large per-action dispatch calling `f_700021b290`, `f_700021a568` | H |
| `0x700018cee4` | the largest "`Working ring`" handler: full ring solve with 2183 elided ops in 2448 lines | C |
| `0x700018f374` | compares float `+0x1dc` with state float `+0x710` | I |
| `0x700018f39c` | selects code `0x41` or `0x42` from a state compare | I |
| `0x700018f510` | Working-ring variant that returns `0x41` or `0x42` from a state compare (`f_70003a6af0`, `f_7000329fb8`) | C |
| `0x7000190210` | resolves event via `f_700012cedc`, reads byte `+0x10` | I |
| `0x7000190304` | fielder-decision helper: compares the candidate's `+0x14` with the owner's `+0x40` and builds the rin... | I |
| `0x7000190498` | hit reaction: picks constant 0xc then calls `f_700146fd54` | I |
| `0x7000190fa0` | returns whether handle type id is 1 | I |
| `0x7000191008` | queries two globals then compares the pair | I |
| `0x7000191150` | three `f_7000349ad8` lookups then byte test | I |
| `0x7000191390` | range-checks `+0x40` then calls `f_700181a6bc` pose helpers | I |
| `0x7000191670` | calls `f_70014366a0` with 3 on handle `+0x148` | I |
| `0x70001916f8` | action update comparing a field with zero | I |
| `0x7000191ac4` | very large action dispatcher, 11.7 KB body | H |
| `0x7000194864` | range test on `+0xbc` between `0x1f` and `0x25` | I |
| `0x70001948fc` | matches id `+0xc` 5 while global `+0x808` count is low | I |
| `0x7000194974` | true when `+0xbc` is 0xb and `+0x0` is `0x1f` | I |
| `0x70001949d0` | large ring evaluator tail-calling `f_70013f7a80` | H |
| `0x7000194b74` | the fielder `working`-ring state machine: handles the "`idle`" and "`fake throw`" states (1615 el... | C |
| `0x7000196720` | predicate: checks the `+0x9c` field of the `+0x60` virtual of `f_70013f7a80`'s result | I |
| `0x7000196758` | copies a buffer with memcpy between `f_70005e8834` calls | C |
| `0x70001967f0` | ring geometry from `f_700175db14`, `f_700175db30`, `f_700175db50` | H |
| `0x7000196d60` | switches on `+0x40` then applies ring transform | I |
| `0x7000196f28` | compares byte `+0x7` with 6 after id lookup | I |
| `0x7000196f78` | loco ring update calling `f_7000265380` and `f_70000c577c` | C |
| `0x70001971c8` | wraps `f_70005e8834` using field `+0x38` | I |
| `0x7000197218` | thunk: calls the `+0x38` virtual on the object at `+0x80` with the low bit of `x1` | I |
| `0x7000197234` | ring update calling `f_700032b648` and `f_7001469d50` | H |
| `0x70001973a4` | sets value `0x2b` through `f_700018688e4` | I |
| `0x70001973c4` | sets value `0x35` through `f_700018688e4` | I |
| `0x70001973e8` | stores byte `+0x1c4` then tail `f_7000d4598c` | I |
| `0x7000197424` | high-traffic state query calling `f_70013f9b44` | H |
| `0x7000197724` | compares float `+0x1e0` with state float `+0x710` | I |
| `0x700019774c` | resolves id `0xc375` then calls `f_700144b270` | I |
| `0x70001977a0` | type 1 handle with non-null payload predicate | I |
| `0x7000197804` | wrapper reading `+0x268`, tail `f_7000197884` | I |
| `0x7000197870` | `std::vector` length_error thrower for the `vector` at `+0x4c0`, then tail `f_7000197884` | C |
| `0x7000197884` | grows a vector: allocates, memmoves, re-inits | C |
| `0x70001979f8` | handles `+0xbc` `0x23` then writes pose fields `+0xe4`, `+0x74` | I |
| `0x7000197b70` | vtable slot 20 override: fills the `+0x7c4` parameter block with floats (`0x3e19`..., `0x4040`... = 3.0) | I |
| `0x7000197d00` | returns constant zero | I |
| `0x7000197d10` | allocates and zeroes an array: new[] then memset | C |
| `0x7000197ed0` | thunk into `f_70002fb688` (Prepitch Ring) | C |
| `0x7000197f00` | stores a 16-byte argument pair at `+0x0` | I |
| `0x7000197f20` | initialises object from global `+0xe28`, zeroes `+0x18` | I |
| `0x7000197f40` | thunk into `f_70002a7fc8` | I |
| `0x7000197f70` | initialises object from global `+0xe30`, stores `+0x10` | I |
| `0x7000197f90` | constructor storing global `+0xe38` and self pointer `+0x10` | I |
| `0x7000197fd0` | constructor storing global `+0xe40`, self at `+0x20` | I |
| `0x7000198020` | thunk into `f_70002f3ae8` | I |
| `0x7000198050` | zeroes `+0x10` and stores argument pair at `+0x0` | I |
| `0x7000198070` | stores the argument pair at `+0x0` | I |
| `0x7000198090` | thunk into `f_70002e235c` (Pitcher Prepitch) | C |
| `0x70001980c0` | thunk into `f_700029c448` (`SCREAM` audio) | C |
| `0x70001980f0` | thunk into `f_700028ff1c` (Bullpen Catcher Receive) | C |
| `0x7000198120` | thunk into `f_70002c3fb4` | I |
| `0x7000198150` | thunk into `f_7000304604` (Runner reaction ring) | C |
| `0x7000198180` | thunk into `f_70002d8b28` | I |
| `0x70001981b0` | thunk into `f_70002cc554` | I |
| `0x70001981e0` | thunk into `f_7000275a74` | I |
| `0x7000198210` | thunk into `f_70002845c4` (`BatterPostPitchRing`) | C |
| `0x7000198240` | thunk into `f_7000265b5c` (LFBallboyStool) | C |
| `0x7000198270` | thunk into `f_7000326e14` | I |
| `0x7000198294` | memsets `0x64c` bytes and stores result at `+0x670` | C |
| `0x70001982fc` | empty function, 5 lines: prologue and return only (called from `0x7000198b70`) | I |
| `0x7000198300` | memsets `0x64c` bytes then sets count `+0x674` | C |
| `0x7000198478` | fills int32 table with 0..4 at `+0x8` | I |
| `0x7000198494` | empty function, 5 lines: prologue and return only; 10 call sites | I |
| `0x7000198498` | zero-fills `0xc0` bytes of the object | I |
| `0x70001984cc` | zero-fills `0xc0` bytes, has no callers | I |
| `0x7000198500` | resets ring state and sets field `+0x9c` to 2 | I |
| `0x7000198710` | rewrites `+0xa0` from itself, calls `f_70013f1200` | I |
| `0x7000198b28` | initialises ring object and clears `+0x688`, `+0x698` | I |
| `0x7000198b70` | releases ring buffers `+0x688`, `+0x690`, tail `f_70001982fc` | I |
| `0x7000198bf0` | grows a `0x20`-byte-stride vector, tail `f_7000198d00` | C |
| `0x7000198d00` | switches on element type 3 or 4 building ring pose | I |
| `0x7000199060` | large ring build loop calling `f_7000198d00` | H |
| `0x70001993c8` | builds the "`working avoid ring`" and handles the "`Moving avoid`" case (779 elided ops) | C |
| `0x700019a094` | handles the "`AVOID BREAKDOWN`" and "`POST AVOID IDLE`" animation states | C |
| `0x700019a410` | initialises three ring objects then tail `f_700019a530` | I |
| `0x700019a530` | initialises the ring block at object `+0x8480` with memset | C |
| `0x700019a8ac` | reads ring block `+0x8480` field `+0x30`, tails `f_7000198b70` | I |
| `0x700019aa14` | passes the sub-object at `+0x8b0` to `f_7000198500` | I |
| `0x700019aa20` | empty 16-byte stub with one caller | H |
| `0x700019aa30` | ring rebuild driver calling `f_700019a530` | H |
| `0x700019ae60` | reads pointer at `+0x858` then a hidden update | I |
| `0x700019b020` | ring rebuild using memmove and `f_700019b160` | C |
| `0x700019b160` | works on ring block at `+0x84b0`, tails `f_700019b300` | I |
| `0x700019b300` | works on ring block at `+0x8498`, calls `f_700019b930` | I |
| `0x700019b500` | builds ring block at `+0x8480`, calls `f_70001993c8` | C |
| `0x700019b700` | updates ring block at `+0x8480`, calls `f_7000199060` | I |
| `0x700019b8f0` | scans the list at `+0x8480` in 8-byte steps for a match | I |
| `0x700019b930` | ring entry update reading `LD64[x1]` | H |
| `0x700019bdd0` | handle type 0 with non-null payload predicate | I |
| `0x700019be40` | large ring evaluator, 914 hidden operations | H |
| `0x700019c260` | runner/follower update: calls `f_7000d1eaf4` on the `x1` object then drives the animation callbacks | I |
| `0x700019ccf0` | handle type 1 predicate | I |
| `0x700019cd60` | handle type 1 predicate, second copy | I |
| `0x700019cdc8` | tests flag bit 3 at `+0x18` and float `+0xac` | I |
| `0x700019ce80` | type 6 test then reads payload `+0x10` | I |
| `0x700019cf50` | handle type 6 predicate with payload | I |
| `0x700019cfd0` | handle type 6 predicate, another payload variant | I |
| `0x700019d048` | compares float `+0xac` then calls `f_7001442e18`, second copy | I |
| `0x700019d0f0` | type 1 test then byte `+0x10` of second argument | I |
| `0x700019d14c` | calls `f_700146a2b8` then tests byte `+0x10` | I |
| `0x700019d1bc` | ring update with type-3 branch, reads `LD64[x1]` | I |
| `0x700019d564` | matches id `+0xc` `0x21` guarded by global `+0x808` | I |
| `0x700019d5c4` | calls `f_700146b360` then tests byte `+0x10` | I |
| `0x700019d650` | ring allocate and init ending in `f_700019e9e0` | H |
| `0x700019dd80` | rebuilds ring block `+0x8498`, stores span at `+0x30` | I |
| `0x700019e480` | rebuilds ring block `+0x84b0`, stores span at `+0x18` | I |
| `0x700019e9e0` | `std::vector` length_error thrower for the `vector` at `+0x4c0` (3 trap sites) | C |
| `0x700019ea00` | reallocates ring vector storage then calls `f_700019e9e0` | C |
| `0x700019eb60` | very large ring build, 1236 hidden operations | H |
| `0x700019fec0` | ring interpolation pass calling `f_70001a0440` | H |
| `0x70001a0440` | lerps three floats at `+0x14`, tail `f_70000001d0` | I |
| `0x70001a06b8` | `std::vector` length_error thrower for the `vector` at `+0x4c0`, 4 callers, one trap site | C |
| `0x70001a06d0` | vtable slot 21 override: initialises the `+0x970` block then tail-calls `f_70000001d0` with `x2+0x8` | I |
| `0x70001a0890` | constructs object from three args, zeroes `+0x34` | I |
| `0x70001a0930` | reads type-6 handle `+0x148` then huge 2321-op body | I |
| `0x70001a0b00` | the big "`Working`" state fielder routine (2214 elided ops, 2419 lines) built on `f_7000184870`/f_7... | C |
| `0x70001a2dbc` | range test above 3 selecting constant `0x18` | I |
| `0x70001a2e20` | calls `f_700140f098` then tests `+0xbc` `0x11` | I |
| `0x70001a2e90` | type 5 predicate then tail `f_70014661d0` | I |
| `0x70001a2eb8` | switch on action id 3, reads global `+0x6a8` | I |
| `0x70001a2f70` | type 1 or 6 test, tail `f_700146d688` | I |
| `0x70001a3000` | type 1 or 6 test, tail `f_700146d640` | I |
| `0x70001a3090` | resolves ids `0xc378` and `0xc361`, tails `f_700143bf3c`(4) | I |
| `0x70001a30d0` | handle type 1 predicate with payload check | I |
| `0x70001a3140` | resolves id `0xc377` then calls `f_700144b270` | I |
| `0x70001a31b0` | predicate: true when the `+0x60` virtual of `f_700146c960`'s object has `+0x9c` equal to 6 | I |
| `0x70001a31f0` | handle type 1 predicate, payload variant | I |
| `0x70001a3260` | type 1 then pose calls `f_700146d7c4`, `f_700146ef64` | I |
| `0x70001a3360` | type 1 test then tail `f_700146d7c4` | I |
| `0x70001a33dc` | tests id `+0xc` non-zero with global `+0x808` guard | I |
| `0x70001a3430` | handle type 1 predicate, third payload variant | I |
| `0x70001a34b0` | type 1 test then tail `f_7001403ee0` with `0x21` check | I |
| `0x70001a3514` | animation-state switch over ids 0..`0x29` via the byte table at `+0xaf8`, dispatching to the `f_70001a`... | I |
| `0x70001a3870` | Working-state catching handler built on `f_700026b5e0` (moving catch transition) and `f_7001437410` | C |
| `0x70001a3e80` | action step with 748 hidden ops, calls `f_700021fce0` | H |
| `0x70001a45f0` | reads state `+0xb8` of the `+0x8` owner, builds the ring and plays the pose (`f_70018c1360`, `f_70013f16e0`) | I |
| `0x70001a4a40` | action step calling `f_7000184870` and `f_70001848e8` | H |
| `0x70001a4e50` | large action step, 873 hidden operations | H |
| `0x70001a5648` | Working-state transition: memsets the ring and calls `f_700135027c`/`f_70014258f0` | C |
| `0x70001a5cb0` | entry running `f_70001a0890`, `f_70001a0b00`, `f_70001a3514` in order | C |
| `0x70001a5d40` | Working-state update using `f_700016f0c0` (a `f_7000378560` wrapper) and the f_700144xxxx animation h... | C |
| `0x70001a6704` | resolves type-1 handle payload then tail `f_7001404e30` | I |
| `0x70001a67ec` | reads two floats at `+0x14`, tail `f_70014040d0` | I |
| `0x70001a684c` | big action step, 943 hidden ops, ends in `f_700144338c` | H |
| `0x70001a6ae4` | Working-state catch routine calling `f_700026b5e0` and `f_700146c628` | C |
| `0x70001a6e1c` | Working-state routine calling `f_700017fa50` and the f_70014362xx ring helpers | C |
| `0x70001a7294` | Working-state routine solving a pose through `f_700144338c`/`f_700145e788` and zeroing a vector | C |
| `0x70001a7900` | 631-line action step reading byte `+0x336` | I |
| `0x70001a8220` | action step with 413 hidden ops calling `f_7000329c4c` | H |
| `0x70001a88d0` | action step calling `f_7000188a40` and `f_7000187d20` | I |
| `0x70001a9138` | reads handle `+0x148` then calls `f_700032c764` | I |
| `0x70001a9270` | tail-calls `f_7001401ae0` after 73 hidden ops | H |
| `0x70001a93b4` | reads handle `+0x148` then a 686-op body | H |
| `0x70001a9590` | Working-state handler for the temp pitcher WP end transition (572 elided ops) | C |
| `0x70001a9f60` | handle `+0x148` lookup then 44 hidden ring ops | I |
| `0x70001aa054` | compares bytes `+0x6` and `+0x7` of the object | I |
| `0x70001aa0b4` | tests byte `+0x1f0` then calls `f_7000329cec` | I |
| `0x70001aa140` | reads handle `+0x148` then 644-op body calling `f_70014047e0` | H |
| `0x70001aa2f0` | Working-state ring builder: returns early when `x2` is null, else runs `f_700144343c`/`f_7001442e18` | C |
| `0x70001aace0` | small wrapper calling `f_700144b3c0` | I |
| `0x70001aad30` | catch update setting `x0` = 4 and computing two bools | I |
| `0x70001aaef0` | type 6 predicate then tail `f_700146a7f8` | I |
| `0x70001aaf20` | 1118 hidden ops, reads pointer at `+0x20` | H |
| `0x70001ab060` | the "`rundown catch`" handler with 21 indirect dispatch sites (1049 elided ops) | C |
| `0x70001ac1a0` | reads third-argument handle `+0x148` then a 684-op body | H |
| `0x70001ac268` | vtable slot 2 method that sets up a double play ("`setup DP`") on the `working` animation | C |
| `0x70001ac770` | animation selector: maps the `+0xbc` state (9..`0x26`) through the `+0xb34` table into `f_70013f9ea8` calls | I |
| `0x70001acd38` | matches id `+0xc` `0x61` guarded by global `+0x808` | I |
| `0x70001acd98` | true when `+0xbc` is `0x17` and `+0x0` is 0 | I |
| `0x70001acdf0` | resolves id `0xc377`, stores result at `+0x3b8` | I |
| `0x70001ace50` | huge catch-selection routine, 1345 hidden operations | H |
| `0x70001ae260` | catch-ring setup: memsets data then calls `f_70013f912c` | C |
| `0x70001ae9dc` | empty function, 5 lines: no operations (vtable `0x70021759f0` slot 0) | I |
| `0x70001ae9e0` | offsets the first argument by `+0x9d8`, 16-byte leaf | I |
| `0x70001ae9f0` | the `DP bobble catch` animation handler returning 1 (`f_70013fd260`, `f_700017df20`) | C |
| `0x70001aee70` | calls `f_70000a7770` then 50 hidden ops | I |
| `0x70001aefc0` | deflection catch: 210 hidden ops, tail `f_70005b19d0` | H |
| `0x70001af2b8` | vtable slot 2: null-checks the pair at `+0x18` and runs `f_70013576dc`/`f_7001350530` | I |
| `0x70001af39c` | deleting destructor: tail-calls operator delete (vtable `0x70021759c8` slot 1) | C |
| `0x70001af3a0` | deleting destructor: tail-calls operator delete (vtable `0x70021759f0` slot 1) | C |
| `0x70001af3a4` | empty function, 5 lines: no operations (vtable `0x70021759c8` slot 0) | I |
| `0x70001af3a8` | ctor storing argument at `+0x8` and global `+0x880` at `+0x0` | I |
| `0x70001af4f0` | getter: returns the 32-bit state at `+0x40` of the object at `+0x8` | I |
| `0x70001af4fc` | predicate: true while the `+0x40` state minus 6 is below 3, i.e. states 6..8 | I |
| `0x70001af514` | predicate: true when the `+0x40` state is below 6 | I |
| `0x70001af528` | vtable slot 5: forwards the `+0x8` owner to `f_70003488e0` then tail-calls `f_70000eb830` | I |
| `0x70001af540` | vtable slot 6: tail-calls `f_70001836c4` on the object at `+0x8` | I |
| `0x70001af548` | vtable slot 7 predicate: true when `f_7001678648`'s result has `+0x8` equal to 6 | I |
| `0x70001af568` | vtable slot 8 predicate: true when the state at `+0x8` is 7 or 8 | I |
| `0x70001af58c` | vtable slot 9 predicate: true when the `+0x8` state with its low bit cleared equals 4 | I |
| `0x70001af5b0` | vtable slot 25: one-line tail-call to `f_70018c1870` | I |
| `0x70001af5b4` | vtable slot 26: looks up the `+0x58` animation table for the `+0x40` state and combines it with f_700... | I |
| `0x70001af6ac` | vtable slot 10: bounds-tests the float at `+0x28` against `x8` and `x9` and returns a bool | I |
| `0x70001af6d4` | vtable slot 11: bounds-tests the float at `+0x28` between 20.0 and `x9` | I |
| `0x70001af6f8` | vtable slot 13: compares the `+0x1c` vector with the `+0x10` one via `f_70013f16e0` and returns the result | I |
| `0x70001af760` | vtable slot 12: the same 20.0-bounded float test on `+0x28` as slot 11 | I |
| `0x70001af784` | vtable slot 14 computes atan2f heading, tail `f_70013f1090` | C |
| `0x70001af8c0` | vtable slot 15: calls `f_70013f1130` with tuned float parameters (0.6177, 0.9) over the `+0x2c` field | I |
| `0x70001af920` | vtable slot 16: `f_70013f1130` with 0.6177/0.9688 over the `+0x2c` field | I |
| `0x70001af988` | vtable slot 17: tail-calls `f_70013f1090` with a tuned parameter block over the `+0x2c` field | I |
| `0x70001af9c8` | vtable slot 18: same tail-call to `f_70013f1090` with 0.3 instead of 0.4 as the fifth parameter | I |
| `0x70001afa08` | vtable slot 19: branches on the `+0x30` value against 0.25 before calling `f_70013f1130` | I |
| `0x70001afa98` | vtable slot 20: 0.25/0.15 parameter variant of the `+0x30` pose call | I |
| `0x70001afb60` | vtable slot 21: tail-calls `f_70013f1090` over `+0x30` with the 0.6177/0.9688 block | I |
| `0x70001afba0` | vtable slot 22: `f_70013f1090` over `+0x30` with 0.5 as the fifth parameter | I |
| `0x70001afbd8` | vtable slot 23: `f_70013f1090` over `+0x30` with the 0.6177/0.9688 parameter set | I |
| `0x70001afc18` | vtable slot 24: `f_70013f1090` over `+0x30` with 0.5 as the fifth parameter (same as slot 22) | I |
| `0x70001afc50` | empty function, 5 lines: no operations and no callers | I |
| `0x70001afc54` | empty function, 5 lines: no operations (vtable `0x7002175a18` slot 0) | I |
| `0x70001afc58` | deleting destructor: tail-calls operator delete (vtable `0x7002175a18` slot 1) | C |
| `0x70001afc5c` | virtual dispatch through slot `+0xd0` then `f_70001afdcc` | I |
| `0x70001afdcc` | guarded loop over entries at `+0x10`, exits when float count <=0 | I |
| `0x70001aff50` | zeroes stack temporaries then calls `f_70001afc5c` with two args | I |
| `0x70001aff80` | clears the `x1` output block and tail-calls the `+0xd0` vtable slot | I |
| `0x70001affc8` | clears a 32-byte output then fills it from the `+0x8` object | I |
| `0x70001b0250` | clears `x1` output block then builds result from the `+0x8` child | I |
| `0x70001b0308` | constructs the child at `+0x8`, clears `+0x20`, stores a count at `+0x34` | I |
| `0x70001b0394` | indexes the `+0x128` table by the float key at `+0x44` | I |
| `0x70001b0418` | picks `+0x728` table entry 0 or 1 from the sign of the `+0x44` float and returns its `+0x18` pointer (1... | I |
| `0x70001b0448` | finds the entry in the `+0x728` array keyed by `+0x44`, updates it | I |
| `0x70001b05f4` | clears the `+0x50` flag and starts a 15.0f timer via `f_700015518c` | I |
| `0x70001b06c0` | fetches the `+0x38` sub-object and dispatches through the `+0x760` table | I |
| `0x70001b080c` | the same `+0x728` side selection by the `+0x40` float, then calls `f_70002062e8` on the chosen entry | I |
| `0x70001b0840` | reads state words `+0x190`/`+0x198` and returns the `+0x4c0` table entry | I |
| `0x70001b08f4` | returns byte `+0x124` of the entry selected by the float at `+0x44` | I |
| `0x70001b091c` | multiply plus fma over the 12-byte `+0x718` rows, returns a float | I |
| `0x70001b0970` | returns sqrt of an fma over the 12-byte `+0x718` rows | I |
| `0x70001b09c8` | walks the `+0x128` array calling `f_7000160768` and `f_70001607a0` per entry | I |
| `0x70001b0b68` | returns pointer `+0x8` of the entry selected by the float at `+0x44` | I |
| `0x70001b0b90` | multiplies the `+0x7d4` array value at index `+0x40` by a constant | I |
| `0x70001b0bb4` | returns a value only when index `+0x40` <= 9, else 0 | I |
| `0x70001b0bec` | getter: returns the 32-bit field at `+0x0` of the object at `+0x38` (155 callers) | I |
| `0x70001b0bf8` | resolves the `+0x998` handle and returns its u16 at `+0x9a` | I |
| `0x70001b0c44` | chains the `+0x38` lookup, `f_700135359c` on `+0x10`, returns pointer `+0x190` | I |
| `0x70001b0c6c` | resolves the `+0x38` object through `f_700015518c` and returns it offset by `+0x190` (245 callers) | I |
| `0x70001b0c88` | tail-calls `f_700135027c` on the `+0x10` field of the `+0x38` child | I |
| `0x70001b0ca4` | tail-calls `f_700135751c` on the `+0x10` field of the `+0x38` child | I |
| `0x70001b0cc0` | vtable slot 3: resolves the `+0x38` object to `+0x190` and tail-calls `f_7001386034` with mode 3 | I |
| `0x70001b0cdc` | calls `f_70001b05f4`, sets byte `+0x50` to 1, then `f_70002803f0` | I |
| `0x70001b0d14` | clears the byte at `+0x50` | I |
| `0x70001b0d1c` | advances the `+0x48`/`+0x50` two-phase state using sinf and cosf | I |
| `0x70001b1064` | runs the ring phase update through `f_70001b12a0`, `f_70001b1460`, `f_70001b15a4` | I |
| `0x70001b12a0` | vector math over five f_7000010xxx helpers building a result | I |
| `0x70001b1460` | computes a heading with sinf/cosf/atan2f then calls `f_70013553f0` | I |
| `0x70001b15a4` | reads the float at `+0x4`, releases a temporary, runs the ring helpers | I |
| `0x70001b16d8` | empty function, 5 lines: no operations (vtable `0x7002175b60` slot 0) | I |
| `0x70001b16dc` | deleting destructor: tail-calls operator delete (vtable `0x7002175b60` slot 1) | C |
| `0x70001b16e0` | ring constructor: builds the base then every `+0x8f0` member component | I |
| `0x70001b1b48` | destructor: releases `+0x28` members then tail-calls base destructor `f_700016b53c` | I |
| `0x70001b1e10` | deleting destructor: calls `f_70001b1b48` then frees the object | I |
| `0x70001b1e34` | array getter: returns element `x1` of the `+0x3190` table (`0x30`-byte stride) | I |
| `0x70001b1e44` | array getter: the `+0x3190` table with a `0x30`-byte stride (3 callers) | I |
| `0x70001b1e54` | array getter: returns element `x1` of the `+0x3198` table (`0x30`-byte stride) | I |
| `0x70001b1e64` | array getter: the `+0x3198` table with a `0x30`-byte stride (2 callers) | I |
| `0x70001b1e74` | forwards the `+0x31c8` member pointer to `f_700035429c` | I |
| `0x70001b1e7c` | forwards the `+0x31c8` member pointer to `f_700035429c` | I |
| `0x70001b1e84` | array getter: returns element `x1` of the `+0x31a0` table (`0x1c`-byte stride) | I |
| `0x70001b1e94` | array getter: returns element `x1` of the `+0x31a8` table (`0x18`-byte stride) | I |
| `0x70001b1ea4` | vtable slot 2: clears the `+0x31e4` state and calls `f_70018c1360` with (0, 1.0) | I |
| `0x70001b1f4c` | one-line tail-call to `f_7000d1cd78` | I |
| `0x70001b1f50` | bounds-checked table lookup: calls `f_7000d1cd78`, rejects `x1` > `0x20`, returns 8-byte element `x1` (28... | I |
| `0x70001b1fa4` | compares the `+0x8` game-state value with 8 and returns 0 | I |
| `0x70001b1ffc` | returns pointer `+0x10` of the `+0x18` child, or 0 | I |
| `0x70001b202c` | forwards the `+0x8` child and the caller key to `f_700015a95c` | I |
| `0x70001b2064` | forwards the `+0x8` child to `f_700015e5a8` | I |
| `0x70001b20a0` | calls `f_7000205f00` with the caller key when the singleton exists | I |
| `0x70001b20fc` | tail-forwards the `+0x8` child to `f_7000165c54` | I |
| `0x70001b2120` | tail-forwards the `+0x8` child to `f_7000165c80` | I |
| `0x70001b2144` | passes the `+0x40` key of the second object to `f_7000167c4c` | I |
| `0x70001b2184` | getter: byte `+0x18` of the `+0x3188` sub-object | I |
| `0x70001b2190` | getter: byte `+0x19` of the `+0x3188` sub-object | I |
| `0x70001b219c` | getter: the 64-bit pointer at `+0x8` of the `+0x3188` sub-object (22 callers) | I |
| `0x70001b21a8` | getter: byte `+0x14` of the `+0x3188` sub-object (30 callers) | I |
| `0x70001b21b4` | tail-forwards the `+0x8` child to `f_700015ef90` | I |
| `0x70001b21d8` | getter: the 32-bit field at `+0x10` of the `+0x3188` sub-object (75 callers) | I |
| `0x70001b21e4` | dispatches on the `0x13f` key and clears a flag byte afterwards | I |
| `0x70001b2508` | vtable slot 3: builds the `+0x98` sub-object's data after the `f_70000a7360` test (`f_7000a58368`, f_70... | I |
| `0x70001b26e4` | vtable slot 4: tears down the `+0x1720`, `+0x3188` and `+0x31c0` members and clears a flag | I |
| `0x70001b27e8` | empty function, 5 lines: no operations (vtable `0x7002175b90` slot 5) | I |
| `0x70001b27ec` | fielder decision: tests `f_70000a7620` flags then runs `f_70001b29c4` and `f_70001b39c0` | I |
| `0x70001b29c4` | checks `f_70000a7360` then reads the `+0xf18` slot | I |
| `0x70001b2a90` | returns the `+0x1728` fallback when the `+0x3188` pointer is null | I |
| `0x70001b2aa8` | returns the `+0x1728` fallback when the `+0x3188` pointer is null | I |
| `0x70001b2ac0` | allocates the `+0x8f0` component and initialises it with `f_70001d80ec` | I |
| `0x70001b2b74` | replaces the pointer at `+0x0` and releases the old via `f_70001d8ab4` | I |
| `0x70001b2c20` | allocates the `+0x8f0` component and initialises it with `f_700020c3cc` | I |
| `0x70001b2cd4` | replaces the pointer at `+0x0` and destroys the old with `f_700020c7bc` | I |
| `0x70001b2d80` | allocates the `+0x8f0` component and initialises it with `f_7000259ac0` | I |
| `0x70001b2e40` | allocates the `+0x8f0` component and initialises it with `f_70002432d0` | I |
| `0x70001b2f00` | allocates the `+0x8f0` component and initialises it with `f_7000243b30` | I |
| `0x70001b2fb4` | replaces the pointer at `+0x0` and destroys the old with `f_7000243ba8` | I |
| `0x70001b3060` | allocates the `+0x8f0` component and initialises it with `f_7000262b68` | I |
| `0x70001b3120` | allocates the `+0x8f0` component and initialises it with `f_70003540e0` | I |
| `0x70001b31d4` | replaces the pointer at `+0x0` and destroys the old with `f_7000354110` | I |
| `0x70001b3280` | allocates the `+0x8f0` component and initialises it with `f_700020e144` | I |
| `0x70001b3334` | replaces the pointer at `+0x0` and destroys the old with `f_700020e1e8` | I |
| `0x70001b33e0` | allocates the `+0x8f0` component and initialises it with `f_70003a7b98` | I |
| `0x70001b3494` | replaces the pointer at `+0x0` and destroys the old with `f_70003a7ca4` | I |
| `0x70001b3540` | emits two `f_70005e6830` messages, ids `0xa3` and `0xe2` | I |
| `0x70001b36c0` | tests bit (1<<id at `+0x700`) against a `0x1a`-wide mask | I |
| `0x70001b3960` | resets `+0x10`/`+0x14` then dispatches through `[x8+0x18]` | I |
| `0x70001b39c0` | switches on byte `+0x30` and calls `f_70001b3d78` and `f_70001c0c9c` | I |
| `0x70001b3d78` | resolves a global with `f_70000a77f0` then queries `f_7000203b5c` and `f_7000203b7c` | I |
| `0x70001b3ea0` | memsets a large record then fills it by the `+0xb` kind switch | I |
| `0x70001b4650` | builds a record and checks the `f_7000349ad8` lookup before finishing | I |
| `0x70001b4a3c` | converts the event and stores a byte through the pointer at `+0x14` | I |
| `0x70001b4e1c` | dispatches on the `+0x16` kind byte and tail-calls `f_7000574c40` | I |
| `0x70001b50a0` | base-runner event handler: emits a "`BASE_NULL`" log line for the state at `+0x1e530` and advances... | C |
| `0x70001b5410` | main ring per-frame update driving `f_70001b7760`, `f_70001b7ac4`, `f_70001b7d80`, `f_70001b7ec0` | I |
| `0x70001b7370` | runs the `+0x1e520` sub-object through `f_70001b7ec0` | I |
| `0x70001b74c8` | evaluates the `+0x1e000` sub-state and returns code 4 on one path | I |
| `0x70001b7760` | guard test via `f_700032b648` then updates the `+0x1e558` state | I |
| `0x70001b7ac4` | switches on the `+0xbc` action id, case 0xf | I |
| `0x70001b7c9c` | reads the pointer at `+0x1e548` and calls `f_7000185794` | I |
| `0x70001b7d80` | reads the `+0x818` slot and updates through `f_7000329ec4` and `f_7000329cc4` | I |
| `0x70001b7e80` | compares distances via `f_7000de8290` and returns 0 or 1 | I |
| `0x70001b7ec0` | dispatches on the byte at `x2` into the ring sub-updaters | I |
| `0x70001b811c` | tests the `working throw ring` bit at `+0x541` and returns the throw distance from `f_7000181788` | C |
| `0x70001b8224` | runs the catch and hold update, choosing a value by float test | I |
| `0x70001b8600` | reads the argument id at `+0x4` and calls `f_70001b89a0` and `f_70001b8a40` | I |
| `0x70001b89a0` | returns true when `+0xbc` is `0x1f` and the `+0x10` bit is set | I |
| `0x70001b8a40` | tests `+0xbc` equals `0x1f` plus the `+0x10` bit, second variant | I |
| `0x70001b8acc` | picks a candidate by comparing its `+0x18` field with 3 | I |
| `0x70001b8e94` | tests `+0x174` equals 3 then tail-calls `f_7000184938` | I |
| `0x70001b8f14` | early-outs on the `+0x1e` byte then switches over a 4-way action code | I |
| `0x70001b94c0` | compares byte `+0x15` of the `+0x10` child with `x1`[0] | I |
| `0x70001b9510` | updates the `+0x1e000` state through `f_700032a3c4` and `f_700033a5f0` | I |
| `0x70001b967c` | sets the `+0x4f` flag after running the ring phase helpers | I |
| `0x70001b9b64` | largest ring updater: switches on action, calls `f_700032a9e4` and `f_700032b640` | I |
| `0x70001bb29c` | compares the `+0x1e558` pointer with `x1` and rebuilds it | I |
| `0x70001bb3c0` | range-checks `+0xbc` minus 6 and tests byte `+0x13` against `0x58` | I |
| `0x70001bb444` | resets the `+0x1e538` block and queries `f_70001b20fc` and `f_70001b2120` | I |
| `0x70001bb580` | takes the kind-6 `+0x148` record then tail-calls `f_7001469ddc` | I |
| `0x70001bb5b0` | takes the kind-6 `+0x148` record then tail-calls `f_7001469e84` | I |
| `0x70001bb5e0` | chains `f_7001460f8c` then tail-calls `f_70014602f4` | I |
| `0x70001bb610` | handles the `+0x148` record with kind 1, then further work | I |
| `0x70001bb674` | resolves the `working throw ring` entry at `+0x6a8+0x8` and calls `f_70001b202c`/`f_7001460f8c` | C |
| `0x70001bb7c0` | computes an angle with atan2f when the `+0x4c0` state equals 1 | I |
| `0x70001bb8b0` | checks `+0x310` in 9..10 then compares a 1.5f threshold | I |
| `0x70001bb974` | large `Working`-state fielder driver (2123 lines, 1923 elided ops) built on `f_7000394930`/`f_700015`... | C |
| `0x70001bd824` | returns 1 when the `+0x1e000` state float test succeeds | I |
| `0x70001bda4c` | reads the `+0x1e558` pointer and calls `f_70001b0c6c` when set | I |
| `0x70001bdb00` | tests the `+0x148` record with kind 0 and non-null data | I |
| `0x70001bdb70` | takes the kind-6 `+0x148` record then tail-calls `f_7001469d50` | I |
| `0x70001bdba0` | tests a flag bit in byte `+0x10` of the `f_7001460f8c` result | I |
| `0x70001bdc10` | takes the kind-0 `+0x148` record then tail-calls `f_70013f8878` | I |
| `0x70001bdc40` | converts the `f_7000329fb8` result to float and compares via `f_7000de8290` | I |
| `0x70001bdc80` | compares the `+0xc` child field with the `+0x9e8` value | I |
| `0x70001bdcd0` | wraps the `+0x8` index modulo the `+0x100` limit and reads `+0xc0`[index] | I |
| `0x70001bdd6c` | returns true unless the child kind equals 7 near `+0x9e8` | I |
| `0x70001bdee0` | requires kind 0 with a `+0x10` pointer and the `+0x13` byte mask | I |
| `0x70001bdf80` | picks a flag by comparing the action id with 4 | I |
| `0x70001be1fc` | counts ring entries, incrementing except for states 1 and 8 | I |
| `0x70001be8c0` | checks the u16 tag `0xd78` on the `+0x10` child | I |
| `0x70001be960` | gates on bytes `+0x1c` and `+0x20` then compares `f_70001a2dbc` with 6 | I |
| `0x70001bea30` | updates the ring state, checking the masked byte against `0x58` | I |
| `0x70001bec5c` | early-outs unless `+0x1e558` has byte `+0x1c` and a pointer | I |
| `0x70001bedf4` | huge ring decision routine comparing against the `f_700033a5f0` result | I |

</details>
<details>
<summary><code>0x70001c0000</code> to <code>0x70001fffff</code> · 343 functions</summary>

| Address | Role | Tag |
|---|---|---|
| `0x70001c0a8c` | queries `f_7000185794` with 0 and 1, returns bit 0 | I |
| `0x70001c0ad0` | scales the `f_7000217a30` float by the value at `x19` | I |
| `0x70001c0b30` | virtual call via `+0x60` then checks byte `+0x9` equals 0xa | I |
| `0x70001c0c40` | scales the `f_7000217a30` float using the `f_70002179d0` getter | I |
| `0x70001c0c9c` | rebuilds the record with `f_70001b3ea0` then formats a from-to message | C |
| `0x70001c0cdc` | resets the three play-candidate tag rings at `+0x0`, `+0xf28`, `+0x1e50` | C |
| `0x70001c0e68` | constructs a play candidate tag record: clears `+0x0`/`+0x8`, stores the id at `+0x4` and memsets the ring | C |
| `0x70001c10c4` | initialises the play candidate tag from `x1`/`x2` and builds its nested ring (`f_700033a5f0`) | C |
| `0x70001c137c` | constructor: base, ring at `+0x8`, memset, then the `+0x3210` block | I |
| `0x70001c143c` | destructor: frees `+0x35c0` and `+0x35f0` then tail-calls `f_70001b1b48` | I |
| `0x70001c1490` | allocates `0x35f8` bytes then runs the constructor `f_70001c137c` | I |
| `0x70001c1540` | handles the `STEAL`/HIT/`BATTER`-`SWING` candidate set for event `0x11e` (`f_70001c1d90`, `f_7000231000`) | C |
| `0x70001c1cb0` | destroys the `+0xa60` object then tail-calls `f_700023114c` | I |
| `0x70001c1d3c` | calls the `+0xa60` object's `+0x10` virtual, reads the `+0x700` entry, then tail-calls `f_700023114c` | I |
| `0x70001c1d90` | range-checks the id 6..`0x2d6` then switches via a `+0xf06` table | I |
| `0x70001c223c` | play-result builder: calls the `+0x6a8` holder's `+0x20` virtual and fills the result via `f_70000a777`... | I |
| `0x70001c2384` | checks the `+0x3010` counter and dispatches on the `+0x700` id | I |
| `0x70001c246c` | reads byte `+0x2a` and the `+0x3210` block, calls `f_70001c8500` | I |
| `0x70001c2630` | event handler driving `f_70001c3a4c` and `f_70001c39dc` plus global lookups | I |
| `0x70001c2d80` | loads the `+0x0` handler then calls `f_70001c2630` and `f_7000348f8c` | I |
| `0x70001c2f74` | clears pointers `+0x8`..`+0xd8` and stamps a constant at `+0x8` | I |
| `0x70001c2fb8` | clears `+0x14` and sets state `+0xd0`=2 when the `+0xd18` mask matches | I |
| `0x70001c315c` | returns early unless the `+0xd18` bit is set, then tests below 2 | I |
| `0x70001c32d8` | clears `+0x14` and `+0xd4`/`+0xd8` and stores a new `+0xd0` state | I |
| `0x70001c34c0` | resets `+0x10`/`+0x14` and the `+0xd0` state block | I |
| `0x70001c3620` | indexes `0x790`-byte rows by (`x9` & `0x7f`) then calls `f_7001341c20` | I |
| `0x70001c3710` | on flag, calls `f_70002062e8` then clears the `+0xb8`/`+0xc8` pairs | I |
| `0x70001c3820` | same flag-gated `f_70002062e8` call, returns 0 | I |
| `0x70001c3930` | increments the counter then reinitialises the `+0x28`..`+0x48` handles | I |
| `0x70001c39dc` | bumps the `0x790`-row counter and calls `f_70001c3620` | I |
| `0x70001c3a4c` | chooses a phase code from `+0x16e` then calls `f_70001c3b44` | I |
| `0x70001c3b44` | batter evaluation entry: reads the `+0x750` holder and dispatches `f_70001c3710`/`f_70001c3820` by its... | I |
| `0x70001c3d14` | large `+0x750`-keyed evaluation selecting between two float results (408 elided ops) | I |
| `0x70001c4460` | big per-frame update calling `f_70001c3820` and the global accessors | I |
| `0x70001c4e20` | computes a pitch result through `f_70002803f0`/`f_700028f77c` then the f_70001c3xxx helpers | I |
| `0x70001c5110` | the big pitch-outcome routine (1441 lines, 1269 elided ops) driving `f_70001c65c4`/`f_70001c6764` | I |
| `0x70001c65c4` | returns 1 when the `f_700032a130` record differs from the argument | I |
| `0x70001c6694` | builds a `0x1000`/`0x4000`/`0x8000` mask for the `+0xd18` flags | I |
| `0x70001c6714` | tests bit `0x400` via `f_70001c315c` and masks the result out | I |
| `0x70001c6764` | gated by `f_70000a77b0`, walks the `+0x128` list via `f_70003387f0` | I |
| `0x70001c68e0` | sub-constructor: base at `+0x8`, clears `+0x10`, builds `+0x18` | I |
| `0x70001c69f8` | stores `x1` into `+0x210[x2]` or clears the `+0x210`..`+0x228` block | I |
| `0x70001c6a5c` | destructor: installs the `+0xea0+0x10` vtable and frees `+0x278` | I |
| `0x70001c6ac0` | deleting destructor: calls `f_70001c6a5c` then frees the object | I |
| `0x70001c6ae4` | tests flag bits in the `+0xd60` dword array indexed by `x0` | I |
| `0x70001c6b10` | uses the `+0x90` sub-object and updates through `f_7000339338` | I |
| `0x70001c6bc0` | reads the `+0x700` id, calls `f_70000a82e0`, compares `+0x14` above 0 | I |
| `0x70001c6d80` | if `+0x1f0` is set, forwards the `+0x90` sub-object to `f_7000339338` | I |
| `0x70001c6de0` | stores the resulting byte into `+0x288` after the global lookup | I |
| `0x70001c6f84` | vtable slot 2: refreshes the `+0x90` helper and caches its boolean at `+0x288` | I |
| `0x70001c6fb8` | range-checks the id against `0x21e` and `0x292` then tail-calls `f_700033940c` | I |
| `0x70001c7360` | forwards the `+0x90` member to `f_700033940c` | I |
| `0x70001c7368` | ANDs the `f_70000b43b0` result with `x1` and stores byte `+0x2a9` | I |
| `0x70001c7394` | forwards the `+0x90` member to `f_7000339344` | I |
| `0x70001c739c` | forwards the `+0x90` member to `f_7000338b38` | I |
| `0x70001c73a4` | forwards the `+0x90` member to `f_70003394d4` | I |
| `0x70001c73ac` | forwards the `+0x90` member to `f_7000338b38`; 3 trap sites sit in the body | I |
| `0x70001c73c0` | vtable slot 3: unless the `+0x289` flag is set, runs the pitch evaluation and the state`-0xe` branch | I |
| `0x70001c78d0` | tests flag `+0x1f0`, saves registers, stores `x20` at `+0x210` | I |
| `0x70001c8390` | reads `+0x1f0` and `+0x8` flags, returns boolean | I |
| `0x70001c8444` | calls `f_70000b43b0` then tests byte `+0x2a9`, returns bool | I |
| `0x70001c8474` | tests `f_70000a75a0` result, reads 16-bit field at `+0xe` | I |
| `0x70001c8500` | classifies state from `+0x1f0`, `+0x8` and byte `+0xdb` | I |
| `0x70001c85e4` | vtable slot 4: resets `+0x80`/`+0x88` and reinitialises the `+0x90` helper (`f_70000c5834`, `f_7000338f88`) | I |
| `0x70001c877c` | vtable slot 5: checks the `+0x98` holder then runs the squeeze-play or reanalyze-pitch paths | I |
| `0x70001c891c` | decides and logs the squeeze play, returning the resulting field choice | C |
| `0x70001c8adc` | returns (`x20` and 1) after checking `f_70000a7f40` | I |
| `0x70001c8b30` | squeeze play: clears `+0x28`, scales floats, calls `f_70001c8d1c` | I |
| `0x70001c8d1c` | computes squeeze-play motion floats, calls `f_70001ebd90` | I |
| `0x70001c8f30` | calls `f_7000d1cd98` then tail-calls `f_7000205960` | I |
| `0x70001c8f44` | advances runner state, calls `f_70001c94c4` and `f_70001b1f4c` | I |
| `0x70001c9304` | reads vector at `+0x710`, calls `f_7001687d50` and `f_70013f1050` | I |
| `0x70001c94c4` | tests object `+0x818` field `+0x18` and returns boolean | I |
| `0x70001c9594` | zeroes `+0x4` and `+0x8`, calls `f_70000bd358` and `f_700032a148` | I |
| `0x70001c97e0` | forwards object at `+0x278` to `f_70001cf420` | I |
| `0x70001c97e8` | forwards object at `+0x278` to `f_70001cf374` | I |
| `0x70001c97f0` | forwards `+0x278` to `f_70001cf388`, then `f_7000d1cd98` | I |
| `0x70001c97f8` | getter: returns the pointer at `+0x278` | I |
| `0x70001c9800` | one-line tail-call to `f_7000d1cd98` | I |
| `0x70001c9804` | calls `f_700016c1f8` with 1 and stores result at `[x19]` | I |
| `0x70001c9840` | destructor body: resets vtable, frees member at `+0x18` | I |
| `0x70001c9878` | destructor: calls `f_70001c9840` then frees the object | I |
| `0x70001c989c` | initialises struct fields `+0x10` through `+0x4c` | I |
| `0x70001c9908` | memsets `0x528` bytes and sets dword `+0x8` to `0x2ed` | I |
| `0x70001c9964` | empty function, 5 lines: cleanup hook that the slot 2 destructor calls before freeing | I |
| `0x70001c9968` | destructor: calls `f_70001c9964` then frees the object | I |
| `0x70001c998c` | reads state `+0x590`, calls `f_7000d1cd98` and `f_70005e72c0` | I |
| `0x70001c9cdc` | copies records with memcpy after a sign test on `x3` | I |
| `0x70001c9df0` | lookup: key `0x1f` maps to id `0x1c6` (else `0x1c7`) and fills the out record at `x2` | I |
| `0x70001c9e68` | vtable slot 0: matches events with `+0x8` == `0x71` and `+0x590` == 4, storing the outcome at `+0x14` | I |
| `0x70001c9f10` | vtable slot 1: returns 1 for event ids `0x215`/`0x13f` (storing `x8` at `+0x14`), 0 when `+0x540` is 1 | I |
| `0x70001c9f48` | vtable slot 2: returns 1 and stores `x9` at `+0x14` when the event id is `0x224` | I |
| `0x70001c9f68` | vtable slot 3: the same 1-with-store test for event id `0x2a3` | I |
| `0x70001c9f88` | vtable slot 4: matches event `0x283` together with `+0x2c` == 1 and `+0x594` == 1 | I |
| `0x70001c9fdc` | vtable slot 5: matches event `0x28a` together with `+0x2c` == 1 after `f_70016703f0` | I |
| `0x70001ca07c` | vtable slot 6: matches event id `0x3a` or `0x213` and reads the `+0x700` table | I |
| `0x70001ca0d4` | vtable slot 7: handles the `+0x590` index range `0x1c`..`0x3b` via `f_7001665970`/`f_700165b6d8` | I |
| `0x70001ca3bc` | vtable slot 8: matches event ids `0x47` and `0x60` and calls `f_7001669d88` | I |
| `0x70001ca468` | vtable slot 9: matches `+0x590` == 4 with `+0x540` == 8 and runs `f_7000d45934`/`f_7000206020` | I |
| `0x70001ca650` | vtable slot 10: the event`-0x60` branch, calling `f_7001669de0` and `f_7000de816c` | I |
| `0x70001ca8c8` | vtable slot 11: another event`-0x60` handler using `f_7001669de0` and `f_7000de8094` | I |
| `0x70001caab8` | vtable handler: compares `+0x8` with `0x60`, stores result at `+0x18` | I |
| `0x70001cac50` | vtable slot 13 of 30 (`0x70022b4de0`): compares the float at `+0x598` with `x0` and branches; 2 indirec... | I |
| `0x70001caff4` | vtable slot 14 handler: returns unless the event at `x1` has type `0x60`, then runs the type`-0x60` rec... | I |
| `0x70001cb28c` | vtable slot 15: walks entries storing the loop index at `+0x4` and 13 at `+0x14`, one indirect call p... | I |
| `0x70001cb67c` | vtable slot 16: bounds-checks the `+0x590` selector (`x8+0x1c` vs `0x20`) then runs the entry lookup | I |
| `0x70001cb874` | vtable slot 17: handles the type`-0x60` record, clears the `+0x14` counter and returns 1 | I |
| `0x70001cbd68` | vtable slot 18: same `+0x590` selector check, then resolves the entry through `f_70001b0c6c` and f_70... | I |
| `0x70001cbe5c` | vtable slot 19: fetches the `+0x8` sub-object via `f_70016703f0` then dispatches the `+0x590` selector | I |
| `0x70001cc580` | vtable slot 20: reads the `+0x6a8` pointer with constant `0x3210`, stores `f_700032a000`'s result at +0... | I |
| `0x70001cc7ac` | queries `f_70016703f0` and `f_7001678648`, calls `f_700016d198` | I |
| `0x70001cc880` | vtable slot 21: early-outs on the `f_70001cc7ac` predicate, else recomputes `+0x18` via `f_700032a000`... | I |
| `0x70001cca94` | vtable slot 22: skips the update when `f_70001cc7ac`() is true, else reads the `+0x590` state and ret... | I |
| `0x70001ccc48` | vtable slot 23: same predicate guard, then `f_700032a000`'s result stored at `+0x18` and return 1 | I |
| `0x70001cce1c` | vtable slot 24: predicate guard, calls `f_700032a3ac` then `f_700032a000` and stores the result at `+0x18` | I |
| `0x70001cd050` | vtable slot 25: returns 0 when `f_70001cc7ac`() is set, else reads the `f_70016703f0` sub-object and... | I |
| `0x70001cd244` | vtable slot 26: caches the `+0x8` sub-object via `f_70016703f0`, stores `f_700032a000` at `+0x18`, returns 1 | I |
| `0x70001cd440` | vtable slot 27: predicate guard then the `f_70001c97f8` and `f_70000c3070` helper path | I |
| `0x70001cd588` | vtable slot 28: same guard as slot 27 but calls `f_700032a000` instead of `f_70001c97f8` | I |
| `0x70001cd6b8` | vtable slot 29: bails out when `f_70001cc7ac`() is set or the `+0x590` state equals 3 | I |
| `0x70001cd79c` | queries `f_70016703f0` then branches on a float compare | I |
| `0x70001cda90` | queries object then calls `f_70003497ac` with (1,0) | I |
| `0x70001cdc14` | checks byte `+0x32d` then calls `f_700032a9e4` and `f_70000c38a0` | I |
| `0x70001cdfa0` | allocates `0x58`-byte node, calls `f_70001c9804` and `f_700016c248` | I |
| `0x70001ce4b4` | calls `f_7000276d88`(`0x14`) and `f_7001442e18` on a local | I |
| `0x70001ce638` | constructs sub-object: memset, `f_70001c9908`, tail `f_70001ce4b4` | I |
| `0x70001ce970` | memsets a region then tail-calls `f_70001c9964` | I |
| `0x70001cea94` | opcode dispatcher for selector `0xef` with sub-code at `+0xc` (`0x13`), tail-calling `f_70001cf39c`; 4 in... | I |
| `0x70001cec88` | queries feature flags `0x3a` and `0x213` through `f_70005e69d0` on the `+0x8d0` service, then tails to f_... | I |
| `0x70001cf094` | gates on `f_70000a7360` then calls `f_70001c998c` and `f_70001cf1c0` | I |
| `0x70001cf1c0` | ring buffer maintenance: memmove then memset via `f_70001c97f0` | I |
| `0x70001cf374` | indexes array of `0x5a8`-byte elements | I |
| `0x70001cf388` | indexes array of `0x5a8`-byte elements | I |
| `0x70001cf39c` | reads dword `+0x120` and calls `f_70017651d0`(`0x1f`) | I |
| `0x70001cf420` | returns the pointer at `x0` + `x1`*8; unchecked pointer-array element getter | I |
| `0x70001cf428` | forwards object `+0x60` and id `+0x40` to `f_70001b1e44` | I |
| `0x70001cf470` | clears a `0x14`-byte struct and calls `f_700055a810`(1) | I |
| `0x70001cf4e4` | forwards `+0xa60` object and dword `+0x10` to `f_70001b1f50` | I |
| `0x70001cf500` | looks up table `+0x6a8` and calls `f_700143c0e0` | I |
| `0x70001cf714` | returns early when `+0x1730` is null, else calls `f_70001cf500` | I |
| `0x70001cf860` | validates group record and calls `f_70001cf714`, `f_70001b0b68` | I |
| `0x70001cfb64` | large play state machine branching on play type and pitch state | I |
| `0x70001d2ba4` | tests dword `+0xc` against 5 and 3, returns boolean | I |
| `0x70001d2cec` | tests byte `+0x3b` after `f_70003488ec` lookup | I |
| `0x70001d2f88` | compares floats and drives `f_7000185448` and `f_7001442e18` | I |
| `0x70001d364c` | loads table `+0x6a8` and forwards dword `+0x10` | I |
| `0x70001d37dc` | forwards `+0x6a8` object with dword `+0x10` to `f_70001b1f50` | I |
| `0x70001d3864` | compares two floats and returns boolean via `f_700032a7ec` | I |
| `0x70001d3b94` | stores argument at `[x0]` and byte result at `+0x50` | I |
| `0x70001d3cec` | reads `+0x30` object, zeroes `+0x1c`, calls `f_700166a640` | I |
| `0x70001d3ed4` | branches on `+0x1c`==2 and calls `f_7000349ad8`, `f_70001d4950` | I |
| `0x70001d42c8` | checks `+0x18`==2 and count, tail-calls `f_700032b790` | I |
| `0x70001d43f8` | loops calling `f_70003497ac` while `+0x18` is 3 | I |
| `0x70001d44a8` | waits on `+0x18`==0 and a 3.0 float, calls `f_70001d4bb0` | I |
| `0x70001d455c` | loads `+0x20` object and calls `f_70001849b4`, `f_7001436c00` | I |
| `0x70001d4788` | tests `+0x18`==1 with `+0x1c`==4, calls `f_70000c1230` | I |
| `0x70001d4868` | tests `+0x18`==4, `+0x4c`==6 and calls `f_700032a7f4` | I |
| `0x70001d4950` | validates object at `+0x40` then calls `f_7000349ad8` | I |
| `0x70001d4a8c` | reads byte `+0x48` and object `+0x40`, calls `f_700032cf44` | I |
| `0x70001d4bb0` | stores arguments at `+0x20` and `+0x28`, calls `f_7000348a88` | I |
| `0x70001d4ce0` | compares a float with 0 and calls `f_700143bf44` | I |
| `0x70001d4f70` | gates on `f_7000197234` then calls `f_7000349ad8` and `f_70001b21a8` | I |
| `0x70001d51e0` | early-outs on argument checks then calls `f_700143cc88` | I |
| `0x70001d5260` | calls `f_70013f16e0` on object at `+0x718+0x30` | I |
| `0x70001d5390` | reads float `+0x3ac` and calls `f_700166ed40`, clears `[x19]` | I |
| `0x70001d5490` | queries `f_70016703f0` then `f_70003488a8` and `f_7000348c08` | I |
| `0x70001d5750` | tests `+0x300`==3 and `+0x30c` bits, calls `f_7000349ad8` | I |
| `0x70001d57f0` | large dispatcher on byte `+0xb` over play events | I |
| `0x70001d73a0` | checks `+0xc`==3 then calls `f_70000c2edc` and `f_7000197234` | I |
| `0x70001d7440` | follows `+0x8` and `+0x60`, tests pointer `+0x1728` | I |
| `0x70001d7500` | tests type `+0x8`==6 then tail-calls `f_7001468f04` | I |
| `0x70001d7560` | tests sub-object `+0x148` for type 6 and non-null | I |
| `0x70001d75d0` | walks vtable slot `+0xc` and pointer `+0x808` | I |
| `0x70001d7660` | checks byte `+0xb` in range `0x2b` to `0x2d` | I |
| `0x70001d76e0` | reads `+0x128` and calls `f_7000d1f624`, `f_7000205698` | I |
| `0x70001d7760` | tests argument 1 and `+0x300`==3, calls `f_70000c4290` | I |
| `0x70001d7900` | compares `f_7001667c80` result with 8 and stores dword | I |
| `0x70001d7980` | null-checks object then calls `f_700166ed40` and `f_7000de8094` | I |
| `0x70001d7c60` | tests `+0x8`==6 then calls `f_70014697cc` | I |
| `0x70001d7ca0` | checks object flag and vtable slot `+0xc` value | I |
| `0x70001d7d30` | walks `+0x8` and calls `f_7001657330`, `f_70000c4290` | I |
| `0x70001d7e90` | tests `+0x8`==1 and walks object at `+0x10` | I |
| `0x70001d7fe0` | tests `+0x148` type 5 then tails `f_70014661d0` | I |
| `0x70001d8010` | tests `+0x148` type 5 then tails `f_7001466228` | I |
| `0x70001d8038` | formats the runner-inheritance log line with the "`for runner from %s`" format, using "... | C |
| `0x70001d80ec` | zeroes fields and calls `f_70005e6830` with mode 6 | I |
| `0x70001d8534` | builds request record and calls `f_70001d80ec`, `f_70001c8500` | I |
| `0x70001d8ab4` | creates UI elements `0x38`, `0x3e`, `0x2b7` via `f_70005e69d0` | I |
| `0x70001d8ce0` | locks, calls `f_70001d80ec`, then unlocks with `f_700055a810` | I |
| `0x70001d8d10` | scans bytes with memchr then rebuilds runners via `f_70001d8fd0` | I |
| `0x70001d8fd0` | memsets a buffer and calls `f_7000206020`, `f_70005e6b40` | I |
| `0x70001d9158` | computes heading with atan2f and calls `f_700146ff90` | I |
| `0x70001d95f0` | computes a base-runner position from the 12-byte `+0x718` rows | I |
| `0x70001d967c` | computes fielder and runner geometry via six f_700146xxxx helpers | I |
| `0x70001d9c60` | calls `f_70001da16c` and blends positions through `f_7001443d68` | I |
| `0x70001da16c` | atan2f heading computation with the f_70013f0xxx vector helpers | I |
| `0x70001da5cc` | updates runner progress via the f_70000c2xxx helpers | I |
| `0x70001da850` | takes the kind-6 `+0x148` record and calls `f_700146cac4` | I |
| `0x70001da900` | takes the kind-6 `+0x148` record and calls `f_700146cc84` | I |
| `0x70001da9b0` | takes the kind-6 `+0x148` record and calls `f_700146cb54` | I |
| `0x70001daa60` | takes the kind-6 `+0x148` record and calls `f_700146cc3c` | I |
| `0x70001dab10` | takes the kind-6 `+0x148` record and calls `f_700146cb0c` | I |
| `0x70001dabc0` | returns early when the `+0x48` field equals `0x11`, else runs geometry | I |
| `0x70001dacfc` | builds a heading from sinf and cosf then calls `f_70001da16c` | I |
| `0x70001daff0` | shared runner-position update calling `f_70001d9c60` and `f_70001da16c` | I |
| `0x70001db434` | calls `f_70001d967c` after `f_700055a810`, reading `+0x0` | I |
| `0x70001db5d4` | calls `f_70001da5cc` with a stack flag byte set to 1 | I |
| `0x70001db600` | logs "`Pitch History Initialized!`", allocates the `0xfa8`-byte pitch-history object and stores it... | C |
| `0x70001db644` | frees the `+0xc70` object then calls `f_70001db6a4` | I |
| `0x70001db6a4` | rebuilds the `+0x19f8` pitch-history block through `f_70005e69d0` | I |
| `0x70001db950` | returns the pitch-history singleton pointer kept at global`+0xb68`; 206 callers | I |
| `0x70001db960` | duplicate global`+0xb68` getter, used by the simulated-game log path | I |
| `0x70001db970` | clears the `+0x19f8` pitch-history block with memset and `f_70001dbcd0` | I |
| `0x70001dbcd0` | memsets a `0x40002`-byte region then stores a pointer at `+0xfb` | I |
| `0x70001dc0d4` | rebuilds the pitch history at `+0x19f8`, calling `f_70001dc520` for the empty case | C |
| `0x70001dc520` | memsets the pitch list and writes the "`no pitches thrown`" notice, then tails to `f_70001ded70` | C |
| `0x70001dc820` | copies simulated plays into the game log, printing "Fast forward: `%d` plays copied from `SimLog` to... | C |
| `0x70001dcce0` | `SetPitchInfo`: asserts the game state is valid, writes the pitch record and tails to `f_70001e2498` | C |
| `0x70001dd438` | main at-bat resolution: the pickoff/prediction checks, logging "Runner was out on a pickoff, even... | C |
| `0x70001ded70` | walks the record once and calls `f_70018c1360` | I |
| `0x70001def74` | reads the `+0x1eaac4` sim block and calls `f_70002059d0` | I |
| `0x70001df0fc` | indexes `0x2ed4`-byte sim rows by bit 0, reads `+0x1eb204` | I |
| `0x70001df150` | copies byte `+0x34` of the selected sim row out to `x4` | I |
| `0x70001df238` | large sim-history event handler updating the `+0x1e9000` record | I |
| `0x70001e0a2c` | reads the event type at `+0xe` and branches on `0x4f` | I |
| `0x70001e0e90` | walks the `SimLog`/`SimHistory` stream applying each event, warning "`Unhandled SimHistory event!`" f... | C |
| `0x70001e1a84` | packs two fields into the u16 at `+0x9` then tail-calls `f_70001f54d4` | I |
| `0x70001e1ab8` | validates a substitution event, printing "Invalid sub attempted! Bad event sent" and "... | C |
| `0x70001e1c24` | hashes the `+0x8` value into bytes `+0x0` and `+0x3`, tail-calls `f_70001f54d4` | I |
| `0x70001e1ca8` | packs hash and 7-bit field into `+0x1` and `+0x9`, tail `f_70001f54d4` | I |
| `0x70001e1d40` | walks the `+0x900` list via four f_7001854xxx readers | I |
| `0x70001e23d8` | clamps the dword at `+0x0` or `+0x4` chosen by `x1` to `0x1fff` | I |
| `0x70001e23f8` | decodes flags packed in the 64-bit word at `+0x21` | I |
| `0x70001e244c` | tests the `+0x1e9ac4` count and a second argument then indexes | I |
| `0x70001e2498` | classifies swing timing ("`Just Early`", "`Perfect`", "`Late`") and fills the contact record for... | C |
| `0x70001e3d88` | returns the pitch-history base `+0x925c` while `+0x19f8` is set | I |
| `0x70001e3ddc` | builder reading the `+0x688` table via the f_70000axxxx helpers | I |
| `0x70001e3f98` | returns an offset into the `+0x1e9ac4` block, 0 when `+0x19f8` is clear | I |
| `0x70001e4018` | `StartPlay`: warns on a double start and begins the play from the `+0xef0` state and the `+0x19f8` flag | C |
| `0x70001e4500` | resolves a batted ball into its play result and checks the scorer, warning "... | C |
| `0x70001e64bc` | returns `x0`-1 for non-negative input, else the complement of `x0` | I |
| `0x70001e64cc` | early-outs unless the flags at `+0x8` and `+0x5b` are set | I |
| `0x70001e6c3c` | runs the steal-attempt resolution and stops at the "`Forced steal breakpoint`" | C |
| `0x70001e73d4` | builds the at-bat record then tail-calls `f_70001ded70` | I |
| `0x70001e7780` | dispatch gated on the `+0x19f8` byte that reads the `+0x1e9000`/`+0xac4` play record and tails to f_700... | I |
| `0x70001e7b40` | large at-bat event handler calling `f_70002e2348` and `f_70000bb658` | I |
| `0x70001e86e8` | walks play-record entries, calling `f_70002008b0` and `f_7000200a50` per entry | I |
| `0x70001e8834` | builds the play-by-play sentence for an at-bat ("`fouls off`", "`stole 3rd.`", "... | C |
| `0x70001ea600` | predicate comparing `x1` with 7, 1, 0 and `x0` with 3 | I |
| `0x70001ea690` | formats text into a 128-byte buffer with vsnprintf | C |
| `0x70001ea714` | stores 1 at `+0x1eb021` unless `x1` is nonzero | I |
| `0x70001ea740` | pickoff-out handler reading [x`+0x688`], calls `f_7000d1cd98` and subhandlers | I |
| `0x70001eaa00` | converts a float to int, stores it at `+0x60` | I |
| `0x70001eb150` | builds a string with strlen/memmove, then tail-calls `f_70001ebb4c` | C |
| `0x70001ebb4c` | returns 0 when two `f_70000a8770` codes are 3 or 0 | I |
| `0x70001ebbc0` | returns constant zero; no operations | I |
| `0x70001ebbc8` | maps ids 8..`0x19` through a `0xab`-byte table | I |
| `0x70001ebc20` | maps `x0` to a `0x19`-byte record offset, special-cases 0xf and `0x10` | I |
| `0x70001ebc58` | bit-tests arguments, walks records, returns `x8`+5 | I |
| `0x70001ebd4c` | returns 0.5f unless `f_70001ebc58` yields 16, else tail `f_70013f1090` | I |
| `0x70001ebd90` | compares an `f_70000a8930` result against -0.25f, returns boolean | I |
| `0x70001ebdcc` | checks sign bit at `+0x1eb1b4` then updates play records | I |
| `0x70001ebfdc` | dispatch keyed on `x0`-8, calls `f_70002e2348` and `f_70000ab050` | I |
| `0x70001ec180` | rounds a float to int via plus/minus 0.5f then truncates | I |
| `0x70001ec2b4` | guarded update of the structure at `+0x1eb1c4` | I |
| `0x70001ec3ec` | computes play results via `f_70001ec600`, compares with 0.5f | I |
| `0x70001ec600` | sums floats across the array starting at `+0x925c` | I |
| `0x70001ec970` | sets flag bits at `+0x9`, then tail-calls `f_70001f54d4` | I |
| `0x70001eca20` | negates a value from `[x0]` and calls `f_7000202030` | I |
| `0x70001ecb08` | increments batter records via `f_7001824b74` with 5 then 6 | I |
| `0x70001ecb90` | library code the map labels tinyexr (EXR writer), not game logic | C |
| `0x70001f5000` | clears `+0xb0`, measures strings with strlen, tail `f_70001f53c8` | C |
| `0x70001f53c8` | empty function, 5 lines: prologue and return only, no operations | I |
| `0x70001f53cc` | returns the 32-bit plate-appearance id at this`+0x1e9ac4` (offset built as `0x9ac4` / `0x1e0000`) | I |
| `0x70001f53dc` | indexes a count at `+0x1e9ac4` and returns `+0x925c` offset | I |
| `0x70001f5410` | clamps a count to `0x1fff` then computes an array index | I |
| `0x70001f5454` | returns the record at `+0x925c` after a rank check | I |
| `0x70001f5480` | counts non-null pointers at `+0x10`, `+0x18`, `+0x20` | I |
| `0x70001f54d4` | updates the runner record at `+0x1e9ac4` via `f_7000d1e798` | I |
| `0x70001f5658` | stores a byte at `+0x4` and flag bits at `+0x9` | I |
| `0x70001f56f0` | sets fields at `+0x0` and `+0x9` then tail-calls `f_70001f54d4` | I |
| `0x70001f5790` | writes bytes at `+0x0`, `+0x5`, `+0x8` then tail `f_70001f54d4` | I |
| `0x70001f5820` | packs argument bits into `+0x6` then tail-calls `f_70001f54d4` | I |
| `0x70001f58b4` | clamps the index to 15 and loads a pointer from `+0xf68` | I |
| `0x70001f58e0` | formats the game-log inning header "`Inning %d:`" and per-play text with "`(Throw Hand: %d).`" | C |
| `0x70001f7450` | bounds-checked pointer lookup in the array at `+0x228` | I |
| `0x70001f7470` | returns 0: constant stub used by the franchise-options and unused-perk-list checks | I |
| `0x70001f7478` | reads a counter at `+0x1e9b18` and returns count+1 | I |
| `0x70001f7720` | forwards four arguments to `f_7000d1e798` and `f_7000d1e7b8` | I |
| `0x70001f78c0` | large event transition calling `f_7000d1e798` and `f_70013f1050` | I |
| `0x70001f7bd0` | 3209-line resumable state machine with a `pc` jump table via `rt_dispatch`; obfuscated literals "... | C |
| `0x70001f94c0` | converts a signed 16-bit value to float and divides by 10000 | I |
| `0x70001f94dc` | returns a 16-bit field plus a float-dependent offset | I |
| `0x70001f9560` | clears a large block with memset and initialises lists | C |
| `0x70001fb5b0` | memset then builds a text descriptor via `f_7000d1e798` | C |
| `0x70001fbbd4` | event handler testing flags at `+0x8`, copying fields into `x1` | I |
| `0x70001fbd80` | writes the pitch description into `x1`: pitch type ("`fastball`", "`splitter`") and location ("... | C |
| `0x70001fc09c` | indexes the pointer array at `+0xf90` by a byte at `+0xf08` | I |
| `0x70001fc0c0` | walks `0x50`-byte entries at `+0x1e9984`, stores a count at `+0x24` | I |
| `0x70001fc168` | pitch-info writer that validates the state through `f_70001fc654` (`GetSectorInfo`) and stores its re... | C |
| `0x70001fc550` | computes a record address with strides `0x2ed4`/`0x8e38`, loads 32 bits | I |
| `0x70001fc598` | bounds-checks arguments then returns the `+0x1eb20c` record | I |
| `0x70001fc5f4` | divides `x2` by 10 via `0xcccccccd` and indexes `0x50`-byte records | I |
| `0x70001fc654` | `GetSectorInfo`: resolves the current batter/sector and asserts when there is no batter | C |
| `0x70001fc7f0` | table lookup at `+0x4d0` for `x0` in 1..4, default `0x4000` | I |
| `0x70001fc820` | converts a signed 16-bit value to float and divides it | I |
| `0x70001fc838` | reads bit 58 of the flags word at `+0x21` | I |
| `0x70001fc8c4` | reads bit 59 of the flags word at `+0x21` | I |
| `0x70001fc950` | reads bit 62 of the flags word at `+0x21` | I |
| `0x70001fc9dc` | reads bit 50 of the flags word at `+0x21` | I |
| `0x70001fca68` | tests bits 60-61 of the flags word at `+0x21` | I |
| `0x70001fcb4c` | returns true when bits 60-61 at `+0x21` equal `x9` | I |
| `0x70001fcbf0` | second test of bits 60-61 at `+0x21` | I |
| `0x70001fcc94` | returns true when all `x9` bits are clear at `+0x21` | I |
| `0x70001fcd30` | tests the `0x38` mask of the byte at `+0x41` | I |
| `0x70001fcdc4` | reads bit 57 of the flags word at `+0x21` | I |
| `0x70001fce50` | reads bit 51 of the flags word at `+0x21` | I |
| `0x70001fcedc` | reads bit 1 of the byte at `+0x42` | I |
| `0x70001fcf68` | reads bit 3 of the byte at `+0x43` | I |
| `0x70001fcff4` | reads bit 7 of the byte at `+0x42` | I |
| `0x70001fd080` | reads bit 6 of the byte at `+0x42` | I |
| `0x70001fd0ec` | reads bit 3 of `+0x5b` unless the `+0x40` flag is set | I |
| `0x70001fd1bc` | reads bit 4 of `+0x5b` unless the `+0x3a` flag is set | I |
| `0x70001fd2a4` | reads bit 2 of the byte at `+0x43` | I |
| `0x70001fd330` | reads bit 4 of the 16-bit field at `+0x50` | I |
| `0x70001fd3bc` | reads bit 5 of the 16-bit field at `+0x50` | I |
| `0x70001fd448` | reads bit 7 of the 16-bit field at `+0x50` | I |
| `0x70001fd4d4` | reads bit 6 of the 16-bit field at `+0x50` | I |
| `0x70001fd560` | reads bit 8 of the 16-bit field at `+0x50` | I |
| `0x70001fd5ec` | reads bit 5 of the byte at `+0x3e` | I |
| `0x70001fd678` | tests the `0xe0` mask of the byte at `+0x40` | I |
| `0x70001fd70c` | compound predicate over `+0x21` bits and `+0x5b` bit 3 | I |
| `0x70001fd9a0` | compound predicate over the `+0x21`, `+0x41`, `+0x43` flags | I |
| `0x70001fdb94` | reads bit 9 of the flag word at `+0xa7b` | I |
| `0x70001fdbb8` | returns bit 9 of the 16-bit flags word at global`+0xa7b` (ROR32 by 9, masked to 1 bit) | I |
| `0x70001fdbcc` | tests bits `0x480` of the flag word at `+0xa7b` | I |
| `0x70001fdbf0` | forwards `x1`/`x2` into `f_7000d1e798` and post-processes | I |
| `0x70001fdd50` | looks up the object at `+0xda0` and calls `f_700181cac4` | I |
| `0x70001fdeb0` | large scoring routine walking box-score entries via `f_700184abb4` | I |
| `0x70001fe1e8` | maps a hit result code to its text ("`Single`", "`Double`", "`Triple`", "`Home Run`") into the ca... | C |
| `0x70001fe3e4` | maps an out/walk result code to its text ("`Groundout`", "`Popout`", "`Intentional Walk`", "... | C |
| `0x70001fe6c0` | assembles the completed at-bat's result text ("`Two-Run Home Run`") and pushes it into the game log | C |
| `0x70001fffc0` | formats into a 32-byte buffer with vsnprintf | C |

</details>
<details>
<summary><code>0x7000200000</code> to <code>0x700023ffff</code> · 801 functions</summary>

| Address | Role | Tag |
|---|---|---|
| `0x7000200044` | formats into a 64-byte buffer with vsnprintf | C |
| `0x70002000c8` | zeroes a `0x108`-byte block, frees it, tail `f_70005e6830` | C |
| `0x7000200198` | forwarder: tail-calls `f_7001824b74` with selector `0x13` | I |
| `0x70002001a0` | resets the vector at `+0x218`/`+0x210` and frees `+0x228` | C |
| `0x7000200260` | zeroes `0x108` bytes and frees the array at `+0x228` | C |
| `0x70002002d8` | bounds-checked lookup in the pointer array at `+0x238` | I |
| `0x7000200300` | zeroes a `0x528`-byte state block and resets fields | C |
| `0x7000200670` | copies `0x2c`-byte records in a loop | I |
| `0x70002008b0` | indexes the stride`-0x20000` table at `+0x40108`, returns a pair | I |
| `0x7000200a50` | writes the `0x70`-offset record in the stride`-0x20000` table | I |
| `0x7000200f14` | empty body, no operations | H |
| `0x7000200f20` | allocates and zeroes a new object with operator new | C |
| `0x70002010cc` | state routine querying subsystem `0xc377` via `f_700143bf44` | I |
| `0x70002018c0` | iterates the list at `+0xfb0` and frees entries | I |
| `0x7000201b00` | checks flags at `+0x126`/`+0x127` then updates UI panels | I |
| `0x7000201dbc` | clears `+0x174` and tail-calls `f_700186aa90` with id `+0x120` | I |
| `0x7000201e64` | calls `f_70019c7290` and reads `+0x18` of the result | I |
| `0x7000202030` | returns element `x1` of the pointer array at this`+0x18`; 38 callers | I |
| `0x7000202040` | guarded teardown of the sub-object at `+0x18` | I |
| `0x7000202230` | loops 33 slots from `+0x18` to `+0x120` calling `f_70001550c0` | I |
| `0x7000202290` | loops `+0x18`..`+0x120` calling `f_7000284fc4` | I |
| `0x70002022f0` | 905-line dispatcher gated on the byte at `x2+0x124`, calling `f_7000194b74` with selector `0x22b`; 9 in... | I |
| `0x7000202f40` | stores an id at `+0x584` of a hash-computed node | I |
| `0x70002030d0` | reads the id at `+0x120` and re-registers it | I |
| `0x7000203238` | guarded call through `+0x28` then `+0x10` into `f_700018514c` | I |
| `0x7000203310` | iterates the list at `[x0]` dispatching events | I |
| `0x7000203890` | copies the list at `+0x130` via `f_700154104c` | I |
| `0x7000203964` | copies a string with memmove and rethrows through `f_70000e3894` | C |
| `0x7000203a58` | stores a pointer at `+0x0` then destroys via `f_70015410b4` | I |
| `0x7000203ab0` | reads `+0x124`/`+0x126` then calls `f_70003057c0` and `f_7000317098` | I |
| `0x7000203b5c` | returns `+0x126` when `+0x124` is zero or `x1` is set | I |
| `0x7000203b7c` | returns 8 or 9 based on the `+0x124`/`+0x126` flags | I |
| `0x7000203bb0` | large menu action handler dispatching through `f_7000569060` | I |
| `0x7000204804` | checks the flag at `+0x17c` and calls `f_700016edd4` | I |
| `0x70002048d0` | builds a UI list from `+0x15c` using `f_7001730ec4` | I |
| `0x7000204bc0` | walks the list at `+0x230` building menu entries | I |
| `0x7000204dd8` | guarded call to `f_700016f034` when `+0x18` and `+0x20` are set | I |
| `0x7000204e50` | throw-cancel dispatcher logging the thrower and dispatching | C |
| `0x70002052a0` | dispatches a throw cancel, logging "--- `DISPATCHING` throw cancel - thrower = %s, target = %s" | C |
| `0x7000205444` | returns the pointer at `+0x1730` of the global at `+0xa60` | I |
| `0x7000205460` | builds a flag query from `+0x124`/`+0x126`, calls `f_7000569060` | I |
| `0x700020557c` | resolves `+0xd8` then `+0x10` and calls `f_7000569060` | I |
| `0x7000205698` | checks `+0x128` and `+0x130` ranges then tail-calls `f_70002081b0` | I |
| `0x70002056d0` | zeroes `+0x20` of the caller's struct, calls the virtual method at vtable`+0xb0`, then tails to f_700... | I |
| `0x700020584c` | per-player update keyed on id+1 through the `+0x6b8` object | I |
| `0x7000205960` | selects slot 8 or 9 from flags then reads `+0x130` | I |
| `0x70002059bc` | two-level getter: entry `x1` at `+0x18`, its `+0x10` object, returns the `+0x130` field | I |
| `0x70002059d0` | reduces `+0x150` plus `x1` with a magic-multiply remainder | I |
| `0x70002059f8` | sets `+0x14c` to 1 and dispatches id `+0x120` | I |
| `0x7000205afc` | advances the index at `+0x158` and clears `+0x154` | I |
| `0x7000205b74` | resolves the object at `+0x998` for id `+0x120` | I |
| `0x7000205bd0` | looks up slot `x1` at `+0x18` and null-checks it | I |
| `0x7000205d2c` | reads flags at `+0x300`/`+0x30c` and calls `f_70003497ac` | I |
| `0x7000205ec8` | tail-calls `f_70001b21d8` on the global's `+0x8` | I |
| `0x7000205edc` | returns the byte at [this`+0x8`]`+0x19`; small field getter with 6 callers | I |
| `0x7000205ee8` | returns the byte at `+0x1a` of the object at `[x0+0x8]` | I |
| `0x7000205f00` | indexes 12-byte records and calls `f_70001b0c6c` | I |
| `0x7000205ff8` | returns the 12-byte record at `+0x184` + `x1`*12 | I |
| `0x7000206008` | resolves the object at `+0x6a8` then returns `+0x158` | I |
| `0x7000206020` | returns the address [this`+0x8`]->`+0x10` + `0x158`; address-of getter with 73 callers | I |
| `0x7000206034` | resolves the slot index at `+0x158` to its `+0x130` object | I |
| `0x700020604c` | resolves index `+0x164` down to the `+0xf8` field | I |
| `0x7000206064` | returns the `+0xf8` field of the object reached through `+0x20` then its `+0x10` | I |
| `0x7000206074` | returns `+0x148` of slot `x1`, else `+0xf0` of slot 0 | I |
| `0x7000206094` | returns the `+0xf0` field of the [`+0x18`]->`+0x10` object; 55 callers use it as a service lookup | I |
| `0x70002060a4` | returns `+0x100` of slot `x1`, else zero | I |
| `0x70002060c4` | calls `f_7000206118` with (`0x18`,`0x1a`) when `+0x17c` set | I |
| `0x7000206118` | builds a panel from slot `x1` then tail-calls `f_70002048d0` | I |
| `0x700020623c` | chooses panel ids `0x19`/`0x1b` then tail-calls `f_70002048d0` | I |
| `0x70002062c4` | closes one of two panels, clearing `+0x180` or `+0x17c` | I |
| `0x70002062e8` | reads `+0x128` and re-registers the mode with `f_7001824b74` | I |
| `0x7000206438` | stores mode `+0x125`, count `+0x128` and limit `+0x130` | I |
| `0x700020645c` | clears `+0x126` and tail-calls `f_7000202f40` with `+0x150` | I |
| `0x7000206468` | per-slot update using the mode byte at `+0x125` | I |
| `0x7000206654` | resolves the `+0x998` object for id `+0x120` and reads back | I |
| `0x7000206698` | ball update reading `+0x700` and calling `f_7000d438d4` | I |
| `0x7000206920` | resets the list at `+0x90` with count `+0x1f0` | I |
| `0x70002069dc` | tail-calls `f_70001c8500` on the global at `+0x3210` | I |
| `0x70002069f8` | toggles the boolean byte at `+0x124` | I |
| `0x7000206a08` | notifies the `+0x18` sub-object via `f_700015540c` | I |
| `0x7000206c3c` | reads bit 1 of the byte at `+0x15` after `f_70001b080c` | I |
| `0x7000206c78` | large UI state update driven by `f_70001667c80` | I |
| `0x700020764c` | tail-calls `f_700017ffa8` on the `+0x18` sub-object | I |
| `0x7000207720` | resolves id `+0x120` and updates the node at `+0x150` | I |
| `0x70002077d8` | reads the 16-bit field at `+0x130` of the `+0x998` object | I |
| `0x700020782c` | true when slot `x1`'s `+0x170` field equals `0x10` | I |
| `0x7000207860` | checks the `+0x148` entry type 6 then calls `f_7000146bd24` | I |
| `0x7000207920` | validates a record: type 0, non-null, `+0x5` nonzero | I |
| `0x70002079d0` | returns true for records whose type at `+0x8` is 1 | I |
| `0x7000207a40` | checks type 1 at `+0x8` then a payload field | I |
| `0x7000207ab0` | third validator for type-1 records | I |
| `0x7000207b20` | fourth validator for type-1 records | I |
| `0x7000207b88` | compares a position against the `+0x78c` vector | I |
| `0x7000207be4` | returns constant zero; no operations | I |
| `0x7000207bec` | or-combines two predicates from `f_70002ea378` | I |
| `0x7000207cf4` | true when slot `x1`'s `+0x170` field equals `0x14` | I |
| `0x7000207d20` | tail-calls `f_7000280404` on `+0x130` of the `+0x158` slot | I |
| `0x7000207d40` | tail-calls `f_70001b0bb4` on the `+0xf0` pointer | I |
| `0x7000207d5c` | forwards `x1`/`x2` to `f_700032d2e8` after `f_70001559e8` | I |
| `0x7000207dc0` | resets the controller at `+0x660` to state 3 | I |
| `0x7000207e60` | loops slots `+0x18`..`+0x120` calling `f_70001441108` | I |
| `0x7000207eb8` | empty function, 5 lines: prologue and return only; its one caller is the "main" routine | I |
| `0x7000207ebc` | destructor storing a vtable pointer then deleting members | I |
| `0x7000207f1c` | deleting destructor for vtable `0x7002175f78` (slot 1): tail to operator delete | C |
| `0x7000207f20` | vtable slot 2 factory allocating `0x10` bytes, returns 1 | C |
| `0x7000207f54` | vtable slot 3 of `0x7002175f78`: writes the this`+0xf78` pointer and its `+0x8` member into the two wor... | I |
| `0x7000207f6c` | empty function, 5 lines: prologue and return only (slot 4 no-op of `0x7002175f78`) | I |
| `0x7000207f70` | second deleting destructor of `0x7002175f78` (slot 5): tail to operator delete | C |
| `0x7000207f74` | slot 6 of `0x7002175f78`: clamps the `x1` index to the `+0x210` count minus one and reseeks via f_70001... | I |
| `0x7000208004` | deleting destructor for vtable `0x7002175fc0` (slot 1): tail to operator delete | C |
| `0x7000208008` | vtable slot 2 factory allocating `0x10` bytes for `+0xfc0` | C |
| `0x700020803c` | slot 3 of `0x7002175fc0`: writes the this`+0xfc0` pointer and its `+0x8` member at `x1` | I |
| `0x7000208054` | empty function, 5 lines: prologue and return only (slot 4 of `0x7002175fc0`) | I |
| `0x7000208058` | deleting destructor, slot 5 of `0x7002175fc0`: tail to operator delete | C |
| `0x700020805c` | slot 6 of `0x7002175fc0`: clamps `x1` against the `+0x108` count minus one, then `f_7000155218`/`f_7000155`... | I |
| `0x70002080d8` | deleting destructor for vtable `0x7002176008` (slot 1): tail to operator delete | C |
| `0x70002080dc` | vtable slot 2 factory allocating `0x10` bytes for `+0x8` | C |
| `0x7000208110` | slot 3 of `0x7002176008`: writes this`+0x8` as base pointer plus the `+0x8` member at `x1` | I |
| `0x7000208128` | empty function, 5 lines: prologue and return only (slot 4 of `0x7002176008`) | I |
| `0x700020812c` | deleting destructor, slot 5 of `0x7002176008`: tail to operator delete | C |
| `0x7000208130` | slot 6 of `0x7002176008`: the same `+0x108` clamp as its `0x7002175fc0` twin, calling `f_7000155218`/f_70... | I |
| `0x70002081b0` | body of the throw-cancel loop: steps `f_7000208b80`/`f_7000208cc0`/`f_7000208ea0` until it stores the t... | I |
| `0x7000208a70` | container helper calling `f_7000208ea0` then `f_7000329fb8` | I |
| `0x7000208b80` | container node link helper calling `f_7000329fb8` | I |
| `0x7000208cc0` | ordered-container insert comparing node keys then relinking | I |
| `0x7000208ea0` | tree insertion helper calling `f_7000208b80` | I |
| `0x7000208f6c` | initialises a record with four 1000.0f keys | I |
| `0x7000208fa8` | initialises a record with sort keys of 1000.0 | I |
| `0x7000208fe4` | tail-calls `f_70001b1f50` with the id at `+0x8` | I |
| `0x7000209000` | throw state update on the `+0x6a8` object | I |
| `0x7000209380` | guarded sequence driven by `f_700013f7280` | I |
| `0x7000209578` | dispatches on the id at `+0x8` of the `+0x6a8` object | I |
| `0x7000209650` | large fielder animation driver reading the flag at `+0x32d` | I |
| `0x700020a3e0` | checks subsystem `0xc378` then tail-calls `f_700143bf3c` | I |
| `0x700020a420` | builds a catch request from animation data | I |
| `0x700020a63c` | reads the fielder at `+0x6a8` and cues animation | I |
| `0x700020a7f0` | swing timing comparing a delta against 0.5f | I |
| `0x700020aad4` | fake-cutoff catch routine building blend weights | I |
| `0x700020b024` | arms the fielder at `+0x6a8` with a throw target | I |
| `0x700020b240` | reads a `0x70`-stride record and sets fielder animation | I |
| `0x700020b430` | branches on an `f_70001667c80` result of 0..8 | I |
| `0x700020b5e0` | handles an `f_70001662598` result of 0..8 | I |
| `0x700020b6a0` | true when `f_70001664f40` and `f_70001667c80` both succeed | I |
| `0x700020b700` | tests bitmask `0x46` against the state at `+0x300` | I |
| `0x700020b830` | checks `+0x20` then forwards `LD64[x1+0x128]` to `f_70000bfdf8` | I |
| `0x700020b8f0` | resolves the "`Loco Ring`" locator and drives the `f_70013fd570` animation path; returns 1 | C |
| `0x700020bfb0` | flag test then calls `f_70000c1230` and `f_7000329cc4` | I |
| `0x700020c130` | reads `[x0+0x10]+0x560` and calls `f_70002179d0` with `x0`=4 | I |
| `0x700020c240` | reads byte flags `+0x41` and `+0x43` then returns 0 | I |
| `0x700020c2a0` | reads ints `+0x300` and `+0x310` then calls `f_7001668dc0` | I |
| `0x700020c3c8` | empty function, 5 lines: prologue and return only; called from the "RoleCutoff working ring" setup | I |
| `0x700020c3cc` | calls `f_7000208f6c` at +0/`+0x30`/`+0x60` then tail `f_70005e6830` | I |
| `0x700020c598` | initialises records at `+0x110`..`+0x190` and zeroes `+0x121`/`+0x151` | I |
| `0x700020c6dc` | builds id `0x11b2` and calls `f_70002310a4` | I |
| `0x700020c7bc` | requests objects `0x3e`, `0x41` and `0x2b7` via `f_70005e69d0` | I |
| `0x700020c8c0` | large frame step: memset, init via `f_700020c598`, loops entries | I |
| `0x700020d2b0` | calls `f_70002310a4` and sets byte `+0x3c` to 1 | I |
| `0x700020d330` | resolves an entry from `+0xa60` via `f_70001b21d8`, returns index | I |
| `0x700020d450` | calls `f_700020d330` and `f_70000c2edc` over a list | I |
| `0x700020d76c` | if byte `+0x3c` set, runs `f_700020d450` then `f_700020d96c` | I |
| `0x700020d96c` | calls `f_700055a810`, `f_70000c577c` then `f_700020dd0c` | I |
| `0x700020dd0c` | switches on `LD32[x1+0x40]` dispatching to `f_700020e4b4` | I |
| `0x700020e144` | calls `f_700020e3d0` then tail-constructs element `0x54` | I |
| `0x700020e1e8` | destroys element `0x54` and frees it | I |
| `0x700020e2f0` | zeroes the `0x20`-byte record at `LD64[x0]` and clears `+0x1c` | I |
| `0x700020e374` | forwards the object at +0 to `f_700020d76c` | I |
| `0x700020e37c` | selects `+0x8` or `+0x14` field then reads `+0x34` to `+0x20` | I |
| `0x700020e398` | returns the 32-bit field at [this]`+0x30` | I |
| `0x700020e3a4` | returns the byte flag at [this]`+0x35` | I |
| `0x700020e3b0` | returns the byte flag at [this]`+0x34`; sibling of the `+0x35` getter, two callers | I |
| `0x700020e3bc` | returns the pointer at [this]`+0x20`; two unreachable trap sites follow the load | I |
| `0x700020e3d0` | allocates a node copying object`+0x8f0` and `+0xd08` | I |
| `0x700020e4b4` | large per-frame update ending in tail `f_700020f298` | I |
| `0x700020f0b0` | slot 2 of `0x7002176050`: virtual call at vtable`+0x40`, then returns whether the result lies within... | I |
| `0x700020f148` | slot 2 of `0x7002176078`: virtual call at vtable`+0x40`, then tests the result for 9 (`x0`-6 == 3) | I |
| `0x700020f188` | vtable thunk of `0x70021760a0`: tail-dispatches to the virtual method at vtable`+0x48` | I |
| `0x700020f198` | slot 2 of `0x70021760c8`: virtual call at `+0x40` then a range test over 6..8; returns 0 by default | I |
| `0x700020f290` | sets a flag: tail-calls `f_700020f298` with `x1`=1 | I |
| `0x700020f298` | walks a list via `LD64[x0]` and recurses to `f_700020f298` | I |
| `0x700020f544` | clears the same flag: tail-calls `f_700020f298` with `x1`=0 | I |
| `0x700020f54c` | virtual call through slot `+0xa8` then `f_7000349ad8` | I |
| `0x700020f630` | compares a float and returns 0 or 1 after `f_700020fd28` | I |
| `0x700020f990` | maps `f_700020fd28` result to 3 or 5 | I |
| `0x700020f9b4` | virtual dispatch `+0xa8` then `f_7001657330` and `f_700165e710` | I |
| `0x700020fa64` | predicate: virtual call at vtable`+0x20` then 11 indirect calls into the `f_700020f298`/`f_700020f630`... | I |
| `0x700020fbe0` | virtual call through `+0x18` on `LD64[x0]` | I |
| `0x700020fd28` | queries `f_700020fdc8` and `f_7000d1cd78`, returns float compare | I |
| `0x700020fdc8` | tests `+0x300`==1 and `+0x310`==2, calls `f_70013f16e0` | I |
| `0x700020fe6c` | reads `+0xe70` object's `+0x24` and calls `f_70001b09c8` | I |
| `0x700020ff48` | deleting destructor, slot 1 of `0x7002176050`: tail to operator delete | C |
| `0x700020ff4c` | empty function, 5 lines: prologue and return only (slot 0 of `0x7002176050`) | I |
| `0x700020ff50` | deleting destructor, slot 1 of `0x7002176078`: tail to operator delete | C |
| `0x700020ff54` | deleting destructor, slot 1 of `0x70021760a0`: tail to operator delete | C |
| `0x700020ff58` | empty function, 5 lines: prologue and return only (slot 0 of `0x70021760a0`) | I |
| `0x700020ff5c` | deleting destructor, slot 1 of the 12-slot `0x70021760c8` table: tail to operator delete | C |
| `0x700020ff60` | empty function, 5 lines: prologue and return only (slot 3 of `0x70021760c8`) | I |
| `0x700020ff64` | empty function, 5 lines: prologue and return only (slot 4 of `0x70021760c8`) | I |
| `0x700020ff68` | empty function, 5 lines: prologue and return only (slot 5 of `0x70021760c8`) | I |
| `0x700020ff6c` | empty function, 5 lines: prologue and return only (slot 6 of `0x70021760c8`) | I |
| `0x700020ff70` | empty function, 5 lines: prologue and return only (slot 7 of `0x70021760c8`) | I |
| `0x700020ff74` | empty function, 5 lines: prologue and return only (slot 8 of `0x70021760c8`) | I |
| `0x700020ff78` | empty function, 5 lines: prologue and return only (slot 9 of `0x70021760c8`) | I |
| `0x700020ff7c` | empty function, 5 lines: prologue and return only (slot 10 of `0x70021760c8`) | I |
| `0x700020ff80` | empty function, 5 lines: prologue and return only (slot 11 of `0x70021760c8`) | I |
| `0x700020ff84` | deleting destructor, slot 1 of `0x7002176138`: tail to operator delete | C |
| `0x700020ff88` | vtable thunk of `0x7002176138`: tail-dispatches to the virtual method at vtable`+0x60` | I |
| `0x700020ff98` | empty function, 5 lines: prologue and return only (slot 0 of `0x7002176138`) | I |
| `0x700020ff9c` | deleting destructor, slot 1 of `0x7002176160`: tail to operator delete | C |
| `0x700020ffa0` | slot 2 of `0x7002176160`: makes two virtual calls (vtable`+0x10`, then `+0x50` on the result) and retur... | I |
| `0x7000210004` | slot 2 of `0x70021762b8`: ANDs `f_70000c4290`(sub,1) with `f_70000c4290`(sub,2); boolean | I |
| `0x7000210068` | vtable slot 3 reader of `+0x1728`, returns -1.0f | I |
| `0x7000210310` | slot 4 of `0x70021762b8`: passes the `+0x60` pointer to `f_70001b21d8` and returns its result | I |
| `0x700021031c` | slot 2 of `0x7002176248`: derives a bool from the `+0x300` mode, `+0x310` and `+0x30c` fields of the `+0x8`... | I |
| `0x7000210354` | slot 3 of `0x7002176248`: votes a mode bit by shifting `0x46` right by the `+0x300` mode value | I |
| `0x7000210374` | slot 4 of `0x7002176248`: forwards the `+0x8` sub-object to `f_700166a51c` | I |
| `0x700021037c` | slot 5 of `0x7002176248`: with the `+0x32d` flag set, compares the floats at `+0x370`/`+0x374` and the +0... | I |
| `0x70002103c0` | slot 6 of `0x7002176248`: returns 1 when the float at `+0x3ac` is >= 0 | I |
| `0x70002103d8` | slot 7 of `0x7002176248`: returns the float stored at `+0x374` | I |
| `0x70002103e4` | slot 8 of `0x7002176248`: returns the float stored at `+0x36c` | I |
| `0x70002103f0` | slot 9 of `0x7002176248`: calls `f_7001665e08` on the `+0x8` sub-object with `x1`=1 | I |
| `0x70002103fc` | slot 10 of `0x7002176248`: two calls of `f_700165c5a8` then returns the four floats at obj`+0x40` | I |
| `0x7000210454` | slot 11 of `0x7002176248`: returns the float at obj`+0x8c`, or -1.0f when the lookup fails | I |
| `0x7000210498` | stores [`+0x50`]`+0x10` at +0 and compares a float | I |
| `0x7000210508` | slot 4 of `0x7002176188`: forwards the `+0x58` field of the inner `+0x8` object to `f_70000b6a44` | I |
| `0x7000210518` | slot 5 of `0x7002176188`: resolves `f_70001b0b68` and returns its `+0x1b` byte flag | I |
| `0x7000210534` | slot 6 of `0x7002176188`: same lookup, returns the `+0x19` byte flag | I |
| `0x7000210550` | slot 7 of `0x7002176188`: same lookup, returns the `+0x1a` byte flag | I |
| `0x700021056c` | slot 8 of `0x7002176188`: returns the 32-bit value at [this`+0x8`]`+0x40` | I |
| `0x7000210578` | slot 13 of `0x7002176188`: if `f_7000348a88`(sub,1) then the `+0x335` byte of `f_70003488c8`'s result, el... | I |
| `0x70002105c8` | slot 14 of `0x7002176188`: tail-calls `f_70003488a8` on the `+0x8` sub-object | I |
| `0x70002105d0` | slot 15 of `0x7002176188`: tail-calls `f_7000348a88`(sub-object, 1) | I |
| `0x70002105dc` | slot 16 of `0x7002176188`: inspects the `+0x148` sub-list (count `+0x8`, pointer `+0x10`) and tests the e... | I |
| `0x7000210644` | slot 17 of `0x7002176188`: virtual call at vtable`+0x50` then an FMA/MUL comparison; returns a bool | I |
| `0x70002106c8` | slot 19 of `0x7002176188`: virtual call at vtable`+0x68`; if set takes the `f_7001665e08` path, else ta... | I |
| `0x7000210710` | slot 20 of `0x7002176188`: tail-calls `f_7000210068` on this`+0x20` (the embedded `0x70021762b8` table) | I |
| `0x7000210718` | slot 12 of `0x7002176188`: virtual call at `+0x50` and a float multiply/FMA, with a 0 return for non-... | I |
| `0x700021082c` | slot 10 of `0x7002176188`: resolves `f_7000349ad8` and compares the `+0xc` mode of its result; returns... | I |
| `0x7000210900` | vtable slot 9: lookup via `f_70001b21d8` then frees itself | I |
| `0x70002109d0` | slot 11 of `0x7002176188`: the same `f_7000349ad8` lookup with a longer body; returns 0 when the entr... | I |
| `0x7000210b14` | slot 18 of `0x7002176188`: resolves `f_7000349ad8` then consults `f_70003488c8` and `f_70001b09c8` | I |
| `0x7000210cf4` | empty function, 5 lines: prologue and return only (slot 0 of the `0x7002176248` table) | I |
| `0x7000210cf8` | deleting destructor, slot 1 of `0x7002176248`: tail to operator delete | C |
| `0x7000210cfc` | empty function, 5 lines: prologue and return only (slot 0 of `0x70021762b8`) | I |
| `0x7000210d00` | deleting destructor, slot 1 of `0x70021762b8`: tail to operator delete | C |
| `0x7000210d04` | empty function, 5 lines: prologue and return only (slot 0 of the big `0x7002176188` table) | I |
| `0x7000210d08` | deleting destructor, slot 1 of `0x7002176188`: tail to operator delete | C |
| `0x7000210d0c` | slot 2 of `0x7002176188`: returns this`+0x10`, the address of an embedded member | I |
| `0x7000210d14` | slot 3 of `0x7002176188`: returns this`+0x20`, the embedded sub-table member | I |
| `0x7000210d1c` | slot 21 of `0x7002176188`: returns the `+0x8` pointer | I |
| `0x7000210d24` | unreachable trap stub: 1 `rt_udf` site, 4-byte body | I |
| `0x7000210d28` | dispatcher choosing `f_70002110c4` or `f_7000211cc8` by state | I |
| `0x70002110c4` | increments a counter at `LD64[x0+0x10]` and packs a pair | I |
| `0x7000211290` | reads `+0x1730` under the `+0xa60` object, calls `f_70013f7280` | I |
| `0x700021146c` | reads `+0x1730` of the `+0x6a8` object, calls `f_7000211dfc` | I |
| `0x700021160c` | resolves an id via `f_70001b21d8` then calls `f_700020fa64` | I |
| `0x70002117d4` | builds a vector from `+0x1730` with `f_70003488a8` | I |
| `0x7000211b44` | maps input id 2..8 through a byte table at `+0x44` | I |
| `0x7000211bd8` | returns whether the `+0x1730` slot is populated, via `f_700020fbe0` | I |
| `0x7000211c30` | reads `+0x1730` under `+0x6a8` then calls `f_70003a38e0` | I |
| `0x7000211cc8` | copies `LD32[x0+0x10]` into a vector, calls `f_70001b091c` | I |
| `0x7000211dfc` | returns a vector difference for the `+0x1730` object | I |
| `0x7000211f0c` | reads [+0]`+0x60` object and clamps via `f_70002179d0` | I |
| `0x7000211fd8` | reads `+0x1728` through [+0]`+0x60` and calls `f_700017fa50` | I |
| `0x700021217c` | clamps `+0x1728` value then calls `f_700166fe48` | I |
| `0x70002122a0` | large per-frame update over the `+0x6a8` object | I |
| `0x70002127e8` | dispatches on an id near `0x22a` and calls `f_700039ccd4` | I |
| `0x7000212bfc` | stores `LD64[[+0xf18]`] at `+0xec` then tail `f_700039c964` | I |
| `0x7000212c80` | sorts entries with qsort then calls `f_70002131e0` | I |
| `0x7000212ed4` | fielder decision helper calling `f_7000158054` and `f_70001585f0` | I |
| `0x7000213168` | reads two ints at +0/`+0x8` and returns a boolean | I |
| `0x70002131a8` | indexes a `0x18`-stride table and returns its `+0x10` | I |
| `0x70002131e0` | qsort comparator over samples comparing `f_7000d1fcd0` values | I |
| `0x7000213c74` | clears `+0xf6` and calls `f_70018688e4` and `f_70000a7360` | I |
| `0x7000213f34` | very large per-frame runner calling the f_7000239xxx helpers | I |
| `0x700021501c` | computes sin/cos of an angle and calls `f_700023103c` | C |
| `0x7000215338` | reads the `+0x5b0` sub-object and calls `f_7000184dc8` | I |
| `0x70002156e0` | returns true for a type-1 `+0x148` entry with a pointer | I |
| `0x7000215750` | frames a virtual call via `+0x48` then `f_700144b270` | I |
| `0x7000215bec` | creates element `0x39` and copies state via `f_70005e8834` | I |
| `0x7000215c58` | clears `+0xec`, sets a 1.0f weight, calls `f_70013f1090` | I |
| `0x7000215da8` | switches on `LD32[x0+4]`==4 then calls `f_70016703f0` | I |
| `0x7000216070` | large branch table ending in tail `f_7000260c28` | I |
| `0x700021667c` | iterates a `0x46`-entry array copying floats at `+0x40` | I |
| `0x7000216bd0` | switches on state +4 (1 or 5) calling `f_700030054c` | I |
| `0x7000216ce4` | resets state +4 and stores a pointer at `+0xd0` | I |
| `0x7000216dd8` | runs the `+0xc00` sub-object's animation step | I |
| `0x7000216f38` | mid-size update calling `f_700143bf44` and `f_700144b270` | I |
| `0x70002172e4` | builds a mask from `+0x700` and sorts entries with qsort | I |
| `0x7000217770` | counts int at `+0x3010` and compares floats to branch | I |
| `0x7000217860` | returns true for a type-0 `+0x148` entry with a pointer | I |
| `0x70002178c4` | dispatches on id offset `0xea` to `f_700032a130` | I |
| `0x70002179d0` | null-checked forwarder: tail-calls `f_70001b0c6c`, or returns `x0+0xa48` when `x0` is null; 20 callers | I |
| `0x70002179f0` | same null-check forwarder shape but tail-calling `f_700032a130`, else `x0+0xa48`; 3 callers | I |
| `0x7000217a10` | computes a 0xc-byte element pointer from `+0x718` | I |
| `0x7000217a30` | indexes the 12-byte-stride array at global`+0x718`: returns base + index*0xc; 42 callers | I |
| `0x7000217a44` | initialises struct fields at `+0x50`, `+0x2d0`, `+0x310` | I |
| `0x7000217c80` | indexes `0x58`-stride records and shrinks a size via `f_70018c1a40` | I |
| `0x7000217e10` | allocates `0x1768` bytes and constructs via `f_7000217ea0` | I |
| `0x7000217e4c` | releases the `+0xc88` singleton and frees its `+0x1758` buffer | I |
| `0x7000217ea0` | constructs sub-object at `+0x10` and stores tag at `+0x1760` | I |
| `0x7000217ee0` | destroys sub-objects at `+0x10` and `+0xbb8` via `f_7000217f20` | I |
| `0x7000217f20` | huge table builder: memset, qsort, `f_70019c7290` and `f_70019c7c24` | I |
| `0x7000218e58` | memsets scratch then tail `f_70002193b0` to build entries | I |
| `0x70002193b0` | large loader filling records via `f_700183e8e0` and `f_700184cb80` | I |
| `0x7000219fb0` | sets up a temporary then tail-calls `f_70002193b0` | I |
| `0x700021a290` | returns 1 when float at `+0x8` of `x0` is greater | I |
| `0x700021a2b0` | returns 1 when float at `+0x20` of `x0` is greater | I |
| `0x700021a2d0` | zeroes a header then constructs its `+0xa48` buffer | I |
| `0x700021a3c0` | compares float at +4 and fills `+0x74`/`+0xe4` constants | I |
| `0x700021a3e0` | parameter initialiser for the `0x700215c000` object: stores the double 32.0 at `+0xc90+0x74` and `+0xe`... | I |
| `0x700021a568` | vtable slot 0 constructor installing table from `+0x610` | I |
| `0x700021a5f8` | vtable slot 1 deleting destructor: `f_700021a568` then free | I |
| `0x700021a61c` | returns `+0x18` object when its state `+0x9c` is 6 | I |
| `0x700021a63c` | returns `+0x18` object when its state `+0x9c` is 1 | I |
| `0x700021a65c` | tests flag `+0x10` and reads a count at +4 | I |
| `0x700021a67c` | returns 0: slot 2 of the emotion-state table `0x7002176328` is a constant stub | I |
| `0x700021a684` | slot 3 of `0x7002176328`: switches on the `+0x8` emotion state 0..8 and calls the matching f_7001473x... | I |
| `0x700021a7d0` | allocates a `0x8949`-keyed node then tail `f_700021d474` | I |
| `0x700021a90c` | deleting destructor: `f_700021a568` then free | I |
| `0x700021a930` | slot 2 of `0x7002176360`: when `+0x728`->`+0x90`->`+0x450` is 0, evaluates `f_70014738a0`(`x1`), else returns 0 | I |
| `0x700021a970` | factory writing fields at +8/`+0xc`, calls `f_70002803f0` | I |
| `0x700021acc0` | deleting destructor: `f_700021a568` then free | I |
| `0x700021ace4` | slot 2 of `0x7002176398`: same state gate but requires `+0x450` == 8 before `f_70014738a0`(`x1`) | I |
| `0x700021ad28` | creates a type-2 node then tail `f_700021d474` | I |
| `0x700021ae90` | deleting destructor: `f_700021a568` then free | I |
| `0x700021aeb4` | slot 2 of `0x70021763d0`: state gate for `+0x450` == 1, then `f_70014738a0`(`x1`) | I |
| `0x700021aef8` | creates a type-3 node keyed `0x8949`, tail `f_700021d474` | I |
| `0x700021b024` | installs table from `+0x5c8` and stores arg at `+0x10` | I |
| `0x700021b228` | deleting destructor: `f_700021a568` then free | I |
| `0x700021b24c` | slot 2 of `0x7002176408`: state gate for `+0x450` == 2, then `f_70014738a0`(`x1`) | I |
| `0x700021b290` | creates a type-4 node then tail `f_700021d474` | I |
| `0x700021b41c` | deleting destructor then tests `+0x450` equal 3 | I |
| `0x700021b440` | slot 2 of `0x7002176440`: pure predicate, returns whether the `+0x450` state equals 3 | I |
| `0x700021b460` | creates a `0x8949`-keyed node with arg 2, tail `f_700021d474` | I |
| `0x700021b5f0` | deleting destructor then tests `+0x450` equal 9 | I |
| `0x700021b614` | slot 2 of `0x7002176478`: pure predicate, returns whether the `+0x450` state equals 9 | I |
| `0x700021b634` | creates a type-6 node then tail `f_700021d474` | I |
| `0x700021b794` | deleting destructor then tests `+0x450` equal 4 | I |
| `0x700021b7b8` | slot 2 of `0x70021764b0`: pure predicate, returns whether the `+0x450` state equals 4 | I |
| `0x700021b7d8` | creates a type-7 node then tail `f_700021d474` | I |
| `0x700021b918` | initialises a type-7 record and calls `f_70002e7b18` | I |
| `0x700021ba48` | deleting destructor: `f_700021a568` then free | I |
| `0x700021ba6c` | slot 2 of `0x70021764e8`: accepts states 5 and 6 (`x8`-5 <= 1) and evaluates `f_70014738a0`(`x1`) | I |
| `0x700021bab4` | creates a type-8 node and calls `f_70018c3290` | I |
| `0x700021bc84` | deleting destructor: `f_700021a568` then free | I |
| `0x700021bca8` | slot 2 of `0x7002176520`: state 7 gate that evaluates `f_70014139a0` instead of `f_70014738a0` | I |
| `0x700021bcec` | returns 0: slot 4 of `0x7002176328` is a constant zero stub | I |
| `0x700021bcf4` | detaches the `+0x10` pointer and writes flag `+0x1ae98` | I |
| `0x700021bd28` | writes flag at `+0x1ae98` then frees the object | I |
| `0x700021bd44` | resets vtable to `+0x578` then frees the object | I |
| `0x700021bd64` | deleting stub with no vtable: tail to operator delete, 5 lines, no callers | C |
| `0x700021bd68` | resets vtable to `+0x598` and clears `+0x2658c` | I |
| `0x700021be78` | destructor clearing `+0x2658c` flag bits then free | I |
| `0x700021bf70` | detaches `+0x10` pointer and writes flag `+0x1ae98` | I |
| `0x700021bfa4` | writes flag at `+0x1ae98` then frees the object | I |
| `0x700021bfc0` | resets vtable to `+0x5d8` and clears `+0x2658c` | I |
| `0x700021c09c` | destructor clearing `+0x2658c` flags then free | I |
| `0x700021c160` | resets vtable to `+0x5f8` and clears `+0x1ae98` | I |
| `0x700021c1bc` | destructor clearing `+0x1ae98` bits then free | I |
| `0x700021c200` | detaches `+0x10` pointer and writes flag `+0x1ae98` | I |
| `0x700021c234` | writes flag at `+0x1ae98` then frees the object | I |
| `0x700021c250` | resets vtable to `+0x638` and clears `+0x1ae98` | I |
| `0x700021c300` | destructor clearing `+0x1ae98` bits then free | I |
| `0x700021c398` | resets vtable to `+0x658` and clears `+0x2658c` | I |
| `0x700021c404` | destructor clearing a `+0x2658c` bit then free | I |
| `0x700021c458` | constructs sub-object at `+0x328` and zeroes the `+0x6b0` block | I |
| `0x700021c518` | vtable slot 0 constructor installing table from `+0xc0` | I |
| `0x700021c590` | maps ids `0x11c`/`0x221` to a base then tail `f_700021c518` | I |
| `0x700021c64c` | destructor thunk of `0x7002176728`: adjusts this by `-0x320` and tail-calls `f_700021c518` | I |
| `0x700021c654` | deleting destructor: `f_700021c518` then free | I |
| `0x700021c678` | deleting destructor for shifted base: `f_700021c518` then free | I |
| `0x700021c6a0` | loads the "`$(PLATFORM)/PRESENTATION/EmoSitchTree.sit`" situation tree into the name buffer at +0... | C |
| `0x700021c770` | vtable slot 8: rebuilds arrays with operator new[] and free | I |
| `0x700021d470` | empty function, 5 lines: prologue and return only (slot 11 of the situation-tree table `0x7002176678`) | I |
| `0x700021d474` | stores a mode at `+0x3ec` then calls `f_70018c4830` | I |
| `0x700021d538` | empty function, 5 lines: prologue and return only (slot 6 of the `0x7002176678` situation-tree table) | I |
| `0x700021d53c` | setter: stores `x0` into the 32-bit field at global`+0x3ec` | I |
| `0x700021d54c` | one-line forwarder: tail-calls `f_70010f1da0` | I |
| `0x700021d550` | one-line forwarder: tail-calls `f_70010e8bc0` | I |
| `0x700021d554` | copies a flag from the `+0x620` object to an out param | I |
| `0x700021d5c0` | jump-table stub: tail-calls `f_70010e905c` | I |
| `0x700021d5c4` | jump-table stub: tail-calls `f_70010e9124` | I |
| `0x700021d5c8` | jump-table stub: tail-calls `f_7001116944` | I |
| `0x700021d5cc` | jump-table stub: tail-calls `f_70010eafb8` | I |
| `0x700021d5d0` | jump-table stub: tail-calls `f_70010ea9ac` | I |
| `0x700021d5d4` | jump-table stub: tail-calls `f_70010ead0c` | I |
| `0x700021d5d8` | jump-table stub: tail-calls `f_70010eafe0` | I |
| `0x700021d5dc` | jump-table stub: tail-calls `f_70010ee440` | I |
| `0x700021d5e0` | jump-table stub: tail-calls `f_70010fd368` | I |
| `0x700021d5e4` | jump-table stub: tail-calls `f_70010fd1d8` | I |
| `0x700021d5e8` | jump-table stub: tail-calls `f_70010fd2a0` | I |
| `0x700021d5ec` | jump-table stub: tail-calls `f_70010e9a7c` | I |
| `0x700021d5f0` | jump-table stub: tail-calls `f_70010ebd10` | I |
| `0x700021d5f4` | jump-table stub: tail-calls `f_70010ebe2c` | I |
| `0x700021d5f8` | jump-table stub: tail-calls `f_70010eb5c0` | I |
| `0x700021d5fc` | jump-table stub: tail-calls `f_70010ed290` | I |
| `0x700021d600` | jump-table stub: tail-calls `f_7001118bd8` | I |
| `0x700021d604` | jump-table stub: tail-calls `f_7001118c14` | I |
| `0x700021d608` | jump-table stub: tail-calls `f_7001118c50` | I |
| `0x700021d60c` | jump-table stub: tail-calls `f_7001116d18` | I |
| `0x700021d610` | jump-table stub: tail-calls `f_7001118c8c` | I |
| `0x700021d614` | jump-table stub: tail-calls `f_7001118cc8` | I |
| `0x700021d618` | jump-table stub: tail-calls `f_7001118d04` | I |
| `0x700021d61c` | jump-table stub: tail-calls `f_7001116d54` | I |
| `0x700021d620` | jump-table stub: tail-calls `f_70011191ec` | I |
| `0x700021d624` | reads a count near the `+0x460` object's `+0x26000` block | I |
| `0x700021d6d8` | reads `+0x128`'s virtual `+0x90` slot and returns a count | I |
| `0x700021d8f0` | returns bit 0 of `+0x2658c` of the `+0x620` object | I |
| `0x700021d914` | jump-table stub: tail-calls `f_7001118e78` | I |
| `0x700021d918` | jump-table stub: tail-calls `f_7001118d40` | I |
| `0x700021d91c` | jump-table stub: tail-calls `f_7001118d64` | I |
| `0x700021d920` | zeroes the out param and queries the `+0x6b8` object | I |
| `0x700021d984` | jump-table stub: tail-calls `f_70010e8b7c` | I |
| `0x700021d988` | one-instruction tail-call thunk: forwards `x0` straight to `f_70010e951c` | I |
| `0x700021d98c` | table dispatch helper: walks the global at `+0x620` to the `+0x26000`/`+0x57c` table, tests bit 31 of +... | I |
| `0x700021dad0` | tail-call forwarder to `f_70010e8b9c`, `x0` passed through unchanged | I |
| `0x700021dad4` | bare jump thunk into `f_70010e93a0` | I |
| `0x700021dad8` | alias stub: every call ends in a tail jump to `f_7001116ea4` | I |
| `0x700021dadc` | tail-call thunk to `f_70010ee19c` | I |
| `0x700021dae0` | computes with a 0.5f scale from `f_70002803f0` and `f_700027c760` | I |
| `0x700021dc94` | forwarding thunk to `f_70010e9000` | I |
| `0x700021dc98` | tail-call thunk to `f_70010e86c0` | I |
| `0x700021dc9c` | tail-call thunk to `f_7001117a28` | I |
| `0x700021dca0` | tail-call thunk to `f_7001116cc4` | I |
| `0x700021dca4` | tail-call thunk to `f_7001117a4c` | I |
| `0x700021dca8` | tail-call thunk to `f_70010efc60` | I |
| `0x700021dcac` | tail-call thunk to `f_70010e8ee8` | I |
| `0x700021dcb0` | tail-call thunk to `f_70010e8fb0` | I |
| `0x700021dcb4` | tail-call thunk to `f_70010ee36c` | I |
| `0x700021dcb8` | copies a flag from the `+0x620` object to the out param | I |
| `0x700021dd24` | reads the 32-bit word at the `+0x620` global plus `0x2658c` and returns early when its sign bit is set | I |
| `0x700021de30` | tail-call thunk to `f_70010e8e98` | I |
| `0x700021de34` | tail-call thunk to `f_70010e8f88` | I |
| `0x700021de38` | tail-call thunk to `f_70010ef4c4` | I |
| `0x700021de3c` | tail-call thunk to `f_70010e9bf4` | I |
| `0x700021de40` | returns int at [`+0x818`]`+0x10` of the `+0x620` object | I |
| `0x700021de80` | returns int at [`+0x818`]`+0x14` of the `+0x620` object | I |
| `0x700021dec0` | tail-call thunk to `f_70010e9ba4` | I |
| `0x700021dec4` | tail-call thunk to `f_70010e9bcc` | I |
| `0x700021dec8` | reads a byte at `+0x2658c` and derives a flag | I |
| `0x700021df08` | tail-call thunk to `f_70010e9330` | I |
| `0x700021df0c` | tail-call thunk to `f_70010e907c` | I |
| `0x700021df10` | tail-call thunk to `f_70010f0bcc` | I |
| `0x700021df14` | tail-call thunk to `f_70010e9148` | I |
| `0x700021df18` | tail-call thunk to `f_70010ea86c` | I |
| `0x700021df1c` | tail-call thunk to `f_70010f4cd8` | I |
| `0x700021df20` | tail-call thunk to `f_70010f92f0` | I |
| `0x700021df24` | tail-call thunk to `f_70010eb004` | I |
| `0x700021df28` | tail-call thunk to `f_70010ee3a4` | I |
| `0x700021df2c` | tail-call thunk to `f_70010e8c24` | I |
| `0x700021df30` | tail-call thunk to `f_7001116ffc` | I |
| `0x700021df34` | tests `f_700016d198` and optionally calls `f_700016d25c` | I |
| `0x700021df90` | stores the 0/1 comparison of `LD32[[+0x700]`] at the out param | I |
| `0x700021dfc8` | reads byte flag at [`+0xd8`] and calls `f_70001db950` | I |
| `0x700021e058` | zeroes the out param and reads the `+0x620` object | I |
| `0x700021e0e0` | reads flag `+0x1ae98` of the `+0x620` object, calls `f_700018f39c` | I |
| `0x700021e1ac` | reads a byte at `+0x3f0` and calls `f_700168856c` | I |
| `0x700021e254` | reads a nested `+0x26000` value and calls `f_7000281480` | I |
| `0x700021e310` | returns 1 when `f_70002803f0`'s object yields via `f_700027c760` | I |
| `0x700021e34c` | reads the nested `+0x26000` value and calls `f_7000281480` | I |
| `0x700021e408` | compares `+0x38` of the `f_70002803f0` object against zero | I |
| `0x700021e444` | reads nested state and stores 0 into the out param | I |
| `0x700021e500` | reads a nested `+0x26000` field and returns it | I |
| `0x700021e5d0` | reads nested state and calls `f_7001687d50` | I |
| `0x700021e6d4` | returns int at `+0x261e8` of the `+0x620` object | I |
| `0x700021e6f4` | reads a mode via `f_70016703f0` and returns 1 | I |
| `0x700021e92c` | returns `+0x262ec` value when under 4, else `0xffffffff` | I |
| `0x700021e95c` | returns 1 when none of bits `0xc0` are set | I |
| `0x700021e9a4` | returns a value when bit `0x400` is set at `+0x262ec` | I |
| `0x700021e9f8` | reads byte `+0x458` of the `+0x728` object's `+0x90` | I |
| `0x700021ea9c` | reads byte `+0x458` of the nested `+0x90` object | I |
| `0x700021eb08` | returns int at `+0x262f0` of the `+0x620` object | I |
| `0x700021eb30` | reads the `+0x26000` block via `f_70016703f0` and `f_700166f8f4` | I |
| `0x700021ebc0` | queries the `+0x660` object via `f_70000c38a0` | I |
| `0x700021ec70` | tail-call thunk to `f_70010e9938` | I |
| `0x700021ec74` | reads `+0x128`'s `+0x90` object and calls `f_700181a6fc` | I |
| `0x700021ed78` | reads `+0x128`'s `+0x90` object and calls `f_700183eafc` | I |
| `0x700021ee38` | reads state via `f_7000d1e798` and packs a constant | I |
| `0x700021eff8` | queries selector `0xc5` via `f_7000e600f0` and returns `+0x728` | I |
| `0x700021f048` | queries selector `0xc6` via `f_7000e600f0` | I |
| `0x700021f098` | queries selector `0xc7` with size `0x1c` | I |
| `0x700021f0d8` | queries selector `0xc8` via `f_7000e600f0` | I |
| `0x700021f118` | returns a value from `+0x18`/`+0x10`, else `0xff` | I |
| `0x700021f194` | stores `0xff` into the 32-bit field at `x0+0x0` | I |
| `0x700021f1a0` | returns a value from `+0x20`/`+0x10`, else `0xff` | I |
| `0x700021f21c` | reads `+0x148` through `+0x8` of the `f_70002803f0` object | I |
| `0x700021f294` | reads byte `+0x458` of `+0x128`'s `+0x90` object | I |
| `0x700021f350` | second copy of the 12-byte `0xff` initialiser: writes `0xff` to `x0+0x0` | I |
| `0x700021f35c` | reads `+0x728`'s `+0x90` object and calls `f_700146001c` | I |
| `0x700021f444` | returns 1 when `f_70000aa920` or `f_70000aa990` is true | I |
| `0x700021f47c` | queries the `+0xa08` object via `f_7000d55ae4` | I |
| `0x700021f4b8` | sets the out param to 1 when `f_70007454f4` is true | I |
| `0x700021f4e8` | reads byte `+0x3f0` then stores 0 in the out param | I |
| `0x700021f570` | reads bit `+0x21` of the `f_70001e3d88` result | I |
| `0x700021f5d4` | reads `+0x728`'s `+0x90` object and calls `f_700181a6bc` | I |
| `0x700021f654` | tail-call thunk to `f_70010e8940` | I |
| `0x700021f658` | reads byte `+0x3f0` and tail-calls `f_70010f168c` | I |
| `0x700021f6c4` | tail-call thunk to `f_70010f168c` | I |
| `0x700021f6c8` | third copy of the `0xff` field initialiser (writes `x0+0x0`) | I |
| `0x700021f6d4` | reads `+0x728`'s `+0x90` object and calls `f_700165c708` | I |
| `0x700021f854` | reads `+0x728`'s `+0x90` object and smooths a float | I |
| `0x700021f8f8` | tail-call thunk to `f_70011261a4` | I |
| `0x700021f8fc` | tail-call thunk to `f_7001127548` | I |
| `0x700021f900` | tail-call thunk to `f_70011272f4` | I |
| `0x700021f904` | tail-call thunk into `f_7001127b08`, the routine whose strings mention "base" | C |
| `0x700021f908` | tail-call thunk to `f_70010e899c` | I |
| `0x700021f90c` | tail-call thunk to `f_70010efff4` | I |
| `0x700021f910` | tail-call thunk to `f_70010f3dfc` | I |
| `0x700021f914` | tail-call thunk to `f_70010f3ed8` | I |
| `0x700021f918` | tail-call thunk to `f_70011156e0` | I |
| `0x700021f91c` | tests `f_700029b5c8` then reads [`+0x8`] fields | I |
| `0x700021f9c0` | tail-call thunk to `f_70011192fc` | I |
| `0x700021f9c4` | tail-call thunk to `f_7001119328` | I |
| `0x700021f9c8` | tail-call thunk to `f_700111a4c4` | I |
| `0x700021f9cc` | tail-call thunk to `f_700111a52c` | I |
| `0x700021f9d0` | tail-call thunk to `f_700111cbd8` | I |
| `0x700021f9d4` | tail-call thunk to `f_70010f4d44` | I |
| `0x700021f9d8` | tail-call thunk to `f_70010e852c` | I |
| `0x700021f9dc` | tail-call thunk to `f_7001104e18` | I |
| `0x700021f9e0` | tail-call thunk to `f_70010f42fc` | I |
| `0x700021f9e4` | tail-call thunk to `f_70010eb10c` | I |
| `0x700021f9e8` | tail-call thunk to `f_70010ea848` | I |
| `0x700021f9ec` | tail-call thunk to `f_70010f54c8` | I |
| `0x700021f9f0` | tail-call thunk to `f_700112cce4` | I |
| `0x700021f9f4` | tail-call thunk to `f_700112bb60` | I |
| `0x700021f9f8` | tail-call thunk to `f_700112cd30` | I |
| `0x700021f9fc` | duplicate thunk: the `0x700021f9f8` neighbour jumps to the same target `f_700112cd30` | I |
| `0x700021fa00` | tail-call thunk to `f_70010e7ba8` | I |
| `0x700021fa04` | tail-call thunk to `f_70010e862c` | I |
| `0x700021fa08` | tail-call thunk to `f_700110a96c` | I |
| `0x700021fa0c` | tail-call thunk to `f_70010eaf90` | I |
| `0x700021fa10` | tail-call thunk to `f_70010ea9f8` | I |
| `0x700021fa14` | tail-call thunk to `f_70010f03c0` | I |
| `0x700021fa18` | tail-call thunk to `f_700112df4c` | I |
| `0x700021fa1c` | tail-call thunk to `f_700112dffc` | I |
| `0x700021fa20` | tail-call thunk to `f_700110e700` | I |
| `0x700021fa24` | tail-call thunk to `f_700110e884` | I |
| `0x700021fa28` | tail-call thunk to `f_700112e324` | I |
| `0x700021fa2c` | tail-call thunk to `f_700112e318` | I |
| `0x700021fa30` | tail-call thunk to `f_700111c33c` | I |
| `0x700021fa34` | returns the int from the `+0x6b8` object via `f_7000d42678` | I |
| `0x700021fa64` | tail-call thunk to `f_7001134ff4` | I |
| `0x700021fa68` | clears `+0x18` and calls `f_700184aca0` on the `+0x998` buffer | I |
| `0x700021fae0` | schedules work on the `+0xe20` worker using `nn::os::GetCurrentThread` | C |
| `0x700021fca0` | virtual call through slot `+0x58` of the `+0x818` object | I |
| `0x700021fce0` | gathers arguments via `f_7000d1e7b8` then virtual-calls slot `+0x58` | I |
| `0x700021fd30` | tests byte `+0x128` of object reached via `+0x6b8`, returns 0 | I |
| `0x700021fe20` | compares field `+0x0` with 9, passes `0x29` to `f_70001b1f50` | I |
| `0x700021fe90` | forwards `LD32[x0]` and vtable member `+0x8` to `f_70001b1f50` | I |
| `0x700021fea4` | tail-calls `f_70001b1f50` with `LD32[x0]`, else indirect dispatch | I |
| `0x700021feb8` | dispatch thunk on the object at `x0`: calls vtable `+0x8` when `x3` is non-null, else vtable `+0x0` | I |
| `0x700021fed0` | allocates `0x1f0`-byte object and constructs it via `f_700016db7c` | C |
| `0x700021ff28` | allocates `0x1f0`-byte object via `f_700016db4c`, stores pointer | C |
| `0x700021ff70` | resolves global`+0x100d88` via `f_7001269bfc` then ORs bit at `+0xc44` | I |
| `0x700021ffb4` | resets state via `f_70000bd364`/`f_70000bd370` and memsets a block near `+0xf10` | I |
| `0x70002200b8` | clears counters at `+0x618`/`+0x614`/`+0x60c` and sets byte `+0x604` | I |
| `0x70002200f4` | large reset routine calling `f_70000bb41c`, memset and `f_700021ffb4` | I |
| `0x7000220428` | writes `0x101` to `+0x604` and sets flags `+0x620`/`+0x608` | I |
| `0x7000220440` | queries two predicates, clears byte `+0x620`, calls `f_700021ffb4` | I |
| `0x7000220480` | copies `0x170` bytes then resets sub-objects via `f_70000bd3a8` | I |
| `0x70002204d8` | increments counter `+0x60c`, clears `+0x606`/`+0x604`, calls `f_700168856c` | I |
| `0x7000220588` | fires the mound-visit notification, formatting the "`Mound Visit: %d`" line once the game-state c... | C |
| `0x7000220658` | forwards pointer at global`+0x428` to `f_7001671e50` | I |
| `0x7000220668` | compares `x0` with 7 and calls `f_700183f6e4`/`f_700183eafc` | I |
| `0x7000220898` | calls `f_700181a6bc` on this`+0x998`, null-checks `+0x8`, returns 0.5 | I |
| `0x70002209a4` | stores 1 at `[x19]` and runs mound-visit update chain | I |
| `0x7000220d30` | virtual reset: memsets `0x128` bytes, writes -1 to `+0x624` | I |
| `0x7000220f7c` | flags `x2` sign then tail-calls `f_7000246bb0` with `0x6c` | I |
| `0x7000221010` | copies `0x170` bytes then calls `f_7000221210` and `f_7000221448` | I |
| `0x7000221210` | reads `LD32[x0]`, packs constant `0x38e3`, calls `f_70000c89d8` | I |
| `0x7000221448` | derives flag from `LD32[x0]` vs 0 and stores at `+0x38` | I |
| `0x700022155c` | copies `0xd8` bytes and tests bit 0 of [`[x1+0x38]+0x18`] | I |
| `0x700022171c` | posts events `0x38` and `0x3e` through `f_70005e6830` | I |
| `0x70002219d0` | reads `+0x128` and calls `f_70002310a4`, `f_700143bf44` | I |
| `0x7000221b10` | removes events `0x38`/`0x3e`/`0x2b7` via `f_70005e69d0` | I |
| `0x7000221d3c` | posts event `0xed` then calls `f_70002220d0` and `f_7000222640` | I |
| `0x70002220d0` | copies fields from `[x1+0x60]` into `+0x6c`/`+0x74` | I |
| `0x7000222640` | large per-frame update calling `f_7000223960` and `f_70003488ec` | I |
| `0x70002233f8` | builds the base label with sprintf: "`(PassThru %s)`" for a live object, "`BASE_NULL`" when the s... | C |
| `0x7000223574` | compares `x24` with 5 and calls the f_7000329xxx animation helpers | I |
| `0x7000223960` | compares two 64-bit values and stores the bool at `[x19]` | I |
| `0x7000224210` | tests bit `+0x10` and byte `+0xb` minus `0x2b` in range 2 | I |
| `0x7000224288` | walks `+0x728` to `+0x8` to `+0x60` then reads `+0x31b0` | I |
| `0x700022430c` | very large update; calls `f_70003488c8` and `f_700033a5f0` | I |
| `0x700022519c` | calls `f_7001667b2c`(2) and branches on [`+0x300`]==1 | I |
| `0x70002252f0` | reads `+0x300`/`+0x310` and calls `f_7001657330` with vectors | I |
| `0x7000225414` | looks up slot 2 via `f_700016c1f8` and stores object`+0x7a0` | I |
| `0x7000225450` | destructor body: sets vtable, releases member `+0x18` via `f_700055b040` | I |
| `0x7000225488` | deleting destructor: calls `f_7000225450` then frees the object | C |
| `0x70002254ac` | initialises object header and fields `+0x10`/`+0x30`/`+0x38`/`+0x50` | I |
| `0x7000225530` | memsets `0x528` bytes at `+0x10`, writes id `0x2ed` | I |
| `0x70002255a0` | empty virtual, 5 lines: prologue and return only | I |
| `0x70002255a4` | deleting destructor: calls `f_70002255a0` then frees the object | C |
| `0x70002255c8` | updates with constants 2.0f/3.0f and calls `f_70018c1360` | I |
| `0x7000225a24` | maps [`+0x590`]==1 to 1 else 3, tails `f_700016d374` | I |
| `0x7000225a38` | virtual update using length `0xca`, calls `f_70019c7290`/`f_7001080700` | I |
| `0x7000225f04` | compares `x1` with `0xa6`, copies, calls `f_7000226008` | I |
| `0x7000226008` | derives id from `+0x590+0x25`, stores vec2 (2,0), byte `+0x5ac` | I |
| `0x700022612c` | virtual predicate on the event at `x1`: false unless type `+0x8` is `0xa6` and `+0x18` is non-zero, then... | I |
| `0x7000226174` | event predicate adding two more conditions: type `0xa6`, `+0x18` non-zero, and `+0x1c` / `+0x590` must ma... | I |
| `0x70002261bc` | big virtual (slot 2): hundreds of ops of setup, then writes 2 and 0 into `+0x8`/`+0xc` and a result b... | I |
| `0x7000226c14` | virtual update reading `+0x590`, checks `+0x38`, calls `f_7000d1cd78` | I |
| `0x70002271c0` | virtual: state from `+0x590`, calls `f_7001678648` and `f_700165b6d8` | I |
| `0x70002275ec` | virtual handler branching on the event code at `+0x8` (`0x47` then `0x60`) and calling `f_7001669d88` | I |
| `0x70002276d4` | virtual: stores `x21` at `+0x20`, calls `f_700176629c`, returns 1 | I |
| `0x7000227cdc` | queries event `0x27` through the `+0x6a8`/`+0x728` manager | I |
| `0x7000227d40` | virtual handler reading the state word at `+0x590` and driving `f_7000227e70` plus the `f_70000c38a0`/f... | I |
| `0x7000227e70` | initialises record: `+0x14`=0, `+0x18`=`f_700032a000`(), calls `f_7000329f5c` | I |
| `0x7000228068` | virtual predicate true for event types `0x213`/`0x3a`, then digging through the `+0x700` table for a ne... | I |
| `0x70002280fc` | returns 1 when the event type at `x1+0x8` equals `0x21f` | I |
| `0x700022810c` | predicate that also records the matched event type into `+0x14` when `+0x540` is 0xa or the type is 0... | I |
| `0x7000228144` | looks up the controller in `+0x128`, selects entry `0x25`, calls `f_7000d1edac` then `f_700143cbe0` | I |
| `0x700022820c` | virtual handler that clears `+0x14` and stores `f_700032a000`'s return into `+0x18` after building the... | I |
| `0x7000228600` | tests `LD32[x8+0x8]`==6 and field `+0x10` | I |
| `0x700022867c` | large update calling `f_7000d1cd78` and `f_7001678648` | I |
| `0x7000229390` | virtual handler keyed on the state byte at `+0x590`, forming a state-block pointer at `+0x25` for the... | I |
| `0x7000229798` | reads record at `+0x148`, tests type 6, returns bool | I |
| `0x7000229830` | virtual update computing an angle with atan2f, stores `+0x20` | C |
| `0x7000229d0c` | tests bit at `[x1+0x10]`, calls `f_70013f7b88`/`f_70013f9f68` | I |
| `0x7000229f58` | virtual update comparing `0x224`, stores `+0x14`, calls `f_7000227e70` | I |
| `0x700022a13c` | very large virtual update ending in a float compare that yields state 1 or 2 from the accumulated... | I |
| `0x700022add8` | returns 1 and stores `x9` into `+0x14` when the event type at `x1+0x8` is `0x224` | I |
| `0x700022adf8` | initialises sub-objects at `+0x90` and `+0x640`, tails `f_700022b6e4` | I |
| `0x700022b0fc` | resets state, stores `x21` at `+0x5fc` and memsets | I |
| `0x700022b2f8` | guarded by `f_70000a8190` predicate, then runs `f_7000225f04` | I |
| `0x700022b6e4` | allocates `0x58` bytes, builds handler via `f_7000225414`, tails `f_70002255a0` | I |
| `0x700022bc7c` | dispatcher that reads the event id at `+0x508`, resolves it with `f_70005e69d0` and tail-calls f_7000... | I |
| `0x700022c040` | branches on value 2 at `+0x818`, calls `f_700022c1ec` | I |
| `0x700022c1ec` | memmoves a block and clears the byte at `+0x11a3` | I |
| `0x700022c44c` | returns the byte at `+0x11a3` of the object at `x0` | I |
| `0x700022c458` | clears the byte flag at `+0x11a3` | I |
| `0x700022c464` | computes element address `x0` + index*`0x5b0` + `x9` | I |
| `0x700022c478` | clears fields across the `0x5b0`-byte element of array at `x0` | I |
| `0x700022c490` | registers the ball-event names ("`BackPick`", "`BallHomerun`", "`PitchReleased`", ...) and fills... | C |
| `0x700022c98c` | looks up slot 3 via `f_700016c1f8` and stores object`+0x7f8` | I |
| `0x700022c9c8` | memsets `0x528` bytes, writes id `0x2ed`, tails `f_700022cff0` | I |
| `0x700022cce0` | guarded by `f_70000a8190`, copies a record, calls `f_70005e6820` | I |
| `0x700022cff0` | allocates helper via operator new and `f_700022c98c`, reads `+0xcb8` | I |
| `0x700022d810` | sets vtable pointer and removes event `0x38` via `f_70005e69d0` | I |
| `0x700022da54` | deleting destructor calling `f_700022d810` then free | C |
| `0x700022da78` | initialises block at `+0x540` and clears byte `+0x59c` | I |
| `0x700022db1c` | moves and clears state then calls `f_70005e7320` | I |
| `0x700022de5c` | vtable slot 0 helper: zeroes the pair at `x2` and branches on the `+0x18` word of the object reached... | I |
| `0x700022defc` | reads `+0x8` and calls `f_7001678648`/`f_7001657330` | I |
| `0x700022e06c` | gated by `f_700016d198` predicate, reads byte `+0x50`, returns 0 | I |
| `0x700022e0fc` | picks a vec3 by byte `+0x3058` and tails `f_70002cd76c` | I |
| `0x700022e15c` | reads `+0x6a8` manager and calls `f_7000d1cd98`/`f_7000329c30` | I |
| `0x700022e328` | returns 1 when the event type at `x1+0x8` is `0xa7` | I |
| `0x700022e338` | virtual handler for event types `0x45` and `0xfa` that calls `f_70005e8594` and `f_700022e540` | I |
| `0x700022e540` | shared state query returning a flag from a float compare with 0 | I |
| `0x700022e7fc` | ANDs two helper results after selecting controller entry `0x25` (`f_7000dcfcd4` and `f_7000299c10`) | I |
| `0x700022e870` | resolves controller entry `0x25`, then advances the entity behind `+0x148` via `f_70002e2348` and f_700... | I |
| `0x700022e930` | returns 1 when the game-state word at `+0x30c` equals 4 | I |
| `0x700022e954` | returns 1 when the game-state word at `+0x310` equals 0xe (slot 54 twin of the `+0x30c` probe) | I |
| `0x700022e978` | virtual predicate on event type `0x213` that also refreshes state through `f_70002803f0` and `f_700028`... | I |
| `0x700022ea40` | for event type `0x213`: calls `f_7001662598`, tests whether it returned 1, then calls `f_700022e540` | I |
| `0x700022eacc` | for event type `0x60` only: runs `f_70013f7280` and `f_700016d25c` when `f_700016d198` returns true | I |
| `0x700022eb4c` | for event type `0x60`: gates on `f_700016d198` and refreshes via `f_7001678648` and `f_70002803f0` | I |
| `0x700022ec4c` | returns 1 when the event type at `x1+0x8` is `0x5e` | I |
| `0x700022ec5c` | selects entry `0x25` then calls `f_70003488e0` and `f_70005e8594` on the event fetched at `+0x8` | I |
| `0x700022ecec` | returns the byte at `+0x171` of the object reached through `+0x818` | I |
| `0x700022ed00` | handler for event type `0xda`: a float threshold test over `f_70003497ac` / `f_7000de8094` that returns... | I |
| `0x700022ef60` | sibling of the event `0xda` handler: same float test inverted (`CC_PL`) and merged with `x22` | I |
| `0x700022f1c4` | virtual: tests state id `0x10d`, memsets, calls `f_70002cd76c` | I |
| `0x700022f25c` | selects entry `0x25`, then calls `f_70000c3780`, `f_700032af00` and `f_700022e15c` on the object at `+0x118` | I |
| `0x700022f3ec` | virtual: reads `+0x8`, queries id `0x25`, calls `f_700022f5b8` | I |
| `0x700022f5b8` | branches on [`+0x308`]==2 and calls `f_70003488e0` | I |
| `0x700022f728` | runs the throw path only for event type `0x283` with a `+0x2c` word of 4, ending with `f_700032a000`'s... | I |
| `0x700022f7f8` | returns `f_700022f5b8`'s value only for event type `0x2bf` with `+0x20` == 7, else 0 | I |
| `0x700022f834` | handler for event type `0x28a`: stores `f_700032a000`'s return into `+0x18` and reports success | I |
| `0x700022f980` | large virtual update that reads the entity via `f_70003488a8` and refreshes it with `f_7000d1cd98` an... | I |
| `0x700022fbe0` | 350-line virtual update: resolves controller `0x25` then calls `f_70000c3780`, `f_7000205444` and f_700... | I |
| `0x70002300c4` | resolves controller `0x25`, reads the object at `+0x118`, then calls `f_700022e540` | I |
| `0x700023015c` | slot 40's twin with the same `0x25` / `+0x118` lookup, but returning 0 after `f_70016703f0` | I |
| `0x70002301d8` | near-identical duplicate of `0x700023015c` (124-byte body, same `0x25` / `+0x118` / `f_70016703f0` sequence) | I |
| `0x7000230254` | returns 1 when the event type at `x1+0x8` is `0x38` or `0x20a` | I |
| `0x700023026c` | returns 1 when the game-state word at `+0x300` equals 1 | I |
| `0x7000230290` | returns the byte at `+0x26` of the object at `+0x31c0` reached through `+0xa60` | I |
| `0x70002302a8` | selects controller `0x25`, inspects the first word behind the `+0x700` table and answers 1 | I |
| `0x7000230384` | stub virtual that always returns 0: an 8-byte body, 7 generated lines | I |
| `0x700023038c` | returns 1 when the event type at `x1+0x8` is `0x5b` or `0x2a3` | I |
| `0x70002303a4` | for event type `0x213` with `+0x304` == 4: calls `f_700032a9e4` and `f_700022e540` | I |
| `0x7000230468` | event `0x213` with `+0x304` == 4, also consulting `f_7001664f40` and `f_700016d198` before returning | I |
| `0x70002305bc` | for event type `0x213` with `+0x304` == 5: calls `f_7001664f40` and `f_70000c2edc` and returns 1 | I |
| `0x700023064c` | event `0xfa` handler that tests the byte at `+0xbd` of the controller in `+0x128` and makes three indir... | I |
| `0x70002307c4` | large virtual update keyed on the `+0x308` state word, dispatching virtual calls through the contro... | I |
| `0x7000230bcc` | range-tests an id against `0xc55` and `0xe1e`, returns 2 | I |
| `0x7000230e40` | loads floats at `+0x78c+0x30`/`0x38` and calls atan2f | C |
| `0x7000230fac` | destructor: sets vtable from `+0x840` and frees member `+0x18` | I |
| `0x7000231000` | classifies state id 2/`0x15`, writes `x1` and `0x1e` to `+0x8`/`+0xc` | I |
| `0x700023103c` | null-guards object at `+0x230` and compares its `+0x8` field | I |
| `0x70002310a4` | returns 1 or packed constant `0x6f00ddfb` from `f_70000a77f0` | I |
| `0x7000231100` | sets state `+0xc`=`0x1e` for id class, tails `f_700023114c` | I |
| `0x700023114c` | state machine step on id `+0x8` (down to `0x1c`), posts events | I |
| `0x70002314f0` | writes classification to `+0x8`/`+0xc` and tails `f_700023114c` | I |
| `0x700023152c` | loops while state `+0x8` is 0xf or `0x1a`, tails `f_700023114c` | I |
| `0x70002315a0` | empty function, 5 lines: prologue and return only | I |
| `0x70002315a4` | empty unreferenced stub: 5 lines, prologue and return only, no callers | I |
| `0x70002315a8` | builds a record: zeros `+0x0`/`+0x10`, loads `+0x6a8` then `+0x31c0` | I |
| `0x70002315fc` | stores `x1` at `+0x10` and forwards `+0xa60` to `+0x31c0` | I |
| `0x7000231614` | zeroes `+0x0`/`+0x10` then tail-dispatches through `f_70000001d0` | I |
| `0x7000231670` | adds the 8-byte element at `x2+0x8` to the container at `+0xcd8`, tail-calling `f_70000001d0` | I |
| `0x70002316ac` | clears five globals at `+0x80`/`+0x910`/`+0x918`/`+0xa20`/`+0xce8` | I |
| `0x7000231700` | clears byte at `+0x85c` and word at `+0x860` | I |
| `0x700023171c` | writes `x9` to `+0xa20` and `+0x5d0`, clears pair after `+0xe28` | I |
| `0x700023173c` | zeroes the two words at `+0x850` and `+0x858` | I |
| `0x7000231750` | recomputes mask at `+0x854` from `+0x850`/`+0x858`, clears `+0x860` | I |
| `0x70002317b8` | sets flag byte at global`+0x910` and links `+0x918` to it | I |
| `0x70002317dc` | ORs `x0` into the bitmask at `+0x850` | I |
| `0x70002317f4` | ORs `x0` into the bitmask at `+0x858` | I |
| `0x7000231810` | stores `x8` at [`+0x800`], gated by `f_70000a8220` | I |
| `0x70002319c4` | calls `f_70018688e4` with byte [`+0x680`] and lengths 0xf/`0x32` | I |
| `0x7000231a80` | resets object at `+0x4b000` with strcpy, memset and `f_7000235924` | C |
| `0x7000231c38` | zeroes `+0x234`/`+0x23c`/`+0x244` then tails `f_7000235924` | I |
| `0x7000231cc0` | releases container at `+0x4b9c8` via `f_700023f29c`/`f_700023f248` | I |
| `0x7000231d60` | checks byte `+0x230`, loads tutorial XML, compares string `+0xc80` | I |
| `0x7000231e88` | posts events `0x45` and `0x82` via `f_70005e6830` while building state | I |
| `0x7000232530` | loads the in-game tutorial XML and builds the `OnRamp` tutorial pages (`header`, `body`, `footer`,... | C |
| `0x7000235350` | predicate returning 0 when `f_70000a7f40` is set, else 1 | I |
| `0x70002353bc` | if byte `+0x230` set, runs `f_70002353e8` and clears it | I |
| `0x70002353e8` | removes events `0x45`/`0x82`/`0x2df` via `f_70005e69d0` | I |
| `0x7000235924` | builds a text record from `+0x234` using strlen/strcpy and `f_70002803f0` | I |
| `0x7000235eb8` | composes the tutorial text that replaces the swing text model ("`^replace^`", "`REPLACESWINGTEXT`... | C |
| `0x7000236640` | null-guards `[x0]` then calls `f_7001843da0` and tails `f_700183bb44` | I |
| `0x7000236690` | string builder: concatenates and searches with strcat/strstr | C |
| `0x70002368f0` | string builder: strcat/strstr/strcpy on a `0x208`-byte buffer | C |
| `0x7000236b50` | checks `x1-0x8f` within 3 after `f_70000aaae0` and returns bool | I |
| `0x7000236c20` | returns 0 for an empty string, else strlen/strstr lookup | C |
| `0x7000236c80` | appends `x1` to a buffer with strlen/strcat when non-empty | C |
| `0x7000236d4c` | range-tests field `+0x234` (5..`0xad`, `0xf9`) and returns a bool | I |
| `0x7000236d94` | calls `f_7000205444` when [`+0x234`] is at most `0x112` | I |
| `0x7000236f90` | looks up via `f_7000238938`, allocates with `f_700055a820`, tails `f_70002370d4` | I |
| `0x70002370d4` | compares `x1` with `0x112` and a count at `+0x25c` | I |
| `0x7000237134` | guarded by `f_70000aaae0`, reads `+0x728` manager, tails `f_7000235eb8` | I |
| `0x7000237278` | builds the HOLD/stick control hints and tail-calls `f_7000235eb8` to emit them | C |
| `0x700023787c` | scans tutorial entries in the 5..`0xad` id range at `+0x641` | I |
| `0x70002379a0` | tutorial dispatcher working out of the `+0x4b9c8` block: measures text with strlen and hands off to... | I |
| `0x7000237e84` | reads `[x8+0x20]` and calls `f_70012e7450`/`f_7001768ba0` | I |
| `0x70002381b8` | tutorial trigger: ANDs two masks, calls `f_7000237134`/`f_700023868c` | I |
| `0x700023868c` | range-tests `+0x234` (`0x66`..`0x100`) then tails `f_7000243db8` | I |
| `0x70002386d4` | switch on the mode word at `+0x234` (range `0x11`..`0x9d`) through a byte jump table at `+0x839`, then ta... | I |
| `0x7000238938` | reads list at `+0x798`, calls `f_70002370d4` and `f_70000a8210` | I |
| `0x7000238eb4` | returns element `x0`+id*`0x464+0x258` when id below `0x113` | I |
| `0x7000238ed0` | checks global`+0x868` non-null and tests bit 0 of `x0` | I |
| `0x7000238ef4` | with 41 callers: true when the object at `+0x868` exists and its `+0x234` mode word is at most `0x112` | I |
| `0x7000238f30` | returns 1 when id at `+0x234` is at most `0x112` | I |
| `0x7000238f78` | returns 1 when id at `+0x234` is within the `0x112` bound | I |
| `0x7000238fc8` | validates id not above `0x112` then calls `f_7000236d4c` | I |
| `0x7000239014` | shifts a bitmask by in-range id from `+0x234` and tests the bit | I |
| `0x700023905c` | tests whether the id at `+0x234` equals `0x9d` | I |
| `0x7000239088` | returns true when id <= `0x112` and has bits outside 0x2 | I |
| `0x70002390bc` | validates id <= `0x112` and a second field, returns 1 | I |
| `0x7000239104` | returns true when id <= `0x112` and id has bits outside 0x2 | I |
| `0x7000239138` | tests id at `+0x234` equals `0xaa` and another value | I |
| `0x7000239170` | returns 1 when id at `+0x234` passes a <=`0x112` range test | I |
| `0x70002391b8` | returns 1 when id at `+0x234` is in an upper-bound range | I |
| `0x7000239204` | flags whether id at `+0x234` sits above a bound and in range | I |
| `0x7000239254` | tests whether id`-0xab` stays within 2 | I |
| `0x7000239284` | tests whether id`-0x88` stays within 3 | I |
| `0x70002392b4` | tests whether the id at `+0x234` equals `0x19` | I |
| `0x70002392e0` | tests whether the id at `+0x234` equals `0x18` | I |
| `0x700023930c` | tests whether the id at `+0x234` equals `0x1b` | I |
| `0x7000239338` | tests whether the id at `+0x234` equals `0x1a` | I |
| `0x7000239364` | tests whether the id at `+0x234` equals `0x1c` | I |
| `0x7000239390` | tests whether the id at `+0x234` equals `0x85` | I |
| `0x70002393bc` | compares id at `+0x234` with `0x14` using mask `0x5220` | I |
| `0x7000239418` | tests whether the id at `+0x234` is `0x98` or `0x97` | I |
| `0x7000239478` | tests field `+0x238` against `0x99` with mask `0x8cc0` | I |
| `0x70002394c0` | tests whether id`-0x2a` stays within `0x36` | I |
| `0x70002394f0` | tests whether id with low 2 bits cleared equals `0x70` | I |
| `0x7000239520` | tests whether id`-0xee` stays within `0x25` | I |
| `0x7000239550` | shifts a bitmask by id`-0xf1` when within 0xa | I |
| `0x7000239588` | tests whether the id at `+0x234` equals `0x7f` | I |
| `0x70002395b4` | tests whether the id at `+0x234` equals `0x81` | I |
| `0x70002395e0` | tests whether the id at `+0x234` equals `0x82` | I |
| `0x700023960c` | tests the id at `+0x234` against `0x8b` and an upper bound | I |
| `0x700023965c` | tests whether the id at `+0x234` equals `0x64` | I |
| `0x7000239688` | validates id <= `0x112` and a second field, returns 1 | I |
| `0x70002396c8` | tests whether field `+0x238` equals `0x1d` | I |
| `0x70002396fc` | tests the id at `+0x234` against `0x96` and `0x14` | I |
| `0x700023976c` | returns float field `+0x248`, default 1.0f | I |
| `0x700023978c` | returns float field `+0x24c`, default 1.0f | I |
| `0x70002397ac` | returns float field `+0x240`, default 0.0f | I |
| `0x70002397cc` | large switch on tutorial id `+0x234`, returns `0x39` | I |
| `0x70002398ac` | large switch on `x0-0x45` over tutorial/task codes, calling the f_70000b45xx helpers and producing... | I |
| `0x700023b0d0` | tutorial setup reading byte `+0x680` and loading `OnRamp`.xml | C |
| `0x700023b3b0` | indexes `0x464`-byte tutorial records and runs a long routine | I |
| `0x700023b3c0` | builds the plate-coverage and PCI tutorial widgets from the `OnRamp` definitions ("`Zone_Prepitch`"... | C |
| `0x700023ec94` | maps controller button names ("`accept`", "`triangle`", "`circle`", "`square`", "`left`") to glyp... | C |
| `0x700023f0f0` | stores `x1` at `+0x18` and flag 1, calls `f_700023f570` | I |
| `0x700023f248` | recursive tree free: walks both children then releases the node | I |
| `0x700023f29c` | recursive tree free: walks children, releases node, calls `f_700000e650` | I |
| `0x700023f2f0` | `std::vector` accessor on the container at `+0x4c0`; its callee is the length_error throw path (libra... | C |
| `0x700023f310` | string-keyed node insert using strcmp, strcpy and `f_700055a820` | C |
| `0x700023f440` | string-keyed map insert using strcmp and strcpy | C |
| `0x700023f570` | parser dispatch on ! and ? bytes at the cursor | I |
| `0x700023f7b0` | allocates an aligned array, parses values via `f_700023fb80`/`f_700023fe60` | C |
| `0x700023f990` | scans a string and allocates an array of its length | C |
| `0x700023fae0` | scans bytes until the `0x3e` delimiter, writing a flag | I |
| `0x700023fb80` | allocates an array then decodes via `f_7000240110` and `f_70002403d0` | C |
| `0x700023fe60` | recursive parser decoding a token with `f_7000240690` | I |

</details>
<details>
<summary><code>0x7000240000</code> to <code>0x700027ffff</code> · 445 functions</summary>

| Address | Role | Tag |
|---|---|---|
| `0x7000240110` | table-driven byte decoder using tables at -1 and `+0x2bd` | I |
| `0x70002403d0` | table-driven byte decoder using the second table at `+0x3bd` | I |
| `0x7000240690` | table-driven byte decoder using the table at `+0x4bd` | I |
| `0x7000240948` | stores `x1` and reads `+0xb0`, calls `f_700166f99c`/`f_700166f9c4` | I |
| `0x70002409f0` | blends pose channels: calls `f_7000240fd0`, `f_7000241160`, `f_7000241390` | I |
| `0x7000240fd0` | per-limb blend gated by byte `+0x38`, calls `f_7000241780`/`f_70002414f0` | I |
| `0x7000241160` | computes a rotation with sinf/cosf and `f_70013f16e0` | C |
| `0x7000241390` | builds a transform with constant 9984.0f from `+0x710` | I |
| `0x70002414f0` | copies a 12-vector pose block and calls `f_7001675870` | I |
| `0x7000241780` | checks float `+0x1c` and selects state 7 or `0x2f` | I |
| `0x70002418e0` | packs pose vectors and calls `f_700167557c` | I |
| `0x7000241bd0` | maps state id `x0` to indices 7/`0x2f` then builds a pose | I |
| `0x7000241c00` | advances the baserunner "`crouch-to-run`" transition, blending radially and choosing the next ani... | C |
| `0x7000241fb0` | copies pose parameters from `x1` into `x8` and calls `f_7000240948` | I |
| `0x7000242010` | initialises the `0x40`-byte block at `+0x87c` with packed colour/float constants (`0x72ff`, `0xff56`, 0xf... | I |
| `0x7000242060` | forwards `LD32[x0+0x4]` and [`+0xa60`]+8 to `f_70001b1f50` | I |
| `0x700024207c` | resolves player by index `+0x4` in `+0x6a8`, calls `f_7000242184` | I |
| `0x7000242184` | resolves player by `+0x4` index and drives animation via `f_7001668dc0` | I |
| `0x70002423cc` | loads `+0x6a8`, calls `f_70001b1f50` on `+0x4` field, returns 1 | I |
| `0x7000242528` | guards on `+0x8` state, then calls `f_700166a51c` and `f_70018c1870` | I |
| `0x70002426c0` | checks `+0x8`, calls `f_70003488e0` and `f_700166a51c` | I |
| `0x70002427b0` | guards `+0x8`, loops calling `f_700165c6bc`, returns 1 | I |
| `0x7000242ab4` | reads `+0x8` flag, calls `f_7001669d88`, returns 0 | I |
| `0x7000242b38` | loads table at `+0xa60`, calls `f_70001b1f50`, returns 0 | I |
| `0x7000242bc0` | if `f_7000242d28` true, calls `f_7001678648` and `f_700143cc7c` | I |
| `0x7000242d28` | loads `+0x6a8`, calls `f_70001b1f50` then `f_7001665e08` | I |
| `0x7000242e2c` | if `+0x8` equals 6, calls `f_7000de8094` and `f_700143cbe0` | I |
| `0x7000242f0c` | loads `+0x6a8`, calls `f_70001b1f50`, tails `f_7000242fc0` | I |
| `0x7000242fc0` | animation step on table `+0xa60`, calls `f_700165b6d8` and `f_7001668dc0` | I |
| `0x70002432cc` | empty virtual stub, 5 lines: prologue and return only | I |
| `0x70002432d0` | zeroes `0x28`-byte struct, calls `f_700024347c`, tails `f_70005e6830` | I |
| `0x700024347c` | allocates via `f_700055a810`(1) and zeroes fields up to `+0xe0` | I |
| `0x7000243668` | looks up registry at `+0x700`, calls `f_70002310a4` then `f_700055a810` | I |
| `0x70002437a0` | if flag `+0xd8` set, runs `f_700024207c` and `f_700024347c` | I |
| `0x7000243b30` | constructs `0x18`-byte object with `+0xc`=`0x7ffffffff`, calls `f_70000cc4bc` | C |
| `0x7000243ba8` | frees the pointer at `+0x0` if set | C |
| `0x7000243bb8` | builds a request, calls `f_7000a8325c` and `f_7000243db8` | I |
| `0x7000243db8` | fielder decision helper calling `f_70002e4650`, `f_70002e8160`, `f_70002eaca0` | I |
| `0x7000244008` | large update calling `f_70002449ec` and `f_70000a7fa0` | I |
| `0x70002449ec` | sets byte `+0x25` from `f_70005e89a8` and calls `f_70002e8160` | I |
| `0x7000244d0c` | unless `+0xc` is -1, calls `f_70002e8160` and `f_70000aa6c0` | I |
| `0x7000244d70` | resets `+0x8` and sets `+0x10`=7, calls `f_70005e6b40` | I |
| `0x7000244ddc` | calls `f_70002e2348`, then tails `f_7000243bb8` with 0 | I |
| `0x7000244e70` | accumulates counter `+0xd8` over weight table at `+0xd4` | I |
| `0x70002450b0` | clamps arg3 against 4, draws via `f_70013f1050` and `f_70013f1090` | I |
| `0x7000245520` | renders widget through `f_70013f1050` and `f_70013f1090` | I |
| `0x700024586c` | builds float args from `+0x1c` and constants, calls `f_70013f1130` | I |
| `0x70002458c4` | reads `+0x78`, emits via `f_70013f1130`, clears `+0xfc` | I |
| `0x7000245a1c` | big widget update calling `f_7000253dcc`, clears `+0x38` | I |
| `0x7000245bb8` | animation blend-tree evaluator: clears `+0xe0` and walks the weighted children, guarded by the Weig... | C |
| `0x7000246bb0` | switches on pointer, calls `f_70018450e8` and `f_7000245bb8` | I |
| `0x7000246f94` | sets `+0xbc`=1, calls `f_7000247318` then tails `f_7000248000` | I |
| `0x7000247004` | computes sinf/cosf from `+0xb8` and stores at `+0x138` | C |
| `0x7000247214` | logs the stored pitch accuracy ("`pitchstoreaccuracy x %.6f y %.6f, PAR %.2f`") and stores the co... | C |
| `0x7000247318` | large pitch resolution calling `f_70018450e8` and `f_700183bf50` | I |
| `0x7000248000` | large pitch follow-through, calls `f_70018c1cf0` and `f_70001ebbc0` | I |
| `0x70002489b8` | sets up arguments then tails `f_7000247318` | I |
| `0x7000248a78` | pitcher reset calling `f_700024c084`, `f_70000bbd60`; clears `+0x24` | I |
| `0x7000248e08` | stores release flags at `+0x5c`..`+0x5f` and pointer `+0x44` | I |
| `0x7000248e5c` | copies 12-byte vector from `x2` to `+0x38`, tails `f_7000247318` | I |
| `0x7000248e70` | indexes table via `f_7000253dcc`, returns float at `+0x24` | I |
| `0x7000248e8c` | indexes table via `f_7000253dcc`, returns float at `+0x14` | I |
| `0x7000248ea8` | pitch-meter update: accumulates into the float at `+0x94` and labels the result "... | C |
| `0x7000249948` | if flag `+0x12` set, blends `+0x50` pair via `f_70013f1050` | I |
| `0x7000249cc8` | reads `+0x78` and `+0xe0`, calls `f_700024b6a8` and `f_70018c1360` | I |
| `0x7000249e38` | AI pitch-accuracy solver; honours the debug widget that forces the AI to throw inside the strike... | C |
| `0x700024ab18` | indexed by `+0x12`, calls `f_700024b7f8` and `f_70018c1870` | I |
| `0x700024b0d0` | returns 1.0f when `+0x12` clear, else draws via `f_70013f1050` | I |
| `0x700024b230` | draws meter via `f_70013f1050`, defaulting to 1.0f | I |
| `0x700024b3a0` | computes max blend weight for state `+0x12`, draws `f_70013f1050` | I |
| `0x700024b6a8` | if state `+0x12` is not 7, converts entry with sinf/cosf | C |
| `0x700024b7f8` | builds shape from table entry `+0x12`, calls `f_70013f1050` | I |
| `0x700024ba80` | searches for a valid inaccuracy spot for the guess zone, retrying and printing the two `CalcValidI`... | C |
| `0x700024be10` | copies 16 bytes from `[x1+0x88]` to `+0x68` | I |
| `0x700024be20` | reads `+0x40`, calls `f_70017c23a0` and `f_70000a8df0` | I |
| `0x700024c01c` | maps field `+0x418` to table index, tails `f_70018c1360` | I |
| `0x700024c084` | returns code 3 when `f_70000a80f0` true, else `f_70001520bc` | I |
| `0x700024c27c` | zeroes `+0x8`/`+0xb8`/`+0xa8`, copies 12 bytes to `+0x98` | I |
| `0x700024c2fc` | resets `+0x8` and `+0xc4`, calls `f_700024c3e4` and `f_70013f1050` | I |
| `0x700024c3e4` | interpolates value at `+0x18` via `f_70000a8d80` and `f_70002ed844` | I |
| `0x700024c560` | windup update calling `f_700024c7e4`, tails `f_70014a691c` | I |
| `0x700024c7e4` | branches on `f_700024c084` result 4, tails `f_70002ebe18` | I |
| `0x700024ca64` | computes vector length with sqrtf, calls `f_70000aa7c0` | C |
| `0x700024cbb8` | enters state 2 at `+0x8`, calls `f_700024ccac` and `f_70005e6b40` | I |
| `0x700024ccac` | tests float `+0xd8`, calls `f_700144343c` and `f_7001442e18` | I |
| `0x700024ce10` | advances `+0x10` by 0.5, tails `f_70000a8c50`, sets state 3 | I |
| `0x700024cf48` | sets the kind word at `+0x8` to 3 and clears `+0xb8` | I |
| `0x700024cf58` | windup start: `f_700024c084` then `f_7000252cc4` and `f_70002eb608` | I |
| `0x700024d208` | gated by `f_7000238ef4`, computes aim vector, calls `f_70013f1050` | I |
| `0x700024d540` | runs `f_700024c084` then `f_700024e060` over buffer `f_70000bb658` | I |
| `0x700024d730` | gated by `f_7000239390`, calls `f_700024d208` and `f_70005e6b40` | I |
| `0x700024d894` | per-frame pitch input update: reaches the controller at `+0xf28`, advances the meter via `f_700024fa`... | I |
| `0x700024dacc` | when the `+0xcd` flag is set, calls virtual slot `+0x60` then tail-calls `f_7000252a98` with the point... | I |
| `0x700024db90` | pitch-meter frame update: advances `f_7000253014` and rebuilds the meter vectors through `f_70002489b8` | I |
| `0x700024e060` | if flag `+0xcc` set, calls `f_700024fe08` and `f_7000239520` | I |
| `0x700024e17c` | large aim update calling `f_70002395e0` and `f_700024ccac` | I |
| `0x700024e7cc` | reads flag `+0xa6`, calls `f_70002e9a20` and `f_700024c084` | I |
| `0x700024e8e8` | turns the analog stick into a pitch angle with sinf/cosf and logs "Analog Pitching Resolved Stick... | C |
| `0x700024ede0` | tests `+0xcc` then calls `f_70002803f0` and `f_700027c760` | I |
| `0x700024efa0` | large update calling `f_7000d1ee18` and `f_7000d45984` | I |
| `0x700024f7c8` | computes the pitch-meter position and pixel and logs "... | C |
| `0x700024fa20` | advances the float accumulator at `+0x3c` and selects among six virtual meter callbacks from the st... | I |
| `0x700024fccc` | uses sub-object at `+0x9654`, calls `f_7000251b50` and `f_700025223c` | I |
| `0x700024fe08` | reads `+0x54` pair, calls `f_70018c16b0` and `f_7000252c18` | I |
| `0x70002500b8` | reads [+8]`+0x148`, calls `f_700143dbb0`, clears `+0xd4` | I |
| `0x7000250148` | sets flag `+0xcc`=1 and state 3, zeroes `0x20` bytes | I |
| `0x70002501b4` | prints "`Pitch Meter Initialized!`", allocates the `0x96c8`-byte meter object and zeroes its small... | C |
| `0x7000250284` | frees pointer at `+0x8a8` and clears the slot | C |
| `0x70002502b4` | initialises state at `+0x8`..`+0x40`, clears `+0x8b0` | I |
| `0x70002502f4` | large pitch-meter update: `f_7000250b60`, `f_7000250f28`, `f_7000251470` | I |
| `0x7000250a60` | formats a three-character key with snprintf "`%c%c%c`" from the meter fields and looks up its glyph | C |
| `0x7000250b60` | loops calling `f_7000250f28` and `f_70000a8c50` | I |
| `0x7000250f28` | indexes `0x14`-stride table at `+0xdb0` by byte `+0xc`, returns count+1 | I |
| `0x700025121c` | indexes `0x14`-stride table at `+0xdb0` and sums float fields | I |
| `0x7000251470` | projects table entry with sinf/cosf, calls `f_70002ea384` | C |
| `0x7000251b50` | computes normals via `f_70000aa760`, calls `f_7000251470` | I |
| `0x7000252110` | zeroes output vector, builds with sinf/cosf and `f_70002ea384` | C |
| `0x700025223c` | increments counter at `+0x9654+0x48` limited to 10/11 | I |
| `0x70002523c0` | clears the float at `+0x18` | I |
| `0x70002523c8` | draws meter arc with sinf/cosf, tails `f_7000252110` | C |
| `0x7000252808` | returns `+0x10` minus 0.0996 minus incoming float | I |
| `0x7000252824` | scales `f_700025121c` result by float at `+0x20` | I |
| `0x7000252850` | writes `x0+0x50` to out pointer, returns `+0x48` | I |
| `0x7000252864` | writes `x0+0x4b50` to out pointer, returns `+0x4c` | I |
| `0x700025287c` | fills command struct type 1 from `x1` vector | I |
| `0x70002528a8` | fills command struct type 2, selects code 3 or 4 | I |
| `0x7000252908` | fills command struct type 3, draws via `f_70013f1090` | I |
| `0x7000252a30` | fills command struct type 4 with 0.5 blend flag | I |
| `0x7000252a98` | fills command struct type 5 from `x1` vector | I |
| `0x7000252ac0` | copies `x1` vector to `+0x28` and `+0x30`, sets `+0x36` | I |
| `0x7000252af4` | fills command struct type 6, draws via `f_70013f1090` | I |
| `0x7000252c18` | fills command struct type 8, calls `f_70018c1360` | I |
| `0x7000252cc4` | scales and draws command structs via `f_70013f1130` | I |
| `0x7000253014` | fills command struct type 7 from `x1` vector | I |
| `0x7000253040` | tests mode 0xb, calls `f_7000253204` and stores bool | I |
| `0x7000253204` | compares pose index with 7, calls `f_700181a6bc` and `f_7000253640` | I |
| `0x7000253640` | converts float to int and negates, calls `f_700181a6bc` | I |
| `0x7000253768` | update calling `f_70016703f0`, `f_70002803f0` and `f_70001db950` | I |
| `0x7000253b1c` | classifies value near 9 into flag `x21`, calls `f_70002803f0` | I |
| `0x7000253d00` | stores pose fields `+0x14`/`+0x1c`, calls `f_7001687d50` and `f_7001687dd8` | I |
| `0x7000253d5c` | clears flag `+0x9b0` for event ids `0x2a2`/`0x29f`/`0x71` | I |
| `0x7000253dcc` | returns cleared slot of `0x28`-stride table at `+0x850` | I |
| `0x7000253df0` | empty-range initialiser: stores `x8` into `+0x10` and `+0x8`, zeroes the pointer at `+0x0` and the word a... | I |
| `0x7000253e04` | if `+0xc` set, loads `+0x20` entry, tails `f_70001b1f50` | I |
| `0x7000253e78` | dispatches animation update through `f_7000d1cd98` and `f_7001356190` | I |
| `0x7000254060` | large action dispatch on `+0x0`/`+0xc` calling `f_7000259850` | I |
| `0x700025489c` | reads `+0xc`, calls `f_7000165f30` and `f_700032a4b0`, returns bool | I |
| `0x7000254b10` | gated by `f_7000165f30`, tails `f_7000d47198` with `+0x70` | I |
| `0x7000254bd0` | true only when [`+0x148`]+8 zero and `+0x10` nonzero | I |
| `0x7000254c40` | checks [`+0x148`]+8 equals 6, tails `f_700146d1d0` | I |
| `0x7000254c68` | action case 0xf: calls `f_70001b0d14` and `f_7000349ad8` | I |
| `0x7000255144` | classifies id against `0x73`, calls `f_7001442e18` and `f_7001350c68` | I |
| `0x7000255204` | reads `+0xc`, calls `f_700146d688` and `f_700146d640` | I |
| `0x7000255440` | action update calling `f_7001667c80`, returns AND of tests | I |
| `0x70002557f4` | true only for state 3 or 6, calls `f_7001469620` | I |
| `0x7000255864` | needs state 1 with `+0x14` set, calls `f_700021ad28` | I |
| `0x70002559dc` | action update calling `f_700143bf44` and `f_700146d218` | I |
| `0x7000255d20` | returns whether [`+0x148`]+8 is zero and `+0x10` set | I |
| `0x7000255d90` | inverted test of [`+0x148`]+8 and `+0x10` | I |
| `0x7000255e00` | checks [`+0x148`]+8 equals 6, tails `f_700146d8a8` | I |
| `0x7000255e30` | loads `+0x6a8` and calls `f_70001b1f50` with id 6 | I |
| `0x7000255f4c` | reads `+0xc`, calls `f_70002560d0` and `f_70000b66a0` | I |
| `0x70002560d0` | tests id `0xc361` then calls `f_700144b270` and `f_700146abcc` | I |
| `0x70002561f0` | reads [`+0x818`]`+0x220`, tails `f_7000197724` with 2.0f | I |
| `0x7000256270` | checks [`+0x148`]+8 equals 6, calls `f_7001468f04` | I |
| `0x70002562d0` | runs only when `+0x8` and `+0x14` are zero, calls `f_7001667c80` | I |
| `0x7000256530` | picks the "`Working throw ring`" or "`Working catch ring`" animation state for the fielder object... | C |
| `0x70002567fc` | calls `f_700016f0c0` and `f_700143bf44` after `f_7000d1cd98` | I |
| `0x70002569b0` | builds the "`Throw Ring`"/"`Catch Ring`" overlay rings; the map's ASTC-codec label looks wrong fo... | C |
| `0x7000256f40` | tests the child at `+0x148`: needs kind `+0x8` == 6 with a live `+0x10` pointer, else the kind 1 fallback | I |
| `0x7000257004` | walks the ring list indexed by the `+0xc` count and checks the byte at `+0x1` of the fetched record | I |
| `0x7000257200` | dispatches slot `+0x60` on `x0` and reports whether the result has `+0x9c` == 1 | I |
| `0x7000257274` | compares field with `0x20` after `+0xc` gate, calls `f_7000378560` | I |
| `0x70002572f0` | calls `f_70001b0418` and `f_7000205edc`, returns 1 | I |
| `0x70002573e0` | action update calling `f_70001b0c6c` and `f_700143bf44` | I |
| `0x7000257688` | calls `f_70001b0b68` and `f_700143cc7c`, returns 0 | I |
| `0x7000257828` | calls `f_700146ea30` and `f_7001667c80` after `f_7000d1cd98` | I |
| `0x700025796c` | action update calling `f_700146e074` and `f_7001468f04` | I |
| `0x7000257c04` | calls `f_7000257e8c` and `f_700143f114`, returns 1 | I |
| `0x7000257e8c` | tests id against `0x73`, tails `f_700143f254` | I |
| `0x7000257f1c` | tests `+0xc` then extracts bit 2, calls `f_700016fad0` | I |
| `0x7000258034` | action update tail-calling `f_700135ed4c`, calls `f_7001469d50` | I |
| `0x70002583c4` | returns false unless `+0x14` equals `0x11` | I |
| `0x7000258570` | compares `+0x14` with `0x12`, calls `f_700143f114` and `f_700143f254` | I |
| `0x7000258680` | large action update calling `f_700143bf44` and `f_700144b270` | I |
| `0x7000258e24` | calls `f_700143db54` and `f_7001442740`, returns bool | I |
| `0x7000259078` | gated by `f_70002567fc`, then calls `f_700016f0c0` | I |
| `0x7000259130` | for event `0x2a` reads `+0x148`, calls `f_7001356190` | I |
| `0x7000259220` | iterates objects via `f_700140f098`, tests flag `+0x10` | I |
| `0x7000259280` | returns whether [+8] zero and [`+0x10`] set | I |
| `0x70002592f0` | returns true when state `+0x8` is 6, calls `f_7001469620` | I |
| `0x7000259348` | action update calling `f_70001b1e74` and `f_700143bf44` | I |
| `0x7000259550` | calls `f_700146adc8` and `f_70001b09c8`, returns false | I |
| `0x70002596d8` | calls `f_700143bf44` and `f_700144b3c0` | I |
| `0x7000259850` | calls `f_70013583e4` and `f_7001440dd0` after `f_7000d1cd98` | I |
| `0x7000259abc` | empty stub, 5 lines: prologue and return only | I |
| `0x7000259ac0` | initialises three `0x1c`-stride sub-objects, tails `f_70005e6830` | I |
| `0x7000259c4c` | zeroes fields across a `0x120`-byte structure | I |
| `0x7000259cc4` | registry lookup at `+0x700`, calls `f_70002310a4` then `f_7000253e04` | I |
| `0x7000259fa0` | registry lookup `+0x700`, calls `f_7000253e78`, virtual `+0x30` | I |
| `0x700025a260` | zeroes the `0x8728`-byte block at `+0x9b8` (tail to memset) | I |
| `0x700025a280` | per-frame "`working`" state update: reads the interpolant at `x2`, calls `f_700025a5d0` and dispatche... | C |
| `0x700025a5d0` | initialises `+0xc0`..`+0xd4` fields, calls `f_700025aaa0` | I |
| `0x700025a7c0` | compares the `+0x40` state words of two ring objects and updates the "`working throw ring`" animation | C |
| `0x700025aaa0` | advances the "`working`" animation: calls `f_70013576dc`, `f_7001440d60` and the `f_70000bebe4`/f_70000... | C |
| `0x700025b130` | vtable slot 27: fills the `0xd8`-byte descriptors at `+0xe0` and `+0x1a0` from the pointer at `+0xcb0` (f... | I |
| `0x700025b1e0` | reads [+0]`+0x258`, tails `f_70000b4070` with `+0x128` | I |
| `0x700025b210` | tests id `0xc364`, calls `f_700144b270` and `f_7001469620` | I |
| `0x700025b478` | propagates `+0x4` state via `f_7000d1e7b8` and `f_7000d1ea3c`, loads `+0xd0` | I |
| `0x700025b4d0` | propagates `+0x4` state, calls `f_70001cf4e4` | I |
| `0x700025b5a4` | propagates `+0x4` state, calls `f_7000208fe4` | I |
| `0x700025b6ac` | propagates `+0x4` state, calls `f_700034a314` and `f_700016fad0` | I |
| `0x700025b798` | large update: `f_700030054c`, `f_7000d1ec74`, `f_700026125c` | I |
| `0x700025c004` | propagates `+0x4` state and returns field `+0xd0` | I |
| `0x700025c05c` | reads flag `+0x10` and vtable `+0xc`, compares with 0xa | I |
| `0x700025c100` | checks flag `+0x10` and vtable field, returns 0 | I |
| `0x700025c160` | dispatches slot `+0x60` and returns `f_7001468f04`'s answer only when the result's `+0x9c` is 6 | I |
| `0x700025c1a0` | virtual call through vtable `+0x60`, reads `+0x9c` | I |
| `0x700025c220` | grows `+0xc` toward 0.0498 limit with sinf/cosf, calls `f_700025c388` | C |
| `0x700025c388` | uses `+0xa48` sub-object, sinf/cosf, calls `f_700135027c` | C |
| `0x700025c470` | clears the 16-bit field at `+0x2`, the byte at `+0x42` and the two pointers at `+0x8`/`+0x10` | I |
| `0x700025c480` | large update: `f_700030054c`, `f_70000a7770`, `f_700146adc8` | I |
| `0x700025c9a4` | propagates `+0x4` through `f_7000d1ec74`, calls `f_700023103c` | I |
| `0x700025cad0` | forwards `+0x4` through `f_7000d1ea3c`, calls `f_70003a6aa0` | I |
| `0x700025cb80` | true when arg is 4 and flag `+0x10` matches | I |
| `0x700025cbe0` | reads `+0x8` and `+0x10` of object, calls `f_700012cedc` | I |
| `0x700025ccf0` | checks [`+0x148`]+8 equals 6, tails `f_700146d1d0` | I |
| `0x700025cd20` | reads `+0x8`/`+0x10` pair, calls `f_700146a85c` and `f_7001469824` | I |
| `0x700025cee4` | for state 0xd calls `f_70016703f0` and `f_7001664f40` | I |
| `0x700025cf6c` | propagates `+0x4` state, calls `f_700030083c` | I |
| `0x700025d154` | rebuilds the pose from the floats at `+0x18`, `+0x14` and `+0xc` and dispatches through `f_700025c9a4` | I |
| `0x700025d324` | inverts `f_700025c9a4` result and returns it | I |
| `0x700025d39c` | computes sinf/cosf placement, calls `f_700135027c` and `f_700167557c` | C |
| `0x700025d48c` | compares `+0x4` with `0x1e`, calls `f_700025d57c` and `f_700025d654` | I |
| `0x700025d57c` | propagates `+0x4`, calls `f_700026379c`, tails `f_70000ec4a0` | I |
| `0x700025d654` | calls `f_7001460f74`, tails `f_70014610c0` with 1.0f | I |
| `0x700025d770` | tests bit (1<<`+0x300`) of a mask, calls `f_70001b0c6c` | I |
| `0x700025d878` | large update using fma, calls `f_700146b2ac` and `f_700143f114` | I |
| `0x700025dd94` | propagates `+0x4` state, calls `f_70000ecdc0` and `f_7001664f40` | I |
| `0x700025df58` | calls `f_7001469adc` and `f_700146ba34` for the `+0x4` state | I |
| `0x700025e350` | checks [`+0x148`]+8 equals 1, calls `f_7000262aa0` | I |
| `0x700025e3b4` | the "`working ring`" per-frame update: resolves the ring via `f_7001453dec` and `f_7000260c70` and re... | C |
| `0x700025ed50` | large update: `f_700165c5a8`, `f_700166fbc0`, tests `+0x1` against `0x1e` | I |
| `0x700025f530` | large update selecting code `0x1a`/`0x1b`, calls `f_7001664f40` | I |
| `0x700025fe90` | true when `+0x8` is 6 and `+0x1` matches | I |
| `0x700025ff30` | very large update: `f_70002131a8`, `f_70001b1e44`, tests `+0x8` vs 3 | I |
| `0x7000260b5c` | propagates `+0x4`, calls `f_70014086e4` and `f_70002dea98` | I |
| `0x7000260c28` | tracks byte `+0x0` change and stores state at `+0x1c` | I |
| `0x7000260c70` | when `+0x8` is 1, compares floats via `f_7001385acc` and `f_700135751c` | I |
| `0x7000260d98` | tests `+0x8` against 9, calls `f_70002ad2e8` and `f_700025d57c` | I |
| `0x7000260ff4` | reads state word at `+0x4` and calls `f_70002bf884` | I |
| `0x70002610ec` | advances state at `+0x4` then tails `f_7000320f18` | I |
| `0x70002611f0` | clears flag bytes `+0x2` and `+0x42`, stores `+0x1c`, returns 0 | I |
| `0x7000261220` | third copy of the `+0x9c` == 6 probe: dispatches slot `+0x60`, then calls `f_700146da94` | I |
| `0x700026125c` | state check: compares `+0x4`, calls `f_700143bf44`, returns bool | I |
| `0x7000261320` | reads two values via `f_70002179d0` and `f_7000217a30` and blends them | I |
| `0x700026137c` | animation state step writing state byte at `+0x1`, calls `f_7000264030` | I |
| `0x7000261780` | stores `LD64[x8+0xb78]` at `[x0]` and calls `f_7001657330` | I |
| `0x7000261c14` | update: square-roots a distance and branches on its sign | I |
| `0x700026255c` | builds a bit mask from `+0x700`, tests byte table at `+0x11` | I |
| `0x7000262860` | checks state at `+0x4` and tails `f_700025cf6c` | I |
| `0x70002628f0` | tail-call thunk to `f_700025cf6c` | I |
| `0x70002628f4` | tests flag word at `+0x5b0` against `0x1c` then runs a handler | I |
| `0x7000262a60` | same `+0x9c` == 6 probe as its neighbours, this one calling `f_700010a3d4` | I |
| `0x7000262aa0` | virtual dispatch through vtable slot `+0x60`, reads `+0x9c` | I |
| `0x7000262b68` | initialiser clearing `+0x2`/`+0x42` and setting `+0x4`, `+0x18`, `+0x3c` | I |
| `0x7000262bc0` | checks mode at `+0x258` for 4 or 2 and returns 0.5 | I |
| `0x7000262ca4` | main update: reads child `+0x8`, calls `f_700026125c` and `f_7000262bc0` | I |
| `0x7000263680` | dispatches to `f_70002638fc` or `f_7000263b08` after `f_700025c480` | I |
| `0x700026379c` | checks state at `+0x4` against -1 then calls `f_70003a6aa0` | I |
| `0x70002638fc` | clears `+0x24` then calls `f_70002628f4` and tests its bool | I |
| `0x7000263b08` | runs `f_7000264528` then `f_700026137c` to drive the next state | I |
| `0x7000263da4` | update calling `f_700025dd94` and `f_700135027c` with float state | I |
| `0x7000264030` | computes a 0/1 flag from a float compare and updates channels | I |
| `0x7000264424` | switches on byte at `+0x0` (0xd or 0x9) then tails `f_700025d57c` | I |
| `0x7000264528` | checks state at `+0x4`, calls `f_70002649b4`, tests byte `+0x0` | I |
| `0x7000264960` | range-tests byte `+0x0` (8..0xe, under `0x1e`), calls `f_700025d654` | I |
| `0x70002649b4` | reads floats at `+0xc`/`+0x18` and sign of `+0xa8`, calls `f_700025f530` | I |
| `0x7000264bd8` | range-checks argument against `0x200`, `0x3c`..`0xfa`, 0x6; returns bool | I |
| `0x7000264c6c` | empty function, 5 lines: prologue and return only | I |
| `0x7000264c70` | vtable slot 5 computes cosf(x) scaled by pi | C |
| `0x7000264cb0` | initialises the `0x40`-byte block at `+0x1b8` with the same packed colour/float constants as the `+0x8`... | I |
| `0x7000264d00` | vtable slot 0: seeds the two floats 0.1 and 0.35 and tail-calls `f_70018c1360` | I |
| `0x7000264d1c` | vtable slot 1: takes the child at `x1+0x60` and returns a value built from `f_70001b1f50` and f_70001... | I |
| `0x7000264e0c` | vtable slot 3: maps the request code `x1` through the 5-entry float table at `+0x9b0`, with an `x1`-6 f... | I |
| `0x7000264e6c` | vtable slot 5: dispatches slot `+0x18` then returns a float pair (0.15 with a 0.35-based flag) | I |
| `0x7000264ea8` | vtable slot 2: dispatches slot `+0x18` on two objects and combines the answers through `f_70013f1050` | I |
| `0x7000264fbc` | vtable slot 4: reads the child at `x1+0x60` and returns 0.25 scaled by the -0.083 curve from f_7000... | I |
| `0x7000265064` | reads globals at `+0xde8` and `+0xdf0`, calls `f_70000a7360` | I |
| `0x700026517c` | forwards the `+0xde8`/`+0xdf0` pair with offset `+0x10` | I |
| `0x7000265224` | same shape as `f_700026517c`: forwards `+0xde8`/`+0xdf0` with `+0x10` | I |
| `0x70002652cc` | gathers `+0xde8`/`+0xdf0` scene data and processes it at length | I |
| `0x7000265380` | builds the "`Loco Ring`" locomotion overlay and returns state `0x12` or `0x13` from the branch test | C |
| `0x7000265a6c` | vtable slot 5: for `x1` in 6..8 reads the `+0xb0` word behind `+0x728` and returns its adjusted value | I |
| `0x7000265aec` | vtable slot 3: 5-entry float table lookup at `+0xd90` with the `x1`-6 fallback (sibling of `0x7000264e0c`) | I |
| `0x7000265b5c` | instantiates the bat-boy and ball-boy stools ("`LFBatboyStool`", "`RFBatboyStool`", "... | C |
| `0x7000265ea0` | vtable slot 0 stores object base at `[x0]` and tests `+0x1f8` | I |
| `0x7000265f14` | deleting destructor: calls `f_7000265ea0` then free | C |
| `0x7000265f38` | vtable slot 3: tail-calls `f_7000265f50` only when the kind word at `+0x10` is 4 | I |
| `0x7000265f50` | large pose update reading `+0x8` and writing 32.0 constants | I |
| `0x7000266164` | vtable slot 4: runs the ballboy decision chain when the flag byte at `+0xaa0` is set, via `f_7000348`... | I |
| `0x7000266338` | slot-6 predicate: rejects `x1` above `0xb9`, then tails `f_7000266360` when `LD32[x1+0x594]` equals LD32[... | I |
| `0x7000266360` | ballboy/working-ring state dispatcher: reads child `+0x148` and `+0x540`, then calls the stand and si... | C |
| `0x7000266690` | sets up the `SITTING IDLE` pose on the player reached through `[x0+0x8]` and its child `+0x148` | C |
| `0x7000266918` | empty function, 5 lines: prologue and return only (4-byte body) | I |
| `0x700026691c` | runs the sit-to-stand transition (`SIT 2 STAND`) back into the standing idle pose | C |
| `0x7000266ad0` | SIT 2 `STAND` transition state: full v8-v15 save plus 482 lines of pose and turn work | C |
| `0x70002671a8` | FOUL OVER WALL reaction: drives the standing idle pose while the foul ball is out of play | C |
| `0x70002675b0` | return-to-position sequence: handles the `RETURN` TO POS delay and turn phases | C |
| `0x7000267ee0` | stand-to-sit transition into the `SITTING IDLE` pose | C |
| `0x70002681d0` | working-ring state step: memsets the scratch block, reads child `+0x148` and calls the ring pose he... | C |
| `0x7000268c60` | second working-ring step with only a v8 save: memset plus the `f_700135027c`/`f_7001435640` sequence... | C |
| `0x7000269428` | const stub, 7 lines: returns 1 in vtable `0x7002176c58` slot 2 | I |
| `0x7000269430` | empty function, 5 lines: prologue and return only, vtable `0x7002176c58` slot 5 | I |
| `0x7000269434` | unreachable trap stub: 12-byte body with 2 `rt_udf` sites, vtable `0x7002176c58` slot 7 | I |
| `0x7000269440` | fills the record at `+0x1fc` with default values (0.0 at `+0x10`, packed constants, 32.0f at `+0x94`) | I |
| `0x70002695cc` | vtable slot 8 reads child `+0x8` and `+0x148`, calls `f_700146e0d4` | I |
| `0x7000269674` | predicate: returns 1 only if the pose state at [`x0`+8]->`+0x148`->`+0x8` equals 1, otherwise 0 | I |
| `0x70002696a0` | shared ARB working-ring update with 22 callers: stores `x4` at `sp+0xdc` and runs `f_700143bf44`/f_7001... | C |
| `0x700026a238` | empty function, 5 lines: prologue and return only, vtable `0x7002176cb8` slot 0 | I |
| `0x700026a23c` | empty function, 5 lines: prologue and return only, vtable `0x7002177fb0` slot 6 | I |
| `0x700026a240` | type handler on `+0x9c` calling catch predicates `f_700146d688`/`f_700146d5f4` | I |
| `0x700026a4f4` | predicate: true when `+0x10` flag clear and type `+0xc` == 0xe | I |
| `0x700026a548` | predicate: true when `+0x10` flag clear and type `+0xc` == 0xf | I |
| `0x700026a59c` | predicate: true when `+0x10` flag clear and type `+0xc` == `0x10` | I |
| `0x700026a5f0` | predicate: same shape as `A4F4`, type `+0xc` == 0xe | I |
| `0x700026a644` | predicate: same shape as A548, type `+0xc` == 0xf | I |
| `0x700026a698` | predicate: same shape as `A59C`, type `+0xc` == `0x10` | I |
| `0x700026a6ec` | predicate: true when `+0x10` clear and type `+0xc` == 3 | I |
| `0x700026a740` | predicate: true when `+0x10` clear and type `+0xc` == 2 | I |
| `0x700026a794` | checks type `+0x9c` and argument `x2`, calls `f_700026a91c` | I |
| `0x700026a91c` | predicate: true when `+0x10` clear and type `+0xc` == 5 | I |
| `0x700026a970` | reaction handler keyed on `+0xbc` == 0xd, calls `f_700026af0c` | I |
| `0x700026af0c` | predicate: type `+0xc` == 7 and `+0xbc` == `0x26` | I |
| `0x700026af78` | returns true when `+0xbc` == `0x14` and flag `+0x10` set | I |
| `0x700026afd4` | predicate: true when `+0x10` clear and type `+0xc` == 1 | I |
| `0x700026b028` | checks `+0xbc` == `0x24` and byte `+0xb` == 1 | I |
| `0x700026b0b0` | returns true when `+0xbc` == `0x23` and flag `+0x10` set | I |
| `0x700026b10c` | guards `x1` then calls `f_7000165354` and `f_7001469620` | I |
| `0x700026b274` | large update calling `f_7000184870` and `f_70001848e8` on two objects | I |
| `0x700026b5e0` | huge loco-ring/moving-catch transition state machine (5520 lines) that builds temp and placeholde... | C |
| `0x7000270724` | guards null, zeroes vector, sets w=1, calls `f_7001437e00` | I |
| `0x70002708a0` | loops on counter at `+0x104` calling `f_700143a720` | I |
| `0x7000270920` | computes delta between `+0x104` and `+0x108`, calls `f_7001444d10` | I |
| `0x70002709c0` | predicate: non-null, type at `+0x8` is 6, `+0x10` checked | I |
| `0x7000270a30` | predicate: `+0xbc` is `0x1c` or `0x1a` | I |
| `0x7000270ad4` | predicate: `+0xbc` is `0x1c`/`0x1a` plus byte `+0x10` checks | I |
| `0x7000270b80` | after `f_700141075c`, dispatches through vtable `+0x60` of the result and tests its `+0x9c` == 1 | I |
| `0x7000270bc0` | same dispatch shape for `f_700146b2ac`: returns whether the result's `+0x9c` equals 6 | I |
| `0x7000270c00` | `f_700146a1f4` wrapper: virtual dispatch through `+0x60` then test of `+0x9c` == 6 | I |
| `0x7000270c40` | `f_700146aff4` wrapper: virtual dispatch through `+0x60` then test of `+0x9c` == 6 | I |
| `0x7000270c80` | `f_7001468f04` wrapper: virtual dispatch through `+0x60` then test of `+0x9c` == 6 | I |
| `0x7000270cc0` | `f_700146ab24` wrapper: virtual dispatch through `+0x60` then test of `+0x9c` == 6 | I |
| `0x7000270d00` | `f_700146a268` wrapper: virtual dispatch through `+0x60` then test of `+0x9c` == 6 | I |
| `0x7000270d40` | range test on `+0xbc` (0x6..`0x23`) returning one bit | I |
| `0x7000270de0` | predicate: non-null, flag `+0x10` clear, type check on vptr`+0xc` | I |
| `0x7000270e50` | predicate: type at `+0x8` is 1 and `+0x10` non-null | I |
| `0x7000270ec0` | predicate: type at `+0x8` is 1 with extra field checks | I |
| `0x7000270f30` | `f_700146c960` wrapper: virtual dispatch through `+0x60` then test of `+0x9c` == 6 | I |
| `0x7000270f70` | `f_700146a48c` wrapper, 22 lines: virtual dispatch through `+0x60` then test of `+0x9c` == 6, no trap s... | I |
| `0x7000270fac` | clears `+0x8` then tails `f_70000c06a8` on global `+0xa60` | I |
| `0x7000270fcc` | handler for mode `+0x5b0` == `0x15`, calls `f_70003488a8` | I |
| `0x70002713f0` | guards `+0xbc` == `0x23` then runs a 2069-op body | I |
| `0x7000271448` | Get ball in ring state (2370 lines): fetches the ball into the `working ring` and writes the `+0x8`... | C |
| `0x7000273730` | predicate: non-null, type at `+0x8` is 1 and `+0x10` set | I |
| `0x7000273798` | vtable slot 3 memsets a buffer and tail-calls `f_700055a810` twice | C |
| `0x7000273984` | shifts four arguments into `x2`..`x5` and calls `f_700144b3c0` | I |
| `0x70002739d0` | predicate: non-null, type at `+0x8` is 1 | I |
| `0x7000273a40` | checks child `+0x148` has type 1 and non-null `+0x10` | I |
| `0x7000273ab0` | guard predicate then large body that calls `f_70005e6b40` | I |
| `0x7000273b18` | loco-ring reset: zeroes `+0x28`/`+0x2a`/`+0x48`, stores -1.0f at `+0x30`/`+0x40`, tails `f_70000c06a8` on `+0x20` | I |
| `0x7000273b64` | loco-ring slot 2: tests the `+0x5b0` state word against `0x15` and `0x1e`, then calls `f_7000270fcc` | I |
| `0x7000273d88` | loco-ring slot 4 per-frame step: bails out when `f_70000a77f0` is true, else runs the dispatch helpers | I |
| `0x7000274124` | saves `+0x1c` into `+0x20` then calls five sub-handlers | I |
| `0x7000274210` | reads child `+0x8`, calls `f_7000185d6c` then a setup chain | I |
| `0x7000274360` | throw-cancel dispatch: reads `LD8[x0+0x540]` and logs the thrower and target of the cancelled throw | C |
| `0x7000274474` | large state handler masking a status word and comparing with `0x58` | I |
| `0x7000274a60` | loco-ring rebuild: gathers the working-ring child via `f_7000178ca0` and retargets, testing the 0x5... | C |
| `0x70002751ac` | checks child `+0x8` type `+0x40` == 1 and reads `+0x1c` | I |
| `0x700027529c` | reads `+0x148` and requests clip `0xc371` via `f_700143bf44` | I |
| `0x70002753d4` | requests clip `0xc371` then calls `f_7001466c4c` and `f_7000191150` | I |
| `0x7000275528` | reads child `+0x8`, calls `f_70003488c8` then `f_700016fad0` | I |
| `0x7000275654` | gates through `f_700018f510`/`f_7000172590` then calls `f_7001434290` | I |
| `0x7000275860` | predicate on child `+0x148` type 6 then tails `f_700146d478` | I |
| `0x7000275888` | walks list at `[x1]`, self-tails to `f_7000275888`, then frees | C |
| `0x7000275a00` | loco-ring slot 6: on message `0x40` looks the entry up in `f_70000c06b8` and tails `f_7000275888` | I |
| `0x7000275a70` | deleting destructor for vtable `0x7002176cb8` slot 1: tail to operator delete (`f_70005b19d0`) | I |
| `0x7000275a74` | initialiser: stores vtable at `+0x0`, arg at `+0x8`, sets `+0x10`=5 | I |
| `0x7000275aa4` | empty function, 5 lines: prologue and return only, vtable `0x7002176d08` slot 0 | I |
| `0x7000275aa8` | deleting destructor: calls `f_7000275aa4` then free | C |
| `0x7000275acc` | vtable slot 3: on state `+0x10` == 5 computes atan2f | C |
| `0x7000275b54` | slot 4 step: copies the `+0x20` flag byte through `f_700143db54`, calls `f_70001c97f0` and `f_70005e6b40` | I |
| `0x7000275c84` | message switch on `0x224`/`0xde`/`0xba` routing to `f_7000275cdc`, `f_70002766cc` and `f_700027620c` | I |
| `0x7000275cdc` | working-ring message handler dispatching to the hips-idle, face-runner and face-batter pose helpers | C |
| `0x700027620c` | working-ring handler that falls back to the standing idle pose through `f_7000279a80` | C |
| `0x70002766cc` | state query helper: reads child `+0x148` and the `+0x660` sub-object before calling `f_70000c4290`/f_70... | I |
| `0x7000276904` | decides between standing idle and post-play idle after a play; 2 callers, indirect=17 | C |
| `0x7000276c44` | sets flag bits at `+0x28` and calls `f_70013f1200` | I |
| `0x7000276d88` | jump-table dispatch on `x0-0x14` (nine cases), calls `f_700146ff90` | I |
| `0x700027701c` | requests the `STAND_TO_HIPS` into `HIPS IDLE` pose with timing args `0x14` / `0xb4` / `0x1e` | C |
| `0x7000277134` | stance selector: picks a hips / turn / crouch / facing transition from the child `+0x148` state byte | C |
| `0x7000277660` | batter-facing idle: handles `CROUCH_TO_FACE_BATTER` and drives `FACE_BATTER IDLE` with the ARB ri... | C |
| `0x7000277b88` | falls back from the batter-facing crouch to standing idle when the `+0x660` query says so | C |
| `0x7000277da0` | pickoff out: plays `CROUCH_TO_PICKOFF_OUT` (args `0x2a`, 0x7, `0xb4`) then returns to standing idle | C |
| `0x7000277ebc` | pickoff safe variant of the crouch-to-stand recovery, same `0x2a` / 0x7 argument setup | C |
| `0x7000277fe0` | post-play sequence: `PRE_POST_PLAY` then `POST_PLAY` phases before standing idle | C |
| `0x7000278410` | reaction state: turn-to-face, `PRE REACTION IDLE` and `HR_REACTION` clips for the home-run reaction | C |
| `0x70002788c0` | slap-hands celebration, then back to the standing idle pose | C |
| `0x7000278f90` | second return-to-position handler (delay then turn) for the working-ring player | C |
| `0x70002796a8` | post-play idle pose update reading the child `+0x148` chain | C |
| `0x7000279a80` | crouch-to-stand recovery into standing idle or turn-to-face; 500 lines and 2 callers | C |
| `0x700027a1b0` | post-play stand-to-hips pose request using the same 2 / 2 / `0x1e` timing arguments | C |
| `0x700027a338` | post-play idle: chooses `STAND_TO_FAIR` or `STAND_TO_FOUL` after the play | C |
| `0x700027a654` | large update computing atan2f and calling `f_700135027c` and `f_70013f1200` | C |
| `0x700027a8f0` | avoid-ball dodge state that afterwards turns to face the ball | C |
| `0x700027adb0` | avoid-player sidestep state driven by the same pose helpers as the avoid-ball state | C |
| `0x700027b420` | signal sequence state machine: pre-signal idle, signal turn, signal runner and post-signal idle | C |
| `0x700027bf10` | fills a second record at `+0x308` with packed default constants (`+0x1c` and `+0x24` get the same word) | I |
| `0x700027bf60` | getter for the int field at `+0x3cc` of the object in `x8`; 4 callers | I |
| `0x700027bf70` | getter for the int field at `+0x3d0` of the object in `x8`; code shape getter | I |
| `0x700027bf80` | setter storing both arguments at `+0x3cc` and `+0x3d0` | I |
| `0x700027bf9c` | returns constant 0 | I |
| `0x700027bfb0` | returns -1.0f or zero from the `x2` < 1 compare, calls `f_7001385ae8` | I |
| `0x700027c000` | returns -1.0f when the high word of `x2` is under `0x12` | I |
| `0x700027c050` | sets vector constants 1 and 0 then calls `f_700027c348` | I |
| `0x700027c348` | large composite build that writes state 2 at `+0xd8` | I |
| `0x700027c760` | getter for the byte at [`[x0+0x118]+0x10`], called from 81 sites | I |
| `0x700027c76c` | vtable slot 4 entry: sets the `+0xd4` flag, clears `+0xd8`, then steps the pose sub-object | I |
| `0x700027c8d8` | vtable slot 5: special-cases message `0x2d9` and then tails `f_7001445e18` | I |
| `0x700027c9c4` | slot 17 per-frame pose update: tests the `0xc0000` flag bits and runs the source-chain lookups | I |
| `0x700027ced0` | large slot-2 transition step: runs the transition table and writes the `+0xd8` sub-state value 2 | I |
| `0x700027de00` | returns a pointer to global `+0x778` plus 0x8 | I |
| `0x700027de10` | reads child pointer at `+0x8` and tails `f_70001b0bec` | I |
| `0x700027de18` | reads child `+0x8`, picks 0 or 9, calls `f_700135a3f4` | I |
| `0x700027df68` | writes float 0.1 to `+0xc0` and refreshes animation | I |
| `0x700027e29c` | guards `+0x18` == `0x2da` then calls `f_7001386d40`/`f_7001386e48` | I |
| `0x700027e450` | slot 13: takes the object at `[x0+0xc0]` and builds the pose from `+0x78`, calling `f_70014494dc` | I |
| `0x700027e570` | stride state: sets up `STRIDE IDLE` and handles `STRIDE CANCEL`; 258 lines, 3 callers | C |
| `0x700027e93c` | branch helper: tests `f_7001674ac8`'s result then queries the `+0x728` sub-object before `f_7000285ee8` | I |
| `0x700027eaa4` | at-bat handler calling `f_700027de18` and `f_700135359c` | I |
| `0x700027ed14` | slot 32: loops over the ring entries while the `0x1000000` flag bit is clear | I |
| `0x700027ee3c` | step-out state machine: stores the owner at `+0x3f0` and cycles the `StepOut` pres/idle clips | C |
| `0x700027fa24` | reads child `+0x8` and computes a value via `f_7001444d10` | I |
| `0x700027fba0` | slot 17 pose update: resolves the ring target from `x1` (`x3` = 0) and runs `f_700144b3c0` plus the loo... | I |
| `0x700027fdf0` | bunt stance state machine: `Bunt Set`, `Bunt Idle` and `Bunt Unset` clips, owner stored at `+0x3f0` | C |

</details>
<details>
<summary><code>0x7000280000</code> to <code>0x70002bffff</code> · 490 functions</summary>

| Address | Role | Tag |
|---|---|---|
| `0x7000280130` | slot 5: writes `x9` into `+0x60` of the object at [`[x0+0x3f0]+0x58`] when bit 0 of `+0x28` is set | I |
| `0x70002801e0` | slot 5 variant: only writes when the `+0x100` timer has reached the `+0x108` value | I |
| `0x7000280280` | slot 17 pose update for the hit-reaction ring, same identity-argument shape as `0x700027fba0` | I |
| `0x70002803f0` | shared accessor: `f_7000d1cd98` then tail `f_7000206034` | I |
| `0x7000280404` | reads child at `+0x8` and tails `f_70001b0bb4` | I |
| `0x700028040c` | slot 32: re-issues the ring pose lookup and the `f_70005e8834` / `f_70005e6b40` event calls | I |
| `0x700028053c` | swing classification: picks `Swing WayIn` / `Early Swing` / `WayOut`, `Swing Practice` or... | C |
| `0x7000280c6c` | forwards child `+0x8` to `f_70003488e0` | I |
| `0x7000280c74` | starts a batched call using ids `0x271` and `0x2cb` | I |
| `0x7000280ce4` | take-pitch and miss classification: `Take Pitch`, Bunt Miss, Bunt `Take Pitch`, Swing Miss Bat Slip | C |
| `0x70002813fc` | wrapper: sets up 1 and calls `f_700055a810` and `f_7001443f10` | I |
| `0x7000281480` | reads battery state at `+0x7a8` and byte `+0x86`, compares a float | I |
| `0x70002814a8` | creates the `BatterCheckSwingRing` state: operator new, clears `+0xc0` and initialises the ring | C |
| `0x7000281604` | check-swing handler: reads `[x0+0x400]`, requests clip `0x2e` and can fall back to `STRIDE IDLE` | C |
| `0x7000281a44` | slot 17 override: builds the identity pose arguments and tails `f_700144a2d0` | I |
| `0x7000281bac` | slot 32 query: returns 0 unless `x1` and `[x19+0x10]` are set, then follows the `+0x6a8` chain | I |
| `0x7000281c3c` | hit-by-pitch reaction clips: `Stride HBP`, `Stride HBP Miss`, `Bunt HBP`, `Bunt HBP Miss` and... | C |
| `0x70002820bc` | tests argument against 3..5, stores `+0x108`, calls `f_70013f2478` | I |
| `0x7000282158` | slot 32: refreshes the ring entry with `f_700144b3c0`, reads `LD32[x0+0x18]` and tails `f_700144b96c` | I |
| `0x70002822c8` | decrements the `+0x108` counter unless `+0x328` is -1, then tails `f_700144b984` | I |
| `0x70002822e0` | reads child `+0x8` and its `+0x148`, calls `f_700181a6bc` | I |
| `0x70002824ec` | reads child `+0x8` then global `+0x998` and calls `f_700181a6bc` | I |
| `0x7000282550` | walk and appeal-walk departure: plays `Walk`, `Walk Run`, Bunt Swing Miss Run and Bunt Swing Out;... | C |
| `0x7000284220` | adds the float at `+0x114` and writes it to `+0x10c` | I |
| `0x7000284348` | walks `+0x260` to `+0x68` to `+0x18` and calls `f_70013f1200` | I |
| `0x7000284470` | calls virtual slot at `+0x268` then clears `+0x148` and `+0x134` | I |
| `0x70002844b8` | minimal slot 17 override: zero pose vector, then tail `f_700144a2d0` | I |
| `0x700028457c` | slot 2: on messages `0x2e3` / `0x2e6` / `0x2e9` stores `x9` into the byte at `+0x32c` of `[x8+0xb8]` | I |
| `0x70002845bc` | returns constant 0 (7 lines), used by 4 callers as a false or null answer | I |
| `0x70002845c4` | builds the whole batter ring set: Batter Main, `StepIn`, `StepOut`, Bunt, Swing and `PostPitch` rings | C |
| `0x7000284fc4` | stores result at `+0x58`, calls `f_70014857b4`, clears `+0x134` | I |
| `0x700028501c` | multi-base destructor: stores vtable pointers, self-tails, frees | C |
| `0x70002851c8` | adjustor thunk: subtracts `0x10` from `x0` and tails the destructor `f_700028501c` | I |
| `0x70002851d0` | adjustor thunk: subtracts `0x18` from `x0` and tails the destructor `f_700028501c` | I |
| `0x70002851d8` | deleting destructor: calls `f_700028501c` then free | C |
| `0x70002851fc` | deleting destructor for this`-0x10`: `f_700028501c` then free | C |
| `0x7000285224` | deleting destructor for this`-0x18`: `f_700028501c` then free | C |
| `0x700028524c` | batter state step keyed on the stance: reads `[x0+0x8]` through `f_70001b0418` and the `+0x14c` counter | C |
| `0x70002856cc` | sets up floats 0.5 and 0.6 then tails `f_700028581c` | I |
| `0x700028581c` | zeroes a large struct at global `+0x7a0` and resets the at-bat | I |
| `0x70002859dc` | chains `f_7000d1e798` then `f_70001db950` then `f_70001e23d8` | I |
| `0x7000285a34` | debug callback: prints the ring-callback marker with puts and tails the swing-zero update | C |
| `0x7000285a78` | batter walk-up presentation: Walk Up, Presenation In and Step In clips (1128 bytes) | C |
| `0x7000285ee0` | setter: clears the flag byte at `+0x12e` | I |
| `0x7000285ee8` | resolves the player object at `[x0+0x8]` via `f_70001b0bec` and refreshes the `+0x998` sub-object | I |
| `0x7000285f84` | clears `+0x3250`, `+0x134`, `+0x164` then tails `f_700027e570` | I |
| `0x7000286028` | slot 7: forwards the child `+0x148` through the virtual call at `+0x80`/`+0x28` then tails the stride h... | I |
| `0x7000286070` | reads `+0x78`, builds a vector, then tails `f_7001367be0` | I |
| `0x70002860c8` | conditionally zeroes the `+0x124` int when bit 0 of `x1` is set | I |
| `0x70002860d4` | slot 6 pose blend: splits on `x1` above `0x209` and tails the player routine `f_7001367be0` with a comp... | I |
| `0x7000286468` | initialises vectors to 0 and 1 then calls `f_70018c1360` | I |
| `0x70002865c4` | guards `+0x100` against -1 then calls `f_7001869df4` | I |
| `0x7000286718` | walks global `+0x688` and calls `f_70000a77b0` and `f_70000a7460` | I |
| `0x7000286954` | reads `+0x688` and negates a bool from `f_70000a7fa0` | I |
| `0x7000286a1c` | batter per-pitch bookkeeping: counts pitches this AB and inning and formats the pitch-count line | C |
| `0x7000286dd4` | huge handler branching on clip `0xc368` through `f_700143bf44` | I |
| `0x7000286f30` | large at-bat resolution: adds the run, updates the score state and calls `f_7000289740`; 1687 lines | C |
| `0x700028872c` | zeroes the swing motion after the pitch and logs the transition; 957 lines, 2 callers | C |
| `0x7000289458` | sums counters at `+0x144`/`+0x140` and fields at `+0x10` | I |
| `0x7000289480` | returns whether `f_700028949c`() result is below 3 | I |
| `0x700028949c` | shared accessor: `f_7000d1cd98`, `f_7000206034`, then reads result `+0x8` | I |
| `0x7000289724` | returns whether `f_700028949c`() result is below 6 | I |
| `0x7000289740` | huge play-result handler masking flags at `+0x3250` | I |
| `0x700028a04c` | pitch-event helper: writes the `+0x164` field on the object reached through `x25+0x6a8` | I |
| `0x700028a42c` | stores the boolean at `+0x121` from a float comparison against 1.0 | I |
| `0x700028a8e0` | check-swing timing evaluation: compares swing against check timing, logs it and memcpys the resul... | C |
| `0x700028b17c` | reads child `+0x8` and calls `f_700028cfc0` and `f_70000ab500` | I |
| `0x700028b418` | requests clips `0xc369` and `0xc36a` via `f_700143bf3c` | I |
| `0x700028b4a4` | guards `f_70000a7870` then refreshes animation with `f_7001678648` | I |
| `0x700028b64c` | fires event `0x5a` through `f_70005e8834` and `f_70005e6b40` | I |
| `0x700028b688` | composite calling `f_70018c16b0` and `f_70013f2478` on the batter | I |
| `0x700028ba84` | returns true when `f_700028949c`() is 0xe, 2, 5, 8 or 0xb | I |
| `0x700028bab0` | requests clip `0xc366` at line `0x2be` via tail `f_700143bf3c` | I |
| `0x700028bac4` | requests clip `0xc366` twice at lines `0x2bf` and `0x2c0` | I |
| `0x700028bb14` | double virtual call through vtable `+0x78` then musttail slot `+0xb0` | I |
| `0x700028bc14` | requests clip `0xc36e` at lines `0x2df` and `0x2d3` | I |
| `0x700028bc64` | requests clip `0xc36e` at lines `0x2dd` and `0x2ea` | I |
| `0x700028bd04` | guards `f_70000a7360` then calls `f_70002396c8` with `0xa5ec` | I |
| `0x700028bf70` | requests clip `0xc36a` at lines `0x2c3` and `0x2c4` | I |
| `0x700028bfb8` | tails `f_7001486408`(1,0) when child `+0x58` and `+0x170` exist | I |
| `0x700028c024` | reads `+0x58` and `+0x280` then tails `f_700148364c` | I |
| `0x700028c070` | indexes float table `+0x478` by `+0x4c`, adds 0.04 and halves | I |
| `0x700028c0a0` | returns the float constant 0.0399 | I |
| `0x700028c0b0` | returns float at table `+0x478` indexed by `+0x4c` | I |
| `0x700028c0c8` | tests argument against 3..5 and `+0x118+0x10`, tails `f_70013f2478` | I |
| `0x700028c10c` | calls `f_70013f2478` with `0x3c`, copying `x2` into `x3`..`x6` | I |
| `0x700028c140` | runs a reaction sequence when a float is non-negative | I |
| `0x700028c348` | getter for the pointer at [`[x0+0x8]+0x38`], used by 8 callers | I |
| `0x700028c354` | loops while a float pair stays below 2, tests byte at `+0x78+0xc` | I |
| `0x700028c3d0` | returns whether the 16-bit field at `+0x38+0x6` is non-zero | I |
| `0x700028c3e8` | requests clips `0xc366` then `0xc369` via `f_700143bf3c` | I |
| `0x700028c49c` | same shape as `f_700028c3e8`: clips `0xc366` then `0xc369` | I |
| `0x700028c550` | queries clip `0xc368` with `f_700143bf44` and returns its result | I |
| `0x700028c618` | requests clip `0xc368` at line `0x2e2` via tail `f_700143bf3c` | I |
| `0x700028c62c` | checks `+0x170` == `0x10` then requests clip `0xc36e` at `0x2de` | I |
| `0x700028c6bc` | requests clip `0xc36e` at line `0x2d0` | I |
| `0x700028c6d0` | requests clip `0xc36b` at lines `0x2cb` and `0x2ce` | I |
| `0x700028c734` | requests clip `0xc36d` at lines `0x2e3` and `0x2e6` | I |
| `0x700028c784` | returns 0 unless clip `0xc36d` is active, then calls `f_70016703f0` | I |
| `0x700028c7c8` | requests clip `0xc36a` at line `0x2c5` | I |
| `0x700028c7dc` | queries clips `0xc366` and `0xc369` with `f_700143bf44` | I |
| `0x700028c854` | requests clip `0xc36a` at line `0x2c3` and returns 0 | I |
| `0x700028c8c0` | requests clip `0xc366` at lines `0x2be` and `0x2c0` | I |
| `0x700028c924` | requests clip `0xc36e` at `0x2df` with a zero vector | I |
| `0x700028c9b8` | queries clip `0xc368` else requests `0xc36b` at `0x2eb` | I |
| `0x700028ca2c` | reads values via `f_70002e2348` and `f_70002eb590`, calls `f_70018688e4` | I |
| `0x700028cbb0` | reads global `+0x6d0`, calls `f_700028e27c`, returns a bool | I |
| `0x700028cc78` | tests byte `+0x14c` and 16-bit `+0x80` == 2 | I |
| `0x700028ccb4` | fires event `0x5d` through `f_70005e8834` and `f_70005e6b40` | I |
| `0x700028cd30` | clears the output at `[x1]` and starts a new animation set | I |
| `0x700028cf08` | sets bit `0x2000000` in global `+0x3250` when `x1` is set | I |
| `0x700028cf28` | requests clips `0xc366` then `0xc369` at line `0x2d7` | I |
| `0x700028cfa0` | returns true when `f_700028949c`() is 9 through 12 | I |
| `0x700028cfc0` | requests `0xc369` else `0xc36a` via `f_700143bf3c` | I |
| `0x700028d01c` | asserts game state via `f_70001fc168` then runs the reaction | C |
| `0x700028d254` | large copy-and-animate pass: memcpy plus a 5.0 float | C |
| `0x700028d9ac` | reads child `+0x128` and calls `f_7001869df4` | I |
| `0x700028daa0` | large handler on global `+0x6b8` calling `f_70006e1ae0` | I |
| `0x700028e274` | forwarder: child `+0x8` to `f_70001b0bec` | I |
| `0x700028e27c` | reads child `+0x8` and returns the float at `+0xf4` | I |
| `0x700028e44c` | getter returning the address `[x0+0x78]` + `0xf8` of that sub-field | I |
| `0x700028e458` | getter for the float at [`[x0+0x78]+0xf4`] | I |
| `0x700028e464` | reads mode at global `+0x3230` and calls `f_7001868fd4` | I |
| `0x700028e4c8` | memsets its output and fills it via `f_70000c8a40` | C |
| `0x700028e790` | child `+0x8` to `f_70001b0bec` then tails `f_70000aab00` | I |
| `0x700028e7a8` | compares a 64-bit field of global `+0x998` with a call result | I |
| `0x700028e7f0` | recursive helper requesting clip `0xc36a`, calls `f_7001368050` | I |
| `0x700028e968` | sends animation messages `0xc36e` / `0x2df` to the player's `+0x98` object then tails `f_700028e7f0` | I |
| `0x700028ea0c` | sibling message path `0xc36e` / `0x2d3` with the opposite flag arguments (`x1` = 1, `x2` = 0) | I |
| `0x700028eab0` | reads child `+0x8` and calls `f_70002eb644` and `f_7000206094` | I |
| `0x700028ec24` | copies a struct with memcpy then calls `f_7001687d50` | C |
| `0x700028f10c` | calls `f_7000154008` and returns a float from global `+0x7a0` | I |
| `0x700028f154` | getter for the float at `+0x798` (`0x778` + `0x20`); 2 callers | I |
| `0x700028f164` | getter for the float at `+0x79c` (`0x778` + `0x24`); 2 callers | I |
| `0x700028f174` | getter for the float at `+0x7a0` (`0x778` + `0x28`); 2 callers | I |
| `0x700028f184` | returns the 16-bit value at `+0x82` when a float is positive | I |
| `0x700028f1a8` | getter for the float at [`[x0+0x118]+0x2c`] | I |
| `0x700028f1b4` | tests byte `+0x14c` and 16-bit `+0x80` == 1 | I |
| `0x700028f1f0` | tests byte `+0x14c` and byte `+0x84` == 0 | I |
| `0x700028f22c` | returns a pointer to global `+0x778` plus `0x90` | I |
| `0x700028f23c` | returns true when `f_700028949c`() is 3 through 5 | I |
| `0x700028f25c` | range predicate on `f_700028949c` result: true outside 9..11 | I |
| `0x700028f27c` | predicate: `f_700028949c` result equals 0xe or 0xc/0xd | I |
| `0x700028f2a0` | predicate: `f_700028949c` result equals 8 or 6/7 | I |
| `0x700028f2c4` | returns 1 when `f_700028949c` result is at least 6 | I |
| `0x700028f2e0` | tests bitmask `0x2492` at `f_700028949c` result index | I |
| `0x700028f308` | returns 1 when `f_700028949c` result equals 0xf | I |
| `0x700028f324` | looks up object 9 via `f_70000a88e0` then checks fields | I |
| `0x700028f450` | sets the `+0x12e` flag when `f_700028bc64` returns true, then runs the check-swing path | I |
| `0x700028f5bc` | virtual dispatch at vtable`+0x50` then stores 1 at `+0x144` | I |
| `0x700028f624` | sets the int field at `+0x144` to 1 (called from the `0x70002022f0` path) | I |
| `0x700028f630` | reads `+0x144` flag after `f_700166a3c0` validity check | I |
| `0x700028f66c` | clears `+0x144` when byte `+0x14c` set and counter small | I |
| `0x700028f70c` | reports through `f_700143bf3c` with ids `0xc36e` and `0x2d0` | I |
| `0x700028f760` | returns low byte of `f_70001b080c`(*(this`+0x8`)) | I |
| `0x700028f77c` | getter for the int at [`[x0+0x8]+0x40`]; 23 callers | I |
| `0x700028f788` | tail-forwards field `+0x8` to `f_70001b0418` | I |
| `0x700028f790` | tail-forwards field `+0x8` to `f_70001b0c44` | I |
| `0x700028f798` | thunk: tail-calls `f_700028e27c` with the same arguments; 2 callers | I |
| `0x700028f79c` | const stub, 7 lines: returns `0x51` in vtable `0x7002176f40` slot 7 | I |
| `0x700028f7a4` | deleting destructor for vtable `0x7002176f40` slot 1: tail to operator delete | I |
| `0x700028f7a8` | const stub, 7 lines: returns 0 in vtable `0x7002176f40` slot 8 | I |
| `0x700028f7b0` | empty function, 5 lines: prologue and return only, vtable `0x7002177020` slot 0 | I |
| `0x700028f7b4` | deleting destructor with 2 trap sites: tail to operator delete, vtable `0x7002177020` slot 1 | I |
| `0x700028f7c0` | slot 3: builds the ring's clip list from the `+0x104` count and `+0x10c` index, allocating through f_... | I |
| `0x700028f9f4` | const stub, 7 lines: returns `0x53` in vtable `0x7002176d68` slot 7 | I |
| `0x700028f9fc` | const stub, 7 lines: returns 0xb in vtable `0x7002177020` slot 8 | I |
| `0x700028fa04` | const stub, 7 lines: returns 1 in vtable `0x7002176d68` slot 9 | I |
| `0x700028fa0c` | slot 23 timer: advances the `+0x108` counter past the `+0x100` limit and tails `f_7001444034` | I |
| `0x700028faac` | vtable slot 27: zeroes buffer then fills via `f_7001443f10` | I |
| `0x700028fb48` | slot 28 getter: returns max(0, the `+0x114` int) through an arithmetic-shift mask | I |
| `0x700028fb54` | slot 29: wraps the argument modulo the `+0x104` count and stores it in `+0x114` | I |
| `0x700028fb7c` | deleting destructor for vtable `0x7002177140` slot 1: tail to operator delete | I |
| `0x700028fb80` | const stub, 7 lines: returns 0xb in vtable `0x7002176d68` slot 8 | I |
| `0x700028fb88` | deleting destructor for vtable `0x7002177260` slot 1: tail to operator delete | I |
| `0x700028fb8c` | deleting destructor for vtable `0x7002176d68` slot 1: tail to operator delete | I |
| `0x700028fb90` | empty function, 5 lines: prologue and return only, vtable `0x7002177380` slot 0 | I |
| `0x700028fb94` | deleting destructor for vtable `0x7002177380` slot 1: tail to operator delete | I |
| `0x700028fb98` | const stub, 7 lines: returns 0xb in vtable `0x7002177380` slot 8 | I |
| `0x700028fba0` | empty function, 5 lines: prologue and return only, vtable `0x70021774a0` slot 0 | I |
| `0x700028fba4` | deleting destructor for vtable `0x70021774a0` slot 1: tail to operator delete | I |
| `0x700028fba8` | const stub, 7 lines: returns 0xb in vtable `0x70021774a0` slot 8 | I |
| `0x700028fbb0` | deleting destructor for vtable `0x70021775c0` slot 1: tail to operator delete | I |
| `0x700028fbb4` | empty function, 5 lines: prologue and return only, vtable `0x7002176ed8` slot 2 | I |
| `0x700028fbb8` | empty function, 5 lines: prologue and return only, vtable `0x7002176ed8` slot 3 | I |
| `0x700028fbbc` | const stub, 7 lines: returns 1 in vtable `0x7002176ed8` slot 4 | I |
| `0x700028fbc4` | empty function, 5 lines: prologue and return only, vtable `0x7002176ed8` slot 5 | I |
| `0x700028fbc8` | empty function, 5 lines: prologue and return only, vtable `0x7002176f18` slot 2 | I |
| `0x700028fbcc` | deleting destructor for vtable `0x70021775e8` slot 1: tail to operator delete | I |
| `0x700028fbd0` | slot 2: virtual call through the `+0x268` sub-object, then stores 1.0f into the pose at `+0x10` | I |
| `0x700028fc44` | deleting destructor for vtable `0x7002177610` slot 1: tail to operator delete | I |
| `0x700028fc48` | slot 4: loads and applies the batting_ik.pose IK data to the batter | C |
| `0x700028fd6c` | deleting destructor for vtable `0x70021776f0` slot 1: tail to operator delete | I |
| `0x700028fd70` | slot 4: when the `+0xc8` flag is set, steps the `+0xc0` chain and tails `f_7001444f34` | I |
| `0x700028fe44` | slot 5: clears the `+0xd0` pointer then tails the base step `f_7001445e18` | I |
| `0x700028fe4c` | slot 17: converts the `+0xd0` state into pose values and tails `f_70014440f4` | I |
| `0x700028feb4` | deleting destructor for vtable `0x70021777d0` slot 1: tail to operator delete | I |
| `0x700028feb8` | deleting destructor for vtable `0x70021778f0` slot 1: tail to operator delete | I |
| `0x700028febc` | deleting destructor for vtable `0x7002177a10` slot 1: tail to operator delete | I |
| `0x700028fec0` | deleting destructor for vtable `0x7002177b30` slot 1: tail to operator delete | I |
| `0x700028fec4` | deleting destructor for vtable `0x7002177c50` slot 1: tail to operator delete | I |
| `0x700028fec8` | deleting destructor for vtable `0x7002177d70` slot 1: tail to operator delete | I |
| `0x700028fecc` | passes constant `0x6c` to `f_70005e6b40` | I |
| `0x700028fef8` | empty function, 5 lines: prologue and return only, vtable `0x7002176d68` slot 0 | I |
| `0x700028fefc` | deleting destructor for vtable `0x7002177e90` slot 1: tail to operator delete | I |
| `0x700028ff00` | slot 12 thunk: after checking `[x0+0x8]`, forwards the virtual call at vtable `+0xd0` of `x0` | I |
| `0x700028ff1c` | builds the bullpen catcher's ring set: `Bullpen Catcher Receive`, Throw, Catch and... | C |
| `0x7000290338` | builds formatted buffer via `f_7001443f10`, stores result at `+0x100` | I |
| `0x70002904b8` | destructor: installs vptr `+0xf68` and frees field `+0x20` | I |
| `0x7000290594` | deleting destructor: calls `f_70002904b8` then frees self | I |
| `0x70002905b8` | `SCREAM` (Sony audio engine) cue step for the pre-pitch wait and walk-back states; 623 lines, indir... | C |
| `0x7000290f04` | walks the `+0x40` counter list on the `[x0+0x8]` object, calling `f_70018c1a40` per entry (audio cue path) | I |
| `0x70002913b8` | computes sinf-driven curve and feeds `f_70013f16e0` audio helpers | I |
| `0x70002916d8` | message-specific (`0xc35c`) dispatch that finally tails `f_7000291f18` with the `+0x100` object | I |
| `0x700029186c` | slot 5: resolves the player `+0x98` object, virtual-calls slot `+0x18` and tails `f_7000155d38` on `+0x38` | I |
| `0x70002918a8` | slot 4 pose step: sets bits `0x3000000` in the flag word and tails `f_7001444dfc` | I |
| `0x7000291cb0` | reads subobject `+0xb0` and calls `f_700144b3c0` with args | I |
| `0x7000291f18` | branches on `+0x40` against `0x1a` then calls `f_7000291cb0` | I |
| `0x7000292130` | slot 3: reads the `+0x18` count and `+0x10` pointer and reallocates them through `f_700055a810` | I |
| `0x7000292184` | slot 4: virtual call at vtable `+0xc0`, then tails `f_7001444f34` | I |
| `0x70002921b8` | slot 5 reset: clears `+0x8` and `+0x20` and clears bit 17 (`0x20000`) in the `+0x28` flag word | I |
| `0x70002921ec` | const stub, 7 lines: returns 4 in vtable `0x70021780e0` slot 8 | I |
| `0x70002921f4` | slot 13: scales the clip duration (float divide) when bit `0x20000` is set in the `+0x28` flag word | I |
| `0x7000292354` | vtable slot 17: tests bit 21 of `+0x28`, tails `f_7000292f94` | I |
| `0x70002923b4` | slot 23 reset: calls `f_7001444034` then clears `+0x8`, `+0x20` and bit 17 of the `+0x28` flag word | I |
| `0x70002923e8` | deleting destructor for vtable `0x7002178000` slot 1: tail to operator delete | I |
| `0x70002923ec` | slot 4: branches on `+0x18` == 3 and runs the `f_7001667c80` / `f_700143dbb0` chain | I |
| `0x7000292520` | slot 17 pose update keyed on the `0x1a` state, using the `+0xb0` source object | I |
| `0x7000292818` | deleting destructor for vtable `0x70021780e0` slot 1: tail to operator delete | I |
| `0x700029281c` | slot 26: reads the `+0xfc0` table entry and calls `f_70018c1a40` on it | I |
| `0x700029288c` | empty function, 5 lines: prologue and return only, vtable `0x70021781c8` slot 0 | I |
| `0x7000292890` | deleting destructor for vtable `0x70021781c8` slot 1: tail to operator delete | I |
| `0x7000292894` | const stub, 7 lines: returns 0xb in vtable `0x70021781c8` slot 8 | I |
| `0x700029289c` | slot 32: when `f_700143bf3c`(`0xc35c`, 4) is true uses the `+0x710` object, then tails `f_700144b96c` | I |
| `0x70002928ec` | deleting destructor for vtable `0x70021782e8` slot 1: tail to operator delete | I |
| `0x70002928f0` | deleting destructor for vtable `0x7002178408` slot 1: tail to operator delete | I |
| `0x70002928f4` | slot 4: virtual call at vtable `+0xc0` then steps the `+0xb0` source object through `f_7001444f34` | I |
| `0x7000292a18` | slot 5 reset: clears `+0x8` and `+0x20` and clears bit 17 (`0x20000`) of the `+0x28` flags | I |
| `0x7000292a4c` | slot 23 reset for vtable `0x7002178408`: `f_7001444034` then clears `+0x8`, `+0x20` and bit 17 | I |
| `0x7000292a80` | slot 26: registers event `0x39c5` on the `+0xc0` emitter and then calls `f_70001060e4` | I |
| `0x7000292ac8` | deleting destructor for vtable `0x70021784f0` slot 1: tail to operator delete | I |
| `0x7000292acc` | slot 17: picks the `+0x258` entry of the `+0xb0` source and tails `f_70014440f4` | I |
| `0x7000292b48` | slot 23 reset for vtable `0x70021784f0`: `f_7001444034` then clears `+0x8`, `+0x20` and bit 17 | I |
| `0x7000292b7c` | slot 26: registers event `0x39c7` on the `+0xc8` emitter and then calls `f_70001060e4` | I |
| `0x7000292bc4` | deleting destructor for vtable `0x70021785d8` slot 1: tail to operator delete | I |
| `0x7000292bc8` | vtable slot 4 entry: dispatches the object's own vtable `+0xc0`, then calls `f_7001444f34` to update... | I |
| `0x7000292cec` | vtable slot 17: reads the pose's `+0xb0` and `+0x258` fields, calls `f_7001664f40`, then tails `f_700144`... | I |
| `0x7000292d68` | reset entry: zeroes `+0x8`/`+0x20` and clears bit 17 of `+0x28`, then calls `f_7001444034` | I |
| `0x7000292da4` | vtable slot 26: skips the update when the sign bit of `+0xd0` is set, else runs the pose work endin... | I |
| `0x7000292f60` | deleting destructor: tail-calls operator delete on this (vtable `0x70021786c0` slot 1) | C |
| `0x7000292f64` | returns 0 unless the `+0x18` code of `x3` equals 3; on a match it tails `f_7000292f94` | I |
| `0x7000292f94` | requires arg `+0x18` equal 3 then calls `f_7001467160` | I |
| `0x700029307c` | creates the "`Catcher Ring`" reaction entry: names it through `f_7001443f10` and zeroes the `+0xc0` pair | C |
| `0x700029318c` | vtable slot 4: caches the owner at `+0xb00`, resolves the `+0x998` sub-object and tails `f_700144ade0` | I |
| `0x700029322c` | vtable slot 33: maps the `+0xb08` state code (minus 7) to index `0x1fe` and tails `f_700144b984` | I |
| `0x70002932d8` | vtable slot 17: takes the `+0xaf8` controller and runs `f_70002934f0` with the `f_70016703f0` family | I |
| `0x7000293424` | forwards field `+0x8` to `f_70001b0bec`, tails `f_70000aab00` | I |
| `0x700029343c` | reads manager `+0x148` and reports via `f_700143bf3c` | I |
| `0x70002934f0` | reads state words `+0x3c0` and `+0x3c4`, returns 1 | I |
| `0x70002936a0` | reads `+0x300` then tails `f_700144c46c` after helper calls | I |
| `0x7000293764` | vtable slot 21: applies the ring transition when bit 0 of `x3` is set, then tails `f_700144c46c` | I |
| `0x7000293840` | calls `f_70016703f0`, advances `+0xa60`, ends in `f_700144bba0` | I |
| `0x7000293b10` | reset entry: zeroes `+0xc8` and `+0xcc`, calls `f_7001444034` and clears bit 17 of `+0x28` | I |
| `0x7000293b4c` | vtable slot 4: resets the object through `f_70002803f0` and sets its state field `+0xc8` to 1 | I |
| `0x7000293bf8` | vtable slot 17: state machine on `+0xc8` (compared with 2) calling `f_700028cf08` and `f_7000293d8c` | I |
| `0x7000293d8c` | calls `f_70002989f8` on field `+0x30` then queries a7360 helpers | I |
| `0x700029403c` | indexes array at `+0x18` by computed 0/1 index | I |
| `0x70002940f4` | vtable slot 26: returns table entry `0x76` or `0x75` from the `+0xc0` table depending on a flag | I |
| `0x7000294154` | tests (*(*(this`+0x18`)`+0xb08`) minus 1) below 2 | I |
| `0x700029416c` | creates the "`Catcher Catch`" reaction entry with `f_7001443f10` and registers it through `f_700055a810` | C |
| `0x7000294298` | vtable slot 3: zeroes `+0xd0`/`+0xc0`/`+0x1e2`, then allocates the clip through `f_700055a810` | I |
| `0x70002943a4` | constructor stores args at `+0xd0`, `+0xc0` and byte `+0x1e2` | I |
| `0x7000294564` | vtable slot 4: clears the pose state then rebuilds it through `f_70002947dc` (145 elided ops) | I |
| `0x70002947dc` | computes the catcher ring blend with sinf and tails the pose blend `f_7001444d10` | I |
| `0x7000294bf4` | vtable slot 5: when `+0xd4` is clear, resolves the clip from `+0x25c`/`+0x258` and stores the pose at +... | I |
| `0x7000294c84` | reads owner `+0xc8`, returns bit from `f_70000a7360` path | I |
| `0x7000294d3c` | dispatches on `f_70000a7360` then calls `f_70002a0ebc` | I |
| `0x7000294ee8` | vtable slot 17: large catcher pose update calling `f_70002955a4`, `f_7001386cc8` and `f_7001446100` | I |
| `0x70002955a4` | zeroes vector lanes then calls `f_70013576dc` | I |
| `0x7000295728` | tail-forwards subobject `+0x268` to `f_700135c360` with null arg | I |
| `0x7000295780` | virtual dispatch through `+0x268` then `+0x20` and `+0x30` | I |
| `0x70002957d8` | dispatch via `+0x268` then stores -1.0 float | I |
| `0x7000295820` | vtable slot 15: returns the float pair at `+0xd8`, or dispatches vtable `+0x68` and returns zero | I |
| `0x7000295854` | vtable slot 10: returns -1.0f unless a flag and `+0xc0` gate pass, else tails `f_7001442e18` | I |
| `0x70002958c8` | tests flag at `+0xc0`/`+0x10` then dispatches at `+0x9e8` | I |
| `0x7000295918` | vtable slot 26: returns a table entry indexed by `+0xc` of the `+0xc0` sub-object's `+0x38` record | I |
| `0x700029597c` | creates the "`Catcher Trans Ring`" entry, allocating with operator new and a "Radial" transition | C |
| `0x7000295af8` | destructor thunk: installs the vtable at `+0x4c8` and dispatches the sub-object's destructor | I |
| `0x7000295b20` | deleting destructor calling `f_7000295af8` then frees | I |
| `0x7000295b44` | vtable slot 17: per-frame update of the `+0x4c0` state calling `f_700137f0d8` and `f_7001385a9c` | I |
| `0x7000295e88` | 9672-byte animator (vtable slot 4) that selects the "`Hit Reaction`", "`HR Watch`" and "... | C |
| `0x7000298450` | sets halfword flag `+0x94` and calls `f_70002a11d0` | I |
| `0x7000298514` | computes sqrtf distance and stores float at `+0x1c` | I |
| `0x700029867c` | switches on arg minus 1 in 0..3, calls `f_700016f0c0` | I |
| `0x70002987f0` | returns the object from `f_700146cf6c` only when its `+0x9c` kind equals 6, else 0 | I |
| `0x700029882c` | queries `f_70000a7360`/a7390 then tails `f_7001445e18` | I |
| `0x70002988e8` | vtable slot 5: when state `+0x4c0` is 3, checks the `+0x248` pointer, then tails `f_7001445e18` | I |
| `0x70002989f8` | sets up three args then calls `f_7000298c58` with float compare | I |
| `0x7000298c58` | large state dispatcher calling `f_70002e2348` and `f_70001593f4` | I |
| `0x70002996bc` | returns 1 when `+0xc0` path value equals `0x4a` | I |
| `0x7000299710` | compares `+0x70`+8 float against 1.25 then `f_700166c170` | I |
| `0x700029975c` | tests byte `+0x171` of object reached via `+0x818` | I |
| `0x70002997e0` | returns 1 when `f_70001b21a8` low byte equals 2 | I |
| `0x7000299830` | tests bytes `+0x329` and `+0x330` under `+0xb0` | I |
| `0x700029987c` | calls `f_7001664f40` on `+0xb0` then `f_70002999a4` | I |
| `0x70002998d0` | resolves the fielder via `f_70002e2348`, then blends its clip through `f_7001441368` and `f_7001445f00` | I |
| `0x70002999a4` | calls `f_70002998d0` then issues `f_700144d090` events | I |
| `0x7000299c10` | reports twice via `f_700143bf3c` with id `0xc359` | I |
| `0x7000299c80` | switches on (arg/`0x10`) and `0xffff` equal `0x17`, calls `f_700144ce30` | I |
| `0x7000299e48` | vtable slot 4: switches on the `+0x18` code (`0x1fc` or `0x1fe`) and runs the matching reaction helper | I |
| `0x700029a120` | vtable slot 17: reaction state machine over the `+0x18` code, ending in a `f_700144ce30` pose entry | I |
| `0x700029a5b0` | builds event record then calls `f_700029b1a0` | I |
| `0x700029a990` | reads `+0xc0` array, tails `f_700146ff90` with id 6 | I |
| `0x700029aac0` | vtable slot 26: large dispatch on the `+0xc0` sub-object that picks a state code and calls `f_700029`... | I |
| `0x700029b1a0` | allocates a `0x100`-byte block (align 8) from the `+0x918` pool and fills it; body quotes "`333@`" | C |
| `0x700029b434` | vtable slot 4: tests the `+0x678` record with `f_7000a59138`, then tails `f_7001444f34` | I |
| `0x700029b544` | vtable slot 26: refreshes the pose, then pushes a type-6 event into `f_700146ff90` | I |
| `0x700029b5c8` | thunk: calls `f_7000d1cd78` then tails `f_7000206064` | I |
| `0x700029b5dc` | vtable slot 17: allocates `0x18` bytes through the vtable `+0x50` and runs `f_70002a11d0` | I |
| `0x700029b734` | creates the "`Catcher Signs`" clip with `f_7001443f10` and stores the result at `+0x28` | C |
| `0x700029b7c0` | returns minimum of two floats after `f_70000a8d80` check | I |
| `0x700029b804` | vtable slot 4: dispatches the base `+0xc0` update, then chooses among three animation helpers | I |
| `0x700029b8b4` | reset entry: fills `+0xc4`/`+0xcc`/`+0xd8`/`+0xe8` with -1.0f values and calls `f_7001444034` | I |
| `0x700029b910` | vtable slot 17: per-frame reaction update calling `f_70002e8304`, `f_70000a86a0` and `f_7000292354` | I |
| `0x700029bb44` | vtable slot 5: resolves the clip from `+0x25c`/`+0x258` and stores the pose pointer at `+0x28` | I |
| `0x700029bbdc` | vtable slot 26: reads the `+0x6a8` record's `+0x31c0` field and picks the reaction state | I |
| `0x700029be24` | creates the "`Catcher Start`" clip through `f_7001443f10` and stores it at the result pointer | C |
| `0x700029bf50` | vtable slot 32: tests flags `0xc356`/`0x201` via `f_700143bf3c`, then tails `f_700144b96c` | I |
| `0x700029c028` | vtable slot 28: queries the `+0x688` sub-object's vtable `+0x78` and `+0x70` and clamps against zero | I |
| `0x700029c07c` | handler reads manager `+0x148` and calls `f_7000298450` | I |
| `0x700029c358` | fills three 16-byte fields at +0 and `+0x10`, logs `0xc359` | I |
| `0x700029c448` | `SCREAM` audio: builds the catcher reaction bank, calling `f_700029307c`, `f_700029be24` and `f_700029597c` | C |
| `0x700029c95c` | destructor sets two vptrs at +0 and `+0x10` then frees | I |
| `0x700029ca90` | destructor thunk: subtracts `0x10` from this and tails the real destructor `f_700029c95c` | I |
| `0x700029ca98` | deleting destructor: calls `f_700029c95c` then frees self | I |
| `0x700029cabc` | deleting destructor with this adjusted by minus `0x10` | I |
| `0x700029caf0` | catcher stance machine: drives "`SQUAT`", "`PRE_SET`", "`TO_SET`", "`SET_IDLE`" and "`PRE_CATCH`"... | C |
| `0x700029d510` | vtable slot 5: resolves the catcher's clip from `+0x25c`/`+0x258` and tests `f_700143bf3c` | I |
| `0x700029d5d4` | empty function, 5 lines: prologue and return only (vtable `0x7002178d58` slot 4) | I |
| `0x700029d5d8` | vtable slot 7: caches the owner at `+0xb00` and tails `f_700144ce30` after the `+0xaf8` ring lookup | I |
| `0x700029d6b0` | vtable slot 8: updates transforms via `f_700134f0f4` and `f_7001346e24` | I |
| `0x700029d820` | thunk: subtracts `0x10` from this and tails `f_700029d6b0`, the transform updater of the same class | C |
| `0x700029d828` | clears byte result then calls `f_700024c084` and `f_700144b3c0` | I |
| `0x700029db70` | reads `+0x8` and calls `f_700028f154`/`f_700028f164`/`f_700028f174` | I |
| `0x700029de28` | tests `+0xb08` in 7..8 and returns bytes `+0xb0c`/`+0xb0d` | I |
| `0x700029de40` | getter: returns the byte at `+0xb0c` of the object held at `+0x18` | I |
| `0x700029de4c` | getter: returns the byte flag at `+0xb0d` of the object held at `+0x18` | I |
| `0x700029de58` | tests (*(this`+0x18`)`+0xb10`) against `0x10` and 0xe | I |
| `0x700029de74` | getter: returns the byte flag at `+0x1e2` of the object held at `+0x78` | I |
| `0x700029de80` | 7184-byte fielder play-resolution routine; the body quotes "`erCardNextAskPlayer`" | C |
| `0x700029fa90` | large handler calling `f_700027c760` and `f_700146ff90` | I |
| `0x70002a0500` | builds vectors and calls `f_7001661328`/`f_70013f0260` | I |
| `0x70002a0ad8` | vtable slot 6: message handler for ids `0x21f`/`0xfa`/`0x45` that runs `f_700029de80` | I |
| `0x70002a0d70` | calls `f_700144b3c0` with five arguments on `+0x18` | I |
| `0x70002a0e10` | stores lookup result from `f_7001413170` into out pointer | I |
| `0x70002a0ea8` | tests (*(this`+0x30`)`+0x4c0`) equals 7 | I |
| `0x70002a0ebc` | reads `+0x8` and calls `f_70001b0bb4`/`f_70000a7fa0` | I |
| `0x70002a10ec` | virtual dispatch with flag bit `0x1000000000000` set | I |
| `0x70002a11d0` | motion update calling `f_700165c5a8` and `f_700165c5f0` | I |
| `0x70002a13e8` | clears output byte then calls `f_700143dbb0` and `f_7001442e18` | I |
| `0x70002a148c` | tail-forwards manager `+0x148` with id `0xc358` | I |
| `0x70002a149c` | checks `+0x170` equals 0xd then calls `f_7001466bac` | I |
| `0x70002a15d4` | reads manager `+0x148` and calls `f_70014661d0`/6228/6184 | I |
| `0x70002a16cc` | requires `+0x170` equal 0xd then queries manager `+0x148` | I |
| `0x70002a1764` | membership test via `f_700143bf4c` with key field `+0x30` | I |
| `0x70002a17b4` | same membership test via `f_700143bf4c` using key `+0x30` | I |
| `0x70002a1804` | membership test via `f_700143bf4c`, third copy | I |
| `0x70002a1854` | membership test via `f_700143bf4c`, fourth copy | I |
| `0x70002a18a4` | membership test via `f_700143bf4c`, fifth copy | I |
| `0x70002a18f4` | combines `+0x98` table with membership tests then `f_700146b77c` | I |
| `0x70002a1a78` | calls `f_700144b3c0` then reads `+0x68` chain to `+0xb00` | I |
| `0x70002a1b30` | predicate: returns 1 when the 16-bit field at `+0x94` is non-zero, else 0 | I |
| `0x70002a1b40` | getter: returns the 32-bit state at `+0xc8` of the object held at `+0x68` | I |
| `0x70002a1b4c` | getter: returns the 32-bit field at `+0xb00` of the object held at `+0x18` | I |
| `0x70002a1b58` | indexes table at `+0xd8` using signed word `+0xfc` | I |
| `0x70002a1b90` | calls `f_700144b3c0` then writes float pair at `+0x10` | I |
| `0x70002a1c80` | maps the `+0xb08` state code through the `+0x8e4` index table into the `+0x774` value table | I |
| `0x70002a1d5c` | deleting destructor: tail-calls operator delete (vtable `0x70021786e8` slot 1) | C |
| `0x70002a1d60` | constant getter: returns 0xb (vtable `0x70021786e8` slot 8) | I |
| `0x70002a1d68` | deleting destructor: tail-calls operator delete (vtable `0x7002178de8` slot 1) | C |
| `0x70002a1d6c` | deleting destructor: tail-calls operator delete (vtable `0x7002178808` slot 1) | C |
| `0x70002a1d70` | constant getter: returns 0xb (vtable `0x7002178a30` slot 8) | I |
| `0x70002a1d78` | deleting destructor: tail-calls operator delete (vtable `0x7002178ed0` slot 1) | C |
| `0x70002a1d7c` | deleting destructor: tail-calls operator delete (vtable `0x7002178fb8` slot 1) | C |
| `0x70002a1d80` | deleting destructor: tail-calls operator delete (vtable `0x7002178b50` slot 1) | C |
| `0x70002a1d84` | deleting destructor: tail-calls operator delete (vtable `0x7002178c38` slot 1) | C |
| `0x70002a1d88` | empty function, 5 lines: prologue and return only (vtable `0x7002178db0` slot 3) | I |
| `0x70002a1d8c` | returns 0 (vtable `0x7002178db0` slot 4, 7 lines) | I |
| `0x70002a1d94` | deleting destructor: tail-calls operator delete (vtable `0x70021790a0` slot 1) | C |
| `0x70002a1d98` | vtable slot 4: copies `x1`'s `+0x0` into `+0xc0`, clears `+0xc8` and tails `f_7001444f34` | I |
| `0x70002a1dd8` | vtable slot 26: builds an event with id `0x62` and code `0x13` or 0x6, calling `f_700055b040` | I |
| `0x70002a1e78` | deleting destructor: tail-calls operator delete (vtable `0x7002179188` slot 1) | C |
| `0x70002a1e7c` | vtable slot 2: gates on `f_700143c13c` then runs the 681-op pose computation and writes `+0x10` | I |
| `0x70002a29b4` | forwards subobject `+0x268` to `f_70013553f0` | I |
| `0x70002a2a20` | returns `f_700146e6b4`'s result only when the object's `+0x9c` kind is 6, else 0 | I |
| `0x70002a2a5c` | formats string at `+0xc29` via `f_7001443f10`, frees temporaries | I |
| `0x70002a2ba8` | empty function, 5 lines: prologue and return only (vtable `0x70021786e8` slot 0) | I |
| `0x70002a2bac` | deleting destructor: tail-calls operator delete (vtable `0x70021791b0` slot 1) | C |
| `0x70002a2bb0` | empty function, 5 lines: prologue and return only (vtable `0x70021792d0` slot 0) | I |
| `0x70002a2bb4` | deleting destructor: tail-calls operator delete (vtable `0x70021792d0` slot 1) | C |
| `0x70002a2bb8` | `std::vector` range check: throws through `f_700000e650` for the `vector` at `+0x4c0` (library code) | C |
| `0x70002a2bd0` | vector reallocation: allocates via `f_700055a820`, moves range | I |
| `0x70002a2d00` | 15968-byte animation clip evaluator calling `f_70002a7020` and the `f_70002a75d0`/`f_70002a7aa0` family | I |
| `0x70002a6b60` | inserts range elements, calls `f_70002a7aa0` to grow | I |
| `0x70002a7020` | moves records then calls `f_7000299c80`, comparing pointers | I |
| `0x70002a75d0` | recovery path: moves range then calls `f_7000299c80` | I |
| `0x70002a7aa0` | writes double 32.0 at `+0xe4` and `+0x74` | I |
| `0x70002a7e40` | initialises the `+0x3d4` defaults block with float constants (3.0f, 0.1495f); vtable `0x700215c000` s... | I |
| `0x70002a7fc8` | initialiser zeroes `+0x68` and writes `+0x10` and `+0x18` | I |
| `0x70002a8060` | vtable slot 3: gated on the `+0x60` index, rebuilds the working-ring target and tails `f_70001cf470` | I |
| `0x70002a8188` | allocates 1 then constructs via `f_70002a7fc8` | I |
| `0x70002a81d8` | vtable slot 5: resolves entry `+0x40` of the `+0x6a8` table and returns its byte flag at `+0x8` | I |
| `0x70002a8228` | passes `+0x40` index and table at `+0xa60` to `f_70001b1e34` | I |
| `0x70002a825c` | vtable slot 2: character setup reading the `+0x148` record's kind at `+0x8` and pointer at `+0x10` | I |
| `0x70002a8470` | builds the "`working ring`" target object (memset plus `f_7001443f10`) for the `RoleCover` machine | C |
| `0x70002a8920` | 13308-byte fielder state machine driving the "`Working ring`" poses with "`Hit reaction`" and "... | C |
| `0x70002abd1c` | event handler reading manager `+0x148`, calls `f_700146e390` | I |
| `0x70002abf24` | large handler calling `f_700146bae0` and `f_70002ac89c` | I |
| `0x70002ac7a8` | compares `+0xc` through table `+0x808` against 0xf | I |
| `0x70002ac808` | tests `+0xbc` in `0x27`..`0x28` and value 0xc | I |
| `0x70002ac870` | table lookup at `+0xc70` for index arg minus 7 | I |
| `0x70002ac89c` | tests `+0xbc` equals `0x11` and value `0x5e` | I |
| `0x70002ac8f0` | tests `+0xbc` in `0x27`..`0x28` and value 0xf | I |
| `0x70002ac948` | tests `+0xbc` equals 0 and value 0x5 | I |
| `0x70002ac99c` | tests `+0xbc` in `0x27`..`0x28` and value 0xc | I |
| `0x70002ac9f4` | reads manager `+0x148` then calls `f_70003490f4` | I |
| `0x70002acba8` | reads `+0x148` then calls `f_7000de94c0` and `f_70002ad01c` | I |
| `0x70002ad01c` | branches on `+0x40` equals 1 then calls `f_70013f16e0` | I |
| `0x70002ad2e8` | reads `+0x8` and `+0xc` then calls `f_70002ad324` | I |
| `0x70002ad324` | `RoleCover` dispatcher: chooses among the working-ring, hit-reaction and tag-setup routines | C |
| `0x70002ad9b0` | 4600-byte "`Working ring`" blend calling `f_700032cf44` and `f_70002bb430`; also quotes "`1_Off`" | C |
| `0x70002aeba8` | passes `+0x8` pointer and `+0x10` count to `f_70001cf428` | I |
| `0x70002aed50` | branches on `+0x10` equals 1 then `f_70002af6c0` with 9728.0 | I |
| `0x70002aeea4` | reads `+0xb0` subobject and stores vectors at `+0x18`/`+0x28` | I |
| `0x70002aef88` | plays the "`hold runner shuffle to tag setup`" sequence and writes the resulting transforms at +0... | C |
| `0x70002af6c0` | 18184-byte fielder routine covering the "`offset-to-cover 3B`" and "`catch-ready-to-stand`" moves | C |
| `0x70002b3dc8` | aims at the "`pitcher point`" for a `hit reaction`, then dispatches the object's vtable `+0x18` | C |
| `0x70002b4244` | hit-reaction player that stores the chosen clip at `+0x70`/`+0x6e` and the pose at `+0x28` | C |
| `0x70002b5018` | hit-reaction setup reading the `+0x148` record; calls `f_700143c0e0` and `f_7000183230` | C |
| `0x70002b5560` | the "`back away on TIY`" reaction: backs the fielder off through `f_7001469620`/`f_70014699e0` | C |
| `0x70002b65ac` | reads `+0x8` and calls `f_7001438430` then `f_70014258f0` | I |
| `0x70002b6704` | calls `f_70003488c8` and `f_700026b5e0` then `f_700144cd84` | I |
| `0x70002b6834` | duck animation selector: picks the "`duck anim`"/"`duck idle`" clip and assigns state 3 or 5 | C |
| `0x70002b6c6c` | plays the "`Un-duck`" clip and restores the stance through `f_70014344f0` | C |
| `0x70002b6ee4` | reads `+0x358` under `+0xb0` then calls `f_7000348c08` | I |
| `0x70002b6ffc` | one-time init guarded by `__cxa_guard_acquire` around `f_7001436c00` | C |
| `0x70002b7214` | sets 5.0 float then tail-dispatches through `+0x18` | I |
| `0x70002b741c` | compares value through `+0x808` table against 2 | I |
| `0x70002b7470` | reads `+0x148` then calls `f_70002b78b0` and `f_7000329ecc` | I |
| `0x70002b78b0` | validates tagged pointer: tag `+0x8` equals 1, payload `+0x10` | I |
| `0x70002b7a00` | validity check on optional pointer: tag `+0x8` equals 1 | I |
| `0x70002b7a68` | dispatches through arg vtable `+0x60` then calls `f_700146a4f4` | I |
| `0x70002b7fe0` | calls `f_7000de8030` and selects pointer by compare | I |
| `0x70002b80e0` | equality check on `+0xc` value reached via `+0x808` | I |
| `0x70002b8140` | second equality check on `+0xc` via `+0x808` table | I |
| `0x70002b81a0` | inequality check on `+0xc` via `+0x808` table | I |
| `0x70002b8200` | fourth `+0x808` table test on value at `+0xc` | I |
| `0x70002b8260` | 12640-byte catcher force/tag machine covering "`catcher-force-to-tag-setup`" and "... | C |
| `0x70002bb3c0` | dispatch through vtable `+0x60` then `f_7001469620` | I |
| `0x70002bb430` | branches on `+0x40` equals 1 then tails `f_700143a720` | I |
| `0x70002bb670` | reads the `+0x108` field of `x1` and tails `f_700143a720` with the pose blend | I |
| `0x70002bb9c8` | computes path via `f_7000329ecc` and calls `f_700146ef64` | I |
| `0x70002bbd30` | tests floats and calls `f_700146c13c` after `f_7001469620` | I |
| `0x70002bbfb4` | switches on arg `+0x10` minus 1 in 0..4, calls `f_70002ad01c` | I |
| `0x70002bc03c` | switches on `+0x10` index then calls `f_70002bb430` | I |
| `0x70002bc0a0` | switches on `+0x10` index then calls `f_700146cd20` | I |
| `0x70002bc1b0` | switches on `+0x10` index then calls `f_70002ad01c` | I |
| `0x70002bc220` | checks tag 1 then compares payload `+0x10` with 3 | I |
| `0x70002bc2bc` | reads manager `+0x148` and calls `f_70001b0970`/`f_70014258f0` | I |
| `0x70002bc490` | less-than test on `+0xc` value reached via `+0x9e8` | I |
| `0x70002bc4e0` | inequality test on `+0xc` value reached via `+0x9e8` | I |
| `0x70002bc530` | reads `+0xc` then calls `f_700141075c` and frees | I |
| `0x70002bc5e8` | vtable slot 6: message `0xab` handler that validates the sender and calls `f_70002ad324` | I |
| `0x70002bc668` | deleting destructor: tail-calls operator delete (vtable `0x70021793f0` slot 1) | C |
| `0x70002bc66c` | large handler calling `f_700146b2ac` and `f_700146d9c8` | I |
| `0x70002bcd60` | post-catch handling: plays "`post-catch-miss`" and then resumes the "`Working ring`" | C |
| `0x70002be070` | plays the "`Celebrate Great Catch`" animation and dispatches a virtual call afterwards | C |
| `0x70002be618` | shared helper: zeroes float 9, calls `f_7001434290` write-back | I |
| `0x70002be828` | turns the fielder to face the ball ("`Turn to face ball`") using `f_7001468f04` and `f_700146d5f4` | C |
| `0x70002bf128` | reads `+0x40` minus 9 and tails `f_700143a720` | I |
| `0x70002bf1f4` | "`Avoid outfielder`" step: offsets the fielder away from the `+0x1728` blocking outfielder | C |
| `0x70002bf408` | indexes the `+0xc0` table by `x1`'s `+0x104` field and tails `f_700143a720` with the entry | I |
| `0x70002bf494` | uses `+0x6a8` table with id 6, calls `f_700144b270` | I |
| `0x70002bf744` | vtable slot 3: binds the `+0xa60` object into `+0x10` and tails `f_7000208fa8` | I |
| `0x70002bf780` | setter: stores `x8` at `+0x10` and clears the byte at `+0x18` | I |
| `0x70002bf790` | vtable slot 2 predicate: checks the `+0x148` state kind (1 or 6) and calls `f_700146e390` | I |
| `0x70002bf838` | empty function, 5 lines: prologue and return only (vtable `0x7002179440` slot 4) | I |
| `0x70002bf83c` | tests manager `+0x148` with id `0x16` via `f_7001436500` | I |
| `0x70002bf884` | `RoleCutoff` entry: switches on the `+0x4` sub-state (1..3) and dispatches the cutoff state machine | C |
| `0x70002bfdc0` | transitions the cutoff fielder "`to idle`" through `f_70002c2e30` and `f_700018310c` | C |

</details>
<details>
<summary><code>0x70002c0000</code> to <code>0x70002fffff</code> · 413 functions</summary>

| Address | Role | Tag |
|---|---|---|
| `0x70002c0a8c` | hit-reaction pose built from sinf/cosf offsets and applied through `f_70014733b4` | C |
| `0x70002c1258` | "`Duck idle`" entry: plays the duck clip through `f_70016703f0` and stores its length | C |
| `0x70002c13a8` | plays the "`Un-duck`" clip to stand the fielder back up | C |
| `0x70002c14ec` | the "`Fake cutoff catch`" animation: builds the fake-catch pose via `f_700166f8f4` | C |
| `0x70002c1864` | the "`OLE catch`" miss animation; tests flag `0xc361` through `f_700143bf44` | C |
| `0x70002c19e0` | the "`Trailer shuffle to ball`" move toward a "`Working ring`" target | C |
| `0x70002c2330` | cutoff-role handler calling `f_7000175090` and `f_700017fa50` | I |
| `0x70002c28e8` | reads manager `+0x148` then calls `f_7000178c94` | I |
| `0x70002c2a7c` | calls `f_70000c9f88` then `f_7001657330` pose update | I |
| `0x70002c2c80` | three-pointer helper: reads `x3`'s `+0x40` and `x2`'s vtable `+0x60`, calls `f_70001b1e54` | I |
| `0x70002c2d60` | predicate over the `0xc361` and `0xc378` flags that returns 0; 31 elided ops | I |
| `0x70002c2e30` | full "`Working ring`" routine calling `f_700143c0e0` and `f_70002c2d60` for the running catch | C |
| `0x70002c3bd0` | starts a transition ("`start-trans test`"), building a large float constant at `sp+0x8` | C |
| `0x70002c3f48` | vtable slot 6: message `0xb5` handler that validates the sender then calls `f_70002bf884` | I |
| `0x70002c3fb0` | deleting destructor: tail-calls operator delete (vtable `0x7002179440` slot 1) | C |
| `0x70002c3fb4` | zeroes `+0x18` and allocates via operator new | I |
| `0x70002c4160` | vtable slot 3: dispatches the `+0x98` sub-object's vtable `+0xd8` and clears the `+0x60` pair | I |
| `0x70002c41e4` | vtable slot 5: sets bit 4 of the `+0x264` flags, clears `+0x1b` and calls `f_7001728028` | I |
| `0x70002c4280` | vtable slot 4: per-frame catcher update calling `f_70016703f0`, `f_7000d1cd78` and `f_70002c4894` | I |
| `0x70002c4894` | reads `+0x6a8` table and calls `f_70002c7288` | I |
| `0x70002c4c9c` | calls `f_70003488e0` then `f_700166ed40` position query | I |
| `0x70002c4dc4` | reads field `+0x40` and calls `f_70002c4fe8` | I |
| `0x70002c4fc0` | checks tag 6 then tail-forwards to `f_700146e274` | I |
| `0x70002c4fe8` | pose blend handler calling `f_7001657330` and `f_70002c7a60` | I |
| `0x70002c58e0` | checks tag 6 then tail-forwards to `f_700146e1f4` | I |
| `0x70002c5908` | tests byte at `+0x88` then calls `f_700018cee4` | I |
| `0x70002c5970` | walks `+0x8` to `+0x38` to `+0x18` then calls `f_700140ffc0` | I |
| `0x70002c5a80` | calls `f_700146ecd0` and `f_7000203b5c` for state update | I |
| `0x70002c5e98` | guards on `f_70000a7f40`/a8190 and stores result at `+0x60` | I |
| `0x70002c6070` | checks tag 1 under `+0x148` and returns payload `+0x10` | I |
| `0x70002c6130` | second tag-1 payload check under manager `+0x148` | I |
| `0x70002c61f0` | validates arg then tails `f_70002c6e38` after allocating | I |
| `0x70002c6354` | resets `+0x1b` and writes -1.0f at `+0x20`, then tails the catch machine `f_70002c6e38` | I |
| `0x70002c66e0` | tails `f_7001412e90` after lookup via `f_700181a6bc` | I |
| `0x70002c6a18` | pushes a non-looping pose event (`x3`=0, `x4`=1) into `f_700146ff90` after `f_70003488e0` | I |
| `0x70002c6bb4` | catch selection: branches on the `x1` flag byte at `+0x10` and tails `f_7001412e90` | I |
| `0x70002c6e38` | builds pose data and calls `f_700143be4c` | I |
| `0x70002c7288` | looks up via `f_700181a6bc` then calls `f_70018450e8` | I |
| `0x70002c7398` | reads the `+0x170` mode and runs the matching catch step through `f_70002c8470` | I |
| `0x70002c7800` | checks optional flag byte then calls `f_7001675870` | I |
| `0x70002c7a60` | tests bit (index`-0x1a`) of `0xcc48` then calls `f_7000d45934` | I |
| `0x70002c7d1c` | calls `f_70002c6bb4` then `f_70002c6e38` | I |
| `0x70002c7e04` | vtable slot 6: reads the `+0x6b8` record and drives the catch states in `f_70002c4fe8` | I |
| `0x70002c8470` | walks `+0x8` to `+0x38` and calls `f_700140ffc0` | I |
| `0x70002c8718` | clears three-field record and sets byte `+0x14` | I |
| `0x70002c876c` | destructor: installs the two vptrs from `+0x80` and releases the `+0x58` sub-object | I |
| `0x70002c87a4` | deleting destructor: releases the `+0x58` sub-object then tails operator delete | C |
| `0x70002c87f4` | secondary destructor (this`-0x10`): installs the two vptrs and releases the `+0x48` sub-object | I |
| `0x70002c882c` | deleting destructor for the this`-0x10` form: releases `+0x48` then tails operator delete | C |
| `0x70002c887c` | returns 0 (vtable `0x70021794e0` slot 2, 7 lines) | I |
| `0x70002c8884` | constant-return stub: `x0` = 0 with one unreachable trap site | I |
| `0x70002c8890` | initialises the `+0x4d8` defaults block (float constants, byte `+0x14` = 1); vtable `0x700215c000` slot 32 | I |
| `0x70002c89d0` | compares float and branches to `f_700140e744`/`f_700146c730` | I |
| `0x70002c8f10` | tag-1 validity check then payload `+0x10` test | I |
| `0x70002c8fc4` | vtable slot 3: calls `f_700140d778` and `f_700140e614` | I |
| `0x70002c9278` | vtable slot 5: when `f_70000a77f0` holds and the `+0x40` id is 8 or less, returns the `0x6c10` constant | I |
| `0x70002c92e4` | calls `f_700140d778` and `f_7001408778` for pose evaluation | I |
| `0x70002c9670` | vtable slot 4 per-frame state machine over `f_70003488e0` family | I |
| `0x70002cb940` | checks tag 1 then tag 6, tails `f_700146d640` | I |
| `0x70002cb9d0` | tests `+0xc` value reached via `+0x808` against 0 | I |
| `0x70002cba60` | `+0x808` test producing 0 or 1 float | I |
| `0x70002cbad0` | vtable slot 8: avoid-player update calling `f_7000205444` and `f_70002c89d0` | I |
| `0x70002cc190` | reads manager `+0x148`, calls `f_7001385acc` then frees | I |
| `0x70002cc2b8` | vtable slot 6: handler for message ids `0x43`/`0xf9`/`0xe2` ending in a tail to `f_7000184260` | I |
| `0x70002cc550` | deleting destructor: tail-calls operator delete (vtable `0x7002179518` slot 1) | C |
| `0x70002cc554` | sets vptr from `+0x98` and allocates via operator new | I |
| `0x70002cc630` | destructor thunk: installs the `+0x560` vtable and releases the `+0x30` sub-object | I |
| `0x70002cc658` | deleting destructor: calls `f_70002cc630` then frees self | I |
| `0x70002cc67c` | vtable slot 3: for ids `0x26`..`0x28` sets flag bit `0x2000` in `+0x104` | I |
| `0x70002cc6f0` | empty function, 5 lines: prologue and return only (vtable `0x7002179570` slot 4) | I |
| `0x70002cc6f4` | vtable slot 6: message ids `0xba`/`0xbb`/`0xde` dispatched into `f_70002cc904` or `f_70002ccd7c` | I |
| `0x70002cc904` | batting-stance router calling the "POST APPEAL NO SWING IDLE" and "AVOID PLAYER START" state entries | C |
| `0x70002ccd7c` | second stance router: calls `f_70002d3bb0`, `f_70002d6b30` and `f_70002d58c0` for the watch-play states | C |
| `0x70002cd074` | thunk: clears `x1` and tails the "Crouch Trans" routine `f_70002cd07c` | C |
| `0x70002cd07c` | the "`Crouch Trans`" routine: checks the `+0x10` state and calls `f_700022c478`/`f_700143b550` | C |
| `0x70002cd4a0` | dispatches arg vtable `+0x60` and compares result with 0xc | I |
| `0x70002cd558` | vtable slot 9: queries the `+0x6a8+0x1918` object via `f_700022c478` and `f_700146e390` | I |
| `0x70002cd70c` | vtable slot 8 predicate: returns 1 when the `+0x6a8+0x1918` query result differs from 0xc | I |
| `0x70002cd76c` | calls `f_7000d1edac` and `f_70003488e0` for state query | I |
| `0x70002cdaa4` | large update calling `f_700022c464` and `f_7000d1edac` | I |
| `0x70002cde88` | appeal animation set: "`APPEAL SWING`"/"`APPEAL NO SWING`" plus their post-appeal idle poses | C |
| `0x70002ce1e0` | avoid-player start sequence with "`AVOID PLAYER START`" and the "`INF FLY OUT`"/"`STANDING IDLE`"... | C |
| `0x70002ce7b0` | fair/foul call sequences: "`PRE FAIR IDLE`" to "`FAIR CALL`" to "`POST FAIR IDLE`", and the foul... | C |
| `0x70002cf420` | home-run sequence: "`PRE HOMERUN IDLE`" to "`HOMERUN STAND`"/"`HOMERUN TURN`" to "`HOMERUN IDLE`" | C |
| `0x70002cfa40` | pickoff sequence: "`PICKOFF DUCK`", "`PICKOFF TURN`", "`PICKOFF PRE_TURN_IDLE`" and the crouch/kn... | C |
| `0x70002d0400` | batting-stance "`Working Ring`" variant that keys the resulting pose on the `x2` argument | C |
| `0x70002d0a40` | umpire call machine: "`SAFE TURN`" to "`SAFE CALL`" to "`POST SAFE IDLE`", and the out equivalents | C |
| `0x70002d23ac` | crouch-to-stand transition handler calling `f_700032a9e4` | I |
| `0x70002d2af0` | switches on `+0x10` in 1..2 then calls `f_700015a95c` | I |
| `0x70002d2c68` | flag test at `+0x10` then `+0xc` value via `+0x808` | I |
| `0x70002d2cc0` | computes a facing angle with atan2f and pushes the result through `f_700146ff90` | I |
| `0x70002d30a8` | "`PITCH COMPLETED STAND`" then "`PITCH COMPLETED IDLE`" transition for the batter | C |
| `0x70002d3370` | batter stance "`Working Ring`" routine that also drives "`BREAKDOWN`" and "`WATCH PLAY IDLE`" | C |
| `0x70002d3bb0` | 7440-byte reposition cycle: "`REPOSITION`" to "`REPOSITION TURN`"/"`AVOID BALL`" to "... | C |
| `0x70002d58c0` | return-to-position cycle: "`WATCH PLAY STAND`" to "`RETURN TO POS TURN`" to "`RETURN TO POS IDLE`" | C |
| `0x70002d68d8` | writes double 32.0 at `+0xe4` and `+0x74` after `f_7000329c38` | I |
| `0x70002d6b30` | 6172-byte watch-play cycle through "`WATCH PLAY TURN`", "`WATCH PLAY DUCK`" and the knees/hips-to... | C |
| `0x70002d834c` | the "`Crouch Trans`" transition for the batter, dispatched through the `+0x688` sub-object | C |
| `0x70002d8544` | deleting destructor: tail-calls operator delete (vtable `0x70021795d0` slot 1) | C |
| `0x70002d8548` | umpire call sequence: "`SAFE CALL`"/"`OUT CALL`" then "`POST CALL IDLE`"; sets flag `0x2000` at `+0x28` | C |
| `0x70002d89a0` | initialises the `+0x5b0` defaults block of the global object (vtable `0x700215c000` slot 33) | I |
| `0x70002d8b28` | constructor sets vptr and zeroes `+0x10`, `+0x18`, `+0x20` | I |
| `0x70002d8b48` | empty function, 5 lines: prologue and return only (vtable `0x70021795f8` slot 0) | I |
| `0x70002d8b4c` | deleting destructor: calls `f_70002d8b48` then frees self | I |
| `0x70002d8b70` | vtable slot 3: sets flag bit `0x2000` in `+0x104` of the batter object | I |
| `0x70002d8b94` | vtable slot 4: tests the `+0xaa0` byte then tails `f_70002d8bac` | I |
| `0x70002d8bac` | batter update: reads the `+0x230` record and tails `f_700137f558` | I |
| `0x70002d8f90` | batter stance dispatcher on the `x1` event id (`0xde`, `0xbc`, ...) that plays the matching clip | C |
| `0x70002d96ec` | calls `f_70000c4a90` and `f_700146ff90` for pose blend | I |
| `0x70002d9960` | checks arg tag `0x1c` then calls `f_700144b270` | I |
| `0x70002d9b6c` | "`APPEAL STAND`" then "`APPEAL IDLE`" pose for the batter's appeal | C |
| `0x70002d9cc4` | "`BALL STAND`" / "`BALL IDLE`" pose with code 4 or 2 chosen from bit 0 of `x2` | C |
| `0x70002d9e0c` | "`HAND BALL`" and "`HAND BALL IDLE`" poses using the `+0x148` record | C |
| `0x70002da030` | selects 0xc or `0x19` by compare, calls `f_70002d9cc4` | I |
| `0x70002da204` | "`BALK STAND`" / "`BALK IDLE`" pose, gated on the `f_70002803f0` and `f_700027c760` checks | C |
| `0x70002da3b0` | "`CHECK SWING POINT`" and "`CHECK SWING IDLE`" poses driven by `f_700032c8c4` | C |
| `0x70002da578` | "`DROP 3RD STRIKE STAND`" then "`DROP 3RD STRIKE IDLE`" poses | C |
| `0x70002da6e4` | "`HIT REACT`" then "`HIT REACT IDLE`" batter reaction, choosing code `0x19` or 0xc | C |
| `0x70002dadb8` | reads `+0x8` and calls `f_7000205444`/`f_700016c9b8` | I |
| `0x70002dafd4` | "`HBP POINT`" and "`HBP IDLE`" reaction to being hit by a pitch | C |
| `0x70002db110` | "`BALL HIT UMP`" and "`BALL HIT UMP IDLE`" umpire reactions | C |
| `0x70002db2ec` | "`WALK STAND`"/"`WALK IDLE`" and "`IBB POINT`"/"`IBB IDLE`" batter poses | C |
| `0x70002db498` | "`FAIR CALL`" and "`FAIR CALL IDLE`" umpire call, code `0x21` or `0x22` from `x2` | C |
| `0x70002db5dc` | "`FOUL CALL`" and "`FOUL CALL IDLE`" umpire call | C |
| `0x70002db718` | "`SAFE CALL`"/"`OUT CALL`" umpire call with the close variants and "`MAKE CALL IDLE`"; uses atan2f | C |
| `0x70002dbb50` | "`MOVE TO CALL`" walk-in then "`MOVE TO CALL IDLE`", facing "`FACE HOME`" | C |
| `0x70002dc13c` | "`PASSED BALL`" / "`PASSED BALL STRIKE`" then "`PASSED BALL IDLE`" for the batter | C |
| `0x70002dc49c` | "`PICKOFF STAND`"/"`PICKOFF AVOID`"/"`PICKOFF IDLE`" batter reaction to a pickoff attempt | C |
| `0x70002dc6c8` | "`PITCH CLOCK VIOLATION REACTION`" then "`PITCH CLOCK VIOLATION IDLE`" | C |
| `0x70002dc830` | "`Crouch Trans`" entry that resolves the `+0x688` sub-object and ends in "`SET IDLE`" | C |
| `0x70002dca50` | "`RETURN TO POS FACE HOME`" to "`RETURN TO POS`" to "`RETURN TO POS EOI`"/"`RETURN TO POS IDLE`"... | C |
| `0x70002dcde8` | "`STEPOFF`" then "`STEPOFF IDLE`" for the batter after a step-off | C |
| `0x70002dcfc0` | builds the `STRIKE IDLE` strike stance: sets vector constants and calls `f_70018c1360` with 0xb and... | C |
| `0x70002dd108` | strikeout reaction: walks `x0+0x8` to `+0x148` to `+0xb0` and selects the `STRIKEOUT 3RD OUT` variant | C |
| `0x70002dd340` | guards object`+0x148+0x98`, then calls `f_700144b3c0` | I |
| `0x70002dd390` | watch-play stance state machine: chooses `WATCH PLAY STAND`/TURN/IDLE and drives the fielder ring... | C |
| `0x70002dd904` | early-outs on equal float args, reads `LD32[x2+0x18]` | I |
| `0x70002dd92c` | initialises the working-ring buffer (memset) and registers the `AVOID TRANS` transition to f_7000... | C |
| `0x70002ddc0c` | vtable slot 7: refreshes the working-ring pose state at `+0x268` of the player object via `f_7000348`... | I |
| `0x70002ddd00` | batter walkup/pre-set stance dispatch (`WARMUP`, `CLEAN PLATE`, `PRE_SET`, `WALKUP`); ends by set... | C |
| `0x70002de310` | vtable slot 8 predicate: compares the timer at `+0x8` of the `+0x148` object with 6 and with the `+0xa`... | I |
| `0x70002de3b4` | vtable slot 9: loops over the `0x3058`-entry table at `+0x6a8` testing one bit per entry and stops at... | I |
| `0x70002de514` | loads `+0x148` sub-object and calls `f_700176629c` | I |
| `0x70002de58c` | builds state: sets `+0x104`=1 and `+0x10c`=0 | I |
| `0x70002de64c` | state routine calling `f_70003488e0`, `f_70016703f0`, `f_7001657330` | I |
| `0x70002de988` | computes atan2f facing angle and calls `f_70013f1200` | C |
| `0x70002dea8c` | setter: clears the pointer field at `+0x10` (7 lines) | I |
| `0x70002dea94` | empty function, 5 lines: prologue and return only (vtable slot 5 stub) | I |
| `0x70002dea98` | out-of-play working-ring handler: switches on the event code at `x1+0x8` (compare 0xc) and rebuilds... | C |
| `0x70002dee8c` | dispatch hub of the out-of-play ring: reads the player kind at `+0x40` and forwards to `f_70002e2348`... | I |
| `0x70002df244` | checks flag at `+0x40`, calls `f_70002e0bb8`, tails `f_70002dee8c` | I |
| `0x70002df308` | large out-of-play `working ring` evaluator (1005 lines): blends the ring poses through `f_700165c6`... | C |
| `0x70002e0218` | branches on state `+0x40` (2 or 4), calls `f_7001668dc0` | I |
| `0x70002e0444` | plays the `foul reaction` ring on the fielder at `+0x148`, keyed by the `+0x258` animation id | C |
| `0x70002e0670` | locomotion update calling `f_700018f39c`, `f_700018c160`, `f_70014258f0` | I |
| `0x70002e080c` | calls `f_70000c9f88`, `f_7001657330`, `f_700165b6d8` in sequence | I |
| `0x70002e0a00` | reads `+0x40` via global `+0x6a8`, calls `f_70001b1e94` | I |
| `0x70002e0a8c` | plays the `Hit reaction` ring when both ring ids are non-null; guards `x1`/`x2` then reads the kind a... | C |
| `0x70002e0bb8` | calls `f_70003488c8` then `f_700165c708` and `f_70001b1f50` | I |
| `0x70002e0e90` | reads `+0x148`, calls `f_700135027c` and `f_700167557c` | I |
| `0x70002e0fbc` | 1204-byte routine calling `f_70003488c8` and `f_7000de8094` | I |
| `0x70002e1470` | calls `f_70002e2348` and `f_70002e7b18`, tests `f_70001b0bb4` | I |
| `0x70002e163c` | vtable slot 6 event filter: matches event id `0x201` and then re-enters the out-of-play ring f_7000... | I |
| `0x70002e1698` | empty function, 5 lines: prologue and return only (vtable slot 4 stub) | I |
| `0x70002e169c` | destructor tail: frees the object through operator delete `f_70005b19d0` | I |
| `0x70002e16a0` | sets byte `+0xa4` of the object fetched through the `+0xda0` handle to `x2` | I |
| `0x70002e16e8` | switches on the message id at `+0x18` (`0xc354` / `0xc353`) and forwards to the `StartWindup` handler f_7... | I |
| `0x70002e1888` | `StartWindup` handler: prints "`StartWindup - %s (#%d)`" and drives the pitcher's windup ring (408... | C |
| `0x70002e1f90` | calls `f_7000248a78`, `f_700024c560` and `f_7000349a78` | I |
| `0x70002e2320` | multiplies, square-roots, tails `f_7001c203f0` on negative | I |
| `0x70002e2330` | sqrt wrapper: computes `FOP_SQRT` and returns 1.0 for negative input, otherwise tail-calls sqrtf | C |
| `0x70002e2348` | calls `f_7000d1cd78` then tails `f_7000206094` | I |
| `0x70002e235c` | builds the pitcher prepitch state graph: `Pitcher Loop` / `Pitcher Signs` / `Pitcher Prepitch` /... | C |
| `0x70002e2de4` | calls `f_7001443f10`(0), `f_7001450dc8` and `f_700055a810` | I |
| `0x70002e2fb4` | memsets `0x1254` bytes and clears `+0xa0` of a state block | C |
| `0x70002e4288` | pitcher object destructor body: restores the vtable at `+0x0` and releases the `+0x1f0` sub-object th... | I |
| `0x70002e436c` | destructor: calls `f_70002e4288` then frees the object | C |
| `0x70002e4390` | clears `+0x188` then calls `f_70002f3534` and `f_70002e2fb4` | I |
| `0x70002e455c` | vtable slot 2 predicate: tests `f_70000a77f0`, filters through `f_70016703f0` + `f_7001664f40`, then ta... | I |
| `0x70002e45c4` | calls `f_70002e4650` twice and adds the two results | I |
| `0x70002e4650` | indexes table by `x1` up to 4, calls `f_700181a6bc` | I |
| `0x70002e47d0` | empty function, 5 lines: prologue and return only (called from `0x7000e2ca0c`) | I |
| `0x70002e47d4` | Post pitch idle entry: clears `+0x13c` and selects among the `Pitch` / `To Catch` / `Catch` /... | C |
| `0x70002e4f54` | calls `f_70013f16e0` and `f_7001442e18` with `+0x8`, `+0xe70` | I |
| `0x70002e5184` | vtable slot 5: compares the `+0xa0` field of the `+0x148` object with the cached `+0x1f0` pointer and c... | I |
| `0x70002e51d4` | pickoff AI: rolls the pickoff and back-pick chances and logs them under the {`PITCHING`-... | C |
| `0x70002e5c90` | compares `+0x148` type with 5, calls `f_700028c618` | I |
| `0x70002e5d90` | returns true when `x0`==1 and byte `+0x10` of `x1` set | I |
| `0x70002e5dec` | tests `+0x1d0` field, calls `f_7000243db8` and `f_70000a7d10` | I |
| `0x70002e5fa0` | selects `0x130`-stride record at `+0x6f0` by `LD32[x8]` | I |
| `0x70002e5fc4` | pitcher pose blend dispatch (505 lines, 472 elided) built around the `f_70013f1050` / `f_70013f1090`... | I |
| `0x70002e6734` | calls `f_7000d2068c` on pointer chain `+0xd0` | I |
| `0x70002e6984` | loads `+0x128`, calls `f_7000d1fbac` and `f_70017651d0` | I |
| `0x70002e6b74` | returns low byte of `f_70001b080c` on object`+0x8` | I |
| `0x70002e6b90` | calls `f_700135027c` and `f_7001440dd0` on vtable object | I |
| `0x70002e6d50` | calls `f_7001444da4` with object at `+0x1c0` | I |
| `0x70002e6e18` | guards `+0x148`, calls `f_7001441368` then `f_70002e6b90` | I |
| `0x70002e6f50` | calls `f_700143bf3c` on `+0x148` with event `0xc351` | I |
| `0x70002e6fd8` | sends events `0xc351` and `0xc35f` via `f_700143bf3c` | I |
| `0x70002e703c` | virtual call slot `+0x98` with `+0x1c0` and `+0x148` | I |
| `0x70002e7080` | reads `+0x6d0`, clamps a value to 4, calls `f_700024c084` | I |
| `0x70002e7268` | windup setup calling `f_700144343c`, then tails `f_70002e76e0` | I |
| `0x70002e7580` | vtable slot 7: hands the `+0x728` sub-object and the `+0x148` player to `f_70002e76e0` by tail call | I |
| `0x70002e76e0` | reads `+0x148`, calls `f_700166180c`, `f_70016617c0`, `f_7001661d9c` | I |
| `0x70002e77ec` | To `Catch` / `Catch` / `Walk back` state: reads the `+0x148` player and dispatches the catcher ring... | C |
| `0x70002e7b18` | calls `f_700135359c`, `f_7001356190`, then `f_7001357860` | I |
| `0x70002e8084` | tests `f_70001b0bb4` then compares `LD32[x8+0x8]`, returns bool | I |
| `0x70002e8160` | forwards object`+0x8` to `f_70001b0bb4` | I |
| `0x70002e8170` | returns early when the float at `+0x1c0` is not positive, else blends the ring through `f_7001445f00`... | I |
| `0x70002e8304` | resets `+0x18c` of `+0x148` object, tails `f_70002e8874` | I |
| `0x70002e8390` | vtable slot 4: accumulates the pitch timer `+0x13c` into `+0x184`, zeroes `+0x13c`, clears `+0x18c` and t... | I |
| `0x70002e8518` | forwards event `0xc354` on `+0x148` to `f_700143bf44` | I |
| `0x70002e8528` | formats the pitcher debug text (topspeed, energy/confidence, pitch type and speed) with sprintf | C |
| `0x70002e8874` | calls `f_70002803f0`, `f_700028c3e8`, checks `f_70001b0bb4` | I |
| `0x70002e8a00` | calls `f_7000248e5c` with `+0x3c0` and object `+0x150` | I |
| `0x70002e8a40` | pickoff routine calling `f_70002e51d4` and `f_7000329d3c` | I |
| `0x70002e8e60` | reads `+0x6b8`, makes virtual call through slot `+0x50` | I |
| `0x70002e9020` | calls `f_70005e8834` with size `0x214` then `f_70005e6b40` | I |
| `0x70002e906c` | true when `+0xc0`==`0x45`, `+0x10` clear, field==1 | I |
| `0x70002e90c0` | returns `+0xe0` of a `0x130`-stride record at `+0x6f0` | I |
| `0x70002e90e4` | copies vector fields of `x1` into object`+0x150` | I |
| `0x70002e91d8` | compares `+0x5b0` with `0x18` and prints via puts | C |
| `0x70002e93c8` | virtual call on `+0x1c0` with event `0xc351` | I |
| `0x70002e9430` | reads `+0x660` and calls `f_70000c1230` with 3 | I |
| `0x70002e94b0` | calls `f_70000bd358` then a virtual method on `+0x128` | I |
| `0x70002e9668` | swing-meter routine calling `f_700024c084` and `f_7000248ea8` | I |
| `0x70002e99f4` | picks `+0x30` or `+0xc` of `+0x31c0` record by `+0x2c`==2 | I |
| `0x70002e9a20` | memcpy of `0x170` bytes then calls `f_70016703f0` | C |
| `0x70002e9dc4` | prints the at-bat debug block: the count/outs line plus the pitcher H-K-BB line, through puts | C |
| `0x70002ea120` | calls `f_7000248e8c` and `f_7001688998` on object `+0x150` | I |
| `0x70002ea378` | getter: returns the byte at `+0x330` of the object pointed to by `+0x1e0` | I |
| `0x70002ea384` | tests bit 4 of byte `+0x104` via `f_70003488e0` | I |
| `0x70002ea3a8` | returns bit 4 of `LD32[x0+0x104]` | I |
| `0x70002ea3c8` | checks `+0x1d8` pointer, bytes `+0x28` and `+0x410` | I |
| `0x70002ea3f0` | calls `f_70002803f0` then tails `f_7001661d9c` | I |
| `0x70002ea598` | compares the `+0x6f0` field against 0.0 and tail-calls `f_7001661d9c` with the resulting flag | I |
| `0x70002ea660` | validates `+0x9c`==2 and `+0x10` bit, returns bool | I |
| `0x70002ea724` | shared fielder reaction dispatch used from the pitcher-point and hit-reaction callers (213 lines,... | I |
| `0x70002eaa2c` | getter: returns the `+0x110` sub-object of the object held at `+0x168` (15 callers) | I |
| `0x70002eaa38` | getter: returns the `+0x290` sub-object of the object held at `+0x168` | I |
| `0x70002eaa44` | getter: returns the `+0x410` sub-object of the object held at `+0x168` | I |
| `0x70002eaa50` | vtable slot 9: tail-calls `f_700143bf44` with event id `0xc352` on the `+0x148` player | I |
| `0x70002eaa60` | vtable slot 10: asks `f_700143bf3c` for state (`0xc353`, `0x320`) and retries with `0x32c` when it is set | I |
| `0x70002eaab0` | vtable slot 11: tail-calls `f_700143bf3c` with the pair (`0xc353`, `0x32c`) | I |
| `0x70002eaac4` | vtable slot 12: queries the `+0x728` sub-object and `f_7001664f40`, returns bit 0 of the combined answer | I |
| `0x70002eab88` | sends event `0xc351` with `x2`=4 via `f_700143bf3c` | I |
| `0x70002eac58` | calls `f_700181a6bc` on `+0x998` and tests `+0x30` | I |
| `0x70002eaca0` | tests `f_70000a7fa0`, calls `f_70018881c0` and `f_7000d1fbac` | I |
| `0x70002eadf8` | reads `+0x688`, calls `f_700028f760` and `f_7000d20788` | I |
| `0x70002eb00c` | when `+0x170`==0xc, tails `f_700143bf44` with `0xc351` | I |
| `0x70002eb030` | gates on `+0x170`==0xc, calls `f_700143db54` and `f_700143dbb0` | I |
| `0x70002eb0b4` | getter: byte flag at `+0x17a` | I |
| `0x70002eb0bc` | calls `f_700029b5c8`, `f_70016703f0`, tails `f_700143bf44` | I |
| `0x70002eb590` | queries (`0xc351`, 5) with `f_700143bf3c` and, if unset, tail-calls `f_700143bf44` with `0xc352` | I |
| `0x70002eb608` | calls `f_700024ccac` on `+0x160` and subtracts a float | I |
| `0x70002eb638` | getter: the `+0x50` sub-object of the object at `+0x150` | I |
| `0x70002eb644` | compares `+0x300` with 1 and calls `f_70002eb780` | I |
| `0x70002eb780` | virtual call slot `+0x60`, then `f_700024ccac` and `f_7001664f40` | I |
| `0x70002eb89c` | reads `+0x148` then dispatches through `LD64[+0xb0+0x38]` | I |
| `0x70002eba0c` | reads `+0x710`, calls `f_7001688538` and `f_700029b5c8` | I |
| `0x70002ebb40` | tests `f_70001b0bb4` and returns pointer `+0x38` | I |
| `0x70002ebbb0` | reads `+0x128`, calls `f_7000d20260` and `f_70005e8834` | I |
| `0x70002ebca4` | reads the windup-multiplier config through `+0x6d0` and falls back to the warning helper `f_70002f0e70` | I |
| `0x70002ebde0` | virtual call slot `+0x50`, returns zero float if false | I |
| `0x70002ebe18` | virtual call slot `+0x50` then returns 0.0 when false | I |
| `0x70002ebe50` | increments counter at `+0x1b0` | I |
| `0x70002ebe60` | forwards `x1`,`x2` to `f_70002ebec0` after `f_70001b0bec` | I |
| `0x70002ebec0` | reads byte `+0xa2`, calls `f_70018443fc` and `f_70002ebfd8` | I |
| `0x70002ebfd8` | calls `f_7001868fc0` and `f_7001844250` on the same object | I |
| `0x70002ec2d8` | calls `f_700043f324` and `f_7001843da0`, tests bytes against `0xff` | I |
| `0x70002ec694` | calls `f_7001688538` then `f_70000bb41c` and clears a counter | I |
| `0x70002ec6f4` | returns `LD32[+0xc0]` of `+0x6f0` record, stride `0x130` | I |
| `0x70002ec718` | returns `LD32[+0xd8]` of `+0x6f0` record, stride `0x130` | I |
| `0x70002ec73c` | tails `f_70002450b0` after `f_700181a6bc` on `+0x998` | I |
| `0x70002ec780` | AI batter pitch accounting: logs the GPC pitch tally and tail-calls `f_70002450b0` | C |
| `0x70002ecf14` | reads `+0x6b8`, calls `f_7000d45984` and `f_7000d74c0` | I |
| `0x70002ed094` | resets the post-pitch bookkeeping: clears byte `+0x190`, walks `+0x148`/`+0xb0`, then calls `f_70002ed1f`... | I |
| `0x70002ed1f8` | indexes `+0xa60`/`+0x31c0` table, tails `f_70002458c4` | I |
| `0x70002ed34c` | vtable-dispatches the `+0x688` object with id 1, then tail-calls `f_70002458c4` with the flag at `+0x177` | I |
| `0x70002ed430` | calls `f_7001687d50` and `f_7001688538` with float constants | I |
| `0x70002ed76c` | divides `LD32[x0+0x18]` by `x8`, compares with zero | I |
| `0x70002ed788` | derefs `+0x18` then `+0x10`, calls `f_700183f6e4` | I |
| `0x70002ed844` | forwards object`+0x8` through `f_70001b0bec` to `f_70000aab00` | I |
| `0x70002ed85c` | sets byte `+0x595` of object `+0x1d0` to 1 | I |
| `0x70002ed86c` | tests byte `+0x152` of object at `+0x150` | I |
| `0x70002ed918` | tests `+0x998` record's `+0x30` against 0 and 3 | I |
| `0x70002ed96c` | getter: byte `+0xa4` of the object looked up at `+0x998`, with a fallback lookup through `f_70018450e8` | I |
| `0x70002ed9a4` | setter: stores `x2` into byte `+0xa3` of the object looked up at `+0xda0` | I |
| `0x70002ed9ec` | getter: byte `+0xa3` of the object looked up at `+0x998`, falling back to `f_70018450e8` | I |
| `0x70002eda24` | returns 1 when the top three bits (mask `0xe0`) of byte `+0x72` are set | I |
| `0x70002eda6c` | returns 1 when byte `+0xa2` is zero (inverted flag test) | I |
| `0x70002edab4` | returns 1 when entry `0x1b` of the container at `+0x30` is greater than zero | I |
| `0x70002edb04` | setter/getter on the container at `+0x30`: forwards `x2` through `f_700183eafc` and returns the result... | I |
| `0x70002edb5c` | vtable slot 8: tail-calls `f_7001868fd4` with (`x2`, 0) on the object looked up at `+0xda0` | I |
| `0x70002edb8c` | getter: 32-bit field at `+0x9e4` | I |
| `0x70002edb9c` | getter: 32-bit field at `+0x9e0` | I |
| `0x70002edbac` | getter: returns the `+0x50` sub-object of the object looked up at `+0x998` | I |
| `0x70002edbe4` | getter: returns the `+0x60` sub-object of the object looked up at `+0x998` | I |
| `0x70002edc1c` | getter: byte flag at `+0x179` (pitcher ring vtable slot 8) | I |
| `0x70002edc24` | destructor tail: frees the ring object through operator delete `f_70005b19d0` | I |
| `0x70002edc28` | vtable slot 4 entry: reads the request's `+0xb0` field and the `+0x128` sub-object, then builds the p... | I |
| `0x70002edddc` | vtable slot 15: tests the ring with `f_7001444da4`(id 0), then runs a virtual `+0x60` call and blends... | I |
| `0x70002edefc` | vtable slot 17: reads the event at `+0x18`, branches when it is 3 and blends the ring entry via f_7... | I |
| `0x70002ee578` | prepitch setup: calls `f_7001443f10` and clears `+0xc0` | I |
| `0x70002ee710` | empty function, 5 lines: prologue and return only (loco ring vtable slot 0) | I |
| `0x70002ee714` | destructor tail: frees the loco ring object via operator delete | I |
| `0x70002ee718` | constant getter: returns 0xb, the ring kind | I |
| `0x70002ee720` | destructor tail: frees this walk-ring object via operator delete | I |
| `0x70002ee724` | destructor tail: frees the walk-ring object of vtable `0x7002179af0` | I |
| `0x70002ee728` | vtable slot 4: seeds the blend constants `0x3f4c0000` and `0x3f190000`, starts the loco ring and tail... | I |
| `0x70002ee964` | vtable slot 17: reads the `+0x58c` blend weight and runs the locomotion step through `f_700144a2d0` a... | I |
| `0x70002eeb84` | vtable slot 28: sizes a value from the `+0x580` object's `+0x40` entry and masks it out of the `+0x114`... | I |
| `0x70002eec50` | vtable slot 31: heavy ring evaluation with five register arguments that ends in `f_70013f1200` (106... | I |
| `0x70002eee38` | vtable slot 32: indexes the `+0xc0` array by `+0x108`, compares it with the `+0x580` object's `+0x40` slo... | I |
| `0x70002ef014` | vtable slot 33: evaluates the `+0x580` object twice through `f_70001b0bb4` and updates the locomotion... | I |
| `0x70002ef5ac` | destructor tail: frees this catcher-ring object via operator delete | I |
| `0x70002ef5b0` | vtable slot 4: clears `+0x400` and `+0x3f8`, then starts the ring entry with `f_700144ade0` | I |
| `0x70002ef944` | vtable slot 17: catcher-ring blend/step update (357 lines) keyed on the sign bit of a table field... | I |
| `0x70002efe34` | getter: returns max(`+0x114`, 0) using the sign mask | I |
| `0x70002efe40` | vtable slot 32 pose step: sets `+0x410` = 1 and `+0x412` = 0 and indexes the `+0xc0` array by `+0x108` | C |
| `0x70002f044c` | setter: forces the `+0x108` index to 1 | I |
| `0x70002f0464` | destructor tail: frees the step-off ring object via operator delete | I |
| `0x70002f0468` | vtable slot 4: enters the `Stepoff` / `Stepoff Ready` ring, registering it with `f_7001443f10` and... | C |
| `0x70002f08b8` | vtable slot 5: decides whether the step-off timer at `+0x100`/`+0x108` has elapsed, then tail-calls f... | I |
| `0x70002f0958` | vtable slot 17: step-off blend update gated by bit 1 of byte `+0x28`, calling `f_700144a2d0` and f_70... | I |
| `0x70002f0b6c` | writes double 32.0 at `+0x74` and `+0xe4` | I |
| `0x70002f0c78` | destructor tail: frees the object via operator delete `f_70005b19d0` | I |
| `0x70002f0c7c` | vtable slot 2 message handler: decodes the 16-bit kind from `x1` (`0x30000` family) and clears bit 0x... | I |
| `0x70002f0e70` | logs the `WindupTimeMult` warning and zeroes both out parameters | C |
| `0x70002f0f80` | one entry of the 1025-slot UI data table: writes the default id and float constants at `+0x69c+0x1`... | I |
| `0x70002f1108` | zeroes `0x10c` bytes with memset and clears `+0x120` | C |
| `0x70002f13fc` | largest routine calling `f_70000bba90`, `f_70000bbad0`, `f_7001687d50` | I |
| `0x70002f3534` | builds object: copies `LD32[x1]` to `+0x590` | I |
| `0x70002f3a40` | vtable slot 2: maps event ids in the 0xa range (mask `0xffef`) onto the `+0x258` animation of the `x4`... | I |
| `0x70002f3ae8` | sets the 16-byte pointer pair at `x0` to (`x8+0xe90+0x10`, `x1`) | I |
| `0x70002f3afc` | empty function, 5 lines: prologue and return only (post-play ring slot 0) | I |
| `0x70002f3b00` | destructor calling `f_70002f3afc` then freeing | C |
| `0x70002f3b24` | post-play slot 3: resolves the actor at `+0x148` and, when present, plays the post-play animation v... | I |
| `0x70002f3cf4` | calls `f_70001b1e84` and `f_700146d4d4` on player object | I |
| `0x70002f3f00` | vtable slot 5: tests the `+0x178` count and re-enters the post-play ring builder `f_70002f3f50` with... | I |
| `0x70002f3f50` | builds the `RolePostPlay working ring`: memsets the ring, wires the branch-out and pitcher-emo tr... | C |
| `0x70002f4584` | post-play catcher emotion ring: chooses between `catcher emo`, `catcher knees emo` and... | C |
| `0x70002f4868` | pitcher emotion transition: blends the pitcher emo ring, using the transition variant when the co... | C |
| `0x70002f4af4` | post-play `crouch-to-stand` transition for the catcher, event id `0xc377` | C |
| `0x70002f4eac` | post-play routine calling `f_7001445f00` and `f_7000d42e6c` | I |
| `0x70002f54b4` | post-play hit-reaction branch: looks the ring up through `f_7000190498` and plays the... | C |
| `0x70002f55c0` | strikeout reaction: tests bit `0x10` of the `+0x104` flags on the `+0x148` player before playing the re... | C |
| `0x70002f56c0` | post-play positional ring chooser: picks `Catcher at position` or `Fielder at position` and drive... | C |
| `0x70002f7020` | reads `+0x7e8`, sets float 10000.0, calls `f_70002fb190` | I |
| `0x70002f71a4` | calls `f_700016f0c4` and `f_7000378780` | I |
| `0x70002f77b0` | event routine calling `f_700143bf44` and `f_7001441110` | I |
| `0x70002f7cc8` | post-play clap entry: runs `f_70002f8e9c` then plays the clap with throw-ring blending | C |
| `0x70002f7fc0` | reads `+0x148`, calls `f_70002f8e9c` and `f_70014258f0` | I |
| `0x70002f81ec` | timing variant of the `post-play clap`, seeded with the `0x461c0000` constant and -1.0 sentinels | C |
| `0x70002f83c8` | calls `f_70013f13b0` and `f_700145ac6c` with 2.0 constant | I |
| `0x70002f86f0` | post-play branch-out transition: gates on the `+0x148` actor and its `+0x8` field, then runs `f_700143`... | C |
| `0x70002f88f4` | post-play `Working` ring evaluator (383 lines) built around `f_70013f850c` and the `f_7000349ad8` hel... | C |
| `0x70002f8e9c` | reads `+0x8`, calls `f_70001b0b68` and `f_70001593f4` | I |
| `0x70002f9060` | switches on `LD32[+0x258]` against 7, calls `f_700181c83c` | I |
| `0x70002f9350` | guards null `x0`, calls `f_700143de88` and `f_70002f9c90` | I |
| `0x70002f9c90` | virtual call slot `+0x60` then checks `+0x9c` | I |
| `0x70002f9d14` | catcher `Working Ring` builder (755 lines): lays out the ring nodes and blends them through f_700... | C |
| `0x70002fa85c` | calls `f_70001b09c8` and `f_7001664f40` on `+0x8` object | I |
| `0x70002fad20` | hold-runner ring: reads the actor at `+0x148` and the `+0x660` table entry, plays `hold runner stand`... | C |
| `0x70002fb054` | tests bit `+0x10` and compares vtable type `+0xc` | I |
| `0x70002fb0d0` | helper: virtual-resolves the object at `x0` and returns it only when its `+0x9c` kind is 6 | I |
| `0x70002fb10c` | forwards `x1`, `x2` and float `x8` to `f_7001443010` | I |
| `0x70002fb190` | switches on `x0`==5 and calls `f_700146ae1c` | I |
| `0x70002fb3ac` | post-play slot 4: compares two kinds (2 and 3) from the `+0x148`/`+0x40` pair to choose a fielding ou... | I |
| `0x70002fb4d0` | branches on `x1`==0 and calls `f_700016fad0` | I |
| `0x70002fb5c4` | vtable slot 6 message filter: handles ids `0xde` and `0x22b` and tail-re-enters `f_70002f3f50` | I |
| `0x70002fb684` | destructor tail: frees the object via operator delete | I |
| `0x70002fb688` | constructor of the `Prepitch Ring`: zeroes `+0x10`/`+0x18`, allocates with operator new and builds th... | C |
| `0x70002fb944` | loads `+0x1a0` and `+0xdc8`, calls TLS init `f_7001c1fb80` | C |
| `0x70002fbc10` | destructor calling `f_70002fb944` then freeing | C |
| `0x70002fbc34` | `PREPITCH` `WAIT` emotion state: initialises the `EMO_PRE_WAIT` ring via `f_70002fc288` and hands the p... | C |
| `0x70002fc288` | clears `+0x30` and `+0x54` when `+0x30` is set | I |
| `0x70002fc37c` | calls `f_700027c760` then tails `f_70000b5274` | I |
| `0x70002fc560` | prepitch-wait sub-step: takes the `+0x60` object of the `f_70000c9f88` context and tail-calls f_70000... | I |
| `0x70002fc7c8` | when `+0x170`==1 calls `f_70002fc37c` | I |
| `0x70002fc870` | prepitch routine calling `f_70002fc37c` and `f_70002fe65c` | I |
| `0x70002fcdcc` | setter: clears the byte at `+0x3e` (7 lines) | I |
| `0x70002fcdd4` | `PREPITCH` `WAIT` vtable slot 4: per-frame entry that gathers the batter/pitcher state via `f_70003488`... | I |
| `0x70002fd204` | tests byte `+0x3b`, calls `f_7000178b28` and `f_700018f39c` | I |
| `0x70002fd33c` | reads dwords `+0x190`/`+0x194`/`+0x198`, calls `f_70002fe7c8` | I |
| `0x70002fd708` | gated on byte `+0x39`, calls `f_700146b2ac` | I |
| `0x70002fda5c` | the `PREPITCH WAIT` work loop (304 lines, 11 indirect calls) that samples the input/pose state ea... | C |
| `0x70002fdee8` | branches on state `+0x40` range 2..4, calls `f_70002fe360` | I |
| `0x70002fe014` | calls `f_70003488c8`, compares `+0x40` with 2, calls `f_7000178ca0` | I |
| `0x70002fe0c4` | vtable slot 7: when bit 0 of `x1` is set, re-runs the emotion ring init `f_70002fc288` and `f_7000184a`... | I |
| `0x70002fe360` | calls `f_70002ff304` and `f_7000206094` | I |
| `0x70002fe65c` | calls `f_70013f16e0` and `f_70001b0b90` with a local pair | I |
| `0x70002fe7c8` | calls `f_700028e464` and `f_70013f16e0` | I |
| `0x70002fe934` | calls `f_70002eb644` and `f_7001436950` (`GetTimeToLoc`) | I |
| `0x70002feb9c` | gates on `+0x170`==1, calls `f_70002fc870` and `f_700023103c` | I |
| `0x70002fecf8` | Working Ring evaluation after the prepitch wait (402 lines): `f_7000184dc8` and `f_7000de7ec8` drive... | C |
| `0x70002ff304` | calls `f_70002803f0` then `f_700028eab0`, inverts result | I |
| `0x70002ff40c` | vtable slot 6 message dispatch: sorts message ids against `0xbe` and `0x212` and routes the prepitch-... | I |
| `0x70002ff838` | destructor tail: frees the pose-graph ring object via operator delete | I |
| `0x70002ff83c` | vtable slot 17: queries `f_70002e2348` then dispatches virtual slot `+0x60` with `x1` = 1 and blends th... | I |
| `0x70002ff960` | reads `+0x8f0` and `+0xd08`, allocates with operator new | C |
| `0x70002ffa54` | destructor tail: frees the heading helper object via operator delete | I |
| `0x70002ffa58` | setter: clears the byte at `+0x8` (7 lines) | I |
| `0x70002ffa60` | vtable slot 3: when the `+0x8` flag is set, checks `f_70013f7280` and reads the `+0x54` float into f_70... | I |
| `0x70002ffaf4` | computes atan2f for a heading | C |
| `0x70002ffc24` | atan2f on vectors read from `+0x718` | C |
| `0x70002ffcc4` | empty function, 5 lines: prologue and return only (heading helper slot 0) | I |
| `0x70002ffcc8` | destructor tail: frees the atan2 heading object via operator delete | I |
| `0x70002ffccc` | setter: clears the `+0x8` flag byte (7 lines) | I |
| `0x70002ffcd4` | vtable slot 3: reads the `+0x718` vector, queries `f_700143bf3c`/`f_700143bf44` and hands the heading t... | I |
| `0x70002ffd84` | tests event `0xc378` then tails `f_7000262ca4` | I |
| `0x70002ffe6c` | vtable slot 2: tests the `+0x5b0` pair against `0x15` and `0x1e` and reacts through `f_7000270fcc` | I |
| `0x70002fff58` | vtable slot 3 runner step: reads the `+0x148` actor's `+0x258` animation and tail-calls `f_7000262ca4`... | I |

</details>
<details>
<summary><code>0x7000300000</code> to <code>0x700033ffff</code> · 385 functions</summary>

| Address | Role | Tag |
|---|---|---|
| `0x7000300458` | tests `f_70000a7620`, reads `+0x20`, calls `f_700015f688` | I |
| `0x700030054c` | compares `+0x4`==4 and two ids via `+0x678` | I |
| `0x70003005c0` | calls `f_700140f098` then tests `+0xbc`==`0x1f` | I |
| `0x7000300640` | copies record with `+0x8`==1 and tails `f_700025c470` | I |
| `0x7000300788` | vtable slot 6 filter: forwards message id `0xfa` to `f_7000300458` by tail call | I |
| `0x7000300798` | vtable slot 5: gathers the `+0x148` actor data with `f_70000ec4a0`/`f_70000ec8c0`, stores at `+0x4` and t... | I |
| `0x700030083c` | reads `+0x148`, calls `f_7000348938` and `f_7000a57d6c` | I |
| `0x7000300a70` | calls `f_70003488ec` twice and `f_70001836c4` | I |
| `0x7000300b48` | vtable slot 8: returns the inverse of `f_7000300a70` for the `+0x1730` entry, and 1 when the entry is... | I |
| `0x7000300b88` | vtable slot 4 runner update (313 lines): drives the ring on the `+0x148` actor and negates `f_700166`... | I |
| `0x7000300ff4` | gates on `+0x170`==8 and tails `f_7000262ca4` | I |
| `0x70003010e4` | helper: reads the kind byte at `x21` and, for kind 4, tail-dispatches through the `+0x20` method pointer | I |
| `0x70003011b4` | ring step keyed by a kind byte from `x1` (331 lines) ending in tail `f_7000262ca4`, using the Working... | I |
| `0x700030166c` | passes global`+0x1728` to `f_70002131a8`, returns 0 | I |
| `0x70003016e0` | destroys `+0x20` sub-object then frees via tail | C |
| `0x70003017cc` | destructor tail: frees the runner ring object via operator delete | I |
| `0x70003017d0` | switch on `x0-0x27` (0..`0x77`) via byte jump table | I |
| `0x7000301804` | initialises object: 0xc at `+0x10`, `x1` at `+0x20` | I |
| `0x700030182c` | base-running reaction dispatcher: picks among `Branch reaction at base` / at home / tagged out /... | C |
| `0x700030254c` | Branch reaction at base: branches on the `+0x1c` kind against 1 and plays the base-runner reaction | C |
| `0x7000302848` | forwards `LD32[+0x40]` and `+0x80` to `f_7000d43560` | I |
| `0x7000302880` | tests type `+0x10` and vtable `+0xc` against `+0x808` | I |
| `0x700030293c` | forwards `LD32[+0x40]` to `f_7000d43350` | I |
| `0x7000302970` | tests `+0x10`/`+0xc` then tails `f_700144d094` | I |
| `0x70003029d4` | reaction animation setup (290 lines, 3 indirect) ending in tail `f_7001674fc8` after `f_7001674d7c` a... | I |
| `0x7000302de8` | reads the float at `+0x30` of the `+0x268` block off the `+0x190` owner and tail-calls `f_700144d094` | I |
| `0x7000302f58` | returns zero | I |
| `0x7000302f60` | forwards args to `f_7000303054` and `f_7000303280` | I |
| `0x7000303054` | validates `x1` in 1..4 then calls atan2f | C |
| `0x7000303280` | gated by `f_7000304320`, calls `f_700030390c` and `f_7000303fb4` | I |
| `0x7000303530` | orchestrates `f_700030390c`/`f_7000303280`, clears `+0x80` | I |
| `0x700030390c` | masks `+0x170` with ~4 and calls `f_700141096c` | I |
| `0x7000303a60` | tails `f_70001b0840` with object`+0x8` | I |
| `0x7000303a68` | calls `f_7000d43560` and `f_7000303fb4` with `+0x40` state | I |
| `0x7000303b60` | helper: virtual-resolves `x0` and returns it only when its `+0x9c` kind is 6 (passes through `f_700146`... | I |
| `0x7000303b9c` | calls `f_7000303054` and `f_70003041fc` in sequence | I |
| `0x7000303f10` | checks `+0x148` type 6 and returns bool | I |
| `0x7000303fb4` | checks `+0x148` type 6, calls `f_700143f114` and `f_700143f254` | I |
| `0x70003041fc` | checks (`+0x170` & ~4)==`0x10`, calls `f_7000d43350` | I |
| `0x7000304320` | calls `f_700032b790` on `+0x158` and `f_7000303a68` | I |
| `0x70003045c0` | calls `f_7000304320`/`f_7000303280` then tails `f_700055a810` | I |
| `0x7000304604` | constructs the `Runner reaction ring`: zeroes `+0x20`/`+0x50`/`+0x60`, registers it with `f_7001443f10` a... | C |
| `0x70003049c0` | large routine calling `f_700028bfb8` and `f_7001360094` | I |
| `0x7000305598` | resets `+0x16c` and `+0x120`, tails `f_700055a810` | I |
| `0x70003056a8` | sets vtable pointer `+0x10` and destroys `+0x1a0` | I |
| `0x7000305748` | destructor calling `f_70003056a8` then freeing | C |
| `0x700030576c` | clears `+0x80` and root pointers, calls `f_700055a810` twice | I |
| `0x70003057c0` | zeroes `+0x174`/`+0x17d` and fills `+0x144`..`+0x150` | I |
| `0x7000305ae8` | returns whether (`+0x170` & ~4)==`0x10` | I |
| `0x7000305b00` | reads a field via `+0x998` and returns 3 or it | I |
| `0x7000305b54` | calls `f_700032dab0`, tails `f_700143b5cc` on `+0x148` | I |
| `0x7000305e54` | working-ring slot 3: resolves the animation via `+0x258` and the `+0x80` handle, then calls `f_7000305b54` | I |
| `0x7000305f14` | working-ring slot 5 teardown: clears `+0x16c` and `+0x120` and rewrites the pointer block from `+0x134`... | I |
| `0x7000306040` | calls `f_7000329c24` then `f_700032cf38` with `+0x60` | I |
| `0x7000306168` | returns `+0x30` or substitute based on byte `+0xa1` | I |
| `0x70003061d8` | working-ring slot 4 main update (619 lines): reads the `+0xff0` table and drives `f_7000306ab4` and f... | I |
| `0x7000306ab4` | large routine writing constant 255.0 at `+0x128` | I |
| `0x7000307690` | memcpy into `+0xa0` buffer, calls `f_7000303280` | C |
| `0x7000307870` | Working Ring blend pass (380 lines): `f_7000de8290` and `f_7001355820` build the ring weights | C |
| `0x7000307e2c` | calls `f_7001662598` and `f_7000315930` | I |
| `0x7000308234` | forwards `LD32[+0x40]` to `f_7000d42450` | I |
| `0x7000308260` | forwards `LD32[+0x40]` to `f_7000d42e6c` | I |
| `0x700030828c` | working-ring helper (345 lines, 9 indirect) that composes the ring tables and tail-calls `f_700144`... | I |
| `0x7000308780` | the large runner animation selector (1928 lines): chooses among `Working`, `Working ring 2` and... | C |
| `0x700030a454` | gated on byte `+0x186`, tails `f_700030a804` with 1 | I |
| `0x700030a594` | calls `f_70003411c0` then `f_7000329c38` | I |
| `0x700030a618` | compares a float with 1.0 after `f_7001674d7c` | I |
| `0x700030a804` | runner slide/`avoid` decision: chooses `avoid`, `jump run`, `hesitate` or `TouchedBase` and ends... | C |
| `0x700030be70` | shared helper for 11 callers: masks bit 2 of the flags at `+0x170` and compares against `0x10` to pic... | I |
| `0x700030c030` | virtual call slot `+0x60` then reads `+0x9c` | I |
| `0x700030c0e0` | tests type `+0x8`==6 and a `+0x10` field | I |
| `0x700030c1c8` | the `Change-of-direction test`: the largest runner steering routine (2456 lines), choosing... | C |
| `0x700030e5d0` | tests `+0x10`/`+0xc` then virtual call via `+0xf0` | I |
| `0x700030e630` | the shared `Working ring` driver used by 13 callers (563 lines): dispatches through a virtual +0x... | C |
| `0x700030ee70` | tests vtable type `+0xc` against 4 | I |
| `0x700030eedc` | tests vtable type `+0xc` against `0x14` | I |
| `0x700030ef3c` | tests vtable type `+0xc` against 6 | I |
| `0x700030efa8` | tests vtable type `+0xc` against `0x10` | I |
| `0x700030f008` | reads `+0x148` type, memcpy, tails `f_7000303530` | C |
| `0x700030f0d8` | computes float vector with guarded divide, calls `f_700135027c`, `f_70013f0260` | I |
| `0x700030f2e8` | predicate on `+0x10` flag and state field `+0xc` equals 2 | I |
| `0x700030f35c` | predicate on `+0x10` flag and state field `+0xc` equals 2 | I |
| `0x700030f3c0` | virtual call through vtable `+0x60` then reads `+0x9c` | I |
| `0x700030f44c` | resolves record `0xc361` via `f_700143bf44` then calls `f_700144b270` | I |
| `0x700030f508` | forwards `+0x190` field and arg to `f_70003419d8` | I |
| `0x700030f530` | predicate: `+0x8` object type 6 with `+0x10` field | I |
| `0x700030f5b0` | predicate on `+0x10` flag and state `+0xc`, global `+0x808` | I |
| `0x700030f620` | large event `0xc361` handler, 644 ops, calls `f_700144b270` | I |
| `0x700030f760` | working-ring pose blend (662 lines) that selects between two weights when the code equals 4 | C |
| `0x7000310108` | range-checks `x1` to 1..4 then returns vector via `f_70001b0c6c` | I |
| `0x7000310170` | large 626-op update calling `f_7000de8290` and `f_700145ac6c` | I |
| `0x7000310b3c` | range-checks `x1` then returns sqrt of vector length | I |
| `0x7000310ba4` | 521-op loop calling `f_7000304320`, ends call `f_7001c203f0` | I |
| `0x7000311440` | handler calling six small accessors `f_7000329c24`, `f_700032af00` | I |
| `0x70003115ec` | reads sub-object `+0x8`/`+0x148`, calls `f_700144cba0` with 0xe | I |
| `0x7000311900` | 615-op routine calling `f_700144b3c0` and `f_700143f254` | I |
| `0x7000311b44` | Working ring builder variant: subtracts `0x8f` from the message id, memsets the ring and hashes it... | C |
| `0x70003123c0` | tests `+0x170` flags (mask `0xfffffffb`) then `f_7000303a68` or `f_700030390c` | I |
| `0x7000312410` | predicate: `+0x8` object type 6 with `+0x10` field | I |
| `0x70003124a0` | helper: virtual-resolves `x0` and returns it only when its `+0x9c` kind is 6 (calls `f_7001469878`) | I |
| `0x70003124dc` | copies state with memcpy then calls `f_7001443144` and 4 helpers | I |
| `0x7000312970` | ring step helper (315 lines): pairs `f_7001410bd0` with `f_7001410c30` after resolving the context th... | I |
| `0x7000312dec` | combines `f_70000c9f88` result with 5 callees via XOR/OR | I |
| `0x7000313134` | predicate: flag `+0x10` clear and state `+0xc` equals 0xa | I |
| `0x70003131a0` | predicate combining state `+0xc` and global `+0x808` with AND | I |
| `0x7000313210` | queries record `0xc361` subtype 0xd via `f_700144b3c0` | I |
| `0x7000313254` | checks `+0x148` record then `f_700143bf44` and `f_700144b270` | I |
| `0x700031347c` | predicate: flag `+0x10` clear and state `+0xc` equals `0x18` | I |
| `0x7000313534` | predicate: flag `+0x10` clear and state `+0xc` equals `0x21` | I |
| `0x70003135a0` | 161-op update calling `f_70003138c0` and `f_700032d780` | I |
| `0x70003138c0` | dispatches on `+0x8` type, tail `f_700144cba0` with 0xe | I |
| `0x7000313a1c` | large 1163-op update, virtual call through vtable `+0x20` | I |
| `0x7000313c30` | Working ring variant that measures the path with `f_70000c2d40` and `f_70001b202c` (377 ops elided) | C |
| `0x70003142c4` | Working ring index seed: writes the 1,2,3 index array on the stack and calls `f_7000313254` and f_7... | C |
| `0x7000314608` | Working ring evaluation on the `+0x148` actor, returning 1 through an indirect `+0x20` dispatch (470... | C |
| `0x7000314e70` | reads `+0x148` record, calls `f_70014108d0`, returns 0 | I |
| `0x7000314fb8` | tail-calls `f_7001436500` with `0x9d` after `f_7000314e70` | I |
| `0x700031503c` | 563-op routine calling `f_7000de8290` and `f_700143de88` | I |
| `0x7000315930` | reads `+0x70` then calls `f_7001664f40` and `f_700144b3c0` | I |
| `0x7000315ae8` | very large 836-op routine calling `f_70001b0bec` and 5 helpers | I |
| `0x7000316458` | Working ring variant keyed off the `+0x80` handle of the `+0x148` actor (269 ops elided) | C |
| `0x7000316950` | 451-op routine branching on `f_7001437410` result | I |
| `0x7000317098` | reads `+0x190` then `f_700144b3c0` and 4 helpers | I |
| `0x70003171ec` | clears `0x30` bytes of state at object `+0x134` | I |
| `0x7000317210` | reads `+0x190`, calls `f_700144b3c0` and `f_70000b5444` | I |
| `0x7000317370` | queries `+0x190` via `f_700144b3c0` then `f_700032acd0` | I |
| `0x700031740c` | reads `+0x98` record, compares with `0x18`, tail `f_700144d094` | I |
| `0x70003174c4` | ring helper (346 lines, 13 indirect) that saves `x1` and ends in tail `f_700144d094` | I |
| `0x70003179e0` | 804-op routine calling `f_7000317df0`, `f_7000317b30`, `f_7000316950` | I |
| `0x7000317b30` | Working ring build taking the two tag arguments `x1`/`x2` and the `+0x148` actor (147 ops elided) | C |
| `0x7000317df0` | Working Ring dispatcher: subtracts `0x6d` from the id and calls the change-of-direction test f_7000... | C |
| `0x7000318534` | return-to-dugout ring builder: ORs the `+0x50` and `+0x51` flags to skip the walk-back and installs t... | C |
| `0x70003187d0` | returns whether sub-object bytes `+0x50`/`+0x51` are nonzero | I |
| `0x70003187ec` | Swim move ring state: sets up the swim-move animation with `f_700143cc88` and `f_700144b270` (313 ops... | C |
| `0x7000318db8` | getter: the `+0x158` sub-object of the object at `+0x8` (5 callers) | I |
| `0x7000318dc4` | setter: clears the byte at `+0x187` (7 lines) | I |
| `0x7000318dcc` | calls `f_7000d43560`, `f_70005e8834`, `f_7000d493a0` on sub-object | I |
| `0x7000318f20` | reads `+0x148` then `f_7000d42450` and `f_7001442e18` | I |
| `0x700031907c` | clamps `x1` to 0..7 then compares `+0x124` and `x2` | I |
| `0x70003190a8` | clears `+0x16c`/`+0x120` then computes atan2f angle | C |
| `0x7000319308` | calls `f_7000305b54` with 0 then `f_700144ce30` on `+0x190` | I |
| `0x7000319400` | reads `+0x148` and `+0x40` then tail `f_700032c094` | I |
| `0x7000319568` | predicate on `+0x148` record type 6, then reads `+0x184` | I |
| `0x70003195dc` | getter: byte flag at `+0x184` (7 lines) | I |
| `0x70003195e4` | tail `f_7000d43560` with `+0x80` and `+0x40` values | I |
| `0x7000319640` | converts float at `+0x12c` plus 2.0f to int clamped 1..4 | I |
| `0x7000319668` | branches on `x1` then calls `f_70003198d0` and `f_7000319960` | I |
| `0x70003198d0` | predicate: `+0x148` record type 6 with nonzero `+0x10` | I |
| `0x7000319960` | predicate: `+0x148` record type 6 with nonzero `+0x10` | I |
| `0x70003199dc` | resolves `0xc361` record then `f_700032c2d8`, `f_7000de94c0` | I |
| `0x7000319c5c` | predicate: flag `+0x10` clear and state `+0xc` equals `0x37` | I |
| `0x7000319cc8` | reads `+0x148` then `f_700135751c` and `f_7001442e18` | I |
| `0x7000319dd0` | calls `f_7000319cc8` then works only if `+0x148` present | I |
| `0x7000319eb0` | predicate: `+0x8` object type 6 with `+0x10` field | I |
| `0x7000319f30` | 748-op body after type-6 test, float sub/add blend | I |
| `0x7000319fc0` | large `Working Ring` builder (846 lines): builds a temporary ring through `f_70003115ec` and f_7000... | C |
| `0x700031ac00` | predicate returning 1 unless `+0x148` type-6 test differs | I |
| `0x700031ac80` | predicate on state `+0xc` and byte `+0xf` masked `0xfe` | I |
| `0x700031ad10` | virtual call through vtable `+0x60` then reads `+0x9c` | I |
| `0x700031ad9c` | tests `+0x170` masked state `0x14` then 256-op body | I |
| `0x700031adf8` | working-ring sampling step: reads the `+0x1728` entry off the `+0x60` context and uses the `f_7000348a`... | C |
| `0x700031b210` | range-checks `x1` 1..4 then `f_7000303a68` and helpers | I |
| `0x700031b3d4` | calls `f_7000329fc8` with `+0x158` then `f_7000d43560` | I |
| `0x700031b4f0` | virtual dispatch via vtable `+0x60`, reads `+0x9c` | I |
| `0x700031b590` | helper: virtual-resolves `x0` and returns it only when its `+0x9c` kind is 6 (calls `f_700146f0f8`) | I |
| `0x700031b5cc` | reads `+0x148` then `f_70014697cc` and `f_7001442e18` | I |
| `0x700031b67c` | queries `+0x190` with code `0x11` via `f_700144b3c0` | I |
| `0x700031b6b0` | predicate: `+0x148` type 6 and `+0x10` equals `0x37` | I |
| `0x700031b73c` | predicate on `+0x148` then byte `+0xb` equals `0x21` | I |
| `0x700031b818` | calls `f_7000d43560`, `f_70001c8500`, `f_700143f254` on `+0x8` | I |
| `0x700031ba68` | tail `f_70001c8500` with `+0xa0` pointer and `+0x158` | I |
| `0x700031ba94` | 2690-op routine gated on record id `0xc361` | I |
| `0x700031bb50` | helper that resolves a kind-6 object then tail-calls `f_700146ffa0` with (`0x152c`, 0xf) | I |
| `0x700031bc4c` | working-ring vtable step (1641 lines, 14 indirect) that runs the whole fielder ring graph and cal... | C |
| `0x700031d438` | top-level ring graph update spawned by the working-ring step (1290 lines): gates on `f_70000a77f0`... | I |
| `0x700031e690` | predicate: argument field `+0xbc` equals 0xe | I |
| `0x700031e700` | predicate on argument flag `+0x10` then 86-op body | I |
| `0x700031e880` | predicate: `+0x8` object type 6 with `+0x10` field | I |
| `0x700031e900` | predicate: flag `+0x10` clear and state `+0xc` equals 0 | I |
| `0x700031e970` | tests `+0x148` type 5 then tail `f_7001466fd4` | I |
| `0x700031e998` | reads stack byte `+0x70` then `f_70005e8834`, `f_70005e6b40` | I |
| `0x700031ea50` | reads `+0x70` then `f_7000329c24`, `f_700032cf44`, `f_70001c73a4` | I |
| `0x700031eb10` | 161-op routine with sign-of-float select, six callees | I |
| `0x700031edd0` | 485-op branch-reaction logic calling `f_700032a000` and `f_7000d20260` | I |
| `0x700031ef3c` | Working ring evaluator that treats the id `0x6d` specially (L_700031f5f4) around `f_700032b648` and f... | C |
| `0x700031f5fc` | 289-op routine calling `f_7000316950` and `f_7001657330` | I |
| `0x700031fad0` | 802-op body after flag and state `+0xc` check | I |
| `0x700031fc28` | Working ring evaluation taking four arguments that reuses the `f_700030be70` mask test (260 ops eli... | C |
| `0x70003200c0` | builds a `Working Ring` through `f_70003115ec`, then runs the change-of-direction test `f_700030c1c8`... | C |
| `0x7000320480` | working-ring pair sampler: calls `f_7000329c24` and `f_7000329c38` for the two halves and compares th... | C |
| `0x70003208b0` | if `+0x148` type 3, stores 32.0 at `+0x74` and `+0xe4` | I |
| `0x700032094c` | destructor tail: frees the reaction ring object via operator delete | I |
| `0x7000320950` | empty function, 5 lines: prologue and return only (runner ring slot 0) | I |
| `0x7000320954` | destructor tail: frees this ring object via operator delete `f_70005b19d0` | I |
| `0x7000320958` | constant getter: returns 0xb, the ring kind | I |
| `0x7000320960` | UI data-table entry 35: writes the default id and float constants at `+0x788+0x10`, `+0x74` and `+0xe4` | I |
| `0x7000320ae8` | fills `0x130` bytes with `0x0800000008` then dispatch on `x1` | I |
| `0x7000320b44` | stub filter: only message id `0x13f` reaches `f_7000320b60`, everything else falls through (3 trap si... | I |
| `0x7000320b60` | calls `f_7000320d1c` then stores result at `+0x128` | I |
| `0x7000320ccc` | classifies `x1` ranges `0x3c-0x45`, `0xe9`, `0x13f` | I |
| `0x7000320d1c` | tests `x1` masked with `0xfffffffe` then `f_7000d1e798` | I |
| `0x7000320d98` | setter: stores `x8` into the 32-bit field at `+0x10` (8 lines) | I |
| `0x7000320da4` | looks up `+0x40` in table at global `+0xa60` via `f_70001b1e74` | I |
| `0x7000320de0` | table lookup, returns record `+0x4` or -1 | I |
| `0x7000320e20` | table lookup then 317-op body calling `f_70002bf1f4` | I |
| `0x7000320e60` | `RoleSupport` slot 4: gates on `+0x300` == 1 and `+0x310` == 2 to pick the support ring action | I |
| `0x7000320f18` | builds the `RoleSupport working ring`: registers it with `f_7001443f10` and wires `f_70003256d8` and... | C |
| `0x7000321440` | 610-op routine: table lookup then `f_70003265f0`, `f_700018310c` | I |
| `0x7000321e84` | very large 2784-op routine with six callees | I |
| `0x70003221ac` | support hit reaction: resolves the `+0x148` actor and its `+0x6a8` table, then sets byte `+0x1c7` to `x22` | C |
| `0x7000322644` | Avoid Throw reaction: chooses the avoid-throw variant by comparing the `+0x40` kind to 4 | C |
| `0x700032281c` | Duck reaction state: chooses between `Duck` and `Duck idle` and runs the ducked idle loop (341 op... | C |
| `0x7000322e14` | Un-duck reaction: ends the ducked pose using the `+0x40` kind through `f_700146e4e4` and `f_700146fd54` | C |
| `0x700032310c` | avoid-puppet steering routine (1551 lines): drives the `Duck` / `Hit reaction` avoidance and retu... | C |
| `0x70003247e8` | work-ring state routine for the "`Hit reaction`" node: reads the `+0x148` object off `x0+0x8` and run... | C |
| `0x7000324a90` | work-ring state routine for the "`stand after pitch`" node: `+0x148` object off `x0+0x8`, then f_7001... | C |
| `0x7000324e80` | computes atan2f angle then `f_70003488c8` and `f_70002be618` | C |
| `0x700032506c` | reads `+0x148` and global `+0x6a8`, selects on `x22`==4 | I |
| `0x70003251fc` | work-ring state routine for the "`pitcher emo trans`" node: reads `+0x148` and ends in a float comp... | C |
| `0x70003256d8` | reads `+0x148` then `f_700145ac6c` and `f_70002be618` | I |
| `0x70003258ec` | work-ring routine for "`Move out of baseline`": loads the `+0x148` object and the `+0x6a8` field off... | C |
| `0x7000325a2c` | work-ring routine for "`Point ball in dirt`": walks `+0x148`, tests `LD32[x8+0x8]` and calls `f_700146`... | C |
| `0x7000325d58` | 274-op handler calling `f_700144cd84`, `f_700146b618`, `f_70014699e0` | I |
| `0x7000326274` | 107-op routine calling `f_70003488c8` and `f_7000348c08` | I |
| `0x700032648c` | reads `+0x148` from `x3` argument, calls `f_700146dd7c`, `f_700146ee48` | I |
| `0x70003265f0` | reads `+0x258` then time-to-location via `f_7001436950` | C |
| `0x70003268a4` | work-ring routine for "`pitcher move off mound`", reached from the avoid-puppet steering routine... | C |
| `0x7000326c90` | predicate: `+0x148` record type 1 with `+0x10` field | I |
| `0x7000326d00` | predicate then tail `f_70005b19d0` after 53 ops | I |
| `0x7000326d90` | vtable `0x700217a280` slot 6 handler: compares its id argument with `0x2ad`, then builds the `RoleSupp`... | I |
| `0x7000326e10` | destructor, vtable `0x700217a280` slot 1: 5-line body that is only a tail jump to operator delete | C |
| `0x7000326e14` | stores global pointer `+0x2d0` at `+0x0`, `x1` at `+0x8`, clears `+0x24` | I |
| `0x7000326e2c` | empty virtual, vtable `0x700217a2d0` slot 0: 5 lines, prologue and return only | I |
| `0x7000326e30` | destructor: calls `f_7000326e2c` then frees object | C |
| `0x7000326e54` | initialiser: zeroes the byte at `+0x14` and stores `x8` into the 32-bit fields at `+0x10` and `+0x20` | I |
| `0x7000326e6c` | empty virtual, vtable `0x700217a2d0` slot 5: 5 lines, prologue and return only | I |
| `0x7000326e70` | slot 4 state update for the "`Test trans`" node: 1090 lines, memset and 9 indirect calls, ends st... | C |
| `0x7000327e64` | clears the halfword at `+0x20` and the two 64-bit words at `+0x10` and `+0x18` | I |
| `0x7000327e70` | builds the "`working`" ring node from `x0+0x8`: memset, registers it via `f_7001443f10`, then f_70014... | C |
| `0x700032826c` | virtual update: reads `+0x40` and the `+0xb70` list off `x0+0x8`, then tail-jumps into `f_7000328e84` | I |
| `0x70003284d0` | tests byte `+0x1b` then 63-op update calling `f_70013f16e0` | I |
| `0x7000328634` | tests byte `+0x19` then `f_7001411540` and `f_7000184260` | I |
| `0x70003287f8` | reads `+0x8` and `+0x40` then 214-op update, six callees | I |
| `0x7000328b90` | range-checks `+0x40` in 3..5 then tail `f_70001846d8` | I |
| `0x7000328c5c` | 122-op update calling `f_7000178b28` and `f_7000349ad8` | I |
| `0x7000328e84` | tests byte `+0x1f` then 150-op update calling `f_700166180c` | I |
| `0x7000329140` | reads `+0x40`, branches on `f_700016fad0`, tail `f_70001846d8` | I |
| `0x7000329270` | recursive 341-op tree walker, calls `f_700016f034` and itself | I |
| `0x70003297c4` | slot 6 handler: switches on the id argument `0x2d0`/`0x2d1`/`0x2d2` and tail-calls `f_7000329270` with `x1`... | I |
| `0x70003298e8` | destructor, vtable `0x700217a320` slot 1: 5-line tail jump to operator delete | C |
| `0x70003298ec` | calls `f_70000a8ef0` then reads global `+0x728` and `f_7000d1cc04` | I |
| `0x7000329994` | resets `+0x0`..`+0x30` state then calls `f_7000d1e7b8`, `f_70002803f0` | I |
| `0x7000329bf4` | setter, vtable `0x700217a370` slot 16: stores `x1` into the 64-bit pointer at `+0xc0` | I |
| `0x7000329bfc` | initialises `+0x0` from `x1`, copies `+0x40` to `+0x10` | I |
| `0x7000329c0c` | loads field `+0x110` through pointer `+0x0` into `+0x8` | I |
| `0x7000329c1c` | thunk: forwards `+0x8` sub-object to `f_7000319fc0` | I |
| `0x7000329c24` | getter: returns the pointer at `+0x8` of the object reached through `x0`->`+0x0` | I |
| `0x7000329c30` | getter: returns the pointer stored at `x0`->`+0x0` | I |
| `0x7000329c38` | getter: returns the field at `+0x148` of the object at `x0`->`+0x0` | I |
| `0x7000329c44` | thunk: forwards `+0x0` pointer to `f_70003488e0` | I |
| `0x7000329c4c` | thunk: forwards `+0x8` sub-object to `f_700030390c` | I |
| `0x7000329c54` | thunk: forwards `+0x8` sub-object to `f_70003123c0` | I |
| `0x7000329c5c` | resolves global `+0x998` offset then tail `f_7001868fd4` with 0xd | I |
| `0x7000329c8c` | thunk: forwards `+0x0` pointer to `f_70001b0bec` | I |
| `0x7000329c94` | resolves global `+0x998` offset then tail `f_7001868fd4` with 0xe | I |
| `0x7000329cc4` | getter: returns the float at `+0x128` of the object at `x0`->`+0x8` | I |
| `0x7000329cd0` | calls `f_700031b210` then tail `f_700033a5f0` with -0.0f | I |
| `0x7000329cec` | calls `f_700031b210` and returns -0.0f float | I |
| `0x7000329d08` | thunk: forwards `+0x8` sub-object to `f_7000303a60` | I |
| `0x7000329d10` | thunk: forwards `+0x8` sub-object to `f_7000310b3c` | I |
| `0x7000329d18` | thunk: forwards `+0x8` sub-object to `f_7000310108` | I |
| `0x7000329d20` | getter: returns the three floats at `+0x10`, `+0x14` and `+0x18` of `x0`->`+0x0` as one vector | I |
| `0x7000329d30` | thunk: loads pointer `+0x110` from object then tail `f_700031adf8` | I |
| `0x7000329d3c` | getter: returns the 32-bit field at `+0x134` of the object at `x0`->`+0x8` | I |
| `0x7000329d48` | branches on `f_7000302848`/`f_700030293c` then `f_700032a7f4`, `f_700031b210` | I |
| `0x7000329ebc` | thunk: forwards `+0x8` sub-object to `f_7000302848` | I |
| `0x7000329ec4` | thunk: forwards `+0x8` sub-object to `f_700030293c` | I |
| `0x7000329ecc` | thunk: forwards `+0x8` sub-object to `f_7000305ae8` | I |
| `0x7000329ed4` | tests `f_7000305ae8` then compares against -1.0f | I |
| `0x7000329f54` | thunk: forwards `+0x8` sub-object to `f_7000305b00` | I |
| `0x7000329f5c` | thunk: forwards `+0x8` sub-object to `f_700030be70` | I |
| `0x7000329f64` | looks up object at global `+0x6a8` plus `0x3210` | I |
| `0x7000329fb8` | thunk: forwards `+0x8` sub-object to `f_7000308260` | I |
| `0x7000329fc0` | thunk: forwards `+0x8` sub-object to `f_7000319640` | I |
| `0x7000329fc8` | looks up global then `f_70001b0418` and `f_70002062e8` | I |
| `0x7000329ff4` | getter: returns the 32-bit field at `+0x124` of the object at `x0`->`+0x8` | I |
| `0x700032a000` | getter: returns the 32-bit field at `+0x40` of the object at `x0`->`+0x0`; the most-called getter here... | I |
| `0x700032a00c` | switches on `f_700030390c` result 4, calls `f_700031b210` | I |
| `0x700032a124` | getter: returns the 32-bit field at `+0x18c` of the object at `x0`->`+0x8` | I |
| `0x700032a130` | thunk: forwards `+0x0` pointer to `f_70001b0c6c` | I |
| `0x700032a138` | thunk: forwards `+0x8` sub-object to `f_700031b210` | I |
| `0x700032a140` | thunk: forwards `+0x8` sub-object to `f_700031b3d4` | I |
| `0x700032a148` | resolves global `+0x998` offset then tail `f_7001868fd4` with 0xc | I |
| `0x700032a178` | resolves `+0x998` offset then `f_70000a7fa0` and `f_70013f1090` | I |
| `0x700032a218` | compares global `+0x728` object field `+0xa8` with lookup | I |
| `0x700032a254` | calls `f_7000d1cd78`, `f_7000205444`, then `f_700143cc88` on `+0x148` | I |
| `0x700032a3ac` | getter: returns the 32-bit field at `+0x1c` of the object at `x0`->`+0x8` | I |
| `0x700032a3b8` | getter: returns the float at `+0x120` of the object at `x0`->`+0x8` | I |
| `0x700032a3c4` | thunk: forwards `+0x8` sub-object to `f_700031ad9c` | I |
| `0x700032a3cc` | compares `f_7000303a60` result with `x1` then `f_70013576dc` | I |
| `0x700032a488` | thunk: forwards `+0x8` sub-object to `f_7000303fb4` | I |
| `0x700032a490` | getter: returns the float at `+0x170` of the object at `x0`->`+0x8` | I |
| `0x700032a49c` | thunk: tail-calls `f_700032a3cc` with the constant selector `x1` = 4 | I |
| `0x700032a4a4` | getter: returns the sub-record pointer `x0`->`+0x0` plus `0x2c` | I |
| `0x700032a4b0` | reads global `+0x6b8` then `f_70016703f0` and `f_7000de8290` | I |
| `0x700032a588` | predicate: `+0x148` record type equals 3 | I |
| `0x700032a5a0` | getter: returns the byte at `+0x175` of the object at `x0`->`+0x8` | I |
| `0x700032a5ac` | getter: returns the byte at `+0x176` of the object at `x0`->`+0x8` | I |
| `0x700032a5b8` | getter: returns the byte at `+0x174` of the object at `x0`->`+0x8` | I |
| `0x700032a5c4` | looks up global `+0x6a8` plus `0x3210`, tests result | I |
| `0x700032a60c` | looks up `+0xa0` in map then `f_700030390c` and `f_7000318f20` | I |
| `0x700032a760` | predicate: `+0x148` type 6 and `+0x10` equals `0x21` | I |
| `0x700032a7e4` | thunk: forwards `+0x8` sub-object to `f_7000303280` | I |
| `0x700032a7ec` | thunk: forwards `+0x8` sub-object to `f_7000318f20` | I |
| `0x700032a7f4` | 112-op getter chain: `f_7000305ae8` then `f_70003045c0` | I |
| `0x700032a9e4` | three-field setter via `f_7000303fb4`, `f_700030390c`, `f_70003045c0` | I |
| `0x700032aa80` | type-6 check then `f_7000308234` and `f_7000304320`, returns bool | I |
| `0x700032aba8` | thunk: forwards `+0x8` sub-object to `f_70003115ec` | I |
| `0x700032abb0` | thunk: forwards `+0x8` sub-object to `f_7000308234` | I |
| `0x700032abb8` | tests `x1` bit 4 and `f_7000305ae8` result, returns bool | I |
| `0x700032aca0` | predicate: pointer `+0x0` sub-field `+0x170` equals `0x14` | I |
| `0x700032acb4` | predicate: pointer `+0x0` sub-field `+0x170` equals `0x10` | I |
| `0x700032acc8` | thunk: forwards `+0x8` sub-object to `f_7000319400` | I |
| `0x700032acd0` | calls `f_70001b0bb4` then tail `f_700032ad0c` or returns 1 | I |
| `0x700032ad0c` | reads `+0x128` then `f_70001b0bec`, `f_70002062e8`, `f_70001c8444` | I |
| `0x700032ae10` | thunk: forwards `+0x8` sub-object to `f_7000319668` | I |
| `0x700032ae18` | tests `f_7000303fb4` then tail `f_700141096c` with `f_7000319cc8` | I |
| `0x700032ae9c` | thunk: forwards `+0x8` sub-object to `f_7000319cc8` | I |
| `0x700032aea4` | tests `f_7000303fb4` then passes `x1` to `f_7000303a60` | I |
| `0x700032aef0` | thunk: forwards `+0x8` sub-object to `f_70003041fc` | I |
| `0x700032aef8` | thunk: forwards `+0x8` sub-object to `f_7000304320` | I |
| `0x700032af00` | thunk: forwards `+0x8` sub-object to `f_70003045c0` | I |
| `0x700032af08` | reads `+0x148` record then `f_700030390c` and `f_70003045c0` | I |
| `0x700032aff4` | predicate: `+0x148` type 6 and `+0x10` equals `0x21` | I |
| `0x700032b074` | predicate: `+0x148` type 6 and `+0x10` field test | I |
| `0x700032b100` | thunk: forwards `+0x8` sub-object to `f_700031b67c` | I |
| `0x700032b110` | checks `+0x148` record then `f_700143bf44` and `f_700144b270` | I |
| `0x700032b320` | predicate: `+0x148` type 6 and `+0x10` equals `0x21` | I |
| `0x700032b3b0` | thunk: forwards `+0x8` sub-object to `f_700031b5cc` | I |
| `0x700032b3b8` | thunk: forwards `+0x8` sub-object to `f_700031b6b0` | I |
| `0x700032b3c0` | thunk: forwards `+0x8` sub-object to `f_7000319568` | I |
| `0x700032b3d0` | checks `+0x148` then `f_700143f114`, `f_700143f254`, returns bool | I |
| `0x700032b5d8` | tests `f_7000303a68` then `f_70003123c0` with global `+0xf10` | I |
| `0x700032b640` | thunk: forwards `+0x8` sub-object to `f_7000303a68` | I |
| `0x700032b648` | looks up global `+0x6a8` plus `0x3210` and tests result | I |
| `0x700032b68c` | looks up global `+0x6a8` plus `0x3210` then `f_7000308234` | I |
| `0x700032b6f0` | looks up global `+0x6a8` plus `0x3210`, compares result | I |
| `0x700032b72c` | thunk: forwards `+0x8` sub-object to `f_7000313254` | I |
| `0x700032b734` | tail `f_700143caf8` on `+0x148` record with 0 | I |
| `0x700032b744` | queries `+0x148` via `f_700143caf8` then `f_7000303a68` | I |
| `0x700032b788` | thunk: forwards `+0x8` sub-object to `f_700031907c` | I |
| `0x700032b790` | looks up global `+0xa60` object plus `0x3210`, zero if absent | I |
| `0x700032b7d8` | reads `+0x148` record type and `+0x10`, calls `f_70014107e0` | I |
| `0x700032b910` | reads `+0x148` then calls `f_700144cba0` with 0xe | I |
| `0x700032bb20` | tests member`+0x148` -> `+0x10` against zero, returns bool | I |
| `0x700032bb38` | predicate on state `+0x8` == 6 plus second field | I |
| `0x700032bc20` | predicate: state `+0x8` == 6 and final compare with `0x21` | I |
| `0x700032bcac` | forwards member `+0x8` to `f_700030f44c` | I |
| `0x700032bcb4` | dispatches on `+0x148` state 3, calls `f_700143bf44` and `f_70013597c0` | I |
| `0x700032bd8c` | tests `f_7000303a68` then tails `f_7001469620` | I |
| `0x700032bde4` | predicate: state 6 and second field `0x21` | I |
| `0x700032be6c` | compares `f_700030390c`(member`+0x8`) result with argument | I |
| `0x700032be98` | compares `f_70003123c0`(member`+0x8`) result with argument | I |
| `0x700032bec4` | tails `f_700143ca00` on member`+0x148` with zero | I |
| `0x700032bed4` | forwards member `+0x8` to `f_700031ba94` | I |
| `0x700032bee0` | work-ring update calling `f_70000bf7c0`, `f_700031b210`, `f_700033a5f0` | I |
| `0x700032c08c` | forwards member `+0x8` to `f_700031b73c` | I |
| `0x700032c094` | predicate: state 6 and second field `0x37` | I |
| `0x700032c158` | predicate: state 6 and second field `0x37` | I |
| `0x700032c1e4` | forwards member `+0x8` to `f_70003187d0` | I |
| `0x700032c1ec` | forwards member `+0x8` to `f_7000319dd0` | I |
| `0x700032c1f4` | forwards member `+0x8` to `f_700030f620` | I |
| `0x700032c1fc` | null-checks `+0x148` then tails `f_700143f254` with zero vector | I |
| `0x700032c2d0` | forwards member `+0x8` to `f_7000303f10` | I |
| `0x700032c2d8` | hot predicate over state 6, used by 20 callers | I |
| `0x700032c43c` | predicate: state 6 and second field 6 | I |
| `0x700032c514` | predicate: state 6 and second field `0x13` | I |
| `0x700032c5ec` | predicate on state 6 then extracts flag bit by shift | I |
| `0x700032c764` | returns negated `f_7000304320`(member`+0x8`) as bool | I |
| `0x700032c784` | calls `f_700032c7c0` on `+0x148`, compares `+0x208` with `0x6c` | I |
| `0x700032c7c0` | assert-style check: `f_700143bf44` line `0xc362` then `f_700144b270` | I |
| `0x700032c8ac` | tails `f_700143c62c` on member`+0x148` with zero | I |
| `0x700032c8bc` | forwards member `+0x8` to `f_700031b818` | I |
| `0x700032c8c4` | forwards member `+0x8` to `f_700031ba68`, 36 callers | I |
| `0x700032c8cc` | tests `f_700031ba68`, then `f_700030be70` and `f_7000308260` | I |

</details>

---

_Generated by `tools/map_functions_doc.py` from `work/map/index/` (and `work/map/saves/schema.json` for Save schema). `tools/map_roles.py` and `tools/save_schema.py` build that input from the game's code and saves. The pages are rebuilt on every run, so edit the tools, not the output._
