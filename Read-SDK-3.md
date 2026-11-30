_Tags: C string, symbol or import; I inferred via shape of code or call graph; H inferred via neighbours._

Region SDK, part 3 of 3: 3,000 functions read from their own code (1,668 confirmed by a string or a named callee, 1,332 inferred from the operations, 0 guesses). The roles are unverified; the audit is on [Read roles](Read-roles).

Rows are in address order, folded in 256 KB bands. The columns are the address, the role in plain words, and the tag that records what the reader relied on.

<details>
<summary><code>0x7004d40000</code> to <code>0x7004d7ffff</code> · 544 functions</summary>

| Address | Role | Tag |
|---|---|---|
| `0x7004d719e8` | `nn::os::WaitEvent` forwarder: adds 0x8 to the event pointer and tail-calls `nn::os::WaitEvent` | C |
| `0x7004d719f0` | `nn::os::ClearEvent` forwarder: adds 0x8 to the argument and tail-calls `nn::os::ClearEvent` | C |
| `0x7004d719f8` | `nn::util::AsyncExecution` constructor: stores `x1` at `+0x0` and clears the pointer at `+0x8` | C |
| `0x7004d71a00` | `nn::util::AsyncExecution` move constructor: copies both words from `x1` into `x0`, then zeroes the source | C |
| `0x7004d71a18` | `nn::util::AsyncExecution:` when the handle at `+0x8` is non-null, calls `f_70052386b0` and locks the S... | C |
| `0x7004d71a5c` | null test: returns 1 when the pointer at `+0x8` is non-zero and 0 when it is null | I |
| `0x7004d71a6c` | `nn::util::AsyncExecution:` takes the `SdkMutexType` at (*`x0`)`+0x18` twice and clears the handle at `+0x8` | C |
| `0x7004d71aa8` | swaps the two words at `x0` with a zeroed pair, bracketed by calls `f_70052386c0` and `f_70052386d0` | I |
| `0x7004d71af4` | creates the `nn::os` system event at `+0x20` (manual clear, initially signaled) and signals it; 3 unr... | C |
| `0x7004d71b80` | locks the `SdkMutexType` at (*`x0`)`+0x8`, runs the 55-op wait loop gated on the flag at `+0xc`, signals... | C |
| `0x7004d71c9c` | `nn::util::FileInputStream` init: zeroes `+0x10`/`+0x30`/`+0x50`, writes the `+0x38` halfword, takes the vt... | C |
| `0x7004d71cdc` | 4-byte tail thunk into `nn::util::detail` at `f_7005238650`, no argument changes | C |
| `0x7004d71ce0` | 4-byte tail thunk into `nn::util::detail` at `f_7005238620`, passing the arguments unchanged | C |
| `0x7004d71ce4` | 4-byte tail thunk into `nn::util::detail` at `f_7005238630` | C |
| `0x7004d71ce8` | 4-byte tail thunk into `nn::util::detail` at `f_7005238640` | C |
| `0x7004d71cec` | 4-byte tail thunk into `nn::util::detail` at `f_7005238650` (second entry point to the same target) | C |
| `0x7004d71cf0` | `nn::util::FileOutputStream` init: vtable from *(`x8+0x258`)`+0x10`, zeroes `+0x10`/`+0x20`/`+0x30`/`+0x40`/`+0x48` | C |
| `0x7004d71d1c` | 4-byte tail thunk into `nn::util::detail` at `f_70052386a0` | C |
| `0x7004d71d20` | 4-byte tail thunk into `nn::util::detail` at `f_7005238660` | C |
| `0x7004d71d24` | 4-byte tail thunk into `nn::util::detail` at `f_7005238670` | C |
| `0x7004d71d28` | 4-byte tail thunk into `nn::util::detail` at `f_7005238680` | C |
| `0x7004d71d2c` | 4-byte tail thunk into `nn::util::detail` at `f_7005238690` | C |
| `0x7004d71d30` | tail thunk into `f_70052386a0` whose 16-byte body also carries 3 unreachable trap sites | I |
| `0x7004d71d40` | `nn::util::GetTemporaryPath:` calls `f_700522f3d0` (`nn::diag::detail`) after a bare frame setup; 1 tra... | C |
| `0x7004d71d50` | `nn::util::GenerateUuidVersion5:` re-mixes the 16 input bytes, forces the version and variant bits,... | C |
| `0x7004d71da0` | `nn::util::GenerateUuid:` fills 16 stack bytes with `nn::os::GenerateRandomBytes`(`0x10`), then masks t... | C |
| `0x7004d71e0c` | IBinder::IBinder copy constructor: copies the vptr from `x1` and the secondary base pointer to `x0` +... | C |
| `0x7004d71e24` | empty function, 4 bytes: prologue and return only (IBinder::~IBinder stub) | I |
| `0x7004d71e28` | unreachable trap stub, 4 bytes: 1 `rt_udf` site and no operations (IBinder::~IBinder variant) | I |
| `0x7004d71e2c` | unreachable trap stub, 4 bytes: 1 `rt_udf` site, no operations (third IBinder::~IBinder variant) | I |
| `0x7004d71e30` | unreachable trap stub, 4 bytes: 1 `rt_udf` site, no operations (fourth IBinder::~IBinder variant) | I |
| `0x7004d71e34` | unreachable trap stub, 4 bytes: 1 `rt_udf` site, no operations (fifth IBinder::~IBinder variant) | I |
| `0x7004d71e38` | IBinder::queryLocalInterface: stores 0 through the out pointer in `x8` | C |
| `0x7004d71e40` | IBinder::localBinder: returns null | C |
| `0x7004d71e48` | IBinder::remoteBinder: returns null | C |
| `0x7004d71e50` | IBinder::checkSubclass: returns 0 | C |
| `0x7004d71e58` | BBinder::BBinder copy constructor: installs both vptrs from `x1`, nulls `+0x8` and fixes the secondar... | C |
| `0x7004d71e88` | BBinder::BBinder constructor: runs `RefBase`::`RefBase` on `x0+0x18`, then installs the two vptrs and s... | C |
| `0x7004d71ec4` | BBinder::isBinderAlive: returns 1 | C |
| `0x7004d71ecc` | BBinder::pingBinder: returns 0 | C |
| `0x7004d71ed4` | BBinder::getInterfaceDescriptor: lazily builds the descriptor under `__cxa_guard` and returns the S... | C |
| `0x7004d71f58` | BBinder::transact: rewinds the Parcel with setDataPosition(0), writes the code with writeInt32 an... | C |
| `0x7004d7200c` | BBinder::getNativeHandle: jumps through the vtable slot at vptr`+0x90`, no body of its own | C |
| `0x7004d72018` | empty 8-byte stub: prologue and return only (BBinder::linkToDeath) | I |
| `0x7004d72020` | empty 8-byte stub: prologue and return only (BBinder::unlinkToDeath) | I |
| `0x7004d72028` | BBinder::dump: returns 0 | C |
| `0x7004d72030` | BBinder::attachObject: allocates `0x50` bytes with `NvOsAlloc`, initialises its mutex, then links it... | C |
| `0x7004d72110` | BBinder::findObject: locks the mutex of the object list at `+0x8` and looks the key up with f_7004d... | C |
| `0x7004d7216c` | BBinder::detachObject: locks the object-list mutex and removes the key through `f_7004d72c68` | C |
| `0x7004d721b8` | empty function, 4 bytes: prologue and return only (BBinder::localBinder stub) | I |
| `0x7004d721bc` | BBinder destructor: reinstalls the vptrs, tears down the object list with `f_7004d72b10` and frees... | C |
| `0x7004d72210` | BBinder::~BBinder complete object: resets the vptrs, frees the object list and tail-calls `RefBase`... | C |
| `0x7004d7226c` | BBinder::~BBinder for the base subobject (`x0` + *(vptr`-0x18`)): frees the object list, then tail-ca... | C |
| `0x7004d722d0` | BBinder deleting destructor: frees the object list and the `NvOsAlloc` block, then tail-calls `HeapO`... | C |
| `0x7004d72340` | BBinder deleting destructor (adjusted this): frees the object list and calls `HeapObject`::operator... | C |
| `0x7004d723c0` | BBinder::onTransact: matches the transaction codes `0x5f444d50` and `0x5f52`.. and marshals strings/f... | C |
| `0x7004d72508` | install the vptr from *(`x8+0xd18`)`+0x10`, call `VectorImpl`::finish_vector, then tail-call `VectorImpl`... | C |
| `0x7004d7253c` | BBinder::onGetNativeHandle: writes 0 to *`x2` and a zero byte to *`x3`, i.e. reports no native handle | C |
| `0x7004d7254c` | `BpRefBase`::`BpRefBase`: copies the vptr from `x1`, then extendObjectLifetime, incStrong and createWea... | C |
| `0x7004d725d4` | `BpRefBase`::`BpRefBase` with the embedded `RefBase` at `x0+0x20`: `RefBase`::`RefBase`, then incStrong and c... | C |
| `0x7004d72670` | `BpRefBase`::~`BpRefBase`: copies the vptrs, releases the remote object with `RefBase`::decStrong and t... | C |
| `0x7004d726d0` | `BpRefBase`::~`BpRefBase` for the embedded `RefBase` variant: releases the remote object, then tail-cal... | C |
| `0x7004d7273c` | `BpRefBase`::~`BpRefBase` for the adjusted base subobject (`x0` + *(vptr`-0x18`)): releases the object an... | C |
| `0x7004d727b0` | `BpRefBase` deleting destructor: releases the remote object, destroys `RefBase` and tail-calls `HeapOb`... | C |
| `0x7004d72824` | `BpRefBase` deleting destructor for the adjusted this: releases the object, destroys `RefBase`, then... | C |
| `0x7004d728a0` | android_atomic_or forwarder: passes `x0+0x18` as the target word and 1 as the bits, tail-calling an... | C |
| `0x7004d728ac` | `BpRefBase`::onFirstRef: ORs 1 into the flag word at (this + *[vptr`-0x20`])`+0x18` via android_atomic_or | C |
| `0x7004d728c4` | `BpRefBase`::onLastStrongRef: when the remote object at `+0x8` is present, releases it with `RefBase`::... | C |
| `0x7004d728e4` | `BpRefBase`::onLastStrongRef for the adjusted this (vptr`-0x28`): releases the object at `+0x8` through... | C |
| `0x7004d7290c` | `BpRefBase`::onIncStrongAttempted: forwards to weakref_type::attemptIncStrong on the weak ref at +0... | C |
| `0x7004d72928` | `BpRefBase`::onIncStrongAttempted for the adjusted this (vptr`-0x30`): attemptIncStrong on the weak r... | C |
| `0x7004d7294c` | vector deleting destructor: vptr from *(`x8+0xd18`)`+0x10`, finish_vector, ~`VectorImpl`, then tail `NvO`... | C |
| `0x7004d72990` | constructs `x2` String16 objects 8 bytes apart by calling String16::String16 in a loop | C |
| `0x7004d729d0` | destroys `x2` String16 objects 8 bytes apart by calling String16::~String16 in a loop | C |
| `0x7004d72a10` | copies `x3` String16 elements with the String16 copy constructor, stepping both pointers by 8; 1 tr... | C |
| `0x7004d72a60` | second String16 bulk-copy loop over `x3` elements, stepping the source by 8 per iteration | C |
| `0x7004d72aa8` | tail thunk into memmove, turning the element count `x3` into a byte count of 8*`x3` | C |
| `0x7004d72abc` | byte-identical second entry point to the memmove thunk at `0x7004d72aa8`: 8*`x3` bytes from `x1` to `x0` | C |
| `0x7004d72ad0` | builds a `SortedVectorImpl` of `0x20`-byte elements and installs the vtable at *(`x8+0x4f0`)`+0x10` | C |
| `0x7004d72b10` | destroys an object list: walks the count at `+0x10` (17 ops elided), clears the `SortedVectorImpl` an... | C |
| `0x7004d72b94` | inserts a keyed object into the sorted vector: `SortedVectorImpl`::indexOf first, `SortedVectorImpl`:... | C |
| `0x7004d72c14` | looks a key up in the sorted vector and returns the pointer at entry`+0x8`, or 0 when indexOf repor... | C |
| `0x7004d72c68` | removes a key from the sorted vector by calling `SortedVectorImpl`::remove | C |
| `0x7004d72c8c` | constructs the binder object: `RefBase` on `x0+0x90`, IBinder init, `nn::os::InitializeMutex`, the obje... | C |
| `0x7004d72dc8` | vtable slot 0: locks the mutex at `+0x10`, unwraps the weak ref at `+0x78` and copies a Parcel-quoted... | C |
| `0x7004d72ed8` | vtable slot 1 getter: returns 1 when the 32-bit field at `+0x30` is non-zero, else 0 | I |
| `0x7004d72ee8` | vtable slot 2: builds the request Parcel with code `0x5f50`.., dispatches through vptr`+0x28`, then r... | C |
| `0x7004d72f80` | vtable slot 3: transacts a Parcel carrying the file descriptor `x1` through Parcel::writeFileDescri... | C |
| `0x7004d7304c` | `BpBinder`::transact: returns early when the handle at `+0x30` is 0, else hands the request to IPCThr... | C |
| `0x7004d730c0` | `BpBinder`::getNativeHandle: for a non-zero handle at `+0x30` asks IPCThreadState::getNativeHandle | C |
| `0x7004d73124` | empty 8-byte stub: prologue and return only (`BpBinder`::linkToDeath) | I |
| `0x7004d7312c` | `BpBinder`::unlinkToDeath: locks the mutex at `+0x10` and returns `x9` or the 32-bit field at `+0x34` whe... | C |
| `0x7004d73174` | vtable slot 0: locks the mutex at `+0x10` and registers the death recipient in the sorted list at +... | C |
| `0x7004d731f8` | vtable slot 1: looks an entry up in the sorted list at `+0x40` under the mutex and returns the look... | C |
| `0x7004d73268` | vtable slot 2: unlinks an entry from the sorted list at `+0x40` while holding the mutex | C |
| `0x7004d732bc` | empty 4-byte vtable method: prologue and return only, no operations | I |
| `0x7004d732c0` | tears a binder down: notifies IPCThreadState (`f_7004d7fd3c`, `f_7004d7fce0`), then the String8/Strin... | C |
| `0x7004d73364` | vtable slot 1 destructor: runs `f_7004d732c0` with the global at `+0xd30`, then `RefBase`::~`RefBase` on... | C |
| `0x7004d73390` | same destructor for the adjusted this (`x0` + *(vptr`-0x18`)): `f_7004d732c0` then `RefBase`::~`RefBase` at... | C |
| `0x7004d733c8` | vtable slot 2 deleting destructor: `f_7004d732c0`, `RefBase`::~`RefBase`, then `HeapObject`::operator delete | C |
| `0x7004d733fc` | second deleting destructor variant for the adjusted this: `f_7004d732c0`, `RefBase`::~`RefBase`, `HeapOb`... | C |
| `0x7004d7343c` | `BpBinder`::onFirstRef: reports the handle at `+0x8` to IPCThreadState through `f_7004d7fbe4` when a th... | C |
| `0x7004d73474` | `BpBinder`::onFirstRef for the adjusted this (vptr`-0x20`): same `f_7004d7fbe4` call with the handle fr... | C |
| `0x7004d734b4` | `BpBinder`::onLastStrongRef: reports the handle at `+0x8` to IPCThreadState via `f_7004d7fc38` | C |
| `0x7004d734ec` | `BpBinder`::onLastStrongRef for the adjusted this (vptr`-0x28`): `f_7004d7fc38` with the handle at `+0x8` | C |
| `0x7004d7352c` | `BpBinder`::onIncStrongAttempted: asks IPCThreadState::attemptIncStrongHandle for the handle at +0x... | C |
| `0x7004d73560` | `BpBinder`::onIncStrongAttempted for the adjusted this (vptr`-0x30`): attemptIncStrongHandle with the... | C |
| `0x7004d735a0` | small accessor returning this`+0x88`; called by IPCThreadState::getNativeHandle and four siblings | I |
| `0x7004d735a8` | small accessor returning this`+0x80`, used by android::flatten_binder | I |
| `0x7004d735b0` | installs the vptr from *(`x8+0xd28`)`+0x10`, calls `VectorImpl`::finish_vector, then tail-calls `SortedV`... | C |
| `0x7004d735e4` | vector deleting destructor: vptr from *(`x8+0xd28`)`+0x10`, finish_vector, ~`SortedVectorImpl`, then ta... | C |
| `0x7004d73620` | empty function, 4 bytes: prologue and return only, no operations | I |
| `0x7004d73624` | unreachable stub, 12 bytes: 2 `rt_udf` trap sites and no operations | I |
| `0x7004d73630` | copies `x3` blocks of `0x40` bytes from `x2` to `x1`, storing up to `+0x28` of each block; 2 trap sites | I |
| `0x7004d736c0` | second `0x40`-byte block copy over `x3` elements, this one also storing a pair at `+0x30`; 3 trap sites | I |
| `0x7004d73750` | copies 32-byte blocks backwards from the end of the range, count derived as `ROR64`(`x3`,59)&~`0x1f`; 3... | I |
| `0x7004d737f0` | third forward copy loop over `x3` `0x40`-byte blocks, storing through `+0x28` like the first; 3 trap sites | I |
| `0x7004d73878` | three-way comparison of the 64-bit keys at *`x1` and *`x2`, returning -1, 0 or 1 in `x0` | I |
| `0x7004d73898` | IInterface::IInterface copy constructor: copies the vptr from `x1` and fixes the secondary base poi... | C |
| `0x7004d738b0` | empty function, 4 bytes: prologue and return only (IInterface::~IInterface stub) | I |
| `0x7004d738b4` | unreachable trap stub, 4 bytes: 1 `rt_udf` site, no operations (IInterface::~IInterface variant) | I |
| `0x7004d738b8` | unreachable trap stub, 4 bytes: 1 `rt_udf` site, no operations (third IInterface::~IInterface variant) | I |
| `0x7004d738bc` | unreachable trap stub, 4 bytes: 1 `rt_udf` site, no operations (fourth IInterface::~IInterface vari... | I |
| `0x7004d738c0` | unreachable trap stub, 4 bytes: 1 `rt_udf` site, no operations (fifth IInterface::~IInterface variant) | I |
| `0x7004d738c4` | IInterface::asBinder: calls the vtable slot at vptr`+0x10` and addrefs the returned IBinder with Re... | C |
| `0x7004d73910` | twin of the asBinder wrapper at `0x7004d738c4`: vptr`+0x10` call, then `RefBase`::incStrong on a non-nu... | C |
| `0x7004d7395c` | asBinder variant that returns early when `x0` is null, else dispatches vptr`+0x10` and addrefs the bi... | C |
| `0x7004d739b0` | asBinder variant that loads the object from *`x0` first, dispatches vptr`+0x10` and addrefs the resul... | C |
| `0x7004d73a08` | releases a binder pointer: when the pointer at *`x0` is non-null, tail-calls `RefBase`::decStrong on... | C |
| `0x7004d73a28` | IMemory::fastPointer: gets the heap with `HeapCache`::get_heap(*(this`+0xb68`)), dispatches vptr`+0x28`... | C |
| `0x7004d73a98` | IMemory::pointer: dispatches the vtable slot at vptr`+0x20` with an offset/zero pair and releases t... | C |
| `0x7004d73b2c` | IMemory::size: dispatches vptr`+0x20` with `x1` = 0 and returns the size left at `sp+0x8` | C |
| `0x7004d73b7c` | `BpMemory`::`BpMemory`: IInterface::IInterface on `x1+0x18`, `BpRefBase` setup, then copies the size fiel... | C |
| `0x7004d73c14` | `BpMemory`::`BpMemory` with the embedded `RefBase` at `+0x40`: `RefBase`::`RefBase`, IInterface init and `BpRe`... | C |
| `0x7004d73ca0` | `BpMemory` destructor: resets the vptrs from *(`x8+0xd68`), releases its members and tail-calls `RefBa`... | C |
| `0x7004d73d2c` | `BpMemory` destructor variant storing the base vptr at `x0+0x0` and the `+0x20` member's vptr, then des... | C |
| `0x7004d73db8` | `BpMemory` destructor for the adjusted this (`x0` + *(vptr`-0x18`)): vtable fixups from a global table... | C |
| `0x7004d73e4c` | `BpMemory` deleting destructor: vtable fixups, member releases, `RefBase`::~`RefBase`, then `HeapObject`:... | C |
| `0x7004d73ee0` | `BpMemory` deleting destructor that stores the base vptr at `x0+0x0` before freeing with `HeapObject`::... | C |
| `0x7004d73f74` | `BpMemory` deleting destructor for the adjusted this: vtable fixups at `+0x598` and `HeapObject`::opera... | C |
| `0x7004d74010` | remote heap query (120 lines): parcels the interface token, transacts, then IMemoryHeap::asInterf... | C |
| `0x7004d741b8` | 5-line accessor returning this`+0xb70`, i.e. the address of a member object | I |
| `0x7004d741c4` | IMemory::asInterface: returns the local object addrefed, else allocates a `BpMemory` proxy with Hea... | C |
| `0x7004d74330` | unreachable trap stub, 4 bytes: 1 `rt_udf` site, no operations (vtable slot) | I |
| `0x7004d74334` | unreachable trap stub, 4 bytes: 1 `rt_udf` site, no operations (second vtable slot) | I |
| `0x7004d74338` | unreachable trap stub, 4 bytes: 1 `rt_udf` site, no operations (third vtable slot) | I |
| `0x7004d7433c` | unreachable trap stub, 4 bytes: 1 `rt_udf` site, no operations (fourth vtable slot) | I |
| `0x7004d74340` | `MemoryBase` constructor: IInterface::IInterface on `x1+0x18`, then BBinder, storing the heap pointer... | C |
| `0x7004d743c0` | `MemoryBase` destructor: destroys the embedded BBinder at `+0x8` and tail-calls IInterface::~IInterface | C |
| `0x7004d743f4` | unreachable trap stub, 4 bytes: 1 `rt_udf` site, no operations (fifth slot of the same vtable) | I |
| `0x7004d743f8` | unreachable trap stub, 4 bytes: 1 `rt_udf` site, no operations (sixth slot of the same vtable) | I |
| `0x7004d743fc` | unreachable trap stub, 4 bytes: 1 `rt_udf` site, no operations (seventh slot of the same vtable) | I |
| `0x7004d74400` | unreachable trap stub, 4 bytes: 1 `rt_udf` site, no operations (eighth slot of the same vtable) | I |
| `0x7004d74404` | unreachable trap stub, 4 bytes: 1 `rt_udf` site, no operations (ninth slot of the same vtable) | I |
| `0x7004d74408` | unreachable trap stub, 4 bytes: 1 `rt_udf` site, no operations (tenth slot of the same vtable) | I |
| `0x7004d7440c` | `BnMemory`::onTransact: on transaction code 1 checks the interface token, writes the strong binder... | C |
| `0x7004d74504` | adjustor thunk: subtracts 0x8 from `x0` and tail-calls `BnMemory`::onTransact | C |
| `0x7004d7450c` | `BpMemoryHeap`::`BpMemoryHeap`: IInterface::IInterface, `BpRefBase` for the remote heap, then `nn::os::I`... | C |
| `0x7004d745c0` | `BpMemoryHeap` constructor with the embedded `RefBase` at `+0x68`: `RefBase`::`RefBase`, IInterface init, B... | C |
| `0x7004d7466c` | tears a heap proxy down: close() on its fd, releases the binder, then `HeapCache`::free_heap and we... | C |
| `0x7004d747a0` | destructor wrapper: runs `f_7004d7466c` with the global at `+0xd78`, then `RefBase`::~`RefBase` on this`+0x68` | C |
| `0x7004d747cc` | destructor wrapper variant: adjusts this by `-0x8`, runs `f_7004d7466c`, then `RefBase`::~`RefBase` on th... | C |
| `0x7004d747fc` | destructor wrapper for the adjusted this (`x0` + *(vptr`-0x18`)): `f_7004d7466c` then `RefBase`::~`RefBase`... | C |
| `0x7004d74834` | deleting destructor wrapper: `f_7004d7466c`, `RefBase`::~`RefBase` at `+0x68`, then `HeapObject`::operator... | C |
| `0x7004d74868` | deleting destructor wrapper for the `-0x8` adjusted this: `f_7004d7466c`, `RefBase`::~`RefBase` at `+0x60`,... | C |
| `0x7004d748a4` | deleting destructor wrapper for the vptr-adjusted this: `f_7004d7466c`, `RefBase`::~`RefBase`, `HeapObje`... | C |
| `0x7004d748e4` | fills the heap description lazily: when the field at `+0x24` is unset it runs `f_7004d74a74` under th... | C |
| `0x7004d74a74` | the IPC behind that fill: parcels the interface token, reads back the file descriptor and the int... | C |
| `0x7004d74c68` | IMemoryHeap::getInterfaceDescriptor: returns the pointer stored at `+0x278` | C |
| `0x7004d74c74` | vtable slot 0: refreshes the heap through `f_7004d748e4` and returns the 32-bit field at `+0x24` | C |
| `0x7004d74c98` | vtable slot 1: refreshes through `f_7004d748e4` and returns the 64-bit field at `+0x28` | C |
| `0x7004d74cbc` | vtable slot 2: refreshes through `f_7004d748e4` and returns the 64-bit field at `+0x30` | C |
| `0x7004d74ce0` | vtable slot 3: refreshes through `f_7004d748e4` and returns the 32-bit field at `+0x38` | C |
| `0x7004d74d04` | vtable slot 4: refreshes through `f_7004d748e4` and returns the 32-bit field at `+0x3c` | C |
| `0x7004d74d28` | IMemoryHeap::asInterface: returns the local heap addrefed, else builds a `BpMemoryHeap` proxy with... | C |
| `0x7004d74ebc` | IMemoryHeap::IMemoryHeap: IInterface::IInterface on `x1+0x8` and installs both vptrs | C |
| `0x7004d74ef8` | adjustor thunk: adds 0x8 to `x1` and tail-calls IInterface::~IInterface | C |
| `0x7004d74f00` | unreachable trap stub, 4 bytes: 1 `rt_udf` site, no operations (IMemoryHeap::~IMemoryHeap) | I |
| `0x7004d74f04` | unreachable trap stub, 4 bytes: 1 `rt_udf` site, no operations (second IMemoryHeap::~IMemoryHeap va... | I |
| `0x7004d74f08` | unreachable trap stub, 4 bytes: 1 `rt_udf` site, no operations (third IMemoryHeap::~IMemoryHeap var... | I |
| `0x7004d74f0c` | unreachable trap stub, 4 bytes: 1 `rt_udf` site, no operations (fourth IMemoryHeap::~IMemoryHeap va... | I |
| `0x7004d74f10` | `BnMemoryHeap`::`BnMemoryHeap`: IInterface::IInterface on `x1+0x18`, then BBinder, storing the heap poi... | C |
| `0x7004d74f90` | `BnMemoryHeap` destructor: destroys the embedded BBinder at `+0x8` and tail-calls IInterface::~IInter... | C |
| `0x7004d74fc4` | unreachable trap stub, 4 bytes: 1 `rt_udf` site, no operations (`BnMemoryHeap`::~`BnMemoryHeap`) | I |
| `0x7004d74fc8` | unreachable trap stub, 4 bytes: 1 `rt_udf` site, no operations (second `BnMemoryHeap`::~`BnMemoryHeap`... | I |
| `0x7004d74fcc` | unreachable trap stub, 4 bytes: 1 `rt_udf` site, no operations (third `BnMemoryHeap`::~`BnMemoryHeap` v... | I |
| `0x7004d74fd0` | unreachable trap stub, 4 bytes: 1 `rt_udf` site, no operations (fourth `BnMemoryHeap`::~`BnMemoryHeap`... | I |
| `0x7004d74fd4` | unreachable trap stub, 4 bytes: 1 `rt_udf` site, no operations (fifth `BnMemoryHeap`::~`BnMemoryHeap` v... | I |
| `0x7004d74fd8` | unreachable trap stub, 4 bytes: 1 `rt_udf` site, no operations (sixth `BnMemoryHeap`::~`BnMemoryHeap` v... | I |
| `0x7004d74fdc` | `BnMemoryHeap`::onTransact: on code 1 checks the token and replies with the heap fd (writeFileDescr... | C |
| `0x7004d750b4` | adjustor thunk: subtracts 0x8 from `x0` and tail-calls `BnMemoryHeap`::onTransact | C |
| `0x7004d750bc` | heap proxy destructor: vptrs from *(`x8+0xd40`) and *(`x9+0xd48`), destroys the sorted vector and mut... | C |
| `0x7004d7512c` | heap proxy destructor for the adjusted this: vtable fixups from the two globals at `+0xd40`/`+0xd48`,... | C |
| `0x7004d751a4` | heap proxy deleting destructor: vtable fixups, finish_vector, ~`SortedVectorImpl`, `FinalizeMutex`, t... | C |
| `0x7004d75220` | second heap proxy deleting destructor, using the vptr-adjusted this before `HeapObject`::operator d... | C |
| `0x7004d752a4` | thunk: tail-calls `HeapCache`::free_heap | C |
| `0x7004d752a8` | `HeapCache`::free_heap: locks the cache mutex, finds the entry by indexOf, erases it with `VectorImp`... | C |
| `0x7004d753e8` | `HeapCache`::find_heap: under the cache mutex resolves the heap by indexOf and returns it addrefed... | C |
| `0x7004d756b0` | `HeapCache`::free_heap overload taking a weak-ref slot: promotes it with createWeak, frees the heap... | C |
| `0x7004d75718` | `HeapCache`::get_heap: zeroes the out slot, locks the cache mutex and returns the heap found by ind... | C |
| `0x7004d758c0` | unreachable trap stub: 4 bytes, one `rt_udf` site and no operations | I |
| `0x7004d758c4` | `rt_udf` trap stub: the whole 4-byte body is a single trap, nothing else | I |
| `0x7004d758c8` | returns the 64-bit field at `x0+0x10` | I |
| `0x7004d758d0` | trap-only stub: 4 bytes and one `rt_udf`, no calls, no operations | I |
| `0x7004d758d4` | empty trap stub: a single `rt_udf` fills its 4-byte body | I |
| `0x7004d758d8` | unreachable stub: one `rt_udf` site, nothing executable | I |
| `0x7004d758dc` | trap stub: 4 bytes of `rt_udf` only, no prologue or body | I |
| `0x7004d758e0` | unreachable trap stub with no operations, 4 bytes long | I |
| `0x7004d758e4` | `rt_udf`-only stub: 4 bytes, no calls, no loads or stores | I |
| `0x7004d758e8` | vtable slot 0: returns this + 0x8, the address of the member at `+0x8` | I |
| `0x7004d758f0` | vtable slot 1: returns this + `0xb70` | I |
| `0x7004d758fc` | vtable slot 3: strzcmp16 compare of the String16 reached through `x1`, then tail-calls `RefBase`::inc... | C |
| `0x7004d75998` | vtable-less twin of slot 3: strzcmp16 compare then incStrong, result = `x8` + `LD64[x9-0x18]` | C |
| `0x7004d75a38` | returns this + `0xb70`, the address of the field at `+0xb70` | I |
| `0x7004d75a44` | trap stub: one `rt_udf`, no operations, part of a vtable-layout block | I |
| `0x7004d75a48` | unreachable stub: single `rt_udf` site, 4 bytes | I |
| `0x7004d75a4c` | `rt_udf` trap stub, no executable body | I |
| `0x7004d75a50` | trap-only stub: 4 bytes and nothing but a trap | I |
| `0x7004d75a54` | unreachable trap stub with no operations | I |
| `0x7004d75a58` | `rt_udf` stub: 4 bytes, no calls, no memory operations | I |
| `0x7004d75a5c` | returns the 64-bit field at `x0+0x10` | I |
| `0x7004d75a64` | trap stub: single `rt_udf`, 4 bytes | I |
| `0x7004d75a68` | unreachable stub: one `rt_udf` and no operations | I |
| `0x7004d75a6c` | trap-only 4-byte stub, part of the same vtable block | I |
| `0x7004d75a70` | `rt_udf` trap stub with no executable body | I |
| `0x7004d75a74` | unreachable trap stub, 4 bytes | I |
| `0x7004d75a78` | trap stub: one `rt_udf` site and no operations | I |
| `0x7004d75a7c` | returns this + 0x8, the address of the member at `+0x8` | I |
| `0x7004d75a84` | returns the 64-bit field at `x0+0x278` | I |
| `0x7004d75a90` | strzcmp16 compare of the string at `x1`, then tail-calls `RefBase`::incStrong, using the field at `+0x278` | C |
| `0x7004d75b2c` | strzcmp16 compare of the string at `x1` then incStrong, returning `x8` plus the offset at `LD64[x9-0x18]` | C |
| `0x7004d75bcc` | returns the 64-bit field at `x0+0x278` | I |
| `0x7004d75bd8` | trap stub, 4 bytes, no operations | I |
| `0x7004d75bdc` | unreachable `rt_udf` stub with no body | I |
| `0x7004d75be0` | trap-only stub: single `rt_udf` in 4 bytes | I |
| `0x7004d75be4` | `rt_udf` trap stub, no calls and no memory accesses | I |
| `0x7004d75be8` | destructor: installs the vtable from `[x8+0xd48]+0x10`, runs `VectorImpl`::finish_vector, tails Sorte... | C |
| `0x7004d75c1c` | deleting destructor: same finish_vector + `SortedVectorImpl` teardown, then tail-calls `NvOsFree` | C |
| `0x7004d75c60` | clears a run of `0x20`-byte slots: stores 0 at the head of each and counts down from `x2`/4 | I |
| `0x7004d75ce0` | destroys an array of `sp`<> at `x1+0x10`: decStrong/decWeak for each of `x2` elements | C |
| `0x7004d75d60` | copies a run of `sp`<> elements from `x1+0x10`, taking a weak then a strong reference on each of `x3` | C |
| `0x7004d75df0` | the same `sp`<> run copy without the trap guard: incWeak/incStrong over `x3` elements from `x1+0x10` | C |
| `0x7004d75e70` | moves a run of `sp`<> objects (`x3` elements, `0x20`-byte stride) taking new refs and dropping the old... | C |
| `0x7004d75f50` | `sp`<> run move with a zero initial value: incWeak/incStrong/decStrong/decWeak around copies of `x3`... | C |
| `0x7004d76020` | compares two 16-bit-pair keys in `x1` and `x2` and returns a negative, zero or positive difference | I |
| `0x7004d76060` | vtable slot 17: builds the IMemoryHeap object (operator new `0x68`, `RefBase`, mutex, `SortedVectorImp`... | C |
| `0x7004d76170` | vtable slot 18: builds a String16 from `x1+0x2c4` and forwards the named service lookup to `f_7004c0`... | C |
| `0x7004d761c0` | vtable slot 19: initializes a mutex with `nn::os::InitializeMutex` then tail-calls `f_7004c005c0` wit... | C |
| `0x7004d76280` | vtable slot 20: creates a `0x4000`-byte `nn::lmem` heap at `+0x30`, stores it, then initializes a mutex | C |
| `0x7004d762c0` | returns this + `0xb80` | I |
| `0x7004d762cc` | IServiceManager::asInterface: checks the binder at `x0` and returns the interface, allocating a Bp... | C |
| `0x7004d76434` | `BpServiceManager` constructor: runs IInterface::IInterface on `x1+0x8` and installs the vtable and o... | C |
| `0x7004d76470` | non-deleting destructor: tail-calls IInterface::~IInterface on `x1+0x8` | C |
| `0x7004d76478` | trap stub: one `rt_udf`, 4 bytes, no operations | I |
| `0x7004d7647c` | unreachable `rt_udf` stub with no body | I |
| `0x7004d76480` | trap-only stub: 4 bytes and a single trap | I |
| `0x7004d76484` | empty stub: 12 bytes holding three trap sites and no operations | I |
| `0x7004d76490` | `BnServiceManager`::onTransact: dispatches codes 1..4, reading a String16 and writing a strong bind... | C |
| `0x7004d7669c` | forwards to `BnServiceManager`::onTransact with `x0 - 0x8`, a binder this-adjustor | C |
| `0x7004d766a4` | trap stub, 4 bytes, no operations | I |
| `0x7004d766a8` | unreachable `rt_udf` stub, no executable body | I |
| `0x7004d766ac` | returns the 64-bit field at `x0+0x10` | I |
| `0x7004d766b4` | trap-only 4-byte stub | I |
| `0x7004d766b8` | `rt_udf` trap stub with no operations | I |
| `0x7004d766bc` | unreachable trap stub, 4 bytes | I |
| `0x7004d766c0` | trap stub: single `rt_udf` site and nothing else | I |
| `0x7004d766c4` | destructor chain: `BpRefBase` on `x0`+8, IInterface, then tail `RefBase`::~`RefBase` on `x0+0x28` | C |
| `0x7004d76704` | deleting destructor: same `BpRefBase`/IInterface/`RefBase` chain, then tail `HeapObject`::operator delete | C |
| `0x7004d7674c` | polls a binder service through vtable slot `+0x28` until `[x19]` is set, sleeping between tries, then... | C |
| `0x7004d7693c` | Bp proxy transaction: two Parcels, writes the interface token and a String16, then reads a strong... | C |
| `0x7004d769d8` | Bp proxy transaction with arguments: token, String16, strong binder and int32 written, then readE... | C |
| `0x7004d76a9c` | constant stub: shape=const, 8 bytes, no operations listed | I |
| `0x7004d76aa4` | constant stub: 7 lines and no listed operations (shape=const) | I |
| `0x7004d76aac` | empty stub: 20 bytes with three trap sites and no operations | I |
| `0x7004d76ac0` | proxy call returning a list: writes the token and an int32, then reads String16 replies into a Ve... | C |
| `0x7004d76bb8` | destructor of the proxy at `x0`-8: `BpRefBase`, IInterface, then tail `RefBase`::~`RefBase` | C |
| `0x7004d76c00` | deleting destructor of the proxy at `x0`-8: `BpRefBase`/IInterface/`RefBase` chain then `HeapObject`::ope... | C |
| `0x7004d76c50` | destructor of the virtual-base proxy: adjusts by vtable[`-0x18`], then `BpRefBase`, IInterface, `RefBa`... | C |
| `0x7004d76c98` | deleting destructor of the virtual-base proxy: vtable[`-0x18`] adjust, teardown chain, then operato... | C |
| `0x7004d76ce8` | Allocation::Allocation: runs `MemoryBase`::`MemoryBase` on `x1+0x8`, copies the vtable and bumps the st... | C |
| `0x7004d76d64` | the `RefBase`-rooted Allocation constructor: `RefBase` at `x0+0x40`, then `MemoryBase`::`MemoryBase` with x... | C |
| `0x7004d76e08` | releases a `MemoryBase` block: copies the vtable and `+0x20`, decStrong, ~`MemoryBase`, then reports st... | C |
| `0x7004d76efc` | destructor: runs the shared teardown `f_7004d76e08` on the heap in `x1+0xdb0`, then tails `RefBase`::~R... | C |
| `0x7004d76f28` | destructor variant for the `x0`-8 form: `f_7004d76e08` then `RefBase`::~`RefBase` on `x19+0x38` | C |
| `0x7004d76f58` | destructor of the virtual-base form: vtable[`-0x18`] adjust, teardown `f_7004d76e08`, then `RefBase`::~... | C |
| `0x7004d76f90` | deleting destructor: `f_7004d76e08`, `RefBase`::~`RefBase` on `x19+0x40`, then tail `HeapObject`::operator... | C |
| `0x7004d76fc4` | deleting destructor for the `x0`-8 form: teardown then `RefBase`::~`RefBase` on `x19+0x38` and operator d... | C |
| `0x7004d77000` | deleting destructor of the virtual-base form: vtable[`-0x18`] adjust, teardown, `RefBase`::~`RefBase` o... | C |
| `0x7004d77040` | `MemoryDealer`::`MemoryDealer`: `RefBase` ctor, allocates the `0x68`-byte heap object, takes the buffer f... | C |
| `0x7004d770ec` | `MemoryDealer`::~`MemoryDealer`: frees the block map through `f_7004d774b0` and `NvOsFree`, then tails Re... | C |
| `0x7004d77150` | deleting `MemoryDealer` destructor: `MemoryDealer`::~`MemoryDealer` then tail `HeapObject`::operator delete | C |
| `0x7004d77174` | `MemoryDealer`::allocate: locks the mutex, calls the allocator `f_7004d77514`, unlocks, then builds a... | C |
| `0x7004d77294` | `MemoryDealer`::allocator: returns the field at `+0x18` | C |
| `0x7004d7729c` | `MemoryDealer`::heap: returns this + `0x10` | C |
| `0x7004d772a4` | `MemoryDealer`::deallocate: forwards to `f_7004d772b0` with the allocator read from `+0x18` | C |
| `0x7004d772b0` | the real deallocate: locks the mutex, walks the block list at `+0x20`, frees the block with `NvOsFre`... | I |
| `0x7004d773b4` | `MemoryDealer`::dump: locks the mutex, builds the report in a String8 via `f_7004d77730` and unlocks | C |
| `0x7004d7740c` | dealer construction helper: initializes the mutex at `x19+0x20`, zeroes the list head and allocates... | I |
| `0x7004d774b0` | frees the dealer's block map: walks the list at `+0x20` freeing nodes with `NvOsFree`, then `nn::os::F`... | I |
| `0x7004d77514` | allocator core: searches the free list for a block of `x1` bytes and splits it, taking a new block... | I |
| `0x7004d77730` | formats the heap statistics with snprintf "`size allocated: %u (%u KB)`" and appends them to a St... | C |
| `0x7004d778b4` | `MemoryBase`::`MemoryBase`: runs `f_7004d74340` on `x1+0x8`, copies the vtable and bumps the strong count | C |
| `0x7004d77948` | the `RefBase`-rooted `MemoryBase` constructor: `RefBase` at `x0+0x38`, then `f_7004d74340` on `x8+0x8`, then... | C |
| `0x7004d779e0` | vtable slot 2: hands the field at `+0x28` out through `x1` and `+0x20` through `x2`, then tail-calls `RefB`... | I |
| `0x7004d77a1c` | `MemoryBase`::~`MemoryBase`: copies the vtable, `+0x78` and `+0x80` into the base, decStrong, then f_7004... | C |
| `0x7004d77a7c` | destructor: installs vtables from `+0xdc8` (`+0x18`, `+0x68`, `+0x138`), tears the base down via `f_7004d7`... | I |
| `0x7004d77aec` | destructor variant for the `x19`-8 form: writes the second vtable at `[x19-0x8]`, `f_7004d743c0`, tails... | I |
| `0x7004d77b60` | destructor of the virtual-base form: vtable[`-0x18`] adjust, `+0x18`/`+0x68`/`+0x138` vtables, `f_7004d743`... | I |
| `0x7004d77bd8` | deleting destructor: vtables from `+0xdc8`, `f_7004d743c0`, `RefBase`::~`RefBase`, then tail `HeapObject`::... | C |
| `0x7004d77c50` | deleting destructor of the `x19`-8 form: `[x19-0x8]` vtable store, `f_7004d743c0`, `RefBase`::~`RefBase`, t... | I |
| `0x7004d77ccc` | deleting destructor of the virtual-base form: vtable[`-0x18`] adjust, teardown, `RefBase`::~`RefBase`,... | I |
| `0x7004d77d4c` | constructs the dealer's `BnMemoryHeap` member: `RefBase` at `+0x58`, `BnMemoryHeap` ctor, buffer from `NvO`... | I |
| `0x7004d77e00` | `BnMemoryHeap` teardown: frees the buffer with `NvOsFree`, runs ~`BnMemoryHeap` and tails `RefBase`::~Ref... | I |
| `0x7004d77e68` | `BnMemoryHeap` teardown for the virtual-base form: vtable[`-0x20`] adjust, `NvOsFree`, ~`BnMemoryHeap`, t... | I |
| `0x7004d77edc` | `BnMemoryHeap` teardown for the `x0`-8 form: `LD64[x0-0x8]` vtable offset, `NvOsFree`, ~`BnMemoryHeap`, tai... | I |
| `0x7004d77f50` | `BnMemoryHeap` teardown for the vtable[`-0x18`] form: `NvOsFree`, ~`BnMemoryHeap`, tails `RefBase`::~`RefBase` | I |
| `0x7004d77fc4` | deleting `BnMemoryHeap` teardown: vtables `+0x20`/`+0x130`/`+0x270`/`+0x1a0`, `NvOsFree`, ~`BnMemoryHeap`, `RefB`... | I |
| `0x7004d78040` | deleting `BnMemoryHeap` teardown of the vtable[`-0x20`] form: `x19` = `x0` + offset, `NvOsFree`, ~`BnMemoryH`... | I |
| `0x7004d780c4` | deleting `BnMemoryHeap` teardown of the `x0`-8 form: `LD64[x0-0x8]` offset, `NvOsFree`, ~`RefBase`, then op... | I |
| `0x7004d78148` | deleting `BnMemoryHeap` teardown of the vtable[`-0x18`] form: `NvOsFree`, ~`BnMemoryHeap`, ~`RefBase`, oper... | I |
| `0x7004d781cc` | returns the 32-bit field at `x0+0x8` | I |
| `0x7004d781d4` | returns the 32-bit field at `+0x8` of the base reached through vtable[`-0x38`] | I |
| `0x7004d781e8` | returns the 64-bit field at `x0+0x18` | I |
| `0x7004d781f0` | returns the 64-bit field at `+0x18` of the base reached through vtable[`-0x40`] | I |
| `0x7004d78204` | returns the 64-bit field at `x0+0x10` | I |
| `0x7004d7820c` | returns the 64-bit field at `+0x10` of the base reached through vtable[`-0x48`] | I |
| `0x7004d78220` | returns the 32-bit field at `x0+0x20` | I |
| `0x7004d78228` | returns the 32-bit field at `+0x20` of the base reached through vtable[`-0x50`] | I |
| `0x7004d7823c` | returns the 32-bit field at `x0+0x34` | I |
| `0x7004d78244` | returns the 32-bit field at `+0x34` of the virtual base reached through vtable[`-0x58`] | I |
| `0x7004d78260` | Parcel object-table update: switches on the object type at `[x1]` (0..3) and acquires or drops the... | I |
| `0x7004d78390` | releases one Parcel object: switches on the type at `[x1]` (0..4), decStrong/decWeak, and closes th... | I |
| `0x7004d784e0` | android::flatten_binder: writes a flat binder object of type `0x7f` for the IBinder in `x1` into the... | C |
| `0x7004d785e0` | android::flatten_binder for a weak/local binder: promotes with attemptIncStrong, writes the flat... | C |
| `0x7004d78710` | android::unflatten_binder: reads the `0x28`-byte flat object from the Parcel in `x1` and returns the... | C |
| `0x7004d78900` | Parcel::readObject: takes the `0x28`-byte flat object at the read position and advances the positio... | C |
| `0x7004d789e0` | android::unflatten_binder for the weak form: createWeak/incWeak/decWeak around the flat object, r... | C |
| `0x7004d78c10` | Parcel::Parcel: zeroes the state and sets the capacity hint `0x100` at `+0x48` | C |
| `0x7004d78c34` | Parcel::initState: resets the parcel fields to zero and sets `+0x48` to `0x100` | C |
| `0x7004d78c58` | forwards to Parcel::freeDataNoInit with unchanged arguments | C |
| `0x7004d78c60` | Parcel::freeDataNoInit: releases the object table (`ProcessState`::self, `f_7004d78390`, decStrong) a... | C |
| `0x7004d78d28` | Parcel::data: returns the buffer pointer at `+0x8` | C |
| `0x7004d78d30` | Parcel::dataSize: returns the larger of `+0x10` and `+0x20` | C |
| `0x7004d78d44` | Parcel::dataAvail: returns `+0x10` minus `+0x20`, or 0 when the subtraction would borrow | C |
| `0x7004d78d58` | Parcel::dataPosition: returns the position at `+0x20` | C |
| `0x7004d78d60` | Parcel::dataCapacity: returns the capacity at `+0x18` | C |
| `0x7004d78d68` | Parcel::setDataSize: grows the buffer through continueWrite when needed, then stores the new size... | C |
| `0x7004d78da0` | Parcel::continueWrite: reallocates the data buffer with `NvOsAlloc` and memcpy, moving the object t... | C |
| `0x7004d790e8` | Parcel::setDataPosition: stores the new position and clears `+0x40` and the byte at `+0x48` | C |
| `0x7004d790f8` | Parcel::setDataCapacity: when the new capacity exceeds `+0x18` it hands off to continueWrite, other... | C |
| `0x7004d79110` | Parcel::setData: restarts the write at the given capacity via restartWrite, then memcpy's the pay... | C |
| `0x7004d79180` | Parcel::restartWrite: frees the old buffer, resizes with `NvOsRealloc` and re-creates the object ta... | C |
| `0x7004d792e0` | Parcel::appendFrom: appends another parcel's data and object table, growing with `NvOsRealloc` and... | C |
| `0x7004d79560` | Parcel::growData: computes 1.5x(`+0x10` + `x1`) as the new capacity and forwards to continueWrite | C |
| `0x7004d79584` | Parcel::pushAllowFds: saves the allow-fd byte at `+0x4b`, clears it when `x1` is set, and returns the... | C |
| `0x7004d7959c` | Parcel::restoreAllowFds: writes the saved allow-fd byte back at `+0x4b` | C |
| `0x7004d795b0` | Parcel::hasFileDescriptors: checks the flags at `+0x49`/`+0x4a` and scans the object table at `+0x30` w... | C |
| `0x7004d79640` | Parcel::scanForFds: walks the object table at `+0x28`/`+0x30` looking for type 4 entries and caches t... | C |
| `0x7004d796b8` | Parcel::writeInterfaceToken: reserves 4 bytes, writes the token header and appends the String16 name | C |
| `0x7004d7975c` | Parcel::writeInt32: reserves 4 bytes at the position and stores the integer in `x1` there | C |
| `0x7004d79800` | Parcel::writeString16 for a String16: takes the pointer at `x1` and the length from `[x1-0x10]` and t... | C |
| `0x7004d79820` | Parcel::checkInterface: asks the interface at `x1` for its descriptor through vtable[`+0x8`], then ta... | C |
| `0x7004d79854` | Parcel::enforceInterface: reads the token with readInplace, bounds-checks it and compares it agai... | C |
| `0x7004d79914` | Parcel::readInt32: reads 4 bytes through `f_7004d7b8f0` and returns them, or 0 on error | C |
| `0x7004d79940` | Parcel::readString16Inplace: reads the length, rejects anything above `0x7ffffffe` and returns a po... | C |
| `0x7004d799b8` | Parcel::objects: returns the object table pointer at `+0x28` | C |
| `0x7004d799c0` | Parcel::foreachObject: walks the `x22` entries at `+0x28` and invokes the caller's function for each | C |
| `0x7004d79a20` | Parcel::objectsCount: returns the object count at `+0x30` | C |
| `0x7004d79a28` | Parcel::errorCheck: returns the status word at `+0x0` | C |
| `0x7004d79a30` | Parcel::setError: stores the status word at `+0x0` | C |
| `0x7004d79a38` | Parcel::finishWrite: advances the position by `x1` and raises the used size at `+0x10` when it overta... | C |
| `0x7004d79a5c` | Parcel::writeUnpadded: grows the buffer when needed and memcpy's `x2` bytes from `x1` without padding | C |
| `0x7004d79b3c` | Parcel::write: rounds `x2` up to 4 bytes, grows the buffer with continueWrite and memcpy's the payload | C |
| `0x7004d79c38` | Parcel::writeInplace: rounds `x1` up to 4, reserves that many bytes and returns a pointer to them | C |
| `0x7004d79d18` | Parcel::writeInt32Array: writes the element count and memcpy's `x2` int32 values into the parcel | C |
| `0x7004d79ec8` | Parcel::writeByteArray: writes the length and memcpy's `x2` bytes into the parcel | C |
| `0x7004d7a0c0` | Parcel::writeInt64: reserves 8 aligned bytes at the position and stores the 64-bit value from `x1` | C |
| `0x7004d7a16c` | Parcel::writePointer: reserves 8 bytes and stores the pointer value `x1` there | C |
| `0x7004d7a218` | Parcel::writeFloat: reserves 4 bytes and stores the float from s0 | C |
| `0x7004d7a2d0` | Parcel::writeDouble: reserves 8 bytes and stores the double from d0 | C |
| `0x7004d7a388` | Parcel::writeCString: measures with strlen, pads to 4 bytes, grows the buffer and memcpy's the st... | C |
| `0x7004d7a48c` | Parcel::writeString8: writes the length taken from `[x8-0x10]` and copies the String8's bytes into... | C |
| `0x7004d7a674` | Parcel::writeString16: writes a null marker or the length, then memcpy's the UTF-16 bytes into th... | C |
| `0x7004d7a894` | Parcel::writeStrongBinder: gets `ProcessState`::self, flattens the binder into the parcel and drops... | C |
| `0x7004d7a8f4` | Parcel::writeWeakBinder: flattens a weak binder into the parcel via `f_7005238c80`, then drops the... | C |
| `0x7004d7a960` | Parcel::writeNativeHandle: checks the handle version, writes it as a type-4 object and closes the... | C |
| `0x7004d7ab10` | Parcel::writeDupFileDescriptor: duplicates the fd with `f_7004d7e4c0`, writes a type-4 object and c... | C |
| `0x7004d7ab9c` | Parcel::writeFileDescriptor: builds the type-4 flat fd object (`0x7f00000000`) and passes it to wri... | C |
| `0x7004d7abd8` | Parcel::writeObject: grows the object table with `NvOsRealloc`, records the flat object and tells P... | C |
| `0x7004d7adc0` | Parcel::writeParcelFileDescriptor: writes the fd or a negative marker, duplicates it and appends... | C |
| `0x7004d7afec` | Parcel::writeBlob: for blobs over `0xa000` bytes with fds allowed it creates an ashmem region named... | C |
| `0x7004d7b294` | Blob::init: stores the flag byte at `+0x0` and the two 64-bit fields at `+0x8` and `+0x10` | C |
| `0x7004d7b2a0` | Parcel::write for a native handle/blob: calls the object's vtable, dups the fd with `f_7004d7e4c0`,... | C |
| `0x7004d7b538` | Parcel::writeNoException: reserves 4 bytes and writes the status word 0 | C |
| `0x7004d7b5cc` | forwards to `__android_log_assert` with the tag "`Parcel`" and the message "... | C |
| `0x7004d7b5f0` | Parcel::read: bounds-checks the 4-byte-aligned size at the position, memcpy's the bytes out and a... | C |
| `0x7004d7b780` | Parcel::readInplace: returns a pointer into the buffer at the position and advances `+0x20` by the... | C |
| `0x7004d7b8e0` | forwards to the shared 4-byte reader at `f_7004d7b8f0` | C |
| `0x7004d7b8f0` | shared 4-byte read helper: checks 4 bytes remain, copies them into `x1` and advances `+0x20`, returni... | I |
| `0x7004d7ba48` | forwards to `f_7004d7ba50`, the 8-byte reader | C |
| `0x7004d7ba50` | reads an 8-byte value from the Parcel buffer at `+0x8` into `x1`, bounds-checking the position at +0x... | I |
| `0x7004d7bba8` | Parcel::readInt64: calls `f_7004d7ba50` and returns the value read, or 0 when the read reports failure | C |
| `0x7004d7bbd4` | Parcel::readPointer: calls `f_7004d7bc10` with an out slot on the stack and returns the pointer, 0... | C |
| `0x7004d7bc10` | reads a pointer-sized value out of the Parcel buffer into `x1` and advances the position at `+0x20` by 8 | I |
| `0x7004d7bd68` | second Parcel::readPointer entry point: calls `f_7004d7bc10` directly and returns 0 when the read f... | C |
| `0x7004d7bd94` | Parcel::readFloat thunk, 12 bytes: tails the 4-byte float reader `f_7004d7bda0` | C |
| `0x7004d7bda0` | reads one float (4 bytes) from the Parcel buffer into `x1` and advances the position at `+0x20` past it | I |
| `0x7004d7bef8` | Parcel::readFloat overload: reads through `f_7004d7bda0` and returns the float with a success flag... | C |
| `0x7004d7bf28` | Parcel::readDouble thunk, 8 bytes: tails the 8-byte reader `f_7004d7bf30` | C |
| `0x7004d7bf30` | reads one double (8 bytes) from the Parcel buffer into `x1` and advances the position at `+0x20` by 8 | I |
| `0x7004d7c088` | Parcel::readDouble overload: reads through `f_7004d7bf30` and returns the double with a success fla... | C |
| `0x7004d7c0b8` | Parcel::readIntPtr thunk, 4 bytes: tails the int64 reader `f_7004d7ba50` | C |
| `0x7004d7c0bc` | Parcel::readIntPtr overload: reads through `f_7004d7ba50` and returns the value, or 0 on failure | C |
| `0x7004d7c0e8` | Parcel::readCString: memchr's for the NUL from the position at `+0x20` in the buffer at `+0x8` and re... | C |
| `0x7004d7c15c` | Parcel::readString8: reads a length with `f_7004d7b8f0`, takes the bytes in place and builds a String8 | C |
| `0x7004d7c1e4` | Parcel::readString16: same length-then-inplace path, building a String16 with the `0x7ffffffe` leng... | C |
| `0x7004d7c268` | Parcel::readStrongBinder: unflattens the binder for `ProcessState`::self and holds a strong referen... | C |
| `0x7004d7c2c8` | Parcel::readWeakBinder: unflattens a weak binder through the weak unflatten helper for `ProcessSta`... | C |
| `0x7004d7c328` | Parcel::readExceptionCode: reads an int with `f_7004d7b8f0` and relates it to the `0x80` exception ba... | C |
| `0x7004d7c3a0` | Parcel::readNativeHandle: reads an int and an fd array, native_handle_create's a copy and closes... | C |
| `0x7004d7c580` | Parcel::readFileDescriptor: returns the fd at `+0x8` of a `0x28`-byte flattened record, or `0x80000001`... | C |
| `0x7004d7c650` | Parcel::readParcelFileDescriptor: reads a count with `f_7004d7b8f0` and fills the `ParcelFileDescrip`... | C |
| `0x7004d7c880` | Parcel::readBlob: reads the length with `f_7004d7b8f0` and hands the in-place bytes to `f_7004d7e4d0` | C |
| `0x7004d7ca10` | Parcel::read: reads a length, allocates with `NvOsAlloc`, copies the payload in place and frees it... | C |
| `0x7004d7cc30` | Parcel::closeFileDescriptors: loops the object count at `+0x30` down to zero calling close() on eac... | C |
| `0x7004d7cc90` | Parcel::ipcData: returns the data pointer at `+0x8` | C |
| `0x7004d7cc98` | Parcel::ipcDataSize: returns the larger of the data end at `+0x10` and the position at `+0x20` | C |
| `0x7004d7ccac` | Parcel::ipcObjects: returns the object-array pointer at `+0x28` | C |
| `0x7004d7ccb4` | Parcel::ipcObjectsCount: returns the object count at `+0x30` | C |
| `0x7004d7ccc0` | Parcel::ipcSetDataReference: frees the old buffer and installs the given data, size and object range | C |
| `0x7004d7cdc0` | Parcel::releaseObjects: walks the object array at `+0x28` and drops a strong reference on each entry | C |
| `0x7004d7ce50` | Parcel::acquireObjects: walks the object array at `+0x28` and takes a strong reference on each entry | C |
| `0x7004d7cee0` | releases the parcel's binder objects and rewrites the tail fields at `+0x49` and `+0x4b` | I |
| `0x7004d7cf84` | Parcel::freeData: frees the data with freeDataNoInit and resets every field, capacity at `+0x48` ba... | C |
| `0x7004d7cfc4` | Blob::Blob: clears the ownership flag at `+0x0` and the pointer/size pair at `+0x8` and `+0x10` | C |
| `0x7004d7cfd0` | Blob::~Blob: frees the buffer at `+0x8` when the owned flag at `+0x0` is set, then clears the pair | C |
| `0x7004d7d00c` | Blob::release: same conditional free of the buffer at `+0x8`, then zeroes the pointer and size | C |
| `0x7004d7d048` | Blob::clear: resets the flag and the pointer/size pair so the Blob owns nothing (same stores as i... | C |
| `0x7004d7d054` | `ProcessState`::self: takes the global mutex at `+0xde0` and lazily builds the `0xd0`-byte `ProcessState`... | C |
| `0x7004d7d184` | `ProcessState`::setContextObject: builds a String16 from the literal "`default`" and forwards to th... | C |
| `0x7004d7d1d4` | `ProcessState`::setContextObject(name, binder): locks `+0x18`, keys the String16 from `+0x80` and adds... | C |
| `0x7004d7d28c` | tail-calls `f_7004d7d29c` with `x2` = 0 and the name pointer at `x1+0x2d9` | I |
| `0x7004d7d29c` | adds or refreshes a binder entry in the `ProcessState` context vector under the mutex at `x0+0x18` | I |
| `0x7004d7d3ac` | `ProcessState`::getContextObject: looks the name up in the sorted vector under the mutex and return... | C |
| `0x7004d7d57c` | empty stub, 5 lines / 4 bytes: `ProcessState`::startThreadPool has no operations | C |
| `0x7004d7d580` | searches the binder vector at `x0+0x38` with strcmp for the given name, then inserts or replaces th... | I |
| `0x7004d7d688` | binder lookup that creates a weak reference when the name is missing, run under the mutex at `x0+0x18` | I |
| `0x7004d7d7ac` | runs the `f_7004d7d580` binder lookup with the mutex at `x0+0x18` held and returns 0 when it misses | I |
| `0x7004d7d830` | destructor: installs the vector vtable from the global at `+0xdf8` and tears the vector down | I |
| `0x7004d7d864` | `ProcessState` destructor: resets vtables from the global at `+0xdf0`, frees the vectors, mutex and R... | I |
| `0x7004d7d8f8` | destructor for a virtual-base subobject: derives this from the vtable offset at `-0x18`, then frees... | I |
| `0x7004d7d998` | deleting destructor for the subobject at `x0+0xb0`: resets the vtables, frees the bases, then `HeapO`... | I |
| `0x7004d7da40` | deleting destructor of the virtual-base subobject: fixes this from the `-0x18` offset then frees th... | I |
| `0x7004d7daf0` | destructor: installs the sorted-vector vtable from `+0xe00`, finishes the vector and destroys the S... | I |
| `0x7004d7db24` | destructor: sorted-vector teardown on the `+0xe00` vtable, then `NvOsFree` of the block | I |
| `0x7004d7db60` | constructs an array of `x2` String16 objects in place at `x1`, clearing the `+0x8` field of each | I |
| `0x7004d7dbb0` | destroys an array of String16-plus-binder entries, calling String16::~String16 and decStrong on each | I |
| `0x7004d7dc20` | copies `x3` entries of the String16/binder pair array, incStrong'ing the binder at `+0x8` of each copy | I |
| `0x7004d7dca0` | copy loop for a run of String16/binder pairs with stride `0x10`, taking a strong ref on each destin... | I |
| `0x7004d7dd10` | copies `x3`/16 blocks of String16 entries, incStrong before and decStrong after each pair, destroyi... | I |
| `0x7004d7ddd0` | copies `x3` entries between two arrays at `x1` and `x2`, constructing each String16 and moving the stro... | I |
| `0x7004d7de6c` | compares two String16 keys with strzcmp16 and returns the difference, the ordering used by the so... | I |
| `0x7004d7df2c` | destructor: vector teardown on the `+0xdf8` vtable followed by `NvOsFree` | I |
| `0x7004d7df70` | constructs `x2` String8 objects in place at `x1` under the vtable taken from the global at `+0xe08` | I |
| `0x7004d7dfe0` | destroys `x2` String8 objects at `x1`, running String8::~String8, finish_vector and ~`VectorImpl` on each | I |
| `0x7004d7e050` | builds `x3` String8 objects in place, calling String8::String8 and `VectorImpl`::`VectorImpl` for each | I |
| `0x7004d7e0c0` | builds `x3` String8 objects at `x1` from the source array at `x2` using the `+0xe08` vtable copies | I |
| `0x7004d7e130` | constructs `x3` String8s into a buffer addressed from the count, then tears the temporary vector down | I |
| `0x7004d7e1f0` | destroys `x3` String8 entries together with the vector that holds them | I |
| `0x7004d7e280` | destructor: installs the `+0xe08` vector vtable and finishes the vector before ~`VectorImpl` | I |
| `0x7004d7e2b4` | destructor: `+0xe08` vector teardown then `NvOsFree` of the object | I |
| `0x7004d7e2f0` | empty function, 5 lines / 4 bytes: no operations at all in the body | I |
| `0x7004d7e2f4` | unreachable trap stub, 7 lines / 12 bytes, 2 `rt_udf` sites and no operations | I |
| `0x7004d7e300` | copies `x3` `0x20`-byte records from `x2` to `x1`, handling the lone element before the unrolled pairs | I |
| `0x7004d7e360` | copies `0x20`-byte records from `x2` to `x1`, two at a time in the unrolled body | I |
| `0x7004d7e3b0` | block-copies `x3` `0x10`-byte elements from `x2` to `x1`, walking four at a time from the end | I |
| `0x7004d7e420` | copies `x3` `0x20`-byte records into `x1`, starting from the single odd element at `[x2]` | I |
| `0x7004d7e474` | `nn::os::FinalizeMutex` thunk, 4 bytes: passes `x0` straight through | C |
| `0x7004d7e478` | drops the strong reference held at `x0+0x0` after adjusting the pointer by the vtable offset at `-0x18` | I |
| `0x7004d7e498` | second strong-reference release on the pointer at `+0x0`, same `-0x18` adjust, with 2 trap sites | I |
| `0x7004d7e4c0` | unreachable trap stub, 16 bytes with 2 `rt_udf` sites; reached from 9 places including appendFrom a... | I |
| `0x7004d7e4d0` | unreachable trap stub, 16 bytes with 2 `rt_udf` sites, on the Parcel blob paths | I |
| `0x7004d7e4e0` | unreachable trap stub, 16 bytes with 2 `rt_udf` sites, on the Blob free path | I |
| `0x7004d7e4f0` | unreachable trap stub, 16 bytes with 2 `rt_udf` sites, single caller `0x7004d76e08` | I |
| `0x7004d7e500` | returns the constant `0x1000`, the parcel page/chunk size its four callers use | I |
| `0x7004d7e510` | allocate thunk for the binder heap: tail-calls `NvOsAlloc` with `x0` unchanged | C |
| `0x7004d7e520` | deallocate thunk for the binder heap: tail-calls `NvOsFree` with `x0` unchanged | C |
| `0x7004d7e530` | `NvOsAlloc` thunk used by Parcel::write and Parcel::read for the growable buffer | C |
| `0x7004d7e540` | `NvOsFree` thunk used by Parcel::write and Parcel::read to release that buffer | C |
| `0x7004d7e550` | android::defaultServiceManager: fetches the HOS service manager and returns it with an incremente... | C |
| `0x7004d7e5b0` | android::defaultHOSServiceManager: lazily builds the service-manager singleton under the mutex at... | C |
| `0x7004d7e718` | destructor: installs the `+0xe50` vector vtable and finishes the vector before ~`VectorImpl` | I |
| `0x7004d7e74c` | destructor: same vector teardown on the `+0xe48` vtable | I |
| `0x7004d7e780` | service-manager destructor: fixes vtables from `+0xe40`, finalises the mutex and destroys the inter... | I |
| `0x7004d7e824` | destructor for the virtual-base subobject using the `+0x518` vtable set, finalising its mutex and b... | I |
| `0x7004d7e8d4` | deleting destructor of the service-manager object: same teardown then `HeapObject`::operator delete | I |
| `0x7004d7e980` | deleting destructor of the virtual-base variant: `+0x518` vtable fix-up then `HeapObject`::operator d... | I |
| `0x7004d7ea38` | drains the binder list: calls the virtual at `+0x28` on each entry, sleeping with `nn::os::SleepThre`... | I |
| `0x7004d7ec40` | registers a service: locks `+0x68`, compares the name with strcmp and adds the proxy through f_7004... | I |
| `0x7004d7ed94` | constant-return stub, 8-byte body with no calls | I |
| `0x7004d7ed9c` | second constant-return stub of the run, 8 bytes, no calls | I |
| `0x7004d7eda4` | third constant-return stub in the service-manager table, 8 bytes, no calls | I |
| `0x7004d7edac` | fourth constant-return stub of the table, 8-byte body with no calls | I |
| `0x7004d7edb4` | constructs an 8-element `VectorImpl` subobject and installs the vtable taken from `+0x218` | I |
| `0x7004d7edf0` | returns 0: null-pointer stub, 16 bytes with 2 trap sites | I |
| `0x7004d7ee00` | finds a service by name under the mutex at `x0+0x68` and calls it through a virtual (1 indirect site) | I |
| `0x7004d7eeb0` | HOSServiceManager::addServiceProxy: locks `+0x68`, strcmp's the name and copies the proxy into a ne... | C |
| `0x7004d7efc0` | HOSServiceManager::removeServiceProxy: locks `+0x68`, finds the name with strcmp and removes that v... | C |
| `0x7004d7f064` | destructor: `+0xe48` vector teardown followed by `NvOsFree` | I |
| `0x7004d7f0a0` | zero-initialises `x2` records of `0x18` bytes at `x1`, clearing the `+0x10` field, four per iteration | I |
| `0x7004d7f100` | walks `x2` records of `0x18` bytes at `x1` and calls a virtual on each (1 indirect site) | I |
| `0x7004d7f150` | copies `x3` `0x18`-byte records from `x2` to `x1`, dispatching a virtual per record | I |
| `0x7004d7f1c0` | per-record loop over `x3` `0x18`-byte entries with one virtual call and one trap site | I |
| `0x7004d7f230` | walks `x3` `0x18`-byte records from the end of the arrays, addressing from `x9 + 0x18`*count | I |
| `0x7004d7f2c0` | pairwise walk of `x3` `0x18`-byte records with two virtual dispatches per iteration | I |
| `0x7004d7f344` | destructor: `+0xe50` vector teardown then `NvOsFree` | I |
| `0x7004d7f380` | clears `x2` `0x18`-byte records at `x1` in groups of four, the initialiser for the second array | I |
| `0x7004d7f3e0` | drops a reference per `0x18`-byte record: `RefBase`::decStrong in a loop over `x2` entries | I |
| `0x7004d7f440` | takes a reference per `0x18`-byte record: `RefBase`::incStrong in a loop over `x3` entries | I |
| `0x7004d7f4c0` | second reference-taking loop over `x3` `0x18`-byte records, with 3 trap sites | I |
| `0x7004d7f540` | copies `x3` `0x18`-byte records starting at `x9 + 0x18`*count, moving a reference on each | I |
| `0x7004d7f5e0` | pairwise copy of `x3` `0x18`-byte records with incStrong on the destination and decStrong on the source | I |
| `0x7004d7f674` | IPCThreadState::self: lazily creates the per-thread IPCThreadState through a TLS slot and registe... | C |
| `0x7004d7f744` | IPCThreadState::threadDestructor: destroys the thread's IPCThreadState and frees it with `NvOsFree` | C |
| `0x7004d7f770` | IPCThreadState::shutdown: clears the TLS slot and destroys the stored state under the mutex at +0... | C |
| `0x7004d7f874` | IPCThreadState::selfOrNull: returns the TLS value only when the slot at `+0xb50` is initialised, el... | C |
| `0x7004d7f8a8` | unpacks a reply Parcel: error-checks it, then copies its data and objects into the caller's buffers | I |
| `0x7004d7f9ac` | Parcel::closeFileDescriptors forwarder: tail-calls it when the parcel pointer is non-null | C |
| `0x7004d7f9b8` | transact helper: prepares the request Parcel, dispatches through IPCThreadState and unpacks the r... | I |
| `0x7004d7fb38` | IPCThreadState::getNativeHandle: obtains the state via `f_7004d735a0` and calls its virtual to fetc... | C |
| `0x7004d7fbe4` | `BpBinder`::onFirstRef helper: calls the IPCThreadState virtual with (1, 1) and the handle at `+0x8` | I |
| `0x7004d7fc38` | `BpBinder`::onLastStrongRef helper: calls the IPCThreadState virtual with `x3` = 1 and the handle fro... | I |
| `0x7004d7fc8c` | dispatch helper passing `x2` = 1, `x3` = 0 to the IPCThreadState virtual with the binder handle at `+0x8` | I |
| `0x7004d7fce0` | dispatch helper that forwards to IPCThreadState::attemptIncStrongHandle after the virtual call | C |
| `0x7004d7fd34` | empty function, 7 lines / 8 bytes: IPCThreadState::attemptIncStrongHandle has no operations here | C |
| `0x7004d7fd3c` | gets IPCThreadState::self and forwards the handle to `f_7004d7d7ac` for a context-object lookup | I |
| `0x7004d7fd7c` | IPCThreadState::IPCThreadState: reads the TLS slot from `ProcessState`::self and stores its state w... | C |
| `0x7004d7fdac` | IPCThreadState::~IPCThreadState: drops the strong reference on the pointer at `+0x0` | C |
| `0x7004d7fdd0` | creates an `nn::sf` hipc session: runs the hipc setup calls and allocates the buffer from the exp h... | C |
| `0x7004d7fe80` | `nn::sf::impl` thunk: tail-calls it with the session object at `x0+0x18` | C |
| `0x7004d7fe88` | closes an `nn::sf` hipc client: checks the flag at `+0x8` and the handle at `+0xc`, then runs the hipc... | C |
| `0x7004d7ff40` | returns `x0+0x10`, the embedded member pointer | I |
| `0x7004d7ff48` | returns 0: constant null-pointer stub, 8 bytes | I |
| `0x7004d7ff50` | hipc client call wrapper: copies the 4-byte argument with memcpy and forwards to `f_7004d801c0` | I |

</details>
<details>
<summary><code>0x7004d80000</code> to <code>0x7004dbffff</code> · 2,000 functions</summary>

| Address | Role | Tag |
|---|---|---|
| `0x7004d80000` | hipc call wrapper taking a 4-byte argument and forwarding to `f_7004d80ca0` on the shared-buffer path | I |
| `0x7004d80088` | same 4-byte-argument hipc wrapper but through `f_7004d80e60` | I |
| `0x7004d800fc` | hipc client call wrapper forwarding to `f_7004d81180`, the flattened-object proxy path | I |
| `0x7004d801b0` | returns `x0+0x8`, a member pointer | I |
| `0x7004d801b8` | returns `x0-0x8`: converts a member pointer back to the object base | I |
| `0x7004d801c0` | `nn::sf` hipc proxy call: marshals the arguments and runs the cmif request for `Hipc2ClientProxyBase`... | C |
| `0x7004d803f0` | large marshaller: packs the request arguments with memcpy/memset and forwards to `f_7004d80b00` | I |
| `0x7004d80b00` | writes a 4-byte value into the request buffer at `x0` and advances the write pointer by 4 | I |
| `0x7004d80ca0` | builds and sends a hipc request through `nn::sf::cmif`, marshalling with the shared `f_7004d80b00` he... | I |
| `0x7004d80e60` | second hipc request sender: same cmif dispatch with its own stack argument block | I |
| `0x7004d81060` | closes native handles over the handle array and copies the result, asserting through `nn::diag` on... | I |
| `0x7004d81180` | `nn::sf` hipc proxy call with flattened objects: checks the type byte at `x0`+1 then marshals through... | C |
| `0x7004d81420` | unreachable stub, 9 lines / 16 bytes: ashmem_create_region has 2 trap sites and no operations | C |
| `0x7004d81430` | unreachable stub, 9 lines / 16 bytes: ashmem_set_prot_region is trap only | C |
| `0x7004d81440` | android_atomic_acquire_load: loads the 32-bit value at `x0` and fences | C |
| `0x7004d81450` | android_atomic_release_store: fences and stores `x0` into the 32-bit word at `x1` | C |
| `0x7004d81460` | android_atomic_release_cas: compare-and-swaps `x1` into *`x2` while the word still equals `x0` | C |
| `0x7004d814a0` | android_atomic_add: adds `x0` to *`x1` with a load-exclusive retry loop and returns the old value | C |
| `0x7004d814e0` | android_atomic_inc: increments *`x0` by one and returns the previous value | C |
| `0x7004d81520` | android_atomic_dec: decrements *`x0` by one and returns the previous value | C |
| `0x7004d81560` | android_atomic_and: ANDs `x0` into *`x1` with an exclusive retry loop, returning the old value | C |
| `0x7004d815a0` | android_atomic_or: ORs `x0` into *`x1` with an exclusive retry loop, returning the old value | C |
| `0x7004d815e0` | native_handle_create: allocates 0xc + 4*(fds+ints) bytes with `NvOsAlloc` and fills the handle header | C |
| `0x7004d81620` | native_handle_delete: frees the handle when its version word is 0xc, else leaves it alone | C |
| `0x7004d81650` | native_handle_close: returns 0 when the version word is 0xc, otherwise the word itself | C |
| `0x7004d81670` | unreachable stub, 9 lines / 16 bytes: property_set has 2 trap sites and no operations | C |
| `0x7004d81680` | property_get: fetches the config string through `NvOsGetConfigString` and copies at most `0x5b` bytes... | C |
| `0x7004d81720` | set_sched_policy stub: always returns 0, ignoring the policy argument | C |
| `0x7004d81730` | thread_store_get: returns the TLS value for the slot at `+0x24` when the flag at `+0x20` is set, else 0 | C |
| `0x7004d81760` | thread_store_set: allocates the TLS slot under nnosLockMutex and stores the caller's value with S... | C |
| `0x7004d817ec` | `BufferItem`::`BufferItem`: zeroes the whole record and marks its crop rect invalid | C |
| `0x7004d81824` | `BufferItem`::getPodSize: returns the fixed `0x40`-byte POD size | C |
| `0x7004d8182c` | `BufferItem`::getFlattenedSize: `GraphicBuffer` size at `+0x0` plus Fence size at `+0x8`, rounded up to 4 | C |
| `0x7004d81890` | `BufferItem`::getFdCount: adds the `GraphicBuffer` and Fence fd counts | C |
| `0x7004d818e0` | `BufferItem`::flatten: serialises the `GraphicBuffer` at `+0x0` and the Fence at `+0x8` into the Parcel | C |
| `0x7004d81b08` | `BufferItem`::unflatten: allocates and unflattens the `GraphicBuffer` and Fence members from the Parc... | C |
| `0x7004d81d7c` | returns `x0+0xc10`, an outer-object adjustor for a binder subobject | I |
| `0x7004d81d88` | creates a Bp proxy: allocates it and runs the IInterface/`BpRefBase` constructors, taking a strong... | I |
| `0x7004d81ef0` | `BpRefBase` constructor helper: runs IInterface::IInterface on the `+0x8` base and installs the two v... | I |
| `0x7004d81f2c` | thunk that destroys the IInterface base at `x1+0x8` | C |
| `0x7004d81f34` | unreachable trap stub, 5 lines / 4 bytes with 1 `rt_udf` site | I |
| `0x7004d81f38` | second unreachable trap stub of the run, 5 lines / 4 bytes, 1 `rt_udf` site | I |
| `0x7004d81f3c` | third unreachable trap stub of the run, 5 lines / 4 bytes, 1 `rt_udf` site | I |
| `0x7004d81f40` | fourth unreachable trap stub of the run, 5 lines / 4 bytes, 1 `rt_udf` site | I |
| `0x7004d81f44` | `BnGraphicBufferConsumer`::onTransact: dispatches transaction codes 1 to `0x13` and marshals each wit... | C |
| `0x7004d82558` | onTransact forwarder: subtracts the 8-byte Bn base offset and tail-calls the real onTransact | C |
| `0x7004d82560` | onGetNativeHandle: for code `0x13` calls the `+0xa8` vtable slot, otherwise BBinder::onGetNativeHandle | C |
| `0x7004d82584` | second onGetNativeHandle thunk: same `0x13` check on the outer object at `x0-0x8` | C |
| `0x7004d825a4` | unreachable trap stub, 5 lines / 4 bytes with 1 `rt_udf` site | I |
| `0x7004d825a8` | unreachable trap stub, 5 lines / 4 bytes, 1 `rt_udf` site, the second of the pair | I |
| `0x7004d825ac` | returns `x0+0x8`, the embedded Bn interface pointer | I |
| `0x7004d825b4` | vtable `0x7005747658` slot 1: adds `0xc10` to this, the outer-object adjustor | I |
| `0x7004d825c0` | vtable `0x7005747658` slot 2: compares the descriptor at `x1` with strzcmp16 and takes a strong refer... | I |
| `0x7004d8265c` | same strzcmp16 descriptor lookup returning the interface at the virtual-base offset, with a stron... | I |
| `0x7004d826fc` | returns `x0+0xc10`, the second interface's adjustor | I |
| `0x7004d82708` | unreachable trap stub, 5 lines / 4 bytes with 1 `rt_udf` site, last entry of the window | I |
| `0x7004d8270c` | unreachable trap stub: 4 bytes, 5 lines, one `rt_udf` site and no operations | I |
| `0x7004d82710` | trap stub in a 4-byte slot: the body is a lone `rt_udf`, nothing executes | I |
| `0x7004d82714` | unreachable 4-byte stub: 5 generated lines, `rt_udf` only, no loads or stores | I |
| `0x7004d82718` | trap-only body in a 4-byte slot: no operations, no control flow | I |
| `0x7004d8271c` | `rt_udf` stub: 5 lines, 4 bytes, dead code the recompiler left as a trap | I |
| `0x7004d82720` | unreachable trap stub, 4 bytes: the whole body is one `rt_udf` site | I |
| `0x7004d82724` | 4-byte stub that only traps: no memory ops, no calls, no branches | I |
| `0x7004d82728` | trap stub (5 lines, 4 bytes) filling one slot of this Android gui/binder code run | I |
| `0x7004d8272c` | unreachable stub: one `rt_udf` in 4 bytes, no operations at all | I |
| `0x7004d82730` | dead trap slot: 4 bytes, 5 lines, `rt_udf` only | I |
| `0x7004d82734` | `rt_udf` trap stub, 4 bytes: not reached from any caller | I |
| `0x7004d82738` | getter: returns the 8-byte field at this`+0x10` | I |
| `0x7004d82740` | trap stub between two getters: 4 bytes, one `rt_udf`, no operations | I |
| `0x7004d82744` | unreachable 4-byte stub: 5 lines and a single `rt_udf` | I |
| `0x7004d82748` | trap-only slot, 4 bytes: no loads, no calls | I |
| `0x7004d8274c` | `rt_udf` stub just before the destructor at `0x7004d82750`; 4 bytes | I |
| `0x7004d82750` | non-deleting destructor: `BpRefBase` at `+0x8`, IInterface via vtable`+0x18`, tail `RefBase`::~`RefBase` on... | C |
| `0x7004d82790` | deleting destructor: the `BpRefBase`/IInterface/`RefBase` teardown then `HeapObject`::operator delete | C |
| `0x7004d827d8` | binder proxy transact: writes the interface token and an int64, then reads the Int32 reply | C |
| `0x7004d828a4` | binder proxy transact: marshals one Int32 argument with Parcel::writeInt32 and returns the reply... | C |
| `0x7004d82940` | binder proxy transact: writes the token, a Parcel::write blob, and reads an Int32 status | C |
| `0x7004d82a08` | binder proxy transact: writes an int32, an int64 and a Parcel::write payload | C |
| `0x7004d82ae0` | binder proxy transact: writes a strong binder (IInterface::asBinder, Parcel::writeStrongBinder) p... | C |
| `0x7004d82bc0` | proxy transact for code 6: writes the token and reads an Int32 reply (`x4` = 0) | C |
| `0x7004d82c4c` | proxy transact for code 7: writes the token then Parcel::readInt64, guarded by a null check on `x19` | C |
| `0x7004d82cf4` | proxy transact: writes both arguments as Int32 (`x1`, `x2`) and reads an Int32 reply | C |
| `0x7004d82da8` | proxy transact variant: one Int32 argument through Parcel::writeInt32, one Int32 reply | C |
| `0x7004d82e44` | proxy transact for code 10: writes the token and reads an Int32 reply | C |
| `0x7004d82ed0` | proxy transact: single Int32 argument in, Int32 result out | C |
| `0x7004d82f6c` | proxy transact: another Int32-in/Int32-out method of the same consumer proxy | C |
| `0x7004d83008` | proxy transact for code 13: writes a String8 argument with Parcel::writeString8 | C |
| `0x7004d8308c` | proxy transact: Int32 argument in, Int32 result out, token written first | C |
| `0x7004d83128` | proxy transact: Int32 in and Int32 out, a parallel method with the same 156-byte shape | C |
| `0x7004d831c4` | proxy transact: Int32 in and Int32 out, one of the repeated producer methods | C |
| `0x7004d83260` | proxy transact for code 17: reads a native handle reply with Parcel::readNativeHandle and `NativeH`... | C |
| `0x7004d83350` | proxy transact: writes a String8 argument and reads a String8 reply | C |
| `0x7004d83420` | virtual thunk: loads the object at this`+0x10` and dispatches vtable slot `+0x30` with code `0x13` | I |
| `0x7004d8343c` | proxy transact: writes an Int32 and an Int64 argument and reads no reply | C |
| `0x7004d834e0` | destructor of the `-0x8`-shifted base: `BpRefBase` (vtable`+0x30`), IInterface (`+0x18`), tail `RefBase` | C |
| `0x7004d83528` | deleting destructor of the `-0x8` base: same teardown, ends in `HeapObject`::operator delete | C |
| `0x7004d83578` | virtual-base destructor: `x19` = this + vtable[`-0x18`]; `BpRefBase` at `+0x8`, `RefBase` at `+0x28` | C |
| `0x7004d835c0` | deleting virtual-base destructor: the vtable[`-0x18`] adjustment then `HeapObject`::operator delete | C |
| `0x7004d83610` | getFlattenedSize: sums `GraphicBuffer` and Fence flattened sizes, aligning with (`x8` + 7) & ~3 | C |
| `0x7004d83674` | getFdCount: adds the `GraphicBuffer` and Fence fd counts of the members at `+0x0` and `+0x8` | C |
| `0x7004d836c4` | forwards to `BufferItem`::flatten on the object at this`+0x8`, passing `x1`..`x4` through the stack | C |
| `0x7004d83700` | forwards to `BufferItem`::unflatten on the object at this`+0x8` | C |
| `0x7004d8373c` | tail-forwards `GraphicBuffer`::getFlattenedSize on the member at this`+0x8` | C |
| `0x7004d83744` | tail-forwards `GraphicBuffer`::getFdCount on the member at this`+0x8` | C |
| `0x7004d8374c` | forwards to `GraphicBuffer`::flatten on the member at this`+0x8` | C |
| `0x7004d83788` | forwards to `GraphicBuffer`::unflatten on the member at this`+0x8` | C |
| `0x7004d837c4` | tail-forwards Fence::getFlattenedSize on the member at this`+0x8` | C |
| `0x7004d837cc` | tail-forwards Fence::getFdCount on the member at this`+0x8` | C |
| `0x7004d837d4` | forwards to Fence::flatten on the member at this`+0x8` | C |
| `0x7004d83810` | forwards to Fence::unflatten on the member at this`+0x8`; body also holds one trap site | C |
| `0x7004d83850` | vtable slot 21: builds the String16 "`android.gui.IGraphicBufferConsumer`" and tail-calls f_7004c... | C |
| `0x7004d838a0` | vtable slot 22: builds the String16 "`android.gui.IConsumerListener`" and hands it to `f_7004c005c0` | C |
| `0x7004d838f0` | vtable slot 23: builds the String16 "`android.ui.IGraphicBufferAlloc`" and tail-calls `f_7004c005c0` | C |
| `0x7004d83940` | vtable slot 24: builds the String16 "`android.gui.IGraphicBufferProducer`" and tail-calls f_7004c... | C |
| `0x7004d83990` | vtable slot 25: builds the String16 "`android.gui.IProducerListener`" and tail-calls `f_7004c005c0` | C |
| `0x7004d839e0` | vtable slot 26: builds the String16 "`android.ui.ISurfaceComposer`" and tail-calls `f_7004c005c0` | C |
| `0x7004d83a30` | vtable slot 27: builds the String16 "`android.ui.ISurfaceComposerClient`" and tail-calls `f_7004c0`... | C |
| `0x7004d83a80` | vtable slot 28: initialises an `nn::os` mutex with 0, 0 then tail-calls `f_7004c005c0` | C |
| `0x7004d83afc` | constant-offset accessor: returns this`+0xc18` | I |
| `0x7004d83b08` | allocates and constructs a binder proxy: new plus `RefBase`/IInterface/`BpRefBase` constructors, retu... | C |
| `0x7004d83c98` | constructor: copies the vtable word from `x1+0x8`, stores `x1+0x10` through the vtable offset, builds... | C |
| `0x7004d83cf4` | thunk: tail-calls IInterface::~IInterface on this`+0x8` with the vtable at `x1+0x18` | C |
| `0x7004d83d00` | trap stub, 4 bytes: one `rt_udf` and no operations | I |
| `0x7004d83d04` | unreachable 4-byte slot: `rt_udf` only, next to the IInterface thunk | I |
| `0x7004d83d08` | trap stub filling one 4-byte slot of a vtable run | I |
| `0x7004d83d0c` | `rt_udf`-only body: 4 bytes of dead code | I |
| `0x7004d83d10` | trap stub: 5 generated lines, 4 bytes, nothing executed | I |
| `0x7004d83d14` | unreachable stub one slot before `BnConsumerListener`::onTransact; 4 bytes, `rt_udf` | I |
| `0x7004d83d18` | `BnConsumerListener`::onTransact: dispatches codes 1-3, else falls back to BBinder::onTransact | C |
| `0x7004d83e40` | this-adjusting thunk: subtracts `0x10` and tail-calls `BnConsumerListener`::onTransact | C |
| `0x7004d83e48` | trap stub, 4 bytes: a single `rt_udf` | I |
| `0x7004d83e4c` | unreachable 4-byte slot after the onTransact thunk; `rt_udf` only | I |
| `0x7004d83e50` | empty function, 5 lines: 4-byte vtable slot 0 body with no operations | I |
| `0x7004d83e54` | trap stub, 4 bytes, one `rt_udf`; no operations | I |
| `0x7004d83e58` | `rt_udf` trap slot: 4 bytes, 5 lines, dead | I |
| `0x7004d83e5c` | unreachable stub: 4 bytes of `rt_udf` only | I |
| `0x7004d83e60` | trap stub just before the `+0xc18` accessor; 4 bytes | I |
| `0x7004d83e64` | constant-offset accessor: returns this`+0xc18` (vtable slot 3) | I |
| `0x7004d83e70` | vtable slot 4: compares a String16 descriptor with strzcmp16 and returns the interface at `+0xc18`... | C |
| `0x7004d83f0c` | vtable slot 5: returns this`+0x10`, the address of the interface sub-object | I |
| `0x7004d83f14` | trap stub, 4 bytes: `rt_udf` only | I |
| `0x7004d83f18` | unreachable 4-byte slot: no operations | I |
| `0x7004d83f1c` | returns this`+0x8`, the second sub-object's address | I |
| `0x7004d83f24` | descriptor compare with strzcmp16, then return the interface at `+0xc18` with `RefBase`::incStrong | C |
| `0x7004d83fc0` | constant-offset accessor: returns this`+0xc18` | I |
| `0x7004d83fcc` | trap stub, 4 bytes: one `rt_udf` site, no operations | I |
| `0x7004d83fd0` | unreachable 4-byte stub inside a run of accessor slots | I |
| `0x7004d83fd4` | `rt_udf`-only body, 4 bytes: dead slot | I |
| `0x7004d83fd8` | trap stub: 5 lines, 4 bytes, `rt_udf` only | I |
| `0x7004d83fdc` | unreachable 4-byte slot, `rt_udf` only | I |
| `0x7004d83fe0` | trap stub, 4 bytes: nothing but an `rt_udf` | I |
| `0x7004d83fe4` | dead trap slot: 4 bytes, 5 lines | I |
| `0x7004d83fe8` | unreachable stub: `rt_udf` only, 4 bytes | I |
| `0x7004d83fec` | trap stub, 4 bytes, in the middle of a run of dead slots | I |
| `0x7004d83ff0` | `rt_udf` trap: 5 lines, 4 bytes, no operations | I |
| `0x7004d83ff4` | unreachable 4-byte stub: a single `rt_udf` | I |
| `0x7004d83ff8` | trap stub: 4 bytes, `rt_udf` only, no callers | I |
| `0x7004d83ffc` | dead 4-byte slot: one `rt_udf`, no operations | I |
| `0x7004d84000` | trap stub, 4 bytes: `rt_udf` only, last of the run | I |
| `0x7004d84004` | getter: returns the 8-byte field at this`+0x18` | I |
| `0x7004d8400c` | trap stub, 4 bytes: `rt_udf` only | I |
| `0x7004d84010` | unreachable 4-byte slot sitting between two getters | I |
| `0x7004d84014` | getter: returns the 8-byte field at this`+0x10` | I |
| `0x7004d8401c` | trap stub, 4 bytes, one `rt_udf` | I |
| `0x7004d84020` | `rt_udf` trap slot: 4 bytes, no operations | I |
| `0x7004d84024` | unreachable 4-byte stub: `rt_udf` only | I |
| `0x7004d84028` | trap stub just before the destructor at `0x7004d8402c` | I |
| `0x7004d8402c` | destructor: `BpRefBase` at `+0x10`, IInterface at `+0x8`, `RefBase` at `+0x30` (typeinfo `+0xea0`) | C |
| `0x7004d8406c` | deleting destructor: the `+0x10`/`+0x8`/`+0x30` teardown, then `HeapObject`::operator delete | C |
| `0x7004d840b4` | proxy transact: token from `+0xe90`, then Parcel::write of the payload prepared at `x8+0x10` | C |
| `0x7004d84148` | proxy transact for code 2 with flags 0x1: writes the object at this`+0x18` into the Parcel | C |
| `0x7004d841bc` | proxy transact for code 3 with flags 0x1: writes the object at this`+0x18` | C |
| `0x7004d84230` | destructor: `BpRefBase` on this`+0x8` (vtable`+0x48`), IInterface (vtable`+0x28`), tail `RefBase` on `+0x28` | C |
| `0x7004d84270` | deleting destructor of the `-0x8` base: `BpRefBase`/IInterface/`RefBase` then `HeapObject`::operator delete | C |
| `0x7004d842c4` | destructor variant: IInterface on this`-0x8`, `RefBase` at `+0x20`, `BpRefBase` via vtable`+0x48` | C |
| `0x7004d84300` | deleting destructor variant: `x20` = this`-0x10`, IInterface at `-0x8`, then operator delete | C |
| `0x7004d84350` | virtual-base destructor: `x19` = this + vtable[`-0x18`]; `BpRefBase` at `+0x10`, `RefBase` at `+0x30` | C |
| `0x7004d84398` | deleting virtual-base destructor: the vtable[`-0x18`] adjustment then `HeapObject`::operator delete | C |
| `0x7004d843e8` | tail-forwards `BufferItem`::getFlattenedSize on the member at this`+0x8` | C |
| `0x7004d843f0` | tail-forwards `BufferItem`::getFdCount on the member at this`+0x8` | C |
| `0x7004d843f8` | forwards to `BufferItem`::flatten on the member at this`+0x8` | C |
| `0x7004d84434` | forwards to `BufferItem`::unflatten on the member at this`+0x8` | C |
| `0x7004d84470` | `BufferItem` constructor: zeroes the fields, sets the counts at `+0x30`/`+0x40` to 1, calls Rect::makeI... | C |
| `0x7004d844b0` | `BufferItem` destructor: drops the `GraphicBuffer` refcount and destroys and frees the Fence | C |
| `0x7004d8450c` | `BufferItem` copy: `BufferItem`::`BufferItem` then atomic refcounts of the `GraphicBuffer` and Fence members | C |
| `0x7004d845f0` | returns the constant pod size `0x34` (`BufferItem` POD layout) | C |
| `0x7004d845f8` | flattened size: adds `GraphicBuffer`::getFlattenedSize and Fence::getFlattenedSize of the two members | C |
| `0x7004d84648` | fd count: adds `GraphicBuffer`::getFdCount and Fence::getFdCount of the two members | C |
| `0x7004d84698` | `BufferItem`::flatten: writes the `GraphicBuffer` and Fence blobs into the caller's buffer | C |
| `0x7004d848a0` | `BufferItem`::unflatten: news a `GraphicBuffer`, unflattens it and the Fence, then refcounts them | C |
| `0x7004d84acc` | scalingModeName: name table lookup at `+0x3fc` for modes up to 4, else the "`Unknown`" default | C |
| `0x7004d84af4` | `BufferItemConsumer` constructor: `ConsumerBase` then logs "... | C |
| `0x7004d84bd4` | second `BufferItemConsumer` constructor: `RefBase` plus `ConsumerBase`, then the usage-bit and max-co... | C |
| `0x7004d84ce0` | thunk: adds 0x8 to the vtable argument and tail-calls `ConsumerBase`::~`ConsumerBase` | C |
| `0x7004d84ce8` | `BufferItemConsumer` destructor: `ConsumerBase`::~`ConsumerBase` then `RefBase`::~`RefBase` at `+0x660` | C |
| `0x7004d84d18` | virtual-base destructor: `x19` = this + vtable[`-0x18`], `ConsumerBase` teardown, `RefBase` at `+0x660` | C |
| `0x7004d84d54` | deleting `BufferItemConsumer` destructor: `ConsumerBase`, `RefBase`, then `HeapObject`::operator delete | C |
| `0x7004d84d8c` | deleting virtual-base destructor: vtable[`-0x18`] adjustment, `ConsumerBase` and `RefBase` teardown, op... | C |
| `0x7004d84dd0` | `BufferItemConsumer`::setName: takes the mutex at `+0x640`, sets the String8 at `+0x610`, releases it | C |
| `0x7004d84e28` | `BufferItemConsumer`::acquireBuffer: locks `+0x640`, waits on the fence and hands back the `BufferItem` | C |
| `0x7004d84f2c` | `BufferItemConsumer`::releaseBuffer: locks `+0x640`, records the release fence for the slot, unlocks | C |
| `0x7004d85014` | `BufferItemConsumer`::setDefaultBufferSize: locks the mutex and forwards width/height to the consum... | C |
| `0x7004d85074` | `BufferItemConsumer`::setDefaultBufferFormat: locks the mutex and sets the format through the consu... | C |
| `0x7004d850cc` | `ProxyConsumerListener` constructor: base init, BBinder::BBinder and weakref_type::incWeak | C |
| `0x7004d85198` | `ProxyConsumerListener` constructor with `RefBase`: `RefBase` at `+0x38`, then BBinder and incWeak | C |
| `0x7004d8522c` | `ProxyConsumerListener` destructor: resets both vptrs, then decWeak, BBinder, IInterface and `RefBas`... | C |
| `0x7004d852b4` | destructor variant: vptrs from `x1+0x20`, then decWeak, BBinder, IInterface and `RefBase` teardown | C |
| `0x7004d85340` | destructor variant that first writes the vptrs to this`-0x8`, then runs the four destructors | C |
| `0x7004d853c8` | virtual-base destructor of `ProxyConsumerListener`: `x20` = this + vtable[`-0x18`] | C |
| `0x7004d85458` | deleting `ProxyConsumerListener` destructor: vptr reset plus four destructors, then operator delete | C |
| `0x7004d854e8` | deleting destructor variant from `x1+0x20`: decWeak/BBinder/IInterface/`RefBase` then operator delete | C |
| `0x7004d8557c` | deleting destructor variant writing vptrs at this`-0x8`; ends in `HeapObject`::operator delete | C |
| `0x7004d8560c` | deleting virtual-base destructor: `x19` = this + vtable[`-0x18`], then teardown and operator delete | C |
| `0x7004d856a4` | `ProxyConsumerListener`::onFrameAvailable: promotes the weak ref with attemptIncStrong and forwards... | C |
| `0x7004d85738` | vtable slot 1: attemptIncStrong on the weak ref at `+0x30`, forward the call, then decStrong | C |
| `0x7004d857b8` | vtable slot 2: the same weak-ref promotion and forwarding as slot 1 | C |
| `0x7004d85838` | `BufferQueue`::createBufferQueueForApp: news the core, checks outProducer/outConsumer, builds both... | C |
| `0x7004d85a94` | `BufferQueue`::createBufferQueue: news a `0x1458`-byte `BufferQueueCore` and builds producer and consumer | C |
| `0x7004d85ce0` | `BufferQueue` endpoint constructor: `RefBase` at `+0x38`, BBinder, a String8, then incStrong | C |
| `0x7004d85d7c` | `BufferQueue` endpoint destructor: String8, decStrong, BBinder, IInterface and `RefBase` teardown | C |
| `0x7004d85e0c` | destructor variant storing the primary vptr at this and the secondary at this`-0x8` | C |
| `0x7004d85e9c` | virtual-base destructor: vtable[`-0x18`] adjustment, then the String8 and binder teardown | C |
| `0x7004d85f38` | deleting destructor: the `+0xee8` vptr teardown plus `HeapObject`::operator delete | C |
| `0x7004d85fd0` | deleting destructor variant with the vptrs at this and this`-0x8` | C |
| `0x7004d86068` | deleting virtual-base destructor with one trap site: vtable[`-0x18`] plus operator delete | C |
| `0x7004d86110` | `BufferQueueConsumer`::acquireBuffer: locks the core, pops the next `BufferItem` and drops it from th... | C |
| `0x7004d8675c` | vtable slot 0: under the core mutex sets the flag byte at `+0x30` and broadcasts the condition vari... | C |
| `0x7004d86800` | vtable slot 1: releases a buffer under the core mutex, tearing down its Fence and refcount | C |
| `0x7004d86a00` | vtable slot 0 of the other table: handles request codes up to `0x3f` with the core mutex held | C |
| `0x7004d86cac` | vtable slot 1: with the core mutex held serves the call on `x1`, passing `x2` on and adjusting refcounts | C |
| `0x7004d86d84` | disconnect: marks the core at `+0x30`, clears the vector, frees all buffers, broadcasts and signals | C |
| `0x7004d86e50` | vtable slot 5: walks the core's buffer array under the mutex to serve the request on `x1` | C |
| `0x7004d86fa8` | vtable slot 6: under the core mutex returns early on a `NULL` argument pair, otherwise stores them | I |
| `0x7004d87008` | vtable slot 7: passes the argument to `f_7004d884f4` with the core mutex held | I |
| `0x7004d8705c` | vtable slot 8: reads the field at core`+0x40` under the mutex and returns early when it is `NULL` | I |
| `0x7004d870c8` | vtable slot 9: range-checks `x1` (`x1 - 0x3f` then `+0x3e`) before the mutex-protected store | I |
| `0x7004d8714c` | vtable slot 10: sets the core field at `+0x128c` under the mutex and broadcasts | C |
| `0x7004d871a4` | vtable slot 11: copies the name into the String8 at core`+0x38` under the mutex | C |
| `0x7004d871fc` | vtable slot 12: stores the 32-bit argument at core`+0x1298` under the mutex and returns 0 | I |
| `0x7004d87248` | vtable slot 13: stores the 32-bit argument at core`+0x48` under the mutex | I |
| `0x7004d87294` | vtable slot 14: stores the 32-bit argument at core`+0x12c0` under the mutex | I |
| `0x7004d872e0` | vtable slot 15: copies the 8-byte core field at `+0x12c8` out to the caller under the mutex | I |
| `0x7004d8736c` | vtable slot 16: tail-calls the core dump routine `f_7004d88190` for the `BufferQueueCore` | C |
| `0x7004d87374` | `BufferQueueConsumer`::getFrameAvailableEventHandle: readable handle of the system event at `+0x1310` | C |
| `0x7004d873d4` | vtable slot 0 of the consumer side: rejects codes below `0x3f`, then serves the request under the m... | I |
| `0x7004d87604` | virtual thunk: dispatches to vtable slot `+0xd8` with all argument registers intact | I |
| `0x7004d87620` | virtual thunk: dispatches to vtable slot `+0xe0`, loading the target into `x3` | I |
| `0x7004d8762c` | virtual thunk: dispatches to vtable slot `+0xe8`, with two trap sites in the body | I |
| `0x7004d87640` | `BufferQueue` consumer-side initialiser: names it with String8::format "`unnamed-%lld-%d`" and init... | C |
| `0x7004d87910` | `BufferQueueCore` constructor: incStrong, mutex init, name from "`unnamed-%lld-%d`", `VectorImpl` mem... | C |
| `0x7004d87bf0` | second `BufferQueueCore` constructor: `RefBase`::`RefBase` at `+0x1448` plus the same naming and vector s... | C |
| `0x7004d87ee0` | `BufferQueueCore` teardown: destroys the system event and condition variable, clears vectors and fe... | C |
| `0x7004d88068` | destroys a `VectorImpl` member: sets the vptr from `+0xef0`, then finish_vector and ~`VectorImpl` | C |
| `0x7004d8809c` | core destructor: runs the `f_7004d87ee0` teardown, then `RefBase`::~`RefBase` on `+0x1448` | C |
| `0x7004d880cc` | virtual-base core destructor: `x19` = this + vtable[`-0x18`], teardown, then `RefBase` at `+0x1448` | C |
| `0x7004d88108` | deleting core destructor: `f_7004d87ee0`, `RefBase`::~`RefBase` at `+0x1448`, `HeapObject`::operator delete | C |
| `0x7004d8f59c` | `BpGraphicBufferProducer` proxy stub: writes an int32 then allocates a Fence (`HeapObject`::operator... | C |
| `0x7004d8f718` | one-way proxy stub: builds a Parcel, writes the interface token and one int32, then destroys it w... | C |
| `0x7004d8f7b4` | proxy stub that allocates a `GraphicBuffer` from the reply and incStrong's it, bailing out when `x1`... | C |
| `0x7004d8f928` | proxy stub: writes the token and a raw blob with Parcel::write, then reads one int32 status | C |
| `0x7004d8f9f0` | proxy stub writing an int32 plus a raw blob and reading back an int32 and an int64 | C |
| `0x7004d8fb24` | one-way proxy stub: writes an int32 and a raw blob, with no read callee anywhere in the body | C |
| `0x7004d8fbd4` | proxy stub writing the interface token and one int32 and reading the int32 reply | C |
| `0x7004d8fc88` | proxy stub marshalling a binder argument (asBinder then writeStrongBinder) plus an int32 and decS... | C |
| `0x7004d8fe14` | proxy stub that saves `x1` and returns it in `x0` after a token write, an int32 write and an int32 read | C |
| `0x7004d8feb0` | proxy stub sending a native handle (Parcel::writeNativeHandle) plus an int32, only when the point... | C |
| `0x7004d8ff74` | proxy stub that saves five arguments (`x1`..`x5`) and writes the interface token plus one int32 | C |
| `0x7004d90048` | proxy stub writing an int32 and a raw blob for the argument kept in `x21`, then destroying the Parcel | C |
| `0x7004d90118` | thunk: loads the object at `x0+0x10`, sets `x1`=0xf and tail-dispatches its vtable slot `+0x30` | I |
| `0x7004d90140` | proxy stub checking `x1` non-null and `x2` >= 1, then writing an int32 and reading an int32 and an int64 | C |
| `0x7004d90290` | a second op code with the same guards (`x1` non-null, `x2` >= 1); writes an int32, reads an int32 and... | C |
| `0x7004d903d8` | non-deleting destructor: destroys the `BpRefBase` and IInterface subobjects, then tail-calls `RefBas`... | C |
| `0x7004d90420` | deleting destructor: the same three base destructors, then frees the object with `HeapObject`::oper... | C |
| `0x7004d90470` | adjusting non-deleting destructor: relocates to `x0` + vtable[`-0x18`], destroys `BpRefBase`, tail-call... | C |
| `0x7004d904b8` | adjusting deleting destructor: same relocation, then `RefBase`::~`RefBase` is called and `HeapObject`::... | C |
| `0x7004d90508` | returns Fence::getFlattenedSize() of the Fence at (`x0`+8)`+0x30` plus that field's offset `0x30` | C |
| `0x7004d90528` | tail-forwards to Fence::getFdCount on the Fence pointer at (`x0`+8)`+0x30` | C |
| `0x7004d90534` | flatten helper: sizes the Fence with getFlattenedSize, then calls Fence::flatten at the running o... | C |
| `0x7004d90608` | forwards to `f_7004d8f210` with `x0` reloaded from `+0x8` and the argument block spilled on the stack | I |
| `0x7004d90644` | constant getter: returns the address of the object's `+0xc38` subobject, nothing else | I |
| `0x7004d90650` | builds a Bp proxy (`HeapObject`::operator new plus `RefBase`/IInterface/`BpRefBase` ctors) from the han... | C |
| `0x7004d907e0` | unreachable trap stub, 4-byte body: one `rt_udf` site and no operations | I |
| `0x7004d907e4` | trap stub (1 `rt_udf`, 4 bytes) with no callers and no operations | I |
| `0x7004d907e8` | dead entry: 4-byte unreachable trap stub holding a single `rt_udf` site | I |
| `0x7004d907ec` | empty trap stub: prologue plus one `rt_udf`, 4-byte span, no memory access | I |
| `0x7004d907f0` | unreachable trap stub (span 4 B, trap=1): nothing in the body but `rt_udf` | I |
| `0x7004d907f4` | 4-byte `rt_udf` stub with no operations and no callers | I |
| `0x7004d907f8` | `BnProducerListener`::onTransact: for code 1 checks the parcel interface against `+0x10` and dispatch... | C |
| `0x7004d9085c` | second `BnProducerListener`::onTransact variant: same code-1 interface check with the object `0x10` b... | C |
| `0x7004d908c4` | unreachable trap stub, 4-byte body, one `rt_udf` site | I |
| `0x7004d908c8` | trap-only stub: prologue and a single `rt_udf`, no callers | I |
| `0x7004d908cc` | 4-byte dead stub that holds only an `rt_udf` trap site | I |
| `0x7004d908d0` | unreachable trap stub, 1 `rt_udf`, 4-byte span, no operations | I |
| `0x7004d908d4` | stub whose whole body is one `rt_udf` trap (4 bytes) | I |
| `0x7004d908d8` | unreachable trap stub with no callers and no operations | I |
| `0x7004d908dc` | getter: returns the 64-bit field at `x0+0x18` | I |
| `0x7004d908e4` | unreachable trap stub, 4-byte body, one `rt_udf` site | I |
| `0x7004d908e8` | trap-only stub: prologue and a single `rt_udf`, 4 bytes, no callers | I |
| `0x7004d908ec` | getter: returns the 64-bit field at `x0+0x10` | I |
| `0x7004d908f4` | 4-byte dead stub that holds only an `rt_udf` trap site | I |
| `0x7004d908f8` | unreachable trap stub, 1 `rt_udf`, 4-byte span, no memory access | I |
| `0x7004d908fc` | stub whose whole body is one `rt_udf` trap (4 bytes) | I |
| `0x7004d90900` | unreachable trap stub with no callers and no operations | I |
| `0x7004d90904` | non-deleting destructor keyed off vtable offset `0xf90`: ~`BpRefBase` at `+0x10`, ~IInterface, then Ref... | C |
| `0x7004d90944` | deleting form of the `0xf90` destructor: same subobject destruction, then `HeapObject`::operator delete | C |
| `0x7004d9098c` | proxy stub with no payload: writes only the interface token and transacts (`x1` = 1, `x4` = 1) | C |
| `0x7004d90a00` | non-deleting destructor variant: ~`BpRefBase` with the descriptor at `0xf90+0x48`, tail `RefBase`::~Ref... | C |
| `0x7004d90a40` | deleting destructor variant for the same layout: `BpRefBase`/IInterface destructors then `HeapObject`... | C |
| `0x7004d90a94` | non-deleting destructor for the subobject 0x8 before the frame: ~`BpRefBase`, ~IInterface, then Ref... | C |
| `0x7004d90ad0` | deleting destructor for that same subobject layout, ending in `HeapObject`::operator delete | C |
| `0x7004d90b20` | adjusting non-deleting destructor: object at `x0` + vtable[`-0x18`], ~`BpRefBase` at `+0x10`, tail `RefBas`... | C |
| `0x7004d90b68` | adjusting deleting destructor: same virtual-base relocation, then `RefBase`::~`RefBase` and `HeapObjec`... | C |
| `0x7004d90bb8` | ISurfaceComposer::getInterfaceDescriptor: returns the descriptor pointer stored at `x0+0x2c0` | C |
| `0x7004d90bc4` | ISurfaceComposer::asInterface: wraps a binder handle in a new proxy object (new + `RefBase`/IInterf... | C |
| `0x7004d90d2c` | ISurfaceComposer::ISurfaceComposer ctor: constructs the IInterface base at `x1`+8 and installs both... | C |
| `0x7004d90d68` | forwards to IInterface::~IInterface with the base subobject at `x1`+8 | C |
| `0x7004d90d70` | ISurfaceComposer::~ISurfaceComposer entry is a 4-byte unreachable trap stub (one `rt_udf`), not rea... | I |
| `0x7004d90d74` | second ISurfaceComposer::~ISurfaceComposer slot: trap stub, 1 `rt_udf`, no operations | I |
| `0x7004d90d78` | third ISurfaceComposer::~ISurfaceComposer entry, also a 4-byte `rt_udf` trap stub | I |
| `0x7004d90d7c` | fourth ISurfaceComposer::~ISurfaceComposer entry, an empty 4-byte trap stub | I |
| `0x7004d90d80` | `BnSurfaceComposer`::onTransact: switches on Binder code 1..`0x1f` and unmarshals each op's arguments... | C |
| `0x7004d91a04` | builds a `DisplayInfo`: zeroes `+0x30`..`+0x4c`, constructs a Region, sets `+0x3c` = 1, tail-calls Rect::... | C |
| `0x7004d91a60` | `VectorImpl` destructor helper: installs the vtable from vtable`+0xfd0`, finish_vector, then tail ~Ve... | C |
| `0x7004d91a94` | cleanup: decStrong's the binder at `x1+0x10` when it is non-null, otherwise returns straight away | C |
| `0x7004d91af0` | `VectorImpl` destructor helper for the vtable at `+0xfc8`: finish_vector then tail ~`VectorImpl` | C |
| `0x7004d91b24` | cleanup: destroys the Region at `x0+0x58`, then decStrong's the binder at `x1+0x8` | C |
| `0x7004d91b88` | `VectorImpl` destructor helper for the vtable at `+0xfc0`: finish_vector then tail ~`VectorImpl` | C |
| `0x7004d91bbc` | constructs two `VectorImpls` (element size 8, capacity 7) at `x0`+8 and `x0+0x38` and links `+0x68` to th... | C |
| `0x7004d91c20` | flatten helper for `FrameStats`: writes the size when not fixed-size, then `FrameStats`::flatten into... | C |
| `0x7004d91cc8` | `VectorImpl` destructor helper for vtable`+0xfd8`: finish_vector, ~`VectorImpl`, and repoints `+0x38` and... | C |
| `0x7004d91d38` | forwards to `BnSurfaceComposer`::onTransact with the this pointer 8 bytes lower | C |
| `0x7004d91d40` | unreachable trap stub, 4-byte body, one `rt_udf` site | I |
| `0x7004d91d44` | trap-only stub: prologue and a single `rt_udf`, no callers | I |
| `0x7004d91d48` | this-pointer adjustor: returns `x0 + 0x8` without dereferencing anything | I |
| `0x7004d91d50` | getter: returns the pointer stored at `x0+0x2c0` | I |
| `0x7004d91d5c` | asInterface helper: strzcmp16 matches `x1`'s descriptor against the one at `+0x2c0` and incStrong's t... | C |
| `0x7004d91df8` | second asInterface helper: same descriptor compare, returning the object reached through vtable[-... | C |
| `0x7004d91e98` | getter: reads `+0x2c0` and returns it (descriptor pointer of a second interface) | I |
| `0x7004d91ea4` | 4-byte dead stub that holds only an `rt_udf` trap site | I |
| `0x7004d91ea8` | unreachable trap stub, 1 `rt_udf`, 4-byte span, no operations | I |
| `0x7004d91eac` | stub whose whole body is one `rt_udf` trap (4 bytes) | I |
| `0x7004d91eb0` | unreachable trap stub with no callers and no operations | I |
| `0x7004d91eb4` | unreachable trap stub, 4-byte body, one `rt_udf` site | I |
| `0x7004d91eb8` | trap-only stub: prologue and a single `rt_udf`, 4 bytes | I |
| `0x7004d91ebc` | 4-byte dead stub holding one `rt_udf` trap site | I |
| `0x7004d91ec0` | unreachable trap stub, 1 `rt_udf`, no memory access | I |
| `0x7004d91ec4` | stub whose body is a single `rt_udf` trap site (4 bytes) | I |
| `0x7004d91ec8` | unreachable trap stub with no callers | I |
| `0x7004d91ecc` | unreachable trap stub, 4-byte body, one `rt_udf` site | I |
| `0x7004d91ed0` | trap-only stub: prologue and a single `rt_udf` | I |
| `0x7004d91ed4` | getter: returns the 64-bit field at `x0+0x10` | I |
| `0x7004d91edc` | 4-byte dead stub that holds only an `rt_udf` trap site | I |
| `0x7004d91ee0` | unreachable trap stub, 1 `rt_udf`, 4-byte span | I |
| `0x7004d91ee4` | stub whose whole body is one `rt_udf` trap | I |
| `0x7004d91ee8` | unreachable trap stub with no callers and no operations | I |
| `0x7004d91eec` | non-deleting destructor with vtable offset `0xfa8`: ~`BpRefBase` at +8, ~IInterface, then `RefBase`::~R... | C |
| `0x7004d91f2c` | deleting form of the `0xfa8` destructor: `BpRefBase`/IInterface destruction then `HeapObject`::operator... | C |
| `0x7004d91f74` | ISurfaceComposer proxy slot 0: reads a strong binder from the reply and wraps it with ISurfaceCom... | C |
| `0x7004d92020` | ISurfaceComposer proxy slot 1: wraps the reply binder as an IGraphicBufferAlloc and releases the... | C |
| `0x7004d920cc` | vtable slot 2: stores zero into the field at `x8`, a setter with no other effect | I |
| `0x7004d920d4` | proxy slot 3: writes a connection name (Parcel::writeString8) and an int32, then reads a strong b... | C |
| `0x7004d92180` | proxy slot 4: passes a strong binder in and wraps the returned binder as an IGraphicBufferProduce... | C |
| `0x7004d9233c` | proxy slot 5: writes a strong binder then transacts with code 6, no reply read | C |
| `0x7004d923c0` | proxy slot 6: writes an int32 and reads a strong binder back from the reply | C |
| `0x7004d92460` | proxy slot 7: writes an int32 then converts two argument structs through `f_7004d96464` and f_7004d... | I |
| `0x7004d9256c` | proxy slot 8: transacts with the interface token only (`x1` = 1, `x4` = 0, no arguments written) | C |
| `0x7004d925e0` | proxy slot 9: writes a strong binder and turns the reply status into 0 or 1 | C |
| `0x7004d926d8` | proxy slot 10: writes a strong binder and an int32, then reads one int32 result | C |
| `0x7004d92790` | proxy slot 11: writes a binder, reads a count and resizes the caller's `VectorImpl` before filling it | C |
| `0x7004d928a4` | proxy slot 12: reads an in-place blob from the parcel and memcpy's it into the caller's buffer | C |
| `0x7004d92964` | proxy slot 13: transacts with code 0xb and returns the reply's int32 | C |
| `0x7004d929f8` | proxy slot 14: writes one int32 and reads one int32 back, a plain parameter pass-through | C |
| `0x7004d92aa4` | proxy slot 15: clears a `DisplayEDID` and reads the reply's int32 and int64 fields | C |
| `0x7004d92b7c` | proxy slot 16: writes an int32 argument and reads an int32 result, destroying the Parcel at the end | C |
| `0x7004d92c28` | proxy slot 17: writes a float pair and an int32 into the request body | C |
| `0x7004d92cec` | proxy slot 18: reads an int32 and a float from the reply, then destroys the Parcel | C |
| `0x7004d92dac` | proxy slot 19: writes an int32 and reads an int32 through the proxy | C |
| `0x7004d92e58` | proxy slot 20: reads a single int32 result and closes the Parcel with ~Parcel | C |
| `0x7004d92f08` | proxy slot 21: another value code; writes an int32 argument and reads the int32 reply | C |
| `0x7004d92fb4` | proxy slot 22: reads one int32 out of the reply and tears the Parcel down | C |
| `0x7004d93064` | proxy slot 23: writes an int32 argument and reads an int32 status back | C |
| `0x7004d93110` | proxy slot 24: reads one int32 from the reply and returns through the usual epilogue | C |
| `0x7004d931c0` | proxy slot 25: writes a single float (Parcel::writeFloat with a one-lane `VSET`) then reads an int32 | C |
| `0x7004d9326c` | proxy slot 26: reads an int32 and a float from the reply | C |
| `0x7004d9331c` | proxy slot 27: writes a binder and four int32s copied from the caller's argument block with write... | C |
| `0x7004d93484` | proxy slot 28: transacts with code 0xf and no payload, returning the reply's int32 | C |
| `0x7004d93508` | proxy slot 29: unflattens a `FrameStats` from the reply (isFixedSize, getFlattenedSize, readInplace) | C |
| `0x7004d935e8` | non-deleting destructor at vtable offset `0xfa8` for the subobject 0x8 before the frame, tail `RefBase` | C |
| `0x7004d93630` | deleting destructor for that `0xfa8` subobject: same bases then `HeapObject`::operator delete | C |
| `0x7004d93680` | adjusting non-deleting destructor at `0xfa8`: relocates through vtable[`-0x18`], ~`BpRefBase`, tail Ref... | C |
| `0x7004d936c8` | adjusting deleting destructor at `0xfa8`: base destruction then `HeapObject`::operator delete | C |
| `0x7004d93718` | `VectorImpl` destructor helper for vtable`+0xfd8`: finish_vector then tail ~`VectorImpl` | C |
| `0x7004d9374c` | `VectorImpl` destructor helper at `+0xfd8` that also frees the vector storage with `NvOsFree` | C |
| `0x7004d93788` | empty function, 5 lines: prologue and return only, no operations | I |
| `0x7004d9378c` | empty function, 5 lines, 4-byte span: nothing but the epilogue | I |
| `0x7004d93790` | byte-copy thunk: tail-calls memcpy with the length in `x3` | C |
| `0x7004d937b0` | inline unrolled copy: 64-bit load/store four at a time while `x3` bytes remain, then the tail words | I |
| `0x7004d93820` | byte-move thunk: tail-calls memmove with the length in `x3` | C |
| `0x7004d93834` | second memmove tail thunk at a neighbouring address, same length conversion from `x3` | C |
| `0x7004d93848` | `VectorImpl` destructor helper at `+0xfc8` that also frees the storage with `NvOsFree` | C |
| `0x7004d93890` | constructs `x2` records: clears each entry's fields, builds the Region at `+0x58` and an invalid Rect | C |
| `0x7004d93920` | destroys an array of `x2` records `0x88` bytes apart: ~Region and decStrong per element | C |
| `0x7004d939a0` | copy-constructs `x3` records: Region copy constructor plus incStrong of the binder at `+0x10` | C |
| `0x7004d93a70` | copy loop with split source pointers: binder at `x2+0x10`, Region at `x2+0x58`, for `x3` records | C |
| `0x7004d93b40` | tail thunk into `f_7004d93b60` with all registers untouched | I |
| `0x7004d93b50` | tail thunk into `f_7004d93c90` with all registers untouched | I |
| `0x7004d93b60` | copies `x2` records of `0x88` bytes (`x2`*17 words): Region copy plus incStrong, releasing replaced bin... | C |
| `0x7004d93c90` | same record copy without the 17-word size math: Region copy, incStrong and decStrong per element... | C |
| `0x7004d93dac` | `VectorImpl` destructor helper at `+0xfd0` that also frees the storage with `NvOsFree` | C |
| `0x7004d93df0` | zero-fills `x2` records of `0x48` bytes, writing six zeroed pairs from `x1+0x3c` onward | I |
| `0x7004d93e30` | releases `x2` records `0x48` bytes apart, decStrong'ing the object at `+0x10` of each | C |
| `0x7004d93eb0` | retains `x2` records `0x48` bytes apart: incStrong at `+0x10` of each while copying from the source list | C |
| `0x7004d93f60` | retain loop whose source pointer advances separately (`x2+0x18`) from the destination (`x1+0x10`) | C |
| `0x7004d94010` | copies `x3` records `0x48` bytes apart, incStrong'ing the new binder and decStrong'ing the replaced one | C |
| `0x7004d94120` | second such record copy loop, starting its index at zero and releasing old references as it goes | C |
| `0x7004d94220` | `VectorImpl` destructor helper at `+0xfc0` that also frees the storage with `NvOsFree` | C |
| `0x7004d9425c` | empty function, 5 lines: prologue and return only | I |
| `0x7004d94260` | trap-only stub with a 16-byte body holding three `rt_udf` sites and no operations | I |
| `0x7004d94270` | copies `x3` records of `0x70` bytes, storing the 64-bit pair at `+0x30`/`+0x38` of each | I |
| `0x7004d94320` | same `0x70`-byte record copy, writing the pair at `+0x40`/`+0x48` of each destination record | I |
| `0x7004d943c0` | copies `x3` records of 64 bytes (eight qwords each), with a separate one-record tail step | I |
| `0x7004d94470` | second `0x70`-byte record copy (no trap sites): only the `+0x38` field of each record is stored | I |
| `0x7004d94514` | ISurfaceComposerClient::getInterfaceDescriptor: returns the descriptor pointer stored at `x0+0x2c8` | C |
| `0x7004d94520` | ISurfaceComposerClient::asInterface: builds the Bp proxy (new + `RefBase`/IInterface/`BpRefBase`) for... | C |
| `0x7004d94688` | ISurfaceComposerClient::ISurfaceComposerClient ctor: IInterface base at `x1`+8, then both vtable po... | C |
| `0x7004d946c4` | forwards to IInterface::~IInterface with the base at `x1`+8 | C |
| `0x7004d946cc` | ISurfaceComposerClient::~ISurfaceComposerClient entry is a 4-byte `rt_udf` trap stub, not real code | I |
| `0x7004d946d0` | second destructor slot of the same interface: 4-byte trap stub | I |
| `0x7004d946d4` | third destructor slot of the same interface: 4-byte trap stub, no operations | I |
| `0x7004d946d8` | 6-line destructor slot holding only two `rt_udf` sites | I |
| `0x7004d946e0` | `BnSurfaceComposerClient`::onTransact: switches on Binder code 1..0xd and unmarshals each op (10 in... | C |
| `0x7004d94de0` | `VectorImpl` destructor helper that takes its vtable from field `+0x0` instead of an offset table | C |
| `0x7004d94e14` | `VectorImpl` destructor helper for the vtable at `+0xff8`: finish_vector then tail ~`VectorImpl` | C |
| `0x7004d94e48` | forwards to `BnSurfaceComposerClient`::onTransact with the this pointer 8 bytes lower | C |
| `0x7004d94e50` | `BnSurfaceComposerClient`::onGetNativeHandle: routes codes 0xd, 9 and 5 to vtable `+0x40`, else BBind... | C |
| `0x7004d94eac` | second onGetNativeHandle variant: same code tests, dispatching through vtable slot `+0x48` from `x0`-8 | C |
| `0x7004d94f10` | unreachable trap stub, 4-byte body, one `rt_udf` site | I |
| `0x7004d94f14` | trap-only stub: prologue and a single `rt_udf`, no callers | I |
| `0x7004d94f18` | this-pointer adjustor: returns `x0 + 0x8`, no memory access | I |
| `0x7004d94f20` | getter: returns the pointer stored at `x0+0x2c8` | I |
| `0x7004d94f2c` | asInterface helper for the `+0x2c8` descriptor: strzcmp16 match then incStrong of the object | C |
| `0x7004d94fc8` | second `+0x2c8` asInterface helper, returning the object reached through vtable[`-0x18`] | C |
| `0x7004d95068` | getter: reads the `+0x2c8` descriptor pointer and returns it | I |
| `0x7004d95074` | 4-byte dead stub that holds only an `rt_udf` trap site | I |
| `0x7004d95078` | unreachable trap stub, 1 `rt_udf`, 4-byte span, no operations | I |
| `0x7004d9507c` | stub whose whole body is one `rt_udf` trap (4 bytes) | I |
| `0x7004d95080` | unreachable trap stub with no callers and no operations | I |
| `0x7004d95084` | unreachable trap stub, 4-byte body, one `rt_udf` site | I |
| `0x7004d95088` | trap-only stub: prologue and a single `rt_udf`, 4 bytes | I |
| `0x7004d9508c` | 4-byte dead stub holding one `rt_udf` trap site | I |
| `0x7004d95090` | unreachable trap stub, 1 `rt_udf`, no memory access | I |
| `0x7004d95094` | stub whose body is a single `rt_udf` trap site (4 bytes) | I |
| `0x7004d95098` | unreachable trap stub with no callers | I |
| `0x7004d9509c` | unreachable trap stub, 4-byte body, one `rt_udf` site | I |
| `0x7004d950a0` | trap-only stub: prologue and a single `rt_udf` | I |
| `0x7004d950a4` | getter: returns the 64-bit field at `x0+0x10` | I |
| `0x7004d950ac` | unreachable trap stub, 4 bytes: one `rt_udf` site, no prologue body and no callee | I |
| `0x7004d950b0` | 4-byte `rt_udf` trap stub; the body holds no operations beyond the trap the recompiler drops | I |
| `0x7004d950b4` | empty stub: 4 bytes ending in an unreachable `rt_udf`, nothing to execute | I |
| `0x7004d950b8` | trap-only stub of 4 bytes, last of four consecutive `rt_udf` entries | I |
| `0x7004d950bc` | non-deleting destructor: destroys `BpRefBase` at `+0x8` and IInterface at `+0x18`, then tails `RefBase`::... | C |
| `0x7004d950fc` | deleting destructor: `BpRefBase`/IInterface subobject destroys and `RefBase`::~`RefBase`, then `HeapObje`... | C |
| `0x7004d95144` | vtable slot 0 onTransact: writes interface token, a String8 and an int32 into a reply Parcel, rea... | C |
| `0x7004d95330` | vtable slot 1 transact: interface token plus one strong binder written, int32 read back, reply Pa... | C |
| `0x7004d953c4` | vtable slot 2 transact: same token and strong-binder reply, int32 argument 3 | C |
| `0x7004d95458` | vtable slot 3 transact: flattens a `FrameStats` into the reply Parcel via isFixedSize and getFlatte... | C |
| `0x7004d95550` | thunk: reloads the object pointer from `x0+0x10` and tail-dispatches vtable `+0x30` with transaction... | I |
| `0x7004d9556c` | thunk: object at `x0+0x10`, vtable slot `+0x30`, transaction code 9 | I |
| `0x7004d95588` | thunk: object at `x0+0x10`, vtable slot `+0x30`, transaction code 0xd | I |
| `0x7004d955a4` | vtable slot 7 transact: writes interface token then the int64 at `x19+0x0`, destroys the Parcel | C |
| `0x7004d95628` | vtable slot 8 transact: interface token, a strong binder and an int64 into the reply Parcel | C |
| `0x7004d956c4` | vtable slot 9 transact: interface token, strong binder and an int32 taken from `x2` into the reply... | C |
| `0x7004d95760` | vtable slot 10 transact: token, binder and int32 reply, plus one unreachable trap site | C |
| `0x7004d95800` | vtable slot 11 transact: writes token and int64, reads an int32 and a strong binder back out of t... | C |
| `0x7004d95994` | vtable slot 12 transact: writes a strong binder then hands the Parcel to `f_7004d962c0` to unflatten | C |
| `0x7004d95a44` | vtable slot 13 transact: reads a c-string from the Parcel into a String8 with setTo | C |
| `0x7004d95ae8` | destructor of the subobject at `x0-0x8`: `BpRefBase` and IInterface destroys, tails `RefBase`::~`RefBase` | C |
| `0x7004d95b30` | deleting destructor of the subobject at `x0-0x8`: subobject destroys then `HeapObject`::operator delete | C |
| `0x7004d95b80` | virtual-base destructor: adjusts `x19` = `x0` + vtable[`-0x18`], destroys `BpRefBase`, tails `RefBase`::~Re... | C |
| `0x7004d95bc8` | deleting virtual-base destructor: same `x0` + vtable[`-0x18`] adjust plus `HeapObject`::operator delete | C |
| `0x7004d95c18` | destroys a `VectorImpl` (finish_vector, ~`VectorImpl`), installs vtable from `+0xff8` and frees with Nv... | C |
| `0x7004d95c60` | zeroes the 8-byte slots at `x1` for the count in `x2`, four stores per loop iteration | I |
| `0x7004d95cb0` | walks `x2` pointers with an 8-byte stride calling `RefBase`::decStrong on each | C |
| `0x7004d95d10` | walks `x3` objects with an 8-byte stride calling `RefBase`::incStrong on each | C |
| `0x7004d95d80` | reference-count loop: incStrong on `x3` consecutive slots at `x21`, 8 bytes apart | C |
| `0x7004d95de4` | moves vector entries with memmove then re-points the references via `RefBase`::renameRefs | C |
| `0x7004d95e48` | vector shift: memmove of the entries then `RefBase`::renameRefs on the table at `+0x8` | C |
| `0x7004d95eac` | translates index `x1` through the two pointer tables at `+0x8` and `+0x10` and tails `RefBase`::renameRefId | C |
| `0x7004d95ed8` | destroys a `VectorImpl`, sets its vtable from `+0x0` and frees the storage with `NvOsFree` | C |
| `0x7004d95f20` | clears the pointer slots at `x1` for `x2` entries in an unrolled four-store loop | I |
| `0x7004d95f70` | decStrong sweep over `x2` slots at `x20`, 8 bytes per step | C |
| `0x7004d95fd0` | incStrong sweep over `x3` objects at `x21`, 8 bytes per step | C |
| `0x7004d96040` | refcount bump across `x3` consecutive slots, one incStrong per slot | C |
| `0x7004d960a4` | shifts vector entries with memmove and renames the references held after the table at `+0x10` | C |
| `0x7004d96108` | memmove of a table slice followed by `RefBase`::renameRefs on that same slice | C |
| `0x7004d9616c` | translates index `x1` through the pointer tables at `+0x8`/`+0x10` and tails `RefBase`::renameRefId | C |
| `0x7004d96198` | flattens a layer state into a Parcel: binder, int32, float, inplace bytes and the Region | C |
| `0x7004d962c0` | unflattens a layer state from a Parcel: binder, int32, float and inplace data read back in order | C |
| `0x7004d96464` | writes the binder from `x0+0x0` into the Parcel, then calls `f_7004d96198` to flatten the layer | C |
| `0x7004d964d0` | reads a client binder via ISurfaceComposerClient::asInterface and unflattens the layer with f_700... | C |
| `0x7004d96598` | writes a binder, an int32 and inplace bytes into the Parcel for the transaction | C |
| `0x7004d96690` | reads a producer binder through IGraphicBufferProducer::asInterface plus int32 and inplace arguments | C |
| `0x7004d96830` | `StreamSplitter`::onFrameAvailable: locks the splitter, acquires from the input queue and attaches/... | C |
| `0x7004d96c90` | onFrameAvailable helper: clears `ST32[x0+0x0]`, copies the buffer handle at `x1+0x0` and bumps its re... | I |
| `0x7004d96ce0` | releases a buffer slot's fence: atomic_dec, then Fence::~Fence and operator delete when it reache... | C |
| `0x7004d96d3c` | Surface::Surface: memset, `RefBase` base, Region, mutex init and readable-handle system event attach | C |
| `0x7004d971fc` | adjustor thunk: rebases the receiver to `x0-0x10` and tail-dispatches vtable slot `+0x58` | I |
| `0x7004d97214` | adjustor thunk: receiver `x0-0x10`, vtable slot `+0x30` | I |
| `0x7004d9722c` | adjustor thunk: receiver `x0-0x10`, vtable slot `+0x38` | I |
| `0x7004d97244` | adjustor thunk: receiver `x0-0x10`, vtable slot `+0x40` | I |
| `0x7004d9725c` | adjustor thunk: receiver `x0-0x10`, vtable slot `+0x50` | I |
| `0x7004d97274` | thunk: rebases `x0` and marshals five register arguments onto the stack before vtable slot `+0x48` | I |
| `0x7004d972f0` | dequeueBuffer_DEPRECATED wrapper: allocates a Fence, waits on it, then reports the transaction st... | C |
| `0x7004d973e0` | thunk: rebased receiver with `x2` passed through to vtable slot `+0x38` | I |
| `0x7004d973fc` | thunk: rebased receiver, `x2` forwarded to vtable slot `+0x60` | I |
| `0x7004d97414` | thunk: rebased receiver, `x2` and `x3` forwarded through vtable slot `+0x40` | I |
| `0x7004d97430` | Surface destructor: installs the vtable from `+0x18`, tears down mutex, system event and Region, ta... | C |
| `0x7004d97580` | vtable slot 8: walks the `0xd8`-byte records at `x0+0xf38` under the mutex, releasing each reference | I |
| `0x7004d97638` | deleting destructor: calls `f_7004d97430` then frees the object with `HeapObject`::operator delete | I |
| `0x7004d9765c` | Surface::getIGraphicBufferProducer: copies the producer from `x0+0xd0` and incStrongs it | C |
| `0x7004d97680` | Surface::getQueuedFrameNumber: returns the counter at `x0+0xf30` through `x1` | C |
| `0x7004d97690` | clamps `x1` into the bound pair at `x0+0x4c` and stores it at `x0+0xf24`, returning 0 | I |
| `0x7004d976b0` | vtable slot 0: locks `x0+0xf38`, waits on the system event and duplicates the pending Fence | I |
| `0x7004d978e0` | vtable slot 1: under the mutex at `x0+0xf38` allocates a Fence and bumps its atomic count | I |
| `0x7004d979f8` | vtable slot 6: takes and immediately releases the mutex at `x0+0xf38` and returns 0 | I |
| `0x7004d97a30` | vtable slot 2: allocates a Fence under the mutex and intersects a Rect using systemTime | I |
| `0x7004d97c38` | vtable slot 4: range-checks `x1`-2 against 7 and runs the buffer path under the mutex at `x0+0xf38` | I |
| `0x7004d97dc4` | graphic-buffer-producer transact dispatcher: switches on the code in `x1` through a `0xca6` jump tabl... | C |
| `0x7004d98280` | builds a `GraphicBuffer` from the transaction arguments and reference-counts the result | I |
| `0x7004d98494` | vtable slot 7: locks `x0+0xf38` and forwards the request to the client object at `x20+0xd0` | I |
| `0x7004d98564` | setter: stores `x1` into the int32 at `x0+0xee4` while holding the mutex at `x0+0xf38` | I |
| `0x7004d985a8` | validates the rectangle in `x1` (its second int against the first) while holding the mutex | I |
| `0x7004d98650` | under the mutex, calls into the client at `x20+0xd0` and turns a negative result into a strerror me... | C |
| `0x7004d986f0` | rejects `x1`/`x2` when a sign bit is set, then stores the pair under the mutex at `x0+0xf38` | I |
| `0x7004d98778` | second negative-argument guard on the same value pair, applied while holding the mutex | I |
| `0x7004d98800` | setter: stores `x1` at `x0+0xee0` under the mutex when `x1` is not negative | I |
| `0x7004d98850` | validates the mode in `x1` against 4 and 3 before touching the mutex at `x0+0xf38` | I |
| `0x7004d988a8` | setter: stores `x1` into the int32 at `x0+0xf04` while holding the mutex | I |
| `0x7004d988ec` | setter: stores `x1` into the int32 at `x0+0xf08` under the mutex at `x0+0xf38` | I |
| `0x7004d98930` | setter: stores the 64-bit `x1` at `x0+0xee8` under the mutex at `x0+0xf38` | I |
| `0x7004d98974` | maps a small code (0..`0x3f`) under the mutex, falling back to strerror for a bad one | C |
| `0x7004d98a10` | vtable slot 20: builds a Region with set/andSelf/subtract and calls `f_7004d98494` | I |
| `0x7004d98f40` | sets up the `GraphicBufferMapper`: locks, constructs it and registers the exit handler | C |
| `0x7004d992a4` | vtable slot 21: unlocks the async `GraphicBuffer` at `x0+0xf58` and reports failure through strerror | I |
| `0x7004d99390` | destroys the object behind `x0+0x2d0`: locks it, deletes the pointer at `+0x2d8`, unlocks | I |
| `0x7004d993d4` | tail call that incStrongs the object at `x0-0x10`, compensating for the vtable offset | I |
| `0x7004d993e8` | tail call that decStrongs the object at `x0-0x10` | I |
| `0x7004d993fc` | `SurfaceControl` constructor: `RefBase` base, mutex init and one incStrong on the owning client | I |
| `0x7004d994bc` | `SurfaceControl`::~`SurfaceControl`: destroys the layer, drops the client reference and finalizes the... | C |
| `0x7004d99550` | `SurfaceControl`::destroy: tells `SurfaceComposerClient` to destroy the surface and drops a reference | C |
| `0x7004d995f4` | deleting destructor for `SurfaceControl`: runs ~`SurfaceControl` then frees the object | C |
| `0x7004d99618` | 4-byte forwarder: tail-calls `SurfaceControl`::destroy with no other work | C |
| `0x7004d9961c` | `SurfaceControl`::isSameSurface: compares the two handles' `+0x20` ids and returns 0 or 1 | C |
| `0x7004d99648` | `SurfaceControl`::setLayerStack: forwards the layer stack to `SurfaceComposerClient` | C |
| `0x7004d99670` | `SurfaceControl`::validate: returns the handle word at `x0+0x20`, or 0 for a cleared handle | C |
| `0x7004d99688` | `SurfaceControl`::setLayerStackMask: forwards to `SurfaceComposerClient`::setLayerStackMask | C |
| `0x7004d996b0` | `SurfaceControl`::setLayer: tail-forwards layer and client to `SurfaceComposerClient`::setLayer | C |
| `0x7004d996d8` | `SurfaceControl`::setPosition: tail-forwards the position to `SurfaceComposerClient`::setPosition | C |
| `0x7004d996fc` | `SurfaceControl`::setSize: forwards width and height from `x1`/`x2` to `SurfaceComposerClient`::setSize | C |
| `0x7004d99728` | `SurfaceControl`::hide: forwards to `SurfaceComposerClient`::hide | C |
| `0x7004d9974c` | `SurfaceControl`::show: forwards to `SurfaceComposerClient`::show | C |
| `0x7004d99770` | `SurfaceControl`::setFlags: forwards both flag words to `SurfaceComposerClient`::setFlags | C |
| `0x7004d9979c` | `SurfaceControl`::setTransparentRegionHint: forwards the Region to `SurfaceComposerClient` | C |
| `0x7004d997c4` | `SurfaceControl`::setAlpha: forwards the alpha to `SurfaceComposerClient`::setAlpha | C |
| `0x7004d997e8` | `SurfaceControl`::setMatrix: forwards the matrix to `SurfaceComposerClient`::setMatrix | C |
| `0x7004d9980c` | `SurfaceControl`::setCrop: forwards the crop rectangle to `SurfaceComposerClient`::setCrop | C |
| `0x7004d99834` | `SurfaceControl`::setTimestampTracking: passes the low bit of `x1` on, returns 0 | C |
| `0x7004d99874` | `SurfaceControl`::clearLayerFrameStats: forwards to `SurfaceComposerClient`::clearLayerFrameStats | C |
| `0x7004d99898` | `SurfaceControl`::getLayerFrameStats: forwards to `SurfaceComposerClient`::getLayerFrameStats | C |
| `0x7004d998c0` | `SurfaceControl`::writeSurfaceToParcel: writes the surface's binder into the Parcel and returns the... | C |
| `0x7004d99980` | `SurfaceControl`::getSurface: creates the `0xfd8`-byte Surface under the mutex at `x0+0x30` and returns it | C |
| `0x7004d99a14` | `SurfaceControl`::getSurface: allocates a `0xfd8`-byte Surface, constructs and incStrongs it | C |
| `0x7004d99a60` | `SurfaceControl`::getLayerState: forwards to `SurfaceComposerClient`::getLayerState | C |
| `0x7004d99a88` | tears down the singleton at `x0+0x2f0`: locks `x0+0x2e8`, finalizes its mutex, frees it, unlocks | I |
| `0x7004d99b10` | returns the singleton at `x0+0x300`, building it and registering an exit handler under the mutex at... | I |
| `0x7004d99bd0` | destroys that singleton: finish_vector, ~`SortedVectorImpl`, `FinalizeMutex` and free, under the mute... | I |
| `0x7004d99c70` | 4-byte forwarder: tail-calls `nn::os::FinalizeMutex` on `x0` | C |
| `0x7004d99c74` | initializes the mutex at `x0+0x10` and runs `f_7004d99cc0` (display-driver connect) under it | I |
| `0x7004d99cc0` | connects to the display driver: builds the String16 name, retries `f_7004d99de0` and sleeps with Nv... | C |
| `0x7004d99de0` | asks android::defaultServiceManager for the surface composer and wraps it with asInterface | C |
| `0x7004d99ee8` | returns the composer singleton at `x0+0x2f0`, creating and registering it under the mutex at `x0+0x2e8` | I |
| `0x7004d9a004` | Composer::getDisplaySurface: fetches the composer and calls its vtable slot `+0x40` | C |
| `0x7004d9a078` | fetches the composer, builds a `VectorImpl` and replaces the cleared list under the mutex | I |
| `0x7004d9a1e8` | Composer::setAnimationTransactionImpl: sets the flag byte at `x0+0x88` under the mutex | C |
| `0x7004d9a214` | Composer::getLayerStateLocked: makes an invalid Rect Region, looks the layer up in the sorted vec... | C |
| `0x7004d9a39c` | Composer::setPosition: locks, fetches the layer state and writes the position pair | C |
| `0x7004d9a408` | Composer::setSize: locks, fetches the layer state and stores the width/height taken from `x3` and `x4` | C |
| `0x7004d9a47c` | Composer::setLayer: stores the layer at `+0x14` and sets bit 1 of the flags at `+0x8` | C |
| `0x7004d9a4dc` | Composer::setFlags: applies the flag bits from `x3` and `x4` to the layer state under the mutex | C |
| `0x7004d9a594` | Composer::setTransparentRegionHint: sets flag `0x20` and assigns the Region at `+0x50` | C |
| `0x7004d9a5fc` | Composer::setAlpha: stores the float in s8 at `+0x24` and updates the flag word | C |
| `0x7004d9a664` | Composer::setLayerStack: applies a layer stack only when it is below `0x20` | C |
| `0x7004d9a6e0` | Composer::setLayerStackMask: stores the mask at `+0x20` and sets flag `0x80` | C |
| `0x7004d9a740` | Composer::setMatrix: pushes the four float arguments in s8-s11 into the layer state | C |
| `0x7004d9a7c8` | Composer::setCrop: sets flag `0x100` and copies the crop rectangle from `x19` | C |
| `0x7004d9a830` | finds the `DisplayState` for a display token in the sorted vector at `x21`+8, adding it when missing | I |
| `0x7004d9a938` | `SurfaceComposerClient` constructor: `RefBase` base, mutex init, composer singleton and self pointer... | C |
| `0x7004d9a98c` | `SurfaceComposerClient`::onFirstRef: fetches the composer, asks for the applet `ARUID` and registers... | C |
| `0x7004d9aa78` | `SurfaceComposerClient`::setClientARUID: two-level vtable forward with `x2` to the connection at `+0x38` | C |
| `0x7004d9aa94` | `SurfaceComposerClient`::~`SurfaceComposerClient`: dispose, drop the connection reference, finalize t... | C |
| `0x7004d9aaec` | `SurfaceComposerClient`::dispose: releases the connection object at `+0x38` under the mutex at `x0+0x10` | C |
| `0x7004d9abb4` | deleting destructor: calls ~`SurfaceComposerClient` then frees the object | C |
| `0x7004d9abd8` | `SurfaceComposerClient`::initCheck: returns the status word at `x0+0x30` | C |
| `0x7004d9abe0` | `SurfaceComposerClient`::connection: asBinder of the connection at `+0x38`, else a null handle | C |
| `0x7004d9abf4` | `SurfaceComposerClient`::linkToComposerDeath: gets the composer binder and links the death recipien... | C |
| `0x7004d9ac98` | `SurfaceComposerClient`::createSurface wrapper: calls the real creator and releases the temporary r... | C |
| `0x7004d9acf8` | `SurfaceComposerClient`::createSurface: builds a `SurfaceControl` with the applet `ARUID`, or returns s... | C |
| `0x7004d9ae08` | `SurfaceComposerClient`::setSurfaceARUID: forwards the `ARUID` to vtable slot `+0x60` of the connection | C |
| `0x7004d9ae24` | `SurfaceComposerClient`::getHotplugEventHandle: dispatches to connection vtable slot `+0x40` | C |
| `0x7004d9ae44` | `SurfaceComposerClient`::getVsyncEventHandle: dispatches to connection vtable slot `+0x48` | C |
| `0x7004d9ae64` | `SurfaceComposerClient`::getErrorEventHandle: dispatches to connection vtable slot `+0x50` | C |
| `0x7004d9ae84` | `SurfaceComposerClient`::setConductorLayer: forwards a bool (`x2` & 1) to connection vtable slot `+0x68` | C |
| `0x7004d9aea4` | `SurfaceComposerClient`::setTimestampTracking: forwards a bool to connection vtable slot `+0x70` | C |
| `0x7004d9aed0` | `SurfaceComposerClient`::getClientLayers: builds a vector of `SurfaceControls` and calls the connecti... | C |
| `0x7004d9b064` | `SurfaceComposerClient`::getLayerState: dispatches to connection vtable slot `+0x80` | C |
| `0x7004d9b084` | `SurfaceComposerClient`::getErrorText: dispatches to connection vtable slot `+0x88` | C |
| `0x7004d9b0a0` | `SurfaceComposerClient`::createDisplay: gets the composer and calls its createDisplay slot with the... | C |
| `0x7004d9b110` | `SurfaceComposerClient`::getDisplaySurface: reads the display surface through composer vtable slot... | C |
| `0x7004d9b188` | `SurfaceComposerClient`::destroyDisplay: gets the composer and calls its destroy slot at `+0x48` | C |
| `0x7004d9b1e0` | `SurfaceComposerClient`::getBuiltInDisplay: dispatches through composer vtable `+0x50` with the displ... | C |
| `0x7004d9b248` | `SurfaceComposerClient`::destroySurface: forwards the handle to connection vtable slot `+0x28` | C |
| `0x7004d9b268` | `SurfaceComposerClient`::clearLayerFrameStats: forwards to connection vtable slot `+0x30` | C |
| `0x7004d9b288` | `SurfaceComposerClient`::getLayerFrameStats: forwards `x3` to connection vtable slot `+0x38` | C |
| `0x7004d9b2a8` | `SurfaceComposerClient`::openGlobalTransaction: increments the nesting counter at `x0+0x84` under the... | C |
| `0x7004d9b2dc` | `SurfaceComposerClient`::closeGlobalTransaction: gets the client and tails `f_7004d9a078` | C |
| `0x7004d9b300` | `SurfaceComposerClient`::setAnimationTransaction: sets the byte at `x0+0x88` under the mutex | C |
| `0x7004d9b330` | `SurfaceComposerClient`::setCrop: incStrongs itself, then sets the crop on the layer state under th... | C |
| `0x7004d9b3b4` | `SurfaceComposerClient`::setPosition: same self-reference pattern, writes the position floats in s8/s9 | C |
| `0x7004d9b43c` | `SurfaceComposerClient`::setSize: takes `x2`/`x3` as width and height for the layer state | C |
| `0x7004d9b4cc` | `SurfaceComposerClient`::setLayer: passes `x2` as the layer index with a self reference held | C |
| `0x7004d9b548` | `SurfaceComposerClient`::hide: writes flag `0x40` into the layer state's flag word under the mutex | C |
| `0x7004d9b5d4` | `SurfaceComposerClient`::show: also writes flag `0x40` on the layer state, under the mutex | C |
| `0x7004d9b660` | `SurfaceComposerClient`::setFlags: applies `x2`/`x3` flag bits to the layer state under the mutex | C |
| `0x7004d9b734` | `SurfaceComposerClient`::setTransparentRegionHint: assigns the Region to the layer state under the... | C |
| `0x7004d9b7b8` | `SurfaceComposerClient`::setAlpha: passes the float in s8 as the alpha into the layer state | C |
| `0x7004d9b834` | `SurfaceComposerClient`::setLayerStack: takes `x2` as the stack and updates the layer state | C |
| `0x7004d9b8dc` | `SurfaceComposerClient`::setLayerStackMask: passes `x2` as the mask to the layer state | C |
| `0x7004d9b958` | `SurfaceComposerClient`::setMatrix: passes the four floats in s8-s11 to the layer state | C |
| `0x7004d9b9fc` | `SurfaceComposerClient`::setDisplaySurface: gets the client, takes the lock and sets the display's... | C |
| `0x7004d9ba90` | `SurfaceComposerClient`::setDisplayLayerStack: stores the stack at display-state offset `+0x18` | C |
| `0x7004d9bae4` | `SurfaceComposerClient`::setDisplayProjection: stores the orientation at `+0x1c` and the rectangle pair | C |
| `0x7004d9bb60` | `SurfaceComposerClient`::setDisplaySize: writes the width/height via the display state's dirty word | C |
| `0x7004d9bbb8` | `SurfaceComposerClient`::getDisplayConfigs: asks the composer (slot `+0x78`) for the config list and... | C |
| `0x7004d9bc24` | `SurfaceComposerClient`::getDisplayInfo: fills a `0x38`-byte vector from the composer and returns the... | C |
| `0x7004d9bd60` | `SurfaceComposerClient`::getActiveConfig: calls composer vtable slot `+0x88` for the active config id | C |
| `0x7004d9bdbc` | `SurfaceComposerClient`::setActiveConfig: passes `x1` as the config id to composer vtable slot `+0x90` | C |
| `0x7004d9be28` | `SurfaceComposerClient`::setDisplayPowerMode: passes `x1` to composer vtable slot `+0x70` | C |
| `0x7004d9be94` | `SurfaceComposerClient`::getEDID: reads the EDID blob through composer vtable slot `+0x98` | C |
| `0x7004d9bf00` | `SurfaceComposerClient`::enableVRR: passes `x1` to composer vtable slot `+0xa0` | C |
| `0x7004d9bf6c` | `SurfaceComposerClient`::setCMU: forwards the CMU vector argument from s8 to the composer connection | C |
| `0x7004d9bfe0` | `SurfaceComposerClient`::getCMU: calls composer vtable slot `+0xb0` to read the colour matrix unit | C |
| `0x7004d9c054` | `SurfaceComposerClient`::setBrightness: calls composer vtable slot `+0xe8` with the float in s8 | C |
| `0x7004d9c0c8` | `SurfaceComposerClient`::getBrightness: reads the brightness through composer vtable slot `+0xf0` | C |
| `0x7004d9c134` | `SurfaceComposerClient`::setRGBRange: passes `x1` to composer vtable slot `+0xb8` | C |
| `0x7004d9c1a0` | `SurfaceComposerClient`::getRGBRange: dispatches to composer vtable slot `+0xc0` | C |
| `0x7004d9c20c` | `SurfaceComposerClient`::setContentType: passes `x1` to composer vtable slot `+0xc8` | C |
| `0x7004d9c278` | `SurfaceComposerClient`::getContentType: locks the client, dispatches the virtual method at vtable... | C |
| `0x7004d9c2e4` | `SurfaceComposerClient`::setUnderscan: forwards `x1` to the virtual method at vtable `+0xd8` of the client | C |
| `0x7004d9c350` | `SurfaceComposerClient`::getUnderscan: dispatches the virtual method at vtable `+0xe0` and returns it... | C |
| `0x7004d9c3bc` | `SurfaceComposerClient`::clearAnimationFrameStats: dispatches vtable `+0x100` of the client at [`x29`+0... | C |
| `0x7004d9c410` | `SurfaceComposerClient`::getAnimationFrameStats: dispatches vtable `+0x108` of the client at `[x29+0x18]` | C |
| `0x7004d9c46c` | `nn::os::UnlockMutex:` 4-byte tail-call thunk to `f_7004d99bd0` | C |
| `0x7004d9c470` | installs the vtable from `[x8+0xa0]+0x10`, runs `VectorImpl`::finish_vector, then tail-calls `SortedVe`... | I |
| `0x7004d9c4a4` | deleting form of the `+0xa0` thunk: vtable install, finish_vector, `SortedVectorImpl` dtor, then tail... | I |
| `0x7004d9c4e0` | fills `x2` `0x58`-byte elements: constructs a Region at `x20+0x58` and zeroes the halfword at `x20+0x30` | I |
| `0x7004d9c570` | tears down `x2` elements of an `0x88`-stride array: Region::~Region and `RefBase`::decStrong once per e... | I |
| `0x7004d9c5f0` | copy-constructs `x3` elements from `x2` into `x1`, with Region::Region and an incStrong per element | I |
| `0x7004d9c6c0` | copy-constructs `x3` elements, reading source fields at `x2+0x10` and `x2+0x58`, with Region::Region an... | I |
| `0x7004d9c790` | tail-call thunk to `f_7004d93b60`, 16 bytes, no other work | I |
| `0x7004d9c7a0` | tail-call thunk to `f_7004d93c90`, 16 bytes, no other work | I |
| `0x7004d9c7b0` | compares the two 64-bit pairs at `x1` and `x2` and returns -1, 0 or 1 through a ccmp chain | I |
| `0x7004d9c7f0` | installs the vtable from `[x8+0xa8]+0x10`, runs finish_vector, then tail `SortedVectorImpl`::~`SortedV`... | I |
| `0x7004d9c824` | deleting form of the `+0xa8` thunk: vtable install, finish_vector, `SortedVectorImpl` dtor, tail `NvOs`... | I |
| `0x7004d9c860` | zeroes the eight 8-byte fields of each of `x2` entries, stepping the store pointer by `0x48` | I |
| `0x7004d9c8a0` | destroys `x2` entries at `x1+0x10` stepping `0x48`, releasing each one with `RefBase`::decStrong | I |
| `0x7004d9c920` | copy-constructs `x3` `0x48`-byte entries from `x2` into `x1`, taking a reference per element with incStrong | I |
| `0x7004d9c9d0` | copy-constructs `x3` entries from `x2+0x18` into `x1+0x10`, taking references with incStrong | I |
| `0x7004d9ca80` | copies `x3` elements of a `0x48`-stride array, taking and releasing each reference with incStrong and... | I |
| `0x7004d9cb90` | copies up to `x3` `0x48`-byte elements into a zero-initialised target, incStrong/decStrong per element | I |
| `0x7004d9cc90` | returns the sign of the difference between the 64-bit fields at `+0x8` of `x2` and `x1` | I |
| `0x7004d9ccb0` | locks the mutex at `x19+0x10`, releases and clears the object pointer at `x19`, then unlocks | I |
| `0x7004d9cd1c` | destructor thunk: adds `0x10` to `x0` and tail-calls `RefBase`::~`RefBase` | I |
| `0x7004d9cd24` | destructor: runs `RefBase`::~`RefBase` on `x0+0x10` then tail-calls `HeapObject`::operator delete | I |
| `0x7004d9cd4c` | virtual-base destructor: adds the vtable offset from `[x0]-0x18` and tail-calls `RefBase`::~`RefBase` | I |
| `0x7004d9cd60` | virtual-base deleting destructor: resolves `[x0]-0x18`, destructs `RefBase`, then tail `HeapObject`::op... | I |
| `0x7004d9cd90` | `__android_log_write`: formats the message at `x2+0xa1c` into a `0x400`-byte buffer with snprintf and l... | C |
| `0x7004d9ce00` | `__android_log_print`: formats with snprintf/vsnprintf into a `0x400`-byte stack buffer and logs the... | C |
| `0x7004d9cee0` | `__android_log_assert`: formats and logs an assertion failure, with a generic fallback text | C |
| `0x7004d9d000` | sync_wait: locks the nnos mutex at `x0+0xb00`, waits on the fence handle with `NvRmFenceWait`/`NvOsGet`... | C |
| `0x7004d9d220` | sync_get_nvrm_mapping: under the nnos mutex at `+0xb00` reads the mapping fields at `+0xcd0` and retu... | C |
| `0x7004d9d2b0` | sync_merge: under the nnos mutex combines two fence handles into a new merged sync object | C |
| `0x7004d9d680` | sync_fence_info stub: returns 0 without touching memory, 2 trap sites | C |
| `0x7004d9d690` | empty function, 8 lines: only 3 unreachable trap sites, no operations | I |
| `0x7004d9d6a0` | sync_pt_info stub: returns 0 without other work, 2 trap sites | C |
| `0x7004d9d6b0` | sync_close: under the nnos mutex at `+0xb00` clears the handle slot at `+0xcd0` and unlocks | C |
| `0x7004d9d7a0` | forwards to sync_merge after moving `x0` into `x1` | C |
| `0x7004d9d7b0` | sync_create_nvrm_mapping: rejects null arguments, then allocates and fills a mapping under the nn... | C |
| `0x7004d9d9f0` | sync_print: under the nnos mutex formats the fence state with snprintf, using the text "`none`" w... | C |
| `0x7004d9db10` | sync_usage: under the nnos mutex copies the state word at `+0x84` and a second counter to the out p... | C |
| `0x7004d9db64` | `DisplayEDID`::`DisplayEDID`: zeroes the data pointer at `+0x0` and the size at `+0x8` | C |
| `0x7004d9db6c` | `DisplayEDID`::~`DisplayEDID`: frees the data pointer with `NvOsFree` and zeroes the pair | C |
| `0x7004d9db94` | `DisplayEDID`::clear: frees the current buffer and zeroes pointer and size, same body as the destru... | C |
| `0x7004d9dbbc` | `DisplayEDID`::setData: frees the old buffer, then allocates `x19` bytes with `NvOsAlloc` and memcpy's... | C |
| `0x7004d9dc28` | `DisplayEDID`::getData: returns the pointer at `+0x0` | C |
| `0x7004d9dc30` | `DisplayEDID`::getSize: returns the size at `+0x8` | C |
| `0x7004d9dc38` | reference-counted Fence holder destructor: atomic dec, and at zero Fence::~Fence plus operator de... | I |
| `0x7004d9dc80` | Fence::Fence: writes 0 to the status at `+0x0` and the value carried in `x8` to `+0x4` | C |
| `0x7004d9dc90` | Fence::Fence(fd): writes 0 to the status at `+0x0` and the descriptor `x1` to `+0x4` | C |
| `0x7004d9dc9c` | Fence::~Fence: closes the sync handle at `+0x4` when it is not negative | C |
| `0x7004d9dcac` | Fence::wait: passes the handle at `+0x4` to sync_wait, or returns 0 for an invalid handle | C |
| `0x7004d9dcc0` | Fence::waitForever: retries sync_wait with a 3000 ms timeout until the fence signals | C |
| `0x7004d9dd14` | Fence::merge: sync_merge's two handles and wraps the result in a newly allocated Fence with an ex... | C |
| `0x7004d9ddc8` | Fence::dup: duplicates the handle at `+0x4` through sync_dup, returning 0 for an invalid handle | C |
| `0x7004d9dde0` | Fence::getSignalTime: queries sync_fence_info, picks the pt with status 1 and reads its timestamp... | C |
| `0x7004d9dea4` | Fence::getFlattenedSize: returns the constant `0x24` bytes | C |
| `0x7004d9deac` | Fence::getFdCount: returns 0, the fence carries no file descriptors | C |
| `0x7004d9deb4` | Fence::flatten: checks the `0x24`-byte buffer, asks sync_get_nvrm_mapping for the mapping and write... | C |
| `0x7004d9df90` | Fence::unflatten: validates the `0x24`-byte size and rebuilds the handle with sync_create_nvrm_mapping | C |
| `0x7004d9e060` | vtable slot 29: allocates an 8-byte Fence, stores the handle in it, adds a reference and tail-cal... | I |
| `0x7004d9e0c0` | vtable slot 30: initialises `nn::os` mutexes, builds a `SortedVectorImpl` and tail-calls `f_7004c005c0` | I |
| `0x7004d9e180` | vtable slot 31: initialises the mutex at `[x19+0x2d0]` and tail-calls `f_7004c005c0` with `x2+0x2b8` | I |
| `0x7004d9e1c4` | `FrameStats`::isFixedSize: returns 0, the flattened form is variable-size | C |
| `0x7004d9e1cc` | `FrameStats`::getFlattenedSize: returns 8 + `0x18` times the entry count at `+0x18` | C |
| `0x7004d9e1e0` | `FrameStats`::flatten: rejects a short buffer and memcpy's the frame-stat entries after the 8-byte... | C |
| `0x7004d9e284` | `FrameStats`::unflatten: resizes the vector from the stored count and memcpy's the entries back in | C |
| `0x7004d9e35c` | `GraphicBuffer`::`GraphicBuffer`: zeroes the object, writes the packed handle word at `+0x10` and regis... | C |
| `0x7004d9e45c` | `GraphicBuffer`::`GraphicBuffer`: the wide parameterised ctor, saving width from `x2` and filling handl... | C |
| `0x7004d9e618` | `GraphicBuffer`::initSize: under the allocator lock allocates the buffer for (`x2`,`x3`,format `x4`) with... | C |
| `0x7004d9e6f4` | `GraphicBuffer`::`GraphicBuffer`: wraps an existing native handle passed in `x2`, zeroing and registeri... | C |
| `0x7004d9e828` | `GraphicBuffer`::`GraphicBuffer`: memsets the object, stores width at `+0xc0` and the pointer at `+0xd0`,... | C |
| `0x7004d9e96c` | `GraphicBuffer`::~`GraphicBuffer`: frees the handle via `GraphicBuffer`::free_handle when `+0x70` is set,... | C |
| `0x7004d9e9bc` | `GraphicBuffer`::free_handle: unregisters the buffer, closes and deletes the native handle and free... | C |
| `0x7004d9ea90` | deleting destructor: calls `GraphicBuffer`::~`GraphicBuffer` then tail-calls `HeapObject`::operator delete | C |
| `0x7004d9eab4` | `GraphicBuffer`::initCheck: returns the status word at `+0xc8` | C |
| `0x7004d9eabc` | forwards to `GraphicBufferAllocator`::dumpToSystemLog | C |
| `0x7004d9eac0` | `GraphicBuffer`::getNativeBuffer: returns the address of the embedded native buffer at `+0x10` | C |
| `0x7004d9eac8` | `GraphicBuffer`::reallocate: when the usage byte at `+0xb8` is 2, frees and re-allocates the buffer t... | C |
| `0x7004d9ec58` | `GraphicBuffer`::lock: forwards the handle at `+0x70`, the usage at `+0x48` and the rect to `GraphicBuff`... | C |
| `0x7004d9ec98` | `GraphicBuffer`::lock(rect): bounds-checks the rect against the buffer size at `+0x48` then tail-call... | C |
| `0x7004d9ecec` | `GraphicBuffer`::lockYCbCr: forwards handle, usage and rect to `GraphicBufferMapper`::lockYCbCr | C |
| `0x7004d9ed2c` | `GraphicBuffer`::lockYCbCr(rect): bounds-checks the rect then tail-calls the mapper's lockYCbCr | C |
| `0x7004d9ed80` | `GraphicBuffer`::unlock: tail-calls `GraphicBufferMapper`::unlock with the handle at `+0x70` and the fi... | C |
| `0x7004d9ed90` | `GraphicBuffer`::lockAsync: forwards handle, usage, rect and the fence in `x3` to `GraphicBufferMapper`... | C |
| `0x7004d9edd4` | `GraphicBuffer`::lockAsync(rect): bounds-checks the rect then tail-calls the mapper's lockAsync | C |
| `0x7004d9ee2c` | `GraphicBuffer`::lockAsyncYCbCr: forwards handle, usage, rect and fence to `GraphicBufferMapper`::loc... | C |
| `0x7004d9ee70` | `GraphicBuffer`::lockAsyncYCbCr(rect): checks the rect bounds then tail-calls the mapper's lockAsyn... | C |
| `0x7004d9eec8` | `GraphicBuffer`::unlockAsync: tail-calls `GraphicBufferMapper`::unlockAsync with the handle and the +... | C |
| `0x7004d9eedc` | `GraphicBuffer`::getFlattenedSize: returns `0x28`, or `0x28` plus the handle's array count when a handl... | C |
| `0x7004d9eefc` | `GraphicBuffer`::getFdCount: returns the handle's fd count at `+0x4`, or 0 without a handle | C |
| `0x7004d9ef14` | `GraphicBuffer`::flatten: copies the `0x28`-byte header and the handle data into the caller's buffer... | C |
| `0x7004d9f084` | `GraphicBuffer`::unflatten: frees the old handle, recreates and re-registers it, memcpy'ing the fla... | C |
| `0x7004d9f268` | destructor: locks the mutex at `+0x2d0`, deletes the object behind `+0x2d8`, unlocks and returns | I |
| `0x7004d9f2ac` | destroys the `GraphicBufferAllocator` singleton: locks `+0x308`, destructs and deletes `[x20+0x310]`, u... | C |
| `0x7004d9f2fc` | incStrong thunk: passes `x0-0x10` (or 0 when `x0` is null) on to `RefBase`::incStrong | I |
| `0x7004d9f310` | decStrong thunk: passes `x0-0x10` (or 0 when `x0` is null) on to `RefBase`::decStrong | I |
| `0x7004d9f324` | 4-byte thunk that tail-calls `nn::os::FinalizeMutex` | C |
| `0x7004d9f328` | installs the vtable from `[x8+0x120]+0x10`, runs finish_vector, then tail `SortedVectorImpl`::~Sorted... | I |
| `0x7004d9f35c` | `GraphicBufferAllocator`::`GraphicBufferAllocator`: zeroes `+0x0` and dispatches a virtual init with "... | C |
| `0x7004d9f380` | `GraphicBufferAllocator`::~`GraphicBufferAllocator`: loads `[x0]` and tail-dispatches through its vtabl... | C |
| `0x7004d9f390` | `GraphicBufferAllocator`::dump: under the allocator lock appends the buffer table and totals to a S... | C |
| `0x7004d9f540` | `GraphicBufferAllocator`::dumpToSystemLog: builds a String8 of the allocator dump under the mutex a... | C |
| `0x7004d9f5d4` | `GraphicBufferAllocator`::alloc: validates the size, computes bytes with android::bytesPerPixel and... | C |
| `0x7004d9f6bc` | `GraphicBufferAllocator`::free: looks the entry up, removes it from the sorted vector under the loc... | C |
| `0x7004d9f74c` | same `+0x120` vtable-install thunk as `0x7004d9f328`: finish_vector then tail `SortedVectorImpl`::~Sort... | I |
| `0x7004d9f780` | deleting form of the `+0x120` thunk: vtable install, finish_vector, `SortedVectorImpl` dtor, tail `NvO`... | I |
| `0x7004d9f7bc` | empty function, 5 lines: no operations at all | I |
| `0x7004d9f7c0` | unreachable trap stub, 8 lines: three `rt_udf` sites and no operations | I |
| `0x7004d9f7d0` | copies `x3` elements of a `0x50`-byte struct from `x2` to `x1`, qwords at `+0x0` through `+0x30` | I |
| `0x7004d9f860` | copies `x3` `0x50`-byte elements from `x2` to `x1`, reading the source words starting at `x2+0x8` | I |
| `0x7004d9f8f0` | copies `x3` `0x50`-byte elements from `x2` into `x1`, walking the destination backwards from the end | I |
| `0x7004d9f990` | copies `x3` `0x50`-byte elements from `x2` to `x1`, the same block copy as `0x7004d9f7d0` | I |
| `0x7004d9fa18` | compares the 64-bit words at `x2` and `x1` and returns -1, 0 or 1 | I |
| `0x7004d9fa38` | `GraphicBufferMapper`::`GraphicBufferMapper`: stores the mapper singleton from `[x8+0x318]` into `+0x0` | C |
| `0x7004d9fa48` | `GraphicBufferMapper`::registerBuffer: dispatches the mapper's slot at `+0xf8` and returns strerror t... | C |
| `0x7004d9fa90` | `GraphicBufferMapper`::unregisterBuffer: dispatches the mapper's slot at `+0x100`, strerror on failure | C |
| `0x7004d9fad8` | `GraphicBufferMapper`::lock: derives width and height from the rect in `x3` and dispatches the slot a... | C |
| `0x7004d9fb38` | `GraphicBufferMapper`::lockYCbCr: dispatches the slot at `+0x120` with the rect's width and height | C |
| `0x7004d9fbb0` | `GraphicBufferMapper`::unlock: dispatches the mapper's slot at `+0x110`, strerror on failure | C |
| `0x7004d9fbf8` | `GraphicBufferMapper`::lockAsync: checks the api version at `+0x4`, waits with sync_wait and closes t... | C |
| `0x7004d9fcc0` | `GraphicBufferMapper`::lockAsyncYCbCr: version check plus sync_wait/sync_close around the async loc... | C |
| `0x7004d9fdb0` | `GraphicBufferMapper`::unlockAsync: dispatches the slot at `+0x130` unless the api version is 3 | C |
| `0x7004d9fe18` | `GraphicBufferMapper`::copyBuffer: dispatches the slot at `+0x140` only when the api version is at le... | C |
| `0x7004d9fe88` | `GraphicBufferMapper`::apiVersion: returns the 16-bit version at `[x0]+0x4` | C |
| `0x7004d9fea0` | android::bytesPerPixel: looks the pixel format up in a 12-entry table indexed by format-1 | C |
| `0x7004d9fec4` | Rect::makeInvalid: writes the invalid rect pair into the two 64-bit fields at `x0` | C |
| `0x7004d9fed0` | Rect::operator: field-by-field comparison of the rects at `x0` and `x1`, returning 1 when `x0` sorts first | C |
| `0x7004d9ff44` | Rect::offsetTo: moves the rect's top-left to (`x1`,`x2`) keeping width and height | C |
| `0x7004d9ff68` | Rect::offsetBy: adds (`x1`,`x2`) to both corners of the rect | C |
| `0x7004d9ff8c` | Rect::operator+: returns the rect translated by the other rect's top-left corner | C |
| `0x7004d9ffb4` | Rect::operator-: returns the rect shifted by the other rect's top-left corner | C |
| `0x7004d9ffdc` | Rect::intersect: writes the overlap of `x0` and `x1` to `x2` and returns 0 when the rects do not overlap | C |
| `0x7004da0024` | Rect::transform: rewrites the rect corners for the orientation flag `x1` against the `x2`/`x3` bounds | C |
| `0x7004da0090` | Rect::reduce: clips `x0` to `x1` and returns the packed clipped rect plus two range flags | C |
| `0x7004da014c` | Region::Region: builds the rect vector (`VectorImpl` `0x10`/0x7) and adds one rect | C |
| `0x7004da019c` | Region::Region: copy-constructs the rect vector from another region's `VectorImpl` | C |
| `0x7004da01cc` | Region::Region: constructs the vector and tail-adds the rect passed in `x1` | C |
| `0x7004da0210` | Region::~Region: installs the vtable from `[x8+0x128]+0x10`, finish_vector, then tail `VectorImpl`::~... | C |
| `0x7004da0244` | destroys a Region rect vector: installs the `+0x128` vtable, finish_vector and tail `VectorImpl`::~Ve... | I |
| `0x7004da0278` | Region::createTJunctionFreeRegion: rebuilds the region splitting T junctions through the local he... | C |
| `0x7004da0390` | called only by Region::createTJunctionFreeRegion: clears the output rect list and re-adds the spl... | I |
| `0x7004da0694` | Region::begin: returns the first rect pointer at `+0x8` | C |
| `0x7004da069c` | Region::end: returns the pointer one rect past the end of the list | C |
| `0x7004da06b0` | Region::operator=: assigns the rect vector through `VectorImpl`::operator= | C |
| `0x7004da06d4` | Region::makeBoundsSelf: with two or more rects, clears the list and re-adds the bounding rect | C |
| `0x7004da0730` | Region::contains: scans the rects and returns 1 when the rect in `x1` is fully inside | C |
| `0x7004da07a0` | Region::contains: scans the rects and returns 1 when the point in `x1` lies inside one of them | C |
| `0x7004da080c` | Region::clear: clears the rect vector and adds the empty (zero) rect | C |
| `0x7004da0844` | Region::set: clears the vector and tail-adds the rect in `x1` | C |
| `0x7004da0870` | Region::set: clears the vector and adds the rect built from the `x1`/`x2` corner | C |
| `0x7004da08bc` | Region::isTriviallyEqual: returns 1 when the two regions' begin pointers at `+0x8` match | C |
| `0x7004da08d0` | Region::addRectUnchecked: inserts the rect built on the stack at index count-1 with `VectorImpl`::i... | C |
| `0x7004da0904` | Region::orSelf: builds the union (op 0x7) of the two regions into a temporary Region and destroys it | C |
| `0x7004da0960` | Region::operationSelf: runs boolean_operation with the caller's op from `x2` into a temporary Region | C |
| `0x7004da09c8` | Region::xorSelf: boolean_operation with op 0x3 into a temporary Region | C |
| `0x7004da0a24` | Region::andSelf: boolean_operation with op 0x4 into a temporary Region | C |
| `0x7004da0a80` | Region::subtractSelf: boolean_operation with op 0x1 into a temporary Region | C |
| `0x7004da0adc` | forwards to Region::boolean_operation with `x4` and `x5` zeroed, 12 bytes | C |
| `0x7004da0ae8` | Region::orSelf: union (op 0x7) through the second boolean_operation implementation | C |
| `0x7004da0b44` | Region::operationSelf: forwards the caller's op from `x2` to the second boolean_operation implement... | C |
| `0x7004da0bac` | Region::xorSelf: XOR (op 0x3) through the second boolean_operation implementation | C |
| `0x7004da0c08` | Region::andSelf: AND (op 0x4) through the second boolean_operation implementation | C |
| `0x7004da0c64` | Region::subtractSelf: difference (op 0x1) through the second boolean_operation implementation | C |
| `0x7004da0cc0` | forwards to the second Region::boolean_operation with `x4` and `x5` zeroed | C |
| `0x7004da0cd0` | Region::translateSelf: applies Rect::offsetBy (`x1`,`x2`) to every rect of the region in place | C |
| `0x7004da0d60` | Region::translate: offsets each rect by (`x1`,`x2`) into the destination region | C |
| `0x7004da0ddc` | Region::merge: builds the union (op 0x7) of two regions | C |
| `0x7004da0e28` | Region::operation: boolean_operation with the caller's op from `x2` | C |
| `0x7004da0e78` | Region::mergeExclusive: XOR (op 0x3) of two regions | C |
| `0x7004da0ec4` | Region::intersect: AND (op 0x4) of two regions | C |
| `0x7004da0f10` | Region::subtract: difference (op 0x1) of two regions | C |
| `0x7004da0f5c` | Region::merge: union (op 0x7) through the second boolean_operation implementation | C |
| `0x7004da0fa8` | Region::operation: the caller's op from `x2` through the second boolean_operation implementation | C |
| `0x7004da0ff8` | Region::mergeExclusive: XOR (op 0x3) through the second boolean_operation implementation | C |
| `0x7004da1044` | Region::intersect: AND (op 0x4) through the second boolean_operation implementation | C |
| `0x7004da1090` | Region::subtract: difference (op 0x1) through the second boolean_operation implementation | C |
| `0x7004da10e0` | Region::translate: copies the other region then offsets every rect by (`x1`,`x2`) | C |
| `0x7004da1180` | Region::translate: copies the rect vector with `VectorImpl`::operator= then offsets each rect by (x... | C |
| `0x7004da1200` | Region::orSelf: union (op 0x7) with the offsets taken from `x2` and `x3` | C |
| `0x7004da126c` | Region::operationSelf: op from `x4` with the offsets in `x2`/`x3`, into a temporary Region | C |
| `0x7004da12e4` | Region::xorSelf: XOR (op 0x3) with the offsets taken from `x2` and `x3` | C |
| `0x7004da1350` | Region::andSelf: AND (op 0x4) with the offsets taken from `x2` and `x3` | C |
| `0x7004da13bc` | Region::subtractSelf: difference (op 0x1) with the offsets taken from `x2` and `x3` | C |
| `0x7004da1428` | Region::boolean_operation: the general merge that walks both rect lists and fills the result Region | C |
| `0x7004da15a0` | Region::merge(offsets): union op 0x7 with dx/dy passed in `x2`/`x3` | C |
| `0x7004da15fc` | Region::operation(offsets): the caller's op from `x4` with dx/dy in `x2`/`x3` | C |
| `0x7004da165c` | Region::mergeExclusive(offsets): XOR op 0x3 with dx/dy in `x2`/`x3` | C |
| `0x7004da16b8` | Region::intersect(offsets): AND op 0x4 with dx/dy in `x2`/`x3` | C |
| `0x7004da1714` | Region::subtract(offsets): difference op 0x1 with dx/dy in `x2`/`x3` | C |
| `0x7004da1770` | Region::validate: scans the rect list and checks each rect is well-formed and ordered with Rect::... | C |
| `0x7004da199c` | empty function, 5 lines: no operations at all, the dump body is compiled out | I |
| `0x7004da19a0` | Region::getArray: returns the rect array at `+0x8` and writes the element count to *`x1` when `x1` is n... | C |
| `0x7004da19d0` | 1208-byte helper called by both Region::boolean_operation copies to build the merged rect list | I |
| `0x7004da1e88` | destructor for the boolean-operation scratch Region: frees the list at `+0x40`, finish_vector and V... | I |
| `0x7004da1f28` | Region::boolean_operation: fast path when the second operand is one non-empty rect, else the gene... | C |
| `0x7004da2090` | Region::getFlattenedSize: returns the rect count at `+0x10` times `0x10` | C |
| `0x7004da209c` | Region::flatten: memcpy's the rect array into the caller's buffer and returns 0 | C |
| `0x7004da20dc` | Region::unflatten: rebuilds a Region from a flattened buffer, validating it and re-inserting its... | C |
| `0x7004da21a0` | Region::getSharedBuffer: stores the rect count in *`x1` and returns the shared buffer through Share... | C |
| `0x7004da21f0` | Region::dump: writes "`Region %s (this=%p, count=%ld)`" and each rect as "`[%3d, %3d, %3d, %3d]`"... | C |
| `0x7004da229c` | compares the rect at `x20+0x4` with the rect run at `x0+0x40` and appends the survivors to a `VectorIm`... | I |
| `0x7004da2338` | finishes a rect `VectorImpl` (add, finish_vector, ~`VectorImpl`) and frees the object with `NvOsFree` | I |
| `0x7004da23f0` | rect-set helper called by Region::boolean_operation: rebuilds the run at `x0+0x20`..`0x40`, appends i... | I |
| `0x7004da2510` | releases a `VectorImpl` (finish_vector, ~`VectorImpl`) and frees the object with `NvOsFree`; vtable tak... | I |
| `0x7004da254c` | empty function, 5 lines: prologue and return only; nothing is executed in the body | I |
| `0x7004da2550` | empty function, 5 lines: prologue and return only, span 4 bytes with no operations | I |
| `0x7004da2554` | forwards to memcpy with the byte count converted to 16-byte units in `x2` | C |
| `0x7004da2570` | copies `x3` 32-byte blocks from `x2` to `x1`, splitting an odd remainder into two 16-byte stores | I |
| `0x7004da25c0` | forwards to memmove with the count rounded down to whole 16-byte units in `x2` | C |
| `0x7004da25d4` | forwards to memmove with `x2` set to the count in 16-byte units; body carries 2 trap sites | C |
| `0x7004da25f0` | forwards to `NvOsFree`, freeing the object passed in `x0` | C |
| `0x7004da2600` | empty function, 5 lines: prologue and return only (android::report_sysprop_change is a no-op here) | C |
| `0x7004da2604` | `NativeHandle`::create: allocates a `0x20`-byte `NativeHandle` with `HeapObject`::operator new, construct... | C |
| `0x7004da266c` | `NativeHandle`::`NativeHandle`: stores the vtable, zeroes `+0x8`, saves the handle at `+0x10` and the own... | C |
| `0x7004da268c` | `NativeHandle`::~`NativeHandle`: reinstalls the vtable and, when `+0x18` is set, closes and deletes the... | C |
| `0x7004da26d0` | `NativeHandle` deleting destructor: runs `NativeHandle`::~`NativeHandle` then frees the object with Hea... | C |
| `0x7004da26f4` | `RefBase`::incStrong: bumps the weak count at `[x0+0x8]+0x4` and the strong count, registering the re... | C |
| `0x7004da2750` | forwards to android_atomic_inc on the weak count at `x0+0x4` | C |
| `0x7004da2758` | `RefBase`::decStrong: decrements the strong count and, at zero, runs the last-strong-ref hook and f... | C |
| `0x7004da2838` | weakref_type::decWeak: decrements the weak count at `+0x4` and, at zero, checks the flags and frees... | C |
| `0x7004da28c8` | `RefBase`::forceIncStrong: bumps weak and strong counts, registering the ref base when the strong c... | C |
| `0x7004da2928` | `RefBase`::getStrongCount: returns the strong count held in the ref base at `+0x8` | C |
| `0x7004da2934` | weakref_type::refBase: returns the `RefBase` pointer stored at `+0x8` of the weakref object | C |
| `0x7004da2940` | weakref_type::attemptIncStrong: CAS loop upgrading a weak reference to strong, retrying while the... | C |
| `0x7004da2b80` | weakref_type::attemptIncWeak: retries a CAS to raise the weak count at `+0x4` by one, returning fal... | C |
| `0x7004da2bc4` | weakref_type::getWeakCount: returns `LD32[x0+0x4]`, the weak reference count | C |
| `0x7004da2bcc` | empty function, 5 lines: prologue and return only; weakref_type::printRefs has no body here | C |
| `0x7004da2bd0` | empty function, 5 lines: prologue and return only; weakref_type::trackMe does nothing | C |
| `0x7004da2bd4` | `RefBase`::createWeak: increments the weak count at `[x0+0x8]+0x4` and returns the ref base pointer | C |
| `0x7004da2c00` | `RefBase`::getWeakRefs: returns the weakref pointer held at `+0x8` | C |
| `0x7004da2c08` | `RefBase`::`RefBase`: installs the vtable from `+0x140`, allocates the `0x18`-byte ref base with `NvOsAllo`... | C |
| `0x7004da2c54` | `RefBase`::~`RefBase`: clears `+0x8` and frees the ref base with `NvOsFree` when its count has reached zero | C |
| `0x7004da2cbc` | `RefBase` deleting destructor: calls `RefBase`::~`RefBase` then frees the object with `NvOsFree` | C |
| `0x7004da2ce0` | forwards to `NvOsFree` (tail call, 5 lines) | C |
| `0x7004da2ce4` | `RefBase`::extendObjectLifetime: ORs `x1` into the lifetime flags at `[x0+0x8]+0x10` with android_atomi... | C |
| `0x7004da2cf8` | empty function, 5 lines: prologue and return only; the `RefBase`::onFirstRef hook is not overridden... | C |
| `0x7004da2cfc` | empty function, 5 lines: prologue and return only; `RefBase`::onLastStrongRef does nothing | C |
| `0x7004da2d00` | `RefBase`::onIncStrongAttempted: returns `x1` & 0x1, allowing the strong count to be revived | C |
| `0x7004da2d08` | empty function, 5 lines: prologue and return only; `RefBase`::onLastWeakRef does nothing | C |
| `0x7004da2d0c` | empty function, 5 lines: prologue and return only; `RefBase`::renameRefs is a no-op | C |
| `0x7004da2d10` | empty function, 5 lines: prologue and return only; `RefBase`::renameRefId is a no-op | C |
| `0x7004da2d14` | empty function, 5 lines: prologue and return only; the second `RefBase`::renameRefId overload, also... | C |
| `0x7004da2d18` | forwards to `NvOsAlloc` (tail call, 5 lines) | C |
| `0x7004da2d1c` | `SharedBuffer`::alloc: allocates size`+0x18` bytes with `NvOsAlloc` in a retry loop, asserting on size... | C |
| `0x7004da2d84` | `SharedBuffer`::dealloc: frees the buffer payload with `NvOsFree` and returns `NULL` | C |
| `0x7004da2dac` | `SharedBuffer`::edit: returns the buffer when uniquely owned, else allocates a copy, memcpy's the p... | C |
| `0x7004da2e88` | `SharedBuffer`::release: decrements the reference count and frees the buffer with `NvOsFree` when it... | C |
| `0x7004da2ed8` | `SharedBuffer`::editResize: resizes the unique buffer to the new size with `NvOsRealloc`, or copies i... | C |
| `0x7004da3020` | `SharedBuffer`::attemptEdit: returns `x0` only when the reference count at `+0x0` is 1, else `NULL` | C |
| `0x7004da3030` | `SharedBuffer`::reset: allocates a fresh size`+0x18` buffer with `NvOsAlloc`, drops the old reference a... | C |
| `0x7004da30d8` | forwards to android_atomic_inc (tail call, 5 lines) | C |
| `0x7004da30dc` | tears down the process-wide string globals: android::terminate_string16 then android::terminate_s... | C |
| `0x7004da30f0` | vtable slot 32: initialises the string8/string16 globals then tail-calls `f_7004c005c0` with the +0... | C |
| `0x7004da3120` | android::initialize_string16: allocates a 2-unit `SharedBuffer` and stores it in the String16 globa... | C |
| `0x7004da3150` | android::terminate_string16: releases the global String16 buffer at `+0x168` and zeroes the pointer | C |
| `0x7004da318c` | String16 copy constructor: acquires the `SharedBuffer` at the source's `+0x168` and copies its data p... | C |
| `0x7004da31c0` | String16 default constructor: allocates a 2-unit `SharedBuffer` and stores an empty string in it | C |
| `0x7004da31f0` | String16 constructor from a `SharedBuffer`: takes the payload pointer at `x1+0x0` and acquires it | C |
| `0x7004da3208` | String16 constructor from a char16_t source: acquires the source buffer and copies it with String... | C |
| `0x7004da3268` | String16::setTo: acquires, resizes and memmoves the source units into this string; carries a "... | C |
| `0x7004da33bc` | String16 constructor from a char16_t*: measures it, allocates 2*len+2 bytes and copies the units | C |
| `0x7004da343c` | String16 constructor from char16_t* plus length: allocates 2*len+2 bytes and memcpy's the units | C |
| `0x7004da34d0` | String16 constructor from a String8: passes its data and length to the UTF-8 conversion helper f_... | C |
| `0x7004da3520` | converts a UTF-8 string into a new String16 buffer: measures it, allocates the units, fills them... | I |
| `0x7004da35a4` | String16 constructor from a char*: strlen then the UTF-8 conversion of `f_7004da3520` | C |
| `0x7004da3604` | String16 constructor from char* plus length: forwards both to the UTF-8 conversion helper | C |
| `0x7004da3638` | String16 destructor: releases the `SharedBuffer` behind `x0+0x0` (payload pointer minus `0x18`) | C |
| `0x7004da3650` | String16::setTo(String16): acquires the source's buffer, releases the old one and stores the pointer | C |
| `0x7004da36a4` | String16::setTo(char16_t*, size_t): editResize's the buffer and memmove's the new units in | C |
| `0x7004da3750` | String16::setTo(const char16_t*): measures with `f_7004da6990` then editResize's and memmove's the... | C |
| `0x7004da3804` | String16::append(String16): grows the buffer with editResize and memcpy's the other string's unit... | C |
| `0x7004da3920` | String16::append(char16_t*, size_t): editResize's and copies the given units onto the end with me... | C |
| `0x7004da3a24` | String16::insert(pos, const String16&): measures the source with `f_7004da6990` then tail-calls Str... | C |
| `0x7004da3ab0` | String16::insert(pos, char16_t*, size_t): editResize, memmove the tail and memcpy the new units in | C |
| `0x7004da3c10` | String16::findFirst: scans the units for the char16 value in `x1` and returns its index, or -1 | C |
| `0x7004da3c70` | String16::findLast: walks the units from the end to find the last occurrence of the value in `x1` | C |
| `0x7004da3cc4` | String16::startsWith(const char16_t*): compares the prefix with strzcmp16 and returns a bool | C |
| `0x7004da3d34` | String16::startsWith(const String16&): measures both sides then compares the units with `f_7004da6940` | C |
| `0x7004da3da8` | String16::makeLower: takes `SharedBuffer`::edit and lowercases every unit in place with tolower | C |
| `0x7004da3e64` | String16::replaceAll: edits the buffer and substitutes every occurrence of one string with anothe... | C |
| `0x7004da3f08` | String16::remove: releases/acquires the buffer, editResize's and memmove's to cut out a run of units | C |
| `0x7004da4040` | android::initialize_string8: sets the global empty-string length and allocates the 1-byte buffer... | C |
| `0x7004da4090` | android::terminate_string8: releases the global String8 buffer at `+0x178` and zeroes the pointer | C |
| `0x7004da40cc` | String8 copy constructor: acquires the shared byte buffer at `+0x178` and copies its data pointer | C |
| `0x7004da4100` | String8 default constructor: allocates a 1-byte `SharedBuffer` and stores an empty string | C |
| `0x7004da4130` | String8 constructor from a `SharedBuffer`: takes the payload pointer at `x1+0x0` and acquires it | C |
| `0x7004da4148` | String8 constructor from const char*: strlen, allocate len+1 bytes and memcpy the characters | C |
| `0x7004da4204` | String8 constructor from char* plus length: allocate len+1 bytes and memcpy the characters | C |
| `0x7004da42c0` | String8 constructor from a String16: converts the UTF-16 units through `f_7004da4310` | C |
| `0x7004da4310` | converts a String16 into a new String8 buffer: measures the bytes, allocates, fills them and acqu... | I |
| `0x7004da4398` | String8 constructor from a char16_t*: measures with `f_7004da6990` then calls the UTF-16 to UTF-8 c... | C |
| `0x7004da43f8` | String8 constructor from char16_t* plus length: forwards both to the UTF-16 to UTF-8 converter | C |
| `0x7004da442c` | String8 constructor from a UTF-32 string: measures with `f_7004da6620` then converts through f_7004... | C |
| `0x7004da4490` | converts a UTF-32 string into a new String8 buffer: measures it, allocates the bytes and fills them | I |
| `0x7004da4518` | String8 constructor from char32_t* plus length: forwards both to the UTF-32 to UTF-8 converter | C |
| `0x7004da454c` | String8 destructor: releases the `SharedBuffer` behind `x0+0x0` (payload pointer minus `0x18`) | C |
| `0x7004da4564` | String8::format: vsnprintf's into a stack buffer then editResize's the `SharedBuffer` to fit the re... | C |
| `0x7004da4698` | String8::formatV: vsnprintf's a va_list into the String8 storage, resizing the buffer as needed | C |
| `0x7004da477c` | String8::appendFormatV: vsnprintf's the formatted text and appends it to the existing string | C |
| `0x7004da4870` | String8::clear: releases the current buffer, acquires the global empty String8 and stores it | C |
| `0x7004da48bc` | String8::setTo(String8): acquires the source buffer, releases the old one and stores the pointer | C |
| `0x7004da4910` | String8::setTo(const char*): strlen, allocate len+1 bytes, memcpy them and release the old buffer | C |
| `0x7004da49f0` | String8::setTo(const char*, size_t): allocates len+1 bytes, memcpy's them and swaps the buffer in | C |
| `0x7004da4ac0` | String8::setTo(const String16&): converts with `f_7004da4310` and swaps the converted buffer in | C |
| `0x7004da4b58` | String8::setTo(const char16_t*, size_t): converts with `f_7004da4490` and swaps the result in | C |
| `0x7004da4bf0` | String8::append(const String8&): editResize's the buffer and memcpy's the other string's bytes on... | C |
| `0x7004da4d08` | String8::real_append: editResize's the buffer and memcpy's `x2` bytes onto the end of `x1`'s string | C |
| `0x7004da4dac` | String8::append(const char*): strlen then tail-calls String8::append with the length | C |
| `0x7004da4e20` | String8::append(const char*, size_t): allocates or editResize's the buffer, releases the old and... | C |
| `0x7004da4fb8` | String8::appendFormat: vsnprintf's the varargs onto the end and editResize's the buffer to fit | C |
| `0x7004da50e8` | String8::lockBuffer: editResize's the buffer to `x1`+1 bytes so the caller can write into it | C |
| `0x7004da5128` | String8::unlockBuffer: strlen's the locked buffer and editResize's it back down to the real length | C |
| `0x7004da51a4` | String8::unlockBuffer(size_t): shrinks the buffer to the given length with editResize | C |
| `0x7004da5234` | String8::find: strstr's the needle `x1` inside the string, limited by the length in `x2` | C |
| `0x7004da52b0` | String8::removeAll: loops strstr to cut every occurrence out, editResize'ing and memcpy'ing the r... | C |
| `0x7004da5490` | String8::toLower: editResize's then tolower's every byte of the string in place | C |
| `0x7004da5580` | String8::toLower(from, len): lowercases only the given byte range of the string | C |
| `0x7004da56a0` | String8::toUpper: editResize's then toupper's every byte of the string in place | C |
| `0x7004da5790` | String8::toUpper(from, len): uppercases only the given byte range of the string | C |
| `0x7004da58a8` | String8::getUtf32Length: passes the data pointer and byte length to `f_7004da6d10` | C |
| `0x7004da58c4` | String8::getUtf32At: decodes the UTF-8 code point at a byte index with `f_7004da6640` | C |
| `0x7004da58e8` | String8::getUtf32: decodes the whole UTF-8 string into UTF-32 with `f_7004da6d80` | C |
| `0x7004da5908` | String8::setPathName(const char*): strlen then tail-calls the length form of setPathName | C |
| `0x7004da5964` | String8::setPathName(ptr, len): editResize's the buffer and memcpy's the path bytes in | C |
| `0x7004da5a68` | String8::getPathLeaf: strrchr's for '/' and returns a String8 of the last path component | C |
| `0x7004da5ab4` | String8::getPathDir: strrchr's for '/' and returns a String8 of the directory prefix | C |
| `0x7004da5b08` | String8::walkPath: splits the path at the first '/' with strchr and returns the leaf plus the rest | C |
| `0x7004da5c24` | String8::find_extension: strrchr's past the last '/' for '.' and returns the extension pointer | C |
| `0x7004da5c58` | String8::getPathExtension: strrchr's for '/' then '.' and returns a String8 of the extension | C |
| `0x7004da5ca8` | String8::getBasePath: finds the last '.' after the last '/' and returns a String8 of the part bef... | C |
| `0x7004da5d18` | String8::appendPath: joins the other path, adding a '/' when this string is empty or lacks a trai... | C |
| `0x7004da5e88` | unreachable trap stub: String8::convertToResPath is 6 lines with 1 `rt_udf` site and no operations | C |
| `0x7004da5e90` | android::uptimeMillis: calls systemTime(1) then a 64-bit multiply and shift to produce milliseconds | C |
| `0x7004da5ed0` | unreachable trap stub: androidGetTid is 9 lines with 2 `rt_udf` sites and no operations | C |
| `0x7004da5ee0` | unreachable trap stub: androidGetThreadId is 9 lines with 2 `rt_udf` sites and no operations | C |
| `0x7004da5ef0` | empty function, 5 lines: prologue and return only; androidSetThreadName does nothing | C |
| `0x7004da5ef4` | Thread::Thread: stores the vtable and task, then initialises the mutex at `+0x18` and the condition... | C |
| `0x7004da5f54` | Thread::~Thread: frees `+0x210`, decStrong's the task, then finalises the condition variable and th... | C |
| `0x7004da5fb4` | Thread::~Thread deleting-destructor trap stub: 5 lines, 1 `rt_udf` site, no operations | C |
| `0x7004da5fb8` | another Thread::~Thread variant, unreachable trap stub: 5 lines, 1 `rt_udf` site, no operations | C |
| `0x7004da5fbc` | third Thread::~Thread variant, unreachable trap stub: 5 lines, 1 `rt_udf` site, no operations | C |
| `0x7004da5fc0` | fourth Thread::~Thread variant, unreachable trap stub: 5 lines, 1 `rt_udf` site, no operations | C |
| `0x7004da5fc4` | Thread::run: locks the Thread mutex, allocates the thread state with `NvOsAllocAlign` and starts it... | C |
| `0x7004da6180` | Thread::`_threadLoop`: incStrong/decStrong around the loop body, locking the mutex and broadcasting... | C |
| `0x7004da6488` | Thread::requestExit: locks the mutex, sets the exit-pending byte at `+0x44` and unlocks | C |
| `0x7004da64bc` | Thread::readyToRun: returns 0, meaning no work is done before the thread body runs | C |
| `0x7004da64c4` | Thread::requestExitAndWait: calls the virtual requestExit at [vtable`+0x18`] then Thread::join | C |
| `0x7004da64f0` | Thread::join: locks the mutex, waits while `+0x45` is set, destroys the thread, frees its state and... | C |
| `0x7004da658c` | Thread::isRunning: locks the mutex, returns the running byte at `+0x45` and unlocks | C |
| `0x7004da65c4` | Thread::exitPending: locks the mutex, returns the exit-pending byte at `+0x44` and unlocks | C |
| `0x7004da6600` | systemTime: calls `NvOsGetTimeUS` and multiplies by `0x3e8` to return nanoseconds | C |
| `0x7004da6620` | counts UTF-32 code units at `x0` until the zero terminator and returns the count times four | I |
| `0x7004da6640` | decodes one UTF-8 code point at byte index `x2` and, when `x3` is non-`NULL`, stores the next index there | I |
| `0x7004da66f0` | measures the UTF-8 byte length of the `x1` UTF-32 code units at `x0`, returning 0 on a truncated tail | I |
| `0x7004da6780` | converts UTF-32 to UTF-8 into a bounded buffer, asserting "`dst_len < len`" and "... | C |
| `0x7004da6920` | strcmp16: walks two char16 strings until the units differ and returns the difference | C |
| `0x7004da6940` | compares `x2` char16 units of two strings, returning 0 when they are equal and the unit difference... | I |
| `0x7004da6970` | copies char16 units from `x1` to `x0` until the zero terminator, terminator included | I |
| `0x7004da6990` | returns the length of the char16 string in `x0` in code units, counting until the zero terminator | I |
| `0x7004da69b0` | strzcmp16: compares up to `x1` and `x3` units of two char16 ranges, stopping at either zero | C |
| `0x7004da6a20` | converts UTF-16 units to UTF-8 into a bounded buffer, asserting "`dst_len < len`" and "... | C |
| `0x7004da6c20` | measures the UTF-8 byte length of a UTF-16 string, counting surrogate pairs as four bytes | I |
| `0x7004da6d10` | counts the UTF-32 code points held in `x1` bytes of UTF-8 at `x8` | I |
| `0x7004da6d80` | decodes `x1` bytes of UTF-8 into the UTF-32 buffer `x2` and writes the terminating zero | I |
| `0x7004da6e30` | validates `x1` bytes at `x0` as UTF-8 and returns the count consumed, or ~0 when a sequence is truncated | I |
| `0x7004da6ec0` | converts UTF-8 to UTF-16, writing surrogate pairs as two units and advancing the output by four b... | I |
| `0x7004da6fd0` | converts `x1` bytes of UTF-8 to UTF-16 through `f_7004da6ec0` and writes the terminating zero | I |
| `0x7004da6ff0` | forwards to `NvOsAlloc`; the allocation helper used by `RefBase`::`RefBase` | C |
| `0x7004da7000` | forwards to `NvOsFree`; the free helper used by the `RefBase` destruction paths | C |
| `0x7004da7004` | `VectorImpl`::`VectorImpl`: installs the vtable from `+0xdd0` and zeroes count, storage, flags and item... | C |
| `0x7004da7024` | `VectorImpl` copy constructor: copies storage, flags and item size from `x1` and acquires the `SharedB`... | C |
| `0x7004da705c` | `SortedVectorImpl` destructor body: installs the vtable from `+0xdd0+0x10` into `x0+0x0` | C |
| `0x7004da7070` | `VectorImpl`::~`VectorImpl` trap stub: 5 lines, 1 `rt_udf` site, no operations emitted | C |
| `0x7004da7074` | `VectorImpl`::operator=: asserts equal item sizes and "... | C |
| `0x7004da7164` | `VectorImpl`::release_storage: releases the `SharedBuffer` at `+0x8` and deallocates it when the last r... | C |
| `0x7004da71cc` | `VectorImpl`::editArrayImpl: asserts "`editable == NULL`", allocates a private copy of the array an... | C |
| `0x7004da72fc` | `VectorImpl`::capacity: divides the buffer size at `[x0+0x8]-0x10` by the item size at `+0x28` | C |
| `0x7004da731c` | `VectorImpl`::insertVectorAt: `_grow`'s by the other vector's count and memcpy's its items into place | C |
| `0x7004da73e4` | `VectorImpl`::insertArrayAt: `_grow`'s by the item count at `x2` and memcpy's the array in at index `x1` | C |
| `0x7004da74b0` | `VectorImpl`::appendVector: `_grow`'s by the source's count and memcpy's its items onto the end | C |
| `0x7004da7554` | `VectorImpl`::`_grow`: checks "`new_size overflow`" and "`new_alloc_size overflow`", then reallocates... | C |
| `0x7004da788c` | `VectorImpl`::appendArray: `_grow`'s by `x2` items and memcpy's the array onto the end | C |
| `0x7004da7930` | `VectorImpl`::insertAt: `_grow`'s by one item at index `x1` and stores the item into the gap | C |
| `0x7004da79c4` | `VectorImpl`::insertAt array form: `_grow`'s by `x2` items at index `x1` and memcpy's them in | C |
| `0x7004da7aa0` | `VectorImpl`::sort: allocates a scratch copy with `NvOsAlloc`, editArrayImpl's and sorts through the... | C |
| `0x7004da7d10` | `VectorImpl`::sort, second comparator form: copies the array to a scratch buffer and sorts with the... | C |
| `0x7004da7f70` | `VectorImpl`::pop: drops the last item with `VectorImpl`::`_shrink` when the count is non-zero | C |
| `0x7004da7f88` | `VectorImpl`::removeItemsAt: returns untouched when `x1`+`x2` exceeds the count, else `_shrink`'s the run... | C |
| `0x7004da7fd0` | `VectorImpl`::push: `_grow`'s by one item and copies the item at `x1` into the new slot | C |
| `0x7004da8024` | `VectorImpl`::push, pointer form: `_grow`'s by one and stores the item through the indirect copy | C |
| `0x7004da80a0` | `VectorImpl`::add: `_grow`'s by one item at the end and copies the item at `x1` into the new slot | C |
| `0x7004da8108` | `VectorImpl`::add, at-index form: `_grow`'s by one at index `x19` and copies the item from `x20` | C |
| `0x7004da81b0` | `VectorImpl`::replaceAt: bounds-checks the index, editArrayImpl's the array and stores the single item | C |
| `0x7004da8270` | `VectorImpl`::replaceAt array form: bounds-checks `x1`+`x2`, then editArrayImpl's and memcpy's the new... | C |
| `0x7004da83b8` | `VectorImpl`::editItemLocation: returns the address of item `x1`, or `NULL` when `x1` is past the capacity | C |
| `0x7004da8418` | `VectorImpl`::`_shrink`: asserts "`!safe_sub(&new_size, mCount, amount)`", then reallocates and memcp... | C |
| `0x7004da8644` | `VectorImpl`::finish_vector: releases the `SharedBuffer` at `+0x8`, deallocating it, and clears the sto... | C |
| `0x7004da86a8` | `VectorImpl`::clear: tail-calls `_shrink` with the new size 0 and the count it reads from `x0+0x10` | C |
| `0x7004da86b4` | `VectorImpl`::itemLocation: returns base + index*itemSize, or 0 when the index is past the stored c... | C |
| `0x7004da86e0` | `VectorImpl`::setCapacity: allocates a new `SharedBuffer`, memcpy's the items across and releases the... | C |
| `0x7004da885c` | `VectorImpl`::resize: grows through `_grow` or shrinks through `_shrink` depending on the new size agai... | C |
| `0x7004da891c` | `VectorImpl`::itemSize: returns the item size stored at `x0+0x28` | C |
| `0x7004da8924` | `SortedVectorImpl` constructor: installs the vtable, zeroes the count pair at `+0x10`, stores the ite... | C |
| `0x7004da8944` | `SortedVectorImpl` copy constructor: copies the size, count and vtable from `x1` and acquires the sha... | C |
| `0x7004da89a4` | empty destructor stub, 4-byte body: one unreachable trap site, no operations of its own | I |
| `0x7004da89a8` | tail-forwards to `VectorImpl`::operator=; the whole body is one jump plus a trap site | C |
| `0x7004da89b0` | `SortedVectorImpl`::indexOf: scans the item array from `x0+0x8` with an indirect comparator and retur... | C |
| `0x7004da8a50` | `SortedVectorImpl`::orderOf: walks the sorted items to find where `x1` belongs, comparing with an ind... | C |
| `0x7004da8b00` | `SortedVectorImpl`::add: finds the insertion point and inserts through `VectorImpl`::replaceAt or gro... | C |
| `0x7004da8c50` | `SortedVectorImpl`::merge of one item: loops over the source buffer at `x1+0x8` calling `SortedVectorI`... | C |
| `0x7004da8cc0` | `SortedVectorImpl`::merge of two vectors: grows the destination, memcpy's the items and falls back... | C |
| `0x7004da8ee0` | `SortedVectorImpl`::remove: locates the element, shifts the tail down and calls `VectorImpl`::`_shrink` | C |
| `0x7004da8fa4` | checks the tag at `x0+0x0` against `0x11` with `nn::detail::UnexpectedDefaultImpl`, then tail-calls the... | C |
| `0x7004da8fc0` | checks the field at `x0+0x18` against 3 with `nn::detail::UnexpectedDefaultImpl`, then tail-calls 0x7... | C |
| `0x7004da8fdc` | accepts selectors 0xb/0xa with a zero `+0x18` field and otherwise reports, then tail-calls `nn::acco`... | C |
| `0x7004da9010` | `nn::account::ShowUserSelectorForSystem:` checks registration permission, then sends the show-user-... | C |
| `0x7004da9120` | `nn::account::ShowUserSelectorForLauncher:` same permission check and request path, with the launch... | C |
| `0x7004da9230` | `nn::account::ShowUserSelector:` zeroes the argument block on the stack and issues the selector req... | C |
| `0x7004da9320` | `nn::account::ShowUserCreator:` checks registration permission, sends the user-creator request and... | C |
| `0x7004da93a0` | `nn::account::ShowUserIconEditor:` builds the zeroed request with sub-type 3 and calls the account... | C |
| `0x7004da9400` | `nn::account::ShowUserNicknameEditor:` same request shape with sub-type 4 | C |
| `0x7004da9460` | `nn::account::ShowUserCreatorForStarter:` zeroes the deeper stack block with sub-type 5 and calls n... | C |
| `0x7004da94c0` | `nn::account::ShowUserCreatorForImmediateNaLoginTest:` creates the external account registrar, chec... | C |
| `0x7004da95e0` | `nn::account::ShowNintendoAccountNnidLinker:` builds the request with sub-type 9 and calls `nn::acco`... | C |
| `0x7004da9640` | forwards to `nn::applet::ReadFromStorage` with a null destination, a zero offset and length `0x18` | C |
| `0x7004da9660` | `nn::account::ShowUiToIntroduceExternalNetworkServiceAccountForRegistration:` sub-type 8 request th... | C |
| `0x7004da96c0` | `nn::account::ShowLicenseRequirementsForNetworkService:` sub-type 0xa request through `nn::account::`... | C |
| `0x7004da9720` | license-requirements variant that carries the caller's 64-bit id from `x1` into the request at `sp+0x1c` | C |
| `0x7004da9790` | license-requirements variant that first takes the detail accessor's two results, then sends the 0... | C |
| `0x7004da97f0` | license-requirements variant keeping `x19`, saving the accessor result and issuing the 0xa request | C |
| `0x7004da9860` | `nn::account::ShowLicenseRequirementsForNetworkServiceForUnspecifiedUsers:` 0xa request carrying th... | C |
| `0x7004da98c0` | license-requirements `WithUserContextImpl`: memcpy's the context at `x8+0x20` and sends sub-type 0xb | C |
| `0x7004da9930` | `nn::account::IntroduceExternalNetworkServiceAccount:` creates a transfer memory, sends the introdu... | C |
| `0x7004da9ad0` | `nn::account::TrySelectUserImplicitly:` runs the implicit selection, reports errors through `nn::dia`... | C |
| `0x7004da9b30` | `nn::account::ShowUserQualificationPromoter:` sub-type 0xd request through `nn::account::detail` | C |
| `0x7004da9b90` | `nn::account::ShowIdentification:` sub-type 0xe request assembled on the stack and sent through nn:... | C |
| `0x7004da9bf0` | `nn::account::ShowPinRegistrationForIdentification:` sub-type 0xf request through `nn::account::detail` | C |
| `0x7004da9c50` | `nn::account::ShowIdentificationPinOnly:` sub-type `0x10` request with the pin-only flag `x1` = 1 | C |
| `0x7004da9cac` | installs the vtable pointer taken from `x8+0x340` and zeroes the 16 bytes at `x0+0x10` | I |
| `0x7004da9cc4` | installs the vtable, copies the 16 bytes at `x1+0x0` to `x0+0x8` and stores `x2` at `x0+0x18` | I |
| `0x7004da9ce4` | move-constructs from `x1`: copies `x1+0x8` and `x1+0x18` into `x0`, then clears the source fields | I |
| `0x7004da9d10` | destructor: runs the `nn::account::detail` cleanup helper, then tail-calls operator delete on the o... | I |
| `0x7004da9d34` | builds a temporary from `x19`'s fields, calls the detail helpers either side and returns the merged... | I |
| `0x7004da9d94` | swaps the 16-byte field at `+0x8` and the 8-byte field at `+0x18` between two objects | I |
| `0x7004da9dc0` | returns the 64-bit field at `x0+0x18` | I |
| `0x7004da9dc8` | saves a stack slot, dispatches virtual slot `+0x20` of the object at `x0+0x18`, then runs the `AsyncCo`... | I |
| `0x7004da9e70` | tail-dispatches to virtual slot `+0x28` of the object at `x0+0x18` | I |
| `0x7004da9e80` | saves two arguments on the stack and dispatches to virtual slot `+0x30` of the object at `x0+0x18` | I |
| `0x7004da9eb0` | forwards three arguments to virtual slot `+0x38`, then finishes through the `AsyncContext` helpers | I |
| `0x7004da9f5c` | calls virtual slot `+0x40` of the object at `x0+0x18` and copies the 16-byte result into `x19` | I |
| `0x7004da9fb4` | installs the vtable from `x8+0x348` and zeroes the pointer pair at `x0+0x10` | I |
| `0x7004da9fcc` | installs the `+0x340` vtable, copies `x1`'s first 16 bytes to `x0+0x10`, then re-installs the vtable fr... | I |
| `0x7004da9ff8` | moves `x1`'s `+0x8` and `+0x18` fields into `x0`, clears `x1` and ends with the `+0x348` vtable installed | I |
| `0x7004daa034` | calls `f_7005239e10`, then swaps the `+0x8`/`+0x18` field pair between the stack temporary and `x19` | I |
| `0x7004daa0a8` | swaps the 16-byte field at `+0x8` and the 8-byte field at `+0x18` between two objects | I |
| `0x7004daa0d4` | installs the vtable, then tail-dispatches to slot `+0x8` of the object at `x0+0x18` when it is non-null | I |
| `0x7004daa0fc` | destructor: installs the vtable, releases the object at `x0+0x18` through slot `+0x8` and tail-calls... | I |
| `0x7004daa140` | clears the first byte of eight `0x20`-byte slots in the table reached through `[x8+0x350]` | I |
| `0x7004daa16c` | scans the slots at `[x8+0x350]`, verifying the bytes at 0x0/`0x20`/`0x40`/`0x60` and storing the chosen s... | I |
| `0x7004daa1f4` | rebuilds the slot list at `[x22+0x350]`: calls the detail compare helper twice, then re-links the e... | I |
| `0x7004daa3d4` | takes the next entry from the slot list at `[x8+0x350]`, returns it through `x1` and reports found or... | I |
| `0x7004daa500` | stores `x1` at `x8+0x10` and copies the 16 bytes at `x0+0x0` into `x8` | I |
| `0x7004daa510` | loads the two words at `x0` into `x8` and `x1` and returns; 9 lines with one trap site and nothing else | I |
| `0x7004daa520` | calls `f_7005239e90`, then tail-dispatches to virtual slot `+0x68` with the saved second argument as `x2` | I |
| `0x7004daa560` | same pattern with two saved arguments: calls `f_7005239e90` then dispatches to virtual slot `+0x68` | I |
| `0x7004daa5b0` | calls `nn::nifm::GetClientId` and `nn::nifm::IsAnyInternetRequestAccepted` and returns `0x767c` only wh... | C |
| `0x7004daa5e0` | shim calling `0x7004daa620` with the caller's `x1` as fifth argument and the extra arguments zeroed | I |
| `0x7004daa620` | launches the account library applet: creates it, writes the la arguments, pushes the input and cr... | C |
| `0x7004daa770` | shim calling `0x7004daa620` with the caller's `x3` as fifth argument and the stack arguments zeroed | I |
| `0x7004daa7b0` | tests `f_7005239f70` and the byte at `x20+0x91`, then either launches the applet through `0x7004daa620`... | C |
| `0x7004daa880` | 16-byte forwarder: tail-jumps to `nn::account::detail` `f_7005239f80` | C |
| `0x7004daa890` | 16-byte forwarder: tail-jumps to `nn::account::detail` `f_7005239f90` | C |
| `0x7004daa8a0` | 16-byte forwarder: tail-jumps to `nn::account::detail` `f_7005239fa0` | C |
| `0x7004daa8b0` | 16-byte forwarder: tail-jumps to `nn::account::detail` `f_7005239fb0` | C |
| `0x7004daa8c0` | 16-byte forwarder: tail-jumps to `nn::account::detail` `f_7005239fc0` | C |
| `0x7004daa8d0` | 16-byte forwarder: tail-jumps to `nn::account::detail` `f_7005239fd0` | C |
| `0x7004daa8e0` | 16-byte forwarder: tail-jumps to `nn::account::detail` `f_7005239fe0` | C |
| `0x7004daa8f0` | 16-byte forwarder: tail-jumps to `nn::account::detail` `f_7005239ff0` | C |
| `0x7004daa900` | 16-byte forwarder: tail-jumps to `nn::account::detail` `f_700523a000` | C |
| `0x7004daa910` | `nn::account::GetUserCount:` dispatches virtual slot `+0x20` of the account service and returns the c... | C |
| `0x7004daa960` | `nn::account::GetUserExistence:` tail-dispatches to virtual slot `+0x28` with the user id in `x1` | C |
| `0x7004daa9a0` | `nn::account::ListAllUsers:` zeroes four 16-byte stack blocks and forwards the caller's buffer and... | C |
| `0x7004daab70` | `nn::account::ListOpenUsers:` same zeroed result block, querying the open-user list through `nn::acc`... | C |
| `0x7004daad40` | second `nn::account::ListOpenUsers` body taking one more argument, through the newer service helper... | C |
| `0x7004daaf10` | `nn::account::GetLastOpenedUser:` tail-dispatches to virtual slot `+0x40` to fill the caller's user id | C |
| `0x7004daaf40` | `nn::account::GetProfileDigest:` tail-dispatches to virtual slot `+0x50` with the output pointer in `x1` | C |
| `0x7004daaf80` | `nn::account::GetNickname:` fetches the nickname through virtual slot `+0x48` and copies it into the... | C |
| `0x7004dab040` | `nn::account::LoadProfileImage:` requests the image through virtual slot `+0x48` and moves the loaded... | C |
| `0x7004dab120` | `nn::account::GetProfileUserData:` fills the caller's user-data block through virtual slot `+0x48` an... | C |
| `0x7004dab220` | `nn::account::IsUserRegistrationRequestPermitted:` tail-dispatches to slot `+0x58` with a null second... | C |
| `0x7004dab250` | `nn::account::GetStableUserId:` fetches through slot `+0x48` and returns whether the stable id was pr... | C |
| `0x7004dab2f0` | `nn::account::ListQualifiedUsers:` zeroes its result blocks and forwards to the service through f_7... | C |
| `0x7004dab4c0` | `nn::account::OpenUser:` checks add-on content mount status, then runs the open-user request and re... | C |
| `0x7004dab5f0` | `nn::account::TryOpenPreselectedUser:` tests whether a preselected user exists, returns 1/0 and cal... | C |
| `0x7004dab660` | `nn::account::OpenPreselectedUser:` opens the preselected user, keeps the status on the stack and t... | C |
| `0x7004dab6c0` | `nn::account::CloseUser:` tail-dispatches to virtual slot `+0x8` of the service object held at `x19+0x10` | C |
| `0x7004dab6f0` | `nn::account::GetUserId:` copies the 16-byte id from the detail helper into `x19` and returns success 0 | C |
| `0x7004dab720` | `nn::account::CheckNetworkServiceAvailabilityAsync:` issues the async check through slot `+0x90` and... | C |
| `0x7004dab7c0` | debug variant of `IntroduceExternalNetworkServiceAccount`: transfer memory plus the debug service c... | C |
| `0x7004dab920` | `nn::account::StoreSaveDataThumbnailImage:` forwards the image buffer to virtual slot `+0x98` | C |
| `0x7004dab970` | `nn::account::DeleteSaveDataThumbnailImage:` tail-dispatches to virtual slot `+0xa0` | C |
| `0x7004dab9a0` | `nn::account::PromoteQualification:` lists qualified users, shows the qualification promoter UI and... | C |
| `0x7004daba70` | `nn::account::PushOpenUsers:` hands the open-user list to the detail helpers so another program can... | C |
| `0x7004dabb40` | `nn::account::PopOpenUsers:` lists the pushed open users and restores them into the current process | C |
| `0x7004dabc60` | `nn::account::ListPushedOpenUsers:` queries the detail helper into a stack block, then tails to Lis... | C |
| `0x7004dabe20` | second `ListQualifiedUsers` body: same zeroed result block, queried through the newer `f_700523a040`... | C |
| `0x7004dabff0` | `nn::account::GetUserRegistrationNotifier:` builds an `nn::account::Notifier` from virtual slot `+0x78` | C |
| `0x7004dac090` | `nn::account::GetUserStateChangeNotifier:` builds an `nn::account::Notifier` from virtual slot `+0x80` | C |
| `0x7004dac130` | `nn::account::GetProfileUpdateNotifier:` builds an `nn::account::Notifier` from virtual slot `+0x98` | C |
| `0x7004dac1d0` | `nn::account::GetProfileSyncNotifier:` builds an `nn::account::Notifier` from virtual slot `+0xa8` | C |
| `0x7004dac270` | `nn::account::GetNetworkServiceAccountAvailabilityChangeNotifier:` builds an `nn::account::Notifier`... | C |
| `0x7004dac310` | `nn::account::GetNetworkServiceAccountManager:` builds the manager object from virtual slot `+0x88` a... | C |
| `0x7004dac3c0` | second `CheckNetworkServiceAvailabilityAsync` body: slot `+0xa0` with a null third argument, wrapped... | C |
| `0x7004dac460` | second `StoreSaveDataThumbnailImage` body forwarding to slot `+0xb0` with the image pointer in `x2` | C |
| `0x7004dac4c0` | second `DeleteSaveDataThumbnailImage` body: tail-dispatches to slot `+0xb8` with the id at `x19+0x0` | C |
| `0x7004dac500` | `nn::account::LoadSaveDataThumbnailImage:` prepares a 4-byte status on the stack and dispatches the... | C |
| `0x7004dac560` | `nn::account::GetSaveDataThumbnailImageExistence:` tail-dispatches to slot `+0xc8` with the id from x... | C |
| `0x7004dac5b0` | `nn::account::EnableInterProgramOpenUserRetention:` calls slot `+0xd8` and raises a diag error when i... | C |
| `0x7004dac620` | `nn::account::EnsureSignedDeviceIdentifierCacheForNintendoAccountAsync:` slot `+0xe8` wrapped in an A... | C |
| `0x7004dac6a0` | `nn::account::LoadSignedDeviceIdentifierCacheForNintendoAccount:` calls slot `+0xf0` and returns 1 on... | C |
| `0x7004dac6e0` | `nn::account::GetNasOp2MembershipStateChangeNotifier:` builds an `nn::account::Notifier` from virtual... | C |
| `0x7004dac780` | `nn::account::UpdateNotificationReceiverInfo:` calls slot `+0x100` and traps through `nn::diag::detail`... | C |
| `0x7004dac7c0` | `nn::account::BeginUserRegistration:` tail-dispatches to virtual slot `+0x138` | C |
| `0x7004dac7f0` | `nn::account::CompleteUserRegistration:` tail-dispatches to virtual slot `+0x140` | C |
| `0x7004dac820` | `nn::account::CompleteUserRegistrationForcibly:` tail-dispatches to virtual slot `+0x160` | C |
| `0x7004dac850` | `nn::account::CancelUserRegistration:` tail-dispatches to virtual slot `+0x148` | C |
| `0x7004dac880` | `nn::account::DeleteUser:` tail-dispatches to virtual slot `+0x150` | C |
| `0x7004dac8b0` | `nn::account::SetUserPosition:` tail-dispatches to slot `+0x158` with the saved position argument | C |
| `0x7004dac8f0` | `nn::account::GetProfileEditor:` obtains the editor through slot `+0x130` and constructs the `nn::acco`... | C |
| `0x7004dac9e0` | `nn::account::AuthenticateServiceAsync:` slot `+0x198` wrapped in an `AsyncContext` with a diag trap | C |
| `0x7004daca80` | `nn::account::GetNetworkServiceAccountAdministrator:` builds the administrator object from virtual... | C |
| `0x7004dacb30` | creates a transfer memory, asks the service for a registrar and returns the new `nn::account::Exte`... | C |
| `0x7004dacc40` | `nn::account::CreateProcedureToRegisterUser:` allocates the transfer memory, opens the registration... | C |
| `0x7004dacd50` | `nn::account::ResumeProcedureToRegisterUser:` same transfer-memory setup, resuming an existing regi... | C |
| `0x7004dace70` | `nn::account::CreateProcedureToCreateUserLinkedWithNintendoAccount:` transfer memory plus the user-... | C |
| `0x7004dacf80` | `nn::account::ResumeProcedureToCreateUserLinkedWithNintendoAccount:` resumes the linked-user creati... | C |
| `0x7004dad0a0` | `nn::account::ResumeProcedureToCreateUserLinkedWithNintendoAccountAfterApplyResponse:` resumes the... | C |
| `0x7004dad1c0` | proxies the introduce-for-registration procedure: copies `x1`'s two words to the stack and calls th... | C |
| `0x7004dad260` | proxies `nn::account::ProxyProcedureToIntroduceExternalNetworkServiceAccount:` same stack copy and... | C |
| `0x7004dad300` | swaps the implementation pointer at `+0x0` between two `nn::account::Declaration` objects | I |
| `0x7004dad314` | `nn::account::Declaration` cleanup: releases the implementation at `x0+0x0` through its vtable slot `+0x8` | I |
| `0x7004dad330` | `nn::account::DebugInvalidateUserResourceCache:` calls slot `+0x118`, reports errors through `nn::diag`... | C |
| `0x7004dad370` | `nn::account::DebugSetUserStateOpen:` tail-dispatches to slot `+0x128` with the user id at `x19+0x0` | C |
| `0x7004dad3b0` | `nn::account::DebugSetUserStateClose:` tail-dispatches to slot `+0x120` with the user id at `x19+0x0` | C |
| `0x7004dad3f0` | debug open-user retention: calls slot `+0x70` through the older detail helper and traps on failure | C |
| `0x7004dad450` | `nn::account::SuspendBackgroundActivity:` calls slot `+0x1b8` and traps through `nn::diag::detail` on f... | C |
| `0x7004dad4b0` | `nn::account::SetUserUnqualifiedForDebug:` passes the 16-byte id on the stack to virtual slot `+0x1f0` | C |
| `0x7004dad4f0` | `nn::account::UnsetUserUnqualifiedForDebug:` same 16-byte id stack argument, dispatched to slot `+0x1f8` | C |
| `0x7004dad530` | `nn::account::ListUsersUnqualifiedForDebug:` writes the unqualified users into the caller's buffer... | C |
| `0x7004dad5b0` | `nn::account::RefreshFirmwareSettingsForDebug:` tail-dispatches to virtual slot `+0x208` | C |
| `0x7004dad5cc` | swaps the 16-byte field at `+0x8` and the 8-byte field at `+0x18` between two `AsyncContext` objects | I |
| `0x7004dad5f8` | returns the 64-bit field at `x0+0x18` | I |
| `0x7004dad600` | installs the `+0x358` vtable, moves `x1`'s `+0x8` and `+0x18` fields into `x0` and clears `x1` | I |
| `0x7004dad62c` | calls `f_700523a250`, swaps the `+0x8`/`+0x18` pair, then runs the `AsyncContext` completion helper | I |
| `0x7004dad68c` | zeroes `+0x8`, installs the `+0x358` vtable and stores `x1` in the 16-byte field at `+0x10` | I |
| `0x7004dad6a8` | installs the `+0x358` vtable, copies `x2`'s first 16 bytes to `+0x8` and stores `x1` at `+0x18` | I |
| `0x7004dad6c8` | installs the `+0x358` vtable and zeroes the pointer pair at `x0+0x10` | I |
| `0x7004dad6e0` | `AsyncContext` teardown: installs the vtable, releases the object at `+0x18` and tails to `0x7004dad758` | I |
| `0x7004dad758` | returns 1 when the field at `x0+0x18` is non-null, otherwise 0 | I |
| `0x7004dad768` | destructor: calls the `AsyncContext` completion helper then tail-calls operator delete | I |
| `0x7004dad78c` | waits on the async result: dispatches slot `+0x20`, closes the native handle, attaches a system eve... | C |
| `0x7004dad818` | forwards to virtual slot `+0x28` of the object at `x0+0x18` | I |
| `0x7004dad828` | forwards to virtual slot `+0x30` of the object at `x0+0x18`, passing `x2` | I |
| `0x7004dad838` | twin of `0x7004dad828`: forwards to virtual slot `+0x30` of the object at `x0+0x18` with `x2` | I |
| `0x7004dad848` | forwards to virtual slot `+0x38` of the object at `x0+0x18` | I |
| `0x7004dad858` | twin of `0x7004dad848` with two trap sites: loads `[x0+0x18]` and hops to its slot `+0x38` | I |
| `0x7004dad870` | `nn::account::InitializeBaasAccessTokenAccessor:` opens the "`acc:aa`" service under a mutex and bu... | C |
| `0x7004dad970` | `nn::account::InitializeBaasAccessTokenAccessorWith:` replaces the stored accessor under the mutex... | C |
| `0x7004dada30` | `nn::account::FinalizeBaasAccessTokenAccessor:` decrements the refcount at `+0x29c` under the mutex a... | C |
| `0x7004dadac0` | `nn::account::EnsureBaasAccessTokenCacheAsync:` calls the accessor at `+0x290` and finishes through a... | C |
| `0x7004dadba0` | `nn::account::LoadBaasAccessTokenCache:` queries the accessor at `+0x290` through its first vtable sl... | C |
| `0x7004dadc50` | `nn::account::GetBaasDeviceAccountId:` asks the accessor at `+0x290` for the device account id and co... | C |
| `0x7004dadcc4` | Baas accessor service call: locks the mutex, waits on the condition variable and issues the hipc/... | C |
| `0x7004dadfc0` | hipc request worker: narrows the 32-bit argument, calls `nn::sf::hipc`, then signals the condition... | C |
| `0x7004dae0cc` | vtable slot 0 thunk: adds `0x28` to this and tail-jumps into `nn::sf::impl` | C |
| `0x7004dae0d4` | vtable slot 1: tests the `nn::sf::impl` state at this`+0x28` and calls `f_7004cc4130` with this`+0x8` whe... | C |
| `0x7004dae12c` | vtable slot 2: returns this`+0x20` | I |
| `0x7004dae134` | vtable slot 4: builds a request tagged `0x160a` through `0x7004dae404` and dispatches it with `0x7004d`... | I |
| `0x7004dae1d8` | vtable slot 5 thunk: this`+0x8` with `x5` = 1, tail into `0x7004dae558` | I |
| `0x7004dae1f0` | vtable slot 6 thunk: this`+0x8` with `x3` = 2, tail into `0x7004dae750` | I |
| `0x7004dae1fc` | vtable slot 7: returns this`+0x8` | I |
| `0x7004dae204` | adjustor thunk returning this`-0x18` | I |
| `0x7004dae20c` | cmif request dispatcher: builds the hipc message from the header field at `+0x10` and issues it thr... | C |
| `0x7004dae404` | allocates a `0x38`-byte, 8-byte-aligned message buffer and fills it from the object for the slot 4... | I |
| `0x7004dae4b0` | second vtable's slot 0 thunk: this`+0x28` into `nn::sf::impl` | C |
| `0x7004dae4b8` | second vtable's slot 1: same `nn::sf::impl` check, then `f_7004cc4130` with this`+0x8` | C |
| `0x7004dae510` | second vtable's slot 2: returns this`+0x20` | I |
| `0x7004dae518` | second vtable's slot 4: this`+0x8` with `x2` = 0, tail into `0x7004cd2f80` | I |
| `0x7004dae524` | second vtable's slot 5: this`+0x8` with `x1` = 1, tail into `0x7004cc637c` | I |
| `0x7004dae530` | second vtable's slot 6: this`+0x8` with `x2` = 2, tail into `0x7004cc8e34` | I |
| `0x7004dae53c` | second vtable's slot 7: this`+0x8` with `x1` = 3, tail into `0x7004cc637c` | I |
| `0x7004dae548` | second vtable's slot 8: returns this`+0x8` | I |
| `0x7004dae550` | adjustor thunk returning this`-0x18` | I |
| `0x7004dae558` | hipc/cmif request path carrying an extra handle argument, with the "`android12NativeHandleE`" sel... | C |
| `0x7004dae750` | hipc/cmif request with the 32-bit header field at `x0+0x10` and an argument count taken from `x3` | C |
| `0x7004dae8a4` | session teardown: locks the mutex at `+0x530`, destroys the unit heap and re-installs the vtable at... | C |
| `0x7004dae940` | empty stub, 4-byte body: no calls, no operations, only the exported `nn::account::CachedNintendoAc`... | I |
| `0x7004dae944` | `nn::account::CachedNintendoAccountInfo` string accessor: strnlen of the member with limit `0x10`, re... | C |
| `0x7004dae978` | `nn::account::CachedNintendoAccountInfo` string accessor for the member at `+0x10`: strnlen limit 0x8... | C |
| `0x7004dae9b0` | `nn::account::CachedNintendoAccountInfo` string accessor for the member at `+0x20`: strnlen limit 0x4... | C |
| `0x7004dae9e8` | `nn::account::CachedNintendoAccountInfo` string accessor for the member at `+0x24`: strnlen limit 0x4... | C |
| `0x7004daea20` | `nn::account::CachedNintendoAccountInfoForSystemService:` stores 0 in the 8-byte field at `+0x0` | C |
| `0x7004daea28` | empty function, 5 lines: no operations, 4-byte body (prologue and return only) | I |
| `0x7004daea2c` | returns the byte at `+0x8` of `nn::account::CachedNintendoAccountInfoForSystemService` | C |
| `0x7004daea34` | `nn::account::CachedNintendoAccountInfoForSystemService` string accessor at `+0x9`: strnlen limit 0x8... | C |
| `0x7004daea6c` | `nn::account::CachedNintendoAccountInfoForSystemService` string accessor at `+0x89`: strnlen limit 0x... | C |
| `0x7004daeaa4` | `nn::account::CachedNintendoAccountInfoForSystemService` string accessor at `+0x189`: strnlen limit `0x20` | C |
| `0x7004daeadc` | `nn::account::CachedNintendoAccountInfoForSystemService` string accessor at `+0x1e9`: strnlen limit `0x10` | C |
| `0x7004daeb14` | `nn::account::CachedNintendoAccountInfoForSystemService` string accessor at `+0x1f9`: strnlen limit 0x8 | C |
| `0x7004daeb4c` | `nn::account::CachedNintendoAccountInfoForSystemService` string accessor at `+0x20c`: strnlen limit 0x4 | C |
| `0x7004daeb84` | `nn::account::CachedNintendoAccountInfoForSystemService` string accessor at `+0x210`: strnlen limit 0x4 | C |
| `0x7004daebbc` | `nn::account::CachedNintendoAccountInfoForSystemService` string accessor at `+0x204`: strnlen limit 0x8 | C |
| `0x7004daebf4` | returns the big-endian 16-bit field at `+0x202` after a byte swap | I |
| `0x7004daec04` | reads the byte field at `+0x201` and returns it | I |
| `0x7004daec0c` | reads the byte field at `+0x254` and returns it | I |
| `0x7004daec14` | reads the byte field at `+0x258` and returns it; body holds one trap site | I |
| `0x7004daec20` | `nn::account::CalculateCheckDigit:` sums the digits of the string at `x0` and returns 10 minus the re... | C |
| `0x7004daec8c` | `nn::account::ExternalNetworkServiceAccountInfo:` writes 0 to the pointer at `+0x0` | C |
| `0x7004daec94` | `nn::account::ExternalNetworkServiceAccountInfo:` stores the argument `x1` in the pointer at `+0x0` | C |
| `0x7004daec9c` | move constructor: takes the pointer at `x1+0x0` into `x0+0x0` and clears the source | I |
| `0x7004daecac` | destructor path: dispatches the virtual at vtable`+0x8` on the pointer at `+0x0` when it is not null | I |
| `0x7004daecc4` | assignment helper: zeroes the temp at `x29+0x18`, fills it through `f_700523a2f0` and stores it via f... | I |
| `0x7004daed08` | swaps the pointers held at `x0+0x0` and `x1+0x0` | I |
| `0x7004daed1c` | forwards to the service virtual at vtable`+0x38`, passing `x1` and the constant `0x21` in `x2` | I |
| `0x7004daed50` | calls the service virtual at vtable`+0x40` with an out int at `x29+0x1c` and stores the 8-byte result... | I |
| `0x7004daedb0` | same out-parameter call shape as its twin but through the service virtual at vtable`+0x48` | I |
| `0x7004daee10` | tail-dispatches the service virtual at vtable`+0x28` with the object at `x0+0x0` | I |
| `0x7004daee20` | calls the service virtual at vtable`+0x50` with an out int and stores the result at `x19` | I |
| `0x7004daee80` | `nn::account::ExternalNetworkServiceAccountRegistrar:` writes 0 to the pointer at `+0x0` | C |
| `0x7004daee88` | `nn::account::ExternalNetworkServiceAccountRegistrar:` stores `x1` in the pointer at `+0x0` | C |
| `0x7004daee90` | move constructor for the registrar handle: moves the pointer from `x1+0x0` and nulls the source | I |
| `0x7004daeea0` | releases the registrar object: calls the virtual at vtable`+0x8` on the pointer at `+0x0` if non-null | I |
| `0x7004daeeb8` | assignment helper for the registrar: temp at `x29+0x18` through `f_700523a300` then `f_7005239cb0` | I |
| `0x7004daeefc` | swaps the registrar pointers at `x0+0x0` and `x1+0x0` | I |
| `0x7004daef10` | zeroes the 16-byte return slot, dispatches vtable`+0x20` and copies the answer pair to `x19` | I |
| `0x7004daef68` | tail-dispatches the registrar virtual at vtable`+0x58` | I |
| `0x7004daef78` | tail-dispatches the registrar virtual at vtable`+0x60` | I |
| `0x7004daef88` | async wrapper: dispatches vtable`+0x68` then runs the `AsyncContext` helpers `f_7005239dd0`/9de0/9df0 | I |
| `0x7004daf01c` | async wrapper identical in shape, dispatching the registrar virtual at vtable`+0x70` | I |
| `0x7004daf0b0` | forwards to the registrar virtual at vtable`+0x38` with `x1` and the constant `0x21` | I |
| `0x7004daf0e4` | calls the registrar virtual at vtable`+0x40` with an out int at `x29+0x1c` and stores the 8-byte result | I |
| `0x7004daf144` | calls the registrar virtual at vtable`+0x48` with an out int and returns the stored 8-byte result | I |
| `0x7004daf1a4` | tail-dispatches the registrar virtual at vtable`+0x28` | I |
| `0x7004daf1b4` | tail-dispatches the registrar virtual at vtable`+0x78` with `x2` nulled and the third argument in `x3` | I |
| `0x7004daf1c8` | async wrapper over the registrar virtual at vtable`+0x80`, completing through `f_7005239df0` | I |
| `0x7004daf25c` | calls the registrar virtual at vtable`+0x50` with an out int; one trap site in the body | I |
| `0x7004daf2c0` | `nn::account::MakePreselectionInfo:` zeroes five stack pairs and calls `nn::account::ListAllUsers` to... | C |
| `0x7004daf3b0` | `nn::account::EnsureNetworkServiceAccountAvailable:` checks the account via the service virtual +0x... | C |
| `0x7004daf470` | `nn::account::IsNetworkServiceAccountAvailable:` calls the service virtual `+0x20` on `x1+0x10` and con... | C |
| `0x7004daf4d0` | `nn::account::GetNetworkServiceAccountId:` tail-forwards `x1` to the account virtual at vtable`+0x28` | C |
| `0x7004daf4f0` | `nn::account::EnsureNetworkServiceAccountIdTokenCacheAsync:` starts the async id-token cache reques... | C |
| `0x7004daf5d0` | `nn::account::LoadNetworkServiceAccountIdTokenCache:` calls the account virtual `+0x40` with an out i... | C |
| `0x7004daf630` | `nn::account::CreateNintendoAccountAuthorizationRequest:` allocates a transfer memory and the autho... | C |
| `0x7004daf7b0` | `nn::account::LoadCachedNintendoAccountInfo:` calls the account virtual `+0x20` on `x1+0x10` and copies... | C |
| `0x7004daf834` | `nn::account::NetworkServiceAccountManager` bootstrap: stores global`+0x370+0x10` at `+0x0` and clears... | C |
| `0x7004daf84c` | initialises the manager from the global at `+0x370`, a 16-byte pair taken from `x1` and the value `x2`... | C |
| `0x7004daf86c` | destructor: calls `f_700523a100` and then operator delete on the object | I |
| `0x7004daf890` | swaps the 16-byte pair at `+0x8` and the 8-byte field at `+0x18` of two manager objects | I |
| `0x7004daf8bc` | `nn::account::NetworkServiceAccountManager:` returns the pointer stored at `+0x18` | C |
| `0x7004daf8c4` | queries the service through the object at `+0x18` (virtual `+0x20`) and reports failures with f_70052... | C |
| `0x7004daf968` | tail-forwards to the manager service virtual at vtable`+0x20` via the object at `+0x18` | I |
| `0x7004daf978` | calls the manager service virtual `+0x20` with error translation through the bit-mask test at `L_700`... | I |
| `0x7004daf9d8` | tail-forwards to the manager service virtual at vtable`+0x28` | I |
| `0x7004daf9e8` | tail-forwards to the manager service virtual at vtable`+0x70` | I |
| `0x7004daf9f8` | calls the manager virtual at vtable`+0xb0` with the range starting at `x1+0x8` as an argument | I |
| `0x7004dafa30` | async manager request: dispatches vtable`+0x88` with a 16-byte out slot and finishes with `f_7005239df0` | I |
| `0x7004dafad4` | async manager request that scales `x3` by a magic constant (`0x94b3` chain) before dispatching the se... | I |
| `0x7004dafba4` | calls the manager virtual at vtable`+0x98` with a string argument measured by strnlen | I |
| `0x7004dafc24` | async manager request through virtual `+0xa0` with a 16-byte out slot, completed by `f_7005239df0` | I |
| `0x7004dafcc8` | async manager request scaling `x3` by the same `0x94b3` magic constant before the service virtual call | I |
| `0x7004dafd98` | try-call wrapper: calls virtual `+0xd0` and on failure runs `nn::detail::UnexpectedDefaultImpl` then... | I |
| `0x7004dafe14` | async manager request through virtual `+0xc0` with a 16-byte out slot and `f_7005239df0` completion | I |
| `0x7004dafeb8` | async manager request with the `0x94b3` magic-multiply scaling and the `AsyncContext` completion pair | I |
| `0x7004daff88` | async manager request through virtual `+0x30`, completed by `f_7005239df0` | I |
| `0x7004db002c` | calls the manager virtual at vtable`+0x40` with an out int at `x29+0x1c` and stores the 8-byte result | I |
| `0x7004db008c` | queries manager virtual `+0xe0` and aborts through `nn::diag::detail` when the returned code is non-zero | I |
| `0x7004db00c4` | queries manager virtual `+0xe8` and aborts through `nn::diag::detail` on a non-zero code, then continues | I |
| `0x7004db00fc` | builds the Nintendo Account authorization request: strncpy `0x100` bytes, `nn::os::CreateTransferMem`... | C |
| `0x7004db0260` | async manager request through virtual `+0x50` with a 16-byte out slot and `f_7005239df0` completion | I |
| `0x7004db0304` | tail-forwards to the manager service virtual at vtable`+0x78` | I |
| `0x7004db0314` | second authorization-request builder: strncpy `0x100` bytes then a transfer memory and the `+0x340` c... | C |
| `0x7004db0468` | tail-forwards to the manager virtual at vtable`+0x48` with `x2` nulled | I |
| `0x7004db047c` | device-history request: creates a transfer memory and three handles then fills the `DeviceHistoryR`... | C |
| `0x7004db05ac` | checks the `nn::diag` flag and either tail-dispatches through `x4` or falls into the error helper | I |
| `0x7004db0604` | `nn::account::NetworkServiceAccountAdministrator` bootstrap: clears `+0x10` and stores global`+0x378`+0... | C |
| `0x7004db061c` | initialises the administrator from global`+0x370` and global`+0x378` plus the 16-byte argument pair | C |
| `0x7004db0648` | swaps the 16-byte pair at `+0x8` and the field at `+0x18` between two administrator objects | I |
| `0x7004db0674` | tail-forwards to the administrator service virtual at vtable`+0x100` | I |
| `0x7004db0684` | async administrator request through virtual `+0x108` with a 16-byte out slot and `f_7005239df0` compl... | I |
| `0x7004db0730` | async administrator request through virtual `+0x110`, same `AsyncContext` completion shape | I |
| `0x7004db07dc` | async administrator request through virtual `+0x120`, same `AsyncContext` completion shape | I |
| `0x7004db0888` | tail-forwards to the administrator service virtual at vtable`+0x118` | I |
| `0x7004db0898` | async administrator request through virtual `+0x128`, completed by `f_7005239df0` | I |
| `0x7004db0944` | async administrator request with the 94b3 magic-multiply size scaling and the `AsyncContext` helpers | I |
| `0x7004db0a1c` | async administrator request through virtual `+0x140`, completed by `f_7005239df0` | I |
| `0x7004db0ac8` | tail-forwards to the administrator service virtual at vtable`+0x148` | I |
| `0x7004db0ad8` | starts a `nn::account::NintendoAccountLinkageProcedure` call through virtual `+0x150` and reports via... | C |
| `0x7004db0b84` | linkage procedure call through virtual `+0x158` taking an extra 16-byte argument copied from `x2` | C |
| `0x7004db0c3c` | linkage procedure call through virtual `+0x160` with the `f_7005239e00` and `f_7005239e30` detail helpers | C |
| `0x7004db0ce8` | linkage call through virtual `+0x168` passing the 16-byte argument pair from `x2` | I |
| `0x7004db0da0` | linkage call through virtual `+0x170` with the `f_7005239e` detail helpers | I |
| `0x7004db0e4c` | linkage call through virtual `+0x178` with the 16-byte argument pair taken from `x2` | I |
| `0x7004db0f04` | starts a `nn::account::NintendoAccountApplicationAuthorizationProcedure` through virtual `+0x180` | C |
| `0x7004db0fbc` | tail-forwards to the administrator service virtual at vtable`+0x188` | I |
| `0x7004db0fcc` | try-call wrapper on virtual `+0x58` that falls back to `nn::detail::UnexpectedDefaultImpl` and f_7004... | I |
| `0x7004db1028` | try-call wrapper on virtual `+0x68` with the same `UnexpectedDefaultImpl` fallback, tail into f_7004d... | I |
| `0x7004db1084` | tail-forwards to the administrator virtual at vtable`+0x198` with the second argument taken from `x2` | I |
| `0x7004db1098` | async administrator request copying the 16-byte argument from `x2` before the service virtual call | I |
| `0x7004db1148` | tail-forwards to the administrator virtual at vtable`+0x60` with the first argument read from `x1` | I |
| `0x7004db115c` | async administrator request through virtual `+0x1a8`, completed by `f_7005239df0` | I |
| `0x7004db1208` | async administrator request through virtual `+0x190`, completed by `f_7005239df0` | I |
| `0x7004db12b4` | error-code dispatcher: range-checks `x1` against `0x10000`-based constants and forwards to vtable +0x... | I |
| `0x7004db1480` | async administrator request through virtual `+0x1c0` with the `AsyncContext` helpers and 27 further ops | I |
| `0x7004db1544` | async administrator request through virtual `+0x130`, completed by `f_7005239df0` | I |
| `0x7004db1608` | calls administrator virtual `+0x1b0` with a `0x28`-byte descriptor built from `x1+0x10` | I |
| `0x7004db1644` | async wrapper passing the `0x28`-byte argument at `x2+0x10` and finishing with `f_7005239df0` | I |
| `0x7004db1708` | stores global`+0x370+0x10` then releases the object at `+0x18` through vtable`+0x8` | I |
| `0x7004db1730` | deleting destructor for the manager: frees the object at `+0x18` via vtable`+0x8` then calls operator... | I |
| `0x7004db1774` | `nn::account::NetworkServiceAccountDeviceHistoryRequestContext` constructor: zeroes `+0x0` and `+0x8` a... | C |
| `0x7004db1788` | request-context constructor storing `x1` at `+0x10` and the 16-byte pair from `x2`, then initialising +... | C |
| `0x7004db1798` | copy constructor: copies the pair, the value at `+0x10` and the `AsyncContext` at `+0x18`, then nulls t... | I |
| `0x7004db17d8` | destructor: releases the object at `+0x10` via vtable`+0x8`, clears it, then tears down the `AsyncCont`... | I |
| `0x7004db1810` | builds a device-history request context: four zeroed pairs, then `f_700523a3e0` plus the `AsyncConte`... | I |
| `0x7004db18c0` | assignment: copies the 16-byte pair from `x1` into `x0` and finishes the `AsyncContext` helpers | I |
| `0x7004db194c` | async request over the object at `+0x10` through virtual `+0x20`, completed by `f_7005239df0` | I |
| `0x7004db19e4` | thin thunk: tail-calls `nn::account::AsyncContext` helper `f_700523a290` on the sub-object at `x0+0x18` | C |
| `0x7004db19ec` | thin thunk: tail-calls `nn::account::AsyncContext` helper `f_700523a2a0` on the sub-object at `x0+0x18` | C |
| `0x7004db19f4` | thin thunk: tail-calls `nn::account::AsyncContext` helper `f_700523a2b0` on the sub-object at `x0+0x18` | C |
| `0x7004db19fc` | duplicate thunk of `0x7004db19f4`: forwards `x0+0x18` to `f_700523a2b0` | C |
| `0x7004db1a04` | thin thunk: tail-calls `nn::account::AsyncContext` helper `f_700523a2c0` on the sub-object at `x0+0x18` | C |
| `0x7004db1a0c` | duplicate thunk of `0x7004db1a04`: forwards `x0+0x18` to `f_700523a2c0` | C |
| `0x7004db1a14` | queries the `AsyncContext` at `+0x18` and remaps result codes from the `0xc8`-based range | I |
| `0x7004db1a60` | duplicate of `0x7004db1a14`: same `AsyncContext` code remap over the `0xc8`-based range | I |
| `0x7004db1aac` | calls virtual `+0x28` on the object at `+0x10` with an out int, then the diag abort and `f_7004db1af0` | I |
| `0x7004db1af0` | `nn::account::AsyncNetworkServiceLicenseInfoContext` constructor: calls `f_700523a260` and stores glo... | C |
| `0x7004db1b20` | `nn::account::AsyncNetworkServiceLicenseInfoContext` constructor variant calling `f_700523a270` and s... | C |
| `0x7004db1b50` | `nn::account::AsyncNetworkServiceLicenseInfoContext` constructor variant calling `f_700523a240` and s... | C |
| `0x7004db1b80` | license-info context lifecycle helper: `f_700523a3f0` then the `AsyncContext` helpers `f_700523a220` an... | I |
| `0x7004db1bcc` | calls `f_700523a230` then virtual `+0x40` with an out int, aborting via diag and `nn::detail::Unexpect`... | I |
| `0x7004db1c20` | `nn::account::LoadNetworkServiceLicenseInfoAsync:` dispatches virtual `+0x60` and drives the license-... | C |
| `0x7004db1cd0` | releases the license-info `AsyncContext` through `f_700523a280` then calls operator delete | I |
| `0x7004db1cf4` | `nn::account::NintendoAccountAuthorizationRequestContext` constructor: zeroes `+0x0` and the pair at... | C |
| `0x7004db1d08` | request-context constructor storing `x1` at `+0x10` and the 16-byte pair from `x2`, then init at `+0x18` | C |
| `0x7004db1d18` | copy constructor for the authorization request context: pair, `+0x10` value and the `AsyncContext` at... | I |
| `0x7004db1d58` | destructor for the authorization request context: frees the object at `+0x10` and tears down the As... | I |
| `0x7004db1d90` | builds an authorization request context from four zeroed pairs plus `f_700523a410` and the a250/9de... | I |
| `0x7004db1e40` | assignment for the authorization request context: copies the pair from `x1` and runs the `AsyncConte`... | I |
| `0x7004db1ecc` | async request over the object at `+0x10` through virtual `+0x28`, completed by `f_7005239df0` | I |
| `0x7004db1f64` | thunk forwarding to `nn::account::AsyncContext` helper `f_700523a290` on the sub-object at `x0+0x18` | C |
| `0x7004db1f6c` | thunk forwarding to `nn::account::AsyncContext` helper `f_700523a2a0` on the sub-object at `x0+0x18` | C |
| `0x7004db1f74` | thunk forwarding to `nn::account::AsyncContext` helper `f_700523a2b0` on the sub-object at `x0+0x18` | C |
| `0x7004db1f7c` | duplicate thunk of `0x7004db1f74`: forwards `x0+0x18` to `f_700523a2b0` | C |
| `0x7004db1f84` | calls virtual `+0x30` on the object at `+0x10` with an out byte, then the `AsyncContext` release via f_... | I |
| `0x7004db1fe8` | duplicate of `0x7004db1f84`: virtual `+0x30` with an out byte then `f_700523a2c0` | I |
| `0x7004db204c` | byte-out query on virtual `+0x30` with an error path that retries through L_7004db2078 and then f_7... | I |
| `0x7004db20dc` | duplicate of `0x7004db204c`: byte-out virtual `+0x30` with the L_7004db2108 retry and `f_700523a2c0` | I |
| `0x7004db216c` | looped byte-out query on virtual `+0x30` that throws through `f_7005239c50` and releases with f_70052... | I |
| `0x7004db228c` | empty forwarder: 5-line body whose only operation is a tail call to `f_700523a420` | C |
| `0x7004db2290` | calls the request-context virtual `+0x38` with an out int at `x29+0x1c` and stores the 8-byte result | I |
| `0x7004db22f0` | calls the request-context virtual `+0x40` with an out int at `x29+0x1c` and stores the 8-byte result | I |
| `0x7004db2350` | copies several strings into zeroed stack pairs using strncpy and strnlen before the request-conte... | I |
| `0x7004db2400` | queries request-context virtual `+0x20` and on failure aborts through `nn::diag::detail` then f_7004d... | I |
| `0x7004db2454` | `nn::account::Notifier:` swaps the pointers held at `x0+0x8` and `x1+0x8` | C |
| `0x7004db2468` | `nn::account::Notifier:` stores `x1` at `+0x8` and global`+0x388+0x10` at `+0x0` | C |
| `0x7004db2480` | `nn::account::Notifier` constructor: stores global`+0x388+0x10` at `+0x0` and nulls the pointer at `+0x8` | C |
| `0x7004db2494` | `nn::account::Notifier` move constructor: takes the pointer at `x1+0x8` and clears the source | C |
| `0x7004db24b4` | `nn::account::Notifier` release: stores the global vtable pointer then dispatches vtable`+0x8` on the... | C |
| `0x7004db24dc` | `nn::account::Notifier` destroying destructor: calls `f_700523a0d0` then operator delete | C |
| `0x7004db2500` | `nn::account::Notifier` assignment: calls `f_700523a430`, swaps the `+0x8` pointers and finishes with f... | C |
| `0x7004db254c` | `nn::account::Notifier` wait: dispatches virtual `+0x20`, then `nn::os::CloseNativeHandle` and `nn::os::`... | C |
| `0x7004db25d8` | `nn::account::NintendoAccountLinkageProcedure` constructor: `f_7005239d60` then global`+0x390+0x10` sto... | C |
| `0x7004db2608` | `nn::account::NintendoAccountLinkageProcedure` constructor variant: `f_7005239d70` then global`+0x390`+... | C |
| `0x7004db2638` | `nn::account::NintendoAccountLinkageProcedure` constructor variant: `f_7005239d80` then global`+0x390`+... | C |
| `0x7004db2668` | linkage procedure lifecycle: `f_700523a440`, then `f_7005239db0` and `f_7005239e20` on two zeroed pairs | I |
| `0x7004db26b4` | thin wrapper: makes the single call `f_7005239db0` and returns its result | I |
| `0x7004db26d8` | linkage step: checks the diag flag and either tail-dispatches via `x4` or calls the error helper, t... | I |
| `0x7004db2734` | continuation of the linkage step: same diag check, tail dispatch through vtable`+0x50` or `f_7004db2778` | I |
| `0x7004db2778` | assembles the linkage request: strlen of the argument, size computation, then the async virtual c... | I |
| `0x7004db2870` | `nn::account::NintendoAccountApplicationAuthorizationProcedure` constructor: `f_7005239d60` then glob... | C |
| `0x7004db28a0` | `nn::account::NintendoAccountApplicationAuthorizationProcedure` constructor variant: `f_7005239d70` t... | C |
| `0x7004db28d0` | `nn::account::NintendoAccountApplicationAuthorizationProcedure` constructor variant: `f_7005239d80` t... | C |
| `0x7004db2900` | application-authorization lifecycle: `f_700523a450`, then `f_7005239db0` and `f_7005239e20` on two zero... | I |
| `0x7004db294c` | thin wrapper around `f_7005239db0` for the application-authorization procedure, returning its result | I |
| `0x7004db2970` | `nn::account::ExternalNetworkServiceAccountIntroducingProcedure` constructor: `f_7005239d60` then glo... | C |
| `0x7004db29a0` | introducing-procedure constructor variant: `f_7005239d70` on `x1+0xa58` then global`+0x3a0+0x10` | C |
| `0x7004db29dc` | `nn::account::ExternalNetworkServiceAccountIntroducingProcedure` constructor variant: `f_7005239d80`... | C |
| `0x7004db2a0c` | introducing-procedure lifecycle: `f_700523a460`, then `f_7005239db0` and `f_7005239e20` on two zeroed p... | I |
| `0x7004db2a58` | thin wrapper around `f_7005239db0` for the introducing procedure, returning its result | I |
| `0x7004db2a7c` | forwards to the introducing-procedure virtual at vtable`+0x70`, tail-calling through it with `x1` to `x3` | I |
| `0x7004db2ab0` | calls the introducing-procedure virtual at vtable`+0x58` with `x1` and the constant `0x21` pushed in a... | I |
| `0x7004db2af0` | calls the introducing-procedure virtual at vtable`+0x60` with an out int at `x29+0x1c` and two stack... | I |
| `0x7004db2b64` | calls the introducing-procedure virtual at vtable`+0x68` with an out int and the two stack argument... | I |
| `0x7004db2bd8` | tail-forwards to the introducing-procedure virtual at vtable`+0x48` with the second argument from `x1` | I |
| `0x7004db2c04` | tail-forwards to the introducing-procedure virtual at vtable`+0x50` with the second argument from `x1` | I |
| `0x7004db2c30` | `nn::account::UserRegistrationProcedure` constructor: `f_7005239d60` then global`+0x3a8+0x10` | C |
| `0x7004db2c60` | `nn::account::UserRegistrationProcedure` constructor variant: `f_7005239d70` on `x1+0xa58` then global+... | C |
| `0x7004db2c9c` | `nn::account::UserRegistrationProcedure` constructor variant: `f_7005239d80` then global`+0x3a8+0x10` | C |
| `0x7004db2ccc` | `nn::account::UserRegistrationProcedure` constructor: zeroes two 16-byte stack temporaries, then ca... | C |
| `0x7004db2d18` | thin wrapper: saves `x19`, calls the `nn::account::detail` helper `f_7005239db0` and returns its `x0` unc... | C |
| `0x7004db2d3c` | dispatches virtual slot `+0x58` on the object from `f_7005239dc0`, passing a `0x21`-tagged stack pair | I |
| `0x7004db2d7c` | queries virtual slot `+0x60` on the `f_7005239dc0` object with a zeroed stack int as the out-parameter | I |
| `0x7004db2df0` | queries virtual slot `+0x68` on the `f_7005239dc0` object, zeroing a stack int first | I |
| `0x7004db2e64` | tail-forwards to virtual slot `+0x48`: loads [vtable`+0x48`] and musttail-dispatches with `x1` and `x2` i... | I |
| `0x7004db2e90` | tail-forwards to virtual slot `+0x50`, musttail, keeping `x1` and `x2` for the callee | I |
| `0x7004db2ebc` | calls virtual slot `+0x70` and turns a failing result into an exception via the `nn::account::AsyncC`... | C |
| `0x7004db2f64` | calls virtual slot `+0x78` and on failure raises through `nn::diag::detail` before tail-calling f_700... | C |
| `0x7004db2fa8` | stores [`f_7005239d60`()`+0x3b0`]`+0x10` into the caller's out pointer, handing out a singleton member | I |
| `0x7004db2fd8` | same `+0x3b0` member handout, with `x1` biased by `+0xa58` before the `f_7005239d70` call | I |
| `0x7004db3014` | handout of the [`f_7005239d80`()`+0x3b0`]`+0x10` member into the caller's pointer | I |
| `0x7004db3044` | `nn::account::UserCreationProcedure` constructor: clears two 16-byte stack temporaries, calls f_700... | C |
| `0x7004db3090` | second thin wrapper of the same shape: call `f_7005239db0` (`nn::account::detail`) and return | C |
| `0x7004db30b4` | calls a virtual slot with a stack argument block and rethrows a failure through the `nn::account::`... | C |
| `0x7004db3178` | calls virtual slot `+0x90` with a byte out-parameter and aborts via `nn::diag::detail` when the resul... | C |
| `0x7004db31bc` | dispatches virtual slot `+0x58` with a `0x21`-tagged stack pair on the `f_7005239dc0` object | I |
| `0x7004db31fc` | calls virtual slot `+0x60` with a zeroed stack int out-parameter, 116-byte body | I |
| `0x7004db3270` | calls virtual slot `+0x68` with a zeroed stack int out-parameter on the `f_7005239dc0` object | I |
| `0x7004db32e4` | musttail forward to virtual slot `+0x48`, keeping `x1` and `x2` for the callee | I |
| `0x7004db3310` | musttail forward to virtual slot `+0x50` on the `f_7005239dc0` object | I |
| `0x7004db333c` | calls virtual slot `+0x98`, then raises `nn::account::AsyncContext` on failure (`f_7005239dd0`/e0/f0) | C |
| `0x7004db33e4` | returns the 16-byte value produced by virtual slot `+0x88` through the caller's out pointer | I |
| `0x7004db343c` | calls a virtual method with two stack arguments and converts a bad result into an `nn::account::As`... | C |
| `0x7004db3508` | second two-stack-argument virtual call that raises `nn::account::AsyncContext`; 204-byte twin of 0x... | C |
| `0x7004db35d4` | calls virtual slot `+0x78`; on failure it runs the destroy path `f_7004db3618` and re-raises | C |
| `0x7004db3618` | destroy path: calls `f_7005239e20` (`nn::account::detail`) then tail-calls operator delete | C |
| `0x7004db363c` | deleting destructor: call `f_7005239e20` then tail-call operator delete on the object | C |
| `0x7004db3660` | third copy of the `f_7005239e20` plus operator delete destructor tail | C |
| `0x7004db3684` | fourth copy of the detail-destroy then operator delete tail, 36 bytes | C |
| `0x7004db36a8` | destroy tail like its four siblings, with one unreachable trap site; 40 bytes | C |
| `0x7004db36d0` | `nn::account::SetPinCode:` substitutes the default PIN string at `+0x72b` when `x1` is null, strlen's i... | C |
| `0x7004db3750` | `nn::account::GetPinCodeLength:` calls virtual slot `+0x108` with a stack int out-parameter and retur... | C |
| `0x7004db37a0` | `nn::account::GetPinCode:` calls virtual slot `+0x110` with a stack buffer pair and returns code plus... | C |
| `0x7004db3810` | `nn::account::GetPinCodeErrorCount:` calls virtual slot `+0x1c8` and reads back the counter; three tr... | C |
| `0x7004db3870` | `nn::account::ResetPinCodeErrorCount:` calls virtual slot `+0x1d0` and rethrows via `nn::diag::detail`... | C |
| `0x7004db38b0` | `nn::account::IncrementPinCodeErrorCount:` calls virtual slot `+0x1d8`, aborts via `nn::diag::detail` a... | C |
| `0x7004db38f0` | `nn::account::SetStartPenaltyTime:` memcpy's the `0xd0`-byte struct, then calls virtual slot `+0x1e0` | C |
| `0x7004db3950` | `nn::account::GetStartPenaltyTime:` zero-fills a large stack result, queries it and memcpy's it out | C |
| `0x7004db39f4` | swaps the `ProfileEditor` state blocks at `+0x8`, `+0x18` ... `+0x58` and `+0x68` between `x0` and `x1` | C |
| `0x7004db3b40` | `ProfileEditor` constructor: writes the vtable at `+0x0`, copies the `x1` pair to `+0x8` and `x2` to `+0x18`,... | C |
| `0x7004db3b8c` | calls virtual slot `+0x30` on the sub-object at `+0x18` and stores the resulting 8 bytes at `x19+0x0` | I |
| `0x7004db3bd8` | same sub-object query, but on virtual slot `+0x40` of the object at `[x0+0x18]` | I |
| `0x7004db3c24` | default-initialises the `ProfileEditor` body: stores the vtable and zeroes `+0x10` through `+0xd0` | C |
| `0x7004db3c6c` | `ProfileEditor` move constructor: copies `x1`'s members into `x0` then clears each moved-from member in `x1` | C |
| `0x7004db3d24` | `ProfileEditor` destructor: reinstalls the vtable and tail-dispatches the `+0x18` sub-object's virtua... | C |
| `0x7004db3d4c` | deleting destructor for `nn::account::ProfileEditor:` `f_700523a160` then tail operator delete | C |
| `0x7004db3d70` | large `ProfileEditor` routine with a `0x180`-byte frame: zeroes its locals, calls `f_700523a490` then d... | C |
| `0x7004db3f18` | tail-dispatches virtual slot `+0x20` with the members at `+0x20` and `+0x58` as the two arguments | I |
| `0x7004db3f34` | compares the 16-byte members at `+0x20` and `+0x8` and returns 1 when equal, 0 otherwise | I |
| `0x7004db3f4c` | returns the 64-bit member at `+0x30` | I |
| `0x7004db3f54` | strncpy's the `0x20`-byte string member at `x0+0x38` out and NUL-terminates at `+0x20` | C |
| `0x7004db3f84` | copies five 16-byte member blocks from `x0+0x58`..`+0xc8` into `x1+0x0`..`+0x70` | I |
| `0x7004db3fc8` | calls virtual slot `+0x50` on the `+0x18` sub-object, aborts via `nn::diag::detail`, then tail-calls f_... | C |
| `0x7004db401c` | forwards a non-null `x2`/`x3` pair to virtual slot `+0x38` of the sub-object at `+0x18` | I |
| `0x7004db40b4` | the same non-null-pair forward, but into virtual slot `+0x48` of the sub-object at `+0x18` | I |
| `0x7004db414c` | tail-calls strncpy to write `0x20` bytes into the string member at `+0x38` | C |
| `0x7004db4158` | reverse copy: five 16-byte blocks from `x1+0x0`..`+0x70` into the members at `x0+0x58`..`+0xc8` | I |
| `0x7004db419c` | tail-dispatches virtual slot `+0x60` with the members at `+0x20` and `+0x58` | I |
| `0x7004db41b8` | calls virtual slot `+0x68` on the sub-object at `+0x18`, passing the `x1`/`x2` pair on the stack | I |
| `0x7004db41fc` | calls virtual slot `+0x70` on the sub-object at `+0x18` with the `x1`/`x2` pair on the stack | I |
| `0x7004db4240` | `nn::account::detail` routine: locks the mutex at object`+0xb2c`, reads the state at `+0xb28` and uses... | C |
| `0x7004db43d0` | reference-counts the `+0xb28` container under its mutex and runs the teardown when the count reache... | C |
| `0x7004db44a0` | same `+0xb28` count path, dispatching `f_700523a4f0` at zero and unlocking via `nn::os::SdkMutexType` | C |
| `0x7004db4530` | third `+0xb28` release variant: calls `f_700523a500` when the count hits zero, then unlocks | I |
| `0x7004db45c0` | fourth `+0xb28` release variant, this one dispatching `f_700523a510` before the unlock | I |
| `0x7004db4650` | fifth `+0xb28` release variant, calling `f_700523a520` when the counter reaches zero | I |
| `0x7004db46e0` | sixth `+0xb28` variant: calls `f_700523a530` on the zero branch before unlocking | I |
| `0x7004db4770` | seventh `+0xb28` variant: calls `f_700523a540` and ends in a musttail unlock (one trap site) | I |
| `0x7004db47f0` | decrement path for the `+0xb28` counter: subtracts 1, calls `f_700523a550` at zero and frees via f_70... | I |
| `0x7004db4870` | returns whether the counter at object`+0xb28` is nonzero, read under its mutex | I |
| `0x7004db48c0` | copies `0x18` bytes from object`+0x8f0` into the caller's buffer | I |
| `0x7004db48e0` | forwards to the `nn::account::detail` helper `f_700523a560` on the sub-object at `+0x908` | C |
| `0x7004db48f0` | forwards to the detail helper `f_700523a4b0` on the sub-object at `+0x908` | C |
| `0x7004db4900` | forwards to the detail helper `f_700523a570` on the sub-object at `+0x908` | C |
| `0x7004db4910` | forwards to the detail helper `f_700523a580` on the sub-object at `+0x908` | C |
| `0x7004db4920` | forwards to the detail helper `f_700523a590` on the sub-object at `+0x908` | C |
| `0x7004db4930` | vtable slot 33: fetches [`f_700523a5a0`()`+0x3c0`], adds `0x2b8` to `x2` and tail-calls `f_7004c005c0` | I |
| `0x7004db496c` | constructs the `nn::account::detail` object: creates its exp heap, initialises the condvar and mute... | C |
| `0x7004db4af4` | locks the object mutex, destroys the owned sub-object through virtual slot `+0x8` and unlocks | C |
| `0x7004db4b88` | same virtual `+0x8` destroy under the object mutex, but returning `x0` instead of tail-unlocking | I |
| `0x7004db4bfc` | opens the "`acc:u0`" service: calls `f_700523a5b0` with the object at `+0x8` and the name at `+0xb83` | C |
| `0x7004db4c40` | one account-service `nn::sf::hipc` round trip: builds the request under `LockMutex` and allocates fro... | C |
| `0x7004db4dc8` | opens the "`acc:u1`" service on the member at `+0x10` via `f_700523a5c0` | C |
| `0x7004db4e0c` | second account-service command path: same `nn::sf::hipc` lock and allocate shape, tail-calling f_70... | C |
| `0x7004db4f94` | opens the "`acc:su`" service on the member at `+0x20` through `f_700523a5d0` | C |
| `0x7004db4fdc` | account-status command path over `nn::sf::hipc`, tail-calling `f_7004db5164` for the service name | C |
| `0x7004db5164` | opens "`acc:e:u1`" on the member at `+0x10` via `f_700523a5c0` | C |
| `0x7004db51a8` | opens "`acc:e:u2`" on the member at `+0x18` via `f_700523a5e0` | C |
| `0x7004db51f0` | extended-error account command path over `nn::sf::hipc`, tail-calling `f_7004db5378` | C |
| `0x7004db5378` | opens "`acc:e:su`" on the member at `+0x20` via `f_700523a5d0` | C |
| `0x7004db53c0` | moves the pointer at `x1+0x0` into `x0`'s `+0x0`, `+0x10` and `+0x18` slots, clears `x1` and returns 0 | I |
| `0x7004db53dc` | returns the 64-bit member at `+0x0` | I |
| `0x7004db53e4` | returns the 64-bit member at `+0x8` | I |
| `0x7004db53ec` | returns the 64-bit member at `+0x10` | I |
| `0x7004db53f4` | returns the 64-bit member at `+0x18` | I |
| `0x7004db53fc` | returns the 64-bit member at `+0x20` | I |
| `0x7004db5404` | tail-forwards to `nn::sf::impl` `f_7005232ba0` on the member at `+0x28` | C |
| `0x7004db540c` | if the `+0x28` handle is live, releases it via `f_7004cc4130` and frees it to the exp heap under the... | C |
| `0x7004db5478` | returns the address of the member at `+0x20`; 7 lines, a single add | I |
| `0x7004db5480` | tail-calls `f_7004cccdf4` with the member at `+0x8` and selector 0 | I |
| `0x7004db548c` | tail-calls the hipc dispatch core `f_7004db59bc` with command index 1 on the member at `+0x8` | I |
| `0x7004db5498` | passes the `x1` buffer to the two-buffer hipc core `f_7004db5b10` as command 2, size decoded from the... | I |
| `0x7004db54b0` | same ROR-60 size decode, command index 3 into `f_7004db5b10` | I |
| `0x7004db54c8` | tail-calls `f_7004db5cd8` with selector 4 on the member at `+0x8` | I |
| `0x7004db54d4` | gets a reply buffer from `f_7004db5e18`, issues the call through `f_7004dae20c` and returns error 0x1... | I |
| `0x7004db5570` | tail-calls `f_7004db64f4` with command index 6 on the member at `+0x8` | I |
| `0x7004db557c` | tail-calls `f_7004db664c` with command index `0x32` | I |
| `0x7004db5588` | tail-calls `f_7004db67a0` with command `0x33` and the `x2` flag reduced to one bit | I |
| `0x7004db5598` | tail-calls `f_7004db68f0` with command `0x34`, a one-bit `x2` flag and `x3` forwarded | I |
| `0x7004db55ac` | allocates via `f_7004db6a48`, runs `f_7004cc4da4` and returns the `0x160a` error after freeing the buffer | I |
| `0x7004db5638` | tail-calls `f_7004cc4c68` with value `0x64` on the member at `+0x8` | I |
| `0x7004db5644` | buffer-in wrapper: `f_7004db6b88` then `f_7004dae20c`, cleaning the out-parameter and returning `0x160`... | I |
| `0x7004db56e0` | buffer-in wrapper around `f_7004db6eec` and `f_7004cc4da4` with a `0x160a` failure return | I |
| `0x7004db576c` | repeat of the `f_7004db6eec` plus `f_7004cc4da4` wrapper for a second command, same `0x160a` error | I |
| `0x7004db57f8` | passes the `x2` buffer to `f_7004db7b98` as command `0x6e` | I |
| `0x7004db580c` | tail-calls `f_7004cd3fcc` with value `0x6f` on the member at `+0x8` | I |
| `0x7004db5818` | wrapper that keeps `x3` as the out-pointer, runs `f_7004db7f94` then `f_7004db7d80` and frees on the 0x... | I |
| `0x7004db58bc` | third use of the `f_7004db6b88` plus `f_7004dae20c` buffer wrapper, 156-byte body | I |
| `0x7004db5958` | two-buffer hipc call `f_7004db5b10` with command `0x83` | I |
| `0x7004db5970` | tail-calls `f_7004cc4c68` with value `0x8c` | I |
| `0x7004db597c` | two-buffer hipc call with command `0x8d` | I |
| `0x7004db5994` | tail-calls `f_7004cc8e34` with selector `0x96` | I |
| `0x7004db59a0` | tail-calls `f_7004cc4c68` with value `0xa0` | I |
| `0x7004db59ac` | returns the address of the member at `+0x8`; 7 lines, one add | I |
| `0x7004db59b4` | recovers the enclosing object from a sub-object pointer: returns `x0-0x18` | I |
| `0x7004db59bc` | core `nn::sf::hipc` request: sends the command word at `[x0+0x10]` over the session at `[x0+0x8]` with... | C |
| `0x7004db5b10` | two-buffer `nn::sf::hipc` request core: adds `f_7004c9a0f0` as the second buffer; 14 call sites | C |
| `0x7004db5cd8` | hipc request core that passes `x2` to `f_7004c9a81c`; 18 call sites | C |
| `0x7004db5e18` | allocates a reply buffer from the `nn::lmem` exp heap under the lock at object`+0xa88`, returning 0 w... | C |
| `0x7004db5ec0` | tail-forwards to `nn::sf::impl` `f_7005232ba0` at the member `+0x28` | C |
| `0x7004db5ec8` | releases the live `+0x28` handle via `f_7004cc4130` and frees it to the exp heap under the mutex | C |
| `0x7004db5f34` | returns the address of the member at `+0x20` | I |
| `0x7004db5f3c` | tail-calls `f_7004db5fc0` with command `0x80` and a zero fourth argument | I |
| `0x7004db5f4c` | tail-calls `f_7004db61b8` with selector 1 | I |
| `0x7004db5f58` | tail-calls `f_7004cccdf4` with value 0xa | I |
| `0x7004db5f64` | passes the `x2` buffer to `f_7004db630c` as command 0xb | I |
| `0x7004db5f78` | tail-calls `f_7004cccdf4` with value `0x14` | I |
| `0x7004db5f84` | passes the `x2` buffer to `f_7004db630c` as command `0x15` | I |
| `0x7004db5f98` | tail-calls `f_7004db5cd8` with selector `0x1e` | I |
| `0x7004db5fa4` | tail-calls `f_7004db5cd8` with selector `0x28` | I |
| `0x7004db5fb0` | returns the member address at `+0x8` | I |
| `0x7004db5fb8` | subtracts `0x18` to recover the owning object | I |
| `0x7004db5fc0` | wide `nn::sf::hipc` command wrapper with four buffered arguments; 504 bytes, 138 generated lines | C |
| `0x7004db61b8` | hipc request core that forwards `x2` to `f_7004c9a81c`; 340 bytes, two call sites | C |
| `0x7004db630c` | `nn::sf::hipc` command wrapper selected by the `x4` index; 488 bytes and 35 call sites | C |
| `0x7004db64f4` | hipc command wrapper taking the `x3` index; 344 bytes, four call sites | C |
| `0x7004db664c` | hipc command wrapper like `0x7004db64f4` but for another command; same `x3` index and 95 lines | C |
| `0x7004db67a0` | hipc wrapper that also forwards the one-bit `x2` flag; 336 bytes | C |
| `0x7004db68f0` | hipc wrapper forwarding the one-bit `x2` flag, `x3` and the command index in `x4` | C |
| `0x7004db6a48` | gets a reply buffer from the `nn::lmem` exp heap under the lock at object`+0xa88`; eight callers | C |
| `0x7004db6af0` | forwards to `nn::sf::impl` `f_7005232ba0` at offset `+0x28` as a tail call | C |
| `0x7004db6af8` | releases the `+0x28` handle through `f_7004cc4130` and frees it to the exp heap under the mutex | C |
| `0x7004db6b64` | returns the member address at `+0x20` | I |
| `0x7004db6b6c` | tail-calls `f_7004cc637c` with the constant `0x3e7` (999) | I |
| `0x7004db6b78` | returns the member address at `+0x8` | I |
| `0x7004db6b80` | subtracts `0x18` from `x0` to recover the owning object | I |
| `0x7004db6b88` | exp-heap allocation helper under the lock at object`+0xa88`, used by two wrappers | C |
| `0x7004db6c30` | `nn::sf::impl` `f_7005232ba0` tail-forward at `+0x28` | C |
| `0x7004db6c38` | third copy of the release-and-free of the `+0x28` handle under the mutex | C |
| `0x7004db6ca4` | returns the member address at `+0x20` with a single add | I |
| `0x7004db6cac` | tail-calls `f_7004cc637c` with value 0 | I |
| `0x7004db6cb8` | tail-calls `f_7004cc65d8` with value 1 | I |
| `0x7004db6cc4` | buffer-in wrapper: `f_7004db6eec` then `f_7004cc4da4`, returning `0x160a` on the error path | I |
| `0x7004db6d50` | passes the `x2` buffer to `f_7004db630c` as command 3 | I |
| `0x7004db6d64` | passes the `x2` buffer to `f_7004db630c` as command 4 | I |
| `0x7004db6d78` | six-argument hipc wrapper: `x3` = `0x68` and `x6` = `0x82` into `f_7004db7050` | I |
| `0x7004db6d8c` | wrapper that keeps `x4`, allocates through `f_7004db7510`, runs `f_7004db7250` and frees on the `0x160a`... | I |
| `0x7004db6e44` | tail-calls `f_7004cc637c` with value `0xa0` | I |
| `0x7004db6e50` | buffer-in wrapper around `f_7004db7a28` and `f_7004cc4da4` with the `0x160a` error | I |
| `0x7004db6edc` | returns the member address at `+0x8` with no other operation | I |
| `0x7004db6ee4` | returns `x0-0x18` to recover the owning object | I |
| `0x7004db6eec` | busiest allocation helper here (57 callers): locks object`+0xa88`, allocates from the exp heap, unl... | C |
| `0x7004db6f94` | tail call into `nn::sf::impl` `f_7005232ba0` with `x0` biased to `+0x28` | C |
| `0x7004db6f9c` | releases the `+0x28` handle and returns it to the exp heap under the mutex | C |
| `0x7004db7008` | returns the member address at `+0x20` | I |
| `0x7004db7010` | tail-calls `f_7004cd2f80` with selector 0 | I |
| `0x7004db701c` | tail-calls `f_7004cc637c` with value 1 | I |
| `0x7004db7028` | tail-calls `f_7004cc8e34` with selector 2 | I |
| `0x7004db7034` | tail-calls `f_7004cc637c` with value 3 | I |
| `0x7004db7040` | returns the address of the member at `+0x8` | I |
| `0x7004db7048` | recovers the enclosing object by subtracting `0x18` | I |
| `0x7004db7050` | hipc command wrapper taking six arguments, its command index in `x6`; 512-byte body | C |
| `0x7004db7250` | largest wrapper in the batch (704 bytes, 192 lines): six arguments, strings name a C++ proxy-filt... | C |
| `0x7004db7510` | exp-heap allocation helper under the lock at object`+0xa88`; three callers | C |
| `0x7004db75b8` | advances `x0` by `0x28` and tail-calls `nn::sf::impl` `f_7005232ba0` | C |
| `0x7004db75c0` | releases and frees the `+0x28` handle (`f_7004cc4130` plus `FreeToExpHeap`) under the mutex | C |
| `0x7004db762c` | returns the member address at `+0x20` | I |
| `0x7004db7634` | tail-calls `f_7004db7720` with selector 0 | I |
| `0x7004db7640` | buffer-in wrapper: `f_7004db6eec` then `f_7004cc4da4`, returning `0x160a` on failure | I |
| `0x7004db76cc` | tail-calls `f_7004cc8e34` with selector `0x13` | I |
| `0x7004db76d8` | passes the `x2` buffer to `f_7004db630c` as command `0x14` | I |
| `0x7004db76ec` | passes the `x2` buffer to `f_7004db630c` as command `0x15`, a second site for that command | I |
| `0x7004db7700` | tail-calls `f_7004db7860` with command `0x16` and `x2` = `0x80` | I |
| `0x7004db7710` | returns the address of `+0x8` | I |
| `0x7004db7718` | subtracts `0x18` to get back to the owner object | I |
| `0x7004db7720` | hipc request core that forwards `x2` to `f_7004c9a81c`; 320 bytes, ten call sites | C |
| `0x7004db7860` | hipc command wrapper taking the `x3` index; 456 bytes, one call site (`0x7004db7700`) | C |
| `0x7004db7a28` | exp-heap allocation helper under the lock at object`+0xa88`; one caller | C |
| `0x7004db7ad0` | adds `0x28` and tail-calls `nn::sf::impl` `f_7005232ba0` | C |
| `0x7004db7ad8` | `nn::sf::impl` teardown: tests the flag at this`+0x28`, releases the `ExclusiveObjectE` object, frees t... | C |
| `0x7004db7b44` | returns this`+0x20`, the address of a member sub-object; no memory access | I |
| `0x7004db7b4c` | tailcall thunk: passes this`+0x8` with selector 0 to `f_7004cd2f80` | I |
| `0x7004db7b58` | tailcall thunk: passes this`+0x8` with index 1 to `f_7004cc637c` | I |
| `0x7004db7b64` | tailcall thunk: passes this`+0x8` with index 2 to `f_7004cc8e34` | I |
| `0x7004db7b70` | tailcall thunk: passes this`+0x8` with index 3 to `f_7004cc637c` | I |
| `0x7004db7b7c` | tailcall thunk: passes this`+0x8` with index `0x64` to `f_7004cccdf4` | I |
| `0x7004db7b88` | returns this`+0x8`, the base of the member sub-object at offset 8 | I |
| `0x7004db7b90` | adjustor: returns this`-0x18`, walking a sub-object pointer back to the enclosing object | I |
| `0x7004db7b98` | `nn::sf` hipc/cmif marshaller: takes the session at this`+0x8` and the command word at this`+0x10`, mar... | C |
| `0x7004db7d80` | `nn::sf` hipc/cmif marshaller that unmarshals the reply and closes the native handle with `nn::os::C`... | C |
| `0x7004db7f94` | allocation helper: null-checks this`+0x8`, then locks the heap mutex at `+0xa88` and allocates from t... | C |
| `0x7004db803c` | adjustor thunk into the `nn::sf::impl` vtable slot of the sub-object at this`+0x28` | C |
| `0x7004db8044` | teardown of the `nn::sf::impl` sub-object at this`+0x28`: release `ExclusiveObjectE`, free to exp heap,... | C |
| `0x7004db80b0` | returns this`+0x20`, an adjustor to the member sub-object at offset `0x20` | I |
| `0x7004db80b8` | tailcall thunk: passes this`+0x8` and selector 0 to `f_7004db7720` | I |
| `0x7004db80c4` | tailcall thunk: passes this`+0x8` and property id 0xc to `f_7004cc65d8` | I |
| `0x7004db80d0` | tailcall thunk: passes this`+0x8` and property id 0xd to `f_7004cc65d8` | I |
| `0x7004db80dc` | thunk: loads the pair `x8`,`x2` from `[x1]` and forwards this`+0x8` with id 0xe to `f_7004db5b10` | I |
| `0x7004db80f0` | thunk: loads the pair `x8`,`x3` from `[x2]` and forwards this`+0x8` with id 0xf to `f_7004db630c` | I |
| `0x7004db8104` | thunk: loads the pair `x8`,`x3` from `[x2]` and forwards this`+0x8` with id `0x10` to `f_7004db630c` | I |
| `0x7004db8118` | thunk: loads the pair `x8`,`x3` from `[x2]` and forwards this`+0x8` with id `0x15` to `f_7004db630c` | I |
| `0x7004db812c` | pointer adjustor returning this`+0x8`, the base sub-object | I |
| `0x7004db8134` | adjustor returning this`-0x18`, a sub-object pointer downcast to the outer object | I |
| `0x7004db813c` | tailcall into the `nn::sf::impl` slot of the sub-object at this`+0x28` | C |
| `0x7004db8144` | destructor path for this`+0x28`: release the `ExclusiveObjectE` holder, free to the exp heap, unlock... | C |
| `0x7004db81b0` | returns this`+0x20`, adjustor to the member at offset `0x20` | I |
| `0x7004db81b8` | tailcall thunk: this`+0x8` with selector 0 to `f_7004cccdf4` | I |
| `0x7004db81c4` | tailcall thunk: this`+0x8` with id 1 to `f_7004db59bc` | I |
| `0x7004db81d0` | thunk: untags `x1`'s word (ROR 60, mask `0xfffffffffffffff0`) and forwards it with id 2 to `f_7004db5b10` | I |
| `0x7004db81e8` | thunk: untags `x1`'s word and forwards it with id 3 to `f_7004db5b10` | I |
| `0x7004db8200` | tailcall thunk: this`+0x8` with selector 4 to `f_7004db5cd8` | I |
| `0x7004db820c` | getter wrapper: zeroes an out slot at `x29+0x18`, calls `f_7004db5e18`, and on an empty reply sets re... | I |
| `0x7004db82a8` | tailcall thunk: this`+0x8` with id 6 to `f_7004db64f4` | I |
| `0x7004db82b4` | tailcall thunk: this`+0x8` with id `0x32` to `f_7004db664c` | I |
| `0x7004db82c0` | thunk: narrows `x2` to a bool and forwards this`+0x8` with id `0x33` to `f_7004db67a0` | I |
| `0x7004db82d0` | thunk: masks `x2` to a bool and forwards this`+0x8`, `x3` and id `0x34` to `f_7004db68f0` | I |
| `0x7004db82e4` | wrapper: calls `f_7004db6a48` with an out slot at `x29-0x8` and builds a result object via `f_7004cc4d`... | I |
| `0x7004db8370` | wrapper: allocates through `f_7004db8a18` into a slot at `x29-0x8` and returns an error object from f... | I |
| `0x7004db83fc` | 43-line wrapper: `f_7004db8a18` fills the slot at `x29-0x8`, `f_7004db8a18`'s caller falls back to f_70... | I |
| `0x7004db8488` | getter wrapper: stashes the reply in `x29+0x18` via `f_7004db8b58` and converts it with `f_7004dae20c` | I |
| `0x7004db8524` | wrapper: fills the out slot at `x29-0x8` with `f_7004db8a18` and builds the error object with f_7004c... | I |
| `0x7004db85b0` | vtable wrapper over `f_7004db8a18` with the `f_7004cc4da4` error builder and code `0x160a` | I |
| `0x7004db863c` | wrapper: calls the request starter `f_7004db6eec` then the 175-line marshaller `f_7004dba810` with th... | I |
| `0x7004db86e4` | wrapper: `f_7004db8a18` fills the slot at `x29-0x8`, the error object comes from `f_7004cc4da4` with co... | I |
| `0x7004db8770` | thunk: loads `x8`,`x4` from `[x3]` and forwards this`+0x8` with id `0x6e` to `f_7004dbaa90` | I |
| `0x7004db8784` | tailcall thunk: this`+0x8` with id `0x6f` to the 93-line marshaller `f_7004dbac84` | I |
| `0x7004db8790` | thunk: forwards this`+0x8` with id `0x70` and the word pair loaded from `[x2]` to `f_7004dbadd4` | I |
| `0x7004db87ac` | tailcall thunk: this`+0x8` with id `0x71` to `f_7004dbafdc` | I |
| `0x7004db87b8` | thunk: untags `x1`'s word and forwards it with id `0x78` to `f_7004dbb13c` | I |
| `0x7004db87d4` | getter wrapper: fills the out slot at `x29+0x18` via `f_7004db6a48` and converts the result with f_70... | I |
| `0x7004db8870` | thunk: untags `x1`'s word and forwards it with id `0x8c` to `f_7004dbb13c` | I |
| `0x7004db888c` | wrapper over the request starter `f_7004db6eec` with the `f_7004cc4da4` error builder and code `0x160a` | I |
| `0x7004db8918` | tailcall thunk: this`+0x8` with flags `0x801` and id `0x98` to `f_7004dbb310` | I |
| `0x7004db8928` | wrapper: `f_7004db8a18` fills `x29-0x8`, the error object comes from `f_7004cc4da4` with code `0x160a` | I |
| `0x7004db89b4` | tailcall thunk: this`+0x8` with id `0xbf` to `f_7004cc637c` | I |
| `0x7004db89c0` | tailcall thunk: this`+0x8` with id `0x191` to `f_7004dbb4d8` | I |
| `0x7004db89cc` | thunk: forwards this`+0x8`, the pair from `[x2]` and id `0x192` to `f_7004dae558`, the android12NativeHan... | C |
| `0x7004db89e4` | tailcall thunk: this`+0x8` with id `0x3e5` to `f_7004cd3fcc` | I |
| `0x7004db89f0` | tailcall thunk: this`+0x8` with id `0x3e6` to the marshaller `f_7004dbac84` | I |
| `0x7004db89fc` | tailcall thunk: this`+0x8` with id `0x3e7` to the marshaller `f_7004dbac84` | I |
| `0x7004db8a08` | returns this`+0x8`, the sub-object base | I |
| `0x7004db8a10` | adjustor returning this`-0x18`, sub-object back to outer object | I |
| `0x7004db8a18` | shared allocation helper with 18 callers: locks the heap mutex at `+0xa88`, allocates from the exp... | C |
| `0x7004db8ac0` | tailcall through the `nn::sf::impl` vtable of the sub-object at this`+0x28` | C |
| `0x7004db8ac8` | release path for this`+0x28`: `ExclusiveObjectE` holder freed, block returned to the exp heap, mutex... | C |
| `0x7004db8b34` | returns this`+0x20`, a member sub-object address | I |
| `0x7004db8b3c` | tailcall thunk: this`+0x8` with selector 0 to `f_7004cd2f80` | I |
| `0x7004db8b48` | returns this`+0x8` | I |
| `0x7004db8b50` | returns this`-0x18`, backing a sub-object pointer up to its owner | I |
| `0x7004db8b58` | allocation helper: locks the mutex at heap`+0xa88`, allocates from the exp heap and unlocks; 3 callers | C |
| `0x7004db8c00` | `nn::sf::impl` adjustor thunk on the sub-object at this`+0x28` | C |
| `0x7004db8c08` | frees the this`+0x28` `nn::sf::impl` object to the exp heap after releasing its `ExclusiveObjectE` holder | C |
| `0x7004db8c74` | pointer adjustor: this`+0x20` | I |
| `0x7004db8c7c` | tailcall thunk: this`+0x8` with id 0 to `f_7004cc637c` | I |
| `0x7004db8c88` | tailcall thunk: this`+0x8` with property id 1 to `f_7004cc65d8` | I |
| `0x7004db8c94` | wrapper: starts the request with `f_7004db6eec` into `x29-0x8` and reports `0x160a` through `f_7004cc4da4` | I |
| `0x7004db8d20` | thunk: forwards the pair from `[x2]` with this`+0x8` and id 3 to `f_7004db630c` | I |
| `0x7004db8d34` | thunk: forwards the pair from `[x2]` with this`+0x8` and id 4 to `f_7004db630c` | I |
| `0x7004db8d48` | thunk: this`+0x8` with size `0x10` and id `0x64` to the 133-line marshaller `f_7004db93c0` | I |
| `0x7004db8d5c` | wrapper over `f_7004db6eec` with the `f_7004cc4da4` error builder, code `0x160a` | I |
| `0x7004db8de8` | tailcall thunk: this`+0x8` with id `0x6e` to `f_7004db95a8` | I |
| `0x7004db8df4` | tailcall thunk: this`+0x8` with property id `0x6f` to `f_7004cc64a8` | I |
| `0x7004db8e00` | tailcall thunk: this`+0x8` with id `0x71` to `f_7004db95a8` | I |
| `0x7004db8e0c` | tailcall thunk: this`+0x8` with property id `0x78` to `f_7004cc65d8` | I |
| `0x7004db8e18` | tailcall thunk: this`+0x8` with property id `0x79` to `f_7004ccd5c0` | I |
| `0x7004db8e24` | thunk: loads `x4`,`x5` from `[x3]`, then forwards this`+0x8` with size `0x250` and id `0x82` to `f_7004db96f0` | I |
| `0x7004db8e38` | wrapper over `f_7004db6eec` that turns a missing reply into error `0x160a` via `f_7004cc4da4` | I |
| `0x7004db8ec4` | wrapper: keeps `x3` in `x20`, calls `f_7004db6eec` then the 143-line marshaller `f_7004db98f0` | I |
| `0x7004db8f68` | thunk: loads `x8`,`x4` from `[x3]` and forwards this`+0x8` with id `0x85` to `f_7004db9af4` | I |
| `0x7004db8f7c` | wrapper: `f_7004db6eec` fills `x29-0x8`, `f_7004cc4da4` builds the `0x160a` error object | I |
| `0x7004db9008` | another slot of the `f_7004db6eec`/`f_7004db98f0` wrapper: the third argument is saved in `x20` first | I |
| `0x7004db90ac` | thunk: forwards this`+0x8` with size `0x270` and id `0x88` plus the pair from `[x3]` to `f_7004db9ce0` | I |
| `0x7004db90c0` | tailcall thunk: this`+0x8` with id `0x8c` to `f_7004db9ee0` | I |
| `0x7004db90cc` | wrapper over `f_7004db6eec` ending in the `f_7004cc4da4` error object with code `0x160a` | I |
| `0x7004db9158` | third copy of the `f_7004db6eec`/`f_7004db98f0` wrapper; `x3` is forwarded in `x20` | I |
| `0x7004db91fc` | tailcall thunk: this`+0x8` with id `0x8f` to `f_7004dba030` | I |
| `0x7004db9208` | wrapper: saves the 5th argument in `x22`, calls `f_7004db7510` and then the 195-line marshaller f_700... | I |
| `0x7004db92d4` | tailcall thunk: this`+0x8` with id `0xa0` to `f_7004cc637c` | I |
| `0x7004db92e0` | tailcall thunk: this`+0x8` with id `0xa1` to `f_7004cc637c` | I |
| `0x7004db92ec` | wrapper: allocates via `f_7004dba458` and converts the result with `f_7004cd56f8`, `0x160a` on failure | I |
| `0x7004db9390` | thunk: reserves `0x1000` bytes with element size `0x100` and id `0xb4` via `f_7004dba624` | I |
| `0x7004db93b0` | returns this`+0x8` | I |
| `0x7004db93b8` | returns this`-0x18`, sub-object to owner adjustor | I |
| `0x7004db93c0` | `nn::sf` hipc/cmif marshaller: reads the interface at this`+0x8` and the command word at this`+0x10` th... | C |
| `0x7004db95a8` | `nn::sf` hipc/cmif marshaller that keeps the 3rd argument in `x21`; builds the message from this`+0x8`... | C |
| `0x7004db96f0` | `nn::sf` hipc/cmif marshaller with six arguments: the 6th lands in `x22`, the command word is read fr... | C |
| `0x7004db98f0` | `nn::sf` hipc/cmif marshaller: loads the in-struct pointer from `[x2]`, keeps `x4` in `x21` and submits t... | C |
| `0x7004db9af4` | `nn::sf` hipc/cmif marshaller carrying the 5th argument in `x24` and the command word from this`+0x10` | C |
| `0x7004db9ce0` | twin of the six-argument marshaller: `x6` saved in `x22`, command word at this`+0x10`, hipc/cmif dispatch | C |
| `0x7004db9ee0` | `nn::sf` hipc/cmif marshaller: third argument goes to `x22`, command word from this`+0x10`, 3 callers | C |
| `0x7004dba030` | `nn::sf` hipc/cmif marshaller with the 4th argument in `x22` and the command word from this`+0x10` | C |
| `0x7004dba18c` | largest marshaller here (716 bytes): `nn::sf` hipc/cmif dispatch that also consumes a struct pointe... | C |
| `0x7004dba458` | allocation helper: null-checks this`+0x8` then locks the heap mutex at `+0xa88` and allocates from th... | C |
| `0x7004dba500` | `nn::sf::impl` tailcall on the sub-object at this`+0x28` | C |
| `0x7004dba508` | destroys the `nn::sf::impl` object at this`+0x28`: release `ExclusiveObjectE`, free to exp heap, unlock | C |
| `0x7004dba574` | returns this`+0x20`, a member adjustor | I |
| `0x7004dba57c` | wrapper: `f_7004db6eec` with out slot `x29-0x8`, error object from `f_7004cc4da4` with code `0x160a` | I |
| `0x7004dba608` | tailcall thunk: this`+0x8` with selector `0x64` to `f_7004cccdf4` | I |
| `0x7004dba614` | returns this`+0x8` | I |
| `0x7004dba61c` | returns this`-0x18` | I |
| `0x7004dba624` | `nn::sf` hipc/cmif marshaller that spills argument 5 to `sp+0x8` and keeps argument 6 in `x22` before d... | C |
| `0x7004dba810` | `nn::sf` hipc/cmif marshaller with a struct pointer from `[x1]` and the 5th argument in `x25`; 640-byte... | C |
| `0x7004dbaa90` | `nn::sf` hipc/cmif marshaller: 5th argument in `x24`, command word from this`+0x10`, 98 elided ops | C |
| `0x7004dbac84` | most-called marshaller (18 callers): third argument in `x20`, command word from this`+0x10`, dispatch... | C |
| `0x7004dbadd4` | `nn::sf` hipc/cmif marshaller with six arguments, the 6th kept in `x25` and the command word at this+... | C |
| `0x7004dbafdc` | `nn::sf` hipc/cmif marshaller: 4th argument in `x21`, command word from this`+0x10` | C |
| `0x7004dbb13c` | `nn::sf` hipc/cmif marshaller: 4th argument in `x23`, command word at this`+0x10`, six callers | C |
| `0x7004dbb310` | `nn::sf` hipc/cmif marshaller: 3rd argument in `x22`, command word from this`+0x10`, 3 callers | C |
| `0x7004dbb4d8` | `nn::sf` hipc/cmif marshaller: 3rd argument in `x21`, command word from this`+0x10`, six callers | C |
| `0x7004dbb62c` | `nn::sf::impl` adjustor on this`+0x28` | C |
| `0x7004dbb634` | teardown of this`+0x28`: release the `ExclusiveObjectE` holder, return the block to the exp heap, unlock | C |
| `0x7004dbb6a0` | returns this`+0x20` | I |
| `0x7004dbb6a8` | tailcall thunk: this`+0x8` with selector 0 to `f_7004cccdf4` | I |
| `0x7004dbb6b4` | tailcall thunk: this`+0x8` with id 1 to `f_7004db59bc` | I |
| `0x7004dbb6c0` | thunk: untags the word loaded from `[x1]` and forwards it with id 2 to `f_7004db5b10` | I |
| `0x7004dbb6d8` | thunk: untags the word from `[x1]` and forwards it with id 3 to `f_7004db5b10` | I |
| `0x7004dbb6f0` | tailcall thunk: this`+0x8` with selector 4 to `f_7004db5cd8` | I |
| `0x7004dbb6fc` | getter wrapper: out slot at `x29+0x18` via `f_7004db5e18`, then `f_7004dae20c`, error `0x160a` | I |
| `0x7004dbb798` | tailcall thunk: this`+0x8` with id 6 to `f_7004db64f4` | I |
| `0x7004dbb7a4` | tailcall thunk: this`+0x8` with id `0x32` to `f_7004db664c` | I |
| `0x7004dbb7b0` | thunk: masks `x2` to a bool and forwards this`+0x8` with id `0x33` to `f_7004db67a0` | I |
| `0x7004dbb7c0` | thunk: masks `x2` to a bool and forwards this`+0x8`, `x3` and id `0x34` to `f_7004db68f0` | I |
| `0x7004dbb7d4` | wrapper: `f_7004db6a48` fills the slot at `x29-0x8`, `f_7004cc4da4` builds the `0x160a` error | I |
| `0x7004dbb860` | allocation wrapper: `f_7004db8a18` fills `x29-0x8`, `f_7004cc4da4` builds the error object on the empty... | I |
| `0x7004dbb8ec` | same allocation wrapper at another slot: `f_7004db8a18` then `f_7004cc4da4` with code `0x160a` | I |
| `0x7004dbb978` | getter wrapper: `f_7004db8b58` fills `x29+0x18` and `f_7004dae20c` builds the result, `0x160a` on failure | I |
| `0x7004dbba14` | allocation wrapper over `f_7004db8a18` with the `f_7004cc4da4` error builder | I |
| `0x7004dbbaa0` | 43-line allocation wrapper: `f_7004db8a18` fills the slot at `x29-0x8`, `f_7004cc4da4` builds the `0x160`... | I |
| `0x7004dbbb2c` | wrapper: `f_7004db6eec` starts the request and the 175-line marshaller `f_7004dba810` completes it | I |
| `0x7004dbbbd4` | allocation wrapper: `f_7004db8a18` into `x29-0x8` and `f_7004cc4da4` error with `0x160a` | I |
| `0x7004dbbc60` | thunk: loads `x8`,`x4` from `[x3]` and forwards this`+0x8` with id `0x6e` to `f_7004dbaa90` | I |
| `0x7004dbbc74` | tailcall thunk: this`+0x8` with id `0x6f` to `f_7004dbac84` | I |
| `0x7004dbbc80` | thunk: forwards this`+0x8`, the pair from `[x2]` and id `0x70` to `f_7004dbadd4` | I |
| `0x7004dbbc9c` | tailcall thunk: this`+0x8` with id `0x71` to `f_7004dbafdc` | I |
| `0x7004dbbca8` | thunk: untags `x1`'s word and forwards it with id `0x78` to `f_7004dbb13c` | I |
| `0x7004dbbcc4` | getter wrapper: `f_7004db6a48` into `x29+0x18` and the `f_7004cc7990` converter, `0x160a` on an empty reply | I |
| `0x7004dbbd60` | thunk: untags `x1`'s word and forwards it with id `0x8c` to `f_7004dbb13c` | I |
| `0x7004dbbd7c` | wrapper: `f_7004db6eec` into `x29-0x8` then `f_7004cc4da4` to build the `0x160a` error | I |
| `0x7004dbbe08` | tailcall thunk: this`+0x8` with flags `0x801` and id `0x98` to `f_7004dbb310` | I |
| `0x7004dbbe18` | allocation wrapper: `f_7004db8a18` fills `x29-0x8` and `f_7004cc4da4` builds the error | I |
| `0x7004dbbea4` | tailcall thunk: this`+0x8` with id `0xbf` to `f_7004cc637c` | I |
| `0x7004dbbeb0` | tailcall thunk: this`+0x8` with id `0x191` to `f_7004dbb4d8` | I |
| `0x7004dbbebc` | thunk: forwards this`+0x8`, the pair from `[x2]` and id `0x192` to the android12NativeHandleE helper f_... | C |
| `0x7004dbbed4` | tailcall thunk: this`+0x8` with id `0x3e5` to `f_7004cd3fcc` | I |
| `0x7004dbbee0` | tailcall thunk: this`+0x8` with id `0x3e6` to `f_7004dbac84` | I |
| `0x7004dbbeec` | tailcall thunk: this`+0x8` with id `0x3e7` to `f_7004dbac84` | I |
| `0x7004dbbef8` | getter wrapper: `x29+0x18` out slot filled by `f_7004dbc784` then converted by `f_7004dae20c` | I |
| `0x7004dbbf94` | tailcall thunk: this`+0x8` with selector `0xc8` to `f_7004db5cd8` | I |
| `0x7004dbbfa0` | tailcall thunk: this`+0x8` with id `0xc9` to `f_7004cd3fcc` | I |
| `0x7004dbbfac` | tailcall thunk: this`+0x8` with id `0xca` to `f_7004cd3fcc` | I |
| `0x7004dbbfb8` | tailcall thunk: this`+0x8` with id `0xcb` to `f_7004cd3fcc` | I |
| `0x7004dbbfc4` | tailcall thunk: this`+0x8` with the caller's `x2` and id `0xcc` to `f_7004dbcd94` | I |
| `0x7004dbbfd4` | tailcall thunk: this`+0x8` with id `0xce` to `f_7004cd3fcc` | I |
| `0x7004dbbfe0` | wrapper: `f_7004dbcee4` collects the arguments (`x3` saved in `x20`) and the 147-line marshaller f_7004... | I |
| `0x7004dbc084` | wrapper: argument builder `f_7004dbd26c` then `f_7004db7d80`, which closes the native handle after th... | I |
| `0x7004dbc128` | wrapper: saves the 4th argument in `x21`, runs `f_7004dbd26c` and then `f_7004dbe128`, `0x160a` on failure | I |
| `0x7004dbc1dc` | same shape as `0x7004dbc084`: `f_7004dbd26c` then `f_7004db7d80` with `x3` held in `x20` | I |
| `0x7004dbc280` | wrapper: `f_7004dbd26c` then `f_7004dbe128` with `x4` held in `x21` and the reply slot at `x29+0x18` | I |
| `0x7004dbc334` | third copy of the `f_7004dbd26c`/`f_7004dbe128` wrapper: `x21` = `x4`, out slot at `x29+0x18`, error `0x160a` | I |
| `0x7004dbc3e8` | wrapper: `f_7004db6eec` into `x29-0x8` and the `f_7004cc4da4` error object with code `0x160a` | I |
| `0x7004dbc474` | getter wrapper: `f_7004dbe350` fills `x29+0x18`, `f_7004dae20c` converts, `0x160a` when empty | I |
| `0x7004dbc510` | getter wrapper: `f_7004dc07e4` into `x29+0x18` then `f_7004dbfd20`, `0x160a` on an empty reply | I |
| `0x7004dbc5ac` | second copy of the `f_7004dc07e4`/`f_7004dbfd20` getter wrapper with the same `0x160a` error code | I |
| `0x7004dbc648` | wrapper: `f_7004db6a48` fills `x29-0x8` and `f_7004cc4da4` builds the error object | I |
| `0x7004dbc6d4` | thunk: forwards the pair from `[x2]` with this`+0x8` and id `0x190` to the 133-line marshaller `f_7004db`... | I |
| `0x7004dbc6e8` | tailcall thunk: this`+0x8` with id `0x19a` to `f_7004dae750` | I |
| `0x7004dbc6f4` | tailcall thunk: this`+0x8` with id `0x19b` to `f_7004cd3fcc` | I |
| `0x7004dbc700` | tailcall thunk: this`+0x8` with id `0x19c` to `f_7004cd3fcc` | I |
| `0x7004dbc70c` | tailcall thunk: this`+0x8` with size `0xd0` and id `0x1a4` to `f_7004dc0ae4` | I |
| `0x7004dbc720` | tailcall thunk: this`+0x8` with size `0xd0` and id `0x1a5` to `f_7004dc0ccc` | I |
| `0x7004dbc734` | tailcall thunk: this`+0x8` with id `0x384` to `f_7004cce744` | I |
| `0x7004dbc740` | tailcall thunk: this`+0x8` with id `0x385` to `f_7004cce744` | I |
| `0x7004dbc74c` | thunk: untags the word loaded from `[x2]` and forwards this`+0x8` with id `0x386` to `f_7004dc0eac` | I |
| `0x7004dbc768` | tailcall thunk: this`+0x8` with id `0x38e` to `f_7004cc637c` | I |
| `0x7004dbc774` | returns this`+0x8` | I |
| `0x7004dbc77c` | returns this`-0x18` | I |
| `0x7004dbc784` | allocation helper: locks the heap mutex at `+0xa88`, allocates from the exp heap after a null check... | C |
| `0x7004dbc82c` | `nn::sf::impl` tailcall on the sub-object at this`+0x28` | C |
| `0x7004dbc834` | teardown of this`+0x28`: release `ExclusiveObjectE`, free to the exp heap, unlock the mutex | C |
| `0x7004dbc8a0` | returns this`+0x20`: advances the object pointer past its `0x20`-byte header and returns it | I |
| `0x7004dbc8a8` | tail-forwards to `f_7004db5fc0` with field id `0x80` and a zero flag after adjusting this to `+0x8` | I |
| `0x7004dbc8b8` | tail-forwards to `f_7004db61b8` with field id 1 after adjusting this to `+0x8` | I |
| `0x7004dbc8c4` | tail-forwards to `f_7004cccdf4` with field id 0xa after adjusting this to `+0x8` | I |
| `0x7004dbc8d0` | loads a 64-bit value from `x2` and tail-calls the setter `f_7004db630c` with field id 0xb | I |
| `0x7004dbc8e4` | tail-forwards to `f_7004cccdf4` with field id `0x14` after adjusting this to `+0x8` | I |
| `0x7004dbc8f0` | loads a 64-bit value from `x2` and tail-calls the setter `f_7004db630c` with field id `0x15` | I |
| `0x7004dbc904` | tail-forwards to `f_7004db5cd8` with field id `0x1e` after adjusting this to `+0x8` | I |
| `0x7004dbc910` | tail-forwards to `f_7004db5cd8` with field id `0x28` after adjusting this to `+0x8` | I |
| `0x7004dbc91c` | tail-calls `f_7004dbc964` with element size `0x80` and field id `0x64` after adjusting this to `+0x8` | I |
| `0x7004dbc92c` | allocates through `f_7004dbcb70` with element size `0x80`, count from `x3` and field id `0x65` | I |
| `0x7004dbc940` | allocates through `f_7004dbcb70` with element size `0x80`, count from `x3` and field id `0x6e` | I |
| `0x7004dbc954` | returns this`+0x8`, the sub-object base the neighbouring getter/setter thunks use | I |
| `0x7004dbc95c` | returns this`-0x18`: recovers the enclosing object from a member pointer at `+0x18` | I |
| `0x7004dbc964` | `nn::sf` request marshaller: builds the hipc/cmif message for the object at `x0+0x8` and dispatches it | C |
| `0x7004dbcb70` | `nn::sf` six-argument marshaller: packs `x6` and the rest into the hipc/cmif request built around `x0+0x8` | C |
| `0x7004dbcd94` | `nn::sf` marshaller with one argument in `x3`, sent over the hipc/cmif request path | C |
| `0x7004dbcee4` | allocates a node from the allocator's exp heap under its mutex at `x20+0xa88` and returns the pointer | C |
| `0x7004dbcf8c` | adjusts this to `+0x28` and tail-calls the `nn::sf::impl` helper at `f_7005232ba0` | C |
| `0x7004dbcf94` | releases the object-holder entry to the exp heap under the mutex, gated by the `nn::sf::impl` test... | C |
| `0x7004dbd000` | returns the object pointer advanced by `0x20`, the address of the sub-object at offset `0x20` | I |
| `0x7004dbd008` | tail-forwards to `f_7004db7720` with field id 0 after adjusting this to `+0x8` | I |
| `0x7004dbd014` | tail-forwards to `f_7004cc65d8` with field id 0xc after adjusting this to `+0x8` | I |
| `0x7004dbd020` | tail-forwards to `f_7004cc65d8` with field id 0xd after adjusting this to `+0x8` | I |
| `0x7004dbd02c` | passes the 64-bit value at `x1` to the setter `f_7004db5b10` with field id 0xe | I |
| `0x7004dbd040` | loads a 64-bit value from `x2` and tail-calls the setter `f_7004db630c` with field id 0xf | I |
| `0x7004dbd054` | loads a 64-bit value from `x2` and tail-calls the setter `f_7004db630c` with field id `0x10` | I |
| `0x7004dbd068` | loads a 64-bit value from `x2` and tail-calls the setter `f_7004db630c` with field id `0x15` | I |
| `0x7004dbd07c` | tail-forwards to `f_7004db5cd8` with field id `0x64` after adjusting this to `+0x8` | I |
| `0x7004dbd088` | tail-forwards to `f_7004cd3fcc` with field id `0x65` after adjusting this to `+0x8` | I |
| `0x7004dbd094` | runs `f_7004db6eec`, then calls `f_7004cc4da4` on a non-zero handle; null handle stores result `0x160a` | I |
| `0x7004dbd120` | calls `f_7004db6eec` then `f_7004dae20c` through the `x29+0x18` temp, returning `0x160a` on failure | I |
| `0x7004dbd1bc` | tail-calls `f_7004db93c0` with element size `0x10` and field id `0x6e` after adjusting this to `+0x8` | I |
| `0x7004dbd1d0` | calls `f_7004db6eec` then `f_7004cc4da4` when the handle is non-zero; the failure path yields `0x160a` | I |
| `0x7004dbd25c` | returns this`+0x8`, the sub-object base used by the surrounding accessor thunks | I |
| `0x7004dbd264` | returns this`-0x18`, undoing the `+0x18` member offset to reach the object start | I |
| `0x7004dbd26c` | allocates a node from the exp heap under the mutex at `x20+0xa88` and returns the new pointer | C |
| `0x7004dbd314` | forwards to the `nn::sf::impl` helper `f_7005232ba0` with this adjusted to `+0x28` | C |
| `0x7004dbd31c` | frees the object-holder entry to the exp heap under the mutex after the `nn::sf::impl` check at `+0x28` | C |
| `0x7004dbd388` | returns this`+0x20`, the address of the sub-object the caller wants | I |
| `0x7004dbd390` | runs `f_7004db6eec`, then `f_7004cc4da4` on a non-zero handle, else stores result `0x160a` | I |
| `0x7004dbd41c` | tail-calls `f_7004dbd874` with size `0x1000`, count `0x100` and mode 1 after adjusting this to `+0x8` | I |
| `0x7004dbd434` | passes the 64-bit value at `x1` to `f_7004dbda54` with field id 2 | I |
| `0x7004dbd448` | calls `f_7004db6eec` then `f_7004dbdc24` through the `x29+0x18` temp, returning `0x160a` on failure | I |
| `0x7004dbd4e4` | tail-forwards to `f_7004db7720` with field id 0xa after adjusting this to `+0x8` | I |
| `0x7004dbd4f0` | tail-forwards to `f_7004cc65d8` with field id `0x64` after adjusting this to `+0x8` | I |
| `0x7004dbd4fc` | tail-forwards to `f_7004cc65d8` with field id `0x65` after adjusting this to `+0x8` | I |
| `0x7004dbd508` | passes the 64-bit value at `x1` to the setter `f_7004db5b10` with field id `0x66` | I |
| `0x7004dbd51c` | loads a 64-bit value from `x2` and tail-calls `f_7004db630c` with field id `0x67` | I |
| `0x7004dbd530` | loads a 64-bit value from `x2` and tail-calls `f_7004db630c` with field id `0x68` | I |
| `0x7004dbd544` | runs `f_7004db6eec` then `f_7004cc4da4` on a non-zero handle; otherwise yields `0x160a` | I |
| `0x7004dbd5d0` | tail-forwards to `f_7004db5cd8` with field id `0x6f` after adjusting this to `+0x8` | I |
| `0x7004dbd5dc` | calls `f_7004db6eec` then `f_7004dbdc24` on success; the failure path returns `0x160a` | I |
| `0x7004dbd678` | tail-forwards to `f_7004db7720` with field id `0xcd` after adjusting this to `+0x8` | I |
| `0x7004dbd684` | tail-forwards to `f_7004cc8e34` with field id `0xd2` after adjusting this to `+0x8` | I |
| `0x7004dbd690` | runs `f_7004db6eec` then `f_7004cc4da4` on success; null handle gives result `0x160a` | I |
| `0x7004dbd71c` | calls `f_7004db6eec` then `f_7004dbde88` on success, clearing `x29-0x8` and returning `0x160a` on failure | I |
| `0x7004dbd7c0` | second wrapper for `f_7004dbde88`: `f_7004db6eec` first, `0x160a` on a null handle | I |
| `0x7004dbd864` | returns this`+0x8`, the base pointer of the thunk object | I |
| `0x7004dbd86c` | returns this`-0x18`, the enclosing object for a member at `+0x18` | I |
| `0x7004dbd874` | `nn::sf` five-argument marshaller: builds the hipc/cmif message around the object at `x0+0x8` and dis... | C |
| `0x7004dbda54` | `nn::sf` marshaller with one argument in `x3`; ten callers share it and the reply value is copied back | C |
| `0x7004dbdc24` | `nn::sf` marshaller passing `x4` plus the 64-bit value at `x1` through the hipc/cmif request path | C |
| `0x7004dbde88` | largest `nn::sf` marshaller here: five arguments, a payload load from `x1` and six pointer calls in t... | C |
| `0x7004dbe128` | `nn::sf` call that marshals the request and then closes the returned native handle | C |
| `0x7004dbe350` | backing allocator for the object holder: takes the mutex at `x20+0xa88` and carves a node from the... | C |
| `0x7004dbe3f8` | forwards to the `nn::sf::impl` helper at `f_7005232ba0` with this adjusted to `+0x28` | C |
| `0x7004dbe400` | releases the object-holder node to the exp heap under the mutex after the `nn::sf::impl` presence test | C |
| `0x7004dbe46c` | returns this`+0x20`, the sub-object pointer | I |
| `0x7004dbe474` | calls `f_7004cc637c` with index 0 and a zero argument after adjusting this to `+0x8` | I |
| `0x7004dbe480` | tail-forwards to `f_7004cc65d8` with field id 1 after adjusting this to `+0x8` | I |
| `0x7004dbe48c` | runs `f_7004db6eec` then `f_7004cc4da4` on a non-zero handle; a null handle gives result `0x160a` | I |
| `0x7004dbe518` | loads a 64-bit value from `x2` and tail-calls `f_7004db630c` with field id 3 | I |
| `0x7004dbe52c` | loads a 64-bit value from `x2` and tail-calls `f_7004db630c` with field id 4 | I |
| `0x7004dbe540` | tail-calls `f_7004db93c0` with element size `0x10` and field id `0x64` after adjusting this to `+0x8` | I |
| `0x7004dbe554` | calls `f_7004db6eec` then `f_7004cc4da4` on success, clearing `x29-0x8` and yielding `0x160a` otherwise | I |
| `0x7004dbe5e0` | tail-forwards to `f_7004db95a8` with field id `0x6e` after adjusting this to `+0x8` | I |
| `0x7004dbe5ec` | tail-forwards to `f_7004cc64a8` with field id `0x6f` after adjusting this to `+0x8` | I |
| `0x7004dbe5f8` | tail-forwards to `f_7004db95a8` with field id `0x71` after adjusting this to `+0x8` | I |
| `0x7004dbe604` | tail-forwards to `f_7004cc65d8` with field id `0x78` after adjusting this to `+0x8` | I |
| `0x7004dbe610` | tail-forwards to `f_7004ccd5c0` with field id `0x79` after adjusting this to `+0x8` | I |
| `0x7004dbe61c` | allocates through `f_7004db96f0` with element size `0x250`, count from `x3` and field id `0x82` | I |
| `0x7004dbe630` | runs `f_7004db6eec`, then `f_7004cc4da4` if the handle is non-zero; otherwise result `0x160a` | I |
| `0x7004dbe6bc` | calls `f_7004db6eec` then `f_7004db98f0` with `x3`'s argument, returning `0x160a` when the handle is null | I |
| `0x7004dbe760` | passes the 64-bit value at `x3` to `f_7004db9af4` with field id `0x85` | I |
| `0x7004dbe774` | calls `f_7004db6eec` then `f_7004cc4da4` on success, else `0x160a` with the `x29-0x8` slot cleared | I |
| `0x7004dbe800` | second `f_7004db98f0` wrapper: `f_7004db6eec` first, `x3` forwarded, `0x160a` on a null handle | I |
| `0x7004dbe8a4` | allocates through `f_7004db9ce0` with element size `0x270`, count from `x3` and field id `0x88` | I |
| `0x7004dbe8b8` | tail-forwards to `f_7004db9ee0` with field id `0x8c` after adjusting this to `+0x8` | I |
| `0x7004dbe8c4` | runs `f_7004db6eec` then `f_7004cc4da4` on a non-zero handle; a null handle yields `0x160a` | I |
| `0x7004dbe950` | third `f_7004db98f0` wrapper: `f_7004db6eec`, `x3` forwarded, failure returns `0x160a` | I |
| `0x7004dbe9f4` | tail-forwards to `f_7004dba030` with field id `0x8f` after adjusting this to `+0x8` | I |
| `0x7004dbea00` | calls `f_7004db7510` then `f_7004dba18c`, forwarding `x5` and clearing the `x29+0x18` temp; `0x160a` on fai... | I |
| `0x7004dbeacc` | calls `f_7004cc637c` with index `0xa0` after adjusting this to `+0x8` | I |
| `0x7004dbead8` | calls `f_7004cc637c` with index `0xa1` after adjusting this to `+0x8` | I |
| `0x7004dbeae4` | calls `f_7004dba458` then `f_7004cd56f8` on success, returning `0x160a` otherwise | I |
| `0x7004dbeb88` | tail-calls `f_7004dba624` with size `0x1000`, count `0x100`, `x3` forwarded and field id `0xb4` | I |
| `0x7004dbeba8` | tail-forwards to `f_7004cc8e34` with field id `0xc8` after adjusting this to `+0x8` | I |
| `0x7004dbebb4` | runs `f_7004db6eec` then `f_7004cc4da4` on a non-zero handle, else `0x160a` | I |
| `0x7004dbec40` | calls `f_7004db6eec` and then `f_7004cc4da4` when the handle is non-zero; the failure path yields `0x160a` | I |
| `0x7004dbeccc` | calls `f_7004cc637c` with index `0xcb` after adjusting this to `+0x8` | I |
| `0x7004dbecd8` | runs `f_7004db6eec` then `f_7004cc4da4` on success; returns `0x160a` and clears `x29-0x8` on failure | I |
| `0x7004dbed64` | calls `f_7004db6eec`, then `f_7004cc4da4` for a non-zero handle; otherwise result `0x160a` | I |
| `0x7004dbedf0` | runs `f_7004db6eec` then `f_7004cc4da4` on a non-zero handle, returning `0x160a` when it is null | I |
| `0x7004dbee7c` | fourth `f_7004db98f0` wrapper: `f_7004db6eec` then the call with `x3`, `0x160a` on failure | I |
| `0x7004dbef20` | calls `f_7004db6eec` then `f_7004cc4da4` on success, with the `x29-0x8` temp and `0x160a` result on failure | I |
| `0x7004dbefac` | tail-forwards to `f_7004cc8e34` with field id `0xfa` after adjusting this to `+0x8` | I |
| `0x7004dbefb8` | calls `f_7004dbf710` then `f_7004cc4da4` on success; the failure path leaves result `0x160a` | I |
| `0x7004dbf044` | calls `f_7004dbf710` then `f_7004dbfd20` with `x29+0x18` as temp, returning `0x160a` on failure | I |
| `0x7004dbf0e0` | runs `f_7004dbff18` then `f_7004cc4da4` on a non-zero handle; a null handle gives `0x160a` | I |
| `0x7004dbf16c` | calls `f_7004dbff18` then `f_7004dbfd20` through the `x29+0x18` temp, `0x160a` on failure | I |
| `0x7004dbf208` | second `f_7004dbff18` wrapper: calls it, then `f_7004cc4da4` for a live handle, else result `0x160a` | I |
| `0x7004dbf294` | calls `f_7004dbff18` then `f_7004dbfd20` with the `x29+0x18` temp cleared; failure yields `0x160a` | I |
| `0x7004dbf330` | third `f_7004dbfd20` wrapper: `f_7004dbff18` first, temp at `x29+0x18`, `0x160a` on failure | I |
| `0x7004dbf3cc` | tail-calls `f_7004dc01ac` with size `0x1000` and field id `0x122` after adjusting this to `+0x8` | I |
| `0x7004dbf3dc` | runs `f_7004db6eec` then `f_7004cc4da4` on a non-zero handle; a null handle returns `0x160a` | I |
| `0x7004dbf468` | tail-forwards to `f_7004cd4434` with field id `0x190` after adjusting this to `+0x8` | I |
| `0x7004dbf474` | calls `f_7004db6eec` then `f_7004cc7990` with the `x29+0x18` temp, returning `0x160a` on failure | I |
| `0x7004dbf510` | calls `f_7004db6eec` then `f_7004cc4da4` when the handle is live; `0x160a` and a cleared temp otherwise | I |
| `0x7004dbf59c` | passes the 64-bit value at `x3` to `f_7004dc0374` with field id `0x384` | I |
| `0x7004dbf5b0` | calls `f_7004db6eec` then `f_7004dc0568` via the `x29+0x18` temp; failure returns `0x160a` | I |
| `0x7004dbf664` | runs `f_7004db6eec` then `f_7004cc4da4` for a non-zero handle, else result `0x160a` | I |
| `0x7004dbf6f0` | tail-forwards to `f_7004ccc820` with field id `0x3e6`, `x1` passed through, after adjusting this to `+0x8` | I |
| `0x7004dbf700` | returns this`+0x8`, the base offset the neighbouring thunks adjust to | I |
| `0x7004dbf708` | returns this`-0x18`, mapping a member pointer back to its enclosing object | I |
| `0x7004dbf710` | allocates an object-holder node from the exp heap under the mutex at `x20+0xa88`; two callers share it | C |
| `0x7004dbf7b8` | forwards to `f_7005232ba0` (`nn::sf::impl`) with this adjusted to `+0x28` | C |
| `0x7004dbf7c0` | frees the object-holder node to the exp heap under the mutex after the `nn::sf::impl` test at `+0x28` | C |
| `0x7004dbf82c` | returns this`+0x20`, the sub-object the surrounding thunks operate on | I |
| `0x7004dbf834` | calls `f_7004db6eec` then `f_7004cc4da4` on a live handle; a null handle gives `0x160a` | I |
| `0x7004dbf8c0` | tail-calls `f_7004dbd874` with size `0x1000`, count `0x100` and mode 1 | I |
| `0x7004dbf8d8` | passes the 64-bit value at `x1` to `f_7004dbda54` with field id 2 | I |
| `0x7004dbf8ec` | calls `f_7004db6eec` then `f_7004dbdc24` with the `x29+0x18` temp; `0x160a` on failure | I |
| `0x7004dbf988` | tail-forwards to `f_7004db7720` with field id 0xa after adjusting this to `+0x8` | I |
| `0x7004dbf994` | tail-calls `f_7004dba624` with size `0x1000`, count `0x100`, `x3` forwarded and field id `0x64` | I |
| `0x7004dbf9b4` | tail-forwards to `f_7004cc8e34` with field id `0x65` after adjusting this to `+0x8` | I |
| `0x7004dbf9c0` | calls `f_7004db6eec` then `f_7004dbfa88` with the `x29-0x8` temp; failure returns `0x160a` | I |
| `0x7004dbfa78` | returns this`+0x8` with no other work | I |
| `0x7004dbfa80` | returns this`-0x18` with no other work | I |
| `0x7004dbfa88` | `nn::sf` marshaller taking its payload from `x1` and its object from `x0+0x8`, with six pointer calls | C |
| `0x7004dbfd20` | `nn::sf` marshaller with an `x3` argument and an `x1` payload load; eight pointer calls in the dispatch | C |
| `0x7004dbff18` | allocates an object-holder node from the exp heap under the mutex; five callers share it | C |
| `0x7004dbffc0` | forwards to `f_7005232ba0` (`nn::sf::impl`) with this adjusted to `+0x28` | C |
| `0x7004dbffc8` | releases the object-holder node to the exp heap under the mutex when the `nn::sf::impl` test passes | C |

</details>
<details>
<summary><code>0x7004dc0000</code> to <code>0x7004dfffff</code> · 456 functions</summary>

| Address | Role | Tag |
|---|---|---|
| `0x7004dc0034` | returns this`+0x20`, the sub-object handed to the accessor at this offset | I |
| `0x7004dc003c` | calls `f_7004db6eec` then `f_7004cc4da4` on a non-zero handle; failure gives `0x160a` | I |
| `0x7004dc00c8` | tail-calls `f_7004dbd874` with size `0x1000`, count `0x100` and mode 1 | I |
| `0x7004dc00e0` | passes the 64-bit value at `x1` to `f_7004dbda54` with field id 2 | I |
| `0x7004dc00f4` | calls `f_7004db6eec` then `f_7004dbdc24` through the `x29+0x18` temp; `0x160a` on failure | I |
| `0x7004dc0190` | tail-forwards to `f_7004db7720` with field id 0xa after adjusting this to `+0x8` | I |
| `0x7004dc019c` | returns this`+0x8`, the base pointer for the accessor thunks | I |
| `0x7004dc01a4` | returns this`-0x18`, the object start behind a member at `+0x18` | I |
| `0x7004dc01ac` | `nn::sf` marshaller with the `x3` argument and the object id at `x0+0x10`, sent over hipc/cmif | C |
| `0x7004dc0374` | `nn::sf` marshaller taking five arguments (`x5` last) and building the hipc/cmif request for `x0+0x8`'s... | C |
| `0x7004dc0568` | `nn::sf` marshaller with six arguments and a payload load from `x1`; six pointer calls in the dispatch | C |
| `0x7004dc07e4` | allocates an object-holder node from the exp heap under the allocator mutex; two callers | C |
| `0x7004dc088c` | forwards to `f_7005232ba0` (`nn::sf::impl`) with this adjusted to `+0x28` | C |
| `0x7004dc0894` | frees the object-holder node to the exp heap under the mutex after the `nn::sf::impl` check | C |
| `0x7004dc0900` | returns this`+0x20`, the sub-object at that offset | I |
| `0x7004dc0908` | calls `f_7004db6eec` then `f_7004cc4da4` on a non-zero handle; a null handle gives `0x160a` | I |
| `0x7004dc0994` | tail-calls `f_7004dbd874` with size `0x1000`, count `0x100` and mode 1 | I |
| `0x7004dc09ac` | passes the 64-bit value at `x1` to `f_7004dbda54` with field id 2 | I |
| `0x7004dc09c0` | calls `f_7004db6eec` then `f_7004dbdc24` through the `x29+0x18` temp; `0x160a` on failure | I |
| `0x7004dc0a5c` | tail-forwards to `f_7004db7720` with field id 0xa after adjusting this to `+0x8` | I |
| `0x7004dc0a68` | tail-forwards to `f_7004cc65d8` with field id `0x64` after adjusting this to `+0x8` | I |
| `0x7004dc0a74` | tail-forwards to `f_7004cc65d8` with field id `0x65` after adjusting this to `+0x8` | I |
| `0x7004dc0a80` | passes the 64-bit value at `x1` to the setter `f_7004db5b10` with field id `0x66` | I |
| `0x7004dc0a94` | loads a 64-bit value from `x2` and tail-calls `f_7004db630c` with field id `0x67` | I |
| `0x7004dc0aa8` | loads a 64-bit value from `x2` and tail-calls `f_7004db630c` with field id `0x68` | I |
| `0x7004dc0abc` | tail-calls `f_7004dbd874` with size `0x1000`, count `0x100` and mode `0x3e8` | I |
| `0x7004dc0ad4` | returns this`+0x8`, a plain base-pointer adjustment | I |
| `0x7004dc0adc` | returns this`-0x18`, a plain base-pointer adjustment | I |
| `0x7004dc0ae4` | `nn::sf` marshaller taking `x4` as its last argument, with the object at `x0+0x8` and its id at `x0+0x10` | C |
| `0x7004dc0ccc` | `nn::sf` marshaller with the same `x4` argument shape and a hipc/cmif dispatch over 131 generated lines | C |
| `0x7004dc0eac` | `nn::sf` marshaller taking five arguments (`x5` last) with the object id read from `x0+0x10` | C |
| `0x7004dc1090` | forwards to `f_7005232ba0` (`nn::sf::impl`) with this adjusted to `+0x28` | C |
| `0x7004dc1098` | frees the object-holder node to the exp heap under the mutex after the `nn::sf::impl` test | C |
| `0x7004dc1104` | returns this`+0x20`, the sub-object pointer | I |
| `0x7004dc110c` | tail-forwards to `f_7004cccdf4` with field id 0 after adjusting this to `+0x8` | I |
| `0x7004dc1118` | tail-forwards to `f_7004db59bc` with field id 1 after adjusting this to `+0x8` | I |
| `0x7004dc1124` | unpacks the second word of the `x1` pair (rotate right 60, mask `0xfff0`) and forwards it with field... | I |
| `0x7004dc113c` | unpacks the second word of the `x1` pair (rotate right 60, mask `0xfff0`) and forwards it with field... | I |
| `0x7004dc1154` | tail-forwards to `f_7004db5cd8` with field id 4 after adjusting this to `+0x8` | I |
| `0x7004dc1160` | calls `f_7004db5e18` then `f_7004dae20c` through the `x29+0x18` temp, returning `0x160a` on failure | I |
| `0x7004dc11fc` | tail-forwards to `f_7004db64f4` with field id 6 after adjusting this to `+0x8` | I |
| `0x7004dc1208` | tail-forwards to `f_7004db664c` with field id `0x32` after adjusting this to `+0x8` | I |
| `0x7004dc1214` | masks `x2` down to one bit and forwards it to `f_7004db67a0` with field id `0x33` | I |
| `0x7004dc1224` | passes a one-bit flag from `x2` and `x3` through to `f_7004db68f0` with field id `0x34` | I |
| `0x7004dc1238` | calls `f_7004db6a48` then `f_7004cc4da4` for a non-zero handle; otherwise `0x160a` | I |
| `0x7004dc12c4` | calls `f_7004db8a18` then `f_7004cc4da4` on success; a null handle returns `0x160a` | I |
| `0x7004dc1350` | second `f_7004db8a18` wrapper: then `f_7004cc4da4` for a live handle, else `0x160a` | I |
| `0x7004dc13dc` | calls `f_7004db8b58` then `f_7004dae20c` with the `x29+0x18` temp; failure returns `0x160a` | I |
| `0x7004dc1478` | third `f_7004db8a18` wrapper: `f_7004cc4da4` on success, result `0x160a` on a null handle | I |
| `0x7004dc1504` | fourth `f_7004db8a18` wrapper: the `f_7004cc4da4` / `0x160a` pair with its own `x29-0x8` temp slot | I |
| `0x7004dc1590` | calls `f_7004db6eec` then `f_7004dba810` through the `x29-0x8` temp, returning `0x160a` on failure | I |
| `0x7004dc1638` | fifth `f_7004db8a18` wrapper: on a non-zero handle calls `f_7004cc4da4`, else `0x160a` | I |
| `0x7004dc16c4` | passes the 64-bit value at `x3` to `f_7004dbaa90` with field id `0x6e` | I |
| `0x7004dc16d8` | tail-forwards to `f_7004dbac84` with field id `0x6f` after adjusting this to `+0x8` | I |
| `0x7004dc16e4` | loads a 64-bit value from `x2` and tail-calls `f_7004dbadd4` with field id `0x70` | I |
| `0x7004dc1700` | tail-forwards to `f_7004dbafdc` with field id `0x71` after adjusting this to `+0x8` | I |
| `0x7004dc170c` | tail-forwards to `f_7004dbb13c` with this`+0x8`, key `0x78` and a 16-byte-aligned `ROR64` of `x1`'s first word | I |
| `0x7004dc1728` | calls `f_7004db6a48` over a stack temporary, then an indirect cleanup; the error path loads `x19` = 0... | I |
| `0x7004dc17c4` | tail-forwards to `f_7004dbb13c` with this`+0x8`, key `0x8c` and a 16-byte-aligned `ROR64` of `x1`'s first word | I |
| `0x7004dc17e0` | calls `f_7004db6eec` over a stack temporary, then an indirect cleanup; the error path loads `x19` = 0... | I |
| `0x7004dc186c` | tail-forwards to `f_7004dbb310` with this`+0x8` and the constant arguments `0x801` and `0x98` | I |
| `0x7004dc187c` | calls `f_7004db8a18` over a stack temporary, then an indirect cleanup; `x19` = `0x160a` on the error path | I |
| `0x7004dc1908` | tail-forwards to `f_7004cc637c` with this`+0x8` and the index `0xbf` | I |
| `0x7004dc1914` | tail-forwards to `f_7004dbb4d8` with this`+0x8` and the key `0x191` | I |
| `0x7004dc1920` | tail-forwards to `f_7004dae558` with this`+0x8`, `x5` = `0x192` and two words loaded from `x2` | I |
| `0x7004dc1938` | tail-forwards to `f_7004cd3fcc` with this`+0x8` and the index `0x3e5` | I |
| `0x7004dc1944` | tail-forwards to `f_7004dbac84` with this`+0x8` and the key `0x3e6` | I |
| `0x7004dc1950` | tail-forwards to `f_7004dbac84` with this`+0x8` and the key `0x3e7` | I |
| `0x7004dc195c` | calls `f_7004dbc784` over a stack temporary, then an indirect cleanup; `x19` = `0x160a` on the error path | I |
| `0x7004dc19f8` | adjustor thunk returning this`+0x8`: 7 lines, prologue plus one add, no call | I |
| `0x7004dc1a00` | adjustor thunk returning this`-0x18`; 2 unreachable trap sites and no other work | I |
| `0x7004dc1a10` | `nn::album::GetExtraMovieFileList:` asks capsrv for the extra movie list and logs "... | C |
| `0x7004dc1b10` | `nn::album::DeleteExtraMovieFile:` converts the entry, deletes it through capsrv with flag 3 and re... | C |
| `0x7004dc1b70` | `nn::applet::SetAlbumUserData` forwarder: bare tail call with the caller's arguments; 3 trap sites | C |
| `0x7004dc1b80` | `nn::album::GetAlbumScreenshotFileList:` lists the album screenshots via capsrv and logs "... | C |
| `0x7004dc1c80` | `nn::album::GetAlbumScreenshotFileList` Ex1 variant: passes a userid to capsrv, logs "... | C |
| `0x7004dc1da0` | `nn::album::GetAlbumScreenshotFileList` variant: takes `x3`/`x4` filters, calls capsrv `GetAlbumContents`... | C |
| `0x7004dc1ef0` | `nn::album::GetAllAlbumScreenshotFileList:` lists screenshots of every user via capsrv and logs "... | C |
| `0x7004dc1ff0` | `nn::album::GetAlbumMovieFileList:` lists the album movies via capsrv and logs "`, entry_count: %d`" | C |
| `0x7004dc20f0` | `nn::album::LoadAlbumImage:` converts the entry, memsets the work buffer and loads the image; logs... | C |
| `0x7004dc22c0` | `nn::album::LoadAlbumImage` overload: reads two stack arguments, memsets the work buffer and loads... | C |
| `0x7004dc2510` | `nn::album::LoadAlbumImage` variant: zeroes three 16-byte argument pairs, then loads the image thro... | C |
| `0x7004dc2720` | `nn::album::LoadAlbumImage` last overload: takes `x5` plus two stack arguments and loads the image th... | C |
| `0x7004dc29a0` | `nn::album::LoadAlbumThumbnailImage:` memsets the work buffer and loads the entry's thumbnail; logs... | C |
| `0x7004dc2b70` | `nn::album::LoadAlbumThumbnailImage` overload: reads two stack arguments and loads the thumbnail in... | C |
| `0x7004dc2dc0` | `nn::album::LoadAlbumThumbnailImage` variant: zeroes three 16-byte argument pairs, then loads the t... | C |
| `0x7004dc2fd0` | `nn::album::LoadAlbumThumbnailImage` last overload: takes `x5` plus two stack arguments and loads the... | C |
| `0x7004dc3250` | `nn::album::OpenAlbumMovieStream:` converts the entry and opens a capsrv movie read stream, logging... | C |
| `0x7004dc33c0` | `nn::album::CloseAlbumMovieStream:` takes the album library lock and tail-closes the capsrv movie r... | C |
| `0x7004dc3450` | `nn::album::GetAlbumMovieStreamSize:` reads the stream size from capsrv and converts the result | C |
| `0x7004dc3490` | `nn::album::ReadAlbumMovieStream:` takes the library lock, reads from the capsrv movie stream and c... | C |
| `0x7004dc35a0` | `nn::album::GetAlbumFileCreatedTime:` converts the entry, validates the date and returns the create... | C |
| `0x7004dc3640` | `nn::album::Initialize:` loads the library state at `x0+0x3c8`, initializes it and tail-locks it | C |
| `0x7004dc3670` | `nn::album::Finalize:` tail-calls the library-state finalizer on the handle at `x0+0x3c8` | C |
| `0x7004dc367c` | `nn::album::ConvertAlbumEntry:` copies the `0x20`-byte album entry from `x0` to `x8` as two 16-byte halves | C |
| `0x7004dc3690` | `nn::album::ConvertAlbumEntry` duplicate: the same 32-byte entry copy from `x0` to `x8` | C |
| `0x7004dc36a4` | `nn::album::ConvertAlbumEntry` stub: 7 lines, no operations, 2 unreachable trap sites | C |
| `0x7004dc36b0` | `nn::album::ConvertCapsrvResult:` returns 0 for a zero capsrv result, else maps the result and call... | C |
| `0x7004dc38b0` | `nn::album::GetImageWidth:` returns `0x500` for a null entry, else aborts through `nn::detail::Unexpec`... | C |
| `0x7004dc38d0` | `nn::album::GetImageHeight:` returns `0x2d0` for a null entry, else aborts; then tail-calls `f_7004dc38e8` | C |
| `0x7004dc38e8` | `nn::album::LibraryState` initializer: zeroes the 32-bit counter at `+0x0` and the 16-bit field at `+0x4` | C |
| `0x7004dc38f4` | `nn::album::LibraryState` accessor: returns 1 when the counter at `x0+0x0` is above zero, else 0 | C |
| `0x7004dc3904` | `nn::album::LibraryState` accessor: returns the byte flag at `x0+0x4` | C |
| `0x7004dc390c` | `nn::album::LibraryState` accessor: returns the byte flag at `x0+0x5` | C |
| `0x7004dc3914` | `nn::album::LibraryState:` increments the counter at `x0+0x0` while holding an `nn::os` recursive mutex | C |
| `0x7004dc3964` | `nn::album::LibraryState:` decrements the counter and finalizes album access when it reaches zero | C |
| `0x7004dc39bc` | `nn::album::LibraryState` adjustor: returns this`+0x8` | C |
| `0x7004dc39c4` | `nn::album::LibraryState:` on first use initializes capsrv for the application and its album access... | C |
| `0x7004dc3a24` | `nn::album::LibraryState:` sets the ready byte at `x0+0x5` to 1 | C |
| `0x7004dc3a40` | `nn::album::GetMovieMakerRequiredWorkMemorySize` stub: 9 lines, no operations, 2 trap sites | C |
| `0x7004dc3a50` | `nn::album::GetMovieMakerRequiredWorkMemoryAlignment:` returns the `0x1000`-byte work-memory alignment | C |
| `0x7004dc3a60` | `nn::album::IsMovieMakerInitialized:` under the SDK mutex returns whether the byte at state`+0x2d0` i... | C |
| `0x7004dc3aa0` | `nn::album::IsMovieMakerRunning:` under the mutex tests the initialized flag at `+0x2d0` and the runn... | C |
| `0x7004dc3ae8` | virtual-call thunk: loads the object at `x0` and dispatches through vtable slot `+0x8` with no arguments | I |
| `0x7004dc3b00` | `nn::album::InitializeMovieMaker:` creates a transfer memory, hands it to `nn::grc` and stores the mo... | C |
| `0x7004dc3da4` | `std::__1::unique_lock::unlock:` unlocks the mutex at `x0`, clears the owns byte, else throws "... | C |
| `0x7004dc3df0` | `nn::grc` movie setup: initializes grc with the application functions, opens the movie layer at 0x5... | C |
| `0x7004dc3ec0` | `nn::album::InitializeMovieMakerInternal:` takes the SDK mutex, runs the movie-layer setup with a n... | C |
| `0x7004dc3f20` | `nn::album::FinalizeMovieMaker:` under the mutex aborts the movie file, then finalizes the grc even... | C |
| `0x7004dc3ff0` | `nn::album::AbortMovieMaker:` under the mutex, aborts the grc movie file when the maker is running | C |
| `0x7004dc4060` | `nn::album::GetMovieMakerNativeWindow:` returns the grc video native window stored at state`+0x2e0` | C |
| `0x7004dc40d0` | `nn::album::PrecheckToStartMovieMaker:` prechecks capsrv content creation for contents type 3 and c... | C |
| `0x7004dc4130` | `nn::album::StartMovieMaker:` copies the `0x60` and `0x70` parameter blocks, starts the grc movie file... | C |
| `0x7004dc41f0` | `nn::album::FinishMovieMaker` forwarder: calls the SDK finish with all six arguments zero | C |
| `0x7004dc4210` | `nn::album::FinishMovieMaker:` under the mutex requests the grc finish, waits on the system event a... | C |
| `0x7004dc4350` | `nn::album::FinishMovieMaker` overload: keeps `x1`/`x2` and forwards with `x0`, `x3`, `x4` and `x5` zeroed | C |
| `0x7004dc4370` | `nn::album::FinishMovieMaker` overload: moves `x4` into `x5`, zeroes `x0` and tail-calls the SDK function | C |
| `0x7004dc4390` | `nn::album::CheckMovieMakerError:` checks the grc movie file error and converts it unless conversio... | C |
| `0x7004dc43f0` | `nn::album::EncodeMovieMakerAudioSample:` waits for the audio-encode event, encodes the sample thro... | C |
| `0x7004dc44d0` | `nn::album::SetMovieMakerErrorConversionEnabled:` stores the enable byte at `+0xb30` of the caller's... | C |
| `0x7004dc44dc` | `nn::album::MovieMakerMovieParameter` forwarder: bare tail call with the caller's arguments | C |
| `0x7004dc44e4` | `nn::album::MovieMakerMovieParameter` init: zeroes `+0x0`/`+0x40`/`+0x70` and writes the default 0x500x0x... | C |
| `0x7004dc4538` | `nn::album::MovieMakerMovieParameter` getter: returns the 32-bit field at `x0+0x14` | C |
| `0x7004dc4540` | `nn::album::MovieMakerMovieParameter` setter: writes `x1` to the 32-bit field at `x0+0x14` | C |
| `0x7004dc4548` | `nn::album::MovieMakerMovieParameter` getter: returns the 32-bit field at `x0+0x18` | C |
| `0x7004dc4550` | `nn::album::MovieMakerMovieParameter` setter: writes `x1` to the 32-bit field at `x0+0x18` | C |
| `0x7004dc4558` | `nn::album::MovieMakerMovieParameter` getter: returns the 32-bit field at `x0+0x1c` | C |
| `0x7004dc4560` | `nn::album::MovieMakerMovieParameter` setter: writes `x1` to the 32-bit field at `x0+0x1c` | C |
| `0x7004dc4568` | `nn::album::MovieMakerMovieParameter` getter: returns the 32-bit field at `x0+0x20` | C |
| `0x7004dc4570` | `nn::album::MovieMakerMovieParameter` setter: writes `x1` to the 32-bit field at `x0+0x20` | C |
| `0x7004dc4578` | `nn::album::MovieMakerMovieParameter` getter: returns the 32-bit field at `x0+0x24` | C |
| `0x7004dc4580` | `nn::album::MovieMakerMovieParameter` setter: writes `x1` to the 32-bit field at `x0+0x24` | C |
| `0x7004dc4588` | `nn::album::MovieMakerMovieParameter` setter: writes `x1` to the 32-bit field at `x0+0x38` | C |
| `0x7004dc4590` | `nn::album::MovieMakerMovieParameter` getter: returns the 32-bit field at `x0+0x28` | C |
| `0x7004dc4598` | `nn::album::MovieMakerMovieParameter` setter: writes `x1` to the 32-bit field at `x0+0x28` | C |
| `0x7004dc45a0` | `nn::album::MovieMakerMovieParameter` getter: returns the 32-bit field at `x0+0x2c` | C |
| `0x7004dc45a8` | `nn::album::MovieMakerMovieParameter` setter: writes `x1` to the 32-bit field at `x0+0x2c` | C |
| `0x7004dc45b0` | `nn::album::MovieMakerMovieParameter` getter: returns the 32-bit field at `x0+0x30` | C |
| `0x7004dc45b8` | `nn::album::MovieMakerMovieParameter` setter: writes `x1` to the 32-bit field at `x0+0x30` | C |
| `0x7004dc45c0` | `nn::album::MovieMakerMovieParameter` getter: returns the 32-bit field at `x0+0x34` | C |
| `0x7004dc45c8` | `nn::album::MovieMakerMovieParameter` setter: writes `x1` to the 32-bit field at `x0+0x34` | C |
| `0x7004dc45d0` | vtable slot 34 method: shifts the two argument objects to `+0x2c8` and `+0x2b8` and tail-calls f_7004... | I |
| `0x7004dc45f0` | `nn::album::GetMovieWriterRequiredWorkMemorySize` stub: 9 lines, no operations, 2 trap sites | C |
| `0x7004dc4600` | `nn::album::GetMovieWriterRequiredWorkMemoryAlignment:` returns the `0x1000`-byte alignment | C |
| `0x7004dc4610` | `nn::album::IsMovieWriterInitialized:` locks the mutex at state`+0x350` and returns 0 without reading... | C |
| `0x7004dc4650` | `nn::album::IsMovieWriterRunning:` locks the same state`+0x350` mutex and reports 0, never true | C |
| `0x7004dc4684` | virtual-call thunk: loads the object at `x0` and dispatches through vtable slot `+0x8`; a null object... | I |
| `0x7004dc46a0` | `nn::album::InitializeMovieWriter` stub: returns the constant `0xcad6` and does nothing else | C |
| `0x7004dc46b0` | `nn::album::FinalizeMovieWriter:` empty function, 8 lines with no operations and 3 trap sites | C |
| `0x7004dc46c0` | `nn::album::PrecheckToStartMovieWriter` stub: returns the constant `0xcad6` and does nothing else | C |
| `0x7004dc46d0` | `nn::album::StartMovieWriter` stub: returns the constant `0xcad6` and does nothing else | C |
| `0x7004dc46e0` | `nn::album::WriteMp4DataToMovieWriter` stub: returns the constant `0xcad6` and does nothing else | C |
| `0x7004dc46f0` | `nn::album::FinishMovieWriter` stub: returns the constant `0xcad6` and does nothing else | C |
| `0x7004dc4700` | `nn::album::AbortMovieWriter:` locks and unlocks the mutex at state`+0x350`, nothing else | C |
| `0x7004dc4730` | `nn::album::CheckMovieWriterError` stub: returns the constant `0xcad6` and does nothing else | C |
| `0x7004dc4740` | `nn::album::SetMovieWriterErrorConversionEnabled:` empty function, 5 lines and 4 bytes, no operations | C |
| `0x7004dc4744` | `nn::album::MovieWriterMovieParameter:` empty function, 5 lines and 4 bytes, no operations | C |
| `0x7004dc4748` | `nn::album::MovieWriterMovieParameter` setter: writes `x1` to the 32-bit field at `x0+0x14` | C |
| `0x7004dc4750` | `nn::album::MovieWriterMovieParameter` setter: writes `x1` to the 32-bit field at `x0+0x18` | C |
| `0x7004dc4758` | `nn::album::MovieWriterMovieParameter` setter: writes `x1` to the 32-bit field at `x0+0x1c` | C |
| `0x7004dc4760` | `nn::album::MovieWriterMovieParameter` setter: writes `x1` to the 32-bit field at `x0+0x20` | C |
| `0x7004dc4768` | `nn::album::MovieWriterMovieParameter` setter: writes `x1` to the 32-bit field at `x0+0x24` | C |
| `0x7004dc4770` | `nn::album::MovieWriterMovieParameter` setter: writes `x1` to the 32-bit field at `x0+0x28` | C |
| `0x7004dc4778` | `nn::album::MovieWriterMovieParameter` setter: writes `x1` to the 32-bit field at `x0+0x3c` | C |
| `0x7004dc4780` | `nn::album::MovieWriterMovieParameter` setter: writes `x1` to the 32-bit field at `x0+0x2c` | C |
| `0x7004dc4788` | `nn::album::MovieWriterMovieParameter` setter: writes `x1` to the 32-bit field at `x0+0x30` | C |
| `0x7004dc4790` | `nn::album::MovieWriterMovieParameter` setter: writes `x1` to the 32-bit field at `x0+0x34` | C |
| `0x7004dc4798` | `nn::album::MovieWriterMovieParameter` setter: writes `x1` to the 32-bit field at `x0+0x38` | C |
| `0x7004dc47a0` | vtable slot 35 method: shifts the two argument objects to `+0x358` and `+0x2b8` and tail-calls f_7004... | I |
| `0x7004dc47c0` | `nn::album::SaveScreenshot:` validates the image width/height and saves the screenshot, chaining to... | C |
| `0x7004dc49a0` | `nn::album::SaveScreenshot` overload: locks the album library state, checks the dimensions and runs... | C |
| `0x7004dc4bb0` | `nn::album::SaveCurrentScreenshot:` saves the current frame with the album report option, logging "... | C |
| `0x7004dc4c60` | `nn::album::SaveScreenshotWithUserData:` validates the image and saves it together with the caller'... | C |
| `0x7004dc4e90` | `nn::album::SaveScreenshot` variant: takes a sixth argument, validates the dimensions and saves the... | C |
| `0x7004dc5090` | `nn::album::SaveAndShareScreenshot:` checks the image size and hands the request to the shared body... | C |
| `0x7004dc5140` | save-and-share body: memsets the request, copies the image with memcpy and submits it under the a... | C |
| `0x7004dc5700` | `nn::album::SaveAndShareScreenshot` overload: keeps `x3`/`x4`, runs the share-enabled check and chains... | C |
| `0x7004dc57c0` | `nn::album::SaveAndShareScreenshot` overload: checks the buffer and forwards `x3`/`x4` to the shared bo... | C |
| `0x7004dc5880` | `nn::album::SaveAndShareScreenshot` overload: keeps `x3`/`x4`/`x5` after the size check and calls f_7004d... | C |
| `0x7004dc5950` | `nn::album::SaveAndShareScreenshot` overload: validates the image and submits through `f_7004dc5140`... | C |
| `0x7004dc5a40` | `nn::album::SaveAndShareScreenshot` overload: after the share-enabled check forwards `x3`/`x4` to f_700... | C |
| `0x7004dc5b40` | `nn::album::SaveAndShareScreenshot` overload: passes `x3` and `x4` to the shared body when the size che... | C |
| `0x7004dc5c40` | `nn::album::SaveAndShareScreenshot` overload: keeps `x3`/`x4`/`x5` and calls the shared body `f_7004dc5140` | C |
| `0x7004dc5d50` | `nn::album::SaveAndShareScreenshotWithUserData:` validates the image and submits the screenshot wit... | C |
| `0x7004dc5e60` | `nn::album::GetSharePostedServiceName:` clamps the index `x1` to 1..`0x10` and copies the service-name... | C |
| `0x7004dc5ee0` | `nn::album::GetSharePostedEntryId:` clamps the index to 1..`0x100` and copies the entry id from `x2`+0x... | C |
| `0x7004dc5f70` | `nn::album::GetSharePostedLastUrl:` clamps the index to 1..`0x200` and copies the last URL from `x2`+0x... | C |
| `0x7004dc6000` | `nn::album::DeleteAlbumFileForDebug:` converts the entry and deletes the album file through capsrv'... | C |
| `0x7004dc6060` | `nn::album::ShowAlbumFiles:` starts the album library applet in mode 0 through the shared helper an... | C |
| `0x7004dc60a0` | shared album-applet launcher: creates library applet `0x15`, writes the common arguments, pushes th... | C |
| `0x7004dc6140` | `nn::album::ShowAllAlbumFiles:` launches the album applet with mode byte 1 and closes its handle | C |
| `0x7004dc6180` | `nn::album::ShowAllAlbumFilesForHomeMenu:` launches the album applet with mode 2 and the home-menu... | C |
| `0x7004dc61c0` | `nn::am::GetApplicationFunctions:` returns the application function table cached at am`+0xa10`, filli... | C |
| `0x7004dc6210` | `nn::am::GetAppletCommonFunctions:` returns the applet common-function table at am`+0xa30`, built on... | C |
| `0x7004dc6260` | `nn::am::GetSystemAppletProxy:` hands back the system applet proxy at am`+0xa50`, creating it through... | C |
| `0x7004dc62b0` | `nn::am::GetHomeMenuFunctions:` returns the home-menu function table at am`+0xa70`, initialized on fi... | C |
| `0x7004dc6300` | `nn::am::GetGlobalStateController:` returns the global state controller at am`+0xa90`, created throug... | C |
| `0x7004dc6350` | `nn::am::GetApplicationCreator:` returns the application creator at am`+0xab0`, filling the cache thr... | C |
| `0x7004dc63a0` | `nn::am::GetLibraryAppletProxy:` reads the library applet proxy at am`+0xad0`, initializing it when t... | C |
| `0x7004dc63f0` | `nn::am::GetLibraryAppletSelfAccessor:` returns the self accessor at am`+0xaf0`, built through its vt... | C |
| `0x7004dc6440` | `nn::am::GetOverlayAppletProxy:` returns the overlay applet proxy at am`+0xb30`, creating it through... | C |
| `0x7004dc6490` | `nn::am::GetOverlayFunctions:` returns the overlay function table at am`+0xb50`, initialized on the f... | C |
| `0x7004dc64e0` | `nn::am::GetSystemProcessCommonFunctions:` returns the system-process common functions at am`+0xb70`,... | C |
| `0x7004dc6530` | `nn::am::GetApplicationProxy:` returns the application proxy cached at am`+0x9f0`, creating it via vt... | C |
| `0x7004dc6580` | `nn::am::GetLibraryAppletCreator:` returns the library applet creator at am`+0xb90`, initialized thro... | C |
| `0x7004dc65d0` | `nn::am::GetProcessWindingController:` returns the process winding controller at am`+0xb10`, built on... | C |
| `0x7004dc6620` | `nn::am::GetCommonStateGetter:` returns the common state getter at am`+0xbb0`, creating it through it... | C |
| `0x7004dc6670` | `nn::am::GetSelfController:` returns the self controller at am`+0xbd0`, initializing the cache throug... | C |
| `0x7004dc66c0` | `nn::am::GetAudioController:` returns the audio controller at am`+0xbf0`, filled through its vtable w... | C |
| `0x7004dc6710` | `nn::am::GetDisplayController:` returns the display controller at am`+0xc10`, creating it through its... | C |
| `0x7004dc6760` | `nn::am::GetWindowController:` returns the window controller at am`+0xc30`, initialized through its v... | C |
| `0x7004dc67b0` | `nn::am::GetDebugFunctions:` returns the debug function table at am`+0xc50`, filling the cache throug... | C |
| `0x7004dc6800` | `nn::am::IsInitializedAsApplication:` reports whether the application proxy at am`+0x9f0` yields a no... | C |
| `0x7004dc6850` | `nn::am::IsInitializedAsSystemApplet:` reports whether the system applet proxy at am`+0xa50` is live | C |
| `0x7004dc68a0` | `nn::am::IsInitializedAsLibraryApplet:` reports whether the library applet proxy at am`+0xad0` is live | C |
| `0x7004dc68f0` | `nn::am::IsInitializedAsOverlayApplet:` reports whether the overlay applet proxy at am`+0xb30` is live | C |
| `0x7004dc6940` | `nn::am::InitializeSystemAppletInterfaces:` guards am`+0x998`, creates the unit heap and the hipc int... | C |
| `0x7004dc7270` | shared `nn::am` interface helper at `+0xb98`: takes the mutex, reads the count at `+0x4` and runs the 2... | I |
| `0x7004dc77e0` | `nn::am::FinalizeSystemAppletInterfaces:` runs the shared teardown, then decrements the system-appl... | C |
| `0x7004dc7ad0` | shared `nn::am` teardown at am`+0xc58`: releases the interface set once the owner count at `+0x4` reach... | I |
| `0x7004dc7dc0` | `nn::am::SetLibraryAppletResolver:` stores the resolver pointer at am`+0x970` | C |
| `0x7004dc7dd0` | `nn::am::InvokeWithSelfLibraryCreatorEnabled:` takes the mutex, invokes the function at am`+0x990` an... | C |
| `0x7004dc7f40` | `nn::am::InitializeLibraryAppletInterfaces:` builds the library-applet unit heap, condition variabl... | C |
| `0x7004dc89f0` | `nn::am::FinalizeLibraryAppletInterfaces:` shared teardown, then drops the library-applet owner cou... | C |
| `0x7004dc8c70` | `nn::am::InitializeOverlayAppletInterfaces:` builds the overlay-applet unit heap, condition variabl... | C |
| `0x7004dc9500` | `nn::am::FinalizeOverlayAppletInterfaces:` shared teardown, then drops the overlay-applet owner cou... | C |
| `0x7004dc9780` | `nn::am::InitializeApplicationInterfaces:` opens `appletOE` into am`+0x9b8` and builds the applicatio... | C |
| `0x7004dc9aa0` | `nn::am::FinalizeApplicationInterfaces:` shared teardown, then decrements the application interface... | C |
| `0x7004dc9ba0` | `nn::am::InitializeSystemApplicationInterfaces:` builds the system-application unit heap and hipc s... | C |
| `0x7004dca190` | `nn::am::FinalizeSystemApplicationInterfaces:` shared teardown, then decrements the owner count at... | C |
| `0x7004dca290` | `nn::am::GetAppletResourceUserId:` returns the 64-bit applet resource user id stored at am`+0x978` | C |
| `0x7004dca2a0` | `nn::am::InitializeSystemProcessInterfaces:` builds the system-process interfaces at am`+0x998`, then... | C |
| `0x7004dca4c0` | `nn::am::CreateSystemAppletControllerForDebug:` builds the debug controller through `f_7004dca6c8` un... | C |
| `0x7004dca5d0` | `nn::am::CreateDebugFunctionsForDebug:` builds the debug function table through `f_7004dca6c8`, guard... | C |
| `0x7004dca6bc` | setter clearing the applet resource user id at am`+0x978` to zero | I |
| `0x7004dca6c8` | appletAE interface helper: takes the mutex at `+0x9d8`, runs the 43-op lookup and tail-calls f_7004... | C |
| `0x7004dca7d8` | virtual-call thunk: loads the object at `x0` and dispatches through vtable slot `+0x8`; null returns... | I |
| `0x7004dca7f0` | tail-calls `nn::sf::impl` at `f_7005232ba0` with this`+0x28` | C |
| `0x7004dca7f8` | when the `nn::sf` interface at this`+0x28` reports ready, forwards through the object at `x19+0x30` and... | C |
| `0x7004dca850` | adjustor thunk returning this`+0x20`: one add, no call, no memory access | I |
| `0x7004dca858` | guarded call: runs `f_7004dcac04` against the object at `x0+0x30`, then `f_7004dca9f4`; line `0x160a` on... | I |
| `0x7004dca900` | unwind chain step: reports through `nn::diag::detail` and tail-jumps to the next cleanup step f_700... | I |
| `0x7004dca90c` | unwind chain step: reports through `nn::diag::detail` and tail-jumps on to `f_7004dca918` | I |
| `0x7004dca918` | unwind chain step: reports through `nn::diag::detail` and tail-jumps on to `f_7004dca924` | I |
| `0x7004dca924` | unwind chain step: reports through `nn::diag::detail` and tail-jumps on to `f_7004dca930` | I |
| `0x7004dca930` | last unwind chain step: reports through `nn::diag::detail` and tail-jumps to `f_7004dca93c` | I |
| `0x7004dca93c` | prologue thunk: calls `f_700522f3d0` (`nn::diag::detail`), then tail-calls `f_7004dca948`; 12-byte body | C |
| `0x7004dca948` | stages the word at `x0+0x30` in a stack out-slot, calls `f_7004dd4014`, then tests the returned point... | I |
| `0x7004dca9d8` | unreferenced wrapper: calls `nn::diag::detail` then tail-calls the 8-byte accessor `f_7004dca9e4` | C |
| `0x7004dca9e4` | returns this`+0x8`: accessor for the sub-object at offset 8, reached only from `0x7004dca9d8` | I |
| `0x7004dca9ec` | non-virtual this-adjustment thunk: returns `x0-0x18`, the address of the enclosing object | I |
| `0x7004dca9f4` | `nn::sf` IPC entry: saves six register pairs, reads the session at `x0+0x8` and dispatches through hi... | C |
| `0x7004dcac04` | when the handler pointer at `x0+0x8` is set, loads the interface at `x0` and calls its slot `0x10` with... | I |
| `0x7004dcac9c` | vtable slot 0: adjusts this by `+0x28` and tail-calls `f_7005232ba0` (`nn::sf::impl`) | C |
| `0x7004dcaca4` | vtable slot 1: tests this`+0x28` through `nn::sf::impl`, and on low bit set calls `f_7004cc4130` on thi... | C |
| `0x7004dcacfc` | vtable slot 2: returns this`+0x20`, the sub-object pointer at offset `0x20` | I |
| `0x7004dcad04` | vtable slot 4: puts the word at `x0+0x30` in a stack out-slot, calls `f_7004dcb404` with `x1`=0, then c... | I |
| `0x7004dcad98` | vtable slot 5: hands the `x0+0x30` out-slot and a null `x1` to `f_7004dcc4a0`, then runs `f_7004cc4da4` | I |
| `0x7004dcae2c` | vtable slot 6: dispatches the `x0+0x30` out-slot through `f_7004dcdb74` with `x1`=0 and finishes in f_7... | I |
| `0x7004dcaec0` | vtable slot 7: forwards the `x0+0x30` out-slot to `f_7004dcdeb8` with `x1` null, then calls `f_7004cc4da4` | I |
| `0x7004dcaf54` | vtable slot 8: same out-slot forwarding as slot 7, but to `f_7004dce16c`, followed by `f_7004cc4da4` | I |
| `0x7004dcafe8` | vtable slot 9: passes the `x0+0x30` out-slot to `f_7004dcecc0` with a null second argument, then call... | I |
| `0x7004dcb07c` | vtable slot 10: routes the `x0+0x30` out-slot to `f_7004dd0358` and closes with `f_7004cc4da4` | I |
| `0x7004dcb110` | vtable slot 11: sends the `x0+0x30` out-slot and null `x1` through `f_7004dd0f3c`, then `f_7004cc4da4` | I |
| `0x7004dcb1a4` | vtable slot 12: the `x0+0x30` out-slot is dispatched by `f_7004dd154c` with `x1`=0, followed by f_7004c... | I |
| `0x7004dcb238` | vtable slot 13: dispatches the `x0+0x30` out-slot via `f_7004dd1ae8`, then calls `f_7004cc4da4` | I |
| `0x7004dcb2cc` | vtable slot 14: passes the `x0+0x30` out-slot to `f_7004dd1ea0` with `x1` null and ends in `f_7004cc4da4` | I |
| `0x7004dcb360` | vtable slot 15: routes the `x0+0x30` out-slot through `f_7004dd2b24` and then calls `f_7004cc4da4` | I |
| `0x7004dcb3f4` | vtable slot 16: returns this`+0x8`, the sub-object pointer at offset 8 | I |
| `0x7004dcb3fc` | non-virtual thunk: returns `x0-0x18` so a base-class method can recover the outer object | I |
| `0x7004dcb404` | argument-block trampoline: calls the handler at `x0+0x8` via `x21` = `LD64[x0+0x0]` with `x1` = `0x38` / `x2`... | I |
| `0x7004dcb4b0` | vtable slot 0 of `0x7005750880`: adds `0x28` to this and tail-calls `f_7005232ba0` (`nn::sf::impl`) | C |
| `0x7004dcb4b8` | vtable slot 1 of `0x7005750880`: `nn::sf::impl` test on this`+0x28`, then `f_7004cc4130` on this`+0x8` if i... | C |
| `0x7004dcb510` | vtable slot 2: returns this`+0x20` for the `0x7005750880` class | I |
| `0x7004dcb518` | vtable slot 4: tail-calls `f_7004cd2f80` with this`+0x8` and command id 0 in `x2` | I |
| `0x7004dcb524` | vtable slot 5: tail-calls `f_7004cccdf4` with this`+0x8` and command id 1 in `x2` | I |
| `0x7004dcb530` | vtable slot 6: forwards to the 316-byte IPC builder `f_7004dcba88` with this`+0x8` and id 2 | I |
| `0x7004dcb53c` | vtable slot 7: tail-calls `f_7004cc637c` with this`+0x8` and command id 3 in `x1` | I |
| `0x7004dcb548` | vtable slot 8 of `0x7005750880`: tail-calls `f_7004cc637c` with this`+0x8` and command id 4 in `x1` | I |
| `0x7004dcb554` | vtable slot 9: tail-calls `f_7004cc8e34` with this`+0x8` and command id 5 in `x2` | I |
| `0x7004dcb560` | vtable slot 10: tail-calls `f_7004cccdf4` with this`+0x8` and command id 6 | I |
| `0x7004dcb56c` | vtable slot 11: tail-calls `f_7004cc8e34` with this`+0x8` and command id 7 | I |
| `0x7004dcb578` | vtable slot 12: tail-calls `f_7004cc8e34` with this`+0x8` and command id 8 | I |
| `0x7004dcb584` | vtable slot 13: tail-calls `f_7004cc8e34` with this`+0x8` and command id 9 | I |
| `0x7004dcb590` | vtable slot 14: tail-calls `f_7004cc637c` with this`+0x8` and command id 0xa in `x1` | I |
| `0x7004dcb59c` | vtable slot 15: tail-calls `f_7004cc637c` with this`+0x8` and command id 0xb | I |
| `0x7004dcb5a8` | vtable slot 16: tail-calls `f_7004cc637c` with this`+0x8` and command id 0xc | I |
| `0x7004dcb5b4` | vtable slot 17: tail-calls `f_7004cd2f80` with this`+0x8` and command id 0xd | I |
| `0x7004dcb5c0` | vtable slot 18: tail-calls `f_7004cc65d8` with this`+0x8` and command id 0xe | I |
| `0x7004dcb5cc` | vtable slot 19: tail-calls `f_7004cd2f80` with this`+0x8` and command id 0xf | I |
| `0x7004dcb5d8` | vtable slot 20: takes ownership of the pointer at `x1` (zeroes it) and passes it to `f_7004cd55a8` wi... | I |
| `0x7004dcb624` | vtable slot 21: out-slot at `x0+0x30` goes to `f_7004dcbbc4` with `x1`=0, then `f_7004cc4da4` | I |
| `0x7004dcb6b8` | vtable slot 22: forwards `x2` and the out-slot at `x29+0x18` to `f_7004dcbbc4`, then calls `f_7004cc7e00` | I |
| `0x7004dcb75c` | vtable slot 23: identical forwarding to slot 22 (`x2` plus the `x29+0x18` out-slot), `f_7004dcbbc4` the... | I |
| `0x7004dcb800` | vtable slot 24: tail-calls `f_7004dcbe98` with this`+0x8` and command id `0x28` in `x5` | I |
| `0x7004dcb80c` | vtable slot 25: tail-calls `f_7004cc8e34` with this`+0x8` and command id `0x32` | I |
| `0x7004dcb818` | vtable slot 26: masks the `x1` boolean and tail-calls `f_7004cd205c` with this`+0x8` and id `0x33` | I |
| `0x7004dcb828` | vtable slot 27: masks the `x1` boolean and tail-calls `f_7004cd205c` with command id `0x34` | I |
| `0x7004dcb838` | vtable slot 28: tail-calls `f_7004cc637c` with this`+0x8` and command id `0x35` | I |
| `0x7004dcb844` | vtable slot 29: tail-calls `f_7004cc637c` with this`+0x8` and command id `0x36` | I |
| `0x7004dcb850` | vtable slot 30: tail-calls `f_7004cc8e34` with this`+0x8` and command id `0x37` | I |
| `0x7004dcb85c` | vtable slot 31: tail-calls `f_7004dcc008` forwarding `x1`-`x4` unchanged with command id `0x3b` in `x5` | I |
| `0x7004dcb878` | vtable slot 32: tail-calls `f_7004cd4b84` with this`+0x8` and command id `0x3c` in `x3` | I |
| `0x7004dcb884` | vtable slot 33: tail-calls `f_7004cd2f80` with this`+0x8` and command id `0x3d` | I |
| `0x7004dcb890` | vtable slot 34: tail-calls `f_7004cccdf4` with this`+0x8` and command id `0x3e` | I |
| `0x7004dcb89c` | vtable slot 35: tail-calls `f_7004cd2f80` with this`+0x8` and command id `0x3f` | I |
| `0x7004dcb8a8` | vtable slot 36: passes `x1` through and tail-calls `f_7004ccc820` with command id `0x40` | I |
| `0x7004dcb8b8` | vtable slot 37: loads the 8-byte argument from `x2` into `x3` and tail-calls `f_7004dcc15c` with id 0x4... | I |
| `0x7004dcb8cc` | vtable slot 38: passes `x1` through and tail-calls `f_7004ccc820` with command id `0x42` | I |
| `0x7004dcb8dc` | vtable slot 39: tail-calls `f_7004cc637c` with this`+0x8` and command id `0x43` | I |
| `0x7004dcb8e8` | vtable slot 40: tail-calls `f_7004cccdf4` with this`+0x8` and command id `0x44` | I |
| `0x7004dcb8f4` | vtable slot 41: passes `x1` through and tail-calls `f_7004ccc820` with command id `0x50` | I |
| `0x7004dcb904` | vtable slot 42: bool-masks `x1` and tail-calls `f_7004cd205c` with command id `0x5a` | I |
| `0x7004dcb914` | vtable slot 43: tail-calls `f_7004cccdf4` with this`+0x8` and command id `0x5b` | I |
| `0x7004dcb920` | vtable slot 44: bool-masks `x1` and tail-calls `f_7004cd205c` with command id `0x64` | I |
| `0x7004dcb930` | vtable slot 45: out-slot from `x0+0x30` to `f_7004dcc344` with `x1`=0, then `f_7004cc4da4` | I |
| `0x7004dcb9c4` | vtable slot 46: packs the tag bits of the `x2` argument (`ROR64` by 62, mask ~3) into `x3` and tail-cal... | I |
| `0x7004dcb9dc` | vtable slot 47: tail-calls `f_7004cccdf4` with this`+0x8` and command id `0xc8` | I |
| `0x7004dcb9e8` | vtable slot 48: tail-calls `f_7004cc8e34` with this`+0x8` and command id `0x12c` | I |
| `0x7004dcb9f4` | vtable slot 49: tail-calls `f_7004cc637c` with this`+0x8` and command id `0x190` | I |
| `0x7004dcba00` | vtable slot 50: tail-calls `f_7004cc637c` with this`+0x8` and command id `0x191` | I |
| `0x7004dcba0c` | vtable slot 51: tail-calls `f_7004cc637c` with this`+0x8` and command id `0x1f4` | I |
| `0x7004dcba18` | vtable slot 52: tail-calls `f_7004cc64a8` with this`+0x8` and command id `0x1f5` | I |
| `0x7004dcba24` | vtable slot 53: tail-calls `f_7004cc8e34` with this`+0x8` and command id `0x1f6` | I |
| `0x7004dcba30` | vtable slot 54: tail-calls `f_7004cc8e34` with this`+0x8` and command id `0x1f7` | I |
| `0x7004dcba3c` | vtable slot 55: tail-calls `f_7004cc637c` with this`+0x8` and command id `0x384` | I |
| `0x7004dcba48` | vtable slot 56: tail-calls `f_7004cc65d8` with this`+0x8` and command id `0x38e` | I |
| `0x7004dcba54` | vtable slot 57: tail-calls `f_7004cc637c` with this`+0x8` and command id `0x3e8` | I |
| `0x7004dcba60` | vtable slot 58: tail-calls `f_7004cc637c` with this`+0x8` and command id `0x3e9` | I |
| `0x7004dcba6c` | vtable slot 59: tail-calls `f_7004cc8e34` with this`+0x8` and command id `0x3ea` | I |
| `0x7004dcba78` | vtable slot 60: returns this`+0x8`; last slot of vtable `0x7005750880` | I |
| `0x7004dcba80` | non-virtual this-adjustment thunk for the `0x7005750880` class: returns `x0-0x18` | I |
| `0x7004dcba88` | `nn::sf` IPC builder: takes the session from `x0+0x8` and the command word from `x0+0x10`, then calls t... | C |
| `0x7004dcbbc4` | argument-block trampoline for slots 21-23: invokes the handler at `x0+0x8` with a `0x38`-byte, 8-alig... | I |
| `0x7004dcbc70` | vtable slot 0 of `0x7005750b40`: adds `0x28` to this and tail-calls `f_7005232ba0` (`nn::sf::impl`) | C |
| `0x7004dcbc78` | vtable slot 1 of `0x7005750b40`: `nn::sf::impl` test on this`+0x28`, then `f_7004cc4130` on this`+0x8` | C |
| `0x7004dcbcd0` | vtable slot 2: returns this`+0x20` for the `0x7005750b40` class | I |
| `0x7004dcbcd8` | vtable slot 4: masks the `x3` flag and tail-calls `f_7004dcbd1c` with this`+0x8` and id 1 in `x4` | I |
| `0x7004dcbce8` | vtable slot 5: tail-calls `f_7004cc637c` with this`+0x8` and command id 2 | I |
| `0x7004dcbcf4` | vtable slot 6: tail-calls `f_7004cd2f80` with this`+0x8` and command id 3 | I |
| `0x7004dcbd00` | vtable slot 7: tail-calls `f_7004cc8e34` with this`+0x8` and command id 4 | I |
| `0x7004dcbd0c` | vtable slot 8: returns this`+0x8`; last slot of vtable `0x7005750b40` | I |
| `0x7004dcbd14` | non-virtual this-adjustment thunk for the `0x7005750b40` class: returns `x0-0x18` | I |
| `0x7004dcbd1c` | `nn::sf` IPC entry with `x4` saved: session from `x0+0x8`, command word from `x0+0x10`, closes the native... | C |
| `0x7004dcbe98` | `nn::sf` IPC entry forwarding `x5`: session from `x0+0x8`, command word from `x0+0x10`, no native-handle... | C |
| `0x7004dcc008` | `nn::sf` IPC entry taking a 6th argument in `x5`: session `x0+0x8`, command word `x0+0x10`, hipc/cmif dis... | C |
| `0x7004dcc15c` | largest `nn::sf` dispatch here (488B): adds a call to `f_7004c9a0f0` before the hipc/cmif exchange fo... | C |
| `0x7004dcc344` | argument-block trampoline: calls the handler at `x0+0x8` via `x21` = `LD64[x0+0x0]` with a `0x38`-byte, 8... | I |
| `0x7004dcc3f0` | vtable slot 0 of `0x7005750c60`: adds `0x28` to this and tail-calls `f_7005232ba0` (`nn::sf::impl`) | C |
| `0x7004dcc3f8` | vtable slot 1 of `0x7005750c60`: `nn::sf::impl` test on this`+0x28`, then `f_7004cc4130` on this`+0x8` | C |
| `0x7004dcc450` | vtable slot 2: returns this`+0x20` for the `0x7005750c60` class | I |
| `0x7004dcc458` | vtable slot 4: tail-calls `f_7004cc65d8` with this`+0x8` and command id `0x64` | I |
| `0x7004dcc464` | vtable slot 5: passes the 8-byte argument from `x2` in `x3` and tail-calls `f_7004cc6bfc` with id `0x65`... | I |
| `0x7004dcc478` | vtable slot 6: tail-calls `f_7004cd2f80` with this`+0x8` and command id `0x66` | I |
| `0x7004dcc484` | vtable slot 7: tail-calls `f_7004cc637c` with this`+0x8` and command id `0x67` | I |
| `0x7004dcc490` | vtable slot 8: returns this`+0x8`; last slot of vtable `0x7005750c60` | I |
| `0x7004dcc498` | non-virtual this-adjustment thunk for the `0x7005750c60` class: returns `x0-0x18` | I |
| `0x7004dcc4a0` | argument-block trampoline: handler at `x0+0x8` reached through `x21` with `x1` = `0x38`, `x2` = 0x8; feeds... | I |
| `0x7004dcc54c` | vtable slot 0 of `0x7005750d80` (the largest class here): this`+0x28` then tail-call to `f_7005232ba0`... | C |
| `0x7004dcc554` | vtable slot 1 of `0x7005750d80`: `nn::sf::impl` test on this`+0x28`, then `f_7004cc4130` on this`+0x8` | C |
| `0x7004dcc5ac` | vtable slot 2: returns this`+0x20` for the `0x7005750d80` class | I |
| `0x7004dcc5b4` | vtable slot 4: tail-calls `f_7004cc637c` with this`+0x8` and command id 0 | I |
| `0x7004dcc5c0` | vtable slot 5: tail-calls `f_7004cc637c` with this`+0x8` and command id 1 | I |
| `0x7004dcc5cc` | vtable slot 6: tail-calls `f_7004cc637c` with this`+0x8` and command id 2 | I |
| `0x7004dcc5d8` | vtable slot 7: tail-calls `f_7004cc637c` with this`+0x8` and command id 3 | I |
| `0x7004dcc5e4` | vtable slot 8 of `0x7005750d80`: tail-calls `f_7004cc637c` with this`+0x8` and command id 4 | I |
| `0x7004dcc5f0` | vtable slot 9: tail-calls `f_7004cd2f80` with this`+0x8` and command id 9 | I |
| `0x7004dcc5fc` | vtable slot 10: passes `x1` through and tail-calls `f_7004ccc820` with command id 0xa | I |
| `0x7004dcc60c` | vtable slot 11: bool-masks `x1` and tail-calls `f_7004cd205c` with command id 0xb | I |
| `0x7004dcc61c` | vtable slot 12: bool-masks `x1` and tail-calls `f_7004cd205c` with command id 0xc | I |
| `0x7004dcc62c` | vtable slot 13: masks three boolean arguments and tail-calls `f_7004dcc934` with id 0xd in `x4` | I |
| `0x7004dcc644` | vtable slot 14: bool-masks `x1` and tail-calls `f_7004cd205c` with command id 0xe | I |
| `0x7004dcc654` | vtable slot 15: tail-calls `f_7004cd3fcc` with this`+0x8` and command id 0xf | I |
| `0x7004dcc660` | vtable slot 16: bool-masks `x1` and tail-calls `f_7004cd205c` with command id `0x10` | I |
| `0x7004dcc670` | vtable slot 17: bool-masks `x1` and tail-calls `f_7004cd205c` with command id `0x11` | I |
| `0x7004dcc680` | vtable slot 18: bool-masks `x1` and tail-calls `f_7004cd205c` with command id `0x12` | I |
| `0x7004dcc690` | vtable slot 19: passes `x1` through and tail-calls `f_7004ccc820` with command id `0x13` | I |
| `0x7004dcc6a0` | vtable slot 20: passes `x1` through and tail-calls `f_7004ccc820` with command id `0x14` | I |
| `0x7004dcc6b0` | vtable slot 21: tail-calls `f_7004cc65d8` with this`+0x8` and command id `0x15` | I |
| `0x7004dcc6bc` | vtable slot 22: tail-calls `f_7004cc8e34` with this`+0x8` and command id `0x16` | I |
| `0x7004dcc6c8` | vtable slot 23: tail-calls `f_7004cc8e34` with this`+0x8` and command id `0x17` | I |
| `0x7004dcc6d4` | vtable slot 24: tail-calls `f_7004db5cd8` with this`+0x8` and command id `0x18` | I |
| `0x7004dcc6e0` | vtable slot 25: tail-calls `f_7004cc65d8` with this`+0x8` and command id `0x28` | I |
| `0x7004dcc6ec` | vtable slot 26: tail-calls `f_7004cc637c` with this`+0x8` and command id `0x29` | I |
| `0x7004dcc6f8` | vtable slot 27: tail-calls the 336-byte dispatcher `f_7004dcca80` with this`+0x8` and id `0x2a` in `x3` | I |
| `0x7004dcc704` | vtable slot 28: tail-calls `f_7004cc65d8` with this`+0x8` and command id `0x2b` | I |
| `0x7004dcc710` | vtable slot 29: second entry into `f_7004dcca80`, command id `0x2c` in `x3` | I |
| `0x7004dcc71c` | vtable slot 30: passes `x1` through and tail-calls `f_7004ccc820` with command id `0x2d` | I |
| `0x7004dcc72c` | vtable slot 31: bool-masks `x1` and tail-calls `f_7004cd205c` with command id `0x2e` | I |
| `0x7004dcc73c` | vtable slot 32: bool-masks `x1` and tail-calls `f_7004cd205c` with command id `0x32` | I |
| `0x7004dcc74c` | vtable slot 33: tail-calls `f_7004cc637c` with this`+0x8` and command id `0x33` | I |
| `0x7004dcc758` | vtable slot 34: forwards `x1`-`x4` to `f_7004dcc008` with command id `0x3c` in `x5` | I |
| `0x7004dcc774` | vtable slot 35: bool-masks `x1` and tail-calls `f_7004cd205c` with command id `0x3d` | I |
| `0x7004dcc784` | vtable slot 36: passes `x1` through and tail-calls `f_7004ccc820` with command id `0x3e` | I |
| `0x7004dcc794` | vtable slot 37: tail-calls `f_7004cccdf4` with this`+0x8` and command id `0x3f` | I |
| `0x7004dcc7a0` | vtable slot 38: passes `x1` through and tail-calls `f_7004ccc820` with command id `0x40` | I |
| `0x7004dcc7b0` | vtable slot 39: tail-calls `f_7004cc637c` with this`+0x8` and command id `0x41` | I |
| `0x7004dcc7bc` | vtable slot 40: tail-calls `f_7004cccdf4` with this`+0x8` and command id `0x42` | I |
| `0x7004dcc7c8` | vtable slot 41: tail-calls `f_7004cc8e34` with this`+0x8` and command id `0x43` | I |
| `0x7004dcc7d4` | vtable slot 42: bool-masks `x1` and tail-calls `f_7004cd205c` with command id `0x44` | I |
| `0x7004dcc7e4` | vtable slot 43: tail-calls `f_7004cc8e34` with this`+0x8` and command id `0x45` | I |
| `0x7004dcc7f0` | vtable slot 44: passes `x1` and the 8-byte argument from `x2` (in `x3`) to `f_7004cd50d0` with id `0x46` in `x4` | I |
| `0x7004dcc808` | vtable slot 45: tail-calls the 336-byte dispatcher `f_7004dccbd0` with this`+0x8` and id `0x47` in `x3` | I |
| `0x7004dcc814` | vtable slot 46: passes `x1` through and tail-calls `f_7004ccc820` with command id `0x48` | I |
| `0x7004dcc824` | vtable slot 47: passes `x1` through and tail-calls `f_7004ccc820` with command id `0x50` | I |
| `0x7004dcc834` | vtable slot 48: tail-calls `f_7004cc65d8` with this`+0x8` and command id `0x5a` | I |
| `0x7004dcc840` | vtable slot 49: tail-calls `f_7004cd2f80` with this`+0x8` and command id `0x5b` | I |
| `0x7004dcc84c` | vtable slot 50: bool-masks `x1` and tail-calls `f_7004cd205c` with command id `0x64` | I |
| `0x7004dcc85c` | vtable slot 51: loads the 8-byte argument at `x1` into `x2` and tail-calls `f_7004dccd20` with id `0x6e`... | I |
| `0x7004dcc870` | vtable slot 52: passes `x1` through and tail-calls `f_7004ccc820` with command id `0x78` | I |
| `0x7004dcc880` | vtable slot 53: bool-masks `x1` and tail-calls `f_7004cd205c` with command id `0x82` | I |
| `0x7004dcc890` | vtable slot 54: out-slot at `x0+0x30` to the trampoline `f_7004dccef0` with `x1`=0, then `f_7004cc4da4` | I |
| `0x7004dcc924` | vtable slot 55: returns this`+0x8`; last slot of vtable `0x7005750d80` | I |
| `0x7004dcc92c` | non-virtual this-adjustment thunk for the `0x7005750d80` class: returns `x0-0x18` | I |
| `0x7004dcc934` | `nn::sf` IPC entry with `x4` saved: session `x0+0x8`, command word `x0+0x10`, hipc/cmif helpers, no handl... | C |
| `0x7004dcca80` | `nn::sf` IPC entry taking a 3rd argument in `x3`: session `x0+0x8`, command word `x0+0x10`, 6 callers inc... | C |
| `0x7004dccbd0` | byte-identical twin of `0x7004dcca80`: `nn::sf` IPC entry with `x3` as third argument, reached from vta... | C |
| `0x7004dccd20` | `nn::sf` IPC entry behind vtable slot 51: `x3` as third argument plus an extra call to `f_7004c9a0f0` b... | C |
| `0x7004dccef0` | argument-block trampoline for vtable slot 54: invokes the handler at `x0+0x8` with `x1` = `0x38`, `x2` = 0x8 | I |
| `0x7004dccf9c` | vtable slot 0 of `0x7005751018`: adds `0x28` to this and tail-calls `f_7005232ba0` (`nn::sf::impl`) | C |
| `0x7004dccfa4` | vtable slot 1 of `0x7005751018`: `nn::sf::impl` test on this`+0x28`, then `f_7004cc4130` on this`+0x8` | C |
| `0x7004dccffc` | vtable slot 2: returns this`+0x20` for the `0x7005751018` class | I |
| `0x7004dcd004` | vtable slot 4: takes the pointer at `x1` (zeroing it) into `f_7004cd55a8` with this`+0x8` and command id 0 | I |
| `0x7004dcd050` | vtable slot 5: same ownership transfer as slot 4 but with command id 1 in `x2` | I |
| `0x7004dcd09c` | vtable slot 6: out-slot at `x0+0x30` to `f_7004dcd158` with `x1`=0, then `f_7004cc4da4` | I |
| `0x7004dcd130` | vtable slot 7: tail-calls `f_7004cd2f80` with this`+0x8` and command id 3 | I |
| `0x7004dcd13c` | vtable slot 8: tail-calls `f_7004cc637c` with this`+0x8` and command id 4 | I |
| `0x7004dcd148` | vtable slot 9: returns this`+0x8`; last slot of vtable `0x7005751018` | I |
| `0x7004dcd150` | non-virtual this-adjustment thunk for the `0x7005751018` class: returns `x0-0x18` | I |
| `0x7004dcd158` | most-called trampoline here (17 callers): invokes the handler at `x0+0x8` with a `0x38`-byte, 8-align... | I |
| `0x7004dcd204` | vtable slot 0 of `0x7005751140`: adds `0x28` to this and tail-calls `f_7005232ba0` (`nn::sf::impl`) | C |
| `0x7004dcd20c` | vtable slot 1 of `0x7005751140`: `nn::sf::impl` test on this`+0x28`, then `f_7004cc4130` on this`+0x8` | C |
| `0x7004dcd264` | vtable slot 2: returns this`+0x20` for the `0x7005751140` class | I |
| `0x7004dcd26c` | vtable slot 4: out-slot at `x0+0x30` to `f_7004dcd3b0` with `x1`=0, then `f_7004cc4da4` | I |
| `0x7004dcd300` | vtable slot 5: second out-slot dispatch of this class, to `f_7004dcd8c4` with `x1`=0, then `f_7004cc4da4` | I |
| `0x7004dcd394` | vtable slot 6: calls `nn::diag::detail` then tail-calls the accessor `f_7004dcd3a0` | C |
| `0x7004dcd3a0` | vtable slot 7: returns this`+0x8`; reached only from the slot-6 wrapper at `0x7004dcd394` | I |
| `0x7004dcd3a8` | non-virtual this-adjustment thunk for the `0x7005751140` class: returns `x0-0x18` | I |
| `0x7004dcd3b0` | single-caller trampoline: invokes the handler at `x0+0x8` with a `0x38`-byte, 8-aligned block; only 0... | I |
| `0x7004dcd45c` | vtable slot 0 of `0x7005751258`: adds `0x28` to this and tail-calls `f_7005232ba0` (`nn::sf::impl`) | C |
| `0x7004dcd464` | vtable slot 1 of `0x7005751258`: `nn::sf::impl` test on this`+0x28`, then `f_7004cc4130` on this`+0x8` | C |
| `0x7004dcd4bc` | vtable slot 2: returns this`+0x20` for the `0x7005751258` class | I |
| `0x7004dcd4c4` | vtable slot 4: tail-calls `f_7004cc65d8` with this`+0x8` and command id 0 in `x2` | I |
| `0x7004dcd4d0` | vtable slot 5: passes the 8-byte argument from `x2` in `x3` and tail-calls `f_7004dcd508` with id 0xa | I |
| `0x7004dcd4e4` | vtable slot 6: same argument forwarding but to `f_7004dcd6e4` with command id 0xb in `x4` | I |
| `0x7004dcd4f8` | vtable slot 7: returns this`+0x8`; last slot of vtable `0x7005751258` | I |

</details>

---

_Generated by `tools/map_functions_doc.py` from `work/map/index/` (and `work/map/saves/schema.json` for Save schema). `tools/map_roles.py` and `tools/save_schema.py` build that input from the game's code and saves. The pages are rebuilt on every run, so edit the tools, not the output._
