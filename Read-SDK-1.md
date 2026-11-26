`_Generated` by `tools/map_functions_doc.py` from `work/map/index/` (and `work/map/saves/schema.json` for Save schema). `tools/map_roles.py` and `tools/save_schema.py` build that input from the game's code and saves. The pages are rebuilt on every run, so edit the tools, not the output._

`_Tags`: C string, symbol or import; I inferred via shape of code or call graph; H inferred via neighbours._

Region SDK, part 1 of 2: 3,500 functions read from their own code (2,115 confirmed by a string or a named callee, 1,385 inferred from the operations, 0 guesses). The roles are unverified; the audit is on [Read roles](Read-roles).

Rows are in address order, folded in 256 KB bands. The columns are the address, the role in plain words, and the tag that records what the reader relied on.

<details>
<summary><code>0x7004c00000</code> – <code>0x7004c3ffff</code> · 719 functions</summary>

| Address | Role | Tag |
|---|---|---|
| `0x7004c00000` | unreachable trap stub: all 20 generated lines are `rt_udf` sites (trap=16), no reachable operation | I |
| `0x7004c00040` | exception landing pad: calls `__cxa_begin_catch`, then `std::terminate`, then tail-calls `f_7004c00050` | C |
| `0x7004c00050` | throws `std::bad_array_new_length:` allocates 8 bytes, constructs it, then `__cxa_throw` | C |
| `0x7004c00090` | throws `std::bad_cast:` allocates 8 bytes, runs bad_cast's constructor, then `__cxa_throw` | C |
| `0x7004c000d0` | throws an unnamed exception type: allocates 8 bytes, stores vtable+`0x10` and calls `__cxa_throw` | C |
| `0x7004c00110` | throws a `std::__1::ios_base` exception: allocates `0x20` bytes, fills it from iostream_category, thr... | C |
| `0x7004c00180` | throws `std::__1::future_error` carrying the status code from `x0`, built from future_category | C |
| `0x7004c001e0` | allocates `0x10` bytes, throws it through `f_7004c00320` (a `std::logic_error`), then tail-calls f_7004... | I |
| `0x7004c00230` | allocates `0x10` bytes and throws it through `f_7004c00350` (`std::logic_error`), then tail-calls f_700... | I |
| `0x7004c00280` | allocates `0x10` bytes and throws it through `f_7004c00380` (`std::logic_error`); tail-calls `f_7004c002d0` | I |
| `0x7004c002d0` | allocates `0x10` bytes and throws it through `f_7004c003b0` (a `std::runtime_error`); tail-calls f_7004... | I |
| `0x7004c00320` | runs `std::logic_error`'s constructor and installs the vtable from [`x8`+`0x868`]+`0x10` into [`x19`] | C |
| `0x7004c00350` | runs `std::logic_error`'s constructor and installs the vtable from [`x8`+`0x870`]+`0x10` into [`x19`] | C |
| `0x7004c00380` | runs `std::logic_error`'s constructor and installs the vtable from [`x8`+`0x878`]+`0x10` into [`x19`] | C |
| `0x7004c003b0` | runs `std::runtime_error`'s constructor and installs the vtable from [`x8`+`0x880`]+`0x10` into [`x19`] | C |
| `0x7004c003e0` | throws through `f_7004c00230` after adding `0x486` to the message pointer, the `"basic_string"` literal | C |
| `0x7004c00400` | `_init`: runs `__nnmusl_init_dso` and `nn::ro::ProtectRelro` once, guarded by `LD32[x19+0x8]` | C |
| `0x7004c00560` | `_fini`: passes `x0`+`0x2b8` to `f_7004c00650` to run the module's destructor list | C |
| `0x7004c005c0` | reserves a 24-byte slot: divides the span at `x9` by 24, stores `x0`,`x1`,`x2` into it and returns 0 | I |
| `0x7004c00640` | tail-forwards to `__nnDetailNintendoSdkRuntimeObjectFile`, the SDK runtime object-file hook | C |
| `0x7004c00650` | destructor runner called by `_fini`: loops the range at [x+`0x988`]..[x+`0x990`] making one indirect ca... | I |
| `0x7004c00710` | nndetailRoGetRoDataStart: returns `x0 + 0xf00`, the module's .rodata start | C |
| `0x7004c00720` | nndetailRoGetRoDataEnd: returns `x0 + 0x538`, the module's .rodata end | C |
| `0x7004c00730` | `nn::crypto::DecryptAes128Cbc:` CBC AES-128 decrypt built from `nn::crypto::detail` calls, memcpy and... | C |
| `0x7004c00890` | `nn::crypto::EncryptAes128Cbc:` the encrypt twin, same frame with the direction argument `x3` = 0x1 | C |
| `0x7004c009f0` | `nn::crypto::DecryptAes128Ccm:` sets up a `0x190`-byte frame, feeds the MAC via CbcMacImpl::Update an... | C |
| `0x7004c00bc4` | shared CCM helper: zeroes the context, sets [`x0`+`0x30`] and mode 0x6, then runs CbcMacImpl::Update | I |
| `0x7004c00e30` | increments a big-endian byte counter at `x0`+0x8..`0x17` with carry propagation across the bytes | I |
| `0x7004c00f30` | tail-calls the AES detail helper with `x2` = `0x10` and `x4` = `0x10`, i.e. one 16-byte block | C |
| `0x7004c00f50` | AES-128 CTR block step: skips when the counter offset at +`0x28` is 0, else processes `0x10` - offset... | C |
| `0x7004c0112c` | CCM tag step: compares [`x0`+`0x38`] with 3 and memcpy's the `0x10`-byte tag from `x19`+`0x78` | I |
| `0x7004c01290` | `nn::crypto::EncryptAes128Ccm:` the encrypt twin of the CCM path, same six callees and `0x190`-byte f... | C |
| `0x7004c01470` | `nn::crypto::DecryptAes128Ctr:` AES-128 CTR decrypt over a `0x100`-byte frame with `x3` = 0x1 | C |
| `0x7004c01580` | `nn::crypto::DecryptAes128CtrPartial:` CTR decrypt that also receives the partial-block argument [x... | C |
| `0x7004c01680` | shared 128-bit CTR partial helper: stores `x1` at [`x0`], sets [`x0`+`0x30`] = 1, memcpy's and bumps the... | I |
| `0x7004c01810` | `nn::crypto::EncryptAes128Ctr:` AES-128 CTR encrypt, same `0x100`-byte frame and detail calls as the... | C |
| `0x7004c01920` | `nn::crypto::EncryptAes128CtrPartial:` takes the partial-block argument [`x29`+`0x60`] and calls f_7004... | C |
| `0x7004c01a20` | `nn::crypto::DecryptAes192Ctr:` zeroes `0x108` bytes at `x28`+`0xd0` and runs the three 192-bit detail he... | C |
| `0x7004c01b00` | `nn::crypto::DecryptAes192CtrPartial:` 192-bit CTR decrypt plus the partial-block argument [`x29`+`0x60`] | C |
| `0x7004c01be0` | 192-bit CTR block step: guard on the counter offset at +`0x28`, `x8` = `0x10` - offset, then `f_7004c01dc0` | C |
| `0x7004c01dc0` | streams `x3` bytes through the 192-bit CTR keystream helper `f_7004c01f34` in loop L_7004c01df0 | I |
| `0x7004c01f34` | increments the big-endian counter at `x0`+0x8..`0x17` with carry; the 192-bit twin of `f_7004c00e30` | I |
| `0x7004c02034` | shared 192-bit CTR partial helper: stores `x1` at [`x0`], sets [`x0`+`0x30`] = 1, memcpy's and bumps the... | I |
| `0x7004c021c0` | `nn::crypto::EncryptAes192Ctr:` zeroes `0x108` bytes at `x28`+`0xd0`, then the encrypt-side 192-bit CTR d... | C |
| `0x7004c022a0` | `nn::crypto::EncryptAes192CtrPartial:` the encrypt twin of the 192-bit partial path, calling f_7004... | C |
| `0x7004c02380` | `nn::crypto::DecryptAes256Ctr:` zeroes `0x128` bytes at `x28`+`0xf0` and runs the 256-bit detail helpers | C |
| `0x7004c02460` | `nn::crypto::DecryptAes256CtrPartial:` 256-bit CTR decrypt plus the partial-block argument [`x29`+`0x60`] | C |
| `0x7004c02540` | 256-bit CTR block step: guard on the counter offset at +`0x28`, `x8` = `0x10` - offset, then `f_7004c02720` | C |
| `0x7004c02720` | streams `x3` bytes through the 256-bit CTR keystream helper `f_7004c02894` in loop L_7004c02750 | I |
| `0x7004c02894` | increments the big-endian counter at `x0`+0x8..`0x17` with carry; used by the 256-bit CTR and GCM paths | I |
| `0x7004c02994` | shared 256-bit CTR partial helper: stores `x1` at [`x0`], sets [`x0`+`0x30`] = 1, memcpy's and bumps the... | I |
| `0x7004c02b20` | `nn::crypto::EncryptAes256Ctr:` zeroes `0x128` bytes at `x28`+`0xf0`, then the 256-bit CTR detail calls | C |
| `0x7004c02c00` | `nn::crypto::EncryptAes256CtrPartial:` the encrypt twin of the 256-bit partial path, calling f_7004... | C |
| `0x7004c02ce0` | export thunk: tail-jumps to `nn::crypto::EncryptAes128Ctr` | C |
| `0x7004c02cf0` | export thunk: tail-jumps to `nn::crypto::DecryptAes128Ctr` | C |
| `0x7004c02d00` | export thunk: tail-jumps to `nn::crypto::EncryptAes192Ctr` | C |
| `0x7004c02d10` | export thunk: tail-jumps to `nn::crypto::DecryptAes192Ctr` | C |
| `0x7004c02d20` | export thunk: tail-jumps to `nn::crypto::EncryptAes256Ctr` | C |
| `0x7004c02d30` | export thunk: tail-jumps to `nn::crypto::DecryptAes256Ctr` | C |
| `0x7004c02d40` | stack-argument thunk: re-copies the incoming stack word at [`sp`] and tail-jumps to nncryptoEncrypt... | C |
| `0x7004c02d50` | stack-argument thunk for the decrypt-side 128-bit partial call: copies [`sp`] and tail-jumps to nnc... | C |
| `0x7004c02d60` | stack-argument thunk for the 192-bit encrypt partial call: copies [`sp`] and tail-jumps to nncrypto... | C |
| `0x7004c02d70` | stack-argument thunk for the 192-bit decrypt partial call: copies [`sp`] and tail-jumps to nncrypto... | C |
| `0x7004c02d80` | stack-argument thunk for the 256-bit encrypt partial call: copies [`sp`] and tail-jumps to nncrypto... | C |
| `0x7004c02d90` | stack-argument thunk for the 256-bit decrypt partial call: copies [`sp`] and tail-jumps to nncrypto... | C |
| `0x7004c02da0` | stack-argument thunk: reshuffles the four incoming stack words and tail-jumps to the AES-128 GCM... | C |
| `0x7004c02dc0` | AES-128 GCM encrypt core reached from the nncryptoEncryptAes128Gcm thunk: memsets the context, th... | I |
| `0x7004c02f40` | stack-argument thunk: reshuffles the stack words and tail-jumps to the AES-128 GCM decrypt core f... | C |
| `0x7004c02f60` | AES-128 GCM decrypt core: same six callees as the encrypt core, with `x2`/`x3` saved at [`sp`+`0x20`] | I |
| `0x7004c030d0` | stack-argument thunk: reshuffles the stack words and tail-jumps to the AES-256 GCM encrypt core f... | C |
| `0x7004c030f0` | AES-256 GCM encrypt core reached from the nncryptoEncryptAes256Gcm thunk, finishing through f_700... | I |
| `0x7004c03270` | stack-argument thunk: reshuffles the stack words and tail-jumps to the AES-256 GCM decrypt core f... | C |
| `0x7004c03290` | AES-256 GCM decrypt core: the decrypt twin of `f_7004c030f0`, ending in `f_7004c03fd8` | I |
| `0x7004c03400` | nncryptoAes128CtrEncryptorInitialize: links the state at `x21`, key setup by detail plus memcpy, fl... | C |
| `0x7004c03460` | nncryptoAes128CtrEncryptorSwitchMessage: memcpy's the new message block to `x0`+`0xb8` and clears [`x1`... | C |
| `0x7004c03490` | AES-128 CTR encryptor block step: advances `x0` to the state at +`0xb0` and tail-calls `nn::crypto::de`... | C |
| `0x7004c034a0` | nncryptoAes128CtrDecryptorInitialize: the decrypt twin of the encryptor init, same +`0xb0`/+`0xb8`/+0... | C |
| `0x7004c03500` | nncryptoAes128CtrDecryptorSwitchMessage: memcpy's the message block to `x0`+`0xb8` and clears [`x19`+`0xd8`] | C |
| `0x7004c03530` | AES-128 CTR decryptor block step: `x0` advanced to the state at +`0xb0`, then the `nn::crypto::detail`... | C |
| `0x7004c03540` | nncryptoAes192CtrEncryptorInitialize: links the state at `x21`, detail key setup, flag [`x21`+`0x100`] = 1 | C |
| `0x7004c035a0` | nncryptoAes192CtrEncryptorSwitchMessage: memcpy's the block to `x0`+`0xd8` and clears [`x19`+`0xf8`] | C |
| `0x7004c035d0` | AES-192 CTR encryptor block step: `x0` advanced to the state at +`0xd0`, then `nn::crypto::detail` by t... | C |
| `0x7004c035e0` | nncryptoAes192CtrDecryptorInitialize: the decrypt twin of the 192-bit encryptor init, +`0xd0`/+`0xd8`... | C |
| `0x7004c03640` | nncryptoAes192CtrDecryptorSwitchMessage: memcpy's the block to `x0`+`0xd8` and clears [`x19`+`0xf8`] | C |
| `0x7004c03670` | AES-192 CTR decryptor block step: advances `x0` to the state at +`0xd0` and tail-calls `nn::crypto::de`... | C |
| `0x7004c03680` | nncryptoAes256CtrEncryptorInitialize: links the state at `x21`, 256-bit detail key setup, flag [`x21`... | C |
| `0x7004c036e0` | nncryptoAes256CtrEncryptorSwitchMessage: memcpy's the block to `x0`+`0xf8` and clears [`x19`+`0x118`] | C |
| `0x7004c03710` | AES-256 CTR encryptor block step: `x0` advanced to the state at +`0xf0`, then the `nn::crypto::detail`... | C |
| `0x7004c03720` | nncryptoAes256CtrDecryptorInitialize: the decrypt twin of the 256-bit encryptor init, +`0xf0`/+`0xf8`... | C |
| `0x7004c03780` | nncryptoAes256CtrDecryptorSwitchMessage: memcpy's the block to `x0`+`0xf8` and clears [`x19`+`0x118`] | C |
| `0x7004c037b0` | AES-256 CTR decryptor block step: advances `x0` to the state at +`0xf0` and tail-calls `nn::crypto::de`... | C |
| `0x7004c037c0` | nncryptoAes128GcmEncryptorInitialize: key setup via detail, links the state at `x21`+`0xc0` and tails... | C |
| `0x7004c03860` | nncryptoAes128GcmEncryptorReset: advances `x0` to the GCM state at +`0xb0` and tail-calls `f_7004c03d84` | C |
| `0x7004c03870` | AES-128 GCM encryptor absorb step: `x0` advanced to the hash state at +`0xc8`, then `nn::crypto::detail` | C |
| `0x7004c03880` | nncryptoAes128GcmEncryptorUpdate: when [`x0`+`0x240`] == 2 it runs the encrypt-side update over the s... | C |
| `0x7004c03920` | nncryptoAes128GcmEncryptorGetMac: advances `x0` to the state at +`0xb0` and tail-calls the tag routin... | C |
| `0x7004c03930` | nncryptoAes128GcmDecryptorInitialize: decrypt-side twin of the AES-128 GCM encryptor init, ending... | C |
| `0x7004c039d0` | nncryptoAes128GcmDecryptorReset: advances `x0` to the state at +`0xb0` and tail-calls `f_7004c03d84` | C |
| `0x7004c039e0` | AES-128 GCM decryptor absorb step: `x0` advanced to the hash state at +`0xc8`, then `nn::crypto::detail` | C |
| `0x7004c039f0` | nncryptoAes128GcmDecryptorUpdate: on [`x0`+`0x240`] == 2 it updates the state at `x23`+`0xc8` and tails i... | C |
| `0x7004c03a80` | nncryptoAes128GcmDecryptorGetMac: advances `x0` to the state at +`0xb0` and tail-calls `f_7004c03e50` | C |
| `0x7004c03a90` | nncryptoAes256GcmEncryptorInitialize: 256-bit key setup via detail, links the state at `x21`+`0x118`,... | C |
| `0x7004c03b30` | nncryptoAes256GcmEncryptorReset: advances `x0` to the state at +`0xf0` and tail-calls `f_7004c03fd8` | C |
| `0x7004c03b40` | AES-256 GCM encryptor absorb step: `x0` advanced to the hash state at +`0x108`, then `nn::crypto::detail` | C |
| `0x7004c03b50` | nncryptoAes256GcmEncryptorUpdate: when [`x0`+`0x280`] == 2 it runs the update over the state at `x21`+0... | C |
| `0x7004c03bf0` | nncryptoAes256GcmEncryptorGetMac: advances `x0` to the state at +`0xf0` and tail-calls the tag routin... | C |
| `0x7004c03c00` | nncryptoAes256GcmDecryptorInitialize: decrypt-side twin of the AES-256 GCM encryptor init, ending... | C |
| `0x7004c03ca0` | nncryptoAes256GcmDecryptorReset: advances `x0` to the state at +`0xf0` and tail-calls `f_7004c03fd8` | C |
| `0x7004c03cb0` | AES-256 GCM decryptor absorb step: `x0` advanced to the hash state at +`0x108`, then `nn::crypto::detail` | C |
| `0x7004c03cc0` | nncryptoAes256GcmDecryptorUpdate: on [`x0`+`0x280`] == 2 it updates the state at `x23`+`0x108` and tails... | C |
| `0x7004c03d50` | nncryptoAes256GcmDecryptorGetMac: advances `x0` to the state at +`0xf0` and tail-calls `f_7004c040a4` | C |
| `0x7004c03d60` | nncryptoHmacSha1GeneratorInitialize: tail-calls the HMAC-SHA1 context init `f_7004c0422c` | C |
| `0x7004c03d70` | HMAC-SHA1 generator block step: tail-calls `nn::crypto::detail` with the arguments untouched | C |
| `0x7004c03d80` | nncryptoHmacSha1GeneratorGetMac: tail-calls the HMAC-SHA1 final routine `f_7004c0435c` | C |
| `0x7004c03d84` | 128-bit GCM reset core: compares `x22` with 0xc, zeroes the state at `x19` and stores the mode at [`x1`... | I |
| `0x7004c03e50` | 128-bit GCM tag routine: switches on the mode at [`x0`+`0x190`] (4, then 2) and finishes the tag via... | I |
| `0x7004c03fd8` | 256-bit GCM reset core, twin of `f_7004c03d84`: sets the mode at [`x19`+`0x190`] and calls `f_7004c02894` | I |
| `0x7004c040a4` | 256-bit GCM tag routine, twin of `f_7004c03e50`: mode switch on [`x0`+`0x190`] then the detail tag calls | I |
| `0x7004c0422c` | HMAC-SHA1 context init: rejects a key over `0x40` bytes, zeroes the state words and stores the flag... | I |
| `0x7004c0435c` | HMAC-SHA1 final: when [`x0`+`0xc4`] == 1 it produces the `0x14`-byte digest at `x20 + 0xb0` | I |
| `0x7004c044a0` | forwards to `nn::crypto::detail` (`f_700522f650`) with the arguments untouched | C |
| `0x7004c044a4` | `nn::crypto::EccKey:` clears the 2-byte field at +`0x60` | C |
| `0x7004c044ac` | `nn::crypto::EccKey:` when the flag byte at +`0x61` is set, clears the `0x20`-byte buffer at +`0x40` | C |
| `0x7004c044c4` | `nn::crypto::EccKey:` when `x2` != 0 runs the detail helper over the `0x20`-byte key fields at +`0x20` (x... | C |
| `0x7004c04568` | `nn::crypto::EccKey:` returns the byte at +`0x61` | C |
| `0x7004c04570` | `nn::crypto::EccKey:` returns the byte at +`0x60` | C |
| `0x7004c04578` | `nn::crypto::EccKey:` runs the detail helper twice over +0x0 and +`0x20` (`x1` = `0x20`, `x3` = 8) | C |
| `0x7004c045bc` | forwards to `nn::crypto::detail` over the `0x20`-byte field at +`0x40` (`x2` = `x0 + 0x40`, `x1` = `0x20`, `x3` = 8) | C |
| `0x7004c045d0` | `nn::crypto::EccKey` compare: zeroed `0x20`-byte stack value, returns 1 when the compare against +0x4... | C |
| `0x7004c04694` | `nn::crypto::EccKey` verify: zeroes three `0x10`-byte stack words, runs the detail compare (`x1` = 8, x... | C |
| `0x7004c04738` | `nn::crypto::EccKey` import: returns early unless `x2` == `0x20`, then converts the field at +`0x40` with... | C |
| `0x7004c047d8` | `nn::crypto::EccKey` export: zeroes a stack pair at `x29`-`0x20` and calls the detail helpers `f_700522f`... | C |
| `0x7004c0489c` | `nn::crypto::EccKey:` clears the 2-byte field at +`0x60` (the twin of `0x7004c044a4`) | C |
| `0x7004c048a4` | `nn::crypto::EccKey:` clears the `0x20`-byte buffer at +`0x40` when the +`0x61` flag is set (twin of `0x70`... | C |
| `0x7004c048bc` | `nn::crypto::EccKey:` when `x2` != 0 works on the `0x20`-byte key fields at +`0x20` via `f_700522f660` (`x1`... | C |
| `0x7004c04960` | `nn::crypto::EccKey:` returns the byte at +`0x61` (twin of `0x7004c04568`) | C |
| `0x7004c04968` | `nn::crypto::EccKey:` returns the byte at +`0x60` (twin of `0x7004c04570`) | C |
| `0x7004c04970` | `nn::crypto::EccKey:` runs the detail helper over the `0x20`-byte keys at +`0x20` of both objects (`x1` =... | C |
| `0x7004c049b4` | forwards to `nn::crypto::detail` over the field at +`0x40` (`x2` = `x0 + 0x40`, `x1` = `0x20`, `x3` = 8) | C |
| `0x7004c049c8` | `nn::crypto::EccKey` compare: zeroed `0x20`-byte stack temp, compares against +`0x40` with `f_700522f6c0`... | C |
| `0x7004c04a8c` | `nn::crypto::EccKey` verify: zeroes three stack words and returns 0 or 1 from the `f_700522f6d0` deta... | C |
| `0x7004c04b30` | `nn::crypto::EccKey` import: early-out unless `x2` == `0x20`, then the `f_700522f6e0` conversion over +`0x40` | C |
| `0x7004c04bd0` | `nn::crypto::EccKey` export: zeroes the stack pair at `x29`-`0x20` and calls `f_700522f6f0` / `f_700522f670` | C |
| `0x7004c04ca0` | `nn::crypto::GenerateHmacSha1:` one-shot HMAC-SHA1 through the `f_7004c0422c` init and `f_7004c0435c` f... | C |
| `0x7004c04d60` | `nn::crypto::GenerateHmacSha1Mac:` the MAC-output variant, same init/final pair with its own zeroed... | C |
| `0x7004c04e20` | `nn::crypto::GenerateHmacSha256:` one-shot HMAC-SHA256 via the `f_7004c04fb4` init and `f_7004c050e4` f... | C |
| `0x7004c04ef0` | `nn::crypto::GenerateHmacSha256Mac:` the MAC-output variant of the same HMAC-SHA256 init/final pair | C |
| `0x7004c04fb4` | HMAC-SHA256 context init: key-length check against `0x40`, zeroes the `0x78`-byte state, stores the f... | I |
| `0x7004c050e4` | HMAC-SHA256 final: when [`x0`+`0xd8`] == 1 it produces the `0x20`-byte digest at `x20 + 0xb8` | I |
| `0x7004c05210` | `nn::crypto::GenerateSha1:` SHA-1 one-shot over a zeroed stack context using four `nn::crypto::detai`... | C |
| `0x7004c052a0` | `nn::crypto::GenerateSha1Hash:` the hash-output variant with the same four `nn::crypto::detail` helpers | C |
| `0x7004c05324` | `nn::crypto::Sha224Generator:` builds the SHA-224 IV words (`0x9ed8`/`0xc1050000`, `0xdd17`/`0x30700000`) a... | C |
| `0x7004c05390` | forwards to `nn::crypto::detail` (`f_700522f710`); the 5-line SHA-224 helper thunk | C |
| `0x7004c05394` | `nn::crypto::Sha224Generator` final: takes the `0x20`-byte digest and stores its first word at [`x19`+0... | C |
| `0x7004c053e4` | forwards to `nn::crypto::detail` (`f_700522f750`) with the arguments untouched | C |
| `0x7004c053e8` | forwards to `nn::crypto::detail` (`f_700522f760`) with the arguments untouched | C |
| `0x7004c053ec` | `nn::crypto::Sha224Generator:` returns the digest length stored at +`0x60` | C |
| `0x7004c053f4` | `nn::crypto::Sha224Generator:` memcpy's [`x0`+`0x60`] bytes from the digest at +`0x20` to the caller's bu... | C |
| `0x7004c05410` | `nn::crypto::GenerateSha224:` one-shot SHA-224, seeding the IV words then the four detail helpers | C |
| `0x7004c05510` | `nn::crypto::GenerateSha256:` one-shot SHA-256 over a zeroed stack context with the four detail hel... | C |
| `0x7004c055a0` | `nn::crypto::GenerateSha256Hash:` the hash-output variant of the same four detail calls | C |
| `0x7004c05628` | `nn::crypto::Sha384Generator:` builds the SHA-384 IV (`0xd507`/`0x367c0000`, `0x9d5d00000000`, `0xcbbb0000`... | C |
| `0x7004c056dc` | forwards to `nn::crypto::detail` (`f_700522f790`) with the arguments untouched | C |
| `0x7004c056e0` | `nn::crypto::Sha384Generator` final: takes the `0x40`-byte digest and stores it at [`x19`] and [`x19`+`0x20`] | C |
| `0x7004c05738` | forwards to `nn::crypto::detail` (`f_700522f780`) with the arguments untouched | C |
| `0x7004c0573c` | forwards to `nn::crypto::detail` (`f_700522f7b0`) with the arguments untouched | C |
| `0x7004c05740` | `nn::crypto::Sha384Generator:` returns the digest length stored at +`0xc0` | C |
| `0x7004c05748` | `nn::crypto::Sha384Generator:` memcpy's [`x0`+`0xc0`] bytes from the digest at +`0x40` | C |
| `0x7004c05760` | `nn::crypto::GenerateSha384:` one-shot SHA-384, seeding the IV words then `f_700522f780`/f790/f7a0/f7c0 | C |
| `0x7004c058c0` | `nn::crypto::GenerateSha512:` one-shot SHA-512 over a zeroed stack context with the four detail hel... | C |
| `0x7004c05970` | `nn::crypto::GenerateSha512Hash:` the hash-output variant of the same four detail calls | C |
| `0x7004c05a20` | `nn::crypto::GenerateMd5:` one-shot MD5 over a zeroed stack context with four `nn::crypto::detail` he... | C |
| `0x7004c05aa0` | `nn::crypto::GenerateMd5Hash:` the hash-output variant of the MD5 routine, same four detail calls | C |
| `0x7004c05b20` | `nn::crypto::detail:` clears the `0x20`-byte object at `x0` with two 16-byte stores at +0x0 and +`0x10` | C |
| `0x7004c05b2c` | empty function: 5 generated lines and a 4-byte span, no operation at all | I |
| `0x7004c05b30` | `nn::crypto::detail:` scans `x3` bytes at `x2` for a NUL, then calls the detail helper and returns 1 | C |
| `0x7004c05bac` | `nn::crypto::detail:` tail-calls the helper with the pair loaded from [`x0`] (`x2`, `x3`) | C |
| `0x7004c05bc0` | `nn::crypto::detail` accessor: loads the base at +0x0 and count at +0x8, reads the last 4-byte elem... | C |
| `0x7004c05bf8` | `nn::crypto::detail:` inspects the length word at +0x8 and returns a pointer adjusted by -2 or -3 d... | C |
| `0x7004c05c4c` | `nn::crypto::detail:` stores `x1` at +0x0 and the sign-extended low word of `x2` at +`0x10` | C |
| `0x7004c05c60` | `nn::crypto::detail:` bails out when either length word [`x3`+0x8] or [`x0`+0x8] is zero, else runs six... | C |
| `0x7004c05e0c` | `nn::crypto::detail:` calls `f_700522f890` with [`x0`] and the index at [`x19`+`0x10`], storing the sign-ex... | C |
| `0x7004c05e3c` | `nn::crypto::detail:` zeroes the buffer at [`x0`] whose byte length is [`x0`+`0x10`] & ~3 by tail-calling... | C |
| `0x7004c05e54` | `nn::crypto::detail:` two-step variant calling `f_700522f8e0` then `f_700522f890` and storing the sign-... | C |
| `0x7004c05e90` | `nn::crypto::detail:` the same two-step store using `f_700522f900` in place of `f_700522f8e0` | C |
| `0x7004c05ecc` | `nn::crypto::detail:` takes the larger of the lengths at [`x1`+0x8]/[`x2`+0x8], zeroes the destination... | C |
| `0x7004c05f64` | `nn::crypto::detail:` zeroes the destination sized from [`x22`+`0x10`], then calls `f_700522f950` and f_7... | C |
| `0x7004c05fe0` | `nn::crypto::detail:` the `f_700522f970` twin of the same zero-and-combine routine | C |
| `0x7004c0605c` | `nn::crypto::detail:` the `f_700522f990` twin of the same zero-and-combine routine | C |
| `0x7004c060d8` | `nn::crypto::detail:` tests bit 0 of the `f_700522f9b0` result, returning 0 when set and otherwise ta... | C |
| `0x7004c06124` | `nn::crypto::detail:` zeroes `x2` bytes into `x0` when the byte count is at least 1, then stores the wo... | C |
| `0x7004c06160` | memset wrapper: clears `x1` & ~3 bytes of 4-byte words unless the count is below 1 | C |
| `0x7004c06178` | forwards to nndetailCryptoBignumAddWords | C |
| `0x7004c0617c` | forwards to nndetailCryptoBignumSubWords | C |
| `0x7004c06180` | forwards to nndetailCryptoBignumMulAddWords | C |
| `0x7004c06190` | `nn::crypto::detail:` sums the carry chain over `x2` 4-byte words with `x4` as the limit and returns th... | I |
| `0x7004c06200` | `nn::crypto::detail:` increments the 32-bit word at `x0` in a loop over `x1` words, carrying while the... | I |
| `0x7004c06230` | `nn::crypto::detail:` decrements the 32-bit word at `x0` in a loop over `x1` words, stopping on borrow | I |
| `0x7004c06260` | `nn::crypto::detail:` counts right-shift steps needed to clear `x0`, capped at `0x1e` - a bit-length he... | I |
| `0x7004c06290` | `nn::crypto::detail:` 16-bit-limb division of the array at `x1` by the two-word divisor `x2` with udiv3... | I |
| `0x7004c063e0` | word loop that peels four 32-bit stores at a time (`fsub32`(`x2`,0x4), `x8` = `x10` & 0x3) and stores thr... | I |
| `0x7004c06490` | scans 32-bit words downward from index `x1` and returns index+1 of the first non-zero word, else th... | I |
| `0x7004c064c0` | bignum helper: memsets, takes the word count from `x4`+`0x10` and calls nndetailCryptoBignumMulAddWords | C |
| `0x7004c066d0` | shifts a bignum left by `x2` bits (`x2` at most `0x1f`) over `x3` words, storing through `ST32[x9]` and ret... | I |
| `0x7004c06820` | in-place shift-left variant: `x8` = (`x11` << (`x10` & 31)) stored to `ST32[x0 + x9]`, returning the top... | I |
| `0x7004c06930` | word-compare loop indexed by `ROR64`(`x8`, 62) over the arrays at `x0` and `x1`, returning 1 or 0 | I |
| `0x7004c06980` | large bignum routine (1844 B): sign-extends `x3`, reads the word count at `x6`+`0x10`, calls memset and... | C |
| `0x7004c070b4` | size check: returns 0 unless the count at `x5`+`0x10` is at least `x2`, otherwise calls `f_700522fa40` | I |
| `0x7004c07164` | size check against (`x4` rounded down to even) at `x5`+`0x10`, then calls `f_700522f950` and `f_700522fa40` | I |
| `0x7004c072a0` | builds an object: memsets the locals, then writes the word pointer at `x19`+0x8 and the count at `x1`... | I |
| `0x7004c077d0` | scans `x1` 32-bit words at `x0` and returns 0x1 at L_7004c077f0 when the scan runs out, 0 at L_7004c0... | I |
| `0x7004c07800` | checks that the word at `x0`+0x0 equals 1 and then walks `x1` - 1 words from `x0`+0x4, returning 1 or 0 | I |
| `0x7004c07840` | returns 1 when bit 0 of the byte at `x0`+0x0 is clear and 0 when it is set | I |
| `0x7004c07850` | returns bit 0 of the 32-bit word at `x0`+0x0 | I |
| `0x7004c07860` | random-value helper: checks the count at `x2`+`0x10` against `x1`, then calls `nn::crypto::GenerateCrypt`... | C |
| `0x7004c07d60` | bignum driver (2176 B): memset plus nndetailCryptoBignumAddWords and SubWords over the count at x... | C |
| `0x7004c085e0` | multiply-accumulate wrapper: memset and memcpy then nndetailCryptoBignumMulAddWords, AddWords and... | C |
| `0x7004c088b0` | bignum routine (1440 B): memset, memcpy and nndetailCryptoBignumSubWords with `x5` kept in `x27` and `x18` | C |
| `0x7004c08e50` | multiply-add: zeroes a 16-byte local at `sp`+`0x30`, then nndetailCryptoBignumMulAddWords and memcpy | C |
| `0x7004c08f90` | calls nndetailCryptoBignumAddWords then word-walks the result, returning early when the add repor... | C |
| `0x7004c09030` | calls nndetailCryptoBignumSubWords first and nndetailCryptoBignumAddWords second, skipping the wa... | C |
| `0x7004c090ec` | argument-shifting thunk: `x3` = `x2` and `x5` = `x4`, then calls `f_700522fa90` | I |
| `0x7004c09120` | writes the bytes of the words at `x2` into `x0` (`ST8[x0 + x12]` = `x11`), then tail-calls memset to clea... | I |
| `0x7004c091b0` | reads bytes backwards from `x2` (`LD8[x2 + x11]`) into `x0`'s words, then tail-calls memset | I |
| `0x7004c09244` | tail-call thunk: sets `x1` = `0x40` and jumps to `f_700522f3b0` | I |
| `0x7004c0924c` | appends through memcpy at `x0`+`0x10`+`LD64[x0+0x20]` and adds `x19` to the length at `x0`+`0x20` | I |
| `0x7004c09288` | 16-byte block compare: rejects `LD64[x0+0x20]` != `0x10` and XORs the bytes at `x0`+`0x10` with those at... | I |
| `0x7004c093f0` | XORs the 16 bytes at `x0` and `x1` onto the stack, then dispatches through the function pointer at `x0`... | I |
| `0x7004c09514` | requires the word at `x0`+`0x38` to be 1 and the length at `x20`+`0x20` to be `0x10`, then XORs 16 bytes in... | I |
| `0x7004c09678` | XORs the 16 bytes at `x1` into the block at `x0`+`0x10`..`x0`+`0x1f` in place | I |
| `0x7004c09780` | secure-clear forwarder: sets `x2` = 0 and tail-calls memset_s | C |
| `0x7004c0978c` | builds a 16-byte value: zeroes four 16-byte stack slots and calls `f_700522f9d0`, `f_700522fa30`, f_7... | I |
| `0x7004c09a30` | allocates 8-byte blocks with `f_700522fa60` and copies them with `f_700522fab0`; six detail callees i... | I |
| `0x7004c09d58` | same allocation idiom as `0x7004c09a30` (`x1` = 0x8, `f_700522fa60` then `f_700522fab0`) with six detail... | I |
| `0x7004c0a104` | compares two allocated 8-byte objects through `f_700522faa0` and `f_700522fb20` and returns a 0 or 1... | I |
| `0x7004c0a270` | compares two 8-byte allocations through `f_700522fad0` and returns 0/1 rather than a difference | I |
| `0x7004c0a3fc` | returns 1 when `f_700522fb50` returns non-zero and 0 when it returns zero | I |
| `0x7004c0a41c` | passes the two function pointers at `x3`+`0x9c8` and `x3`+`0x9c0` to `f_700522fad0` and to a tail call of f... | I |
| `0x7004c0a470` | allocates `x2` bytes with `f_700522fa60` and fills the object using `f_700522f9d0`, `f_700522fa30` and f_... | I |
| `0x7004c0a5b8` | calls `f_700522fb50` and, on a non-zero result, zeroes three 16-byte locals and calls `f_7004c0a470`... | I |
| `0x7004c0a648` | object assembly: zeroes the temporaries at `x29`-`0x10` and `x29`-`0x20` then calls `f_700522f660`, f_70052... | I |
| `0x7004c0a88c` | object assembly that ends in 0 or the constant 3 (`x8` = 0x3 unless the final compare is CC_EQ); ca... | I |
| `0x7004c0ab38` | returns 1 when `f_700522fb60` returns non-zero and 0 otherwise | I |
| `0x7004c0ab58` | passes the pointers at `x3`+`0x9e8` and `x3`+`0x9e0` to `f_700522fad0` and to a tail call of `f_7004c0abb0` | I |
| `0x7004c0abb0` | allocates `x2` bytes with `f_700522fa60` and fills the object using `f_700522f9d0`, `f_700522fa30` and f_... | I |
| `0x7004c0acf8` | calls `f_700522fb60` and on a non-zero result zeroes three 16-byte locals and calls `f_7004c0abb0` wi... | I |
| `0x7004c0ad88` | twin of `0x7004c0a648`: zeroes `x29`-`0x10` and `x29`-`0x20` then calls `f_700522f9d0`, f660, fad0, `f_7004c0a`... | I |
| `0x7004c0afcc` | twin of `0x7004c0a88c`: yields 0 or the constant 3 from the final compare, built from `f_700522fb60`... | I |
| `0x7004c0b278` | tail-call thunk: sets `x1` = `0x140` and jumps to `f_700522f3b0` | I |
| `0x7004c0b280` | constructor stub: zeroes `x0`+0x0 and `x0`+`0x120`..`0x138` and sets the state word at `x0`+`0x138` to 2 | I |
| `0x7004c0b298` | releases the buffer at `x0`+`0x130` through `f_700522fb70` and clears the pointer | I |
| `0x7004c0b2c8` | copies the pointer at `x0`+`0x128` into `x0`+`0x120` and zeroes the next word | I |
| `0x7004c0b2d4` | tail-call thunk: sets `x1` = `0x60` and jumps to `f_700522f3b0` | I |
| `0x7004c0b2dc` | MD5 reset: stores the IV `0x67452301`/`0xefcdab89`/`0x98badcfe`/`0x10325476` at `x0`+0x0, clears `x0`+`0x50`, s... | I |
| `0x7004c0b310` | MD5 update head: room left in the 64-byte block is `x22` = `0x40` - (`LD64[x0+0x50]` & `0x3f`), then memc... | I |
| `0x7004c0b410` | MD5 compression: 64-round body over the state at `x0`+0x0 using the T table (`0xd76a`...), ending wit... | I |
| `0x7004c0bde0` | MD5 finalisation: reads the state at `x0`+`0x58` and the byte count at `x0`+`0x50`, returning the padded... | I |
| `0x7004c0bed4` | MD5 pad byte: bumps the count at `x0`+`0x50` and, when the block ends, stores `0x80` into `x19`+`0x48` befo... | I |
| `0x7004c0bfb0` | sets the 32-bit state word at `x0`+`0xd0` to 0 | I |
| `0x7004c0bfb8` | tail-call thunk: sets `x1` = `0xd8` and jumps to `f_700522f3b0` | I |
| `0x7004c0bfc0` | constructor: clears `x0`+0x0 up to `x0`+`0xc8` and sets the state word at `x0`+`0xd0` to 1 | I |
| `0x7004c0c000` | padding step for the `x0`+`0xc8` context: forms `0x90` minus the byte count and calls `f_700522fb90` | I |
| `0x7004c0c1b0` | flush thunk: `x1` = 0 and `x2` = 0x1, then tail-calls `f_700522fb90` | I |
| `0x7004c0c1c0` | compression body: loads the message words at `x0`+0x0 and `x0`+`0x10` and writes working pairs to `x0`+0x... | I |
| `0x7004c0c570` | when the state at `x0`+`0xd0` is 1, reads the byte at `x0`+`LD64[x0+0xc8]` and returns the pair at `x19`+0x8 | I |
| `0x7004c0c5e8` | pad step: XORs 0x6 into the byte at `x0`+`LD64[x0+0xc8]` and `0x80` into `x0`+`0x8f`, then tail-calls f_700... | I |
| `0x7004c0c610` | deserialises the context: memcpy of `0xc8` bytes from `x1`+0x8, count from `LD32[x1+0x4]` into `x0`+`0xc8`,... | I |
| `0x7004c0c648` | serialises the context: id word `0x1c` at `x1`+0x0, `LD64[x0+0xc8]` at `x1`+0x4, then `0xc8` bytes copied t... | I |
| `0x7004c0c66c` | clears the state word at `x0`+`0xd0` for the `0xc8`-count context (a second copy of the store at `0x7004`... | I |
| `0x7004c0c674` | tail-call thunk for the `0xc8`-count context: `x1` = `0xd8` then jump to `f_700522f3b0` | I |
| `0x7004c0c67c` | constructor: clears `x0`+0x0 up to `x0`+`0xc8` and sets the state word at `x0`+`0xd0` to 1; one trap site | I |
| `0x7004c0c6c0` | padding step: `0x88` minus the byte count at `x0`+`0xc8`, then `f_700522fba0` (96 ops elided) | I |
| `0x7004c0c864` | flush thunk: `x1` = 0 and `x2` = 0x1, then tail-calls `f_700522fba0` | I |
| `0x7004c0c870` | compression body: loads `x0`+0x0 and `x0`+`0x10` and writes the working pairs at `x0`+`0x50`..`0x80` (242 lines) | I |
| `0x7004c0cc10` | digest read for the `0x88`-pad context: byte at `x0`+`LD64[x0+0xc8]` returned at `x19`+0x0 when the state... | I |
| `0x7004c0cc80` | pad step: XORs 0x6 into the byte at `x0`+`LD64[x0+0xc8]` and `0x80` into `x0`+`0x87`, then tail-calls f_700... | I |
| `0x7004c0cca8` | context deserialise: `0xc8`-byte memcpy from `x1`+0x8 with count and state restored (second copy of 0... | I |
| `0x7004c0cce0` | context serialise with id word `0x20` at `x1`+0x0 and the count at `x1`+0x4, then `0xc8` bytes to `x1`+0x8 | I |
| `0x7004c0cd04` | clears the state word at `x0`+`0xd0` for the id-word-`0x20` context | I |
| `0x7004c0cd0c` | thunk for the id-word-`0x20` context: `x1` = `0xd8` then tail-call `f_700522f3b0` | I |
| `0x7004c0cd14` | constructor: clears `x0`+0x0 up to `x0`+`0xc8` and sets the state at `x0`+`0xd0` to 1; 3 trap sites | I |
| `0x7004c0cd60` | padding step: `0x68` minus the byte count at `x0`+`0xc8`, then `f_700522fbb0` | I |
| `0x7004c0cf04` | flush thunk: `x1` = 0 and `x2` = 0x1, then tail-calls `f_700522fbb0` | I |
| `0x7004c0cf10` | compression body for the `0x68`-pad context: loads `x0`+0x0 and `x0`+`0x10`, writes `x0`+`0x50`..`0x80` (238 li... | I |
| `0x7004c0d2a0` | digest read for the `0x68`-pad context: pair built from the byte at `x0`+`LD64[x0+0xc8]` stored at `x19`+... | I |
| `0x7004c0d318` | pad step: XORs 0x6 into the byte at `x0`+`LD64[x0+0xc8]` and `0x80` into `x0`+`0x67`, then tail-calls f_700... | I |
| `0x7004c0d340` | context deserialise: `0xc8`-byte memcpy from `x1`+0x8, count at `x0`+`0xc8` and state 1 (third copy of th... | I |
| `0x7004c0d378` | context serialise with id word `0x30` at `x1`+0x0, count at `x1`+0x4 and `0xc8` bytes copied to `x1`+0x8 | I |
| `0x7004c0d39c` | clears the state word at `x0`+`0xd0` for the id-word-`0x30` context | I |
| `0x7004c0d3a4` | thunk for the id-word-`0x30` context: `x1` = `0xd8` then tail-call `f_700522f3b0` | I |
| `0x7004c0d3ac` | constructor: clears `x0`+0x0 up to `x0`+`0xc8`, state 1 at `x0`+`0xd0`; 22 lines, one trap | I |
| `0x7004c0d3f0` | padding step: `0x48` minus the byte count at `x0`+`0xc8`, then `f_700522fbc0` | I |
| `0x7004c0d5a0` | flush thunk: `x1` = 0 and `x2` = 0x1, then tail-calls `f_700522fbc0` | I |
| `0x7004c0d5b0` | compression body: keys off `LD64[x0+0x0]` and the pointer pair at `x0`+`0x80`, writing `x8`+`0x40`..`0x80` (2... | I |
| `0x7004c0d988` | digest read for the `0x48`-pad context: pair built from the byte at `x0`+`LD64[x0+0xc8]` stored at `x19`+... | I |
| `0x7004c0da08` | pad step: XORs 0x6 into the byte at `x0`+`LD64[x0+0xc8]` and `0x80` into `x0`+`0x47`, then tail-calls f_700... | I |
| `0x7004c0da30` | context deserialise: `0xc8`-byte memcpy from `x1`+0x8 with count and state word restored (fourth copy) | I |
| `0x7004c0da68` | context serialise with id word `0x40` at `x1`+0x0, count at `x1`+0x4 and `0xc8` bytes copied to `x1`+0x8 | I |
| `0x7004c0da8c` | thunk: sets `x1` = `0xe0` and tail-calls `f_700522f3b0` | I |
| `0x7004c0da94` | initial state: builds the `0x6a09`/`0xe667`, `0x84ca`/`0xa73b`, `0x5be0` word set into `x0`+`0x30`, clears `x0`+0... | I |
| `0x7004c0db40` | update head for the `x0`+`0xc0` context: adds `x2` to the counter, forms the block offset (rotate 7, sh... | I |
| `0x7004c0dc30` | compression body: loads message bytes at `x1`+0x6, `x1`+0x7 and `x1`+`0x7c` and runs 315 elided ops over... | I |
| `0x7004c0e1a4` | final/pad for the `x0`+`0xd8` state: when `LD32[x0+0xd8]` is 1 it pads the block at `x0`+`0x40` and ends wi... | I |
| `0x7004c0e47c` | appends the `0x80` pad byte at `x0`+`0x40`+`LD64[x0+0xc0]`, stores the pair at `x19`+`0xb0` and tail-calls f_... | I |
| `0x7004c0e530` | constructor: copies the `0x40` bytes at `x1` into `x0`+0x0..`0x30`, clears `x0`+`0xc0` and sets the state at... | I |
| `0x7004c0e570` | copies the `0x40` bytes at `x0` to `x1` plus the `x0`+`0x40`/`x0`+`0x48` fields and returns `LD64[x0+0xc0]` | I |
| `0x7004c0e5a8` | frees the block at `x0`+0x8 with `f_700522f3b0` on a size derived from `LD32[x19+0x1c]`, then tail-call... | I |
| `0x7004c0e610` | consumes `x2` units from the count at `x0`+`0x18` and advances the pointer at `x0`+`0x10`, calling `f_700522`... | I |
| `0x7004c0e688` | rewinds the cursor: subtracts 4 * `x2` from the pointer at `x0`+`0x10` and adds `x2` to the count at `x0`+`0x18` | I |
| `0x7004c0e6a4` | size-checked read: returns 0 unless `x3` reaches 5 * `x1` words, then calls `f_700522f860`, `f_700522f8c`... | I |
| `0x7004c0e860` | key/DRBG step: zeroes two stack slots and calls `nn::crypto::GenerateCryptographicallyRandomBytes`... | C |
| `0x7004c0eafc` | halves the length at `LD64[x0+0x0]` into `x20` and calls `f_700522f870`, fbe0, f8f0 and f940 with the z... | I |
| `0x7004c0ec7c` | destroys three sub-objects at `x0`+`0x28`, `x23`+`0x48` and `x23`+`0x70` with `f_700522f830` | I |
| `0x7004c0ecdc` | thunk: sets `x1` = `0x50` and tail-calls `f_700522f3b0` | I |
| `0x7004c0ece4` | appends into the buffer at `x0`+`LD64[x0+0x30]` with memcpy, then grows it via `f_700522fc00` past the... | I |
| `0x7004c0ed88` | XORs the 16 bytes at `x0`+`0x10` with those at `x2` into `x19`+`0x10`, with one indirect call | I |
| `0x7004c0efe0` | records a buffer: memcpy then stores `x19` into `x20`+`0x30` and returns 0 | I |
| `0x7004c0f014` | when the length at `x0`+`0x30` is non-zero it reallocs with `f_700522fc00` and memcpys, storing the siz... | I |
| `0x7004c0f0c4` | grows a buffer by a 128-bit length (`x10` = (`x8` >> 63) / (`x9` << 1)) through `f_700522fc00` and memcpy... | I |
| `0x7004c0f1a0` | nndetailCryptoBignumMulAddWords: multiply-adds `x2` 32-bit words at `x1` into `x0`, returning the carry... | C |
| `0x7004c0f250` | nndetailCryptoBignumMulWords: multiplies `x2` words of `x1` and stores the products through `ST32[x0]`,... | C |
| `0x7004c0f2f0` | nndetailCryptoBignumAddWords: adds `x3` words with carry propagation and returns 0 or 1 from the ca... | C |
| `0x7004c0f3c0` | nndetailCryptoBignumSubWords: subtracts `x3` words with borrow propagation and returns 1 when the b... | C |
| `0x7004c0f4a0` | nndetailCryptoBignum_mul_comba8: 8x8 comba multiply reading `LD32[x1+0x0]`/`x1`+0x8 and `LD32[x2+0x0]`/... | C |
| `0x7004c0f820` | nndetailCryptoBignum_sqr_comba8: squares the eight words at `x1` (`x1` = (0 + `x4` * `x4`)) and stores pr... | C |
| `0x7004c0fb30` | byte-wise compare loop advancing `x0` and `x1` while they are equal; returns (`x3` == 0) & 1 | I |
| `0x7004c0fb70` | thunk: sets `x1` = `0xb0` and tail-calls `f_700522f3b0` | I |
| `0x7004c0fb80` | copy then jump-table dispatch on the word count `x21` (bound `0x2b`); memcpy plus 111 elided ops in 1... | I |
| `0x7004c0fd6c` | empty function, 5 lines: a 4-byte body with no operations at all (stub) | I |
| `0x7004c0fd70` | thunk: sets `x1` = `0xd0` and tail-calls `f_700522f3b0` | I |
| `0x7004c0fd80` | copy then jump-table dispatch with the bound `0x33` (twin of `0x7004c0fb80`), memcpy plus 115 elided ops | I |
| `0x7004c0ff7c` | AES block encrypt: sv_aes rounds keyed from the 16-byte blocks at `x0`+0x0 and `x0`+`0x20`, result stor... | I |
| `0x7004c10004` | AES block decrypt: inverse schedule over the key blocks at `x0`+`0xc0` and `x0`+`0xa0`, result stored at... | I |
| `0x7004c1008c` | empty function, 5 lines: 4-byte body with no operations (stub beside the AES blocks) | I |
| `0x7004c10090` | thunk: sets `x1` = `0xf0` and tail-calls `f_700522f3b0` | I |
| `0x7004c100a0` | copy then jump-table dispatch with the bound `0x3b`, 147 lines and 119 elided ops | I |
| `0x7004c102ac` | AES encrypt variant with more rounds: sv_aes over the blocks at `x0`+0x0 and `x0`+`0x20`, result to `x1`+0x0 | I |
| `0x7004c10348` | AES decrypt variant: inverse sv_aes rounds over `x0`+`0xe0` and `x0`+`0xc0`, result stored at `x1`+0x0 | I |
| `0x7004c103e4` | empty function, 5 lines: 4-byte body, no operations (stub between the AES helpers) | I |
| `0x7004c103e8` | AES key schedule step: chains sv_aes over the blocks at `x0`+0x0, `0x10`, `0x20` ... `0xa0` and XORs into... | I |
| `0x7004c10470` | reverse AES key schedule: walks the blocks at `x0`+`0xa0`, `0x90`, `0x80` ... 0x0 with sv_aes and XORs in... | I |
| `0x7004c104f8` | tail-call forwarder into detail::UpdateImpl (`f_700522fc20`); 8-byte body with one trap | C |
| `0x7004c10500` | detail::UpdateImpl: buffers a partial block against the fill at `x0`+`0x20` (`0x10` - count) through f_... | C |
| `0x7004c10610` | when the buffered count at `x0`+`0x20` is a full `0x10` it flushes the block at `x19`+`0x10` with `f_700522f`... | I |
| `0x7004c106b0` | CbcMacImpl::Update: processes `x19` bytes against the fill at `x0`+`0x20` (`0x10` - count) through f_7005... | C |
| `0x7004c10830` | CbcMacImpl::ProcessBlocks: when the fill at `x0`+`0x20` is a full `0x10` it calls `f_700522fb00` and stor... | C |
| `0x7004c10930` | SIMD round loop over the 16-byte key blocks at `x4`+0x0..`0xa0` (`x3` + 1 iterations), writing the bloc... | I |
| `0x7004c109d0` | SIMD block loop for `x3` at least 3: loads four 16-byte blocks at `x4`, combines them with `x1`+0x0 and... | I |
| `0x7004c10bb0` | pointer variant: dereferences `LD64[x0+0x0]` for the round-key blocks (`x8`+0x0..`0xa0`) and stores the... | I |
| `0x7004c10e44` | thunk: sets `x1` = `0x70` and tail-calls `f_700522f3b0` | I |
| `0x7004c10e4c` | reset for the `x0`+`0x58`/`x0`+`0x68` context: builds the `0x67452301`, `0x98badcfe`, `0xefcdab89`, `0x10325476`,... | I |
| `0x7004c10e8c` | compression body: loads round constants from `x8`+`0xc50`, `x8`+`0x300` and `x8`+`0x3e0`, expands the block a... | I |
| `0x7004c110d0` | round body that builds the constants `0xca62` and `0x8f1b` (`0xca62c1d6`/`0x8f1bbcdc`) into vector lanes... | I |
| `0x7004c11350` | update for the `x0`+`0x58` context: adds `x2` to the counter and forms the 64-byte block offset (rotate... | I |
| `0x7004c118cc` | finalisation for the `x0`+`0x68` state: pads when `LD32[x0+0x68]` is 1 and writes the digest, last byte... | I |
| `0x7004c11ea8` | pad block build for the `x0`+`0x58` context: uses the count (`x9` = `x9` + (`x8` << 3)) and the scratch are... | I |
| `0x7004c123bc` | thunk: sets `x1` = `0x78` and tail-calls `f_700522f3b0` | I |
| `0x7004c123c4` | initial state: builds the `0x6a09`/`0xe667`, `0xbb67`/`0xae85`, `0x3c6e`/`0xf372`, `0x5be0` words at `x0`+`0x10` an... | I |
| `0x7004c12420` | update for the `x0`+`0x60` context: block offset from the counter (rotate 6, shift 9) stored at `x0`+0x... | I |
| `0x7004c128a0` | blockwise 128-bit accumulate: adds `x2` blocks of 16 bytes from `x1` into the accumulator at `x0`+0x0 a... | I |
| `0x7004c12a74` | finalisation for the `x0`+`0x70` state: pads when `LD32[x0+0x70]` is 1 and writes the digest ending at... | I |
| `0x7004c12fbc` | pad block build for the `x0`+`0x60` context: block count from `LD64[x0+0x60]` stored at `x0`+`0x68` with a... | I |
| `0x7004c133e4` | constructor: copies the `0x20` bytes at `x1` into `x0`+0x0..`0x10`, puts `LD64[x1+0x20]` at `x0`+`0x68` and set... | I |
| `0x7004c13408` | copies the `0x20` bytes of state at `x0` to `x1`, stores `LD64[x0+0x68]` at `x1`+`0x20` and returns LD64[`x0`+0... | I |
| `0x7004c13430` | grow path for the buffer at `x0`+`0x30` (`0x10` - count): calls `f_700522fbf0`, `f_700522fc00` and `f_700522`... | I |
| `0x7004c135e0` | tweak handling: derives a value from `x3` - 1 (`x20` by `ROR64`(`x8`, 60)), checks the word at `x0`+`0x48` ag... | I |
| `0x7004c136d8` | XtsModeImpl::Update: buffers `x19` bytes against the fill at `x0`+`0x30` and hands whole blocks to XtsM... | C |
| `0x7004c137b0` | XtsModeImpl::ProcessBlocks: iterates `x3` blocks with the tweak in `x20` (built from `x3` - 1) and call... | C |
| `0x7004c13ad4` | XtsModeImpl::Update, decrypt direction: same buffering as `0x7004c136d8` but calls XtsModeImpl::Pro... | C |
| `0x7004c13bb0` | XtsModeImpl::ProcessBlocks, decrypt direction: the 214-line block loop calling `f_700522fc00` with... | C |
| `0x7004c13ed4` | subkey step: applies sv_tbl to the 16-byte block at `x1` with the constant at `x8`+`0x990`, stores at x... | I |
| `0x7004c13f40` | GF(2^128) multiply helper: sl_pm64 carry-less products of the two 16-byte operands, XOR-folded in... | I |
| `0x7004c13fd4` | applies the GF multiply `f_7004c13f40` to the block at `x0`+`0x20` and the block at `x1`, returning the p... | I |
| `0x7004c14000` | adds `x2` to the counter at `x0`+`0x128` and tail-calls detail::UpdateImpl at `f_700522fc50` | C |
| `0x7004c14010` | detail::UpdateImpl in block mode: buffers `x19` bytes against the fill at `x0`+`0x130` and mixes throug... | C |
| `0x7004c14330` | runs the GF multiply `f_7004c13f40` `x2` - 1 times over the block at `x19`, reading the length at `x19`+0... | I |
| `0x7004c143b0` | block loop for `x2` of at least 4: loads the state at `x0`+0x0 and `x0`+`0x20` and calls `f_7004c13f40` per... | I |
| `0x7004c14590` | pad tail: XORs the final byte at `x9`+0xf per remaining byte and stores the length at `x0`+`0x130` | I |
| `0x7004c14614` | when the mode word at `x0`+`0x138` is 2, mixes the state at `x0`+0x0 and `x0`+`0x20` through `f_7004c13f40` o... | I |
| `0x7004c146a0` | `nn::cstd::IsNan` for one packed double lane: calls `f_700522d500` and returns 1 when the result is n... | C |
| `0x7004c146c0` | `nn::cstd::IsNan` for a double: compares the operand with itself and returns 1 when the comparison... | C |
| `0x7004c146d0` | `nn::cstd::IsNan` for a float: single-precision self-compare returning the unordered flag as 0 or 1 | C |
| `0x7004c146e0` | `nn::cstd::IsInf` for a double from its bits: masks the sign and tests the exponent against `0x7fff0`... | C |
| `0x7004c14700` | `nn::cstd::IsInf` for a double by FP compare: clears the sign bit and compares the lane as infinity | C |
| `0x7004c14720` | `nn::cstd::IsInf` for a float: clears the sign bit of the lane and compares it as infinity | C |
| `0x7004c14740` | unreachable trap stub: `nn::diag::detail` body of 16 bytes with 3 `rt_udf` sites and no real operations | I |
| `0x7004c14750` | unreachable trap stub (second of six): 16-byte `nn::diag::detail` body with 3 `rt_udf` sites, no oper... | I |
| `0x7004c14760` | unreachable trap stub (third of six): 16-byte `nn::diag::detail` body, 3 `rt_udf` sites, nothing to e... | I |
| `0x7004c14770` | unreachable trap stub (fourth of six): 16-byte `nn::diag::detail` body with 3 `rt_udf` sites | I |
| `0x7004c14780` | unreachable trap stub (fifth of six): 16-byte `nn::diag::detail` body, 3 trap sites, no operations | I |
| `0x7004c14790` | unreachable trap stub (sixth of six): 16-byte `nn::diag::detail` body, 3 `rt_udf` sites, empty body | I |
| `0x7004c147a0` | `nn::edid::VisitAudioFormats:` passes the table pointer at `x1`+`0x9f0` and the callback pair to the CE... | C |
| `0x7004c147d0` | `nn::edid::GetAudioFormatBitRateMax` stub: returns 0 without reading its arguments | C |
| `0x7004c147e0` | `nn::edid::GetAudioFormatBitDepth` stub: returns 0 unconditionally | C |
| `0x7004c147f0` | `nn::edid::GetSpeakerAllocation` stub: returns 0 and ignores its argument | C |
| `0x7004c14800` | `nn::edid::IsAudioSupported` stub: always reports not supported by returning 0 | C |
| `0x7004c14810` | `nn::edid::GetDisplayInfo:` serialises the cached EDID at `x20`+0x0 (`x22`+0x8 with detail::Serialize)... | C |
| `0x7004c14960` | `nn::edid::GetDisplayWeekOfManufacture:` accepts the week byte at `x1`+0xc only in 1..`0x35` and writes... | C |
| `0x7004c14980` | `nn::edid::GetDisplayYearOfManufacture:` takes the year word at `x1`+0xc, adds `0x7c6` (1990) and write... | C |
| `0x7004c149b0` | `nn::edid::GetSourcePhysicalAddress:` asks the CEA-861 walker `f_700522fc60` for the block at `x1`+`0xa0`... | C |
| `0x7004c14a00` | `nn::edid::VisitDisplayModes:` walks the EDID mode list, passing each entry's bytes at +`0x23`/+`0x24`... | C |
| `0x7004c14e30` | `nn::edid::GetDisplayModePreference:` empty stub, 8 generated-C lines with 3 trap sites and no oper... | C |
| `0x7004c14e40` | `nn::edid::OpenEdid:` calls edid::detail, then rejects a null or `0x7f`-misaligned handle (`x19` == 0 o... | C |
| `0x7004c14f90` | `nn::edid::CloseEdid:` clears the 16-byte handle at `x0` with two zero qword stores | C |
| `0x7004c14fa0` | `nn::edid::PrintEdid:` empty stub, 8 generated-C lines, 3 trap sites, no operations | C |
| `0x7004c14fb0` | initializes an edid detail object: zeroes +0x0..+`0x48`, sets +`0x10` = 1, +`0x18` = `x8` and +`0x20` = 3 | I |
| `0x7004c14fe0` | range-checks (`x0 - 0x1b`) & `0xff` against `0xe6` and returns `x0 + 0x40` or null | I |
| `0x7004c15000` | unpacks a byte-swapped EDID timing word into the bytes at `x0` + 1 and `x0` + 2 and clears `x0` + 3 | I |
| `0x7004c15060` | maps the low nibble of `x0` through a 1..5 range test plus the `0x80` bit to a small enum or 0 | I |
| `0x7004c15080` | returns ((`x0` >> 5) & 7) + 1, or 0 when bit 7 of `x0` is set | I |
| `0x7004c150a0` | compares `x0` & `0x90` with `0x10` twice and returns 1 or 2 from that test | I |
| `0x7004c150c0` | builds a flag word from the bit tests of `x0` & `0x88`, `0x84` and `0x82` (result = low / high << 3) | I |
| `0x7004c15100` | returns 1 when (`x0` & `0x81`) differs from 1, else 0 | I |
| `0x7004c15120` | maps the high nibble of `x0` (minus `0x90`, shifted right 4) to a value, defaulting to 6 | I |
| `0x7004c15140` | returns 1, 2 or 3 from a two-level test of `x0` == 0 and the `0x18` bits of `x1` | I |
| `0x7004c15180` | decodes a CEA-861 code in `x2` (`0x6000`, `0xe079`, `0xe000` cases) and writes the result to `x3 + 0x3c` | I |
| `0x7004c152e0` | passes the cea861 pointer read at `x2 + 0xa10` to `f_700522fde0` and returns 1 | C |
| `0x7004c15310` | returns bit 7 of `x0` (rotate right 7, mask 1) | I |
| `0x7004c15320` | returns bit 6 of `x0` (rotate right 6, mask 1) | I |
| `0x7004c15330` | returns bit 5 of `x0` (rotate right 5, mask 1) | I |
| `0x7004c15340` | returns bit 2 of `x0` (rotate right 2, mask 1) | I |
| `0x7004c15350` | returns bit 0 of `x0` | I |
| `0x7004c15360` | calls `f_700522fde0` with `x2 + 0xa18`, then returns whether the byte at `x19` + 2 is zero | C |
| `0x7004c153a0` | returns whether the byte at `x3` + 2 is zero, gated on `x1` != 4, `x1` != 6 and (`x2` & `0xffff`) == `0x6000` | I |
| `0x7004c15400` | packs `x2`/`x3`/`x4` into a stack record and tail-dispatches through the function pointer in `x9` | I |
| `0x7004c15460` | walks the bitmask in `x2`, calling a different handler (8 indirect calls) for each set bit | I |
| `0x7004c156d0` | second bitmask walker: the same bit tests on `x2` and 8 indirect handler calls, over its own table set | I |
| `0x7004c15940` | loads the doubles `0x3fa9`... and `0x7d5a`... into the stack record and tail-dispatches through `x8` | I |
| `0x7004c159a0` | fills a timing descriptor at `x0` from the bits of `x1` and `x2` (fields at +0x0, +0x4, +0x8, +`0x10`) | I |
| `0x7004c15a20` | copies one 32-bit table entry (index from the bits of `x2`) from `x9 + 0x180` and `x10 + 0x8e0` into `x0`... | I |
| `0x7004c15a50` | classifies `x0` & `0x1c`: 2 for `0x18`, 1 for `0x1c` and 0 otherwise | I |
| `0x7004c15a70` | classifies `x0` & `0x12`: 2 for `0x10`, 1 for `0x12` and 0 otherwise | I |
| `0x7004c15a90` | maps the `x0` & `0x61` field (compared with `0x3f` and 0x2) to 0, 7 or 8 | I |
| `0x7004c15b10` | builds a 5-bit flag word from tests on `x0` & `0x18`, bit 2 and `x0` & `0x12`, then XORs it with 2 | I |
| `0x7004c15b60` | returns 1 only when `x0` & `0x14` == 4 and `x0` & `0x1c` == `0x14` | I |
| `0x7004c15b80` | returns bit 7 of `x0` (rotate right 7, mask 1), a second copy of the leaf at `0x7004c15310` | I |
| `0x7004c15b90` | edid serializer entry: requires `x4` == `0x12`, otherwise reports through `nn::diag::detail` and tail-c... | C |
| `0x7004c15ec0` | tail-dispatches through the pointer pair loaded from `x3`, a thunk out of the serializer | I |
| `0x7004c15ed0` | hands the two cea861 tables at `x2 + 0xa28` and `x2 + 0xa20` to `f_700522fde0` and `f_700522fdf0`, then r... | C |
| `0x7004c15f30` | parses the `0x4000` CEA block when `x1` == 2, calling `f_700522fe00`, and returns 1 | C |
| `0x7004c15fd0` | zeroes the two qwords at `x0` (`ST64[x0]` and the +0x8 one) in a small edid helper | I |
| `0x7004c15fe0` | returns 1 only when the qword at `x0` + 8 is a multiple of `0x80` but not `0x80`, and the qword at `x0` i... | I |
| `0x7004c16010` | detail::Serialize leaf returning the 16-bit field at `x0` + 0 | C |
| `0x7004c16020` | detail::Serialize leaf returning the 32-bit field at `x0` + 0 | C |
| `0x7004c16030` | passes the cea861 object at `x2 + 0xa30` to `f_700522fde0` and returns 1 | C |
| `0x7004c16060` | handles the `0x2000` CEA block: saves six register pairs, walks the block and masks `x8` & `0x7f` befor... | I |
| `0x7004c16200` | cea861 walker: calls `f_700522fc80`, then scans while the count at `x21` + 8 is at least `0x81` | C |
| `0x7004c162b0` | maps the 13-bit tag in `x0` (`0x2000`..`0xe000`) through the byte table at +`0x1aa`, returning `0xffff` for... | I |
| `0x7004c16360` | cea861 gate: needs the byte at `x0` + 1 below 3 and `x1` at least 5, then runs 71 ops over the block | C |
| `0x7004c164b0` | cea861 descriptor loop: steps `x21` by `0x12` through the data blocks up to `x23`, calling `f_700522fdc0`... | C |
| `0x7004c16580` | looks the CEA short-video code `x1` - 1 up in the byte tables at +`0x510` and +`0x6bc` while it is `0x6a`... | I |
| `0x7004c16600` | nndetailImageJpeg_jpeg_CreateCompress: zeroes the object, checks structsize `0x5a` and runs jinit_m... | C |
| `0x7004c16730` | 8-line forwarding thunk to nndetailImageJpeg_jpeg_destroy | C |
| `0x7004c16740` | 8-line forwarding thunk to nndetailImageJpeg_jpeg_abort | C |
| `0x7004c16750` | nndetailImageJpeg_jpeg_suppress_tables: writes `x1` into +`0x80` of every quant and Huffman table poi... | C |
| `0x7004c167f0` | nndetailImageJpeg_jpeg_finish_compress: validates the `0x65`..`0x67` state at +`0x24`, runs the finish... | C |
| `0x7004c16970` | nndetailImageJpeg_jpeg_write_marker: checks the +`0x158` state, then emits the marker code `x1` with... | C |
| `0x7004c16a20` | nndetailImageJpeg_jpeg_write_m_header: checks the +`0x158` state and tail-dispatches the header wri... | C |
| `0x7004c16aa0` | nndetailImageJpeg_jpeg_write_m_byte: tail-calls the byte writer at +`0x30` of the marker writer hel... | C |
| `0x7004c16ab0` | nndetailImageJpeg_jpeg_write_tables: requires state `0x64`, installs the marker writer and tail-cal... | C |
| `0x7004c16b50` | nndetailImageJpeg_jpeg_start_compress: requires state `0x64`, runs jinit_compress_master and writes... | C |
| `0x7004c16c10` | nndetailImageJpeg_jpeg_write_scanlines: requires state `0x65` and loops over the `x2` rows through th... | C |
| `0x7004c16d40` | nndetailImageJpeg_jpeg_write_raw_data: requires state `0x66` and feeds the raw coefficient rows to... | C |
| `0x7004c16e90` | nndetailImageJpeg_jinit_arith_encoder: allocates the `0x170`-byte arithmetic encoder and stores it... | C |
| `0x7004c16f30` | arithmetic encoder block entry: loads the encoder at +`0x230`, rejects a non-null `x1` with error 0x3... | I |
| `0x7004c171b0` | arithmetic encoder buffer flush: masks the byte buffer end computed from +`0x18`/+`0x20` with `0xffff0`... | I |
| `0x7004c17790` | arithmetic encoder MCU row loop: 125 ops around calls to `f_7004c18520` and `f_7004c186e0`, with stat... | I |
| `0x7004c179e0` | arithmetic encoder scan pass: bails out when +`0x13c` is zero, otherwise 169 ops over `f_7004c18520`... | I |
| `0x7004c17cf0` | flushes the arithmetic encoder when +`0x13c` is set and the pending count at +`0x230` + `0x60` is zero | I |
| `0x7004c17db0` | arithmetic encoder remaining-rows loop: drains rows while the counter `x11` stays above `x23`, throug... | I |
| `0x7004c18020` | arithmetic encoder main pass: 280 ops of MCU bookkeeping around `f_7004c18520` and `f_7004c186e0`, wi... | I |
| `0x7004c18520` | emits one codeword: calls `f_7004c171b0` and advances the output pointer stored at encoder +`0x38` | I |
| `0x7004c186e0` | arithmetic coder renormalize: reads the context table at `x9 + 0xa38` and the state byte at +`0x3c`,... | I |
| `0x7004c18b50` | nndetailImageJpeg_jinit_c_coef_controller: allocates the `0xc0`-byte coefficient controller, sized... | C |
| `0x7004c18c90` | compress coefficient controller: resets the virtual block array at +`0x208` and selects the buffer... | I |
| `0x7004c18e10` | allocates and clears the coefficient planes for the controller at +`0x208`, with memset plus 190 op... | I |
| `0x7004c19120` | coefficient controller dispatcher: clears state with memset, walks the +`0x5c` components and tail-... | I |
| `0x7004c19550` | single-pass coefficient driver called by `f_7004c19120`: checks the pass count at +`0x174` and fills... | I |
| `0x7004c19790` | nndetailImageJpeg_jinit_color_converter: allocates the `0x18`-byte colour converter and installs th... | C |
| `0x7004c19c20` | unreachable trap stub: 8 generated-C lines, 3 `rt_udf` sites and no operations | I |
| `0x7004c19c30` | colour-conversion row loop: converts while the sample count at +`0x30` is set, in 8-sample groups u... | I |
| `0x7004c19d30` | allocates the `0x4000`-byte colour-conversion workspace and stores it at +`0x218` | I |
| `0x7004c19e00` | 2-sample conversion loop writing one output byte per sample through the plane base at +`0x218` + `0x10` | I |
| `0x7004c19f10` | 4-sample conversion loop: halves the +`0x30` count four samples at a time (masks 0x3, `0xfffffffc`) a... | I |
| `0x7004c1a040` | 2-sample loop writing a pair of output bytes per iteration into the `x11` and `x13` buffers | I |
| `0x7004c1a140` | row copy loop over the input rows at `x2`, using the plane base at +`0x218` + `0x10` and counting down `x4` | I |
| `0x7004c1a220` | repeats the conversion for each of the +`0x5c` components while the +`0x30` samples last | I |
| `0x7004c1a350` | colour-conversion loop with a `0x500`-byte scratch stride, driven by the sample count at +`0x30` | I |
| `0x7004c1a470` | nndetailImageJpeg_jinit_forward_dct: allocates the `0xf8`-byte forward-DCT object and stores it at... | C |
| `0x7004c1a500` | forward DCT over a block row: 784 ops of vector arithmetic (`VS64` saves) driven by the component c... | I |
| `0x7004c1b1a0` | forward-DCT helper: returns without work when `x6` is null, otherwise transforms the block through... | I |
| `0x7004c1b300` | second forward-DCT helper: the same `x6` null guard with 61 ops of block transform on the +`0x228` ob... | I |
| `0x7004c1b450` | nndetailImageJpeg_jinit_huff_encoder: allocates the `0xf8`-byte Huffman encoder and stores it at +0... | C |
| `0x7004c1b4c0` | Huffman encoder setup: clears the tables with memset, then builds the defaults through `f_7004c1db`... | I |
| `0x7004c1b770` | Huffman table installer: allocates with jpeg_alloc_huff_table and derives the code tables via f_7... | C |
| `0x7004c1b8b0` | Huffman encoder start: reads the table pair at +`0x28`/+`0x230` and calls `f_7004c1e2c0` then `f_7004c1e7e0` | I |
| `0x7004c1ba70` | Huffman block driver: calls `f_7004c1e7e0` then `f_7004c1e9b0` over the saved-table pair at +`0x28`/+`0x230` | I |
| `0x7004c1bc50` | Huffman encoding of a full block row: 258 ops calling `f_7004c1e2c0`, `f_7004c1e7e0` and `f_7004c1e9b0`... | I |
| `0x7004c1c060` | Huffman encoder entry: stores the table pointer at +`0xc8`, then codes one block via `f_7004c1e7e0` a... | I |
| `0x7004c1c160` | Huffman encoder main loop: 857 ops of symbol emission with 27 indirect calls over the block array... | I |
| `0x7004c1ce00` | Huffman flush pass: skips when the flag at +`0x13c` is clear, otherwise emits the remaining bits fr... | I |
| `0x7004c1d090` | long Huffman path: 727 ops with 22 indirect calls, comparing the accumulated bit count against th... | I |
| `0x7004c1dba0` | builds the default Huffman tables: clears the `0x101`-entry area with memset and fills it from nnde... | C |
| `0x7004c1e2c0` | derives one Huffman table, the selector at +`0xe4` picking the source, and passes it to `f_7004c1e7e`... | I |
| `0x7004c1e3d0` | builds the derived Huffman tables: clears a `0x404`-byte work area with memset, then fills the code... | I |
| `0x7004c1e7e0` | Huffman code generator: returns early when `x2` is zero and fills one table's codes, gated on the f... | I |
| `0x7004c1e9b0` | derives and fills one Huffman table: calls `f_7004c1e2c0`, tests the +`0xc0` flag, then calls f_7004c... | I |
| `0x7004c1eb30` | nndetailImageJpeg_jpeg_calc_jpeg_dimensions: recomputes the block dimensions with jdiv_round_up a... | C |
| `0x7004c1f040` | nndetailImageJpeg_jinit_compress_master: needs +`0x58` == 8, then installs master control, colour c... | C |
| `0x7004c1f1d0` | nndetailImageJpeg_jinit_c_main_controller: allocates the `0x70`-byte main controller and sizes its... | C |
| `0x7004c1f2c0` | main-controller reset: clears the state at +`0x1f8` and forwards through the +0x0 virtual when `x1` i... | I |
| `0x7004c1f310` | main-controller strip loop: consumes rows up to the limit at +`0x170` from the state at +`0x1f8` | I |
| `0x7004c1f4a0` | nndetailImageJpeg_jinit_marker_writer: allocates the `0x40`-byte marker writer, stores it at +`0x210`... | C |
| `0x7004c1f520` | marker writer body: emits the `0xff` prefix through the buffer at +`0x28` and writes the segment payl... | I |
| `0x7004c20180` | frame-header writer: 776 ops building the SOF segment (code `0xc1`) around `f_7004c21fa0` and f_7004c... | I |
| `0x7004c20e30` | table-segment writer: walks the `0x19` tables through `f_7004c228c0` (48 indirect calls) from the wri... | I |
| `0x7004c21a20` | writes the `0xff` prefix byte into the buffer tracked at +`0x28` and tail-dispatches the next marker... | I |
| `0x7004c21af0` | writes the `0xff` prefix and then emits one frame component through `f_7004c21fa0` and `f_7004c228c0` | I |
| `0x7004c21d80` | bounds-checks the segment length `x2` against `0xfffe` before handing it to the write routine | I |
| `0x7004c21f30` | writes the single byte `x1` through the buffer at +`0x28` and decrements its remaining count | I |
| `0x7004c21fa0` | emits one component's frame-header fields: indexes the component table at `x0` + (`x1` << 3) + `0x70` a... | I |
| `0x7004c223c0` | SOF segment emitter: writes the `0xff` prefix and the `0xc1` payload fields, 289 ops with 27 indirect... | I |
| `0x7004c228c0` | table emitter: picks the AC or DC half of the slot at `x0` + (`x1` << 3) using `x2` and writes its entries | I |
| `0x7004c22c60` | nndetailImageJpeg_jinit_c_master_control: allocates and fills the master compressor, dimensions v... | C |
| `0x7004c238c0` | main-controller pass switch: branches on the pass index at +`0x1f0` + `0x20` to `f_7004c23bc0` or f_700... | I |
| `0x7004c23ad0` | resets the pass state at +`0x1f0` + `0x18` and tail-calls the routine at +`0x210` + `0x10` | I |
| `0x7004c23b10` | advances the main controller: calls the routine at +`0x230` + `0x10` and stores the new pass index at... | I |
| `0x7004c23bc0` | builds one pass's virtual block arrays from the pass record at +`0x1f0` plus the stride-`0x24` table... | I |
| `0x7004c23d50` | per-pass dimension setup: with the pass count at +`0x174` == 1 it copies a component stride to +0x1... | C |
| `0x7004c23fb0` | nndetailImageJpeg_jpeg_abort: frees the memory pool through +0x8 -> +`0x48` and clears the state at... | C |
| `0x7004c24000` | nndetailImageJpeg_jpeg_destroy: runs the self-destructor at +0x8 -> +`0x50` and clears +0x8 and +`0x24` | C |
| `0x7004c24040` | nndetailImageJpeg_jpeg_alloc_quant_table: allocates the `0x84`-byte quant table and clears its sent... | C |
| `0x7004c24070` | nndetailImageJpeg_jpeg_alloc_huff_table: allocates the `0x118`-byte Huffman table and clears its se... | C |
| `0x7004c240a0` | nndetailImageJpeg_jpeg_std_huff_table: copies the standard table bits and values with memcpy into... | C |
| `0x7004c242c0` | nndetailImageJpeg_jpeg_add_quant_table: needs state `0x64` and fills the table from jpeg_alloc_quan... | C |
| `0x7004c24440` | nndetailImageJpeg_jpeg_default_qtables: installs the built-in quantizers scaled by the value at +... | C |
| `0x7004c24680` | nndetailImageJpeg_jpeg_set_linear_quality: needs state `0x64` and fills both quant tables with the... | C |
| `0x7004c248c0` | nndetailImageJpeg_jpeg_quality_scaling: clamps `x0` to 1..100 and returns 5000/`x0` above 50 or 200 -... | C |
| `0x7004c24900` | nndetailImageJpeg_jpeg_set_quality: scales `x1` like jpeg_quality_scaling and tail-calls jpeg_set_l... | C |
| `0x7004c24940` | nndetailImageJpeg_jpeg_set_defaults: needs state `0x64`, sets quality, installs the standard Huffma... | C |
| `0x7004c24aa0` | nndetailImageJpeg_jpeg_default_colorspace: switches on the colour space id at +`0x3c` and installs... | C |
| `0x7004c24f70` | nndetailImageJpeg_jpeg_set_colorspace: requires state `0x64` and rewrites the component descriptors... | C |
| `0x7004c25380` | nndetailImageJpeg_jpeg_simple_progression: requires state `0x64` and builds the multi-scan script f... | C |
| `0x7004c25990` | nndetailImageJpeg_jinit_c_prep_controller: allocates the prep controller and memcpys the per-comp... | C |
| `0x7004c25d30` | prep-controller row request: stores the state at +`0x200` + `0x6c` after logging a null `x1` as error 3 | I |
| `0x7004c25d90` | prep-controller strip copy: calls nndetailImageJpeg_jcopy_sample_rows to move the next row group... | C |
| `0x7004c26040` | second prep-controller strip path: copies rows with jcopy_sample_rows from the source described b... | C |
| `0x7004c262d0` | nndetailImageJpeg_jinit_downsampler: allocates the `0xa8`-byte downsampler and installs its methods | C |
| `0x7004c26530` | empty stub, 8 lines: only the 3 unreachable trap sites, no operations | I |
| `0x7004c26540` | downsampler row driver: repeats the downsample for the +`0x5c` components using the plane array at... | I |
| `0x7004c265f0` | downsampler full-size path: computes the row width from the counts at `x1 + 0x1c` and +`0x24` and cle... | I |
| `0x7004c26870` | downsampler edge path: pads the last rows with jcopy_sample_rows and then tails into memset for t... | C |
| `0x7004c26980` | reduced-size downsample path: multiplies the component counts at `x1 + 0x1c`/+`0x24` and clears the o... | I |
| `0x7004c26b10` | two-row downsample average: 179 ops over the block geometry from `x1 + 0x1c` and +`0x24`, with memset... | I |
| `0x7004c26e30` | h2v2 downsample kernel: 108 ops averaging rows sized by the `x1 + 0x1c`/+`0x24` products | I |
| `0x7004c27010` | h2v1 downsample kernel: 156 ops over the plane geometry from `x1 + 0x1c` and +`0x24`, with `x21` = `x10`... | I |
| `0x7004c272b0` | nndetailImageJpeg_jpeg_CreateDecompress: checks structsize `0x5a`, zeroes the object, runs jinit_me... | C |
| `0x7004c273c0` | decompress-side thunk, 8 lines: tail-calls nndetailImageJpeg_jpeg_destroy | C |
| `0x7004c273d0` | decompress-side thunk, 8 lines: tail-calls nndetailImageJpeg_jpeg_abort | C |
| `0x7004c273e0` | nndetailImageJpeg_jpeg_read_header: needs the `0xc8`/`0xc9` state, drives jpeg_consume_input until th... | C |
| `0x7004c274b0` | nndetailImageJpeg_jpeg_consume_input: dispatches on the state at +`0x24` through the jump table at... | C |
| `0x7004c27780` | nndetailImageJpeg_jpeg_input_complete: errors with `0x15` outside the `0xd3`..`0xdf` states and returns... | C |
| `0x7004c277e0` | nndetailImageJpeg_jpeg_has_multiple_scans: the same `0xd3`..`0xdd` state gate, returning the +`0x20` mu... | C |
| `0x7004c27840` | nndetailImageJpeg_jpeg_finish_decompress: checks the `0xcd`/`0xce` state and the +`0x58` flag, ends the... | C |
| `0x7004c27940` | nndetailImageJpeg_jpeg_start_decompress: accepts the `0xca`..`0xcc` states and installs the master de... | C |
| `0x7004c27b90` | nndetailImageJpeg_jpeg_read_scanlines: requires state `0xcd` and returns up to `x2` scanlines | C |
| `0x7004c27c90` | nndetailImageJpeg_jpeg_read_raw_data: requires state `0xce` and returns raw coefficient blocks size... | C |
| `0x7004c27dd0` | nndetailImageJpeg_jpeg_start_output: accepts states `0xcc` and `0xcf` and prepares the output pass fo... | C |
| `0x7004c27f70` | nndetailImageJpeg_jpeg_finish_output: checks the `0xcd`/`0xce` state and the +`0x58` flag, then moves t... | C |
| `0x7004c28040` | nndetailImageJpeg_jinit_arith_decoder: allocates the `0x158`-byte arithmetic decoder and stores it... | C |
| `0x7004c28160` | arithmetic decode of one block row: reads the decoder at +`0x270` and compares the +`0x21c` limit wit... | I |
| `0x7004c285e0` | 8-line trap stub: 3 `rt_udf` sites and no operations, unreachable | I |
| `0x7004c285f0` | arithmetic decoder MCU path: 287 ops over the +`0x270` decoder, fetching bytes through `f_7004c29c80` | I |
| `0x7004c28af0` | second arithmetic decoder MCU path: skipped when the pass count at +`0x174` is zero, else 262 ops a... | I |
| `0x7004c28f90` | arithmetic decoder byte fetch loop: gates on the decoder flag at +`0x270` + `0x4c` and calls `f_7004c2`... | I |
| `0x7004c29160` | arithmetic decoder restart handling: 175 ops of state reset around `f_7004c29c80` for the +`0x270` ob... | I |
| `0x7004c29450` | arithmetic decode of a whole scan: 471 ops pulling bytes through `f_7004c29c80` from the decoder at... | I |
| `0x7004c29c80` | refills the arithmetic decoder input buffer at +`0x270` + `0x20`, using the `0x8000`-byte threshold | I |
| `0x7004c29ea0` | nndetailImageJpeg_jpeg_stdio_src: allocates the `0x50`-byte stdio source at +`0x28` when absent and c... | C |
| `0x7004c29f50` | sets the saw-end-of-input flag at the stdio source, +`0x28` + `0x48`, to 1 | I |
| `0x7004c29f60` | stdio source fill_buffer: errors with `0x2b` after end-of-input (+`0x48`) and otherwise refills the t... | I |
| `0x7004c29ff0` | stdio source skip_input_data: clamps `x1` against the buffered byte count at +`0x28` + 0x8 and advanc... | I |
| `0x7004c2a060` | trap stub: 8 lines, 3 `rt_udf` sites, no operations | I |
| `0x7004c2a070` | nndetailImageJpeg_jpeg_mem_src: allocates the source struct at +`0x28` and points it at the `x1`/`x20`... | C |
| `0x7004c2a130` | trap stub, 8 lines: only the 3 unreachable `rt_udf` sites | I |
| `0x7004c2a140` | source resize hook: raises error `0x7b` through +0x0 + `0x28` and stores the new buffer pointer at +0x8 | I |
| `0x7004c2a1a0` | nndetailImageJpeg_jinit_d_coef_controller: allocates the `0xe0`-byte decompress coefficient control... | C |
| `0x7004c2a350` | coefficient controller reset: clears the block position at +`0x250` + `0x28` and sets its counter fro... | I |
| `0x7004c2a3b0` | decompress coefficient fill: uses the workspace at +`0x250` + `0x20` when the +`0x68` and +`0x13c` flags... | I |
| `0x7004c2a520` | decompress coefficient row loop: consumes rows according to the pass count at +`0x1c0` from the buf... | I |
| `0x7004c2a790` | coefficient block access: 109 ops over the +`0x250` workspace, indexing the per-component block arrays | I |
| `0x7004c2a990` | constant stub: 9 lines that just return 0 | I |
| `0x7004c2a9a0` | decompress coefficient buffer setup: 184 ops clearing and linking the +`0x250` workspace, starting... | I |
| `0x7004c2aca0` | decompress coefficient rebuild: 416 ops copying block rows with nndetailImageJpeg_jcopy_block_row... | C |
| `0x7004c2b310` | nndetailImageJpeg_jinit_color_deconverter: allocates the `0x38`-byte colour deconverter and install... | C |
| `0x7004c2ba10` | trap stub: 8 lines, 3 `rt_udf` sites, no operations kept in the body | I |
| `0x7004c2ba20` | small tail wrapper: passes `x1`'s row pointer, the count at +`0x88` and zero to nndetailImageJpeg_jco... | C |
| `0x7004c2ba40` | upsampling row loop: converts the +`0x88` samples using the table at +`0x288` + `0x30` | I |
| `0x7004c2bb70` | second upsample loop: the same +`0x288` + `0x30` table over the +`0x88` count, one output per iteration | I |
| `0x7004c2bc20` | 4-sample upsample loop over the +`0x88` count, unrolled by four with a mask-0x3 tail | I |
| `0x7004c2bd10` | guarded table walk: returns unless `x4` >= 1 and the count at `x0`+`0x88` is nonzero, then steps the ar... | I |
| `0x7004c2bdd0` | byte loop over the count at `x0`+`0x88` in steps of four (masks 0x3 and `0xfffffffc`), looping back to... | I |
| `0x7004c2bf00` | writes byte pairs one apart (ST8 at +0x0 and +0x2) over the count at `x0`+`0x88` masked with `0xfffffffe` | I |
| `0x7004c2c000` | guarded table walk saving `x19`/`x20`: needs `x4` >= 1 and `x0`+`0x88` != 0, then compares `x4` after loading... | I |
| `0x7004c2c0d0` | two-level guard (`x4` >= 1 and `x0`+`0x38` >= 1) then walks the count at `x0`+`0x88`, adding `x8` to `x18` each... | I |
| `0x7004c2c200` | libjpeg jinit_inverse_dct: allocates the `0x80`-byte IDCT controller through the memory manager at... | C |
| `0x7004c2c2f0` | large routine: bails out unless `LD32[x0+0x38]` >= 1, spills 14 registers, runs about 700 elided op... | I |
| `0x7004c2ce20` | libjpeg jinit_huff_decoder: allocates the `0x178`-byte Huffman decoder, stores it at `x0`+`0x270` and c... | C |
| `0x7004c2cf20` | Huffman decoder driver: loads the decoder at `x0`+`0x270`, compares +`0x13c` with +`0x21c`, calls f_7004c... | I |
| `0x7004c2d530` | moves the decoder's leftover bit count (+`0x20`) into the marker reader's byte counter (+`0x24`) and... | I |
| `0x7004c2d560` | decodes through the Huffman decoder at `x0`+`0x270` using fields +`0x228` and +`0x174`; one call each to... | I |
| `0x7004c2d820` | bit accumulator path: tests +`0x174`, shifts by `x22`, complements the mask and adds it back into `x8`;... | I |
| `0x7004c2db30` | tests the +`0x174` flag, then +`0x40` of the decoder at `x0`+`0x270`, and clears +`0x3c` when LD32[`x19`+`0x23`... | I |
| `0x7004c2dcd0` | 399-line decode path over the decoder at `x0`+`0x270`: tests +`0x174` and calls `f_7004c2fe60`/`f_7004c2ff`... | I |
| `0x7004c2e250` | builds a Huffman decoding table: memsets the `0x101`-entry array and fills it from nndetailImageJpe... | C |
| `0x7004c2f400` | decoder path: tests `x0`+`0x174`, calls `f_7004c2fe60`/`f_7004c2fff0`, stores `ST32[x13+0x10]` = `x8` and ret... | I |
| `0x7004c2f930` | decoder path: tests `x0`+`0x174`, calls `f_7004c2fe60`/`f_7004c2fff0`, and the exit at L_7004c2fe50 retur... | I |
| `0x7004c2fe60` | shared helper: takes `x0`+`0x20` and the pair at `x0`+0x0, mirrors `x2`/`x3` into `x21`/`x23` and returns `x0`; s... | I |
| `0x7004c2fff0` | clamps `x4` against `x2` (leaves when `x2` >= `x4`) and otherwise calls `f_7004c2fe60` with `x3` = `x21` | I |
| `0x7004c30170` | libjpeg jpeg_core_output_dimensions: multiplies the count at +`0x22c` by the width at +`0x44` and cla... | C |
| `0x7004c30580` | libjpeg jinit_input_controller: allocates `0x30` bytes, stores the result at `x0`+`0x260` and initialis... | C |
| `0x7004c305f0` | input-controller pass: reads the controller at `x0`+`0x260` (counter at +`0x24`), sets `x20` = 2 and call... | I |
| `0x7004c30c20` | resets the input controller: stores `x9` at +0x0, zeroes +`0x20`, sets +`0x28` = 1, calls the hook at [... | I |
| `0x7004c30c80` | decode pass for one component: when `LD32[x0+0x1c0]` != 1 it works over the array at `x0`+`0x1c8`, copy... | I |
| `0x7004c30fa0` | thunk: calls through [+`0x270`]+`0x10`, then writes the returned `x9` into the input controller's +0x0... | I |
| `0x7004c30fe0` | libjpeg jinit_d_main_controller: allocates the `0x90`-byte main controller with `x1` = 1 and installs it | C |
| `0x7004c311d0` | main-controller entry keyed on mode `x1` (0, 1, 2): sets the row group at +0x8 and copies LD32[+0x6... | I |
| `0x7004c31520` | row-group pass through the main controller at `x0`+`0x248`, keyed on `LD32[+0x68]` and taking the row c... | I |
| `0x7004c31970` | compares the main controller's two row counters (+`0x60` against +`0x64`) and re-links the row pointe... | I |
| `0x7004c31a20` | tail-thunk: jumps to the pointer at [+`0x258`]+0x8 with `x1`, `x2` and `x3` all zero and returns its result | I |
| `0x7004c31a50` | libjpeg jpeg_resync_to_restart: reads markers with `f_7004c31bf0` to find an RSTn, using the `0x7c` c... | C |
| `0x7004c31bf0` | scans the source buffer at [`x0`+`0x28`] byte by byte (`LD8[x21]`) for a marker and advances the pointe... | I |
| `0x7004c31d20` | libjpeg jinit_marker_reader: allocates `0x108` bytes, stores it at `x0`+`0x268` and clears +`0xb8`, +`0x24`... | C |
| `0x7004c31df0` | clears decode state: `x0`+`0x130`, +`0xac` and +`0x23c` plus the marker reader's +`0x18`, +`0x24` and +`0xf8` (... | I |
| `0x7004c31e10` | reads marker segments: allocates quant and Huffman tables, rebuilds them with `f_7004c34460` and is... | I |
| `0x7004c33b90` | tests whether the pending marker at +`0x23c` falls in the RSTn range (computed as `x1 + 0xd0`) and re... | I |
| `0x7004c33c50` | walks the source manager at [`x0`+`0x28`]: reads its pointer pair and the count at +0x8, skipping whe... | I |
| `0x7004c33d50` | marker skipper: scans the buffer at [`x0`+`0x28`], calls `f_7004c349a0` and writes the advanced pointer... | I |
| `0x7004c33fd0` | libjpeg jpeg_save_markers: sizes the marker buffer as min(chunk-`0x20`, `x2`), records the marker cod... | C |
| `0x7004c340c0` | marker pass over the source at [`x0`+`0x28`] and the saved-marker list at +`0xf8` of `x0`+`0x268`; calls f_... | I |
| `0x7004c34410` | libjpeg jpeg_set_marker_processor: stores the handler at +`0x28` for marker `0xfe`, or the code at +0... | C |
| `0x7004c34460` | reads one marker segment: stores the two header bytes at `x0`+`0x138` and `x0`+`0x13c`, then processes it... | I |
| `0x7004c349a0` | saves a marker payload: bounds-checks the length against 0xe, checks the leading `0x4a` byte, store... | I |
| `0x7004c34c40` | libjpeg jpeg_calc_output_dimensions: derives the output fields, calling jpeg_core_output_dimensio... | C |
| `0x7004c34e70` | returns 1 only when (`LD32[x0+0x3c]` / 4) == 7 and the field at +`0xe8` equals `x9`; returns 0 when +0x... | I |
| `0x7004c34f60` | libjpeg jpeg_new_colormap: requires colour space `0xcf`, then rebuilds through the master at `x0`+0x2... | C |
| `0x7004c35010` | libjpeg jinit_master_decompress: allocates `0x30` at `x0`+`0x240`, then calls the dimension, quantizer... | C |
| `0x7004c353e0` | clears +`0x10` of the master at `x0`+`0x240`, then runs the output-pass hooks reached through `x0`+`0x290`... | I |
| `0x7004c355d0` | optionally calls the hook at [+`0x290`]+`0x10` when `x0`+`0x6c` is set, then stores the result at +`0x18` o... | I |
| `0x7004c35610` | libjpeg jinit_merged_upsampler: allocates the `0x58`-byte merged upsampler with `x1` = 1 and stores i... | C |
| `0x7004c35870` | upsampler setup: clears +`0x48` and copies the colour space at `x0`+`0x8c` into +`0x50` of the upsampler... | I |
| `0x7004c35890` | merged upsampler row method: when +`0x48` is set it copies sample rows with jcopy_sample_rows into... | C |
| `0x7004c359a0` | colour-converts a row with the table at `x0`+`0x1b8`, writing two bytes into the upsampler block at +... | I |
| `0x7004c35b80` | calls the row method at [+`0x280`]+`0x18` with an output pointer `x4` + 8*count and stores the returned... | I |
| `0x7004c35bd0` | per-pixel conversion when `LD32[x0+0x88]` != 2, indexing with `ROR64`(`x2`,61) and writing bytes at +0x... | I |
| `0x7004c35cf0` | libjpeg jinit_d_post_controller: allocates the `0x30`-byte post controller and rounds its row count... | C |
| `0x7004c35dc0` | post-controller entry branching on mode `x1` (0, 2, 3) and ending by clearing the 8 bytes at [+`0x25`... | I |
| `0x7004c35f00` | computes `x6` minus `LD32[x5]` and stores it through `x19`, reading the two-word field at +`0x20` of [+0x... | I |
| `0x7004c35fa0` | pass keyed on `LD32[x24+0x28]`: skips to L_7004c35fe4 when zero, otherwise 51 ops run against the c... | I |
| `0x7004c360c0` | when `LD32[+0x28]` of the controller at `x0`+`0x258` is set, fetches `x0` = `LD64[x23+0x18]` and passes `x6`... | I |
| `0x7004c361b0` | libjpeg jinit_upsampler: allocates `0x100` bytes with `x1` = 1 and rounds the row widths with jround_up | C |
| `0x7004c363c0` | upsampler setup: copies `LD32[x0+0x1a4]` into +`0xb8` and `LD32[x0+0x8c]` into +`0xbc` of the upsampler a... | I |
| `0x7004c363e0` | upsampler per-row pass reading the max_v_samp_factor at `x0`+`0x1a4` and `x6`; 62 ops elided with 2 ind... | I |
| `0x7004c36530` | setter stub: its only operation stores zero through the pointer in `x3`; 16 bytes with two trap sites | I |
| `0x7004c36540` | setter stub: its only operation stores `x2` through the pointer in `x3`; 16 bytes with two trap sites | I |
| `0x7004c36550` | loops `LD32[x0+0x1a4]` times over the row array `x9` = `LD64[x3+0x0]`, incrementing `x8` each pass | I |
| `0x7004c365c0` | copies `LD32[x0+0x1a4]` sample rows with jcopy_sample_rows from the row array at `x3`, counting down... | C |
| `0x7004c36680` | copies rows with jcopy_sample_rows and memsets the rest, then loops forever on itself at L_7004c3... | C |
| `0x7004c36870` | libjpeg jpeg_std_error: fills the error manager, clearing +`0x7c`/+`0x28`/+`0x98` and setting the table... | C |
| `0x7004c368d0` | error exit: calls the hook at [[`x0`]+`0x10`], then jpeg_destroy and nndetailDiagAbortNoMessageImpl | C |
| `0x7004c36900` | picks an error message: rejects negative codes and compares `x1` with the count at +`0x7c`, taking th... | I |
| `0x7004c36970` | zeroes seven stack slots and calls nnImageDetailJpeg_Println to emit the message | C |
| `0x7004c369e0` | tests the error code at +`0x28` against 1 and the limit at +`0x90`, then formats the text with nnImag... | C |
| `0x7004c36ad0` | clears the error manager: stores zero at +`0x80` and zeroes the current message code at +`0x28` | I |
| `0x7004c36af0` | libjpeg jpeg_fdct_float: float forward DCT with constants `0x3f350000`, `0x3ec30000` and `0x3f0a0000`,... | C |
| `0x7004c36d40` | libjpeg jpeg_fdct_ifast: integer forward DCT using the constants `0xb5`, `0x62`, `0x8b` and `0x14e`, stor... | C |
| `0x7004c36f40` | libjpeg jpeg_fdct_islow: slow integer forward DCT over the block at `x2`, rounding with the `0x7ffff`... | C |
| `0x7004c37220` | libjpeg jpeg_fdct_7x7: 7x7 forward DCT with the constant `0x1d76` and the `0x7ffffff0000` bias | C |
| `0x7004c37510` | libjpeg jpeg_fdct_6x6: zeroes the output words at `x0`+`0x90`..+`0xf0`, then runs the 6x6 integer DCT s... | C |
| `0x7004c379f0` | libjpeg jpeg_fdct_5x5: zeroes +`0x90`..+`0xf0` of `x0` and stores the 5x5 integer results at +`0x68` and... | C |
| `0x7004c37ff0` | libjpeg jpeg_fdct_4x4: zeroes +`0x90`..+`0xf0`, runs the 4x4 DCT over `x2` and stores at +`0x28` and +`0x6c` | C |
| `0x7004c38340` | libjpeg jpeg_fdct_3x3: constants `0x16a1`, `0x100` and `0x2731`, zeroing the block and storing the resu... | C |
| `0x7004c38530` | libjpeg jpeg_fdct_2x2: clears the block at +`0x90`..+`0xf0` and stores the two integer results at +0x... | C |
| `0x7004c385d0` | libjpeg jpeg_fdct_1x1: clears the block and writes the single scaled coefficient at `x0`+0x0 | C |
| `0x7004c38630` | libjpeg jpeg_fdct_9x9: 9x9 integer forward DCT with the constants `0x16a1` and `0x2a87` | C |
| `0x7004c38940` | libjpeg jpeg_fdct_10x10: 10x10 forward DCT using the `0xfffffff0000` bias held in `x14` | C |
| `0x7004c38ce0` | libjpeg jpeg_fdct_11x11: 11x11 forward DCT loading the `0xfffffff0000` bias into both `x9` and `x10` | C |
| `0x7004c391b0` | libjpeg jpeg_fdct_12x12: 12x12 forward DCT with the `0x1fffffff0000` bias | C |
| `0x7004c395d0` | libjpeg jpeg_fdct_13x13: 13x13 forward DCT that spills `x0` and `x1` into `sp`+`0x10` first | C |
| `0x7004c39b40` | libjpeg jpeg_fdct_14x14: 14x14 forward DCT with the `0x1fffffff0000` bias and a zeroed `sp`+`0x18` slot | C |
| `0x7004c3a020` | libjpeg jpeg_fdct_15x15: 15x15 forward DCT with the `0x1fffffff0000` bias in `x9` | C |
| `0x7004c3a540` | libjpeg jpeg_fdct_16x16: 16x16 forward DCT taking the block pointer `x2` into `x17` | C |
| `0x7004c3aaf0` | libjpeg jpeg_fdct_16x8: 16x8 forward DCT over the block pointer `x2`, saved at `sp`+0x8 | C |
| `0x7004c3af00` | libjpeg jpeg_fdct_14x7: 14x7 forward DCT with three `0x7ffffff0000` bias registers (`x9`, `x10`, `x20`) | C |
| `0x7004c3b2a0` | libjpeg jpeg_fdct_12x6: 12x6 forward DCT with the `0x7ffffff0000` bias on `x9` | C |
| `0x7004c3b580` | libjpeg jpeg_fdct_10x5: 10x5 forward DCT with two `0x7ffffff0000` bias registers in `x11` and `x15` | C |
| `0x7004c3b810` | libjpeg jpeg_fdct_8x4: zeroes the block, uses constant `0x300b` and stores results at +`0x38` and +`0x78` | C |
| `0x7004c3bf50` | libjpeg jpeg_fdct_6x3: clears the block at +`0x90`..+`0xf0` and stores the last computed row at +`0x50` | C |
| `0x7004c3c2e0` | libjpeg jpeg_fdct_4x2: clears the block and stores the two integer results at +0x8 and +`0x28` | C |
| `0x7004c3c410` | libjpeg jpeg_fdct_2x1: clears the block and writes the two DC terms as one 64-bit store at +0x0 | C |
| `0x7004c3c480` | libjpeg jpeg_fdct_8x16: 8x16 forward DCT with the `0x7ffffff0000` bias in `x12` | C |
| `0x7004c3c920` | libjpeg jpeg_fdct_7x14: 7x14 forward DCT with the `0x7ffffff0000` bias in `x14` | C |
| `0x7004c3cd70` | libjpeg jpeg_fdct_6x12: 6x12 forward DCT with the constant `0x2731` in `x10` | C |
| `0x7004c3d0e0` | libjpeg jpeg_fdct_5x10: 5x10 forward DCT with the `0x7ffffff0000` bias in `x14` | C |
| `0x7004c3d400` | libjpeg jpeg_fdct_4x8: clears `x0`+`0xf0` then runs the 4x8 integer DCT over the block at `x2` | C |
| `0x7004c3d8f0` | libjpeg jpeg_fdct_3x6: clears the block, uses `0x200` and `0x2731`, and stores the last value at +`0xa8` | C |
| `0x7004c3dcf0` | libjpeg jpeg_fdct_2x4: clears the block at +`0x90`..+`0xf0` and stores the result pair at +`0x60` | C |
| `0x7004c3de50` | libjpeg jpeg_fdct_1x2: clears the block and writes the two scaled coefficients at +0x0 and +`0x20` | C |
| `0x7004c3dec0` | libjpeg jpeg_idct_float: float inverse DCT reading the quant table at [`x1`+`0x58`] and the range tab... | C |
| `0x7004c3e290` | libjpeg jpeg_idct_ifast: integer inverse DCT reading the quant table at [`x1`+`0x58`] and writing byt... | C |
| `0x7004c3e690` | libjpeg jpeg_idct_islow: slow integer inverse DCT using the sample-range table at `x0`+`0x1b8` | C |
| `0x7004c3eb40` | libjpeg jpeg_idct_7x7: 7x7 inverse DCT using the constant `0xa12` and the range table at `x0`+`0x1b8` | C |
| `0x7004c3eea0` | libjpeg jpeg_idct_6x6: 6x6 inverse DCT with constants `0x400`, `0x16a1` and `0x2731` and the table at x... | C |
| `0x7004c3f0d0` | libjpeg jpeg_idct_5x5: 5x5 inverse DCT writing four component bytes per block (ST8 at +0x2 and +0x3) | C |
| `0x7004c3f750` | libjpeg jpeg_idct_4x4: 4x4 inverse DCT reading `LD16[x2]` and the quant table at [`x1`+`0x58`], writing... | C |
| `0x7004c3fad0` | libjpeg jpeg_idct_3x3: 3x3 inverse DCT with the `0xd2be` constant and the range table at `x0`+`0x1b8` m... | C |
| `0x7004c3fcb0` | libjpeg jpeg_idct_2x2: 2x2 inverse DCT with the `0x1004` bias, writing two bytes at the block pointer | C |
| `0x7004c3fd50` | libjpeg jpeg_idct_1x1: single-coefficient inverse DCT writing one byte to [`x3`]+`x4` via the table a... | C |
| `0x7004c3fd90` | libjpeg jpeg_idct_9x9: 9x9 inverse DCT that memsets a `0x120`-byte stack workspace first | C |

</details>
<details>
<summary><code>0x7004c40000</code> – <code>0x7004c7ffff</code> · 706 functions</summary>

| Address | Role | Tag |
|---|---|---|
| `0x7004c40130` | libjpeg jpeg_idct_10x10: 10x10 inverse DCT with a `0x140`-byte memset workspace on the stack | C |
| `0x7004c40500` | libjpeg jpeg_idct_11x11: 11x11 inverse DCT with a `0x160`-byte memset workspace | C |
| `0x7004c409b0` | libjpeg jpeg_idct_12x12: 12x12 inverse DCT spilling `x2` and `x3` to `sp`+`0x18` and memsetting its works... | C |
| `0x7004c40e30` | libjpeg jpeg_idct_13x13: 13x13 inverse DCT with a `0x1a0`-byte memset workspace | C |
| `0x7004c413b0` | libjpeg jpeg_idct_14x14: 14x14 inverse DCT saving `x2` at `sp`+`0x20` and memsetting its workspace | C |
| `0x7004c418d0` | libjpeg jpeg_idct_15x15: 15x15 inverse DCT saving `x2` at `sp`+`0x20` and memsetting its workspace | C |
| `0x7004c41e50` | libjpeg jpeg_idct_16x16: 16x16 inverse DCT saving `x2` at `sp`+`0x28` and memsetting its workspace | C |
| `0x7004c42490` | libjpeg jpeg_idct_16x8: 16x8 inverse DCT using the range table at `x0`+`0x1b8` and the block base `x2`... | C |
| `0x7004c42a10` | libjpeg jpeg_idct_14x7: 14x7 inverse DCT over the table at `x0`+`0x1b8`, saving `x3` at `sp`+`0x18` | C |
| `0x7004c42e40` | libjpeg jpeg_idct_12x6: 12x6 inverse DCT reading the quant table at [`x1`+`0x58`] and the range table... | C |
| `0x7004c431a0` | libjpeg jpeg_idct_10x5: 10x5 inverse DCT using the range table at `x0`+`0x1b8` and the `0x7ffffff0000`... | C |
| `0x7004c43490` | libjpeg jpeg_idct_8x4: 8x4 inverse DCT with constants `0x1151` and `0x400` and the quant table at [`x1`... | C |
| `0x7004c439a0` | libjpeg jpeg_idct_6x3: 6x3 inverse DCT reading [`x1`+`0x58`] and writing four component bytes at +0x2... | C |
| `0x7004c43da0` | libjpeg jpeg_idct_4x2: 4x2 inverse DCT with constants `0x1151` and `0x187e`, writing through the tabl... | C |
| `0x7004c43f10` | libjpeg jpeg_idct_2x1: 2x1 inverse DCT writing two bytes at [`x3`]+`x4` through the +`0x1b8` table | C |
| `0x7004c43f60` | libjpeg jpeg_idct_8x16: 8x16 inverse DCT saving `x2` at `sp`+`0x28` and memsetting its workspace | C |
| `0x7004c44430` | libjpeg jpeg_idct_7x14: 7x14 inverse DCT with a `0x188`-byte memset workspace | C |
| `0x7004c44840` | libjpeg jpeg_idct_6x12: 6x12 inverse DCT with a `0x120`-byte memset workspace | C |
| `0x7004c44ba0` | libjpeg jpeg_idct_5x10: 5x10 inverse DCT using the range table at `x0`+`0x1b8` | C |
| `0x7004c44eb0` | libjpeg jpeg_idct_4x8: 4x8 inverse DCT writing bytes at +0x1 and +0x2 around the block base `x2` +... | C |
| `0x7004c45510` | libjpeg jpeg_idct_3x6: 3x6 inverse DCT with constant `0xbb6` and 16-bit coefficients loaded from `x2` | C |
| `0x7004c45920` | libjpeg jpeg_idct_2x4: 2x4 inverse DCT with constants `0x1151` and `0x187e` over 16-bit coefficients... | C |
| `0x7004c45ab0` | libjpeg jpeg_idct_1x2: 1x2 inverse DCT writing one byte through `x3`+0x0 and one through `x3`+0x8 | C |
| `0x7004c45b10` | libjpeg jinit_1pass_quantizer: allocates the `0x98`-byte quantizer and then builds the colour map t... | C |
| `0x7004c460b0` | quantizer pass: takes the table at `x0`+`0x290`, stores its +`0x20` at `x0`+`0xa0` and a rounded quotient a... | I |
| `0x7004c464c0` | empty function, 8 lines: no operations at all, only three unreachable trap sites in its 16 bytes | I |
| `0x7004c464d0` | error thunk: sets the message code at +`0x28` to `0x2f` and tail-calls the hook at [[`x0`]+0x0] | I |
| `0x7004c464f0` | colour-map builder: divides the `0x2fe` and `0x100` counts by the components at `x0`+`0x70` and the table... | I |
| `0x7004c46720` | maps `x3` rows through the table at `x0`+`0x290`, using the count at `x0`+`0x88` and advancing the output i... | I |
| `0x7004c46820` | memsets and fills the colour map for `x3` rows using the component count at `x0`+`0x88` and the field a... | I |
| `0x7004c46a10` | writes the row offsets into the block at `x0`+`0x290` (base +`0x30`) and stores the count at +`0x4c` | I |
| `0x7004c46b30` | memsets the quantizer tables and walks `x3` rows with the scratch block at `x0`+`0x290`; 149 ops elided | I |
| `0x7004c46db0` | memsets and remaps `x3` rows of the colour table through the block at `x0`+`0x290`; 203 ops elided | I |
| `0x7004c47130` | libjpeg jinit_2pass_quantizer: allocates `0x58` bytes, then ends by tail-calling `f_7004c47a50` after... | C |
| `0x7004c476b0` | 2-pass quantizer pass: sets the mode at `x19`+`0x70` to 2, clears +`0x48` of the state at `x0`+`0x290`, mem... | I |
| `0x7004c47a40` | setter: stores 1 into +`0x38` of the 2-pass quantizer state at `x0`+`0x290` | I |
| `0x7004c47a50` | allocates the `0x7fc`-byte histogram block through the memory manager and splits it at `x0`+`0x3fc`; tw... | I |
| `0x7004c47d20` | histogram builder: walks the rows counted at `x0`+`0x88` and accumulates 16-bit counters at `x15`+`x17` t... | I |
| `0x7004c47e50` | analysis pass: reads the state at `x0`+`0x290` (+`0x20` table), calls `f_7004c48820` and runs 347 elided ops | I |
| `0x7004c483e0` | colour-map step: guards `x3` >= 1, saves `x1`/`x2` at `sp`+`0x28` and calls `f_7004c48ca0`; 186 ops elided | I |
| `0x7004c48720` | thin wrapper: when `x3` >= 1 it stores `x2` at `sp`+0x8 and calls `f_7004c48ca0`, otherwise it returns im... | I |
| `0x7004c48810` | empty function, 8 lines: no operations, only three unreachable trap sites in its 16 bytes | I |
| `0x7004c48820` | compares two vertex lists: reads the three 32-bit fields at `x1` and writes the winning pointer to... | I |
| `0x7004c48ca0` | colour-map computation: memsets and indexes the state at `x0`+`0x290` using ROR32(`x1`,2), with 855 eli... | I |
| `0x7004c49940` | libjpeg jdiv_round_up: returns (`x0` + `x1` - 1) / `x1` as a signed 64-bit divide | C |
| `0x7004c49950` | libjpeg jround_up: rounds `x0` up to the next multiple of `x1` | C |
| `0x7004c49970` | libjpeg jcopy_sample_rows: copies `x4` rows by calling memcpy once per row, stepping the source by... | C |
| `0x7004c49a20` | memcpy entry: clears the low 7 bits of `x2` with `ROR64` and mask `0x7fffffff80`, then tail-calls memcpy | C |
| `0x7004c49a40` | libjpeg jpeg_stdio_dest: allocates the `0x38`-byte destination when `x0`+`0x28` is null and installs th... | C |
| `0x7004c49ab0` | allocates the `0x1000`-byte standard output buffer and stores it with its size in the destination a... | I |
| `0x7004c49af0` | flush: sets the error code `0x26`, calls the output hook and stores the returned pointer pair throu... | I |
| `0x7004c49b40` | checks the buffer size at [+`0x28`]+0x8 against `0x1000` and raises error `0x26` through the error pointer | I |
| `0x7004c49b70` | libjpeg jpeg_mem_dest: grows the block at +`0x28` of `x21`, stores the buffer pair at +`0x10` and links... | C |
| `0x7004c49c70` | empty function, 8 lines: trap-only body of 16 bytes with no operations | I |
| `0x7004c49c80` | output error path: sets code `0x38` and `0x15` in the error manager, calls the hook and returns 1 | I |
| `0x7004c49cc0` | writes the final buffer pointer and byte count through the caller pointers at +`0x28` and +`0x30` | I |
| `0x7004c49cf0` | libjpeg jinit_memory_mgr: calls jpeg_mem_init, allocates the `0xa8`-byte manager with jpeg_get_smal... | C |
| `0x7004c49df0` | pool allocator: allocates through jpeg_get_small after the size passes the `0x3b9a0000` float limit... | C |
| `0x7004c49fd0` | large-block allocator: compares `x2` against the `0x3b9a0000` float limit and allocates the chunk wit... | C |
| `0x7004c4a110` | row-array allocator: gets the control block from `f_7004c49df0` and each row through the jpeg_get_l... | C |
| `0x7004c4a390` | second row-array allocator: control block from `f_7004c49df0`, rows through jpeg_get_large, with `x2`... | C |
| `0x7004c4a650` | installs the block from `f_7004c49df0` at +`0x88` of the memory manager, passing `x1`/`x2` and `x3`/`x4` through | I |
| `0x7004c4a700` | installs the second block from `f_7004c49df0` at +`0x90` of the memory manager, with the same argumen... | I |
| `0x7004c4a7b0` | virtual-array realisation: checks the pool at +`0x88` and falls back to jpeg_open_backing_store whe... | C |
| `0x7004c4a9b0` | array access: memsets and maps the row range `x2`..`x3`+`x2` through the memory manager at `x0`+`0x290`, wi... | I |
| `0x7004c4ad00` | second array access routine: memsets and maps the range `x2`..`x3`+`x2` and jumps to L_7004c4b00c at th... | I |
| `0x7004c4b060` | free_pool: releases the large and small pools of the manager at `x0`+0x8 with jpeg_free_large and j... | C |
| `0x7004c4b1d0` | memory-manager self-destruct: frees both pools via `f_7004c4b060`, frees the `0xa8`-byte manager and... | C |
| `0x7004c4b220` | nnImageDetailJpeg_FormatString: varargs prologue that spills `x3`-`x7` and v0-v7 to the stack and ret... | C |
| `0x7004c4b250` | empty function, 8 lines: nnImageDetailJpeg_Println has no operations at all, only three trap sites | C |
| `0x7004c4b260` | error handler: adjusts the message code at +`0x28` by `0x18` and compares it with `0x30`, then calls jp... | C |
| `0x7004c4b320` | error path: stores `x1` through [`x0`+`0x18`]+`0x140`, destroys the jpeg object and longjmps with 1 | C |
| `0x7004c4b350` | bounds-checks a marker index (`x3` low half minus 0xe against `0xffe9`) and then copies the two-byte... | I |
| `0x7004c4b470` | getter: returns the big-endian 16-bit value at `x0` as a byte-swapped load | I |
| `0x7004c4b480` | tag dispatch: compares the 16-bit tag in `x1` against 8, reads `LD16[x2+0x8]` and starts by returning 0 | I |
| `0x7004c4b580` | directory-entry walker: selects on the 16-bit tag in `x1` and falls through to `nn::detail::Unexpect`... | C |
| `0x7004c4b800` | byte-order handler: accepts `0x4949` or `0x4d4d`, storing it at +`0x18`/+`0x28` and the offset at +0x8, e... | C |
| `0x7004c4b8a0` | calls the handler at [`x2`+`0x18`] with the tag, then a second handler with `0x2a`, then tail-calls wit... | I |
| `0x7004c4b8f0` | entry bounds check: index times 12 plus 6 against `0xfff7`, otherwise `nn::detail::UnexpectedDefault`... | C |
| `0x7004c4b9c0` | directory walk: reads the two 16-bit counts at `x3`, iterates entries with 15 indirect calls and ta... | I |
| `0x7004c4be60` | getter: returns the 16-bit value at `x0`; called once by `f_7004c4b9c0` | I |
| `0x7004c4be70` | getter: returns the 32-bit word at +0x0; body is one load and a return | I |
| `0x7004c4be80` | setter: stores the low 16 bits of `x1` at +0x0 | I |
| `0x7004c4be90` | setter: stores the 32-bit `x1` at +0x0 | I |
| `0x7004c4bea0` | big-endian getter: loads the 32-bit field at +0x0 and byte-swaps it | I |
| `0x7004c4beb0` | big-endian setter: byte-swaps `x1` and stores the low 16 bits at +0x0 | I |
| `0x7004c4bec0` | big-endian setter: byte-swaps `x1` and stores the full 32-bit word at +0x0 | I |
| `0x7004c4bed0` | `nn::image::detail:` reads the 16-bit big-endian marker at +0x0 and returns it unless it is `0xffd8`... | C |
| `0x7004c4bef0` | `nn::image::detail` JPEG segment walker: steps a `0xffd8`..`0xffd9` stream through `f_7004c4c6c0`/c8e0/ca... | C |
| `0x7004c4c6c0` | scans forward for the next JPEG marker in the segment buffer and stores the 8-byte header at `x0`,... | I |
| `0x7004c4c8e0` | parses one JPEG marker into a stack header via `f_7004c4d210` and returns 0xb from its error arm | I |
| `0x7004c4ca50` | decodes one frame component: reads `LD16[x0 + 0x0]` and calls `f_7004c4d210` for the segment header | I |
| `0x7004c4cde0` | JPEG stream setup: stores the size pair at +`0x78`, tests the byte at +0xa and rounds with jdiv_rou... | C |
| `0x7004c4d070` | `nn::image::detail` component init: fills +0x6/+0x8/+0xa/+`0x60`, checks `x3` against 3 and tail-calls... | C |
| `0x7004c4d110` | `nn::image::detail:` parses the APP1 `0xffe1` segment with `f_7004c4c6c0` and goes on only when the mar... | C |
| `0x7004c4d1e0` | builds a `0xe1ff` marker header: zeroes +0x8, splits `x1`-2 into the +0x2/+0x3 bytes and writes `0x666`... | I |
| `0x7004c4d210` | SOS scan-header parser: calls `f_7004c4c6c0` for the `0xffda` marker, then fills the component and ta... | I |
| `0x7004c4d4f0` | `nn::image::detail` helper: tests `x3` against 2 and calls `f_7005230310` then `f_7005230340` on the chec... | C |
| `0x7004c4d5a0` | `nn::image::detail` helper keyed on `x2` == 2 that walks `f_7005230310`, `f_7005230320` and `f_7005230340` | C |
| `0x7004c4d6a0` | nndetailImageJpeg_jpeg_get_small: dispatches through the allocator vtable at [+`0x18`] slot +`0x10` f... | C |
| `0x7004c4d6c0` | nndetailImageJpeg_jpeg_free_small: returns its `0x10`-byte block through the vtable slot +`0x18` at [... | C |
| `0x7004c4d6e0` | nndetailImageJpeg_jpeg_get_large: the get_small dispatch, asking slot +`0x10` for a `0x10`-byte block | C |
| `0x7004c4d700` | nndetailImageJpeg_jpeg_free_large: frees through the vtable slot +`0x18` with the `0x10`-byte length | C |
| `0x7004c4d720` | jpeg_mem_available: returns the pool size at [+0x8]+`0x58` minus `x3`, or `x2` when the pool size is zero | C |
| `0x7004c4d740` | thin thunk: tail-calls `f_7005230280`, the `nn::image::detail` body | C |
| `0x7004c4d750` | jpeg_mem_init: returns 0 and reserves no memory pool | C |
| `0x7004c4d760` | empty function, 5 lines and 4 bytes: no operations (jpeg_mem_term) | C |
| `0x7004c4d764` | `nn::image::JpegDecoder` constructor: vtable from [+`0xca0`]+`0x10` into +0x0, `x1` at +0x8, zero state a... | C |
| `0x7004c4d78c` | empty function, 5 lines and 4 bytes: no operations, returns immediately | C |
| `0x7004c4d790` | `nn::image::JpegDecoder` destructor: calls `f_7005230380` then tail-calls operator delete | C |
| `0x7004c4d7b4` | JpegDecoder: stores the 16-byte buffer range `x1`/`x2` at +`0x18` and sets the state word at +`0x10` to 1 | C |
| `0x7004c4d7c4` | JpegDecoder: stores the decode size at +`0x28` and recomputes +`0x10` from whether the +`0x18` buffer i... | C |
| `0x7004c4d7dc` | JpegDecoder: accepts a pixel format when (`x1`/4) == 0xe and stores it at +`0x2c`, else calls Unexpec... | C |
| `0x7004c4d80c` | JpegDecoder decode step: with state above 0 calls `f_7005230370` on +`0x18`/+`0x28`, else reports via n... | C |
| `0x7004c4d898` | returns the 8-byte field at +`0x30`; 7-line body with a single load | I |
| `0x7004c4d8a0` | when the flag at +`0x38` is set, returns the +`0x40` pointer and writes the 16-bit +`0x48` count to *`x1`... | C |
| `0x7004c4d8c0` | JpegDecoder: with state above 1 tail-calls `f_7004c4d900` passing +0x8/+`0x18`/+`0x28`/+`0x30`, else trip... | I |
| `0x7004c4d900` | libjpeg decode entry: memsets j_decompress, installs jpeg_std_error, setjmp, then CreateDecompres... | C |
| `0x7004c4de74` | JpegDecoder retry path: when state exceeds 1 tail-calls `f_7004c4d900` with the decoder fields, els... | I |
| `0x7004c4dea8` | 4-byte thunk: tail-calls `f_7005230360` (`nn::image::detail`) with no other work | C |
| `0x7004c4deac` | `nn::image::JpegEncoder` constructor: vtable from [+`0xca8`]+`0x10`, zero state at +`0x10`, quality `0x64`... | C |
| `0x7004c4ded4` | empty function, 5 lines and 4 bytes: no operations; the only thing known is the `nn::image::JpegEn`... | C |
| `0x7004c4ded8` | `nn::image::JpegEncoder` destructor: calls `f_70052303a0` then tail-calls operator delete | C |
| `0x7004c4defc` | JpegEncoder: accepts the format when (`x2`/4) == 0xe, storing source +`0x18`, dims +`0x20`/+`0x24` and mo... | C |
| `0x7004c4df34` | JpegEncoder: writes the quality at +`0x30` and sets the +`0x10` state from the +`0x18` source pointer | C |
| `0x7004c4df4c` | JpegEncoder: writes `x1` at +`0x34` and refreshes the +`0x10` state from the +`0x18` source pointer | C |
| `0x7004c4df64` | JpegEncoder: starts the encode by setting the +`0x10` state to 2 and returning 0, else raises the d... | C |
| `0x7004c4df8c` | JpegEncoder encode driver: runs the ExifBuilder helpers, then `f_7004c4e0b0` to compress, requiring... | C |
| `0x7004c4e0b0` | libjpeg compress entry: memsets j_compress_struct, jpeg_std_error, setjmp, CreateCompress/mem_des... | C |
| `0x7004c4e95c` | returns the constant `0x2e8`, the EXIF block size used by `nn::image::ExifBuilder` | C |
| `0x7004c4e964` | `nn::image::ExifBuilder` constructor: buffer at +`0x10`, vtable from [+`0xcb0`]+`0x10`, zeroes +`0x2a0` thr... | C |
| `0x7004c4e9ac` | empty function, 5 lines and 4 bytes: no operations; the only thing known is the `nn::image::ExifBu`... | C |
| `0x7004c4e9b0` | `nn::image::ExifBuilder` destructor: calls `f_70052303d0` then tail-calls operator delete | C |
| `0x7004c4e9d4` | ExifBuilder: writes `x1` into the 16-bit EXIF field at +`0x2aa` of the buffer at +`0x10` and marks it d... | C |
| `0x7004c4e9e8` | ExifBuilder: writes a value at +`0x2a0` with its 16-bit companion at +`0x2a8` (`x2` unless `x1` is zero) | C |
| `0x7004c4ea08` | ExifBuilder: stores `x1` at +`0x2b0` of the EXIF buffer and sets the dirty word at +0x8 | C |
| `0x7004c4ea1c` | ExifBuilder: stores a value at +`0x2c0` with its 16-bit companion at +`0x2c8` and marks the builder d... | C |
| `0x7004c4ea3c` | ExifBuilder: stores `x1` at +`0x2d0` of the EXIF buffer and sets the dirty word at +0x8 | C |
| `0x7004c4ea50` | ExifBuilder: stores a value at +`0x2d8` with its 32-bit companion at +`0x2e4` and marks the builder d... | C |
| `0x7004c4ea70` | ExifBuilder: serialises the TIFF/EXIF block with magic `0x4d4d` and writes "Nintendo co., ltd" as t... | C |
| `0x7004c4ee70` | returns the 16-bit field at +`0x18`; 7-line body with a single load | I |
| `0x7004c4ee78` | ExifBuilder: with a built block (state above 1) copies the 4-byte `x3` value to +`0x2ca` and appends... | C |
| `0x7004c4ef54` | returns the constant `0xf0`, the ExifExtractor output size; 7 lines | C |
| `0x7004c4ef5c` | `nn::image::ExifExtractor` constructor: source at +`0x10`, state 0 at +0x8, vtable from [+`0xcb8`]+`0x10` | C |
| `0x7004c4ef78` | empty function, 5 lines and 4 bytes: no operations; the only thing known is the `nn::image::ExifEx`... | C |
| `0x7004c4ef7c` | `nn::image::ExifExtractor` destructor: calls `f_70052303e0` then tail-calls operator delete | C |
| `0x7004c4efa0` | ExifExtractor: stores the data pointer at +`0x18` and the 16-bit size at +`0x20`, then marks the stru... | C |
| `0x7004c4efb4` | ExifExtractor parse: with the +0x8 state set walks tags via `f_7005230290`/02a0/02b0, asserting wit... | C |
| `0x7004c4f220` | ExifExtractor: returns base+offset and the count for the EXIF tag at +`0x40`, or 0 when that count... | I |
| `0x7004c4f280` | ExifExtractor: the same tag lookup for the entry at +`0x4c`, returning base+offset and writing the... | I |
| `0x7004c4f2dc` | ExifExtractor: for the single-count tag at +`0x58` makes an indirect call on the +`0x5a` payload and... | I |
| `0x7004c4f350` | ExifExtractor: tag lookup for the entry at +`0x64`, returning base+offset and writing the count to *`x1` | I |
| `0x7004c4f3ac` | ExifExtractor: parses the 20-byte text tag at +`0x70` and writes its length `0x14` to *`x1` | I |
| `0x7004c4f47c` | ExifExtractor: returns the +`0x9c` tag's data pointer with its count stored to *`x1`, or 0 when absent | I |
| `0x7004c4f4a4` | ExifExtractor: resolves the rational tag pair at +`0xa8` and +`0xb4` through four indirect calls | I |
| `0x7004c4f574` | ExifExtractor: parses the `0x21`-byte text tag at +`0xc0` and writes its length `0x21` to *`x1` | I |
| `0x7004c4f6ac` | ExifExtractor: resolves the tag at +`0xd4` with its +`0xe0` sub-count using three indirect calls | I |
| `0x7004c4f790` | png_init_filter_functions_neon: installs the NEON row-filter pointers at +`0x4f0`/+`0x4f8`/+`0x500`/+0x... | C |
| `0x7004c4f7f0` | png_read_filter_row_up_neon: adds the previous row to the current row 16 bytes at a time over the... | C |
| `0x7004c4f820` | png_read_filter_row_sub3_neon: applies the PNG Sub filter to a 3-byte-pixel row using NEON byte s... | C |
| `0x7004c4f890` | png_read_filter_row_sub4_neon: Sub filter over 4-byte pixels, one 16-byte vector load per step | C |
| `0x7004c4f8d0` | png_read_filter_row_avg3_neon: Average filter over 3-byte pixels carrying the previous pixel vector | C |
| `0x7004c4f960` | png_read_filter_row_avg4_neon: Average filter over 4-byte pixels, 16 bytes per iteration | C |
| `0x7004c4f9b0` | png_read_filter_row_paeth3_neon: Paeth filter over 3-byte pixels; 79 middle ops elided | C |
| `0x7004c4fb20` | png_read_filter_row_paeth4_neon: Paeth filter over 4-byte pixels with two running vectors | C |
| `0x7004c4fc70` | png_riffle_palette_neon: permutes the palette entries loaded from +`0x2c0` and +`0x358` into the outp... | C |
| `0x7004c4fde0` | png_do_expand_palette_rgba8_neon: expands indexed rows to RGBA8 and decrements the remaining coun... | C |
| `0x7004c4fe90` | png_do_expand_palette_rgb8_neon: expands indexed rows to RGB8 and decrements the remaining count... | C |
| `0x7004c4ff90` | png_set_sig_bytes: stores the clamped byte count at +`0x2dd` and errors above 8 | C |
| `0x7004c4ffc0` | forwards to memcmp after clamping the length to 8 and offsetting `x1` by the signature base | C |
| `0x7004c50010` | forwards to png_malloc_warn with the byte count `x2`*`x1` computed first | C |
| `0x7004c50020` | 8-line tail-call thunk into png_free | C |
| `0x7004c50030` | png_reset_crc: calls nnutilZlib_crc32 with (0,0,0) and stores the seed at +`0x2bc` | C |
| `0x7004c50060` | png_calculate_crc: reads the flags at +`0x1a0` and +`0x28b` and folds the chunk bytes into crc32 only... | C |
| `0x7004c500f0` | png_user_version_check: compares the build-time libpng version against the running `"1.6.37"` and w... | C |
| `0x7004c502f0` | png_create_png_struct: mallocs and memsets the `0x138`-byte struct, sets the mem and error hooks, s... | C |
| `0x7004c50470` | png_create_info_struct: mallocs and zeroes the `0x168`-byte info struct, returning 0 on allocation... | C |
| `0x7004c504d0` | png_destroy_info_struct: clears `x1`+0x0, frees its data with mask `0xffff` and frees the `0x168` block | C |
| `0x7004c50540` | png_free_data: walks the info struct's chunk fields and frees the ones selected by the `x2` mask | C |
| `0x7004c509b0` | png_info_init_3: frees the caller's undersized info block, then mallocs and memsets a fresh `0x168`... | C |
| `0x7004c50a10` | png_data_freer: sets the freer mask at +`0x12c` for freer 1 or 2, else errors "Unknown freer parame... | C |
| `0x7004c50a60` | png_get_io_ptr: returns the I/O pointer at +`0x178`, or 0 when `x0` is null | C |
| `0x7004c50a70` | png_init_io: stores the I/O pointer `x1` at +`0x178` when `x0` is non-null | C |
| `0x7004c50a80` | 8-line tail-call thunk into png_save_uint_32 | C |
| `0x7004c50a90` | png_convert_to_rfc1123_buffer: formats the time struct with png_format_number and appends the zon... | C |
| `0x7004c50cb0` | png_convert_to_rfc1123: formats into the +`0x3fc` buffer and warns when the time value is invalid | C |
| `0x7004c50d10` | png_get_copyright: returns the copyright string at struct base +`0x849` | C |
| `0x7004c50d20` | png_get_libpng_ver: returns the version string at base +`0x8e6` | C |
| `0x7004c50d30` | png_get_header_ver: returns the same base +`0x8e6` version string | C |
| `0x7004c50d40` | png_get_header_version: returns the header version text at base +`0x675` | C |
| `0x7004c50d50` | png_build_grayscale_palette: for bit depths 1..8 writes the 2^depth grey ramp into `x1` | C |
| `0x7004c50db0` | png_handle_as_unknown: looks the 4-byte chunk name up in the user list at +`0x434`/+`0x438` and retur... | C |
| `0x7004c50e10` | png_chunk_unknown_handling: byte-swaps the chunk name and returns the matching byte from the +0x4... | C |
| `0x7004c50e80` | resets the zlib stream at +`0x1b0` by tail-calling nnutilZlib_inflateReset | C |
| `0x7004c50ea0` | png_access_version_number: returns the constant `0x298d` | C |
| `0x7004c50eb0` | png_zstream_error: maps a zlib code through the table at base+`0xe0` into the message at +`0x1e0` | C |
| `0x7004c50ef0` | png_colorspace_set_gamma: range-checks the gamma and reports out-of-range, duplicate or sRGB-mism... | C |
| `0x7004c51020` | png_colorspace_sync_info: copies colour-space words and valid bits into the info struct, freeing... | C |
| `0x7004c510f0` | png_colorspace_sync: copies the words at +`0x540`/+`0x548`/+`0x550` into the info struct at +`0x64`/+`0x6c` | C |
| `0x7004c511f0` | png_colorspace_set_chromaticities: checks the cHRM values through `f_7004c51370` and errors "invali... | C |
| `0x7004c51370` | colour-space checker shared by the chromaticities and end-points setters: validates the value pai... | I |
| `0x7004c51c70` | png_colorspace_set_endpoints: validates the RGB end points with `f_7004c51370`/`f_7004c55050`, errori... | C |
| `0x7004c52300` | png_colorspace_set_sRGB: installs sRGB, rejecting bad intents and duplicate sRGB information | C |
| `0x7004c52510` | colour-space chunk reporter: builds a profile-name plus message text with png_safecat and routes... | C |
| `0x7004c527a0` | compares two 32-bit colour-space value triples within the tolerance `x2` and returns 1 when they agree | I |
| `0x7004c528c0` | png_icc_check_length: rejects a profile below `0x83` bytes or above the application limit | C |
| `0x7004c52930` | png_icc_check_header: validates the ICC length, tag count, rendering intent and D50 illuminant, n... | C |
| `0x7004c52c30` | png_icc_check_tag_table: rejects tag offsets that are unaligned or lie outside the profile | C |
| `0x7004c52d30` | png_icc_set_sRGB: hashes the profile with adler32 and crc32 to recognise the known sRGB ones | C |
| `0x7004c52f10` | png_colorspace_set_ICC: rejects a profile under `0x83` bytes then runs the header, tag-table and sR... | C |
| `0x7004c52ff0` | png_colorspace_set_rgb_coefficients: derives the RGB-to-XYZ matrix from the cHRM values | C |
| `0x7004c53230` | png_muldiv: computes `x1`*`x2`/`x3` in double, stores the result at `x0` and returns 1, or 0 when `x3` is zero | C |
| `0x7004c532a0` | png_check_IHDR: validates the IHDR width, height, bit depth and colour type, erroring per field | C |
| `0x7004c53510` | png_check_fp_number: parses digits of the fixed-point string at `x1` into the value at `x3` and the f... | C |
| `0x7004c53640` | png_check_fp_string: runs the fixed-point parser over the whole string and returns the flag word | C |
| `0x7004c536b0` | png_ascii_from_fp: formats a double fixed-point value into `x1` using frexp and modf | C |
| `0x7004c53d30` | png_ascii_from_fixed: formats a signed fixed-point integer into the caller's buffer | C |
| `0x7004c53f20` | png_fixed: scales a double to 32-bit fixed point with an fp fma and rounding, calling png_fixed_e... | C |
| `0x7004c53f70` | png_muldiv_warn: the same scaling as png_muldiv but warns on overflow | C |
| `0x7004c53ff0` | png_reciprocal: returns the fixed-point 1/x, or 0 when the reciprocal would overflow | C |
| `0x7004c54040` | png_gamma_significant: returns 1 when the gamma differs from 1.0 by more than the `0x19000`/`0xa29` t... | C |
| `0x7004c54060` | png_reciprocal2: returns the fixed-point quotient of two gammas, 0 when either is zero | C |
| `0x7004c540d0` | png_gamma_8bit_correct: for values 1..`0xfd` returns pow-based gamma correction, else the input unc... | C |
| `0x7004c54140` | png_gamma_16bit_correct: the same pow-based correction for 16-bit samples 1..`0xfffd` | C |
| `0x7004c541b0` | png_gamma_correct: dispatches to the 8-bit or 16-bit correction using the bit depth at +`0x2d8` | C |
| `0x7004c54290` | png_destroy_gamma_table: frees the tables at +`0x318` and +`0x320` and clears the pointers | C |
| `0x7004c54400` | png_build_gamma_table: rebuilds the 8/16-bit gamma lookup tables with pow | C |
| `0x7004c54c90` | 16-bit gamma table builder: allocates with png_calloc and png_malloc and fills the tables with pow | C |
| `0x7004c54ef0` | png_set_option: sets or clears the option bit at +`0x3f8` for odd option numbers up to 0xb | C |
| `0x7004c54f40` | png_image_free: fcloses the image's file, frees the buffer and destroys the read or write info st... | C |
| `0x7004c55000` | png_image_error: copies the message into the +`0x24` buffer, sets the error bit and frees the image | C |
| `0x7004c55050` | computes the chromaticity third component from x and y and the scale factors, storing the result... | I |
| `0x7004c55360` | png_error: calls the error handler at +`0x150` through a dispatch, or the default printer `f_7004c553a0` | C |
| `0x7004c553a0` | default png error printer: fprintf "libpng error: %s", a newline, then png_longjmp(1) | C |
| `0x7004c55400` | png_safecat: appends `x3` to the buffer at `x0` under the limit `x2` and NUL-terminates | C |
| `0x7004c55470` | png_format_number: writes the number backwards into `x1` using the hex digit table | C |
| `0x7004c555c0` | png_warning: strips the internal prefix and prints "libpng warning: %s" with fprintf | C |
| `0x7004c55750` | png_warning_parameter: copies the string `x2` into the 32-byte parameter slot `x1` of the warning table | C |
| `0x7004c557b0` | png_warning_parameter_unsigned: formats an unsigned into a numbered parameter slot using the hex... | C |
| `0x7004c55950` | png_warning_parameter_signed: formats a signed value, taking its absolute value and keeping the sign | C |
| `0x7004c55b20` | png_formatted_warning: substitutes the parameter slots into the message and passes the result to... | C |
| `0x7004c55ce0` | png_benign_error: routes the text to a warning, an error or a chunk error from the flags at +`0x19`... | C |
| `0x7004c55db0` | png_chunk_warning: prefixes the text with the chunk name at +`0x288` and prints "libpng warning: %s" | C |
| `0x7004c55e60` | png_chunk_error: prefixes the text with the chunk name at +`0x288` and calls png_error | C |
| `0x7004c55ee0` | png_app_warning: flag bit 5 of +`0x1a2` downgrades to a warning, otherwise it raises png_error | C |
| `0x7004c55f00` | png_app_error: flag bit 6 of +`0x1a2` downgrades to a warning, otherwise it raises png_error | C |
| `0x7004c55f20` | chunk-name formatter: turns the 4-byte chunk name into printable text with a pre-set-level fallback | C |
| `0x7004c56180` | png_chunk_benign_error: flag bit 4 of +`0x1a2` warns about the chunk, else raises png_chunk_error | C |
| `0x7004c56210` | png_chunk_report: picks a warning, an error or a chunk error from the flags at +`0x19d` and +`0x1a0` | C |
| `0x7004c562f0` | png_fixed_error: builds a fixed-point overflow message naming the caller and raises png_error | C |
| `0x7004c563d0` | png_set_longjmp_fn: allocates or reuses the jmp_buf at +`0x140`, warning when the size changed | C |
| `0x7004c564b0` | png_free_jmpbuf: frees the jmp_buf at +`0x140` and clears the stored callback | C |
| `0x7004c56550` | png_longjmp: jumps through the pointer at +`0x138` with the buffer at +`0x140`, aborting when either... | C |
| `0x7004c56580` | png_set_error_fn: stores the warning hook at +`0x150`, its pointer at +`0x160` and the error pointer... | C |
| `0x7004c56590` | png_get_error_ptr: returns the error pointer at +`0x160`, 0 when `x0` is null | C |
| `0x7004c565a0` | png_safe_error: formats the text into the +`0x24` buffer of the jmp_buf and longjmps, aborting with... | C |
| `0x7004c56690` | png_safe_warning: appends the warning text to the +`0x24` buffer and sets the warning bit in +`0x20` | C |
| `0x7004c56710` | png_safe_execute: installs a jmp_buf, runs the callback under setjmp and frees the image on a lon... | C |
| `0x7004c567f0` | png_get_valid: returns the info struct's valid bits at +0x8 masked with `x2` | C |
| `0x7004c56810` | png_get_rowbytes: returns the row size at +`0x10` of the info struct | C |
| `0x7004c56830` | png_get_rows: returns the row-pointer array at +`0x160` | C |
| `0x7004c56850` | png_get_image_width: returns the 32-bit width at +0x0 | C |
| `0x7004c56870` | png_get_image_height: returns the 32-bit height at +0x4 | C |
| `0x7004c56890` | png_get_bit_depth: returns the byte at +`0x24` | C |
| `0x7004c568b0` | png_get_color_type: returns the byte at +`0x25` | C |
| `0x7004c568d0` | png_get_filter_type: returns the byte at +`0x27` | C |
| `0x7004c568f0` | png_get_interlace_type: returns the byte at +`0x28` | C |
| `0x7004c56910` | png_get_compression_type: returns the byte at +`0x26` | C |
| `0x7004c56930` | png_get_x_pixels_per_meter: with valid bit 7 and unit 1 set returns +`0xe0`, else 0 | C |
| `0x7004c56970` | png_get_y_pixels_per_meter: with valid bit 7 and unit 1 set returns +`0xe4`, else 0 | C |
| `0x7004c569b0` | png_get_pixels_per_meter: returns +`0xe0` only when the x and y resolutions are equal | C |
| `0x7004c569e0` | png_get_pixel_aspect_ratio: divides +`0xe0` by +`0xe4` as floats, 0.0 without the pHYs unit | C |
| `0x7004c56a10` | png_get_pixel_aspect_ratio_fixed: the same ratio in fixed point through png_muldiv | C |
| `0x7004c56a80` | png_get_x_offset_microns: with valid bit 0 and offset unit 1 returns +`0xd4` | C |
| `0x7004c56ac0` | png_get_y_offset_microns: with valid bit 0 and offset unit 1 returns +`0xd8` | C |
| `0x7004c56b00` | png_get_x_offset_pixels: returns the horizontal offset at +`0xd4`, 0 without the oFFs chunk | C |
| `0x7004c56b40` | png_get_y_offset_pixels: returns the vertical offset at +`0xd8`, 0 without the oFFs chunk | C |
| `0x7004c56b80` | png_get_pixels_per_inch: converts the +`0xe0` resolution to pixels per inch with png_muldiv | C |
| `0x7004c56c00` | png_get_x_pixels_per_inch: converts the +`0xe0` x resolution to pixels per inch via png_muldiv | C |
| `0x7004c56c70` | png_get_y_pixels_per_inch: converts the +`0xe4` y resolution to pixels per inch via png_muldiv | C |
| `0x7004c56ce0` | png_get_x_offset_inches_fixed: converts the +`0xd4` offset to inches with png_muldiv_warn | C |
| `0x7004c56d40` | libpng png_get_y_offset_inches_fixed: checks the oFFs flag and unit byte, then tail-calls png_mul... | C |
| `0x7004c56da0` | libpng png_get_x_offset_inches: requires the unit byte at +`0xdc` to be 1, then scales the stored x... | C |
| `0x7004c56df0` | libpng png_get_y_offset_inches: the y counterpart, gated on the same +`0xdc` unit byte == 1 test an... | C |
| `0x7004c56e40` | libpng png_get_pHYs_dpi: tests the pHYs flag bit 7 of +0x8 and writes the dpi resolution values a... | C |
| `0x7004c56f10` | libpng png_get_channels: returns the channel-count byte at info +`0x29`, or 0 for a NULL argument | C |
| `0x7004c56f30` | libpng png_get_signature: returns a pointer to the 8-byte PNG signature at info +`0x2c` when the ar... | C |
| `0x7004c56f50` | libpng png_get_bKGD: hands back a pointer to the background struct at info +`0xca` and returns its... | C |
| `0x7004c56f80` | libpng png_get_cHRM: gates on the cHRM flag bit 1 of +`0x7e`, copies the chromaticities to the call... | C |
| `0x7004c570f0` | libpng png_get_cHRM_XYZ: the XYZ-endpoint variant, same +`0x7e` flag gate and 0x4 return over a lar... | C |
| `0x7004c57290` | libpng png_get_cHRM_XYZ_fixed: writes the fixed-point XYZ endpoints through the caller's pointer... | C |
| `0x7004c57330` | libpng png_get_cHRM_fixed: same +`0x7e` gate and 0x4 return, storing the fixed-point chromaticities... | C |
| `0x7004c573c0` | libpng png_get_gAMA_fixed: returns the fixed file gamma from info +`0x34` and 1 as the found flag | C |
| `0x7004c573f0` | libpng png_get_gAMA: converts the fixed gamma at +`0x34` into a double with a multiply and stores i... | C |
| `0x7004c57440` | libpng png_get_sRGB: returns the rendering intent word from info +`0x7c` with `0x800` as the found flag | C |
| `0x7004c57470` | libpng png_get_iCCP: returns the profile name, compression type and data through `x2`/`x3`/`x4`, flaggi... | C |
| `0x7004c574c0` | libpng png_get_sPLT: returns the sPLT array pointer from +`0x140` and its chunk count from +`0x148` | C |
| `0x7004c574f0` | libpng png_get_eXIf: deprecated stub that warns and returns 0 | C |
| `0x7004c57510` | libpng png_get_eXIf_1: writes the Exif block length from +`0xec` and pointer from +`0xf0`, gated on f... | C |
| `0x7004c57550` | libpng png_get_hIST: returns the histogram pointer at info +`0x100` with `0x40` as the found flag | C |
| `0x7004c57580` | libpng png_get_IHDR: copies the header fields out of the info struct and returns the result of pn... | C |
| `0x7004c57620` | libpng png_get_oFFs: writes the x and y offsets and the unit byte from +`0xdc` through `x2`/`x3`/`x4` | C |
| `0x7004c57670` | libpng png_get_pCAL: fills `x2`..`x7` and a stack slot with the pCAL purpose, units, params and counts | C |
| `0x7004c576f0` | libpng png_get_sCAL_fixed: parses the stored sCAL width and height strings through atof and png_f... | C |
| `0x7004c57790` | libpng png_get_sCAL: returns the sCAL unit and the width and height parsed with atof as doubles | C |
| `0x7004c57800` | libpng png_get_sCAL_s: returns the unit byte at +`0x14c` and the two scale strings stored at +`0x150` | C |
| `0x7004c57840` | libpng png_get_pHYs: the plain variant, returning the pixel density values and unit byte when fla... | C |
| `0x7004c578a0` | libpng png_get_PLTE: writes the palette pointer from +`0x18` and the entry count from +`0x20`, gated... | C |
| `0x7004c578e0` | libpng png_get_sBIT: returns a pointer to the sBIT struct at info +`0xb0` with 0x2 as the found flag | C |
| `0x7004c57910` | libpng png_get_text: returns the text array at +`0xa0` and the number of text chunks at +`0x94` | C |
| `0x7004c57960` | libpng png_get_tIME: returns a pointer to the tIME struct at info +`0xa8` with `0x200` as the found flag | C |
| `0x7004c57990` | libpng png_get_tRNS: reads the transparency samples for the colour type at +`0x25` and their count... | C |
| `0x7004c57a20` | libpng png_get_unknown_chunks: returns the unknown-chunk array at +`0x130` and its count at +`0x138` | C |
| `0x7004c57a50` | libpng png_get_rgb_to_gray_status: returns the byte at png_ptr +`0x440` | C |
| `0x7004c57a60` | libpng png_get_user_chunk_ptr: returns the pointer stored at png_ptr +`0x420` | C |
| `0x7004c57a70` | libpng png_get_compression_buffer_size: returns the size at +`0x228` or +`0x4e0`, picked by bit 7 of... | C |
| `0x7004c57a90` | libpng png_get_user_width_max: returns the width limit at png_ptr +`0x494` | C |
| `0x7004c57aa0` | libpng png_get_user_height_max: returns the height limit at png_ptr +`0x498` | C |
| `0x7004c57ab0` | libpng png_get_chunk_cache_max: returns the chunk cache limit at png_ptr +`0x49c` | C |
| `0x7004c57ac0` | libpng png_get_chunk_malloc_max: returns the 64-bit chunk allocation limit at png_ptr +`0x4a0` | C |
| `0x7004c57ad0` | libpng png_get_io_state: returns the io state word at png_ptr +`0x4e4` with no NULL check | C |
| `0x7004c57ae0` | libpng png_get_io_chunk_type: returns the current chunk type word at png_ptr +`0x288` with no NULL... | C |
| `0x7004c57af0` | libpng png_get_palette_max: returns the largest palette index seen, at info +`0x2cc` | C |
| `0x7004c57b10` | libpng png_destroy_png_struct: copies the `0x560`-byte struct to the stack, clears it, then frees i... | C |
| `0x7004c57b90` | libpng png_free: dispatches through the free callback at +`0x468`, or tail-calls free when none is... | C |
| `0x7004c57bb0` | libpng png_calloc: allocates through the +`0x460` callback or malloc, zeroes the block, else png_er... | C |
| `0x7004c57c50` | libpng png_malloc: allocates through the malloc callback at +`0x460` or malloc, and raises png_erro... | C |
| `0x7004c57cb0` | libpng png_malloc_base: returns NULL for a zero size, else uses the +`0x460` callback or tail-calls... | C |
| `0x7004c57ce0` | libpng png_malloc_array: multiplies the count by the element size with an overflow check, then ta... | C |
| `0x7004c57d40` | libpng png_realloc_array: validates the element count, allocates a new array, copies the old one... | C |
| `0x7004c57e70` | libpng png_malloc_default: mallocs without the callback and reports "Out of Memory" through png_m... | C |
| `0x7004c57eb0` | libpng png_malloc_warn: tries the +`0x460` callback then malloc, warning "Out of memory" instead of... | C |
| `0x7004c57f10` | libpng free hook: returns at once for a NULL pointer, otherwise tail-calls the C library free | C |
| `0x7004c57f30` | libpng png_set_mem_fn: stores the memory pointer and the malloc and free callbacks at +`0x458`, +0x... | C |
| `0x7004c57f50` | libpng png_get_mem_ptr: returns the memory pointer at png_ptr +`0x458` | C |
| `0x7004c57f60` | libpng png_create_read_struct: builds the struct with png_create_png_struct, writes `0x8000` to +0x... | C |
| `0x7004c57fc0` | libpng png_create_read_struct_2: the memory-callback variant, also writing `0x2000` to +`0x4e0` befor... | C |
| `0x7004c58020` | libpng png_read_info: reads the signature then loops over chunk headers dispatching each handler... | C |
| `0x7004c58500` | libpng png_read_update_info: rejects a duplicate call flagged by bit 6 of +`0x1a0`, else starts the... | C |
| `0x7004c58560` | libpng png_start_read_image: errors on a duplicate call flagged in +`0x1a0`, else tail-calls png_re... | C |
| `0x7004c58580` | libpng png_read_row: inflates the row, unfilters it with png_read_filter_row and combines it into... | C |
| `0x7004c58980` | libpng png_read_rows: loops over the requested row count calling png_read_row once for each row p... | C |
| `0x7004c58a30` | libpng png_read_image: sets interlace handling, starts the rows and reads every row of every pass... | C |
| `0x7004c58b40` | libpng png_read_end: finishes the IDAT stream and keeps reading chunk headers into the info struc... | C |
| `0x7004c590e0` | libpng png_destroy_read_struct: tears down the info structs, gamma tables, zlib stream and png st... | C |
| `0x7004c59230` | libpng png_set_read_status_fn: stores the status callback at png_ptr +`0x370` | C |
| `0x7004c59240` | libpng png_read_png: reads the info, applies the transforms the flags word asks for and reads the... | C |
| `0x7004c594a0` | libpng png_image_begin_read_from_stdio: checks the image version and the stdio stream, then start... | C |
| `0x7004c59540` | sets up the simplified png_image read context: png and info structs plus the read function, refus... | C |
| `0x7004c596c0` | simplified png_image reader: turns benign errors on, reads the info and copies the colour-type wo... | I |
| `0x7004c597c0` | libpng png_image_begin_read_from_file: fopen()s the path, starts the simplified-api read and repo... | C |
| `0x7004c598b0` | libpng png_image_begin_read_from_memory: validates the version, buffer and size, then starts the... | C |
| `0x7004c59990` | simplified-api memory reader: memcpy()s from the caller's buffer and errors with "read beyond end... | C |
| `0x7004c59a10` | libpng png_image_finish_read: validates the row stride and image size and reads the whole image i... | C |
| `0x7004c59bf0` | simplified-api read core: validates the colour type and processing options, then converts the row... | C |
| `0x7004c5b6c0` | simplified-api read setup: keeps the unknown chunks, sets interlace handling, starts the rows and... | C |
| `0x7004c5b950` | simplified-api transform selection: sets expand, gray-to-RGB, alpha mode and gamma from the reque... | C |
| `0x7004c5bee0` | converts one row to the requested output encoding, applying the gamma tables and erroring on an o... | C |
| `0x7004c5c460` | loops `0x100` times building 16-bit table entries from `0x73` and `0x1bb5`, then converts through f_700... | I |
| `0x7004c5c810` | sets two counters to 0 and the constant `0x33`, then hands the row to `f_7004c5bee0` for the conversion | I |
| `0x7004c5c970` | converts one row with a gamma transform and errors with "unexpected encoding (internal error)" fo... | C |
| `0x7004c5cac0` | interlaced row reader as a resumable switch body: calls png_read_row per pass and errors with "un... | C |
| `0x7004c5cf40` | interlaced row driver that keeps the caller's row pointers in its own frame and calls png_read_ro... | C |
| `0x7004c5d270` | 8-bit output row driver: compares the requested transforms with the channels actually delivered a... | C |
| `0x7004c5da20` | libpng png_read_data: dispatches through the read callback at +`0x170`, or errors "Call to NULL rea... | C |
| `0x7004c5da40` | libpng png_default_read_data: fread()s the bytes from the FILE at +`0x178` and raises "Read Error"... | C |
| `0x7004c5da90` | libpng png_set_read_fn: stores the read callback (the default when `x2` is NULL) at +`0x170` and the... | C |
| `0x7004c5daf0` | libpng png_set_crc_action: range-checks the critical and ancillary CRC actions and warns when a c... | C |
| `0x7004c5dbd0` | libpng png_set_background_fixed: marks the transforms started with bit `0x4000` at +`0x1a0` and recor... | C |
| `0x7004c5dc60` | libpng png_set_background: converts the gamma and samples with png_fixed and forwards to the fixe... | C |
| `0x7004c5dd40` | libpng png_set_scale_16: sets the 16-to-8 scaling bit `0x4000000` in the transform word at +`0x1a4` | C |
| `0x7004c5dd70` | libpng png_set_strip_16: sets the strip-16-bits bit `0x400` in the transform word at +`0x1a4` | C |
| `0x7004c5dda0` | libpng png_set_strip_alpha: sets the drop-alpha bit `0x40000` in the transform word at +`0x1a4` | C |
| `0x7004c5ddd0` | libpng png_set_alpha_mode_fixed: validates the alpha mode and output gamma and stores the alpha c... | C |
| `0x7004c5dff0` | libpng png_set_alpha_mode: rescales the double gamma and background into fixed point and tail-cal... | C |
| `0x7004c5e070` | libpng png_set_quantize: allocates and fills the palette and quantize tables for the requested pa... | C |
| `0x7004c5ec40` | libpng png_set_gamma_fixed: stores the file and screen gamma fixed values and rejects out-of-rang... | C |
| `0x7004c5ed70` | libpng png_set_gamma: converts the double file and screen gamma to fixed point and tail-calls png... | C |
| `0x7004c5ee40` | libpng png_set_expand: sets the `0x2000000` expansion bit in the transform word at +`0x1a4` | C |
| `0x7004c5ee80` | libpng png_set_palette_to_rgb: same body as png_set_expand, setting the `0x2000000` palette expansi... | C |
| `0x7004c5eec0` | libpng png_set_expand_gray_1_2_4_to_8: sets the low-bit-depth gray expansion bit `0x1000` at +`0x1a4` | C |
| `0x7004c5eef0` | libpng png_set_tRNS_to_alpha: sets the `0x2000000` expansion bits at +`0x1a4` so tRNS becomes an alph... | C |
| `0x7004c5ef30` | libpng png_set_expand_16: sets the `0x1200` expansion bits in the transform word at +`0x1a4` | C |
| `0x7004c5ef70` | libpng png_set_gray_to_rgb: sets the `0x5000` gray-to-RGB bits in the transform word at +`0x1a4` | C |
| `0x7004c5efb0` | libpng png_set_rgb_to_gray_fixed: validates the error action and stores the fixed red and green c... | C |
| `0x7004c5f120` | libpng png_set_rgb_to_gray: converts the red and green coefficients with png_fixed and tail-calls... | C |
| `0x7004c5f190` | libpng png_set_read_user_transform_fn: stores the user transform at +`0x180` and sets bit `0x100000`... | C |
| `0x7004c5f1b0` | libpng png_init_read_transformations: decides the gamma, background and alpha read transforms and... | C |
| `0x7004c5fe90` | libpng png_read_transform_info: rewrites the info struct's channels, bit depth and row bytes for... | C |
| `0x7004c600d0` | libpng png_do_read_transformations: applies the queued row transforms (strip, expand, palette, ga... | C |
| `0x7004c62bf0` | row transform over a png_row_info: switches on the channels byte at +`0x10` and pixel depth +`0x11` a... | I |
| `0x7004c63080` | 8-bit row transform handling channels == 4 and the 0x2 flag, updating the row bytes field at +0x8 | I |
| `0x7004c632b0` | libpng png_get_uint_31: byte-swaps the 4-byte chunk length and errors when the value exceeds `0x7f`... | C |
| `0x7004c632e0` | libpng png_get_uint_32: returns the 4-byte big-endian value at `x0`, byte-swapped | C |
| `0x7004c632f0` | libpng png_get_int_32: assembles the big-endian 32-bit value from bytes +0x0..+0x3 and returns 0... | C |
| `0x7004c63330` | libpng png_get_uint_16: returns the 2-byte big-endian value at `x0`, masked to 16 bits | C |
| `0x7004c63340` | libpng png_read_sig: reads the 8-byte signature through the read callback and errors "Not a PNG f... | C |
| `0x7004c63410` | libpng png_read_chunk_header: reads the length and type header, sets the io state and validates t... | C |
| `0x7004c635e0` | libpng png_check_chunk_name: checks each of the four type bytes is an ASCII letter and raises a c... | C |
| `0x7004c63670` | libpng png_check_chunk_length: compares the chunk length with the user limit at +`0x4a0` and errors... | C |
| `0x7004c63740` | libpng png_crc_read: reads the chunk bytes through png_read_data and feeds them to the running CRC | C |
| `0x7004c63790` | libpng png_crc_finish: skips the rest of the chunk in `0x400`-byte blocks and reports a CRC mismatc... | C |
| `0x7004c638e0` | libpng png_crc_error: reads the stored 4-byte CRC and decides from the flags at +`0x1a0` whether th... | C |
| `0x7004c63980` | libpng png_zlib_inflate: fixes up the zlib window size from the stream header on the first call,... | C |
| `0x7004c639c0` | libpng png_handle_IHDR: rejects a non-13-byte IHDR, reads the width and height and stores them wi... | C |
| `0x7004c63b20` | libpng png_handle_PLTE: reads the palette, refusing it before IHDR or after tRNS/hIST/bKGD, and i... | C |
| `0x7004c63d80` | libpng png_handle_IEND: requires the IHDR, PLTE and IDAT bits, sets the `0x18` end state at +`0x19c`... | C |
| `0x7004c63df0` | libpng png_handle_gAMA: rejects gAMA before IHDR or as a duplicate, reads the value and applies i... | C |
| `0x7004c63f00` | libpng png_handle_sBIT: checks the chunk length against the colour type and stores the significan... | C |
| `0x7004c64160` | libpng png_handle_cHRM: reads the chromaticity values and applies them with png_colorspace_set_ch... | C |
| `0x7004c64380` | libpng png_handle_sRGB: reads the one-byte rendering intent and applies it with png_colorspace_se... | C |
| `0x7004c644d0` | libpng png_handle_iCCP: reads the profile keyword and compression method and inflates the embedde... | C |
| `0x7004c649a0` | prepares a zlib inflate stream for a compressed chunk: window validation, inflateInit2_ and reset... | C |
| `0x7004c64b10` | inflates one compressed-chunk buffer through zlib, syncing the CRC and reporting stream errors wi... | C |
| `0x7004c64cd0` | grows the chunk buffer at +`0x4d0` to hold a whole chunk, clearing it and failing with "insufficien... | C |
| `0x7004c64d90` | libpng png_handle_sPLT: parses a suggested-palette chunk, allocating the entry array and rejectin... | C |
| `0x7004c650b0` | libpng png_handle_tRNS: validates the transparency chunk against the colour type and stores it wi... | C |
| `0x7004c65370` | libpng png_handle_bKGD: validates the background values for the colour type and palette and store... | C |
| `0x7004c65620` | libpng png_handle_eXIf: rejects a short or duplicated Exif chunk, allocates it and stores it with... | C |
| `0x7004c65860` | libpng png_handle_hIST: requires a palette and reads the 2-byte-per-entry histogram into the info... | C |
| `0x7004c659e0` | libpng png_handle_pHYs: reads the pixel density values and unit and stores them with png_set_pHYs | C |
| `0x7004c65b30` | libpng png_handle_oFFs: reads the x and y offsets and the unit and stores them with png_set_oFFs | C |
| `0x7004c65d30` | libpng png_handle_pCAL: reads the calibration chunk, validating the equation type and parameter c... | C |
| `0x7004c660c0` | libpng png_handle_sCAL: reads the scale unit and the width and height strings, rejecting a bad wi... | C |
| `0x7004c66370` | libpng png_handle_tIME: reads the modification time and stores it with png_set_tIME, rejecting a... | C |
| `0x7004c664a0` | libpng png_handle_tEXt: reads an uncompressed text chunk into the chunk cache and stores it as a... | C |
| `0x7004c666b0` | libpng png_handle_zTXt: parses a compressed text chunk, rejecting an unknown compression type or... | C |
| `0x7004c66930` | inflates a compressed text chunk into a buffer, warning "extra compressed data" when the stream r... | C |
| `0x7004c66b30` | libpng png_handle_iTXt: parses an international text chunk, checking the compression flag and met... | C |
| `0x7004c66e80` | libpng png_handle_unknown: calls the user chunk callback at +`0x428`, else saves or skips the chunk... | C |
| `0x7004c67020` | stores one unknown chunk: frees the old buffer at +`0x4b0`, allocates and reads the new one, warnin... | C |
| `0x7004c67150` | libpng png_combine_row: copies or bit-expands the de-filtered row at +`0x298` into the caller's row... | C |
| `0x7004c67800` | libpng png_do_read_interlace: expands one interlaced pass's row into the final row and updates th... | C |
| `0x7004c67dc0` | libpng png_read_filter_row: picks the filter implementation from the table at +`0x4f0` and runs it... | C |
| `0x7004c67e90` | libpng png_read_IDAT_data: fills the row buffer by inflating IDAT chunk data, reading further chu... | C |
| `0x7004c68190` | libpng png_read_finish_IDAT: reads the leftover IDAT bytes so zlib can finish, then clears the ro... | C |
| `0x7004c68220` | libpng png_read_finish_row: advances the row counter at +`0x284` and finishes the pass or the image... | C |
| `0x7004c68660` | libpng png_read_start_row: runs the transform setup, then allocates and clears the row buffers si... | C |
| `0x7004c689a0` | inflates a buffer with a fresh zlib stream, clearing the output first and reporting any stream er... | C |
| `0x7004c68c40` | row unfilter over a png_row_info: derives bpp from the pixel depth at +`0x13` and accumulates the b... | I |
| `0x7004c68ce0` | row unfilter that adds the previous row at `x2` into the current row at `x1` in place, bounded by the... | I |
| `0x7004c68d50` | row unfilter writing a half-sum of the neighbour bytes (`x10` >> 1) into row `x1`, with bpp derived f... | I |
| `0x7004c68e10` | row unfilter that adds the previous row at `x2` into row `x1` at the first and last byte positions of... | I |
| `0x7004c68ea0` | row unfilter for the leading bpp bytes of row `x1`, where bpp comes from the pixel depth at +`0x13` a... | I |
| `0x7004c68f70` | libpng png_set_bKGD: copies the background struct into info +`0xca` and sets the `0x20` flag at +0x8 | C |
| `0x7004c68fa0` | libpng png_set_cHRM_fixed: stores the fixed chromaticity values at +`0x34` and syncs the colourspac... | C |
| `0x7004c69020` | libpng png_set_cHRM_XYZ_fixed: stores the fixed XYZ endpoints at +`0x34` and syncs the colourspace... | C |
| `0x7004c690a0` | libpng png_set_cHRM: converts the double chromaticities with png_fixed and applies them to the co... | C |
| `0x7004c69220` | libpng png_set_cHRM_XYZ: converts the double XYZ endpoints with png_fixed and stores them through... | C |
| `0x7004c693c0` | deprecated png_set_eXIf stub: emits "png_set_eXIf does not work; use png_set_eXIf_1" through png_... | C |
| `0x7004c693d0` | libpng png_set_eXIf_1: frees any old Exif block, allocates and copies the new one, warning when m... | C |
| `0x7004c694a0` | libpng png_set_gAMA_fixed: hands the fixed gamma at +`0x34` to the colourspace code and syncs the info | C |
| `0x7004c694f0` | libpng png_set_gAMA: converts the double gamma with png_fixed under the name `"png_set_gAMA"` and s... | C |
| `0x7004c69550` | libpng png_set_hIST: rejects a palette larger than `0x100`, frees the old histogram and stores the... | C |
| `0x7004c69640` | libpng png_set_IHDR: copies the header fields into the info struct after png_check_IHDR has vette... | C |
| `0x7004c69710` | libpng png_set_oFFs: stores the x and y offsets at +`0xd4` and the unit at +`0xdc`, setting flag `0x100` | C |
| `0x7004c69730` | libpng png_set_pCAL: validates the equation type and parameter strings, then allocates and copies... | C |
| `0x7004c699b0` | libpng png_set_sCAL_s: checks the unit and the two numeric strings, then allocates and copies them | C |
| `0x7004c69b40` | libpng png_set_sCAL: formats the double width and height with png_ascii_from_fp and forwards to p... | C |
| `0x7004c69c30` | libpng png_set_sCAL_fixed: formats the fixed width and height and forwards to png_set_sCAL_s, war... | C |
| `0x7004c69d00` | libpng png_set_pHYs: stores the x and y pixel density at +`0xe0` and the unit at +`0xe8`, setting fla... | C |
| `0x7004c69d20` | libpng png_set_PLTE: validates the palette length against the colour type, frees the old palette... | C |
| `0x7004c69e50` | libpng png_set_sBIT: copies the significant-bit count per channel into info +`0xb0` and sets flag 0x2 | C |
| `0x7004c69e80` | libpng png_set_sRGB: hands the rendering intent at +`0x34` to the colourspace code and syncs the info | C |
| `0x7004c69ed0` | libpng png_set_sRGB_gAMA_and_cHRM: sets sRGB then also marks the gAMA and cHRM flags with `0x18` at... | C |
| `0x7004c69f30` | libpng png_set_iCCP: validates the compression method, copies the profile name and data and insta... | C |
| `0x7004c6a0a0` | libpng png_set_text: forwards to png_set_text_2 and raises png_error "Insufficient memory to stor... | C |
| `0x7004c6a0e0` | libpng png_set_text_2: grows the text array with png_realloc_array and copies each keyword, text... | C |
| `0x7004c6a420` | libpng png_set_tIME: validates the month and day fields, warns on an invalid time, then stores it... | C |
| `0x7004c6a4a0` | libpng png_set_tRNS: frees the old transparency array, allocates and copies the new one, warning... | C |
| `0x7004c6a5f0` | libpng png_set_sPLT: appends a suggested palette, reallocating the array and copying the name and... | C |
| `0x7004c6a7a0` | libpng png_set_unknown_chunks: appends unknown chunks, reallocating the array and checking the lo... | C |
| `0x7004c6a970` | libpng png_set_unknown_chunk_location: rejects a negative or out-of-range location for a stored u... | C |
| `0x7004c6aa60` | libpng png_permit_mng_features: masks the requested MNG features with 0x5 and stores them at png_... | C |
| `0x7004c6aa80` | libpng png_set_keep_unknown_chunks: validates the keep mode, allocates the chunk-name list and co... | C |
| `0x7004c6ad30` | libpng png_set_read_user_chunk_fn: stores the user pointer at +`0x420` and the chunk callback at +0... | C |
| `0x7004c6ad40` | libpng png_set_rows: releases the old row-pointer array through png_free_data and installs the on... | C |
| `0x7004c6ada0` | libpng png_set_compression_buffer_size: range-checks the new size and frees the existing compress... | C |
| `0x7004c6ae60` | libpng png_set_invalid: clears the given validity bits in the info struct's flags word at +0x8 | C |
| `0x7004c6ae80` | libpng png_set_user_limits: stores the user width and height limits at +`0x494` and +`0x498` | C |
| `0x7004c6ae90` | libpng png_set_chunk_cache_max: stores the chunk cache limit at png_ptr +`0x49c` | C |
| `0x7004c6aea0` | stores the chunk malloc limit `x1` at +`0x4a0` of the PNG struct, ignoring a null handle | C |
| `0x7004c6aeb0` | sets or clears the benign-errors bits of the flag word at +`0x1a0` from `x1` | C |
| `0x7004c6aed0` | writes 0 or -1 to the invalid-index check flag at +`0x2cc` depending on `x1` | C |
| `0x7004c6aee0` | validates a PNG keyword and reports truncation or bad characters through the png_warning helpers | C |
| `0x7004c6b0c0` | sets bit 0 of the transform flag word at +`0x1a4` to request BGR output | C |
| `0x7004c6b0e0` | sets the 16-bit swap flag `0x10` at +`0x1a4` when the bit depth at +`0x2d8` is 16 | C |
| `0x7004c6b100` | enables pixel unpacking below 8 bits and sets the output bit depth byte +`0x2d9` to 8 | C |
| `0x7004c6b130` | sets the packswap flag `0x10000` at +`0x1a4` for bit depths 7 and below | C |
| `0x7004c6b150` | copies the shift triple from `x1` to +`0x34d`/+`0x351` and sets the shift flag 0x8 | C |
| `0x7004c6b180` | sets the interlace-handling flag 0x2 at +`0x1a4` when the interlace type at +`0x2d4` is set, and retu... | C |
| `0x7004c6b1b0` | png_set_filler: checks the colour type and sample depth, stores the filler byte and its flags, re... | C |
| `0x7004c6b250` | png_set_add_alpha: same colour-type checks as the filler setter, then stores the alpha value and... | C |
| `0x7004c6b340` | sets the swap-alpha flag `0x20000` in the transform word at +`0x1a4` | C |
| `0x7004c6b360` | sets the invert-alpha flag `0x80000` in the transform word at +`0x1a4` | C |
| `0x7004c6b380` | sets the invert-mono flag `0x20` in the transform word at +`0x1a4` | C |
| `0x7004c6b3a0` | inverts the samples of one row for the gray colour types, writing bytes through the row pointer a... | C |
| `0x7004c6b480` | byte-swaps 16-bit samples in the row when the bit depth at +`0x11` is 16 | C |
| `0x7004c6b500` | reverses the bit order of packed 1, 2 and 4-bit samples in the row | C |
| `0x7004c6b580` | strips the first or last channel from every pixel of the row and advances the row pointer at +0x8 | C |
| `0x7004c6b790` | swaps red and blue in each 8- or 16-bit pixel when bit 1 of the flag byte at +`0x10` is set | C |
| `0x7004c6b8b0` | scans the row for palette indices above the colour count at +`0x2c8` and records the maximum at +`0x2cc` | C |
| `0x7004c6bb70` | stores the user transform pointer at +`0x190` plus its depth bytes, and errors once reading has sta... | C |
| `0x7004c6bba0` | returns the user transform pointer stored at +`0x190` | C |
| `0x7004c6bbb0` | returns the current row number from +`0x284` | C |
| `0x7004c6bbd0` | returns the current interlace pass number held in the byte at +`0x2d5` | C |
| `0x7004c6bbf0` | dispatches through the write callback at +`0x168`, or errors "Call to NULL write function" and fall... | C |
| `0x7004c6bc10` | writes the buffer to the FILE at +`0x178` with fwrite and errors "Write Error" on a short write | C |
| `0x7004c6bc60` | calls the flush callback stored at +`0x300` when it is non-null | C |
| `0x7004c6bc70` | flushes the FILE at +`0x178` with fflush | C |
| `0x7004c6bc80` | installs the write callback, I/O pointer and default flush callback at +`0x168`, +`0x178` and +`0x170` | C |
| `0x7004c6bcd0` | writes the PNG signature, IHDR and the colour-space chunks that precede PLTE | C |
| `0x7004c6beb0` | writes the full info section: header plus palette, tRNS, bKGD, eXIf and hIST chunks | C |
| `0x7004c6c270` | finishes a PNG file: writes the remaining time and text chunks and errors when no IDAT was written | C |
| `0x7004c6c4a0` | converts a struct tm at `x1` into the seven-byte PNG time record at `x0`, adding 1900 to the year | C |
| `0x7004c6c4e0` | calls gmtime on `x1` and copies the result into the seven-byte PNG time record | C |
| `0x7004c6c540` | allocates a write-mode PNG struct with png_create_png_struct and installs the default write callb... | C |
| `0x7004c6c5e0` | png_create_write_struct_2: creates the struct and also records the caller's memory hooks at +`0x228` | C |
| `0x7004c6c670` | writes `x2` rows by looping over the row-pointer array at `x1` and calling png_write_row | C |
| `0x7004c6c6c0` | copies the caller's row, applies the write transformations and interlace split, then compresses it | C |
| `0x7004c6ca30` | writes the whole image by calling png_write_row for every row of every interlace pass | C |
| `0x7004c6cad0` | stores the flush interval `x1`, clamped to non-negative, at +`0x308` | C |
| `0x7004c6cae0` | flushes the IDAT compressor and the output stream once the row counter passes the interval at +`0x270` | C |
| `0x7004c6cb40` | frees a write struct: info struct, deflate state, buffer list and the PNG struct | C |
| `0x7004c6cbf0` | validates the row filter method and mask, allocates the filter table and applies the heuristics | C |
| `0x7004c6cdd0` | empty stub, 8 generated lines: no operations at all in the body, only the dropped trap sites | I |
| `0x7004c6cde0` | unreachable 8-line stub: nothing but the dropped `rt_udf` sites and the return | I |
| `0x7004c6cdf0` | stores the zlib compression level `x1` at +`0x22c` | C |
| `0x7004c6ce00` | stores the zlib memory level `x1` at +`0x238` | C |
| `0x7004c6ce10` | stores the zlib strategy at +`0x23c` and marks the strategy as set with bit 0 of +`0x1a0` | C |
| `0x7004c6ce30` | clamps the compression window bits to 15 and warns with the 32k/256 limit messages | C |
| `0x7004c6ce90` | warns unless the zlib compression method is 8 | C |
| `0x7004c6ced0` | stores the text compression level `x1` at +`0x240` | C |
| `0x7004c6cee0` | stores the text compression memory level `x1` at +`0x24c` | C |
| `0x7004c6cef0` | stores the text compression strategy `x1` at +`0x250` | C |
| `0x7004c6cf00` | clamps the text compression window bits to 15 and warns with the window limit messages | C |
| `0x7004c6cf60` | warns unless the text compression method is 8 | C |
| `0x7004c6cfa0` | stores the write status callback `x1` at +`0x378` | C |
| `0x7004c6cfb0` | stores the user write transform at +`0x188` and sets its flag `0x100000` at +`0x1a4` | C |
| `0x7004c6cfd0` | one-shot PNG write: applies the requested transforms, then writes info, rows and the end chunks | C |
| `0x7004c6d1a0` | png_image_write_to_memory: checks the image version, runs the simple-API writer and frees the image | C |
| `0x7004c6d2d0` | shared body of the png_image_write_to_* calls: builds a write struct with the memory callback, th... | C |
| `0x7004c6d420` | installs the write callbacks on the embedded struct, then tail-calls the row writer `0x7004c6d570` | I |
| `0x7004c6d470` | png_image_write_to_stdio: validates the image version, writes to the FILE through the simple API... | C |
| `0x7004c6d570` | low-level simple-API writer: checks stride and size, sets IHDR, gAMA and cHRM, then writes every row | C |
| `0x7004c6df80` | png_image_write_to_file: opens the path with fopen, writes through the simple API, closes and rem... | C |
| `0x7004c6e150` | memory write callback: copies the chunk into the caller's buffer and errors "png_image_write_to_m... | C |
| `0x7004c6e1b0` | empty function, 8 lines: no calls or stores in the body, the three trap sites are all it holds | I |
| `0x7004c6e1c0` | loops calling png_write_row over a memory image and errors "png_write_image: internal call error"... | C |
| `0x7004c6e3d0` | clears the image buffer with memset and pushes each row through png_write_row | I |
| `0x7004c6e770` | applies the enabled write transformations in order: strip channel, packswap, swap, BGR and invert | C |
| `0x7004c6f000` | stores `x1` byte-swapped as a big-endian 32-bit value at `x0` | C |
| `0x7004c6f010` | stores the low 16 bits of `x1` byte-swapped at `x0` | C |
| `0x7004c6f020` | builds the eight-byte PNG signature on the stack and writes it through png_write_data | C |
| `0x7004c6f090` | starts a chunk: stores the type at +`0x4e4`, writes the length and type and resets the CRC | C |
| `0x7004c6f150` | writes the chunk payload and folds it into the running CRC | C |
| `0x7004c6f1b0` | ends a chunk by writing the CRC at +`0x2bc` byte-swapped as four bytes | C |
| `0x7004c6f1f0` | writes a whole PNG chunk from `x1` and `x2` by byte-swapping the length and tail-calling `0x7004c6f200` | C |
| `0x7004c6f200` | writes length, type, data and CRC for one chunk and errors "length exceeds PNG maximum" | C |
| `0x7004c6f330` | frees every buffer in the linked list at `x1` and clears the head pointer | C |
| `0x7004c6f370` | validates bit depth, colour, compression, filter and interlace types and writes the IHDR chunk | C |
| `0x7004c6f640` | checks the palette size and colour type, then writes the PLTE chunk | C |
| `0x7004c6f810` | compresses the row data into IDAT chunks, driving zlib deflate and the CRC per chunk | C |
| `0x7004c6fbb0` | zlib deflate stream setup for IDAT: creates or resets the stream and maps its status to a png error | C |
| `0x7004c6fe20` | computes the IDAT buffer sizes from the width at +`0x26c` and the bit-depth word at +`0x278` | I |
| `0x7004c700d0` | writes the empty eight-byte IEND chunk and marks the file as finished at +`0x19c` | C |
| `0x7004c70180` | writes the gAMA chunk with the fixed gamma value byte-swapped | C |
| `0x7004c701c0` | writes the sRGB chunk after warning on a rendering intent of 4 or more | C |
| `0x7004c70220` | writes an iCCP chunk: validates the keyword and profile, compresses the profile and emits the chunk | C |
| `0x7004c70510` | deflates text or profile data into chunked compressed output and errors "compressed data too long" | C |
| `0x7004c70740` | writes a sPLT suggested-palette chunk after validating its keyword | C |
| `0x7004c70ab0` | writes the sBIT chunk after warning about sample depths above the depth byte at +`0x2d9` | C |
| `0x7004c70ba0` | writes the cHRM chunk with eight signed fixed-point values through png_save_int_32 | C |
| `0x7004c70c70` | writes the tRNS chunk, switching on the colour type and warning about invalid transparent counts | C |
| `0x7004c70dd0` | writes the bKGD chunk, warning when the background palette index is out of range | C |
| `0x7004c70f20` | writes the eXIf chunk: length, type, payload and CRC | C |
| `0x7004c71060` | writes the hIST chunk after warning when the entry count exceeds the palette size | C |
| `0x7004c711b0` | writes a tEXt chunk, validating the keyword and erroring on text that is too long | C |
| `0x7004c71360` | writes a zTXt chunk: validates the keyword and compression type, then compresses the text | C |
| `0x7004c71630` | writes an iTXt chunk with its language tag and translated keyword, compressed or not | C |
| `0x7004c71a00` | writes the oFFs chunk with two signed offsets and warns on an unknown unit type | C |
| `0x7004c71aa0` | writes the pCAL calibration chunk, validating the keyword and the equation type | C |
| `0x7004c71d90` | writes the sCAL chunk from two strings after warning that the buffer is too small | C |
| `0x7004c71e80` | writes the pHYs chunk with the two pixel densities and warns on an unknown unit | C |
| `0x7004c71f30` | writes the tIME chunk after range-checking month, day, hour, minute and second | C |
| `0x7004c71fd0` | allocates the row buffers and filter table needed before the first row is written | C |
| `0x7004c72130` | counts the finished row, advances the interlace pass and calls the IDAT compressor | C |
| `0x7004c72500` | copies only the pixels belonging to the current interlace pass into the output row | C |
| `0x7004c727f0` | picks the cheapest row filter over the window and hands the result to the compressor | C |
| `0x7004c730b0` | empty 8-line stub carrying the bare `nn::image::detail` symbol: no operations in the body | I |
| `0x7004c730c0` | PNG error handler: compares the message with the out-of-memory text and longjmps to the saved dec... | C |
| `0x7004c73140` | reads the PNG memory pointer and tail-calls the allocation helper `0x7005231420` | I |
| `0x7004c73170` | reads the PNG memory pointer and tail-calls the deallocation helper `0x7005231430` | I |
| `0x7004c731a0` | write callback for the `nn::image` target: lets `0x7005231440` consume the bytes, else errors on a sh... | C |
| `0x7004c731f0` | empty 8-line stub reached only from the write callback `0x7004c731a0`: no operations | I |
| `0x7004c73200` | read callback for the `nn::image` source: asks `0x7005231450` for data and errors on a bad read position | C |
| `0x7004c73250` | looks up a 32-bit table entry at +`0x660` indexed by `x0` and `x1`, returning 0 when out of range | I |
| `0x7004c73300` | looks up a table entry at +`0x6a8` for `x0` in 1..16 and otherwise calls `nn::detail::UnexpectedDefaul`... | C |
| `0x7004c73330` | returns the row stride: GetBitDepth(`x0`) times GetChannelCount(`x0`) times `x1`, converted to bytes | C |
| `0x7004c73380` | maps the PNG colour type and bit depth onto the libpng transforms the requested image format needs | C |
| `0x7004c73530` | PngDecoder constructor: zeroes the state fields from +0x8 to +`0x38` and takes its vtable word from... | C |
| `0x7004c73590` | PngDecoder teardown: stores the vtable word and releases the block at +`0x80` through the detail he... | I |
| `0x7004c735f4` | deleting destructor: calls the PngDecoder destructor at `0x7005231520` then operator delete | C |
| `0x7004c73618` | releases the decoder state at +`0x38` and sets the state word at +0x8 to 1 | I |
| `0x7004c73644` | stores `x1` and `x2` at +`0x10` and destroys the libpng read struct when the state at +0x8 is 3 | I |
| `0x7004c73690` | stores `x1` at +`0x20` and destroys the read struct while the decoder is in state 3 | I |
| `0x7004c736e8` | PngDecoder setup: allocates the 16-byte block at +`0x80` and creates the libpng read struct with a... | I |
| `0x7004c73880` | libpng read helper: opens a setjmp frame, calls png_read_info and reports the bit depth and colou... | I |
| `0x7004c739bc` | returns the 64-bit field at +`0x28` | C |
| `0x7004c739c4` | returns +`0x24` when the 32-bit field at +`0x20` is zero, otherwise the field at +`0x20` | I |
| `0x7004c739d4` | returns the 64-bit field at +`0x30` | C |
| `0x7004c739dc` | allocates the output image buffer from the size word at +`0x2c` and runs the decode helper `0x7004c7`... | I |
| `0x7004c73aa0` | decodes the whole image with png_read_image inside a setjmp frame | C |
| `0x7004c73bc4` | PngEncoder constructor: zeroes the fields from +0x8 to +`0x58` and takes its vtable word from the g... | C |
| `0x7004c73c0c` | PngEncoder teardown: stores the vtable word and calls the encoder detail helpers | I |
| `0x7004c73c44` | deleting destructor: calls the PngEncoder destructor at `0x7005231550` then operator delete | C |
| `0x7004c73c68` | releases the encoder state at +`0x30` and sets the state word at +0x8 to 1 | I |
| `0x7004c73c94` | configures the encoder: format at +`0x18`, the two sizes at +`0x1c` and +`0x28`, and state 2 at +0x8 | I |
| `0x7004c73cb0` | estimates the output buffer size from the width at +`0x20` and the row count at +`0x28` | I |
| `0x7004c73ce4` | PngEncoder setup: creates the libpng write struct with a write callback and allocates the info st... | I |
| `0x7004c73e70` | encoder write helper: opens a setjmp frame, hands the row array to png_set_rows and writes the image | I |
| `0x7004c7402c` | clears the state block at `x0`: the pointer pairs at +0x0 and +`0x10` and the byte at +`0x20` | I |
| `0x7004c7403c` | same initializer as `0x7004c7402c`: zeroes +0x0, +`0x10` and the flag byte at +`0x20` | I |
| `0x7004c7404c` | third copy of the state initializer: zeroes the two pointer pairs and the flag byte at +`0x20` | I |
| `0x7004c7405c` | stores the callback pair at +0x0, the pair at +`0x10` and sets the valid flag at +`0x20` | I |
| `0x7004c74084` | calls through the function pointer pair at +0x0 when the valid flag at +`0x20` is set | I |
| `0x7004c740a8` | calls through the function pointer pair at +`0x10` when the flag at +`0x20` is set | I |
| `0x7004c740cc` | clears the byte at +`0x10` and the pointer pair at +0x0 | I |
| `0x7004c740d8` | same twelve-byte clear as `0x7004c740cc`: resets +`0x10` and the pair at +0x0 | I |
| `0x7004c740e4` | third copy of the clear: resets the byte at +`0x10` and the pointer pair at +0x0 | I |
| `0x7004c740f0` | returns the 64-bit field at +0x8 | C |
| `0x7004c740f8` | records the size at +`0x18` and the buffer pointer at +0x0, setting the valid flag at +`0x10` | I |
| `0x7004c74120` | copies `x2` bytes into the buffer at +0x0 after a bounds check, reporting failure to `nn::diag::detail` | C |
| `0x7004c74190` | duplicate setter: stores the size at +`0x18` and the pointer at +0x0, flagging +`0x10` | I |
| `0x7004c741b8` | copies `x2` bytes into the buffer at +0x0 and tail-calls `nn::image::GetBitDepth` | C |
| `0x7004c74220` | maps a bit-depth code to its bit count via the table at +`0x714`, else `nn::detail::UnexpectedDefaul`... | C |
| `0x7004c74250` | maps a channel-layout code to its channel count via the table at +`0x754`, else `nn::detail::Unexpec`... | C |
| `0x7004c74280` | computes an Adler-32 checksum over `x2` bytes at `x1`, starting from the value in `x0` | C |
| `0x7004c74640` | forwards to nnutilZlib_adler32_z with the length narrowed to 32 bits | C |
| `0x7004c74650` | combines two Adler-32 checksums weighted by the second block's length | C |
| `0x7004c74720` | 64-bit variant of the Adler-32 combine, same constants and weighting | C |
| `0x7004c747f0` | returns the CRC-32 lookup table located at +`0x794` | C |
| `0x7004c74800` | computes a CRC-32 over `x2` bytes at `x1` starting from `x0`, peeling unaligned bytes first | C |
| `0x7004c74c20` | forwards to nnutilZlib_crc32_z with the length narrowed to 32 bits | C |
| `0x7004c74c30` | 64-bit CRC-32 combine of two checksums over a 64-bit second length | C |
| `0x7004c74d00` | CRC-32 combine of two checksums weighted by the second block's length | C |
| `0x7004c74dd0` | generates the CRC-32 combine operator for `x0` zero bytes | C |
| `0x7004c74e70` | 32-bit version of the CRC-32 combine operator generator | C |
| `0x7004c74f10` | applies a precomputed combine operator to two CRC-32 values | C |
| `0x7004c74f60` | forwards to nnutilZlib_deflateInit2_ with level 8, window 15, memLevel 8 and the default strategy | C |
| `0x7004c74f80` | initialises a zlib deflate stream from the version, level, window and memory arguments | C |
| `0x7004c75270` | frees a deflate stream's working memory and marks the stream closed | C |
| `0x7004c753a0` | resets a deflate stream through deflateResetKeep and clears its window with memset | C |
| `0x7004c75470` | loads a preset dictionary into the deflate window and updates the checksum | C |
| `0x7004c756c0` | emits a compressed block from the window at +`0x50` and folds the data into the adler32 and crc32 c... | I |
| `0x7004c75aa0` | copies the current dictionary out of the deflate window with memcpy | C |
| `0x7004c75ba0` | resets the stream state while keeping the window: checksums, tables and status fields | C |
| `0x7004c75cb0` | attaches a gzip header to the deflate stream when the wrapper allows it | C |
| `0x7004c75d40` | reports how many bits and bytes are still pending in the deflate stream | C |
| `0x7004c75de0` | inserts up to `x1` bits into the deflate output at the given bit position | C |
| `0x7004c75f30` | changes the compression level and strategy of a running deflate stream | C |
| `0x7004c76130` | main deflate entry: runs the level-specific compressor over the stream and returns the zlib status | C |
| `0x7004c76f90` | writes a stored-block header into the pending bit buffer at +`0x78` | I |
| `0x7004c77070` | sets the internal tuning parameters of a deflate stream | C |
| `0x7004c77100` | returns an upper bound on the compressed size for a source length of `x1` | C |
| `0x7004c77290` | flushes pending bits and copies buffered output into the caller's next_out buffer, updating avail... | I |
| `0x7004c77330` | deflate stored mode: copies raw bytes from the window into stored blocks while updating the check... | I |
| `0x7004c77a30` | fast deflate path: finds matches in the window and hands the finished block to `_tr_flush_block` | I |
| `0x7004c77d90` | slow deflate path: lazy match search over the window at +`0xdb8` feeding `_tr_flush_block` | I |
| `0x7004c782f0` | deep-copies a deflate stream, duplicating its window and pending buffers | C |
| `0x7004c78530` | huffman-only deflate path: emits literal blocks and re-runs the match helper `0x7004c791f0` | I |
| `0x7004c78ad0` | second literal-only deflate variant: builds blocks over the window at +`0xdb8` through `0x7004c791f0` | I |
| `0x7004c791f0` | longest-match search: compares window strings at +`0x60`/+`0xac` and returns the best match length | I |
| `0x7004c79440` | initialises a zlib inflateBack state for the caller's window and callbacks | C |
| `0x7004c79550` | inflateBack: decompresses a raw deflate stream through the caller's input and output callbacks | C |
| `0x7004c7a6d0` | releases an inflateBack state through the stream's zfree callback | C |
| `0x7004c7a730` | inflate_fast: decodes literal/length and distance pairs straight from the bit buffer | C |
| `0x7004c7aee0` | resets the inflate state without discarding the window: bit counters, checks and mode | C |
| `0x7004c7af80` | resets an inflate stream to its start state, clearing the window too | C |
| `0x7004c7b060` | resets an inflate stream and applies a new window-bits setting | C |
| `0x7004c7b140` | initialises an inflate stream for a given window size and wrapper type | C |
| `0x7004c7b310` | nnutilZlib_inflateInit2_ wrapper for zlib format: sets window bits 0xf and `x3` = `x2`, then tail-cal... | C |
| `0x7004c7b320` | nnutilZlib_inflatePrime: NULL-checks the state words at +`0x40`/+`0x48`/+`0x38`, then shifts new bits i... | C |
| `0x7004c7b3d0` | nnutilZlib_inflate: the inflate state machine, driving inflate_table and inflate_fast over a 7872... | C |
| `0x7004c7d290` | nnutilZlib_inflateEnd: frees the inflate state after checking +`0x40`/+`0x48`/+`0x38`, bailing out when... | C |
| `0x7004c7d330` | nnutilZlib_inflateGetDictionary: copies the current window out of the state at +`0x38` with memcpy | C |
| `0x7004c7d410` | nnutilZlib_inflateSetDictionary: checks the state at +`0x38`, adler32s the dictionary and memcpys i... | C |
| `0x7004c7d630` | nnutilZlib_inflateGetHeader: attaches the gzip header object `x1` to the state and clears its done... | C |
| `0x7004c7d690` | nnutilZlib_inflateSync: scans for the next sync marker, then writes `0x3f3f` into the state words a... | C |
| `0x7004c7d9e0` | nnutilZlib_inflateSyncPoint: returns 1 when the inflate state sits exactly on a sync point, else 0 | C |
| `0x7004c7da50` | nnutilZlib_inflateCopy: deep-copies the inflate state `x1` into `x0`, duplicating the window with memcpy | C |
| `0x7004c7dc30` | nnutilZlib_inflateUndermine: stores 1 into the distrust flag at +`0x1be8` of the inflate state | C |
| `0x7004c7dc90` | nnutilZlib_inflateValidate: clears bit 2 of the check mask and stores it back at +`0x10` | C |
| `0x7004c7dd00` | nnutilZlib_inflateMark: builds the progress mark from the two byte counters of the inflate state | C |
| `0x7004c7dd90` | nnutilZlib_inflateCodesUsed: returns the used code count as (`x9` - `x8 - 0x558`) rotated right by 2 | C |
| `0x7004c7ddf0` | nnutilZlib_inflate_table: builds one Huffman decode table, writing `x10` to `x3` and `x9` to `x8` after 4... | C |
| `0x7004c7e4b0` | nnutilZlib__tr_init: points the tree pointers at +`0xb68`/+`0xb70`/+`0xb80`/+`0xb98` into the stream and... | C |
| `0x7004c7e500` | deflate init_block helper: zeroes the 16-bit counter pairs at +`0xd4`/+`0xd8` up to `0x478`, then +`0x17`... | I |
| `0x7004c7e600` | nnutilZlib__tr_stored_block: pads the bit buffer, emits a stored-block header, then memcpys `x2` by... | C |
| `0x7004c7e780` | nnutilZlib__tr_flush_bits: writes the pending bits at +`0x1730` through the output pointer and decr... | C |
| `0x7004c7e810` | nnutilZlib__tr_align: appends the empty static block (2 bits then a 7-bit code) and flushes it, u... | C |
| `0x7004c7e980` | nnutilZlib__tr_flush_block: chooses the block type, calls the tree builder and block writers, and... | C |
| `0x7004c7f290` | deflate build_tree: builds one Huffman tree from the frequency table in `x1` and stores the code le... | I |
| `0x7004c7fb30` | deflate compress_block: encodes the buffered symbols through the tables at +`0xdb8`/+`0xdc0` into the... | I |
| `0x7004c7ff30` | nnutilZlib__tr_tally: appends one symbol to the block buffers at +`0x1700` and reports whether the... | C |
| `0x7004c7fff0` | deflate send_tree: writes the run-length-coded code lengths of the tree at `x1` into the output bits | I |

</details>
<details>
<summary><code>0x7004c80000</code> – <code>0x7004cbffff</code> · 1,486 functions</summary>

| Address | Role | Tag |
|---|---|---|
| `0x7004c80520` | nnutilZlib_zlibVersion: returns the address of the compiled version string at `x0 + 0xf72` | C |
| `0x7004c80530` | nnutilZlib_zlibCompileFlags: returns the constant compile-feature mask `0xa9` | C |
| `0x7004c80540` | nnutilZlib_zError: maps the error code in `x0` to a message pointer read from a table at +`0xdb0` | C |
| `0x7004c80570` | malloc shim taking a count and a size: computes `x0` = `x1` * `x2` and tail-calls malloc | C |
| `0x7004c80580` | free forwarder: tail-jumps to free with `x0` unchanged | C |
| `0x7004c80590` | `nn::util::ReferSymbol` link anchor for NintendoSDK_libz: passes `x0 + 0x674` and tail-calls ReferSymbol | C |
| `0x7004c805a0` | `nn::util::pmr` accessor: one-time-initialises the guarded singleton through `__cxa_guard` and return... | C |
| `0x7004c805f4` | empty vtable stub at slot 0 of `0x70057415c0`: 7 lines, no operations, 2 unreachable trap sites | I |
| `0x7004c80600` | `nn::util::pmr` initialiser: creates the guarded resource, keeps it in the +`0xe0`/+`0xe8` statics and... | C |
| `0x7004c806a0` | `nn::util::pmr` initialiser variant: builds and stores the resource object, releasing the one-time... | C |
| `0x7004c807f8` | operator delete tail thunk: 4-byte wrapper used as a deleter function pointer | C |
| `0x7004c807fc` | allocation helper: tail-calls operator new for sizes up to `0x10`, else aligns the request and uses... | I |
| `0x7004c80888` | aligned free helper: checks the `x1`/`x3` guards, loads the stored pointer at (`x2` + `x0` + 7) & ~7 and... | I |
| `0x7004c808ac` | equality predicate: returns 1 when `x0` equals `x1`, otherwise 0 | I |
| `0x7004c808c0` | `nn::util::Base64` encode/decode core: branches on the mode in `x4`, picks an alphabet, NUL-terminate... | C |
| `0x7004c80bc0` | `nn::util::Base64` wrapper: moves `x4` into `x5` and tail-calls the shared Base64 routine | C |
| `0x7004c80bd0` | `nn::util::Base64` variant: converts using the alphabets at +`0xe88` and +`0xf08`, clearing the result... | C |
| `0x7004c80e2c` | `nn::util::BinaryFileHeader` match test: compares the signature at +0x0, the bytes +0x9/+0xa/+0xe a... | C |
| `0x7004c80e68` | `nn::util::BinaryFileHeader:` returns 1 when the 64-bit signature at +0x0 equals `x1` | C |
| `0x7004c80e78` | `nn::util::BinaryFileHeader:` compares the 16-bit version at +0xa with `x1` and the byte at +0x9 with `x2` | C |
| `0x7004c80e90` | `nn::util::BinaryFileHeader:` reads the 16-bit field at +0xc and returns 1 when field + `0x101` is zero | C |
| `0x7004c80ea0` | `nn::util::BinaryFileHeader:` tests `x9` against 1 << the alignment byte at +0xe and returns 1 when t... | C |
| `0x7004c80eb8` | `nn::util::BinaryFileHeader:` reads the 16-bit field at +0xc, adds 2 and returns 1 when the sum is... | C |
| `0x7004c80ec8` | `nn::util::BinaryFileHeader:` returns the alignment size 1 << the exponent byte at +0xe | C |
| `0x7004c80ed8` | `nn::util::BinaryFileHeader:` returns the low flag bit of the 16-bit word at +`0x14` | C |
| `0x7004c80ee4` | `nn::util::BinaryFileHeader:` sets bit 0 of the flags at +`0x14` from `x1` and stores the 16-bit result... | C |
| `0x7004c80ef4` | `nn::util::BinaryFileHeader:` writes the 16-bit value `x1` into +0xc | C |
| `0x7004c80efc` | `nn::util::BinaryFileHeader:` writes the constant `0x40` into the byte at +0xf | C |
| `0x7004c80f08` | `nn::util::BinaryFileHeader:` returns the 32-bit word at +`0x1c` | C |
| `0x7004c80f10` | `nn::util::BinaryFileHeader:` stores `x1` into the 32-bit word at +`0x1c` | C |
| `0x7004c80f18` | `nn::util::BinaryFileHeader:` derives the alignment exponent from `x1` (rbit then clz) and writes it... | C |
| `0x7004c80f28` | `nn::util::BinaryFileHeader:` returns strlen of the name at `x0` + the offset in +`0x10`, or NULL when... | C |
| `0x7004c80f74` | `nn::util::BinaryFileHeader:` stores `x1` - `x0` as the 32-bit name offset at +`0x10`, or 0 when `x1`'s poi... | C |
| `0x7004c80f90` | `nn::util::BinaryFileHeader:` resolves the 32-bit offset at +`0x18` against `x0`, returning NULL when i... | C |
| `0x7004c80fa4` | `nn::util::BinaryFileHeader:` stores `x1` - `x0` into the 32-bit offset at +`0x18`, writing 0 for a NULL... | C |
| `0x7004c80fb8` | `nn::util::BinaryFileHeader:` resolves the 16-bit offset at +`0x16` against `x0`, returning NULL when i... | C |
| `0x7004c80fcc` | `nn::util::BinaryFileHeader:` second getter resolving the 16-bit offset at +`0x16` against `x0` | C |
| `0x7004c80fe0` | `nn::util::BinaryFileHeader` block search: walks the chain starting at the +`0x16` offset looking for... | C |
| `0x7004c81030` | `nn::util::BinaryBlockHeader` chain walk: steps by the size at +0x4 and returns the block whose tag... | C |
| `0x7004c81060` | `nn::util::BinaryFileHeader:` const form of the +`0x16` block search, returning the block tagged `x1` o... | C |
| `0x7004c810b0` | `nn::util::BinaryBlockHeader:` second instance of the +0x4 chain walk matching the block tag agains... | C |
| `0x7004c810e0` | `nn::util::BinaryFileHeader:` writes `x1` - `x0` into the 16-bit block offset at +`0x16` | C |
| `0x7004c810f4` | `nn::util::BinaryBlockHeader:` returns the next block `x0` + the size at +0x4, or NULL when that size... | C |
| `0x7004c81108` | `nn::util::BinaryBlockHeader:` second next-block getter, adding the size at +0x4 to `x0` | C |
| `0x7004c8111c` | `nn::util::BinaryBlockHeader:` returns the 32-bit size field at +0x8 | C |
| `0x7004c81124` | `nn::util::BinaryBlockHeader:` stores `x1` - `x0` into the 32-bit size field at +0x4 | C |
| `0x7004c81138` | `nn::util::BinaryBlockHeader:` stores `x1` into the 32-bit field at +0x8 | C |
| `0x7004c81140` | `nn::util::RelocationTable:` stores the pointer `x1` at +0x0 | C |
| `0x7004c81148` | `nn::util::RelocationTable:` returns the pointer stored at +0x0 | C |
| `0x7004c81150` | `nn::util::RelocationTable:` returns `x1` plus the 32-bit offset stored at +0x8 | C |
| `0x7004c8115c` | `nn::util::RelocationTable:` returns +0x0 minus the +0x8 offset, or `x1` when the pointer at +0x0 is... | C |
| `0x7004c81174` | `nn::util::RelocationTable:` returns the 32-bit count at +0xc | C |
| `0x7004c81180` | `nn::util::RelocationTable` apply: walks the `0x18`-byte entries and sets bit 0 of the section flags... | C |
| `0x7004c812e0` | `nn::util::RelocationTable` revert: walks the same `0x18`-byte entries and clears bit 0 of the flags... | C |
| `0x7004c81434` | `nn::util::RelocationTable:` returns the address of entry `x1` of the `0x18`-byte table, biased to +`0x10` | C |
| `0x7004c81444` | `nn::util::RelocationTable:` second index helper computing `x0` + `x1` * `0x18` + `0x10` | C |
| `0x7004c81454` | `nn::util::RelocationTable:` stamps the 4-byte signature `0x544c525f` at +0x0 | C |
| `0x7004c81464` | `nn::util::RelocationTable:` address arithmetic on the `0x18`-byte entries, biasing the 8-scaled inde... | C |
| `0x7004c8147c` | `nn::util::StringPool:` returns the 32-bit offset at +`0x10` | C |
| `0x7004c81484` | `nn::util::StringPool:` stores `x1` into the 32-bit offset at +`0x10` | C |
| `0x7004c8148c` | `nn::util::StringPool:` stamps the 4-byte signature `0x5254535f` at +0x0 | C |
| `0x7004c8149c` | `nn::util::BitArray:` clears the backing words, memsetting (bits at +0x8 + `0x3f`) / `0x40` words | C |
| `0x7004c8150c` | `nn::util::BitArray:` second clear helper, memsetting the rounded-up word count with a zero fill | C |
| `0x7004c81560` | `nn::util::BitArray:` clears every word in range and masks the last partial word with ~`x11` | C |
| `0x7004c81620` | `nn::util::BitArray:` reduces the words with the `0xf0f0` per-byte mask and adds the accumulated byte... | C |
| `0x7004c81720` | `nn::util::BitArray` predicate: loads the first word through +0x0 and compares it with the mask, re... | C |
| `0x7004c81780` | `nn::util::BitArray` all-zero test: walks the words from the last one down, reporting whether any b... | C |
| `0x7004c817f0` | `nn::util::BitArray:` walks the 8-byte words counted at +0x8 of `x1` (comparison helper) | C |
| `0x7004c81840` | `nn::util::BitArray:` second copy of the 8-byte word walk over `x1`'s +0x8 word count | C |
| `0x7004c81890` | `nn::util::BitArray:` third 8-byte word walk over `x1`'s word count, used by another operator overload | C |
| `0x7004c818e0` | `nn::util::BitArray` assignment: copies `x1`'s words into the buffer pointer at `x0`+0x0, masking the f... | C |
| `0x7004c819b0` | `nn::util::BitArray` range clear: writes zero over the words from bit `x2`/`0x40` up to the rounded siz... | C |
| `0x7004c81c00` | `nn::util::BitArray` cross-word shift: walks words from `x2`/`0x40` to the end moving bits by the `x2` &... | C |
| `0x7004c81d80` | `nn::util::BitArray` comparison: loads the words of both arrays (`x0` and `x1`) and reports whether the... | C |
| `0x7004c81e00` | `nn::util::CompressZlib:` window bits 0xf, memLevel 8 and the stack level, then the shared compress... | C |
| `0x7004c81e40` | `nn::util` compress core: deflateInit2_ with the version string, one deflate run, deflateEnd, retur... | C |
| `0x7004c81f70` | `nn::util::CompressZlib` overload: level from `x29 + 0x10` with window bits 0xf, forwarded to the sha... | C |
| `0x7004c81fa0` | `nn::util::CompressGzip:` window bits `0x1f`, memLevel 8 and the stack level, then the shared compres... | C |
| `0x7004c81fe0` | `nn::util::CompressGzip` overload: gzip window bits `0x1f` with the level taken from `x29 + 0x10` | C |
| `0x7004c82010` | `nn::util::CompressDeflate:` raw deflate window bits from `x8`, memLevel 8, then the shared compress... | C |
| `0x7004c82050` | `nn::util::CompressDeflate` overload: level from `x29 + 0x10` and window bits from `x9`, into the compr... | C |
| `0x7004c82080` | size helper: multiplies `x1` by `x2`, rounds it with clz bit tricks and stores the result word at +0x0 | I |
| `0x7004c820e4` | empty stub: 7 generated lines, 12-byte span, 2 trap sites and no operations at all | I |
| `0x7004c820f0` | `nn::util::GetCountryFromIso31661Alpha2:` validates two A-Z letters in `x1` and writes the table's co... | C |
| `0x7004c821a0` | `nn::util::GetGzipDecompressedSize:` returns the 32-bit ISIZE word 4 bytes before the end of the bu... | C |
| `0x7004c821b0` | `nn::util::DecompressZlib:` sets window bits 0xf and tail-calls the shared decompress core | C |
| `0x7004c821c0` | `nn::util` decompress core: inflateInit2_, inflate, inflateEnd, returning a one-bit success flag | C |
| `0x7004c822c0` | `nn::util::DecompressGzip:` sets window bits `0x1f` and tail-calls the shared decompress core | C |
| `0x7004c822d0` | `nn::util::DecompressDeflate:` tail-calls the shared decompress core with the caller's window bits | C |
| `0x7004c822d8` | `nn::util::IntrusiveDicNode:` resets the node, clearing the key words and pointing the +`0x18`/+`0x20`... | C |
| `0x7004c8238c` | `nn::util::IntrusiveDicNode:` tests bit `x1` of the node's key bytes at +0x0 and returns 0 or 1 | C |
| `0x7004c823c4` | `nn::util::IntrusiveDicNode:` inserts node `x0` into the tree, comparing the key at +0x0 and linking... | C |
| `0x7004c824b0` | `nn::util::IntrusiveDicNode:` compares two nodes' key lengths, storing the resolved length at +`0x10`... | C |
| `0x7004c82580` | `nn::util::detail` tree walk: follows the +`0x20` links while comparing the lengths at +`0x10` | C |
| `0x7004c82600` | `nn::util::detail` insertion: compares the prefix lengths at +`0x10` and links the new node through +... | C |
| `0x7004c82770` | `nn::util::detail` relink: rewrites the +`0x18` sibling links after comparing the key bytes at +0x0 | C |
| `0x7004c828f0` | `nn::util::detail` root descent: walks the +`0x20` parent chain to the root, then follows +0x0 slots... | C |
| `0x7004c82930` | `nn::util::detail` prefix match: walks the key bytes at +0x8 with the inverted mask in `x11` and upda... | C |
| `0x7004c82a10` | `nn::util::detail:` second, shorter prefix-match walk over the key bytes at +0x8 | C |
| `0x7004c82a8c` | `nn::util::MessagePackReader:` stores the input buffer pointer `x1` at +0x0 | C |
| `0x7004c82a94` | `nn::util::MessagePackReader:` tail-forwards to `nn::util::detail` with `x1` loaded from +0x0 | C |
| `0x7004c82aa4` | `nn::util::MessagePackWriter:` stores the output buffer pointer `x1` at +0x0 | C |
| `0x7004c82aac` | `nn::util::MessagePackWriter:` returns the written size as the difference of the two pointers at +0x8 | C |
| `0x7004c82abc` | `nn::util::MessagePackWriter:` tail-forwards the writer at +0x0 to `f_70052316e0` in `nn::util::detail` | C |
| `0x7004c82ac4` | `nn::util::MessagePackWriter:` loads the writer at +0x0 and tail-jumps to `f_7005231700` (`nn::util::d`... | C |
| `0x7004c82acc` | `nn::util::MessagePackWriter` packer: tail-call to `f_7005231710` with the writer pointer from +0x0 | C |
| `0x7004c82ad4` | `nn::util::detail` value packer reached from MessagePackWriter: writer from +0x0, tail `f_7005231730` | C |
| `0x7004c82adc` | `nn::util::MessagePackWriter:` forwards to `f_7005231740` after loading the writer at +0x0 | C |
| `0x7004c82ae4` | `nn::util::MessagePackWriter:` one-instruction forwarder to `f_7005231750` in `nn::util::detail` | C |
| `0x7004c82aec` | `nn::util::MessagePackWriter:` passes the writer at +0x0 to `f_7005231760` (`nn::util::detail`) | C |
| `0x7004c82af4` | `nn::util::MessagePackWriter:` tail-forwards the writer at +0x0 to `f_7005231780` in `nn::util::detail` | C |
| `0x7004c82afc` | `nn::util::MessagePackWriter:` loads +0x0 and tail-jumps to `f_70052317a0` (`nn::util::detail`) | C |
| `0x7004c82b04` | `nn::util::MessagePackWriter` packer thunk: writer pointer from +0x0, tail `f_70052317b0` | C |
| `0x7004c82b0c` | `nn::util::MessagePackWriter:` forwards to `f_70052317c0` in `nn::util::detail` with the writer from +0x0 | C |
| `0x7004c82b14` | `nn::util::MessagePackWriter:` tail-call thunk to `f_70052317d0` (`nn::util::detail`) | C |
| `0x7004c82b1c` | `nn::util::MessagePackWriter:` loads the writer at +0x0 and forwards to `f_70052317e0` | C |
| `0x7004c82b24` | `nn::util::MessagePackWriter:` thunk to `f_70052317f0` taking the writer at +0x0 | C |
| `0x7004c82b2c` | `nn::util::MessagePackWriter:` tail-forwards the writer at +0x0 to `f_7005231810` in `nn::util::detail` | C |
| `0x7004c82b34` | `nn::util::MessagePackWriter:` loads +0x0 and tail-jumps to `f_7005231820` (`nn::util::detail`) | C |
| `0x7004c82b3c` | `nn::util::MessagePackWriter` packer thunk: writer from +0x0, tail `f_7005231830` | C |
| `0x7004c82b44` | `nn::util::MessagePackWriter:` forwards to `f_7005231840` in `nn::util::detail` with the writer at +0x0 | C |
| `0x7004c82b4c` | `nn::util::MessagePackWriter:` tail-call thunk to `f_7005231860` in `nn::util::detail` | C |
| `0x7004c82b54` | `nn::util::MessagePackWriter:` loads the writer at +0x0 and forwards to `f_7005231880` | C |
| `0x7004c82b5c` | `nn::util::MessagePackWriter:` thunk to `f_7005231890` taking the writer at +0x0 | C |
| `0x7004c82b64` | `nn::util::MessagePackWriter:` tail-forwards the writer at +0x0 to `f_70052318b0` in `nn::util::detail` | C |
| `0x7004c82b6c` | `nn::util::MessagePackWriter:` loads +0x0 and tail-jumps to `f_70052318c0` (`nn::util::detail`) | C |
| `0x7004c82b74` | `nn::util::MessagePackWriter` packer thunk: writer from +0x0, tail `f_70052318d0` | C |
| `0x7004c82b7c` | `nn::util::MessagePackWriter:` forwards to `f_70052318e0` in `nn::util::detail` with the writer from +0x0 | C |
| `0x7004c82b84` | `nn::util::MessagePackWriter:` tail-call thunk to `f_70052318f0` in `nn::util::detail` | C |
| `0x7004c82b8c` | `nn::util::MessagePackWriter:` loads the writer at +0x0 and forwards to `f_7005231900` | C |
| `0x7004c82b94` | `nn::util::MessagePackWriter:` thunk to `f_7005231920` taking the writer at +0x0 | C |
| `0x7004c82b9c` | `nn::util::MessagePackWriter:` tail-forwards the writer at +0x0 to `f_7005231930` in `nn::util::detail` | C |
| `0x7004c82ba4` | `nn::util::MessagePackWriter:` loads +0x0 and tail-jumps to `f_7005231940` (`nn::util::detail`) | C |
| `0x7004c82bac` | `nn::util::MessagePackWriter` packer thunk: writer from +0x0, tail `f_7005231950` | C |
| `0x7004c82bb4` | `nn::util::MessagePackWriter:` forwards to `f_7005231960` in `nn::util::detail` with the writer at +0x0 | C |
| `0x7004c82bbc` | `nn::util::MessagePackWriter:` tail-call thunk to `f_7005231970` in `nn::util::detail` | C |
| `0x7004c82bc4` | `nn::util::MessagePackWriter:` loads the writer at +0x0 and forwards to `f_7005231990` | C |
| `0x7004c82bcc` | `nn::util::MessagePackWriter:` thunk to `f_70052319b0` taking the writer at +0x0 | C |
| `0x7004c82bd4` | `nn::util::MessagePackWriter:` 8-line forwarder to `f_70052319d0` in `nn::util::detail` | C |
| `0x7004c82be0` | register-preserving tail dispatch: jumps to the function pointer in `x2` with `x0` and `x2` untouched | I |
| `0x7004c82bf0` | second register-preserving tail dispatch to the pointer in `x2`, 16-byte body with one trap site | I |
| `0x7004c82c00` | dispatch helper: calls through `x8` with `x0` = `x1 + 0x10`, then stores `x19` into the first word of the... | I |
| `0x7004c82c30` | destructor thunk: subtracts `0x10` from `x1` and tail-dispatches through the pointer in `x2` | I |
| `0x7004c82c50` | returns the pointer stored `0x10` bytes before `x0`, i.e. the enclosing object of a member pointer | I |
| `0x7004c82c60` | `nn::util::InitializeOscBundleParser:` validates 4-byte alignment and length >= `0x10`, reads the fir... | C |
| `0x7004c82d00` | `nn::util::GetOscBundleTimeTag:` assembles the 64-bit OSC timetag from the bswapped seconds at +0x8... | C |
| `0x7004c82d40` | `nn::util::GetOscBundlePacketBuffer:` bounds-checks index + 4 against the size at +0x8 and yields t... | C |
| `0x7004c82d90` | `nn::util::AdvanceOscBundleParserPacketIndex:` reads the bswapped packet size at the cursor and adv... | C |
| `0x7004c82dd0` | `nn::util::GetOscMessageArgumentTypeTag:` returns the type tag byte at the parser cursor +`0x14` | C |
| `0x7004c82df0` | `nn::util::GetOscMessageArgumentAsInt32:` byte-swaps the 32-bit argument at the cursor +`0x10` | C |
| `0x7004c82e20` | `nn::util::GetOscMessageArgumentAsInt64:` rebuilds the 64-bit argument from the big-endian bytes at... | C |
| `0x7004c82e90` | `nn::util::GetOscMessageArgumentAsFloat:` byte-swaps the 32-bit argument into the float return regi... | C |
| `0x7004c82ec0` | `nn::util::GetOscMessageArgumentAsDouble:` rebuilds the eight big-endian bytes at the cursor and re... | C |
| `0x7004c82f30` | `nn::util::GetOscMessageArgumentAsChar:` returns the single byte argument at the cursor +`0x10` | C |
| `0x7004c82f50` | `nn::util::GetOscMessageArgumentAsString:` returns buffer + the cursor offset +`0x10` as the string p... | C |
| `0x7004c82f70` | `nn::util::GetOscMessageArgumentAsBlob:` returns the blob pointer at the cursor and its bswapped 32... | C |
| `0x7004c82fb0` | `nn::util::GetOscMessageArgumentAsTimeTag:` assembles the 64-bit timetag from the bytes after the c... | C |
| `0x7004c83010` | `nn::util::GetOscMessageArgumentAsColor:` returns the 32-bit colour word at the cursor +`0x10` | C |
| `0x7004c83030` | `nn::util::GetOscMessageArgumentAsMidiMessage:` returns the 32-bit MIDI word at the cursor +`0x10` | C |
| `0x7004c83050` | `nn::util::AdvanceOscMessageParserArgumentIndex:` sizes the argument from its type tag, uses strlen... | C |
| `0x7004c83100` | `nn::util::InitializeOscMessageParser:` validates the pattern (first byte `0x2f`) and stores the pars... | C |
| `0x7004c831f0` | `nn::util::ResDic:` 235-line dictionary walk over the count at +0x4 and the `0x18`-byte entries from... | C |
| `0x7004c83510` | `nn::util::ResDic` lookup: compares the keys at +0x8 of `x0` and `x1` to find the matching dictionary e... | C |
| `0x7004c835d0` | `nn::util::SwapEndian:` byte-swaps the 16-bit table entries of `x1` (count at +0x4) while copying the... | C |
| `0x7004c83680` | `nn::util::SwapEndian` for a resource file: skips the header via +`0x14`, swaps the string pool throu... | C |
| `0x7004c83770` | `nn::util::InitializeStreamingCompressZlibContext:` zeroes +`0x80`/+`0x18`, stores the buffers at +`0x50`... | C |
| `0x7004c837e0` | `nn::util::InitializeStreamingCompressZlibContext` second entry: same zlib setup with the buffers s... | C |
| `0x7004c83860` | `nn::util::InitializeStreamingCompressGzipContext:` zeroes the context and calls deflateInit2_ with... | C |
| `0x7004c838d0` | `nn::util::InitializeStreamingCompressGzipContext` second entry: deflateInit2_ for gzip with the bu... | C |
| `0x7004c83950` | `nn::util::InitializeStreamingCompressDeflateContext:` raw deflate setup with `x4` = 8 after zeroing... | C |
| `0x7004c839c0` | `nn::util::InitializeStreamingCompressDeflateContext` second entry, deflateInit2_ with the buffers... | C |
| `0x7004c83a40` | `nn::util::StreamingCompressGzip` thunk: tail-calls the shared streaming-compress body `f_7004c83a50` | C |
| `0x7004c83a50` | `nn::util::StreamingCompressGzip` body: checks the finished flag at +`0x80`, runs deflate and deflate... | C |
| `0x7004c83b80` | `nn::util::StreamingCompressGzip` reentry thunk: tail-calls `f_7004c83a50`, whose only caller it is | C |
| `0x7004c83b90` | `nn::util::StreamingCompressGzip` thunk with no callers in this batch: tail-calls `f_7004c83a50` | C |
| `0x7004c83ba0` | `nn::util::InitializeStreamingDecompressZlibContext:` zeroes the context (`ST8[x0 + 0x80]`, ST32[`x0` +... | C |
| `0x7004c83c10` | `nn::util::InitializeStreamingDecompressGzipContext:` the same context clear plus inflateInit2_ cal... | C |
| `0x7004c83c80` | `nn::util::InitializeStreamingDecompressDeflateContext:` raw-deflate variant of the context clear a... | C |
| `0x7004c83cf0` | `nn::util::StreamingDecompressZlib:` 16-byte entry that tail-calls the shared inflate loop `f_7004c8`... | C |
| `0x7004c83d00` | shared inflate loop behind the three `nn::util` StreamingDecompress entries: reads the flag at `x6`+0... | C |
| `0x7004c83e30` | `nn::util::StreamingDecompressGzip:` 16-byte tail into the shared inflate loop `f_7004c83d00` | C |
| `0x7004c83e40` | `nn::util::StreamingDecompressDeflate:` tail-calls `f_7004c83d00`, the one inflate loop all three Str... | C |
| `0x7004c83e50` | `nn::util::Memmem:` rejects `x1` shorter than the needle `x3`, then scans; returns 0 through L_7004c83ec8 | C |
| `0x7004c83ed4` | `nn::util::StringBuilder` construction: stores buffer `x1` and capacity `x2` at +0x0/+0x8, writes the N... | C |
| `0x7004c83eec` | `nn::util::StringBuilder` reset: NULs the byte at the stored buffer and puts the length back to 0 a... | C |
| `0x7004c83f04` | `nn::util::StringBuilder` init overload: same field setup as `0x7004c83ed4` (`x1`/`x2` pair, NUL at `x1`, +... | C |
| `0x7004c83f1c` | `nn::util::StringBuilder` append(char): tests `x8` + 1 against the capacity at +0x8, stores `x1` at buf... | C |
| `0x7004c83f50` | `nn::util::StringBuilder` append(const char*): loops the bytes at `x1` up to the NUL, appending each... | C |
| `0x7004c83fa8` | `nn::util::StringBuilder` format-append: spills `x2`..`x7` into a stack va_list and calls `nn::util::VSN`... | C |
| `0x7004c84058` | `nn::util::StringBuilder` format-append tail: takes `x0` = buf + len and `x1` = capacity - len from +0x... | C |
| `0x7004c840d0` | `nn::util::StringBuilder` append(char) copy (trap=3): capacity test at +0x8, `ST8[buf + len]` = `x1`, l... | C |
| `0x7004c84110` | `nn::util::StringBuilder` append(const char*) copy: walks `x1` byte by byte while the capacity at +0x... | C |
| `0x7004c84168` | `nn::util::StringBuilder` finish: NUL-terminates at buf+len, sets the flag byte at +`0x19` and return... | C |
| `0x7004c84184` | `nn::util::StringBuilder` state getter: returns the byte at +`0x18`; 8-byte body | C |
| `0x7004c8418c` | `nn::util::StringBuilder` buffer getter: returns the pointer stored at +0x0 | C |
| `0x7004c84194` | `nn::util::StringBuilder` length getter: returns the count at +`0x10`; 12-byte body with one trap | C |
| `0x7004c841a0` | `nn::util` UTF-8 decoder: dispatches on the lead byte into `f_7004c84630`/`f_7004c84750`/`f_7004c84840` a... | C |
| `0x7004c84630` | decoder helper for lead bytes near `0xcc`: writes 6, tables on (`x2` & `0xff`) - `0xcc` and advances the... | I |
| `0x7004c84750` | 3-byte decoder helper: writes 2, compares the lead byte to `0xc4`/`0xc5`/`0xc6` and adds the unit count... | I |
| `0x7004c84840` | 4-byte decoder helper: writes 3 and indexes a table at +`0xa3e` with (lead - `0xc7`) up to `0x11`, retu... | I |
| `0x7004c849b0` | continuation-byte writer: rejects values above 0xf, stores (`x1` / `0x80`) at buf+len and advances th... | I |
| `0x7004c849f0` | 3-byte encoder: needs 3 free bytes, writes the `0xde` lead and rolls the length at +`0x10` back when... | I |
| `0x7004c84a40` | 4-byte encoder twin with the `0xdf` lead and a 5-byte free-space test, returning 1 or 0 from `fsub64`... | I |
| `0x7004c84a90` | continuation writer with a room test: takes the low nibble of `x1`, rejects above 0xf, writes (`x1` /... | I |
| `0x7004c84b60` | continuation writer that ORs `x1` into the pending byte: checks `x1` <= 0xf and stores `ST8[x10 + x8]`... | I |
| `0x7004c84ba0` | 3-byte encoder with lead `0xdc` and a 3-byte free-space test; rolls +`0x10` back when the store does... | I |
| `0x7004c84bf0` | 4-byte encoder with lead `0xdd` and a 5-byte free-space test, returning 1 when 4 bytes fit | I |
| `0x7004c84c40` | continuation writer starting from the constant `0x90`: same `x1` <= 0xf gate, then 39 elided ops endi... | I |
| `0x7004c84d10` | decoder entry guard: bails on a null `x2` and when VerifyUtf8String rejects `x1`..`x2`, otherwise runs... | C |
| `0x7004c84db0` | copies at most `0x1f` bytes: bounds `x2` by `0x1f` and the free space at `x19`+0x8, then calls memcpy | C |
| `0x7004c84f30` | escape writer: needs (`x1` & `0xff`) + 2 bytes free, stores `x1` at buf+len and returns 1 or 0 by the r... | I |
| `0x7004c84f80` | 16-bit escape writer: reserves (`x1` & `0xffff`) + 3 bytes and stores the payload across the 10 elide... | I |
| `0x7004c84fe0` | 32-bit escape writer: reserves `x1` + 5 bytes and stores the record in the 9 elided ops | I |
| `0x7004c85040` | escaped-byte record: admits `x1` up to `0xff`, needs `x1` + 2 bytes and advances the length by 4 at the... | I |
| `0x7004c85150` | escaped run writer: bounds `x2` by `0xff`, needs `x2` + 2 bytes at `x19`+0x8, then memcpys the run | C |
| `0x7004c852b0` | escape writer keyed on `x2`: needs (`x2` & `0xff`) + 3 bytes free and writes `x1` at buf+len | I |
| `0x7004c85310` | 16-bit-keyed escape writer: (`x2` & `0xffff`) + 4 bytes of room, then `x1` goes at offset +2 of the record | I |
| `0x7004c85380` | 32-bit-keyed escape writer: reserves `x2` + 6 bytes and places `x1` at record offset +4 | I |
| `0x7004c853e0` | escaped run with a `0xff` bound: needs `x2` + 3 bytes, writes `x1` at offset +4 and sets +`0x10` to `x8` | I |
| `0x7004c85520` | long-form writer: bails when bit 7 of `x1` is set, checks `x3` - 1 against 0xf, then memcpys the payload | C |
| `0x7004c856a0` | writes the single constant byte `0xc0` at buf+len, bumps the length and returns 1 or 0 | I |
| `0x7004c856d0` | writes one boolean byte: picks `x10` from bit 0 of `x1`, stores it at buf+len and advances the length | I |
| `0x7004c85710` | byte-range guard: returns 0 unless `x1` fits below the count `x8`, else stores `x1` at buf+len and retu... | I |
| `0x7004c85750` | 2-byte sequence writer: needs 2 free bytes, stores `x1` at buf+len, using `0xd0` as the sequence cons... | I |
| `0x7004c857a0` | 3-byte sequence writer with the `0xd1` constant and a 3-byte room test | I |
| `0x7004c857f0` | 5-byte sequence writer with the `0xd2` constant and a 5-byte room test | I |
| `0x7004c85840` | 9-byte sequence writer with the `0xd3` constant and a 9-byte room test | I |
| `0x7004c85890` | tag writer: admits `x1` up to `0x9f` - `0x20` and the 76 elided ops store the value, returning 1 or 0 | I |
| `0x7004c85a00` | 2-byte writer with the `0xcc` constant: same room test and buf+len store, returning 1 or 0 | I |
| `0x7004c85a50` | 3-byte writer with the `0xcd` constant and a 3-byte room test, 8 ops elided | I |
| `0x7004c85aa0` | 5-byte writer with the `0xce` constant and a 5-byte room test | I |
| `0x7004c85af0` | 9-byte writer with the `0xcf` constant and a 9-byte room test | I |
| `0x7004c85b40` | 7-bit value writer: takes `x1` up to `0x7f` and stores the compact form in the 75 elided ops, returni... | I |
| `0x7004c85ca0` | sign dispatcher: tail-calls `f_7005231920` when bit 63 of `x1` is set, `f_7005231970` otherwise | I |
| `0x7004c85cb0` | 5-byte writer with the `0xca` constant, 8 elided ops, result from the 0x4 compare | I |
| `0x7004c85d00` | 9-byte writer with the `0xcb` constant and a 9-byte room test | I |
| `0x7004c85d50` | empty function, 8 lines: `nn::util::ReferSymbol` stub with 3 unreachable trap sites and no operations | C |
| `0x7004c85d60` | empty function, 8 lines: the nnutilReferSymbol C-linkage alias, 3 trap sites, no body | C |
| `0x7004c85d70` | `nn::util::ReferSymbol` forwarder: adds `0x6a5` to `x0` and tail-calls `f_7005231630` with the SDK versio... | C |
| `0x7004c85d80` | `nn::util::ReferSymbol` forwarder for the 64-bit build tag: `x0` += `0x6d7` then tail-calls `f_7005231630` | C |
| `0x7004c85d8c` | `nn::util::TinyMt` seeding: hashes the seed `x1` with shifts and multiplies, stores two words at +0x8... | C |
| `0x7004c85e28` | `nn::util::TinyMt` state check: tests the triple at +0x0/+0x8/+0xc for zero and stores `0x54` through... | C |
| `0x7004c86010` | `nn::util::TinyMt` seeder taking `x2`: writes the period constants into +0x0 and mixes through the 13... | C |
| `0x7004c86254` | TinyMt state updater: builds word offsets from `ROR64`(`x1`, 62) & `0x3fffffffc` and stores the sum of... | C |
| `0x7004c862e8` | the XOR twin of that TinyMt state update: same index math, storing (`x12` ^ word) at `ST32[x0 + x8]` | C |
| `0x7004c86378` | copies the 16-byte TinyMt state from `x0` to `x1` as two 8-byte pairs | C |
| `0x7004c86384` | the reverse copy: loads the 16-byte TinyMt state from `x1` and stores it at `x0` | C |
| `0x7004c86390` | TinyMt value generation: mixes +0x0/+0x4/+0x8/+0xc with the `0xff1f` constant and returns `x9` or `x10`... | C |
| `0x7004c86400` | bulk TinyMt generation: rounds (`x1` + 3) down to 4-byte alignment and memcpys the generated words... | C |
| `0x7004c865c0` | `nn::util::UriParser` clear: zeroes the eight 16-byte field pairs at +0x0..+`0x70` and the trailing b... | C |
| `0x7004c865f0` | `nn::util::UriParser` length helper: counts the bytes at `x1` up to `0x7ffffffe` and tail-calls f_70052... | C |
| `0x7004c86650` | `nn::util::UriParser` parse: clears the `0x80`-byte result and runs the scheme/authority helpers f_70... | C |
| `0x7004c86a10` | UriParser scheme check: needs at least 2 characters, folds the lead byte with `0xdf` and range-chec... | C |
| `0x7004c86ab0` | UriParser authority parse: records `x1` at +`0x10` and walks to `x2` through the helpers `f_7005231b00`/1... | C |
| `0x7004c86ca0` | UriParser path/query parse: stores `x1` at +`0x50` and scans to `x2`, calling `f_7004c875f0` and raising... | C |
| `0x7004c86e80` | UriParser query parse: only enters when the first byte at `x1` is `0x3f` (the question mark) and then... | C |
| `0x7004c86ff0` | UriParser fragment parse: only enters when the byte at `x1` is `0x23` (the hash sign) and then calls... | C |
| `0x7004c8710c` | empty function, 5 lines / 4 bytes: no operations, calls or strings between the heading and the ne... | I |
| `0x7004c87110` | UriParser user-information scan: walks `x8` to `x2` looking for the `0x40` byte (the at sign), returnin... | C |
| `0x7004c87240` | UriParser host span: bounds the length by `0xfc`, records `x1`..`x2` at +`0x30` and returns 0 when too long | C |
| `0x7004c873b0` | UriParser port parse: stores `x1`..`x2` at +`0x30` and scans for the colon byte `0x3a`, returning 1 only... | C |
| `0x7004c874e0` | UriParser IPv6 literal parse: stores `x1` at +`0x30` and looks for the closing bracket byte `0x5d` befo... | C |
| `0x7004c87590` | UriParser colon check: returns 1 when `x1` starts with byte `0x3a`, otherwise walks to `x2` and returns... | C |
| `0x7004c875f0` | shared UriParser character classifier: tests the byte in `x0` against the digit range (minus `0x30`,... | C |
| `0x7004c8765c` | `nn::util::UriPart` begin: returns the pointer stored at +0x0; 8-byte body | C |
| `0x7004c87664` | `nn::util::UriPart` length: returns end - begin from the pointer pair at +0x0 | C |
| `0x7004c87670` | `nn::util::UriPart` validity: combines the two words at +0x0 through nz() and returns 1 or 0 | C |
| `0x7004c87690` | `nn::util::UriPart` comparison with a C string: measures `x1` to its NUL under the `0x7ffffffe` cap and... | C |
| `0x7004c8772c` | `nn::util::UriPart` span compare: checks the span length against `x2` then memcmps, returning 1 on eq... | C |
| `0x7004c87770` | `nn::util::UriPart` comparison against a C string built from a byte walk, 46 ops elided, returning... | C |
| `0x7004c87840` | `nn::util::UriPart` substring: requires the span length to equal `x2`, raises diag on a negative size... | C |
| `0x7004c878ec` | `nn::util::UriPart` numeric conversion: loads the span pointer at +0x0 and calls strtoul, returning... | C |
| `0x7004c879a0` | `nn::util::VerifyUtf8String:` calls GetCodePointCountOfUtf8String and returns 0 when that count plu... | C |
| `0x7004c879c0` | `nn::util::GetCodePointCountOfUtf8String:` walks the UTF-8 bytes via the lead tables at +`0xb82` and... | C |
| `0x7004c87af0` | `nn::util::CopyUtf8String:` copies `x3` code points from `x8` using the tables at +`0xb82`/+`0xb7e`, memcpy... | C |
| `0x7004c87c60` | `nn::util::VFormatString:` copies the va_list at `x3` into the frame and calls the shared formatter f... | C |
| `0x7004c87cc0` | the shared `nn::util` printf engine (1058 lines) behind FormatString/VSNPrintf/SNPrintf; formats th... | C |
| `0x7004c88b00` | `nn::util::FormatString:` spills `x2`..`x7` into the register save area and calls the printf engine f_7... | C |
| `0x7004c88bb0` | `nn::util::VSNPrintf:` NUL-terminates `x0`, records the `x0`..`x0`+`x1` span and calls `f_7004c87cc0`, return... | C |
| `0x7004c88c2c` | appends `x2` bytes to the object at `x0`: adds `x2` to the counter at +`0x10`, loads the buffer at +0x0 a... | I |
| `0x7004c88c90` | `nn::util::SNPrintf:` same register-spill setup as FormatString, calls `f_7004c87cc0` and returns LD3... | C |
| `0x7004c88d70` | `nn::util::TVFormatString:` passes the va_list words at `x3` to the engine `f_7004c87cc0` with `x2` = `x29`... | C |
| `0x7004c88dd0` | `nn::util::TFormatString:` register-save setup plus a call to `f_7004c87cc0`, with no count returned | C |
| `0x7004c88e80` | `nn::util::TVSNPrintf:` NUL-terminates `x0`, keeps the `x0`..`x1` span at `sp`+`0x38` and calls the engine | C |
| `0x7004c88f00` | `nn::util::TSNPrintf:` the template print-to-buffer variant, register spill plus engine call return... | C |
| `0x7004c88fd0` | format-parser object (609 lines): copies `LD32[x1 + 0x0]` to +`0x3c`, reads the flag at `x1`+0xc and wa... | I |
| `0x7004c89840` | helper of the format parser at `0x7004c88fd0`: reloads the state words at +`0x34`/+`0x3c` and dispatche... | I |
| `0x7004c89b58` | bumps the counter at `x2`+`0x1c` by `0x10` when bit 31 is set and config bit 3 at `x1`+0x1 is clear, then... | I |
| `0x7004c89bc0` | `nn::util::ConvertStringUtf8ToUtf16Native:` 64-byte shim that moves `x3` to `x5`, `x1` to `x3` and calls th... | C |
| `0x7004c89c00` | the UTF-8 to UTF-16 worker behind ConvertStringUtf8ToUtf16Native: decodes via the lead table at +... | C |
| `0x7004c89e50` | second ConvertStringUtf8ToUtf16Native shim: identical `x1`/`x3` swap and `f_7004c89c00` call, 64 bytes | C |
| `0x7004c89e90` | ConvertStringUtf8ToUtf16Native with an explicit length: strlen(`x1`) then `f_7004c89c00` with `x3` = le... | C |
| `0x7004c89f10` | the second strlen overload of ConvertStringUtf8ToUtf16Native: same strlen then worker call with l... | C |
| `0x7004c89f90` | `nn::util::ConvertStringUtf16NativeToUtf8:` 64-byte shim moving `x3` to `x5`, `x1` to `x3` and calling f_70... | C |
| `0x7004c89fd0` | the UTF-16 to UTF-8 worker: walks pairs with the `0xd800`/`0xdc00` surrogate bounds and the `0xfca0` ta... | C |
| `0x7004c8a220` | second ConvertStringUtf16NativeToUtf8 shim: same argument shuffle into `f_7004c89fd0`, 64 bytes | C |
| `0x7004c8a260` | ConvertStringUtf16NativeToUtf8 length walk bounded by `x2`: counts in `x5` while `LD16[x4]` is non-zero... | C |
| `0x7004c8a320` | duplicate of that `x2`-bounded UTF-16 to UTF-8 length walk, with its own labels L_7004c8a350 and L_... | C |
| `0x7004c8a3e0` | `nn::util::GetLengthOfConvertedStringUtf8ToUtf16Native:` requires `x2` >= 1 and accumulates the conve... | C |
| `0x7004c8a480` | the strlen overload of GetLengthOfConvertedStringUtf8ToUtf16Native: measures `x1` then runs the sam... | C |
| `0x7004c8a530` | GetLengthOfConvertedStringUtf16NativeToUtf8: `x2`-bounded accumulation through the worker `f_7004c89fd0` | C |
| `0x7004c8a5d0` | second GetLengthOfConvertedStringUtf16NativeToUtf8 instance: same `x2` >= 1 guard and `f_7004c89fd0`... | C |
| `0x7004c8a670` | GetLengthOfConvertedStringUtf16NativeToUtf8 over a NUL-terminated string: loops while `LD16[x1]` is... | C |
| `0x7004c8a780` | the second copy of that NUL-terminated UTF-16 length walk (`LD16[x1]` with counter `x21`) | C |
| `0x7004c8a890` | `nn::util::ConvertStringUtf8ToUtf32:` 64-byte shim moving `x3` to `x5`, `x1` to `x3` and calling `f_7004c8a8d0` | C |
| `0x7004c8a8d0` | the UTF-8 to UTF-32 worker: decodes one code point through the table at +`0x370` and returns 1 with... | C |
| `0x7004c8aae0` | second ConvertStringUtf8ToUtf32 shim: same `x1`/`x3` swap into `f_7004c8a8d0` | C |
| `0x7004c8ab20` | ConvertStringUtf8ToUtf32 with an explicit length: strlen(`x1`) then `f_7004c8a8d0` with `x3` = len - 1 | C |
| `0x7004c8aba0` | the second strlen overload for ConvertStringUtf8ToUtf32, same len - 1 handoff to `f_7004c8a8d0` | C |
| `0x7004c8ac20` | `nn::util::ConvertStringUtf32ToUtf8:` 64-byte shim shuffling `x3`/`x5` and calling `f_7004c8ac60` | C |
| `0x7004c8ac60` | the UTF-32 to UTF-8 worker: converts while `x5` units remain, writing consumed to [`x0`] and emitted... | C |
| `0x7004c8ae00` | second ConvertStringUtf32ToUtf8 shim: identical argument shuffle into `f_7004c8ac60` | C |
| `0x7004c8ae40` | ConvertStringUtf32ToUtf8 length walk bounded by `x2`: counts in `x5` from `LD32[x4]`, adding 3 at L_700... | C |
| `0x7004c8af00` | the second `x2`-bounded UTF-32 to UTF-8 length walk, with its own labels L_7004c8af30 and L_7004c8afb4 | C |
| `0x7004c8afc0` | `nn::util::GetLengthOfConvertedStringUtf8ToUtf32:` `x2` >= 1 guard then accumulation via `f_7004c8a8d0` | C |
| `0x7004c8b060` | the strlen overload of GetLengthOfConvertedStringUtf8ToUtf32: strlen then the same `f_7004c8a8d0` a... | C |
| `0x7004c8b110` | GetLengthOfConvertedStringUtf32ToUtf8: `x2`-bounded accumulation through the worker `f_7004c8ac60` | C |
| `0x7004c8b1b0` | second GetLengthOfConvertedStringUtf32ToUtf8 instance with the same `x2` >= 1 guard and `f_7004c8ac6`... | C |
| `0x7004c8b250` | GetLengthOfConvertedStringUtf32ToUtf8 over a NUL-terminated string: loops while `LD32[x1]` is non-zero | C |
| `0x7004c8b360` | the second copy of the NUL-terminated UTF-32 length walk, its own labels and 54 elided ops | C |
| `0x7004c8b470` | `nn::util::ConvertCharacterUtf8ToUtf16Native:` stages the character at `sp`+0x8, gates on the `0x3e`/0x... | C |
| `0x7004c8b550` | second ConvertCharacterUtf8ToUtf16Native copy: same single-character staging and `f_7004c89c00` call | C |
| `0x7004c8b630` | `nn::util::ConvertCharacterUtf16NativeToUtf8:` stages one code unit at `sp`+0x8 and tests the surroga... | C |
| `0x7004c8b730` | 16-byte tail forwarder into `nn::util::ConvertCharacterUtf16NativeToUtf8` at `f_7005231c40`; 3 trap s... | C |
| `0x7004c8b740` | `nn::util::ConvertCharacterUtf8ToUtf32:` decodes one character through the lead table at +`0x370` and... | C |
| `0x7004c8b860` | tail forwarder to `nn::util::ConvertCharacterUtf8ToUtf32` at `f_7005231c50`; 8 lines, 3 traps | C |
| `0x7004c8b870` | `nn::util::ConvertCharacterUtf32ToUtf8:` clears [`x0`], emits 1 byte for `x1` <= `0x7f` and the 2-byte fo... | C |
| `0x7004c8b940` | second copy of the ConvertCharacterUtf32ToUtf8 encoder, same `0x7f`/`0x7ff` ladder with its own labels | C |
| `0x7004c8ba10` | `nn::util::PickOutCharacterFromUtf8String:` clears the result, decodes one character via the +`0x370`... | C |
| `0x7004c8bbb0` | snprintf forwarder: moves `x2` into `x3`, adds `0xf22` to the format pointer and tail-calls `f_7005231c7`... | C |
| `0x7004c8bbc0` | `nn::async::detail` list teardown: walks the nodes from +`0x10` until `x0`+0x8, unlinking each with ST6... | C |
| `0x7004c8bc00` | `nn::async::detail` observer hookup: locks the SdkMutex at `x0`+0x4, tests the loaded byte at `x20`, st... | C |
| `0x7004c8bc68` | async detail list splice under the mutex: links the node into its neighbours with `ST64[x8 + 0x0]`... | C |
| `0x7004c8bcd4` | async detail list removal: sweeps the nodes between `x20` and `x21` fixing the links via LD64[`x20` + 0... | C |
| `0x7004c8bd40` | `nn::async` token reset: moves the pair at `x0` to the stack, zeroes `x0`, calls `f_7005231d00` and relea... | C |
| `0x7004c8bdc0` | null test on the async object: returns 1 when the word at +0x0 is non-zero and 0 when it is null | C |
| `0x7004c8bdd0` | forwards the pointer at +0x0 to `f_7005231cc0`, doing nothing when that pointer is null | C |
| `0x7004c8bde0` | forwards the pointer at +0x0 to `f_7005231cd0`, skipping a null pointer | C |
| `0x7004c8bdf0` | guarded one-time initializer: writes `x9` to the word at `x8`+`0xf0` between `__cxa_guard_acquire` and __... | C |
| `0x7004c8bef0` | the zeroing twin of that guarded initializer: same `__cxa_guard` pair with `ST32[x8 + 0xf0]` = 0u | C |
| `0x7004c8bfe0` | the incrementing twin: reads `LD32[x8 + 0xf0]`, adds 1 and stores it back under the `__cxa_guard` pair | C |
| `0x7004c8c0bc` | constructs the async object: calls `f_7005231d40` and stores the result `x19` at `x20`+`0x40` | C |
| `0x7004c8c0e4` | async detail bridge: with `x1`+`0x30` set it stores `x20` at `x1`+`0x18` and tail-calls `f_7005231d50`, other... | C |
| `0x7004c8c148` | continuation of that bridge: re-checks `x1`+`0x30` and tail-calls `f_7005231d60` with `x1`+`0x40`, else dia... | C |
| `0x7004c8c1a0` | async multi-wait setup: zeroes four stack pairs and builds the holder at `x21`+`0x20` with `nn::os::In`... | C |
| `0x7004c8c298` | the two-handler variant of that multi-wait setup: same holder block plus `f_7005231dc0` in place of... | C |
| `0x7004c8c3b4` | async object construction: wires `x0`+0x8/+`0x18`/+`0x20`/+`0x28` through `nn::os::InitializeEvent` and nn:... | C |
| `0x7004c8c454` | async cancel path: sets the flag byte at +`0x110`, signals the event and locks/finalizes the condit... | C |
| `0x7004c8c534` | helper of the cancel path: try-locks `x0`+`0xc0`, upgrades to LockMutex, reads `x22`+`0x20` and unlocks | C |
| `0x7004c8c5d4` | async allocation: reads the vtable at [`x0`], asks for `0xb8` bytes aligned 8 and reports code `0x220`... | C |
| `0x7004c8c720` | async continuation dispatch: services `x1`+`0x40` via `f_7005231da0`, then walks the +`0x38` chain and di... | C |
| `0x7004c8c828` | async detail dispatch: tail-calls `f_7005231ee0` when either `x1`+`0x30` or `x1`+`0xb0` is set, otherwise f... | C |
| `0x7004c8c840` | async event wait: locks `x0`+`0xa0`, walks the holder list at `x21`+`0x18`/+`0x20` and continues in f_7004c... | C |
| `0x7004c8c984` | second iteration of that async wait: same +`0xa0` lock and list walk, continuing in `f_7004c8ca90` | C |
| `0x7004c8ca90` | async wait tail: locks +`0xa0`, reads the flag at +`0x110` and the head at +`0x20`, clears the event at... | C |
| `0x7004c8cb00` | async task teardown: services `x1`+`0x40` via `f_7005231f20`, clears the pair at +`0x30` and releases the... | C |
| `0x7004c8cc10` | async try-cancel: clears [`x1`], try-locks `x0`+`0xc0` and signals/clears the event in the 110 elided ops | C |
| `0x7004c8ce10` | async waiter removal: locks +`0xa0`, spans the list from `x21`+0x8 to the head at +`0x10` and unlocks i... | C |
| `0x7004c8cee0` | async wait with a status: clears [`x1`], locks +`0xa0`, walks the holders and returns 1 or 0 from the... | C |
| `0x7004c8d0a0` | async continuation lookup: locks `x0`+`0xc0`, calls `f_7005231d70` on `x22`+`0x50` and switches on `x20` - 2 | C |
| `0x7004c8d170` | async send: locks +`0xa0`, clears the stack slot at `x29`+`0x18` and drives `f_7005231f50` with the Clear... | C |
| `0x7004c8d2c0` | async promise fulfilment: moves the ownership pairs out of `x1` and `x2`, calls `f_7005231f80`, dispatc... | C |
| `0x7004c8d3e0` | async task finish: clears the pairs at `x1` and `x2`, calls `f_7005231eb0` and ends in `f_7005231ef0` | C |
| `0x7004c8d544` | 12-byte forwarder that zeroes `x1` and tail-calls `f_7005231f90` | C |
| `0x7004c8d550` | async scheduler step: enters the critical section at `x0`+`0xe0` via `f_7005231fa0`, reads the flag at... | C |
| `0x7004c8d710` | the polling twin of that scheduler step: same +`0xe0` lock but returns 0 as soon as the byte at `x20`... | C |
| `0x7004c8d7a0` | async scheduler with a mutex: locks `x0`+`0xe0` through `f_7005231fa0` and uses TryLockMutex/LockMutex... | C |
| `0x7004c8daa8` | async fiber setup: reads the word at offset `0xdd8`, clears `x19`+`0xd0` and installs the fiber at `x19`+... | C |
| `0x7004c8db6c` | invokes the virtual at vtable +`0x20`, storing the two results at +`0x108` and +`0x110` and returning t... | I |
| `0x7004c8dba0` | `nn::os::FinalizeFiber` forwarder: adds `0x38` to `x0` and tail-calls `f_7005232040` | C |
| `0x7004c8dbb0` | async fiber switch-in: gets the current fiber, stores it at +`0xe8`, sets `x8` = 3 and finishes with... | C |
| `0x7004c8dd0c` | fiber resume with result 1: calls `f_70052320d0`, stores the pair at +`0x108`/+`0x110` and switches to... | C |
| `0x7004c8dd54` | the same fiber resume with result 2 and a null payload (`x1` = 0x2, `x2` = 0), then SwitchToFiber | C |
| `0x7004c8dda0` | async fiber handoff: stores `x1` at +`0xf0`, bumps the count at `x2` and tails into `nn::os::SwitchToFiber` | C |
| `0x7004c8de2c` | returns `x0`+`0x90` when the byte at +`0xd0` is non-zero, otherwise 0 (the optional payload pointer of... | I |
| `0x7004c8de40` | FiberTaskCoordinatorBase::GetSynchronousContinuationList: returns `x0`+`0x60` when the byte at +`0xa0`... | C |
| `0x7004c8de60` | installs the global vtable pair (global+`0x10` at `x0`, global+`0x58` at `x0`+`0x30`) and releases the shar... | I |
| `0x7004c8deec` | unreachable trap stub, 1 `rt_udf` site (5 generated-C lines, 4 bytes) | I |
| `0x7004c8def0` | dispatch variant: writes global+`0x58` at `x0` and global+`0x10` at `x19`-`0x30`, then releases the shared... | I |
| `0x7004c8df8c` | unreachable trap stub: 5 lines, 4 bytes, 1 `rt_udf` site | I |
| `0x7004c8df90` | `nn::async::detail:` stores the vtable at global+`0x10` into `x0` and clears the byte at +0x8 | C |
| `0x7004c8dfa8` | empty function, 5 lines: prologue and return only | I |
| `0x7004c8dfac` | unreachable trap stub: 5 lines, 4 bytes, 1 `rt_udf` site | I |
| `0x7004c8dfb0` | forwards to `f_7005231f20` (`nn::async::detail`) as a tail call | C |
| `0x7004c8dfc0` | walks the multi-wait holder list headed at +`0x60`, unlinking each holder and finalizing it | C |
| `0x7004c8e0b0` | `nn::async::detail` destructor: calls `f_7005231da0` then tail-calls operator delete on the object | C |
| `0x7004c8e0e0` | dispatch thunk: calls the vtable slot at `x1`+`0x10`, then updates the holder user data and unlinks it | I |
| `0x7004c8e1ac` | returns the constant 1 | I |
| `0x7004c8e1b4` | returns `x0 + 0x20`, an interior pointer | I |
| `0x7004c8e1bc` | returns the constant 0 | I |
| `0x7004c8e1c4` | returns the constant 0 | I |
| `0x7004c8e1cc` | makes `x0`+`0x30` an empty self-linked list, then tail-calls `nn::os::InitializeMultiWait` | C |
| `0x7004c8e1d8` | calls `f_7005232160` then tail-calls `nn::os::FinalizeMultiWait` | C |
| `0x7004c8e200` | iterates the multi-wait holder list at `x0`+`0x30`, unlinking each holder and clearing its user data | C |
| `0x7004c8e300` | dispatch thunk: calls the vtable slot at `x1`+`0x10`, then links the holder through `f_7004c8e3bc` | I |
| `0x7004c8e3bc` | links the holder into the multi-wait list, sets its user data, and stores `x20` at +`0x48` | I |
| `0x7004c8e3f0` | clears the holder's user data at +`0x48` and unlinks it from the multi-wait list | C |
| `0x7004c8e420` | loops on `nn::os::WaitAny` and `f_70052321a0` until the returned low bit is clear, then returns the pair | C |
| `0x7004c8e470` | reads the holder user data, clears +`0x48`, then unlinks and releases the holder it found | C |
| `0x7004c8e590` | tries `nn::os::TryWaitAny`, re-checks with `f_70052321a0` in a loop, and returns 1 on success | C |
| `0x7004c8e610` | forwards to `f_7005231f30` (`nn::async::Executable`) as a tail call | C |
| `0x7004c8e620` | await helper: calls `f_7005231f30`, zeroes the 16-byte stack results, then tests IsAwaitable | C |
| `0x7004c8e710` | reads the field at +`0x18` of the object returned by `f_7005232070` and tail-calls `f_70052320f0` with it | I |
| `0x7004c8e740` | await helper: clears three 16-byte stack results, calls `f_7005232220` and branches on the `x1` flag | I |
| `0x7004c8e7d0` | moves a 16-byte pair from the +0x8 field into `x21`'s pair, then tail-calls `f_700522f340` to release... | I |
| `0x7004c8e8d0` | stores the pair held at `x19` into the 16 bytes at `x0`+0x8 and releases whatever the object at +`0x10`... | I |
| `0x7004c8e980` | swaps the pointer at `x20` with the one held by the object returned from `f_7005232070` | I |
| `0x7004c8e9b4` | saves the pointer read from `x0` and writes `x19` back into the object returned by `f_7005232070` | I |
| `0x7004c8e9d8` | initialises a mutex object: stores `x1` at +0, self-links the list at +0x8, zeroes +`0x1c`/+`0x28`/+0x3... | C |
| `0x7004c8ea20` | finalizes the mutex at `x0`+`0x18` when the list at +`0x10` is empty, else reports a diag and calls f_7... | C |
| `0x7004c8ea44` | locks the mutex at `x0`+`0x18`, reads the byte at +`0x38`, unlocks, and returns whether it was zero | C |
| `0x7004c8ea90` | allocates a `0x38`-byte block with alignment `0x10` through the allocator vtable in `x0`, then fills it | I |
| `0x7004c8ebc8` | tail-calls `nn::os::UnlockMutex` on the mutex at `x0`+`0x18` | C |
| `0x7004c8ebd0` | sets the flag byte at +`0x38` under the mutex at `x0`+`0x18`, then calls `f_7005232210` and releases the... | C |
| `0x7004c8ed04` | clears the bytes at +`0x38` and +`0x78` and installs the vtable pair from global+`0xdf0` | I |
| `0x7004c8ed60` | returns `x0`+`0x38` when the byte at +`0x78` is zero, else null | I |
| `0x7004c8ed74` | TaskCoordinatorBase::GetSynchronousContinuationList: returns `x0`+0x8 when the byte at +`0x48` is zer... | C |
| `0x7004c8ed88` | calls the virtual at `x21`+`0x20`, then hands the default path to `f_7004c8ee40` | I |
| `0x7004c8ee40` | installs the vtable pair from global+`0xdf0` at `x0` and `x0`+`0x30`, then tail-calls `f_7005232100` | I |
| `0x7004c8ee88` | unreachable trap stub: 5 lines, 4 bytes, 1 `rt_udf` site | I |
| `0x7004c8ee8c` | vtable install variant: writes global+`0x58` at `x0` and global+`0x10` at `x19`-`0x30`, tests +`0x48` | I |
| `0x7004c8eed4` | unreachable trap stub: 5 lines, 4 bytes, 1 `rt_udf` site | I |
| `0x7004c8eed8` | zeroes the 16-byte fields at `x0` and `x0`+`0x10` | I |
| `0x7004c8eef0` | guard-protected TLS slot setup: allocates the slot under `__cxa_guard` and returns `nn::os::GetTlsVa`... | C |
| `0x7004c8ef90` | guard-protected TLS slot setup that returns the slot's value, or zero when GetTlsValue finds nothing | C |
| `0x7004c8f038` | per-thread object creation: reads the TLS slot, builds the object on a miss and stores it with nn... | C |
| `0x7004c8f150` | TLS-guarded lazy initialisation of a shared object, storing the new pointer through `nn::os::SetTl`... | C |
| `0x7004c8f2a8` | TLS teardown helper: clears the field at +`0x20` and re-reads and re-stores the per-thread slot und... | C |
| `0x7004c8f3e0` | TLS slot teardown: reads the slot index at +`0x100`, clears the per-thread value, then tail-calls f... | C |
| `0x7004c8f544` | reads the TLS slot index at `x0` and tail-calls `nn::os::FreeTlsSlot` | C |
| `0x7004c8f54c` | initialises a counter object: zeroes +0/+0x8/+0xc/+`0x18`/+`0x20` and sets up the condition variable... | C |
| `0x7004c8f58c` | increments the reference count at `x0` under the mutex at `x0`+0x8 | C |
| `0x7004c8f5c4` | decrements the count at `x0`, signals the condition variable at +`0x28`, and unlocks the mutex at +0x8 | C |
| `0x7004c8f610` | waits on the condition variable at `x0`+`0x28` while the count at `x0` is still at least 1, under the m... | C |
| `0x7004c8f66c` | returns the counter at `x0`, read under the mutex at `x0`+0x8 | C |
| `0x7004c8f6b0` | await helper: zeroes five 16-byte stack results and runs the `f_7005231d40` / `f_7005232070` detail c... | I |
| `0x7004c8f740` | the same await helper, but returns the 32-bit value left at `x29`-0x8 | I |
| `0x7004c8f7d0` | `nn::async::IsAwaitable:` calls `f_7005232260` and reports whether the returned object's +`0x18` field... | C |
| `0x7004c8f820` | `nn::async::Await:` builds a multi-wait holder at `x9`+`0x28` and blocks on it until the awaited task f... | C |
| `0x7004c8f904` | vtable slot 0: tail-calls `f_7005231da0` on the sub-object at `x0`+0x8 | I |
| `0x7004c8f910` | `nn::async::Await` overload: passes `x1` through as `x2` while setting up the multi-wait holder at `x9`+`0x28` | C |
| `0x7004c8fa00` | `nn::async::Await` overload that initialises the multi-wait holder through `f_7005232300` | C |
| `0x7004c8faf0` | `nn::async::Await` overload that initialises the multi-wait holder through `f_7005232310` | C |
| `0x7004c8fbe0` | `nn::async::Await` overload that initialises the multi-wait holder through `f_7005232320` | C |
| `0x7004c8fcd0` | `nn::async::Await` overload that initialises the multi-wait holder through `f_7005232330` | C |
| `0x7004c8fdc0` | `nn::async::YieldTask:` yields the task held at +`0x18` of the current task object | C |
| `0x7004c8fdd8` | vtable slot 1 (deleting destructor): destroys the sub-object at `x0`+0x8 and frees the object | I |
| `0x7004c8fe00` | vtable slot 2: returns the address of the sub-object at `x0`+0x8 | I |
| `0x7004c8fe08` | `nn::async::CancellationObserver` destructor: installs the vtable from global+`0xe00` and releases th... | C |
| `0x7004c8fe38` | unreachable trap stub, 1 `rt_udf` site, reached only from the cancellation-observer destructor | I |
| `0x7004c8fe3c` | tail-dispatches the virtual function at slot +`0x10` of the object in `x0` | I |
| `0x7004c8fe48` | cancellation-token move: copies the 16 bytes at `x1` to `x0` and clears the source | C |
| `0x7004c8fe60` | returns bit 0 of the byte behind the token pointer at `x0`, or 0 when that pointer is null | I |
| `0x7004c8fe80` | `nn::async::GetCurrentCancellationToken:` returns the current task object's token at +0x8 | C |
| `0x7004c8fea0` | forwards to `f_7005231d10` (`nn::async::detail`) as a tail call | C |
| `0x7004c8feb0` | forwards to `f_7005231d20` (`nn::async::detail`) as a tail call | C |
| `0x7004c8fec0` | forwards to `f_7005231d30` (`nn::async::detail`) as a tail call | C |
| `0x7004c8fec4` | `nn::async::CancellationTokenSource:` allocates a `0x38`-byte control block and returns a token pair... | C |
| `0x7004c8ff30` | bumps the reference count at +0x8 of the control block in the pair at `x0`, then drops the previous... | I |
| `0x7004c8ffc0` | loads the control-block pointer at `x0` and tail-calls `f_7005231c80` with it | I |
| `0x7004c8ffc8` | vtable slot 0: installs the vtable from global+`0xe08` and releases the shared count | C |
| `0x7004c8ffdc` | vtable slot 1 (deleting destructor): installs the vtable from global+`0xe08`, releases the count, f... | C |
| `0x7004c90010` | vtable slot 2: tail-calls `f_7005231ce0` on the sub-object at `x0`+`0x20` | I |
| `0x7004c90018` | thunk: loads the object at `x0`+`0x18` and tail-dispatches its vtable slot +`0x18` with a `0x38`/size-8 r... | I |
| `0x7004c90034` | `nn::async::Executable` constructor: zeroes +0x8 through +`0x28` and initialises the mutex at +0x8 | C |
| `0x7004c90080` | `nn::async::Executable` destructor part: installs the vtable from global+`0xe10` and finalizes the mu... | C |
| `0x7004c90094` | unreachable trap stub: 5 lines, 4 bytes, 1 `rt_udf` site in the Executable vtable area | I |
| `0x7004c90098` | marks the executable as blocked (ST32 at +`0x28`) under its mutex, then runs the execution blocker... | C |
| `0x7004c90140` | `nn::async::ExecutionBlocker:` builds and polls a multi-wait set, returning 0 when its head pointer... | C |
| `0x7004c901e4` | `nn::async::ExecutionResult:` stores `x2` at `x0` and the result code `x1` at +0x8, reporting codes above... | C |
| `0x7004c90210` | `nn::async::GetCurrentExecutor:` returns the executor pointer stored in the current-thread object | C |
| `0x7004c90250` | `nn::async::EnqueueExecutable:` takes the executable pair from `x1` and queues it through the executo... | C |
| `0x7004c902e0` | `nn::async::EnqueueExecutable` overload: takes pairs from `x1` and `x3` and queues both through the exe... | C |
| `0x7004c903c0` | `nn::async::MakeReadyFuture:` allocates a `0x58`-byte future and creates plus signals its `nn::os` event | C |
| `0x7004c90450` | vtable slot 0: installs the vtable from global+`0xe18` and releases the shared count | C |
| `0x7004c90464` | vtable slot 1 (deleting destructor): installs the vtable from global+`0xe18`, releases the count, f... | C |
| `0x7004c90498` | vtable slot 2: finalizes the `nn::os` event at `x0`+`0x30` | C |
| `0x7004c904a0` | thunk: loads the object at `x0`+`0x18` and tail-dispatches its vtable slot +`0x18` with a `0x58`/size-8 r... | I |
| `0x7004c904bc` | vtable slot 0: finalizes the `nn::os` event at `x0`+`0x10` | C |
| `0x7004c904c4` | vtable slot 1 (deleting destructor): finalizes the event at `x0`+`0x10` and frees the object | C |
| `0x7004c904ec` | vtable slot 2: initialises the multi-wait holder at `x0`+`0x10` | C |
| `0x7004c904fc` | empty vtable slot, 5 lines: prologue and return only | I |
| `0x7004c90500` | returns the constant 1 | I |
| `0x7004c90508` | returns the constant 1 | I |
| `0x7004c90510` | vtable slot 6: zeroes the 16-byte value pointed at by `x8` | I |
| `0x7004c90518` | empty vtable slot, 5 lines: prologue and return only | I |
| `0x7004c9051c` | empty vtable slot, 5 lines: prologue and return only | I |
| `0x7004c90520` | `nn::async::QueuingExecutor` constructor: installs the vtable from global+`0xe28` and initializes the... | C |
| `0x7004c9055c` | `nn::async::QueuingExecutor` teardown: finalizes the event at +`0x120` and calls `f_7005231ff0` | C |
| `0x7004c90598` | destroys the queuing executor with `f_7005232340` and frees it with operator delete | C |
| `0x7004c905c0` | `nn::async::QueuingExecutor::Enqueue:` moves the executable pair from `x1` into the queue via f_70052... | C |
| `0x7004c90690` | `nn::async::QueuingExecutor` task dispatch: moves pairs from `x1` and `x2` and calls `f_7005231f80` on `x0`... | C |
| `0x7004c907cc` | queuing-executor helper: brackets `f_7005231fc0` between `f_70052322a0` and `f_70052322b0` and returns... | C |
| `0x7004c90820` | queuing-executor try-run: tests the event at `x19`+`0x120` with `nn::os::TryWaitEvent` and calls f_7005... | C |
| `0x7004c90890` | signals the `nn::os` event at `x0`+`0x120` | C |
| `0x7004c90898` | polls the `nn::os` event at `x0`+`0x120`, tail-calling `nn::os::TryWaitEvent` | C |
| `0x7004c908a0` | queuing-executor run-all: brackets `f_7005231fd0` between `f_70052322a0` and `f_70052322b0` | C |
| `0x7004c908f0` | switches on `x0` up to 2 and reports anything else through `nn::detail::UnexpectedDefaultImpl` | I |
| `0x7004c90910` | `nn::async::DumpAllTaskDebugData` stub: no operations, 3 `rt_udf` trap sites | C |
| `0x7004c90920` | second `nn::async::DumpAllTaskDebugData` stub: no operations, 3 `rt_udf` trap sites | C |
| `0x7004c90930` | `nn::async::DumpAllModuleInfo:` sizes the module list with `nn::diag` and copies it through a `0x10`-st... | C |
| `0x7004c909a8` | `nn::async::ThreadPool` constructor: stores `x1` at +0, zeroes +`0x10` and +`0x160`, initialises the queu... | C |
| `0x7004c909e0` | `nn::async::ThreadPool` teardown: destroys the worker threads and the queuing executor | C |
| `0x7004c90a90` | destroys each thread in the array at `x1`+0x8, returning once the count is zero | C |
| `0x7004c90b34` | wraps `f_7005232360` and tail-calls `f_7005232390` on the queuing executor at `x0`+`0x18` | C |
| `0x7004c90b60` | `nn::async::ThreadPool` worker setup: memsets the thread array, then creates, starts and on failure... | C |
| `0x7004c90d84` | returns whether the field at +`0x10` is non-null | I |
| `0x7004c90d94` | reports through `nn::diag::detail` and tail-calls `f_7004c90da0` | C |
| `0x7004c90da0` | second ThreadPool worker-setup path: memsets, creates and starts threads, destroying them when a... | C |
| `0x7004c90f44` | forwards to `f_70052323e0` (`nn::async::ThreadPool`) as a tail call | C |
| `0x7004c90f48` | forwards to `f_7005232380` on the queuing executor at `x0`+`0x18` | C |
| `0x7004c90f50` | waits for every worker thread with `nn::os::WaitThread` and sets the byte at +`0x160` | C |
| `0x7004c90fa0` | returns 0, a null default answer for its single caller `0x7004c95610` | I |
| `0x7004c90fb0` | tail-calls `nn::diag::detail` on the sub-object at `x0`+`0xed8` | C |
| `0x7004c90fd0` | tail-calls `nn::diag::detail` on the sub-object at `x0`+`0xf18` | C |
| `0x7004c90ff0` | copies the register argument block (`x1` to `x7` and stack slots) and calls `nn::diag::detail` through... | C |
| `0x7004c91080` | assert/abort reporter: saves the vector registers and calls `f_7004c910f0`, the abort path used by... | C |
| `0x7004c910f0` | reports the "abort" message through `nn::diag::detail` and ends the process | C |
| `0x7004c91130` | copies two 16-byte pairs onto the stack and calls the abort reporter `f_7004c910f0` | C |
| `0x7004c91154` | switches on the code in `x0` (0, 1, 2) and reports the unexpected default through `f_70052302c0` | I |
| `0x7004c911d0` | reads `nn::os::GetSystemTick`, converts it to a time span and scales it into a 16-byte result at `x19` | C |
| `0x7004c91230` | thunk: tail-dispatches the function pointer loaded from `x8`+`0x18` | I |
| `0x7004c91240` | zeroes the first field and stores `nn::os::ConvertToTimeSpan`(1) at +0x8 | C |
| `0x7004c91270` | returns 2 when (`x0` & `0x3fffff`) - `0x177000` equals `0xa02`, otherwise 0 | I |
| `0x7004c91290` | sets the thread fs context from `nn::fs::GetCurrentThreadFsContext` + `0xf58` and then calls `nn::fs::`... | C |
| `0x7004c91320` | forwards to `nn::crypto::GenerateCryptographicallyRandomBytes` as a tail call | C |
| `0x7004c91330` | statvfs: resolves the path at `x0` and fills the statvfs buffer, setting errno through `__errno_loca`... | C |
| `0x7004c914e0` | sysconf: answers name queries up to `0xfa` from `nn::os` thread-core and memory queries, setting errn... | C |
| `0x7004c91670` | long path parser: branches on the first character (`0x2f` '/') and scans the path, calling `f_7004c9`... | I |
| `0x7004c91c64` | classifies the first path bytes: tests bits `0xe0` against `0xc0` and returns 1, 2 or 4 | I |
| `0x7004c91d60` | maps an error code masked with `0x3fffff` (`0x427` becomes `0x16`) to `0x16`, `0x1c` or 1 for statvfs and s... | I |
| `0x7004c91e60` | opens a path: takes the `nn::os` recursive mutex, canonicalises and copies the path, then checks nn... | C |
| `0x7004c92270` | second path-open path: holds the recursive mutex at `x0`+`0x110`, parses the path with `f_7004c91670` a... | C |
| `0x7004c926b0` | copies the entry name under the recursive mutex and checks the flag at +`0x16` before reading the 1... | C |
| `0x7004c92740` | locks the `nn::os` mutex at `x0`+`0x42c` | C |
| `0x7004c92750` | unlocks the `nn::os` mutex at `x0`+`0x42c` | C |
| `0x7004c92760` | looks up index `x0` (bounded to `0x203`) in the 16-bit table at `x8`+`0x20`, follows the entry and tests... | I |
| `0x7004c927b0` | builds two request structs on the stack and calls `f_7004c92810`, returning the sign-extended low h... | I |
| `0x7004c92810` | services a file request under the mutex at `x0`+`0x42c`: checks the flags in `x20`, copies data with me... | C |
| `0x7004c92980` | builds a two-element stack request and forwards it to `f_7004c92810`, returning the masked 32-bit r... | I |
| `0x7004c929c0` | answers a status query under the mutex at `x0`+`0x42c` by inspecting the two-bit state at +`0x24` | C |
| `0x7004c92aa0` | conditionally takes the mutex at `x0`+`0x42c`, memsets a buffer and writes a terminating zero | C |
| `0x7004c92c70` | returns the low two bits of the 16-bit word behind the pointer at `x0` | I |
| `0x7004c92c80` | clears bit `0x400000` of the 32-bit word behind the pointer at `x0` | I |
| `0x7004c92ca0` | takes the mutex at `x0`+`0x42c` and processes the request in `x1`, setting errno when it fails | C |
| `0x7004c92d90` | resets the structure at `x20` when the bit at +`0x10` is set, under the mutex at `x0`+`0x42c` | C |
| `0x7004c92e40` | returns the value for index `x19` (bounded to `0x203`) from the 16-bit table, setting errno `0x18` when... | C |
| `0x7004c92f30` | returns bit 6 of the byte at +0x2 behind the pointer at `x0` | I |
| `0x7004c92f40` | sets the table word for index `x0` to `x1` after bounding `x0` to `0x203` and `x1` to `0x204` | I |
| `0x7004c92fd0` | returns bit 0 of the 16-bit field at `x0`+`0x10` | I |
| `0x7004c92fe0` | fetches the pointer at `x0`+0x8 and returns the 64-bit field at its start | I |
| `0x7004c92ff0` | fetches the pointer at `x0`+0x8 and returns its second 64-bit field (+0x8) | I |
| `0x7004c93000` | stores `x1` into the second 64-bit field of the object at `x0`+0x8 | I |
| `0x7004c93010` | adds `x1` to the 64-bit field at +0x8 of the object at `x0`+0x8 | I |
| `0x7004c93030` | returns bit 7 of the byte at +0x2 behind the pointer at `x0` (ROR32 by 7, mask `0x1ffffff`) | I |
| `0x7004c93040` | returns bit 0 of the byte at +0x3 behind the pointer at `x0` | I |
| `0x7004c93050` | fetches the pointer at `x0`+0x8 and returns the 16-bit word at its start | I |
| `0x7004c93060` | returns the quadword loaded through the pointer at `x0`+0x8 | I |
| `0x7004c93070` | stores `x1` into the first 64-bit field of the object at `x0`+0x8 | I |
| `0x7004c93080` | returns the second 64-bit field (+0x8) of the object at `x0`+0x8 | I |
| `0x7004c93090` | writes `x1` to field +0x8 of the object fetched from `x0`+0x8 (single caller `0x7004c940d0`) | I |
| `0x7004c930a0` | bumps the +0x8 counter of the object at `x0`+0x8 by `x1` | I |
| `0x7004c930c0` | returns the third 64-bit field (+`0x10`) of the object at `x0`+0x8 | I |
| `0x7004c930d0` | alphasort: compares the name strings at +`0x13` of two dirents with strcoll | C |
| `0x7004c930f0` | closedir: closes the descriptor at `x0`, frees the DIR buffer and returns close's result | C |
| `0x7004c93130` | dirfd: returns the descriptor stored at +0x0 of the DIR | C |
| `0x7004c93140` | fdopendir stub: always returns null | C |
| `0x7004c93150` | opendir: opens the path, allocates a `0x338`-byte DIR with calloc and initialises it | C |
| `0x7004c931c0` | readdir_r: locks the DIR, calls readdir, copies the entry into the caller's buffer and returns it... | C |
| `0x7004c93270` | readdir: refills the DIR buffer through `f_7004c943f0` when the position reaches the limit and retu... | C |
| `0x7004c93310` | rewinddir: seeks the DIR descriptor to 0 under its mutex and clears the position at +0x8 | C |
| `0x7004c93350` | seekdir: seeks to `x1` under the DIR mutex and stores the resulting offset at +0x8 | C |
| `0x7004c933a0` | telldir: returns the position at +0x8 of the DIR | C |
| `0x7004c933b0` | versionsort: compares the names at +`0x13` of two dirents with strverscmp | C |
| `0x7004c933d0` | open: tail-calls open with the flag `0x241` and `x1` passed through as the mode argument | C |
| `0x7004c933e0` | fcntl(): spills the varargs into stack slots and calls the fd-aware fcntl body `f_7004c960b0` | C |
| `0x7004c93450` | open(): spills the argument registers, resolves the path with `f_7004c93da0` and opens the file thr... | C |
| `0x7004c93560` | ioctl(): packs the vararg into stack slots and calls the socket-aware ioctl body `f_7004c97350` wit... | C |
| `0x7004c93610` | accept(): 16-byte entry that tail-calls `f_7004c96a60`, which translates the fd and calls `nn::socke`... | C |
| `0x7004c93620` | musl bind(): 16-byte entry that tail-calls `f_7004c96ad0`, the tag-stripping `nn::socket::Bind` wrapper | C |
| `0x7004c93630` | musl connect(): 16-byte entry that tail-calls the fd-translating `nn::socket::Connect` wrapper f_70... | C |
| `0x7004c93640` | musl freeaddrinfo(): 16-byte tail into `f_7004c96ed0`, the `nn::socket::FreeAddrInfo` import | C |
| `0x7004c93650` | musl gai_strerror(): 16-byte tail into `f_7004c96ee0`, the `nn::socket::GAIStrError` import | C |
| `0x7004c93660` | musl getaddrinfo(): 16-byte tail into `f_7004c96ec0`, the `nn::socket::GetAddrInfo` import | C |
| `0x7004c93670` | musl gethostbyaddr(): 16-byte tail into `f_7004c96ea0`, the `nn::socket::GetHostEntByAddr` import | C |
| `0x7004c93680` | musl gethostbyname(): 16-byte tail into `f_7004c96e90`, the `nn::socket::GetHostEntByName` import | C |
| `0x7004c93690` | musl getnameinfo(): 16-byte tail into `f_7004c96ef0`, the `nn::socket::GetNameInfo` import | C |
| `0x7004c936a0` | musl getpeername(): 16-byte tail into `f_7004c96b90`, which checks the `0x303` tag before `nn::socket:`... | C |
| `0x7004c936b0` | musl getsockname(): 16-byte tail into `f_7004c96bf0`, which checks the `0x303` tag before `nn::socket:`... | C |
| `0x7004c936c0` | musl getsockopt(): 16-byte tail into `f_7004c96cb0`, which checks the `0x303` tag before `nn::socket::`... | C |
| `0x7004c936d0` | musl hstrerror(): 16-byte tail into `f_7004c96eb0`, the `nn::socket::HStrError` import | C |
| `0x7004c936e0` | InetHtonl shim: 16-byte tail into `f_7005232880` (`nn::socket::InetHtonl`) | C |
| `0x7004c936f0` | InetHtonll shim: 16-byte tail into `f_7005232890` (`nn::socket::InetHtonll`) | C |
| `0x7004c93700` | InetHtons shim: 16-byte tail into `f_7005232860` (`nn::socket::InetHtons`) | C |
| `0x7004c93710` | InetAton shim: 16-byte tail into `f_7005232840` (`nn::socket::InetAton`) | C |
| `0x7004c93720` | InetNtoa shim: zero-extends `x0` to 32 bits, then tail-calls `f_7005232850` (`nn::socket::InetNtoa`) | C |
| `0x7004c93730` | InetNtop shim: 16-byte tail into `f_7005232830` (`nn::socket::InetNtop`) | C |
| `0x7004c93740` | InetPton shim: 16-byte tail into `f_7005232820` (`nn::socket::InetPton`) | C |
| `0x7004c93750` | musl listen(): 16-byte tail into `f_7004c96d10`, which checks the `0x303` tag before `nn::socket::Listen` | C |
| `0x7004c93760` | InetNtohl shim: 16-byte tail into `f_70052328a0` (`nn::socket::InetNtohl`) | C |
| `0x7004c93770` | InetNtohll shim: 16-byte tail into `f_70052328b0` (`nn::socket::InetNtohll`) | C |
| `0x7004c93780` | InetNtohs shim: 16-byte tail into `f_7005232870` (`nn::socket::InetNtohs`) | C |
| `0x7004c93790` | musl recv(): 16-byte tail into `f_7004c96720`, which strips the `0x303` tag and calls `nn::socket::Recv` | C |
| `0x7004c937a0` | musl recvfrom(): 16-byte tail into `f_7004c966c0`, which strips the `0x303` tag and calls `nn::socket:`... | C |
| `0x7004c937b0` | musl recvmsg(): 16-byte tail into `f_7004c96780`, which strips the `0x303` tag and calls `nn::socket::`... | C |
| `0x7004c937c0` | musl recvmmsg(): 16-byte tail into `f_7004c967e0`, which checks the timeout struct and calls `nn::so`... | C |
| `0x7004c937d0` | musl send(): 16-byte tail into `f_7004c96940`, which strips the `0x303` tag and calls `nn::socket::Send` | C |
| `0x7004c937e0` | musl sendmsg(): 16-byte tail into `f_7004c969a0`, which strips the `0x303` tag and calls `nn::socket::`... | C |
| `0x7004c937f0` | musl sendmmsg(): 16-byte tail into `f_7004c96a00`, which strips the `0x303` tag and calls `nn::socket:`... | C |
| `0x7004c93800` | musl sendto(): 16-byte tail into `f_7004c968e0`, which strips the `0x303` tag and calls `nn::socket::S`... | C |
| `0x7004c93810` | musl setsockopt(): 16-byte tail into `f_7004c96c50`, which strips the `0x303` tag and calls `nn::socke`... | C |
| `0x7004c93820` | musl shutdown(): 16-byte tail into `f_7004c96de0`, which strips the `0x303` tag and calls `nn::socket:`... | C |
| `0x7004c93830` | musl sockatmark(): 16-byte tail into `f_7004c96d70`, which strips the `0x303` tag and calls `nn::socke`... | C |
| `0x7004c93840` | socket(): 16-byte tail into `f_7004c96e40`, which calls `nn::socket::Socket` and converts the result... | C |
| `0x7004c93850` | musl poll(): 16-byte tail into `f_7004c97050`, which maps the pollfd array through `nn::socket::Poll` | C |
| `0x7004c93860` | musl select(): 16-byte tail into `f_7004c972e0`, which converts nfds and calls `nn::socket::Select` | C |
| `0x7004c93870` | fstat(): 16-byte tail into `f_7004c95b50`, which fills the stat buffer through `f_7004c94e20` | C |
| `0x7004c93880` | mkdir(): 16-byte tail into `f_7004c94350`, which resolves the path and calls `nn::fs::CreateDirectory` | C |
| `0x7004c93890` | lstat(): 16-byte tail into `f_7004c974a0`, which opens the path, fstats it and closes it | C |
| `0x7004c938a0` | remove(): zeroes `x1` (its flag argument) and tail-calls the shared delete body `f_7004c94fb0` | C |
| `0x7004c938b0` | rename(): 16-byte tail into `f_7004c950f0`, which renames through `nn::fs::RenameFile` | C |
| `0x7004c938c0` | access(): 16-byte tail into `f_7004c952b0`, which probes the path with `nn::fs::GetEntryType` and ope... | C |
| `0x7004c938d0` | chdir(): 16-byte tail into `f_7004c94760`, which sets the current fs path and stores errno | C |
| `0x7004c938e0` | empty function: no calls and no operations in the body, 8 generated lines and 16 bytes, 3 unreach... | I |
| `0x7004c938f0` | close(): 16-byte entry that tail-calls the close body `f_7004c95590` | C |
| `0x7004c93900` | dup(): 16-byte tail into the fd-table clone helper `f_7004c92e40` | C |
| `0x7004c93910` | dup2(): 16-byte tail into `f_7004c961f0`, which locks the fd table, closes the old target and insta... | C |
| `0x7004c93920` | ftruncate(): 16-byte tail into `f_7004c95c40`, which resizes the file through `f_7004c95200` | C |
| `0x7004c93930` | getcwd(): returns early for a null buffer or zero size, then fills the buffer through the cwd hel... | C |
| `0x7004c939d0` | isatty(): 16-byte tail into `f_7004c962a0`, which reads the fd's flags via `f_7004c97410` | C |
| `0x7004c939e0` | lseek(): 16-byte tail into `f_7004c957f0`, which rejects socket fds and seeks through `f_7004c94bc0` | C |
| `0x7004c939f0` | pread(): 16-byte tail into `f_7004c95d80`, which rejects a negative offset and reads at an offset | C |
| `0x7004c93a00` | pwrite(): 16-byte tail into `f_7004c95f20`, which rejects a negative offset and writes at an offset | C |
| `0x7004c93a10` | read(): 16-byte tail into `f_7004c95610`, which sends socket fds to the socket read and files to f_... | C |
| `0x7004c93a20` | rmdir(): 16-byte tail into `f_7004c94610`, which opens the directory, checks it is empty and delete... | C |
| `0x7004c93a30` | unlink(): sets `x1` = 0x1 (the unlink-only flag) and tail-calls the shared delete body `f_7004c94fb0` | C |
| `0x7004c93a40` | write(): 16-byte tail into `f_7004c95990`, which sends socket fds to the socket write and files to... | C |
| `0x7004c93a50` | scandir(): opens the directory with opendir, walks it with readdir, grows the entry array with re... | C |
| `0x7004c93c70` | resolves a path argument into an `nn::fs` path (`f_7004c91e60`, `0x311` bytes) and stores the success f... | I |
| `0x7004c93ce0` | maps a device path to a standard fd: strncmp/strcmp against "stdin", "stdout", "stderr" and "null... | C |
| `0x7004c93da0` | resolves an open() path: handles the `"/"` root and the standard-device names, queries `nn::fs::GetE`... | C |
| `0x7004c93f10` | opens a directory with `nn::fs::OpenDirectory` and its helpers and returns the DIR object; failure... | C |
| `0x7004c94060` | reads one directory entry through `f_7004c92aa0` and returns the entry pointer, or the negative err... | I |
| `0x7004c940d0` | seeks within a directory stream: walks the entries using `nn::fs::GetDirectoryEntryCount` to reach... | C |
| `0x7004c94350` | mkdir() body: resolves the path (`f_7004c91e60`, `0x311`) and creates it with `nn::fs::CreateDirectory`... | C |
| `0x7004c943f0` | readdir() body: reads the next entry with `nn::fs::ReadDirectory`, fills the caller's dirent, and e... | C |
| `0x7004c94610` | rmdir() body: opens the directory with `nn::fs::OpenDirectory`, checks it holds no entries via nn::... | C |
| `0x7004c94760` | chdir() body: sets the current fs path via `f_7004c92270`, converts the result with `f_7004c947f0` an... | I |
| `0x7004c947a0` | reads the current fs path with `f_7004c926b0` and translates failures through `f_7004c947f0` before s... | I |
| `0x7004c947f0` | zero-extends a result code to 32 bits and tail-calls `f_7004c91d60`, the code-to-errno converter sh... | I |
| `0x7004c94800` | open() body: opens the path with `nn::fs::OpenFile`, allocates the fd table slot (`f_7004c929c0`/f_70... | C |
| `0x7004c94a50` | releases an fd object: tag 2 closes a file with `nn::fs::CloseFile`, tag 1 a directory with `nn::fs:`... | C |
| `0x7004c94ab0` | read() file path: copies the 24-byte object, reads through `f_7004c93010`/`f_7004c91290` and converts... | I |
| `0x7004c94bc0` | computes a seek position from whence in `x2` (0, 1 or 2), using `nn::fs::GetFileSize` for the end-rel... | C |
| `0x7004c94d00` | write() file path: sets the offset-mode flag at `x29`-0x4 and writes with `nn::fs::WriteFile` after f... | C |
| `0x7004c94e20` | fstat() body: fills the stat structure from `nn::fs::GetFileSize` for files or `nn::fs::GetDirectory`... | C |
| `0x7004c94fb0` | remove()/unlink() body: resolves the path, deletes a file with `nn::fs::DeleteFile` or hands a dire... | C |
| `0x7004c950f0` | rename() body: rejects an empty source or target name and renames through `nn::fs::RenameFile` afte... | C |
| `0x7004c95200` | ftruncate() body: copies the 24-byte file object and resizes it with `nn::fs::SetFileSize`, transla... | C |
| `0x7004c952b0` | access() body: checks the entry type, then opens and closes the path as a file or directory to te... | I |
| `0x7004c953b0` | pread() body: reads into the caller's buffer at an offset, copying through `f_7004c91290` and trans... | I |
| `0x7004c95480` | pwrite() body: marks the offset form at `x29`+`0x1c` and writes through `nn::fs::WriteFile`, converting... | C |
| `0x7004c95510` | closes one fd while dup2 replaces it: socket-tagged fds go to `f_7004c96fe0`, file objects to the f... | I |
| `0x7004c95590` | close(): socket-tagged fds go to `f_7004c96fe0`, other fds are released through `f_7004c92aa0` and f_... | I |
| `0x7004c95610` | read(): socket fds are read by `f_7004c96f70` and files by `f_7004c94ab0`, with the result sign-exten... | I |
| `0x7004c957f0` | lseek(): rejects socket fds with errno `0x1d` and otherwise seeks through `f_7004c94bc0` | I |
| `0x7004c95990` | write(): socket fds go to `f_7004c96f00` and files to `f_7004c94d00`, with the byte count sign-extend... | I |
| `0x7004c95b50` | fstat(): sets errno `0x5f` on the socket path and otherwise fills the stat buffer through `f_7004c94e20` | I |
| `0x7004c95c40` | ftruncate(): sets errno `0x16` on the socket path and otherwise resizes the file through `f_7004c95200` | I |
| `0x7004c95d80` | pread(): rejects a negative offset (`x3`'s sign bit) or a socket fd with errno `0x1d`, then reads wit... | I |
| `0x7004c95f20` | pwrite(): rejects a negative offset or a socket fd with errno `0x1d`, then writes with `f_7004c95480` | I |
| `0x7004c960b0` | fcntl() body: copies the argument block from `x2` (two 16-byte loads) and calls the socket-aware f_... | I |
| `0x7004c961c0` | locks the DIR mutex for readdir_r, rewinddir and seekdir: one tail into `f_7005231c90` (`nn::os` mute... | C |
| `0x7004c961d0` | unlocks the DIR mutex used by readdir_r, rewinddir and seekdir: one tail into `f_7005231cb0` (`nn::o`... | C |
| `0x7004c961e0` | dup() entry point: tail-calls the fd-table clone helper `f_7004c92e40` | I |
| `0x7004c961f0` | dup2(): locks the fd table (`f_7004c92740`/`f_7004c92750`), closes the old target with `f_7004c95510` a... | I |
| `0x7004c962a0` | isatty(): asks `f_7004c97410` for the fd's status flags and reports the failure with errno `0x19` | I |
| `0x7004c963e0` | `_nnmusl_socket_IsNnmuslFileDescriptor`: returns 1 when the high half of `x0` equals the socket tag 0... | C |
| `0x7004c963f0` | `_nnmusl_socket_TranslateNnmuslFileDescriptorOrPassThrough`: returns `x0` & `0xffff` for a `0x303`-tagged... | C |
| `0x7004c96410` | `_nnmusl_socket_TranslateFileDescriptorFromNnmuslToNative`: sets errno `0x58` for a negative fd and s... | C |
| `0x7004c96470` | `_nnmusl_socket_TranslateFileDescriptorFromNativeToNnmusl`: sets errno 0x9 (EBADF) for a negative o... | C |
| `0x7004c964b0` | `_nnmusl_socket_poll_TranslateFileDescriptorFromNnmuslToNative`: strips a `0x303`-tagged fd to `x0` & 0... | C |
| `0x7004c964f0` | `_nnmusl_socket_poll_TranslateFileDescriptorFromNativeToNnmusl`: rejects already-tagged fds with er... | C |
| `0x7004c96530` | `_nnmusl_socket_AddNativeSocketFileDescriptorToNnmuslTable`: rejects a negative or tagged fd with e... | C |
| `0x7004c96570` | `_nnmusl_socket_RemoveNnmuslSocketFileDescriptorFromNnmuslTable`: returns 0 for a `0x303`-tagged fd a... | C |
| `0x7004c965e0` | `_nnmusl_socket_RemoveNativeSocketFileDescriptorFromNnmuslTable`: compares the fd's high half with... | C |
| `0x7004c96620` | musl inet_pton(): 16-byte tail into `f_7005232820`, the `nn::socket::InetPton` import | C |
| `0x7004c96630` | musl inet_ntop(): 16-byte tail into `f_7005232830`, the `nn::socket::InetNtop` import | C |
| `0x7004c96640` | musl inet_aton(): 16-byte tail into `f_7005232840`, the `nn::socket::InetAton` import | C |
| `0x7004c96650` | musl inet_ntoa(): zero-extends `x0` to 32 bits then tail-calls `f_7005232850` (`nn::socket::InetNtoa`) | C |
| `0x7004c96660` | musl htons(): 16-byte tail into `f_7005232860`, the `nn::socket::InetHtons` import | C |
| `0x7004c96670` | musl ntohs(): 16-byte tail into `f_7005232870`, the `nn::socket::InetNtohs` import | C |
| `0x7004c96680` | musl htonl(): 16-byte tail into `f_7005232880`, the `nn::socket::InetHtonl` import | C |
| `0x7004c96690` | musl htonll(): 16-byte tail into `f_7005232890`, the `nn::socket::InetHtonll` import | C |
| `0x7004c966a0` | musl ntohl(): 16-byte tail into `f_70052328a0`, the `nn::socket::InetNtohl` import | C |
| `0x7004c966b0` | musl ntohll(): 16-byte tail into `f_70052328b0`, the `nn::socket::InetNtohll` import | C |
| `0x7004c966c0` | recvfrom(): checks the socket tag, strips it and tail-calls `nn::socket::RecvFrom`; bad fds get err... | C |
| `0x7004c96720` | recv(): checks the socket tag, strips it and tail-calls `nn::socket::Recv`; bad fds get errno `0x58` | C |
| `0x7004c96780` | recvmsg(): checks the socket tag, strips it and tail-calls `nn::socket::RecvMsg`; bad fds get errno... | C |
| `0x7004c967e0` | recvmmsg(): range-checks the timeout struct in `x4` (seconds sign, nanoseconds) and forwards to nn:... | C |
| `0x7004c968e0` | sendto(): checks the socket tag, strips it and tail-calls `nn::socket::SendTo`; bad fds get errno `0x58` | C |
| `0x7004c96940` | send(): checks the socket tag, strips it and tail-calls `nn::socket::Send`; bad fds get errno `0x58` | C |
| `0x7004c969a0` | sendmsg(): checks the socket tag, strips it and tail-calls `nn::socket::SendMsg`; bad fds get errno... | C |
| `0x7004c96a00` | sendmmsg(): checks the socket tag, strips it and tail-calls `nn::socket::SendMMsg`; bad fds get err... | C |
| `0x7004c96a60` | accept(): strips the socket tag, calls `nn::socket::Accept` and translates the new fd back into an... | C |
| `0x7004c96ad0` | bind(): strips the socket tag and tail-calls `nn::socket::Bind`; bad fds get errno `0x58` | C |
| `0x7004c96b30` | connect(): strips the socket tag and tail-calls `nn::socket::Connect`; bad fds get errno `0x58` | C |
| `0x7004c96b90` | getpeername(): strips the socket tag and tail-calls `nn::socket::GetPeerName`; bad fds get errno `0x58` | C |
| `0x7004c96bf0` | getsockname(): strips the socket tag and tail-calls `nn::socket::GetSockName`; bad fds get errno `0x58` | C |
| `0x7004c96c50` | setsockopt(): strips the socket tag and tail-calls `nn::socket::SetSockOpt`; bad fds get errno `0x58` | C |
| `0x7004c96cb0` | getsockopt(): strips the socket tag and tail-calls `nn::socket::GetSockOpt`; bad fds get errno `0x58` | C |
| `0x7004c96d10` | listen(): strips the socket tag and tail-calls `nn::socket::Listen`; bad fds get errno `0x58` | C |
| `0x7004c96d70` | sockatmark(): strips the socket tag and calls `nn::socket::SockAtMark`, holding errno 9 in `x19` for... | C |
| `0x7004c96de0` | shutdown(): strips the socket tag and tail-calls `nn::socket::Shutdown`; bad fds get errno `0x58` | C |
| `0x7004c96e40` | socket(): calls `nn::socket::Socket`, converts the result to an nnmusl fd and stores errno 0x9 when... | C |
| `0x7004c96e90` | gethostbyname(): 16-byte tail into `f_70052329f0` (`nn::socket::GetHostEntByName`) | C |
| `0x7004c96ea0` | gethostbyaddr(): 16-byte tail into `f_7005232a00` (`nn::socket::GetHostEntByAddr`) | C |
| `0x7004c96eb0` | hstrerror(): 16-byte tail into `f_7005232a10` (`nn::socket::HStrError`) | C |
| `0x7004c96ec0` | getaddrinfo(): 16-byte tail into `f_7005232a20` (`nn::socket::GetAddrInfo`) | C |
| `0x7004c96ed0` | freeaddrinfo(): 16-byte tail into `f_7005232a30` (`nn::socket::FreeAddrInfo`) | C |
| `0x7004c96ee0` | gai_strerror(): 16-byte tail into `f_7005232a40` (`nn::socket::GAIStrError`) | C |
| `0x7004c96ef0` | getnameinfo(): zero-extends arguments `x3` and `x5`, then tail-calls `f_7005232a50` (`nn::socket::GetNam`... | C |
| `0x7004c96f00` | socket write path: strips the `0x303` tag, calls `nn::socket::Write` and leaves errno 9 in `x19` on error | C |
| `0x7004c96f70` | socket read path: strips the `0x303` tag, calls `nn::socket::Read` and leaves errno 9 in `x19` on error | C |
| `0x7004c96fe0` | socket close path: strips the `0x303` tag, calls `nn::socket::Close` and leaves errno 9 in `x19` on error | C |
| `0x7004c97050` | poll(): walks the caller's pollfd array (`x1` entries), translates each fd and calls `nn::socket::Po`... | C |
| `0x7004c971f0` | fcntl on a socket: strips the `0x303` tag, special-cases command 4 (`x1` = 0x4) and tail-calls `nn::so`... | C |
| `0x7004c972e0` | select(): converts nfds from `x0`-1 back to the tagged form, calls `nn::socket::Select` and reports e... | C |
| `0x7004c97350` | ioctl on a socket: strips the `0x303` tag, builds the request word `0x998a`/`0xbffb0000` and calls nn::... | C |
| `0x7004c97400` | getherror(): 16-byte tail into `f_7005232ad0` (`nn::socket::GetHError`) | C |
| `0x7004c97410` | reads a socket fd's status flags: strips the `0x303` tag, calls `nn::socket::Fcntl` with `x1` = 0x3 and... | C |
| `0x7004c974a0` | lstat(): opens the path with open(), fills the stat buffer through `f_7004c95b50` and closes the fd... | C |
| `0x7004c97500` | getter: returns the 64-bit field at `x0`+0x8, with no other operation | I |
| `0x7004c97510` | resolves a TLS slot: reads the module index from [`x0`], indexes the thread's TLS vector at tpidr+0... | I |
| `0x7004c97620` | `__set_tp`: stores `x0` into the thread pointer slot at tpidrro+`0x1f0` | C |
| `0x7004c97630` | `__get_tp`: returns the thread pointer stored at tpidrro+`0x1f0` | C |
| `0x7004c97640` | `__get_tls_data`: returns the thread pointer from tpidrro+`0x1f0` minus `0x18`, the TLS data block | C |
| `0x7004c97650` | frees a thread's dead TLS destructor entries under the mutex at +`0xc54`, calling nnosFreeMemoryFor... | C |
| `0x7004c97740` | walks the module list at +`0x130` under the +`0xc54` mutex and frees each remaining TLS block with nn... | C |
| `0x7004c977a0` | stores a destructor record at dtors[`x19`] (array at +`0xc68`) and bumps the reference count at [`x20`+... | I |
| `0x7004c97820` | clears a thread's TLS destructor table: memsets the array at +`0xc68` (8 bytes per entry from the c... | I |
| `0x7004c978b0` | looks up the destructor record for module index `x20` in the thread's table at +`0xc68` and clears th... | I |
| `0x7004c97940` | queues a new TLS destructor for the current thread: links the record at +`0x18`/+`0x20` and stores th... | I |
| `0x7004c97a50` | collects the current thread's pending TLS destructors into the caller's array under the +`0xc58` mutex | I |
| `0x7004c97b40` | TLS allocator dispatch: under the +`0xc5c` mutex, allocates the thread's TLS block with nnosAllocat... | I |
| `0x7004c97e10` | searches the loaded-module TLS table by name with strcmp and returns the module's record, holding... | I |
| `0x7004c981c0` | frees one module's TLS blocks during fini: loops under the +`0xc5c` mutex calling nnosFreeMemoryFor... | I |
| `0x7004c98310` | `__cxa_thread_atexit`: allocates a `0x30`-byte record with nnosAllocateMemoryForThreadLocal, stores f... | I |
| `0x7004c98370` | runs the current thread's TLS destructors: takes the +`0xc58` mutex, calls each recorded destructor... | I |
| `0x7004c98460` | `__nnmusl_call_tls_dtors_for_module`: walks the current thread's destructor list under the +`0xc58` m... | C |
| `0x7004c98580` | `__nnmusl_get_number_uncalled_tls_dtors`: calls `f_7004c97a50` with a stack out-parameter and returns... | C |
| `0x7004c985b0` | `__nnmusl_get_tls_dtors_status`: calls `f_7004c97a50` with a stack out-parameter and returns the stat... | C |
| `0x7004c985e0` | `__nnmusl_init_dso`: sets up the per-module TLS tables (nnosGetModuleCountMax, memset) and the thre... | C |
| `0x7004c98ff0` | registers one loaded module with the TLS tables: takes its init image and size from +`0xd0`, clears... | I |
| `0x7004c99290` | `__nnmusl_fini_dso`: tears down the module TLS tables under the mutex, freeing blocks with `f_7004c9`... | C |
| `0x7004c995b0` | `__tls_get_addr`: resolves a dynamic TLS block for the current thread, allocating and memcpy-ing th... | C |
| `0x7004c996f0` | assigns TLS offsets to the module range `x1`..`x2` (stride (`x2`-`x1`)>>3), allocating thread-local memor... | I |
| `0x7004c99b60` | copies a module's TLS init image into the current thread's block: memsets the block, then memcpy... | I |
| `0x7004c99c90` | runs the thread's remaining TLS destructors (`f_7004c98370`) and then frees its TLS memory (f_7004c... | I |
| `0x7004c99ce4` | finalizes a mutex object: one tail into `f_7005231e70` (`nn::os::FinalizeMutex`) | C |
| `0x7004c99cf0` | `nn::crypto::GenerateCryptographicallyRandomBytes:` lazy-inits the "csrng" service (mutex at +`0x828`... | C |
| `0x7004c99e50` | virtual dispatch thunk: loads the object from [`x0`] and jumps through vtable slot 1 ([vtable+0x8])... | I |
| `0x7004c99e68` | forwards to `nn::sf::impl` with the object advanced by `0x18` | C |
| `0x7004c99e70` | `nn::sf` client teardown: checks the impl at `x0`+`0x18`, then cancels through the hipc calls using the... | I |
| `0x7004c99f40` | adjustor thunk: returns `x0` advanced by `0x10` (a base-class subobject pointer) | I |
| `0x7004c99f48` | vtable slot 3 method returning 0: a constant result with no state read (known shape=const) | I |
| `0x7004c99f50` | vtable-side helper: passes the object at `x0`+0x8 and the 16-byte value loaded from `x1` to `f_7004c99`... | I |
| `0x7004c99f64` | adjustor thunk: returns `x0` advanced by 0x8 (base-object pointer) | I |
| `0x7004c99f6c` | adjustor thunk: backs `x0` off by 0x8, undoing the +0x8 base-object adjustment | I |
| `0x7004c99f74` | submits a hipc/cmif service request: reads the command id at +0x4, builds the payload with f_7004... | I |
| `0x7004c9a0f0` | shared hipc request builder used by 485 call sites: rejects an argument count below 1 and fills t... | I |
| `0x7004c9a81c` | links the request object at [`x0`] = `x1`, copies the header words and packs the handle with `f_7004c9`... | I |
| `0x7004c9a8f0` | packs a hipc handle token: combines the low two bits of `x0`+0x8 with the flag byte at [`x0`] into a... | I |
| `0x7004c9aa20` | vtable slot 4 method: forwards to `f_7004c005c0` twice, once with `x1`+`0xd58` and once with `x1`+`0x828` | I |
| `0x7004c9aa70` | `nn::diag` diagnostic report: takes the mutex at `x0`+`0x198` and emits the message through the `nn::dia`... | C |
| `0x7004c9ab50` | varargs thunk for `nn::diag::detail:` spills `x7` and vector argument registers 2-7 into a stack bloc... | C |
| `0x7004c9aba0` | varargs thunk for `nn::diag::detail:` spills `x6` and `x7` plus vector registers 2-7, then calls f_7005... | C |
| `0x7004c9ac00` | varargs thunk: spills `x7` and vector regs 2-7, zeroes the 32-bit slot at `x29`-0x4, then calls f_700... | C |
| `0x7004c9ac70` | offsets `x4` by `0x72b` (a source-file name) and calls `f_7005232cb0` | C |
| `0x7004c9ac90` | offsets `x0` by `0x72b`, calls `f_7005232cc0` with `x3`=0, then tail-calls `f_7004c9acb0` | C |
| `0x7004c9acb0` | offsets the message pointer `x0` by `0x72b` and calls `f_7005232ca0` with `x3`=0 (one caller) | C |
| `0x7004c9ace0` | offsets `x0` by `0x72b` and calls `f_7005232c90` with `x3`=0 | C |
| `0x7004c9ad10` | diag handler with 52 elided ops: locks an `nn::os::SdkMutex`, calls `f_7004c9ae90` and `f_7005232c70`,... | C |
| `0x7004c9ae50` | adds `0x72b` to `x5` and tail-calls `f_7005232cd0` | C |
| `0x7004c9ae60` | adds `0x72b` to `x1`, zeroes `x4` and tail-calls `f_7005232cd0` | C |
| `0x7004c9ae80` | `nn::diag::SetAssertionFailureHandler:` stores the handler pointer `x0` in the global block at +`0x848` | C |
| `0x7004c9ae90` | clamps a small index to 3: returns `x0` when it is below 3, otherwise the constant 3 | I |
| `0x7004c9aea0` | empty stub: writes 0 to `x0` only, with two unreachable `rt_udf` trap sites | I |
| `0x7004c9aeb0` | nndetailUnexpectedDefaultImpl: offsets `x0` by `0x72b`, moves `x2` into `x3` and calls `f_7005232cb0` | C |
| `0x7004c9aee0` | nndetailUnexpectedDefaultNoMessageImpl: passes `x2`=0 and the offset message to nndetailUnexpectedD... | C |
| `0x7004c9af00` | nndetailDiagAbortFormatImpl: spills `x5`..`x7` and the vector argument block to the stack, then calls... | C |
| `0x7004c9af60` | nndetailDiagAbortImpl: adds `0x72b` to `x4` and calls `f_7005232cb0` | C |
| `0x7004c9af80` | nndetailDiagAbortNoMessageImpl: offsets `x0` by `0x72b`, zeroes `x3` and calls `f_7005232cb0` | C |
| `0x7004c9afb0` | nndetailDiagOnAssertionFailureFormat: builds the stack argument block, calls `f_7005232cd0`, reload... | C |
| `0x7004c9b010` | tail-calls `f_7005232cd0` after adding `0x72b` to `x5` (same 9-line shape as `f_7004c9ae50`) | C |
| `0x7004c9b020` | tail-calls `f_7005232cf0` with every register unchanged | C |
| `0x7004c9b030` | formats the va_list with `nn::util::VFormatString` into a stack buffer and calls `f_7005232d10` | C |
| `0x7004c9b0f0` | reads the buffer pointer at +`0x10`, copies the `x2`-sized data with memcpy into it and calls f_7004c... | I |
| `0x7004c9b188` | tests the byte at +`0x28` and the result of `f_7005232d20`, memmove's the data, then clears ST8[`x19`+0... | I |
| `0x7004c9b290` | formats into a `0x1d0`-byte frame with `nn::util::VFormatString` and calls `f_7005232d10` | C |
| `0x7004c9b390` | stores `x1` and the pair {`x2`, `0x101`} in a stack block and calls `f_7005232d10` | C |
| `0x7004c9b3c0` | nndetailDiagVLogImplForC: copies the `0x20`-byte va_list at `x2` onto the stack and calls `f_7005232440` | C |
| `0x7004c9b3f0` | nndetailDiagLogImplForC: spills `x2`..`x7` and the vector argument block, then calls `f_7005232440` | C |
| `0x7004c9b460` | tail-calls `f_7005232430` with the registers unchanged | C |
| `0x7004c9b470` | walks the log-observer list under an `nn::os` reader/writer lock, calling `f_7004c005c0` per node aft... | C |
| `0x7004c9b5a0` | unregisters the log observer then re-initialises its holder at +`0x290` (zeroes +0x0, byte +`0x10`, +... | C |
| `0x7004c9b5f0` | `nn::diag::UnregisterLogObserver:` write-locks, walks the +`0x2b0` observer list calling `f_7004c005c0`... | C |
| `0x7004c9b740` | `nn::diag::InitializeLogObserverHolder:` stores `x1` at +0x0, clears the byte at +`0x10` and stores `x2`... | C |
| `0x7004c9b750` | `nn::diag::RegisterLogObserver:` write-locks the observer lock and walks the +`0x2b8` list calling f_... | C |
| `0x7004c9b860` | clears the observer holder at +`0x290` (unregister, zero fields) and tail-calls RegisterLogObserver | C |
| `0x7004c9b8a0` | default log observer: formats a timestamped line with "%s%d:%02d:%02d.%03d [%-5.63s] " via GetSys... | C |
| `0x7004c9baf0` | `nn::diag::EnableDefaultLogObserver:` tests the flag byte at +`0x2a0` and tail-calls Register or Unre... | C |
| `0x7004c9bb20` | write-locks the observer lock, clears the +`0x10` byte of every list node, releases and tail-calls... | I |
| `0x7004c9bb70` | `nn::diag::GetProcessName:` fetches the name via `f_7005232de0` and memcpy's it into the caller's buffer | C |
| `0x7004c9bbe0` | empty stub for `nn::diag::OnResultThrow:` 8 lines, prologue and return only, 3 unreachable `rt_udf` t... | C |
| `0x7004c9bbf0` | empty stub for `nn::diag::OnResultHandle:` 8 lines, prologue and return only, 3 `rt_udf` trap sites | C |
| `0x7004c9bc00` | empty stub for `nn::diag::OnResultRethrow:` 8 lines, prologue and return only, 3 `rt_udf` trap sites | C |
| `0x7004c9bc10` | empty stub for `nn::diag::OnResultCatch:` 8 lines, prologue and return only, 3 `rt_udf` trap sites | C |
| `0x7004c9bc20` | empty stub for `nn::diag::OnResultMiss:` 8 lines, prologue and return only, 3 `rt_udf` trap sites | C |
| `0x7004c9bc30` | nndiagAbort: offsets `x0` by `0x72b`, zeroes `x3` and calls `f_7005232cb0` | C |
| `0x7004c9bc60` | `nn::detail::UnexpectedDefaultImpl:` takes the SdkMutex at +`0x2f0` and calls `f_7005232c70` between tw... | C |
| `0x7004c9bcf0` | zeroes `x2` and forwards the offset message to `nn::detail::UnexpectedDefaultImpl` at `f_7005232e00` | C |
| `0x7004c9bd10` | tests `LD8[x0]` against `0xde`, uses strcmp, then indexes an 8-byte-stride table and adds `x20` to its... | I |
| `0x7004c9be10` | returns 1 when `x0` is null (zero), otherwise 0 | I |
| `0x7004c9be20` | returns 1 when `x0` is non-null, otherwise 0 | I |
| `0x7004c9be30` | address-range test: (`ROR64`(`x0` - `0x8000000`, 27) & `0x1fffffffff`) compared against `0xfff` | I |
| `0x7004c9be50` | takes strlen of `x0` and tail-calls `f_7005232dc0` with the length | I |
| `0x7004c9be80` | empty stub: 8 lines with no operations at all, plus 3 unreachable `rt_udf` trap sites | I |
| `0x7004c9be90` | scans backward from `x2`+`x3`-1 for a `0x5c` (backslash) byte and splits the buffer into two {pointer,l... | I |
| `0x7004c9bf20` | scans `x1` bytes from `x0` comparing each against `x8`, branching on a match found near L_7004c9bfb4 | I |
| `0x7004c9c000` | `nn::diag::GetBacktrace:` zeroes five 8-byte slots then calls `nn::diag::Backtrace` (`f_7005232e40`), f... | C |
| `0x7004c9c07c` | calls `f_7005232e60` on `x0` and returns the low bit of its result (3 callers) | I |
| `0x7004c9c0b0` | `nn::diag::GetBacktrace` with a 64-bit frame count: same five-slot block and `f_7005232e40`, reading... | C |
| `0x7004c9c12c` | `nn::diag::Backtrace` constructor: zeroes the object via `f_7004c9c164` then calls `f_7005232e70` and f... | C |
| `0x7004c9c164` | zeroes a backtrace object: clears the fields at +0x0 through +`0x48` (`0x50` bytes) | I |
| `0x7004c9c1b0` | `nn::diag::InitializeAbortObserverHolder:` stores `x1` at +0x0 and clears the byte at +`0x10` | C |
| `0x7004c9c1c0` | `nn::diag::RegisterAbortObserver:` write-locks, then links node `x19` into the abort-observer list (S... | C |
| `0x7004c9c220` | `nn::diag::UnregisterAbortObserver:` write-locks and re-links the list after matching the node `x19`... | C |
| `0x7004c9c2f0` | `nn::diag::EnableDefaultAbortObserver:` stores the flag `x0` through the global pointer at +`0xe80` | C |
| `0x7004c9c300` | `nn::diag::InitializeSdkAbortObserverHolder:` stores `x1` at +0x0 and clears the byte at +`0x10` | C |
| `0x7004c9c310` | `nn::diag::RegisterSdkAbortObserver:` write-locks and pushes `x19` onto the SDK abort-observer list | C |
| `0x7004c9c370` | `nn::diag::UnregisterSdkAbortObserver:` write-locks and unlinks the matching SDK abort observer | C |
| `0x7004c9c440` | `nn::diag::IsDebuggerAttached:` issues `f_7004d7019c` with `x1`=8 and reports `x0` as the attached flag | C |
| `0x7004c9c490` | forwards to `f_7005232ec0` (`nn::diag::detail`) with the registers unchanged | C |
| `0x7004c9c4a0` | `nn::diag::GetAllModuleInfo:` passes the buffer `x1` with a null output pointer (`x3`=0) to `f_7005232ed0` | C |
| `0x7004c9c4d0` | `nn::diag::GetRequiredBufferSizeForGetAllModuleInfo:` queries `f_7005232ed0` with `x1`/`x2` null and `x3`=1... | C |
| `0x7004c9c510` | forwards to `f_7005232ee0` (`nn::diag::detail`) with the registers unchanged | C |
| `0x7004c9c520` | forwards directly to `nn::lm::Initialize` (`f_7005232f00`) | C |
| `0x7004c9c530` | forwards to `f_7005232f20` (`nn::diag::detail`) with the registers unchanged | C |
| `0x7004c9c540` | forwards to `f_7005232f30` (`nn::diag::detail`) with the registers unchanged | C |
| `0x7004c9c550` | forwards to `f_7005232f40` (`nn::diag::detail`) with the registers unchanged | C |
| `0x7004c9c560` | calls `f_7004d7018c` with `x0`=0 and `x2`=4, then spins forever in the goto L_7004c9c580 loop | I |
| `0x7004c9c590` | clears the 16-bit field at TPIDRRO+`0x100` and tail-calls `f_7004d7021c` when TPIDRRO+`0x102` is non-zero | I |
| `0x7004c9c5b0` | abort-observer entry: runs `f_7005232e10` and `f_7005232e80` when the byte at global +`0xe80` is set, t... | I |
| `0x7004c9c630` | walks the SDK abort-observer chain under a read lock, calling each node through its vtable until... | I |
| `0x7004c9c690` | when bit 0 of `x1` is set, calls `f_7005232f50` with `x2` = `x0`-1 and a zeroed 16-byte block | I |
| `0x7004c9c6c0` | prints a backtrace: collects frames with `nn::diag::GetBacktrace` and symbols through `nn::diag::IsS`... | C |
| `0x7004c9c820` | `nn::diag::PrintModules:` zeroes its module-info block then calls `f_7005232f60`, `f_7005232f70` and f_... | C |
| `0x7004c9c880` | `nn::diag::PrintBacktraceItem:` with `x1` bit 0 set, calls `f_7005232f50` with `x2` = `x0`-1 and a zeroed b... | C |
| `0x7004c9c8b0` | one-time init: `__cxa_guard_acquire` and `nn::os::InitializeReaderWriterLock` at +`0x2f8`, returning th... | I |
| `0x7004c9c940` | write-locks the lock at `x0`+`0x10`, clears each node's +`0x10` byte, releases, then tail-calls `nn::os:`... | I |
| `0x7004c9c990` | one-time init guarded at +`0x300` with `__cxa_guard_acquire` and InitializeReaderWriterLock, returnin... | I |
| `0x7004c9ca20` | third copy of the walk-and-clear: write lock, `ST8[node+0x10]`=0 per node, release, tail FinalizeRe... | I |
| `0x7004c9ca70` | tail-calls `f_7004d70194` only when `x1` is non-zero | I |
| `0x7004c9ca80` | one-time initialiser at +`0x388`: calls `f_7004c9caf8`, then copies the 8-byte field at +`0x390` into `x0` | I |
| `0x7004c9caf8` | resolves the module from the global at +`0xe60` with `f_7005232f90` and stores the returned range at... | I |
| `0x7004c9cb64` | zero-initialises a `0x20`-byte object: +0x0, the 16 bytes at +0x8 and the byte at +`0x18` | I |
| `0x7004c9cb74` | stores `x1` at +0x0 and `x2` at +`0x10`, then sets the flag byte at +0x8 to 1 | I |
| `0x7004c9cb98` | reads the flag at +0x8, compares the pointer at +0x0 with the limit at +`0x10`, calls `f_7004d7000c`... | I |
| `0x7004c9cc44` | returns `x0 + 0x20`, the address of the second member | I |
| `0x7004c9cc50` | large routine over an `nn::ro` module handle: `nn::ro::detail` (`f_7005232fd0`) first, then `f_7005232f6`... | C |
| `0x7004c9cea0` | resolves a range with `f_7005232f90` and memcpy's its contents into `x0`, returning 0 on a miss | I |
| `0x7004c9cf10` | builds a symbol name: memcpy's the module name read from `x24`+`0x20` after `f_7005232f60`, `f_7005232f7`... | I |
| `0x7004c9d090` | walks the ro data range bounded by nndetailRoGetRoDataStart and nndetailRoGetRoDataEnd through f_... | C |
| `0x7004c9d120` | resolves the module from the object at +`0x48` with `f_7005232ff0` and `f_7005232fc0` and returns its p... | I |
| `0x7004c9d170` | iterates the module list opened by `f_7005232fb0`, taking pointers from `f_7005232fc0` | I |
| `0x7004c9d238` | returns `x0 + 0x48`, an interior pointer into the object | I |
| `0x7004c9d240` | range test: compares address `x19` with the range from `f_7005232fd0`, aborting via `f_700522f3d0` when... | I |
| `0x7004c9d2a0` | walks a module/segment table opened by `f_7005233000`, stepping with `f_7005233010`, `f_7005233020`, f_... | I |
| `0x7004c9d3a0` | matches a module name with strcmp while stepping the `f_7005233000`, `f_7005233010`, `f_7005233020` and... | I |
| `0x7004c9d440` | resolves the symbol for address `x19` via `f_7005232fd0` and `f_7005232f50`, aborting with `f_700522f3d0`... | I |
| `0x7004c9d520` | helper for `f_7004c9d440`: calls `f_7005232f50` on the stack buffer at `x29`+`0x18` and returns its resul... | I |
| `0x7004c9d570` | fills dynamic-segment info: `nn::ro::FindDynamicSegment` on the module from `f_7005232fd0`, storing t... | C |
| `0x7004c9d670` | advances the cursor at +`0x1c` while it is below the count at +`0x18`, returning 1, or 0 once the ran... | I |
| `0x7004c9d690` | stores `x1` into the cursor field at +`0x1c` | I |
| `0x7004c9d698` | returns the cursor field at +`0x1c` | I |
| `0x7004c9d6a0` | returns the count field at +`0x18` | I |
| `0x7004c9d6a8` | returns the base at +0x8 plus the 32-bit offset of record[cursor] from the `0x18`-stride table at +0x0 | I |
| `0x7004c9d6c8` | returns the 64-bit field at +`0x10` of the `0x18`-byte record at the cursor (+`0x1c`) | I |
| `0x7004c9d6e0` | returns the base at +`0x10` plus the 64-bit field at +0x8 of the record at the cursor | I |
| `0x7004c9d700` | returns the low nibble (`x8` & 0xf) of the record's byte at +0x4 | I |
| `0x7004c9d720` | walks `x2` bytes from `x1` calling `f_7004c9c07c` until it reports a hit, returning the travelled offset | I |
| `0x7004c9d7cc` | calls `f_7005233090` with `x0` and returns (14-line wrapper) | I |
| `0x7004c9d7f0` | initialises a range with `f_70052330a0` and then calls `f_7005232e60` | I |
| `0x7004c9d844` | sets up a frame descriptor: calls `f_7004c9db40` on `x0`+`0x40` and `f_7004c9dc30`, then stores `x1` at +`0x50` | I |
| `0x7004c9d8d4` | tests the pointer at +`0x50` then walks with `f_7004c9dd30`, `f_7004c9dd90` and `f_7004c9ddb0`, returning... | I |
| `0x7004c9da98` | stores `x3` at +`0x60` and forwards to `f_70052330a0` with `x1` and `x2` | I |
| `0x7004c9dad8` | splices a frame node: copies the parent's +`0x50`/+`0x58` link in, sets +0x8 and a back-pointer at -`0x18` | I |
| `0x7004c9db40` | fiber stack probe: uses `nn::os::GetCurrentFiber`, GetCurrentThread and GetThreadStackInfo to test... | C |
| `0x7004c9dc30` | stack-bounds test via `nn::os::GetCurrentStackInfo`, GetCurrentThread and GetThreadStackInfo, witho... | C |
| `0x7004c9dd30` | returns 0 for a null pointer, otherwise walks the node chain and returns a pointer out of it | I |
| `0x7004c9dd90` | returns its argument `x0` unchanged (13-line identity accessor) | I |
| `0x7004c9ddb0` | compares the address at `x1` with `x0` and runs `f_7004c9e0b4` (the inverse test) on a miss | I |
| `0x7004c9deb0` | tests the pointer at +`0x50` and returns the stack slot at `sp`+`0x18` (the `x9` input on the miss path) | I |
| `0x7004c9df08` | returns the pointer field at +`0x60` | I |
| `0x7004c9df20` | `nn::diag::GetBacktrace` (four-pointer form): zeroes its locals, calls `f_7004c9dfac` and then f_7005... | C |
| `0x7004c9dfac` | zeroes the object at `x0` with `f_7004c9c164`, then calls `f_70052330b0` with `x2` and `x3` | I |
| `0x7004c9e000` | `nn::diag::GetBacktrace` (3-argument form): zeroes its locals, calls `f_7004c9e07c` and then `f_700523`... | C |
| `0x7004c9e07c` | zeroes the object with `f_7004c9c164` then calls `f_70052330c0` with `x1` | I |
| `0x7004c9e0b4` | inverts `f_7004c9e0e0`: returns 1 when that helper returns 0 | I |
| `0x7004c9e0e0` | returns 1 when the 32-bit word at `x0` is zero, otherwise 0 | I |
| `0x7004c9e100` | `nn::fs::dbm:` aligns `x0`+1 down to an 8-byte boundary ((`x0`+1) & ~7) | C |
| `0x7004c9e10c` | `nn::fs::dbm` read: returns result `0x35ec02` when the handle at +0x8 is null, else 4 indirect IStora... | C |
| `0x7004c9e298` | `nn::fs::dbm` vtable slot 3: rejects a null `x2`/`x3`, forwards `LD64[x0+0x18]` to `nn::fs::IStorage`, `0x35`... | C |
| `0x7004c9e350` | `nn::fs::dbm` storage routine (576 bytes): 6 indirect `nn::fs::IStorage` calls, returning `0x35ec02` wh... | C |
| `0x7004c9e590` | `nn::fs::dbm` vtable slot 2: the same null-checked IStorage forward as slot 3, `0x35ec02` when +0x8 i... | C |
| `0x7004c9e648` | initialises a dbm object: vtable from the global at +`0xe90`, clears +`0x10`..+`0x1f`, the byte at +0x2... | C |
| `0x7004c9e670` | `std::__1` shared-ptr release path: copies the control block `x1`+0x8 into `x20` and calls `std::__1::__`... | C |
| `0x7004c9e734` | clears the 32-bit field at +`0x38` | C |
| `0x7004c9e740` | `nn::fs::dbm` entry (652 bytes): `f_7005233170` and `f_7005233180` plus 3 indirect IStorage calls, `0x35`... | C |
| `0x7004c9e9cc` | `nn::fs::dbm` size query: calls IStorage with `x0`=0, `x1`=8 through the handle at +`0x18`, `0x35ec02` when... | C |
| `0x7004c9ea58` | `nn::fs::dbm` chunked I/O: splits on the 32-bit block count at `x3`+0x4 across 3 indirect IStorage ca... | C |
| `0x7004c9ec2c` | `nn::fs::dbm` transfer loop (568 bytes): 5 indirect IStorage calls, comparing length `x3` against `x8`... | C |
| `0x7004c9ee64` | `nn::fs::dbm` probe: null-checks +0x8 and `x1` then calls IStorage with `x0`=0, `x1`=8 | C |
| `0x7004c9eee8` | returns `x1` - 1 | C |
| `0x7004c9eef0` | `nn::fs::dbm` erase/lookup: 2 indirect IStorage calls then `f_70052331a0`, `0x35ec02` when the +0x8 han... | C |
| `0x7004c9efe0` | `nn::fs::dbm` routine (660 bytes): 7 indirect IStorage calls, returning `0x35ec02` when the +0x8 hand... | C |
| `0x7004c9f274` | returns `x1` + 1 | C |
| `0x7004c9f27c` | `nn::fs::dbm` bound check: compares the word at +`0x38` with `x3`+1 and the 0x8/`0x10` strides before one... | C |
| `0x7004c9f3b8` | `nn::fs::dbm` read: masks `x2` to a 31-bit offset after null-checking +0x8, `x1` and `x3`, then calls ISt... | C |
| `0x7004c9f468` | `nn::fs::dbm` write: the same +`0x38` bound test as `f_7004c9f27c` then one indirect IStorage call (344... | C |
| `0x7004c9f5c0` | `nn::fs::dbm` chunk transfer: compares `x2` with the chunk size in `x26` before one indirect IStorage c... | C |
| `0x7004c9f700` | `nn::fs::dbm` block loop: `0x10` and 0x8 strides with the `0xec02` error base and one indirect IStorage... | C |
| `0x7004c9f804` | `nn::fs::dbm` read entry: 2 indirect IStorage calls through the handle at +`0x18`, `0x35ec02` when +0x8... | C |
| `0x7004c9f8ec` | `nn::fs::dbm` aligned read: masks `x2` to 31 bits and rounds (x+1) down to 8 before one virtual IStor... | C |
| `0x7004c9f990` | `nn::fs::dbm` largest-path routine (788 bytes): 4 indirect calls through `LD64[x8+0x18]` plus f_70052... | C |
| `0x7004c9fca4` | `nn::fs::dbm:` 2 indirect IStorage calls, `0x35ec02` when the +0x8 handle is null (264 bytes) | C |
| `0x7004c9fdac` | `nn::fs::dbm` probe: calls IStorage with `x0`=0 and `x1`=8 via the +`0x18` handle and branches on the result | C |
| `0x7004c9fe40` | `nn::fs::dbm` routine (400 bytes): 2 indirect IStorage calls, `0x35ec02` when the +0x8 handle is null | C |
| `0x7004c9ffd0` | `nn::fs::dbm` vtable slot 0: reinstalls the vtable from global +`0xe90`, dispatches on the +`0x30` memb... | C |
| `0x7004ca0040` | `nn::fs::dbm` vtable slot 1: vtable reinstall plus dispatch on +`0x30`, ending in `f_70052331f0` with x... | C |
| `0x7004ca00c4` | `nn::fs::dbm` vtable slot 4 thunk: forwards the +0x8 member through its vtable slot +`0x20`, `0x35ec02`... | C |
| `0x7004ca00e4` | `nn::fs::dbm` vtable slot 5: tests the byte at +`0x20` and makes 2 indirect IStorage calls, error 0x3... | C |
| `0x7004ca01c8` | `nn::fs::dbm` vtable slot 6: writes the object's field +`0x18` back through `x1`, `0x35ec02` when +0x8 is... | C |
| `0x7004ca01f0` | `nn::fs::dbm` vtable slot 7: compares `x3` with 2 then makes one virtual IStorage call on the +0x8 ha... | C |
| `0x7004ca02c4` | initialises a `0x60`-byte dbm object: two vtables from globals +`0xe98` and +`0xe90` plus clears +`0x20`.... | C |
| `0x7004ca0310` | dbm constructor body: stores `x1` at +0x8, packs clz(`x2`) beside `x2` at +`0x48`, then tail-calls f_7005... | C |
| `0x7004ca03e8` | forwards to `f_70052331b0` with the cursor pair at +`0x58` and +`0x5c` and the word from +`0x48` | C |
| `0x7004ca0400` | nulls the handle at +0x8 and stores `x8` at +`0x48` | C |
| `0x7004ca0410` | dbm type check: compares the word at +`0x48` with `x22` and calls `f_70052331b0`, returning 0 on a mism... | C |
| `0x7004ca049c` | returns the `nn::fs` result code `0x313c02` (two `rt_udf` trap sites follow) | C |
| `0x7004ca04b0` | `nn::fs::dbm:` returns `0x2f5e02` when `x3` is zero, else `f_7005233260` plus one indirect IStorage call | C |
| `0x7004ca0620` | `nn::fs::dbm` iteration step over the +`0x58` cursor with `f_70052331b0`, error result `0x24ea02` | C |
| `0x7004ca0760` | `nn::fs::dbm:` the same `0x2f5e02` guard on `x3` as `f_7004ca04b0`, then `f_7005233260` and one indirect IS... | C |
| `0x7004ca08d0` | `nn::fs::dbm` transfer: compares `x3` with 2 and makes 2 indirect calls (`f_7005233260` and `f_7005233200`) | C |
| `0x7004ca0ae4` | dbm lookup: calls `f_7005233160` with a stack result pointer then `f_70052331a0`, returning 0 on failure | C |
| `0x7004ca0b90` | `std::__1` shared-count dispatch: installs the vtables from globals +`0xe98` and +`0xe90` and calls the... | C |
| `0x7004ca0c10` | deleting twin of `f_7004ca0b90`: installs both vtables, dispatches on +`0x40`, then tail-calls operat... | C |
| `0x7004ca0c9c` | forwards the member at +`0x18` through its vtable slot +`0x20`, returning `0x35ec02` when it is null | I |
| `0x7004ca0cbc` | dbm init: calls `f_7005233220`, installs the vtable from global +`0xea0` and makes +`0x60` an empty rin... | C |
| `0x7004ca0d00` | second dispatch flavour of `f_7004ca0b90`: vtables from +`0xe98` and +`0xe90`, calls the member at +`0x40` | C |
| `0x7004ca0d80` | destructor body: calls `f_70052332b0` then tail-calls operator delete | C |
| `0x7004ca0db0` | copy/assign of the dbm object: reads +0x8, +`0x18` and +`0x20` from `x4`, calls `f_7005233230` and f_7005... | C |
| `0x7004ca0ea0` | walks the ring list rooted at `x0`+`0x60`, comparing +`0x68` with the head, calling `f_70052332e0` per node | C |
| `0x7004ca0fb0` | walks the ring list at +`0x60` with 3 indirect calls and ends in `f_7005233240` | C |
| `0x7004ca10c8` | resolves the node from `x1` through vtable slot +`0x18` of the object at `x20`+`0x78`, storing the result... | I |
| `0x7004ca1160` | `nn::fs::dbm` largest routine (1080 bytes): 5 indirect calls with memcpy over the +`0x60` ring list (... | C |
| `0x7004ca1598` | forwards the node at `x1`+`0x18` through vtable slot +`0x28` of the object at `x0`+`0x78` | I |
| `0x7004ca1600` | indexes a `0x20`-stride record array (`x9`<<5) and stores a 16-byte pair at +`0x10` when `x1` differs fro... | I |
| `0x7004ca1670` | walks the +`0x60` ring list with 3 indirect calls, using `f_7005233300` and `f_7005233270` | C |
| `0x7004ca17d0` | grows a buffer: computes `x3`+`x1` and memcpy's the old contents when the new size is larger | I |
| `0x7004ca19a0` | walk of the +`0x60` ring list with 3 indirect calls and no named helper | C |
| `0x7004ca1ab0` | 3-indirect dispatch over the list with the `x3` == 2 argument test, ending in `f_7005233280` | C |
| `0x7004ca1be4` | increments the 32-bit reference count at +`0x70` | C |
| `0x7004ca1c00` | release: decrements the reference count at +`0x70` and tears down the ring list at +`0x60` with 16 in... | C |
| `0x7004ca1f64` | one-line forwarder: tail-calls `f_7004ca1f70`, with 2 unreachable trap sites in its 12-byte body | I |
| `0x7004ca1f70` | byte-wise compare of the buffer at `x0` (zero checks at +0x0..+0x3) inside a 526-line body ending o... | I |
| `0x7004ca2690` | calls memset, then rejects a byte count above `0x40` and walks the `x19` bytes at `x1`, returning 0 or 1 | C |
| `0x7004ca2708` | second one-line forwarder into `f_7004ca1f70`, 8 bytes long with one trap site | I |
| `0x7004ca2710` | duplicate of `0x7004ca2690`: memset plus the `0x40` bound test over the `x19` bytes at `x1` | C |
| `0x7004ca2788` | copies the `0x40` bytes at `x1` into `x0` one byte at a time, then returns 1 | I |
| `0x7004ca2990` | second copy of the `0x40`-byte byte loop: `x1` into `x0`, returns 1 | I |
| `0x7004ca2b98` | clears a `0x20`-byte object: zero at +0x0, +0x8, +`0x10` and the byte at +`0x18` | I |
| `0x7004ca2bb0` | path test: returns 0 unless the text at `x1` starts with '/' and holds no doubled '//' | I |
| `0x7004ca2bf8` | same `0x20`-byte clear as `0x7004ca2b98` without traps: +0x0, +0x8, +`0x10` and +`0x18` zeroed | I |
| `0x7004ca2c08` | accessor: returns the byte at +`0x18` of the `0x20`-byte object | I |
| `0x7004ca2c10` | tests the path text pointed to by [`x0`+`0x10`] for a '.' or './' shape and returns 0 or 1 | I |
| `0x7004ca2c70` | stores (`LD64[x0+0x8]` - `LD64[x0]`) to `x2`, then a 64-op body ending in `ST8[x19+0x18]` | I |
| `0x7004ca2d90` | sets the (`0xea02` / `0x2e0000`) code when the span at `x0` exceeds `0x40`, then calls memset and returns 0 | C |
| `0x7004ca2e30` | returns (`0xea02` / `0x2e0000`) minus `0x400` when the span at `x8` is at most `0x40`; calls memset | C |
| `0x7004ca2ef4` | sets up a small object: [`x8`+`0xe90`]+`0x10` at +0x0, zeros at +`0x10` and +`0x28`, byte +`0x20` cleared | I |
| `0x7004ca2f20` | copies `x1`+0x8/+`0x10`/+`0x18` into `x0`, then tail-calls `std::__1::__shared_weak_count` | C |
| `0x7004ca2fc0` | empty function, 5 lines: a 4-byte body with no operations at all | I |
| `0x7004ca2fc4` | calls the `nn::fs::IStorage` at [`x0`] with `x2` = [`x0`+`0x18`]; returns the `0xec02`/`0x350000` code when [`x0`... | C |
| `0x7004ca3170` | IStorage write: puts `x1` in a stack pair, sets size `x1` = `0x10` and `x2` = [`x0`+`0x18`], then dispatches | C |
| `0x7004ca3200` | the size-`0x10` IStorage call again in an `x22`/`x21` frame; `0xec02`/`0x350000` when [`x0`+0x8] is null | C |
| `0x7004ca32a4` | stores the 32-bit `x1` at `x29`-0x4 and passes size 0x4 to the IStorage object at [`x0`] | C |
| `0x7004ca3330` | IStorage call of size 0x4 with `x2` kept in `x21`; `0xec02`/`0x350000` on a null [`x0`+0x8] | C |
| `0x7004ca33bc` | move-constructs a list: `x0` points at itself, takes [`x1`] (zeroing it) into +`0x10` and stores `x2` at... | I |
| `0x7004ca33d0` | releases the object at [`x0`+`0x10`] through vtable slot +0x8, zeroing the pointer, then calls f_7005... | I |
| `0x7004ca3430` | argument check: `0x2f5e02` for null `x1`/`x3`/`x2`, an `0x2ee202` code when `x3` < 1, else dispatch [`x8`+`0x10`] | I |
| `0x7004ca3478` | tail-dispatches vtable slot +`0x18` of [`x0`+`0x10`], or returns `0x2f5e02` when `x1` is null | I |
| `0x7004ca3498` | constructs the larger node: self list at +0x0, [`x1`] into +`0x10`, `x3` at +`0x28`, +`0x20` and +`0x30` zeroed | I |
| `0x7004ca34b8` | checks the count pair at +`0x20`, releases [`x0`+`0x18`], logs via `nn::diag::detail`, then tail-calls f_... | C |
| `0x7004ca3564` | ReadFile core: reads at the given offset and size, timing with `nn::os::GetSystemTick` and logging... | C |
| `0x7004ca3b38` | returns the 32-bit state word at +`0x28` | I |
| `0x7004ca3b40` | ReadFile trace helper: two `fs::detail` gates, then logs offset/size/read_size with an empty fetche... | C |
| `0x7004ca3bfc` | second ReadFile trace helper copy, frame at `sp`+`0x30`, 31 elided ops ending with `LD32[x8]` | C |
| `0x7004ca3cc4` | third copy of the ReadFile trace helper, frame at `sp`+`0x40`, 33 elided ops | C |
| `0x7004ca3d94` | fourth ReadFile trace helper copy, frame at `sp`+`0x50`, 35 elided ops | C |
| `0x7004ca3e6c` | fifth ReadFile trace helper copy, frame at `sp`+`0x60`, 37 elided ops | C |
| `0x7004ca3f4c` | sixth ReadFile trace helper copy, frame at `sp`+`0x70`, 39 elided ops | C |
| `0x7004ca4034` | seventh ReadFile trace helper copy, frame at `sp`+`0x80`, 41 elided ops | C |
| `0x7004ca4124` | eighth copy of the ReadFile trace helper, frame `sp`+`0x90`/`0xa0`, 42 elided ops | C |
| `0x7004ca4210` | ninth and largest ReadFile trace helper copy: frame `0xa0`..`0xc0`, `x23`/`x22`/`x21` saved, 46 elided ops | C |
| `0x7004ca430c` | argument check for the read path: `0x2f5e02` on null `x1`/`x3`, an `0x177a02` code when `x2` is negative, x... | I |
| `0x7004ca4374` | asynchronous ReadFile path: tests the state word at +`0x24` then 124 ops of read, timing and offset... | C |
| `0x7004ca45ec` | logs the async ReadFile offset, size and read_size; `x19` = [`x0`+0x8], timed by GetSystemTick | C |
| `0x7004ca46b4` | returns the state word at +`0x24` when set, else 72 ops that build it around [`x19`+`0x30`] | I |
| `0x7004ca4824` | validates an open-mode word (low 9 bits == 2, bits 9.. inside a `0x10`-wide window) and stores it a... | I |
| `0x7004ca4858` | returns the word at +`0x24`, or derives it from [`x19`+`0x10`] and caches it at +`0x20` | I |
| `0x7004ca48d8` | returns the word at +`0x24` or runs a 77-op path that calls `nn::os::ReleaseWriteLock` | C |
| `0x7004ca4a34` | reads +`0x24`, then musttails vtable slot +`0x30` of [`x8`+`0x10`]; `0x2f5e02` for a null `x1` | I |
| `0x7004ca4a64` | returns the 32-bit word at +`0x20` | I |
| `0x7004ca4a6c` | tail-jumps through vtable slot +`0x38` of the object at [`x0`+`0x10`] | I |
| `0x7004ca4a7c` | takes the handle from `x1` into +`0x30`, frees the old one with size 4, stores `x19` at +`0x38` | C |
| `0x7004ca4ac0` | mount setup: builds the mount name/path state at `x0` and reports an empty mount name through `nn::diag` | C |
| `0x7004ca4d74` | unmount: locks the `nn::os::SdkMutexType`, releases the write lock and logs files still open | C |
| `0x7004ca4eb0` | reports leaked open files with SNPrintf and names the open-mode flag strings | C |
| `0x7004ca5124` | deleter: runs `f_7005233690` then tail-calls `f_70052331f0` with size `0x148` | C |
| `0x7004ca514c` | formats a path into `x0`+`0x78` using `nn::fs::PathFormatter` and the `nn::fs::Path` helpers | C |
| `0x7004ca5234` | builds an `nn::fs::Path` and runs `f_7005233730` holding the mount lock, lifted with `nn::os::ReleaseW`... | C |
| `0x7004ca5360` | Path helper: builds the `nn::fs::Path` at `sp`+`0x10`, runs `f_70052336a0`, frees the result with f_70052... | C |
| `0x7004ca53f4` | second Path helper copy, same three calls, null result handled at L_7004ca5460 | C |
| `0x7004ca5488` | third Path helper copy, 45 lines, null result handled at L_7004ca54f4 | C |
| `0x7004ca551c` | fourth Path helper copy, null result handled at L_7004ca5588 | C |
| `0x7004ca55b0` | fifth Path helper copy, null result handled at L_7004ca561c | C |
| `0x7004ca5644` | locked Path operation: takes the write lock, runs `f_7005233730`, releases with `nn::os::ReleaseWrit`... | C |
| `0x7004ca5778` | same locked Path operation as `0x7004ca5644` but calling `f_7005233670` inside the lock | C |
| `0x7004ca58a8` | Path helper with 23 elided ops after `f_70052336a0` (frame `sp`+`0x40`) and the `f_70052331f0` free | C |
| `0x7004ca5958` | Path helper variant whose null result branches to L_7004ca59d0 | C |
| `0x7004ca5a08` | Path helper variant whose null result branches to L_7004ca5a80 | C |
| `0x7004ca5ab8` | builds a Path, allocates through `f_70052332e0`, then runs `f_7005233640` inside an `nn::os::SdkMutexT`... | C |
| `0x7004ca5ccc` | as `0x7004ca5ab8` but calling `f_70052334c0` inside the SdkMutexType section | C |
| `0x7004ca5e40` | locks the SdkMutexType at `x0`+`0x50`, calls `f_7005233660` with (2, 0), then `f_7005233570` and unlocks | C |
| `0x7004ca5edc` | Path helper copy with targets L_7004ca5f54/L_7004ca5f5c, frame at `sp`+`0x50` | C |
| `0x7004ca5f8c` | under the mutex at `x0`+`0x54`, copies the `0xc0` bytes at `x20`+`0x80` when the flag byte at +`0x7c` is set | C |
| `0x7004ca603c` | Path helper taking five arguments: `x5` kept in `x19`, Path build plus 25 elided ops and the `f_700523`... | C |
| `0x7004ca6110` | forwards to `f_7005233860` with `x1` = [`x0`+`0x140`] | C |
| `0x7004ca6120` | under the mutex at `x0`+`0x50`, walks the list for the node whose +0x8 link is `x21`+`0x30` | C |
| `0x7004ca61a0` | same list walk as `0x7004ca6120` keyed on `x21`+`0x40` instead of `x21`+`0x30` | C |
| `0x7004ca6214` | tail-calls vtable slot 0 of [`x0`+`0x58`], returning `0x2e` e002 when that pointer is null | I |
| `0x7004ca6234` | tail-calls vtable slot 0 of [`x0`+`0x60`], returning `0x2e` e002 when that pointer is null | I |
| `0x7004ca6254` | tail-calls vtable slot 0 of [`x0`+`0x70`], or zeroes [`x8`] when that pointer is null | I |
| `0x7004ca6270` | strncmp lookup under the mutex at `x0`+`0x10`, starting from the `0x35` 7802 result code | C |
| `0x7004ca6320` | walks the list from `x21` forward comparing the `0x10` bytes at node+`0x10` with strncmp; returns 0 or 1 | C |
| `0x7004ca6380` | locked strncmp walk that logs through `nn::diag::detail` when no node matches `x22` | C |
| `0x7004ca6440` | returns `0x35f202` for a null `x2`, else a locked strncmp lookup at `x0`+`0x10` | C |
| `0x7004ca64f0` | validates a mount name character by character, then calls `nn::util::VerifyUtf8String` with length 0xe | C |
| `0x7004ca6700` | returns 1 when the first byte at `x0` equals `0x40`, else 0 | I |
| `0x7004ca6710` | host-path test: compares the text with "@Host" and converts the path through `f_7004ca67e0` | C |
| `0x7004ca67e0` | path normaliser: tests `nn::fs::IsWindowsDrive` and `nn::fs::IsUncPath`, then rewrites the path with... | C |
| `0x7004ca6a10` | the same "@Host" branch as `0x7004ca6710`, with a diagnostic log on the failing path | C |
| `0x7004ca6ac0` | checks a name's first byte against `0x40` through `f_70052338e0`, returning `0x2f6202` on failure | I |
| `0x7004ca6b20` | maps the bit-0 result of `f_70052338e0` to `0x2f6202` or `0x2f5e02` | I |
| `0x7004ca6b60` | resolves a path, lifts the read lock with `nn::os::ReleaseReadLock`, then calls `f_7005233970` | C |
| `0x7004ca6bf0` | resolves a path then loops while the returned status equals `0x202`, returning 0 | I |
| `0x7004ca6c40` | `nn::fs::Unmount:` validates the mount, logs "Unmount" with the mount name and times the call | C |
| `0x7004ca6d90` | `nn::fs::IsMounted:` logs "IsMounted" with the name and a "true"/"false" answer | C |
| `0x7004ca6ee0` | `nn::fs::IsPathMounted:` an "@Host" prefix goes through `f_7004ca67e0`, answer reduced to 0 or 1 | C |
| `0x7004ca6f70` | `nn::fs::ConvertToFsCommonPath:` converts the caller's path and builds the result object | C |
| `0x7004ca7180` | `nn::fs::fsa` `0x148`-byte allocation wrapper: `f_70052332e0` then `f_70052338a0`/`f_70052339f0` | C |
| `0x7004ca7260` | second `nn::fs::fsa` `0x148`-byte allocation wrapper, `x22` saved, initialising the stack result to 0 | C |
| `0x7004ca7320` | `nn::fs::fsa` forwarder to `f_7005233a20` with the result slot at `x29`+`0x18` | C |
| `0x7004ca73a0` | six-register `nn::fs::fsa` wrapper: `0x148` bytes via `f_70052332e0` then `f_70052338a0`/`f_70052339f0` | C |
| `0x7004ca74e0` | `nn::fs::fsa` forwarder to `f_7005233a20`, moving `x6` into `x7` and passing a stack result slot | C |
| `0x7004ca7540` | `nn::fs::fsa` call to `f_7005233a20` that then frees the result held at `x29`+`0x18` | C |
| `0x7004ca7590` | pure forwarder: tail-calls `nn::fs::detail` `f_7005233970`, 4-byte body | C |
| `0x7004ca7594` | installs [`x8`+`0x300`] as the vtable at `x0` and calls slot 0 of the object at [`x0`+`0x10`] | I |
| `0x7004ca7614` | destructor: installs the [`x8`+`0x300`] vtable, releases [`x0`+`0x10`], then frees [`x19`+0x8] | I |
| `0x7004ca7698` | virtual thunk: rejects a negative `x2` with `0x2f5c02`, else musttails slot +`0x10` of the object at [x... | I |
| `0x7004ca76b8` | virtual thunk to slot +`0x18` of [`x0`+0x8], with `x2` as the first vtable argument | I |
| `0x7004ca76c8` | virtual thunk to slot +`0x20` of [`x0`+0x8] | I |
| `0x7004ca76d8` | virtual thunk to slot +`0x28` of [`x0`+0x8] | I |
| `0x7004ca76e8` | virtual thunk to slot +`0x30` of [`x0`+0x8] | I |
| `0x7004ca76f8` | virtual thunk to slot +`0x38` of [`x0`+0x8] | I |
| `0x7004ca7708` | virtual thunk to slot +`0x40` of [`x0`+0x8], with `x3` as the first vtable argument | I |
| `0x7004ca7718` | virtual thunk to slot +`0x48` of [`x0`+0x8], with `x3` as the first vtable argument | I |
| `0x7004ca7728` | virtual thunk to slot +`0x50` of [`x0`+0x8], returning `0x2f5e02` for a null `x1` | I |
| `0x7004ca7748` | virtual thunk to slot +`0x58` of [`x0`+0x8], null `x1` giving `0x2f5e02` | I |
| `0x7004ca7768` | virtual thunk to slot +`0x60` of [`x0`+0x8], null `x1` giving `0x2f5e02` | I |
| `0x7004ca7788` | size check (`x3` at most 7 and a multiple of 4) before tail-dispatching the vtable slot of [`x8`+0x8] | I |
| `0x7004ca77c8` | accepts only 1..3 bytes (`x3` & 3 set, `x3` & ~3 clear) before the vtable dispatch through [`x8`+0x8] | I |
| `0x7004ca7808` | virtual thunk to slot +`0x78` of [`x0`+0x8] with `x1` as the first vtable argument | I |
| `0x7004ca7818` | virtual thunk to slot +`0x80` of [`x0`+0x8] with `x2` as the first vtable argument | I |
| `0x7004ca7828` | virtual thunk to slot +`0x88` of [`x0`+0x8] with `x1` as the first vtable argument | I |
| `0x7004ca7838` | virtual thunk to slot +`0x90` of [`x0`+0x8] with `x1` as the first vtable argument | I |
| `0x7004ca7848` | virtual thunk to slot +`0x98` of [`x0`+0x8], null `x1` giving `0x2f5e02` | I |
| `0x7004ca7868` | virtual thunk to slot +`0xa0` of [`x0`+0x8] with `x7` as the first vtable argument | I |
| `0x7004ca7878` | virtual thunk to slot +`0xa8` of [`x0`+0x8], null `x1` giving `0x2f5e02` | I |
| `0x7004ca78a0` | `nn::fs::CloseDirectory:` gates on the fs detail checks, closes, then frees `0x20` bytes | C |
| `0x7004ca7930` | `nn::fs::ReadDirectory:` reads entries and logs entry_buffer_count against entry_count | C |
| `0x7004ca7a50` | `nn::fs::GetDirectoryEntryCount:` queries through `f_70052334b0` and logs the entry count | C |
| `0x7004ca7b60` | `nn::fs::CloseFile:` closes through `f_7005233650` and frees the `0x40`-byte file object | C |
| `0x7004ca7bf0` | `nn::fs::ReadFile` entry: sets up the result slot at `x29`+`0x18`, calls `f_7005233590` and logs | C |
| `0x7004ca7ce0` | `nn::fs::ReadFile` variant with a 32-bit read-size out at `x29`-0x4, called from `0x7004ca7bf0` | C |
| `0x7004ca7de0` | `nn::fs::ReadFile` shorthand: passes `x1`+`0xc1b` to `f_70052339c0` once the `f_70052339b0` gate passes | C |
| `0x7004ca7e70` | `nn::fs::ReadFile` shorthand with the read-size out at `x29`-0x4 | C |
| `0x7004ca7f00` | `nn::fs::WriteFile:` writes through `f_70052335b0`, logging offset and size with the Flush option | C |
| `0x7004ca8030` | `nn::fs::FlushFile:` flushes through `f_70052335d0` and times/logs the call | C |
| `0x7004ca8120` | `nn::fs::SetFileSize:` sets the size through `f_70052335e0` and logs it | C |
| `0x7004ca8220` | `nn::fs::GetFileSize:` reads the size via `f_7005233610` and logs it | C |
| `0x7004ca8330` | `nn::fs::GetFileOpenMode:` fetches the mode with `f_7005233570` and logs it as 0x%X | C |
| `0x7004ca83b0` | `nn::fs::QueryRange:` issues query type 0x3 with a `0x40`-byte result buffer through `f_7005233620` | C |
| `0x7004ca8450` | `nn::fs::InvalidateCache:` issues query type 0x2 with null arguments through `f_7005233620` | C |
| `0x7004ca84f0` | `nn::fs::QueryUnpreparedRange:` query type 0x4 filling a `0x40`-byte buffer | C |
| `0x7004ca85c0` | `nn::fs::QueryUnpreparedRangeDetail:` query type 0x4 with the extra detail buffer | C |
| `0x7004ca86a0` | `nn::fs::QueryLazyLoadCompletionRate:` query type 0x5 with the caller's `x2` stored at `sp`+0x0 | C |
| `0x7004ca8790` | `nn::fs::ReadyLazyLoadFileForciblyForDebug:` debug query type `0x2711` through `f_7005233620` | C |
| `0x7004ca8840` | forwards to `nn::fs::CreateFile` with the size argument set to 0 | C |
| `0x7004ca8850` | `nn::fs::DeleteFile:` resolves the path, deletes through `f_7005233ad0` and logs the result | C |
| `0x7004ca89e0` | `nn::fs::CreateDirectory:` same resolve, act and log shape, creating through `f_7005233ad0` | C |
| `0x7004ca8b70` | `nn::fs::DeleteDirectory:` resolves, calls `f_7005233ad0`, logs and times the call | C |
| `0x7004ca8d00` | `nn::fs::DeleteDirectoryRecursively:` recursive delete through `f_7005233ad0` with logging | C |
| `0x7004ca8e90` | `nn::fs::CleanDirectoryRecursively:` empties the directory through `f_7005233ad0` | C |
| `0x7004ca9020` | `nn::fs::RenameFile:` rename carrying the new-path argument, logged and timed | C |
| `0x7004ca92d0` | `nn::fs::RenameDirectory:` same 194-line rename body, called from `nn::fs::RenameFile` | C |
| `0x7004ca9580` | `nn::fs::GetEntryType:` queries the entry type and prints it through IdString::ToString | C |
| `0x7004ca9770` | `nn::fs::GetFreeSpaceSize:` reports free space for a mount name, logging the name and size | C |
| `0x7004ca9a70` | `nn::fs::OpenFile:` opens with the given open mode, logged and timed | C |
| `0x7004ca9ca0` | `nn::fs::OpenFile` wrapper: allocates `0x40` bytes with `f_70052332e0` then tail-calls `f_7004ca9d80` | C |
| `0x7004ca9d80` | `nn::fs::OpenDirectory:` opens a directory with the open-mode argument, same 159-line shape as Open... | C |
| `0x7004ca9fb0` | forwards to `f_7004ca9fc0` with the name string pointer at `x1`+`0xd3b` | C |
| `0x7004ca9fc0` | CommitImpl: performs the commit with the mount name in `x1` and logs the operation | C |
| `0x7004caa140` | forwards to `f_7004ca9fc0` with the name string pointer at `x1`+`0x9c8` | C |
| `0x7004caa150` | the large Commit implementation: 2048 generated lines, 736 elided ops, with "(nullptr)" and "Comm... | C |
| `0x7004cabf60` | Commit with options: logs the mount name and the commit_option word; called from the big Commit | C |
| `0x7004cac290` | helper for the big Commit: six virtual dispatches over the object at [`x0`], `0x2f5e02` on the null path | C |
| `0x7004cac450` | opens the path with `f_7005233900` and hands the handle to `f_7005233820` | C |
| `0x7004cac4b0` | `nn::fs::GetFileTimeStampRawForDebug:` resolves the path and returns the raw timestamp block | C |
| `0x7004cac560` | MemoryStorageImpl read/write: checks `x3` and `x2`, then calls `f_7005233120` and copies with memcpy | C |
| `0x7004cac5f4` | second MemoryStorageImpl copy of the same 45-line body with its own guards and memcpy | C |
| `0x7004cac688` | 8-byte stub that returns 0 unconditionally | I |
| `0x7004cac690` | writes [`x0`+`0x10`] to *`x1` and returns 0, the storage size query | I |
| `0x7004cac6a0` | returns the fixed not-implemented code `0x4002` with the `0x310000` module bits | I |
| `0x7004cac6ac` | MemoryStorageImpl argument check: only `x3` of 2 or 3 passes, `x2` tested against `0x40`, else error codes | I |
| `0x7004cac710` | `nn::fs::CreateFile` with the optional size: resolves, creates through `f_7005233ad0` and logs | C |
| `0x7004cac8c0` | `nn::fs::GetTotalSpaceSize:` resolves the mount and queries the total size | C |
| `0x7004cac980` | `nn::fs::SetConcatenationFileAttribute:` sets the attribute through `f_7005233840` | C |
| `0x7004caca50` | `nn::fs::QueryUnpreparedFileInformation:` queries the file information through `f_7005233840` | C |
| `0x7004cacb30` | `nn::fs::GetPathLengthMax:` queries the limit through `f_7005233830`, falling back to `0x300` | C |
| `0x7004cacc80` | `nn::fs::GetEntryNameLengthMax:` same 99-line query shape with the `0x300` fallback | C |
| `0x7004cacdd0` | `nn::fs::GetUtf16PathLengthMax:` queries the UTF-16 path limit, 127 ops of byte decoding | C |
| `0x7004cacff0` | `nn::fs::GetUtf16EntryNameLengthMax:` the UTF-16 entry-name counterpart of `0x7004cacdd0` | C |
| `0x7004cad130` | `nn::fs::GetFileSystemAttributeForDebug:` resolves the mount and fills the attribute block | C |
| `0x7004cad1ec` | empty function, 5 lines: a 4-byte body with nothing but a return, called from `0x7004cad130` | I |
| `0x7004cad1f0` | free-thunk: tail-calls `f_70052331f0` with size `0x18` | C |
| `0x7004cad200` | forwards to `f_70052338b0` with the pointer `x8`+`0x878` | C |
| `0x7004cad220` | forwards to `f_70052338d0` with the object pointer `x0`+`0x878` | C |
| `0x7004cad240` | forwards to `f_70052338c0` with `x8` = `x8`+`0x878` | C |
| `0x7004cad254` | `nn::fs::save` helper: locks the mutex, starts from `0x2f5e02` and reads the handle at [`x0`+`0x30`] | C |
| `0x7004cad334` | locked save helper dispatching on [`x20`+`0x28`] with `x22` tested first | C |
| `0x7004cad418` | locked dispatch through vtable slot +`0x30` of [`x21`+`0x28`]; `0x2f5e02` when `x20` is null | C |
| `0x7004cad480` | locked dispatch through vtable slot +`0x28` of [`x21`+`0x28`], rejecting a negative `x20` with `0x2f5c02` | C |
| `0x7004cad4e8` | locks, calls vtable slot +`0x20` of [`x19`+`0x28`] and returns its result | C |
| `0x7004cad530` | six-register locked trampoline to the vtable call on [`x22`+`0x28`] | C |
| `0x7004cad5d0` | locked save helper where one branch returns an `0x2ee202` code and the default is `0x2f5e02` | C |
| `0x7004cad678` | locked dispatch through vtable slot +`0x18` of [`x21`+`0x28`], `0x2f5e02` when `x20` is null | C |
| `0x7004cad6e0` | thin forwarder: musttails vtable slot +`0x20` of the object at [`x0`+`0x28`] | C |
| `0x7004cad6f0` | ExclusiveDirectory::NotifyDelete: musttails vtable slot +`0x20` of the object at [`x0`+`0x20`] | C |
| `0x7004cad700` | constructor: installs [`x8`+`0xeb8`]+`0x10` at +0x0 and clears +`0x10`, +`0x18` and +`0x20` | I |
| `0x7004cad720` | destructor: installs the [`x8`+`0xeb8`] vtable, releases [`x0`+0x8] under the mutex, then drops the sha... | C |
| `0x7004cad7d0` | deleter: runs `f_7005233b30` then calls operator delete | C |
| `0x7004cad800` | lazily creates the object: allocates `0x84` bytes with `f_7005233b60` and wires it through `f_7005233b`... | C |
| `0x7004cad8f8` | locked helper rejecting a negative `x21` with `0x2f5c02` and dispatching on [`x23`+`0x20`] | C |
| `0x7004cad978` | `nn::fs::save` wrapper: takes the SdkMutexType inside the object at `x0`+0x8, dispatches the virtual... | C |
| `0x7004cad9d0` | guarded `nn::fs::save` entry: locks the mutex at `x0`+0x8, rejects a null `x1`, runs 133 elided ops and... | C |
| `0x7004cadc30` | twin of `f_7004cad9d0` with 105 elided ops: locks the mutex at `x0`+0x8, works through `nn::fs::detail`... | I |
| `0x7004cade20` | locks the mutex, calls a virtual with an out-slot at `x29`+`0x18`, then tests the returned status aga... | I |
| `0x7004cadf24` | under the SdkMutex, calls the `nn::fs::save` routine `f_7005233b90` with `x4`=2, `x5`=0, `x6`=1 and substit... | C |
| `0x7004cadfd0` | 203-line out-param wrapper on the object at `x0`+`0x20`: twelve indirect dispatches, ending with a po... | I |
| `0x7004cae290` | locks the mutex, calls the path-equality helper `f_7004cae4d4` and branches when the index sum `x8`+x... | I |
| `0x7004cae4d4` | converts two `nn::fs::Path` objects and compares them with strcmp; returns 1 when the strings are e... | C |
| `0x7004cae514` | dispatches the virtual at vtable+`0x50` with a zeroed int out-slot and returns 1 when it reports su... | I |
| `0x7004cae550` | mutex-guarded twin of `f_7004cae290` that also calls `nn::fs::save`'s `f_7005233b90` before the same 0x... | C |
| `0x7004cae708` | locks the mutex and dispatches vtable+`0x50` when `x21` is non-null, otherwise yields the error const... | I |
| `0x7004cae778` | locks the mutex and returns whatever the virtual at vtable+`0x78` on the object at `x0`+`0x20` returns | I |
| `0x7004cae7c0` | mutex wrapper on vtable+`0x58`: dispatches when `x21` is non-null, else returns the constant `0x2f5e02` | I |
| `0x7004cae830` | mutex wrapper on vtable+`0x60`: dispatches when `x21` is non-null, else returns the constant `0x2f5e02` | I |
| `0x7004cae8a0` | mutex wrapper on vtable+`0xa8` with two trap sites: dispatches when `x20` is non-null, else returns 0... | I |
| `0x7004cae910` | locks the mutex, loads the sub-object at `x21`+`0x18` and makes two indirect calls over it before ret... | I |
| `0x7004cae998` | locks the mutex and, when the sub-object at `x21`+`0x18` exists, calls its virtual at vtable+`0x18` | I |
| `0x7004caea00` | pushes `x1` as the new head of the list at `x0`+`0x18`, saving the old head into `x1`+0x8 | I |
| `0x7004caea10` | unlinks `x1` from the singly linked list at `x0`+`0x18` by walking the +0x8 next pointers (three trap s... | I |
| `0x7004caea60` | builds `nn::fs::Path` objects and runs six Path/detail helpers, releasing three stack temporaries a... | C |
| `0x7004caecf0` | installs the vtable from `x8`+`0xec8` and releases the shared_ptr at `x0`+`0x30` under the SdkMutexType | I |
| `0x7004caedfc` | destructor: runs `f_7004caecf0`, then frees the `0x40`-byte object through the `nn::fs::detail` dealloc... | C |
| `0x7004caee24` | thunk: tail-dispatches the virtual at vtable+`0x40` of the object at `x0`+`0x28` | I |
| `0x7004caee34` | vtable `0x700573c590` slot 1: returns the constant 1 | I |
| `0x7004caee3c` | vtable `0x700573c590` slot 2: returns 0 | I |
| `0x7004caee44` | vtable `0x700573c590` slot 3: clears the 8 bytes at `x0`+`0x20` | I |
| `0x7004caee4c` | adjusting thunk for the second vtable: subtracts 8 from `x0` and tail-calls `f_7004caecf0` | I |
| `0x7004caee54` | adjusting destructor: `x0`-8, runs `f_7004caecf0`, then frees `0x40` bytes via `f_70052331f0` | C |
| `0x7004caee80` | vtable `0x700573c5c0` slot 2 thunk: dispatches the virtual at vtable+`0x40` of the object at `x0`+`0x20` | I |
| `0x7004caee90` | vtable `0x700573c5c0` slot 3: returns the constant 1 | I |
| `0x7004caee98` | vtable `0x700573c5c0` slot 4: returns 0 | I |
| `0x7004caeea0` | vtable `0x700573c5c0` slot 5: clears the 8 bytes at `x0`+`0x18` (two trap sites) | I |
| `0x7004caeeb0` | twin of `f_7004caecf0` using vtable `x8`+`0xed0` and a `0x60`-byte sub-object: releases the shared_ptr at... | I |
| `0x7004caefbc` | destructor: runs `f_7004caeeb0`, then frees `0x40` bytes through the `nn::fs::detail` deallocator f_700... | C |
| `0x7004caefe4` | returns 0; 7-line body with no loads or calls | I |
| `0x7004caefec` | returns 0; a second 7-line copy of the same constant body 8 bytes later | I |
| `0x7004caeff4` | clears the 8 bytes at `x0`+`0x20` | I |
| `0x7004caeffc` | adjusting thunk into the third vtable's destructor: `x0`-8 then tail-call `f_7004caeeb0` | I |
| `0x7004caf004` | adjusting destructor: `x0`-8, runs `f_7004caeeb0`, then frees `0x40` bytes via `f_70052331f0` | C |
| `0x7004caf030` | vtable `0x700573c6b8` slot 2: returns 0 | I |
| `0x7004caf038` | vtable `0x700573c6b8` slot 3: returns 0 | I |
| `0x7004caf040` | clears the 8 bytes at `x0`+`0x18` | I |
| `0x7004caf048` | forwards to `nn::fs::save`'s `f_7005233bc0` with `x2` = 1 | C |
| `0x7004caf050` | forwards to `nn::fs::save`'s `f_7005233bc0` with `x2` = 0 | C |
| `0x7004caf058` | vtable `0x700573c510` slot 0: returns the constant `0x172202` | I |
| `0x7004caf064` | vtable `0x700573c510` slot 1: returns the constant `0x172202` | I |
| `0x7004caf070` | vtable `0x700573c510` slot 2: returns the constant `0x172202` | I |
| `0x7004caf07c` | vtable `0x700573c510` slot 3: returns the constant `0x172202` | I |
| `0x7004caf088` | vtable `0x700573c510` slot 4: returns the constant `0x172202` | I |
| `0x7004caf094` | destructor: installs the vptr from `x8`+`0xec0` and tail-calls the `std::__1::__shared_weak_count` rele... | C |
| `0x7004caf0a8` | deleting destructor: vptr from `x8`+`0xec0`, shared-count release, then operator delete on `x0` | C |
| `0x7004caf0dc` | empty function, 5 lines: no operations at all (vtable `0x700573c768` slot 2 filler) | I |
| `0x7004caf0e0` | tail-calls the `nn::fs::detail` deallocator `f_70052331f0` with size `0x20` | C |
| `0x7004caf0f0` | copies the 16 bytes at `x0`+0x8 and the byte at `x0`+`0x20` into a stack temporary, then calls `nn::fs::`... | C |
| `0x7004caf2f0` | same 16-byte plus byte-`0x20` temporary, then `nn::fs::save`'s `f_7005233c30`; returns its status in `x19` | C |
| `0x7004caf3c0` | copies `x0`+0x8..`0x18` and the byte at `x0`+`0x20` out, then calls `nn::fs::save`'s `f_7005233c40` and retur... | C |
| `0x7004caf484` | constructor helper: vptr from `x8`+`0xed8`, calls `nn::fs::save`'s `f_7005233c00`, then tail-calls f_7005... | C |
| `0x7004caf4bc` | constructor helper on `x0`+`0x30`: vptr from `x8`+`0xed8`, `nn::fs::save`'s `f_7005233c60`, then tail f_70052... | C |
| `0x7004caf4f4` | destructor: calls `nn::fs::save`'s `f_7005233c70`, then hands `x0` to operator delete | C |
| `0x7004caf520` | copies the 16 bytes at `x1`+0x8 and the byte at `x1`+`0x20` into a temporary, then calls `nn::fs::save`'s... | C |
| `0x7004caf734` | forwards to `nn::fs::save`'s `f_7005233ca0` with `x0` advanced by `0x30` | C |
| `0x7004caf73c` | sign test on `x2`: a negative `x2` yields `0x2f5c02`, otherwise dispatches the virtual at vtable+`0x10` | I |
| `0x7004caf758` | forwards `x2` = the virtual at vtable+`0x20` of the object at `x0`+0x8 (musttail) | I |
| `0x7004caf764` | validates `x1` and `x3` (`x3` > 7, `x3` & 3) before reading the pointer at `x8`+0x0; the failure path falls... | I |
| `0x7004caf7a4` | alignment gate building `0x2f7402`: rejects `x3` & 3 != 0 or a non-zero `x3` & `0x7ffffffc`, then falls b... | I |
| `0x7004caf7e4` | forwards to the virtual at vtable+`0x18` of the object at `x0`+0x8 (musttail, through `x2`) | I |
| `0x7004caf7f0` | forwards to the virtual at vtable+`0x28` of the object at `x0`+0x8 (musttail) | I |
| `0x7004caf7fc` | forwards to the virtual at vtable+`0x30` of the object at `x0`+0x8 (musttail) | I |
| `0x7004caf808` | forwards to the virtual at vtable+`0x38` of the object at `x0`+0x8 (musttail) | I |
| `0x7004caf814` | forwards to the virtual at vtable+`0x40` of the object at `x0`+0x8, passing `x3` | I |
| `0x7004caf820` | forwards to the virtual at vtable+`0x48` of the object at `x0`+0x8, passing `x3` | I |
| `0x7004caf82c` | null-gated forwarder: `x1` == 0 gives `0x2f5e02`, else the virtual at vtable+`0x50` with `x3` | I |
| `0x7004caf848` | forwards to the virtual at vtable+`0x78` of the object at `x0`+0x8, through `x1` | I |
| `0x7004caf854` | null-gated forwarder: `x1` == 0 gives `0x2f5e02`, else the virtual at vtable+`0x58` with `x3` | I |
| `0x7004caf870` | null-gated forwarder: `x1` == 0 gives `0x2f5e02`, else the virtual at vtable+`0x60` with `x3` | I |
| `0x7004caf88c` | null-gated forwarder: `x1` == 0 gives `0x2f5e02`, else the virtual at vtable+`0xa8` through `x2` | I |
| `0x7004caf8a8` | forwards to `nn::fs::save`'s `f_7005233ba0` with `x0` advanced by 8 | C |
| `0x7004caf8b0` | forwards to `nn::fs::save`'s `f_7005233bb0` with `x0` advanced by 8 | C |
| `0x7004caf8b8` | forwards to `nn::fs::save`'s `f_7005233cc0` with `x0` advanced by `0x30` | C |
| `0x7004caf8c0` | 232-line `nn::fs::save` entry on the object at `x0`+0x8: calls the dbm/IStorage helpers `f_7005233100`,... | C |
| `0x7004cafc00` | 413-line `nn::fs::dbm`/save routine calling the dbm helpers `f_7005233480`, `f_7005233410`, `f_700523342`... | C |
| `0x7004cb01e0` | null-checks the handle at `x0`+0x8 and, when absent, yields `0x2f5c02`; otherwise runs the dbm path t... | I |
| `0x7004cb0390` | destructor body: vptr from `x8`+`0xe90`, dispatch on the object at `x0`+`0x30`, then the `std::__1` shared-... | C |
| `0x7004cb0400` | divides `x2` by `x1` and `x3` by `x8`, compares the two quotients, then calls `nn::fs::dbm`'s `f_7005233130` | C |
| `0x7004cb04f0` | clears the block at `x0` (+`0x10`, +`0x20`, byte +`0x28`) and the counter at `x19`+`0x268`, then calls three... | C |
| `0x7004cb05b0` | vptr from `x8`+`0xee0`; walks `x0`+`0x258` through `nn::fs::dbm`'s `f_70052332b0` and releases shared_ptrs | C |
| `0x7004cb0780` | destructor: calls `nn::fs::save`'s `f_7005233c60` then frees `0x278` bytes through `f_70052331f0` | C |
| `0x7004cb07b0` | 476-line IStorage/dbm walk: calls `f_7004cb0e60` and then the dbm release `f_7005233150` before unwin... | C |
| `0x7004cb0e60` | guarded release: tests the byte at `x0`+`0x10` and `x0`'s first byte, then tail-calls `nn::fs::dbm`'s f_7... | C |
| `0x7004cb0ea0` | when the flag at `x0`+`0x268` is set, clears `x0`+`0xe0` and `x19`+`0xd0` and releases `x0`+`0x1a8` and `x19`+`0x128`... | C |
| `0x7004cb0ef0` | converts an `nn::fs::Path` and passes it with an int out-slot to the PathFormatter helper `f_7005233d10` | C |
| `0x7004cb0f20` | path-formatter save: builds the path through `f_7005233700`/`f_7005233d10`, then calls save's f_70052... | C |
| `0x7004cb1130` | stores `x1` at +`0x78`, `x2` at +`0xe0` and `x3` at +`0x120`, then re-seats the shared block at `x0`+`0xe8` when... | I |
| `0x7004cb122c` | calls the virtual at vtable+`0xb0` with `x1` and an out-slot, releases the returned object and return... | I |
| `0x7004cb12c8` | formats a Path then dispatches into `nn::fs::save`'s `f_7005233d50` with dbm's `f_7005233d60` and f_700... | C |
| `0x7004cb1420` | releases the two `nn::fs::dbm` children at `x19`+`0x10` and `x19`+0x0 and re-seats the sub-object at `x0`+`0x1c` | C |
| `0x7004cb14ac` | twin of `f_7004cb122c` through vtable+`0xb8`: dispatch with `x1` and an out-slot, then release and retu... | I |
| `0x7004cb1548` | formats the path, then asks `nn::fs::dbm`'s `f_7005233d80` for a value and returns it with 0 as the e... | C |
| `0x7004cb15c0` | releases the `nn::fs::dbm` children at `x0`+`0x10` and `x19`+0x0, then composes `f_7005233d30` with f_70052... | C |
| `0x7004cb1728` | path-format then `nn::fs::dbm`'s `f_7005233d90`; returns 0 when the helper reports 0, the status othe... | C |
| `0x7004cb1798` | two-child dbm release plus the lookups `f_7005233da0`, `f_7005233190` and `f_7005233db0` with an int ou... | C |
| `0x7004cb1848` | path-format then `nn::fs::dbm`'s `f_7005233dc0`, returning 0 when it reports 0 | C |
| `0x7004cb18b8` | sets up six zeroed temporaries and runs `nn::fs::dbm`'s `f_7005233dd0`, `f_7005233d70` and `f_7005233de0`... | C |
| `0x7004cb19d0` | path-driven dbm query: formats the path and chains `f_7005233df0`, `f_7005233d30`, `f_7005233e00` and f... | C |
| `0x7004cb1d0c` | path-format then `nn::fs::dbm`'s `f_7005233e10`; returns the status, or 0 when that status is 0 | C |
| `0x7004cb1d88` | path-format then `nn::fs::dbm`'s `f_7005233e20` with an int out-slot at `x29`+`0x18` and a small loop bef... | C |
| `0x7004cb1e38` | clears two bool out-params and runs the `nn::fs::dbm` steps `f_7005233e30`, `f_7005233e40`, `f_700523336`... | C |
| `0x7004cb20c8` | path-format then `nn::fs::dbm`'s `f_7005233e70` with an int out-slot at `x29`+`0x18` and an 18-op tail | C |
| `0x7004cb2180` | clears three bool out-params and runs `nn::fs::dbm`'s `f_7005233e80` and `f_7005233340` over the childr... | C |
| `0x7004cb26b4` | initialises the request block at `x1`: zeroes +0x0..+`0xb0`, stores `0x4000000040` at +`0x28` and `0x0101`... | I |
| `0x7004cb26fc` | constructor: vptr from `x8`+`0xee8`, zeroes `x0`+`0x10`..+`0x68`, tags `x19`+`0xe0`, then calls `nn::fs::dbm`'s f... | C |
| `0x7004cb2780` | destructor: vptr from `x8`+`0xee8`, releases the object at `x0`+`0x118`, then tail-calls the shared-count... | C |
| `0x7004cb2858` | destructor: calls `nn::fs::save`'s `f_7005233e90` then frees `0x138` bytes through `f_70052331f0` | C |
| `0x7004cb2880` | copies the counter at `x0`+`0x14` into `x0`+`0x6c` and, when the two differ, runs `nn::fs::dbm`'s `f_7005233`... | C |
| `0x7004cb2a20` | bounds-checks the length at `x0`+`0x18` against `x2` and calls `nn::fs::dbm`'s `f_7005233250`, keeping the... | C |
| `0x7004cb2b2c` | returns early on a null `x3`; otherwise reads the flags at `x0`+`0x78` and calls `nn::fs::dbm`'s `f_700523`... | C |
| `0x7004cb2c90` | copies the 8 bytes at `x0`+`0x18` into *`x1` and returns 0 | I |
| `0x7004cb2ca0` | tests bit 1 of the flags at `x0`+`0x78` and either yields `0x307602` or runs `nn::fs::dbm`'s `f_7005233e00`... | C |
| `0x7004cb2d68` | returns 0 unless flag bit 1 at `x8`+`0x78` is set and the count at `x8`+`0x18` is >= 1, then the pointer... | I |
| `0x7004cb2da4` | when `x3` == 2 loads the object at `x26`+`0xe0` and calls `nn::fs::dbm`'s `f_7005233280`, then restores the... | C |
| `0x7004cb2e6c` | constructor: vptr from `x8`+`0xef0`, zeroes `x0`+`0x10`..+`0x60` and stores `x1` at `x0`+`0x68` | I |
| `0x7004cb2e9c` | empty function, 5 lines: no operations at all | I |
| `0x7004cb2ea0` | destructor: calls `nn::fs::save`'s `f_7005233ea0` then frees `0x70` bytes through `f_70052331f0` | C |
| `0x7004cb2ed0` | memset-based state machine driven by the flags at `x0`+`0x68`; leaves the first path when bit 0 is clear | C |
| `0x7004cb31d4` | branches on bits 0 and 1 of the flags at `x0`+`0x68`, then calls `nn::fs::dbm`'s `f_7005233eb0` and f_700... | C |
| `0x7004cb3270` | destroys the `nn::fs::dbm` children at `x22`+`0x10` and `x22`+0x0 (`x22` = *`x21`) and calls `f_7005233d70` bef... | C |
| `0x7004cb3390` | twin of `f_7004cb3270`: the same two dbm child releases at `x22`+`0x10` and `x22`+0x0, then `f_7005233d70`... | C |
| `0x7004cb34b0` | guarded lookup: needs bit 0 of `x2` and a non-zero count at `x20`+`0x64`, then compares that count with... | I |
| `0x7004cb3654` | iterates with the `nn::fs::dbm` lock pair `f_7005233310`/`f_7005233320` and calls `f_7004cb6ca0` for each... | C |
| `0x7004cb38a8` | path-format then runs `nn::fs::dbm`'s `f_7005233d30` and `f_7005233d60` on the result, passing `x3` through | C |
| `0x7004cb3994` | two-child dbm release plus `f_7005233e30` and `f_7005233e40` with an int out-slot at `sp`+`0xa0` and a ze... | C |
| `0x7004cb3aec` | two-child dbm release then `f_7005233dd0` and `f_7005233d70` with an out-slot at `sp`+`0xa8` | C |
| `0x7004cb3c10` | forwards to `nn::fs::dbm`'s `f_7005233ed0` with `x0` advanced by `0xb0` | C |
| `0x7004cb3c20` | 223-line dbm walk over the object at `x0`+`0x10` with four indirect calls; `x22` = `x3` and `x24` = `x4` are... | C |
| `0x7004cb3f54` | queries the save-data control area at `x1`+`0x834` through the virtual at vtable+`0x10`, the function t... | C |
| `0x7004cb3fe4` | returns the constant `0x172202`; 8-line body with no memory access | I |
| `0x7004cb3ff0` | returns the constant `0x172202`; second copy of that body, 12 bytes after `f_7004cb3fe4` | I |
| `0x7004cb3ffc` | calls `nn::fs::dbm`'s `f_70052331e0` on `x0`+`0xe8` with an int out-slot at `x29`-0x4 and stores the result... | C |
| `0x7004cb4058` | multiplies the count at `x0`+`0x268` by the stride at `x0`+`0x270` and writes the product to *`x1` | I |
| `0x7004cb4070` | vtable `0x700573c908` slot 0: returns 0 | I |
| `0x7004cb4078` | getter: returns the 32-bit flags at `x0`+`0x78` | I |
| `0x7004cb4080` | stores the object pointer into *`x21` under the dbm lock pair, with zeroed temporaries at `sp`+`0x30`,... | C |
| `0x7004cb4190` | dbm query chain `f_7005233e30`, `f_7005233e40` and `f_7005233e60` that ends in `f_7004cb5210` with a zero... | C |
| `0x7004cb428c` | dbm pair `f_7005233e30`/`f_7005233e40` with four more zeroed temporaries at `sp`+`0x40`..`0xa0` before the... | C |
| `0x7004cb43a0` | runs the six-helper dbm sequence `f_7005233400`, `f_70052333a0`, `f_7005233310`, `f_7005233ee0`, `f_700523`... | C |
| `0x7004cb4490` | long `nn::fs::dbm` operation keyed off `x8`+4: calls `f_70052333d0`, `f_7005233d70` and `f_70052333b0` over... | C |
| `0x7004cb4750` | memcmp entry match on the record at `x0` (length at +0x8) that also tests a status against `0x339000`... | C |
| `0x7004cb49b0` | length check called by `f_7004cb5520`: compares `x0`+0x8 with `x3` and scans, error `0x24e602` when that... | I |
| `0x7004cb4ac0` | twin of `f_7004cb4750` keyed on `x0`+`0x18` instead of `x0`+0x8, using `f_7005233390` for the record match | C |
| `0x7004cb4d20` | 215-line entry operation comparing the size at `x1`+0x8 with `x4` and running six indirect steps over... | I |
| `0x7004cb5030` | compares the length at `x0`+0x8 with `x1` and walks the buffer; reports `0x24ee02` when that length is... | I |
| `0x7004cb511c` | twin of `f_7004cb5030` with a second traversal path: the same length compare against `x1` and the sam... | I |
| `0x7004cb5210` | memcmp-driven scan over the record at `x0` (length at +0x8) that calls `f_7004cb53e4` for each candidate | C |
| `0x7004cb53e4` | returns `0x24ee02` when the length at `x0`+0x8 is zero, otherwise walks the buffer at `x0` with four in... | I |
| `0x7004cb5520` | dbm scan that ends in the size check `f_7004cb49b0`, clearing the int at `x21` on the zero-result path | C |
| `0x7004cb5780` | compares the field at `x1`+0x4 with `x4` and runs the 174-op entry walk with six indirect steps | I |
| `0x7004cb5a90` | twin of `f_7004cb5210`: memcmp over the record at `x0` that calls `f_7004cb5c64` instead of `f_7004cb53e4` | C |
| `0x7004cb5c64` | twin of `f_7004cb53e4`: a zero length at `x0`+0x8 gives `0x24ee02`, otherwise four indirect steps over... | I |
| `0x7004cb5da0` | dbm indexed lookup that hands each candidate to `f_7004cb6310` and clears the pointer at `x25`+0x8 | C |
| `0x7004cb6060` | memcmp record search keyed off `x8`+4 with dbm's `f_7005233350` and `f_7005233370`, testing a status ag... | C |
| `0x7004cb6310` | scan called by `f_7004cb5da0`: memcmp over the record at `x0` and delegates each entry to `f_7004cb6550` | C |
| `0x7004cb6550` | per-entry worker: a zero length at `x0`+0x8 gives `0x24ee02`, otherwise five indirect steps plus nn::... | C |
| `0x7004cb6734` | shifts `x9` left by the count at `x0`+`0x30`, compares that with `x3`, then runs five `nn::fs::dbm` helpers | C |
| `0x7004cb68b0` | two-child dbm release with `f_7005233e40` applied to the int at `x29`+`0x1c` | C |
| `0x7004cb6a00` | dbm lookup that zeroes the out-structure at `x23`+0x8 and +`0x30` and ends in `f_7004cb6ca0`, stepping... | C |
| `0x7004cb6ca0` | memcmp scan shared by `f_7004cb3654` and `f_7004cb6a00` that delegates each entry to `f_7004cb6ee0` | C |
| `0x7004cb6ee0` | twin of `f_7004cb6550` with a different tail: zero length at `x0`+0x8 gives `0x24ee02`, else five indir... | C |
| `0x7004cb70d0` | memcmp record match followed by a virtual dispatch through the table at `x8`, returning the callee'... | C |
| `0x7004cb7260` | iterates the array at `x2`: a zero first word short-circuits to the tail, otherwise scans with the... | I |
| `0x7004cb73f0` | twin of `f_7004cb70d0` called by `f_7004cb2180`: memcmp match then a virtual dispatch, returning that... | C |
| `0x7004cb7580` | `nn::fs::GetAccessFailureDetectionEvent:` gets the fs detail object and attaches its readable handl... | C |
| `0x7004cb7660` | `nn::fs::IsAccessFailureDetected:` calls the fs detail object's virtual at +`0x328` and returns 1 whe... | C |
| `0x7004cb7700` | `nn::fs::OpenAccessFailureDetectionEventNotifier:` builds the notifier from the fs detail object an... | C |
| `0x7004cb7840` | `nn::fs::ResolveAccessFailure:` calls the fs detail object's virtual at +`0x330` and returns its status | C |
| `0x7004cb78e0` | `nn::fs::AbandonAccessFailure:` calls the fs detail object's virtual at +`0x338` and returns its status | C |
| `0x7004cb7970` | `nn::fs::OpenAccessFailureResolver:` builds the resolver from the fs detail object and tail-calls f... | C |
| `0x7004cb7abc` | resolver body behind `f_7004cb7970`: checks `x1`, reads the detail object's handle at `x1`+0x8 and disp... | C |
| `0x7004cb7b80` | `nn::fs::MountApplicationPackage:` converts the path with ConvertToFspPath, memsets the `0x301`-byte... | C |
| `0x7004cb7d50` | `nn::fs::SetApplicationStorageSpeed:` forwards the speed in `x0` to the fs detail object and returns... | C |
| `0x7004cb7e70` | `nn::fs::MountBcatSaveData:` builds a SaveDataAttribute and calls `nn::fs::fsa`'s `f_70052339e0` plus t... | C |
| `0x7004cb8000` | `nn::fs::GetBisMountName:` maps the partition id through the @CalibFile/@Safe/@User/@System/@System... | C |
| `0x7004cb8080` | `nn::fs::MountBis` overload: tail-calls the shared MountBis body `f_7004cb8090` | C |
| `0x7004cb8090` | MountBis body: memsets the mount-name buffer, then calls `nn::fs::fsa`'s `f_7005233a00` and the detai... | C |
| `0x7004cb8240` | second `nn::fs::MountBis` overload: maps the id through the same five @-strings and tail-calls f_70... | C |
| `0x7004cb82c0` | `nn::fs::detail` share behind MountBis: takes the detail object from `f_7005233b10` and converts the... | C |
| `0x7004cb83f0` | `nn::fs::OpenBisPartition:` opens the partition via `f_7005233f60` and reports failure through `nn::fs`... | C |
| `0x7004cb8470` | `nn::fs::InvalidateBisCache:` calls the fs detail object's virtual at +`0x60` and returns its status | C |
| `0x7004cb8500` | formats the Bis partition name into `x3` with `nn::util::SNPrintf` from the @CalibFile/@Safe/@User/@S... | C |
| `0x7004cb858c` | empty function, 5 lines: nothing but the return; it is `f_7004cb8500`'s tail target for the default... | I |
| `0x7004cb8590` | tail-calls the `nn::fs::detail` deallocator `f_70052331f0` with size `0x10` | C |
| `0x7004cb8598` | `nn::fs::IStorage` vtable slot 0: installs the vptr from `x8`+`0xf00` and runs the destructor's storage... | C |
| `0x7004cb8624` | `nn::fs::IStorage` deleting destructor: the same vptr and storage check plus a `0x18`-byte free throu... | C |
| `0x7004cb86b0` | lazy cached getter: returns the 32-bit field at `x0`+`0x10`, loading it from `x19`+0x8 and caching it w... | I |
| `0x7004cb86f4` | lazy cached getter (slot 3): when +`0x10` is zero it reads the byte at `x19`+0x8 into `x19`+`0x14` and re... | I |
| `0x7004cb8744` | lazy cached getter (slot 4): when +`0x10` is zero it falls back to the 64-bit value at `x19`+0x8 and... | I |
| `0x7004cb879c` | lazy cached getter (slot 5): same body as `f_7004cb86b0`, caching the value from `x19`+0x8 at `x19`+`0x10` | I |
| `0x7004cb87e0` | lazy cached getter (slot 6): third copy of the `x19`+0x8 to `x19`+`0x10` caching pattern | I |
| `0x7004cb8824` | slot 7: while the cached field at +`0x10` is zero, dispatches the virtual at vtable+`0x38` of the obj... | I |
| `0x7004cb8854` | destructor thunk: installs the vptr from `x8`+`0xef8`, then tail-dispatches the object at `x0`+0x8 thro... | I |
| `0x7004cb887c` | deleting destructor: vptr from `x8`+`0xef8`, the same tail dispatch on `x0`+0x8, then a `0x10`-byte free... | C |
| `0x7004cb88c4` | virtual thunk: loads the object at `x0`+0x8 and dispatches its method at vtable+`0x20`, passing the 1... | I |
| `0x7004cb88f4` | virtual thunk for the sibling slot: forwards to the method at vtable+`0x28` of `x0`+0x8, passing `x2`/x... | I |
| `0x7004cb8924` | tail thunk: fetches the inner object at `x0`+0x8 and tail-dispatches its method at vtable+`0x30` with `x1` | I |
| `0x7004cb8934` | tail thunk forwarding `x2` to the method at vtable+`0x38` of the inner object at `x0`+0x8 | I |
| `0x7004cb8944` | tail thunk forwarding `x2` to the method at vtable+`0x40` of the inner object at `x0`+0x8 | I |
| `0x7004cb8954` | result-code builder for the vtable call: accepts `x3` of 2 or 3 and returns `0x5c02`.../`0x2f0000` or 0... | I |
| `0x7004cb8a00` | `nn::fs::OpenBisWiper:` opens the BIS wiper file through the `nn::fs` detail helpers and reports fail... | C |
| `0x7004cb8b10` | writes the vtable at +`0xc70` into `x0`+0x0, then dispatches the inner object's virtual method at vta... | I |
| `0x7004cb8b34` | installs the vtable at +`0xc70`, destroys the inner object at +0x8, then frees `0x10` bytes through t... | I |
| `0x7004cb8b78` | calls the virtual method at vtable+`0x20` and reports the result under the label "Startup" through... | C |
| `0x7004cb8bfc` | calls the virtual method at vtable+`0x28` and reports the result under the label "Process" through... | C |
| `0x7004cb8c80` | `nn::fs::MountBaseFileSystem:` mounts the base file system through the `nn::fs` detail proxy and repo... | C |
| `0x7004cb8e30` | `nn::fs::FormatBaseFileSystem:` calls the proxy method at vtable+`0x1e0` to format the base file syst... | C |
| `0x7004cb8ed0` | `nn::fs::MountCode:` converts the path with `nn::fs::ConvertToFspPath` and mounts the code file syste... | C |
| `0x7004cb90d0` | `nn::fs::MountContent:` mounts a content file system for the id arguments, defaulting to the `0xe202`... | C |
| `0x7004cb91c0` | shared MountContent worker: converts the content path with `nn::fs::ConvertToFspPath`, clears the m... | I |
| `0x7004cb9350` | `nn::fs::MountContent` overload: calls `f_7004cb91c0`, then on the error bit formats a message at +0x... | C |
| `0x7004cb93d0` | `nn::fs::MountContent` overload with the same body as `0x7004cb9350`: delegates to `f_7004cb91c0` and l... | C |
| `0x7004cb9450` | `nn::fs::MountContent:` switches on the type in `x2` (5 and above takes the unexpected path) and moun... | C |
| `0x7004cb95d0` | `nn::fs::MountContentStorage:` mounts a content storage for the id in `x1`, closing handles in a coun... | C |
| `0x7004cb97b0` | `nn::fs::MountContentStorage:` indexes the table at +`0xd38` by the id in `x0` (0 to 4) and tail-calls... | C |
| `0x7004cb97e0` | `nn::fs::GetContentStorageMountName:` returns the mount name from the table at +`0xd38` for ids 0 to... | C |
| `0x7004cb9804` | `nn::fs::ContentStorageInfo:` fills the caller's info struct with memcpy for kinds 0, 1 and 2, trap... | C |
| `0x7004cb9910` | `nn::fs::GetContentStorageInfo:` queries the fs proxy through `f_7005233b10` and copies the storage i... | C |
| `0x7004cb9ab8` | formats the content-storage mount name for the id at `x0`+0x8 into the caller's buffer with `nn::uti`... | I |
| `0x7004cb9b00` | frees a `0x10`-byte object by tail-calling the `nn::fs` detail deallocator with `x1` = `0x10` (reached fr... | I |
| `0x7004cb9b10` | `nn::fs::GetCustomStorageDirectoryName:` returns the "CustomStorage0" name for indices 0 and 1, oth... | C |
| `0x7004cb9b30` | `nn::fs::MountCustomStorage:` mounts a custom storage directory, allocating the fs object with nn::... | C |
| `0x7004cb9c90` | opens the data storage for the handle at `x29`+`0x18` via `f_7004cb9d40` and wraps it in an `nn::fs::Rom`... | I |
| `0x7004cb9d40` | opens a data storage by data id, reporting failures through `nn::fs::detail` and `nn::diag`; the body... | C |
| `0x7004cb9ea0` | data-storage mount wrapper: calls `f_7004cb9f50` for the id in `x0` and returns the resulting error code | I |
| `0x7004cb9f50` | RomFS mount worker: opens the storage with `f_7004cb9d40` and attaches it to the `nn::fs::RomFsFileS`... | I |
| `0x7004cba090` | data-storage mount wrapper: calls `f_7004cb9f50` and falls back to the `0x5e02`.../`0x2f0000` code when... | I |
| `0x7004cba140` | six-argument data-storage mount wrapper: saves `x5`/`x6`, calls `f_7004cb9f50` and returns `0x5e02`.../0x... | I |
| `0x7004cba200` | data-storage mount wrapper with no trap sites: calls `f_7004cb9f50` and returns `0x5e02`.../`0x2f0000`... | I |
| `0x7004cba2a0` | `nn::fs::CreatePaddingFile:` dispatches the create request at vtable+`0x288` and reports the result t... | C |
| `0x7004cba340` | `nn::fs::DeleteAllPaddingFiles:` dispatches the delete-all request at vtable+`0x290` and reports thro... | C |
| `0x7004cba3d0` | `nn::fs::OverrideSaveDataTransferKeyForTest:` passes the key in `x0` to the fs proxy and reports the... | C |
| `0x7004cba480` | `nn::fs::SetDebugOption:` calls the proxy method at vtable+`0x3c8` with the option bits in `x0` and rep... | C |
| `0x7004cba520` | `nn::fs::UnsetDebugOption:` calls the proxy method at vtable+`0x3d0` and reports errors through `nn::f`... | C |
| `0x7004cba5c0` | `nn::fs::OpenMemoryStressor:` allocates an 8-byte handle, opens the stressor through the proxy and... | C |
| `0x7004cba6f0` | `nn::fs::CloseMemoryStressor:` closes the handle at `x0`+0x0 through its virtual method and frees the... | C |
| `0x7004cba730` | `nn::fs::SetPooledBufferFreeSize:` forwards the size to the proxy method at vtable+`0x20` and reports... | C |
| `0x7004cba7c0` | `nn::fs::MountDevelopmentStorageReadWrite:` mounts the dev storage read-write, timing it with `nn::o`... | C |
| `0x7004cba8f0` | `nn::fs::FormatDevelopmentStorage:` checks the storage can be mounted, formats it and logs the size... | C |
| `0x7004cba9e0` | `nn::fs::QueryMountDevelopmentStorageCacheSize:` measures the cache size needed to mount the dev st... | C |
| `0x7004cbabd0` | `nn::fs::MountDevelopmentStorage:` mounts the dev storage image, opening it with `f_7004cbb030` and t... | C |
| `0x7004cbae30` | shared dev-storage mount tail: reads the handle at `x0`+0x0, allocates with `nn::mem::StandardAlloca`... | I |
| `0x7004cbb030` | opens the RomFS image (the `"/rom0.fsimg"` worker): formats the path with `nn::util::SNPrintf`, opens... | C |
| `0x7004cbb2a8` | mounts the RomFS for a FileStorage: takes the mutex at +`0x98`, constructs the `nn::fs::RomFsFileSys`... | I |
| `0x7004cbb484` | destroying destructor (vtable slot 0): releases the `std::__1::__shared_weak_count` at +0x0 and ope... | I |
| `0x7004cbb4a8` | vtable slot 1 destructor helper: destroys the optional object at +`0x18` through its own vtable+0x8... | I |
| `0x7004cbb4c0` | dynamic-cast helper (vtable slot 2): returns +`0x18` when the typeinfo at `x1`+0x8 equals the static... | I |
| `0x7004cbb4dc` | frees a `0x20`-byte object by tail-calling the `nn::fs` detail deallocator (vtable slot 3) | I |
| `0x7004cbb4e4` | installs the vtable at +`0xdc0` into `x0` and releases the buffer at +0x8 with the StandardAllocator... | I |
| `0x7004cbb500` | installs the vtable at +`0xdc0`, releases the buffer at +0x8, then frees `0x50` bytes through the nn:... | I |
| `0x7004cbb53c` | applies the `nn::mem::StandardAllocator` helpers to the field at +0x8, returning early when the con... | I |
| `0x7004cbb598` | accessor thunk: tail-calls the `nn::mem::StandardAllocator` helper `f_70052340e0` on the field at +0x8 | I |
| `0x7004cbb5a0` | pointer equality predicate: returns 1 when `x0` equals `x1` and 0 otherwise (12-byte body) | I |
| `0x7004cbb5ac` | constructor (vtable slot 0): installs the vtable from +`0xf08`, closes the open table via `f_7004cbc`... | I |
| `0x7004cbb648` | destructor (vtable slot 1): runs the same vtable install and `f_7004cbcd18` close sequence, then fr... | I |
| `0x7004cbb6f0` | directory lookup (vtable slot 2): under the mutex at +`0x98` walks the `std::__1` tree with `nn::fs::P`... | I |
| `0x7004cbbaa8` | vtable slot 3: takes the +`0x98` mutex, copies the path with strlen/memmove into a `std::__1` string... | I |
| `0x7004cbbcb0` | vtable slot 4: mutex-guarded path operation that ends by inserting into the mount table with f_70... | I |
| `0x7004cbbf58` | vtable slot 5: compares the requested path with strcmp against the literal at +`0x5a`, then walks o... | I |
| `0x7004cbc244` | vtable slot 6: validates the path against the literal at +`0x5a` with strcmp and calls `f_7004cbe5f0`... | I |
| `0x7004cbc36c` | vtable slot 7: marks each open entry closed (`ST8[x21+0x9c]` = 1) in a loop under the +`0x98` mutex,... | I |
| `0x7004cbc470` | vtable slot 8: locks and immediately unlocks the mutex at +`0x98` and returns the constant `0x3802`..... | I |
| `0x7004cbc4a4` | vtable slot 9: same as slot 8 — a lock and unlock of the +`0x98` mutex returning `0x3802`.../`0x310000` | I |
| `0x7004cbc4d8` | vtable slot 10: removes the entry for a path under the +`0x98` mutex, comparing the `std::__1` string... | I |
| `0x7004cbc708` | vtable slot 11: constant stub returning `0x7202`.../`0x170000` (12-byte body, no calls) | I |
| `0x7004cbc714` | vtable slot 12: constant stub returning `0x7202`.../`0x170000`, identical to slot 11 | I |
| `0x7004cbc720` | vtable slot 13: creates a directory entry — allocates via `nn::fs::detail`, memmove's the name into... | I |
| `0x7004cbc9c4` | vtable slot 14: replaces a directory entry's name (`std::__1` string rebuild plus memmove) and reli... | I |
| `0x7004cbcca4` | vtable slot 15: thunk that musttail-dispatches the virtual method at vtable+`0x90` of `x0` | I |
| `0x7004cbccb0` | vtable slot 16: lock and unlock of the mutex at +`0x98` returning `0x3802`.../`0x310000` (same body as... | I |
| `0x7004cbcce4` | vtable slot 17: another lock/unlock of the +`0x98` mutex returning `0x3802`.../`0x310000` | I |
| `0x7004cbcd18` | closes the mount (vtable slot 18): under the +`0x98` mutex destroys the table built by `f_7004cbf530`... | I |
| `0x7004cbce9c` | vtable slot 21: constant stub returning `0x7202`.../`0x170000` | I |
| `0x7004cbcea8` | map insert: builds the key with strlen/memmove and allocates the node through `std::__1::pair`, abo... | I |
| `0x7004cbd020` | `std::__1::pair` node allocator: allocates a `0x30`-byte node (align `0x10`) from the allocator at +0x1... | C |
| `0x7004cbd140` | red-black tree insert fixup: sets the red flag at +`0x18` and rewires parent/child pointers after r... | I |
| `0x7004cbd2f0` | `std::__1::pair:` compares the key with memcmp, allocates a `0x58`-byte node and inserts it into the... | C |
| `0x7004cbd4dc` | reports the `"basic_string"` failure: writes at +`0x486` with `f_7004c00230` and tail-calls the tree de... | C |
| `0x7004cbd4f0` | recursively destroys a tree: frees the left and right children then dispatches the node's virtual... | I |
| `0x7004cbd544` | recursive tree teardown that checks the flag byte at +`0x20` of each node before releasing it throu... | I |
| `0x7004cbd5c0` | builds a `std::__1::basic_string` key from the path (strlen plus a `0x10`-byte header allocation) and... | I |
| `0x7004cbd7e4` | second `"basic_string"` report site: writes at +`0x486` with `f_7004c00280` and tail-calls `f_7004cbd7f8` | C |
| `0x7004cbd7f8` | `std::__1::basic_string` assignment: reads the size from the header at +0x0 and memmove's the chara... | C |
| `0x7004cbd950` | `std::__1::__tree_iterator` lookup: walks the tree from `x19`+0x8 comparing key bytes with memcmp unt... | C |
| `0x7004cbda60` | inserts a file entry: copies the name with strlen/memmove, builds the `std::__1::pair` and links it... | I |
| `0x7004cbdbf0` | creates the directory nodes for a path: walks from `x22`+`0x10`, calls `f_7004cbde90` to fix the tree a... | I |
| `0x7004cbde90` | red-black tree rebalance after insert: climbs the parent chain, rotates and rewrites the node poi... | I |
| `0x7004cbe2b0` | erases a tree entry: decrements the count at +`0x38`, compares the key with strnlen and rebalances... | I |
| `0x7004cbe4b0` | erases an entry and shrinks the container: decrements the count at +`0x28`, rebalances with f_7004c... | I |
| `0x7004cbe5f0` | opens a path inside the mount: rebuilds the path string, walks the directory tree with memchr and... | I |
| `0x7004cbecec` | vtable slot 0: installs the vtable from +`0xf18`+`0x10` into the output and dispatches the inner obje... | I |
| `0x7004cbed18` | vtable slot 1: same vtable install, destroys the inner object at +0x8, then frees `0x18` bytes thro... | I |
| `0x7004cbed60` | vtable slot 2: when the flag byte at +`0x10` is set, walks the entry array and releases each elemen... | I |
| `0x7004cbee30` | vtable slot 3: returns `0x7202`.../`0x300000` unless bit 1 of the flags at +`0x10` is set, then runs th... | I |
| `0x7004cbef54` | vtable slot 4: thunk dispatching the virtual method at vtable+`0x20` of the object at `x0`+0x8 | I |
| `0x7004cbef64` | vtable slot 5: constant stub returning `0x3802`.../`0x310000` | I |
| `0x7004cbef70` | vtable slot 6: thunk dispatching vtable+`0x30` with `x2` forwarded | I |
| `0x7004cbef80` | vtable slot 7: constant stub returning `0x3802`.../`0x310000`, the same value as slot 5 | I |
| `0x7004cbef8c` | vtable slot 0: installs the vtable from +`0xf20` and dispatches the buffer object's virtual method... | I |
| `0x7004cbefc4` | vtable slot 1: same vtable install, destroys the buffer object and frees `0x48` bytes through `nn::f`... | I |
| `0x7004cbf020` | vtable slot 2: compares the write cursor +`0x28` with the base +`0x10` and memcpy's the pending bytes... | I |
| `0x7004cbf110` | vtable slot 3: flushes the buffer by calling `f_7004cbf170` with the limit at +`0x30` as its argument... | I |
| `0x7004cbf170` | writes a block into the mounted image: splits at the buffer boundary with memchr/memcmp and copie... | I |
| `0x7004cbf530` | builds the `nn::fs::HierarchicalRomFileTable:` memsets the `0x110`-byte header and fills it with the... | I |
| `0x7004cbff38` | resolves a path in the RomFS table: checks the 2-byte prefix at +`0x5a` with strncmp and builds the... | I |

</details>
<details>
<summary><code>0x7004cc0000</code> – <code>0x7004cfffff</code> · 589 functions</summary>

| Address | Role | Tag |
|---|---|---|
| `0x7004cc0040` | adds the directory entries of a RomFS mount: builds `nn::fs::Path` objects and inserts them with f_... | I |
| `0x7004cc0228` | re-mounts the development storage: opens the image with `f_7004cbb030` and rebuilds the mount map t... | I |
| `0x7004cc0380` | `nn::fs::MountDeviceSaveData:` fills a SaveDataAttribute of type 3 and mounts the device save data,... | C |
| `0x7004cc04f0` | `nn::fs::MountDeviceSaveData` overload taking the application id: same mount through `f_7004cc0750`,... | C |
| `0x7004cc0650` | thin forwarder: tail-calls `nn::fs::MountDeviceSaveData` (`f_70052341c0`) with the arguments unchanged | C |
| `0x7004cc0660` | `nn::fs::IsDeviceSaveDataExisting:` checks whether the device save data exists via `nn::fs::detail` a... | C |
| `0x7004cc0750` | shared device-save-data mount worker: creates the fs proxy, mounts the SaveDataAttribute and pass... | I |
| `0x7004cc08fc` | builds a SaveDataAttribute of type 3 from the fields at `x0`+0x8 and tail-calls its `nn::fs::SaveDat`... | I |
| `0x7004cc091c` | empty function, 5 lines: prologue and return only (4-byte body, no operations) | I |
| `0x7004cc0920` | standalone 16-byte stub: frees a `0x10`-byte object by tail-calling the `nn::fs` detail deallocator w... | I |
| `0x7004cc0930` | `nn::fs::NotifyErrorContextServiceReady:` dispatches the notify at vtable+`0x400` and reports through... | C |
| `0x7004cc09d0` | `nn::fs::GetAndClearFileSystemProxyErrorInfo:` dispatches the query at vtable+`0x340` and tail-calls... | C |
| `0x7004cc0ab0` | stores the error-info object: installs the vtable at +`0xf28` and moves `LD64[x1+0x0]` into `x8`+0x8, d... | I |
| `0x7004cc0ae0` | error-info wrapper like `f_7004cc0ab0` but dispatching the inner virtual method at vtable+0x8 of th... | I |
| `0x7004cc0b08` | calls `f_70052341e0` and then frees the `0x10`-byte object through the `nn::fs` detail deallocator | I |
| `0x7004cc0b30` | implements "DoBindEvent": opens the event via vtable+`0x20`, attaches it with `nn::os::AttachReadabl`... | C |
| `0x7004cc0bf4` | setter: stores `x1` into the pointer field at `x0`+0x0 (single store, 8-byte body) | I |
| `0x7004cc0bfc` | argument validator: null checks on `x2`/`x4`/`x5` and the sign of `x3`, returning `0x5e02`.../`0x2f0000` or 0... | I |
| `0x7004cc0c6c` | thunk dispatching the virtual method at +`0x10` of the object at `x0`+0x0 with `x2` | I |
| `0x7004cc0c7c` | thunk: if the object at `x0`+0x0 exists, dispatches its virtual method at vtable+0x8 | I |
| `0x7004cc0ca0` | calls the virtual method at the vtable of the object from `x0`+0x0 and returns the service pointer... | I |
| `0x7004cc0d00` | thread-safe lazy getter for the "fsp-srv" client: `__cxa_guard_acquire` around `f_7004cc0da0`, return... | C |
| `0x7004cc0da0` | creates the "fsp-srv" file-system proxy: sets up the `nn::sf::hipc` session, allocates the object a... | C |
| `0x7004cc1160` | thread-safe lazy getter for the "fsp-ldr" client, guarded by `__cxa_guard_acquire` around `f_7004cc1`... | C |
| `0x7004cc1200` | creates the "fsp-ldr" loader proxy: initialises the `nn::sf::hipc` session and the `nn::os::SdkMutex`... | C |
| `0x7004cc1638` | thunk dispatching the object at `x0`+0x0's virtual method at vtable+0x8 (the loader teardown helper) | I |
| `0x7004cc1650` | thread-safe lazy getter for the "fsp-pr" client, guarded by `__cxa_guard_acquire` around `f_7004cc16`... | C |
| `0x7004cc16f0` | creates the "fsp-pr" proxy: sets up the `nn::sf::hipc` session and the mutex at +`0x3ac` | C |
| `0x7004cc1b30` | thunk dispatching the object at `x0`+0x0's virtual method at vtable+0x8 (the pr teardown helper) | I |
| `0x7004cc1b50` | predicate: returns 1 when the initialisation mode stored at +`0x3b0` equals 1, else 0 | I |
| `0x7004cc1b70` | initialises the fs client once: takes the mutex at +`0x3a0`, runs `f_7004cd5b50` and reports failures... | I |
| `0x7004cc1c40` | same once-init as `f_7004cc1b70` for the second client instance, advancing `x19` by `0x820` before the... | I |
| `0x7004cc1d10` | `nn::fs::InitializeForApplication:` stores mode 1 at +`0x3b0` when the client is not yet initialised,... | C |
| `0x7004cc1d50` | `nn::fs::InitializeWithMultiSessionForSystem:` stores mode 2 at +`0x3b0` with the same already-initia... | C |
| `0x7004cc1d90` | `nn::fs::InitializeWithMultiSessionForTargetTool:` checks the modes at +`0x3b0` and +`0x3a0` and tail-c... | C |
| `0x7004cc1dd0` | forwards `x0`+`0x28` to the `nn::sf::impl` helper `f_7005232ba0` as a tail call | I |
| `0x7004cc1dd8` | checks the multi-session state: calls `nn::sf::impl` on +`0x28` and `f_7004cc4130` on +0x8, comparing x... | I |
| `0x7004cc1e4c` | accessor: returns `x0`+`0x20` (7-line stub, 8-byte body) | I |
| `0x7004cc1e54` | forwards `x0`+0x8 with `x2` = 1 to `f_7004cc4c68` as a tail call | I |
| `0x7004cc1e60` | IPC wrapper: builds the request with `f_7004cc4f8c` and unpacks the reply with `f_7004cc4da4`, return... | I |
| `0x7004cc1eec` | IPC wrapper taking `x3`: `f_7004cc4f8c` sends the request and `f_7004cc7510` unpacks the reply, `0x160a`... | I |
| `0x7004cc1f90` | IPC wrapper with five arguments: `f_7004cc4f8c` builds the request and `f_7004cc7710` unpacks the reply | I |
| `0x7004cc2048` | IPC wrapper: request via `f_7004cc4f8c`, reply filled into the caller's buffer by `f_7004cc7990` | I |
| `0x7004cc20e4` | IPC wrapper taking `x3` and `x5`: request via `f_7004cc4f8c`, reply unpacked by `f_7004cc7b7c` | I |
| `0x7004cc21ac` | IPC wrapper whose handler is `f_7004cc5b00` (the ProcessModifierImpl/DefaultProxyFilterTag template... | I |
| `0x7004cc2254` | IPC wrapper: request through `f_7004cc7ff0`, reply through `f_7004cc7e00` | I |
| `0x7004cc22f0` | forwards `x0`+0x8 with the constant 0xd in `x1` to `f_7004cc637c` as a tail call | I |
| `0x7004cc22fc` | IPC wrapper pairing `f_7004cc4f8c` with the HipcClientAllocator template handler `f_7004cc8574` | I |
| `0x7004cc239c` | IPC wrapper with the same shape as `0x7004cc1e60`: `f_7004cc4f8c` sends, `f_7004cc4da4` unpacks | I |
| `0x7004cc2428` | forwards `x0`+0x8 with the constant `0x13` in `x1` to `f_7004cc637c` as a tail call | I |
| `0x7004cc2434` | forwards `x0`+0x8 with the constant `0x15` in `x2` to `f_7004cc64a8` as a tail call | I |
| `0x7004cc2440` | forwards `x0`+0x8 with the constant `0x16` in `x4` to `f_7004cc87d8` as a tail call | I |
| `0x7004cc244c` | forwards `x0`+0x8 with the constant `0x17` in `x3` to `f_7004cc8984` as a tail call | I |
| `0x7004cc2458` | forwards `x0`+0x8, the pair loaded from `x1` and the constant `0x18` in `x3` to `f_7004cc8b20` | I |
| `0x7004cc246c` | forwards `x0`+0x8, the low byte of `x1` and the constant `0x19` in `x3` to `f_7004cc8cf0` | I |
| `0x7004cc247c` | forwards `x0`+0x8 with the constant `0x1a` in `x1` to `f_7004cc637c` as a tail call | I |
| `0x7004cc2488` | forwards `x0`+0x8 with the constant `0x1b` in `x2` to `f_7004cc8e34` as a tail call | I |
| `0x7004cc2494` | forwards `x0`+0x8, the low byte of `x1` and the constant `0x1c` in `x3` to `f_7004cc8f70` | I |
| `0x7004cc24a4` | forwards `x0`+0x8 with the constant `0x1d` in `x2` to `f_7004cc8e34`, the handler used by `0x7004cc2488` | I |
| `0x7004cc24b0` | IPC wrapper taking `x2` and `x3`: request through `f_7004cc7ff0`, reply through `f_7004cc90e4` | I |
| `0x7004cc2554` | IPC wrapper taking `x2` and `x3`: request through `f_7004cc4f8c`, reply through `f_7004cc90e4` | I |
| `0x7004cc25f8` | forwards `x0`+0x8, the low byte of `x1` and the constant `0x20` in `x5` to `f_7004cc92e0` | I |
| `0x7004cc2608` | forwards `x0`+0x8, the low 16 bits of `x1` and the constant `0x21` in `x2` to `f_7004cc9438` | I |
| `0x7004cc2618` | forwards `x0`+0x8, the low 16 bits of `x3` and the constant `0x22` in `x4` to `f_7004cc956c` | I |
| `0x7004cc2628` | forwards `x0`+0x8 with the constant `0x23` in `x5` to `f_7004cc96c4` as a tail call | I |
| `0x7004cc2634` | IPC wrapper using `f_7004cc4f8c` then the ProcessModifierImpl handler `f_7004cc5b00`, with `x3` saved | I |
| `0x7004cc26dc` | forwards `x0`+0x8 with `x2` = `0x200` and the constant `0x25` in `x3` to `f_7004cc9894` | I |
| `0x7004cc26ec` | IPC wrapper taking `x2`: request through `f_7004cc4f8c`, reply through `f_7004cc9a64` | I |
| `0x7004cc2790` | IPC wrapper with the same dispatchers as `0x7004cc26ec`: `f_7004cc4f8c` then `f_7004cc9a64` with `x2` saved | I |
| `0x7004cc2834` | a third variant of the `f_7004cc4f8c` plus `f_7004cc9a64` wrapper, for a different request layout | I |
| `0x7004cc28d8` | forwards `x0`+0x8, the pair at `x1`, the low byte of `x2` and the constant `0x39` in `x5` to `f_7004cc9c94` | I |
| `0x7004cc28f8` | forwards `x0`+0x8, the pair at `x1` and the constant `0x3a` in `x4` to `f_7004cc9e7c` | I |
| `0x7004cc2910` | forwards `x0`+0x8, the pair at `x3`, the low byte of `x2` and the constant `0x3b` in `x5` to `f_7004cca058` | I |
| `0x7004cc2928` | IPC wrapper: request through `f_7004cca240`, reply unpacked by `f_7004cc4da4` | I |
| `0x7004cc29b4` | IPC wrapper: request through `f_7004cca240`, reply copied to `x29`+`0x18` by `f_7004cca3ac` | I |
| `0x7004cc2a50` | IPC wrapper with the same dispatchers as `0x7004cc2928`: `f_7004cca240` then `f_7004cc4da4` | I |
| `0x7004cc2adc` | IPC wrapper taking `x2`: request through `f_7004cc4f8c`, reply through `f_7004cca59c` | I |
| `0x7004cc2b80` | forwards `x0`+0x8, the low byte of `x1` and the constant `0x41` in `x3` to `f_7004cc8cf0`, the handler used... | I |
| `0x7004cc2b90` | forwards `x0`+0x8, the pairs at `x3` and `x4` and the constant `0x42` in `x7` to `f_7004cca79c` | I |
| `0x7004cc2bb0` | forwards `x0`+0x8, the pair at `x2`, the low byte of `x3` and the constant `0x43` in `x6` to `f_7004cca9a4` | I |
| `0x7004cc2bd0` | IPC wrapper taking `x2`: request through `f_7004cca240`, reply through `f_7004ccabd8` | I |
| `0x7004cc2c74` | forwards `x0`+0x8, the pair at `x1`, the low byte of `x2` and the constant `0x45` in `x5` to `f_7004ccae10` | I |
| `0x7004cc2c94` | forwards `x0`+0x8, the pairs at `x3` and `x4` and the constant `0x46` in `x7` to `f_7004ccb028` | I |
| `0x7004cc2cb4` | forwards the pairs at `x1` and `x4`, the low byte of `x2` in `x3` and the constant `0x47` in `x7` to `f_7004cc`... | I |
| `0x7004cc2cdc` | IPC wrapper: request through `f_7004cc5d78`, reply copied to `x29`+`0x18` by `f_7004ccb494` | I |
| `0x7004cc2d90` | IPC wrapper: request through `f_7004ccb6cc`, reply unpacked by `f_7004cc4da4` | I |
| `0x7004cc2e1c` | IPC wrapper: request through `f_7004ccc314`, reply unpacked by `f_7004cc4da4` | I |
| `0x7004cc2ea8` | IPC wrapper: request through `f_7004cceb6c`, reply through `f_7004cc7990` | I |
| `0x7004cc2f44` | forwards the pair at `x2` plus `x4` and `x5` with the constant `0x54` in `x7` to `f_7004ccecc4` | I |
| `0x7004cc2f6c` | fs request wrapper: builds the request with `f_7004cceec4`, sends it through `f_7004cc4da4` and retur... | I |
| `0x7004cc2ff8` | fs request wrapper: keeps `x2` and `x3` in `x22`/`x21`, fills the request with `f_7004cd0068` and sends via... | I |
| `0x7004cc30b4` | fs request wrapper: builder `f_7004cd01e4`, sender `f_7004cc4da4`, and `0x160a` written on the L_7004cc... | I |
| `0x7004cc3140` | fs request wrapper: client lookup `f_7004cc4f8c`, `x2` kept in `x19`, send by `f_7004cc7e00`, `0x160a` when... | I |
| `0x7004cc31dc` | fs request wrapper: client lookup `f_7004cc4f8c` then the request `f_7004cc7e00`, after clearing the... | I |
| `0x7004cc3278` | forwarder: adds 8 to `x0`, passes `x1` unchanged, sets `x2` = `0x66` and tail-calls `f_7004ccc820` | I |
| `0x7004cc3288` | fs request wrapper: `f_7004cc4f8c` lookup then `f_7004cc7e00`, `x2` held in `x19`, `0x160a` returned on fai... | I |
| `0x7004cc3324` | fs request wrapper: pair `f_7004cc4f8c` / `f_7004cc7e00` with the temporary at `x29 + 0x18`; `0x160a` on... | I |
| `0x7004cc33c0` | fs request wrapper: gets the impl at `LD64[x0 + 0x8]` + `0x3a4` via `f_7004cc7ff0`, then sends with f_7... | I |
| `0x7004cc344c` | fs request wrapper: impl lookup `f_7004cc7ff0` then the 4-argument request `f_7004cc7990`; `0x160a` on... | I |
| `0x7004cc34e8` | fs request wrapper: impl lookup `f_7004cc7ff0`, third argument held in `x20`, request sent by f_7004c... | I |
| `0x7004cc358c` | fs request wrapper: impl lookup `f_7004cc7ff0` followed by the plain CMIF send `f_7004cc4da4`; `0x160a`... | I |
| `0x7004cc3618` | fs request wrapper: client lookup `f_7004cc4f8c` then request `f_7004cca3ac` with `x2` saved in `x19` | I |
| `0x7004cc36b4` | fs request wrapper: impl lookup `f_7004cc7ff0` then the 3-argument request `f_7004cca3ac`, returning... | I |
| `0x7004cc3750` | fs request wrapper: impl lookup `f_7004cc7ff0` then `f_7004cd08fc` with `x3` in `x21` and `x4` in `x20` | I |
| `0x7004cc3808` | fs request wrapper: client lookup `f_7004cc4f8c`, `x3` kept in `x20`, request `f_7004cd06fc`, result `0x16`... | I |
| `0x7004cc38ac` | fs request wrapper: request built by `f_7004cd0b7c` and sent by `f_7004cc4da4`; `0x160a` on the L_7004c... | I |
| `0x7004cc3938` | fs request wrapper: fills the CMIF request with `f_7004cd2e1c` and sends it with `f_7004cc4da4`, `0x16`... | I |
| `0x7004cc39c4` | fs request wrapper: builder `f_7004cd2e1c` plus sender `f_7004cc4da4`; the failure branch L_7004cc3a4... | I |
| `0x7004cc3a50` | fs request wrapper: clears the `x29 - 0x8` local, calls `f_7004cd2e1c` and `f_7004cc4da4`, sets `0x160a`... | I |
| `0x7004cc3adc` | fs request wrapper: `f_7004cd2e1c` builds, `f_7004cc4da4` sends, and the L_7004cc3b58 branch yields 0... | I |
| `0x7004cc3b68` | forwarder: adds 8 to `x0` and sets `x1` = `0x1ff` before tail-calling the IPC stub `f_7004cc637c` | I |
| `0x7004cc3b74` | forwarder: passes `x1`, `x2` and `x3` & 1 to `f_7004cd30dc` with `x4` = `0x208` after shifting the object poi... | I |
| `0x7004cc3b8c` | forwarder: adds 8 to `x0` and sets `x4` = `0x259` before tail-calling `f_7004cd3224` | I |
| `0x7004cc3b98` | forwarder: loads `x8` and `x3` from `LD64[x2]` and tail-calls `f_7004cd3374` with `x4` = `0x25a` | I |
| `0x7004cc3bac` | forwarder: adds 8 to `x0` and sets `x2` = `0x25b` before tail-calling `f_7004cc64a8` | I |
| `0x7004cc3bb8` | forwarder: adds 8 to `x0` and sets `x2` = `0x25c` before tail-calling `f_7004cc64a8` | I |
| `0x7004cc3bc4` | forwarder: adds 8 to `x0` and sets `x1` = `0x25d` before tail-calling `f_7004cc637c` | I |
| `0x7004cc3bd0` | forwarder: masks `x3` with `0xff`, sets `x4` = `0x25e`, adds 8 to `x0` and tail-calls `f_7004cd3550` | I |
| `0x7004cc3be0` | forwarder: adds 8 to `x0` and sets `x3` = `0x25f` before tail-calling `f_7004cd36a8` | I |
| `0x7004cc3bec` | forwarder: adds 8 to `x0` and sets `x1` = `0x260` before tail-calling `f_7004cc637c` | I |
| `0x7004cc3bf8` | forwarder: moves `x4` & `0xff` to `x5`, then calls `f_7004cd37fc` with `x4` = `0x301` and `x6` = `0x262` | I |
| `0x7004cc3c0c` | forwarder: adds 8 to `x0` and sets `x3` = `0x263` before tail-calling `f_7004cd3a00` | I |
| `0x7004cc3c1c` | forwarder: masks `x2` with `0xff`, sets `x3` = `0x264`, adds 8 to `x0` and tail-calls `f_7004cd3b44` | I |
| `0x7004cc3c2c` | forwarder: masks `x1` with `0xff` and sets `x5` = `0x265` before tail-calling `f_7004cd3c90` with `LD64[x3]` | I |
| `0x7004cc3c44` | forwarder: masks `x1` with `0xff` and sets `x3` = `0x266` before tail-calling `f_7004cc8cf0` | I |
| `0x7004cc3c54` | forwarder: masks `x2` with `0xff` and sets `x4` = `0x267` before tail-calling `f_7004cd3e78` | I |
| `0x7004cc3c64` | forwarder: masks `x2` with `0xff` and sets `x4` = `0x268` before tail-calling `f_7004cd3e78` | I |
| `0x7004cc3c74` | forwarder: adds 8 to `x0` and sets `x2` = `0x269` before tail-calling `f_7004cd3fcc` | I |
| `0x7004cc3c80` | forwarder: moves `x3` & `0xff` to `x4`, sets `x3` = `0x301` and `x5` = `0x26a` before tail-calling `f_7004cd4108` | I |
| `0x7004cc3c94` | forwarder: adds 8 to `x0` and sets `x2` = `0x26c` before tail-calling `f_7004cd42f8` | I |
| `0x7004cc3ca0` | forwarder: masks `x1` with 1 and sets `x2` = `0x276` before tail-calling `f_7004cd205c` | I |
| `0x7004cc3cb0` | forwarder: adds 8 to `x0` and sets `x2` = `0x277` before tail-calling `f_7004cc8e34` | I |
| `0x7004cc3cbc` | forwarder: adds 8 to `x0` and sets `x3` = `0x278` before tail-calling `f_7004cd36a8` | I |
| `0x7004cc3cc8` | fs request wrapper: builder `f_7004cd2e1c`, third argument kept in `x20`, request sent by `f_7004cd06fc` | I |
| `0x7004cc3d6c` | forwarder: adds 8 to `x0` and sets `x2` = `0x2bd` before tail-calling `f_7004cd2f80` | I |
| `0x7004cc3d78` | forwarder: adds 8 to `x0` and sets `x3` = `0x2be` before tail-calling `f_7004cd4434` | I |
| `0x7004cc3d84` | forwarder: adds 8 to `x0` and sets `x2` = `0x2c6` before tail-calling `f_7004cc64a8` | I |
| `0x7004cc3d90` | forwarder: adds 8 to `x0` and sets `x2` = `0x2d0` before tail-calling `f_7004cc64a8` | I |
| `0x7004cc3d9c` | forwarder: adds 8 to `x0` and sets `x2` = `0x320` before tail-calling `f_7004cd457c` | I |
| `0x7004cc3da8` | forwarder: copies `x2` to `x3`, sets `x4` = `0x32a` and passes the `LD64[x1]` pair on to `f_7004cd46f0` | I |
| `0x7004cc3dc4` | forwarder: adds 8 to `x0` and sets `x2` = `0x334` before tail-calling `f_7004cccdf4` | I |
| `0x7004cc3dd0` | forwarder: adds 8 to `x0` and sets `x3` = `0x3e9` before tail-calling `f_7004cd48d0` | I |
| `0x7004cc3ddc` | forwarder: selects the `0x301` interface with `x3` = `0x3ea` before tail-calling `f_7004cc5560` | I |
| `0x7004cc3dec` | forwarder: adds 8 to `x0` and sets `x1` = `0x3eb` before tail-calling `f_7004cc637c` | I |
| `0x7004cc3df8` | forwarder: passes `x1` through and sets `x2` = `0x3ec` before tail-calling `f_7004ccc820` | I |
| `0x7004cc3e08` | forwarder: adds 8 to `x0` and sets `x2` = `0x3ed` before tail-calling `f_7004cccdf4` | I |
| `0x7004cc3e14` | forwarder: passes `LD64[x1]` in `x8`/`x2` and sets `x3` = `0x3ee` before tail-calling `f_7004cc8b20` | I |
| `0x7004cc3e28` | forwarder: adds 8 to `x0` and sets `x1` = `0x3ef` before tail-calling `f_7004cc637c` | I |
| `0x7004cc3e34` | fs request wrapper: client lookup `f_7004cc4f8c` then the plain send `f_7004cc4da4`, `0x160a` on the fa... | I |
| `0x7004cc3ec0` | forwarder: adds 8 to `x0` and sets `x2` = `0x3f1` before tail-calling `f_7004cd4a10` | I |
| `0x7004cc3ecc` | forwarder: adds 8 to `x0` and sets `x3` = `0x3f3` before tail-calling `f_7004cd4b84` | I |
| `0x7004cc3ed8` | forwarder: passes `x2` through and sets `x3` = `0x3f4` before tail-calling `f_7004cd4cd4` | I |
| `0x7004cc3ee8` | forwarder: adds 8 to `x0` and sets `x1` = `0x3f5` before tail-calling `f_7004cc637c` | I |
| `0x7004cc3ef4` | forwarder: adds 8 to `x0` and sets `x1` = `0x3f8` before tail-calling `f_7004cc637c` | I |
| `0x7004cc3f00` | forwarder: adds 8 to `x0` and sets `x2` = `0x3f9` before tail-calling `f_7004cd4e20` | I |
| `0x7004cc3f0c` | forwarder: passes `x1` through and sets `x3` = `0x3fa` before tail-calling `f_7004cd1690` | I |
| `0x7004cc3f1c` | forwarder: passes `x1` through and sets `x2` = `0x3fb` before tail-calling `f_7004ccc820` | I |
| `0x7004cc3f2c` | fs request wrapper: request built by `f_7004cd4f68` and sent by `f_7004cc4da4`, `0x160a` on the L_7004c... | I |
| `0x7004cc3fb8` | forwarder: passes `LD64[x2]` and sets `x4` = `0x44d` before tail-calling `f_7004cd50d0` | I |
| `0x7004cc3fd0` | forwarder: masks `x1` with `0xff` and sets `x4` = `0x456` before tail-calling `f_7004cd52b0` | I |
| `0x7004cc3fe0` | fs request wrapper: request builder `f_7004cd53f8` with sender `f_7004cc4da4`, `0x160a` on the L_7004cc... | I |
| `0x7004cc406c` | fs request wrapper: builder `f_7004cd5908` then the request `f_7004cd56f8`, `0x160a` on the L_7004cc410... | I |
| `0x7004cc4110` | forwarder: masks `x1` with 1 and sets `x2` = `0x578` before tail-calling `f_7004cd205c` | I |
| `0x7004cc4120` | empty accessor: adds 8 to the object pointer and returns it, with no call and no memory access | I |
| `0x7004cc4128` | empty accessor: subtracts `0x18` from `x0` and returns it, recovering the object that embeds the memb... | I |
| `0x7004cc4130` | `nn::sf` object routine with 160 callers: branches on `LD8[x0 + 0x0]`, takes `LD64[x0 + 0x8]` and LD32[... | C |
| `0x7004cc43f0` | large `nn::sf` request handler: tests `LD8[x3 + 0x35]`, uses `LD64[x0 + 0x10]`, reports via `nn::diag::d`... | C |
| `0x7004cc4b68` | stores `x1` at +0x0 of `x0`, repacks the halves of `LD32[x1]` into bitfields, writes `ST32[x19 + 0x18]` a... | I |
| `0x7004cc4c68` | `nn::sf` CMIF method: impl from `LD64[x0 + 0x8]`, `x2` kept in `x20`, id from `LD32[x0 + 0x10]`, request se... | C |
| `0x7004cc4da4` | shared CMIF sender with 191 callers: impl `LD64[x0 + 0x8]`, id `LD32[x0 + 0x10]`, argument `LD64[x1]`,... | C |
| `0x7004cc4f8c` | returns the fs impl field at `LD64[x0 + 0x8]` + `0x3a4`, or + `0x6c` when the LD8 flag is set, then cal... | C |
| `0x7004cc5050` | accessor: tail-calls `nn::sf::impl`'s `f_7005232ba0` on the sub-object at `x0 + 0x28` | C |
| `0x7004cc5058` | `nn::sf::impl` client check: asks `f_7005232bb0` about `x0 + 0x28`, then compares the +`0x510` member aft... | C |
| `0x7004cc50cc` | member accessor: returns `x0 + 0x20`, the address of the embedded sub-object, with no call | I |
| `0x7004cc50d4` | reports through `nn::diag::detail` `f_700522f3d0` and then tail-calls the request stub `f_7004cc50e0` | C |
| `0x7004cc50e0` | forwarder reached only from `f_7004cc50d4`: adds 8 to `x0` and sets `x2` = `0x301`, `x4` = `x3`, `x5` = 0 befor... | I |
| `0x7004cc50fc` | forwarder: adds 8 to `x0`, sets `x2` = `0x301` and `x3` = 0x1 before tail-calling `f_7004cc5560` | I |
| `0x7004cc510c` | forwarder: adds 8 to `x0`, sets `x2` = `0x301` and `x3` = 0x2 before tail-calling `f_7004cc5560` | I |
| `0x7004cc511c` | forwarder: adds 8 to `x0`, sets `x2` = `0x301` and `x3` = 0x3 before tail-calling `f_7004cc5560` | I |
| `0x7004cc512c` | forwarder: adds 8 to `x0`, sets `x2` = `0x301` and `x3` = 0x4 before tail-calling `f_7004cc5560` | I |
| `0x7004cc513c` | forwarder: adds 8 to `x0`, sets `x2` = `0x301` and `x5` = 0x5 before tail-calling `f_7004cc5730` | I |
| `0x7004cc5154` | forwarder: adds 8 to `x0`, sets `x2` = `0x301` and `x5` = 0x6 before tail-calling `f_7004cc5730` | I |
| `0x7004cc516c` | forwarder: adds 8 to `x0`, sets `x3` = `0x301` and `x4` = 0x7 before tail-calling `f_7004cc5918` | I |
| `0x7004cc517c` | fs request wrapper: request `f_7004cc5d78` then the sender `f_7004cc5b00`, with `x3` kept in `x20` and 0x... | I |
| `0x7004cc5224` | fs request wrapper: request `f_7004cc6a84` then sender `f_7004cc5b00`, third argument in `x20`; `0x160a`... | I |
| `0x7004cc52cc` | forwarder: adds 8 to `x0` and sets `x1` = 0xa before tail-calling `f_7004cc637c` | I |
| `0x7004cc52d8` | forwarder: adds 8 to `x0`, sets `x3` = `0x301` and `x4` = 0xb before tail-calling `f_7004cc6de4` | I |
| `0x7004cc52e8` | forwarder: adds 8 to `x0`, sets `x3` = `0x301` and `x4` = 0xc before tail-calling `f_7004cc6de4` | I |
| `0x7004cc52f8` | forwarder: adds 8 to `x0`, sets `x2` = `0x301` and `x3` = 0xd before tail-calling `f_7004cc5560` | I |
| `0x7004cc5308` | forwarder: adds 8 to `x0`, sets `x3` = `0x301` and `x4` = 0xe before tail-calling `f_7004cc6fcc` | I |
| `0x7004cc5318` | packs `LD64[x1]`, `LD64[x2]` and `x3`, puts 0xf on the stack and calls `f_7004cc71bc` with `x7` = `0x301` | I |
| `0x7004cc535c` | forwarder: adds 8 to `x0` and sets `x2` = `0x10` before tail-calling `f_7004cc73cc` | I |
| `0x7004cc5368` | empty accessor: only adds 8 to `x0` and returns, no call and no memory access | I |
| `0x7004cc5370` | empty accessor: returns `x0 - 0x18` with no call and no memory access | I |
| `0x7004cc5378` | `nn::sf::hipc` request body: impl `LD64[x0 + 0x8]`, fifth argument in `x24`, id `LD32[x0 + 0x10]`, buffer... | C |
| `0x7004cc5560` | `nn::sf::hipc` request body for the `0x301` interface: impl `LD64[x0 + 0x8]`, `x3` in `x22`, buffer helper... | C |
| `0x7004cc5730` | `nn::sf::hipc` request body, 2 callers: impl `LD64[x0 + 0x8]`, fifth argument in `x21`, id LD32[`x0` + 0x... | C |
| `0x7004cc5918` | `nn::sf::hipc` request body, 1 caller: impl `LD64[x0 + 0x8]`, fourth argument in `x23`, buffer helper f... | C |
| `0x7004cc5b00` | `nn::sf::hipc` request body, 4 callers: `LD64[x1]` read first, fifth argument in `x25`, impl LD64[`x0` +... | C |
| `0x7004cc5d78` | fs impl getter: `LD64[x0 + 0x8]` + `0x3a4` with the LD8 flag choosing + `0x6c`; calls `nn::fs::detail` f_... | C |
| `0x7004cc5e3c` | sub-object accessor: `x0 + 0x28` handed to `nn::sf::impl`'s `f_7005232ba0` as a tail call | C |
| `0x7004cc5e44` | `nn::sf::impl` check: `f_7005232bb0` on `x0 + 0x28`, then the +`0x510` member compared after `f_7004cc4130` | C |
| `0x7004cc5eb8` | member accessor: returns `x0 + 0x20` with no call | I |
| `0x7004cc5ec0` | packs `LD64[x3]`, `x5` & `0xffffffff` and `x7` = 0 and tail-calls `f_7004cc5f8c` after adding 8 to `x0` | I |
| `0x7004cc5ee0` | packs `LD64[x2]`, `x4` & `0xffffffff` and `x6` = 1 and tail-calls `f_7004cc618c` after adding 8 to `x0` | I |
| `0x7004cc5f00` | forwarder: adds 8 to `x0` and sets `x1` = 0x2 before tail-calling `f_7004cc637c`, the first interface's... | I |
| `0x7004cc5f0c` | forwarder: adds 8 to `x0` and sets `x2` = 0x3 before tail-calling `f_7004cc64a8`, the first interface's... | I |
| `0x7004cc5f18` | forwarder: adds 8 to `x0` and sets `x2` = 0x4 before tail-calling `f_7004cc65d8`, the first interface's... | I |
| `0x7004cc5f24` | forwarder: passes `x2` through and sets `x5` = 0x5 before tail-calling `f_7004cc6714` with `x0 + 0x8` | I |
| `0x7004cc5f34` | packs `LD64[x1]`, `LD64[x2]`, `x3` and the stack word 0x6 and calls `f_7004cc688c` after adding 8 to `x0` | I |
| `0x7004cc5f7c` | empty accessor: only `x0` = `x0 + 0x8`, then return | I |
| `0x7004cc5f84` | pointer adjustor: subtracts `0x18` from `x0` and returns, the body ends there | I |
| `0x7004cc5f8c` | `nn::sf::hipc` request body, 1 caller: impl `LD64[x0 + 0x8]`, seventh argument in `x26`, id LD32[`x0` + 0... | C |
| `0x7004cc618c` | `nn::sf::hipc` request body: sixth argument in `x25` and `x5` saved at `sp` + 0x8, impl `LD64[x0 + 0x8]`, b... | C |
| `0x7004cc637c` | the common single-argument CMIF sender with 239 callers: impl `LD64[x0 + 0x8]`, id `LD32[x0 + 0x10]`,... | C |
| `0x7004cc64a8` | CMIF sender for the 2-argument methods, 56 callers: `x2` kept in `x20`, impl `LD64[x0 + 0x8]`, id LD32[... | C |
| `0x7004cc65d8` | CMIF sender for the 3-argument methods, 58 callers: `x2` kept in `x21`, impl `LD64[x0 + 0x8]`, id LD32[... | C |
| `0x7004cc6714` | CMIF sender, 2 callers: fifth argument in `x21`, impl `LD64[x0 + 0x8]`, id `LD32[x0 + 0x10]`, request v... | C |
| `0x7004cc688c` | `nn::sf::hipc` request body: two arguments `x6` and `x7` stored at `sp` + 0x0, impl `LD64[x0 + 0x8]`, buffe... | C |
| `0x7004cc6a84` | fs impl getter used by one wrapper: `LD64[x0 + 0x8]` + `0x3a4`, + `0x6c` when the LD8 flag is set, then... | C |
| `0x7004cc6b48` | accessor: `x0 + 0x28` passed as the this pointer to `nn::sf::impl`'s `f_7005232ba0` in a tail call | C |
| `0x7004cc6b50` | `nn::sf::impl` check: `f_7005232bb0` on `x0 + 0x28` then the +`0x510` member compared after `f_7004cc4130` | C |
| `0x7004cc6bc4` | member accessor: returns `x0 + 0x20`, no call in the body | I |
| `0x7004cc6bcc` | packs `LD64[x2]` and `x4` = 0 and tail-calls `f_7004cc6bfc` after adding 8 to `x0` | I |
| `0x7004cc6be0` | forwarder: adds 8 to `x0` and sets `x2` = 0x1 before tail-calling `f_7004cc65d8` | I |
| `0x7004cc6bec` | empty accessor: `x0 + 0x8` and return, nothing else in the body | I |
| `0x7004cc6bf4` | empty stub: only `x0` = `x0 - 0x18`, then return and no call | I |
| `0x7004cc6bfc` | `nn::sf::hipc` request body, 8 callers: impl `LD64[x0 + 0x8]`, fourth argument in `x23`, id LD32[`x0` + 0... | C |
| `0x7004cc6de4` | `nn::sf::hipc` request body reached from the `x4` = 0xb and 0xc forwarders: impl `LD64[x0 + 0x8]`, four... | C |
| `0x7004cc6fcc` | `nn::sf::hipc` request body reached from the `x4` = 0xe forwarder: impl `LD64[x0 + 0x8]`, fourth argume... | C |
| `0x7004cc71bc` | `nn::sf::hipc` request body: five arguments plus 0xf on the stack, impl `LD64[x0 + 0x8]`, buffer help... | C |
| `0x7004cc73cc` | `nn::sf::hipc` method that copies the reply with memcpy (`f_700522f210`) after the request; impl LD64... | C |
| `0x7004cc7510` | `nn::sf::hipc` method with 8 indirect calls: `LD64[x1]` and `x4` in `x21`, impl `LD64[x0 + 0x8]`, request w... | C |
| `0x7004cc7710` | `nn::sf::hipc` method with 6 indirect calls: `LD64[x1]` read first, sixth argument in `x26`, impl LD64[... | C |
| `0x7004cc7990` | `nn::sf::hipc` method, 14 callers: third argument in `x21`, `LD64[x1]` and id `LD32[x0 + 0x10]`, request... | C |
| `0x7004cc7b7c` | `nn::sf::hipc` method with 6 indirect calls: seventh argument in `x26`, `LD64[x1]` read first, impl LD6... | C |
| `0x7004cc7e00` | `nn::sf::hipc` method, 15 callers: third argument in `x21`, `LD64[x1]` and the id at `LD32[x0 + 0x10]`, r... | C |
| `0x7004cc7ff0` | fs impl getter, 8 callers: `LD64[x0 + 0x8]` + `0x3a4`, the LD8 flag selecting + `0x6c`, then `nn::fs::de`... | C |
| `0x7004cc80b4` | accessor: `x0 + 0x28` as the this pointer to `nn::sf::impl` `f_7005232ba0`, tail call | C |
| `0x7004cc80bc` | `nn::sf::impl` check: `f_7005232bb0` on `x0 + 0x28`, then the +`0x510` member compared after `f_7004cc4130` | C |
| `0x7004cc8130` | member accessor: `x0 + 0x20`, no call | I |
| `0x7004cc8138` | packs `LD64[x2]` and `x5` = 0 and tail-calls `f_7004cc81ac` after adding 8 to `x0` | I |
| `0x7004cc8150` | packs `LD64[x2]` and `x5` = 1 and tail-calls `f_7004cc8390` after adding 8 to `x0` | I |
| `0x7004cc8168` | forwarder: adds 8 to `x0` and sets `x1` = 0x2 before tail-calling `f_7004cc637c` for the second interface | I |
| `0x7004cc8174` | forwarder: adds 8 to `x0` and sets `x2` = 0x3 before tail-calling `f_7004cc64a8` for the second interface | I |
| `0x7004cc8180` | forwarder: adds 8 to `x0` and sets `x2` = 0x4 before tail-calling `f_7004cc65d8` for the second interface | I |
| `0x7004cc818c` | forwarder: passes `x2` through and sets `x5` = 0x5 before tail-calling `f_7004cc6714` with `x0 + 0x8` | I |
| `0x7004cc819c` | empty accessor: adds 8 to `x0` and returns, no call | I |
| `0x7004cc81a4` | empty accessor: `x0 - 0x18` and return, no field read | I |
| `0x7004cc81ac` | `nn::sf::hipc` request body, 1 caller: impl `LD64[x0 + 0x8]`, fifth argument in `x24`, id LD32[`x0 + 0x1`... | C |
| `0x7004cc8390` | `nn::sf::hipc` request body for the `x5` = 1 forwarder: impl `LD64[x0 + 0x8]`, fifth argument in `x24`, i... | C |
| `0x7004cc8574` | `nn::sf::hipc` request body with 6 indirect calls: `LD64[x1]`, fourth argument in `x24`, impl LD64[`x0` +... | C |
| `0x7004cc87d8` | `nn::sf::hipc` method: fourth argument in `x24`, impl `LD64[x0 + 0x8]`, id `LD32[x0 + 0x10]`, request wit... | C |
| `0x7004cc8984` | `nn::sf::hipc` method: third argument in `x23`, impl `LD64[x0 + 0x8]`, id `LD32[x0 + 0x10]`, request with... | C |
| `0x7004cc8b20` | `nn::sf::hipc` method, 17 callers: third argument in `x22`, impl `LD64[x0 + 0x8]`, id `LD32[x0 + 0x10]` | C |
| `0x7004cc8cf0` | `nn::sf::hipc` method, 3 callers: third argument in `x20`, impl `LD64[x0 + 0x8]`, id `LD32[x0 + 0x10]` | C |
| `0x7004cc8e34` | `nn::sf::hipc` method, 87 callers: `x2` kept in `x21`, impl `LD64[x0 + 0x8]`, id `LD32[x0 + 0x10]` | C |
| `0x7004cc8f70` | `nn::sf::hipc` method, 1 caller (`f_7004cc2494`): third argument in `x20`, impl `LD64[x0 + 0x8]`, id LD32... | C |
| `0x7004cc90e4` | `nn::sf::hipc` method with 8 indirect calls: fourth argument in `x21`, `LD64[x1]` read first, impl LD64... | C |
| `0x7004cc92e0` | `nn::sf::hipc` method: fifth argument in `x20`, impl `LD64[x0 + 0x8]`, id `LD32[x0 + 0x10]` | C |
| `0x7004cc9438` | `nn::sf::hipc` method, 4 callers: `x2` kept in `x20`, impl `LD64[x0 + 0x8]`, id `LD32[x0 + 0x10]` | C |
| `0x7004cc956c` | `nn::sf::hipc` method: fourth argument in `x22`, impl `LD64[x0 + 0x8]`, id `LD32[x0 + 0x10]` | C |
| `0x7004cc96c4` | `nn::sf::hipc` method: fifth argument in `x25`, impl `LD64[x0 + 0x8]`, id `LD32[x0 + 0x10]` | C |
| `0x7004cc9894` | `nn::sf::hipc` request body: third argument in `x22`, impl `LD64[x0 + 0x8]`, id `LD32[x0 + 0x10]`, buffer... | C |
| `0x7004cc9a64` | `nn::sf::hipc` method with 8 indirect calls, 3 callers: fourth argument in `x21`, `LD64[x1]`, impl LD64... | C |
| `0x7004cc9c94` | `nn::sf::hipc` request body: fifth argument in `x24`, impl `LD64[x0 + 0x8]`, id `LD32[x0 + 0x10]`, buffer... | C |
| `0x7004cc9e7c` | `nn::sf::hipc` request body, 8 callers: fourth argument in `x23`, impl `LD64[x0 + 0x8]`, buffer helper... | C |
| `0x7004cca058` | `nn::sf::hipc` request body: fifth argument in `x24`, impl `LD64[x0 + 0x8]`, id `LD32[x0 + 0x10]`, buffer... | C |
| `0x7004cca240` | fs impl getter, 4 callers: `LD64[x0 + 0x8]` + `0x3a4`, + `0x6c` under the LD8 flag, then `nn::fs::detail`... | C |
| `0x7004cca304` | accessor: `x0 + 0x28` handed to `nn::sf::impl` `f_7005232ba0` in a tail call | C |
| `0x7004cca30c` | `nn::sf::impl` check: `f_7005232bb0` on `x0 + 0x28`, then the +`0x510` member compared after `f_7004cc4130` | C |
| `0x7004cca380` | member accessor: returns `x0 + 0x20`, body has no call | I |
| `0x7004cca388` | second interface's pack helper: `LD64[x2]` and `x4` = 0 into `f_7004cc6bfc` after adding 8 to `x0` | I |
| `0x7004cca39c` | empty accessor: `x0 + 0x8` and return | I |
| `0x7004cca3a4` | pointer adjustor: `x0 - 0x18` and return, the enclosing-object recovery used by one interface | I |
| `0x7004cca3ac` | `nn::sf::hipc` method, 3 callers: third argument in `x21`, `LD64[x1]` and id `LD32[x0 + 0x10]`, request w... | C |
| `0x7004cca59c` | `nn::sf::hipc` method with 8 indirect calls, 4 callers: fourth argument in `x21`, `LD64[x1]`, impl LD64... | C |
| `0x7004cca79c` | `nn::sf::hipc` request body: seventh argument in `x24`, impl `LD64[x0 + 0x8]`, id `LD32[x0 + 0x10]`, buff... | C |
| `0x7004cca9a4` | `nn::sf::hipc` request body: sixth argument in `x25`, impl `LD64[x0 + 0x8]`, id in `x20` from LD32[`x0` + 0... | C |
| `0x7004ccabd8` | `nn::sf::hipc` method with 8 indirect calls: fourth argument in `x21`, `LD64[x1]` read first, impl LD64... | C |
| `0x7004ccae10` | `nn::sf::hipc` request body, 1 caller: fifth argument in `x24`, impl `LD64[x0 + 0x8]`, id LD32[`x0 + 0x1`... | C |
| `0x7004ccb028` | `nn::sf::hipc` request body: seventh argument in `x24`, impl `LD64[x0 + 0x8]`, id `LD32[x0 + 0x10]`, buff... | C |
| `0x7004ccb25c` | `nn::sf::hipc` request body: seventh argument in `x24`, impl `LD64[x0 + 0x8]`, id `LD32[x0 + 0x10]`, buff... | C |
| `0x7004ccb494` | `nn::sf::hipc` method with 8 indirect calls: fifth argument in `x21`, `LD64[x1]` in `x27`, impl LD64[`x0` +... | C |
| `0x7004ccb6cc` | fs impl getter, 1 caller (`f_7004cc2d90`): `LD64[x0 + 0x8]` + `0x3a4`, + `0x6c` under the LD8 flag, then... | C |
| `0x7004ccb790` | accessor: `x0 + 0x28` as the this pointer for `nn::sf::impl` `f_7005232ba0`, tail call | C |
| `0x7004ccb798` | `nn::sf::impl` check: `f_7005232bb0` on `x0 + 0x28`, then the +`0x510` member compared after `f_7004cc4130` | C |
| `0x7004ccb80c` | member accessor: `x0 + 0x20`, no call | I |
| `0x7004ccb814` | packs `LD64[x1]` and `x3` = 0 and tail-calls `f_7004ccb9b4` after adding 8 to `x0` | I |
| `0x7004ccb828` | forwarder: loads the 16-byte value at `x1` into `x8`/`x2`, moves `x0` to +0x8 and tail-calls `f_7004cc8b20`... | I |
| `0x7004ccb83c` | fs request wrapper: builds the request with `f_7004ccbb84` (`x2` kept in `x20`), sends it via `f_7004cca`... | I |
| `0x7004ccb8e0` | fs request wrapper: resolver `f_7004ccc180` then send `f_7004ccbee8`, fifth argument held in `x21`, 0x1... | I |
| `0x7004ccb9a4` | this-adjustor: returns `x0 + 0x8`, the interface subobject inside the wrapper | I |
| `0x7004ccb9ac` | this-adjustor: returns `x0 - 0x18`, recovering the enclosing object from a member pointer | I |
| `0x7004ccb9b4` | `nn::fs` request sender: client from `LD64[x0 + 0x8]`, id from `LD32[x0 + 0x10]`, then the `sf::hipc`/cmi... | C |
| `0x7004ccbb84` | resolves the fs service object: impl at `LD64[x0 + 0x8]`, flag byte at +`0x3a4`, then `f_70052332e0` (n... | C |
| `0x7004ccbc48` | tail-calls the `nn::sf::impl` routine `f_7005232ba0` on the member at `x0 + 0x28` | C |
| `0x7004ccbc50` | release helper: calls `f_7005232bb0` (`nn::sf::impl`), and when bit 0 is set drops the object at `x19`... | C |
| `0x7004ccbcc4` | getter: returns the member pointer at `x0 + 0x20` | I |
| `0x7004ccbccc` | forwarder: `x0 + 0x8` and tail-calls `f_7004ccbd20` with `x2` = `0x60`, `x3` = 0 | I |
| `0x7004ccbcdc` | forwarder: `x0 + 0x8` and tail-calls `f_7004cc65d8` with `x2` = 1 | I |
| `0x7004ccbce8` | forwarder: takes `x3` from the 16-byte value at `x2`, `x0 + 0x8`, tail-calls `f_7004cc6bfc` with `x4` = `0x10` | I |
| `0x7004ccbcfc` | forwarder: `x2` from `LD64[x1]`, `x0 + 0x8`, tail-calls `f_7004ccb9b4` with `x3` = `0x11` | I |
| `0x7004ccbd10` | thunk: `x0` += 0x8 and return, the second copy of the +0x8 adjustor in this class block | I |
| `0x7004ccbd18` | thunk: `x0` -= `0x18` and return, paired with the +0x8 adjustor above | I |
| `0x7004ccbd20` | `nn::fs` request sender, same marshalling as `f_7004ccb9b4`: client `LD64[x0 + 0x8]`, `x3` kept in `x22`, i... | C |
| `0x7004ccbee8` | `nn::fs` request with six indirect calls: `x7` kept in `x26`, client `LD64[x0 + 0x8]`, 16-byte argument f... | C |
| `0x7004ccc180` | resolves the fs service object: impl at `LD64[x0 + 0x8]`, null-check, flag at +`0x3a4`, `f_70052332e0`... | C |
| `0x7004ccc244` | tail-calls `f_7005232ba0` (`nn::sf::impl`) on the object at `x0 + 0x28` | C |
| `0x7004ccc24c` | same 36-line body as `0x7004ccbc50`: `f_7005232bb0` flag test then `f_7004cc4130` / `f_70052331f0` releas... | I |
| `0x7004ccc2c0` | getter: returns `x0 + 0x20`, the subobject of the next interface in the block | I |
| `0x7004ccc2c8` | forwarder: `x0 + 0x8`, `x2` = `0x60`, `x3` = 0, tail-call `f_7004ccbd20` — a copy of `0x7004ccbccc` | I |
| `0x7004ccc2d8` | forwarder: `x0 + 0x8` and tail-calls `f_7004cc65d8` with `x2` = 1, matching `0x7004ccbcdc` | I |
| `0x7004ccc2e4` | forwarder: `x2` from `LD64[x1]`, `x0 + 0x8`, `x3` = `0x10`, tail-call `f_7004cc8b20` (same as `0x7004ccb828`) | I |
| `0x7004ccc2f8` | forwarder: `x0 + 0x8` and tail-calls `f_7004cc637c` with `x1` = `0x11` | I |
| `0x7004ccc304` | thunk: `x0` += 0x8 and return for the third interface of the block | I |
| `0x7004ccc30c` | thunk: `x0` -= `0x18` and return, the matching back-adjustor | I |
| `0x7004ccc314` | fs service-object resolver (60 lines, like `0x7004ccbb84`): impl `LD64[x0 + 0x8]`, flag at +`0x3a4`, ta... | C |
| `0x7004ccc3d8` | tail-calls `nn::sf::impl` `f_7005232ba0` on the member at `x0 + 0x28` | C |
| `0x7004ccc3e0` | release helper, same body as `0x7004ccbc50`: `f_7005232bb0`, then `f_7004cc4130` and `f_70052331f0` when... | I |
| `0x7004ccc454` | getter: returns `x0 + 0x20` of the next interface object | I |
| `0x7004ccc45c` | forwarder: `x2` from `LD64[x1]`, `x0 + 0x8`, tail-calls `f_7004ccb9b4` with `x3` = 0 (the `0x11` variant is 0... | I |
| `0x7004ccc470` | forwarder: `x0 + 0x8`, `x2` = 8, tail-call `f_7004ccc820` keeping `x1` | I |
| `0x7004ccc480` | forwarder: `x0 + 0x8`, `x2` = 9, tail-call `f_7004ccc820` with `x1` passed through | I |
| `0x7004ccc490` | forwarder: `x2` from `LD64[x1]`, `x0 + 0x8`, `x3` = `0x10`, tail-call `f_7004cc8b20` | I |
| `0x7004ccc4a4` | fs request wrapper: builder `f_7004ccc954` then send `f_7004cca59c`, `x2` kept in `x20` and `0x160a` on the... | I |
| `0x7004ccc548` | fs request wrapper: builder `f_7004ccc954` then the 6-indirect send `f_7004ccd84c` with `x3` in `x20` | I |
| `0x7004ccc5fc` | fs request wrapper: builder `f_7004ccc954` then send `f_7004ccdacc`, temporary at `x29 + 0x18`, `0x160a`... | I |
| `0x7004ccc698` | fs request wrapper: builder `f_7004ccdfb4` then send `f_7004ccdd30`, `x4` kept in `x20`, `0x160a` on failure | I |
| `0x7004ccc74c` | fs request wrapper: resolver `f_7004ccdfb4` then `f_7004ccdacc`, `x2` stored in `x19`, `0x160a` returned on... | I |
| `0x7004ccc7e8` | forwarder: `x0 + 0x8` and tail-calls `f_7004cce744` with `x3` = `0x45` | I |
| `0x7004ccc7f4` | forwarder: `x0 + 0x8` and tail-calls `f_7004cce890` with `x2` = `0x46` | I |
| `0x7004ccc800` | forwarder: `x0 + 0x8`, `x2` = `x2` & 1, `x4` = `0x50`, tail-call `f_7004cce9f0` | I |
| `0x7004ccc810` | thunk: `x0` += 0x8 and return | I |
| `0x7004ccc818` | thunk: `x0` -= `0x18` and return | I |
| `0x7004ccc820` | `nn::fs` request sender used by 70 forwarders: client `LD64[x0 + 0x8]` dereferenced twice, `x2` in `x20`,... | C |
| `0x7004ccc954` | fs service-object resolver (60 lines): impl `LD64[x0 + 0x8]`, flag at +`0x3a4`, `f_70052332e0` (`nn::fs:`... | C |
| `0x7004ccca18` | tail-calls `f_7005232ba0` (`nn::sf::impl`) on the member at `x0 + 0x28` | C |
| `0x7004ccca20` | release helper, same body as `0x7004ccbc50`: `f_7005232bb0` flag test, then `f_7004cc4130` / `f_70052331`... | I |
| `0x7004ccca94` | getter: returns `x0 + 0x20` | I |
| `0x7004ccca9c` | forwarder: `x0 + 0x8`, `x2` = 0, tail-call `f_7004ccc820` with `x1` unchanged | I |
| `0x7004cccaac` | forwarder: `x2` from `LD64[x1]`, `x0 + 0x8`, tail-calls `f_7004ccb9b4` with `x3` = 1 | I |
| `0x7004cccac0` | fs request wrapper: resolver `f_7004cccc78` then send `f_7004cc4da4`, result pointer at `x29 - 0x8`, 0x... | I |
| `0x7004cccb4c` | fs request wrapper: resolver `f_7004cccf30` then send `f_7004cc7e00`, `x2` kept in `x19`, temporary at `x2`... | I |
| `0x7004cccbe8` | forwarder: `x0 + 0x8` and tail-calls `f_7004cc637c` with `x1` = `0x42` | I |
| `0x7004cccbf4` | forwarder: `x2` from `LD64[x1]`, `x0 + 0x8`, tail-calls `f_7004ccb9b4` with `x3` = `0x43` | I |
| `0x7004cccc08` | forwarder: `x0 + 0x8` and tail-calls `f_7004ccd298` with `x2` = `0x47` | I |
| `0x7004cccc14` | forwarder: `x0 + 0x8` and tail-calls `f_7004cc637c` with `x1` = `0x48` | I |
| `0x7004cccc20` | forwarder: `x0 + 0x8` and tail-calls `f_7004cccdf4` with `x2` = `0x49` | I |
| `0x7004cccc2c` | forwarder: `x2` from `LD64[x1]`, `x0 + 0x8`, tail-calls `f_7004ccd3d8` with `x4` = `0x4a` | I |
| `0x7004cccc44` | forwarder: `x0 + 0x8` and tail-calls `f_7004ccd5c0` with `x2` = `0x50` | I |
| `0x7004cccc50` | forwarder: `x0 + 0x8` and tail-calls `f_7004ccd704` with `x2` = `0x51` | I |
| `0x7004cccc5c` | forwarder: `x0 + 0x8` and tail-calls `f_7004ccd5c0` with `x2` = `0x60` | I |
| `0x7004cccc68` | thunk: `x0` += 0x8 and return | I |
| `0x7004cccc70` | thunk: `x0` -= `0x18` and return | I |
| `0x7004cccc78` | fs service-object resolver (60 lines) shared by `f_7004cccac0` and `f_7004cce110`: impl LD64[`x0 + 0x8`... | C |
| `0x7004cccd3c` | tail-calls `f_7005232ba0` (`nn::sf::impl`) on `x0 + 0x28` | C |
| `0x7004cccd44` | release helper identical to `0x7004ccbc50`: `f_7005232bb0`, then `f_7004cc4130` / `f_70052331f0` and the... | I |
| `0x7004cccdb8` | getter: returns `x0 + 0x20` | I |
| `0x7004cccdc0` | forwarder: `x0 + 0x8` and tail-calls `f_7004cc637c` with `x1` = 0 | I |
| `0x7004cccdcc` | forwarder: `x0 + 0x8` and tail-calls `f_7004cc8e34` with `x2` = 1 | I |
| `0x7004cccdd8` | forwarder: `x0 + 0x8` and tail-calls `f_7004cccdf4` with `x2` = `0x10` | I |
| `0x7004cccde4` | thunk: `x0` += 0x8 and return | I |
| `0x7004cccdec` | thunk: `x0` -= `0x18` and return | I |
| `0x7004cccdf4` | `nn::fs` request sender with 70 callers: client `LD64[x0 + 0x8]` double-dereferenced, `x2` in `x21`, id f... | C |
| `0x7004cccf30` | fs service-object resolver (60 lines), 1 caller: impl `LD64[x0 + 0x8]`, byte flag at +`0x3a4`, tail i... | C |
| `0x7004cccff4` | tail-calls `nn::sf::impl` `f_7005232ba0` on the member at `x0 + 0x28` | C |
| `0x7004cccffc` | release helper, same 36-line body as `0x7004ccbc50` (`f_7005232bb0` gate, `f_7004cc4130`, `f_70052331f0`,... | I |
| `0x7004ccd070` | getter: returns `x0 + 0x20` | I |
| `0x7004ccd078` | forwarder: `x3` from the 16-byte value at `x2`, `x0 + 0x8`, `x5` = 0, tail-call `f_7004ccd0ac` (5-argument... | I |
| `0x7004ccd090` | forwarder: `x0 + 0x8` and tail-calls `f_7004cc65d8` with `x2` = `0x10` | I |
| `0x7004ccd09c` | thunk: `x0` += 0x8 and return | I |
| `0x7004ccd0a4` | thunk: `x0` -= `0x18` and return | I |
| `0x7004ccd0ac` | `nn::fs` request sender: client `LD64[x0 + 0x8]`, `x5` kept in `x24`, id from `LD32[x0 + 0x10]`; 2 callers,... | C |
| `0x7004ccd298` | `nn::fs` request sender: client `LD64[x0 + 0x8]` double-dereferenced, `x2` in `x21`, id `LD32[x0 + 0x10]`;... | C |
| `0x7004ccd3d8` | `nn::fs` request sender: `x4` kept in `x23`, client `LD64[x0 + 0x8]`, id from `LD32[x0 + 0x10]`; 6 callers | C |
| `0x7004ccd5c0` | `nn::fs` request sender behind 11 forwarders (`0x50` and `0x60`): client `LD64[x0 + 0x8]` double-derefere... | C |
| `0x7004ccd704` | `nn::fs` request sender: client `LD64[x0 + 0x8]` double-dereferenced, `x2` held in `x20`, id from LD32[`x0`... | C |
| `0x7004ccd84c` | `nn::fs` request with 6 indirect calls: `x6` in `x26`, client `LD64[x0 + 0x8]`, 16-byte argument from LD6... | C |
| `0x7004ccdacc` | `nn::fs` request with 6 indirect calls: `x4` in `x24`, client `LD64[x0 + 0x8]`, argument pair `LD64[x1]` in... | C |
| `0x7004ccdd30` | `nn::fs` request with 6 indirect calls: `x7` kept in `x23`, client `LD64[x0 + 0x8]`, argument pair LD64[x... | C |
| `0x7004ccdfb4` | fs service-object resolver (60 lines) with 6 callers: impl `LD64[x0 + 0x8]`, flag +`0x3a4`, `f_7005233`... | C |
| `0x7004cce078` | tail-calls `f_7005232ba0` (`nn::sf::impl`) on `x0 + 0x28` | C |
| `0x7004cce080` | release helper, same body as `0x7004ccbc50`: `f_7005232bb0` gate then `f_7004cc4130` / `f_70052331f0` rel... | I |
| `0x7004cce0f4` | getter: returns `x0 + 0x20` | I |
| `0x7004cce0fc` | forwarder: `x2` from `LD64[x1]`, `x0 + 0x8`, tail-calls `f_7004ccb9b4` with `x3` = 0 | I |
| `0x7004cce110` | fs request wrapper: resolver `f_7004cccc78` then send `f_7004cc4da4`, object pointer at `x29 - 0x8`, 0x... | I |
| `0x7004cce19c` | forwarder: `x0 + 0x8` and tail-calls `f_7004cce2b0` with `x3` = `0x20` | I |
| `0x7004cce1a8` | forwarder: `x0 + 0x8` and tail-calls `f_7004cc637c` with `x1` = `0x21` | I |
| `0x7004cce1b4` | forwarder: `x0 + 0x8` and tail-calls `f_7004cc637c` with `x1` = `0x22` | I |
| `0x7004cce1c0` | forwarder: `x2` from `LD64[x1]`, `x0 + 0x8`, tail-calls `f_7004ccb9b4` with `x3` = `0x23` | I |
| `0x7004cce1d4` | forwarder: `x0 + 0x8` and tail-calls `f_7004cc637c` with `x1` = `0x24` | I |
| `0x7004cce1e0` | forwarder: `x0 + 0x8` and tail-calls `f_7004cc637c` with `x1` = `0x25` | I |
| `0x7004cce1ec` | fs request wrapper: resolver `f_7004cce3f8` then send `f_7004cc7e00`, `x2` in `x19`, temporary at `x29 + 0x18` | I |
| `0x7004cce288` | forwarder: `x0 + 0x8` and tail-calls `f_7004ccd5c0` with `x2` = `0x40` | I |
| `0x7004cce294` | forwarder: `x0 + 0x8` and tail-calls `f_7004ccd5c0` with `x2` = `0x50` | I |
| `0x7004cce2a0` | thunk: `x0` += 0x8 and return | I |
| `0x7004cce2a8` | thunk: `x0` -= `0x18` and return | I |
| `0x7004cce2b0` | `nn::fs` request sender: client `LD64[x0 + 0x8]`, `x3` kept in `x21`, id from `LD32[x0 + 0x10]`; 2 callers... | C |
| `0x7004cce3f8` | fs service-object resolver (60 lines), single caller: impl `LD64[x0 + 0x8]`, flag +`0x3a4`, `f_7005233`... | C |
| `0x7004cce4bc` | tail-calls `nn::sf::impl` `f_7005232ba0` on `x0 + 0x28` | C |
| `0x7004cce4c4` | release helper, same 36-line body as `0x7004ccbc50`: `f_7005232bb0`, `f_7004cc4130`, `f_70052331f0`, offs... | I |
| `0x7004cce538` | getter: returns `x0 + 0x20` | I |
| `0x7004cce540` | forwarder: `x2` from `LD64[x1]`, `x0 + 0x8`, tail-calls `f_7004cce568` with `x4` = 0 | I |
| `0x7004cce558` | thunk: `x0` += 0x8 and return | I |
| `0x7004cce560` | thunk: `x0` -= `0x18` and return | I |
| `0x7004cce568` | `nn::fs` request sender: `x4` kept in `x23`, client `LD64[x0 + 0x8]`, id from `LD32[x0 + 0x10]`; 2 callers,... | C |
| `0x7004cce744` | `nn::fs` request sender: `x3` held in `x20`, client `LD64[x0 + 0x8]`, id `LD32[x0 + 0x10]`; 3 callers | C |
| `0x7004cce890` | `nn::fs` request sender: client `LD64[x0 + 0x8]` double-dereferenced, `x2` in `x20`, id `LD32[x0 + 0x10]`;... | C |
| `0x7004cce9f0` | `nn::fs` request sender: `x4` kept in `x20`, client `LD64[x0 + 0x8]`, id `LD32[x0 + 0x10]`; single caller 0... | C |
| `0x7004cceb6c` | fs service-object resolver (60 lines) for caller `0x7004cc2ea8`: impl `LD64[x0 + 0x8]`, flag +`0x3a4`,... | C |
| `0x7004ccec30` | tail-calls `f_7005232ba0` (`nn::sf::impl`) on the member at `x0 + 0x28` | C |
| `0x7004ccec38` | release helper identical to `0x7004ccbc50`: `f_7005232bb0` flag gate, `f_7004cc4130`, `fsub64` with `x8` +... | I |
| `0x7004ccecac` | getter: returns `x0 + 0x20` | I |
| `0x7004ccecb4` | thunk: `x0` += 0x8 and return | I |
| `0x7004ccecbc` | thunk: `x0` -= `0x18` and return | I |
| `0x7004ccecc4` | `nn::fs` request sender: `x7` kept in `x26`, client `LD64[x0 + 0x8]`, id from `LD32[x0 + 0x10]`; 1 caller,... | C |
| `0x7004cceec4` | fs service-object resolver (60 lines) for caller `0x7004cc2f6c`: impl `LD64[x0 + 0x8]`, flag +`0x3a4`,... | C |
| `0x7004ccef88` | tail-calls `nn::sf::impl` `f_7005232ba0` on `x0 + 0x28` | C |
| `0x7004ccef90` | release helper, same body as `0x7004ccbc50` (`f_7005232bb0`, `f_7004cc4130`, `f_70052331f0`, +`0x510`) | I |
| `0x7004ccf004` | getter: returns `x0 + 0x20` | I |
| `0x7004ccf00c` | forwarder: `x2` from `LD64[x1]`, `x0 + 0x8`, tail-calls `f_7004ccb9b4` with `x3` = 0 | I |
| `0x7004ccf020` | forwarder: `x2` from `LD64[x1]`, `x0 + 0x8`, `x3` = `0x10`, tail-call `f_7004cc8b20` | I |
| `0x7004ccf034` | fs request wrapper: builder `f_7004ccc954` then the 6-indirect send `f_7004ccf3fc`, `x3` kept in `x20` | I |
| `0x7004ccf0e8` | forwarder: `x2` from `LD64[x1]`, `x0 + 0x8`, tail-calls `f_7004ccb9b4` with `x3` = `0x51` | I |
| `0x7004ccf0fc` | fs request wrapper: resolver `f_7004ccdfb4` then send `f_7004ccf67c`, fifth argument in `x20`, temporar... | I |
| `0x7004ccf1c0` | fs request wrapper: resolver `f_7004ccdfb4` then send `f_7004ccf910`, `x4` held in `x20`, `0x160a` on failure | I |
| `0x7004ccf274` | fs request wrapper: builder `f_7004ccc954` then the 6-indirect send `f_7004ccd84c` with `x3` in `x20` | I |
| `0x7004ccf328` | fs request wrapper: resolver `f_7004ccdfb4` then send `f_7004ccfb9c`, temporary at `x29 + 0x18`, `0x160a`... | I |
| `0x7004ccf3ec` | thunk: `x0` += 0x8 and return | I |
| `0x7004ccf3f4` | thunk: `x0` -= `0x18` and return | I |
| `0x7004ccf3fc` | `nn::fs` request with 6 indirect calls: `x6` kept in `x26`, client `LD64[x0 + 0x8]`, 16-byte argument fro... | C |
| `0x7004ccf67c` | `nn::fs` request with 6 indirect calls: client `LD64[x0 + 0x8]`, id `LD32[x0 + 0x10]`, argument pair fr... | C |
| `0x7004ccf910` | `nn::fs` request with 6 indirect calls: `x6` in `x26`, client `LD64[x0 + 0x8]`, argument from `LD64[x1]`; c... | C |
| `0x7004ccfb9c` | `nn::fs` request with 6 indirect calls: client `LD64[x0 + 0x8]`, id `LD32[x0 + 0x10]`, argument pair LD... | C |
| `0x7004ccfe30` | `nn::fs` request that also calls `nn::os::CloseNativeHandle:` `x6` in `x21`, client `LD64[x0 + 0x8]`, then... | C |
| `0x7004cd0068` | fs service-object resolver (60 lines) for caller `0x7004cc2ff8`: impl `LD64[x0 + 0x8]`, flag +`0x3a4`,... | C |
| `0x7004cd012c` | tail-calls `f_7005232ba0` (`nn::sf::impl`) on `x0 + 0x28` | C |
| `0x7004cd0134` | release helper, same 36-line body as `0x7004ccbc50`: `f_7005232bb0` gate, `f_7004cc4130`, `f_70052331f0`,... | I |
| `0x7004cd01a8` | getter: returns `x0 + 0x20` | I |
| `0x7004cd01b0` | forwarder: `x0 + 0x8` and tail-calls `f_7004cc64a8` with `x2` = 8 | I |
| `0x7004cd01bc` | forwarder: `x0 + 0x8` and tail-calls `f_7004cce2b0` with `x3` = `0x10` | I |
| `0x7004cd01c8` | forwarder: `x0 + 0x8` and tail-calls `f_7004cc637c` with `x1` = `0x12` | I |
| `0x7004cd01d4` | thunk: `x0` += 0x8 and return | I |
| `0x7004cd01dc` | thunk: `x0` -= `0x18` and return | I |
| `0x7004cd01e4` | fs service-object resolver (60 lines) for caller `0x7004cc30b4`: impl `LD64[x0 + 0x8]`, byte flag +0x... | C |
| `0x7004cd02a8` | tail-calls `nn::sf::impl` `f_7005232ba0` on the member at `x0 + 0x28` | C |
| `0x7004cd02b0` | release helper identical to `0x7004ccbc50`: `f_7005232bb0`, `f_7004cc4130`, `f_70052331f0` and the +`0x510`... | I |
| `0x7004cd0324` | getter: returns `x0 + 0x20` | I |
| `0x7004cd032c` | fs request wrapper: builder `f_7004ccc954` then send `f_7004cca59c` with `x2` in `x20`, result pointer at... | I |
| `0x7004cd03d0` | fs request wrapper: resolver `f_7004ccdfb4` then send `f_7004cd0484`, `x3` kept in `x19`, temporary at `x2`... | I |
| `0x7004cd0474` | thunk: `x0` += 0x8 and return | I |
| `0x7004cd047c` | thunk: `x0` -= `0x18` and return | I |
| `0x7004cd0484` | `nn::fs` request with 6 indirect calls: `x5` kept in `x25`, client `LD64[x0 + 0x8]`, 16-byte argument fro... | C |
| `0x7004cd06fc` | `nn::fs` request with 8 indirect calls: `x4` in `x21`, client `LD64[x0 + 0x8]`, argument pair from LD64[x... | C |
| `0x7004cd08fc` | `nn::fs` request with 6 indirect calls: `x6` in `x26`, client `LD64[x0 + 0x8]`, argument from `LD64[x1]`; 1... | C |
| `0x7004cd0b7c` | fs service-object resolver (60 lines) for caller `0x7004cc38ac`: impl `LD64[x0 + 0x8]`, flag +`0x3a4`,... | C |
| `0x7004cd0c40` | tail-calls `f_7005232ba0` (`nn::sf::impl`) on `x0 + 0x28` | C |
| `0x7004cd0c48` | release helper, same 36-line body as `0x7004ccbc50` (`f_7005232bb0`, `f_7004cc4130`, `f_70052331f0`, +`0x510`) | I |
| `0x7004cd0cbc` | getter: returns `x0 + 0x20` | I |
| `0x7004cd0cc4` | forwarder: `x0 + 0x8` and tail-calls `f_7004cc8e34` with `x2` = 0 | I |
| `0x7004cd0cd0` | forwarder: `x0 + 0x8` and tail-calls `f_7004cc65d8` with `x2` = 1 | I |
| `0x7004cd0cdc` | forwarder: `x2` from `LD64[x1]`, `x0 + 0x8`, tail-calls `f_7004cc9e7c` with `x4` = 2 | I |
| `0x7004cd0cf4` | forwarder: `x0 + 0x8` and tail-calls `f_7004cc65d8` with `x2` = 3 | I |
| `0x7004cd0d00` | forwarder: `x0 + 0x8` and tail-calls `f_7004cc65d8` with `x2` = 4 | I |
| `0x7004cd0d0c` | forwarder: `x4` from the 16-byte value at `x3`, `x0 + 0x8`, tail-call `f_7004cd10bc` with `x6` = 5 | I |
| `0x7004cd0d24` | forwarder: `x0 + 0x8` and tail-calls `f_7004cd12b8` with `x2` = 6 | I |
| `0x7004cd0d30` | forwarder: `x2` from `LD64[x1]`, `x0 + 0x8`, tail-calls `f_7004cc9e7c` with `x4` = `0x64` | I |
| `0x7004cd0d48` | forwarder: `x0 + 0x8` and tail-calls `f_7004cc65d8` with `x2` = `0x65` | I |
| `0x7004cd0d54` | forwarder: `x0 + 0x8`, `x2` = `0x6e`, tail-call `f_7004ccc820` with `x1` unchanged | I |
| `0x7004cd0d64` | forwarder: `x0 + 0x8`, `x3` = `0x6f`, tail-call `f_7004cd13fc` with `x2` passed through | I |
| `0x7004cd0d74` | forwarder: `x0 + 0x8` and tail-calls `f_7004cccdf4` with `x2` = `0x70` | I |
| `0x7004cd0d80` | forwarder: `x4` from `LD64[x3]`, `x0 + 0x8`, tail-call `f_7004cd10bc` with `x6` = `0x71` | I |
| `0x7004cd0d98` | forwarder: `x2` from `LD64[x1]`, `x0 + 0x8`, tail-calls `f_7004cc9e7c` with `x4` = `0x72` | I |
| `0x7004cd0db0` | forwarder: `x0 + 0x8` and tail-calls `f_7004cc637c` with `x1` = `0x73` | I |
| `0x7004cd0dbc` | forwarder: `x0 + 0x8` and tail-calls `f_7004cc637c` with `x1` = `0x74` | I |
| `0x7004cd0dc8` | forwarder: `x0 + 0x8`, `x4` = `0x75`, tail-call `f_7004cd1548` with `x1` unchanged | I |
| `0x7004cd0dd8` | forwarder: `x0 + 0x8` and tail-calls `f_7004cc8e34` with `x2` = `0xc8` | I |
| `0x7004cd0de4` | forwarder: `x0 + 0x8`, `x3` = `0xc9`, tail-call `f_7004cd1690` with `x1` unchanged | I |
| `0x7004cd0df4` | forwarder: `x0 + 0x8` and tail-calls `f_7004cccdf4` with `x2` = `0xca` | I |
| `0x7004cd0e00` | forwarder: `x0 + 0x8`, `x4` = `0xcb`, tail-call `f_7004cd17d4` with `x3` passed through | I |
| `0x7004cd0e10` | forwarder: `x0 + 0x8` and tail-calls `f_7004cc637c` with `x1` = `0xcc` | I |
| `0x7004cd0e1c` | forwarder: `x0 + 0x8`, `x3` = `0xcd`, tail-call `f_7004cd192c` with `x2` passed through | I |
| `0x7004cd0e2c` | forwarder: `x3` from `LD64[x2]`, `x0 + 0x8`, `x5` = `x4`, tail-call `f_7004cd1a78` with `x6` = `0xce` | I |
| `0x7004cd0e4c` | forwarder: two 16-byte inputs (`x2` from `LD64[x1]`, `x5` from `LD64[x3]`), `x0 + 0x8`, tail-call `f_7004cd1`... | I |
| `0x7004cd0e70` | forwarder: `x2` from `LD64[x1]`, `x0 + 0x8`, tail-calls `f_7004cc9e7c` with `x4` = `0xd0` | I |
| `0x7004cd0e88` | forwarder: `x3` from `LD64[x2]`, `x0 + 0x8`, tail-call `f_7004cd1e78` with `x5` = `0xd1` | I |
| `0x7004cd0ea0` | forwarder: `x0 + 0x8`, `x1` masked to its low bit, `x2` = `0xd2`, tail-call `f_7004cd205c` | I |
| `0x7004cd0eb0` | forwarder: `x2` from `LD64[x1]`, `x0 + 0x8`, `x4` = `x3`, tail-call `f_7004cd2190` with `x5` = `0xd3` | I |
| `0x7004cd0ed0` | thunk: loads the 2-word structs at `x1` and `x3`, sets command `0xd4` and tails into `f_7004cd1c74` on th... | I |
| `0x7004cd0ef4` | thunk: command `0xd5` in `x4`, argument pair from `x1`, tails into `f_7004cce568` on the object at `x0`+0x8 | I |
| `0x7004cd0f0c` | thunk: command `0xd6`, argument pair from `x1`, tails into `f_7004cc9e7c` | I |
| `0x7004cd0f24` | thunk: passes `x1` = `0xd7` to `f_7004cc637c` after offsetting the object by 8 | I |
| `0x7004cd0f30` | thunk: command `0xd8` in `x2`, tails into `f_7004cd2378` | I |
| `0x7004cd0f3c` | thunk: command `0xd9` in `x2`, tails into `f_7004cd24b8` | I |
| `0x7004cd0f48` | thunk: command `0xda`, argument pair from `x1`, tails into the same wrapper as its `0xd6` neighbour | I |
| `0x7004cd0f60` | non-tail wrapper: loads the pairs at `x1`/`x2`/`x3`, puts command `0xdb` on the stack and calls `f_7004cd260c` | I |
| `0x7004cd0fa8` | thunk: command `0xdc` with `x2` passed through, tails into `f_7004cd192c` | I |
| `0x7004cd0fb8` | thunk: command `0xdd` with the argument pair from `x1`, tails into `f_7004cc9e7c` | I |
| `0x7004cd0fd0` | thunk: forwards `x3` as the fourth argument and command `0xde` to `f_7004cd2190` | I |
| `0x7004cd0ff0` | thunk: masks two boolean args (`x1`, `x3`) to one bit each and tails into `f_7004cd281c` with command `0xdf` | I |
| `0x7004cd1008` | thunk: command `0xe0` and the pair at `x2` go to `f_7004cd2968`, with `x4` passed as the fifth argument | I |
| `0x7004cd1028` | thunk: command `0x12c` with `x1` zero-extended, tails into `f_7004ccc820` | I |
| `0x7004cd1038` | thunk: command `0x12d`, tails into `f_7004cccdf4` | I |
| `0x7004cd1044` | thunk: same target as the `0x12c` forwarder but command `0x12e` | I |
| `0x7004cd1054` | thunk: command `0x190` to `f_7004cc637c` from the object at `x0`+0x8 | I |
| `0x7004cd1060` | thunk: next command id (`0x191`) into the same `f_7004cc637c` forwarder | I |
| `0x7004cd106c` | thunk: zero-extends `x3` and passes command `0x192` to `f_7004cd2b64` | I |
| `0x7004cd107c` | thunk: five zero-extended arguments, a masked bool in `x5` and command `0x1f4` for `f_7004cd2cbc` | I |
| `0x7004cd109c` | thunk: command `0x1f5`, tails into `f_7004ccc820` with `x1` zero-extended | I |
| `0x7004cd10ac` | adjustor only: returns `x0 + 0x8` (8-byte body, 7 lines, no call) | I |
| `0x7004cd10b4` | adjustor only: returns `x0 - 0x18` (8-byte body, 7 lines, no call) | I |
| `0x7004cd10bc` | `nn::fs` IPC wrapper (139 lines): marshals a 6-argument hipc/cmif request on the handle at `x0`+0x8,... | C |
| `0x7004cd12b8` | `nn::fs` IPC wrapper (91 lines): reads the vtable off the handle at `x0`+0x8 and sends the single arg... | I |
| `0x7004cd13fc` | `nn::fs` IPC wrapper (93 lines) taking `x3` as its argument, reached from 4 sites including `0x7004dce`... | I |
| `0x7004cd1548` | `nn::fs` IPC wrapper (91 lines) whose fourth argument `x4` is forwarded into the request | I |
| `0x7004cd1690` | `nn::fs` IPC wrapper (90 lines) with `x3` as the argument, 4 callers including `0x7004dcdff8` | I |
| `0x7004cd17d4` | `nn::fs` IPC wrapper (96 lines) with `x4` as the argument, 4 callers all in the 0x7004fb7xxx tail | I |
| `0x7004cd192c` | `nn::fs` IPC wrapper (93 lines) that receives command `0xdc` from the thunk at `0x7004cd0fa8` | I |
| `0x7004cd1a78` | `nn::fs` IPC wrapper (139 lines) that also writes out-parameters through `f_7004c9a0f0` | I |
| `0x7004cd1c74` | `nn::fs` IPC wrapper (140 lines, 516 B) taking seven arguments, the last one `x7` kept in `x23` | I |
| `0x7004cd1e78` | `nn::fs` IPC wrapper (132 lines) with the fifth argument `x5` and the out-parameter helper `f_7004c9a0f0` | I |
| `0x7004cd205c` | `nn::fs` IPC wrapper with 60 callers (86 lines): one argument in `x2`, the reply returns in `x0` | I |
| `0x7004cd2190` | `nn::fs` IPC wrapper (133 lines) with `x5` as argument plus out-parameter writes via `f_7004c9a0f0` | I |
| `0x7004cd2378` | `nn::fs` IPC wrapper (90 lines) entered with command `0xd8` from `0x7004cd0f30`, argument in `x2` | I |
| `0x7004cd24b8` | `nn::fs` IPC wrapper (95 lines) for the `0xd9` request, 63 ops elided | I |
| `0x7004cd260c` | `nn::fs` IPC wrapper (143 lines) for the `0xdb` request, seventh argument kept at `sp`+0x8 | I |
| `0x7004cd281c` | `nn::fs` IPC wrapper (92 lines) for command `0xdf`, with `x4` forwarded into the request | I |
| `0x7004cd2968` | `nn::fs` IPC wrapper (139 lines) for command `0xe0` with six arguments and the out-parameter helper | I |
| `0x7004cd2b64` | `nn::fs` IPC wrapper (96 lines) with 7 callers, `x4` as the argument | I |
| `0x7004cd2cbc` | `nn::fs` IPC wrapper (97 lines) for the `0x1f4` request, six arguments, three of them saved in `x26`-`x28` | I |
| `0x7004cd2e1c` | returns a path buffer of the fs object at `x0`+0x8: tests bit 0 of the byte at +`0x3a4` and uses the... | I |
| `0x7004cd2ee0` | tail-calls `nn::sf::impl` (`f_7005232ba0`) on the sub-object at `x0`+`0x28` | C |
| `0x7004cd2ee8` | queries `nn::sf::impl` at `x0`+`0x28`, then resolves the object at `x19`+0x8 and compares it against +`0x510` | C |
| `0x7004cd2f5c` | adjustor only: returns `x0 + 0x20` (8-byte body, 7 lines) | I |
| `0x7004cd2f64` | thunk: tails into `f_7004cd2f80` with the object at `x0`+0x8 and `x2` = 0 | I |
| `0x7004cd2f70` | adjustor only: returns `x0 + 0x8` (8-byte body) | I |
| `0x7004cd2f78` | adjustor only: returns `x0 - 0x18` (8-byte body) | I |
| `0x7004cd2f80` | `nn::fs` IPC wrapper with 63 callers (98 lines) that also closes a native handle via `nn::os::CloseN`... | C |
| `0x7004cd30dc` | `nn::fs` IPC wrapper (91 lines) taking `x4`, single caller `0x7004cc3b74` | I |
| `0x7004cd3224` | `nn::fs` IPC wrapper (94 lines) with `x4` as argument, 60 ops elided | I |
| `0x7004cd3374` | `nn::fs` IPC wrapper (130 lines) with `x4` and out-parameter writes through `f_7004c9a0f0` | I |
| `0x7004cd3550` | `nn::fs` IPC wrapper (96 lines) with `x4` as argument, 62 ops elided | I |
| `0x7004cd36a8` | `nn::fs` IPC wrapper (94 lines) taking `x3`, two callers in the same caller block | I |
| `0x7004cd37fc` | 141-line IPC wrapper whose body quotes the `std::__1` type-name "ModifierImplINS4_21DefaultProxyFil... | C |
| `0x7004cd3a00` | `nn::fs` IPC wrapper (90 lines) taking `x3`, three callers including `0x7004dcee54` | I |
| `0x7004cd3b44` | `nn::fs` IPC wrapper (93 lines) taking `x3`, 60 ops elided | I |
| `0x7004cd3c90` | `nn::fs` IPC wrapper (133 lines) with `x5` and the out-parameter helper `f_7004c9a0f0` | I |
| `0x7004cd3e78` | `nn::fs` IPC wrapper (95 lines) taking `x4`, two adjacent callers | I |
| `0x7004cd3fcc` | `nn::fs` IPC wrapper with 29 callers (88 lines): one argument in `x2` | I |
| `0x7004cd4108` | `nn::fs` IPC wrapper (136 lines) with `x5` and out-parameter writes, 98 ops elided | I |
| `0x7004cd42f8` | `nn::fs` IPC wrapper (88 lines) taking `x2`, six callers including `0x7004dd3784` | I |
| `0x7004cd4434` | `nn::fs` IPC wrapper (92 lines) taking `x3`, four callers including the thunk at `0x7004cd6290` | I |
| `0x7004cd457c` | `nn::fs` IPC wrapper (103 lines) taking `x2`, with the double vtable fetch, 71 ops elided | I |
| `0x7004cd46f0` | 131-line IPC wrapper quoting the `std::__1` type-name "21DefaultProxyFilterTagEEEvEE", three callers | C |
| `0x7004cd48d0` | `nn::fs` IPC wrapper (89 lines) taking `x3`, three callers including `0x7004dcf1b8` | I |
| `0x7004cd4a10` | `nn::fs` IPC wrapper (103 lines) taking `x2`, 71 ops elided, two callers | I |
| `0x7004cd4b84` | `nn::fs` IPC wrapper (94 lines) taking `x3`, eight callers including `0x7004fb6c88` | I |
| `0x7004cd4cd4` | `nn::fs` IPC wrapper (93 lines) taking `x3`, five callers including `0x7004fdc5a4` | I |
| `0x7004cd4e20` | `nn::fs` IPC wrapper (91 lines) taking `x2`, two callers, 59 ops elided | I |
| `0x7004cd4f68` | path getter: returns the buffer at +`0x6c` of the object at `x0`+0x8 when bit 0 of the byte at +`0x3a4`... | I |
| `0x7004cd502c` | single tail call: `nn::sf::impl` (`f_7005232ba0`) on the sub-object at `x0`+`0x28` | C |
| `0x7004cd5034` | service check: asks `nn::sf::impl` at `x0`+`0x28`, then resolves `x19`+0x8 and adds `0x510` | C |
| `0x7004cd50a8` | 8-byte adjustor: `x0 + 0x20`, no call | I |
| `0x7004cd50b0` | thunk: tails into `f_7004ccc820` with command 1 and `x1` passed through | I |
| `0x7004cd50c0` | 8-byte adjustor: `x0 + 0x8`, no call | I |
| `0x7004cd50c8` | 8-byte adjustor: `x0 - 0x18`, no call | I |
| `0x7004cd50d0` | 131-line IPC wrapper quoting "21DefaultProxyFilterTagEEEvEE", two callers including `0x7004dcc7f0` | C |
| `0x7004cd52b0` | `nn::fs` IPC wrapper (91 lines) taking `x4`, 57 ops elided | I |
| `0x7004cd53f8` | path getter (60 lines): inline flag byte at +`0x3a4` selects the buffer at +`0x6c` of the object at x... | I |
| `0x7004cd54bc` | tail-calls `nn::sf::impl` (`f_7005232ba0`) on the sub-object at `x0`+`0x28` | C |
| `0x7004cd54c4` | `nn::sf::impl` service check that then resolves the object at `x19`+0x8 with `f_7004cc4130` | C |
| `0x7004cd5538` | 8-byte adjustor: `x0 + 0x20`, no call | I |
| `0x7004cd5540` | clears the pointer at `x1`, calls `f_7004cd55a8` with `x2` = 1 and keeps the old value in `x19` on the no... | I |
| `0x7004cd558c` | thunk: command 2 to `f_7004cc637c` from the object at `x0`+0x8 | I |
| `0x7004cd5598` | 8-byte adjustor: `x0 + 0x8`, no call | I |
| `0x7004cd55a0` | 8-byte adjustor: `x0 - 0x18`, no call | I |
| `0x7004cd55a8` | `nn::fs` IPC wrapper (93 lines, 20 callers): reads the vtable slot +`0x10` of the object at `x1` and fo... | I |
| `0x7004cd56f8` | 146-line IPC wrapper (6 indirect calls) that also closes a native handle through `nn::os::CloseNat`... | C |
| `0x7004cd5908` | path getter (60 lines) for the fs object at `x0`+0x8: flag byte at +`0x3a4`, buffer at +`0x6c` | I |
| `0x7004cd59cc` | tail-calls `nn::sf::impl` (`f_7005232ba0`) on the sub-object at `x0`+`0x28` | C |
| `0x7004cd59d4` | `nn::sf::impl` service check followed by `f_7004cc4130` on `x19`+0x8 and a +`0x510` adjustment | C |
| `0x7004cd5a48` | 8-byte adjustor: `x0 + 0x20`, no call | I |
| `0x7004cd5a50` | thunk: `f_7004cc65d8` with `x2` = 0 on the object at `x0`+0x8 | I |
| `0x7004cd5a5c` | thunk: same forwarder as its neighbour but with `x2` = `0x10` | I |
| `0x7004cd5a68` | 8-byte adjustor: `x0 + 0x8`, no call | I |
| `0x7004cd5a70` | 8-byte adjustor: `x0 - 0x18`, no call | I |
| `0x7004cd5a78` | links the current thread onto the wait list at `x20`+`0x10`/+`0x18` under the mutex at `x0`+8, then unlocks | C |
| `0x7004cd5b50` | sends the fs request through `nn::sf::hipc` and waits on the deadline word at +`0x3c` via `f_7004cd5a7`... | C |

</details>
