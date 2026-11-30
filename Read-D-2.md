_Tags: C string, symbol or import; I inferred via shape of code or call graph; H inferred via neighbours._

Region D, part 2 of 3: 3,500 functions read from their own code (359 confirmed by a string or a named callee, 3,110 inferred from the operations, 31 guesses). The roles are unverified; the audit is on [Read roles](Read-roles).

Rows are in address order, folded in 256 KB bands. The columns are the address, the role in plain words, and the tag that records what the reader relied on.

<details>
<summary><code>0x7001100000</code> to <code>0x700113ffff</code> · 782 functions</summary>

| Address | Role | Tag |
|---|---|---|
| `0x700111770c` | reads `+0x1ae68` index then branches into state lookup | I |
| `0x70011177bc` | sets flag when `f_70000aa500` false and `f_70000aa3f0` is 2 | I |
| `0x70011177fc` | returns dword at `+0x215fbc` | I |
| `0x700111781c` | returns dword at `+0x215fc4` | I |
| `0x700111783c` | returns max of dwords at `+0x25fbc` and `+0x25fc4` | I |
| `0x7001117868` | queries `f_700076e640`(0,0), then three field readers | I |
| `0x70011178c4` | returns dword at `+0x215fc0` | I |
| `0x70011178e4` | returns dword at `+0x215fc8` | I |
| `0x7001117904` | returns max of dwords at `+0x25fc0` and `+0x25fc8` | I |
| `0x7001117930` | queries `f_700076e640`(1,0), then three field readers | I |
| `0x700111798c` | indexes `+0xda0` by `+0x21615c`, reads three fields | I |
| `0x70011179f0` | returns 1 when field at `+0x478` equals 21 | I |
| `0x7001117a0c` | returns 1 when field at `+0x478` equals 22 | I |
| `0x7001117a28` | returns bit 12 of global dword at `+0x21658c` | I |
| `0x7001117a4c` | returns 1 when mask `0x1800` at `+0x21658c` clear | I |
| `0x7001117a74` | compares dword at `+0x215d8c` with dword at `+0x215d98` | I |
| `0x7001117ac0` | compares dword at `+0x215d70` with manager field `+0x0` | I |
| `0x7001117b0c` | range-checks float at `+0x25d70` against 1.0f/-1.0f | I |
| `0x7001117b64` | calls `f_7000d1fbac`(1,0,1,1) on `+0x128`, then `f_700045f1b4` | I |
| `0x7001117bd0` | calls `f_7000d1fbac`(1,0,1,1) on `+0x128`, then `f_700045f1b4` | I |
| `0x7001117c3c` | calls `f_7000d1fbac`(1,0,1,1) on `+0x128`, then `f_700045f1b4` | I |
| `0x7001117ca8` | calls `f_7000d1fbac`(1,0,1,1) on `+0x128`, then `f_700045f1b4` | I |
| `0x7001117d14` | calls `f_7000d1fbac`(1,0,1,1) on `+0x128`, then `f_700045f1b4` | I |
| `0x7001117d80` | calls `f_7000d1fbac`(1,0,1,1) on `+0x128`, then `f_700045f1b4` | I |
| `0x7001117dec` | calls `f_7000d1fbac`(1,0,1,1) on `+0x128`, then `f_700045f1b4` | I |
| `0x7001117e58` | calls `f_7000d1fbac`(1,0,1,1) on `+0x128`, then `f_700045f1b4` | I |
| `0x7001117ec4` | calls `f_7000d1fbac`(1,0,1,1) on `+0x128`, then `f_700045f1b4` | I |
| `0x7001117f54` | if `f_7000d1fd84` true, calls `f_700045f1b4`(`0x54`,1,0) | I |
| `0x7001117fb0` | if `f_7000d1fd84` true, calls `f_700045f1b4`(`0x54`,1,1) | I |
| `0x700111800c` | if `f_7000d1fd84` true, calls `f_700045f1b4`(`0x54`,1,2) | I |
| `0x7001118068` | if `f_7000d1fd84` true, calls `f_700045f1b4`(`0x54`,2,0) | I |
| `0x70011180c4` | if `f_7000d1fd84` true, calls `f_700045f1b4`(`0x54`,2,1) | I |
| `0x7001118120` | if `f_7000d1fd84` true, calls `f_700045f1b4`(`0x54`,2,2) | I |
| `0x700111817c` | if `f_7000d1fd84` true, calls `f_700045f1b4`(`0x54`,3,0) | I |
| `0x70011181d8` | if `f_7000d1fd84` true, calls `f_700045f1b4`(`0x54`,3,1) | I |
| `0x7001118234` | if `f_7000d1fd84` true, calls `f_700045f1b4`(`0x54`,3,2) | I |
| `0x70011182c0` | large query `f_7001824b74`, then `f_70006650e4`/`f_7000767820` chain | I |
| `0x7001118490` | large query `f_7001824b74`, then `f_70006650e4`/`f_7000767820` chain | I |
| `0x7001118654` | gated by byte `+0x7a4`, queries `f_700076e640`(1) and `f_700073f854` | I |
| `0x70011186dc` | gated by byte `+0x7a4`, queries `f_700076e640`(0) and `f_700073f854` | I |
| `0x7001118764` | gated by `+0x7a4` byte, reads `+0x25fc0`, calls `f_700073f854` | I |
| `0x700111883c` | gated by `+0x7a4` byte, reads `+0x25fbc`, calls `f_700073f854` | I |
| `0x7001118914` | returns 0 when `+0x25fc0` dword `+0x10` above `+0x8` | I |
| `0x7001118954` | returns 0 when `+0x25fbc` dword `+0x10` above `+0x8` | I |
| `0x7001118994` | calls `f_70001f7720`(index 5), returns `0xfe` | I |
| `0x7001118af0` | tests `f_70002e4650`(0) equals `0x12` after null check | I |
| `0x7001118b44` | tests `f_70002e4650`(1) equals `0x12` after null check | I |
| `0x7001118b98` | returns dword at `+0x26298` | I |
| `0x7001118bb8` | returns dword at `+0x2629c` | I |
| `0x7001118bd8` | tests flag `0xbf` on `+0x10` of `+0x620` object | I |
| `0x7001118c14` | tests flag `0xc0` on `+0x10` of `+0x620` object | I |
| `0x7001118c50` | tests flag `0xc1` on `+0x10` of `+0x620` object | I |
| `0x7001118c8c` | tests flag `0xc2` on `+0x10` of `+0x620` object | I |
| `0x7001118cc8` | tests flag `0xc3` on `+0x10` of `+0x620` object | I |
| `0x7001118d04` | tests flag `0xc4` on `+0x10` of `+0x620` object | I |
| `0x7001118d40` | returns bit 22 of global dword at `+0x21658c` | I |
| `0x7001118d64` | returns bit 23 of global dword at `+0x21658c` | I |
| `0x7001118d88` | queries `f_7001824b74`(`0x13`), then `f_700076760c` | I |
| `0x7001118df8` | indexes `+0xb50` table by field `+0x30` minus 1 | I |
| `0x7001118e34` | returns bit 21 of global dword at `+0x21658c` | I |
| `0x7001118e58` | returns dword at `+0x262a0` | I |
| `0x7001118e78` | gated by bit 24 of `+0x21658c`, calls `f_700165c5a8` | I |
| `0x7001118ed8` | gated by bit 24, tests byte `+0x0` against 4 | I |
| `0x7001118f18` | switches `f_700076c6b0` result against `0x19`, indexes `x10`=`0x2416410` | I |
| `0x7001118f7c` | long handler: indexes by `+0x216198`, calls `f_700181a6bc` | I |
| `0x7001119174` | tests `+0x40` then `+0x998` lookup, checks 2-bit enum | I |
| `0x70011191ec` | returns dword at `+0x215df0` | I |
| `0x700111920c` | compares dword at `+0x215d90` with `+0x215d9c` | I |
| `0x7001119258` | compares dword at `+0x215d74` with manager field `+0x0` | I |
| `0x70011192a4` | range-checks float at `+0x25d74` against 1.0f/-1.0f | I |
| `0x70011192fc` | tests float at `+0x215d54` not above 1.0f | I |
| `0x7001119328` | tests float at `+0x215d54` not below -1.0f | I |
| `0x7001119354` | looks up `+0xda0` by `+0x120`, calls `f_70006b56c0` | I |
| `0x70011193c0` | lookup by `+0x120` then `f_700027c760` and `f_7001868ff8` | I |
| `0x7001119434` | lookup by `+0x120`, calls `f_7001868ff8` | I |
| `0x7001119484` | reads `+0x6a0` index and `+0x216164`, calls `f_70006b56c0` | I |
| `0x700111951c` | reads `+0x6a0` index and `+0x216164`, calls `f_70006b56c0` | I |
| `0x70011195b4` | gated by bit 28 of `+0x216584`, then `f_70007679b4` | I |
| `0x7001119608` | gated by bit 28 of `+0x216584`, then `f_70007679b4` | I |
| `0x700111965c` | reads `+0x120` index, calls `f_7001822a34`/`f_7001822db0` | I |
| `0x70011196dc` | reads `+0x120` index, calls `f_7001822a34`/`f_7001822db0` | I |
| `0x700111975c` | reads `+0x120` index, calls `f_7001822a34`/`f_7001822db0` | I |
| `0x70011197dc` | reads `+0x120` index, calls `f_7001822a34`/`f_7001822db0` | I |
| `0x700111985c` | indexes `+0x998`, calls `f_70006ed220` then `f_7000651f98` | I |
| `0x70011198d4` | forwards `f_7000d1e7b8`/`f_7000d1ebb0` chain to `f_70014addc4` | I |
| `0x7001119990` | reads `+0x120` and `+0x216168`, calls `f_700184abb4` | I |
| `0x7001119a20` | reads `+0x120` and `+0x216168`, calls `f_700184abb4` | I |
| `0x7001119ab4` | reads `+0x120` and `+0x216168`, calls `f_700184abb4` | I |
| `0x7001119b48` | returns bit 25 of global dword at `+0x21658c` | I |
| `0x7001119b70` | converts float at `+0x215dbc` to signed int | I |
| `0x7001119b9c` | virtual slot `+0x100` dispatch, then `f_700181a678` with 0xb | I |
| `0x7001119c30` | virtual slot `+0x100` dispatch, then `f_700181a678` with 0xb | I |
| `0x7001119cc8` | virtual slot `+0x100` dispatch, then `f_700065f1f4` with 0xb | I |
| `0x7001119d50` | virtual slot `+0x100` dispatch, then `f_700181a678` with 0xb | I |
| `0x7001119de4` | virtual slot `+0x100` dispatch, then `f_700181a678` with 0xb | I |
| `0x7001119e7c` | virtual slot `+0x100` dispatch, then `f_700181a678` with 0xb | I |
| `0x7001119f14` | virtual slot `+0x100` dispatch, then `f_700181a678` with 0xb | I |
| `0x7001119fa8` | virtual slot `+0x100` dispatch, then `f_700181a678` with 0xb | I |
| `0x700111a03c` | virtual slot `+0x100` dispatch, then `f_700181a678` with 0xb | I |
| `0x700111a0d0` | virtual slot `+0x100` dispatch, then `f_700181a678` with 0xb | I |
| `0x700111a160` | virtual slot `+0x100` dispatch, then `f_700181a678` with 0xb | I |
| `0x700111a1f8` | virtual slot `+0x100` dispatch, then `f_700181a678` with 0xb | I |
| `0x700111a290` | virtual slot `+0x100` dispatch, then `f_700181a678` with 0xb | I |
| `0x700111a324` | virtual slot `+0x100` dispatch, then `f_700181a678` with 0xb | I |
| `0x700111a3bc` | indexes `+0xda0` by `+0x21615c`, calls `f_7001868ff8` | I |
| `0x700111a414` | indexes `+0xda0` by `+0x21615c`, calls `f_7001868ff8` | I |
| `0x700111a46c` | indexes `+0xda0` by `+0x21615c`, calls `f_7001868ff8` | I |
| `0x700111a4c4` | range-checks float at `+0x25d38` against 1.0f/-1.0f | I |
| `0x700111a52c` | range-checks float at `+0x25d38` against 1.0f/-1.0f | I |
| `0x700111a594` | returns dword at `+0x5b0` | I |
| `0x700111a5a8` | returns dword at `+0x215df4` | I |
| `0x700111a5d0` | queries `f_7001824b74`(4) and reads `+0x216584` | I |
| `0x700111a630` | forwards through `f_7000d1e7b8`/`f_7000d1ebb0` to `f_70014ade5c` | I |
| `0x700111a6e8` | forwards through `f_7000d1e7b8`/`f_7000d1ebb0` to `f_70014ade5c` | I |
| `0x700111a7a0` | forwards through `f_7000d1e7b8`/`f_7000d1ebb0` to `f_70014ade5c` | I |
| `0x700111a858` | forwards through `f_7000d1e7b8`/`f_7000d1ebb0` to `f_70014ade5c` | I |
| `0x700111a910` | forwards through `f_7000d1e7b8`/`f_7000d1ebb0` to `f_70014ade5c` | I |
| `0x700111a9c8` | when `+0x1ae68` equals 4, returns dword at `+0x2e8` | I |
| `0x700111aa04` | when `+0x1ae68` equals 5, returns dword at `+0x2e8` | I |
| `0x700111aa40` | getter: calls `f_7000d1e7b8`, reads field `0x1ae68` under `+0x620` | I |
| `0x700111ab00` | getter: calls `f_7000d1e7b8`, reads field `0x1ae68` under `+0x620` | I |
| `0x700111abc0` | getter: calls `f_7000d1e7b8`, reads field `0x1ae68` under `+0x620` | I |
| `0x700111ac80` | getter: `f_7000d1e7b8` then `f_7000d6b234` at field `0x1b060` | I |
| `0x700111ad34` | getter: `f_7000d1e7b8` then `f_7000d6b208` at field `0x1b068` | I |
| `0x700111ade8` | getter: `f_7000d1e7b8` then `f_70014adea0` at field `0x1ae68` | I |
| `0x700111aeb0` | getter: `f_7000d1e7b8` then `f_70014adea0` at field `0x1ae68` | I |
| `0x700111af78` | getter: `f_7000d1e7b8` then `f_70014adea0` at field `0x1ae68` | I |
| `0x700111b040` | virtual getter: calls slot `+0x58` of object `+0x6b8` with arg 1 | I |
| `0x700111b08c` | returns low byte of `f_700043e63c` result | I |
| `0x700111b0c4` | returns bit 0 of `f_70000aa6c0` result | I |
| `0x700111b0ec` | reads 32-bit global field at `+0x261ec` | I |
| `0x700111b10c` | gets view via `f_7000d1cd78`, reads `+0x120`, null-guards `+0xc00` | I |
| `0x700111b188` | gets view via `f_7000d1cd98`, reads `+0x120`, null-guards `+0xc00` | I |
| `0x700111b204` | checks field `+0xe58` equals 7 on `f_70008e0510` object | I |
| `0x700111b2a4` | checks field `+0xe58` equals 7 on `f_70008e0510` object | I |
| `0x700111b330` | checks field `+0xe58` equals 7 on `f_70008e0510` object | I |
| `0x700111b3bc` | checks `+0xe58` equals 7 then stores derived value | I |
| `0x700111b488` | zeroes output then checks `+0xe58` equals 7 | I |
| `0x700111b524` | zeroes output, checks `+0xe58` equals 9 | I |
| `0x700111b5c4` | zeroes output, checks `+0xe58` equals 9 | I |
| `0x700111b668` | zeroes output, checks `+0xe58` equals 9 | I |
| `0x700111b708` | zeroes output, checks `+0xe58` equals 9 | I |
| `0x700111b7ac` | checks `+0xe58` equals 9 then 24 further ops | I |
| `0x700111b844` | zeroes output, checks `+0xe58` equals 9 | I |
| `0x700111b8e4` | checks `+0xe58` equals 9 then stores `0xfe` sentinel twice | I |
| `0x700111b9bc` | reads global `+0x1ae18`, returns 3 when increment hits zero | I |
| `0x700111ba24` | reads global `+0x1ae28`, returns 2 when increment hits zero | I |
| `0x700111ba8c` | reads 32-bit global field at `+0x25df8` | I |
| `0x700111baac` | reads `+0x120` id, compares to 0, uses manager `+0xda0` | I |
| `0x700111bb68` | reads `+0x120` id, compares to 0, uses manager `+0xda0` | I |
| `0x700111bc24` | tests bit 0 of `f_700181c784` on manager `+0xda0` | I |
| `0x700111bcec` | tests bit 0 of `f_700181c784` on manager `+0xda0` | I |
| `0x700111bdb4` | looks up `+0x998` table entry and reads `+0x50` | I |
| `0x700111be3c` | two lookups on manager `+0xda0`, reads entry `+0xc` | I |
| `0x700111becc` | checks field `+0x58` of object at `+0x1e8` equals 1 | I |
| `0x700111bef0` | loads pointer `+0x1b0a8`, returns 0xa when null | I |
| `0x700111bfb4` | looks up object 1 via `f_7000205b74` then `+0x998` table | I |
| `0x700111c008` | queries manager `+0xda0` via `f_700181cac4` then tests bit | I |
| `0x700111c088` | compares global `+0x25dfc` against 0.25f | I |
| `0x700111c100` | compares global `+0x25dfc` against 0.25f | I |
| `0x700111c178` | tests bit from `f_70002ed788`, else `f_70002ed76c` | I |
| `0x700111c1c8` | queries counter at `+0x100d88`, keeps value when 1 to 5 | I |
| `0x700111c204` | resets counter at `+0x100d88` via `f_7001269c04` | I |
| `0x700111c234` | checks field `+0x478` equals 23 | I |
| `0x700111c250` | reads `+0x1ae68`, range-tests it, tails `f_700021e1ac` | I |
| `0x700111c294` | reads global `+0x2632c` through `+0x460`, calls `f_7000e59908` | I |
| `0x700111c2dc` | reads `+0x2632c`, calls helper when non-zero | I |
| `0x700111c33c` | returns 32-bit field at `+0x2632c` | I |
| `0x700111c35c` | checks global `+0x2632c` for 5 and value above 3 | I |
| `0x700111c398` | checks global `+0x2632c` for `0x39` and `0x13` | I |
| `0x700111c3d4` | reads global `+0x262fc`, maps via `f_700184aca0` | I |
| `0x700111c4a8` | reads global `+0x26300`, maps via `f_700184aca0` | I |
| `0x700111c57c` | reads global `+0x2630c`, builds text via `f_700066c9d0` | I |
| `0x700111c6f4` | reads `+0x2630c`, formats via `f_700028f77c` | I |
| `0x700111c844` | increments global `+0x262fc` then compares | I |
| `0x700111c8c0` | reads `+0x262fc` through `+0x460`, calls `f_700184aca0` | I |
| `0x700111c988` | reads byte `+0xc0` of object at `+0x728` | I |
| `0x700111c9a0` | large builder: `f_700183f6e4` and `f_700183e8e0`, 125 ops | I |
| `0x700111cbd8` | reads field `+0x20` of object `+0x818` then adds 1 | I |
| `0x700111cc20` | returns 32-bit field at `+0x262c8` | I |
| `0x700111cc40` | reads pointer `+0x26584` and processes via `f_700181a6bc` | I |
| `0x700111ccfc` | checks `+0x90` of object `+0x728`, calls `f_700021f098` | I |
| `0x700111cd50` | checks `+0x90` of `+0x728` then tails `f_700021f0d8` | I |
| `0x700111cda0` | reads `+0x120`, manager `+0xda0` entry `+0xc`, calls `f_70001ea600` | I |
| `0x700111ce70` | tests sign bit of global `+0x26168` | I |
| `0x700111cf2c` | returns whether global `+0x262b8` is above zero | I |
| `0x700111cf58` | returns whether global `+0x262b4` is above zero | I |
| `0x700111cf84` | reads `+0x9e0` index then `f_700181c7f8` lookup | I |
| `0x700111d020` | reads `+0x9e0` index, calls `f_70006b7f54` | I |
| `0x700111d0c0` | builds UI element via `f_700183e8e0` with format `0x54` | I |
| `0x700111d25c` | builds UI element via `f_700183e8e0` with format `0x28` | I |
| `0x700111d400` | returns low 16 bits of `f_70006d69e0` result | I |
| `0x700111d428` | reads `+0x320` of object at `+0xad0` then `+0xc0` | I |
| `0x700111d444` | returns 32-bit field at `+0x26338` | I |
| `0x700111d464` | reads 16-bit field at `+0x4a` | I |
| `0x700111d484` | tests bit 0 of 64-bit global `+0x2658c` | I |
| `0x700111d4a8` | checks field `+0x20` equals 3 of object `+0x688` | I |
| `0x700111d56c` | checks field `+0x20` equals 3 of object `+0x688` | I |
| `0x700111d630` | large query: `f_7001824b74`(`0x13`), stores `0xfe` sentinel | I |
| `0x700111d85c` | checks pointer `+0x1b0a8` through `+0x460` after `f_70004276e0` | I |
| `0x700111d8bc` | checks pointer `+0x1b0a8` through `+0x460` after `f_7000427530` | I |
| `0x700111d91c` | tests `f_7000426d40` then `f_7000428250` bit | I |
| `0x700111d968` | combines `f_7000426d40` with `f_7000428430` and `+0x1b0a8` | I |
| `0x700111da50` | tests `f_7000426d40` then `f_70004285a0` bit | I |
| `0x700111dab4` | large builder using `+0x1b0b0` field and `f_700183e8e0` | I |
| `0x700111ddb4` | reads pointer `+0x1b0b0`, calls `f_700183f6e4` | I |
| `0x700111dec0` | query `f_7001824b74`(`0x13`) then `f_70001db950` lookup | I |
| `0x700111dff0` | query `f_7001824b74`(`0x13`) then `f_70001db950` lookup | I |
| `0x700111e114` | checks mode 4 from `f_7001824b74`(`0x13`) then builds | I |
| `0x700111e200` | mode-4 query then `f_70001db950` object lookup | I |
| `0x700111e310` | mode-4 query then `f_70001db950` object lookup | I |
| `0x700111e430` | mode-4 query then `f_70001db950` object lookup | I |
| `0x700111e550` | mode-4 query then `f_70001db950` object lookup | I |
| `0x700111e670` | mode-4 query then `f_70001db950` object lookup | I |
| `0x700111e790` | mode query `f_7001824b74`(`0x13`) then `f_70001db950` lookup | I |
| `0x700111e8a0` | mode 4 check then `+0x1b0a8` pointer via `f_700183ab7c` | I |
| `0x700111e940` | when mode is 4 calls `f_7000428000` | I |
| `0x700111e980` | switches on global `+0x262f4` through a jump table | I |
| `0x700111e9c0` | conditional large builder gated by `f_70000a7fb0` | I |
| `0x700111ec64` | large query: `f_7001824b74` plus `+0xda0` manager lookups | I |
| `0x700111ee7c` | mode 4 check then reads global `+0x26410` | I |
| `0x700111eed0` | builds UI from `+0x1b0a8` content via `f_700183f6e4` | I |
| `0x700111f050` | mode query then `f_70018263f8` and `f_70006ec4d8` lookups | I |
| `0x700111f188` | builds UI list via `f_700183f6e4` with `+0x1b0a8` data | I |
| `0x700111f2c0` | mode 4 then `+0x1b0a8` pointer, calls `f_700045ee18` | I |
| `0x700111f388` | mode 4 then `+0x1b0a8` pointer, calls `f_700045ee18` | I |
| `0x700111f4b4` | mode 4 then `+0x1b0a8` pointer, calls `f_700045ee18` | I |
| `0x700111f57c` | mode 4 then `+0x1b0a8` pointer, calls `f_700045ee18` | I |
| `0x700111f644` | reads `+0x32c` of object at `+0xad0` then `+0xc0` | I |
| `0x700111f660` | mode query then `f_70001db950` with `+0x120` id | I |
| `0x700111f770` | reads `+0x120` view id then `f_70001db950` lookup | I |
| `0x700111f830` | reads `+0x120` view id then `f_70001db950` lookup | I |
| `0x700111f8f0` | reads `+0x120` view id then `f_70001db950` lookup, 37 ops | I |
| `0x700111f9c0` | reads `+0x120` view id then `f_70001db950` lookup, 35 ops | I |
| `0x700111fa90` | reads `+0x120` view id then `f_70001db950` lookup, 34 ops | I |
| `0x700111fb60` | reads `+0x120` view id then `f_70001db950` lookup, 35 ops | I |
| `0x700111fc20` | reads `+0x120` view id then `f_70001db950` lookup, 33 ops | I |
| `0x700111fce0` | reads `+0x120` view id then `f_70001db950` lookup, 33 ops | I |
| `0x700111fda0` | reads `+0x120` view id then `f_70001db950` lookup, 31 ops | I |
| `0x700111fe60` | reads `+0x120` view id then `f_70001db950` lookup, 29 ops | I |
| `0x700111ff10` | reads `+0x120` view id then `f_70001db950` lookup, 36 ops | I |
| `0x700111ffe0` | reads `+0x120` view id then `f_70001db950` lookup, 32 ops | I |
| `0x70011200a0` | reads `+0x120` view id then `f_70001db950` lookup, 40 ops | I |
| `0x7001120180` | reads `+0x120` view id then `f_70001db950` lookup, 40 ops | I |
| `0x7001120260` | reads `+0x120` view id, 47 further ops without `f_70001e23d8` | I |
| `0x7001120360` | reads `+0x120` view id, 39 further ops without `f_70001e23d8` | I |
| `0x7001120440` | reads `+0x120` view id, 34 further ops without `f_70001e23d8` | I |
| `0x7001120500` | reads `+0x120` view id then `f_70001db950` lookup, 36 ops | I |
| `0x70011205d0` | reads `+0x120` view id then `f_70001db950` lookup, 33 ops | I |
| `0x7001120690` | reads `+0x120` view id, 47 further ops without `f_70001e23d8` | I |
| `0x7001120790` | reads `+0x120` view id then `f_70001db950` lookup, 37 ops | I |
| `0x7001120860` | reads `+0x120` view id then `f_70001db950` lookup, 34 ops | I |
| `0x7001120920` | reads `+0x120` view id then `f_70001db950` lookup, 34 ops | I |
| `0x70011209f0` | reads `+0x120` view id then `f_70001db950` lookup, 28 ops | I |
| `0x7001120aa0` | reads `+0x120` view id then `f_70001db950` lookup, 38 ops | I |
| `0x7001120b70` | reads `+0x120` view id then `f_70001db950` lookup, 33 ops | I |
| `0x7001120c30` | reads `+0x120` view id, 30 further ops without `f_70001e23d8` | I |
| `0x7001120cf0` | reads `+0x120` view id, 30 further ops without `f_70001e23d8` | I |
| `0x7001120db0` | reads `+0x120` view id then `f_70001db950` lookup, 33 ops | I |
| `0x7001120e70` | reads `+0x120` view id then `f_70001db950` lookup, 34 ops | I |
| `0x7001120f40` | reads `+0x120` view id then `f_70001db950` lookup, 35 ops | I |
| `0x7001121010` | reads `+0x120` view id then `f_70001db950` lookup, 40 ops | I |
| `0x70011210f0` | reads `+0x120` view id then `f_70001db950` lookup, 40 ops | I |
| `0x70011211d0` | reads `+0x120` view id then `f_70001db950` lookup, 38 ops | I |
| `0x70011212a4` | queries `f_7000edea18`(1) then `+0x998` UI object | I |
| `0x700112130c` | queries `f_7000edea18`(0) then `+0x998` UI object | I |
| `0x7001121374` | reads byte `+0xa2` of object at `+0x1b0b0` | I |
| `0x700112147c` | checks object `+0xfd0` then reads byte `+0x1d` | I |
| `0x70011214d4` | queries key `0x78` via `f_70018688e4`, compares 3 | I |
| `0x7001121524` | queries key `0x79` via `f_70018688e4` and tests result | I |
| `0x7001121570` | queries key `0x7a` via `f_70018688e4`, compares 3 | I |
| `0x70011215c4` | calls `f_70003bf5dc` when `+0x78` of `+0x128` is set | I |
| `0x7001121604` | checks flag `+0x125` on both `+0x120` views | I |
| `0x70011216d0` | twice `f_7000d1cd98` then `f_70001db950` lookup | I |
| `0x70011217e4` | reads `+0x125` flag, falls back to `f_7000d1cd78` view | I |
| `0x7001121850` | checks `+0x125` flags then formats via `f_700066c9d0` | I |
| `0x7001121904` | checks `+0x125` flag then `f_700181c83c` lookup | I |
| `0x70011219d0` | loads pointer `+0x1b0b0` and calls `f_700066c9d0` | I |
| `0x7001121a44` | tests flag `0xc9` via `f_7000e60090` | I |
| `0x7001121a80` | tests flag `0xca` via `f_7000e60090` | I |
| `0x7001121abc` | tests flag `0xcb` via `f_7000e60090` | I |
| `0x7001121af8` | tests flag `0xcc` via `f_7000e60090` | I |
| `0x7001121b34` | tests flag `0xcd` via `f_7000e60090` | I |
| `0x7001121b70` | formats names via `f_70007703f0` after `+0x120` then `+0x998` | I |
| `0x7001121ebc` | formats names via `f_70007703f0` after `+0x120` then `+0x998` | I |
| `0x7001122208` | formats names via `f_70007703f0` after `+0x120` then `+0x998` | I |
| `0x7001122554` | formats names via `f_70007703f0` after `+0x120` then `+0x998` | I |
| `0x70011228a0` | formats names via `f_70007703f0` after `+0x120` then `+0x998` | I |
| `0x7001122bec` | formats names via `f_70007703f0` after `+0x120` then `+0x998` | I |
| `0x7001122f38` | formats names via `f_70007703f0` after `+0x120` then `+0x998` | I |
| `0x7001123284` | formats names via `f_70007703f0` after `+0x120` then `+0x998` | I |
| `0x70011235d0` | formats names via `f_70007703f0` after `+0x120` then `+0x998` | I |
| `0x700112391c` | formats names via `f_70007703f0` after `+0x120` then `+0x998` | I |
| `0x7001123c68` | formats names via `f_70007703f0` after `+0x120` then `+0x998` | I |
| `0x7001123fb4` | formats names via `f_70007703f0` after `+0x120` then `+0x998` | I |
| `0x7001124300` | formats names via `f_70007703f0`, 248 lines, `+0x120` then `+0x998` | I |
| `0x7001124650` | writes `0x1e` then `f_7001862594` UI query with `+0xda0` | I |
| `0x7001124730` | writes 0xf then `f_7001862594` lookup with `f_700185be70` | I |
| `0x7001124830` | formats names via `f_70007703f0` after `+0x120` then `+0x998` | I |
| `0x7001124b7c` | formats names via `f_70007703f0` after `+0x120` then `+0x998` | I |
| `0x7001124ec8` | formats names via `f_70007703f0` using `f_7000d1cd78` view | I |
| `0x7001125214` | formats names via `f_70007703f0` using `f_7000d1cd78` view | I |
| `0x7001125560` | formats names via `f_70007703f0` using `f_7000d1cd78`, 248 lines | I |
| `0x70011258b0` | writes 0xf then `f_7001862710` lookup with `f_700185be70` | I |
| `0x70011259b0` | formats names via `f_70007703f0` using `f_7000d1cd78` view | I |
| `0x7001125cfc` | returns 32-bit field at `+0x26204` | I |
| `0x7001125d1c` | reads `+0x26204` count, returns `+0x8` field when at least 1 | I |
| `0x7001125d50` | returns 32-bit field at `+0x26200` | I |
| `0x7001125d70` | reads `+0x26200` count, returns `+0x8` field when at least 1 | I |
| `0x7001125da4` | tests bit 28 of 64-bit global `+0x2658c` | I |
| `0x7001125dc8` | tests bit 29 of 64-bit global `+0x26584` | I |
| `0x7001125dec` | tests flag `0xce` via `f_7000e60090` | I |
| `0x7001125e28` | mode 4 check then `f_700181cac4` query | I |
| `0x7001125ec4` | returns `+0x26340` value, or ~0 when it is at least 4 | I |
| `0x7001125ef4` | checks `+0x1ae9c` in 6 to 9 and bit of `+0x26584` | I |
| `0x7001125f30` | mode 4 check then `+0x1b0a8` pointer read | I |
| `0x7001125f9c` | reads `+0x1ae68` then maps via `f_700184aca0` | I |
| `0x700112604c` | checks object at `+0x698`, `f_7000a6d050` then `f_7000a6cda0` | I |
| `0x7001126094` | checks `+0x420` object field `+0xa0`, calls `f_7000f08f2c` | I |
| `0x70011260e4` | selects table pointer `0x980` or `0xa0c` by state at `+0x58` | I |
| `0x7001126168` | returns `f_7000e8fdb0` result for object at `+0xdb8`, else 0 | I |
| `0x70011261a4` | reads dword through pointer at `+0xab0` into out | I |
| `0x70011261bc` | walks list at `+0x6b8` from index 1 via `f_70000c4290` | I |
| `0x70011262a8` | duplicate list walk from `+0x6b8` using `x21` register variant | I |
| `0x7001126394` | reads bit 0 of flag `0xd1` via `f_7000e60090` | I |
| `0x70011263d0` | reads bit 0 of flag `0xd0` via `f_7000e60090` | I |
| `0x700112640c` | reads bit 0 of flag `0xcf` via `f_7000e60090` | I |
| `0x7001126448` | reads bit 0 of flag `0xd4` via `f_7000e60090` | I |
| `0x7001126484` | reads bit 0 of flag `0xd3` via `f_7000e60090` | I |
| `0x70011264c0` | reads bit 0 of flag `0xd2` via `f_7000e60090` | I |
| `0x7001126508` | gated lookup: `LD8[+0x125]` flags then `f_700181c8f8` path | I |
| `0x7001126600` | returns bit 38 of flags word at global`+0x2658c` | I |
| `0x7001126624` | resolves `+0xda0` record via `f_700181cac4` then `f_700181cbdc` | I |
| `0x70011266bc` | long resolve through `+0xda0` ending in `f_7001878d84` | I |
| `0x7001126a64` | if `f_7001824b74`(`0x13`)==4 picks entry via `f_70018450e8` | I |
| `0x7001126ad0` | same mode gate, resolves entry via `f_700181cbdc` | I |
| `0x7001126b5c` | tests `f_7000660b10` on id at `+0x6a0`, out 1 | I |
| `0x7001126b98` | tests `f_7000660b10` on id at `+0x788`, out 1 | I |
| `0x7001126bd4` | when id at `+0x6a0` fails predicate, reads fallback `+0x9e4` | I |
| `0x7001126c24` | returns field `+0x30` of object from `f_7000206094` | I |
| `0x7001126c70` | resolves `+0xda0` entry via `f_700181cbdc` else `f_700183f6e4` | I |
| `0x7001126d4c` | guards on `f_70000a7360` then reads `+0xe58` of `f_70008e0510` | I |
| `0x7001126db8` | same guard, reads dword `+0xe58` of `f_70008e0510` result | I |
| `0x7001126e24` | guarded read of `+0xe58` after `f_70000a7360` and `f_70008e0510` | I |
| `0x7001126e74` | guarded read of `+0xe58` after `f_70000a7360` and `f_70008e0510` | I |
| `0x7001126ec4` | resolves `+0xda0` record then converts via `f_7001843da0`/`f_700183bb94` | I |
| `0x7001126f20` | gated lookup on `LD8[+0x125]`, `f_700181c8f8` path variant | I |
| `0x700112701c` | tests predicate `f_7000660b10`(0), stores 1 or 0 | I |
| `0x7001127050` | tests predicate `f_7000660b10`(1), stores 1 or 0 | I |
| `0x7001127084` | queries object at `+0x128` via `f_7000d1f998` and `f_7000d1f9b0` | I |
| `0x70011270ec` | queries object at `+0x128` via `f_7000d1b870` then `f_7000d1f840` | I |
| `0x7001127148` | returns bit 9 of dword at global`+0x26018` | I |
| `0x7001127170` | reads counter at `+0x9e0` and scans with `f_70001e23d8` | I |
| `0x7001127238` | calls `f_7000e63120` with `+0xab8` pointer, count from `+0x20` | I |
| `0x70011272a0` | maps `f_700076ce78`()==6 to offset `x20-0x28` | I |
| `0x70011272f4` | switches on (arg-1) 1..4 via byte table `+0x8ee` | I |
| `0x7001127430` | clamps arg to 1..4 then calls `f_7000e533e0` on `+0xab0` | I |
| `0x7001127478` | switch (arg-1) 0..3 through byte table `+0x8f2` | I |
| `0x7001127548` | large switch on (arg-1) 0..3 dispatching per-case getters | I |
| `0x7001127a88` | compares count `+0x20` with `0x10` and index `+0x8` | I |
| `0x7001127ac8` | tests float at global`+0x25e00` against zero, selects value | I |
| `0x7001127b40` | returns `f_7001824b74`(4) as an integer | I |
| `0x7001127b68` | looks up `+0xda0` entry, calls `f_7001862594` at `+0x3b8` arg `0x1f` | I |
| `0x7001127bb0` | looks up `+0xda0` entry, calls `f_7001862594` at `+0x3b8` arg `0x31` | I |
| `0x7001127bf8` | gets `+0xda0` record with flag 1, then `f_7000771b10` | I |
| `0x7001127c4c` | gets `+0xda0` record with flag 0, then `f_7000771b10` | I |
| `0x7001127ca0` | gets `+0xda0` record with flag 1, then `f_7000771b10` | I |
| `0x7001127cf4` | gets `+0xda0` record with flag 0, then `f_7000771b10` | I |
| `0x7001127d48` | gets `+0xda0` record with flag 1, then `f_7000771b10` | I |
| `0x7001127d9c` | gets `+0xda0` record with flag 0, then `f_7000771b10` | I |
| `0x7001127df0` | gets `+0xda0` record with flag 1, then `f_7000771b10` | I |
| `0x7001127e44` | gets `+0xda0` record with flag 0, then `f_7000771b10` | I |
| `0x7001127e98` | gets `+0xda0` record with flag 1, then `f_7000771b10` | I |
| `0x7001127eec` | gets `+0xda0` record with flag 0, then `f_7000771b10` | I |
| `0x7001127f40` | gets `+0xda0` record with flag 1, then `f_7000771b10` | I |
| `0x7001127f94` | gets `+0xda0` record with flag 0, then `f_7000771b10` | I |
| `0x7001127fe8` | reads dword at `+0x1ae80` minus 1, then `f_700017dc0c` | I |
| `0x7001128078` | returns bit 39 of flags word at global`+0x2658c` | I |
| `0x700112809c` | returns bit 40 of flags word at global`+0x2658c` | I |
| `0x70011280c0` | returns bit 41 of flags word at global`+0x2658c` | I |
| `0x70011280e4` | returns dword field at global`+0x1b00c` | I |
| `0x7001128104` | returns dword field at global`+0x1b01c` | I |
| `0x7001128124` | returns dword field at global`+0x1b020` | I |
| `0x7001128144` | gets sub-object via `f_70016703f0`, indexes with `f_700165c708` | I |
| `0x70011281e4` | returns dword field at global`+0x25e08` | I |
| `0x7001128204` | returns dword field at global`+0x1b038` | I |
| `0x7001128224` | returns dword field at global`+0x1b024` | I |
| `0x7001128244` | returns dword field at global`+0x1b02c` | I |
| `0x7001128264` | resolves `+0xda0` entry, reads pointer `+0x420`, calls `f_7000e631c0` | I |
| `0x70011282cc` | combines `f_70000aa3f0` with `f_70000aa540` bit, picks 1 or base | I |
| `0x7001128320` | returns dword field at global`+0x25e18` | I |
| `0x7001128340` | looks up `+0xda0` by id at `+0x788`, then `f_700185dcb0` | I |
| `0x70011283ac` | looks up `+0xda0` by id at `+0x6a0`, then `f_700185dcb0` | I |
| `0x7001128418` | resolves `+0xda0` record then converts via `f_7001843da0`/`f_700183bb94` | I |
| `0x7001128470` | resolves `+0xda0` record then converts via `f_7001843da0`/`f_700183bb94` | I |
| `0x70011284c8` | resolves `+0xda0` record then converts via `f_7001843da0`/`f_700183bb94` | I |
| `0x7001128520` | resolves `+0xda0` record then converts via `f_7001843da0`/`f_700183bb94` | I |
| `0x7001128578` | resolves `+0xda0` record then converts via `f_7001843da0`/`f_700183bb94` | I |
| `0x70011285d0` | resolves `+0xda0` record then converts via `f_7001843da0`/`f_700183bb94` | I |
| `0x7001128628` | uses dword at `+0x1ae80` then `f_7000d1e7b8`/`f_7001085ac4` | I |
| `0x70011286f0` | returns dword field at global`+0x262e8` | I |
| `0x7001128710` | virtual call via vtable`+0xc8` on `+0x798` object, then `f_700109a978` | I |
| `0x7001128770` | if `f_7001824b74`(`0x13`)==4, calls `f_7000428834` | I |
| `0x70011287b4` | returns low bit of byte at global`+0x26593` | I |
| `0x70011287d8` | returns bit 57 of flags word at global`+0x2658c` | I |
| `0x70011287fc` | returns bit 58 of flags word at global`+0x2658c` | I |
| `0x7001128820` | returns dword field at global`+0x1b034` | I |
| `0x7001128840` | if dword at `0x2632c` nonzero, returns dword at `0x26328` | I |
| `0x7001128870` | reads id at global`+0x26310`, scans matches via `f_7000205b74` | I |
| `0x70011289e8` | same id scan adding `f_7000d1cd98` and `f_700028f77c` | I |
| `0x7001128b38` | reads counter at `+0x26300` plus one, guards `f_7000d1cd78` | I |
| `0x7001128bb4` | reads dword at `0x26300` of `+0x460` object, `f_700184aca0` | I |
| `0x7001128c84` | returns low bit of `f_70000b49e0` result | I |
| `0x7001128cac` | tests `f_70006d69a0` on argument dword, stores bit | I |
| `0x7001128cd8` | reads byte `+0x47` of `+0xda0` entry, then flag test | I |
| `0x7001128d34` | reads byte `+0x48` of `+0xda0` entry, then flag test | I |
| `0x7001128d90` | returns 1 when `f_7001824b74`(4) is at most half of `+0x20` | I |
| `0x7001128dd0` | copies a vector element with operator new/memcpy, tails onward | C |
| `0x7001128eec` | copies next vector element with operator new/memcpy, tails onward | C |
| `0x7001129008` | copies next vector element with operator new/memcpy, tails onward | C |
| `0x7001129124` | copies next vector element with operator new/memcpy, tails onward | C |
| `0x7001129240` | copies next vector element with operator new/memcpy, tails onward | C |
| `0x700112935c` | copies next vector element with operator new/memcpy, tails onward | C |
| `0x7001129494` | copies next vector element with operator new/memcpy, tails onward | C |
| `0x70011295cc` | copies next vector element with operator new/memcpy, tails onward | C |
| `0x7001129704` | copies next vector element with operator new/memcpy, tails onward | C |
| `0x700112983c` | last unrolled copy in chain, frees and tails to `f_7001129e4c` | C |
| `0x7001129e4c` | mode-gated (==4) flag field read, then `f_70006b8860` | I |
| `0x7001129eb0` | mode-gated (==4) flag field read, then `f_70006b8860` | I |
| `0x7001129f14` | looks up `+0xda0` by id at `+0x2615c`, then `f_70018450e8` | I |
| `0x7001129f84` | resolves `+0xda0` record via `f_700181cbdc` then `f_70018450e8` | I |
| `0x7001129fd8` | mode-gated (==1) lookup via `f_700181cac4` and `f_700183aab0` | I |
| `0x700112a110` | looks up `+0x6a0` id, low byte of `f_70007681e8`(`+0xc`) | I |
| `0x700112a154` | looks up `+0x788` id, low byte of `f_70007681e8`(`+0xc`) | I |
| `0x700112a198` | looks up `+0x6a0` id, returns `f_7000770c2c`(`+0xc`) | I |
| `0x700112a1d8` | looks up `+0x788` id, returns `f_7000770c2c`(`+0xc`) | I |
| `0x700112a220` | resolves `+0xda0` record, builds result via `f_700184b6e0`/`f_700184bf70` | I |
| `0x700112a400` | gets handle via `f_7001678648`, checks index `+0x8`, reads `+0x460` | I |
| `0x700112a46c` | indexes dword table at `0x267e0` by value at `0x263bc` | I |
| `0x700112a4a8` | returns `f_70000a9f50`(id at `+0x788`, 0) | I |
| `0x700112a4dc` | returns `f_70000a9f50`(id at `+0x6a0`, 0) | I |
| `0x700112a510` | resolves `+0xda0` and counter at `0x25ea0`, iterates `f_70001e23d8` | I |
| `0x700112a664` | if sign bit of dword at `0x25ebc` clear, calls `f_7000edda00` | I |
| `0x700112a6c0` | resolves `+0xda0` record and iterates with `f_70001e23d8` | I |
| `0x700112a7f4` | maps value at `0x25ed4` in 1..38 through table `0x268f4` | I |
| `0x700112a848` | maps value at `0x25ed8` in 1..38 through table `0x268f8` | I |
| `0x700112a89c` | maps value at `0x25edc` in 1..38 through table `0x268fc` | I |
| `0x700112a8f0` | maps value at `0x25ee0` in 1..38 through table `0x26900` | I |
| `0x700112a944` | maps value at `0x25ee4` in 1..38 through table `0x26904` | I |
| `0x700112a998` | maps value at `0x25ee8` in 1..38 through table `0x26908` | I |
| `0x700112a9ec` | maps value at `0x25ed4` in 1..10 to code, default 3 | I |
| `0x700112aa4c` | maps value at `0x25ed8` in 1..10 to code, default 3 | I |
| `0x700112aaac` | maps value at `0x25edc` in 1..10 to code, default 3 | I |
| `0x700112ab0c` | maps value at `0x25ee0` in 1..10 to code, default 3 | I |
| `0x700112ab6c` | maps value at `0x25ee4` in 1..10 to code, default 3 | I |
| `0x700112abcc` | maps value at `0x25ee8` in 1..10 to code, default 3 | I |
| `0x700112ac2c` | returns bit 60 of flags word at global`+0x2658c` | I |
| `0x700112ac50` | returns dword field at global`+0x263c0` | I |
| `0x700112ac70` | returns dword field at global`+0x263c4` | I |
| `0x700112ac90` | returns dword field at global`+0x263c8` | I |
| `0x700112acb0` | resolves `+0xda0` entry, compares predicates `f_700185bc80`/`f_700185bf60` | I |
| `0x700112adb0` | returns bit 42 of flags word at global`+0x2658c` | I |
| `0x700112add4` | returns bit 45 of flags word at global`+0x2658c` | I |
| `0x700112adf8` | returns low bit of word at global`+0x26592` | I |
| `0x700112ae1c` | returns bit 43 of flags word at global`+0x2658c` | I |
| `0x700112ae40` | returns bit 46 of flags word at global`+0x2658c` | I |
| `0x700112ae64` | returns bit 49 of flags word at global`+0x2658c` | I |
| `0x700112ae88` | returns bit 44 of flags word at global`+0x2658c` | I |
| `0x700112aeac` | returns bit 47 of flags word at global`+0x2658c` | I |
| `0x700112aed0` | returns bit 50 of flags word at global`+0x2658c` | I |
| `0x700112aef4` | returns dword field at global`+0x1b03c` | I |
| `0x700112af14` | returns dword field at global`+0x1b040` | I |
| `0x700112af34` | returns dword field at global`+0x1b044` | I |
| `0x700112af60` | returns dword field at global`+0x25e0c` | I |
| `0x700112af80` | returns dword field at global`+0x25e10` | I |
| `0x700112afa0` | returns dword field at global`+0x25e14` | I |
| `0x700112afc0` | returns dword field at global`+0x1b010` | I |
| `0x700112afe0` | returns dword field at global`+0x1b014` | I |
| `0x700112b000` | returns dword field at global`+0x1b018` | I |
| `0x700112b020` | mode dword `0x2632c`==11 then returns value if at most 2 | I |
| `0x700112b05c` | mode dword `0x2632c`==12 then returns value if at most 2 | I |
| `0x700112b098` | mode dword `0x2632c`==13 then returns 0 | I |
| `0x700112b0d4` | mode dword `0x2632c`==14 then returns 0 | I |
| `0x700112b110` | mode dword `0x2632c`==15 then returns 0 | I |
| `0x700112b14c` | mode dword `0x2632c`==16 then returns 0 | I |
| `0x700112b188` | resolves `+0xda0` entry then reads `+0xab8` via `f_7000e63280` | I |
| `0x700112b1e0` | returns dword field at global`+0x1b028` | I |
| `0x700112b200` | returns dword field at global`+0x1b030` | I |
| `0x700112b220` | formats two strings, result via `f_7000f19140` and `f_7000f19538` | C |
| `0x700112b2c0` | returns bit 61 of flags word at global`+0x2658c` | I |
| `0x700112b2e4` | mode dword `0x2632c`==20 then returns value 0..10 | I |
| `0x700112b320` | mode-gated (==1) lookup then `f_70006b3c50` and `f_7000edd1b0` | I |
| `0x700112b424` | returns whether byte `+0x45d` of `f_7000ffa310` object set | I |
| `0x700112b48c` | checks byte `+0x58` of `+0x798` object, then `f_700181a81c`/`f_700065c088` | I |
| `0x700112b51c` | clamps arg at `0x13`, resolves `+0xda0` via `f_700183bb44` | I |
| `0x700112b670` | resolves `+0xda0` record and iterates with `f_70001e23d8` | I |
| `0x700112b760` | mode-gated (==4) builder using `f_700185bf90` and `f_700183e8e0` | I |
| `0x700112b960` | mode-gated (==4) builder using `f_700185bf80` and `f_700183e8e0` | I |
| `0x700112bb60` | compares float through `+0xab0` pointer with constant 0.796875 | I |
| `0x700112bbec` | returns dword field at global`+0x262a8` | I |
| `0x700112bc0c` | looks up `+0x6a0` id, scans table in global`+0x620` for value 1 | I |
| `0x700112bdb8` | looks up `+0x6a0` id, scans table in global`+0x620` for value 1 | I |
| `0x700112bf64` | resolves `+0x6a0` id and searches the id table for a match | I |
| `0x700112c070` | resolves `+0x6a0` id and searches the id table for a match | I |
| `0x700112c17c` | resolves `+0x6a0` id and searches the id table for a match | I |
| `0x700112c288` | resolves `+0x6a0` id and searches the id table for a match | I |
| `0x700112c394` | switch (arg-1) 0..4 via byte table `+0x940`, counter `+0x9e0` | I |
| `0x700112c544` | switch (arg-1) 0..4 via byte table `+0x945`, counter `+0x9e0` | I |
| `0x700112c6e4` | returns dword field at global`+0x262ac` | I |
| `0x700112c704` | resolves `+0xda0` entry then calls `f_7000ed6870` on `f_7000ed2780` | I |
| `0x700112c7a8` | resolves `+0xda0` entry then calls `f_7000ed6870` on `f_7000ed2780` | I |
| `0x700112c858` | compares counts `+0x300`/`+0x310` of `f_70016703f0` object, then `f_7001657330` | I |
| `0x700112c98c` | iterates `+0x6b8` entries (count `+0x18`) via `f_70000c4290` | I |
| `0x700112ca9c` | calls `f_7000e50248` on `+0x88` object, returns out`+0x1c` | I |
| `0x700112caf0` | calls `f_7000e50248` on `+0x88` object, returns out`+0x18` | I |
| `0x700112cb40` | calls `f_7000e50248` on `+0x88` object, returns out`-0x4` | I |
| `0x700112cb90` | compares dword at `+0x478` with 3, returns 1 or 0 | I |
| `0x700112cbac` | compares count `+0x20` with dword at `0x2640c`, returns 1 or 0 | I |
| `0x700112cbe4` | indexes dword table at `0x26970` by value at `0x25eb4` | I |
| `0x700112cc20` | reads floats at `0x25d68` and `0x25d6c`, stores greater-than flag | I |
| `0x700112cc70` | reads floats at `0x25d4c` and stores less-or-equal flag | I |
| `0x700112ccbc` | calls `f_7001a42fa8` and stores its low bit | I |
| `0x700112cce4` | compares field `+0x1c4` against `0x2750` via `f_70008dc780` | I |
| `0x700112cd30` | queries `f_70008dc780` and tests field `+0x1c0` against `0x27e0` | I |
| `0x700112ced8` | returns comparison of field `+0x1c4` with `0x2750` | I |
| `0x700112cf24` | computes 4 minus field `+0x48` when not above four | I |
| `0x700112cf54` | calls `f_7001a42fb0` and stores its low bit | I |
| `0x700112cf7c` | reads global 32-bit field at `+0x261d8` | I |
| `0x700112cf9c` | bails when `+0x460` sub-object at `+0x1b0b0` is null | I |
| `0x700112d05c` | reads byte `+0x45e` of `f_7000ffa310` result, else zero | I |
| `0x700112d0a0` | branches on `f_7001824b74`(`0x13`) result, gathers fields | I |
| `0x700112d288` | compares global counter at `0x2630c` plus one | I |
| `0x700112d2f0` | walks `[x9+0x6b8]` list, reads count `+0x18`, calls `f_70000c4290` | I |
| `0x700112d428` | reads fields at global`+0x2557c`, calls `f_7000d20e28` | I |
| `0x700112d540` | large helper over `+0x788` object, calls `f_7001849974` | I |
| `0x700112d73c` | tests field `+0x1c4` against `0x2743` | I |
| `0x700112d788` | returns comparison of field `+0x1c4` with `0x2743` | I |
| `0x700112d7d4` | tests field `+0x1c0` against `0x27f2` | I |
| `0x700112d84c` | subtracts floats at global`+0x25e00` and `+0x25de8` | I |
| `0x700112d874` | reads `+0x1b0b0` sub-object, calls `f_700184b3a0` | I |
| `0x700112d96c` | compares pair at [x`+0x6b8`]`+0x8`, calls `f_7000ed2780` | I |
| `0x700112d9d0` | reads `+0xd0` field and `+0xab0` pointer, calls `f_700183eafc` | I |
| `0x700112da54` | reads `+0xd0` field and `+0xab0` pointer, forwards `f_70004ab140` | I |
| `0x700112dae8` | tests field `+0xc` of `f_7000ab7244` result against 3 | I |
| `0x700112db48` | returns field `+0x68` of object at `+0x818` | I |
| `0x700112db60` | returns whether truncated field `+0x50` is zero | I |
| `0x700112db84` | calls `f_7000d80adc` on sub-object `+0x60`, stores bool | I |
| `0x700112dbbc` | returns int at `+0x88` selected by sign of `+0x788` field | I |
| `0x700112dbec` | returns int at `+0x80` selected by sign of `+0x788` field | I |
| `0x700112dc1c` | returns field `+0x90` of object at `+0x818` | I |
| `0x700112dc34` | returns byte `+0x171` of object at `+0x818` | I |
| `0x700112dc50` | compares argument int with `0x13` then scans via `f_70001db950` | I |
| `0x700112dd40` | compares argument int with `0x13` then scans via `f_70001db950` | I |
| `0x700112de30` | compares argument int with `0x13` then scans via `f_70001e23d8` | I |
| `0x700112df10` | tests global record `+0x10` for id `0xdb` | I |
| `0x700112df4c` | looks up `+0xda0` table by id from `+0x6a0` | I |
| `0x700112dffc` | looks up `+0xda0` entry by `+0x6a0` id, calls `f_700184abb4` | I |
| `0x700112e0bc` | returns bit 0 of global 16-bit field `+0x265b0` | I |
| `0x700112e0e0` | branches on `+0x2641c` below 2, returns 16-bit `+0x265b0` | I |
| `0x700112e154` | queries list `+0x128` via `f_7000d1b870`, then `f_7000d1f840` | I |
| `0x700112e1a8` | checks pointer `+0xfd0` and calls `f_7000a6d050` | I |
| `0x700112e200` | reads `+0x460` sub-object at `+0x1b0b0`, calls `f_70006aba54` | I |
| `0x700112e24c` | looks up `+0xda0` map via `f_700181cac4`, then `f_70006aba54` | I |
| `0x700112e298` | looks up `+0xda0` map via `f_700181cbdc`, then `f_70006aba54` | I |
| `0x700112e2e4` | tests masked bits of global 64-bit field `+0x2658c` | I |
| `0x700112e330` | large helper over many fields calling `f_700183f6e4` | I |
| `0x700112e608` | large helper over many fields calling `f_700183e8e0` | I |
| `0x700112e8e4` | compares field `+0x30` minus one with 14, selects value | I |
| `0x700112e910` | large helper reading `+0x1b0b0`, calls `f_700183f6e4` | I |
| `0x700112eb04` | iterates `+0x1b0b0` with argument array, calls `f_700183eafc` | I |
| `0x700112ec24` | checks pointer `+0x698` and calls `f_7000a6d050` | I |
| `0x700112ec74` | multi-step query with `f_7000edd844` and `f_700185be70` | I |
| `0x700112ee1c` | calls `f_7000ed2780` then `f_7000edd844`, stores result | I |
| `0x700112ee44` | calls `f_700185be70`, stores result if at most one | I |
| `0x700112ee80` | branches on `f_7001824b74`(`0x13`) equals 4, calls `f_700185bf90` | I |
| `0x700112f080` | branches on `f_7001824b74`(`0x13`) equals 4, calls `f_700185bf80` | I |
| `0x700112f280` | gets sub-object `+0x1b0b0` then calls `f_70018450e8` | I |
| `0x700112f2d4` | checks `+0x1b0b0` sub-object state against 3, calls `f_70018450e8` | I |
| `0x700112f354` | converts `+0x1b0b0` sub-object via `f_70018263f8`, calls `f_700183f6e4` | I |
| `0x700112f4a0` | converts `+0x1b0b0` sub-object, calls `f_700183eafc` | I |
| `0x700112f5e4` | converts `+0x1b0b0` sub-object, calls `f_700183f6e4` and `f_7001824f80` | I |
| `0x700112f728` | calls `f_7001a42fc0` and stores its low bit | I |
| `0x700112f750` | calls `f_70000a8ef0`, then reads global `+0x262f8` | I |
| `0x700112f7a0` | branches on `f_7001824b74`(`0x13`) equals 4, calls `f_70000a8e40` | I |
| `0x700112f7ec` | branches on `f_7001824b74`(`0x13`) equals 4, calls `f_7000dcfcd4` | I |
| `0x700112f840` | checks byte `+0x58` of `+0xab0` object, calls `f_700185bf90` | I |
| `0x700112fa40` | checks byte `+0x58` of `+0xab0` object, calls `f_700185bf80` | I |
| `0x700112fc40` | checks byte `+0x58` of `+0x798` object, calls `f_700185bf90` | I |
| `0x700112fe30` | checks byte `+0x58` of `+0x798` object, calls `f_700185bf80` | I |
| `0x7001130020` | gets `+0x1b0b0`, calls `f_70000a9f50` after `f_700181c83c` | I |
| `0x70011300a0` | huge routine looping over entries calling `f_700185c230` | I |
| `0x7001130c44` | reads global 32-bit field at `+0x26190` | I |
| `0x7001130c64` | null-checks `+0x460` and `+0x1b0b0` then calls `f_70018450e8` | I |
| `0x7001130cbc` | reads 16-bit `+0x32` of `+0xda8` object, calls `f_7001812c90`(2) | I |
| `0x7001130d04` | reads 16-bit `+0x32` of `+0xda8` object, calls `f_7001812c90`(4) | I |
| `0x7001130d4c` | looks up table at `+0x998` by id `+0x120` | I |
| `0x7001130e44` | looks up id `+0x120`, calls `f_700184aca0` then `f_70006aba54` | I |
| `0x7001130eec` | compares global counter at `0x2630c` plus one | I |
| `0x7001130f50` | converts `+0x1b0b0` sub-object value, calls `f_700183f6e4` | I |
| `0x7001131028` | tests bit 2 of global `+0x26584` then range-checks `+0x1a000` | I |
| `0x700113106c` | checks byte `+0x58` of `+0x798` object, calls `f_700183eafc` | I |
| `0x70011310ec` | compares `f_700183eafc` result with zero | I |
| `0x7001131160` | compares global `+0x262a4` with static `+0x26abc` field `+0x20` | I |
| `0x7001131198` | large helper over `+0x1b0b0`, calls `f_70004ab140` | I |
| `0x70011316a0` | large helper reading `+0x1b0b0`, calls `f_700183f6e4` | I |
| `0x7001131a64` | compares global field `+0x25eb8` with 18, returns index | I |
| `0x7001131ac4` | gets `+0x1b0b0` and calls `f_70018450e8` | I |
| `0x7001131b1c` | tests global record `+0x10` for id `0xdc` | I |
| `0x7001131b58` | large helper calling `f_70006e4a40` and five sibling routines | I |
| `0x7001131da8` | iterates `+0x1b0b0` sub-object calling `f_70006e8350` family | I |
| `0x7001131e58` | large helper over `+0x460`/`+0x1b0b0`, calls `f_700183e8e0` | I |
| `0x700113220c` | iterates `+0x1b0b0` with argument array, calls `f_700183eafc` | I |
| `0x7001132320` | very large routine branching on `f_7001824b74`(`0x13`), calls `f_700185c230` | I |
| `0x7001132b38` | checks `+0x1b0b0` then calls `f_70006ed0a0` | I |
| `0x7001132bf4` | returns bit 54 of global 64-bit field `+0x2658c` | I |
| `0x7001132c18` | returns bit 55 of global 64-bit field `+0x2658c` | I |
| `0x7001132c3c` | reads `+0x1b0b0` pointer, calls `f_7000e97dbc`, checks `+0xdb8` | I |
| `0x7001132d88` | checks `+0x1b0b0` pointer then calls `f_7000e8fdd0` | I |
| `0x7001132e50` | calls `f_700065c1f0` on `+0x1b0b0`, then `f_700183aa1c` | I |
| `0x7001132efc` | reads `+0x1b0b0`, calls `f_700185be70` and `f_7001812610` | I |
| `0x7001132ff0` | branches on `f_7001824b74`(`0x13`), converts via `f_70018263f8` | I |
| `0x7001133140` | reads `+0x1b0b0` and field `+0x120`, calls `f_700183aa1c` | I |
| `0x7001133240` | builds list with `f_7000edd6c0` and frees it | C |
| `0x7001133370` | reads `+0x1b0b0` entry index, calls `f_7000759cd4` | I |
| `0x70011334d0` | checks `+0x1b0b0` then calls `f_7000edd6c0` | I |
| `0x7001133550` | very large helper building array via `f_7000ed83f0` and `f_7000205b74` | I |
| `0x7001133b38` | virtual call through vtable slot `+0xb0` on `+0x798` object | I |
| `0x7001133ba8` | looks up `+0x1b0b0` then calls `f_7000767580` | I |
| `0x7001133c0c` | looks up `+0x1b0b0` then calls `f_7000767580` | I |
| `0x7001133c74` | reads `+0x1b0b0`, calls `f_70006ed0a0` and `f_700075a4a0` | I |
| `0x7001133dac` | looks up `+0x1b0b0` then calls `f_7000768334` | I |
| `0x7001133e20` | computes via `f_700185be70` then calls `f_7000767844` | I |
| `0x7001133f38` | looks up `+0x1b0b0` then calls `f_70007679b4` | I |
| `0x7001133f98` | reads `+0x1b0b0`, calls `f_70007697c4` and `f_70007697a0` | I |
| `0x7001134050` | looks up `+0xda0` table, calls `f_7001860258` and `f_7001860324` | I |
| `0x700113411c` | converts `+0x1b0b0` value via `f_700183f6e4` and `f_700183eafc` | I |
| `0x7001134178` | converts `+0x1b0b0` value via `f_700183f6e4` and `f_700183e8e0` | I |
| `0x70011341d4` | tests `f_700185c230` result below 2 on `+0x1b0b0` | I |
| `0x7001134258` | reads `+0x1b0b0`, calls `f_7000e57048` | I |
| `0x7001134320` | large helper branching over `f_70006e2f54` and `f_70006e1d48` entries | I |
| `0x7001134910` | large helper iterating entries with `f_70006e1d48` and `f_70006e8900` | I |
| `0x7001134cd0` | reads `+0x1b0b0`, calls `f_7000767844` | I |
| `0x7001134d40` | computes index via `f_700185be70` then calls `f_7000767844` | I |
| `0x7001134e50` | looks up id `+0x120` and calls `f_700183aa1c` | I |
| `0x7001134f44` | virtual call through vtable slot `+0xb0` on `+0x798` object | I |
| `0x7001134fb4` | returns field `+0x94` of object at `+0x818` | I |
| `0x7001134fcc` | calls `f_70003fe200` and stores its low byte | I |
| `0x7001134ff4` | branches on `f_7001824b74`(`0x13`) equals 4, reads `+0xb0a8` | I |
| `0x700113506c` | reads `+0x1b0b0`, calls `f_70006e2e00` and `f_7000764a20` | I |
| `0x700113513c` | returns int element at `+0x26358` indexed by `+0x788` value | I |
| `0x700113516c` | returns int element at `+0x26350` indexed by `+0x788` value | I |
| `0x700113519c` | looks up `+0xda0` map, converts via `f_700183f6e4` | I |
| `0x70011351f4` | reads int from `+0x26358` array using `+0x788` index | I |
| `0x7001135224` | iterates `+0xda0` lookups comparing 16-bit `+0x98` ids | I |
| `0x7001135454` | looks up `0xffff` in `+0xda8` table, returns 16-bit `+0x32` | I |
| `0x70011354c0` | looks up id from `+0x6a0` in `+0xda0` map, calls `f_700185bc90` | I |
| `0x7001135624` | looks up `+0xda0` map via `f_700181cbdc`, converts value | I |
| `0x7001135680` | reads 16-bit `+0x32` of `+0xda8` object, calls `f_7000651f40` | I |
| `0x70011356e0` | looks up id `+0x6a0` in `+0xda0` map, calls `f_700185bc90` | I |
| `0x70011357f8` | looks up id, reads `+0xc` id, calls `f_7001862594` | I |
| `0x7001135870` | looks up id `+0x788` in `+0xda0` map, calls `f_700185bc90` | I |
| `0x7001135988` | looks up id, reads `+0xc` id, calls `f_7001862710` | I |
| `0x7001135a00` | builds list from `+0x6a0` id, calls `f_70007637a0` | I |
| `0x7001135c00` | builds list from `+0x788` id, calls `f_70007639d0` | I |
| `0x7001135df8` | branches on `f_7001824b74`(`0x13`) equals 4, calls `f_7000413e14` | I |
| `0x7001135e40` | large helper converting many fields calling `f_700183f6e4` | I |
| `0x7001136134` | branches on `f_7001824b74`(`0x13`) equals 4, reads `+0xb0a8` | I |
| `0x70011361b4` | looks up `+0xda0` map, then calls `f_70018450e8` | I |
| `0x7001136208` | reads global 32-bit field at `+0x26330` | I |
| `0x7001136228` | tests float at global`+0x25dcc` above zero, stores 1 | I |
| `0x7001136270` | branches on `f_7001824b74`(`0x13`) equals 4, calls `f_70003fe980` | I |
| `0x70011362c8` | branches on `f_7001824b74`(`0x13`) equals 4, calls `f_7000400020` | I |
| `0x700113633c` | branches on `f_7001824b74`(`0x13`) equals 4, calls `f_7000400020` | I |
| `0x70011363d0` | branches on `f_7001824b74`(`0x13`) equals 4, calls `f_70003ff400`(5) | I |
| `0x7001136414` | reads id `+0xc` from `+0x788` lookup, calls `f_7000766a10` | I |
| `0x700113646c` | branches on `f_7001824b74`(`0x13`) equals 4, walks `+0xb0a8` sub-object | I |
| `0x7001136540` | returns bit 2 of global 16-bit field `+0x265b0` | I |
| `0x7001136564` | looks up `+0x6a0` id in `+0xda0` map via `f_700181c784` | I |
| `0x70011365c4` | compares `f_7000e81880` result to 2 on `+0x468` object | I |
| `0x7001136614` | reads [x`+0xb30`] after `f_7000d2cda4`, calls `f_7000d6d83c` | I |
| `0x70011366e0` | reads `+0x1b0b0` and accumulates, calls `f_700065c1f0` | I |
| `0x700113687c` | tests global record `+0x10` for id `0xdd` | I |
| `0x70011368b8` | tests global record `+0x10` for id `0xde` | I |
| `0x7001136900` | large helper walking `+0x6c0` list, calls `f_7001864f28` | I |
| `0x7001136cd0` | branches on `f_7001824b74`(`0x13`), calls `f_7001864fe4` and `f_700079f8e4` | I |
| `0x7001136e68` | looks up `+0xda0` entry, converts calling `f_700183f6e4` | I |
| `0x7001136f90` | looks up `+0xda0` entry, converts calling `f_700183f6e4` | I |
| `0x70011370bc` | reads `+0xda0` entry via `f_700181cbdc`, calls `f_7001824f80` | I |
| `0x70011371e0` | branches on `f_7001824b74`(`0x13`) equals 4, calls `f_700040cda4` | I |
| `0x7001137220` | looks up `+0xda0` entry, forwards to `f_7000edd6c0` | I |
| `0x7001137270` | looks up `+0xda0` entry via `f_700181cac4`, forwards `f_7000edd6c0` | I |
| `0x70011372c0` | builds record array then sorts it with qsort | C |
| `0x7001137640` | builds record array then sorts it with qsort | C |
| `0x70011379c0` | fills float array with -1.0 then sorts with qsort | C |
| `0x7001137c80` | fills float array with -1.0 then sorts with qsort | C |
| `0x7001137f38` | combines bits 4 and 5 of global 16-bit field `+0x265b0` | I |
| `0x7001137f78` | returns bit 3 of global 16-bit field `+0x265b0` | I |
| `0x7001137f9c` | branches on `f_7001824b74`(`0x13`), calls `f_70006e3ee4` and `f_70006e7b4c` | I |
| `0x70011380a0` | scans `+0x6a0` id list via `f_70001db950` and `f_700181cbdc` | I |
| `0x70011381e8` | reads `+0x1b0b0`, calls `f_700076e640` and `f_700184aca0` | I |
| `0x70011383d0` | reads `+0x1b0b0`, calls `f_700076e640` | I |
| `0x7001138500` | compares global `+0x26438` with static `+0x26c50` field `+0x20` | I |
| `0x7001138538` | reads global 32-bit field at `+0x263cc` | I |
| `0x7001138558` | branches on `f_7001824b74`(`0x13`) equals 4, calls `f_700043dfa0` | I |
| `0x70011385cc` | looks up `+0xda0` map via `f_700181cac4`, converts entry | I |
| `0x7001138700` | looks up `+0xda0` map via `f_700181cac4`, converts entry | I |
| `0x7001138834` | looks up `+0xda0` entry, compares 16-bit `+0x98` id | I |
| `0x70011388c0` | looks up `+0xda0` entry via `f_700181cbdc`, calls `f_70004ab140` | I |
| `0x7001138954` | looks up `+0xda0` entry, calls `f_7001824f80` | I |
| `0x7001138a5c` | looks up `+0xda0` entry, compares 16-bit `+0x98` id | I |
| `0x7001138ae8` | reads global `+0x25eb8` and calls `f_7001843da0`, `f_700183bb94` | I |
| `0x7001138b78` | reads list `+0x790`, calls `f_7000d6b0b8` and `f_70017651d0` | I |
| `0x7001138c14` | compares `f_70007682ec` result for `+0x6a0` id with 2 | I |
| `0x7001138c5c` | compares `f_70007682ec` result for `+0x788` id with 2 | I |
| `0x7001138ca4` | queries `+0x6a0` id via `f_70007677fc` and `f_70007682ec` | I |
| `0x7001138d1c` | queries `+0x788` id via `f_70007677fc` and `f_70007682ec` | I |
| `0x7001138d94` | queries `+0x6a0` id via `f_7000767820` and `f_70007682ec` | I |
| `0x7001138e0c` | queries `+0x788` id via `f_7000767820` and `f_70007682ec` | I |
| `0x7001138e84` | reads `+0x6a0` list and global `+0x2615c`, calls `f_7000e57048` | I |
| `0x7001138f34` | reads table pointer at `+0x6a0` and writes result id to *`x0` | I |
| `0x7001138fe0` | tests field `+0x478` against `0x1b`, stores bool to *`x0` | I |
| `0x7001138ffc` | compares field `+0x38` with `f_7000d1e798` return, stores bool | I |
| `0x7001139038` | tests field `+0x40` of object `+0x818` equal to 2 | I |
| `0x7001139058` | range-checks `f_70003ff01c` result minus `0x87` against `0x12` | I |
| `0x7001139090` | maps `f_70003ff01c` code `0x87`..`0x99` through `f_70018450e8` table | I |
| `0x700113913c` | switch over `f_70003ff01c` code range `0x87`..`0x99`, builds value | I |
| `0x7001139264` | calls `f_70003fddc4`(*`x1`) and stores low 16 bits | I |
| `0x7001139290` | null-checks singleton `+0xda8`, returns 16-bit field `+0x32` | I |
| `0x70011392e4` | calls `f_7001824b74`(0xd) and stores result to *`x19` | I |
| `0x7001139310` | reads `+0x620` object, calls five helpers to build result | I |
| `0x7001139408` | tests low byte of `f_7000424ee8` result equal to `0xff` | I |
| `0x7001139440` | reads slot `+0x1b0a8` of `+0x620` object, returns pointer or zero | I |
| `0x70011394fc` | returns byte `+0x3c` of object at `+0x818` as dword | I |
| `0x7001139514` | iterates list from `+0x788` calling `f_700181cbdc` per element | I |
| `0x70011395a8` | iterates list from `+0x6a0` calling `f_700181cac4` per element | I |
| `0x700113963c` | dispatches slot `+0x1b0b0` of `+0x620` object via `f_7000edd6c0` | I |
| `0x700113969c` | returns low bit of `f_7000ed678c` result | I |
| `0x70011396c4` | returns low bit of `f_7000ed67bc` result | I |
| `0x70011396ec` | calls `f_700041b36c`(*`x1`,*`x2`) and stores low bit | I |
| `0x7001139720` | reads table entry at `+0x9e4`, dispatches through six helpers | I |
| `0x7001139870` | second `+0x9e4` table reader dispatching through six helpers | I |
| `0x70011399b8` | tests slot `+0x1b0b0` of `+0x460` object, calls `f_70018450e8` | I |
| `0x7001139a10` | fetches `+0x1b0b0` slot then forwards to `f_7000edd2bc` | I |
| `0x7001139a84` | fetches `+0x1b0b0` slot then forwards to `f_7000edd1b0` | I |
| `0x7001139afc` | passes `+0x1b0b0` slot as third argument to `f_7000e56fd0` | I |
| `0x7001139b54` | reads `+0x620` object, six-helper dispatch, 127-op body | I |
| `0x7001139d9c` | tests `+0x1b0b0` slot of `+0x460` object, invokes `f_70018450e8` | I |
| `0x7001139df4` | second `+0x1b0b0` slot test on `+0x460` object | I |
| `0x7001139e4c` | indexes `+0x1b0b0` slot by 16-bit `+0x130` subindex | I |
| `0x7001139ea0` | large `+0x620` dispatch calling `f_700065c1f0` and `f_700183aa1c` | I |
| `0x700113a03c` | returns `+0x1b0b0` slot or falls back to `f_70006b39f8` | I |
| `0x700113a088` | tests `f_7001824b74`(`0x13`) low byte equal to 4 | I |
| `0x700113a100` | switch on `f_7001824b74`(`0x13`) code calling four f_70004xxxx helpers | I |
| `0x700113a26c` | if `f_700041b36c` bit0 set, calls `f_700041fa3c` and `f_700041f084` | I |
| `0x700113a2f0` | sign-extends bit 7 of `f_700042a700` result into *`x19` | I |
| `0x700113a31c` | switch on `f_7001824b74`(`0x13`) code using `f_700042a7b4`/`f_700042a700` | I |
| `0x700113a560` | reads 16-bit `+0x32` and forwards to `f_7000651f40` | I |
| `0x700113a5b0` | queries `f_700181cac4`(`+0xda0`) then walks list at `+0xab8` | I |
| `0x700113a6b0` | scans `+0xab8` array of 3-word entries comparing float `+0x6a0` | I |
| `0x700113a7b0` | scans `+0x420` array and converts best float to int | I |
| `0x700113a8d4` | checks byte `+0x128` of `+0x6b8` object, calls `f_7000408058` | I |
| `0x700113aa20` | scans `+0xab8` array comparing a float, twin of `0x700113a6b0` | I |
| `0x700113ab20` | guarded by `f_70000a7fb0`, runs 181-op `f_70008e0510` path | I |
| `0x700113adec` | returns bit 0 of `f_70008e1b3c` when `f_70008e0510` non-null | I |
| `0x700113ae28` | null-guarded `f_70008e0510`/`f_70008e1b3c` query, stores bool | I |
| `0x700113ae8c` | null-guarded query storing result via `f_70008d5e8c` | I |
| `0x700113af00` | `f_7001824b74`(`0x13`)=4 path calling `f_700044b304` and `f_700044b1e0` | I |
| `0x700113b030` | guarded `f_70000a7fb0` path calling `f_700184ad00` after `f_70008e0510` | I |
| `0x700113b228` | gets `+0x1b0a8` slot, calls `f_70006b8d0c` with argument 3 | I |
| `0x700113b338` | gets `+0x1b0a8` slot, calls `f_70006b8860` with argument 0 | I |
| `0x700113b448` | `f_7001824b74`(`0x13`)=3 path into `f_700076b9a4`/`f_700076b958` | I |
| `0x700113b508` | checks `+0x125` flag on two singletons then dispatches `f_700066c9d0` | I |
| `0x700113b63c` | builds value via `f_70006e948c`, `f_700065e9e4` after `f_7001824b74`(`0x13`) | I |
| `0x700113b8ac` | builds value via `f_70006e959c`, `f_700065eadc` after `f_7001824b74`(`0x13`) | I |
| `0x700113ba5c` | `f_7001824b74`(`0x13`)=4 then `f_70006e948c` with `f_700183e8e0` | I |
| `0x700113bb58` | `f_7001824b74`(`0x13`)=4 then `f_70006e959c` with `f_700183eafc` | I |
| `0x700113bc54` | `f_7001824b74`(`0x13`)=4 then `f_7000420c0c` with two helpers | I |
| `0x700113bcdc` | calls `f_700183eafc` on `+0x1b0a8` slot of `+0x460` object | I |
| `0x700113bd58` | reads `+0x620` object, calls `f_70006b8860` and `f_70006b9048` | I |
| `0x700113be38` | `f_7001824b74`(`0x13`)=4 then reads `+0x460` slot value | I |
| `0x700113bea0` | `f_7001824b74`(`0x13`)=4 then `f_7000425160` on `+0x1b0a8` slot | I |
| `0x700113bf70` | 43 KB vtable slot 8 body allocating with operator new[] and free | C |

</details>
<details>
<summary><code>0x7001140000</code> to <code>0x700117ffff</code> · 196 functions</summary>

| Address | Role | Tag |
|---|---|---|
| `0x7001146c90` | decoder-buffer init (ABI `0x209`) then decode through `f_7001146d50` | I |
| `0x7001146fa0` | calls `f_70011468b0` then packs four sub-struct pointers from `x8` | I |
| `0x7001147020` | validates crop rectangle in `x0`..`x5` and returns bool | I |
| `0x7001147060` | parses first header dwords, rejecting sizes >= `0x20` | I |
| `0x7001147640` | returns 0 below `x1`=5 else reads byte at `x8` | I |
| `0x7001147740` | allocates `0x170` bytes then initialises via `f_700115ab40` | I |
| `0x700114ab20` | memset-clears struct at `x1+0x28` then runs decode steps | C |
| `0x700114b220` | allocates `0xbd0` bytes then parses fields at `+0xc25` | I |
| `0x700114b930` | reads 1-bit and 6-bit fields into `+0x50` and `+0x54` | I |
| `0x700114bad0` | parses 2-bit header fields into struct at `+0x10` | I |
| `0x700114bbc0` | probability table init from `+0xb10`/`+0xb58` counts with memset | I |
| `0x700114de80` | row decode driver over worker at `+0x38` calling `f_7001147060` | I |
| `0x700114e390` | frees `+0x50` pointer of object at `+0x38` and clears it | C |
| `0x700114e3c0` | computes row base plus stride*row then calls `f_7001161880` | I |
| `0x700114e430` | copies decoded rows with memcpy from struct at `x1` | C |
| `0x700114e670` | row emit setup via `f_7001191840` then 442-op copy loop | I |
| `0x700114ee30` | loops rows counted at `+0x98` calling `f_7001191430` | I |
| `0x700114f2e0` | row loop with stride `0x103a` calling `f_7001191430`/`f_7001191560` | I |
| `0x7001150a60` | parses 7-bit field and stores negated value at `+0x18` | I |
| `0x7001153290` | parses crop/scale header, validates rectangle via `f_7001147020` | I |
| `0x7001153530` | versioned decoder-buffer init accepting `0x200`..`0x2ff`, zeroes fields | I |
| `0x70011535b0` | validates field `+0x0` in 0xb..0xc, returns error code 2 | I |
| `0x7001153700` | loops `x1` entries, one udiv32 by `x12` each, byte writes | I |
| `0x7001153800` | loops `x2` entries, one udiv32 by `x11` each, byte loads | I |
| `0x7001153cc0` | fills `x2` rows with `0x1111` pattern stepping `x8` bytes | I |
| `0x7001153d60` | expands `x3` bytes into opaque 32-bit pixels with `0xff` alpha | I |
| `0x7001153db0` | returns 1 when all `x1` bytes equal `0xff` | I |
| `0x7001153de0` | scans `x1` bytes for one not `0xff`, returns 1 | I |
| `0x7001153e20` | walks `x1` bit flags storing paired pointers at `+0xc0` | H |
| `0x7001153f10` | branches on mode `x1` and processes `x3` items with SIMD | H |
| `0x7001154380` | 8-byte unrolled compare over `x2` bytes returning flag | H |
| `0x70011545d0` | byte loop over `x2` handling 8-byte blocks and short tail | H |
| `0x7001154790` | byte loop over `x2` with 8-byte unroll and mask combine | H |
| `0x70011549d0` | fills `x2` bytes with a computed byte in 16-byte blocks | I |
| `0x7001154a70` | returns whether first argument equals 6, then long tail | I |
| `0x70011552a0` | virtual call through `+0x148` then tail-dispatch to second entry | I |
| `0x70011552f0` | calls virtual `+0x150` only when 16-bit field at `x0` non-zero | I |
| `0x7001155390` | byte deblocking filter reading +`-0x20` and +-1 neighbours, writes dwords | I |
| `0x7001155410` | filter row producing one byte at `x0+0x23` from 5 neighbours | I |
| `0x7001155500` | filter row producing byte at `x0+0x63` from 5 neighbours | I |
| `0x70011555f0` | filter row producing byte at `x0+0x61` with doubled weights | I |
| `0x70011556e0` | filter row writing bytes at `x0`, `+0x41` and `+0x23` | I |
| `0x7001155780` | packs three 16-byte vectors into struct at `x8` | I |
| `0x7001155c30` | SIMD filter loading two 16-byte rows at `x0`, storing to `x1` | I |
| `0x7001155e30` | SIMD filter with `0x8a8c` multiply writing back at `x1` | I |
| `0x7001155ef0` | SIMD filter reading rows at `x1`, `+0x20`, `+0x40` and shifting | I |
| `0x7001155f40` | SIMD add/sub of two 16-byte rows into `x1+0x80` and `+0x1e0` | I |
| `0x7001156040` | SIMD 16-byte filter storing three rows around `x0` | I |
| `0x70011561d0` | SIMD filter over rows spaced `x10`/`x9` with XOR combine | I |
| `0x7001156550` | SIMD filter with `0x80`/`0x90` bias constants, strided stores | I |
| `0x70011569a0` | large SIMD filter saving v8-v11 over rows at `x0`/`x1` | I |
| `0x7001156db0` | SIMD row shuffle using `x2` stride, stores two 8-byte halves | I |
| `0x7001156fe0` | SIMD 8-byte row combine with `x2`-derived offsets | I |
| `0x70011571b0` | SIMD filter on rows at `x9`/`x10` storing to `x1`-3 and `x1` | I |
| `0x70011574b0` | SIMD filter over `x0` rows storing to `x0` and `x16`+`x12` | I |
| `0x7001157720` | SIMD 3-row XOR filter with `0x80` bias, stores block | I |
| `0x70011577c0` | SIMD filter zeroing rows and storing strided 16-byte results | I |
| `0x7001157990` | SIMD filter XORing rows with `0x80` constant into `x11` and `x9` | I |
| `0x7001157b40` | SIMD filter broadcasting byte `x2` across rows | I |
| `0x7001157e10` | horizontal byte-sum filter, clears dwords at `+0x20`/`+0x40`/`+0x60` | I |
| `0x7001157e60` | horizontal filter writing packed bytes, sets `+0x40` to 3 | I |
| `0x7001157ed0` | horizontal add of three byte rows, clears result slots | I |
| `0x7001157f00` | builds packed byte rows, sets counts at `+0x0` and `+0x40` | I |
| `0x7001157f70` | horizontal add storing counts 1 and 2 at `+0x20`/`+0x40` | I |
| `0x7001157fb0` | 16-byte row filter storing vectors at `+0x1a0`..`+0x1e0` | I |
| `0x7001158090` | filter loading four rows via sl_ldr, storing at `+0x1c0`/`+0x1e0` | I |
| `0x7001158270` | splat-copies one 16-byte value over a `0x200`-byte block | I |
| `0x70011582c0` | loads each row at `x0`+`-0x20` and stores 16-byte vectors | I |
| `0x7001158390` | vertical byte filter summing rows +`-0x20` into `+0x1a0`..`0x1e0` | I |
| `0x7001158460` | averages 16 bytes and splats result over the block | I |
| `0x70011584c0` | fills a `0x200`-byte block with `0x80` bytes | I |
| `0x7001158510` | horizontal filter producing 8-byte results per row slot | I |
| `0x7001158590` | loads four rows via sl_ldr, stores 8-byte results at `+0xa0`..`0xe0` | I |
| `0x7001158650` | copies one 8-byte value into eight row slots | I |
| `0x7001158680` | loads four rows and stores 8-byte results with count 1 | I |
| `0x70011586f0` | adds four byte rows horizontally into `+0xa0`/`+0xc0`/`+0xe0` | I |
| `0x7001158760` | average-and-splat of 16 bytes with 3-bit shift | I |
| `0x70011587a0` | fills `0xe0` bytes with `0x80` then aborts via `f_7001c1fef0` | I |
| `0x7001158930` | loops `x3` entries reading byte `x10` and filling a struct | H |
| `0x7001158a40` | adds two byte rows per pixel into `x2`, long tail | I |
| `0x7001159b30` | empty 16-byte stub with no operations | H |
| `0x7001159b40` | byte-shuffles four dwords around `x1` into one packed word | I |
| `0x7001159e90` | byte-swaps `x1` dwords (ROR 8) into `x2` | I |
| `0x7001159ed0` | packs dword from `x1` and byte from `x0` into 3 bytes | H |
| `0x700115a870` | unpacks `x1` dwords into 4-byte pixels at `x2` | I |
| `0x700115a8b0` | unpacks dwords into 2-byte pixels with nibble merge | I |
| `0x700115a8f0` | unpacks dwords into 2-byte pixels using ROR 5 | I |
| `0x700115a930` | unpacks dwords to bytes writing at `x2` | I |
| `0x700115aed0` | merges dwords with `0xff00ff` masks into `x3` | H |
| `0x700115af70` | blends two dword rows using `0xff00ff` masks | H |
| `0x700115ba00` | stores `x5`-derived block count at `x9` and `x10`, tail remainder | I |
| `0x700115bc00` | horizontal add of four dwords at `x1` plus scalar `x0` | I |
| `0x700115bc20` | horizontal add of four dwords at `x1`-4 plus scalar | I |
| `0x700115bc40` | horizontal add of four dwords at `x1` with scalar `x0` | I |
| `0x700115bc60` | 4-pixel hadamard difference with saturation to bytes | I |
| `0x700115bca0` | 4-block loop then jump through `LD64[x9+0x0]` | I |
| `0x700115bd10` | 4-block loop then jump through `LD64[x9+0x8]` | I |
| `0x700115bda0` | 4-block loop then jump through `LD64[x9+0x10]` | I |
| `0x700115be10` | 4-block loop then jump through `LD64[x9+0x18]` | I |
| `0x700115be80` | 4-block loop then jump through `LD64[x9+0x20]` | I |
| `0x700115bef0` | 4-block loop then jump through `LD64[x9+0x28]` | I |
| `0x700115bfc0` | 4-block loop then jump through `LD64[x9+0x30]` | I |
| `0x700115c070` | 4-block loop then jump through `LD64[x9+0x38]` | I |
| `0x700115c120` | 4-block loop then jump through `LD64[x9+0x40]` | I |
| `0x700115c1a0` | 4-block loop then jump through `LD64[x9+0x48]` | I |
| `0x700115c220` | 4-block loop then jump through `LD64[x9+0x50]` | I |
| `0x700115c2f0` | 4-block loop then jump through `LD64[x9+0x58]` | I |
| `0x700115c400` | 4-block loop then jump through `LD64[x9+0x60]` | I |
| `0x700115c4e0` | bulk loop then tail-call `f_700115a830` by `x1` low nibble | I |
| `0x700115c6c0` | 16-byte block copy loop then tail `f_7001159e90` | I |
| `0x700115c720` | 4-block loop then tail-call `f_7001159ed0` | I |
| `0x700115d330` | calls `f_700115d370`, returns `0x20` or `0x18` by null test | I |
| `0x700115d670` | row convert loop at `x3`+3 with coefficient `0x4a85` | I |
| `0x700115d770` | row convert loop at `x3`+2 with coefficient `0x4a85` | I |
| `0x700115d860` | second row convert variant at `x3`+2 with `0x4a85` | I |
| `0x700115d950` | row loop at `x3`+3 with `0xff` alpha mask | I |
| `0x700115da50` | row convert loop at `x3`+1 packing RGB with `0x4a85` | I |
| `0x700115db50` | second row convert variant at `x3`+1 with `0x4a85` | I |
| `0x700115dc60` | compares `+0xb28` pointer with `+0xe8` cache, then long inlined setup | I |
| `0x7001161880` | loops `x27` = `LD32[sp+0x60]` entries doing row work | I |
| `0x7001161950` | caches `+0xb38` pointer and fills struct at `+0x108` | I |
| `0x70011619d0` | reads 4-byte pixels, writes bytes at `x2` using halved count | H |
| `0x7001161bf0` | averages 16-bit sample pairs at `x0` using scale `x10` into bytes | H |
| `0x7001161ec0` | YUV-to-RGB row convert with `0x4a85`/`0x6625`/`0x379a` coefficients | I |
| `0x70011620e0` | YUV-to-RGB row variant processing 4 pixels per iteration | I |
| `0x7001162310` | YUV-to-RGB row using `0x811a`/`0x4515` coefficients (BGR order) | I |
| `0x7001162530` | YUV-to-BGR row variant processing 4 pixels per iteration | I |
| `0x7001162760` | YUV-to-RGB row variant with `0x6625`/`0x379a`, 4-pixel blocks | I |
| `0x7001162990` | YUV-to-RGB row processing 2-pixel blocks with `0x4a85` | I |
| `0x7001162bf0` | YUV-to-RGB row, 2-pixel blocks with `0x6625` weights | I |
| `0x7001162e60` | 16-bit RGB pack from dwords, coefficient `0x41c7`, writes `x1` | I |
| `0x7001162ec0` | same 16-bit pack but reading byte at `x0`+1 | I |
| `0x7001162f20` | same 16-bit pack variant reading from `x0`+2 | I |
| `0x7001162ff0` | 8-pixel block YUV-to-RGB16 conversion with `0x41c7` | I |
| `0x70011630d0` | second 8-pixel block YUV-to-RGB16 conversion | I |
| `0x70011631b0` | third 8-pixel block YUV-to-RGB16 conversion variant | I |
| `0x7001163290` | 16-pixel block dispatcher tail-calling `f_70011619d0` | I |
| `0x7001163390` | writes a three-word record through the pointer at `+0x550` | I |
| `0x7001163540` | fills 4 u16 lanes with the `0x3ff0` constant, stores u16 at `x10` | I |
| `0x7001163630` | truncates count `x3` to a multiple of 8 and writes a u16 | I |
| `0x7001163720` | writes 4 u16 lanes at `x4`+`x15` for `x2` elements | I |
| `0x7001163880` | validates tag `0x200` and zeroes 16-byte fields at `+0xd0`/`+0xe0`/`+0xf0` | I |
| `0x7001163910` | frees the pointer at `+0xe8` then tail-calls `f_70011639f0` | I |
| `0x70011639f0` | reads count `+0x4` and buffer `+0xe0`, frees, tail `f_70011678c0` | I |
| `0x7001163b50` | frees buffers at `+0xe0` and `+0xe8` and forwards to `f_70011639f0` | I |
| `0x7001163ca0` | appends `x1` bytes to the `+0x68` buffer, reallocating on overflow | I |
| `0x7001163d60` | entry wrapper: `x2`=`0x20f`, runs `f_7001164440` then `f_7001164b30` and `f_70011679a0` | I |
| `0x7001163f10` | same wrapper but picks `f_7001164c30` as the row copy routine | I |
| `0x70011640c0` | wrapper variant taking a float lane in v0 before `f_7001164b30` | I |
| `0x7001164280` | clears `+0x20`, stores `+0x18` and tail-calls `f_7001164540` | I |
| `0x7001164540` | validates: float at `+0x4` positive, `+0x10` non-negative, returns 1 | I |
| `0x70011646c0` | reads `+0x0`, `+0x8` and buffer `+0x48`, calls `f_70011539c0` | I |
| `0x70011647b0` | maps the 2-bit selector `x1`&3 to mode 4 or `f_7001164d20` | I |
| `0x7001164810` | second selector path: `+0x48` buffer to `f_7001164d20`, stores `+0x88` | I |
| `0x70011679a0` | decode setup: `f_7001164540` check, clears `+0x88`, drives `f_700116d530` | I |
| `0x7001167ff0` | computes a log10-based level from the `+0x80` field | I |
| `0x7001168280` | frees the container at `+0x1f0`, returns the `f_70011880f0` result | I |
| `0x70011682c0` | guards on the `+0x0` flag and forwards `+0xc` to `f_70011539c0` | I |
| `0x7001168350` | large 5603-op decode routine ending in an assert at line `0x25` | I |
| `0x700116d950` | allocates an `x1`*`x2` table, tests `+0x58`, then zeroes the object | I |
| `0x700116eae0` | clears 24 bytes at `x2`, reads `+0x3d8`, returns a float | I |
| `0x700116ec20` | swaps red and blue bytes of `x1` packed RGBA words in place | I |
| `0x700116ec60` | alpha-multiplies `x2` pixels using the byte at `x0` | I |
| `0x700116ecd0` | accumulates a running sum into 32-bit words at `x5` over `x2` rows | I |
| `0x700116edc0` | row and column loop with 4-byte stride accumulating into `x3` | I |
| `0x700116ee50` | variable shift and mask helper over `x2` bits, assert `0x14a` | I |
| `0x7001170000` | returns a double accumulator selected by the parity of `x1`-2 | I |
| `0x7001170090` | sums doubles from `x0` and `x1` over `x2`-4 entries | I |
| `0x70011700f0` | reads the `+0x3d8` table and narrows a double to float | I |
| `0x7001170270` | reads the count at `+0x0` and branches when `x1` equals 2 | I |
| `0x70011704b0` | compares two length fields at `+0x0` with element size `x2` | I |
| `0x7001170720` | computes a running prefix sum of `x3` words into `x2` | I |
| `0x70011707b0` | computes an in-place prefix sum over `x2` words at `x1` | I |
| `0x7001170830` | scans `x2` words comparing arrays `x8` and `x1`, returns the match | I |
| `0x7001170880` | averages two packed byte arrays into `x3` word by word | I |
| `0x7001170920` | scans 32-bit words backwards and stores through the `+0x470` table | I |
| `0x70011712a0` | pattern-fills `x1` bytes with 128-bit stores then tails `f_700116ec20` | I |
| `0x7001171300` | copies `x2` bytes four at a time, tail to `f_700116ec60` | I |
| `0x7001171e30` | virtual dispatch through `+0x440` then builds the result object | I |
| `0x7001174550` | matches the `+0x20` cached object's `+0x10` field before `f_7001191780` | I |
| `0x7001178ae0` | frees the `+0x8018` block, clears it, tail-calls `f_7001179030` | I |
| `0x7001179030` | bulk decode copy with memcpy, 1060 ops, assert at `0x156` | I |
| `0x700117a250` | stores `x1` at `+0x14c` and returns 1 when below one | I |
| `0x700117cd10` | lays out four sub-buffers at `+0x8` from `x1`, tails `f_7001167930` | I |
| `0x700117ced0` | frame loop: context at `+0x28`, rows copied with memcpy | I |
| `0x700117dd60` | copies a row with memcpy and decrements the `+0x14c` counter | I |
| `0x700117e310` | splats byte `x1` across a 32-bit pixel and sets `+0x38` flags | I |
| `0x700117e370` | copies two 32-bit fields from `x1` and clears `+0x30` flags | I |
| `0x700117e3d0` | sets bits 2-3 of the byte at `+0x30` from `x1` | I |
| `0x700117e3f0` | sets bit 4 of the byte at `+0x30` from `x1` | I |
| `0x700117e410` | sets bits 5-6 of the byte at `+0x30` from `x1` | I |
| `0x700117e430` | initialises the frame context at `+0x78`/`+0x80` and fields `+0xbc` | I |
| `0x700117e610` | expands bytes through the `+0x5a8` length table into the `+0x78` buffer | I |
| `0x700117f050` | forwards to the virtual method at `+0xf78` with the `+0x168` argument | I |
| `0x700117f0a0` | forwards to the virtual method at `+0xf80` with the `+0x188` argument | I |
| `0x700117f0f0` | frame driver: context `+0x28`, calls `f_700117e430`/`f_700117e610`/`f_7001186da0` | I |

</details>
<details>
<summary><code>0x7001180000</code> to <code>0x70011bffff</code> · 305 functions</summary>

| Address | Role | Tag |
|---|---|---|
| `0x7001181370` | clears the `0x108`-stride table at `+0xe20` and tails `f_7001182c80` | I |
| `0x70011822b0` | copies the `0x13`-entry table from `+0x28` and calls `f_7001182530` | I |
| `0x7001182530` | builds a 3-entry table from `+0x4c8`, assert at `0x79` | I |
| `0x70011831a0` | clamps the value at `+0x4` to at least /`+0x0`/ | I |
| `0x70011839c0` | forwards to the virtual method at `+0x290` with `+0x4` pointers | I |
| `0x7001183a10` | averages a 3x3 byte neighbourhood into `+0x6c5` and `+0x6a7` | I |
| `0x7001184130` | sums five bytes at `x2` and stores 16-byte results at three pointers | I |
| `0x7001184890` | sums four bytes and stores lanes at `+0x498`/`+0x4b8`/`+0x4d8`/`+0x4f8` | I |
| `0x7001185510` | sums scattered bytes of `x0` and stores the total at `x1+0xc` | I |
| `0x7001185720` | clears `0x800` u16 entries in both `x0` and `x1` arrays | I |
| `0x70011857e0` | copies four 32-bit fields with `0x20` stride to `x1` | I |
| `0x7001185810` | copies four 16-byte blocks and links them through `+0x2e0` | I |
| `0x7001185960` | reorders 16 bytes of `x1` into u8 lanes and stores at `x2` | I |
| `0x7001185b70` | adds four 32-bit vectors pairwise and stores two 16-byte results | I |
| `0x7001185cc0` | zero-extends six 16-bit vectors and stores the result at `x1` | I |
| `0x7001185db0` | computes packed absolute differences of four 32-bit vectors | I |
| `0x7001185ea0` | copies `0x80`-byte rows of 16-byte blocks from `x2` | I |
| `0x7001185fd0` | clears six 16-byte temporaries and calls `f_70011831a0` | I |
| `0x7001186300` | accumulates absolute differences over `0x200` bytes and returns 1 | I |
| `0x7001186350` | accumulates absolute differences over `0x100` bytes | I |
| `0x70011863a0` | sums absolute differences of three 64-bit vector pairs | I |
| `0x7001186460` | compares four 32-bit lanes between `x0` and `x1`, sums differences | I |
| `0x70011864c0` | compares 16-bit lanes of `x0` against three vectors at `x2` | I |
| `0x70011865b0` | same lane comparison, writes results at `x3+0x18` and `+0x28` | I |
| `0x7001186cf0` | dispatches a virtual call with constants `0x113c`/`0x1ea4`/`0x5a48` | I |
| `0x7001186da0` | reads context `+0x28` and calls `f_700117dee0` with constant `0x1244` | I |
| `0x7001186fa0` | calls `f_700117dee0` and stores `0x1034`/`0x1a84` at `+0xc4`/`+0xa0` | I |
| `0x7001187240` | indexes a `0x84`-stride table by `x17` and `0x2c`-stride by `x0` | I |
| `0x70011877b0` | links two objects through the `+0x228` and `+0x220` fields | I |
| `0x70011877e0` | compares 16 u16 lanes with the mask at `+0xac0`, assert `0x60` | I |
| `0x70011879e0` | re-inits: stores the frame count at `+0x21c` and clears `+0x220` | I |
| `0x70011880f0` | frees the `+0x230` list counted by the `+0x5c50` field | I |
| `0x7001189890` | dispatches on `+0x3c` then calls `f_700118dfb0`/`f_7001182990`/`f_700118af80` | I |
| `0x700118a610` | turns float comparisons into boolean flags then calls `f_700117e6d0` | I |
| `0x700118ac70` | decodes rows via `f_700118d950`/`f_700118dba0`, tails `f_700118b8a0` | I |
| `0x700118b8a0` | sizes the `0x420`-byte block at `+0x5bc8`, writes the `+0xe20` header, memcpy | I |
| `0x700118bbc0` | row loop calling `f_700118d950`/`f_700118dc20`/`f_700118dba0` with `+0x5c8` | I |
| `0x700118d590` | computes a sign: calls `f_700118d3e0` twice and negates | I |
| `0x700118d950` | scales `LD32[x0]` by `x2` and adds the `+0x4` offset | I |
| `0x700118dba0` | halves the `+0x0` value and adds the `+0x4` offset | I |
| `0x700118e210` | allocates a `0x400`-rounded buffer and zeroes its `0x18`-byte header | I |
| `0x700118e6a0` | reallocates to `+0x4` plus 7 bytes and memcpy's the data | I |
| `0x7001190400` | rejects sizes below 100, then allocates and clears the buffer | I |
| `0x70011911d0` | copies `0xdc` bytes into `+0x8` and stores 1.0f at `+0xe4` | I |
| `0x7001191240` | clamps the `+0x2c`/`+0x34` range and computes count/stride division | I |
| `0x7001191430` | loops `x1` rows calling `f_700115cb50` with the `x3` stride | I |
| `0x7001191560` | walks the `+0x38`..`+0x40` row range one step at a time | I |
| `0x70011916a0` | calls back through `+0x10` with the `+0x18` context | I |
| `0x70011916f0` | same `+0x10` callback then a long body, assert `0x10d` | I |
| `0x7001191b20` | resizes a vector of 24-byte elements using the `0xaaab` magic | I |
| `0x7001191c10` | grows the vector: operator new, frees the old, `f_7001191d84` | I |
| `0x7001191dac` | frees the `+0x38` storage unless the ownership bit is set | I |
| `0x7001192340` | clears the object then builds vectors via `f_70000a6e50` | I |
| `0x7001192850` | walks the list at `+0xd8` calling `f_70011d98b8` per element | I |
| `0x70011928a0` | allocates `+0xb8` elements and fills them via `f_7001191e50` | I |
| `0x7001192b10` | computes the element count (offset/12) and tails `f_7001192b40` | I |
| `0x7001192b40` | allocates a `0x80`-byte node and stores vectors at `+0x20`/`+0x40` | I |
| `0x7001192d30` | shifts the range with memmove, growing when the gap is small | I |
| `0x7001193000` | fills the `x4`..`x5` range by calling `f_7001192b40` per element | I |
| `0x7001193180` | grows a vector of 64-byte elements: new, free, `f_70011932d4` | I |
| `0x7001194fa0` | range insert: normalises the count by 64 and caps it at 5 | I |
| `0x7001195910` | indexes the `+0x5d8` table and merges two 32-bit lanes | I |
| `0x7001195d60` | rebuilds a node range using the `+0x5d8` table and float lanes | I |
| `0x70011964d8` | lazily creates the `+0x308` object under the memory-pool lock | I |
| `0x70011966a0` | iterates the `+0x308` container, destroying entries via `f_7001196950` | I |
| `0x7001196950` | destroys one element using the pools at `+0xd00`/`+0xa80` | I |
| `0x7001196b3c` | stores the shared block `+0x5e0+0x10` and lazily inits `+0xd08` | I |
| `0x7001196bc0` | creates a container element: pool lookups, operator new, `f_70011975b8` | I |
| `0x7001196e50` | builds a node: hashes via `f_70005a1b70` and sets `+0xba8`/`+0x318` | I |
| `0x7001197100` | erases elements from `x23`, calling `f_7001196950` on each | I |
| `0x7001197418` | initialises node fields at `+0x0`/`+0x18`/`+0x20` via `f_7001197460` | I |
| `0x7001197578` | recursively frees a binary tree then frees the node | I |
| `0x70011975d0` | clears the container and zeroes flags at `+0x38`/`+0x328` | I |
| `0x7001197710` | reserves `x1` 16-byte elements with `MemAlign` and `f_70011977fc` | I |
| `0x70011977fc` | initialises a 12-byte header: zero, `0x100`, flag 1 | I |
| `0x7001197814` | thread-safe singleton init with guard, operator new, `f_70011977fc` | I |
| `0x70011979d0` | forwards the `+0x0` pointer to `f_70011979e4` with flag 1 | I |
| `0x70011979e4` | tears down the `+0xd08` object via `f_700119908c`/`f_70011991c4` | I |
| `0x7001197be0` | converts the `+0x0` handle into a `f_7001197c10` call with flags | I |
| `0x7001197c10` | builds the object: memset then `f_7001198850`/`f_7001192340`/`f_7001198ef8` | I |
| `0x7001198640` | allocates `0x28`-byte elements and links them at `+0x18` | I |
| `0x7001198720` | releases nodes, decrementing the `+0x28` reference count | I |
| `0x700119883c` | loads the pointer at `x1` and tail-calls `f_7001198850` | I |
| `0x7001198ef8` | copies five fields at `x2+0xf0`..`0x108` into the node | I |
| `0x7001199084` | tail-calls `f_7001199204` with the `+0x8` child pointer | I |
| `0x700119908c` | recursively frees the `+0x60` chain then the node | I |
| `0x70011991c4` | recursively frees a two-child tree at `+0x0`/`+0x8` | I |
| `0x7001199204` | recursively frees a two-child tree then the node | I |
| `0x7001199244` | scales three floats by v3 and writes `+0x40`/`+0x4c` fields | I |
| `0x70011992bc` | multiplies by lane 6 and stores `+0x4c`/`+0x50` via `f_70013ea7ac` | I |
| `0x7001199360` | computes 0.5 plus the double cosine of the input angle | I |
| `0x700119940c` | scales lanes by the cosine and stores `+0x4c`/`+0x70` | I |
| `0x7001199550` | scales three floats and writes fields from constants 87 and 0.72 | I |
| `0x7001199610` | returns the constant 0 | I |
| `0x7001199620` | returns the constant 1 | I |
| `0x7001199630` | returns the constant 2 | I |
| `0x7001199640` | returns the constant 3 | I |
| `0x7001199650` | maps the byte at `+0x0` to 4 or 1 | I |
| `0x7001199670` | returns the constant 5 | I |
| `0x7001199680` | maps the byte at `+0x0` to 2 or 5 | I |
| `0x7001199698` | copies a `0x64`-byte name and stores `x2` at `+0x94`+4*`x1` | I |
| `0x70011996ec` | copies a `0x64`-byte name at `+0x30` and terminates `+0x93` | I |
| `0x700119971c` | moves a name entry in the `0x64`-stride table via strcpy | I |
| `0x7001199780` | scans a string for bytes above `0x80` and returns 0 | I |
| `0x70011997c8` | stores width, even-rounded stride and division at `+0x40`/`+0x48`/`+0x50` | I |
| `0x70011997f0` | builds a filename from the `+0x58` flag and loads it | I |
| `0x7001199a20` | stores the path at `+0x60` and resolves names via `f_7001199cd0` | I |
| `0x7001199cd0` | linear search of the `+0x20` name table using strcpy | I |
| `0x700119a030` | searches the `+0x28`-entry table for a matching name | I |
| `0x700119a1f0` | constructs the movie player: `+0x8`=7, flag 1 at `x20` | I |
| `0x700119a498` | attaches the shared `+0xd00` block and fetches the `+0xd08` service | I |
| `0x700119a580` | initialises the second player variant with `+0x8`=7 | I |
| `0x700119a860` | opens the video source, packing `x1`..`x5` into stack args | I |
| `0x700119ad10` | vtable slot 0 constructor: sets the `+0x0` vtable and opens | I |
| `0x700119af18` | opens the movie stream after checking the `+0xd08` service | I |
| `0x700119b2f0` | vtable slot 1 destructor: runs `f_700119ad10` then frees | I |
| `0x700119ba64` | allocates the decoded frame with `MemAlign`, resets `+0x288` | I |
| `0x700119c8e4` | allocates a `0x322a0`-byte player and stores it at `+0x0` | I |
| `0x700119c918` | allocates a `0x322a0`-byte player and dispatches its constructor | I |
| `0x700119c98c` | queries the Bink player state via `f_700119b314` and `f_7001c01220` | C |
| `0x700119c9e0` | if the `+0x369` flag is set, walks the `+0x640` movie list | C |
| `0x700119ca54` | releases the movie and decrements the `+0x369` reference count | C |
| `0x700119ca98` | forwards to `f_700119c5d0` when the `+0x0` player exists | I |
| `0x700119caa8` | returns the player when `+0x290` is 4 and `+0x11c` set | I |
| `0x700119cafc` | forwards playback flags to the Bink player `f_700119bc10` | C |
| `0x700119cb14` | forwards to `f_700119c4bc` on the `+0x0` player | I |
| `0x700119cb24` | forwards to the movie patrol `f_700119b5b8` on the `+0x0` player | C |
| `0x700119cb34` | returns the byte at `+0x295` of the player, else 0 | I |
| `0x700119cb4c` | stores `x1` at `+0x296` and forwards to `f_7001c005d0` | I |
| `0x700119cb6c` | returns the byte at `+0x296` of the player | I |
| `0x700119cb84` | returns bit 4 of `+0x26` under the `+0x128` object | I |
| `0x700119cba4` | returns the 32-bit field at `+0xc` of the `+0x128` object | I |
| `0x700119cbc0` | returns the 32-bit field at `+0x8` of the `+0x128` object | I |
| `0x700119cbdc` | returns field `+0x0` of the `+0x128` object, default 1 | I |
| `0x700119cbfc` | returns field `+0x4` of the `+0x128` object, default 1 | I |
| `0x700119cc1c` | computes a 0..1 progress ratio from the `+0x297` denominator | I |
| `0x700119cca4` | builds the movie path from `FileInterface`::s_pWorkingDirectory and opens it | C |
| `0x700119ce2c` | returns the `+0x18` sub-object or a fallback constant | I |
| `0x700119ce50` | empty body, returns `x0` unchanged | H |
| `0x700119ce60` | empty body, returns `x0` unchanged | H |
| `0x700119ce70` | empty body, returns `x0` unchanged | H |
| `0x700119ce80` | empty 16-byte body with no operations | H |
| `0x700119ce90` | empty 16-byte body with no operations | H |
| `0x700119cea0` | empty 16-byte body with no operations | H |
| `0x700119ceb0` | reads word at `+0x438` and walks list at `+0x488` | I |
| `0x700119d570` | empty 16-byte body with no operations | H |
| `0x700119d580` | waits on byte at `+0x431`, calling usleep in a loop | I |
| `0x700119d9e8` | registers a class in `FluxClassBroker` and copies its name | C |
| `0x700119dc40` | destructor: reinstalls vtable and releases the `+0x600` block | I |
| `0x700119dd2c` | deleting destructor: calls `0x700119dc40` then frees object | I |
| `0x700119dd54` | copies pointer from `+0x380` into `+0x5f8` | I |
| `0x700119de68` | compares `+0x5f8` handles of two objects and forwards | I |
| `0x700119debc` | virtual call through vtable `+0x18`, compares `+0x5f8` handles | I |
| `0x700119dff0` | tests flag bit at `+0x154` then calls `0x700119e20c` | I |
| `0x700119e20c` | lazily initialises a guarded static after checking `+0x154` flag | I |
| `0x700119e314` | allocates `0x84` bytes and sets header fields at `+0x28` | I |
| `0x700119e4b0` | computes vector norms with fma and two sqrt | I |
| `0x700119e684` | large render setup building `0x700119e314` payload, calls `0x70011f80a0` | I |
| `0x700119f84c` | gated render command: checks `+0xd90` then calls `0x700119e684` | I |
| `0x700119fa10` | calls `+0x5f8` object vtable slots `+0x38` and `+0x40` | I |
| `0x700119fc34` | subtracts `+0x350` vector from `+0x35c` vector | I |
| `0x700119fd30` | passes `+0x5f8` object to `0x700119fc34` with float arg | I |
| `0x700119fdac` | computes scale and offset then calls `0x70012e7450` | I |
| `0x700119fe18` | forwards `+0x5f8` object through `0x70012e7450` and `0x70013ecab8` | I |
| `0x700119ff1c` | returns zero or distance scaled by `+0x140`/`+0x144` fields | I |
| `0x700119ffc4` | reads rect fields `+0x4e8`/`+0x4fc` and builds screen rect | I |
| `0x70011a01b8` | computes exp/log falloff from point at `+0x140` | C |
| `0x70011a0300` | sets two flag bits in 16-bit field at `+0x7b5` | I |
| `0x70011a0338` | clears flag bits at `+0x7b5` and returns bit 2 | I |
| `0x70011a0370` | zeroes `+0x7a0` fields and sets mode 2 | I |
| `0x70011a0384` | clamps argument to 5 and stores at `+0x4f0` | I |
| `0x70011a0448` | tests counter at `+0x4f0` then tail calls `0x700119e684` | I |
| `0x70011a04d0` | checks counters then zeroes fields at +4 and `+0xc` | I |
| `0x70011a052c` | allocates a `0x82`-byte buffer and zeroes 16 bytes | I |
| `0x70011a0560` | large per-frame setup calling `0x700119e4b0` and allocating buffers | I |
| `0x70011a16ac` | qsort comparator on float keys at +4 and +8 | I |
| `0x70011a17b0` | sorts array with qsort using comparator `0x70011a16ac` | C |
| `0x70011a1df0` | returns 1 or -1 by comparing floats at +4 | I |
| `0x70011a1e08` | builds a layout from flags at `+0x70` and `+0x710` | I |
| `0x70011a2180` | registers Method_Broadcaster subscriber and links via `0x70011a24a4` | C |
| `0x70011a24a4` | unlinks node: compares `+0x20` pointers and frees | I |
| `0x70011a25e8` | allocates `0x10` bytes storing vtable`+0xce0` | I |
| `0x70011a2658` | destructor: resets vtable at `+0x10` and frees | I |
| `0x70011a26bc` | clones a `0x30`-byte base object from `+0x20` source | I |
| `0x70011a330c` | render entry: checks `+0xd90` context then calls `0x70011a3748` | I |
| `0x70011a3748` | copies `0x70012c54ec` output and halves the value | I |
| `0x70011a3a50` | empty 16-byte body with no operations | H |
| `0x70011a3a60` | decrements refcount at `+0x58` in a loop, releases | I |
| `0x70011a3efc` | compares `+0x20` owner with `+0x3b0` and forwards to `0x70011a40dc` | I |
| `0x70011a3fc0` | loads `FluxNodeArchive` at `+0x4f0` and builds sub-scene | C |
| `0x70011a40dc` | runs Method_Update and stores the result handle | C |
| `0x70011a42b0` | attaches a `FluxGroup` node to the scene | C |
| `0x70011a44c4` | tests flag at `+0x7f8` then forwards to `0x70011ec948` | I |
| `0x70011a4580` | gated render call loading `+0x4c8` and checking `+0xd90` | I |
| `0x70011a4630` | frame render: skips when `+0x18` flag `+0x124` and `+0x10` are zero | I |
| `0x70011a5160` | invokes Method_RenderDeferred and records the handle | C |
| `0x70011a5324` | runs Method_RenderTool over the list at `+0x590` | C |
| `0x70011a5744` | broadcasts to subscribers at `+0x7d0` and `+0x800` | C |
| `0x70011a5dd4` | destructor: resets vtable at `+0x10` and frees | I |
| `0x70011a5e38` | allocates a `0x30`-byte base object clone | I |
| `0x70011a5ee8` | destructor: resets vtable at `+0x10` then tail calls `0x7000607480` | I |
| `0x70011a5f4c` | allocates a `0x30`-byte base object clone | I |
| `0x70011a5ffc` | destructor: resets vtable at `+0x10` then tail frees | I |
| `0x70011a6060` | allocates and constructs a `0x30`-byte base object | I |
| `0x70011a6688` | resolves a `FluxHandle` and disposes node at `+0x7d8` | C |
| `0x70011a69e0` | computes a powf curve stored at `+0xa00` | C |
| `0x70011a6dd0` | resets the depth-of-field block at `+0x910` | C |
| `0x70011a7110` | gathers composite inputs from `+0xd00` and `+0xd38` | I |
| `0x70011a7280` | zeroes counters at `+0x908`, `+0xca8`, `+0xcb0`, `+0xcb8` | I |
| `0x70011a72c0` | compares counter pair at `+0xcd0` with `+0x28` offset | I |
| `0x70011a88d0` | binds graphics context at `+0xd90` via `0x70011d7968` | I |
| `0x70011a8930` | composite pass checking `+0xd90` context and mode 2 | I |
| `0x70011a8ef0` | composite draw: binds `+0xd90`, initialises `+0x970` block | I |
| `0x70011a95f0` | initialises the state block at `+0x978` with counts 2,1 | I |
| `0x70011a9660` | runs the `0x70011a8ef0` composite when `x0` is non-null | I |
| `0x70011a98e0` | indexes a `0x70`-byte record array and compares strings | C |
| `0x70011a99ac` | forwards record i*`0x70` then i*`0x18` to callees | I |
| `0x70011a9a00` | compares pair at `+0x38` and inserts via `0x70011a9c20` | I |
| `0x70011a9b54` | tail calls `0x70012a4660` with pointer at `+0x8` | I |
| `0x70011a9b68` | walks two offset tables to load a 32-bit element | I |
| `0x70011a9ba8` | clamps an index to count-1 from `+0x8` | I |
| `0x70011a9bc0` | clamps index and computes record address with `+0x2c` stride | I |
| `0x70011a9bf8` | returns table base at `+0x2c` plus 8-byte index | I |
| `0x70011a9c20` | grows a vector: allocates new storage and copies elements | C |
| `0x70011a9f10` | compares node at `+0x10` with owner at `+0xc18` | I |
| `0x70011aa38c` | sky render: walks list at `+0x858` and releases entries | I |
| `0x70011aaac4` | builds a string: strlen then allocate and memmove | C |
| `0x70011aab84` | sets up a 5x4 pass and marks `+0x15c` = 1 | I |
| `0x70011aad8c` | powf lighting term, stores mode 3 at `+0x188` | I |
| `0x70011ab3b0` | allocates `0x1e4` bytes and memcpys `0xe0` bytes | I |
| `0x70011ab9dc` | composes `0x70011aad8c` output into a render state | I |
| `0x70011abd14` | broadcasts Method_Broadcaster over list at `+0x848` | C |
| `0x70011abf74` | destructor: resets vtable at `+0x10` and frees | I |
| `0x70011abfd8` | allocates a `0x30`-byte base object clone | I |
| `0x70011ac72c` | frees pointer at `+0x8` then clears the pair | I |
| `0x70011ac764` | flags `+0x2684`=1 and calls `0x70012b41e0` with 4 | I |
| `0x70011ac780` | applies UI lighting block at `+0x2630`..`+0x2640` | I |
| `0x70011ac7b4` | UI lighting: validates inputs and uploads parameters | I |
| `0x70011acc24` | copies `0x30` bytes from `+0xd60` into `+0x2640` | I |
| `0x70011acc5c` | resolves `+0x5f8` owner then calls `0x700000ee04` | I |
| `0x70011acdcc` | writes a vertex record at index `+0x2604` times `0x40` | I |
| `0x70011ad110` | appends a `0x40`-byte record and increments `+0x2608` | I |
| `0x70011ad158` | decrements counters at `+0x2604` and `+0x2608` | I |
| `0x70011ad178` | decrements the record count at `+0x2608` | I |
| `0x70011ad188` | returns current or last record from ring `+0x2604`/`+0x2608` | I |
| `0x70011ad1c0` | appends a 4-byte entry at ring `+0x20a0` | I |
| `0x70011ad2c0` | returns current or default entry from ring `+0x20a0` | I |
| `0x70011ad2e8` | returns the previous ring entry at `+0x20a0` | I |
| `0x70011ad314` | writes a packed colour entry into ring `+0x20a0` | I |
| `0x70011ad77c` | texture compress: checks format byte at `+0xf4` and dispatches | C |
| `0x70011ad8ec` | reads flag `+0x26b2` and stores render sizes at `+0x480`/`+0xf50` | I |
| `0x70011ad954` | uploads texture data when `+0xf50` flag bit31 is clear | I |
| `0x70011ada68` | allocates `0x1af` bytes and memcpys block at `+0x2708` | C |
| `0x70011adaa8` | flushes UI lighting: clears `+0xe68` and applies `+0x2630` | I |
| `0x70011adbbc` | applies `+0x2630` lighting then dispatches vtable`+0x90` | I |
| `0x70011adc1c` | resets UI lighting to `+0x8c8` defaults and re-uploads | I |
| `0x70011ae39c` | returns `+0x30` of `+0xcd0` unless `+0xd70` flag set | I |
| `0x70011ae3c4` | returns `+0x34` of `+0xcd0` unless `+0xd70` flag set | I |
| `0x70011ae408` | queues a UI command at `+0x2614`, max `0x3e` | I |
| `0x70011ae74c` | selects pass at `+0x10` or `+0x18`, calls `0x70011ae79c` | I |
| `0x70011ae79c` | large UI draw dispatching through `0x70011d9044` with `+0x2600` state | I |
| `0x70011af384` | returns last queued entry at `+0x21a0` from `+0x2610` count | I |
| `0x70011af3f0` | allocates `0x1b1` bytes and copies `0x30` from `+0x8c8` | I |
| `0x70011af448` | re-applies `+0x2630` lighting when `+0x2670` changes | I |
| `0x70011af528` | queues a UI lighting draw into ring `+0x260c` | I |
| `0x70011af858` | UI draw using the light list at `+0x2610` | I |
| `0x70011afbfc` | expanded UI draw: applies lighting then submits `0x70012b4170` | I |
| `0x70011b0624` | applies UI lighting and closes the render state | I |
| `0x70011b0700` | guards on record count `+0x2604` versus `0x3f` then draws | I |
| `0x70011b07ec` | looks up and fills a `0x20`-byte entry at `+0x8d8` | I |
| `0x70011b09b8` | returns entry at `+0x8d8` + index*`0x20` when below 4 | I |
| `0x70011b09d4` | resets the entry at `x1` when mode is 1 or 2 | I |
| `0x70011b0a20` | UI draw applying lighting and submitting 3 vertices | I |
| `0x70011b0ea0` | walks queued entries at `+0x21a0` up to `+0x2610` | I |
| `0x70011b16d4` | main UI draw entry applying lighting and calling `0x70011acc5c` | I |
| `0x70011b23e0` | allocates graphics memory from the pool for `+0xd18` owner | C |
| `0x70011b25c8` | allocates graphics memory from the pool for `+0xd18` owner | C |
| `0x70011b27b0` | creates the `ElementRendererMain3D` renderer hanging off `+0xd98` | C |
| `0x70011b28c0` | frees the renderer block at `+0x27e0` | I |
| `0x70011b2a14` | builds a render packet from `+0xcd0` and zeroes `+0x78` | I |
| `0x70011b3154` | computes a powf curve and stores pair at `+0x20` | C |
| `0x70011b3478` | skips when `+0xda4` bit31 set, else lights and draws | I |
| `0x70011b373c` | compares `+0xf50` counter with `+0xbe8` then re-uploads | I |
| `0x70011b3c7c` | stores a colour at `+0x2708` + index*`0x10` when index<=3 | I |
| `0x70011b3ce0` | reallocates the renderer buffer at `+0x27e0` with new[] | I |
| `0x70011b3f00` | reads the `+0x27e0` renderer block for client `+0xd08` | I |
| `0x70011b4040` | resolves the `+0x27e0` renderer block for client `+0xd08` | I |
| `0x70011b4148` | deleting destructor: calls `0x70012b350c` then frees | I |
| `0x70011b4380` | cold error path restoring registers then calling throw helper | I |
| `0x70011b4f90` | parses a number: strspn then atoi, stores position | C |
| `0x70011b69d0` | initialises a parse record with fields at `+0x180`, `+0x210`, `+0x640` | I |
| `0x70011b6d90` | reads a token from an istream then clears +0 | C |
| `0x70011b6f48` | assigns a string: allocates when long, else copies inline | C |
| `0x70011b6fdc` | string copy constructor: allocates and memmoves contents | C |
| `0x70011b710c` | destroys two strings, freeing their heap buffers | I |
| `0x70011b7150` | destructor: releases tree at `+0x640`/`+0x648` and members | I |
| `0x70011b7400` | destructor: rebinds istream vtable bases then frees | C |
| `0x70011bb7f0` | parses a table row with atoi and strcspn into vectors | C |
| `0x70011beda0` | constructs a temporary string and appends entries | C |
| `0x70011beff0` | releases the object string and clears the `+0xc0` slot | I |
| `0x70011bf110` | frees buffers at `+0xc0` and `+0xa8` | I |
| `0x70011bf200` | frees the buffer at `+0x30` unless it equals `+0x38` | I |
| `0x70011bf32c` | constructs an object with sentinel shorts at `+0x48`/`+0x68`/`+0xa0` | I |
| `0x70011bf690` | destructor: frees buffers at `+0x290` and `+0x278` | I |
| `0x70011bfa00` | builds an array of `0xb8`-byte face records | I |

</details>
<details>
<summary><code>0x70011c0000</code> to <code>0x70011fffff</code> · 378 functions</summary>

| Address | Role | Tag |
|---|---|---|
| `0x70011c0250` | compares a string key with strlen and memcmp | C |
| `0x70011c03a0` | copies a mesh block into a new vector allocation | C |
| `0x70011c06e0` | resizes a vector: computes element count and reallocates | C |
| `0x70011c24d0` | inserts elements: allocates and throws on capacity overflow | I |
| `0x70011c2af0` | vector growth path calling `0x70011c4980` | I |
| `0x70011c3110` | initialises a struct with sentinel shorts and indices 2,3 | I |
| `0x70011c32f0` | constructs the same struct copying fields from `x1` and `x2` | I |
| `0x70011c34e0` | normalises triangle values and sets indices at `+0x38` | I |
| `0x70011c3600` | walks a `0xb8`-byte element array and frees each | I |
| `0x70011c3660` | large mesh builder filling the `0xb8`-byte vertex records | I |
| `0x70011c4840` | bounds-checks index against (end-begin)>>5 then inserts | I |
| `0x70011c4980` | grows the mesh vector: memmove, memset new capacity | I |
| `0x70011c4f14` | unpacks face-scan mesh: allocates, memcpy, memset | I |
| `0x70011c6160` | parses a `0x34`-byte chunk with tag 0xd | I |
| `0x70011c622c` | parses a `0x3c`-byte chunk with tag 0xf | I |
| `0x70011c6304` | parses a 0xc-byte chunk with tag 3 and powf | I |
| `0x70011c64fc` | second `0x34`-byte chunk with tag 0xd selects mode 1 | I |
| `0x70011c67c4` | loads a named sub-resource by allocating and copying | I |
| `0x70011c69e0` | disables recording and builds `POSITION`/`NORMAL` attribute lists | C |
| `0x70011c6ad4` | constructs the face-scan container from `+0xa80`/`+0xa88` | I |
| `0x70011c6ef8` | constructor: zeroes fields then tail calls `0x70011c6ad4` | I |
| `0x70011c6fa0` | releases the `+0xd08` face-scan resource and allocations | I |
| `0x70011c9420` | parses a floating-point literal using pow and ldexp | C |
| `0x70011c97f8` | recursively frees a binary tree then the node | I |
| `0x70011c9870` | destroys an istream: rebinds ios vtable then frees | C |
| `0x70011c98fc` | destroys the istream/streambuf pair then frees | C |
| `0x70011c9988` | destroys an istream using the `-0x18` vtable offset | C |
| `0x70011c9a30` | grows a vector of `0x18`-byte elements, allocating and copying | C |
| `0x70011c9c4c` | assigns a string/vector: allocates and copies the range | C |
| `0x70011c9dd0` | assigns a range of 12-byte elements into a vector | I |
| `0x70011c9e84` | grows a 4-byte element vector with memcpy/memmove | C |
| `0x70011c9fd0` | rebuilds storage and moves strings into a vector | C |
| `0x70011ca340` | frees buffer at `+0x48` unless it equals `+0x50` | I |
| `0x70011ca400` | releases two owned buffers and clears the slots | I |
| `0x70011ca5a0` | destructor: frees members at `+0xa8` and `+0x78` | I |
| `0x70011ca690` | compares two key blobs with memcmp, allocates on mismatch | C |
| `0x70011ca810` | builds temporary element, inserts it via `f_70011ca970` | I |
| `0x70011ca970` | vector insert with reallocation: memmove elements then `f_70011cb950` | I |
| `0x70011cb950` | range walk: loops elements `0x50` bytes apart calling `f_70011cba80` | I |
| `0x70011cba80` | compares element keys: memcmp over bytes at `+0x8` | I |
| `0x70011cbe84` | copy-constructs element into container storage, tail `f_70011cbfa4` | I |
| `0x70011cbfb8` | move-constructs ~`0x650`-byte object and zeroes source pointers | I |
| `0x70011cc680` | key comparison: reads length at `+0x8`, then compares bytes | I |
| `0x70011cc820` | allocates and copies vector of 24-byte elements | I |
| `0x70011cca00` | allocates and copies vector of 12-byte elements | I |
| `0x70011ccbf0` | copies vector of 24-byte elements into fresh storage | I |
| `0x70011ccde0` | copies vector of 32-byte elements, tail `f_70011ccfc4` | I |
| `0x70011ccfe0` | compares keys at `+0x8` with memcmp, empty check | I |
| `0x70011cd0f0` | builds temporary element, inserts via `f_70011cd240` | I |
| `0x70011cd240` | vector emplace with reallocation: memmove then `f_70011cd3f0` | I |
| `0x70011cd3f0` | clears element storage then copies, tail `f_70011cd5e0` | I |
| `0x70011cd600` | destroys `0xd8`-byte elements in a backward loop | I |
| `0x70011cd780` | allocates and zero-fills array of 24-byte elements | I |
| `0x70011cd960` | copies 12-byte-element vector, tail `f_70011cdb30` | I |
| `0x70011cdb50` | grows 4-byte-element vector using `MemAlign` allocator | I |
| `0x70011cdc40` | inserts element into vector, tail `f_70011ce104` | I |
| `0x70011cdf80` | shifts elements right to open an insert slot | I |
| `0x70011ce120` | reallocates 4-byte-element array and memmoves old contents | I |
| `0x70011ce3f0` | reallocates 8-byte-element array and memmoves old contents | I |
| `0x70011cf060` | relinks 12-byte-stride nodes, updating head and count | I |
| `0x70011cf190` | scans used slots of 5-entry table at `+0xaf4` | I |
| `0x70011cf550` | recomputes 12-byte-stride node addresses, swaps per-node word | I |
| `0x70011cf710` | wrapper: calls `f_70011cf550` then re-reads 12-byte node | I |
| `0x70011cf850` | compares pointer range ends then calls `f_70011cfc60` | I |
| `0x70011cfc60` | size guard then stores computed 4-byte block value | I |
| `0x70011cfdb0` | allocates and zero-fills array of 8-byte elements | I |
| `0x70011cffd0` | walks next-pointer chain at `+0x10`, rebuilding nodes | I |
| `0x70011d0370` | grows 4-byte-element container with `MemAlign` and memmove | I |
| `0x70011d0610` | hash-table rehash: `__next_prime` buckets, popcount of mask | I |
| `0x70011d09d0` | reserves room for 32-byte elements, tail `f_70011d11c0` | I |
| `0x70011d0fe0` | iterates node range releasing each via `f_700055b040` | I |
| `0x70011d11c0` | loops node range calling `f_700055b040` per node | I |
| `0x70011d1380` | compares 32-bit index triples, returns ordering flag | I |
| `0x70011d16a0` | unlinks node: saves next at `+0x8`, clears `+0x10` | I |
| `0x70011d1ad0` | relinks node pointers and 32-bit field at `+0x0` | I |
| `0x70011d1f10` | indexes node list: byte table at `+0xb00`, compares `f_70011d1380` | I |
| `0x70011d2250` | merge helper scanning 4-byte keys, calls `f_70011d1380` | I |
| `0x70011d2470` | wraps `f_70011d2250` and scans 4-byte keys | I |
| `0x70011d2730` | grows 32-byte slot array, writes map header fields | I |
| `0x70011d29b0` | drives insertion via `f_70011d2af0` then `f_70011d2c40` | I |
| `0x70011d2af0` | computes slot via table at `+0xf38`, releases node | I |
| `0x70011d2c40` | shifts 32-byte nodes to insert one at computed position | I |
| `0x70011d2e10` | resizes container to `x1` 4-byte elements using `MemAlign` | I |
| `0x70011d3020` | allocates node arrays, copies, computes sqrt distance | I |
| `0x70011d35b0` | inserts 4-byte element: memmove tail, tail `f_70011ce3d0` | I |
| `0x70011d3850` | inserts 4-byte element with memmove, tail `f_70000124cc` | I |
| `0x70011d4680` | validates node index then calls `f_70011d4a70` | I |
| `0x70011d4a70` | gathers three 4-byte values by index from base | I |
| `0x70011d4be0` | parses float from text: regex match then `std::stof` | C |
| `0x70011d4fb0` | resizes 4-byte-element vector, tail `f_70011d51a8` | I |
| `0x70011d50d0` | frees block at `+0x90` if size at `+0x98` matches | I |
| `0x70011d51d0` | hash-table insert: memcmp key, `__next_prime`, allocate node | I |
| `0x70011d5640` | allocates bucket array for 8-byte-aligned entries, tail `f_70011d58a0` | I |
| `0x70011d58a0` | hash-table lookup by key with memcmp, tail `f_70011d5d0c` | I |
| `0x70011d5d0c` | constructs `std::istream` base with vtable at `+0x70` | C |
| `0x70011d5d58` | destroys istream subobject then frees this | C |
| `0x70011d5dac` | constructs istream subobject at adjusted base `+0x70` | C |
| `0x70011d5e04` | destroys istream subobject at adjusted base then frees | C |
| `0x70011d5e64` | destroys streambuf subobject and frees object | C |
| `0x70011d5ed0` | forwards count at `+0x0` and data at `+0x8` to `f_70011a98e0` | I |
| `0x70011d5f70` | forwards count and data at `+0x0`/`+0x8` to `f_70011a99ac` | I |
| `0x70011d6000` | indexes 16-byte-stride array at `+0x8`, bounded by count | I |
| `0x70011d6020` | zero-initialises two words then calls `f_70011a9b54` | I |
| `0x70011d60b0` | starts pool-based teardown, tail `f_70011d6780` | I |
| `0x70011d6780` | continues teardown through pools, tail `f_70011d6e50` | I |
| `0x70011d6e50` | finishes pool release then tail `f_70011d7250` | I |
| `0x70011d7250` | vtable slot: releases subobjects at `+0x870` and `+0x109ce8` | I |
| `0x70011d78c0` | reads 32-bit counter at `+0x109c18`, clamps at 8 | I |
| `0x70011d7968` | pops entry: decrements counter at `+0x109c18`, returns slot | I |
| `0x70011d79e0` | clears flag-gated fields at `+0x108f10` and `+0x108f50` | I |
| `0x70011d7a18` | returns whether pointer at `+0x109c38` is set | I |
| `0x70011d7a30` | returns whether pointer at `+0x109c40` is set | I |
| `0x70011d7a48` | returns whether pointer at `+0x109c48` is set | I |
| `0x70011d7a60` | returns whether pointer at `+0x109c70` is set | I |
| `0x70011d7a78` | releases object at `+0x109c38` via `f_70005d4564` | I |
| `0x70011d7a90` | releases object at `+0x109c40` via `f_70005d4564` | I |
| `0x70011d7aa8` | stores new object at `+0x109c40`, caches it at `+0x720` | I |
| `0x70011d7aec` | releases object at `+0x109c48` via `f_70005d4564` | I |
| `0x70011d7b04` | releases object at `+0x109c70` via `f_70005d4564` | I |
| `0x70011d7b20` | sets up GPU state block at `+0x108ef8`, clears `+0x84` | I |
| `0x70011d8a30` | reads count at `+0x109b0` then calls `f_70005a90c4` | I |
| `0x70011d8ab0` | bounds-checks index against list at `+0xeb0` | I |
| `0x70011d8b30` | logs kick-hang diagnostic with thread-local state | C |
| `0x70011d8c0c` | validates index against `+0xeb0` then tail `f_70011d8cd0` | I |
| `0x70011d8cd0` | pushes graphics state for object at `+0x378` | I |
| `0x70011d8e88` | pops graphics state, tests pointer at `+0xd30` | I |
| `0x70011d9048` | allocates graphics memory via pool at `+0x918` | C |
| `0x70011d9194` | decodes flags at `+0x18` into two output bytes | I |
| `0x70011d96c0` | resolves named resource at `+0x458`, copies name with strncpy | I |
| `0x70011d98b8` | frees graphics resource at `+0xb0` through pools | I |
| `0x70011d9a88` | initialises named resource fields at `+0x20`, `+0x84`, `+0x9c` | I |
| `0x70011d9b68` | zero-initialises `0x80`-byte struct embedding base at `+0x198` | I |
| `0x70011d9bb0` | vtable ctor: sets vptr at `+0x1a8` then `f_70011d9bd0` | I |
| `0x70011d9bd0` | destroys node: decrements count at `+0x68`, frees payload | I |
| `0x70011d9d40` | vtable slot 1: destroy then free this | I |
| `0x70011d9d70` | attaches named child: reads head `+0x58`, compares key `+0x18` | I |
| `0x70011d9ee0` | walks table at `+0xd58` releasing three entries | I |
| `0x70011d9f30` | iterates nodes at `+0x38`, calls `f_70005477d0` on `+0xd0` | I |
| `0x70011d9f74` | formats `%d`%s key, increments counter at `+0x20` | C |
| `0x70011da370` | looks up child by name at `+0x58`, creates via `f_70011d96c0` | I |
| `0x70011da494` | resolves name then tail `f_70011da4d0` | I |
| `0x70011da4d0` | inserts named child into list at `+0x58` via `f_70011d9a88` | I |
| `0x70011da6b4` | initialises object with `0x100`-entry table at `+0xd98` | I |
| `0x70011da800` | reallocates array at `+0x18` with operator new[] and memset | I |
| `0x70011da9a0` | reallocates and zero-fills array, clears count at `+0xc` | I |
| `0x70011dab04` | inserts into 32-slot table at `+0x70` using counter `+0xc` | I |
| `0x70011dabe0` | frees list at `+0x38` and tail `f_70011daca0` | I |
| `0x70011dada0` | decodes node flags at `+0x58` into output word `+0x0` | I |
| `0x70011daeb0` | iterates list at `+0x80`, tail `f_70005c1610` | I |
| `0x70011db1d0` | lazily creates helper at `+0x140`, sets flag `+0x88` | I |
| `0x70011db260` | compares incoming set pointer with global at `+0xb98` | I |
| `0x70011db424` | constructs Flux broker, memsets `0x1e0` bytes at `+0x308` | C |
| `0x70011db5f0` | rebuilds set from table at `+0xd08`, memmoves nodes | I |
| `0x70011dbd50` | allocates and moves nodes of set at `+0xd08` | I |
| `0x70011dc170` | clears set state at `+0xbd8`, frees entries from `+0xd08` | I |
| `0x70011dc334` | allocates IDL node, logs index via `f_70012d9690` | C |
| `0x70011dc4c0` | deletes IDL node, updates free list at `+0xe08` | C |
| `0x70011dc984` | copies named entry from set at `+0xd08` into new string | I |
| `0x70011dcb90` | skips graphics allocation for entries, logs each skip | C |
| `0x70011dd17c` | forwards object at `+0x108` to `f_7000505950` | I |
| `0x70011dd190` | per-frame setup: calls `f_70012c54ec` then `f_70012d8754` | I |
| `0x70011dd55c` | dispatches broadcaster method using table at `+0xdd0` | C |
| `0x70011dd7a4` | vtable slot: destroys two members, tail `f_70006104f0` | I |
| `0x70011dd808` | vtable slot 4: allocates `0x30`-byte copy of members | I |
| `0x70011ddc6c` | invokes broadcaster method through table at `+0x2c8` | C |
| `0x70011ddf48` | allocates `0x10`-byte wrapper pointing at `+0x2c8` | I |
| `0x70011ddf88` | vtable slot: destroys members, tail `f_700061ccc0` | I |
| `0x70011ddfec` | slot 4: allocates `0x30` bytes and fills from vtable | I |
| `0x70011deae0` | destroys two members at `+0x478`, tail `f_70011deb20` | I |
| `0x70011dee54` | releases member at `+0x8` via `f_70005afbc4` | I |
| `0x70011dee7c` | runs draw setup when manager flag at `+0xf8` set | I |
| `0x70011df298` | creates `0x98`-byte shader object for DFLS_DefaultShader | C |
| `0x70011df2e0` | destroys shader pair: frees `+0x8` object, clears `+0x0` | I |
| `0x70011df3ac` | forwards member at `+0x8` to `f_70011dee7c` | I |
| `0x70011df3b8` | creates shader object from table at `+0xe68` | I |
| `0x70011df520` | invokes broadcaster methods through table at `+0x390` | C |
| `0x70011dfa28` | allocates `0x10`-byte wrapper pointing at `+0x390` | I |
| `0x70011dfa64` | slot 6: create or destroy shader by mode at `+0x10` | I |
| `0x70011dfad4` | vtable slot: destroys members, tail `f_7000607360` | I |
| `0x70011dfb38` | slot 4: allocates `0x30`-byte command object | I |
| `0x70011dfbe8` | vtable slot: destroys members, tail `f_700061ccc0` | I |
| `0x70011dfc4c` | slot 4: allocates `0x30` bytes then fills and dispatches | I |
| `0x70011e0278` | initialises command object: kind 7, vtable at `+0x490` | I |
| `0x70011e0300` | sets vptr from `+0x950` then calls `f_70011e04a0` | I |
| `0x70011e04a0` | releases render state at `+0xf8` through table at `+0xd00` | I |
| `0x70011e085c` | slot 1: destroy then free; else compares field `+0x2c` | I |
| `0x70011e08c0` | builds draw packet from state at `+0xd00` and `+0xd38` | I |
| `0x70011e1170` | finds nth set bit in occupancy mask at `+0x68` | I |
| `0x70011e1280` | finds nth set bit in occupancy mask at `+0x90` | I |
| `0x70011e1390` | finds nth set bit in occupancy mask at `+0x40` | I |
| `0x70011e14a0` | hash insert with `__next_prime` growth, tail `f_70011e1820` | I |
| `0x70011e1820` | allocates alignment-checked bucket array, tail `f_70011e1a80` | I |
| `0x70011e1c80` | destroys subobjects at `+0x100` and `+0x140` | I |
| `0x70011e1d78` | queries 3-entry table via `f_70005f6480`, returns `+0xbc8` | I |
| `0x70011e20e0` | destroys four members at `+0xc10`, tail `f_70011e2130` | I |
| `0x70011e2130` | destroys intensity members at `+0xf70`, tail `f_70011e21a0` | I |
| `0x70011e2a68` | constructs Flux broker, initialises handle at `+0xb0` | C |
| `0x70011e2ab0` | decrements reference count at `+0x58` of object `+0xb0` | I |
| `0x70011e2ba0` | compares node with global at `+0x6b8` then updates | I |
| `0x70011e2dc4` | stamps record id from `+0x4a8`, zeros fields `+0xc`..`+0x24` | I |
| `0x70011e2e48` | relinks object at `+0xb0` against global at `+0x3b0` | I |
| `0x70011e2f60` | destroys members at `+0x48` and `+0x28`, releases `+0x20` | I |
| `0x70011e3040` | recursive group walk calling Method_RecurseGroup | C |
| `0x70011e3284` | dispatches Method_Light for object at `+0xb0` | C |
| `0x70011e3308` | checks `0x41`-byte record tail, calls `f_70011efa80` | I |
| `0x70011e3734` | returns pointer to `+0xbf8` when flags at `+0xc00` allow | I |
| `0x70011e37d0` | constructs Texture-brokered object, reads flag at `+0x24` | C |
| `0x70011e39b0` | releases object at `+0x38` with refcount at `+0x58` | I |
| `0x70011e3ae0` | updates light type<=3, ORs flag byte at `+0x7c` | I |
| `0x70011e4040` | compares owner pointer with global at `+0x738`, notifies | I |
| `0x70011e4150` | copies light id from `+0x4a8` into output `+0x78` | I |
| `0x70011e421c` | packs position at `+0x58` and float at `+0x60` | I |
| `0x70011e42e4` | converts 2-float value at `+0xa4` into result `+0x9c` | I |
| `0x70011e431c` | light path for type<=3, reads and writes sub-records | I |
| `0x70011e4900` | computes spherical angles with atan2f, asinf, cosf | I |
| `0x70011e4a50` | large sample loop calling sinf and cosf | I |
| `0x70011e65d0` | initialises record: owner id `+0x4a8`, subobject at `+0x10` | I |
| `0x70011e665c` | destroys five string members at `+0x10` through `+0x48` | I |
| `0x70011e669c` | clamps and writes three components to output `x2` | I |
| `0x70011e68f4` | initialises record with id and subobject at `+0x20` | I |
| `0x70011e696c` | initialises record with id and subobject at `+0x18` | I |
| `0x70011e69e0` | applies madd chain to 3-float vector, matrix multiply | I |
| `0x70011e7b40` | computes 0.5-scaled parameter for light of type 3 | I |
| `0x70011e7df0` | normalises type at `+0x8` to 2, calls `f_70011e7b40` | I |
| `0x70011e7f00` | dispatches broadcaster methods through table at `+0xe28` | C |
| `0x70011ea240` | releases set entries from `+0xd08`, tears down `+0x58` list | I |
| `0x70011eaa14` | loads stadium `FlareNSW` assets listed at `+0xf68` | C |
| `0x70011eb134` | copy-assigns object at `+0x8` via `f_700054aabc` | I |
| `0x70011ec820` | initialises node from global `+0x3b0` and 0.1 float | I |
| `0x70011ec948` | rebuilds light rig on change, logs via `f_70011eb184` | C |
| `0x70011ecb14` | dispatches 0x1e0x0x40 grid job over lights at `+0xd30` | I |
| `0x70011ed470` | allocates and copies entries of set at `+0xd08` | I |
| `0x70011ed5c0` | indexes light array at `+0x150` with `0x18`-byte stride | I |
| `0x70011ed688` | serialises object to JSON with nlohmann calls | C |
| `0x70011ee074` | vtable slot: destroys members, tail `f_700061cd50` | I |
| `0x70011ee0d8` | slot 4: allocates `0x30`-byte object and clones members | I |
| `0x70011ee188` | slot-1 thunk: adds `0x10` to this and tail-dispatches | I |
| `0x70011ee1ec` | slot-4 thunk: allocates `0x30` bytes, runs three ctor helpers | I |
| `0x70011ee29c` | slot-1 thunk: adds `0x10` to this and tail-dispatches | I |
| `0x70011ee300` | slot-4 thunk: copies `0x30` bytes then tail `f_70011ee76c` | I |
| `0x70011ee76c` | registers four Method_Broadcaster members into table at `+0x5b8` | C |
| `0x70011ef138` | slot-2 factory: new `0x10`-byte object holding vtable`+0x5b8` | I |
| `0x70011ef174` | slot-6 factory: switches on `LD32[x1+0x10]`, new `0xb8` | I |
| `0x70011ef1e4` | slot-1 thunk: adds `0x10` to this and tail-dispatches | I |
| `0x70011ef248` | slot-4 thunk: allocates `0x30` bytes, runs three ctor helpers | I |
| `0x70011ef2f8` | slot-1 thunk: adds `0x10` to this and tail-dispatches | I |
| `0x70011ef35c` | slot-4 thunk: allocates `0x30` bytes, runs three ctor helpers | I |
| `0x70011ef40c` | slot-1 thunk returning this plus `0xbc8` | I |
| `0x70011ef4fc` | slot-4 thunk: allocates `0x30` bytes, runs three ctor helpers | I |
| `0x70011ef5ac` | slot-1 thunk: adds `0x10` to this and tail-dispatches | I |
| `0x70011ef610` | slot-4 thunk: `0x30`-byte copy with unwind path `f_7000012630` | I |
| `0x70011efa80` | grows a 64-byte-element vector, reallocating storage | I |
| `0x70011efc30` | walks container entries at `+0x58`, erasing, calls `f_7000602130` | I |
| `0x70011efdb0` | rebuilds hash table: `__next_prime` sizing then rehash | C |
| `0x70011f0190` | allocates a hash node array, then links nodes | I |
| `0x70011f03f0` | hash insert: compares key with table at `+0x3b0` | I |
| `0x70011f1314` | copy-constructs `0x30`-byte object, frees it on unwind | I |
| `0x70011f1e6c` | slot-2 factory: new `0x10`-byte object holding vtable`+0xb90` | I |
| `0x70011f1ea8` | slot-6 factory: new `0x3f0`-byte `FlareNSW` object | C |
| `0x70011f1f18` | slot-1 thunk: adds `0x10` to this and tail-dispatches | I |
| `0x70011f1f7c` | slot-4 thunk: allocates `0x30` bytes, runs three ctor helpers | I |
| `0x70011f202c` | slot-1 thunk: adds `0x10` to this and tail-dispatches | I |
| `0x70011f2090` | slot-4 thunk: allocates `0x30` bytes, runs three ctor helpers | I |
| `0x70011f2140` | slot-1 thunk: adds `0x10` to this and tail-dispatches | I |
| `0x70011f21a4` | slot-4 thunk: allocates `0x30` bytes, runs three ctor helpers | I |
| `0x70011f2254` | slot-1 thunk: adds `0x10` to this and tail-dispatches | I |
| `0x70011f22b8` | slot-4 thunk: allocates `0x30` bytes, runs three ctor helpers | I |
| `0x70011f2368` | slot-1 thunk: adds `0x10` to this and tail-dispatches | I |
| `0x70011f23cc` | slot-4 thunk: allocates `0x30` bytes, runs three ctor helpers | I |
| `0x70011f247c` | slot-1 thunk: adds `0x10` to this and tail-dispatches | I |
| `0x70011f24e0` | slot-4 thunk: allocates `0x30` bytes, runs three ctor helpers | I |
| `0x70011f2590` | slot-1 thunk: adds `0x10` to this and tail-dispatches | I |
| `0x70011f25f4` | slot-4 thunk: `0x30`-byte copy then tail `f_70006075a0` | I |
| `0x70011f27e4` | clones the `0x50`-byte sub-object pointed at `+0x40` | I |
| `0x70011f29a4` | relinks two list nodes at `+0x20`, frees the replaced | I |
| `0x70011f2ae8` | slot-2 factory: new `0x10` with vtable`+0xd98` | I |
| `0x70011f3440` | copies an 8-byte-element vector, throws via `f_7001c1fef0` | I |
| `0x70011f3730` | serialises the object to JSON and stores at `+0xd08` | C |
| `0x70011f3b3c` | slot-2 factory: new `0x10`-byte object holding vtable`+0xe28` | I |
| `0x70011f3b78` | slot-6 factory: new `0xc0` object via `f_70011e37d0` | I |
| `0x70011f3bf0` | relinks two object nodes at `+0x20`, frees the replaced | I |
| `0x70011f3d34` | slot-2 factory: new `0x10` with vtable`+0xe70` | I |
| `0x70011f3e1c` | slot-1 thunk returning this plus `0xbc8` | I |
| `0x70011f3f0c` | slot-4 thunk: allocates `0x30` bytes, runs three ctor helpers | I |
| `0x70011f3fbc` | slot-1 thunk: adds `0x10` to this and tail-dispatches | I |
| `0x70011f4020` | slot-4 thunk: allocates `0x30` bytes, runs three ctor helpers | I |
| `0x70011f40d0` | slot-1 thunk: adds `0x10` to this and tail-dispatches | I |
| `0x70011f4134` | slot-4 thunk: allocates `0x30` bytes, runs three ctor helpers | I |
| `0x70011f41e4` | slot-1 thunk: adds `0x10` to this and tail-dispatches | I |
| `0x70011f4248` | slot-4 thunk: new `0x30`, initialises `+0x4c0`, tail `f_70011f430c` | I |
| `0x70011f430c` | iterates lights, tests flag byte at `+0x5e`, gathers floats | I |
| `0x70011f4860` | destroys fields at `+0x18`/`+0x28` and deletes `+0x8` | I |
| `0x70011f4fc8` | creates a `0x88`-byte shader object via `FluxClassBroker` | C |
| `0x70011f5010` | destroys the object at `+0x8` then clears `+0x0` | I |
| `0x70011f50dc` | resolves a resource through `+0x180`/`+0x188` and forwards it | I |
| `0x70011f5120` | tail `f_70011f48e4` with pointer at `+0x8` (pixel shader) | C |
| `0x70011f5128` | resolves a resource through `+0x180`/`+0x188` and forwards it | I |
| `0x70011f5170` | lazily builds the lighting system object at `+0xd0` | I |
| `0x70011f52d8` | registers four Method_Broadcaster members at `+0xf98` | C |
| `0x70011f5c38` | slot-2 factory: new `0x10`-byte object holding vtable`+0xf98` | I |
| `0x70011f5c74` | slot-6 factory: new `0x10` then `f_70011f4fc8` | I |
| `0x70011f5ce4` | slot-1 thunk: adds `0x10` to this and tail-dispatches | I |
| `0x70011f5d48` | slot-4 thunk: allocates `0x30` bytes, runs three ctor helpers | I |
| `0x70011f5df8` | slot-1 thunk: adds `0x10` to this and tail-dispatches | I |
| `0x70011f5e5c` | slot-4 thunk: allocates `0x30` bytes, runs three ctor helpers | I |
| `0x70011f5f0c` | slot-1 thunk: adds `0x10` to this and tail-dispatches | I |
| `0x70011f5f70` | slot-4 thunk: allocates `0x30` bytes, runs three ctor helpers | I |
| `0x70011f6020` | slot-1 thunk: adds `0x10` to this and tail-dispatches | I |
| `0x70011f6084` | slot-4 thunk: `0x30`-byte copy then tail `f_70000001d0` | I |
| `0x70011f6804` | lazily constructs the singleton object at `+0xf88` | I |
| `0x70011f6960` | initialises fields `+0x10`, `+0x18` and flag `+0x70`=1 | I |
| `0x70011f6b10` | queues a deferredSimple loading-screen pass with ST32 fields | C |
| `0x70011f6cb0` | render-state submit: checks `+0xcd8` then g_pRenderState path | C |
| `0x70011f7040` | releases counters at `+0xf90`, `+0xf94` and `+0xf98` | I |
| `0x70011f7090` | atomically decrements `+0xf90`, re-increments at zero | I |
| `0x70011f70e0` | builds a command header then kicks the graphics context | I |
| `0x70011f7240` | flushes the graphics context when the flag byte is set | I |
| `0x70011f72c0` | writes a 5-byte command at `+0x130` (`0xff7f0000`, 1) | I |
| `0x70011f7370` | returns the constant 1 | I |
| `0x70011f7380` | shader-bank loader walking `0x18`-byte entries, advances `+0x10` | C |
| `0x70011f7b00` | frees and rebuilds the shader cache at `+0xd10` | I |
| `0x70011f7ce0` | rebuilds shader entry list, clears `+0x60`, frees old | I |
| `0x70011f7fb0` | sets buffer fields: pointer `+0x10`, stride*count `+0x28` | I |
| `0x70011f8044` | clears flag bit1 at `+0x5` and returns pointer `+0x10` | I |
| `0x70011f805c` | stores pointer `+0x18` and size `+0x28`, sets flag bit1 | I |
| `0x70011f80a0` | kicks a draw through g_pGpuState, lazily creating `+0xd90` | I |
| `0x70011f8190` | kicks the `+0xd30` command buffer with g_pGpuState | I |
| `0x70011f82a0` | binds buffers and submits a draw via the graphics context | I |
| `0x70011f8494` | draws instanced geometry from the `+0x109000` block | I |
| `0x70011f8f50` | wraps `f_70011f8600` with a lazy `+0xd90` command and kick | I |
| `0x70011f9030` | binds buffers via `f_70005a8b18` then kicks the context | I |
| `0x70011f9150` | scans the `+0xf8` vector and returns `LD32[+0x64]` | I |
| `0x70011f91a0` | registers a render target at `+0x158`, tail `f_70012e6794` | I |
| `0x70011f93c4` | slot-0: forwards this`+0x10` of `+0x178` via `f_70012e794c` | I |
| `0x70011f940c` | deleting destructor: calls `f_70011f93c4` then frees | I |
| `0x70011f9430` | slot-6 draw: `f_70005a9810` bind then `f_700129f0b8` | I |
| `0x70011f95f0` | slot-7 draw: `f_70011d79e0` with `f_70012fdd20`, tail `f_70012e7974` | I |
| `0x70011f98d0` | builds the draw packet at `+0x40` from `+0xd00`/`+0xd38` | I |
| `0x70011f9d2c` | slot-13: calls `f_70011f98d0` then `f_70005aa190` | I |
| `0x70011f9ff0` | slot-14 per-thread draw using bytes at +0/`+0x8` | I |
| `0x70011fa3b8` | slot-17 draw: `f_70012e7550` then a context kick | I |
| `0x70011fa49c` | slot-16 draw: `f_70012e7464` then a context kick | I |
| `0x70011fa5a4` | slot-18: tail `f_70005aa10c` with the graphics context | I |
| `0x70011fa630` | slot-19: tail `f_70005a9374` with the graphics context | I |
| `0x70011fa6bc` | slot-21: `f_70005af040` then `f_70005aa0d4` | I |
| `0x70011fa7fc` | slot-10: returns 1 when the context pointer matches | I |
| `0x70011fa874` | initialises header `+0x8`/`+0x10`/`+0x14` then calls `f_70011faab0` | I |
| `0x70011fabe0` | copies a large object graph after comparing `+0xbb0` | I |
| `0x70011fb4e0` | destroys three vertex streams at `+0x18`/`+0x58`/`+0x98` | I |
| `0x70011fb650` | walks the `LD32[+0x2d8]` entries calling `f_70005ee6e0` per item | I |
| `0x70011fc3dc` | registers two Method_Broadcaster members at `+0x230` | C |
| `0x70011fc9a8` | slot-2 factory: new `0x10`-byte object holding vtable`+0x230` | I |
| `0x70011fc9e4` | slot-6 factory: new `0x150`-byte `CardSweepPtxWear` object | C |
| `0x70011fca54` | slot-1 thunk: adds `0x10` to this and tail-dispatches | I |
| `0x70011fcab8` | slot-4 thunk: allocates `0x30` bytes, runs three ctor helpers | I |
| `0x70011fcb68` | slot-1 thunk: adds `0x10` to this and tail-dispatches | I |
| `0x70011fcbcc` | slot-4 clone writing 2 bytes at `+0x92` | I |
| `0x70011fd6b0` | destroys the `+0xb0` list walking nodes at `+0x58` | I |
| `0x70011fdb90` | loads a .tex asset, binds at `+0x78`, keeps handle `+0x98` | C |
| `0x70011fe68c` | constructs object: owner `+0x0`, counter `+0x8`, inits `+0x20`/`+0x40` | I |
| `0x70011fe710` | resets `+0x0` then compares with the value at `+0x48` | I |
| `0x70011fe7b4` | constructs second variant: owner `+0x0`, clears `+0x98` | I |
| `0x70011fe830` | appends an 8-byte element to the vector at `+0x8` | I |
| `0x70011fe940` | resolves an element at `+0x2b0`, tail `f_700054aabc` | I |
| `0x70011fe9c0` | copies one field from the `+0x8` element into the output | I |
| `0x70011fea70` | compares `+0x50` with `+0x2e0` then walks the `+0xdd8` list | I |
| `0x70011fed28` | registers a `FluxClassBroker` instance and zeroes members | C |
| `0x70011fed70` | destroys the tree at `+0x20` recursively, frees `+0x8` | I |
| `0x70011feeb0` | releases the resource tree rooted at `+0x28` | I |
| `0x70011ff070` | reloads from JSON, loads .tex, calls `f_70011ff2d0` | C |
| `0x70011ff2d0` | binds a Texture value into `+0x88`, then `f_70012084c0` | C |
| `0x70011ff480` | iterates a pointer range, destroying entries via `f_70012fdd20` | C |
| `0x70011ff5ec` | registers a class plus three sub-objects; inits maps | C |
| `0x70011ff710` | copies a struct containing three hash maps | C |
| `0x70011ff960` | frees the list at `+0xe8`/`+0xf0` until empty | I |
| `0x70011ffb50` | releases four map sub-objects at `+0x9a8`, `+0x6a8`, `+0x3a8`, `+0xa8` | I |
| `0x70011ffcac` | writes object fields as JSON at `+0x18`/`+0x8` | C |
| `0x70011ffe28` | lazily builds a string from `+0xc80` table under a guard | C |

</details>
<details>
<summary><code>0x7001200000</code> to <code>0x700123ffff</code> · 440 functions</summary>

| Address | Role | Tag |
|---|---|---|
| `0x7001200440` | per-frame update over `+0x28` children using s_fDeltaTime | C |
| `0x7001200a28` | per-frame update over `+0x28` children, pool allocates | I |
| `0x7001200b9c` | per-frame update over `+0x28` children then frees | I |
| `0x7001201bc8` | slot-2 factory: new `0x10`-byte object holding vtable`+0x330` | I |
| `0x7001201c04` | slot-6 factory: new `0x170`-byte `AssociatedObjects` instance | C |
| `0x7001201db4` | clones the `0x50`-byte sub-object pointed at `+0x40` | I |
| `0x7001201f74` | relinks two nodes at `+0x20` and frees the replaced | I |
| `0x70012020b8` | slot-2 factory then tail `f_70011fd7ec` keyed on compare | I |
| `0x700120210c` | slot-1 thunk: adds `0x10` to this and tail-dispatches | I |
| `0x7001202170` | slot-4 thunk: allocates `0x30` bytes, runs three ctor helpers | I |
| `0x7001202220` | slot-1 thunk: adds `0x10` to this and tail-dispatches | I |
| `0x7001202284` | slot-4 thunk: allocates `0x30` bytes, runs three ctor helpers | I |
| `0x7001202334` | slot-1 thunk: adds `0x10` to this and tail-dispatches | I |
| `0x7001202398` | slot-4 thunk: allocates `0x30` bytes, runs three ctor helpers | I |
| `0x7001202448` | slot-1 thunk: adds `0x10` to this and tail-dispatches | I |
| `0x70012024ac` | slot-4 thunk: `0x30`-byte copy, unwind via `f_7000012630` | I |
| `0x700120291c` | registers three Method_Broadcaster members at `+0x520` | C |
| `0x7001203198` | slot-2 factory: new `0x10`-byte object holding vtable`+0x520` | I |
| `0x70012031d4` | slot-6 factory: new `0x38`-byte object via `f_70011fed28` | I |
| `0x7001203384` | clones the `0x50`-byte sub-object pointed at `+0x40` | I |
| `0x7001203544` | relinks two nodes at `+0x20` and frees the replaced | I |
| `0x7001203688` | slot-2 factory then tail `f_70011ff070` | I |
| `0x70012036dc` | slot-1 thunk: adds `0x10` to this and tail-dispatches | I |
| `0x7001203740` | slot-4 thunk: allocates `0x30` bytes, runs three ctor helpers | I |
| `0x70012037f0` | slot-1 thunk: adds `0x10` to this and tail-dispatches | I |
| `0x7001203854` | slot-4 thunk: `0x30`-byte copy with unwind via `f_7000012630` | I |
| `0x7001203cbc` | registers four Method_Broadcaster members at `+0x6a0` | C |
| `0x70012049fc` | slot-2 factory: new `0x10`-byte object holding vtable`+0x6a0` | I |
| `0x7001204a38` | slot-6 factory: new `0xcb0`-byte object via `f_70011ff5ec` | I |
| `0x7001204aa8` | slot-1 thunk: adds `0x10` to this and tail-dispatches | I |
| `0x7001204b0c` | slot-4 thunk: allocates `0x30` bytes, runs three ctor helpers | I |
| `0x7001204bbc` | slot-1 thunk: adds `0x10` to this and tail-dispatches | I |
| `0x7001204c20` | slot-4 thunk: allocates `0x30` bytes, runs three ctor helpers | I |
| `0x7001204cd0` | slot-1 thunk: adds `0x10` to this and tail-dispatches | I |
| `0x7001204d34` | slot-4 thunk: allocates `0x30` bytes, runs three ctor helpers | I |
| `0x7001204de4` | slot-1 thunk: adds `0x10` to this and tail-dispatches | I |
| `0x7001204e48` | slot-4 thunk: `0x30`-byte copy then tail `f_70006075a0` | I |
| `0x7001205038` | clones the `0x50`-byte sub-object pointed at `+0x40` | I |
| `0x70012051f8` | relinks two nodes at `+0x20` and frees the replaced | I |
| `0x700120533c` | slot-2 factory: new `0x10` with vtable`+0x800`, rethrows | I |
| `0x7001205750` | copy-constructs a hash map: `__next_prime` then `f_70012059f0` | C |
| `0x70012058a0` | copy-constructs a second hash map | C |
| `0x70012059f0` | allocates the bucket array, throws bad_array_new_length when misaligned | C |
| `0x7001205c50` | rehashes: memcmp keys, memmove nodes, grows via `__next_prime` | C |
| `0x7001206120` | allocates the second map's bucket array | C |
| `0x7001206380` | rehashes the second map via memcmp and `f_70012067d8` | C |
| `0x70012067d8` | copies a string-keyed node: new plus memmove | C |
| `0x7001206910` | allocates and copies a vector of nodes, checks length | C |
| `0x7001206e00` | serialises members to JSON, throws with file and line | C |
| `0x7001207140` | reads JSON fields into the object at `+0xd98` | C |
| `0x7001207548` | recursively destroys a tree, then frees the `+0x20`/`+0x30` nodes | I |
| `0x70012077e0` | builds a JSON array of members for serialisation | C |
| `0x70012079d0` | assigns one object to another: copies strings and maps | I |
| `0x7001207b40` | finds-or-inserts a map node via `f_7001207c20` then copies | I |
| `0x7001207c20` | string-key lookup walking the map with strcmp | C |
| `0x7001207e54` | creates a `0x48`-byte string-keyed node with strlen/memmove | C |
| `0x7001207fc0` | compares keys with memcmp and descends the map | C |
| `0x70012084c0` | grows an 8-byte-element vector, reallocating and freeing old | C |
| `0x7001208b60` | destructor step: frees members of sub-object `+0x9b8`, tails to `f_7001208bd0` | I |
| `0x7001208bd0` | destructor step: frees members of sub-object `+0x9c8`, tails to `f_7001208c80` | I |
| `0x7001208c80` | destructor step: frees members of sub-object `+0x9d8`, tails to `f_7001208cf0` | I |
| `0x7001208cf0` | destructor step: frees members of sub-object `+0x9e8`, tails to `f_7001208d40` | I |
| `0x7001208d40` | destructor step: frees members of sub-object `+0x9f8`, tails to `f_7001208da0` | I |
| `0x7001208da0` | destructor step: frees sub-object `+0xa08` members `0x4b0-0x4d0`, tails `f_7001209030` | I |
| `0x7001209030` | destructor step: frees sub-object `+0xa18` members `0x4f0-0x510`, tails `f_70012092e0` | I |
| `0x70012092e0` | destructor step: frees sub-object `+0xa28` members, tails to `f_7001209320` | I |
| `0x7001209320` | final destructor step: frees `+0xa38` members, then tears down via `f_700120d3e0` | I |
| `0x700120a6c0` | accessor: returns this`+0xff0` | I |
| `0x700120a6d0` | accessor: returns this`+0x5a0` | I |
| `0x700120a6e0` | allocates a linked node with operator new, inserts it via `f_70005fbb40` | I |
| `0x700120a840` | lazily allocates and initialises the cached object at `+0x18` | I |
| `0x700120aa40` | lazily allocates and initialises the cached object at `+0x20` | I |
| `0x700120ac3c` | recursively frees tree nodes via `+0x0` and `+0x8`, then free | I |
| `0x700120ac80` | allocates a linked node with operator new, inserts it via `f_70005fbb40` | I |
| `0x700120ade0` | lazily allocates and initialises the cached object at `+0x18` | I |
| `0x700120afe0` | lazily allocates and initialises the cached object at `+0x20` | I |
| `0x700120b1dc` | recursively frees tree nodes via `+0x0` and `+0x8`, then free | I |
| `0x700120b220` | allocates a linked node with operator new, inserts it via `f_70005fbb40` | I |
| `0x700120b380` | lazily allocates and initialises the cached object at `+0x18` | I |
| `0x700120b580` | lazily allocates and initialises the cached object at `+0x20` | I |
| `0x700120b77c` | recursively frees tree nodes via `+0x0` and `+0x8`, then free | I |
| `0x700120b7c0` | allocates a linked node with operator new, inserts it via `f_70005fbb40` | I |
| `0x700120b920` | lazily allocates and initialises the cached object at `+0x18` | I |
| `0x700120bb20` | lazily allocates and initialises the cached object at `+0x20` | I |
| `0x700120bd1c` | recursively frees tree nodes via `+0x0` and `+0x8`, then free | I |
| `0x700120bd60` | allocates a linked node with operator new, inserts it via `f_70005fbb40` | I |
| `0x700120bec0` | lazily allocates and initialises the cached object at `+0x18` | I |
| `0x700120c0c0` | lazily allocates and initialises the cached object at `+0x20` | I |
| `0x700120c2bc` | recursively frees tree nodes via `+0x0` and `+0x8`, then free | I |
| `0x700120c300` | allocates a linked node with operator new, inserts it via `f_70005fbb40` | I |
| `0x700120c460` | lazily allocates and initialises the cached object at `+0x18` | I |
| `0x700120c660` | lazily allocates and initialises the cached object at `+0x20` | I |
| `0x700120c85c` | recursively frees tree nodes via `+0x0` and `+0x8`, then free | I |
| `0x700120c8a0` | allocates a linked node with operator new, inserts it via `f_70005fbb40` | I |
| `0x700120ca00` | lazily allocates and initialises the cached object at `+0x18` | I |
| `0x700120cc00` | lazily allocates and initialises the cached object at `+0x20` | I |
| `0x700120cdfc` | recursively frees tree nodes via `+0x0` and `+0x8`, then free | I |
| `0x700120ce40` | allocates a linked node with operator new, inserts it via `f_70005fbb40` | I |
| `0x700120cfa0` | lazily allocates and initialises the cached object at `+0x18` | I |
| `0x700120d1a0` | lazily allocates and initialises the cached object at `+0x20` | I |
| `0x700120d39c` | recursively frees tree nodes via `+0x0` and `+0x8`, then free | I |
| `0x700120d3e0` | allocates a linked node with operator new, inserts it via `f_70005fbb40` | I |
| `0x700120d540` | lazily allocates and initialises the cached object at `+0x18` | I |
| `0x700120d740` | lazily allocates and initialises the cached object at `+0x20` | I |
| `0x700120d93c` | recursively frees tree nodes via `+0x0` and `+0x8`, then free | I |
| `0x700120da90` | destroys members `+0x8`/`+0x10` and releases the ref-counted `+0x0` | I |
| `0x700120dcc8` | null-checks `+0x208`, initialises render state, writes `+0x1f0` | I |
| `0x700120de90` | null-checks `+0x208` then long render-state path, frees buffer | I |
| `0x700120eb3c` | allocates `0x10` bytes and stores this`+0x9b0` | I |
| `0x700120eb78` | type switch: constructs the `0x38`-byte line-width command or frees it | C |
| `0x700120ebe8` | dispatch thunk: loads vtable `+0x228` entry, tails `f_70006071b0` | I |
| `0x700120ec4c` | allocates a `0x30`-byte callable wrapping the member at `+0x20` | I |
| `0x700120ecfc` | dispatch thunk: loads vtable `+0x228` entry, tails `f_70006072d0` | I |
| `0x700120ed60` | allocates a `0x30`-byte callable wrapping the member at `+0x20` | I |
| `0x700120ee10` | dispatch thunk: loads vtable `+0x228` entry, tails `f_700061ccc0` | I |
| `0x700120ee74` | allocates a `0x30`-byte callable wrapping the member at `+0x20` | I |
| `0x700120f064` | allocates a `0x50`-byte callable comparing member `+0x40` via `f_700120f224` | I |
| `0x700120f224` | compares two objects' `+0x20` members and frees temporaries | I |
| `0x700120f368` | allocates `0x10` bytes and stores this`+0xad8` | I |
| `0x700120fde0` | releases `+0x10`/`+0x18` resources, tails to `f_70005c1610` | I |
| `0x70012100d4` | releases `+0x10`/`+0x18` then loads a .tex texture via `f_70012f73a0` | C |
| `0x7001210c40` | graphics submit path gated by flag `+0x48`, waits with 'hang in kick' | C |
| `0x7001211998` | allocates `0x10` bytes and stores this`+0xb68` | I |
| `0x70012119d4` | type switch: creates the `0xe0`-byte '<empty>' text item or frees it | C |
| `0x7001211b84` | allocates a `0x50`-byte callable comparing member `+0x40` via `f_7001211d44` | I |
| `0x7001211d44` | compares two objects' `+0x20` members and frees temporaries | I |
| `0x7001211e88` | allocates `0x10` bytes at this`+0xbe8`, compares type ids via `f_700120fb00` | I |
| `0x7001211edc` | dispatch thunk: loads vtable `+0x228` entry, tails `f_700061ccc0` | I |
| `0x7001211f40` | allocates a `0x30`-byte callable wrapping the member at `+0x20` | I |
| `0x7001211ff0` | dispatch thunk: loads vtable `+0x228` entry, tails `f_70006072d0` | I |
| `0x7001212054` | allocates a `0x30`-byte callable wrapping the member at `+0x20` | I |
| `0x7001212104` | dispatch thunk: loads vtable `+0x228` entry, tails `f_70006104f0` | I |
| `0x7001212168` | allocates a `0x30`-byte callable, returns pointer this`+0xbf0` | I |
| `0x7001212950` | constructs the ps5/`Gen5FieldTextures` object and zeroes its fields | C |
| `0x7001212bc0` | destructor: releases `+0xd0`/`+0xd8` and frees owned buffers | I |
| `0x7001213754` | constructs the `G5ScreenBloom` post-effect object | C |
| `0x7001213860` | destroys the bloom object: resets `+0x20` container, walks `+0x18` list | I |
| `0x7001213d34` | clears flag `+0x14`, binds `LightRig` and Camera from `+0x18` | C |
| `0x7001213de8` | applies render-state settings when the `+0x14` flag is dirty | I |
| `0x7001214948` | allocates `0x10` bytes and stores this`+0xd48` | I |
| `0x7001214984` | type switch: creates the `0x180`-byte Gen5 field-textures object or destroys it | C |
| `0x70012149f4` | dispatch thunk: loads vtable `+0x228` entry, tails `f_700061ccc0` | I |
| `0x7001214a58` | allocates a `0x30`-byte callable wrapping the member at `+0x20` | I |
| `0x7001214b08` | dispatch thunk: loads vtable `+0x228` entry, tails `f_70006075a0` | I |
| `0x7001214b6c` | allocates a `0x30`-byte callable wrapping the member at `+0x20` | I |
| `0x7001214c1c` | dispatch thunk: loads vtable `+0x228` entry, tails `f_70006072d0` | I |
| `0x7001214c80` | allocates a `0x30`-byte callable wrapping the member at `+0x20` | I |
| `0x7001214d30` | dispatch thunk: loads vtable `+0x228` entry, tails `f_70006104f0` | I |
| `0x7001214d94` | allocates a `0x30`-byte callable, then a 707-op body ending in free | I |
| `0x7001215c18` | allocates `0x10` bytes and stores this`+0xeb8` | I |
| `0x7001215c54` | type switch: creates the `0xc8`-byte `G5ScreenBloom` or frees it | C |
| `0x7001215cc4` | dispatch thunk: loads vtable `+0x228` entry, tails `f_700061ccc0` | I |
| `0x7001215d28` | allocates a `0x30`-byte callable wrapping the member at `+0x20` | I |
| `0x7001215dd8` | dispatch thunk: loads vtable `+0x228` entry, tails `f_70006075a0` | I |
| `0x7001215e3c` | allocates a `0x30`-byte callable wrapping the member at `+0x20` | I |
| `0x7001215eec` | dispatch thunk: loads vtable `+0x228` entry, tails `f_70006072d0` | I |
| `0x7001215f50` | allocates a `0x30`-byte callable wrapping the member at `+0x20` | I |
| `0x7001216000` | dispatch thunk: loads vtable `+0x228` entry, tails `f_70006104f0` | I |
| `0x7001216064` | allocates a `0x30`-byte callable, 566-op body, tails `f_70005c1610` | I |
| `0x7001216bc8` | initialises object: constructs base `f_7001218c50`, zeroes `+0x8`/`+0x10` | I |
| `0x7001216c00` | releases the ref-counted object at `+0x0` and clears it | I |
| `0x7001216cbc` | compares type id from `+0x678`, logs 'no `FluxAttributeConversion`' on mismatch | C |
| `0x7001216f6c` | constructs via `f_7001218e10` and clears the container with `f_70005f4f50` | I |
| `0x7001216fac` | lazily creates the object at `+0x428` and returns it | I |
| `0x7001217130` | returns cached item at `+0xf88`, creating via `f_7001216fac` when flagged | I |
| `0x7001217178` | enumerates Method_Broadcaster members from `+0xe0` via `f_70005f98f4` | C |
| `0x7001217a28` | allocates `0x10` bytes and stores this`+0x28` | I |
| `0x7001217a64` | type switch: creates the `0x18`-byte object or releases it | I |
| `0x7001217c14` | allocates a `0x50`-byte callable comparing member `+0x40` via `f_7001217dd4` | I |
| `0x7001217dd4` | compares two objects' `+0x20` members and frees temporaries | I |
| `0x7001217f18` | allocates `0x10` bytes and stores this`+0xa8` | I |
| `0x7001217f54` | JSON writer: picks `f_700061bf60` or `f_700061bda0` for the value | C |
| `0x7001217f80` | dispatch thunk: loads vtable `+0x228` entry, tails `f_70006104f0` | I |
| `0x7001217fe4` | allocates a `0x30`-byte callable wrapping the member at `+0x20` | I |
| `0x7001218094` | dispatch thunk: loads vtable `+0x228` entry, tails `f_7000607480` | I |
| `0x70012180f8` | allocates a `0x30`-byte callable, 208-op body, tail `f_7000012630` | I |
| `0x700121855c` | forwards member `+0x430` and a stack value to `f_7001218580` | I |
| `0x7001218784` | dispatch thunk: loads vtable `+0x228` entry, tails `f_7000607480` | I |
| `0x70012187e8` | allocates a `0x30`-byte callable, 566-op body, tails `f_70005c1610` | I |
| `0x7001219348` | constructs via `f_700121b6c0` and zeroes `+0x28`/`+0x50`/`+0x58` | I |
| `0x70012193c0` | releases `+0x50`/`+0x68` members and the ref-counted object at `+0x0` | I |
| `0x700121948c` | writes the object's `+0x10` and `+0x50` fields into JSON | C |
| `0x7001219620` | large reflection read: checks type id at `+0x10`, builds record `f_7001219c80` | I |
| `0x7001219c80` | initialises a record: copies the `+0x4a8` dword to `+0x8` | I |
| `0x7001219d00` | updates the list entry at `+0xdd8` matching the `+0x50` key | I |
| `0x7001219f1c` | binds the texture id at `+0x5c` as 'ball-normal' | C |
| `0x7001219f30` | enumerates reflected members from `+0x228` over the `+0xe0` list | I |
| `0x700121aa88` | allocates `0x10` bytes and stores this`+0x228` | I |
| `0x700121aac4` | type switch: creates the `0x70`-byte object or releases it | I |
| `0x700121ac74` | allocates a `0x50`-byte callable comparing member `+0x40` via `f_700121ae34` | I |
| `0x700121ae34` | compares two objects' `+0x20` members and frees temporaries | I |
| `0x700121af78` | allocates `0x10` bytes at this`+0x2a8` then writes JSON | I |
| `0x700121afcc` | dispatch thunk: loads vtable `+0x228` entry, tails `f_70006104f0` | I |
| `0x700121b030` | allocates a `0x30`-byte callable wrapping the member at `+0x20` | I |
| `0x700121b0e0` | dispatch thunk: loads vtable `+0x228` entry, tails `f_70006071b0` | I |
| `0x700121b144` | allocates a `0x30`-byte callable wrapping the member at `+0x20` | I |
| `0x700121b1f4` | dispatch thunk: loads vtable `+0x228` entry, tails `f_7000607480` | I |
| `0x700121b258` | allocates a `0x30`-byte callable, 426-op body, tails `f_70005c1610` | I |
| `0x700121bb08` | constructs via `f_700121d480`, sets float defaults -0.5 and 0.5 | I |
| `0x700121bbe0` | releases the `+0x28` member and the ref-counted object at `+0x0` | I |
| `0x700121bca0` | copies a record after checking the type id from the `+0x678` table | I |
| `0x700121bd70` | enumerates reflected members stored from `+0x3e0` over the `+0xe0` list | I |
| `0x700121c828` | allocates `0x10` bytes and stores this`+0x3e0` | I |
| `0x700121c864` | type switch: creates the `0x30`-byte object or releases it | I |
| `0x700121ca14` | allocates a `0x50`-byte callable comparing member `+0x40` via `f_700121cbd4` | I |
| `0x700121cbd4` | compares two objects' `+0x20` members and frees temporaries | I |
| `0x700121cd18` | allocates `0x10` bytes and stores this`+0x460` | I |
| `0x700121cd54` | JSON writer: dispatches to `f_700121d640` or `f_700121d800` | C |
| `0x700121cd80` | dispatch thunk: loads vtable `+0x228` entry, tails `f_70006104f0` | I |
| `0x700121cde4` | allocates a `0x30`-byte callable wrapping the member at `+0x20` | I |
| `0x700121ce94` | dispatch thunk: loads vtable `+0x228` entry, tails `f_7000607510` | I |
| `0x700121cef8` | allocates a `0x30`-byte callable wrapping the member at `+0x20` | I |
| `0x700121cfa8` | dispatch thunk: loads vtable `+0x228` entry, tails `f_7000607480` | I |
| `0x700121d00c` | allocates a `0x30`-byte callable then copies `0x122` bytes | I |
| `0x700121d800` | JSON reader building the object through nlohmann json and `+0x2a` flag | C |
| `0x700121ddc0` | destroys the object behind `+0x0`, including its `+0x28` part | I |
| `0x700121e0d0` | releases the `+0x28` object's buffers and resets its container | I |
| `0x700121e2b4` | writes the `+0x8` JSON attributes via `f_7001222ee0` | C |
| `0x700121f040` | reads the Engine::ePrecompiledBlending attribute and converts it | C |
| `0x700121f7b0` | initialises a record: `+0x4a8` dword to `+0x8`, sets `+0x28`/`+0x48` | I |
| `0x700121f830` | sets flag `+0x2a`, rebuilds buffers via `f_700121e0d0` and `f_7001223660` | I |
| `0x700121f990` | linear search of the `+0x68` list for the id at `+0x8` | I |
| `0x700121f9f0` | returns cached `+0x80` value, else rebuilds via `f_7001223838` | I |
| `0x70012200d0` | rebuilds the `+0x0`/`+0x28` object via `f_70005d4440`, frees the old | I |
| `0x7001220310` | empty body: does nothing and returns | H |
| `0x7001220320` | sets up and submits a render pass, writing flag `+0x1ed` | C |
| `0x7001220c50` | reads the `CameraBase` at `+0x18` and updates camera state | C |
| `0x700122121c` | enumerates reflected members from `+0x598` over the `+0xe0` list | I |
| `0x7001221fc8` | allocates `0x10` bytes and stores this`+0x598` | I |
| `0x7001222004` | type switch: creates the `0x158`-byte object or destroys it | I |
| `0x70012221b4` | allocates a `0x50`-byte callable comparing member `+0x40` via `f_7001222374` | I |
| `0x7001222374` | compares two objects' `+0x20` members and frees temporaries | I |
| `0x70012224b8` | allocates `0x10` bytes at this`+0x618` then writes JSON | I |
| `0x700122250c` | dispatch thunk: loads vtable `+0x228` entry, tails `f_70006104f0` | I |
| `0x7001222570` | allocates a `0x30`-byte callable wrapping the member at `+0x20` | I |
| `0x7001222620` | dispatch thunk: loads vtable `+0x228` entry, tails `f_700061ccc0` | I |
| `0x7001222684` | allocates a `0x30`-byte callable wrapping the member at `+0x20` | I |
| `0x7001222734` | dispatch thunk: loads vtable `+0x228` entry, tails `f_70006072d0` | I |
| `0x7001222798` | allocates a `0x30`-byte callable wrapping the member at `+0x20` | I |
| `0x7001222848` | dispatch thunk: loads vtable `+0x228` entry, tails `f_700061cd50` | I |
| `0x70012228ac` | allocates a `0x30`-byte callable then copies `0x122` bytes | I |
| `0x70012230a0` | JSON read path: copies `0x122` bytes then tails to `f_70012234e0` | C |
| `0x70012234e0` | builds the JSON object for reflection via `f_7000013438` | C |
| `0x7001223660` | grows a `std::vector:` operator new, capacity math, length check | C |
| `0x700122397c` | guarded singleton accessor returning the pointer at `+0xb18` | I |
| `0x7001223b74` | guarded first-use constructor: zeroes `+0x50`, calls `f_7001243a70` | I |
| `0x7001223c70` | allocates a `0x38`-byte object and dispatches a virtual from `+0x638` | I |
| `0x7001223ce4` | copies the `+0x40` pointer into `+0x48` and frees it | I |
| `0x7001224094` | lazily builds the Options object at `+0x360`, tails `f_70013e17f0` | C |
| `0x7001224780` | inserts an element at `+0x10` then redraws via `f_7001224898` | I |
| `0x7001224898` | draws the `ImGui` widget for the item at `+0x690` | C |
| `0x7001224c24` | checks the `+0x38` index, then inserts and redraws the item | I |
| `0x7001224c9c` | copies the dwords `+0x38`/`+0x3c`/`+0x40` to the destination | I |
| `0x7001225268` | reads objectLoaded/defaultState/eventPacket/clipChildren from the UI node | C |
| `0x7001225850` | hides the kitkat/pointer.bmp cursor when flag `+0x78` is set | C |
| `0x7001225868` | renders the UI overlay when `+0x78` is set, using `GraphicsContext` | I |
| `0x7001225a1c` | draws the panel with float rect math when `+0x78` is set | I |
| `0x7001225e64` | forwards a position pair to the panel draw `f_7001225a1c` | I |
| `0x7001225f88` | tests byte at `+0x78` then calls `f_70012fbc20` and `f_70012fcae4` | I |
| `0x70012260f0` | guards on `+0x78`, allocates and registers via `f_70012fbc20` | I |
| `0x70012263a0` | sets byte at `+0x389` and reads Engine g_pGpuState `+0xd30` | I |
| `0x7001226b98` | render-before-players pass writing 32-bit entries at indexed offsets | I |
| `0x7001227084` | frees the object at `+0x38` after reading byte `+0x790` | I |
| `0x70012270f0` | orders two objects by their `+0x20` keys | I |
| `0x700122722c` | orders two objects by their `+0x20` keys | I |
| `0x7001227368` | compares `+0x20` keys, ties forward to `f_70012274b8` | I |
| `0x70012274bc` | grows vector: allocates, memmoves elements, frees old storage | I |
| `0x7001227620` | operator new(`0x10`) clone storing class pointer `+0x7e8` | I |
| `0x7001227680` | operator new(`0x10`) clone storing class pointer `+0x830` | I |
| `0x7001227710` | operator new(`0x10`) clone storing class pointer `+0x878` | I |
| `0x7001227774` | operator new(`0x20`) then float divide of stored vectors | I |
| `0x7001227b40` | clears `+0xc` and fills the struct via `f_70011e669c` | I |
| `0x7001227ce0` | allocates a 4-element buffer and appends the <empty> label | C |
| `0x7001227d94` | extracts a colour byte, scales to float, calls `f_70012b4490` | I |
| `0x7001227dd8` | extracts a colour byte, scales to float, calls `f_70012b56c0` | I |
| `0x7001227e1c` | closes the render-state guard and appends an <empty> entry | C |
| `0x7001227f40` | render-state guard with `x1` forwarded to `f_70012b36b0` | I |
| `0x7001228070` | builds a render entry: `f_700119ffc4` then `f_70012b3990` | I |
| `0x7001228210` | builds a render entry with default colour 1.0 and 0.0 | I |
| `0x70012283d0` | builds a four-point draw entry from `x1` and `x3` | I |
| `0x70012286e0` | draws probe instances via `f_7001228510` and `f_70012283d0` | I |
| `0x7001228900` | rotates probe points with cosf/sinf then submits `f_7001227e1c` | C |
| `0x7001228a20` | allocates a vector and fills it with cosf/sinf rotated points | C |
| `0x7001228c00` | rotates points with cosf/sinf then appends via `f_70012b36b0` | C |
| `0x7001228da0` | large probe draw path: builds vectors then submits render entries | I |
| `0x7001229580` | builds a buffer via `f_7001228a20` and appends an <empty> entry | C |
| `0x7001229980` | one-time static init writing ints at `+0x78` and `+0x80` | C |
| `0x7001229e80` | rotates with cosf/sinf, compares floats, submits `f_70012b3990` | C |
| `0x700122a420` | builds a rotated quad with cosf/sinf and `f_70012b3d00` | C |
| `0x700122a5d0` | builds rotated geometry with cosf/sinf across 199 ops | C |
| `0x700122a948` | sets constant float params and tails `f_700122a420` with count 8 | I |
| `0x700122a9b0` | sets 0.25 and 0.9 float params, tails `f_700122a5d0` | I |
| `0x700122aa40` | interpolates floats from `x0` fields and stores into `x4` | I |
| `0x700122ac70` | loads a vec3 from `x2` and calls `f_700122aa40` | I |
| `0x700122ad70` | validates input with `f_70013efe54` and branches on its flag | I |
| `0x700122ae64` | qsort comparator computing cross and dot products | C |
| `0x700122aff0` | double comparator returning -1, 0 or 1 | I |
| `0x700122b008` | float vector math storing an interpolant and zero into `x2` | I |
| `0x700122b09c` | validates with `f_70013efe54` then fills via `f_70011e669c` | I |
| `0x700122b2fc` | acquires the graphics context and stores `0xffff` at `+0x8` | I |
| `0x700122b5e0` | checks the engine singleton and thread-local slot `0x11c0` | I |
| `0x700122b670` | reads `+0x298` and submits via `f_70012a2284`, tail `f_70005bd170` | I |
| `0x700122b720` | divides the int at `+0xa8` by the float at `+0x80` | I |
| `0x700122b740` | grows a vector of 24-byte elements using magic `0xaaab` | I |
| `0x700122b8b0` | writes matrix rows with 1.0 and 0.5 constants | I |
| `0x700122b9e0` | solid-angle math using acos, cos, cbrt and sqrt | C |
| `0x700122bc90` | computes lengths and angles with sqrt and `f_700122b9e0` | C |
| `0x700122c26c` | lazily initialises a singleton under `__cxa_guard_acquire` | C |
| `0x700122c3e0` | allocates `0x48` bytes then constructs via `f_70012424d0` | I |
| `0x700122c7b0` | allocates a `0x190`-byte object and constructs it | I |
| `0x700122c7f4` | constructor: `f_70012424d0` then zeroes `+0x10` through `+0x50` | I |
| `0x700122c970` | destructor: calls `f_700122c878` then frees the object | I |
| `0x700122d394` | advances the counter at `+0xe8` modulo 8, then reads `+0xec` | I |
| `0x700122d6e8` | sums two 3-vectors at +0/+8/`+0x10` and scales by 0.5 | I |
| `0x700122da50` | compares `x3+0x10` with the `+0x7d8` singleton, calls `f_700122dd10` | I |
| `0x700122dd10` | large handler: allocates arrays, builds via `f_7001230d24`, frees | I |
| `0x700122e47c` | builds call arguments from `+0x6b8`/`+0x5a0` and calls `f_7001245330` | I |
| `0x700122e510` | returns 0 | I |
| `0x700122e520` | compares `+0xe0` with the `+0x7f8` singleton then runs cleanup | I |
| `0x700122e700` | destroys the list at `+0x70`, stores vtable from `+0xc30` | I |
| `0x700122e770` | compares `+0xe0` with `+0x7d0` then calls `f_700122dd10` | I |
| `0x700122ea0c` | stores `x1` or the `+0x148` default at `+0x178`, calls `f_700122dd10` | I |
| `0x700122eca0` | copies a basic_string into `+0x38` and resizes a vector | I |
| `0x700122f038` | computes box corner deltas from four vectors at `+0x0`..`+0x18` | I |
| `0x7001230ba0` | grows a vector of 24-byte elements and rebuilds entries | I |
| `0x7001230d24` | fma matrix products into `x1`, clears `+0x5c` | I |
| `0x7001230e50` | matches a name with strlen and memcmp then calls `f_7001230f30` | C |
| `0x7001230f30` | returns whether the object id at `+0x28` equals `x1` | I |
| `0x7001230fe0` | sorts a vector with qsort then rebuilds and reallocates | C |
| `0x70012317a0` | compares two 3-vectors at `x8+0x2c`/`+0x34`/`+0x3c` | I |
| `0x7001231810` | builds geometry arrays with `f_7001a20100`/`f_7001a20840` and frees | I |
| `0x7001231be0` | subtracts 3-vectors at `+0x2c` and runs a long processing path | I |
| `0x7001232640` | creates a named object through the memory pools (basic_string) | I |
| `0x7001232820` | copies a manipulator vector, constructs boxToolNearFarPlaneManipulator | C |
| `0x7001232fe0` | parses a number with strtoul and sets the flag at `+0x144` | C |
| `0x7001233098` | fills a `0x20`-byte descriptor from `+0x5a0` and `+0x608` | I |
| `0x70012330bc` | fills a descriptor from `+0x5a0` and `+0x588` | I |
| `0x70012330e0` | fills a descriptor from `+0x5a0` and `+0x590` | I |
| `0x7001233104` | fills a descriptor from `+0x5a0` and `+0x598` | I |
| `0x7001233128` | fills a descriptor from `+0x5a0` and `+0x5b0` | I |
| `0x700123314c` | fills a descriptor from `+0x5a0` and `+0x5c0` | I |
| `0x7001233170` | fills a descriptor from `+0x5a0` and `+0x5f8` | I |
| `0x7001233194` | fills a descriptor from `+0x5a0` and `+0x5b8` | I |
| `0x70012331b8` | fills a descriptor from `+0x5a0` and `+0x5a8` | I |
| `0x70012331dc` | fills a descriptor from `+0x5a0` and `+0x600` | I |
| `0x7001233200` | fills a descriptor from `+0x5a0` and `+0x610` | I |
| `0x7001233230` | destructor freeing the `+0x70` list via `f_7000602130` | I |
| `0x700123329c` | copies floats from `+0x320`..`+0x334` and adds an offset into `x3` | I |
| `0x700123355c` | fills `x2` with a transform from `+0xbc0` and fma | I |
| `0x7001233838` | allocates `0x20` bytes, stores vtable `+0x968`, calls `f_70012338e0` | I |
| `0x70012338e0` | vector insert: allocates, memmoves elements, frees old block | I |
| `0x7001234460` | allocates `0x48` bytes then constructs via `f_70012424d0` | I |
| `0x70012347f0` | allocates a `0xe8`-byte object and constructs it | I |
| `0x7001234834` | constructor: `f_70012424d0` then zeroes `+0x10` through `+0x50` | I |
| `0x7001234958` | destructor: calls `f_70012348b8` then frees the object | I |
| `0x7001234980` | increments the counter at `+0x40` and compares with `+0xb8` | I |
| `0x7001234a50` | one-time init registering via `f_700122b2fc` and `f_7001228070` | I |
| `0x7001234c7c` | tests `x3+0x10` against singleton pointers `+0x468` and `+0x470` | I |
| `0x7001234ca8` | returns 0 | I |
| `0x7001234cb0` | returns 1 when `+0x38` is null, else runs the teardown chain | I |
| `0x7001234e88` | builds a call from `+0xcd0`/`+0xcd8` and calls `f_7001245330` | I |
| `0x7001234f20` | looks up `PropInstance` and creates it via `f_70012260f0` | C |
| `0x7001235290` | rebuilds the saved object graph via `f_70012369e0` and `f_70012353c0` | I |
| `0x70012364f4` | checks `+0x38` then processes via `f_70012369e0`, `f_700123329c` | I |
| `0x7001236620` | compares `+0x20` with the `+0x7f0` singleton then calls `f_70019f2af8` | I |
| `0x700123722c` | fills a descriptor from `+0xcd0` and `+0xd20` | I |
| `0x7001237250` | fills a descriptor from `+0xcd0` and `+0xca8` | I |
| `0x7001237274` | fills a descriptor from `+0xcd0` and `+0xcb0` | I |
| `0x7001237298` | fills a descriptor from `+0xcd0` and `+0xcb8` | I |
| `0x70012372bc` | fills a descriptor from `+0xcd0` and `+0xcc0` | I |
| `0x70012372e0` | fills a descriptor from `+0xcd0` and `+0xce0` | I |
| `0x7001237304` | fills a descriptor from `+0xcd0` and `+0xd08` | I |
| `0x7001237328` | fills a descriptor from `+0xcd0` and `+0xcc8` | I |
| `0x700123734c` | fills a descriptor from `+0xcd0` and `+0xcd8` | I |
| `0x7001237370` | fills a descriptor from `+0xcd0` and `+0xd10`, then frees | I |
| `0x7001237398` | allocates `0x20` bytes, stores vtable `+0x9f0` | I |
| `0x70012378f0` | allocates a `0x210`-byte object, constructs via `f_700124bdd4` | I |
| `0x7001237d2c` | zeroes transform fields at `+0x180` and sets a 1.0 row | I |
| `0x7001237e6c` | fills `x21` with floats at `+0x30` and `+0x38` | I |
| `0x7001238284` | destructor: calls `f_7001253620` then frees the object | I |
| `0x70012382a8` | copies `x1+0x30` into `+0x90` under guard-initialised state | C |
| `0x7001238548` | builds a 4x4 matrix from vec3s at `x1` `+0x0`..`+0x18` | I |
| `0x7001238c50` | allocates a `0x118`-byte object and constructs it | I |
| `0x7001238c94` | constructor: `f_70012424d0` then zeroes `+0x10` through `+0xf0` | I |
| `0x7001238cf0` | destructor: frees `+0x60` then calls `f_7001242680` | I |
| `0x7001238d30` | destructor: calls `f_7001238cf0` then frees the object | I |
| `0x7001239760` | advances the counter at `+0xa8` modulo 8, reads `+0xac` | I |
| `0x7001239bd0` | scans a list formatting names with `%s` (`%d`) | C |
| `0x7001239cb0` | scans the `+0x60` list via `f_7001239bd0` and `%s` (`%d`) | C |
| `0x7001239d80` | clears the flag at `+0x114` and calls `f_7001239e60` | I |
| `0x7001239e60` | allocates arrays and builds via `f_7001230d24`, stores `+0x38` | I |
| `0x700123a140` | returns 1 when `+0xa0` is null, else runs the teardown chain | I |
| `0x700123a3b0` | sets the byte at `+0x114` after a `f_7001245330` call | I |
| `0x700123a44c` | checks `+0xa0` against the `+0xc48` singleton, then processes | I |
| `0x700123ad50` | matches a name with strlen and memcmp then calls `f_700123ae30` | C |
| `0x700123ae30` | returns whether the object id at `+0x28` equals `x1` | I |
| `0x700123aee0` | grows a vector of 24-byte elements and frees the old | I |
| `0x700123b070` | sorts a vector with qsort then rebuilds and reallocates | C |
| `0x700123b820` | compares two 3-vectors at `x8+0x2c`/`+0x34`/`+0x3c` | I |
| `0x700123b890` | builds geometry arrays with `f_7001a20100`/`f_7001a20840` and frees | I |
| `0x700123bc60` | subtracts vectors at `+0x2c` then runs a long processing path | I |
| `0x700123cb14` | parses with strtoul and sets the flag at `+0x115` | C |
| `0x700123cbc4` | fills a descriptor from `+0xc38` and `+0xc60` | I |
| `0x700123cbe8` | fills a descriptor from `+0xc38` and `+0xbf8` | I |
| `0x700123cc0c` | fills a descriptor from `+0xc38` and `+0xc10` | I |
| `0x700123cc30` | fills a descriptor from `+0xc38` and `+0xc20` | I |
| `0x700123cc54` | fills a descriptor from `+0xc38` and `+0xc48` | I |
| `0x700123cc78` | fills a descriptor from `+0xc38` and `+0xc50` | I |
| `0x700123cc9c` | fills a descriptor from `+0xc38` and `+0xc28` | I |
| `0x700123ccc0` | fills a descriptor from `+0xc38` and `+0xc40` | I |
| `0x700123cce4` | fills a descriptor from `+0xc38` and `+0xc58` | I |
| `0x700123cd08` | fills a descriptor from `+0xc38` and `+0xc68`, then frees | I |
| `0x700123cd30` | allocates `0x20` bytes, stores vtable `+0xb20` | I |
| `0x700123d670` | allocates a `0x38`-byte object and constructs it | I |
| `0x700123d6b4` | constructor: `f_70012424d0`, `f_7001244194`, zeroes `+0x10`..`+0x30` | I |
| `0x700123d76c` | constructor: sets vtable `+0xb48` and calls `f_7001245330` | I |
| `0x700123d810` | destructor: calls `f_700123d76c` then frees the object | I |
| `0x700123d840` | `ImGui` panel: builds widgets with Dear `ImGui` and renders | C |
| `0x700123e0d0` | allocates `0x20` bytes, stores vtable `+0xbd0` | I |
| `0x700123e580` | allocates a `0x190`-byte object and constructs it | I |
| `0x700123e5c4` | constructor: sets vtable `+0x950` and calls `f_700123f918` | I |
| `0x700123e654` | constructor: sets vtable `+0x950` and calls `f_700123f904` | I |
| `0x700123e6c8` | destructor: calls `f_700123e654` then frees the object | I |
| `0x700123e740` | update handler: `f_70012655e0`, `f_7001264d30`, tail `f_7001265ae0` | I |
| `0x700123ec84` | draws via `f_7001265c40` under a one-time guard init | C |
| `0x700123f260` | allocates a `0xb0`-byte object and constructs it | I |
| `0x700123f2a4` | constructor: sets vtable `+0x988`, zeroes `+0x98`, stores `+0xac` | I |
| `0x700123f2ec` | destructor: releases `+0x98` then calls `f_7001264560` | I |
| `0x700123f328` | destructor: calls `f_700123f2ec` then frees the object | I |
| `0x700123f350` | draw handler: binds the graphics context and calls `f_70017be838` | I |
| `0x700123f664` | clears the byte at `+0xa8` and calls `f_7001264650` | I |
| `0x700123f684` | allocates `0x20` bytes, stores vtable `+0xd38` | I |
| `0x700123f904` | setter: stores `x1` at `+0x8` only when it changed | I |
| `0x700123f918` | initialises camera range floats at `+0x14`/`+0x20`/`+0x30`, tails `f_7001240480` | I |
| `0x700123f994` | computes the angle between two vectors with atan2f/acosf | C |
| `0x700123faa4` | destructor: calls `f_700123faa0` then frees the object | I |
| `0x700123fad0` | builds a rotated result with sinf/cosf then `f_70013ea228` | C |
| `0x700123fdf0` | sets flags at `+0x1c` and stores `x2` at `+0x38` when enabled | I |
| `0x700123fe1c` | clears `+0x1c` and stores `x1` at `+0x38` when enabled | I |
| `0x700123fe40` | computes the camera field of view with atanf and tanf | C |

</details>
<details>
<summary><code>0x7001240000</code> to <code>0x700127ffff</code> · 383 functions</summary>

| Address | Role | Tag |
|---|---|---|
| `0x70012401b0` | scales `+0x48` by the inputs and clamps against 1.0 | I |
| `0x7001240248` | multiplies the input by 3.0 then tail-calls virtual `+0x18` | I |
| `0x700124029c` | resets `+0x2c`/`+0x30` and calls `f_70003fb160`, tail `f_70005198a0` | I |
| `0x7001240480` | computes a projection with tanf and returns vec3 at `+0x2c` | C |
| `0x7001240790` | returns the lazily initialised singleton at `+0x130` | I |
| `0x7001240820` | allocates `0x10` bytes and constructs via `f_70012424d0` | I |
| `0x7001240864` | lazily creates the kkManagedObject stored at `+0xf8` | C |
| `0x70012408b0` | adds an entry to the vector and qsorts it | C |
| `0x7001240de0` | allocates `0x38` bytes, stores vtable `+0x9f0`, fills `+0x20` | I |
| `0x70012410c0` | searches the vector at `+0x38` by index | I |
| `0x7001241120` | searches the vector at `+0x40` by index | I |
| `0x7001241180` | formats names with `%s`%ld over the `+0x38` vector | C |
| `0x7001241900` | formats an object name with `f_70012414c0` `%s`%ld | C |
| `0x7001241b20` | iterates the owning vector behind `x0+0x10` | I |
| `0x7001241c00` | resizes a vector and rebuilds entries via `f_70012427b0` | I |
| `0x7001241ee0` | sets flag bit 8 at `+0x58` and rebuilds via `f_7001242240` | I |
| `0x7001242240` | resizes the vector at `+0x28`, allocating and freeing elements | I |
| `0x700124249c` | invokes the member function pointer from `x2`, returns 1 | I |
| `0x70012424d0` | writes vtable pointer at `+0x0` and second pointer at `+0x8` | I |
| `0x70012424f0` | compares two objects by name after memset and strcmp | I |
| `0x7001242680` | destructor resets vtable from `+0x9e0`, walks list at `+0x20` | I |
| `0x7001242780` | deleting destructor calls `f_7001242680` then operator delete | I |
| `0x70012427b0` | grows 8-byte-element vector at `+0x0` with memmove | I |
| `0x7001242a00` | grows 8-byte-element vector at `+0x0`, tail `f_7001242c34` | I |
| `0x7001242c50` | grows vector at `+0x0` then tail `f_7001242e98` | I |
| `0x7001242e98` | orders two objects by qword field at `+0x30` | I |
| `0x7001243564` | releases pointer at `+0x0` with operator delete | I |
| `0x7001243580` | pool-backed container copy calling `f_70012439a8`, tail `f_70012437cc` | I |
| `0x70012437cc` | copies container from pool `+0xd00`/`+0xd38`, tail `f_70000001d0` | I |
| `0x70012439fc` | allocates two byte arrays, second of `0xffff` | I |
| `0x7001243a30` | frees pointers at `+0x0` and `+0x8` | I |
| `0x7001243a70` | copies name string with strlen/strcpy, compares with strcmp | I |
| `0x7001243d30` | destructor releases `+0x18` when set, calls `f_7001243e60` | I |
| `0x7001243e28` | releases pointer at `+0x0` then stores null at `+0x8` | I |
| `0x7001243e40` | initializes object, zeroes fields and sets byte `+0x44` to 1 | I |
| `0x7001243e60` | frees pointers at `+0x20` and `+0x8` | I |
| `0x7001243eb0` | resizes 8-byte-element vector at `+0x8` using memmove | I |
| `0x7001244194` | null-checks `LD64[x2+0x20]` then calls `f_7001244260` | I |
| `0x7001244260` | large constructor calling `f_7001243e40`, `f_7001245e80`, `f_70012460c8`, `f_7001244820` | I |
| `0x7001244820` | grows vector at `+0x0`, tail `f_7001244a54` | I |
| `0x7001244a54` | dispatches through `[x0+0x60]` then calls `f_7001244260` | I |
| `0x7001244af8` | virtual call via `[x0+0x60]`, then `f_7001244260` | I |
| `0x7001244ba0` | pool-based container assign using `+0xd00`, calls `f_7001243eb0` | I |
| `0x7001244ed0` | assigns container via `f_7001241120`, `f_7001243eb0`, `f_7001243e60` | I |
| `0x7001245310` | forwards to `f_7001244ed0` with object`+0x8` | I |
| `0x7001245330` | container assign with memmove plus `f_7001243eb0` and `f_7001243e60` | I |
| `0x7001245740` | indexes vector at `+0x208`, tail-calls `f_70012440a0` | I |
| `0x7001245ad0` | sets byte `+0x44` from argument after `+0x208` lookup | I |
| `0x7001245b40` | reallocates buffer with operator new[] and memset | I |
| `0x7001245cf0` | frees and reallocates buffer, calls `f_7001243e60` | I |
| `0x7001245e80` | grows vector at `+0x0`, tail `f_70012460b4` | I |
| `0x70012460c8` | compares child pointers at `+0x20` then advances to `+0x7a8` | I |
| `0x70012463c0` | allocates `0x20`-byte object with vtable from `+0x920` | I |
| `0x7001246570` | allocates `0x28`-byte object with vtable from `+0x928` | I |
| `0x70012466e0` | allocates `0x30`-byte object with vtable from `+0x760` | I |
| `0x70012467f0` | allocates `0x20`-byte object, vtable `+0x768`, field `+0x1d8`=`0x98` | I |
| `0x7001246ad0` | allocates `0x98`-byte object, vtable `+0x690`, forwards `f_70013efe24` | I |
| `0x7001246b50` | allocates `0xa8`-byte object, vtable from `+0x7b0` | I |
| `0x7001246bf0` | allocates `0x38`-byte object, vtable from `+0x7b8` | I |
| `0x7001246e10` | allocates `0x40`-byte object, vtable from `+0xa50` | I |
| `0x7001246fc0` | allocates `0x30`-byte object, vtable from `+0xa60` | I |
| `0x70012471a0` | allocates `0x38`-byte object, vtable `+0xa70`, long init chain | I |
| `0x70012488b0` | allocates `0x60`-byte object, constructs via `f_70012496a0` | I |
| `0x7001248b00` | allocates `0x38`-byte object and zeroes all fields | I |
| `0x7001248d40` | allocates `0x18`-byte object and zeroes it | I |
| `0x7001248f40` | allocates `0x50`-byte object, vtable `+0xb20`, clears `+0x18` | I |
| `0x70012491c0` | allocates `0x60`-byte object, constructs via `f_7001249224` | I |
| `0x70012491f0` | deleting destructor calls `f_7001249840` then operator delete | I |
| `0x700124921c` | returns constant 0 | H |
| `0x7001249224` | zeroes `0x48` bytes of the object | I |
| `0x7001249240` | compares element at `+0x18`, calls `f_7001244260` and `f_7001249440` | I |
| `0x7001249350` | returns 0 for null arg3, else `f_70012424f0` and `f_7001249440` | I |
| `0x7001249440` | calls `f_7001245330` then `f_7001249240` after `+0x38` lookup | I |
| `0x7001249580` | walks child list from `+0x18`, calls `f_7001249e70` | I |
| `0x70012496a0` | constructs object vtable `+0xec0`, zeroes `+0x10`..`+0x58` | I |
| `0x70012496f0` | clears vtable `+0xb58`, releases `+0x58` via `f_7001245330` | I |
| `0x70012499c0` | deleting destructor calls `f_70012496f0` then operator delete | I |
| `0x70012499f0` | sorts list with qsort then calls `f_7001249440` | I |
| `0x7001249a74` | qsort comparator forwarding to `f_7001249440`, returns 0 | I |
| `0x7001249a90` | writes vtable pair from `+0xb80`/`+0xb68` then frees | I |
| `0x7001249ab8` | virtual factory allocates `0x20`-byte object, vtable from `+0xee0` | I |
| `0x7001249b4c` | writes vtable pair from `+0xb80`/`+0xb78` into object | I |
| `0x7001249b70` | writes vtable pair from `+0xb88`/`+0xb30` then frees | I |
| `0x7001249b98` | virtual factory allocates `0x20`-byte object, vtable from `+0xf28` | I |
| `0x7001249c2c` | writes vtable pair from `+0xb90`/`+0xb98` | I |
| `0x7001249c50` | forwards fields `+0x10`/`+0x38`/`+0x48` to `f_70012457c0` | I |
| `0x7001249c68` | vtable slot builds `0x20`-byte wrapper, calls `f_7001242680`, frees | I |
| `0x7001249d8c` | writes vtable pair from `+0xb38`/`+0xb40` | I |
| `0x7001249db0` | writes vtable pair from `+0xb38`/`+0xb50` then frees | I |
| `0x7001249dd8` | virtual factory allocates `0x20`-byte object, vtable from `+0xfd8` | I |
| `0x7001249e70` | grows vector at `+0x0`, tail `f_700124a0a4` | I |
| `0x700124a0b8` | orders two objects by qword field at `+0x50` | I |
| `0x700124ab10` | allocates `0x138`-byte object, constructs via `f_700124ab54` | I |
| `0x700124ab54` | initializes object vtable `+0xbe8`, zeroes `+0x10`..`+0x30` | I |
| `0x700124abdc` | destructor calls `f_700124abd8` then operator delete | I |
| `0x700124ac00` | builds stack temporary and forwards it to `f_7001244194` | I |
| `0x700124ad5c` | parses attributes with atoi into fields via `f_7001243a70` | I |
| `0x700124afac` | writes vtable pair from `+0xbf0`/`+0x738` then frees | I |
| `0x700124afd4` | virtual factory allocates `0x20`-byte object, vtable from `+0x40` | I |
| `0x700124b4c0` | allocates `0x160`-byte manipulator, constructs via `f_700124bdd4` | I |
| `0x700124b510` | allocates `0x160`-byte object, wires `+0x50` via `f_700124e980` | I |
| `0x700124b650` | allocates `0x160`-byte object, wires `+0x50` via `f_700124f25c` | I |
| `0x700124b780` | allocates `0x160`-byte object, wires `+0x50` via `f_70012507f4` | I |
| `0x700124b8b0` | allocates `0x170`-byte translate-pivot manipulator via `f_700124ffb0` | C |
| `0x700124b9e0` | allocates `0x160`-byte object, wires `+0x50` via `f_7001250c28` | I |
| `0x700124bb10` | allocates `0x160`-byte object, wires `+0x50` via `f_70012514ec` | I |
| `0x700124bc40` | allocates `0x160`-byte object, wires `+0x50` via `f_7001251db0` | I |
| `0x700124bd70` | allocates `0x28`-byte object, vtable from `+0x8c0` | I |
| `0x700124bdd4` | constructs manipulator, vtable `+0xc28`, zeroes through `+0xa0` | I |
| `0x700124bec0` | virtual destructor calls `f_7001253620` then operator delete | I |
| `0x700124bf10` | render pass sets GPU state from render state, calls `f_70005bd0d0` | I |
| `0x700124c394` | forwards `0x88`-byte element with flag 1 to `f_7001244194` | I |
| `0x700124c49c` | forwards `0x88`-byte element to `f_7001245330` | I |
| `0x700124c5a0` | builds `%s`.%s child name and resolves object at `+0xb0` | C |
| `0x700124ca18` | setter toggling byte `+0x58` then notifying `f_7001244194` | I |
| `0x700124cb10` | forwards property from `+0x358` to `f_7001253940` | I |
| `0x700124cc58` | setter toggling byte `+0x59` then notifying `f_7001245330` | I |
| `0x700124cf70` | finds property by name with strcmp over list at `+0x40` | I |
| `0x700124d1e8` | builds float vector from `[x2]` and allocates the result | I |
| `0x700124d76c` | computes angle with atan2f when flag bit 1 of `+0x18` set | I |
| `0x700124d840` | atan2f angle update writing dword field at `+0x6c` | I |
| `0x700124e980` | allocates `0xc0`-byte transform block built via `f_700054a338` | I |
| `0x700124f25c` | builds float 1.0 transform from six math sub-calls | I |
| `0x700124fdd0` | finds property by name with strcmp over `+0x40` list | I |
| `0x700124fedc` | one-time guarded init then string set via `f_7001243a70` | I |
| `0x70012503d8` | virtual destructor calls `f_70012502e0` then operator delete | I |
| `0x70012507f4` | builds float math block with 1.0f reading `+0xbd0` | I |
| `0x7001250c28` | builds float transform block, reads `+0xd98`, six sub-calls | I |
| `0x70012514ec` | builds float transform block, reads `+0xd98`, six sub-calls | I |
| `0x7001251db0` | largest float transform builder, 928 ops, six math calls | I |
| `0x7001252fd8` | constructs object from vtable `+0xc78` with mode values 2 and 5 | I |
| `0x7001253124` | destructor resets vtable `+0xc78`, calls `f_700054b114`, frees | I |
| `0x700125319c` | destructor resets vtable `+0xc78`, calls `f_700054b114`, frees | I |
| `0x70012531d0` | destructor resets vtable `+0xc78`, calls `f_700054b114`, frees | I |
| `0x70012537bc` | destructor resets vtable `+0xc78`, calls `f_700054b114`, frees | I |
| `0x70012537f0` | writes vtable from `+0xc68` and size tag `0x68` | I |
| `0x7001253814` | writes vtable from `+0xc68` and size tag `0x60` | I |
| `0x7001253838` | writes vtable from `+0xc68` and size tag `0x70` | I |
| `0x700125385c` | writes vtable from `+0xc68` and size tag `0x80` | I |
| `0x7001253880` | writes vtable from `+0xc68` and size tag `0x78` | I |
| `0x70012538a4` | writes vtable from `+0xc68` and size tag `0x88` | I |
| `0x70012538c8` | writes vtable from `+0xc68` and size tag `0x90` | I |
| `0x70012538ec` | destructor resets vtable `+0xc78`, calls `f_700054b114`, frees | I |
| `0x7001253940` | looks up property by name with strcmp and allocates result | I |
| `0x7001253a54` | virtual factory allocates `0x20`-byte object, vtable from `+0x7b8` | I |
| `0x7001253ae8` | recursively deletes tree nodes, then frees the node | I |
| `0x7001253b34` | virtual factory allocates `0x20`-byte object, vtable from `+0x800` | I |
| `0x7001256ab0` | allocates `0x40`-byte object, type tag `0x120` at `+0x68` | I |
| `0x7001256eb0` | allocates `0x120`-byte object, vtable `+0xdb0`, sub-object `+0x50` | I |
| `0x7001256f84` | forwards zero args and class from `+0x690` to `f_70012457c0` | I |
| `0x7001256fb4` | converts two int fields at `+0x44` to scaled floats | I |
| `0x7001256fe8` | releases and clears pointer at `+0x0` | I |
| `0x7001257014` | releases old pointer then loads a .bmp texture | C |
| `0x70012570e0` | one-time guarded render-state setup reading `+0xd78`/`+0xd80` | I |
| `0x7001257234` | deleting destructor calls `f_7001242680` then operator delete | I |
| `0x7001257258` | writes vtable pair from `+0xdc8`/`+0xdb8` then frees | I |
| `0x7001257280` | virtual factory allocates `0x20`-byte object, vtable from `+0x868` | I |
| `0x7001257314` | writes vtable pair from `+0xdc8`/`+0xdc0` | I |
| `0x7001257338` | destroys sub-objects at `+0x50` and `+0x90` | I |
| `0x7001257380` | destructor destroys sub-objects `+0x50`/`+0x90` then frees | I |
| `0x7001257790` | allocates `0x48`-byte object, constructs via `f_70012577ec` | I |
| `0x70012577c0` | deleting destructor calls `f_7001257804` then operator delete | I |
| `0x70012577ec` | zero-initializes `0x48`-byte object fields | I |
| `0x7001257804` | frees pointers at `+0x30` and `+0x18` | I |
| `0x7001257850` | grows buffer at `+0x38` via allocator `+0xd08` and memmove | I |
| `0x7001257ab0` | large buffer rebuild over `+0xd08` pool, calls `f_7001259028` | I |
| `0x7001258860` | checks char `0x21` then guarded parse via `f_7001243a70` | I |
| `0x7001258a10` | parses text through `+0xd08` pool calling `f_7001258860` | I |
| `0x7001258bd0` | copies buffer from `+0xd08` with memcpy then converts | I |
| `0x7001258dac` | allocates array and parses via `f_7001258a10` over `+0xd08` | I |
| `0x700125930c` | copies a string with strcpy into freshly allocated buffer | I |
| `0x70012594b8` | guarded init reading pointer `+0x10` and count `+0x4` | I |
| `0x70012595cc` | formats text with vsnprintf into `0x1000`-byte buffer | I |
| `0x70012596a0` | appends bytes growing buffer, memcpy, capacity check | I |
| `0x70012598d4` | formats and appends string with vsnprintf | I |
| `0x70012599d0` | stores strlen of string at `+0xca8` into `+0xd88` | I |
| `0x7001259a00` | allocates `0x48`-byte object, vtable `+0xd48`, clears `+0x10` | I |
| `0x7001259b60` | merges strings then formats via `f_70012595cc` | I |
| `0x700125a260` | allocates `0x80`-byte element, initializes `+0x38` sub-object | I |
| `0x700125a6f8` | deleting destructor calls `f_700125a550` then operator delete | I |
| `0x700125a71c` | destructor sets vtable `+0xd68`, `f_700125a550`, `f_7001242680` | I |
| `0x700125a750` | deleting destructor `f_700125a550`, `f_7001242680`, then frees | I |
| `0x700125a790` | grows vector of `0x20`-byte elements at `+0x0` | I |
| `0x700125acd0` | switches on code at `+0x5c` and calls parse helpers | I |
| `0x700125b46c` | copies substring at buffer`+0x38` selected by flag `+0x58` | I |
| `0x700125b590` | tokenizes buffer at `+0x38` using flag `+0x58` into output | I |
| `0x700125c9d0` | parses a float with atof from buffer at `+0x38` | I |
| `0x700125cc20` | parses a float with atof from buffer at `+0x38` | I |
| `0x7001263350` | allocates `0x28`-byte object, vtable `+0x9a0`, sub-object `+0x690` | I |
| `0x70012634f0` | allocates `0xe0`-byte object, constructs via `f_7001263534` | I |
| `0x7001263534` | constructs object vtable `+0x258`, zeroes `+0x98`..`+0xc8` | I |
| `0x7001263580` | destructor releases `+0x98` buffer, `f_7001264560`, then frees | I |
| `0x70012635f4` | deleting destructor calls `f_7001263580` then operator delete | I |
| `0x700126361c` | graphics update fetches `GraphicsContext`, calls `f_70017be838` and `f_70017bebe0` | I |
| `0x7001263764` | returns constant 0 | H |
| `0x700126376c` | builds `%s`.%s name then calls `f_700126468c` | C |
| `0x7001263aac` | virtual factory allocates `0x20`-byte object, vtable from `+0x9c0` | I |
| `0x70012644b0` | allocates `0x98`-byte object, constructs via `f_70012644f4` | I |
| `0x70012644f4` | initializes object vtable `+0x298`, clears `+0x10`/`+0x18` | I |
| `0x7001264650` | calls `f_700126468c` and returns 1 | I |
| `0x7001264668` | deleting destructor calls `f_7001264560` then operator delete | I |
| `0x700126468c` | rebuilds cached object at `+0x658` and re-registers it | I |
| `0x7001264d30` | rebuilds cached object at `+0x658` calling `f_700126468c` and `f_7001244194` | I |
| `0x7001265440` | iterates list from `+0x58` when flag `+0x50` set | I |
| `0x70012655e0` | walks `+0x70` sibling chain applying `f_70013f0190` to `+0x40` | I |
| `0x7001265640` | merges flag bytes `+0x78` into `+0x79`, calls `f_7001244af8` | I |
| `0x7001265990` | builds dotted-path name for element via `%s`.%s formatter | C |
| `0x7001265ae0` | builds dotted-path name for sibling chain via `%s`.%s formatter | C |
| `0x7001265c40` | emits dotted-path string, tail-calling `f_7001245990` | C |
| `0x7001266060` | adds two class entries via `f_7001244af8`, returns 1 | I |
| `0x70012660b4` | removes two class entries via `f_7001245310`, returns 1 | I |
| `0x7001266100` | writes type tag `0x10` and vtable from `+0x2a0` | I |
| `0x7001266124` | writes type tag `0x18` and vtable from `+0x2a0` | I |
| `0x7001266148` | writes type tag `0x20` and vtable from `+0x2a0` | I |
| `0x700126616c` | writes type tag `0x28` and vtable from `+0x2a0` | I |
| `0x7001266190` | writes type tag `0x30` and vtable from `+0x2a0` | I |
| `0x70012661b4` | writes type tag `0x58` and vtable from `+0x2a0` | I |
| `0x70012661d8` | writes type tag `0x38` and vtable from `+0x2a0` | I |
| `0x70012661fc` | returns class-tag pointer from `+0x2a0` with length `0x40` and arg | I |
| `0x7001266220` | returns class-tag pointer from `+0x2a0` with length `0x48` and arg | I |
| `0x7001266244` | returns field at `+0x968` from class tag `+0x2a0` plus arg | I |
| `0x7001266268` | returns field at `+0x268` from class tag `+0x2a0` plus arg | I |
| `0x700126628c` | returns field at `+0x2a8` from class tag `+0x2a0` plus arg | I |
| `0x70012662b0` | returns field at `+0x2b0` then tail `f_70005b19d0` | I |
| `0x70012662d8` | vtable slot 2: allocates `0x20`-byte wrapper from `+0xa98` tag | I |
| `0x70012666d0` | allocates `0x10` bytes then fills via `f_700126672c` | I |
| `0x7001266700` | destroyer: calls `f_7001266744` then operator delete | I |
| `0x700126672c` | copies pointer pair from nested `+0x18` into result | I |
| `0x7001266744` | empty stub, no operations present | H |
| `0x7001266750` | compares a double time at `+0x58` and runs guarded init | I |
| `0x70012679d0` | builds a select-composite object, calls `f_7001267c30` under guard | I |
| `0x7001267c30` | resolves `+0x300`/`+0x418` value by double compare, forwards to `f_70012a21d0` | I |
| `0x7001267d24` | lazily initialises g_pGpuState then reads TLS slot `+0x11c0` | I |
| `0x7001267d7c` | clamps a count to 5, stores at `+0x2f0`, then memcpy | I |
| `0x7001267f08` | allocates graphics pool memory for doppelganger instancing matrices | C |
| `0x70012680e0` | vtable slot 693: clears `+0x1c8`/`+0x1d8` then tail `f_70000001d0` | I |
| `0x700126823c` | allocates `0x108`-byte scratch texture pool stored at `+0xd28` | I |
| `0x7001268280` | zero-initialises pool object fields `+0x0` through `+0x38` | I |
| `0x7001268378` | initialises a large object, fields `+0x90` to `+0x298` | I |
| `0x700126890c` | allocates a `0x184`-byte record, copies id from `+0x2f4` | I |
| `0x7001268948` | per-frame hook: forwards `+0x260`/`+0x2fc`, caches flag at `+0x259` | I |
| `0x7001268994` | sets up a per-frame graphics job, allocates via `f_70005b15f0` | I |
| `0x7001268b4c` | PS4 lighting pass: `f_70012c54ec`/`f_70012c7ed4` then tail dispatch | I |
| `0x7001268dac` | zeroes `+0xa0` through `+0xd8` and stores pool pointer at `+0xb8` | I |
| `0x7001268e08` | fills config defaults: 2 at `+0x6c`, 6 at `+0xe4`, float constants | I |
| `0x7001268f10` | computes a ratio from `+0x460` and stores it at `+0xcb4` | I |
| `0x7001269220` | rain slice update using cosf and sinf, gated by byte `+0x0` | I |
| `0x7001269550` | forwards three args into `f_7001269600` and `f_70012697dc` | I |
| `0x7001269600` | steps an angle with `f_70018c1360` clamped near 20 | I |
| `0x70012697dc` | sine sample reading a base float at `+0x964` | I |
| `0x7001269974` | checks flags `+0x1`/`+0x2`, computes sine, calls `f_70005e6b40` | I |
| `0x7001269c04` | returns 1 when byte `+0x1` is zero, plus float `+0x28` | I |
| `0x7001269c1c` | returns 1 if flag byte `+0x1` or `+0x2` is set | I |
| `0x7001269c34` | sets floats `+0x40`/`+0x44` then tail `f_7001269220` | I |
| `0x7001269c40` | when flag `+0x1` set, walks `+0x68` node and updates | I |
| `0x7001269da0` | render-before-players hook: guards graphics context, calls `f_7001269fc8` | I |
| `0x7001269fc8` | large select-composite render pass setting render state and drawing | I |
| `0x700126a648` | picks a frame index from `+0x114` and writes three outputs | I |
| `0x700126a720` | returns flag `+0x3` and scales `+0x13c` float into output | I |
| `0x700126a750` | returns the `+0x8` value only when byte `+0x1` is nonzero | I |
| `0x700126af10` | constructs a `0x110`-byte object with three small helpers | I |
| `0x700126b09c` | frees sample subtree at `+0x18` then buffer at `+0x10` | I |
| `0x700126b0f0` | frees BVH buffers: top-level leaves, geometry, soft node data | C |
| `0x700126b26c` | updates the dynamic scene BVH by rebuilding through `f_700126b340` | C |
| `0x700126e400` | rebuilds an array, calls `f_7001a32090` and frees entries | I |
| `0x700126e604` | tests a BVH child at `+0x18` via `f_7001273134`, returns bit | I |
| `0x700126e650` | resizes the top-level BVH leaves vector then calls `f_700126e99c` | C |
| `0x700126e99c` | BVH buffer resize helper shared by nine callers | I |
| `0x700126ed70` | frees a BVH buffer: `f_700126eba8` then operator delete | I |
| `0x700126ed98` | vtable factory: allocates `0x18`-byte wrapper tied to `+0xb00` | I |
| `0x700126edf8` | vtable deleter: releases member `+0x8` then deletes | I |
| `0x700126ef20` | releases buffer at `+0x58` when size `+0x60` changed | I |
| `0x700126f048` | recursively frees a binary tree node and its two children | I |
| `0x700126f090` | recursively frees tree nodes and the buffer at `+0x20` | I |
| `0x700126f110` | tests a point against box bounds at `+0xe0` and `+0x400` | I |
| `0x700126f1c0` | builds `PropInstance` BVH entries and fills their vectors | C |
| `0x700126ffbc` | BVH buffer grow clone: `f_7001196b3c` then `f_700126eba8` | I |
| `0x70012701c8` | BVH buffer resize clone with graphics pool allocation | I |
| `0x70012703d4` | BVH buffer resize clone for a third buffer | I |
| `0x70012705e0` | BVH buffer resize clone with 152 operation lines | I |
| `0x70012707f0` | grows a BVH vector then refills via `f_7001270960` | I |
| `0x7001270960` | fills BVH builder: stores mode `+0x50`/`+0xa8`, builds arrays | I |
| `0x7001271130` | grows a 16-byte-stride vector and calls `f_7001271228` | I |
| `0x7001271250` | reserves a vector of Models via `f_70012b7f30` | C |
| `0x7001271420` | resizes a vector of `POSITION` entries via `f_70011975fc` | C |
| `0x70012715d0` | grows an 8-byte-stride vector and tail `f_7001271720` | I |
| `0x7001271720` | inserts an element into vector storage at `+0x20` | I |
| `0x70012718ac` | BVH buffer grow for soft-node data via `f_7001196b3c` | I |
| `0x7001271ab8` | BVH buffer grow clone, tail `f_7001271cd8` then free | I |
| `0x7001271cdc` | vtable factory: `0x10`-byte wrapper tied to `+0xb48` | I |
| `0x7001271d38` | vtable deleter: releases `+0x8` via `f_70005afbc4` then frees | I |
| `0x7001271d80` | vtable factory: `0x10`-byte wrapper tied to `+0xb90` | I |
| `0x7001271ddc` | vtable deleter: frees `+0x8` member via `f_700000e16c` | I |
| `0x7001271e20` | copies element bytes into vector storage with memcpy | I |
| `0x7001271f60` | releases a `PropInstance` handle stored at `+0x0` | C |
| `0x7001272090` | grows a 16-byte-stride vector and tail `f_7001272250` | I |
| `0x7001272270` | copies elements in, then tail `f_70012723a4` | I |
| `0x70012723a4` | recursively frees tree nodes and the buffer at `+0x28` | I |
| `0x70012723f8` | vtable factory: `0x10`-byte wrapper tied to `+0xbd8` | I |
| `0x7001272454` | vtable deleter: frees the `+0x8` member then deletes | I |
| `0x7001272490` | vtable factory: `0x10`-byte wrapper tied to `+0xc20` | I |
| `0x70012724ec` | vtable deleter: frees the `+0x8` member then deletes | I |
| `0x7001272528` | vtable factory: `0x10`-byte wrapper tied to `+0xc68` | I |
| `0x7001272584` | vtable deleter: frees the `+0x8` member then deletes | I |
| `0x70012725c0` | vtable factory: `0x10`-byte wrapper tied to `+0xcb0` | I |
| `0x700127261c` | vtable deleter: frees the `+0x8` member then deletes | I |
| `0x7001272964` | recursively frees binary tree nodes with operator delete | I |
| `0x70012729a4` | recursively frees tree nodes then the `+0x4c0` slot | I |
| `0x7001272a00` | ray-box intersection test producing t values from AABB floats | I |
| `0x7001273094` | recursively frees tree nodes and the `+0x28` buffer | I |
| `0x70012730e4` | recursively frees tree nodes and the `+0x28` buffer | I |
| `0x7001273134` | lazily allocates a `0x2d4`-byte resource under cxa guard | I |
| `0x7001273640` | recursively frees binary tree nodes with operator delete | I |
| `0x7001273680` | constructs object via `f_7001280f78`, sets `+0x80` and `+0xe0` | I |
| `0x7001273710` | walks `0x40`-byte entries from `+0x70`, destroys via `f_7001280fd0` | I |
| `0x7001273880` | iterates and destroys shader entries from `+0x70` | I |
| `0x7001273e60` | matches a material with strstr and looks up `RoughnessTexture` | C |
| `0x7001273f30` | walks the shader list at `+0x70` and rebinds via `f_70005d8f88` | I |
| `0x7001274000` | uploads skinning matrices and draws skinned geometry | C |
| `0x70012742c0` | walks material slots and sets the `UV_LIGHTMAP` entry | I |
| `0x700127442c` | assigns the name string at `+0xa8` then calls `f_7001273e60` | I |
| `0x7001274494` | zeroes a field then copies three pairs into `+0x40`..`+0x60` | I |
| `0x70012744e8` | fills state indices 3,1,2,3,4 at `+0x0` through `+0x20` | I |
| `0x7001274508` | sets state 4, clears `+0x20`, stores a byte at `+0x70` | I |
| `0x700127451c` | initialises a `0xe0`-byte object to defaults, calls `f_70013eb1ec` | I |
| `0x70012745a0` | destroys a vector of `0x40`-byte entries at `+0x28` | I |
| `0x7001274700` | frees `0x40`-byte entries of the vector at `+0x28` | I |
| `0x70012747bc` | assigns the name string at `+0x8` and stores a result at `+0x20` | I |
| `0x70012747f4` | copies six source fields into `+0xa8` through `+0xe0` | I |
| `0x7001274870` | resizes a `0x18`-byte-stride vector then tail `f_7001274af0` | I |
| `0x7001274af0` | bulk-copies an entry array and rebuilds its index | I |
| `0x7001274f14` | shrinks a 12-byte-stride array and recomputes bounds | I |
| `0x7001275180` | inserts or erases elements with memmove then `f_7001275538` | I |
| `0x7001275538` | tests overlap of two bounds, returns 0 or 1 | I |
| `0x70012756f0` | builds a point list calling `f_70012767bc` per element | I |
| `0x7001275e10` | subdivision pass appending new points via `f_7001276680` | I |
| `0x70012765b0` | sets up empty output containers then calls `f_700127b8c0` | I |
| `0x7001276680` | appends a 16-byte element and calls `f_70012767bc` | I |
| `0x70012767bc` | computes an atan2f angle and maps a five-entry table at `+0xb75` | I |
| `0x70012769e0` | builds a large point grid, fills a hash map via `f_700127f240` | I |
| `0x70012774c0` | loops levels above 1 appending points via `f_7001276680` | I |
| `0x70012776b0` | appends 16-byte elements to a vector via `f_70005dde6c` | I |
| `0x70012777f0` | second mesh build pass using `f_70012767bc` and `f_70012776b0` | I |
| `0x7001278adc` | computes plane distances, writes three floats to `x3` | I |
| `0x7001278cf0` | dispatches on `+0x20` and builds a mesh via `f_70012756f0` | I |
| `0x7001279230` | copies a string with strlen and appends points via `f_70012776b0` | I |
| `0x7001279640` | material build calling `f_70012777f0` then `f_7001279230` | I |
| `0x7001279b80` | builds a `UV_LIGHTMAP` material mesh via `f_70012756f0` | C |
| `0x7001279ce0` | builds a `UV_LIGHTMAP` mesh via `f_70012777f0` | C |
| `0x7001279e34` | forwards through `f_7001279e60` and returns 1 | I |
| `0x7001279e60` | clamps an index range from `+0x8`/`+0x14` and accumulates | I |
| `0x700127a1f0` | samples a triangle: `f_7001279e60` then `f_70012fbc20` and `f_70012fcae4` | I |
| `0x700127a5b0` | builds a triangle index list with `f_700127f830` | I |
| `0x700127ac60` | searches a 12-byte-stride array for a matching record | I |
| `0x700127acf0` | appends a 12-byte record to the container | I |
| `0x700127afc0` | linear search returning 1 when a record matches | I |
| `0x700127b100` | compares a record against `x1` fields, returns 1 or 0 | I |
| `0x700127b180` | frees `0x40`-byte records in the `+0x0` range | I |
| `0x700127b250` | grows a `0x40`-byte-stride vector and tail `f_700127b450` | I |
| `0x700127b450` | inserts or erases elements in a `0x40`-byte-stride array | I |
| `0x700127b6c0` | copies a 12-byte-stride array into new storage | I |
| `0x700127b8c0` | builds a vertex container: `f_700127c080` then `f_700127bb40` | I |
| `0x700127bb40` | appends nodes to a linked structure via `f_700127c4e0` | I |
| `0x700127bd80` | bulk build calling `f_700127bb40` and `f_700127c7f0` | I |
| `0x700127c080` | inserts items into the spatial index using indexCurve | C |
| `0x700127c4e0` | reallocates element storage then tail `f_700127c688` | I |
| `0x700127c6a0` | queries an index node then tests entries via `f_700127dc70` | I |
| `0x700127d130` | dispatches on a type index from the table at `+0xb80` | I |
| `0x700127d4d0` | sorts three nodes by their `+0x8` double key | I |
| `0x700127d670` | sorting step over a range of about sixteen nodes | I |
| `0x700127da40` | binary search for the node containing a key | I |
| `0x700127dc70` | grows index node storage and calls indexCurve `f_700127de10` | I |
| `0x700127df20` | tests a segment against a box using doubles | I |
| `0x700127e220` | computes the orientation of three points in doubles | I |
| `0x700127e2f0` | builds the index tree path via `f_700127e7b0` | I |
| `0x700127e7b0` | walks index nodes from `+0x50` and reinserts via `f_700127c080` | I |
| `0x700127ebb0` | orders two nodes by double keys at +8 and `+0x10` | I |
| `0x700127ecc0` | orders nodes by a 16-bit key at `+0x20` | I |
| `0x700127eff0` | grows a point vector and tail `f_700127f228` | I |
| `0x700127f240` | builds a hash map sized by `__next_prime` then `f_700127f5b0` | C |
| `0x700127f5b0` | initialises hash buckets and relinks entries via `f_700127f810` | I |
| `0x700127fde0` | point-in-triangle test on 3D floats | I |
| `0x700127ffa0` | closest-point triangle test writing a record before `x8` | I |

</details>
<details>
<summary><code>0x7001280000</code> to <code>0x70012bffff</code> · 404 functions</summary>

| Address | Role | Tag |
|---|---|---|
| `0x7001280150` | triangle barycentric test writing outputs 1 and 2 | I |
| `0x70012802e0` | reserves a 12-byte-stride triangle array before testing | I |
| `0x70012805a0` | tests a triangle from the array and writes results | I |
| `0x7001280700` | wraps `f_70012805a0` with a second triangle | I |
| `0x70012808c0` | insert or erase in the triangle vector, writes 2 and 0 | I |
| `0x7001280a70` | inserts a triangle record at 12-byte stride | I |
| `0x7001280c50` | copies the triangle array and tails `f_70005c1610` | I |
| `0x7001280f78` | constructs a Flux class broker object and zeroes its fields | C |
| `0x7001280fd0` | destructor: frees the `+0x50` buffer then clears members | I |
| `0x7001281160` | walks the list at `+0x0` and frees child resources | I |
| `0x7001281410` | resolves a material chain at `+0x28` via `f_70005d6e74` | I |
| `0x70012817d0` | builds GPU draw data, walks `+0x38` and calls `f_70012830a8` | I |
| `0x7001282720` | compares a Texture `+0x48` pointer and releases it | C |
| `0x7001282800` | tears down a scene object then tails `f_70000001d0` | I |
| `0x70012831ec` | calls a virtual at `+0x4c0` and copies three pairs out | I |
| `0x7001283294` | spills args then resets a state block at `+0x4c0` | I |
| `0x70012832e0` | empty stub, no operations present | H |
| `0x70012832f0` | empty stub, no operations present | H |
| `0x7001283304` | zeroes fields then releases the object at `+0x492` | I |
| `0x7001283440` | frees the `+0x28` handle and clears the owner pointer | I |
| `0x7001283484` | computes remaining capacity, forwarding to `f_7000536f2c` | I |
| `0x70012834b0` | stores a new handle at `+0x20` and returns 1 | I |
| `0x70012834dc` | swaps the handle at `+0x20` and resets `+0x10` | I |
| `0x7001283550` | releases a matching handle, clears `+0x30` and frees | I |
| `0x7001283590` | GI probe debug draw calling `f_700054b114` on box pairs | C |
| `0x7001284450` | GI light-rig update touching the `+0x1800` and `+0x18e0` regions | I |
| `0x70012846d0` | rebuilds GI probe data when dirty flag `+0x60` is set | I |
| `0x70012855e4` | rebuilds the light rig at `+0x1330` after a change | C |
| `0x70012856c0` | applies a light-rig change record and calls `f_70012855e4` | I |
| `0x70012858a0` | GI probe integration job gated by flags `+0x60` and `+0x62` | C |
| `0x70012876f0` | kicks the GI probe integration job and waits | C |
| `0x7001287860` | constructs a `0x1ad0`-byte GI probe tree object | C |
| `0x70012878b0` | destroys the GI probe tree via `f_7001284450` then frees | I |
| `0x7001287a14` | sets dirty flags at `+0x71` and `+0x74` | I |
| `0x7001287a28` | compares a pointer and draws via `f_700054b114` | I |
| `0x7001287af8` | switches on `LD32[x1]` tag, calls `f_70012848dc`, stores byte at `+0x4` | I |
| `0x7001287b58` | walks owner at `[x0]+0x28` and rebuilds the render job list | I |
| `0x7001287da8` | forwards the member pointer at `+0x8` to `f_70012858a0` | I |
| `0x7001287db0` | iterates list at `[x0]+0x28`, calls `f_70012876f0`, reads `+0xd08` | I |
| `0x7001287f38` | iterates list at `[x0]+0x28`, refreshes entries via `f_700060163c` | I |
| `0x70012880b4` | forwards the member pointer at `+0x8` to `f_70012856c0` | I |
| `0x70012880bc` | tails `f_700060c320` on the member offset by `+0x1730` | I |
| `0x70012898ac` | allocates a `0x10`-byte callable holding object`+0xda0` | I |
| `0x70012898e8` | tag switch on `[x1+0x10]`: clone or destroy the `0x10`-byte thunk | I |
| `0x7001289958` | vtable thunk: this`+0x10`, two `f_700054b114` calls, tail `f_700061ccc0` | I |
| `0x70012899bc` | allocates `0x30`-byte functor copying `[x19+0x20]` and `[x8+0x228]` | I |
| `0x7001289a6c` | vtable thunk: this`+0x10` then tail-dispatch `f_700061cd50` | I |
| `0x7001289ad0` | allocates a `0x30`-byte functor for the `f_700054aabc` chain | I |
| `0x7001289b80` | vtable thunk: this`+0x10` then tail-dispatch `f_70006104f0` | I |
| `0x7001289be4` | allocates a `0x30`-byte functor for the `f_700054aabc` chain | I |
| `0x7001289c94` | vtable thunk: this`+0x10` then tail-dispatch `f_7000607630` | I |
| `0x7001289cf8` | allocates a `0x30`-byte functor for the `f_700054aabc` chain | I |
| `0x7001289da8` | vtable thunk: this`+0x10` then tail-dispatch `f_70006072d0` | I |
| `0x7001289e0c` | allocates a `0x30`-byte functor for the `f_700054aabc` chain | I |
| `0x7001289ebc` | vtable thunk: this`+0x10` then tail-dispatch `f_7000607480` | I |
| `0x7001289f20` | allocates a `0x30`-byte functor for the `f_700054aabc` chain | I |
| `0x7001289fd0` | vtable thunk: this`+0x10` then tail-dispatch `f_70006071b0` | I |
| `0x700128a034` | allocates a `0x30`-byte functor for the `f_700054aabc` chain | I |
| `0x700128a0e4` | vtable thunk: this`+0x10` then tail-dispatch `f_7000607240` | I |
| `0x700128a148` | allocates a `0x30`-byte functor for the `f_700054aabc` chain | I |
| `0x700128a1f8` | vtable thunk: this`+0x10` then tail-dispatch `f_7000607510` | I |
| `0x700128a25c` | allocates a `0x30`-byte functor and unwinds to `f_70006075a0` | I |
| `0x700128a44c` | allocates `0x50`-byte entry, checks `[x19+0x40]`, links via `f_700128a60c` | I |
| `0x700128a60c` | compares two nodes and their `+0x20` payloads, frees temporaries | I |
| `0x700128a750` | allocates a `0x10`-byte callable holding object`+0x18` | I |
| `0x700128a78c` | JSON thunk over the table at `+0x678` via nlohmann readers | C |
| `0x700128ae60` | resets two `+0x40`-spaced containers and zeroes the word at `+0x80` | I |
| `0x700128ae9c` | resets containers at `+0x0` and `+0x40`, clears word `+0x80` | I |
| `0x700128af98` | resolves gGpuState, then runs the thread block at offset `0x11c0` | I |
| `0x700128b544` | destroys member lists at `+0x20`, `+0x60`, `+0xa0`, `+0xe0` | I |
| `0x700128b580` | releases the four lists at `+0x20`..`+0xe0` via `f_70005afbc4` | I |
| `0x700128b8b0` | large rebuild of the gGpuState command block (1196 ops) | I |
| `0x700128cdd0` | destructor: frees lists at `+0x690`/`+0x6d0`/`+0x710`, calls `f_700128d0bc` | I |
| `0x700128d0bc` | initialises containers from globals `+0xdc8` and `+0xd18` | I |
| `0x700128d2a0` | gated on byte `+0x767`, runs the `FluxGroup` update path | C |
| `0x700128d650` | builds the MRT GBuffer set and memcpys the `+0x610` block | C |
| `0x700128dc98` | dispatches `RayTraceVarianceProbes` compute after `f_70005b15f0` with 3,1,`0x35c`,`0x40` | C |
| `0x700128e250` | guards on `+0xfc`/`+0x558`/`+0x55c` then dispatches probes, returns `+0xa18` | I |
| `0x700128ee10` | JSON read path: `+0x680` entry at `+0xf0`, tail `f_700061bf60` | C |
| `0x700128ef58` | creates the `0x790`-byte `AtlasIntermediate` and registers with `FluxClassBroker` | C |
| `0x700128efa0` | destroys the member at `+0x8` via `f_700128cdd0` then frees it | I |
| `0x700128f104` | stores a product of the `+0xc0`/`+0xc8` counts and sets the `+0x751` flag | I |
| `0x700128f140` | loads the `+0x680` table and builds a call object via `f_7000611d70` | I |
| `0x700128f4cc` | iterates the owner at `[x0]` and calls `f_700128d2a0` per entry | I |
| `0x700128f638` | forwards the member pointer at `+0x8` to `f_700128d650` | I |
| `0x700128f640` | iterates list at `[x0]+0x28`, calls `f_700128e354`, reads `+0xd08` | I |
| `0x700128f7c8` | draws instanced probes from `[x0]+0x28` via `f_700128e7b8` | I |
| `0x7001290b6c` | allocates a `0x10`-byte callable holding object`+0xa8` | I |
| `0x7001290ba8` | tag switch on `[x1+0x10]`: clones or destroys the `+0xa8` callable | I |
| `0x7001290c18` | vtable thunk: this`+0x10` then tail-dispatch `f_700061ccc0` | I |
| `0x7001290c7c` | allocates a `0x30`-byte functor for the `f_700054aabc` chain | I |
| `0x7001290d2c` | vtable thunk: this`+0x10` then tail-dispatch `f_70006104f0` | I |
| `0x7001290d90` | allocates a `0x30`-byte functor for the `f_700054aabc` chain | I |
| `0x7001290e40` | vtable thunk: this`+0x10` then tail-dispatch `f_70006072d0` | I |
| `0x7001290ea4` | allocates a `0x30`-byte functor for the `f_700054aabc` chain | I |
| `0x7001290f54` | vtable thunk: this`+0x10` then tail-dispatch `f_70006071b0` | I |
| `0x7001290fb8` | allocates a `0x30`-byte functor for the `f_700054aabc` chain | I |
| `0x7001291068` | vtable thunk: this`+0x10` then tail-dispatch `f_7000607240` | I |
| `0x70012910cc` | allocates a `0x30`-byte functor for the `f_700054aabc` chain | I |
| `0x700129117c` | vtable thunk: this`+0x10` then tail-dispatch `f_7000607510` | I |
| `0x70012911e0` | allocates a `0x30`-byte functor and unwinds to `f_70006075a0` | I |
| `0x70012913d0` | allocates `0x50`-byte entry, checks `[x19+0x40]`, links via `f_7001291590` | I |
| `0x7001291590` | compares two nodes and their `+0x20` payloads, frees temporaries | I |
| `0x70012916d4` | allocates a `0x10`-byte callable holding object`+0x278` | I |
| `0x7001291e60` | JSON walk: `f_70005695a8` then nlohmann readers over the `+0xd08` state | C |
| `0x7001292350` | iterates children at `+0x78` (stride `0x58`) after `f_70005f50e0` | I |
| `0x7001292644` | empty 12-byte body with no operations | H |
| `0x7001292650` | converts Flux attributes per type and logs the missing-conversion warning | C |
| `0x7001292e60` | constructor: registers the class with `FluxClassBroker`, zeroes members `+0x8`..`+0x30` | C |
| `0x7001293c34` | writes scratch-Z out-params selected by mode `x1` up to 5 | I |
| `0x7001293cbc` | branches on grass mode `x1` and calls `f_7001293d24`/`f_7001294bcc` | I |
| `0x7001295568` | grass pass branch on `x1` calling camera functions `f_70012955c4`/`f_70012958ec` | I |
| `0x7001295c6c` | computes a vector difference and length with sqrtf, writes a float | C |
| `0x7001295e08` | gathers a lighting vector via `f_7001295c6c` and memcpys it to GPU | C |
| `0x7001295efc` | copies `0xa00` bytes into the GPU scratch block | C |
| `0x7001295f84` | allocates per-light data by mode `x1` (3+), stores it at `+0x68` | I |
| `0x7001296238` | sets `+0x78` and mirrors it to `[x0+0x68]+0x1f8` | I |
| `0x7001296250` | sets up a light proxy: strcpy name, logf, stores index at `+0x1f8` | C |
| `0x700129637c` | resets light proxy fields and republishes the `+0x20e` index to `+0x1f8` | I |
| `0x70012963d4` | copies the `0xa00`-byte block for the `f_70005d4604` light | C |
| `0x7001296460` | queries `f_70012c54ec`/`f_70012c7ed4` then registers light `f_70005d4604` | I |
| `0x70012964f0` | packs four float4 arguments and forwards to `f_7001296690` | I |
| `0x7001296690` | computes light-proxy float parameters and writes type 16 at `+0x68` | I |
| `0x70012969d0` | builds a light proxy from the four-entry array at `+0xd00` | I |
| `0x7001296d64` | calls the grass draw `f_7001293d24` twice with reordered arguments | I |
| `0x7001296e30` | builds a float4 from `x1`/`x2` and finishes with tail `f_70005c1610` | I |
| `0x70012970a8` | broker ctor: zeroes `+0xd8`, resolves `+0x178`, stores a half at `+0x30` | I |
| `0x7001297120` | copies five floats from `[x1]` to `+0x8` through `+0x1c` | I |
| `0x7001297160` | computes light-proxy float parameters and writes type 1 at `+0x68` | I |
| `0x700129745c` | iterates objects at `[x0]` gated by byte `+0x5e`, calls `f_7000601320` | I |
| `0x7001297648` | render entry: calls Method_Render `f_70006072d0` then `f_7000600fbc` | C |
| `0x700129780c` | broadcasts over five handler variants at `+0xe0` (672 ops) | I |
| `0x70012985b8` | allocates a `0x10`-byte callable holding object`+0x308` | I |
| `0x70012985f4` | tag switch on `[x1+0x10]`; allocates a `0x140`-byte Associated Objects wrapper | I |
| `0x70012987a4` | allocates `0x50`-byte entry, checks `[x19+0x40]`, links via `f_7001298964` | I |
| `0x7001298964` | compares two nodes and their `+0x20` payloads, frees temporaries | I |
| `0x7001298aa8` | allocates a `0x10`-byte callable holding object`+0x388`, tail `f_700129247c` | I |
| `0x7001298afc` | vtable thunk: this`+0x10` then tail-dispatch `f_70006104f0` | I |
| `0x7001298b60` | allocates a `0x30`-byte functor for the `f_700054aabc` chain | I |
| `0x7001298c10` | vtable thunk: this`+0x10` then tail-dispatch `f_70006071b0` | I |
| `0x7001298c74` | allocates a `0x30`-byte functor for the `f_700054aabc` chain | I |
| `0x7001298d24` | vtable thunk: this`+0x10` then tail-dispatch `f_70006072d0` | I |
| `0x7001298d88` | allocates a `0x30`-byte functor for the `f_700054aabc` chain | I |
| `0x7001298e38` | vtable thunk: this`+0x10` then tail-dispatch `f_700061cd50` | I |
| `0x7001298e9c` | allocates a `0x30`-byte functor, unwinds, tail `f_700129930c` | I |
| `0x700129930c` | thunk adding `+0x530` and `+0x2b0`, forwards to `f_7001299380` | I |
| `0x70012997c8` | allocates `0x50`-byte entry, checks `[x19+0x40]`, links via `f_7001299988` | I |
| `0x7001299988` | compares two nodes and their `+0x20` payloads, frees temporaries | I |
| `0x7001299acc` | allocates a `0x10`-byte callable holding object`+0x530` (186 ops) | I |
| `0x7001299ecc` | thunk adding `+0x5f8` and `+0x2b0`, forwards to `f_7001299f40` | I |
| `0x700129a388` | allocates `0x50`-byte entry, checks `[x19+0x40]`, links via `f_700129a548` | I |
| `0x700129a548` | compares two nodes and their `+0x20` payloads, frees temporaries | I |
| `0x700129a68c` | allocates a `0x10`-byte callable holding object`+0x5f8` (375 ops) | I |
| `0x700129ae4c` | thunk adding `+0x708` and `+0x2b0`, forwards to `f_700129aec0` | I |
| `0x700129b308` | allocates `0x50`-byte entry, checks `[x19+0x40]`, links via `f_700129b4c8` | I |
| `0x700129b4c8` | compares two nodes and their `+0x20` payloads, frees temporaries | I |
| `0x700129b60c` | allocates a `0x10`-byte callable holding object`+0x708` (505 ops) | I |
| `0x700129c108` | `BanklightRig` build over objects at `[x0]` gated by byte `+0x5e` | I |
| `0x700129c890` | empty 16-byte body with no operations | H |
| `0x700129c8a0` | empty 16-byte body with no operations | H |
| `0x700129c8b0` | zeroes a `0x68`-byte struct and calls `f_700054a338` | I |
| `0x700129c980` | destroys the container at `+0x38` and the `+0x58`-stride list at `+0x8` | I |
| `0x700129ca00` | computes a powf curve from the `+0x1ba` field, stores float at `+0xc` | C |
| `0x700129cbec` | initialises a (1,0) float pair via `f_70013f0ff0`/`f_70013f1020` | I |
| `0x700129cc50` | clamps the float at `+0x10` against 0.05 with powf, stores `+0x58` entry | C |
| `0x700129cf50` | roughness mip setup: powf on the `+0x58` entry, writes `+0x10`/`+0x20` | C |
| `0x700129d120` | grass colourisation: powf over the `+0x20` block with constant `0x3b4d0000` | C |
| `0x700129e0e0` | submits a GPU kick and reports a hang via `f_70005a1700` | C |
| `0x700129ea00` | constructor of the `+0x240` member: zeroes fields, stores the `+0xd08` pointer | I |
| `0x700129ea74` | sets `ScratchTexturePool` parameters: writes 1216.0 and clears the `+0x6b0` flag | I |
| `0x700129eb90` | constructor of the `+0x5f8` member, also initialises `+0x6d0` via `f_70012fd448` | I |
| `0x700129ec48` | sets `+0x1c`, `+0x20`, `+0x28` and conditionally calls `f_70005c3158` | I |
| `0x700129ec80` | destroys sub-objects at `+0x5770`/`+0xa7e0` then calls `f_700129ecc0` | I |
| `0x700129ecc0` | memset-constructs the `+0x6f8` object and indexes the table at `+0xf40` | I |
| `0x700129f09c` | clamps the `f_70005bd360` result at zero, else returns -1 | I |
| `0x700129f0bc` | GPU kick submitter with hang diagnostic, 33 callers | C |
| `0x700129f194` | gGpuState accessor then tail `f_70011f8f40` with the TLS block | I |
| `0x700129f1e4` | gGpuState accessor then tail `f_70011f85f0` with the TLS block | I |
| `0x700129f234` | zeroes the record and writes the `0xdeadf00d` sentinel at `+0x18` | I |
| `0x700129f254` | destructor: calls `f_70011f8040` and `f_700129f418`, frees buffers, restores sentinel | I |
| `0x700129f2c8` | resets the record: `f_70011f8040`, sentinel `+0x18`, clears flag bits at `+0x5` | I |
| `0x700129f304` | copies the `0x40`-byte descriptor and tail-initialises via `f_70011f7fb0` | I |
| `0x700129f3b8` | returns 0 when bit 31 of `+0xc` is set, else `f_70005d8f88` | I |
| `0x700129f3cc` | zero-initialises the `0x70`-byte object, keeping `x8` at `+0x0` | I |
| `0x700129f3f4` | sets bit 31 at `+0x0` and copies `x1` fields to `+0x8`/`+0x10` | I |
| `0x700129f41c` | resolves gGpuState and the thread block at TLS offset `0x11c0` | I |
| `0x700129f4d0` | linear strcasecmp search of the `+0x4b8` name table (`0xdf` entries) | C |
| `0x700129f540` | looks up a 16-byte key in the table at `+0x7d8` | I |
| `0x700129f8bc` | searches the `+0x7d8` table and returns the `+0x130`/`+0x138` entry | I |
| `0x700129fb54` | looks up a shader by id in the map at `+0x6d8` | I |
| `0x700129fd60` | sets the byte at `[x8+0x50]` and the `+0xf10` flag, then continues | I |
| `0x70012a02c0` | clears a texture descriptor and sets the count 7 at `+0xf0` | I |
| `0x70012a030c` | GPU kick via `EngineBaseCommandContext` with the hang diagnostic | C |
| `0x70012a0418` | command-context accessor with 34 callers, then TLS block at `0x11c8` | C |
| `0x70012a0828` | zeroes shader-record fields then tail `f_70011f7ce0` | I |
| `0x70012a0850` | appends node `x1` to the list at `[x0]` and links `+0x70` | I |
| `0x70012a0874` | bounds-checked index into the `+0xb8` array (count `+0xc0`) | I |
| `0x70012a0f58` | large GPU kick (1112 ops) around `f_70011f9030` with the hang diagnostic | C |
| `0x70012a211c` | resolves element `x1` from the `+0x20` array (stride `0x40`) into `[x2]` | I |
| `0x70012a215c` | registers a per-thread table entry from the `+0xf0` index and `+0xda` byte | I |
| `0x70012a21d0` | per-thread table lookup with strcasecmp over the `+0xf0` slot | C |
| `0x70012a2284` | updates a per-thread table slot with the pointer at `+0x8` | I |
| `0x70012a22fc` | submits a render-state command: `f_70005d8be0` then `f_70011f8f50` | I |
| `0x70012a2500` | scans the `+0x4b8` table and sets flag `0x20` at `+0xec` | I |
| `0x70012a25a0` | scans the `+0x4b8` table up to `0x6f8` and sets `0x20` at `+0xec` | I |
| `0x70012a25ec` | resolves the per-thread entry for phdither and sets byte `+0x15` | I |
| `0x70012a2950` | walks a linked list comparing the name at `+0x8` with strcasecmp | C |
| `0x70012a29b0` | linear strcasecmp search of the `+0xb8` array (count `+0xc0`) | C |
| `0x70012a2a50` | calls `f_70012a030c` then adjusts the per-thread table at `0x1768` | I |
| `0x70012a2b00` | linear search of the `+0x300` table (`0x6f8` bytes) for id `x0` | I |
| `0x70012a2b44` | dispatch setup (3,1,`0xa1`,`0x80`) then writes the `+0x980` block | I |
| `0x70012a2e84` | copies the 32-bit field at `+0x4` to `+0x0` | I |
| `0x70012a35d0` | registers model dependencies unless bit 5 of `+0x194` is set | C |
| `0x70012a3810` | copies the model dependency table via memcpy, stores an entry at `[x25]` | C |
| `0x70012a3a90` | allocates and clears one dependency array (new[], memset, memcpy) | C |
| `0x70012a3d40` | builds the larger dependency array and frees the previous one | C |
| `0x70012a42e0` | patches a dependency record offset at `+0x14` from the `+0x1c0` base | I |
| `0x70012a4460` | searches the 16-bit id array at `+0x2e` and returns its index | I |
| `0x70012a44b0` | dispatches per record to `f_70012a3a90`/`f_70012a3d40` over the `+0x60` count | I |
| `0x70012a4610` | iterates the `+0x60` records calling `f_70012a42e0` | I |
| `0x70012a4660` | binary-searches the `+0x2e` id array using the range from `[x1]` | I |
| `0x70012a46c4` | initialises a descriptor: `0xff` at `+0x0` and `+0x48`, zeroes the rest | I |
| `0x70012a46f0` | aligned copy of `x1` bytes via memcpy into the `+0x8` buffer | C |
| `0x70012a4914` | grows the buffer for `x1` more bytes and copies via `f_70012a46f0` | I |
| `0x70012a496c` | appends an item through `f_70005d8f88` into the buffer with memcpy | C |
| `0x70012a4a80` | copies the record behind `+0xeb0` through memcpy after `f_70012b3460` | C |
| `0x70012a4b30` | binds the current thread block at `+0xe20` via `GetCurrentThread` | C |
| `0x70012a4bf0` | verifies the current thread `+0xe20` entry, 15 callers | C |
| `0x70012a4cd0` | builds a hash table: `__next_prime` bucket count, nodes via `f_70012a5070` | C |
| `0x70012a5070` | aligned array allocation with bad_array_new_length guard, then `f_70012a52d0` | C |
| `0x70012a52d0` | runs six setup calls and sets the flag at `+0x94c` | I |
| `0x70012a5660` | empty 16-byte body with no operations | H |
| `0x70012a5670` | writes zero to the byte at `+0x0` twice | I |
| `0x70012a56a0` | copies 16 bytes from `[x0]` to `x8+0x9fc` | I |
| `0x70012a56c0` | copies fields from `+0x9fc` and zeroes the float slots at `+0x0`/`+0xc` | I |
| `0x70012a56f0` | copies `x0`'s `0x20`-byte block into base`+0x770+0x9f8` | I |
| `0x70012a5720` | zeroes the `0x14`-byte record at `x8+0x9f8` | I |
| `0x70012a5e50` | spills `x19`-`x28`; 968-op body elided, purpose unknown | H |
| `0x70012a6e20` | memsets a buffer then fetches an element via `f_70012bb57c` | I |
| `0x70012a8020` | tail-forwards to `f_70012a8030` after copying 16 stack bytes | I |
| `0x70012a8900` | tail-forwards to `f_70012a8910` after copying 16 stack bytes | I |
| `0x70012a9cf0` | reads byte at `+0x60`, calls `SCREAM` audio `f_7000591760` | I |
| `0x70012a9e50` | reads byte at `+0x60`, calls `SCREAM` `f_7000590ce0` | I |
| `0x70012a9f50` | technique setup that warns on a null technique | C |
| `0x70012aa1a0` | returns 0 | I |
| `0x70012aa1b0` | null-checks `+0x1c0` then builds array with operator new[] | I |
| `0x70012aa4f0` | null-checks `+0x1c0`, reads `+0x258`, Null fallback | C |
| `0x70012aad10` | frees pointer at `+0x8` then zeroes dword at `+0x4` | I |
| `0x70012aad3c` | calls six setup functions in fixed order, stores result | I |
| `0x70012aadf4` | sets bit 0 of byte at object`+0xd0+0x109a08` | I |
| `0x70012aae40` | calls `f_70005b15f0`(3,1,`0x85`,`0x10`), zeroes 16-byte object | I |
| `0x70012aae8c` | virtual call through vtable`+0x50`, stores result at `+0x0` | I |
| `0x70012aaee0` | kick wait: logs hang in kick, tail `f_70000001d0` | C |
| `0x70012aaf90` | resolves shader bank entries `+0x422` and `+0xa4a` into `+0xaf0` | C |
| `0x70012ab24c` | constructs two sub-objects via `f_70012ad9b4`, clears fields | I |
| `0x70012ab290` | destroys members at `+0x88` and `+0xc8`, clears `+0x20` | I |
| `0x70012ab30c` | bails when argument null, else calls `f_70012ab380` | I |
| `0x70012ab8f4` | returns 1 when `LD64[x0]` equals magic `0x0cafef00dbad` | I |
| `0x70012ab910` | grows a vector to `x1` elements using `MemAlign` allocator | C |
| `0x70012abe3c` | stores 16 bytes then tails `f_7000597060` with chosen source | I |
| `0x70012ad424` | divides the float at `+0x134` by a constant | I |
| `0x70012ad440` | grows the vector at `+0x0` to `x1` elements with `MemAlign` | C |
| `0x70012ad518` | skips when count at `+0x28` is zero, else submits `f_70005af808` | I |
| `0x70012adafc` | validates the magic tag, frees and memsets members | I |
| `0x70012ae780` | destructor freeing owned pointers at `+0x0` and `+0x10` | I |
| `0x70012aeb24` | registers hair geometry, camera and player-alpha shader entries | C |
| `0x70012aeb74` | allocates `0x10`-byte object holding base`+0x788` pointer | I |
| `0x70012aebe0` | hash-map lookup comparing stored key bytes with memcmp | I |
| `0x70012aee10` | hash-map insert that grows buckets using `__next_prime` | C |
| `0x70012af280` | aligned array allocation, throws bad_array_new_length on bad size | C |
| `0x70012af4e0` | writes float parameter pairs at base`+0xaa8` and `+0xc8` | I |
| `0x70012af770` | ramp setup reading a field then calling `f_70012af8bc` | C |
| `0x70012afbb0` | second ramp setup variant calling `f_70012af8bc` | C |
| `0x70012b01b0` | reads the scalpTexture entry through `f_70012afee0` | C |
| `0x70012b0950` | builds a basic_string copy of a C string | C |
| `0x70012b0a60` | resolves `HairColorizationDefinition` under the $(`PLATFORM`) path | C |
| `0x70012b0f00` | bounds-checks an index against count at `+0x610`, returns flag | I |
| `0x70012b0f60` | string-keyed hash lookup using memcmp and memmove | I |
| `0x70012b1110` | lazily builds the hair colorization material when `+0x618` flag is clear | C |
| `0x70012b12c0` | copies a ramp element array into a new allocated buffer | I |
| `0x70012b14c0` | resizes a vector using count at `+0x8`, `MemAlign` and memset | C |
| `0x70012b1830` | passes ramp data through nlohmann JSON serialisation | C |
| `0x70012b1c38` | assigns a string range into a basic_string via memmove | C |
| `0x70012b1db0` | copies a `std::string` handling short and long forms | C |
| `0x70012b1f40` | reads string size then calls `f_70012b203c` per character | I |
| `0x70012b203c` | replaces a range inside a basic_string using memmove | I |
| `0x70012b2210` | rebuilds a vector of `0x20`-byte elements with operator new | I |
| `0x70012b2364` | zero-initialises a `0x68`-byte object's scalar fields | I |
| `0x70012b2384` | same field zeroing used when resetting the object | I |
| `0x70012b23a4` | installs vtable from base`+0x7b8`, zeroes fields, sets `+0x48` | I |
| `0x70012b2434` | destructor calling `f_70012b350c` then freeing this | I |
| `0x70012b24d0` | cleanup guarded by tls`+0xd08`, frees pool storage, resets object | I |
| `0x70012b2684` | virtual call at vtable`+0x18` then resets `+0x8`/`+0x18`/`+0x30` | I |
| `0x70012b26b8` | allocates and constructs a node into pool at `+0xd08` | I |
| `0x70012b2998` | initialises range fields from `x1`/`x2` when `x1` is non-null | I |
| `0x70012b2a20` | reads count `+0x30`, dispatches virtual `+0x18`, releases storage | I |
| `0x70012b2c00` | virtual call at `+0x10` with range from `+0x8`, flag 9 | I |
| `0x70012b2c90` | large reset touching `+0x3d8` and thread-local tpidr`+0x18` | I |
| `0x70012b31c4` | compares `f_70012b3530` thread index with dword at `+0x9b0` | I |
| `0x70012b31fc` | pushes one of two pointers onto a stack at `+0x50` | I |
| `0x70012b3230` | frees node storage then reinitialises it from pool `+0xd08` | I |
| `0x70012b33fc` | pops the stack at `+0x50` and frees the entry | I |
| `0x70012b3460` | copies slot `+0x18` into ring slots `+0x130`, `+0x248`, `+0x360` | I |
| `0x70012b34a4` | releases object at `+0xbc0` via virtual call then free | I |
| `0x70012b3530` | returns current thread index via `nn::os::GetCurrentThread` | C |
| `0x70012b36b0` | guards on graphics state `+0xd28` then memsets a descriptor | I |
| `0x70012b37c0` | memcpy of a descriptor under the `+0xd28` graphics-state check | I |
| `0x70012b3910` | small memcpy guarded by `+0xd28`, sets two int args | I |
| `0x70012b3990` | copies a three-int tuple then calls `f_70012a496c` | I |
| `0x70012b3d00` | larger guarded descriptor memcpy in the same family | I |
| `0x70012b3ea0` | registers shader parameter offsets `+0x515` and `+0x71d` | I |
| `0x70012b40c0` | copies a descriptor then tail-calls `f_70012a496c` | I |
| `0x70012b4170` | reads the tls`+0x1768` slot then calls `f_70012a4914` | I |
| `0x70012b41e0` | touches the tls`+0x1768` graphics slot and returns | I |
| `0x70012b4240` | zeroes a dword field of the tls`+0x1768` object | I |
| `0x70012b4290` | four-argument descriptor copy into the graphics state | I |
| `0x70012b43f0` | copies a three-int tuple with zero third then `f_70012a496c` | I |
| `0x70012b4490` | very large texture upload routine ending in `f_70012b3a30` | I |
| `0x70012b56c0` | texture copy variant for named assets, tail `f_70012b3a30` | I |
| `0x70012b5ce0` | reads dwords `+0x290` and `+0x294` of the tls`+0x1768` state | I |
| `0x70012b5d80` | enumerates GPU resources when tls`+0xd30` is set | I |
| `0x70012b60ec` | stores `x1` into `+0xb30` entry indexed by `LD32[x1+0xf0]` | I |
| `0x70012b6120` | searches the `0x28`-stride table and returns field `+0x8` | I |
| `0x70012b6180` | finds the table entry whose dword at `+0x4` equals `x1` | I |
| `0x70012b61b0` | case-insensitive search of a name table using strcasecmp | C |
| `0x70012b62d0` | `0x28`-stride table lookup returning the pointer at `+0x8` | I |
| `0x70012b6330` | counts matching entries in the `0x28`-stride table | I |
| `0x70012b63a0` | writes 16 bytes into the table slot picked by a 2-bit field | I |
| `0x70012b63f0` | finds a table entry by prefix-insensitive name match | C |
| `0x70012b67a0` | strcpy of a texture slot name then register via `f_70012b8b90` | C |
| `0x70012b6890` | returns early when id is -1, else calls `f_70011d5ed0` | I |
| `0x70012b6980` | registers a resource by id in `+0xb30`, memsets new entry | I |
| `0x70012b6ea0` | submits pass when `+0x60` count nonzero, uploads skinning matrices | C |
| `0x70012b6fe0` | clears bit `x1` in a bitmap covering `0x180` bits | I |
| `0x70012b7030` | vector construction and copy with the `MemAlign` allocator | C |
| `0x70012b71c0` | frees GPU storage at `+0x198` when `+0x190` bit 1 set | I |
| `0x70012b72a0` | frees resources, calling Null and LG + Batting Average helpers | C |
| `0x70012b7d1c` | allocates graphics memory for the `+0x1a8` buffer | C |
| `0x70012b8300` | teardown keyed on `+0x194` bit 5 and list at `+0x2c0` | I |
| `0x70012b8528` | creates a model from the tls`+0x17e0` cache, Null fallback | C |
| `0x70012b86a0` | walks the `+0x2c0` linked list while `+0x194` bit 5 clear | I |
| `0x70012b8b90` | model setup; checks `+0x190` bit 0 then loads sub-resources | I |
| `0x70012b98f0` | appends `x1` to the `+0x2c0` list and sets `+0x194` bit 5 | I |
| `0x70012ba090` | destroys three sub-objects at `+0x410`, `+0x460`, `+0x4b0` | I |
| `0x70012ba320` | initialises `0x50`-byte object, vtable from base`+0x808`, count 3 | I |
| `0x70012ba34c` | constructs an element from source at `+0x8` via `f_70005477d0` | I |
| `0x70012ba3cc` | destructor calling `f_70012ba34c` then freeing this | I |
| `0x70012ba540` | one-time guarded lookup of a modelled asset by name | C |
| `0x70012ba7c8` | compares `x0` against cached pointers at `+0x690` and `+0x6e0` | I |
| `0x70012ba9e0` | creates three items in the `+0x680` array from pool `+0xd58` | I |
| `0x70012baa80` | initialises a string table header with self pointer and count | I |
| `0x70012bad5c` | indexes a `0x18`-stride array at base`+0x4a8` by `LD32[x0]` | I |
| `0x70012bafe0` | matches a name against entries when `+0x38` count is at least 1 | I |
| `0x70012bb238` | uploads skinning matrices then frees when `+0x30` nonzero | C |
| `0x70012bb270` | draw loop over `+0x70` entries calling pass setup `f_70012a9f50` | I |
| `0x70012bb568` | returns 1 and calls `f_70011f80a0` when `+0x30` nonzero | I |
| `0x70012bb57c` | bounds-checked index into the `+0x68` array, stride `0x10` | I |
| `0x70012bb59c` | returns 0 | I |
| `0x70012bb5a4` | returns 0 (empty stub with four callers) | I |
| `0x70012bb5ac` | initialises a draw parameter struct with a constant at `+0x48` | I |
| `0x70012bb640` | vertex buffer lookup by the 16-bit id at `+0x6` | I |
| `0x70012bb678` | lookup by 16-bit id at `+0x6` then extract via `f_700129f3b8` | I |
| `0x70012bb8a0` | scans the `+0x68` array, count `+0x60`, stride `0x10` | I |
| `0x70012bb8ec` | frees two owned buffers and zeroes their fields | I |
| `0x70012bb940` | bounds-checked index into the `+0x78` array, stride `0x10` | I |
| `0x70012bb960` | id lookup with a -1 guard then calls `f_70011d5f70` | I |
| `0x70012bba50` | writes `x2` into the `+0x78` element's dword array | I |
| `0x70012bbb50` | allocates and memsets the `+0x68` array counted by `+0x60` | I |
| `0x70012bbd50` | range-checked accessor calling `f_70011d6020` | I |
| `0x70012bbe20` | case-insensitive search of the `+0xd0` name array | C |
| `0x70012bbed0` | second strcasecmp search over the `+0xd0`/`+0xd8` name array | C |
| `0x70012bc130` | strcasecmp search then calls `f_70012bc020` with the index | C |
| `0x70012bc200` | walks a length-prefixed record list at `+0x140`, rebuilding it | I |
| `0x70012bc2c0` | attaches the `POSITION_DELTA` attribute to the object | C |
| `0x70012bc4c0` | stores 16 bytes into the `+0x80` element selected by `x1` | I |
| `0x70012bc5c0` | builds strings for each of the `+0x70` entries | I |
| `0x70012bcac0` | case-insensitive search over the `+0xa8`/`+0xc0` name tables | C |
| `0x70012bcca0` | pointer-to-index conversion for the `0x10`-stride array at `+0x68` | I |
| `0x70012bccd0` | case-insensitive search over the `+0xc8` name table | C |
| `0x70012bcd7c` | builds a bar-name key and returns the matching `+0x78` entry | C |
| `0x70012bcdc0` | iterates the `+0x70` entries calling `f_70011d6000` | I |
| `0x70012bce7c` | same pointer-to-index conversion for the `+0x68` array | I |
| `0x70012bcea0` | range-checks a pointer against the `+0x1a8` buffer sized `+0x1b8` | I |
| `0x70012bcf0c` | strncpy of a name into `+0x4b0` with NUL at `+0x3f` | C |
| `0x70012bd0ec` | resolves the `POSITION` attribute then calls `f_70011f8030` | C |
| `0x70012bd1d4` | forwards eight arguments to `f_70012bd220` with `+0x1c0` buffer | I |
| `0x70012bd220` | runs a draw using the vertex buffer from `f_70012a211c` | I |
| `0x70012bd414` | draw-submit variant ending in a `f_70005db860` tail call | I |
| `0x70012bd5c8` | forwards to `f_70012bd220` with mode 1 and nine args | I |
| `0x70012bd620` | draw setup using the vertex-buffer id from `+0x8` | I |
| `0x70012bd800` | per-entry draw copying vertex data with memcpy | I |
| `0x70012bda20` | builds a string-keyed record then calls `f_70012bdca0` | I |
| `0x70012bdca0` | returns 0 or the count at `+0xa0`, tails `f_70012aa1a0` | I |
| `0x70012bdfb0` | compares `x0` with the cached pointer at base`+0xa00` then rebuilds | I |
| `0x70012be298` | extracts the filename with strrchr('/') and copies it | C |
| `0x70012be3f0` | destroys `0x70`-stride material elements stored from `+0x178` | C |
| `0x70012bea00` | large string and array rebuild with strlen, `MemAlign`, memmove | I |
| `0x70012bef00` | rebuilds a vector of `0x18`-byte elements, freeing the old | I |
| `0x70012bf510` | frees the `+0x18` sub-buffer when count at `+0x20` nonzero | I |
| `0x70012bf5e0` | grows a vector using operator new[] and the `MemAlign` allocator | I |
| `0x70012bfa18` | computes the element offset between the array pointers at `+0x8` | I |
| `0x70012bfa60` | large mesh setup storing `x1` at `+0x0` then drawing | I |
| `0x70012bfea0` | iterates the `+0x70` entries calling `f_70011a9b68` | I |
| `0x70012bff70` | destroys three Method_Broadcaster members and frees this | C |

</details>
<details>
<summary><code>0x70012c0000</code> to <code>0x70012fffff</code> · 254 functions</summary>

| Address | Role | Tag |
|---|---|---|
| `0x70012c092c` | allocates `0x10` bytes storing a pointer to base`+0x908` | I |
| `0x70012c0968` | creates the object only when state at `+0x10` is 0 or 1 | I |
| `0x70012c09d8` | destructor: two `f_700054b114` calls then free | I |
| `0x70012c0a3c` | allocates a `0x30`-byte node and constructs its sub-objects | I |
| `0x70012c0c2c` | allocates a `0x50`-byte container wiring the `+0x40` member | I |
| `0x70012c0dec` | compares and unlinks nodes by their `+0x20` members | I |
| `0x70012c0f30` | allocates `0x10` bytes storing a pointer to base`+0x9c0` | I |
| `0x70012c10e4` | second `0x50`-byte container variant allocating and wiring `+0x40` | I |
| `0x70012c12a4` | compares and unlinks `+0x20` members then frees, variant | I |
| `0x70012c13e8` | allocates `0x10` bytes storing a pointer to base`+0xa40` | I |
| `0x70012c1b80` | resizes a 2-byte-element container with `MemAlign` and memset | I |
| `0x70012c2110` | sort comparator for two 16-bit-keyed entries using strcasecmp | C |
| `0x70012c2220` | comparator on entry names and 16-bit keys | C |
| `0x70012c2370` | third sort comparator using strcasecmp and a 16-bit key | C |
| `0x70012c24e0` | sorts small runs of five via the `f_70012c2780` comparison | I |
| `0x70012c26b0` | insertion into a sorted run comparing 16-bit keys | I |
| `0x70012c2780` | wraps `f_70012c26b0` with another 16-bit key comparison | I |
| `0x70012c2870` | search comparator handling runs shorter than two entries | I |
| `0x70012c2a20` | comparator on the `x3` axis with 16-bit keys | I |
| `0x70012c2bb0` | builds a vector of `0x70`-byte materials from `+0x8` | I |
| `0x70012c2dc0` | copies a vector into new storage with memcpy | I |
| `0x70012c30a0` | vector assignment: length check, free old, allocate new | C |
| `0x70012c3220` | resizes a vector of 8-byte elements with `MemAlign` | I |
| `0x70012c3464` | frees the `+0x20` buffer with 8-byte header, clears fields | I |
| `0x70012c349c` | same `+0x20` buffer free and field clear, variant | I |
| `0x70012c34f0` | initialises a `0xb4`-byte object and bumps the refcount at base`+0x848` | I |
| `0x70012c3558` | releases a pool-backed object guarded by tls`+0xd08` | I |
| `0x70012c373c` | calls `f_70012c3558` then zeroes the count at `+0x60` | I |
| `0x70012c3760` | rebuilds a strided array with operator new[], memcpy and memset | I |
| `0x70012c3c00` | draw submit: skinning upload then `f_70012bb270` for the `+0x68` group | I |
| `0x70012c3d50` | second draw-submit variant calling `f_70012bb270` | I |
| `0x70012c3ea0` | recursively scans children at `+0x68`, OR-ing `f_70012b6330` results | I |
| `0x70012c4234` | allocates a buffer with new[] and fills it via memset/memcpy | I |
| `0x70012c4430` | compares the float at `+0x68` then calls `f_70012c4234` | I |
| `0x70012c4770` | same float path; stores `x1`/`x4` on stack then calls `f_70012c4234` | I |
| `0x70012c4980` | returns early when `+0x68` or `+0x18` is null, else calls `f_70012b63a0` | I |
| `0x70012c4a90` | guards on `+0x68`/`+0x18` then calls `f_70012b60ec` and returns 1 | I |
| `0x70012c4c78` | tail-calls `f_70012b6fe0` on this`+0x30` when `+0x68` non-null | I |
| `0x70012c4c94` | tests bit `x1` of the `+0x30` flag word using the `+0x70` shift | I |
| `0x70012c4ce0` | releases fields at `+0x28`,`+0x30`,`+0x38` then continues into `f_70012c4d40` | I |
| `0x70012c4d40` | releases fields at `+0xd8`,`+0xe0`,`+0xe8` of the `+0xf30` region | I |
| `0x70012c54ec` | lazily creates the singleton at `+0xdc0` with `MemAlign` and memset | I |
| `0x70012c5e9c` | resets fields `+0xc3c` and `+0x378` then calls `f_700129f540` | I |
| `0x70012c62a0` | toggles the int at `+0x101e38` between 0 and 1 when `+0xbf8` set | I |
| `0x70012c62d0` | long setup loading float 274.0f and zeroing a vector | I |
| `0x70012c6a14` | turns `+0x50` byte into a 0/1 argument for the shader loader | I |
| `0x70012c6a2c` | stores `x8` at `+0xba8` and `x1` at `+0x101ee0+0xe50`, returns mode==7 | I |
| `0x70012c6df8` | reads byte `+0xc43` and int `+0xb8`, returns comparison against 7 | I |
| `0x70012c6e5c` | computes a sin/cos pair and stores floats at `+0x101c48` | I |
| `0x70012c7568` | builds a `LightingProxy` and tests `f_700076ce78`()==7 | I |
| `0x70012c7ed4` | predicate on the `+0xc43` flag, the `+0xb8` field and a counter | I |
| `0x70012c8470` | one-time initialisation guarded by `__cxa_guard_acquire` | C |
| `0x70012c8ca4` | writes `x1` into byte `+0xc43` and returns whether it changed | I |
| `0x70012c8cbc` | returns float constants 0.0 and 5.0 plus `x8` | I |
| `0x70012c8cd0` | checks `+0xc43` then calls `f_7001297160` and five more helpers | I |
| `0x70012c9408` | indexes by `+0xd38` and reads byte `+0x101d56` before the call | I |
| `0x70012ca5f8` | computes an atan2f pair and stores floats at `+0x20`/`+0x30` | I |
| `0x70012cad00` | applies a powf curve across many float parameters | I |
| `0x70012cbb90` | walks the list at `+0x1018a8`, filtering entries by a byte | I |
| `0x70012d0920` | reads float `+0x14` and calls `f_70012d49b0` with 2.0f | I |
| `0x70012d0c20` | lazily constructs the singleton cached at `+0xdc0` | I |
| `0x70012d0f5c` | copies the index from `+0x180`/`+0x188` into `+0xc44` | I |
| `0x70012d0fcc` | sets byte `+0xc2d` then calls `f_70012d1e04` and `f_700076ce78` | I |
| `0x70012d1564` | stores byte `+0xc2f` then demotes state `+0xc44` from 5 to 2 | I |
| `0x70012d1584` | advances a phase timer with fmod and five f_7001269xxx helpers | I |
| `0x70012d1834` | splits a float with modff, copies bytes, calls `f_70012e5350` | I |
| `0x70012d1dd0` | writes two floats indexed by `+0xd38` through out pointers | I |
| `0x70012d1e04` | ORs `0x300` into the flags at `+0xd3c` after four helper calls | I |
| `0x70012d20a0` | calls `f_7000d52680` then reads the float at `+0x460` | I |
| `0x70012d2170` | creates the object cached at `+0x868` with `MemAlign` and memset | I |
| `0x70012d2468` | accumulates floats at `+0xd00`..`+0xd08`, releases the guard at `+0xd48` | I |
| `0x70012d49b0` | computes expf of a value scaled by 0.001f | I |
| `0x70012d4ce0` | sets `+0x3d8`=1, calls atanf and `f_70012a215c` using `+0x3c8` | I |
| `0x70012d55d0` | decrements the counter at `+0x948` when the `+0x50` byte is zero | I |
| `0x70012d5684` | reads and clears the float flag at `+0x3dc`, returning whether set | I |
| `0x70012d5710` | computes an expf falloff over the range [0, `x2`) | I |
| `0x70012d57a0` | loops while the count at `+0x24` exceeds 1, calling `f_70012a215c` | I |
| `0x70012d5848` | calls `f_70005b15f0`(3,1,`0x9e`,`0x400`) then memcpy | I |
| `0x70012d58d0` | sets flag `+0xc31` then allocates via `f_70005b15f0`(3,1,`0x9e`,`0x400`) | I |
| `0x70012d5940` | compares the handles at `+0x5d8`/`+0x5e0` and allocates a record | I |
| `0x70012d5bac` | writes `x1` low bit into byte `+0x9c0` when it changes | I |
| `0x70012d8510` | loads the handle id from `+0x5c`/`+0x5e` and calls `SetEnvironmentChanger` | C |
| `0x70012d85f4` | virtual dispatch on the object picked from `+0x180`/`+0x188` | I |
| `0x70012d8640` | loads the `+0x18` handle and calls the `LightRig` helper `f_70011e28b0` | C |
| `0x70012d8724` | tests bit `0x400000` of `+0x1013a4` and resets `+0xae8`/`+0xc31` | I |
| `0x70012d8768` | calls `f_70012d5bd0` with -1.0f then tail-calls `f_70012d8840` | I |
| `0x70012d8840` | large render setup: pool allocation, memset, GPU kick `f_70005a1700` | I |
| `0x70012d98a8` | copies at most 31 chars into `+0x41` and tail-calls `f_70012b2384` | I |
| `0x70012d99e4` | sets bit 12 of `+0x2c` from `x1` and marks `+0x160` | I |
| `0x70012d9a18` | ensures the cached object at `+0x868` exists and returns its status | I |
| `0x70012d9b00` | selects between the pointers at `+0xdd0` and `+0x17e0` by float compare | I |
| `0x70012d9c04` | stores `f_70005a1b80`'s result at `+0x16c` and returns 0 | I |
| `0x70012d9c6c` | clears six counters at `+0xca8`..`+0xcd0`, setting one to `0x400` | I |
| `0x70012d9cbc` | when `+0xb78` holds an object, fetches `+0xb90`/`+0x5f8` and calls it | I |
| `0x70012d9d10` | resolves a Model through `f_70012b7f30` and stores into `+0x3b8` | I |
| `0x70012d9e24` | indexes by `+0xd38` and calls four helpers with that index | I |
| `0x70012da15c` | computes a matrix block and stores it at `+0xa0`/`+0xb0` | I |
| `0x70012da7d0` | large matrix pass gated on game mode == 7 | I |
| `0x70012dd350` | bakes the night light rig, storing ints and byte `+0x1ed` | I |
| `0x70012dd728` | gated on `+0xce8`; renders PIP background textures via `f_70012dca58` | I |
| `0x70012e2c48` | frees the buffers listed from `+0x9c0` and `+0xd10` | I |
| `0x70012e2dd8` | constructs the Method_Broadcaster subobjects at `+0x880`/`+0x888` | C |
| `0x70012e32a4` | vtable slot 1 destructor releasing subobjects at `+0x10` and `+0x228` | I |
| `0x70012e3308` | vtable slot: allocates a `0x30`-byte object with operator new | I |
| `0x70012e33b8` | second vtable's destructor: destroys the `+0x10` and `+0x228` subobjects | I |
| `0x70012e341c` | vtable slot: allocates `0x30` bytes then calls `f_7000012630` | I |
| `0x70012e3890` | rebinds the light-rig pointer after comparing, calling `f_70011e28b0` | I |
| `0x70012e39d0` | rebinds the `FluxGroup` handle and clears the `+0xd0` field | C |
| `0x70012e3d94` | sets the base from `+0x2c8+0x10` and calls `f_70005afbc4` | I |
| `0x70012e4048` | initialises a proxy: stores 6 at `+0x44`/`+0x4c`, creates two objects | I |
| `0x70012e4220` | calls the `+0xdc0` singleton getter, a predicate, then creates a GPU object | I |
| `0x70012e42e0` | returns 0 after checking g_pGpuState for the `+0xd30` object | I |
| `0x70012e4374` | stores `x1` and commits the GPU object at `+0xd30` | I |
| `0x70012e4480` | creates the GPU object at `+0xd30` then runs its 850-op setup | I |
| `0x70012e52cc` | stores `x1` at `+0xe8` then tail-calls `f_70012e4570` | I |
| `0x70012e5300` | destructor: releases the `+0x2c8`-based subobject then frees this | I |
| `0x70012e5350` | converts angles with sinf, cosf, asinf, acosf and atan2f | I |
| `0x70012e6430` | fills float fields at `+0x10`/`+0x20`/`+0x2c`/`+0x78` then tail-calls `f_7001c203e0` | I |
| `0x70012e6794` | sets flag bits in `+0x154` and stores a pointer at `+0x30` | I |
| `0x70012e6894` | copies three float pairs from `x1` into `x0`, tail `f_70012e6944` | I |
| `0x70012e6944` | recomputes geometry from float `+0x124` when `+0x154` bit 0 clear | I |
| `0x70012e6ef0` | computes a UV/aspect transform from the floats at `+0x11c`/`+0x120` | I |
| `0x70012e7290` | returns the four floats at `+0x12c`, `+0x130`, `+0x134`, `+0x138` | I |
| `0x70012e7388` | offsets four floats by 0.5 and clears bit 3 of `+0x154` | I |
| `0x70012e7450` | writes the floats `+0x134` and `+0x138` to the out pointer | I |
| `0x70012e7464` | builds a sign-flipped min/max pair from `+0x120`/`+0x130`/`+0x138` | I |
| `0x70012e7550` | same sign-flipped min/max computation over `+0x120`/`+0x130`/`+0x138` | I |
| `0x70012e778c` | clears bit 4 of `+0x154`, rounds a float, stores at `+0x108` | I |
| `0x70012e794c` | vtable slot 3: clears nine pointer fields at `+0x10` through `+0x108` | I |
| `0x70012e7974` | chooses flags from bit 0 of `+0x154`, tail-calls `f_70005a1300` | I |
| `0x70012e79dc` | clears `+0x120`/`+0x20`/`+0x0` then tail-calls the texture loader | I |
| `0x70012e7ed0` | frees the array at `+0x8` through free and `f_700058d1e0` | I |
| `0x70012e7f64` | clears bytes `+0xd` then `+0xc`, guarding a null object | I |
| `0x70012e7f80` | scans the array at `+0x10`/`+0x18` for a matching entry | I |
| `0x70012e8050` | finds the table slot in `+0x8` matching `x1` and resets it | I |
| `0x70012e8170` | acquires a free slot, yielding the thread while it waits | I |
| `0x70012e843c` | clears a `0x480`-byte record and copies its name with strncpy | I |
| `0x70012e8740` | walks n entries at `+0x8`, clearing the `+0xc` field | I |
| `0x70012e87a0` | returns the 16-byte entry `x1` from the array at `+0x8` | I |
| `0x70012e87f4` | returns the int at `+0x8` of 16-byte entry `x1` | I |
| `0x70012e8820` | returns the first entry whose `+0xc` field is non-zero | I |
| `0x70012e8870` | linear-searches the array at `+0x8` for the value `x1` | I |
| `0x70012e88c0` | walks entries at `+0x8` then memsets a `0x144`-byte record | I |
| `0x70012e8d38` | vtable slot 1 destructor: resets base from `+0xee8` and destroys `+0xb18` | I |
| `0x70012e8d74` | deleting destructor: calls `f_70012e8d38` then frees this | I |
| `0x70012e8d98` | clears bit 6 of `+0x574` and frees the `+0xdd8` buffer | I |
| `0x70012e8e18` | vtable slot 14 GPU submit: builds a kick for `f_70005a1700` | I |
| `0x70012e91b8` | vtable slot 15: resets render state and zeroes the `+0xaec` counter | I |
| `0x70012e9294` | shadow-map setup with scale 1.0f, tail `f_70012e9960` | I |
| `0x70012e93e4` | chooses the scale from `+0xdd0`/`+0xdd8`, tail-calls `f_70012e9aa0` | I |
| `0x70012e94bc` | prepares render state at the `0x1760` thread offset for a shadow pass | I |
| `0x70012e96b0` | shadow pass with 0.25f scale, tail `f_70012e9960` | I |
| `0x70012e9804` | shadow pass with 2.0f scale, tail `f_70012e9960` | I |
| `0x70012e9960` | common shadow entry: calls `f_70013edc2c` then `f_70012e9aa0` | I |
| `0x70012e9aa0` | computes a depth range (20.0f/30.0f) and tail-calls `f_700130b394` | I |
| `0x70012e9d1c` | loads three floats, calls `f_700130b978`, returns its bool | I |
| `0x70012e9de0` | float multiply-add setup writing `+0x7c0`=1 and `+0xcc4`=0 | I |
| `0x70012ea0f0` | reads floats `+0xca0`..`+0xcb8` and walks the array at `+0xaf8` | I |
| `0x70012ea810` | multiplies six floats from `+0x130`..`+0x148`, stores at `+0x48` | I |
| `0x70012eaa00` | reads the path at `+0x18`/`+0x20`/`+0xc` and calls `f_70012eacb0` | I |
| `0x70012eacb0` | clamps against -0.1f and stores a three-float result | I |
| `0x70012eaee0` | virtual call then forwards to `f_70012ea810`/`f_70012eaa00` when `+0x4e8` set | I |
| `0x70012eaf50` | iterates the count at `+0xaec`, forwarding to `f_70012ea810`/`f_70012eaa00` | I |
| `0x70012eb20c` | resets `+0x9b4`/`+0x9bc` and calls log10f after a virtual call | I |
| `0x70012eb2c0` | builds a transform from six floats, stores 32 bytes at `+0x60` | I |
| `0x70012ebbec` | feeds `+0x320`/`+0x324`/`+0x38c` into `f_70012eb2c0` | I |
| `0x70012ebe70` | runs a six-call post-process chain over the object | I |
| `0x70012ec6c0` | selects one of two float pairs, sets `+0x64`=1 and `+0x68`=0 | I |
| `0x70012ec9b8` | indexes 32-byte records at `+0xaf8` and calls `f_70012ebe70` | I |
| `0x70012ecad0` | main render pass copying buffers, tail-calls `f_70012efa10` | I |
| `0x70012ef120` | initialiser zeroing `+0x0`/`+0x8`/`+0x10` and setting `+0x20`=1 | I |
| `0x70012ef138` | same field initialiser, then tail-calls `f_70012ef150` | I |
| `0x70012ef150` | reallocates a 64-byte-stride table with new[], freeing the old | I |
| `0x70012ef238` | grows the container via `f_70012ef280` and sets `+0x20`=1 | I |
| `0x70012ef280` | inserts an element into the vector at `+0x10` with a capacity check | I |
| `0x70012ef444` | erases through `f_70012ef480` and marks the container dirty | I |
| `0x70012ef480` | compares node keys at `+0x10` and unlinks the node | I |
| `0x70012ef5e8` | returns the 16-bit element `x1` of the array at `+0x28` | I |
| `0x70012ef608` | resets the container fields, preserving the top two flag bits of `+0x44` | I |
| `0x70012ef630` | resets then reserves space with new[] and memset | I |
| `0x70012ef80c` | reinitialises via `f_70012efa10` then allocates `x1` elements | I |
| `0x70012ef8e0` | frees the `+0x30` buffer if `+0x44` bit 4, then reallocates | I |
| `0x70012ef9b4` | copies `x1`'s element count into a `0x50`-stride view, tail `f_70012efaf0` | I |
| `0x70012efa10` | destructor: frees the owned buffer at `+0x20`, clears `+0x18` | I |
| `0x70012efaf0` | copies the source buffer at `+0x20` into a new array | I |
| `0x70012efc10` | destroys elements via `f_70013eb1ec` and frees the storage | I |
| `0x70012f002c` | tail-calls `f_70012efc10` with a null argument | I |
| `0x70012f0040` | copies `x1`'s key fields into `+0x38`/`+0x40`, clears `+0x44` bit 5 | I |
| `0x70012f0060` | rebuilds a container by copying `x1`'s element span into new storage | I |
| `0x70012f07a0` | looks up elements by a strcmp key, allocating when absent | I |
| `0x70012f0b30` | bulk-copies `x1`'s array into a freshly allocated block | I |
| `0x70012f0fa0` | scans the vector and returns the count minus `x1` | I |
| `0x70012f1558` | walks the container destroying entries via `f_70013eb1ec` | I |
| `0x70012f1920` | rebuilds the vector: allocates, copies elements, calls `f_70012f1ef0` | I |
| `0x70012f1ef0` | validates vector capacity as (end-start)/12, calls `f_70012f2090` | I |
| `0x70012f2090` | compares sizes then strcasecmp of names through `f_70013ecc10` | I |
| `0x70012f2200` | interpolates between the 16-byte records at `+0x10` using the `+0x28` weight | I |
| `0x70012f2250` | loads record `x1` from the array at `+0x10`, weighted by `+0x20` | I |
| `0x70012f2300` | same record lookup followed by a long neighbour loop | I |
| `0x70012f2cc0` | compares two records with strcmp, returning the ordering | I |
| `0x70012f2db0` | strcmp comparator over the names stored at `+0x0` | I |
| `0x70012f2ea0` | compares containers: element counts differ by 5, then compares entries | I |
| `0x70012f3070` | compares element keys via `f_70012f2db0` and strcmp | I |
| `0x70012f3150` | reallocates a vector of 12-byte elements using `MemAlign` | I |
| `0x70012f3428` | zeroes globals at `+0xc68`/`+0xf60` and stores 0.199f at `+0x3d0` | I |
| `0x70012f3560` | chains through globals clearing the flags at `+0x320`/`+0xa50`/`+0x1c8` | I |
| `0x70012f3604` | zeroes five global flags through pointers at `+0x320`..`+0xfb0` | I |
| `0x70012f3650` | reads the GPU state and tests the byte at `+0x328` | I |
| `0x70012f3740` | tears down render state when the byte at `+0x12b` is set | I |
| `0x70012f3938` | flush path submitting the GPU kick via `f_70005a1a90`/`f_70005a1700` | I |
| `0x70012f3ea8` | sets one flag to 1 and clears four globals, one to 8 | I |
| `0x70012f3f38` | packs three bytes and a float for the SPFX fade routine | C |
| `0x70012f4184` | tests the flag at `+0xfc8` then calls `f_70005e6b40` and `f_70013f1050` | I |
| `0x70012f4380` | clears byte `+0x12c` and releases the object behind `+0x264` | I |
| `0x70012f4418` | links list nodes and sets a global flag to 1 | I |
| `0x70012f44ac` | returns whether the byte at `+0x12b` is set | I |
| `0x70012f5820` | lazily allocates the object cached at `+0x50` from the `+0xd00` pool | I |
| `0x70012f5c30` | grows a vector with new[] and an overflow check through `f_7000011b30` | I |
| `0x70012f5ec0` | ensures the cache via `f_70012f5820` and returns the field at `+0x198` | I |
| `0x70012f5ee0` | decodes a texture block: allocates output, calls `f_70012fbc20`/`f_70012fcae4` | I |
| `0x70012f6710` | second codec path building output via `f_70012fc384`/`f_70012fcf68` | I |
| `0x70012f6ed0` | compresses a texture: dims check then `f_70012fbc20`/`f_70012fcae4` | I |
| `0x70012f7150` | reads the mip-size table at `+0xec` and kicks off the level copy | I |
| `0x70012f7290` | mip-level lookup at `+0xec` then calls `f_70012fc384`/`f_70012fcf68` | I |
| `0x70012f74c0` | converts a texture to `BC1_UNORM_NO_ALPHA` using `f_7000074c60` | C |
| `0x70012f81f0` | opens and parses a stream via `f_7000014430` and `f_70012f89b0` | I |
| `0x70012f8290` | unpacks a decoded image into the texture, then frees the buffer | I |
| `0x70012f89b0` | feeds a decoded stream through six helpers, returning status | I |
| `0x70012f8d90` | copies mip rows with memcpy and refreshes the decoder state | I |
| `0x70012f9bd0` | loads a .dds: allocates, copies rows, calls `f_70012fadb0`/`f_70012fb720` | I |
| `0x70012f9fd0` | vtable slot 0 destructor: calls `f_70012fa610` and frees the `+0x60` buffer | I |
| `0x70012fa0c8` | calls `f_70012f9fd0` then frees the object | I |
| `0x70012fa0f0` | increments counter at `+0x198`, builds string, memcpy | I |
| `0x70012fa610` | virtual dispatch via [obj`+0x18`]`+0x20` then tail `f_70012fa900` | I |
| `0x70012fa900` | frees buffer at `+0x0` and stores it at `+0x8` | I |
| `0x70012fa920` | rebuilds a `TEXTURE_COPY_TARGET` name string with new and memcpy | C |
| `0x70012fadb0` | copies a large vector with operator new[] and memcpy | I |
| `0x70012fb720` | copies width*height*4 bytes when strides match | I |
| `0x70012fba88` | appends elements to a vector, growing its buffer | I |
| `0x70012fbc40` | resolves `BC1_UNORM_NO_ALPHA` format and allocates object | C |
| `0x70012fc3a0` | same `BC1_UNORM` format resolution, tail `f_70012fcaf0` | C |
| `0x70012fcaf0` | reads handle at `+0x1e0` and its `LD16[+0x8]` | I |
| `0x70012fcf70` | same `+0x1e0` handle query, variant calling `f_7000087720` | I |
| `0x70012fd3f8` | releases `+0x1e0` sub-object flagged in `+0xe` bit 2 | I |
| `0x70012fd448` | clears fields `+0x4` through `+0x98` then tail `f_70012fd470` | I |
| `0x70012fd470` | destructor freeing `+0x18` and `+0x38`, clearing `+0x4` | I |
| `0x70012fd560` | computes 1 plus int(log2f(x)) | C |
| `0x70012fd580` | computes powf and builds texture via `f_70012fbc20` | C |
| `0x70012fd808` | zeroes `+0x0`..`+0x18`, stores `+0x28`, tail `f_70012fd820` | I |
| `0x70012fdaf0` | loads `+0xd00` and `+0xd38` fields, frees old storage | I |
| `0x70012fdd20` | lazily allocates object at `+0x70` via operator new | I |
| `0x70012fde88` | thread-local fallback at tpidr`+0x1760`, tail `f_70005a93ac` | I |
| `0x70012fdf14` | same thread-local fallback, calls `f_70005a8b04` and `f_70012a0418` | I |
| `0x70012fe270` | popcounts `+0x10` then calls `f_70012a0418` | I |

</details>
<details>
<summary><code>0x7001300000</code> to <code>0x700133ffff</code> · 358 functions</summary>

| Address | Role | Tag |
|---|---|---|
| `0x7001300304` | tests (`LD8[+0x1c6]` & `0xfe`) == 4, tail `f_70012ffdb0` | I |
| `0x70013003b0` | hash-table insert with `__next_prime` rehash, sets state 3 | C |
| `0x7001300aa0` | destructor freeing `+0x130` and destroying container at `+0x128` | I |
| `0x7001300b7c` | JSON value compare then tail `f_7001207140` | C |
| `0x7001300d0c` | compares pointers at `+0x10` and rebuilds container | I |
| `0x700130143c` | registers Method_Broadcaster handlers `f_7001301620` through `f_7001301f60` | C |
| `0x7001302168` | allocates `0x10`-byte node holding base`+0x250` | I |
| `0x70013021a4` | switches on `LD32[+0x10]`, creates `0x150`-byte object | I |
| `0x7001302354` | allocates `0x50`-byte object and initialises list from `+0x40` | I |
| `0x7001302514` | unlinks list nodes comparing fields at `+0x20`, frees | I |
| `0x7001302658` | allocates `0x10`-byte node holding base`+0x2d0` | I |
| `0x70013026ac` | destroys two containers at `+0x10`, tail `f_70006104f0` | I |
| `0x7001302710` | allocates `0x30`-byte node copying list at `+0x20` | I |
| `0x70013027c0` | destroys two containers at `+0x10`, tail `f_70006071b0` | I |
| `0x7001302824` | allocates `0x30`-byte node copying list at `+0x20` | I |
| `0x70013028d4` | destroys two containers at `+0x10`, tail `f_7000607480` | I |
| `0x7001302938` | allocates `0x30`-byte node copying list at `+0x20` | I |
| `0x70013029e8` | destroys two containers at `+0x10`, tail `f_700061cd50` | I |
| `0x7001302a4c` | allocates `0x30`-byte node, copies string at `+0x8` | I |
| `0x7001303080` | grows a vector of formatted floats via operator new | I |
| `0x700130330c` | initialises `+0x18`..`+0x58` fields from `+0xd08` | I |
| `0x70013033b0` | rebuilds render data when byte `+0xb0` is set | I |
| `0x7001303784` | copies field `+0x38` into `+0x58` | I |
| `0x7001303790` | indexes table by `LD32[+0x60]` and memcpy's entry | I |
| `0x7001303c50` | allocates and fills a buffer from `+0xd00` | I |
| `0x7001303e80` | runs UI lighting-params callback once byte `+0xb0` is set | C |
| `0x700130461c` | builds render batch from `+0xd00`/`+0xd38` with three helpers | I |
| `0x70013047b8` | one-time guarded init of a static, calls `f_70013055d4` | C |
| `0x700130506c` | increments counter at `+0x8` then tail `f_7001305090` | I |
| `0x7001305090` | tears down batch, calls `f_70013033b0`, tail `f_70005c1610` | I |
| `0x70013055d4` | constructs `FluxClassBroker` object and registers it | C |
| `0x7001305660` | destructor freeing `+0x60` list and tree at `+0x78` | I |
| `0x7001305948` | recursively frees a tree node and its two children | I |
| `0x7001305998` | same recursive tree free, freeing payload at `+0x28` | I |
| `0x7001305dac` | recursive tree free calling `f_700000e16c` on `+0x28` | I |
| `0x7001305df4` | recursively frees tree nodes, tail free | I |
| `0x7001305e40` | allocates 8-aligned vector storage, calls `f_70013060a0` | I |
| `0x70013060a0` | allocates 8-aligned storage, calls `f_7001306300` | I |
| `0x7001306300` | rehashes hash map with `__next_prime`, rebuilds buckets | C |
| `0x7001306680` | same rehash, rebuilds through `f_70013060a0` | C |
| `0x7001306a00` | rehashes map using 64-bit hash constants, `f_7001306da0` | I |
| `0x7001306da0` | allocates map bucket array, tail `f_7001307000` | I |
| `0x7001307020` | rehash variant with 64-bit constant, calls `f_70013073c0` | I |
| `0x70013073c0` | allocates bucket array, tail `f_7001307620` | I |
| `0x7001307620` | hash lookup returning 0 when the bucket is empty | I |
| `0x7001307760` | inserts map node: key, value at `+0x18`, flag `+0x10` | I |
| `0x70013078c0` | looks up entry comparing `LD32[+0x20]`, frees on miss | I |
| `0x70013079b0` | hash lookup over bucket table, returns 0 on miss | I |
| `0x7001307af0` | inserts map node with key and value at `+0x18` | I |
| `0x7001307c50` | bucket scan comparing `+0x20` then tail `f_70005c1610` | I |
| `0x7001307fc0` | compares keys at `+0x10` and rebuilds JSON container | I |
| `0x700130843c` | compares two float4 values for equality | I |
| `0x700130860c` | copies `+0x128`..`+0x148` fields and ORs flags at `+0x574` | I |
| `0x7001308718` | copies `+0x508`..`+0x510` fields, ORs flags into `+0x574` | I |
| `0x7001308778` | sets exposure params at `+0x51c`/`+0x518` and flag `+0x574` | I |
| `0x70013088a4` | computes three scaled floats from `+0x130`..`+0x138` | I |
| `0x7001308918` | computes three scaled floats from `+0x110`..`+0x118` | I |
| `0x700130898c` | fills a matrix from `+0x4ec`/`+0x4f0` gated on `+0x51c` | I |
| `0x7001308a5c` | copies fields `+0x230`..`+0x288` into two outputs | I |
| `0x7001308ad0` | per-frame update calling six `f_7001308`* helpers | I |
| `0x7001309508` | advances float state `+0x140`..`+0x148`, sets `+0x140`=1 | I |
| `0x7001309620` | builds transform, sets state 3 at `+0x208` | I |
| `0x70013099a8` | computes view floats and stores `+0x370`=0, `+0x37c`=16 | I |
| `0x7001309bf0` | gated by sign bit of `+0x576`, calls `f_70013ecab8` | I |
| `0x700130a140` | copies struct into `+0x0`/`+0x8` and writes 128-bit blocks | I |
| `0x700130a81c` | computes from `+0x320`..`+0x328` and calls `f_700130a140` | I |
| `0x700130a9e4` | copies transform fields into `+0x4c4`..`+0x4e0` snapshot | I |
| `0x700130aa20` | clamps a value with fmin/fdiv, sets `+0x574` flag | I |
| `0x700130aab4` | toggles bit 0 of `+0x574`, updates `+0x510` | I |
| `0x700130ab30` | sets or clears bit 2 of `+0x574` from argument | I |
| `0x700130abb8` | transforms a 3-float point by `+0x15c`..`+0x17c` | I |
| `0x700130ac7c` | transforms point using `+0x15c`/`+0x16c`/`+0x17c`, subtracts | I |
| `0x700130ad60` | ray or sphere math with sqrtf over `+0x38c` fields | I |
| `0x700130b394` | virtual call through `+0x30` then compares result with 1 | I |
| `0x700130b450` | distance math with sqrtf over `+0x38c` fields | I |
| `0x700130b978` | SIMD vector operations over `+0x0`..`+0x20` blocks | I |
| `0x700130c69c` | clears `+0x4e8` and sets dirty bit `+0x574` | I |
| `0x700130c6b0` | clears `+0x4ec` and sets dirty bit `+0x574` | I |
| `0x700130c6c4` | returns 1 over sqrt, or 0.4 fallback | I |
| `0x700130c710` | divides a float by the 0.16 constant | I |
| `0x700130c728` | builds a quad from two float3 corners, kind 3 | I |
| `0x700130c7ac` | builds a quad with kind 0 from `+0x0` and `+0x14` | I |
| `0x700130c818` | builds a quad with kind 6, doubles a coordinate | I |
| `0x700130c8b0` | builds quad, gated on `x2` >= 1, kind 3 | I |
| `0x700130ca30` | reads 18-bit id at `+0x40` then tail `f_7001308ad0` | I |
| `0x700130cbe0` | forwards `+0x6e0` and `+0x7b8`/`+0x7c0` to handlers | I |
| `0x700130ce64` | destroys two containers at `+0x10`, tail `f_70006104f0` | I |
| `0x700130cec8` | allocates `0x30`-byte node, copies list, tail `f_70000001d0` | I |
| `0x700130d470` | writes interleaved vertex data and a zero byte | I |
| `0x700130d570` | same vertex-buffer conversion loop for `x4` elements | I |
| `0x700130d7bc` | reads pool fields `+0xcd0`/`+0x520` and writes a float | I |
| `0x700130d870` | dispatches material `0x114` or `0x117` to two callees | I |
| `0x700130d948` | same `0x114`/`0x117` material query via `f_70012c4980` | I |
| `0x700130d9f0` | material lookup `0x114`/`0x117` forwarded to `f_70019f03c0` | I |
| `0x700130daa0` | builds material params at `x2` using `GpuState` thread-local | I |
| `0x700130dc94` | rebuilds collision data from `+0xd08` via `f_700130de00` | I |
| `0x700130de00` | clears and frees container at `+0x0`, releasing children | I |
| `0x700130f480` | grows vector of 20-byte records via operator new | I |
| `0x700130f620` | grows 8-byte-element vector, tail `f_700130f74c` | I |
| `0x700130f74c` | zeroes return value then runs a large body | I |
| `0x700130fd60` | indexes table by `x3` and processes the entry | I |
| `0x700131116c` | initialises container `+0x0`..`+0x18` and byte `+0xb8` | I |
| `0x7001311250` | resets container at `+0x0`, calls `f_70016ec620` | I |
| `0x7001311420` | copies collision triangle vector with operator new | I |
| `0x7001311680` | allocates aligned string buffer, memmove, clears `+0x28`/`+0x80` | I |
| `0x70013134e4` | deallocates the resource recorded at `+0xd08` | C |
| `0x7001313660` | case-insensitive collision-shape name compare, frees entry | C |
| `0x7001313738` | builds debug string comparing body ids at `+0xd08` | I |
| `0x70013138b0` | resets vector storage with memset then `f_7001313b20` | I |
| `0x7001313b20` | copies vector from `x1`, allocating via operator new | I |
| `0x7001313c30` | allocates and memcpy's `x3` elements into a vector | I |
| `0x7001313d80` | grows 20-byte-record vector, freeing old storage | I |
| `0x7001313fb0` | allocates `0x10`-byte pair holder base`+0x588` | I |
| `0x7001314004` | converts a string, allocates aligned buffer, `f_7001314260` | I |
| `0x7001314260` | allocates aligned buffer for a vector, `f_70013143f8` | I |
| `0x7001314410` | parses a collision element list via `f_7001314670` | I |
| `0x7001314670` | builds a string with memmove and `f_7000537f88` | I |
| `0x7001314a94` | copies element fields and ORs the `0x800` flag | I |
| `0x7001314c40` | string copy handling short and long layout | I |
| `0x7001314d90` | allocates `0x10`-byte pair holder base`+0x5d0` | I |
| `0x7001314de4` | string conversion routine, tail `f_7001315730` | I |
| `0x7001315520` | case-insensitive string comparison using toupper | C |
| `0x7001315730` | case-insensitive compare of strings at `+0x18` | C |
| `0x7001315930` | case-insensitive compare over `std::string` layout | C |
| `0x7001315cc0` | compares strings with toupper, clears destination | C |
| `0x70013161d0` | case-insensitive compare variant, sets bit 0 of `x11` | C |
| `0x7001316610` | compares string arrays via `f_70013169a0` and `f_7001316bf0` | C |
| `0x70013169a0` | case-insensitive compare helper calling `f_7001315930` | C |
| `0x7001316bf0` | wrapper calling `f_70013169a0` for case-insensitive compare | C |
| `0x7001316f00` | compares strings of length two or more, writes terminator | C |
| `0x70013172b0` | dispatches to compare helpers when length reaches 25 | I |
| `0x7001317430` | compares strings with toupper for length `x2` | C |
| `0x70013175b0` | string compare writing a 16-bit terminator at `x23` | C |
| `0x70013177a0` | compares collision-triangle records in a long loop | I |
| `0x7001318450` | strcasecmp of record names at offset `+0x19` | C |
| `0x70013185a0` | strcasecmp comparing two record names at `+0x19` | C |
| `0x70013186e0` | compares arrays of five names with strcasecmp | C |
| `0x70013188f0` | clears a record then compares names via `f_70013185a0` | C |
| `0x7001318a48` | formats text with vsnprintf, stores length at `+0xc` | C |
| `0x7001318b08` | compares floats at `+0x8`/`+0xc` into a two-entry result | I |
| `0x7001318c04` | clips an interval against bounds, writes to `x1`/`x2` | I |
| `0x7001318cf0` | merges intervals using four `f_7001318`* helpers | I |
| `0x700131937c` | allocates `0x28`-byte interval node when `+0x8` is null | I |
| `0x70013193ec` | normalises interval bounds by magnitude, kind 1 | I |
| `0x7001319434` | checks pointers at `+0x10` and `+0x18` for null | I |
| `0x7001319550` | null-checks fields at `-0x10` and `+0x20` | I |
| `0x7001319670` | qsort then merges the sorted intervals | C |
| `0x7001319e8c` | recursively frees tree nodes at `+0x18` and `+0x20` | I |
| `0x7001319f30` | allocates `x1`-element array with operator new[] and memset | I |
| `0x700131a060` | frees an array when the count at `+0x10` allows | I |
| `0x700131a11c` | recursively frees tree nodes at `+0x18`/`+0x20` then frees | I |
| `0x700131a280` | compares two float4 vectors by size, returns difference | I |
| `0x700131a2cc` | indexes 12-byte records at `+0x30` and returns three floats | I |
| `0x700131a500` | destructor releasing buffers at `+0x98` through `+0x160` | I |
| `0x700131a598` | releases draw resources from `+0xa80` and `+0xc50` | I |
| `0x700131aa04` | allocates `x1` records of `0x34` bytes for stadium data | I |
| `0x700131ab20` | builds geometry using cosf and sinf | C |
| `0x700131b250` | downsamples the marching-cubes volume and submits render state | C |
| `0x700131bf84` | releases the buffer at `+0x10` when the `+0x8` flag is set | I |
| `0x700131c290` | constructs object, allocating `0x38` and `0x1c0` sub-objects | I |
| `0x700131c714` | destructor releasing sub-objects and freeing `+0x9d8` | I |
| `0x700131cac0` | allocates `0x20`-byte wrapper around `+0x228+0x10` | I |
| `0x700131cbf0` | gated on `x2` equal to 6 or 1, virtual call via `+0x58` | I |
| `0x700131cc70` | moves elements in the buffer at `+0x408` with memmove | I |
| `0x700131cd2c` | calls `f_7000d4cd4c` then frees the object | I |
| `0x700131ce20` | wires vtable at `+0x0`, initialises `+0xd0` and `+0x6e0` | I |
| `0x700131ce6c` | clears fields and destroys sub-objects at `+0x6e0` | I |
| `0x700131cebc` | calls `f_700131ce6c` then frees the object | I |
| `0x700131d284` | calls `f_7000d3ffb0` then frees the object | I |
| `0x700131d2a8` | stores pointers base`+0xa90+0x10` and base`+0xa90+0x720` | I |
| `0x700131d2e8` | sets two pointers then tail `f_7000e28e60` | I |
| `0x700131d314` | calls `f_700131d2e8` then frees the object | I |
| `0x700131d338` | adjusts this by -8, calls `f_700131d2e8`, frees | I |
| `0x700131d4b0` | allocates a `0x460`-byte object and constructs it | I |
| `0x700131d4dc` | allocates an 8-byte thunk storing base`+0x540` | I |
| `0x700131d504` | allocates an 8-byte thunk storing base`+0x5e0` | I |
| `0x700131d52c` | allocates an 8-byte thunk storing base`+0x818` | I |
| `0x700131d554` | allocates an 8-byte object and stores vtable`+0x870` at `+0x0` | I |
| `0x700131e05c` | returns 0 (constant, 8-byte body) | I |
| `0x700131e064` | clears `0x258` bytes at `+0x3a8+0x70` and zeroes `+0x2cc` | C |
| `0x700131e094` | zeroes `+0x3a8` struct fields and returns whether `+0x450` equals 5 | I |
| `0x700131e1dc` | vtable slot 9: releases member at `+0xf30` and frees subobjects | I |
| `0x700131e850` | constructs subobject at `+0x320` from base vtable at `+0x6b0` | I |
| `0x700131e904` | constructor: sets vtable pointers at `+0x0`/`+0x320` and calls `f_70018c34b4` | I |
| `0x700131e978` | destructor: calls `f_700131e904` then frees the object | I |
| `0x700131e99c` | adjusted-this destructor (this`-0x320`): calls `f_700131e904` then frees | I |
| `0x700131ea30` | vtable slot 8: rebuilds array at `+0x3a0` sized by `+0x39c` | I |
| `0x700131f348` | sets state `+0x450` to 0 and tail-calls `f_70018c4830`(`0x18ee`) | I |
| `0x700131f358` | sets state `+0x450` to 1 and tail-calls `f_70018c4830`(`0x15ce0`) | I |
| `0x700131f36c` | sets state `+0x450` to 2 and tail-calls `f_70018c4830`(`0x15ce6`) | I |
| `0x700131f380` | sets state `+0x450` to 3 and tail-calls `f_70018c4830`(`0x17f14`) | I |
| `0x700131f394` | sets state `+0x450` to 4 and tail-calls `f_70018c4830`(`0x17f15`) | I |
| `0x700131f3a8` | sets state `+0x450` to 5 and tail-calls `f_70018c4830`(`0x199d0`) | I |
| `0x700131f3bc` | resets or increments counter `+0x454` for ids `0x242` and `0x11c` | I |
| `0x700131f3e4` | constructor linking two nodes back via `+0x78` and clearing `+0x34` | I |
| `0x700131f41c` | fills a node record (`+0x16`/`+0x36`/`+0x38`) then tail-calls `f_7000df0950` | I |
| `0x700131f530` | guards count >= 1 and forwards the stack argument to `f_700131f7dc` | I |
| `0x700131f7dc` | vtable slot 6: switches on id`-0x17` and calls `f_7001323654` | I |
| `0x700131faf8` | vtable slot 2: allocates 8-byte facade bound to vtable`+0x440` | I |
| `0x700131fdac` | destructor: calls `f_7000d3209c` then frees the object | I |
| `0x7001320340` | vtable slot 3: allocates `0xaa0` bytes then calls two initialisers | I |
| `0x70013204d4` | destructor: calls `f_7000d71aa0` then frees the object | I |
| `0x7001320500` | adjusted-this destructor (this`-0x10`): calls `f_7000d71aa0` then frees | I |
| `0x7001320530` | adjusted-this destructor (this`-0x18`): calls `f_7000d71aa0` then frees | I |
| `0x7001320560` | adjusted-this destructor (this`-0x20`): calls `f_7000d71aa0` then frees | I |
| `0x7001320588` | destructor: calls `f_7000d6b658` then frees the object | I |
| `0x70013205c0` | lazily creates the object at `+0xba8` when null via operator new | I |
| `0x7001320698` | releases object at `+0xba8` and cancels its handles via `f_70005e69d0` | I |
| `0x7001320750` | dispatches on ids `0x47`/`0x6e`/`0x12b` and sets flag `+0x21` | I |
| `0x70013208e8` | concatenates the name at `+0x568` into a path buffer | C |
| `0x70013209b0` | refreshes the HUD: calls `f_700132418c` and `f_7001324890` then `f_70018450e8` | I |
| `0x7001320a84` | resets the `0x20`-byte list header at `+0x258` | I |
| `0x7001320ab0` | adds a unique value to the `+0xba8` list then rebuilds it | I |
| `0x7001320b30` | writes the `+0xbb0` pointer through an optional out-param | I |
| `0x7001320b60` | initialises manager fields `+0x238`..`+0x270` and a large trailing block | I |
| `0x7001322020` | releases three resource ids `0x3f`, `0x47`, `0x1ab` via `f_70005e69d0` | I |
| `0x7001322100` | batter entry update switching on `+0x574` and calling `f_700149c950` | I |
| `0x70013223c0` | stores owner at `+0x568` then refreshes entries via `f_700066c9d0` | I |
| `0x700132296c` | queries the manager at `+0x270` then calls `f_70014ba878`(7) | I |
| `0x7001322ab4` | tests flag `+0x5c0` and forwards to `f_70008f2200` | I |
| `0x7001322ad8` | resolves the transform object at `+0x128` and updates it via `f_70018450e8` | I |
| `0x7001322be0` | pitch handler: compares mode `+0x5c8` and counters `+0x590`/`+0x580` | I |
| `0x7001322dc0` | allocates a `0x200`-byte block via `f_70005e8834` then calls `f_70005e6b40` | I |
| `0x7001322e40` | refreshes via `f_7001328ee4` and returns 0 | I |
| `0x7001322e58` | slices entry at `+0x568` by index `+0x578` and calls `f_70014bac20` | I |
| `0x7001322ed0` | posts the round result using count `+0x5a4` and `f_7001824e94` | I |
| `0x7001322fb0` | tests the sub-object at `+0x728` and two float conditions | I |
| `0x7001323058` | clamps index against `+0x5a4` and returns `LD16[entry+0x130]` | I |
| `0x700132307c` | clamps index against `+0x5a4` and returns this+index*`0x80` | I |
| `0x70013230a0` | validates `+0x5a4` >= 1 then scans the list at `+0xa8` | I |
| `0x70013230f4` | returns false only when float `+0x588` <= 0 and `+0x580` is non-zero | I |
| `0x700132310c` | returns (`+0x574` > 0) AND `f_7001328ee4`() | I |
| `0x7001323140` | computes round status from `+0x574` and builds the status text | I |
| `0x70013233a8` | handles modes 4..6 and rebuilds the HUD from entry `+0x568` | I |
| `0x7001323614` | tests whether `+0x574` equals `+0x5a0`-1 with the manager live | I |
| `0x7001323654` | returns the `+0x400` array element for `x1` clamped by `+0x5a0` | I |
| `0x7001323680` | returns `+0x4d8` + `0x30`*(`x1`, or `+0x578` when `x1`<3) | I |
| `0x70013236a0` | steps the round: increments `+0x570` and calls three updaters | I |
| `0x7001323730` | per-round update gated on `+0x5be`, drives manager `f_70008f20f4` | I |
| `0x7001323a9c` | round update: loads `+0x574`/`+0x578` and calls `f_7001322100`/`f_70013223c0` | I |
| `0x7001323ce0` | clears entry `+0x10` then calls `f_7001322100` and `f_7001325620` | I |
| `0x7001323f70` | starts a round: sets `+0x5bf` and `+0x570` to 1 and zeroes `+0x580` | I |
| `0x7001324128` | appends a `0x7e` entry at index `+0x574` while below `+0x5a0` | I |
| `0x700132418c` | returns `LD64[+0x400 + 0x48*+0x574]` when the manager is live | I |
| `0x70013241f0` | adds an entry with three pointers through `f_7001325620` | I |
| `0x70013244e8` | builds the pitch record then tail-calls `f_7001322be0` | I |
| `0x70013247f0` | clears array entries while `+0x574` < `+0x5a0` and `+0x5a4` >= 1 | I |
| `0x7001324890` | resolves an index via `f_7001328f00` and compares `+0x5a0`/`+0x574` | I |
| `0x7001324938` | returns the pointer field of element `0x48`*idx+`x1`*8 at `+0x400` | I |
| `0x7001324984` | tests `+0x580`==1, byte `+0x59c` and `+0x590` against `+0x5ac`-1 | I |
| `0x70013249b8` | returns false only when `+0x594` and `+0x595` are both non-zero | I |
| `0x70013249d0` | checks flags `+0x594`/`+0x595`/`+0x59c` then compares two 64-bit values | I |
| `0x7001324a58` | returns whether `+0x574` equals `+0x57c` when the manager is live | I |
| `0x7001324a90` | returns whether `+0x574` equals 1 or `+0x5a0`-2 | I |
| `0x7001324ad0` | reads entry field `+0x2c` and calls `f_70013271e0` for the round | I |
| `0x7001324c10` | per-frame update gated on `+0x5b8`/`+0x5bf`, calls `f_7001323730` | I |
| `0x7001325264` | large dispatcher building UI batches via `f_7001329b78` and `f_700131f530` | I |
| `0x70013267b0` | merges entry lists through `f_7001327000` and compares values | I |
| `0x7001326a20` | compares two objects' `+0x30` fields after `f_7001328ee4` | I |
| `0x7001326ce0` | computes element count (`x1`-`x0`)/8 then merges via `f_70013267b0` | I |
| `0x7001327000` | merges one entry using `f_7001326a20` on the two pointer fields | I |
| `0x7001328370` | merges entry lists through `f_7001328bc0` and compares values | I |
| `0x70013285e0` | compares two objects' `+0x30` fields after `f_7001328ee4` | I |
| `0x70013288a0` | computes element count (`x1`-`x0`)/8 then merges via `f_7001328370` | I |
| `0x7001328bc0` | merges one entry using `f_70013285e0` on the two pointer fields | I |
| `0x7001328d94` | links the object into globals at `+0xf20` and `+0x1e40` | I |
| `0x7001328dbc` | allocates three UI elements `0x122`, `0x13e` and `0x12c` | I |
| `0x7001328e1c` | releases UI elements `0x122`, `0x13e` and `0x12c` | I |
| `0x7001328e6c` | checks the manager plus two subsystem predicates | I |
| `0x7001328ee4` | returns whether the global manager `f_70008e41d0`() is non-null | I |
| `0x7001328f00` | returns manager field `+0x694` or 0 | I |
| `0x7001328f20` | forwards `x1` to `f_70008f22b8`, returns 0xa when absent | I |
| `0x7001328f5c` | calls the manager method `f_70008f20e0` when the manager exists | I |
| `0x7001328f80` | reads count `+0x574` and updates via `f_70008f21dc`/`f_70008f21ec` | I |
| `0x7001329130` | runs the `+0x230` sequence via `f_700166180c`/`f_70016617c0`/`f_7001657330` | I |
| `0x70013292d0` | releases the object at `+0x408` and clears the manager flag | I |
| `0x7001329310` | walks 16-byte records at `+0x38` indexed by `+0x57c` and emits via `f_7000df0950` | I |
| `0x7001329b78` | submits a geometry batch through `f_7000df0e34` after `f_7000df0aa0` | I |
| `0x7001329d34` | clears pointers at `+0x238` and `+0x478` | I |
| `0x7001329d50` | calls `f_70004b8f34` on the object at `+0x2a0` when present | I |
| `0x700132a3a0` | vtable slot 2: emits colour-marked text and UI geometry | C |
| `0x700132ac98` | destructor: calls `f_700048a4fc` then frees the object | I |
| `0x700132add0` | pushes value 2 onto the stack whose top is `+0x1c` | I |
| `0x700132adf4` | pushes value 0 at the `+0x1c` stack index and returns 0 | I |
| `0x700132ae10` | round handler gated on object `+0x8`, builds HUD via `f_7001323140` | I |
| `0x700132b044` | event handler using sub-object `+0x8`, calls `f_700132e250` | I |
| `0x700132b16c` | event handler reading manager `+0xbb0` and entry `+0x18` | I |
| `0x700132b800` | destructor: calls `f_7000dc8610` then frees the object | I |
| `0x700132b864` | constructor: sets vtable from `+0xb38` and registers itself at `+0x898` | I |
| `0x700132b8a0` | constructor: sets vtable, clears `+0x250` pointer, tail `f_7000db7174` | I |
| `0x700132b8c0` | destructor: calls `f_700132b8a0` then frees the object | I |
| `0x700132baf0` | vtable slot 11: zeroes this`+0x8`..`+0x48` and allocates `0x740` bytes | I |
| `0x700132c83c` | builds the `CROSS`\Movies\`%s`.%s path from a name | C |
| `0x700132c93c` | checks a handle via `f_700088e520` then two follow-up helpers | I |
| `0x700132cadc` | updates flag `+0x24` and notifies `f_7000899ae4`/`f_700089c720` | I |
| `0x700132cb8c` | destructor: calls `f_7000dc8610` then frees the object | I |
| `0x700132cbd0` | adjusted-this destructor (this-8): calls `f_7000dc8610` then frees | I |
| `0x700132cc50` | constructor: sets vtable, clears `+0xb4`, registers itself in a global | I |
| `0x700132cc90` | constructor: sets vtable, clears `+0x248` pointer, tail `f_7000db7268` | I |
| `0x700132ccb0` | destructor: calls `f_700132cc90` then frees the object | I |
| `0x700132ccd4` | vtable slot 2: resets `+0x98`..`+0xb0` and allocates via operator new | I |
| `0x700132d270` | reads the `+0x94` pair and dispatches `f_700132daa8`/`f_700132de64` | I |
| `0x700132d538` | derby update using the entry at `+0x568` and several jobs | I |
| `0x700132d978` | stores the `+0x98` id, plays its sound via `f_7000d931e0`, refreshes | I |
| `0x700132d9c8` | restores the pending id from `+0x9c` to `+0x98` and plays it | I |
| `0x700132da88` | clears the `+0x34`..`+0x43` flag block and writes byte at this+`x1+0x34` | I |
| `0x700132e250` | large derby record builder using manager `+0xbb0` and `f_700132418c` | I |
| `0x700132fa00` | sorts entries with qsort after fetching them via `f_7001324938` | C |
| `0x700132fd64` | forwards the sub-object at `+0x8` with length `0xff` to `f_700089dba8` | I |
| `0x700132fd70` | forwards the sub-object at `+0x8` to `f_700089d900` | I |
| `0x700132fd78` | comparator: compares `+0x30` then floats at `+0x70` of two objects | I |
| `0x7001330350` | matches an id against `+0x8a8+0x11c` then tail-calls `f_7000df0dd4` | I |
| `0x7001330390` | destructor: calls `f_7000dc8610` then frees the object | I |
| `0x7001330400` | destructor: calls `f_7000dc8610` then frees the object | I |
| `0x7001330530` | starts the sub-object at `+0x8` when flag `+0x10` is 0 | I |
| `0x70013307b8` | destructor: calls `f_7000dc8610` then frees the object | I |
| `0x7001330edc` | calls `f_700132e250` for the `+0x248` object then checks `+0x595` | I |
| `0x7001331004` | returns the XOR of `f_7001328ee4` with two predicate calls | I |
| `0x700133103c` | reads manager `+0xbb0` and calls `f_700132310c` then `f_7001323680` | I |
| `0x7001331094` | reads `+0x124` of the object at `+0x728` and combines with `f_7001322fb0` | I |
| `0x700133119c` | maps the `+0x598` dword to 0, 1 or 2 | I |
| `0x70013311c0` | returns the AND of `f_7001322fb0` and the `+0x728` test | I |
| `0x7001331208` | forwards the manager at `+0xbb0` to `f_70013249d0` | I |
| `0x700133122c` | forwards the manager at `+0xbb0` to `f_70013249b8` | I |
| `0x7001331250` | forwards the manager at `+0xbb0` to `f_700132310c` | I |
| `0x7001331288` | returns 0 when `+0x580`-1 is below 2, else 1 | I |
| `0x70013312bc` | returns 0 (constant, 8-byte body) | I |
| `0x70013312c4` | calls `f_70013314e8` then returns 0 | I |
| `0x7001331710` | starts the `+0x8` sub-object when `+0x20` is 0, emits via `f_7000df0f50` | I |
| `0x70013320d8` | destructor: calls `f_7000dc8610` then frees the object | I |
| `0x700133213c` | vtable slot 2: resets `+0x3c` and allocates state via operator new | I |
| `0x70013327d4` | clears byte `+0x2a2` and calls `f_700133fcc0`(0,`0xff`,1) | I |
| `0x7001332834` | starts the 1ST `ROUND` label when flag `+0x30` is 0 | C |
| `0x7001332e84` | starts the sub-object when `+0x34` is 0 and sets it to 1 | I |
| `0x7001332f24` | when `+0x34` equals 2 calls `f_70008a18ac` on `+0x10` | I |
| `0x7001332fac` | starts the sub-object at `+0x18` when flag `+0x38` is 0 | I |
| `0x7001333078` | when `+0x18` is set and `+0x38` equals 2 calls `f_70008a18ac` | I |
| `0x7001333588` | UI builder resetting `+0x410`/`+0x19` and emitting via `f_7000df0e34` | I |
| `0x7001333d50` | destructor: calls `f_7000dc8610` then frees the object | I |
| `0x7001334160` | returns whether the dword at global`+0xe00` equals 3 | I |
| `0x7001334178` | parses an int with atoi and loads the `CROSS`\Movies path | C |
| `0x7001334244` | checks a handle, then calls `f_70008936a0` and `f_7000892620` | I |
| `0x7001334374` | returns 0 (constant, 8-byte body) | I |
| `0x700133437c` | returns 0 (constant, 8-byte body) | I |
| `0x7001334384` | starts the sub-object at `+0x44` with command 3 | I |
| `0x7001334438` | destructor: calls `f_7000dc8610` then frees the object | I |
| `0x700133447c` | adjusted-this destructor (this-8): calls `f_7000dc8610` then frees | I |
| `0x7001334608` | activates the `+0x8` sub-object and refreshes via `f_700132e250` | I |
| `0x70013349b4` | destructor: calls `f_7000dc8610` then frees the object | I |
| `0x7001334a30` | constructor: sets vtable from base `+0x228` | I |
| `0x7001334a60` | constructor: installs vtable then calls four member initialisers | I |
| `0x7001334de0` | vtable slot 9: copies entries with memcpy and calls two helpers | C |
| `0x70013350f8` | vtable slot 7: copies strings and buffers with strcpy/memcpy/memset | C |
| `0x7001335264` | constructor of the `+0x4620` sub-object, zeroes `+0x4628` | I |
| `0x70013352f8` | constructor: sets vtable, initialises `+0x40f0` and sets `+0x4638`=2 | I |
| `0x70013358f8` | sets byte `+0x69` to 1 and state `+0x4638` to 4 | I |
| `0x7001335910` | update at `+0x4634`: calls `f_7000dcfcd4` and a vtable`+0x30` method | I |
| `0x7001335adc` | reads opcode `x1` and drives `f_7000dcfcd4` plus five helpers | I |

</details>

---

_Generated by `tools/map_functions_doc.py` from `work/map/index/` (and `work/map/saves/schema.json` for Save schema). `tools/map_roles.py` and `tools/save_schema.py` build that input from the game's code and saves. The pages are rebuilt on every run, so edit the tools, not the output._
