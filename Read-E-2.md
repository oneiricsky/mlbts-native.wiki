_Tags: C string, symbol or import; I inferred via shape of code or call graph; H inferred via neighbours._

Region E, part 2 of 3: 3,500 functions read from their own code (434 confirmed by a string or a named callee, 3,057 inferred from the operations, 9 guesses). The roles are unverified; the audit is on [Read roles](Read-roles).

Rows are in address order, folded in 256 KB bands. The columns are the address, the role in plain words, and the tag that records what the reader relied on.

<details>
<summary><code>0x7001580000</code> to <code>0x70015bffff</code> · 170 functions</summary>

| Address | Role | Tag |
|---|---|---|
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
<summary><code>0x70015c0000</code> to <code>0x70015fffff</code> · 328 functions</summary>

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
| `0x70015c9f10` | wraps gmtime_r and returns `NULL` on failure | C |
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
| `0x70015ed510` | sets errno to `0x16` (`EINVAL`) and returns `NULL` | C |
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
<summary><code>0x7001600000</code> to <code>0x700163ffff</code> · 231 functions</summary>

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
<summary><code>0x7001640000</code> to <code>0x700167ffff</code> · 371 functions</summary>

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
<summary><code>0x7001680000</code> to <code>0x70016bffff</code> · 337 functions</summary>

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
<summary><code>0x70016c0000</code> to <code>0x70016fffff</code> · 283 functions</summary>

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
<summary><code>0x7001700000</code> to <code>0x700173ffff</code> · 266 functions</summary>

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
| `0x70017074b8` | rebuilds the model: releases `+0x880`, calls `f_7001706dc0`, uses $(`EXT_MOD`) | C |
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
| `0x7001722fdc` | builds a texture name with .$(`EXT_TEX`) and loads it | C |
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
| `0x700173f390` | loads a model asset by key with the .$(`EXT_TEX`) variant | C |
| `0x700173f970` | copies a name with strncpy and loads its .$(`EXT_TEX`) variant | C |

</details>
<details>
<summary><code>0x7001740000</code> to <code>0x700177ffff</code> · 377 functions</summary>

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
| `0x7001742220` | when state `0x894`==2 loads a .$(`EXT_TEX`) texture | C |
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
| `0x70017778e0` | builds a `NULL`%d-named node via `f_70013839d0` | C |
| `0x7001777a70` | installs three sub-object vtables taken from `+0x440` | I |
| `0x7001777b10` | deleting destructor: `f_7001777a70` then free | I |
| `0x7001777b34` | adjusting deleting destructor at `-0x60`, then free | I |
| `0x7001777b5c` | adjusting deleting destructor at `-0x2f8`, then free | I |
| `0x7001778160` | builds a `NULL`%d-named node under the `+0x60` owner | C |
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
<summary><code>0x7001780000</code> to <code>0x70017bffff</code> · 480 functions</summary>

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
<summary><code>0x70017c0000</code> to <code>0x70017fffff</code> · 657 functions</summary>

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

</details>

---

_Generated by `tools/map_functions_doc.py` from `work/map/index/` (and `work/map/saves/schema.json` for Save schema). `tools/map_roles.py` and `tools/save_schema.py` build that input from the game's code and saves. The pages are rebuilt on every run, so edit the tools, not the output._
