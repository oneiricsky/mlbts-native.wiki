_Tags: C string, symbol or import; I inferred via shape of code or call graph; H inferred via neighbours._

Region B, part 1 of 7: 3,500 functions read from their own code (725 confirmed by a string or a named callee, 2,758 inferred from the operations, 17 guesses). The roles are unverified; the audit is on [Read roles](Read-roles).

Rows are in address order, folded in 256 KB bands. The columns are the address, the role in plain words, and the tag that records what the reader relied on.

<details>
<summary><code>0x7000600000</code> to <code>0x700063ffff</code> · 780 functions</summary>

| Address | Role | Tag |
|---|---|---|
| `0x70006003a0` | walks the entries calling `f_7000600980` for each one | I |
| `0x7000600540` | iterates two ranges copying elements and freeing old storage | I |
| `0x7000600730` | compares range sizes then dispatches the copy via `f_7000600540` | I |
| `0x7000600980` | calls `f_7000600540` then advances the iterator at frame`-0x8` | I |
| `0x7000600ac0` | zeroes the serializer scratch behind the `+0x530` pointer for slot 211 of the class vtable | I |
| `0x7000600d10` | looks up a registered class name in the map at `+0x660` | I |
| `0x7000600dc0` | guarded lazy init returning the `std::string` "`FluxHandle<>`" at class data `+0xc0` | C |
| `0x7000600e50` | returns `x0 + 0x48` unchanged (const accessor for the member at `+0x48`) | I |
| `0x7000600e5c` | returns `x0 + 0xa8`; 107 callers use this as the pointer getter for the member at `+0xa8` | I |
| `0x7000600e64` | loads `+0x8` from the object then tail `f_7000600e70` | I |
| `0x7000600e70` | hashes the key at `+0x18` and tail `f_70005e9c30` | I |
| `0x7000600fbc` | thin forwarding wrapper: tail-calls `f_70005e9c30` with the same arguments | I |
| `0x7000600fcc` | virtual thunk: loads the vtable at *`x1` and tail-dispatches the virtual at `+0x18` | I |
| `0x7000600ff0` | builds an attribute object through `f_70006104f0` Method_Attribute | I |
| `0x7000601180` | initialises an attribute object: type 2 at `+0x4`, zero `+0x50` | I |
| `0x7000601320` | builds the attribute list via `f_70006014a0` when the member is set | I |
| `0x70006014a0` | initialises fields: sets `+0x4` to 1, clears `+0x50`, calls `f_7000602130` | I |
| `0x700060163c` | lazily initialises thread-local pool from `+0xd08`, stores result at `+0x8` | I |
| `0x70006016b4` | compares two objects' `+0x0` pointers and forwards to `f_7000602474` | I |
| `0x7000601730` | compares keys, then tail-calls `f_70006024d4` or `f_7000605970` on `+0x38` child | I |
| `0x7000601758` | thin forwarding wrapper: tail-calls `f_7000605970` | I |
| `0x700060175c` | thin forwarding wrapper: tail-calls `f_7000605b40` | I |
| `0x7000601760` | gets owner object at `f_70005748e0` and dispatches `f_70006017b0` when `+0x38` set | I |
| `0x70006017b0` | walks `FluxGroup` members at `+0x40` through four helpers, then `f_70005f6760` | I |
| `0x7000601970` | walks group members from `+0x40` with `f_7000604c60`, `f_7000604ce0`, `f_7000604d30` | I |
| `0x7000601a6c` | builds the handle debug text "!!(%s deleted object) RC:%d <&Handle0x%10x>" from the reference cou... | C |
| `0x7000601bf4` | builds a Describe debug dump through `f_7000607000` and `f_70005e9c30` | C |
| `0x7000601db8` | returns `x0 + 0xe0` (accessor for the member at `+0xe0`) | I |
| `0x7000601dc4` | resolves a broker entry then tail-calls `f_70006031ac` | I |
| `0x7000601de8` | resolves a broker entry then tail-calls `f_7000603958` | I |
| `0x7000601e20` | walks members at `+0x40` then tail-dispatches through `[x0+0x540]` | I |
| `0x7000601f40` | serialises the "`Null Handle`" text at `+0x545` for the handle field reached through `+0x6b8` (slot 212) | C |
| `0x7000601fb0` | allocates a node with operator new, resolves class, tail-calls `f_7000602eac` | I |
| `0x7000602130` | hot entry point (562 callers): runs `f_700060303c`, then tail-calls the handle-table dispatcher f_7... | I |
| `0x7000602154` | allocates and constructs object via operator new plus `f_7000604d80` | I |
| `0x70006022d4` | releases the `+0x38` child list with `f_7000604fe0` and free per entry | I |
| `0x7000602474` | looks up child in map at `+0x28` then recurses at `+0x10` | I |
| `0x70006024d4` | finds entry in map at `+0x28` and returns its `+0x38` pointer | I |
| `0x7000602520` | empty stub, returns immediately with no operations | H |
| `0x7000602530` | constructs node via `f_7000601fb0` then fills vector with `f_7000603a90` | I |
| `0x70006026a0` | resizes vector of 8-byte elements with operator new, free and `f_70005fb1d4` | I |
| `0x70006027a0` | creates node then copies name with `f_70005f2590` and operator new | I |
| `0x7000602920` | resolves node then dispatches virtual method at vtable `+0x20` | I |
| `0x70006029c0` | initialises container fields and allocates its array with operator new[] | I |
| `0x7000602af8` | tests flag bit 9 of `+0x5c` and dispatches through vtable `+0x30` | I |
| `0x7000602c10` | branches on flag bits 9, 10 and 12 of `+0x5c` before dispatch | I |
| `0x7000602eac` | walks the entries hanging off *`x1` and tail-dispatches each through its virtual at `+0x30` | I |
| `0x7000602f90` | checks flag bit 10 then forwards to `f_7000602c10` | I |
| `0x700060303c` | allocates and builds a registry node via `f_70006029c0`, tail-calls `f_7000603958` | I |
| `0x70006031ac` | drives the FHEM handle-manager report: walks the handle block and writes the dump through fwrite | C |
| `0x7000603400` | prints the handle-manager statistics: "`FHEM:Total ACTIVE: %d`", "FHEM:Available : %d", "FHEM:Req... | C |
| `0x7000603958` | null-checks both arguments then tail-dispatches a virtual method | I |
| `0x7000603a90` | grows a vector: counts elements, operator new, copies, frees old | I |
| `0x7000603bcc` | vector length-error wrapper for the `+0x4c0` container, then tail-calls `f_7000603be0` | C |
| `0x7000603be0` | long (806-line) move over the range `x23`..`x19`: per element calls `f_7000604890` and `f_70006046f0` | I |
| `0x70006046f0` | orders two entries by float key at `+0xc8`, swapping the pointers | I |
| `0x7000604890` | median helper over five entries calling `f_70006046f0`, indexes `+0x43c` | I |
| `0x7000604c20` | slot 213: calls `f_7000604d80` with `x1` = 1 on the `+0x718` member, then writes through `+0x640` | I |
| `0x7000604c60` | initialises a handle record: stores the object pointer at `+0x0` and sets the version at `+0x8` again... | I |
| `0x7000604ce0` | bumps the handle version at `+0x8` in a loop until it no longer collides with the live counter | I |
| `0x7000604d30` | compares the two handle version fields at `+0x8` and returns 1 when they differ | I |
| `0x7000604d44` | resolves a handle: compares the low-18-bit id with the record and picks `+0x3b0` or the record pointer | I |
| `0x7000604d80` | masks two words with `0xfffc0000` and sets flag bits from `x1` | I |
| `0x7000604dac` | copies packed flag bits from `x1+0x8` then tail-calls `f_7000604de0` | I |
| `0x7000604de0` | builds a string node via `f_70006056d0` and `f_7000604c60`, tail `f_7000605140` | I |
| `0x7000604fe0` | enters the handle manager via `f_7000601fb0`, dispatches a virtual at `+0x20`, then tail-calls f_7000... | I |
| `0x7000605090` | resolves node then tail-dispatches virtual method at vtable `+0x30` | I |
| `0x7000605140` | allocates and zeroes a block with operator new[] and memset | I |
| `0x70006056d0` | allocates zeroed buffer with operator new[] plus memset then fills it | I |
| `0x7000605970` | looks up child and tail-dispatches method at vtable `+0x20` | I |
| `0x7000605ac0` | compares key with the `+0x3b0` singleton, returning 0 on mismatch | I |
| `0x7000605b40` | lookup that tail-dispatches virtual method at vtable `+0x20` | I |
| `0x7000605c20` | allocates an object with operator new and zeroes its first two words | I |
| `0x7000605da0` | zeroes the two words at `+0x0` and `+0x8` of the object at `x0` (handle slot clear) | I |
| `0x7000605db0` | builds an asset object via `f_7000605c20` and `f_7000606570`, tail `f_7000606050` | I |
| `0x7000605fb0` | counterpart of the clear: initialises via `f_7000605c20`, dispatches the virtual at `+0x20`, tail f_7... | I |
| `0x7000606050` | constructs container with `f_7000605c20` and allocates its array | I |
| `0x7000606570` | copies an array of entries using operator new[] and `f_700054a348` | I |
| `0x70006067d0` | builds object via `f_7000605c20` and `f_7000606570`, dispatches vtable `+0x20` | I |
| `0x70006068e0` | serialises a container into JSON through `f_7000606a30` | I |
| `0x7000606a30` | writes a JSON array using snprintf-formatted keys and `f_70005dd430` | C |
| `0x7000606d10` | second JSON writer path calling `f_7000606a30` for the container | I |
| `0x7000606e60` | matches a key against object `+0x8` and checks flags at `+0x4` | I |
| `0x7000606ecc` | late init of the "`FluxPool`" at `+0x120`: builds it through `f_700055afd0`/`f_700055b900` while the po... | C |
| `0x7000606f80` | constructs a descriptor: stores `x1` at `+0x0` and masked flags at `+0x8` | I |
| `0x7000607000` | guarded lazy init returning the `std::string` "`Method_Describe`" at class data `+0x140` | C |
| `0x7000607090` | guarded lazy init returning the `std::string` "`Method_OnDestroyNode`" at class data `+0x180` | C |
| `0x7000607120` | guarded lazy init returning the `std::string` "`Method_FluxNodeGroup`" at class data `+0x190` | C |
| `0x70006071b0` | guarded lazy init returning the `std::string` "`Method_Update`" at class data `+0x1a0` | C |
| `0x7000607240` | guarded lazy init returning the `std::string` "`Method_SetupShaders`" at class data `+0x1b0` | C |
| `0x70006072d0` | guarded lazy init returning the `std::string` "`Method_Render`" at class data `+0x1c0` | C |
| `0x7000607360` | guarded lazy init returning the `std::string` "`Method_RenderDeferred`" at class data `+0x1d0` | C |
| `0x70006073f0` | guarded lazy init returning the `std::string` "`Method_PreRender`" at class data `+0x1e0` | C |
| `0x7000607480` | guarded lazy init returning the `std::string` "`Method_RenderTool`" at class data `+0x1f0` | C |
| `0x7000607510` | guarded lazy init returning the `std::string` "`Method_PostLoadNotify`" at class data `+0x210` | C |
| `0x70006075a0` | guarded lazy init returning the `std::string` "`Method_NLjson`" at class data `+0x220` | C |
| `0x7000607630` | guarded lazy init returning the `std::string` "`Method_Residency`" at class data `+0x240` | C |
| `0x70006076c0` | guarded lazy init returning the `std::string` "`Method_Broadcaster`" at class data `+0x250` | C |
| `0x7000607750` | stores `x1` at `+0x0` and the negated flag derived from `x2` (1 & ~`x2`) at `+0x8` | I |
| `0x7000607764` | empty function, 5 lines: prologue and return only; called from `0x700060ab10` | I |
| `0x7000607768` | null-checks the `+0x0` pointer then tail-calls `f_70005f71c4` | I |
| `0x7000607778` | formats a message with vsnprintf then calls `f_700055a490` for archive load | C |
| `0x70006078e0` | thin forwarding wrapper: tail-calls the memory report `f_70006078e4` | I |
| `0x70006078e4` | reports allocator/timing statistics through "`MemoryUsed (%s): %d bytes (%d kb) (%d mb)`" and Flu... | C |
| `0x7000607a80` | guarded lazy init returning the `std::string` "`Method_SceneAssociation`" at class data `+0x3c0` | C |
| `0x7000607b10` | guarded lazy init returning the `std::string` "`FluxNodeArchive`" at class data `+0x3d0` | C |
| `0x7000607ba0` | builds the node's "`Members`" list: opens the class broker via `f_700060efe0`, then adds members wi... | C |
| `0x7000607e10` | loads the node graph from the `+0x2f8` archive, freeing old entries | I |
| `0x70006081f0` | passes a zero byte flag to `f_7000609190` | I |
| `0x7000608214` | destructor-shaped: installs the vtable from class data `+0x7e8` and releases the `+0x130` member | I |
| `0x70006082b0` | saves a scene to a "`.json`" file: builds the path with strlen, serialises the node at `+0x2f8`/`+0x300` | C |
| `0x7000608a1c` | thin wrapper that tail-calls `f_700060b980` with `x1` = 0 | I |
| `0x7000608a30` | loads a .json archive node and walks its group members | I |
| `0x7000608b20` | builds the archive path with strlen and `f_700054b114` for loading | I |
| `0x7000608e58` | calls `FluxNodeArchive`::Load on the archive held at `+0x2f8` | C |
| `0x7000608fc4` | loads a node archive, naming the file in the "`FluxNodeArchive::Load (%s)`" log line | C |
| `0x7000609190` | recursively loads node children through four loader calls off `+0x2f8` | I |
| `0x7000609320` | frees the `+0x310` tree via `f_700060f360` and clears the field | I |
| `0x70006094bc` | constructs a loader object and calls `f_70005f6bbc` | I |
| `0x7000609608` | forwards the `+0x308` handle to `f_70005fcf10` | I |
| `0x7000609610` | loads the `AutoUpdate` node and calls `f_70005ff0a0` on it | I |
| `0x70006099e4` | allocates an object with operator new under the `+0x310` root | I |
| `0x7000609b60` | forwards the `+0x308` handle to `f_70005fda20` | I |
| `0x7000609b70` | creates a child via `f_70006099e4` and inserts it with `f_700060f1f0` | I |
| `0x7000609e30` | loads the `FluxNodeArchive` and posts Method_SceneAssociation | C |
| `0x700060a090` | iterates the "`FluxNodeArchive`" registry at `+0x3b8` under the `+0x3d8` guard, resetting the caller'... | C |
| `0x700060a190` | scene-association pass that first ensures the "`Method_SceneAssociation`" label at `+0x3c0`, then r... | C |
| `0x700060a3a0` | second archive load path posting Method_SceneAssociation after `f_70005f7220` | C |
| `0x700060a5b4` | reads the "`Filename`", "`ReadOnly`" and "`ClassRestrictions`" properties for the node, then load... | C |
| `0x700060a7a8` | parses JSON text into an object, logging pool address and destruction | C |
| `0x700060a978` | parses a JSON document into the node tree via `f_700060ab10` | C |
| `0x700060ab10` | big node loader/factory: reads "`Label`"/"`ClassRestrictions`" and builds "`ManagedNodes for %s`"... | C |
| `0x700060b770` | applies loaded values and fires Method_PostLoadNotify | C |
| `0x700060b980` | parses a .json file into an object using a strlen-sized buffer | I |
| `0x700060bb64` | passes `x0 + 0x218` to `f_70005f5fe0` (member accessor wrapper) | I |
| `0x700060bb6c` | runs Method_NLjson on the node then calls `f_7000600fbc` | C |
| `0x700060bd30` | tears down the archive: frees nodes and `FluxNodeArchive` handles | C |
| `0x700060bf20` | guards a recursive traversal, logging `RECURSION` `DETECTED` on repeats | C |
| `0x700060bfd0` | reads the byte flag at `+0x12` then runs the archive load path | I |
| `0x700060c2e4` | empty function, 5 lines: prologue and return only, no callers | I |
| `0x700060c2e8` | retargets sub-objects at `+0xc0` and `+0x168`, tail-calls `f_700060c320` | I |
| `0x700060c318` | passes `x0 + 0x210` to `f_700060c320` (setter wrapper for the `+0x210` member) | I |
| `0x700060c320` | swaps and applies an environment changer via `f_7001a50ff0` | C |
| `0x700060c460` | looks up a "`FluxNodeArchive`" by name: strcmp against the entries of the `+0x3d0` registry | C |
| `0x700060c58c` | registers the "`Scene`" node type: builds its method tables via `f_700060c7e0`/`f_700060c9f0` and fri... | C |
| `0x700060c7e0` | clone of the broadcaster node in the Scene table: `0x30` bytes via operator new, name from `f_700060`... | C |
| `0x700060c9f0` | clone of the `FluxNodeGroup` node in the Scene table: `0x50` bytes, compared via `f_700060de20` | C |
| `0x700060cd00` | clone of the NLjson node in the Scene table: `0x30` bytes via operator new, name from `f_70006075a0` | C |
| `0x700060cf10` | clone of the attribute node in the Scene table: `0x30` bytes, name from the `"Method_Attribute"` acce... | C |
| `0x700060d120` | clone of the `ImGui` node in the Scene table: `0x30` bytes, then the Dear `ImGui` helper `f_700061cd50` | C |
| `0x700060d330` | clone of the update node in the Scene table: `0x30` bytes, name from the `"Method_Update"` accessor | C |
| `0x700060d540` | clone of an `ImGui`-widget node in the Scene table: `0x30` bytes via operator new then `f_700061ccc0` | C |
| `0x700060d750` | clone of the destroy-notify node (`"Method_OnDestroyNode"`), then tail-calls the empty stub f_70006... | C |
| `0x700060d954` | frees the node object (tail to free); slot 1 of the Scene table's node vtable `0x7002184b18` | C |
| `0x700060d958` | allocates a `0x10`-byte object holding a vtable-derived pointer | I |
| `0x700060d97c` | stores the class data pointer at `+0xb18` into *`x1` (type-info setter for the Scene type) | I |
| `0x700060d98c` | empty function, 5 lines: prologue and return only (slot 4 of vtable `0x7002184b18`) | I |
| `0x700060d990` | frees the object at `x0` (tail to free); slot 5 of vtable `0x7002184b18` | C |
| `0x700060d994` | factory: allocates a `0x318`-byte node when type is 0 or 1 | I |
| `0x700060da0c` | destructor thunk dispatching through `+0x228` then freeing | I |
| `0x700060da50` | adjustor thunk in the Scene node vtable: `+0x20` rebase of this, then tail dispatch | I |
| `0x700060da6c` | tail-calls the `"Method_Broadcaster"` name accessor `f_70006076c0` (slot 3) | C |
| `0x700060da70` | allocates a `0x30`-byte object and tail-calls `f_7000607120` | I |
| `0x700060db20` | destructor of the `FluxNodeGroup` interface: installs the vtable from `+0x830`, releases the `+0x40` me... | C |
| `0x700060db9c` | deleting destructor: `+0x830` vtable install, `+0x40` release via `f_700054b114`, then tail-calls free | C |
| `0x700060dc24` | dispatches the virtual at `+0x30` on the `+0x40` child; stub `f_700060dc5c` when the pointer is null | I |
| `0x700060dc5c` | slot 3 of the Scene table's `FluxNodeGroup` vtable: tail-calls the `"Method_FluxNodeGroup"` accessor... | C |
| `0x700060dc60` | allocates a `0x50`-byte object then compares via `f_700060de20` | I |
| `0x700060de20` | compares two objects' `+0x20` pointers, freeing temporary storage | I |
| `0x700060df5c` | empty function, 5 lines: prologue and return only (slot 0 of vtable `0x7002184bd0`) | I |
| `0x700060df60` | frees the object at `x0` (tail to free); slot 1 of vtable `0x7002184bd0` | C |
| `0x700060df64` | allocates a `0x10`-byte object holding a vtable-derived pointer | I |
| `0x700060df88` | stores the class data pointer at `+0xbd0` into *`x1` (type-info setter) | I |
| `0x700060df98` | empty function, 5 lines: prologue and return only (slot 4 of vtable `0x7002184bd0`) | I |
| `0x700060df9c` | frees the object at `x0` (tail to free); slot 5 of vtable `0x7002184bd0` | C |
| `0x700060dfa0` | writes the pointer at *`x1` plus `0xc0` into *`x2` (offset out-parameter getter, slot 6) | I |
| `0x700060dfb0` | destructor thunk dispatching `+0x228` then tail `f_70006075a0` | I |
| `0x700060dff4` | virtual thunk in the NLjson node vtable: `+0x20` rebase of this, then tail dispatch | I |
| `0x700060e010` | tail-calls the `"Method_NLjson"` name accessor `f_70006075a0` (slot 3) | C |
| `0x700060e014` | allocates a `0x30`-byte copy holder with operator new | I |
| `0x700060e0c4` | destructor thunk dispatching `+0x228` then tail `f_70006104f0` | I |
| `0x700060e108` | virtual thunk in the attribute node vtable: `+0x20` rebase of this, then tail dispatch | I |
| `0x700060e124` | tail-calls the `"Method_Attribute"` name accessor `f_70006104f0` (slot 3) | C |
| `0x700060e128` | allocates a `0x30`-byte copy holder with operator new | I |
| `0x700060e1d8` | constructs a collection via `f_70005e9de0` and `f_700060e550` | I |
| `0x700060e394` | second collection constructor via `f_70005e9de0` and `f_700060e550` | I |
| `0x700060e550` | allocates aligned storage, reporting `MemAlign` failure, then `f_700060e6ac` | C |
| `0x700060e6ac` | reports a `vector` length error: passes the `+0x4c0` `std::vector` member to the length_error helper,... | C |
| `0x700060e6c0` | destructor thunk dispatching `+0x228` then tail `f_700061cd50` | I |
| `0x700060e704` | virtual thunk: reads the vtable pointer at `+0x20` and tail-dispatches through slot 2 (a Method_ImG... | C |
| `0x700060e720` | tail-calls `f_700061ccc0`, the Dear `ImGui` routine, for slot 3 of the Method_ImGuiTree vtable (5 lin... | C |
| `0x700060e724` | allocates a `0x30`-byte copy holder with operator new | I |
| `0x700060e7d4` | destructor thunk dispatching `+0x228` then tail `f_70006071b0` | I |
| `0x700060e818` | virtual thunk for the Method_Update vtable: tail-dispatches through the `+0x20` member's slot 2 | C |
| `0x700060e834` | tail-calls `f_70006071b0`, the routine that uses `"Method_Update"`, for slot 3 of that vtable | C |
| `0x700060e838` | allocates a `0x30`-byte copy holder with operator new | I |
| `0x700060e8e8` | destructor thunk dispatching `+0x228` then tail `f_700061ccc0` | I |
| `0x700060e92c` | virtual thunk: dispatches through the vtable pointer at `+0x20`, slot 2 of the Method_ImGui class | C |
| `0x700060e948` | tail-calls `f_700061ccc0` (Dear `ImGui`) as slot 3 of the Method_ImGui vtable at `0x7002184cf8` | C |
| `0x700060e94c` | allocates a `0x30`-byte copy holder with operator new | I |
| `0x700060e9fc` | destructor thunk dispatching `+0x228` then tail `f_7000607090` | I |
| `0x700060ea40` | virtual thunk for the Method_OnDestroyNode class: tail-dispatches through the `+0x20` member's slot 2 | C |
| `0x700060ea5c` | tail-calls `f_7000607090`, the routine that uses `"Method_OnDestroyNode"`, for slot 3 of that vtable | C |
| `0x700060ea60` | allocates a `0x30`-byte holder then runs a large copy loop | I |
| `0x700060eb10` | getter: returns 1 when the `FluxNodeArchive`'s `+0x100` member is non-null, else 0 | C |
| `0x700060eb20` | lazy singleton accessor returning the static `FluxNodeArchive` at `+0x3d0` (guard byte at `+0x3d8`) | C |
| `0x700060ebb0` | destroys a `FluxNodeArchive`: frees the `+0xa8` member via `f_700054a348`, then releases the `+0x3d0` s... | C |
| `0x700060eca4` | virtual dispatch slot: calls vtable `+0x30` on the object held at `+0x130` when non-null, else returns | I |
| `0x700060ece0` | copies/assigns archive state into `+0x100`: builds a temporary with `f_700054a338`/`f_700054a348`, abor... | I |
| `0x700060ee30` | slot 6 hook: if the argument and the `+0x100` member are both set, loads the archive then tails f_7... | I |
| `0x700060eecc` | tests bit 11 of the `+0x5c`/`+0x5e` flag word, then builds the `FluxNodeArchive` entry via `f_7000600e`... | C |
| `0x700060efe0` | registers the `FluxNodeArchive` class label and member tags via `f_7000600d10`/`f_7000601de8`, then p... | C |
| `0x700060f198` | recursively frees a binary tree through `+0x0` and `+0x8` children | I |
| `0x700060f1f0` | string-keyed lookup in the `+0x8` tree using strcmp and operator new | C |
| `0x700060f360` | recursively destroys a tree then calls `f_7001c1fef0` | I |
| `0x700060f3f0` | nlohmann detail::iter_impl::operator->: picks the object or array iterator from m_type and assert... | C |
| `0x700060f5c0` | builds a node member by member from JSON values via `f_70005ff210` | I |
| `0x700060f7e0` | copies a member list through `f_700060f940` and `f_700060fa30` | I |
| `0x700060f940` | grows a vector: operator new, copies entries, then `f_70005eb5ec` | I |
| `0x700060fa30` | nlohmann detail::iter_impl::operator== comparing two iterator positions, with `operator++` tail-c... | C |
| `0x700060fbf0` | rebuilds a slot array, relinking entries through `f_700060fe60` | I |
| `0x700060fe60` | inserts an entry into the table, growing it with operator new | I |
| `0x700060ffe0` | constructs a node then copies two vectors via `f_7000610150` and `f_7000610260` | I |
| `0x7000610150` | copies a vector of 8-byte elements with operator new and `f_7000610248` | I |
| `0x7000610248` | vector length-error reporter: hands the `+0x4c0` `vector` member to `f_700000e650` and returns | C |
| `0x7000610260` | grows a vector: counts elements, operator new, copies, frees old | I |
| `0x70006103a0` | vtable slot 215: seeds a temporary from the `+0xcb0` field into the `+0x810` target, then tail-calls... | I |
| `0x70006104f0` | lazy singleton accessor for the "`Method_Attribute`" table object at `+0x3f8` (guard byte at `+0x400`... | C |
| `0x7000610580` | initialises a small struct, clearing `+0x1` and `+0x4` and its `+0x10` vector | I |
| `0x70006105f0` | empty function, 5 lines: prologue and return only | I |
| `0x70006105f4` | builds the label table: allocates with operator new from the thread-local memory pool and fills i... | C |
| `0x7000610930` | constructs a Lights collection through `f_70006105f4` and operator new | I |
| `0x7000610b10` | fills the "`Method_Attribute`" table at `+0x400` under its static guard, building entries with f_70... | C |
| `0x7000610d20` | property walker over float, int32, bool, Vec2, Vec3 and Vec4 attributes | C |
| `0x7000611330` | int32 attribute converter: resolves the int32 type via `f_7000549f20` and writes the text through t... | C |
| `0x700061139c` | visits an int32 property, reading the class at `+0xd08` | C |
| `0x7000611590` | walks all six attribute types and snaps values via `f_70005f43e0` | C |
| `0x7000611b80` | visits a float property through `f_7000601320` | C |
| `0x7000611d70` | editor property walker over the six attribute types | C |
| `0x7000612350` | bool attribute converter: resolves the bool type via `f_7000549fb0` and stores the value through th... | C |
| `0x70006123bc` | visits a bool property, reading the class at `+0xd08` | C |
| `0x70006125b0` | walks all attribute types when the `+0x60` pointer is set | C |
| `0x7000612bb0` | Vec2 attribute converter: uses the Vec2 type descriptor `f_7000619b90` and the `+0x250` name helper | C |
| `0x7000612c1c` | visits a Vec2 property, reading the class at `+0xd08` | C |
| `0x7000612e10` | largest walker, 528 lines over the six attribute types | C |
| `0x7000613590` | Vec3 attribute converter: uses the Vec3 descriptor `f_7000619f20` and writes through `+0x250` | C |
| `0x70006135fc` | visits a Vec3 property, reading the class at `+0xd08` | C |
| `0x70006137f0` | property walker used by texture and asset loads, six types | C |
| `0x7000613f60` | Vec4 attribute converter: uses the Vec4 descriptor `f_700061a2f0` and writes through `+0x250` | C |
| `0x7000613fcc` | visits a Vec4 property with 136 inline ops | C |
| `0x70006141c0` | Mat33 attribute converter: Mat33 descriptor `f_700061aa20` plus the `+0x250` name helper; 33 lines wi... | C |
| `0x7000614230` | Mat34 attribute converter: Mat34 descriptor `f_700061aab0` plus the `+0x250` name helper | C |
| `0x70006142a0` | largest walker: 585 lines over the six attribute types | C |
| `0x7000614b10` | Mat44 attribute converter: Mat44 descriptor `f_700061ad00` plus the `+0x250` name helper; 3 callers | C |
| `0x7000614b7c` | visits a Mat44 property through `f_700061ad00` | C |
| `0x7000614d70` | compares sixteen floats at `+0x0` to `+0x3c`, returning 1 when equal | I |
| `0x7000614e80` | property walker that exits early when `+0x60` is null | C |
| `0x7000615570` | YOBB attribute converter: YOBB descriptor `f_700061b1a0` plus the `+0x250` name helper | C |
| `0x70006155dc` | visits a YOBB property through `f_700061b1a0` | C |
| `0x70006157d0` | attribute converter for the unnamed type descriptor at `f_7000619b00`: same shape as the Vec2 conve... | I |
| `0x7000615840` | walks properties then writes back through `f_70005f4380` | C |
| `0x7000615e94` | visits a `FluxHandle` property through `f_7000600dc0` | C |
| `0x7000616080` | attribute conversion dispatch: branches on the `+0x5c`/`+0x5e` flag word and calls the float, int32,... | I |
| `0x7000616860` | BSphere attribute converter: uses the BSphere descriptor `f_700061b110` and the `+0x250` name helper | C |
| `0x70006168d0` | `std::string` attribute converter: resolves the string type via `f_700054a040` and writes it through... | C |
| `0x700061693c` | visits a `FluxLabel` property via `f_7000549e00` | C |
| `0x7000616b30` | switches on the type at `+0x4` then walks six attribute kinds | C |
| `0x700061735c` | destructor thunk dispatching `+0x228` then tail `f_700061ccc0` | I |
| `0x70006173a0` | virtual thunk: loads the function pointer at `+0x20` of the object and tail-dispatches through it | I |
| `0x70006173ac` | tail-calls `f_700061ccc0` (Dear `ImGui`) for slot 3 of the Method_ImGui vtable at `0x7002184db0` | C |
| `0x70006173b0` | allocates a `0x28`-byte copy of the `+0x20` member | I |
| `0x7000617460` | string-keyed label lookup using strcmp, inserting a new entry | C |
| `0x7000617570` | slot 0 of the int32 attribute vtable: tags the type from the `+0x888` entry at `+0x10`, releases the... | C |
| `0x7000617600` | slot 1 of the int32 attribute vtable: same type-tag set-up, then tail-calls `f_70005fb3f0` | C |
| `0x7000617680` | attribute getter for an int32 member via `f_700061ca00` | C |
| `0x7000617908` | unreachable trap stub, 6 lines: slot 3 of the int32 attribute vtable, one `rt_udf` site | I |
| `0x7000617910` | slot 0 of the float attribute vtable: tags the type from the `+0x890` entry at `+0x10` and finishes v... | C |
| `0x70006179a0` | slot 1 of the float attribute vtable: type-tag set-up from `+0x890`, then tail `f_70005fb3f0` | C |
| `0x7000617a20` | attribute getter for a float member via `f_700061ca00` | C |
| `0x7000617ca8` | unreachable trap stub, 6 lines: slot 3 of the float attribute vtable, one `rt_udf` site | I |
| `0x7000617cb0` | slot 0 of the bool attribute vtable: tags the type from the `+0x898` entry and finishes via f_70006... | C |
| `0x7000617d40` | slot 1 of the bool attribute vtable: type-tag set-up from `+0x898`, then tail `f_70005fb3f0` | C |
| `0x7000617dc0` | attribute getter for a bool member via `f_700061ca00` | C |
| `0x7000618048` | unreachable trap stub, 6 lines: slot 3 of the bool attribute vtable, one `rt_udf` site | I |
| `0x7000618050` | slot 0 of the Vec2 attribute vtable: tags the type from the `+0x8a0` entry and finishes via f_70006... | C |
| `0x70006180e0` | slot 1 of the Vec2 attribute vtable: type-tag set-up from `+0x8a0`, then tail `f_70005fb3f0` | C |
| `0x7000618160` | attribute getter for a Vec2 member via `f_700061ca00` | C |
| `0x70006183e8` | unreachable trap stub, 6 lines: slot 3 of the Vec2 attribute vtable, one `rt_udf` site | I |
| `0x70006183f0` | slot 0 of the Vec3 attribute vtable: tags the type from the `+0x8a8` entry and finishes via f_70006... | C |
| `0x7000618480` | slot 1 of the Vec3 attribute vtable: type-tag set-up from `+0x8a8`, then tail `f_70005fb3f0` | C |
| `0x7000618500` | attribute getter for a Vec3 member via `f_700061ca00` | C |
| `0x7000618790` | unreachable trap slab, 8 lines: slot 3 of the Vec3 attribute vtable, three `rt_udf` sites | I |
| `0x70006187a0` | slot 0 of the Vec4 attribute vtable: tags the type from the `+0x8b0` entry and finishes via f_70006... | C |
| `0x7000618830` | slot 1 of the Vec4 attribute vtable: type-tag set-up from `+0x8b0`, then tail `f_70005fb3f0` | C |
| `0x70006188b0` | attribute getter for a Vec4 member via `f_700061ca00` | C |
| `0x7000618b48` | unreachable trap stub, 6 lines: slot 3 of the Vec4 attribute vtable, one `rt_udf` site | I |
| `0x7000618b50` | slot 0 of the Mat44 attribute vtable: tags the type from the `+0x8b8` entry and finishes via f_7000... | C |
| `0x7000618be0` | slot 1 of the Mat44 attribute vtable: type-tag set-up from `+0x8b8`, then tail `f_70005fb3f0` | C |
| `0x7000618c60` | attribute getter for a Mat44 member via `f_700061ca00` | C |
| `0x7000618f28` | unreachable trap stub, 6 lines: slot 3 of the Mat44 attribute vtable, one `rt_udf` site | I |
| `0x7000618f30` | slot 0 of the YOBB attribute vtable: tags the type from the `+0x8c0` entry and finishes via f_70006... | C |
| `0x7000618fc0` | slot 1 of the YOBB attribute vtable: type-tag set-up from `+0x8c0`, then tail `f_70005fb3f0` | C |
| `0x7000619040` | attribute getter for a YOBB member via `f_700061ca00` | C |
| `0x70006192d0` | unreachable trap slab, 8 lines: slot 3 of the YOBB attribute vtable, three `rt_udf` sites | I |
| `0x70006192e0` | slot 0 of the `FluxHandle` attribute vtable: tags the type from `+0x8c8` and describes the handle at... | C |
| `0x70006193a0` | slot 1 of the `FluxHandle` attribute vtable: tag set-up plus the `+0x18` handle walk, then tail f_700... | C |
| `0x7000619450` | attribute getter for a `FluxHandle` member via `f_700061ca00` | C |
| `0x7000619724` | unreachable trap stub, 7 lines: slot 3 of the `FluxHandle` attribute vtable, two `rt_udf` sites | I |
| `0x7000619730` | slot 0 of the `FluxLabel` attribute vtable: tags the type from `+0x8d0` and copies the label owned at... | C |
| `0x70006197d0` | slot 1 of the `FluxLabel` attribute vtable: tag set-up and label copy, then tail `f_70005fb3f0` | C |
| `0x7000619860` | attribute getter for a `FluxLabel` member via `f_7000549e00` | C |
| `0x7000619af4` | unreachable trap stub, 7 lines: slot 3 of the `FluxLabel` attribute vtable, two `rt_udf` sites | I |
| `0x7000619b00` | guarded one-time initialisation of the static table at `+0x410` | C |
| `0x7000619b90` | lazy singleton accessor returning the `Vec2` Flux type descriptor at `+0x418` (guard byte at `+0x420`) | C |
| `0x7000619c20` | reads a member from JSON through `f_700061ba90` | I |
| `0x7000619da0` | writes a member to JSON through `f_700061b870`, returns `+0x428` | I |
| `0x7000619f20` | lazy singleton accessor returning the `Vec3` Flux type descriptor at `+0x428` (guard byte at `+0x430`) | C |
| `0x7000619fb0` | reads a member from JSON through `f_700061ba90` | I |
| `0x700061a150` | writes a member to JSON through `f_700061b870`, returns `+0x438` | I |
| `0x700061a2f0` | lazy singleton accessor returning the `Vec4` Flux type descriptor at `+0x438` (guard byte at `+0x440`) | C |
| `0x700061a380` | reads a member from JSON through `f_700061ba90` | I |
| `0x700061a540` | writes a member to JSON through `f_700061b870` | I |
| `0x700061a700` | reads a member through `f_70005dd630` | I |
| `0x700061a890` | writes a member through `f_70005dd430`, returns `+0x498` | I |
| `0x700061aa20` | lazy singleton accessor returning the `Mat33` Flux type descriptor at `+0x488` (guard byte at `+0x490`) | C |
| `0x700061aab0` | lazy singleton accessor returning the `Mat34` Flux type descriptor at `+0x498` (guard byte at `+0x4a0`) | C |
| `0x700061ab40` | reads a member through `f_700061bda0` | I |
| `0x700061ad00` | lazy singleton accessor returning the `Mat44` Flux type descriptor at `+0x4a8` (guard byte at `+0x4b0`) | C |
| `0x700061ad90` | reads a member through `f_700061c370` | I |
| `0x700061af50` | writes a member through `f_700061c1b0`, returns `+0x4c8` | I |
| `0x700061b110` | lazy singleton accessor returning the `BSphere` Flux type descriptor at `+0x4b8` (guard byte at +0x... | C |
| `0x700061b1a0` | lazy singleton accessor returning the `YOBB` Flux type descriptor at `+0x4c8` (guard byte at `+0x4d0`) | C |
| `0x700061b230` | reads a member using `f_700061c780` and `f_700061ba90` | I |
| `0x700061b3d0` | writes a member using `f_700061c5c0` and `f_700061b870` | I |
| `0x700061b570` | reads a member through `f_700061bf60` | I |
| `0x700061b6f0` | reads a member through `f_700061bda0` with a formatted helper call | I |
| `0x700061b870` | second nlohmann detail::iter_impl::operator-> copy: dispatches on m_type and asserts the iterator... | C |
| `0x700061ba90` | numeric conversion using pow, then `f_700061bc54` | C |
| `0x700061bc54` | nlohmann JSON number construction: zeroes the value then parses it with `precision`/float handlin... | C |
| `0x700061bda0` | nlohmann iter_impl::operator-> used from `DirectionalLight` code: selects the object/array iterator... | C |
| `0x700061bf60` | number formatter via `f_700061c0d0` and `f_700001331c` | I |
| `0x700061c0d0` | nlohmann object/array build: zeroes the value, calls `f_7000619fb0`, then pushes via `f_700061c1b0` a... | C |
| `0x700061c1b0` | nlohmann iter_impl::operator-> copy: array/object iterator selected by m_type, asserting it is no... | C |
| `0x700061c370` | formatter variant calling `f_700061c4e0` and `f_700001331c` | I |
| `0x700061c4e0` | nlohmann JSON: builds the value at `x0` from `f_700061a380` then tails the object push `f_700061c5c0` | C |
| `0x700061c5c0` | nlohmann iter_impl::operator-> instance used when walking "drawableStart" JSON: dispatch on m_typ... | C |
| `0x700061c780` | reads a thread-local int32 through tpidr and `f_700061c8f0` | I |
| `0x700061c8f0` | nlohmann JSON: builds the value from `f_700061b570` then tails `f_700061c9d0` after the... | C |
| `0x700061c9d0` | returns the thread's stack-canary word: LD32 from the thread pointer + `0x34`, used by the `__assert`... | I |
| `0x700061ca00` | builds a single-value attribute descriptor through Method_Attribute | C |
| `0x700061cb60` | builds a two-value attribute descriptor through Method_Attribute | C |
| `0x700061ccc0` | lazy singleton accessor for the "`Method_ImGui`" type descriptor at `+0x4e8` (guard byte at `+0x4f0`)... | C |
| `0x700061cd50` | lazy singleton accessor for the "`Method_ImGuiTree`" type descriptor at `+0x4f8` (guard byte at +0x... | C |
| `0x700061cde0` | walks the `+0x1e0` list and reports each object as "`DELETED %s`" or live with its refcount via f_7... | C |
| `0x700061d30c` | builds the "`Method_ImGuiTree`" type descriptor at `+0x500` under its static guard, filling entries... | C |
| `0x700061d514` | draws an `ImGui` editor row for a `DELETED` object | C |
| `0x700061d6d8` | formats the inspector header "`%s (%d members)###%s`" from the object's name, member count at +0x... | C |
| `0x700061d950` | recursive node-graph walk with a visited set: prints the "`RECURSION` `DETECTED`" and "... | C |
| `0x700061dfbc` | zeroes a `0x18`-byte sub-object then tail-calls `f_70005f7220` | I |
| `0x700061dfe8` | initialises a small object: vtable pointer at `+0x0`, zero byte at `+0x8` | I |
| `0x700061e000` | empty function, 5 lines: prologue and return only; 21 callers treat it as a no-op completion | I |
| `0x700061e004` | unreachable trap stub, 5 lines with one `rt_udf` site; no callers | I |
| `0x700061e008` | empty vtable method, 5 lines: slot 3 of vtable `0x7002184ff8`, prologue and return only | I |
| `0x700061e00c` | constructor-side helper: installs the vtable from `+0x8e8` and releases the `+0x130` object when it i... | I |
| `0x700061e0a4` | allocates a node with operator new and constructs it via `f_700061e288` | I |
| `0x700061e200` | destroys a small object: installs vtable then frees the `+0x8` buffer | I |
| `0x700061e288` | constructs a node: zeroes `+0x0`, calls `f_700061efe0`, clears `+0x58` | I |
| `0x700061e2e0` | walks and frees the node's child containers | I |
| `0x700061e4d4` | allocates a `0x18`-byte entry with `f_70005f7a6c` and registers it | I |
| `0x700061e540` | copies an 18-byte record into the destination slot | I |
| `0x700061e6d0` | frees and rebuilds the child list via `f_700061e2e0` and `f_700061f1a0` | I |
| `0x700061e9d0` | slot 0 of vtable `0x7002184ff8`: stores the type-info pointer from `+0xfe8` + `0x10` into `[x0]` and tail... | I |
| `0x700061e9e4` | slot 1 of vtable `0x7002184ff8`: same type-info store from `+0x8f0` + `0x10`, then tail `f_70005fb3f0` | I |
| `0x700061ea18` | slot 2 of vtable `0x7002184ff8`: allocates a `0x18`-byte holder for the `+0x20` name string and runs f_... | I |
| `0x700061ea74` | empty 4-byte stub just before the `UndoManager` vtable; no callers, so nothing reaches it | I |
| `0x700061ea78` | getter: returns 1 when the `UndoManager`'s `+0x100` member is non-null, else 0 | C |
| `0x700061ea88` | lazy singleton accessor returning the static `UndoManager` at `+0x650` (guard byte at `+0x658`) | C |
| `0x700061eb18` | destroys `UndoManager` state: frees the `+0xa8` member via `f_700054a348` and releases the `+0x650` sta... | C |
| `0x700061ec0c` | virtual dispatch slot: calls vtable `+0x30` on the object at `+0x130` when non-null, else returns | I |
| `0x700061ec40` | copy/assign of `UndoManager` contents: builds a temporary with `f_700054a338`/`f_700054a348` when `+0x10`... | I |
| `0x700061ed90` | slot 6 hook: when the argument and the `+0x100` member are both set it applies the change, then tai... | I |
| `0x700061ee2c` | destructor: installs vtable`+0x10` and frees the `+0x8` buffer | I |
| `0x700061eeb8` | constructor using the `+0xd08` pool with a scoped lock at `+0x8` | I |
| `0x700061efe0` | registers the `UndoManager` class label and member tags via `f_7000600d10`/`f_7000601de8`, printing t... | C |
| `0x700061f1a0` | grows and reorders a buffer using memmove plus operator new | C |
| `0x700061f6c0` | inserts an element: memmove tail then operator new | C |
| `0x700061f850` | shift-and-insert using memmove and operator new | C |
| `0x700061f9e0` | vtable slot 216: clears the field block at `+0x10`..`+0x90` of the object at `x19` and tail-calls f_700... | I |
| `0x700061fb10` | setter: `ST64[x0+0x14]` = `x8`, a 64-bit field store; 8 callers such as `GroundPlane` and `ScaleDivider` | I |
| `0x700061fb20` | setter: writes `x8` into the 8-byte field at `x0+0x14`; called from `RayTrace` shadows and the `"%.0f"` d... | I |
| `0x700061fb2c` | allocates a node in the `+0x660` region and calls `f_700061fca4` | I |
| `0x700061fca4` | starts a coroutine via `f_70006406f0` and resets `+0x98` | C |
| `0x700061fe50` | releases a handle via `f_70005fb050` after `f_7000602130` | I |
| `0x7000620054` | advances a timer through `f_7000627790` and `f_7000628540` | I |
| `0x70006201d0` | converts two indices with `f_7000624b60` and multiplies them | I |
| `0x7000620220` | creates a two-element node array via `f_7000624940` and `f_700061fb2c` | I |
| `0x70006202c0` | releases the main handle via `f_70005fb050` under the `+0xd08` pool | I |
| `0x70006204e0` | checks element count against 1 then appends via `f_7000624940` | I |
| `0x70006205c0` | rebuilds a sub-object through `f_7000600e5c` and `f_70005f0df0` | I |
| `0x70006208a0` | builds fifteen stack values then calls `f_7000626820` | I |
| `0x7000620d50` | large stack builder storing `VS64` 15 down to 8, then `f_7000626820` | I |
| `0x7000621350` | requires at least two elements then builds the pair | I |
| `0x7000621440` | requires at least three elements then builds the triple | I |
| `0x7000621580` | builds a two-element tuple via `f_7000621350`, freeing intermediate results | I |
| `0x7000621680` | builds a three-element tuple via `f_7000621440` then frees temporaries | I |
| `0x7000621850` | converts a two-element tuple into a label pair via `f_700061693c` | I |
| `0x7000621918` | script self-test: `FindFirstObject` then a `SetAttr` / `GetAttr_s` / `GetAttr_h` / `GetAttr_f` ro... | C |
| `0x7000621a90` | finds the timer object with `FindFirstObject` and advances it | C |
| `0x7000621d84` | forwards the `+0x0` object to `f_7000627240` with a zero argument | I |
| `0x7000621d94` | finds or inserts converter node, stores it at `+0x18` | I |
| `0x7000621f64` | twin converter get-or-insert through `f_70006235a0`, node at `+0x18` | I |
| `0x7000622134` | Vec2 attribute conversion via `f_7000619b90`, reads slot `+0xd08` | C |
| `0x7000622330` | Vec3 attribute conversion via `f_7000619f20`, reads slot `+0xd08` | C |
| `0x700062252c` | Vec4 attribute conversion via `f_700061a2f0`, reads slot `+0xd08` | C |
| `0x7000622728` | Mat44 attribute conversion via `f_700061ad00`, reads slot `+0xd08` | C |
| `0x7000622924` | `FluxLabel` attribute conversion via `f_7000549e00`, slot `+0xd08` | C |
| `0x7000622b20` | bool attribute conversion via `f_7000549fb0`, reads slot `+0xd08` | C |
| `0x7000622d20` | hash-map lookup by key, returns 0 on miss | I |
| `0x7000622e60` | inserts map entry: operator new, `__next_prime`, `f_7000623200` | C |
| `0x7000623200` | allocates bucket array; bad_array_new_length on bad size | C |
| `0x7000623460` | second hash-map lookup, returns 0 when absent | I |
| `0x70006235a0` | second map insert: operator new, `__next_prime`, `f_7000623940` | C |
| `0x7000623940` | second bucket allocation with operator new and size guard | C |
| `0x7000623ba0` | Lua traceback builder: emits "`function '%s'`" frames and the "`stack traceback:`" text after the... | C |
| `0x7000623eb0` | Lua stack-growth check that raises "`stack overflow (%s)`" through the "%s:%d: " error formatter | C |
| `0x7000623f10` | Lua argument checker: raises "`bad argument #%d (%s)`" / "`calling '%s' on bad self (%s)`" with t... | C |
| `0x7000624030` | Lua message formatter: prefixes the text with "`%s:%d:` " from the current source and line via f_... | C |
| `0x7000624130` | module registration: looks the module up in the "`_LOADED`" table (strncmp compare) and stores or... | C |
| `0x7000624230` | Lua error helper for the file library: builds the "`%s:%d:` " location and passes the message to... | C |
| `0x70006242c0` | file-error reporter: pairs the file name with strerror(errno) as "`%s: %s`" | C |
| `0x7000624370` | errno-based failure path for a file operation: reads errno, formats the message and returns status 3 | C |
| `0x7000624400` | returns a value's type name: looks up the "`__name`" metafield, else the built-in type string | C |
| `0x70006244b0` | pushes a registry field, then tail-calls `f_7000628be0` | I |
| `0x70006244f0` | tests userdata metatable with `f_7000627510`, `f_7000626ca0`, `f_7000626410` | I |
| `0x7000624590` | checks userdata metatable, raises `f_7000624650` typeerror on mismatch | I |
| `0x7000624650` | type name for the argument-error path: resolves `light userdata` and "`__name`"-tagged types, the... | C |
| `0x7000624760` | Lua I/O option parser: matches the option characters and raises "`invalid option '%s'`" when none... | C |
| `0x7000624870` | resolves stack index, tests string, typeerror on failure | I |
| `0x7000624940` | converts slot via `f_7000627240`, typeerror when null | I |
| `0x70006249b0` | converts two slots then tails `f_7000623f10` offset `0x3c5` | I |
| `0x7000624a10` | value-presence check: raises "`value expected`" when the stack slot at `x1` holds nothing, via f_70... | C |
| `0x7000624a60` | reads slot, formats via `f_7000626fa0`, restores vector state | I |
| `0x7000624ad0` | converts slot to number via `f_7000626820` and `f_7000626fa0` | I |
| `0x7000624b60` | stack value to integer: raises "`number has no integer representation`" when the number is not in... | C |
| `0x7000624c10` | range-checked integer conversion of a stack argument, with the same "... | C |
| `0x7000624cd0` | grows the Lua string buffer: checks the request against the `LUABOX` block and raises "... | C |
| `0x7000624e00` | string buffer allocator: calls `f_7000629630`/`f_7000627510` and reports "... | C |
| `0x7000624ec0` | bounds a copy with `f_7000624cd0` then memcpy | C |
| `0x7000624f10` | strlen, bounds check, then memcpy into buffer | C |
| `0x7000624f70` | reads `+0x0`/`+0x10`, pushes via `f_70006277d0`, `f_7000629630` | I |
| `0x7000625010` | adds `x1` to field `+0x10` then tails `f_7000624f70` | I |
| `0x7000625020` | loads `+0x18`, looks up via `f_7000627240`, copies result | I |
| `0x70006250e0` | initialises buffer: base `+0x20`, size `0x2000`, owner `+0x18` | I |
| `0x7000625100` | same buffer init, then tails `f_7000624cd0` | I |
| `0x7000625120` | file `open`/`reopen` for the Lua I/O library: parses the mode, calls fopen, reports "... | C |
| `0x70006253a0` | reads stream `+0x8` with getc, resets loader fields | C |
| `0x70006254c0` | reads count from +0, fread into buffer, checks feof | C |
| `0x7000625540` | thin wrapper: spills two register arguments to the stack and calls `f_70006290e0` (Lua call set-up) | I |
| `0x7000625570` | detaches pointer at `+0x8` and returns stored `+0x0` | I |
| `0x7000625590` | measures string with strlen then calls `f_70006290e0` | C |
| `0x70006255e0` | tests metatable chain via `f_7000628360`, `f_7000627850`, `f_7000628000` | I |
| `0x7000625680` | gets `__tostring` via `f_70006263b0`, `f_7000628360`, `f_7000627850` | I |
| `0x7000625760` | gets an object's length and raises "`object length is not an integer`" when the length is not int... | C |
| `0x70006257d0` | luaL_tolstring: runs the "`__tostring`" metamethod, checks its return type, formats booleans and... | C |
| `0x7000625a00` | loads a Lua function body: rejects "`too many upvalues`" and guards with "`stack overflow (%s)`"... | C |
| `0x7000625b10` | predicate on a stack slot: compares the type tag with 5 and returns 1 or 0 | I |
| `0x7000625bb0` | module lookup in the "`_LOADED`" table used by the coroutine library setup | C |
| `0x7000625d20` | builds lookup name: strlen, strstr, memcpy, `f_70006277d0` | C |
| `0x7000625ef0` | calls `f_7000635e60` then stores via `f_7000626380` | I |
| `0x7000625f40` | branches on `x3`: allocator `f_70005b2da0` else tail `f_70005b2f20` | I |
| `0x7000625f70` | default Lua panic handler: formats the message and fprintf/fflush-es it as "... | C |
| `0x7000625fc0` | Lua state creation check: rejects "`multiple Lua VMs detected`" and "... | C |
| `0x7000626080` | checks key via `f_7000626820`, `f_7000627770`, `f_70006293d0` | I |
| `0x70006261d0` | calls `f_7000629630` and `f_7000627510`, returns zero | I |
| `0x7000626230` | reads ci/top/func fields and calls `f_7000629e60` | I |
| `0x7000626310` | loads 32-bit value and tails `f_700062a030` (stack overflow) | C |
| `0x7000626320` | moves stack top down by `x2` slots | I |
| `0x7000626380` | swaps field `+0xc0` through object at `+0x18`, returns old | I |
| `0x7000626390` | reads `+0xd0` of object at `+0x18`, adds `0x4b0` | I |
| `0x70006263b0` | maps 1-based index `x1` to a stack slot | I |
| `0x70006263f0` | computes stack slot count: top minus ci->func | I |
| `0x7000626410` | stack push helper: derives the slot from the `+0x20` base plus `x1` (<<4) and advances the stack top... | I |
| `0x7000626470` | index2value variant restoring stack via `f_7000626410` | I |
| `0x70006265b0` | writes slot at top, advances `+0x10` by `0x10` | I |
| `0x7000626730` | pushes a (tag,value) pair onto the Lua stack and advances the top pointer by `0x10` | I |
| `0x7000626820` | index2value: ci->func + idx*16, else nilvalue | I |
| `0x7000626900` | loads 8-byte entry from table at `x8+0x80` | I |
| `0x7000626920` | index2value then tag compared with `0x16` and `0x66` | I |
| `0x7000626a10` | index2value then tag == `0x13` (float) test | I |
| `0x7000626ae0` | index2value then numeric conversion via `f_700062fb30` | I |
| `0x7000626bb0` | index2value, tag&0xf, tests range 3..5 | I |
| `0x7000626ca0` | raw equality of two slots via `f_7000630800` | I |
| `0x7000626df0` | orders two values: equal/less/less-equal dispatch | I |
| `0x7000626f60` | parses string with `f_7000633800` (luaO_str2num), pushes result | C |
| `0x7000626fa0` | index2value then in-place number conversion `f_700062fb30` | I |
| `0x7000627090` | index2value then conversion through `f_700062fc10` | I |
| `0x7000627180` | index2value then long 223-op type dispatch | I |
| `0x7000627240` | formats a stack value as text: number conversion via `f_7000633b80`, then the release path `f_700062`... | I |
| `0x7000627420` | stack slot accessor: resolves `x1` against `x0+0x10`/`0x20` then calls `f_700062f8a0` to dispatch the access | I |
| `0x7000627510` | index2value leaf returning slot or nilvalue (touserdata) | I |
| `0x70006275e0` | index2value leaf used by thread-checking callers | I |
| `0x7000627690` | index2value leaf used by `__tostring` conversion | I |
| `0x7000627770` | pushes nil: tag 0 at `+0x8`, top += `0x10` | I |
| `0x7000627790` | pushes integer-zero slot with tag 3 | I |
| `0x70006277b0` | pushes float `x1` with tag `0x13`, top += `0x10` | I |
| `0x70006277d0` | creates or finds table entry via `f_700062bb00`/`f_700062bd70` | I |
| `0x7000627850` | marks a Lua object as fixed (`LD8[x0+0x8]` /= `0x40`) and links it into the `+0x18` list of its header | I |
| `0x70006278e0` | forwards six arguments then calls `f_7000633c60` and `f_700062cd80` | C |
| `0x7000627940` | spills arguments to stack, calls `f_7000633c60` and `f_700062cd80` | C |
| `0x70006279e0` | creates a collectable Lua object of the requested type via `f_70006355b0` and stores it at `+0x18` of... | I |
| `0x7000627ac0` | pushes boolean `x1` (tag 1), advances top | I |
| `0x7000627af0` | pushes light userdata `x1` (tag 2), advances top | I |
| `0x7000627b10` | pushes thread value (tag `0x48`), compares `+0xc8` | I |
| `0x7000627b40` | takes function at `+0x40`, calls `f_700062f4c0`/`f_700062f590` | I |
| `0x7000627c20` | index2value then `__index` chain `f_700062f690`/`f_700062fdc0` | I |
| `0x7000627d50` | index2value then field lookup following `__index` chain | I |
| `0x7000627eb0` | index2value then `f_700062f4c0` lookup with `__index` chain | I |
| `0x7000628000` | index2value then raw get via `f_700062f690` | I |
| `0x70006280e0` | stack slot getter used by the coroutine helpers: resolves the argument against the `+0x20` base the... | I |
| `0x70006281c0` | index2value then `f_700062f690` with 84 hidden ops | I |
| `0x70006282b0` | raw table read: looks the key up via `f_700062ee00`, compares the result tag with `0x45` and pushes it | I |
| `0x7000628360` | index2value leaf that returns or pushes a metatable | I |
| `0x7000628470` | index2value leaf used by a single caller | I |
| `0x7000628540` | fetches function `+0x40`, `f_700062f4c0`(2), tails `f_7000628580` | I |
| `0x7000628580` | walks `__newindex` chain (tag `0x45`), recurses | I |
| `0x7000628680` | stack slot accessor used by the table library: resolves the index then tail-calls `f_7000628580` | I |
| `0x7000628720` | index2value then assignment via `f_700062f4c0`/`f_700062c1f0` | I |
| `0x70006288a0` | index2value then 276-op set path `f_700062ed70`/c1f0 | H |
| `0x70006289c0` | table read path: resolves the argument slot then calls `f_700062eca0` with the table selected by f_... | I |
| `0x7000628ac0` | table write path: resolves the slot then calls `f_700062ed70` / `f_700062c1f0` to store the value | I |
| `0x7000628be0` | table access with metamethod fallback: runs `f_700062c070` and then `f_700062c2f0` for the lookup | I |
| `0x7000628d50` | index2value then calls `f_700062c070` | I |
| `0x7000628e60` | builds slot from top and `x1`, calls `f_700062abb0`/ab10 | I |
| `0x7000628f00` | protected call: guards with "C stack overflow" (`f_700062ab10`) and recovers via "error in error ha... | C |
| `0x70006290d0` | loads value/tag pair then tails `f_700062abb0` | I |
| `0x70006290e0` | calls `f_7000639000`, `f_700062b3f0`, `f_700062c210` | I |
| `0x70006291c0` | tests tag `0x46` at ci-8, tails `f_700063fe50` | I |
| `0x70006291f0` | getter: returns the status byte at `x0+0xc`, a Lua thread state | I |
| `0x7000629200` | compares `x1` with 9 then `f_7000635980`/`f_700062cf00` | I |
| `0x70006293c0` | calls `f_7000635040` and returns | I |
| `0x70006293d0` | index2value then `f_700062e630` (invalid key to next) | C |
| `0x70006294b0` | checks two arguments, guards length with `f_7000630ab0` | C |
| `0x7000629560` | index2value then length via `f_7000630db0` (get length of) | C |
| `0x7000629630` | reads `+0x18` then `+0x8`, stores into `x1` | I |
| `0x7000629650` | calls `f_700062be40` then pushes tagged `0x47` value | I |
| `0x70006296b0` | stack slot accessor for Lua indexing: resolves `x1` against the `+0x20` base and returns the TValue | I |
| `0x7000629800` | names an unnamed function: returns "`(*no name)`" when the closure has no debug name | C |
| `0x70006299f0` | index2value then reads upvalue entry `x2`*8 | I |
| `0x7000629b80` | index2value then `f_700062c2c0` and `f_700062c210` | I |
| `0x7000629d50` | throws a Lua error: fills the status byte at `+0xc` and longjmps, falling back to "... | C |
| `0x7000629e60` | protected execution: setjmp, swaps errorJmp at `+0x58` | C |
| `0x7000629ee0` | grows stack, recurses, reads `+0xb8` and `+0x38` | I |
| `0x700062a030` | stack space check: compares the `+0xb8` frame limit with `0xf0000` and raises "`stack overflow`" via... | C |
| `0x700062a0c0` | calls `f_7000635a00`/5a70 then `f_7000629ee0`, tails `f_700062a370` | I |
| `0x700062a190` | stack room check: compares the free slots (`+0x30` - `+0x10`) with `0x1f` and raises "`stack overflow`" | C |
| `0x700062a240` | grows the Lua stack when the pending flags at `+0xa8`/`+0xcc` ask for it, raising "`stack overflow`"... | C |
| `0x700062a370` | 795-op frame routine, reads `+0xc8`/`+0x40`, tails `f_7000631130` | H |
| `0x700062a5f0` | Lua `call` dispatch: enters a Lua or C function (debug name "`call`"), growing the stack and rais... | C |
| `0x700062ab10` | C-call depth guard: increments the `+0xc6` counter and raises "`C stack overflow`" when it reaches... | C |
| `0x700062abb0` | call guard: bumps both the `+0xc4` and `+0xc6` depth counters and raises "`C stack overflow`" past th... | C |
| `0x700062ac50` | coroutine resume: validates the coroutine state and continues the yielded frame, reporting "... | C |
| `0x700062af90` | resumes after a yield: rewinds the saved `pc` (`LD64[x0+0x10]` - slot*`0x10`) and re-enters the interpr... | I |
| `0x700062b070` | checks frame `+0x40`, calls `f_700062a370`, stores `+0xc4` | I |
| `0x700062b1c0` | predicate: returns 1 when the coroutine depth counter at `+0xc4` is zero | I |
| `0x700062b1d0` | lua_yield: errors with "`attempt to yield from outside a coroutine`" or "... | C |
| `0x700062b260` | protected-call recovery: saves and restores the `+0xb0`/`+0xcc`/`+0xc4` state and reports "... | C |
| `0x700062b3f0` | reads `+0xc4`/`+0x38`/`+0xb0`, calls `f_700062b260`/`f_70006340d0` | I |
| `0x700062b4e0` | chunk loader: validates the mode string and raises "`attempt to load a %s chunk (mode is '%s')`" | C |
| `0x700062b620` | compares string objects: lengths at `+0x10` then memcmp | C |
| `0x700062b670` | string hash loop: rotate, xor, add over length | I |
| `0x700062b6c0` | reads flag `+0xa`, fills `+0xc` index, sets `+0xa` | I |
| `0x700062b730` | allocates object sized from `+0x3c` via `f_700062bfb0` | I |
| `0x700062b8b0` | scans `0x350`-byte records, stores pointer at `+0x530` | I |
| `0x700062b910` | opens a Lua state: allocates the main state block via `f_700062b730` and fills `+0xd8`..`+0x530`, raisi... | C |
| `0x700062bb00` | allocates small block; memcpy/memcmp; `f_700062c050` on failure | C |
| `0x700062bcd0` | allocates `x1+0x19` bytes of type `0x14` | I |
| `0x700062bd20` | unlinks hash node and decrements `+0x38` count | I |
| `0x700062bd70` | interns string: strcmp/strlen then `f_700062bb00` | C |
| `0x700062be40` | allocates `x1+0x28` bytes via `f_700062c270`/c050 | C |
| `0x700062bea0` | counts a fixed-size table and raises "`too many %s (limit is %d)`" when it grows past its limit | C |
| `0x700062bfb0` | calls the allocator function pointer at `+0x18` through `rt_dispatch` and errors via `f_7000629d50` whe... | I |
| `0x700062c050` | reports "`memory allocation error: block too big`" through the Lua error formatter `f_7000634bf0` | C |
| `0x700062c070` | reads flags `+0x55`/`+0x54`, tails `f_700062c0a0` | I |
| `0x700062c0a0` | walks table at `+0x8` using flags `+0x9`, stores `+0x20` | I |
| `0x700062c1f0` | links object into free-list head at `+0x78` | I |
| `0x700062c210` | checks `+0x55` flag then tails `f_700062c0a0` | I |
| `0x700062c240` | links object into `+0xa0` list, sets `+0x58` | I |
| `0x700062c270` | allocates `x1` bytes with type `x1`&0xf via `f_700062bfb0` | I |
| `0x700062c2c0` | decrements refcount `+0x8`, frees via `f_700062bfb0` | I |
| `0x700062c2f0` | tests udata flag `+0xa`, runs `__gc` via `f_700062c4a0` | I |
| `0x700062c3d0` | walks `+0x98` finalizer list, tails `f_700062c4a0` | I |
| `0x700062c4a0` | frees object graph via `f_700062bd20`/ee40/5db0/5860 | I |
| `0x700062c670` | 536-op collector pass, calls `f_700062d220`/d940/dc30/dea0 | H |
| `0x700062cd80` | frees a Lua collectable: runs the finaliser path `f_700062c670` then the collector `f_7000635980`, re... | C |
| `0x700062cf00` | sweeps strings, sets `+0x56`, calls `f_700062c4a0`/c670 | I |
| `0x700062d080` | runs the "__gc" metamethod of a collectable and reports failure as "... | C |
| `0x700062d210` | loads top`-0x20`, tails `f_700062abb0` (C stack overflow) | C |
| `0x700062d220` | barrier pass: flags `+0x9`, strchr scan, recurses | C |
| `0x700062d940` | reads `+0x1a0` pointer, tests tag&3, calls `f_700062c0a0` | I |
| `0x700062da60` | reads flags `+0xb`, walks grey object fields | I |
| `0x700062dc30` | iterates fields from `+0x88`, recurses `f_700062d220` | I |
| `0x700062dea0` | iterates object fields comparing with `x2` via `f_700062c0a0` | I |
| `0x700062e050` | scans table `+0x55c` by index, `f_700062bd70`/c240 | I |
| `0x700062e0c0` | resolves metamethod via `f_700062f530`, sets `+0xa` bit | I |
| `0x700062e120` | dispatches on tag values 7 and 5 via `f_700062f530` | I |
| `0x700062e190` | type name for an error message: reads the value tag at `+0x8` (`0x47` or `0x45`) and returns the "... | C |
| `0x700062e240` | metamethod call setup under `f_700062abb0`/ab10 guards | I |
| `0x700062e310` | bitwise operation: tag&0xf dispatch, `f_700062f530`, `f_7000634ef0` | I |
| `0x700062e4c0` | arithmetic operator dispatch: runs it via `f_700062e310`, raising "`perform arithmetic on`" or "... | C |
| `0x700062e5c0` | calls `f_700062e310` with `x3`, returns result | I |
| `0x700062e630` | table next: validates the key and continues the iteration, raising "`invalid key to 'next'`" for... | C |
| `0x700062e820` | table set: allocates via `f_700062bfb0`, `f_700062ee40`/eaf0 | I |
| `0x700062eaf0` | resizes hash array from `+0xc` count via `f_700062bfb0` | I |
| `0x700062eba0` | table insert: resizes via `f_7000633400` and raises "`table overflow`" when the hash part cannot grow | C |
| `0x700062eca0` | array growth: compares `x2`-1 with `+0xc`, tails `f_700062eeb0` | I |
| `0x700062ed70` | table store front-end: checks the key against the nil sentinel (`+0x760`) and tails the real store... | C |
| `0x700062ede0` | computes mask 1<<(`+0xb`), tails `f_700062e820` | I |
| `0x700062ee00` | creates `0x38`-byte table type 5, zeroes fields | I |
| `0x700062ee40` | grows array part: reads `+0x20`/`+0xb`/`+0x18`, `f_700062bfb0` | I |
| `0x700062eeb0` | raw table store: hashes the key and raises "`table index is nil`" / "`table index is NaN`" for in... | C |
| `0x700062f320` | metamethod slot: tag&`0x3f`, index `x8`*`0x20`, uses frexp | C |
| `0x700062f4c0` | index2value then returns array slot `x1`-1 | I |
| `0x700062f530` | computes key mask from `+0xb`, clears bits in `+0xc` | I |
| `0x700062f590` | tests key tag 4, calls `f_700062f320`/`f_7000630800` | I |
| `0x700062f690` | tag&`0x3f` range check then `f_700062fc10`/`f_700062f320` | I |
| `0x700062f8a0` | walks array part from `+0xc`/`+0x10` looking for value | I |
| `0x700062fb30` | numeric conversion via `f_7000633800`, tag `0x13` path | C |
| `0x700062fc10` | string/number conversion: tag 3 path, `f_7000633800` | C |
| `0x700062fdc0` | gettable: walks the "__index" metamethod chain (limit `0x7d0`) and raises "... | C |
| `0x700062ff10` | settable: walks the `"__newindex"` metamethod chain (limit `0x7d0`) and raises the chain-too-long err... | C |
| `0x7000630130` | string less-than: strcoll/strlen, `f_700062e5c0` fallback | C |
| `0x7000630480` | string less-equal: strcoll/strlen, `f_700062e5c0` fallback | C |
| `0x7000630800` | value equality: compares the type tags (& `0x3f`) then the payloads, consulting `__eq` via `f_700062b620` | I |
| `0x7000630ab0` | string concatenation buffer: memcpy's the pieces, formats numbers with `f_7000633b80`, raises "... | C |
| `0x7000630db0` | length operator: switches on the value type (& `0x3f` cases 4 and `0x14`) and hands errors to f_70006... | C |
| `0x7000630ec0` | integer divide: raises "`attempt to divide by zero`" and otherwise returns sdiv64(`x1`, `x2`) | C |
| `0x7000630f10` | integer modulo: raises "`attempt to perform 'n%%0'`" when the divisor is zero, otherwise returns... | C |
| `0x7000630f60` | shifts `x0` by `x1` with negative-direction handling | I |
| `0x7000630f90` | concatenation: reads `+0x20`/`+0x28`, `f_7000630ab0` length guard | C |
| `0x7000631130` | the Lua VM interpreter: executes bytecode, including the numeric-for errors "... | C |
| `0x7000633360` | classifies byte value against 8 and `0x80` bounds | I |
| `0x70006333e0` | rounds `x0` up to a multiple of 8 | I |
| `0x7000633400` | indexes byte table at `+0x770` by `x0`-1 | I |
| `0x7000633450` | arithmetic dispatch on tag 0xd using pow and fmod | C |
| `0x7000633720` | integer arithmetic dispatcher: switches on opcode 0..0xd, delegating divide and modulo to f_70006... | I |
| `0x70006337d0` | digit value: indexes the `+0x870` character-class table and returns c`-0x30`, or c`-0x57` for hex letters | I |
| `0x7000633800` | number lexer: scans the literal with the "`.xXnN`" digit set, calls strtod and fixes the locale d... | C |
| `0x7000633b00` | UTF-8 encoder: writes the multi-byte sequence for a code point into `x0` and returns the byte count... | I |
| `0x7000633b80` | number-to-string: snprintf's the literal, trims it with strspn("`-0123456789`") and fixes the loc... | C |
| `0x7000633c60` | luaO_pushvfstring-style formatter: handles `%s`/`%d` and "`(null)`" and rejects an invalid option for... | C |
| `0x70006340d0` | spills four args then calls `f_7000633c60` (Lua) | C |
| `0x7000634140` | chunk source-name builder: prefixes the chunk's first line with the `"[string"` source marker for t... | C |
| `0x70006342b0` | restores frame `+0x28` from flag `+0x42`, sets `+0xc8` | I |
| `0x70006342f0` | getter: returns the pointer at `x0+0xa8` | I |
| `0x7000634300` | getter: returns the 32-bit field at `x0+0xc8` | I |
| `0x7000634310` | getter: returns the 32-bit field at `x0+0xbc` | I |
| `0x7000634320` | error raise: builds message, compares `+0x20` with self | I |
| `0x7000634380` | debug name lookup: fills "`(*temporary)`" / "`(*vararg)`" for stack slots that carry no debug inf... | C |
| `0x7000634550` | second slot-name variant (122 lines): returns "`(*temporary)`" or "`(*vararg)`" for unnamed stack... | C |
| `0x70006346f0` | function-name resolution for tracebacks: derives "`main`", "`metamethod`", "`for iterator`" or "... | C |
| `0x7000634ba0` | type-error builder: composes "`attempt to %s a %s value%s`" with the value's `"__name"` and the det... | C |
| `0x7000634bf0` | variadic error raiser: spills `x2`..`x7` and d0..d7, formats the text with `f_70006340d0`, then calls f... | I |
| `0x7000634d10` | describes where an erroring value lives (`upvalue`, constant, field, global) and builds the "... | C |
| `0x7000634e50` | concatenation type error: picks the non-string operand of the failed concat and reports it with t... | C |
| `0x7000634e80` | converts tag 3 value and calls `f_7000634ba0` | C |
| `0x7000634ef0` | reports that a number has no integer representation, naming the offending operand through f_70006... | C |
| `0x7000634f60` | order-comparison error: compares both type names with strcmp and formats "... | C |
| `0x7000634fd0` | formats an error prefix: builds the chunk id through `f_7000634140` at length `0x3c`, then formats vi... | I |
| `0x7000635040` | computes error site from `+0xb0` and call stack | I |
| `0x70006350a0` | traceback builder: reads `+0xc0`/`+0xc8`, calls `f_700062a240` | I |
| `0x7000635220` | names where a value comes from by decoding the bytecode: `local`, `upvalue`, `constant`, `field`,... | C |
| `0x70006355b0` | allocates upvalue object, type `0x26`, sets `+0xa` | I |
| `0x70006355f0` | allocates stack object with memset, type 6 | C |
| `0x7000635650` | returns early unless `+0xa` set, else frees via `f_700062bfb0` | I |
| `0x70006356d0` | checks `+0x40` list head against `x20`, calls `f_700062bfb0` | I |
| `0x7000635790` | walks call frames from `+0x40`, frees via `f_700062bfb0`/c210 | I |
| `0x7000635820` | allocates a `0x78`-byte Proto (gc type 9) and clears its fields from `+0xa` through `+0x68` | I |
| `0x7000635860` | frees object data at `+0x38` sized from `+0x18` | I |
| `0x7000635920` | returns savedpc from frame `+0x50` when `+0x24` set | I |
| `0x7000635980` | moves a TValue pair between stack regions | I |
| `0x70006359b0` | allocates `0x48`-byte object, sets tag `+0xa` | I |
| `0x7000635a00` | detaches `+0x18` pointer and frees it | I |
| `0x7000635a70` | detaches pointer `+0x18` from object at `+0x20` | I |
| `0x7000635af0` | checks `+0x18` refcount, calls `f_700062cd80`/bfb0/5bf0 | I |
| `0x7000635bf0` | allocates `0x280`-byte state, links at `+0x8` | I |
| `0x7000635db0` | calls `f_7000635790` then frees `+0x38` via `f_700062bfb0` | I |
| `0x7000635e60` | seeds from time(), locks via `f_700062b670`, `f_7000629e60` | C |
| `0x7000635fd0` | state init: calls `f_7000635bf0`, ee00, e820, eca0, e050 | I |
| `0x70006360b0` | calls `f_7000635790`/c3d0, tails `f_70006340d0` | I |
| `0x7000636180` | registers Lua's reserved words and stores each token id in the TString extra byte at `+0xa` | C |
| `0x7000636530` | turns a token id into display text: character form for raw chars, quoted reserved word otherwise | C |
| `0x7000636580` | reads `+0x10` and tails `f_7000636590` (lexical element too long) | C |
| `0x7000636590` | raises a lexer or parser error: builds the chunk id and line, appends the near-token suffix, then... | C |
| `0x70006366d0` | creates token object, stores pointer at `+0x10` | I |
| `0x7000636780` | initialises a small parser record at `x1`: tag `0x121` at `+0x20`, 1/1 at `+0x4`/`+0x8`, `x4` at `+0x0`, zero a... | I |
| `0x7000636800` | token/parser step, 1972 hidden ops, calls `f_7000636860` | H |
| `0x7000636860` | the lexer's main dispatch (llex): scans one token - `string`, long bracket, `comment`, numeral, s... | C |
| `0x7000638530` | calls `f_7000636860` with `x0+0x28`, stores `+0x20` | I |
| `0x7000638560` | appends one byte to the lexer buffer, growing it, and errors "`lexical element too long`" at the... | C |
| `0x7000638600` | counts a newline in the lexer, consuming it, and errors "`chunk has too many lines`" at `MAX_INT` | C |
| `0x70006386f0` | scans a lexer element into ls->buff with a buffer-size check and finishes through `f_70006388a0` | I |
| `0x70006388a0` | returns 1 and advances the input when the current character equals `x1`, else 0 (check_next1) | I |
| `0x7000638920` | reads a numeral into the lexer buffer and converts it, raising "`malformed number`" when the conv... | C |
| `0x7000638cf0` | reads the digits of a hexadecimal escape, raising "`hexadecimal digit expected`" on a non-hex cha... | C |
| `0x7000638e90` | returns 1 and advances when the current char is in a two-character set (Ee or Pp), strchr inlined | I |
| `0x7000638fa0` | refills the lexer input by calling the reader callback at `x19+0x10` and returns the next byte or EOZ | I |
| `0x7000639000` | 16-byte field initialiser: writes `x0`/`x3` into `+0x18`, `x2` into `+0x8` and zero into `+0x0` of the object... | I |
| `0x7000639010` | copies text block with memcpy | C |
| `0x70006390c0` | loads a precompiled chunk: checks signature and header, then rebuilds the Proto; reports version... | C |
| `0x70006393f0` | reads one function prototype from the dumped chunk: code, constants, upvalues and nested protos | C |
| `0x7000639a30` | raises a chunk-load error: "`%s: %s precompiled chunk`" then throws with code 3 | C |
| `0x7000639a70` | reads a length-prefixed string from the chunk, handling the `0xff` size form and reporting "... | C |
| `0x7000639b60` | parses function body: `f_70006355f0`, a190, ee00, 5820 | I |
| `0x7000639d70` | checks an upvalue count against the limit ("`upvalues`") and copies the upvalue descriptors into... | C |
| `0x7000639ea0` | parses statement list, 2105 hidden ops, `f_700063d5d0`/b320 | H |
| `0x700063a000` | builds the "`too many %s (limit is %d) in %s`" message, naming "`main function`" or "... | C |
| `0x700063a080` | the parser's statement dispatcher: parses one statement and emits its code, creating the... | C |
| `0x700063b180` | parses a `break` or goto statement, resolving its label and rejecting a jump into a local's scope | C |
| `0x700063b320` | closes pending goto/`break` entries from the list at `x0+0x10`: scope check, jump patch, label-goto... | C |
| `0x700063b660` | parses a primary expression: a parenthesised expr, a name, or '...' inside a vararg function | C |
| `0x700063ba70` | checks the token that closes a construct and raises the expected-token error naming the opener's... | C |
| `0x700063bd40` | reads a name (or '...') and creates the local, upvalue or global variable expression, counting "... | C |
| `0x700063c170` | parses a simple or sub-expression and reports "`unexpected symbol`" for a token that cannot start... | C |
| `0x700063c3c0` | parses expression: `f_7000636800`/daf0/e490/e4b0/d440 | I |
| `0x700063c500` | declares the pending `local variables`: copies name and line entries into the proto and enforces... | C |
| `0x700063c660` | looks up instruction: `+0x34` index into `+0x50` table | I |
| `0x700063c690` | parses expression statement: `f_700063e470`/6800/daf0/edc0 | I |
| `0x700063c730` | parses a call's argument list; errors "`function arguments expected`" when the token cannot start... | C |
| `0x700063c930` | checks token `0x124` then `f_7000636800`/ca00/daf0/edc0 | I |
| `0x700063ca00` | closes upvalue list via `f_7000639d70` (upvalues) | C |
| `0x700063cb70` | parses call arguments: `f_700063b660`/6800/df50 | I |
| `0x700063cbf0` | reports a goto whose label is not visible ("`no visible label '%s' for <goto> at line %d`") or si... | C |
| `0x700063cc50` | reports a goto that jumps into the scope of a local and clips the pending label entries | C |
| `0x700063cd50` | resets token index `+0x10`, calls `f_7000636580`/cd60 | I |
| `0x700063cd60` | raises the expected-token syntax error: formats the token text and then the expected-token message | I |
| `0x700063cda0` | parses block, tracks labels via `f_700063a080`/b320 | I |
| `0x700063d080` | parses assignment/expression: `f_700063dce0`/daa0/df50/d3a0 | I |
| `0x700063d150` | parser entry for a nested statement or expression; reports "`syntax error`" and the "`C levels`"... | C |
| `0x700063d3a0` | builds instruction word (`x1`<<6)/`0x800000` and tail-calls emitter `f_700063d8e0` | I |
| `0x700063d440` | packs four fields into one instruction word and tail-calls the code emitter | I |
| `0x700063d450` | checks a nesting counter against its limit and raises "`control structure too long`" | C |
| `0x700063d4f0` | records the patch target at `+0x28`, emits the instruction and errors "`control structure too long`... | C |
| `0x700063d5c0` | packs three fields into an instruction word and tail-calls the code emitter | I |
| `0x700063d5d0` | builds a vararg-style instruction (bits from ROR32(`x2`,9) and the constant `0x26`) and tail-calls th... | I |
| `0x700063d5f0` | copies line number `+0x20` into `+0x24`, tail-calls `f_700063d880` | I |
| `0x700063d600` | stores the current label target at `+0x24` and checks the nesting counters, erroring "... | C |
| `0x700063d6a0` | sets a label's target (`x2`) at `+0x24` and patches it through `f_700063d760` | C |
| `0x700063d760` | patches a jump list into the code buffer, masking instruction bits and erroring "... | C |
| `0x700063d880` | packs jump instruction (`x2`<<6)`+0x40` and stores it at `+0x20` | I |
| `0x700063d8e0` | appends one instruction to the proto's code array, growing it up to the "`opcodes`" limit | C |
| `0x700063d9e0` | checks constant index against `0x40000`, emits (`x1`<<6) operand | I |
| `0x700063da60` | checks that `x1` more registers fit under the proto's maxstacksize, else "... | C |
| `0x700063daa0` | register-limit check helper: compares freereg+`x1` with maxstacksize and reports the too-many-regis... | C |
| `0x700063daf0` | sets tag bit `0x40` on an expression copy, calls `f_700063db30` | I |
| `0x700063db30` | appends a constant to the proto's constant array, growing it up to the "`constants`" limit, and r... | C |
| `0x700063dca0` | fills expression descriptor (kind 2, `0x13`) and calls `f_700063db30` | I |
| `0x700063dce0` | emits a comparison or arithmetic instruction with the operand packed at bits 14 and up, plus the... | C |
| `0x700063dda0` | maps token kind 0xe/0xd to 0xc and stores sub-opcode 7 | I |
| `0x700063de10` | switches on expression kind (`x8`-8 <= 6) and emits opcodes | I |
| `0x700063df50` | discharges an expression operand into a register and appends the operator instruction via f_70006... | C |
| `0x700063dff0` | emits a binary or unary operation and rewrites the following jump targets, capping at `0x7fff` | C |
| `0x700063e360` | generates code for a comparison or arithmetic expression: checks the operand kind, loads both ope... | C |
| `0x700063e470` | compares token kind 9 and `+0x10` fields, then tails `f_700063e360` | I |
| `0x700063e490` | compares `+0x10` fields and tails `f_700063de10` or `f_700063e360` | I |
| `0x700063e4b0` | calls `f_700063de10` when `+0x10` matches, returns flag `0x100` | I |
| `0x700063e5f0` | switches on token kinds 0xa/0x9 calling `f_700063dff0` and `f_700063e4b0` | I |
| `0x700063e710` | emits the code for an expression whose operand carries the `0x100` flag, reusing `f_700063e360` and t... | C |
| `0x700063e820` | emits the test and jump sequence of a comparison expression (kinds 4 to 7) and patches the result... | C |
| `0x700063ea00` | emits the logical-operator test sequence (operand kinds 0x7 and 0xc) and hands the jump list to f... | C |
| `0x700063ec30` | emits the jump and test pair for the 0x1, 0x3 and 0xb expression kinds and patches the resulting... | C |
| `0x700063edc0` | copies byte `+0x8` to `+0xa`, calls `f_700063e4b0`, writes `+0x8` | I |
| `0x700063ee10` | discharges an expression of kind 2 or 3 into a register through `f_700063f1a0` and the code emitter | C |
| `0x700063f1a0` | compares descriptors at `+0x10` then calls `f_700062fc10` and `f_7000633450` | I |
| `0x700063f390` | regulates a call or multi-value expression (kind 0xc) and fixes the free-register count afterwards | C |
| `0x700063f4c0` | the large expression code generator: jumps through a table for kinds up to `0x14` and emits or patc... | I |
| `0x700063fa60` | calls `f_700063e4b0` then stores `x4` at [`x8`-4] | I |
| `0x700063fb90` | stores `x1` into the 32-bit array at `[x0]+0x48` index `+0x20` | I |
| `0x700063fbb0` | divides `x2`-1 by 100 (magic `0x51eb851f`), stores byte `+0x3c` | I |
| `0x700063fc60` | packs B operand (`x11`<<23) into the code array [`x8`+(`x9`<<2)] | I |
| `0x700063fe50` | loads a record based at `+0x24` and calls `f_7000640050` | I |

</details>
<details>
<summary><code>0x7000640000</code> to <code>0x700067ffff</code> · 700 functions</summary>

| Address | Role | Tag |
|---|---|---|
| `0x7000640050` | iterates records while `[x2+0x18]` is set, calling `f_70006405b0` | I |
| `0x70006405b0` | returns 1 when `LD8[x0+0x8]` equals 4, else 0 | I |
| `0x70006406f0` | opens the standard libraries by registering the `package`, `coroutine`, `table`, `string`, `math`... | C |
| `0x7000640870` | Lua's base library opener: creates the global table and registers the base functions plus... | C |
| `0x7000640900` | implements assert(): returns all arguments when the first is true, otherwise raises "... | C |
| `0x7000640980` | implements collectgarbage(opt): parses the option (`collect`, count, ...) and reports the collect... | C |
| `0x7000640a80` | checks arg 1 via `f_7000624870`, fileresult `f_7000625120`, returns count-1 | I |
| `0x7000640b10` | checks integer arg 2 via `f_7000624c10`, returns 1 | I |
| `0x7000640b90` | implements getmetatable(): returns the `__metatable` field of the value's metatable, or the metat... | C |
| `0x7000640c00` | checks arg 1, calls `f_70006279e0` and `f_70006277b0`, returns 3 | I |
| `0x7000640c60` | arg checks then `f_7000624870` and the error helper `f_7000625120` | I |
| `0x7000640d60` | implements load(): compiles a chunk from a string or reader function and pushes the resulting fun... | C |
| `0x7000640ee0` | checks args 1-2 and returns 3 values via `f_7000626410` | I |
| `0x7000640f50` | implements pairs(): honours a `__pairs` metamethod, else returns next, the table and nil | C |
| `0x7000640ff0` | checks arg 1 then pushes through `f_7000627ac0` and `f_7000628f00` | I |
| `0x7000641090` | implements print(): converts each argument with `tostring`, joins with tabs and writes the line w... | C |
| `0x7000641230` | checks args 1 and 2, pushes via `f_7000627ac0`, returns 1 | I |
| `0x7000641280` | implements rawget(): requires a table first argument and returns the raw value stored at the key | C |
| `0x70006412e0` | `f_70006249b0`(1,5) with arg 2 check, then `f_7000628000` | I |
| `0x7000641330` | `f_70006249b0`(1,5) then pushes via `f_70006288a0` | I |
| `0x7000641390` | implements rawset(): converts key and value and stores them in the table, with an index-range check | C |
| `0x7000641470` | implements setmetatable(): refuses a protected metatable with "... | C |
| `0x7000641520` | implements tonumber(): converts a string in the requested base, reporting "`base out of range`" f... | C |
| `0x7000641720` | converts arg 1 to a string with luaL_tolstring (`f_70006257d0`) | C |
| `0x7000641760` | implements select(): validates the index or value list ("`value expected`") and returns the reque... | C |
| `0x70006417c0` | reads arg count then `f_70006249b0`(2,6), returns count-2 | I |
| `0x7000641880` | returns `f_70006263f0`() minus 1 | I |
| `0x70006418a0` | checks integer arg 2, pushes `x0`+1 via `f_70006277b0`, returns 0 | I |
| `0x7000641900` | implements the load reader loop: requires the reader to return a string, guarding nested-function... | C |
| `0x70006419e0` | branches on arg count vs 2, pushes via `f_7000627ac0`, returns 1 | I |
| `0x7000641a40` | builds the package library: `searchers` table, `LUA_PATH`, `__gc` and the `_5_3` entries | C |
| `0x7000641d50` | gets object length via luaL_len (`f_7000625760`), compares with 1 | C |
| `0x7000641dd0` | implements package.loadlib's front end: reads the module state (`init` or `absent`) and forwards... | C |
| `0x7000641e70` | wraps `f_7000642030` after a `f_7000624940` argument-range check | I |
| `0x7000641f50` | returns the "dynamic libraries not enabled" error for any loadlib request, since the game ships n... | C |
| `0x7000642030` | builds a package path string with strlen, strchr and `f_7000627240` | C |
| `0x70006421f0` | implements the package `_PRELOAD` accessor: reads the preload table and pushes the named entry | C |
| `0x7000642270` | implements the package.`path` accessor: validates "`'package.%s' must be a string`" and stores th... | C |
| `0x70006423c0` | implements the package.`cpath` accessor: validates "`'package.%s' must be a string`" and loads th... | C |
| `0x7000642510` | implements package.loadlib's path splitting: scans for '.', validates the `cpath` string and repo... | C |
| `0x70006426d0` | builds the `luaopen_%s` symbol name for a module (hyphens replaced) and returns the searcher func... | C |
| `0x70006427a0` | implements require(): walks package.`searchers`, reports "`module '%s' not found:%s`" and caches... | C |
| `0x7000642a10` | validates Lua 5.4 core via luaL_checkversion_(127.0, `0x88`) | C |
| `0x7000642a70` | `f_70006249b0`(1,6) then `f_7000635af0`, returns 1 | I |
| `0x7000642ad0` | implements coroutine.resume(): requires a thread ("`thread expected`") and forwards the arguments... | C |
| `0x7000642b80` | converts via `f_7000627b10` then pushes with `f_7000627ac0` | I |
| `0x7000642bb0` | implements coroutine.status(): maps the thread state to `suspended`, `running`, `normal` or `dead` | C |
| `0x7000642c90` | `f_70006249b0`(1,6), `f_7000635af0` and `f_70006279e0`, returns 1 | I |
| `0x7000642d00` | coroutine.yield: tails lua_yield (`f_700062b1d0`) with arg count | C |
| `0x7000642d30` | calls `f_700062b1c0` then pushes its result with `f_7000627ac0` | I |
| `0x7000642d60` | the coroutine resume core: moves arguments between threads and rejects dead or non-suspended coro... | C |
| `0x7000642e80` | coroutine.resume: pushes key `0xffff0000b9d7` and tails `f_70006293c0` | I |
| `0x7000642f20` | version-checked wrapper that tails `f_7000624030` | I |
| `0x7000642f80` | implements table.concat(): joins the array part and reports a bad element by index and type | C |
| `0x7000643130` | implements table.insert(): shifts elements up and checks the position and argument count | C |
| `0x7000643240` | wrapper over `f_7000628720` and `f_7000628680` after `f_70006263f0` | I |
| `0x70006432e0` | implements table.unpack(): returns elements i to j and errors "`too many results to unpack`" past... | C |
| `0x70006433f0` | implements table.remove(): removes the element at pos, shifting the tail down, with bounds checks | C |
| `0x70006434e0` | implements table.move(): copies n elements with wrap-around and size checks on both ranges | C |
| `0x7000643770` | implements table.sort's front end: validates the table ("`array too big`") and starts the quicksort | C |
| `0x7000643820` | table-argument check for the table library: requires a table or honours `__index`, `__newindex` a... | C |
| `0x7000643940` | the sort loop: compares elements with the order function and errors "... | C |
| `0x7000643e60` | sort comparator helper: `f_7000627180` after `f_7000626820` type check | I |
| `0x7000643f20` | registers the io library: creates the `FILE*` metatable and the `stdin` and `stdout` default file... | C |
| `0x7000644110` | implements io.close(): dispatches to the handle's close method and errors "... | C |
| `0x70006441b0` | implements io.flush(): flushes the default `output` file and reports "`standard %s file is closed`" | C |
| `0x7000644230` | implements io.input(): returns the current input file held in the io state's `_IO_input` slot | C |
| `0x7000644260` | implements io.open(): calls fopen and reports "`cannot open file '%s' (%s)`" with the errno text | C |
| `0x7000644450` | validates an fopen mode string ("`invalid mode`") and opens the file for the io library | C |
| `0x7000644580` | implements io.output(): returns the current output file held in the io state's `_IO_output` slot | C |
| `0x70006445b0` | implements io.popen(): always fails with "`'popen' not supported`" and returns nil plus a message | C |
| `0x7000644650` | implements io.read(): reads from the default `input` file through the read engine | C |
| `0x70006446e0` | checks that the value is an open `file` handle (`+0x8` non-zero) and returns it, else reports "... | C |
| `0x7000644770` | implements io.write(): writes the arguments to the default `output` file through the format and w... | C |
| `0x7000644800` | method helper: fetches the file from the argument, fails on a closed one, then tail-dispatches th... | C |
| `0x7000644870` | opens a file for the io library: parses name and mode, calls fopen and boxes the handle in a... | C |
| `0x70006449a0` | implements file:close(): fcloses the handle and returns the success flag plus a message | C |
| `0x70006449f0` | implements io.lines(): iterates one file's lines, reporting "`file is already closed`" when the h... | C |
| `0x7000644b90` | the read engine: walks the format string and collects the requested values, rejecting an "... | C |
| `0x70006450f0` | scans a decimal number with getc into a size-checked buffer | C |
| `0x7000645230` | scans a hex numeral with isxdigit and getc | C |
| `0x7000645330` | exit path helper: fetches the file argument and tail-calls the exit routine `f_7000624370` | C |
| `0x7000645370` | the write engine: formats each value ("`%.14g`" for numbers) and fprintf's it to the file | C |
| `0x70006454c0` | implements file:flush(): fflush's the handle and returns the closed-file error when it is null | C |
| `0x7000645520` | implements the file read iteration: checks the handle and argument count, then reads the next chunk | C |
| `0x70006455f0` | implements file:read(): validates the handle and forwards to the read engine with two arguments | C |
| `0x7000645660` | implements file:seek(): maps the set, cur or end option and calls fseek, returning the new position | C |
| `0x7000645740` | implements file:setvbuf(): parses the mode option and the size, then calls setvbuf | C |
| `0x70006457f0` | implements file:write(): checks the handle and tail-calls the write engine with two arguments | C |
| `0x7000645860` | file read helper: validates the handle and reports when the file's `+0x0` pointer is empty | C |
| `0x70006458d0` | implements the file tostring metamethod: prints "`file (%p)`" or "`file (closed)`" from the handle | C |
| `0x7000645940` | refuses to close a standard file: reports "`cannot close standard file`" and clears the handle | C |
| `0x70006459a0` | opens the string library: builds its table and installs it behind "`__index`" so methods work on... | C |
| `0x7000645a70` | implements string.sub(): converts the range indices and slices, reporting "`string slice too long`" | C |
| `0x7000645ba0` | implements string.rep(): repeats a string n times, reporting "`value out of range`" for a bad count | C |
| `0x7000645c90` | implements string.dump(): serialises a Lua function, refusing a C function with "... | C |
| `0x7000645d50` | one-line wrapper that calls the pattern preparation core `f_7000647e60` with 1 | I |
| `0x7000645d60` | implements string.format(): scans the format string and applies flags, width and precision, rejec... | C |
| `0x70006464a0` | checks args at frame `+0x18` then calls `f_7000629650` | I |
| `0x7000646550` | implements string.gsub(): applies the replacement string, table or function, rejecting an invalid... | C |
| `0x7000646a60` | checks arg 1 at `+0x18` and pushes it with `f_70006277b0` | I |
| `0x7000646aa0` | lowercases a string through tolower and `f_7000625010` | C |
| `0x7000646b40` | one-line wrapper that calls the pattern preparation core `f_7000647e60` with 0 | I |
| `0x7000646b50` | checks and builds the gsub result string, reporting "`resulting string too large`" past the limit | C |
| `0x7000646cb0` | copies arg 1 into the buffer at `+0x18` via `f_7000625100` | I |
| `0x7000646d40` | checks two integers with `f_7000624b60` and `f_7000624c10`, pushes result | I |
| `0x7000646e30` | uppercases a string through toupper and `f_7000625010` | C |
| `0x7000646ed0` | implements string.pack(): encodes the format's items with size and alignment checks and overflow... | C |
| `0x7000647870` | validates a pack or unpack format and accumulates the resulting size, rejecting a "... | C |
| `0x7000647980` | implements string.unpack(): decodes items from the data string, reporting "`data string too short`" | C |
| `0x7000647e40` | calls `f_7000624ec0` and returns 0 | I |
| `0x7000647e60` | prepares the pattern matcher for find, gmatch and match: records the special-character mask and e... | C |
| `0x7000648180` | the pattern matcher core: matches classes, %b blocks and captures, reporting the malformed-patter... | C |
| `0x7000648cc0` | classifies a pattern char with tolower, isalnum, ispunct, iscntrl | C |
| `0x7000648dd0` | returns one capture's extent, reporting "`unfinished capture`" or an invalid capture index | C |
| `0x7000648ea0` | pushes a match capture as a Lua value (substring or position), reporting an invalid capture index | C |
| `0x70006490a0` | parses one pack or unpack format option's size and alignment, rejecting an invalid option after 'X' | C |
| `0x70006491a0` | reads the optional size suffix of a pack option and validates it against the option's limits | C |
| `0x7000649650` | decodes one integer or float of the given width from the data, rejecting a value that does not fit | C |
| `0x70006497e0` | registers the math library: creates its table and sets `huge`, `maxinteger` and `mininteger` | C |
| `0x70006498d0` | checks arg 1 through `f_7000627090` and pushes with `f_70006277b0` | I |
| `0x7000649950` | math.acos: acos(arg 1) pushed by `f_7000627790` | C |
| `0x7000649990` | math.asin: asin(arg 1) pushed by `f_7000627790` | C |
| `0x70006499d0` | math.atan: atan2(arg1, arg2 defaulting to 1.0) | C |
| `0x7000649a30` | integer fast path (`f_7000626a10`) else pushes number, returns 1 | I |
| `0x7000649ad0` | math.cos: cos(arg 1) pushed by `f_7000627790` | C |
| `0x7000649b10` | math.deg: multiplies arg 1 by 57.29577951308232 (180/pi) | C |
| `0x7000649b60` | math.exp: exp(arg 1) pushed by `f_7000627790` | C |
| `0x7000649ba0` | integer fast path via `f_7000627090` at `+0x1c`, else pushes float | I |
| `0x7000649c10` | integer fast path (`f_7000626a10`) then numeric push via `f_7000627790` | I |
| `0x7000649cb0` | implements math.fmod(): computes the remainder and reports "`zero`" for a `zero` divisor | C |
| `0x7000649db0` | math.fmod: checks two integers and pushes the remainder | I |
| `0x7000649e00` | `math.log`: chooses log2, log or log10 from the base argument | C |
| `0x7000649ec0` | implements math.min: folds the argument list keeping the smaller value, "`value expected`" when i... | C |
| `0x7000649f70` | implements math.max: folds the argument list keeping the larger value, "`value expected`" when it... | C |
| `0x700064a020` | returns two numeric results after integer test (`f_7000626a10`) | I |
| `0x700064a0e0` | math.rad: multiplies arg 1 by 0.017453292519943295 (pi/180) | C |
| `0x700064a130` | implements math.random(): scales rand() into the requested interval, rejecting an empty or too la... | C |
| `0x700064a260` | math.randomseed: converts arg 1 and calls srand then rand | C |
| `0x700064a290` | math.sin: sin(arg 1) pushed by `f_7000627790` | C |
| `0x700064a2d0` | math.sqrt: fp_op_d SQRT on arg 1 then push | C |
| `0x700064a330` | math.tan: tan(arg 1) pushed by `f_7000627790` | C |
| `0x700064a370` | implements math.tointeger(): returns the value as an `integer` when it has one, else nil | C |
| `0x700064a410` | math.cosh: cosh(arg 1) pushed by `f_7000627790` | C |
| `0x700064a450` | math.sinh: sinh(arg 1) pushed by `f_7000627790` | C |
| `0x700064a490` | math.tanh: tanh(arg 1) pushed by `f_7000627790` | C |
| `0x700064a4d0` | pow: computes pow(arg1, arg2) and pushes it | C |
| `0x700064a530` | frexp: returns mantissa and exponent from frexp | C |
| `0x700064a580` | ldexp: ldexp(arg1, checked integer arg2) | C |
| `0x700064a5d0` | log10: computes log10(arg 1) and pushes it | C |
| `0x700064a610` | registers the utf8 library: creates its table with six functions and sets the `charpattern` field | C |
| `0x700064a690` | implements utf8.offset(): walks continuation bytes to find a character boundary, rejecting a mid-... | C |
| `0x700064a890` | implements utf8.codepoint(): decodes codepoints from the string, rejecting an `invalid UTF-8 code` | C |
| `0x700064aa90` | implements utf8.char(): encodes each numeric code point into UTF-8 bytes, "`value out of range`"... | C |
| `0x700064abb0` | validates the start and end positions of a string slice for the utf8 library | C |
| `0x700064ad90` | checks arg 1 then pushes zero via `f_70006279e0` | I |
| `0x700064adf0` | implements the utf8.codes iterator: decodes the next code point and reports "`invalid UTF-8 code`" | C |
| `0x700064af80` | version-checked wrapper computing a double then pushing it | I |
| `0x700064afe0` | the debug shell hook: prints "`lua_debug>`", reads a line with fgets and runs it as "... | C |
| `0x700064b160` | checks tag 7 on arg 1 then calls `f_7000628470` | I |
| `0x700064b1c0` | implements debug.sethook(): validates the thread and the hook mask or name ("`external hook`") an... | C |
| `0x700064b360` | implements debug.getinfo(): fills `source`, `short_src`, `linedefined` and `lastlinedefined` for... | C |
| `0x700064b7a0` | implements debug.getlocal(): resolves the stack level and pushes the local's name and value | C |
| `0x700064b950` | pushes one value via `f_7000626730` and returns 1 | I |
| `0x700064b970` | checks arg 1 then truth-tests via `f_7000628360`, returns 1 | I |
| `0x700064b9c0` | checks integers then calls `f_70006296b0` with a string buffer | I |
| `0x700064ba30` | implements debug.getupvalue(): validates the upvalue index and pushes its name and value | C |
| `0x700064bb60` | implements debug.setupvalue(): stores the new value into the upvalue, rejecting an invalid index | C |
| `0x700064bbe0` | `f_70006249b0`(1,7) then `f_7000628d50`, returns 1 | I |
| `0x700064bc30` | debug-library accessor: validates thread and arguments, looks a name up (`__mode`) and pushes one... | C |
| `0x700064be80` | debug-library function walking the call levels: rejects a `level out of range` and pushes one value | C |
| `0x700064bfd0` | debug.setmetatable front end: accepts only nil or a table as the new metatable | C |
| `0x700064c030` | checks 3 args then `f_7000629800` for the debug name | I |
| `0x700064c0c0` | debug traceback: type check then `f_7000623ba0` 'stack traceback:' | C |
| `0x700064c1a0` | pushes registry key `0xffff0000b9d8` via `f_70006281c0` | I |
| `0x700064c250` | builds the camera-target controller from a JSON config: `bCamTgt` at `+0xc8`, `AutoUpdate` at `+0xcc`... | C |
| `0x700064c410` | zeroes `+0x0`, constructs the `+0x20` sub-object via `f_700064ea60` | I |
| `0x700064c470` | destroys the `+0x20` sub-object then releases the pointer at `+0x18` | I |
| `0x700064c590` | returns the `LookatTool` singleton at `x0+0x7b0`, building it once behind `__cxa_guard_acquire` | C |
| `0x700064c620` | rebinds the object's vptr from the table at `x8+0x740` and destroys the `+0x130` member | I |
| `0x700064c6c0` | when flag `+0xcd` and pointer `+0x8` set, calls `f_70005f6480` and `LookAt` | I |
| `0x700064c760` | updates a `LookAt` controller: honours the enable byte at `+0xcc` and recomputes the target from +0... | C |
| `0x700064c9a0` | applies the node's pending action ("`Execute (Apply Now)`") and rebuilds its child list | C |
| `0x700064d100` | compares two objects and swaps the pointer stored at `+0x0` | I |
| `0x700064d230` | looks up the object at `+0xf48` then calls `f_7000609b70` and `f_700064d100` | I |
| `0x700064d314` | registers four Method_Broadcaster callbacks and builds object at `+0xe0` | C |
| `0x700064d4f0` | allocates a `0x50`-byte `Method_Broadcaster` listener with operator new and registers it | C |
| `0x700064d800` | allocates a `0x30`-byte Method_Update listener and hooks it to the broadcaster | C |
| `0x700064da10` | allocates a `0x30`-byte Method_Attribute listener and hooks it to the broadcaster | C |
| `0x700064dc20` | allocates a `0x30`-byte Method_PostLoadNotify listener and hooks it to the broadcaster | C |
| `0x700064de24` | deleting destructor for the vtable `0x7002185bf8` node: tail-calls free() on the object | C |
| `0x700064de28` | vtable factory allocating a `0x10`-byte object with vptr 0x...bf8 | I |
| `0x700064de4c` | vptr setter: stores `x8+0xbf8` (the vtable address) into the object's `+0x0` | I |
| `0x700064de5c` | empty function, 5 lines: prologue and return only (vtable slot 4 no-op) | I |
| `0x700064de60` | deleting destructor: tail-calls free() on the object (vtable slot 5) | C |
| `0x700064de64` | vtable method: allocates `0xd0` bytes and constructs via `f_700064c410` | I |
| `0x700064ded4` | destructor of the Method_NLjson node: rebinds its vptr and destroys the `+0x40` member | C |
| `0x700064df50` | deleting destructor of the Method_NLjson node: rebinds the vptr then frees the object | C |
| `0x700064dfd8` | invokes the stored callback at `+0x40` through its vtable slot `0x30`, or throws when it is null | I |
| `0x700064e010` | one-line thunk into the Method_NLjson routine `f_70006075a0` | C |
| `0x700064e014` | vtable method allocating a `0x50`-byte object (`f_700054aabc`/a338/a348) | I |
| `0x700064e1d4` | compares objects at `+0x20` and frees on mismatch | I |
| `0x700064e310` | empty function, 5 lines: prologue and return only (`AutoUpdate` vtable slot 0) | I |
| `0x700064e314` | deleting destructor: tail-calls free() on the vtable `0x7002185c78` object | C |
| `0x700064e318` | vtable factory allocating a `0x10`-byte object with vptr 0x...c78 | I |
| `0x700064e33c` | vptr setter: stores `x8+0xc78` (the vtable address) into the object's `+0x0` | I |
| `0x700064e34c` | empty function, 5 lines: prologue and return only (no-op vtable slot) | I |
| `0x700064e350` | deleting destructor: tail-calls free() on the object (vtable slot 5) | C |
| `0x700064e354` | dispatches the `AutoUpdate` node: forwards `x1`/`x2` to `f_700064c250` with (`x2+0x8` == 0) as the flag | C |
| `0x700064e36c` | deleting destructor: releases `+0x10` then tails `f_70006071b0` | I |
| `0x700064e3b0` | virtual-call thunk: adjusts `x0` by the vtable's `+0x20` offset and tail-dispatches the target method | I |
| `0x700064e3cc` | one-line thunk into the Method_Update routine `f_70006071b0` | C |
| `0x700064e3d0` | vtable method allocating a `0x30`-byte object | I |
| `0x700064e480` | deleting destructor: releases `+0x10` then tails `f_70006104f0` | I |
| `0x700064e4c4` | virtual-call thunk: adjusts `x0` by the vtable's `+0x20` offset and tail-dispatches the Attribute method | I |
| `0x700064e4e0` | one-line thunk into the Method_Attribute routine `f_70006104f0` | C |
| `0x700064e4e4` | vtable method allocating a `0x30`-byte object | I |
| `0x700064e594` | deleting destructor: releases `+0x10` then tails `f_7000607510` | I |
| `0x700064e5d8` | virtual-call thunk: adjusts `x0` by the vtable's `+0x20` offset and tail-dispatches the `PostLoadNotif`... | I |
| `0x700064e5f4` | one-line thunk into the Method_PostLoadNotify routine `f_7000607510` | C |
| `0x700064e5f8` | vtable method allocating `0x30` bytes and copying from `x22+0x8` | I |
| `0x700064e6a8` | reports whether the `LookatTool` pointer at `+0x100` is set (returns 0 or 1) | I |
| `0x700064e6b8` | lazily constructs and returns the `LookatTool` singleton at `x0+0x7b0` behind `__cxa_guard_acquire` | C |
| `0x700064e748` | resets and destroys the `LookatTool` singleton, releasing its `+0xa8` member under the guard | C |
| `0x700064e83c` | forwards to the virtual method of the object at `+0x130`, else returns immediately | I |
| `0x700064e870` | copy-assigns the `LookatTool` state: builds a value from `x0+0x100` and releases the old buffers | C |
| `0x700064e9c0` | move-assigns the `LookatTool` state from `x1` into `x0+0x100`, taking over the pointer | C |
| `0x700064ea60` | registers the "`LookatTool`" class label with the Flux class broker behind a one-time guard, then... | C |
| `0x700064ec20` | strcmp lookup that allocates and returns the object at `+0x7d0` | C |
| `0x700064ed30` | vtable slot 217: zeroes the `+0x10`, `+0x20`, `+0x38` and `+0x90` fields of the object at `+0x780`, then di... | I |
| `0x700064ee60` | returns the lazily constructed "`Method_Context`" object at this`+0x7c0` after a guard check | C |
| `0x700064eef0` | returns the lazily constructed "`Method_Manipulator`" object at this`+0x7d0` after a guard check | C |
| `0x700064ef80` | guarded lazy singleton init that tails `f_700064f120` | I |
| `0x700064f034` | guarded lazy init that tails `f_700064f134` | I |
| `0x700064f120` | abort path for a bad_optional_access raised by libc++ built without exceptions; tails a noreturn... | C |
| `0x700064f134` | constructs the `+0x90` object with allocator `f_7000551f78`, tails `f_700064f1e0` | I |
| `0x700064f1e0` | destroys containers owned through `+0x88` and frees their memory | I |
| `0x700064f3e0` | destructor: clears `+0x90` via `f_70006519cc` and frees | I |
| `0x700064f5d8` | deleting destructor: calls `f_700064f3e0` then frees this | I |
| `0x700064f600` | builds a name with strlen and fills the container at `+0x88` | I |
| `0x700064f8f0` | resizes the `+0x88` container through `f_700064fb38` under a guard | I |
| `0x700064fb38` | reallocates a buffer with operator new[] sized from `[x0+0x14]` | I |
| `0x700064fcd8` | loads binding data through `f_700064fb38` and `f_7000650010` | I |
| `0x7000650010` | copies a block with memcpy while growing the `f_7000651b30` vector | C |
| `0x70006503d0` | `FluxBinaryFileV1` serializer: writes the tagged binary format, escaping control characters in strings | C |
| `0x7000650d70` | searches the `+0x90` list, returns entry`+0x10` and entry+8 into `x2` | I |
| `0x7000650dc0` | resets state: zeroes `+0x10` and clears bit 0 of `+0x98` | I |
| `0x70006510d4` | vtable slot 2: clears the pointer at `+0x10`, calls `f_7000650010` and stores that result's low bit i... | I |
| `0x7000651104` | vtable slot 4: clears the pointer at `+0x10` and clears bit 0 of the flag byte at `+0x98` | I |
| `0x7000651118` | vtable slot 3: same reset as slot 4 - clears `+0x10` and masks bit 0 of the `+0x98` flags | I |
| `0x700065112c` | constructor: installs vptr at `+0x0`, zeroes `+0x18` and `+0xe` | I |
| `0x700065118c` | vtable slot 0: sets vptr at `+0x0` then tails `f_70006511a0` | I |
| `0x70006511a0` | destroys the object and frees the pointer at `+0x0` | I |
| `0x700065131c` | deleting destructor: calls `f_700065118c` then frees this | I |
| `0x7000651340` | setter: stores `x1` into the `+0x20` field of the object at `x0` | I |
| `0x7000651348` | copies the object into a new[] buffer via `f_70006511a0` | I |
| `0x70006514b8` | resets `+0x18` and `+0x15` then rebuilds from `+0x8` under a guard | I |
| `0x70006515e8` | when `+0x18` is set, releases the `+0x30` object via `f_70005477d0` | I |
| `0x700065163c` | rebuilds arrays with operator new[] and memcpy, resets `+0x18`/`+0x15` | I |
| `0x70006519ac` | vtable slot 2: clears `+0x18` then tails `f_700065163c` to reinitialise the helper | I |
| `0x70006519b4` | vtable slot 4: clears the pointer at `+0x18` and the byte at `+0x15` | I |
| `0x70006519c0` | vtable slot 3: clears `+0x18` and `+0x15` - the same two stores as slot 4 | I |
| `0x70006519cc` | frees the arrays at `+0x0` and `+0x8` and clears them | I |
| `0x7000651b30` | vector reallocation: operator new, memset, bad_array_new_length guard | C |
| `0x7000651cc8` | aborts through the libc++ "`vector`" length_error path using the message buffer at `x0+0x4c0` | C |
| `0x7000651ce0` | `std::vector` storage grower: allocates with operator new, copies the elements and frees the old bu... | I |
| `0x7000651f2c` | aborts with the libc++ "`vector`" length_error text at `x0+0x4c0`, then tails `f_7000651f40` | C |
| `0x7000651f40` | tests `f_7001825e00` and returns `0x3e8` or a byte flag | I |
| `0x7000651f98` | tests a flag via `f_700185bc80`/`f_7001825e00`, returns `0x3e8` | I |
| `0x7000651fe0` | computes the All-Star vote player ranking, looping over every player in the roster | C |
| `0x7000652354` | zero-fills a `0x4b4`-byte block (tail call to memset with `x2` = `0x4b4`) | I |
| `0x7000652360` | getter: returns the 32-bit element `x1` of the array that begins at `x0+0x4` | I |
| `0x700065236c` | clears structs at `+0x0`, `+0x4b4` and `+0x968`, zeroes `+0x12d0` | C |
| `0x70006523a8` | validates a value <= 3 into *`x2`, returns 1 | I |
| `0x70006523dc` | validates a value <= 3 into *`x2`, returns 1 | I |
| `0x7000652410` | validates a value <= 3 into *`x2`, returns 1 | I |
| `0x7000652444` | validates a value <= 3 into *`x2`, returns 1 | I |
| `0x7000652480` | walks a list calling `f_70017c26c0` and `f_70018443e8` per entry | I |
| `0x70006526ac` | clears *`x1` then tail-calls `f_70017c26c0` | I |
| `0x70006526c0` | setter: stores the low bit of `x1` into the byte at `+0x337` and ignores a null `x0` | I |
| `0x70006526d0` | loops up to `0x21c` entries, clearing each via `f_70017c26c0` | I |
| `0x700065272c` | clears *`x1` then tail-calls `f_70017c2674` | I |
| `0x7000652740` | walks entries via `f_70017c257c` testing their byte flags | I |
| `0x70006529e0` | returns 1 unless the `f_70017c257c` byte is zero | I |
| `0x7000652a00` | returns 1 when (`f_70017c254c`()-1)&`0xff` exceeds 2 | I |
| `0x7000652a28` | returns 1 when (`f_70017c254c`()&`0xfe`) equals 2 | I |
| `0x7000652a4c` | reads flag byte `+0x337` then runs the large rebuild path | I |
| `0x7000652a90` | produces the amateur progression report: formats "`AmateurProgression_%d.txt`" and walks the play... | C |
| `0x7000652e28` | writes one player's block of the amateur progression dump, flagging two-way players | C |
| `0x7000653310` | writes the per-player header and potential lines ("`- %s - Age %d`", "`POT = %d`") into the amate... | C |
| `0x7000653be0` | second per-player section of the amateur dump, branching on the `+0xa2` byte flag | C |
| `0x7000654314` | calls `f_70018c1870` then loads floats 1.6 and 0.4 | I |
| `0x7000654360` | applies one attribute change to a player and logs "`%s - %d -> %d`"; tails the no-attribute error | C |
| `0x70006547b0` | larger variant of the attribute applier: branches on the `+0xa2` byte and logs "`%s - %d -> %d`" | C |
| `0x7000655210` | loops over entries through `f_70017c25ac` and `f_70017c25dc` accessors | I |
| `0x70006552a8` | loops clearing entries with `f_70017c2568` and `f_70017c26c0` | I |
| `0x7000655334` | validates a player position, calls `f_7000655210` and `f_7000655430` | C |
| `0x7000655430` | walks the list hanging off `+0xda8` calling `f_70018263f8` | I |
| `0x7000655670` | sets the attribute at `+0x200` with bounds `0x0a`..`0x63` | C |
| `0x7000655730` | sets the attribute whose encoded id is "`cFFKKA7Ac`" on a player, returning early when `x0` is null | C |
| `0x7000655870` | queries an attribute value using flag `+0xa2` and `f_70006b3cd0` | I |
| `0x7000655990` | reads byte `+0x334` and dispatches to `f_7000655b5c` or `f_7000655ccc` | I |
| `0x7000655af0` | indexes byte tables at `+0xf14` for `x0`<=7, else `+0x210` | I |
| `0x7000655b5c` | loads constants 0xf, 4 and 2 around `f_70018c16b0` | I |
| `0x7000655c5c` | compares two values via `f_70017c2534` and returns min or max | I |
| `0x7000655ccc` | maps the `+0x334` byte (0..7) through the table at `+0xf1c` and passes the chosen entry to `f_70017c2598` | I |
| `0x7000655e50` | builds a large record: memset then `f_7000663230` and `f_7000662f70` | I |
| `0x700065638c` | tests 16-bit field `+0x27c` against `0xc8`, calls `f_7000715b9c` | I |
| `0x7000656490` | returns 1 when `LD16[x0+0x27c]` is at least `0xc8` | I |
| `0x70006564b0` | divides by 100 (magic `0xc28f5c29`) after `f_70018c1360` | I |
| `0x7000656600` | counts up to `0x21c` entries through `f_70017c26c0` | I |
| `0x7000656670` | appends an entry at [`x19`+(`x24`<<2)+4] when index <= 3 | I |
| `0x70006567c0` | large driver of `f_70018c16b0` and `f_70018c1870` attribute updates | I |
| `0x7000657028` | computes a table delta from byte `+0x334` through the `+0xf44` table | I |
| `0x7000657100` | memsets the `0x21c0`-byte table then rebuilds entries via `f_7000652740` | I |
| `0x7000657318` | reads 7-bit field `+0x76`, multiplies by a float, truncates | I |
| `0x70006573bc` | compares float fields at `+0x8` of two objects, returns an ordering | I |
| `0x7000657410` | clears flags at `+0xc20` then calls `f_70006575c0` | I |
| `0x70006575c0` | guards `x0`<=`0x1d` then memsets and rebuilds entries | I |
| `0x7000657800` | loads a record set via `f_700076c360` and `f_70018c1870` | I |
| `0x7000657ad0` | iterates and clears entries via `f_70017c26c0` and `f_70017c257c` | I |
| `0x7000657b9c` | returns 16-bit table value at [`x8`+(`x9`<<1)], default `0xffff` | I |
| `0x7000657be0` | computes an index into the `+0xc40` table for `x1`<=`0x1d` | I |
| `0x7000657c50` | tests a `+0xc40` table value against `0xc8`, returns 0 or 1 | I |
| `0x7000657cc4` | indexes byte tables at `+0xf54` (`x0`<=7) else `+0x20f` | I |
| `0x7000657d30` | resolves a record via `f_7000658704`/`f_7000658730` and `f_7001863a4c` | I |
| `0x7000657ea0` | fetches a record with `f_7000657d30` and clamps negative to 0 | I |
| `0x7000657f88` | like `f_7000657ea0`: fetches with `f_7000657d30` and clamps at 0 | I |
| `0x7000658044` | subtracts the byte at [`+0xca8`] from `f_7000658080`, clamps at 0 | I |
| `0x7000658080` | computes a rating via `f_7001843d4c`, `f_700183bacc`, `f_7001844250` | I |
| `0x7000658174` | wraps `f_70006581cc` and clamps the result at 0 | I |
| `0x70006581cc` | computes a clamped rating using `f_7000657d30` and `f_700065885c` | I |
| `0x70006582e0` | fills a player record: name at `+0x50`, strcmp lookups, `+0x8c` store | I |
| `0x7000658668` | maps a value in 0xf..`0x16` to 2 using `f_7000658730` | I |
| `0x7000658704` | bitmask test on `0x80000000003fffff` shifted by `x0`&63 | I |
| `0x7000658720` | returns 1 when `x0` is in `0x0c`..`0x0e` | I |
| `0x7000658730` | range test returning 0 only for a small range above `0x16` | I |
| `0x7000658768` | bitmask test on a 64-bit pattern shifted by `x0`&63 | I |
| `0x700065878c` | bitmask test: 1 when `x0`>=`0x40` and the high bit is set | I |
| `0x70006587a8` | reads the pointer at `+0x0` and resolves it via `f_70017d2cc8` | I |
| `0x700065885c` | derives a value from `f_700183bb44` and `f_700183bb94` | I |
| `0x7000658994` | computes a score through six `f_700183b`* helpers | I |
| `0x7000658af0` | reads LD16 at `+0x98` and resolves the player via `f_70017d2cc8` | I |
| `0x7000658ba0` | early-outs via `f_70006b3748` then resolves the pointer at `+0x0` | I |
| `0x7000658c4c` | large routine calling `f_70006ba398`, `f_70006ba424` and `f_700185a080` | I |
| `0x70006591b8` | classifies `x0` by three range tests, returning `x9`, `x10` or `x11` | I |
| `0x70006591e4` | empty function, 5 lines: prologue and return only (4 bytes, two callers) | I |
| `0x70006591e8` | null-guarded call to `f_700183aad4` with out-slot, returns 0 | I |
| `0x7000659254` | guarded helper forwarding to `f_700180ef20`, `f_700180f368`, `f_70018450e8` | I |
| `0x70006592fc` | text parse loop writing byte 0xb to `+0x22` via `f_700185be70` | I |
| `0x700065951c` | fills a record from three non-null pointers (`x0`, `x1`, `x3`), ending by storing 0xb into the byte at... | I |
| `0x700065993c` | calls `f_700183e8e0` with 0xb then truncates a float | I |
| `0x70006599b0` | parse loop using `f_700185be70`, multiplies a float then truncates | I |
| `0x7000659d0c` | guarded routine calling `f_7000745e04`(9), `f_7000744e84`, `f_7000744ef0` | I |
| `0x7000659f2c` | large text parser looping via `f_700183aad4` and `f_70006599b0` | I |
| `0x700065a750` | guarded parse step calling `f_700183aad4` and `f_700185be70` | I |
| `0x700065a980` | parses text via `f_70018260f0`, `f_7000745e04` and `f_7001824b74` | I |
| `0x700065af70` | dispatches to `f_70006592fc` and `f_7000659f2c` after setup | I |
| `0x700065b36c` | calls `f_700180eef0` then `f_700180ef50` when a flag is set | I |
| `0x700065b3a0` | large parser calling `f_700065a980` and `f_700065de6c` | I |
| `0x700065bb64` | table lookup on `x1`, returns byte at result`+0x2d` | I |
| `0x700065bddc` | table lookup on `x1` range, returns 16-bit field at `+0x42` | I |
| `0x700065c03c` | null-guarded wrapper calling `f_700183aa1c` then `f_700065bb64` | I |
| `0x700065c088` | null-guarded wrapper calling `f_700183aab0` then `f_700065bddc` | I |
| `0x700065c0e0` | loops a container calling `f_700183aa1c` and `f_700065bb64` | I |
| `0x700065c1f0` | counts entries by looping `f_700183aa1c` over a container | I |
| `0x700065c26c` | builds records via `f_700076d884`, `f_700076d904` and `f_700076d980` | I |
| `0x700065c824` | large record builder calling `f_700076d884`, `f_700076d930` and `f_700183aab0` | I |
| `0x700065d0e0` | copies fields from byte table `+0x52a` into `+0x0` and `+0x54` | I |
| `0x700065d250` | guarded string parse via `f_700183ac6c` and `f_700183e8e0` | I |
| `0x700065d354` | formats a float through `f_700183e8e0` and `f_700183eafc` | I |
| `0x700065d89c` | formats a value via `f_700183e8e0` and `f_700183eafc` | I |
| `0x700065ddf0` | iterates a container counting entries via `f_700183aa1c` | I |
| `0x700065de6c` | passes obj`+0x760` to `f_700181a7e8` then `f_700065dec0` | I |
| `0x700065dec0` | guarded field copy calling `f_700183aa1c` with a stack slot | I |
| `0x700065dfc0` | reads count at obj`+0x798`, loops calling `f_700183aa1c` | I |
| `0x700065e0dc` | builds text in a stack buffer via `f_700065e484`, returns length | I |
| `0x700065e484` | writes 16-bit terminator at `x3` then fills via `f_700183aa1c` | I |
| `0x700065e5c0` | checks flag byte at `+0x990`, tail-calls `f_700183aa1c` with `0x13` | I |
| `0x700065e664` | reads setting `0x13` via `f_7001824b74`, tests it against 1 | I |
| `0x700065e6c8` | calls `f_7001813b04` then `f_700065d354`, returns empty flag | I |
| `0x700065e708` | accumulates 16-bit fields at `+0x4` and `+0x8` into `+0x52` | I |
| `0x700065e9e4` | table lookup on `x0`, returns 32-bit entry from table `+0x583` | I |
| `0x700065eadc` | table lookup on `x0-0x4`, returns 32-bit entry | I |
| `0x700065ebb4` | table lookup on `x0`, returns 32-bit field at `+0x4` | I |
| `0x700065ebd8` | table lookup on `x0-0x18`, returns 32-bit field at `+0xc4` | I |
| `0x700065ec00` | loops calling `f_7001819dc0` and returns its result | I |
| `0x700065ec80` | loops `f_7001819dc0` and returns a comparison flag | I |
| `0x700065ecf0` | iterates calling `f_7001819dc0`, returns accumulated count | I |
| `0x700065ed58` | switches on `x0` and `0xfc`, calls `f_7001825110`, table `+0x578` | I |
| `0x700065efb0` | byte table lookup at `+0xdc8` for `x0` at most 3, compares `0x1e` | I |
| `0x700065eff0` | reads setting 1, then copies via `f_700185c420` and `f_700076bd10` | I |
| `0x700065f120` | calls `f_7001819dc0` then `f_700181a678` with a stack slot | I |
| `0x700065f168` | reads pointer at `+0x970` then calls `f_7001819dc0` | I |
| `0x700065f1b4` | calls `f_7001819dc0` and returns byte at result`+0x10` | I |
| `0x700065f1f4` | reads `+0x970` byte, calls `f_7001819dc0` and `f_700181a678` | I |
| `0x700065f248` | tests mode `0x18`, tail-calls `f_700065f590` with a byte | I |
| `0x700065f2e0` | iterates a container via `f_7000deb60c` and `f_7000deab40` | I |
| `0x700065f590` | reads table at `+0x518`, iterates with `f_7001819dc0` | I |
| `0x700065f868` | calls `f_7000d74ba4` then reads table at `+0xdd0` | I |
| `0x700065f8e0` | loops calling `f_7000d74ba4` and `f_7000d7e58c`, accumulating | I |
| `0x700065f9a0` | compares byte `x1` with `x2`, memcpy copies matching record | C |
| `0x700065fa2c` | clears byte at `+0x518`, tail-calls `f_700065f590` with `+0x578` | I |
| `0x700065fa4c` | broadcasts byte `x0` four times into a 32-bit store | I |
| `0x700065fa68` | stores byte `x1` into table `+0xdc8` when `x0` at most 3 | I |
| `0x700065fa88` | calls `f_7001819d80` then `f_700181a680` on the found entry | I |
| `0x700065fad0` | reads `+0x970` byte, calls `f_7001819d80` and `f_700181a680` | I |
| `0x700065fb30` | range-checks `x0` at most `0x1d` then iterates via `f_7000deb60c` | I |
| `0x700065feb0` | tries `f_7001819d80` lookups, then `f_700065fb30` and `f_700065f2e0` | I |
| `0x700065ffe0` | scans a container via `f_7000deb60c` comparing strings with strcmp | C |
| `0x70006600d0` | writes a "`Franchise_Options`" save row with the `calendar_date` key, numbers formatted by `std::t`... | C |
| `0x7000660498` | table lookup for `x0` at most `0x99`, returns masked 16-bit | I |
| `0x7000660548` | table lookup for `x0` at most `0x99`, returns the entry | I |
| `0x7000660600` | copies a record via `f_70004b4840` and `f_70016aa518` | I |
| `0x700066086c` | returns whether byte at `+0x4a` is within 1..4 | I |
| `0x7000660884` | copies a record then calls six per-field copy helpers | I |
| `0x7000660b10` | looks up obj`+0x998` via `f_700181c8f8`, returns 0 on miss | I |
| `0x7000660b6c` | calls `f_700181c8f8` at obj`+0x998` then `f_700181adb8` | I |
| `0x7000660c54` | lookup at obj`+0x998` via `f_700181c8f8`, default `0xffff` | I |
| `0x7000660ca4` | lookup at obj`+0x998` via `f_700181c8f8`, default `0xffff` | I |
| `0x7000660cf4` | lookup at obj`+0x760` via `f_700181aeec`, default `0xffff` | I |
| `0x7000660d40` | lookup at obj`+0x760` via `f_700181aeec`, default 0 | I |
| `0x7000660d8c` | lookup at obj`+0x760` via `f_700181aeec`, default 0 | I |
| `0x7000660de0` | loops calling `f_700185d334`, accumulating a count | I |
| `0x7000660e58` | copies three 32-bit fields, zeroes `+0x48`, calls `f_70017cdc24` | I |
| `0x7000660f68` | copies 16-bit fields then calls `f_70017cdc24` | I |
| `0x7000661000` | field-by-field struct copy zeroing `+0x44` and `+0x48` | I |
| `0x70006610fc` | copies 16-bit and byte fields from `x1` into `x0` | I |
| `0x7000661180` | copies record fields from `x1` through `+0x1e` into `x0` | I |
| `0x7000661234` | copies record fields from `x1` through `+0x32` into `x0` | I |
| `0x7000661358` | byte-by-byte struct copy from `x1` through `+0x32` | I |
| `0x70006614f4` | copies fields then tail-calls `f_7001858eec` with `0x17` | I |
| `0x700066172c` | copies record then stores `f_7001858ecc` result at `+0x33` | I |
| `0x70006619ac` | copies record fields from `x1` through `+0x1f` into `x0` | I |
| `0x7000661a68` | copies record fields from `x1` through `+0x1f` into `x0` | I |
| `0x7000661b1c` | copies record fields from `x1` through `+0x24` into `x0` | I |
| `0x7000661bf8` | copies fields including 16-bit at `+0x1b` and byte `+0x1d` | I |
| `0x7000661c9c` | large record copy through `+0x167` using `f_7000661358` and `f_700066172c` | I |
| `0x70006624c0` | copies record and fills at `+0x6b` via `f_70017cf478` | I |
| `0x7000662770` | memsets a buffer sized from `x1`, then calls `f_700181ae6c` | C |
| `0x7000662830` | reads pointer at `+0x6c0`, calls `f_700076d18c` and `f_700076d234` | I |
| `0x7000662934` | lookup at obj`+0x760` via `f_700181aeac` with out-slot | I |
| `0x70006629b8` | stores 16-bit `x0` into table `+0x28e` if `x0` at most `0x5e` | I |
| `0x70006629d0` | looks up at `+0x760` then stores 16-bit at `+0x14` | I |
| `0x7000662a64` | combines values via `f_7000711b1c` and `f_700185bc80` | I |
| `0x7000662bac` | initialises output to `0xffff` then fills via `f_7000742c70` | C |
| `0x7000662d4c` | range-checks `x1` in 1..5 then tail-calls `f_7000742c70` | I |
| `0x7000662da0` | sorts records with qsort then rebuilds via `f_7000662a64` | C |
| `0x7000662f70` | memsets then qsorts `0x10`-byte records, calling `f_7000742c70` | C |
| `0x7000663190` | range-checks `x1`, calls `f_70006b9da4` and `f_7000742c70` | I |
| `0x7000663230` | qsorts records then calls `f_700181ac8c` and `f_7000742c70` | C |
| `0x7000663470` | returns `x0` when it equals 5, otherwise 0 | I |
| `0x7000663480` | converts values via `f_7000def834` and `f_7000742f4c` | I |
| `0x7000663620` | memsets and qsorts a table, calling `f_7000742b70` | C |
| `0x700066373c` | reads count at `+0x50` then calls `f_7000663830` | I |
| `0x7000663830` | stores `x0` through pointer at `+0x50`, inserts via `f_7001838b6c` | I |
| `0x7000663a20` | reads list pointer at `+0x68` then calls `f_7000663af0` | I |
| `0x7000663af0` | inserts into list at `+0x68` via `f_700184e4bc` and `f_700185c230` | I |
| `0x7000663cb4` | range-checks entry index and compares 16-bit field at `+0x32` | I |
| `0x7000663d54` | loads pointer at `+0x6e0` into out slot, returns nonzero flag | I |
| `0x7000663d84` | zeroes fields behind pointers at `+0x50`, `+0x68` and `+0x58` | I |
| `0x7000663de0` | iterates list at `+0x90`, calls `f_700185c2a0` and `f_700185bc10` | I |
| `0x7000663ebc` | resets three arrays at `+0x700`, `+0x7a8`, `+0x850` via `f_7000663fd0` | I |
| `0x7000663fd0` | builds record array via `f_70007677fc` and `f_70007679b4` | I |
| `0x7000664a40` | fills a list via `f_700076790c` and formats with `f_700185bc80` | I |
| `0x7000664cd8` | checks two pointers then tail-calls `f_7000664a40` | I |
| `0x7000664df0` | compares 32-bit fields at `+0xc`, else tail-calls `f_7000664a40` | I |
| `0x7000664e3c` | writes `x1` into `x2` when below byte at `+0xa0` | I |
| `0x7000664e70` | writes index `x1` into `x2` when below byte at `+0xa0` | I |
| `0x7000664ea4` | range check at `+0xa0` then tail-calls `f_700185d9b0` | I |
| `0x7000664ee0` | iterates entries calling `f_70006ecd80` over the object | I |
| `0x7000665010` | lookup at obj`+0x760` via `f_700181aeec`, returns 0 if missing | I |
| `0x70006650b0` | writes pointer from table `+0x90` into `x1` when `x0` at most `0x13` | I |
| `0x70006650e4` | writes pointer from table `+0x90` into `x1` when `x0` at most `0x13` | I |
| `0x7000665120` | formats text via `f_700185be70` and `f_700185c9b0` | I |
| `0x70006651f0` | zeroes a `0x18`-stride array at `+0x1380` then memsets `0x1384` | C |
| `0x7000665230` | large loader calling `f_7000665a50` and `f_70018491d0` | I |
| `0x7000665a50` | handler for the table at `+0x760`: zeroes the `+0x1380` counter and branches on the `+0x38` field | I |
| `0x7000665bdc` | switches on `x0` 0/1/2 calling `f_70003ff064` and `f_700040ce50` | I |
| `0x7000665cd4` | resets tables via `f_70006651f0` then calls `f_7000665230` | I |
| `0x7000665d34` | maps `x0` in three ranges to 0, 1 or 2 | I |
| `0x7000665d70` | memsets the table at `+0xe148` then fills it via `f_70017d4034` | C |
| `0x7000665fc0` | initialises `+0x4`, `+0xc`, `+0x14` then tail-calls `f_700183dda0` | I |
| `0x7000666170` | sums 16-bit counters from tables at `+0xfb10` and `+0x12000` | I |
| `0x7000666200` | validates packed word at `+0x8` against `0x5c` and `0xb7c` | I |
| `0x7000666280` | parses an id into a 16-bit slot via `f_7000717a00` | I |
| `0x700066662c` | returns LD32 at `x0+0x90`+`x1`*4 when `x1` at most `0x1d` | I |
| `0x7000666648` | writes table entry `x1` into out slot `x3` when in range | I |
| `0x70006666b0` | returns singleton at `+0x350` or constructs it via `f_70018263f8` | I |
| `0x70006666d8` | checks bytes at `+0x10f`..`+0x121` for zero, returns masked | I |
| `0x70006667dc` | returns address `x8+0x708` in `x2` when `x1` at most `0xc7` | I |
| `0x7000666818` | validates via `f_70006666d8` then tail-calls `f_70007aa010` | I |
| `0x70006669a0` | compares byte at `+0xa2` between two records | I |
| `0x7000666a80` | returns LD32 at `x0+0x128`+`x1`*4 when `x1` at most `0x5c` | I |
| `0x7000666aa0` | qsorts a table at `+0x1c000` via `f_7001824b74` | C |
| `0x7000666c50` | switches on `LD32[x0+0x10]` 1 or 2, calls `f_7000715110` | I |
| `0x7000666d38` | range-checks `x1` at most `0x5c` then calls `f_7001824b74` | I |
| `0x7000666de0` | fills bytes at `+0x108` with `0x01` when `x2` equals `0x1e` | I |
| `0x7000667294` | writes index `x1` into table `+0x128` when `x3` equals `0x1e` | I |
| `0x7000667440` | range-checks `x1` at most `0x5c` and writes table value to `x3` | I |
| `0x70006674f4` | returns LD32 at `x0+0x18`+`x1`*4 when `x1` at most `0x1d` | I |
| `0x7000667510` | returns whether byte at `x0+0x108`+`x1` is nonzero | I |
| `0x7000667540` | scans entries comparing 16-bit ids at `+0x130` | I |
| `0x70006675f4` | selects index `x1`+2 or `x2` and writes result to `x4` | I |
| `0x7000667654` | reads 16-bit table entry at `+0xfb10` for index at most 0xb | I |
| `0x7000667688` | validates index against `0x5c` then tail-calls `f_7000666818` | I |
| `0x7000667728` | forwards to `f_7000666280` and `f_7000666818` | I |
| `0x700066778c` | conditionally repairs via `f_7000666aa0`, then tail-calls `f_7000666c50` | I |
| `0x70006677b8` | compares two records, then calls `f_7001843da0` and `f_700183bb94` | I |
| `0x70006678c0` | compares records then tail-calls `f_7000665d70` on `+0x420` | I |
| `0x70006679d0` | vtable slot 218 thunk: rebases to the sub-object at `+0x420` and tails `f_7000665d70` | I |
| `0x70006679e0` | calls `f_70017cd080` then `f_7000667aac` and `f_700181fa4c` | I |
| `0x7000667aac` | clamps a value to `0xff` while iterating with `f_70017cd108` | I |
| `0x7000667bd0` | calls `f_70017cd0c4` then `f_7000667aac` on the result | I |
| `0x7000667c10` | sums `f_7000667da8`(0) and `f_7000667da8`(1) | I |
| `0x7000667da8` | looks up an element via `f_70017cd0c4` and returns its count | I |
| `0x7000667fb0` | computes a modulo from the singleton at `+0x350` | I |
| `0x7000668000` | calls `f_70017cd080` then `f_7000667aac` and `f_70017cd128` | I |
| `0x7000668090` | compares name strings at `+0x1d8` using strcmp and `f_70018bace8` | C |
| `0x7000668480` | iterates via `f_70017cd108` and `f_70017cd128` | I |
| `0x7000668584` | reads 16-bit id at `+0x1d6` and calls `f_7000715b9c` | I |
| `0x7000668680` | iterates entries via `f_70017cd0c4` comparing ids with `f_7000715b9c` | I |
| `0x7000668a40` | reads id at `+0x1d6`, calls `f_700065272c` and `f_7000715b9c` | I |
| `0x7000668ac0` | range-checks `x1` at most `0x1d` then calls `f_700065272c` | I |
| `0x7000668c40` | compares 32-bit fields at `+0x8`, returns ordering | I |
| `0x7000668c90` | searches entries via `f_70017cd0c4` comparing with `f_70017c25c0` | I |
| `0x7000668ef0` | reads list at `+0xd0`, iterates with `f_70017cd0c4` | I |
| `0x7000669074` | reads id at `+0x1d6` and resolves via `f_70018c1360` and `f_70018c16b0` | I |
| `0x70006692b8` | stores `x2` at `+0x1cc` then resolves via `f_70006526ac` | I |
| `0x70006693e0` | writes the "`FranchiseDraftSummary`" row with `season_year`, `num_drafted` and `unsigned_picks` | C |
| `0x7000669784` | reads id at `+0x1d6` and looks up via `f_700065272c` | I |
| `0x700066983c` | reads id at `+0x1d6`, calls `f_700065272c` and `f_70017c254c` | I |
| `0x7000669890` | reads id at `+0x1d6` then expands a long list via `f_70006526ac` | I |
| `0x700066995c` | writes a franchise big-board row: `franchise_id`, `calendar_date`, `big_board_type`/priority and... | C |
| `0x700066a5c0` | produces the draft-pick injury dump: formats "`DraftPickInjuries_%d.txt`" and walks the roster | C |
| `0x700066abbc` | attribute applier for the draft-injury dump; logs "`%s - %d -> %d`" and errors through `f_700183c0c8` | C |
| `0x700066aef0` | attribute-applier variant that keeps `x1` in a stack slot and bails on a null `x0` | C |
| `0x700066b164` | largest attribute applier: walks the table at `+0x1c4` and calls the ability setters `f_70006b3cd0` a... | C |
| `0x700066bfac` | reads id at `+0x1d6` and returns `f_700065272c` lookup | I |
| `0x700066c000` | loops entries via `f_70017cd0c4` using thresholds 0x5 and 0x9 | I |
| `0x700066c370` | resets `+0x870`, stores `f_70005748ac` result, clears `+0x2b6` | I |
| `0x700066c3a8` | stores `f_70005748ac` result at `+0x878` and clears `+0x2b6` | I |
| `0x700066c3d4` | getter: returns the byte at `x8+0x2b6` | I |
| `0x700066c3e4` | sets byte to 1 at the pointer held in `+0x128` | I |
| `0x700066c3f8` | multiplies float from `+0x118` and truncates to 64-bit | I |
| `0x700066c46c` | calls `f_700181a81c` on obj`+0x998` with a stack buffer | I |
| `0x700066c4f0` | reads mode `0x13` then formats via `f_700185bc80` and `f_7001812590` | I |
| `0x700066c6bc` | tests setting 1 for values `0x1e` to `0x1f` | I |
| `0x700066c6e0` | tests setting 1 for values `0x81` to `0x83` | I |
| `0x700066c704` | compares setting `0x13` to 1 then formats via `f_700076760c` | I |
| `0x700066c794` | reads setting `0x13`, formats via `f_70007679b4`, returns 1 | I |
| `0x700066c834` | parses text via `f_700183ac6c` and compares with `f_700185dcb0` | I |
| `0x700066c9b4` | returns 1 when `LD16[x0+0x130]` is at least `0x28` | I |
| `0x700066c9d0` | returns 1 when `LD16[x0+0x130]` exceeds `0x27` | I |
| `0x700066c9f0` | null-guarded copy of a string via `f_700181a7e8` | I |
| `0x700066cad0` | copies from table `+0xda0` into out via `f_700181a7e8` | I |
| `0x700066cba0` | copies from table `+0xda0` into out via `f_700181a7e8` | I |
| `0x700066cc70` | clears field at `+0x0` then walks list at `+0xda0` | I |
| `0x700066cdf0` | clears field at `+0x0` then walks list at `+0xda0` | I |
| `0x700066cf64` | empty stub, 5 lines: prologue and return only; its single caller is the Exit `FrontEnd` Loop code | I |
| `0x700066cf68` | returns bit 0 of byte at `+0x0` via `f_7001823640` | I |
| `0x700066cfac` | returns low nibble of byte at `+0x0` | I |
| `0x700066d008` | returns bit 0 of byte at `+0x2` | I |
| `0x700066d04c` | returns top two bits of byte at `+0x0` | I |
| `0x700066d090` | returns bits 2-3 of byte at `+0x0` | I |
| `0x700066d0d4` | returns bits 4-5 of byte at `+0x0` | I |
| `0x700066d118` | reads a field through `f_7001823610` then `f_7001823704` | I |
| `0x700066d17c` | returns 15-bit field at bits 17-31 of `+0x0` | I |
| `0x700066d1c4` | returns 16-bit field at `+0x2` | I |
| `0x700066d204` | looks up value with `f_7001823800` into stack slot | I |
| `0x700066d24c` | builds a formatted ordinal string for its caller | H |
| `0x700066d338` | writes a "`CGE_PromptResponse`" game-state row keyed by `franchise_id` and `calendar_date` | C |
| `0x700066d994` | writes the "`CGE_GameInProgress`" row with the same `franchise_id` and `calendar_date` keys | C |
| `0x700066e15c` | guarded two-step helper: if `f_7001823610` succeeds it passes the stack-held pointer to `f_7001823820` | I |
| `0x700066e18c` | sets bit 0 in dword at `+0x0` | I |
| `0x700066e1c4` | copies looked-up dword into second object at `+0x0` | I |
| `0x700066e254` | parses text with `f_7001824b44` into buffer `x1`, returns bool | I |
| `0x700066e340` | returns `f_7000651f40`(0) count minus one | I |
| `0x700066e35c` | forwards `x1`..`x3` to `f_700066e400` after null check | I |
| `0x700066e400` | builds and looks up a player record from the literal first/last names "`Jeff`" "`Bagwell`" (hard-... | C |
| `0x700066f1a0` | reads count at `+0xc` and rebuilds the array | I |
| `0x700066f324` | resolves pointer at `+0x6c0` then calls `f_700066f390` | I |
| `0x700066f390` | validates mode value, raising error 0xd when out of range | I |
| `0x700066f770` | `SCREAM` audio: sets up modulation destinations and warns about `ScreamPlatformInit`.maxModulationDests | C |
| `0x700066fd04` | calls `f_700066cc70` then checks 4-entry range | I |
| `0x7000670008` | reads a byte via `f_700076d18c` and dispatches | I |
| `0x70006700f0` | ensures pointer at `+0x350` is allocated, returns 1 | I |
| `0x7000670200` | tests `f_700043b2d8` then updates object via `f_70006b3c70` | I |
| `0x7000670490` | dispatches training-mode setup and prints "`ERROR: Invalid training mode type: %d`" for an unknow... | C |
| `0x7000670a50` | zeroes `0x2d0` bytes then fills the record | I |
| `0x7000670ea0` | zeroes `0x2d0` bytes then fills the record | I |
| `0x700067119c` | resolves object at `+0xf38` and writes out-param `x2` | I |
| `0x7000671208` | finds entry in container at `+0xf38` via `f_7000d254e0` | I |
| `0x7000671270` | loops over list at `+0x730` calling `f_7000d25870` | I |
| `0x70006713a0` | scans list at `+0x730` with `f_7000d25470` lookups | I |
| `0x70006714b0` | compares name strings with strcmp while scanning entries | C |
| `0x700067159c` | name test: strcmp of the two name fields at `+0x50` and `+0x60` against "`Jackie`" and "`Robinson`" | C |
| `0x7000671620` | zeroes buffer then copies strings with `f_700184e4bc` | I |
| `0x7000671c80` | maps byte range `0x1d-0x2a` to a small code | I |
| `0x7000671d04` | compares dwords at `+0x10` of two objects | I |
| `0x7000671d20` | zeroes buffer then copies fields from source object | I |
| `0x7000671ebc` | looks up entry in map at `+0x760` then `f_7000671ef8` | I |
| `0x7000671ef8` | tests flags 0 and 2, then calls `f_7000671fb0` | I |
| `0x7000671fb0` | builds a record via `f_7000671d20` and `f_7000672140` | I |
| `0x70006720c0` | checks two objects, then resolves pointer via `f_7000672140` | I |
| `0x7000672140` | bigger name-pair routine: matches "`Jackie`"/"`Robinson`" and then fills a record via memset and... | C |
| `0x7000672ed0` | walks list via `f_700182e374` and `f_700182ddb0` | I |
| `0x7000673210` | clears subobjects with `f_70006745d8` then `f_70017cee44` | I |
| `0x7000673660` | clears subobjects via `f_7000674694` then rebuilds strings | I |
| `0x7000673e70` | zeroes `0x1900` bytes then sorts the table with qsort | C |
| `0x70006745d8` | resets subobjects at `+0x48c` in `0x30`-byte steps | I |
| `0x7000674694` | resets subobjects at `+0xc0c` and `+0x84c` | I |
| `0x70006747f8` | validates out-param `x2` then calls `f_700182e278` | I |
| `0x7000674870` | loops calling `f_700182e278`, filling a stack array | I |
| `0x7000674c50` | parses input and writes out-params `x2`, `x3`, `x4` | I |
| `0x7000674f9c` | parses input and writes out-params `x2`, `x3`, `x4` | I |
| `0x7000675318` | validates `x2` and stores a pointer into it | I |
| `0x700067536c` | validates `x3` and stores index when under limit | I |
| `0x70006753d0` | compares value with `0x546` then builds result via `f_700185bfa0` | I |
| `0x7000675970` | builds a card record and clears its subobjects | H |
| `0x7000675e20` | vtable slot 219: walks `0x30`-byte entries over `0x4b00` bytes from `+0x240`, calling `f_70017e9680`/f_70... | I |
| `0x7000676320` | collects entries via `f_700065272c` then sorts with qsort | I |
| `0x7000676540` | bounds-checks value `0x1e` then fills via `f_700185ed0c` | I |
| `0x70006767d0` | loops `0x1e` entries calling `f_700185ecc8` | I |
| `0x7000676828` | checks bound `0x1d` then calls `f_700185ecc8` and `f_700185ecbc` | I |
| `0x7000676864` | checks bound 0x1 then calls `f_700185ed0c` | I |
| `0x7000676b84` | checks bound `0x1d`, returns 0 when out of range | I |
| `0x7000676bf8` | checks bound 0x2 then calls `f_700185ed0c` | I |
| `0x7000676edc` | checks bound `0x1d` then calls `f_700185ed0c` | I |
| `0x7000676f50` | checks bound `0x1e` then calls `f_700185ed0c` | I |
| `0x70006772b0` | zeroes buffer then stores computed fields via `f_7001838ed4` | I |
| `0x70006776b8` | resolves record `f_700067e670` then formats via `f_7000def834` | I |
| `0x70006777b4` | resolves record `f_700067e670` then fills via `f_700067fdc4` | I |
| `0x7000677860` | checks bound `0x1d` then calls `f_700185ecc8` | I |
| `0x70006778bc` | checks bound `0x1d` then calls `f_700185ecc8` | I |
| `0x7000677920` | iterates `x1` array of `x2` dwords, returning `0x10` | I |
| `0x7000677950` | writes a scout-assignment save row (`scout_assignment_type`, `big_board_type`, `list_origin`) | C |
| `0x70006781b0` | writes the "`BudgetRemaining`" franchise row from the `budget_remaining` field | C |
| `0x7000678708` | writes a "`RemovedFromFABB`" row keyed by `franchise_id`, `calendar_date` and `player_id` | C |
| `0x7000678d3c` | returns the constant `0x10` (7 lines, 8 bytes) | I |
| `0x7000678d44` | computes modulo via magic `0x2493` multiply | I |
| `0x7000678d9c` | checks bound `0x1d` then calls `f_700185ed0c` | I |
| `0x7000679070` | zeroes buffer then fills from `f_700067f004` and `f_7000691cdc` | I |
| `0x700067933c` | maps values 1 to 3 as minus one, else zero | I |
| `0x7000679350` | compares `x0` with 1 then reads via `f_700067f004` | I |
| `0x7000679540` | compares `x0` with 1 then reads via `f_700067f004` | I |
| `0x7000679768` | resolves `x1` and `x2` via `f_70006798a0` and `f_700067f240` | I |
| `0x70006798a0` | calls `f_7000679350` then walks table with `f_700067f004` | I |
| `0x7000679d9c` | maps byte below 3 to x plus 1, else 0 | I |
| `0x7000679db0` | switches on `x0` 1 or 2, reads via `f_700067db0c` | I |
| `0x7000679f60` | handles `x0` equal 2 case via `f_700067db0c` | I |
| `0x700067a168` | reads uint16 at [object`+0x250`] then tail `f_700065272c` | I |
| `0x700067a184` | reads uint16 at `+0x250` and calls `f_700181a81c` | I |
| `0x700067a1a8` | thunk: tail-calls `f_700067a1b0`, the builder of the "attrib" table | C |
| `0x700067a1b0` | builds the "`attrib`" table: allocates with operator new[], memsets it and frees on the guard path | C |
| `0x700067b168` | tail-calls `f_700067c2e4` on child at `+0x8` | I |
| `0x700067b170` | tail-calls `f_700067c864` on child at `+0x8` | I |
| `0x700067b180` | copies keys with operator new, strncpy and memcpy | C |
| `0x700067b7a0` | checks dword at `+0xfd8` then formats a calendar date | I |
| `0x700067b830` | manager dispatch on the object at `+0x760` (id `0xd06`), fills the result via `f_70018450e8` then tails... | I |
| `0x700067bdb8` | inserts a tree node via operator new and `f_700067bee0` | I |
| `0x700067bee0` | scans tree comparing keys with memcmp from `+0x8` | C |
| `0x700067c2e4` | recursively frees both tree children then the node | C |
| `0x700067c334` | inserts a tree node via operator new and `f_700067c460` | I |
| `0x700067c460` | scans tree comparing keys with memcmp from `+0x8` | C |
| `0x700067c864` | recursively frees both tree children then the node | C |
| `0x700067c8c0` | looks up a key in the tree with memcmp | C |
| `0x700067c9d0` | reads the `attrib_boost`, `attrib_value` and `show_token` fields into a stat record, freeing its... | C |
| `0x700067d1a0` | checks byte at `+0x9` then computes via `f_7000437c18` | I |
| `0x700067d2b8` | compares floats at `+0x8`, returning -1, 0 or 1 | I |
| `0x700067d310` | loops `0x1e` entries calling `f_70017cd2c8` | I |
| `0x700067d35c` | ensures pointer at `+0x350` then dispatches on a value | I |
| `0x700067d3a0` | bounds-checks `x2` against 1..`0xd06` and against `x1`, then resolves the entry through `f_700067d900` | I |
| `0x700067d900` | clears out dwords `x1` and `x2`, then parses | I |
| `0x700067db0c` | clears out-param then reads through `f_70017cd2c8` | I |
| `0x700067db80` | scans table with `f_700185a080` and `f_700067f30c` | I |
| `0x700067df30` | compares tag bits `0xf80000000000` then calls `f_700067d900` | I |
| `0x700067e240` | reads container at `+0xda8` then calls `f_700067d900` | I |
| `0x700067e500` | reads uint16 at `+0x34` of object at `+0x350` | I |
| `0x700067e56c` | tests bits 7-8 of uint16 at `+0x0` | I |
| `0x700067e580` | walks entries with `f_70017cd2c8`, writes via `f_700185c420` | I |
| `0x700067e670` | clears out-param and copies entry fields, 21 callers | I |
| `0x700067e73c` | divides float at `+0x8` by 10.0f then compares | I |
| `0x700067e7d0` | looks up kind 7 and builds record via `f_700067eca0` | I |
| `0x700067eab0` | clears out-param `x2` then reads via `f_70017cd2c8` | I |
| `0x700067eb70` | iterates entries calling `f_70017cd2c8` and `f_70017cd298` | I |
| `0x700067ec24` | reads uint16 at `+0x4` then looks up at `+0x760` | I |
| `0x700067eca0` | compares dword at `x1` then resolves via `f_700067f7cc` | I |
| `0x700067ede0` | stores uint16 at `sp+0x14` then maps via `f_700067933c` | I |
| `0x700067f004` | clears out-param `x1` then reads via `f_70017cd2c8` | I |
| `0x700067f080` | iterates up to `0x1ff` entries in container at `+0x6c0` | I |
| `0x700067f180` | iterates entries via `f_70017cd2c8` and `f_70017cd26c` | I |
| `0x700067f240` | clears out-param `x1` then reads entry fields | I |
| `0x700067f30c` | builds a value with `f_7001860228` and `f_70018602d8` | I |
| `0x700067f488` | copies data via `f_700068aa30` and `f_700073d260` | I |
| `0x700067f610` | walks entries via `f_70017cd2c8`, falls back to code 4 | I |
| `0x700067f7cc` | bounds-checks value `0x1d` then reads via `f_7000772b00` | I |
| `0x700067f93c` | sets uint16 out to `0xffff` then scans entries | I |
| `0x700067fb0c` | reads entry via `f_7000676b84` then calls `f_700067fdc4` | I |
| `0x700067fdc4` | reads uint16 at `+0x4` then builds text via `f_700181a7e8` | I |

</details>
<details>
<summary><code>0x7000680000</code> to <code>0x70006bffff</code> · 617 functions</summary>

| Address | Role | Tag |
|---|---|---|
| `0x7000680150` | switches on `x2` equal 2, fills via `f_700067fb0c` | I |
| `0x7000680348` | bounds-checks `0x1d` then reads via `f_7000773da0` | I |
| `0x7000680420` | iterates entries via `f_70017cd2c8` and `f_70017cd26c` | I |
| `0x7000680500` | iterates entries via `f_70017cd2c8`, counting in `x22` | I |
| `0x70006805b0` | sets bit `0x1000` in dword at `x23` | I |
| `0x7000680890` | iterates entries via `f_70017cd2c8`, counting in `x21` | I |
| `0x7000680960` | scans entries and reports whether one matched | I |
| `0x7000680a20` | clears out-param `x2` then reads entry fields | I |
| `0x7000680ad8` | resolves entry at `+0x760` then writes via `f_700185a080` | I |
| `0x7000680c20` | memset then scattered dword stores via `f_700067eca0` | I |
| `0x7000681280` | iterates entries calling `f_7000681380` per element | I |
| `0x7000681380` | iterates entries with `f_700067fb0c` and `f_70017cd2c8` | I |
| `0x700068156c` | decodes 7-bit type at bits 24-30, returns 2 for 8 or `0x10` | I |
| `0x70006815c0` | collects pointers into a stack array, growing it | I |
| `0x7000681b90` | large scan using `f_7000679db0` and `f_7000676828` | I |
| `0x7000682360` | counts entries, returning the count in `x20` | I |
| `0x70006823f0` | builds record via `f_7000681380` and `f_700067eca0` | I |
| `0x7000682700` | iterates entries via `f_70017cd2c8`, calls `f_70018c1360` | I |
| `0x7000682940` | reads container at `+0xda8` then resolves entry fields | I |
| `0x7000682b0c` | gets value `f_700067eca0` then sets via `f_7000680ad8` | I |
| `0x7000682b7c` | thunk: tail-calls `f_7000683e9c` with the arguments unchanged (4 bytes) | I |
| `0x7000682b80` | packs dword low bits with `x8` shifted 17 into `x23` | I |
| `0x7000682f00` | reads entry via `f_7000676b84` then calls `f_700067fdc4` | I |
| `0x70006831c0` | ors several flag bits into dword at `x19` | I |
| `0x70006838f0` | reads container at `+0xda8` then builds via `f_700077a380` | I |
| `0x70006839f8` | looks up entry `f_700067e670` then reads one field | I |
| `0x7000683a50` | looks up entry `f_700067e670` then reads one field | I |
| `0x7000683ab0` | builds record via `f_700067f240` and `f_7001837a00` | I |
| `0x7000683e9c` | parses text with `f_700183aa74` into a temp slot | I |
| `0x7000683f54` | computes expf ratio between two looked-up values | C |
| `0x7000684260` | large record build via `f_700076c360` and `f_700067eab0` | I |
| `0x7000684810` | reads entry `f_700067e670` then chains `f_7000680960` and `f_7000682b0c` | I |
| `0x7000684954` | compares an entry field then updates via `f_7000682b0c` | I |
| `0x7000684c90` | reads entry and writes via `f_7000682b0c` with optional `x2` | I |
| `0x7000684e3c` | initialises two `0xffff` outputs then reads via `f_700067e500` | I |
| `0x7000684ed0` | switches on mode `0x13` then fills via `f_7000684e3c` | I |
| `0x70006850a8` | returns a flag from a float compare after `f_700076c360` | I |
| `0x7000685638` | looks up entry and formats via `f_7000706648` | I |
| `0x70006856a8` | resolves via `f_700067f240` then tail `f_7000685780` with 1 | I |
| `0x700068576c` | argument fixup thunk: `x1` = 0x1, `x3` = `x2`, then tail `f_7000685780` | I |
| `0x7000685780` | large formatting routine over entries, calls `f_70007404f8` | H |
| `0x7000685a78` | fixup thunk with a byte mask: `x0` &= `0xff`, `x1` = 0x1, `x3` = `x2`, tail `f_7000685780` | I |
| `0x7000685a8c` | thunk with three trap sites: masks `x0` to a byte and tails `f_7000685780` | I |
| `0x7000685aa0` | loads and parses the personality table XML ("`frontend//personality_table.xml`") for the career f... | C |
| `0x700068903c` | dispatches through `f_700071047c` and builds strings with `f_700185bf60` | I |
| `0x7000689310` | switch dispatch to four record handlers | I |
| `0x70006893c4` | reads byte at `+0xa2` then computes via `f_700183acb4` | I |
| `0x70006896d4` | reads byte at `+0xa2` then compares byte at `+0x2a` | I |
| `0x700068997c` | checks pointer then resolves via `f_700183acb4` | I |
| `0x7000689a48` | reads byte at `+0xa2` then byte at `+0x83` | I |
| `0x7000689c00` | reads a byte at `+0x4` through `f_700070d3f0` | I |
| `0x7000689db0` | reads dword at `+0x7c` then dispatches `f_700068a770` | I |
| `0x7000689ef4` | builds value via `f_7000711dcc` then writes `f_700185c230` | I |
| `0x700068a054` | switches on mode `0x13` then updates via `f_700068f4dc` | I |
| `0x700068a440` | indexes table at `+0x570` and reads byte at `+0x3` | I |
| `0x700068a650` | formats two-value text via `f_700071047c` | H |
| `0x700068a770` | `rt_dispatch` switch entry: restores registers and runs the 313 elided ops from `0x700068a770` to `L_7`... | I |
| `0x700068aa30` | bounds-checks `0x1d` then resolves via `f_700181ac8c` | I |
| `0x700068ab28` | checks pointer then writes via `f_700185be70` | I |
| `0x700068ac70` | large update over container at `+0xeb4` | I |
| `0x700068b4bc` | looks up entry into a temp then calls `f_7001825c20` | I |
| `0x700068b554` | bounds-checks `0x1d` and stores pointer into `x2` | I |
| `0x700068b5a0` | reads mode `0x13`, calls `f_7001825c20` when 3 | I |
| `0x700068b5ec` | returns byte at table`+0x13b` indexed by `x0` | I |
| `0x700068b614` | reads byte at `+0x27`, compares with 1 | I |
| `0x700068b65c` | stores bool into byte array at `+0x200` indexed by `x0` | I |
| `0x700068b678` | looks up entry then writes via `f_70007cf998` and `f_70007cf9dc` | I |
| `0x700068b6f0` | starts mode 6 then runs `f_700068b7a8` and `f_700068bed0` | I |
| `0x700068b7a8` | sorts collected entries with qsort comparator `f_700077a414` | C |
| `0x700068bed0` | zeroes buffers then runs `f_7000888a48` and `f_70008b84b0` | I |
| `0x700068c674` | writes a byte field after `f_70007cf940` lookup | I |
| `0x700068c6f4` | large routine over entries using `f_70007cf940`, `f_70007454f4` | I |
| `0x700068d130` | bounds-checks `0x1d` and `0x20` then calls `f_70007cf940` | I |
| `0x700068d1c8` | calls `f_7000745e04` then `f_7000744e84` and `f_7000744ef0` | I |
| `0x700068d4f0` | updates entry via `f_700076acb0` and `f_70007cf9ac` | I |
| `0x700068d780` | writes 3 to byte at `+0x27` | I |
| `0x700068d7b4` | looks up entry then writes via `f_70007cf998` | I |
| `0x700068d8e0` | gathers entries and calls `f_700068b7a8` and `f_700068bed0` | I |
| `0x700068db80` | builds list via `f_70007cf96c` then calls `f_700068b7a8` | I |
| `0x700068e2e0` | maps byte via offsets `0x12`, 0xc and 0x6 | I |
| `0x700068e320` | reads entry then writes via `f_70007cfa98` and `f_70007cfa68` | I |
| `0x700068e6a4` | builds record via `f_7000770c60` and `f_70007711b0` | I |
| `0x700068e9ac` | zeroes a stack pair then calls `f_700068ea20` with one arg | I |
| `0x700068ea20` | large create-player record builder calling `f_7000770c60` and `f_70007711b0` | H |
| `0x700068f3e0` | null-checks both arguments then compares strings with strncmp | C |
| `0x700068f4dc` | tests flag from `f_70007cf96c` and clears object via `f_70007cfa30` | I |
| `0x700068f530` | walks the list at `+0x6c0` calling `f_70007cf940`/998/9dc per entry | I |
| `0x700068f7d8` | processes two objects through `f_70006b682c` and `f_70006b7f54` | H |
| `0x700068fa00` | recursively releases a list through children at `+0x0` and `+0x8` | I |
| `0x700068fad0` | destroys a vector: (end-begin)/8 count then calls `f_700068fc40` | I |
| `0x700068fc40` | aborts through the libc++ "`vector`" length_error path with the text buffer at `x0+0x4c0` | C |
| `0x700068fc60` | erases vector elements, shifting `0x28`-byte records with memmove | I |
| `0x700068fec0` | vtable slot 221: resets the `0x28`-byte-stride array at `+0x210`, from `+0x0` up to `+0x4d58` | I |
| `0x700068ff20` | loops over entries storing bytes and calling `f_70006900d4` | I |
| `0x70006900d4` | bounds-checks the byte index against `0x11` then tails `f_7000691a80` | I |
| `0x7000690394` | switches on the byte returned by `f_700068ff20` (0..`0x11`) and runs the matching creator sub-handler | I |
| `0x700069061c` | calls `f_7000770a90` twice then stores the resulting byte | I |
| `0x7000690700` | memsets the record and fills fields from the table at `+0x5f0` | I |
| `0x70006909d0` | memsets then populates records via `f_70006abb1c` and `f_7000def868` | I |
| `0x7000690f90` | sorts an array with qsort and logs duplicate assignments | C |
| `0x700069148c` | resets the record at `+0x6a0` and stores a byte at `+0xa` | I |
| `0x7000691570` | updates a record, calling `f_70006b8048` and `f_70007404f8` | H |
| `0x7000691780` | loads two sub-objects by id and appends via `f_7001844170` | H |
| `0x70006918e0` | memsets `0x620` bytes then initialises the sub-tables | I |
| `0x7000691a80` | reads table pointers at `+0x6d0` through `+0x6e8` and indexes them | I |
| `0x7000691bb0` | returns a byte from the table at `+0x590`, else 9 | I |
| `0x7000691bd8` | formats a string via `f_700068ff20` then returns its length | I |
| `0x7000691cdc` | tests a flag then compares the uint16 from `f_70007695b8` | I |
| `0x7000691d2c` | looks up a pointer in the table indexed by the byte | I |
| `0x7000691ec0` | returns a byte from the table at `+0x6a0`, else 0 | I |
| `0x7000691ee8` | calls `f_700068ff20` and compares the result with `0x11` | I |
| `0x7000691f88` | returns a byte from the table at `+0x648` for small index | I |
| `0x7000691fb0` | returns a byte from the table at `+0x5f0` for small index | I |
| `0x7000691fd8` | returns a byte from the table at `+0x5f8` for small index | I |
| `0x7000692000` | compares the counter at `+0xf52` and reads the byte table at `+0x690` | I |
| `0x7000692030` | compares the `+0xf52` counter and returns an int from `+0x698` | I |
| `0x7000692060` | returns a uint16 from the table at `+0x6b0` for small index | I |
| `0x7000692088` | when the flag is set, tails `f_700183b4bc` on object`+0x490` | I |
| `0x70006920d0` | vtable slot 222: resets the member objects at `+0x100`, `+0x238`, `+0x2e8`, `+0x340` and `+0x490` | I |
| `0x7000692138` | forwards the child list at `+0x8` to destroy helper `f_70006aacb0` | I |
| `0x7000692140` | forwards the child list at `+0x8` to destroy helper `f_70006aacf0` | I |
| `0x7000692148` | forwards the child list at `+0x8` to destroy helper `f_70006aad30` | I |
| `0x7000692150` | forwards the child list at `+0x8` to destroy helper `f_70006aad70` | I |
| `0x7000692158` | forwards the child list at `+0x8` to destroy helper `f_70006aadb0` | I |
| `0x7000692160` | destroys sub-objects of the record at `+0x708` then tails `f_70000001d0` | I |
| `0x70006921a0` | vtable slot 223: relinks the `+0x730` and `+0x738` lists, clearing each node's `+0x10` and setting the... | I |
| `0x70006922c8` | constructs the object at `+0x118` clearing `+0x28` and `+0x440` | I |
| `0x700069245c` | sets the vtable from `+0x710+0x10` and releases members | I |
| `0x7000692500` | deleting destructor: calls `f_700069245c` then frees the object | C |
| `0x7000692524` | returns a non-null flag and the pointer stored at `+0x718` | I |
| `0x7000692550` | huge create-player options constructor using operator new and `f_70006922c8` | H |
| `0x70006998b0` | tears down the list at `+0x4d0` with the destroy helpers | I |
| `0x7000699b8c` | copies the pointer at `+0x110` to an out param, returns non-null | I |
| `0x7000699bb0` | duplicate getter: copies the pointer at `+0x110` to an out param | I |
| `0x7000699bd4` | assigns the player at `+0x110` and copies its fields with memcpy | I |
| `0x7000699ec4` | picks a random attribute and reports an unknown index | C |
| `0x700069a050` | iterates the `+0x110` player's attributes calling `f_7000dea860` | H |
| `0x700069a3f0` | sets an attribute by index, error path through `f_700183c0c8` | C |
| `0x700069a498` | sets an attribute when index is at most `0x63`, else logs error | C |
| `0x700069a500` | validates the player at `+0x110` then copies fields with memcpy | I |
| `0x700069a5fc` | computes base plus signed index times stride into an out param | I |
| `0x700069a670` | maps ids `0x1cb`..`0x1e8` through `f_70006aafe0`, returns a byte | I |
| `0x700069a7a8` | indexes the 4-byte array at `+0xc8` and calls `f_70006aaeec` | I |
| `0x700069aa74` | jump-table mapper for ids `0x1cb`..`0x1e8`: returns `x8` plus the element offset from the vector at `+0xc8` | I |
| `0x700069abb4` | maps ids `0x1dc`..`0x1e5` to the int table at `+0x304`, default 3 | I |
| `0x700069abd8` | returns bit 0 of the player at `+0x110` via `f_70006aba54` | I |
| `0x700069ac00` | formats the "`Style %d`" label with snprintf, falling back to "`Default`" | C |
| `0x700069ae90` | validates the `+0x110` player then calls `f_70018bace8` and `f_70018bad80` | I |
| `0x700069af50` | validates the `+0x110` player then calls `f_70018bace8` and `f_70018badf0` | I |
| `0x700069b004` | sets the byte flag at `+0x381` and forwards to a player setter | I |
| `0x700069b0e8` | sets the byte flag at `+0x382` and forwards to a player setter | I |
| `0x700069b1cc` | maps ids `0x1ea` and `0x1eb` against the `+0x110` player | I |
| `0x700069b2b4` | tests mask `0x103e` of the uint16 at `+0x38a` | I |
| `0x700069b2c8` | tests bit 48 of `x2` masked by `x1` | I |
| `0x700069b2e0` | tests mask `0x4900000000` of the 64-bit field at `+0x388` | I |
| `0x700069b2f8` | conditionally XORs `x2` into the 64-bit value at `[x1]` | I |
| `0x700069b314` | empty function, 5 lines: prologue and return only (4 bytes) | I |
| `0x700069b318` | returns 0 | I |
| `0x700069b320` | forwards to `f_700069b384` with the int at `+0x390` | I |
| `0x700069b384` | looks up an attribute via `f_700069d234` then builds a string | I |
| `0x700069b4e0` | forwards to `f_700069b384` with the int at `+0x390` | I |
| `0x700069b550` | resets the object: clears `+0x380` and registers sub-objects | I |
| `0x700069b6b0` | iterates the children of the container at `+0x730` | I |
| `0x700069b838` | rebuilds the container, setting `+0x380`=1 after `f_700069b550` | I |
| `0x700069ba30` | loads the create-player animation definitions (`CreatePlayerAnimDefns`.xml) and builds the clip list | C |
| `0x700069cbbc` | allocates from the UI Engine Mem Pool and copies two fields | C |
| `0x700069cce0` | builds an `INV_ANON` inventory entry and registers it | C |
| `0x700069cf34` | releases the member at `+0xe8` then calls `f_7000d25870` | I |
| `0x700069cfb0` | iterates the list at `+0x4d0` calling `f_7000412650` | I |
| `0x700069d0d0` | message handler for id `0x26`: works on the block at `+0x2f000` through `f_7000deba10` and `f_700069d234` | I |
| `0x700069d234` | central attribute getter: bounds-checks id against `0x25` on `+0x110` | I |
| `0x700069d5bc` | gets an attribute via `f_700069d234`, substituting constant `0x225` | I |
| `0x700069d644` | gets an attribute then returns a boolean from `f_7000de9cd0` | I |
| `0x700069d730` | returns whether the attribute from `f_700069d234` equals `0x2b` | I |
| `0x700069d7b8` | reads an attribute then converts it through `f_7000dea860` | I |
| `0x700069d8d0` | reads an attribute and converts it with `f_7000dea860`, default 0 | I |
| `0x700069da08` | combines two attribute lookups then calls `f_7000dec320` | I |
| `0x700069daec` | reads an attribute, branches on value 3, calls `f_7000dea860` | I |
| `0x700069dc40` | maps ids `0x1e4`..`0x1e6` to items via `f_7000d210e4` | I |
| `0x700069dd90` | maps ids `0x1e4`..`0x1e6` to items, returning 0 otherwise | I |
| `0x700069ded8` | resets the output string then formats via `f_700069df90` | I |
| `0x700069df90` | formats a value into the caller's string using `f_700047b7c4` | I |
| `0x700069e10c` | forwards to `f_7000dea814` when the child at `+0x18` exists | I |
| `0x700069e124` | builds a display string into a buffer, copying with memcpy | I |
| `0x700069e180` | extracts the "Use" token from a text line (strstr then memcpy/strcpy) into the caller's buffer | C |
| `0x700069e52c` | combines an attribute getter and boolean test, then `f_700069e600` | I |
| `0x700069e600` | copies a name with strncpy into the record at `+0x18` | I |
| `0x700069e8a0` | writes two out-params from an attribute lookup then `f_700069e600` | I |
| `0x700069ea30` | reads the child pointer at `+0x428` after an attribute lookup | I |
| `0x700069eb50` | builds two records from an attribute lookup via `f_700069e600` | I |
| `0x700069ed40` | reads the child pointer at `+0x440` after an attribute lookup | I |
| `0x700069ee64` | bounds-checks the id against `0x25` then calls `f_7000deca50` | I |
| `0x700069ef30` | reads the table at `+0xcf0` and drives the player UI setters | I |
| `0x700069f1b0` | formats text with snprintf after strlen and strncpy | C |
| `0x700069f3d4` | zeroes two out-params then forwards to `f_7000dea814` | I |
| `0x700069f444` | tests a boolean via `f_700069d644` then tails `f_700069f510` | I |
| `0x700069f510` | large switch on id 0xd for the `+0x110` player | I |
| `0x700069f640` | post-processes `f_700069d234`'s result, switching on values up to `0x77` and formatting through f_700... | I |
| `0x700069fd90` | compares the counter at `[x0]` with `0xf4240` and `0x2710` | I |
| `0x700069fe98` | sets an attribute on the `+0x110` player via `f_7001844340` | I |
| `0x70006a00d0` | builds an item from the player via `f_7000de9b70`/94/b8 | I |
| `0x70006a020c` | gets the child at `+0x18` then tests it via `f_7000dec550` | I |
| `0x70006a0284` | vtable slot 2: returns 1 only when the handle at `+0x18` exists and its 16-bit id is non-zero | I |
| `0x70006a03c4` | jump-table dispatch over ids `0x134`..`0x183` via byte table `+0x143` | I |
| `0x70006a0480` | vtable slot 3: builds the player card text (2884 lines) with the "`[NONE]`" fallback | C |
| `0x70006a2960` | clears the byte at `+0x48` and branches on id 2 | I |
| `0x70006a2a70` | sums a float column of `0x20`-byte records at `+0x790` into an int | I |
| `0x70006a2b94` | forwards the `+0x110` player's first child to `f_70017c2fb8` | I |
| `0x70006a2bdc` | forwards the `+0x110` player's child to `f_70017c64a4` | I |
| `0x70006a2c30` | forwards the `+0x110` player's child to `f_70017c6444` | I |
| `0x70006a2c90` | calls `f_70017c1404` then formats the result via `f_700069f1b0` | I |
| `0x70006a2cec` | returns the `+0x110` player string or an empty string | I |
| `0x70006a2d38` | validates the `+0x110` player then calls `f_7001843d4c` | I |
| `0x70006a2da8` | clears the caller's out string and returns the `+0x110` object's value through `f_7000416b40` | I |
| `0x70006a2dfc` | validates the player and forwards a byte to `f_70018442f0` | I |
| `0x70006a2e58` | validates the player and forwards an out-param to `f_7001844250` | I |
| `0x70006a2ea8` | validates the player then calls `f_70018442a0` | I |
| `0x70006a2f00` | vtable slot 4 of the card object: 4292-line update, 10 indirect calls, sets the flag bits at `+0x8` | I |
| `0x70006a68c8` | computes an integer difference and divides it as a float | I |
| `0x70006a69e8` | negates a computed player value and tails `f_70017c2d28` | I |
| `0x70006a6b10` | indexes the `0x20`-byte-stride table at `+0x790` by `x2` (0..`0x16`) and tails `f_70017c2d28` | I |
| `0x70006a6c7c` | bounds-checks the index against `0x64` then tails `f_70017c313c` | I |
| `0x70006a6ce0` | bounds-checks the index against `0x6d` then tails `f_70017c60c0` | I |
| `0x70006a6d44` | bounds-checks the index against 2 then tails `f_70017c60d8` | I |
| `0x70006a6db0` | joins two strings via `f_70017c1404`/1448 and formats them | I |
| `0x70006a6f10` | packs a small flag into the state words at `+0x0` and `+0x8` | I |
| `0x70006a7010` | merges 8 index bits into the state word at `+0x8` | I |
| `0x70006a70c4` | clamps a value against the entry at `+0xd70` | I |
| `0x70006a7134` | gets a value from the child at `+0x18` and writes it back | I |
| `0x70006a73a4` | reads the `+0x110` player and writes it via `f_7001844388` | I |
| `0x70006a7538` | validates the player then calls `f_70018443c8` with two args | I |
| `0x70006a75bc` | selects a uint16 field at `+0x18` then calls `f_70006aa310` | I |
| `0x70006a76ac` | range-checks id`-0x12` against `0x117` | I |
| `0x70006a76bc` | formats the player's text field into the caller's buffer | I |
| `0x70006a7774` | vtable slot 7: derives a flag from the handle at `+0x68` and `f_7000dea860` across 459 elided ops | I |
| `0x70006a7df0` | vtable slot 8: compares the `+0x18` handle's 16-bit id with `0x128` and returns a bool | I |
| `0x70006a7ee0` | vtable slot 9: converts two counters to float and divides them to produce a ratio | I |
| `0x70006a8134` | returns a bool for ids `0x134`..`0x183` from table `+0xc38` | I |
| `0x70006a8190` | maps the byte index 0..0xd through the table at `+0x2cc` | I |
| `0x70006a8280` | handles ids from `0x10` up using the attribute getters | I |
| `0x70006a84e8` | switches on id-1 and builds a display string | I |
| `0x70006a8810` | reads an attribute via `f_700069d234` and branches on value `0x2b` | I |
| `0x70006a89d0` | large appearance builder keyed by the int at `+0x390` | I |
| `0x70006a9530` | builds a request object and calls `f_70017578b0` | I |
| `0x70006a976c` | returns 0 | I |
| `0x70006a9774` | gets the child at `+0x18` and calls `f_70006a97f4` | I |
| `0x70006a97f4` | reads the `+0x110` player value and passes it to `f_70018442f0` | I |
| `0x70006a9a6c` | same child getter, applying `f_70006a97f4` with `CC_GE` | I |
| `0x70006a9aec` | reads and restores a value on the `+0x110` player | I |
| `0x70006a9d44` | validates the player then calls `f_700069fe98` | I |
| `0x70006a9e64` | clears the `0x20`-byte list header at `+0x820` then sorts it | C |
| `0x70006aa0d0` | gets the child at `+0x18` then applies `f_70006a97f4` | I |
| `0x70006aa26c` | compares two objects by strcmp on the strings at `+0x40` | C |
| `0x70006aa2c8` | compares the leading int of two objects | I |
| `0x70006aa310` | builds a display node list, allocating with operator new | I |
| `0x70006aaad0` | indexes `0x18`-byte records in the table at `+0x708` | I |
| `0x70006aaba0` | walks `0x18`-byte records at `+0x708` looking for a match | I |
| `0x70006aac80` | initialises a descriptor at `+0x28` and returns 1 | I |
| `0x70006aaca0` | vtable slot 6 getter: returns the field (pointer) at `+0x388` | I |
| `0x70006aaca8` | vtable slot 10: returns the constant 1 | I |
| `0x70006aacb0` | recursively frees a two-child tree, then the node | I |
| `0x70006aacf0` | recursively frees a two-child tree, then the node | I |
| `0x70006aad30` | recursively frees a two-child tree, then the node | I |
| `0x70006aad70` | recursively frees a two-child tree, then the node | I |
| `0x70006aadb0` | recursively frees a two-child tree, then the node | I |
| `0x70006aadf0` | recursively frees nodes via `f_70008b8530` then free | I |
| `0x70006aae40` | recursively releases children then continues at `f_70006aae94` | I |
| `0x70006aae80` | aborts through the libc++ "`vector`" length_error path, then tails `f_70006aae94` | C |
| `0x70006aae94` | the same "`vector`" length_error abort reached from three callers, tailing `f_70006aaea8` | C |
| `0x70006aaea8` | indexes `0x2c`-byte records by byte and uint16, reads `+0x4` | I |
| `0x70006aaeec` | indexes `0x2c`-byte records by byte and uint16, reads `+0x0` | I |
| `0x70006aaf30` | returns a uint16 from the table at `+0x5c0` | I |
| `0x70006aaf54` | copies an entry name into the caller's string with strncpy | I |
| `0x70006aafe0` | large per-index builder producing a record for the caller | H |
| `0x70006ab0a0` | loads `PersonalizedAnims`.xml and parses its numeric ids with atoi into the animation table | C |
| `0x70006ab8e0` | vtable slot 224: zeroes a `0x84`-byte-stride array at `+0x580` running up to `+0x80e8` | I |
| `0x70006ab93c` | resolves the object pointer then builds a display string | I |
| `0x70006ab9dc` | returns bit 6 of the byte at `+0x25` | I |
| `0x70006aba04` | returns bit 7 of the byte at `+0x24` | I |
| `0x70006aba2c` | returns bit 2 of the byte at `+0x24` | I |
| `0x70006aba54` | returns bit 1 of the byte at `+0x25` | I |
| `0x70006aba7c` | returns bit 0 of the byte at `+0x25` | I |
| `0x70006abaa4` | returns bit 5 of the byte at `+0x24` | I |
| `0x70006abacc` | returns bit 4 of the byte at `+0x24` | I |
| `0x70006abaf4` | returns bit 2 of the byte at `+0x26` | I |
| `0x70006abb1c` | returns bit 1 of the byte at `+0x24` | I |
| `0x70006abb44` | returns bit 3 of the byte at `+0x24` | I |
| `0x70006abb6c` | returns bit 2 of the byte at `+0x25` | I |
| `0x70006abb94` | returns bit 0 of the byte at `+0x24` | I |
| `0x70006abbbc` | returns bit 3 of the byte at `+0x25` | I |
| `0x70006abbe4` | returns bit 5 of the byte at `+0x25` | I |
| `0x70006abc0c` | returns bit 4 of the byte at `+0x25` | I |
| `0x70006abc34` | validates via `f_700183b3c0` then returns bit 7 of `+0x25` | I |
| `0x70006abc80` | guarded getter: returns bit 7 of the byte at `+0x25`, or 0 when `x0` is null | I |
| `0x70006abc90` | returns bit 3 of the byte at `+0x26` | I |
| `0x70006abcb8` | returns bit 4 of the byte at `+0x26` | I |
| `0x70006abce0` | returns bit 5 of the byte at `+0x26` | I |
| `0x70006abd08` | returns bit 7 of the byte at `+0x26` | I |
| `0x70006abd30` | returns bit 1 of the byte at `+0x27` | I |
| `0x70006abd58` | returns bit 2 of the byte at `+0x27` | I |
| `0x70006abd80` | sets the flags word at `+0x24` from `x1` | I |
| `0x70006abdc8` | sets the flags word at `+0x24`, second setter variant | I |
| `0x70006abe10` | sets the flags word at `+0x24`, third setter variant | I |
| `0x70006abe58` | sets the flags word at `+0x24`, fourth setter variant | I |
| `0x70006abea0` | sets the flags word at `+0x24`, fifth setter variant | I |
| `0x70006abee8` | sets the flags word at `+0x24`, sixth setter variant | I |
| `0x70006abf30` | scans the list at `+0x6c0` for an entry matching `+0x24` | I |
| `0x70006abfac` | validates a position then writes `+0x70` of the record at `+0x830` | I |
| `0x70006ac1a4` | reads the table at `+0x870` and tails `f_7001844f94` | I |
| `0x70006ac344` | validates the position argument and prints "`ERROR! Invalid position for player in GeneratePlayer!`" | C |
| `0x70006ac638` | walks the list at `+0x830`, selecting an entry that it then applies by tailing `f_7001844f94` | I |
| `0x70006acd70` | player-gene builder; calls `f_70006affec` and `f_70006b05d0` | I |
| `0x70006ad360` | player record builder branching on value 3 into `f_70006aec70` | I |
| `0x70006adc2c` | sets player attribute; reads `+0x840`, tail `f_700183b9fc` | I |
| `0x70006ae05c` | tests object`+0x5c8` pointer then calls `f_70017d32e0` | I |
| `0x70006ae288` | generates an attribute value using powf, then applies it through the ability setters `f_70006b3f00`... | I |
| `0x70006aec70` | writes several player attributes through `f_700183c0c8` | I |
| `0x70006af0f0` | validates player then calls `f_70006af570` | I |
| `0x70006af570` | converts float with toint and calls `f_70018443a8` | I |
| `0x70006affec` | player setup calling `f_700185a080` and `f_7000692524` | I |
| `0x70006b05d0` | dispatches sub-updates from field `+0x848`, tail `f_70017c2d80` | I |
| `0x70006b0738` | reads the pointer at `+0x5e0` and, when set, converts it with the float helpers before tailing f_70... | I |
| `0x70006b0e30` | reads `+0x848` record and calls `f_70017cf184` | I |
| `0x70006b1110` | returns early when player`+0x5d8` pointer is null | I |
| `0x70006b12c0` | walks list at `+0x5d8`, tail `f_70017c1448` | I |
| `0x70006b1600` | counts entries in `+0x5d8` list, tail `f_70017c1448` | I |
| `0x70006b1ac0` | iterates `+0x5d8` list calling `f_700183bb94` | I |
| `0x70006b1eb8` | scans `+0x5d8` array with `0x18000` stride | I |
| `0x70006b21f0` | list update calling `f_7000692524` and `f_700069e10c` | I |
| `0x70006b28d0` | guards `+0x5d8` pointer then calls `f_70017c1448` | I |
| `0x70006b2c00` | updates then tail-calls `f_70006b05d0` or `f_70017c4a00` | I |
| `0x70006b3040` | picks between the objects at `+0x830` and `+0x850` and calls `f_70006affec` or `f_70017c4a00` for the sig... | I |
| `0x70006b3164` | formats player string with snprintf, calls `f_70018bae60` | C |
| `0x70006b3360` | byte range check then strcmp name lookup | C |
| `0x70006b3500` | builds key with snprintf then strcmp matches entry | C |
| `0x70006b3684` | guards null, reads `+0x830`, tail `f_70006b3040` | I |
| `0x70006b3748` | resolves object and returns bool from field `+0x98` | I |
| `0x70006b3774` | checks player field `+0x98` equals `0xd06` | I |
| `0x70006b3788` | tests `f_70006abb1c` and returns its flag | I |
| `0x70006b3804` | validates player then calls `f_70006b3f64` and `f_70006ba424` | I |
| `0x70006b39f8` | lookup via `f_700183b3c0` then `f_700183aab0` | I |
| `0x70006b3ac0` | resolves via `f_700183b3c0`, returns found flag | I |
| `0x70006b3b10` | tests byte at player`+0x50` against zero | I |
| `0x70006b3b24` | sign-extends 9-bit field at `+0x70`, tail `f_700185bc80` | I |
| `0x70006b3b60` | out-parameter lookup via `f_700183b3c0` | I |
| `0x70006b3bb0` | tests `f_700183acb4` then calls `f_70007696f4` | I |
| `0x70006b3bfc` | extracts signed 9-bit field, tail `f_700185c420` | I |
| `0x70006b3c50` | widely used (59 callers) accessor: sign-extends the low 9 bits of `x0`[0]`+0x70` and tails `f_700185c420` | I |
| `0x70006b3c70` | returns signed 9-bit field at inner object`+0x70` | I |
| `0x70006b3c90` | lookup then predicate `f_70006b3cd0`, returns bit 0 | I |
| `0x70006b3cd0` | predicate calling `f_7001844d48` with `x2`=1 | I |
| `0x70006b3e04` | extracts 6-bit field from bits 42..47 at `+0x74` | I |
| `0x70006b3e84` | lookup then `f_70006b3f64` and `f_7000def844` | I |
| `0x70006b3f00` | calls `f_70006b3f64` with count 9 | I |
| `0x70006b3f64` | zeroes buffer with memset then fills via `f_7001844d48` | C |
| `0x70006b4200` | finds a player index by name, strcasecmp-ing over the roster | C |
| `0x70006b42d0` | bulk attribute assignment loop via `f_700183c0c8` | I |
| `0x70006b4a50` | selects a canned presentation line among the "`Joanna`", "`Random`" and "`Recap`" entries | C |
| `0x70006b4ee4` | copies player data with memcpy after null checks | C |
| `0x70006b532c` | increments byte counter at `+0xa8` after lookup | I |
| `0x70006b53b4` | checks `+0xa7` against `0xab`, writes `+0x74`, tail `f_70006abe10` | I |
| `0x70006b54e4` | calls `f_70006abe58` then writes `+0x70` | I |
| `0x70006b5524` | clamps argument against `0x1d` then calls `f_70006abe58` | I |
| `0x70006b5570` | lookup then `f_7001843d08`, returns zero | I |
| `0x70006b55c8` | lookup then `f_7001843ce8` with out slot | I |
| `0x70006b5634` | tests bit 5 at object`+0x40` then calls `f_70008e0510` | I |
| `0x70006b56c0` | strcmp-matching a name and writing count to `x3` | C |
| `0x70006b585c` | wraps `f_70006b56c0` and `f_70006b58b8`, returns bool | I |
| `0x70006b58b8` | out-parameter lookup calling `f_700180ef20` and `f_700185be70` | I |
| `0x70006b59d8` | same wrapper storing int result at `x29`-4 | I |
| `0x70006b5a44` | reads `+0x760` subobject and calls `f_700181a81c` | I |
| `0x70006b5b3c` | compares int fields at `+0x8` of two objects | I |
| `0x70006b5b78` | twin comparator of int fields at `+0x8` | I |
| `0x70006b5bb4` | aggregates player records, calls `f_70006b5f1c` and `f_70006b60b4` | I |
| `0x70006b5f1c` | resolves record then calls `f_70006b3c90` | I |
| `0x70006b606c` | range-checks `x1` in `0x25`..`0x5c` and builds bit masks | I |
| `0x70006b60b4` | copies stat fields calling `f_700185c420` and `f_700074554c` | I |
| `0x70006b6330` | sums stat entries through `f_70006b60b4` into accumulator | I |
| `0x70006b65e0` | encodes the `x2`/`x3` string through the "`Z.147:=@CFILORUX`" character set using `f_70006b5bb4` | C |
| `0x70006b681c` | tests whether `x0` lies in 2..6 | I |
| `0x70006b682c` | memset buffer then fills via `f_70006b6900` and `f_70006b6c10` | C |
| `0x70006b6900` | collects entries, memcpy copies then qsort sorts | C |
| `0x70006b6c10` | loops records calling `f_70006b60b4` per entry | I |
| `0x70006b6f9c` | memset then fill via `f_70006b7070` and `f_70006b6c10` | C |
| `0x70006b7070` | builds record list with `f_70006b5bb4` and memcpy | C |
| `0x70006b7370` | memset then qsort with `f_70006b65e0` comparator | C |
| `0x70006b7560` | reads stack byte `x29+0x68`, calls `f_70006b5f1c` | I |
| `0x70006b7a30` | collects via `f_70006b5bb4` then qsort sorts | C |
| `0x70006b7cf0` | computes totals via `f_70006b6330` then qsort | C |
| `0x70006b7e60` | clears out pointer then searches via `f_700066c46c` | I |
| `0x70006b7f54` | hot out-pointer lookup via `f_700066c46c` | I |
| `0x70006b8048` | maps `f_7001824b74`(`0x13`) result into small index | I |
| `0x70006b80e0` | returns OR of `f_70006abc34` and `f_70007a0718` tests | I |
| `0x70006b8134` | float out-parameter lookup via `f_700076daa4` | I |
| `0x70006b8228` | float out-parameter lookup via `f_700076db08` | I |
| `0x70006b831c` | float out-parameter lookup via `f_700076e004` | I |
| `0x70006b8410` | float out-parameter lookup via `f_700076daec` | I |
| `0x70006b8504` | float lookup via `f_700076d89c` with extra regs | I |
| `0x70006b8644` | float out-parameter lookup via `f_700076dcd4` | I |
| `0x70006b8738` | float lookup falling back through `f_700183e8e0` | I |
| `0x70006b8860` | aggregates stats for display, calls `f_7000658c4c` | I |
| `0x70006b8abc` | same aggregation with `f_70007697c4` conversion added | I |
| `0x70006b8d0c` | lookup then `f_700076d980` stat read | I |
| `0x70006b8e88` | lookup then `f_700076d994` with out at `x29+0x18` | I |
| `0x70006b8fa8` | wraps `f_70006b8d0c` then marks via `f_700076e028` | I |
| `0x70006b9048` | lookup then `f_700076df98` with out slot | I |
| `0x70006b9130` | large routine calling `f_700181c7f8` and `f_700184e4bc` | I |
| `0x70006b95a0` | reads manager at `+0xda0`, calls `f_70006b96a0` | I |
| `0x70006b96a0` | queries record field via `f_700183e8e0` with index 5 | I |
| `0x70006b9840` | resolves player then calls `f_70006b7e60` | I |
| `0x70006b9aa8` | lookup plus policy tests `f_70006abc34` and `f_70007a0718` | I |
| `0x70006b9b80` | tests whether `x0` lies in 6..9 | I |
| `0x70006b9b90` | resolves player then tests byte `+0xa2` | I |
| `0x70006b9bc0` | compares two objects through `f_7001844d30` and `f_700184d440` | I |
| `0x70006b9ce8` | maps index above 11 to 9, writes two outs | I |
| `0x70006b9d90` | tests byte at player`+0xa2` for equal zero | I |
| `0x70006b9da4` | dereferences player and compares byte `+0xa2` | I |
| `0x70006b9dd0` | for `x0` up to 10, looks up via `f_7000def844` | I |
| `0x70006b9e54` | indexes table at `+0xa0c` when `x0` not above 7 | I |
| `0x70006b9e94` | loops table lookups via `f_7000def844` | I |
| `0x70006ba398` | dereferences player then tests byte `+0xa2` | I |
| `0x70006ba3c4` | checks player byte `+0xa2` nonzero with null guards | I |
| `0x70006ba424` | tests player byte `+0xa2` above a threshold | I |
| `0x70006ba454` | tests whether `x0` lies in 2..6 | I |
| `0x70006ba464` | checks player byte `+0xa2` with null guard | I |
| `0x70006ba4c4` | walks player then tail-calls `f_7001844d48` | I |
| `0x70006ba520` | guarded thunk: when `x0` is non-null it masks `x2` to a bit and tails `f_7001844d48` | I |
| `0x70006ba530` | lookup then `f_7001844d48`, returns low bit | I |
| `0x70006ba5a0` | bitmask range test on `x0` requiring `x1` nonzero | I |
| `0x70006ba610` | tests bit of `0x3a` selected by `x0` plus `x1` | I |
| `0x70006ba638` | installs vtable pointers at this+0 and `+0x320` | I |
| `0x70006ba71c` | destructor freeing members, tail `f_70018c34b4` | I |
| `0x70006ba784` | vtable slot 0: adjusts this by `-0x320` and tail-calls the destructor `f_70006ba71c` | I |
| `0x70006ba78c` | deleting destructor calling `f_70006ba71c` then free | I |
| `0x70006ba7b0` | deleting destructor for adjusted base pointer, frees | I |
| `0x70006ba7d8` | copies pointer from `+0x5f8` into out slot | I |
| `0x70006ba808` | same `+0x5f8` pointer copy helper | I |
| `0x70006ba838` | checks nested pointers of `+0xa80` singleton for null | I |
| `0x70006ba860` | vtable slot 2: lazily allocates the `0xbb0`-byte sit-tree object (FESitchTree.sit) at `+0xa80` | C |
| `0x70006ba910` | large virtual method allocating and freeing arrays | I |
| `0x70006bc3f4` | returns int field from singleton chain `+0xa80` | I |
| `0x70006bc46c` | reads int from `+0xa80` chain into out | I |
| `0x70006bc53c` | getter int `+0x160` through singleton `+0x600` | I |
| `0x70006bc560` | getter byte `+0x272` through singleton `+0x600` | I |
| `0x70006bc580` | clamps singleton `+0x778` int minus 3 into 8 | I |
| `0x70006bc5a0` | reads `+0xf60` int combined with `+0xa80` lookup | I |
| `0x70006bc640` | getter extracting rotated bits from `+0x600` record | I |
| `0x70006bc6c8` | getter for `+0x600` record via `f_70006b3c50` | I |
| `0x70006bc72c` | getter byte `+0x273` through singleton `+0x600` | I |
| `0x70006bc74c` | reads `+0xa80` singleton member into out | I |
| `0x70006bc7b4` | stores low byte of `f_7000443c04` result | I |
| `0x70006bc7dc` | getter int `+0x150` through singleton `+0x600` | I |
| `0x70006bc800` | getter `+0x600` via `f_7000651f98` with `f_70018263f8` fallback | I |
| `0x70006bc8a8` | getter int `+0x12c` through singleton `+0x600` | I |
| `0x70006bc8cc` | getter int `+0xc` through singleton `+0x600` | I |
| `0x70006bc8f0` | stores low byte of `f_7000443c8c` result | I |
| `0x70006bc918` | stores low byte of `f_7000443cd0` result | I |
| `0x70006bc940` | stores low byte of `f_7000443d14` result | I |
| `0x70006bc968` | getter `+0x600` record with rotated bit extract | I |
| `0x70006bc9e8` | same rotated-bit getter via `f_700185be70` | I |
| `0x70006bca60` | getter `+0x600` calling `f_700040f860` | I |
| `0x70006bcadc` | calls `f_700044b304` with out slot, stores result | I |
| `0x70006bcb20` | getter `+0x600` via `f_700183bacc` | I |
| `0x70006bcb7c` | second `+0x600` getter via `f_700183bacc` | I |
| `0x70006bcbd4` | getter int `+0x160` through singleton `+0x600` | I |
| `0x70006bcbf8` | getter `+0x600` calling `f_70004ab140` | I |
| `0x70006bcc68` | getter byte `+0x27a` through singleton `+0x600` | I |
| `0x70006bcc88` | returns 1 after `f_70006ee5e0` side call | I |
| `0x70006bcd20` | reads `+0x5b0` int then overwrites out with 1 | I |
| `0x70006bcd34` | stores the constant 1 into the dword at `+0x0` | I |
| `0x70006bcd40` | getter byte `+0x194` through singleton `+0x600` | I |
| `0x70006bcd64` | getter `+0x600` calling `f_70004ab140` | I |
| `0x70006bcdd0` | selects `f_70006b8d0c` or `f_70006b8e88` with arg 3 | I |
| `0x70006bcebc` | selects `f_70006b8860` or `f_70006b8fa8` by flag | I |
| `0x70006bcfa8` | tests whether all 8 bits of result are set | I |
| `0x70006bcfe0` | calls `f_7001812c90` with `0xffff` limits, stores bit | I |
| `0x70006bd014` | calls `f_700044b304` then `f_700044b1e0` into out | I |
| `0x70006bd090` | same pair plus `f_700065c26c` conversion | I |
| `0x70006bd140` | returns 1 with `f_70006ee5e0` side effect | I |
| `0x70006bd1dc` | getter `+0x600` via `f_700181adb8` and `f_7001862594` | I |
| `0x70006bd268` | indexed getter byte `+0x49a` through `+0x600` | I |
| `0x70006bd2bc` | indexed getter byte `+0x4ee` through `+0x600` | I |
| `0x70006bd310` | getter `+0x600` via `f_700181ab84` and `f_7001862594` | I |
| `0x70006bd3a0` | container lookup by byte key at `+0xda0` | I |
| `0x70006bd420` | same `+0xda0` lookup, zeroes out slot first | I |
| `0x70006bd4a0` | getter `+0x600` calling `f_70006b7f54` | I |
| `0x70006bd510` | getter byte `+0x278` through singleton `+0x600` | I |
| `0x70006bd530` | `f_700044b304` and `f_700044b1e0` pair with `f_700183eafc` | I |
| `0x70006bd5ac` | same pair plus `f_700065c26c` conversion | I |
| `0x70006bd65c` | combines `f_70006b8860` and `f_70006b9048` for `+0xa80` | I |
| `0x70006bd720` | getter `+0x600` via `f_7001862710` | I |
| `0x70006bd7b4` | passes int key and cleared byte slot to `f_700040f264` | I |
| `0x70006bd7ec` | container lookup by byte key at `+0xda0` | I |
| `0x70006bd86c` | getter `+0x600` via `f_7001862710` | I |
| `0x70006bd8fc` | getter `+0x600` with `f_70006ec4d8` transform | I |
| `0x70006bd9c4` | getter `+0x600` calling `f_7000455668` | I |
| `0x70006bda1c` | container lookup by byte key at `+0xda0` | I |
| `0x70006bda9c` | stores result of `f_7001824b74`(0xd) into out | I |
| `0x70006bdac4` | two-instruction setter: stores the caller's `x8` into the dword at `+0x0` | I |
| `0x70006bdad0` | same 0x0 setter for the neighbouring class: `ST32[x0+0x0]` = `x8`, 12 bytes | I |
| `0x70006bdadc` | stores `f_70004393e0` result into out int | I |
| `0x70006bdb00` | calls `f_700043b2d8` with key `0x13` on stack slot | I |
| `0x70006bdb80` | getter byte `+0x275` through singleton `+0x600` | I |
| `0x70006bdba0` | getter byte `+0x276` through singleton `+0x600` | I |
| `0x70006bdbc0` | getter `+0x600` calling `f_7000455668` | I |
| `0x70006bdc18` | combines `f_7001860228` and `f_7001860324` through `+0x600` | I |
| `0x70006bdd3c` | larger combine of the same `+0x600` getters | I |
| `0x70006bdeb8` | getter int `+0x138` through singleton `+0x600` | I |
| `0x70006bdedc` | getter int `+0x140` through singleton `+0x600` | I |
| `0x70006bdf00` | getter int `+0x13c` through singleton `+0x600` | I |
| `0x70006bdf24` | getter word `+0x26c` through singleton `+0x600` | I |
| `0x70006bdf48` | getter int `+0x148` through singleton `+0x600` | I |
| `0x70006bdf6c` | getter `+0x600` with `f_70006ec4d8` transformation | I |
| `0x70006be054` | getter `+0x600` via `f_7000766a10` with bit extract | I |
| `0x70006be0d0` | returns `f_7001824f80` of `+0xda8` object as 16-bit | I |
| `0x70006be124` | getter `+0x600` with `f_700074554c` conversion | I |
| `0x70006be19c` | getter byte `+0x279` through singleton `+0x600` | I |
| `0x70006be1bc` | sign-extends low byte of `f_7000424ee8` result | I |
| `0x70006be1e4` | getter byte `+0x271` through singleton `+0x600` | I |
| `0x70006be204` | combines `+0xa80` record via `f_70006b3c50` and `f_7000663cb4` | I |
| `0x70006be278` | composite lookup keyed by `x1` int and `x2` byte | I |
| `0x70006be31c` | getter `+0x600` via `f_70007677fc` | I |
| `0x70006be370` | getter `+0xa80` via `f_70006b3c50` and `f_7000663cb4` | I |
| `0x70006be3f4` | stores low byte of `f_700043e63c`(5) result | I |
| `0x70006be420` | clears result then reads pointer at `+0x350` via `f_70018260f0` | I |
| `0x70006be464` | calls `f_70007695f8` and stores low bit of result | I |
| `0x70006be48c` | guards child at this`+0x600` then calls `f_700074554c` and `f_7000767844` | I |
| `0x70006be558` | guards child at this`+0x600` then calls `f_7000455668` | I |
| `0x70006be5b4` | guarded getter via `+0x600` calling `f_7000455668`, `f_700181a7e8`, `f_700077fd00` | I |
| `0x70006be6f8` | reads child at `+0xa80` then calls `f_70006df2d0` | I |
| `0x70006be78c` | double-guarded getter through child pointer at this`+0x600` | I |
| `0x70006be7dc` | reads `+0xa80` child, calls `f_70006b3c50` and `f_7000663cb4` | I |
| `0x70006be860` | returns dword field `+0x164` of child at this`+0x600` | I |
| `0x70006be884` | calls `f_7001812190` with two stack pointers and `0xffff` | I |
| `0x70006be8c4` | calls `f_7001812190` with stack pair and `0xffff`, stores result | I |
| `0x70006be904` | calls `f_7001812590` with two `0xffff` arguments | I |
| `0x70006be930` | returns byte field `+0x27c` of child at this`+0x600` | I |
| `0x70006be950` | returns byte field `+0x27d` of child at this`+0x600` | I |
| `0x70006be970` | returns byte field `+0x27e` of child at this`+0x600` | I |
| `0x70006be990` | returns byte field `+0x27f` of child at this`+0x600` | I |
| `0x70006be9b0` | indexes dword table `+0x100` by argument byte minus 8 | I |
| `0x70006be9e4` | indexes dword table `+0x100` by argument byte minus 8 | I |
| `0x70006bea18` | returns dword field `+0x168` of child at this`+0x600` | I |
| `0x70006bea3c` | reads `+0xa80` child, calls `f_70006db9fc`, stores low bit | I |
| `0x70006bea9c` | returns byte field `+0x282` of child at this`+0x600` | I |
| `0x70006beabc` | returns byte field `+0x283` of child at this`+0x600` | I |
| `0x70006beadc` | returns byte field `+0x284` of child at this`+0x600` | I |
| `0x70006beafc` | guarded getter through `+0xa80` child calling `f_70006ec4d8` | I |
| `0x70006beba8` | guarded getter through `+0xa80` child calling `f_70006ec4d8` | I |
| `0x70006bec54` | calls `f_700043e210`(value, 0), stores low bit | I |
| `0x70006bec84` | calls `f_700043e0d0`(value), stores low bit | I |
| `0x70006becb0` | calls `f_70003fed6c`(value), stores low bit | I |
| `0x70006becdc` | guarded getter calling `f_70004374d4` and `f_7000663a20` | I |
| `0x70006bed58` | guarded getter calling `f_70006b3c50`, `f_70004374d4`, `f_7000663a20` | I |
| `0x70006bedc8` | returns dword field `+0x144` of child at this`+0x600` | I |
| `0x70006bedec` | returns dword field `+0x25c` of child at this`+0x600` | I |
| `0x70006bee10` | returns dword field `+0x130` of child at this`+0x600` | I |
| `0x70006bee34` | returns dword field `+0x124` of child at this`+0x600` | I |
| `0x70006bee58` | returns byte field `+0x277` of child at this`+0x600` | I |
| `0x70006bee78` | returns byte field `+0x274` of child at this`+0x600` | I |
| `0x70006bee98` | calls `f_700043e210`(value, 1), stores low bit | I |
| `0x70006beec8` | guarded getter via `+0x600` calling `f_700181ab84` and `f_7001862710` | I |
| `0x70006befb0` | double-guarded read at `+0x600`, then calls `f_7000767960` | I |
| `0x70006bf008` | returns dword field `+0x154` of child at this`+0x600` | I |
| `0x70006bf02c` | guarded getter calling `f_70006ee5e0` and `f_70018263f8`, defaults 1 | I |
| `0x70006bf0c8` | calls `f_70006c67e0` and tests low bit of result | I |
| `0x70006bf124` | calls `f_70003fddc4`, stores low 16 bits | I |
| `0x70006bf150` | returns byte field `+0x280` of child at this`+0x600` | I |
| `0x70006bf170` | returns byte field `+0x285` of child at this`+0x600` | I |
| `0x70006bf190` | returns byte field `+0x281` of child at this`+0x600` | I |
| `0x70006bf1b0` | reads `+0xa80` child, calls `f_70006e2b10` | I |
| `0x70006bf22c` | double-guarded getter through child pointer at this`+0x600` | I |
| `0x70006bf27c` | double-guarded read via `f_70018450e8`, defaults zero | I |
| `0x70006bf2d0` | returns byte field `+0x286` of child at this`+0x600` | I |
| `0x70006bf2f0` | returns 16-bit value at `+0x5e0` plus one | I |
| `0x70006bf308` | guarded getter through `+0x600` via `f_70018450e8` | I |
| `0x70006bf360` | large guarded getter over `+0xa80` calling `f_70006b3c90` and `f_70006b9ce8` | I |
| `0x70006bf4c0` | reads `+0xda8` child, else calls `f_70018263f8` | I |
| `0x70006bf500` | returns byte field `+0x287` of child at this`+0x600` | I |
| `0x70006bf520` | double-guarded getter through child at this`+0x600` | I |
| `0x70006bf578` | double-guarded read calling `f_7001843da0` and `f_700183bb94` | I |
| `0x70006bf5d8` | guarded call `f_70006abb1c` on child at `+0x600` | I |
| `0x70006bf61c` | returns byte field `+0x2fc` | I |
| `0x70006bf630` | calls `f_70006c67e0` with stack out-param, tests low bit | I |
| `0x70006bf670` | calls `f_70003fedc0`, stores low bit | I |
| `0x70006bf698` | calls `f_70003fd848`, stores low bit | I |
| `0x70006bf6c0` | calls `f_70003ff01c` and maps result offset by `0x87` | I |
| `0x70006bf6f8` | calls `f_70003ff01c` then `f_70003fdc78`, stores low bit | I |
| `0x70006bf724` | walks child pointer chain from `+0xa80`, calls `f_7000406340` | I |
| `0x70006bf7b0` | returns byte field `+0xe12` | I |
| `0x70006bf7c4` | returns field `+0xe98` clamped to four | I |
| `0x70006bf7e4` | calls `f_7000467bb0`, stores low byte | I |
| `0x70006bf80c` | calls `f_7000467690` with stack out-param, stores result | I |
| `0x70006bf850` | returns byte field `+0x195` of child at this`+0x600` | I |
| `0x70006bf874` | returns byte field `+0x196` of child at this`+0x600` | I |
| `0x70006bf898` | guarded getter calling `f_70006ec4d8` and `f_700077a0e4` | I |
| `0x70006bf968` | calls `f_700040a9d4`, stores low byte | I |
| `0x70006bf994` | guarded getter calling `f_70006ec4d8` and `f_70018263f8` | I |
| `0x70006bfa64` | returns dword field `+0x134` of child at this`+0x600` | I |
| `0x70006bfa88` | reads `+0xa80` child, calls `f_70003fe8a8` | I |
| `0x70006bfb00` | branches on argument 2 or 1 to `f_70003feea4` or `f_70003fef3c` | I |
| `0x70006bfb54` | calls `f_700043e75c`, stores low byte | I |
| `0x70006bfb7c` | calls `f_700041a700`, stores result | I |
| `0x70006bfba0` | calls `f_700041a86c`, stores low byte | I |
| `0x70006bfbc8` | calls `f_700041a748`, stores low 16 bits | I |
| `0x70006bfbf0` | calls `f_700041b36c` with two int args, stores low bit | I |
| `0x70006bfc20` | calls `f_700041f218`(arg+6, arg2), stores low byte | I |
| `0x70006bfc54` | calls `f_70004212ac`(arg+6, arg2), stores low bit | I |
| `0x70006bfc88` | indexes byte table `+0x1c5` by argument minus 2 | I |
| `0x70006bfcd0` | branches on key, extracts 7-bit field at `+0x84` | I |
| `0x70006bfd38` | calls `f_70003fe8f0` or `f_700040fa90`, stores byte | I |
| `0x70006bfd80` | reads `+0xa80` child, calls `f_70006587a8` | I |
| `0x70006bfe00` | calls `f_700042a840` with three int args and zero | I |
| `0x70006bfe38` | guarded getter calling `f_70006ed220` and `f_70006ec4d8` | I |
| `0x70006bff20` | indexes byte table `+0x418` by argument and `0xfe` | I |
| `0x70006bff6c` | indexes byte table `+0x426` by argument and `0xfe` | I |
| `0x70006bffc0` | hash lookup at `+0xda0` via `f_700181c7f8` with byte key | I |

</details>
<details>
<summary><code>0x70006c0000</code> to <code>0x70006fffff</code> · 1,070 functions</summary>

| Address | Role | Tag |
|---|---|---|
| `0x70006c0058` | hash lookup at `+0xda0` with byte and int keys | I |
| `0x70006c00e0` | returns byte `+0x1cd` indexed by the two int arguments | I |
| `0x70006c0128` | guarded call `f_70007108d0` on child at `+0x600` | I |
| `0x70006c016c` | returns byte field `+0x27b` of child at this`+0x600` | I |
| `0x70006c018c` | guarded call `f_70006aba54` on child at `+0x600` | I |
| `0x70006c01d0` | calls `f_700043e7e0`, stores low byte | I |
| `0x70006c01f8` | calls `f_700042a840` with three int args, stores zero | I |
| `0x70006c022c` | compares floats at `+0x450` and `+0x4a0`, returns `+0x454` | I |
| `0x70006c0390` | guarded getter calling `f_700185bf90` and `f_700185bf80` | I |
| `0x70006c0430` | indexes byte table `+0x51e` by argument and `0xfe` | I |
| `0x70006c0484` | calls `f_700042c610` with three int args, stores result | I |
| `0x70006c04bc` | calls `f_700043e63c`(4), returns whether result is `0x63` | I |
| `0x70006c04f0` | double-guarded read calling `f_7001843da0` and `f_700183bb44` | I |
| `0x70006c0550` | calls `f_700042c610`, then stores zero | I |
| `0x70006c0584` | if argument is 6 calls `f_700041f7f0` else `f_700041dae0` | I |
| `0x70006c05d0` | reads `+0xa80` child, calls `f_7000def844` and `f_700043f22c` | I |
| `0x70006c0698` | for argument up to 0xa calls `f_7000def844`, `f_700043f22c` | I |
| `0x70006c06e8` | indexes byte table `+0x296` by argument minus 2 | I |
| `0x70006c0718` | double-guarded call to `f_700040f390` | I |
| `0x70006c075c` | reads `+0xa80` child, calls `f_70006b7f54` and `f_700183e8e0` | I |
| `0x70006c0854` | reads `+0xa80` child, calls `f_70006b7f54` and `f_700183e8e0` | I |
| `0x70006c0948` | reads `+0xa80` child, calls `f_70006b7f54` and `f_700183eafc` | I |
| `0x70006c0a40` | reads `+0xa80` child, calls `f_70006b7f54` and `f_700183eafc` | I |
| `0x70006c0b34` | large `+0xa80` dispatch calling six f_70006e5xxx and f_70006e6xxx helpers | I |
| `0x70006c1240` | large `+0xa80` dispatch calling `f_70006e8350` through `f_70006e85f8` | I |
| `0x70006c1448` | reads `+0xa80` child, calls `f_7001843da0` and `f_700183bb94` | I |
| `0x70006c1510` | guarded read through `+0x600` calling `f_7001843da0` and `f_700183bb94` | I |
| `0x70006c15b8` | guarded read through `+0x600` calling `f_700040f21c` | I |
| `0x70006c1648` | calls `f_70006d69a0`, stores low bit | I |
| `0x70006c1674` | calls `f_70004082d0`, returns whether result is 9 | I |
| `0x70006c16a4` | combines `f_700041b36c` and `f_70004210f8` from int args | I |
| `0x70006c1728` | calls `f_700041ed94`, stores result | I |
| `0x70006c174c` | if argument non-negative calls `f_700041ee20` | I |
| `0x70006c1780` | double-guarded read through child at this`+0x600` | I |
| `0x70006c17d4` | rotates a value by 9 to test pointer bits, calls `f_7000663a20` | I |
| `0x70006c1858` | guarded call `f_70006b3c50` and `f_7000663a20` at `+0x600` | I |
| `0x70006c18b8` | indexes byte table `+0x1f2` by argument and `0xfc` | I |
| `0x70006c1908` | guarded `+0xa80` query via six f_7001859xxx helpers | I |
| `0x70006c1a6c` | guarded `+0xa80` query calling `f_7001859f80` and `f_70006b7f54` | I |
| `0x70006c1bb4` | guarded `+0xa80` query via six f_7001859xxx helpers | I |
| `0x70006c1d18` | guarded `+0xa80` query calling `f_7001859fc0` and `f_70006b7f54` | I |
| `0x70006c1e60` | indexes byte table `+0x242` by argument through `+0xa80` child | I |
| `0x70006c1e94` | calls `f_7000443c48`, stores low byte | I |
| `0x70006c1ebc` | returns dword field `+0x14c` of child at this`+0x600` | I |
| `0x70006c1ee0` | calls `f_700042a700`, sign-extends low byte | I |
| `0x70006c1f0c` | large guarded dispatch calling six f_70006e5xxx and f_70006e6xxx helpers | I |
| `0x70006c2144` | returns byte field `+0xf93` | I |
| `0x70006c2158` | guarded dispatch calling six f_70006e83xx and f_70006e86ax helpers | I |
| `0x70006c2218` | calls `f_70006cda04` with stack out-param, tests low bit | I |
| `0x70006c225c` | calls `f_7000443d58`, stores low byte | I |
| `0x70006c2284` | double-guarded getter through child at this`+0x600` | I |
| `0x70006c22d8` | double-guarded read through this`+0x600`, defaults zero | I |
| `0x70006c2328` | double-guarded call to `f_700040f9c0` | I |
| `0x70006c2370` | double-guarded read calling `f_700040f9c0`, 13 more ops | I |
| `0x70006c23d8` | guarded read through `+0x600` calling `f_70018450e8` | I |
| `0x70006c2488` | calls `f_70003fef88`, stores low bit | I |
| `0x70006c24b0` | indexes dword table `+0xb40` by argument and `0xfe` | I |
| `0x70006c24f8` | guarded `+0x600` query calling `f_70006e948c` and `f_700183e8e0` | I |
| `0x70006c25dc` | guarded query calling `f_70006e948c` and `f_700065e9e4` | I |
| `0x70006c2688` | guarded query calling `f_70006e959c` and `f_700183eafc` | I |
| `0x70006c276c` | if argument non-zero calls `f_70003fe938` else `f_700040fa04` | I |
| `0x70006c27b0` | returns dword field `+0x18c` of child at this`+0x600` | I |
| `0x70006c27d4` | guarded query calling `f_70006e959c` and `f_700065eadc` | I |
| `0x70006c2880` | combines `f_70004210f8`, `f_700041fa3c`, `f_7000420c0c` from args | I |
| `0x70006c28ec` | reads pointer at `+0x350` when `f_7001825e40` true | I |
| `0x70006c2950` | one-line setter: writes the caller's `x8` into the first dword of the object | I |
| `0x70006c295c` | calls `f_7001824b74`(`0x13`), returns whether result is 4 | I |
| `0x70006c2990` | calls `f_7001824b74`(`0x13`), returns whether result is 3 | I |
| `0x70006c29c4` | guards child at `+0xb88` then reads through it | I |
| `0x70006c2a20` | reads `+0xb88` inside `+0xa80` child via `f_70018450e8` | I |
| `0x70006c2ac0` | guards `+0xb88` child, calls `f_7001843da0` and `f_700183bb94` | I |
| `0x70006c2b18` | returns byte field `+0xba0` of child at this`+0x600` | I |
| `0x70006c2b38` | guarded call `f_70006abc34` on child at `+0x600` | I |
| `0x70006c2b7c` | indexes byte table `+0x60a` by argument and `0xfe` | I |
| `0x70006c2bc8` | two-byte-key property lookup via `f_700181c7f8` and `f_700184aca0` | I |
| `0x70006c2c70` | guarded call `f_700040ffdc` on child at `+0x600` | I |
| `0x70006c2cc0` | large `+0xa80` getter calling `f_70006b3c50` and `f_700184e4bc` | I |
| `0x70006c2e44` | two-byte-key property lookup via `f_700181c7f8` and `f_70004ab140` | I |
| `0x70006c2ef0` | two-byte-key lookup via `f_700181c7f8`, query via `f_70006ea7bc` | I |
| `0x70006c301c` | three-byte-key lookup via `f_700181c7f8`, value via `f_700183e8e0` | I |
| `0x70006c30c4` | layout stub: stores `x8` into the object's first dword, nothing else | I |
| `0x70006c30d0` | 12-byte setter: `ST32[x0+0x0]` = `x8`, no branches or calls | I |
| `0x70006c30dc` | third of the identical 0x0 setters: stores `x8` at `+0x0` | I |
| `0x70006c30e8` | returns xor-1 of rotated 16-bit field `+0x410` indexed by argument | I |
| `0x70006c3128` | indexed guarded read calling `f_700181a81c` and `f_7001843da0` | I |
| `0x70006c31c0` | indexes byte table `+0x61c` by argument and `0xfe` | I |
| `0x70006c3210` | indexes byte table `+0x61c` by argument and `0xfe` | I |
| `0x70006c3260` | hash lookup at `+0xda0` via `f_700181c8f8` with byte key | I |
| `0x70006c32c4` | hash lookup at `+0xda0` via `f_700181c8f8` with stack out-param | I |
| `0x70006c331c` | if argument is 1 calls `f_700076ba2c` else `f_700076b9e8` | I |
| `0x70006c3370` | if argument is 1 calls `f_700076b9e8` else `f_700076ba2c` | I |
| `0x70006c33c4` | hash lookup at `+0xda0` with key 1, then `f_700185bcf0` | I |
| `0x70006c344c` | hash lookup at `+0xda0` with two byte keys via `f_7000767820` | I |
| `0x70006c34b4` | hash lookup at `+0xda0` with byte key via `f_7000768334` | I |
| `0x70006c3520` | indexes byte table `+0x46a` by argument minus 1 | I |
| `0x70006c3554` | indexes byte table `+0x644` by argument low byte | I |
| `0x70006c358c` | hash lookup at `+0xda0` with byte key via `f_7000768334` | I |
| `0x70006c35f0` | calls `f_700076b9a4`, stores low byte | I |
| `0x70006c3618` | indexes 16-bit table `+0x3c0` by argument and `0xfe` | I |
| `0x70006c366c` | indexes 16-bit table `+0x3c0` by argument and `0xfe` | I |
| `0x70006c36c0` | indexes 16-bit table `+0x3e8` by argument and `0xfe` | I |
| `0x70006c3714` | hash lookup at `+0xda0` with two byte keys via `f_700183eafc` | I |
| `0x70006c37a0` | indexes dword table `+0x648` by argument and `0xfe` | I |
| `0x70006c37f4` | hash lookup at `+0xda0`, parses result text with atof | C |
| `0x70006c38ac` | indexes dword table `+0x9f8` by argument and `0xfe` | I |
| `0x70006c38f8` | uses `f_7001824b74`(`0x14`) and hash lookup via `f_70007697c4` | I |
| `0x70006c39ac` | returns byte `+0x494` indexed by the two int arguments | I |
| `0x70006c39f4` | indexes byte table `+0x46c` by argument and `0xfe` | I |
| `0x70006c3a48` | indexes byte table `+0x46c` by argument and `0xfe` | I |
| `0x70006c3a9c` | hash lookup at `+0xda0`, then `f_70006ba464` and `f_70006ba3c4` | I |
| `0x70006c3b20` | hash lookup at `+0xda0` via `f_700181c8f8` with stack out-param | I |
| `0x70006c3b6c` | initializes presentation state, calls `f_70000a7f40` and four helpers, returns 0xb | I |
| `0x70006c3c84` | reads byte at `+0x4ca` indexed by arg through pointer at `+0x600` | I |
| `0x70006c3cc0` | reads byte at `+0x4ce` indexed by arg through `+0x600` pointer | I |
| `0x70006c3cfc` | reads 16-bit value at `+0x414` indexed by arg | I |
| `0x70006c3d34` | reads byte at `+0x4d0` indexed by arg | I |
| `0x70006c3d70` | reads byte at `+0x498` indexed by arg | I |
| `0x70006c3da8` | reads byte at `+0x4d2` indexed by arg | I |
| `0x70006c3de4` | reads byte at `+0x4d4` indexed by arg | I |
| `0x70006c3e30` | reads a byte argument and forwards it to `f_700181c8f8` with helpers | I |
| `0x70006c3fa8` | reads three byte args and calls `f_700181c7f8` and `f_70006b7f54` | I |
| `0x70006c4054` | compares byte arg with `0x1e` then calls `f_70004ab140` | I |
| `0x70006c40fc` | compares byte arg with `0x60` then calls `f_700183eafc` | I |
| `0x70006c4194` | compares byte arg with `0x60`, calls `f_70006b7f54` and `f_700183eafc` | I |
| `0x70006c4230` | reads three int args, calls `f_7001834ac0` and `f_70006d6b04` | I |
| `0x70006c431c` | reads three int args, calls `f_7001834ac0` then `f_70006d6b04` | I |
| `0x70006c440c` | reads byte at `+0x4cb` indexed by arg | I |
| `0x70006c4448` | walks object at `+0xa80`, calls `f_70018450e8`, returns 0xb | I |
| `0x70006c46bc` | walks object at `+0xa80`, calls `f_70018450e8`, returns 0xb | I |
| `0x70006c4930` | reads byte at `+0x197` indexed by arg | I |
| `0x70006c496c` | checks pointers under `+0x600` then calls `f_7001860228` and `f_7001860324` | I |
| `0x70006c4a38` | loads pointer at `+0x600` and calls `f_70006b56c0` | I |
| `0x70006c4ab0` | tests state flag then calls `f_700043b308` and `f_7000452c5c` | I |
| `0x70006c4c0c` | reads 32-bit field at `+0x15c` | I |
| `0x70006c4c30` | checks `+0x600` pointer then calls `f_700074554c` and scene helpers | I |
| `0x70006c4d54` | calls `f_70003ff400` with int arg, stores zero result | I |
| `0x70006c4d7c` | guards two pointers at `+0x600` then calls `f_70018450e8` | I |
| `0x70006c4dd0` | range-checks (arg-1)<=7 then calls `f_7000405808` | I |
| `0x70006c4ec8` | clamps `f_70004082d0` result into 0..7 range | I |
| `0x70006c4f10` | loops index `0x87` upward calling `f_700040a9d4` and `f_70003fece0` | I |
| `0x70006c4fb0` | loads pointer at `+0x600` and calls `f_70007139f4` | I |
| `0x70006c4ff0` | loads pointer at `+0x600` and calls `f_7000713a20` | I |
| `0x70006c5044` | checks nested pointers at `+0x600` then calls `f_70018450e8` | I |
| `0x70006c5094` | resumes at saved `pc` and sets state word 4 | I |
| `0x70006c5128` | passes field `+0xb98` to `f_7000660b6c` | I |
| `0x70006c5168` | reads byte at `+0x1cb` indexed by arg | I |
| `0x70006c51a4` | checks nested pointers then calls `f_7001824b74` | I |
| `0x70006c526c` | reads 32-bit field at `+0x158` | I |
| `0x70006c5290` | reads `+0x600` pointer and forwards to `f_7000651f40` and `f_7000701f94` | I |
| `0x70006c539c` | passes pointer at `+0x600` to `f_70006b3c50` | I |
| `0x70006c53e8` | looks up key `0x40c2` in field `+0x6c0` via `f_700181a81c` | I |
| `0x70006c543c` | passes pointer at `+0x600` to `f_700079bfa0` | I |
| `0x70006c5480` | reads byte at `+0x1bf` indexed by arg minus 2 | I |
| `0x70006c54c8` | reads 32-bit field at `+0x128` | I |
| `0x70006c54ec` | returns field `+0x8` unless it equals minus one | I |
| `0x70006c5518` | walks `+0x600` pointer chain and calls `f_70018450e8` | I |
| `0x70006c5594` | returns `f_700040f21c` result masked to boolean | I |
| `0x70006c55bc` | allocates type 2 via `f_7001824b74` and calls `f_700076c200` | I |
| `0x70006c5650` | returns `+0xb90` only when value is at most 5 | I |
| `0x70006c567c` | returns `+0xb94` only when value is at most 1 | I |
| `0x70006c56a8` | reads 32-bit field at `+0xb9c` | I |
| `0x70006c56cc` | returns `f_700043f9b0` result as boolean | I |
| `0x70006c56f4` | allocates type 2 and calls `f_700076c200`, `f_700076f7b8` | I |
| `0x70006c5788` | reads byte at `+0x288` | I |
| `0x70006c57a8` | indexes pointer by arg-1 then reads first int | I |
| `0x70006c57e8` | indexes pointer by arg-2 then reads first int | I |
| `0x70006c582c` | sign-extends `f_7000437030` result from 16 bits | I |
| `0x70006c5854` | sign-extends `f_7000436f4c` result from 16 bits | I |
| `0x70006c587c` | sign-extends `f_7000436f98` result from 16 bits | I |
| `0x70006c58a4` | sign-extends `f_700043707c` result from 16 bits | I |
| `0x70006c58cc` | sign-extends `f_7000436fe4` result from 16 bits | I |
| `0x70006c58f4` | sign-extends `f_7000443d9c` result from 16 bits | I |
| `0x70006c591c` | passes int arg to `f_700043f430` and returns bit 0 | I |
| `0x70006c5948` | sign-extends byte result of `f_70003fec90` | I |
| `0x70006c5974` | returns `f_70003fee0c` result as boolean | I |
| `0x70006c599c` | compares `f_700045f498` result with `0xd06`, calls `f_700042fbf4` | I |
| `0x70006c59e0` | calls `f_7000430eec`, returns 1 when bit 0 set | I |
| `0x70006c5a14` | reads byte at `+0x295` | I |
| `0x70006c5a34` | passes pointer at `+0x600` to `f_70006e8edc` | I |
| `0x70006c5a80` | checks pointer chain then calls `f_7000767580` | I |
| `0x70006c5aec` | indexes byte by arg-2 and returns it | I |
| `0x70006c5b3c` | looks up key `0xd06` in map at `+0x760` then reads it | I |
| `0x70006c5bfc` | calls `f_70003ff400` with 5 and returns zero | I |
| `0x70006c5c24` | maps state byte `+0x28c` to value 6 or 7 | I |
| `0x70006c5cb0` | indexes int array by arg-2 and returns element | I |
| `0x70006c5d00` | reads byte `+0x289`, returns `0xfe` default | I |
| `0x70006c5d20` | sets the object's first dword to the sentinel `0xfe` | I |
| `0x70006c5d2c` | writes the `0xfe` sentinel into the dword at `+0x0` (invalid-id marker) | I |
| `0x70006c5d38` | 12-byte constant setter: `ST32[x0+0x0]` = `0xfe` | I |
| `0x70006c5d44` | calls `f_70000a9f50` with 1 and stores result | I |
| `0x70006c5d70` | lazily builds object at `+0xda8`, returns `0xfe` default | I |
| `0x70006c5db4` | another `0xfe` sentinel store at `+0x0` (12 bytes) | I |
| `0x70006c5dc0` | stores `0xfe` into the first dword of the object | I |
| `0x70006c5dcc` | sentinel initialiser: writes `0xfe` at `+0x0` | I |
| `0x70006c5dd8` | same `0xfe` store at `+0x0`, one of the run of constant setters | I |
| `0x70006c5de4` | reads byte at `+0x28a` | I |
| `0x70006c5e04` | tests flag at `+0x998+0x44` then calls `f_700066cc70` | I |
| `0x70006c5e74` | checks nested pointers at `+0x600` then calls `f_70018450e8` | I |
| `0x70006c5ec8` | reads byte at `+0x28b` | I |
| `0x70006c5ee8` | reads byte at `+0x193` | I |
| `0x70006c5f0c` | indexes byte at `+0x1d1` by arg minus `0x10` | I |
| `0x70006c5f40` | walks two `+0x600` pointers, returns `0xfe` default | I |
| `0x70006c5f98` | writes `0xfe` into `+0x0` (12 bytes, no branches) | I |
| `0x70006c5fa4` | 12-byte `0xfe` initialiser for the class's first dword | I |
| `0x70006c5fb0` | reads byte at `+0x293` | I |
| `0x70006c5fd0` | returns `f_700040cda4` result | I |
| `0x70006c5ff4` | returns `f_70003fde14` result as boolean | I |
| `0x70006c601c` | indexes byte at `+0x1e2` by arg minus 0xf | I |
| `0x70006c6050` | gated by `f_70003fde14`, calls `f_7000405fe8` and `f_7000406b30` | I |
| `0x70006c6194` | sign-extends `f_70004370c8` result from 16 bits | I |
| `0x70006c61bc` | indexes byte at `+0x1b9` by arg minus 2 | I |
| `0x70006c6204` | reads byte at `+0x294` | I |
| `0x70006c6224` | reads byte at `+0x608` | I |
| `0x70006c6238` | empty function, 5 lines: prologue and return only; vtable slot 11 override | I |
| `0x70006c623c` | destroys object at `+0x600` via `f_70006df2cc` and frees it | I |
| `0x70006c6278` | stores pending id at `+0x4a0` and runs step `f_70018c4830` | I |
| `0x70006c6380` | scans table at `+0x454` for entry matching `+0x450` | I |
| `0x70006c64a4` | maps arg to 24-bit id and tail-calls `f_70006c6278` | I |
| `0x70006c65c0` | thunk: tails `f_70006c6278` with presentation id `0x31bf6` and `x2` = `x1` | I |
| `0x70006c65d0` | thunk: tails `f_70006c6278` with presentation id `0x32151` and `x2` = `x1` | I |
| `0x70006c65e0` | thunk: calls `f_70006c6278` with id `0x32151` and the constant `x2` = `0x13` | I |
| `0x70006c65f0` | stores arg at `+0xb88` then calls `f_70018c16b0` and `f_70006c6278` | I |
| `0x70006c6684` | releases object at `+0xa80` then tail-calls `f_70006c6278` | I |
| `0x70006c66c4` | thunk: presentation id `0xc6878`, `x2` = `x1`, tail `f_70006c6278` | I |
| `0x70006c66d4` | thunk: presentation id `0xe4a30` with `x2` = 0, tail `f_70006c6278` | I |
| `0x70006c66e4` | thunk: presentation id `0xe51ca`, `x2` = `x1`, tail `f_70006c6278` | I |
| `0x70006c66f4` | builds pointer pair `+0x4f8` and `+0x6b0`, stores backreference | I |
| `0x70006c6734` | destructor: releases `+0x10` object, frees, tails `f_700177df60` | I |
| `0x70006c678c` | vtable slot 0: adjusts this by `-0x8` and tail-calls the destructor `f_70006c6734` | I |
| `0x70006c6794` | calls destructor `f_70006c6734` then frees this | I |
| `0x70006c67b8` | adjusts this by -8, calls `f_70006c6734`, frees | I |
| `0x70006c67e0` | copies pointer from `+0x6c0` into caller out slot | I |
| `0x70006c6810` | vtable slot 15: copies the `DialogSceneFE`.dsd path (max `0xff`) into `+0x6c8` and allocates a `0x68`-byt... | C |
| `0x70006c6878` | destroys object at `+0x10` with `f_700178a5a4` | I |
| `0x70006c68b0` | vtable slot 17: returns 0 when the `+0x20` scene's `+0x50` flag is set, else tests `f_70017897dc` again... | I |
| `0x70006c6990` | formats bytes at `+0x34c`..`+0x34e` with `std::to_string` | C |
| `0x70006c6bdc` | reads pointer at `+0x20` then runs long per-entry loop | I |
| `0x70006c6c00` | vtable slot 26: collects the `+0x58` entries of the scene at `+0x20` into the result through `f_70006c`... | I |
| `0x70006c6ca0` | vtable slot 27: queries global `0x13` and then rebuilds the dialog/camera list with `f_70018c16b0` | I |
| `0x70006c6ed0` | vtable slot 28: returns the first `+0x58` list entry, 0 when the `+0x20` scene or its flag is missing | I |
| `0x70006c6f84` | vtable slot 5: dispatches the virtual at `+0x1b8`, then clears the bytes at `+0x34c` and `+0x34e` | I |
| `0x70006c6fc0` | vtable slot 6: if `f_70006cda04` succeeds and the `+0x10` member exists, calls `f_70006ce7f0` on it | I |
| `0x70006c6ff8` | vtable slot 8: when the `+0x170` flag is set, runs the "Exit" helper and stores its result at `+0x174` | C |
| `0x70006c703c` | vtable slot 9: runs the "Complete Alt" action `f_70006ce88c`, the Exit helpers, then dispatches the... | C |
| `0x70006c7108` | vtable slot 10: returns 0 only when the `+0x170` flag is set and the compared byte is non-zero, else 1 | I |
| `0x70006c7150` | vtable slot 32: maps the scene dword at `+0x20` (`0x8d`..`0x145`) to a presentation id through the `x1`/x... | I |
| `0x70006c7458` | vtable slot 38: reads the `+0xe00` object's `+0xb0` pointer and its `+0x4` dword via `f_7001795040` | I |
| `0x70006c74b0` | vtable slot 40: starts the background movie through the `PlayMovieBkgd` path `f_70004cc464` | C |
| `0x70006c7504` | vtable slot 41: stops the movie through `f_70004cc564` ("StopMovie") when the check passes | C |
| `0x70006c7534` | vtable slot 42: returns 1 when the `+0x170` flag is set and the `+0x8b4` byte is zero, otherwise 0 | I |
| `0x70006c757c` | vtable slot 43: forwards to the virtual at `+0xb8` of the `+0xe00` object with no extra arguments | I |
| `0x70006c75a0` | vtable slot 44: pure tail into `f_70019c68f0`; body is only the tail plus three trap sites | I |
| `0x70006c75b0` | vtable slot 45: walks the list whose `+0x20` flag is set, calling `f_70003f1ad8` per element | I |
| `0x70006c7660` | allocates category `0x13`, drives `f_70006c7bc0` and four helpers | I |
| `0x70006c7bc0` | large table builder calling `f_70004800f4` and `f_70006c9230` | I |
| `0x70006c9174` | empty unreachable stub, 5 lines: prologue and return only, no callers in the map | I |
| `0x70006c9178` | maps record type at `+0x10` to 6 or 9 | I |
| `0x70006c9230` | allocates type `0x13` then tail-calls `f_7000445e20` | I |
| `0x70006c9310` | grows vector at `+0x8` using operator new and `f_70006c9fe4` | I |
| `0x70006c9420` | rebuilds vector at `+0x8` with `f_70006c9518` team-league objects | C |
| `0x70006c9518` | writes the "`RTTSTeamLeague`" row with `league_id` and `calendar_date` | C |
| `0x70006c9904` | vtable slot 52: resolves the element at `+0x18` through `f_70018790e8` and classifies its first byte | I |
| `0x70006c9980` | vtable slot 47: takes the slot output at `+0x18`, checks `f_70006cda04`, then switches on the `+0x10` c... | I |
| `0x70006c9b58` | vtable slot 48: sets bit 2 of the byte at `x1+0x9` | I |
| `0x70006c9b68` | compares key at `+0x6c8` then parses value with atoi | C |
| `0x70006c9c68` | vtable slot 50: for `+0x10` codes `0x1c`..`0x26` it calls `f_70006ea800`/`f_70006ea80c` via `f_70006ba7d8` | I |
| `0x70006c9d20` | vtable slot 51: takes the slot output at `+0x18`, evaluates it with `f_70006c6380` and passes it to f... | I |
| `0x70006c9d7c` | vtable slot 14: builds the "`Camera Playlist %d : View %d`" / "`Camera View %d`" debug labels | C |
| `0x70006c9e48` | empty function, 5 lines: prologue and return only; vtable slot 7 override | I |
| `0x70006c9e4c` | empty override for vtable slot 18: no operations in the body | I |
| `0x70006c9e50` | empty override for vtable slot 19 (5 lines, 4 bytes) | I |
| `0x70006c9e54` | empty override for vtable slot 21 (5 lines, 4 bytes) | I |
| `0x70006c9e58` | vtable slot 22: returns the constant 1 | I |
| `0x70006c9e60` | empty override for vtable slot 23 (5 lines, 4 bytes) | I |
| `0x70006c9e64` | vtable slot 24: 7 lines / 8 bytes with no operations listed, a constant default override | I |
| `0x70006c9e6c` | vtable slot 25: returns the constant 5 | I |
| `0x70006c9e74` | vtable slot 33: returns 0 | I |
| `0x70006c9e7c` | vtable slot 34: returns 0 (7 lines) | I |
| `0x70006c9e84` | vtable slot 35: returns 0 | I |
| `0x70006c9e8c` | vtable slot 36: returns 0 | I |
| `0x70006c9e94` | empty override for vtable slot 37 | I |
| `0x70006c9e98` | vtable slot 39: returns the constant 1 | I |
| `0x70006c9ea0` | copies vector range with memcpy and memmove, tails `f_70018a38a0` | I |
| `0x70006c9fe4` | aborts through the libc++ "`vector`" length_error path with the text at `x0+0x4c0` | C |
| `0x70006ca000` | vtable slot 225: initialises the minigame block at `+0x6c8` (0.15 and 2.0 doubles) and calls f_7001... | C |
| `0x70006ca190` | large handler reading `+0x258` calling `f_70006ba7d8` and `f_70006c6380` | I |
| `0x70006ca9d8` | looks up map at `+0x760` and copies result to caller buffer | I |
| `0x70006cacec` | range-checks (`x0-0x8f`)<=`0xe1` then calls `f_700174c5a0` | I |
| `0x70006caf30` | range-checks (`x0-0xb0`)<=`0x28` then calls `f_700045f498` | I |
| `0x70006caff4` | indexes jump table at `+0x798` by id, tails `f_7001843bc4` | I |
| `0x70006cb030` | vtable slot 1: dispatches on the 2..0xb code in `x2` and runs the matching presentation loader | I |
| `0x70006cb390` | vtable slot 0: returns 0 | I |
| `0x70006cb398` | vtable slot 2: returns a null 64-bit value | I |
| `0x70006cb3a0` | vtable slot 3: returns a null 64-bit value | I |
| `0x70006cb3a8` | vtable slot 4: returns the float constant 0.0 in s0 | I |
| `0x70006cb3b0` | vtable slot 5: returns the float constant 1.0 (`0x3f800000`) in s0 | I |
| `0x70006cb3b8` | empty override for vtable slot 6 | I |
| `0x70006cb3bc` | empty override for vtable slot 7 | I |
| `0x70006cb3c0` | unreachable trap stub: three `rt_udf` sites, no operations (vtable slot 8) | I |
| `0x70006cb3d0` | vtable slot 226: initialises the `+0xd3c` block (0.7/0.15/32.0 doubles) and resets the `+0x420` member | I |
| `0x70006cb534` | clears `+0x3a0` and returns pointers `+0x740` and `+0xdd0` | I |
| `0x70006cb578` | loads `+0xa18` and `+0xa20` pointers, tails `f_700178dea8` | I |
| `0x70006cb59c` | vtable slot 0: adjusts this by `-0x8` and tail-calls the destructor `f_70006cb578` | I |
| `0x70006cb5a4` | calls `f_70006cb578` then frees this | I |
| `0x70006cb5c8` | adjusts this by -8, calls `f_70006cb578`, frees | I |
| `0x70006cb5f0` | guards `+0xa20` object then calls `f_7001c1fb20` on `+0xc80` | I |
| `0x70006cb618` | vtable slot 5: loads the presentation data files (SPresDataFE.spf, PresAudio_*.paf, `PresOsdEventD`... | C |
| `0x70006cb8b4` | on event `0x239` with id `0x36` copies int to `+0x3a8` | I |
| `0x70006cb8d4` | posts event `0x239` from `+0xa28` via `f_70005e69d0` | I |
| `0x70006cb9c0` | vtable slot 19: pure tail into `f_700178e160` | I |
| `0x70006cb9c4` | vtable slot 23: if the `+0xa50` object's first byte is set it calls `f_70012f3604`, then tails f_7001... | I |
| `0x70006cb9f8` | empty override for vtable slot 58 | I |
| `0x70006cb9fc` | empty override for vtable slot 59 | I |
| `0x70006cba00` | unreachable trap stub: three `rt_udf` sites, no operations (vtable slot 60) | I |
| `0x70006cba10` | vtable slot 55: walks items 0..`0x20`, calling `f_70017651d0`/`f_700176610c` and 8 virtuals per item | I |
| `0x70006cbb30` | vtable slot 56: the same 0..`0x20` item walk over a second table, with 67 elided ops per pass | I |
| `0x70006cbc4c` | vtable slot 171: maps the dword at `+0x4` (`0x46`..`0x52`) through a jump table, then calls `f_70005e6b40` | I |
| `0x70006cbd64` | vtable slot 177: forwards to the virtual at `+0x590` with the `+0x8` sub-object and zeroed `x2`/`x4` | I |
| `0x70006cbd80` | vtable slot 178: clamps the byte at `x1` between `x2` and `x3` and returns the difference | I |
| `0x70006cbe50` | vtable slot 206: computes `x3` = byte[`x1`+8] - word`[x1+0x24]` and dispatches the `+0x590` virtual | I |
| `0x70006cbed8` | vtable slot 154: checks `f_700178fb30`/`f_70004bc4f0`, marks the `+0xbbc` byte and calls `f_7001792e00` | I |
| `0x70006cc000` | vtable slot 115: formats the record id at `x1+0x4` through the "cras" formatter and calls `f_7001a3f180` | C |
| `0x70006cc07c` | vtable slot 116: the same id formatting and "cras" line, but calling `f_7001a3f7c4` | C |
| `0x70006cc0f8` | vtable slot 61: debug-prints the streaming/loaded presentation id, author line and sub-pres/canne... | C |
| `0x70006cc700` | vtable slot 4: returns the class-name string "`PresEngineBase`" held at this`+0xb79` | C |
| `0x70006cc70c` | vtable slot 6 setter: stores `x1` into the `+0x78` field | I |
| `0x70006cc714` | vtable slot 7 setter: stores `x1` into the `+0x88` field | I |
| `0x70006cc71c` | stores `x1` into the `+0x90` pointer field of the `PresEngineBase` object at `x0` (slot 8 setter) | I |
| `0x70006cc724` | stores `x1` into the `+0xa0` pointer field of the `PresEngineBase` object (slot 9 setter) | I |
| `0x70006cc72c` | stores `x1` into the `+0xa8` pointer field of the `PresEngineBase` object (slot 10 setter) | I |
| `0x70006cc734` | stores `x1` into the `+0xc8` pointer field of the `PresEngineBase` object (slot 11 setter) | I |
| `0x70006cc73c` | stores `x1` into the `+0x98` pointer field of the `PresEngineBase` object (slot 12 setter) | I |
| `0x70006cc744` | stores `x1` into the `+0xd0` pointer field of the `PresEngineBase` object (slot 13 setter) | I |
| `0x70006cc74c` | returns the pointer stored at `+0xd0` of the `PresEngineBase` object (slot 14 getter) | I |
| `0x70006cc754` | returns the pointer stored at `+0xa0`, the getter paired with the slot 9 setter | I |
| `0x70006cc75c` | returns integer 0: default virtual answer for slot 16, no memory touched | I |
| `0x70006cc764` | returns the pointer stored at `+0xa8`, the getter paired with the slot 10 setter | I |
| `0x70006cc76c` | returns 1 when the bytes at `+0x4c` and `+0x50` are both zero, else 0 | I |
| `0x70006cc784` | returns the byte flag at `+0x53` of the `PresEngineBase` object | I |
| `0x70006cc78c` | returns integer 0 as the slot 35 default; nothing stored or loaded | I |
| `0x70006cc794` | returns the byte flag at `+0x348`, the far end of the `PresEngineBase` object | I |
| `0x70006cc79c` | returns integer 0 for slot 38: default virtual answer, no loads | I |
| `0x70006cc7a4` | returns integer 1 for slot 39: default virtual answer, 8-byte body | I |
| `0x70006cc7ac` | returns integer 0 for slot 40: plain default override | I |
| `0x70006cc7b4` | returns integer 0 for slot 41: plain default override | I |
| `0x70006cc7bc` | returns integer 0 for slot 42: plain default override | I |
| `0x70006cc7c4` | returns the word at `+0x340` or `+0x344`, chosen by bit 0 of `x1` | I |
| `0x70006cc7dc` | virtual thunk: tail-dispatches to this->vtable[`0x1c0`] with the arguments unchanged | I |
| `0x70006cc7e8` | returns integer 0 for slot 62: default virtual answer | I |
| `0x70006cc7f0` | stores the low byte of `x1` at `+0x54` (slot 64 byte setter) | I |
| `0x70006cc7f8` | clears the byte flag at `+0x53` (slot 66) | I |
| `0x70006cc800` | empty stub: slot 67 override has no operations at all | I |
| `0x70006cc804` | stores the low byte of `x1` at `+0x5c` (slot 68 byte setter) | I |
| `0x70006cc80c` | empty override for slot 69: body has no operations | I |
| `0x70006cc814` | empty override for slot 70: no operations in the 8-byte body | I |
| `0x70006cc81c` | empty override for slot 71: prologue and return only | I |
| `0x70006cc824` | empty override for slot 72: no loads, no stores, no calls | I |
| `0x70006cc82c` | empty override for slot 73: body carries no operations | I |
| `0x70006cc834` | empty override for slot 74: nothing done, returns `x0` unchanged | I |
| `0x70006cc83c` | empty override for slot 75: prologue and return only | I |
| `0x70006cc844` | empty override for slot 76: no operations in the body | I |
| `0x70006cc84c` | empty override for slot 77: nothing loaded, stored or called | I |
| `0x70006cc854` | empty override for slot 78: body is a bare return | I |
| `0x70006cc85c` | returns integer 0 for slot 79: default virtual answer | I |
| `0x70006cc864` | empty override for slot 80: no operations at all | I |
| `0x70006cc86c` | empty override for slot 81: prologue and return only | I |
| `0x70006cc874` | empty override for slot 82: nothing done | I |
| `0x70006cc87c` | returns integer 0 for slot 83: default virtual answer | I |
| `0x70006cc884` | returns integer 0 for slot 84: default virtual answer | I |
| `0x70006cc88c` | returns integer 0 for slot 85: default virtual answer | I |
| `0x70006cc894` | empty override for slot 86: body has no operations | I |
| `0x70006cc89c` | returns integer 0 for slot 87: default virtual answer | I |
| `0x70006cc8a4` | empty override for slot 88: prologue and return only | I |
| `0x70006cc8ac` | returns integer 0 for slot 89: default virtual answer | I |
| `0x70006cc8b4` | empty override for slot 90: 4-byte body, no operations | I |
| `0x70006cc8b8` | empty override for slot 92: 4-byte body, no operations | I |
| `0x70006cc8bc` | empty override for slot 93: 4-byte body, bare return | I |
| `0x70006cc8c0` | empty override for slot 95: nothing loaded or stored | I |
| `0x70006cc8c4` | empty override for slot 96: 4-byte body, no operations | I |
| `0x70006cc8c8` | empty override for slot 97: bare return | I |
| `0x70006cc8cc` | empty override for slot 98: no operations in the body | I |
| `0x70006cc8d0` | empty override for slot 99: 4-byte body, nothing done | I |
| `0x70006cc8d4` | empty override for slot 100: bare return | I |
| `0x70006cc8d8` | empty override for slot 101: no operations in the body | I |
| `0x70006cc8dc` | empty override for slot 102: prologue and return only | I |
| `0x70006cc8e0` | empty override for slot 105: 4-byte body, nothing stored | I |
| `0x70006cc8e4` | empty override for slot 107: bare return | I |
| `0x70006cc8e8` | empty override for slot 108: no loads, no stores | I |
| `0x70006cc8ec` | empty override for slot 109: 4-byte body, bare return | I |
| `0x70006cc8f0` | empty override for slot 110: no operations in the body | I |
| `0x70006cc8f4` | empty override for slot 112: prologue and return only | I |
| `0x70006cc8f8` | empty override for slot 113: 4-byte body, nothing done | I |
| `0x70006cc8fc` | empty override for slot 117: bare return | I |
| `0x70006cc900` | empty override for slot 118: no operations in the body | I |
| `0x70006cc904` | empty override for slot 119: prologue and return only | I |
| `0x70006cc908` | empty override for slot 120: 4-byte body, nothing loaded | I |
| `0x70006cc90c` | empty override for slot 122: bare return | I |
| `0x70006cc910` | empty override for slot 123: no operations in the body | I |
| `0x70006cc914` | empty override for slot 124: prologue and return only | I |
| `0x70006cc918` | empty override for slot 125: 4-byte body, bare return | I |
| `0x70006cc91c` | empty override for slot 126: no loads, no stores | I |
| `0x70006cc920` | empty override for slot 127: no operations in the body | I |
| `0x70006cc924` | empty override for slot 128: prologue and return only | I |
| `0x70006cc928` | empty override for slot 130: 4-byte body, nothing done | I |
| `0x70006cc92c` | empty override for slot 131: bare return | I |
| `0x70006cc930` | empty override for slot 132: no operations in the body | I |
| `0x70006cc934` | empty override for slot 133: prologue and return only | I |
| `0x70006cc938` | returns integer 1 as the slot 134 default answer | I |
| `0x70006cc940` | returns 0.0f in v0 for slot 135 (float default) | I |
| `0x70006cc948` | empty override for slot 136: 4-byte body, no operations | I |
| `0x70006cc94c` | empty override for slot 137: bare return | I |
| `0x70006cc950` | returns 1.0f in v0 for slot 138 (float default) | I |
| `0x70006cc958` | returns integer 0 for slot 139: default virtual answer | I |
| `0x70006cc960` | empty override for slot 140: prologue and return only | I |
| `0x70006cc964` | empty override for slot 141: no operations in the body | I |
| `0x70006cc968` | returns integer 0 for slot 142: plain default override | I |
| `0x70006cc970` | returns integer 0 for slot 153: plain default override | I |
| `0x70006cc978` | returns integer 0 for slot 155: plain default override | I |
| `0x70006cc980` | empty override for slot 156: 4-byte body, nothing done | I |
| `0x70006cc984` | returns integer 0 for slot 163: plain default override | I |
| `0x70006cc98c` | returns integer 0 for slot 179: plain default override | I |
| `0x70006cc994` | empty override for slot 183: bare return, no operations | I |
| `0x70006cc998` | returns integer 0 for slot 184: plain default override | I |
| `0x70006cc9a0` | returns integer 1 for slot 185: default virtual answer | I |
| `0x70006cc9a8` | empty override for slot 186: prologue and return only | I |
| `0x70006cc9ac` | returns integer 0 for slot 187: plain default override | I |
| `0x70006cc9b4` | returns integer 0 for slot 190: plain default override | I |
| `0x70006cc9bc` | returns integer 0 for slot 191: plain default override | I |
| `0x70006cc9c4` | returns integer 0 for slot 192: plain default override | I |
| `0x70006cc9cc` | empty override for slot 193: 4-byte body, no operations | I |
| `0x70006cc9d0` | empty override for slot 194: bare return | I |
| `0x70006cc9d4` | empty override for slot 195: no operations in the body | I |
| `0x70006cc9d8` | returns integer 0 for slot 197: plain default override | I |
| `0x70006cc9e0` | returns integer 1 for slot 198: default virtual answer | I |
| `0x70006cc9e8` | empty override for slot 199: prologue and return only | I |
| `0x70006cc9ec` | empty override for slot 200: 4-byte body, nothing done | I |
| `0x70006cc9f0` | empty override for slot 202: bare return | I |
| `0x70006cc9f4` | empty override for slot 203: no operations in the body | I |
| `0x70006cc9f8` | empty override at slot 2 of the 9-slot `PresEngineBase` secondary vtable: no ops | I |
| `0x70006cc9fc` | empty override at slot 3 of the secondary vtable: bare return | I |
| `0x70006cca00` | empty override at slot 4 of the secondary vtable: nothing done | I |
| `0x70006cca04` | returns this`+0xb79`, the object's embedded "`PresEngineBase`" name string | C |
| `0x70006cca10` | returns integer 1 at slot 7 of the secondary vtable | I |
| `0x70006cca18` | returns the constant `0x258` (600) at slot 8 of the secondary vtable | I |
| `0x70006cca20` | stores this at `+0xb0` and pointer pair from `+0xa30` | I |
| `0x70006cca64` | clears `+0xa38` slot and tails `f_700179e340` | I |
| `0x70006cca84` | calls `f_70006cca64` then frees this | I |
| `0x70006ccaa8` | posts event `0x144` from `+0xa40` when `+0xa38` set | I |
| `0x70006ccad0` | publishes the `+0xa40` value into the scene registry under id `0x144`, tail to `f_70005e6830` | I |
| `0x70006ccb04` | looks up scene registry id `0x144` using the `+0xa40` key, tail to `f_70005e69d0` | I |
| `0x70006ccb18` | allocates and zeroes `0x120` bytes, stores at `+0x108` | I |
| `0x70006ccb7c` | allocates `0x30`-byte zeroed object and calls `f_700179fc04` | I |
| `0x70006ccbc4` | lightweight forwarder: the whole body is a tail call to `f_700179eba4` | I |
| `0x70006ccbc8` | on event `0x144` dispatches through vtable slot `+0x100` | I |
| `0x70006ccc00` | resets the scene: clears `+0x114`, calls `f_7001797a98` and loops `f_7001797c48` until it returns 0 | I |
| `0x70006ccc64` | clears `+0x114` then rebinds the `0xc00`-stride record at `+0xad0` and tails `f_7001797ae0` | I |
| `0x70006cccb0` | returns 1 when the byte at this`+0xe10` is zero, else 0 | I |
| `0x70006cccc8` | unreachable trap stub: slot 17 override with one `rt_udf` site and no real ops | I |
| `0x70006cccd0` | walks the `+0xe8` element count calling each element virtually, then tails `f_700179bd30` | I |
| `0x70006ccd80` | resolves a scene object through `f_70006caff4` and returns a value through the out pointer at `sp+0x8` | I |
| `0x70006ccdfc` | returns the `+0xe58` pointer of the scene object found by `f_70006caff4`, or 0 | I |
| `0x70006cce38` | returns whatever `f_70006caff4` resolved (its out object), else null | I |
| `0x70006cce6c` | `StartActor` path: picks one of the four `BodyMeta` model names to build the actor that is being spawned | C |
| `0x70006cd1b0` | logs a diagnostic through `f_7001a40538` when bit 5 of the byte at `+0xe1` is set | I |
| `0x70006cd234` | puts 0.5f in v0 and runs the three scene helpers `f_70011f70e0`, `f_7001799c30` and `f_70011f7240` | I |
| `0x70006cd274` | returns the `+0xb0` member of the object at `+0xe00` after `f_700179a17c`, or 0 when absent | I |
| `0x70006cd2e0` | bounds-checks `x0` against a `0xc00`-stride array and tails `f_70003efdf0`, returning when `x0` is below 1 | I |
| `0x70006cd338` | resolves a UI object via `f_70019c7290`/`f_70019c7bf0` and returns its `+0x10` word, else 0 | I |
| `0x70006cd380` | per-frame scene update: bails when `+0x20` is null or `f_700179d704` reports done, else runs the mode... | I |
| `0x70006cd570` | returns bit 4 of the byte at [`+0xe58`]`+0x104` of the object `f_70006caff4` resolved | I |
| `0x70006cd5bc` | allocates `0x120`-byte object then reads counter at `+0x674` | I |
| `0x70006cd620` | forwards to the child at this`+0xe08` with an extra 0 argument (virtual `+0x38`) | I |
| `0x70006cd644` | forwards one argument to the child at this`+0xe08` through its virtual `+0xf8` slot | I |
| `0x70006cd664` | forwards one argument to the child at this`+0xe08` through its virtual `+0x48` slot | I |
| `0x70006cd684` | forwards to the child at `+0xe08` via virtual `+0x28` with a 0 argument; returns 2 when absent | I |
| `0x70006cd6ac` | forwards to the child at `+0xe08` via virtual `+0x30`; returns 1 when the child is absent | I |
| `0x70006cd6d0` | forwards one argument to the child at this`+0xe08` through its virtual `+0x68` slot | I |
| `0x70006cd6f0` | forwards a single flag (bit 0 of `x2`) to the child at `+0xe08` through its virtual `+0x20` slot | I |
| `0x70006cd714` | asks the child at `+0xe08` through virtual `+0xe0`, then converts the answer with `f_700179d538` | I |
| `0x70006cd74c` | forwards to the child at `+0xe08` via virtual `+0xd8`; returns 0.0f when the child is absent | I |
| `0x70006cd770` | forwards one argument to the child at this`+0xe08` through its virtual `+0xd0` slot | I |
| `0x70006cd790` | returns integer 1 at slot 6 of the 18-slot child vtable | I |
| `0x70006cd798` | returns integer 0 at slot 14 of the 18-slot child vtable | I |
| `0x70006cd7a0` | returns integer 0 at slot 15 of the 18-slot child vtable | I |
| `0x70006cd7a8` | returns integer 0 at slot 16 of the 18-slot child vtable | I |
| `0x70006cd7b0` | returns 1 when the byte flag at `+0xa8` is non-zero, else 0 | I |
| `0x70006cd7c0` | returns the 32-bit field at `+0xac` (camera-related getter) | I |
| `0x70006cd7c8` | returns 1 when the byte at this`+0x670` is non-zero, else 0 | I |
| `0x70006cd7e0` | returns the 32-bit field at this`+0x674` | I |
| `0x70006cd7f0` | empty override for slot 45 of the 52-slot scene vtable: no operations | I |
| `0x70006cd7f4` | calls `f_70017a0744` then frees this | I |
| `0x70006cd818` | empty override for slot 4 of the 85-slot `SceneBase` vtable: bare return | I |
| `0x70006cd81c` | returns 1 when the word at `+0x60` equals 3, else 0 | I |
| `0x70006cd82c` | empty override for slot 11 of the `SceneBase` vtable: no operations | I |
| `0x70006cd830` | empty override for slot 21 of the `SceneBase` vtable: prologue and return only | I |
| `0x70006cd834` | returns this`+0xe7b`, the object's embedded "`SceneBase`" class-name string | C |
| `0x70006cd840` | returns the constant `0x258` (600) at slot 27 of the `SceneBase` vtable | I |
| `0x70006cd848` | returns integer 1 at slot 29 of the `SceneBase` vtable | I |
| `0x70006cd850` | empty override for slot 30 of the `SceneBase` vtable: nothing done | I |
| `0x70006cd854` | returns the 32-bit field at `+0x70` | I |
| `0x70006cd85c` | returns the 32-bit field at `+0x74` | I |
| `0x70006cd864` | returns integer 0 for slot 35: default virtual answer | I |
| `0x70006cd86c` | returns the byte flag at `+0xc9` | I |
| `0x70006cd874` | returns integer 0 for slot 41: plain default override | I |
| `0x70006cd87c` | returns integer 0 for slot 45: plain default override | I |
| `0x70006cd884` | returns integer 1 for slot 47: default virtual answer | I |
| `0x70006cd88c` | returns integer 1 for slot 48: default virtual answer | I |
| `0x70006cd894` | empty override for slot 52 of the `SceneBase` vtable: no operations | I |
| `0x70006cd898` | empty override for slot 55 of the `SceneBase` vtable: bare return | I |
| `0x70006cd89c` | empty override for slot 56 of the `SceneBase` vtable: nothing done | I |
| `0x70006cd8a0` | empty override for slot 57 of the `SceneBase` vtable: no operations | I |
| `0x70006cd8a4` | empty override for slot 64 of the `SceneBase` vtable: bare return | I |
| `0x70006cd8a8` | empty override for slot 65 of the `SceneBase` vtable: no operations | I |
| `0x70006cd8ac` | empty override for slot 66 of the `SceneBase` vtable: nothing done | I |
| `0x70006cd8b0` | empty override for slot 67 of the `SceneBase` vtable: prologue and return only | I |
| `0x70006cd8b4` | returns integer 1 for slot 69 of the `SceneBase` vtable | I |
| `0x70006cd8bc` | empty override for slot 70 of the `SceneBase` vtable: no operations | I |
| `0x70006cd8c0` | returns integer 0 for slot 80 of the `SceneBase` vtable | I |
| `0x70006cd8c8` | returns integer 0 for slot 81 of the `SceneBase` vtable | I |
| `0x70006cd8d0` | empty override for slot 82 of the `SceneBase` vtable: bare return | I |
| `0x70006cd8d4` | empty override for slot 83 of the `SceneBase` vtable: no operations | I |
| `0x70006cd8d8` | destructor adjustor: subtracts 8 from this, then tail-calls `f_70017a0744` | I |
| `0x70006cd8e0` | adjusts this by -8, calls `f_70017a0744`, frees | I |
| `0x70006cd908` | returns integer 1 at slot 3 of the 5-slot `SceneBase` secondary vtable | I |
| `0x70006cd910` | returns this`+0xe7b`, the embedded "`SceneBase`" class-name string | C |
| `0x70006cd91c` | destructor adjustor: subtracts `0x10` from this, then tail-calls `f_70017a0744` | I |
| `0x70006cd924` | adjusts this by `-0x10`, calls `f_70017a0744`, frees | I |
| `0x70006cd94c` | returns this`+0xe7b`, the embedded "`SceneBase`" class-name string | C |
| `0x70006cd958` | returns the constant `0x258` (600) at slot 8 of the 9-slot secondary vtable | I |
| `0x70006cd960` | destructor adjustor: subtracts `0x108` from this, then tail-calls `f_70017a0744` | I |
| `0x70006cd968` | adjusts this by `-0x108`, calls `f_70017a0744`, frees | I |
| `0x70006cd990` | calls `f_700179fc20` then frees this | I |
| `0x70006cd9b4` | empty override for slot 0 of the 18-slot child vtable: no operations | I |
| `0x70006cd9b8` | destructor slot: tail-calls free (`f_70005b19d0`) on this | C |
| `0x70006cd9bc` | chains two virtual `+0x50` calls: this first, then the object the first call returned | I |
| `0x70006cd9fc` | empty override for slot 17 of the 18-slot child vtable: 8-byte body, no ops | I |
| `0x70006cda04` | returns pointer from `+0xad0` with success flag | I |
| `0x70006cda2c` | initializes score and reward record at `+0xad8` | C |
| `0x70006cdaa0` | loads `frontend//rtts//MiniGames.xml` and logs "`score: %s, reward: %s`" while filling the `RTTS`... | C |
| `0x70006ce300` | releases object at `+0xad0` via `f_700143b5e8` then frees | I |
| `0x70006ce3bc` | calls `f_70006ce300` then frees this | I |
| `0x70006ce3e0` | allocates object and initializes it with `f_70006cfdc8` | I |
| `0x70006ce770` | gets object via `f_70006c67e0` then calls `f_7001878f48` | I |
| `0x70006ce7ac` | maps id via `f_70006caff4` then looks up `f_70006cfbf8` | I |
| `0x70006ce7f0` | handles Complete Alt path, reads flag `+0x1c`, calls `f_70006cfb54` | C |
| `0x70006ce88c` | RTTS minigame completion: clears `+0x1c` and writes `minigame_id`/`difficulty`/`was_skipped`, loggi... | C |
| `0x70006cf0fc` | range-checks type byte then requests `0x39` via `f_70004365f8` | I |
| `0x70006cf198` | dispatches on the byte at `+0x18` (1 through 14) into the matching UI or scene action | I |
| `0x70006cf3c4` | returns whether (id-1) is below 14 | I |
| `0x70006cf3d8` | returns whether id is below 4 | I |
| `0x70006cf3e8` | reads float at `+0x44`, or `+0x24` when `+0x10` null | I |
| `0x70006cf404` | indexes byte `+0x46` in two-dimensional table at `+0x10` | I |
| `0x70006cf4e4` | returns table byte `+0x46` for row and column, else 0 | I |
| `0x70006cf520` | returns `0x54`-stride record at `+0xae0` when in range | I |
| `0x70006cf544` | range-checks type then virtual-dispatches via vtable `+0x18` | I |
| `0x70006cf578` | state-update thunk: sets the `+0x48` flag on the object at `+0x10`, then calls its virtual `+0x18` | I |
| `0x70006cf5a0` | rebuilds client list with operator new[] and `f_700143b274` | I |
| `0x70006cfad0` | frees array elements via `f_700143b5e8` then frees buffer | I |
| `0x70006cfb54` | clears pointer at `+0x8` through `f_70006cfdb0` | I |
| `0x70006cfbf8` | returns element `x20` of the array at `+0x8` | I |
| `0x70006cfcd4` | looks up object at `+0x8` and calls `f_700138641c` | I |
| `0x70006cfda8` | clears the pointer field at `+0x118` of the object at `x0` to null | I |
| `0x70006cfdb0` | thin forwarder: unchanged arguments tail-call `f_700143b664` | I |
| `0x70006cfdb4` | stores parent at `+0x118` and notifies `f_700143bf34` | I |
| `0x70006cfdc8` | initializes record with pointer from `+0xac0` and zero fields | I |
| `0x70006cfdf0` | destructor: clears owner via `f_70006cfdb4` and frees | I |
| `0x70006cfe88` | calls `f_70006cfdf0` then frees this | I |
| `0x70006cfeac` | resets state at `+0x8` then calls `f_7000ab8344` and `f_700133fcc0` | I |
| `0x70006cfee4` | empty virtual stub, 5 lines: prologue and return only | I |
| `0x70006cfee8` | sends command `0x14`/2 via `f_7001340040` then `f_700133fcc0` | I |
| `0x70006cff20` | validates `+0x38` and `+0x10` then tails `f_7000ab9840` | I |
| `0x70006cff98` | reads byte at `+0x680` and calls `f_70018688e4` with `0x25` | I |
| `0x70006cfffc` | stores arg at `+0xd0` then processes `f_7001443f10` data at `+0x4b0` | I |
| `0x70006d0050` | virtual slot 2 override of the pose-graph vtable: six callees starting with `f_7001445e24`, body mo... | I |
| `0x70006d0260` | virtual slot 17 override: calls `f_70014440f4` then further helpers, 57 ops elided | I |
| `0x70006d03a0` | empty virtual stub, 5 lines: prologue and return only | I |
| `0x70006d03a4` | deleting destructor tail: tail-calls the free/operator delete routine on `x0` | I |
| `0x70006d03a8` | enters the `DOWN_IDLE` state: resets via `f_70006cfeac`, clears `+0x44` and allocates new arrays | C |
| `0x70006d084c` | replay-complete RTTS message: checks the `x3+0x38`/`+0x10` pointers then tails `f_70006d0cd8` | C |
| `0x70006d09a4` | virtual slot 5: reads state via `f_70006cfee8`, then sends `UpdateState` on the `+0x98` sub-object | I |
| `0x70006d0a14` | virtual slot 4 update: guards `+0x8`, calls `f_70006cff20` then 168 elided ops | I |
| `0x70006d0cd8` | copies a string with strncpy and calls `f_70005e6b40` | C |
| `0x70006d0d60` | sets parameter id `0x3f` on both channels (`+0x0` and `+0x18`) of the `+0x28` sub-object | I |
| `0x70006d0dec` | pushes the `+0x44` value into the `+0x38` sub-object and starts an `RTTSMG_10_SEC` duration | I |
| `0x70006d0e30` | sibling of `0x70006d0d60`: sets parameter id `0x48` on both channels of the `+0x28` sub-object | I |
| `0x70006d0ebc` | same `+0x44`-to-`+0x38` push as `0x70006d0dec`, on the sibling vtable | I |
| `0x70006d0f00` | state update: allocates, calls `f_70006cfffc` then `f_70006d1370` | I |
| `0x70006d12cc` | switches on the state code at `x2+0x18` (values 3, 2, 0) and dispatches with three indirect calls | I |
| `0x70006d1370` | update pass calling `f_70013f1050` and `f_7000ab9bc8`, sets `0x1e` | I |
| `0x70006d148c` | virtual thunk: tail-calls `f_70006d1370` with the same arguments | I |
| `0x70006d1490` | virtual slot 5: reads state via `f_70006cfee8` then `UpdateState` on the `+0x38` sub-object | I |
| `0x70006d14c4` | virtual slot 4 update: guards `+0x8`/`+0x38`, calls `f_70006d15ac` and ends in `f_7000ab9794` | I |
| `0x70006d15ac` | inner update helper: guards `+0x8`/`+0x38`/`+0x10`, pushes the `RTTSMG` durations, tails `f_7000ab9794` | I |
| `0x70006d1710` | IDLE-state virtual handler: indirect call through vtable `+0xd8`, stores the result at `+0x28` | C |
| `0x70006d1790` | `ACTION`-state virtual handler: indirect call through vtable `+0x58`, then `f_7001442f9c` and `f_700144b034` | C |
| `0x70006d18d4` | `RESULT`-state virtual handler: takes a boolean in `x1` and dispatches through vtable `+0x60` | C |
| `0x70006d1a20` | virtual slot 10 constant: returns `0x1e` | I |
| `0x70006d1a28` | seeds choice with rand then virtual-dispatches via `+0x20` | I |
| `0x70006d1a70` | virtual slot 10 constant of the sibling vtable: returns `0x39` | I |
| `0x70006d1a78` | returns `0x3c` or `0x3d` picked by the low bit of `x1` | I |
| `0x70006d1a90` | state entry for the IDLE/`RESULT`/`TRANS` machine: clears state, allocates arrays, tails `f_7000ab9960` | I |
| `0x70006d1e6c` | IDLE-state virtual handler: `+0xd8` dispatch then a musttail call through the object's `+0x20` method | C |
| `0x70006d1f7c` | reads type `+0x18` and flag `+0x48` then tails `f_7000ab9794` | I |
| `0x70006d2044` | virtual thunk: loads vtable entry `+0x48` and tail-dispatches through it | I |
| `0x70006d2050` | virtual slot 5: state read via `f_70006cfee8` then `UpdateState` on the `+0x38` sub-object | I |
| `0x70006d2084` | virtual slot 4 update for the IDLE/`RESULT`/`TRANS` class: `f_70006cff20` then 187 elided ops | I |
| `0x70006d23c4` | sets parameter id `0x26` on both channels of the `+0x28` sub-object | I |
| `0x70006d2440` | `RESULT`-state virtual handler: vtable `+0xd8` dispatch plus `f_7001442f9c` parameter writes | C |
| `0x70006d25e8` | slot 10 handler of the `RESULT`/`TRANS` class: `+0xd8` dispatch then a musttail vtable `+0x20` call | C |
| `0x70006d27b8` | sets parameter id `0x94` on both channels of the `+0x28` sub-object | I |
| `0x70006d2828` | `TRANS`-state virtual handler: `+0xd8` dispatch then musttail call through vtable `+0x20` | C |
| `0x70006d2984` | slot 10 handler of the `TRANS`/`RESULT` class: `+0xd8` dispatch, keeps `x1`, then a vtable `+0x20` tail | C |
| `0x70006d2a78` | short state entry: resets, converts a float via `f_70006cf544`, stores `+0x40` and the `+0x49` flag | I |
| `0x70006d2b04` | virtual thunk: tail-calls `f_70006cfee4` unchanged | I |
| `0x70006d2b08` | virtual slot 5: state read via `f_70006cfee8` then `UpdateState` on the `+0x38` sub-object | I |
| `0x70006d2b3c` | virtual slot 4: `f_70006cff20` then, if the `+0xf0` byte is set, `f_70006d2be0` and tail `f_7000ab9794` | I |
| `0x70006d2be0` | large update over `+0x38` object calling `f_70013f1130` and `f_70013f0100` | I |
| `0x70006d3108` | destructor thunk: calls `f_70006cfdf0` then frees this | I |
| `0x70006d312c` | destructor thunk: calls `f_70006cfdf0` then frees this | I |
| `0x70006d3150` | virtual slot 11 constant: returns 0 | I |
| `0x70006d3158` | empty virtual stub, 5 lines: prologue and return only | I |
| `0x70006d315c` | empty virtual stub, 5 lines: prologue and return only | I |
| `0x70006d3160` | destructor thunk: calls `f_70006cfdf0` then frees this | I |
| `0x70006d3184` | destructor thunk: calls `f_70006cfdf0` then frees this | I |
| `0x70006d31a8` | destructor thunk: calls `f_70006cfdf0` then frees this | I |
| `0x70006d31cc` | destructor thunk: calls `f_70006cfdf0` then frees this | I |
| `0x70006d31f0` | destructor thunk: calls `f_70006cfdf0` then frees this | I |
| `0x70006d3214` | deleting destructor tail: tail-calls the free/operator delete routine | I |
| `0x70006d3218` | virtual slot 8 constant: returns 0xb | I |
| `0x70006d3220` | virtual slot 5: state read via `f_70006cfee8` then `UpdateState` on the `+0x38` sub-object | I |
| `0x70006d3254` | virtual slot 4: `f_70006cff20`, then `f_7000ab9f14`/`f_7000ab9ed4` when the `+0xf0` byte is set | I |
| `0x70006d3310` | ball-count state entry: resets via `f_70006cfeac`, clears `+0x44`, dispatches through vtable `+0x50` | I |
| `0x70006d33f4` | virtual call through `+0x48` then long processing, calls `f_7000ab9f14` | I |
| `0x70006d3700` | large slot 7 update: 242 elided float-vector ops, then `f_7000ab9d4c` and `f_7000ab9870` | I |
| `0x70006d3b10` | sets slot 8 through `f_7000ab9f14` and returns whether the float at `x29+0x18` exceeds 0.5 | I |
| `0x70006d3b70` | range test: half of the `+0x5c` field against the `+0x54` and `x1+0x10` values, returns a bool | I |
| `0x70006d3bcc` | multi-vector geometry test returning a bool over the `+0x5c` field and `x1+0x10` | I |
| `0x70006d3d28` | writes type 8 to *`x2` and returns a result code from the `x1+0x4` value | I |
| `0x70006d3eb0` | slot 10 update: guards `+0x38`/`+0x10`, formats text via `f_7000ab9a3c`, tails `f_7000ab9870` | I |
| `0x70006d4058` | slot 11 handler for `x1` <= 6: reads the `+0x10` object and rewrites a row through `f_7000ab9f14` | I |
| `0x70006d4258` | indexes a `0x28`-byte-stride array and returns a per-entry count capped at `0x64` | I |
| `0x70006d4418` | virtual slot 9 constant: builds a float constant from `0x6666` and `0x3f260000` into VB[0] | I |
| `0x70006d4428` | slot 11 handler for `x1` <= 6: reads the `+0x17c` float and rewrites via `f_7000ab9f14`/`f_7000ab9c88` | I |
| `0x70006d45c4` | virtual slot 9 constant: returns 1.0f (`0x3f800000`) in VB[0] | I |
| `0x70006d45d0` | large slot 10 update (213 elided ops): guards `+0x38`/`+0x10`, formats text, tails `f_7000ab9870` | I |
| `0x70006d4934` | slot 17 handler for `x1` <= 6: sets 1.0 and 0.0 through `f_7000ab9c88`/`f_7000ab9c9c` | I |
| `0x70006d49c8` | slot 18: feeds the `+0x40` float through `f_70006cf544`, scales by 1.0 and reports via `f_70013f1050` | I |
| `0x70006d4a30` | indexes the `0x28`-stride array, zeroes `x29+0x1c` and returns `0x19` for one case | I |
| `0x70006d4c04` | sets three 1-byte flags at `+0x184`..`+0x186` to 1 and calls `f_7000ab9870` with `x1` = 3 | I |
| `0x70006d4c30` | sibling of `0x70006d4934`: slot 17 handler that sets 1.0/0.0 through `f_7000ab9c88` | I |
| `0x70006d4cd4` | slot 18 of the sibling vtable: same `+0x40` read as `0x70006d49c8` but with 0.75 (`0x3f400000`) | I |
| `0x70006d4d3c` | `0x28`-stride table walker that returns `0x64` in one branch and forwards to `f_7000ab9dfc` | I |
| `0x70006d4ef8` | state entry for the pitch/foul-ball machine: reset, Reset Balls call, then `f_7000ab9a30` | I |
| `0x70006d4fd0` | reads counter pair at `+0x68` and updates index from arg bit | I |
| `0x70006d5050` | pitch-selection step: switches between the `RTTSMG_P_FB`/`CURVE`/`CHANGE` modes and copies names... | C |
| `0x70006d53fc` | slot 11: pushes `+0x44` through `f_7000ab9960`, then `f_7000ab9a30` and Reset Balls with 2.0 | I |
| `0x70006d54b0` | slot 9: reads the `+0x64` mode, copies two strings with strncpy and tails `f_70006d4fd0` | I |
| `0x70006d5640` | slot 10 update guarded by `+0x38`: 150 elided ops, `f_7000ab9d4c` and `f_7000ab9ccc` text work | I |
| `0x70006d58d0` | virtual slot 5: `f_70006cfee8` then `UpdateState` on the `+0x38` sub-object | I |
| `0x70006d5910` | shared pitch-table routine: indexes by `LD32[x0+0x64]`, writes it back, tails `f_70006d4fd0`; 11 indi... | I |
| `0x70006d5d24` | slot 10 update guarded by `+0x38`: reads the `+0x40` float, calls `f_7000ab9c9c`, tails `f_70006d4fd0` | I |
| `0x70006d5eb0` | slot 9: runs `f_70006d5910`, then rebuilds two strings with strncpy for the `+0x38` object | I |
| `0x70006d5fa8` | returns whether `f_70018c16b0`'s value is divisible by 3 (magic multiply `0x5556`) | I |
| `0x70006d5fe8` | slot 9 of the sibling vtable: `f_70006d5910` then strncpy after `f_7000c9df6c`(3) | I |
| `0x70006d6080` | returns 4 or an incremented code from float magnitude tests plus the `+0x188` byte | I |
| `0x70006d6100` | formats state with snprintf and calls `f_7000ab9a3c` | C |
| `0x70006d6660` | slot 10 update: hides the input prompt through `f_7000ab98f8` and refreshes the count display | I |
| `0x70006d6820` | virtual slot 8 constant: returns 0 | I |
| `0x70006d6828` | destructor thunk: calls `f_70006cfdf0` then frees this | I |
| `0x70006d684c` | destructor thunk: calls `f_70006cfdf0` then frees this | I |
| `0x70006d6870` | destructor thunk: calls `f_70006cfdf0` then frees this | I |
| `0x70006d6894` | virtual slot 8 constant: returns 0xa | I |
| `0x70006d689c` | virtual slot 12 constant: returns 1 | I |
| `0x70006d68a4` | virtual slot 13 constant: returns 0 | I |
| `0x70006d68ac` | virtual slot 14 constant: returns 0 | I |
| `0x70006d68b4` | destructor thunk: calls `f_70006cfdf0` then frees this | I |
| `0x70006d68d8` | virtual slot 12 constant: returns 0 | I |
| `0x70006d68e0` | destructor thunk: calls `f_70006cfdf0` then frees this | I |
| `0x70006d6904` | virtual slot 14 constant: returns 1 | I |
| `0x70006d690c` | destructor thunk: calls `f_70006cfdf0` then frees this | I |
| `0x70006d6930` | virtual slot 13 constant: returns 1 | I |
| `0x70006d6938` | destructor thunk: calls `f_70006cfdf0` then frees this | I |
| `0x70006d695c` | the same 1 constant as `0x70006d6930`, in the `+0x8`-different vtable sibling | I |
| `0x70006d6964` | allocates `x1`-byte buffer with operator new[] and zeroes header | I |
| `0x70006d69a0` | calls `f_70017cd1dc` on buffer at `+0x1a07ac` | I |
| `0x70006d69e0` | reads 16-bit count at `+0x1a07ac` | I |
| `0x70006d6a08` | zeroes buffer at `+0x1a07ac` with memset | I |
| `0x70006d6a28` | copies into buffer at `+0x1a07ac` via `f_70017cd1fc` | I |
| `0x70006d6a50` | copies with memcpy then tails `f_7000574c40` after callbacks | I |
| `0x70006d6b04` | indexes the byte table at `+0x54` by an id 0..8 and returns a value through the `f_700076d8`*/f_70007... | I |
| `0x70006d6c50` | clears the batter-vs-pitcher matchup stats to 0 and logs which pair was cleared | C |
| `0x70006d6ed4` | string fixup on a `HiddenFluxNode` name, then tail-calls `f_7000574c40` | C |
| `0x70006d6fb4` | clears `+0xba4` and refetches resource `0xd06` from `+0x760` | I |
| `0x70006d7284` | zeroes `PresEngine` block at `+0x760` and clears fields near `+0xba4` | I |
| `0x70006d7558` | stores mode at `+0xba8`, resets engine, runs six sub-initialisers | I |
| `0x70006d7a30` | clears pointer list at `+0x13c` and rebuilds entries at `+0x14c` | I |
| `0x70006d7da0` | clears counters at `+0x138` and `+0x283`, rebuilds children | I |
| `0x70006d7f74` | clears pointer at `+0x12c` then rebuilds via `f_70007697c4` | I |
| `0x70006d8098` | clears counter at `+0x134` and walks child list | I |
| `0x70006d8160` | clears `+0x15c` then runs five geometry sub-builders | I |
| `0x70006d850c` | clears `+0x27c` and stores argument at `+0x164` | I |
| `0x70006d8678` | stores argument at `+0x16c` and clears halfword `+0x288` | I |
| `0x70006d87cc` | reads halfword at `+0x32` and sets flag at `+0x294` | I |
| `0x70006d8a04` | clears `+0x18c` and tests `f_70003fece0` result against `0xffff` | I |
| `0x70006d8d6c` | zeroes 16 bytes at `+0x1e2` then calls `f_700065e0dc` | I |
| `0x70006d8e98` | clears flags at `+0x296` and compares halfword at `+0x98` | I |
| `0x70006d90b0` | memsets block from `+0x2a0` and compares 64-bit values | C |
| `0x70006d9320` | zeroes twelve 16-byte slots at `+0xa0` through `+0xf8` | I |
| `0x70006d96e0` | rebuilds the geometry list at `+0x1f2` via `f_70006abc34` | I |
| `0x70006d9c60` | clears block at `+0x242` and sets flag at `+0x25a` | I |
| `0x70006d9de8` | zeroes dword at `+0x28c` and byte at `+0x28f` | I |
| `0x70006d9f80` | visits scene nodes calling `f_70007677d8` and `f_7000767820` | I |
| `0x70006da3e0` | stores argument at `+0x174` then calls `f_700042fd20` | I |
| `0x70006da4e0` | loads a named asset through `f_70007703f0` and caches it | C |
| `0x70006da840` | stores 24 bytes at `+0x1b9` and rebuilds sub-objects | I |
| `0x70006dac90` | writes `0xffff` and `0xff` sentinels at `+0x190` and `+0x192` | I |
| `0x70006dae00` | clears flag at `+0x272` and walks list via `f_700072e7e0` | I |
| `0x70006daee0` | clears flag at `+0x273` and rebuilds via `f_700077b838` | I |
| `0x70006daff0` | clears halfword `+0x28a` and rebuilds two lists | I |
| `0x70006db150` | clears `+0x295` and scans records at `+0x195` | I |
| `0x70006db9fc` | allocates `0x14` bytes and tests selector byte against 4 | I |
| `0x70006dbad0` | clears block at `+0x418` and tests flag at `+0x9dc` | I |
| `0x70006dbc60` | clears `0x40` bytes at `+0x426` and loads an asset | C |
| `0x70006dc290` | stores dword at `+0x410` and `0xffff` at `+0x4ce` | I |
| `0x70006dc760` | walks records at `+0x61c` calling `f_7000674870` | I |
| `0x70006dcc00` | zeroes 16 bytes at `+0x46c` and calls `f_7000674870` | I |
| `0x70006dcf80` | clears record at `+0x4ca` and calls getter `f_70006e39a8` | I |
| `0x70006dd560` | stores value at `+0x3e0` and maps index via `f_70006ea7bc` | I |
| `0x70006dd8d0` | stores value at `+0x408` and maps index via `f_70006ea7bc` | I |
| `0x70006ddc00` | memsets a `0x1d8`-byte block and rebuilds records | C |
| `0x70006de080` | memsets a block then parses text numbers with atof | C |
| `0x70006de710` | clears `+0x414` and stores dword at `+0x4d0` | I |
| `0x70006de8c0` | clears record at `+0x49a` and calls `f_7001843da0` | I |
| `0x70006ded60` | walks table at `+0xb40` calling `f_70006d6b04` | I |
| `0x70006df1c8` | runs the full preset loader as nine fixed sub-builders | I |
| `0x70006df2c8` | empty function, 5 lines: prologue and return only | I |
| `0x70006df2cc` | empty function, 5 lines: prologue and return only | I |
| `0x70006df2d0` | returns handle cached by `f_70007696a4`, else zero | I |
| `0x70006df338` | zeroes out-parameter `x2` and returns bit 0 | I |
| `0x70006df400` | tests predicate `f_70018113ec` then returns 0 | I |
| `0x70006df448` | scans nodes via `f_700075a844` when the pointer is non-null | I |
| `0x70006df6b0` | clamps index `x1` against 1.0 then calls `f_7000764a20` | I |
| `0x70006df7a0` | clamps third argument `x2` against 1.0 then calls `f_7000764a20` | I |
| `0x70006df880` | clamps third argument `x2` against 1.0 then calls `f_7000764cb0` | I |
| `0x70006df95c` | forwards `x2` with a zero first argument to `f_7000764580` | I |
| `0x70006dfa04` | calls `f_70006ed0a0` and tests the sign bit before `f_70007639d0` | I |
| `0x70006dfa8c` | looks up an object with `f_700183cb84` then applies `f_700183cb00` | I |
| `0x70006dfabc` | dispatches on byte `x2` up to 2 to `f_700183cb84` | I |
| `0x70006dfcf0` | walks three node levels via `f_70006dfabc`, `f_70006dff1c`, `f_70006e0134` | I |
| `0x70006dff1c` | allocates via `f_7001824b74` and loads node data | I |
| `0x70006e0134` | copies the node at `+0x8` into the target via `f_700183eafc` | I |
| `0x70006e02a8` | range-tests byte argument 3..8 then calls `f_700183cb84` | I |
| `0x70006e0374` | zeroes out-parameter `x3` and returns result of `f_700183cbac` | I |
| `0x70006e0428` | stores dword at `+0x740` and clears byte at `+0xa58` | I |
| `0x70006e0448` | looks up via `f_70006ba7d8` then virtual-calls slot `+0x18` | I |
| `0x70006e0480` | resolves the singleton via `f_70006ba838` then calls `f_70006d7284` | I |
| `0x70006e04b0` | allocates and initialises the presentation engine singleton | I |
| `0x70006e05f0` | creates the presentation object and runs init `f_70006d7558` | I |
| `0x70006e072c` | sets the show flag then calls `f_70006fe6b4` `ShowPresentation` | C |
| `0x70006e0770` | creates presentation object and runs init `f_70006d7558` | I |
| `0x70006e0864` | clears the `+0x310` slot then calls `f_70006c67e0` | I |
| `0x70006e0998` | reads `+0x310` flags and tail-calls `f_700076cea0` with `0x19` | I |
| `0x70006e09c8` | handles event id `0x94` and forwards code `0x19` to `f_700076cea0` | I |
| `0x70006e0af8` | allocates `0x13` bytes and compares selector with 4 | I |
| `0x70006e0bd4` | creates and initialises a presentation object | I |
| `0x70006e0cbc` | zeroes the slot then calls `f_70006ba838` | I |
| `0x70006e0d0c` | returns dword field `+0xb90` of the presentation singleton | I |
| `0x70006e0d4c` | returns dword field `+0xb9c` of the presentation singleton | I |
| `0x70006e0d8c` | returns dword field `+0xb98` of the presentation singleton | I |
| `0x70006e0dcc` | setter that zeroes the `+0xa0` field and the first word at `+0x0` | I |
| `0x70006e0dd8` | loads a Texture resource into `+0x768` then calls `f_70006e0e80` | C |
| `0x70006e0e80` | walks a `+0x3c8` node chain and relinks it into `+0x98` | I |
| `0x70006e1850` | range-checks byte against `0x12` and stores the value at `x1` | I |
| `0x70006e18a0` | copies pointer field `+0x328` into the out-parameter | I |
| `0x70006e18c0` | walks the `+0x768` collection and returns a selected entry through `f_7000dea860` | I |
| `0x70006e19e0` | compares byte argument against table at `+0x328` via `f_70017d31cc` | I |
| `0x70006e1ae0` | 40-caller predicate over the `+0x768` list: `f_7000dea814` test then `f_7000dea860`, returns a bool | I |
| `0x70006e1bd4` | releases `+0x768` and `+0x780` resources, tail-calls `f_70000001d0` | I |
| `0x70006e1c60` | vtable slot 227: zeroes flags/pointers at `+0xa8`..`+0xc8` of the `+0x788` object, then `f_70000001d0` | I |
| `0x70006e1d48` | generic getter: resolves handle via `f_700183aa50` then `f_70017d34c0` | I |
| `0x70006e1dc0` | calls `f_70006e1df0` with 1 and tests result 0xa | I |
| `0x70006e1df0` | iterates a container and sums 2-bit flag fields | I |
| `0x70006e2194` | iterates a container calling `f_70006e2644` per element | I |
| `0x70006e2644` | resolves an element via `f_700183aa50` and applies `f_7001855210` | I |
| `0x70006e28c0` | reads table at `+0xda0` and iterates via `f_70006e2194` | I |
| `0x70006e2adc` | resolves object via `f_700183aa50` and forwards to `f_70017d3444` | I |
| `0x70006e2b10` | generic field getter via `f_700183aa50` and `f_70017d34c0` | I |
| `0x70006e2c40` | returns the pointer stored at the given record or null | I |
| `0x70006e2ce0` | searches the container for a matching entry, else 0 | I |
| `0x70006e2e00` | scans the container and returns `0xff` when nothing matches | I |
| `0x70006e2f54` | getter: returns the low nibble of the byte at `+0x4` | I |
| `0x70006e3068` | getter: extracts 21-bit field spanning `+0x0` and `+0x8` | I |
| `0x70006e31a0` | getter: tests bit 25 of the qword at `+0x0` | I |
| `0x70006e32b8` | getter: tests bit 22 of the qword at `+0x0` | I |
| `0x70006e33d0` | getter: extracts 18-bit field spanning `+0x0` and `+0x8` | I |
| `0x70006e3508` | getter: returns 4 bits at offset 10 of `+0x0` | I |
| `0x70006e3630` | getter: returns 2 bits at offset 28 of `+0x0` | I |
| `0x70006e3748` | getter: extracts 28-bit field spanning `+0x0` and `+0x8` | I |
| `0x70006e3880` | getter: returns 5 bits at offset 5 of `+0x0` | I |
| `0x70006e39a8` | getter: extracts 12-bit field spanning `+0x0` and `+0x8` | I |
| `0x70006e3ae0` | getter: returns 4 bits at offset 18 of `+0x0` | I |
| `0x70006e3c08` | getter: extracts 1 bit spanning `+0x0` and `+0x8` | I |
| `0x70006e3d40` | getter: returns 5 bits at offset 22 of `+0x0` | I |
| `0x70006e3e68` | packs four keyed getters into one record read | I |
| `0x70006e3ee4` | getter: extracts 9-bit field spanning `+0x0` and `+0x8` | I |
| `0x70006e401c` | getter: resolves the record with `f_700183aa50` and copies a field out | I |
| `0x70006e413c` | getter: extracts 6-bit field spanning `+0x0` and `+0x8` | I |
| `0x70006e4274` | getter: returns byte at `+0x5` when the index matches | I |
| `0x70006e43a0` | getter: returns 4 bits at offset 14 of `+0x0` | I |
| `0x70006e44c8` | getter: returns bit 0 of the byte at `+0xb` | I |
| `0x70006e45dc` | getter: tests bit 23 of the qword at `+0x0` | I |
| `0x70006e46f4` | getter: returns bit 31 of the dword at `+0x0` | I |
| `0x70006e4810` | keyed getter: returns the byte field at `+0x4` | I |
| `0x70006e49a8` | packs four keyed getters into one record | I |
| `0x70006e4a40` | getter: extracts 28-bit field spanning `+0x0` and `+0x8` | I |
| `0x70006e4c00` | getter: extracts 18-bit field spanning `+0x0` and `+0x8` | I |
| `0x70006e4dc0` | getter: extracts 15-bit field spanning `+0x0` and `+0x8` | I |
| `0x70006e4f80` | getter: extracts 12-bit field spanning `+0x0` and `+0x8` | I |
| `0x70006e5140` | getter: extracts 21-bit field spanning `+0x0` and `+0x8` | I |
| `0x70006e5300` | getter: extracts bits at offset 25 of dword `+0x8` | I |
| `0x70006e5498` | packs four keyed getters into one record | I |
| `0x70006e5520` | getter: extracts 54-bit field at offset 10 of `+0x0` | I |
| `0x70006e56d0` | getter: returns the byte at `+0x8` | I |
| `0x70006e5860` | getter: extracts 46-bit field at offset 18 of `+0x0` | I |
| `0x70006e5a10` | getter: extracts 1 bit spanning `+0x0` and `+0x8` | I |
| `0x70006e5bd0` | getter: returns the dword at `+0x0` | I |
| `0x70006e5d60` | getter: extracts 42-bit field at offset 22 of `+0x0` | I |
| `0x70006e5f10` | getter: extracts low bits at offset 5 of dword `+0x8` | I |
| `0x70006e60b0` | getter: extracts 6-bit field spanning `+0x0` and `+0x8` | I |
| `0x70006e6270` | getter: returns the byte at `+0x5` | I |
| `0x70006e6420` | getter: extracts 50-bit field at offset 14 of `+0x0` | I |
| `0x70006e65d0` | getter: extracts 34-bit field at offset 30 of dword `+0x8` | I |
| `0x70006e6770` | getter: returns the byte at `+0xb` | I |
| `0x70006e6910` | getter: extracts 41-bit field at offset 23 of dword `+0x8` | I |
| `0x70006e6ab0` | getter: extracts 63-bit field at offset 1 of dword `+0x8` | I |
| `0x70006e6c50` | getter: extracts 42-bit field at offset 22 of dword `+0x8` | I |
| `0x70006e6df0` | getter: sums 2-bit counts stored at offset 28 | I |
| `0x70006e6f60` | getter: extracts 59-bit field at offset 5 of `+0x0` | I |
| `0x70006e7110` | getter: returns the byte at `+0x0` | I |
| `0x70006e72b0` | getter: extracts 9-bit field spanning `+0x0` and `+0x8` | I |
| `0x70006e7470` | getter: returns the dword at `+0x0` | I |
| `0x70006e7610` | getter: extracts 2-bit field spanning `+0x0` and `+0x8` | I |
| `0x70006e77c8` | getter: extracts 15-bit field spanning `+0x0` and `+0x8` | I |
| `0x70006e7900` | getter: returns 4 bits at offset 27 of dword `+0x0` | I |
| `0x70006e7a14` | getter: extracts 2-bit field spanning `+0x0` and `+0x8` | I |
| `0x70006e7b4c` | getter: returns low 5 bits of the byte at `+0x0` | I |
| `0x70006e7c60` | getter: reads a byte-indexed entry via `f_700183aa50` | I |
| `0x70006e7e44` | combines two keyed getters then tail-calls `f_700076d884` | I |
| `0x70006e7ea0` | getter: copies a multi-field record via `f_700183aa50` | I |
| `0x70006e8084` | combines two keyed getters then tail-calls `f_700076d8cc` | I |
| `0x70006e80e0` | getter: returns 0.0 unless the float lookup matches | I |
| `0x70006e81e8` | combines two float getters then tail-calls `f_700076d930` | I |
| `0x70006e823c` | getter: returns 0.0 unless matched, via `f_700076d980` | I |
| `0x70006e8350` | combines two keyed getters then tail-calls `f_700076d884` | I |
| `0x70006e83ac` | combines two keyed getters then tail-calls `f_700076d8cc` | I |
| `0x70006e8408` | packs five keyed getters and tail-calls `f_700076d904` | I |
| `0x70006e84b0` | packs four keyed getters and tail-calls `f_700076d930` | I |
| `0x70006e85f8` | packs four keyed getters and tail-calls `f_700076e028` | I |
| `0x70006e86a4` | packs three keyed getters and tail-calls `f_700076df98` | I |
| `0x70006e8714` | getter: returns 0.0 unless the `f_700185c230` lookup matches | I |
| `0x70006e881c` | getter: returns bit 26 of the dword at `+0x8` | I |
| `0x70006e8900` | getter: resolves the record via `f_700183aa50` and returns a field | I |
| `0x70006e8a10` | copies `0x410` bytes into `+0x250` and registers the record | C |
| `0x70006e8ab0` | matches a record by name with strcmp and byte `+0x26` | C |
| `0x70006e8e8c` | guards with `f_700040f3d8` then tail-calls `f_70006e8edc` | I |
| `0x70006e8edc` | looks up a record by name and compares halfword at `+0x4` | C |
| `0x70006e8fbc` | walks and validates the table, registering via `f_70018355c8` | I |
| `0x70006e948c` | maps handle in 5..`0x28` to a table byte, else 0 | I |
| `0x70006e9534` | maps handle in 5..`0x28` to 3, else 0 | I |
| `0x70006e959c` | maps handle in 0xc..`0x2e` to a table byte, else 0 | I |
| `0x70006e9624` | maps handle in 0xc..`0x2e` to 8 or 9 | I |
| `0x70006e9670` | loads the whole record table, calling `f_70018355c8` per entry | I |
| `0x70006ea334` | looks up a record keyed by roster_player_id | C |
| `0x70006ea424` | looks up a player record keyed by roster_player_id | C |
| `0x70006ea560` | matches table entries by name against the list at `+0x6c0` | C |
| `0x70006ea7bc` | maps index 0..5 to the dword table at `+0x660` | I |
| `0x70006ea7dc` | maps index 6..9 to the dword table at `+0xdb0` | I |
| `0x70006ea800` | setter: stores two 32-bit values at `+0x0`/`+0x4` and a 16-bit value at `+0x8` | I |
| `0x70006ea80c` | loads the `+0x6c0` table entry keyed by `0xd06` and posts message `0x13`; 274 ops elided | I |
| `0x70006eacc8` | forwards attribute set to `f_700183c0c8` after `f_7001843d80` | C |
| `0x70006ead18` | clears `+0x5ac` and `+0x5b0` then tail-calls `f_7001824c18`(`0x45`) | I |
| `0x70006ead34` | checks the `+0x990` byte then posts code `0x45` through `f_7001824c18` | I |
| `0x70006eae54` | returns whether `f_700076cf48` returns 2 | I |
| `0x70006eae70` | compares the buffers at `+0xc80` and `+0xc88` | I |
| `0x70006eaea0` | loads one of the Frontend Schedule career files (162, spring, tripleA, `doubleA.bin`) | C |
| `0x70006eb1b4` | returns byte at `+0x8` of the looked-up singleton | I |
| `0x70006eb1f4` | applies `schedule_constants.bin` to the looked-up object | C |
| `0x70006eb224` | loads `schedule_constants.bin` and `tripleA.bin`, builds the schedule | C |
| `0x70006eb2a0` | builds the schedule table with memset and per-entry builders | C |
| `0x70006ec0e0` | allocates `0x14` bytes and applies weekly schedule entries | I |
| `0x70006ec250` | forwards the looked-up object to `f_700180d5f4` and returns 0 | I |
| `0x70006ec290` | forwards to `f_700180d5f4` and returns the result plus 1 | I |
| `0x70006ec2d4` | returns byte at `+0x9` of the looked-up object | I |
| `0x70006ec314` | forwards the looked-up object to `f_700180d61c` | I |
| `0x70006ec354` | forwards the looked-up object to `f_700180d648` | I |
| `0x70006ec394` | forwards the looked-up object to `f_700180d700` | I |
| `0x70006ec3d4` | forwards the looked-up object to `f_700180d674` | I |
| `0x70006ec414` | forwards the looked-up object to `f_700180d6a0` | I |
| `0x70006ec454` | tests a flag of the looked-up object against `0x2fc24` | I |
| `0x70006ec49c` | calls `f_7001851080` and zeroes the stack out-slot | I |
| `0x70006ec4d8` | decodes a record into the out-struct, byte `+0x9` low 6 bits | I |
| `0x70006ec6c0` | builds a stack key from `x1`+1 and calls `f_70006ec4d8` | I |
| `0x70006ec7f0` | builds a key with `0xffff` default and calls `f_70006ec4d8` | I |
| `0x70006ec8f0` | loops key values from 1 and calls `f_70006ec4d8` | I |
| `0x70006ec990` | tests `x0` against 1, clears byte at `x2`, calls three scene helpers | I |
| `0x70006eca60` | loads code `0x13`, stores 0 at `sp-0xc`, calls six helpers | I |
| `0x70006ecbf0` | saves eight vector registers and calls six presentation helpers | I |
| `0x70006ecd80` | saves ten registers, calls `f_700076635c` after two helpers | I |
| `0x70006eceb0` | zeros stack halfword at `sp+0xe` then calls six helpers | I |
| `0x70006ed018` | reads field `+0x350`, loads halfword `+0x32`, divides by it | I |
| `0x70006ed0a0` | compares `x0` with `0x5e`, stores `0xffff` halfword, calls three helpers | I |
| `0x70006ed220` | moves `x1`,`x2` into saved registers and calls three helpers | I |
| `0x70006ed370` | stores `0xffff` and clears stack dword before three helper calls | I |
| `0x70006ed490` | clears stack halfword and calls `f_70018510a8` with a stack temp | I |
| `0x70006ed570` | passes a stack temp to `f_70018510a8`, then three more helpers | I |
| `0x70006ed6b0` | calls `f_7000759cd4` and adds the masked return into a pointer | I |
| `0x70006ed780` | loads pointer at `+0xda8`, walks a list adding a stride | I |
| `0x70006ed8d0` | reads the pointer at `+0xda8` and its first field | I |
| `0x70006eda20` | calls `f_70018510a8` and branches on its low return bit | I |
| `0x70006edb40` | calls `f_70018510a8` and branches on the returned low bit | I |
| `0x70006edc60` | calls `f_70018510a8`, tests low bit, calls two helpers | I |
| `0x70006eddc0` | calls `f_70018510a8` and returns early on a low-bit test | I |
| `0x70006edf20` | calls `f_70018510a8` then returns 0 from both exits | I |
| `0x70006ee080` | calls `f_70018510a8` then returns 0 on both branch exits | I |
| `0x70006ee1e0` | calls `f_70018510a8` and runs 110 omitted ops on the result | I |
| `0x70006ee3e0` | calls `f_70018510a8` over a caller stack buffer, 118 ops omitted | I |
| `0x70006ee5e0` | clears two stack temps, calls `f_70006ec4d8`, returns byte at `sp+0xa` | I |
| `0x70006ee610` | clears stack dword at `sp+0xa` and calls six presentation helpers | I |
| `0x70006ee720` | clears stack halfword and passes `sp-0xc` as third argument | I |
| `0x70006ee860` | calls `f_7000651f98` first, then three helpers with saved args | I |
| `0x70006ee9a0` | clears stack halfword then calls `f_70007696a4` and `f_7001825e70` | I |
| `0x70006eeb60` | reads pointer at `+0xda8` then calls five helpers over 132 ops | I |
| `0x70006eed90` | saves eight vector registers then forwards to six helpers | I |
| `0x70006eef9c` | calls `f_70018510a8` then five container helpers on `x0`,`x1` | I |
| `0x70006ef0ac` | calls `f_70018260f0`, sets mode 7, tests the sign bit | I |
| `0x70006ef3a4` | calls two container getters and returns the difference `x8`-`x9` | I |
| `0x70006ef448` | empty vtable slot 0 stub, 5 lines: prologue and return only | I |
| `0x70006ef44c` | constructs an intrusive list: self-pointers at +0 and `+0x18`, clears `+0x50` | I |
| `0x70006ef4a0` | tests global at `+0x5b8`, stores it through `x0`, returns 0/1 | I |
| `0x70006ef4d0` | tests global at `+0x5b8`, stores it through `x0`, returns 0/1 | I |
| `0x70006ef500` | allocates a `0xd0`-byte object with operator new, caches at `+0x7e0` | I |
| `0x70006ef568` | 843-line scheduler: dispatches on a schedule id (`x1` <= `0x3e`) to one of the `ScheduleTo`* transitions | C |
| `0x70006f0134` | calls `f_700076c680`, queries mode `0x13`, adds 1 to `x20` | I |
| `0x70006f0200` | tests pointer at `+0x5b8` then frees it with `f_70005b19d0` | I |
| `0x70006f02e4` | reads 32-bit stack argument at `sp+0x50` and calls two helpers | I |
| `0x70006f03b4` | loads code `0x13` and forwards six arguments to six helpers | I |
| `0x70006f04c8` | returns when `x1` is null, else checks state and memsets buffers | I |
| `0x70006f0648` | builds a two-part label in the "`%s (%s)`" shape (memset buffer plus formatters) and posts it | C |
| `0x70006f10d0` | tests byte at `+0x810` then calls `f_70006f1360` when set | I |
| `0x70006f1360` | zeros a stack byte, saves `x8`, calls five string helpers | I |
| `0x70006f1540` | queries mode 6 via `f_70006e04b0` and branches on the result | I |
| `0x70006f15e4` | dispatch routine: posts id `0x14`, then walks entries through `f_700076c360` and `f_70006e04b0` | I |
| `0x70006f19c8` | compares the mode`-0x13` byte against 4 then memcpys into a buffer | I |
| `0x70006f1a20` | memsets a stack buffer and calls the `EMPTY`-string helpers | I |
| `0x70006f1ba4` | returns early on null `x1`, else compares mode byte with 4 | I |
| `0x70006f1c6c` | memsets then snprintfs into a buffer using args `x1`,`x2` | I |
| `0x70006f1e48` | tests byte at `+0xc5` after the state check, then logs | I |
| `0x70006f1f54` | looks up field `0xd06` in the table at `+0x6c0` | I |
| `0x70006f2144` | memsets a stack buffer and formats with the ,00%d string | I |
| `0x70006f22dc` | state check then fills a buffer through the `EMPTY`-string helper | I |
| `0x70006f2410` | memsets a stack buffer, looks up `0xd06`, formats ,00%d | I |
| `0x70006f25e4` | state check then fills an `EMPTY`-string buffer via memset | I |
| `0x70006f270c` | state check then reads table field `0xd06` at `+0x6c0` | I |
| `0x70006f2908` | state check then fills an `EMPTY`-string buffer via memset | I |
| `0x70006f2a30` | fills two `EMPTY`-string buffers after the state check | I |
| `0x70006f2b6c` | memsets and snprintfs a stack buffer after the state check | I |
| `0x70006f2d04` | memsets and formats two arguments with the ,00%d string | I |
| `0x70006f2e84` | memsets and formats two arguments with the ,00%d string | I |
| `0x70006f3004` | reads table field `0xd06` at `+0x6c0` after the state check | I |
| `0x70006f3154` | state check, `0xd06` lookup and memset in one pass | I |
| `0x70006f32c8` | increments the counter at `+0x5c8` when the state check passes | I |
| `0x70006f3450` | long body: state check, `0xd06` lookup, mode 6 query | I |
| `0x70006f3644` | formats a contract/money figure with snprintf in the "`%d.%dM`" pattern | C |
| `0x70006f37ec` | selects mode index 4 then calls `f_70008a7d30` over 442 ops | I |
| `0x70006f38d4` | formats the three-part "`%s %s^n^^n^%s`" line into a padded buffer | C |
| `0x70006f3c0c` | builds the "`%d/%d`" progress counter and pushes it to the UI layer | C |
| `0x70006f3ff8` | allocates `0x30` bytes via `f_70008b84b0` and clears its first field | I |
| `0x70006f4054` | second "`%d/%d`" counter builder: masks the posted id with `0xfc` and reads through `f_70007695f8` | C |
| `0x70006f4484` | `0xd06` field lookup at `+0x6c0` plus memset over 260 ops | I |
| `0x70006f493c` | state check then calls `f_7000889164` and the string helpers | I |
| `0x70006f4a58` | calls `f_70018c16b0` and scales by the `0x8889` magic constant | I |
| `0x70006f4c3c` | schedules RTTS amateur celebration `0x2d` when the state check passes | C |
| `0x70006f4c74` | schedules RTTS amateur celebration `0x2e` when the state check passes | C |
| `0x70006f4cac` | schedules RTTS amateur celebration `0x2f` when the state check passes | C |
| `0x70006f4ce4` | returns on null `x1`, else snprintfs a formatted string into a buffer | I |
| `0x70006f4fd4` | large `EMPTY`-string body ending in snprintf with width `0x1f` | I |
| `0x70006f51c0` | contracts-table formatter: builds the padded single-name cell then the two-name label with snprintf | C |
| `0x70006f5520` | 688-op `EMPTY`-string builder guarded by the state check | I |
| `0x70006f5730` | concatenates padded name cells with strcat into the contracts string, using the `EMPTY` sentinel | C |
| `0x70006f5c10` | two-name label builder with a `0x18` stack slot guard that hands off to `f_70008a78ac` | C |
| `0x70006f6118` | two-name label builder for the `x2` != 0 case, writing through `f_70008a78ac` and `f_700070d47c` | C |
| `0x70006f62a0` | reads halfword at `+0x152` and snprintfs with width 5 | I |
| `0x70006f6464` | two-name label builder taking three args; builds the text only when `x3` != 0 | C |
| `0x70006f65e4` | another two-name label builder with the `x3` != 0 guard and a `f_7000c9e854` formatting tail | C |
| `0x70006f675c` | formats a money figure as "`%.2fM`" with snprintf after reading the record via `f_70008a78ac` | C |
| `0x70006f69f8` | two-name label builder with the `x2` != 0 guard and `f_7000480d58`/`f_700047f664` value reads | C |
| `0x70006f6b90` | shared two-name label builder used by two call sites, guarded by `x2` != 0 | C |
| `0x70006f6d30` | two-name label builder that posts id `0x13` and appends the `EMPTY` sentinel | C |
| `0x70006f6e58` | 160-line two-name label builder with the `EMPTY` sentinel and `f_70004bb3b0` value formatting | C |
| `0x70006f70a8` | twin of `0x70006f6e58` (same single caller and callees) for the other field variant | C |
| `0x70006f72f8` | loads code `0x13`, memsets and snprintfs a formatted entry | I |
| `0x70006f7520` | passes a `0x100`-byte stack buffer to `f_700183b3c0` when `x1` non-null | I |
| `0x70006f774c` | returns on null `x1`, else reads its first pointer and memsets | I |
| `0x70006f7a08` | zeroes a large stack buffer then calls `f_700183b3c0` on `x1` | I |
| `0x70006f7bf8` | formats two strings with the `%s`. `%s` template and `EMPTY` fallback | I |
| `0x70006f7e20` | builds a 0x7-tagged entry with snprintf and memset | I |
| `0x70006f7fbc` | passes field `+0x760` as an out pointer into the snprintf path | I |
| `0x70006f8164` | builds a 0x8-tagged entry using the `EMPTY` string and snprintf | I |
| `0x70006f82d4` | builds a 0xa-tagged entry with snprintf into a stack buffer | I |
| `0x70006f850c` | builds a 0xb-tagged entry with the `EMPTY` string fallback | I |
| `0x70006f86d8` | dispatches entry type 0xc and calls `f_7000000f10` | I |
| `0x70006f89c8` | builds a 0xd-tagged entry with the `EMPTY` string fallback | I |
| `0x70006f8b90` | entry type 0xe: zeroes fields, calls `f_7000000f10` | I |
| `0x70006f8d8c` | entry type 0xf with 754 omitted ops, the largest of the family | I |
| `0x70006f8f34` | two-name label builder that copies with strncpy and formats the value via `f_70004bb3b0` | C |
| `0x70006f91a8` | posts id `0x13` and builds a two-name label unless the read id byte equals 4 | C |
| `0x70006f93d8` | same id-byte-4 guarded label builder as `0x70006f91a8`, serving the other caller | C |
| `0x70006f9608` | two-name label builder: loads the row with `f_700076c680` then requests column 8 via `f_700076c360` | C |
| `0x70006f9834` | twin of `0x70006f9608` that requests column 9 instead of 8 | C |
| `0x70006f9a60` | two-name label builder that requests column 7 via `f_700076c360` and then reads with `f_700067e500` | C |
| `0x70006f9bec` | state-guarded body of 629 ops, zeroes a large stack block | I |
| `0x70006fa040` | 319-line two-name label builder that posts id `0x13` and fills a stack cell | C |
| `0x70006fa4d8` | two-caller label builder zeroing a `0x200`-byte buffer then formatting via `f_70004ba010` | C |
| `0x70006fa71c` | memsets `0x200` bytes after the state check, then 907 ops | I |
| `0x70006fa860` | 868-line column-label builder mixing record reads (`f_7001825c20`/`f_7001825660`) with strcat | C |
| `0x70006fb50c` | formats a minor-league money value with snprintf in the "`%d.%dM`" shape | C |
| `0x70006fb7cc` | stores `x1` at `+0xc1` and size `0x24`, long body | I |
| `0x70006fb8bc` | label builder guarded by `f_70008a78ac` then `f_70018199e4`, writing snprintf output | C |
| `0x70006fba10` | short label builder reading the `+0xc8` field after the two guards | C |
| `0x70006fbad8` | the same `+0xc8` label builder, reached from caller `0x70007b2e98` | C |
| `0x70006fbba0` | the same `+0xc8` label builder, reached from caller `0x70007b3634` | C |
| `0x70006fbc68` | label builder that tests `f_700076c320` and zeroes a `0x200`-byte buffer | C |
| `0x70006fbe24` | label builder writing into the `x29-0xf8` stack buffer with the `EMPTY` sentinel | C |
| `0x70006fbfa4` | state-guarded helper ending in string and log calls | I |
| `0x70006fc09c` | schedules `ManuallySimmedAmateurDraft` when the state check passes | C |
| `0x70006fc204` | zeroes three stack slots then snprintfs a formatted string | I |
| `0x70006fc350` | requires non-null `x19` and a passing state check before memset | I |
| `0x70006fc470` | builds a `0x12`-tagged entry with memset and snprintf | I |
| `0x70006fc59c` | queries `f_700076c320` and branches on its low bit | I |
| `0x70006fc728` | adds `0x581` to a pointer offset after two state checks | I |
| `0x70006fc89c` | dispatches tag `0x14` into the shared buffer builder | I |
| `0x70006fcae8` | reads `x1`'s first field and zeroes two stack slots | I |
| `0x70006fcd48` | applies a 4-byte alignment mask to a pair of fields | I |
| `0x70006fd0b0` | requires non-null `x1` and `x2`, sets code `0x1a`, clears `x19` | I |
| `0x70006fd118` | clamps argument `x2` against 2 and selects code `0x9d` | I |
| `0x70006fd290` | returns on null `x1`, else calls `f_7000713714` and `f_70006fd118` | I |
| `0x70006fd5a4` | memsets `0x200` bytes then builds an entry via `f_70006fd118` | I |
| `0x70006fd830` | tag `0x17` entry builder ending in `f_70008a0b00` | I |
| `0x70006fdb78` | schedules the contract-reveal presentation: tests `f_7000aa617c` then calls `f_70008a0b00` | C |
| `0x70006fdbd8` | schedules the last-chance-opportunity presentation, body identical to `0x70006fdb78`; not ASTC code | C |
| `0x70006fdc38` | tag `0x18` entry builder with memset and snprintf | I |
| `0x70006fde80` | stores `x1` at `+0x60` and tag `0x1d` on the stack | I |
| `0x70006fe0a0` | stores `x1` at `+0x60`, checks its first field, builds `EMPTY` text | I |
| `0x70006fe2a0` | 283-line label builder calling `f_7000725020`/`f_7001825c20` around a `0x2e8` stack block | C |
| `0x70006fe6b4` | shows the presentation: `f_7000725020`/`f_7000725070` then `f_70008a0b00` | C |
| `0x70006fe780` | virtual dispatch: stores `+0x68` when flag `+0xc0` set, then calls vtable slot | I |
| `0x70006fe7a4` | deleting destructor tail: tail-calls the free/operator delete routine | I |
| `0x70006fe7a8` | pointer-to-member thunk: adds (`+0x20` >> 1) to the `+0x10` base then tail-dispatches | I |
| `0x70006fe7c4` | advances base by `+0x5d0` and installs the pointer from `+0xa80` | I |
| `0x70006fe7d0` | vtable slot 228: rebinds the two pointers at `x19+0x5d0` to the `+0xa80` sub-object | I |
| `0x70006fe830` | resets fields `+0x5f4`/`+0x368`/`+0x370` then memsets `0x6838` bytes | I |
| `0x70006fe8d0` | reads count at `+0x36c`, tail-calls `f_700181a970` after three sub-calls | I |
| `0x70006fea30` | clears a stack dword then walks a container through six helpers | I |
| `0x70006fece0` | walks entries, converting a float and storing halfword at entry+6 | I |
| `0x70006fee60` | clamps index between fields `+0x370` and `+0x374`, wrapping at `0x81` | I |
| `0x70006fefc0` | memsets `0x6838` bytes then rebuilds the table via `f_70006ff410` | I |
| `0x70006ff410` | sorts the list with qsort after masking bits `0xfc00` | I |
| `0x70006ff9d0` | memsets `0x140` bytes and qsorts a secondary list | I |
| `0x70006ffc04` | qsort comparator on halfwords at `+0x6`, returns their difference | I |
| `0x70006ffc50` | memsets `0x6838` bytes then rebuilds via `f_70006ff410` | I |

</details>
<details>
<summary><code>0x7000700000</code> to <code>0x700073ffff</code> · 333 functions</summary>

| Address | Role | Tag |
|---|---|---|
| `0x7000700110` | rebuilds a sorted table: `f_70006fee60` then `f_70006ff410` | I |
| `0x7000700860` | calls `f_70006fee60` then `f_70006ff410` to refresh the table | I |
| `0x7000700a20` | qsorts the container after a callback and a string lookup | I |
| `0x7000700c80` | largest table rebuild: 936 ops ending with the `+0x374` bound test | I |
| `0x7000701bc0` | tags the request `0x14` with subtype 2 and calls six builders | I |
| `0x7000701e5c` | stores the count from `x1+0xc` at `+0x36c` and rebuilds all tables | I |
| `0x7000701ee4` | looks up `x1` through the pointer at `x0`, guarded twice | I |
| `0x7000701f94` | looks up by the 16-bit id at `+0x98`, guarded on nulls | I |
| `0x70007020c8` | looks up by the 16-bit id at `+0x98`, guarded on nulls | I |
| `0x70007021fc` | clears the table with `f_70006fe830`, compares `x0` with 1, rebuilds | I |
| `0x7000702770` | large rebuild routine with 568 omitted ops, calls `f_70007021fc` | I |
| `0x7000702fc0` | walks the container, memsets a scratch buffer, six helper calls | I |
| `0x7000703314` | qsort comparator on 16-bit keys at `+0x6`, returns the difference | I |
| `0x7000703360` | dispatches a roster action through five f_700077xxxx helpers, tail `f_7000703cb0` | I |
| `0x70007034f0` | reads the counter at base`+0x798` and compares it with 1 | I |
| `0x70007035d0` | rejects index above `0x1d`, then queries `f_70007695f8` | I |
| `0x7000703768` | rejects index above `0x1d` then runs 179 omitted ops | I |
| `0x7000703a30` | checks `f_70007695f8` then builds and inserts a row | I |
| `0x7000703cb0` | dumps one notification map entry in the brace format and recurses into `f_7000704b34` | C |
| `0x7000703fa0` | decrements the index `x1` and rebuilds two tables | I |
| `0x7000704310` | returns a byte from `f_70006ec3d4` when `f_70007695f8` is true, else forwards | I |
| `0x7000704338` | returns a byte via `f_70006ec3d4` with mode `0x14` fallback | I |
| `0x70007043c4` | index guard `0x1d` then inserts a row via `f_7000704e50` | I |
| `0x70007045bc` | index guard `0x1d` then counts via `f_70007631c4` | I |
| `0x7000704768` | returns the sum of `f_7000705d5c` and `f_70007631c4` for `x0` | I |
| `0x7000704798` | index guard `0x1d` then builds a row with `f_70007055b0` | I |
| `0x7000704990` | looks up via `f_700077a414` then calls `f_70007049f0` | I |
| `0x70007049f0` | ends by tail-calling `f_7000704b34` with code `0xf4` | I |
| `0x7000704b34` | 22-caller dispatch on ids 0..8 into the notification handlers | I |
| `0x7000704e34` | constant helper: returns `0xf4` | I |
| `0x7000704e3c` | 12-caller wrapper that calls `f_7000704b34` with `x1` = 0 | I |
| `0x7000704e50` | shared row inserter: 208 omitted ops with a signed bound test | I |
| `0x7000705194` | index guard `0x1d` then inserts via `f_7000704e50` over 278 ops | I |
| `0x70007055b0` | index guard `0x1d`, saves 16 vector registers, converts a float | I |
| `0x70007058c0` | builds a row then calls `f_700070ffc4` with a zero argument | I |
| `0x7000705aa0` | index guard `0x1d` then calls `f_70007058c0` and `f_700070cf04` | I |
| `0x7000705bac` | returns one of two pointers selected by a bit test on `x0` | I |
| `0x7000705d5c` | calls `f_700185c110` then `f_700070cf04` and returns `x20` | I |
| `0x7000705ef0` | reads the 32-bit id at `+0x4c` and dispatches row building | I |
| `0x7000706100` | reads from base`+0x760` and builds an entry with `f_700073a5b0` | I |
| `0x70007062f4` | builds a row with mode `0x14` and calls `f_70007457b0` | I |
| `0x7000706534` | negates the byte returned by `f_70006ec3d4`, guarded by `f_70007695f8` | I |
| `0x70007065dc` | queries mode `0x24` for `x1` and returns a less-or-equal flag | I |
| `0x7000706648` | mode `0x24` lookup then a row build with three arguments | I |
| `0x70007066ec` | inserts row type `0x23` with `x2`=1 and returns a bound flag | I |
| `0x7000706740` | seeds `0xffff` bounds into a stack temp then calls `f_7000706790` | I |
| `0x7000706790` | 457-op row builder ending with `f_700077aa90` and tail `f_700077ab20` | I |
| `0x7000706e90` | row builder that tail-calls `f_7000707158` after `f_700077a88c` | I |
| `0x7000707154` | thin forwarder: tail-calls `f_7000707158` unchanged | I |
| `0x7000707158` | looks up via `f_700076ab04` then tail-calls `f_700077ab20` | I |
| `0x7000707250` | builds the 64-bit constant `0x4c00004b40` then inserts rows | I |
| `0x7000707304` | sort predicate comparing the leading floats of two objects | I |
| `0x7000707330` | looks up an object via `f_700183aa74` and walks its first pointer | I |
| `0x7000707480` | large builder saving 16 vector registers, ends with a null check | I |
| `0x7000707ad0` | looks up a player by name on a team and logs the could-not-find error when missing | C |
| `0x7000707e64` | double null guard then calls `f_70018c16b0` and `f_7000711e1c` | I |
| `0x7000708018` | passes an out-pointer at `sp+0x18` into `f_7000707e64` | I |
| `0x7000708150` | memsets `0x14a0` bytes then calls four section builders | I |
| `0x7000708230` | section builder initialising 3 elements, reads a stack byte at `0x319` | I |
| `0x7000708450` | stores the third argument on the stack and calls four helpers | I |
| `0x7000708620` | large section builder saving vector regs, calls `f_70006ba5a0` | I |
| `0x7000708a20` | byte-selects a section and rebuilds its entries over 177 ops | I |
| `0x7000708cf4` | calls `f_7000708d18` then tail-calls `f_7000708e40` on the same object | I |
| `0x7000708d18` | queries two container bounds then rebuilds entries | I |
| `0x7000708e40` | clears two stack slots then walks the container over 229 ops | I |
| `0x7000709210` | clears the out slot, reads table `+0x6c0`, returns a bounds flag | I |
| `0x70007092f0` | guarded entry rebuild with memset and 216 omitted ops | I |
| `0x7000709690` | null-guards `x0` and `x1` then looks up through `x0`'s first field | I |
| `0x70007097d0` | branches on mode `0x14` being 4, then calls both builders | I |
| `0x7000709848` | rebuilds entries with three container queries and `f_70006ed220` | I |
| `0x7000709c28` | iterates the container calling `f_7000709e30` and `f_700070a080` per item | I |
| `0x7000709e30` | guarded rebuild writing `x20` to the out slot and returning 1 | I |
| `0x700070a080` | same rebuild as above but guarded on the third argument `x3` | I |
| `0x700070a290` | returns whether the 64-bit field at `+0x74` is above a threshold | I |
| `0x700070a2d0` | returns early on null `x0`, else runs a 129-op rebuild | I |
| `0x700070a530` | RTTS celebration handler calling `f_700071e730` and `f_700073d5b0` | I |
| `0x700070a840` | memsets `0x1680` bytes at `+0x90` then formats with `%s` `%s` | I |
| `0x700070ab70` | memsets and qsorts a table, 305 omitted ops | I |
| `0x700070b0c0` | iterates a table with a wrapped index, 481 omitted ops | I |
| `0x700070b890` | table walk saving vector regs, calls `f_700070cf84` and `f_700070bf30` | I |
| `0x700070bbfc` | returns on null `x0`, then tests the byte at +8 against `0xff` | I |
| `0x700070bf30` | queries mode `0x24` and builds entries with `f_700070d07c` | I |
| `0x700070c38c` | returns when `x1` is null, else passes byte +8 as an index | I |
| `0x700070c4ac` | queries a roster record via `f_700070cd50` then dispatches to `f_700070c59c` | I |
| `0x700070c59c` | formats a '`%s` `%s`' label when `f_700070cd50` succeeds via `f_70006f6118` | I |
| `0x700070c7a0` | reads manager`+0x760` float at `+0x40` then calls `f_700070d07c` | I |
| `0x700070c920` | forwards the saved argument to `f_700070d07c` then tail-calls `f_700070bbfc` | I |
| `0x700070c964` | one-argument forwarder: sets `x1` = 1 and tail-calls `f_700070bbfc` | I |
| `0x700070c96c` | validates `x1` then calls `f_700070d374` and `f_700070c38c`, returns bool | I |
| `0x700070ca64` | forwards object`+0x80` to `f_700070ab70` then `f_700070b0c0` | I |
| `0x700070cab0` | indexes the `0x978` byte table by an id clamped to 5 | I |
| `0x700070cb38` | serialises a record keyed by 16-bit `+0x154` into a buffer | I |
| `0x700070cd50` | writes the 16-bit key at `+0x154` into the caller buffer | I |
| `0x700070cdc8` | clears byte `+0x19c` and dword `+0x14c` on a player, returns 0 | I |
| `0x700070ce04` | lookup storing a 64-bit result at the caller pointer | I |
| `0x700070ce84` | lookup storing a result via `f_700181ad34`, returns a success bit | I |
| `0x700070cf04` | lookup storing a result via `f_700181adb8`, returns a success bit | I |
| `0x700070cf84` | writes the `+0x154` key and a second field through `f_700183605c` | I |
| `0x700070d064` | returns bit 0 of byte `+0x19f`, else 1 | I |
| `0x700070d07c` | large serialiser writing the `+0x154` key and fields via `f_7001835bac` | I |
| `0x700070d374` | calls `f_7001819798` then returns `0x71b0` or a computed value | I |
| `0x700070d3f0` | calls `f_700070d47c` on the index then `f_7001819648` | I |
| `0x700070d47c` | reads 16-bit id `+0x152` and walks team rosters via `f_700185c420` | I |
| `0x700070da60` | switch-dispatched state machine calling `f_70018199c0` and memset | I |
| `0x700070de78` | iterates records with `f_700183b3c0` and `f_7001844250` | I |
| `0x700070e470` | maps `x0` through float compares to a value 0..3 | I |
| `0x700070e4a0` | resets fields `+0x38` and `+0x40` then rebuilds via `f_700070d47c` | I |
| `0x700070e620` | reads `+0x760+0x40` then calls `f_700070e4a0` and `f_7000672140` | I |
| `0x700070e6f0` | calls `f_700070e4a0` then keys on the 16-bit field `+0x152` | I |
| `0x700070e760` | counts up to `0x2d0` calling `f_7001835fa8` per item | I |
| `0x700070e7ac` | calls `f_700070e7dc` then tail-calls `f_70017cc704` | I |
| `0x700070e7dc` | resets `+0x14c` and re-registers the player keyed by `+0x152` | I |
| `0x700070e89c` | forwards manager`+0x760` through `f_700070e7dc` and `f_70018189e8` | I |
| `0x700070e92c` | compares the item nibble `+0x8` with the index, calls `f_700070e9a0` | I |
| `0x700070e9a0` | prologue-heavy helper saving v8-v15 around one `f_700185a080` call | I |
| `0x700070eb3c` | tests flag bit 11 of `+0x8` then tail-calls `f_700070ec54` | I |
| `0x700070ec54` | copies the 16-bit field `+0x76` and tail-calls `f_700070f038` | I |
| `0x700070ed74` | stores `x0` at +0 and patches state via `f_700070e9a0` | I |
| `0x700070edd8` | splits packed `x0` into two nibbles then calls `f_700070e9a0` | I |
| `0x700070ee58` | writes +0 and byte `+0xa`, then tail-calls `f_700070ec54` | I |
| `0x700070eee8` | copies dword +0, 16-bit `+0x8` and byte `+0xa` of an item | I |
| `0x700070efe0` | copies the blob at `+0x8a0` into `x19` with memcpy | I |
| `0x700070f038` | switches on `x0-0x33` over `0x44` and calls `f_700073d260` | I |
| `0x700070f44c` | classifies `x0` by compares against `0x44`, `0x4d` and `0x54` | I |
| `0x700070f478` | range-checks `x0` against `0x1d` then calls `f_700077aa00` | I |
| `0x700070f624` | compares two nibbles of `+0x8` and tests the `0x300` bits | I |
| `0x700070f650` | returns the `+0x8` value when nibble and `0x300` tests pass | I |
| `0x700070f680` | tests the high bits of player record field `+0x74` | I |
| `0x700070f720` | clears a structure then builds it via `f_700073d4d0` and `f_70018388f0` | I |
| `0x700070fc64` | calls `f_700076c360` with 8 then `f_7000777800` | I |
| `0x700070fd50` | checks record field `+0x20` against `0x300` then calls `f_70007aa010` | I |
| `0x700070fe04` | guards on the record pointer then calls `f_700070ec54` and `f_70007aa010` | I |
| `0x700070fe8c` | checks field `+0x20` against `0x300` then calls `f_70007aa010` | I |
| `0x700070ff40` | guards on the record then calls `f_700070ec54` and `f_70007aa010` | I |
| `0x700070ffc4` | gates on a flag bit then tail-calls `f_7000710d60` with zero args | I |
| `0x7000710034` | calls `f_70007100f4` then `f_700071029c` with the forwarded arguments | I |
| `0x70007100f4` | calls `f_70007104ec` and `f_70007105f0`, clamps to `0xea60` | I |
| `0x700071029c` | walks linked records via `f_7001844170` and sets a flag word | I |
| `0x700071047c` | tests bits `0xfc0000000000` of the record field `+0x74` | I |
| `0x70007104ec` | clamps a computed value between `0x14` and the limit | I |
| `0x70007105f0` | dispatches to `f_7000710710` then `f_70007107e4` and `f_70007108d0` | I |
| `0x7000710710` | tests bit 0 of dword `+0x70` after `f_70007695f8` | I |
| `0x70007107e4` | masks dword `+0x70` with `0x1ff` and validates via `f_70018260f0` | I |
| `0x70007108d0` | looks up via `f_700183aa74` then `f_70018260f0`, returns 1 | I |
| `0x70007109cc` | reads the low nibble of `+0x20` and calls `f_700071228c` | I |
| `0x7000710ac0` | returns the shared constant built from `0xe6e0` and `0xb0000`, used by 25 callers | I |
| `0x7000710acc` | calls `f_7000710bfc` and `f_7000710d60` for a roster action | I |
| `0x7000710bfc` | calls `f_7000680960` with `0x96` then averages two values | I |
| `0x7000710d60` | main roster action: resolves via `f_700183aa74` then updates via `f_700071228c` | I |
| `0x70007111fc` | advances the counter at +0 by a fixed step, stores it back | I |
| `0x7000711274` | aggregates stats by calling `f_70007114f4` and `f_700071166c` | I |
| `0x70007114f4` | accumulates a float from `f_7000767844` and `f_700182037c` | I |
| `0x700071166c` | collects via `f_700070d3f0` then maps through `f_700070e470` | I |
| `0x70007117b4` | reads a dword from the `+0x1c0` table as the float result | I |
| `0x700071191c` | loads dword +0 and 16-bit `+0x8` then serialises via `f_7001843da0` | I |
| `0x7000711a30` | resolves via `f_7001844170` and sets float registers v3 and v4 | I |
| `0x7000711b1c` | common stat lookup keyed on `+0x20`, calls `f_7000711c48` | I |
| `0x7000711c48` | compares values from `f_70007696a4` and `f_70007695f8`, returns bool | I |
| `0x7000711d60` | reads id at `+0x1d6` then calls `f_700065272c` and `f_70017c2534` | I |
| `0x7000711dcc` | calls `f_7000710d60` with flags 1, 1, 0 and returns 60000 | I |
| `0x7000711e1c` | calls `f_7000711b1c` then clamps the `f_7000742c70` result | I |
| `0x7000711ef8` | clamps a computed float between two bounds and returns the selected bound | I |
| `0x7000712018` | returns `0x2ae0a540` unless `f_7000def868` returns 10 | I |
| `0x7000712064` | branches on record dword `+0x1c` then calls `f_7000711e1c` | I |
| `0x7000712114` | derives a 1..3 step from `f_70018c16b0` times `0x51eb851f` | I |
| `0x70007121e0` | calls `f_7000711b1c` then `f_7000742c70` and `f_7000711ef8` | I |
| `0x700071228c` | validates via `f_70007108d0` then compares via `f_7000711c48` | I |
| `0x70007124e0` | clears a `0xd070` buffer then qsorts the collected records | I |
| `0x7000712694` | builds one sort entry via `f_7000710d60` and `f_70007177cc` | I |
| `0x7000712820` | compares keys from `f_70007177cc` and calls `f_7000710d60` | I |
| `0x70007129f0` | adds or removes a record at manager`+0x760` via `f_700181ac54` | I |
| `0x7000712ae0` | activates a roster file, walking players through `f_700070ec54` | I |
| `0x7000712fa4` | returns 0 unless byte `+0x392` is clear and `x1` passes 3 | I |
| `0x700071300c` | returns byte `+0xa5` of the resolved record | I |
| `0x7000713058` | gates on `f_7001825f60` then calls `f_70007130e8` | I |
| `0x70007130e8` | inserts into manager`+0x760` using `f_70018387f8` and `f_7001838600` | I |
| `0x7000713450` | removes a player, logging through `f_700073c700` on failure | C |
| `0x7000713714` | returns whether byte `+0xa2` is set, else calls `f_70006abc34` | I |
| `0x7000713778` | evaluates `f_700184a7f0` and `f_7001849974` then gates on `f_70006abc34` | I |
| `0x70007139f4` | returns 1 when byte `+0xa6` is non-zero | I |
| `0x7000713a20` | ANDs the `+0xa6` flag with the inverse of `f_70006abc34` | I |
| `0x7000713ad0` | reads dword `+0x63c` and rebuilds a list via `f_7001838ed4` | I |
| `0x7000713d5c` | removes a player keyed at `+0x98`, error-logs via `f_700073c700` | C |
| `0x7000713e1c` | sort comparator on floats at `+0x4`, returns -1, 0 or 1 | I |
| `0x7000713e60` | tests the count at `+0x6c0+0x38` then calls `f_70006b3ac0` | I |
| `0x7000713f20` | walks records at `+0xef8` with `f_7000741fc0` and `f_70006667dc` | I |
| `0x70007140d0` | links container `+0x6c0` with list `+0xef8` via `f_700181ac54` | I |
| `0x70007141a0` | allocates a node with operator new and memmoves elements | I |
| `0x7000714460` | large stats parse over the `f_70017ccc58` stream calling `f_7000666de0` | I |
| `0x7000715084` | reads an integer from stream `f_70017ccc58` through `f_70017cce60` | I |
| `0x70007150c4` | reads a byte from the stream then returns constant 4 | I |
| `0x7000715110` | reads from stream `f_70017ccc58` then calls `f_70017cccf0` | I |
| `0x7000715150` | reads a byte from the stream then returns constant 3 | I |
| `0x700071519c` | reads a byte from the stream then returns constant 1 | I |
| `0x70007151e8` | collects and qsorts records via `f_700073d800` and `f_7000766314` | I |
| `0x7000715590` | clears and fills the `+0x420` table, reading dword `+0x278` | I |
| `0x7000715b9c` | bounds-checks `x0`-1 against `0xc7` then reads the `0xc9c` table | I |
| `0x7000715bc0` | encodes one row via `f_7000667654` and `f_70006675f4` | I |
| `0x7000715d5c` | stream reader validating `x0`<=`0x1d` then reading via `f_70017ccc58` | I |
| `0x7000716690` | clears and fills rows via `f_700066662c` and `f_7000666648` | I |
| `0x7000716fd0` | iterates the `+0x420` table with `f_7001838abc` and `f_70018389a0` | I |
| `0x70007170f4` | maps `x0` below 10 through `f_7000667654` then `f_7000667728` | I |
| `0x70007171cc` | looks up the `0xb80` table indexed by byte `x0` up to `0x11` | I |
| `0x70007171f0` | loads a pair from `+0xef8` and calls `f_70007172c0` | I |
| `0x70007172c0` | encodes rows after memset using `f_700073d800` and `f_7000667688` | I |
| `0x7000717744` | reads a stream value into the caller out pointer | I |
| `0x70007177cc` | reads the first 32-bit field of the stream record | I |
| `0x7000717810` | looks up via `f_7001825e00` and returns the count minus one | I |
| `0x7000717914` | sums a size via `f_7001811df0` then adds `0x12` | I |
| `0x7000717984` | adds two sizes from `f_7001811df0` and returns the total | I |
| `0x7000717a00` | reads stream fields for a positive index, returns a clamped value | I |
| `0x7000717bb8` | reads three stream fields into the caller array | I |
| `0x7000717d50` | tests byte `+0x420+0x14` then calls `f_70007171f0` | I |
| `0x7000717d8c` | checks the `+0x14` flag then retries `f_70007171f0` | I |
| `0x7000717f8c` | dispatches a stats page to `f_70007151e8` and `f_7000714460` | I |
| `0x700071802c` | stores the `f_7000718060` result at `+0x722` | I |
| `0x7000718060` | fills a row via `f_7000717a00` and `f_7000717bb8` | I |
| `0x7000718190` | reads byte +2 of a 3-byte row at `+0x8c8` for index<=9 | I |
| `0x70007181c0` | reads byte +0 of the 3-byte row at `+0x8c8` for index<=9 | I |
| `0x70007181f0` | clears the `+0x6c0` container and appends via `f_700073bd90` | I |
| `0x70007183b0` | reads the count at `+0x6c0+0x38` then calls `f_70007aa010` | I |
| `0x7000718538` | writes byte from `+0x420+0xc` to the caller byte pointer | I |
| `0x7000718640` | reads a stats section via `f_70017ccc28` and `f_70017e33a0` | I |
| `0x7000718f60` | large section reader over `f_70017ccc28` with `f_70017ccff0` | I |
| `0x7000719e00` | reads a stream section then rebuilds via `f_700077b6a0` | I |
| `0x700071a340` | qsorts the loaded rows then calls `f_7000718f60` | I |
| `0x700071a7d0` | largest stream parser reading sections via `f_70017cd008` and `f_70017cd03c` | I |
| `0x700071bb10` | copies and checksums a block with memcpy and `f_70018c1360` | I |
| `0x700071c6e0` | finds the row for id `x0`&`0xffff` then calls `f_7000715bc0` | I |
| `0x700071c780` | treats a `0xffff` id as wildcard, calls `f_7000667540` | I |
| `0x700071c830` | returns 1 when count `+0x420+0x8` is zero and byte `+0xc`>=3 | I |
| `0x700071c850` | converts the `f_7000718060` row value to a fixed-point int | I |
| `0x700071c900` | converts a row then tail-calls `f_700071d040` | I |
| `0x700071ccc8` | writes the amateur-draft save keys (`calendar_date`, `user_draft_picks`) for a manual sim | C |
| `0x700071d02c` | `std::vector` bounds check for the `+0x4c0` `vector`: throws the length_error path then `f_700071d040` | C |
| `0x700071d040` | builds a `0x28`-entry list via `f_7001838ed4` | I |
| `0x700071d340` | appends records via `f_700071d730` and `f_7001838f08` | I |
| `0x700071d730` | adds or removes at manager`+0x760` then calls `f_700073f854` | I |
| `0x700071d850` | container insert via `f_700181ac54` then `f_700183acb4` | I |
| `0x700071d970` | same insert path as `f_700071d850`, calls `f_700183acb4` | I |
| `0x700071da90` | inserts both d850 and d970 variants, calls `f_700184e4bc` | I |
| `0x700071e4b0` | builds a record then calls `f_700071da90` and `f_7000574c40` | I |
| `0x700071e5ac` | designates a player for assignment; logs the unable-to-remove-player error string when it fails | C |
| `0x700071e730` | compares two limits then inserts via `f_700071d850` and `f_700071d970` | I |
| `0x700071ea90` | lookup and insert at manager`+0x760` with `f_7001838580` | I |
| `0x700071ebb0` | gates on `f_70007695f8` then calls `f_700071ec10` and `f_700071e730` | I |
| `0x700071ec10` | calls `f_700071ea90` for ids 0, 1, 2 and `0x1d` | I |
| `0x700071ed10` | clears mode 2 then calls `f_700071e730` and `f_700071e4b0` | I |
| `0x700071f170` | sets mode 2 then calls `f_700071d340` | I |
| `0x700071f8d0` | starts with float 1.0 and reports removal errors via `f_70007a77a0` | I |
| `0x700071fad0` | sorts a `0x69`-entry player field table with qsort and refills it via `f_700181acb8`/`f_7001838b6c` | I |
| `0x700071fef0` | guards on `f_7000755064` then edits the player record | I |
| `0x70007200e0` | builds a player entry via `f_700077a2e0` then calls `f_7000720f80` | I |
| `0x70007208d0` | creates a 3-part container via `f_700073d4d0` and fills it | I |
| `0x7000720980` | validates that no player is assigned to more than one team and logs the error | C |
| `0x7000720f80` | allocates via `f_70007208d0` and fills via `f_700073d800` | I |
| `0x7000721390` | scores a player, mapping `x21` below 10 to 2 or 3 | I |
| `0x70007215f8` | validates the player then reports through `f_70007a77a0` | I |
| `0x7000721768` | fetches a container via `f_700076c360` then moves the player | I |
| `0x70007218dc` | updates a player record and copies fields via `f_700070eee8` | I |
| `0x7000721c30` | validates the player position, error-logging through `f_70006ac344` | C |
| `0x7000721db0` | tests the `f_7001824b74`(`0x24`) result against zero | I |
| `0x7000721de8` | calls `f_7000721e30` and compares the returned handle with `x19` | I |
| `0x7000721e30` | retires a player via `f_7000773514` and removes it with `f_700181ac54` | I |
| `0x7000722290` | retires via `f_7000721e30` then reports through `f_70007215f8` | I |
| `0x7000722314` | keys a retirement on an int at `sp`-4 and calls `f_7000722374` | I |
| `0x7000722374` | switches over player types calling `f_7000722800`, `f_7000722928` and `f_7000722c90` | I |
| `0x7000722540` | checks `f_7001824b74`(`0x13`) equals 4 then calls `f_700076c200` | I |
| `0x70007225c0` | sorts players into hall-of-fame slots using `f_70018265ac` | I |
| `0x7000722800` | compares a score with `0xa40` and calls `f_700183aab0` | I |
| `0x7000722928` | reads 16-bit `+0x8` then calls `f_700076d884` and `f_70006e948c` | I |
| `0x7000722a28` | reads `+0x40` and +0 then calls `f_700076d8cc` and `f_70006e959c` | I |
| `0x7000722ad8` | reads 16-bit `+0x40` then calls `f_700076d8cc` and `f_70006e959c` | I |
| `0x7000722bb0` | same `+0x40` read as `f_7000722ad8`, calls `f_700076d8cc` | I |
| `0x7000722c90` | bulk helper calling `f_700065e0dc` after saving v8 and `x19`-`x28` | I |
| `0x7000722e00` | clears and qsorts a table using `f_700065c1f0` and `f_700065c26c` | I |
| `0x7000722f40` | tallies votes per player via `f_70007696a4` and `f_700183aab0` | I |
| `0x7000723860` | counts entries while `f_7001826560` holds, returns the count | I |
| `0x70007238d0` | clears and qsorts via `f_700065c1f0` with comparator `f_700183aa1c` | I |
| `0x7000723a50` | loops `0x32` times calling `f_70018265ac` and `f_70018264f0` | I |
| `0x7000723a9c` | initialises a `0x20e`-byte object with memset, zeroing `+0x3c` and `+0x60` | I |
| `0x7000723b68` | uses `f_7001824b74`(`0x13`) then reads the `+0x970` table | I |
| `0x7000723bc0` | destroys the `+0x730` object via `f_700182d870` and `f_70008dc780` | I |
| `0x7000723c10` | builds a `0x13`-keyed record via `f_700181a6fc` and `f_700185be70` | I |
| `0x70007240e0` | clears `0x508` bytes at `+0x318` and zeroes `+0x820` | I |
| `0x7000724130` | tests whether `f_7001824b74`(`0x13`) equals 3 and returns bool | I |
| `0x7000724190` | builds a player name string with strncpy and strncat | C |
| `0x7000724288` | one-argument forwarder: moves `x1` to `x0` and tail-calls `f_7000c9de54` | I |
| `0x7000724290` | contract text builder: strlen/strcpy the source strings then hand the record to `f_7000725810` | I |
| `0x7000724870` | tail-calls `f_700072dbc8` with the field at `+0x8` | I |
| `0x7000724878` | initialises the object with memset and zeroes `+0x70` and `+0x80` | I |
| `0x7000724988` | unreachable trap stub, 6 lines, 1 `rt_udf` site | I |
| `0x7000724990` | allocates a stats view with operator new then calls `f_7000724878` | C |
| `0x7000724b90` | bounds-checks `x0`<=`0x21` then indexes the `0x1f8` table | I |
| `0x7000724bb4` | builds the `messages`/`Inbox` UI path and loads it through the `AssetBinder` helpers | C |
| `0x7000724df0` | id `0x2dc` check, then memset and snprintf text build | I |
| `0x7000724f34` | id `0x2dc` lookup into `[x1+0x9a8]`, frees and unlocks mutex | I |
| `0x7000725020` | reads `[x8+0x998]` pointer, copies to out, returns found flag | I |
| `0x7000725048` | reads `[x8+0x998]` pointer, copies to out, returns found flag | I |
| `0x7000725070` | tail memcpy of `0xbe0` bytes from the [`+0x9a0`] buffer | C |
| `0x7000725090` | range-checks the id (`x1-0x19` <= 9) and fills the `Y057` row through `f_70007d02e8` | C |
| `0x70007252c4` | formats a date through `f_70004d274c` with `%.2d` pattern | C |
| `0x7000725380` | resets `+0x3c` then calls string helpers `f_700185c0f0`/`f_700180f368` | I |
| `0x7000725630` | stores type at `+0x0` then runs a long init loop | I |
| `0x7000725810` | 3744-line contract formatter: parses `years` and option periods and concatenates the salary text | C |
| `0x7000728c94` | gets the id 0xc label and appends it with strcat | C |
| `0x7000728ce0` | iterates entries appending their text into a buffer with strcat | C |
| `0x7000728e90` | appends the '`EMPTY`' placeholder text via strcat | C |
| `0x7000728ecc` | appends a sub-object string or empty fallback via strcat | C |
| `0x7000728fa0` | gets the id 0xe label and appends it with strcat | C |
| `0x7000728fe4` | appends the '`EMPTY`' placeholder text via strcat | C |
| `0x700072901c` | appends the '`EMPTY`' placeholder text via strcat | C |
| `0x7000729054` | gets the id `0x10` label and appends it with strcat | C |
| `0x70007290a0` | builds the two-name plus tied-for reference line | C |
| `0x7000729554` | fetches manager id `0x13` and forwards the call | I |
| `0x7000729604` | fetches manager id `0x13`, byte-decodes result, forwards onward | I |
| `0x7000729648` | giant switch (ids 0..`0x6a`) over roster actions using a 16-bit table; 989 ops elided | I |
| `0x700072a420` | indexes the roster array by stride and reads field `+0x5c0` | I |
| `0x700072aee0` | manager `0x13` pass over records calling `f_7000659254` | I |
| `0x700072b0e0` | loads the 'Y057' row and updates through the setters | C |
| `0x700072b334` | looks up manager `0x13` then tails the two-arg setter | I |
| `0x700072b388` | looks up manager `0x13` then tails the one-arg setter | I |
| `0x700072b3e0` | sets flag bits at `+0x157`, then tests `+0x156` against `0xff` | I |
| `0x700072b520` | checks argument <= `0x21` then loads the 'Y057' row | C |
| `0x700072b690` | linear search of the list at `+0x740` returning field `+0x20` | I |
| `0x700072b6f4` | clears `+0x40`..`+0x60` and stores a packed descriptor at `+0x20` | I |
| `0x700072b85c` | writes constant 64-bit descriptor quads at `+0x0` and `+0x20` | I |
| `0x700072b89c` | initialises a `0x20e`-byte record, sets `+0x0`/`+0x38`, tails actor | I |
| `0x700072b9a0` | initialises a `0x20e`-byte record, sets `+0x0`/`+0x38`, tails actor | I |
| `0x700072baa4` | initialises a `0x20e`-byte record, sets `+0x0`/`+0x38`, tails actor | I |
| `0x700072bba8` | initialises a `0x206`-byte record and tails the shared actor init | I |
| `0x700072bca8` | initialises a `0x20e`-byte record then tails the shared actor init | I |
| `0x700072bd98` | initialises a `0x20e`-byte record, sets `+0x0`/`+0x38`, tails actor | I |

</details>

---

_Generated by `tools/map_functions_doc.py` from `work/map/index/` (and `work/map/saves/schema.json` for Save schema). `tools/map_roles.py` and `tools/save_schema.py` build that input from the game's code and saves. The pages are rebuilt on every run, so edit the tools, not the output._
