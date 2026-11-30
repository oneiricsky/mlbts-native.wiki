_Tags: C string, symbol or import; I inferred via shape of code or call graph; H inferred via neighbours._

Region B, part 3 of 7: 3,500 functions read from their own code (945 confirmed by a string or a named callee, 2,540 inferred from the operations, 15 guesses). The roles are unverified; the audit is on [Read roles](Read-roles).

Rows are in address order, folded in 256 KB bands. The columns are the address, the role in plain words, and the tag that records what the reader relied on.

<details>
<summary><code>0x7000840000</code> to <code>0x700087ffff</code> · 12 functions</summary>

| Address | Role | Tag |
|---|---|---|
| `0x700087f88c` | `+0x8` adjuster thunk into `f_70008798e0` with the flag in `x3` bit 0 | I |
| `0x700087f8a0` | `+0x8` adjuster thunk into `f_70008799a0` | I |
| `0x700087f8b0` | `+0x8` adjuster thunk into `f_7000879a50` | I |
| `0x700087f8c0` | re-inserts an entry into the `+0x58` tree, tails `f_70008799a0` | I |
| `0x700087fa6c` | shared `+0x8` adjuster into `f_70008798e0` with the flag mask (two callers) | I |
| `0x700087fa80` | shared `+0x8` adjuster into `f_70008799a0` (two callers) | I |
| `0x700087fa90` | destroys the sub-tree at `+0x8` and clears `+0x20` | I |
| `0x700087fac0` | rebuilds entry lists, freeing stale nodes with `f_70008773bc` | I |
| `0x700087fecc` | forwards to `f_700087fa6c` then tails `f_70008798e0` | I |
| `0x700087ff1c` | forwards to `f_700087fa80` then inserts the `+0x30` sub-object | I |
| `0x700087ff50` | forwards to `f_700087fa90` then inserts the `+0x30` sub-object | I |
| `0x700087ff84` | inserts a node and stores it at `+0x410`, freeing the old | I |

</details>
<details>
<summary><code>0x7000880000</code> to <code>0x70008bffff</code> · 1,075 functions</summary>

| Address | Role | Tag |
|---|---|---|
| `0x70008800bc` | adds `x2` to the counter at `+0x8` | I |
| `0x70008800d4` | subtracts `x1` from the counter at `+0x8` | I |
| `0x70008800ec` | adds `x1` to the counter at `+0x8` | I |
| `0x7000880104` | copies a name with strncpy into a node and reinserts it | C |
| `0x70008801a8` | `+0x8` adjuster into `f_70008798e0`, option-menu widget variant | I |
| `0x70008801bc` | `+0x8` adjuster into `f_70008799a0`, option-menu widget variant | I |
| `0x70008801cc` | `+0x8` adjuster into `f_7000879a50`; one trap site in the body | I |
| `0x70008801e0` | re-inserts an entry with a new key via `f_7000879af4` | I |
| `0x7000880408` | `+0x8` adjuster into `f_70008798e0`, another option widget's entry | I |
| `0x700088041c` | `+0x8` adjuster into `f_70008799a0`, another option widget's entry | I |
| `0x700088042c` | `+0x8` adjuster into `f_7000879a50` with one trap site | I |
| `0x7000880440` | re-inserts an entry with a new key via `f_7000879af4` | I |
| `0x700088061c` | `+0x8` adjuster into `f_70008798e0` (bit-0 flag in `x3`) | I |
| `0x7000880630` | `+0x8` adjuster into `f_70008799a0` | I |
| `0x7000880640` | `+0x8` adjuster into `f_7000879a50` | I |
| `0x7000880650` | re-inserts an entry with a new key via `f_7000879af4` | I |
| `0x700088089c` | stores a 16-bit size and pointer into a small out struct | I |
| `0x7000880960` | forwards to `f_700087542c` then inserts via `f_70008799a0` | I |
| `0x7000880a1c` | forwards to `f_7000875430` then inserts the `+0x18` sub-object | I |
| `0x7000880ad0` | rebuilds the entry tables, re-inserting each node | I |
| `0x7000881114` | forwards to `f_7000875370` then inserts via `f_70008798e0` | I |
| `0x7000881198` | forwards to `f_700087542c` then inserts via `f_70008799a0` | I |
| `0x7000881224` | forwards to `f_7000875430` then inserts the `+0x10` sub-object | I |
| `0x70008812a0` | re-inserts an entry, updating the `+0x58` and `+0x60` trees | I |
| `0x7000881580` | adds `x2` to the counter at `+0x8` | I |
| `0x7000881598` | subtracts `x1` from the counter at `+0x8` | I |
| `0x70008815b0` | adds `x1` to the counter at `+0x8` | I |
| `0x70008815c8` | forwards an entry to `f_700087acd0` to reinsert it | I |
| `0x700088168c` | tests the `+0x8` cursor and calls `f_700089ff88` on a hit | I |
| `0x700088170c` | empty function, 5 lines: 4-byte body, nothing for caller `0x70008824e0` | I |
| `0x7000881710` | empty function, 5 lines: 4-byte body, nothing for caller `0x7000882770` | I |
| `0x7000881714` | dispatches a keyed lookup to `f_700089cf04` and `f_700089fb40` | I |
| `0x70008818a8` | empty function, 5 lines: 4-byte body, nothing for caller `0x70008820e0` | I |
| `0x70008818ac` | empty function, 5 lines: 4-byte body, nothing for caller `0x70008824e0` | I |
| `0x70008818b0` | empty function, 5 lines: 4-byte body, nothing for caller `0x7000882770` | I |
| `0x70008818b4` | tests the `+0x1` flag then calls `f_700089f7f0` | I |
| `0x700088192c` | `+0x8` adjuster into `f_70008798e0`, another option-list widget's entry | I |
| `0x7000881940` | `+0x8` adjuster into `f_70008799a0`, another option-list widget's entry | I |
| `0x7000881950` | `+0x8` adjuster into `f_7000879a50`, another option-list widget's entry | I |
| `0x7000881960` | inserts a keyed entry into the `+0x58` and `+0x60` tables | I |
| `0x7000881b40` | clamps the cursor at `+0x8` by the 16-bit limit at `+0x2` | I |
| `0x7000881b90` | subtracts `x1` from the cursor at `+0x8` when under the `+0x2` limit | I |
| `0x7000881be0` | adds `x1` to the cursor at `+0x8` when under the `+0x2` limit | I |
| `0x7000881c24` | forwards the 32-bit key at `+0x4` to `f_700089ba20` | I |
| `0x7000881c70` | stores the computed value at `+0x10` then tails `f_7000881f70` | I |
| `0x7000881cf0` | forwards to `f_7000881ff0` when the 16-bit count at `+0x2` is set | I |
| `0x7000881d80` | advances `+0x10` by `x2` then tails `f_7000882070` | I |
| `0x7000881df0` | looks up the entry at `+0x18` and re-registers it via `f_700089b850` | I |
| `0x7000881f70` | wrapper: forwards two pointers to `f_70008820e0` | I |
| `0x7000881ff0` | wrapper: forwards two pointers to `f_70008824e0` | I |
| `0x7000882070` | wrapper: forwards two pointers to `f_7000882770` | I |
| `0x70008820e0` | inserts an entry: allocates via `f_70008829fc` and links with `f_70007da734` | I |
| `0x70008824e0` | removes an entry, shrinking the count with `f_700087a28c` | I |
| `0x7000882770` | grows an entry, adding to the count with `f_700087a2a4` | I |
| `0x70008829fc` | empty function, 5 lines: 4-byte body, nothing for caller `0x70008820e0` | I |
| `0x7000882a00` | empty function, 5 lines: 4-byte body, nothing for caller `0x70008824e0` | I |
| `0x7000882a04` | empty function, 5 lines: 4-byte body, nothing for caller `0x7000882770` | I |
| `0x7000882a08` | reads the `+0x28` pointer via `f_70008767b4` into `f_70008a2a00` | I |
| `0x7000882b00` | advances the cursor at `+0x8` by `x8` then tails `f_7000882dc0` | I |
| `0x7000882b38` | relinks the `+0x8` array via `f_7000882e60` then subtracts `x1` | I |
| `0x7000882b88` | adds `x2` to the pointer at `+0x8`, tails `f_7000882ee0` | I |
| `0x7000882bc0` | walks children via `f_7000879af4` and relinks each with `f_700088af90` | I |
| `0x7000882dc0` | walks the `+0x10` vector elements through `f_70008798e0` and `f_70008820e0` | I |
| `0x7000882e60` | rebases `x1` elements of stride `0x28` by subtracting `x2` | I |
| `0x7000882ee0` | rebases `x1` elements of stride `0x28` by adding `x2` | I |
| `0x7000882f60` | adds `x2` to arrays `+0x8`/`+0x10` and fields `+0x18`/`+0x20` | I |
| `0x7000883080` | subtracts `x2` from arrays `+0x8`/`+0x10` and fields `+0x18`/`+0x20` | I |
| `0x7000883180` | subtracts `x1` from arrays `+0x8`/`+0x10` and fields `+0x18`/`+0x20`, tails `f_7000883e1c` | I |
| `0x7000883280` | relinks a whole screen graph, dispatching per node type to many fixups | I |
| `0x7000883c9c` | setter storing `x1` into the 32-bit field at `+0x28` and returning 0 (no callers) | I |
| `0x7000883ca8` | deleting destructor of a 3-slot vtable (`0x700218e8e8` slot 1): tail-calls free | C |
| `0x7000883cac` | pointer-to-member call thunk: adds (`x9`>>1) to `x0` and loads the target from the vtable when bit 0... | I |
| `0x7000883cc8` | computes `+0x30` by a virtual call on the object at `+0x28` | I |
| `0x7000883d10` | deleting destructor of the sibling 3-slot vtable (`0x700218e910` slot 1): tail-calls free | C |
| `0x7000883d14` | second pointer-to-member thunk for the sibling vtable: same (`x9`>>1) adjustment and vtable load, t... | I |
| `0x7000883d30` | slot-261 detach: unlinks the node at `[x20+0x9b0]` by relinking its `+0x10`/`+0x0` pointers after f_700... | I |
| `0x7000883e14` | empty function, 5 lines: 4-byte body, nothing for caller `0x7000882f60` | I |
| `0x7000883e18` | empty function, 5 lines: 4-byte body, nothing for caller `0x7000883080` | I |
| `0x7000883e1c` | empty function, 5 lines: 4-byte body, nothing for caller `0x7000883180` | I |
| `0x7000883e20` | adds `x2` to the pointer at `+0x8` when both are non-null | I |
| `0x7000883e38` | subtracts `x1` from the pointer at `+0x8` when non-null | I |
| `0x7000883e50` | adds `x1` to the pointer at `+0x8` when non-null | I |
| `0x7000883e68` | resolves the `+0xc` child via `f_700088aea0`, relinks with `f_700088af90` | I |
| `0x7000883f74` | empty function, 5 lines: 4-byte body, nothing for caller `0x70008820e0` | I |
| `0x7000883f78` | empty function, 5 lines: 4-byte body, nothing for caller `0x70008824e0` | I |
| `0x7000883f7c` | empty function, 5 lines: 4-byte body, nothing for caller `0x7000882770` | I |
| `0x7000883f80` | clears `+0x4`, looks up the entry via `f_700088aef0`, relinks children | I |
| `0x70008840ac` | `+0x8` adjuster into `f_70008798e0` (bit-0 flag forwarded) | I |
| `0x70008840c0` | `+0x8` adjuster into `f_70008799a0` | I |
| `0x70008840d0` | `+0x8` adjuster into `f_7000879a50` | I |
| `0x70008840e0` | relinks the `+0x0`/`+0x8`/`+0x20` fields, resolving children via `f_700088af40` | I |
| `0x70008842b0` | adds `x2` to the `+0x10` array, `+0x18` and `+0x20`, tails `f_7000875370` | I |
| `0x7000884370` | subtracts `x1` from the `+0x10` array, `+0x18` and `+0x20`, tails `f_700087542c` | I |
| `0x7000884410` | adds `x1` to the `+0x10` array, `+0x18` and `+0x20`, tails `f_7000875430` | I |
| `0x70008844b0` | substitutes the "`<VALUE>`" placeholder in a template string, comparing tags with strcasecmp and... | C |
| `0x700088478c` | sets bit 0 of the byte at `+0x1` | I |
| `0x70008847a0` | empty function, 5 lines: 4-byte body, nothing for caller `0x70008820e0` | I |
| `0x70008847a4` | empty function, 5 lines: 4-byte body, nothing for caller `0x70008824e0` | I |
| `0x70008847a8` | empty function, 5 lines: 4-byte body, nothing for caller `0x7000882770` | I |
| `0x70008847ac` | probes `x4` with `f_70008bc930` then the `0x70013402e0` and `0x70013403f0` handlers | I |
| `0x700088483c` | empty function, 5 lines: 4-byte body, nothing for caller `0x70008820e0` | I |
| `0x7000884840` | empty function, 5 lines: 4-byte body, nothing for caller `0x70008824e0` | I |
| `0x7000884844` | empty function, 5 lines: 4-byte body, nothing for caller `0x7000882770` | I |
| `0x7000884848` | tests byte `+0x1` then dispatches `x4` through `f_70008bc930` | I |
| `0x70008848e0` | empty function, 5 lines: 4-byte body, nothing for caller `0x70008820e0` | I |
| `0x70008848e4` | empty function, 5 lines: 4-byte body, nothing for caller `0x70008824e0` | I |
| `0x70008848e8` | empty function, 5 lines: 4-byte body, nothing for caller `0x7000882770` | I |
| `0x70008848ec` | initialises an option entry, calling `f_700088fec0` and memset on its buffers | I |
| `0x7000884b14` | `+0x8` adjuster into `f_70008798e0`, the last of the option-menu thunk set | I |
| `0x7000884b28` | null-safe interface adjuster: adds 0x8 to `x0` and tail-calls `f_70008799a0`; 16-byte thunk | I |
| `0x7000884b38` | same adjuster shape for the next interface slot: `x0 + 0x8` then tail-call `f_7000879a50` | I |
| `0x7000884b50` | relinks a node list, calling `f_7000804220` and `f_7000834db4` per subtype | I |
| `0x7000884d50` | adjuster thunk to `f_70008798e0` that also masks `x3` to one bit, the bool flag argument | I |
| `0x7000884d64` | 16-byte forwarder adding 0x8 to `x0` before `f_70008799a0`; a second slot over the same helper | I |
| `0x7000884d74` | 16-byte interface thunk: `x0 + 0x8` then tail-call `f_7000879a50` | I |
| `0x7000884d84` | relinks the `+0x8` vector through `f_70008798e0` then `f_7000879a50` | I |
| `0x7000884d8c` | 20-byte thunk to `f_70008798e0` keeping `x3` as a masked single-bit flag | I |
| `0x7000884da0` | `f_70008799a0` forwarder with the `+0x8` this-pointer adjust; 16 bytes | I |
| `0x7000884db0` | `f_7000879a50` forwarder after adding 0x8 to the this pointer | I |
| `0x7000884dc0` | relinks the `+0x8`/`+0x10` list nodes, rebasing each `+0x410` by the delta | I |
| `0x7000884f68` | relinks `+0x8`/`+0x10` then tails `f_7000875370` | I |
| `0x7000885004` | relinks the `+0x18` vector through `f_70008799a0` then `f_700087542c` | I |
| `0x7000885070` | relinks the `+0x18` vector through `f_7000879a50` then `f_7000875430` | I |
| `0x70008850e0` | relinks a node, following the `+0xdb0` sublist via `f_70007f9450` | I |
| `0x70008852a0` | relinks the `+0x8` pointer then tails `f_70008798e0` | I |
| `0x7000885308` | relinks `+0x8` and `+0x10` via `f_700087542c` then `f_70008799a0` | I |
| `0x700088535c` | adds `x19` to the pointer at `+0x8`, tails `f_7000879a50` | I |
| `0x70008853b0` | relinks a node, reading the 16-bit field at `+0xd2` | I |
| `0x7000885588` | tests the `+0x1` flag then relinks via `f_7000875370` | I |
| `0x7000885624` | relinks the `+0x18` vector with `f_70008799a0` and `f_700087542c` | I |
| `0x7000885690` | relinks the `+0x18` vector with `f_7000879a50` and `f_7000875430` | I |
| `0x7000885700` | relinks a node, following the `+0xdb0` sublist via `f_7000800fc0` | I |
| `0x70008858c0` | relinks the `+0x8` pointer then tails `f_70008798e0` | I |
| `0x7000885928` | relinks `+0x8` and `+0x10` via `f_700087542c` then `f_70008799a0` | I |
| `0x700088597c` | adds `x19` to the pointer at `+0x8`, tails `f_7000879a50` | I |
| `0x70008859d0` | relinks a node, reading the 16-bit field at `+0xec` | I |
| `0x7000885ba8` | relinks the `+0x8` child then tails `f_7000875370` | I |
| `0x7000885c14` | relinks the `+0x8` child, then `f_700087542c` on `+0x20` | I |
| `0x7000885c64` | relinks the `+0x8` child, then `f_7000875430` on `+0x20` | I |
| `0x7000885cb0` | relinks a node, calling `f_70008447e0` on its `+0x8` sublist | I |
| `0x7000885e68` | fourth `f_70008798e0` adjuster thunk: `x0 + 0x8` and `x3` masked to bit 0 | I |
| `0x7000885e7c` | `f_70008799a0` forwarder that skips the `+0x8` base when the object pointer is null | I |
| `0x7000885e8c` | 20-byte `f_7000879a50` forwarder with the `+0x8` adjust; one trap site | I |
| `0x7000885ea0` | relinks a node with a virtual dispatch and stores byte `+0x82` | I |
| `0x70008860f0` | 20-byte thunk passing `x0 + 0x8` and the masked `x3` flag to `f_70008798e0` | I |
| `0x7000886104` | plain 16-byte forwarder to `f_70008799a0` after the `+0x8` interface adjust | I |
| `0x7000886114` | 28-byte forwarder to `f_7000879a50`; body carries 3 unreachable trap sites | I |
| `0x7000886130` | relinks the `+0x8`/`+0x10` list nodes, rebasing `+0x410` and `+0x38` | I |
| `0x70008862d8` | relinks the `+0x28` child, then `f_70008798e0` on `+0x10` | I |
| `0x700088636c` | relinks the `+0x28` child, then `f_70008799a0` on `+0x10` | I |
| `0x70008863cc` | relinks the `+0x28` child, then `f_7000879a50` on `+0x10` | I |
| `0x7000886428` | empty body, returns immediately | H |
| `0x7000886430` | relinks the `+0x28` child and reads the byte at `+0x3c` | I |
| `0x70008864c4` | relinks the `+0x28` child via `f_700087a28c` and `f_70008799a0` | I |
| `0x7000886524` | relinks the `+0x28` child via `f_700087a2a4` and `f_7000879a50` | I |
| `0x7000886580` | relinks the `+0xa8` child table, calling per-type fixups | I |
| `0x7000886b04` | thunk: adds 0x8 to `x0`, masks `x3` to a bool, tail-calls `f_70008798e0` | I |
| `0x7000886b18` | 16-byte `f_70008799a0` forwarder with the usual `+0x8` this adjustment | I |
| `0x7000886b28` | 24-byte `f_7000879a50` forwarder; two trap sites after the return | I |
| `0x7000886b40` | relinks a node after comparing the `+0x0` pointer with `x20` | I |
| `0x7000886ca0` | creates the `+0x7b0` object with operator new when absent | C |
| `0x7000886d10` | reads `+0x7b0` into the out-pointer, returns 1 when non-zero | I |
| `0x7000886d40` | builds an `ActionShots` graphic: resolves the platform ART/`ActionShots`/`ActionGeneric` path and loads... | C |
| `0x7000886e40` | second `ActionShots` loader: same `ActionGeneric` art path, keyed off the third argument `x2` | C |
| `0x7000886ee4` | returns a pointer into the table reached from `+0x8b8` | I |
| `0x7000886f2c` | packs entry `x1` bytes into 32 bits, `0xffffffff` when missing | I |
| `0x7000886fc4` | gathers the `+0x698` stat fields into a value | I |
| `0x700088717c` | packs entry `x1` bytes, defaulting to index 1 | I |
| `0x7000887214` | validates entry `x1` and forwards to `f_7000887320` | I |
| `0x7000887320` | computes a scaled value from entry `x1` using sqrt and powf | I |
| `0x70008875ec` | returns the packed value for entry `x1`, else zero | I |
| `0x70008876d0` | returns the packed value for entry `x1`, one as default | I |
| `0x70008877b4` | packs entry `x1` using the `+0xa` flag, zero default | I |
| `0x7000887898` | packs entry `x1` using the `+0xa` flag, one default | I |
| `0x700088797c` | packs the `+0xb` and `+0xc` flags of entry `x1` | I |
| `0x7000887ac8` | converts two bytes to floats and calls `f_7000887f68` | I |
| `0x7000887b78` | packs the `+0xc` flag of entry `x1` with `f_7000887f68` | I |
| `0x7000887cc4` | returns table`[x1]` from the global at `+0xca0` or `+0xca8`, else -1 | I |
| `0x7000887d48` | stores one word in two table slots when the flag is clear | I |
| `0x7000887d88` | stores two different words into two table slots | I |
| `0x7000887dc8` | converts the bytes of `x0` to floats and calls `f_7000887f68` | I |
| `0x7000887e98` | converts the bytes of `x0` to floats and calls `f_7000887f68` | I |
| `0x7000887f68` | evaluates a power curve with powf and stores the float | C |
| `0x7000888380` | seeds the `+0x7f4` sub-object with the doubles `0x4040000000000000` and `0x4000000000000000` and relink... | I |
| `0x70008884c0` | relocation fixup: rebases the self-relative pointers at `x2+0x18` and `x2+0x20` onto the base `x2+0x10` | I |
| `0x70008884e8` | empty function, 5 lines: prologue and return only (vtable `0x700218e938` slot 3) | I |
| `0x70008884ec` | formats the `GameColors` asset path then tail-calls `f_7000888524` to load that colour table | C |
| `0x7000888524` | loads and parses the `GameColors` table: snprintf path, `AssetBinder` lookup, operator new for the... | C |
| `0x7000888714` | returns the object at `+0x8b8` through `x0`, true when non-zero | I |
| `0x7000888744` | indexes the `+0x8` array, falling back to the global at `+0xcf0` | I |
| `0x7000888768` | returns the 32-bit field at `+0x0` of 16-byte element `x1` | I |
| `0x70008887a4` | returns the 32-bit field at `+0x4` of 16-byte element `x1` | I |
| `0x70008887e0` | tests whether field `+0x9` of element `x1` equals 1 | I |
| `0x700088880c` | tests whether field `+0xa` of element `x1` equals 1 | I |
| `0x7000888838` | tests whether field `+0x9` of element `x1` equals 2 | I |
| `0x7000888864` | tests whether field `+0xa` of element `x1` equals 2 | I |
| `0x7000888890` | tests whether field `+0x9` of element `x1` equals 3 | I |
| `0x70008888bc` | tests whether field `+0xa` of element `x1` equals 3 | I |
| `0x70008888e8` | reads byte `+0xb` of element `x1` and tests it against zero | I |
| `0x7000888934` | reads byte `+0xc` of element `x1` then tails `f_70005b19d0` | I |
| `0x7000888980` | deleting destructor: tail call to operator delete | C |
| `0x7000888984` | empty function, 5 lines: prologue and return only; one call site at `0x70008986c8` | I |
| `0x7000888988` | empty no-op stub with 14 call sites, a UI hook nobody implements | I |
| `0x700088898c` | second empty no-op stub, 15 call sites, placed right after `0x7000888988` | I |
| `0x7000888990` | empty body, returns immediately | H |
| `0x70008889a0` | empty body, returns immediately | H |
| `0x70008889b0` | returns 0 | I |
| `0x70008889c0` | calls `f_70008b8580` and `f_700055d2f4` with a `0x923` offset | I |
| `0x70008889d0` | registers the `UI Engine Mem Pool` allocator with the pool manager (third argument 1) | C |
| `0x7000888a10` | calls `f_70008b8570` then the `f_700055cb10` handler | I |
| `0x7000888a30` | returns 0 | I |
| `0x7000888a40` | empty body, returns immediately | H |
| `0x7000888a48` | empty function, 5 lines: 260 call sites, so it is a no-op interface slot | I |
| `0x7000888a4c` | second empty 260-caller no-op, adjacent to `0x7000888a48` | I |
| `0x7000888a50` | empty function, 5 lines: 11 call sites under the options screens | I |
| `0x7000888a54` | empty function, 5 lines: 5 call sites | I |
| `0x7000888a58` | empty function, 5 lines: 9 call sites including `0x700088ad54` | I |
| `0x7000888a5c` | empty function, 5 lines: 22 call sites | I |
| `0x7000888a60` | returns 0 | I |
| `0x7000888a70` | empty body, returns immediately | H |
| `0x7000888a80` | empty body, returns immediately | H |
| `0x7000888a90` | empty body, returns immediately | H |
| `0x7000888aa0` | empty body, returns immediately | H |
| `0x7000888ab0` | empty body, returns immediately | H |
| `0x7000888ac0` | returns the constant data pointer `0x7001c7c29` | I |
| `0x7000888ad0` | builds the `kUIEventEnter%d` event name for a screen change, indexing the `+0x7e0` table and return... | C |
| `0x7000888ba0` | empty body, returns immediately | H |
| `0x7000888bb0` | one-line forwarder to `f_7000888bc0`, the `ALT_SELECTION_STR` action descriptor builder | C |
| `0x7000888bc0` | fills a UI action descriptor from the object at `x1+0xcc0` with `TITLE`, `BODY`, `SELECTION_STR` an... | C |
| `0x7000888c88` | virtual dispatch thunk: jumps to the method at vtable `+0x60` of the object in `x0` | I |
| `0x7000888cb4` | layout and paint pass for the selection box: formats the "`^b2^ %s`" label and lays out the rows | C |
| `0x7000888ed0` | formats a message with vsnprintf and clears byte `+0x43` | C |
| `0x7000888f54` | constructs the `0x7f0`-byte widget: sets `+0x8` to one, clears `+0x7e0` | I |
| `0x7000888fa4` | pure forwarder: tail-calls `f_70008a6f34` with the arguments unchanged | I |
| `0x7000888fa8` | constructor of the selection box: builds the `SelectionBoxTable` table and sets the `+0x7f5` byte | C |
| `0x700088901c` | resets the widget: clears `+0x7e8` and releases the `+0x18` entry | I |
| `0x7000889060` | completion handler: when `+0x7d9` is set and the `+0x7b0` object exists, dispatches the... | C |
| `0x70008890c8` | clamps the counter at `+0x7f4` to `x4`-1 and rewrites the mask at `+0x7f0` when it changed | I |
| `0x70008890f4` | calls the virtual method at `+0x20` then stores `+0x1bc` | I |
| `0x7000889138` | copies the `0x7c0`-byte selection-box state into the clone at `x0+0x20` with memcpy | C |
| `0x7000889144` | byte getter: returns 1 when the flag at `+0x7d6` is non-zero, else 0 | I |
| `0x7000889154` | byte getter for the `+0x20` flag of a small object; returns 0 or 1 | I |
| `0x7000889164` | maps `x1` in 0..4 into the table at `0x7001d8b924`, tails `f_70004ba07c` | I |
| `0x7000889190` | looks a `SelBoxComplete` item up by name with strcasecmp over the `+0x7e0` list, then dispatches it | C |
| `0x7000889388` | zeroes the `0x790`-byte region and clears `+0x798` through `+0x7a8` | C |
| `0x70008893e0` | copies a string into the `+0x790` buffer and stores length `+0x7b4` | C |
| `0x7000889620` | copies the string at `+0x68` into the widget buffer, then `f_70008893e0` | C |
| `0x7000889788` | zeroes `0x40` bytes then copies `x1` into the buffer with strncpy | C |
| `0x70008897a8` | copies `0x40` bytes into the buffer and sets the `+0x7b0` header | C |
| `0x7000889834` | reads `+0x7e0` into the out-pointer and returns one when non-zero | I |
| `0x7000889858` | vtable slot 16 forwarder: tail-calls `f_70008a8954` | I |
| `0x700088985c` | constant getter: returns 0 (8-byte body, vtable `0x7002181268` slot 17) | I |
| `0x7000889864` | empty function, 5 lines: prologue and return only (vtable slot 18 of the movie widget) | I |
| `0x7000889868` | replaces the entry at `+0xce8`, allocating with operator new | C |
| `0x70008898c4` | reads the object at `+0x9d8` into the out-pointer | I |
| `0x70008898e8` | releases the object at `+0x9d8`, decrementing its `+0x8` count | C |
| `0x7000889944` | initialises a `0x7e84`-byte object with memset | C |
| `0x7000889970` | empty function, 5 lines: prologue and return only; called only by `0x7000889974` | I |
| `0x7000889974` | one-line forwarder to the empty stub `f_7000889970` | I |
| `0x7000889978` | clears the `+0x7e90` ring entry when its byte `+0x2` is set | I |
| `0x7000889a00` | advances the `+0x7e90` ring index and zeroes `0x7d8` bytes | C |
| `0x7000889a60` | copies ring slots at `+0x7e90` and keeps their count | C |
| `0x7000889b88` | tests the `+0x7e91` key against `x1` | I |
| `0x7000889bbc` | clears the `+0x7e91` key with memset | C |
| `0x7000889c18` | copies the `+0x7e90` record and forwards to `f_70018b7cf0` and `f_70018b8590` | C |
| `0x7000889cd0` | registers the `UI_DOWNLOAD` cache with `0xfa0` entries and 3 sub-tables | C |
| `0x7000889cf0` | path join helper: appends the name at `+0x9e0` to a base path and tail-calls `f_70018b8590` | C |
| `0x7000889d00` | forwards to `f_7000548d80` then `f_70018b7c90` at `+0x9e0` | I |
| `0x7000889d30` | builds the cache path with `f_70018b82e0` and `f_70018b805c` | I |
| `0x7000889db0` | forwards the cache key to `f_70018b8810` | I |
| `0x7000889de0` | null-safe wrapper: calls `f_7000548d80` then passes the result plus the `+0x9e0` offset to `f_70018b8480` | I |
| `0x7000889e10` | sprintf wrapper: writes the formatted text into the `+0x9e0` buffer of the object at `x0` | C |
| `0x7000889e60` | resolves the `+0x9e0` key through the LRUCache helper, then tail-calls `f_70000001d0` with the `+0xcf8`... | C |
| `0x7000889e9c` | zeroes the `+0x4200` stat block and stores `x1` at `+0x4200` | C |
| `0x7000889f4c` | copies the `+0x4200` through `+0x4298` stat fields from `x1` | C |
| `0x700088a094` | returns the 64-bit field at `+0x4208` through `x1` | I |
| `0x700088a0a8` | returns the 64-bit field at `+0x4210` through `x1` | I |
| `0x700088a0bc` | returns the 64-bit field at `+0x4200` through `x1` | I |
| `0x700088a0e0` | returns the 64-bit field at `+0x4218` through `x1` | I |
| `0x700088a0f4` | returns the 64-bit field at `+0x4220` through `x1` | I |
| `0x700088a108` | returns the 64-bit field at `+0x4228` through `x1` | I |
| `0x700088a11c` | returns the 64-bit field at `+0x4230` through `x1` | I |
| `0x700088a130` | returns the 64-bit field at `+0x4238` through `x1` | I |
| `0x700088a144` | returns the 64-bit field at `+0x4240` through `x1` | I |
| `0x700088a158` | returns the 64-bit field at `+0x4248` through `x1` | I |
| `0x700088a16c` | returns the 64-bit field at `+0x4250` through `x1` | I |
| `0x700088a180` | returns the 64-bit field at `+0x4258` through `x1` | I |
| `0x700088a194` | returns the 64-bit field at `+0x4260` through `x1` | I |
| `0x700088a1a8` | returns the 64-bit field at `+0x4268` through `x1` | I |
| `0x700088a1bc` | returns the 64-bit field at `+0x4270` through `x1` | I |
| `0x700088a1d0` | returns the 64-bit field at `+0x4278` through `x1` | I |
| `0x700088a1e4` | clears the `0x4200`-byte table and the count byte at `+0x42a1` | C |
| `0x700088a1f8` | returns the 8-byte entry `x1` and its `+0x200` record, bounds from `+0x42a1` | I |
| `0x700088a264` | appends `x1` at index count and clears its `+0x200` record | I |
| `0x700088a310` | copies the `0x100`-byte record at `+0x200` selected by `x1` | C |
| `0x700088a3e8` | returns the 64-bit field at `+0x4280` through `x1` | I |
| `0x700088a3fc` | stores `x1` at `+0x4288` and at `+0x410` of the `+0x4200` object | I |
| `0x700088a410` | links `+0x3f0` and sets byte `+0x42a2` from the `+0x26` flags | I |
| `0x700088a4b0` | fills the `+0x560` stat block from the `+0x4200` through `+0x4260` fields | I |
| `0x700088a828` | copies `+0x4208` into `+0x3f0` of the object at `+0x4200` | I |
| `0x700088a83c` | compares the `+0x42a0` version byte and resets a global flag | I |
| `0x700088a8c4` | returns the 64-bit field at `+0x4200` through `x1` | I |
| `0x700088a8e0` | sets up the screen node fields `+0x90` through `+0xab`, clearing vectors | I |
| `0x700088aa40` | resizes the `0xb0`-byte element vector, moving survivors and freeing the old block | I |
| `0x700088abb0` | destroys every `0xb0`-byte element and frees the `+0x0` buffer | I |
| `0x700088ac34` | clamps the `+0xa5` mode byte to 0..5, reads a `+0x510` entry | I |
| `0x700088ad54` | copies the `+0x28` record of the entry reached from `+0x4b0` | I |
| `0x700088adc0` | copies the `+0x28` record of the entry reached from `+0x4b0` | I |
| `0x700088ae2c` | copies the `+0x28` record of the entry reached from `+0x4b0` | I |
| `0x700088aea0` | finds the entry with matching `+0x20` key in the `+0x38` list | I |
| `0x700088aef0` | finds the entry with matching `+0x20` key in the `+0x38` list | I |
| `0x700088af40` | finds the entry with matching `+0x20` key in the `+0x38` list | I |
| `0x700088af90` | relinks a node: resolves the `+0x20` and `+0x18` children with `f_700088af40` | I |
| `0x700088b0ac` | forwards to `f_700088b100` twice, the second on `+0x18` | I |
| `0x700088b100` | inserts elements into the `0xb0`-byte vector, reallocating when full | I |
| `0x700088b5b0` | grows the `+0x8` vector, constructing `0xb0`-byte elements in the new block | I |
| `0x700088b710` | forwards the `+0x48` vector to `f_70008a2910` when byte `+0xab` is set | I |
| `0x700088b7a0` | forwards the `+0x48` vector to `f_7000876030` when byte `+0xab` is set | I |
| `0x700088b830` | forwards the `+0x10` field to `f_70008766b8` when byte `+0xab` is set | I |
| `0x700088b8b0` | forwards the `+0x10` field to `f_7000876d50` when byte `+0xab` is set | I |
| `0x700088b940` | two-field setter: stores `x1` at `+0x88` and `x2` at `+0x8c` | I |
| `0x700088b950` | erases elements at `x1` in the `0xb0`-byte vector, shifting the rest down | I |
| `0x700088bd90` | copies elements, constructing four sub-objects per `0xb0`-byte element | I |
| `0x700088bf30` | returns the 64-bit field at `+0x48` through `x1` | I |
| `0x700088bf54` | returns `+0x58` through `x1` when the `+0xab` flag is set | I |
| `0x700088bf80` | returns the 64-bit field at `+0x68` through `x1` | I |
| `0x700088bfa4` | returns the sum of `+0x68` and `+0x78` through `x1` | I |
| `0x700088bfd0` | stores `x1` at `+0x70` and `x2` at `+0x80` of the object at `x0` | I |
| `0x700088bfdc` | returns the sum of `+0x70` and `+0x80` through `x1` | I |
| `0x700088c008` | returns the 64-bit field at `+0x60` through `x1` | I |
| `0x700088c030` | destroys the nested `0xb0`-byte vector then frees the child object | I |
| `0x700088c0c8` | recursively frees the binary tree at `x1` | C |
| `0x700088c124` | bounds-check failure path: raises the `vector` length_error for the container at `+0x4c0` | C |
| `0x700088c140` | grows the `0xb0`-byte vector and destroys the old elements | I |
| `0x700088c300` | constructs the `+0x40` sub-object of the element via `f_700088c600` | I |
| `0x700088c600` | constructs a `0x30`-byte sub-object and registers it with `f_7000877928` | I |
| `0x700088c770` | constructs the `+0x58` sub-object of the element via `f_700088ca70` | I |
| `0x700088ca70` | constructs a `0x30`-byte sub-object and registers it with `f_7000877928` | I |
| `0x700088cbe0` | constructs the `+0x70` sub-object of the element via `f_700088cee0` | I |
| `0x700088cee0` | constructs the third slot sub-object via `f_700088d1d0` | I |
| `0x700088d1d0` | allocates a `0x30`-byte node and links it at `+0x10` | I |
| `0x700088d2b0` | constructs a `0x30`-byte sub-object and registers it with `f_7000878208` | I |
| `0x700088d420` | constructs the `+0x88` sub-object of the element via `f_700088d720` | I |
| `0x700088d720` | constructs the fourth slot sub-object via `f_700088da10` | I |
| `0x700088da10` | allocates a `0x38`-byte node and links it at `+0x10` | I |
| `0x700088db00` | constructs a `0x38`-byte sub-object and registers it with `f_70008787c8` | I |
| `0x700088dc70` | guarded lookup: skips when `LD64[x22+0x8]` null, reads `LD64[x1]` | I |
| `0x700088dd80` | iterates shared container calling `f_700088e0d0` and `f_700088c300`, compares `x4` with 1 | I |
| `0x700088e0d0` | reads pointer at `+0x8` then dispatches to `f_700088c770` and `f_700088cbe0` | I |
| `0x700088e250` | looks up element from `LD64[x1+0x8]` and stores found pointer via `x19` | I |
| `0x700088e360` | builds 64-bit double from `0x8ba3` constant, calls `f_7001c1fbf0` on this`+0xb78` | I |
| `0x700088e520` | five-line forwarder to `f_70008a6a74`; 293 call sites make it a very common UI entry point | I |
| `0x700088e530` | five-line forwarder to `f_70008a6c20`, 27 call sites | I |
| `0x700088e540` | wires a `uiExecutor` callback: reads the executor at `+0xef0`/`+0xf78` and stores a byte at `+0x1c` | C |
| `0x700088e5a0` | sets up the `+0xb68` tag string: stores the `0x4d52`/`0x290000` word at `+0x8` and the platform text poin... | C |
| `0x700088e5c8` | snprintf wrapper that formats a platform-rooted path after writing the same `0x4d52`/`0x290000` tag word | C |
| `0x700088e624` | third platform path formatter; skips when `x1` is null and returns the `+0xb78` buffer | C |
| `0x700088e6b0` | searches int array at `+0x20` while `LD16[x0+0x1e]` is nonzero | I |
| `0x700088e6e8` | returns object at global`+0xd10` through `x0` and reports non-null | I |
| `0x700088e710` | returns early when `LD64[x0+0x38]` is null, else runs 58 ops | I |
| `0x700088e824` | zeroes `0x80` bytes of object fields `+0x0` through `+0x70` | I |
| `0x700088e848` | allocates an object with operator new and initialises it via `f_700088e824` | I |
| `0x700088e8c0` | big UI asset builder (668 lines): creates `Texture` and `FontProject` assets with operator new an... | C |
| `0x700088f220` | computes element count from byte fields `+0x31`, `+0x32` and word `+0x18` | I |
| `0x700088f2a4` | computes a division ratio of table row counts, default 1.0 | I |
| `0x700088f348` | returns byte `+0x5` of table row at stride `x9`*`x10` | I |
| `0x700088f384` | returns word `+0x16` of table row chosen by `x1` low 16 bits | I |
| `0x700088f400` | returns byte `+0x4` of table row chosen by `x1` index | I |
| `0x700088f440` | returns byte `+0x5` of table row chosen by `x1` index | I |
| `0x700088f480` | returns float `+0x10` of table row, 0.0 when index invalid | I |
| `0x700088f4b8` | returns float `+0x14` of table row, 0.0 when index invalid | I |
| `0x700088f4f0` | returns float `+0x18` of table row, 0.0 when index invalid | I |
| `0x700088f528` | returns float `+0x1c` of table row, 0.0 when index invalid | I |
| `0x700088f560` | returns byte `+0x8` of table row chosen by `x1` index | I |
| `0x700088f5a0` | returns byte `+0x9` of table row chosen by `x1` index | I |
| `0x700088f5e0` | compares a row float and returns 0 or 1 boolean | I |
| `0x700088f628` | resolves a table row and writes the resulting pointer to `x2` | I |
| `0x700088f680` | computes 24-byte element count of vector at `+0x20` | I |
| `0x700088f7b0` | walks 24-byte-element vector at `+0x20` and returns LD32 of element | I |
| `0x700088f864` | clears three out floats then scales one by row stride | I |
| `0x700088f90c` | returns a row field and writes a float through `x2` | I |
| `0x700088f978` | recursively walks tree children `+0x0` and `+0x8`, then frees node | I |
| `0x700088f9c0` | destroys vector at `+0x0`, calling `f_700088fb50` per element | I |
| `0x700088fb50` | assigns range `x1`..`x2` into the container at this`+0x8` | I |
| `0x700088fc60` | erases one element at this`+0x8` and frees its storage | I |
| `0x700088fe28` | vector bounds check on the container at `+0x4c0` then tail-call to `f_700088fe3c` | C |
| `0x700088fe3c` | installs the `x8 + 0xad0` pointer (a vtable or table) into the object at `x0` | I |
| `0x700088fe50` | vtable slot 2: calls `f_700088e710` on the sub-object at `x2+0x10` | I |
| `0x700088fe78` | empty function, 5 lines: prologue and return only (vtable `0x700218ead0` slot 3) | I |
| `0x700088fe7c` | deleting destructor for the same interface: tail call to operator delete | C |
| `0x700088fe80` | constructor: stores global`+0xd18` vtable in `x0` and byte arg at `+0xc` | I |
| `0x700088feb8` | empty function, 5 lines: 416 call sites treat it as a no-op base hook | I |
| `0x700088febc` | unreachable trap stub, 1 `rt_udf` site: 5-line body with no operations | I |
| `0x700088fec0` | reads global pointer at `+0xc00` into `x0` and reports non-null | I |
| `0x700088fee4` | decrements LD32 at `+0x8` of global`+0xc00` object, then frees it | I |
| `0x700088ff40` | initialises large UI object: memcpy helpers then sets byte at `+0x1052` | I |
| `0x70008902a8` | sets the byte flag at `+0x1052` and returns 0 | I |
| `0x70008902bc` | constructs object: sets `+0x8`=1, clears `+0x10`, memset, calls `f_7000890954` | I |
| `0x7000890364` | destructor: destroys member at `+0x28` then tail calls `f_70008a6f34` | I |
| `0x700089038c` | adjusting destructor thunk: subtracts `0x20` from the this pointer and tail-calls the destructor f_... | C |
| `0x7000890394` | same destructor thunk with a `0x28` offset, the second base class in the object | C |
| `0x700089039c` | destructor slot without pointer adjustment: tail-calls `f_7000890364` | C |
| `0x70008903a0` | destructor thunk with the `-0x20` adjust, vtable `0x700218ec80` slot 1 | C |
| `0x70008903a8` | destructor thunk with the `-0x28` adjust, vtable `0x700218ecb8` slot 1 | C |
| `0x70008903b0` | copies a name string with strncpy/strlen and rebuilds the member | I |
| `0x700089050c` | forwards the by-value argument block on the stack to the name setter `f_70008903b0` after a `-0x28` t... | C |
| `0x7000890544` | virtual dispatch through pointer at `+0x1040`, vtable slot `+0x10` | I |
| `0x7000890590` | sets `+0x30`=`0x100`, `+0x1054`=1 and forwards to `f_7000896274` | I |
| `0x70008905a8` | argument shuffle: `x1` into `x0` and `x2` into `x1`, then tail-call `f_7000896274` | I |
| `0x70008905b4` | the same two-register shuffle into `f_7000896274` from vtable `0x700218ecb8` slot 3 | I |
| `0x70008905c0` | copies a string into `+0x102f+0x25` when flag `+0x2a` is set | I |
| `0x7000890620` | empty function, 5 lines: prologue and return only (vtable `0x700218eb38` slot 36) | I |
| `0x7000890624` | empty function, 5 lines: vtable `0x700218ec80` slot 2 | I |
| `0x7000890628` | empty function, 5 lines: vtable `0x700218eb38` slot 37 | I |
| `0x700089062c` | empty function, 5 lines: vtable `0x700218ec80` slot 3 | I |
| `0x7000890630` | empty function, 5 lines: last slot of the 39-entry vtable `0x700218eb38` | I |
| `0x7000890634` | empty function, 5 lines: last slot of the 5-entry vtable `0x700218ec80` | I |
| `0x7000890638` | measures string at `+0x30` with strlen and compares via `f_7000559cc0` | I |
| `0x700089067c` | virtual call slot `+0x20` with null args, then clears fields at `+0x38` | I |
| `0x70008906ec` | array getter: returns the `0x18`-byte element `x1` of the table at `+0xd60` | I |
| `0x7000890700` | materialises a `0x28`-byte copy of entry `x1` of the `+0xd60` array (stride `0x18`) | I |
| `0x70008907a0` | dispatches *(`x2`) virtually, then tail-calls `f_70008b8530` with the result | I |
| `0x70008907d8` | empty function, 5 lines: prologue and return only; no callers | I |
| `0x70008907dc` | unreachable trap stub, 1 `rt_udf` site: 5-line body with no operations | I |
| `0x70008907e0` | calls `f_700088feb8` then tail-calls `f_70008b8530` | I |
| `0x7000890804` | member-function-pointer thunk: rebases this from `+0x10`/`+0x20` and jumps through the resolved slot | I |
| `0x7000890820` | saves `x0` on the stack and calls `f_7001541118` | I |
| `0x7000890844` | mfp thunk with the `+0x8`/`+0x18` offsets; masks `x1` to one bit before dispatch | I |
| `0x7000890864` | allocates a `0x20`-byte node, gives it the `x8 + 0xd48` header and copies `0x10` bytes from `x19+0x8` | I |
| `0x70008908a8` | node equality test: compares the pointer at `+0x8` and the 128-bit value at `+0x10` | I |
| `0x70008908f0` | builds a record in the `+0xd60` array: the 32-bit tag `0x51e` at `+0x0`, a pair from `+0xd28` at `+0x8`, ze... | I |
| `0x7000890954` | constructor: vtable from global`+0xd70`, links new node at `+0xd78` | I |
| `0x70008909ac` | constructor sets vtable from global`+0xd70` then clears a global pointer | I |
| `0x7000890a04` | 12-byte stub testing global flag at `+0xda8` after `f_70008b8a24` | I |
| `0x7000890a10` | loads the team logos: builds the Logo, `LogoNormalMap` and `LeagueLogos` texture paths and allocates... | C |
| `0x7000890b78` | one-time loader for the `ChalkLogos` texture with the extension suffix, guarded by `__cxa_guard_acquire` | C |
| `0x7000890cb4` | the bulkier chalk-logo loader: same extension naming with 183 more ops and 5 indirect calls | C |
| `0x70008910e4` | loads the four arena uniform logos: HOME and AWAY Logo with their `LogoNormalMap` pairs | C |
| `0x700089144c` | global teardown at `+0xcc8`: frees, releases, tail-recurses into itself | I |
| `0x700089164c` | checks the `+0xda8` logo list then calls `f_7000891700` to build the `LogoNormalMap` texture | C |
| `0x7000891700` | builds the extension-suffixed normal-map name and creates the texture record with operator new | C |
| `0x7000891900` | five-line forwarder to `f_700089144c` | I |
| `0x7000891904` | looks up a CUSTOMTD_%d_%d custom-team asset, then calls `f_70008919b4` | C |
| `0x70008919b4` | builds object through `f_70008dc780` and `f_70008e0510` lookup chain | I |
| `0x7000891bd0` | alternate entry to the `f_70008919b4` custom-team lookup, clears out pointer | I |
| `0x7000891c6c` | indexes global table `+0xc50` by `x1` range 0..5, returns non-null | I |
| `0x7000891ca0` | indexes global table `+0xcc0` by `x1` range 0..6, returns non-null | I |
| `0x7000891cdc` | guarded calls to `f_700185c420` then `f_70012e8170` and `f_70012e8820` | I |
| `0x7000891d80` | formats the `CUSTOMTD` key and looks up custom-team data | C |
| `0x7000891edc` | queries `f_7001824b74` with `0x13`; result 3 calls `f_7000660de0` | I |
| `0x7000891f20` | second-stage logo loader: takes seven arguments, formats the extension-suffixed name and fills th... | C |
| `0x7000892204` | empty function, 5 lines: prologue and return only (vtable `0x700218e528` slot 0) | I |
| `0x7000892208` | tail frees the tree rooted at this`+0x8` | I |
| `0x7000892210` | returns constant 1 | I |
| `0x7000892220` | allocates a `0x18`-byte object and registers it via `f_700119c8e4` | I |
| `0x7000892350` | rebuilds list at `+0xcd0`: frees, allocates, calls `f_70008927a0` | I |
| `0x7000892620` | wraps a `f_70008927a0` lookup and reads element `+0x0` | I |
| `0x7000892660` | allocates and stores a node in the list at global`+0xce0` | I |
| `0x70008927a0` | finds list entry at `+0xcd0` by index, checking LD32 count and `+0x10` | I |
| `0x70008929e0` | looks up entry then calls `f_700058a850` and three `f_700119ca` helpers | I |
| `0x7000892a50` | looks up entry, reads element `+0x0`, calls `f_700119cb84` | I |
| `0x7000892a90` | looks up entry then calls `f_700119cc1c` on element `+0x0` | I |
| `0x7000892ae0` | movie setup: builds the `CROSS` movie path plus `.%s_srt` and `.en_srt` subtitle names and starts... | C |
| `0x7000892e94` | replaces a byte buffer with free/operator new[]/memset and logs a time range | C |
| `0x7000893190` | appends a list node at `+0xcd0` using operator new and `f_700119cb24` | I |
| `0x70008933d0` | second list-manipulation path at `+0xcd0`, guarded by LD32 count | I |
| `0x7000893620` | looks up entry and calls `f_700119cb4c` on its `+0x0` pointer | I |
| `0x7000893660` | looks up entry from stack slot -4 and calls `f_700119cb6c` | I |
| `0x70008936a0` | looks up entry and calls the `f_700119cb34` predicate on element `+0x0` | I |
| `0x70008936e0` | clears two out ints then queries an entry with `f_70008927a0` | I |
| `0x7000893740` | queries an entry and returns the 32-bit value left at `sp`-4 | I |
| `0x7000893770` | reads table `+0x680`, `x1`=`0xc4`, calls `f_7001819d80` and `f_700181a678` | I |
| `0x7000893968` | deleting destructor of the uiUtilsPoolClient interface: tail call to operator delete | C |
| `0x700089396c` | empty function, 5 lines: vtable `0x700218edb0` slot 2 | I |
| `0x7000893970` | constant getter: returns 13 (the pool kind in slot 3) | I |
| `0x7000893978` | returns the `+0xd34` base offset of the `uiUtilsPoolClient` object | C |
| `0x7000893990` | parses the clip record list with sscanf and `std::stoi` into `0x18`-byte entries | C |
| `0x7000893e2c` | vector bounds check at `+0x4c0`, then tail-call to `f_7000893e40` | C |
| `0x7000893e40` | recursively deletes tree children `+0x0` and `+0x8`, then frees each node | I |
| `0x7000893e80` | resets the record at `+0xcd8` (zeroes `+0x10` and `+0x8`) and tail-calls `f_70000001d0` | I |
| `0x7000893eb0` | formats a string with `f_7000660b6c` and copies data via `f_7000893fe0` | I |
| `0x7000893fa0` | extracts 9-bit field `+0x70`, checks range `0x5f`..`0x7c`, then formats | I |
| `0x7000893fe0` | copies data from the global`+0xcf0` container under a scope guard | I |
| `0x70008941e0` | initialises a temporary at `sp+0x18` via `f_70007accbc` and `f_70007acf5c` | I |
| `0x7000894270` | returns constant 0 | I |
| `0x7000894280` | returns constant 0 | I |
| `0x7000894290` | allocates a buffer from the global`+0xcf0` pool and calls `f_70016aa518` | I |
| `0x7000894510` | releases the pool object at `+0xcf0` via `f_70016aa518` then clears it | I |
| `0x70008946c0` | guarded memcpy of `x3` bytes into a global container | I |
| `0x70008949ac` | clears global `+0xde0` and calls the `NetworkBranding` texture loader | C |
| `0x70008949fc` | loads the `NetworkBranding` texture for ids 0 to 2 after a range check, with the extension suffix | C |
| `0x7000894b50` | guarded calls to `f_70012e8170` and `f_70012e8820` with `x1`, `x2` | I |
| `0x7000894bfc` | lazily stores `x0` into global`+0xd10` and links node pointers | I |
| `0x7000894c2c` | returns the singleton pointer at `+0xd10`, optionally writing it through `x0` | I |
| `0x7000894c50` | releases the global`+0xd10` object when its `+0x8` count drops | I |
| `0x7000894cb0` | one-line forwarder to `f_7000894cc0`, the marketplace-sell action builder | C |
| `0x7000894cc0` | fills the marketplace-sell descriptor with `SUBJECT`, `CATEGORY`, `TEXT`, `ICON` and... | C |
| `0x7000894d58` | virtual dispatch thunk through vtable `+0x60` of the object in `x0` | I |
| `0x7000894d84` | layout pass for the `is_marketplace_sell` dialog: drives `f_7000df0e34` and the text helpers over x... | C |
| `0x7000894fa0` | compares string arguments with strlen/memcmp, then calls `f_7000895024` | I |
| `0x7000895024` | constructs object: `+0x8`=1, `+0x10`=0, `+0x18`=0 from global`+0xdd8` | I |
| `0x7000895084` | tears a dialog down: walks the `+0x28` child list with 16 virtual calls, then tail-calls `f_70008a6f34` | I |
| `0x7000895234` | selects the child at `+0x28` chosen by the index byte `+0xe9` (max 15) and stores its slot at `+0xa8` | I |
| `0x7000895290` | match test against the pointer at `+0x20` and the byte at `+0x18` | I |
| `0x70008952a8` | compares counters `+0xe8` and `+0xe9` before calling `f_700089c720` | I |
| `0x70008952f0` | clamps the cursor byte `+0xe9` against `+0xe8` (limit 15) and calls `f_7000898620` | I |
| `0x70008953c0` | builds a New Message notification and appends it to the queue | C |
| `0x70008954c0` | appends an entry to the notification queue counters `+0xe8` and `+0xe9` | I |
| `0x7000895588` | inserts and moves notification entries at `+0x18` using memmove | I |
| `0x7000895890` | strtoul-parses an id and indexes slot `+0x28`+8*i for i<15 | I |
| `0x7000895980` | compares two ids and replaces the entry via `f_7000895ac0` and `f_7000895ec4` | I |
| `0x7000895ac0` | searches a sorted list using repeated memcmp key comparisons | I |
| `0x7000895ec4` | erases an element with memmove and throws basic_string on bad input | I |
| `0x7000896000` | finds an element by memcmp key in the list at `+0x8` | I |
| `0x7000896110` | constructor: memset `0x243` bytes and vtable from global`+0xe38` | I |
| `0x7000896148` | empty function, 5 lines: prologue and return only; called from `0x700000ef68` | I |
| `0x700089614c` | returns the pointer this`+0x14a` through the out pointer `x1` | I |
| `0x7000896164` | copies name strings with strncpy/memset then calls virtual slot `+0x20` | I |
| `0x7000896268` | thunk through the vtable slot at *(`x0`) + `0x20` | I |
| `0x7000896274` | range-checks the id against `0x7e` then looks up via `f_700088e6e8` | I |
| `0x70008963c0` | returns the global pointer at `+0xdc0` through out param `x0` | I |
| `0x70008963f0` | empty function, 5 lines: vtable `0x700218ef18` slot 0 | I |
| `0x70008963f4` | constant getter: returns 0 (7-line body) | I |
| `0x70008963fc` | returns 0; the 20-byte body also holds 3 unreachable trap sites | I |
| `0x7000896410` | updates a screen: reads `+0x60`, calls `f_7000897134` and `f_70008972f0` | I |
| `0x7000896830` | updates the `+0x60` delta via `f_70008971dc` and `f_7000897324` | I |
| `0x7000896c90` | adds `x20` to field `+0x60`, then updates `f_7000897278` and `f_7000897370` | I |
| `0x7000897080` | toggles the flag byte at `+0x8c` and refreshes layout via `f_70008187f0` | I |
| `0x7000897134` | switches on type byte `+0x10` (`0x85`/`0x86`) and calls `f_70008820e0` | I |
| `0x70008971dc` | switches on `+0x10` in `0x85`..`0x87`, then calls `f_70008824e0` | I |
| `0x7000897278` | accumulates `x2` into `+0x0` based on type `+0x10`, tail `f_7000882770` | I |
| `0x70008972f0` | advances pointer `+0x0` by `x8` then calls `f_70008820e0` with byte `+0xc` | I |
| `0x7000897324` | advances field `+0x0` and calls `f_70008824e0` with byte `+0xc` | I |
| `0x7000897370` | advances `+0x0` by `x1` then tails into `f_7000882770` | I |
| `0x70008973a0` | guarded scope around `f_700088a8e0` with begin/end helper pair | I |
| `0x70008974fc` | validates an index in 1..6 and writes the result to `x2` | I |
| `0x700089758c` | constructs a screen object: `+0x8`=1, clears `+0x10`..`+0x100`, calls `f_70008a2ad0` | I |
| `0x7000897844` | writes -1.0f into three float pairs at `+0x4c8`, `+0x4d0`, `+0x4d8` | I |
| `0x700089785c` | constructs a screen: strncpy name, sets `+0x3f0`/`+0x418`, calls `f_7000897bf4` | I |
| `0x7000897bf4` | copies screen state under a guard and calls `f_70007da8c0` | I |
| `0x7000897d38` | sets screen callback fields `+0x3e0`/`+0x3e8`/`+0x418` and a `+0x4e0` flag bit | I |
| `0x7000897db0` | returns field `+0x408` through the out pointer `x1` | I |
| `0x7000897dd0` | iterates the list at `+0x230`/`+0x238` under a scope guard | I |
| `0x7000897e68` | guarded lookup calling `f_70008a6ea4` and `f_70007d4d00` | I |
| `0x7000897fb0` | constructs message object: vtable global`+0xe40`, reads flags `+0x4e0` | I |
| `0x70008983a0` | updates screen state, then calls `f_7000898990` and `f_7000898ac0` | I |
| `0x7000898618` | six-line forwarder to `f_7000897fb0` | I |
| `0x7000898620` | refreshes the widget list at `+0x8`/`+0xd0` via `f_7000898990`, `f_7000898ac0` | I |
| `0x70008986c8` | builds a text element with strlen under two scope guards | I |
| `0x7000898990` | adds a widget to the list at `+0x220` via `f_70008a4040` | I |
| `0x7000898ac0` | lays out the widget list at `+0x208` and reads flag byte `+0x4e1` | I |
| `0x7000898cd0` | frees the widget at `+0x30` then calls `f_70008a4450` | I |
| `0x7000898e88` | wraps `f_70018a38a0` then calls `f_7000898ed0` with the stack value | I |
| `0x7000898ed0` | guarded widget attach via `f_70008a4340` then `f_70008a6f40` | I |
| `0x7000899050` | looks up a widget and returns its `+0x28` field through `x19` | I |
| `0x7000899100` | looks up a widget, returns `+0x28` pointer through out param | I |
| `0x70008991b0` | creates and attaches a widget via `f_70008a6e38` and `f_70008a6eec` | I |
| `0x7000899358` | tests flag bits 7 and 1 of `+0x4e0`, updates `+0x220` list | I |
| `0x7000899404` | large per-widget update calling `f_70013403f0`, `f_7001340400` and `f_70013417d0` | I |
| `0x7000899a84` | clamps `x1` into 1..7 then tails into `f_700089e150` via `f_7001340250` | I |
| `0x7000899ae4` | convenience wrapper with 108 call sites: zeroes `x3` to `x6` and tail-calls `f_700089e150` | I |
| `0x7000899af8` | clears int slots `+0x468`/`+0x480`/`+0x498` for index `x1` | I |
| `0x7000899b20` | returns `LD32[x0+0x420+4*x1]` when `x1` is at most 5 | I |
| `0x7000899b40` | returns `LD32[x0+0x438+4*x1]` when `x1` is at most 5 | I |
| `0x7000899b60` | adds or removes a widget driven by `f_7000889e9c` | I |
| `0x7000899e6c` | builds a list from global`+0xd98` using `f_70011ac764` and `f_70011ac780` | I |
| `0x700089a00c` | guarded callback chain through `f_70008b9180`, `f_70008b9198` and `f_70008b91d0` | I |
| `0x700089a100` | iterates the list at `+0x390`/`+0x398` and calls `f_700089a4d0` | I |
| `0x700089a370` | returns the first element of the list at `+0x390`/`+0x398` | I |
| `0x700089a3dc` | lookup by key through `f_70008a6e5c` in the `+0x390` list | I |
| `0x700089a470` | walks the chain at `+0xc0` and returns an element `+0x28` pointer | I |
| `0x700089a4d0` | rebuilds the list at `+0xa8` through five f_70008a6xxx helpers | I |
| `0x700089a760` | forwards the key at `x1` to the callback `+0x3e8` via `f_7000874b20` | I |
| `0x700089a7a0` | replaces a vector member using operator new/free and `f_70008a464c` | I |
| `0x700089a900` | when field `+0x3c8` is set, calls `f_7000875f50` and `f_70008a4660` | I |
| `0x700089a9c4` | returns field `+0x400` through an out param via `f_700088bfa4` and `f_700088bfdc` | I |
| `0x700089aa98` | reports whether field `+0x400` is non-null through `x1` | I |
| `0x700089aabc` | returns field `+0x3f8`, otherwise falls back to `f_700088e6e8` | I |
| `0x700089aae8` | guarded update of a widget using zeroed stack locals | I |
| `0x700089ab78` | guarded update of the container at `+0x248` | I |
| `0x700089ac04` | inserts the argument into the list `+0x230` via `f_700089ac50` | I |
| `0x700089ac50` | list insert/erase: compares `LD64[x0+0x8]` with self, frees node | I |
| `0x700089ae80` | allocates `0x18` bytes for the list at `+0x260` | I |
| `0x700089aef4` | inserts the argument into the list at `+0x260` via `f_700089af40` | I |
| `0x700089af40` | list node compare and free at `+0x260` with tail `f_70008b8530` | I |
| `0x700089b160` | guarded list operation with begin/end helpers, then a free | I |
| `0x700089b240` | creates a widget via `f_70008991b0`, dispatches `f_70008a7530` and `f_70008a71f0` | I |
| `0x700089b3c0` | very hot widget constructor: begin guard pair then `f_70008a4710` | I |
| `0x700089b560` | parses a non-empty string argument then calls `f_70008a4820` | I |
| `0x700089b6b0` | sets the string member at `+0x278` via `f_70008a4820` | I |
| `0x700089b7a0` | looks up the global list `+0xe48` by the key at `x1` | I |
| `0x700089b850` | invokes a callback from the global`+0xe48` list through vtable `+0x10` | I |
| `0x700089ba20` | second dispatch into the global`+0xe48` list with three arguments | I |
| `0x700089bc00` | sets a map entry for the key at `x19+0x8` via `f_70008a4910` | I |
| `0x700089bd00` | calls `f_70008a4a40` with the temporary at `sp+0x18` | I |
| `0x700089bde0` | map insert or lookup through `f_70008a4b80` for the key `x19+0x8` | I |
| `0x700089bee0` | looks up the container at `+0x298` via `f_70008a4cb0` | I |
| `0x700089bfb0` | finds an element by int key and returns its `+0x28` pointer | I |
| `0x700089c090` | guarded six-argument map operation, forwarding `x6` through `x20` | I |
| `0x700089c1a0` | map lookup via `f_70008a4df0` for the key at `x19+0x8` | I |
| `0x700089c2a0` | looks up the container at `+0x2c8` via `f_70008a4f20` | I |
| `0x700089c370` | looks up key at `x1`, writes result through `x2` | I |
| `0x700089c460` | map lookup via `f_70008a5060` for the key at `x19+0x8` | I |
| `0x700089c560` | looks up the container at `+0x2e0` via `f_70008a5190` | I |
| `0x700089c630` | resolves key at `x1`, writes element through `x2` | I |
| `0x700089c720` | screen switch: calls `f_700089c9e0` then `f_700089c900` on list `+0x220` | I |
| `0x700089c840` | screen transition calling `f_700089c9e0` with three args under a guard | I |
| `0x700089c900` | dispatches a screen-list update through `f_700089cf60` and `f_700089d0a0` | I |
| `0x700089c9e0` | screen transition: logs the uiEngine Entering screen line and runs the enter hooks | C |
| `0x700089cf04` | returns whether the list `+0x218`/`+0x220` is empty for widget `x1` | I |
| `0x700089cf60` | tests bit 1 of widget flag byte `+0x22`, then calls `f_700088b710` | I |
| `0x700089d0a0` | updates the widget list `+0x220` using `f_70008a6e5c` and `f_70008a42d0` | I |
| `0x700089d240` | creates a message widget via `f_70008a19e0` and `f_7000897bf4` | I |
| `0x700089d4e0` | 325-call-site helper: moves the vararg slot from the `f_70018a38a0` frame into a call to `f_700089d5`... | I |
| `0x700089d530` | increments the counter at `+0x210` and calls `f_70007d4e40` | I |
| `0x700089d728` | checks the list `+0x218`/`+0x220`, then calls `f_70007d4e40` | I |
| `0x700089d7c0` | iterates widgets calling `f_70007d4e40` for each element | I |
| `0x700089d900` | moves a widget via `f_70007d4db0` and `f_700088b0ac` | I |
| `0x700089d9e0` | guarded calls to `f_700088b830` and `f_700088b7a0` | I |
| `0x700089dab0` | widget visibility and animation via `f_70007d4db0` and `f_700088b830` | I |
| `0x700089dba8` | increments the `+0x210` counter then calls `f_70007d4db0` | I |
| `0x700089dd90` | sets a widget via `f_70007d4db0` when the `+0x218`/`+0x220` list is non-empty | I |
| `0x700089de28` | 299-call-site helper: clears *`x2`, then forwards `x1` through `f_70018a38a0` to `f_700089dea0` | I |
| `0x700089dea0` | sets widget text and animation via `f_70007d50f0` and `f_70007d4ca4` | I |
| `0x700089e010` | getter: copies field `+0x3e0` into out param, returns nonzero | I |
| `0x700089e034` | getter: copies field `+0x3e8` into out param, returns nonzero | I |
| `0x700089e060` | lock, copies a string member to out param, unlocks | I |
| `0x700089e150` | lock, builds UI record and posts kUIEventEnter event | C |
| `0x700089e488` | tests flag `+0x4e0`, decrements index, calls `f_7001340250` | I |
| `0x700089e760` | lock, reads member `+0x8`, forwards to `f_700089e958` | I |
| `0x700089e8c4` | lock, getter returning field `+0x8` into out param | I |
| `0x700089e958` | lock, searches string nodes and copies result out | I |
| `0x700089eb90` | lock, reads node pointers and calls `f_700088b710` | I |
| `0x700089ed20` | lock, fills container from member, calls `f_700088b940` | I |
| `0x700089eea0` | lock, builds screen record copying several member fields | I |
| `0x700089f680` | iterates vector range `+0x0`..`+0x8`, destroys and frees | I |
| `0x700089f768` | lock, compares `+0x218` with `+0x220`, calls `f_70008180e8` | I |
| `0x700089f7f0` | lock, rejects index below 1, calls `f_700089f880` | I |
| `0x700089f880` | lock, rebuilds selection entries from `+0x218` and `+0x220` | I |
| `0x700089fb40` | lock, finds entry by name using strcasecmp | C |
| `0x700089fcf0` | lock, compares names with strcasecmp, returns match | C |
| `0x700089fdbc` | lock, copies member `+0x8` to out param when key given | I |
| `0x700089fe60` | lock, finds named entry with strcasecmp, copies string | C |
| `0x700089ff88` | copies string field to out param, returns success flag | I |
| `0x70008a0008` | lock, stores 32-bit result into out param, reads `+0x220` | I |
| `0x70008a00b4` | lock, compares `+0x218` with `+0x220`, returns 0 | I |
| `0x70008a0140` | lock, returns node pointer at `+0x388` or null | I |
| `0x70008a024c` | lock, iterates range `+0x398`..`+0x3a0` via `f_70008a52d0` | I |
| `0x70008a02d0` | lock, compares `+0x390` with `+0x398` and refreshes | I |
| `0x70008a0334` | lock, iterates `+0x3b0`..`+0x3b8` calling `f_70007eb3e0` | I |
| `0x70008a03b8` | lock, compares `+0x3a8` with `+0x3b0`, calls `f_70008a0b00` | I |
| `0x70008a044c` | loads `+0x400`, reads 16-bit `+0x98`, tail-calls `f_70008a0b00` | I |
| `0x70008a0470` | lock, updates ordered container and clears nodes | I |
| `0x70008a06f0` | lock, checks pointer `+0x60` then destroys container | I |
| `0x70008a07a4` | getter: returns string from pointer at `+0x400` | I |
| `0x70008a07c0` | lock, tests 16-bit flag at `+0x12`, notifies listeners | I |
| `0x70008a08b0` | lock, walks list at `+0x200` and frees each node | I |
| `0x70008a0970` | searches list at `+0x200` by key, inserts node | I |
| `0x70008a0b00` | screen enter path with 80 callers: fires the kUIEventEnter event via `f_7000888ad0` and runs the pu... | C |
| `0x70008a0ff8` | indexes pointer array at `+0x2f0`, tests entry nonzero | I |
| `0x70008a1030` | lock, validates args then copies string fields `+0x8`/`+0x10` | I |
| `0x70008a1250` | thin wrapper forwarding to `f_70008a1280` | I |
| `0x70008a1280` | lock, builds UI item and calls `f_70007e1ee0` | I |
| `0x70008a1448` | getter: copies `+0x4e8` field into out param, returns nonzero | I |
| `0x70008a146c` | getter: copies `+0x3f0` field into out param, returns nonzero | I |
| `0x70008a1490` | getter: copies `+0x3f0` field into out param, returns nonzero | I |
| `0x70008a14c0` | lock, clears 32-bit out and tests pointer `+0x1f0` | I |
| `0x70008a1590` | lock, memcpy element into container then rebalances | C |
| `0x70008a1740` | lock, calls `f_7000874130` when pointer `+0x1f0` is set | I |
| `0x70008a1820` | lock, clears container at `+0x1e8` when `+0x1f0` set | I |
| `0x70008a18ac` | tests whether four qwords `+0x350`..`+0x368` are all zero | I |
| `0x70008a18e4` | assigns `x1` into the qwords at `+0x350` to `+0x368` | I |
| `0x70008a19e0` | lock, builds element via `f_70008a6de8` and pushes it | I |
| `0x70008a1ae0` | looks up entry in table at `+0xdc8`, returns found flag | I |
| `0x70008a1be0` | lookup in table `+0xe48` then virtual call vtable`+0x8` | I |
| `0x70008a1ca0` | walks list at `+0xd8`, calls `f_70011ad8e0` per node | I |
| `0x70008a1de0` | walks list at `+0xd8` matching key at node`+0x20` | I |
| `0x70008a1e40` | copies name string with strlen and memcpy into `+0x90` map | C |
| `0x70008a1f40` | lock, looks up node at `+0x90`, calls `f_70008a6120` | I |
| `0x70008a1fe0` | lock, finds node at `+0x90` and returns its `+0x28` | I |
| `0x70008a2090` | lock, reads container range `+0x390` and returns element | I |
| `0x70008a2238` | clamps index `x2` to 1..7, tail-calls `f_7001340250` | I |
| `0x70008a22dc` | writes `x2` and `x1` into arrays `+0x468`/`+0x480`/`+0x498` | I |
| `0x70008a2318` | releases entry in table `+0xdc8` and calls `f_70008b84b0` | I |
| `0x70008a2368` | empty function, 5 lines: prologue and return only; called from `0x70008b83a0` | I |
| `0x70008a236c` | empty function, 5 lines: prologue and return only; called from `0x70008b8420` | I |
| `0x70008a2370` | texture handle resolve: compares the incoming id with *`x19` and looks it up through `f_70018a41c0` | C |
| `0x70008a23dc` | guarded lookup: tests argument bits, calls `f_700088e520` | I |
| `0x70008a2488` | clears two out params then performs two lookups | I |
| `0x70008a254c` | writes `x1` to out param, returns nonzero | I |
| `0x70008a2568` | writes `x1` to out param, returns nonzero | I |
| `0x70008a2584` | memcpy element into container, then calls `f_7000896c90` | C |
| `0x70008a2638` | loads list head from *`x2`, rebuilds and calls `f_700089d0a0` | I |
| `0x70008a26fc` | empty function, 5 lines: prologue and return only; called from `0x70010acbe0` | I |
| `0x70008a2700` | empty function, 5 lines: 2 call sites | I |
| `0x70008a2704` | constant getter: returns 1 (two call sites in the loading-screen code) | I |
| `0x70008a270c` | empty function, 5 lines: 2 call sites | I |
| `0x70008a2710` | lock, builds record from string arg and stores element | C |
| `0x70008a2910` | setter for pointer at `+0x400` | I |
| `0x70008a2920` | compares `+0x218`/`+0x220`, copies field via `f_70008a6ea4` | I |
| `0x70008a2a00` | compares `+0x218`/`+0x220`, copies `+0x8` field to *`x2` | I |
| `0x70008a2ad0` | vector clear: destroys elements `+0x0`..`+0x10` then frees | I |
| `0x70008a2c00` | vector bounds check at `+0x4c0`; 3 unreachable traps in the 32-byte body | C |
| `0x70008a2c20` | vector regrow and copy, calls `f_70008a2d90` | I |
| `0x70008a2d90` | 2,048-byte dispatch routine: drives `f_70008a3590`, `f_70008a3890` and `f_70008a39d0` per case | I |
| `0x70008a3590` | insertion-sort step over vector range, calls `f_70008a3890` | I |
| `0x70008a3890` | compares three keys and swaps elements in place | I |
| `0x70008a39d0` | partitions vector range by element key, merge step | I |
| `0x70008a3d60` | reads node at *`x0`, destroys it, clears slot | I |
| `0x70008a3df8` | recursively walks tree children, calls `f_70008b8530` | I |
| `0x70008a3e54` | recursively walks tree children, freeing via `f_70008a5574` | I |
| `0x70008a3ebc` | recursively walks tree children, calls `f_70008b8530` | I |
| `0x70008a3f18` | recursively walks tree, calls `f_70008a6324` per node | I |
| `0x70008a3f80` | recursively walks tree children, calls `f_70008b8530` | I |
| `0x70008a3fdc` | recursively walks tree children, calls `f_70008b8530` | I |
| `0x70008a4040` | recursively walks tree, extra work past `f_70008b8530` | I |
| `0x70008a4104` | recursively walks tree children, calls `f_70008b8530` | I |
| `0x70008a4160` | recursively walks tree children, calls `f_70008b8530` | I |
| `0x70008a41bc` | recursively walks tree children, calls `f_70008b8530` | I |
| `0x70008a4218` | recursively walks tree children, calls `f_70008b8530` | I |
| `0x70008a4274` | recursively walks tree children, calls `f_70008b8530` | I |
| `0x70008a42d0` | recursively frees tree nodes with free | C |
| `0x70008a4340` | walks tree with 32-bit key, calls `f_7000011b50` | I |
| `0x70008a4450` | walks list comparing key at node`+0x20` | I |
| `0x70008a4540` | walks tree with 64-bit key, tail-calls `f_70008a4660` | I |
| `0x70008a464c` | vector bounds check at `+0x4c0` then tail-call to `f_70008a4660` | C |
| `0x70008a4660` | finds list tail at `+0x8` and frees nodes | C |
| `0x70008a4710` | walks tree with 32-bit key, calls `f_7000011b50` | I |
| `0x70008a4820` | walks list comparing 32-bit key at node`+0x20` | I |
| `0x70008a4910` | walks tree by key and allocates replacement node | I |
| `0x70008a4a40` | walks list at `+0x8`, calls `f_70000571c0` per node | I |
| `0x70008a4b80` | walks tree by key and allocates replacement node | I |
| `0x70008a4cb0` | walks list at `+0x8`, calls `f_70000571c0` per node | I |
| `0x70008a4df0` | walks tree by key and allocates replacement node | I |
| `0x70008a4f20` | walks list at `+0x8`, calls `f_70000571c0` per node | I |
| `0x70008a5060` | walks tree by key and allocates replacement node | I |
| `0x70008a5190` | walks list at `+0x8`, calls `f_70000571c0` per node | I |
| `0x70008a52d0` | vector range destroy and copy, calls `f_70008a5440` | I |
| `0x70008a5440` | vector bounds check at `+0x4c0`; 3 trap sites | C |
| `0x70008a5460` | tree lookup with 64-bit key, calls `f_7000011b50` | I |
| `0x70008a5574` | recursively walks tree children, calls `f_70008b8530` | I |
| `0x70008a55d0` | tree lookup with 64-bit key, calls `f_7000011b50` | I |
| `0x70008a56e0` | walks list at `+0x8` and frees nodes recursively | C |
| `0x70008a5790` | copies vector elements with memcpy, calls `f_70008a5950` | C |
| `0x70008a5950` | vector bounds check at `+0x4c0` on the `0x70008a5790` caller path | C |
| `0x70008a5970` | tree lookup with 64-bit key, calls `f_7000011b50` | I |
| `0x70008a5a80` | walks list at `+0x8`, frees each node | C |
| `0x70008a5b90` | inserts copied element into container with growth step | I |
| `0x70008a5d38` | vector bounds check at `+0x4c0`, one trap, three call sites | C |
| `0x70008a5d50` | container insert and rehash loop, calls `f_70008a5d38` | I |
| `0x70008a5f00` | tree lookup with 64-bit key, calls `f_7000011b50` | I |
| `0x70008a6010` | tree lookup with 64-bit key, calls `f_7000011b50` | I |
| `0x70008a6120` | walks list comparing 64-bit key at node`+0x20` | I |
| `0x70008a6210` | tree lookup with 64-bit key, calls `f_7000011b50` | I |
| `0x70008a6324` | recursively walks tree children, calls `f_70008b8530` | I |
| `0x70008a6380` | tree lookup with 32-bit key, calls `f_7000011b50` | I |
| `0x70008a6490` | walks list comparing 32-bit key at node`+0x20` | I |
| `0x70008a6580` | walks list at `+0x8`, frees nodes then recursion | C |
| `0x70008a6630` | tree lookup with 64-bit key, calls `f_7000011b50` | I |
| `0x70008a6740` | walks list comparing 64-bit key at node`+0x20` | I |
| `0x70008a682c` | reads current thread and fills two-qword handle | C |
| `0x70008a696c` | stores 16 bytes into `+0xe68` owner, tail `f_7000573d04` | C |
| `0x70008a6a74` | builds thread record from `+0xe20`, calls `f_7000573b00` | C |
| `0x70008a6c20` | builds thread record from `+0xe20`, calls `f_700089aa98` | C |
| `0x70008a6dc8` | constructs `0x28`-byte record from five register args | I |
| `0x70008a6de8` | copies `0x28`-byte record, merges flag bit at `+0x22` | I |
| `0x70008a6e34` | empty function, 5 lines: 8 call sites | I |
| `0x70008a6e38` | getter: copies `+0x0` field into out param, returns nonzero | I |
| `0x70008a6e5c` | getter: copies `+0x0` field into out param, returns nonzero | I |
| `0x70008a6e80` | getter: copies `+0x8` field into out param, returns nonzero | I |
| `0x70008a6ea4` | getter: copies `+0x8` field into out param, returns nonzero | I |
| `0x70008a6ec8` | getter: copies `+0x10` field into out param, returns nonzero | I |
| `0x70008a6eec` | getter: copies `+0x18` field into out param, returns nonzero | I |
| `0x70008a6f10` | getter: copies `+0x18` field into out param, returns nonzero | I |
| `0x70008a6f34` | empty vtable slot 0 stub, returns immediately | H |
| `0x70008a6f40` | virtual calls through vtable `+0x68` and `+0x78` | I |
| `0x70008a70c0` | virtual call vtable`+0x68` then `f_70008a1be0` | I |
| `0x70008a71f0` | screen enter: tests `+0x18`, walks five lists, virtual `+0xf0` | I |
| `0x70008a7530` | screen exit: tests `+0x18`, walks five lists, tail `f_7000df0dd4` | I |
| `0x70008a7814` | virtual dispatch thunk through vtable `+0x60` of the object in `x0` | I |
| `0x70008a7840` | zeroes `x1` and `x2` then tail-calls `f_7000df0dd4` | I |
| `0x70008a7850` | replaces singleton at `+0xe70` with newly allocated object | C |
| `0x70008a78ac` | global getter returning singleton from `+0xdd8` | I |
| `0x70008a78d0` | releases singleton at `+0xdd8` when refcount drops | C |
| `0x70008a792c` | checks flag `+0x7f5`, clears `+0x7d9` after update | I |
| `0x70008a7998` | selection-box completion: picks the `+0x7b8` or `+0x7b0` object, invokes it and clears the `+0x7d9` flag | C |
| `0x70008a7a84` | increments counter `+0x7d0`, returns 2 on wrap | I |
| `0x70008a7ad0` | returns constant zero | I |
| `0x70008a7ad8` | queries `f_70008898c4` then returns member `+0x7e90` | I |
| `0x70008a7b38` | constructs object, stores vtable pointer, tail-calls `f_7000888fa4` | I |
| `0x70008a7b68` | five-line forwarder to `f_7000888fa4` | I |
| `0x70008a7b6c` | second forwarder in the chain: tail-calls `f_70008a7b68`, which reaches `f_7000888fa4` | I |
| `0x70008a7b70` | builds a text run from stack args, five helpers | I |
| `0x70008a7c48` | builds text run taking byte flag at `sp+0x60` | I |
| `0x70008a7d30` | thunk: forces `0xff` and repacks args for `f_70008a7d70` | I |
| `0x70008a7d70` | text run builder with colour, six helpers | I |
| `0x70008a7eac` | thunk: forces `0xff` and repacks args for `f_70008a7eec` | I |
| `0x70008a7eec` | text run builder with colour, six helpers | I |
| `0x70008a801c` | thunk: forces `0xff` and repacks args for `f_70008a805c` | I |
| `0x70008a805c` | text run builder with colour, six helpers | I |
| `0x70008a818c` | thunk: forces `0xff` and repacks args for `f_70008a81cc` | I |
| `0x70008a81cc` | text run builder with colour, six helpers | I |
| `0x70008a82fc` | thunk: forces `0xff` and repacks args for `f_70008a833c` | I |
| `0x70008a833c` | text run builder with colour, six helpers | I |
| `0x70008a846c` | builds text run from five args using `f_70008897a8` | I |
| `0x70008a8538` | builds multi-line text block, clears result `+0x20` | I |
| `0x70008a8608` | returns the `UI_SEL_BOX` widget-name pointer at offset `+0xe16` | C |
| `0x70008a8614` | array getter: `0x18`-byte element `x1` of the table at `+0xea8` | I |
| `0x70008a8628` | materialises a `0x28`-byte copy of entry `x1` of the `+0xea8` array | I |
| `0x70008a86c8` | dispatches *(`x2`) virtually then tail-calls `f_70008b8530` | I |
| `0x70008a8700` | array getter for the second table: `0x18`-byte element `x1` of `+0xeb8` | I |
| `0x70008a8714` | materialises a `0x28`-byte copy of entry `x1` of the `+0xeb8` array | I |
| `0x70008a87b4` | dispatch then tail-call to `f_70008b8530`, slot 18 variant | I |
| `0x70008a87ec` | returns the `Selection Box 2` widget-name pointer at `+0x8f6` | C |
| `0x70008a87f8` | returns the `SelectionBox2` type-name pointer at `+0x15e` | C |
| `0x70008a8804` | calls `f_700088feb8` then tail-calls `f_70008b8530` | I |
| `0x70008a8828` | member-function-pointer thunk rebasing this from `+0x10`/`+0x20`, slot 2 of 3 | I |
| `0x70008a8850` | builds the `+0xeb8` record: float tag at `+0x0`, a pair from `+0xcd0` at `+0x8` and zeroes `+0x20` | I |
| `0x70008a8948` | copies a 32-bit field between objects | I |
| `0x70008a8954` | lazy-initialises global at `+0xeb8` under cxa guard | C |
| `0x70008a89b0` | allocates and installs singleton at `+0xec0` | C |
| `0x70008a8a0c` | getter for pointer at `+0xec8` | I |
| `0x70008a8a30` | releases singleton at `+0xec8` when refcount drops | C |
| `0x70008a8a8c` | creates the `SelectionBoxLayout` resource after checking `+0x840` and `+0x848`, via `f_700133fcc0` | C |
| `0x70008a8c40` | warning-dialog layout: builds the `Warning Box` from the `+0x850` and `+0x7e8` objects | C |
| `0x70008a91c0` | returns the 32-bit field at `+0x864` | I |
| `0x70008a91c8` | checks flag `+0x7f5` and reads `+0x7b0` pointer | I |
| `0x70008a9234` | increments counter `+0x7d0`, returns 2 on wrap | I |
| `0x70008a9280` | returns constant zero | I |
| `0x70008a9288` | constructs object at `+0x840`, sets `+0x868` flag pair | I |
| `0x70008a92dc` | five-line forwarder to `f_7000888fa4` from vtable `0x700218f1e0` slot 0 | I |
| `0x70008a92e0` | second forwarder in that chain: tail-calls `f_70008a92dc` | I |
| `0x70008a92e4` | configures the sub-menu selection box: `x2` at `+0x858`, `x3` at `+0x870`, and clears the `0x100` bit of th... | I |
| `0x70008a9314` | tears the sub-menu selection box down: drops the `+0x840` pointers, sets `+0x868` to `0x100000001`, tai... | I |
| `0x70008a9350` | builds text run with `f_70008893e0` and `f_7000889788` | I |
| `0x70008a94fc` | virtual copy: fields `+0x7c0`..`+0x7d0` then memcpy | C |
| `0x70008a9528` | returns the `UI_SUBMENU_SEL_BOX` widget-name pointer at `+0x8b6` | C |
| `0x70008a9534` | array getter: `0x18`-byte element `x1` of the table at `+0xf00` | I |
| `0x70008a9548` | materialises a `0x28`-byte copy of entry `x1` of the `+0xf00` array | I |
| `0x70008a95e8` | dispatch then tail-call to `f_70008b8530` from the sub-menu vtable | I |
| `0x70008a9620` | returns the `SubMenu Selection Box 2` widget-name pointer at `+0x827` | C |
| `0x70008a962c` | returns the `SubMenuSelectionBox2` type-name pointer at `+0xc55` | C |
| `0x70008a9638` | calls `f_700088feb8` then tail-calls `f_70008b8530` | I |
| `0x70008a965c` | member-function-pointer thunk rebasing this from `+0x10`/`+0x20`, slot 2 of 3 | I |
| `0x70008a9680` | builds the `+0xf00` record: float tag at `+0x0`, a pair from `+0xec8` at `+0x8` and zeroes `+0xc8` | I |
| `0x70008a9774` | lock, clears `+0x30`/`+0x40` and loads `TeamBranding` texture | C |
| `0x70008a9840` | loads the `TeamBranding` texture for ids 0 to 9 with the extension suffix | C |
| `0x70008a99a0` | team branding loader: resolves the branding asset through `f_70008dc780` and builds the 1656-byte u... | I |
| `0x70008aa018` | lock, releases resources and clears byte flag `+0xfa8` | C |
| `0x70008aa184` | lock, compares two arguments via `f_70012e8170` | I |
| `0x70008aa2a0` | resets list head at `+0x0`, releases old node | I |
| `0x70008aa328` | queries `f_700088e6e8` then escapes text via `f_700088e8c0` | I |
| `0x70008aa370` | formats text with sprintf, memsets and lays out runs | C |
| `0x70008aa900` | walks C string bytes, calls strlen, returns length | C |
| `0x70008aaa30` | large text layout pass, calls `f_70008b7f58` | I |
| `0x70008aabe0` | per-frame UI shader constants: fills the UITextHandler UVP-matrix and lighting-parameter callbacks | C |
| `0x70008ab920` | compares two pointers and moves a text run | I |
| `0x70008ab9d0` | glyph geometry pass using cosf, sinf and memcpy | C |
| `0x70008acbd0` | lock, updates text entry from `+0xf30`, calls `f_70008b0bf0` | I |
| `0x70008acc70` | text run layout: builds the paragraph runs and the bracket bar progress string through the f_7000... | C |
| `0x70008ad1b0` | parses number with `f_7001340470`, stores 32-bit result | I |
| `0x70008ad614` | probes `f_7001340470` and returns zero | I |
| `0x70008ad698` | decodes one UTF-8 character, reports its byte size | I |
| `0x70008ad8c0` | converts UTF-8 string to codepoints via `f_70008ad698` | C |
| `0x70008add90` | measures and converts UTF-8 string to wide characters | C |
| `0x70008ade70` | text layout: splits on `0x20` and lays out runs | I |
| `0x70008ae758` | advances text cursor `+0x6d`, updates glyph metrics | I |
| `0x70008ae8e0` | character-shape dispatch: codes `0x42` to `0x7e` go through the per-glyph helpers and store the resul... | I |
| `0x70008aeaf0` | copies 16-bit `+0x4a` to `+0x4e`, applies run | I |
| `0x70008aec10` | lays out one token, measures with `f_70008ad1b0` | I |
| `0x70008aef70` | measures token glyphs, yields `0xbac3` when missing | I |
| `0x70008af300` | maps a character code `0x27` to `0x7e` to its glyph advance, returning `0xbac3` for the default case | I |
| `0x70008af4e0` | tests character against `0x2d` and calls `f_7000886ee4` | I |
| `0x70008af640` | token layout measuring the run with `f_70008aaa30` | I |
| `0x70008af7c0` | copies token text with memcpy and computes width | C |
| `0x70008afab0` | handles hyphen token metrics, tail-calls `f_70008ae758` | I |
| `0x70008afc00` | handles hyphen token metrics, tail-calls `f_70008ae758` | I |
| `0x70008afd3c` | computes glyph quad floats and positions per character | I |
| `0x70008b010c` | guarded lazy init copying object at `+0xbf0` via `f_70008b0694` | C |
| `0x70008b03f4` | stores dword `x2` at object`+0x8c` after testing singleton`+0xf48` flag | I |
| `0x70008b0450` | compares float `x1` with 0 and 0.5, stores double at `+0x30` | I |
| `0x70008b0694` | copies sixteen dwords (`0x40` bytes) from `x1` to `x0` | I |
| `0x70008b0720` | walks list entries at `+0x20`, freeing each via `f_70008b8530` | I |
| `0x70008b0810` | iterates container at `+0x8`, reallocating entries with `f_70008b84b0` | I |
| `0x70008b0930` | zeroes 32-byte struct, stores string pointer `x1` and calls strlen | C |
| `0x70008b0a00` | subtracts `x1` from field `+0x1c`, stores result at `+0xc` | I |
| `0x70008b0aac` | returns field `+0x8` when `+0x14` is below `+0x1c`, else zero | I |
| `0x70008b0ac4` | returns `+0xc` unless `+0x18` exceeds `+0x1c`, then zero | I |
| `0x70008b0ad8` | adds `LD8[x2+0x20]` to `LD32[x2-0xc]`, compares with `x2-0x4` | I |
| `0x70008b0b3c` | compares byte flags `+0xc` and dwords `+0x8` of two objects | I |
| `0x70008b0b88` | tests flag `+0xc` then compares dword `+0x0`, returns bool | I |
| `0x70008b0bd8` | copies 16 bytes from `x1` to `x0` when `x1` non-null | I |
| `0x70008b0bf0` | if list at `+0x10` non-empty, calls `f_7001304960` on entries | I |
| `0x70008b0c80` | builds or compares text using `f_70013035b0` empty-string helper | C |
| `0x70008b0e7c` | calls `f_7001303804`, reloads `+0x10`, then calls `f_70008b1100` | I |
| `0x70008b0f0c` | clears byte `+0xb1` and rebuilds string fields via `f_7001303810` | I |
| `0x70008b10f4` | clears the byte at `+0xb1` of the object in `x1` when `x1` is non-null | I |
| `0x70008b1100` | measures vector at `+0x0`, tail-calls `f_70008b1270` and `f_70008b1284` | I |
| `0x70008b1270` | vector bounds check at `+0x4c0` then tail-call to `f_70008b1284` | C |
| `0x70008b1284` | allocates with `f_70008b84b0` and stores result at `+0x80` | I |
| `0x70008b1310` | formats text with sprintf and memset, sets flag dword `+0x8` | C |
| `0x70008b1b28` | copies 16 bytes to stack then calls `f_70008aa900` | I |
| `0x70008b1b50` | checks dword `+0x1c`, then builds lists via `f_70008b5de0` and `f_70008b4c98` | I |
| `0x70008b1e50` | compares two objects, returning equality, after calling `f_70008b7f58` | I |
| `0x70008b2020` | rebuilds option list: `f_70008b7d80`, compares via `f_70008b0b88`, frees | I |
| `0x70008b22d0` | the NEW variant of the UI shader-constant callback: fills the NEW UVP-matrix and lighting-paramet... | C |
| `0x70008b2fe0` | large update routine calling `f_700088f384`, `f_700088f680`, `f_70011ad2c0` | H |
| `0x70008b4ad0` | reads singleton `+0xf60` then calls `f_70008b0720` and `f_70008b0bf0` | I |
| `0x70008b4b6c` | scales int16 `+0x1a` by float `+0x1c`, stores result at `x4` | I |
| `0x70008b4c98` | passes field `+0x0` and halfword `x20+0x46` to `f_700088f480` | I |
| `0x70008b4e14` | updates render state via `f_700088f680` and `f_700088f7b0` | I |
| `0x70008b51e4` | guarded lazy init copying object at `+0xbf0` via `f_70008b0694` | C |
| `0x70008b54cc` | tests flag at singleton`+0xf68`, calls `f_70008b7f44`, `f_70007dc8e0` | I |
| `0x70008b5530` | renders equipment attribute rows: formats "`^d%d^`" values against the `EQUIPMENT_ATTRIBUTE_VALUE`... | C |
| `0x70008b5de0` | dispatches on argument `x4` against `0x1f` to `f_70008b6330` and `f_70008b6438` | I |
| `0x70008b6330` | checks byte `+0x64` then routes to `f_70008b69f0`, `f_70008b6ac4`, `f_70008b6784` | I |
| `0x70008b6438` | compares via `f_70008b1e50`, then updates field `+0x24` under lock | I |
| `0x70008b6580` | copies flag into byte `+0x64` after `f_70008b4b6c` and `f_70008b7f58` | I |
| `0x70008b6784` | second character-shape dispatch: codes `0x42` to `0x7e` via `f_70008b71fc` and friends, result stored a... | I |
| `0x70008b69f0` | stores `+0x54` and `+0x30` values, tail-calls `f_70008b7b2c` | I |
| `0x70008b6ac4` | uses `+0x14` gate to update geometry via `f_70008b4e14` | I |
| `0x70008b6c30` | writes halfword `+0x46`, rebuilds via `f_70008b4c98` and `f_70008b4e14` | I |
| `0x70008b6f20` | variant of `+0x46` update using `f_70008ad614` and constant `0xbac3` | I |
| `0x70008b71fc` | maps a character code `0x27` to `0x7e` to its advance via `f_70008b4e14`, with `0xbac3` as the default | I |
| `0x70008b7350` | compares `f_70008b0aac` result with `0x2d`, calls `f_7000886ee4` | I |
| `0x70008b74b0` | zeroes dword `+0x10` after index compare, tails `f_70008b7b2c` | I |
| `0x70008b7590` | copies a string into field `+0x10`, checks `+0x66` flag | C |
| `0x70008b78a0` | index compare then tail-calls `f_70008b4c98` with `f_700088f2a4` result | I |
| `0x70008b79f0` | second index-compare variant building `f_70008b4c98` via `f_700088f864` | I |
| `0x70008b7b2c` | compares `x2+0x10` with `x1+0x28`, calls `f_70008b0a00` | I |
| `0x70008b7d80` | resizes vector at `+0x8`, allocating entries via `f_70008b84b0` | I |
| `0x70008b7f30` | vector bounds check at `+0x4c0` then tail-call to `f_70008b7f44` | C |
| `0x70008b7f44` | `std::string::at` on the member at `+0x73b`: forms the element pointer, then calls the out_of_range r... | C |
| `0x70008b7f58` | loads byte `+0x1` and dword `+0x10`, tails `f_700088f680` | I |
| `0x70008b7f80` | sets up the UI screen memory pools and registers the font, action-shot and scoreboard-image art r... | C |
| `0x70008b8380` | returns unless dword `x1+0x0` equals 1, then tails `f_700080d214` | I |
| `0x70008b83a0` | looks up object via `+0xf88`, forwards to `f_7000875588` | I |
| `0x70008b8420` | shutdown helper: calls `f_700129f8bc` on `+0xf88`, returns zero | I |
| `0x70008b844c` | frees pointer through UI Engine Mem Pool via `f_700055afd0` | C |
| `0x70008b84b0` | frees object through UI Engine Mem Pool singleton `+0xf78` | C |
| `0x70008b8514` | tails pool free `f_700055b040` with arguments 0 and 1 | C |
| `0x70008b8530` | tails UI Engine Mem Pool free `f_700055b040` with 0, 1 | C |
| `0x70008b8550` | copies pool pointer `+0xf70` into `+0xf78`, fixes up fields | I |
| `0x70008b8570` | getter: returns the pointer stored at `+0xe8` of the object | I |
| `0x70008b8580` | getter: returns the pointer stored at `+0xf0` of the object | I |
| `0x70008b8590` | getter: returns the 64-bit value at `+0x118`; one trap site follows the load | I |
| `0x70008b85a0` | setter: stores `x0` into the `+0xf8` field of the object | I |
| `0x70008b85b0` | aligned allocation wrapper calling `f_700055a820` with size `x1` | C |
| `0x70008b861c` | clears both 8-byte halves of the pair at `+0x0` of `x0` (a defaulted empty value) | I |
| `0x70008b8624` | empty function, 5 lines: prologue and return only, no operations | I |
| `0x70008b8628` | allocates via operator new and links node at `+0x100` | C |
| `0x70008b8670` | unlinks and frees the list head stored at `+0x100` | C |
| `0x70008b86ac` | thread-scoped setup using `nn::os::GetCurrentThread` and timeout `0x270f` | C |
| `0x70008b87c8` | per-thread lock init using g_ThreadId and `f_7000888a54` | C |
| `0x70008b8918` | releases per-thread resource via `f_7000888a5c` and `f_7000573d04` | I |
| `0x70008b8a24` | zero-initialises object, sets up TLS pools via `f_7000573b00` | I |
| `0x70008b8bec` | teardown: clears object then tails `f_7000573d04` under thread guard | I |
| `0x70008b8da4` | allocates `0x188`-byte object when TLS singleton `+0xe20` is null | I |
| `0x70008b8e88` | frees thread-local object at `+0xe20` via `f_70018a3ed4` | I |
| `0x70008b8f78` | thread-safe push of a new node onto list at `+0xe20` | I |
| `0x70008b9084` | publishes object pointer into singleton `+0xdb0` and `+0xe20` | I |
| `0x70008b9180` | initialises pair from `x1`, caches `x1+0x38` at `+0x8` | I |
| `0x70008b9198` | looks up cached pointer `+0x8` and calls `f_70007e6320` | I |
| `0x70008b91d0` | checks pointer `+0x8` equals base plus dword `+0x48` | I |
| `0x70008b91f0` | composite update calling `f_700089e8c4`, `f_700089e010`, `f_70007d4ca4` | I |
| `0x70008b9560` | loads pointer `+0x128`, stores at `x0`, returns nonzero flag | I |
| `0x70008b9590` | builds the platform path for the gradient-effect texture and allocates its record with operator n... | C |
| `0x70008b9670` | maps a gradient type 0..2 to its shader name (linear, sphere or reflective) and copies it into `x1` | C |
| `0x70008b9760` | sets up constants 3, 4, 0 and calls `f_70008b9810` | I |
| `0x70008b97c0` | passes stack value `x29+0x10` into `f_70008b9810` | I |
| `0x70008b9810` | large float-argument routine calling `f_70013ec52c` | I |
| `0x70008b9b20` | builds heap string copy with strlen, operator new, memmove | C |
| `0x70008b9cf0` | computes transform from `x29+0x28` and calls `f_70008b9e20` | I |
| `0x70008b9e20` | transform routine: `f_70012fbc20` then tails `f_70012fcae4` | I |
| `0x70008ba2a0` | second transform variant calling `f_70012fbc20` and `f_70008b9e20` | I |
| `0x70008ba570` | creates element for slot `+0x140` with operator new, `f_70008b8a24` | C |
| `0x70008ba5e0` | looks up slot `+0x140`, rebuilds via `f_70008b8a24` and `f_70008bab20` | I |
| `0x70008ba6c0` | keys map entry by string: strlen, operator new, memcpy, `f_70008bab70` | C |
| `0x70008ba7e0` | string-keyed lookup: allocates copy, memcmp, frees on miss | C |
| `0x70008baa30` | `std::map` lookup in the tree rooted at `+0x8`: walks keys with memcmp and reports "map::at: key not... | C |
| `0x70008bab20` | recursively frees tree children at `+0x0` and `+0x8`, then node | C |
| `0x70008bab70` | inserts string key into tree using memcmp and operator new | C |
| `0x70008bad50` | setter: clears the 8-byte field at `+0x148` of the object | I |
| `0x70008bad60` | builds a `SpecialtyLogos` texture filename with snprintf under a `__cxa_guard` and allocates the record | C |
| `0x70008baef0` | releases object at `+0x158` via `f_70012e7ed0` and free | C |
| `0x70008baf50` | queries table at `+0x158` with `f_70012e7f80`, then `f_70012e8820` | I |
| `0x70008bafc0` | adds entry to table at `+0x160` via `f_70012e7f80` and `f_70012e8820` | I |
| `0x70008bb040` | copies chars with strncpy then trims whitespace using isspace | C |
| `0x70008bb110` | extracts six-bit type from dword `+0x26` and branches | I |
| `0x70008bb1a0` | tests `f_700088e520` result then calls `f_70008bb200` | I |
| `0x70008bb200` | type check on `x1+0x26`, then calls `f_700081ee10` and `f_7000830a50` | I |
| `0x70008bb2f0` | dispatches by `+0x26` type to `f_70007faa20` and `f_7000828598` | I |
| `0x70008bb3e0` | maps types `0x1d` and `0x13` to halfword output at `x1` | I |
| `0x70008bb440` | returns true when type `+0x26` in range 9 to `0x1d` | I |
| `0x70008bb4d0` | returns halfword field for type in range, stores it at `x1` | I |
| `0x70008bb540` | type-gated call to `f_70007d8094` and `f_70007d456c` | I |
| `0x70008bb5e0` | type-gated call to `f_70007d8068` and `f_70007d4598` | I |
| `0x70008bb690` | clamps index against type field, returning `x0` minus one | I |
| `0x70008bb7b0` | computes index arithmetic: `x1` minus 16-bit `x2` plus product | I |
| `0x70008bb8b0` | checks types `0x1d` and `0x13`, calls `f_70008227b4` and `f_7000834484` | I |
| `0x70008bb940` | type-gated multi-call: `f_70007fa820`, `f_7000841a20`, `f_700086da68` | I |
| `0x70008bba00` | second type-gated variant calling `f_70007fa938` and `f_7000840a20` | I |
| `0x70008bbb10` | type gate `0x10`..`0x24` calling `f_700081ef5c` and `f_7000830b9c` | I |
| `0x70008bbb90` | writes halfword at `x1` when type check passes | I |
| `0x70008bbc30` | type-gated call to `f_70008033bc` and `f_700085c454` | I |
| `0x70008bbd00` | type gate (x minus `0x10`) calling `f_70007d8120`, `f_70008549fc` | I |
| `0x70008bbd80` | longer variant of type-gated `f_70008033bc` and `f_700085c454` call | I |
| `0x70008bbec0` | copies byte field to `x1` when type within `0x10`..`0x24` | I |
| `0x70008bbf30` | writes byte at `x1` for types `0x1d` and `0x13` | I |
| `0x70008bbfa0` | same byte store variant for type `0x13` | I |
| `0x70008bbff0` | combines halfword `+0x2a` with dword `+0x26`, tests type `0x1d` | I |
| `0x70008bc0f0` | type range 7..`0x1d` test returning bool | I |
| `0x70008bc250` | when type equals `0x23` calls `f_70008725f8` | I |
| `0x70008bc2a0` | allocates `0x9d0`-byte object, zeroes `+0x9c0` and `+0x9c8` | C |
| `0x70008bc420` | hashes fields at `+0x9c8` with xor-shift, returns zero | I |
| `0x70008bc4f0` | interval lookup using `+0x9c8`, returns `x0` offset | I |
| `0x70008bc5e0` | indexes table at `+0xd40`, returns entry plus `0xe7a` | I |
| `0x70008bc600` | returns the entry of the 12-slot table at `+0xd40` indexed by the u32 at `+0xe00`, else the `UNKNOWN`... | C |
| `0x70008bc630` | scales float field `+0x10` by rate, returns float | I |
| `0x70008bc7b0` | same float computation using field `+0x14` | I |
| `0x70008bc930` | range-checks index, calls `f_7001819cd0` and `f_70018688e4` | I |
| `0x70008bc9a0` | initialises buffer at `+0x200` and tails `f_7000df0950` | I |
| `0x70008bc9b0` | tail-call thunk into the vtable-slot-271 option builder that fills the `MIN_VALUE_NUM` entry | I |
| `0x70008bc9c0` | vtable slot 271: fills the option dictionary at `+0x980` with `NAME`, `VALUE`, `VALUE_NUM`,... | C |
| `0x70008bcba0` | marks object ready and builds vector via `f_700154104c` | I |
| `0x70008bcc80` | populates display_values vector calling `f_70008bde14` and `f_70008bf968` | I |
| `0x70008bcde8` | parses one option record (`opt_type`, `name`, `display_name`, `values`, `display_values`,... | C |
| `0x70008bd430` | loads vtable from `+0x968` and virtual-dispatches through `rt_dispatch` | I |
| `0x70008bd4f0` | destructor thunk: stamps the vtable at `+0x380` onto `x0` and destructs the owned member through its... | I |
| `0x70008bd518` | constructor wrapper calling `f_70008bd430` then `f_7001541118` | I |
| `0x70008bd550` | builds a `0xa8`-byte option-value element, copying the source text with strlen and memmove, and app... | I |
| `0x70008bdb6c` | second value-list builder: same `0xa8`-byte element with a strlen/memmove text copy, then tails to... | I |
| `0x70008bde14` | formats `%s`%d%s string, allocating and moving bytes | C |
| `0x70008be030` | stores owner at `+0x60`, pushes entries via `f_70008be208` | I |
| `0x70008be208` | returns the element count of the vector at `+0x28` (pointer difference divided by 8) | I |
| `0x70008be218` | bounds-checked read of the `+0x28` vector: stores the element through `x2` and returns 1, else logs t... | C |
| `0x70008be280` | finds an option by name in the list at `+0x10` via `f_70008c1498`, reporting the not-found message wh... | C |
| `0x70008be320` | same named-option search but comparing through `f_70008c13e0`; logs the not-found message for a miss | C |
| `0x70008be3c0` | bounds-checks option index `x1` and tail-dispatches the element's vtable slot `+0x40`; returns 0 afte... | C |
| `0x70008be404` | same index guard, dispatching vtable slot `+0x48` of the selected option instead | C |
| `0x70008be448` | same index guard, dispatching vtable slot `+0x50` of the selected option instead | C |
| `0x70008be48c` | bounds-checked boolean query on option `x1`: loads the element and returns a 0/1 flag, 0 for an out... | C |
| `0x70008be4fc` | dynamic option index guard over the `+0x10` and `+0x28` lists; returns the `BADOPTIDX` text at `+0x191`... | C |
| `0x70008be59c` | same two-list index guard but returns a null pointer instead of the `BADOPTIDX` text | C |
| `0x70008be634` | third copy of the two-list dynamic index guard, returning the `BADOPTIDX` literal at `+0x191` | C |
| `0x70008be6d8` | dynamic index guard reached from the player-creation upload path; returns null when the index is... | C |
| `0x70008be770` | fourth copy of the dynamic index guard, with two trap sites; returns null on an out-of-range index | C |
| `0x70008be810` | named-option lookup that returns the `BADOPTNAME` text and tail-dispatches the found option's vta... | C |
| `0x70008be8ac` | looks up named option, warns via `f_70008be9a0` when missing | C |
| `0x70008be9a0` | inserts or erases a named option in the list at `+0x10`, shifting the tail with memmove and raising... | C |
| `0x70008bed20` | removes option from vector, shifting entries with memmove | C |
| `0x70008bef80` | bulk value dispatcher for the `SET_FILTERS` handler: copies each filter string into the option list... | I |
| `0x70008bf160` | predicate on the `+0x58` byte of option `x1`; returns 1 when the index is out of range | C |
| `0x70008bf1a8` | same predicate on the `+0x59` byte of option `x1`; returns 0 when the index is out of range | C |
| `0x70008bf1f0` | same predicate on the `+0x5a` byte of option `x1`, returning 0 out of range; two trap sites | C |
| `0x70008bf240` | writes the 0/1 flag `x2` into the option at index `x1` (index -1 skips the check); logs the range err... | C |
| `0x70008bf2b0` | scans options vector `+0x10`, tails `f_70008bf35c` | I |
| `0x70008bf320` | bounds-checks element `x2` of the `+0x10` list and its `+0x5a` flag, then appends through `f_70008bf35c` | I |
| `0x70008bf35c` | thin forwarder to `f_70008bf380` | I |
| `0x70008bf380` | parses dynamic option index with atoi, errors on out of range | C |
| `0x70008bf848` | dynamic option index guard used by the `0x70008bf380` group; returns null for an out-of-range index | C |
| `0x70008bf8e0` | destructor: stamps the vtable at `+0x988`, destructs the member pointer, then tails to free | I |
| `0x70008bf924` | sibling destructor copy for the second vtable: same `+0x978` vtable stamp and free of the member | I |
| `0x70008bf968` | throws `std::length_error` for the `vector` at `+0x4c0` | C |
| `0x70008bf980` | inserts option, storing `+0x58`, `+0x76`, `+0x78` fields | I |
| `0x70008bfc38` | throws `std::out_of_range` for the `vector` at `+0x4c0` | C |
| `0x70008bfc50` | tail-call thunk into the vtable-slot-272 option builder that fills the `TOTAL_PAGES` entries | I |
| `0x70008bfc60` | vtable slot 272: fills the option dictionary at `+0x948` with `TOTAL_PAGES`, `PAGE`, `PAGE_SIZE` an... | C |
| `0x70008bfce0` | constructor: vtable from `f_70008c108c`, zeroes `+0x68` and `+0x98` | I |
| `0x70008bfd20` | same constructor pattern using `f_70008c11dc` | I |
| `0x70008bfd60` | destructor: sets vtable from `+0x940`, destroys members | I |
| `0x70008bfe40` | deleting destructor: runs the class destructor at `f_70008bfd60`, then the delete routine on the +0... | I |
| `0x70008bfe70` | allocates `0x40` bytes, fills vector, deletes via `f_70008bffa4` | C |
| `0x70008bffa4` | forwards to `f_70000e3b50` on the `+0x70` sub-object (tail call, 12 bytes) | I |
| `0x70008bffb0` | string compare with memcmp against key from `f_7001539890` | C |

</details>
<details>
<summary><code>0x70008c0000</code> to <code>0x70008fffff</code> · 806 functions</summary>

| Address | Role | Tag |
|---|---|---|
| `0x70008c01f0` | second memcmp-based key lookup over larger object | C |
| `0x70008c03f0` | vtable slot 3: memcmp comparison of list at `+0x88` | C |
| `0x70008c04e0` | vtable slot 21: memcmp comparison of list at `+0x88` | C |
| `0x70008c05d0` | vtable slot 22: memcmp compare, also loads dword `+0x68` | C |
| `0x70008c06bc` | vtable slot 4: virtual call through the object's `+0xb8` method, then through that result's `+0x18` slot | I |
| `0x70008c0734` | getter: returns the 32-bit field at `+0x68` (vtable slot 5) | I |
| `0x70008c0740` | vtable slot 7: hashes bytes `+0x70` with pointers `+0x78` | I |
| `0x70008c0840` | vtable slot 8: sets the `+0x59` byte to 1 and returns a 0/1 flag derived from the `+0x58` byte and th... | I |
| `0x70008c08b0` | vtable slot 9: short-circuits on the `+0x58` flag, else returns the `+0x88` vector count with an out_... | I |
| `0x70008c0944` | returns the element count of the vector at `+0x88` (pointer difference over 8) | I |
| `0x70008c0954` | vtable slot 13: clamps `x1` into the `+0x88` list range and returns the element's string, else the... | C |
| `0x70008c099c` | vtable slot 24: returns the string held by the indexed element (`+0x30` or its inline buffer), else... | C |
| `0x70008c09d8` | vtable slot 16: formats the indexed element through `f_7000a14e70` with its string and the `+0x20` me... | I |
| `0x70008c0a18` | vtable slot 19: builds the `EnumDynamicFocus` widget name into a `0x80` buffer with snprintf and ha... | C |
| `0x70008c0aa8` | empty function, 5 lines: the vtable slot 20 body is prologue and return only | I |
| `0x70008c0aac` | reads a byte flag via `f_70008bbec0` into stack temp | I |
| `0x70008c0ae8` | advances index `+0xa4` by `x1`, resetting to zero on overflow | I |
| `0x70008c0b34` | resolves index via `f_70008bb110` then virtual-dispatches using `+0xa0` | I |
| `0x70008c0b88` | this-adjusting thunk: redispatches to the object's virtual slot `+0x90` and returns its `x0` | I |
| `0x70008c0bb4` | vtable slot 18: copies name with strncpy, returns ordering bool | C |
| `0x70008c0da4` | vtable slot 23: bounds-checks `x1` against the `+0x88` count and forwards to `f_70000e3b50`, returning... | I |
| `0x70008c0dec` | builds string member using `+0x950` vtable and `f_70008c0f28` | I |
| `0x70008c0f28` | vtable slot 6: tail-dispatches the virtual at `+0x28` and converts its integer result to float | I |
| `0x70008c0f48` | constant stub: sets `x0` = 0 and returns (vtable slot 11) | I |
| `0x70008c0f50` | constant stub: sets `x0` = 0 and returns (vtable slot 14) | I |
| `0x70008c0f58` | constant stub: sets `x0` = 0 and returns (vtable slot 15) | I |
| `0x70008c0f60` | destructor: restores vtable from `+0x950`, releases flagged `+0x20` | I |
| `0x70008c0fdc` | destructor variant also tail-calling `f_70008c1078` and `f_70008c108c` | I |
| `0x70008c1064` | throws `std::length_error` for the `vector` at `+0x4c0`, then tails to the out_of_range reporter | C |
| `0x70008c1078` | throws `std::out_of_range` for the `vector` at `+0x4c0`, then tails to `f_70008c108c` | C |
| `0x70008c108c` | constructs string field: marks `+0x8`, calls `f_70008c11dc` | I |
| `0x70008c11dc` | identical constructor variant calling `f_70008c132c` | I |
| `0x70008c132c` | vtable slot 0: sets vtable from `+0x938`, frees flagged `+0x40` | I |
| `0x70008c13d0` | unreachable trap stub, 8 lines: vtable slot 1 holds 4 `rt_udf` sites and no operations | I |
| `0x70008c13e0` | compares short or long string representation with memcmp | C |
| `0x70008c1498` | string lookup: strlen and memcmp, then `f_70008c1520` | C |
| `0x70008c1520` | returns short buffer `+0x29` or heap pointer `+0x38` by flag | I |
| `0x70008c1538` | constructs string at this`+0x40` from strlen input, tails `f_70000e38a8` | C |
| `0x70008c156c` | returns the string at `+0x40`: inline buffer `+0x41` when the type byte is set, else the heap pointer... | I |
| `0x70008c1584` | this-adjusting thunk: redispatches to the virtual at `+0x90` with the same `x0` and four arguments | I |
| `0x70008c15b0` | constant stub: sets `x0` = 2 and returns (vtable slot 2) | I |
| `0x70008c15b8` | empty function, 5 lines: vtable slot 3 is prologue and return only | I |
| `0x70008c15bc` | empty function, 5 lines: vtable slot 1 is prologue and return only | I |
| `0x70008c15c0` | vtable slot 16: tail-calls `f_7000a14e70` with the widget's string and the `+0x68` member as the thir... | I |
| `0x70008c15e4` | builds object via `f_70008c11dc` then formats with `f_7001c1fbf0` | I |
| `0x70008c1638` | vtable slot 19: validates the entered text, filters invalid characters and shows the filtered-cha... | C |
| `0x70008c1978` | setter: zeroes the 32-bit counter at `+0xa0` of the text-entry widget | I |
| `0x70008c1980` | destructor: loads the vtable from `+0x998`, releases the `+0x90` member when flagged, then runs the b... | I |
| `0x70008c1a04` | deleting destructor for the same widget: base teardown at `f_70008c132c` then the delete routine on... | I |
| `0x70008c1a94` | vtable slot 3: forwards to `f_70000e3b50` on the two sub-objects at `+0x68` and `+0x80` | I |
| `0x70008c1ad0` | empty function, 5 lines: vtable slot 4 is prologue and return only | I |
| `0x70008c1ad4` | constant stub: sets `x0` = 0 and returns (vtable slot 5) | I |
| `0x70008c1adc` | constant stub: returns a zero vector register (vtable slot 6) | I |
| `0x70008c1ae4` | clears the widget's text string at `+0x68`: inline bytes, the length at `+0x70` and the first heap byte | I |
| `0x70008c1b0c` | constant stub: sets `x0` = 0 and returns (vtable slot 8) | I |
| `0x70008c1b14` | constant stub: sets `x0` = 0 and returns (vtable slot 9), a sibling of the slot-8 stub | I |
| `0x70008c1b1c` | getter: returns the 32-bit field at `+0x9c` (vtable slot 10) | I |
| `0x70008c1b24` | constant stub: sets `x0` = 2 and returns (vtable slot 11) | I |
| `0x70008c1b2c` | returns the secondary string at `+0x80`: inline buffer `+0x81` or the heap pointer at `+0x90` | I |
| `0x70008c1b44` | empty function, 5 lines: vtable slot 21 is prologue and return only | I |
| `0x70008c1b48` | constant stub: sets `x0` = 0 and returns (vtable slot 22) | I |
| `0x70008c1b50` | formats a label into the caller's buffer with snprintf from the string pairs returned by `f_70008c`... | C |
| `0x70008c1c3c` | formats the name at `+0x7c` and the string at `+0xa0` into a `0x20`-byte buffer with snprintf | C |
| `0x70008c1c80` | six-argument variant of the label formatter, taking its text pair from `f_70008c11dc` before snprintf | C |
| `0x70008c1d6c` | vtable slot 0: destroys member `+0xd0` and base `f_70008c132c` | I |
| `0x70008c1e14` | deleting destructor: runs `f_70008c1d6c`, then the delete routine on the `+0x18`-adjusted pointer | I |
| `0x70008c1e40` | vtable slot 3: atoi parse then stores `+0x78` and `+0x98` | C |
| `0x70008c1e80` | vtable slot 4: formats max(`+0x68`, `x1`) into a `0x20`-byte buffer with the name at `+0x7c` | C |
| `0x70008c1edc` | vtable slot 7: formats the two strings at `+0xa0` and `+0xb8` with the name at `+0x7c` into a `0x20`-byte... | C |
| `0x70008c1f24` | vtable slot 21: stores the clamped range into `+0x68`/`+0x6c`, then formats the label with snprintf | C |
| `0x70008c1fb0` | vtable slot 8: when the float at `+0xdc` is positive, builds the label from the `+0xd0` holder and th... | I |
| `0x70008c2180` | vtable slot 9: second copy of the `+0xdc`/`+0x74` label builder for the next label row, returning 1 | I |
| `0x70008c2350` | getter: returns the 32-bit field at `+0x6c` (vtable slot 10) | I |
| `0x70008c2358` | returns the address of the label text at `+0x7c` (vtable slot 13) | I |
| `0x70008c2360` | vtable slot 16: tail-calls `f_7000a14360` with the widget string and the int at `+0x78` | I |
| `0x70008c2384` | getter: returns the 32-bit field at `+0x78` (vtable slot 5) | I |
| `0x70008c238c` | returns the int at `+0x78` converted to float (vtable slot 6) | I |
| `0x70008c2398` | constant stub: sets `x0` = 1 and returns (vtable slot 11) | I |
| `0x70008c23a0` | getter: returns the 32-bit field at `+0x68` (vtable slot 14) | I |
| `0x70008c23a8` | getter: returns the 32-bit field at `+0x6c`, reached through vtable slot 15 | I |
| `0x70008c23b0` | tail-call thunk into the vtable-slot-273 option builder that fills the `HOURS`/`MINUTES`/DAYS/`SECONDS`... | I |
| `0x70008c23c0` | vtable slot 273: fills the option dictionary at `+0xcb8` with `HOURS`, `MINUTES`, `DAYS`, `SECONDS`... | C |
| `0x70008c2470` | zeroes `0x110` bytes at this`+0x10` with memset | C |
| `0x70008c24c4` | resets animation fields `+0x118`..`+0x13c`, sets `+0x13c` to 3 | I |
| `0x70008c24f0` | sets byte flag `+0x144` from low bit of `x1` | I |
| `0x70008c2508` | advances double timer at `+0x118` when flag `+0x144` set | I |
| `0x70008c2588` | formats a countdown label: an invalid marker when the `+0x140` code is 5, else the `days`/`hours`/m... | C |
| `0x70008c284c` | initialises vptr from `+0xc80` and calls `f_70008a8954` | I |
| `0x70008c28c4` | links node at `+0x8` into singleton `+0xf70`, calls `f_700087121c` | I |
| `0x70008c2914` | allocates and constructs object for slot `+0x4e8` when empty | C |
| `0x70008c2970` | virtual-calls slot 1 of object at `+0x4e8` | I |
| `0x70008c29a8` | bool test on singleton `+0xc98`, with cleanup path freeing memory | C |
| `0x70008c29d0` | vtable slot 7 of the text-entry widget: accepts character codes up to `0x2c` and calls the Enter Te... | C |
| `0x70008c2a60` | vtable slot 8: ignores the key unless (`x1+0x26` & `0x3f`) == `0x25`, then clears the text buffer at `+0x10` | I |
| `0x70008c2ae4` | vtable slot 10: filters typed characters with isprint and appends the accepted ones to the text s... | I |
| `0x70008c2c68` | this-adjusting thunk: subtracts 8 from `x0` and tail-calls the character filter at `f_70008c2ae4` | I |
| `0x70008c2c70` | vtable setup: installs the tables at `+0xc80` and `+0xca8` into the two sub-objects at `+0x0` and `+0x28` | I |
| `0x70008c2c98` | frees the object: tail to operator delete with `x0` unchanged (vtable slot 1) | I |
| `0x70008c2c9c` | empty function, 5 lines: vtable slot 11 is prologue and return only | I |
| `0x70008c2ca0` | empty function, 5 lines: vtable slot 12 is prologue and return only | I |
| `0x70008c2ca4` | vtable setup for a secondary base: installs the `+0x6c8` tables into `x0-0x8`, `x0` and `x0+0x20` | I |
| `0x70008c2cd0` | frees the secondary base: subtracts 8 from `x0` and tails to operator delete | I |
| `0x70008c2cd8` | empty function, 5 lines: vtable slot 3 of the secondary base is prologue and return only | I |
| `0x70008c2cdc` | empty function, 5 lines: vtable slot 4 of the secondary base is prologue and return only | I |
| `0x70008c2ce0` | frees the object: tail to operator delete (vtable `0x700218f788` slot 1) | I |
| `0x70008c2ce4` | virtual dispatch helper: adds the halved offset at `+0x20` to the pointer at `+0x10` and tail-calls t... | I |
| `0x70008c2d00` | setter: stores the table pointer at `+0x7a0+0x10` into the object at `x0` (the UI::`DisplayText` user c... | I |
| `0x70008c2d14` | vtable slot 2: feeds the visitor object at `x2` (its `+0xc` length and `+0x10` data) into `f_70008c2d6c` | I |
| `0x70008c2d58` | empty function, 5 lines: vtable slot 3 is prologue and return only | I |
| `0x70008c2d5c` | frees the object: tail to operator delete (vtable `0x700218f7b0` slot 1) | I |
| `0x70008c2d60` | getter: returns the `ScreenFlow` object address at `+0xdc0` | C |
| `0x70008c2d6c` | adjusts pointer `+0x0` by its own value then tails `f_70018a38a0` | I |
| `0x70008c2d90` | vtable slot 274: forwards the `+0xdc0` `ScreenFlow` object and the table at `+0x4f0` to `f_70018a38a0` | C |
| `0x70008c2da4` | initialises two pointers: `+0x10` points to this`+0x8` | I |
| `0x70008c2dc0` | destructor: vtable from `+0x7e0`, frees member `+0x18` under lock | I |
| `0x70008c2e50` | deleting destructor: `f_70008c2dc0` then tail free | C |
| `0x70008c2e80` | assigns member `+0x10`, reallocating via `f_70008b84b0` | I |
| `0x70008c2f40` | clears container: frees heap block at `+0x8` under lock | I |
| `0x70008c3170` | destroys container: `f_70008c2f40` then free and `f_7000899b60` | C |
| `0x70008c3210` | vtable slot 2: iterates the container at `+0x8`..`+0x10` in the global at `+0xe60`, calling `f_700089935`... | I |
| `0x70008c32c0` | vtable slot 3: walks the `+0xe60` holder and calls `f_700089eea0` on each element of the `+0x8` vector | I |
| `0x70008c3340` | vtable slot 4: splices the object into the head of the `+0xe60` list and notifies via `f_70008a2920`... | I |
| `0x70008c3420` | initialises object with `f_70018a38a0` and zeroes first field | I |
| `0x70008c34b0` | constructor setting vtable from result`+0x818` | I |
| `0x70008c34e0` | tail-call to `f_7000895084`, the class's shared init/teardown routine (vtable slot 0) | I |
| `0x70008c34e4` | tail-call thunk: forwards unchanged to `f_70008c34e0` (vtable slot 1) | I |
| `0x70008c34e8` | UI routine calling `f_700088ff40`, `f_70008963c0` and `f_70008c3a78` | I |
| `0x70008c3650` | tail-call thunk into the vtable-slot-275 option builder that fills the inline-keyboard character... | I |
| `0x70008c3660` | vtable slot 275: fills the `+0xd98` option dictionary with the `IS_INLINE`, `NUM_INLINE_CHARS`,... | C |
| `0x70008c3758` | this-adjusting thunk: redispatches to the virtual at `+0x60` with `x3` passed through | I |
| `0x70008c3784` | vtable slot 12: builds the coloured "`^c%d^`" rich-text prefix and appends the following text int... | C |
| `0x70008c3960` | constructor zeroing `+0x1060` and `+0x1068` after `f_70008902bc` | I |
| `0x70008c39b0` | tail-call to `f_7000890364`, the base teardown shared by the destructor thunks of this class | I |
| `0x70008c39b4` | this-adjusting destructor thunk: subtracts `0x20` from `x0` and tails to `f_70008c39b0` | I |
| `0x70008c39bc` | this-adjusting destructor thunk: subtracts `0x28` from `x0` and tails to `f_70008c39b0` | I |
| `0x70008c39c4` | plain destructor thunk: tails to `f_70008c39b0` without adjusting `x0` | I |
| `0x70008c39c8` | this-adjusting destructor thunk on the second base: subtracts `0x20` and tails to `f_70008c39b0` | I |
| `0x70008c39d0` | this-adjusting destructor thunk on the third base: subtracts `0x28` and tails to `f_70008c39b0` | I |
| `0x70008c39d8` | allocates `0x1078`-byte object with operator new and constructs it | C |
| `0x70008c3a34` | setter: clears the byte at `+0x1070` of the object (vtable slot 2) | I |
| `0x70008c3a40` | releases the `+0x1060` allocation with `f_70005bf9c4`, nulls it, and clears the `+0x6d8` byte | I |
| `0x70008c3a78` | compares names with strcmp then virtual-dispatches | C |
| `0x70008c3b50` | builds the `NSW_KEYBOARD` texture name from the width/height at `+0x388`/`+0x38c` and loads it into +... | C |
| `0x70008c3cd8` | returns the `+0xd98` table entry at index `x1` (`0x18`-byte stride) | I |
| `0x70008c3cec` | vtable slot 17: allocates a `0x28`-byte record for index `x1` of the `+0xd98` table and registers it th... | I |
| `0x70008c3d8c` | vtable slot 18: dispatches the visitor at `x2` through its first slot, then tails to `f_70008b8530` | I |
| `0x70008c3dc4` | calls `f_700088feb8` on the object, then tails to `f_70008b8530` (vtable `0x700218faf8` slot 1) | I |
| `0x70008c3de8` | virtual dispatch helper: adds the halved offset at `+0x20` to the pointer at `+0x10` and tail-calls t... | I |
| `0x70008c3e04` | parses option text with atoi and applies via `f_7000aa617c` | C |
| `0x70008c3ff4` | parses one option value from text (atoi, strlen) and applies it through `f_70007df500` after a boun... | I |
| `0x70008c422c` | index range guard then resolves via `f_70018a38a0` | C |
| `0x70008c42d4` | same option-index guard variant calling `f_70018a38a0` | C |
| `0x70008c4384` | parses two-part option with atoi, range-guarded | C |
| `0x70008c4460` | builds or defaults option value via `f_70008be208` | I |
| `0x70008c451c` | reads option value via `f_70008bb110` with range-guard error path | I |
| `0x70008c45a4` | applies parsed option via `f_70008a0b00` and `f_70008a044c` | I |
| `0x70008c46f4` | option apply using `+0x990` table then `f_70008a044c` | I |
| `0x70008c47a4` | atoi parse with different range-error path `f_70008be448` | C |
| `0x70008c4870` | parses into stack halfword `+0x1c` with range guard | I |
| `0x70008c4930` | reads byte option through `f_70008c0aac` after `f_70018a38a0` | I |
| `0x70008c49c8` | atoi parses and advances index via `f_70008c0ae8` | C |
| `0x70008c4a60` | resolves index via `f_70008c0b34` after `f_70018a38a0` | I |
| `0x70008c4af8` | frees the object: tail to operator delete (vtable `0x700218fc70` slot 1) | I |
| `0x70008c4afc` | vtable slot 2: checks `x3` against the `+0x18` count, then forwards the `0x18`-stride element to f_7000... | I |
| `0x70008c4b88` | vtable slot 3: bounds-checks `x3` and the `+0xc0` handler, then tail-dispatches it for the `0x18`-strid... | I |
| `0x70008c4bd8` | getter: returns the 64-bit field at `+0x18` (vtable slot 4) | I |
| `0x70008c4be0` | constant stub: sets `x0` = 1 and returns (vtable slot 5) | I |
| `0x70008c4be8` | calls `f_700088feb8` then tails to `f_70008b8530`, a sibling of `0x70008c3dc4` on another vtable | I |
| `0x70008c4c0c` | virtual dispatch helper for the third vtable: adds the halved `+0x20` offset and tail-calls the slo... | I |
| `0x70008c4c28` | logs "`NOTIFICATION DISPLAYING`" and stores the current chrono timestamp into the `+0xf0` field | C |
| `0x70008c4c60` | logs "`NOTIFICATION PRESSED`", dispatches the notification index at `+0xe9` (max 0xf) into its hand... | C |
| `0x70008c4d50` | logs "`NOTIFICATION CLOSED`", dispatches the `+0xe9` index into the close-handler table and returns 0 | C |
| `0x70008c4e30` | constructor: vtable from `f_7000895024`, zeroes `+0xf0` and `+0x50` | I |
| `0x70008c4e64` | tail-call to `f_7000895084`, the shared init/teardown entry (vtable `0x700218fcd8` slot 0) | I |
| `0x70008c4e68` | tail-call thunk: forwards unchanged to `f_70008c4e64` (vtable slot 1) | I |
| `0x70008c4e6c` | returns the `+0xe28` table entry at index `x1` (`0x18`-byte stride) | I |
| `0x70008c4e80` | vtable slot 17: allocates a `0x28`-byte record at index `x1` of the `+0xe28` table and registers it via... | I |
| `0x70008c4f20` | vtable slot 18: dispatches the visitor at `x2` through its first slot, then tails to `f_70008b8530` | I |
| `0x70008c4f58` | calls `f_700088feb8` then tails to `f_70008b8530`, the third copy of that pattern | I |
| `0x70008c4f7c` | virtual dispatch helper for the fourth vtable, with two trap sites after the call | I |
| `0x70008c4fa0` | vtable slot 276: fills the record at `+0xe28` with two packed tag words and the `+0x50` pointer pair | I |
| `0x70008c501c` | zero-initialises object, sets vtable from singleton `+0xe10` | I |
| `0x70008c503c` | stores six dword arguments into fields `+0xc` through `+0x24` | I |
| `0x70008c5068` | stores six 32-bit fields (`+0xc`, `+0x10`, `+0x14`, `+0x18`, `+0x1c`, `+0x24`) of the moment record from `x1`..`x6` | I |
| `0x70008c507c` | tests masked id `0x21108949` via `f_70005398c0`, returns boolean | I |
| `0x70008c50c8` | loads container at `x19+0x658` and tails `f_70007ab948` | I |
| `0x70008c554c` | forwards to `f_70007ab948` on the tree or list at `+0x848` of the object | I |
| `0x70008c5560` | clears trees at `+0xc98` via `f_70008d9090` and `f_70008d91f0` | I |
| `0x70008c5830` | vtable slot 0 teardown of trees at `+0x848` | I |
| `0x70008c5c44` | destroys vectors at `+0x6b0` and `+0x6c8` | I |
| `0x70008c5db8` | frees list at `+0x188` then tails `f_700185c110` | I |
| `0x70008c5f38` | deleting destructor: tears down the trees at `+0x848` via `f_70008c5830`, then releases the object wi... | I |
| `0x70008c5f70` | vtable slot 6: takes the mutex at `+0x658`, walks the `+0xd08` list and calls `f_70007abba8` for each node | I |
| `0x70008c618c` | acquires the mutex at `+0x658` (tail to `f_700151eb1c`); three menu-state callers use it | I |
| `0x70008c6194` | releases the mutex at `+0x658` (tail to `f_700151eb24`), the counterpart of the lock helper | I |
| `0x70008c619c` | vtable slot 5: under the `+0x658` lock rebuilds the `+0xd40` container and reports through the mode-a... | I |
| `0x70008c61f4` | vtable slot 4: resets the `+0xde8` list with `f_70008d9248`, then zeroes `+0xde8`, `+0xdf0` and `+0xdf8` | I |
| `0x70008c6230` | vtable slot 3: large arena-state rebuild calling `f_70008dc460`, then `f_700181c83c` and `f_700184aca0`... | I |
| `0x70008c652c` | loads a team's record (`name`, `abbreviation`, `location`, `wins`, `losses`, `audio_comm_name`) i... | C |
| `0x70008c6df0` | loads a team's uniform set (cap, jersey and sleeve, home and away, plus favourite colours) from J... | C |
| `0x70008c9778` | tail-calls `f_700185c110` with `x0` = 0 (the false branch of the shared flag helper) | I |
| `0x70008c9780` | tail-calls `f_700185c110` with `x0` = 1 (the true branch of the same flag helper) | I |
| `0x70008c9788` | getter: returns the 32-bit arena field at `+0xe58` (the current sub-mode) | I |
| `0x70008c9790` | checks mode `+0xfb8` equals 1 then advances state | I |
| `0x70008c97e0` | rebuilds the arena player pools and logs the sizes of the free, my-team, opponent and map player... | C |
| `0x70008c9d40` | stores byte at `+0x69c` and dword `+0xe58` | I |
| `0x70008c9d60` | getter: returns the 64-bit pointer at `+0x670` (the arena player vector) | I |
| `0x70008c9d68` | getter: returns the 32-bit field at `+0x6a8` | I |
| `0x70008c9d70` | sets the arena sub-mode at `+0xe58`, logging "`Arena Sub Mode Transitioning from [%u] to [%u]`" | C |
| `0x70008c9dac` | branches on `+0xe58` range 4..12, calls `f_7000a6d050` | I |
| `0x70008c9ec0` | getter: returns the byte flag at `+0x69c` | I |
| `0x70008c9ec8` | getter: returns the 32-bit team id field at `+0x67c` | I |
| `0x70008c9ed0` | tests `+0x680` against 999 then tails `f_7000953f70` | I |
| `0x70008c9ef4` | predicate: returns 1 when the byte at `+0x69c` is zero, 0 otherwise | I |
| `0x70008c9f04` | returns whether byte `+0x69c` is zero, tails `f_700185c110` | I |
| `0x70008c9f14` | reads 3-byte colour at `+0xb80` indexed by `x1` | I |
| `0x70008c9f74` | reads 3-byte colour at `+0x7cc` indexed by `x1` | I |
| `0x70008c9fd4` | decomposes colour at `+0xb80`, calls `f_70013f0dd8` | I |
| `0x70008ca0b4` | conditionally copies colour objects at `+0x8b0` | I |
| `0x70008ca100` | copies colour struct fields and destroys strings | I |
| `0x70008caac8` | parses a uniform colour attribute (atoi plus string split with memmove) and reports the out-of-bo... | C |
| `0x70008cadc0` | builds colour from `x2` fields, calls `f_7000a63c90` | I |
| `0x70008caeb0` | second uniform colour parser: writes the value through `f_70007adf64` with the same out-of-bounds m... | C |
| `0x70008cb178` | sets uniform colour at `+0x8a8`, warns via `f_70007adce4` | C |
| `0x70008cc3e8` | looks up the `arena_team` description from the team JSON at `+0xc8c` through `f_7000a659c0` | C |
| `0x70008cc43c` | allocates `0x48` bytes and stores result at `+0x1170` | I |
| `0x70008cc46c` | frees object at `+0x1170` via `f_70009456c8` | I |
| `0x70008cc47c` | virtual call slot `+0x8` on object at `+0x1170` | I |
| `0x70008cc4b0` | checks flag `+0x69c`, calls `f_70008cc510` on `+0x760` | I |
| `0x70008cc510` | rebuilds player table `+0xcf8`, logs team player count | C |
| `0x70008cc798` | counts the players on both teams before and after the generation pass, logging the `BEFORE` and... | C |
| `0x70008cc930` | generates a created player's attributes and appearance from the stat, appearance and attribute na... | C |
| `0x70008cd1d0` | rebuilds the team roster from the `arena_player` table, logging the starting count and writing... | C |
| `0x70008cd9b0` | parses the `arena_player` JSON list into the player records, logging each new player; tail-calls... | C |
| `0x70008ce3b0` | indexes hash table with stride `0x1d23` via `f_70018c1f90` | I |
| `0x70008ce530` | walks player table `+0xcf8` freeing nodes via `f_7000011b50` | I |
| `0x70008ce730` | reads the "`face_scan_guid`" token and stores the resulting id in the player's `+0x94` field, refre... | C |
| `0x70008ce8e0` | parses the `player_attributes` table (`hit_zones`, `bat_prc_c_field`) into the player object, con... | C |
| `0x70008cee60` | parses the `player_stats` table into the player object, reading the `energy` field | C |
| `0x70008cf480` | searches list `+0xcf8` for node key `+0x20` equal `x1` | I |
| `0x70008cf4d0` | looks up the lineup entry at `+0x6c0` and logs an error when that slot holds no valid player | C |
| `0x70008cf7c0` | searches tree `+0xcb8` by key `+0x20`, returns `+0x28` | I |
| `0x70008cf810` | walks tree `+0xcb0`..`+0xcb8`, returns node field `+0x28` | I |
| `0x70008cf8b0` | iterates tree at `+0xcb0` calling `f_70018450e8` per node | I |
| `0x70008cf9d0` | searches tree `+0xcd0` by key `+0x20`, returns `+0x28` | I |
| `0x70008cfa20` | pops free-list head from `+0xca0` into `+0xd00` | I |
| `0x70008cfa50` | releases cache list `+0xd00` and logo buffer `+0xc80` | I |
| `0x70008cfb64` | returns the 64-bit field at `+0xd00` of the object at `x0` | I |
| `0x70008cfb6c` | loads `CROSS/DefaultLogo`/`DD_DefaultLogo.bin` as the default logo, releasing the previous buffer... | C |
| `0x70008cfee4` | loads `DD_DefaultLogo.bin` when `+0xc80` buffer empty | C |
| `0x70008cff58` | copies default logo bytes with memcpy `f_7001c1fba0` | C |
| `0x70008cffd0` | looks up logo path around `+0x848`, calls `f_70007abca4` | I |
| `0x70008d0108` | checks virtual slot value 2 then rebuilds logo at `+0x848` | I |
| `0x70008d0178` | formats the team file path "`%s%d/team.xml`" from the arena_teams base and returns it as a `std::s`... | C |
| `0x70008d028c` | formats the team logo path "`%s%d/logo.bin`" from the arena_teams base into a `std::string` | C |
| `0x70008d03a0` | parses the `arena_team` `response` and applies the team's primary and secondary uniform colours,... | C |
| `0x70008d2c30` | copies uniform colour at `+0xd10` via `f_70008ca100` | I |
| `0x70008d2ca0` | handles colour index 0..2 using table at `+0xd48` | I |
| `0x70008d2d90` | walks the `arena_player` entry and fills the `appearance_names`, `stat_names` and... | C |
| `0x70008d3380` | parses the `arena_player` `appearance_names` block only when the `+0xc98` and `+0xca0` pointers diffe... | C |
| `0x70008d3b74` | queries `LogoAll` at `+0x848` via `f_70007abd0c` | C |
| `0x70008d3bcc` | frees list at `+0xe08` and zeroes head at `+0xe00` | I |
| `0x70008d3c10` | builds list at `+0xe08`, frees nodes via `f_7000011b50` | I |
| `0x70008d3da8` | copies three colour bytes to `+0xb80` index `x1` | I |
| `0x70008d3dcc` | copies colour bytes to `+0x7cc` and `+0x7d4` indexed `x1` | I |
| `0x70008d3df0` | reads the primary/secondary `saturation` and `brightness` tokens and stores the resulting value i... | C |
| `0x70008d3f64` | tests (field at `+0xc00`+8 and `0xfffffffe`) equals 2 | I |
| `0x70008d3f84` | returns whether field at `+0xc00`+8 is below 1 | I |
| `0x70008d3fa0` | zeroes block at `+0xe5c` and dword at `+0xe94` | I |
| `0x70008d3fbc` | stores dword at `+0xe5c` indexed by `x1` when <=1 | I |
| `0x70008d3fd4` | reads byte table `+0xe64` indexed by `x1` when <=25 | I |
| `0x70008d400c` | writes byte table `+0xe64` indexed by `x1` when <=25 | I |
| `0x70008d4040` | runs large body only when `x0` equals `0x13e` | I |
| `0x70008d4754` | forwards id `0x13e` and `+0x548` to `f_70005e6830` | I |
| `0x70008d479c` | maps rating thresholds `0x383` and `0x31f` to mode 7 | I |
| `0x70008d4808` | compares the series name at `+0x6f8` against the World/`Championship Series` names and returns the... | C |
| `0x70008d4aac` | second copy of the series-name classifier, reading the field at `+0x718` instead of `+0x6f8` | C |
| `0x70008d4d50` | indexes pointer table `+0x7a8`/`+0x7b8` by `x1` and flag `x2` | I |
| `0x70008d4d70` | indexes table `+0x7a8`/`+0x7b8` by `x1` and flag `x3` | I |
| `0x70008d4d90` | looks up `home_uniform_id` inside the `uniforms` map and returns the uniform id through the out p... | C |
| `0x70008d4e20` | scans the `arena_player` and `singles_player` entries for the `roster_area`/`order` slot, logging... | C |
| `0x70008d58c0` | destroys string at `+0xea8` when flag `+0x18` set | I |
| `0x70008d5910` | moves schedule entries with memmove and rebuilds tree | C |
| `0x70008d5c84` | rebuilds tree via `f_700184a3f0` and `f_700184e424` | I |
| `0x70008d5df0` | returns `0xa5` when mode `+0xfb8` equals 1 | I |
| `0x70008d5e8c` | maps `0x5f`..`0x72` through table at `+0x134`, else `0xaa` | I |
| `0x70008d5eb0` | clamps `x1` to `0xaa` outside range `0xab`..`0xb5` | I |
| `0x70008d5ec4` | maps `x1` through range checks `-0x10`/`-0xb`/`-0x6` to indices | I |
| `0x70008d5f10` | reads the `schedule`/`series`/`game` node's `home_team` and `away_team` ids and resolves the team... | C |
| `0x70008d6110` | loads a `team` record from the `team` JSON node: `name`, `location`, `special_logo_id`,... | C |
| `0x70008d6400` | loads a `team` into the `pool` entry at `team_index`: `name`, `special_logo_id` and `score`, call... | C |
| `0x70008d68c8` | branches on `+0x105c` calling `DiamondDynasty` helper `f_70009062fc` | C |
| `0x70008d69c8` | fills a placeholder team city from the "`Lichtenstein`"/"`New Orleans`" pair when the league team... | C |
| `0x70008d6e1c` | combines mode checks `+0xfb8` and `+0x105c` with flag `+0xf88` | I |
| `0x70008d6e60` | returns 1 when the byte at `+0xf88` of the object is zero, otherwise 0 (boolean query) | I |
| `0x70008d6e70` | checks `+0xf8c` in 3/4 and `+0xfa0` equals 5 | I |
| `0x70008d6ed4` | initialises counters at `+0x1100`..`+0x1124` then large body | I |
| `0x70008d6ef0` | emits the `MiniSeasonGameEnter` telemetry event with `mini_season_id`, `challenge_id`,... | C |
| `0x70008d75c0` | rebuilds the selected team's player list from `arena_player`/`singles_player`, logging "... | C |
| `0x70008d7ce0` | erases vector range at `+0x558` with memmove, calls `f_70008d8c20` | C |
| `0x70008d7e60` | destructor releasing container at `+0x558` via `f_70015410b4` | I |
| `0x70008d7f40` | tests `+0x6a0`==1 and `+0x6a4`==1, returns boolean | I |
| `0x70008d7f60` | walks list at `+0xe28` freeing nodes via `f_7000011b50` | I |
| `0x70008d8030` | searches list `+0xe28` by key `+0x1c`, returns `+0x20` | I |
| `0x70008d80b0` | guarded one-time init at `+0xe48` with `__cxa_guard_acquire` | C |
| `0x70008d81c0` | vtable slot 2 stub returning the constant mode id 3 | I |
| `0x70008d81c8` | vtable slot 7 stub returning 0 | I |
| `0x70008d81d0` | vtable slot 8 getter returning the byte at `+0xf28` of the mode object | I |
| `0x70008d81d8` | destructor of string container at `+0xe10` | I |
| `0x70008d8228` | destroys container `+0x528` then calls delete `f_7001541118` | I |
| `0x70008d8288` | deleting destructor calling `f_7001541118` on this | I |
| `0x70008d82b0` | sets flag before object, clears `+0xf4`, frees tree | I |
| `0x70008d84e0` | releases optional string at `+0x58` when flag `+0x48` set | I |
| `0x70008d85a0` | walks list at `[x0]` destroying nodes with `f_70015410b4` | I |
| `0x70008d8660` | destroys member lists via `f_70008d8890` and `f_70008d8950` | I |
| `0x70008d8890` | walks list at `[x0]` freeing nodes via `f_70015410b4` | I |
| `0x70008d8950` | walks list at `[x0]` freeing nodes via `f_70015410b4` | I |
| `0x70008d8a10` | walks list at `[x0]` freeing nodes via `f_70015410b4` | I |
| `0x70008d8ad0` | destroys container `+0x550` then delete via `f_7001541118` | I |
| `0x70008d8b30` | destroys `+0x558` container, releases `+0x4c0`, tails `f_70008d8c20` | I |
| `0x70008d8c0c` | `std::vector` range-check helper for the `vector` at `+0x4c0`: calls the length_error thrower, then t... | C |
| `0x70008d8c20` | erases elements at `+0x560` with memmove and `f_70000e3894` | C |
| `0x70008d8e80` | points a member at the string at `+0x560` and releases the old buffer at `+0x68` when the `+0x58` flag... | I |
| `0x70008d8f4c` | destructor calling `f_70008d8e80` then delete `f_7001541118` | I |
| `0x70008d8f78` | recursively frees tree nodes via `f_70015410b4` | I |
| `0x70008d8fd0` | walks list at `[x0]` freeing nodes via `f_70015410b4` | I |
| `0x70008d9090` | recursively destroys tree, freeing nodes with `f_70015410b4` | I |
| `0x70008d90e8` | recursively frees tree nodes via `f_70015410b4` | I |
| `0x70008d9140` | recursively frees tree nodes via `f_70015410b4` | I |
| `0x70008d9198` | recursively frees tree nodes via `f_70015410b4` | I |
| `0x70008d91f0` | recursively frees tree nodes via `f_70015410b4` | I |
| `0x70008d9248` | recursively frees tree nodes via `f_70015410b4` | I |
| `0x70008d92a0` | recursively frees tree nodes and payload via `f_70015410b4` | I |
| `0x70008d9328` | recursively frees tree and releases `+0x4c0` via `f_700000e650` | I |
| `0x70008d93a0` | `std::vector` at `+0x4c0` out-of-range check: raises length_error through `f_700000e650` with no tail d... | C |
| `0x70008d93c0` | vector insert at `+0x4c0` using memmove and `f_70000e3894` | C |
| `0x70008d950c` | `std::vector` at `+0x4c0` range-check helper ending in a tail call to `f_70008d9520` | C |
| `0x70008d9520` | recursively frees nodes with strings and `+0x4c0` buffers | I |
| `0x70008d9578` | `std::vector` at `+0x4c0` range-check helper reached from the player-list parser; throws through f_70... | C |
| `0x70008d9590` | moves one fixed-stride element inside a vector: the index is computed with the `0x6db7b6db` recipro... | I |
| `0x70008d98b0` | `std::vector` at `+0x4c0` range-check helper called from the element-move routine `f_70008d9590` | C |
| `0x70008d98d0` | erases vector range computed from `+0x0` pointers | I |
| `0x70008d9a2c` | inserts element with memmove, destroying old strings | C |
| `0x70008d9b60` | `std::vector` at `+0x4c0` range-check helper used by the league entry builders; throws through f_7000... | C |
| `0x70008d9b80` | grows vector using `0xcccc` pattern then calls `f_70008d9cfc` | I |
| `0x70008d9cfc` | copies element into new buffer with memmove | C |
| `0x70008d9e40` | `std::vector` at `+0x4c0` range-check helper shared by five callers including `f_70008d9e60` | C |
| `0x70008d9e60` | rebuilds vector via `f_70008da110` and `f_70008d9cfc` | I |
| `0x70008da110` | destroys vector elements and releases `+0x4c0` | I |
| `0x70008da1ec` | `std::vector` at `+0x4c0` range-check helper used by the team player-list rebuild, tail to `f_70008da200` | C |
| `0x70008da200` | constructs object using universalProfile helper `f_7000a23bcc` | C |
| `0x70008da638` | zeroes dword in 2x6 table at `+0x204` indexed `x1`,`x2` | I |
| `0x70008da660` | vector rebuild with memmove and `f_70008d950c` | C |
| `0x70008da84c` | replaces the object's container contents from another one by memmove and zeroes the `+0x18` field;... | I |
| `0x70008db68c` | returns table dword `+0x204` for `x1`<=1, `x2`<=5 | I |
| `0x70008db6c0` | vtable slot 0 teardown of trees via `f_70008e4f68` | I |
| `0x70008dbd60` | frees the buffer range between `+0x0` and `+0x8` that belongs to the `+0x958` owner; destructor-shaped... | I |
| `0x70008dbe24` | destructor releasing string at `+0xfe0` via `f_70015410b4` | I |
| `0x70008dbe74` | unlinks owned pointer then calls `f_70015410b4` on owner | I |
| `0x70008dbeb0` | releases pointer from owner at `+0x958` then deletes | I |
| `0x70008dbeec` | thunk installing the pointer at `+0xf80+0x10` into `x0` and re-dispatching the call through its vtable | I |
| `0x70008dbf14` | vtable slot 1 of the mode object: runs the base teardown `f_70008db6c0` then destroys the local obj... | I |
| `0x70008dbf40` | builds string at `+0x400` with strlen and memmove | C |
| `0x70008dc038` | forwards field at `+0x926` to `f_70008e52b0` then `f_70000e3b50` | I |
| `0x70008dc084` | builds string object via `f_70008e6220` and `f_70000e3b50` | I |
| `0x70008dc118` | creates or returns the "`arena_teams`" table entry for the object at `x0+0x8` | C |
| `0x70008dc1c0` | creates or returns the "`cloud_saves`" table entry for the object at `x0+0x8` | C |
| `0x70008dc268` | creates or returns the "`league_players`" table entry, called from the league player path builder | C |
| `0x70008dc30c` | creates or returns the "`league_coaches`" table entry, called from the coach path builder | C |
| `0x70008dc3b0` | loads draft_list XML path with type 0xe via `f_70008e6220` | I |
| `0x70008dc460` | vtable slot 3 sets state `+0xc4`=3 and calls `f_7000a265d0` | I |
| `0x70008dc768` | stores two dwords at `+0x510`/`+0x514`, returns `+0x198` object | I |
| `0x70008dc780` | returns the engine pointer at `+0x198` reached through the singleton at `+0xa98` (1193 callers) | I |
| `0x70008dc794` | vtable slot 4 sets state 1, clears `+0x419`, calls `f_7000a5ec20` | I |
| `0x70008dc7bc` | mode deactivate: logs the deactivate placeholder message and sets the state field `+0xc4` to 2 | C |
| `0x70008dc7f0` | mode activate: logs the activate placeholder message and sets the state field `+0xc4` to 2 | C |
| `0x70008dc830` | destroys list at `+0x90`..`+0x98` via `f_70008e6330` | I |
| `0x70008dca00` | resets list at `+0x90` with `f_70008e6330` and `f_70008e6440` | I |
| `0x70008dcb80` | allocates `0x28` bytes and initialises list at `+0x78` | I |
| `0x70008dcc78` | finds node in list `+0x78`..`+0x80` via `f_70004c8040` | I |
| `0x70008dcd5c` | frees trees at `+0x30` and `+0x48` via `f_70008e590c` | I |
| `0x70008dcdf0` | iterates list `+0x90`..`+0x98` calling `f_7000a136b0`, returns 1 | I |
| `0x70008dce7c` | tokenizes one field into a fixed array and logs the token count with "... | C |
| `0x70008dcff4` | reads the `use_online_db` flag and applies the player profile attributes, writing the id at `+0x94` | C |
| `0x70008dd090` | loads the profile identity fields (`roster_player_id`, first and last name ids) and logs the miss... | C |
| `0x70008dd1cc` | parses the full player profile into the object: first and last name, `roster_player_id` and the s... | C |
| `0x70008ddd70` | parses the roster player record: `item_id`, `player_type_id`, `series_id`, `rarity_id` and... | C |
| `0x70008de2fc` | applies the `rank` change and the batting attribute updates (`contact_left`, `contact_right`,... | C |
| `0x70008df140` | type-dispatch on `0x7c02`, reports `STRING`/VOID error `f_70008df420` | C |
| `0x70008df420` | converts one loader token to a typed value; reports the string/void type error and rebuilds the t... | C |
| `0x70008df840` | reads the `player_appearances` node's `ACCESSORIES` list, comparing keys with memcmp before copyi... | C |
| `0x70008dfae0` | applies every `player_appearances` token through `f_70008df420`, with a bounds check on the token i... | C |
| `0x70008dfde0` | second `player_attributes` writer: reads the JSON node at `x0` (null checked) and stores the... | C |
| `0x70008e04b0` | virtual call slot `+0x10` on object from `+0xa98`/`+0x198` | I |
| `0x70008e0510` | global accessor resolving singleton via `+0xa98` then `+0x198` | I |
| `0x70008e0570` | parses the `player_stats` table for the league player loader, applying each stat through `f_70008d`... | C |
| `0x70008e08c4` | parses the player identity block: first and last name, `weight`, `height`, `throw_hand` and... | C |
| `0x70008e112c` | returns whether the "`general`" section of the player data exists, looked up under the `+0x0` object | C |
| `0x70008e1298` | queries the `appearance`/`accessories` section of the player data and returns a boolean | C |
| `0x70008e13d0` | queries the `player_attributes` section of the player data and returns a boolean | C |
| `0x70008e1450` | queries the `player_career_stats` section through `f_700099a1f0` and returns a boolean | C |
| `0x70008e14e0` | walks the `player_last_year_stats` list with `f_700099a1e4`, stepping while entries are found | C |
| `0x70008e1574` | inserts string element with memmove, tails `f_70008e16f0` | C |
| `0x70008e16f0` | tests field at `+0xd0`/`+0x198` non-zero through vtable | I |
| `0x70008e1738` | walks container `+0xd0` and calls `f_70008c9788` | I |
| `0x70008e1848` | resolves `+0xa98` object and calls `f_70008c9788` | I |
| `0x70008e18f8` | tests `+0x1c4` nonzero or `+0x1c0` nonzero via `+0xa98` | I |
| `0x70008e1930` | tests object at `+0xfd0` via `f_7000a6d050` | I |
| `0x70008e1974` | compares `+0xfd0` object field `+0x10`, releases strings | I |
| `0x70008e1b3c` | queries `+0xfd0` object via `f_7000a6d050`, returns 0 | I |
| `0x70008e1cb0` | tests id field `+0x1c4` against `0x2743` via `+0xd0` | I |
| `0x70008e1cd4` | tests `+0xc8`==1 and byte `+0x30c` nonzero | I |
| `0x70008e1cec` | clears `+0x1c0`/`+0x1c8` and sets flag at [obj`+0x5f0`] | I |
| `0x70008e1d18` | reads settings object `+0x698` via `f_70008e1ed0` and `f_7000a6d050` | I |
| `0x70008e1ed0` | copies `+0xfd0` settings struct and frees old strings | C |
| `0x70008e20d4` | tests `+0xfd0` object via `f_7000a6d050` | I |
| `0x70008e2118` | tests `+0xfd0` object via `f_7000a6d050` | I |
| `0x70008e215c` | maps `f_70007a4c40` result to `0x1e` or 2 | I |
| `0x70008e219c` | tests `x1` in set 2,`0x1e`, returns boolean | I |
| `0x70008e21b0` | stores dword at `+0x248` indexed by `x1` when <=1 | I |
| `0x70008e21c4` | reads dword at `+0x248` indexed by `x1` when <=1 | I |
| `0x70008e21e0` | stores dword at `+0x250` indexed by `x1` when <=1 | I |
| `0x70008e21f4` | reads dword at `+0x250` indexed by `x1` when <=1 | I |
| `0x70008e2210` | builds vector at `+0xda0` via `f_700181c83c` and `f_70008e54a0` | I |
| `0x70008e2a14` | guarded lazy init of global at `+0x970` | C |
| `0x70008e2abc` | guarded lazy init of global at `+0x978` | C |
| `0x70008e2b64` | checks byte `+0x1a8` of `f_70009b6a1c` result | I |
| `0x70008e2b88` | forwards buffer `+0x458` to `f_7000a65bd8` XML size cap | C |
| `0x70008e2bc8` | appends string at `+0x458` using memmove | C |
| `0x70008e2c80` | destroys vector `+0x478`..`+0x480` via `f_70008e6624` | I |
| `0x70008e2db0` | formats string with snprintf then appends via memmove | C |
| `0x70008e2f40` | resets vector end `+0x478` from `+0x470`, returns `+0x514` | I |
| `0x70008e2f4c` | returns the 32-bit field at `+0x510` of the object at `x0` | I |
| `0x70008e2f54` | returns the 32-bit field at `+0x514` of the object at `x0` | I |
| `0x70008e2f60` | walks container `+0x518`..`+0x520` performing 379 ops | I |
| `0x70008e3070` | parses the `program` record (`sort_priority`, `tickets_earned`, `total_program_tickets`, `stages`... | C |
| `0x70008e3650` | builds element with constant `0x38e3` and `f_70008e6650` | I |
| `0x70008e3760` | inserts or erases a `0x18`-stride element in the program stages vector by memmove, index via the 0x... | I |
| `0x70008e3958` | destructor releasing string at `+0x40` via `f_70015410b4` | I |
| `0x70008e39b0` | destructor of container owning pool at `+0x5f8` | I |
| `0x70008e3a80` | allocates `0x2000`-byte buffer, strcpy and strcat, frees | C |
| `0x70008e3bd0` | copies string with memcpy and calls `f_70008e5100` | C |
| `0x70008e3dc0` | concatenates strings with strncpy/strcat then `f_70008e3a80` | C |
| `0x70008e4068` | stores 24-byte struct at `+0x488`, calls player.set_player_settings | C |
| `0x70008e4098` | sets the byte at `+0x568` of the object to 1 | I |
| `0x70008e40a4` | reads and clears flag byte at `+0x568` | I |
| `0x70008e40b4` | reads pointer table `+0x4d0` indexed by `x1` when <=6 | I |
| `0x70008e40d0` | checks handles `+0x630`/`+0x640` and returns dword `+0x20` | I |
| `0x70008e412c` | deletes buffer at `+0x4c0` and clears `+0x4c8` | I |
| `0x70008e4170` | virtual call slot `+0x10` on singleton from `+0xa98` | I |
| `0x70008e41d0` | virtual call slot `+0x10` on singleton from `+0xa98` | I |
| `0x70008e4230` | virtual call slot `+0x10` on singleton from `+0xa98` | I |
| `0x70008e4290` | virtual dispatch then tails `f_70004b9754` with ids 7,8 | I |
| `0x70008e42f0` | switches the online mode: logs "`Online mode switch, %d -> %d`" and reconfigures the COTW/league/... | C |
| `0x70008e4540` | tail-calls the shared mode handler `f_70004b9754` with constant 0 | I |
| `0x70008e4550` | tail-calls the shared mode handler `f_70004b9754` with constant 1 | I |
| `0x70008e4560` | tail-calls `f_70004b9754` with constant 2 | I |
| `0x70008e4570` | tail-calls `f_70004b9754` with constant 3 | I |
| `0x70008e4580` | tail-calls `f_70004b9754` with constant 7 | I |
| `0x70008e4590` | tail-calls `f_70004b9754` with constant 8 | I |
| `0x70008e45a0` | initialises `+0x670` block, registers menu id 9 | I |
| `0x70008e4640` | initialises `+0x6f0` block, registers menu id 10 | I |
| `0x70008e46e0` | initialises `+0x770` block, registers menu id 11 | I |
| `0x70008e4780` | initialises `+0x7f0` block, registers menu id 12 | I |
| `0x70008e4820` | initialises `+0x870` block, registers menu id 13 | I |
| `0x70008e48c0` | initialises `+0x8f0` block with id `0x28`, tails `f_70005b19d0` | I |
| `0x70008e495c` | vtable slot 2 stub returning 0 | I |
| `0x70008e4964` | vtable slot 8 stub returning the constant 1 | I |
| `0x70008e496c` | deleting destructor thunk: installs the vtable at `+0x5c8`, calls the virtual delete on `+0x8` and ta... | I |
| `0x70008e49b0` | second deleting destructor of the same shape: vtable from `+0x5c8`, virtual delete of the `+0x8` obje... | I |
| `0x70008e49f4` | deleting destructor calling `f_7001541118` on this | I |
| `0x70008e4a18` | destructor walking map at `+0x128` with owner pool `+0x958` | I |
| `0x70008e4bc0` | destructor calling `f_70008e4a18` then delete `f_7001541118` | I |
| `0x70008e4bec` | destroys container `+0x5d0`, calls delete `f_7001541118` | I |
| `0x70008e4c4c` | deleting destructor calling `f_7001541118` on this | I |
| `0x70008e4c70` | walks range `x1`..`x2` freeing nodes via `f_7000011b50` | I |
| `0x70008e4da0` | finds tree node by key `+0x1c`, stores result to `x2` | I |
| `0x70008e4f68` | recursively frees tree nodes via `f_70015410b4` | I |
| `0x70008e4fc0` | destructor releasing container with pool `+0x5f8` then delete | I |
| `0x70008e5098` | destroys container `+0x600` then delete `f_7001541118` | I |
| `0x70008e5100` | grows string buffer with operator new[], strcpy, free | C |
| `0x70008e52b0` | lookup by memcmp over string keys, erases with memmove | C |
| `0x70008e54a0` | resizes vector with memset then calls `f_70008e5618` | C |
| `0x70008e5618` | `std::vector` at `+0x4c0` range-check helper that goes straight to the length_error thrower with no t... | C |
| `0x70008e5630` | resizes vector counted by shift of 2, calls `f_70008e5760` | C |
| `0x70008e5760` | `std::vector` at `+0x4c0` range-check helper with 26 callers; throws length_error via `f_700000e650` | C |
| `0x70008e5780` | shrinks vector using memmove then destroys emptied slots | C |
| `0x70008e590c` | recursively frees tree nodes and payload via `f_70015410b4` | I |
| `0x70008e59a8` | recursively frees tree nodes via `f_70015410b4` | I |
| `0x70008e5a20` | recursively frees tree nodes via `f_70015410b4` | I |
| `0x70008e5a78` | recursively frees tree nodes via `f_70015410b4` | I |
| `0x70008e5ad0` | finds element via `f_70008e5d50`, frees list via `f_70008e590c` | I |
| `0x70008e5d50` | compares keys with memcmp then frees nodes `f_7000011b50` | C |
| `0x70008e5e60` | compares and copies a `0x48`-byte record into the buffer owned by the `+0x958` pointer | I |
| `0x70008e6050` | copies vector elements at `+0x0`..`+0x10` and tails `f_70008e6220` | I |
| `0x70008e6220` | compares a key with memcmp, checks count at `+0x8` | I |
| `0x70008e6330` | compares key bytes with memcmp, reads count `+0x8` | I |
| `0x70008e6440` | copies string elements with memmove, tails `f_70008e6638` | I |
| `0x70008e6624` | `std::vector` at `+0x4c0` range-check helper that finishes with a tail call to `f_70008e6638` | C |
| `0x70008e6638` | `std::vector` at `+0x4c0` range-check helper called from `f_70008e3650`, `f_70008e6960` and the tail above | C |
| `0x70008e6650` | copies vector storage with memmove then tails `f_70008e67d0` | I |
| `0x70008e67d0` | guards `x3`, copies strings, tails `f_70008e6944` | I |
| `0x70008e6944` | `std::vector` at `+0x4c0` range-check helper used by the program-stage `vector` routines | C |
| `0x70008e6960` | rebuilds vector fields then tails `f_70008e6e64` | I |
| `0x70008e6b90` | inserts a `0x18`-stride program stage element by memmove, then range-checks the vector; index via t... | I |
| `0x70008e6e64` | resets a string/pointer pair: clears `+0x10`, stores `x8` at `+0x0` and zeroes the byte at `+0x9` | I |
| `0x70008e6e78` | if flag `+0x8` and pointer `+0x18` set, calls `f_70015410b4` | I |
| `0x70008e6eb8` | zeroes fields from `+0x0` through `+0x68` | I |
| `0x70008e6ee0` | compares doubles at `+0x58`, loops calling `f_70008e6e78` | I |
| `0x70008e6ff0` | clears the `COWLiveLeaderboard` state: memset of `0x124` bytes at `+0x788` plus resets of `+0x658` and... | C |
| `0x70008e7150` | vtable slot 0: installs vtable from `+0x568`, inits fields | I |
| `0x70008e763c` | vtable slot 1 destructor of the mode object: base teardown `f_70008e7150`, then the local at `sp+0x1`... | I |
| `0x70008e7670` | large initialiser touching `+0x760` with strlen and name helpers | I |
| `0x70008e79e0` | builds the matchup info record (`stadium_id`, `time_of_day`, `cloud_cover`, `attendance`,... | C |
| `0x70008e899c` | tests flag `+0x60` and pointer `+0x70`, calls `f_70015410b4` | I |
| `0x70008e8a80` | tests flag `+0x80` and pointer `+0x90`, tails `f_7000a65200` | I |
| `0x70008e8b3c` | maps a batted-ball result string to its enum id with a strcmp chain over the "`Line Drive`" famil... | C |
| `0x70008e8d34` | reads the `is_accepted` flag into `+0x65c` and an int into `+0x658`, then frees the buffer at `+0x678` | C |
| `0x70008e8d84` | checks pointer `[x1]` then calls `f_70018450e8` allocator | I |
| `0x70008e8e78` | dispatches virtual slot on `+0x948` then stores replacement | I |
| `0x70008e8ed4` | calls `f_70009f3498` on `+0x948` then rechecks pointer | I |
| `0x70008e8f14` | empty function, 5 lines: prologue and return only | I |
| `0x70008e8f18` | tails `f_70009f33c8` with pointer at `+0x948` | I |
| `0x70008e8f28` | tails `f_70009f2ea0`(pointer`+0x948`, 0) | I |
| `0x70008e8f3c` | reads byte at `+0x680` and returns 5 or 6 | I |
| `0x70008e8f70` | tails `f_70009f3500` on `+0x948`, else returns 1 | I |
| `0x70008e8f80` | vtable slot 2 stub returning the constant 1 | I |
| `0x70008e8f90` | iterates vector at `+0x0` calling `f_70008e90b8` | I |
| `0x70008e90b8` | appends string elements to a vector, tails `f_70008e9380` | I |
| `0x70008e9380` | `std::vector` at `+0x4c0` range-check helper called from `f_70008e8f90` and `f_70008e90b8` | C |
| `0x70008e93a0` | iterates entries with constant `0xca1b` calling `f_70008e9508` | I |
| `0x70008e9508` | copies elements then tails `f_70008e9764` | I |
| `0x70008e9764` | `std::vector` at `+0x4c0` range-check helper with a 28-byte body and two trap sites | C |
| `0x70008e9780` | copies and rebuilds entries then tails `f_70008e99f0` | I |
| `0x70008e99f0` | `std::vector` at `+0x4c0` range-check helper used by the `f_70008e9780` and `f_70008e9d50` routines | C |
| `0x70008e9a10` | iterates entries with constant `0x6db7` calling `f_70008e9b78` | I |
| `0x70008e9b78` | copies elements calling `f_70008e9d50` | I |
| `0x70008e9d50` | guards `x3`, copies elements, tails `f_70008e9e9c` | I |
| `0x70008e9e9c` | `std::vector` at `+0x4c0` range-check helper tail-calling `f_70008e9eb0` after the length_error thrower | C |
| `0x70008e9eb0` | resets league news/chat state at `+0x658`, calls `f_70008ea000` | I |
| `0x70008ea000` | stores `+0x6f8` into `+0x700`, frees tree via `f_70008f1284` | I |
| `0x70008ea180` | harvests league coach mugs into the league data and logs how many coaches were harvested for mug... | C |
| `0x70008ea550` | releases the `league` news and chat objects at `+0x7a8`/`+0x7b0` according to their type names | C |
| `0x70008ea670` | vtable slot 0: installs vtable `+0x588`, frees tree lists | I |
| `0x70008ea890` | calls `f_70008f1090` then walks list at `+0x28` | I |
| `0x70008ea9f8` | vtable slot 1 destructor of the `0x70021900c8` object: base `f_70008ea670`, then destroys the local a... | I |
| `0x70008eaa24` | writes `+0x660`/`+0x668` pair and vtable`+0x438` into `x8` | I |
| `0x70008eaa44` | stores 16-byte result of `f_7001538964` at `+0x660` | I |
| `0x70008eaa84` | copies 16 bytes from `[x1+0x8]` into `+0x660` | I |
| `0x70008eaa94` | tail-calls `f_7001538768` on the sub-object at `+0x658` | I |
| `0x70008eaa9c` | returns the 32-bit league game id at `+0x670` | I |
| `0x70008eaaa4` | stores `x1` into the league game id field at `+0x670` | I |
| `0x70008eaaac` | vtable slot 6 forwards to the shared mode-deactivate method `f_70008dc7bc` | C |
| `0x70008eaab0` | vtable slot 5 forwards to the shared mode-activate method `f_70008dc7f0` | C |
| `0x70008eaab4` | formats the league player file path "`%s%d/player.xml`" from the league_players base into a std::... | C |
| `0x70008eabc8` | formats the coach file path "`%s%d/player.xml`" from the league_coaches base into a `std::string` | C |
| `0x70008eacdc` | formats the draft list path "`%s%s/draft_list_%d.xml`" with the league id rendered as hex | C |
| `0x70008eae54` | loads one league team and its `league_players` and `league_team_stats` records, keyed by... | C |
| `0x70008eafe8` | parses the league team standings: `total_wins`, `streak`, `div_wins` and `games_back` into the te... | C |
| `0x70008eb650` | fills one league player's stat, appearance and attribute name tables from the `league_player` JSO... | C |
| `0x70008ebd40` | validates the league player list for `pitching_position` and `pitching_role` and logs the player... | C |
| `0x70008ec3b0` | reads the `league_player` depth-chart positions and warns when an online player id is not found | C |
| `0x70008ec774` | applies the `energy` and injury fields to a league player, logging the missing profile attributes... | C |
| `0x70008ec910` | scans entries at `+0x6c0` with `f_700181a6bc`, tails `f_7001539cc0` | I |
| `0x70008ec97c` | parses the `league` record: `league_status`, commissioner id and username, `lobby_channel_id` and... | C |
| `0x70008eceb4` | maps a league state string (`PLAYOFFS`/`FINISHED`/`OFFSEASON`) to its enum and logs the state cha... | C |
| `0x70008ed2d8` | reads `+0x694` and `+0x1a0` to compute a count | I |
| `0x70008ed310` | parses the `response`/`players` list into the league `player` vector spanning `+0x6f8` and `+0x700` | C |
| `0x70008ed700` | tree lookup on a key walking nodes `+0x28` and `+0x30` | I |
| `0x70008ed7e0` | parses the coach `players` list at `+0x748`/`+0x750`, filling each entry through `f_70008e08c4` | C |
| `0x70008edb70` | map lookup by key through node `+0x28` | I |
| `0x70008edc50` | handles a league news/chat push notification, parsing the sender with strtoull and filtering igno... | C |
| `0x70008edfb0` | converts a pushed message with `f_70009b6a1c`, calls `f_700153b110` | I |
| `0x70008ee16c` | appends a new league news/chat message to the stash and logs the league, message and message type... | C |
| `0x70008ee304` | erases a string range with memmove | I |
| `0x70008ee5f0` | builds chat strings with strlen and memmove | I |
| `0x70008eec90` | `ProcessPendingNewChatMessages`: walks the pending chat list at `+0x828` and skips the ignored messages | C |
| `0x70008eeea8` | tests flag `+0x80` and pointer `+0x90`, calls `f_70015410b4` | I |
| `0x70008eef8c` | switches on `+0x794` building news chat strings | I |
| `0x70008eefb0` | stores `x1` into the 32-bit field at `+0x794` of the league object | I |
| `0x70008eefc0` | sets the pending-`news` flag at `+0x7c4` and posts a `league` `news` `entry` with its `target_ids` | C |
| `0x70008ef400` | formats a league news line with the CDataLeague field separators and the formatted date-time of t... | C |
| `0x70008ef8b8` | CDataLeague::`GetFormattedDateTime`: strftime a timestamp into text and log when localtime fails | C |
| `0x70008ef9f0` | builds a chat line with the "`]:^c4^^n^`" separators and the formatted date-time of the entry | C |
| `0x70008eff78` | formats date via `f_70008ef8b8` and appends the string | I |
| `0x70008f0234` | checks index against `0x19` then formats a date string | I |
| `0x70008f05bc` | switches on `+0x794` values 0/1/2 then calls `f_700047a8fc` | I |
| `0x70008f0600` | `UpdateLeagueNewsStash`: appends a news/chat `entry` with `type_id` and `team_id` and advances the... | C |
| `0x70008f0a84` | returns the news stash index at `+0x7c0` plus one, the next free entry | I |
| `0x70008f0a90` | `OnPrivacyBatchComplete`: retries the pending chat messages once the privacy batch has finished | C |
| `0x70008f0da4` | copies a 16-byte pair then tails `f_70008f1090` | I |
| `0x70008f1090` | hashes with magic constants `0x4ec5`/`0xc4ec`/`0xec4e`, calls `f_70008eeea8` | I |
| `0x70008f127c` | vtable slot 2 stub returning the constant 2 | I |
| `0x70008f1284` | recursively walks tree children at `+0x0` and `+0x8` | I |
| `0x70008f12dc` | recursive tree teardown over children `+0x0` and `+0x8` | I |
| `0x70008f1334` | `std::vector` at `+0x4c0` range-check helper called from the coach-mug harvester | C |
| `0x70008f1350` | walks `0x20`-stride records from `+0x20` via `f_70008f18e0` | I |
| `0x70008f18e0` | iterates `0x18`-stride records copying with memmove | I |
| `0x70008f1a70` | compares two pointer ranges and returns a boolean | I |
| `0x70008f1c0c` | destructor thunk of the 5-slot vtable object: stores `x0` on the stack and calls `f_7001541118` | I |
| `0x70008f1c30` | factory allocating a `0x20`-byte object from the type at `+0x110` and copying the fields at `+0x8` and... | I |
| `0x70008f1c74` | this-adjusting virtual thunk: shifts `x0` by half of the `+0x18` offset field and re-dispatches the v... | I |
| `0x70008f1c98` | equality operator: compares the `+0x8` pointer, then the `+0x10` pair, returning 1 when both match | I |
| `0x70008f1ce0` | rebuilds league state calling `f_70017c2350` and `f_70017c24a4` | I |
| `0x70008f1f60` | vtable slot 0: installs vtable `+0x570`, destroys `+0x658` object | I |
| `0x70008f2010` | virtual call on `+0x658` object then frees it | I |
| `0x70008f2044` | vtable slot 1 destructor of the `0x7002190228` object: base `f_70008f1f60` then the local at `sp+0x18` | I |
| `0x70008f2070` | allocates `0x68` bytes, stores at `+0x658`, sets `+0x6b8` | I |
| `0x70008f20ac` | tails `f_70009f7198` with the object at `+0x658` | I |
| `0x70008f20bc` | tails `f_70009f5efc` with the object at `+0x658` | I |
| `0x70008f20cc` | tails `f_70009f67f8`(obj`+0x658`, 1) | I |
| `0x70008f20e0` | tails `f_70009f6808`(obj`+0x658`, 1) | I |
| `0x70008f20f4` | calls `f_70009f6870` and returns its flag | I |
| `0x70008f2124` | tails `f_70009f6910` with the object at `+0x658` | I |
| `0x70008f2134` | tests bytes `+0x6b8`/`+0x6b9` and stores `0x100` at `+0x6b8` | I |
| `0x70008f2174` | calls `f_70009f6a00` then `f_70009f67f8` on `+0x658` | I |
| `0x70008f21cc` | tails `f_70009f6774` with the object at `+0x658` | I |
| `0x70008f21dc` | tails `f_70009f6d90` with the object at `+0x658` | I |
| `0x70008f21ec` | sets byte `+0x62` of the object at `+0x658` | I |
| `0x70008f2200` | tests byte `+0x62` of the `+0x658` object | I |
| `0x70008f2220` | tails `f_70009f6990` with the object at `+0x658` | I |
| `0x70008f2230` | tests byte `+0x65` of the `+0x658` object | I |
| `0x70008f2250` | stores byte `x1` at `+0x65` of the `+0x658` object | I |
| `0x70008f2264` | tests byte `+0x63` of the `+0x658` object | I |
| `0x70008f2284` | virtual call on the `+0x658` object | I |
| `0x70008f22b8` | tails `f_70009f6e00` on `+0x658`, else returns 10 | I |
| `0x70008f22cc` | stores six ints at `+0x7c0` through `+0x7d4` | I |
| `0x70008f2318` | posts the Home Run Derby stats named "`hrd.post_stats`" and clears the pending byte at `+0x669` | C |
| `0x70008f2490` | posts the Home Run Derby round results (`place`, `home_runs`, `longest`, `best_round`) through f_... | C |
| `0x70008f2564` | copies `0x100` bytes to `+0x6c0` and sets flags | I |
| `0x70008f2598` | stores two ints at `+0x688` and `+0x68c` | I |
| `0x70008f25b0` | looks up a record, memsets it, calls `f_70009ef0b8` | I |
| `0x70008f2788` | tails `f_700076d2e0` with ints `+0x884` and `+0x888` | I |
| `0x70008f2798` | vtable slot 2 stub returning the constant 4 | I |
| `0x70008f27a0` | destructor thunk of the 5-slot vtable `0x7002190280`: stores `x0` and calls `f_7001541118` | I |
| `0x70008f27c4` | this-adjusting thunk on the same layout: `x0` = `+0x8` plus half of `+0x18`, dispatched through `x4` | I |
| `0x70008f27e0` | factory allocating a `0x20`-byte object from the type at `+0x270` and copying the `+0x8` and `+0x10` fields | I |
| `0x70008f2824` | equality operator comparing the `+0x8` pointer and the `+0x10` pair of two objects | I |
| `0x70008f2870` | resets mode state, memsets `+0x788`, clears `+0xaa0` | I |
| `0x70008f2930` | vtable slot 0: installs vtable `+0x5a0` then runs teardown | I |
| `0x70008f2a28` | vtable slot 1 destructor of the `0x70021902b8` object: base `f_70008f2930` then `f_7001541118` | I |
| `0x70008f2a60` | harvests league players position by position and logs the per-position harvest count | C |
| `0x70008f2d08` | sets up a league player from its `mlb_player_data`: `player_json`, `roster_player_id` and... | C |
| `0x70008f2fe8` | pops a free player from the `+0x670`/`+0x678` list and logs the out-of-free-players failure when it i... | C |
| `0x70008f3054` | bounds-checks index `0x1f` and zeroes `+0x688`[index] | I |
| `0x70008f3068` | zeroes `+0x708`[index] and clears the string at `+0xa88` | I |
| `0x70008f307c` | returns the team stat entry at `+0x788` plus index times `0x18` for indices up to 31, tail-calling f_... | I |
| `0x70008f309c` | tail-calls `f_70000e3b50` on the sub-object at `+0xa88` of the team stat record | I |
| `0x70008f30a4` | returns dword `+0x688`[index] bounded by `0x1f` | I |
| `0x70008f30bc` | returns dword `+0x708`[index] bounded by `0x1f` | I |
| `0x70008f30d4` | clears `0x18`-stride record `+0x788`[index] | I |
| `0x70008f30f8` | flag-tests `+0xa88` then copies, tails `f_70008f31a8` | I |
| `0x70008f31a8` | empty function, 5 lines: prologue and return only | I |
| `0x70008f31ac` | vtable slot 2 stub returning the constant 5 | I |
| `0x70008f31b4` | installs vtable pointer taken from `+0x300` | I |
| `0x70008f31e4` | vtable slot 0 forwards to the shared mode teardown `f_70008db6c0` | I |
| `0x70008f31e8` | vtable slot 1 destructor: calls the slot 0 thunk `f_70008f31e4` and then `f_7001541118` | I |
| `0x70008f3214` | vtable slot 2 stub returning the constant 6 | I |
| `0x70008f321c` | installs vtable `+0x628` then tails `f_70008f9b90` | I |
| `0x70008f3420` | vtable slot 0: locks `+0x8`, tears down, redispatches | I |
| `0x70008f3600` | thunk installing the pointer at `+0x4e8+0x10` into `x0` and re-dispatching through the object's vtable | I |
| `0x70008f3628` | same dispatching thunk for the sub-object at `+0x4a8` | I |
| `0x70008f3650` | same dispatching thunk for the sub-object at `+0x468` | I |
| `0x70008f3678` | same dispatching thunk for the sub-object at `+0x428` | I |
| `0x70008f36a0` | installs vtable `+0x6f8` and calls `f_70008f59ac` | I |
| `0x70008f37c0` | constructor: vtable `+0x210`, calls `f_70008f5de8` and `f_70008f3954` | I |
| `0x70008f3800` | vtable slot 1 of the lock-guarded object `0x7002190368`: base `f_70008f3420` then `f_7001541118` | I |
| `0x70008f382c` | vtable slot 6: calls `f_70008f3854` on the sub-object at `+0x60`, then tail-calls `f_70008f3954` | I |
| `0x70008f3854` | copies 16 bytes to `+0x158`, calls `f_70008f5f60` | I |
| `0x70008f3954` | clears `+0x1c`/`+0x20`/`+0x1f8` and starts the session | I |
| `0x70008f3b58` | under lock stores a vtable byte at `+0x1f` | I |
| `0x70008f3bbc` | checks byte `+0x21` then fetches roster players | I |
| `0x70008f3cd0` | fetches a roster player from the game session cache and logs the failure with the player id | C |
| `0x70008f40b0` | calls `f_7001545a10` then socket helper `f_7001545aa0` on `+0x30` | I |
| `0x70008f4158` | marks the game session disconnected when olClient reports a failure code | C |
| `0x70008f4214` | handles the received game session details and disconnects when the session has gone away; eight i... | C |
| `0x70008f44cc` | sends the game session request, clearing the `+0x21` byte and resetting the `+0x618` sub-object | C |
| `0x70008f48dc` | copies header field then calls `f_70008f6648` and `f_70008f6810` | I |
| `0x70008f49a0` | vtable slot 0 of the session object: installs the two vtables from `+0x700` and `+0x210` and tears do... | I |
| `0x70008f49ec` | releases the session objects: clears the `+0x418` byte, destroys the `+0x778` object and the `+0x60` su... | I |
| `0x70008f4ad0` | vtable slot 7: destroys via `f_70008f49ec`, frees pointer `+0x40` | I |
| `0x70008f4b30` | logs the received game session details and sets up the session socket and buffers | C |
| `0x70008f4c1c` | applies the session player add and remove list ("`ADDED`"/"`REMOVED`") and updates the voice chat... | C |
| `0x70008f4f50` | checks record flag and processes roster add | I |
| `0x70008f5034` | htons/ntohs port conversion building a socket address | C |
| `0x70008f5190` | tears the session down when no session was received, logging the disconnect reason | C |
| `0x70008f52ec` | locks, releases `+0x40`, tails `f_70008f536c` | I |
| `0x70008f5360` | convenience wrapper: tail-calls `f_70008f536c` with `x2` = 3 and `x3` = `0xffff` | I |
| `0x70008f536c` | htons port then sends via socket helpers | C |
| `0x70008f548c` | returns `+0x58` object when its type `+0x8` equals 2 | I |
| `0x70008f54ac` | returns the pointer object`+0xa0` | I |
| `0x70008f54b4` | tests pointer `+0x48` and dword `+0x180` equals 1 | I |
| `0x70008f54d4` | returns dword `+0x8` of the object at `+0x58` | I |
| `0x70008f54ec` | tests `+0x58` object type `+0x8` equals 2 | I |
| `0x70008f550c` | vtable slot 2: sends the buffer through `f_70008f536c` with (3, `0xffff`), then frees it | I |
| `0x70008f55c0` | vtable slot 3: returns 1 when bit 2 of the `+0x259` byte of the `+0x408` object is set | I |
| `0x70008f5600` | vtable slot 4: flushes the `+0x70` sub-object of the `+0x408` object and returns 1 | I |
| `0x70008f5668` | vtable slot 5: same flush call as slot 4 on the `+0x408` object's `+0x70` sub-object, returns 1 | I |
| `0x70008f56d0` | constructor installs vtable `+0x210` and calls `f_70008f5de8` | I |
| `0x70008f571c` | empty function, 5 lines: no operations, prologue and return only | I |
| `0x70008f5720` | destructor thunk calling `f_7001541118` | I |
| `0x70008f5744` | destructor thunk calling `f_7001541118` | I |
| `0x70008f5768` | deleting destructor thunk: installs the vtable at `+0x360`, calls the virtual delete on `+0x8`, then... | I |
| `0x70008f57ac` | second deleting destructor for the `+0x360` vtable offset, same free tail call | I |
| `0x70008f57f0` | deleting destructor thunk for the sub-object vtable at `+0x658`, freeing the block with free | I |
| `0x70008f5834` | second `+0x658` deleting destructor thunk, identical body with the free tail call | I |
| `0x70008f5878` | deleting destructor thunk for the sub-object vtable at `+0x650`, freeing the block with free | I |
| `0x70008f58bc` | second `+0x650` deleting destructor thunk, same shape with the free tail call | I |
| `0x70008f5900` | deleting destructor thunk for the sub-object vtable at `+0x648`, freeing the block with free | I |
| `0x70008f5944` | second `+0x648` deleting destructor thunk, same shape with the free tail call | I |
| `0x70008f5988` | destructor thunk calling `f_7001541118` | I |
| `0x70008f59ac` | vtable slot 0: installs vtable `+0x710` and tears down fields | I |
| `0x70008f5de8` | installs vtable `+0x718`, reads `+0x78` and `+0x958` | I |
| `0x70008f5ea0` | reads pointer chain `[x0]` then stores it at `sp+0x18` | I |
| `0x70008f5f60` | erases and compacts vector elements via `f_70008f61f0` | I |
| `0x70008f61f0` | compares begin/end pointers at `+0x0` and `+0x8` | I |
| `0x70008f62cc` | appends a string element and tails `f_70008f6404` | I |
| `0x70008f6404` | `std::vector` at `+0x4c0` range-check helper tail-calling `f_70008f6418` after the length_error thrower | C |
| `0x70008f6418` | vtable slot 1 destructor thunk calling `f_7001541118` | I |
| `0x70008f643c` | vtable slot 2: forwards to `f_70008f5034` passing the 16-bit field at `+0xa` as its third argument | I |
| `0x70008f6458` | vtable slot 3: re-dispatches to the virtual method of the object at `+0xa48` through vtable offset... | I |
| `0x70008f6474` | vtable slot 4: logs the RDP connection failure and marks the session disconnected at `+0x20` | C |
| `0x70008f6504` | dispatching thunk for the sub-object at `+0x560`: installs the pointer and forwards to its virtual... | I |
| `0x70008f652c` | deleting destructor thunk for the sub-object vtable at `+0x680`, freeing the block with free | I |
| `0x70008f6570` | dispatching thunk for the sub-object at `+0x580`, same install-and-forward shape | I |
| `0x70008f6598` | deleting destructor thunk for the sub-object vtable at `+0x688`, freeing the block with free | I |
| `0x70008f65dc` | dispatching thunk for the sub-object at `+0x5a0`, same install-and-forward shape | I |
| `0x70008f6604` | deleting destructor thunk for the sub-object vtable at `+0x690`, freeing the block with free | I |
| `0x70008f6648` | copies 16 bytes and a string field with memcpy | I |
| `0x70008f6810` | copies vector range then tails `f_70008e6624` | I |
| `0x70008f69a0` | dispatches to `f_70008f6c50` and `f_70008f8d6c` | I |
| `0x70008f6c50` | deserialises fields via `f_70008f6f08` through `f_70008f874c` | I |
| `0x70008f6f08` | installs vtable `+0x738` and copies a large field | I |
| `0x70008f7a44` | installs vtable `+0x740`, copies data, tails `f_70008f7e54` | I |
| `0x70008f7e54` | installs vtable `+0x748` and deserialises, tails `f_70008f874c` | I |
| `0x70008f874c` | installs vtable `+0x750` and tails `f_70008f897c` | I |
| `0x70008f897c` | copies `0x164` bytes and tails `f_70008f8b6c` | I |
| `0x70008f8b6c` | `std::vector` at `+0x4c0` range-check helper tail-calling `f_70008f8b80` after the length_error thrower | C |
| `0x70008f8b80` | installs vtable `+0x760` and calls `f_70008f8d6c` | I |
| `0x70008f8d6c` | copies fields `+0x10`..`+0x38` and calls `f_70008f9114` | I |
| `0x70008f9114` | assigns strings at `+0x8` and `+0x20`, stores `+0x350` | I |
| `0x70008f9364` | copies 16-byte pairs then tails `f_70008f97e4` | I |
| `0x70008f94e0` | moves an element in the `0x6db7b6db`-stride container by memmove after the vector range checks | I |
| `0x70008f97e4` | `std::vector` at `+0x4c0` range-check helper tail-calling `f_70008f97f8` | C |
| `0x70008f97f8` | vtable slot 1: installs two vtables from `+0x700` and `+0x210` | I |
| `0x70008f9850` | vtable slot 2 getter returning the 32-bit field at `+0x7a8` of the session object | I |
| `0x70008f9860` | vtable slot 1: fills the two-word result at `x0` from the `+0x700` and `+0x210` string blocks, then cal... | I |
| `0x70008f98b8` | getter: returns the 32-bit field at this`+0x7ac` (vtable slot 2 of `0x7002190608`) | I |
| `0x70008f98c8` | vtable slot 1 of `0x7002190640`: same two-pointer result fill from `+0x700`/`+0x210`, calls `f_70008f5de8` | I |
| `0x70008f9920` | getter: returns the 32-bit field at this`+0x7b0` (vtable slot 2 of `0x7002190640`) | I |
| `0x70008f9930` | vtable slot 1 of `0x7002190678`: two-pointer result fill from `+0x700`/`+0x210`, calls `f_70008f5de8` the... | I |
| `0x70008f9988` | getter: returns this`+0x7b4` as a 32-bit int (vtable slot 2); two unreachable trap sites | I |
| `0x70008f99a0` | iterates vector `+0x0`..`+0x10` freeing elements | I |
| `0x70008f9b70` | `std::vector` at `+0x4c0` length check: calls the length_error thrower; shared by 20 callers | C |
| `0x70008f9b90` | compares `+0x8` pointer with `x1`, else uses `+0x4f0` | I |
| `0x70008f9c50` | memsets a temp record and calls `f_70008f9e24` | I |
| `0x70008f9e10` | `std::vector` at `+0x4c0` length check, then tail-call `f_70008f9e24`; one caller | C |
| `0x70008f9e24` | copies the key at `[x1]` and memmoves its payload | I |
| `0x70008f9ff0` | looks up an entry by key at `+0x10` | I |
| `0x70008fa0b0` | vtable slot 1 destructor stub: saves this at `sp+0x8`, calls `f_7001541118` once, returns | I |
| `0x70008fa0d4` | adjustor thunk: computes this from `+0x8` and the `+0x18` virtual-base flag, then dispatches the slot... | I |
| `0x70008fa0f0` | allocates a `0x20`-byte node, installs the vtable block at `+0x6a0+0x10` and copies the source's key... | I |
| `0x70008fa134` | equality operator: compares the `+0x8` pointer then the two-word key at `+0x10`, returns 0 or 1 | I |
| `0x70008fa174` | vtable slot 1 destructor stub for vtable `0x70021906e8`: one call to `f_7001541118`, then return | I |
| `0x70008fa198` | adjustor thunk for `0x70021906e8`: this = `x8` + (`x9` >> 1), then dispatch the vtable slot held in `x3` | I |
| `0x70008fa1b4` | allocates a `0x20`-byte copy of the object with the vtable block at `+0x6d8+0x10` | I |
| `0x70008fa1f8` | equality operator for vtable `0x70021906e8`: compares the `+0x8` pointer and the `+0x10` pair; two trap... | I |
| `0x70008fa240` | thin forwarder: tail-call to `f_70008fa250`, which leads to the `HOME_TEAM_TOURNCHECK` handler | I |
| `0x70008fa250` | one-line forwarder: tail-call into `f_70008fa260`, the league team screen handler | I |
| `0x70008fa260` | league team-screen handler: seeds the `+0xd20` view state (a double plus int fields) and reads the... | C |
| `0x70008fa714` | reads singleton via `f_70008e0510` plus `+0xc00` subtree | I |
| `0x70008fa8e0` | reads the `+0xf18` stash of the `DiamondDynasty` league and emits its `cards`' `roster_player_id` v... | C |
| `0x70008fac0c` | installs vtable `+0x740` and clears `+0x98` | I |
| `0x70008fac50` | base destructor step of the `HallOfFameView` pool object: tail-call to `f_7000ab3610` | C |
| `0x70008fac54` | vtable slot 1 destructor: calls `f_70008fac50` then frees this | I |
| `0x70008fac78` | large handler storing an int arg, calls `f_7000df0aa0` | I |
| `0x70008fadc0` | emits a league team record: `arena_team_id` plus the `rwdh_id`/`lwdh_id` pair and `rwdh_pos`, app... | C |
| `0x70008fb538` | writes a team's `arena_player_ids` and `pitching_positions`/`pitching_roles` lists through the ,%... | C |
| `0x70008fb708` | writes the annual program overview: `recently_earned`, `single_player_progress`/... | C |
| `0x70008fbbb0` | writes a `tournament_team` entry: `player_id`, `mini_run_id`, `custom_team_id`, `team_id` and... | C |
| `0x70008fbfe0` | returns the `ARENA` game block: remote/host player and team ids plus game_type | C |
| `0x70008fc130` | writes the player's `stadium` selection (`stadiums`/`stadium`) from the id at `+0x1a0` | C |
| `0x70008fc230` | writes `actionshot_handle` with `original_teams`/`team_id` entries, then tail-calls `f_70008fc42c`... | C |
| `0x70008fc42c` | writes the `Arena_Matchup_Info` block: `roster_player_id` and `squad_type` read from the record a... | C |
| `0x70008fc52c` | writes `item_mlb_player_id` (the int at `+0xdd8`) and the matching appearance_names entry | C |
| `0x70008fc58c` | writes DD tutorial task state (`dd_tutorial_tasks`/`current_step`) and the... | C |
| `0x70008fc7bc` | reads the `y2y_tutorial` node and writes its `complete` flag | C |
| `0x70008fc83c` | writes the `group_ids` list from the `+0xf58` group table (first of the two `group_ids` writers) | C |
| `0x70008fc8d4` | second `group_ids` writer: same `+0xf58` guard but a shorter body (16 elided ops) and an extra tail... | C |
| `0x70008fc960` | writes the `set_ids` list out of the `+0xf58` set table | C |
| `0x70008fc9e0` | serialises the `Situation` block: `version`, `inning`, `inningIsTop`, `balls` and the runner-on-b... | C |
| `0x70008fcd74` | reads dd `tutorial_progress`.`step` and logs the new value with the DD Tutorial Progress message | C |
| `0x70008fce0c` | second copy of the `tutorial_progress`.`step` writer, logging the parsed `step` value | C |
| `0x70008fcea4` | third copy of the `tutorial_progress`.`step` writer, 46 lines and one unreachable trap site | C |
| `0x70008fcf40` | walks the `mission_ids` ring and writes each `SinglesMissionProgress` entry (`mission_id` and... | C |
| `0x70008fda30` | writes `SinglesSetProgress` records: `set_id` and `state` for every id in `set_ids` | C |
| `0x70008fdb78` | writes the `player_id` key (from the `+0x1a0` id) for the `InProgressRaids` section | C |
| `0x70008fdbd4` | reads the `+0xf08` team and writes `team_id` together with the quick_sell_value of the team's cards | C |
| `0x70008fdc50` | large mini-season writer: `start_new`, `run_id`, `season_length`/`game_length` and the team_repla... | C |
| `0x70008ff370` | writes one mini-season schedule game: away/home team ids and squad types keyed by `run_id` | C |
| `0x70008ff5ec` | applies one cpu-simulated day: `winner`, away/home ids, squads and the `stat_names` columns | C |
| `0x70008ff904` | copies the `away_squad`/`home_squad` stat arrays into the mini-season record with memcpy/memmove | C |
| `0x70008ffac0` | writes `mini_run_id` (int at `+0xfac`) and the `reset_stats` byte at `+0xfbc` | C |
| `0x70008ffb30` | builds the `ARENA_CLV` reward table: `win_rewards` and `lb_rewards` per `tier` with that `tier`'s... | C |
| `0x70008fff54` | frees pointer `+0x270` and resets with `f_70015411d0` | I |
| `0x70008fff9c` | writes the `XP_PROGRAM_ID` field from the current `xp_program_id` for the `OnlineQueryView` screen | C |

</details>
<details>
<summary><code>0x7000900000</code> to <code>0x700093ffff</code> · 1,158 functions</summary>

| Address | Role | Tag |
|---|---|---|
| `0x700090004c` | reads the `PACKS` store `SALE_INFO` entry and writes `sale_time_left` plus the product list | C |
| `0x70009000f4` | resolves the `NOTIFICATION_ITEM` node and applies its `item_id` through the `item` setter | C |
| `0x70009001a4` | reads the `NUM_PACKS_OWNED` counter and mirrors it into the `packs` field | C |
| `0x7000900210` | writes the `arena_player` `appearance_names` table, one entry per name token | C |
| `0x7000900420` | created-player bio writer: first/last name ids, `bat_hand` and `throw_hand`, resolved through the... | C |
| `0x70009010d0` | loads a team logo blob under a mutex: locks, allocates and memsets the destination, then sets the... | C |
| `0x70009018a0` | rebuilds the `arena_player.view` list, comparing the `+0xd90` pointer against the `+0xd98` array end | C |
| `0x7000901aa0` | updates party state via `f_70009b5754` and `f_70009b5d1c` | I |
| `0x7000901e18` | reads dword `+0x58cc` behind the pointer at `+0xcb0` | I |
| `0x7000901ee0` | checks whether the `SALE_INFO` countdown at `+0x258` has expired against the clock returned by f_70... | C |
| `0x7000901f34` | looks up id `0xd06` in the map at `+0x6c0` | I |
| `0x7000901f5c` | stores the lookup result at `+0xa00` of the singleton | I |
| `0x7000901f84` | returns true when both singleton lookups are non-null | I |
| `0x7000901fb8` | cycles index `+0x100` upward on right-stick input | C |
| `0x7000901ffc` | cycles index `+0x100` downward on left-stick input | C |
| `0x7000902044` | copies dword `+0x710` from the singleton into `+0x100` | I |
| `0x7000902070` | builds text via `f_700181ab84` and calls `f_7000735980` | I |
| `0x70009020fc` | checks pointer `+0x318` then calls `f_7000a32440` | I |
| `0x7000902140` | returns true when both session lookups succeed | I |
| `0x7000902184` | on a ready session logs and calls `f_700090efc0` | I |
| `0x70009021cc` | applies a `new_position` change to a `DiamondDynasty` lineup element (`std::string` resize plus mem... | C |
| `0x7000902544` | parses an argv string into arguments, calls `f_7000defed8` | I |
| `0x70009028ac` | writes `season`, `phase` and `expire` for the `time_capsules` list; parses the `season` with atoi | C |
| `0x7000902aec` | converts argv[0] with atoi and calls `f_7000a56dd4` | I |
| `0x7000902bc0` | writes the `ARENA_HOME_TEAM` / `ARENA_AWAY_TEAM` and `DEF_CARD` keys for a `DiamondDynasty` arena... | C |
| `0x7000902fdc` | atoi on argv then calls `f_70008c9d40` | I |
| `0x7000903028` | atoi of argv[0] then a singleton lookup | I |
| `0x7000903068` | reads byte `+0xef0` from the singleton and applies it | I |
| `0x70009030b0` | maps the arena sub-mode name (`NORMAL_RANKED`, `NORMAL_UNRANKED`, `NORMAL_VSCPU`, ...) and logs t... | C |
| `0x7000903260` | tails `f_70008c9788` with the singleton | I |
| `0x7000903274` | decompresses the team `logo.bin` and logs the before/after sizes on success | C |
| `0x7000903488` | checks a flag via `f_70005398c0` then calls `f_70008c9d70` | I |
| `0x70009034dc` | builds the moment key (`moment_group`/`moment_set`/`moment_id`) for a game, using `std::to_string`... | C |
| `0x7000903a88` | resets sub-mode via `f_70008c9d70` and clears `+0x29` | I |
| `0x7000903ad0` | returns the `+0xf58` pointer from the singleton, else 0 | I |
| `0x7000903b0c` | returns constant zero | I |
| `0x7000903b14` | reads the `+0xf58` pointer from the singleton after checks | I |
| `0x7000903b60` | atoi argv[0] and pass it to the singleton | I |
| `0x7000903bbc` | refreshes the lineup via `f_700090e400` and `f_70008cf4d0` | I |
| `0x7000903c68` | creates the challenge-module object for the named arena mode (`NORMAL_RANKED` through... | C |
| `0x7000903df0` | atoi argv then calls `f_70009d5320` and `f_70009322c0` | I |
| `0x7000903e48` | reads the `goals` and `fails` counters out of the `+0xfd0` moment object after strcmp on the key | C |
| `0x7000903f10` | tests pointer `+0xfd0` and its `+0xd8` field | I |
| `0x7000903f38` | allocates a `0x70`-byte node and sprintfs the `ARENA_HOME_TEAM`/`ARENA_AWAY_TEAM` keys into it | C |
| `0x7000904088` | dispatches on the `+0xfd0` object via `f_7000a6d050` | I |
| `0x7000904118` | reads the `first`/`second`/`third` ordinal standings from the `+0xfd0` season object | C |
| `0x7000904204` | reads dword `+0x24` of the object at `+0xfd0` | I |
| `0x7000904238` | compares `+0x250` of the `+0xfd0` object, tails `f_700090e0e0` | I |
| `0x7000904278` | thin forwarder into the `DiamondDynasty` navigation routine `f_700090e0e0` | C |
| `0x700090427c` | checks the argv pointer and singleton, returns 0 | I |
| `0x70009042c0` | returns dword `+0x1134` from the singleton | I |
| `0x70009042ec` | returns dword `+0x1138` from the singleton | I |
| `0x7000904318` | opens the `Head2Head_MatchFailed` dialog and moves focus; switches on the `+0x230` node state (0..3) | C |
| `0x700090448c` | atoi on argv when argc exceeds one | I |
| `0x70009044fc` | atoi argv[0] and compare the result with 1 | I |
| `0x7000904538` | reads 16 bits via `f_70008bb110` and stores byte `+0xf90` | I |
| `0x7000904588` | stores byte `+0x150` as a dword at singleton`+0xeb0` | I |
| `0x70009045b4` | compares dword `+0xf8c` with 3 and updates it | I |
| `0x70009045f4` | handles the `reset` key: strcmp against `reset`, then clears the match state | C |
| `0x7000904658` | returns byte `+0xf88` from the singleton | I |
| `0x7000904670` | passes byte `+0xf94` with id 9 to `f_7001824c18` | I |
| `0x7000904694` | allocates a list entry when `+0x330`/`+0x338` list empty | I |
| `0x7000904708` | allocates a list entry when `+0x330`/`+0x338` list empty | I |
| `0x700090477c` | allocates a list entry when `+0x330`/`+0x338` list empty | I |
| `0x70009047f0` | allocates a list entry when `+0x330`/`+0x338` list empty | I |
| `0x7000904864` | allocates a list entry when `+0x330`/`+0x338` list empty | I |
| `0x70009048d8` | allocates a list entry when `+0x330`/`+0x338` list empty | I |
| `0x700090494c` | allocates and pushes an entry onto the list at `+0x330` | I |
| `0x70009049e0` | parses an argv string, calls `f_70009b69f8` and `f_70004a87e0` | I |
| `0x7000904c20` | converts an arg string and calls `f_70009b69f8` | I |
| `0x7000904e50` | builds an entry from argv, calls `f_70004a87e0` | I |
| `0x70009050d0` | polls the async `H2H` controller at `+0xa8` and logs the wait result as an int | C |
| `0x7000905120` | reads record `+0xa8` and calls `f_700094b834`/`f_700094ac60` | I |
| `0x7000905260` | returns a computed value from record `+0xa8` via `f_700094b834` | I |
| `0x7000905404` | queries a stat record via `f_700094b840` and `f_700094b884` | I |
| `0x70009054f0` | queries the `+0xa8` record via `f_700094b84c` | I |
| `0x7000905558` | advances the `Head2Head` match-failed state machine on the `+0x228` node and re-focuses the dialog | C |
| `0x70009056f4` | gets manager, tests `+0xa8`, then dispatches async refresh | I |
| `0x7000905750` | files a player_complaint for an offensive username with the opponent's `AccountId` and `PLAYER_NAME` | C |
| `0x7000905ab0` | tests manager `+0xa8` then calls async state helpers | I |
| `0x7000905b28` | returns `+0x2b8` when `+0x330` differs from `+0x338` | I |
| `0x7000905b58` | forwards to the pool_refresh_time updater and returns 0 | C |
| `0x7000905b70` | forwards to the No Opponent check and returns 0 | C |
| `0x7000905b88` | tests manager `+0xa0`, reads `+0x64`, runs async series | I |
| `0x7000905bf4` | tests manager `+0xa0` and word `+0x238` before async series | I |
| `0x7000905c5c` | parses a number with strtol and stores it via `f_7000949b94` | I |
| `0x7000905ce8` | strtol wrapper returning 0 when the string pointer is null | I |
| `0x7000905d28` | tests manager `+0xa8` then calls three async helpers | I |
| `0x7000905d74` | stores a string under onboarding_phase using strlen and memmove | C |
| `0x7000905ea4` | parses the `DIFFMOD_OUT` string with atoi and stores the difficulty code (bounded to 5) | C |
| `0x7000905f34` | returns 0 and does nothing else | H |
| `0x7000905f3c` | calls `f_70009b6a1c` and dispatches virtual slot `+0xb8` | I |
| `0x7000905f64` | maps the `PLAY_TYPE_`* string (`NONE`/COOP/VS/AI/`VS_COOP`) to the internal play type | C |
| `0x700090608c` | calls `f_70008e0510` again when the first result is non-null | I |
| `0x70009060ac` | returns 0 and does nothing else | H |
| `0x70009060b4` | zeroes `+0xb8`/`+0xc8`/`+0xd8` and builds the lineup object | I |
| `0x70009061a8` | sets vtable from `+0x830` and releases the `+0x230` subobject | I |
| `0x70009062d8` | deleting destructor: runs `f_70009061a8` then frees | I |
| `0x70009062fc` | resolves the `DiamondDynasty` manager chain (`+0x770` then `+0x160` then `+0xc8`) for its 72 callers | C |
| `0x70009063a8` | appends the arena_team_id integer to a CSV string with the `,%zd` format | C |
| `0x7000906850` | appends a size_t list (pitching_positions) to a CSV buffer using the `,%zu` format | C |
| `0x7000906d1c` | builds the achievement/`ARENA_HOME_STATIC` view node: allocates it, fills it from the `+0x90` view an... | C |
| `0x7000906fb8` | setter: stores the 32-bit argument at this`+0x144` | I |
| `0x7000906fc0` | setter: stores the 32-bit argument at this`+0x148` | I |
| `0x7000906fc8` | setter: stores the 32-bit argument at this`+0x140` | I |
| `0x7000906fd0` | tail-calls `f_70000e3b50` on the sub-object at this`+0x128` | I |
| `0x7000906fd8` | vtable slot 7 of the `DiamondDynasty` module: clears the `+0xc0` node (zeroes its first byte) through... | C |
| `0x7000907238` | fills the `ARENA_PANELS` task rows of the DD home screen: `Achievement_ST`, `SQUAD_STATS.OVR` and... | C |
| `0x7000907dc0` | fetches game state and forwards arguments to `f_700090cb70` | I |
| `0x7000907f10` | locks the mutex, writes a byte, calls `f_700090cdc0` | I |
| `0x70009080e0` | grows a vector with operator new, copy and free | I |
| `0x70009081f0` | vector growth calling operator new, vector helper and throw helper | I |
| `0x70009082f0` | rebuilds the `arena_team` player list and dumps its size and each player's team number | C |
| `0x7000908580` | writes `mini_season` `team`[`index`].`name` for a season record | C |
| `0x7000908680` | writes `mini_season` `team`[`index`].`stadiumId` for a season record | C |
| `0x7000908780` | writes `mini_season` `team`[`index`].`teamPlayerId` for a season record | C |
| `0x7000908880` | writes the WBC `pool` entry: `wbc_pools`[`pool`].`team_index` and its `special_logo_id` | C |
| `0x7000908f40` | builds the `mini_season` `team` record line: `name`, `wins` and games back with the game's colour... | C |
| `0x7000909244` | resolves a mini-season slate entry: away and home team ids for schedule day/game, used by 5 callers | C |
| `0x7000909470` | very large mini-season string builder: formats `true`/`false` and decimal values into the season... | C |
| `0x700090be24` | copies a flagged record, zeroing `+0x0` when bit 0 clears | I |
| `0x700090bf38` | fetches state and parses the `+0xf60` sub-block via `f_700090bfb0` | I |
| `0x700090bfb0` | walks the `+0x0` list inserting strings into a sorted map | I |
| `0x700090c5e0` | writes the `mini_season` `results` string for the season record (assign via `f_70015410b4`) | C |
| `0x700090c7c0` | atoi-parses a number and builds a two-character key string | I |
| `0x700090c8fc` | reads the `energy` field and maps it (input 1..3) for the organization panel display | C |
| `0x700090c974` | maps an index 0..5 through a 32-bit table at `+0x2d4` | I |
| `0x700090c990` | resolves the `+0xdc0` object and formats it via `f_70018450e8` | I |
| `0x700090cb70` | reads the structure at `+0x8` then appends its entries | I |
| `0x700090cdc0` | reads counters at `+0x8` then a 790-op rebuild loop | I |
| `0x700090d000` | builds the `DiamondDynasty` logo state: reads the `+0xcc0` logo object and sprintfs the... | C |
| `0x700090d5ac` | copies the `LOGOLOGOLOGOLOGO` key text into the logo cache slot with snprintf and strncpy | C |
| `0x700090d820` | writes the async `H2H` pool block: `player` `rank`, `pool_trophies`/`pool_max` and the... | C |
| `0x700090dc58` | resets the intrusive list at `+0x108`, freeing `+0x110` | I |
| `0x700090dc90` | composes a player_id value and calls `f_70005398c0` | I |
| `0x700090dd80` | calls `f_70008c9788` then runs a long state branch chain | I |
| `0x700090de60` | button-click handler for the `DiamondDynasty` screen: reads the clicked view node and refreshes i... | C |
| `0x700090e0e0` | resolves a `DiamondDynasty` nav item (`dd_Home`, `dd_Play`, `dd_Progress`, `dd_Collect`) by strcmp... | C |
| `0x700090e2c4` | starts `DiamondDynasty` logo creation: writes the `LOGOLOGOLOGOLOGO` key and checks the DDLogoCre... | C |
| `0x700090e400` | fetches state and formats records via `f_70018450e8` and `f_700184aca0` | I |
| `0x700090e5c4` | validates lineup players and logs the invalid-player message | C |
| `0x700090e66c` | reads the rating at `+0xc00+0x8`, compares to 1 | I |
| `0x700090e85c` | large handler calling `f_7001824b74` and the `f_7001838b6c` helpers | I |
| `0x700090efc0` | difficulty/ratings scaler that logs its `HIGHEST` `RATINGS` messages as it moves between Allstar,... | C |
| `0x700090fb34` | forwards the manager's `+0xa8` object to `f_700094b824` | I |
| `0x700090fb5c` | forwards the manager's `+0xa8` object to `f_700094b834` | I |
| `0x700090fb74` | clears a byte in a small table indexed by the low byte | I |
| `0x700090fbe0` | formats the pool refresh countdown from time() as hours and minutes | C |
| `0x700090fd40` | fills the opponent card of the `H2H` lobby: `OPPONENT_ACCTID`, `OPPONENT_BG`/ICON/`RANK` and the ra... | C |
| `0x7000910690` | creates the `ASYNCMATCH` opponent panel object, showing `No Opponent` when the account id is unset | C |
| `0x7000910820` | fills the `ARENA_PANELS` `roster` rows: `position`, `BADGE` slots and the `best` `player` per row | C |
| `0x7000911538` | writes `DD_LINEUP_DATA`: the `starters`, `bench` and `relief` lists at `+0xe84` for one `lineup` slot | C |
| `0x700091169c` | recomputes the pool refresh deadline from `pool_refresh_secs` after a match update notification | C |
| `0x70009118d8` | creates the `ASYNCSERIES` panel and writes the `SERIES`.`NAME` text from the `+0xa0` series object | C |
| `0x7000911cf0` | builds a player's fielding record: `position`, `is_oop`/`is_2nd` flags, `throw_hand` and... | C |
| `0x7000912440` | builds the Battle Royale progress record: `br_wins`/`br_losses`, `br_will_reward` and the captain... | C |
| `0x7000912a20` | tests `+0x130` then copies a string and calls `f_7000a1bbb4` | I |
| `0x7000912b24` | empty function, 5 lines: prologue and return only, no stores or calls | I |
| `0x7000912b28` | thunk: installs the vtable block at `+0x908+0x10` and tail-dispatches slot 1 of the `+0x8` object | I |
| `0x7000912b50` | sets vtable from `+0x808` and walks the `+0x60` list | I |
| `0x7000912c68` | vtable slot 4: returns the `DiamondDynasty` key string that starts at this`+0xfa5` | C |
| `0x7000912c74` | vtable slot 10: fills a three-word result from the `+0x878` iterator and the `+0x718` pool pointer | I |
| `0x7000912c98` | vtable slot 4 of `0x7002191390`: returns the `DiamondDynasty` key string at this`+0xfa5` | C |
| `0x7000912ca4` | vtable slot 10: same three-word fill but reading the iterator at `+0x880`; two trap sites | I |
| `0x7000912cd0` | compares two pointers then rewrites the range via `f_7000912e00` | I |
| `0x7000912e00` | compares the range end `+0x8` and the `+0x1c` key, then reallocates | I |
| `0x7000912fc8` | vtable slot 1 destructor stub: one call to `f_7001541118`, then return | I |
| `0x7000912fec` | returns the constant 0 (vtable slot 2 of `0x7002195818`) | I |
| `0x7000912ff4` | tears down a vector with two `f_7001541118` calls | I |
| `0x7000913018` | reads the current difficulty (`DIFFMOD_OUT`) into a small struct and applies it through the value... | C |
| `0x70009131b4` | allocates a task object and posts it via `f_70009321b0` | I |
| `0x7000913254` | thunk: installs the vtable block at `+0x870+0x10` and tail-dispatches slot 1 of the `+0x8` object | I |
| `0x700091327c` | deleting destructor: reinstalls the `+0x8a0+0x10` vtable, releases `+0x8` and tail-calls free | I |
| `0x70009132c0` | second deleting destructor with the same `+0x8a0` vtable block: releases `+0x8` then free | I |
| `0x7000913304` | allocates a `0x20`-byte copy of the object carrying the vtable block at `+0x890+0x10` | I |
| `0x7000913348` | vtable slot 1 destructor stub of `0x70021958a0`: single call to `f_7001541118` | I |
| `0x700091336c` | adjustor thunk: this = `x8` + (`x9` >> 1), then dispatch through the slot held in `x2` | I |
| `0x7000913388` | equality operator for `0x70021958a0`: `+0x8` pointer then the pair at `+0x10`, result 0 or 1 | I |
| `0x70009133d0` | constructs at `+0x18` from the `+0x8a8` and `+0xff8` sources | I |
| `0x7000913540` | builds a string vector from `+0x718` and tails `f_70009137e0` | I |
| `0x70009137e0` | stores the vtable block pointer at `+0x8c8+0x10` into the object at `x0` (one caller) | I |
| `0x70009137f4` | sets vtable from `+0x8c8` then frees two subobjects | I |
| `0x7000913830` | builds a notification from manager `+0xa8` and frees it | I |
| `0x70009139f0` | deleting destructor: reinstalls the `+0x828+0x10` vtable, releases `+0x8` and tail-calls free | I |
| `0x7000913a34` | duplicate of `0x70009139f0`: same `+0x828` vtable install, `+0x8` release and free | I |
| `0x7000913a78` | recursively walks a binary tree, calling `f_70015410b4` per node | I |
| `0x7000913b0c` | vtable slot 1: deleting destructor that tail-calls free | I |
| `0x7000913b10` | container slot 2: bounds-checks index `x3` against the `+0x18` count and hands the `+0x10` element to f... | I |
| `0x7000913b9c` | container slot 3: bounds-checked element access that tail-dispatches the callback at `x1+0xc0` | I |
| `0x7000913bec` | getter: returns the element count at this`+0x18` (vtable slot 4) | I |
| `0x7000913bf4` | returns the constant 1 (vtable slot 5 element-kind tag of the container) | I |
| `0x7000913bfc` | vtable slot 1 teardown: calls `f_700088feb8`, then tail-calls `f_70008b8530` | I |
| `0x7000913c20` | adjustor thunk: this = `x8` + (`x9` >> 1), then dispatch the slot held in `x4` | I |
| `0x7000913c3c` | vtable slot 1 of `0x70021959a0`: deleting destructor, single tail-call to free | I |
| `0x7000913c40` | container slot 2 for string elements: bounds check, then strlen/memmove the text into the `+0x10` a... | I |
| `0x7000913e88` | container slot 3 for string elements: shorter variant of the slot 2 move, called from `0x7000913c40` | I |
| `0x7000913fe8` | getter: returns the element count at this`+0x18` (slot 4 of `0x70021959a0`) | I |
| `0x7000913ff0` | returns the constant 2 (vtable slot 5 element-kind tag) | I |
| `0x7000913ff8` | vtable slot 1 destructor stub of `0x70021959e0`: single `f_7001541118` call | I |
| `0x700091401c` | adjustor thunk: this = `x8` + (`x9` >> 1), dispatch through the slot in `x4` | I |
| `0x7000914038` | allocates a `0x20`-byte copy carrying the vtable block at `+0x9d0+0x10` | I |
| `0x700091407c` | equality operator: compares the `+0x8` pointer then the `+0x10` pair, returns 0 or 1 | I |
| `0x70009140bc` | vtable slot 1 of `0x7002195a18`: deleting destructor, tail-call to free | I |
| `0x70009140c0` | container slot 2: allocates a `0x20`-byte element and tail-calls `f_700089ae80` with the `x1+0xc0` payload | I |
| `0x7000914128` | container slot 3: indexes the 16-byte array at `+0x10` by `x3` and calls `f_700089b160` | I |
| `0x7000914178` | getter: returns the element count at this`+0x18` (slot 4 of `0x7002195a18`) | I |
| `0x7000914180` | returns the constant 3 (vtable slot 5 element-kind tag) | I |
| `0x7000914188` | vtable slot 1: tail-call to `f_70008b8530` (container teardown) | I |
| `0x700091418c` | adjustor thunk: this = `x8` + (`x9` >> 1), then dispatch the slot held in `x1` | I |
| `0x70009141a8` | equality operator: compares the `+0x8` pointer and the `+0x10` pair, returns 0 or 1 | I |
| `0x70009141e8` | vtable slot 1 of `0x7002195a88`: deleting destructor, tail-call to free | I |
| `0x70009141ec` | container slot 2: bounds check then tail-call `f_700089b3c0` on the `0x18`-byte element | I |
| `0x7000914278` | container slot 3: bounds-checked access that tail-dispatches the callback at `x1+0xc0` | I |
| `0x70009142c8` | getter: returns the element count at this`+0x18` (slot 4 of `0x7002195a88`) | I |
| `0x70009142d0` | returns the constant 1 (vtable slot 5 element-kind tag) | I |
| `0x70009142d8` | vtable slot 1 teardown: calls `f_700088feb8` then tail-calls `f_70008b8530` | I |
| `0x70009142fc` | adjustor thunk: this = `x8` + (`x9` >> 1), dispatch the slot held in `x4` | I |
| `0x7000914318` | vtable slot 1 destructor stub of `0x7002195af0`: single `f_7001541118` call | I |
| `0x700091433c` | adjustor thunk (vtable `0x7002195af0` slot 2): this = `x8` + (`x9` >> 1), dispatch the slot in `x2` | I |
| `0x7000914358` | allocates a `0x20`-byte copy carrying the vtable block at `+0xae0+0x10` | I |
| `0x700091439c` | equality operator: `+0x8` pointer then the two-word key at `+0x10`, result 0 or 1 | I |
| `0x70009143dc` | vtable slot 1 destructor stub of `0x7002195b28`: single `f_7001541118` call | I |
| `0x7000914400` | adjustor thunk (vtable `0x7002195b28` slot 2): this = `x8` + (`x9` >> 1), dispatch the slot in `x2` | I |
| `0x700091441c` | allocates a `0x20`-byte copy carrying the vtable block at `+0xb18+0x10` | I |
| `0x7000914460` | equality operator (vtable `0x7002195b28` slot 4): `+0x8` pointer then the `+0x10` pair, result 0 or 1 | I |
| `0x70009144a0` | vtable slot 1 destructor stub of `0x7002195b60`: single `f_7001541118` call | I |
| `0x70009144c4` | string slot 2: adjusts this from `+0x8`/`+0x18` and copies the text with memmove, allocating the `0x20`... | I |
| `0x70009145e4` | allocates `0x20` bytes and sets vtable from `+0xb50` | I |
| `0x7000914628` | equality operator (vtable `0x7002195b60` slot 4): `+0x8` pointer then the `+0x10` pair, result 0 or 1 | I |
| `0x7000914668` | frees two subobjects then tears down the `+0x4c0` member | I |
| `0x700091468c` | `std::vector` at `+0x4c0` length check, then tail-call `f_70009146a0`; 15 callers | C |
| `0x70009146a0` | reallocates vector storage between `+0x0` and `+0x10`, moving elements | I |
| `0x700091482c` | `std::vector` at `+0x4c0` length check, then tail-call `f_7000914840`; 6 callers | C |
| `0x7000914840` | `std::vector` at `+0x4c0` length check, then tail-call `f_7000914854` (its destructor) | C |
| `0x7000914854` | vector destructor: two `f_7001541118` calls | I |
| `0x7000914878` | adjustor thunk (vtable `0x7002195bb8` slot 2): this = `x8` + (`x9` >> 1), dispatch the slot in `x2` | I |
| `0x7000914894` | allocates a `0x20`-byte copy carrying the vtable block at `+0xba8+0x10` | I |
| `0x70009148d8` | equality operator (vtable `0x7002195bb8` slot 4): `+0x8` pointer then the `+0x10` pair, result 0 or 1 | I |
| `0x7000914918` | initialises a flag object with vtable `+0x4b8`, `+0x8`=1 | I |
| `0x7000914940` | hex-encodes state with the 0123456789abcdef table | C |
| `0x7000914dd0` | empty function, 5 lines: prologue and return only (vtable slot 0 of the `VsCpuArena` setup class) | I |
| `0x7000914dd4` | vtable slot 1 of `0x7002195c20`: deleting destructor, single tail-call to free | I |
| `0x7000914dd8` | returns the constant 1 (vtable slot 3) | I |
| `0x7000914de0` | returns the constant 0 (vtable slot 4) | I |
| `0x7000914de8` | vtable slot 5: returns the `CChallengeModuleSetupVsCpuArena` class-name string at this`+0x66e` | C |
| `0x7000914df4` | returns the constant 1 (vtable slot 6) | I |
| `0x7000914dfc` | returns the constant 10000 (`0x2710`), a vtable slot 7 config value | I |
| `0x7000914e04` | returns the constant 0 (vtable slot 8) | I |
| `0x7000914e0c` | empty function, 5 lines: prologue and return only (vtable slot 9) | I |
| `0x7000914e10` | vtable slot 1 destructor stub of CChallengeStateInfoVsCPUArenaSetup: single `f_7001541118` call | C |
| `0x7000914e34` | returns the constant 4 (state-info kind, vtable slot 2) | I |
| `0x7000914e3c` | vtable slot 3: returns the `CChallengeStateInfoVsCPUArenaSetup` class-name string at this`+0xa33` | C |
| `0x7000914e48` | sets vtable `+0xc8` then logs the arena sub-mode transition | C |
| `0x7000914e80` | creates a sub-mode task object and zeroes state `+0xeec` | I |
| `0x7000915210` | posts a sub-mode 2 task, logging the arena transition | I |
| `0x700091558c` | switches the arena sub-mode to `ARENAGAUNT` (7) and builds the gauntlet module object | C |
| `0x700091592c` | switches the arena sub-mode to `ARENAEVENT` (10) and builds the event module object | C |
| `0x7000915ccc` | logs and posts a sub-mode 0xb task via `f_70009321b0` | I |
| `0x7000916030` | sets vtable `+0xf0` then logs the casual-coop sub-mode transition | C |
| `0x7000916068` | logs sub-mode 0xc and posts a task object | I |
| `0x7000916220` | sets vtable `+0xd60` then logs the sub-mode 3 transition | C |
| `0x7000916248` | builds a sub-mode task at `+0x2b8`, zeroes `+0xeec` | I |
| `0x70009163b4` | clears the arena roster: resets the player maps and logs the free/owned player counts | C |
| `0x7000916584` | returns the constant 1 (vtable slot 3); one unreachable trap site | I |
| `0x7000916590` | loads the `item_archetype` list (indices 1..`0x30`) into the card's archetype slots | C |
| `0x7000916700` | parses the `item_equips` list with atoi and installs the item's equip slots | C |
| `0x7000916900` | parses the `item_perks` list with atoi and fills the perk slots of the item card | C |
| `0x7000916b60` | reads a card's `position` and `role`, then forwards to the item_equips loader | C |
| `0x7000916ca4` | initialises a struct: vtable `+0x100`, fields `+0x10`/`+0x11`/`+0x14` | I |
| `0x7000916cc8` | initialises a struct with fields at `+0x10`/`+0x11`/`+0x14` | I |
| `0x7000916cec` | destructor: vtable `+0x100`, releases `+0x20`, clears `+0x28` | I |
| `0x7000916d38` | deleting destructor: runs `f_7000916cec` then frees | I |
| `0x7000916d5c` | builds the arena team view: picks `arena_team.view` vs view_by_team from the `+0x4` sub-mode and co... | C |
| `0x7000916f80` | builds a squad request from the "`squad_type`"/"`team_id`"/"`custom_team_id`" keys via `f_70008c9dac` | C |
| `0x70009170a0` | builds a `matchmaking` request from "`vs_type`", "`matchmaking`" and "`tournament_team`" plus the... | C |
| `0x70009173bc` | arena team-view slot 3: virtual dispatch on the request object, then calls the colour routine f_7... | I |
| `0x70009174e0` | applies the arena team's primary/secondary hue, saturation and brightness values to the team colours | C |
| `0x7000917ea0` | resolves each "`roster_player_id`" in "`arena_players`" and logs "`WARNING id NOT FOUND!!!!`" whe... | C |
| `0x700091827c` | init helper: vtable `+0xe40` and clears `+0x10` | I |
| `0x7000918294` | mini-season stats view task: allocates a `0x20`-byte request and stores the "... | C |
| `0x7000918390` | builds the away/home squad stat blocks ("`stat_names`", "`home_stats`", "`away_stats`") from the... | C |
| `0x70009186cc` | result check of the mini-season stats view: succeeds only when the status word at `+0x24` is 4 or 2 | I |
| `0x7000918760` | parses the batting stat keys "`b_hr`", "`b_double`", "`b_triple`", "`b_bb`", "`b_hbp`", "`b_sf`"... | C |
| `0x7000919120` | stores the address `x8+0xeb0+0x10` into the 8-byte field at `x0`; vtable-pointer setter with 9 callers | I |
| `0x7000919134` | loading-screen task: allocates a `0x20`-byte request and stores the "... | C |
| `0x7000919228` | derives "`home_team_is_custom`"/"`away_team_is_custom`" from the home/away squad-type and team-id... | C |
| `0x7000919580` | result check of the loading-screen task: accepts only the status values 4 and 2 at `+0x24` | I |
| `0x7000919614` | opponent-uniform view task: allocates a `0x20`-byte request and stores the "... | C |
| `0x7000919700` | reads the player's uniform colours (hue/saturation/brightness pairs) out of the "uniform_favorite... | C |
| `0x70009198e4` | result check of the uniform-view task: accepts only the status values 4 and 2 at `+0x24` | I |
| `0x7000919978` | sets vtable from `+0xf20` then tails `f_70009b5590` | I |
| `0x700091998c` | empty function, 5 lines: CChallengeModuleArenaLogos vtable slot 2, prologue and return only | I |
| `0x7000919990` | runs the logo decompression `f_70009199fc` and reports the outcome through the `+0x8` state object | I |
| `0x70009199fc` | decompresses an arena logo and logs "`Decompression Complete. Before[%d] After[%d]`" or the failu... | C |
| `0x7000919d00` | drives the `DiamondDynasty` sequence: transition then `f_7000907f10` | C |
| `0x7000919d94` | clears the `+0x8` status word of the `ArenaLogosSaveOpp` task (8-byte setter stub) | I |
| `0x7000919d9c` | opponent-logo save: gates on the player index at `+0x8` differing from 1, then calls `f_70016bd600` | I |
| `0x7000919e28` | clears the `+0x8` status word of the `ArenaLogosSaveMine` task (8-byte setter stub) | I |
| `0x7000919e30` | save-my-logo: compares the player index at `+0x8` with 2 and calls `f_70008d0108`, returning 1 | I |
| `0x7000919ea4` | empty function, 5 lines: CChallengeModuleArenaLogosSerialize vtable slot 2, prologue and return only | I |
| `0x7000919ea8` | clears the `+0x8d` serialize flag and returns 1 unless the mode word at `+0x8` is 2 | I |
| `0x7000919ef8` | stores the address `x8+0xf90+0x10` into the 8-byte field at `x0`; second vtable-pointer setter (8 cal... | I |
| `0x7000919f0c` | stadiums view task: checks the "DiamondDynasty" mode, then builds the "... | C |
| `0x700091a020` | adds the "`stadium`"/"`stadiums`" entries for the given "`player_id`" to the `stadium` request | C |
| `0x700091a16c` | result check of the stadiums task: accepts only the status values 4 and 2 at `+0x24` | I |
| `0x700091a200` | constant stub, 7 lines: returns 1 (CChallengeModuleArenaSetupDefender vtable slot 3) | I |
| `0x700091a208` | calls the highest-ratings difficulty setup `f_700090efc0`, then returns 1 | I |
| `0x700091a220` | singles game-DB setup: builds the option strings (vector memmove) and calls `f_7000a6d050`/`f_7000a6`... | I |
| `0x700091ace4` | reads the `+0x678` table and formats through `f_700181c83c` | I |
| `0x700091aec8` | initialises `+0x8`/`+0x10`/`+0x18` then tails `f_70009b55d0` | I |
| `0x700091aee8` | team-view task: picks the "`singles_mission.view_teams`" or "`raids.view_team`" key and fills the... | C |
| `0x700091b064` | collects "`team_ids`" into the raid request and stores "`raid_team_id`" | C |
| `0x700091b1e0` | fills an arena team record: "`name`", "`abbreviation`", "`location`", "`jersey_index`", "... | C |
| `0x700091b6cc` | team-view status handler: switches on the status at `+0x24` and builds the reply via `f_70009b6ce4`/f... | I |
| `0x700091b7ac` | constant stub, 7 lines: returns 1 (CChallengeModuleArenaSetupControllers vtable slot 3) | I |
| `0x700091b7b4` | adds the two starter counts at `+0x734` and `+0x738` and hands the total to `f_700181ab84` | I |
| `0x700091b880` | roster check: compares the count at `+0x678` with the expected value and reports error code `0x39` | I |
| `0x700091b9bc` | team check: reads the `+0x8` flag, calls `f_700090e5c4` and returns the validity bool | I |
| `0x700091ba3c` | deleting-destructor slot 1 of CChallengeModuleSetupArenaFriend: tail-calls free | C |
| `0x700091ba40` | returns the object's name pointer at `x0+0x344` ("`CChallengeModuleSetupArenaFriend`") | C |
| `0x700091ba4c` | deleting-destructor slot 1 of CChallengeModuleSetupArenaGauntlet: tail-calls free | C |
| `0x700091ba50` | returns the object's name pointer at `x0+0xa28` ("`CChallengeModuleSetupArenaGauntlet`") | C |
| `0x700091ba5c` | deleting-destructor slot 1 of CChallengeModuleSetupArenaEvent: tail-calls free | C |
| `0x700091ba60` | returns the object's name pointer at `x0+0xbe8` ("`CChallengeModuleSetupArenaEvent`") | C |
| `0x700091ba6c` | deleting-destructor slot 1 of CChallengeModuleSetupRegular (table `0x70021961d0`): tail-calls free | C |
| `0x700091ba70` | returns the object's name pointer at `x0+0xa56` ("`CChallengeModuleSetupRegular`") | C |
| `0x700091ba7c` | deleting-destructor slot 1 of CChallengeModuleArenaClear: tail-calls free | C |
| `0x700091ba80` | returns the object's name pointer at `x0+0x92f` ("`CChallengeModuleArenaClear`") | C |
| `0x700091ba8c` | deleting-destructor slot 1 of CChallengeModuleArenaOppUniform: tail-calls free | C |
| `0x700091ba90` | returns the object's name pointer at `x0+0xa73` ("`CChallengeModuleArenaOppUniform`") | C |
| `0x700091ba9c` | deleting-destructor slot 1 of CChallengeModuleArenaLogosSaveOpp: tail-calls free | C |
| `0x700091baa0` | returns the object's name pointer at `x0+0xed2` ("`CChallengeModuleArenaLogosSaveOpp`") | C |
| `0x700091baac` | constant stub, 7 lines: returns 0 (CChallengeModuleArenaLogosSaveOpp vtable slot 6) | I |
| `0x700091bab4` | deleting-destructor slot 1 of CChallengeModuleArenaLogosSaveMine: tail-calls free | C |
| `0x700091bab8` | returns the object's name pointer at `x0+0x94a` ("`CChallengeModuleArenaLogosSaveMine`") | C |
| `0x700091bac4` | constant stub, 7 lines: returns 0 (CChallengeModuleArenaLogosSaveMine vtable slot 6) | I |
| `0x700091bacc` | deleting-destructor slot 1 of CChallengeModuleArenaLogosSerialize: tail-calls free | C |
| `0x700091bad0` | returns the object's name pointer at `x0+0x6d6` ("`CChallengeModuleArenaLogosSerialize`") | C |
| `0x700091badc` | constant stub, 7 lines: returns 0 (CChallengeModuleArenaLogosSerialize vtable slot 6) | I |
| `0x700091bae4` | deleting-destructor slot 1 of CChallengeModuleArenaSetupGameDB: tail-calls free | C |
| `0x700091bae8` | empty function, 5 lines: CChallengeModuleArenaSetupGameDB vtable slot 2, prologue and return only | I |
| `0x700091baec` | returns the object's name pointer at `x0+0xbce` ("`CChallengeModuleArenaSetupGameDB`") | C |
| `0x700091baf8` | deleting-destructor slot 1 of CChallengeModuleArenaSetupGameDBSingles: tail-calls free | C |
| `0x700091bafc` | empty function, 5 lines: CChallengeModuleArenaSetupGameDBSingles vtable slot 2 stub | I |
| `0x700091bb00` | returns the object's name pointer at `x0+0x369` ("`CChallengeModuleArenaSetupGameDBSingles`") | C |
| `0x700091bb0c` | deleting-destructor slot 1 of CChallengeModuleArenaSetupDefender: tail-calls free | C |
| `0x700091bb10` | empty function, 5 lines: CChallengeModuleArenaSetupDefender vtable slot 2 stub | I |
| `0x700091bb14` | returns the object's name pointer at `x0+0xa93` ("`CChallengeModuleArenaSetupDefender`") | C |
| `0x700091bb20` | deleting-destructor slot 1 of CChallengeModuleArenaSetupControllers: tail-calls free | C |
| `0x700091bb24` | empty function, 5 lines: CChallengeModuleArenaSetupControllers vtable slot 2 stub | I |
| `0x700091bb28` | returns the object's name pointer at `x0+0x8d0` ("`CChallengeModuleArenaSetupControllers`") | C |
| `0x700091bb34` | deleting-destructor slot 1 of CChallengeModuleArenaChooseStarter: tail-calls free | C |
| `0x700091bb38` | empty function, 5 lines: CChallengeModuleArenaChooseStarter vtable slot 2 stub | I |
| `0x700091bb3c` | returns the object's name pointer at `x0+0xb45` ("`CChallengeModuleArenaChooseStarter`") | C |
| `0x700091bb48` | deleting-destructor slot 1 of CChallengeModuleCheckRosters: tail-calls free | C |
| `0x700091bb4c` | empty function, 5 lines: CChallengeModuleCheckRosters vtable slot 2 stub | I |
| `0x700091bb50` | returns the object's name pointer at `x0+0xff2` ("`CChallengeModuleCheckRosters`") | C |
| `0x700091bb5c` | deleting-destructor slot 1 of CChallengeModuleCheckTeam: tail-calls free | C |
| `0x700091bb60` | empty function, 5 lines: CChallengeModuleCheckTeam vtable slot 2 stub | I |
| `0x700091bb64` | returns the object's name pointer at `x0+0x70` ("`CChallengeModuleCheckTeam`") | C |
| `0x700091bb70` | deleting-destructor slot 1 of CChallengeModuleSetupArena: tail-calls free | C |
| `0x700091bb74` | returns the object's name pointer at `x0+0xf` ("`CChallengeModuleSetupArena`") | C |
| `0x700091bb80` | deleting-destructor slot 1 of CChallengeModuleSetupArenaCoop: tail-calls free | C |
| `0x700091bb84` | returns the object's name pointer at `x0+0x297` ("`CChallengeModuleSetupArenaCoop`") | C |
| `0x700091bb90` | deleting-destructor slot 1 of CChallengeModuleSetupArenaKoth: tail-calls free | C |
| `0x700091bb94` | returns the object's name pointer at `x0+0x26c` ("`CChallengeModuleSetupArenaKoth`") | C |
| `0x700091bba0` | returns the object's name pointer at `x0+0xfb3` ("`CChallengeModuleArenaTeamView`") | C |
| `0x700091bbac` | constant stub, 7 lines: returns `0x7918` (CChallengeModuleArenaTeamView vtable slot 7) | I |
| `0x700091bbb4` | deleting-destructor slot 1 of CChallengeModuleArenaMiniSeasonStatsView: tail-calls free | C |
| `0x700091bbb8` | returns the object's name pointer at `x0+0xa4b` ("`CChallengeModuleArenaMiniSeasonStatsView`") | C |
| `0x700091bbc4` | deleting-destructor slot 1 of CChallengeModuleArenaLoadingScreen: tail-calls free | C |
| `0x700091bbc8` | returns the object's name pointer at `x0+0x3f4` ("`CChallengeModuleArenaLoadingScreen`") | C |
| `0x700091bbd4` | constructor slot 0: stores the vtable at `+0xf20+0x10` into `x0`, then tails `f_70009b55d0` | I |
| `0x700091bbe8` | destructor: vtable from `+0x160`, `f_70009b55d0`, then frees | I |
| `0x700091bc1c` | returns the object's name pointer at `x0+0x1c` ("`CChallengeModuleArenaLogos`") | C |
| `0x700091bc28` | constant stub, 7 lines: returns 1 (CChallengeModuleArenaLogos vtable slot 6) | I |
| `0x700091bc30` | constant stub, 7 lines: returns `0xafc8` (CChallengeModuleArenaLogos vtable slot 7) | I |
| `0x700091bc38` | deleting-destructor slot 1 of CChallengeModuleArenaStadiums: tail-calls free | C |
| `0x700091bc3c` | returns the object's name pointer at `x0+0x595` ("`CChallengeModuleArenaStadiums`") | C |
| `0x700091bc48` | deleting-destructor slot 1 of CChallengeModuleSinglesTeamView: tail-calls free | C |
| `0x700091bc4c` | returns the object's name pointer at `x0+0xb68` ("`CChallengeModuleSinglesTeamView`") | C |
| `0x700091bc58` | constant stub, 7 lines: returns `0x7918` (CChallengeModuleSinglesTeamView vtable slot 7) | I |
| `0x700091bc60` | slot 1 of the 5-entry table at `0x7002196780`: forwards to `f_7001541118` and returns | I |
| `0x700091bc84` | slot 2 of the `0x7002196780` table: virtual thunk that rebases to `x0+0x8` and tail-dispatches | I |
| `0x700091bca0` | slot 3 of the `0x7002196780` table: allocates `0x20` bytes, vtable `+0x770`, copies the key and id | I |
| `0x700091bce4` | slot 4 of the `0x7002196780` table: equality predicate on the `+0x8` key and the `+0x10` id word | I |
| `0x700091bd24` | slot 1 of the 5-entry table at `0x70021967b8`: forwards to `f_7001541118` and returns | I |
| `0x700091bd48` | slot 2 of the `0x70021967b8` table: virtual thunk that rebases to `x0+0x8` and tail-dispatches | I |
| `0x700091bd64` | slot 3 of the `0x70021967b8` table: allocates `0x20` bytes, vtable `+0x7a8`, copies the key and id | I |
| `0x700091bda8` | slot 4 of the `0x70021967b8` table: equality predicate on the `+0x8` key and the `+0x10` id word | I |
| `0x700091bde8` | slot 1 of the 5-entry table at `0x70021967f0`: forwards to `f_7001541118` and returns | I |
| `0x700091be0c` | slot 2 of the `0x70021967f0` table: virtual thunk that rebases to `x0+0x8` and tail-dispatches | I |
| `0x700091be28` | slot 3 of the `0x70021967f0` table: allocates `0x20` bytes, vtable `+0x7e0`, copies the key and id | I |
| `0x700091be6c` | slot 4 of the `0x70021967f0` table: equality predicate on the `+0x8` key and the `+0x10` id word | I |
| `0x700091beac` | slot 1 of the 5-entry table at `0x7002196828`: forwards to `f_7001541118` and returns | I |
| `0x700091bed0` | slot 2 of the `0x7002196828` table: virtual thunk that rebases to `x0+0x8` and tail-dispatches | I |
| `0x700091beec` | slot 3 of the `0x7002196828` table: allocates `0x20` bytes, vtable `+0x818`, copies the key and id | I |
| `0x700091bf30` | slot 4 of the `0x7002196828` table: equality predicate on the `+0x8` key and the `+0x10` id word | I |
| `0x700091bf70` | slot 1 of the 5-entry table at `0x7002196860`: forwards to `f_7001541118` and returns | I |
| `0x700091bf94` | slot 2 of the `0x7002196860` table: virtual thunk that rebases to `x0+0x8` and tail-dispatches | I |
| `0x700091bfb0` | slot 3 of the `0x7002196860` table: allocates `0x20` bytes, vtable `+0x850`, copies the key and id | I |
| `0x700091bff4` | slot 4 of the `0x7002196860` table: equality predicate on the `+0x8` key and the `+0x10` id word | I |
| `0x700091c034` | slot 1 of the 5-entry table at `0x7002196898`: forwards to `f_7001541118` and returns | I |
| `0x700091c058` | slot 2 of the `0x7002196898` table: virtual thunk that rebases to `x0+0x8` and tail-dispatches | I |
| `0x700091c074` | slot 3 of the `0x7002196898` table: allocates `0x20` bytes, vtable `+0x888`, copies the key and id | I |
| `0x700091c0b8` | slot 4 of the `0x7002196898` table: equality predicate on the `+0x8` key and the `+0x10` id word | I |
| `0x700091c0f8` | sets `+0x8`=1 and `+0xc`=id, copies the challenge list | I |
| `0x700091c1d0` | copies the challenge-list container and sets the `+0x8` flag | I |
| `0x700091c530` | grows a vector from `+0x10` then chains to `f_700091c71c` | I |
| `0x700091c71c` | appends an entry from the `+0x2c0`/`+0x2c8` range | I |
| `0x700091c854` | builds a challenge entry with vtable `+0x910` and status `+0xfc` | I |
| `0x700091c8cc` | builds the `+0x910` challenge entry after `f_700091c1d0` | I |
| `0x700091c9bc` | constructs a task at `+0x2b8` and posts via `f_70009321b0` | I |
| `0x700091cc14` | play-now setup: allocates an 8-byte task for the `+0x2b8` object and posts it via `f_70009321b0` | C |
| `0x700091ce70` | stores the address `x8+0x960+0x10` into the 8-byte field at `x0`; vtable-pointer setter (1 caller) | I |
| `0x700091ce84` | ranked play-now setup: builds the `+0x2b8` task and posts it via `f_70009321b0` | C |
| `0x700091d098` | allocates an 8-byte task and posts it | I |
| `0x700091d2b8` | destructor: vtable `+0x270`, frees the `+0x8` object | I |
| `0x700091d2f4` | unreachable trap stub, 5 lines: 1 `rt_udf` site in vtable slot 1 (`0x70021969e0`) | I |
| `0x700091d2f8` | allocates the `0xb0`-byte "`playnow_game_options`" record and fills its defaults (`0xff` difficulty b... | C |
| `0x700091d3d4` | predicate, 9 lines: returns 1 when the argument equals 0 (playnow options vtable slot 4) | I |
| `0x700091d3e0` | init: vtable `+0xa80` with fields `+0x10` and `+0x18` | I |
| `0x700091d3fc` | destructor: vtable `+0x278`, `f_70009b8e28`, clears `+0x8` | I |
| `0x700091d44c` | deleting destructor: runs `f_700091d3fc` then frees | I |
| `0x700091d470` | discover-match setup: allocates the `0xb0`-byte "`playnow_game_options`" record and fills "... | C |
| `0x700091db34` | host/guest dispatch: logs "`CHALLENGESYSTEM: I AM THE HOST`" or "... | C |
| `0x700091dd60` | assigns the string at `+0x10` using strlen | I |
| `0x700091dd94` | assigns the string at `+0x28` using strlen | I |
| `0x700091ddc8` | returns the 16-bit field at `+0x258` of the discover-match object, 0 when it is null | I |
| `0x700091dde4` | forwards `x1` to `f_70009ec1d0` on the object returned by `f_70009b8d9c` (tail call) | I |
| `0x700091de18` | returns the 16-bit field at `+0x25a` of the discover-match object, 0 when it is null | I |
| `0x700091de34` | returns the 32-bit field at `+0x25c` of the discover-match object, 0 when it is null | I |
| `0x700091de50` | returns the 32-bit field at `+0x260` of the discover-match object, 0 when it is null | I |
| `0x700091de6c` | returns the address of the `+0x58` sub-object, or 0 when the discover-match object is null | I |
| `0x700091de90` | compares the mode word at `+0xc0` with 4 and returns the `+0x28` address via `f_70009ec1b4` | I |
| `0x700091dfa4` | reads the match settings through `f_70009ec174` and copies them into the caller's struct; returns 1 | I |
| `0x700091e110` | init: vtable `+0xb30` and `+0x10`=`x1` | I |
| `0x700091e128` | destructor: vtable `+0x280`, `f_70009b8e28`, clears `+0x8` | I |
| `0x700091e178` | deleting destructor: runs `f_700091e128` then frees | I |
| `0x700091e19c` | solo discover-match setup: allocates the `0xb0`-byte "`playnow_game_options`" record with `0xff` defa... | C |
| `0x700091e448` | builds a key string for the `+0x2b8` challenge object | I |
| `0x700091e56c` | returns the `+0x58` sub-object address of the solo-match object, or 0 when it is null | I |
| `0x700091e58c` | tails `f_70009ec1b4` on the object from `f_70009b8d9c` (solo-match settings accessor) | I |
| `0x700091e5ac` | init: vtable `+0xbe0` and `+0x8`=0 | I |
| `0x700091e5c4` | reads `+0xa48` from the `f_70009b7ca8` result | I |
| `0x700091e62c` | deleting destructor: runs `f_700091e5c4` then frees | I |
| `0x700091e650` | join-match task: reads the match string at `+0x164` and builds the request via `f_7000a47830` and f_7... | I |
| `0x700091e7e0` | reads `+0xa48` and dispatches its virtual slot `+0x8` | I |
| `0x700091e830` | string accessor: reads the `+0x2b8` object's text after strlen and returns it through tail `f_70000e`... | I |
| `0x700091e988` | join-match status handler: switches on the `+0x8` state (2 or 1) and logs through `f_700093202c` | I |
| `0x700091ea14` | init: vtable `+0xc50` and `+0x8`=0 | I |
| `0x700091ea2c` | destructor: vtable `+0xc50` then `f_70009b7dec` | I |
| `0x700091ea9c` | deleting destructor: runs `f_700091ea2c` then frees | I |
| `0x700091eac0` | join-solo task: checks the `+0xa48` session object and formats the session id with `f_7001538a18` | I |
| `0x700091ec34` | reads `+0xa48` and stores its virtual `+0x8` result | I |
| `0x700091ec80` | formats the `+0x2b8` challenge name into the entry | I |
| `0x700091ed54` | join-solo status handler: dispatches the `+0x350` task and logs the solo-game banner via `f_7000a4a2c8` | I |
| `0x700091ede4` | init: vtable `+0x2d8`, zero `+0x8`, tail `f_70009b5590` | I |
| `0x700091ee20` | destructor: frees the `+0x30` vector, vtable `+0x2d8` | I |
| `0x700091ee68` | deleting destructor: runs `f_700091ee20` then frees | I |
| `0x700091ee8c` | stadium init: calls `f_7001a3fa58` and `f_700076d688`, then sets the `+0x8` state word to 3 | I |
| `0x700091eec0` | stadium state machine: jumps by the state word at `+0x8` (0..3) and calls `f_700091ef8c` | I |
| `0x700091ef8c` | tests `f_70009b5764` then builds entries via `f_7000927660` | I |
| `0x700091f0e8` | wait-for-face-scans guard: returns 1 unless the `+0x540` face-scan work is still running | I |
| `0x700091f120` | negotiate-settings status handler: fails when the `+0x8` object is null or the `+0x24` status is not 4 | I |
| `0x700091f1c0` | game-option view task: builds the `0x20`-byte request with the "`game_option.view`" key from the +0... | C |
| `0x700091f284` | serialises the game options: "`game_type`" set to "`EXHIBITION`" plus "`hitting_difficulty`"/"... | C |
| `0x700091f468` | init: vtable `+0xd30` and clears `+0x10` | I |
| `0x700091f480` | sets vtable `+0xda0`, reads `+0x530`, returns 1 | I |
| `0x700091f4a8` | fetch-missions status handler: returns 1 unless the request status at `+0x24` is 4 or 2 | I |
| `0x700091f51c` | mission view task: fills the request with the "`mission.view_client`" key and posts it | C |
| `0x700091f5f0` | writes the "`mission`"/"`missions`" entries of the `mission` list at `+0x530` during serialisation | C |
| `0x700091f6a0` | user-settings send: htons the index and sends each setting through `f_7000a49820` | I |
| `0x700091f73c` | user-settings receive: while the mode at `+0xc0` is not 3, sends each setting through `f_7000a49820` | I |
| `0x700091f7d0` | audio-unlock send: clears the `+0xd` flag and, when the mode at `+0xc0` is 3, tails `f_7000a498a4` | I |
| `0x700091f818` | audio-unlock receive: returns the `+0xd` flag state read through the `+0xa98` pointer | I |
| `0x700091f860` | default/favourite team check: returns 1 at once when `+0x418` is set, else updates the team via f_7... | I |
| `0x700091f95c` | pairs two game-DB objects from `f_7001824b74`(2) and `f_7001824b74`(1) through `f_700066f324` | I |
| `0x700091f9a0` | collects results from the four `f_7000a5ad` getters | I |
| `0x7000920000` | writes 0 to two output words then queries match objects | I |
| `0x7000920188` | start gate: compares the `+0x2b0` count with twice the `+0x16a` value, then calls `f_7000a4a1f0` | I |
| `0x7000920210` | collects results and appends them through `f_7000927070` | I |
| `0x7000920988` | co-op start gate: uses sub-mode 2 when the `+0x8` flag is clear and checks the `+0x168` online state | I |
| `0x70009209e0` | queries the manager and two match objects, returns 1 | I |
| `0x7000920d7c` | shared-space start: calls `f_7000a4a1f0` with mode 4 and returns 1 | I |
| `0x7000920db4` | empty function, 5 lines: CChallengeModulePlayType vtable slot 2, prologue and return only | I |
| `0x7000920db8` | constant stub, 7 lines: returns 1 (CChallengeModulePlayType vtable slot 3) | I |
| `0x7000920dc0` | init helper: vtable `+0x318`, stores `x2` at `+0xc8` | I |
| `0x7000920e00` | copies the game_option.view string into the `+0x320` object | C |
| `0x7000920f3c` | fetch-user-settings: strcmp's the "`game_option.view`" key against "`ARENA`"/"`CASUAL_COOP`" to p... | C |
| `0x7000921210` | serialises the full options block: "`game_type`", "`hitting_difficulty`", "`pitching_difficulty`"... | C |
| `0x7000922364` | fetch-user-settings status handler: accepts only the status values 4 and 2 at `+0x24` | I |
| `0x7000922400` | parses the "`Innings`" option value: strcmp's the key and rebuilds the value string with memmove | C |
| `0x7000922610` | matches a 16-bit id against `+0x30`, `+0x32` and `+0xe0` | I |
| `0x70009228c8` | roster-download poll: clears the `+0xc` field and maps the load state from `f_70009a2f74` to a bool | I |
| `0x7000922900` | init: vtable `+0xef0` with bytes at `+0x8`/`+0x9` | I |
| `0x7000922924` | empty function, 5 lines: CChallengeModuleSyncUp vtable slot 0, prologue and return only | I |
| `0x7000922928` | deleting destructor: runs `f_7000922924` then frees | I |
| `0x700092294c` | sync-up update: virtual dispatch, code-6 check, then tails the ready-message sender `f_7000922a10` | I |
| `0x7000922a10` | builds and sends the peer sync packet: htons port, strncpy payload; logs "... | C |
| `0x7000922f20` | peer-ready handler: when the `+0xe` flag is set it logs the peer-ready line and sends the message | C |
| `0x7000923070` | maintenance warning: when the `+0x1ec` flag is set and the `+0x1c8` countdown expired, tails `f_7000a8`... | I |
| `0x70009230c4` | clears a record and stores a field at `+0x28` | I |
| `0x70009230e0` | initialises the option record, clears `+0x50`, calls `f_7000927d30` | I |
| `0x7000923280` | destructor: vtable `+0x340`, releases the `+0x68` subobject | I |
| `0x7000923428` | thunk: stamps the vtable at `+0x8b0+0x10`, then tail-dispatches the `+0x8` sub-object's slot 1 | I |
| `0x7000923450` | deleting destructor: runs `f_7000923280` then frees | I |
| `0x7000923474` | casual co-op search: logs "`CHALLENGESYSTEM: Searching for casual co-op matchmaking session`" and... | C |
| `0x7000923600` | challenge failure handler: picks the null-match-session or match-failure line and reports it | C |
| `0x70009239a4` | connects to the co-op matchmaking session at `+0x2f8` and starts the connect API `f_70009b6bb0` | C |
| `0x7000923bbc` | counts the `+0x70` list and logs the co-op matchmaking session | C |
| `0x7000923c28` | co-op session event: prints the session line with `LOCKED`/`UNLOCKED` and routes the player events | C |
| `0x7000923f1c` | connection-established callback: logs the line and forwards the peer id to `f_7000923c28` | C |
| `0x7000924008` | connection-failed callback: logs the failure line and sets the `+0x58` error flag | C |
| `0x7000924040` | player add/remove hook: prints the co-op player line with "`ADDED`" or "`REMOVED`" and updates th... | C |
| `0x7000924300` | reads `+0x958` and appends the player entry via `f_7000928340` | I |
| `0x7000924400` | indexes a `0x30`-stride table by id, writes `+0x28` | I |
| `0x7000924580` | reads the `0x30`-stride player entry and compares `+0x28` | I |
| `0x7000924650` | per-player input event: logs the processing line and rejects players that are not valid | C |
| `0x7000924a90` | invalid-player handler: logs "`CHALLENGESYSTEM: Match player %u is not valid!`" and removes the p... | C |
| `0x7000924bb4` | casual co-op setup: builds the `+0x2b8` task and posts it via `f_70009321b0` with "`EXHIBITION`" | C |
| `0x7000924ee8` | init: vtable `+0xfd0` and `+0x8`=`x1` | I |
| `0x7000924f00` | sets vtable `+0xfd0` then tails `f_70009b8e28` | I |
| `0x7000924f14` | deleting destructor: runs `f_7000924f00` then frees | I |
| `0x7000924f38` | shared-space discover: resets the search via `f_70009eb1a0` and starts a `0x63`-count query | I |
| `0x70009250a4` | match-ready handler: logs "`CHALLENGESYSTEM: MATCH IS READY`" and starts the match | C |
| `0x7000925208` | allocates an 8-byte task and posts via `f_70009321b0` | I |
| `0x700092533c` | spawns work on a new `nn::os` thread | C |
| `0x7000925518` | init: vtable `+0x3e8`, clears `+0x58`/`+0x68`, allocates | I |
| `0x70009255cc` | looks up the `+0x400` table entry and calls `f_7000925d94` | I |
| `0x7000925630` | destructor: vtable `+0x3e8`, releases the `f_70009b7c94` object | I |
| `0x7000925790` | deleting destructor: runs `f_7000925630` then frees | I |
| `0x70009257b4` | copies a name with strncpy and builds the entry | I |
| `0x7000925be0` | zeroes the out flag at `x3` then fills the entry | I |
| `0x7000925d94` | copies the `+0x38` record into the entry with strncpy | I |
| `0x7000925fa4` | party-sync update: virtual dispatch, code-6 filter, then forwards to `f_700092607c` | I |
| `0x700092607c` | reads the `+0x678` table head and calls `f_700076cae0` and peers | I |
| `0x70009262a8` | party-match-finished: looks up the "CoOpLobby" service via `f_7000b70898` and calls `f_7000b72510` | C |
| `0x70009262d8` | party-match setup: builds the `+0x2b8` task and posts it via `f_70009321b0` with "`CASUAL_COOP`" | C |
| `0x70009265c0` | deleting-destructor slot 1 of CChallengeModuleSetupRegular (table `0x70021970c0`): tail-calls free | C |
| `0x70009265c4` | returns the object's name pointer at `x0+0xa56` ("`CChallengeModuleSetupRegular`") | C |
| `0x70009265d0` | deleting-destructor slot 1 of CChallengeModuleSetupPlayNow: tail-calls free | C |
| `0x70009265d4` | module-name getter: returns this`+0xa78`, the "`CChallengeModuleSetupPlayNow`" name | C |
| `0x70009265e0` | vtable slot 1 delete stub: tails `f_70005b19d0` (free) to release the object, nothing else | C |
| `0x70009265e4` | module-name getter: returns this`+0xa56`, the "`CChallengeModuleSetupRegular`" name | C |
| `0x70009265f0` | vtable slot 1 delete stub: tails `f_70005b19d0` (free) for the `WaitFaceScans` module object | C |
| `0x70009265f4` | empty function, 5 lines: prologue and return only (slot 2 null hook) | I |
| `0x70009265f8` | module-name getter: returns this`+0xe12`, the "`CChallengeModuleWaitFaceScans`" name | C |
| `0x7000926604` | returns the constant 1 (slot 6 flag hook of the module vtable) | I |
| `0x700092660c` | returns the packed constant `0x493e0` (300000 ms, a 5-minute timeout) | I |
| `0x7000926618` | vtable slot 1 delete stub: tails `f_70005b19d0` (free) for the `UserSettings` module | C |
| `0x700092661c` | module-name getter: returns this`+0xe92`, the "`CChallengeModuleUserSettings`" name | C |
| `0x7000926628` | vtable slot 1 delete stub: tails `f_70005b19d0` (free) for the `AudioUnlockables` module | C |
| `0x700092662c` | module-name getter: returns this`+0xac2`, the "`CChallengeModuleAudioUnlockables`" name | C |
| `0x7000926638` | vtable slot 1 delete stub: tails `f_70005b19d0` (free) for the `DefaultOrFavoriteTeamSet` module | C |
| `0x700092663c` | empty function, 5 lines: prologue and return only (slot 2 null hook) | I |
| `0x7000926640` | module-name getter: returns this`+0xa89`, the "`CChallengeModuleDefaultOrFavoriteTeamSet`" name | C |
| `0x700092664c` | vtable slot 1 delete stub: tails `f_70005b19d0` (free) for the `SetupGameDB` module | C |
| `0x7000926650` | empty function, 5 lines: prologue and return only (slot 2 null hook) | I |
| `0x7000926654` | module-name getter: returns this`+0x4e8`, the "`CChallengeModuleSetupGameDB`" name | C |
| `0x7000926660` | vtable slot 1 delete stub: tails `f_70005b19d0` (free) for the Start module | C |
| `0x7000926664` | module-name getter: returns this`+0x9c2`, the "`CChallengeModuleStart`" name | C |
| `0x7000926670` | vtable slot 1 delete stub: tails `f_70005b19d0` (free) for the `StartCoop` module | C |
| `0x7000926674` | module-name getter: returns this`+0x5f7`, the "`CChallengeModuleStartCoop`" name | C |
| `0x7000926680` | vtable slot 1 delete stub: tails `f_70005b19d0` (free) for the `StartSharedSpace` module | C |
| `0x7000926684` | module-name getter: returns this`+0xef4`, the "`CChallengeModuleStartSharedSpace`" name | C |
| `0x7000926690` | vtable slot 1 delete stub: tails `f_70005b19d0` (free) for the `DownloadRoster` module | C |
| `0x7000926694` | empty function, 5 lines: prologue and return only (slot 2 null hook) | I |
| `0x7000926698` | module-name getter: returns this`+0xfdb`, the "`CChallengeModuleDownloadRoster`" name | C |
| `0x70009266a4` | vtable slot 1 delete stub: tails `f_70005b19d0` (free) for the `MaintanenceWarning` module | C |
| `0x70009266a8` | module-name getter: returns this`+0xeaf`, the "`CChallengeModuleMaintanenceWarning`" name | C |
| `0x70009266b4` | constructor: installs vtables at `+0x0` (`x8+0x410`) and `+0x48` (`x9+0x358`) and runs 5 virtual base con... | C |
| `0x7000926788` | slot 1 of the `SetupCasualCoop` vtable: reinstalls the `+0x0`/`+0x48` vtables, 5 virtual calls, then ta... | C |
| `0x7000926854` | module-name getter: returns this`+0xbf8`, the "`CChallengeModuleSetupCasualCoop`" name | C |
| `0x7000926860` | vtable slot 1 delete stub: tails `f_70005b19d0` (free) for the `RequestSharedSpace` module | C |
| `0x7000926864` | module-name getter: returns this`+0x979`, the "`CChallengeModuleRequestSharedSpace`" name | C |
| `0x7000926870` | vtable slot 1 delete stub: tails `f_70005b19d0` (free) for the `CrossPlayWarning` module | C |
| `0x7000926874` | module-name getter: returns this`+0x7a`, the "`CChallengeModuleCrossPlayWarning`" name | C |
| `0x7000926880` | vtable slot 1 delete stub: tails `f_70005b19d0` (free) for the `PartyMatchFinished` module | C |
| `0x7000926884` | module-name getter: returns this`+0x3ac`, the "`CChallengeModulePartyMatchFinished`" name | C |
| `0x7000926890` | vtable slot 1 delete stub: tails `f_70005b19d0` (free) for the `SetupPartyMatch` module | C |
| `0x7000926894` | module-name getter: returns this`+0xff9`, the "`CChallengeModuleSetupPartyMatch`" name | C |
| `0x70009268a0` | vtable slot 1 delete stub: tails `f_70005b19d0` (free) for the `SetupPlayNowRanked` module | C |
| `0x70009268a4` | module-name getter: returns this`+0xc18`, the "`CChallengeModuleSetupPlayNowRanked`" name | C |
| `0x70009268b0` | returns 0 (slot 0 of a 6-entry table, the zero hook) | I |
| `0x70009268b8` | returns the constant 1 (slot 2 flag hook of the same 6-entry table) | I |
| `0x70009268c0` | module-name getter: returns this`+0xc10`, the "`CChallengeModuleDiscoverMatch`" name | C |
| `0x70009268cc` | module-name getter: returns this`+0x3cf`, the "`CChallengeModuleDiscoverSoloMatch`" name | C |
| `0x70009268d8` | returns 0 (slot 12 of the 20-slot `DiscoverSoloMatch` table) | I |
| `0x70009268e0` | empty function, 5 lines: prologue and return only (slot 13 null hook) | I |
| `0x70009268e4` | empty function, 5 lines: prologue and return only (slot 14 null hook) | I |
| `0x70009268e8` | returns 0 (slot 15 of the 20-slot `DiscoverSoloMatch` table) | I |
| `0x70009268f0` | returns 0 (slot 18 of the 20-slot `DiscoverSoloMatch` table) | I |
| `0x70009268f8` | returns 0 (slot 19 of the 20-slot `DiscoverSoloMatch` table) | I |
| `0x7000926900` | module-name getter: returns this`+0x96c`, the "`CChallengeModuleJoinMatch`" name | C |
| `0x700092690c` | returns the constant `0x61a8` (25000 ms, a 25-second timeout) | I |
| `0x7000926914` | module-name getter: returns this`+0x9b`, the "`CChallengeModuleJoinSoloMatch`" name | C |
| `0x7000926920` | module-name getter: returns this`+0x986`, the "`CChallengeModuleInitStadium`" name | C |
| `0x700092692c` | returns the constant 1 (slot 6 flag hook of the `InitStadium` vtable) | I |
| `0x7000926934` | returns the packed constant `0x493e0` (300000 ms, a 5-minute timeout) | I |
| `0x7000926940` | vtable slot 1 delete stub: tails `f_70005b19d0` (free) for the `NegotiateSettings` module | C |
| `0x7000926944` | module-name getter: returns this`+0x8f6`, the "`CChallengeModuleNegotiateSettings`" name | C |
| `0x7000926950` | vtable slot 1 delete stub: tails `f_70005b19d0` (free) for the `FetchMissions` module | C |
| `0x7000926954` | module-name getter: returns this`+0x3f1`, the "`CChallengeModuleFetchMissions`" name | C |
| `0x7000926960` | vtable slot 1 delete stub: tails `f_70005b19d0` (free) for the `PlayType` module | C |
| `0x7000926964` | module-name getter: returns this`+0x637`, the "`CChallengeModulePlayType`" name | C |
| `0x7000926970` | destructor: writes vtable`+0xe80` into `+0x0`, then frees the `+0x28` pointer when bit 0 of the `+0x18` f... | I |
| `0x70009269c0` | destructor: vtable `+0x320`, frees the `+0x18` object | I |
| `0x7000926a1c` | module-name getter: returns this`+0x4a4`, the "`CChallengeModuleFetchUserSettings`" name | C |
| `0x7000926a28` | module-name getter: returns this`+0x504`, the "`CChallengeModuleSyncUp`" name | C |
| `0x7000926a34` | getter: returns the byte flag at this`+0x8` (`SyncUp` ready state) | I |
| `0x7000926a3c` | returns the packed constant `0x15f90` (90000 ms, a 90-second timeout) | I |
| `0x7000926a48` | returns 1 when the 32-bit float in `x1` is not equal to 1.0, else 0 (state check hook) | I |
| `0x7000926a54` | module-name getter: returns this`+0xbc2`, the "`CChallengeModuleDiscoverCoopMatch`" name | C |
| `0x7000926a60` | returns 0 (slot 6 of the `DiscoverCoopMatch` vtable, the null hook) | I |
| `0x7000926a68` | returns the constant 1 (slot 8 flag hook of the `DiscoverCoopMatch` vtable) | I |
| `0x7000926a70` | returns 1 when the 32-bit float in `x1` is not equal to 3.0, else 0 (sub-state check) | I |
| `0x7000926a7c` | module-name getter: returns this`+0x3f4`, the "`CChallengeModuleDiscoverSharedSpaceMatch`" name | C |
| `0x7000926a88` | module-name getter: returns this`+0xe30`, the "`CChallengeModulePartySync`" name | C |
| `0x7000926a94` | returns the constant `0x61a8` (25000 ms, a 25-second timeout) for the `PartySync` vtable | I |
| `0x7000926a9c` | destructor: writes vtable`+0x8c0` into `+0x0` and frees the `+0x30` object when bit 0 of the `+0x20` flag... | I |
| `0x7000926aec` | destructor at a second vtable: sets vtable`+0x1f8`, frees the `+0x30` child (`f_70015410b4`) and the ob... | I |
| `0x7000926b4c` | returns the constant 1 (slot 2 of a 3-slot table) | I |
| `0x7000926b54` | destructor wrapper: runs `f_7000926bc0` (vtable `+0x200`) then frees the `+0x18` member | C |
| `0x7000926b80` | returns the constant 6 (slot 2 of a 3-slot table) | I |
| `0x7000926b88` | destructor wrapper: runs `f_7000926bc0` then frees the `+0x18` member (second small vtable) | C |
| `0x7000926bb4` | returns the constant 7 (sub-mode id); one unreachable trap site after the return | I |
| `0x7000926bc0` | destructor: vtable `+0x200`, frees the `+0x2b8` vector | I |
| `0x7000926cd4` | destructor wrapper: runs `f_7000926bc0` then frees the `+0x18` member (third copy of the cleanup) | C |
| `0x7000926d00` | returns the constant 8 (sub-mode id of the last small table) | I |
| `0x7000926d08` | destructor-style slot: installs vtable`+0x358`, destroys the `+0x8` child through its virtual slot 1,... | I |
| `0x7000926d4c` | twin of `0x7000926d08`: installs vtable`+0x358`, virtual-destroys the `+0x8` child, then tails free | I |
| `0x7000926d90` | resizes a vector to `x1` entries using memset and reallocation | I |
| `0x7000926f10` | grows the vector for a half-size request using memset | I |
| `0x700092703c` | libstdc++ `std::vector` range-check path for the `+0x4c0` member: reports a length_error then tails f... | C |
| `0x7000927050` | libstdc++ `std::vector` length_error path for the `+0x4c0` member; builds the message then traps | C |
| `0x7000927070` | appends an element to the vector at `+0x0`, reallocating | I |
| `0x700092733c` | destroys the vector at `+0x8` then compares the ends | I |
| `0x7000927360` | virtual-call thunk: looks the target up in the contained object's vtable (`+0x8`/`+0x18`) and `rt_disp`... | I |
| `0x700092737c` | copy factory: allocates a `0x20`-byte node, sets vtable`+0x8d0` and copies the `+0x8` and `+0x10` payload | I |
| `0x70009273c0` | equality operator: compares the `+0x8` pointer and then the 16-byte key at `+0x10` | I |
| `0x7000927400` | vtable slot 1 delete stub: saves `x0` and tails into `f_7001541118` (operator delete) | I |
| `0x7000927424` | copy factory twin: allocates a `0x20`-byte node with vtable`+0x908` and copies the `+0x8`/`+0x10` payload | I |
| `0x7000927468` | virtual-call thunk with an extra bool argument: `x4` is masked to 1 and passed through the dispatch | I |
| `0x7000927488` | equality operator twin: compares the `+0x8` pointer and the 16-byte key at `+0x10` | I |
| `0x70009274c8` | vtable slot 1 delete stub: saves `x0` and tails into `f_7001541118` (operator delete) | I |
| `0x70009274ec` | virtual-call thunk: resolves the target from the `+0x8`/`+0x18` pair and `rt_dispatches` with `x1` | I |
| `0x7000927508` | copy factory: allocates a `0x20`-byte node with vtable`+0x940` and copies the `+0x8`/`+0x10` payload | I |
| `0x700092754c` | equality operator: compares the `+0x8` pointer then the `+0x10` 16-byte key, returns 0/1 | I |
| `0x700092758c` | vtable slot 1 delete stub: saves `x0` and tails into `f_7001541118` (operator delete) | I |
| `0x70009275b0` | copy factory: allocates a `0x20`-byte node with vtable`+0x978` and copies the `+0x8`/`+0x10` payload | I |
| `0x70009275f4` | virtual-call thunk with a bool argument: masks `x4` to 1 and dispatches through the `+0x8`/`+0x18` vtable | I |
| `0x7000927614` | equality operator: compares the `+0x8` pointer and `+0x10` key; three unreachable trap sites | I |
| `0x7000927660` | grows a vector for `x4` elements, rejects `x4` below 1 | I |
| `0x70009279f4` | vector destructor then begin/end compare | I |
| `0x7000927a18` | virtual-call thunk passing `x4`: resolves the callable from the `+0x8`/`+0x18` pair and `rt_dispatches` | I |
| `0x7000927a34` | copy factory: allocates a `0x20`-byte node with vtable`+0x9b0` and copies the `+0x8`/`+0x10` payload | I |
| `0x7000927a78` | equality operator: compares the `+0x8` pointer then the `+0x10` 16-byte key | I |
| `0x7000927ab8` | vtable slot 1 delete stub: saves `x0` and tails into `f_7001541118` (operator delete) | I |
| `0x7000927adc` | virtual-call thunk passing `x4` through the contained object's vtable slot | I |
| `0x7000927af8` | copy factory: allocates a `0x20`-byte node with vtable`+0x9e8` and copies the `+0x8`/`+0x10` payload | I |
| `0x7000927b3c` | equality operator: compares the `+0x8` pointer then the 16-byte key at `+0x10` | I |
| `0x7000927b7c` | vtable slot 1 delete stub: saves `x0` and tails into `f_7001541118` (operator delete) | I |
| `0x7000927ba0` | virtual-call thunk (slot 2): dispatches through the `+0x8`/`+0x18` pair and then restores `sp` and returns | I |
| `0x7000927bdc` | copy factory: allocates a `0x20`-byte node with vtable`+0xa20` and copies the `+0x8`/`+0x10` payload | I |
| `0x7000927c20` | equality operator: compares the `+0x8` pointer and the `+0x10` 16-byte key, returning 0/1 | I |
| `0x7000927c60` | vtable slot 1 delete stub: saves `x0` and tails into `f_7001541118` (operator delete) | I |
| `0x7000927c84` | virtual-call thunk passing `x4`: looks up the callable in the `+0x8`/`+0x18` pair and dispatches | I |
| `0x7000927ca0` | copy factory: allocates a `0x20`-byte node with vtable`+0xa58` and copies the `+0x8`/`+0x10` payload | I |
| `0x7000927ce4` | equality operator: compares the `+0x8` pointer and `+0x10` key; three unreachable trap sites | I |
| `0x7000927d30` | rebuilds the record array via the `f_70009230c4` clearer | I |
| `0x7000927fd0` | libstdc++ `std::vector` range-check path for the `+0x4c0` member: reports the length_error then tails... | C |
| `0x7000927fe4` | destroys the `+0x8` array with two `f_7001541118` calls | I |
| `0x7000928008` | virtual-call thunk passing `x1` through the contained object's vtable slot | I |
| `0x7000928024` | copy factory: allocates a `0x20`-byte node with vtable`+0xa90` and copies the `+0x8`/`+0x10` payload | I |
| `0x7000928068` | equality operator: compares the `+0x8` pointer then the 16-byte key at `+0x10` | I |
| `0x70009280a8` | vtable slot 1 delete stub: saves `x0` and tails into `f_7001541118` (operator delete) | I |
| `0x70009280cc` | copy factory: allocates a `0x20`-byte node with vtable`+0xac8` and copies the `+0x8`/`+0x10` payload | I |
| `0x7000928110` | key compare helper: copies the `+0x8` string key with strlen/memmove and then falls into the equali... | I |
| `0x7000928230` | equality operator comparing the `+0x8` keys | I |
| `0x7000928270` | vtable slot 1 delete stub: saves `x0` and tails into `f_7001541118` (operator delete) | I |
| `0x7000928294` | virtual-call thunk passing `x3` through the contained object's vtable slot | I |
| `0x70009282b0` | copy factory: allocates a `0x20`-byte node with vtable`+0xb00` and copies the `+0x8`/`+0x10` payload | I |
| `0x70009282f4` | equality operator: compares the `+0x8` pointer and the `+0x10` key; three unreachable trap sites | I |
| `0x7000928340` | appends a computed element count to the vector at `+0x0` | I |
| `0x70009284bc` | destructor: two `f_7001541118` then begin/end compare | I |
| `0x70009284e0` | virtual-call thunk passing `x3` through the contained object's vtable slot | I |
| `0x70009284fc` | copy factory: allocates a `0x20`-byte node with vtable`+0xb38` and copies the `+0x8`/`+0x10` payload | I |
| `0x7000928540` | equality operator: compares the `+0x8` pointer then the 16-byte key at `+0x10` | I |
| `0x7000928580` | constructs a `0x50`-byte pool entry with vtables `+0xfa8`/`+0x970` | I |
| `0x70009285b4` | sets vtable `+0xb70` then tails `f_70009285c8` | I |
| `0x70009285c8` | container algorithm: walks the object's `+0x10` list, makes 6 virtual calls and reduces through f_7... | I |
| `0x7000928784` | destructor wrapper: runs `f_70009285b4` (vtable `+0xb70`, then `f_70009285c8`) and frees the `+0x18` member | I |
| `0x70009287b0` | counts non-null pointers at `+0x10` and `+0x20` | I |
| `0x70009287e8` | challenge-list insert: logs "`CHALLENGESYSTEM: Adding %s to challenge list`" and builds and store... | C |
| `0x7000929064` | copies a `0x30`-byte challenge record from `x1` into the node | I |
| `0x7000929160` | calls `f_70009b8d60` and `f_70009f08f0` when non-null | I |
| `0x7000929198` | calls `f_70009b8d60` and `f_70009f09c0` when non-null | I |
| `0x70009291d0` | pooled message send: resolves the target via `f_70009d5320`, allocates through `f_70004b9754`, copies... | I |
| `0x7000929604` | getter: returns the pointer at this`+0x38` (the challenge list head, 64 callers) | I |
| `0x700092960c` | walks the `+0x10` list and sends via `f_7000aaef24` | I |
| `0x70009298ac` | finds the `+0x10` list entry whose `+0x38` key equals `x20`, sets its `+0x40` flag, then keeps walking th... | I |
| `0x7000929aa8` | sets `+0x41` then runs a long friend-info update | I |
| `0x7000929ac0` | challenge-options handler for the `ChallengeOptions`/`IconBar` UI: reads the `+0xd0` object's `+0x40` id... | I |
| `0x700092a030` | raid invite sender: resolves the manager, walks the `+0x2b8` list and sends the invites, finishing... | I |
| `0x700092a5f4` | passes this`+0x48` as the record to `f_700092a5fc`, the new-challenge handler | C |
| `0x700092a5fc` | handles a received challenge: logs "`CHALLENGESYSTEM: New Challenge Received [ID:%u] [NAME:%s]`",... | C |
| `0x700092ae20` | compares the `+0x8` cursor pair and appends via `f_700092bc8c` | I |
| `0x700092b004` | chat send: sets `+0x41` and sends message type 6 | C |
| `0x700092b05c` | sends the queued chat message, comparing `+0x10` and `+0x38` | C |
| `0x700092b17c` | chat send type 2: clears `+0x41` and sends via `+0x38` | C |
| `0x700092b1c0` | host-ready check: resolves the `+0x10` session's `+0x120` state and compares it against the constant... | I |
| `0x700092b3fc` | chat send type 3 with the argument from `+0x38` | C |
| `0x700092b498` | replaces the `+0x38` chat object, releasing the old one | I |
| `0x700092b580` | tests the `+0x10`/`+0x38` pair before a long state update | I |
| `0x700092b61c` | getter: returns the byte flag at this`+0x41` (read by `f_7000933a78`) | I |
| `0x700092b624` | sets the MLBNet player and opponent ids: logs "`CHALLENGESYSTEM: MLBNET SET MYID[%d] OPPID[%d]`"... | C |
| `0x700092ba60` | builds the game-boot invite record: allocates via `f_7001541064` and fills it through `f_700092e1cc`,... | I |
| `0x700092bc30` | chat send type 1 through the `+0x38` object | C |
| `0x700092bc8c` | assigns the string argument using memset and memmove | I |
| `0x700092be1c` | string destructor then begin/end compare | I |
| `0x700092be40` | virtual-call thunk passing `x2` through the contained object's vtable slot | I |
| `0x700092be5c` | copy factory: allocates a `0x20`-byte node with vtable`+0xb98` and copies the `+0x8`/`+0x10` payload | I |
| `0x700092bea0` | equality operator: compares the `+0x8` pointer then the 16-byte key at `+0x10` | I |
| `0x700092bee0` | clears a chat entry (vtable `+0x500`) and rebuilds it | I |
| `0x700092c010` | destructor: vtable `+0x500`, frees when `+0x108` bit set | I |
| `0x700092c12c` | destructor wrapper: runs `f_700092c010` (vtable `+0x500`) then frees the `+0x18` member | C |
| `0x700092c158` | fills the record at `+0x58` from the message | I |
| `0x700092c268` | maps the invite type byte at `+0x26` (0..13) to a 4-byte kind tag by jump table; default writes 0x6... | C |
| `0x700092c450` | copies the 22-byte invite label for the `+0x26` type (5..13) by jump table: "`League Invite`", "... | C |
| `0x700092c5c0` | builds the invite body sentence from the `+0x26` type: "`would like to play a co-op game with you.`... | C |
| `0x700092cb20` | copies a two-word header and reads the `+0x10` flag | I |
| `0x700092cc38` | copies a `0x20`-byte record then tails `f_700153b110` | I |
| `0x700092cc4c` | tail thunk into `f_700153b110` (the message send path), used by the two challenge-record senders | I |
| `0x700092cc50` | reads a length-prefixed record and consumes it via `f_700092cde8` | I |
| `0x700092cde8` | advances the `+0xc` read cursor by a bounded byte count | I |
| `0x700092ce50` | decodes an SSO string length and advances the `+0xc` cursor | I |
| `0x700092d070` | reads the blob length at `+0x8` and copies it via `f_700092d318` | I |
| `0x700092d318` | copies a fixed blob out, resetting the `+0x0` destination | I |
| `0x700092d3d4` | compares `0x10` bytes of two buffers via `f_700153520c` | I |
| `0x700092d428` | builds a message record and sends via `f_700153b110` | I |
| `0x700092d638` | reads a record, clears `+0x26`, sets up `f_700153ac00` | I |
| `0x700092d7c0` | fills the play-now matchmaking option set (`options[hitting_difficulty]` ...... | C |
| `0x700092e0b8` | tail thunk into `f_700153ac00` with this`+0x40` and this`+0x58` (the "XBLWEB" service helper) | C |
| `0x700092e0c8` | assigns two strings at `+0xd8` and `+0xf0` | I |
| `0x700092e110` | copies option strings at `+0xd8` and `+0xf0` | I |
| `0x700092e160` | returns 0 (slot 2 zero hook of the 9-slot record vtable) | I |
| `0x700092e168` | returns 0 (slot 3 zero hook of the record vtable) | I |
| `0x700092e170` | empty function, 5 lines: prologue and return only (slot 8 null hook) | I |
| `0x700092e174` | recursively frees a two-child tree of strings | I |
| `0x700092e1cc` | constructs the `+0x130` subentry with vtable `+0xc28` | I |
| `0x700092e230` | slot 0 deleting destructor: tails `f_700092c010` (vtable `+0x500` destructor) | C |
| `0x700092e234` | destructor wrapper: calls `f_700092e230` (which tails `f_700092c010`) and frees the `+0x18` member | C |
| `0x700092e260` | copies game-room option fields from `+0x130` through `+0x208` | I |
| `0x700092e410` | indexed getter for the `0x18`-entry option array at `+0x130` | I |
| `0x700092e42c` | indexed setter for the option array at `+0x130` | I |
| `0x700092e440` | indexed getter for the option array at `+0x194` | I |
| `0x700092e45c` | indexed setter for the option array at `+0x194` | I |
| `0x700092e470` | formats one game-option row: composes the label from "`Game Tips`", "`Tutorial Tips`", "... | C |
| `0x700092ee30` | reads a `game_option` record and resolves its `display_name`/`value` pair for the Presentation Mo... | C |
| `0x700092f180` | converts an option's enum/int value: warns "`We have a Option that's not an Enum or Int`" and gua... | C |
| `0x700092f250` | deserialises one record via `f_700092cc50`, checks the remaining length and writes the consumed siz... | I |
| `0x700092f490` | deserialises the blob record via `f_700092d070` and stores the consumed byte count at `+0xc` | I |
| `0x700092f7a0` | deserialises a record via `f_700092d428` and stores the consumed size at `+0xc` | I |
| `0x700092f9e0` | deserialises a record via `f_700092d638` and stores the consumed size at `+0xc` | I |
| `0x700092fce8` | returns the constant 1 (slot 2 flag hook of the 9-slot record vtable) | I |
| `0x700092fcf0` | builds the `+0x130` block with vtable `+0x510`, clears `+0x14c` | I |
| `0x700092fd3c` | sets vtable `+0xc80` then tails `f_700092c010` | I |
| `0x700092fd50` | destructor wrapper: runs `f_700092fd3c` (vtable `+0xc80`, then `f_700092c010`) and frees the `+0x18` member | C |
| `0x700092fd7c` | reads a record via `f_700092cc50` then `f_70015351a4` with `0x10` bytes into this`+0x138` (the opponent key) | I |
| `0x700092fe24` | reads a 4-byte field and advances the `+0xc` cursor | I |
| `0x700092fe84` | deserialises the blob record (`f_700092d070`) then decodes a `0x10`-byte field via `f_700153520c` and f... | I |
| `0x700092ffac` | parses the next length-prefixed block from the `+0x0` buffer | I |
| `0x7000930028` | reads the record via `f_700092d428`, copies a `0x10`-byte field and finishes with `f_700092fe24` | I |
| `0x7000930198` | reads the record via `f_700092d638`, then applies `f_700092d3d4` and `f_700092ffac`, storing the size a... | I |
| `0x7000930444` | builds the ranked game's key/value payload: `league_id`, `is_ranked` `true`/`false`,... | C |
| `0x7000930eec` | returns the fixed sub-mode id 2 | I |
| `0x7000930f00` | counts the entries at `+0x0` and appends via `f_700093107c` | I |
| `0x700093107c` | builds the `+0x130` block with vtable `+0x4f8`, clears `+0x148` | I |
| `0x70009310d4` | destructor: vtable `+0x4f8`, releases the `+0x198` subobject | I |
| `0x700093117c` | destructor wrapper: runs `f_70009310d4` (vtable `+0x4f8`, releases `+0x198`) and frees the `+0x18` member | C |
| `0x70009311a8` | builds the "`raid_`" key from this`+0x130` and copies the 16-byte id at `x1+0x8` into `+0x138` | C |
| `0x7000931274` | reads a raid record via `f_700092cc50`, copies `0x10` bytes, then finishes the parse in `f_700092ce50` | I |
| `0x7000931320` | blob-record parse: `f_700092d070` then a `0x10`-byte decode (`f_700153520c`, `f_7001538770`) handed to f_... | I |
| `0x7000931470` | returns the constant 3 (slot 2 sub-mode id of the raid record vtable) | I |
| `0x7000931478` | copies an SSO string with memmove then calls `f_70004aa4d8` | I |
| `0x70009315b0` | initializes object: zeroes `+0x0`/`+0x8`, stores `0x2002` at `+0x10` | I |
| `0x70009316c0` | compares vector ends at `+0x78`, then calls `f_70009b7c94` and `f_7000a5aa90` | I |
| `0x70009318a0` | compares `+0x78` pair and stores `0x20` word at `x8` | I |
| `0x7000931954` | stores `x1` at `+0x0`, 1 at `+0x8`, clears `+0x90` | I |
| `0x7000931a3c` | reads byte `+0x1f8`, strlen, tails `f_7000931bf0` | I |
| `0x7000931b34` | setter: stores 5 into the 32-bit state field at this`+0x8` (7 callers) | I |
| `0x7000931b40` | when state `+0x8` equals 2, dispatches vtable `+0x40` | I |
| `0x7000931b78` | state `+0x8` == 2 guard; reads `+0x78` span and `+0x90` | I |
| `0x7000931bf0` | checks `+0x78` vector, stores `0x20`, calls `f_70008f3b58` | I |
| `0x7000931d34` | selects pointer by bit `+0x40`, copies via `f_70000e3b50` | I |
| `0x7000931db0` | CChallengeSystem::`DoProcessState` worker: times out, errors or advances to the next challenge module | C |
| `0x700093202c` | constructs copy of string `x1`, stores length at `+0x8` | I |
| `0x7000932098` | state-machine step: switches on the 32-bit state at `+0x8` (1..6 jump table) and advances or calls... | I |
| `0x70009321b0` | checks vector `+0x80`, calls `f_7000932354` then `f_70009322c0` | I |
| `0x70009322c0` | compares `+0x78` pair; calls `f_700000e650` with `x0+0x4c0` | I |
| `0x7000932354` | libstdc++ `std::vector` range-check path for the `+0x4c0` member: reports the length_error then tails... | C |
| `0x7000932368` | vtable slot 1: calls `f_7001541118`, compares `+0x8` and `+0x18` | I |
| `0x700093238c` | virtual-call thunk passing `x1` through the contained object's vtable slot | I |
| `0x70009323a8` | copy factory: allocates a `0x20`-byte node with vtable`+0xd30` and copies the `+0x8`/`+0x10` payload | I |
| `0x70009323ec` | equality operator: compares the `+0x8` pointer then the 16-byte key at `+0x10` | I |
| `0x700093242c` | vtable slot 2: operator new, calls `f_70009321b0` and `f_700091d3e0` | I |
| `0x7000932738` | allocates after `f_70009d5320` check, calls `f_7000933374` | I |
| `0x7000932968` | league team-setup step: takes the manager's `+0x350` object, calls `f_700076cb60` with its `+0x10` fiel... | C |
| `0x70009329bc` | league clear step: checks the manager's `+0x290` then resets the league data through `f_70009373a8` a... | C |
| `0x7000932a3c` | returns the constant 1 (slot 3 flag hook of the `LeagueClear` vtable) | I |
| `0x7000932a44` | constructor: sets the vtable at `+0x0` (base table `+0xd68` plus `0x10`) and clears the pointer at `+0x8` | I |
| `0x7000932a58` | publishes the `league.game_details` challenge message: gets the packet object and writes its fixe... | C |
| `0x7000932b30` | fills the league game key set (`league_id`, `mlb_team_id_home`/away, `total_games`) to set the mo... | C |
| `0x7000932e64` | runs the league game_details service: validates the plugin (`f_7000a12970`) and returns the service... | I |
| `0x7000932f74` | initializes object: pointer at `+0x0`, flags `+0x10`/`+0x11` | I |
| `0x7000932f94` | publishes the `league.team_view` challenge message with a `0x20`-byte fixed field | C |
| `0x7000933060` | builds the league team/player key set: `league_id`, `mlb_team_id`, `league_team`, `player_id` | C |
| `0x70009331c4` | runs the league team_view service, checking the `+0x8` handle and reporting failures through f_7000... | I |
| `0x7000933374` | constructor: sets the vtable at `+0x0` (base table `+0xe48` plus `0x10`) and clears the pointer at `+0x8` | I |
| `0x7000933388` | builds the `league.sliders_view` request object and stores it at `+0x18` of the module at `x20` | C |
| `0x7000933460` | fills a league slider payload: `league_id` plus `league_slider`/`data` JSON keys into the request | C |
| `0x70009335c8` | slot-3 availability query: reads the state word at `+0x24`, tests it against 4, returns 0 | I |
| `0x7000933674` | setup-game query: compares the league state at `+0x6c0` with 2 and returns 2 | C |
| `0x70009337a4` | deleting destructor: tail-calls free on the object | C |
| `0x70009337a8` | returns `x0 + 0x9dc`, the name-string slot for `CChallengeModuleSetupLeague` | C |
| `0x70009337b4` | deleting destructor, tail free (CChallengeModuleSetupLeagueAI vtable slot 1) | C |
| `0x70009337b8` | returns `x0 + 0x104`, the name slot for `CChallengeModuleSetupLeagueAI` | C |
| `0x70009337c4` | deleting destructor, tail free (CChallengeModuleLeagueTeamSetup vtable slot 1) | C |
| `0x70009337c8` | empty function, 5 lines: no operations at all, vtable slot 2 left as a stub | I |
| `0x70009337cc` | returns `x0 + 0x9b3`, the name slot for `CChallengeModuleLeagueTeamSetup` | C |
| `0x70009337d8` | deleting destructor, tail free (CChallengeModuleLeagueClear vtable slot 1) | C |
| `0x70009337dc` | returns `x0 + 0xb71`, the name slot for `CChallengeModuleLeagueClear` | C |
| `0x70009337e8` | deleting destructor, tail free (CChallengeModuleLeagueSetupGameDB vtable slot 1) | C |
| `0x70009337ec` | empty function, 5 lines: no operations, slot 2 of the setup-game vtable | I |
| `0x70009337f0` | returns `x0 + 0x9fa`, the name slot for `CChallengeModuleLeagueSetupGameDB` | C |
| `0x70009337fc` | deleting destructor, tail free (CChallengeModuleLeagueGameDetails slot 1) | C |
| `0x7000933800` | returns `x0 + 0x43b`, the name slot for `CChallengeModuleLeagueGameDetails` | C |
| `0x700093380c` | deleting destructor, tail free (CChallengeModuleLeagueTeam vtable slot 1) | C |
| `0x7000933810` | returns `x0 + 0x117`, the name slot for `CChallengeModuleLeagueTeam` | C |
| `0x700093381c` | deleting destructor, tail free (CChallengeModuleLeagueSlider vtable slot 1) | C |
| `0x7000933820` | returns `x0 + 0x9f8`, the name slot for `CChallengeModuleLeagueSlider` | C |
| `0x700093382c` | vtable slot 1 teardown: calls `f_7001541118` and returns (first iterator-pair class) | I |
| `0x7000933850` | virtual-call thunk: resolves the callee from `+0x8`/`+0x18` and dispatches in place | I |
| `0x700093386c` | begin() factory: allocates `0x20` bytes and fills them with `x8+0xf8` plus the word at `+0x8` | I |
| `0x70009338b0` | iterator equality: compares the `+0x8` pointer, then the `+0x10` pair, returns 0 or 1 | I |
| `0x70009338f0` | vtable slot 1 teardown for the second iterator class (`0x7002198130`) | I |
| `0x7000933914` | virtual-call thunk for class `0x7002198130`: `+0x8`/`+0x18` vtable resolution | I |
| `0x7000933930` | begin() factory for class `0x7002198130`: `0x20`-byte node holding `x8+0x130` | I |
| `0x7000933974` | iterator equality for class `0x7002198130`: pointer at `+0x8` and pair at `+0x10` | I |
| `0x70009339b4` | vtable slot 1 teardown for the third iterator class (`0x7002198168`) | I |
| `0x70009339d8` | virtual-call thunk for class `0x7002198168` | I |
| `0x70009339f4` | begin() factory for class `0x7002198168`: node holds `x8+0x168` and the `+0x8` word | I |
| `0x7000933a38` | iterator equality for class `0x7002198168`: `+0x8` pointer then the `+0x10` pair | I |
| `0x7000933a78` | calls `f_700092b61c` on the global module at `+0x350` and returns its low bit: wait-for-invite flag | I |
| `0x7000933a98` | deleting destructor, tail free (CChallengeModuleWaitForInvite vtable slot 1) | C |
| `0x7000933a9c` | empty function, 5 lines: no operations, slot 2 of the wait-for-invite vtable | I |
| `0x7000933aa0` | returns `x0 + 0xc2e`, the name slot for `CChallengeModuleWaitForInvite` | C |
| `0x7000933aac` | returns the constant 1 (vtable slot 6) | I |
| `0x7000933ab4` | returns the constant `0x7530` (30000), a timeout in slot 7 | I |
| `0x7000933abc` | returns the constant 1 (vtable slot 8) | I |
| `0x7000933ac4` | empty function, 5 lines: no operations, vtable slot 10 of the `VsCpuArena` class | I |
| `0x7000933ac8` | slot 11: loads the pointer at `+0x408` and tail-calls `f_70015246ac` on it | I |
| `0x7000933ad8` | setter: stores the sub-object pointer `x8+0x210` at `x0` with a null second word; 2 callers | I |
| `0x7000933aec` | builds the `league.settings_view` object: a `0x28`-byte value on the stack, stored at `x20+0x18` | C |
| `0x7000933bbc` | assembles the `league_settings`/`game_settings` request: `league_id`, `setting`, `name`,... | C |
| `0x7000933cdc` | logs whether the league game is ranked, choosing the `RANKED` or NOT `RANKED` message | C |
| `0x7000933dd0` | applies league `setting` entries by `name`: `innings`, `batting_difficulty`,... | C |
| `0x70009342d4` | deleting destructor, tail free (CLeagueOptionsModule vtable slot 1) | C |
| `0x70009342d8` | returns `x0 + 0xf46`, the name slot for `CLeagueOptionsModule` | C |
| `0x70009342e4` | vtable slot 1 teardown for class `0x7002198280`: calls `f_7001541118` | I |
| `0x7000934308` | virtual-call thunk for class `0x7002198280`: resolves `+0x8`/`+0x18` and dispatches | I |
| `0x7000934324` | begin() factory for class `0x7002198280`: `0x20`-byte node holding `x8+0x280` | I |
| `0x7000934368` | iterator equality for class `0x7002198280`: `+0x8` pointer and `+0x10` pair | I |
| `0x70009343a8` | setter: stores the pointer `x8+0x2b8` into `x0`'s first field; 4 callers (module inits) | I |
| `0x70009343bc` | empty function, 5 lines: base-class destructor body, called only by the virtual destructor at 0x7... | I |
| `0x70009343c0` | virtual destructor: calls `f_70009343bc` then free | C |
| `0x70009343f0` | applies one exhibition game-room setting option and logs its type index; 129 lines | C |
| `0x7000934580` | masks `x1` to 16 bits, calls `f_7001833990`, `f_7001868a48` | I |
| `0x70009346a8` | empty function, 5 lines: no operations, slot 2 of the exhibition options vtable | I |
| `0x70009346ac` | applies the setting option: returns 1 on success, else logs via `f_700093202c` on `+0x2b8` and returns 2 | I |
| `0x70009346e4` | returns `x0 + 0xb9b`, the name slot for `CExhibitionOptionsModule` | C |
| `0x70009346f0` | sets int array element at `+0x8` when `x1` <= 4 | I |
| `0x7000934704` | reads int array element at `+0x8` for `x1` <= 4 | I |
| `0x7000934720` | sets int array element at `+0x1c` when `x1` <= 6 | I |
| `0x7000934734` | reads array element `+0x1c` then stores `x1` at `+0x38` | I |
| `0x7000934750` | sets the `+0x38` rotation field from `x1` (pitcher rotation slot) | C |
| `0x7000934758` | getter: returns the `+0x38` field, read by the NUM `STARTERS`/`CLOSERS`/`RELIEVERS` report | C |
| `0x7000934760` | sets array element `+0x3c` (`x1` <= 4) and returns it | I |
| `0x7000934774` | indexed getter: returns the 32-bit element at `+0x3c` + 4*`x1` | I |
| `0x7000934780` | sets int array element at `+0x50` when `x1` <= 6 | I |
| `0x7000934794` | reads array element `+0x50` then stores `x1` at `+0x6c` | I |
| `0x70009347b0` | sets the `+0x6c` roster-count field from `x1` (local/opponent team setup) | I |
| `0x70009347b8` | getter: returns the `+0x6c` roster-count field | I |
| `0x70009347c0` | cursor read: consumes 4 bytes at `+0xc`, returns 1 | I |
| `0x7000934a00` | parses count from cursor `+0x8`/`+0xc` and advances it | I |
| `0x7000934e68` | fills `+0x48`..`+0x68` with `0xff000000ff`, `+0x9c` byte pattern | I |
| `0x7000934ec4` | advances cursor by `0x15` then tails `f_70009347c0` | I |
| `0x70009350a0` | reads cursor `+0xc`, calls `f_7000934a00` parser | I |
| `0x700093524c` | vtable slot 2: operator new(8), calls `f_7000935758`, tails `f_70009321b0` | I |
| `0x70009352d8` | vtable slot 2: operator new(8) at `+0x2b8`, tails `f_70009321b0` | I |
| `0x7000935364` | vtable slot 2: allocates 8 bytes, calls `f_7000935758`, `f_70009321b0` | I |
| `0x70009353f0` | vtable slot 2: allocates 8 bytes then tails `f_70009321b0` | I |
| `0x700093547c` | vtable slot 2: builds 8-byte node, calls `f_7000935758`, `f_70009321b0` | I |
| `0x7000935508` | vtable slot 2: allocates 8 bytes, calls `f_7000935758`, tails `f_70009321b0` | I |
| `0x70009355a0` | vtable slot 2: allocates node at `+0x2b8`, calls `f_7000935758` | I |
| `0x7000935638` | vtable slot 2: allocates 8 bytes then calls `f_7000935aec` | I |
| `0x70009356c8` | vtable slot 2: allocates 8 bytes then calls `f_7000935ee0` | I |
| `0x7000935758` | stores args at `+0x10`/`+0x14`/`+0x18`, calls `f_70009062fc` | I |
| `0x70009357d4` | fills two pointers from globals, tails `f_7001539c80` | I |
| `0x7000935820` | this-pointer adjustor: `x0` -= 8, then tail-calls `f_70009357d4` | I |
| `0x7000935828` | slot 1 constructor tail: runs `f_70009357d4`, writes `x19` to the `+0x18` stack slot, calls `f_7001541118` | I |
| `0x7000935854` | same constructor tail on the second vtable (`0x70021983a8`), with `x19` = `x0` - 8 | I |
| `0x7000935884` | match-state hook: reads `+0xa0` of the session and byte `+0x10`, tail-calls `f_7000949a1c` unless state 3 | I |
| `0x70009358dc` | returns the `Head2Head_MatchFailed` label at `+0x3d5` and hands it to the focus setter `f_7000a8e3ec` | C |
| `0x70009358e8` | head-to-head result callback: resolves the match and calls the `DiamondDynasty` focus path with Mat... | C |
| `0x7000935980` | logs "`Async matchmaking completed with match %s - %s`" and stores the match state byte at `+0x19` | C |
| `0x7000935a84` | adjustor: `x0` -= 8, then tail-calls the async-matchmaking log routine `0x7000935980` | I |
| `0x7000935a8c` | formats an "`Async match progress update (%d, %d) - %s`" line from bytes `+0x20`/`+0x21`, log type 0xc | C |
| `0x7000935abc` | same progress-update log formatter (log type 0xc) on the second vtable, slot 3 of `0x70021983a8` | C |
| `0x7000935aec` | stores global `+0xfe8` pointer at `+0x8`, calls `f_700094b660` | I |
| `0x7000935b5c` | stores `+0xfe8` globals, calls `f_700094b7a0`, tails `f_7000935cac` | I |
| `0x7000935bac` | adjustor: `x0` -= 8, tail-call `f_7000935b5c` (first vtable of the join pair) | I |
| `0x7000935bb4` | slot 1 constructor tail for the join-async class: `f_7000935b5c`, store `x19`, `f_7001541118` | I |
| `0x7000935be0` | same constructor tail on the second join vtable (`0x7002198450`) with `x19` = `x0` - 8 | I |
| `0x7000935c10` | tests whether the join request's `+0x10` descriptor matches the session at `+0xa8` | I |
| `0x7000935c50` | returns the join sub-state code: reads the node at `+0xc8` and falls back to `LD32[x19+0x28]` | I |
| `0x7000935cac` | joins an async match: sets `+0x28` = 2 and logs "`Joining async match %s session %s`" or the failur... | C |
| `0x7000935ecc` | adjustor with 3 trap sites: `x0` -= 8, tail-call the join routine `0x7000935cac` | I |
| `0x7000935ee0` | logs 'Joining solo game session' and builds join request | C |
| `0x7000936054` | starts a solo game session and logs "`Joining solo game session %s`" | C |
| `0x700093618c` | returns the solo-join state (`LD32[x19+0x158]`) after the `+0xc8` sub-state test | I |
| `0x70009361e8` | deleting destructor, tail free (CChallengeModuleSetupAsyncMatch vtable slot 1) | C |
| `0x70009361ec` | returns `x0 + 0xc3e`, the name slot for `CChallengeModuleSetupAsyncMatch` | C |
| `0x70009361f8` | deleting destructor, tail free (CChallengeModuleSetupAsyncOnboardingMatch slot 1) | C |
| `0x70009361fc` | returns `x0 + 0x57a`, the name slot for `CChallengeModuleSetupAsyncOnboardingMatch` | C |
| `0x7000936208` | deleting destructor, tail free (`SetupAsyncOnboardingCardgameMatch` slot 1) | C |
| `0x700093620c` | returns `x0 + 0x69c`, the name slot for `CChallengeModuleSetupAsyncOnboardingCardgameMatch` | C |
| `0x7000936218` | deleting destructor, tail free (CChallengeModuleSetupAsyncUnrankedMatch slot 1) | C |
| `0x700093621c` | returns `x0 + 0x84b`, the name slot for `CChallengeModuleSetupAsyncUnrankedMatch` | C |
| `0x7000936228` | deleting destructor, tail free (`SetupAsyncRankedCardgameMatch` slot 1) | C |
| `0x700093622c` | returns `x0 + 0x5a4`, the name slot for `CChallengeModuleSetupAsyncRankedCardgameMatch` | C |
| `0x7000936238` | deleting destructor, tail free (`SetupAsyncUnrankedCardgameMatch` slot 1) | C |
| `0x700093623c` | returns `x0 + 0xadf`, the name slot for `CChallengeModuleSetupAsyncUnrankedCardgameMatch` | C |
| `0x7000936248` | deleting destructor, tail free (CChallengeModuleSetupAsyncDebugMatch slot 1) | C |
| `0x700093624c` | returns `x0 + 0xe4`, the name slot for `CChallengeModuleSetupAsyncDebugMatch` | C |
| `0x7000936258` | setter: stores the pointer `x8+0x808` into `x0`'s first field (setup-async-join init) | I |
| `0x700093626c` | deleting destructor, tail free (CChallengeModuleSetupAsyncJoin vtable slot 1) | C |
| `0x7000936270` | returns `x0 + 0xc4c`, the name slot for `CChallengeModuleSetupAsyncJoin` | C |
| `0x700093627c` | two-pointer init: stores `[x8+0x10]+0x10` and `[x9+0x8a8]+0x10`, then frees the `+0x140` object via f_7... | I |
| `0x70009362e0` | virtual destructor: calls `f_70008f5de8` then free | C |
| `0x700093634c` | returns `x0 + 0xb0f`, the name slot for `CChallengeModuleSetupSoloGameJoin` | C |
| `0x7000936358` | returns `x0 + 0x873`, the name slot for `CChallengeModuleDiscoverAsyncMatch` | C |
| `0x7000936364` | returns `0x93e0` with bit `0x40000` set (`0x493e0`): slot 7 constant, a large timeout | I |
| `0x7000936370` | returns `x0 + 0x64f`, the name slot for `CChallengeModuleJoinAsyncMatch` | C |
| `0x700093637c` | empty function, 5 lines: no operations, slot 2 of the join-async vtable | I |
| `0x7000936380` | empty function, 5 lines: no operations, slot 3 of the join-async vtable | I |
| `0x7000936384` | two-pointer init: stores `[x8+0xff0]+0x10` and `[x9+0x8a8]+0x10`, then frees `+0x140` (`JoinSoloGame` class) | I |
| `0x70009363e8` | virtual destructor: clears `+0xff0` pointer, frees object | C |
| `0x7000936454` | returns `x0 + 0x59`, the name slot for `CChallengeModuleJoinSoloGame` | C |
| `0x7000936460` | tail-calls the roster team-name UI filler `0x7000936470` (`RSTICK_TEAM_NAME`) | C |
| `0x7000936470` | fills a roster row: team name at `+0xc5e` plus `RSTICK_TEAM_LOGO`, `MUGSHOT` and `PLAYER_MODEL` poi... | C |
| `0x70009365a4` | checks `x2`, calls free-agent round helper `f_70008ec97c` | C |
| `0x7000936644` | builds a `league_player_id` lookup from the `+0x740` player id and the appearance_names map | C |
| `0x70009366ac` | logs "`Exiting League Office and resetting ID`", clears the league id at `+0x690` and resets the le... | C |
| `0x70009366f4` | returns low bit of `f_70008ed2d8` result | I |
| `0x7000936710` | tests whether counter at `+0x6c8` plus one is zero | I |
| `0x7000936730` | checks `+0x690` equals 5, branches to reset, returns 2 | I |
| `0x70009367e4` | loads `stats.bin` via `f_70009a34ac` then runs league reset | C |
| `0x7000936820` | iterates players, builds '`%s%d/player.xml`' paths | C |
| `0x7000936bb0` | clears fields `+0x98`..`+0xa0` and tails `f_7000ab3610` | I |
| `0x7000936bec` | destructor: clears the child at `+0x98` through its vtable, zeroes `+0xa0` and tail-calls `f_7000ab3610` | I |
| `0x7000936c4c` | virtual destructor: calls `f_7000936bec` then free | C |
| `0x7000936c70` | starts the league mug download pass over the player list and trims it when it grows too large | C |
| `0x7000936f70` | drops the last player id from the mug download list when it overflows, keyed on `+0x740` | C |
| `0x7000937100` | same overflow trim for the coach mug list, keyed on `+0x790` | C |
| `0x7000937290` | switches the online mode to 2 and logs the switch through `f_70008e42f0` | C |
| `0x7000937338` | walks the `+0x98` child list and switches each node's online mode, logging each change | C |
| `0x70009373a8` | mode query (23 callers): returns the "`Leagues`" label at `+0x3ad` when `f_7001824b74`(`0x13`) & `0xff` e... | C |
| `0x7000937410` | walks list at `+0x6c0`, calls `f_700185c600` and `f_700181ab84` | I |
| `0x70009376d4` | argument shuffle: moves `x1` into `x0` and tail-calls `f_700072fb0c` | I |
| `0x70009376e0` | reads a league player's `position`, `sec_positions`, `is_oop`, `throw_hand` and... | C |
| `0x7000937d90` | builds league invite records from the `league_invites` JSON: sender and commissioner platform ids | C |
| `0x7000938434` | compares range `+0x8`, memmoves, builds 'Leagues' string | C |
| `0x7000938504` | returns the "`Leagues`" label pointer at `+0x3ad` (slot 4 of the mode class) | C |
| `0x7000938510` | slot 10: pairs the pointer `[x10+0x718]+0x10` with the word at [`+0x9d8`] into the output at `x8` | I |
| `0x7000938534` | deleting destructor for the basic_string-like class: tail-calls free | C |
| `0x7000938538` | string append at a position: capacity check at `+0x18`, then strlen and memmove into the buffer | C |
| `0x7000938780` | second half of the string copy: strlen/memmove plus the `+0x18` length update; called from `0x700093`... | C |
| `0x70009388e0` | getter: returns the string length field at `+0x18` | I |
| `0x70009388e8` | returns the constant 2 (slot 5 of the string class) | I |
| `0x70009388f0` | vtable slot 1 teardown for the third iterator class (`0x7002198a48`): calls `f_7001541118` | I |
| `0x7000938914` | virtual-call thunk for class `0x7002198a48`: resolves `+0x8`/`+0x18` and dispatches | I |
| `0x7000938930` | begin() factory for class `0x7002198a48`: `0x20`-byte node holding `x8+0xa48` | I |
| `0x7000938974` | iterator equality for class `0x7002198a48`: `+0x8` pointer and `+0x10` pair | I |
| `0x70009389b4` | deleting destructor for the `0x7002198a80` container class: tail free | C |
| `0x70009389b8` | bounds-checked access: compares index `x3` with the `+0x18` size, then tail-calls `f_700089b3c0` | I |
| `0x7000938a44` | dispatches through the target object's `+0xc0` handler after the `+0x18` bounds check | I |
| `0x7000938a94` | getter: returns the size field at `+0x18` | I |
| `0x7000938a9c` | returns the constant 1 (slot 5 of the `0x7002198a80` class) | I |
| `0x7000938aa4` | destructor: releases the element store with `f_700088feb8`, then tail-calls `f_70008b8530` | I |
| `0x7000938ac8` | thunk for the `0x7002198ac0` class: resolves the callee from `+0x10`/`+0x20` and dispatches | I |
| `0x7000938ae4` | deleting destructor for the `0x7002198ae8` container class: tail free | C |
| `0x7000938ae8` | insert: takes the value from the source's `+0xc0` field and tail-calls the insert helper `f_700089ae80` | I |
| `0x7000938b50` | element access at `+0x10` + 16*`x3`, calling `f_700089b160` with the [`+0x9f0`] map | I |
| `0x7000938ba0` | getter: returns the size field at `+0x18` | I |
| `0x7000938ba8` | returns the constant 3 (slot 5 of the `0x7002198ae8` class) | I |
| `0x7000938bb0` | tail-calls the shared base teardown helper `f_70008b8530` | I |
| `0x7000938bb4` | virtual-call thunk on the 4-slot vtable: resolves through `+0x8`/`+0x18` into `x1` | I |
| `0x7000938bd0` | equality test with the operands swapped: `LD64[x1+0x8]` against `LD64[x0+0x8]`, then the `+0x10` pair | I |
| `0x7000938c10` | rebuilds map with memmove, tails `f_700153865c` | I |
| `0x7000938ec8` | initialises a session object: zeroes `+0x40` and builds two fields from `+0xb08` and `+0x348` | I |
| `0x7000939010` | locks `+0x60`, calls `f_7000939d58`, frees tree via `f_700093b8fc` | I |
| `0x7000939214` | tails `f_700093b8fc` with node pointer from `+0x20` | I |
| `0x7000939234` | thunk: stores the vtable word `x8+0xc18` at `x0`, then dispatches the child's second method | I |
| `0x700093925c` | same thunk with the vtable word `x8+0xbd8` | I |
| `0x7000939284` | same thunk with the vtable word `x8+0xb98` | I |
| `0x70009392ac` | calls `f_7000939010` then `f_7001541118` | I |
| `0x70009392d8` | handles platform session left: `f_7000939338`, `f_700093d7ec` | C |
| `0x7000939338` | party state machine: switches on the state at `+0x58` (0..`0x11`) and drives `ChangeState`/`StartCreate`/... | C |
| `0x700093975c` | locks `+0x60`, frees session `+0x148` via `f_7001536304` | I |
| `0x70009397ac` | party transition `kNoParty` -> `kCreateParty`, logging the `ChangeState` line | C |
| `0x7000939830` | sets the party state at `+0x58` and logs the transition using the name table at `+0xe38` | C |
| `0x70009398a4` | party transition `kNoParty` -> `kJoinParty`, carrying the join request arguments | C |
| `0x700093994c` | tests `+0x58` equals 0xf under lock, calls `f_700093c770` | I |
| `0x70009399b0` | locks, runs `f_700093c870` then stores result at `+0x58` | I |
| `0x7000939a5c` | leaves the party: clears `+0x4c`, tears down `+0x80` and moves to `kLeaveParty` | C |
| `0x7000939bac` | if session `+0x188` exists, calls `f_700093d980` | I |
| `0x7000939d18` | forwards `+0x188` object to `f_700093c700` | I |
| `0x7000939d28` | forwards `+0x188` object to `f_700093da80` | I |
| `0x7000939d38` | returns whether byte `+0x1c` of object `+0x188` is set | I |
| `0x7000939d58` | dispatches on id `+0x48`, calls `f_7001525490` and `f_700093ca14` | I |
| `0x7000939e10` | connects the conductor client and logs the server address and port | C |
| `0x7000939f58` | party timeout handler: compares the timer at `+0x50` + `0x7530` and moves the state to `kPartyError` | C |
| `0x700093a0dc` | creates the platform party: logs `StartCreate` and the platform name | C |
| `0x700093a388` | id `+0x48` lookup then hex-format via `f_7001538a18` | C |
| `0x700093a638` | id `+0x48` lookup, hex-format via `f_7001538a18` | C |
| `0x700093a834` | joins a platform party: logs `StartJoin` with the party and platform names | C |
| `0x700093ab40` | id `+0x48` lookup then virtual dispatch through `+0x10` | I |
| `0x700093ac10` | migrates to another party: logs `StartMigrate` with the party and platform names | C |
| `0x700093b09c` | connects the party socket at `+0x98` for `kConnectParty`, falling back to `kPartyError` | C |
| `0x700093b180` | thunk: stores the vtable word `x8+0xc78` at `x0` and dispatches the child's second method | I |
| `0x700093b1a8` | platform party-connect callback: logs the success line and moves to `kInParty` from states 0xe or 5 | C |
| `0x700093b338` | logs a party error message and stores the new state at `+0x58` | C |
| `0x700093b3ac` | thunk: loads the child at `+0x30` and dispatches its third method (`+0x10`) | I |
| `0x700093b3c4` | copies 16 bytes from `x1` to `+0xd8`, tails `f_7001539538` | I |
| `0x700093b3d8` | if `+0x40` set, calls `f_70014f14f0` and `f_70014f1580` | I |
| `0x700093b498` | logs the current party state name from the `+0xe38` table and stores the new state | C |
| `0x700093b524` | thunk: stores the vtable word `x8+0xcb8` at `x0` and dispatches the child's second method | I |
| `0x700093b54c` | frees list at `+0x60` after clearing vtable pointer | C |
| `0x700093b614` | second copy of the state-name logging and store, on the `kInParty` path | C |
| `0x700093b6a0` | handles the platform session leaving: moves to `kLeftPlatformSession` and records the `+0x190` value | C |
| `0x700093b724` | deleting destructor: writes the vtable word `x8+0xab0`, disposes the child at `+0x8`, tail-calls free | I |
| `0x700093b768` | second copy of the `0xab0` deleting destructor (same child dispose plus tail free) | I |
| `0x700093b7ac` | deleting destructor for the `0xb30` vtable: vtable word, child at `+0x8`, tail free | I |
| `0x700093b7f0` | second copy of the `0xb30` deleting destructor | I |
| `0x700093b834` | deleting destructor for the `0xb18` vtable: vtable word, child at `+0x8`, tail free | I |
| `0x700093b878` | second copy of the `0xb18` deleting destructor | I |
| `0x700093b8bc` | frees tree at `+0x20` via `f_700093b8fc` then `f_7001541118` | I |
| `0x700093b8fc` | recursively frees binary tree nodes and their payloads | C |
| `0x700093b954` | deleting destructor for the `0xb58` vtable: vtable word, child at `+0x8`, tail free | I |
| `0x700093b998` | second copy of the `0xb58` deleting destructor | I |
| `0x700093b9dc` | deleting destructor for the `0xbc0` vtable: vtable word, child at `+0x8`, tail free | I |
| `0x700093ba20` | second copy of the `0xbc0` deleting destructor | I |
| `0x700093ba64` | clears vtable pointer and destroys list at `+0x60` | I |
| `0x700093bb38` | vtable slot 1 teardown for class `0x7002198cf8`: calls `f_7001541118` | I |
| `0x700093bb5c` | thunk for class `0x7002198cf8`: masks `x2` to its low bit and dispatches the `+0x8` method | I |
| `0x700093bb7c` | begin() factory for class `0x7002198cf8`: `0x20`-byte node holding `x8+0xcf8` | I |
| `0x700093bbc0` | iterator equality for class `0x7002198cf8`: `+0x8` pointer and `+0x10` pair | I |
| `0x700093bc00` | vtable slot 1 teardown for class `0x7002198d30`: calls `f_7001541118` | I |
| `0x700093bc24` | virtual-call thunk for class `0x7002198d30`: resolves `+0x8`/`+0x18` into `x1` | I |
| `0x700093bc40` | begin() factory for class `0x7002198d30`: `0x20`-byte node holding `x8+0xd30` | I |
| `0x700093bc84` | iterator equality for class `0x7002198d30`: `+0x8` pointer and `+0x10` pair | I |
| `0x700093bcc4` | vtable slot 1 teardown for class `0x7002198d68`: calls `f_7001541118` | I |
| `0x700093bce8` | virtual-call thunk for class `0x7002198d68`: resolves the callee into `x3` and dispatches | I |
| `0x700093bd04` | begin() factory for class `0x7002198d68`: `0x20`-byte node holding `x8+0xd68` | I |
| `0x700093bd48` | iterator equality for class `0x7002198d68`: `+0x8` pointer and `+0x10` pair | I |
| `0x700093bd88` | vtable slot 1 teardown for class `0x7002198da0`: calls `f_7001541118` | I |
| `0x700093bdac` | virtual-call thunk for class `0x7002198da0`: resolves the callee into `x3` and dispatches | I |
| `0x700093bdc8` | begin() factory for class `0x7002198da0`: `0x20`-byte node holding `x8+0xda0` | I |
| `0x700093be0c` | iterator equality for class `0x7002198da0`: `+0x8` pointer and `+0x10` pair | I |
| `0x700093be4c` | vtable slot 1 teardown for class `0x7002198dd8`: calls `f_7001541118` | I |
| `0x700093be70` | virtual-base adjustor thunk: rebases `x0` by the offset in `+0x18` and tail-dispatches the real metho... | I |
| `0x700093be8c` | small-copy helper: allocates `0x20` bytes, installs the vtable at `+0xdc8` and copies the `+0x8` and +0... | I |
| `0x700093bed0` | equality test: compares field `+0x8` then the 16-byte pair at `+0x10` of both objects and returns 0 or 1 | I |
| `0x700093bf10` | vtable slot 1 destroy stub: saves this on the stack and calls `f_7001541118` (object teardown) | I |
| `0x700093bf34` | virtual-base adjustor thunk: rebases `x0` by the `+0x18` offset and tail-dispatches through `x2` | I |
| `0x700093bf50` | allocating copy: `0x20` bytes, vtable at `+0xe00`, then `x19`'s `+0x8` and `+0x10` fields | I |
| `0x700093bf94` | equality test for the `+0x8` pointer and the 16-byte `+0x10` pair of two objects | I |
| `0x700093bfd4` | inits create/join/migrate request at `+0x8`, tails `f_70014f3380` | I |
| `0x700093c0e0` | locks, calls `f_700093d040` then tails `f_700093c458` | I |
| `0x700093c2b8` | destructor thunk: installs the vtable at `+0xf70` and tail-dispatches slot 2 of the member at `x0+0x8` | I |
| `0x700093c2e0` | destructor thunk: installs the vtable at `+0xf30` and tail-dispatches slot 2 of the member at `x0+0x8` | I |
| `0x700093c308` | scoped-lock helper: runs the class lock `f_700093c0e0`, then the atomic release `f_7001541118` on the... | C |
| `0x700093c340` | party-manager `StartCreate` handler: stores `x1`'s `+0x8` pair into this`+0x40` and continues into f_7000... | C |
| `0x700093c458` | clears flag `+0x118` bit0 and `+0x18`, calls `f_700151bef8` | I |
| `0x700093c654` | copies 16 bytes to `+0x108` then tails `f_700093c458` | I |
| `0x700093c700` | computes entry count from `+0x1b0` (`0x80` each) and tests `+0x40` | I |
| `0x700093c770` | if `+0x30` set and `+0x8` equals 2, calls `f_70014f2a70` | I |
| `0x700093c870` | iterates list at `+0x30`, calls `f_700093e1f0` per entry | I |
| `0x700093ca14` | conditionally locks `+0x8`, calls `f_700093d040` | I |
| `0x700093ca70` | party-session handler: compares the session id at `+0x150` and logs the olClient-failure disconnect... | C |
| `0x700093cb24` | party-state callback: logs the party as `open` or `closed` via "`[CPartySession] Party is now %s`... | C |
| `0x700093ce08` | party session request: takes the `+0x100` lock and sends the session request, logging "... | C |
| `0x700093d040` | reads `+0x408` object, calls `f_70018ccb44` and `f_700151c798` | I |
| `0x700093d1ac` | party creation result: copies the new party id into `+0x108` and logs success or "Party creation fa... | C |
| `0x700093d2f0` | party join result: reports the joined party id on success or the failure code with "Party join fa... | C |
| `0x700093d4a0` | party member change: removes voice chat member via `f_70018cc528` | C |
| `0x700093d724` | constructs list at `+0x68` with global vtable `+0xbf8` | I |
| `0x700093d7ec` | session-timeout handler: marks the party disconnected when no session arrived, after the TLS-chan... | C |
| `0x700093d91c` | locks `+0x8`, releases object `+0x30` via `f_700151d50c` | I |
| `0x700093d980` | copies member record via memcpy, calls `f_70014f2cdc` | I |
| `0x700093da80` | computes `+0x1b0` count, calls `f_700093df94` twice | I |
| `0x700093dad4` | party-session slot 2: takes the `+0x100` mutex and runs the session body with `x2`/`x4` arguments | I |
| `0x700093dbcc` | predicate: 1 when the member at `+0x408` exists and its `+0x259` bit 2 is set, else 0 | I |
| `0x700093dc0c` | accessor: fetches the `+0x408` member and forwards its `+0x70` child to `f_70015277b0` | I |
| `0x700093dc74` | duplicate of slot 4: same `+0x408` lookup and `f_70015277b0` on the `+0x70` child, then returns 1 | I |
| `0x700093dcdc` | destructor: installs vtable `+0xa98`, destroys the member at `+0x8` through its virtual slot, then fr... | C |
| `0x700093dd20` | destructor twin: installs vtable `+0xa98`, virtual-destroys the `+0x8` member and tail-calls free() | C |
| `0x700093dd64` | destructor: sets vtable `+0xa90`, runs the `+0x8` member's virtual destructor, then free() | C |
| `0x700093dda8` | destructor with a trap site: vtable `+0xa90`, virtual destroy of `+0x8`, tail free() | C |
| `0x700093ddf0` | indexed element fetch: picks entry `x1` from the `0x80`-byte-stride array at `x0+0x8`, else the vector... | I |
| `0x700093df94` | vector length_error throw: offsets `x0` by `0x4c0` and calls `f_700000e650` | C |
| `0x700093dfb0` | rebuilds index at `+0x18` with memmove, tails `f_700093e488` | I |
| `0x700093e1f0` | vector rebuild: walks the [`x0+0x0`, `x0+0x10`) range with a /10 stride count and ends on the vector... | I |
| `0x700093e488` | vector length_error throw used by four callers: `+0x4c0` then `f_700000e650`, tail into `f_700093e49c` | C |
| `0x700093e49c` | calls `f_7001541118` then compares node pointers `+0x8`/`+0x18` | I |
| `0x700093e4c0` | adjustor thunk: rebases `x0` by the `+0x18` offset and tail-dispatches through `x3` | I |
| `0x700093e4dc` | allocating copy: `0x20` bytes, vtable `+0xf90`, then `x19`'s `+0x8` and `+0x10` fields | I |
| `0x700093e520` | equality test for the `+0x8` pointer and the `+0x10` pair of two objects in the f90 table | I |
| `0x700093e560` | slot 1 destroy stub: stashes this and calls `f_7001541118` | I |
| `0x700093e584` | adjustor thunk: rebases `x0` and tail-dispatches slot `x3` of vtable `0x7002198fd8` | I |
| `0x700093e5a0` | allocating copy: `0x20` bytes with vtable `+0xfc8` and the `+0x8`/`+0x10` fields of `x19` | I |
| `0x700093e5e4` | equality test on `+0x8` and the `+0x10` pair, slot 4 of vtable `0x7002198fd8` | I |
| `0x700093e624` | initializes object with vtable `+0xc10`, starts `f_7001513044` request | I |
| `0x700093e6e0` | locks `+0x10`, builds node via `f_700094fa90` | I |
| `0x700093e970` | constructs container with vtable `+0xc48` holding list `+0x50` | I |
| `0x700093eaa8` | CNetSoloGame slot 1: locks the `+0x10` node with `f_700093e6e0` and then calls `f_7001541118` | C |
| `0x700093ead4` | thunk: forwards `x0+0x1e0` to `f_700094f980` (tail) | I |
| `0x700093eadc` | thunk: forwards `x0+0x1e0` to `f_700094fa90` (tail) | I |
| `0x700093eae4` | random-pool seeding: logs "`RANDOM POOL SEEDS %lx %lx`" and copies the seed state from `x0+0x10` in... | C |
| `0x700093ec3c` | walks list at `+0x1d0`, calls `f_7001535880`/`f_7001535e00` per entry | I |
| `0x700093ed1c` | second random-pool seed site: stores the 16-byte seed pair at `+0x190` under the olAtomic lock f_70... | C |
| `0x700093ee00` | locks `+0x10`, inserts into set at `+0x1e0` via `f_700094f944` | I |
| `0x700093ef10` | locks `+0x10` and clears list at `+0x1d0` | I |
| `0x700093ef88` | locks `+0x10` and reshapes list at `+0x1d0` | I |
| `0x700093f1b0` | iterates array `+0x238`, calls `f_70009546f0` and `f_700066f390` | I |
| `0x700093f5d8` | locks `+0x10` and frees list `+0x1d0` via `f_7001536304` | I |
| `0x700093f61c` | locks `+0x10` and clears set `+0x1e0` via `f_700094f884` | I |
| `0x700093f680` | returns count of array at `+0x238` under lock | I |
| `0x700093f730` | locks `+0x10` and lazily initializes statics via guarded init | C |
| `0x700093f830` | locks `+0x10`, guarded static init, fills array `+0x238` | C |
| `0x700093f928` | CNetSoloGame: logs the async match-join progress on channel 0xc | C |
| `0x700093f988` | CNetSoloGame slot 3: copies `x1`'s fields into this`+0x250`..`+0x268` and logs the arena sub-mode trans... | C |
| `0x700093fa30` | CNetSoloGame slot 4: per-match setup that reaches `f_7000954c00` and logs "AWAY %d" | C |
| `0x700093fcd8` | thunk: installs vtable `+0x90` and tail-dispatches slot 1 of the member at `x0+0x8` | I |
| `0x700093fd00` | CNetSoloGame slot 6: copies `x1`'s `+0x8`, `+0x18` and `+0x20` words into this`+0x2b8` .. `+0x2d8` | I |
| `0x700093fe40` | slot 5: copies 16-byte key to `+0x330`, calls `f_700094311c` | I |

</details>
<details>
<summary><code>0x7000940000</code> to <code>0x700097ffff</code> · 449 functions</summary>

| Address | Role | Tag |
|---|---|---|
| `0x70009400c0` | checks globals then walks array `+0x238` via `f_70009a6de4` | I |
| `0x7000940174` | slot 10: stores `x1`'s `+0x8` word at `+0x800` and calls the `ForceRefresh` log | C |
| `0x70009401f0` | roster/gameDB loader: resolves a team and its players, logging the failed-fetch messages and ACCT... | C |
| `0x7000940f04` | stores byte `x3` at `+0x364` when `x3` <= 4, calls `f_700184c1e4` | I |
| `0x7000940fa0` | empty function, 5 lines / 4 bytes: prologue and return only (vtable slot 7 no-op) | I |
| `0x7000940fa4` | empty function, 5 lines / 4 bytes: vtable slot 8 no-op, no body operations | I |
| `0x7000940fa8` | empty function, 5 lines / 4 bytes: slot 9 no-op of the CNetSoloGame vtable `0x7002199010` | I |
| `0x7000940fac` | empty function, 5 lines / 4 bytes: vtable slot 11 no-op | I |
| `0x7000940fb0` | constructs from vtable `+0xc60`, calls `f_70009412a8`/`f_700094138c` | I |
| `0x70009412a8` | initializes with vtable `+0xc88` and reads field `+0xa8` | I |
| `0x700094138c` | initializes with vtable `+0xc90`, branches on flag `+0x140` bit0 | I |
| `0x70009415a0` | container copy: moves the elements between `x0+0x0` and `x0+0x10` with memmove and rebuilds a string/... | I |
| `0x70009419bc` | vector length_error throw: `+0x4c0` then `f_700000e650` and a tail into `f_70009419d0` | C |
| `0x70009419d0` | 12-byte-record container rebuild: walks the `x0+0x0`/`+0x10` range and ends on the vector overflow path | I |
| `0x7000941c84` | rebuilds table with memmove, tails `f_7000941dcc` | I |
| `0x7000941dcc` | vector length_error throw: `+0x4c0`, `f_700000e650`, tail `f_7000941de0` | C |
| `0x7000941de0` | rebuilds index at `+0x10` via memmove, calls `f_700094218c` | I |
| `0x700094218c` | large table rebuild at `+0x18` with memcpy/memmove, tails `f_7000942fa0` | I |
| `0x7000942fa0` | destroys table at `+0x410` via `f_70008f59ac` then frees | C |
| `0x7000943094` | destructor: installs the `+0xc58` vtable, virtual-destroys the `+0x8` member and tail-calls free() | C |
| `0x70009430d8` | second destructor with the same `+0xc58` vtable: virtual-destroys `+0x8` and tails free() | C |
| `0x700094311c` | copies record header, calls `f_70009433a8`, stores `+0x460` | I |
| `0x70009433a8` | copies 8-byte field, calls `f_70008e5780`, tails `f_70009439bc` | I |
| `0x7000943470` | container copy: rebuilds the `x0+0x0`/`+0x10` element range into a new buffer, ending on the vector o... | I |
| `0x7000943754` | rebuilds table at `+0x10` with memmove, tails `f_7000943c64` | I |
| `0x70009439bc` | vector length_error throw: `+0x4c0`, `f_700000e650`, tail `f_70009439d0` | C |
| `0x70009439d0` | 16-byte-element container copy: buffer sized (`x0+0x10` minus `x0+0x0`)>>4, ending on the vector over... | I |
| `0x7000943c64` | vector length_error throw: `+0x4c0`, `f_700000e650`, tail `f_7000943c78` | C |
| `0x7000943c78` | recursively destroys tree nodes then container via `f_7000942fa0` | I |
| `0x7000943cd8` | CPerkManager constructor: logs its ctor line, installs the `+0xd28` vtable and zeroes the list fields | C |
| `0x7000943d30` | CPerkManager table fill: divides the element span by `0x14` and rebuilds the vector, ending at the... | I |
| `0x7000943e60` | CPerkManager destructor: logs its ~tor line, installs the `+0xd28` vtable and frees the local vector | C |
| `0x7000943f24` | destroys perk manager via `f_7000943e60` then `f_7001541118` | C |
| `0x7000943f50` | creates singleton perk manager at `+0xf40` via `f_7000943cd8` | C |
| `0x7000943fa0` | virtual call on singleton `+0xf40` through vtable `+0x8` | I |
| `0x7000943fd8` | returns bounds-checked element `x1` of `0xa0`-byte array | I |
| `0x7000944008` | returns element count of `0xa0`-byte records at `+0x8` | I |
| `0x7000944024` | erases element at `+0x10` via `f_70009440e4` then `f_70009442f0` | I |
| `0x7000944070` | pops last `0xa0`-byte element and destroys it via `f_70009440e4` | I |
| `0x70009440d0` | vector length_error throw: `+0x4c0`, `f_700000e650`, tail `f_70009440e4` | C |
| `0x70009440e4` | rebuilds vector at `+0x58` with memmove, calls `f_70009440d0` | I |
| `0x70009442f0` | CPerkManager container rebuild with the same `0x14`-byte stride, ending on the vector overflow path | I |
| `0x7000944450` | initializes record, copies via `f_7000945a50` and `f_7000011b50` | I |
| `0x700094499c` | checks globals then tails `f_7000945b3c` | I |
| `0x7000944b08` | object setup: installs the `+0xd60` vtable, resolves with tag `0x61` and tails `f_7000945b3c` with the... | I |
| `0x7000944c08` | calls `f_7000944b08`, `f_7001541118`, tails `f_70009453a0` | I |
| `0x7000944c34` | logs "`Koth session connection established!`" on channel 0xe | C |
| `0x7000944c44` | logs "`Koth session connection failed!`" on channel 0xe | C |
| `0x7000944c54` | Koth roster log: formats the player line with `ADDED` or `REMOVED` chosen from a flag byte | C |
| `0x7000944c9c` | Koth event dispatch: reads the shared mode word at `+0xda8` and routes to the four Koth handlers | I |
| `0x7000944e50` | copies record (id `0x34db`) via `f_7000945a50`/`f_7000011b50` | I |
| `0x7000945020` | copies record fields via `f_7000945a50` and `f_7000011b50` | I |
| `0x7000945344` | compares records at `+0x8` via `f_7000945f10`, calls `f_7001524700` | I |
| `0x70009453a0` | copies record reading `+0x14`, calls `f_7000945a50` | I |
| `0x70009454a0` | disconnect formatter: snprintfs "`%s Disconnected.`" and queues the notification | C |
| `0x70009456c8` | handles disconnect: logs '`%s` Disconnected.', calls `f_7000945800` | C |
| `0x7000945800` | copies profile name string, references '`XBLWEB`' | C |
| `0x7000945a4c` | empty function, 5 lines / 4 bytes: prologue and return only (called from `0x7000945800`) | I |
| `0x7000945a50` | initializes record header from global `+0x760` | I |
| `0x7000945ad4` | slot 1 destroy stub: stashes this and calls `f_7001541118` (vtable `0x7002199100`) | I |
| `0x7000945af8` | getter: returns the 32-bit field at `+0x820` | I |
| `0x7000945b08` | slot 1 destroy stub of the second reader class (vtable `0x7002199138`): calls `f_7001541118` | I |
| `0x7000945b2c` | getter: returns the 32-bit field at `+0x824` | I |
| `0x7000945b3c` | recursively frees tree nodes via `f_70015410b4` | I |
| `0x7000945bb4` | slot 1 destroy stub: saves this and calls `f_7001541118` (vtable `0x7002199170`) | I |
| `0x7000945bd8` | adjustor thunk: rebases `x0` by the `+0x18` offset and tail-dispatches through `x1` | I |
| `0x7000945bf4` | allocating copy: `0x20` bytes, vtable `+0x160`, plus `x19`'s `+0x8`/`+0x10` fields | I |
| `0x7000945c38` | equality test on the `+0x8` pointer and the `+0x10` pair, slot 4 of vtable `0x7002199170` | I |
| `0x7000945c78` | slot 1 destroy stub of the string-keyed map node class: saves this and calls `f_7001541118` | I |
| `0x7000945c9c` | allocating copy: `0x20` bytes, vtable `+0x198`, plus the key at `+0x8` and pair at `+0x10` | I |
| `0x7000945ce0` | map-node deep copy: strlen plus memmove of the key and the `std::string` at `+0x18` of the node | C |
| `0x7000945e00` | slot 4 comparator: compares fields `+0x8` of both objects | I |
| `0x7000945e40` | slot 1 destroy stub of vtable `0x70021991e0`: saves this and calls `f_7001541118` | I |
| `0x7000945e64` | adjustor thunk: rebases `x0` and tail-dispatches slot `x3` of vtable `0x70021991e0` | I |
| `0x7000945e80` | allocating copy: `0x20` bytes with vtable `+0x1d0` and `x19`'s fields | I |
| `0x7000945ec4` | comparator with three trap sites: compares `+0x8` then the `+0x10` pair | I |
| `0x7000945f10` | searches list for matching key via `f_70000571c0` | I |
| `0x7000946018` | initializes with vtable `+0x208` then calls `f_7001541118` | I |
| `0x7000946048` | vtable slot 0 base routine: tail-jumps to `f_7001530ebc` | I |
| `0x700094604c` | slot 1 destructor: runs the slot-0 base `f_7000946048` then `f_7001541118` | I |
| `0x7000946078` | dispatches auth event through vtable, tails `f_70014f13c0` | I |
| `0x70009460ec` | member-table registration: walks the `+0xe60` .. `+0xf38` descriptors and hands them to `f_70014f13c0` | I |
| `0x700094628c` | calls `f_7001541064` with size `0x48` then `f_7001507588` | I |
| `0x70009462b8` | calls `f_7001541064` with size `0x38` then `f_7001508698` | I |
| `0x70009462e4` | calls `f_7001541064` with size `0x28` then `f_7001508fac` | I |
| `0x7000946310` | calls `f_7001541064` with size `0x20` then `f_7001509420` | I |
| `0x700094633c` | calls `f_7001541064` with size `0x20` then `f_7001509740` | I |
| `0x7000946368` | calls `f_7001541064` with size `0x70` then `f_7001509a04` | I |
| `0x7000946394` | calls `f_7001541064` with size `0x48` then `f_700150a114` | I |
| `0x70009463c0` | calls `f_7001541064` with size `0x50` then `f_700150a658` | I |
| `0x70009463ec` | calls `f_7001541064` with size `0x10` then `f_700150a820` | I |
| `0x7000946418` | calls `f_7001541064` with size `0x40` then `f_700150af20` | I |
| `0x7000946444` | calls `f_7001541064` with size `0x30` then `f_700150b5a0` | I |
| `0x7000946470` | calls `f_7001541064` with size `0x20` then `f_700150bf54` | I |
| `0x700094649c` | calls `f_7001541064` with size `0x138` then `f_700150b774` | I |
| `0x70009464c8` | calls `f_7001541064` with size `0x20` then `f_7001507c50` | I |
| `0x70009464f4` | slot 5 notification: virtual-calls the `+0x10` listener, then `f_7001530fb0` and `f_70008f5de8` | I |
| `0x7000946560` | slot 6: runs `f_7001507464` then forwards a null object at `sp+0x8` to `f_7001530fb0` | I |
| `0x700094659c` | universal-profile update dispatcher: compares the profile type at `+0x82c` and fans out to the XP/s... | C |
| `0x70009468f0` | formats profile fields with snprintf, calls `f_7000a36320` | I |
| `0x7000946b60` | universal-profile XP step: fetches the profile at `+0x318` and applies the daily XP-cap check | C |
| `0x7000946c30` | guards profile `+0x318` then calls `f_7000a34870` | I |
| `0x7000946c68` | guards profile `+0x318` then calls `f_7000a34b30` | I |
| `0x7000946ca0` | reads the profile at `+0x318` and forwards its `+0x160` member through `f_7000a350f8` | C |
| `0x7000946d48` | guards profile `+0x318`, calls `f_7000a352a0` and `f_7000a31320` | I |
| `0x7000946d90` | guards profile `+0x318`, calls `f_7000a352b0` and `f_7000a31320` | I |
| `0x7000946dd8` | guards profile `+0x318`, calls `f_7000a355a8` (invalid time played) | C |
| `0x7000946e20` | guards profile `+0x318`, calls `f_7000a356d4` and `f_7000a31320` | I |
| `0x7000946e68` | requests the `0xc800`-byte `UNIVERSAL_PROFILE_VIEW` and stores the returned count at `+0x1c` | C |
| `0x7000946f50` | guards profile `+0x318` then calls `f_7000a36948` | I |
| `0x7000947048` | copies string into profile record, stamps time() | I |
| `0x7000947190` | updates profile field via `f_7000a33950` and time() | I |
| `0x70009472c0` | writes string list into profile via `f_7001506b0c` | I |
| `0x7000947560` | writes another profile string list via `f_700150953c` | I |
| `0x7000947800` | updates timestamped profile field via `f_700150985c` | I |
| `0x7000947b50` | copies profile list via `f_700150a01c`, calls `f_70009492a0` | I |
| `0x7000948090` | updates profile field via `f_700150a90c`, calls `f_7000a31764` | I |
| `0x70009485a0` | updates profile record via `f_700150b4dc` and stamps time | I |
| `0x7000948748` | updates profile via `f_700150bd50`, field id `0xac0c` | I |
| `0x70009487d0` | timed profile write: stamps time() and serialises the profile range with memmove before the save... | C |
| `0x7000948a50` | profile container copy: rebuilds the string at `+0x1d8` and ends on the vector length_error path | I |
| `0x7000948bdc` | updates profile via `f_700150a67c`, field id `0xa840` | I |
| `0x7000948c40` | constructs container with vtable `+0xfd0` holding list `+0x40` | I |
| `0x7000948d94` | checks `+0x3a8+0x1c` then formats profile string | I |
| `0x7000948e84` | constant-returning slot 2: returns 0 (7 lines, 8 bytes) | I |
| `0x7000948e8c` | constant-returning slot 3: returns 0u (7 lines) | I |
| `0x7000948e94` | empty function, 5 lines / 4 bytes: vtable slot 7 no-op | I |
| `0x7000948e98` | empty function, 5 lines / 4 bytes: vtable slot 8 no-op | I |
| `0x7000948e9c` | empty function, 5 lines / 4 bytes: slot 9 no-op of the universal-profile vtable `0x7002199218` | I |
| `0x7000948ea0` | empty function, 5 lines / 4 bytes: vtable slot 10 no-op | I |
| `0x7000948ea4` | initializes container, branches on flag `+0x50` bit 0 | I |
| `0x7000948f70` | vector length_error throw: offsets `x0` by `0x4c0` and calls `f_700000e650` (three trap sites) | C |
| `0x7000948f90` | `0x14`-byte-record container rebuild with memmove for string members, ending on the vector overflow... | I |
| `0x7000949280` | vector length_error throw for the `+0x1d8` profile container: two trap sites, `+0x4c0` then `f_700000e650` | C |
| `0x70009492a0` | container rebuild with a `0x40`-byte stride (`ROR64`(`x9`,6)) that ends on the vector overflow path | I |
| `0x7000949578` | vector length_error throw (24 bytes, one trap site): `+0x4c0` then `f_700000e650` | C |
| `0x7000949590` | 12-byte-stride container rebuild (`0x6db7` magic) ending on the vector overflow path | I |
| `0x70009498b0` | vector length_error throw: `+0x4c0`, `f_700000e650`, tail `f_70009498c4` | C |
| `0x70009498c4` | constructor: sets vtable `+0x280`, zeroes `+0x40` and `+0x70` | I |
| `0x7000949910` | constructs with vtable `+0xfe8` holding list `+0x68` | I |
| `0x70009499dc` | `AsyncChallenge` constructor wrapper: builds the `+0xfe8` vtable object via `f_7000949910` then calls f... | C |
| `0x7000949a08` | name accessor: returns the `AsyncChallenge` literal at `+0xa2c` | C |
| `0x7000949a14` | constant slot: returns 0xa (type id of the async challenge object) | I |
| `0x7000949a1c` | calls `f_700150f45c` then `f_70008f5de8` with flag | I |
| `0x7000949aa8` | calls `f_700150f4e8` then virtual method `+0x60` | I |
| `0x7000949ae4` | early-outs on `+0x64`, calls `f_700150fbf4` | I |
| `0x7000949b94` | counts `0x18`-byte records at `+0x68`, lazy static init | C |
| `0x7000949c50` | destructor slot 0: installs vtable `+0xbc8` and releases the `+0x18` member when the `+0x8` flag is set | I |
| `0x7000949ca0` | calls `f_700150f9a8` with `x1`/`x2` then `f_70008f5de8` | I |
| `0x7000949d3c` | computes index into array `+0x48`, tails `f_700094a328` | I |
| `0x7000949d68` | thunk: tail-jumps to `f_7001510000` (slot 4 of the `AsyncChallenge` vtable) | I |
| `0x7000949d70` | slot 5: calls `f_700150f76c` on this`+0x18` then dispatches a virtual on the result | I |
| `0x7000949db8` | empty function, 5 lines / 4 bytes: vtable slot 6 no-op of the `AsyncChallenge` class | I |
| `0x7000949dbc` | `AsyncChallenge` response dispatch: virtual-calls the visitor at `x1+0x0` then `f_70008f6810` and f_700... | I |
| `0x7000949f20` | response container copy with `0x14`-byte records: memmove of string members, ending on the vector o... | I |
| `0x700094a328` | vector length_error throw: `+0x4c0`, `f_700000e650`, tail `f_700094a33c` | C |
| `0x700094a33c` | allocates `0x108`-byte object and tails `f_700094a4cc` | I |
| `0x700094a410` | `AsyncController` destructor: installs the `+0x30` vtable, destroys the `+0x40` member and tails f_7001... | C |
| `0x700094a454` | slot 1 destroy stub: runs the slot-0 destructor `f_700094a410` then `f_7001541118` | I |
| `0x700094a480` | name accessor: returns the `AsyncController` literal at `+0xc75` | C |
| `0x700094a48c` | constant slot: returns `0x85` (async controller type id) | I |
| `0x700094a494` | `ForceRefresh`: logs "`ASYNC: ForceRefresh was called!`", clears the `+0x98` timer and tails `f_700094`... | C |
| `0x700094a4cc` | reads `+0x40` state byte and pointer, calls `f_7001511840` | I |
| `0x700094a5ac` | tests `+0x40` state byte `+0xa0` and pointer `+0xa8` | I |
| `0x700094a5c8` | calls `f_7001511e88` then `f_70008f5de8` | I |
| `0x700094a658` | reads `+0x40`, calls `f_700094a6f0` and `f_7001511f90` | I |
| `0x700094a6f0` | if list `+0x28` nonempty, looks up via `f_7001538cc4` | I |
| `0x700094a8c0` | reads `+0x40` and `+0x78`, calls `f_7001512388` | I |
| `0x700094a9cc` | calls `f_7001512010` then returns `+0x40` dword `+0xc8` | I |
| `0x700094aa78` | getter: returns the 32-bit field at `+0xc8` of the controller at `+0x40` | I |
| `0x700094aa84` | clears dword `+0xc8` of object at `+0x40` | I |
| `0x700094aa90` | checks list `+0x58` then tails `f_700094a6f0` | I |
| `0x700094ab5c` | tests `+0x40` state then tails `f_700094cbc0` | I |
| `0x700094abd0` | returns count of `0x18`-byte list at `+0x40+0x28` | I |
| `0x700094abf0` | compares list count at `+0x40+0x28`, calls `f_7001538768` | I |
| `0x700094ac60` | tests nested pointer `+0x40` then `+0x78` and returns boolean | I |
| `0x700094ad88` | lock wrapper: indexes container at `+0x40`, calls `f_700094ae20` | I |
| `0x700094ae20` | early-outs unless `f_700094ac60` true, then updates entry fields | I |
| `0x700094afa4` | lock wrapper like `f_700094ad88`, dispatches to `f_700094b040` | I |
| `0x700094b040` | early-outs unless `f_700094ac60` true, then stores byte flag | I |
| `0x700094b180` | guarded update after `f_700094ac60` check plus time() call | I |
| `0x700094b2e0` | compares timestamp pair at `+0x28` then calls `f_700094ae20` | I |
| `0x700094b380` | computes timestamp delta at `+0x28`, calls `f_700094ae20` | I |
| `0x700094b430` | computes timestamp delta at `+0x28`, calls `f_700094b180` | I |
| `0x700094b4e0` | computes timestamp delta at `+0x28`, calls `f_700094b040` | I |
| `0x700094b590` | refreshes all three variants: `f_700094ae20`, `f_700094b180`, `f_700094b040` | I |
| `0x700094b660` | grows buffer at `+0x40` then copies element via `f_700094b7a0` | I |
| `0x700094b7a0` | memmove of elements inside container at `+0x40` | I |
| `0x700094b824` | stores 16 bytes at `+0xb8`, returns dword at `+0xcc` | I |
| `0x700094b834` | getter: returns the address of the controller's `+0xb0` field (used by `TOK_ASYNC_BREAKDOWN_SIZE`) | C |
| `0x700094b840` | getter: returns the 32-bit field at `+0xcc` of the `+0x40` controller | I |
| `0x700094b84c` | assigns string at `+0xf0`, returns byte at `+0xe8` | I |
| `0x700094b884` | returns true when dword at `+0xcc` equals one | I |
| `0x700094b974` | zeroes dword at `+0xcc`, tail-calls `f_7001538768` on `+0xd0` | I |
| `0x700094b990` | forfeit-response handler: loads `+0xb8` then tail `f_70014f13c0` | I |
| `0x700094bae0` | slot 4 member walk: registers the descriptors at `+0x50` .. `+0xb8` with `f_70014f13c0` | I |
| `0x700094bbbc` | allocates `0x20` bytes and calls constructor `f_7001511ae0` | I |
| `0x700094bbe8` | allocates `0xd0` bytes and calls constructor `f_7001511e64` | I |
| `0x700094bc14` | allocates `0x170` bytes and calls constructor `f_7001511ed0` | I |
| `0x700094bc40` | allocates `0x20` bytes and calls constructor `f_7001511fd8` | I |
| `0x700094bc6c` | allocates `0xf0` bytes and calls constructor `f_7001512058` | I |
| `0x700094bc98` | allocates `0x40` bytes and calls constructor `f_7001512218` | I |
| `0x700094bcc4` | allocates `0xe8` bytes and calls constructor `f_70015123d0` | I |
| `0x700094bcf0` | slot 5 thunk: tail-calls `f_700094a4cc` (three trap sites follow) | I |
| `0x700094bd00` | clears the controller's `+0x98` word and `+0xa0` flag, then walks the `+0x28` list with `f_700094cb60` | I |
| `0x700094bd74` | match-list timeout: logs "`ASYNC: Gave up waiting for match list.`" and resets the pending request | C |
| `0x700094bdf0` | `AsyncController` response router: logs the forfeit response and fans out to the forfeit/score/nudg... | C |
| `0x700094c060` | forfeit response: indexes vector at `x1+0x8`, calls `f_700094ed00` | I |
| `0x700094c1a0` | parses forfeit response entries, calls `f_700094f0d0` and `f_700094efa0` | I |
| `0x700094c580` | viewed-score handler: logs whether the match is complete, using the not-complete wording from "... | C |
| `0x700094c710` | validity handler: logs the valid/invalid match verdict with the "`is not`" variant | C |
| `0x700094c830` | nudge handler: logs "`ASYNC: Received match nudge response`" and refreshes when the `+0x78` callbac... | C |
| `0x700094c950` | sets vtable from `[x8+0x38]+0x10`, walks nodes via `f_700094cb60` | I |
| `0x700094cb34` | calls `f_700094c950` then operator delete `f_7001541118` | I |
| `0x700094cb60` | recursively walks both children of tree node, tail `f_700094d3e0` | I |
| `0x700094cbc0` | async match-list processor: walks the response entries and tails `f_700094d3e0` with the built list | I |
| `0x700094d010` | tree lookup reading node `+0x8` then `+0x78`, returns boolean | I |
| `0x700094d1a0` | compares two keys with `x0`==`x1` early-out, calls `f_700094d010` | I |
| `0x700094d3e0` | second comparer of two keys, calls `f_700094d010` | I |
| `0x700094d610` | calls `f_700094d010` twice and combines both results | I |
| `0x700094d770` | walks structure reading `+0x438` and calls `f_700094d010` | I |
| `0x700094db70` | walk reading `+0x438` writes 16 bytes at node`-0x10` | I |
| `0x700094df70` | iterates range [`x0`,`x1`), calls `f_700094d610` and `f_700094e1d0` | I |
| `0x700094e1d0` | merges nodes: calls `f_700094d610` then `f_700094d010` | I |
| `0x700094e360` | handles `x2` >= 2 branch then calls `f_700094d010` | I |
| `0x700094e4e0` | builds range [`x0`,`x1`) calling `f_700094d010` repeatedly | I |
| `0x700094e850` | match-list container rebuild (`0xaaab` stride) ending on the vector length_error path | I |
| `0x700094eb14` | constructs string member, sets vtable from `+0xc0` | I |
| `0x700094ece4` | vector length_error throw for the match-list container: two trap sites, `+0x4c0` then `f_700000e650` | C |
| `0x700094ed00` | fills vector via `f_700093e488`, reads field at `+0x10` | I |
| `0x700094efa0` | iterates list at `+0x8` calling `f_700094f0d0` | I |
| `0x700094f0d0` | erases or emplaces element at `+0x38`, calls `f_700094eb14` | I |
| `0x700094f320` | async match-record container copy using the `0xaaab` division magic, ending on the vector overflow... | I |
| `0x700094f480` | 8-byte-element container rebuild: buffer of (`x8`-`x21`)/8 records, ending on the vector overflow path | I |
| `0x700094f668` | vector length_error throw: `+0x4c0`, `f_700000e650`, tail `f_700094f67c` | C |
| `0x700094f67c` | initialises object: vtable from `+0x390`, zeroes `+0x40` and `+0x50` | I |
| `0x700094f6b4` | destructor: vtable from `+0x1a0`, frees member at `+0x40` | I |
| `0x700094f70c` | slot 1: runs the score-object destructor `f_700094f6b4` (frees `+0x40`) then `f_7001541118` | I |
| `0x700094f738` | copies map entry from `x21+0x10`, tail `f_7001530fb0` | I |
| `0x700094f880` | thunk: tail-jumps to `f_7001530fb0` (5 lines) | I |
| `0x700094f884` | memcpy of end-begin bytes then tail `f_7001530fb0` | I |
| `0x700094f944` | calls `f_70015155d8` on stack temp then `f_7001530fb0` | I |
| `0x700094f980` | checks range at `+0x48` empty, then tail `f_700094fa90` | I |
| `0x700094fa90` | memmove in buffer at `+0x40`, tail `f_70014f13c0` via `+0x250` | I |
| `0x700094fb08` | slot 4 member walk: registers the descriptors at `+0x1b8` .. `+0x250` with `f_70014f13c0` | I |
| `0x700094fc38` | allocates `0x28` bytes and calls constructor `f_7001513728` | I |
| `0x700094fc64` | allocates `0x68` bytes and calls constructor `f_7001513c00` | I |
| `0x700094fc90` | allocates `0x428` bytes and calls constructor `f_70015137cc` | I |
| `0x700094fcbc` | allocates `0x4d0` bytes and calls constructor `f_7001514388` | I |
| `0x700094fce8` | allocates `0x20` bytes and calls constructor `f_70015153e0` | I |
| `0x700094fd14` | allocates `0x70` bytes and calls constructor `f_7001514894` | I |
| `0x700094fd40` | allocates `0x18` bytes and calls constructor `f_7001514cd0` | I |
| `0x700094fd6c` | allocates `0x10` bytes and calls constructor `f_7001514e98` | I |
| `0x700094fd98` | allocates `0x10` bytes and calls constructor `f_700151478c` | I |
| `0x700094fdc4` | allocates `0x28` bytes and calls constructor `f_70015150ac` | I |
| `0x700094fdf0` | empty function, 5 lines / 4 bytes: vtable slot 5 no-op of the score class | I |
| `0x700094fdf4` | trap-only stub, 7 lines / 12 bytes: two `rt_udf` sites and no operations | I |
| `0x700094fe00` | points/payoff handler: logs the received status and payoff messages and applies them to the score... | C |
| `0x7000950234` | slot 12 of vtable `0x70021993a0`: forwards to `f_7001530fb0` | I |
| `0x7000950238` | vector length_error throw: `+0x4c0`, `f_700000e650`, tail `f_700095024c` | C |
| `0x700095024c` | initialises cache: vtable from `+0x260`, clears `+0x1360` | I |
| `0x70009502d0` | destructor: resets vtable from `+0x260`, frees tree at `+0x1330` | I |
| `0x7000950424` | CRosterCache slot 1: runs the destructor `f_70009502d0` (frees the `+0x1330` tree) then `f_7001541118` | C |
| `0x7000950450` | lock wrapper calling expiry pass `f_7000950490` for `+0x28` | C |
| `0x7000950490` | expires one cache entry and logs "`CRosterCache: Expiring entry %d. %d entries remain.`" | C |
| `0x7000950610` | locks `+0x28` then parses roster batch via `f_70009544b0` | I |
| `0x7000950890` | predicate: returns 1 when the `+0x1360` pointer is non-null (7 callers) | I |
| `0x70009508a0` | builds a `0x70`-byte roster request and sends it down the `dummy` service path | C |
| `0x7000950b60` | sends the roster service request and reports a send failure to the server | C |
| `0x7000951068` | registers roster completion via `f_70009510c0`, stores result at `+0x10` | C |
| `0x70009510c0` | requests roster players one id at a time, logging "`CRosterCache: Requesting roster player id %d`" | C |
| `0x70009513d8` | locks `+0x28`, calls `f_7000951430`, then unlocks | I |
| `0x7000951430` | walks list at `+0x1338` and invokes callbacks | I |
| `0x70009515b0` | raid-team request builder: packs the raid team and players, then calls `f_7000951890` | C |
| `0x7000951890` | arena roster query: builds the arena team/players keys and sends the DB request | C |
| `0x7000951d90` | destroys element range at `+0x1330` to `+0x1338` | I |
| `0x7000951eb0` | arena-roster refresh after a player-count update: same shape as `0x70009515b0`, ends at `f_7000951890` | C |
| `0x7000952190` | league-team request builder: fills the league keys and calls `f_7000952460` | C |
| `0x7000952460` | league roster query: sends the league team/players DB request through `f_7000a659c0` | C |
| `0x7000952960` | processes one roster-player add: logs the add line and inserts the player into the tree | C |
| `0x7000952b90` | response slot 2: logs the received player id, stores the entry and reports the pending ids | C |
| `0x7000952c80` | builds the pending-id string with snprintf and logs "... | C |
| `0x7000952f40` | slot 3 twin of `0x7000952b90`: same received-player logging, storing through `f_7000956250` | C |
| `0x7000953030` | walks the `+0x1330` cache tree for key `x1`, using `f_70009540f0` for the node compare | I |
| `0x70009530f8` | destructor: installs the `+0x270` and `+0xc58` vtables, clears `+0x10` and releases the `+0x30` member | I |
| `0x7000953168` | slot 1 variant of `0x70009530f8`: same vtable setup then `f_7001541118` | I |
| `0x70009531e4` | constant slot: returns 0 (7 lines, 8 bytes) | I |
| `0x70009531ec` | forwards to the `+0x30` member's virtual slot 2 with a null second argument | I |
| `0x7000953208` | unreachable trap stub, 5 lines / 4 bytes: one `rt_udf` site and no code | I |
| `0x700095320c` | returns 1 from vtable slot 2 with three trap sites around it | I |
| `0x7000953220` | roster-request completion: counts processed and found results and logs the summary line | C |
| `0x7000953408` | allocating copy: `0x20` bytes with vtable `+0x498` and `x19`'s fields | I |
| `0x700095344c` | slot 1 destroy stub: saves this and calls `f_7001541118` (vtable `0x70021994a8`) | I |
| `0x7000953470` | adjustor thunk: rebases `x0` and tail-dispatches through `x2` | I |
| `0x700095348c` | equality test on the `+0x8` pointer and the `+0x10` pair, slot 4 of vtable `0x70021994a8` | I |
| `0x70009534cc` | slot 1 destructor: installs the `+0x268` vtable, frees the object at `+0x10` then `f_7001541118` | I |
| `0x7000953514` | diamond-dynasty roster update: logs the team's player total and refreshes the list | C |
| `0x7000953590` | allocating copy: `0x20` bytes with vtable `+0x500` and the `+0x8`/`+0x10` pair of `x19` | I |
| `0x70009535d4` | slot 1 destroy stub: saves this and calls `f_7001541118` (vtable `0x7002199510`) | I |
| `0x70009535f8` | adjustor thunk: rebases `x0` and tail-dispatches slot `x2` of vtable `0x7002199510` | I |
| `0x7000953614` | equality test on the `+0x8` pointer and `+0x10` pair, slot 4 of vtable `0x7002199510` | I |
| `0x7000953654` | slot 0 of the arena team node: installs the `+0x268` vtable, frees the `+0x10` string and nulls it | I |
| `0x7000953690` | league-team node slot 1: installs the `+0x268` vtable, frees the `+0x10` member then `f_7001541118` | I |
| `0x70009536d8` | league team-stats update: calls `f_70008e04b0` and hands the `+0x10` member to `f_70008eae54` | C |
| `0x7000953714` | allocating copy: `0x20` bytes with vtable `+0x568` and `x19`'s `+0x8`/`+0x10` fields | I |
| `0x7000953758` | slot 1 destroy stub: saves this and calls `f_7001541118` (vtable `0x7002199578`) | I |
| `0x700095377c` | adjustor thunk: rebases `x0` and tail-dispatches through `x2` in vtable `0x7002199578` | I |
| `0x7000953798` | comparator with two trap sites: `+0x8` pointer then the `+0x10` pair | I |
| `0x70009537e0` | constructor: vtable from `+0x5a0`, reads member at `+0x20` | I |
| `0x70009538a0` | destructor: vtable from `+0x290`, frees and tail `f_7000953b00` | I |
| `0x7000953950` | 16-byte-record container rebuild for the roster cache, ending on the vector length_error path | I |
| `0x7000953aec` | vector length_error throw: `+0x4c0`, `f_700000e650`, tail `f_7000953b00` | C |
| `0x7000953b00` | recursively deletes both children of tree node | I |
| `0x7000953b58` | vector length_error throw shared by four roster-cache callers: `+0x4c0` then `f_700000e650` | C |
| `0x7000953b6c` | initialises object: vtable from `+0x5c0`, zeroes `+0x40` | I |
| `0x7000953ba0` | Rosters-state slot 0: tail-jumps to `f_7001530ebc` | C |
| `0x7000953ba4` | slot 1 destructor: calls the slot-0 base `f_7000953ba0` then `f_7001541118` | I |
| `0x7000953bd0` | name accessor: returns the `Rosters` literal at `+0x723` | C |
| `0x7000953bdc` | constant slot: returns `0x33` (rosters state type id) | I |
| `0x7000953be4` | callback: branches on flag then tail `f_70014f13c0` via `+0xe50` | I |
| `0x7000953c3c` | initializer hook: registers the four roster-cache slots at `+0xe18`/`+0xe28`/`+0xe38`/`+0xe48` through f_... | I |
| `0x7000953cc4` | allocates `0x13a0` bytes and calls constructor `f_70014f645c` | I |
| `0x7000953cf0` | allocates `0x28` bytes and calls constructor `f_70014f6480` | I |
| `0x7000953d1c` | allocates `0x1400` bytes and calls constructor `f_70014f688c` | I |
| `0x7000953d48` | allocates `0x28` bytes and calls constructor `f_70014f68b0` | I |
| `0x7000953d74` | empty function, 5 lines: prologue and return only; online-roster vtable slot 5 | I |
| `0x7000953d78` | unreachable trap stub, 1 `rt_udf` site, 6 lines; online-roster vtable slot 6 | I |
| `0x7000953d80` | virtual call: takes the receiver's vtable entry `[x1+0x10]` through `rt_dispatch`, then 108 more ops... | I |
| `0x7000953f70` | clamped table lookup in dword array at `+0x5a4`, default 2 | I |
| `0x7000953f90` | compares 16-bit fields at `+0x130` of two objects | I |
| `0x7000953fb0` | allocates, memsets, calls roster parser `f_7000955a88` | I |
| `0x70009540f0` | zeroes `+0x38`, memsets `0x808` bytes at `+0xaf0`, then virtual tail | I |
| `0x700095416c` | stores the vtable pointer `x8+0x648` into `x0`, then tail-dispatches the object at `+0xae8` through [vt... | I |
| `0x7000954194` | deleting destructor: calls `f_700095416c` then free | I |
| `0x70009541c0` | validates counter at `+0x38` <= `0xff`, calls `f_70018450e8` | I |
| `0x70009543f0` | indexes `0x550`-byte slots at `+0xae8`, returns entry`+0x48` | I |
| `0x7000954454` | index helper: returns &array[`x1`-2] of the `0x550`-byte-stride array at `x0`, index clamped to 0, plus... | I |
| `0x700095446c` | duplicate of slot 12 one entry later: same `0x550`-byte index, returns `x0` + idx*`0x550` + `0x48` | I |
| `0x7000954484` | clamped lookup of `0x550`-byte slot, stores pointer to caller | I |
| `0x70009544b0` | looks up roster player by id in `0x550`-stride array | I |
| `0x7000954660` | getter with out-param: stores the pointer at `x0+0xaf0`+index*8 into *`x2` and returns whether it is... | I |
| `0x700095468c` | same `+0xaf0` pointer-table getter as slot 2, next vtable entry: writes the pointer to *`x2`, returns... | I |
| `0x70009546b8` | returns zero (constant stub), 8-byte body; online-roster vtable slot 8 | I |
| `0x70009546c0` | returns the constant 2; online-roster vtable slot 9 | I |
| `0x70009546c8` | setter stub: stores 0 to *`x2` when `x2` is non-null and returns 0; vtable slot 10 | I |
| `0x70009546d8` | clears the 64-bit out-param *`x2` to zero and returns 0; two unreachable trap sites | I |
| `0x70009546f0` | copies roster player records with memcpy, calls `f_70018450e8` | I |
| `0x7000954c00` | roster rebuild: clears `+0x38`, memsets the arrays and labels each side with "`AWAY %d`" / "`HOME %d`" | C |
| `0x7000955230` | walks entries at `+0xae8`, calls `f_7000574c40` on `+0x971` | I |
| `0x7000955330` | dumps the roster: qsort over the player array then per-entry lines "[%d] num( %d ) id( %d )" via... | C |
| `0x7000955570` | substitution bookkeeping: finds the batter or pitcher entry and logs "... | C |
| `0x7000955760` | formats a number with `std::to_string` and copies the text | I |
| `0x7000955a4c` | vtable slot 4 forwarder: sets the third argument `x3` = 0 and tail-calls `f_70009544b0` | I |
| `0x7000955a54` | getter returning the 32-bit field at `x0+0x38` (the value the roster rebuild clears) | I |
| `0x7000955a5c` | empty function, 5 lines: prologue and return only; online-roster vtable slot 14 | I |
| `0x7000955a60` | empty function, 5 lines: prologue and return only; online-roster vtable slot 15 | I |
| `0x7000955a64` | empty function, 5 lines: prologue and return only; online-roster vtable slot 16 | I |
| `0x7000955a68` | returns the constant 2; online-roster vtable slot 17 | I |
| `0x7000955a70` | empty function, 5 lines: prologue and return only; online-roster vtable slot 19 | I |
| `0x7000955a74` | empty function, 5 lines: prologue and return only; online-roster vtable slot 20 | I |
| `0x7000955a78` | getter returning the 8-bit player-flag byte at `x0+0x44` | I |
| `0x7000955a80` | returns zero (constant stub); online-roster vtable slot 22 | I |
| `0x7000955a88` | parses roster record, fills `+0x110`, tail `f_7001844768` | I |
| `0x7000956038` | sets vtable from `+0x700`, tail `f_70015410f8` on `+0x8` | I |
| `0x7000956050` | destructor: vtable from `+0x2c8`, frees member | I |
| `0x7000956090` | loads career stat totals via `f_700183a360` into entry | C |
| `0x7000956154` | tail-calls `f_700183a360`, the `"m_pCareerStatTotals"` accessor; three unreachable trap sites | C |
| `0x7000956170` | clears pointer at `+0x68` unless byte at `+0xa2` set | I |
| `0x7000956244` | unreachable trap stub, 2 `rt_udf` sites: the slot-0 body has no operations at all | I |
| `0x7000956250` | loads career stats via `f_7000a83760`, updates entry fields | I |
| `0x7000956314` | frees the object (tail to free), 4-byte body; player-record vtable slot 1 | C |
| `0x7000956318` | writes the "`m_pProfile`" member: field writer at `x0+0x502`, then returns the equality bit | C |
| `0x70009563b0` | writes the five stats pointers (`m_pStatsSeason`/Perm/`TripleA`/`DoubleA`/Game) at `x0+0x381` and retur... | C |
| `0x70009564ec` | returns zero (constant stub), 8-byte body; player-record vtable slot 5 | I |
| `0x70009564f4` | returns zero (constant stub), 8-byte body; player-record vtable slot 6 | I |
| `0x70009564fc` | returns zero (constant stub), 8-byte body; player-record vtable slot 7 | I |
| `0x7000956504` | returns zero (constant stub), 8-byte body; player-record vtable slot 8 | I |
| `0x700095650c` | returns zero (constant stub), 8-byte body; player-record vtable slot 9 | I |
| `0x7000956514` | returns zero (constant stub), 8-byte body; player-record vtable slot 10 | I |
| `0x700095651c` | returns zero (constant stub), 8-byte body; player-record vtable slot 11 | I |
| `0x7000956524` | returns zero (constant stub), 8-byte body; player-record vtable slot 12 | I |
| `0x700095652c` | returns zero (constant stub), 8-byte body; player-record vtable slot 13 | I |
| `0x7000956534` | returns zero (constant stub), 8-byte body; player-record vtable slot 14 | I |
| `0x700095653c` | returns zero (constant stub), 8-byte body; player-record vtable slot 15 | I |
| `0x7000956544` | returns zero (constant stub), 8-byte body; player-record vtable slot 16 | I |
| `0x700095654c` | writes the "`m_pOffseasonData`" member at `x0+0x3f6` through the field writer and returns the compa... | C |
| `0x70009565e4` | returns zero (constant stub), 8-byte body; player-record vtable slot 18 | I |
| `0x70009565ec` | writes the "`m_pCareerStats`" member at `x0+0xc4c` and returns whether it matches the caller's copy | C |
| `0x700095668c` | writes the "`m_pCareerStatTotals`" pointer member at `x0+0x31a` through `f_7001818878` | C |
| `0x7000956724` | returns zero (constant stub), 8-byte body; player-record vtable slot 21 | I |
| `0x700095672c` | writes the "`m_pRecentGames`" member at `x0+0xd96` through `f_70017d341c` and returns the compare bit | C |
| `0x70009567c4` | writes the "`m_pMatchupStats`" member at `x0+0xa7f` through `f_7001834928` and returns the compare bit | C |
| `0x700095685c` | returns zero (constant stub), 8-byte body; player-record vtable slot 24 | I |
| `0x7000956864` | returns zero (constant stub), 8-byte body; player-record vtable slot 25 | I |
| `0x700095686c` | writes the "`m_nPlayerNum`" field at `x0+0xe13`; throws bad_function_call when the callable is empty | C |
| `0x7000956a1c` | virtual stub returning zero, eight-byte body | H |
| `0x7000956a24` | returns zero (constant stub), 8-byte body; player-record vtable slot 28 | I |
| `0x7000956a2c` | returns zero (constant stub), 8-byte body; player-record vtable slot 29 | I |
| `0x7000956a34` | returns zero (constant stub), 8-byte body; player-record vtable slot 30 | I |
| `0x7000956a3c` | returns zero (constant stub), 8-byte body; player-record vtable slot 31 | I |
| `0x7000956a44` | returns zero (constant stub), 8-byte body; player-record vtable slot 32 | I |
| `0x7000956a4c` | returns zero (constant stub), 8-byte body; player-record vtable slot 33 | I |
| `0x7000956a54` | returns zero (constant stub), 8-byte body; player-record vtable slot 34 | I |
| `0x7000956a5c` | returns zero (constant stub), 8-byte body; player-record vtable slot 35 | I |
| `0x7000956a64` | returns zero (constant stub), 8-byte body; equipment vtable `0x7002199860` slot 2 | I |
| `0x7000956a6c` | returns zero (constant stub), 8-byte body; equipment vtable `0x7002199860` slot 3 | I |
| `0x7000956a74` | returns zero (constant stub), 8-byte body; equipment vtable `0x7002199860` slot 4 | I |
| `0x7000956a7c` | returns zero (constant stub), 8-byte body; equipment vtable `0x7002199860` slot 17 | I |
| `0x7000956a84` | returns zero (constant stub), 8-byte body; equipment vtable `0x7002199860` slot 19 | I |
| `0x7000956a8c` | returns zero (constant stub), 8-byte body; equipment vtable `0x7002199860` slot 20 | I |
| `0x7000956a94` | returns zero (constant stub), 8-byte body; equipment vtable `0x7002199860` slot 22 | I |
| `0x7000956a9c` | returns zero (constant stub), 8-byte body; equipment vtable `0x7002199860` slot 23 | I |
| `0x7000956aa4` | returns zero (constant stub), 8-byte body; gear-colour vtable `0x7002199990` slot 26 | I |
| `0x7000956aac` | frees an equipment object (tail to free), 4-byte body; equipment vtable slot 1 | C |
| `0x7000956ab0` | writes the "`m_pAccessories`" member: field writer at `x0+0x313`, then returns the equality bit | C |
| `0x7000956b48` | writes the "`m_pAppearance`" member at `x0+0xb34` through `f_70017c3130` and returns the compare bit | C |
| `0x7000956be0` | writes the "`m_pAttr`" member at `x0+0x79d` through `f_700183b52c` (the m_pPitcherAttr writer) | C |
| `0x7000956c78` | writes the "`m_anims`" member at `x0+0x6` through `f_700183b4b4` and returns the compare bit | C |
| `0x7000956d10` | writes the "`m_audio`" member at `x0+0x5a6` through `f_700183c558` and returns the compare bit | C |
| `0x7000956da8` | writes the "`m_contract`" member at `x0+0x272` through `f_700183c5a4` and returns the compare bit | C |
| `0x7000956e40` | writes the "`m_playerFlags`" member at `x0+0xd2d` through `f_700183c5e4` and returns the compare bit | C |
| `0x7000956ed8` | writes the "`m_quirks`" member at `x0+0x35` through `f_70017d33f4` and returns the compare bit | C |
| `0x7000956f70` | writes the "`m_stanceData`" member at `x0+0xa18` through `f_7001859aa0` and returns the compare bit | C |
| `0x7000957008` | writes "`m_nPosition`" (`x0+0x17`, slot at `x29+0x18`) then continues into `f_70009570cc` for the servi... | C |
| `0x70009570cc` | player-status writer: `m_nEnergy`, `m_nConfidence`, the injury timers and MLB service days at `x0`+... | C |
| `0x70009578e8` | identity writer: `m_nDatabaseIndex`, `m_nPlayerID`, `m_nFirstNameID`, `m_nLastNameID` at `x0+0x7f3`... | C |
| `0x7000957edc` | injury-date writer: "`m_nInjuryDate`" at `x0+0x22b`, chaining to `f_70009580c4` | C |
| `0x70009580c4` | team/roster-status writer: `m_nTeam`, `m_nPrevRule5Org`, `m_nPitcherRole`, `m_nAcquiredFrom`,... | C |
| `0x700095874c` | biggest member writer in the batch: hand, weight, height, age and bat-handedness of the player at... | C |
| `0x700095b370` | name writer: serializes "`m_firstName`" and "`m_lastName`" from `x0+0x84b` through `f_700096d50c` | C |
| `0x700095b430` | frees a gear-colour object (tail to free), 4-byte body; vtable `0x7002199990` slot 1 | C |
| `0x700095b434` | equipment writer: bat grip, batting gloves, catcher mask and shin guard, chest protector, sleeves... | C |
| `0x700095c0c4` | bat writer: serializes "`m_nBat`" from `x0+0x405` and chains into `f_700095c2a8` | C |
| `0x700095c2a8` | appearance-gear writer: cap style, pants, jersey, shin-guard pattern, bat knob, turtle neck at `x0`... | C |
| `0x700095e698` | accessory-colour writer: serializes "`m_nAccessoryColors`" at `x0+0xfbf` and memsets the colour blo... | C |
| `0x700095f9f4` | bool member writer: stores the byte at `x19` into the call slot and dispatches the `std::function` at... | I |
| `0x700095fa6c` | dispatches virtual slot `+0x18` on ref at `x1+0x20` | I |
| `0x700095fad8` | dispatches virtual slot `+0x18` on ref at `x1+0x20` | I |
| `0x700095fb44` | dispatches virtual slot `+0x18` on ref at `x1+0x20` | I |
| `0x700095fbb0` | virtual dispatch on ref at `+0x20`, throws on bad target | I |
| `0x700095fc1c` | 16-bit member writer: `LD16[x19]` into the 32-bit call slot, then dispatch of the callable at [`x2`+0... | I |
| `0x700095fc90` | dispatches virtual slot `+0x18` on ref at `x1+0x20` | I |
| `0x700095fcfc` | dispatches virtual slot `+0x18` on ref at `x1+0x20` | I |
| `0x700095fd68` | 32-bit member writer: `LD32[x19]` into the call slot, then dispatch of the callable at `[x2+0x20]` | I |
| `0x700095fddc` | zero-value writer: stores 0 in the 32-bit call slot and invokes the callable at `[x2+0x20]` through... | I |
| `0x700095fe20` | frees an appearance object (tail to free), 4-byte body; vtable `0x7002199ac0` slot 1 | C |
| `0x700095fe24` | skin-effect writer: "`m_nCurrentSkinEffect`" from `x0+0x63b`, chaining to `f_700096000c` | C |
| `0x700096000c` | body-shape writer: skin U/V, weight adjust, head, neck and shoulder scale at `x0+0xac2`, 1863 lines | C |
| `0x7000961a44` | face writer: eye colour, face-scan flag, brow and sideburns style, bat stance at `x0+0x9a7` | C |

</details>

---

_Generated by `tools/map_functions_doc.py` from `work/map/index/` (and `work/map/saves/schema.json` for Save schema). `tools/map_roles.py` and `tools/save_schema.py` build that input from the game's code and saves. The pages are rebuilt on every run, so edit the tools, not the output._
