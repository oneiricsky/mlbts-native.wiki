_Tags: C string, symbol or import; I inferred via shape of code or call graph; H inferred via neighbours._

Region D, part 3 of 3: 1,732 functions read from their own code (96 confirmed by a string or a named callee, 1,635 inferred from the operations, 1 guesses). The roles are unverified; the audit is on [Read roles](Read-roles).

Rows are in address order, folded in 256 KB bands. The columns are the address, the role in plain words, and the tag that records what the reader relied on.

<details>
<summary><code>0x7001300000</code> to <code>0x700133ffff</code> · 59 functions</summary>

| Address | Role | Tag |
|---|---|---|
| `0x7001335e24` | dispatches opcodes `0x13`..`0x16` and `0x20` to two handlers | I |
| `0x7001335e58` | rebuilds the `+0x4638` state via `f_7000dcfcd4` and three draw calls | I |
| `0x7001335fa8` | advances state `+0x4634` to 2 and sets its flag byte `+0x8` | I |
| `0x7001335fdc` | state machine on `+0x4634` calling `f_70016703f0` and `f_7000dcfcd4` | I |
| `0x700133643c` | resets the `+0x4634` sub-state and increments counter `+0xc` | I |
| `0x7001336554` | builds a `0x1d` sprite command and calls `f_700133724c` | I |
| `0x70013365c0` | on flag byte `+0x1` submits a `0x14` command via `f_70003d83f8` | I |
| `0x7001336994` | handles input ids `0x47`/`0x4c` and submits a `0x16` command | I |
| `0x7001336bac` | increments counter `+0x10` and queries `f_7000dcef8c` | I |
| `0x7001336e28` | on opcode `0x93` calls `f_70013576dc` on the `+0x18` payload | I |
| `0x7001336f0c` | handles opcodes `0x8a`/`0x8b`, sets byte `+0x1` and clears `+0xa` | I |
| `0x7001336f50` | maps opcode `0x132`/`0x135` to a flag then calls `f_7000dce8f4` | I |
| `0x700133724c` | if byte `+0x4620` is set, tears down the `+0x3908` sub-object | I |
| `0x700133730c` | clears `+0x45b0`/`+0x4630` and rebuilds the `+0x40f0` list | I |
| `0x70013373c0` | resets state `+0x4634` and rebuilds sub-objects via `f_700133724c` | I |
| `0x7001338e74` | constructor: initialises `+0x548`/`+0x558` with the (none) default | C |
| `0x7001338ed4` | constructor: sets vtable and initialises the `+0x558` member | I |
| `0x7001338fc8` | reloads save data via `ReloadSaveData` and `PA_SAVE`.BIN | C |
| `0x70013391a0` | SKAT parameter setup switching on type `+0x8`, warns if unset | C |
| `0x70013392c4` | saves registers, calls `f_70003dfc0c` on `x1`+8, dispatches via `+0x30` | I |
| `0x70013393b8` | calls `f_70003d3e5c` on field `+0x560` then resets child objects | I |
| `0x70013394a8` | once-guard on byte `+0x592`, then calls `f_70003ee6c8` and `f_7001328ee4` | I |
| `0x7001339540` | clears dword `+0x59c` and tail-calls `f_70003ee694` | I |
| `0x7001339550` | updates overlay state at `+0x59c`, clears `+0x595`, calls `f_70018c1360` | I |
| `0x7001339970` | once-guard on byte `+0x593` then calls `f_7000dcfcd4` and `f_7000dd9910` | I |
| `0x7001339a60` | tests byte `+0x590`, runs long update, clears it, calls `f_7000dd9728` | I |
| `0x700133a228` | tests byte `+0x5bc` through `+0xbb0` then calls `f_7000dcfcd4` and `f_7000dd9728` | I |
| `0x700133a470` | builds stack args then calls `f_70018450e8` and `f_7000dd4404` | I |
| `0x700133a898` | fetches object via `f_7000dcfcd4`, dispatches `+0x30`, branches on sign | I |
| `0x700133aa0c` | formats stack args, converts via `f_700181c83c`, tail-calls `f_70018a4748` at `+0xa79` | I |
| `0x700133ac44` | destructor: calls `f_70003d4138` then frees via `f_70005b19d0` | I |
| `0x700133ac68` | calls `f_70003d08b8`, stores result at +0, clears byte +8 | I |
| `0x700133acfc` | loads [`+0x0`], calls `f_70003d0924`, tail-calls `f_70005e6830`(`0x1c`) | I |
| `0x700133ad38` | if flag `+0xe` set, posts message `0x11e` then another with `x3`=3 | I |
| `0x700133add4` | sets blend to 1.0f via `f_70003d22b0`, clears +8, resumes `f_70003d0d4c` | I |
| `0x700133ae08` | stores 4 at [obj+8] and posts message `0x112` | I |
| `0x700133ae48` | forwards object at [`+0x0`] and int argument to `f_70003d2734` | I |
| `0x700133ae58` | switches on field +8, builds message `0x10e` via `f_70005e6b40` | I |
| `0x700133b03c` | sets byte +8, calls `f_70003d25c8`, then `f_70003d6ca0` if bit 0 | I |
| `0x700133b0d0` | stops sound `0x1c` via `f_70005e69d0` then starts sound `0x112` | I |
| `0x700133b1c0` | if byte `+0xe` set, tail-calls `f_70003d2ca4` | I |
| `0x700133b1d4` | calls `f_7000dcfce4` and stores sub-object at `+0x438` in this | I |
| `0x700133b56c` | switches on event ids `0x127-0x13d` then tail-calls `f_70005e69d0`(`0x262`) | I |
| `0x700133b7a4` | destructor: calls `f_7000d54c68` then frees the object | I |
| `0x700133b7c8` | constructs child at +8, allocates `0x10` bytes, posts `f_70005e6830` | I |
| `0x700133b9d0` | dispatches on event ids `0x11a`/`0x16c`/`0x135` then tail-calls `f_7000d74150` | I |
| `0x700133c224` | destructor: installs vtables from `+0x240`, calls `f_7000d74150`, frees | I |
| `0x700133c6b8` | resets fields `+0x18`..`+0x30` for event ids `0x242`/`0x11e` | I |
| `0x700133cec8` | reads `+0x18`, calls `f_7000e23cec`, then virtual `+0xb8` dispatch | I |
| `0x700133d0b8` | large builder: clears `+0x28` and loops to `0xc00`, tail `f_7001c1fb40` | I |
| `0x700133e0ec` | reads `+0x18`, calls `f_7000d6b8bc` on [`+0xb30`], updates state | I |
| `0x700133e40c` | virtual call at vtable`+0x148` then `f_700165b6d8` and `f_700133e580` | I |
| `0x700133e580` | queries `f_70008e41d0`, takes [`+0xc60`], calls `f_7001323654` | I |
| `0x700133efe4` | calls `f_70013403f0` twice then `f_7000d20cdc` and frees temp objects | I |
| `0x700133fcc0` | bounds-checks byte `x1` below 8, forwards to `f_7001340d98` | I |
| `0x700133fd90` | bounds-checks index `x0` below 8, calls `f_7001340ddc` on [`+0x7d8`] | I |
| `0x700133fe20` | bounds-checks index below 8, tests byte at entry+len+3 | I |
| `0x700133fec0` | selects 4 or byte [`+0x7d0`] by flag bit, calls `f_7001341060` | I |
| `0x700133ff80` | maps flag bit to 4 or byte [`+0x7d0`] then calls `f_7001341060` | I |

</details>
<details>
<summary><code>0x7001340000</code> to <code>0x700137ffff</code> · 715 functions</summary>

