_Tags: C string, symbol or import; I inferred via shape of code or call graph; H inferred via neighbours._

Region A, part 3 of 5: 3,500 functions read from their own code (647 confirmed by a string or a named callee, 2,848 inferred from the operations, 5 guesses). The roles are unverified; the audit is on [Read roles](Read-roles).

Rows are in address order, folded in 256 KB bands. The columns are the address, the role in plain words, and the tag that records what the reader relied on.

<details>
<summary><code>0x7000300000</code> to <code>0x700033ffff</code> · 386 functions</summary>

| Address | Role | Tag |
|---|---|---|
| `0x700032c924` | indexes `+0x6a8` table at `+0x3210`, calls `f_70001c739c` | I |
| `0x700032c960` | if kind `+0x170` == `0x14` runs `f_70002803f0` then `f_700028b418` | I |
| `0x700032c9c0` | large dispatcher: `f_7000d1cd78`, `f_7000205444` then `f_70003488c8` | I |
| `0x700032cc90` | tests descriptor kinds `0x1c` at `+0x10` and `+0x11` | I |
| `0x700032cdf0` | true when selector == 4 and byte `+0x10` matches | I |
| `0x700032ce50` | on selector 4 preserves vector regs, calls `f_7001442e18` | I |
| `0x700032cebc` | forwards member `+0x8` to `f_7000314e70`, 14 callers | I |
| `0x700032cec4` | null-checks member`+0x148` and tests state 6 | I |
| `0x700032cf24` | tests byte `+0x187` of member+8, returns byte `+0x17d` | I |
| `0x700032cf38` | getter: returns the byte at `+0x17d` of the object at `x0`->`+0x8` | I |
| `0x700032cf44` | wraps `f_7000308260`(member`+0x8`) as bool, 44 callers | I |
| `0x700032cf64` | tests state 6 then calls `f_700146f14c` | I |
| `0x700032cfe0` | forwards member `+0x8` to `f_70003199dc` | I |
| `0x700032cfe8` | forwards member `+0x8` to `f_7000313210` | I |
| `0x700032cff0` | forwards member `+0x8` to `f_70003195e4` | I |
| `0x700032cff8` | reads `+0x148` state then asserts via `f_700143bf44` | I |
| `0x700032d150` | forwards member `+0x8` to `f_70003195dc` | I |
| `0x700032d160` | float compare helper inside assert frame, calls `f_7000de8290` | I |
| `0x700032d2d4` | setter: stores argument at member`+0x18c` | I |
| `0x700032d2e0` | forwards member `+0x8` to `f_7000318dc4` | I |
| `0x700032d2e8` | forwards member `+0x8` to `f_70003190a8` | I |
| `0x700032d2f0` | forwards member `+0x8` to `f_7000318dcc` | I |
| `0x700032d2f8` | forwards member `+0x8` to `f_7000302f58` | I |
| `0x700032d300` | looks up object`+0xa60` -> `+0x1730` and calls `f_7000185794` | I |
| `0x700032d3b4` | forwards member `+0x8` to `f_7000306ab4` | I |
| `0x700032d3bc` | big runner update calling `f_7001667c80`, `f_7000348c08`, `f_7001664f40` | I |
| `0x700032d780` | dispatch on flag then `f_700030390c`, tails `f_700055a810` | I |
| `0x700032d89c` | destructor, vtable `0x700217a370` slot 1 of 26: bare 4-byte tail jump to operator delete | C |
| `0x700032d8a0` | slot 3: calls `f_700055a810`(1), registers `+0x10`/`+0x18` via `f_7001443f10`, writes `+0x188`, then calls... | I |
| `0x700032d994` | const virtual, vtable `0x700217a370` slot 7: returns `0x9b` (155) | I |
| `0x700032d99c` | const virtual, vtable `0x700217a370` slot 8: returns 0x5 | I |
| `0x700032d9a4` | initialises `0x18`-byte object at `x0`, calls `f_700184b3a0` | I |
| `0x700032da70` | copies five fields from source to dest `+0x18` `+0x28` `+0x40` `+0x50` `+0x52` | I |
| `0x700032dab0` | initialises runner record: `+0x24`=0, `+0x29`=`0x409`, calls `f_700032acd0` | I |
| `0x700032db50` | logs runner base change through `f_700032dc54`, updates base | C |
| `0x700032dc54` | formats the runner/base report via sprintf (`ON %s`, `BETWEEN %s and %s`, `(FREE BASE)`) after te... | C |
| `0x700032de50` | runner state update calling `f_7001678648`, `f_7001657330`, `f_70001b1f50` | I |
| `0x700032e0f0` | computes float delta, compares against zero, calls `f_7000348b04` | I |
| `0x700032e36c` | largest routine here: 904 ops, calls `f_700032e0f0` and `f_7000329c24` | I |
| `0x700032f158` | switches on `f_7001662598` result up to 5 cases | I |
| `0x700032f250` | checks kind `0x58` in masked `+0x148` field | I |
| `0x700032f2ec` | reads float `+0x30`, calls `f_700033a5c0` with 5 | I |
| `0x700032f364` | table lookup by id `0x8ba3`, returns `x1-0x58` or 0 | I |
| `0x700032f3a8` | runner record compare and update calling `f_700032b640` | I |
| `0x700032f550` | looks up object`+0xa60` -> `+0x1730` then calls `f_7000185174` | I |
| `0x700032f660` | reads `+0x8` -> `+0x70` handle, calls `f_70013f82b8` and `f_7000217a30` | I |
| `0x700032f780` | tests `+0x300` against `0x46` after `f_70016703f0` | I |
| `0x700032f800` | runner action: `f_700032acd0` then `f_700032b910` | I |
| `0x700032fa50` | reads `+0x70` then calls `f_700032acd0` and `f_70018c1870` | I |
| `0x700032fb50` | loops `x1`-1 entries subtracting floats | I |
| `0x700032fd94` | the 8427-line runner decision machine: emits the foul decision and foul-ball command log lines, c... | C |
| `0x7000333f54` | initialises a `0x94c`-byte structure, calls `f_7000574c40` | I |
| `0x700033416c` | helper of the runner decision machine: resolves `x0`->`+0x0` via `f_7000329c24`, reads `+0xa0`, then zero... | I |
| `0x7000334664` | sets `+0x45` and `+0x4b` flags, derives `+0x4d` from `+0x5b0` table | I |
| `0x7000334698` | runner event handler ending in `f_70000bb414` with `0x2b` | I |
| `0x7000334920` | resolves component through vtable `+0x808`, compares id with 0 | I |
| `0x70003349b0` | tests byte `+0xb` in range `0x2b`..`0x2d` via vtable `+0x808` | I |
| `0x7000334a30` | returns `+0x10` of type-6 record, then `f_700146f0f8` | I |
| `0x7000334a70` | finds type-6 record and copies its `+0x10` field | I |
| `0x7000334b10` | compares `f_7000329fb8` result with argument when `f_700032bb38` holds | I |
| `0x7000334be0` | tails `f_7000329c54` on member`+0x0` when non-null | I |
| `0x7000334c00` | returns `+0x10` of type-6 record, then `f_7001469620` | I |
| `0x7000334c40` | tests descriptor kinds `0x1c` at `+0x10` and `+0x11` | I |
| `0x7000334d98` | table lookup by `0x8ba3` threshold, returns `x1+0x58` | I |
| `0x7000334de0` | when byte `+0x24` == 0xb decrements `+0x1c`, calls `f_700032f550` | I |
| `0x7000334ee8` | large runner update starting from the `+0x6a8` table | I |
| `0x70003353fc` | resets record `+0x20`..`+0x27` and copies byte to `+0x4e` | I |
| `0x7000335464` | if `f_70000aa6c0` holds, walks list at `+0x50` | I |
| `0x7000335568` | builds temporaries, runs `f_700033c8b8` and `f_700033a700` | I |
| `0x7000335660` | aggregate update calling `f_7000335464` then `f_70000a7770` | I |
| `0x7000335798` | conditionally runs `f_70000a7770` and `f_70001c69f8` | I |
| `0x7000335874` | iterates entries then calls `f_70001c2384` via `+0xa60` | I |
| `0x7000335a24` | logs a base description via sprintf (`BETWEEN %s and %s` / `ON %s`) after range-checking the base... | C |
| `0x7000335b04` | steal timing routine: rolls the steal attempt success/timing, logs the `STEAL`-`JUMPTIMING` line,... | C |
| `0x700033602c` | runner-overtaking notification: compares the base at `+0x10` with `x20` and calls `f_70001c2384` on the... | C |
| `0x7000336220` | dispatches on `+0x700` kind `0x1a` with bitmask table | I |
| `0x7000336378` | runner loop comparing index `+0x1c` with bound `x23` | I |
| `0x7000336750` | builds record at `+0x818`, tails `f_70000bf090` | I |
| `0x7000336850` | copies and compares runner record, returns bool | I |
| `0x7000336990` | 329-line runner sub-state dispatch calling `f_700166a640` | I |
| `0x7000336e00` | guarded node-list build via `f_70003488c8` helpers | I |
| `0x7000336f80` | largest inner routine: 575 ops, calls `f_70000c1890` and `f_7001657330` | I |
| `0x70003378ec` | mid-size runner state machine calling `f_7000337cd0` | I |
| `0x7000337cd0` | clears flags `+0x4c` and `+0x45` based on byte `+0x52` | I |
| `0x7000337d70` | formats a base description via sprintf and clears the byte at `+0x4c` when the base lookup succeeded | C |
| `0x7000338208` | table lookup by `0x8ba3` then stores two args at result | I |
| `0x700033824c` | setter: stores `x1` and `x2` into the two 64-bit words at `+0x0` and `+0x8` | I |
| `0x7000338254` | long state update keyed on member`+0x700` | I |
| `0x7000338260` | update routine: reads the `+0x700` record off its object, calls `f_70002310a4` on its first word, the... | I |
| `0x70003385b4` | resolves record via `f_7000329c30`, tails `f_700032db50` | I |
| `0x70003386e0` | prints `BETWEEN` range check through `f_7000337d70` | C |
| `0x70003387f0` | runner state dispatcher calling `f_70003386e0` and `f_70003378ec` | I |
| `0x7000338b38` | searches `0x58`-stride array for value, returns slot 3 | I |
| `0x7000338bb0` | initialises `0x164`-byte record, calls `f_70005e6830` | I |
| `0x7000338f88` | initialises record: `+0x24`=0, `+0x29`=`0x409`, `+0x168`=`0x2ed` | I |
| `0x7000339078` | sends opcodes `0x3e`, `0x41`, tails `f_70005e69d0` with `0x3a` | I |
| `0x70003392b4` | pops last `0x58`-byte entry: decrements count `+0x160` | I |
| `0x700033931c` | returns last entry by count`+0x160` times `0x58`, or 0 | I |
| `0x7000339338` | computes array element at index*`0x58`, 31 callers | I |
| `0x7000339344` | resolves record via `f_7000329c30` then compares with `x1` | I |
| `0x700033940c` | same lookup over type-1 record with argument | I |
| `0x70003394d4` | searches `0x58`-stride array for value, returns slot 3 | I |
| `0x700033954c` | matches value in first two `0x58` slots, returns 2 or 3 | I |
| `0x70003395a4` | large runner routine reading `+0x148`, 467 more ops | I |
| `0x7000339d80` | resolves via vtable `+0x808`, tests byte `+0xf` == `0x5d` | I |
| `0x7000339df0` | resolves component via `+0x808` and compares its id | I |
| `0x7000339e50` | resolves component via `+0x808` and compares a field | I |
| `0x7000339ec0` | resolves component by vtable `+0x808` and compares a field | I |
| `0x7000339f80` | computes interpolated value from `+0x190` via `f_7000217a30` | I |
| `0x7000339ff0` | on kind 1 calls `f_700144cba0` with tag 0xe | I |
| `0x700033a150` | resolves component via `+0x808` and compares its id | I |
| `0x700033a1e0` | dispatch on kind `+0x8` using payload `+0x10` | I |
| `0x700033a340` | returns `+0x10` of type-6 record, then `f_7001469620` | I |
| `0x700033a378` | replaces pointer `+0x0` and frees old via `f_700033a424` | I |
| `0x700033a424` | destroys nested container at `+0x220` and `+0x200` | I |
| `0x700033a5c0` | reads float table `+0x670` at index `x0`, adds constant | I |
| `0x700033a5f0` | compares float with 3.0, returns 0 or a clamp code | I |
| `0x700033a6b0` | maps value to 0 or 1 by compare against 1 | I |
| `0x700033a6d0` | adds 1 then halves the value preserving sign | I |
| `0x700033a6f0` | tests (`x0`-1) against mask `0xfffffff9`, returns bool | I |
| `0x700033a700` | virtual call on `+0x28` then `f_700033a80c` and `f_700033ab30` | I |
| `0x700033a80c` | iterates collection through `f_700033ae94` | I |
| `0x700033a9d8` | virtual call vtable`+0x10` then tests `+0x1c0`, returns 0xc | I |
| `0x700033ab30` | walks container at `+0x80` with four helper calls | I |
| `0x700033ae94` | virtual call vtable`+0x10` then processes returned collection | I |
| `0x700033b110` | virtual call vtable`+0x108` on member `+0x20` | I |
| `0x700033b204` | virtual call vtable`+0xb0` on member `+0x20` | I |
| `0x700033b318` | virtual call on `+0x28` then tests `+0xc8` member | I |
| `0x700033b4c0` | virtual call vtable`+0x50` then long processing | I |
| `0x700033b770` | virtual call on `+0x30` then walks `+0x38` | I |
| `0x700033bb04` | empty virtual, vtable `0x700217a480` slot 0 of 3: 5 lines, prologue and return only | I |
| `0x700033bb08` | big constructor: memset `0x150` then fills via `f_700033e974` | I |
| `0x700033c800` | computes element at index*`0x30` and tails `f_700033f130` | I |
| `0x700033c8b0` | tail-calls `f_700032a218` on the object at `x0+0x10` (vtable `0x700217b3d8` slot 0) | I |
| `0x700033c8b8` | plain thunk: tail-calls `f_700033f130` with the registers untouched | I |
| `0x700033c8c8` | clears pointer `+0x0` and frees the old value | I |
| `0x700033c964` | tails `f_700033bb08` on member`+0x0` | I |
| `0x700033c96c` | destructor, vtable `0x700217a480` slot 1: 4-byte tail jump to operator delete | C |
| `0x700033c970` | predicate, vtable `0x700217a480` slot 2: returns bit 3 of the byte at `+0xd` of `x1`->`+0x0` | I |
| `0x700033c980` | destructor, vtable `0x700217a4a8` slot 1: tail jump to operator delete | C |
| `0x700033c984` | predicate, vtable `0x700217a4a8` slot 2: returns bit 2 of the byte at `+0xd` of `x1`->`+0x0` | I |
| `0x700033c994` | destructor, vtable `0x700217a4d0` slot 1: tail jump to operator delete | C |
| `0x700033c998` | predicate: sign-extends the byte at `+0x0`, compares it with the byte behind `+0x7d0` and returns a 0... | I |
| `0x700033ca20` | destructor, vtable `0x700217a4f8` slot 1: 4-byte body, tail to operator delete | C |
| `0x700033ca24` | predicate, vtable `0x700217a4f8` slot 2: returns bit 0 of the byte at `+0x5` of `x1`->`+0x0` | I |
| `0x700033ca34` | destructor, vtable `0x700217a520` slot 1: tail to operator delete | C |
| `0x700033ca38` | predicate: returns the sign-extended `+0x0` byte when it is not greater than the `+0x7d0` byte, else 0 | I |
| `0x700033cac8` | destructor, vtable `0x700217a548` slot 1: 4-byte tail to operator delete | C |
| `0x700033cacc` | predicate: returns bit 0 of the sign-extended `+0x0` byte after the `+0x7d0` comparison | I |
| `0x700033cb64` | destructor, vtable `0x700217a570` slot 1: tail to operator delete | C |
| `0x700033cb68` | predicate, vtable `0x700217a570` slot 2: returns bit 1 of the byte at `+0x5` of `x1`->`+0x0` | I |
| `0x700033cb78` | destructor, vtable `0x700217a598` slot 1: tail to operator delete | C |
| `0x700033cb7c` | predicate, vtable `0x700217a598` slot 2: returns bit 2 of the byte at `+0x9` of `x1`->`+0x0` | I |
| `0x700033cb8c` | destructor, vtable `0x700217a5c0` slot 1: tail to operator delete | C |
| `0x700033cb90` | predicate, vtable `0x700217a5c0` slot 2: returns bit 2 of the byte at `+0xd` of `x1`->`+0x0` | I |
| `0x700033cba0` | destructor, vtable `0x700217a5e8` slot 1: tail to operator delete | C |
| `0x700033cba4` | predicate, vtable `0x700217a5e8` slot 2: returns bit 3 of the byte at `+0x9` of `x1`->`+0x0` | I |
| `0x700033cbb4` | destructor, vtable `0x700217a610` slot 1: 4-byte tail to operator delete | C |
| `0x700033cbb8` | predicate, vtable `0x700217a610` slot 2: returns bit 5 of the byte at `+0x5` of `x1`->`+0x0` | I |
| `0x700033cbc8` | destructor, vtable `0x700217a638` slot 1: tail to operator delete | C |
| `0x700033cbcc` | predicate, vtable `0x700217a638` slot 2: returns bit 4 of the byte at `+0x5` of `x1`->`+0x0` | I |
| `0x700033cbdc` | destructor, vtable `0x700217a660` slot 1: tail to operator delete | C |
| `0x700033cbe0` | getter, vtable `0x700217a660` slot 2: returns bits 7 and up of the byte at `+0x5` (mask `0x1ffffff`) | I |
| `0x700033cbf0` | destructor, vtable `0x700217a688` slot 1: 4-byte tail to operator delete | C |
| `0x700033cbf4` | predicate, vtable `0x700217a688` slot 2: returns bit 6 of the byte at `+0x5` of `x1`->`+0x0` | I |
| `0x700033cc04` | destructor, vtable `0x700217a6b0` slot 1: tail to operator delete | C |
| `0x700033cc08` | predicate: bit 5 of `+0x4` short-circuits to 1, else compares the float at `+0x14` with the one at +0... | I |
| `0x700033cc78` | destructor, vtable `0x700217a6d8` slot 1: tail to operator delete | C |
| `0x700033cc7c` | predicate: bit 4 of `+0x4` gate, then a float compare of `+0x14`; returns 1 when the compare is not p... | I |
| `0x700033ccec` | destructor, vtable `0x700217a700` slot 1: 4-byte tail to operator delete | C |
| `0x700033ccf0` | predicate: bit 7 of `+0x4` short-circuits to 1, else the `+0x14` float against `+0x250`'s float | I |
| `0x700033cd60` | destructor, vtable `0x700217a728` slot 1: tail to operator delete | C |
| `0x700033cd64` | predicate: bit 6 of `+0x4` gate, then a float compare plus an integer compare with 4 | I |
| `0x700033ce34` | destructor, vtable `0x700217a750` slot 1: tail to operator delete | C |
| `0x700033ce38` | predicate: compares the float at `+0x1c` against 0.598f (`0x3f190000`) and returns the record or 0 | I |
| `0x700033cea4` | destructor, vtable `0x700217a778` slot 1: tail to operator delete | C |
| `0x700033cea8` | predicate: returns 0 when the float at `+0x1c` is below 0.598f, else reads `+0x18` and compares | I |
| `0x700033cf20` | destructor, vtable `0x700217a7a0` slot 1: 4-byte tail to operator delete | C |
| `0x700033cf24` | predicate: 0.598f threshold on `+0x1c`, then returns bit 1 of a combined flag (`x8` / 4) | I |
| `0x700033cfc8` | destructor, vtable `0x700217a7c8` slot 1: tail to operator delete | C |
| `0x700033cfcc` | predicate: same 0.598f threshold on `+0x1c`, returns bit 0 of the combined flag | I |
| `0x700033d070` | destructor, vtable `0x700217a7f0` slot 1: 4-byte tail to operator delete | C |
| `0x700033d074` | thunk: tail-calls `f_7000340554` with the record at `x1`->`+0x0` and `x2` = 1 | I |
| `0x700033d080` | destructor, vtable `0x700217a818` slot 1: tail to operator delete | C |
| `0x700033d084` | thunk: tail-calls `f_7000340554` with the record at `x1`->`+0x0` and `x2` = 0 | I |
| `0x700033d090` | destructor, vtable `0x700217a840` slot 1: tail to operator delete | C |
| `0x700033d094` | predicate, 82 lines: sign-extends the `+0x0` byte and compares it with the `+0x7d0` global byte, then... | I |
| `0x700033d1a8` | destructor, vtable `0x700217a868` slot 1: tail to operator delete | C |
| `0x700033d1ac` | predicate: gates on the `+0x5b0` word being `0x13` or 0x6, then compares the floats at `+0x10` and `+0x14` | I |
| `0x700033d274` | destructor, vtable `0x700217a890` slot 1: tail to operator delete | C |
| `0x700033d278` | predicate, vtable `0x700217a890` slot 2: same `+0x5b0` gate (`0x13`/0x6) and `+0x10`/`+0x14` float compare... | I |
| `0x700033d340` | destructor, vtable `0x700217a8b8` slot 1: 4-byte tail to operator delete | C |
| `0x700033d344` | predicate: `+0x5b0` gate and `+0x10`/`+0x14` float tests, 66 lines; the shown tail returns 0 | I |
| `0x700033d420` | destructor, vtable `0x700217a8e0` slot 1: tail to operator delete | C |
| `0x700033d424` | thunk: gated by bit 1 of `+0xe`, tail-dispatches through vtable `+0x90` on the object at `x1+0x8` | I |
| `0x700033d448` | destructor, vtable `0x700217a908` slot 1: tail to operator delete | C |
| `0x700033d44c` | predicate, vtable `0x700217a908` slot 2: returns 1 when the float at `+0x3c` is not below 1.0f | I |
| `0x700033d464` | destructor, vtable `0x700217a930` slot 1: tail to operator delete | C |
| `0x700033d468` | float test on `+0x3c` against 1.0f, vtable `0x700217a930` slot 2: returns 1 when the compare is not less | I |
| `0x700033d480` | destructor, vtable `0x700217a958` slot 1: 4-byte tail to operator delete | C |
| `0x700033d484` | predicate, vtable `0x700217a958` slot 2: returns bit 1 of the byte at `+0xd` of `x1`->`+0x0` | I |
| `0x700033d494` | destructor, vtable `0x700217a980` slot 1: tail to operator delete | C |
| `0x700033d498` | predicate, vtable `0x700217a980` slot 2: returns 1 when the float at `+0x38` is not below 1.0f | I |
| `0x700033d4b0` | destructor, vtable `0x700217a9a8` slot 1: 4-byte tail to operator delete | C |
| `0x700033d4b4` | predicate, vtable `0x700217a9a8` slot 2: returns bit 1 of the byte at `+0xc` of `x1`->`+0x0` | I |
| `0x700033d4c4` | destructor, vtable `0x700217a9d0` slot 1: tail to operator delete | C |
| `0x700033d4c8` | predicate: bit 2 of `+0x9` gate, 0.598f threshold on `+0x1c`, then returns the record or 0 | I |
| `0x700033d544` | destructor, vtable `0x700217a9f8` slot 1: tail to operator delete | C |
| `0x700033d548` | predicate: requires bit 2 of `+0x9`, then the 0.598f compare on `+0x1c`; 41 lines | I |
| `0x700033d5c8` | destructor, vtable `0x700217aa20` slot 1: 4-byte tail to operator delete | C |
| `0x700033d5cc` | predicate: bit 2 of `+0x9` gate then the 0.598f threshold on `+0x1c`; returns bit 1 | I |
| `0x700033d680` | destructor, vtable `0x700217aa48` slot 1: tail to operator delete | C |
| `0x700033d684` | predicate: bit 2 of `+0x9` gate then the 0.598f threshold; returns bit 0 of the flag | I |
| `0x700033d738` | destructor, vtable `0x700217aa70` slot 1: tail to operator delete | C |
| `0x700033d73c` | predicate: bit 0 of `+0x9` gate, then bit 5 of the byte at `+0x5` | I |
| `0x700033d75c` | destructor, vtable `0x700217aa98` slot 1: tail to operator delete | C |
| `0x700033d760` | predicate: bit 0 of `+0x9` gate, then bit 4 of the byte at `+0x5` | I |
| `0x700033d780` | destructor, vtable `0x700217aac0` slot 1: 4-byte tail to operator delete | C |
| `0x700033d784` | predicate: bit 0 of `+0x9` gate, then bits 7 and up of `+0x5` as a `0x1ffffff` mask | I |
| `0x700033d7a4` | destructor, vtable `0x700217aae8` slot 1: tail to operator delete | C |
| `0x700033d7a8` | predicate: bit 0 of `+0x9` gate, then bit 6 of the byte at `+0x5` | I |
| `0x700033d7c8` | destructor, vtable `0x700217ab10` slot 1: tail to operator delete | C |
| `0x700033d7cc` | virtual slot 2: atan2f angle then `f_70003406a0` | C |
| `0x700033d8cc` | destructor, vtable `0x700217ab38` slot 1: tail to operator delete; its sibling slot 2 does atan2f t... | C |
| `0x700033d8d0` | virtual call vtable`+0xb8`, atan2f, then `f_70003406a0` | C |
| `0x700033da14` | destructor, vtable `0x700217ab60` slot 1: 4-byte tail to operator delete | C |
| `0x700033da18` | wrapper: calls `f_700034101c` and returns 1 when it returns 1, else 0 | I |
| `0x700033da34` | destructor, vtable `0x700217ab88` slot 1: tail to operator delete; sibling slot 2 is atan2f with a... | C |
| `0x700033da38` | atan2f with 0.6 constant then `f_70003406a0` | C |
| `0x700033db50` | destructor, vtable `0x700217abb0` slot 1: tail to operator delete; sibling slot 2 tests that float... | C |
| `0x700033db54` | reads float `+0x14`, returns value when it equals 1 | I |
| `0x700033dbf0` | destructor, vtable `0x700217abd8` slot 1: tail to operator delete; sibling slot 2 tests that float... | C |
| `0x700033dbf4` | reads float `+0x14`, returns value when it equals 2 | I |
| `0x700033dc90` | destructor, vtable `0x700217ac00` slot 1: tail to operator delete; sibling slot 2 tests that float... | C |
| `0x700033dc94` | reads float `+0x14`, returns value when it equals 3 | I |
| `0x700033dd30` | destructor, vtable `0x700217ac28` slot 1: 4-byte tail to operator delete | C |
| `0x700033dd34` | reads `+0x14` then long tail returning a masked bit | I |
| `0x700033ddd0` | destructor, vtable `0x700217ac50` slot 1: tail to operator delete | C |
| `0x700033ddd4` | predicate, vtable `0x700217ac50` slot 2: returns bit 4 of the byte at `+0x5` of `x1`->`+0x0` | I |
| `0x700033dde4` | destructor, vtable `0x700217ac78` slot 1: tail to operator delete | C |
| `0x700033dde8` | predicate, vtable `0x700217ac78` slot 2: returns bit 5 of the byte at `+0x5` of `x1`->`+0x0` | I |
| `0x700033ddf8` | destructor, vtable `0x700217aca0` slot 1: 4-byte tail to operator delete | C |
| `0x700033ddfc` | predicate: bit 4 of `+0x5` gate, then tail-calls `f_700023103c` on the record + `0x5b0` | I |
| `0x700033de1c` | destructor, vtable `0x700217acc8` slot 1: tail to operator delete | C |
| `0x700033de20` | predicate: two virtual calls (vtable `+0x10` on `x1+0x10`, then on `x1+0x8`); returns 1 only if both an... | I |
| `0x700033de80` | destructor, vtable `0x700217acf0` slot 1: tail to operator delete | C |
| `0x700033de84` | vtable `0x700217acf0` slot 2 twin of `0x700033de20`: virtual `+0x10` twice and ANDs the two answers | I |
| `0x700033dee4` | destructor, vtable `0x700217ad18` slot 1: 4-byte tail to operator delete | C |
| `0x700033dee8` | vtable `0x700217ad18` slot 2: two virtual `+0x10` calls, returns 1 only when both are truthy | I |
| `0x700033df48` | destructor, vtable `0x700217ad40` slot 1: tail to operator delete | C |
| `0x700033df4c` | predicate: signed `+0x0` byte against the `+0x7d0` global byte; returns 1 when the compare is not neg... | I |
| `0x700033dfc4` | destructor, vtable `0x700217ad68` slot 1: tail to operator delete | C |
| `0x700033dfc8` | reads the word at `+0x5d0` of the `x1+0x8` object after a virtual call through `+0x50` | I |
| `0x700033e03c` | destructor, vtable `0x700217ad90` slot 1: 4-byte tail to operator delete | C |
| `0x700033e040` | 45-line variant: virtual `+0x50` on `x1+0x8`, then reads `+0x5d0` and returns a value from that record | I |
| `0x700033e0d4` | destructor, vtable `0x700217adb8` slot 1: tail to operator delete | C |
| `0x700033e0d8` | getter, vtable `0x700217adb8` slot 2: returns bit 3 of the byte at `+0x850+0x9` | I |
| `0x700033e0ec` | destructor, vtable `0x700217ade0` slot 1: tail to operator delete | C |
| `0x700033e0f0` | const virtual, vtable `0x700217ade0` slot 2: returns 0 | I |
| `0x700033e0f8` | destructor, vtable `0x700217ae08` slot 1: 4-byte tail to operator delete | C |
| `0x700033e0fc` | second const-0 virtual, vtable `0x700217ae08` slot 2: 7 lines, `x0` = 0 | I |
| `0x700033e104` | destructor, vtable `0x700217ae30` slot 1: tail to operator delete | C |
| `0x700033e108` | predicate: returns 1 when the word at `+0x5d0` equals 4 | I |
| `0x700033e120` | destructor, vtable `0x700217ae58` slot 1: 4-byte tail to operator delete | C |
| `0x700033e124` | predicate: returns 1 when the word at `+0x5d0` equals 3 | I |
| `0x700033e13c` | destructor, vtable `0x700217ae80` slot 1: tail to operator delete | C |
| `0x700033e140` | predicate: returns 1 when the word at `+0x5d0` equals 2 | I |
| `0x700033e158` | destructor, vtable `0x700217aea8` slot 1: tail to operator delete | C |
| `0x700033e15c` | predicate: returns 1 when the word at `+0x5d0` equals 1 | I |
| `0x700033e174` | destructor, vtable `0x700217aed0` slot 1: 4-byte tail to operator delete | C |
| `0x700033e178` | calls virtual `+0xb8`, compares the result with 3, then returns bit 2 of the `+0xf18` record's byte | I |
| `0x700033e1f4` | destructor, vtable `0x700217aef8` slot 1: tail to operator delete | C |
| `0x700033e1f8` | same `+0xf18` / virtual `+0xb8` / vs-3 pattern, vtable `0x700217aef8` slot 2: returns bit 6 | I |
| `0x700033e274` | destructor, vtable `0x700217af20` slot 1: 4-byte tail to operator delete | C |
| `0x700033e278` | `+0xf18` record after a virtual `+0xb8` call compared with 3; returns bit 0 (vtable `0x700217af20` slot 2) | I |
| `0x700033e2f4` | destructor, vtable `0x700217af48` slot 1: tail to operator delete | C |
| `0x700033e2f8` | `+0xf18` / `+0xb8` / vs-3 predicate returning bit 1, vtable `0x700217af48` slot 2 | I |
| `0x700033e374` | destructor, vtable `0x700217af70` slot 1: 4-byte tail to operator delete | C |
| `0x700033e378` | twin of `0x700033e178` in vtable `0x700217af70`: virtual `+0xb8`, compare with 3, returns bit 2 | I |
| `0x700033e3f4` | destructor, vtable `0x700217af98` slot 1: tail to operator delete | C |
| `0x700033e3f8` | `+0xf18` / `+0xb8` / vs-3 predicate returning bit 3, vtable `0x700217af98` slot 2 | I |
| `0x700033e474` | destructor, vtable `0x700217afc0` slot 1: 4-byte tail to operator delete | C |
| `0x700033e478` | `+0xf18` / `+0xb8` / vs-3 predicate returning bit 4, vtable `0x700217afc0` slot 2 | I |
| `0x700033e4f4` | destructor, vtable `0x700217afe8` slot 1: tail to operator delete | C |
| `0x700033e4f8` | `+0xf18` / `+0xb8` / vs-3 predicate returning bit 5, vtable `0x700217afe8` slot 2 | I |
| `0x700033e574` | destructor, vtable `0x700217b010` slot 1: tail to operator delete | C |
| `0x700033e578` | `+0xf18` / `+0xb8` / vs-3 predicate, vtable `0x700217b010` slot 2: returns bit 6 of the flag byte | I |
| `0x700033e5f4` | destructor, vtable `0x700217b038` slot 1: 4-byte tail to operator delete | C |
| `0x700033e5f8` | `+0xf18` / `+0xb8` / vs-3 predicate, vtable `0x700217b038` slot 2: returns bits 7 and up (mask `0x1ffffff`) | I |
| `0x700033e674` | destructor, vtable `0x700217b060` slot 1: tail to operator delete | C |
| `0x700033e678` | `+0xf18` / `+0xb8` / vs-3 predicate, vtable `0x700217b060` slot 2: returns bit 0 | I |
| `0x700033e6f4` | destructor, vtable `0x700217b088` slot 1: 4-byte tail to operator delete | C |
| `0x700033e6f8` | calls the vtable `+0xb8` method of the object at `x1+0x8`, compares the result with 3, returns bit 1... | I |
| `0x700033e774` | deleting thunk, vtable `0x700217b0b0` slot 1: the whole body is a tail call to operator delete | C |
| `0x700033e778` | calls the vtable `+0xb8` method of `x1+0x8`, compares with 3, returns bit 2 of the mask | I |
| `0x700033e7f4` | deleting thunk, vtable `0x700217b0d8` slot 1: frees through operator delete | C |
| `0x700033e7f8` | calls the vtable `+0xb8` method of `x1+0x8`, compares with 3, returns bit 3 of the mask | I |
| `0x700033e874` | deleting thunk, vtable `0x700217b100` slot 1: frees through operator delete | C |
| `0x700033e878` | calls the vtable `+0xb8` method of `x1+0x8`, compares with 3, returns bit 4 of the mask | I |
| `0x700033e8f4` | deleting thunk, vtable `0x700217b128` slot 1: frees through operator delete | C |
| `0x700033e8f8` | calls the vtable `+0xb8` method of `x1+0x8`, compares with 3, returns bit 5 of the mask | I |
| `0x700033e974` | compares and relinks two nodes at `+0x20`, frees | I |
| `0x700033eab0` | deleting thunk, vtable `0x700217b150` slot 1: frees through operator delete | C |
| `0x700033eab4` | allocates `0x10`, forwards `+0x150+0x50` to `f_7000d20c64` | I |
| `0x700033eae8` | writes the address of member `+0x150` into `x1+0x0` and the `+0x8` pointer into `x1+0x8` | I |
| `0x700033eb00` | empty function, 5 lines: 4-byte body with no operations (vtable `0x700217b150` slot 4) | I |
| `0x700033eb04` | deleting thunk, vtable `0x700217b150` slot 5: frees through operator delete | C |
| `0x700033eb08` | tails `f_7000d20c64` with the `+0x50` int of `x0+0x8` as `x1` and key 2 (vtable `0x700217b150` slot 6) | I |
| `0x700033eb28` | deleting thunk, vtable `0x700217b198` slot 5: frees through operator delete | C |
| `0x700033eb2c` | allocates `0x10`, forwards `+0x198+0x50` to `f_7000d20c64` | I |
| `0x700033eb60` | writes the address of member `+0x198` into `x1+0x0` and the `+0x8` pointer into `x1+0x8` | I |
| `0x700033eb78` | empty function, 5 lines: 4-byte body with no operations (vtable `0x700217b198` slot 4) | I |
| `0x700033eb7c` | deleting thunk, vtable `0x700217b198` slot 5: frees through operator delete | C |
| `0x700033eb80` | tails `f_7000d20c64` with the `+0x50` int of `x0+0x8` as `x1` and key 1 (vtable `0x700217b198` slot 6) | I |
| `0x700033eba0` | deleting thunk, vtable `0x700217b1e0` slot 1: frees through operator delete | C |
| `0x700033eba4` | allocates `0x10`, forwards `+0x1e0+0x50` to `f_7000d20c64` | I |
| `0x700033ebd8` | writes the address of member `+0x1e0` into `x1+0x0` and the `+0x8` pointer into `x1+0x8` | I |
| `0x700033ebf0` | empty function, 5 lines: 4-byte body with no operations (vtable `0x700217b1e0` slot 4) | I |
| `0x700033ebf4` | deleting thunk, vtable `0x700217b1e0` slot 5: frees through operator delete | C |
| `0x700033ebf8` | tails `f_7000d20c64` with the `+0x50` int of `x0+0x8` as `x1` and key 2 (vtable `0x700217b1e0` slot 6) | I |
| `0x700033ec18` | deleting thunk, vtable `0x700217b228` slot 1: frees through operator delete | C |
| `0x700033ec1c` | allocates `0x10`, forwards `+0x228+0x50` to `f_7000d20c64` | I |
| `0x700033ec50` | writes the address of member `+0x228` into `x1+0x0` and the `+0x8` pointer into `x1+0x8` | I |
| `0x700033ec68` | empty function, 5 lines: 4-byte body with no operations (vtable `0x700217b228` slot 4) | I |
| `0x700033ec6c` | deleting thunk, vtable `0x700217b228` slot 5: frees through operator delete | C |
| `0x700033ec70` | tails `f_7000d20c64` with the `+0x50` int of `x0+0x8` as `x1` and key 1 (vtable `0x700217b228` slot 6) | I |
| `0x700033ec90` | deleting thunk, vtable `0x700217b270` slot 1: frees the `+0x728` functor through operator delete | C |
| `0x700033ec94` | allocates `0x10`, forwards member `+0x728` to `f_7000d20c64` | I |
| `0x700033ecc8` | writes the address of member `+0x270` into `x1+0x0` and the `+0x8` pointer into `x1+0x8` | I |
| `0x700033ece0` | empty function, 5 lines: 4-byte body with no operations (vtable `0x700217b270` slot 4) | I |
| `0x700033ece4` | deleting thunk, vtable `0x700217b270` slot 5: frees through operator delete | C |
| `0x700033ece8` | loads member `+0x728` of `x0+0x8` and tails `f_7000d20c64` with the `+0x50` int and keys (1, 9) | I |
| `0x700033ed08` | deleting thunk, vtable `0x700217b2b8` slot 1: frees through operator delete | C |
| `0x700033ed0c` | allocates `0x10`, forwards member `+0x728` to `f_7000d20c64` | I |
| `0x700033ed40` | writes the address of member `+0x2b8` into `x1+0x0` and the `+0x8` pointer into `x1+0x8` | I |
| `0x700033ed58` | empty function, 5 lines: 4-byte body with no operations (vtable `0x700217b2b8` slot 4) | I |
| `0x700033ed5c` | deleting thunk, vtable `0x700217b2b8` slot 5: frees through operator delete | C |
| `0x700033ed60` | loads member `+0x728` of `x0+0x8` and tails `f_7000d20c64` with the `+0x50` int and keys (1, 9), slot 6 o... | I |
| `0x700033ed80` | deleting thunk, vtable `0x700217b300` slot 1: frees the `+0x300` functor through operator delete | C |
| `0x700033ed84` | allocates `0x10`-byte object storing pointer to `+0x300` | I |
| `0x700033eda8` | setter: stores the address of the `+0x300` member into the out pointer `x1` | I |
| `0x700033edb8` | empty function, 5 lines: 4-byte body with no operations (vtable `0x700217b300` slot 4) | I |
| `0x700033edbc` | deleting thunk, vtable `0x700217b300` slot 5: frees through operator delete | C |
| `0x700033edc0` | passes the constant `0x295` to `f_70005e6b40` and returns, with no other work | I |
| `0x700033edec` | deleting thunk, vtable `0x700217b348` slot 1: frees the `+0x348` functor through operator delete | C |
| `0x700033edf0` | allocates `0x10`-byte object storing pointer to `+0x348` | I |
| `0x700033ee14` | setter: stores the address of the `+0x348` member into the out pointer `x1` | I |
| `0x700033ee24` | empty function, 5 lines: 4-byte body with no operations (vtable `0x700217b348` slot 4) | I |
| `0x700033ee28` | deleting thunk, vtable `0x700217b348` slot 5: frees through operator delete | C |
| `0x700033ee2c` | passes the constant `0x294` to `f_70005e6b40` and returns, with no other work | I |
| `0x700033ee58` | deleting thunk, vtable `0x700217b390` slot 1: frees the `+0x390` functor through operator delete | C |
| `0x700033ee5c` | allocates `0x10`-byte object storing `+0x390`, calls `f_70005e6b40` | I |
| `0x700033ee80` | setter: stores the address of the `+0x390` member into the out pointer `x1` | I |
| `0x700033ee90` | empty function, 5 lines: 4-byte body with no operations (vtable `0x700217b390` slot 4) | I |
| `0x700033ee94` | deleting thunk, vtable `0x700217b390` slot 5: frees through operator delete | C |
| `0x700033ee98` | passes the constant `0x296` to `f_70005e6b40` and returns, with no other work | I |
| `0x700033eec4` | compares node `+0x20` then dispatches virtual `+0x18` | I |
| `0x700033f130` | big builder: allocates and fills from the `+0xf38` table | I |
| `0x700033f23c` | forwards the child pointer at `x0+0x10` to `f_700032d300` (tail call) | I |
| `0x700033f244` | predicate: tests `f_70000a7360` then `f_70000a7720`, runs `f_700032a000`/`f_7000a5abd0` work and returns... | I |
| `0x700033f368` | returns 1 when `f_700032acd0` reports false, else tails `f_700032ad0c` on the `x19+0x10` object | I |
| `0x700033f3a4` | forwards the child pointer at `x0+0x10` to `f_700032ad0c` (tail call) | I |
| `0x700033f3ac` | calls `f_7000329ebc` on the `+0x10` child; returns 0 on true, else 0/1 from a float compare | I |
| `0x700033f410` | tests the int at `+0x700` against `0x18` with a 1<<n mask and returns 0 or 1 | I |
| `0x700033f454` | runs the `+0x700` bit`-0x18` mask test, calls `f_700023103c` with the result and returns 0 | I |
| `0x700033f4d0` | passes the int at `+0x700` to `f_70001c6ae4`; returns 1 when that reports false, else a `CC_EQ` result | I |
| `0x700033f520` | slot 9 worker: gates on `f_700032acd0`/`f_7000329fc8` over the `+0x10` object, then calls `f_700032a3ac`... | I |
| `0x700033f6d8` | indexes the `+0x3420` table by `f_7000329fc8`'s result and compares the entry with the `+0x10` pointer | I |
| `0x700033f71c` | compares the `+0x3458` entry behind the `+0xa60` pointer with the object's `+0x10` word | I |
| `0x700033f73c` | returns whether the byte at `+0x25` of the object at `x0+0x8` equals 0xc | I |
| `0x700033f750` | getter: returns the byte at `+0x4b` of the object at `x0+0x8` | I |
| `0x700033f760` | slot 14: subtracts 1 from `f_7000329c54`(`x0+0x10`), compares with 3, then calls `f_70000c2edc`/f_70000... | I |
| `0x700033f8e0` | slot 15: dispatches vtable `+0x70`, then reads `+0x660` and calls `f_70000c1230`/`f_7000329fb8` | I |
| `0x700033f9c0` | slot 16: same vtable `+0x70` dispatch and `+0x660` read as its neighbour, own exit label L_700033fa68 | I |
| `0x700033faa0` | slot 17: vtable `+0x70` dispatch then `+0x660` read, calling `f_7000329c54`, `f_7000329fc8` and `f_70000c1230` | I |
| `0x700033fb84` | forwards the child pointer at `x0+0x10` to `f_700032a7e4` (tail call) | I |
| `0x700033fb8c` | forwards the child pointer at `x0+0x10` to `f_700032b640` (tail call) | I |
| `0x700033fb94` | returns 0 when `f_700032b640` is true, else 0/1 from a `CC_LE` compare on the same child | I |
| `0x700033fbdc` | getter: returns the int at `+0x1c` of the object at `x0+0x8` | I |
| `0x700033fbe8` | forwards the child pointer at `x0+0x10` to `f_7000329c4c` (tail call) | I |
| `0x700033fbf0` | getter: returns the int at `+0x10` of the object at `x0+0x8` | I |
| `0x700033fc00` | slot 24: branches on the `+0x24` byte (0xf) and runs `f_700033a5f0`, `f_7000329cc4` and `f_7000de8290` | I |
| `0x700033fde8` | resolves `+0x8` through `f_700032f364`/`f_7000329ecc` and, when that holds, calls `f_700032f3a8` | I |
| `0x700033fe64` | returns 0 when (`x1`-1) > 3, else `f_7000329d18`(`x0+0x10`) multiplied by a float constant | I |
| `0x700033fea8` | slot 27: calls `f_700032a130` and `f_7000329c4c` on the `+0x10`/`+0x718` data, then `f_70013f0260`/`f_70013f`... | I |
| `0x700033ff6c` | slot 28: returns 0 when the int at `+0x14` is below 2, else runs two indirect calls and `f_7000329c4c` | I |

</details>
<details>
<summary><code>0x7000340000</code> to <code>0x700037ffff</code> · 411 functions</summary>

| Address | Role | Tag |
|---|---|---|
| `0x70003400a4` | tests the bytes at `+0x41`/`+0x42`/`+0x43` and logs the "OFF IDFF RATE %f" line through `f_70000c4580` | C |
| `0x7000340138` | slot 30: calls `f_70016703f0`, resolves `+0x8` via `f_700032f364`/`f_7000329ecc` and returns a bool | I |
| `0x70003402a8` | slot 31: gates on `f_700032f364`/`f_7000329ecc` and then tails `f_700032f3a8` on the `+0x8` object | I |
| `0x7000340300` | slot 32: same `+0x8` gate as its sibling but ends in `f_7000329c4c`, returning 0 on the failure path | I |
| `0x700034036c` | slot 33: skips the `f_700032b640` test when the int at `+0x10` is zero, then calls `f_70016703f0`/f_700... | I |
| `0x7000340438` | slot 0 thunk for vtable `0x700217b4f8`: tail call to `f_7000238f30` | I |
| `0x700034043c` | returns whether the int at `+0x172c` behind the `+0xa60` pointer equals 1 | I |
| `0x7000340458` | looks up the `+0x3420` table by the int at `x0+0x10` and returns whether the entry is non-null | I |
| `0x700034047c` | returns whether the `+0x3458` pointer behind the `+0xa60` block is non-null | I |
| `0x7000340498` | slot 4: compares the int at `+0xa8` (behind `x8+0x2d8`) with 0xf and calls `f_70002e2348`/`f_70002eb644` | I |
| `0x7000340538` | forwards the pointer at `+0x58` of the object at `x0+0x8` to `f_70000b72d4` (tail call) | I |
| `0x7000340544` | forwards the pointer at `+0x58` of the object at `x0+0x8` to `f_70000b6098` (tail call) | I |
| `0x7000340550` | slot 7 thunk: tail call to `f_70000a7360` | I |
| `0x7000340554` | tests flag bit 7 of argument then `f_70013417d0` | I |
| `0x70003406a0` | runner base evaluator dispatching to `f_7000340a58` and `f_7000340b30` | I |
| `0x7000340a58` | checks record type 3, combines `f_70014699e0` result | I |
| `0x7000340b30` | loops `x21` times calling `f_70000c2f60` and `f_70000c2edc` | I |
| `0x7000340e9c` | guarded: if `f_700032a7e4` holds compares timing values | I |
| `0x700034101c` | virtual call vtable`+0xb0`, atan2f, then `f_70003406a0` | C |
| `0x70003411c0` | calls `f_7000329bfc` then tails `f_7000329c0c` | I |
| `0x70003411e4` | predicate chain: `f_700032bb20` then `f_700032ae9c` and `f_700032b744` | I |
| `0x7000341274` | checks `f_700032be98`(1) and `f_700032cf44`, returns bool | I |
| `0x7000341318` | walks list at `+0x660` stride `0x70`, calls `f_700034156c` | I |
| `0x70003413e0` | wraps `f_7000341318` as a 0 or 1 verdict | I |
| `0x7000341468` | reads `+0x10` payload of type-6 record, calls `f_700143db54` | I |
| `0x700034156c` | gets object`+0x18` -> `+0x10` then calls `f_7000341814` | I |
| `0x7000341814` | tests `f_7000341900` then `f_700032ae18`, returns verdict | I |
| `0x7000341900` | compares two `f_7000329c30` results, tails `f_700032b100` | I |
| `0x70003419d8` | computes atan2f angle pair, stores result at `+0x28` | C |
| `0x7000341bbc` | initialises `+0x588`-based pointer and stores argument at `+0x8` | I |
| `0x7000341bd4` | slot 2: calls `f_70002e2348` and then tails `f_70002eb644` | I |
| `0x7000341be8` | getter: returns the byte at `+0x25` of the object reached via `+0xa60` -> `+0x31c0` | I |
| `0x7000341c00` | slot 12: forms the `+0x158` base and the `+0xa60`/`+0x3210` pointer, then calls `f_70001c739c` and f_7000... | I |
| `0x7000341c80` | returns whether the int at `+0x180` of the object at `x0+0x8` equals 1 | I |
| `0x7000341c94` | returns whether the int at `+0x180` of the object at `x0+0x8` equals 2 | I |
| `0x7000341ca8` | returns whether the int at `+0x180` of the object at `x0+0x8` equals 3 | I |
| `0x7000341cbc` | slot 18: returns early when `f_70000a7f40` or `f_70000a8190` is true, else reads `+0x818`/`+0xe6d` and ta... | I |
| `0x7000341e00` | slot 19: compares `f_7000303a60`'s result with 1 and calls `f_7000318db8` then `f_70000c38a0` | I |
| `0x7000341e78` | slot 20: builds the `0x448`/`0x2080000` mask, shifts it by the int at `+0x700` against `0x1a` and returns... | I |
| `0x7000341ea0` | returns whether the int at `+0x158` of the `+0x818` object is <= 0 (`CC_LE` test) | I |
| `0x7000341ebc` | slot 8: loads the `+0x148` child of `x0+0x8` and switches on its kind (int `+0x8` == 1) through f_70014... | I |
| `0x7000341fd0` | slot 17: calls `f_7000303a60` and `f_7000318db8`, then `f_70000c2edc`/`f_70000c1230` work (108 lines) | I |
| `0x700034213c` | slot 3: calls `f_70002e2348`, dispatches vtable `+0x60` with `x1`=1, and on the false path calls f_7001... | I |
| `0x70003421c4` | slot 4: dispatches vtable `+0xf8` on the `+0x688` object with `x1`=1 (3 indirect call sites) | I |
| `0x700034223c` | slot 5: after `f_70002e2348` dispatches vtable `+0x48`, else vtable `+0x50`; 10 indirect call sites | I |
| `0x7000342338` | slot 6: requires `+0x300` == 1 and `+0x310` == 2, then tails `f_7000302f58` on the `+0x8` object | I |
| `0x70003423a0` | slot 7: `f_70016703f0` and `f_70002e2348`, then a vtable `+0x60` dispatch, ending in `f_700032b790`/f_700... | I |
| `0x7000342458` | slot 23: returns the `+0x10` word of the `+0x148` child when its kind at `+0x8` is 1, else 0 | I |
| `0x7000342478` | slot 22: tests the `+0x189` byte and then returns the pointer at `+0x1b8` | I |
| `0x7000342494` | slot 26: calls `f_700030390c` and passes its result as `x1` to a tail call of `f_700030f508` | I |
| `0x70003424c0` | slot 27: calls `f_70003171ec`, tests bit `0x1d` of the `+0x700` word, then `f_700021bab4`/`f_700021a568` | I |
| `0x700034256c` | slot 9: gates on `f_70000a7f40`/`f_70000a8190`, calls `f_7000342690`/`f_70003426c0` and returns whether +... | I |
| `0x7000342690` | checks type-1 component then tails `f_7001410d10` | I |
| `0x70003426c0` | checks type-1 component then calls `f_7001410b28` | I |
| `0x70003426e8` | slot 10: calls `f_70003411c0` then `f_70003411e4` and returns its low bit, with `f_7000302de8` also con... | I |
| `0x7000342738` | slot 11: calls `f_70003411c0` and then `f_70003413e0`, returning its low bit | I |
| `0x700034276c` | slot 24: two virtual calls on the `+0xff0` object, then the shared Working ring driver `f_700030e630`... | C |
| `0x7000342820` | loads three floats from `+0xde8` and processes them | I |
| `0x7000342960` | the Working Ring handler behind its own "`Working ring`" string: 407 lines calling the Working Ri... | C |
| `0x7000342f68` | clears the int at `+0x180` of the object at `x0+0x8` | I |
| `0x7000342f74` | sets the `+0x189` byte to 1 and clears the `+0x1b8` pointer | I |
| `0x7000342f88` | calls `f_7000318db8` on the `+0x8` object then `f_70005e6b40` with the code `0x289` | I |
| `0x7000342fc0` | empty function, 5 lines: 4-byte body with no operations (vtable `0x700217b598` slot 0) | I |
| `0x7000342fc4` | deleting thunk, vtable `0x700217b598` slot 1: frees through operator delete | C |
| `0x7000342fc8` | leadoff lean setup: `f_7001443f10` then `f_70001060e4` | I |
| `0x7000343020` | slot 27: virtual `+0x18` call, stores `x19` at `+0xd0` and sets bit `0x40000000` in the `+0x28` flags | I |
| `0x700034305c` | slot 26: maps the int at `+0xd0` onto `0x34`/`0x35`/`0x36`, then calls `f_700146ff90` and `f_70001060e4` | I |
| `0x70003431d0` | vtable slot 17: moves buffer with memmove then `f_700144ce30` | C |
| `0x7000343480` | leadoff lean setup, calls `f_7001443f10` and stores `+0x28` | I |
| `0x70003434d8` | slot 4: when the `+0x18` int is zero it dispatches vtable `+0xd8` on `+0xc8`, then musttail-dispatches... | I |
| `0x70003435cc` | slot 27: virtual `+0x18` call then ORs `0x2000`/`0x40010000` into the `+0x28` flags and stores `x19` | I |
| `0x7000343614` | clears `0x18`-byte object then dispatches on `+0xd0` == 2 | I |
| `0x7000343710` | zeroes a record, allocates through `f_700055a820` and memmoves the clip data (213 lines; sole calle... | C |
| `0x7000343a00` | vector grow: allocates via `f_700055a820`, realloc `f_7000344aec` | I |
| `0x7000343c10` | slot 26: clears bit `0x20000` in the `+0x28` flags, then `f_7000343614`/`f_70018c1360` and `f_70001060e4` | I |
| `0x7000343d2c` | slot 17: 290-line clip dispatcher over the `+0x10` vector of the record at `x1`, with 22 indirect cal... | I |
| `0x7000344134` | constructs the "`Runner Leadoff Ring`": registers it with `f_7001443f10`, clears `+0x100` and allocat... | C |
| `0x70003446b4` | slot 4 thunk for vtable `0x700217b880`: tail call to `f_700144ade0` | I |
| `0x70003446b8` | slot 33: advances the ring index modulo `+0x100`, compares it with `+0x110` and tail-dispatches vtabl... | I |
| `0x7000344738` | virtual call vtable`+0xd8` on `+0x230` then tails `f_7000344918` | I |
| `0x70003448b8` | deleting thunk, vtable `0x700217b6a0` slot 1: the body is a tail call to operator delete | C |
| `0x70003448bc` | deleting thunk, vtable `0x700217b790` slot 1: the body is a tail call to operator delete | C |
| `0x70003448c0` | slot 0: installs the vtable at `+0x870+0x10` and tails `f_7000344918` with `x0+0x230` | I |
| `0x70003448d8` | destructor: resets vtable to `+0x290+0x10`, then frees | I |
| `0x7000344910` | returns the constant 11 (0xb); 8-line body | I |
| `0x7000344918` | releases child at `+0x88` through a virtual call | I |
| `0x7000344aec` | vector error path: reports through `f_700000e650` at `x0+0x4c0`, then tails `f_7000344b00` (3 callers) | C |
| `0x7000344b00` | huge init: memset then fills a `0xc708`-byte structure | I |
| `0x70003455d4` | initialises sub-object at `+0x8`, calls `f_70000bd370` | I |
| `0x70003457d8` | calls `f_70016703f0` then five more helpers across 146 ops | I |
| `0x7000345a94` | calls `f_70005e69d0` for ids `0x4f`, `0x61`, `0x135` | I |
| `0x7000345b10` | attribute-set routine: `f_70000bb41c` then `f_700183c0c8` and helpers | I |
| `0x7000345c90` | sorts with qsort and formats text with snprintf and memmove | C |
| `0x7000346080` | comparator: returns the int at `x0` minus the int at `x1` | I |
| `0x7000346090` | works in the `0xc850` region and calls `f_70003481bc` | I |
| `0x70003461e4` | compares floats at `+0x27f4` and `+0x2918`, returns `x19` or `x20` | I |
| `0x7000346254` | allocates `0xc860` bytes and stores -1.0f at `+0xc068` | I |
| `0x70003462a8` | releases object at `+0x878` via `f_7000345a94` then free | I |
| `0x70003462f0` | AI swing result handler: switches on (`x1` & `0xffff`) in the `0x86`..`0x93` range and logs "... | C |
| `0x7000346c20` | 1496-line arena/minigame setup reading "`arena_submode`", "`minigame_type`" and "`player_ids`" fi... | C |
| `0x70003481bc` | setter: writes `x1`/`x2` at `+0x0`, `x4`/`x5` at `+0x10` and the ints `x3`/`x6` at `+0x20` | I |
| `0x70003481d0` | 159-line report builder that snprintfs a "`NERFED!!!`" line and appends its strlen (caller `0x7000`... | C |
| `0x70003483f4` | writes 3 to *`x2` then picks halfword `+0xd4` or `+0x84` | I |
| `0x7000348744` | reads `+0x2b8`, compares `x20-0x25` with 3, allocates via new | I |
| `0x7000348810` | destructor body: installs vtable `+0x2b8+0x10` and frees the `+0x148` pointer and its array | C |
| `0x7000348884` | destructor: calls `f_7000348810` then frees | I |
| `0x70003488a8` | returns 0 unless the `+0xb0` pointer behind `+0x148` is set, else forwards the int at `+0x40` to f_7001... | I |
| `0x70003488c8` | getter: returns the `+0xb0` pointer of the object at `x0+0x148` (253 callers) | I |
| `0x70003488d4` | loads `+0x148` pointer then tail-forwards to `f_70000ebc10` | I |
| `0x70003488e0` | getter: returns the word at `+0x0` of the object at `x0+0x148` (343 callers) | I |
| `0x70003488ec` | resolves `+0x148` sub-object and tests bit 0 of byte `+0x3a` | I |
| `0x7000348938` | returns `f_70000eb8d0` result only when its first field is nonzero | I |
| `0x7000348960` | returns `f_70000eb9e0` result only when its first field is nonzero | I |
| `0x7000348988` | forwards `x1` to `f_70000ebe90`, defaulting to object`+0x658` | I |
| `0x70003489a4` | resolves `+0x148` sub-object then fills a vector with -1.0f | I |
| `0x7000348a88` | predicate on `LD32[+0x8]` flag, calls `f_7001664f40` and `f_7001667c80` | I |
| `0x7000348b04` | resolves `+0x148` sub-object then reads first pointer at `+0x0` | I |
| `0x7000348bb8` | resolves `+0x148` sub-object, branches on null, sets -1.0f | I |
| `0x7000348c08` | resolves sub-object and fills three vector slots with 0,1,2 | I |
| `0x7000348cf8` | resolves `+0x148` sub-object then calls three helpers | I |
| `0x7000348dd0` | resolves `+0x148` sub-object then calls `f_700135027c` | I |
| `0x7000348ea4` | copies floats at `+0x190`, `+0x194`, `+0x198` into vectors | I |
| `0x7000348f8c` | early-outs when `+0x8` is zero, then compares and returns boolean | I |
| `0x7000348ffc` | reads count `+0x8` and pointer `+0x10` then resolves sub-object | I |
| `0x70003490dc` | returns `+0x10` pointer only when count at `+0x8` is zero | I |
| `0x70003490f4` | tests byte `+0x3a` against the `x10` mask | I |
| `0x7000349140` | reads `+0xbc` field of sub-object and returns 1 | I |
| `0x70003491c4` | reads `+0x8` and `+0x10`, calls `f_70000eb930`, returns 0 | I |
| `0x70003492b4` | reads `+0x8` and `+0x10` then calls `f_70000eb930` | I |
| `0x700034938c` | reads `+0x8` and `+0x10`, calls `f_70000eb930`, returns 1 | I |
| `0x7000349484` | reads `+0x8` and `+0x10` then compares a field, returns 0 or 1 | I |
| `0x700034966c` | reads `+0x8` and `+0x10` then compares, returns 0 or 1 | I |
| `0x700034977c` | tests `LD8[x0+0x34]` and returns 0 or 1 | I |
| `0x70003497ac` | large accessor on `+0x148` sub-object with six helper calls | I |
| `0x7000349a78` | second copy of the `+0xb0` getter behind `+0x148`, used by 21 callers | I |
| `0x7000349a84` | stores `x1` into sub-object field `+0xb0` | I |
| `0x7000349a90` | masks byte `+0x3a` with a zero-or-one result | I |
| `0x7000349ad8` | early-outs on `+0x8`, resolves sub-object, stores result | I |
| `0x7000349b10` | empty function, 5 lines: 4-byte body with no operations (vtable `0x700217b9d0` slot 0) | I |
| `0x7000349b14` | slot 4: on the `f_70000a82f0` gate it asks `f_7001824b74` for `0x15` and tails the front-end substitute... | C |
| `0x7000349b74` | returns the constant 0 (slot 24, `x0` = 0u / 0u) | I |
| `0x7000349b7c` | slot 25: stores `x1` into the int at `+0xd7c+0x624` | I |
| `0x7000349b8c` | slot 2: same `f_70000a82f0` gate and `0x15` request, but calls the pinch-hit path `f_700186df44` and re... | C |
| `0x7000349bec` | slot 3: on the `f_70000a82f0` gate it requests `0x15` through `f_7001824b74` and calls `f_700186f948`, re... | I |
| `0x7000349c54` | slot 17: dispatches vtable `+0x98`, returns 1 on the false path, else tail-dispatches vtable `+0xa0` | I |
| `0x7000349c9c` | slot 18: tail-calls `f_70000c4290` with `x1` = 1 on the object at `+0x660` | I |
| `0x7000349cb0` | slot 19: tail-calls `f_70000c4290` with `x1` = 2 on the object at `+0x660` | I |
| `0x7000349cc4` | slot 20: tail-calls `f_70000c4290` with `x1` = 3 on the object at `+0x660` | I |
| `0x7000349cd8` | slot 8: reads `+0x120` via `f_7000d1cd98`, calls `f_700181c83c` at `+0x998`, then `f_70000c38a0`/`f_700184aca0` | I |
| `0x7000349d70` | tail call to `f_700186ea50` (single caller `0x700106faac`) | I |
| `0x7000349d78` | slot 12: tail-calls `f_70000c4290`(`x1`=1) on `+0x660`, then `f_7000205960`/`f_700028bc64`/`f_700028c62c` | I |
| `0x7000349e1c` | indexes the `+0x6b8` table by (`x1` > 0) and returns the int at `+0x8` of the entry | I |
| `0x7000349e3c` | returns the byte at `+0x6ae` when `x1` == 0, else the byte at `+0xd6f` of the `+0x900` object | I |
| `0x7000349e60` | slot 26: calls `f_7000d1cd78` and `f_7000206094`, then converts the float at `+0x30` to int | I |
| `0x7000349e80` | slot 13: picks a `+0x128` table entry by `x1` and converts the float at `+0x18` to int | I |
| `0x7000349eb8` | slot 10: takes the sign-folded int at `+0x20` behind `+0x818` plus 1, and for `x1` != 0 asks `f_7001824b74` | I |
| `0x7000349f0c` | getter: returns the int at `+0x18` of the `+0x818` object | I |
| `0x7000349f20` | slot 21: calls `f_7000d1cd98` and returns the int at `+0x120` of the result | I |
| `0x7000349f38` | slot 22: calls `f_7000d1cd78` and returns the int at `+0x120` of the result | I |
| `0x7000349f50` | slot 14: for `x1` != -1 dispatches vtable `+0xa8` then returns a byte difference, else takes the `+0xa`... | I |
| `0x7000349fe8` | slot 23: stashes `x1`/`x2` on the stack and calls `f_70005e6b40` with the code `0x2a2` | I |
| `0x700034a020` | deleting thunk, vtable `0x700217b9d0` slot 1: the body is a tail call to operator delete | C |
| `0x700034a024` | returns the constant 1 (8 lines, one trap site) | I |
| `0x700034a030` | slot 36: installs vtable `+0x2c0+0x10` on the `+0xfc0` object, calls `f_700186cee0`, then installs `+0x2`... | I |
| `0x700034a078` | memsets a block and fills fields from `+0x1c` and `-0x14` | C |
| `0x700034a1c0` | reads word at object`+0x700` and calls `f_70002310a4` | I |
| `0x700034a298` | saves and restores field `+0x8` around `f_700055a810` | I |
| `0x700034a314` | tail-calls `f_70001b1f50` with field `+0x8` and `+0xa60` pointer | I |
| `0x700034a330` | large state dispatcher calling six helpers, returns 3 or 0 | I |
| `0x700034a6d8` | reads `+0x6a8` object and field `+0x8`, calls six helpers | I |
| `0x700034a7d0` | giant switch storing a state byte at `x29-0x14` | I |
| `0x700034b100` | requires state `+0x8` == 2, then calls four helpers | I |
| `0x700034b200` | reads field `+0x8` and `+0xa60` base, calls six helpers | I |
| `0x700034b4ac` | large computation storing a result pair at `x19` and `x19`+8 | I |
| `0x700034bba0` | resolves `+0x6a8` sub-object and calls `f_7000185448` | I |
| `0x700034bc70` | uses `+0x6a8` sub-object and field `+0x8`, six helper calls | I |
| `0x700034bd90` | tests field `+0x8` and byte `+0x0`, then calls helpers | I |
| `0x700034c090` | early-out when `+0x8` is zero then six helper calls | I |
| `0x700034c2fc` | ORs a flag with a float comparison result | I |
| `0x700034c4c8` | resolves `+0x6a8` then tail-calls `f_70000b65cc` | I |
| `0x700034c52c` | walks `+0x128` pointers twice then calls `f_70000bfdf8` | I |
| `0x700034c5b0` | large handler resolving `+0x8` with six helper calls | I |
| `0x700034cbdc` | checks byte `+0x50` and field `+0x8`, calls six helpers | I |
| `0x700034cd90` | switches on `LD8[x0+3]` values `0x26`, `0x28`, `0x29` | I |
| `0x700034d018` | 729-op handler over `+0x8` state calling six helpers | I |
| `0x700034da9c` | requires state `+0x8` == 3 then runs a long path | I |
| `0x700034de98` | writes three float results to `x19` and zeroes `+0x8` | I |
| `0x700034e1c8` | tests state-6 <= 2 then stores a result pair | I |
| `0x700034e2b0` | 1713-line `Working`-state handler; uses the `+0x148` getter `f_70003488e0` and `f_70001b2190`/`f_70001b1f50` | C |
| `0x700034fbdc` | indexes a 12-byte table at `+0x718` by computed index | I |
| `0x700034fe68` | reads `+0x6a8` sub-object and calls `f_70003497ac` | I |
| `0x700034ffdc` | resolves `+0x6a8` object and calls six helpers | I |
| `0x7000350314` | resolves `+0x6a8` then calls `f_700021b7d8` and `f_700021a65c` | I |
| `0x7000350490` | large handler with six helper calls and 14 saved vectors | I |
| `0x7000350858` | returns 0 when field `+0x8` is zero, else four helpers | I |
| `0x7000350918` | large handler calling `f_7000352d90` and branching on its bit | I |
| `0x7000350ef8` | handler using `+0xa60` base and six helper calls | I |
| `0x7000351150` | resolves `+0x6a8` then calls `f_700018f39c` and `f_70013f0260` | I |
| `0x70003512fc` | loops while `f_7001469620` fails, guarded by `+0x8` | I |
| `0x7000351470` | returns the `+0x10` pointer when `+0x8` equals 6 | I |
| `0x700035150c` | 1106-line "`Loco Ring`" handler: calls `f_7000348c08` and `f_700146e590`/`f_700165b6d8` for the locomot... | C |
| `0x7000352530` | large handler calling `f_7001c203f0` and six helpers | I |
| `0x70003529e0` | resolves `+0x6a8` object then calls `f_7000352530` | I |
| `0x7000352ac0` | resolves `+0x6a8` and calls `f_700021fe20` and `f_700021fe90` | I |
| `0x7000352be0` | loads float at `+0x560` then at `+0xe8` | I |
| `0x7000352c70` | tests virtual type byte `+0x13` against `0x48` | I |
| `0x7000352d10` | tests virtual type byte `+0xb` in range `0x2b` to `0x2d` | I |
| `0x7000352d90` | checks `+0x8` == 1 and `+0x10` nonzero | I |
| `0x7000352df4` | empty 4-byte stub, 5 lines; the `RoleSupport` ring builder `0x7000320f18` wires it in as a callback | I |
| `0x7000352df8` | initialises -1 fields at `+0x0` and `+0x14` then tail `f_70005e6830` | I |
| `0x7000353190` | large routine reading `+0x128` and calling six helpers | I |
| `0x700035354c` | calls `f_70005e69d0` for ids 2, `0x3e`, `0x28f` | I |
| `0x70003536c8` | large routine calling `f_70000a77f0` and memset | C |
| `0x7000353d3c` | zeroes 16 bytes at `+0x40`, uses memchr, tail `f_70003542b0` | C |
| `0x70003540e0` | allocates a `0x24c`-byte object and stores it at `+0x0` | I |
| `0x7000354110` | clears `+0x0` and frees the old object via `f_700035354c` | I |
| `0x7000354150` | reads pointer at `+0x0` then calls `f_700055a810` | I |
| `0x7000354210` | calls `f_70000a77f0` then `f_70003536c8`, `f_7000353d3c`, `f_700034a330` | I |
| `0x700035429c` | returns `x0` + (`x1` << 6): the 64-byte record index behind the pointer at `x0` | I |
| `0x70003542b0` | 951-line record loop (L_70003542e4): compares `x24` with `LD32[+0x40]` and calls `f_7000355290`/f_70003... | I |
| `0x7000355048` | compares two `+0x6a8` sub-objects via field `+0x8` | I |
| `0x7000355170` | orders objects through `f_7000355290` and `f_7000355048` | I |
| `0x7000355290` | compares two objects through `f_7000355048` | I |
| `0x7000355370` | computes a double from (`x1`-`x0`) then compares entries | I |
| `0x700035558c` | large routine with six calls saving eight vector registers | I |
| `0x7000355adc` | sets byte `+0x4f` to 1 and calls six helpers | I |
| `0x7000355cb4` | reads byte `+0x5a` and pointer `+0xc0` then calls `f_7000355dac` | I |
| `0x7000355dac` | trigonometry: acos, sinf, cosf on the input angle | C |
| `0x70003560f0` | 1380-line PCI timing adjuster that prints "`{PCIYAdjustFromTiming: %.2f}`" through puts | C |
| `0x7000357504` | reads floats at `+0x68` and flag byte `+0x32` | I |
| `0x7000357914` | very large routine saving eight vectors, tail `f_7000574c40` | I |
| `0x7000358520` | 168-line swing hitchance/tipping evaluator: clears `+0x84`, loads `+0x78`/`+0xf8` and tails `f_7000574c40` | C |
| `0x7000358764` | large probability computation reading flag byte `+0x87` | I |
| `0x7000358d10` | very large 1107-op routine with six helper calls | I |
| `0x70003593d4` | 683-line hit-chance computation that prints "`HIT CHANCE HERE??? %f`" and calls `f_7000359dc8` | C |
| `0x7000359dc8` | long float computation with many vector operations | I |
| `0x700035a0f8` | 760-line broken-bat eligibility check that ends by storing 4 at `+0x78` | C |
| `0x700035abec` | computes the broken-bat chance from `LD8[x1+0x140 +0x4d]` and logs the chance/speed/location/timing... | C |
| `0x700035ad68` | 71-line logger for "`OFF IDFF RATE %f`": reads the float at `+0xb8` and the field at `x0+0x8d5` | C |
| `0x700035ae60` | 306-line timing-frame evaluator printing "`TIMING FRAMES A %f offdiff %f`" and the B/C/D variants | C |
| `0x700035b2cc` | reads flag byte `+0x37` then returns constant -0.167f | I |
| `0x700035b3f0` | reads `+0xb8` pointer and flag byte `+0x25` | I |
| `0x700035b868` | memsets `0x90` bytes then loads float at `+0x34` | C |
| `0x700035b9d0` | memset plus float helpers, compares against 0.625f | I |
| `0x700035be24` | memset then stats helpers, stores halfword at `+0x80` | I |
| `0x700035c070` | fills a result struct with tag 2 and a `+0x2e8` pointer | I |
| `0x700035c0a0` | the "`Baez tag branch`" tag handler: tests the tag id `x1` against `0x3f` and runs `f_7001350530`/f_700... | C |
| `0x700035c460` | checks `+0xef4` <= 9, writes fields at `+0x0`/`+0x10`, zeroes `+0xb18` | I |
| `0x700035c550` | setter: writes `x1`/`x2` at `+0x0`, `x3` at `+0x10` and clears the `+0xb18` word | I |
| `0x700035c560` | large pure computation with no calls, reads `+0x8` | I |
| `0x700035c8b0` | large float routine with four helper calls | I |
| `0x700035d0c0` | copies `0xd4`-byte records in a loop with memcpy | C |
| `0x700035d320` | guarded one-time initialisation with `__cxa_guard_acquire` and release | C |
| `0x700035d37c` | destructor clearing the `+0x0` object id `0x289` then free | I |
| `0x700035d3e0` | zeroes `+0x10` and `+0x48` then calls `f_7000374900` | I |
| `0x700035d540` | clamps fields `+0x104` and `+0x108` then calls `f_700035da00` | I |
| `0x700035da00` | large float physics routine with six helper calls | I |
| `0x700035df94` | tests virtual type id `0x21` | I |
| `0x700035e000` | huge float routine saving eight vectors with six calls | I |
| `0x700035edc8` | stores `x3` at `+0x8` then calls six helpers | I |
| `0x700035ef70` | large float routine with five helper calls | I |
| `0x700035f320` | tests virtual type id `0x19` | I |
| `0x700035f3e0` | huge tag handler: memset, six helpers, selects 0 or 8 | I |
| `0x700035fe0c` | works on the `+0xc01d` sub-object and stores byte at `+0x60` | I |
| `0x700035ffbc` | 206-line `Working`-state update on the `+0xc018` block, setting its `+0x74` byte at the end | C |
| `0x70003602c0` | 444-line catcher tag transition: picks the tag-to-idle or catch-to-turn transition and sets the +... | C |
| `0x700036094c` | uses the `+0xc020` region and six helper calls | I |
| `0x7000360bbc` | checks bit 7 of byte `+0x18` then a long path | I |
| `0x7000360c10` | 209-line "`swim move miss`" handler on the `+0xc030` block, starting with `f_700032b3d0`(`LD64[+0x18]`, 0) | C |
| `0x7000360f2c` | 63-line "`Post-tag idle`" transition reading the `+0xc030` block's `+0x48` ring and its `+0x104` count | C |
| `0x7000361010` | large handler ending in a tail call to `f_700144ec00` | I |
| `0x7000361398` | returns 1 and tails `f_700144ec00` (3 callers) | I |
| `0x70003613a0` | big tag dispatcher: `f_7000361010`, `f_700036094c`, `f_7000361c80`, `f_7000364c68` | I |
| `0x7000361c80` | largest tag handler: 1461 ops, six helper calls | I |
| `0x7000363320` | rotates with sinf and cosf then calls `f_7000367038` | C |
| `0x70003634b0` | 933-line tag/catch dispatcher calling `f_7000368360`, `f_700036d090` and `f_700036ed40` with 5 indirect... | I |
| `0x7000364260` | tag-state update over `+0xc000`, compares state `0x12` | I |
| `0x70003647f0` | reads `+0xc048` region through six helpers, returns flag | I |
| `0x7000364a48` | guarded on `x3` then calls `f_700017f1cc` and `f_70005e6b40` | I |
| `0x7000364c68` | runs `f_700035f3e0` then `f_70003613a0`, returns low bit | I |
| `0x7000364cac` | calls `f_7001460f74` then reads vtable slot `+0x60` | I |
| `0x7000364d78` | cancels the tag: calls `f_700144ec00` and `f_700034a1c0` with 5 | I |
| `0x7000364ef8` | checks flag `+0x9c` then reads the `+0xc01d` region | I |
| `0x7000364fc0` | huge routine with six helpers; selects 1 when value == 4 | I |
| `0x7000365aa0` | reads byte `+0xa`, sets `+0xf` and adds a float | I |
| `0x7000365c30` | type test on virtual object with `+0x9e8` offset | I |
| `0x7000365c80` | 387-line "`temp tag`" transition gated on the float at `x3` and the byte at `x1+0xf` | C |
| `0x7000366210` | 469-line "`Pre-tag idle`" ring setup that returns early when the clip count at `x1+0x104` is below 1 | C |
| `0x70003668ac` | large routine over the `+0xc030` region with six helpers | I |
| `0x7000366e10` | checks state `+0xbc` == 8 and type bit, returns 1 | I |
| `0x7000366e6c` | compares two objects' type bytes and halfword | I |
| `0x7000367038` | giant state-machine step comparing state to 7 | I |
| `0x7000367b50` | checks state `+0x8` == 1 then reads `+0x10` | I |
| `0x7000367bc0` | true when state `+0x8` == 0 and `+0x10` nonzero | I |
| `0x7000367c50` | virtual type test via vtable `+0xc` and `+0x808` | I |
| `0x7000367d10` | virtual type test via vtable `+0xc` and `+0x808` | I |
| `0x7000367dcc` | checks state `+0xbc` == 12 and type bit | I |
| `0x7000367e20` | virtual type test via vtable `+0xc` and `+0x808` | I |
| `0x7000367ee0` | checks state `+0x8` == 4 then reads `+0x10` | I |
| `0x7000367f60` | checks state `+0x8` == 4 and returns 1 | I |
| `0x7000367fdc` | calls `f_700032a130` on `+0xc048` and tests float `+0x30` | I |
| `0x700036803c` | virtual type test via the `+0x9e8` vtable area | I |
| `0x70003680a0` | sets bit 0 of `+0x28` after two helper calls | I |
| `0x7000368360` | 1402-line `working`/idle/trans clip builder under the `+0xc018` block that sets bit 1 in the `+0x28`... | C |
| `0x70003697f8` | virtual type test comparing two type ids | I |
| `0x70003698b4` | releases pointers at `+0xb8` and `+0xc0` via `f_700037484c` | I |
| `0x70003698e4` | computes heading with atan2f over `+0xc038` state | C |
| `0x7000369a70` | large "`Working`" tag-ring state machine (1809 lines): calls `f_700036b4f0` and the catcher tag-to-... | C |
| `0x700036b4f0` | working tag-ring step (542 lines): memsets a temp, calls `f_70003602c0` (catcher tag-to-tag-idle tr... | C |
| `0x700036bd0c` | initialises `0xc361` bytes and stores a word at `+0x18` | C |
| `0x700036bf40` | checks id `0x3636` against object flag bit 0 | I |
| `0x700036c0a0` | checks id `0x363a` against object flag bit 0 | I |
| `0x700036c1f0` | dispatches type checks `f_700036bf40` and `f_700036c0a0` over `+0xc038` | I |
| `0x700036c700` | large routine calling `f_700036c1f0` and six helpers | I |
| `0x700036cda0` | float routine over the `+0xc030` region | I |
| `0x700036cef0` | small dispatch helper that loads `x2`=4, `x3`=1 and calls `f_700144b3c0`/`f_7001385fb8` inside a `0x60`-byt... | I |
| `0x700036d090` | guards on `+0x4b0` then builds records via `f_700036d2ec` and `f_700036d460` | I |
| `0x700036d2ec` | allocates and zeroes a vector via `MemAlign` and memset | C |
| `0x700036d460` | fills vectors at `+0xc078` using five helpers | I |
| `0x700036d5d0` | grows a vector: `MemAlign` then `f_70003747d0` | C |
| `0x700036d6b0` | zeroes `+0x8` and appends via `f_700036d7f0` | I |
| `0x700036d7f0` | indexes 12-byte records at `x1`+`x2`*0xc | I |
| `0x700036d91c` | writes the int `x3` to `x1+0x0` and drives the `working tag ring` through `f_7000369a70` | C |
| `0x700036dcc0` | "`Working running tag ring`" controller (1123 lines): memsets a temp and calls `f_7000329c44` plus... | C |
| `0x700036ed40` | huge routine building lists when `+0x4b0` is set | I |
| `0x700036f908` | reads vtable slot `+0x60` then calls `f_70003647f0` | I |
| `0x700036fb54` | largest routine, 2816 ops, six helper calls | I |
| `0x7000371a94` | handles the "`bobbled tag pickup`" event: bails when the pointer at `x0+0xc030` has a null `+0x48` field | C |
| `0x7000371c90` | sets up the catch-branch transition: calls `f_700144b3c0`/`f_700032a130` and folds a compare result i... | C |
| `0x7000372660` | checks `+0x8` == 0 and `+0x10` nonzero | I |
| `0x70003726e0` | checks `+0x8` == 0 and `+0x10` nonzero | I |
| `0x7000372750` | checks `+0x8` == 0 and `+0x10` nonzero, returns 1 | I |
| `0x70003727e0` | big pre-tag routine with six helper calls | I |
| `0x7000373838` | checks state `+0xbc` == 8 and a value 7 | I |
| `0x700037388c` | checks state `+0xbc` == 8 then tail `f_70003738ec` | I |
| `0x70003738e8` | 5-line thunk with a 4-byte body: tail-calls `f_70003738ec` | I |
| `0x70003738ec` | releases and frees the object stored at `+0x8f0` | I |
| `0x70003739d0` | destructor clearing the `+0x8f0` object with id `0x289` | I |
| `0x7000373a40` | cancels the tag ring: loads the `+0x148` pointer, memsets a temp and calls `f_700144b270`/`f_700144cd84` | C |
| `0x7000373e74` | queries the "`Working tag ring`" for the `G_FOCUS_CATEGORY_IDX` focus category and returns 0 when... | C |
| `0x700037448c` | resolves `+0x6a8` then tail-calls `f_7000364d78` | I |
| `0x70003744d0` | reads `+0x148` sub-object, six helpers, then free | I |
| `0x700037469c` | deleting destructor slot 1 of vtable `0x700217bab8`: tail-calls operator delete | C |
| `0x70003746a0` | vector reserve via `MemAlign` and `f_70003747d0` | C |
| `0x70003747d0` | reports a `std::vector` length_error for the container at `+0x4c0`, then tail-calls `f_70003747e4` | C |
| `0x70003747e4` | checks id `0xc4` or `0x289` then clears `+0x8f0` | I |
| `0x700037484c` | swaps the pointer at `+0x0` and frees the old object | I |
| `0x7000374900` | allocates with operator new from the `+0x918` pool | I |
| `0x70003749c0` | array assignment using memmove | C |
| `0x7000374d4c` | reports the `vector` length_error at `+0x4c0` and then tail-calls the deallocator `f_7000374d60` | C |
| `0x7000374d60` | deleting destructor slot 1 of vtable `0x700217bae0`: tail-calls operator delete | C |
| `0x7000374d64` | allocates a `0x10`-byte node and tail `f_7000374e18` | I |
| `0x7000374d98` | vtable slot 3: writes the `+0xae0` static table pointer to `x1+0x0` and copies the `+0x8` field to `x1+0x8` | I |
| `0x7000374db0` | empty function, 5 lines: 4-byte body, prologue and return only | I |
| `0x7000374db4` | deleting destructor slot 5 of vtable `0x700217bae0`: tail-calls operator delete | C |
| `0x7000374db8` | vtable slot 6: compares an id against the `+0x4b0` counter minus one, calls `f_700036c700` and returns 1 | I |
| `0x7000374e04` | reports the `vector` length_error at `+0x4c0` then tail-calls `f_7000374e18` | C |
| `0x7000374e18` | deleting destructor slot 1 of vtable `0x700217bb28`: tail-calls operator delete | C |
| `0x7000374e1c` | allocates a `0x10`-byte object next to table `+0xb28` | I |
| `0x7000374e50` | vtable slot 3: writes the `+0xb28` static table pointer to `x1+0x0` and copies the `+0x8` field to `x1+0x8` | I |
| `0x7000374e68` | empty function, 5 lines: 4-byte body, no operations (vtable `0x700217bb28` slot 4) | I |
| `0x7000374e6c` | deleting destructor slot 5 of vtable `0x700217bb28`: tail-calls operator delete | C |
| `0x7000374e70` | vtable slot 6: rotates the argument id (`ROR64` by 61) and calls the working-tag-ring handler f_700... | I |
| `0x7000374ec0` | large dispatch (907 lines): stores a 16-bit value at `x24+0x0` and calls `f_7000375d40`/`f_7000375f10`/... | I |
| `0x7000375b90` | calls `f_7000376160` then float helper `f_7001442e18` | I |
| `0x7000375d40` | compares halfword `LD16[x1]` with `x20` and branches | I |
| `0x7000375f10` | compares entries via four helpers, checks `x25`+2 vs `x20` | I |
| `0x7000376160` | writes 0.898f and 32.0 at `+0x74`, tail `f_700035c070` | I |
| `0x70003762b0` | initialises the sub-object at `+0x900` (packed float constants, writes `+0x74`) then tail-calls f_700... | I |
| `0x7000376440` | reads `+0x130` object and switches on `+0x4` == 2 | I |
| `0x7000376b70` | virtual call at vtable slot `+0x60` on `+0x130` object | I |
| `0x7000376be8` | stores `x2` at `+0x0`, `x1` at `+0x4` and zeroes the `+0x50` field | I |
| `0x7000376bf4` | switch on message ids `0xfa`, `0x13f`, `0x154` then `f_7000376cec` | I |
| `0x7000376ce0` | zeroes `+0x38` and stores null then the self pointer at `+0x28` and `+0x30` | I |
| `0x7000376cec` | reads word at object`+0x700` then six helper calls | I |
| `0x7000377118` | resolves `+0x6a8` then calls `f_70013f82b8` and `f_7001469d50` | I |
| `0x7000377230` | "`Pre-catch`" state handler (876 lines): runs the pre-catch step through `f_70001b1f50` and f_70003... | C |
| `0x7000377f10` | calls `f_70002179d0` on two members then compares a float with 2 | I |
| `0x7000377f70` | working-ring sub-step comparing the `+0x28` value against 2 and calling the loco-ring transition bu... | C |
| `0x7000378440` | creates the object held at `+0x9f0` and tail-forwards to `f_70005e6830` | C |
| `0x70003784e0` | releases the `+0x9f0` object via `f_70005e69d0` then operator delete | C |
| `0x7000378560` | tests one bit (1 << the field at `+0x5b0`) of the object reached through `+0x348` and returns 0 | I |
| `0x7000378670` | reads `+0x348` owner then the `+0x5b0` field and calls `f_7000376cec` | I |
| `0x7000378780` | returns true when the `+0x9f0` object has a non-empty `+0x28` list | I |
| `0x70003787e0` | matches the `+0x9f0` list against the `+0x40` field, returns boolean | I |
| `0x7000378890` | clears the throw ring at `+0x28` and stores `0x100` at `+0x38` | I |
| `0x70003788b0` | runner timing update switching on `x1`-5 and calling `f_7000377f10` | I |
| `0x7000378bc0` | reads state at `+0x148` and tests its `+0x8` field against zero | I |
| `0x7000378c30` | range-checks `x0-0x14` against `0x51` then jump-table dispatches | I |
| `0x7000378c64` | copies a `0xa0`-byte record then runs two catch update paths | C |
| `0x7000378f00` | runner catch state machine reading `+0x148` and calling `f_700029b5c8` | I |
| `0x7000379340` | large handler validating through `f_700181a6bc` and calling `f_7001868fd4` | I |
| `0x70003795f0` | support routine for the canned-catch state: calls `f_700144d094`/`f_700143bf44` and makes one indirec... | I |
| `0x7000379ea0` | main canned-catch state machine (1436 lines, 29 indirect calls): copies `x26+0x8` into `x21+0x10` the... | C |
| `0x700037b370` | returns a bool: dispatches the `+0x60` vtable slot via `f_7001469620` and tests the result's `+0x9c` fi... | I |
| `0x700037b3ac` | returns true when type `+0xbc` is `0x24` and subcode 4 | I |
| `0x700037b400` | returns true when type `+0xbc` is `0x24` and subcode 1 | I |
| `0x700037b460` | main runner/catcher state machine storing `+0x80` and setting state `0x7a` | I |
| `0x700037cea0` | looks up event `0xc364` via `f_700143bf44` then applies it | I |
| `0x700037cf68` | queries `f_700144cd84` then submits a 2,1 command to `f_700146b1f8` | I |
| `0x700037d060` | checks field `+0x80` against `0x3f` and calls `f_700146e074` | I |
| `0x700037d2e8` | computes an animation pose via `f_7001467880` and `f_700032a130` | I |
| `0x700037d5f0` | compares the object subcode `+0xc` with the manager `+0x808` field | I |
| `0x700037d680` | queries event `0xc371` and the `+0x98` object, calls `f_70002eb00c` | I |
| `0x700037d760` | indexes the bitmask at `+0x80` then calls `f_7000394980` | I |
| `0x700037d7a8` | table-driven selector: bounds `x2-0x7b` through a byte jump table and returns `0x3c` in one arm | I |
| `0x700037d8a0` | reads flags `+0xe0` and `+0x21` then calls `f_7000de94c0` | I |
| `0x700037da98` | guards `+0x40` equal 2 then runs a long handler writing `+0x28` | I |
| `0x700037db00` | catcher-to-ready transition driver (1746 lines): handles the "`predictive catch`" and "... | C |
| `0x700037f3d4` | throw handler switching on `x1-0x18`, calls `f_70003841c4` and `f_7000378c30` | I |
| `0x700037f5d0` | catcher state update selecting `0x60` or `0x13` then calls `f_7000380234` | I |

</details>
<details>
<summary><code>0x7000380000</code> to <code>0x70003bffff</code> · 508 functions</summary>

| Address | Role | Tag |
|---|---|---|
| `0x7000380234` | returns true when type `+0xbc` is `0x23` and subcode `0x1c` | I |
| `0x7000380290` | tests subcode `+0xc` against the `+0x9e8` manager and returns boolean | I |
| `0x70003802ec` | returns true when subcode `+0xc` equals 2 | I |
| `0x7000380350` | returns true when subcode `+0xc` equals 3 | I |
| `0x70003803b4` | guards `+0x40` equal 0 then range-checks via `f_70001b0c6c` | I |
| `0x700038048c` | builds a catch decision using `f_7000380720` and `f_7000380784` | I |
| `0x70003806b8` | extracts the bit indexed by subcode `+0xc` from the `+0x9e8` mask | I |
| `0x7000380720` | resolves through `+0x148` and calls `f_70013f843c` | I |
| `0x7000380784` | computes catch trajectory floats via `f_7001385acc` and `f_700135a3f4` | I |
| `0x7000380948` | bounds-checks `+0x3000` against `0xff` then calls `f_7001466de4` | I |
| `0x7000380ae0` | sets vector -1.0f and builds the `+0x2800` record, calls `f_7001466f9c` | I |
| `0x7000380f60` | runs six sub-updates then stores the result at `+0x3000` | I |
| `0x7000381130` | advances the catch sub-state via `f_7000381a00` and `f_7000381b18` | I |
| `0x7000381370` | handles the `+0x3008` flag path, writes `ST8[x17+0x21]` | I |
| `0x7000381490` | handles the `+0x300a` flag when `+0x3000` is set | I |
| `0x7000381650` | handles the `+0x300b` flag when `+0x3000` is set | I |
| `0x7000381810` | runs the `+0x300c` sub-step when its enable bit is set | I |
| `0x7000381a00` | sets a 1.0f vector for the `+0x2800` record, writes `+0x18` | I |
| `0x7000381b18` | reads the first member and calls `f_7001465f90` and `f_70003806b8` | I |
| `0x7000381db0` | top-level fielder catch/throw dispatcher calling `f_700037f5d0` and `f_700037f3d4` | I |
| `0x7000382ea0` | fills the object qwords with a 0x5 pack then compares with `0xc8` | I |
| `0x7000382fb4` | large predictive-catch handler calling `f_7001466adc` and `f_70014669b0` | I |
| `0x7000383fa8` | computes a distance and returns 1 when it exceeds the threshold | I |
| `0x7000384120` | reads byte `+0x2f` and a 16-bit field, calls `f_7001385abc` | I |
| `0x70003841c4` | positions the throw target via `f_70014421f0` and `f_7001442a34` | I |
| `0x7000384614` | fielder catch dispatch: loads `+0xa8` then `+0x148` and divides two floats (`FOP_DIV`) for the catch de... | I |
| `0x7000384a60` | throw decision routine: calls `f_700135027c` and `f_700037f3d4`, then sets bit `0x10000000000` in a fla... | C |
| `0x7000385320` | dispatches virtual slot `+0x30` and calls `f_7001469620` | I |
| `0x70003858d4` | interpolates values from the `+0xb80` table using `f_700055a810` | I |
| `0x7000385a04` | working-ring evaluation: calls the `0x41`/`0x42` state-compare helper `f_700018f510` and compares a mul... | C |
| `0x70003861e0` | forwards to `f_7001467fd0` then tail-calls `f_700166bb54` with zero | I |
| `0x7000386214` | wraps `f_70003862b0` and `f_7000386640` around `f_700140f098` | I |
| `0x70003862b0` | looks up animation `0xc361` and blends via `f_7001444d10` | I |
| `0x7000386640` | pre-canned-catch idle handler (1280 lines, 21 indirect calls): covers "`stand-to-catch-ready`" an... | C |
| `0x70003878d0` | virtual dispatch through slot `+0x60` then reads `+0x9c` | I |
| `0x7000387950` | returns a bool: dispatches the `+0x60` vtable slot via `f_700141075c` and tests the `+0x9c` field again... | I |
| `0x7000387990` | returns true when field `+0x8` equals 1 and `+0x10` matches | I |
| `0x70003879f8` | selects catch animation `0xc361` and starts it with `f_700143a720` | I |
| `0x7000387ca8` | "`Pre-throw idle`" handler: reads the `+0xc0` pointer's `+0x104` field, makes one virtual call and re... | C |
| `0x7000387fd0` | "`Post-throw trans to idle`": returns 1 early when the byte at `+0xe0` is set, else runs the idle t... | C |
| `0x70003883e0` | clears a struct with memset then runs effect handlers `f_7001657330`/`f_700168940c` | C |
| `0x7000388e10` | branches on `+0x170` equal 5 then calls `f_70000c2edc` and `f_700033a5f0` | I |
| `0x7000388f48` | hooked catch handler calling `f_70000b6b10` and `f_70003891b4` | I |
| `0x70003891b4` | computes a catch target from `+0xc8` and `+0x148` via `f_700144d094` | I |
| `0x70003892d4` | searches for a lower catch: logs "`Already had low catch %d.`" / "... | C |
| `0x7000389650` | returns true when type `+0xbc` is `0x17` with matching subcode | I |
| `0x70003896b0` | empty function, 5 lines: 4-byte body, no operations | I |
| `0x70003896b4` | feeds `+0xa8` and `+0xc0` into `f_700038048c` then `f_700166bb54` | I |
| `0x7000389808` | writes `+0xd0` and `+0xd4` from the `+0xc8` object via `f_70013f8148` | I |
| `0x7000389c00` | tests a float against 100.0 and calls `f_7000186918` and `f_70013f8148` | I |
| `0x7000389da4` | entry handler calling `f_7000378c64` and `f_70003915c8` after `f_70000b5c98` | I |
| `0x700038a4c0` | returns 1 when `f_7000186bf8` yields 2, else probes `f_7000d4b3e0` | I |
| `0x700038a540` | reads subcode `+0xc` against the `+0x9e8` table and returns a bit | I |
| `0x700038a6a0` | combines two ring queries: calls `f_7000378c64` then `f_70003915c8` and returns the low bit of the re... | I |
| `0x700038a6e0` | runs effect calls then writes 0,1,2 at `+0xd0` through `+0xd8` | I |
| `0x700038a97c` | working catch ring handler: memcpys ring data, sets the `+0xd0` pair to 0/1 and `+0xd8` to 2 | C |
| `0x700038b1d0` | returns true when type `+0xbc` is 0xa and subcode 7 | I |
| `0x700038b25c` | early-out test on the `+0x2b` flag, returns 0 when unset | I |
| `0x700038b2e0` | handles types 0xd and `0x1b` calling `f_70013f7e24` and `f_70000f1130` | I |
| `0x700038b490` | resolves `+0xc0` then dispatches to `f_700037b460` or `f_7000381db0` | I |
| `0x700038b57c` | "`Deflection catch`" player (1538 lines): calls `f_700038cc0c`/`f_700038ce10` and re-runs the ring qu... | C |
| `0x700038cc0c` | uses the `+0x90` and `+0xa8` objects, calls `f_7001467c24` and `f_7001689140` | I |
| `0x700038ce10` | checks mode `+0x700` equal 3 then calls `f_70001b0b68` and `f_70000c4580` | I |
| `0x700038cff8` | combines `f_700038b490` with the `f_700038b25c` and `f_700038b2e0` tests | I |
| `0x700038d32c` | drives effect calls `f_7001688c78` and `f_700168940c` from `+0xa8` | I |
| `0x700038d640` | guards on `x3` then calls `f_700135027c` and `f_7001667c80` | I |
| `0x700038dd24` | reads `+0x80` and runs the catch sequence via `f_700144343c` and `f_7001467520` | I |
| `0x700038e010` | calls `f_700146e134`, dispatches the `+0x60` vtable slot and checks the `+0x9c` field against 6, return... | I |
| `0x700038e04c` | second working catch ring handler (1285 lines): calls `f_7001467fd0`/`f_7001444d10` and frees a temp... | C |
| `0x700038f330` | sets a 1.0f value and calls `f_70018c1360` | I |
| `0x700038f3f0` | maps the `+0x400` element count to a slot and calls `f_7000397e60` | I |
| `0x700038f440` | tail-calls `f_700039b4a0` with a `+0x400`-derived index | I |
| `0x700038f470` | copies a record and calls `f_70013f82b8` then `f_7000378c64` | C |
| `0x700038f6f4` | reads the `+0xc8` substructure at `+0x1170` and calls `f_70003896b4` | I |
| `0x700038f844` | calls the catch-ring updater `f_700038e04c` then `f_700038f6f4` | I |
| `0x700038f9d0` | catch builder ending with a 0.35f constant and `f_700038ce10` | I |
| `0x7000390530` | searches the `+0x640` container for a matching element, returns boolean | I |
| `0x70003905b0` | unlinks an entry of the `+0x640` list and decrements its count | I |
| `0x7000390710` | container membership test over `+0x640` using the `+0x808` pool | I |
| `0x7000390790` | unlinks an element from the `+0x640` list and updates the count | I |
| `0x70003908f0` | queries `f_70013576dc` and `f_7001350c68` with the `x3`&`0xffff` key | I |
| `0x7000390d84` | uses `+0xc8` then calls `f_70014258f0` and `f_7000385a04` | I |
| `0x7000391000` | dispatcher over the catch substates: gates on the `+0x2c` byte and calls `f_700037db00` (catcher-to-r... | C |
| `0x70003915c8` | checks canned catch `f_7000379ea0` then dispatches catch work with memcpy | C |
| `0x7000391760` | returns true when type `+0xbc` is 0xe or 7 | I |
| `0x70003917c0` | catch executor storing `x1` then calling `f_7000378f00` and `f_7000391abc` | I |
| `0x7000391abc` | resolves the `+0xb0` owner then calls `f_7000329d3c` and `f_700032a7e4` | I |
| `0x7000391bb0` | format-tag path using "`#*1F`": calls `f_7000378f00`/`f_700037d680` and `f_700032af00`, testing bit 0 o... | C |
| `0x7000392130` | probes a player via `f_700140f098` then tests the `+0x10` bit | I |
| `0x70003922b0` | returns true when type `+0xc0` is `0x46` and subcode 0xa | I |
| `0x7000392304` | returns true when type `+0xc0` is in `0x19-0x1a` and subcode 1 | I |
| `0x700039235c` | initialises a small object with vtable `+0x390` and count 1 | I |
| `0x7000392388` | installs the `+0x390` vtable and tail-calls `f_7000392fbc` with `0x283` | I |
| `0x70003923d4` | argument-checking thunk: rejects a null `x2` or a null `+0x20` field, then tail-calls `f_7000392fbc` | I |
| `0x7000392604` | destructor calling `f_7000392388` then releasing the object | C |
| `0x7000392630` | virtual dispatch through `+0x60` then reads `+0x9c` and calls `f_700143f114` | I |
| `0x70003928c4` | vtable slot 2 of `0x700217bb70`: compares the `+0x20` field and request id 7 before running the re-di... | I |
| `0x7000392de4` | returns true when type `+0xbc` is `0x14` and subcode 7 | I |
| `0x7000392e50` | long branch handler calling `f_70003915c8` and `f_700140f098` | I |
| `0x7000392fbc` | throw re-direct handler: builds the throw and catch re-direct rings and calls `f_7000181788` and f_... | C |
| `0x70003935a8` | guards `x1` and `+0x20` then calls `f_70001b0840` and `f_70000c2d40` | I |
| `0x7000393ae0` | branches on types 8 and 0xa then tail-calls `f_700144e980` | I |
| `0x7000393e10` | 8-line forwarder with three trap sites: tail-calls `f_700144e980` | I |
| `0x7000393e20` | guards `x0` then calls `f_700143bf44` and `f_70003948dc` | I |
| `0x7000394370` | copies `+0x34` into `+0xd4` and calls `f_700166f8f4` and `f_700166ed40` | I |
| `0x7000394680` | reads the `+0xb80` table and tail-dispatches slot `+0x30` via `f_700055a810` | I |
| `0x70003947b0` | copies the object and calls `f_7001439ea4` then `f_7000393e20` | C |
| `0x70003948dc` | allocates id `0xd3` via `f_70005e8834` then tail-calls `f_7000394370` | I |
| `0x7000394920` | 8-line thunk that tail-calls the fielder-ring update `f_7000394370` | I |
| `0x7000394930` | looks up `0xc371` through the `+0x98` object then runs a long handler | I |
| `0x7000394980` | ring update (1540 lines): stores its 4th argument at `sp+0x18` and compares two floats before f_700... | I |
| `0x7000395ef0` | wraps `f_70003967a0` with `f_7001442e18` float conversions | I |
| `0x7000396120` | takes a 16-bit index from `x1` and blends with `f_7001442e18` | I |
| `0x70003963e0` | compares `x26`+2 with `x20` after calling `f_7000396120` and `f_7000395ef0` | I |
| `0x70003967a0` | blend helper calling `f_7000396120` then `f_7001442e18` | I |
| `0x7000396960` | inserts into the `+0x80` buffer using memmove to shift elements | C |
| `0x7000396b40` | loops over a list (items at `x19-0x8`) comparing 64-bit fields, calling `f_7000397920`/`f_7000397ab0`/f... | I |
| `0x7000397780` | wraps the list insertion `f_7000397d30` | I |
| `0x7000397920` | compares the `+0x21` key bytes of two tree nodes | I |
| `0x7000397ab0` | splits an index range when the element count exceeds 5, calls `f_7000397780` | I |
| `0x7000397d30` | tree insert/rebalance calling `f_7000397920` and comparing the `+0x40` child | I |
| `0x7000397e60` | largest ring routine (2172 lines): walks entries comparing 64-bit values and calls `f_700039a3d0`/f... | I |
| `0x7000399e00` | tree rotation/rebalance called from `f_700039b020`, compares `+0x40` | I |
| `0x700039a3d0` | tree restructure using the `x1` and `x3` nodes, compares `+0x40` | I |
| `0x700039ab00` | tree rebalance helper chaining `f_700039a3d0` and `f_700039b020` | I |
| `0x700039b020` | tree insert fixing parent links and storing `x21` at `x23` | I |
| `0x700039b4a0` | scan routine: stores the running 64-bit value at `x23+0x0` once the compare order holds, calling f_... | I |
| `0x700039c000` | blend wrapper around `f_700039c550` and `f_7001442e18` | I |
| `0x700039c180` | blends two samples via `f_7001442e18` and compares their pointers | I |
| `0x700039c330` | blend chain calling `f_700039c180` and `f_700039c000` | I |
| `0x700039c550` | blend helper then tail-calls `f_70000001d0` | I |
| `0x700039c680` | vtable slot 39 initialiser: fills the sub-object at `+0xb38` with packed constants and tail-calls f... | I |
| `0x700039c920` | converts the `+0x4` key into a 0.5 or -0.5 selection | I |
| `0x700039c960` | 5-line thunk: tail-calls `f_70000a7fa0` | I |
| `0x700039c964` | resets the `+0x8` and `+0x24` counters when `+0x4` is set | I |
| `0x700039ca24` | indexes entry `x1`-1 and calls `f_70018c1360` and `f_70014aba7c` | I |
| `0x700039ccd4` | measures a meter segment with `f_7000ddf494` and stores key `+0x24` | I |
| `0x700039ce24` | formats floats from `+0xc` and tail-calls `f_70013f1050` | I |
| `0x700039cf6c` | when the `+0x4` flag is set calls `f_7000239520` and `f_7000238ef4` | I |
| `0x700039d130` | tests element `x1`-1's `+0x40` float against zero | I |
| `0x700039d164` | tests `+0x8` against an argument-selected mask, returns boolean | I |
| `0x700039d178` | tests the `+0xc` value against 0.5f, returns boolean | I |
| `0x700039d18c` | reads the `+0x1730` meter object and adds a float | I |
| `0x700039d214` | combines the `+0xc` value with the `f_70000a7fa0` result | I |
| `0x700039d288` | builds a 0.0795f argument and tail-calls `f_70013f1050` | I |
| `0x700039d2e4` | reads the `+0x1730` meter and returns a float or zero | I |
| `0x700039d36c` | pair setter: stores `x1` at `+0x0` and `x2` at `+0x8` | I |
| `0x700039d374` | reads a limit pair via `f_700039d3fc` and clamps with `f_7000349ad8` | I |
| `0x700039d3fc` | resolves the `+0x40` record through `f_70000b7c04` and `f_700039d594` | I |
| `0x700039d520` | type test using the `+0x9e8` table and the `+0xc` subcode | I |
| `0x700039d594` | returns early when `+0x40` exceeds 5, else calls `f_70013f9244` | I |
| `0x700039d710` | guards on `x1` parity and calls `f_700039d7f0` | I |
| `0x700039d7f0` | reads byte `+0x18` and calls `f_700039da90` | I |
| `0x700039d9d0` | resolves the `+0x40` record via `f_70000b7c04` then writes a 16-bit result | I |
| `0x700039da90` | scan routine storing a 16-bit index at `x20+0x0` and calling `f_700039e670`/`f_700039e7e0` | I |
| `0x700039e510` | blend wrapper calling `f_700039ea10` and `f_7001442e18` | I |
| `0x700039e670` | blends the `x3` sample using `f_7001442e18` | I |
| `0x700039e7e0` | blend chain testing `x24`+2 against `x21` | I |
| `0x700039ea10` | blend helper calling `f_700039e670` then reading `x21` | I |
| `0x700039eb1c` | constructs a `0x2170`-byte object, clears fields, calls `f_700039ebf0` | I |
| `0x700039ebf0` | memsets `0x1818` bytes at `+0x70` and clears `+0x20a8` | C |
| `0x700039eda0` | computes the ball trajectory via `f_70013fb300`, tests `x28` equal 4 | I |
| `0x700039f0c0` | computes the target point and looks up animation `0xc371` | I |
| `0x700039f398` | predictive-idle helper: builds the "`temp catch ring`" into the `working throw ring`, calling the... | C |
| `0x700039f86c` | builds throw data calling `f_700165c67c` and `f_7001674100` | I |
| `0x700039fb90` | builds the "`Predictive target ring`" for catch slot `x3`-1 and calls `f_70003488a8`/`f_70003490f4` | C |
| `0x70003a0370` | reads `+0x148` and packs flags via `f_70003488a8` then `f_70003a13f0` | I |
| `0x70003a0410` | writes the `working throw ring` at slot `x3`-1 and touches the "`Working ring`" flags; calls f_7000... | C |
| `0x70003a13f0` | parses a packed hit record at `x1` and writes output field `+0x48` | I |
| `0x70003a1570` | checks record kind `+0x8` equal 6 then runs the catch path | I |
| `0x70003a1610` | computes the working throw ring for "`Working ring 0`"/"`Working ring 1`" with a 10.0 float const... | C |
| `0x70003a1a0c` | working catch ring query taking `x3` as slot: calls `f_70003a1df8`/`f_70003488c8` and returns 0 when th... | C |
| `0x70003a1ca8` | dispatches on `x2`-1 in 0..3 to `f_70003a1df8` and `f_70003a2360` | I |
| `0x70003a1df8` | ball-in-flight update calling `f_70003a0410` and `f_7000184910` | I |
| `0x70003a2350` | forwards the first member to `f_70003a2360` | I |
| `0x70003a2360` | predicted-catch builder (1385 lines): picks 9 or 1 from a float compare and calls `f_70003a3ad4`/f_... | C |
| `0x70003a3778` | interpolates between keys 0xf and `0x10` with an fma | I |
| `0x70003a37d4` | builds a bitmask from type `+0xbc` minus `0x16` and tests `0x400000` | I |
| `0x70003a3850` | calls `f_7001469d50` then dispatches the `+0x60` slot and returns 1 only when the result's `+0x9c` fiel... | I |
| `0x70003a388c` | allocates `0x2170` bytes and constructs it with `f_700039eb1c` | C |
| `0x70003a38c0` | clears the owner slot and frees the object | C |
| `0x70003a38d8` | forwards the pointee to `f_70003a1ca8` | I |
| `0x70003a38e0` | guards `x2` then calls `f_70003a1df8` and `f_700039f398` | I |
| `0x70003a39f8` | forwards the pointee to `f_700039fb90` | I |
| `0x70003a3a00` | resets a `0x20b0`-byte block at `+0x40` under the guard | C |
| `0x70003a3a44` | tail-calls `f_70003a3c60` on the sub-object at `+0x40` | I |
| `0x70003a3a50` | creates the `+0xf20` singleton via `f_70003a388c` | C |
| `0x70003a3a98` | destroys the `+0xf20` singleton then frees it | C |
| `0x70003a3ad4` | fills a debug shape from `+0xc` and `+0x10` and calls `f_70013f1200` | I |
| `0x70003a3c60` | large record builder calling `f_700021fe20` and `f_70003488a8` | I |
| `0x70003a4714` | TIY ring builder: creates the TIY throw/catch/loco rings (id `0xc361`, `x3+0x2cb`) via `f_7000181788` a... | C |
| `0x70003a49f4` | "`Pre-pending catch idle`": reads the `+0x3200` pointer and sets the pending catch through `f_700034`... | C |
| `0x70003a4c40` | pending-catch handler clearing `+0x321c` and calling `f_70003a49f4` | I |
| `0x70003a5040` | guarded dispatch on the `+0x3208` pointer: calls `f_7000329ebc`/`f_70001b202c`/`f_70003a4c40` and f_70014... | I |
| `0x70003a5350` | TIY working-ring / DP-relay-throw handler: calls `f_7000184870` and `f_700038a6a0`, zeroes `+0x321c` an... | C |
| `0x70003a5d44` | main throw/catch dispatcher reading `+0x3200` and calling `f_70016703f0` | I |
| `0x70003a6680` | tests the `+0x148` state for kind 0 and value `0x1c` | I |
| `0x70003a67d4` | guards the `+0x40` field of `x2` then calls `f_700135c714` | I |
| `0x70003a68e0` | checks `+0x148` state kind 6 and calls `f_700146d854` | I |
| `0x70003a6910` | calls `f_7001469d50`, dispatches the `+0x60` slot and checks the `+0x9c` field against 6, returning 1 or 0 | I |
| `0x70003a6950` | wraps `f_70003a4714` around `f_70003a5d44`, returns a flag | I |
| `0x70003a6a00` | calls `f_70003a4714` and `f_70003a5d44` then `f_70003a4c40` | I |
| `0x70003a6aa0` | predicate wrapper calling `f_70003a4714` and `f_70003a5d44` | I |
| `0x70003a6af0` | working-ring copy routine: memsets a temp, uses the `0x4000` flag and calls `f_7000de8030` | C |
| `0x70003a6ed0` | forwards through `f_70003a4714` then calls `f_70003a5040` | I |
| `0x70003a6f20` | runs `f_70003a5040` then tests a float against 6.25 | I |
| `0x70003a6f90` | "`Working Ring`" variant for `x1`==2: calls `f_70003a6af0` and `f_700143f114`, returns 1 when 0 < 4.0f | C |
| `0x70003a7410` | "`Working Ring`" variant for `x1`==1: calls `f_70003a6af0`/`f_7000217a30` and returns 1 when 0 < 6.25f | C |
| `0x70003a794c` | dispatches on code `0x288` or `0x41` to `f_70016703f0` | I |
| `0x70003a79c0` | reads the `+0x6a8` list and calls `f_700021fe20` and `f_70000ebcb0` | I |
| `0x70003a7a98` | chains `f_70003a79c0` and `f_70013f7280` then the `f_70000be` probes | I |
| `0x70003a7b98` | allocates from the thread-local pool and tail-calls `f_70005e6830` | C |
| `0x70003a7ca4` | destroys the `+0x3b8` listener with `f_70005e69d0` then frees | C |
| `0x70003a7d8c` | zeroes the counter at `+0x0` under the `f_700055a810` lock | I |
| `0x70003a7db8` | forwards the pointee to `f_70003a7a98` | I |
| `0x70003a7dc0` | getter: returns the byte at offset 0 of the object behind the `x0+0x0` pointer | I |
| `0x70003a7dcc` | getter: returns the byte at offset 1 of the object behind the `x0+0x0` pointer | I |
| `0x70003a7de0` | guards `+0x258` below 8 then calls `f_7000d1eaf4` and `f_700144b3c0` | I |
| `0x70003a7e80` | returns early when `+0x258` is 0, else tail-calls `f_70002ea660` | I |
| `0x70003a7f10` | checks `f_70003a7e80` result then reads state word at `+0x258` | I |
| `0x70003a8080` | returns constant 0 | I |
| `0x70003a8090` | tests state word `+0x258` against 0xa, `0x1c` and `0x1f` values | I |
| `0x70003a80c0` | compares object`+0x170` with `0x14` then runs large field update | I |
| `0x70003a8140` | motion foot-placement validator (557 lines): calls `f_7000d1eaf4`, then reads the `+0x148` object and... | C |
| `0x70003a8930` | null-checks `x0` and `+0x9c`, tests byte `+0xb` against 9 | I |
| `0x70003a8998` | forwards selected halfword from `+0x0` to `f_7001356064` | I |
| `0x70003a89dc` | forwards selected halfword and word to `f_7001385acc` | I |
| `0x70003a8a20` | requires `+0x9c`==1 and `+0x10` bit clear, tails `f_70003a8c10` | I |
| `0x70003a8aa0` | logs "Avg pre-pitch drift: %.2f Max Drift: %.2f" and tail-calls `f_70003a8c10` | C |
| `0x70003a8c10` | large update calling `f_7000d1eaf4` that compares a value with 4 | I |
| `0x70003a91e0` | maps state `+0x258` range `0x25`..`0x28` to helper calls | I |
| `0x70003a92c4` | forwards field at `+0x0`/`+0x10` to `f_700143be4c` | I |
| `0x70003a9320` | returns while the `+0x25c` counter is <= 1, else calls `f_7000d1e9c0` and tail-calls `f_700143be4c` | I |
| `0x70003a93b0` | calls `f_7000d1e9c0` twice then reads `+0x148` pointer | I |
| `0x70003a9420` | returns 1 when `+0x148` comparison matches after two lookups | I |
| `0x70003a94f0` | validates two `f_7000d1e9c0` lookups and `+0x10`, returns 0 | I |
| `0x70003a9570` | two lookups then dispatches one of three `f_7001443a` helpers | I |
| `0x70003a9600` | empty body, performs no operations | H |
| `0x70003a9610` | copies 12 bytes from object`+0x760` then calls two helpers | I |
| `0x70003a96d0` | bails when state `+0x258` exceeds 8, else calls three helpers | I |
| `0x70003a98b0` | returns object`+0xc70` when state `+0x258` is 8 or less | I |
| `0x70003a9990` | returns constant 0 | I |
| `0x70003a99a0` | returns 0.0f when state `+0x258` exceeds 8 | I |
| `0x70003a9a60` | returns 1 when `f_70013faa70` succeeds under state guard | I |
| `0x70003a9b00` | reads a vector field after guard and two helper calls | I |
| `0x70003a9bb0` | state-guarded routine calling `f_7000d1eaf4` and five helpers | I |
| `0x70003a9e50` | tests `+0x9c`==6 and `+0x10` bit clear | I |
| `0x70003a9eb0` | returns constant 0 | I |
| `0x70003a9ec0` | guarded read then calls `f_7001665e08` and `f_700166b51c` | I |
| `0x70003a9fa0` | when state `+0x258`==1 calls `f_70001b0bec` and returns 1 | I |
| `0x70003aa020` | computes float from object`+0xaf8` using subtract and multiply | I |
| `0x70003aa334` | vtable slot 9: computes 1 - (1 - x)^2 as a float envelope from four fp ops | I |
| `0x70003aa348` | vtable slot 11: computes powf(3.0, x) minus 1.0 | C |
| `0x70003aa374` | empty function, 5 lines: 4-byte body, no operations (vtable `0x70021f67f8` slot 4) | I |
| `0x70003aa378` | empty function, 5 lines: 4-byte body, no operations; one caller (`f_70003af1a0`) | I |
| `0x70003aa37c` | compares two float keys then returns a lookup flag | I |
| `0x70003aa3b8` | returns a 32-bit element of the table at `+0xd0c` indexed by `x0` | I |
| `0x70003aa3c8` | returns the 16-bit field at `+0x4` when it is <= 8, otherwise 1 | I |
| `0x70003aa3d8` | returns table entry at `+0x230` with stride `0x570` for id 1 | I |
| `0x70003aa40c` | classifies id at `+0x4` in 3..8 then calls `f_7000d1e244` | I |
| `0x70003aa494` | writes the id at `+0x4` masked with `0x3f` through `x2` | I |
| `0x70003aa4d4` | when id `+0x4`==4 clears stack slot and reads `+0xcc0` | I |
| `0x70003aa554` | returns 3-bit field from `+0x6` for ids 3 to 8 | I |
| `0x70003aa590` | normalises id at `+0x4` then dispatches among five helpers | I |
| `0x70003aaa30` | wraps `f_70003aa590` with a zeroed stack argument | I |
| `0x70003aaa54` | copies 8-byte descriptor fields at `+0x0`, `+0x4`, `+0x6` | I |
| `0x70003aaa70` | writes tag 3 and packs three flags into `+0x6` | I |
| `0x70003aaa88` | writes tag 8 and initialises floats 0,1,2 at `+0xc80` | I |
| `0x70003aaaa8` | initialises descriptor at `+0xc70` and clears tag at `x0+0x4` | I |
| `0x70003aab18` | packs (`x0` << 6) / `x1` into the 16-bit field at `+0x6` after storing `x9` at `+0x0` | I |
| `0x70003aab2c` | zeroes the 32-bit field at `+0x4`; reached from 49 call sites | I |
| `0x70003aab34` | zeroes header then constructs sub-object at `+0xc` | I |
| `0x70003aac20` | memcpy `0x450` bytes and rewrites masked flag at `+0x38` | C |
| `0x70003aac60` | writes float 0.199 at `+0x38` and constructs at `+0xc` | I |
| `0x70003aaccc` | switches on `+0x8`: tail `f_70003488e0` or writes four fields | I |
| `0x70003aad00` | vtable slot 40 initialiser: writes the constant floats around `+0xc80` (including 0.15f/0.2f and 64... | I |
| `0x70003aae44` | allocates `0x37850`-byte object, sets vtable `+0xb98`, calls `f_70003ab228` | C |
| `0x70003aae8c` | deletes object at `+0xd70` through its vtable and clears pointer | I |
| `0x70003aaec4` | forwards object at `+0xd70` plus 8 to `f_70003abb00` | I |
| `0x70003aaed8` | forwards object at `+0xd70` plus 8 to `f_70003acc60` | I |
| `0x70003aaeec` | forwards object at `+0xd70` plus 8 to `f_70003ad170` | I |
| `0x70003aaf00` | forwards object at `+0xd70` plus 8 to `f_70003ad340` | I |
| `0x70003aaf14` | forwards the `+0xab0` object plus 8 to `f_70003ad91c` | I |
| `0x70003aaf3c` | returns 0 for index -1, else calls `f_7000d1ebb0` swapped | I |
| `0x70003aaf78` | reads `+0xab0`, copies descriptor, writes word at `+0x26f4c` | I |
| `0x70003ab034` | forwards object at `+0xd70` plus 8 to `f_70003aec90` | I |
| `0x70003ab048` | sets vtable `+0xb98` then tails destructor `f_70003ab788` | I |
| `0x70003ab058` | destructor: sets vtable, calls `f_70003ab788` then frees | C |
| `0x70003ab088` | constructs sub-objects at +8 and writes field `+0x40` | I |
| `0x70003ab0f4` | sets vtable `+0xba8` and updates when `+0x458` set | I |
| `0x70003ab11c` | decodes id and flag from `+0x0` then calls five helpers | I |
| `0x70003ab204` | destructor: calls `f_70003ab0f4` then frees | C |
| `0x70003ab228` | constructor zeroing the `+0x26000` region and building subsystems | I |
| `0x70003ab788` | destructor clearing vtable, freeing and calling `f_70003aeef8` | C |
| `0x70003abadc` | deleting destructor: calls `f_70003ab788` then frees | C |
| `0x70003abb00` | large init: memset then builds sub-objects via `f_70003b12a8` | C |
| `0x70003acba0` | queries `+0x1d0` through `f_70003ba9e4` and returns low bit | I |
| `0x70003acc10` | passes a stack out-param to `f_70003ba9e4` on `+0x1d0` | I |
| `0x70003acc60` | builds objects through `f_70003acde0` and `f_70003af2b0` | I |
| `0x70003acde0` | constructs sub-objects, branching on the id at `+0x0` | I |
| `0x70003ad170` | memset clear then releases handles through `f_70005e69d0` | C |
| `0x70003ad340` | copies and rebuilds a descriptor list calling `f_70003ad6fc` | C |
| `0x70003ad6fc` | guarded update calling `f_70003aa590` and three `f_700137d` helpers | I |
| `0x70003ad91c` | initialises from `x1` then calls `f_70003b1cc0` | I |
| `0x70003ad9f0` | event handler comparing `x0-0x3c` and rebuilding via `f_70003acc60` | I |
| `0x70003add90` | large builder calling `f_70003b1374` and constructors | I |
| `0x70003aec6c` | vtable slot 2: writes the object's `+0x26f48` pointer to `x1+0x0` and returns the int at `+0x26f44` | I |
| `0x70003aec90` | releases the slot at `+0x26f44` via `f_70003b0960` and clears it | I |
| `0x70003aed30` | compares descriptors at +8 and returns low flag bit | I |
| `0x70003aee08` | initialises handles and 0.199 floats inside a descriptor | I |
| `0x70003aeef8` | empty function, 5 lines: 4-byte body, no operations; called from the destructor `f_70003ab788` | I |
| `0x70003aeefc` | copies descriptor, calls `f_700135fec0` and `f_700136f790` | C |
| `0x70003af038` | memset `0x1000` bytes at `+0x50` and zero the header | C |
| `0x70003af07c` | empty function, 5 lines: 4-byte body, no operations; three callers (`f_70003ab788`, `f_7000ab6f6c`, f... | I |
| `0x70003af080` | clears `0x1000` bytes then rebuilds via `f_70003af1a0` | C |
| `0x70003af1a0` | walks a source list calling `f_7001878d7c` and `f_7001878d84` | I |
| `0x70003af2b0` | builds a record then tails `f_70003af4d0` | I |
| `0x70003af4c0` | 8-line forwarder with three trap sites: tail-calls `f_70003af4d0` | I |
| `0x70003af4d0` | large builder with memset that returns 1 | C |
| `0x70003afa50` | calls `f_7000568d60` and accumulates into a vector | I |
| `0x70003afc30` | copies descriptors and calls `f_70003afe44` | C |
| `0x70003afe44` | reads descriptor at +8 and calls `f_70003b09e0` | I |
| `0x70003aff80` | big dispatcher over helpers `f_70003aaa54`, `f_70003aaa70`, `f_70003aa590` | I |
| `0x70003b0664` | guards on `+0x170`==`0x14` then calls `f_70003aa40c` | I |
| `0x70003b07c0` | checks the `+0x12` flag then copies a descriptor | I |
| `0x70003b0960` | reads two words from an 8-byte-stride table at index `x1` | I |
| `0x70003b09e0` | computes an angle with acosf from a normalised dot product | C |
| `0x70003b0b30` | guarded dispatch to `f_70003b0c30` on a flag bit | I |
| `0x70003b0c30` | resolves table at `+0x230` and builds via `f_70002803f0` | I |
| `0x70003b12a8` | tests `+0x8`==`0x17` then memcpy and virtual tail dispatch | C |
| `0x70003b1328` | virtual-call thunk: loads the `+0x20` slot of the object's vtable and tail-dispatches to it | I |
| `0x70003b1334` | maps ids `0xe1`..`0xfb`, `0x45` and `0x247` to a bit mask | I |
| `0x70003b1374` | large event builder calling `f_70003b1800` and `f_70003aab2c` | I |
| `0x70003b1800` | builds a sub-record and calls `f_70003aa3d8` | I |
| `0x70003b19d0` | switch on `+0x8`==5 while building a record | I |
| `0x70003b1cc0` | validates through `f_70003b1f50` then builds the record | I |
| `0x70003b1f50` | tests state `+0x258` in `0x25`..`0x28` and inverts the result | I |
| `0x70003b2090` | checks flags at `+0xc` and `+0x38`, calls `f_70003b2140`, stores `+0x8` | I |
| `0x70003b2140` | large record builder driving `f_70003aa3c8` and `f_700165b6d8` | I |
| `0x70003b25ac` | empty function, 5 lines: 4-byte body, no operations (vtable `0x700217bde0` slot 3) | I |
| `0x70003b25b0` | vtable slot 3: on the flag argument calls `f_70003aab2c`, stores the result at `+0x8` and sets bit 0... | I |
| `0x70003b25ec` | vtable slot 4: membership test over ids `0x4b-0x6a` (bitmask) plus `0x13e`/`0x21f`, returning 1 when su... | I |
| `0x70003b2640` | vtable slot 5: returns 6 and hands back the static table at `+0xfb4` through `x1+0x0` | I |
| `0x70003b2654` | vtable slot 6: dereferences the `x5`/`x6` arguments, reads `+0x130` and calls `f_70016703f0`/`f_700028c854` | I |
| `0x70003b28a4` | writes floats 0.199 and 0.1 into a record | I |
| `0x70003b2904` | vtable slot 7: compares the `+0x18` ids of the `x2`/`x3` arguments and calls `f_70016703f0`/`f_70003b2be0` | I |
| `0x70003b2be0` | tests a condition and reports it at `0xc36b`:`0x2cc` | I |
| `0x70003b2c4c` | vtable slot 8: reads `+0x130`/`+0x148`, calls acosf and `f_70003b2d80` | I |
| `0x70003b2d80` | guarded builder using `f_70003aa590` and `f_7001664f40` | I |
| `0x70003b2edc` | empty function, 5 lines: 4-byte body, no operations (vtable `0x700217bea0` slot 3) | I |
| `0x70003b2ee0` | vtable slot 4: id predicate accepting `0x4c`, `0x11a-0x11b`, `0x13f` and `0x290` | I |
| `0x70003b2f20` | vtable slot 5: returns 5 and hands back the static table at `+0xfcc` through `x1+0x0` | I |
| `0x70003b2f40` | vtable slot 6: id-gated (`0x47` up to `0x11a`) handler calling `f_70018c1360` and `f_70003aaa54` | I |
| `0x70003b30a4` | vtable slot 7: works on the entry behind `x1+0x0` and its `+0x110` field, calling `f_700030390c`/f_7000... | I |
| `0x70003b3580` | tests the `+0x10` bit and virtual field `+0xc` against `0x37` | I |
| `0x70003b35ec` | large routine after the same `+0x10` and `0x37` tests | I |
| `0x70003b3650` | vtable slot 8: reads the `+0x148` object and its `+0x110` field, calling `f_7000308260`/`f_7000319dd0` | I |
| `0x70003b3a18` | vtable slot 3: resets `+0x10`/`+0x18` on the flag path, then calls `f_70003aab2c` and `f_70000aa6c0` | I |
| `0x70003b3ba4` | vtable slot 4: id predicate that returns 1 for `0x48`, `0x61` or `0x2c0` and 0 for anything above `0xe1` | I |
| `0x70003b3bdc` | vtable slot 5: returns 4 and hands back the static table at `+0xfe0` through `x1+0x0` | I |
| `0x70003b3bf0` | vtable slot 6: runs `f_700029b5c8`/`f_7001665970` for the 4-argument path, then clears bit 1 of `+0x38` | I |
| `0x70003b3de0` | vtable slot 7: dispatches the `+0x60` vtable slot, calls `f_70000aa6c0`/`f_70003aab2c` and returns 0 | I |
| `0x70003b3eb4` | vtable slot 8: clears bit 1 of `+0x38`, calls `f_7000d45984`/`f_70003aa4d4` and stores `x20` at `+0x8` and... | I |
| `0x70003b45f8` | classifies the id at `+0x4` then calls `f_70003b6160` | I |
| `0x70003b4670` | vtable slot 9: no-op unless the 4th argument is >= 1, then walks the `+0x700` structure and calls f... | I |
| `0x70003b4774` | vtable slot 4: id predicate over `0xe1`/`0xe2`/`0x21f`/`0x2c0`/`0x6c` that returns 1 or 0 | I |
| `0x70003b47b4` | vtable slot 5: returns 5 and hands back the static table at `+0x14` through `x1+0x0` | I |
| `0x70003b47c8` | vtable slot 2: for message id `0xc355` writes 0xc to *`x1` and returns the object base `+0xbf0` | I |
| `0x70003b4800` | vtable slot 6: id-gated handler for values up to `0x21e` (`0x61` arm) calling `f_70018c1360` and f_7000... | I |
| `0x70003b4a68` | vtable slot 3: on the flag path calls `f_70003aab2c`, sets bit 0 of `+0x38` and zeroes the 16-bit `+0x4e` | I |
| `0x70003b4ab4` | vtable slot 7: long per-entry update writing the 16-bit `+0x4` and a 0.2f constant, calls `f_70002a1`... | I |
| `0x70003b4dd0` | vtable slot 9: skips when the 4th argument is < 1, else calls `f_70018c1360`/`f_70003488e0` per entry | I |
| `0x70003b4ed4` | vtable slot 4: two-id predicate, true only for `0xba` and `0xde` | I |
| `0x70003b4ee8` | vtable slot 5: returns 2 and hands back the static table at `+0x178` through `x1+0x0` | I |
| `0x70003b4efc` | vtable slot 6: for id `0xba` converts the `+0x40` index, stores a 0.5f constant and calls `f_7000329c30` | I |
| `0x70003b4fe0` | vtable slot 7: dispatches the `+0x60` slot on the 4th argument, calls `f_70003aab2c` and returns 0 | I |
| `0x70003b50f4` | vtable slot 4: id predicate for `0xbb`, `0xde` and `0x220` (values above `0x11b`) | I |
| `0x70003b512c` | vtable slot 5: returns 4 and hands back the static table at `+0x180` through `x1+0x0` | I |
| `0x70003b5140` | vtable slot 6: handler for id `0x11b` and below, calling `f_700022c478`/`f_7001678648` and `f_70003aab2c` | I |
| `0x70003b5378` | vtable slot 7: for a non-null 4th argument dispatches its `+0x60` slot and matches the `+0x9c` id via... | I |
| `0x70003b5548` | unreachable trap stub: 6 lines, 8-byte body, 1 `rt_udf` site, no operations | I |
| `0x70003b5550` | vtable slot 9: guarded by the 4th argument >= 1, walks the `+0x700` list and calls `f_700143cbe0` the... | I |
| `0x70003b5640` | vtable slot 4: 64-bit bitmask test over ids `0x3c-0x64` plus `0xbc` and `0x13e` | I |
| `0x70003b56bc` | vtable slot 5: returns 0xb and hands back the static table at `+0x190` through `x1+0x0` | I |
| `0x70003b56d0` | vtable slot 6: id-gated (`0xfa`..`0x223`) handler calling `f_70000c3780`/`f_70001c8500` and reading f_700... | I |
| `0x70003b5d0c` | vtable slot 7: dispatches the `+0x60` slot on the 3rd argument and checks the result's `+0x9c` field... | I |
| `0x70003b5dd4` | vtable slot 8: calls `f_70016703f0` then tail-dispatches the `+0xf8` slot of the `+0x688` object with `x1`=1 | I |
| `0x70003b5e00` | vtable slot 9: guarded (`x3` >= 1) walk over the `+0x688` object, calling `f_70016703f0` and `f_7001664f40` | I |
| `0x70003b5f54` | vtable slot 4: single-id predicate, true only for id `0xb9` | I |
| `0x70003b5f60` | vtable slot 5: returns 1 and hands back the static table at `+0x1bc` through `x1+0x0` | I |
| `0x70003b5f74` | vtable slot 6: for id `0xb9` reads the `+0x40` index and the `+0x6a8` object, calling `f_700016bdd8` and... | I |
| `0x70003b6058` | vtable slot 4: single-id predicate, true only for id `0xd2` | I |
| `0x70003b6064` | vtable slot 5: returns 1 and hands back the static table at `+0x1c0` through `x1+0x0` | I |
| `0x70003b6078` | vtable slot 6: for id `0xd2` calls `f_70003aab2c` and stores its result at `+0x8` | I |
| `0x70003b60b0` | vtable slot 3: flag-gated update reading the `+0x350` counter of the `+0x148` object after `f_70016703f0` | I |
| `0x70003b612c` | vtable slot 7: 18-line body with two trap sites that calls `f_70003b6160` and returns 0 | I |
| `0x70003b6160` | guarded build path over `f_70003aab2c` and `f_70003bae18` | I |
| `0x70003b6500` | unreachable trap stub: 8 lines, 16-byte body, 3 `rt_udf` sites, no operations | I |
| `0x70003b6510` | vtable slot 9: walks entries while the 4th argument >= 1, calling `f_70003aa3d8`/`f_70003aa4d4` and f... | I |
| `0x70003b65e4` | reads `+0x148`, passes stack out-params, calls `f_70003b2d80` | I |
| `0x70003b6694` | vtable slot 4: clears bit 4 of the id and accepts `0x3f` (`0xef` masked) or `0xea` | I |
| `0x70003b66ac` | vtable slot 5: returns 3 and hands back the static table at `+0x1c4` through `x1+0x0` | I |
| `0x70003b66c0` | vtable slot 6: two-arm handler for ids `0x3f` and `0xea`, calling `f_7000349ad8` and `f_70003aab2c` | I |
| `0x70003b68e8` | vtable slot 3: flag-gated range check of the `+0x310` counter against 0xb..0xd, then `f_70003aab2c` | I |
| `0x70003b6958` | vtable slot 7: large update (402 lines, 9 indirect calls) that sets bit 1 of `+0x38` and calls f_70... | I |
| `0x70003b6f00` | vtable slot 8: turns two float compares into flag vectors and calls `f_700137cdd4`/`f_700135c6fc` | I |
| `0x70003b73e0` | vtable slot 9: guarded (`x3` >= 1) per-entry update calling `f_70013f8778`, `f_70001852e4` and `f_700146`... | I |
| `0x70003b76b0` | vtable slot 3: checks the `+0x8` counter of the `x2+0x148` object against 0 and 5, then `f_70003aab2c` | I |
| `0x70003b773c` | vtable slot 7: dispatches the `+0x60` slot on the 4th argument, reads `+0x258` and calls `f_7001468f04`... | I |
| `0x70003b7a18` | vtable slot 4: ORs three equality tests (`0x2ad`, `0xfa`, `0x3c`) into one bool result | I |
| `0x70003b7a38` | vtable slot 5: returns 3 and hands back the static table at `+0x1d0` through `x1+0x0` | I |
| `0x70003b7a4c` | vtable slot 6: for id `0x2ad` builds the record at `+0x6a8` and calls `f_70001b1e74` and `f_700135027c` | I |
| `0x70003b7c0c` | vtable slot 7: reads the float at `x5+0x8` and yields 1 or 2 from two float compares; calls f_70018... | I |
| `0x70003b80e0` | vtable slot 8: when bit 1 of the `+0x38` byte is clear, tail-calls `f_7001664f40` with the object's +... | I |
| `0x70003b8120` | vtable slot 9: per-entry handler calling `f_7001664f40` and `f_7000d1e7b8` with the argument's index | I |
| `0x70003b8630` | vtable slot 7: dispatches the `+0x60` slot of the 4th argument and calls `f_7001468f04`/`f_70014699e0`/... | I |
| `0x70003b874c` | slot 7 of vtable `0x700217c320`: same shape as its twin, `+0x60` dispatch on `x4` then `f_7001468f04`/f_7... | I |
| `0x70003b8868` | vtable slot 4: returns 1 for the ids `0xea` and `0x3f` | I |
| `0x70003b887c` | vtable slot 5: returns 2 and hands back the static table at `+0x1dc` through `x1+0x0` | I |
| `0x70003b8890` | vtable slot 6: id-gated (`0x3f`/`0xea`) handler calling `f_7000184960` and `f_7000349ad8` | I |
| `0x70003b8b0c` | vtable slot 7: dispatches the `+0x60` slot on `x1+0x0` and tests the `+0x7` byte against 2; calls f_700... | I |
| `0x70003b8e70` | vtable slot 8: reads `+0xd0` and the `+0x148` object, then ORs 2 into the `+0x38` flags of the entry | I |
| `0x70003b9490` | drives six f_700146xxxx helpers in sequence | I |
| `0x70003b9600` | vtable slot 9: per-entry update calling `f_70000a77f0`/`f_700165c5a8` and `f_7000349ad8` | I |
| `0x70003b984c` | vtable slot 2: for message id `0xc35a` writes 8 to *`x1` and returns the object base `+0xd10` | I |
| `0x70003b9878` | vtable slot 3: on the flag path calls `f_70003aab2c`, stores a 0.2f constant and sets bit 0 of `+0x38` | I |
| `0x70003b98f4` | vtable slot 4: single-id predicate, true only for id `0x224` | I |
| `0x70003b9900` | vtable slot 5: returns 1 and hands back the static table at `+0x2a8` through `x1+0x0` | I |
| `0x70003b9920` | vtable slot 6: for id `0x224` calls `f_7000d1e7b8` and `f_70018c1360` | I |
| `0x70003b9a2c` | vtable slot 3: flag path comparing the `+0x44` index with `f_7000d1e7b8`'s result, then tail-calls f_... | I |
| `0x70003b9d30` | vtable slot 4: ORs equality tests for ids `0xfa`, `0xd2` and `0x6d` | I |
| `0x70003b9d50` | vtable slot 5: returns 3 and hands back the static table at `+0x2ac` through `x1+0x0` | I |
| `0x70003b9d70` | vtable slot 6: three-arm id handler (`0x6d`, `0xd2`, `0x61`) calling `f_70016703f0` and `f_7000165f30` | I |
| `0x70003b9fb8` | vtable slot 7: virtual dispatch on `x1+0x0` then calls `f_700146a1f4`/`f_700018c0e4` to apply the entry | I |
| `0x70003ba178` | vtable slot 8: skips when bit 1 of the `+0x38` byte is set, else calls `f_700166fe20` and `f_70003aab2c` | I |
| `0x70003ba24c` | vtable slot 4: single-id predicate, true only for id `0x211` | I |
| `0x70003ba258` | vtable slot 5: returns 1 and hands back the static table at `+0x2b8` through `x1+0x0` | I |
| `0x70003ba270` | vtable slot 6: for id `0x211` uses `f_7000d1e7b8`'s index (`x7` >= 1) and calls `f_70003488c8` | I |
| `0x70003ba328` | vtable slot 7: calls `f_7000d1eaf4` then dispatches the `+0x60` slot of the 5th argument, plus f_7000... | I |
| `0x70003ba410` | vtable slot 9: walks entries while the 4th argument >= 1, calling `f_7001678648`/`f_700166a51c` and f... | I |
| `0x70003ba5d8` | vtable slot 3 (vtable `0x700217c500`): on the flag path sets bit 1 of `+0x38`, stores a 0.2f constant... | I |
| `0x70003ba654` | vtable slot 7: two virtual dispatches (`+0x60` on the 4th argument and on `x20`), returns 0 when eith... | I |
| `0x70003ba6cc` | vtable slot 3: when the `+0x108` pointer passes `f_70002c5970`, stores a 0.5f constant and calls f_70... | I |
| `0x70003ba724` | vtable slot 4: bitmask test over ids `0x4c-0x61` plus `0x22a`, returning 1 or 0 | I |
| `0x70003ba758` | vtable slot 5: returns 4 and hands back the static table at `+0x2bc` through `x1+0x0` | I |
| `0x70003ba770` | vtable slot 6: two-arm handler (`0x22a`, `0x61`) calling `f_70003aa4d4` and `f_7001669da8` | I |
| `0x70003ba9e4` | copies a descriptor from `+0x10` then classifies its id | I |
| `0x70003baa84` | vtable slot 4: 64-bit bitmask test over ids `0x98-0xc1` plus `0x23b` | I |
| `0x70003baad8` | vtable slot 5: returns 6 and hands back the static table at `+0x2cc` through `x1+0x0` | I |
| `0x70003baaec` | vtable slot 6: id-gated (`0x98`, `0xc0`, up to `0x13e`) handler calling `f_70002803f0`/`f_700028f77c` | I |
| `0x70003bac38` | queries three getters, builds an object, then frees it | C |
| `0x70003bad6c` | deleting destructor slot 1 of vtable `0x700217bde0`: tail-calls operator delete | C |
| `0x70003bad70` | vtable slot 2: zeroes *`x1` when the pointer is non-null and returns 0 | I |
| `0x70003bad80` | vtable slot 4 stub: returns 0 (single move of the zero register) | I |
| `0x70003bad88` | vtable slot 5 stub that always returns 0 | I |
| `0x70003bad90` | constant stub: slot 6 of vtable `0x700217bde0` returns 0 | I |
| `0x70003bad98` | vtable slot 7 stub returning the zero constant | I |
| `0x70003bada0` | empty function, 5 lines: prologue and return only (vtable slot 8) | I |
| `0x70003bada4` | empty function, 5 lines: prologue and return only (vtable slot 9) | I |
| `0x70003bada8` | deleting destructor stub: tail-calls operator delete (vtable slot 1) | I |
| `0x70003badac` | deleting destructor stub for vtable `0x700217bea0`: operator delete tail call | I |
| `0x70003badb0` | frees this through operator delete and returns (tail call) | I |
| `0x70003badb4` | scalar deleting destructor: tail `f_70005b19d0` (free) | I |
| `0x70003badb8` | operator delete tail stub for vtable `0x700217bfc0` | I |
| `0x70003badbc` | empty function, 5 lines: prologue and return only (slot 3 of vtable `0x700217bfc0`) | I |
| `0x70003badc0` | virtual destructor body: tail call to operator delete | I |
| `0x70003badc4` | deleting destructor tail stub (free) for vtable `0x700217c080` | I |
| `0x70003badc8` | frees the object via operator delete in a tail call | I |
| `0x70003badcc` | deleting destructor stub, vtable `0x700217c140` slot 1 | I |
| `0x70003badd0` | operator delete tail stub (slot 1 of vtable `0x700217c1a0`) | I |
| `0x70003badd4` | virtual deleting destructor: tail-calls free | I |
| `0x70003badd8` | releases the object with operator delete and returns | I |
| `0x70003baddc` | deleting destructor tail stub for vtable `0x700217c2c0` | I |
| `0x70003bade0` | operator delete tail stub, vtable `0x700217c320` slot 1 | I |
| `0x70003bade4` | frees the derived object through operator delete (tail) | I |
| `0x70003bade8` | deleting destructor stub for vtable `0x700217c3e0` | I |
| `0x70003badec` | tail-calls operator delete to destroy the object | I |
| `0x70003badf0` | operator delete tail stub, slot 1 of vtable `0x700217c4a0` | I |
| `0x70003badf4` | deleting destructor stub (free) for vtable `0x700217c500` | I |
| `0x70003badf8` | empty function, 5 lines: prologue and return only (slot 0 of vtable `0x700217bde0`) | I |
| `0x70003badfc` | last deleting destructor stub in the block: tail `f_70005b19d0` (free) | I |
| `0x70003bae00` | constructor: stores the vtable pointer (image base `+0x5c0`) into `+0x0` | I |
| `0x70003bae14` | deleting destructor for the object built at `0x70003bae00`: operator delete tail | I |
| `0x70003bae18` | indexes the table at `+0x9e8` by the `+0x10` field | I |
| `0x70003baea0` | initialises a `0x30`-byte block at `+0xd80` with packed constant values | I |
| `0x70003baef8` | indexed getter: returns table entry `LD32[x0+0x10]` from the array at `+0xd48` | I |
| `0x70003baf0c` | zeroes eight fields then tails `f_70003baf6c` | I |
| `0x70003baf6c` | registers ids `0x41`/`0x59` via `f_70005e6830`, tails `f_70003bb2b0` | I |
| `0x70003bb2ac` | one-instruction forwarder to `f_70003bb2b0` (tail call) | I |
| `0x70003bb2b0` | unregisters ids `0x41`, `0x59` and `0x2a3` | I |
| `0x70003bb54c` | zeroes the header, calls `f_70003bb580` then tails `f_7000413844` | I |
| `0x70003bb580` | query-type dispatch: calls `f_7001824b74`(`0x13`) then a virtual callback | I |
| `0x70003bb770` | large state-machine step writing flag `+0xd8` | I |
| `0x70003bb944` | clears the 64-bit field at `+0x0` of `x0` | I |
| `0x70003bb94c` | dispatch shell: guard-calls `f_70000a7f40`/`f_70000a86a0` then `f_70000a8190` and `f_70003bb580` | I |
| `0x70003bbc70` | 5232B handler called from `f_70003bb94c`: calls `f_700032a000` and `f_70003c045c` with 9 indirect dispa... | I |
| `0x70003bd0e0` | 6072B handler: reads `LD64[x1+0x10]` then ORs `0x10000000` into the flag word at `+0xd8` | I |
| `0x70003be898` | large routine calling three getters then `f_700183ac6c` | I |
| `0x70003beb2c` | gathers token progress through f_700044xxxx helpers into an event | I |
| `0x70003bec78` | guards on `x3`<=`0x3b` then queues an event via `f_700042fb14` | I |
| `0x70003bedec` | prepares four arguments for `f_70003bec78` | I |
| `0x70003bf1e0` | builds an event with `f_7000203b5c` then calls `f_70003bec78` | I |
| `0x70003bf420` | builds an event with `f_7000203b7c` then calls `f_70003bec78` | I |
| `0x70003bf550` | checks two predicates then posts via `f_70005e6b40` | I |
| `0x70003bf5dc` | normalises float `+0x624` by the count at `+0x628` | I |
| `0x70003bf600` | 1280B formatter that bails on the `f_70000a7f40`/`f_70000a86a0` guards, then builds the `/135+` text | C |
| `0x70003bfb00` | decodes a 2-bit type from bits of `x1+0x21` into `+0x20` | I |
| `0x70003bfc10` | large routine: getters then `f_70002e2348` | I |

</details>
<details>
<summary><code>0x70003c0000</code> to <code>0x70003fffff</code> · 1,019 functions</summary>

| Address | Role | Tag |
|---|---|---|
| `0x70003c03a4` | computes flag word at `+0xcc` then calls `f_70006b3748` | I |
| `0x70003c045c` | tests bits 1..4 of the byte at `+0xcc`, calls `f_70001b1ffc` on the `+0x6a8` object, rewrites `+0xcc` | I |
| `0x70003c05b4` | builds audio call arguments from getters with `f_700166a51c` | I |
| `0x70003c07b0` | returns the `0x104`-stride array element at `+0xf4` for index below 5 | I |
| `0x70003c07d0` | clears the `0x104`-stride entry at `+0x1f4` via memset | C |
| `0x70003c07f0` | walks a `0x5cf8`-byte STAD block at `x0+0x4`, then tail-calls memset to clear it | C |
| `0x70003c08d0` | memset `0x320` bytes at `+0x5d88` then a big rebuild | C |
| `0x70003c0920` | sprintf-builds `STAD_` names with the `.bin` suffix inside the `RTTS_AHD` folder and loads them | C |
| `0x70003c137c` | memset `0x5cf8` bytes at `+0x4` then calls `f_70003c0920` | C |
| `0x70003c13c4` | large handler over the `+0x4010` region calling `f_70003c28c0` | I |
| `0x70003c23f0` | indexes `0xd48`-stride records and updates one | I |
| `0x70003c28c0` | per-record setup with memset over the `0xd48`-stride array | C |
| `0x70003c39ec` | returns this plus `0x5d40` | I |
| `0x70003c3a00` | per-record update for record index up to 6 | I |
| `0x70003c3bb0` | range-tests `x0` against `0x11d` and `0x11e`..`0x13e` and handles the batter-increment message | C |
| `0x70003c3e80` | registers event ids `0x60` and `0x2a2` | I |
| `0x70003c3fdc` | unregisters event ids `0x60` and `0x2a2` | I |
| `0x70003c4100` | checks a global then raises the `f_7001868870` event | I |
| `0x70003c4228` | runs `f_70000bb658` then `f_70003c4100` | I |
| `0x70003c4254` | registers id `0x21a` and continues into `f_70000e3894`/`f_70003c4b18` | I |
| `0x70003c42a0` | handles events `0x21a` and `0x20e`, filling a payload with `plate_appearance_id`, `pitcher_id` and... | C |
| `0x70003c4b18` | unregisters ids `0x21a` and `0x20e` | I |
| `0x70003c4b54` | registers ids `0x17d` and `0x121` then a long body | I |
| `0x70003c4cb0` | per-frame update dispatch: calls `f_70002e2348`, then the fatigue-slider helper `f_70003c5680` | C |
| `0x70003c5420` | unregisters ids `0x17d` and `0x121` then a long body | I |
| `0x70003c553c` | empty function, 5 lines: prologue and return only (vtable `0x700217c620` slot 0) | I |
| `0x70003c5540` | operator delete tail stub, slot 1 of vtable `0x700217c620` | I |
| `0x70003c5544` | reads bit 0 of `+0x35` and tail-calls `f_70017c23a0` with 0xc when set, 0xa otherwise | I |
| `0x70003c5584` | sets `x0` = 9 and tail-calls `f_70000a8470` | I |
| `0x70003c558c` | queries `f_70000a88e0` with id 0xa and returns the inverted low bit | I |
| `0x70003c55ac` | dispatches through vtable slot `+0xf8`, then tail-dispatches `+0x100` when the first call says true | I |
| `0x70003c5604` | pass-through tail call to `f_70000aa8d0` | I |
| `0x70003c5608` | tail call to `f_70000a7fb0` (vtable slot 7 accessor) | I |
| `0x70003c560c` | tail call to `f_70000a7fa0` as the slot 8 accessor | I |
| `0x70003c5610` | tests global flag `0x39` and returns `0x100000000` when set, 0 when clear | I |
| `0x70003c5648` | same pattern for flag `0x3d`: queries `f_70000bbd60`/`f_70000bc860` and returns `0x100000000` if set | I |
| `0x70003c5680` | logs the fatigue slider value with the fatigue message and calls `f_70003c5a00` | C |
| `0x70003c5a00` | tests the `+0x72` flag bits (mask `0xe0`) and reports the long-relief fatigue warning | C |
| `0x70003c5aec` | registers ids `0x220`/`0x213` and stores a count at `+0x34` | I |
| `0x70003c5bb8` | accumulates float `+0x3b4` into `+0x30` | I |
| `0x70003c5ec0` | unregisters ids `0x220`, `0x213` and `0xfa` | I |
| `0x70003c5f3c` | lazily allocates and constructs the object at `+0xdb0` | C |
| `0x70003c5f84` | destroys and frees the object at `+0xdb0` | C |
| `0x70003c5fc0` | returns positive float `+0x30` of the object at `+0xdb0` | I |
| `0x70003c5ff0` | copies the non-negative `+0x10` field of the `+0xdb0` object | I |
| `0x70003c603c` | copies the non-negative `+0xc` field of the `+0xdb0` object | I |
| `0x70003c6070` | returns the `+0x34` float or resets it to -1 | I |
| `0x70003c60a0` | initialises a constant block at `+0xdb8` with packed colour immediates and a zero at `+0xdc8` | I |
| `0x70003c60f0` | iterates an object list calling five `f_7000348` helpers | I |
| `0x70003c63e0` | warns that the stream is not enabled for incoming stream; Canceling transition. before the `+0x20`... | C |
| `0x70003c64e0` | handles opcodes `x0`>=0xc using the table at `+0x6b8` | I |
| `0x70003c65e8` | releases the buffer at `+0x8` through `f_70005b30e0` | C |
| `0x70003c6620` | computes vector differences of `x0`, `x1`, `x2` and tests the sign | I |
| `0x70003c6850` | initialises quad fields at `+0x120` with -1.0 and state 2 | I |
| `0x70003c6920` | resets fields, writes 1.0 at `+0x9c` and state 2 | I |
| `0x70003c69d0` | resets a node then calls `f_70003cbfd0`, `f_70003c6dc0`, `f_70003c6e20` | I |
| `0x70003c6d40` | walks the node list at `+0x8` calling `f_70003c6dc0` | I |
| `0x70003c6dc0` | stores `x1` at `+0x28` and resets the list when `+0x38` set | I |
| `0x70003c6e20` | tests `+0x28` non-zero with state `+0x0` equal to 2 | I |
| `0x70003c6e94` | returns 10000 when `+0xb8` unset, else the `+0x28` lookup | I |
| `0x70003c6ed0` | returns the node id from `+0x28` unless state is 2 | I |
| `0x70003c6ef4` | updates the effect node at `+0xe0` via `f_70003c7164` and `f_70003c73d4` | I |
| `0x70003c70ec` | reports true when `+0xb8` is zero, exposing the `+0x94` float | I |
| `0x70003c7104` | combines `+0xc4` and `+0xc8` state tests into one flag | I |
| `0x70003c7128` | virtual dispatch through the `+0x38` node vtable slot `+0x50` | I |
| `0x70003c7164` | long float computation over the node with no callees | I |
| `0x70003c73d4` | drives sub-updates on `+0xe0` then a virtual tail call | I |
| `0x70003c74f4` | thunk: loads the object at `+0xe0` and dispatches its vtable slot `+0x30` | I |
| `0x70003c7504` | returns field `+0x8` with 0.25f default | I |
| `0x70003c7570` | returns field `+0xc` with 0.25f default | I |
| `0x70003c75dc` | returns `+0x4c` or `+0x50` from the nested `+0x28` node state | I |
| `0x70003c764c` | returns the 32-bit value at `+0xbc` as a float | I |
| `0x70003c7654` | returns the 32-bit float field at `+0x4c` | I |
| `0x70003c765c` | returns the 32-bit float field at `+0x50` | I |
| `0x70003c7664` | fma of `+0xbc` and `+0xa0` gated by a flag | I |
| `0x70003c76b0` | tests `+0xbc` against a scaled constant | I |
| `0x70003c76f0` | reads `+0xb8` and `+0x94` and returns a float pair | I |
| `0x70003c77b4` | resets `+0xc0`, `+0xbc`, `+0xa0` from `+0xc4`/`+0xc8` state | I |
| `0x70003c7804` | zeroes the 32-bit field at `+0xa0` | I |
| `0x70003c7810` | copies 32 bytes of `x1` into `+0x48`..`+0x60` then `f_70003c7a38` | I |
| `0x70003c7a38` | long float update ending in `f_70003c7f40` | I |
| `0x70003c7f40` | effects update calling `f_70003cc63c` | I |
| `0x70003c8588` | builds a node then calls `f_70003c90c0` | I |
| `0x70003c8948` | guarded update storing a value at `+0x54` | I |
| `0x70003c8adc` | guarded update over the `x1` record | I |
| `0x70003c8cb0` | iterates with `f_70013a9440` and `f_70013acf20` | I |
| `0x70003c90c0` | computes 1-ratio and writes normalised fields `+0x28`, `+0x2c` | I |
| `0x70003c91d0` | top-level curve setup calling `f_70003c9600` | I |
| `0x70003c9600` | large routine: memcpy plus atan2f angle computation | C |
| `0x70003ca180` | evaluates a curve node via `f_70003cb7d4` | I |
| `0x70003ca3e0` | evaluates a curve node then `f_70003c6620` | I |
| `0x70003ca6e0` | searches the list of entries at `+0x20` for a match | I |
| `0x70003ca780` | initialises outputs to 100000.0f and 0, then scans entries | I |
| `0x70003ca898` | returns pointer to member at offset `0xcc` | I |
| `0x70003ca8a0` | tests sound pointer `+0x40` and value `+0xd8` against 3 | I |
| `0x70003ca904` | returns 16-bit field at `+0x30` behind pointer `+0x40` | I |
| `0x70003ca940` | scans count `+0x18` array `+0x20`, writes 16-bit fields | I |
| `0x70003ca9c4` | forwards pointer at `+0x30` to `f_70003cc040` | I |
| `0x70003ca9e0` | iterates (`+0x8` shr 3) entries calling `f_70003cabc0` | I |
| `0x70003cabc0` | large per-entry update calling hooks `f_70013f01b0` and `f_70013f0190` | I |
| `0x70003cb100` | loops count `+0x18` over array `+0x30` via `f_70003cbc28` | I |
| `0x70003cb270` | dispatches on state `+0x0`, calls `f_70003cb100` | I |
| `0x70003cb390` | computes vector math from `x1` floats, sets state 4 | I |
| `0x70003cb7d4` | builds float quad from `x1` and pointer `+0x8` | I |
| `0x70003cb948` | empty function, 5 lines: prologue and return only (single caller) | I |
| `0x70003cb94c` | tests float at `+0x14`, returns 0 to 2 | I |
| `0x70003cb984` | empty body, returns immediately | H |
| `0x70003cb990` | calls `f_70003cbc1c` for index `+0x18`, caches pointer at `+0x18` | I |
| `0x70003cba30` | fills the constant block at `+0x410` (1.0f pairs) and stores the `Speed And Look` table pointer at... | C |
| `0x70003cbb6c` | returns 0 when `x1` or `x2` is null, otherwise calls `f_70003c6850` and `f_70003c69d0` | I |
| `0x70003cbbf8` | picks table 2 or 3 by flags, returns element `x1` | I |
| `0x70003cbc1c` | indexed getter: returns the pointer at `[x0+0x30][x1]` | I |
| `0x70003cbc28` | returns element `x1` of pointer array at `+0x40` | I |
| `0x70003cbc40` | validates `+0x28` flag then compares entries via `f_70003cb94c` | I |
| `0x70003cbe30` | advances cursor at `+0x10` and dispatches through `f_70003cb270` | I |
| `0x70003cbfd0` | copies `0x400` bytes then runs `f_70003cbe30` and `f_70003cbc40` | I |
| `0x70003cc040` | clamps requested count against field `+0x28` | I |
| `0x70003cc090` | resets iterator and zeroes fields `+0x0` to `+0x18` | I |
| `0x70003cc110` | unpacks a blend-graph buffer, printing the `BlendGraphDb`::Unpack complaint when the header is wrong | C |
| `0x70003cc20c` | empty function, 5 lines: prologue and return only (vtable `0x70021f5a28` slot 4) | I |
| `0x70003cc210` | returns the constant 9 | I |
| `0x70003cc218` | zeroes the pointer fields at `+0x0`, `+0x8`, `+0x10` and the byte at `+0x18` | I |
| `0x70003cc228` | frees buffer at `+0x0` through `f_70003ce234` then free | I |
| `0x70003cc290` | returns sizes `0x18`/`0x14`/`0x100` when bit 14 set | I |
| `0x70003cc314` | skips record: `x0` += `0x20` plus length from `+0x8` | I |
| `0x70003cc390` | claims slot tagged `0xaa` at `+0x18` via `f_70003ce900` | I |
| `0x70003cc4fc` | appends to `0x18`-stride array at `+0x28` via `f_70003ce900` | I |
| `0x70003cc550` | validates header `+0x4` <= `0x80`, reads 16-bit `+0xc` | I |
| `0x70003cc5e0` | checks index `x1` against record `+0x10` when arg is not 5 | I |
| `0x70003cc63c` | returns slot `x1` mod count from array `+0x20`, `0x18` stride | I |
| `0x70003cc660` | returns bit 5 of byte `+0x9` behind record `+0x10` | I |
| `0x70003cc6c0` | clears byte `+0x18` and stores pointer delta at `+0x10` | I |
| `0x70003cc738` | packs two floats from `x1` with sign bit into `x2` | I |
| `0x70003cc824` | converts float at `x0+0xc` to 15-bit int at `x1+0x6` | I |
| `0x70003cc8d0` | derives two outputs from bit 20 of `+0x8` using 1/60 | I |
| `0x70003cc914` | returns 1 or 2 from bit 4 of byte `+0xa` | I |
| `0x70003cc93c` | voice parameter dispatch to `f_70003ccc18`, `f_70003cd010`, `f_70003cd3b0` | I |
| `0x70003ccc18` | distance and gain computation using sqrtf | I |
| `0x70003cd010` | distance based parameters with sqrtf and global `+0x3d8` | I |
| `0x70003cd3b0` | decodes flag `0x80000` branch returning 1 | I |
| `0x70003cd5c4` | unpacks three 12-bit fields into floats at `x1` | I |
| `0x70003cd608` | multiplies two float pairs and stores float3 at `x0` | I |
| `0x70003cd6c0` | decodes flag `0x80000` branch, returns 1 | I |
| `0x70003cd8c8` | checks flag bits `0x80000` and 13, zeroes output `x4` | I |
| `0x70003cdab8` | copies 12 bytes at `+0x14` and `+0x1c` to `x1` | I |
| `0x70003cdacc` | calls `f_70003cc93c` with flag 1, stores result | I |
| `0x70003cdb10` | conditionally clears `0x828`-byte state block with memset | I |
| `0x70003cde78` | tail-calls memset to clear `0x828` bytes at `x0` | I |
| `0x70003cde84` | handles entries with flag bit 13 or `0x80000` set | I |
| `0x70003ce030` | returns the 32-bit float field at `+0x14` | I |
| `0x70003ce038` | tests bits 13 and 14 of the flag word at `+0x8` and prints the BAD ANIM programmer complaint | C |
| `0x70003ce234` | empty function, 5 lines: prologue and return only (2 callers) | I |
| `0x70003ce238` | frees buffer at `+0x20` | I |
| `0x70003ce248` | replaces buffer `+0x20` with operator new[] of `x1` | I |
| `0x70003ce290` | linear search of `0x18`-stride array `+0x20`, returns `0xff` | I |
| `0x70003ce320` | lookup entry by index in `0x18`-stride array at `+0x20` | I |
| `0x70003ce390` | reassigns array `+0x20` and count `+0x18` | I |
| `0x70003ce434` | returns the pointer field at `+0x20` | I |
| `0x70003ce43c` | stores `x1` into `+0x20` and `x2` into `+0x18` | I |
| `0x70003ce448` | tests whether masked value equals 6 or 8 | I |
| `0x70003ce470` | maps values 6 to 8 through table `+0x6ec`, 9 becomes 8 | I |
| `0x70003ce4a0` | dispatches on state `+0x0` == 3, calls `f_70003cc390` | I |
| `0x70003ce568` | lazy singleton init guarded by `__cxa_guard_acquire`, reads `+0xc80` | I |
| `0x70003ce690` | lazy singleton init also requiring `x3` >= 1 | I |
| `0x70003ce790` | clears the byte at `+0x0` and the 16 bytes at `+0x100` | I |
| `0x70003ce79c` | empty function, 5 lines: prologue and return only (callers `0x700179e340`, `0x700179e530`) | I |
| `0x70003ce7a0` | sets capacity `+0x104`, buffer `+0x108` and count `+0x100` | I |
| `0x70003ce7f8` | bounds-checked element `x1` of array `+0x108` with tag bit | I |
| `0x70003ce830` | returns 32-bit element `x1` of array at `+0x108` | I |
| `0x70003ce860` | scans `0x5000` bytes in steps of 4 for `0xaaff` marker | I |
| `0x70003ce8b0` | compares 16-bit `+0xa` and walks `0x20`-stride records | I |
| `0x70003ce900` | 1632B state dispatcher: calls `f_70003cef60`, `f_70003cf510`, `f_70003cf790`, `f_70003cf240` | I |
| `0x70003cef60` | ordered comparison of 32-bit keys at `+0x0` for insert | I |
| `0x70003cf240` | node insert helper reading count header at `-0x18` | I |
| `0x70003cf510` | stores a 16-byte key pair at `x8` | I |
| `0x70003cf790` | rebalances range `x0`..`x1`, element count `x1`-`x0` over 8 | I |
| `0x70003cfac0` | compares nodes by key and calls `f_70003cef60` | I |
| `0x70003cfc70` | recursive node compare and rebalance wrapper | I |
| `0x70003cfea0` | binary search over node array calling `f_70003d0160` and `f_70003d03a0` | I |
| `0x70003d0160` | binary-search step computing midpoint between `x0` and `x3` | I |
| `0x70003d03a0` | binary-search step with `0x18`-stride elements | I |
| `0x70003d04e8` | unpacks three 12-bit fields from `x1` into floats | I |
| `0x70003d0578` | unpacks 16-bit fields and normalises with sqrtf | I |
| `0x70003d0694` | unpacks three 21-bit fields, normalises with sqrtf | I |
| `0x70003d07cc` | zeroes `0x30`-byte struct then copies key at `+0x30` | I |
| `0x70003d0808` | converts three 16-bit shorts at `x1` into scaled floats | I |
| `0x70003d0838` | constructs music object, naming it via `f_70003e2400` and `f_70003d4110` | C |
| `0x70003d08b8` | returns the global pointer cached at `+0xee0` (46 callers) | I |
| `0x70003d08c8` | lazily creates the `Music` object at `+0xee0` and stores it there | C |
| `0x70003d0924` | looks up object then calls `f_70003e1fd8` and `f_70005e6830` | I |
| `0x70003d09b4` | loads the `MUSIC` audio bank: copies the name, calls `f_70003e1d00` then the `MUSIC` marker loader | C |
| `0x70003d0d4c` | stores `x8` into the 32-bit field at `+0x74` | I |
| `0x70003d0d60` | opens and registers the `MUSIC` bank files (marker, table, control, stream) and sets the `+0x319` m... | C |
| `0x70003d0f34` | manual stop path moving fade state to `WAITIN` | C |
| `0x70003d0fe4` | stops pending manual sounds in a loop until none | C |
| `0x70003d1460` | reads 16-bit count at `+0x528` and calls `f_70003d4960` | I |
| `0x70003d1578` | copies byte `+0x5` into `+0x2c` then continues into `f_70003d2734` | I |
| `0x70003d15a4` | registers the `MLBAudio_FE` channel together with the `SL_EXIT_STOP_ALL` request name | C |
| `0x70003d15e4` | handles stop/fade request codes `0x1e`, `0x1f` and `0x21` through the fade helper calls | I |
| `0x70003d180c` | opens Audio bank by name and sets state 3 | C |
| `0x70003d1974` | stops sound when request byte `+0x1` set and state 3 | C |
| `0x70003d1ae8` | conditional fade or stop from request bytes `+0x0` and `+0x11` | I |
| `0x70003d1bd0` | sends `0x111` request struct through `f_70005e6b40` | I |
| `0x70003d1c3c` | copies byte at `x1` to `x2+0x1b` | I |
| `0x70003d1c48` | handles fade request value 2 by moving to `WAITIN` | C |
| `0x70003d1e3c` | checks command `0x25c` and tail-calls `f_70003de84c` | I |
| `0x70003d1e88` | checks command `0x25a` and tail-calls `f_70003e97f4` | I |
| `0x70003d1eec` | handles request `0xaf` on the `MLBAudio_FE No Music` channel, calling `SCREAM` `f_7001aa2790` | C |
| `0x70003d1f24` | handles command `0x298` with flag 1 by issuing stop | C |
| `0x70003d2054` | handles state 4 with request bytes via `f_70003d94e0` | I |
| `0x70003d20a4` | shuts the music path down: `f_70003d3e5c` on `+0xbe0`, then `f_70005e69d0`(`0x1c`, [`+0x480`]) and `f_70003e`... | I |
| `0x70003d22b0` | fade wrapper calling `f_70003df4b8` with zeroed vector | I |
| `0x70003d23a4` | queries `f_7001824b74` result against 8 and returns match | I |
| `0x70003d24a0` | reserves voice slot: calls `f_70000a7fa0` and stores count+1 | I |
| `0x70003d25c8` | plays marker when enabled flag `+0xe` set | I |
| `0x70003d263c` | builds the bank name with sprintf from the `Jukebox_%02d` pattern and hands it to `f_70003eb834` | C |
| `0x70003d2734` | sets duration `+0x2c` and restarts playback via `f_70003d4c90` | I |
| `0x70003d2820` | starts a stream, storing voice slot and count | I |
| `0x70003d29c4` | sets flag `+0x30` and tail-calls `f_70003d2a48` with 1 | I |
| `0x70003d2a48` | guarded dispatch calling `f_70018450e8` when `x2` non-zero | I |
| `0x70003d2c84` | tests state at `+0x8` for range 1-4 or 7 | I |
| `0x70003d2ca4` | starts PA or jukebox music: reads the `PA Music Boost` setting and requests the bank from `SCREAM` | C |
| `0x70003d32e4` | reads global `+0xf28` then calls `f_70003d2734` | I |
| `0x70003d3334` | gets handle via `f_70003de770` then tail-calls `f_70003e97f4` | I |
| `0x70003d3370` | resets the `MLBAudio_FE` channel: clears the `+0x17` byte and the `+0x24` float, then `f_70003e97f4` | C |
| `0x70003d33a0` | clears flag `+0x30` and stops with `0x78`/2 parameters | I |
| `0x70003d33e0` | clamps index `x1` to 1 and issues stop | C |
| `0x70003d3494` | sets byte flag at `x1` and returns 0 | I |
| `0x70003d34b0` | copies `0x840` bytes of PA music state with memcpy and re-issues the manual stop request | C |
| `0x70003d379c` | reads bit 0 of object at `+0x728`, calls `f_7000d1f9b0` | I |
| `0x70003d3800` | parses a `SCRIPT` string to start a jukebox song | C |
| `0x70003d3be8` | stores computed pointer `+0x4f8` into fields `+0x28` and `+0x30` | I |
| `0x70003d3bf8` | constructor: stores the `AuditionEditTaskClass` vtable pointer at `+0x28` and a word at `+0x30`, retu... | C |
| `0x70003d3c14` | vtable slot 3 update: early-outs on `LD8[x1+0xe]`, else calls `f_70003e25e4` and the stop/fade helpers | I |
| `0x70003d3d1c` | destructor: calls `f_70003d4138` then frees | I |
| `0x70003d3d40` | tail call to `f_70003e2760`, the hook used by the Bink video caller | I |
| `0x70003d3d50` | event poster: moves `x3` into `x4` and tail-calls `f_70003e2800` (56 callers) | I |
| `0x70003d3d70` | 4-byte forwarder to `f_70003e3490`, used by 65 call sites | I |
| `0x70003d3d74` | zeroes the 16 bytes at `+0x0` of `x0` | I |
| `0x70003d3d7c` | zeroes the 16 bytes at `+0x0` (3 trap sites, caller `0x70003e5d00`) | I |
| `0x70003d3d90` | walks list from `+0x0` following `+0x10` links | I |
| `0x70003d3e5c` | compares 64-bit fields `+0x8` and `+0x0`, returns 1 on mismatch | I |
| `0x70003d3f30` | iterates list at `+0x0` clearing entries | I |
| `0x70003d4044` | fills callback fields `+0x98`/`+0xb8` then tail-calls `f_7000df0950` | I |
| `0x70003d4108` | returns the byte flag at `+0x8` | I |
| `0x70003d4110` | constructor: sets the vtable at `+0x0`, zeroes `+0x8`..`+0x20` and points `+0x28` at the default name | C |
| `0x70003d4138` | stores the base vtable pointer (image `+0x9a8`) at `+0x0`; 30 callers | I |
| `0x70003d414c` | unreachable trap stub, 4 bytes: 1 `rt_udf` site, no operations | I |
| `0x70003d4150` | returns the constant 1 | I |
| `0x70003d4158` | empty function, 5 lines: prologue and return only (slot 4 of the audition task vtable) | I |
| `0x70003d415c` | empty function, 5 lines: prologue and return only (slot 5 of 6) | I |
| `0x70003d4160` | forwards to the jukebox metadata builder `f_70003d4170` | I |
| `0x70003d4170` | fills the jukebox metadata string fields at `+0x0`..`+0xb8` with `SONG_NAME`/`ARTIST_NAME`/... | C |
| `0x70003d4238` | resets stream state and copies name with strncpy | I |
| `0x70003d4360` | seeds srand from time and draws random values | I |
| `0x70003d45b0` | picks the next jukebox song from the `Music Genre` and `Jukebox Song` entries and starts it via f... | C |
| `0x70003d4960` | reads 16-bit count at `+0x528` and table at `+0x5c8` | I |
| `0x70003d4a00` | indexes table `+0x5c8`, clamping negative `x0` to 0 | I |
| `0x70003d4a1c` | converts a float duration into hours/minutes/seconds and sprintf-formats it as a timecode | C |
| `0x70003d4aa4` | parses a `%d:%02d.%02d` time string with sscanf after copying at most `0xff` bytes | C |
| `0x70003d4b64` | clears four `0x80`-byte string slots then strncpy one | I |
| `0x70003d4bcc` | empty function, 5 lines: prologue and return only (slot 0 of vtable `0x700217c9e8`) | I |
| `0x70003d4bd0` | destructor calling `f_70003d4bcc` then free | I |
| `0x70003d4bf4` | resets jukebox state, sets `+0x220`/`+0x224` to 1 | I |
| `0x70003d4c50` | empty function, 5 lines: prologue and return only (slot 0 of vtable `0x700217ca10`) | I |
| `0x70003d4c54` | destructor plus float division tail call | I |
| `0x70003d4c78` | returns the constant 2 | I |
| `0x70003d4c80` | returns the constant 1 (16-byte body, 2 trap sites) | I |
| `0x70003d4c90` | scales an int by a second int in float and tail-calls `SCREAM` `f_7001aa3ba0` with the result | I |
| `0x70003d4cd0` | converts integer `x1` to float and tail-calls `f_7001aa24c0` | I |
| `0x70003d4ce0` | multiplies the integer `x1` by a float and tail-calls `SCREAM` `f_7001aa24c0` | I |
| `0x70003d4d00` | constructs from global `+0x658`, calls `f_70003dd570` and `f_70003d92d4` | I |
| `0x70003d4e8c` | sets pointer `+0xa38` and tail-calls `f_70003dd57c` | I |
| `0x70003d4ea0` | unreachable trap stub, 16 bytes with 4 `rt_udf` sites and no operations | I |
| `0x70003d4eb0` | forwards four arguments to `f_70003d92d4` | I |
| `0x70003d5020` | validates an S-tagged aligned marker then calls `f_70003d53f0` | I |
| `0x70003d53f0` | clamps type `x1` to 3 and registers via `f_70003d5740` | I |
| `0x70003d556c` | stores `x1` at `+0x240` and `x2` at `+0x258`, then returns 0 | I |
| `0x70003d557c` | stores `x1` at `+0x248` and `x2` at `+0x260`, then returns 0 | I |
| `0x70003d558c` | stores `x1` at `+0x250` and `x2` at `+0x268`, then returns 0 | I |
| `0x70003d559c` | resets voice `+0x58` and dispatches virtual slot `+0x58` | I |
| `0x70003d5738` | sets the byte flag at `+0x319` (marker loaded) | I |
| `0x70003d5740` | registers handler state when `x3` non-zero | H |
| `0x70003d5970` | looks up per-channel slot `+0x280` then tail-calls `f_70003d53f0` | I |
| `0x70003d5a00` | computes size from flags at `+0xc` and count at `+0x20c` | I |
| `0x70003d5aa0` | writes SKSV magic and serialises the block | I |
| `0x70003d5ea0` | parses an S-prefixed save block via `f_70003d53f0` | I |
| `0x70003d6244` | returns 32-bit slot `x1` bounded by count `+0x204` | I |
| `0x70003d6264` | checks active handle `+0x218` and forwards to `f_70003d63c8` | I |
| `0x70003d63c8` | resolves record by `+0x24` key, writes kind `0x10` | I |
| `0x70003d65a0` | checks single entry `+0x218` and nibble at `+0x5` | I |
| `0x70003d6630` | reads slot `+0x58` and pointer `+0x18` for index `x1` | I |
| `0x70003d66b0` | walks the list at `+0x364`, emitting the refreshing-thread-value diagnostic per entry | C |
| `0x70003d6740` | builds entry list from `f_70003d63c8` and `f_70003d6ab8` | I |
| `0x70003d6ab8` | fills entry from `+0x228`/`+0x210` with kind byte `+0x1a` | I |
| `0x70003d6c48` | stack-argument wrapper around `f_70003d6740` | I |
| `0x70003d6ca0` | large music marker loader calling `f_70003d7410` | I |
| `0x70003d7410` | music scheduler calling `f_70003d9a90`, `f_70003da9d0`, `f_70003d9920` | I |
| `0x70003d83f8` | vtable getter: index `x1` into table `+0x18` bounded by `+0x204` | I |
| `0x70003d8450` | vtable update handling signed request when `+0x238` set | I |
| `0x70003d85c0` | vtable slot 3 delegating to `f_70003d8bb0` | I |
| `0x70003d8bb0` | invokes virtual slot `+0x60` and stores result | I |
| `0x70003d8e38` | unpacks `x2` into count and pointer, tail `f_70003d8e60` | I |
| `0x70003d8e60` | loads music data via `f_70003d7410` and advances index `+0x4` | I |
| `0x70003d92cc` | returns zero | I |
| `0x70003d92d4` | resets voice record, -1 handles at `+0x104` and `+0x170` | I |
| `0x70003d9400` | clears 32 records of 12 bytes spanning `0x180` | I |
| `0x70003d9440` | resets counter `+0x290` and compares record count `+0x8` | I |
| `0x70003d9484` | adds `x1` to counter at `+0x290` | I |
| `0x70003d9494` | clears eight 64-bit counters at `+0x298` to `+0x310` | I |
| `0x70003d94e0` | checks voice count slot `+0x58`, clears when empty | I |
| `0x70003d95f0` | per-index event update reading table `+0x18` and callback `x2` | I |
| `0x70003d9920` | virtual call at `+0x60` then `f_70003dd588` | I |
| `0x70003d9a90` | schedules entries and rebuilds sorted list via `f_70003da9d0` | I |
| `0x70003da9d0` | rebuilds selection: sorts via `f_70003dae50`, fills `f_70003db060` | I |
| `0x70003dae50` | sorts entries with qsort then copies them | I |
| `0x70003db060` | fills entry table and compares fields `+0x4` | I |
| `0x70003dba70` | comparator: returns `LD32[x0+0x4]` minus `LD32[x1+0x4]` | I |
| `0x70003dba80` | qsort element helper: builds and copies entries | I |
| `0x70003dd330` | returns the low 4 bits of the 32-bit field at `+0x0` | I |
| `0x70003dd33c` | returns bits 4..31 of the field at `+0x0` (rotate right 4, masked to 28 bits) | I |
| `0x70003dd348` | formats a SKAT diagnostic with vsprintf and forwards the text to `f_7000574c40` | C |
| `0x70003dd3e0` | prints the `ASSERTION` `FAILURE` text through vtable `+0x68`, then halts in an infinite loop | C |
| `0x70003dd414` | random 16-bit retry then sets flag `+0x318` | I |
| `0x70003dd44c` | empty function, 5 lines: prologue and return only (caller `f_70003e1ff0`) | I |
| `0x70003dd450` | one-shot latch: sets the byte at `+0x318` to 1 when it was 0 | I |
| `0x70003dd468` | vtable slot 6 formats a string with vsprintf | I |
| `0x70003dd4e4` | formats with vsprintf then clears a 12-byte result | I |
| `0x70003dd560` | clears the byte latch at `+0x318` back to 0 when set | I |
| `0x70003dd570` | zeroes the 12-byte record at `x0` (pointer at `+0x0`, word at `+0x8`) | I |
| `0x70003dd57c` | zeroes the same 12-byte record (pointer plus trailing word) for the `+0xa38` object | I |
| `0x70003dd588` | finds slot matching key `x1`, returns `0x1f` or -1 | I |
| `0x70003dd808` | initialises `0x400` sizes and memsets `0x110` at `+0x3c` | I |
| `0x70003dd850` | constructs via `f_70003d4d00`, clears `+0x31c` and `+0x320` | I |
| `0x70003dd8a0` | allocates `0x4f0`-stride slot and calls `f_70003d4eb0` | I |
| `0x70003dda38` | compares request id with handle `+0x428` and count `+0x430` | I |
| `0x70003ddaf0` | interleave-group handler: logs the -il option hint on overflow and tail-calls `f_70003d559c` | C |
| `0x70003ddcb4` | issues the stop request for stream `x1`, logging the manual-stop transition | C |
| `0x70003ddddc` | bounds-checked voice lookup at handle `+0x428` and count `+0x430` | I |
| `0x70003dde10` | stream state machine over the handle at `+0x428` and state word at `+0x430`, driving stop requests | I |
| `0x70003de744` | returns voice field `+0x4c4` at `0x4f0` stride | I |
| `0x70003de770` | returns voice field `+0x4cc` at `0x4f0` stride | I |
| `0x70003de79c` | writes voice field `+0x4c8` at `0x4f0` stride | I |
| `0x70003de7c0` | copies `0xff`-byte name to `+0x320` and terminates it | I |
| `0x70003de7f4` | installs the crowd-reaction bank at `+0x420` and clears the `+0x31c` counter and `+0x320` byte | I |
| `0x70003de804` | validates handle then tail-calls `f_70003e18c4` | I |
| `0x70003de84c` | validates handle then calls `f_70003e08a0` | I |
| `0x70003de8c8` | validates handle then calls `f_70003e08a8` | I |
| `0x70003de940` | releases a stream after querying the `+0x4e8` object, logging the continuing release | C |
| `0x70003dea10` | marks the sound finished: clears `+0x4c0` and stores the result code in `+0x4c4` | C |
| `0x70003deab4` | returns the constant 0 (8-byte body, vtable `0x700217cb20` slot 5) | I |
| `0x70003deabc` | returns the constant 1 (20-byte body, 3 trap sites) | I |
| `0x70003dead0` | builds a `%s%d.%s` marker name and starts the SKAT sound through `f_70003e0960` | C |
| `0x70003df214` | reports running out of stream handles and dispatches through the `+0x4e8` object slot `+0x60` | C |
| `0x70003df384` | handles a failed queued-stream start, logging that 989snd failed to start the queued stream | C |
| `0x70003df494` | post-increments the 32-bit counter at `+0xdb0` | I |
| `0x70003df4a8` | empty function, 5 lines: prologue and return only (slot 3 of vtable `0x700217cb20`) | I |
| `0x70003df4ac` | empty function, 5 lines: prologue and return only (slot 7 of the same vtable) | I |
| `0x70003df4b0` | returns the constant 0 (slot 8 of vtable `0x700217cb20`) | I |
| `0x70003df4b8` | starts a manual fade: logs the move to the waiting state and calls `SCREAM` `f_7001aa3ba0` | C |
| `0x70003df604` | unreachable trap stub, 4 bytes, 1 `rt_udf` site, no operations | I |
| `0x70003df608` | constructs via `f_70003dd850` and points `+0x0` at vtable`+0x10` | I |
| `0x70003df650` | loads the smrk marker resource, then voices via `f_70003d556c` | C |
| `0x70003dfb3c` | loads the `smrk` marker set: uses the object at `+0x6c8` and registers the chunk handler | C |
| `0x70003dfc0c` | clears slot entry then tail-calls `f_70003dda38` | I |
| `0x70003dfc84` | verifies SM magic bytes and stores record at `+0x440` | C |
| `0x70003dfd00` | sets up `+0x448` sub-object via `f_70003ddaf0` and `f_70003dfe20` | I |
| `0x70003dfe20` | resets sub-object at `+0xdc0` through four helpers | I |
| `0x70003dfee4` | returns clamped lookup from `+0x438` and `+0x428` | I |
| `0x70003dff38` | returns 32-bit field `+0x330` from record at `+0x428` | I |
| `0x70003dffac` | resolves handle and enables flags `+0x32c` and `+0x33c` | I |
| `0x70003e0020` | fills or looks up table entries at `+0x438` keyed by the low 4 bits of the tag | I |
| `0x70003e044c` | inserts an object into the `+0x438` table at index `LD32[x0]` & 0xf | I |
| `0x70003e054c` | empty function, 5 lines: prologue and return only (slot 1 of vtable `0x700217cc30`) | I |
| `0x70003e0550` | empty function, 5 lines: prologue and return only (slot 2 of the same vtable) | I |
| `0x70003e0554` | walks entry `x1` of the `0x358`-stride table at `+0x438` and tail-calls `f_70003e1a60` | I |
| `0x70003e05f8` | stores `x0` at `+0x32c` and sets the byte at `+0x33c` to 1 | I |
| `0x70003e0608` | hashes `x0` with 1000-stride and stores handle at `+0x330` | I |
| `0x70003e0634` | hashes `x0` then bumps slot counter `+0x328` capped at 23 | I |
| `0x70003e0660` | converts a handle into a table index and bumps the `+0x328` counter, saturating at `0x17` | I |
| `0x70003e06d0` | guarded lookup at `+0x6d0` with two helper calls | I |
| `0x70003e0780` | guarded sub-object update ending in two `SCREAM` tail calls | I |
| `0x70003e084c` | zeroes the 16 bytes at `+0x0` of `x0` | I |
| `0x70003e0854` | unreachable trap stub, 12 bytes with 3 `rt_udf` sites and no operations | I |
| `0x70003e0860` | resets the field at `+0xdc0` and passes the `+0x700` pointer to `f_70000001d0` | I |
| `0x70003e089c` | empty function, 5 lines: prologue and return only (caller `f_70003ddaf0`) | I |
| `0x70003e08a0` | forwards `x1` as the first argument and tail-calls `f_7001aa2cd0` | I |
| `0x70003e08a8` | forwards `x1` as `x0` and tail-calls `f_7001aa2c30` for a stream release | I |
| `0x70003e08b0` | wraps the `SCREAM` stop call: `x0` = `x1`, `x1` = 0, tail `f_7001aa31d0` | I |
| `0x70003e08bc` | wraps `f_7001b32a60` with a zeroed local int | I |
| `0x70003e0914` | calls `f_7001aa2c90` then dispatches a virtual tail | I |
| `0x70003e0960` | loads a SKAT sound by group name into a `0x400`-byte buffer through the `SCREAM` calls | C |
| `0x70003e18b0` | thunk: tail-dispatches through `x7` when it is non-null, otherwise returns 0 | I |
| `0x70003e18c4` | fills `SCREAM` event struct then calls `f_7001aa32a0` | I |
| `0x70003e19c4` | wrapper around `f_7001b32ce0` with zeroed local | I |
| `0x70003e1a0c` | wrapper calling `f_7001b32600` with zeroed argument | I |
| `0x70003e1a60` | wrapper calling `f_7001b32740` with zeroed argument | I |
| `0x70003e1ab4` | returns zero | I |
| `0x70003e1abc` | returns constant 0 | I |
| `0x70003e1ac4` | range-checks `x1` against 0x5..0x7 then tail-calls `f_7001b33700` | I |
| `0x70003e1af0` | moves `x2` into `x1` and tail-calls `f_7001b33700`, the XVAG chunk handler | I |
| `0x70003e1b08` | clears the byte at `+0x0` of `x0` | I |
| `0x70003e1b10` | finalizes the mutex at `+0x8` when the `+0x0` flag is set | C |
| `0x70003e1b48` | finalizes the mutex at `+0x8` then calls `f_70003d3d70` | C |
| `0x70003e1b80` | initialises the `SKAT` object: creates a mutex and calls `f_70003d3d50` | C |
| `0x70003e1be8` | returns the byte flag at `+0x0` | I |
| `0x70003e1bf0` | locks the mutex at `+0x8` when the `+0x0` flag is set | C |
| `0x70003e1c04` | unlocks the mutex at `+0x8` when the `+0x0` flag is set | C |
| `0x70003e1c18` | calls `f_70003df608` then initialises fields at `+0x500` and `+0x4c0` | I |
| `0x70003e1c90` | clears `+0x4c0`/`+0x4e0`/`+0x4f0` then strcpy's `x1` into `+0x4e0` | C |
| `0x70003e1d00` | copies `x1` into `+0x4e0` via strcpy and zeroes `+0x508` | C |
| `0x70003e1d34` | stores `f_70003e9f70` result at `+0x4c0` then tail-calls `f_70003e0020` | I |
| `0x70003e1d94` | stores the `f_70003e9f70` result at `+0x4c0` | I |
| `0x70003e1db8` | issues the `SKAT_MLB` event via `f_70003d3d50` with size `0x80` and the id read from `+0x510` | C |
| `0x70003e1dd4` | tail call to `f_70003d3d70` (8-byte forwarder) | I |
| `0x70003e1ddc` | releases the `+0x518` resource through `f_700055afd0`(x, `x1`, 1) when it exists | I |
| `0x70003e1df4` | releases the same `+0x518` resource through `f_700055b040`(x, `x1`, 0, 1) | I |
| `0x70003e1e0c` | returns the cached `+0x4c0` pointer, allocating it with `f_70003e9f70` when null | I |
| `0x70003e1e44` | returns `f_70018c16b0`() masked with `0x7fffffff` | I |
| `0x70003e1e5c` | forwards the assertion message (`x1` biased by `0x74a`) to vtable slot `+0x68` | C |
| `0x70003e1e80` | vtable slot 13: formats a log line with vsprintf | C |
| `0x70003e1ef4` | empty function, 5 lines: prologue and return only (71 callers) | I |
| `0x70003e1ef8` | vtable slot 24: forwards with size `0x30` and toggles `+0x4f0` | I |
| `0x70003e1f48` | posts message `0x2e` carrying the 16-bit value from `x3` through `f_70005e6b40` | I |
| `0x70003e1f98` | fills a descriptor: `[x2]` = `0x400` plus the per-slot values read from `+0x45c` and `+0x47c` | I |
| `0x70003e1fcc` | sets the byte flag at `+0x4f0` to 1 | I |
| `0x70003e1fd8` | clears the byte flag at `+0x4f0` | I |
| `0x70003e1fe0` | initialises the audio object: `f_70003d65a0`, `f_70003de7c0`, stores `+0x528` | I |
| `0x70003e1ff0` | allocates from the `Audio Marker Pool` and loads the marker file for the requesting subsystem | C |
| `0x70003e2274` | calls `f_70003dfd00` then releases the `+0x518` handle via `f_700055c460` | I |
| `0x70003e22dc` | empty function, 5 lines: prologue and return only (slot 5 of vtable `0x700217cc58`) | I |
| `0x70003e22e0` | vtable slot 7: formats a log line with vsprintf | C |
| `0x70003e2364` | vtable slot 6: formats a log line with vsprintf | C |
| `0x70003e23d8` | empty function, 5 lines: prologue and return only (slot 8 of the same vtable) | I |
| `0x70003e23dc` | vtable slot 1 destructor: calls `f_70003d4e8c` then frees this | C |
| `0x70003e2400` | lazily creates and caches the `SKAT_Music` object at `+0xdd0` | C |
| `0x70003e2464` | constructs a SKAT_Music object and sets bit fields at `+0x52c` | I |
| `0x70003e24b8` | tail call to `f_70003e1d34` | I |
| `0x70003e24bc` | fills the descriptor word at [`x2`+4] from the `+0x45c` table and touches the music object via f_7000... | I |
| `0x70003e25e4` | tests `+0x428`/`+0x430` then tears down via `f_70003d4e8c` | I |
| `0x70003e2620` | looks up the script entry at `+0x440` by index and compares its text with strncasecmp | C |
| `0x70003e26e8` | calls `f_70003dd808` then `f_70003dead0` and returns the low bit of the result | I |
| `0x70003e2730` | destructor body: calls `f_70003d4e8c` then tail-calls `f_70003d3d70` | I |
| `0x70003e2760` | large setup: stores `x0`/`x1` in the `+0x198` block, reads `+0x7a0` | I |
| `0x70003e2800` | validates the event id (logging `Bad event sent`) and sets up the `AUDIO_MEM_MAPS/MemMap_NSW` memmap | C |
| `0x70003e2c90` | writes the audio memory map to the `AUDIO_MEM_MAPS` folder with a `_GAME_%d.txt` suffix | C |
| `0x70003e3490` | searches the linked list at `+0x1b8` for the key `x0` | I |
| `0x70003e35f0` | formats an assertion message into a stack buffer with vsnprintf | C |
| `0x70003e36a0` | formats the assertion-fired message with vsnprintf and reports it via `f_7000574c40` | C |
| `0x70003e3784` | sets up the `Master` and `Master Ambi` mix buses and the `MLBAudio_Mono` channel via `SCREAM` | C |
| `0x70003e389c` | Bink video audio setup: clears four `0xa0`-stride slots of the `+0x570` object and allocates `0x80`-byt... | C |
| `0x70003e3ae8` | `SCREAM` audio init: opens `SCREAMINIT`.INI and the `MLBAUDIO` bus, DML and GMX descriptor files | C |
| `0x70003e3d24` | sets up the `SCREAM` stream set: fills a (0u, `0x34`) argument block and calls `f_70003e402c` with th... | C |
| `0x70003e3e90` | when `x6` equals 1, memcpy's the block and calls `f_7001b2d150` | C |
| `0x70003e402c` | builds the NSW sound bank path behind a `__cxa_guard` once-init | C |
| `0x70003e4360` | registers the "`MyScreamAlloc`" allocator: indexes the byte table at `+0x787` and tails `f_70003d3d5`... | C |
| `0x70003e44a0` | unreachable trap stub: 3 `rt_udf` sites in 16 bytes, only op recovered is a tail call to `f_70003d3d70` | I |
| `0x70003e44b0` | switches on `x2` values 6/`0x11`/`0x12` calling `SCREAM` ambience helpers | C |
| `0x70003e4530` | empty function, 5 lines, 4 bytes: prologue and return only, no callers | I |
| `0x70003e4534` | maps the speaker-mode index at `LD32[+0x10]` of the `+0x7d8` object to names such as "... | C |
| `0x70003e46a0` | builds a NSW-prefixed path in a `0x400` buffer with memset/strncmp/strcpy/strcat under a `__cxa_guard` | C |
| `0x70003e47c0` | guard-once init with a switch on `x2` in 0/1/2 | I |
| `0x70003e49b0` | guard-once init storing id `0x81000604`, branches on sign of `x2` | I |
| `0x70003e4ab0` | guard-once init, tests a byte flag then tail-calls `f_7001b426b0` | I |
| `0x70003e4b60` | second NSW path builder: memset `0x400`, strncmp, strcpy, strcat, then calls `f_7001b42670` on the re... | C |
| `0x70003e4d30` | trap stub, 3 `rt_udf` sites: the only recovered op is a tail call to `f_7001b426b0` | I |
| `0x70003e4d40` | trap stub (3 `rt_udf`): body reduced to a tail call to `f_7001b426c0` | I |
| `0x70003e4d50` | tail-calls the `AsyncOp` executor tick `f_7001b426d0` | C |
| `0x70003e4d60` | trap stub with 3 `rt_udf` sites that tail-calls the `SCREAM` routine `f_7001b42840` | I |
| `0x70003e4d70` | trap stub, 3 `rt_udf` sites, no callers: tail call to `f_7001b42ad0` only | I |
| `0x70003e4d80` | 16-byte trap stub (3 `rt_udf`) whose whole body is a tail call to `f_7001b42c20` | I |
| `0x70003e4d90` | returns 0 | I |
| `0x70003e4da0` | returns 0 | I |
| `0x70003e4da8` | empty 4-byte function, called only from `0x70003e9a90` | I |
| `0x70003e4dac` | resets the `SCREAM` voice block at `+0xbf0` via `f_7001aa21b0` | C |
| `0x70003e4e70` | matches an NSW-prefixed name with strncmp(`x1+0x813`, 3) then builds the cached path with strncpy/s... | C |
| `0x70003e4fe8` | empty 4-byte stub called from `0x70003e9eb0` | I |
| `0x70003e4fec` | empty 4-byte stub called from `0x70003e6f94` | I |
| `0x70003e4ff0` | dispatch on `LD32[+0x0]` of the `+0x830` object (1..7), then `f_70000aa6c0` and the `SCREAM` routine f_70... | I |
| `0x70003e50dc` | if the field at `+0xb9c` equals 4, tail-calls `f_7001aa2350` | C |
| `0x70003e50fc` | calls `f_7000ab7244` then forwards 1,0 to `f_70003e56bc` | I |
| `0x70003e5118` | unreachable trap stub, 1 `rt_udf` site, 8 bytes, no callers | I |
| `0x70003e5120` | stores `x0` and `x1` at `+0x1e0` and zeroes `+0xc`/`+0x14` | I |
| `0x70003e5140` | memsets and walks the Bink video list at `+0x820` | I |
| `0x70003e5250` | memsets the movie list at `+0x820` and updates `+0x818` | I |
| `0x70003e52f0` | memcpy's the logo-transition entries when count `x1` is 1 or more | I |
| `0x70003e53a0` | empty 4-byte slot between `0x70003e53a4` and `0x70003e53e0`: no body, no callers | I |
| `0x70003e53a4` | 4-byte wrapper: single tail call to `f_70003d3d70`, called from `0x7000e4e118` | I |
| `0x70003e53a8` | virtual-calls slot 1 through the object at `+0x228` | I |
| `0x70003e53e0` | getter: adds `0x228` to the object pointer and returns `LD64[+0x228]`; 22 callers read this field | I |
| `0x70003e53f0` | initialises a state record (`+0xc`=2) and tail-calls `f_70003d3d70` | I |
| `0x70003e5418` | empty vtable slot 0 of the 11-slot audio-fade class at `0x700217ce18`; 10 calling sites | I |
| `0x70003e541c` | vtable slot 1 deleting destructor: runs the slot-0 teardown `f_70003e5418`, then tail-calls f_70003... | I |
| `0x70003e5440` | empty vtable slot 2 stub of the 11-slot class at `0x700217ce18`, 4 bytes, four callers | I |
| `0x70003e5444` | empty vtable slot 3 stub, 4 bytes, five callers in the audio/front-end code | I |
| `0x70003e5448` | empty vtable slot 4 stub, 4 bytes, two callers (one from the exhibition-mode path) | I |
| `0x70003e544c` | constant-returning vtable slot 6 stub of `0x700217ce18`: 8 bytes, no operations recovered | I |
| `0x70003e5454` | vtable slot 7 of the same 11-slot vtable: 8-byte const body, no operations listed | I |
| `0x70003e545c` | vtable slot 8: returns 0 (`x0` = 0) in 8 bytes | I |
| `0x70003e5464` | empty vtable slot 9 stub, 4 bytes, no callers | I |
| `0x70003e5468` | vtable slot 5: plays the cue at `+0x18` when `+0x8` is set | I |
| `0x70003e54e4` | plays the cue at `+0x18` and returns 1 when it started | I |
| `0x70003e5560` | forwards the cue at `+0x18` to `f_70003ddddc` | I |
| `0x70003e5598` | plays the guarded cue at `+0x18` and returns 0 | I |
| `0x70003e5628` | plays the cue at `+0x18` for the chatter id `x1` | I |
| `0x70003e56bc` | starts a manual fade on the cue at `+0x18` | C |
| `0x70003e5718` | issues a manual stop on the cue at `+0x18` | C |
| `0x70003e5760` | forwards to `f_70003de84c` when the `+0x8` flag is set | I |
| `0x70003e5778` | forwards to `f_70003de8c8` when the `+0x8` flag is set | I |
| `0x70003e5790` | queries a float via `f_70003dff38`, defaulting to 0 | I |
| `0x70003e57c8` | vtable slot 10: returns 0 | I |
| `0x70003e57d0` | lazily creates the "`SKAT_PXP`" helper at this`+0x230`: if the pointer is null, calls `f_70003e5834`... | C |
| `0x70003e5834` | constructs a `SKAT_PXP` object: vtable `+0x750`, field `+0x45c` | I |
| `0x70003e5894` | vtable slot 24: strncmp's 8 bytes of script text, tags "`Jon:`" / "`Chris:`" / "`RoFlo:`" lines a... | C |
| `0x70003e5b2c` | vtable slot 15: pushes `LD8[x1+0x26]` into the `0x20`-entry ring at `+0x52d` (index `+0x554`) and writes... | I |
| `0x70003e5be8` | bounds-checks `+0x428`/`+0x430` against `x1` and returns a handle | I |
| `0x70003e5c20` | vtable slot 3: delegates to `f_70003d85c0`, forwarding `x2` and returning it | I |
| `0x70003e5c44` | resets the sub-object at `+0x52d` then tears down | I |
| `0x70003e5c70` | vtable `0x700217ce80` slot 1 deleting destructor: `f_70003d4e8c` then tail-call `f_70003d3d70` | I |
| `0x70003e5c94` | frees the `+0x8` pointer and clears the pair at `+0x0` | C |
| `0x70003e5ccc` | frees the list head at `+0x0` and unlinks it | C |
| `0x70003e5ce4` | registers the "`SoundMan`" audio object: `x1` = 1, `x4` = `0x80`, tail-calls `f_70003d3d50` | C |
| `0x70003e5cfc` | 4-byte thunk, two callers, only op a tail call to `f_70003d3d70` | I |
| `0x70003e5d00` | loads the umpire parameter set ("`SKAT_Umpire_Distance`") and installs "`ExternalScreamHandler`"... | C |
| `0x70003e61c0` | large update gated on a float at `+0xbc`, tail-calls `f_70003eb55c` | I |
| `0x70003e6230` | fills the `0x134`-byte table at `+0x968` with `0xfffefffe` dwords, then sets `ST16[+0x132]` = `0x8c` | I |
| `0x70003e64f8` | computes per-bus levels for "`PitchCom`", "`Crowd`", "`Fan Yells`", "`PA Music`", "`PA SFX`" and... | C |
| `0x70003e6c40` | walks the fade-handler list for "`Loading Screen Fade Out`" and "... | C |
| `0x70003e6e04` | handles fade id `0x12e`: reads the state byte/word from `x1` and tail-calls the fade routine `f_70003e`... | I |
| `0x70003e6f34` | fade-handler state machine on `LD32[x1]`, values 1 and 2 | C |
| `0x70003e6f90` | empty 4-byte body immediately before the BINK/audio event stub at `0x70003e6fac`; no callers | I |
| `0x70003e6f94` | tail-calls `f_70003e4fec` with the pointer from `+0x90` | I |
| `0x70003e6fac` | tests `LD32[+0x8c0]` and `LD32[+0x8d0]`, then plays the "`TUTORIAL_DUMMY`" / "`BINK_INTRO_DUMMY`" eve... | C |
| `0x70003e7060` | releases the handle at `+0x6c` through `f_70003eb818` | I |
| `0x70003e70b0` | copies bytes from `x1` into `+0x49` then tail-calls `f_70003eb200` | I |
| `0x70003e70fc` | switches on the event id at `x1` (`0x2f`..`0x41`) and plays cues such as "`MUS_RTTS_Awards`" or "... | C |
| `0x70003e7390` | jukebox-song update gated on `+0x46` with playlist calls | I |
| `0x70003e744c` | jukebox-song update variant calling `f_7000d74e4c` | I |
| `0x70003e7540` | sends message id `0x112` with a 4-byte payload | I |
| `0x70003e7600` | sends id `0x112` payload then tail-calls `f_70003eb200` | I |
| `0x70003e76c0` | loads the front-end sound banks ("`FE_InitSettings`", "`GAMEFX_FE`.BNK", "Crowd_Major_League_Stad... | C |
| `0x70003e83fc` | 68-caller helper: zeroes `x3`/`x4`, copies `x3` into `x2` and tails the event player `f_70003eb200` | I |
| `0x70003e8414` | sprintf's "`../CROSS/Stadiums/Audio/%s/AudioEmitter.bin`" from the stadium id at `+0x7b8` and regis... | C |
| `0x70003e8520` | builds "`Jukebox_%02d`" / bank names from a signed song index into the "`Mobile Song Buffer`" via... | C |
| `0x70003e86d0` | range-checks an id below `0xd9` and calls `f_700076ce78`/`f_700076cec8` | I |
| `0x70003e8730` | allocates a Mobile Song Buffer object and stores it | I |
| `0x70003e88b8` | guard-once NSW path setup reading `+0xc80` and `+0xc88` | I |
| `0x70003e8974` | pushes game state ("`Rain Intensity`", "`Attendance`", "`Hit_Height`", "`Jet Progress`") into the... | C |
| `0x70003e8d90` | ambience state loop on `+0x8b8` ending with state 0xe | I |
| `0x70003e8ffc` | queries the game mode via `f_7001824b74` and branches on 9 | I |
| `0x70003e9168` | selects `+0x680` or `+0x970` by a flag byte, returns LD8 | I |
| `0x70003e91a4` | enters the Sound Effects group and tail-calls `f_7000000f10` | C |
| `0x70003e92d4` | logs the "Uninitialized SKAT parameter" warning: passes the format at `+0xac5` and (eventID, parame... | C |
| `0x70003e92f4` | bounds `x0` below `0x99` then reads a 16-bit table entry | I |
| `0x70003e93f0` | reads the game mode via `f_7001824b74` and tests 8 and 4 | I |
| `0x70003e94a0` | drains the audio: `SCREAM` calls plus usleep | C |
| `0x70003e97f4` | returns a `SCREAM` voice handle, else 0 | C |
| `0x70003e986c` | starts the 0.5-second fade handler with id `0x29a` | C |
| `0x70003e98c0` | clears a per-slot float in the array based at `+0xbf0` | I |
| `0x70003e9910` | computes a modulo index and stores it at `+0x998` | I |
| `0x70003e9a18` | tail-calls `f_70003ea398` with the object at `+0x8c8` | I |
| `0x70003e9a38` | stores `x0` in the record from `+0x580`, magic `0x8889` at `+0x9c` | I |
| `0x70003e9a90` | ballpark ambience update refreshing the `+0xbe0` block | I |
| `0x70003e9b8c` | empty 4-byte stub called from `0x7000dcc528` (the Pause Menu path) | I |
| `0x70003e9b90` | empty body, no operations | H |
| `0x70003e9ba0` | builds a movie path string with strlen, new, memcpy, memchr | C |
| `0x70003e9eb0` | ambience tick reading `+0x570` and `+0xd58` then `f_70003e8d90` | I |
| `0x70003e9f70` | hashes a pointer with `ROR64` and looks up an entry | I |
| `0x70003e9fd4` | fills a hash entry (`+0x8`/`+0x10`/`+0x84`) then tail-calls `f_70003eb834` | I |
| `0x70003ea05c` | byte getter: returns `LD8[this + 0x42]` | I |
| `0x70003ea06c` | byte getter: returns `LD8[this + 0x43]` | I |
| `0x70003ea07c` | loads the "`UTILITY`.bnk" record: checks `LD32[+0x9c]` against 4, then fills `+0x84`/`+0x10`/`+0x8` and t... | C |
| `0x70003ea0d0` | vtable slot 46: allocates a node and initialises 0.1/0.15 floats | I |
| `0x70003ea340` | resets a record: zeroes `+0x0`/`+0x10` and stores 0.5 doubles | I |
| `0x70003ea360` | zeroes a `0x20`-byte record and stores the `0x3f000000` constant word at both `+0x14` and `+0x1c` | I |
| `0x70003ea380` | empty 4-byte stub between two curve-object helpers; called by `f_70003ef324` and `0x7000dcea60` | I |
| `0x70003ea384` | multiplies by 3.125 and stores the results at `+0x18`/`+0x1c` | I |
| `0x70003ea398` | computes emitter angles with acosf and atan2f | C |
| `0x70003ea520` | normalises a 3-vector with mul and fma, sets `+0x0`=1 | I |
| `0x70003ea5c4` | vector math with epsilon 1e-5 then a log path | I |
| `0x70003ea66c` | formats the "`AudioUnlockables`" file name with snprintf, then calls `f_70003ea88c` and `f_70003eabac` | C |
| `0x70003ea88c` | loads "`AudioUnlockables`": zeroes four `0x100` stack buffers, snprintf's the name and parses once... | C |
| `0x70003eabac` | saves "`AudioUnlockables`": gates on `f_70005398c0`'s result, snprintf's the name and writes the re... | C |
| `0x70003eaf38` | indexed getter from `+0x428`/`+0x438`, index at most `0x10` | I |
| `0x70003eaf68` | indexed setter into `+0x428`/`+0x438`, index at most `0x10` | I |
| `0x70003eaf90` | byte getter from `+0x430`/`+0x440` by index | I |
| `0x70003eafc0` | byte setter into `+0x430`/`+0x440` with index and value bounds | I |
| `0x70003eaff0` | initialises a sound-handle record from the `+0x790` table | I |
| `0x70003eb020` | empty vtable slot 0 of the 3-slot vtable `0x700217cf60`; the class destructor at slot 1 calls it | I |
| `0x70003eb024` | vtable slot 1 destructor: `f_70003eb020` then frees this | C |
| `0x70003eb048` | copies a 16-byte sound name into `+0x28` via strncpy | C |
| `0x70003eb074` | computes emitter geometry then dispatches a virtual call | I |
| `0x70003eb0f4` | starts a `0x400`-size sound task at `+0x40` via `f_70003e83fc` | I |
| `0x70003eb124` | releases the `+0x40` handle via `f_70003eb818` and clears `+0x20` | I |
| `0x70003eb158` | vtable slot 2: clears `0x258` bytes and frees the `+0x40` handle | C |
| `0x70003eb200` | checks slot `x0` at most 0xe then starts a `SCREAM` sound | C |
| `0x70003eb2d4` | same slot check at most 0xe, starts a `SCREAM` sound of `0xa0` | C |
| `0x70003eb3a4` | same slot check at most 0xe, starts a `SCREAM` sound of `0xa0` | C |
| `0x70003eb470` | same slot check at most 0xe, starts a `SCREAM` sound | C |
| `0x70003eb55c` | same slot check at most 0xe, starts a `SCREAM` sound | C |
| `0x70003eb63c` | same slot check at most 0xe, starts a `SCREAM` sound | C |
| `0x70003eb738` | slot check at most 0xe then tails `f_7001aa2cd0` and `f_7001aa2c30` | C |
| `0x70003eb818` | 33-caller thunk: masks `x1` with 1 and tail-calls the `SCREAM` routine `f_7001aa31d0` | I |
| `0x70003eb824` | thunk: tail-calls `f_7001aa2cd0` with `x0` unchanged, 8 bytes, one caller | I |
| `0x70003eb82c` | thunk: tail-calls `f_7001aa2c30` with `x0` unchanged, 8 bytes, one caller | I |
| `0x70003eb834` | loads a bank via `f_70003e402c` and plays it with `f_7001aa2800` | I |
| `0x70003eb97c` | clears the crowd block `+0x208`..`+0x230` and sets `+0x8`=`0xff` | I |
| `0x70003eb9a4` | validates size at most `0x200` then memcpy's and tail-calls `f_70003eba10` | C |
| `0x70003eba10` | large crowd update: `SCREAM` call plus `f_70003eb818` and `f_70018c16b0` | C |
| `0x70003ebfc0` | walks and frees the reaction list at `+0x228` | I |
| `0x70003ec090` | resumes reactions, walking the `+0x228` list with `f_70003eb82c` | I |
| `0x70003ec0f0` | pauses reactions, walking the `+0x228` list with `f_70003eb824` | I |
| `0x70003ec150` | getter: returns `LD64[this + 0x250]`; 33 callers read this field | I |
| `0x70003ec160` | constructs the crowd object: vtable `+0x450` then `f_70003eb97c` | I |
| `0x70003ec290` | empty vtable slot 0 of the 32-slot SFX vtable `0x700217cf88`; the class destructor calls it | I |
| `0x70003ec294` | vtable slot 1 deleting destructor: runs `f_70003ec290` then tail-calls `f_70003d3d70` | I |
| `0x70003ec2b8` | virtual call slot 1 on the object at `+0x250` | I |
| `0x70003ec2f0` | vtable slot 2: initialises a `0x1ff` record then tails `f_70005e6830` | I |
| `0x70003ec344` | empty 4-byte function with no callers | I |
| `0x70003ec348` | vtable slot 3: clears the `+0x8`/`+0x18`/`+0x2c`/`+0x68` fields | I |
| `0x70003ec360` | vtable slot 4: tail-calls `f_70005e69d0` with `0x1c` and `+0x458` | I |
| `0x70003ec374` | parses a packet of at least 5 bytes and dispatches through `+0xd0` | I |
| `0x70003ec55c` | vtable slot 24: returns 0 in 8 bytes | I |
| `0x70003ec564` | vtable slot 5: large crowd-audio update with `SCREAM` calls | C |
| `0x70003eca80` | empty slot 6 stub of the 32-slot vtable `0x700217cf88`, 4 bytes | I |
| `0x70003eca84` | empty slot 7 stub of vtable `0x700217cf88`, 4 bytes | I |
| `0x70003eca88` | empty vtable slot 22 stub, 4 bytes, no callers | I |
| `0x70003eca8c` | vtable slot 8: returns 1 (`x0` = 1) | I |
| `0x70003eca94` | vtable slot 9: returns 1 (`x0` = 1) | I |
| `0x70003eca9c` | empty slot 10 stub of the SFX vtable, 4 bytes | I |
| `0x70003ecaa0` | empty vtable slot 20 stub, 4 bytes | I |
| `0x70003ecaa4` | vtable slot 21: returns 1 | I |
| `0x70003ecaac` | empty slot 11 stub of the SFX vtable, 4 bytes | I |
| `0x70003ecab0` | empty slot 12 stub, 4 bytes, no callers | I |
| `0x70003ecab4` | empty vtable slot 13 stub, 4 bytes | I |
| `0x70003ecab8` | vtable slot 14: returns 1 | I |
| `0x70003ecac0` | vtable slot 15: returns 1 | I |
| `0x70003ecac8` | empty slot 16 stub of the 32-slot SFX vtable | I |
| `0x70003ecacc` | empty slot 17 stub, 4 bytes, no callers | I |
| `0x70003ecad0` | empty vtable slot 18 stub, 4 bytes | I |
| `0x70003ecad4` | empty vtable slot 19 stub, 4 bytes | I |
| `0x70003ecad8` | empty slot 26 stub of the SFX vtable, 4 bytes | I |
| `0x70003ecadc` | empty slot 27 stub of the SFX vtable, 4 bytes | I |
| `0x70003ecae0` | empty slot 28 stub, 4 bytes, no callers | I |
| `0x70003ecae4` | empty slot 29 stub, 4 bytes, no callers | I |
| `0x70003ecae8` | empty vtable slot 31 stub, 4 bytes | I |
| `0x70003ecaec` | empty vtable slot 30 stub, 4 bytes | I |
| `0x70003ecaf0` | empty vtable slot 23 stub, 4 bytes | I |
| `0x70003ecaf4` | empty vtable slot 25 stub, 4 bytes | I |
| `0x70003ecaf8` | stores the reaction type at `+0x27c` and refreshes the reactions | I |
| `0x70003ecdf0` | constructs the umpire audio object: `+0xa08` vtable then `f_70003eaff0` | I |
| `0x70003ece34` | destructor: clears the `+0x58` block via `f_70003d4e8c` and `f_70003eb020` | I |
| `0x70003ece6c` | vtable slot 1 deleting destructor: `f_70003ece34` (umpire object teardown) then tail-call `f_70003d3d70` | I |
| `0x70003ece90` | allocates the "`UmpireBaseAudio`" object (`0x5b0` bytes) with `f_70003d3d50` and initialises it via f... | C |
| `0x70003eced8` | getter: returns `LD64[this + 0x260]` (10 callers) | I |
| `0x70003ecee8` | virtual call slot 1 on the object at `+0x260` | I |
| `0x70003ecf20` | vtable slot 2: tail-calls `f_70005e6830` with `0x1c`, `+0xa18`, 3 | I |
| `0x70003ecf38` | update: if `+0x5a8` is clear, dispatches through vtable`+0x40`, caches the result bit at `+0x5a8` and c... | I |
| `0x70003ecfe0` | vtable slot 5: stops the `+0xa18` task and clears `+0x5a8` | I |
| `0x70003ed074` | issues a manual stop on the sub-object at `+0x58` | C |
| `0x70003ed0a4` | builds a small arg block from `LD8[x1+0x1]` and issues the "`Safe`" request whose text sits at `+0x349` | C |
| `0x70003ed124` | switches on the result code (`x1`-4, 0..5) and dispatches to the "`Strikeout`" / "`Walk`" / "... | C |
| `0x70003ed1ec` | handles message id `0x10e` with a virtual dispatch through `x1` | I |
| `0x70003ed244` | vtable slot 6: starts playback when the `+0x5a8` flag is set | I |
| `0x70003ed2dc` | empty slot 4 stub of the umpire vtable `0x700217d098`, 4 bytes | I |
| `0x70003ed2e0` | empty slot 3 stub of the umpire vtable `0x700217d098` | I |
| `0x70003ed2e4` | vtable slot 7: if `+0x5a8` is set, tests the `+0x58` sub-object via `f_70003ddddc` and returns whether... | I |
| `0x70003ed318` | vtable slot 9: stores `x8` at `+0x20`, clears `+0x18`, sets the float `0x3c88`, writes `+0x4b4` and tails f... | I |
| `0x70003ed380` | vtable slot 8: loads the umpire marker set ("`UMPIRE`.MRK", .TBL, .CTL, .SKX) through the marker... | C |
| `0x70003ed424` | initialises the announcer object using the `+0x780` vtable | I |
| `0x70003ed464` | vtable slot 15: gates on `f_70000aa6c0`, then fills a `0x400` / two-field request record at `x19` | I |
| `0x70003ed500` | vtable slot 1 destructor: `f_70003d4e8c` then frees this | C |
| `0x70003ed524` | constructs the PA announcer: vtable `+0x5e8` then `f_70003eedb8` | I |
| `0x70003ed568` | vtable slot 0: sets the `+0x1c8` vtable then tails `f_70003d4e8c` | I |
| `0x70003ed57c` | vtable slot 1 deleting destructor: `f_70003ed568` then tail-call `f_70003d3d70` | I |
| `0x70003ed5a0` | allocates the "`PA_Announcer`" object (`0x558` bytes) with `f_70003d3d50` and initialises it via f_70... | C |
| `0x70003ed5e8` | getter: returns `LD64[this + 0x268]` (14 callers) | I |
| `0x70003ed5f8` | virtual call slot 1 on the object at `+0x268` | I |
| `0x70003ed630` | vtable slot 3: clears `ST32[this+0x53a]` and points `+0x540` at that address | I |
| `0x70003ed644` | vtable slot 2: tail-calls `f_70005e6830` with `0x1c`, `x1`, 3 | I |
| `0x70003ed690` | loads the `PA_ADRI`.MRK marker file and stores the flag at `+0x538` | C |
| `0x70003ed7a8` | loads the PA voice banks ("`PA_BEN`.MRK" through "`PA_ADRI`.MRK") unless `f_70000a7fa0` reports the... | C |
| `0x70003eda10` | message handler for ids `0x10e`/`0x170` issuing stops and fades | I |
| `0x70003edb60` | large PA music update gated on the byte at `+0x9dc` | I |
| `0x70003ee128` | switches on `LD16[x0+0x8]` values `0x1a`/`0x1b` to start music | I |
| `0x70003ee2a8` | builds a small parameter record then calls `f_70003d83f8` | I |
| `0x70003ee2ec` | fades the sub-object at `+0x8` to 1.0 via `f_70003df4b8` | C |
| `0x70003ee320` | parses a message typed `0x42` or `0x3c` and runs the ingest calls | I |
| `0x70003ee550` | stops the cue at `+0x8` when the `+0x538` flag is set | C |
| `0x70003ee598` | vtable slot 4: stops the `+0x5f8` task and clears `+0x538` | I |
| `0x70003ee67c` | issues a manual stop when the `+0x538` flag is set | C |
| `0x70003ee694` | restarts the fade to 1.0 on the cue at `+0x8` | C |
| `0x70003ee6c8` | returns the 16-bit cue level when the `+0x538` flag is set | I |
| `0x70003ee6fc` | vtable slot 7: lazily creates the `+0x350` object, then clamps `f_7001824f80`()'s low 16 bits against... | I |
| `0x70003ee738` | game-state gate then stadium music selection calls | I |
| `0x70003ee8b4` | forwards to `f_70003dfc0c` and flags when `+0x4` is not `0x10` | I |
| `0x70003ee918` | vtable slot 5: starts or stops the cue from `+0x41` and `+0x538` | I |
| `0x70003eea08` | ducking update: level of 1 or more triggers the PA duck path | I |
| `0x70003eea64` | thunk: `x0` += 8, `x1` = 0, tails `f_70003dfee4` (reached from the `DUCKED_PA_ON` caller) | I |
| `0x70003eea70` | "`ReloadSaveData`": reopens "`PA_SAVE.BIN`" and reparses the PA save under a `__cxa_guard` | C |
| `0x70003eec94` | saves the "`paSave`" records to "`PA_SAVE.BIN`": opens with `f_70003d5a00` and writes through f_700... | C |
| `0x70003eedb4` | empty slot 6 stub of the PA announcer vtable `0x700217d1d8`, 4 bytes | I |
| `0x70003eedb8` | initialises the object using the `+0x218` vtable | I |
| `0x70003eede8` | 4-byte thunk: tail-calls `f_70003e1d34` | I |
| `0x70003eedec` | vtable slot 15: sets `ST32[x2+0x1c]` = `0x800` and branches on `LD8[x1+0x24]` before calling `f_70000a8df0` | I |
| `0x70003eee74` | vtable slot 1 destructor: `f_70003d4e8c` then frees this | C |
| `0x70003eee98` | initialises with the `+0x2f8` vtable and returns 1 | I |
| `0x70003eeec8` | vtable slot 17: when `+0x420` is set, indexes the `0x30`-byte record at `+0x4bc` and reads its `+0x8` fie... | I |
| `0x70003eef1c` | vtable slot 1 destructor: `f_70003d4e8c` then frees this | C |
| `0x70003eef40` | constructs with the `+0x708` vtable and the `+0x540` slot | I |
| `0x70003eef90` | vtable slot 15: copies `LD8[x1+0x24]` into `+0x538`, clears `+0x531`, then configures the non-1 case | I |
| `0x70003ef070` | vtable slot 26 thunk: tail-calls `f_70003e1d34`, two callers | I |
| `0x70003ef074` | vtable slot 16: calls `f_70003dd808` then `f_70003dead0` and returns the low bit of its result | I |
| `0x70003ef0bc` | vtable slot 0: installs the `+0x708` vtable, releases the `+0x540` sub-object and tails `f_70003d4e8c` | I |
| `0x70003ef0f4` | vtable slot 1 deleting destructor: installs the `+0x708` vtable, releases `+0x540`, `f_70003d4e8c`, tai... | I |
| `0x70003ef134` | copies a 32-bit entry from `+0x4c0` then tail-calls `f_70003e1d34` | I |
| `0x70003ef164` | vtable slot 15: sets `x2+0x20` = `0x26`, clears the `+0x45c` entry for `LD16[x1+0x22]` & 7 and reports it... | I |
| `0x70003ef19c` | vtable slot 26 thunk: tail-calls `f_70003e1d34` | I |
| `0x70003ef1a0` | vtable slot 1 destructor: `f_70003d4e8c` then frees this | C |
| `0x70003ef1c4` | constructs with the `+0x788` vtable and clears the `+0x530` slot | I |
| `0x70003ef250` | builds a cue from `x1` with several cue calls then `f_70003d4e8c` | I |
| `0x70003ef324` | vtable slot 15: reads `LD16[x1+0x22]` and `LD8[x1+0x24]` and updates the `+0x7bc` ambience state via f_... | I |
| `0x70003ef72c` | vtable slot 0 teardown: installs the `+0x788` vtable, releases the `+0x770` and `+0x728`/`+0x530` sub-obj... | I |
| `0x70003ef7a8` | destructor: clears the `+0x770` block then frees this | C |
| `0x70003ef82c` | constructs with the `+0x688` vtable and stores at `+0x150` | I |
| `0x70003ef85c` | 4-byte thunk: tail-calls `f_70003e1d34`, single caller | I |
| `0x70003ef860` | vtable slot 15: when the `+0x7a8` id and the `+0x518` flag are non-zero, computes and stores the valu... | I |
| `0x70003ef910` | vtable slot 1 destructor: `f_70003d4e8c` then frees this | C |
| `0x70003ef934` | lazily creates the "`SKAT_PGPXPPG`" parameter object at this`+0x270` via `f_70003ef9d0` | C |
| `0x70003ef998` | virtual call slot 1 on the object at `+0x270` | I |
| `0x70003ef9d0` | constructs `SKAT_PGPXPPG` with the `+0x760` vtable, then tears down | I |
| `0x70003efa1c` | vtable slot 24: strncmp's 8 bytes of script prefix, handles "`NoPrefix`" / "`Coach:`" and builds... | C |
| `0x70003efc4c` | vtable slot 15: stores `LD8[x1+0x26]` at `+0x52d` and `0x80000000` into the `+0x45c` slot for LD16[`x1+0x2`... | I |
| `0x70003efc94` | vtable slot 3: forwards to `f_70003d85c0` and returns `x2` | I |
| `0x70003efcb8` | vtable `0x700217d778` slot 1 deleting destructor (coach/script class): `f_70003d4e8c` then tail f_700... | I |
| `0x70003efcdc` | resets two sub-objects then calls `f_70003efd0c` | I |
| `0x70003efd0c` | reallocates the buffer held at `+0x40` with new[] and free | C |
| `0x70003efdc8` | resets the block at `+0x48` and tail-calls `f_70003f4c60` | I |
| `0x70003efdf0` | large camera build: allocates arrays and resolves entries via `f_70003f1ad8` | C |
| `0x70003f0180` | camera/dissolve step: logs the "`ALERT: Context at (%3.3f,%3.3f,%3.3f) is %s (%u)`" case and driv... | C |
| `0x70003f098c` | stops a camera: sets `+0xa88`=1 and clears `+0xe0` | I |
| `0x70003f09c0` | camera context update reaching the `f_70003f0180` `ALERT` diagnostic | C |
| `0x70003f0ba0` | large switch on `x1`-2 up to `0x3b` then tail-calls `f_70003f85e4` | I |
| `0x70003f1000` | dispatch on `LD32[+0x58]` of the `+0xa8` object: runs `f_70016703f0` / `f_7001657330` and tails `f_70003f85e4` | I |
| `0x70003f13f4` | returns 1 when the state id at `+0x28` is `0x3eb` | I |
| `0x70003f1428` | allocates and constructs a `CameraCore` at `+0x278` | C |
| `0x70003f1470` | builds the camera system: installs the `+0xaa0` vtable and loads "`CameraCore`" / "$(`PLATFORM`)/CAME... | C |
| `0x70003f1534` | camera update: vtable from `+0xaa0`, then `f_70003f30d0` and `f_70003f2f90` | I |
| `0x70003f15b0` | destructor: `f_70003f1534` then frees this | C |
| `0x70003f15d4` | resets two subsystems at `+0x10` and `+0xc10` via `f_70003f3834` | I |
| `0x70003f15fc` | camera-manager reset: clears `+0x1808` then calls `f_70003f3188` | I |
| `0x70003f1650` | builds a `CAMERAS`/`%s`.CAM path via strncpy and `f_70003f2310` | C |
| `0x70003f16b8` | resets the camera stack at `+0x1888` and the `+0xad0` block | I |
| `0x70003f16f0` | looks up an entry in the camera map at `+0x1888` | I |
| `0x70003f1738` | camera map insert and lookup at `+0x1888` via `f_70003f60c0` | I |
| `0x70003f17d8` | reads the camera count at `+0x1808` then calls `f_70003f60c0` | I |
| `0x70003f1840` | grows the vector at `+0x1838` via `f_70003f18f0` | I |
| `0x70003f18f0` | reallocates an array with operator new[] and free, copies entries | C |
| `0x70003f1ad8` | lookup by `x1` and `x2` in the map at `+0x1888` | I |
| `0x70003f1b44` | calls `f_70003f2de0` on the `+0x1888` map, uses `+0x180c` | I |
| `0x70003f1bb0` | camera search: logs "`Warning! Could NOT find a qualified Camera`" when no candidate matches and... | C |
| `0x70003f1f40` | divides `x1` by the stride at `x0` and reallocates with new[] | C |
| `0x70003f210c` | initialises a `0x20`-stride record and zeroes its pointers | I |
| `0x70003f212c` | frees the buffer at `+0x30` when the `+0x2c` count is nonzero | C |
| `0x70003f21a0` | frees the header-adjusted array at `+0x38` and clears it | C |
| `0x70003f227c` | reallocates the buffer owned by `+0x8` with new[] and free | C |
| `0x70003f2310` | loads a camera set: sprintf's "`$(PLATFORM)/CAMERAS/%s.CAM`" and the .PLB variant, allocating wit... | C |
| `0x70003f2d60` | linear search of the map comparing the key at `+0x8` | I |
| `0x70003f2da0` | second linear search keyed on `LD32[x0]` | I |
| `0x70003f2de0` | memsets a record then runs the playlist setup helpers | C |
| `0x70003f2f18` | compares two pointers' 32-bit targets, returns 0/-1/1 | I |
| `0x70003f2f3c` | init: calls `f_70003f379c` on `+0x8`, inits `+0xac8`, clears `+0xac0` | I |
| `0x70003f2f90` | destroys `+0xac8` then `+0x8` sub-objects | I |
| `0x70003f2fb8` | creates the "`Game Camera`": operator new(`0x7c0`), `f_70003f3900` on `+0x8`, and a `+0xac8` blob | C |
| `0x70003f30d0` | resets `+0x8` via `f_70003f3904`, tests list head `+0xa90` | I |
| `0x70003f3188` | large update: flag `+0xa88`, calls `f_70003f3908` and `f_70003f09c0` | I |
| `0x70003f34c0` | writes float constants around `+0x4f8`, clears `+0x51c`, sets `+0x570` | I |
| `0x70003f3580` | destructor: calls `f_700119dc40` then frees this | C |
| `0x70003f35a4` | vtable slot 5: copies four 16-byte pairs from `x1+0x8`..`+0x38` into `+0x118`..`+0x148`, then dispatches... | I |
| `0x70003f360c` | vtable slot 16: returns this + `0x940`, the address of the camera's `0x940` sub-object | I |
| `0x70003f3618` | vtable slot 4: copies the 8-byte value and `+0x8` word from `+0xa48` into `+0x78`/`+0x80` and clears `+0x50` | I |
| `0x70003f3640` | vtable slot 3: reads the `+0x50` pair and the `+0x88` float, then evaluates the curve via `f_70003f6fe`... | I |
| `0x70003f3790` | empty slot 0 stub of the 5-slot vtable `0x700217d938`, 4 bytes | I |
| `0x70003f3794` | vtable slot 1: tail-calls operator delete on this | I |
| `0x70003f3798` | empty slot 2 stub of vtable `0x700217d938`, 4 bytes | I |
| `0x70003f379c` | constructs outer object: vtable from `+0xae8`, calls `f_70003f70a4` | I |
| `0x70003f3834` | clears four fields `+0xa58`..`+0xa70`, resets `+0x7a0` | I |
| `0x70003f3890` | initialises `+0x7a0` group with vtable from `+0xae8` | I |
| `0x70003f38dc` | destructor: calls `f_70003f3890` then frees this | C |
| `0x70003f3900` | empty 4-byte stub called from the "Game Camera" setup at `0x70003f2fb8` | I |
| `0x70003f3904` | empty 4-byte stub called from `0x70003f30d0` | I |
| `0x70003f3908` | checks `+0xa30` then updates camera chain, tail `f_70003f3ee4` | I |
| `0x70003f39d8` | camera blend: if the `+0xa28` target exists, advances its `+0x18` float via `f_70003f7730` / `f_70003f7a`... | I |
| `0x70003f3b78` | advances `+0x7a0` state: float compare with zero | I |
| `0x70003f3cc4` | gated update: byte `+0xa82` selects spline at `+0x530` | I |
| `0x70003f3ee4` | sums floats `+0x2bc`/`+0x2c0`, calls `f_70003f648c` then `f_7001c1fef0` | I |
| `0x70003f3fe8` | "`SetView`": applies a camera `view`, writing `+0xa40`/`+0xa4c` and the "`view`" field through f_7000... | C |
| `0x70003f443c` | "`SetDelta`": stores the incoming "`transition`" at `+0xa28` and sets the delta fields via `f_70003f`... | C |
| `0x70003f4754` | resets `+0x7a0` group with index 0 | I |
| `0x70003f478c` | resets `+0x7a0` group via `f_70003f7280` and `f_70003f72f4` | I |
| `0x70003f47c4` | evaluates angles with `f_70003f7f10` then stores via `f_70003f69e8` | I |
| `0x70003f48f4` | loops track points testing a flag bit, calls `f_70003f6948` | I |
| `0x70003f4a8c` | reads index `+0x10`, updates `+0x7a0`, tail `f_70003f6558` | I |
| `0x70003f4b54` | thunk: `x0` += `0x9f0`, tail-calls `f_70003f6558`, three callers | I |
| `0x70003f4b5c` | gates on `+0xa28`, resets `+0x3f8` via `f_70003f6900` | I |
| `0x70003f4bcc` | clears `0x58`-byte struct, sets `+0x28` and `+0x50` to 1000 | I |
| `0x70003f4bfc` | clears `0x58`-byte struct, sets `+0x28` and `+0x50` to 1000 | I |
| `0x70003f4c2c` | empty 4-byte stub reached from `0x70003efdc8` and `0x70003f21a0` in the camera code | I |
| `0x70003f4c30` | initialises struct with sentinels `0x7fe` at `+0x14` and `0x1ffffe` | I |
| `0x70003f4c60` | frees buffer at `+0x40` when flag `+0x38` is set | C |
| `0x70003f4cc8` | copies `0x24` bytes of fields from `x1` to `x0` | I |
| `0x70003f4d28` | compares `+0x20` with `x1`, extracts byte flags `+0x12`/`+0x13` | I |
| `0x70003f4d4c` | flag getter: returns ROR32(`LD8[this+0x12]`, 5) & 1, i.e. bit 5 of the byte at `+0x12` | I |
| `0x70003f4d58` | flag getter: returns ROR32(`LD8[this+0x13]`, 4) & 1, i.e. bit 4 of the byte at `+0x13` | I |
| `0x70003f4d64` | clears small struct and stores `x8` at `+0x20` | I |
| `0x70003f4d84` | empty 4-byte stub called from `0x70003f1534` | I |
| `0x70003f4d88` | dispatches on ids `+0x10`/`+0x14` to `f_70003f4e04` and `f_70003f5148` | I |
| `0x70003f4e04` | playlist fallback for a batter mismatch: logs "... | C |
| `0x70003f5148` | searches fields from `+0x10` for sentinel `0x7fe` | I |
| `0x70003f52c0` | scans table for entries not equal to -2 | I |
| `0x70003f5678` | scans table for entries not equal to `0x1ffffe` | I |
| `0x70003f59f0` | const getter: returns 1; two callers in the camera code | I |
| `0x70003f59f8` | returns whether `x1` is 0 or equals `+0x1c`+1 | I |
| `0x70003f5a10` | maps index through table at `+0x95c`, clears `+0x1c` | I |
| `0x70003f5a30` | vtable slot 2: clears the 64-bit field at `+0x1c` of the curve object | I |
| `0x70003f5a38` | virtual call via vtable`+0x18`, stores `x19` at `+0x8` | I |
| `0x70003f5a78` | virtual call via vtable`+0x18`, clears `+0x8`..`+0x1c` | I |
| `0x70003f5ab8` | vtable slot 3: writes the `0x100000001` pair into `+0x8` and `+0x14`, copies it to `+0x10`, and clears `+0x1c` | I |
| `0x70003f5ad8` | vtable slot 4: computes sinf curve into `+0x10`/`+0x14` | C |
| `0x70003f5bb8` | vtable slot 3: seeds the `0x20000000`/1 pair at `+0x8` and `+0x14`, the float `0x3dcccccd` at `+0x10`, and... | I |
| `0x70003f5be0` | vtable slot 4: sinf and pow curve, writes `+0x24` | C |
| `0x70003f5cc4` | vtable slot 3: writes the (1,3) word pair into `+0x8`/`+0x14`, `+0x10` and `+0x24`, and clears `+0x1c` | I |
| `0x70003f5cf0` | vtable slot 2: recomputes the curve from the float at `+0x18` using the `0x37270000` epsilon and writ... | I |
| `0x70003f5da4` | vtable slot 4: sinf/powf curve from `+0x18`, frees temporaries | C |
| `0x70003f5f00` | empty slot 0 stub of the 5-slot curve vtable `0x700217d990` | I |
| `0x70003f5f04` | vtable slot 1 of `0x700217d990`: tail-calls operator delete | I |
| `0x70003f5f08` | vtable slot 1 of `0x700217d9c8`: tail-calls operator delete | I |
| `0x70003f5f0c` | vtable slot 1 of `0x700217da00`: tail-calls operator delete | I |
| `0x70003f5f10` | sets constants at `+0x10`/`+0x20` then tail `f_70003f7548` | I |
| `0x70003f5f60` | vtable slot 3: evaluates the keys at `x20+0x28` / `+0x1c` against `x1+0x18` with `f_70003f6fe0` / f_70003... | I |
| `0x70003f6034` | copies camera params from `x1` into `+0x30`..`+0x68` | I |
| `0x70003f60c0` | copies fields from `x1` into `+0x8`.., clears `+0x40`/`+0x70` | I |
| `0x70003f6148` | if `+0x14` set, evaluates angles at `+0x1c` via `f_70003f7f10` | I |
| `0x70003f619c` | returns `+0x1c` unless mode `+0x14` is 1, then `f_70003f7d28` | I |
| `0x70003f61f0` | vtable slot 1 of `0x700217da38`: tail-calls operator delete | I |
| `0x70003f61f4` | empty slot 4 stub of the 5-slot curve vtable `0x700217da38` | I |
| `0x70003f61f8` | initialises struct: `+0x10`=2, base pointer at `+0x0` | I |
| `0x70003f6228` | empty 4-byte stub with three callers in the camera code | I |
| `0x70003f622c` | destructor: calls `f_70003f6228` then frees this | C |
| `0x70003f6250` | state machine on `+0x10`-1 computing float output | I |
| `0x70003f63e4` | computes clamped 1-t blend, stores result at `+0x18` | I |
| `0x70003f640c` | returns sign flag of float argument, clears `+0x14` | I |
| `0x70003f6420` | setter: `ST32[this+0x10]` = `x1` (one curve parameter) | I |
| `0x70003f6428` | setter: `ST32[this+0x8]` = `x1` | I |
| `0x70003f6430` | setter: `ST32[this+0xc]` = `x1` | I |
| `0x70003f6438` | returns not `f_70003f7d0c` of /`+0x18` - `+0x20`/ | I |
| `0x70003f6460` | abs difference of `+0x18`/`+0x20`, clears `+0x28`..`+0x30` | I |
| `0x70003f6470` | resets curve state: clears the 64-bit field at `+0x18`, the words at `+0x20`/`+0x2c` and the byte at `+0x30` | I |
| `0x70003f6484` | clear: `ST32[this+0x28]` = 0 | I |
| `0x70003f648c` | advances blend gated on mode `+0x8`, wraps via `f_70003f7bcc` | I |
| `0x70003f6558` | advances blend between `+0x8` and `+0xc` via `f_70003f7bcc` | I |
| `0x70003f663c` | blends from `+0x20` via `f_70003f7bcc`, clears `+0x2c` | I |
| `0x70003f6708` | constructs three sub-objects via `f_70003f61f8`, vtable `+0xb18` | I |
| `0x70003f674c` | destroys three sub-objects at `+0x8`/`+0x40`/`+0x78` | I |
| `0x70003f6790` | destructor: calls `f_70003f674c` then frees this | C |
| `0x70003f67b4` | updates three sub-objects at `+0x8`/`+0x40`/`+0x78` | I |
| `0x70003f67f8` | applies `f_70003f63e4` to three sub-objects | I |
| `0x70003f683c` | applies `f_70003f640c` to three sub-objects | I |
| `0x70003f6880` | forwards `x1` to `f_70003f6420` on `+0x8` and `+0x40` | I |
| `0x70003f68bc` | forwards `x1` to `f_70003f6428` on three sub-objects | I |
| `0x70003f68f8` | thunk: `x0` += `0x40`, tail-calls the `+0xc` setter `f_70003f6430` | I |
| `0x70003f6900` | ORs `f_70003f6438` results over `+0x8`/`+0x40`/`+0x78` | I |
| `0x70003f6948` | resets three sub-objects via `f_70003f6470` | I |
| `0x70003f6978` | calls `f_70003f6484` on `+0x8`/`+0x40`/`+0x78` | I |
| `0x70003f69a8` | applies float from `x1` to three sub-objects | I |
| `0x70003f69e8` | applies float from `x1` via `f_70003f6558` three times | I |
| `0x70003f6a28` | sums squared sub-object differences then square root | I |
| `0x70003f6a7c` | initialises object: base from `+0xb20`, clears `+0x40` | I |
| `0x70003f6ab0` | empty 4-byte stub called from `0x70003f6ab4` and `0x70003f7170` | I |
| `0x70003f6ab4` | destructor: calls `f_70003f6ab0` then frees this | C |
| `0x70003f6ae0` | state machine on `+0xc`-1 writing floats to `+0x14`/`+0x1c` | I |
| `0x70003f6df0` | interpolates between `+0x20` and `+0x28`, stores `+0x1c` | I |
| `0x70003f6e34` | returns sign flag of float arg, stores `x1` at `+0x8`/`+0xc` | I |
| `0x70003f6e48` | setter used by `f_70003f7280`: `ST32[this+0xc]` = `x1` | I |
| `0x70003f6e50` | setter used by `f_70003f70a4`: `ST32[this+0x8]` = `x1` | I |
| `0x70003f6e58` | measures difference between `+0x2c` and `+0x14` vectors | I |
| `0x70003f6ec8` | clears timer fields from `+0x14` to `+0x4c` | I |
| `0x70003f6ee8` | clear: `ST32[this+0x44]` = 0 | I |
| `0x70003f6ef0` | sets timing pair from `x1` floats, wraps via `f_70003f7bcc` | I |
| `0x70003f6fe0` | sets two floats from `x1`, wraps via `f_70003f7bcc` | I |
| `0x70003f70a4` | constructs camera sub-objects, tail `f_70003f68bc` | I |
| `0x70003f7170` | destroys `+0x250` group via `f_70003f6228` and `f_70003f674c` | I |
| `0x70003f71cc` | destructor: calls `f_70003f7170` then frees this | C |
| `0x70003f71f0` | resets `+0x18` timer and `+0x218`/`+0xb8` sub-objects | I |
| `0x70003f7238` | calls `f_70003f6ee8` then `f_70003f6484` on sub-objects | I |
| `0x70003f7280` | stores `x1` at `+0x10`, forwards to three sub-objects | I |
| `0x70003f72e4` | setter called from `SetView`: `ST32[this+0x8]` = `x1` | I |
| `0x70003f72ec` | setter called from `SetView` and `SetDelta`: `ST32[this+0xc]` = `x1` | I |
| `0x70003f72f4` | clears `+0x14`, calls `f_70003f6e34` then `f_70003f683c` | I |
| `0x70003f7360` | computes delta between `+0x7c` and `+0x2c`, calls `f_70003f7d28` | I |
| `0x70003f73a4` | sums angles at `+0x188`/`+0x1c0`/`+0x1f8` via `f_70003f7f10` | I |
| `0x70003f73f8` | blends `+0x168` toward `+0x7c` target via `f_70003f69e8` | I |
| `0x70003f74a0` | blends `+0xb8` toward `+0x7c` target via `f_70003f69e8` | I |
| `0x70003f7548` | main `+0x218` camera update: `f_70003f6250`, `f_70003f6ae0`, `f_70003f7f10` | I |
| `0x70003f7730` | updates `+0x18` blend then tail `f_70003f67f8` | I |
| `0x70003f7798` | `SetView` path: reads `+0x238`/`+0x270`, updates `+0x218` camera | I |
| `0x70003f7ac4` | measures `+0x218` sub-objects then tail `f_70003f7548` | I |
| `0x70003f7bcc` | wraps angle into range using fmodf | C |
| `0x70003f7c2c` | wraps with fmodf then scales by 0.0173 | C |
| `0x70003f7c9c` | wraps with fmodf and scales by 57.25 | C |
| `0x70003f7d0c` | tests /`x0`/ against 1e-4 epsilon | I |
| `0x70003f7d28` | computes heading from `+0x0`/`+0x8` using atan2f | C |
| `0x70003f7f10` | evaluates spline angle via fmodf, cosf and sinf | C |
| `0x70003f80a4` | initialises camera view: `f_70003f5f10`, clears `+0x50`/`+0x78` | I |
| `0x70003f80dc` | empty slot 0 stub of the 5-slot vtable `0x700217daf0` | I |
| `0x70003f80e0` | vtable destructor: calls `f_70003f80dc` then frees this | C |
| `0x70003f8104` | vtable slot 3: evaluates the camera curve from `+0x28`/`+0x30`/`+0x50` through `f_70003f6fe0`, `f_70003f65`... | I |
| `0x70003f85d8` | vtable slot 4: clears the byte at `+0x78` and the two words at `+0x50` | I |
| `0x70003f85e4` | setter: `ST64[this+0x50]` = `x1`, five camera callers | I |
| `0x70003f85ec` | setter: `ST64[this+0x58]` = `x1` | I |
| `0x70003f85f4` | setter: `ST8[this+0x78]` = `x1` | I |
| `0x70003f85fc` | constructs camera: `f_70003f5f10` then `f_70003f94e8`, clears `+0xda` | I |
| `0x70003f8640` | empty slot 0 stub of the 5-slot vtable `0x700217db28` | I |
| `0x70003f8644` | vtable destructor: calls `f_70003f8640` then frees this | C |
| `0x70003f8668` | copies vec3 from `x1` to `+0x9c`, computes its length | I |
| `0x70003f86fc` | clears `+0xd4` and sets `+0xd8` to 1 | I |
| `0x70003f8710` | vtable slot 3: blends the two floats at `x1+0x44` with `f_70013f1050` / `f_70013f16e0` and calls f_7000... | I |
| `0x70003f8ae0` | large camera solver: compares `x0` with `0x51`, two branches | I |
| `0x70003f91f0` | converts angles `+0x1c`/`+0x24` via `f_70003f7c9c` | I |
| `0x70003f9374` | reads `+0x44` and table `+0xe70`, scales via `f_70003f7c9c` | I |
| `0x70003f94e8` | vtable slot 4: mode `-0x68`==`0x11`, writes `+0x50` and `+0x100` | I |
| `0x70003f9628` | setter: `ST64[this+0x50]` = `x1`, two camera callers | I |
| `0x70003f9630` | copies 12-byte id from `x1` then clears `+0x84` | I |
| `0x70003f9658` | copies 12-byte id from `x1` then clears `+0x90` | I |
| `0x70003f9680` | mode `+0x10`==`0x11`: sets `+0xf8` to -1 or 0 | I |
| `0x70003f96b8` | copies target `+0x50` into `+0x78`, sets mode `+0x8`=2 | I |
| `0x70003f96f4` | initialises camera: base `+0xb50`, clears `+0x50` and `+0x88` | I |
| `0x70003f9734` | empty slot 0 stub of the 5-slot vtable `0x700217db60` | I |
| `0x70003f9738` | vtable destructor: calls `f_70003f9734` then frees this | C |
| `0x70003f975c` | vtable slot 3: samples the `+0x28` key against `x1+0x168` and evaluates the curve with `f_70003f6fe0` /... | I |
| `0x70003f9a24` | vtable slot 4: clears `+0x50` and the halfword at `+0x88`, then stores `x8` at `+0x78` | I |
| `0x70003f9a38` | clear: `ST32[this+0x84]` = 0 (float), five callers | I |
| `0x70003f9a40` | setter: `ST64[this+0x50]` = `x1`, ten camera callers | I |
| `0x70003f9a48` | initialises three int fields at `+0x78`, `+0x7c` and `+0x80` of `x0` to 0, 1 and 2 | I |
| `0x70003f9a58` | initialises camera: base `+0xb88`, clears `+0x50` and `+0x78` | I |
| `0x70003f9a94` | empty function, 5 lines: vtable slot 0 stub with no operations at all | I |
| `0x70003f9a98` | vtable destructor: calls `f_70003f9a94` then frees this | C |
| `0x70003f9abc` | vtable slot 3: reads `+0x28` and `+0x30` of `x0`, calls three audio helpers and ends in a float add/divide | I |
| `0x70003f9f04` | vtable slot 4 reset: stores 0 into `+0x50`, `+0x78` (64-bit) and `+0x80` (32-bit) of `x0` | I |
| `0x70003f9f14` | copies target `+0x50` into `+0x78`, sets mode `+0x8`=2 | I |
| `0x70003f9f50` | stores target `+0x50`, copies its 12-byte id to `+0x78` | I |
| `0x70003f9f74` | initialises `0x50`-byte struct filling `0x01` byte patterns | I |
| `0x70003f9fa4` | clears `+0x20`, fills `0x01` pattern at `+0x8`/`+0x18` | I |
| `0x70003f9fbc` | stores bytes at `+0x10`/`+0x11` and ids at `+0x0` | I |
| `0x70003f9fd4` | stores vector pairs at `+0x28`/`+0x38`, recomputes `+0x18` | I |
| `0x70003f9ff8` | large camera matrix build with sinf/cosf and `f_70003f7c2c` | C |
| `0x70003fa9c8` | large angle solver gated on byte `+0x8`, uses asinf | C |
| `0x70003fb154` | empty stub with no operations | H |
| `0x70003fb160` | builds hash map of Vec3 entries using operator new | C |
| `0x70003fb4c0` | walks list at `+0x10`, freeing nodes | C |
| `0x70003fb530` | hash table rehash: `__next_prime` then `f_70003fb8b0` | C |
| `0x70003fb8b0` | allocates aligned bucket array, throws on misalignment | C |
| `0x70003fbb10` | hash table rehash: `__next_prime` then `f_70003fbe90` | C |
| `0x70003fbe90` | allocates aligned bucket array, tail `f_70003fc0f0` | C |
| `0x70003fc0f0` | computes vec3 from `+0x38`/`+0x48`/`+0x50` or returns zero | I |
| `0x70003fc1a4` | initialises index triples 0,1,2 and clears `+0x54` | I |
| `0x70003fc1d4` | converts position at `+0x30` to floats at `+0x0`/`+0x8` | I |
| `0x70003fc44c` | loads `DraftModifiers`.xml, sets ids `0x13` at `+0xc40`/`+0xc48` | C |
| `0x70003fc4b0` | loads `frontend//rtts//DraftModifiers.xml` into the `RTTS` draft-modifier data | C |
| `0x70003fc9d0` | memsets `0x1600` bytes then loads RTTS data | C |
| `0x70003fd4b0` | reads player slot `+0x760+0x38`, compares it with 1 | I |
| `0x70003fd558` | validates player position, reports via `f_70006ac344` | C |
| `0x70003fd7e8` | looks up entry via `f_700043b2d8`, calls `f_70007aa010` | I |
| `0x70003fd848` | guard lookup via `f_700043b2d8`, returns 0 | I |
| `0x70003fd8a0` | walks slots from `0x7d` through manager at `+0x6c0` | I |
| `0x70003fd900` | reads player slot `+0x38`, validates, error via `f_70006ac344` | C |
| `0x70003fd9dc` | guard lookup via `f_700043b2d8`, clears caller `+0x18` | I |
| `0x70003fda18` | guard lookup via `f_700043b2d8`, clears caller `+0x18` | I |
| `0x70003fda54` | guard lookup then `f_700044bfd4` returns entry | I |
| `0x70003fda94` | guard lookup then `f_700044bfec` with `x1` | I |
| `0x70003fdae4` | lookup then `f_700044c008` and `f_700044c024` chain | I |
| `0x70003fdb74` | guard lookup then `f_700044c03c` | I |
| `0x70003fdbc4` | guard lookup, clears caller slot `+0x18` | I |
| `0x70003fdc00` | guard lookup, clears caller slot `+0x18` | I |
| `0x70003fdc3c` | guard lookup, clears caller slot `+0x18` | I |
| `0x70003fdc78` | range-checks `x0-0x87` against `0x12`, then `f_700044c0bc` | I |
| `0x70003fdd74` | guard lookup then `f_700044c0bc`, returns 0 | I |
| `0x70003fddc4` | guard lookup then `f_700044c09c`, returns 0 | I |
| `0x70003fde14` | calls `f_7001824b74`(`0x14`), tests low byte | I |
| `0x70003fde34` | calls `f_7000405808`(1,3) then compares index below 4 | I |
| `0x70003fde9c` | lazily creates `+0x350` singleton, then `f_7000405808` lookup | I |
| `0x70003fdfa8` | looks up `0xd06` in manager `+0x6c0`, tests `f_7000405808` | I |
| `0x70003fe074` | lazy `+0x350` singleton then `f_7000405808` lookup | I |
| `0x70003fe200` | reads word `+0x32` of `+0x350` object, then lookup | I |
| `0x70003fe4f0` | reads team data `+0xc48` and id `0x3cf` | I |
| `0x70003fe5b8` | maps code `x0` through table at `x10` | I |
| `0x70003fe624` | reads `+0x998` sub-object's `+0xc`, calls `f_7000405808` | I |
| `0x70003fe764` | reads `+0x998` sub-object's `+0xc`, calls `f_7000406558` | I |
| `0x70003fe8a8` | guard lookup with key `0x3b36`, returns 0 | I |
| `0x70003fe8f0` | guard lookup with key `0x3b37`, returns 0 | I |
| `0x70003fe938` | guard lookup with key `0x3b38`, returns 0 | I |
| `0x70003fe980` | lazy `+0x350` manager then keyed `f_7000405808` lookup | I |
| `0x70003fec90` | guard lookup then `f_700044c054`, returns 0 | I |
| `0x70003fece0` | guard lookup then `f_700044c078` and `f_700044c09c` | I |
| `0x70003fed6c` | guard lookup then `f_700044c128`, returns false | I |
| `0x70003fedc0` | guard lookup with key `0x3bb8`, returns 0 | I |
| `0x70003fee0c` | guard lookup with key `0x3bb8`, returns 0 | I |
| `0x70003fee58` | guard lookup with key `0x3bb8`, returns 0 | I |
| `0x70003feea4` | guard lookup with key `0x3bb8`, returns 0 | I |
| `0x70003feef0` | guard lookup with key `0x3bb8`, returns 0 | I |
| `0x70003fef3c` | guard lookup with key `0x3bb8`, returns 0 | I |
| `0x70003fef88` | guard lookup with key `0x3bb8`, returns 0 | I |
| `0x70003fefd4` | guard lookup with key `0x3b18`, returns 0 | I |
| `0x70003ff01c` | guard lookup with key `0x3b34`, returns 0 | I |
| `0x70003ff064` | guard lookup with key `0x3b32`, returns 0 | I |
| `0x70003ff0ac` | calls `f_70003ff400`(5) then reads manager `+0x6c0` | I |
| `0x70003ff400` | large keyed lookup guarded by `f_700043b2d8`, uses `f_700043db00` | I |
| `0x70003ffe94` | returns 0 or 0xb from two float comparisons | I |
| `0x70003fffbc` | looks up `0xd06` then `f_700040fa04` and `f_7000437c50` | I |

</details>
<details>
<summary><code>0x7000400000</code> to <code>0x700043ffff</code> · 582 functions</summary>

| Address | Role | Tag |
|---|---|---|
| `0x700040000c` | returns whether low byte of `x0` is at least `0x18` | I |
| `0x7000400020` | range check via `f_700043b2d8`, writes 0 to `x2` | I |
| `0x70004000e8` | looks up `0xd06` then tail `f_7000665d34` | I |
| `0x7000400110` | clears flag at `+0xca0`, then `f_700044c0bc` lookup chain | I |
| `0x7000400294` | guard lookup via `f_700043b2d8`, clears caller `+0x18` | I |
| `0x70004002e8` | guard lookup via `f_700043b2d8`, clears caller `+0x18` | I |
| `0x700040032c` | guard lookup via `f_700043b2d8`, clears caller `+0x18` | I |
| `0x7000400380` | guard lookup via `f_700043b2d8`, clears caller `+0x18` | I |
| `0x70004003d4` | guard lookup via `f_700043b2d8`, clears caller `+0x18` | I |
| `0x7000400428` | looks up `0xd06` then `f_7000def868` and `f_700043d320` | I |
| `0x70004004a8` | lazy `+0x350` manager, `f_700066cdf0` guard, keyed lookup | I |
| `0x700040079c` | calls `f_7001824b74` then `f_700181acf0` on `+0x760` | I |
| `0x7000400810` | player `+0x760` lookup via `f_700181a6bc` then `f_700044c024` | I |
| `0x7000400980` | calls `f_700043b308` then `f_7000453408` and `f_7000452c5c` | I |
| `0x7000400ae8` | byte range check via `f_700185bc80`, returns bool | I |
| `0x7000400b48` | predicate: calls `f_700185bc80` then checks object field `+0xc58` | I |
| `0x7000400bb8` | fills `0x1c8` bytes with `0xff` at `+0xa39`, clears 2 bytes | I |
| `0x7000400c94` | resolves index via `f_700040ac88`, tests `f_70003fdc78`, runs six helpers | I |
| `0x7000400d60` | tests `f_70003fdc78` flag, then chains `f_70003fddc4` and `f_70003fdd74` | I |
| `0x7000400db4` | two-argument wrapper over `f_700040ac88` and `f_70003fddc4`/`f_70003fdd74` | I |
| `0x7000400e88` | field reader chaining `f_70003fdc78`, `f_70003fddc4` and `f_70006abc34` | I |
| `0x7000400f58` | same record-field chain guarded by `f_70003fdc78`, eight callers | I |
| `0x7000401028` | checks `f_700040aa04` then indexes byte array at `+0x378` + argument | I |
| `0x700040106c` | lookup object at `+0x760` with id `0xd06`, returns `LD32[+0x1c8]` | I |
| `0x70004010f8` | lookup at `+0x760` with `0xd06`, transmits second argument | I |
| `0x70004011ac` | lookup at `+0x760` with `0xd06`, returns byte `+0xa18` | I |
| `0x7000401238` | lookup at `+0x760` with `0xd06`, returns byte `+0xa21` | I |
| `0x70004012c4` | bounds-checks index against 2, reads byte `+0xa2a`, else 0 | I |
| `0x70004012ec` | loads object at `+0x6c0`, tests +0, calls `f_700040fa90` | I |
| `0x7000401400` | tests index at most 2 then compares byte `+0xa3b` with zero | I |
| `0x7000401430` | clears reward state byte `+0xdb8` and block, tail-calls `f_7000401450` | I |
| `0x7000401450` | loads `frontend//rtts//AmateurRewards.xml` and logs the HSC and CWS tokens won | C |
| `0x70004032b8` | loops `f_7000400c94` over records, skipping negative indices | I |
| `0x700040346c` | runs `f_70004032b8` then tests record byte at `+0xdb9` | I |
| `0x70004034c0` | guards args then tail-calls `f_7000400bb8` with `+0x378` object | I |
| `0x7000403530` | vtable slot 47: adds `0x378` to this and tail-calls `f_7000400bb8` | I |
| `0x700040353c` | clears `0x240` bytes, formats game time and teams, calls `f_70004046f0` | C |
| `0x7000403600` | loads `frontend//rtts//AmateurSchedules.xml` with its `Highschool`, `College` and `Combine` stages | C |
| `0x70004046f0` | memsets `0x240` bytes then dispatches to `f_7000405808` and `f_7000406bfc` | I |
| `0x70004048d4` | fills match header then calls `f_7000404ca0` and `f_700075aaac` | C |
| `0x7000404950` | builds record list: repeated `f_700043b2d8`, `f_700044c0dc`, `f_700044c9a0` | I |
| `0x7000404ca0` | bounds-checks id `0x12`, formats entry text, calls `f_7000405808` | I |
| `0x70004050f0` | large formatter looping `f_70018c16b0` and `f_7000405808` | I |
| `0x7000405808` | switches ids 1..8, dispatches `f_700042a808`, returns `0x126` | I |
| `0x7000405e4c` | guards null out-param, clears it, appends via `f_700044c0dc` | I |
| `0x7000405f10` | guards and clears out-param, then reads through `f_700044c9d8` | I |
| `0x7000405fe8` | range-checks id against `0x11` and 3, returns case index | I |
| `0x7000406088` | validates case id 1..8 then calls `f_7000406340` | I |
| `0x7000406340` | counts entries comparing byte `+0xf` while walking `f_700043b2d8` list | I |
| `0x7000406494` | bounds-checks id against `0x12` then forwards to `f_7000405808` | I |
| `0x7000406558` | bounds-checks id at most `0x11`, walks list via `f_700043b2d8` | I |
| `0x70004066c0` | walks ids up to `0x11` calling `f_7000406558` and `f_7000405808` | I |
| `0x7000406930` | nested loop over list entries up to `0x12`, calls `f_700044c0dc` | I |
| `0x7000406b30` | searches `f_700043b2d8` list for argument, calls `f_700044c0dc` | I |
| `0x7000406bfc` | dispatches ids 3 and 3 through `f_7000406558` and `f_70004066c0` | I |
| `0x7000406dc0` | large list walker calling `f_7000406bfc` and `f_7000406930` | I |
| `0x7000407440` | bounds-checks id against 9 then appends entry via `f_700044c9d8` | I |
| `0x7000407600` | large driver: `f_70003fe074` first, then record helpers `f_70018263f8` etc | I |
| `0x7000407de0` | checks pointer at `+0x350`, builds text via `f_70018263f8` | I |
| `0x7000408058` | maps ids 1..8 via `f_7000406558`, returns `x20` plus offset | I |
| `0x7000408170` | counts entries whose byte at `+0xf` is below threshold | I |
| `0x70004082d0` | lookup id `0xd06`, then `f_7000405808` and `f_70018263f8` | I |
| `0x7000408578` | searches list via `f_700043b2d8`, returns `f_700044c9ec` result | I |
| `0x7000408648` | same list search forwarding both arguments to `f_700044c9ec` | I |
| `0x7000408718` | three-dimension bounds check then indexed LD32 table read | I |
| `0x7000408754` | writes 3, 0, 5 at +0, +1, +5 of struct | I |
| `0x700040876c` | loads `Colleges.xml` via `f_7000408800` and clears college fields | C |
| `0x7000408800` | loads `frontend//rtts//Colleges.xml` and closes by writing 0 through the pointer at `+0xcc8` | C |
| `0x700040a9d4` | index at most `0x12`, reads 6-byte row at `+0xd40` | I |
| `0x700040aa04` | returns true when the low-byte index is below `0x13` | I |
| `0x700040aa14` | guards index at most `0x12` then lookup at `+0x760` | I |
| `0x700040aab4` | reads byte at `+0xd40` + index*6 + 4 | I |
| `0x700040aae4` | validates highschool team id, warns via `f_700040cd68` | C |
| `0x700040ac88` | maps index below `0x13` to index`+0x87`, else `0x87` | I |
| `0x700040aca0` | byte-indexed record builder calling `f_70018c16b0` with two ids | I |
| `0x700040b190` | highschool record builder, warns then tail-calls `f_7000408754` | C |
| `0x700040bd30` | vtable slot 48: calls `f_7000408754` on each 6-byte record from this`+0xe8` up to `+0x154` | I |
| `0x700040bde4` | zero-initialises `0x53`-byte struct and stores pointer at `+0x40` | I |
| `0x700040be08` | clears fields `+0x48` and `+0x89` and sets three pointers | I |
| `0x700040be50` | returns 1 when the argument is below 3 | I |
| `0x700040be5c` | computes `x0`*`0x2eb` + `x1`*`0x53` offset into table at `+0xf00` | I |
| `0x700040be8c` | index at most 2 then reads byte `+0x51` of `0x53`-stride row | I |
| `0x700040becc` | index at most 2 then reads byte `+0x52` of `0x53`-stride row | I |
| `0x700040bf0c` | index at most 2, lookup `f_70006b9aa8`, returns byte `+0x40` | I |
| `0x700040c210` | index at most 2 then LD16 from halfword table at `+0x36c` | I |
| `0x700040c230` | reads count at `+0x378`, returns byte from table at `+0x372` | I |
| `0x700040c25c` | reads count at `+0x378`, returns byte from table at `+0x375` | I |
| `0x700040c288` | reads count at `+0x378`, builds list via `f_70006b9aa8` | I |
| `0x700040c508` | computes `x0`*`0x2c1` + `x1`*`0x8d` offset into table at `+0xf28` | I |
| `0x700040c538` | index at most 4 then reads byte `+0x48` of `0x8d`-stride row | I |
| `0x700040c584` | two-dimensional index check then reads byte at `+0x40` | I |
| `0x700040c5e0` | two-dimensional index check then reads byte at `+0x44` | I |
| `0x700040c63c` | two-dimensional index check then reads byte at `+0x89` | I |
| `0x700040c698` | three-index bounds check then reads byte at `+0x49` | I |
| `0x700040c704` | three-index bounds check then reads byte at `+0x69` | I |
| `0x700040c770` | iterates table at `+0xf10` calling `f_700040c288` per row | I |
| `0x700040c920` | reads the `ballplayer_type`, `pitching_duty` and `position_player_duty` fields for `CBPOnboarding` | C |
| `0x700040cd08` | lookup at `+0x6c0` then calls `f_7000574c40`, returns 5 | I |
| `0x700040cd68` | maps a highschool team index (`x0-0x83`, below 4) through a table and returns 5 | C |
| `0x700040cda4` | lookup at `+0x6c0`, returns 2 or 3 by node test | I |
| `0x700040ce50` | lookup at `+0x6c0` then returns `0x84` or a field | I |
| `0x700040cf30` | logs name, playstyle, tokens via `f_700040d340`, tail `f_700040be08` | C |
| `0x700040d340` | loads `frontend//rtts//AttributeCategories.xml`, logging name, playstyle and showTokens per entry | C |
| `0x700040e050` | loads `frontend//rtts//CategoryPresets.xml`, logging name and playstyle per entry | C |
| `0x700040ef10` | vtable slot 49: calls `f_700040bde4` on `0x53`-strided records from this`+0x268`, tail `f_700040be08` at... | I |
| `0x700040f084` | clears out-param, checks flag at `+0x48`, calls `f_700066cc70` | I |
| `0x700040f0e8` | same out-param clear and `+0x48` byte test, `f_700066cc70` call | I |
| `0x700040f14c` | looks up record via `f_700043b2d8` and returns a bool | I |
| `0x700040f190` | second `f_700043b2d8` lookup returning the low result bit | I |
| `0x700040f1d4` | reads byte at +0 of `f_700044b304` result, compares with zero | I |
| `0x700040f21c` | returns whether byte `+0x3f` of record equals `0xff` | I |
| `0x700040f264` | writes `0xff` through second argument then rebuilds repertoire via `f_700183bb44` | I |
| `0x700040f390` | returns byte `+0x15` of record fetched by `f_700044b304` | I |
| `0x700040f3d8` | fetches record then tail-calls `f_70005398c0` with constant `0x635` | I |
| `0x700040f438` | builds the 32-bit code `0xf3f90635` and tail-calls the shared helper `f_70005398c0` | I |
| `0x700040f444` | returns byte at `+0x649a` of record fetched by `f_700044b304` | I |
| `0x700040f488` | returns LD32 at `+0x619c` of record | I |
| `0x700040f4c0` | loads record at `+0x760` and calls six f_700184xxxx accessors | I |
| `0x700040f81c` | returns LD32 at `+0x61a4` of record | I |
| `0x700040f860` | returns byte at `+0x61a1` of record | I |
| `0x700040f8a4` | returns byte at `+0x61a0` of record | I |
| `0x700040f8e8` | looks up type `0x32` via `f_700043db00` then `f_7000453408` | I |
| `0x700040f954` | looks up type `0x33` via `f_700043db00` then `f_7000453408` | I |
| `0x700040f9c0` | returns LD16 at `+0x6498` of record | I |
| `0x700040fa04` | returns byte at `+0x649b` of record | I |
| `0x700040fa48` | reads field at `+0x1a0cf` of `f_700043b308` result | I |
| `0x700040fa90` | returns byte at `+0x649c` of record fetched by `f_700044b304` | I |
| `0x700040fad4` | combines `f_700044b304` record with `f_700044b2d4` result | I |
| `0x700040fb40` | forwards to `f_700044b2d4` through a cleared stack temp | I |
| `0x700040fb78` | fetches record then clears a 32-bit field | I |
| `0x700040fbfc` | fetches record then calls `f_700043b070` and `f_700043b470` | I |
| `0x700040fc40` | iterates list at `+0x9a8` calling `f_700045af34` | I |
| `0x700040fcb0` | forwards to `f_700044b2d4` after clearing stack temp | I |
| `0x700040fce8` | clears out pointer then calls `f_700044b2d4` for switch case | I |
| `0x700040fd20` | fetches record via `f_700043b2d8` then calls `f_700043b3d8` | I |
| `0x700040fd58` | fetches record via `f_700043b2d8` then calls `f_700043b3ec` | I |
| `0x700040fd88` | forwards to `f_700044b2d4` with stack output cleared | I |
| `0x700040fdc0` | forwards to `f_700044b2d4` after clearing the out pointer | I |
| `0x700040fdf8` | calls `f_700043b2d8` then reads the returned pointer | I |
| `0x700040fe34` | clears out pointer and forwards to `f_700044b2d4` | I |
| `0x700040fe6c` | clears out pointer then calls `f_700044b2d4` and `f_700044b2a0` | I |
| `0x700040febc` | clears out pointer and forwards to `f_700044b2d4` | I |
| `0x700040fef4` | lookup at `+0x6c0` then tail-calls `f_7000def868` | I |
| `0x700040ff24` | lookup at `+0x760` then `f_700183b3c0` and `f_7000def844` | I |
| `0x700040ffac` | lookup at `+0x6c0` then tail-calls `f_700040ffdc` | I |
| `0x700040ffdc` | clears out pointer, looks up via `f_700183b3c0`, calls `f_7001844d48` | I |
| `0x70004101dc` | lookup at `+0x760` then `f_7001844d30` and `f_7001844f94` | I |
| `0x700041025c` | lookup at `+0x760` then `f_700183b3c0` into out slot | I |
| `0x70004102c0` | creates player options via `f_70004121a0` then `f_7000412680` | C |
| `0x70004108e8` | lookup at `+0x760` then `f_70002ebec0` on the result | I |
| `0x7000410930` | calls `f_70002ec2d8`(1) then converts float result to int | I |
| `0x7000410950` | reads and updates the RTTS draft save fields (`user_selected_team`, `draft_grade`, `draft_round`,... | C |
| `0x7000411704` | fetches record then calls `f_700044e378` | I |
| `0x7000411754` | fetches record, calls `f_700044e360`, then `f_70004117ac` | I |
| `0x70004117ac` | iterates records calling `f_700044e3c0` and `f_7000e23ca0` | I |
| `0x7000411a50` | guards null, loops with constant `0x4094` over `f_700044e378` | I |
| `0x7000411ad0` | computes `x0` + `x1`*65 offset into table at `+0xd48` | I |
| `0x7000411b10` | index at most 0xf then reads byte from table at `+0x379` | I |
| `0x7000411b50` | index at most 0xf then calls `f_7000414e50`, `f_7000413e14`, `f_7000416f00` | I |
| `0x7000411c50` | two-index bounds check then reads byte at `+0x40` | I |
| `0x7000411ca0` | index at most 3, fetches record, calls `f_7000671208` and `f_7000d210f4` | I |
| `0x70004120f8` | loads global via `f_70000001d0` and frees object at `+0xc80` | I |
| `0x70004121a0` | builds the "`createplayeroptions`" request string from "$(PLATFORM)" with snprintf and operator n... | C |
| `0x7000412624` | delegates to `f_700044e3c0` for index at most 0xf, else `0x26` | I |
| `0x7000412650` | delegates to `f_700044e398` for index at most 0xf | I |
| `0x7000412680` | rebuilds list at `+0xa0` via `f_70009b6920` and `f_70009b8ef4` | I |
| `0x7000412800` | compares list at `+0x730` against `INV_ANON`, calls `f_7000d254e0` | C |
| `0x70004128ac` | logs item boost via `f_70004128f0` then calls `f_7000412800` | C |
| `0x70004128f0` | loads `frontend//rtts//EquipmentDescriptions.xml`, logging itemID, percentBoost and attributesAff... | C |
| `0x700041375c` | zeroes the `0x28`-byte record at `x0`: `+0x0`, `+0x10` (16 bytes each) and the int at `+0x20` | I |
| `0x700041376c` | returns the byte at `+0x0` of `x0` | I |
| `0x7000413774` | index at most 4 then reads byte at +1 of record | I |
| `0x7000413794` | index at most 4 then reads byte at +6 of record | I |
| `0x70004137b4` | adds argument to byte at +6 of indexed record | I |
| `0x70004137d4` | index at most 4 then reads byte at `+0xb` of record | I |
| `0x70004137f4` | loads `Perks.xml` and clears the perk table with memset | C |
| `0x7000413844` | clears perk block at `+0xc1a` then frees object at `+0xc80` | I |
| `0x7000413870` | loads `frontend//rtts//Perks.xml`, allocating through the net-heap pool path | C |
| `0x7000413a6c` | fetches record, iterates entries via `f_7000457f54` | I |
| `0x7000413b9c` | lookup via `f_7000457f54`, returns `0xff` when absent | I |
| `0x7000413c00` | calls `f_70004170c0`(0) then `f_7000457f54` list lookup | I |
| `0x7000413c98` | tests `f_7000417144` then `f_700041717c`, returns `0xff` | I |
| `0x7000413d0c` | calls `f_70004170c0`(1), `f_7000413a6c`, then `f_7000417144` | I |
| `0x7000413d74` | reads fields via `f_7000416df0` and `f_7000416f00`, tails `f_70013f1050` | I |
| `0x7000413dc4` | reads fields via `f_7000416f70` and `f_7000416f00`, tails `f_70013f1050` | I |
| `0x7000413e14` | fetches record then a boolean from `f_7000458020` | I |
| `0x7000413e68` | fetches record then a boolean from `f_7000458064` | I |
| `0x7000413ec0` | walks unlock list calling `f_7000458020` per entry | I |
| `0x7000413fb0` | loops with constant `0x3bbc` calling `f_7000458020` | I |
| `0x7000414040` | compares byte from `f_7000416e30` with `f_700041d0cc` result | I |
| `0x70004140c0` | calls `f_70004170c0`(0) then `f_7000457f54` list lookup | I |
| `0x7000414158` | returns 1 when the low-byte argument is below 7 | I |
| `0x7000414170` | calls `f_70004170c0`(1) then `f_7000457f54` for the record | I |
| `0x700041422c` | counts matches via `f_7000416eb0`(0,0), returns count plus one | I |
| `0x7000414308` | fetches record then calls `f_7000457f84` with third argument | I |
| `0x7000414360` | iterates records calling `f_7000457f54` and `f_7000457f84` | I |
| `0x7000414480` | index at most `0x3a`, calls `f_700045808c` and `f_70004145d0` | C |
| `0x7000414580` | fetches record, long unlock walk, tail-calls `f_7000414db4` | I |
| `0x70004145d0` | builds and records an RTTS unlock event carrying `calendar_date` and `unlock_criteria_source_id` | C |
| `0x7000414db4` | index at most `0x3a` then reads byte from table at `+0xee8` | I |
| `0x7000414de0` | fetches record, scans with constant `0x63bbc` via `f_7000458064` | I |
| `0x7000414e50` | index at most `0x3a`, calls `f_70004174e0`, negates, tails `f_7000415600` | I |
| `0x7000414e80` | records a `PerkActivated` event with `perk_level` and `plate_appearance_id` | C |
| `0x7000415600` | large unlock driver over `0x3a` entries calling `f_7000414480` | I |
| `0x7000415dd8` | fetches record then `f_7000457fac`, returns bool | I |
| `0x7000415e40` | fetches record then returns float from `f_7000457ef0` | I |
| `0x7000415e94` | maps 8..10 to 0..2, else -1 | I |
| `0x7000415ea8` | maps 0..2 to 8..10, else -1 | I |
| `0x7000415ebc` | clears `0x84c` bytes at `+0xef8`, initialises `0x3a` entries | I |
| `0x70004160c0` | per-entry initialiser up to `0x3a` calling `f_700041375c` | I |
| `0x7000416a0c` | checks id `0x3b` then tail-calls `f_7000416b40` with offset | I |
| `0x7000416a40` | formats a "`%s: %d%%`" label into a buffer with strncpy after an index check against `0x3a` | C |
| `0x7000416b40` | formats a string into the caller buffer with vsnprintf | C |
| `0x7000416bd4` | formats a "`%s %d`" label into a buffer with strncpy, guarded by the same `0x3a` index test | C |
| `0x7000416d00` | memsets `0x2c0` and `0x240` buffers at `+0xea0` and `+0xea8` | I |
| `0x7000416dac` | index at most `0x3a` then reads byte field of row table | I |
| `0x7000416df0` | two-dimension bounds check then reads byte at +1 | I |
| `0x7000416e30` | two-dimension bounds check then reads byte at `+0xe` | I |
| `0x7000416e70` | two-dimension bounds check then reads byte at `+0xf` | I |
| `0x7000416eb0` | three-index bounds check then reads byte at `+0x16` | I |
| `0x7000416f00` | index at most `0x3a` then byte `+0x50` of `0x354`-stride row | I |
| `0x7000416f30` | two-index bounds check then reads byte +8, default `0xff` | I |
| `0x7000416f70` | two-index bounds check then reads byte at +9 | I |
| `0x7000416fb0` | reads byte `+0x3c` of 8-stride row, default `0xff` | I |
| `0x7000416ff0` | reads byte `+0x3d` of 8-stride row | I |
| `0x7000417030` | reads 32 bits at `+0x38` of row, column at most 2 | I |
| `0x700041706c` | index at most `0x3a` then address of field in `0x354`-stride row | I |
| `0x70004170c0` | index at most `0x3a` then difference of fields in `0x354` row | I |
| `0x7000417144` | index at most `0x3a` then tests a field of `0x354`-stride row | I |
| `0x700041717c` | index at most `0x3a` then returns the row field minus one | I |
| `0x7000417204` | address of `+0x51` field in `0x354`-stride row, else `0xf7d` | I |
| `0x7000417234` | column 0..3, `0x80`-stride address of `+0x71` field | I |
| `0x7000417278` | address of `+0x271` field in `0x354`-stride row | I |
| `0x70004172a8` | column 0..2, `0x40`-stride address of `+0x291` field | I |
| `0x70004172ec` | index at most 6 then computes address in `0x40`-stride table | I |
| `0x70004173c4` | address of row in `0x40`-stride table at `+0xea0` | I |
| `0x70004173ec` | returns record at `+0xea8` for index 0..9 else default `+0xc29` | I |
| `0x7000417414` | returns record at `+0xeb0` for index 0..0xe else default | I |
| `0x700041743c` | returns record at `+0xeb8` for index 0..6 else default | I |
| `0x7000417464` | indexes 128-byte records at `+0xed8`, checks index <= `0x46` | I |
| `0x700041748c` | bounds-checks index against `0x3a` then indexes table at `+0xee0` | I |
| `0x70004174e0` | bounds-checks index <= `0x3a`, loads `+0xee0`, returns index==0 test | I |
| `0x7000417520` | parses `frontend/rtts/Perks.xml` with atoi, atof and strncpy | C |
| `0x70004199e8` | initialises `0x96`-byte record with `0xffff` tags and zeros | I |
| `0x7000419a5c` | initialises `0xa0`-byte record with `0xffff` sentinels and zeros | I |
| `0x7000419acc` | returns uint16 at +6 for index below count at +4 | I |
| `0x7000419aec` | returns uint16 at `+0x12` for index below count at `+0x10` | I |
| `0x7000419b0c` | clears the 16-bit field at `+0x0` and stores `x8` in the int at `+0x4` | I |
| `0x7000419b1c` | sets the 16-bit field at `+0x0` to `0xffff` and the byte at `+0x2` to 0xc | I |
| `0x7000419b30` | loads goal arrays at `+0xd70`..`+0xd88` and calls `Goals.xml` loader | C |
| `0x700041a150` | clears flag at `+0xe48` and zeroes `0x30` bytes at `+0xf94` | I |
| `0x700041a178` | clears RTTS flags at `+0xe38` and `+0xe58`, calls `f_7001c1fb20` | I |
| `0x700041a290` | loads `frontend//rtts//Goals.xml` | C |
| `0x700041a614` | runs guarded callback `f_7000451eb0` through `f_700043b2d8` | I |
| `0x700041a700` | guarded update touching global field at `0x64114`, returns 0 | I |
| `0x700041a748` | guarded update touching global field at `0x64118`, returns 0 | I |
| `0x700041a790` | conditionally calls `f_7000451ed0` under `f_700043b2d8` guard | I |
| `0x700041a7dc` | runs `f_7000451ed0` path after guarded load from stack slot | I |
| `0x700041a86c` | guarded update touching global field at `0x6411a`, returns 0 | I |
| `0x700041a8b4` | clears byte at global`+0x36` when `f_700043b2d8` guard passes | I |
| `0x700041a910` | clears dword at global`+0x38` when guard passes | I |
| `0x700041a96c` | writes attribute `0xd06` on object`+0x760`, logs failures | C |
| `0x700041aa30` | attribute `0xd06` update on `+0x760` then goal callback `f_7000451ee4` | I |
| `0x700041ac20` | dispatches one goal by type, warning on inactive goal types and calling the evaluation_duration h... | C |
| `0x700041b36c` | validates index <= 5 then queries save state via `f_7000452588` | I |
| `0x700041b898` | looks a value up through `f_7000452588`, returns it or -1 | I |
| `0x700041bf18` | validates index <= 0xb, reads byte at `+0xaa9` into out param | I |
| `0x700041c07c` | checks state byte at `+0xe38` against `0x1d` before activity pass | I |
| `0x700041c3a8` | builds a goal evaluation record with `is_success`, `is_cancellation`, `evaluation_duration` and... | C |
| `0x700041cd50` | walks RTTS entries with `f_7000452428`, `f_7000451fa8`, `f_7000452588` | I |
| `0x700041ceac` | stores value masked to 16 bits in out param when below `0xfe` | I |
| `0x700041cefc` | fetches evaluation record then calls `f_700041d824` and duration helper | C |
| `0x700041cf98` | guarded update touching global field at `0x6411b`, returns 0 | I |
| `0x700041cfe0` | resolves attribute `0xd06` from object`+0x6c0` then callback chain | I |
| `0x700041d0cc` | guarded update touching global field at `0x646d4`, returns 0 | I |
| `0x700041d120` | runs `f_70004527f8` lookup then dispatches `f_700041ddd0` | I |
| `0x700041d240` | iterates slots with `f_70004527f8` and `f_7000452820`, then `f_700041ddd0` | I |
| `0x700041d504` | guarded call to duration helper and `f_7000451668` | C |
| `0x700041d55c` | guarded path reads list at `+0x114` and calls `f_7000451440` | I |
| `0x700041d6cc` | guarded call to `f_7000451ef8` after `f_700043b2d8` | I |
| `0x700041d718` | guarded update using global `0x6411b` then call `f_7000451ee4` | I |
| `0x700041d7ec` | returns byte from 8-byte table at `+0xf09`, index 1..3 | I |
| `0x700041d824` | multi-step progress updater across `f_7000452390` and `f_7000452214` | I |
| `0x700041dae0` | guarded getter calling `f_7000452390` | I |
| `0x700041db30` | guarded query of `f_7000452588` returning `0xffff` sentinel | I |
| `0x700041dba0` | range-checks index <= 5 then forwards to `f_700041dc80` | I |
| `0x700041dc80` | iterates entries via `f_7000452428` and `f_7000451fa8` lookups | I |
| `0x700041ddd0` | dispatches one activity record through `f_7000452344` and `f_7000452370` | I |
| `0x700041df5c` | main RTTS evaluation pass calling `f_700041dba0`, `f_700041d824`, `f_700041e590` | C |
| `0x700041e590` | records an `RTTSGoalActivation` event with `evaluation_duration` and `is_user_selected` | C |
| `0x700041eb7c` | adds a goal to the selectable slot list, warning when no slot is free; reads the array at `+0xe48` | C |
| `0x700041ed94` | guarded read of captured pointer then attribute call `f_700181a6bc` | I |
| `0x700041ee20` | guarded attribute read `f_700181a6bc` inside `f_700043b2d8` block | I |
| `0x700041efc4` | returns stored value minus global dword at `0x64114` | I |
| `0x700041f014` | returns byte from 3-entry table at `+0xf90` | I |
| `0x700041f034` | returns stored value minus global byte at `0x6411a` | I |
| `0x700041f084` | builds a UI panel through `f_700040f084`, `f_7000429710`, `f_700076b9a4` | I |
| `0x700041f218` | iterates save-state entries via `f_7000452428`, returns 0 | I |
| `0x700041f7f0` | sums two values obtained through `f_7000452390` lookup | I |
| `0x700041f984` | returns table byte selected by case 0..2 and index `x1` | I |
| `0x700041fa3c` | generic RTTS list query via `f_7000452588` and `f_70004526c0` | I |
| `0x7000420020` | index-5 based attribute update with `f_700181a6fc` and `f_70006591b8` | I |
| `0x70004203bc` | returns uint16 from 20-entry table at `+0xf94` | I |
| `0x70004203f0` | returns byte +2 of 30-entry 4-byte records at `+0xfbe` | I |
| `0x7000420428` | returns byte +4 of `0xa4`-stride records at `+0xde8` | I |
| `0x70004205ac` | returns uint16 from table at `+0xe58`, index <= `0x1d` | I |
| `0x70004205e4` | returns byte +2 of records at `+0xe10`, index <= `0x1d` | I |
| `0x7000420770` | converts int16 field +8 of records at `+0xe10` to float | I |
| `0x70004209e0` | returns pointer `+0x16` inside record at `+0xe10` | I |
| `0x7000420b70` | returns 1.0f after attribute `0xd06` lookup on `+0x6c0` | I |
| `0x7000420c0c` | builds list panel and calls `f_7000420ed0` per item | I |
| `0x7000420ed0` | iterates items comparing indices, calls `f_7000429710` and attribute setters | I |
| `0x70004210f8` | validates index <= 0xb, reads byte at `+0xafb` into out param | I |
| `0x700042125c` | stores value masked to 16 bits in out param when below `0xfe` | I |
| `0x70004212ac` | maps indices 6..11 onto a save-state query via `f_7000452588` | I |
| `0x70004217dc` | clears byte at global`+0x44` when guard passes | I |
| `0x7000421870` | parses `Goals.xml` goal records with atoi and atof | C |
| `0x7000422ca0` | parses goals with snprintf, atoi, atof then tail-calls `f_7000419b1c` | C |
| `0x7000423680` | parses `Goals.xml` goal records with atoi and warns on invalid goal id, type, position, stat or dur... | C |
| `0x7000424788` | builds the `RTTSEndOfYearSummary` with hof scores, `years_of_service` and `in_game_year` | C |
| `0x7000424c30` | vtable slot 50: initialises `0xa4`-byte records from this`+0xde0` in a loop, tail `f_7000419b1c` at `+0x74` | I |
| `0x7000424e9c` | guarded call to end-of-year summary handler `f_7000454b4c` | I |
| `0x7000424ee8` | guarded read of byte at `+0x64ed`, defaulting to `0xff` | I |
| `0x7000424f2c` | selects pointer between record `+0x64ee` and default `+0xc29` | I |
| `0x7000424f6c` | selects pointer between record `+0x64fe` and default `+0xc29` | I |
| `0x7000424fac` | guarded read of byte at `+0x66`, returns boolean | I |
| `0x7000424ff4` | calls `f_700043b2d8` with out slot and uses result | I |
| `0x700042502c` | guarded call to `f_7000454af0` | I |
| `0x7000425068` | guarded call to `f_7000454b0c` | I |
| `0x70004250a4` | calls `f_700043b2d8` with out slot and uses result | I |
| `0x70004250dc` | range-checks index <= 2 then queries `f_7000454b28` | I |
| `0x7000425160` | calls `f_700185c230` then `f_7000454b28` for a 3-way value | I |
| `0x7000425230` | updates entries via `f_7000454b28` and `f_700185c420` in guarded block | I |
| `0x70004253f4` | initialises `0x8c`-byte record with `0xff` byte and zeros | I |
| `0x700042544c` | memsets buffer from field `+0xf70` then logs criteria via `f_70004254b0` | C |
| `0x70004254b0` | loads `frontend//rtts//GameQuests.xml` with its criteria type, comparison, stat and value columns | C |
| `0x7000426ce0` | fills out param from fields `+0x930` and `+0xf78`, returns 1 | I |
| `0x7000426d40` | clamps index to count at `+0x930` then scans list at `+0x48` | I |
| `0x7000426da8` | attribute `0xd06` update on object`+0x760` then `f_700185c230` | I |
| `0x7000426eac` | returns byte at `+0x504` of the attribute `0xd06` record | I |
| `0x7000426f20` | collects attribute `0xd06` and reward values, calls `f_7000443de8` | I |
| `0x700042724c` | initialises `0x5ff`-tagged record and memsets list at `+0x5ac` | I |
| `0x70004272f4` | selects string `+0x507` or `+0x527` and tail-calls `f_7000416b40` | I |
| `0x7000427334` | tail-calls `f_7000416b40` with the label pointer `x0+0x507` | I |
| `0x7000427344` | tail-calls `f_7000416b40` with the label pointer `x0+0x527` | I |
| `0x7000427360` | builds reward list calling `f_7000427530` and `f_70004276e0` per entry | I |
| `0x7000427530` | sums reward values from `f_700042c610` into a float accumulator | I |
| `0x70004276e0` | sums values from `f_700042a840` into a float accumulator | I |
| `0x700042788c` | queries list via `f_7000458600` then maps entries with `f_7000427994` | I |
| `0x7000427994` | classifies `f_7000428834` result into kind 4 or bitmask | I |
| `0x7000427c10` | tests each entry with `f_700042788c` and `f_7000427994`, ORs results | I |
| `0x7000427f28` | reads uint16 key from `f_7000458600` result | I |
| `0x7000428000` | iterates `f_7000458644` results accumulating on uint16 key | I |
| `0x7000428250` | clamps index against count at `+0x930`, scans list at `+0x48` | I |
| `0x7000428390` | fills out param with value found through `f_7000458600` | I |
| `0x7000428430` | clamps index to count at `+0x930` then walks list at `+0x48` | I |
| `0x70004285a0` | clamps index to count at `+0x930`, returns whether match found | I |
| `0x7000428720` | calls `f_70004285a0` then writes uint16 to entry`+0x2` | I |
| `0x7000428834` | searches list through `f_7000458600` and returns found index | I |
| `0x7000428970` | iterates `f_7000458644` results calling `f_7001859b00` | I |
| `0x7000428d20` | iterates `f_7000458644` results calling `f_7001859b40`, 64-bit compare | I |
| `0x70004290d0` | vtable slot 51: calls `f_700042724c` on `0x5b0`-strided records from this`+0xf70` over `0xb6000` bytes | I |
| `0x7000429110` | calls `f_7000458ad8` when predicate `f_7000458c28` holds | I |
| `0x7000429140` | collects attribute records then calls `f_7000458c78` and `f_7000458d40` | I |
| `0x700042937c` | renders two record blocks via `f_700042af70` then `f_700042cd40` | I |
| `0x7000429710` | queries `f_7000458c50` then calls `f_7000458d20` | I |
| `0x70004297dc` | large per-type dispatcher over `f_7000458c50` and `f_7000458d40` | I |
| `0x700042a188` | switches over field kinds 0..9 calling `f_7000458d20` and `f_7000458d40` | I |
| `0x700042a700` | maps a byte kind through `f_7000458d00` | I |
| `0x700042a7b4` | range-checks index <= 9 then calls `f_7000458d40` | I |
| `0x700042a808` | maps codes `0x83`, `0x7d`, `0x87` to 0, 1, 2 | I |
| `0x700042a840` | builds one record view, calls `f_700042c1d0` and `f_700042c4d0` | I |
| `0x700042a9a8` | walks kind-9 records with `f_7000458c50` and `f_7000458d40` | I |
| `0x700042af70` | huge record renderer ending in tail call `f_700076dcb4` | I |
| `0x700042c1d0` | dispatch helper: calls `f_700185a060` then `f_700042a840` and the f_700076d8xx loaders, tail `f_700076`... | I |
| `0x700042c4d0` | secondary renderer for one record via `f_700042c1d0` and `f_700183dd60` | I |
| `0x700042c610` | collects fields then calls `f_700042d86c` and `f_700042cd40` | I |
| `0x700042c778` | walks kind-9 records via `f_700183eafc` with `f_7000458c50` and `f_7000458d40` | I |
| `0x700042cd40` | big record renderer ending in tail call `f_700076df98` | I |
| `0x700042d86c` | dispatch helper: branches on `f_700185a070`, calls the f_700076d8xx/`f_700076dfe4` loaders, tail f_70... | I |
| `0x700042da10` | builds record view via `f_700042d86c` and `f_7001838f3c` | I |
| `0x700042db60` | rebuilds `0xf3c`-byte team table at `+0xf98` and logs maxima | C |
| `0x700042dd60` | reads attribute `0xd06` and dword `+0x38` on object`+0x760` | I |
| `0x700042df70` | clears field at `+0xb6` of `+0xfc8` table, calls `f_700042ff60` | I |
| `0x700042e050` | loads `frontend//rtts//Relationship.xml` and the AA/AAA/MLB relationship coefficients | C |
| `0x700042ea40` | loads `frontend//rtts//PassiveRelationships.xml` with its gain and influence rows | C |
| `0x700042fb14` | checks id `0xd06` then returns whether value below `0x14d` | I |
| `0x700042fba0` | guards id `0xd06` then queries `f_7000459874`, returns 0 | I |
| `0x700042fbf4` | guards id `0xd06` then queries `f_7000459874` | I |
| `0x700042fc48` | returns uint16 from `0x5e`-entry table at `+0x4e` | I |
| `0x700042fc68` | id `0xd06` guard then read through `f_7000459830` with out param | I |
| `0x700042fcf4` | returns byte from 3-entry table at `+0xbd8` | I |
| `0x700042fd20` | renders one of `0x5e` entries via `f_700181ab84` and `f_700184e4bc` | I |
| `0x700042fe50` | maps three-state value through `f_700181c83c` and `f_700184aca0` | I |
| `0x700042ff60` | rebuilds one `0x5e`-entry record with memset and attribute reads | I |
| `0x70004301c0` | returns byte from 65-byte records at `+0xf98`, index <= `0x3b` | I |
| `0x70004301e8` | large entry renderer for kinds up to 0xf | I |
| `0x7000430a00` | sums float array entries loaded from +index*4 | I |
| `0x7000430c14` | reads attribute `0xd06` on `+0x760` and returns a float | I |
| `0x7000430d90` | reads two attributes on object`+0x760` via `f_700181a6fc` | I |
| `0x7000430eec` | tests five dwords at `+0xb24`, returns 0 or 1 | I |
| `0x7000430f20` | copies `0x18` bytes into `+0xb24`, shifted by four | I |
| `0x7000430f44` | sums three 17-bit fields at `+0xb42` after XOR 1 | I |
| `0x7000430f8c` | returns low byte of uint16 table at `+0x10`, index <= 3 | I |
| `0x7000430fb8` | returns byte from table at `+0x18`, index <= 3 | I |
| `0x7000430fe0` | returns float from array at `+0x10`, index <= 3 | I |
| `0x7000431050` | composes `f_70004210f8`, `f_700041fa3c` and `f_7000420c0c` over `+0x20` | I |
| `0x7000431120` | finds entry by uint16 key and increments counter at `+0xd43` | I |
| `0x7000431260` | matches uint16 key then writes `0xffff` into it | I |
| `0x7000431340` | returns uint16 from table at `+0x50`, index <= 2 | I |
| `0x7000431368` | stores uint16 into table at `+0x50`, index <= 2 | I |
| `0x7000431388` | returns uint16 from table at `+0x58`, index <= 1 | I |
| `0x70004313b0` | swaps the two uint16 values at `+0xd2a` | I |
| `0x70004313c8` | clears `+0xd52` then strncpy copies `0x3f` bytes | I |
| `0x70004313fc` | clears `+0xd92` then strncpy copies `0x7f` bytes | I |
| `0x7000431440` | sets flag `+0x70` to 1, clears `+0x78`, resets `+0x80` record | I |
| `0x70004314a8` | resolves attribute `0xd06` on `+0x6c0` and applies setters | I |
| `0x7000431610` | if flag `+0x76d` set, renders groups via `f_700042a840` and `f_700042c610` | I |
| `0x7000431d1c` | writes attribute when valid else tail-calls error logger `f_700183c0c8` | C |
| `0x7000431dec` | sets flag at `+0x88` then runs `f_7000432010` panel rebuild | I |
| `0x7000432010` | rebuilds list: memset then `f_70004210f8`, `f_700041fa3c`, `f_7000420c0c` | I |
| `0x7000432410` | guarded rebuild on flag `+0x88` with memset and `f_70004314a8` | I |
| `0x7000432860` | full panel rebuild for flag `+0x88` with `f_70004314a8` | I |
| `0x7000432d3c` | queries component `0x13` through `f_7001824b74` and state helpers | I |
| `0x7000432e64` | returns boolean from `f_700181a7e8` when flag `+0x76c` <= 2 | I |
| `0x7000432ebc` | attribute `0xd06` read on `+0x760` then rebuild `f_70006b9bc0` | I |
| `0x7000432f40` | resolves attribute `0xd06` then calls `f_700072e860` with `+0x1c` | I |
| `0x700043300c` | stores byte at `+0xe19` when index <= 2 | I |
| `0x7000433028` | follows attribute `0xd06` pointer and stores one byte | I |
| `0x700043306c` | walks the object pointer chain and applies `f_70018450e8` | I |
| `0x7000433234` | when flag `+0xe1a` set, runs player removal path and clears it | C |
| `0x70004332b8` | when flag `+0xe1b` set, runs `f_7000436d28` removal and clears it | C |
| `0x700043331c` | returns 1 after attribute `0xd06` lookup through `f_700181a81c` | I |
| `0x70004333b0` | iterates `f_700044b304` results applying `f_700044b1e0` | I |
| `0x7000433510` | switches on team byte at `+0x770` and builds the team list | I |
| `0x7000433a60` | checks flag at `+0x1f8` then calls `f_70017ccc58` and `f_70017ccc88` | I |
| `0x7000433ff0` | returns byte at `+0x200`, falling back to byte at `+0xc90` | I |
| `0x7000434014` | sets flag at `+0x208` then runs `f_7000434098` player swap | I |
| `0x7000434098` | player swap: attribute `0xd06`, `f_7000725020`, error log `f_700073c220` | C |
| `0x70004344c8` | guarded call `f_7000455638` then `f_700040f9c0` | I |
| `0x7000434518` | when `f_7000455638` succeeds, zeroes the returned record | I |
| `0x7000434548` | loads player record and applies `f_7000455880` and `f_70004557d0` | I |
| `0x70004346c4` | sets a player field via `f_7000455880` with 1 and 7 | I |
| `0x700043472c` | player reset: `f_7000455860`, `f_7000455880` then `f_70004348a8` and `f_7000434950` | I |
| `0x70004348a8` | sets byte at `+0x214` to `0xff` then calls `f_7000434b54` | I |
| `0x7000434950` | updates player via `f_70006b3c50` and `f_700078d4d0` | I |
| `0x7000434b0c` | clears `+0x230` and copies byte `+0x22e` to `+0x233` | I |
| `0x7000434b54` | attribute `0xd06` fetch then `f_7000753628` dispatch | I |
| `0x7000434d78` | walks player pointer, calls `f_700043306c` and `f_7000663cb4` | I |
| `0x7000435034` | attribute `0xd06` lookup then `f_700043f3e0` on the record | I |
| `0x70004350a0` | largest RTTS panel builder, ends tail-calling `f_700183bb94` | I |
| `0x70004365f8` | if the pointer at `+0x0` is non-null, calls `f_7001843da0` on it and tail-calls `f_700183bb94` with `x1` | I |
| `0x700043663c` | builds stats view, stores dword at `+0x24`, calls `f_70018263f8` | I |
| `0x7000436cf8` | when `f_7000455638` succeeds, memsets the returned record | I |
| `0x7000436d28` | removes player from team, logging via `f_70007a77a0` on failure | C |
| `0x7000436f04` | zeros local, resolves record via `f_7000455638`, applies id `0xd06` | I |
| `0x7000436f4c` | returns record field, `0xffff` when `f_7000455638` lookup fails | I |
| `0x7000436f98` | returns record field, `0xffff` fallback after `f_7000455638` lookup | I |
| `0x7000436fe4` | reads record field through `f_7000455638`, defaults `0xffff` | I |
| `0x7000437030` | reads record field through `f_7000455638`, defaults `0xffff` | I |
| `0x700043707c` | reads record field through `f_7000455638`, defaults `0xffff` | I |
| `0x70004370c8` | reads record field, `0xffff` fallback, 18 hidden ops | I |
| `0x7000437138` | returns two words of record fetched by `f_7000455638` | I |
| `0x7000437178` | returns two words of record fetched by `f_7000455638` | I |
| `0x70004371b8` | returns pair derived from `f_7000455638` record, two ops | I |
| `0x70004371ec` | returns pair derived from `f_7000455638` record, two ops | I |
| `0x7000437220` | writes `0xffff` into record dword at `+0x228` | I |
| `0x7000437254` | reads byte `+0x22a`, dispatches `f_7000434014` with 5 and byte | I |
| `0x70004374d4` | returns record byte at `+0x217`, zero when absent | I |
| `0x7000437514` | converts record byte `+0x20e` to float, tails `f_7000574c40` | I |
| `0x7000437560` | logs "`Initializing RttsPlayerData..`" and prints the `RttsPlayerData` size | C |
| `0x70004375a0` | calls `f_7000943fa0` then tail-calls `f_700043b438` | I |
| `0x70004375c0` | resolves object at `+0x6c0` by id `0xd06`, tails `f_7000a86230` | I |
| `0x7000437610` | looks up the "`RTTS`" object through the registry accessors and tail-calls `f_7000a86230` | C |
| `0x7000437690` | large builder: resolves id `0xd06` then calls `f_700073d4d0` | I |
| `0x7000437c18` | frees pointer at +0 and tails `f_700183bb94` with zero | I |
| `0x7000437c50` | big init storing self pointer with tag bits at `+0x74` | I |
| `0x70004381b0` | resets three sub-objects, publishes id `0xd06`, returns 1 | I |
| `0x7000438240` | schedules amateur celebration, stores dword at `+0x70` | I |
| `0x7000438370` | checks `f_700040f21c`, resolves `+0x6c0` record with id `0xd06` | I |
| `0x7000438470` | memsets buffer then computes comparison bytes via `f_700183e8e0` | I |
| `0x70004386b0` | memsets buffer then computes comparison bytes via `f_700183eafc` | I |
| `0x70004388f0` | tests `f_7000438470` output byte against zero | I |
| `0x7000438930` | tests `f_70004386b0` output byte against zero | I |
| `0x7000438970` | builds -1.0 default object via `f_700043d320`, stores at `+0x70` | I |
| `0x7000438a50` | iterates collection with `f_700044b304` and `f_700044b1e0` | I |
| `0x7000438b90` | iterates collection, formats each value with percent 1.2f | I |
| `0x7000438d10` | iterates collection converting elements through `f_700183eafc` | I |
| `0x7000438e60` | iterates collection, formats floats with percent 1.2f into buffer | I |
| `0x7000439010` | runs `f_7000449ac8` and `f_700076c1e0`, tails `f_700043e8d4` | I |
| `0x7000439040` | sets up widgets then tails `f_7001824c18` with `0x1c` | I |
| `0x7000439130` | returns early when byte `+0x990` is zero, else large update | I |
| `0x7000439390` | reads dword at record`+0x61a8`, returns zero when absent | I |
| `0x70004393e0` | subtracts `f_700040fa48` result from record word `+0x32` | I |
| `0x7000439430` | iterates entries, calls `f_700070ee58` and `f_70004397b8` | I |
| `0x7000439610` | begins collection scan via `f_700044d4c8`, returns zero | I |
| `0x7000439678` | begins collection scan via `f_700044d4c8`, returns zero | I |
| `0x70004396e4` | begins collection scan via `f_700044d4c8`, returns zero | I |
| `0x7000439750` | scans collection via `f_700044d4c8` and `f_700044d524` | I |
| `0x70004397b8` | large schedule scan ending in `f_700044a888` reset | I |
| `0x7000439ba0` | returns whether record byte `+0x30` is nonzero | I |
| `0x7000439be8` | resets record via `f_700043b2d8`, runs `f_700044b0a4` then `f_700044d550` | I |
| `0x7000439cbc` | large RTTS builder, calls `f_70007695f8` and `f_700073f854` | I |
| `0x700043a2b4` | packs two flag fields into halfword at `+0x8` | I |
| `0x700043a5e8` | returns record byte `+0x30`, zero when absent | I |
| `0x700043a628` | scans collection via `f_700044d4c8`, returns constant zero | I |
| `0x700043a690` | counts entries until `f_700044d524` reports end | I |
| `0x700043a734` | scans collection via `f_700044d4c8`, returns zero | I |
| `0x700043a7a4` | scans collection via `f_700044d4c8`, returns zero | I |
| `0x700043a80c` | guards element count <= 2 then updates goal record | I |
| `0x700043a978` | scans collection then applies `f_700044d4f8` to result | I |
| `0x700043a9cc` | scans collection then applies `f_700044d4f8` to result | I |
| `0x700043aa30` | returns early when flag `+0xe4c` clear, else large update | I |
| `0x700043ac40` | clears five fields from `+0xf58` to `+0xf68`, tails `f_700043ac90` | I |
| `0x700043ac80` | thunk: tail-calls `f_700043ac90` with the arguments unchanged | I |
| `0x700043ac90` | vtable slot 52: tails `f_7000df0950` on this`+0xe58` | I |
| `0x700043aca8` | tail-calls `f_7000df0e34` with `x1` and `x2` set to zero | I |
| `0x700043acc0` | rebuilds manager through `f_700044d458`, tails `f_700043b1a8` | I |
| `0x700043af9c` | clears packed fields at +0 to `+0x5c` via `f_700044d564` | I |
| `0x700043b070` | installs self-relative pointers at `+0x6510` and `+0x6205c` | I |
| `0x700043b1a8` | resets sub-objects at `+0x34` and `+0x40`, tails `f_70004571c0` | I |
| `0x700043b2d8` | loads singleton at this`+0xe50` into out param, returns nonnull | I |
| `0x700043b308` | loads singleton at this`+0xe50` into out param, returns nonnull | I |
| `0x700043b338` | clears run of singleton pointers starting at `+0x2b8` | I |
| `0x700043b3d8` | copies 12-byte value from `x1` into this`+0x34` | I |
| `0x700043b3ec` | duplicates 12-byte value from `+0x34` to `+0x40` | I |
| `0x700043b400` | lazily constructs the `+0xe50` singleton via `f_700043acc0` | I |
| `0x700043b438` | destroys the `+0xe50` singleton then zeroes the pointer | I |
| `0x700043b470` | calls `f_7000454ab0` on `+0x50` then long `f_7000574c40` path | I |
| `0x700043b4a0` | writes the contract tables (`D_CNTRCT_OFFRS`, `D_CR_CNTRCT`*, `D_PLR_CNTRCT_BAS`, `D_CR_HISTORY`)... | C |
| `0x700043c3c0` | loads `frontend//rtts//MilestoneRewards.xml` and stores the atoi'd count at `+0x4` of the `+0x808` re... | C |
| `0x700043cd30` | records an `RTTSMilestoneCompletion` event with `milestone_id` and `calendar_date` | C |
| `0x700043cfb0` | parses a milestone reward row (requiredCount, tokenReward, hofReward) with atoi | C |
| `0x700043d240` | zeros reward counters then loads `MilestoneRewards`.xml via `f_700043c3c0` | C |
| `0x700043d2b0` | clears byte in array at this`+0xe5b` indexed by `x0` | I |
| `0x700043d2cc` | tests byte array at `+0x818` for index `x0` | I |
| `0x700043d2fc` | returns pointer this`+0xe60` through out param | I |
| `0x700043d320` | RTTS entry resolving `+0x6c0` record and manager update | I |
| `0x700043d4ec` | large RTTS player update calling `f_700183aad4` and `f_70004573d8` | I |
| `0x700043daa0` | resolves record via `f_700043b2d8` then calls `f_70004573d8` | I |
| `0x700043db00` | applies record from `f_700043b308` to manager via `f_7000453408` | I |
| `0x700043dbb0` | applies record via `f_7000453408` and `f_7000452c5c` | I |
| `0x700043dca0` | resolves two ids then reapplies record and `f_7000452c5c` | I |
| `0x700043dde0` | reapplies record with `f_7000453408` and `f_700185c230` | I |
| `0x700043dec0` | reapplies record with `f_7000453408` and `f_700185c230` | I |
| `0x700043dfa0` | resolves ids then reapplies via `f_7000452c5c` | I |
| `0x700043e0d0` | resolves ids and reapplies including `f_700185c230` | I |
| `0x700043e210` | resolves two ids then applies `f_7000453408` | I |
| `0x700043e310` | updates profile through `f_700066cdf0` and `f_700066c9b4` | I |
| `0x700043e518` | triggers client mission for non-negative id, calls `f_7000a317ec` | C |
| `0x700043e614` | forwards dword at `+0x808` to `f_700043e518` with 0 | I |
| `0x700043e628` | forwards dword at `+0x80c` to `f_700043e518` with 1 | I |
| `0x700043e63c` | applies record byte through `f_7000459f0c` | I |
| `0x700043e68c` | applies record via `f_7000459ec4` with extra argument | I |
| `0x700043e6e8` | applies record via `f_7000459f0c` and `f_7000459ec4` | I |
| `0x700043e75c` | sets `0x1a0cc` bitfield through `f_700043b308` out pointer | I |
| `0x700043e7a4` | looks up record via `f_700043b2d8` and returns marker | I |
| `0x700043e7e0` | writes `0x1a0d0` bitfield via `f_700043b308` out pointer | I |
| `0x700043e828` | applies record pair via `f_7000459fc4` | I |
| `0x700043e884` | applies record via `f_7000459fe4` | I |
| `0x700043e8d4` | large update applying `f_700045a0cc` and `f_700045a0f4`, clears `+0x4` | I |
| `0x700043eb34` | resolves record via `f_700043b2d8`, returns six-op result | I |
| `0x700043eb7c` | applies record then calls `f_700045a0cc` with `x1` | I |
| `0x700043ebec` | applies record then calls `f_700045a0f4` with `x1` | I |
| `0x700043ec60` | large attribute apply with no-attribute error log | C |
| `0x700043f180` | clears 11 bytes at this`+0xe75` field block | I |
| `0x700043f22c` | maps the value from `f_7000def834` through the byte table at `+0xe75` when it is at most 0xa, else 0 | I |
| `0x700043f260` | resolves record via `f_700043b2d8`, conditional clear inside | I |
| `0x700043f2c0` | applies record then calls `f_700045a034` | I |
| `0x700043f324` | applies record then calls `f_700045a004` | I |
| `0x700043f388` | resolves record then calls `f_700045a064` with three args | I |
| `0x700043f3e0` | resolves record then calls `f_7000459f5c` | I |
| `0x700043f430` | guards index <= `0x3f` then applies `f_7000459f80` | I |
| `0x700043f498` | guards index <= `0x3f` then applies `f_7000459fa8` | I |
| `0x700043f4e4` | long attribute write spanning `f_7000459f0c`, `f_7000459fc4`, `f_7000400110` | I |
| `0x700043f9b0` | writes `0x1a0d2` bitfield via `f_700043b2d8` out pointer | I |
| `0x700043fa00` | maps argument in `0x20`..`0x37` then matches `f_700045a064` | I |
| `0x700043fad0` | handles attribute around `0x12`, frees object then reapplies | I |
| `0x700043fc70` | loops ids from `0x1a076` applying `f_700045a098` | I |
| `0x700043fd90` | resolves record via `f_700043b2d8`, returns five-op result | I |
| `0x700043fdd0` | zero-fills `0x43`-byte struct, sets byte +2 to `0xff` | I |
| `0x700043fe00` | clears stat block, loads attributes, logs amounts via `f_7000441c60` | C |

</details>
<details>
<summary><code>0x7000440000</code> to <code>0x700047ffff</code> · 594 functions</summary>

| Address | Role | Tag |
|---|---|---|
| `0x7000440124` | zeroes three 16-bit counters at `+0x938`, `+0x940`, `+0x948` | I |
| `0x700044014c` | returns the 16-bit field at `+0x12c0` of the object `f_700045c754` locates, or 0 when it fails | I |
| `0x700044018c` | returns 16-bit field at stat block `+0x12c2` | I |
| `0x70004401d0` | large stat rebuild, resolves `+0x6c0` and writes attributes | I |
| `0x7000440798` | builds small value struct and applies via `f_700044484c` | I |
| `0x700044083c` | applies zeroed 8-byte key through `f_700044484c` | I |
| `0x7000440868` | applies 12-byte key via `f_7000446bec`, `f_7000446a70`, `f_700044484c` | I |
| `0x7000440904` | looks up stat entry and applies via `f_7000e23ca0` | I |
| `0x70004409a0` | only when byte at `+0x48` nonzero, applies `f_7000e23ca0` | I |
| `0x7000440a10` | guards index <= `0x3a` then applies `f_700045c87c` | I |
| `0x7000440a70` | resolves stat record via `f_700045c724` and returns value | I |
| `0x7000440aa4` | resolves stat record via `f_700045c724`, no callee use | I |
| `0x7000440adc` | resolves `+0x760` object by id, releases via `f_700183bb94` | I |
| `0x7000440b40` | increments 16-bit counter at stat block `+0x12c0` | I |
| `0x7000440b88` | returns 16-bit element `x0` of `0x44`-stride array at `+0x928` | I |
| `0x7000440bb0` | returns byte +2 of `0x44`-stride entry at `+0x928` | I |
| `0x7000440bd8` | returns entry+3 at `+0x928`, null past index `0x10b` | I |
| `0x7000440bf8` | stat update via `f_700045c858` then `f_7000420b70` | I |
| `0x7000440cc0` | large stat recompute resolving `+0x6c0` and calling `f_700041d0cc` | I |
| `0x70004410c0` | records a training event with `training_id`, `milestone_id`, `mini_game_id` and `dynamic_source_id` | C |
| `0x7000441c60` | loads `frontend//rtts//ShowPoints.xml` with amount, attribute and desc per row | C |
| `0x7000442360` | loads `frontend//rtts//DefaultAttributes.xml` including pitch attributes and their starting values | C |
| `0x7000442f50` | loads `frontend//rtts//AttributeCosts.xml` with per-attribute and per-pitch training costs | C |
| `0x7000443ba4` | returns 0 when `x0` is 2 or more and 1 when it is below 2 (a one-bit test) | I |
| `0x7000443bb0` | guards index <= `0x3a` then applies `f_700045c858` | I |
| `0x7000443c04` | returns byte at stat block `+0x12c8` | I |
| `0x7000443c48` | returns byte at stat block `+0x12c9` | I |
| `0x7000443c8c` | returns byte at stat block `+0x12ca` | I |
| `0x7000443cd0` | returns byte at stat block `+0x12cb` | I |
| `0x7000443d14` | returns byte at stat block `+0x12cc` | I |
| `0x7000443d58` | returns byte at stat block `+0x12cd` | I |
| `0x7000443d9c` | returns record word, `0xffff` fallback via `f_700045c754` | I |
| `0x7000443de8` | applies dynamic_source_id stat via `f_7000e23ca0` | C |
| `0x7000443f18` | reads stat record then applies through `f_7000e23ca0` | I |
| `0x7000443fec` | awards token progress points through `f_7000444050` hook | C |
| `0x7000444050` | records an RTTSTokenProgressPointEarned event with `situation_id` and `progress_points_earned` | C |
| `0x7000444808` | when byte `+0xf84` set, resolves stat record | I |
| `0x700044484c` | applies stat change when both object and key nonnull | I |
| `0x70004449b0` | applies stat change via `f_700045c858` and `f_700045c87c` | I |
| `0x7000444a14` | long stat path reading the `+0x12c8` counter area | I |
| `0x7000444a50` | logs the computed strike and first-strike percentages as debug lines | C |
| `0x7000444e70` | large batting update via `f_700045dd24` and `f_700044794c` | I |
| `0x7000445424` | builds stat buffer with `0xff` default, applies `f_700043f324` | I |
| `0x70004455fc` | pitch repertoire update calling `f_700043fad0` and `f_70017d2cc8` | I |
| `0x70004458cc` | pitch repertoire rebuild using `f_7000445424` and `f_70017d2cc8` | I |
| `0x70004459d8` | maps region ids near `0x20` to `0x2c` to 1, 0 or `0xff` | I |
| `0x7000445a10` | large table build reading 16-bit indexed entries | I |
| `0x7000445cc0` | guards id <= `0x37` then tails `f_7000445a10` | I |
| `0x7000445d50` | pitch update via `f_70017d2cc8` and `f_70017d2d50` | I |
| `0x7000445e20` | fills a training-session record (`training_id`, `attr_vals`, `years_played`) when... | C |
| `0x70004468c0` | vtable slot 53: loops `0x44`-byte records from this`+0x928` for `0x46ec` bytes calling `f_700043fdd0` | I |
| `0x7000446900` | scans map via `f_700045a884` and `f_700045a940`, applies `f_70018128c0` | I |
| `0x70004469bc` | scans map via `f_700045a854` and `f_700045a914`, applies `f_70018128c0` | I |
| `0x7000446a70` | reads map entry then calls `f_7001862594` | I |
| `0x7000446bec` | reads map entry then calls `f_7001862710` | I |
| `0x7000446d68` | reads map entry then calls `f_7001862594` | I |
| `0x7000446de0` | builds `0x180`-byte stack buffer for object at `+0x998` | I |
| `0x7000446f00` | resolves map entry then chains `f_700045a940` and `f_70004469bc` | I |
| `0x7000446fc0` | builds buffer, stores out dword, applies `f_70004469bc` | I |
| `0x70004470bc` | builds buffer then applies through `f_70004469bc` | I |
| `0x700044717c` | builds buffer, reads flag via `f_700184b3a0` | I |
| `0x7000447240` | builds buffer then branches to `f_7000447390` or `f_700044753c` | I |
| `0x7000447390` | fills table entries from `f_700183f6e4` and `f_700183eafc` values | I |
| `0x700044753c` | accumulates floats and applies via `f_70004469bc` | I |
| `0x7000447838` | iterates two maps via `f_700045a854` and `f_700045a8b4`, calls `f_7001861e10` | I |
| `0x70004478f4` | resolves map entry and calls `f_700045acdc` | I |
| `0x7000447924` | returns low bit of `f_700045dd24` result | I |
| `0x700044794c` | runs `f_700045dd24` into out pointer, false when null | I |
| `0x70004479b4` | large stat summary computing rates via `f_700045cb58` and `f_7000448308` | I |
| `0x7000448308` | increments dword at `+0x44` of pooled node | I |
| `0x7000448520` | iterates stat tables via `f_700045dcf4` and `f_700045dd98` | I |
| `0x7000448b00` | computes absolute 16-bit value, writes dword and halfword fields | I |
| `0x7000448cf8` | stores `x1` in the int at `+0x0` and the low half of `x2` in the 16-bit field at `+0x4` | I |
| `0x7000448d04` | zeroes 24 bytes at `+0x9a4` and byte at `+0xf85` | I |
| `0x7000448d24` | resolves stat record then calls `f_700045df88` | I |
| `0x7000448d5c` | resolves stat record then calls `f_700045dd54` | I |
| `0x7000448d8c` | resolves stat record then calls `f_700045dd8c` | I |
| `0x7000448dc0` | one-time builds a large heap table with operator new[] and memset | C |
| `0x70004499c0` | resolves map entry, writes zero dword through out pointer | I |
| `0x7000449ac8` | seeds pitch mix counts 5 and 3 into controller fields | I |
| `0x7000449b20` | resolves pitch map then applies `f_700045ec24` and `f_700045ec88` | I |
| `0x7000449b98` | large pitch selection state update via `f_700045ec04` | I |
| `0x7000449df0` | returns 16-bit element `x0` at `+0x14` when count <= 2 | I |
| `0x7000449e84` | resolves pitch map via `f_700045ebb4` then `f_700045ebe4` | I |
| `0x7000449ed8` | returns mode dword at pitch record `+0xc`, default 8 | I |
| `0x7000449f60` | returns byte +4 of pitch record, default `0xff` | I |
| `0x7000449fe8` | returns float at `+0x10` of pitch record, default 1.0 | I |
| `0x700044a06c` | returns dword +8 of pitch record, default 3 | I |
| `0x700044a0f4` | tests mode at `+0x9c8` against 2, then reads flag `+0xf88` | I |
| `0x700044a16c` | tests AI mode at `+0x9c8` equals 0 or 3 | I |
| `0x700044a188` | guards index <= 8 then merges two 16-bit halves | I |
| `0x700044a280` | splits packed dword at `+0x1a` after checking mode `+0xd90` | I |
| `0x700044a384` | returns dword at pitch record +0, zero when mode wrong | I |
| `0x700044a40c` | dispatches on argument `0x11` with 307-op body, calls two helpers | I |
| `0x700044a888` | sets byte `+0xb` to `0xff`, calls ctor then dtor | I |
| `0x700044a8bc` | writes `0xff` to byte `+0xb` then tail-calls cleanup | I |
| `0x700044a8d0` | thunk: tail-calls `f_700044a8e0`, the `ORGANIZATION` field writer | I |
| `0x700044a8e0` | vtable slot 54: registers the "`ORGANIZATION`" field at this`+0xfb0` with the table writer `f_7000df`... | C |
| `0x700044a920` | reads a "`s9Amp`" player-data element and writes it into the record, logging through `f_7000df1d30` | C |
| `0x700044ab84` | guards null and index, reads `+0x0` header, calls field helper | I |
| `0x700044abd0` | reads the `D_PLR_CNTRCT_BAS` record through `f_700044a920` and serialises it with `f_7000df2818` | C |
| `0x700044acb0` | thunk: tail-calls `f_700044acc0`, the `CHANCE_TO_REJECT` field writer | I |
| `0x700044acc0` | vtable slot 55: registers the `CHANCE_TO_REJECT` and `EXTEN_CONTRACT` fields of this`+0x18` | C |
| `0x700044ad20` | reads a "`s9Amp`" array element into the record through `f_7000df0ce0` and logs it | C |
| `0x700044b074` | writes `0xffffffff` at `+0xb` after ctor, runs dtor | I |
| `0x700044b0a4` | zeroes byte `+0xe` and writes `0xffff` at `+0xb` | I |
| `0x700044b0c0` | reads the `D_CR_CNTRCT_BAS` record through `f_700044ad20` and then chains into `f_700044abd0` | C |
| `0x700044b194` | bounds-checks index 2, writes `x2`+index*`0x25` to out | I |
| `0x700044b1e0` | writes `x2`+index*`0x25` record address when index ≤ 2 | I |
| `0x700044b22c` | reads 32-bit entry at record`+0x6240` for index ≤ 2 | I |
| `0x700044b260` | compares byte indices against 1 and 9, returns 0/1 | I |
| `0x700044b2a0` | stores low bit of `x3` at array+index+1 | I |
| `0x700044b2d4` | loads 64-bit field `+0x20` into out param, returns flag | I |
| `0x700044b304` | copies 64-bit field `+0x20` through out pointer, returns flag | I |
| `0x700044b334` | zeroes array at `+0x5e90` when kind==3, else calls helper | C |
| `0x700044b35c` | picks array by kind==3 then forwards to string helper | I |
| `0x700044b3a0` | stores 32-bit `x2` at table+index*`0x94+0x5fd8` | I |
| `0x700044b3c0` | sets flag words at `+0x61a8` and `+0x6368`, reads `+0xda8` | I |
| `0x700044b460` | formats `0x20` bytes at object`+0x48` through writer | I |
| `0x700044b650` | thunk: tail-calls `f_700044b660`, the `CURRENT` field writer | I |
| `0x700044b660` | vtable slot 56: registers the "`CURRENT`" field at this`+0x48`, reading the pointer at `+0x510` | C |
| `0x700044b6a0` | large self-recursive record routine calling puts and field helpers | C |
| `0x700044b924` | thunk: tail-calls `f_700044b6a0`, a 4-byte body | I |
| `0x700044b928` | clears the byte at `+0x0` | I |
| `0x700044b930` | clears the byte at `+0x0` (the same one-byte reset, different caller) | I |
| `0x700044b938` | stores byte `x1` at `+0x0` when value ≤ 1 | I |
| `0x700044b950` | loops `0x156` times constructing `0x14`-byte records | I |
| `0x700044b9a0` | resets big record: flags `+0x1b58`, byte `+0x1ab8`, rebuilds entries | I |
| `0x700044bae0` | thunk: tail-calls `f_700044baf0`, the `COLLEGE_INTEREST` field writer | I |
| `0x700044baf0` | vtable slot 57: registers the college-interest block (`PREF_ORG` through `MLB_INTEREST`) at this+... | C |
| `0x700044bc40` | reads a "`s9Amp`" amateur-games element through `f_700044be00` and logs each field | C |
| `0x700044be00` | reads six fields into descriptor through `f_7000df0`* helpers | I |
| `0x700044bfd4` | stores byte at `+0x1ad8` when index ≤ 29 | I |
| `0x700044bfec` | stores byte at `+0x1ab9`+index when index ≤ 23 | I |
| `0x700044c008` | stores byte at `+0x1ad9`+index when index ≤ 29 | I |
| `0x700044c024` | stores 16-bit at `+0x1af8`+index*2 for index ≤ 18 | I |
| `0x700044c03c` | stores 16-bit at `+0x1b1e`+index*2 for index ≤ 18 | I |
| `0x700044c054` | reads byte at `+0x1ab9`+index when index ≤ 23 | I |
| `0x700044c078` | reads byte at `+0x1ad9`+index when index ≤ 29 | I |
| `0x700044c09c` | reads 16-bit at `+0x1af8`+index*2 for index ≤ 18 | I |
| `0x700044c0bc` | reads 16-bit at `+0x1b1e`+index*2 for index ≤ 18 | I |
| `0x700044c0dc` | writes address of 16-bit array element to out, returns 1 | I |
| `0x700044c128` | reads byte `+0x1b44` then formats three fields via writer | I |
| `0x700044c160` | reads the `D_AMATEUR_GAMES` record via `f_700044bc40`, then the `D_SCHEDULE_DATA` table via `f_700044c800` | C |
| `0x700044c450` | thunk: tail-calls `f_700044c460`, the `COLLEGE_BRACKET` field writer | I |
| `0x700044c460` | vtable slot 58: registers `COLLEGE_BRACKET`, `OPP_RUNS` and `US_RUNS` at this`+0x238` | C |
| `0x700044c4c0` | large schedule record routine writing fields and calling puts | C |
| `0x700044c800` | reads the `D_SCHEDULE_DATA` record through `f_700044c4c0` and pulls `D_SEAS_PIT_INFO` for each row | C |
| `0x700044c954` | clears record words `+0x0`..`+0x8` and initialises sub-object | I |
| `0x700044c9a0` | clears record and sets `0xffff` sentinels at `+0x8` and `+0xc` | I |
| `0x700044c9d8` | stores pointer through out param, returns non-null flag | I |
| `0x700044c9ec` | stores object`+0x8` through out param, returns flag | I |
| `0x700044ca04` | follows `+0x290` pointer and formats `0x20` bytes at `+0x268` | I |
| `0x700044ca30` | thunk: tail-calls `f_700044ca40`, the DATA field writer | I |
| `0x700044ca40` | vtable slot 59: registers the "`DATA`" blob (element size `0x20`) at this`+0x268` | C |
| `0x700044ca80` | serialises record fields, tagging 64-bit value at `+0x30` | C |
| `0x700044ccd4` | zeroes the 32-bit field at `+0x0` | I |
| `0x700044ccdc` | zeroes the 32-bit field at `+0x0`; 8-byte body with no calls | I |
| `0x700044cce4` | zeroes the 32-bit field at `+0x0`; third copy of the one-int reset | I |
| `0x700044ccec` | thunk: tail-calls `f_700044ca80` with the arguments unchanged | I |
| `0x700044ccf0` | clears the byte at `+0x0` and the 16-bit field at `+0x2` | I |
| `0x700044ccfc` | clears the byte at `+0x0` and the 16-bit field at `+0x2` (same reset, 2 trap sites) | I |
| `0x700044cd10` | thunk: tail-calls `f_700044cd20`, the `COOL_DOWN` field writer | I |
| `0x700044cd20` | vtable slot 60: registers the `COOL_DOWN` and `PLAYER_ID` fields at this`+0x2b0` | C |
| `0x700044cd80` | serialises fields then formats `0x20` bytes at `+0x2e0` | C |
| `0x700044d054` | thunk: tail-calls `f_700044cd80`, a 12-byte body with 2 trap sites | I |
| `0x700044d060` | thunk: tail-calls `f_700044d070`, the `NUM_OFF_CNTRCTS` field writer | I |
| `0x700044d070` | vtable slot 61: registers the `NUM_OFF_CNTRCTS` field at this`+0x2e0` | C |
| `0x700044d0b0` | contract-offer record routine with puts and field helpers | C |
| `0x700044d340` | reads the `D_CR_CNTRCT_OFFR` record through `f_700044d0b0` and then the BAS table through `f_700044b0c0` | C |
| `0x700044d458` | initialises three `0x10`-byte sub-records at `+0x0`/`+0x10`/`+0x20` | I |
| `0x700044d498` | initialises three sub-records, clears byte `+0x30` | I |
| `0x700044d4c8` | loads 64-bit field `+0x2b8` into out pointer | I |
| `0x700044d4f8` | returns address of 16-byte element for index ≤ 2 | I |
| `0x700044d524` | second copy of element address for 16-byte array | I |
| `0x700044d550` | sets kind byte `+0x30` and clears word at `+0x0` | I |
| `0x700044d564` | zeroes the 32-bit field at `+0x0`; 8-byte body with no calls | I |
| `0x700044d56c` | zeroes the 32-bit field at `+0x0` (second copy, 3 trap sites) | I |
| `0x700044d580` | thunk: tail-calls `f_700044d590`, the `ABS_RESOLVED` field writer | I |
| `0x700044d590` | vtable slot 62: registers the `HTIS`, `RBIS` and `ABS_RESOLVED` fields at this`+0x368` | C |
| `0x700044d600` | reads a "`s9Amp`" counter-stats element through `f_700044d7c0` and logs it | C |
| `0x700044d7c0` | writes fields `+0x10`/`+0x30`/`+0x38` then flushes | I |
| `0x700044d87c` | thunk: tail-calls `f_700044d600`, the "s9Amp" counter-stats reader | I |
| `0x700044d880` | thunk: tail-calls `f_700044d890`, the `CAREER_PTCHR_CNT_STATS` field writer | I |
| `0x700044d890` | vtable slot 63: registers `CAREER_BTR_CNT_STATS` and `CAREER_PTCHR_CNT_STATS` at this`+0x3c0` | C |
| `0x700044d900` | batter-count-status record routine with puts and field writers | C |
| `0x700044dab0` | tail-calls `f_7000df0e34` with `x1` and `x2` set to zero | I |
| `0x700044dac0` | reads the batter and pitcher career counter-stat tables (`D_C_BTR_CNT_STS`, `D_C_PTR_CNT_STS`) an... | C |
| `0x700044de80` | initialises sub-objects at 4-byte strides up to `+0x5c` | I |
| `0x700044df54` | looks up entry at `+0x370`, returns flag through out param | I |
| `0x700044dfb0` | duplicate `+0x370` lookup with out param and loop | I |
| `0x700044e00c` | reads `+0x370` entry and formats `0x20` bytes at `+0x3e0` | I |
| `0x700044e040` | thunk: tail-calls `f_700044e050`, the `EQUIPMENT_IDS` field writer | I |
| `0x700044e050` | vtable slot 64: registers the `EQUIPMENT_IDS` array (`0x80` entries of `0x20`) at this`+0x3e0` | C |
| `0x700044e090` | large self-recursive record routine calling puts and writers | C |
| `0x700044e314` | thunk: tail-calls `f_700044e090` with the arguments unchanged | I |
| `0x700044e318` | zeroes `0x80` bytes of object from `+0x0` to `+0x70` | I |
| `0x700044e33c` | second copy of the `0x80`-byte zeroing routine | I |
| `0x700044e360` | stores 32-bit value in array element for index ≤ 31 | I |
| `0x700044e378` | reads 32-bit array element for index ≤ 31 | I |
| `0x700044e398` | reads 32-bit table entry at `+0xe28` by byte index | I |
| `0x700044e3c0` | reads entry at `+0xe68` and writes tagged value to `+0x30` | I |
| `0x700044e3f0` | thunk: tail-calls `f_700044e400`, the `FACESCAN_GUID` field writer | I |
| `0x700044e400` | vtable slot 65: registers the `FACESCAN_GUID` and `FACESCAN_ID` fields at this`+0x430` | C |
| `0x700044e460` | record routine over many `f_7000df0`* field helpers and puts | C |
| `0x700044e734` | thunk: tail-calls `f_700044e460` with the arguments unchanged | I |
| `0x700044e738` | zeroes `0x48`-byte record and its flag byte at `+0x48` | I |
| `0x700044e754` | duplicate `0x48`-byte record clear with flag byte | I |
| `0x700044e770` | loads 64-bit field `+0x3e8` into out pointer | I |
| `0x700044e7a0` | loads `+0x3e8` field into out pointer, returns flag | I |
| `0x700044e7d0` | zeroes record then copies at most `0x27` bytes | C |
| `0x700044e7ec` | copies `0x20` bytes into field at `+0x10` after clearing | C |
| `0x700044e810` | thunk: tail-calls `f_700044e820`, the `NUM_GOAL_SLOTS` field writer | I |
| `0x700044e820` | vtable slot 66: registers the goal and score block (`HOF_SCORE`, `SEASON_GOALS`, `NUM_GOAL_SLOTS`... | C |
| `0x700044eb80` | reads a "`s9Amp`" goal-data element through `f_700044ed40` and logs it | C |
| `0x700044ed40` | very large field reader over five `f_7000df0`* helpers | I |
| `0x700044ef90` | reads the `D_GOALS_DATA` table through `f_700044eb80` and serialises all of its rows | C |
| `0x7000450b20` | constructs object, clearing `+0x8` and calling three init helpers | I |
| `0x7000451440` | calls `f_7000451668` for indices 0 through 0xb | I |
| `0x70004514e4` | resets sub-records at `+0x5c0` through `+0x6ac` | I |
| `0x7000451640` | clears `+0x0` then runs both initialisation helpers | I |
| `0x7000451668` | dispatch: switches on `x1` (0 to 0xb) through the halfword jump table at `+0xebe`, tail `f_7000452858` | I |
| `0x7000451eb0` | stores 32-bit id at `+0x0` with 16-bit mirror at +4 | I |
| `0x7000451ec8` | stores `x1` in the 16-bit field at `+0x4` | I |
| `0x7000451ed0` | stores byte at `+0x6` when value ≤ 99 | I |
| `0x7000451ee4` | stores byte at `+0x7` when value ≤ 8 | I |
| `0x7000451ef8` | stores byte at `+0x5c0` when value ≤ 40 | I |
| `0x7000451f0c` | bounds-checks two indices then stores byte at `+0x546` | I |
| `0x7000451fa8` | stores byte into 6-byte-element table at `+0x2e6` | I |
| `0x70004520d8` | stores 16-bit into 6-byte-element table at `+0x2e8` | I |
| `0x7000452214` | stores 16-bit into 6-byte-element table at `+0x2ea` | I |
| `0x7000452344` | stores 16-bit element at `+0x5c4` with range check | I |
| `0x7000452370` | stores 16-bit element at `+0x5c6` by index | I |
| `0x7000452390` | reads byte at `+0x546` or `+0x2e4` by kind | I |
| `0x7000452428` | reads byte from 6-byte-element table at `+0x2e6` | I |
| `0x7000452588` | reads 16-bit indexed entry defaulting to `0xffff` | I |
| `0x70004526c0` | duplicate 16-bit indexed reader with `0xffff` default | I |
| `0x70004527f8` | reads 16-bit element at `+0x5c4`, default `0xffff` | I |
| `0x7000452820` | clears element: byte 0 and `0xffff` at +2 | I |
| `0x7000452848` | clears the byte at `+0x0` and sets the 32-bit field at `+0x2` to `0xffff` | I |
| `0x7000452858` | resets 6-byte element then tail-calls `f_7000452880` | I |
| `0x7000452870` | thunk: tail-calls `f_7000452880`, the `SUCCESS` field writer | I |
| `0x7000452880` | vtable slot 67: registers the `SUCCESS` and `DATE` fields at this`+0x860` | C |
| `0x70004528f0` | large record routine with puts plus five field helpers | C |
| `0x7000452c24` | thunk: tail-calls `f_70004528f0`, a 4-byte body | I |
| `0x7000452c28` | zeroes the 16 bytes at `x0` with one pair of 64-bit stores | I |
| `0x7000452c30` | builds record from seven arguments across `+0x0`..`+0xf` | I |
| `0x7000452c54` | zeroes the 16 bytes at `x0`; second copy of the same two-store reset | I |
| `0x7000452c5c` | reads 16-bit field at `+0x4`/`+0x6` by index | I |
| `0x7000452c80` | thunk: tail-calls `f_7000452c90`, the `FLOAT_DATA` field writer | I |
| `0x7000452c90` | vtable slot 68: registers a stats row (`TYPE`, `YEAR`, `TEAM`, `FLOAT_DATA`, `OPPONENT`) at this+... | C |
| `0x7000452d50` | reads a "`s9Amp`" highlight element through `f_7000452f10` and logs it | C |
| `0x7000452f10` | reads fields via `f_7000df0`* and tags value at `+0x30` | I |
| `0x7000453044` | thunk: tail-calls `f_7000452d50`, the "s9Amp" highlight reader | I |
| `0x7000453050` | thunk: tail-calls `f_7000453060`, the `NUM_HIGHLIGHTS` field writer | I |
| `0x7000453060` | vtable slot 69: registers the `NUM_HIGHLIGHTS` and `NUM_TOKENS` fields at this`+0x998` | C |
| `0x70004530c0` | highlight-data record routine with puts and field writers | C |
| `0x70004533a0` | loops constructing `0x10`-byte elements, clears word at `+0xffa` | I |
| `0x70004533e4` | returns address of 16-byte element when index < `0xff` | I |
| `0x7000453408` | second copy of 16-byte element address for index < 255 | I |
| `0x7000453430` | loops over `0x10`-byte elements calling `f_7000452c54` | I |
| `0x7000453480` | reads the `D_HIGHLIGHT_DATA` table through `f_7000453044`, then the `D_MILESTONES` table through f_... | C |
| `0x70004535e0` | thunk: tail-calls `f_70004535f0`, the `CR_PLYR_OWNS_REC` field writer | I |
| `0x70004535f0` | vtable slot 70: registers the player-state block (`CR_PLYR_OWNS_REC`, `RETIRED`,... | C |
| `0x70004537e0` | reads a "`s9Amp`" pitcher-stat element through `f_70004539a0` and logs it | C |
| `0x70004539a0` | reads fields with six `f_7000df0`* helpers, `x2`=`0x14` | I |
| `0x7000453c00` | reads the `D_PLAYER_STATS`, `D_PITCHER_STATS` and `D_TEAM_STATS` tables | C |
| `0x7000453e00` | very large constructor memsetting regions at `+0x5fd8` and `+0x18` | C |
| `0x7000454960` | constructor clearing object bytes and region at `+0x5fd8` | C |
| `0x7000454ab0` | fills pointer array at `+0x5e88` with `x0+0x18` in loop | I |
| `0x7000454af0` | copies at most 15 bytes into field at `+0x649e` | C |
| `0x7000454b0c` | copies at most 15 bytes into field at `+0x64ae` | C |
| `0x7000454b28` | reads 32-bit table entry at `+0x5fd8` by index ≤ 112 | I |
| `0x7000454b4c` | reads 32-bit table entry at `+0x6404` by index ≤ 36 | I |
| `0x7000454b70` | thunk: tail-calls `f_7000454b80`, the `LOSS_WHILE_BNCHD` field writer | I |
| `0x7000454b80` | vtable slot 71: registers the bench/games block (`GAMES_BENCHED`, `GAMES_STARTING`,... | C |
| `0x7000454fa0` | reads a "`s9Amp`" team-stat element through `f_7000455160` and logs it | C |
| `0x7000455160` | large field routine using six `f_7000df0`* helpers | I |
| `0x70004554e0` | reads the `D_TEAM_STATS` record through `f_7000454fa0` and returns 0 for a null input | C |
| `0x7000455638` | loads 64-bit field `+0xc28` into out pointer | I |
| `0x7000455668` | copies `+0xc28` field through out pointer with flag | I |
| `0x7000455698` | memsets two regions and initialises sub-object at `+0x148` | C |
| `0x7000455740` | constructor writing `0x1e00` limits, clears `+0x1d8` to `+0x217` | C |
| `0x70004557d0` | clears the `0x20`-byte block at `x0+0x1dc` and the int at `+0x1fc` | I |
| `0x70004557e4` | stores masked 16-bit value into array at `+0x1b0` | I |
| `0x7000455800` | stores 16-bit element at `+0x1dc` for index ≤ 9 | I |
| `0x7000455818` | stores 16-bit element at `+0x1ee` for index ≤ 9 | I |
| `0x7000455830` | reads `+0x1b0` element and forwards to `f_700181a81c` | I |
| `0x7000455860` | reads byte array element at `+0x204` by index | I |
| `0x7000455880` | stores byte into array at `+0x204` by index | I |
| `0x7000455898` | reads 16-bit element at `+0x1dc` by index | I |
| `0x70004558b8` | reads 16-bit element at `+0x1ee` then clears record tail | I |
| `0x70004558d8` | zeroes the small record at `x0`: `+0x0`, `+0x8` (16 bytes) and the int at `+0x18` | I |
| `0x70004558e8` | clears `0x18`-byte record words then tail-calls `f_7000455910` | I |
| `0x7000455900` | thunk: tail-calls `f_7000455910`, the `RUNS_BATTED_IN` field writer | I |
| `0x7000455910` | vtable slot 72: registers the batting line (`HITS`, `AT_BATS`, `HOMERUNS`, `RUNS_BATTED_IN`,... | C |
| `0x7000455a20` | reads a "`s9Amp`" matchup element through `f_7000455be0` and logs it | C |
| `0x7000455be0` | reads fields, writes `+0x18` tag and 16-bit `+0x10` | I |
| `0x7000455ce8` | thunk: tail-calls `f_7000455a20`, the "s9Amp" matchup reader | I |
| `0x7000455cf0` | thunk: tail-calls `f_7000455d00`, the `MATCHUP_DATA` field writer | I |
| `0x7000455d00` | vtable slot 73: registers `MATCHUP_DATA` at this`+0x348`, reading the count at `LD64[x8+0x9f0]` | C |
| `0x7000455d58` | out-param lookup bounded by value `0xd06` | I |
| `0x7000455dc0` | second out-param lookup with `0xd06` bound | I |
| `0x7000455e30` | loops `0xd07` times resetting elements via `f_70004558e8` | I |
| `0x7000455ec0` | reads the `D_MATCHUP_DATA` table through `f_7000455ce8` and returns 0 for a null record | C |
| `0x7000456024` | clears the int at `+0x0` and the byte at `+0x4` | I |
| `0x7000456030` | clears the int at `+0x0` and the byte at `+0x4` (second copy, 1 trap site) | I |
| `0x7000456040` | thunk: tail-calls `f_7000456050`, the `DAYS_REMAINING` field writer | I |
| `0x7000456050` | vtable slot 74: registers the `SCENE_ID` and `DAYS_REMAINING` fields at this`+0x390` | C |
| `0x70004560b0` | large record routine with puts and five field writers | C |
| `0x7000456384` | thunk: tail-calls `f_70004560b0`, a 12-byte body with 2 trap sites | I |
| `0x7000456390` | thunk: tail-calls `f_70004563a0`, the `TOK_PLYR_CNT` field writer | I |
| `0x70004563a0` | vtable slot 75: registers the message and contact block (`MESSAGE_CNT`, `MESSAGES`, `CONTACTS`) a... | C |
| `0x7000456470` | `SCREAM` audio: writes the "`1Sync`"/"`v1Sync`" sync fields of a record and logs the write | C |
| `0x70004567b0` | reads the `D_MESSAGE_DATA` and `D_CONTACT_DATA` tables, delegating the row write to `f_7000456470` | C |
| `0x7000456e68` | initialises three sub-records then runs remaining helpers | I |
| `0x700045700c` | resets three sub-records and word at `+0x100` | I |
| `0x7000457128` | resets sub-records at `+0x102`..`+0x10a` and byte `+0x13e` | I |
| `0x70004571c0` | clears `+0x100` and `+0x13e` then runs both resets | I |
| `0x70004571ec` | resets sub-records at `+0x112`..`+0x11a` and byte `+0x13e` | I |
| `0x7000457264` | stores byte at `+0x100` when value ≤ 32 | I |
| `0x7000457278` | stores byte at `+0x13e` when value ≤ 11 | I |
| `0x700045728c` | stores 32-bit into 8-byte-element array at object`+0x0` | I |
| `0x70004572a8` | stores byte at element`+0x4`, index ≤ 31, value ≤ 10 | I |
| `0x70004572cc` | stores byte in array at `+0x102` for index ≤ 14 | I |
| `0x70004572f0` | stores 16-bit element at `+0x104` for index ≤ 14 | I |
| `0x7000457308` | returns address of 8-byte element for index ≤ 31 | I |
| `0x7000457334` | returns address of byte element at `+0x102` | I |
| `0x7000457364` | reads 32-bit word from 8-byte-element array | I |
| `0x7000457388` | reads byte at element`+0x4` in 8-byte array | I |
| `0x70004573a8` | reads byte at `+0x104` in 4-byte-element array | I |
| `0x70004573c8` | clears the 64-bit field at `+0x0` | I |
| `0x70004573d0` | clears the 64-bit field at `+0x0` (same one-pointer reset) | I |
| `0x70004573d8` | thunk: tail-calls `f_70004573dc` with the arguments unchanged | I |
| `0x70004573dc` | looks up index in table at `+0xfc0` and bit-tests word | I |
| `0x70004575a4` | reads table byte at `+0xfe2` then formats bytes at `+0x460` | I |
| `0x70004577a0` | thunk: tail-calls `f_70004577b0`, the `MILESTONES` field writer | I |
| `0x70004577b0` | vtable slot 76: registers the `MILESTONES` table at this`+0x460` | C |
| `0x70004577f0` | large record routine with puts and five field helpers | C |
| `0x7000457a44` | thunk: tail-calls `f_70004577f0`, a 12-byte body with 2 trap sites | I |
| `0x7000457a50` | thunk: tail-calls `f_7000457a60`, the `UPGRADE_CHOICE` field writer | I |
| `0x7000457a60` | vtable slot 77: registers the upgrade block (`CRIT_PROG`, `UPGRADE_CHOICE`, `CRIT_UNLOCKED`) at t... | C |
| `0x7000457b10` | reads a "`s9Amp`" upgrade element through `f_7000457cd0` and logs it | C |
| `0x7000457cd0` | reads four fields via `f_7000df0`* helpers, `x2`=5 | I |
| `0x7000457df4` | thunk: tail-calls `f_7000457b10`, the "s9Amp" upgrade reader | I |
| `0x7000457df8` | memsets `0x2c4` bytes and initialises field at `+0x384` | C |
| `0x7000457e74` | duplicate `0x2c4`-byte clear and `+0x384` initialisation | C |
| `0x7000457ef0` | reads float from table indexed by two arguments, default 0.0 | I |
| `0x7000457f24` | zeroes float entry in 3-wide table by two indices | I |
| `0x7000457f54` | reads byte at `+0x2c4` indexed by two values, default `0xff` | I |
| `0x7000457f84` | stores byte at `+0x2c4` indexed by two values | I |
| `0x7000457fac` | tests byte at `+0x3b0` by index, returns 0 or 1 | I |
| `0x7000457fec` | stores byte at `+0x3b0` indexed by two values | I |
| `0x7000458020` | tests byte at `+0x461` by index, returns flag | I |
| `0x7000458048` | stores low bit at `+0x461` by index | I |
| `0x7000458064` | tests byte at `+0x49c` by index, returns flag | I |
| `0x700045808c` | stores bit at `+0x49c` then writes three tagged fields | I |
| `0x70004580a8` | zeroes the 32-bit field at `+0x0`; 8-byte body with no calls | I |
| `0x70004580b0` | zeroes the 32-bit field at `+0x0` (second copy, 4 callers, 2 trap sites) | I |
| `0x70004580c0` | thunk: tail-calls `f_70004580d0`, the `QUEST` field writer | I |
| `0x70004580d0` | vtable slot 78: registers the `QUEST` and `DATE` fields at this`+0x550` | C |
| `0x7000458120` | large record routine with puts and field writers | C |
| `0x70004583f4` | thunk: tail-calls `f_7000458120`, a 12-byte body with 2 trap sites | I |
| `0x7000458400` | thunk: tail-calls `f_7000458410`, the `QUESTS` field writer | I |
| `0x7000458410` | vtable slot 79: registers `QUESTS` at this`+0x580`, reading the count at `LD64[x8+0xa08]` | C |
| `0x7000458470` | walks the `D_QUESTS` table through `f_70004583f4` and returns 0 for a null record | C |
| `0x70004585c4` | initialises four sub-records at 4-byte strides up to `+0x10` | I |
| `0x7000458600` | returns pointer to element in 4-entry table | I |
| `0x7000458644` | second 4-entry table lookup then long body | I |
| `0x7000458690` | thunk: tail-calls `f_70004586a0`, the `NUM_GAMES` field writer | I |
| `0x70004586a0` | vtable slot 80: registers the schedule block (`NUM_GAMES`, `OPPONENTS`, `DATES`, `GRADES`) at thi... | C |
| `0x7000458740` | reads a "`s9Amp`" pitcher-stat element through `f_7000458900` and logs it | C |
| `0x7000458900` | reads fields via five `f_7000df0`* helpers and stores | I |
| `0x70004589ec` | constructor: two sub-objects, memset, then `f_7000458ad8` | C |
| `0x7000458ad8` | sets up object at `+0x518`, stores dword at `+0x44` | I |
| `0x7000458c28` | copies non-null pointer from `+0x238` to out param | I |
| `0x7000458c50` | second copy of `+0x238` pointer read with flag | I |
| `0x7000458c78` | computes element address base+index*stride`+0x48` | I |
| `0x7000458cbc` | duplicate element address computation at `+0x48` | I |
| `0x7000458d00` | reads byte at `+0x1` by index ≤ 9 | I |
| `0x7000458d20` | reads 16-bit at `+0xc` by index ≤ 9 | I |
| `0x7000458d40` | reads 32-bit at `+0x20` by index ≤ 9 | I |
| `0x7000458d60` | clamps index to 10 and stores it at `+0x0` | I |
| `0x7000458d78` | stores byte at `+0x1` by index ≤ 9 | I |
| `0x7000458d90` | stores 16-bit at `+0xc` by index ≤ 9 | I |
| `0x7000458da8` | stores 32-bit at `+0x20` then forwards element at `+0x48` | I |
| `0x7000458dc0` | returns a pointer at `x0` + index*`0x70` + `0x48` when the index is at most 0xa and `x2` is set; tail f_7... | I |
| `0x7000458dec` | fills internal pointers at `+0x200`, `+0xb0` and `+0xcc` | I |
| `0x7000458e50` | reads the `D_PLAYER_STATS` and `D_PITCHER_STATS` tables through `f_7000458740` | C |
| `0x70004592b8` | zeroes the 32-bit field at `+0x0`; 8-byte body with no calls | I |
| `0x70004592c0` | zeroes the 32-bit field at `+0x0` (second copy, 2 trap sites) | I |
| `0x70004592d0` | thunk: tail-calls `f_70004592e0`, the `CONFIDENCE` field writer | I |
| `0x70004592e0` | vtable slot 81: registers the `VALUE`, `TYPE` and `CONFIDENCE` fields at this`+0x678` | C |
| `0x7000459350` | large record routine with puts and five field writers | C |
| `0x7000459684` | thunk: tail-calls `f_7000459350`, a 12-byte body with 2 trap sites | I |
| `0x7000459690` | thunk: tail-calls `f_70004596a0`, the `RELATIONSHIPS` field writer | I |
| `0x70004596a0` | vtable slot 82: registers `RELATIONSHIPS` at this`+0x6a8`, reading the count at `LD64[x8+0xa18]` | C |
| `0x7000459700` | loops `0xd07` times over 4-byte elements | I |
| `0x7000459740` | walks the `D_RELATIONSHIPS` table in `0x40`-byte steps through `f_7000459684` | C |
| `0x7000459830` | out-param lookup bounded by value `0xd06` | I |
| `0x7000459874` | second `0xd06`-bounded lookup then long body | I |
| `0x70004598c0` | thunk: tail-calls `f_70004598d0`, the `MEDIA_VIDEO_DATE` field writer | I |
| `0x70004598d0` | vtable slot 83: registers the trade/agent block (`PITCH_BASE_GAIN`, `TRADE_CHANCE`, `AGENT_ORDER`... | C |
| `0x7000459a50` | reads a "`s9Amp`" media element through `f_7000459c10` and logs it | C |
| `0x7000459c10` | reads fields via `f_7000df0`* helpers, `x2`=`0x11` | I |
| `0x7000459d48` | thunk: tail-calls `f_7000459a50`, the "s9Amp" media reader | I |
| `0x7000459d4c` | zeroes `+0x52`/`+0x55` and reads manager at `+0xda8` | I |
| `0x7000459e08` | duplicate reset of `+0x52`/`+0x55` with `+0xda8` read | I |
| `0x7000459ec4` | writes value to `+0x54` or `+0x55` by kind | I |
| `0x7000459f0c` | reads byte at `+0x54` or `+0x55` by kind | I |
| `0x7000459f5c` | sets or clears bit `x1` in byte `+0x58` | I |
| `0x7000459f80` | tests byte at `+0x5d` by index, returns flag | I |
| `0x7000459fa8` | sets byte at `+0x5d` to 1 by index | I |
| `0x7000459fc4` | reads byte at `+0x4c` by index, default `0xff` | I |
| `0x7000459fe4` | reads byte at `+0x4f` by index | I |
| `0x700045a004` | reads byte at `+0xc3` indexed by two values | I |
| `0x700045a034` | reads byte at `+0x9d` indexed by two values | I |
| `0x700045a064` | stores byte at `+0xc3` indexed by two values | I |
| `0x700045a098` | stores byte at `+0x9d` indexed by two values | I |
| `0x700045a0cc` | stores byte at `+0x4c` after two range checks | I |
| `0x700045a0f4` | stores byte at `+0x4f` then writes words `+0x50`/`+0x70` | I |
| `0x700045a10c` | stores `x8` in the 32-bit field at `+0x0` | I |
| `0x700045a120` | thunk: tail-calls `f_700045a130`, itself a thunk to the `MLB_STATS` writer | I |
| `0x700045a130` | thunk: tail-calls `f_700045a140`, the `MLB_STATS` field writer | I |
| `0x700045a140` | vtable slot 84: registers the per-level stats block (`AAA_STATS`, `MLB_STATS`, `AA_STATS`, `DATE`... | C |
| `0x700045a250` | event-date record routine with puts and field writers | C |
| `0x700045a530` | reads a "`s9Amp`" single-A event element through `f_70018615b0` and logs it | C |
| `0x700045a854` | loads 64-bit field `+0x918` into out pointer | I |
| `0x700045a884` | getter: loads pointer at `+0x918` into out slot, non-null flag | I |
| `0x700045a8b4` | bounds-checked getter for `0x148`-stride record at `+0xa8` | I |
| `0x700045a8e4` | `0x148`-stride record getter with index-under-2 guard | I |
| `0x700045a914` | getter: index under `0x29` into 4-byte array, out slot | I |
| `0x700045a940` | getter: index under `0x29` into 4-byte array, returns 1 | I |
| `0x700045a970` | builds the season-line event entry: saves `x4`/`x0`, calls `f_700045a530`, then the season writers f_70... | C |
| `0x700045ab04` | initialises three sub-objects via `f_700045a10c` then tail memset | C |
| `0x700045acdc` | zeroes 16-byte blocks at `+0x58`..`+0x98` then memsets | C |
| `0x700045ad40` | one-line thunk with no callers: tail-calls the `STATS_VS_TEAM` field writer `f_700045ad50` | I |
| `0x700045ad50` | vtable slot 85: writes the `STATS_VS_TEAM` field pair into the record at `x1+0x360` (count `0x20`) an... | C |
| `0x700045adb0` | adds up the elements of the `D_TEAM_STATS` array (`fadd64` per step) and emits the row through f_70... | C |
| `0x700045aeb0` | loops `0x5f` records of `0x148` bytes, then memset `0x79b8` | C |
| `0x700045af00` | clears `0x5f` records of `0x148` bytes with memset | C |
| `0x700045af34` | bounds-checked `0x148`-stride getter, returns non-null flag | I |
| `0x700045af68` | `0x148`-stride record accessor with large `%d`-`%d` body | I |
| `0x700045afa0` | 16-byte thunk with no callers: tail-calls `f_700045afb0`, the middle link of the `STATS` field-writer... | I |
| `0x700045afb0` | middle link of the three-thunk chain: tail-calls `f_700045afc0` and is reached only from `0x700045afa0` | I |
| `0x700045afc0` | last link of the chain: tail-calls `f_700045afd0`, the writer that emits the `VAL_OR_RESULT` conditio... | I |
| `0x700045afd0` | vtable slot 86: writes the six condition fields (`TYPE`, `STAT_OR_TYPE`, `TAGET_VAL`, `CONDITION`... | C |
| `0x700045b1e0` | amp condition test #1: evaluates `fsub32`(`x3`, 1) and the `x4` low bit, then reports through `f_7000df1`... | C |
| `0x700045b3a0` | reads fields through six f_7000df0xxx stream helpers | I |
| `0x700045b4c0` | amp condition test #2: same `fsub32`(`x3`, 1) and `x4`-bit-0 test as its twin, but reports via `f_700045`... | C |
| `0x700045b680` | deserialises fields via f_7000df0xxx after null and size checks | I |
| `0x700045b770` | amp condition test #3: `fsub32`(`x3`, 1) plus `x4` low-bit branch, reporting with `f_700045b930` and f_70... | C |
| `0x700045b930` | reads 0xb entries through f_7000df0xxx stream helpers | I |
| `0x700045bae0` | runs the three s9Amp condition tests (`f_700045b770`, `f_700045b1e0`, `f_700045b4c0`) and registers the... | C |
| `0x700045bc70` | clears `0x50`-stride array elements and tail fields | I |
| `0x700045c724` | getter: loads pointer at `+0x9d8` into out slot | I |
| `0x700045c754` | getter for `+0x9d8` pointer, non-null flag, 21 callers | I |
| `0x700045c790` | clears `0x20`-stride records at `+0xc80` and fields `+0x12f0` | I |
| `0x700045c804` | copies 16-byte record into slot `x0`+(`x2`<<4), bound `0xc7` | I |
| `0x700045c82c` | copies 8-byte record into `+0xc80` slot, index<<3 | I |
| `0x700045c858` | byte getter `LD8[x0+index+0x12ce]`, bound `0x3a` | I |
| `0x700045c87c` | byte setter `ST8[x0+index+0x12ce]`, bound `0x3a` | I |
| `0x700045c898` | zeroes 12-byte header then tails `f_700045c8c0` | I |
| `0x700045c8b0` | thunk with no callers: tail-calls `f_700045c8c0`, the `PACKED_DATA` field writer | I |
| `0x700045c8c0` | vtable slot 87: writes the `PACKED_DATA` entry into the record at `x1+0x390` (source `x0+0xcc8`, size... | C |
| `0x700045c900` | recursive walk emitting fields via `f_7000df1d00`/1b00 and puts | C |
| `0x700045cb54` | 4-byte tail stub: jumps to `f_700045c900`, reached only from the `D_USER_P_DATA` writer | I |
| `0x700045cb58` | zeroes struct from `+0x0` through `+0x70` | I |
| `0x700045cb7c` | clears fields `+0x0`..`+0x70` then continues nested cleanup | I |
| `0x700045cba0` | thunk with no callers: tail-calls `f_700045cbb0`, the batting-line field writer | I |
| `0x700045cbb0` | vtable slot 88: writes the multi-row batting line (`PITCHES`, `AT_BATS`, `STRIKES`, `BALLS`,... | C |
| `0x700045cd80` | amp condition test #4: `fsub32`(`x3`, 1) and `x4` low-bit branch, reporting through `f_700045cf40` and f_... | C |
| `0x700045cf40` | deserialises `0x16` fields via f_7000df0xxx, tails `f_700045cd80` | I |
| `0x700045d0a0` | 8-line stub: tail-calls the s9Amp condition test `f_700045cd80` from the `D_USER_P_DATA` writer | I |
| `0x700045d0b0` | resets sub-objects at `+0x5ebc` and `+0x6670`, tails `f_700045da08` | I |
| `0x700045da08` | clears sub-objects at `+0x6670` and `+0x5ebc` then memset | C |
| `0x700045dcf4` | getter: loads pointer at `+0xf98` into out slot | I |
| `0x700045dd24` | getter for `+0xf98` pointer used by strike-percent code | I |
| `0x700045dd54` | memsets `0x384` bytes at `+0x8784`, zeroes `+0x5eb4` | C |
| `0x700045dd8c` | clears the 8-byte field at `+0x5eb4` of the object at `x0` | I |
| `0x700045dd98` | bounded getter: 16-bit index under `0x3e7`, flag `x2`&1 | I |
| `0x700045dde0` | bounded getter: byte index under `0x95` computes pointer | I |
| `0x700045de1c` | bounded getter: byte index under `0x10` computes pointer | I |
| `0x700045de64` | bounded getter: byte index under `0x12` computes pointer | I |
| `0x700045deac` | bounded getter: byte index under 0x2 computes pointer | I |
| `0x700045def4` | bounded getter: byte index under 0x4 computes pointer | I |
| `0x700045df3c` | stores 16-byte record for 16-bit index under `0x3e8` | I |
| `0x700045df88` | appends record at `+0x5eb4` while count under `0x95` | I |
| `0x700045dfc8` | zeroes count and flag then tails `f_700045dff0` | I |
| `0x700045dfe0` | thunk with no callers: tail-calls `f_700045dff0`, the `SHOW_POINTS` field writer | I |
| `0x700045dff0` | vtable slot 89: writes the `SHOW_POINTS` / `POINTS` / `INNING` entries into the record at `x1+0xa2`... | C |
| `0x700045e060` | thunk with no callers: tail-calls `f_700045e070`, the `N_PITCHER_STATS` table writer | I |
| `0x700045e070` | vtable slot 90: fills the four slots of the table at `x1+0x380` (stride `0x10`, total `0x40`) with... | C |
| `0x700045e0c0` | serialises `D_USER_P_DATA` fields via `f_7000df1d00` and puts | C |
| `0x700045e3a0` | writes `D_USER_P_DATA` and `D_USER_SPLIT`, then calls the two sub-builders `f_700045cb54` and f_700... | C |
| `0x700045e560` | loops `0x2ee0` bytes clearing sub-objects via memset and `f_700045cb58` | C |
| `0x700045e60c` | memsets `0x5dc8` bytes at `+0x5dc8` then clears sub-objects | C |
| `0x700045e648` | zeroes 16-byte header then tails `f_700045e670` | I |
| `0x700045e660` | thunk with no callers: tail-calls `f_700045e670`, the `SESSIONS` table writer | I |
| `0x700045e670` | vtable slot 91: writes the session row (`TYPE`, `MODE`, `SCORE`, `LEVEL`, `STREAK`, `SESSIONS`) i... | C |
| `0x700045e710` | thunk with no callers: tail-calls `f_700045e720`, the training-levels table writer | I |
| `0x700045e720` | vtable slot 92: writes `TRAINING_LEVELS`, `TRAINING_STATUS` and `TRAINING_MEDALS` (`0x24` rows, str... | C |
| `0x700045e790` | recursive field emitter using `f_7000df1d00`/1b00 and puts | C |
| `0x700045eaa8` | 4-byte tail stub: jumps to `f_700045e790`, called from the `D_CR_CNTRCT_OFFR` writer | I |
| `0x700045eaac` | zeroes struct fields from `+0x24` through `+0xb0` | I |
| `0x700045eb30` | zeroes struct fields from `+0x24` through `+0xb0`, second variant | I |
| `0x700045ebb4` | getter: loads pointer at `+0x118` into out slot | I |
| `0x700045ebe4` | byte-bounded table getter `LD32[x0+index<<2]`, default 5 | I |
| `0x700045ec04` | getter `LD32[x0+index<<2+0xd8]`, index under 8 | I |
| `0x700045ec24` | two-index getter `LD32[table + x2*4 + 0x24]` | I |
| `0x700045ec5c` | setter `ST32[x0+index<<2]`=`x2`, index under 8 | I |
| `0x700045ec70` | setter `ST32[x0+index<<2+0xd8]`, index under 8 | I |
| `0x700045ec88` | two-index setter `ST32[base+x1*stride+x2*4+0x24]` | I |
| `0x700045ecb4` | loops calling `f_7000455d58` over `x2`..`x3` range | I |
| `0x700045ed68` | same `f_7000455d58` loop over `x2`..`x3` range | I |
| `0x700045ee18` | lookup via `f_7000455dc0` then reads `LD16[record+0x10]` | I |
| `0x700045eef0` | lookup via `f_7000455dc0` then reads `LD16[record+0x4]` | I |
| `0x700045efc8` | forwards lookup result to `f_70004558e8` after `f_7000455d58` | I |
| `0x700045f080` | tests `f_700044e00c` then forwards to `f_700044de80` | I |
| `0x700045f0b0` | dispatches index under 3 via `f_700185c230` and `f_700044df54` | I |
| `0x700045f1b4` | dispatches index under 3 calling `f_700044dfb0` with vector saves | I |
| `0x700045f2a8` | calls `f_700043b2d8` then `f_700044b938` when it succeeds | I |
| `0x700045f2e8` | clamps byte to 0..2 around call to `f_700043b2d8` | I |
| `0x700045f358` | returns pointer to `+0x188` sub-object and non-null flag | I |
| `0x700045f374` | returns `+0x188` sub-object, tails `f_7001858dac`/`f_7001858d94` | I |
| `0x700045f390` | 16-byte helper: adds `0x188` to `x0` and tail-calls `f_7001858dac`; two callers | I |
| `0x700045f3a0` | vtable slot 93: passes the sub-object at `x0+0x188` to `f_7001858d94` | I |
| `0x700045f3ac` | lookup via `f_700044e7a0`, returns result or fallback `+0xc29` | I |
| `0x700045f3e4` | lookup via `f_700044e7a0`, returns result`+0x28` or fallback | I |
| `0x700045f420` | guards on `x0` then calls `f_700044e770` and `f_700044e7d0` | I |
| `0x700045f45c` | guards on `x0` then calls `f_700044e770` and `f_700044e7ec` | I |
| `0x700045f498` | 16-bit table getter `LD16[+0x1c8+index*2]`, default `0xffff` | I |
| `0x700045f4c0` | looks up id `0xd06` in map at `+0x6c0` then updates | I |
| `0x700045f5c0` | zeroes 16-byte blocks at `[x8+0xc38]` through `+0x48` | I |
| `0x700045f5e8` | resets `[x8+0xc38]` then updates sub-objects, tails `f_700045fc60` | I |
| `0x700045f638` | walks map entry `0xd06` via `f_700075487c` and `f_7000759044` | I |
| `0x700045f890` | large update of map entry `0xd06` including `f_7000def868` | I |
| `0x700045fc60` | map entry `0xd06` update via `f_700181ad74` and `f_700184e4bc` | I |
| `0x700045fdb4` | zeroes struct and sets `ST16[x0+0x1f]` to `0xff` | I |
| `0x700045fe24` | zeroes struct fields from `+0x0` through `+0x98` | I |
| `0x700045fe70` | zeroes fields including `ST16[x0+0x2a]`, pairs to `+0xa8` | I |
| `0x700045fed4` | initialises struct with `0xffff`/`0xff` sentinels at `+0x6c` | I |
| `0x700045ffd4` | memsets `0x24b8` bytes then loads `TrainingFocus`.xml | C |
| `0x7000460070` | loads the `RTTS` `TrainingFocus.xml` table: allocates and zeroes the entry array and walks the +0... | C |
| `0x7000462370` | reads index from `LD16[+0x8f0]` and tests LD8 at `+0x8b0` | I |
| `0x7000462430` | checks 16-bit index against `LD16[+0x224]` count | I |
| `0x7000462454` | returns whether record byte at index differs from 2 | I |
| `0x7000462498` | returns byte at `0x13c`-stride record offset +1 | I |
| `0x70004624e0` | validates index against `+0x224` count then long record update | I |
| `0x7000462570` | builds the training-focus `attribute` list (`attribute`, `years_played`,... | C |
| `0x7000463110` | true when LD8 record byte at index equals 1 | I |
| `0x7000463154` | calls `f_70006cda04` then `f_70006cf404` after sign check | I |
| `0x700046319c` | returns byte at `0x13c`-stride record offset `+0xb6` | I |
| `0x70004631d8` | guards category and index bits then tails `f_7000464824` | I |
| `0x7000463250` | builds the focus key strings `offered_category_%d` and `offered_category_%d_focuses` with `std::to`... | C |
| `0x7000464824` | checks byte index against `LD8[+0x220]` count | I |
| `0x7000464848` | returns whether byte `+0x20` of `+0x220` entry is set | I |
| `0x700046488c` | returns whether byte `+0x15` of `+0x221` entry is set | I |
| `0x70004648d0` | returns whether byte `+0x2b` of `+0x222` entry is set | I |
| `0x7000464914` | returns byte at `0xbc`-stride record for `+0x220` index | I |
| `0x7000464950` | compares record byte against member count `LD64[+0x8c8]` | I |
| `0x700046499c` | returns byte at `0xb0`-stride record for `+0x221` index | I |
| `0x70004649d8` | compares record byte `+0xb6` against `x1` for valid index | I |
| `0x7000464a20` | returns 1 when argument `x0` is zero, else 0 | I |
| `0x7000464a2c` | returns byte at `0x13c`-stride record base for valid index | I |
| `0x7000464a68` | scans `+0x220` table entries and returns selected index | I |
| `0x7000464acc` | scans `+0x221` table entries and returns selected index | I |
| `0x7000464b30` | looks up member by `LD64[+0x8c8]` then reads `LD16[+0x2]` | I |
| `0x7000464bb0` | bounds index by `LD8[+0x8c0]`, returns `0xbc`-stride record `+0x21` | I |
| `0x7000464bec` | bounds index by `LD16[+0x8b0]`, returns `0x13c`-stride record `+0x6` | I |
| `0x7000464c28` | bounds index by `LD16[+0x8b0]`, returns `0x13c`-stride record `+0x96` | I |
| `0x7000464c64` | returns pointer at member`+0x66` for valid index | I |
| `0x7000464cf8` | returns whether indexed record byte is non-zero | I |
| `0x7000464d70` | validates index against `+0x224` count, returns success flag | I |
| `0x7000464dfc` | returns `LD8[record + 0xb9 + index*2]` | I |
| `0x7000464e5c` | returns `LD8[0x13c-stride record + 0x2]` | I |
| `0x7000464ebc` | stores `0xffff` at `[x8+0x8f0]` then handles `+0x70` field | I |
| `0x7000464ed0` | picks the training-focus choice category (`off_season` / `regular_season` / `invalid`) and writes... | C |
| `0x7000465a50` | builds offered_category focus list via `f_70006b9da4` | I |
| `0x70004660a0` | indexes `0x21c` byte table under `0x12` then long body | I |
| `0x70004660d0` | vtable slot 94 with no callers: calls `f_700045fdb4` on the members at `x19+0x228`, `+0xbc`, `+0x178` and... | I |
| `0x7000466664` | guards via `f_700043b2d8` then calls `f_700045700c`/`f_70004571ec` | I |
| `0x70004666b0` | guards via `f_700043b2d8` then updates through `f_7000466850` | I |
| `0x70004667fc` | reads flag `0x48cc` from object and tests bit `0x60000` | I |
| `0x7000466850` | guards on `f_700043b2d8` then applies `f_7000457264` update | I |
| `0x7000466950` | formats the agent summary text (default "`Unknown`") with strncpy into the caller's buffer, via f... | C |
| `0x7000466f48` | clears out record then queries `f_700179d5d0` and `f_700070ce84` | I |
| `0x7000467400` | checks `f_700043b2d8`, then fills in the episode name (default "`Unknown`") through `f_7000457364` an... | C |
| `0x70004675c0` | guards via `f_700043b2d8` then `f_7000457364`/`f_7000466850` | I |
| `0x7000467658` | calls `f_700045700c` on sub-object at `+0x647cc` | I |
| `0x7000467690` | guards via `f_700043b2d8` then `f_7000457364`/`f_7000457308` | I |
| `0x7000467744` | null-guards out-param then reads via `f_700043b2d8` | I |
| `0x70004677dc` | reads via `f_700043b2d8` and returns sub-field | I |
| `0x700046781c` | reads flag `0x48cd` from object and tests bit `0x60000` | I |

</details>

---

_Generated by `tools/map_functions_doc.py` from `work/map/index/` (and `work/map/saves/schema.json` for Save schema). `tools/map_roles.py` and `tools/save_schema.py` build that input from the game's code and saves. The pages are rebuilt on every run, so edit the tools, not the output._
