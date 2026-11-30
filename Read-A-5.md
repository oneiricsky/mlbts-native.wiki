_Tags: C string, symbol or import; I inferred via shape of code or call graph; H inferred via neighbours._

Region A, part 5 of 5: 1,237 functions read from their own code (314 confirmed by a string or a named callee, 911 inferred from the operations, 12 guesses). The roles are unverified; the audit is on [Read roles](Read-roles).

Rows are in address order, folded in 256 KB bands. The columns are the address, the role in plain words, and the tag that records what the reader relied on.

<details>
<summary><code>0x7000580000</code> to <code>0x70005bffff</code> · 520 functions</summary>

| Address | Role | Tag |
|---|---|---|
| `0x700058a930` | setter: stores `x0` at this`+0x160` | I |
| `0x700058a940` | compares `+0x148` with `x0`, stores the result byte at `+0x95c` | I |
| `0x700058a9b0` | setter: stores the low byte of `x0` at this`+0x95c` (performance-mode flag) | I |
| `0x700058a9c0` | returns whether the byte at `+0x95c` is non-zero | I |
| `0x700058a9e0` | getter: returns the 32-bit field at this`+0xc4` | I |
| `0x700058a9f0` | polls in a loop with usleep until `f_70005748e0` signals | I |
| `0x700058ad20` | empty body; returns without touching state | H |
| `0x700058ad30` | empty function, 5 lines: prologue and return only (1 caller `0x7000d4fe4c`) | I |
| `0x700058ad34` | thunk tail-calling `f_700058ad50` and `f_700058ad60` | I |
| `0x700058ad40` | thin forwarder: tail-calls `f_700058ad50` with the arguments unchanged | I |
| `0x700058ad50` | second-level forwarder: tail-calls `f_700058ad60` with the arguments unchanged | I |
| `0x700058ad60` | initialises the timing block at `+0xdb8` and zeroes `+0x938` to `+0x950` | I |
| `0x700058afa0` | constructs a graphics system object: pools, clears `+0x520` and `+0x95c` | I |
| `0x700058b4b0` | allocates graphics memory for the size in `+0xa80` and `+0xc50` | I |
| `0x700058b690` | same allocation helper, calling `f_70005b27b0` with `x2` as size | I |
| `0x700058b870` | flushes the deferred list at `+0xc28` using atomic add, freeing entries | I |
| `0x700058bd10` | atomic add on the counter at this`+0x9d0` | I |
| `0x700058bd30` | allocates size `x2` from the memory pool via `f_70005b2d00` | I |
| `0x700058c080` | releases a pool block using the field at `+0x50` via `f_70005b2da0` | I |
| `0x700058c2d0` | lazily creates a `0x20`-byte member when `+0xd10` is null | I |
| `0x700058c368` | builds a texture file name with the `EXT_TEX` macro through snprintf and allocates it from the me... | C |
| `0x700058c608` | name-keyed asset lookup at `+0xd18` under a thread mutex | I |
| `0x700058c768` | second name-keyed lookup at `+0xd18`, skipping when flag bit 3 set | I |
| `0x700058c8c0` | lookup variant reading flag byte `+0x69` and key list at `+0xd18` | I |
| `0x700058ca60` | container teardown: frees the buffer [`x19+0x30`, `+0x38`), resets `+0x38` and clears the ownership fla... | I |
| `0x700058cb58` | resolves a texture path with sprintf plus the `EXT_TEX` macro, allocates the aligned buffer, chec... | C |
| `0x700058cdd4` | one-time (`__cxa_guard`) setup of the texture-path helper: sprintf's the `EXT_TEX` name and caches it | C |
| `0x700058cec0` | copies up to `0xff` characters into a stack buffer, then `f_70013e72e0` | I |
| `0x700058cf60` | creates an asset record: operator new then `f_70005bf000` construction | I |
| `0x700058d0f0` | `std::vector` reserve/grow: compares the requested count with (end-start)/8 and allocates through o... | I |
| `0x700058d1cc` | 4-byte trampoline into `f_70005ce554`, a routine outside this batch | I |
| `0x700058d1d0` | 4-byte trampoline into `f_70005ce590`; called from the PBRReflectionDirTexture path | I |
| `0x700058d1d4` | trampoline into `f_70005ce00c`; used by the texture loader, face-cache and Not Loaded paths | I |
| `0x700058d1d8` | trampoline into `f_70005ce1b0`; 8-byte body with 1 trap site | I |
| `0x700058d1e0` | loads a named asset: inserts into the map, tail `f_70005c4090` | I |
| `0x700058d408` | releases a cached asset entry, freeing its storage | I |
| `0x700058d558` | builds a scratch texture pool from the caller's request | I |
| `0x700058d770` | trampoline into `f_70005d14d0`, the two-string concatenator | C |
| `0x700058d774` | 4-byte trampoline into `f_70005d0860`; used by libwebp and the flood-fill path | I |
| `0x700058d778` | 4-byte trampoline into `f_70005cef54`; only caller is `f_70005d0860` | I |
| `0x700058d77c` | trampoline into `f_70005d0b48`, shared by the texture loader, logo and face-cache paths | I |
| `0x700058d780` | 4-byte trampoline into `f_70005cda20`; called from `f_70005ce5cc` | I |
| `0x700058d784` | name-keyed asset lookup with memcmp, defaulting to the string at `+0xbd5` | I |
| `0x700058d900` | 4-byte trampoline into `f_70012b34a4`; called from `0x70000075e0` | I |
| `0x700058d904` | trampoline into `f_70005ce76c`, the shared helper behind the stadium-load and texture-loader paths | I |
| `0x700058d908` | builds a `std::string` from `x1` but substitutes the `NONAME` literal when `x1` is null | C |
| `0x700058d920` | case-insensitive search of the asset list by name | I |
| `0x700058dcc0` | case-insensitive lookup comparing the key at `+0x8` | I |
| `0x700058dfe0` | copies a name into a stack buffer then calls `f_70013e72e0` | I |
| `0x700058e0e0` | linear search of the vector at `+0x30` for pointer `x1` | I |
| `0x700058e120` | case-insensitive compare using toupper, tail `f_70005cd6c0` | I |
| `0x700058e274` | 4-byte trampoline into `f_70005cd6c0`; called from `0x70019df1d4` | I |
| `0x700058e278` | bounds-checked index into the vector at `+0x30`, tail `f_70005cd9cc` | I |
| `0x700058e2ac` | vector size getter: returns (end - start) >> 3 for the pair at `+0x30` | I |
| `0x700058e2bc` | trampoline into `f_70005cd9cc`; called from the loadscreen-wait path | I |
| `0x700058e2c0` | looks up an asset by name after copying up to `0xff` characters | I |
| `0x700058e7a8` | dereferences the first element: returns the pointer stored at `[x0+0x30]` | I |
| `0x700058e7b4` | bounds-checked operator[] on the vector at `+0x30`, returning 0 for a negative or oversized index | I |
| `0x700058e7dc` | returns element `x1` of the vector at `+0x30`, else zero | I |
| `0x700058e804` | sets or clears flag bit 5 at `+0x68` from `x1` | I |
| `0x700058e830` | takes the maximum of three arguments, adds 1, tail `f_70005ce3b0` | I |
| `0x700058e880` | linear search of the 8-byte elements at `+0x30` for the value `x1`; returns the element or 0 | I |
| `0x700058e8b8` | trampoline into `f_70005ce3b0`; called from the `AliasTemp` texture path | I |
| `0x700058e8bc` | 4-byte trampoline into `f_70005d1858`; called from `0x70016b7c0c` | I |
| `0x700058e8c0` | returns the first element of the container from `f_70005cf380` | I |
| `0x700058e8e0` | trampoline into `f_70005cf380`, the heavily used helper behind the loading-screen paths | I |
| `0x700058e8e4` | trampoline into `f_70005d0d30`; called from the stadium field-logo renderer | I |
| `0x700058e8e8` | branches on the mode at `+0xc70`, building or freeing an entry | I |
| `0x700058ea80` | `TemplateSetCache` lookup and insert under mutex, allocating entries | I |
| `0x700058edb0` | lazily creates the `TemplateSetCache` hash map, sizing it with `std::__next_prime` and caching it a... | C |
| `0x700058f064` | inserts a set entry into the cache at `+0xd78` under mutex | I |
| `0x700058f314` | cache lookup with rehash and insert at `+0xd78` under mutex | I |
| `0x700058f7a4` | empty function, 5 lines: prologue and return only (2 callers) | I |
| `0x700058f7a8` | returns zero | I |
| `0x700058f7b0` | reallocates a hash bucket array, requiring a size multiple of 8 | I |
| `0x700058fa10` | hashes a key (byte and 8-byte field) and compares with memcmp | I |
| `0x700058fc40` | hash-combines key words: switches on length `0x20`, `0x10` or 9 | I |
| `0x7000590090` | grows the hash table with `__next_prime` and reinserts nodes | I |
| `0x7000590500` | bit-counts two hash words, then frees three allocations | I |
| `0x7000590654` | `std::vector` length_error path at this`+0x4c0` (`vector` tag), no tail call; 28-byte body with 2 traps | C |
| `0x7000590670` | `std::vector` growth: new capacity = size/8 + 1, allocates with operator new, aborts on overflow vi... | C |
| `0x7000590790` | `std::thread` launch helper: allocates the `0x10`-byte state, starts the thread and memsets the bookk... | C |
| `0x700059093c` | deleting destructor: tail-calls free on the object at `x0` (vtable `0x7002183f88` slot 1) | C |
| `0x7000590940` | empty function, 5 lines: prologue and return only (vtable `0x7002183f88` slot 2) | I |
| `0x7000590944` | deleting destructor of the twin vtable `0x7002183fb0` slot 1: tail-calls free | C |
| `0x7000590948` | empty function, 5 lines: prologue and return only (vtable `0x7002183fb0` slot 2) | I |
| `0x700059094c` | empty function, 5 lines: prologue and return only (vtable `0x7002183f88` slot 0) | I |
| `0x7000590950` | deleting destructor: tail-calls free (vtable `0x7002183fd8` slot 1) | C |
| `0x7000590954` | unreachable trap stub, 2 `rt_udf` sites, 12-byte body in vtable `0x7002183fd8` slot 2 | I |
| `0x7000590960` | thread teardown: clears the tls pointer and frees the thread struct | I |
| `0x70005909c0` | condition-variable wait loop under the mutex, raising `std::__throw_system_error` for an unlocked u... | C |
| `0x7000590c54` | `std::string` length_error path: advances to this`+0x73b` and calls `__throw_length_error` with the... | C |
| `0x7000590c70` | vtable slot 192: seeds a `0x18`-byte record from [`+0xcb0`]`+0x10` into [`+0xd18`] and clears the `+0x50`/+... | I |
| `0x7000590ce0` | `SCREAM` audio voice setup (712 lines): reads the fade-in offset and synth parameters, then dispatc... | C |
| `0x7000591760` | twin of `0x7000590ce0`: identical 712-line `SCREAM` voice setup, but tail-calls `f_70005b1220` instead | C |
| `0x70005921e0` | registers this`+0x350` in the thread-local slot `0x11c0` | I |
| `0x7000592220` | `SCREAM` audio: fills the descriptor at `+0x20`..`+0x38` and registers it through `f_700055df00` using th... | C |
| `0x7000592434` | clears state by tail-calling `f_70005b05e0` with `x0` through `x3` all zero | I |
| `0x7000592448` | computes a float: 16-bit field `+0xa` scaled by the byte `+0x8` | I |
| `0x70005924a8` | extracts a masked bitfield from `LD32[x1+index]` and adds `+0x4` | I |
| `0x7000592500` | loops over `x4` entries, flushing each through `f_70005a1700` | I |
| `0x70005925d0` | returns constant 0xf | I |
| `0x70005925e0` | returns constant `0x2f` | I |
| `0x70005925f0` | returns constant `0x21` | I |
| `0x7000592600` | vtable slot 193 teardown: destroys the sub-objects at `+0x350`, releases [`+0xfd0`] and tails to f_70... | I |
| `0x7000592650` | creates the `Display Engine` object: `0x90`-byte allocation registered through `f_7000574620`, handle... | C |
| `0x7000592b30` | virtual thunk: dispatches method `+0x38` of the object at [`+0xbf8`], doing nothing when it is null | I |
| `0x7000592b50` | selects a job (`x0` or `+0xde0`), stores it at `+0x780` and `+0xda8` | I |
| `0x7000592b90` | ends a frame: waits on the kick then frees the job lists | I |
| `0x7000592d10` | submits a command through the vtable at `+0xbf8` | I |
| `0x7000592dc0` | brings up the kick path: sets byte `+0x94c`, then runs `f_700058a9f0`, `f_700059f480`, `f_700059f520` and... | I |
| `0x7000592e70` | waits for the display kick, then releases with `f_70005a1d20` | C |
| `0x7000592ef0` | queues a job pointer into the array at `+0xda0`, maximum 8 | I |
| `0x7000592f30` | pops a queued job (count `+0xbf0`) and calls its slot `+0x48` | I |
| `0x7000592f60` | virtual thunk: dispatches method `+0x50` of the object at [`+0xbf8`] | I |
| `0x7000592f80` | virtual thunk: dispatches method `+0x48` of the object at [`+0xbf8`] | I |
| `0x7000592fa0` | dispatches virtual slot `+0x38` on the object at `+0xbf8` | I |
| `0x7000592ff0` | destructor: installs vtables from `+0xd90` and frees member `+0x80` | I |
| `0x7000593030` | deleting destructor calling free and virtual delete slot `+0x70` | I |
| `0x7000593078` | vtable slot 4 thunk: forwards the 32-bit id at `+0x54` to the `+0x68` virtual method | I |
| `0x700059308c` | vtable slot 5 thunk: forwards the id at `+0x54` to the `+0x70` virtual method | I |
| `0x700059309c` | unlocks, broadcasts the condition and forwards to slot `+0x18` | I |
| `0x7000593170` | moves the object to the current thread, storing ids at `+0x1c`/`+0x54` | I |
| `0x7000593238` | vtable slot 8: reports whether the member pointer at `+0x88` is non-null | I |
| `0x7000593248` | vtable slot 9: returns the pointer at [[`+0x88`]`+0x10`], or 0 when `+0x88` is null | I |
| `0x7000593260` | vtable slot 10: returns the id at [`+0x88`]`+0x1c`, falling back to this`+0x54` when `+0x88` is null | I |
| `0x700059327c` | vtable slot 11: stores `x1` at [`+0x88`]`+0x1c` when `+0x88` is set | I |
| `0x700059328c` | vtable slot 12: stores `x1` in the 32-bit id at `+0x54` | I |
| `0x70005932a0` | waits on the thread mutex and signals the waiters | I |
| `0x7000593494` | tries to lock the thread object, using argument `x1` | I |
| `0x70005935d0` | vtable slot 15: resets the sub-object at `+0x28` and dispatches the owner's `+0x38` virtual method | I |
| `0x7000593670` | broadcasts, then reports whether the waiter owner matched | I |
| `0x70005937f0` | secondary-base destructor: writes vtables at `-0x8`, frees `+0x78` | I |
| `0x7000593830` | deleting destructor for the secondary base, tail `f_70000001d0` | I |
| `0x7000593880` | deleting destructor stub: tail-calls free (vtable `0x7002184120` slot 1) | C |
| `0x7000593890` | vtable slot 194: destroys the block at `+0x7d0` and clears the `0x18`-byte record at `+0xc00` | I |
| `0x70005938e4` | allocates and constructs a graphics object via operator new and `f_7000593a60` | I |
| `0x7000593a60` | constructor: sets flags `+0x98`, `+0x9c`, `+0xd4` and allocates arrays | I |
| `0x7000593c70` | allocates a block and records its size at `+0x98` under mutex | I |
| `0x7000593e2c` | returns a block to the pool via `f_7000593f8c` | I |
| `0x7000593f8c` | unlinks a block under the mutex at `+0x2c`, then frees it | I |
| `0x7000594088` | allocates and records a second counter at `+0xd0` under mutex | I |
| `0x7000594244` | returns a fresh or existing block, storing it at pointer `x23` | I |
| `0x7000594420` | walks the free list under the mutex at `+0xe0` | I |
| `0x7000594530` | validates a block header and decrements its use count at `+0x30` | I |
| `0x7000594670` | walks the free list under the mutex at `+0xe8` | I |
| `0x70005947a0` | validates a block and decrements the count at `+0x30` | I |
| `0x70005948e0` | allocates memory with `MemAlign` and inserts the block under mutex | C |
| `0x7000594a70` | copies descriptor fields `+0x60` and `+0x2c` into a record at `+0x10` | I |
| `0x7000594ac0` | decrements the refcount halfword at `+0x1c`, releasing at zero | I |
| `0x7000594b10` | allocates a pool block and validates it via `f_70005947a0` | I |
| `0x7000594cdc` | decrements the counter at `+0x14`, releasing when it reaches zero | I |
| `0x7000594d40` | large pool allocation: an array via operator new[] under mutex | I |
| `0x70005952fc` | allocates an array from the graphics pool with operator new[] | I |
| `0x7000595460` | pool allocation with retry through `f_7000594088` and counter `+0xd0` | I |
| `0x7000595770` | grows a vector of 16-byte elements, tail `f_70005958fc` | I |
| `0x70005958fc` | `std::vector` length_error path at this`+0x4c0`, tail into `f_7000595910` | C |
| `0x7000595910` | second vector-grow helper of 16-byte elements, tail `f_7000595a9c` | I |
| `0x7000595a9c` | `std::vector` length_error path at this`+0x4c0`, second hop to `f_7000595ab0` | C |
| `0x7000595ab0` | initialises a hash set: zeroed buckets, capacity 7 | I |
| `0x7000595c70` | keyed insert into the set under a thread mutex at `+0xc90` | I |
| `0x7000595e50` | destructor: installs the vtable and destroys the handle map | I |
| `0x7000596050` | insert or erase in the map at `+0xc90` under mutex | I |
| `0x7000596238` | deleting destructor: `f_7000595e50` then free | I |
| `0x700059625c` | guarded dispatch to `f_70005962b0` under the mutex at `+0x80` | I |
| `0x70005962b0` | rebuilds the texture cache at `+0xa0a0`, releasing stale entries | I |
| `0x70005965f0` | inserts a texture record: finds via `f_7000599330`, then `f_70005994b0` | I |
| `0x7000596880` | removes stale texture entries through `f_70005c009c` and `f_70005bffa4` | I |
| `0x7000596aa0` | inserts a texture entry under the mutex at `+0x80` | I |
| `0x7000596e80` | releases a texture handle reference when it is non-null | I |
| `0x7000597060` | releases a texture: compares handles and clears the slot | I |
| `0x7000597190` | adds a name-keyed entry to the map at `+0x80` | I |
| `0x7000597278` | second keyed insert that reuses a freed map node | I |
| `0x700059755c` | creates the hash set at `+0x1d0` and allocates its storage | I |
| `0x7000597710` | inserts or overwrites a map entry, moving existing nodes | I |
| `0x7000597b48` | empty function, 5 lines: prologue and return only (vtable `0x70021841a8` slot 2) | I |
| `0x7000597b4c` | empty function, 5 lines: prologue and return only (vtable `0x70021841a8` slot 4) | I |
| `0x7000597b50` | rebuilds the bucket array of a hash set via `f_7000597db0` | I |
| `0x7000597db0` | handle-table walker: iterates the registry through `f_7000598390`/`f_7000598770`/`f_70005988b0` and dis... | I |
| `0x7000598390` | relinks a bucket node, comparing texture handles first | I |
| `0x7000598580` | second relink variant starting from the node at `+0x8` | I |
| `0x7000598770` | unlinks a node and clears the head pointer | I |
| `0x70005988b0` | detaches a node and hands it to the caller at `+0x18` | I |
| `0x70005989e0` | moves a range of 8-byte nodes using `f_7000598d80` comparisons | I |
| `0x7000598d80` | compares two node keys and swaps their contents | I |
| `0x7000598ec0` | unlinks and destroys a texture node, releasing its handle | I |
| `0x7000599000` | rebalances nodes when the count `x2` is at least 2 | I |
| `0x7000599170` | second rebalance helper guarded by `x3` at least 2 | I |
| `0x7000599330` | finds the node whose key matches `LD64[x1]` | I |
| `0x70005994b0` | grows the texture hash table with `__next_prime` and inserts | I |
| `0x7000599880` | inserts a node into a bucket chain, marking it occupied | I |
| `0x70005999e0` | hash lookup: `f_700058fc40` then memcmp of the key | I |
| `0x7000599c10` | same hash-and-memcmp lookup used by the second insert path | I |
| `0x7000599e40` | grows the map through `__next_prime` and `f_700059a2d0` rehash | I |
| `0x700059a2d0` | reallocates the bucket array for a map of 8-byte nodes | I |
| `0x700059a530` | large inlined bucket-chain walk and node insert | I |
| `0x700059a690` | NVN device bring-up: resolves the `nvnDevice` entry points, builds and initialises the device, stor... | C |
| `0x700059e114` | frees a node payload pointer, storing it first at `x8+0x8` | I |
| `0x700059e12c` | tail-calls `f_7000573e20` with the object offset by `+0xe0` (a sub-object destructor) | I |
| `0x700059e140` | handles kick completion and clears the fields at `+0x14` and `+0x1c` | C |
| `0x700059e780` | vtable slot 195: resets the draw record at `+0xdb8` and recycles the `KickCompletion`/... | C |
| `0x700059e9d0` | returns this`+0x738` | I |
| `0x700059e9e0` | returns this`+0x760` | I |
| `0x700059e9f0` | loads a render job by name into `+0x380` after flushing | I |
| `0x700059ebd0` | getter: returns the byte at this`+0xc58` | I |
| `0x700059ebe0` | locks the job list at `+0xc58+0x190` through a thread mutex | I |
| `0x700059ed00` | filters and inserts a render job into the list at `+0xcd0` | I |
| `0x700059ef30` | runs a render pass: resets the `+0x8e8` counters and submits jobs | I |
| `0x700059f1f0` | runs the pass only when the flag at `+0xc5c` is set | I |
| `0x700059f440` | returns the current render job at `+0xcd0` after flushing | I |
| `0x700059f480` | ensures the object at `+0x380` exists, tail `f_70005aa190` | I |
| `0x700059f520` | same guard for `+0x380`, submitting via `f_70005a7b00` | I |
| `0x700059f5c0` | grows the vector at `+0xdb8` with operator new | I |
| `0x700059f7f0` | returns this`+0x870` | I |
| `0x700059f800` | system graphics init: sets the performance configuration, enables the file data cache, resolves N... | C |
| `0x70005a08e0` | allocator shim: `MemAlign` on the pool at `+0xf08` | C |
| `0x70005a0910` | deallocator shim: frees from the pool at `+0xf08` | I |
| `0x70005a0930` | reallocation shim choosing `f_700055aff0` or `f_700055afd0` | I |
| `0x70005a0960` | applies a performance-mode change, reading bytes at `+0xc55` | C |
| `0x70005a0aa0` | searches the list at `+0xdb8` for the range `x0` to `x0`+`x1` | I |
| `0x70005a0b00` | kick submission: takes the descriptor at `x2`, calls `f_70005a1100` and `f_70005aa190`, then starts the... | C |
| `0x70005a0c90` | maps quality level `x0` to a setting and calls `f_70005a0960` | I |
| `0x70005a0d20` | for `x1` at least 1, releases entries from the list at `+0x178` | I |
| `0x70005a0de0` | same loop over the entries at `+0x180` | I |
| `0x70005a0ea0` | virtual thunk: re-dispatches on the object at `x0+0xfc8` through the table at [`+0x1c0`], passing `x0`... | I |
| `0x70005a0ec0` | polls `nn::oe::TryPopNotificationMessage` for performance-mode changes (msg `0x1f`) and stores the ne... | C |
| `0x70005a0fc0` | getter: returns the pointer at this`+0xcd8` | I |
| `0x70005a0fd0` | getter: returns the pointer at this`+0x940` (the display depth buffer slot) | I |
| `0x70005a0fe0` | returns slot `+0x138` of the two-entry table when `x0` <= 1 | I |
| `0x70005a1010` | returns slot `+0x148` of the same two-entry table | I |
| `0x70005a1040` | stores `x1` in table slot `+0x138` for index `x0` | I |
| `0x70005a1060` | stores `x1` in table slot `+0x148` for index `x0` | I |
| `0x70005a1080` | picks the frame slot (bit 0 of `+0x18`), tail `f_70005a70d4` | I |
| `0x70005a10a0` | same slot selection, tail `f_70005a71b4` | I |
| `0x70005a10c0` | returns this`+0x8f0` | I |
| `0x70005a10d0` | indexes per-view records: `+0xc88` + `x0`*`0x211a70` + flag*`0x18d38` | I |
| `0x70005a1100` | consumes the pending job and copies the flag `+0x728` into `+0x729` | I |
| `0x70005a1250` | getter: returns the byte at this`+0x729` | I |
| `0x70005a1260` | setter: stores the low byte of `x0` at this`+0x728` | I |
| `0x70005a1270` | sets the flag words `+0x72c` and `+0x730` from float comparisons | I |
| `0x70005a12a0` | picks a system by `x2` bit 0 and dispatches its `+0xe18` slot | I |
| `0x70005a12e0` | virtual thunk: dispatches the method at [`+0xe18`] on the sub-object at `x0+0xc08` | I |
| `0x70005a1300` | calls the null hook `f_700058a8b0` then the submit `f_70005a1330` | I |
| `0x70005a1330` | ends a kick: frees the kick's resources, logs the end-kick and hang messages, then tails to f_700... | C |
| `0x70005a1700` | starts a kick (179 callers): logs the start-kick number, records the marker via `f_70005a2730` and... | C |
| `0x70005a19b0` | clamps a requested kick slot against the counter at `+0xc68` and logs the hang warning when the rin... | C |
| `0x70005a1a90` | ring-slot helper: tests the kick counter at `+0xc68`, warns when it is exhausted, then works on thi... | C |
| `0x70005a1b70` | getter: returns the 32-bit kick counter at `+0xc68` (45 callers) | I |
| `0x70005a1b80` | getter: returns the 32-bit field at this`+0xc74` | I |
| `0x70005a1b90` | tail-calls `f_70005a4730` with this`+0x8f0` and zero arguments | I |
| `0x70005a1ba0` | resets the sub-object at `+0x8f0` by tail-calling `f_70005a4730` with zeroed arguments | I |
| `0x70005a1bbc` | clamps an index to 7 and submits via `f_70005af13c` and `f_70005a7b00` | I |
| `0x70005a1d20` | clears the busy flags `+0x728` and `+0x94c`, releasing the kick | I |
| `0x70005a1da0` | submits a kick through the command context: ring check at `+0xc68`, `f_70005a1700` then finish in f_7... | C |
| `0x70005a1f50` | takes the mutex at `+0xcd0+0x118` and signals the job list | I |
| `0x70005a2070` | returns zero | I |
| `0x70005a2080` | returns zero | I |
| `0x70005a2090` | empty body; returns without touching state | H |
| `0x70005a20a0` | empty body; returns without touching state | H |
| `0x70005a20b0` | empty body; returns without touching state | H |
| `0x70005a20c0` | empty body; returns without touching state | H |
| `0x70005a20d0` | maps the key at `+0x8f0` to a table entry, upper 32 bits | I |
| `0x70005a2100` | empty body; returns without touching state | H |
| `0x70005a2110` | creates Display Engine and System Graphics once, guarded by `+0xc48` | C |
| `0x70005a2170` | empty body; returns without touching state | H |
| `0x70005a2180` | empty body; returns without touching state | H |
| `0x70005a2190` | builds the texture table at `+0x38` once, guarded by an atomic flag | I |
| `0x70005a25e0` | kick-completion bookkeeping: registers/unregisters the current thread and links the `FluxDependenc`... | C |
| `0x70005a2730` | records the calling thread for a kick: takes `+0xc90` and `nn::os::GetCurrentThread`, then unregister... | C |
| `0x70005a286c` | `std::vector` length_error path at this`+0x4c0`, tail into `f_70005a2880` | C |
| `0x70005a2880` | display-list builder: loops over `0x18`-byte entries calling `f_70005a37b0` and `f_70005a3c40` (971 ops... | I |
| `0x70005a37b0` | sorts a range of 16-byte records using `f_70005a3c40` | I |
| `0x70005a3c40` | compares keys and swaps two records during the sort | I |
| `0x70005a3dc0` | creates the depth buffer and post-resolve display targets, then submits | C |
| `0x70005a4120` | sets up the display buffers: stores width/height at [`+0xcd0`]`+0x28` and creates the colour/depth di... | C |
| `0x70005a4654` | rebuilds the post-resolve target and resubmits the frame | C |
| `0x70005a4730` | submits the frame: reads count at `+0x2308` and dispatches per target | I |
| `0x70005a4ba8` | creates the render targets `MainRenderTarget`, `DepthTarget` and the `PostResolveTarget` pair, st... | C |
| `0x70005a5370` | returns table entry 0 or 1 from `+0xde8` based on `x1` | I |
| `0x70005a5388` | returns entry min(`x1`,4) of the table at `+0xdf0` | I |
| `0x70005a53a8` | initialises a `0x22c8`-byte frame-display object and its targets | I |
| `0x70005a57fc` | zeroes the `0x28`-byte draw-item header at `x0` (`+0x0`, `+0x8`, `+0x10`, `+0x20`) | I |
| `0x70005a5810` | releases a shader-cache entry at `+0x10` after `f_70005a5860` | I |
| `0x70005a5860` | releases a shader program, freeing the objects under `+0x9c0` | I |
| `0x70005a5c10` | builds a pass/shader name with sprintf, memcpys it into a new buffer and registers it through f_7... | C |
| `0x70005a62f0` | grows a vector of 8-byte elements and copies its entries | I |
| `0x70005a63d0` | allocates and formats a two-part resource name from the entry at `+0x9c0` using `MemAlign` on the cur... | C |
| `0x70005a691c` | returns a vector element by index after a sign check | I |
| `0x70005a6970` | case-insensitive name lookup over an array, returns match or 0 | C |
| `0x70005a6bf0` | bounds-checks index `x1` against vector at `+0x10`, returns element | I |
| `0x70005a6c18` | three-level lookup with `0x18` stride, returns pointer at `+0x10` | I |
| `0x70005a6c40` | case-insensitive three-level lookup, returns int field at `+0xc` | C |
| `0x70005a6fec` | getter: returns the 32-bit field at [`[x0]+0xc`] | I |
| `0x70005a6ff8` | reads int at `+0x8` of `0x18`-stride entry indexed by `x1` | I |
| `0x70005a7010` | reads int at `+0x8` of `0x18`-stride entry indexed by `x1`,`x2` | I |
| `0x70005a7030` | reads pointer at `+0x10` through three `0x18`-stride indexes | I |
| `0x70005a7058` | two-level lookup, adds `0x4c0` then calls `f_700000e650` | I |
| `0x70005a7080` | `std::vector` length_error path at this`+0x4c0`, tail into `f_70005a7094` | C |
| `0x70005a7094` | stores `x8` and clears a thread-local slot at tpidr`+0x11c8` | I |
| `0x70005a70d4` | operates on the thread-local block at tpidr`+0x11d0` | I |
| `0x70005a71b4` | reads the thread-local object at tpidr`+0x11d0` and its head | I |
| `0x70005a726c` | unlinks the pointer read from `x0` then frees it | C |
| `0x70005a7284` | second unlink-and-free pair: stores next then frees node | C |
| `0x70005a729c` | builds a resource using memory-pool and graphics-pool allocators | I |
| `0x70005a7690` | chooses command-buffer or control-memory allocator by mode | C |
| `0x70005a76c0` | returns a command buffer's memory: reads the allocator at `+0xd00`/`+0xd38`, logs the free line and r... | C |
| `0x70005a78a0` | frees a control plus command buffer pair, gated on bytes `+0x150`/`+0x151`, logging its own free line | C |
| `0x70005a7b00` | virtual dispatch through the object vtable pointer at `+0xd98` | I |
| `0x70005a7ba4` | updates the quad constant buffer via `f_70005a2190` then dispatches | I |
| `0x70005a7d44` | dumps a command buffer to a numbered .bin file through the file vtable at `+0xd98`, copying the dat... | C |
| `0x70005a8020` | large command-buffer build path calling `f_70005a10c0` | I |
| `0x70005a82f0` | allocates a command buffer from the pool at `+0xd00` and logs the alloc line with its size | C |
| `0x70005a85e0` | allocates the control-memory half of a command buffer and logs the matching alloc line | C |
| `0x70005a88b4` | copies data with memcpy then virtual-dispatches via `+0x908` | C |
| `0x70005a8a80` | virtual thunk: calls the method at [`+0x908`] with the object loaded from `[x0]` | I |
| `0x70005a8a94` | sets byte flag at `+0x10` then calls virtual slot `+0x9d0` | I |
| `0x70005a8af0` | virtual thunk: dispatches through [[`+0xac0`]] on the object loaded from `[x0]` | I |
| `0x70005a8b04` | virtual thunk: calls the method at [`+0x970`] with the object loaded from `[x0]` | I |
| `0x70005a8b18` | virtual thunk: dispatches through [[`+0x9d0`]] on the object loaded from `[x0]`, passing three arguments | I |
| `0x70005a8b30` | copies command-buffer bytes with memcpy then tail-calls `f_70005a8df0` | C |
| `0x70005a8ddc` | `std::vector` length_error path at this`+0x4c0`, tail into `f_70005a8df0` | C |
| `0x70005a8df0` | zeroes quadwords at `+0x90`, `+0x98`, `+0xa0` during teardown | I |
| `0x70005a8e4c` | allocates a `0x230`-byte object, zeroes tail, stores at `+0x8` | C |
| `0x70005a8eb4` | vtable slot 10: frees the command buffer at `[x0+0x8]` through `f_70005a76c0` and returns 0 | C |
| `0x70005a8ed0` | empty function, 5 lines: prologue and return only (vtable `0x70021841e0` slot 11) | I |
| `0x70005a8ed4` | empty function, 5 lines: prologue and return only (4 callers) | I |
| `0x70005a8ed8` | creates the `FastClearCompute` and `SingleThreadClearCompute` programs via `f_70005a6c40` and cache... | C |
| `0x70005a8f30` | empty stub, no operations in the body | H |
| `0x70005a8f40` | destructor releases children then frees, uses `+0x107000` region | C |
| `0x70005a8fb8` | empty function, 5 lines: prologue and return only (vtable `0x70021841e0` slot 2) | I |
| `0x70005a8fbc` | empty function, 5 lines: prologue and return only (vtable `0x70021841e0` slot 3) | I |
| `0x70005a8fc0` | unreachable trap stub: 16-byte body with 3 `rt_udf` sites in vtable `0x70021841e0` slot 4 | I |
| `0x70005a8fd0` | constructor: installs the vtable from [`+0xfa0`]`+0x10` and builds the sub-object at this`+0x109000`+0x... | I |
| `0x70005a9070` | frees every node in the list reached from `+0x10` | C |
| `0x70005a90c4` | allocates a `0x230`-byte object and forwards to `f_70005a78a0` | C |
| `0x70005a916c` | vtable slot 11: relinks the node (`x1+0x8` and `+0x158`), logs the `InitializeFrom` line and dispatches... | C |
| `0x70005a91ec` | vtable `0x700215e5b8` slot 10: stub returning 0 | I |
| `0x70005a91f4` | vtable slot 12: resets the allocator block at this`+0x108000+0xf58` with the null labels and frees... | C |
| `0x70005a92ec` | calls `f_70005a0aa0` on crowd sub-object at `+0xaa8` | I |
| `0x70005a9360` | empty function, 5 lines: prologue and return only (caller is the dispatch-dimension helper) | I |
| `0x70005a9364` | returns the constant 4 (a small enum/count query used by the crowd texture resources) | I |
| `0x70005a936c` | returns the constant 4; the same const helper, called from the `RenderProbeControl` path | I |
| `0x70005a9374` | virtual call on `+0x8` sub-object via `+0xcb0`, argument 2 | I |
| `0x70005a93ac` | virtual call on `+0x8` sub-object via `+0xcb0`, argument 1 | I |
| `0x70005a93e4` | virtual call on `+0x8` sub-object via `+0xcb0`, argument 8 | I |
| `0x70005a941c` | dispatch-dimension variant: virtual call with argument 8 | I |
| `0x70005a9454` | virtual call with argument 8, stores result at `+0x50` | I |
| `0x70005a948c` | loads the clear and copy compute programs (`Clear`, `Clear_FP32`, `DummyPrograms`,... | C |
| `0x70005a9654` | converts two colour components with powf and packs them | C |
| `0x70005a9810` | empty function, 5 lines: prologue and return only (1 caller `0x70011f9430`) | I |
| `0x70005a9814` | empty function, 5 lines: prologue and return only (1 caller `0x70011f95f0`) | I |
| `0x70005a9818` | loads a probe texture via `f_70005a0aa0`, clears `+0x1a8` | I |
| `0x70005a9960` | full-screen quad pass: binds the quad constant buffer, issues the draw via `f_70005a8b18` and resto... | C |
| `0x70005a9fe4` | render-state setup calling `f_70005ac470` and `f_70005ad1e0` | I |
| `0x70005aa0d4` | virtual call via `+0xcb0` with argument `0x12` | I |
| `0x70005aa10c` | second virtual call site via `+0xcb0` with `0x12` | I |
| `0x70005aa144` | virtual call through the sub-object vtable at `+0xc90` | I |
| `0x70005aa190` | updates the `+0x108000` region, delegating to `f_70005af040` | I |
| `0x70005aa510` | issues a quad draw through `f_70005a9960` (quadConstBuffer) | C |
| `0x70005aa8d0` | constructs a mutex-guarded container with thread-local destructor | C |
| `0x70005ab440` | container variant reading entry count at `+0x118` under mutex | I |
| `0x70005abe10` | tears down graphics-pool objects while holding a shared mutex | I |
| `0x70005ac140` | second teardown variant over the `+0xd00` state block | I |
| `0x70005ac470` | rebuilds container entries via `f_70005aa8d0` and `f_70005ab440` | I |
| `0x70005ac890` | compares entries by key at `+0x4` after calling `f_70005a7b00` | I |
| `0x70005aca00` | insert/erase path calling `f_70005aa8d0` and `f_70005ab440` | I |
| `0x70005acd30` | destructor storing a vtable-derived pointer at +0 then freeing | C |
| `0x70005acdc8` | registers the object in render state and stores it via TLS | I |
| `0x70005ace28` | clears thread-local flag, returns bit test of `+0x208` field | I |
| `0x70005ace7c` | empty function, 5 lines: prologue and return only (vtable `0x7002184250` slot 4) | I |
| `0x70005ace80` | vtable slot 6: ORs `x1` with the inverse of bit `0x10` of the byte at this`+0x109a08` | I |
| `0x70005acea0` | tests a bitfield at `+0x80` and branches on its flags | I |
| `0x70005ad1e0` | tests flag at `+0xd44+0x401` then calls `f_70005adc60` | I |
| `0x70005ad300` | copies a hash table, sizing buckets with `__next_prime` | C |
| `0x70005ad670` | allocates 8-aligned bucket storage and constructs entries | C |
| `0x70005ad8d0` | fills a `0xf4`-byte record with `0x01` bytes then clears `+0xf4` | I |
| `0x70005adb6c` | clears the 32-bit field at `+0xf4` | I |
| `0x70005adb80` | copies `0xf4` bytes of record state with memcpy | C |
| `0x70005adc60` | per-entry processing loop calling `f_70005aec30` and `f_70005aed84` | I |
| `0x70005aec30` | virtual call via vtable `+0x730` on the `+0xb0c` member | I |
| `0x70005aed84` | indexes elements by `x1`*8 then calls `f_70005a7b00` | I |
| `0x70005aef30` | empty function, 5 lines: prologue and return only (caller `0x70005a2110`) | I |
| `0x70005aef34` | copy-constructs a `0x138`-byte record, zeroing padding fields | I |
| `0x70005aefa8` | copies record fields up to `+0x118` and clears byte `+0x149` | I |
| `0x70005af014` | virtual call on `+0x88` member when flag at `+0x148` set | I |
| `0x70005af040` | tests byte at `+0x149` then delegates to `f_70013e72e0` | I |
| `0x70005af13c` | maps code `0x25`..`0x9a` through a byte table at `+0x9e2` | I |
| `0x70005af2f8` | resolves a display target, returns format `0x10` or `0x100` | I |
| `0x70005af4c4` | zeroes the `0x40`-byte block at `x0` (`+0x0`, `+0x10`, `+0x20`, `+0x30` pairs) | I |
| `0x70005af4d8` | maps the enum in `x0` to a size: `0x100` when `x0` == 3, otherwise `0x10` | I |
| `0x70005af4ec` | constant helper returning `0x100` (256) | I |
| `0x70005af4f4` | allocates width*height graphics memory and fills the descriptor | C |
| `0x70005af808` | fills the descriptor at `+0x20`..`+0x38` from `x4`/`x3`/`x2`/`x1` and clears the byte at `+0x38` | I |
| `0x70005af820` | creates a graphics resource: queries `f_70005b6790` then allocates | I |
| `0x70005afb80` | validates enum 1..`0x9b` and loads table entry at `+0xad0` | I |
| `0x70005afba4` | initialises descriptor extents at `+0x20`, `+0x28` and `+0x34` | I |
| `0x70005afbc4` | releases the handle at `+0x20` and frees through the graphics pool | I |
| `0x70005afc68` | allocates graphics memory sized from fields `+0xa38` and `+0xa80` | I |
| `0x70005afe24` | queries `f_70005b6790` and stores the result at `+0x30` | I |
| `0x70005afe4c` | zero-fills a `0x4000`-byte region at `+0x410` | C |
| `0x70005aff88` | constructs the object, clears `+0x48` and memsets a buffer | I |
| `0x70005b04b0` | loops calling `f_700000e16c` over a range ending at `0x7fffc0` | I |
| `0x70005b04f0` | virtual teardown releasing the thread-local object at tpidr`+0x18` | I |
| `0x70005b05e0` | calls `f_70005a1b70` and branches on its low bit | I |
| `0x70005b06a0` | sets a 32-bit flag at `+0x748` indexed by result&1 | I |
| `0x70005b0710` | forwarder: tail-calls `f_70005b0720` with the arguments unchanged | I |
| `0x70005b0720` | GPU-state emission path building a command batch | C |
| `0x70005b0ca0` | second GPU-state command variant, keeps argument at `sp+0x40` | I |
| `0x70005b1220` | `SCREAM` voice dispatch: saves `x6`, calls `f_70005d8be0` then tail-calls `f_70005b0720` with `x5` = the sa... | C |
| `0x70005b1280` | `SCREAM` voice dispatch twin: same body but tail-calls `f_70005b0ca0` instead of `f_70005b0720` | C |
| `0x70005b12e0` | attaches an object at `+0x380` to s_pEngineGraphicsContext | C |
| `0x70005b1390` | iterates the command list at `+0x120`, submits `f_70005b1730` | I |
| `0x70005b15f0` | submits a command with count `x22`*`x1` through `f_70005b1730` | I |
| `0x70005b1730` | command encoder calling `f_700055df00` and `f_700058bd30` | I |
| `0x70005b19d0` | free() shim: tail-calls the allocator's free at `f_70005b2da0` (7741 callers) | C |
| `0x70005b19e0` | nninitStartup: queries memory info, sets the heap size and allocates the memory blocks before the... | C |
| `0x70005b1b90` | forwards to the `nn::mem::StandardAllocator` routine at `f_7001c20e90` with this+0 as `x0` | C |
| `0x70005b1bb0` | null-guarded forwarder to the `nn::mem::StandardAllocator` routine at `f_7001c20ea0` | C |
| `0x70005b1bd0` | starts up the memory pools: `TEX GPU`, `LRU GPU`, `ShaderBank`, `Scratch` and the persistent onio... | C |
| `0x70005b1fa0` | allocates `0x1000` bytes through the allocator at `+0xd00` | I |
| `0x70005b1fb0` | lazily allocates the `0x1000`-byte "`Persistent Onion`" block with memalign and stores it in the po... | C |
| `0x70005b20d0` | copies the pointer at `+0x178` into the `+0xd18` record and allocates the "`Persistent Shader Memory`... | C |
| `0x70005b2290` | releases the "`Global`" pool object held at `+0xdc8` and re-reads the g_currentMemoryPool thread local | C |
| `0x70005b2360` | graphics-pool allocation of the size in `x1` that reports failure through the `MemAlign` message; 3 i... | C |
| `0x70005b2550` | graphics-pool allocation entry taking size `x1` plus `x2`/`x3`, short-circuited by the pointer at `+0xd1`... | C |
| `0x70005b2600` | frees graphics-pool memory sized from the field at `+0xa28` | I |
| `0x70005b27b0` | frees the allocation through the allocator at `+0xd10` | I |
| `0x70005b2810` | aligned allocation from the allocator at `+0xd38` | C |
| `0x70005b2840` | free through the allocator at `+0xd38` | I |
| `0x70005b2860` | allocates aligned memory and registers it with `f_700055aff0` | I |
| `0x70005b29c0` | writes the "`alloc_failed_report.txt`" dump for a failed allocation (strlen, `__cxa_guard`, file cl... | C |
| `0x70005b2bd0` | allocation wrapper reporting failure to `alloc_failed_report.txt` | C |
| `0x70005b2d00` | frees or allocates through the allocator at `+0xd08` | I |
| `0x70005b2da0` | free path through `nn::mem::StandardAllocator` at `+0xd08` | C |
| `0x70005b2e40` | zero-allocates a block then hands it to `f_70005b2860` | I |
| `0x70005b2f20` | 8-line vtable slot 1 thunk whose whole body is a tail call into the allocate path at `0x70005b2860` | I |
| `0x70005b2f30` | empty stub, no operations in the body | H |
| `0x70005b2f40` | second empty stub with no operations | H |
| `0x70005b2f50` | prints allocator statistics and reports a failed allocation | C |
| `0x70005b30a0` | operator new: forwards the requested size straight to the C++ allocator at `0x70005b2bd0` | C |
| `0x70005b30b0` | operator new[]: the array form of the allocator, 634 callers, tail to `0x70005b2bd0` | C |
| `0x70005b30c0` | second operator new entry point in the image, only two call sites, same allocator tail | C |
| `0x70005b30d0` | operator new[] entry with no callers in the image, forwarding to the allocator | C |
| `0x70005b30e0` | free: forwards the block to the `StandardAllocator` free path at `0x70005b2da0` (820 callers) | C |
| `0x70005b30f0` | free alias with no callers, an 8-line tail into the free path `f_70005b2da0` | C |
| `0x70005b3100` | 4-byte free entry point: unconditional tail to the free path, no callers | C |
| `0x70005b3104` | initialises a descriptor: writes 6 to +0, `+0x74`, `+0x81` | I |
| `0x70005b3168` | copies a `0x84`-byte descriptor with memcpy | C |
| `0x70005b3180` | loads a shader-program description and allocates its storage | I |
| `0x70005b35d0` | searches the program array at `+0xc8` by strcmp | C |
| `0x70005b36d0` | frees a buffer from the `+0xd00` pool when `+0x10` set | I |
| `0x70005b3770` | resolves shader attribute and builtin names (`gl_PrimitiveID`, `gl_VertexIndex`,... | C |
| `0x70005b6360` | builds a shader variant, comparing counts at `+0x8` | I |
| `0x70005b64e8` | releases shader buffers via `f_70005b27b0` and `f_70005b2da0` | I |
| `0x70005b6720` | returns element count minus one of vector at `+0xc8` | I |
| `0x70005b6790` | dispatches by the state byte at `+0x10` to codec helpers | I |
| `0x70005b68d0` | builds an NVN shader input layout, matching the named attributes and reporting the `CreateInputLay`... | C |
| `0x70005b7a70` | allocates and fills the shader input-layout attribute array | I |
| `0x70005b7b8c` | inserts an input-layout element, shifting the vector with memmove | C |
| `0x70005b7e00` | destroys input-layout vector storage, deleting its array | C |
| `0x70005b7f70` | null-guarded tail call to free: returns immediately when `x0` is null | I |
| `0x70005b7f7c` | vector length_error throw helper for the `vector` at `x0+0x4c0`, chaining on to `f_70005b7f90` | C |
| `0x70005b7f90` | second link of the `vector` length_error chain: throws for the `vector` at `x0+0x4c0` then tails f_... | C |
| `0x70005b7fa4` | third link of the `vector` length_error chain, reached from the shader parser, tailing `f_70005b7fb8` | C |
| `0x70005b7fb8` | final link of the `vector` length_error chain: throws and returns, no chained tail call | C |
| `0x70005b7fd0` | 3840-byte helper called only from the shader-input parser: walks the layout and frees nodes via f... | I |
| `0x70005b8ed0` | erases one element, freeing its storage | I |
| `0x70005b9200` | destructor walking a container and freeing its nodes | I |
| `0x70005b95a0` | assigns a range, reallocating and moving elements | I |
| `0x70005b98a0` | releases vector storage and reports via `f_700000e650` | I |
| `0x70005b9af8` | single-caller `vector` length_error throw at `+0x4c0` with no chained continuation, terminal throw | C |
| `0x70005b9b10` | grows a hash table, allocating buckets via `__next_prime` | C |
| `0x70005b9e70` | allocates 8-aligned bucket array and constructs nodes | C |
| `0x70005ba0d0` | 3184-byte lookup that compares entry names with strcmp and selects by a float comparison at the tail | I |
| `0x70005bad40` | compares two table entries by their name strings | C |
| `0x70005baec0` | three-way key comparison using strcmp and an int field | C |
| `0x70005bb050` | equality test combining the key comparison helpers | C |
| `0x70005bb2b0` | compares keys then reports mismatch via `f_700000e650` | C |
| `0x70005bb3dc` | vector length_error throw at `+0x4c0` reached from the input-layout builder, chaining to `f_70005bb3f0` | C |
| `0x70005bb3f0` | reserves capacity for 64-byte elements in a vector | I |
| `0x70005bb530` | terminal `vector` length_error throw at `+0x4c0` with three callers, 32-byte body and three traps | C |
| `0x70005bb550` | rebuilds the shader resource list, moving entries with memmove | C |
| `0x70005bb7a0` | 3888-byte walker over `0x18`-stride records: tests 16-bit flags at `+0x6` and calls the `f_70005bc880`... | I |
| `0x70005bc6d0` | walks a tree node calling `f_70005bccd0` | I |
| `0x70005bc880` | swaps two entries in a `0x18`-stride table | I |
| `0x70005bca40` | partitions a small array, delegating to `f_70005bc880` | I |
| `0x70005bccd0` | insertion-sort step using `f_70005bc880`, incrementing an index | I |
| `0x70005bce20` | vtable slot 199: fills the `+0x960` sub-object, storing a 32-bit value at `+0x20` and clearing the +0... | I |
| `0x70005bd0d0` | returns 0 when the flag byte at `+0x1ec` is clear, else counts the entries and stores the increment... | I |
| `0x70005bd170` | copies a `0xf4`-byte state block and mirrors flag `+0x1ec` | C |
| `0x70005bd1f0` | appends index `x1` to list at `+0x740`, capping at `0x400` | I |
| `0x70005bd360` | finds a program by name using strcmp | C |
| `0x70005bd420` | second shader-list append variant writing 16-bit indices | I |
| `0x70005bd590` | strcmp-keyed insert/lookup that appends 16-bit values and steps the cursor back 2 bytes | I |
| `0x70005bddd0` | name lookup then adjusts the `+0xf40` region pointer | C |
| `0x70005bdea0` | strcmp lookup walking the list at `+0xa8` | C |
| `0x70005bdf80` | combines lookup helpers to match a shader by name | C |
| `0x70005be140` | name lookup wrapper adjusting the `+0xf40` pointer | C |
| `0x70005be1f0` | releases the buffer at `+0x10` to the `+0xd00` pool | I |
| `0x70005be290` | interns a name string in the table at `+0xbc8` | C |
| `0x70005be500` | hash-table lookup or insert comparing keys with memcmp | C |
| `0x70005be9a0` | allocates and fills a bucket array of pointers | I |
| `0x70005bec40` | key comparison via memcmp then tail into `f_70005c1610` | C |
| `0x70005bee70` | vtable slot 200: initialises the `+0xbc8` sub-object with a vtable pointer and zeroes `+0x8` through... | I |
| `0x70005beec0` | guarded lazy initialisation of the "`Texture`" class object, returning the instance at `+0xd60` | C |
| `0x70005bef50` | destructor-shaped method: installs the vtable, releases `+0x130` unless it is the inline `+0x110`, ta... | I |
| `0x70005beff0` | 8-line pass-through thunk that tails into `f_70005c1f60`, which is itself an empty 5-line body | I |
| `0x70005bf000` | constructs a Flux class-broker handle from `+0x1f8` | C |
| `0x70005bf130` | sets up broker vtable then calls `f_70005bf200`, clearing +0 | I |
| `0x70005bf200` | destroys a program object, releasing its stored references | I |
| `0x70005bf544` | deleting destructor: `f_70005bf130` then free | C |
| `0x70005bf568` | writes a min/max extent from the `+0x20e` entry into `+0x4` | I |
| `0x70005bf630` | copy-constructs a render-target record, testing bit 10 of `+0x20f` | I |
| `0x70005bf798` | returns slot pointer at `+0x28` selected by count `+0x20e` | I |
| `0x70005bf850` | indexes the `0x20`-stride array at `+0xd8` by count and mask | I |
| `0x70005bf8a4` | sets or clears bit `0x400000` of the `+0x1b8` word from `x1` and forwards the object to `f_70005c2b48` | I |
| `0x70005bf9c4` | releases the resource behind the `+0x1d8` pointer, unwinding it with the memory and graphics pool t... | I |
| `0x70005bfb40` | loads a payload into target buffers at `+0x4a0` and `+0x4b0` | I |
| `0x70005bff44` | resets flags at `+0x211` and `+0x213` then calls `f_7000594ac0` | I |
| `0x70005bffa4` | stores a slot pointer at `+0x28`+`x1`*8 and mode at `+0x20e` | I |

</details>
<details>
<summary><code>0x70005c0000</code> to <code>0x70005fffff</code> · 717 functions</summary>

| Address | Role | Tag |
|---|---|---|
| `0x70005c000c` | stores `x2` into element `x1` of the pointer array at `+0x28`, 8-byte stride | I |
| `0x70005c0018` | checks slot validity at `+0xf4` then tail-dispatches | I |
| `0x70005c0094` | constant function: returns the value 1 | I |
| `0x70005c009c` | 4-byte thunk tailing to `f_70005c2c20`, reached from 11 call sites | I |
| `0x70005c00a0` | thunk to `f_700058d770` with 41 callers, mostly texture asset loaders | I |
| `0x70005c00b0` | thunk into the `+0xe70` getter `f_70005d4694` | I |
| `0x70005c00c0` | thunk into the `+0xe60` getter `f_70005d4674` | I |
| `0x70005c00d0` | thunk into the `+0xe68` getter `f_70005d4684` | I |
| `0x70005c00e0` | copies a `0x40`-byte name into `+0x98` with strncpy | C |
| `0x70005c01b4` | returns slot pointer at `+0x28` selected by the `+0x20e` byte | I |
| `0x70005c0260` | decodes a stream, logging failures with `%s` and `%d` | C |
| `0x70005c0778` | 4-byte thunk to `f_70005d62d8`, single caller | I |
| `0x70005c077c` | 4-byte thunk to `f_70005d6378`, single caller | I |
| `0x70005c0780` | 4-byte thunk to `f_70005d6390`, single caller | I |
| `0x70005c0784` | 4-byte thunk to `f_70005d69a0`, single caller | I |
| `0x70005c0788` | returns the pointer held at `+0x90` of the object in `x0` | I |
| `0x70005c0790` | stores `x1` into the `+0x90` field of the object | I |
| `0x70005c0798` | broadcasts a method call via Method_Broadcaster at `+0x220` | C |
| `0x70005c0810` | creates a `0x50`-byte "`Method_Broadcaster`" node with operator new and registers it via `f_7000607000` | C |
| `0x70005c0b18` | destructor: installs the vtable from `+0x230` and releases the `+0x40` member unless it is the inline... | I |
| `0x70005c0b94` | deleting destructor variant of the broadcaster node: same vtable/`+0x40` teardown, then tail to free | I |
| `0x70005c0c1c` | invokes the callback at `+0x40` through its vtable slot `+0x30`, raising bad_function_call when it is... | C |
| `0x70005c0c54` | tail call into the `"Method_Describe"` helper `f_7000607000` | C |
| `0x70005c0c58` | creates a `0x50`-byte broadcast node and inserts it | C |
| `0x70005c0e18` | destructor of the member at `+0x10`: installs the vtable from `+0x228` and releases it with `f_700054b114` | I |
| `0x70005c0e50` | unreachable trap stub, 5 lines, 4-byte body holding one `rt_udf` site | I |
| `0x70005c0e54` | unlinks or replaces a list node comparing `+0x20` links | I |
| `0x70005c0f90` | inserts a node into the broadcaster map, growing when needed | C |
| `0x70005c1310` | allocates the 8-aligned bucket array for the map | C |
| `0x70005c1570` | vector length_error throw at `+0x4c0` chaining into the empty `f_70005c1584`; 205 callers | C |
| `0x70005c1584` | empty vtable slot 0 body, 5 lines, no operations at all | I |
| `0x70005c1588` | vtable slot 1 deleting-destructor thunk: tail into free | C |
| `0x70005c158c` | allocates a `0x10`-byte handle holding a vtable-derived pointer | C |
| `0x70005c15b4` | vtable slot 3: writes the vtable-derived pointer from `+0x3e8` into the record at `x1` | I |
| `0x70005c15c8` | empty vtable slot 4 body, 5 lines, no operations | I |
| `0x70005c15cc` | vtable slot 5 deleting thunk: tail into free | C |
| `0x70005c15d0` | vtable slot 6: formats the "`%s %d x %d`" description, clamping the `+0x54`/`+0x56` dimensions to at... | C |
| `0x70005c1610` | destroys a broadcaster node, releasing its key and storage | I |
| `0x70005c1760` | returns 1 when the pointer at `+0x100` is set, 0 when it is null | I |
| `0x70005c1770` | vtable slot 1: guarded lazy init returning the "`Texture`" instance at `+0xd60` | C |
| `0x70005c1800` | vtable slot 2: takes the lazy "`Texture`" instance and refreshes the `+0xa8` handle through f_70005... | C |
| `0x70005c18f4` | vtable slot 3: forwards to the callback at `+0x130` through its vtable slot `+0x30`; no-op when null | I |
| `0x70005c1930` | vtable slot 4: copies the shared handle at `+0xa8` into the out slot and bumps its `+0x58` refcount | I |
| `0x70005c1970` | vtable slot 5: rebuilds the object at `+0x100`, releasing with `f_700054a338` and allocating with f_7... | I |
| `0x70005c1ac0` | vtable slot 6: does nothing when `x1` or `+0x100` is null, else releases and re-creates the `+0x100` ob... | I |
| `0x70005c1b5c` | initialises the node at `+0xa8` and bumps a refcount atomically | I |
| `0x70005c1b64` | empty vtable slot 0 body, 5 lines, no operations | I |
| `0x70005c1b68` | constant function: returns 0 (vtable slot 1 of the second class) | I |
| `0x70005c1b70` | vtable slot 3: copies the `+0xa8` shared handle out and increments its `+0x58` refcount | I |
| `0x70005c1ba4` | unreachable stub: 7 lines, 12-byte body, two trap sites, no operations | I |
| `0x70005c1bb0` | frees a node chain beginning at `+0x10` | I |
| `0x70005c1c70` | registers the class label produced by `DEFINE_CLASSLABEL` for "`Texture`" and prints it with puts | C |
| `0x70005c1e30` | vtable slot 201: clears the `+0x240` sub-object fields at `+0x10`, `+0x20`, `+0x38` and `+0x90`, then tails... | I |
| `0x70005c1f60` | empty function, 5 lines: prologue and return only | I |
| `0x70005c1f64` | copy-constructs a texture record when bit 0 of `+0x1b8` set | I |
| `0x70005c22bc` | copies one texture surface into another with swizzling, logging source and destination names | C |
| `0x70005c2b48` | resolves a slot via `f_70005bf798` then maps its format | I |
| `0x70005c2c20` | picks the `+0x48` slot entry and applies `f_70005af2f8` | I |
| `0x70005c2ce8` | maps a pixel format to `BC1_UNORM_NO_ALPHA` and creates the texture | C |
| `0x70005c3008` | copy-constructs a slot-conditional texture record from five arguments | I |
| `0x70005c3154` | empty function, 5 lines, single caller in the class broker | I |
| `0x70005c3158` | computes the texture byte size and stores it at `+0x30` | I |
| `0x70005c3270` | uploads a BC1 texture: creates it then commits via `f_7000595460` | C |
| `0x70005c344c` | allocates a texture object and initialises its header | C |
| `0x70005c35c0` | initialises object flags: `+0x8`=7 and `+0x40000+0x128` | I |
| `0x70005c3690` | destructor of the map owner: rebases to `+0x40000` and releases the mutex-guarded map at `+0x188` and... | I |
| `0x70005c3860` | destroys the container at `+0x68` and frees its storage | I |
| `0x70005c3958` | deleting destructor: `f_70005c3690` then free | C |
| `0x70005c3980` | locked insert into a mutex-guarded map via `f_70005c6a20` | C |
| `0x70005c3c20` | mutex-protected map update calling `f_70005c6a20` | C |
| `0x70005c4090` | locked lookup in the map at `+0x40000` via `f_70005c7dd0` | C |
| `0x70005c4380` | releases a shared object, checking flag at `+0x4001a0` | I |
| `0x70005c45f0` | drops a reference on the `+0x40000` container slot | I |
| `0x70005c46b0` | walks a chain of shared objects via `f_70005d5bfc` | I |
| `0x70005c4838` | inserts into the map at `+0x70` via `f_70005c6e30` | I |
| `0x70005c49a0` | long mutex-guarded rebuild of the `+0x40000` container | C |
| `0x70005c53f0` | destroys container elements from `+0x18`, invoking `f_70005cbdc0` | I |
| `0x70005c57b0` | mutex-guarded insertion keyed by the `+0x20f` flag | C |
| `0x70005c5a20` | streams a file, reporting failures as `%s` (`%d`) | C |
| `0x70005c6090` | allocates a shared object and builds its control block | C |
| `0x70005c6980` | walks and frees a node chain starting at `x1` | C |
| `0x70005c6a20` | hash-table probe for a key using a 64-bit mix constant | I |
| `0x70005c6b60` | frees the node list at `+0x78` in a loop, then releases the shared control block via `f_70005cb800` | I |
| `0x70005c6cd0` | inserts a node, computing its bucket from bit counts | I |
| `0x70005c6e30` | looks up a key by hash, returning 0 when absent | I |
| `0x70005c6f64` | sets vtable at `+0x508` and forwards to shared_weak_count | I |
| `0x70005c6f78` | destroys the control block, releasing the shared count | I |
| `0x70005c6fb0` | vtable slot 2: decrements the shared refcount at `+0x18` (`+0x58` counter), clears `+0x18`, then f_7000... | I |
| `0x70005c700c` | 4-byte thunk with no callers: tail into free | C |
| `0x70005c7010` | vector growth helper: divides the byte span with the `0xaaaaaaaaaaaaaaab` magic and reallocates thr... | I |
| `0x70005c7194` | terminal `vector` length_error throw at `+0x4c0`, 12 lines with two trap sites | C |
| `0x70005c71b0` | grows a hash map: allocates buckets and rehashes | C |
| `0x70005c7550` | allocates 8-aligned bucket storage for the map | C |
| `0x70005c77b0` | second map-growth path allocating buckets | C |
| `0x70005c7b70` | allocates the bucket array and constructs nodes for growth | C |
| `0x70005c7dd0` | hash lookup for a key, returning 0 when not found | I |
| `0x70005c7f10` | inserts a new node with hash computed from bit counts | I |
| `0x70005c8070` | inserts a node into the map with a computed bucket | I |
| `0x70005c81d0` | grows another map: allocate buckets then rehash | C |
| `0x70005c8580` | allocates a bucket array with operator new and fills it | I |
| `0x70005c87e0` | searches a hash table for a key, returns 0 if absent | I |
| `0x70005c8920` | rehashes an unordered container to the next prime bucket count | I |
| `0x70005c8ce0` | allocates a new bucket array and relinks existing nodes | I |
| `0x70005c8f40` | 2944-byte per-element loop over records starting at `-0x10`, calling `f_70005c9ac0` and `f_70005c9e60` | I |
| `0x70005c9ac0` | builds 16-byte elements over the first-to-last range | I |
| `0x70005c9e60` | compares a key with range bounds and copies the element | I |
| `0x70005c9f60` | grows a container of 16-byte elements: takes the count with `ROR64`(`x8`, 4) and allocates with opera... | I |
| `0x70005ca0c4` | vector length_error throw at `+0x4c0` chaining into `f_70005ca0d8`, reached from two sites | C |
| `0x70005ca0d8` | terminal `vector` length_error throw, 11 lines, 24-byte body with one trap site | C |
| `0x70005ca0f0` | 4400-byte dispatch loop with 16 indirect calls, driving `f_70005cb220` and `f_70005cb690` per element | I |
| `0x70005cb220` | moves a hash container's nodes into a new table | I |
| `0x70005cb690` | splices a node between lists after comparing `+0x10` keys | I |
| `0x70005cb800` | constructs a thread with its mutex and condition variable | C |
| `0x70005cb960` | container destructor: calls `f_70005cba60` then frees storage | I |
| `0x70005cba60` | walks and frees the node chain reached through `+0x28` | I |
| `0x70005cbc20` | destroys hash buckets and releases shared counts | I |
| `0x70005cbdc0` | rehashes a table to the next prime via `f_70005c7550` | I |
| `0x70005cc160` | inserts elements into the bucket array, moving the tail by memmove | I |
| `0x70005cc680` | grows a buffer and moves its elements with memmove | I |
| `0x70005cc810` | reallocates the vector storage and memmoves old elements | I |
| `0x70005cc994` | vtable slot 1 deleting-destructor thunk: tail into free | C |
| `0x70005cc998` | virtual deleting destructor writing the TLS byte at `+0x180` | I |
| `0x70005cc9d4` | empty vtable slot 0 body, 5 lines, no operations | I |
| `0x70005cc9d8` | vtable slot 1 thunk: tail into free | C |
| `0x70005cc9dc` | virtual destructor passing field `+0x8` to `f_70005c6090` | I |
| `0x70005cca28` | destructor installing the vtable at `+0x590` then base dtor | I |
| `0x70005cca38` | deleting destructor installing the vtable at `+0x590` then frees | I |
| `0x70005cca68` | empty vtable slot 2 body, 5 lines, no operations | I |
| `0x70005cca6c` | 4-byte non-virtual thunk with no callers: tail into free | C |
| `0x70005cca70` | vector length_error throw at `+0x4c0`, 13 lines, 32-byte body with three traps | C |
| `0x70005cca90` | allocates a vector of futures and fills it | I |
| `0x70005ccb70` | grows a pointer vector when the requested count exceeds (end-begin)/8, reallocating with operator... | I |
| `0x70005ccc4c` | vector length_error throw at `+0x4c0` chaining into `f_70005ccc60`, three callers | C |
| `0x70005ccc60` | terminal `vector` length_error throw, 13 lines, 32-byte body with three traps | C |
| `0x70005ccc80` | destroys the `std::promise` at `+0x20` and releases the shared controls listed at `+0x10` | C |
| `0x70005cccf0` | deleting variant: destroys the promise at `+0x20` and the `+0x10` shared list, then frees the object | C |
| `0x70005ccd60` | locks a mutex and destroys the sub-objects at `+0x8` and `+0x18` | I |
| `0x70005ccf80` | grows a vector of futures by one element | I |
| `0x70005cd0a0` | grows the 8-byte-element container at `x0` with operator new after the `ROR64` capacity check | I |
| `0x70005cd1c0` | locks the mutex, inserts an entry, notifies the condition variable | I |
| `0x70005cd2e0` | rehashes an unordered map to a prime bucket count | I |
| `0x70005cd69c` | frees the pointee and clears the owning slot | I |
| `0x70005cd6c0` | zeroes a descriptor then forwards to `f_700058e7dc` | I |
| `0x70005cd7d0` | locks the mutex at `+0x1e8` and rebuilds a vector of entries | I |
| `0x70005cd930` | locks the `+0x1e8` mutex and clears two table slots | I |
| `0x70005cd9cc` | empty function, 5 lines, single caller | I |
| `0x70005cd9d0` | vector length_error throw at `+0x4c0`, 13 lines, 32-byte body with three traps | C |
| `0x70005cd9f0` | vtable slot 202: clears the three quadwords of the `+0xd70` sub-object and tails the base destructor | I |
| `0x70005cda20` | allocates objects from the memory and graphics pools | I |
| `0x70005ce00c` | copies the record at `+0x98` and calls `f_70005bf8a4` | I |
| `0x70005ce1b0` | copies the record at `+0x98` then calls `f_70005c009c` | I |
| `0x70005ce3b0` | forwards the record to `f_70005c3008` then `f_70005d73f0` | I |
| `0x70005ce554` | forwards a request with opcode 3 to `f_700058d784` | I |
| `0x70005ce590` | forwards a request with opcode 7 to `f_700058d784` | I |
| `0x70005ce5cc` | thunk to `f_700058d780`, two callers in the lighting/texture paths | I |
| `0x70005ce5d0` | tests the 16-bit count at `+0x20` and decodes a string header | I |
| `0x70005ce76c` | runs a guarded one-time initialisation then `f_70005cea40` | I |
| `0x70005cea40` | copies resource records with memcpy and notifies listeners | I |
| `0x70005cef54` | validates the TX12 texture magic then tail-calls `f_70005cea40` | C |
| `0x70005cefc0` | allocates and memsets vector storage from the pool | C |
| `0x70005cf150` | compares string keys with memcmp against the table | I |
| `0x70005cf380` | loads a stadium texture, building the path from /Stadiums/ | C |
| `0x70005cf960` | loads stadium textures by building "`/Stadiums/`" paths and calling `f_700058c368` with the .$(EXT_... | C |
| `0x70005d0860` | builds a name string and looks up its entry | I |
| `0x70005d0a2c` | constructs a `std::string` from the given string view | C |
| `0x70005d0a50` | upper-cases a string in place with toupper | C |
| `0x70005d0b48` | allocates a `0x70`-byte asset named with .$(`EXT_TEX`) | C |
| `0x70005d0d30` | allocates and loads a named asset, then `f_70005bf000` | I |
| `0x70005d14d0` | composes a texture-set name with sprintf "`%s%s`" and activates it through `TextureSet`::s_pActiveT... | C |
| `0x70005d16c0` | allocates and memsets an array from the memory pool | C |
| `0x70005d1844` | vector length_error throw at `+0x4c0` chaining into `f_70005d1858`, single caller | C |
| `0x70005d1858` | reserves `0x10` bytes and forwards to `f_70005d1930` | I |
| `0x70005d1930` | submits a DXT texture work item into a map | I |
| `0x70005d1db0` | guarded one-time init copying `0x10`-byte records | I |
| `0x70005d1f80` | caches a lazily initialised pointer pair in a global | I |
| `0x70005d2040` | fills the `0x18`-byte record at `x0`: zero at +0, `x1` at +4, `x2` at +8, `x3` at `+0x10` | I |
| `0x70005d204c` | atomically reads a flag byte and returns the cached pointer | I |
| `0x70005d2100` | rehashes the pool map to the next prime bucket count | I |
| `0x70005d24a0` | allocates an 8-byte-aligned node array from pool `+0xf38` | I |
| `0x70005d2740` | empty vtable slot 0 body, 5 lines, no operations | I |
| `0x70005d2744` | creates the "`ScratchTexturePool`" resources: `YonDepthTexture`, the texture hash cache, the blac... | C |
| `0x70005d2884` | builds the "`Tex Hash Cache`" LRU pools ("`LRU SMALL GPU`", "`LRU CPU`", "`TEX CPU`") through f_7... | C |
| `0x70005d2a54` | returns the thread-local scratch string buffer at TLS`+0x125c` | I |
| `0x70005d2aa0` | creates the built-in solid-colour textures (`BlackTexture`, `DarkTexture`, `Gray50`, `RedTexture`... | C |
| `0x70005d3de8` | creates the main render frame buffer, depth buffer and display depth buffer and registers them in... | C |
| `0x70005d4028` | names the per-thread scratch pools, formatting "`TextureScratchPool_WorkerThread #%d`" then copyi... | C |
| `0x70005d4408` | indexes the `0x118`-stride table at `+0x398` | I |
| `0x70005d4440` | returns the `+0x398` table entry via `f_70012b33fc` | I |
| `0x70005d4464` | resolves an entry by the index at `+0x98` | I |
| `0x70005d44bc` | resolves a resource through the tables at `+0x398` and `+0x3a0` | I |
| `0x70005d4504` | returns the engine pointer held at `+0xe78`; 19 callers | I |
| `0x70005d4514` | returns the engine pointer held at `+0x908`; 16 callers | I |
| `0x70005d4524` | returns the engine pointer held at `+0xe80`, read by the stadium texture loader | I |
| `0x70005d4534` | returns the engine pointer held at `+0x910`; 15 callers | I |
| `0x70005d4544` | returns the engine pointer held at `+0xe88`, used only by the stadium texture loader | I |
| `0x70005d4554` | returns the engine pointer held at `+0xe90`; 9 callers | I |
| `0x70005d4564` | returns the engine pointer held at `+0xd90`; 53 callers including the texture copy and swizzle path | I |
| `0x70005d4574` | returns the engine pointer held at `+0xd98`, read by the Bink video and material paths | I |
| `0x70005d4584` | returns the engine pointer held at `+0xda0`, two callers | I |
| `0x70005d4594` | returns the engine pointer held at `+0xda8`, four callers | I |
| `0x70005d45a4` | returns the engine pointer held at `+0xdb0`, used only by the bat grip material setup | I |
| `0x70005d45b4` | returns the engine pointer held at `+0xdb8`, two callers in the loading and audio parameter paths | I |
| `0x70005d45c4` | returns the engine pointer held at `+0xdc0`, read by the three grass asset loaders | I |
| `0x70005d45d4` | returns the engine pointer held at `+0xdc8`; 26 callers across object and material setup | I |
| `0x70005d45e4` | returns the engine pointer held at `+0xdd0`, the most used of the group with 56 callers | I |
| `0x70005d45f4` | returns the engine pointer held at `+0xdd8`, two callers in the equipment material paths | I |
| `0x70005d4604` | returns the engine pointer held at `+0xde0`; 15 callers including the swizzle texture copy | I |
| `0x70005d4614` | returns the engine pointer held at `+0xde8`, read only by the lighting demo-mode path | I |
| `0x70005d4624` | returns the engine pointer held at `+0xdf0`; 23 callers | I |
| `0x70005d4634` | returns the engine pointer held at `+0xe40`, one caller | I |
| `0x70005d4644` | returns the engine pointer held at `+0xe18`, three callers | I |
| `0x70005d4654` | returns the engine pointer held at `+0xe20`, two callers | I |
| `0x70005d4664` | returns the engine pointer held at `+0xe50`, used only by the glasses colour material | I |
| `0x70005d4674` | returns the engine pointer held at `+0xe60`, reached through the thunk at `0x70005c00c0` | I |
| `0x70005d4684` | returns the engine pointer held at `+0xe68`, reached through the thunk at `0x70005c00d0` | I |
| `0x70005d4694` | returns the engine pointer held at `+0xe70`, reached through the thunk at `0x70005c00b0` | I |
| `0x70005d46a4` | allocates a resource entry from the pool and registers it | I |
| `0x70005d4820` | reads the thread-local pointer at TLS`+0x1248` | I |
| `0x70005d4848` | returns the pointer held at `+0x1f0` of the object in `x8`; 9 callers | I |
| `0x70005d4858` | swaps the thread-local 32-bit value at tpidr`+0x1258` and returns the previous one | I |
| `0x70005d488c` | reads the 32-bit thread-local flag at TLS`+0x1258` | I |
| `0x70005d48b4` | swaps the thread-local byte at tpidr`+0x31` and returns the previous value | I |
| `0x70005d48e8` | reads the 8-bit thread-local flag at TLS`+0x31` | I |
| `0x70005d4910` | copies a string into thread-local storage, forwards to `f_7001283304` | I |
| `0x70005d4950` | vtable slot 203: resets the `+0x288` sub-object (clears the `+0x50` pair, installs the vtable) then t... | I |
| `0x70005d49c0` | decodes a texture stream, reporting failures via `f_70005d5db0` | C |
| `0x70005d4ec0` | locks the mutex and inserts entries into the pool map | I |
| `0x70005d50e0` | tests flag bit `0x400` at `+0x20f` and sets up a resource | I |
| `0x70005d5350` | stages arguments on the stack and calls `f_70005d50e0` | I |
| `0x70005d54f8` | vtable slot 1 deleting-destructor thunk: tail into free | C |
| `0x70005d54fc` | virtual teardown of the pools, tail-calling `f_70005d49c0` | I |
| `0x70005d55ac` | vector length_error throw at `+0x4c0` chaining into `f_70005d55c0`, three callers | C |
| `0x70005d55c0` | locks and inserts a resource entry via `f_7000593c70` | I |
| `0x70005d5898` | indexes a `0x20`-stride table, forwards `+0xd8` to `f_70005d55c0` | I |
| `0x70005d58b4` | resolves the entry at `+0x48` and forwards to `f_70005d55c0` | I |
| `0x70005d59a0` | registers a resource with a byte flag via `f_7000593c70` | I |
| `0x70005d5a4c` | allocates an object holding the pool chunk at `+0x28` | I |
| `0x70005d5bfc` | frees pool chunks and unregisters the entry at `+0x28` | I |
| `0x70005d5db0` | per-entry (stride `0x14`) zlib inflate and copy loop, reporting through the "Failed for `%s` (`%d`) str... | C |
| `0x70005d6000` | copies a decoded block with memcpy and hands it to `f_70013e6a30` | I |
| `0x70005d6140` | allocates and memsets vector storage from the pool | C |
| `0x70005d62c4` | vector length_error throw at `+0x4c0` chaining into `f_70005d62d8`, single caller | C |
| `0x70005d62d8` | tests stream field `+0x4` against 7 and flag `+0x20f` | I |
| `0x70005d6378` | reads the 32-bit field `+0xe8` of the `0x20`-stride entry | I |
| `0x70005d6390` | decodes a compressed texture stream, size from `+0x1c0` | C |
| `0x70005d69a0` | retries a stream decode, yielding with sched_yield | C |
| `0x70005d6c10` | allocates from pool `+0xf38` and forwards to `f_70005d6fd0` | I |
| `0x70005d6d88` | initialises a descriptor from `x1` and the global at `+0x90`, zeroing the `+0x1c`/`+0x24` fields; 89 call... | I |
| `0x70005d6e74` | loads the pointer at `x1` and tails the `+0x90` setter `f_70005d6fd0` | I |
| `0x70005d6e80` | locks the `+0x28` mutex and scans a node list | I |
| `0x70005d6fd0` | looks up a streaming texture slot and dispatches `f_70005c0790` | I |
| `0x70005d70e0` | locks `+0x28` and allocates a new stream entry | I |
| `0x70005d73f0` | switches on mode `+0x1cc` then calls `f_70005d6fd0` | I |
| `0x70005d7650` | rehashes the texture-name map to the next prime | I |
| `0x70005d79c0` | allocates and fills the bucket and node array | I |
| `0x70005d7c20` | walks and frees the node list started at `+0x10` | I |
| `0x70005d7c98` | frees the pointee and clears the owning slot | I |
| `0x70005d7cb0` | loads the input layout at `+0x30` and runs `f_70005d8fa0` | I |
| `0x70005d7ddc` | 4-byte thunk with no callers, tailing into `f_70005d8fa0` | I |
| `0x70005d7de0` | frees the buffer at `+0x10` back to pool `+0xd00` | I |
| `0x70005d7e60` | builds a vertex input layout from the `kFloat_32`/`kFloat_16`/kFP_* format names, taking it from... | C |
| `0x70005d8900` | clears the element array at `+0xf90` via `f_70005d8e80` | I |
| `0x70005d895c` | initialises a `0x38`-byte descriptor from `+0xcb0` | I |
| `0x70005d89a0` | allocates an array with operator new[] and memsets it | I |
| `0x70005d8ac0` | frees the array and resets the descriptor via `f_70005dac30` | I |
| `0x70005d8be0` | creates an NVN shader input layout, logging errors | C |
| `0x70005d8e80` | destroys the input-layout arrays with operator delete[] | I |
| `0x70005d8f88` | returns element `x0` of the array at `+0xf90` | I |
| `0x70005d8fa0` | matches input-layout attribute names with strcmp and rebuilds array | I |
| `0x70005d91a0` | parses a "`BufferDesc`" node: allocates a copy of its `name` (default "`<unnamed>`") with strcpy | C |
| `0x70005d9340` | parses a `ProgressiveMesh` node: reads the `procedural`/`instancing`/`blendshapes` booleans and bui... | C |
| `0x70005d967c` | constructs an "`InputLayout`" object from its `BufferDesc` children via operator new and `f_70005d`... | C |
| `0x70005d97f0` | appends an element to the vector at `+0xf90` | I |
| `0x70005d9ab0` | registers an input layout, deduplicating through the pool | C |
| `0x70005d9c90` | reads a 16-bit offset at `+0xa` of the last element | I |
| `0x70005d9d10` | forwards four arguments to `f_70005af4d8` | I |
| `0x70005d9e40` | finds a named attribute with strcasecmp and stores its index | I |
| `0x70005d9f60` | searches the attribute list by name with strcasecmp | I |
| `0x70005d9fd0` | searches the attribute list by name with strcasecmp | I |
| `0x70005da040` | scans backwards for the first element with bit 4 set | I |
| `0x70005da070` | normalises an attribute name with toupper and memmove | I |
| `0x70005da3e0` | parses a layout attribute and reallocates its name string | I |
| `0x70005da810` | runs a deferred resource build when the flag byte at `+0x8` is set, using "`<empty>`" as the defaul... | C |
| `0x70005dac10` | clears a descriptor keeping the top 3 bits of `+0x9` | I |
| `0x70005dac30` | frees input-layout storage from pools `+0x3d0` and `+0xd08` | I |
| `0x70005dad20` | parses a "`ComponentDesc`" node (`semantic`, `format`, `name`) and registers the component | C |
| `0x70005dafd8` | resets a component descriptor and stores the count at `+0x34` | I |
| `0x70005db01c` | frees the arrays then tail-calls `f_70005db100` | I |
| `0x70005db0f0` | 8-line thunk to `f_70005db100`, two callers | I |
| `0x70005db100` | builds a large vertex descriptor, then `f_70005db870` | I |
| `0x70005db860` | 8-line thunk to `f_70005db870`, single caller | I |
| `0x70005db870` | builds a descriptor variant, forwards to `f_70005dbfe0` | I |
| `0x70005dbfd0` | 8-line thunk to `f_70005dbfe0`, single caller | I |
| `0x70005dbfe0` | copies descriptor data and forwards to `f_70005dc370` | I |
| `0x70005dc360` | 8-line thunk to `f_70005dc370`, single caller in the `UV_LIGHTMAP` path | I |
| `0x70005dc370` | copies descriptor bytes, calling `f_7000575b00` and `f_70013e91ac` | I |
| `0x70005dc6f0` | allocates a node array from pool `+0xd00` and fills pointers | I |
| `0x70005dc990` | hash-inserts a component key into the pool | I |
| `0x70005dce00` | allocates and copies the table's nodes | I |
| `0x70005dd060` | vector length_error throw at `+0x4c0`, 13 lines, 32-byte body with three traps | C |
| `0x70005dd080` | grows the component pool hash table to the next prime | I |
| `0x70005dd430` | nlohmann JSON iterator `operator->`: asserts the object/array iterator is not at end() before der... | C |
| `0x70005dd630` | serialises a component into nlohmann JSON | C |
| `0x70005dd7b0` | second copy of the nlohmann iterator `operator->` assert path with the same object and array end(... | C |
| `0x70005dd980` | writes a component object into nlohmann JSON | C |
| `0x70005ddb00` | compares a component key with memcmp | I |
| `0x70005ddd30` | grows a vector of 16-byte components | I |
| `0x70005dde6c` | vector length_error throw at `+0x4c0` chaining into `f_70005dde80`, nine callers | C |
| `0x70005dde80` | clears the component list at `+0xf90` and rebuilds it | I |
| `0x70005ddf40` | guarded lazy init returning the "`Engine::ePrecompiledBlending`" object at `+0x430` | C |
| `0x70005ddfd0` | initialises render-state objects including blend mode kMODULATE_ALPHA_SATURATE | C |
| `0x70005de1f0` | vtable slot 205: fills the blend-mode record at `+0xdc8` from the `kMODULATE`/`kDECAL`/`kADDITIVE`... | C |
| `0x70005de750` | returns the sub-object at `+0x408` | I |
| `0x70005de760` | builds a state tree, allocating nodes with operator new | I |
| `0x70005de8c0` | allocates a render-state node linked at `+0x18` | I |
| `0x70005deac0` | allocates a render-state node linked at `+0x20` | I |
| `0x70005decbc` | recursively frees a binary tree of nodes | I |
| `0x70005ded00` | guarded lazy init returning the "`EventMan::SetInterfaceType`" object at `+0x648` | C |
| `0x70005ded90` | destroys the array at `+0x400` followed by `+0x1760` | I |
| `0x70005dedd0` | vtable slot 206: releases the `0x1768`-byte handle array at `+0x400` in 8-byte steps with `f_700054a338` | I |
| `0x70005dee24` | registers the game's event name table (`ABSChallengeStart`, `AISceneFinish`, `AmbushHitting`, ...... | C |
| `0x70005e6710` | resets a `0x13ec0`-byte state block and marks it active | I |
| `0x70005e6820` | indexes a table at `+0xec8` and writes two 16-bit values | I |
| `0x70005e6830` | lookup and update of the per-index 32-bit table at `+0x428`, gated by the flag byte at `+0x408` | I |
| `0x70005e69d0` | appends an event record to the queue at `+0x428` | I |
| `0x70005e6b40` | dispatches a game event id, tagging the calling thread | I |
| `0x70005e6d18` | posts event `0x46` with a 3-integer parameter block | I |
| `0x70005e6d6c` | posts event `0x48` with a copied parameter block | I |
| `0x70005e6df4` | posts event `0x61` after computing parameters via `f_70016703f0` | I |
| `0x70005e6ebc` | builds and posts a player-card event to the dispatcher | I |
| `0x70005e71e0` | posts event `0x9f` with zeroed float parameters | I |
| `0x70005e7290` | posts event `0xb9` carrying the caller's argument | I |
| `0x70005e72c0` | posts event `0xba` with the caller's argument block | I |
| `0x70005e72f0` | posts event `0xbb` with the caller's argument block | I |
| `0x70005e7320` | posts event `0xbc` with the caller's argument block | I |
| `0x70005e7350` | posts an event carrying a -1.0f float argument | I |
| `0x70005e7454` | posts an event carrying a copied payload | I |
| `0x70005e7528` | posts an event with a computed multi-value parameter set | I |
| `0x70005e7718` | posts event `0x213` with fields from `+0x50` and `+0x60` | I |
| `0x70005e77a0` | posts an event only when the fourth argument is 3 or 4 | I |
| `0x70005e77f0` | posts an event only when the fourth argument is 3 or 4 | I |
| `0x70005e7840` | posts event `0x272` after preparing parameters with `f_70005e8834` | I |
| `0x70005e794c` | posts an event with a vector-register argument block | I |
| `0x70005e7a34` | posts event `0x1b2` reading state at `+0x818` | I |
| `0x70005e7a9c` | debug knuckle-seed print: logs "`*(*(*(*(*(*( KNUCLE SEED %d`" and drives the seed path via f_700... | C |
| `0x70005e7bf0` | posts event `0x221` with a copied payload | I |
| `0x70005e7d5c` | posts event `0x223` carrying `x1` as its parameter | I |
| `0x70005e7de8` | posts an event with a 12-register argument block | I |
| `0x70005e7f94` | fills a working-ring record and posts it | I |
| `0x70005e8238` | returns the pointer at `+0x4c` | I |
| `0x70005e8240` | posts event `0x197` with -1.0f and a zeroed block | I |
| `0x70005e82d8` | posts event `0x27f` carrying two arguments | I |
| `0x70005e833c` | posts event `0x40` with a -1.0f argument | I |
| `0x70005e839c` | posts an event after building a 6-register argument block | I |
| `0x70005e8490` | copies transform fields from `+0x7a0` into a state block | I |
| `0x70005e8594` | reads the 32-bit id at `+0xb8` and forwards to `f_7000d1ebb0` | I |
| `0x70005e85a0` | posts event `0x135` carrying `x0` | I |
| `0x70005e85d0` | posts an event with a 4-field parameter block | I |
| `0x70005e8638` | posts an event after testing the flag from `f_70005e8938` | I |
| `0x70005e86bc` | empty vtable slot 0 body, 5 lines, no operations | I |
| `0x70005e86c0` | virtual-calls slot `+0x10` of the object at `+0x658` | I |
| `0x70005e86f4` | virtual-calls slot `+0x18` of the object at `+0x438` | I |
| `0x70005e872c` | vtable slot 1 deleting thunk: tail into free | C |
| `0x70005e8730` | vtable slot 2: walks the counted array (count at `+0x0`, entries at `+0x8`) and dispatches each entry | I |
| `0x70005e87a0` | vtable slot 3: skips work when bit 5 of `x1+0x1a0` is clear, else calls `f_700135c3d0` and tails f_70... | I |
| `0x70005e8834` | tests that event id `x1` is registered, forwards to `f_7000a46f28` | I |
| `0x70005e8890` | computes a 12-bit masked index from `x8` | I |
| `0x70005e8908` | tests bits 16+ of the 32-bit field at `+0xc` | I |
| `0x70005e8938` | queries `f_70000a7360` and sets the byte at `+0x678` | I |
| `0x70005e8990` | walks three nested byte pointers starting at `+0x4c` | I |
| `0x70005e8998` | byte getter: returns the flag at `+0x3c` of the object | I |
| `0x70005e89a0` | byte getter: returns the flag at `+0x3e` of the object | I |
| `0x70005e89a8` | byte getter: returns the field at `+0x64` of the object | I |
| `0x70005e89b0` | passes the child at `+0x8` to `f_70005e9ff0` | I |
| `0x70005e89c0` | frees the array between `+0x0` and `+0x8` | I |
| `0x70005e8a30` | pushes an object onto the intrusive list at `+0x6e0` | I |
| `0x70005e8a70` | builds a node tree and releases the old nodes | I |
| `0x70005e9070` | allocates a Flux node and attaches it to pool `+0xd00` | I |
| `0x70005e931c` | creates a node from the free list at `+0x4c8` | I |
| `0x70005e9490` | inserts a string-keyed entry, copying the key bytes | I |
| `0x70005e95d0` | registers a Flux entry class under a global label | C |
| `0x70005e9a30` | creates the "`FluxEntryClassBroker`" singleton with operator new and registers the entry class th... | C |
| `0x70005e9c30` | walks the linked list at `+0x18` applying each callback | I |
| `0x70005e9de0` | searches a range for a matching 64-bit value | I |
| `0x70005e9e20` | searches the range at `+0x60` for a matching value | I |
| `0x70005e9e6c` | guarded lazy init of the "`FluxEntryClassBroker`" instance, returning the object at `+0x6e8` | C |
| `0x70005e9f1c` | stores the wrapper vtable pointer at `+0x688`, calls `f_700054b114` | I |
| `0x70005e9f30` | deleting destructor: constructs the wrapper then frees it | I |
| `0x70005e9f54` | sets the byte flag at `+0x8` after copying the wrapper | I |
| `0x70005e9f7c` | copy-constructs a wrapper and copies its flag byte | I |
| `0x70005e9fa8` | stores the wrapper vtable pointer at `+0x688` | I |
| `0x70005e9fbc` | constructs from `+0x4f8` then frees (deleting destructor) | I |
| `0x70005e9ff0` | recursively frees a tree of nodes | I |
| `0x70005ea040` | rehashes a key map and inserts a new node | I |
| `0x70005ea3d0` | allocates and fills the map's nodes | I |
| `0x70005ea630` | computes the key hash and stores a new node | I |
| `0x70005ea790` | rehashes the pointer-keyed node map | I |
| `0x70005eab70` | allocates 64-byte-aligned block then rebuilds table via `f_70005eadd0` | I |
| `0x70005eadd0` | grows hash table: `__next_prime` bucket count, then allocates nodes | C |
| `0x70005eb150` | allocates 64-byte-aligned node block for the table insert | I |
| `0x70005eb3b0` | looks up bucket node at `+0x8` and allocates a new node | I |
| `0x70005eb4c0` | counts 8-byte elements from `+0x0`/`+0x8` then tail `f_70005ebb00` | I |
| `0x70005eb5ec` | vector length_error throw at `+0x4c0` chaining into `f_70005eb600`, eight callers | C |
| `0x70005eb600` | strcmp name lookup over the broker's entry list that dispatches to `f_70005ebbb0`/`f_70005ebf00` | I |
| `0x70005eba10` | returns when pointers equal, else clears the node at `+0x8` | I |
| `0x70005ebb00` | destroys pair members at `+0x8` and `+0x18` until `x0` equals `x1` | I |
| `0x70005ebbb0` | reads key pointer at `+0x20` from the node and compares entries | I |
| `0x70005ebd80` | clears the container member at frame`+0x18` via `f_700054a2cc` | I |
| `0x70005ebf00` | clears the container via `f_700054a2cc` then iterates its entries | I |
| `0x70005ec090` | compares two containers elementwise then checks the sizes match | I |
| `0x70005ec290` | calls `f_70005ebbb0` then loads the field at node`+0x20` | I |
| `0x70005ec3d0` | calls `f_70005ec290` then loads the field at `+0x20` | I |
| `0x70005ec570` | returns when `x2` minus 2 is negative, else pairs the elements | I |
| `0x70005ec700` | subtracts 2 from `x3` and dispatches to `f_70005ec830` | I |
| `0x70005ec830` | halves `x3` minus 2, zeroes `0x18` bytes at `x1`, tail `f_70000001d0` | I |
| `0x70005ec8f0` | vtable slot 207: clears the two `0x10`-byte records at `+0x4d0` and `+0x4e0`, then tails the base destr... | I |
| `0x70005ec990` | walks nodes from `+0x58` and clears the output slot | I |
| `0x70005ec9ec` | loads the list head at `+0x548` and allocates a node | I |
| `0x70005ecb6c` | loads the list head at `+0x550` and allocates a node | I |
| `0x70005eccdc` | loads the list head at `+0x558` and allocates a node | I |
| `0x70005ece4c` | loads the list head at `+0x560` then runs a long build loop | I |
| `0x70005ecfbc` | destructor-shaped method: installs the vtable from `+0x570`, releases `+0x130` unless it is the inlin... | I |
| `0x70005ed054` | same destructor shape as `0x70005ecfbc` but installing the vtable from `+0x580`, tail `f_70005c1610` | I |
| `0x70005ed0f0` | guarded lazy init returning the "`FluxDependency`" object at `+0xbe8` | C |
| `0x70005ed180` | destructor-shaped method installing the vtable from `+0x590`, releasing `+0x130` unless inline, tail... | I |
| `0x70005ed220` | builds the debug/editor UI panels (`ColorTab`, `Visibility`, `EditableArchives`,... | C |
| `0x70005edef4` | one-time init of member `+0x5f8` under mutex and guard | C |
| `0x70005ee0e0` | clears a slot, then calls `f_70005ecb6c` and `f_70005ece4c` | I |
| `0x70005ee340` | computes 16-byte element count from `+0x0`/`+0x10` and resizes | I |
| `0x70005ee440` | reads the vector at `+0x5d8` and allocates replacement nodes | I |
| `0x70005ee54c` | calls `f_70005f2370` then reads the flag byte at `+0x790` | I |
| `0x70005ee6d0` | byte getter: returns the field at `+0x790` of the object in `x8` | I |
| `0x70005ee6e0` | builds a group node via `f_70005eccdc` and `f_70005f4ec0` | I |
| `0x70005ee990` | clears the slot, creates a node via `f_70005ecb6c`, reads `+0x8` | I |
| `0x70005eea48` | stores a result at `+0x7b0` then clears the byte at `+0x7c0` | I |
| `0x70005eea90` | 8-line thunk to `f_7000551970`, five callers | I |
| `0x70005eeaa0` | resolves dependencies from member `+0x5c0` into tagged nodes | I |
| `0x70005eed00` | compares two "`FluxDependency`" handles by pointer and re-registers when they differ or are non-null | C |
| `0x70005eee90` | resolves the "`FluxDependency`" registry at `+0x5c0` and applies each dependency via `f_70005ec9ec` a... | C |
| `0x70005ef300` | walks the entries behind `+0xd00`, calling `f_70005f2260` per key | I |
| `0x70005ef530` | saves float registers then builds a node via `f_70005f2370` | I |
| `0x70005ef740` | reads the list at `+0xd00`, allocates and links a new node | I |
| `0x70005ef9a4` | calls `f_70005ef740` then scales the result with powf | C |
| `0x70005efb74` | reads member `+0x638` and forwards to `f_700061e0a4` for `LookAt` | I |
| `0x70005efd00` | reads the list at `+0x4d0` and rebuilds its entries | I |
| `0x70005efed0` | walks the nodes at `+0xd08` and destroys each via `f_70005f0278` | I |
| `0x70005f0278` | invokes Method_OnDestroyNode on the node then releases it | C |
| `0x70005f0440` | loads the node list at `+0xd00` and rebuilds every entry | I |
| `0x70005f09b0` | resolves an attribute by key using the `+0x8` lookup | I |
| `0x70005f0b70` | resolves an attribute then frees the old tree via `f_70005f2590` | I |
| `0x70005f0d00` | when flag bit0 is set, destroys the tree then calls `f_70005e9de0` | I |
| `0x70005f0df0` | reads the container at `+0x4d0` and calls `f_7000602920` on it | I |
| `0x70005f0ef0` | reads the list at `+0xdc8` and tests field `+0x100` for zero | I |
| `0x70005f1134` | empty function, 5 lines: prologue and return only, no callers and no vtable | I |
| `0x70005f1138` | returns 1 when the pointer at `+0x100` is set, 0 when it is null | I |
| `0x70005f1148` | guarded lazy init returning the singleton at `+0xbd8` | C |
| `0x70005f11d8` | guarded init at `+0xbd8` then tail `f_70005f14ec` | C |
| `0x70005f12cc` | vtable slot 3: forwards to the callback at `+0x130` through its vtable slot `+0x30`; no-op when null | I |
| `0x70005f1300` | vtable slot 5: rebuilds the object at `+0x100`, releasing with `f_700054a338` and allocating with f_7... | I |
| `0x70005f1450` | vtable slot 6: no-op when `x1` or `+0x100` is null, else releases and re-creates the `+0x100` object, t... | I |
| `0x70005f14ec` | empty function, 5 lines: prologue and return only; called from `0x70005f1450` | I |
| `0x70005f14f0` | boolean getter: returns 1 when the field at `+0x100` of `x0` is non-zero (vtable slot 0) | I |
| `0x70005f1500` | guarded lazy init returning the singleton at `+0xbc8` | C |
| `0x70005f1590` | guarded init at `+0xbc8` then tail `f_70005f1c6c` and free | C |
| `0x70005f1684` | forwards `x1` to the virtual at vtable`+0x30` of the object at `+0x130`; no-op when that pointer is null | I |
| `0x70005f16c0` | vtable slot 5: invokes the callable stored at `+0x100`, trapping through `f_7000012630` when it is empty | I |
| `0x70005f1810` | vtable slot 6: checks `x1` against the `+0x100` member and tail-calls the empty stub `f_70005f18ac` | I |
| `0x70005f18ac` | empty function, 5 lines: prologue and return only; tail target of `f_70005f1810` | I |
| `0x70005f18b0` | boolean getter on the `FluxDependency` object: 1 when the field at `+0x100` is non-zero | C |
| `0x70005f18c0` | guarded lazy init that returns the `std::string` "`FluxDependency`" at class data `+0xbe8` | C |
| `0x70005f1950` | releases the `+0xa8` member of the `FluxDependency` name holder and closes the guarded init block | C |
| `0x70005f1a44` | mirror of slot 3 in the `FluxDependency` vtable: forwards `x1` to the virtual at `+0x30` of the `+0x130`... | I |
| `0x70005f1a80` | slot 5 of the `FluxDependency` vtable: invokes the callable at `+0x100`, trapping when there is none | I |
| `0x70005f1bd0` | slot 6 of the same vtable: checks `x1` and `+0x100`, then tail-calls the empty stub `f_70005f1c6c` | I |
| `0x70005f1c6c` | empty function, 5 lines: prologue and return only; tail target of `f_70005f1bd0` | I |
| `0x70005f1c70` | frees the object at `x0` (tail to operator delete / free) | C |
| `0x70005f1c74` | vector length-error helper: throws for the `std::vector` at `+0x4c0` of `x0` | C |
| `0x70005f1c90` | looks up a key node and allocates it with operator new | I |
| `0x70005f1db0` | looks up a key node, allocating it for `f_70005f4f50` | I |
| `0x70005f1ed0` | looks up a key node and allocates the new node | I |
| `0x70005f1fe0` | looks up a key node and allocates a replacement node | I |
| `0x70005f20f0` | resizes the 16-byte-element vector using operator new and free | I |
| `0x70005f2260` | looks up a key node and allocates it with operator new | I |
| `0x70005f2370` | looks up a key node and allocates it with operator new | I |
| `0x70005f2480` | looks up a key node and allocates it with operator new | I |
| `0x70005f2590` | recursively frees tree nodes at `+0x0` and `+0x8` | I |
| `0x70005f2610` | zeroes the serializer state reached through `+0x648` and `+0x650` (slot 208 of the class vtable) | I |
| `0x70005f29f0` | sets flag bit 0x1 and `0x800` in the objects at `+0x450`/`+0x4a0` | I |
| `0x70005f2ae0` | returns a 32-bit id from `+0xc18` or the `+0xc28` chain | I |
| `0x70005f2bc0` | copies one 32-bit word from `x2` to `x0`, returns 1 | I |
| `0x70005f2bd0` | converts the float at `x2` to a signed int at `x0` | I |
| `0x70005f2bf0` | bit-copies the float at `x2` into `x0` as an int | I |
| `0x70005f2c00` | converts the int at `x2` to a float at `x0` | I |
| `0x70005f2c20` | copies one byte from `x2` to `x0`, returns 1 | I |
| `0x70005f2c30` | stores whether the word at `x2` is nonzero as a byte | I |
| `0x70005f2c50` | copies one 64-bit word from `x2` to `x0`, returns 1 | I |
| `0x70005f2c60` | copies two 32-bit words from `x2` to `x0`, returns 1 | I |
| `0x70005f2c80` | copies two 32-bit words from `x2` to `x0`, returns 1 | I |
| `0x70005f2ca0` | copies two 32-bit words from `x2` to `x0`, returns 1 | I |
| `0x70005f2cc0` | maps an enum id through the table at `+0xbf8` into `x0` | I |
| `0x70005f2d00` | copies a 12-byte struct from `x2` to `x0`, returns 1 | I |
| `0x70005f2d20` | copies a 12-byte struct from `x2+0xc` unless mask `0x22` | I |
| `0x70005f2d80` | copies a 12-byte struct from `x2+0xc` unless mask `0x22` | I |
| `0x70005f2e00` | copies a struct from `x2+0x10` unless mask `0x22` | I |
| `0x70005f2e80` | chooses `x2` or `x2+0xc` by flags in `x1` and copies 12 bytes | I |
| `0x70005f2eb0` | copies a 12-byte struct only when flag bit0 is set | I |
| `0x70005f2ed0` | compares ids against the table at `+0x4a8` and returns match | I |
| `0x70005f2f20` | maps an enum id through `+0xbf8`, storing 16 bytes at `x0` | I |
| `0x70005f2f60` | copies a 12-byte struct from `x2+0xc` and zeroes the tail | I |
| `0x70005f2fc0` | reads the 12-byte struct at `x2+0xc` behind the `0x22` mask | I |
| `0x70005f3030` | selects `x2+0x20` or `x2+0x30` by flag bit1 and copies 16 bytes | I |
| `0x70005f3070` | picks an identity float pair or `x2+0xc` by flag bit1 | I |
| `0x70005f30b0` | copies a 12-byte struct and pads word `+0xc` with `x8` | I |
| `0x70005f30d0` | forwards the conversion to `f_70013e9204` and returns 1 | I |
| `0x70005f30f0` | checks flag bits then dispatches to `f_70013e9e7c` and `f_70013ea0dc` | I |
| `0x70005f3380` | checks flag bits then dispatches the conversion to `f_70013e9e7c` | I |
| `0x70005f35e0` | forwards the conversion to `f_70013e9c64` and returns 1 | I |
| `0x70005f3600` | loads eight floats from `x2`, takes fabs, calls `f_70013e9c64` | I |
| `0x70005f36d0` | flag checks then dispatches the conversion to `f_70013eb074` | I |
| `0x70005f39b0` | converts and stores 7 at `x0+0x14` and 0 at `+0x18` | I |
| `0x70005f3c40` | copies a `0x2c`-byte struct from `x2` when flag bit0 is set | I |
| `0x70005f3cd0` | copies a struct from `x2`, zeroing the words at `+0xc` and `+0x38` | I |
| `0x70005f3d30` | copies fields `+0x28`/`+0x38` and `+0x8`..`+0x30` from `x2` | I |
| `0x70005f3d80` | sums four float pairs from `x2` into `x0+0x20` | I |
| `0x70005f3e30` | initialises the bounds struct from `x2` fields at `+0xc`/`+0x14` | I |
| `0x70005f3eb0` | copies 32 bytes from `x2` to `x0`, returns 1 | I |
| `0x70005f3ed0` | subtracts the `x0` vector fields and returns 1 minus flag bit0 | I |
| `0x70005f3f50` | subtracts the `x0` vector fields and returns 1 minus flag bit0 | I |
| `0x70005f3fd0` | computes an atan2f angle and builds the rotation with sinf/cosf | C |
| `0x70005f40c0` | computes a rotation from the angle at `x0+0x18` with sinf/cosf | C |
| `0x70005f41d0` | copies two 12-byte records from `x2` to `x0` | I |
| `0x70005f4200` | returns 0 on flag, else stores 2, 1, 0 at `x0+0xc` | I |
| `0x70005f42f0` | copies three words from `x2` to `x0` when the flags allow | I |
| `0x70005f4340` | forwards the conversion to `f_700000e2f0` and returns 1 | I |
| `0x70005f4360` | forwards the conversion to `f_700054a348` and returns 1 | I |
| `0x70005f4380` | reports deleted-object misuse then constructs the object at frame`-0x8` | C |
| `0x70005f43e0` | Flux float attribute conversion: converts the float at `x2` and appends it with the "`%.5f`" format... | C |
| `0x70005f4420` | convert-attribute slot 209: maps the hint enum "`NoHint`"/"`Translation`"/"`DirectionUp`"/"... | C |
| `0x70005f4620` | guarded lazy init returning the `std::string` "`Method_RecurseGroup`" at class data `+0xde0` | C |
| `0x70005f46b0` | builds a `NodeList` from JSON data via `f_70005f4800` | I |
| `0x70005f4800` | walks the "`NodeList`" at `+0x0` and serialises each node, borrowing temporaries from the memory/gr... | C |
| `0x70005f4d70` | builds a `NodeList` then returns the pointer offset `+0xdf0` | I |
| `0x70005f4ec0` | guarded lazy init returning the `std::string` "`FluxGroup`" at class data `+0xdf0` (plain call, 22 ca... | C |
| `0x70005f4f50` | constructs a class-broker node, zeroing `+0x88` then tail `f_70005fb570` | I |
| `0x70005f4fc0` | reads node flags at `+0x5c`/`+0x5e` and resolves the node | I |
| `0x70005f50e0` | walks the node list from `+0x0`, freeing entries via `f_70005f5390` | I |
| `0x70005f5390` | releases a node chain via `f_7000604c60` family then `f_70005c1610` | I |
| `0x70005f55b8` | sets the vtable from class data `+0x6a0`, releases the `+0x130` member unless it is the `+0x110` inline... | I |
| `0x70005f5650` | tests the node at `+0x8` via `f_7000605b40` and rebuilds its group | I |
| `0x70005f5768` | stores the allocator result at `+0x18` then registers via `f_70005f6560` | I |
| `0x70005f57a0` | walks the list at `+0x0` visiting nodes via `f_70005f4fc0` | I |
| `0x70005f5980` | releases the old list then rebuilds it via `f_70005f57a0` | I |
| `0x70005f5b00` | resolves the node at `+0x18` and logs `FluxNodeArchive` work | I |
| `0x70005f5bf0` | tests the node at `+0x8` with `f_7000605970` then rebuilds its group | I |
| `0x70005f5d10` | loads an archive node via `f_70005f5b00` then frees the old chain | I |
| `0x70005f5fe0` | compares node ids against `+0x3b0`, forwarding to `f_700054a348` | I |
| `0x70005f6174` | releases the `std::string` at `+0x20` of the object that `x0`'s first field points at, when non-null | I |
| `0x70005f6190` | builds the vector at `+0x88` with operator new and `f_70005f7bc4` | I |
| `0x70005f6480` | queries `f_70005ee6d0` when flag bit0 of `x2` is set | I |
| `0x70005f64fc` | compares field `+0x20` against the global at `+0x7b0`, returns bool | I |
| `0x70005f6518` | compares field `+0x28` against the global at `+0x7b0`, returns bool | I |
| `0x70005f6534` | keeps the larger of `+0x20` and `x1` contents, returns change flag | I |
| `0x70005f6560` | stores the key at `+0x20` and inserts the node into the map | I |
| `0x70005f6644` | tests bit 11 of the 24-bit flags at `+0x5c` of the "`FluxGroup`" at `+0x0`, then runs the guarded typ... | C |
| `0x70005f6760` | checks flag `+0xa0` then walks the node list at `+0x30` | I |
| `0x70005f68a8` | rebuilds the list at `+0xd08` using `f_70005fc370` | I |
| `0x70005f6a50` | rebuilds the list at `+0xd08` via `f_70006056d0` | I |
| `0x70005f6bbc` | calls `f_70005f6190` then `f_70005f6c10`, storing the result at `+0x18` | I |
| `0x70005f6c10` | compares nodes and re-sorts the entries via `f_70005f7ce0` | I |
| `0x70005f6d30` | iterates the map at `+0x8` calling `f_70005fb050` per entry | I |
| `0x70005f6fbc` | recursive group pass that first initialises the "`Method_RecurseGroup`" label at `+0xde0`, then wal... | C |
| `0x70005f71c4` | checks the node id against `+0x3b0`, tail `f_7000605ac0` | I |
| `0x70005f7220` | registers a node keyed by the `+0x3b0` global via `f_70005f6560` | I |
| `0x70005f72d8` | tests the node via `f_70005f5650` then stores a new entry at `+0x18` | I |
| `0x70005f7310` | recurse-group visitor that matches child nodes by handle through `f_7000604c60`/`f_7000604d30`/f_7000... | C |
| `0x70005f7640` | same handle-matching recursion, entering through the child list at `+0x8` of the group node | C |
| `0x70005f7870` | inserts a node into the map keyed from `x2` | I |
| `0x70005f7a6c` | reads the list at `+0xd00` and calls `f_70005b2bd0` per entry | I |
| `0x70005f7bc0` | empty function, 5 lines: prologue and return only; called from `0x700060bf20` and `0x7001a52960` | I |
| `0x70005f7bc4` | initialises a `0x40`-byte record at `x19` with two allocations | I |
| `0x70005f7c40` | frees the vector at `+0x18` through `f_700054b114` | I |
| `0x70005f7ce0` | sorts the node array with qsort then visits it via `f_70005f7f00` | C |
| `0x70005f7f00` | walks nodes calling `f_70005f8430` and `f_70005fc720` per entry | I |
| `0x70005f8410` | comparator subtracting the sort keys at node`+0x18` | I |
| `0x70005f8430` | resolves a node through the global at `+0x40` with guarded init | I |
| `0x70005f86f0` | dispatches the `FluxNodeGroup` vtable at `+0x7a0` to build the group's node tree, calling `f_70005f8`... | C |
| `0x70005f8950` | clones a node: operator new of `0x50` bytes, children copied via `f_70005f9df0`, name from "Method_De... | C |
| `0x70005f8c60` | clones a `0x30`-byte node and forwards the "`Method_Broadcaster`" name via `f_70006076c0` | C |
| `0x70005f8e70` | clone that first initialises the "`Method_RecurseGroup`" label at `+0xde0`, then copies the node wi... | C |
| `0x70005f90d0` | clone of the `FluxNodeGroup` node: `0x50` bytes via operator new, children copied via `f_70005fa558` | C |
| `0x70005f93e0` | clone of the NLjson node: `0x50` bytes via operator new, children copied via `f_70005fa9e4` | C |
| `0x70005f96f0` | clone of the `ImGui`-tree node: `0x30` bytes via operator new, named through the Dear `ImGui` helper f_... | C |
| `0x70005f98f4` | compares the nodes at `+0x20` and frees the copies | I |
| `0x70005f9a30` | empty function, 5 lines: prologue and return only (slot 0 of the node vtable `0x70021847a0`) | I |
| `0x70005f9a34` | frees the node object at `x0` (tail to free); slot 1 of vtable `0x70021847a0` | C |
| `0x70005f9a38` | allocates a `0x10`-byte object pointing at class data `+0x7a0` | I |
| `0x70005f9a5c` | stores the class data pointer at `+0x7a0` into *`x1` (type-info setter, vtable slot 3) | I |
| `0x70005f9a6c` | empty function, 5 lines: prologue and return only (slot 4 of vtable `0x70021847a0`) | I |
| `0x70005f9a70` | frees the object at `x0` (tail to free); slot 5 of vtable `0x70021847a0` | C |
| `0x70005f9a74` | constructs a `0xa8`-byte node chosen by the type tag at `+0x10` | I |
| `0x70005f9af0` | destructor: sets the vtable from class data `+0x6e0` and releases the `+0x40` child member via f_7000... | I |
| `0x70005f9b6c` | deleting destructor: installs the `+0x6e0` vtable, releases the `+0x40` child, then tail-calls free | I |
| `0x70005f9bf4` | invokes the virtual at vtable`+0x30` on the `+0x40` child; falls back to the stub `f_70005f9c2c` when null | I |
| `0x70005f9c2c` | tail-calls the `"Method_Describe"` name accessor `f_7000607000` (vtable slot 3) | C |
| `0x70005f9c30` | allocates the `0x50`-byte object and copies children via `f_70005f9df0` | I |
| `0x70005f9df0` | clones a node tree comparing the fields at `+0x20` | I |
| `0x70005f9f2c` | moves the node pointer from `+0x0` to `+0x8` then frees | I |
| `0x70005f9f44` | empty function, 5 lines: prologue and return only (slot 0 of vtable `0x7002184820`) | I |
| `0x70005f9f48` | frees the object at `x0` (tail to free); slot 1 of vtable `0x7002184820` | C |
| `0x70005f9f4c` | allocates a `0x10`-byte object pointing at class data `+0x820` | I |
| `0x70005f9f70` | stores the class data pointer at `+0x820` into *`x1` (type-info setter) | I |
| `0x70005f9f80` | empty function, 5 lines: prologue and return only (slot 4 of vtable `0x7002184820`) | I |
| `0x70005f9f84` | frees the object at `x0` (tail to free); slot 5 of vtable `0x7002184820` | C |
| `0x70005f9f88` | formats the member count (masked `0x3ffff`) through the "`%d members.`" text based at `+0x96e` | C |
| `0x70005f9fa4` | releases the member at `+0x10` then tail `f_70006076c0` | I |
| `0x70005f9fe8` | virtual thunk: rebases this by the offset at `+0x20` and tail-dispatches the target slot | I |
| `0x70005fa004` | tail-calls the `"Method_Broadcaster"` name accessor `f_70006076c0` (vtable slot 3) | C |
| `0x70005fa008` | allocates a `0x30`-byte object and initialises it | I |
| `0x70005fa0b8` | releases the member at `+0x10`, returns pointer offset `+0xde0` | I |
| `0x70005fa0fc` | adjustor thunk for the `FluxNodeGroup` vtable: `+0x20` rebase of this, then tail dispatch | I |
| `0x70005fa118` | returns the lazily built `std::string` "`Method_RecurseGroup`" at class data `+0xde0` | C |
| `0x70005fa1a8` | allocates a `0x30`-byte object then tail `f_7000607120` | I |
| `0x70005fa258` | destructor of the `FluxNodeGroup` interface: installs the vtable from `+0x6f8` and releases the `+0x40`... | C |
| `0x70005fa2d4` | deleting destructor for the same interface: `+0x6f8` vtable install, `+0x40` release, then free | C |
| `0x70005fa35c` | invokes the virtual at vtable`+0x30` on the `+0x40` child; stub `f_70005fa394` when the pointer is null | I |
| `0x70005fa394` | slot 3 of the `FluxNodeGroup` vtable: tail-calls the `"Method_FluxNodeGroup"` name accessor `f_7000607120` | C |
| `0x70005fa398` | allocates a `0x50`-byte object copying via `f_70005fa558` | I |
| `0x70005fa558` | clones a node tree then frees the source via `f_70005b19d0` | I |
| `0x70005fa694` | empty function, 5 lines: prologue and return only (slot 0 of vtable `0x7002184910`) | I |
| `0x70005fa698` | frees the object at `x0` (tail to free); slot 1 of vtable `0x7002184910` | C |
| `0x70005fa69c` | allocates a `0x10`-byte object pointing at class data `+0x910` | I |
| `0x70005fa6c0` | stores the class data pointer at `+0x910` into *`x1` (type-info setter) | I |
| `0x70005fa6d0` | empty function, 5 lines: prologue and return only (slot 4 of vtable `0x7002184910`) | I |
| `0x70005fa6d4` | frees the object at `x0` (tail to free); slot 5 of vtable `0x7002184910` | C |
| `0x70005fa6d8` | copies the pointer at *`x1` into *`x2` (type-info out-parameter, vtable slot 6) | I |
| `0x70005fa6e4` | destructor of the NLjson interface: installs the vtable from class data `+0x700`, releases `+0x40` | C |
| `0x70005fa760` | deleting destructor for the NLjson interface: `+0x700` vtable install, `+0x40` release, then free | C |
| `0x70005fa7e8` | dispatches the virtual at `+0x30` on the `+0x40` NLjson child; stub `f_70005fa820` on the null path | I |
| `0x70005fa820` | tail-calls the `"Method_NLjson"` name accessor `f_70006075a0` | C |
| `0x70005fa824` | allocates a `0x50`-byte object copying via `f_70005fa9e4` | I |
| `0x70005fa9e4` | clones a node tree then frees the source via `f_70005b19d0` | I |
| `0x70005fab20` | empty function, 5 lines: prologue and return only (slot 0 of the `NodeList` vtable `0x7002184990`) | I |
| `0x70005fab24` | frees the object at `x0` (tail to free); slot 1 of the `NodeList` vtable | C |
| `0x70005fab28` | allocates a `0x10`-byte object tied to class `+0x990`, tail `f_70005f4800` | I |
| `0x70005fab4c` | stores the class data pointer at `+0x990` into *`x1` (type-info setter for the `NodeList` type) | I |
| `0x70005fab5c` | empty function, 5 lines: prologue and return only (slot 4 of the `NodeList` vtable) | I |
| `0x70005fab60` | frees the object at `x0` (tail to free); slot 5 of the `NodeList` vtable | C |
| `0x70005fab64` | runs the "NodeList" walker `f_70005f4800` with the flag taken from `LD32[x2+0x8]` | C |
| `0x70005fab7c` | releases the member at `+0x10` then tail `f_700061cd50` | I |
| `0x70005fabc0` | virtual thunk in the `ImGui` node vtable: rebases this by `+0x20` and tail-dispatches | I |
| `0x70005fabdc` | tail-calls the Dear `ImGui` helper `f_700061cd50` (slot 3 of the `ImGui` node vtable) | C |
| `0x70005fabe0` | allocates a `0x30`-byte object and fills its fields | I |
| `0x70005fac90` | boolean getter on the `FluxGroup` object: 1 when the field at `+0x100` is non-zero | C |
| `0x70005faca0` | slot 1 of the `FluxGroup` vtable: returns the `std::string` "`FluxGroup`" lazily built at class dat... | C |
| `0x70005fad30` | releases the `+0xa8` string member of the `FluxGroup` name holder and closes the guard block | C |
| `0x70005fae24` | forwards `x1` to the virtual at `+0x30` of the `FluxGroup` helper object at `+0x130` | I |
| `0x70005fae60` | slot 5 of the `FluxGroup` vtable: invokes the callable at `+0x100` and traps when it is empty | I |
| `0x70005fafb0` | slot 6 of the `FluxGroup` vtable: checks `x1` and `+0x100`, then traps when the callable is empty | I |
| `0x70005fb050` | resizes the 8-byte-element vector with operator new and free | I |
| `0x70005fb1d4` | vector length-error helper for the `+0x4c0` container; five callers, all list rebuilds | C |
| `0x70005fb1f0` | stores vtable`+0x6c0` then releases member `+0x10` via `f_700061e000` | I |
| `0x70005fb264` | empty 12-byte function with no operations | H |
| `0x70005fb270` | walks the node chain at `+0x0` and frees it | I |
| `0x70005fb3f0` | reads the list at `+0xd00` then runs a line-tagged check `0x122` | I |
| `0x70005fb570` | class-broker accessor for "`FluxGroup`": registers the label once under the `+0xdf8` guard | C |
| `0x70005fb730` | nlohmann JSON iterator `operator->`: switches on the value type and asserts the object/array iter... | C |
| `0x70005fb8f0` | serialises the `NodeList` to JSON through `f_70005fba60` | I |
| `0x70005fba60` | nlohmann JSON value: default-initialises the type byte and pointer, then runs `assert_invariant` | C |
| `0x70005fbb40` | recursively frees the node children at `+0x0` and `+0x8` | I |
| `0x70005fbb90` | nlohmann JSON const_iterator `operator->`: same type switch, building the proxy via `f_70005fbd60` | C |
| `0x70005fbd60` | parses a JSON node into the list, freeing old nodes | I |
| `0x70005fbe80` | nlohmann JSON iterator `operator==`: compares the two m_object pointers and asserts they are non-... | C |
| `0x70005fc020` | allocates a node and inserts it via `f_70005fc120` | I |
| `0x70005fc120` | orders and inserts the node by its key at `+0x8` | I |
| `0x70005fc354` | vector length-error helper for the `+0x4c0` container, called from `0x70005f6190` | C |
| `0x70005fc370` | rebuilds the vector over range `+0x0`/`+0x10` via `f_70005eb5ec` | I |
| `0x70005fc590` | reshapes the 8-byte-element vector with operator new for `RecurseGroup` | I |
| `0x70005fc720` | rebuilds a vector using a /3 element count, tail `f_70005c1610` | I |
| `0x70005fc904` | vector length-error helper for the `+0x4c0` container, called from `0x70005fc720` | C |
| `0x70005fc920` | zeroes the serializer scratch behind the `+0x710` pointer (`+0x10`, `+0x20`, `+0x38`, `+0x90`) for slot 210 | I |
| `0x70005fca50` | guarded lazy init returning the `std::string` "`FluxFileGuid`" at class data `+0x80` | C |
| `0x70005fcae0` | destructor-shaped: installs the vtable from `+0x518`, releases the `+0x130` member unless it is the +... | I |
| `0x70005fcb78` | same shape with vtable source `+0x528`: releases the `+0x130` member and tail-calls `f_70005c1610` | I |
| `0x70005fcc10` | clears the member list then initialises it via `f_70005ff2f0` | I |
| `0x70005fcc60` | destroys members via `f_70005fcd40` then frees the tree `f_70005ff4a8` | I |
| `0x70005fcd40` | tears down the node list calling `f_70005fde20` and `f_70005ff4a8` | I |
| `0x70005fcf10` | loads class metadata and allocates the member broker | I |
| `0x70005fd2a0` | builds the class broker then calls `f_70005fd5b0` | I |
| `0x70005fd5b0` | walks the member map at `+0xd08`, freeing via `f_70005ff4a8` | I |
| `0x70005fda20` | loads the node map then delegates to `f_70005fd5b0` | I |
| `0x70005fde20` | walks the list at `+0x10` freeing each node | I |
| `0x70005fdf10` | loads a class from JSON, allocating members and nodes | I |
| `0x70005fe59c` | empty function, 5 lines: prologue and return only; called from `0x70005fdf10` | I |
| `0x70005fe5a0` | boolean getter on the `FluxFileGuid` object: 1 when the field at `+0x100` is non-zero | C |
| `0x70005fe5b0` | slot 1 of the `FluxFileGuid` vtable: returns the lazily built `std::string` "`FluxFileGuid`" at `+0x80` | C |
| `0x70005fe640` | slot 2 of the `FluxFileGuid` vtable: releases the `+0xa8` string member and closes the guard | C |
| `0x70005fe734` | slot 3 of the `FluxFileGuid` vtable: forwards `x1` to the virtual at `+0x30` of the `+0x130` helper | I |
| `0x70005fe770` | slot 5 of the `FluxFileGuid` vtable: invokes the callable at `+0x100`, trapping when empty | I |
| `0x70005fe8c0` | slot 6 of the `FluxFileGuid` vtable: checks `x1` and `+0x100`, then tail-calls the empty stub `f_70005fe95c` | I |
| `0x70005fe95c` | empty function, 5 lines: prologue and return only; tail target of `f_70005fe8c0` | I |
| `0x70005fe960` | boolean getter on the `FluxFileGuidManager` object: 1 when the field at `+0x100` is non-zero | C |
| `0x70005fe970` | guarded lazy init returning the `std::string` "`FluxFileGuidManager`" at class data `+0x90` | C |
| `0x70005fea00` | slot 2 of the `FluxFileGuidManager` vtable: releases the `+0xa8` string member and closes the guard | C |
| `0x70005feaf4` | slot 3 of the `FluxFileGuidManager` vtable: forwards `x1` to the virtual at `+0x30` of the `+0x130` helper | I |
| `0x70005feb30` | slot 5 of the `FluxFileGuidManager` vtable: invokes the callable at `+0x100`, trapping when empty | I |
| `0x70005fec80` | slot 6 of the `FluxFileGuidManager` vtable: checks `x1` and `+0x100`, then traps when the callable is e... | I |
| `0x70005fed20` | class-broker accessor for "`FluxFileGuid`": registers the label once under the `+0x88` guard | C |
| `0x70005feee0` | nlohmann JSON iterator `operator->`, second copy (15 callers), building the proxy via `f_7000569aa0` | C |
| `0x70005ff0a0` | serialises class metadata to JSON via `f_70005ff210` | I |
| `0x70005ff210` | nlohmann JSON value default-init plus `assert_invariant`, then tail-calls `f_70005ff2f0` | C |
| `0x70005ff2f0` | class-broker accessor for "`FluxFileGuidManager`": registers the label once under the `+0x98` guard | C |
| `0x70005ff4a8` | recursively frees tree nodes at `+0x0` and `+0x8` | I |
| `0x70005ff4f0` | vector length-error helper for the `+0x4c0` container; four callers, trap=3 | C |
| `0x70005ff510` | looks up a key node and allocates it with operator new | I |
| `0x70005ff620` | recursively frees child nodes at `+0x0` and `+0x8` | I |
| `0x70005ff680` | looks up a key node and allocates it with operator new | I |
| `0x70005ff7a0` | large member builder walking entry ranges via `f_7000600730` | I |

</details>

---

_Generated by `tools/map_functions_doc.py` from `work/map/index/` (and `work/map/saves/schema.json` for Save schema). `tools/map_roles.py` and `tools/save_schema.py` build that input from the game's code and saves. The pages are rebuilt on every run, so edit the tools, not the output._