| Address | Role | Tag |
|---|---|---|
| `0x7001340040` | compares record byte `+0xf33` with 1, initialises via `f_7001342ac4` | I |
| `0x70013400e0` | if record byte `+0xf33` below 1, sets up via `f_7001342ac4` | I |
| `0x7001340160` | compares argument byte to record `+0xf33` and table [`+0x7d8`] | I |
| `0x7001340250` | compares byte argument against entry byte from table [`+0x7d8`] | I |
| `0x70013402e0` | reads [`+0x678`], calls `f_7001340e18` then posts `f_70005e6b40` | I |
| `0x70013403d0` | indexes `0x790`-byte records at [`+0x7d8`], tail-calls `f_7001340e68` | I |
| `0x7001340410` | looks up record field `+0x510` then tail-calls `f_7001344274` | I |
| `0x7001340470` | checks flag bit and `+0xd68`, calls `f_7001341060` over tables `+0x7d0`/`+0x7d8` | I |
| `0x7001340640` | bounds-checks `x0` at most 7, recurses `f_7001340640` with `x1`=8 | I |
| `0x70013407e8` | installs vtable from `+0xc8` and zeroes fields +8/`+0x10` | I |
| `0x7001340800` | vtable slot 0: installs vtable `+0xc8`, walks list at +8 | I |
| `0x700134086c` | deleting destructor: calls `f_7001340800` then frees | I |
| `0x7001340890` | returns whether global at `+0xea0` is set, storing it at *`x0` | I |
| `0x70013408c0` | walks list at +8 with `x1`, clears count at *`x2` | I |
| `0x7001340950` | iterates list at +8 calling virtual slot `+0x30` | I |
| `0x70013409a0` | walks list at +8 to its tail then stores `x1` at `+0x18` | I |
| `0x7001340bb0` | initialises `0x4b8`-byte record: header `0xf00`, memset, clears `+0x510` | I |
| `0x7001340c94` | zeroes blocks of `0x194` and `0x308` bytes with memset | I |
| `0x7001340d6c` | calls `f_7001340950` on [`+0xd60`] then virtual `+0x40` | I |
| `0x7001340d98` | writes byte at +3+`x1`, updates counts `+0xc` and flags `+0x14` | I |
| `0x7001340ddc` | copies presence byte +5+`x1` to +3+`x1` and refreshes counts | I |
| `0x7001340e18` | if byte +2 set, initialises panel fields `+0x4c4`..`+0x4d8` | I |
| `0x7001340e68` | clears fields `+0x4c8`..`+0x4d8` and sets byte `+0x4c4` | I |
| `0x7001340e80` | invokes callback at [`+0x798`] then callback at `+0x10` | I |
| `0x7001340efc` | invokes callback at [`+0x7a0`] then callback at `+0x10` | I |
| `0x7001340f78` | stores argument byte at +2 then zeroes `0x194` bytes at `+0xc` | I |
| `0x7001341070` | scales integer `x2` by float 0.0332, clamps, returns result | I |
| `0x70013410e0` | clamps `x1` to 63, big switch on `x3`, calls `f_70013f1050` | I |
| `0x70013417d0` | counts shifted bits of `x1` selected by mask `0x160000` | I |
| `0x7001341800` | allocates record array, constructs via `f_7001340bb0`, dispatches `+0x40` | I |
| `0x7001341984` | finds or inserts key `x0` in table at [`+0xf28`]`+0xea8` | I |
| `0x7001341a34` | removes key `x0` from 4-slot table at `+0xea8`, zeroing entries | I |
| `0x7001341acc` | finds or inserts key `x0` in table at [`+0xf28`]`+0xee8` | I |
| `0x7001341b7c` | removes key `x0` from table `+0xee8` then tail-calls `f_7001341c20` | I |
| `0x7001341c20` | copies record from `x6` and calls four field-copy helpers | I |
| `0x7001341f74` | copies two bytes from `x1` to +7 and a byte string | I |
| `0x7001342070` | copies 4 bytes to `+0x528` and extracts two flag bits | I |
| `0x7001342140` | loops `0x40` records at `+0x748` calling `f_70013410e0` and `f_7001342620` | I |
| `0x700134223c` | computes rotation angles with atan2f over vector inputs | I |
| `0x7001342620` | builds quaternion from three floats with acosf, sinf, cosf | I |
| `0x70013427b0` | if `+0x554` equals 1, blends rotation via `f_70013f020c` and `f_70013f1050` | I |
| `0x7001342ac4` | stores args at `+0x1a4`..`+0x1b8` and a constant at `+0xf34` | I |
| `0x7001342b58` | zeroes struct fields and stores byte 7 at `+0x28` | I |
| `0x7001342b70` | constructs object then calls `nn::account::Initialize`, `TryOpenPreselectedUser`, `GetUserId` | C |
| `0x7001342f84` | deleting destructor: calls `f_7001342d50` then frees | I |
| `0x7001342fa8` | singleton: operator new, construct via `f_7001342b70`, store at `+0xea0` | I |
| `0x7001342ff0` | calls `f_7001341984` then tail-calls `f_7001341acc` with [`+0x7b8`] | I |
| `0x7001343028` | compares key `+0x20` and rewrites counter at [`+0x7c0`] | I |
| `0x7001343190` | scans bytes of string at `+0x18` comparing with counter | I |
| `0x70013432f4` | copies `0x20` bytes from `+0x30` and returns flag from `+0x48` | I |
| `0x700134331c` | polls `nn::oe::GetCurrentFocusState` and dispatches dashboard-enter work | C |
| `0x70013435a8` | zero-initialises fields +0 through `+0x84` of a struct | I |
| `0x70013435c4` | unlinks child at `+0x10` and frees it | I |
| `0x70013435e0` | enumerates `nn::hid` vibration devices and builds handle list | C |
| `0x7001343c60` | polls `nn::hid::GetSupportedNpadStyleSet` and maps pad state to input | C |
| `0x7001343fd0` | checks [`+0x840`] then sends `nn::hid::SendVibrationValue` | C |
| `0x70013441dc` | memcpy into vibration struct then `f_70005e8834` and `f_70005e6b40` | I |
| `0x7001344274` | builds `nn::hid::ControllerSupportArg` and calls `nn::hid::ShowControllerSupport` | C |
| `0x7001344390` | initialises npad and sets supported style set `0x1f` or 7 | C |
| `0x70013445a0` | vtable slot 0: installs vtable `+0x808`, frees `+0x20` buffer | I |
| `0x7001344610` | deleting destructor: calls `f_70013445a0` then frees | I |
| `0x700134483c` | queries `nn::hid::GetNpadState` and returns id 1 | C |
| `0x7001344a34` | returns bit 0 of `nn::hid::GetNpadStyleSet` | C |
| `0x7001344a50` | queries `nn::hid::GetNpadState` and returns 4 | C |
| `0x7001344c48` | returns bit 2 of `nn::hid::GetNpadStyleSet` | C |
| `0x7001344c64` | queries `nn::hid::GetNpadState` and maps to button 8 or `0x19` | C |
| `0x7001344df0` | returns bit 3 of `nn::hid::GetNpadStyleSet` | C |
| `0x7001344e0c` | queries `nn::hid::GetNpadState` and maps to button `0x10` or `0x19` | C |
| `0x7001344f98` | returns bit 4 of `nn::hid::GetNpadStyleSet` | C |
| `0x7001344fb4` | queries `nn::hid::GetNpadState` and returns 2 | C |
| `0x70013451ac` | returns bit 1 of `nn::hid::GetNpadStyleSet` | C |
| `0x70013451e4` | constructs object via `f_700134521c` and installs vtable from `+0x2d0` | I |
| `0x700134521c` | installs vtable from `+0x330` and zeroes fields +8..`+0x18` | I |
| `0x7001345248` | allocates `0x60`-byte touch object and calls `nn::hid::InitializeTouchScreen` | C |
| `0x70013452d8` | deleting destructor: calls `f_7001345294` then frees | I |
| `0x7001345310` | reads hid::`GetTouchScreenStates` and stores touch points | C |
| `0x700134546c` | constructs `0x308`-byte object and registers it via `f_7001346bcc` | I |
| `0x70013454f8` | installs two vtables from `+0x838` and unregisters via `f_7001346c00` | I |
| `0x700134554c` | deleting destructor: calls `f_70013454f8` then frees | I |
| `0x7001345570` | deleting destructor for embedded sub-object at -8, then frees | I |
| `0x7001345620` | touch handler: atan2f geometry and logging via `f_7001345e08` | I |
| `0x7001345f0c` | copies 13-character name with strncpy and terminates at `+0x1c` | I |
| `0x7001345f3c` | constructs save-slot struct: type 0xb and three sub-objects | I |
| `0x7001345ffc` | returns bit `x0` of constant `0x29` with bounds test below 6 | I |
| `0x7001346014` | looks up string offset in 11-entry table at `+0xb4`, base `+0xc29` | I |
| `0x700134603c` | constructs save-slot with vtable from `+0x840` and marks byte `+0x258` | I |
| `0x700134607c` | bounds-checks index below count `+0x20`, reads pointer at `+0x28`+32*i | I |
| `0x70013460a0` | validates source record type below 3 then copies callback entry | I |
| `0x7001346190` | creates thread objects via `nn::os::GetCurrentThread` and installs handler | C |
| `0x7001346280` | thread shutdown: signals, usleep, destroys mutex, frees object | C |
| `0x7001346390` | drains queue at `+0x20` calling virtual slot `+0x60` | I |
| `0x700134649c` | forwards to virtual `+0x20` on queue object at `+0x20` | I |
| `0x7001346528` | calls virtual `+0x20` on queued object at `+0x20` | I |
| `0x700134658c` | forwards four arguments to virtual slot 0 of object `+0x20` | I |
| `0x7001346634` | constructs touch object, clears `+0x20`/`+0x50`, vtable from `+0x860` | I |
| `0x7001346858` | deleting destructor: calls `f_70013466f0` then frees | I |
| `0x7001346bcc` | appends pointer to registry at `+0xf88` capped at 10 entries | I |
| `0x7001346c00` | linear search of registry at `+0xf88` for pointer `x0` | I |
| `0x7001346e30` | initialises fields `+0x80`..`+0x108` and vtable from `+0xfd8` | I |
| `0x7001346eb0` | constructs big object: allocates, memset, calls `f_7001347190` and `f_70013a86a0` | I |
| `0x7001347190` | allocates `0x20`-byte object and builds arrays via `f_70003cc218`/`f_70003cc314` | I |
| `0x7001347800` | bounds-checks index against `+0xc` then records entry via `f_700134c100` | I |
| `0x7001347970` | one-time `__cxa_guard` setup of table using [`+0xc80`]/[`+0xc88`] | I |
| `0x7001347be0` | bounds-checks slot `x1` below `0x12` and stores `x2` at entry`+0xc` | I |
| `0x7001347c2c` | allocates `0x30`-byte object and sets bytes `+0xe8`/`+0xe9` | I |
| `0x7001347ca0` | clears `0x98`-byte table then releases children via `f_7001347db0` | I |
| `0x7001347db0` | releases object at `+0x140` and frees buffers when `+0x28` set | I |
| `0x7001347f94` | bounds-checks slot `x1` and forwards to virtual `+0xd0` | I |
| `0x7001347fbc` | bounds-checks slot `x2` and forwards to virtual `+0xb0` with masked flag | I |
| `0x7001347fe4` | bounds-checks id from *`x2` and forwards to virtual `+0xb8` | I |
| `0x700134800c` | validates `x3` below `0x12` then calls `f_70003cdb10` on slot | I |
| `0x70013480fc` | bounds-checks slot `x2` and forwards to virtual `+0x60` with `x3`/`x4` | I |
| `0x7001348130` | bounds-checks slot, gets `+0x140`, calls `f_700134c100` then virtual `+0x30` | I |
| `0x70013481d8` | passes `x1` by address to `f_70003cc090` on object `+0x98` | I |
| `0x7001348210` | bounds-checks slot `x2` and tests its field, returns bool | I |
| `0x70013482b0` | bounds-checks slot `x2` and returns a field of the entry | I |
| `0x7001348340` | indexes slot `x2` and tail-calls `f_7001348360` with `x3`=`x4` | I |
| `0x7001348360` | allocator setup: operator new, memset, warns via `f_70005367c8` | I |
| `0x70013488c0` | bounds-checks slot `x2` and reads entry field | I |
| `0x70013489b0` | bounds-checks slot `x2`, dereferences table, returns field | I |
| `0x7001348aa0` | bounds-checks slot `x2` and returns a value from the entry | I |
| `0x7001348b84` | bounds-checks slot, forwards to virtual, returns `+0x10` field | I |
| `0x7001348bc0` | bounds-checks slot, calls virtual `+0x70`, reads `+0x10` | I |
| `0x7001348bf8` | bounds-checks slot and tail-calls `f_7001348c30` with `+0xc0`/`+0xc8` | I |
| `0x7001348c30` | copies `0xff`-byte name to `+0x38` and builds resource handle | I |
| `0x7001348ec0` | bounds-checks slot and tail-calls `f_7001348eec` with `+0xc0`/`+0xc8` | I |
| `0x7001348eec` | if `+0x20` set, copies name to `+0x38` and creates resource | I |
| `0x70013490a4` | reads ids `+0x28`/`+0x288` and tail-calls `f_70013490d0` on second slot | I |
| `0x70013490d0` | allocates array, sorts via `f_700134aff0`, stores count at `+0xc` | I |
| `0x700134946c` | bounds-checks slot `x1` and returns int field `+0xc` | I |
| `0x700134948c` | bounds-checks slot `x1` and returns int field `+0x10` | I |
| `0x70013494ac` | bounds-checks slot `x2` and computes a float from fields `+0xc`/`+0x10` | I |
| `0x7001349548` | compares entry field `+0xc` with `x1`, returns 0.0f or 1.0f | I |
| `0x7001349590` | tests entry field `+0xc` above `x1` then calls `f_7001349608` | I |
| `0x7001349608` | bounds-checks slot `x2` and resolves entry via `f_70003cc090` | I |
| `0x7001349700` | bounds-checks slot `x2` and forwards to virtual `+0x78` | I |
| `0x7001349760` | calls `f_7001349608` then tests entry flag against `x19` mask | I |
| `0x70013497b4` | builds a transform from entry, calling `f_70013ee99c`, `f_70013eafc8`, `f_70013ee578` | I |
| `0x7001349b20` | virtual call vtable`+0x20` on [`+0xf0`] then memcpy result | I |
| `0x7001349c3c` | two virtual calls (`+0x20` then `+0x30`) and clears byte -4 | I |
| `0x7001349c7c` | allocates and registers object using pool init and `f_70013a86a0` | I |
| `0x7001349ea8` | releases object: `f_70013a85f8` then free via `f_70012efa10` | I |
| `0x700134a054` | calls `f_70013497b4` with `x5`=1 and copies result to *`x19` | I |
| `0x700134a0c0` | resolves [`+0x898`] via `f_7001349608` then calls `f_70003cc63c` | I |
| `0x700134a150` | resolves [`+0x898`] with `x2`/`x3` and calls `f_70003cc63c` | I |
| `0x700134a1e0` | bounds-checks slot `x2` and calls virtual `+0x78` for a value | I |
| `0x700134a234` | bounds-checks slot `x2` and tail-calls `f_7001347800` | I |
| `0x700134a250` | resizes buffer for slot `x1` and stores count `x2` at entry`+0xc` | I |
| `0x700134a300` | indexes slot `x1` and tail-calls `f_700134a30c` | I |
| `0x700134a30c` | thread-safe lazy init of singleton using [`+0xc80`]/[`+0xc88`] | I |
| `0x700134a440` | copies id `+0x28c` and one element into slot `x1` array | I |
| `0x700134a4c0` | iterates 8-byte entries clearing them while flag `x22` set | I |
| `0x700134a544` | bounds-checks id from *`x2` and forwards to virtual `+0xa0` | I |
| `0x700134a570` | builds list: allocates via `f_700134c100` and formats via `f_70003cc5e0` | I |
| `0x700134a800` | constructs object: vtable from `+0x6a8`, zeroes `+0x10`..`+0x38` | I |
| `0x700134a82c` | deleting destructor: calls `f_700134e1bc` then frees | I |
| `0x700134a870` | loads asset: copies name, allocates buffers, calls `f_700134d5d8` | I |
| `0x700134ae48` | virtual `+0x78` then reads 16-bit count at `+0xc`, tail `f_7000574c40` | I |
| `0x700134afd0` | comparator: compares two dwords returning 0, 1 or -1 | I |
| `0x700134aff0` | sorts an array with qsort using count and comparator | C |
| `0x700134b190` | guarded static init comparing `LD32[x2]` float against 1 | C |
| `0x700134b360` | masks pointer from `LD32[x21]` and tails `f_700134b4f0` | I |
| `0x700134b4f0` | large update over object`+0x178` calling `f_700134ca40` and `f_700134cde0` | I |
| `0x700134c080` | constructor: clears `+0x8`, installs pointers at `+0x108` and `+0x130` | I |
| `0x700134c100` | virtual dispatch via `+0x58` then calls `f_70013a8c40` | I |
| `0x700134c280` | allocates array sized from `LD32[x0]` and fills elements | I |
| `0x700134c430` | recursive traversal dispatching through vtable `+0x0`/`+0x20`, calls `f_700134c280` | I |
| `0x700134ca40` | walks children via `f_700134ccc0` and `f_700134c570` | I |
| `0x700134ccc0` | tests flag `LD32[x19-0x18]` and calls `f_70005748e0` | I |
| `0x700134cde0` | calls `f_70013a8c2c` and `f_70013a90d0` then tails `f_7000574830` | I |
| `0x700134d4d0` | branches on `LD32[x19-0x50]`==2 and calls `f_700134dadc` | I |
| `0x700134d5d8` | initialises fields `+0xc`/`+0x30`/`+0x40` and calls `f_700012d020` | I |
| `0x700134d670` | destructor: frees `+0x48`, zeroes `+0x40` when `+0x44` set | I |
| `0x700134d6b8` | deleting destructor calling `f_700134d670` then free | I |
| `0x700134d6e0` | allocates buffer with new[] and calls `f_700134c100` | I |
| `0x700134d904` | calls `f_70005748e0` twice and stores result at object`-0x40` | I |
| `0x700134d94c` | virtual dispatch then calls `f_70013a8c2c` and `f_70013a90d0` | I |
| `0x700134da68` | returns sub-object from `LD64[this-0x30]` or null | I |
| `0x700134dadc` | iterates children calling `f_700134da68` under lock calls | I |
| `0x700134e154` | deleting destructor: restores vtable, calls `f_7001347db0`, frees | I |
| `0x700134e1bc` | sets vtable from `+0x698` then tails `f_7001347db0` | I |
| `0x700134e1d0` | deleting destructor: restores vtable, calls `f_7001347db0`, frees | I |
| `0x700134e370` | releases buffer at `+0x8` when `+0x4` non-zero | I |
| `0x700134e3f0` | large copy routine gated by `x1` calling `f_70013ee514` | I |
| `0x700134e9c0` | early-outs on `+0x190` bit 11 then calls `f_70013a8244` | I |
| `0x700134eb20` | allocates and memsets buffer, calls `f_7001346e24` and `f_7001349608` | I |
| `0x700134f0f4` | forwarder calling `f_7001346e24` then `f_7001349608` | I |
| `0x700134f154` | flag dispatcher calling `f_700134f250`, `f_700134f448`, `f_700134f5c8` | I |
| `0x700134f250` | clears `+0xf4` bits then runs `f_700134889c` and `f_70013872e4` | I |
| `0x700134f448` | calls `f_70013625d4` then tails `f_700134ff44` | I |
| `0x700134f5c8` | branches on `+0x44` to `f_700135029c` or `f_7001350494` | I |
| `0x700134f710` | initialises sub-object at `+0x18` and installs update callbacks | I |
| `0x700134f890` | clears `+0x9c` and `+0xf4` bits then calls `f_7001350f70` | I |
| `0x700134fad4` | tiny wrapper: `f_7001346e24` then tail `f_7001349448` | I |
| `0x700134fb00` | returns 1 when index `x0` exceeds `0x12` | I |
| `0x700134fb50` | clears [`+0x1a8`] when `+0x190` bit 1 set | I |
| `0x700134fb64` | clears `+0xf4` bit 0 and zeroes `+0x198`->`+0x7c` | I |
| `0x700134fb80` | iterates `LD32[x0+0x50]` entries calling `f_70013a8ae0` | I |
| `0x700134fc0c` | forwards `+0x198` and `+0x38` fields to `f_700134889c` | I |
| `0x700134fc50` | updates `+0x1e8` state via `f_700137f490` and `f_700137f7d0` | I |
| `0x700134fd6c` | forwards [`+0x20`]`+0x248` to `f_700137f490` family | I |
| `0x700134ff44` | computes sinf-based value then calls `f_70013500e8` | C |
| `0x70013500e8` | checks `+0x191` bit 3 and `+0x1f0` field then calls `f_70013890e8` | I |
| `0x7001350230` | null-guarded call to `f_70013ac3e0` returning its result | I |
| `0x700135027c` | returns float sum of `+0x198+0x6c` and `+0x70` | I |
| `0x700135029c` | runs `+0x44`-gated update calling `f_7001348bc0` and `f_7001350618` | I |
| `0x7001350494` | reads `LD16[+0x4a]` bit and tails `f_7001350618` | I |
| `0x7001350530` | writes float flag to `+0x90` then calls `f_700137f488` | I |
| `0x7001350618` | clears `+0xf4` bits and calls `f_7001349590` and `f_70013488c0` | I |
| `0x70013507c0` | reads 16-bit `+0x4c`/`+0x4e` fields and calls `f_700135898c` | I |
| `0x7001350900` | null-guarded wrapper calling `f_7001349448` and `f_70013a8e08` | I |
| `0x7001350960` | returns float 0.0 after calling `f_7001389094` and `f_7001349548` | I |
| `0x7001350a78` | looks up key at `+0x8`/`+0xc` then calls `f_7001350ca4` | I |
| `0x7001350c24` | returns [`+0x1c0`]`+0x40` when `+0x190` bit 2 set | I |
| `0x7001350c68` | tiny wrapper: `f_7001346e24` then tail `f_7001349548` | I |
| `0x7001350c94` | sets flag bit `0x100` in `+0xd4` | I |
| `0x7001350ca4` | `+0x190` bit 1 gate dispatching on index above `0x1a` | I |
| `0x7001350ee4` | null-guarded lookup calling `f_7001349608` and `f_70003ce320` | I |
| `0x7001350f44` | clears `+0x9c` bit 2 and `+0xf4` bit 3, writes `+0xf8` | I |
| `0x7001350f70` | `+0x191` bit 0 update calling `f_7001354600` and `f_700138646c` | I |
| `0x7001351190` | `+0x190` bit 6 gate calling `f_700134a054` and `f_7001355c18` | I |
| `0x7001351410` | bounded indexed lookup at [this + index*8] | I |
| `0x7001351540` | computes sin/cos rotation and calls `f_70013ee514` | C |
| `0x7001351648` | sequencer calling `f_7001360c3c`, `f_7001360d00`, `f_7001360e68` then tail `f_700134e9c0` | I |
| `0x7001351700` | dispatches on `+0xd4` low bits and stores byte at `+0x3c` | I |
| `0x7001351898` | `+0xd4`-gated call to `f_700134e3f0` then tail `f_7001361908` | I |
| `0x70013519b0` | `+0xd4`-gated call to `f_700134eb20` and `f_70013598e8` | I |
| `0x7001351af0` | constructor zeroing `+0x40`/`+0x50` and `+0x198` using `+0x928` vtables | I |
| `0x7001351ce0` | resets `+0x20`/`+0x30`/`+0x198` and calls `f_700055a810` | I |
| `0x7001351e50` | destructor setting vtables from `+0x928` and calling `f_7001351ef0` | I |
| `0x7001351ef0` | frees pointer array at `+0x58` and recurses into `f_7001351e50` | I |
| `0x7001352084` | deleting destructor: `f_7001351e50` then free | I |
| `0x70013520a8` | deleting destructor for sub-object at this`-0x18` | I |
| `0x70013520d0` | wrapper around `f_7001346e24` tailing `f_7001346eb0` or `f_7001352120` | I |
| `0x7001352120` | parses `AuxiliaryNodes` text with strtok and atof into an array | C |
| `0x7001352520` | rebuilds float array between `+0x0` and `+0x4` with new[] | I |
| `0x7001352770` | builds list of allocated nodes via `f_70013530b0` and `f_70013a8920` | I |
| `0x70013530b0` | copies buffer, freeing old and allocating new | I |
| `0x70013531d0` | constructor installing vtable from `+0xaa8` then tail `f_7000536690` | I |
| `0x70013532d0` | clears [`+0x1e0`]`+0x88` | I |
| `0x70013532e0` | index-bounded lookup calling `f_70012ef228` on `+0x28` | I |
| `0x7001353440` | index-bounded lookup calling `f_70012ef228` on `+0x28` | I |
| `0x700135359c` | bounded accessor: tails `f_70012ef228` or returns `+0x430` | I |
| `0x7001353610` | returns record at `+0x1b8` + index*`0x40` + `0x2d0` | I |
| `0x700135362c` | fills a record from `+0x1b8` + index*`0x40` when in range | I |
| `0x7001353768` | returns `+0x1b8+0x2d0` or null | I |
| `0x700135377c` | range checks index then tails `f_70013627f0` with table entry | I |
| `0x70013537cc` | `+0x190` bit 6 gate returning `f_70013624b4` result | I |
| `0x7001353888` | wrapper: `f_7001346e24` then tail `f_7001348bf8` | I |
| `0x70013538cc` | wrapper: `f_7001346e24` then tail `f_7001348ec0` | I |
| `0x7001353910` | memsets structure then initialises via `f_700134948c` and `f_7000536974` | I |
| `0x7001353bc4` | guarded one-time initialiser calling `f_700134b360` | C |
| `0x7001353d30` | lookup by key returning `LD64[found+0]` | I |
| `0x7001353d68` | wrapper: `f_7001346e24` then tail `f_7001347ca0` | I |
| `0x7001353d80` | iterates `+0x58` array calling `f_70013a8ac0` | I |
| `0x7001353dd4` | indexed lookup and float multiply via `f_70013494ac` | I |
| `0x7001353e70` | converts record then tails `f_7001350530` | I |
| `0x70013540a8` | returns field `+0xc` of record [`x8` + `x0`*`0x10` + `0xfe8`] | I |
| `0x70013540cc` | copies three floats from a table record to outputs | I |
| `0x70013540f4` | range-checked lookup with flag tests calling `f_7001349448` | I |
| `0x7001354288` | returns `LD32[[this+0x1b0]+0xb0`] | I |
| `0x70013542a4` | returns float at `+0x198+0x50` or `+0x54` by `x1` bit | I |
| `0x70013542d0` | gathers `+0x198` values then tails `f_7001383d14` | I |
| `0x7001354450` | calls `f_7001354488` then `f_700134f154`, returns low bit | I |
| `0x7001354488` | fills descriptor pointing at `x1` sub-objects, stores byte `+0x46` | I |
| `0x7001354600` | `+0x191` bit 0 gate calling `f_700138646c` then tail `f_7001354ad4` | I |
| `0x7001354888` | computes float from `+0xb0` then tails `f_700136269c` | I |
| `0x7001354a64` | index-bounded lookup returning 0 out of range | I |
| `0x7001354ad4` | public lookup building descriptor and calling `f_700134f154` | I |
| `0x7001354bd4` | tails `f_7001354c78` with `+0xf0` value | I |
| `0x7001354c78` | large state update gated by `+0xf5` bit 3 calling `f_7001350530` | I |
| `0x70013551c8` | indexed lookup with float blend then tail `f_7001350530` | I |
| `0x7001355340` | tests flags word at `+0x940` for index `x0` | I |
| `0x700135536c` | reads `+0x940` flags for index and calls `f_700135c574` | I |
| `0x70013553d8` | returns 1 when `x0`-3 is below 4 | I |
| `0x70013553f0` | returns float from `+0x198` gated by `+0xf5` bit 3 | I |
| `0x70013554f0` | zeroes a stack descriptor and calls `f_70013553f0` | I |
| `0x7001355554` | returns `f_7001362504` result gated by `+0x190` and `+0xf5` | I |
| `0x70013555a0` | tails `f_7001362564` with `+0x198+0x64` | I |
| `0x70013555c0` | computes float from `+0x198` via `f_7001362504` | I |
| `0x7001355820` | writes `+0x1b0` fields `+0xc0` and `+0xbc` to outputs | I |
| `0x700135583c` | maps id range `0x1aff` to `0x1e3d` to constant `0x13` | I |
| `0x7001355c18` | indexed lookup computing a float via `f_7001348210` | I |
| `0x7001355d58` | lookup using `+0x94` record and bound `0x12` | I |
| `0x7001355de0` | subtracts `+0x140` float after `f_70013f0a80` test | I |
| `0x7001355e6c` | subtracts `+0x140` float after `f_70013f0a80` test | I |
| `0x7001355ef8` | stores a three-float vector into `+0x140` | I |
| `0x7001355f6c` | clamps two floats between 0.5 and 1.5 into `+0x100`/`+0x104` | I |
| `0x7001355f98` | returns `0xff` from lookup unless `x3` set | I |
| `0x7001355ffc` | null-guarded lookup via `f_7001349608` | I |
| `0x7001356064` | lookup by (`x0`,`x1`) calling `f_70003ce390` | I |
| `0x70013560cc` | resolves `+0xa0`/`+0x94` record then calls `f_70003ce320` | I |
| `0x7001356190` | writes two out params from `+0x94` record | I |
| `0x7001356240` | allocates a vector buffer and calls `f_7001356440` | I |
| `0x7001356440` | vector reallocation then tails `f_7001356518` | I |
| `0x7001356518` | large per-entry update dispatching on `+0xa0` record | I |
| `0x7001356ad8` | largest per-entry animation update calling `f_7000de8de0` and `f_7001357a74` | I |
| `0x700135751c` | returns float from `+0xa0` or -1.0 when `+0xf4` bit 14 | I |
| `0x70013575c8` | returns float chosen from `+0x198`/`+0x80` via `f_70003c70ec` | I |
| `0x70013576b0` | returns -1.0 unless `+0xa0`, else tails `f_70013575c8` | I |
| `0x70013576dc` | most-called float getter using `+0xa0` with -1.0 fallback | I |
| `0x7001357770` | `+0x191` bit 0 gate; clears `+0xa0` and calls `f_70013a8704` | I |
| `0x7001357814` | sets or clears a `+0xf4` bit then tails `f_70013a9294` | I |
| `0x700135786c` | clears bits in `+0xd4` using mask `x9` | I |
| `0x7001357880` | clears bit 2 of `+0x74` | I |
| `0x7001357890` | sets bit 2 of `+0x74` | I |
| `0x70013578a0` | sets `+0x9c` bit `0x20` from `x1` and returns combined bit 5 | I |
| `0x70013578d4` | compares a sentinel float then calls `f_7001362504` and `f_7001351540` | I |
| `0x70013579a4` | calls `f_7001351648` when `+0xd4` bit 0 set | I |
| `0x7001357a20` | copies six pointers from `x1` into fields `+0x118` to `+0x148` | I |
| `0x7001357a64` | returns 1 when `x0`-7 is below 4 | I |
| `0x7001357a74` | checks table at `+0x990` then calls `f_7001388ffc` and `f_7001350ee4` | I |
| `0x7001357b74` | computes flags from `+0xf5` then calls `f_7001358394` | I |
| `0x700135809c` | queries `+0x1b8` record via `f_7000de87e0` with -1.0 fallback | I |
| `0x70013582b4` | adds `+0x144` offset then calls `f_7001356ad8` and `f_7000de8de0` | I |
| `0x7001358394` | tails `f_7000de8de0` with `+0x144` offset when enabled | I |
| `0x70013583e4` | returns `+0xd4` bit 0 or (`x1` AND bit 1) | I |
| `0x7001358400` | big per-frame pose update calling `f_7001358858` and `f_7001385bcc` | I |
| `0x7001358858` | writes two out params from `+0xa4` record | I |
| `0x7001358908` | compares `LD16[[+0x198]+0xb0`] with `x1` and returns a flag | I |
| `0x700135898c` | copies a record from `+0xa48` and calls `f_7001347fbc` | I |
| `0x7001358bb0` | very large animation solver step calling `f_70013593e8` | I |
| `0x70013593e8` | computes two floats into `+0x148`/`+0x14c` from `+0x1e0` | I |
| `0x70013597c0` | returns float at `+0x1b0+0xb4` or 0 | I |
| `0x70013597d8` | combines `+0xf4` and `+0x74` then calls `f_700136269c` | I |
| `0x70013598c8` | returns float at `+0x198+0x78` or 0 | I |
| `0x70013598e8` | converts a pose struct with `f_700136f030` then tails `f_70013ac5d0` | I |
| `0x7001359c48` | `+0x190` bits 1/6 gate calling `f_70013872f4` and `f_7001350900` | I |
| `0x700135a198` | returns `+0x1b8`+4 or the `+0x760` fallback | I |
| `0x700135a1b4` | copies `0x6c0` bytes into `+0x1b8+0x2d0` | C |
| `0x700135a1e0` | builds a transform from `+0xf0` and stores floats at `+0x4`/`+0xc` | I |
| `0x700135a390` | copies `+0x1b8` record fields `+0x10` and `+0x18` to outputs | I |
| `0x700135a3b4` | writes `+0x1b8` record when index above `0x1b` and flag set | I |
| `0x700135a3f4` | large update reading a bone record and calling `f_70013ebc04` | I |
| `0x700135a8c0` | conditional `f_70013a9294` then tail `f_70013acf20` | I |
| `0x700135aeb4` | returns whether `+0x1c8` field is in [0,`0x13`) | I |
| `0x700135aee0` | applies a `+0x1c8` record via `f_70013ac3e0` and `f_70013ac5d0` | I |
| `0x700135b008` | returns a float gated by `+0xf4` bit 1 | I |
| `0x700135b0f8` | large per-frame update calling `f_7001356518` and `f_7000de8de0` | I |
| `0x700135b4c8` | queries `+0x1e8` and `+0x248` via `f_700137f490` family | I |
| `0x700135b72c` | returns float from `+0x248` via `f_700135dcfc` with -1.0 fallback | I |
| `0x700135b848` | looks up a `+0x28` node and calls `f_7000de87e0` | I |
| `0x700135b9cc` | returns float from `+0x248` unless `+0xf6` bit 0 | I |
| `0x700135bac8` | large query over `+0x1e8` records returning `+0x430` sub-object | I |
| `0x700135be10` | virtual dispatch through [`+0x1d8`]`+0x18` when flag set | I |
| `0x700135be44` | applies a transform pair via `f_70013ac3e0` and `f_70013acf20` | I |
| `0x700135bec0` | sets bit `0x2000` in `+0x9c` | I |
| `0x700135bed0` | sets `+0xf4` bit `0x10` then tails `f_70013a86e4` | I |
| `0x700135bf0c` | returns a record float with -1.0 fallback, `+0xf4` bit 14 gate | I |
| `0x700135c0e8` | scales `f_700135bf0c` result and compares against 0 | I |
| `0x700135c234` | copies a 12-byte vector into `+0x198+0x58` | I |
| `0x700135c260` | sets bit 0 of `+0x9c` | I |
| `0x700135c270` | returns `+0x74` bit 4 AND `+0xd4` when `+0x9c` bit 4 clear | I |
| `0x700135c290` | returns `+0xd0` float and a flag from `+0xd4` bit 0 | I |
| `0x700135c2b0` | sets `+0x9c` bit 2 then optional callback | I |
| `0x700135c360` | sets or clears `+0xf4` bit 0 depending on FP sign | I |
| `0x700135c3a8` | returns `+0x198+0x7c` float or -988.0 sentinel | I |
| `0x700135c3d0` | returns `+0x1d0` pointer`+0x108` and count at `+0x208` | I |
| `0x700135c3f4` | zeroes [`+0x1d0`]`+0x208` | I |
| `0x700135c410` | builds a stack descriptor and calls `f_7001361e30` | I |
| `0x700135c4bc` | compares `x1` with `0x13`, calls `f_700135c574` and returns 1.0f | I |
| `0x700135c574` | gates on `+0x190` bit 7, scales floats via `f_700135583c` | I |
| `0x700135c64c` | writes two floats from `+0x1b0` into the out params | I |
| `0x700135c678` | returns 1 when the byte at `+0x1b8`+0 is nonzero | I |
| `0x700135c69c` | copies three floats inside the `+0x1b8` object | I |
| `0x700135c6e8` | stores `x1` at the `+0x1b0` object's `+0xb0` | I |
| `0x700135c6fc` | returns the float at `+0x1b0+0xb8`, else 0 | I |
| `0x700135c714` | returns the float at `+0x1b0+0xc`, else 0 | I |
| `0x700135c72c` | scales two floats by `x3` when `+0x190` bit 6 is set | I |
| `0x700135c79c` | copies a 12-byte pair from `+0x760` into `+0x198` | I |
| `0x700135c7e4` | sets or clears bit `0x1000` of `+0x9c` from `x1` | I |
| `0x700135c804` | sets bit `0x400` of `+0xd4` when `+0x1e8` is set | I |
| `0x700135c81c` | sets bit `0x10000` of `+0xf4` when `+0x1e8` and flag | I |
| `0x700135c83c` | sets `+0xf4` bit `0x400` and copies `x1` to `+0x1e8+0x7c` | I |
| `0x700135c864` | tail-calls `f_700135c87c` with `+0x1a0` when flag bit 0 | I |
| `0x700135c87c` | initialises a `0x5c`-byte structure at `x1` via `f_7001347fe4` | I |
| `0x700135cd0c` | tail-calls `f_700135cd24` with `+0x1a0` when flag bit 0 | I |
| `0x700135cd24` | clears `+0x58` bit 1 then calls six update helpers | I |
| `0x700135d0e4` | returns the pointer stored at `+0x1a8` | I |
| `0x700135d100` | returns pointer `+0x1e0+0x88`, else zero | I |
| `0x700135d118` | clears bit `0x800` of the `+0xf4` flags | I |
| `0x700135d128` | stores `x1` at `+0x1a8` when flag bit 1 is set | I |
| `0x700135d13c` | sets bit `0x800` of the `+0xf4` flags | I |
| `0x700135d14c` | calls `f_7001346e24` then tail-calls `f_7001348b84` | I |
| `0x700135d178` | tests `+0xd4` bits 3-4 and `x1`==`0x1b`, returns bool | I |
| `0x700135d1b4` | forwards to `f_7001349608` then calls `f_700135d240` | I |
| `0x700135d240` | builds and submits a request via `f_7001347fbc` and `f_70003cdacc` | I |
| `0x700135d47c` | rejects `x1` below `0x12` then calls `f_7001348bc0` | I |
| `0x700135d608` | patches `+0x220` and `+0x550` pointers into the `+0xe0` block | I |
| `0x700135d6b8` | iterates the `+0x1c8` list calling `f_700134946c` per element | I |
| `0x700135d760` | validates three pointers then calls `f_70013ac5d0` with flag 1 | I |
| `0x700135d7b0` | large update calling `f_700137f10c`, `f_700137f490` and `f_700135ef90` | I |
| `0x700135dcfc` | guards on `+0x1e8` then calls `f_700137f13c` and `f_700137f7d0` | I |
| `0x700135e248` | dispatches on `x1`==`0x1a` and calls `f_700135e4ec` | I |
| `0x700135e4ec` | computes an arcsine-based transform, calls `f_70013f04d8` | I |
| `0x700135eacc` | walks the `+0x38` table and advances the cursor by `0x430` | I |
| `0x700135ed4c` | converts the `x1`==`0x1a` case and calls `f_70013f0308` | I |
| `0x700135ef90` | releases the `+0xa0` sub-object and tests `+0x9d` bits | I |
| `0x700135f1dc` | guards `+0x1e8` then runs `f_7001356518` and `f_700137f124` | I |
| `0x700135f55c` | switches on the state word `+0x20+0x258` masked to `0x18` | I |
| `0x700135fb48` | when `+0xf5` bit 2 set, updates `+0x1e8` via `f_700137f124` | I |
| `0x700135fbfc` | duplicate `+0xf5` bit 2 gate calling `f_700137f124` | I |
| `0x700135fcb0` | returns the `+0x1b0` float indexed by `x1`, default 1.0f | I |
| `0x700135fcf0` | rebuilds the `+0x1d8` array then tails `f_7001386350` | I |
| `0x700135fe30` | stores `x1` at `+0x1d8+0x18` behind a flag gate | I |
| `0x700135fe44` | returns the 64-bit value at `+0x1d8+0x18` | I |
| `0x700135fe60` | compares `+0x1d8+0x18` with `x1` and returns a bool | I |
| `0x700135fe84` | returns the 32-bit count at `+0x1d8+0x0` | I |
| `0x700135fea0` | indexes the inline array at `+0x1d8+0x8` by `x1` | I |
| `0x700135fec0` | guards `+0x191` bit 0 then returns 0 or a value | I |
| `0x700135ff80` | decrements the `+0x1d8` counter when `x1` is reached | I |
| `0x700135ffe0` | stores `x1` into every `0x68`-stride slot of the `+0x48` array | I |
| `0x7001360010` | tail-calls `f_70013a8c2c` on the `+0x38` object | I |
| `0x7001360020` | iterates the `+0x40` list calling `f_70013a8724` per entry | I |
| `0x7001360094` | stores the low bit of `x1` at `+0x1b8`+1 | I |
| `0x70013600a8` | returns whether the `+0x1b8`+1 flag equals zero | I |
| `0x70013600c8` | returns the 64-bit pair at `+0x94` unless `+0xf5` bit 6 | I |
| `0x700136013c` | sets bit `0x800` of the `+0x9c` flags | I |
| `0x700136014c` | sets bit 8 of `+0x9c`, and of `+0x74` when `x1` set | I |
| `0x700136016c` | clears bit 8 in `+0x9c` and `+0x74`, returns bit 3 | I |
| `0x7001360194` | clears bit `0x40` in `+0x74`/`+0x9c` and `+0x1b0+0xb4` | I |
| `0x70013601c0` | iterates the `+0x50` list calling `f_70013a877c` | I |
| `0x7001360220` | calls `f_7001346e24` then tail-calls `f_7001349b20` | I |
| `0x7001360240` | calls `f_7001346e24` then tail-calls `f_7001349c3c` | I |
| `0x7001360260` | returns 1 when `x0` is 8 or 0xd | I |
| `0x7001360270` | compares two 32-bit words and returns -1/0/1 | I |
| `0x700136029c` | tears down the `+0x18` subtree via the f_70003c6xxx helpers | I |
| `0x7001360550` | reads the `+0x8` sub-object and calls `f_70013609c4` | I |
| `0x7001360770` | resolves the `+0x0` pointer through `f_70013608f4` | I |
| `0x70013608f4` | reads the `+0x60` descriptor rect at `+0x4c`/`+0x4e` | I |
| `0x70013609c4` | accumulates floats and calls `f_700135898c` | I |
| `0x7001360c3c` | dispatches on `+0xd4` low bits and `+0x9c` bit 6 | I |
| `0x7001360d00` | when `+0x8+0x10` is 4, dispatches the `+0x268` virtual | I |
| `0x7001360e68` | guards `+0x34` and `+0x18` bit 1, calls `f_700136f270` | I |
| `0x7001360fc8` | compares `+0x30` with 1e-5 and calls `f_70013507c0` | I |
| `0x70013610e4` | tests `+0xd4` low 3 bits then calls `f_700135898c` | I |
| `0x7001361294` | reads the rect at `+0x10+0xc` and calls `f_7001349548` | I |
| `0x7001361400` | gated on `+0x190` bit 5, calls `f_7001351410` | I |
| `0x70013615ac` | checks `+0x190` bit 6 and `+0xd4`, calls `f_70013f0260` | I |
| `0x700136178c` | needs `+0xd4` bit 0 and `+0x190` bit 6, calls `f_7001385be0` | I |
| `0x7001361908` | resets the `+0x18` object and points it into the `+0xb68` table | I |
| `0x7001361a6c` | destructor: restores vtable from `+0x930`, frees `+0x10` | I |
| `0x7001361ab4` | deleting destructor: frees `+0x10` then the object | I |
| `0x7001361e30` | copies an element with memcpy and binary-searches via bsearch | C |
| `0x7001362200` | allocates and memsets a node, returns 3 | I |
| `0x70013623e0` | constructs the `+0x8e8` object and memsets `+0xd0` | I |
| `0x70013624b4` | converts the `+0x4` value and stores a 16-byte vector | I |
| `0x70013624ec` | zeroes `+0x4` when `x1`==1 then clears the slot | I |
| `0x7001362504` | adds the `+0x4` float through `f_70013f1200` then clears it | I |
| `0x7001362564` | accumulates the `+0xc` float via `f_70013f1200` then clears it | I |
| `0x7001362590` | folds the `+0x4`/`+0xc` and `+0x8`/`+0xc` float pairs | I |
| `0x70013625d4` | adds the `+0x4` and `+0xc` floats, clears `+0x4` and `+0x8` | I |
| `0x7001362620` | adds two floats, clears them and sets `+0x0` to 1 | I |
| `0x7001362670` | adds the `+0x8` and `+0x4` floats and clears `+0x10` | I |
| `0x700136269c` | selects the `+0x4` member when `x1`==1, calls `f_70013ee99c` | I |
| `0x70013627f0` | null-guards `x0` then builds via `f_70013482b0` and `f_70003cc93c` | I |
| `0x7001362a10` | allocates a `0xa80`-byte object and stores `x19` at `+0x9e8` | I |
| `0x7001362a50` | checks a signed id against `+0x6c0`/`+0x48` lookups, returns 2 or 3 | I |
| `0x70013630d0` | sign-extends a 16-bit delta, takes abs, tails `f_7001362be0` | I |
| `0x7001363260` | reserves `0x7d00` slots and calls `f_7001363530` | I |
| `0x70013633f0` | frees the `+0x8` array, null-guarded | I |
| `0x7001363530` | reserves and copies a `0x28`-element array via `f_700136d980` | I |
| `0x7001363c90` | guard-protected static init calling `f_7001363de0` | C |
| `0x7001363de0` | grows the array at `+0x40` when its count hits capacity | I |
| `0x7001363f44` | copies a header and the `+0x8` block into the destination | I |
| `0x7001364050` | initialises a `0x48`-byte record and calls `f_7001362aa4` | I |
| `0x70013644c4` | when state `+0x0` is 2, zeroes `+0x50`..`+0x1e0` then resets | I |
| `0x7001364540` | validates a handle against the `+0xa68`/`+0xa70` tables | I |
| `0x70013646fc` | state-2 check on `+0x0`, tests `+0x50` and `+0x4c` counters | I |
| `0x7001364930` | fills a 2-entry descriptor at `x1` and looks up `f_70018450e8` | I |
| `0x7001364dd0` | walks the `+0x40` list, appends via `f_7001363f44`, tails `f_7001364bd0` | I |
| `0x7001364f48` | copies `+0x4`..`+0x14` fields and a dword into `+0x1d8` | I |
| `0x70013651b0` | creates a node via `f_700134a234` and registers it with `f_7001386830` | I |
| `0x7001365468` | counts the nonzero `+0x4c`/`+0x5c`/`+0x6c`/`+0x1dc` counters | I |
| `0x70013655a4` | tests the counters and returns the record at `x0+0x1d8` | I |
| `0x7001365a14` | initialises a range storing `x1`, `x8`, `x9` at `+0x0`..`+0x18` | I |
| `0x7001365a34` | sets the `+0x4`/`+0xc` pointers to `x8`, clears `+0x14` | I |
| `0x7001365a50` | constructs a `0x140`-byte range object via `f_7001365a14` | I |
| `0x7001365c10` | destructor: restores vtable, frees `+0x198` resources, calls `f_7001365a34` | I |
| `0x7001365ec0` | releases the `+0x198` resource keyed by `+0x258` | I |
| `0x7001365f74` | deleting destructor: calls `f_7001365c10` then frees | I |
| `0x7001365fd0` | matches `x1`,`x2` against `+0x4`/`+0x8`, returns 0/0xa/0xd | I |
| `0x7001366170` | large sequence routine allocating and calling `f_70013f25a0` | I |
| `0x7001367be0` | updates `+0x198` through `f_700134a544` and dispatches `f_7001367e68` | I |
| `0x7001367e68` | jump-table dispatch on `x1`-1 (0..9) calling `f_700021a568` | I |
| `0x7001368070` | queries `f_7001365fd0` then indexes the `+0xaa0` table | I |
| `0x70013680b8` | constructs four `0x1e8`-byte records at `+0x8`/`+0x1f0`/`+0x3d8`/`+0x5c0` | I |
| `0x7001368104` | tail-calls `f_70018b9350` with the `+0xc80` global | I |
| `0x7001368720` | matches the `+0x10` halfword then calls `f_70013646fc` and `f_7001368904` | I |
| `0x7001368904` | indexes the `0x1e8`-stride array at `+0x8` and runs `f_7001364dd0` | I |
| `0x7001368d98` | constructor: sets vtable `+0xab0` and builds sub-objects at `+0x808` | I |
| `0x7001368e44` | clears the `+0xa68`/`+0xa70` pointers and four stride records | I |
| `0x7001368edc` | builds a descriptor with `x9`=`0xffff` then calls `f_7001364930` | I |
| `0x7001368f80` | maps `x0+0x34` and `x1`<=`0x18` to an id, `0x7d13` default | I |
| `0x70013690f4` | resolves a style index via `f_7001368f80` then calls `f_7001364930` | I |
| `0x70013691f0` | virtual handler gated on `+0xac0` byte, tails `f_7001368904` with 3 | I |
| `0x7001369760` | halfword `+0x10` match then rebuilds via `f_7001364050` and `f_70013651b0` | I |
| `0x7001369a3c` | runs when `+0x838` equals 1 then tails `f_7001368904` with 2 | I |
| `0x7001369d80` | allocates a `0x8c0`-byte buffer, zeroes it, stores at `+0x138` | I |
| `0x700136a1bc` | allocates a `0x10`-byte pair holding a vtable and `+0x7f0` | I |
| `0x700136a1f8` | allocator init that warns when initialised twice, tails `f_70018b8ad8` | C |
| `0x700136a650` | guarded allocator init variant calling `f_700054963c` | I |
| `0x700136af80` | sign-extends the `+0x2` halfword and calls `f_700136b440` | I |
| `0x700136b440` | tests bit 5 of the `+0x48` byte after `+0x6c0` lookups | I |
| `0x700136b600` | dispatches a virtual with the `+0x7c` nibble on `+0x810` | I |
| `0x700136b638` | returns the `+0x7c` nibble selected from the `+0x810` table | I |
| `0x700136b78c` | bounds `x1`<=`0x1a` and fills two out params from `+0x4c` | I |
| `0x700136b7dc` | true when `x2`==1 and `x1` in the `0x6ec`/`0xaed` ranges | I |
| `0x700136b808` | true when `x2`==1 and `x1` in the `0x6fe`/`0xacb` ranges | I |
| `0x700136b834` | selects `+0x5f0` when its count is nonzero, else `+0x38` | I |
| `0x700136b850` | reads the `+0x810` dispatcher's vtable`+0x48`, calls `f_7001364930` | I |
| `0x700136bcd0` | tests bit `x2` (<=`0x19`) of the `+0xc` mask | I |
| `0x700136be80` | matches an id at `+0x1fc` and `+0xc4` in `0x796`..`0x7a6` | I |
| `0x700136c194` | constructor: sets vtable `+0xae8`, zeroes fields, tails `f_700136c230` | I |
| `0x700136c230` | updates the `+0x218` element then calls `f_700136c9b0` | I |
| `0x700136c4c0` | name copy via strncpy, sets `+0x20` to 2, tails `f_700136c7d0` | C |
| `0x700136c7d0` | checks the `+0x218` sign bit then sets `+0x20` to 3 | I |
| `0x700136c9b0` | copies the `+0x40` block into a new container element | I |
| `0x700136cc44` | constructor: installs vtable `+0xca8` and zeroes `+0x20`..`+0x38` | I |
| `0x700136cc6c` | destructor: installs vtable `+0xaf0` and releases `+0x20` | I |
| `0x700136ccd8` | releases `+0x20` and dispatches virtual slot 8 then destructs | I |
| `0x700136cd38` | deleting destructor: calls `f_700136cc6c` then frees | I |
| `0x700136cd5c` | deleting destructor for the object at `x0`-8 | I |
| `0x700136cd84` | allocates a `0x28`-byte object and constructs it via `f_700136db80` | I |
| `0x700136ce70` | forwards `+0x38` to `f_700136dcfc` when `+0x28` is set | I |
| `0x700136cee8` | virtual call on `+0x20`, memcpy copy, registers with `f_7001386790` | I |
| `0x700136d0ac` | builds `+0x808` and `+0x818`, returns (`x8`>>23)&3 | I |
| `0x700136d410` | checks the signed id against `+0x6c0`/`+0x48` flags then frees | I |
| `0x700136d4d0` | destructor: clears `+0x7f0`..`+0x808` and tails `f_7001368104` | I |
| `0x700136d540` | deleting destructor: clears `+0x7f0`..`+0x808` then frees | I |
| `0x700136d5d0` | replaces the `+0x8` array with a new[] of the `+0x4` size | I |
| `0x700136d750` | grows the `0x28`-byte-element vector via `f_700136d980` | I |
| `0x700136d980` | reallocates the `+0x8` array to the count at `x1` | I |
| `0x700136da84` | destructor: installs vtable `+0xa60`, frees `+0x48`, clears `+0x40` | I |
| `0x700136dacc` | deleting destructor freeing `+0x48` and copying `+0x4c` | I |
| `0x700136db80` | installs vtable `+0x880` and allocates an 8-byte `+0x20` pointer | I |
| `0x700136dbc0` | destructor: installs vtable `+0x880`, frees the `+0x10` buffer | I |
| `0x700136dc1c` | deleting destructor: calls `f_700136dbc0` then frees | I |
| `0x700136dc40` | returns early unless `+0x10` set, calls `f_7000547474` | I |
| `0x700136dda0` | copies the `+0xa08` pair and tests its first float | I |
| `0x700136ddcc` | constructor: installs vtable `+0xb00` and stores `0x10009` at `+0x8` | I |
| `0x700136ddf8` | deleting destructor for the `f_700136ddf4` object | I |
| `0x700136de1c` | calls `f_70013a2f4c` then tail-calls `f_70013a5240` | I |
| `0x700136de40` | calls `f_70013a2f4c` then tail-calls `f_70013a54f0` | I |
| `0x700136e054` | initialises the object from `x1`/`x2` and calls `f_70013890b0` | I |
| `0x700136e188` | returns early when `+0x288` bit 1 set, else calls `f_700134f0f4` | I |
| `0x700136e244` | loops over `x1`'s entries accumulating through `f_700136e364` | I |
| `0x700136e364` | compares `x8`'s entry values against 0.5 and returns flags | I |
| `0x700136e540` | reads the `+0x57c` record via `f_700136e680` and sets a flag | I |
| `0x700136e680` | builds a rect from `+0x4c`/`+0x4e` and calls `f_7001388fe0` | I |
| `0x700136e84c` | stores `x1` then runs `f_700136e244` and links `+0x18` | I |
| `0x700136e8d8` | stores 0.3f and evaluates flags from `x8`'s `+0x2c` byte | I |
| `0x700136eb48` | reads the `+0x0` object and calls `f_70013acf20` and `f_70013f1050` | I |
| `0x700136ecac` | loops `f_700136ee70` over indices 0..3 then tails with `0x1a` | I |
| `0x700136ee70` | dispatches on `x2`-2 and calls `f_70013efdb4` | I |
| `0x700136f030` | lookup table at `+0x5a4` indexed by `x0`-2 (0..`0x10`) | I |
| `0x700136f060` | tests `+0x258` and the `+0x2e8` flag, calls `f_700136f120` | I |
| `0x700136f120` | resolves nested objects via `f_7001674770` and calls `f_700135359c` | I |
| `0x700136f270` | orchestrates the five f_700136exxx updaters and returns a flag | I |
| `0x700136f3a0` | clamps the input and computes its acosf | C |
| `0x700136f4a4` | wraps float angle difference into range, stores it at `+0x4` | I |
| `0x700136f564` | initialises object: clears `+0x2a0`/`+0x2a8`, sets flags at `+0x328` | I |
| `0x700136f6d4` | destructor: resets vtable slots `+0x0`/`+0x298`, calls `f_7001383878` | I |
| `0x700136f744` | deleting destructor: calls `f_700136f6d4` then operator delete | I |
| `0x700136f768` | deleting destructor on adjusted pointer `x0-0x298`, then operator delete | I |
| `0x700136f790` | stores pointer `+0x2d0` and index `+0x2fc`, sets state 7 | I |
| `0x700136f7c4` | stores pointer `+0x2d0`, sets state byte `0x14` at `+0x328` | I |
| `0x700136f7e8` | copies two 12-byte vectors from `+0x2d8`/`+0x2e4` to outputs | I |
| `0x700136f810` | copies input vector to `+0x2d8`, then calls `f_700136f890` | I |
| `0x700136f890` | switches on `f_700138646c` result versus 0xe, returns flag | I |
| `0x700136fa5c` | clears timer `+0x2fc`/`+0x304` and masks flags `+0x328` with `0xffdd` | I |
| `0x700136fa88` | accumulates delta into `+0x300`, sets flag by sum sign | I |
| `0x700136fad4` | tests state bit 0x8 against global byte `+0xa28` | I |
| `0x700136fb2c` | checks `+0x330` then calls `f_700136f890` and tail `f_700136fdd0` | I |
| `0x700136fdd0` | angle solve with acosf, writes states 3/1/5 at `+0x2d8`..`+0x2e8` | I |
| `0x700137055c` | dot product of two 12-byte vectors, tail `f_700136fb2c` | I |
| `0x7001370690` | vtable slot 9 update using `f_70013f04a8` and `f_70016e08d0` | I |
| `0x7001370b90` | copies `+0x2a8` buffer of `+0x2a0` bytes into `x1+0x58` | I |
| `0x7001370bac` | copies `+0x10` buffer of `+0x8` bytes into `x1+0x58` | I |
| `0x7001370db0` | zero-fills `0x98` bytes starting at object`+0x325` (nine 16-byte stores) | I |
| `0x7001370dec` | reallocates `+0x2a0` buffer to `x1` bytes with operator new[] | I |
| `0x7001370ea4` | builds list via `f_70013839d0` and writes 1.0f scale | I |
| `0x7001370f84` | stores callbacks at `+0x330`/`+0x338` and writes through `+0x48` | I |
| `0x7001370fd4` | tests `+0x48` flag bit 1, calls `f_70013583e4`, writes `0xff` mask | I |
| `0x70013710c0` | large rebuild driven by `+0xa0` list and global `+0xdc8` | I |
| `0x7001371670` | large constructor copying input block and building sub-objects | I |
| `0x7001372c50` | iterates child list at `+0x18`, calling `f_70013b40e0` per index | I |
| `0x7001372cfc` | clears byte `+0x38` then tails into `f_7001372d10` | I |
| `0x7001372d10` | rebuilds child list, sets ready flag `+0x38` to 1 | I |
| `0x700137367c` | sets handle `+0x30`, clears `+0x38`, refreshes via `f_7001372d10` | I |
| `0x70013736d0` | update gated by global `+0x3bc`, calls `f_700137a160` | I |
| `0x7001373ac0` | scans `+0xa0`..`+0xa8` list for first nonzero float at `+0x8` | I |
| `0x7001373af8` | pose update loading `+0x48`, calls `f_70013798d0` and `f_700137675c` | I |
| `0x7001373e40` | gated update iterating table `+0xc18` via `f_70013b40e0` | I |
| `0x7001373f70` | gated pose evaluation writing `+0x10` via `f_70013b43a0` | I |
| `0x70013742c0` | sets 1.0f weight on `+0x48` object via `f_7001378570` | I |
| `0x70013742e0` | rebuild pass dispatching to `f_70013770b4`..`f_7001375450` then `f_7001378f58` | I |
| `0x7001374540` | if `+0x50` param positive, calls `f_7001376268` with `+0x30` handle | I |
| `0x70013745ac` | samples `+0x50` curve, calls `f_700137670c` then `f_70013784a4` | I |
| `0x7001374684` | advances animation via `f_7001376200` then calls `f_70013872d4` | I |
| `0x7001374a60` | clears `0x8e0` bytes then rebuilds table entries | I |
| `0x7001374bb0` | allocates object with operator new and constructs it via `f_700137b094` | I |
| `0x7001374c70` | allocates object with operator new and constructs it via `f_700137854c` | I |
| `0x7001374d30` | allocates object with operator new and constructs it via `f_7001375b6c` | I |
| `0x7001374df0` | allocates object with operator new and constructs it via `f_7001377d1c` | I |
| `0x7001374eb0` | allocates object with operator new and constructs it via `f_7001377a8c` | I |
| `0x7001374f70` | allocates object with operator new and constructs it via `f_7001376de8` | I |
| `0x7001375030` | allocates object with operator new and constructs it via `f_700137709c` | I |
| `0x70013750f0` | allocates object with operator new and constructs it via `f_700137740c` | I |
| `0x70013751b0` | allocates object with operator new and constructs it via `f_70013753e8` | I |
| `0x7001375270` | allocates object with operator new and constructs it via `f_7001378f40` | I |
| `0x7001375390` | locks twice via `f_700055a810` around clearing `+0x8` pair | I |
| `0x70013753e8` | constructor filling `+0x10`..`+0x74` from table `+0xc28+0x10` | I |
| `0x7001375450` | branches on `x2` equal `0x12` or 0xc, calls `f_70013b3e00` | I |
| `0x7001375528` | large pose blend, releases lock via tail `f_700055a810` | I |
| `0x7001375b6c` | constructor: stores `x1` at `+0x18`, 1.0f pair at `+0x5c` | I |
| `0x7001375bd8` | samples `f_7001379a80`, branches on its bit, calls `f_7001379b60` | I |
| `0x7001375da0` | pose solver calling `f_700135a8c0` and `f_70013a9294` | I |
| `0x7001376200` | advances float `+0x8` by `+0x14`, clears `+0x24`/`+0x2c` | I |
| `0x7001376268` | builds blended transform from `+0x50` scale via `f_70013ea2d0` | I |
| `0x700137670c` | computes vector length from `+0x50`/`+0x58`, stores at `+0x58` | I |
| `0x700137675c` | pose evaluation via `f_70013ee578` and `f_70013ebc74` | I |
| `0x7001376de8` | constructor stub: table `+0x258` into `+0x0`, clears `+0x10` | I |
| `0x7001376e00` | clamps `+0x8` to 0, sets defaults 2/1/0 at `+0x10`/`+0xc`/`+0x14` | I |
| `0x7001376e20` | pose blend gated on `+0x8` positive, calls `f_700134f0f4` | I |
| `0x700137709c` | constructor stub: table `+0x288` into `+0x0`, clears `+0x10` | I |
| `0x70013770b4` | blends entry at `x1+0x10` via `f_7001356190` and `f_700134f0f4` | I |
| `0x7001377164` | pose blend gated on `+0x8` positive, calls `f_700134f0f4` | I |
| `0x700137740c` | constructor stub: table `+0x2b8` into `+0x0`, clears `+0x30` | I |
| `0x7001377428` | copies 12-byte input to `+0x18` and table `+0xa48` to `+0x24` | I |
| `0x700137745c` | large pose solve calling `f_700135362c` and `f_700134f0f4` | I |
| `0x70013779d0` | iterates table `+0xc18`+4 applying `f_70013b40e0` per element | I |
| `0x7001377a8c` | constructor stub: table `+0xc60` into `+0x0`, clears `+0x10`/`+0x18` | I |
| `0x7001377aa8` | evaluates nodes via `f_70013b4150` and `f_70013b40e0` | I |
| `0x7001377d1c` | constructor stub: table `+0x318` into `+0x0`, stores `x1` at `+0x18` | I |
| `0x7001377d40` | node update via `+0x268` vtable, tails `f_70013779d0` | I |
| `0x70013784a4` | indexes table `+0xc18` by `+0x1c`, updates via `f_70013b3fa0` | I |
| `0x700137854c` | constructor stub: table `+0x348` into `+0x0`, clears `+0x10`..`+0x40` | I |
| `0x7001378574` | checks `+0x10` positive then calls `f_700137864c` | I |
| `0x700137864c` | samples with 0.25 weight via `f_700137893c` then updates nodes | I |
| `0x700137893c` | angle interpolation using acosf and `f_70013eebbc` | I |
| `0x7001378f40` | constructor stub: table `+0x378` into `+0x0`, clears `+0x10` | I |
| `0x7001378f58` | stores pointer at `+0x18`, conditionally writes `+0x8` | I |
| `0x7001378f6c` | if index at most `0x1a`, applies table `+0xc18` entry via `f_70013b4120` | I |
| `0x700137909c` | bounds-checks index against `0x1a` then calls `f_7001379180` | I |
| `0x7001379180` | builds rotation from sinf/cosf into a transform | I |
| `0x70013798d0` | checks `+0x8` positive then calls `f_7001378f6c` and `f_700137909c` | I |
| `0x7001379b60` | builds matrices via `f_70013ea2d0` from `f_70012ef5e8` result | I |
| `0x700137a160` | compares two floats within 1e-5, blends via `f_70012ef5e8` | I |
| `0x700137a520` | sets up animation blend and calls `f_70013872d4` | I |
| `0x700137a6fc` | tears down sub-objects at `+0x128` and `+0x120` via `f_700137ad50` | I |
| `0x700137ad50` | replaces owner pointer `+0x0` and releases old via `f_70013710c0` | I |
| `0x700137adfc` | lazily creates singleton and stores it at global`+0xb10` | I |
| `0x700137ae44` | destroys singleton at global`+0xb10` | I |
| `0x700137ae80` | looks up singleton and parses name and index with atoi | I |
| `0x700137b020` | vtable thunk: loads `+0x0` object, calls `f_7001373f70`, returns 1 | I |
| `0x700137b03c` | constructor: sets `+0x18`=1, `+0x8`=`x1`, links at `+0x10` | I |
| `0x700137b094` | constructor: table `+0xc98` into `+0x0`, `+0x28`=`0xffff`, flags `+0x8` | I |
| `0x700137b0c4` | constructor: sets vtable `+0x0` then calls `f_70013a2f4c`/`f_70013a54f0` | I |
| `0x700137b0f8` | deleting destructor: calls `f_700137b0c4` then operator delete | I |
| `0x700137b11c` | updates 16-bit handle `+0x28` and notifies via `f_70013a5240` | I |
| `0x700137b170` | vtable update: reads `+0x28` handle, memsets, rebuilds via `f_7001374a60` | I |
| `0x700137b5e0` | vtable method: memsets buffer and blends via `f_70013ee870` | I |
| `0x700137baa0` | gated on `+0x1450` at least 1, iterates global`+0xeb0` list | I |
| `0x700137bf90` | memsets `0x1458` bytes and initialises header pointers | I |
| `0x700137bfc8` | constructor: table `+0xcb0` into `+0x0`, `+0x8`=`0x30008` | I |
| `0x700137c00c` | deleting destructor: calls `f_700137bff8` then operator delete | I |
| `0x700137c030` | sets handle `+0x28`, clears `+0x2a`, calls `f_70013a5240` | I |
| `0x700137c064` | resets handle `+0x28` to `0xffff` after `f_70013a54f0` | I |
| `0x700137c094` | sets bit 0 of `+0x2a` and returns table entry for `+0x28` | I |
| `0x700137c284` | vtable update computing aim with acosf, dispatches virtual `+0x50` | I |
| `0x700137cdd4` | writes float constants `0x3edf66f3`/`0xbedf0000` at `+0x20` and `+0x28` | I |
| `0x700137ce34` | initialises default transform constants at `+0x1c`/`+0x2c`/`+0x3c`/`+0x44` | I |
| `0x700137cecc` | same constant init, clears `+0x8`/`+0xc`/`+0x70` | I |
| `0x700137cf60` | stores `+0x70` pointer and `+0x80` count, allocates arrays | I |
| `0x700137d040` | frees array `+0x78` and clears its count `+0x80` | I |
| `0x700137d070` | returns true when `+0x0` null or `+0x8` lacks flag `0x30` | I |
| `0x700137d090` | tests flag `0x30` of `+0x8` and reports node liveness | I |
| `0x700137d0d8` | copies float pair into `+0x5c`/`+0x6c`, gated by global `+0xff0` | I |
| `0x700137d1dc` | sets -1.0f at `+0x64`/`+0x6c` when state bits clear | I |
| `0x700137d290` | large blend: memcpy plus `f_700137d8a0` and `f_70013ea2d0` | I |
| `0x700137d8a0` | builds transform via `f_70013ea2d0` then `f_70013ee578` | I |
| `0x700137dae0` | pose blend chain via `f_70013eeb80` and `f_700137e8e0` | I |
| `0x700137e0d0` | writes vector result from `f_70013eae8c` and `f_70013eafc8` | I |
| `0x700137e490` | combines globals `+0xbd0`/`+0xbe8` data via `f_700137e8e0` | I |
| `0x700137e8e0` | angle between vectors via acosf then `f_70013f1200` | I |
| `0x700137ea70` | constructor filling `+0x0`..`+0x50`, copies float from `+0x8` | I |
| `0x700137eab8` | constructor with same field init as `f_700137ea70` | I |
| `0x700137eb00` | constructor copies three floats from `x2` to `+0x40`, stores `+0x50` | I |
| `0x700137eb48` | constructs two field records at `+0x0` and `+0x70`, tails `f_700137eb74` | I |
| `0x700137eb74` | initialises two records, clears `+0x60` and `+0x1e8` | I |
| `0x700137ed10` | fills `+0x19c` with 3.14 constant and allocates arrays | I |
| `0x700137eeb0` | copies 16-byte fields from `+0x50` into `+0x8`/`+0x20`/`+0x30`, clears `+0xd8` | I |
| `0x700137f0a8` | frees pointer `+0x290` and clears count `+0x298` | I |
| `0x700137f0d8` | tests state bits `0xc0`/`0x1800` against `+0x108`/`+0x110` pointers | I |
| `0x700137f10c` | returns whether `+0x178` has bits `0xc0` and `+0x108` set | I |
| `0x700137f124` | returns whether `+0x178` has bits `0x1800` and `+0x110` set | I |
| `0x700137f13c` | returns bits 6 and 7 of `+0x178` after checking `+0x108` | I |
| `0x700137f198` | compares against -988.0f and calls `f_70013f060c`/`f_70013f0684` | I |
| `0x700137f498` | returns pointer at this`+0x240` (base`+0x130`, then `+0x110`) | I |
| `0x700137f4a8` | returns this`+0x13c` address | I |
| `0x700137f4b0` | returns this`+0xec` address | I |
| `0x700137f4b8` | compares floats `+0x164` over `+0x168`, returns bool | I |
| `0x700137f4d0` | compares `+0x170` over `+0x174`, also returns `+0x188`/`+0x198`/`+0x19c` | I |
| `0x700137f500` | returns this`+0x18c` address | I |
| `0x700137f508` | copies five 16-byte fields at `+0x21c`..`+0x25c` to outputs | I |
| `0x700137f548` | returns byte at this`+0x3e0` (base`+0x1d0`, then `+0x210`) | I |
| `0x700137f558` | gated by global `+0xcb0`, runs `f_700137eeb0` and `f_700137f198` | I |
| `0x700137f7d0` | clears state bits `0x1240` (mask `0xdebf`) at `+0x178` | I |
| `0x700137f860` | calls `f_700137eeb0` with zero vector when global `+0xff0` clear | I |
| `0x700137f8e4` | clears `+0x110` and bits `0x1800`, zeroes `+0x16c`..`+0x174` | I |
| `0x700137f918` | dispatches to `f_700137fa60`, `f_700137ffac`, `f_700137fbdc` by state | I |
| `0x700137fa60` | blends toward 1.0 based on `+0x168`, calls `f_70013815f8` | I |
| `0x700137fbdc` | angle-blend update calling `f_70013805f0`, `f_700138082c`, `f_7001380b54` | I |
| `0x700137ffac` | larger angle-blend path using bits `0xc0` and `f_70013805f0` | I |

