_Tags: C string, symbol or import; I inferred via shape of code or call graph; H inferred via neighbours._

Region E, part 3 of 3: 346 functions read from their own code (3 confirmed by a string or a named callee, 343 inferred from the operations, 0 guesses). The roles are unverified; the audit is on [Read roles](Read-roles).

Rows are in address order, folded in 256 KB bands. The columns are the address, the role in plain words, and the tag that records what the reader relied on.

<details>
<summary><code>0x70017c0000</code> to <code>0x70017fffff</code> · 346 functions</summary>

| Address | Role | Tag |
|---|---|---|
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

---

_Generated by `tools/map_functions_doc.py` from `work/map/index/` (and `work/map/saves/schema.json` for Save schema). `tools/map_roles.py` and `tools/save_schema.py` build that input from the game's code and saves. The pages are rebuilt on every run, so edit the tools, not the output._