</details>
<details>
<summary><code>0x7001380000</code> to <code>0x70013bffff</code> · 524 functions</summary>

| Address | Role | Tag |
|---|---|---|
| `0x70013805f0` | tests magnitude under 1e-5, calls `f_70013ec458`/`f_70013ec4c4` | I |
| `0x700138082c` | returns 1 unless `+0x218` set, otherwise acosf blend | I |
| `0x7001380b54` | compares magnitude of `x1` with 1e-5 then calls `f_7001380d58` | I |
| `0x7001380c60` | calls `f_70013812e0` on `+0x70` with zero args | I |
| `0x7001380d58` | transforms matrices from `+0x50` source, writes back `+0x20`/`+0x30` | I |
| `0x70013812e0` | matrix copy/transform from `+0x50` writing `+0x0` and `+0x10` | I |
| `0x70013815f8` | gated on `+0x110` and bit `0x1800`, calls `f_70013ec458` | I |
| `0x7001381914` | gated on bit `0x20` of `+0x178`, calls `f_70013eb9ec`/`f_70013eb484` | I |
| `0x7001381f68` | main matrix compose using `f_70013eb9ec` and `f_70013eb484` | I |
| `0x7001382aa0` | calls `f_700137f918` then `f_7001381f68` | I |
| `0x7001382ed0` | constructs four records at `+0x10`/`+0x2b0`/`+0x550`/`+0x7f0` | I |
| `0x7001382f24` | destroys four records and frees `+0xa90` | I |
| `0x7001382f64` | clears byte at global`+0xff0` and qword at `+0x1fe8` | I |
| `0x7001382f80` | toggles global byte `+0xcb0`, returns whether previous was 0 | I |
| `0x7001382fa4` | sets owner `+0x0`, builds transform lists via `f_700137ed10`/`f_700137cf60` | I |
| `0x70013831a4` | sets `+0x18c`/`+0x190` and calls `f_700137eeb0` from `+0x110` | I |
| `0x7001383244` | per-frame update: `f_700137f918` then `f_700137d290`, tail on `+0x550` | I |
| `0x70013836fc` | frees `+0x8` buffer and clears `+0x0` pair | I |
| `0x7001383734` | frees allocation at `+0x8` minus 8, zeroes `+0x0` | I |
| `0x7001383770` | copies 7 characters into `+0x280`, NUL at `+0x287` | I |
| `0x700138379c` | returns this`+0x160` address | I |
| `0x70013837a4` | constructor: sets `+0x0` table, calls `f_7001351af0`/`f_7001351ce0`, `+0x288` | I |
| `0x7001383878` | constructor: table `+0x0`, calls `f_70013838b0` then `f_7001351e50` | I |
| `0x70013838b0` | tears down `+0x268` virtual objects and frees `+0x248` | I |
| `0x70013839a0` | deleting destructor: calls `f_7001383878` then operator delete | I |
| `0x7001383d14` | dispatches virtual at `+0x268` with 1.0f via `f_7001354450` | I |
| `0x7001383d98` | virtual dispatch on `+0x268` then tail-call slot `+0x30` | I |
| `0x7001383df0` | walks linked record list updating `+0x0`, tails `f_7001384894` | I |
| `0x7001384134` | gated on positive float, calls `f_7001384a1c` and `f_7001385198` | I |
| `0x7001384324` | thread-aware update calling `GetCurrentThread` and `f_700135bf00` | I |
| `0x7001384894` | resolves thread-local `+0xe20` via `nn::os::GetCurrentThread` | I |
| `0x700138497c` | gated on bit `0x80` of `+0x264` and bit 8 of `+0x105` | I |
| `0x7001384a1c` | large node update calling `f_70013a5f70` and `f_70013a3a80` | I |
| `0x700138511c` | compares `f_70013a4e98` result with `x19` then calls `f_70013a4340` | I |
| `0x7001385198` | virtual dispatch at `+0x268`, then calls `f_7001350c24` | I |
| `0x70013852d0` | loads PS4 Animation `AuxiliaryNodes`.txt, builds node table | C |
| `0x70013854dc` | sets readiness flag global`+0xc60` to 1, tails `f_7001353888` | I |
| `0x7001385510` | sets mode 2 at global`+0xde8` and initialises allocator | C |
| `0x7001385770` | iterates array at `x21`, calling `f_70013540f4` per entry | I |
| `0x7001385830` | shutdown: tears down four subsystems and frees buffers | I |
| `0x70013858f0` | thread-aware dispatch gated by flags `+0xc60`/`+0xde0` | I |
| `0x7001385a9c` | forwards `+0x48`->`+0x28` object to `f_70012ef228`, else `f_7001355f98` | I |
| `0x7001385ae8` | stores `x8` at `+0x0`, compares `x1` with 0.0427f, tails `f_7001356518` | I |
| `0x7001385b5c` | same 0.0427f test, calls `f_7001350c68`, tails `f_7001356518` | I |
| `0x7001385be0` | dispatches virtual at `+0x268` then calls `f_70013745ac` | I |
| `0x7001385ca8` | dispatches virtual slot `+0x20` on the object at `+0x268` | I |
| `0x7001385d1c` | dispatches `+0x268` virtual then tails `f_7001355c18` | I |
| `0x7001385d88` | calls `f_7001346e24` and `f_700134a054` with three saved args | I |
| `0x7001385e20` | reads word at `+0x0`, calls `f_700135c864` when non-zero | I |
| `0x7001385e90` | guards on `LD32[x19]` then tails `f_70013488b8` | I |
| `0x7001385ef8` | dispatches `+0x268` then virtual slot `+0x30` on `+0x10` | I |
| `0x7001385f50` | dispatches `+0x268` then tails `f_700135536c` and `f_700135c4bc` | I |
| `0x7001385fc8` | dispatches `+0x268` then tails `f_700135c574` and `f_700135d14c` | I |
| `0x7001386044` | sets byte at `+0xdd0` and clears byte at `+0xdd0+0x60` | I |
| `0x700138606c` | dispatches `+0x268` then calls `f_700137d0d8` and `f_70013742c0` | I |
| `0x70013860f4` | dispatches `+0x268` then tails `f_700135d178` and `f_7001355d58` | I |
| `0x7001386174` | follows `+0x58` then `+0x28` then `+0x10` chain, returns field | I |
| `0x70013861a4` | stores two dwords at `+0x258`/`+0x25c` then sets `+0x250` | I |
| `0x70013861f8` | sets `+0x250` from `f_700137ae80` unless a flag bit is set | I |
| `0x7001386244` | tests byte at [obj`+0x10`] then tails `f_700134a570` | I |
| `0x7001386270` | calls `f_70013898c8` when byte at `+0xc48` equals 1 | I |
| `0x700138628c` | dispatches `+0x268`, five helper calls, stores `x1` at `+0x220` | I |
| `0x7001386358` | tests bit 3 of byte `+0x105`, else calls `f_70013576dc` | I |
| `0x70013863c8` | sets bit 28 of the flag word at `+0x264` | I |
| `0x70013863dc` | sets bit 29 of the flag word at `+0x264` | I |
| `0x70013863f0` | clears bits 28 and 29 of the flag word `+0x264` | I |
| `0x7001386404` | sets bit 0 of the flag word at `+0x264` | I |
| `0x7001386630` | reads allocator at `+0xd0`, calls `f_7001389cf0` and `f_700138a1a8` | I |
| `0x7001386720` | allocates `0x10` bytes through `f_7001349790` | I |
| `0x7001386790` | calls `f_7001349790` with three saved args then `f_700134a234` | I |
| `0x7001386830` | reads allocator `+0xd0`, calls `f_7001368e34` and `f_700136a83c` | I |
| `0x700138690c` | loads a pitching animation .xbn file by name | C |
| `0x7001386b68` | creates the animation allocator once, guarded by `+0xdf8` | I |
| `0x7001386c64` | calls `f_700134946c` with type 0xc, else `f_7001348bf8` | I |
| `0x7001386ca4` | tails `f_7001347ca0` after `f_7001346e24` | I |
| `0x7001386f40` | dispatches `+0x268` then `f_70013a60f4` and `f_7001388f74` | I |
| `0x700138700c` | forwards `+0x250` pointer to `f_7001374684` when the flag is clear | I |
| `0x7001387020` | clears bit 2 at `+0x264` then tails `f_70013547a8` | I |
| `0x7001387040` | blends two float4s at `+0x30` using 1.0f and `0x999a` | I |
| `0x70013872d4` | forwards `+0x250` pointer to `f_70013742e0` | I |
| `0x70013872e4` | forwards `+0x250` pointer to `f_7001372c50` | I |
| `0x70013872f4` | stores `x1`, looks up `[x1+0x48]+0x28+0x10` via `f_7001349c7c` | I |
| `0x7001387328` | reads the pointer at `+0x8` and tails `f_7001349ea8` | I |
| `0x700138751c` | frees the buffer at `+0x8` when count `+0x4` non-zero | I |
| `0x7001387554` | frees the buffer at `+0xaa8` and clears the pair | I |
| `0x70013875a8` | frees the buffer at `+0xaa8` and clears the pair | I |
| `0x70013875fc` | allocates `0x20` bytes and pushes it into the list at `+0xb18` | I |
| `0x7001387650` | initialises a container header and allocates its array | I |
| `0x70013876f8` | hash lookup in the table at `+0x808` keyed by `+0x1c` | I |
| `0x7001387750` | resizes the array at `+0xb10` when the sizes differ | I |
| `0x7001387890` | scans the array at `+0xb18` selecting entries by key | I |
| `0x7001387be0` | allocates a `0x18`-byte object, zeroes `+0xd88`, sets `+0xd90`=`0x14` | I |
| `0x7001387c70` | destroys and frees the list at `+0x940` | I |
| `0x7001387eb0` | compares a name in list `+0x940` with strlen and memcmp | I |
| `0x7001387f90` | walks the structure at `+0xd88` and copies fields | I |
| `0x70013880d0` | destroys and frees the list at `+0x950` | I |
| `0x7001388490` | searches the hash table at `+0x950`, returns key slot `+0x18` | I |
| `0x70013885b0` | releases the node at `+0x950`, calls `f_700000e650` | I |
| `0x7001388630` | inserts a string into a vector, shifting with memmove | I |
| `0x7001388830` | grows a vector and reallocates its storage | I |
| `0x7001388940` | builds a hash map keyed by `x8`*1000+`x9`, `__next_prime` sizing | I |
| `0x7001388cf0` | rehashes the hash table: new storage, frees old | I |
| `0x7001389018` | forwards virtual slot at `+0x9a0` or returns `+0x374` | I |
| `0x7001389048` | forwards virtual slot at `+0x9a8`, default `+0xc70` | I |
| `0x7001389120` | forwards a virtual call through `+0x9d0` then `+0x9d8` | I |
| `0x7001389150` | frees the child list at `+0x0` then virtual-dispatches `+0x30` | I |
| `0x70013891e0` | destroys elements of the list at `+0x0`, virtual-dispatches `+0x30` | I |
| `0x7001389310` | waits on the job flags at `+0xe60`, yielding the thread | C |
| `0x7001389510` | runs the job over `+0xe90`..`+0xea8` then `f_70013999b0` | I |
| `0x7001389734` | dispatches virtual slots on `x21`, reads `+0xea8` | I |
| `0x70013897f0` | spins yielding the thread while byte `+0xa80` is set | C |
| `0x7001389828` | stores a value at `+0xe88` and signals the condition | C |
| `0x7001389880` | sets the byte flag at `+0xe78` and signals the condition | C |
| `0x70013898c8` | sets the byte flag at `+0xe80` and signals the condition | C |
| `0x7001389910` | waits on flags `+0xe78`/`+0xe80`, tail `f_70000001d0` | I |
| `0x7001389c60` | initialises the object and registers it at `+0xec0` | I |
| `0x7001389cf0` | lazily creates the object stored at `+0xbc8` | I |
| `0x7001389d40` | one-time constructs a `0x40`-byte static from `+0xaa8`/`+0xcb0` | I |
| `0x7001389f20` | destroys and frees the object at `+0xbc8` | I |
| `0x7001389f60` | memsets `0x1000` bytes to `0xff` then builds animation state | I |
| `0x700138a1a8` | branches on `x3` vs `0x18` then calls `f_700138a3d0` | I |
| `0x700138a3d0` | dispatches on type word `+0x18`, passes `+0x8` to `f_700138a600` | I |
| `0x700138a5cc` | advances an index into the table at `+0x2c` bounded by `+0x28` | I |
| `0x700138a600` | reads the index at `[x1]` and writes 16-bit frame entries | I |
| `0x700138a830` | frees the array at `+0x8`, destroying its elements | I |
| `0x700138a94c` | bounds-checks index `x1` against `0x28`, dispatches table `+0xed0` | I |
| `0x700138a9b4` | writes constant floats `0x3d088889` and `0xc4770000` at `+0x8` | I |
| `0x700138a9d0` | compares the `f_70013a4d4c` result with `0x2930c`, returns flag | I |
| `0x700138aa24` | computes an interval from `f_70013a4d4c` against `0x2930c` | I |
| `0x700138acf8` | virtual call slot `+0x70` then `f_70003c8cb0` and `f_70012ef228` | I |
| `0x700138aed8` | large pose blend applying `f_700138a94c` and `f_70013eafc8` | I |
| `0x700138b324` | matches type nibbles at `[x1]` and `[x19]`, tails `f_7000574c40` | I |
| `0x700138b5f8` | scales two float4 vectors in place | I |
| `0x700138b674` | zeroes a `0x28`-byte struct and stores `x8` at `+0x24` | I |
| `0x700138b69c` | initialises a `0x38`-byte struct with type 1 | I |
| `0x700138b6c4` | guards on byte `+0x3a` then evaluates the pose via `f_700138aed8` | I |
| `0x700138b7d4` | copies a `0xa6`-byte state struct including byte flags | I |
| `0x700138b900` | zeroes a `0x2a0`-byte struct, sets type 4 at `+0x0` | I |
| `0x700138b930` | interpolates between two keyframes with a float subtract | I |
| `0x700138bcd4` | builds a 2-entry keyframe list with memcpy, type 2 | I |
| `0x700138bfe0` | initialises a struct with type 3 at `+0x0` | I |
| `0x700138c000` | stores a 7-byte name at `+0x44` and id at `+0x40` | I |
| `0x700138c064` | tests whether the type at `+0x18` lies in 6..9 | I |
| `0x700138c088` | tests whether the type at `+0x18` lies in 0xa..0xd | I |
| `0x700138c0a4` | copies a 7-byte name to the buffer at `+0x8` | I |
| `0x700138c0d0` | walks list at `+0x20` computing a division, calls `f_70013ea9fc` | I |
| `0x700138c620` | builds a pose from float4 at `+0x30`/`+0x38` into `+0x8` | I |
| `0x700138cab0` | vtable slot 8: copies name from `+0x14`, fills via `f_700138cd94` | I |
| `0x700138cd94` | switch on low nibble of `[x1]` builds the entry, memcpy | I |
| `0x700138cfa0` | copies the 7-byte name at `+0x44` and the id at `+0x40` | I |
| `0x700138d1f4` | calls `f_700138cd94` then masks the type nibble at `+0x0` | I |
| `0x700138d360` | walks the array at `+0x20` accumulating 16-bit entries | I |
| `0x700138d470` | returns the entry at `+0x20` in *`x1` after a type check | I |
| `0x700138d5c0` | computes a float from the packed field word at [`+0x20`] | I |
| `0x700138d7d0` | converts pointer fields at `+0x20`/`+0x28` to self-relative offsets | I |
| `0x700138d7f0` | sets `+0x38` and converts `+0x20`/`+0x28` offsets back to pointers | I |
| `0x700138d830` | iterates children at `+0x20` calling `f_700138b6c4`, virtual `+0x20` | I |
| `0x700138d980` | vtable slot 4: rebuilds all pose tracks after memset | I |
| `0x700138def8` | walks the object at `+0x38` dispatching vtable slot `+0x28` | I |
| `0x700138e2b0` | if flag byte `+0x4d` set, samples keyframes via `f_700138bcd4` | I |
| `0x700138e718` | creates a track with length `0x3c` and flags 4,1 | I |
| `0x700138ead8` | zeroes `0x250` bytes and copies a track block | I |
| `0x700138f320` | iterates the array at `+0x20` computing per-element values | I |
| `0x700138f6e0` | walks array at `+0x20` with weights `0x13`/`0x42`, writes `+0xf0` | I |
| `0x700138f834` | clears fields, sets -1.0f at `+0xb4`, calls `f_700138c620` | I |
| `0x700138fc7c` | dispatch slot `+0x188` on `+0x38` then `f_700138fd74` | I |
| `0x700138fd74` | creates a `0x3c`-long track and applies `f_700138a94c` | I |
| `0x7001390154` | if bit 0 of `+0x36` clear, evaluates with `f_7001385ae0` | I |
| `0x7001390260` | checks float at `+0x50` positive then applies `f_7001385acc` | I |
| `0x7001390368` | builds a request with id `0x5d` and calls `f_7001385acc` | I |
| `0x70013904a0` | walks nodes by kind byte `+0x1` collecting values into `+0xb0` | I |
| `0x7001391034` | if the float at `+0x54` is positive, builds pose entries | I |
| `0x7001391418` | fills a `0x3c`-length track with 4 sub-channels | I |
| `0x7001391b80` | creates a `0x3c` track, writes -1 sentinels at `+0x1c`/`+0x24` | I |
| `0x7001391e70` | converts a float with the scale at `+0xdd8`, clamps to `0x3fffff` | I |
| `0x7001391eb0` | branches on kind byte `+0x1` (`0x17`/`0x18`), tails `f_70013931d8` | I |
| `0x7001392340` | copies curve data at `+0x10` via `f_700139b870`, masks `+0x28` | I |
| `0x7001392480` | samples floats at `+0x110`/`+0x114` and memcpys the result | I |
| `0x70013927d4` | composes several curve evaluations into the outputs | I |
| `0x7001392b20` | tests flag bits at `+0x4` then evaluates via `f_70013927d4` | I |
| `0x7001392c74` | evaluates curves with flag arguments 0 and 1 | I |
| `0x7001392dc4` | reads a 16-bit pair at `+0x28` and evaluates curve pairs | I |
| `0x70013931d8` | calls `f_7001392dc4` then finishes with `f_700139cd20` | I |
| `0x7001393380` | initialises a `0x28`-byte descriptor with `x8` at `+0x10`/`+0x24` | I |
| `0x7001393480` | initialises a `0x44`-byte descriptor with `x8` at three offsets | I |
| `0x70013937a0` | reads packed index at `+0x4`, scale at `+0x530`, tails `f_7001393894` | I |
| `0x7001393894` | large curve sampler emitting values via `f_700139cd20` | I |
| `0x7001394144` | classifies kind byte `+0x1` in `0x10`..`0x1b`, calls `f_7001394250` | I |
| `0x7001394250` | unpacks three 22-bit indices from `+0x18` and scales | I |
| `0x70013942c0` | rebases the packed offset at `+0x4` when `x1` is in range | I |
| `0x700139430c` | returns base pointer plus the offset at `+0x4`, or null | I |
| `0x7001394328` | handles kinds `0x15`..`0x18`, returns a scaled 16-bit value | I |
| `0x70013943fc` | handles kinds `0x15`..`0x18` then calls `f_70013f1050` | I |
| `0x70013945b8` | zeroes a `0x100`-byte struct and sets kind `0x10` | I |
| `0x7001394604` | zeroes `0x1e4` bytes and sets kind `0x11` | I |
| `0x7001394640` | samples the curve into outputs with the float helpers | I |
| `0x70013949d4` | zeroes a `0x8c`-byte struct and sets kind `0x13` | I |
| `0x7001394a10` | evaluates a blend and negates the three float outputs | I |
| `0x7001394d4c` | zeroes `0x118` bytes and sets kind `0x12` | I |
| `0x7001394d80` | large curve evaluation writing the float outputs | I |
| `0x7001395380` | evaluates a curve and clamps the result | I |
| `0x70013955a4` | samples using the 16-bit count at `+0xc`, branch on `+0x0` | I |
| `0x7001395a0c` | samples the curve using the 16-bit value at `+0x12` | I |
| `0x7001395ae8` | converts a float into the scaled 16-bit value at `+0x12` | I |
| `0x7001395bd0` | zeroes a small struct and sets kind `0x15` | I |
| `0x7001395bf0` | large evaluation path for one curve kind | I |
| `0x7001396310` | packs two 32-bit outputs and tails `f_70013a9440` | I |
| `0x70013963c8` | samples the curve and packs the two outputs | I |
| `0x700139659c` | zeroes a `0xc0`-byte struct and sets kind `0x16` | I |
| `0x70013965d8` | zeroes a `0x30`-byte struct and sets kind `0x1a` | I |
| `0x70013965f4` | scales by 65535.0f and calls `f_700139b780` | I |
| `0x7001396820` | zeroes a `0xd0`-byte struct and sets kind `0x1b` | I |
| `0x7001396860` | initialises a `0x3c`-byte struct with byte 1 at `+0x0` | I |
| `0x7001396884` | evaluates three curves with indices 3, 2, 1 | I |
| `0x7001396b40` | evaluates the spline at `+0xc0`, stores 16-bit at `+0x18` | I |
| `0x70013970d4` | evaluates curve values then calls `f_70013f1200` | I |
| `0x7001397388` | large curve evaluation via `f_70013f1200` and `f_70013f1700` | I |
| `0x7001397824` | zeroes a small struct and sets 16-bit kind 2 | I |
| `0x7001397840` | initialises a struct with byte kind 3 at `+0x0` | I |
| `0x700139785c` | sets byte `+0x1c`, ORs flag 2, calls `f_7001396b40` | I |
| `0x7001397a74` | allocates a `0x1e4`-byte curve entry and evaluates it | I |
| `0x7001397bf4` | clears the high index bits at `+0x4`, optional `f_70013583e4` | I |
| `0x7001397d80` | allocates a kind `0x13` entry and evaluates it | I |
| `0x7001397f24` | allocates a kind `0x12` entry and evaluates it | I |
| `0x70013983b0` | builds and evaluates a kind `0x15` curve entry | I |
| `0x7001398680` | builds a kind 2 entry and evaluates `f_7001396b40` | I |
| `0x70013989e0` | evaluates a curve entry, stores a 16-bit count at `+0xe` | I |
| `0x7001398f5c` | evaluates a curve entry then calls `f_7001397bf4` | I |
| `0x7001399234` | indexes the pointer array at `+0x8` by `+0x30`, tails `f_7001386348` | I |
| `0x7001399270` | evaluates a kind `0x10` entry, stores 16-bit value at `+0xe` | I |
| `0x7001399430` | builds a kind `0x1a` entry and evaluates `f_70013965f4` | I |
| `0x70013998ac` | builds a kind `0x1b` entry and evaluates it | I |
| `0x700139999c` | zeroes *`x1` then tails `f_70013999b0` | I |
| `0x70013999b0` | main curve dispatcher: switches on the kind byte | I |
| `0x700139aa40` | compares curve kinds `0x16`/`0x1a` and a byte at `+0xbd8` | I |
| `0x700139ab40` | reads a packed float index from `[x0+0x18]+0x4` | I |
| `0x700139acf0` | multiplies the packed index at `+0x20` by the scale at `+0x530` | I |
| `0x700139ad2c` | returns the scale for the packed index at `+0x20`, else 0 | I |
| `0x700139ad70` | constructs a curve object by kind via the `+0xb48` jump table | I |
| `0x700139b1a0` | searches against the scale at `+0xdd8`, writes two outputs | I |
| `0x700139b2b8` | constructs a curve via `f_700139ad70` and returns its scaled value | I |
| `0x700139b414` | sets -1.0f at `+0x8` and rebases `+0x18`/`+0x20` offsets | I |
| `0x700139b440` | rebases the offsets at `+0x18`/`+0x20` into pointers | I |
| `0x700139b540` | collects entries from `+0x18`, calls `f_7001394144`, frees | I |
| `0x700139b614` | returns 0.5*sin(pi*x) (vtable slot 6) | I |
| `0x700139b640` | computes cosf envelope then stores packed byte limits at `+0x1c` and `+0x24` | I |
| `0x700139b6f0` | zero-initialises fields `+0x10` to `+0x60` and stores `0x1b` at `+0x5c` | I |
| `0x700139b780` | repacks the header words at `+0x0`/`+0x8`/`+0xc` into the output object | I |
| `0x700139b870` | sign-extends a 12-bit field from `x1` and converts it to float | I |
| `0x700139b9a8` | decodes a 22-bit signed field from `x1` into floats | I |
| `0x700139bcb8` | runs three SIMD helpers then multiplies two float pairs at `+0x28` | I |
| `0x700139bd70` | blends pose data through `f_70013f1700`, `f_70013f1200` and `f_70013f1950` | I |
| `0x700139c2a0` | second pose blend using the same `f_70013f1` helper trio | I |
| `0x700139c7d0` | third pose blend variant through `f_70013f1700`/`f_70013f1200`/`f_70013f1950` | I |
| `0x700139cd20` | loops count at `+0x5c` calling `f_700139cde8` for each index | I |
| `0x700139cde8` | updates one entry of the `+0x8` array via six helper calls | I |
| `0x700139d1e0` | writes the `+0x64` value into the `+0x8` bone then tails `f_70013acf20` | I |
| `0x700139d32c` | forwards to `f_70013acf20` with a pointer to `+0x10` | I |
| `0x700139d33c` | tests flags at `x1+0x2b0` via `f_700137f0d8` then updates state | I |
| `0x700139da38` | reads two floats from `x1+0x2b0` and stores halves at `+0x44` | I |
| `0x700139dc1c` | same two-float read from `x1+0x10`, stores halves at `+0x62` | I |
| `0x700139de00` | sets up temporary state and calls `f_700139e0fc` and `f_700139e484` | I |
| `0x700139e0fc` | initialises the output struct at `x1` and reads table at `+0x760` | I |
| `0x700139e484` | second variant: initialises the struct and calls `f_700139f95c` | I |
| `0x700139e7e8` | drives both pose variants, calling `f_700139edf4` and `f_700139f4a4` | I |
| `0x700139edf4` | compares byte `+0x11` of two objects and early-outs | I |
| `0x700139f4a4` | compares byte `+0x12` of two objects and stores the result byte | I |
| `0x700139f6f4` | scales the uint16 at `+0x2a` by 0.002 then takes sqrtf | C |
| `0x700139f95c` | same 0.002 scaling and sqrtf using the uint16 field at `+0x48` | C |
| `0x700139fbc4` | caches sub-objects from `+0xaa8` and `+0xfc8` into `+0x78` and `+0xa0` | I |
| `0x700139fc84` | frees the buffer at `+0x70` and clears the range at `+0x68` | I |
| `0x700139fd20` | teardown: clears fields `+0x38` to `+0x68` and frees pool blocks | I |
| `0x70013a07f0` | resets `+0x4` and re-registers buffers through the `f_7000536` pool calls | I |
| `0x70013a0980` | searches the array at `+0x70` by id `x1`, returns entry fields | I |
| `0x70013a09c4` | sets flag `+0xbc` when the global at `+0x568` is at least 13 | I |
| `0x70013a09e4` | caches objects from `+0xaa8` and `+0xcb0` then starts at `x1+0x7f` | I |
| `0x70013a0aa4` | guard on `+0x38` then blend via `f_7001397d80` and `f_7001397f24` | I |
| `0x70013a0bfc` | guarded blend calling `f_700135aeb4`, `f_7001399270` and `f_70013989e0` | I |
| `0x70013a0dcc` | third guarded blend variant calling `f_700135aeb4` and `f_7001398680` | I |
| `0x70013a0f40` | returns 1 early when `+0x38` is zero, else applies `f_70013999b0` | I |
| `0x70013a10f0` | virtual call through `+0x30` when the `+0x48` count is set | I |
| `0x70013a1260` | array insert or resize using operator new[] and free | C |
| `0x70013a1490` | large frame update calling `f_700138f320`, `f_7001391034` and `f_70013a1b20` | I |
| `0x70013a1b20` | null-checks `x1`, reads `+0x230` and calls six evaluation helpers | I |
| `0x70013a1dbc` | sibling of `0x70013a1b20` processing another body with the same callees | I |
| `0x70013a1fe0` | guarded call to `f_7001397fd8` using the table at `+0xfe0` | I |
| `0x70013a21c0` | memset plus pool calls rebuild the container at `+0x78` | C |
| `0x70013a28c0` | iterates the `+0x38` entries writing the array pointer at `+0x70` | I |
| `0x70013a2a5c` | compares uint16 fields `+0x0`/`+0x2` against 12345 and 27 | I |
| `0x70013a2ac0` | walks the table at `+0x40`/`+0x70` and returns the `+0xc40` global | I |
| `0x70013a2f60` | reallocates the buffer at `+0x78` unless `+0x58` equals `0x28a` | C |
| `0x70013a30a4` | constructor: clears `+0x78`, links `+0xcb0` and fills `+0x160` | I |
| `0x70013a31c0` | destroy path: dispatches `+0x160` slot `0x20` then calls `f_700139fd20` | I |
| `0x70013a32ac` | destroys the global object at `+0xc40` and clears its pointer | I |
| `0x70013a32f0` | resets state: calls `f_7001389910` then a virtual method at `+0x160` | I |
| `0x70013a34f0` | virtual call on the `+0x160` object then calls `f_7000559c3c` | I |
| `0x70013a3580` | looks up BALLWU1 via `f_700139fe50` then calls `f_70013a2f60` | I |
| `0x70013a3770` | resets the sub-object at `+0x98` after a virtual call | I |
| `0x70013a37b8` | calls `f_70013a0aa4` when the `+0x3e8` flag is set | I |
| `0x70013a38d0` | virtual call on `+0x160` and returns the float result | I |
| `0x70013a392c` | calls `f_70013a0bfc` when the flag at `+0x3e8` is set | I |
| `0x70013a3a80` | calls the `f_70013a0dcc` pose variant behind the `+0x3e8` flag | I |
| `0x70013a3be4` | blend variant calling `f_700135aeb4` and `f_70013983b0` | I |
| `0x70013a3dec` | blend variant calling `f_700139acf0` and `f_7001399430` | I |
| `0x70013a4008` | blend variant calling `f_700139acf0` and `f_70013998ac` | I |
| `0x70013a41d0` | virtual forward when the `+0x3e8` flag and the `+0x88` pointer are set | I |
| `0x70013a4340` | calls `f_700138aa1c` guarded by the `+0x3e8` flag and `+0x88` pointer | I |
| `0x70013a4528` | double virtual dispatch on the object at `+0x160` | I |
| `0x70013a4578` | virtual call then returns the constant 1 | I |
| `0x70013a45e0` | virtual dispatch then calls `f_70013999b0` and `f_70013acf20` | I |
| `0x70013a46e4` | forwards to `f_70013a10f0` after a virtual dispatch | I |
| `0x70013a4750` | tail-calls `f_700139b540` with the `+0x90` and `+0x230` keys | I |
| `0x70013a47b0` | null-guarded tail call to `f_700138c0d0` via `+0x90` and `+0x50` | I |
| `0x70013a47d4` | virtual call through `+0x160` and returns its result | I |
| `0x70013a4880` | virtual dispatch then checks the `+0x90` pointer of `x20` | I |
| `0x70013a4900` | iterates entries and calls `f_70013a1490` for each one | I |
| `0x70013a4ba0` | applies `f_70013897f0` and the `f_700138c09c`/`f_700138c0a4` pair | I |
| `0x70013a4d4c` | virtual dispatch then reads the `+0x88` pointer | I |
| `0x70013a4dc0` | virtual dispatch then forwards on the `+0x88` sub-object | I |
| `0x70013a4e98` | indexes a table by the `+0x88` field and returns the entry | I |
| `0x70013a4ed0` | virtual dispatch then forwards on the `+0x90` sub-object | I |
| `0x70013a4fb0` | virtual call through `+0x160` then updates state from caller data | I |
| `0x70013a5118` | returns the float at `+0x90` to `+0x10`, or zero when null | I |
| `0x70013a5130` | virtual dispatch then calls `f_700138d470` on the `+0x90` object | I |
| `0x70013a51e4` | virtual dispatch and tail forward through the `+0x160` object | I |
| `0x70013a5240` | virtual dispatch then rebuilds buffers via `f_70013a2f60` with new[] | I |
| `0x70013a54f0` | virtual call through `+0x160` followed by a long state update | I |
| `0x70013a5794` | calls `f_7001389910` then `f_70013a1fe0` plus two small helpers | I |
| `0x70013a58a0` | guarded by the `+0x3e8` flag, calls `f_700138a9d0` | I |
| `0x70013a5978` | reads `+0xa80` and `+0xa88` then calls `f_70013a1260` | I |
| `0x70013a5b50` | common virtual dispatch wrapper on the `+0x160` object | I |
| `0x70013a5c00` | second common virtual dispatch wrapper with one argument | I |
| `0x70013a5ca4` | rebuilds the container: `f_70013a21c0` then `f_70013a28c0` | I |
| `0x70013a5d90` | virtual dispatch then `f_700139ab40`, tails `f_700012d020` | I |
| `0x70013a5e88` | lazily creates a thread and stores it at `+0xe20` | C |
| `0x70013a5f70` | returns 1 when the global pointer at `+0xc40` is non-null | I |
| `0x70013a5f88` | allocates `0x178` bytes, memsets it and stores globals | C |
| `0x70013a6044` | tail-calls `f_70013a3580` with the global fetched from `+0xf88` | I |
| `0x70013a6058` | virtual dispatch wrapper around `f_700139fd20` | I |
| `0x70013a60a8` | one-shot flag at `+0x3e8` then calls `f_70013a32f0` | I |
| `0x70013a60f4` | returns a float through `+0xf88` when the `+0x3e8` flag is set | I |
| `0x70013a6180` | combines byte flags at `+0x88` and `+0x6d8` then calls `f_70013a5794` | I |
| `0x70013a61f8` | moves a byte flag from `+0x88` to `+0x6d8` and clears the source | I |
| `0x70013a6218` | moves the flag from `+0x6d8` back to `+0x88` and returns `+0x3ec` | I |
| `0x70013a6248` | guarded update using the `+0xf98` flag and the `+0xf90` table | I |
| `0x70013a63b0` | runs only when the flag at `+0x3f5` is set | I |
| `0x70013a6504` | compares the `+0x6c8` float with 0.75 and tails `f_7001385e20` | I |
| `0x70013a6870` | reads the `+0xf88` global and forwards a virtual call at `+0x160` | I |
| `0x70013a6ad4` | virtual dispatch via the `+0xf88` object, returns it in `x0` | I |
| `0x70013a6b40` | virtual dispatch via the `+0xf88` object, returns a float | I |
| `0x70013a6bac` | virtual dispatch via the `+0xf88` object plus extra state update | I |
| `0x70013a6c58` | reads the float at `+0x3ec` then calls `f_700138d5c0` | I |
| `0x70013a6cf0` | fills the constant table at `+0x404` and zeroes `+0x130` | I |
| `0x70013a6e40` | opens a file: strncpy path then `f_70018c66d0` in rbFS mode | C |
| `0x70013a6f28` | clamped read: checks the offset against `+0x114` then tail-reads | I |
| `0x70013a6f60` | early-outs unless the `+0x130` object has a positive `+0x1c` float | I |
| `0x70013a7200` | decodes from the stream object at `+0x130` gated by `+0x1d4` | I |
| `0x70013a7428` | checks flag bit 5 at `x3+0x9` then calls `f_70013a7200` | I |
| `0x70013a7580` | allocates a `0x48`-byte object, registers it, tails `f_700134e1bc` | C |
| `0x70013a78d8` | destructor: calls `f_70013a77a0` then frees the object | I |
| `0x70013a816c` | destructor: releases the container at `+0x140` then frees | I |
| `0x70013a81c0` | allocates the array of `x1` elements with operator new[] | C |
| `0x70013a8234` | frees the pointer at `+0x8`, else reads the halfword at `+0x10` | I |
| `0x70013a8410` | iterates the linked list at `+0x8` calling `f_70003cc314` | I |
| `0x70013a85f8` | releases members `+0x28` and `+0x30` then clears `+0x28` | I |
| `0x70013a866c` | initialises three `0x14`-byte records at the global `+0xe38` | I |
| `0x70013a86a0` | zero-initialises members and stores 5 at `+0x68` | I |
| `0x70013a86c4` | sets or clears bit 1 of the flags at `+0x4a` | I |
| `0x70013a86e4` | sets or clears bit 2 of the flags at `+0x4a` | I |
| `0x70013a8704` | sets or clears bit 6 of the flags at `+0x4a` | I |
| `0x70013a8724` | sets or clears bit 3 of the flags at `+0x4a` | I |
| `0x70013a8744` | conditionally sets bit 0 of `+0x42` when `+0x30` is set | I |
| `0x70013a875c` | sets or clears bit 11 of the flags at `+0x4a` | I |
| `0x70013a877c` | sets the bit 10 flag then rebuilds the buffer at `+0x50` | I |
| `0x70013a886c` | when flag bit 10 is set, copies `+0x4c` into the `+0x570` global | I |
| `0x70013a8914` | empty body with no operations | H |
| `0x70013a8920` | copies `x1` into the object, allocating via `f_70013a81c0` | I |
| `0x70013a8a00` | constructor: clears members and allocates through `f_70013a81c0` | I |
| `0x70013a8ac0` | guarded tail call to `f_70012ef220` through the `+0x28` pointer | I |
| `0x70013a8ae0` | virtual dispatch then clears the state at `-0x40` | I |
| `0x70013a8bc4` | virtual dispatch and returns the packed float results | I |
| `0x70013a8c2c` | tail-calls `f_70003ce470` with the index at `+0x68` | I |
| `0x70013a8c40` | updates via `+0x70` virtual then `f_7001349448`, tails `f_700012d020` | I |
| `0x70013a8d1c` | lazily creates the thread kept at `+0xe20` | C |
| `0x70013a8e08` | virtual dispatch then calls `f_70013a8ea4` with a stack flag | I |
| `0x70013a8ea4` | starts an animation: writes ids to `+0x4c` and `+0x4e` | I |
| `0x70013a8fd8` | compares the requested anim id with `+0x40` before switching | I |
| `0x70013a90d0` | gated by bit 8 of `+0x4a`, runs three pose updates | I |
| `0x70013a9294` | drives the pose sub-evaluators `f_70013a9c20` through `f_70013abcb0` | I |
| `0x70013a9440` | sets flag bit 2 at `+0x4a` and applies the pose | I |
| `0x70013a9844` | requests pose `0x186a0` then calls `f_70013a9440` | I |
| `0x70013a9900` | clears bit 9 at `+0x1a` then calls six size helpers | I |
| `0x70013a9b20` | validates the animation record then calls `f_70013a9900` | I |
| `0x70013a9c20` | applies one pose channel after the `f_70013a9b20` guard | I |
| `0x70013a9f80` | second pose channel, gated by bit 0 of `+0x4a` | I |
| `0x70013aa2e0` | third pose channel with a `f_70003ce030` pre-step | I |
| `0x70013aa510` | fourth pose channel over the same guard and dump calls | I |
| `0x70013aa740` | larger pose channel using sqrtf behind the `f_70013a9b20` guard | I |
| `0x70013aac30` | sibling of `0x70013aa740`, another sqrtf pose channel | I |
| `0x70013ab110` | large channel: blends via `f_70013f0a80` and `f_7001347fbc` | I |
| `0x70013ab750` | pose channel applying `f_70013ef4a4` after the usual guard | I |
| `0x70013abcb0` | largest channel: sqrtf plus `f_70013eea6c` quaternion blend | I |
| `0x70013ac27c` | drives four channels after a virtual dispatch | I |
| `0x70013ac324` | drives the other four pose channels after virtual dispatch | I |
| `0x70013ac3e0` | copies the pose block with memcpy, size `x8` times four | C |
| `0x70013ac5a4` | wrapper calling `f_70013ac5d0` with an extra argument 1 | I |
| `0x70013ac5d0` | computes and writes a three-float result at `x14` | I |
| `0x70013ac8e0` | returns early when `LD16[x1+0x40]` is zero, else quaternion math | I |
| `0x70013aca20` | second quaternion blend gated by the `+0x40` count | I |
| `0x70013accc0` | virtual dispatch then `f_70012ef228` on the state at `-0x48` | I |
| `0x70013acd80` | virtual dispatch then `f_70012ef228`, returns a float pair | I |
| `0x70013ace20` | calls the virtual method on `+0x10` then `f_70012ef444` | I |
| `0x70013acf20` | common pose commit: memcpy plus `f_70012f0fa0` and `f_70013ed70c` | I |
| `0x70013ad1dc` | releases the reference at `+0xc4008` and clears its flag | I |
| `0x70013ad280` | lazy init: aligns the stack and calls `f_70013ad640` | I |
| `0x70013ad3d4` | bump-allocates a `0x10`-byte record tagged `0x19` | I |
| `0x70013ad46c` | reads the counter at `+0xa4` under the `+0xc4008` lock | I |
| `0x70013ad4cc` | guarded query of the queue at `+0xc4008` | I |
| `0x70013ad5a0` | appends a record to the queue at `+0xc4018` | I |
| `0x70013ad5e8` | bump-allocates a `0x30`-byte record tagged `0x15` | I |
| `0x70013ad640` | zeroes the first `0x70` bytes of the object in 16-byte pairs | I |
| `0x70013ad668` | rewinds the write cursor at `+0x20` by `+0x2c` | I |
| `0x70013ad67c` | copies a record with stride `+0x2c` and advances the cursor | C |
| `0x70013ad6a0` | copies fields from `x1` into `+0x28` through `+0x40` | I |
| `0x70013ad6c8` | stores the pointer at `x1+0x8` into `+0x58` | I |
| `0x70013ad6d4` | stores a pointer at `+0x48` and a count at `+0x50` | I |
| `0x70013ad6e8` | points the cursor at `+0x20` to `+0x80` and sets the end | I |
| `0x70013ad704` | copies `+0x2c` bytes from `x1+0x8`, advancing the cursor | C |
| `0x70013ad720` | copies a record at negative stride from the `+0x20` cursor | C |
| `0x70013ad740` | zero-fills the count(`+0x28`) records of `0x20` bytes | I |
| `0x70013ad778` | inserts a variable-length record: header then payload | I |
| `0x70013ad7c4` | inserts a record whose payload comes from `x1+0x8` | I |
| `0x70013ad810` | walks the count(`+0x28`) records of `0x40` bytes and updates each | I |
| `0x70013add8c` | copies count times `0x40` bytes from `+0x60` to `x1+0x8` | C |
| `0x70013adda4` | indexes the `0x40`-byte record at `+0x60` by id, uses sqrtf | I |
| `0x70013ae0ec` | fills the record at `+0x60`+(id<<6), sets `+0x30` and `+0x38` | I |
| `0x70013ae1a0` | allocates `0x20` bytes per entry at `+0x10` for count `+0x50` | I |
| `0x70013ae320` | copies `0x20` bytes from `+0x70` to `x1+0x8` | I |
| `0x70013ae33c` | copies the count(`+0x50`) times 16 bytes from `+0x68` | C |
| `0x70013ae360` | iterates (count and ~1) records of `0x70` bytes at `+0x60` | I |
| `0x70013ae410` | compares two record arrays based at `+0x60` and `+0x30` | I |
| `0x70013ae560` | largest record routine: rebuilds via `f_70013af580` with sqrtf | I |
| `0x70013aec70` | computes the record address from stride and writes 5 at `+0x0` | I |
| `0x70013aed10` | zeroes the run of records between the two byte indices | I |
| `0x70013aed70` | converts the record table to angles with acosf then sinf | C |
| `0x70013aef40` | dispatches on a byte table entry at `+0xb54`, stores result at `x2+0xc` | I |
| `0x70013af120` | reads count `+0x28`, advances pointer `+0x10` by count<<6, stores `+0x60` | I |
| `0x70013af338` | multiplies two float pairs from `x1` and `x0`, stores at `+0x28` | I |
| `0x70013af580` | reads count `+0x28` and pointer `x1+0x8`, calls `f_70003cc314` | I |
| `0x70013af750` | initialises fields `+0x0`/`+0x10`/`+0x18` then walks a list of `x1` elements | I |
| `0x70013afb14` | clears bit 6 of `+0x10`, adds `x1` to counter at `+0x28` | I |
| `0x70013afbec` | copies flag byte and short fields to `x1`, tails `f_70013af7fc` | I |
| `0x70013afc50` | compares `x4` qwords of `x0` and `x1`, returns 1 if equal | I |
| `0x70013afcd0` | xors `x3` qwords of `x0` into `x1`, writes to `x2` | I |
| `0x70013afd20` | unpacks nibble-encoded bytes into output, stores length at `x3` | I |
| `0x70013afec0` | memsets `x3`>>4*16 bytes to zero then adds base and length | I |
| `0x70013aff78` | tests flag at `x1`, selects `x2` or 0, calls `f_7001346e24` | I |
| `0x70013b00dc` | subtracts two vec4s and stores result at `+0x10` and `+0x18` | I |
| `0x70013b0170` | tests low nibble of `x1`, then calls `f_70013b81f4` and `f_70013b0410` | I |
| `0x70013b0410` | clears `+0x1c10` and runs 3346-op update loop calling `f_70013b82a0` | I |
| `0x70013b3270` | fills `0x30`-stride slots up to `+0x840` then sets `+0xcd8` to 1.0 | I |
| `0x70013b3360` | guards null and alignment, stores index+1 at `x1+0x0` | I |
| `0x70013b33e0` | transforms vec3 by stored matrix rows, stores at `+0x1c18` | I |
| `0x70013b3580` | calls `f_70013b9660` and returns 1 | I |
| `0x70013b35b0` | tests flag bit 0 of `+0xcc4`, builds pose down to `f_70013d0b70` | I |
| `0x70013b36a0` | tests bits 3/4/18 of `+0xcc4` and runs pose sub-passes | I |
| `0x70013b3910` | tests bits 9/11/12 of `+0xcc4` then tails `f_70013d436c` | I |
| `0x70013b39e0` | clears `+0xcc0` and dispatches pose passes on `+0xcc6` bits | I |
| `0x70013b3c00` | tests bit 5 of `+0xcc6` then tails `f_70013cc6a0` | I |
| `0x70013b3e00` | transforms vec3 using `0x30`-stride matrix at index `x1` | I |
| `0x70013b3fa0` | scales basis rows of `0x30`-stride entry by -0.5 into `x2` | I |
| `0x70013b40e0` | clamps float to 0..1 and stores at `+0x840`+16*index | I |
| `0x70013b4100` | clamps float to 0..1 and stores at `+0x844`+16*index | I |
| `0x70013b4120` | clamps float to 0..1 storing at `+0x848`, plus matching getter | I |
| `0x70013b4170` | resolves pool pointers at `+0x1c00`/`+0x1c08` then tails `f_70013cde90` | I |
| `0x70013b4270` | resolves pool pointers then tails `f_70013ce170` | I |
| `0x70013b43a0` | checks count at `x2`+0, then runs `f_70013b4170` and `f_70013bf8e0` | I |
| `0x70013b4820` | compares mode at `x2`+0 with 1, runs `f_70013bf470` pass | I |
| `0x70013b4c30` | clamps float to 0..1 and stores at `+0x84c`+16*index | I |
| `0x70013b4c60` | counts 2-bit fields, returns `0x1ee0` plus `0xf0`*count | I |
| `0x70013b4cd0` | counts set bits over `0x2b0` bytes, returns packed count | I |
| `0x70013b4d30` | returns the constant size `0xce0` | I |
| `0x70013b4d40` | initialises block at `+0x15f0` with base-relative pointers and zeros | I |
| `0x70013b4f50` | resolves `0xb0`-stride entry at `+0x15f0` and stores field at `+0xa0` | I |
| `0x70013b53c8` | main 2228-op pose update over `0xb0` entries via three helpers | I |
| `0x70013b7470` | indexes `0x178`-stride entry by `x4` and updates its fields | I |
| `0x70013b77dc` | copies pool entry fields into `+0x90` and `+0x80` | I |
| `0x70013b7b9c` | picks 9 or 12 by flag, stores -1 or `x9` at `+0x528` | I |
| `0x70013b81f4` | initialises sub-blocks with `f_70013b92d0` three times then memsets | I |
| `0x70013b82a0` | sets `+0x1c00`=`0x10` and runs `f_70013b8374` then `f_70013b53c8` | I |
| `0x70013b8374` | initialises `0x1c00` pool, writes `0x2a`/`0x2b` at `+0x1b80` | I |
| `0x70013b92d0` | initialises four `0xb0`-stride blocks and stores at `+0x544` | I |
| `0x70013b939c` | copies struct via `f_70013c09d0`, then `f_70013c36bc` | I |
| `0x70013b9660` | large 3338-op pose solver using sinf and cosf | C |
| `0x70013bc900` | evaluates rotation from angle `x3` through `f_70013c0c50` | I |
| `0x70013bcc3c` | resets transform fields `+0x70` to `+0xa8` | I |
| `0x70013bcc78` | resolves `0xb0` and `0x60`-stride entries then tails `f_70013bcca0` | I |
| `0x70013bcca0` | interpolates `0x60`-stride matrix entry with weight 1.0 | I |
| `0x70013bcefc` | resolves entry pointers then tails `f_70013bcf30` | I |
| `0x70013bcf30` | applies scaling to `0x60`-stride transform taken from `x3` | I |
| `0x70013bd1b0` | negates float into `+0x48` of the resolved `0x60`-stride entry | I |
| `0x70013bd398` | negates product of two entry floats, stores at `+0x10`/`+0x18` | I |
| `0x70013bd564` | stores negated 4 and 1 into entry `+0x40`/`+0x48` | I |
| `0x70013bd61c` | guards index then stores -0.0 and 5 at `+0x48` | I |
| `0x70013bd858` | divides two floats and stores the quotient at `+0x58` | I |
| `0x70013bdad4` | guards index match then stores float pair at `+0x10`/`+0x18` | I |
| `0x70013bdcf4` | stores 3 and -2 pair at `+0x10`/`+0x18` of the entry | I |
| `0x70013bddb0` | computes entry pointer from `+0x98` then calls `f_70013c15c8` | I |
| `0x70013bde50` | compares `+0x90` with 1 then blends eight transforms | I |
| `0x70013be480` | large 420-op matrix blend over `0x60`-stride entries | I |
| `0x70013bead8` | checks counter at `+0x70` then evaluates pose components | I |
| `0x70013becd0` | ORs `f_70013bead8` result with the `x4` flag, tails `f_70013bed90` | I |
| `0x70013bed90` | computes zero-centred transform from `0xb0` and `0x60` entries | I |
| `0x70013bf02c` | copies transform fields then tails `f_70013bcca0` | I |
| `0x70013bf07c` | snapshots transform fields, zeroes `+0x30`/`+0x3c`, tails `f_70013bf0c0` | I |
| `0x70013bf0c0` | composes a transform from two vec4 pairs | I |
| `0x70013bf214` | restores transform fields then tails `f_70013bcf30` | I |
| `0x70013bf270` | tests a bitmask for the index then tails `f_70013bf2d0` | I |
| `0x70013bf2d0` | composes the indexed entry transform into the output | I |
| `0x70013bf470` | compares `+0x90` with 1 then runs `f_70013bde50` | I |
| `0x70013bf8e0` | wrapper that runs the `f_70013be480` matrix blend | I |
| `0x70013bfdd0` | guards `+0x90` >= 1 then runs `f_70013becd0` | I |
| `0x70013bfe54` | copies vec4 then applies mode bits from `+0x18` | I |
| `0x70013bfef8` | builds rotation from angle with sinf/cosf, mode 0xc branch | C |

</details>
<details>
<summary><code>0x70013c0000</code> to <code>0x70013fffff</code> · 434 functions</summary>

| Address | Role | Tag |
|---|---|---|
| `0x70013c0310` | extracts Euler angles from a matrix using atan2f and asinf | C |
| `0x70013c09a0` | zero-initialises the `0x60`-byte transform structure | I |
| `0x70013c09d0` | copies eight floats from `x1` into `x0` fields | I |
| `0x70013c0a9c` | tests four floats for zero, writes zero components | I |
| `0x70013c0b0c` | tests vec4 components and zeroes `+0x18`/`+0x1c` | I |
| `0x70013c0c50` | builds a rotation from an angle using sinf and cosf | C |
| `0x70013c10b0` | calls `f_70013bfef8` on `+0x50` and applies `+0x6c` flags | I |
| `0x70013c125c` | copies vec4 to stack then calls `f_70013c0310` at `+0x50` | I |
| `0x70013c13d0` | projects vec3 by multiplying and dividing, stores `+0x50`/`+0x58` | I |
| `0x70013c15c8` | multiplies two vec2 pairs into `+0x20`/`+0x28` | I |
| `0x70013c17bc` | initialises transform fields with 1.0 pairs and zeros | I |
| `0x70013c1824` | copies `0x30`-stride entry selected by `+0xc0` into `x0` | I |
| `0x70013c1970` | copies entry at `x2+0xb00` indexed by `+0x118` into `+0x78` | I |
| `0x70013c1aa8` | stores `+0x78` fields back into the indexed `0x30` entry | I |
| `0x70013c1be0` | adds two vec2s scaled by a factor into `+0x30`/`+0x38` | I |
| `0x70013c1dd0` | multiplies vec2 by transform and negates into `+0x40`/`+0x48` | I |
| `0x70013c1efc` | copies about `0xa0` bytes of floats from `x1` to `x0` | I |
| `0x70013c2000` | copies indexed `0x30` entry into `+0x1f8` to `+0x204` | I |
| `0x70013c23c0` | fills `0x30`-stride slots with vec2 pairs from `x2` | I |
| `0x70013c24e0` | fills eight `0x30`-stride slots at `+0x14` from `x1` | I |
| `0x70013c25a0` | returns `x0` plus `0x2c0` | I |
| `0x70013c25b0` | computes lengths between `0x60`-stride entries using sqrtf | C |
| `0x70013c2a90` | computes joint angle with acosf then rotates via sinf/cosf | C |
| `0x70013c32cc` | divides by table value at `+0x840`+(idx<<4), guards `+0x4e0` | I |
| `0x70013c3454` | runs `f_70013c2a90` for the two indices at `+0x508`/`+0x50c` | I |
| `0x70013c36bc` | derives 0 or 1 from two flags, stores `+0x4d8`/`+0x4dc` | I |
| `0x70013c391c` | assembles a frame record through six copy helpers | I |
| `0x70013c3bd4` | copies `0x60`-stride entry fields into `x1` up to `+0x26c` | I |
| `0x70013c3f04` | copies counts and a table entry into `x1+0xfc`/`+0x10c` | I |
| `0x70013c40f0` | guards `+0x534` then copies `0x30`-stride entries via `f_70013cb420` | I |
| `0x70013c4208` | compares `+0x6b4`/`+0x6bc` then copies transform via `f_70013bcc78` | I |
| `0x70013c4824` | writes `0x2c` bytes from `x2` into a `0x60`-stride slot | I |
| `0x70013c4b54` | second frame-record assembler built on six helpers | I |
| `0x70013c4e30` | per-bone frame builder, 1101 ops calling six helpers | I |
| `0x70013c6098` | builds a frame record and calls `f_70013bd61c` last | I |
| `0x70013c63f0` | converts Euler angles and copies transforms between entries | I |
| `0x70013c68dc` | maps index through the `+0x514` table then updates entry | I |
| `0x70013c6b2c` | computes length with sqrtf then updates the `0x60`-stride entry | C |
| `0x70013c6f40` | calls `f_70013c63f0` then indexes the `0xa0`-stride table | I |
| `0x70013c6ff8` | checks flag byte `+0x114` then solves with sqrtf | C |
| `0x70013c759c` | evaluates six sub-transforms into one record | I |
| `0x70013c77e0` | computes dot products of vec pairs, stores `+0x60`/`+0x68` | I |
| `0x70013c7ae0` | computes a multi-joint pose record through six helpers | I |
| `0x70013c8010` | computes a pose record with a five-way blend | I |
| `0x70013c82ec` | computes squared length of a vec3, stores at `+0x284` | I |
| `0x70013c84f8` | dot products of `+0x40`/`+0x48` fields, stores at `+0x280` | I |
| `0x70013c8980` | updates an entry then tails `f_70013bcefc` | I |
| `0x70013c8d5c` | computes vec3 length with sqrtf against `x1+0x220` | C |
| `0x70013c8fe0` | maps index through `+0x514` and computes length with sqrtf | C |
| `0x70013c9274` | evaluates a joint angle with acosf, sinf and cosf | C |
| `0x70013c9764` | computes an angle via asinf and powf | C |
| `0x70013c995c` | computes pose angles with acosf/sinf/cosf from `+0x240` | C |
| `0x70013ca0e8` | large angle solver, 678 ops, using acosf and sinf | C |
| `0x70013caba8` | normalises direction from `+0x1e0` with sqrtf and -0.9375 | C |
| `0x70013caf98` | normalises direction from `+0x120` with sqrtf and -0.9375 | C |
| `0x70013cb388` | initialises record with 1.0 pairs and zeroed blocks | I |
| `0x70013cb420` | returns `x0` plus `0xb38` | I |
| `0x70013cb430` | resolves `+0x15f0` and `+0x1c00` entries and copies a field | I |
| `0x70013cb50c` | updates the `+0x15f0` record through four transform helpers | I |
| `0x70013cb79c` | indexes the `+0x15f0` record by counter at `+0x1600` | I |
| `0x70013cb800` | computes an angle with acosf then tails `f_70013bd564` | C |
| `0x70013cbcb0` | applies a 1e-6 epsilon with acosf, tails `f_70013bd564` | C |
| `0x70013cc008` | zeroes two transform blocks then calls `f_70013cc4c8` | I |
| `0x70013cc4c8` | computes an indexed vec3 in the `+0x15f0` record | I |
| `0x70013cc6a0` | loops `f_70013cc008` over the `x21` sub-blocks | I |
| `0x70013cc714` | calls `f_70013cc008` for two sub-blocks | I |
| `0x70013cc798` | calls `f_70013cc008` with the index from `+0xe8` | I |
| `0x70013cc810` | branches on flag, scales by plus/minus 1.0, calls `f_70013cc008` | I |
| `0x70013ccbe0` | builds a transform chain from the `+0x1ed8` offset | I |
| `0x70013cd6c0` | loops `f_70013c25a0` over `0x30`-stride slots starting at `+0x1c` | I |
| `0x70013cd810` | updates the `+0x15f0` records through three helpers | I |
| `0x70013cdad0` | large record update calling six helpers at `+0x15f0` | I |
| `0x70013cde90` | resolves `0x40`-stride pool entry and divides into `x3+0x8` | I |
| `0x70013ce170` | resolves pool entry and scales into `x3+0x0`/`+0x8` | I |
| `0x70013ce37c` | resolves a pool record and composes two transforms | I |
| `0x70013ce60c` | indexes by counter `+0x1600` and stores entry via `f_70013bdad4` | I |
| `0x70013ce854` | resolves a `0xb0`-stride record then calls `f_70013ce60c` | I |
| `0x70013ce968` | updates the `+0x15f0` record through three transform helpers | I |
| `0x70013cebb0` | large record builder using sqrtf and six helpers | C |
| `0x70013cf5c4` | scales two vec2 products by `0x3c230000` into `+0x8` | I |
| `0x70013cf7d4` | pose record assembler calling six helpers | I |
| `0x70013cfe64` | tests two `x4` floats positive then calls `f_70013ce968` | I |
| `0x70013d0494` | indexes a bit table from `+0x164` then tails `f_70013d48dc` | I |
| `0x70013d0594` | copies a record then runs five transform helpers | I |
| `0x70013d09a0` | computes length with sqrtf from `+0x930`/`+0x938` | C |
| `0x70013d0b70` | largest builder, 2738 ops calling seven helpers | I |
| `0x70013d3730` | selects mode `0x12`/`0x13` and converts two angles | I |
| `0x70013d3b10` | indexes `0x178`-stride entry by `+0x544` and runs five helpers | I |
| `0x70013d3d6c` | builds a `0x178`-stride record through six helpers | I |
| `0x70013d436c` | resolves entry flags then tails `f_70013d0494` | I |
| `0x70013d43c4` | computes vec2 difference products, stores at `+0x40`/`+0x48` | I |
| `0x70013d45d0` | computes vec2 difference products, stores at `+0x70`/`+0x78` | I |
| `0x70013d48dc` | dispatches three joint sub-solvers for joint `x6` | I |
| `0x70013d496c` | checks joint code >= 2 then solves with sqrtf | C |
| `0x70013d4df8` | solves joint angles through six helpers | I |
| `0x70013d53cc` | big joint solver, 1340 ops, using sqrtf | C |
| `0x70013d69b4` | computes an angle via acosf and sqrtf for the joint entry | C |
| `0x70013d6db8` | solves joint rotation with acosf, sinf and cosf | C |
| `0x70013d7428` | computes an angle with acosf/sinf/cosf, stores at `+0x8` | C |
| `0x70013d7980` | dispatches on `x3` value 0, 1 or 2 to two solvers | I |
| `0x70013d7a1c` | compares two floats and zeroes a vec3 at `+0x34` | I |
| `0x70013d7a90` | runs the two IK sub-solvers `f_70013d8204` and `f_70013d9eec` | I |
| `0x70013d8090` | checks the `+0x13c` sign then calls `f_70013db7d4` | I |
| `0x70013d8204` | huge IK chain solver, 1843 ops, calls `f_70013dadc0` | I |
| `0x70013d9eec` | IK solver with sqrtf calling `f_70013dadc0` | C |
| `0x70013dadc0` | computes vec3 difference and products into `+0x30`/`+0x38` | I |
| `0x70013daf70` | resolves joint entry from `+0x15f8` and normalises with sqrtf | C |
| `0x70013db128` | uses the `+0x16c` index and 0.5 weight then `f_70013daf70` | I |
| `0x70013db320` | wraps `f_70013db128` with saved registers | I |
| `0x70013db7d4` | selects 0xb or 0xe from `+0x10c`, stores at `+0x8` | I |
| `0x70013dbd20` | solves with asinf, sinf and cosf plus sqrtf | C |
| `0x70013dc6f4` | selects offset `0x48` or `0x4c` from a flag, indexes pool | I |
| `0x70013dc7f8` | pose solver using six helpers and sqrtf | C |
| `0x70013dd208` | guards `+0x4bc` nonzero then builds the record | I |
| `0x70013dd304` | builds a record then runs the final `f_70013dd770` solver | I |
| `0x70013dd770` | final-stage solver, 620 ops, with sqrtf | C |
| `0x70013de190` | accumulates the `+0x15f0` entry selected by counter `+0x1604` | I |
| `0x70013de2c0` | indexes a `0x40`-stride pool entry then returns counter+3 | I |
| `0x70013de420` | computes a joint transform with sqrtf then tails `f_70013bcefc` | C |
| `0x70013de810` | calls `f_70013de8f0` and returns its result | I |
| `0x70013de840` | bounds-checks index against `0xcf` and returns a table value | I |
| `0x70013de870` | indexes dword table at `+0x4f0` by id `x1` below `0xcf` | I |
| `0x70013de8e0` | returns constant `0x790` | I |
| `0x70013de8f0` | loops copying dwords from `+0x2d4c` into array at `x0+0x4` | I |
| `0x70013de940` | strcmp name match then tests flags at `+0x0` and `+0x38` | I |
| `0x70013df4e0` | saves `x1` on stack and calls `f_70013deb60` | I |
| `0x70013e0240` | checks bytes left versus limit, tails `f_70013df510` when full | I |
| `0x70013e0a80` | strncpy `0x20` bytes then compares counter at `+0x5f8` with 1 | I |
| `0x70013e0b40` | strcmp scan of table at `+0x898` then tails `f_70013e1930` | I |
| `0x70013e0dc0` | allocates `0x48`-byte node and stores type 5 | I |
| `0x70013e0e80` | allocates `0x48`-byte node, type 0, attaches text | I |
| `0x70013e0f60` | allocates `0x48`-byte node holding `x1` as value | I |
| `0x70013e1020` | allocates `0x48`-byte node and stores type 2 | I |
| `0x70013e1100` | allocates `0x48`-byte node and stores type 3 | I |
| `0x70013e11c0` | allocates `0x48`-byte node then appends text via `f_7001c203e0` | I |
| `0x70013e1380` | returns constant 2 | I |
| `0x70013e1390` | validates args, strcmp-matches and adds a node | I |
| `0x70013e1660` | walks list through `+0x8` and `+0x20` comparing node with `x1` | I |
| `0x70013e16b0` | duplicates a string with strlen, alloc and strcpy | C |
| `0x70013e16f0` | formats text with vsnprintf into `0x100` buffer then duplicates it | C |
| `0x70013e17c0` | returns allocator handle kept at tpidr`+0x40` | I |
| `0x70013e17f0` | links node `x8` into a three-pointer list, returns 0 | I |
| `0x70013e1850` | tail-dispatches through function pointer at TLS `+0x40` | I |
| `0x70013e1890` | calloc: multiplies sizes, allocates via TLS, then memsets | I |
| `0x70013e18f0` | two dispatches through TLS pointers `+0x8` and `+0x10` | I |
| `0x70013e1970` | huge routine: memcpy/memset then bit-reversed byte packing | I |
| `0x70013e2ea0` | wrapper calling `f_70013e1970` with `x5` set to 1 | I |
| `0x70013e2ef0` | very large routine over `0x4000`-offset state, memcpy/memset | I |
| `0x70013e5f50` | memmove block routine on `+0xbf8` arrays, returns 0 or -1 | I |
| `0x70013e6270` | memmove block routine using `+0xf38` offsets, returns 0 or -1 | I |
| `0x70013e65d0` | block copy and move of `x4`+`x5` bytes, returns 0 or -1 | I |
| `0x70013e6a30` | initialises `0x20`-byte begin/end descriptor, returns 1 | I |
| `0x70013e6a50` | large buffer routine driven by pointer at `+0x18` | I |
| `0x70013e6fb0` | memmove routine with `x1`-`x4` offset, returns 0 or -1 | I |
| `0x70013e72e0` | builds 64-bit multiplier constants then tails `f_70013e7750` | I |
| `0x70013e7440` | fills `0x40`-byte state with constants derived from base `x1` | I |
| `0x70013e74a0` | advances byte counter at `+0x0` by `x2` and copies data | I |
| `0x70013e7660` | rotates state halves then tails `f_70013e7750` | I |
| `0x70013e7750` | table-driven mixing loop returning a 32-bit hash | I |
| `0x70013e7ba0` | hash entry choosing path by length `x1`, above `0x10` or 9 | I |
| `0x70013e7f40` | hashes 1..`0x400` bytes reading four 128-bit tables | I |
| `0x70013e8350` | length-dispatched hash calling `f_70013e8760` | I |
| `0x70013e8760` | updates three counters at `+0x880` by `x2` and mixes | I |
| `0x70013e8fb0` | accumulates hash over two ranges with rotate-xor mixing | I |
| `0x70013e91ac` | unpacks 10-bit and 8-bit fields, tests `0x8f` and `0x71` | I |
| `0x70013e91e4` | repacks `x0` bits into the `0x1fffe000` field of a new word | I |
| `0x70013e9204` | copies three 12-byte records from `x1` into `x0` | I |
| `0x70013e9240` | dot products then writes indices 21/1/2/3 to record | I |
| `0x70013e963c` | computes vector length and sign flag, returns 0 or 1 | I |
| `0x70013e9720` | normalises a 3-vector and stores scaled components | I |
| `0x70013e9a1c` | builds vector record via `f_70013eafc8` then copies it back | I |
| `0x70013e9a78` | copies eight floats from `x1` into `x0` fields | I |
| `0x70013e9ac4` | computes cross product of `x1` and `x2` vectors | I |
| `0x70013e9c64` | copies `0x20` bytes then adds float into `+0x2c` | I |
| `0x70013e9d54` | builds transform from fields `+0x18` and `+0x20`, stores `+0x28` | I |
| `0x70013ea07c` | scales nine floats of `x0` by a scalar register in place | I |
| `0x70013ea0dc` | interpolates two 3-vectors using -1 and 1 constants | I |
| `0x70013ea228` | copies floats from `x1` then 12 bytes from `x2` | I |
| `0x70013ea2d0` | packs fields `+0x0`/`+0x8`/`+0x28` then calls `f_70013f19b0` | I |
| `0x70013ea7ac` | initialises `0x38`-byte record with identity constants | I |
| `0x70013ea8bc` | interpolates 3-vectors with -1 and 1 into fields past `+0x20` | I |
| `0x70013ea9fc` | quaternion helper calling `f_70013ee578` then `f_70013eea6c` | I |
| `0x70013eae8c` | computes two 3-vector lengths with sqrt | I |
| `0x70013eaef0` | rearranges and negates quaternion fields in place | I |
| `0x70013eafc8` | builds `0x40`-byte record from `x1` floats and zeroes fields | I |
| `0x70013eb074` | interpolates 3-vectors then loops with stride `0x40` | I |
| `0x70013eb484` | computes sinf/cosf weights then fma-blends orientation values | I |
| `0x70013eb854` | builds rotation from sinf/cosf of angle at `x1`+0 | I |
| `0x70013eb994` | converts a direction to yaw and pitch using atan2f, asinf | I |
| `0x70013eb9ec` | selects axis from byte `0x7a`/`0x79`/`0x78`, calls asinf | I |
| `0x70013ebc04` | computes cos and sin pair into `x19+0x0` and `+0x3c` | I |
| `0x70013ebc74` | builds `0x40`-byte rotation record from `x1` vectors | I |
| `0x70013ebd48` | writes `x0` columns as rows into `x1`, sets 0/1/2 | I |
| `0x70013ebdac` | multiplies 3x3 matrix rows by vector, stores `+0x28` | I |
| `0x70013ebe5c` | rotation build with angle constant `0x3c8e` and sinf/cosf | I |
| `0x70013ec01c` | repeat of the rotation build for a printf-style caller | I |
| `0x70013ec1dc` | calls `f_70013e9ac4` then zeroes fields and stores `+0x3c` | I |
| `0x70013ec250` | rotation with cosf/sinf writing fields `+0x8`/`+0x10`/`+0x20` | I |
| `0x70013ec458` | cos and sin pair into `x19+0x18` and `+0x3c` | I |
| `0x70013ec4c4` | negated cos and sin pair, zeroes the `0x18` block | I |
| `0x70013ec52c` | rotation using sinf/cosf then tails `f_7000574c40` | I |
| `0x70013ec754` | dot products over `x0` fields then calls `f_70013ee578` | I |
| `0x70013ec848` | fills `0x40`-byte record from two 3-vectors and 1.0 | I |
| `0x70013ec974` | multiplies quaternion `x0` by `x1` in place | I |
| `0x70013ecab8` | transforms vector by matrix rows at `+0x30` and `+0x38` | I |
| `0x70013ecb50` | writes `x0` columns as three rows into `x1`, sets `+0x38` | I |
| `0x70013ecc10` | tolerance compare of two 3-vectors, returns 0 or 1 | I |
| `0x70013ecd60` | point-in-bounds test writing result to `x5`, returns 1 | I |
| `0x70013ed028` | bounds test via `f_70013ecd60`, returns 0 or 1 | I |
| `0x70013ed28c` | closest-point distance between two segments, writes `x4`+4 | I |
| `0x70013ed340` | 2D box overlap test returning a bool | I |
| `0x70013ed408` | segment intersection maths with sqrtf, returns bool | I |
| `0x70013ed5fc` | normalises `x1` with sqrtf, returns 0 when zero length | I |
| `0x70013ed70c` | fills `0x40`-byte record at `x1`, scaling fields by 2.0 | I |
| `0x70013ed7c4` | distance from `x1` to plane at `x0+0x30` using sqrt | I |
| `0x70013ed8e4` | squared-distance variant subtracting the result into v8 | I |
| `0x70013eda54` | subtracts two vectors then calls `f_70013f0364` | I |
| `0x70013edb9c` | radial containment test using radius field `+0xc` | I |
| `0x70013edc2c` | derives a frame from fields `+0x20` through `+0x2c` | I |
| `0x70013edd80` | builds an output record with sinf/cosf, 353 ops | I |
| `0x70013ee310` | blends `x1`/`x2` by weight at `x2+0x28`, calls `f_70013edd80` | I |
| `0x70013ee514` | multiplies two 3-vectors element-wise into `x8` | I |
| `0x70013ee578` | normalises with sqrtf and clamps to 1.0/0.25/-0.5 | I |
| `0x70013ee808` | copies `x1` fields to stack record, calls `f_70013ee578` | I |
| `0x70013ee870` | scales four floats by 1e-5 and stores them back | I |
| `0x70013ee8e0` | orientation to angles using asinf then atan2f | I |
| `0x70013ee99c` | half-angle cos and sin then sets `+0x8` of `x20` | I |
| `0x70013eea6c` | axis-angle from acosf and sinf, stores `+0xc`=3 | I |
| `0x70013eeb80` | normalises 3-vector by reciprocal dot product | I |
| `0x70013eebbc` | sin and cos of half angle written into `x20` | I |
| `0x70013eec28` | angle between vectors via `f_70013f04d8` then sinf/cosf | I |
| `0x70013eed50` | quaternion angle: sqrt then acosf, reads `+0x1c` | I |
| `0x70013eedfc` | dot products of two 4-float vectors, stores `+0xc` | I |
| `0x70013eee90` | slerp entry calling `f_70013ef1c0` and acosf, tails sinf | I |
| `0x70013ef1c0` | slerp inner: acosf angle then sinf/cosf weights | I |
| `0x70013ef4a4` | combines `x1`, `x2`, `x3` and 1.0 into `x0` | I |
| `0x70013ef75c` | limit or curve computation using powf, acosf and sinf | I |
| `0x70013efdb4` | angle via dot product and acosf, zeroes `+0x18` | I |
| `0x70013efe2c` | copies two 12-byte vectors from `x1` and `x2`, zeroes `+0x18` | I |
| `0x70013efe54` | dot of `x2` with vector at `+0xc`, returns bool | I |
| `0x70013efec8` | subtracts `x1` from `x2`, blends with `x3`, writes at `x6` | I |
| `0x70013efff0` | selects `+0x0` or `+0x4` float by index `x2` | I |
| `0x70013f0038` | adds 2D vector `x1` into `x0` in place | I |
| `0x70013f0058` | subtracts 2D vector `x1` from `x0` in place | I |
| `0x70013f0078` | scales 2D vector at `x0` by scalar v0 | I |
| `0x70013f0090` | divides 2D vector at `x0` by scalar v0 | I |
| `0x70013f00ac` | 2D vector length via multiply, fma and sqrt | I |
| `0x70013f00c0` | squared length of 2D vector at `x0` | I |
| `0x70013f00d0` | normalises 2D vector in place with 1/sqrt | I |
| `0x70013f0100` | scales 2D vector `x0` by v0, result into `x8` | I |
| `0x70013f0118` | cos and sin pair stored to `x19+0x0` | I |
| `0x70013f0170` | negates both components at `x0` in place | I |
| `0x70013f0190` | adds 2D vectors `x0` and `x1` into `x8` | I |
| `0x70013f01b0` | scales 2D vector `x0` into `x8` by v0 | I |
| `0x70013f01d0` | divides 2D vector `x0` by v0 into `x8` | I |
| `0x70013f01f0` | 2D vector equality test returning 0 or 1 | I |
| `0x70013f020c` | rotates vector at `x19` using cosf and sinf | I |
| `0x70013f0260` | rotates 2D vector at `x19` by an angle with cosf/sinf | I |
| `0x70013f02b4` | second rotation variant applying cosf/sinf to `x19` | I |
| `0x70013f0308` | cos and sin rotation storing `+0x8` of `x19` | I |
| `0x70013f0364` | transforms vector `x0` by 3x3 rows at `x1` | I |
| `0x70013f03a0` | dot products of `x0` and `x1` into `+0x0` and `+0x8` | I |
| `0x70013f03e0` | swaps 12-byte vector contents of `x0` and `x1` | I |
| `0x70013f040c` | applies matrix at `x1` to produce three output floats | I |
| `0x70013f0458` | applies matrix at `x1` including row `+0x18` | I |
| `0x70013f04a8` | adds `x1` scaled by v0 into `x0`'s three floats | I |
| `0x70013f04d8` | angle between vectors: dot, clamp, tail acosf | I |
| `0x70013f0574` | clamped acosf angle variant, tails acosf | I |
| `0x70013f060c` | transforms `x1` by matrix rows at `x2+0x0` and `+0x20` | I |
| `0x70013f0684` | interval overlap test over `x2`, `x3`, `x4`, returns bool | I |
| `0x70013f0870` | blends with constants 5.0, 4.0 and 3.0 into `x0` | I |
| `0x70013f09a4` | cubic evaluation with constants 3, 2 and 1 | I |
| `0x70013f0a80` | compares field `+0x0` with -1e6, returns bool | I |
| `0x70013f0af8` | power and log curve over ratio `x8`, result to `x19+0x8` | I |
| `0x70013f0dd8` | wraps angle using modf into `x19` fields | I |
| `0x70013f0f2c` | transforms `x1` by matrix rows at `x2`, stores `+0xc` | I |
| `0x70013f0fc8` | copies two floats from `x1` and writes 0/1 flags | I |
| `0x70013f0ff0` | copies 12-byte vector to stack then calls `f_70013f1510` | I |
| `0x70013f1020` | copies 12-byte vector to stack then calls `f_70013f15e0` | I |
| `0x70013f1050` | inverse lerp (a-b)/(c-b) clamped to zero | I |
| `0x70013f1090` | clamped two-sided inverse lerp between bounds | I |
| `0x70013f1130` | weighted lerp with early-out comparison of v0 and v3 | I |
| `0x70013f1200` | angle helper using sign test, sinf, cosf and atan2f | I |
| `0x70013f13b0` | subtracts two vectors then calls `f_70013f0364` | I |
| `0x70013f1510` | clamps two floats and writes the selected value to `x1` | I |
| `0x70013f15e0` | chooses a bounds record (0, 1, 2) into `x1` | I |
| `0x70013f16e0` | atan2f of the 2D difference between two vectors | I |
| `0x70013f1700` | copies `0x20`-byte state to stack then calls `f_70013f1790` | I |
| `0x70013f1790` | quaternion dot then acosf angle with clamping | I |
| `0x70013f1950` | builds stack quaternion via `f_70013e9a1c`, calls `f_70013f1790` | I |
| `0x70013f1990` | zeroes `0x20` bytes and writes `x9` into three dwords | I |
| `0x70013f19b0` | initialises `0x40`-byte record with `x9` at four offsets | I |
| `0x70013f19dc` | calls `f_7001442f9c` with 8, stores state at `+0xbc` | I |
| `0x70013f1a10` | reads four runtime values into `+0xb6` and `+0x9c` | I |
| `0x70013f1ae0` | calls `f_7001442f44`, stores `x3` at `+0xbc`, tails setup | I |
| `0x70013f1b0c` | checks flag bit 0 at `+0x10` then calls `f_7001385acc` | I |
| `0x70013f1ca4` | tests flag bit and type 4, calls `f_7001368060` | I |
| `0x70013f1d50` | same flag and type-4 test variant, calls `f_7001368060` | I |
| `0x70013f1e18` | bitmask test on state value minus 5, below `0x40` | I |
| `0x70013f1e40` | calls `f_700144ed04` and returns its first pointer field | I |
| `0x70013f1e60` | calls operator new and prepares a `0x49`-byte copy | I |
| `0x70013f2118` | vtable slot 1 destructor calling `f_70013f2020` then free | I |
| `0x70013f2140` | walks list at `+0x18` with float step, calls `f_70013f1a10` | I |
| `0x70013f2478` | forwards six arguments to `f_70013f25a0` after `f_70018c16b0` | I |
| `0x70013f2524` | reorders six arguments then calls `f_70013f25a0` | I |
| `0x70013f25a0` | large routine calling `f_700144ed04` and `f_7001443d24` in a loop | I |
| `0x70013f2a58` | state machine on `x1` up to 0xb calling five helpers | I |
| `0x70013f2cf0` | vtable slot 1 destructor resetting `+0x0` and freeing | I |
| `0x70013f2ed0` | vtable slot 5: mul-xor over list elements at `+0x18` | I |
| `0x70013f3134` | vtable slot 1 destructor freeing the member at `+0x18` | I |
| `0x70013f3190` | grows a vector: allocates, copies elements, frees old | C |
| `0x70013f3440` | operator new[] of `0x280` and fills record header fields | I |
| `0x70013f36ac` | tails `f_70013872d4` on member `+0x20` with constants | I |
| `0x70013f36d0` | releases member `+0x20` then clears the field | I |
| `0x70013f3700` | walks count at `+0x0` over array `+0x8`, resets `+0x38` | I |
| `0x70013f3a50` | selects codes `0x16` or `0x1a` from flag, writes `x1`+4 | I |
| `0x70013f3d40` | large pose builder: operator new[] plus five skeletal helpers | I |
| `0x70013f4ee0` | compares keys at `+0x0` of two arrays, stores a record | I |
| `0x70013f5010` | walks five-dword records selecting codes `0x12`/`0x15`/`0x16` | I |
| `0x70013f5090` | large routine calling `f_700187966c` on a `0x610`-offset buffer | I |
| `0x70013f59ec` | reads limb data at `+0x20`, calls `f_700135359c` and `f_70013f1700` | I |
| `0x70013f5bb0` | resets interval fields at `+0x0`, `+0x4` and `+0x10` | I |
| `0x70013f5eb0` | loops until list at `+0x20` drains, then clears `+0x4d0` | I |
| `0x70013f5fd0` | initialises subsystem, clears flag byte and stores self pointer | I |
| `0x70013f6018` | clears pointer at `+0x4d0` then runs long routine | I |
| `0x70013f6e68` | fills `0x28` bytes with 0 and `0x100000001` constants | I |
| `0x70013f6e84` | builds interval entries from argument and zeroes descriptors | I |
| `0x70013f71ec` | returns whether field `+0x300` equals 1, stores self at `+0x4e0` | I |
| `0x70013f726c` | increments counter at `+0x8` capped at 0xd | I |
| `0x70013f7280` | reads `+0x4e0` pointer and returns its first byte | I |
| `0x70013f7310` | stores argument bit at `+0x4e0+0x2` | I |
| `0x70013f7330` | reads flag byte `+0x4e0+0x3` as boolean | I |
| `0x70013f7360` | sets flag byte at `+0x4e0+0x3` | I |
| `0x70013f7380` | reads flag byte `+0x4e0+0x4` as boolean | I |
| `0x70013f73b0` | sets flag byte at `+0x4e0+0x4` | I |
| `0x70013f73d0` | reads flag byte `+0x4e0+0x5` as boolean | I |
| `0x70013f7400` | sets flag byte at `+0x4e0+0x5` | I |
| `0x70013f7418` | constructs interval record and copies vector from `+0x760` | I |
| `0x70013f7528` | initialises interval record then frees via `f_700055a810` | I |
| `0x70013f75d8` | stores argument pointer at `+0x4e8` | I |
| `0x70013f75f0` | remaps state code `+0x258` and dispatches interval setter | I |
| `0x70013f7680` | remaps animation state id `0x21`..`0x25` to compact index | I |
| `0x70013f76b0` | tests whether argument value is at most 0xf | I |
| `0x70013f76c0` | tests whether argument value is at most 0xf | I |
| `0x70013f76d0` | tests whether argument minus 0xf is at most 3 | I |
| `0x70013f76e0` | calls `f_7001442f44` and stores result at `+0xbc` | I |
| `0x70013f7708` | rebuilds state from tagged handle, writes `+0xb6` | I |
| `0x70013f7a80` | branches on state code `+0xbc` values `0x11` and `0x23` | I |
| `0x70013f7b88` | looks up handle at `+0xc` in table `+0xb38`, returns float | I |
| `0x70013f7be0` | tests handle lookup in table `+0xb38` is nonzero | I |
| `0x70013f7c38` | looks up tagged handle in table `+0xb38` and compares | I |
| `0x70013f7cac` | tests whether bit at `+0xc4` matches argument bit | I |
| `0x70013f7cc0` | computes scaled float from tagged interval handle | I |
| `0x70013f7dac` | tests whether object at `+0xa0` has kind `0x12` | I |
| `0x70013f7dcc` | combines state 0xe with table lookup equal to 7 | I |
| `0x70013f7e24` | matches interval handle against table and flag bits | I |
| `0x70013f8148` | tests lookup value in table `+0x9e8` is at most 2 | I |
| `0x70013f8194` | tests interval id equals `0x4b6` | I |
| `0x70013f81b4` | tests interval id `0x2333` or `0x232b` | I |
| `0x70013f81e0` | tests masked interval id `0x2332` or `0x232a` | I |
| `0x70013f8210` | tests state code `+0xbc` against bit mask `0xc680` | I |
| `0x70013f82b8` | tests state code `+0xbc` against bit mask `0xc680` | I |
| `0x70013f8360` | tests interval id in `0x524-0x527` or `0x2d2` | I |
| `0x70013f8398` | tests interval id in range `0xeef-0xef2` | I |
| `0x70013f83c0` | tests masked interval ids with bit patterns and `0x2c0e` | I |
| `0x70013f843c` | tests interval id in range `0x80b-0x826` | I |
| `0x70013f846c` | tests interval id `0x318-0x31d` via shifted mask | I |
| `0x70013f849c` | tests interval id in range `0x7bb-0x7bf` | I |
| `0x70013f84d8` | tests interval id `0x811-0x824` via shifted mask | I |
| `0x70013f850c` | tests interval id in range `0x81f-0x821` | I |
| `0x70013f8530` | tests interval id near `0x25` after adding tag bit | I |
| `0x70013f858c` | tests interval id `0x484` or `0x211e` | I |
| `0x70013f85b4` | checks signed 16-bit interval id against `0x1780` table | I |
| `0x70013f8750` | tests interval id in range `0xc8d-0xc90` | I |
| `0x70013f8778` | tests interval flags in table `+0x808` against mask `0x47` | I |
| `0x70013f8878` | tests bit from state `+0xbc` against mask `0x7ffffffc0` | I |
| `0x70013f892c` | tests interval id in range `0xf8e-0xf93` | I |
| `0x70013f898c` | tests interval id `0x96e` or `0x971` | I |
| `0x70013f89b4` | tests table lookup value equals 6 | I |
| `0x70013f89fc` | tests state `+0xbc` equals 0xb and id at most 3 | I |
| `0x70013f8a38` | tests interval handle against ids `0x776` and variant | I |
| `0x70013f8ab4` | large interval validation calling six helpers | I |
| `0x70013f9014` | tests interval id equals `0x2b7` | I |
| `0x70013f9034` | tests table lookup value equals `0x28` | I |
| `0x70013f9080` | tests table lookup value equals 0 | I |
| `0x70013f90d4` | tests table lookup value equals `0x16` | I |
| `0x70013f912c` | scales table lookup value into a float by multiply | I |
| `0x70013f9188` | checks table lookup entry and returns boolean | I |
| `0x70013f9244` | tests interval id `0x7bc` or `0x7bd` | I |
| `0x70013f92b0` | state `0x14` handler calling `f_7001442e18` | I |
| `0x70013f93fc` | state `0x1f` handler calling `f_700017d330` and `f_700011e878` | I |
| `0x70013f96d0` | tests interval id equals `0x2b7` | I |
| `0x70013f96f0` | state `0x1f` branch calling `f_700017d330` | I |
| `0x70013f9868` | reads interval id and byte +8, calls `f_7001385acc` | I |
| `0x70013f9948` | tests interval id `0x2d` and state 0xb | I |
| `0x70013f9970` | tests interval id equals `0x42` | I |
| `0x70013f9990` | tests state code `+0xbc` against shifted mask `x11` | I |
| `0x70013f9a24` | tests interval id `0x2b4` then extracts shifted bit | I |
| `0x70013f9ad0` | tests interval handle equals 4 or `0x36` | I |
| `0x70013f9b44` | table lookup test with extra flag checks | I |
| `0x70013f9c24` | returns 8.0f when helper true and state `0x11` | I |
| `0x70013f9cbc` | tests table lookup value in range around `0x12` | I |
| `0x70013f9d28` | tests interval id equals `0x18bd` | I |
| `0x70013f9d4c` | tests interval id `0x390` or `0x193a` | I |
| `0x70013f9d74` | tests interval id within small range and `0x28e7` | I |
| `0x70013f9db8` | state 0xb handler doing tagged table lookup | I |
| `0x70013f9ea8` | tests state 0xa with table lookup | I |
| `0x70013f9f08` | tests state 0xa with table lookup | I |
| `0x70013f9f68` | reads tagged interval record and returns float pair | I |
| `0x70013fa0a4` | large interval evaluation calling two struct helpers | I |
| `0x70013fa8dc` | tests interval id equals `0x865` | I |
| `0x70013fa8fc` | searches wide string via wmemchr when state `0x12` | I |
| `0x70013faa0c` | tests interval id plus tag bit is at most 2 | I |
| `0x70013faa34` | tests interval id in range `0x774-0x777` | I |
| `0x70013faa70` | tests interval id in range `0x57d-0x580` | I |
| `0x70013faa98` | state `0x1b`/`0x1f` handler clearing `+0xc0` | I |
| `0x70013fabb8` | constructs transition record from argument, calls `f_7001443f10` | I |
| `0x70013fb300` | computes element count of list at `+0x18` by divide | I |
| `0x70013fb340` | allocates object with operator new after lookup `0x2a` | I |
| `0x70013fb400` | destroys object, freeing list based at `+0x38` | I |
| `0x70013fb4a4` | deleting destructor calling `f_70013fb400` then free | I |
| `0x70013fb4e0` | allocates `0x2f`-element vector through `f_7001405e40` | I |
| `0x70013fb720` | large state update, 730 omitted ops | I |
| `0x70013fc260` | large loco state update calling six helpers | I |
| `0x70013fd260` | computes durations from list at `+0x38` and forwards | I |
| `0x70013fd4b0` | indexes list at `+0x528` and returns element | I |
| `0x70013fd570` | bounds-checks index at most `0x29` then returns element | I |
| `0x70013fd630` | indexes list at `+0x520` and returns element | I |
| `0x70013fd6f0` | large loco transition routine, 428 omitted ops | I |
| `0x70013fddf0` | returns element for state code `+0xbc` from list | I |
| `0x70013fded0` | indexes list at `+0x68` and returns element | I |
| `0x70013fe000` | very large state update, 1639 omitted ops | I |
| `0x70013ff900` | builds transition list and allocates via `MemAlign` path | I |
| `0x70013ffd20` | large update calling `f_70013f1200` and `f_70013f9c24` | I |

</details>

---

_Generated by `tools/map_functions_doc.py` from `work/map/index/` (and `work/map/saves/schema.json` for Save schema). `tools/map_roles.py` and `tools/save_schema.py` build that input from the game's code and saves. The pages are rebuilt on every run, so edit the tools, not the output._
